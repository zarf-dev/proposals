# ZEP-0077: Image Destinations

<!-- toc -->
- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [User Stories](#user-stories)
    - [Images needed before Zarf's registry](#images-needed-before-zarfs-registry)
    - [Non-Kubernetes workflows](#non-kubernetes-workflows)
    - [Layered content for host updates](#layered-content-for-host-updates)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Details](#design-details)
  - [Package Configuration](#package-configuration)
  - [Image Delivery](#image-delivery)
  - [Deployment Before Initialization](#deployment-before-initialization)
    - [OpenEBS bootstrap](#openebs-bootstrap)
  - [Runtime Delivery](#runtime-delivery)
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
A destination tells Zarf to push the packaged image to a registry, write it to an
OCI-layout tar archive, or load it into a runtime image store during deployment.
Initial runtime support is limited to containerd.

Images without a destination keep their existing behavior. The complete image
remains in the package. CLI and SDK users share the same image-delivery
implementation.

## Motivation

OCI images are useful beyond delivery through Zarf's deployment registry.
Kubernetes bootstrap workflows may need images before that registry exists, and
non-Kubernetes tools may need images at another registry, on disk, or in a runtime
image store.

These use cases include:

- Container-based OS updates and other workflows that distribute content as OCI
  image layers rather than opaque files.
- Images needed before Zarf's registry starts, such as a storage provisioner or
  images used to create a k0s cluster.
- Non-Kubernetes workflows such as Docker Compose, which need images delivered
  to registry references that their configurations can use directly.

Today, package authors must handle this delivery through package actions or custom
clients. A declared destination lets Zarf push packaged images to an explicit
registry reference, write them to an OCI-layout tar archive, or load them into
containerd. Registry delivery can reuse existing blobs, and images in a shared
archive can share blobs.

### Goals

- Deliver packaged images where consumers need them, independently of Zarf's
  deployment registry.
- Support explicit registry references, OCI-layout tar archives, and containerd
  image stores.
- Complete delivery before dependent charts, manifests, and component actions run.
- Support prerequisite packages before Zarf initialization when their dependencies
  are satisfied.
- Preserve existing behavior when no destination is specified.
- Provide consistent behavior for CLI and SDK callers.

### Non-Goals

- Install or manage destination registries or container runtimes.
- Deploy without Zarf package or Helm release records when installing Kubernetes
  resources.
- Change OCI package publication or reduce package-acquisition downloads.
- Produce Docker-format archives or incremental archive updates.
- Support runtime destinations other than containerd in the initial implementation.

## Proposal

Extend the image and archive-image entries introduced by
[ZEP-0051](../0051-v1beta1-schema/README.md) with the same optional `destination`
object containing exactly one of `registry`, `archive`, or `runtime`. `name` still
identifies the image to collect during package creation. `destination` identifies
where to deliver that packaged content during deployment.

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

Destinations are accessed from the machine running Zarf. Archive output and runtime
delivery require neither a destination registry nor registry authentication.
Loading a package from a private OCI registry still requires source credentials.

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
archive is not needed at deployment time. An archive or runtime destination could
instead write the packaged image to a new archive or load it into containerd.

Keep the existing requirement for an explicit, non-empty `imageArchives[].images`
list. Authors can select a subset of the input archive; a missing selected image
fails package creation. Omitted destinations retain normal deployment behavior.

### User Stories

#### Images needed before Zarf's registry

**As** a package author, **I want** to stage prerequisite images before Zarf's
registry is available **so that** an installation workflow can use them to
provision storage or create a k0s cluster.

**Given** a locally available package with an image-only component using archive
destinations, **when** I deploy it, **then** Zarf writes the selected images before
running the component's `onDeploy.after` actions, without requiring Zarf's registry
or a Kubernetes connection. Those actions remain responsible for making the images
available to the bootstrap consumer.

This abbreviated example uses image versions from
[k0s v1.34.7+k0s.0](https://github.com/k0sproject/k0s/blob/v1.34.7%2Bk0s.0/pkg/constant/constant.go).
A complete package would list every image required by the selected k0s version
and configuration, as reported by `k0s airgap list-images`.

```yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: k0s-airgap
components:
  - name: stage-k0s-images
    images:
      - name: quay.io/k0sproject/calico-cni:v3.29.7-0
        destination:
          archive:
            path: /var/lib/k0s/images/airgap.tar
      # ... remaining k0s images, each using the same archive destination ...
      - name: quay.io/k0sproject/pause:3.10.1
        destination:
          archive:
            path: /var/lib/k0s/images/airgap.tar
```

Zarf would write one shared OCI-layout tar.
[k0s imports bundles from its images directory](https://docs.k0sproject.io/v1.34.7%2Bk0s.0/airgap-install/),
which defaults to `/var/lib/k0s/images`.

**Given** an existing, accessible containerd instance and a component using runtime
destinations, **when** I deploy the package, **then** Zarf loads the images into the
declared containerd namespace before running the component's `onDeploy.after`
actions. This delivery requires neither Zarf's registry nor a Kubernetes
connection. Unlike archive staging, direct runtime delivery requires containerd
to be running already.

#### Non-Kubernetes workflows

**As** a package author supporting Docker Compose, **I want** images delivered to
explicit registry references **so that** my Compose configuration can use those
references directly.

**Given** an available destination registry, **when** I deploy the package,
**then** Zarf pushes each image to its declared reference before running the
component's `onDeploy.after` actions, without adding a Zarf checksum suffix.

#### Layered content for host updates

**As** a package author distributing a container-based OS update, **I want** the
packaged image delivered to a registry or OCI-layout tar archive **so that** the
updater can consume it.

**Given** a registry destination, **when** I deploy an updated image, **then** Zarf
reuses existing blobs and uploads missing content.

**Given** an archive destination, **when** I deploy the package, **then** Zarf
finishes the archive before running the component's `onDeploy.after` actions. If
export fails, those actions do not run.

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

This example proposes using Zarf archive output with the updater's `ocifile:`
source. The complete flow still needs end-to-end validation. Zarf writes the
archive; the package action invokes the updater. Reboot and archive cleanup remain
package/operator responsibilities.

### Risks and Mitigations

A package can direct writes to another registry, local files, or a runtime image
store. Before confirmation, deployment output must show resolved registry
references, archive paths, and runtime addresses, namespaces, and image references.
Registry credentials must be selected for that destination, rather than inherited
from the source or default deployment registry.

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

A runtime image store can act as a source during package creation or a destination
during deployment. Existing `source: daemon` behavior remains Docker-specific.
This proposal adds containerd delivery without changing source selection or adding
containerd as a source. Docker, Podman, and CRI-O destinations are deferred; each
requires its own integration before becoming an accepted runtime type.

The proposed destination schema is:

| Field | Requirement |
| --- | --- |
| `destination.registry.reference` | Complete registry/repository reference with a tag or digest. |
| `destination.archive.path` | Non-empty output path for an OCI-layout tar archive. |
| `destination.archive.mode` | Optional POSIX permissions as an octal string, `"0000"` through `"0777"`. Defaults to `"0600"` on POSIX systems. |
| `destination.runtime.type` | Required runtime implementation. Initially supports only `containerd`. |
| `destination.runtime.address` | Required non-empty path to a local containerd Unix socket. |
| `destination.runtime.namespace` | Required non-empty containerd namespace, separate from Kubernetes namespaces. |

When `destination` is set, require exactly one `registry`, `archive`, or `runtime`
configuration. Reject empty configurations, unknown fields, and configurations
containing more than one destination kind. Reject unsupported runtime types and
runtime configurations missing an address or namespace. Do not infer either value.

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
same registry reference, the same image reference inside one output archive, or
the same image reference at one runtime address and namespace before starting
delivery.

### Image Delivery

Resolve image destinations in the shared image delivery path. Push explicit
registry destinations directly, group archive destinations for export, load runtime
destinations into the selected image store, and resolve default images through
existing deployment state.
A component with only explicitly routed images must not acquire a cluster or load
cluster registry state solely because it contains images. Charts, manifests, and
other cluster-dependent features retain their requirements.

Keep the existing action order. Image delivery completes before installing
dependent charts or manifests and before `onDeploy.after` actions; it does not move
ahead of `onDeploy.before` actions. A delivery failure prevents those charts,
manifests, and after actions from running. The package author is responsible for
ensuring consumers use the declared image references. This proposal does not change
admission-time image rewriting for Kubernetes pods.

For registry destinations, use Zarf's existing OCI copy implementation to transfer
missing blobs while preserving packaged manifests and digests.

A registry may reuse a blob from another repository through an authorized OCI
cross-repository mount. Otherwise, Zarf copies the missing blob. A blob must be
accessible through the destination repository; its presence elsewhere in registry
storage is insufficient.

These changes are proposed behavior, not an implemented or validated Zarf feature.

### Deployment Before Initialization

A package may deploy before `zarf init` when its selected components do not require
Zarf-managed services. No additional package directive or deployment mode is
required.

Determine requirements from the selected components before delivery begins.
Explicit image destinations use their configured registry, filesystem, or runtime.
Charts and manifests require Kubernetes access. Features or templates that require
unavailable Zarf initialization state must fail with a clear error. Images without
an explicit destination retain their existing requirement for deployment registry
state.

For deployments involving Kubernetes resources, when initialization state is
absent, create the namespace needed for package tracking and retain normal Zarf
deployment and Helm release records. Do not initialize a registry, Git server, or
admission agent. Image-only packages with explicit destinations remain independent
of Kubernetes unless another feature requires it.

Complete image delivery before installing dependent charts or manifests. A delivery
failure prevents those resources from being installed.

Package authors must preserve runtime-backed workloads' image references after
Zarf initialization, using existing agent-ignore labels where needed. This includes
Pods created later by controllers or operators.

#### OpenEBS bootstrap

A single-node k0s installation can load OpenEBS images into containerd and install
its storage provider before Zarf initialization. The referenced manifest contains
the OpenEBS resources matching these image versions.

```yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: openebs-bootstrap
components:
  - name: openebs
    images:
      - name: docker.io/openebs/node-disk-manager:2.1.0
        destination:
          runtime:
            type: containerd
            address: /run/k0s/containerd.sock
            namespace: k8s.io
      - name: docker.io/openebs/node-disk-operator:2.1.0
        destination:
          runtime:
            type: containerd
            address: /run/k0s/containerd.sock
            namespace: k8s.io
      - name: docker.io/openebs/linux-utils:3.10
        destination:
          runtime:
            type: containerd
            address: /run/k0s/containerd.sock
            namespace: k8s.io
      - name: docker.io/openebs/provisioner-localpv:3.5.0
        destination:
          runtime:
            type: containerd
            address: /run/k0s/containerd.sock
            namespace: k8s.io

    manifests:
      - name: openebs
        namespace: openebs
        files:
          - ./openebs-localprovisioner.yaml

    actions:
      onDeploy:
        after:
          - cmd: >-
              k0s kubectl wait
              --namespace=openebs
              --for=condition=Available
              deployment/openebs-airgap-localpv-provisioner
              --timeout=5m
```

The manifest labels the OpenEBS namespace with `zarf.dev/agent: ignore`, preserving
its image references when Zarf's agent is installed later. Its Pod image references
and helper-image settings match the packaged images.

Deployment loads the images, installs OpenEBS, and waits for the provisioner. The
installation workflow remains responsible for selecting OpenEBS, verifying the
intended default StorageClass, and invoking Zarf initialization.

### Runtime Delivery

Runtime destinations load packaged image content into an existing containerd
instance and register the image under its original `name`, including its tag or
digest, without adding a Zarf checksum suffix. The initial schema does not add a
runtime reference override.

For example, a node using containerd at the following address could stage a
prerequisite image before Zarf's registry is available:

```yaml
apiVersion: zarf.dev/v1beta1
kind: ZarfPackageConfig
metadata:
  name: bootstrap-images
components:
  - name: stage-prerequisite-images
    images:
      - name: quay.io/k0sproject/pause:3.10.1
        destination:
          runtime:
            type: containerd
            address: /run/containerd/containerd.sock
            namespace: k8s.io
```

Zarf connects to the declared socket and namespace from the machine running Zarf.
The address must match the target installation; the runtime must already be running
and accessible. Delivery does not require a registry or Kubernetes connection.
The namespace selects containerd's image metadata, not a Kubernetes namespace.

Runtime delivery completes before the component's `onDeploy.after` actions. A
connection or import failure prevents dependent charts, manifests, and after
actions from running. Image import does not start containers or distribute images
across cluster nodes.

Retrying delivery reuses content already present in the selected runtime. Zarf
does not remove imported images automatically when a later action fails.

**Unresolved:** Should successful delivery guarantee only image import, or also
unpacking for execution? The proposed goal is readiness for the intended consumer;
the required containerd preparation and completion checks still need agreement
and validation before implementation.

### Mirroring

`mirror-resources` retains its existing behavior. It copies packaged images to
the registry selected through command configuration or Zarf state.
`--registry-url` overrides the target registry for that operation. Mirroring does
not apply per-image destination settings or modify them in the package. SDK
mirroring uses the registry supplied by the caller.

Mirroring also copies images with archive or runtime destinations to the selected
registry. It does not write destination archives, load runtime image stores, or run
package actions. A later deployment still uses the package's destination settings.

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

For example, entries in the same component can use the same archive path:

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

The completed archive contains both image references and one copy of each unique
referenced blob. Different paths produce separate self-contained archives.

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

For registry connections, HTTPS with certificate verification remains the default.
An image reference alone does not authorize plain HTTP or skipping verification.
Destination trust and any insecure opt-in must be deployment-time configuration,
not package secrets.
Authentication failures fail the image delivery without switching destinations.
Archive destinations use filesystem access permissions, not registry credentials
or TLS settings.
Runtime destinations use access permissions on the selected Unix socket. Registry
credentials and the shared CA bundle do not configure containerd access.
Provisioning credentials for the eventual image consumer remains the
package/operator's responsibility.

### Test Plan

##### Prerequisite testing updates

Use Zarf's existing Go tests, CLI E2E harness, package fixtures under
`src/test/packages`, and registry helpers in `src/test/testutil`. No additional
test framework is required. Containerd integration tests need an accessible
containerd instance; reuse the existing test cluster's node runtime where practical.
Registry and archive tests retain their existing environment requirements.

##### Unit tests

Extend the existing image and archive tests to cover destination validation,
default routing, archive grouping, shared blobs, parent-directory creation,
permissions, and failure handling.
Cover destination preservation for ordinary and archive-selected images.
Verify that component imports retain the inherited destination when an image
override omits `destination`, and replace it entirely when one is supplied,
including switching between registry, archive, and runtime destinations.

Cover required runtime fields, unsupported runtime types, image-reference
preservation, address and namespace selection, conflicting mappings, and failure
handling.

Verify pre-init requirement checks reject features or templates needing unavailable
initialization state before delivery, without rejecting explicit destinations and
manifests that do not depend on that state.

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
- Verify containerd delivery from ordinary and archive-selected images, preserving
  references in the declared namespace. Cover repeat imports, connection and import
  failures, and completion before `onDeploy.after` actions. Include consumer
  readiness checks once the import-versus-unpacking decision is resolved.
- Use the existing component-action testing pattern to verify output is available
  before `onDeploy.after` actions and delivery failures prevent those actions.
- On an uninitialized cluster, deploy runtime images and manifests together without
  requiring Zarf-managed services. Verify images are available before workload
  installation and delivery failures prevent manifest installation. Verify normal
  Zarf deployment and Helm release records are retained, and package redeployment
  and removal work before initialization.
- After initializing Zarf, restart the bootstrap workloads offline and verify their
  image references are preserved and the workloads start from the loaded images.
- In the cluster suite, verify a package containing both default and explicit
  image destinations.

Build on the existing archive-package and v1beta1 deployment fixtures. Use the
existing OCI readers to validate archive output. The host-upgrade usage example
does not introduce a required CI dependency.

Run the applicable existing targets: `make test-unit`,
`make test-e2e-without-cluster`, and `make test-e2e-with-cluster`.

### Graduation Criteria

The release target remains TBD. Before release, the existing test suites must
cover registry, archive, and containerd destinations, unchanged default behavior,
CLI and SDK integration, and minimum-version requirements. Resolve and test the
runtime readiness guarantee and pass the combined pre-init image-and-manifest
deployment case. Documentation must explain destination configuration, archive
permissions, authentication, containerd access and namespace selection, and the
requirements for deployment before initialization.

### Upgrade / Downgrade Strategy

Packages without destinations require no changes. Authors opt in by adding
a registry, archive, or runtime `destination`, providing registry credentials/trust,
filesystem access, or containerd socket access where needed. This proposal does not
change the v1alpha1 string-list schema or migrate existing packages.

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
portability unless authors provide an appropriate configuration workflow. Runtime
addresses and namespaces depend on the target installation and add integration
and testing requirements. A partial failure across destinations cannot be treated
as an atomic transaction. Archive output adds disk usage and export time; a shared
archive is rewritten as a whole when any included image changes.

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

Tests will reuse the current CLI harness, OCI fixtures, and registry helpers.
Containerd integration tests require an accessible containerd instance. Reuse the
existing test environment where practical; document any required setup in the
existing test workflow.

The host-upgrade example illustrates package usage; running the updater is not
a prerequisite for the core Zarf test suites.
