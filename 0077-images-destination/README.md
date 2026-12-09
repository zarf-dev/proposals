# ZEP-0077: Image Destinations

<!-- toc -->
- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [User Stories](#user-stories)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Details](#design-details)
  - [Package Configuration](#package-configuration)
  - [Image Delivery](#image-delivery)
  - [Mirroring](#mirroring)
  - [Archive Output](#archive-output)
  - [Authentication and TLS](#authentication-and-tls)
  - [Test Plan](#test-plan)
    - [Prerequisite testing updates](#prerequisite-testing-updates)
    - [Unit tests](#unit-tests)
    - [e2e tests](#e2e-tests)
  - [Graduation Criteria](#graduation-criteria)
  - [Upgrade / Downgrade Strategy](#upgrade--downgrade-strategy)
  - [Version Skew Strategy](#version-skew-strategy)
- [Implementation History](#implementation-history)
- [Drawbacks](#drawbacks)
- [Alternatives](#alternatives)
- [Infrastructure Needed](#infrastructure-needed)
<!-- /toc -->

## Summary

This ZEP adds an optional `destination` to image entries in
`components[].images` and `components[].imageArchives[].images`.
A destination tells Zarf to push the packaged image to a registry or write it to
an OCI-layout tar archive during deployment.

Images without a destination keep their existing behavior. The complete image
remains in the package. CLI and SDK users share the same image-delivery
implementation.

## Motivation

Hosts can consume OCI images outside Kubernetes. A host updater may read an OS
image from a host registry or from an OCI-layout tar archive when no registry is
available.

Current workarounds include packaging a saved image archive as a file or writing
a client that extracts and pushes packaged images. These approaches put
image-delivery logic in actions or custom clients.

A declared destination lets Zarf perform that delivery. Registry destinations
can reuse existing blobs. Images written to a shared archive can share one copy
of each blob. The package still contains the complete images.

### Goals

- Declare a destination for each image while preserving existing default routing.
- Support destinations for images collected from registries, a daemon, or archives.
- Deliver packaged images to an existing registry or an OCI-layout tar archive
  before dependent component `onDeploy.after` actions run.
- Support image-only deployment without a Kubernetes connection when every image
  has an explicit destination and no other component feature requires a cluster.
- Preserve declared registry references and reuse existing registry blobs.
- Combine images sharing an archive path within a component, storing shared blobs
  once while preserving each image reference.
- Apply consistent routing, archive export, and authentication in the CLI and SDK.

### Non-Goals

- Create or manage destination registries, or manage their content retention.
- Define OS installation, upgrade, recovery, or reboot behavior.
- Provision credentials for the eventual image consumer.
- Change OCI package publication or reduce package-acquisition downloads.
- Produce Docker-format archives or incremental archive updates.

## Proposal

Extend the image and archive-image entries introduced by
[ZEP-0051](../0051-v1beta1-schema/README.md) with the same optional `destination`
object containing exactly one of `registry` or `archive`. `name` still identifies
the image to collect during package creation. `destination` identifies where to
deliver that packaged content during deployment.

The following illustrates the proposed schema extension; `destination` is not an
existing field:

```yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: host-update
components:
  - name: stage-update
    images:
      - name: registry.example.com/systems/example-os:1.2.0
        destination:
          registry:
            reference: localhost:5000/updates/example-os:1.2.0
```

Zarf would push the packaged image to exactly
`localhost:5000/updates/example-os:1.2.0`, without adding a Zarf checksum suffix or
also pushing it to the default deployment registry. `localhost` refers to the
machine running Zarf; a remote deployment runner must use an address it can reach.
Connection security and credentials remain operator configuration.

For archive output, the image entry instead declares:

```yaml
images:
  - name: registry.example.com/systems/example-os:1.2.0
    destination:
      archive:
        path: /var/lib/updates/example-os.oci.tar
        mode: "0640"
```

Both destinations are accessed from the machine running Zarf. Archive output
requires neither a destination registry nor registry authentication. Loading a
package from a private OCI registry still requires source credentials.

Images selected from an input archive accept the same destination object:

```yaml
imageArchives:
  - path: ./build/images.oci.tar
    images:
      - name: registry.example.com/systems/example-os:1.2.0
        destination:
          registry:
            reference: localhost:5000/updates/example-os:1.2.0
```

During creation, Zarf collects the selected image from the input archive. During
deployment, it delivers the packaged image to the declared destination. The input
archive is not needed at deployment time. An archive destination could instead
write the packaged image to a new archive.

Keep the existing requirement for an explicit, non-empty `imageArchives[].images`
list. Authors can select a subset of the input archive; a missing selected image
fails package creation. Omitted destinations retain normal deployment behavior.

### User Stories

**As** a package author, **I want** to stage an image in a host registry **so that**
an action can use it independently of the cluster registry.

**Given** the package above and an available destination registry, **when** I run
`zarf package deploy`, **then** Zarf pushes the image to the declared destination
before running the component's `onDeploy.after` actions. If the push fails, those
actions do not run. No cluster connection is required for this image-only component.

**As** an operator, **I want** an update to reuse content already in that registry
**so that** unchanged image layers do not cross a constrained connection again.

**Given** two packaged image versions with shared blob digests, **when** I deploy
the second to the same destination repository, **then** Zarf transfers its missing
blobs and publishes its manifest without re-uploading existing blob payloads.

**As** an operator of a host with no OCI registry, **I want** a package to write
its OS image as an OCI-layout tar archive **so that** the host updater can consume
it from disk.

The following example assumes the host already has `kairos-agent` installed and
Zarf runs with the permissions required to stage an OS upgrade:

```yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: offline-host-update
components:
  - name: update-host
    images:
      - name: registry.example.com/systems/example-os:1.2.0
        destination:
          archive:
            path: /var/lib/updates/example-os.oci.tar
    actions:
      onDeploy:
        after:
          - cmd: kairos-agent --debug upgrade --source ocifile:/var/lib/updates/example-os.oci.tar
```

**Given** the package is available locally, **when** I deploy it on that host,
**then** Zarf finishes the archive before invoking the upgrade action, without
requiring a registry or Kubernetes connection. If export fails, the upgrade action
does not run.

This example proposes using Zarf archive output with the updater's `ocifile:`
source. The complete flow still needs end-to-end validation. Zarf writes the
archive; the package action invokes the updater. Reboot and archive cleanup remain
package/operator responsibilities.

**As** a package author, **I want** several images in one archive **so that** their
shared layers occupy disk space once. Entries in the same component can use the
same archive path:

```yaml
images:
  - name: registry.example.com/application/frontend:1.2.0
    destination:
      archive:
        path: ./application-images.oci.tar
  - name: registry.example.com/application/backend:1.2.0
    destination:
      archive:
        path: ./application-images.oci.tar
```

**Then** the completed archive contains both image references and one copy of each
unique referenced blob. Different paths produce separate self-contained archives.

### Risks and Mitigations

A package can direct writes to another registry or to local files. Deployment
output must show resolved registry references and archive paths before
confirmation. Registry credentials must be selected for that destination, rather
than inherited from the source or default deployment registry.

An explicit tag may overwrite existing content. This follows normal registry tag
semantics; authors should use versioned references. Conflicting mappings within
one deployment must fail before image writes begin.

Registry transfer can succeed before a later action fails. Retrying a registry
transfer must reuse existing content. Zarf must not delete destination blobs as
an automatic rollback, because other images or consumers may reference them. Archive export must publish
only a complete file; replacing an existing archive can temporarily require space
for both the old and new archives. Do not delete completed output automatically
when a later action fails.

## Design Details

### Package Configuration

This draft targets the v1beta1 image and archive-image entries. Existing `name`
and `id` semantics remain unchanged, as does `source` on ordinary image entries. An omitted `destination` keeps the existing deployment
registry and image-name transformations; an explicitly empty value is invalid.

The proposed destination schema is:

| Field | Requirement |
| --- | --- |
| `destination.registry.reference` | Complete registry/repository reference with a tag or digest. |
| `destination.archive.path` | Non-empty output path for an OCI-layout tar archive. |
| `destination.archive.mode` | Optional POSIX permissions as an octal string, `"0000"` through `"0777"`. Defaults to `"0600"` on POSIX systems. |

When `destination` is set, require exactly one `registry` or `archive`
configuration. Reject empty configurations, unknown fields, and configurations
containing both.

A registry reference must identify a registry, repository, and tag or digest.
Reject embedded credentials and transport schemes. If the reference specifies
a digest, it must match the packaged manifest.

Preserve destination settings through component imports, package creation,
loading, inspection, and SDK APIs.

During component imports, match image overrides using the existing `id` and `name`
rules. An explicit `destination` in the importing component replaces the imported
image's entire destination object; do not merge its fields. For example, an archive
destination replaces an imported registry destination without retaining the registry
setting. Omitting `destination` preserves the imported destination.

The package retains the source image's content. Changing its destination does not
require rebuilding the image or fetching it from the source during deployment.
Multiple destinations for the same packaged image must not be lost when source
image references are deduplicated. Reject mappings of different content to the
same registry reference or the same image reference inside one output archive
before starting delivery.

### Image Delivery

Resolve image destinations in the shared image delivery path. Push explicit
registry destinations directly, group archive destinations for export, and resolve
default images through existing deployment state.
A component with only explicitly routed images must not acquire a cluster or load
cluster registry state solely because it contains images. Charts, manifests, and
other cluster-dependent features retain their requirements.

Keep the existing action order. Image delivery completes before `onDeploy.after`
actions; it does not move ahead of `onDeploy.before` actions. The package author
is responsible for ensuring an action's consumer uses the declared image reference.
This proposal does not change admission-time image rewriting for Kubernetes pods.

For registry destinations, use Zarf's existing OCI copy implementation to transfer
missing blobs while preserving packaged manifests and digests.

A registry may reuse a blob from another repository through an authorized OCI
cross-repository mount. Otherwise, Zarf copies the missing blob. A blob must be
accessible through the destination repository; its presence elsewhere in registry
storage is insufficient.

These changes are proposed behavior, not an implemented or validated Zarf feature.

### Mirroring

`mirror-resources` retains its existing behavior. It copies packaged images to
the registry selected through command configuration or Zarf state.
`--registry-url` overrides the target registry for that operation. Mirroring does
not apply per-image destination settings or modify them in the package. SDK
mirroring uses the registry supplied by the caller.

Mirroring also copies images with archive destinations to the selected registry.
It does not write destination archives or run package actions. A later deployment
still uses the package's destination settings.

### Archive Output

Write a single OCI image layout containing `oci-layout`, `index.json`, and
content-addressed blobs, then export it as a tar archive. Preserve the packaged
image references in the index and the packaged manifest/blob digests. The archive
must include all content needed for its selected images; it must not depend on an
external blob store. The [OCI layout specification](https://github.com/opencontainers/image-spec/blob/main/image-layout.md)
defines this structure.

Resolve relative paths against the deployment working directory. Create missing
parent directories before writing the archive, using normal platform directory
permissions subject to the process umask on POSIX systems. Leave existing directory
permissions unchanged; `archive.mode` applies only to the archive file. If directory
creation fails, fail delivery and do not run the component's `onDeploy.after` actions.

Within a component, ordinary and archive-selected image entries with the same resolved
output path form one archive. Write every
unique blob once even when multiple images reference it. This saves output space
compared with separate self-contained archives when blob digests match; similar
filesystem content alone does not establish sharing.

`mode` controls the completed archive file's permissions, not files inside the
images. Validate it as a four-digit octal string with a leading zero; special
permission bits are not supported. Entries sharing an archive must agree on its
effective mode after applying the default. Reject conflicts before delivery.

Keep temporary output private while writing, then apply the final mode before
publishing it. On POSIX systems, the default is `0600`. On other platforms, use
normal platform file permissions when mode is omitted, and reject an explicit
mode if it cannot be enforced.

The operating system assigns ownership when Zarf creates the archive, including
any group inherited from the parent directory. Replacing an archive creates a new
file; the previous file's owner and permissions are not preserved automatically.

This proposal adds no `owner` or `group` settings. A package can change ownership
in an `onDeploy.after` action before running the consuming command.

Archive permissions and ownership must not change image layer contents or digests.

Finalize every archive before that component's `onDeploy.after` actions. Write to
a temporary file on the destination filesystem, then atomically replace the
output after successful completion. A failed export leaves any previous completed
archive intact and removes its temporary output. Build from the component's
selected images on each deployment; do not append to or merge an existing archive.
Reject a shared archive path across different components before delivery, so its
completion does not depend on later components.

Archive export writes a complete archive. It does not promise incremental writes
or reduced transfer when the archive is later copied elsewhere. It also leaves
the source Zarf package intact.

### Authentication and TLS

Zarf currently has distinct credential paths:

| Operation | Current credential source |
| --- | --- |
| Pull images during package creation | Docker credential configuration through ORAS, including configured credential helpers. |
| Access a Zarf package in an OCI registry | Docker credential configuration by default; the OCI SDK also accepts a credential callback. |
| Push images during deployment | Push username/password from the deployment's `RegistryInfo`, normally loaded from Zarf state. |
| Push images with `package mirror-resources` | Registry push credentials from command/configuration options, or registry information from Zarf state when no registry URL is supplied. |

The implementations are in [image authentication](https://github.com/zarf-dev/zarf/blob/main/src/pkg/images/common.go),
[OCI authentication](https://github.com/zarf-dev/zarf/blob/main/src/pkg/oci/common.go),
[image push](https://github.com/zarf-dev/zarf/blob/main/src/pkg/images/push.go), and
[mirror-resources](https://github.com/zarf-dev/zarf/blob/main/src/cmd/package.go).

For **explicit registry destinations**, this draft proposes reusing the Docker
credential store and ORAS authentication. Operators can authenticate with their
existing registry login or credential helper. Docker configuration is selected through
`DOCKER_CONFIG`, falling back to `~/.docker/config.json`. Credential lookup uses
the destination registry host and port; repository permissions are enforced by
the registry. ORAS handles registry authentication challenges and token exchange.
No username, password, token, certificate, or private key belongs in `destination`.

SDK callers must be able to supply credentials for destination registries without
using a home directory or Docker configuration.

When a caller supplies a credential resolver, use it instead of Docker
configuration. Return resolver errors to the caller. An empty credential result
selects anonymous access; it must not trigger a fallback to another identity.

Adding this option requires extending the current image-push integration. Images
without an explicit destination keep their existing state-based credentials.

The initial scope uses one optional CA bundle shared by all explicit registry
destinations in a deployment. Without a bundle, use normal system trust. When a
bundle is supplied, add its CA certificates to system trust for those destinations.
A bundle may contain multiple CA certificates. Continue verifying each server
certificate against the destination hostname. Reject an unreadable or invalid
bundle before image delivery.

Operators supply the bundle at deployment time; it is not part of the package.
For the CLI, extend the existing destination-TLS naming to image destinations:

```sh
# Proposed support for image destinations
zarf package deploy package.tar.zst \
  --destination-tls-ca /etc/site/registry-ca-bundle.pem \
  --confirm
```

SDK callers must be able to supply the same shared trust configuration. This
setting applies to explicit image destinations. Package-source connections and
Zarf's managed registry retain their existing trust configuration. Per-destination
CA bundles are outside the initial scope.

Operator-supplied mTLS client certificates for explicit registry destinations are
deferred. The shared CA bundle configures server trust only. Existing managed
registry mTLS behavior remains unchanged.

Server trust, registry credentials, and client identity remain separate. Sharing
a CA bundle does not share registry usernames or tokens, or configure a client
certificate. The managed registry's mTLS path obtains its certificate from the
cluster; explicit registry destinations must not automatically reuse it or forward
a client identity to unrelated redirects or token-service origins.

HTTPS with certificate verification remains the default. An image reference alone
does not authorize plain HTTP or skipping verification. Destination trust and
any insecure opt-in must be runtime configuration, not package secrets.
Authentication failures fail the image delivery without switching destinations.
Archive destinations use filesystem access permissions, not registry credentials
or TLS settings.

### Test Plan

##### Prerequisite testing updates

Use Zarf's existing Go tests, CLI E2E harness, package fixtures under
`src/test/packages`, and registry helpers in `src/test/testutil`. No additional
test framework or container runtime is required.

##### Unit tests

Extend the existing image and archive tests to cover destination validation,
default routing, archive grouping, shared blobs, parent-directory creation,
permissions, and failure handling.
Cover destination preservation for ordinary and archive-selected images.
Verify that component imports retain the inherited destination when an image
override omits `destination`, and replace it entirely when one is supplied,
including switching between registry and archive destinations.

Reuse existing credential and TLS test helpers for destination authentication.
Cover system trust, a shared bundle containing multiple CAs, invalid bundles, and
hostname verification. Verify that the bundle does not alter package-source or
managed-registry trust. Verify that destinations survive package creation and
loading, and that packages using them record the minimum supporting Zarf version.

##### e2e tests

Add create-and-deploy cases to the existing CLI suites:

- In the no-cluster suite, verify explicit registry delivery and archive output
  without Kubernetes, including images collected through `imageArchives`.
- Deploy two image versions with shared layer digests to the same explicit
  destination repository. Observe registry blob uploads to verify the second
  deployment uploads only missing blobs, does not upload shared blob payloads
  again, and publishes the expected manifest.
- Verify that exported archives contain the expected image references, manifests,
  and blobs, with shared blobs stored once.
- Use the existing component-action testing pattern to verify output is available
  before `onDeploy.after` actions and delivery failures prevent those actions.
- In the cluster suite, verify a package containing both default and explicit
  image destinations.

Build on the existing archive-package and v1beta1 deployment fixtures. Use the
existing OCI readers to validate archive output. The host-upgrade usage example
does not introduce a required CI dependency.

Run the applicable existing targets: `make test-unit`,
`make test-e2e-without-cluster`, and `make test-e2e-with-cluster`.

### Graduation Criteria

The release target remains TBD. Before release, the existing test suites must
cover registry and archive destinations, unchanged default behavior, CLI and SDK
integration, and minimum-version requirements. Documentation must explain
destination configuration, archive permissions, and authentication.

### Upgrade / Downgrade Strategy

Packages without destinations require no changes. Authors opt in by adding
a registry or archive `destination`, providing runtime credentials/trust or
filesystem access where needed. This proposal does not change the v1alpha1
string-list schema or migrate existing packages.

### Version Skew Strategy

During package creation, packages using image destinations will record the
minimum supporting Zarf version through the existing version-requirement mechanism.

Deployment will use Zarf's existing version check to reject an unsupported CLI
before deploying components. Packages without image destinations retain their
existing requirements.

The existing `--skip-version-check` override remains available. Clients that
predate enforcement of version requirements are outside this protection.

## Implementation History

- 2026-12-09: Initial draft. Tracking issue: [#77](https://github.com/zarf-dev/proposals/issues/77).
- 2026-12-09: Added OCI-layout tar destinations and shared archives per component.
- 2026-12-09: Defined archive permissions, ownership, and shared-output mode validation.

## Drawbacks

Per-image destinations add credential, trust, and failure-handling complexity to
deployment. Explicit registry references and filesystem paths also reduce package
portability unless authors provide an appropriate configuration workflow. A partial
failure across destinations cannot be treated as an atomic transaction. Archive
output adds disk usage and export time; a shared archive is rewritten as a whole
when any included image changes.

## Alternatives

- **Use `mirror-resources --registry-url`.** Useful for selecting one destination
  for a mirroring operation, but does not declare per-image destinations in a
  mixed package's normal deployment.
- **Use custom clients or actions.** They can extract and push images today, but
  duplicate routing, authentication, retry, and sequencing logic outside Zarf.
- **Deliver a saved image archive as a file.** Keeps the payload self-contained,
  but does not expose its original image layers to Zarf's image delivery path.
- **Use only a deployment-wide registry override.** Keeps configuration simpler,
  but cannot route selected images independently of other images in the package.

## Infrastructure Needed

No additional infrastructure is required beyond Zarf's existing development and
CI environment. Tests will reuse the current CLI harness, OCI fixtures, and
registry helpers.

The host-upgrade example illustrates package usage; running the updater is not
a prerequisite for the core Zarf test suites.
