# ZEP-0050: SBOM Retrieval, Format, and Publication

- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Scope](#scope)
- [Proposal](#proposal)
  - [Terminology](#terminology)
  - [Platform-aware image resolution](#platform-aware-image-resolution)
  - [User Stories](#user-stories)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Details](#design-details)
  - [Delivery Phases](#delivery-phases)
  - [Feature gate and rollout](#feature-gate-and-rollout)
  - [SBOM selection](#sbom-selection)
  - [Storage, discovery, and provenance](#storage-discovery-and-provenance)
  - [Registry publication](#registry-publication)
  - [Test Plan](#test-plan)
  - [Upgrade / Downgrade Strategy](#upgrade--downgrade-strategy)
  - [Version Skew Strategy](#version-skew-strategy)
- [Implementation History](#implementation-history)
- [Drawbacks](#drawbacks)
- [Alternatives](#alternatives)
- [Infrastructure Needed](#infrastructure-needed)

## Summary

Allow package authors to supply platform-specific image SBOMs alongside Zarf-generated documents, preserve their original bytes, and publish both with packaged images. Supported inspection APIs derive image and SBOM inventories from the packaged content.

## Motivation

Zarf generates SBOMs from packaged content by default. Upstream build and origination systems can produce inventories with additional product context and release-specific detail. Declarative supplier inputs let package authors preserve those inventories alongside scanner-generated documents.

Package consumers need supported inspection of the exact images and SBOM documents that were packaged. Layout-backed discovery provides those identities and documents directly from the package's metadata and resources.

### Goals

- Allow each platform-specific image to declare one author-selected supplier SBOM.
- Retain normal Syft generation alongside supplier documents unless generation is explicitly skipped.
- Accept Syft JSON, SPDX JSON, and CycloneDX JSON documents that successfully decode in their declared format.
- Preserve supplier payload bytes and, for accepted OCI sources, the original artifact manifest digest through packaging and registry publication.
- Provide supported, layout-backed discovery of generated image/component documents and supplier image documents.
- Discover final packaged image identities and component/reference associations independently of SBOM generation.

### Scope

The proposal covers directly encoded JSON documents from local files and OCI artifacts, associated with platform-specific image manifests. Producers can reconcile and enrich supplier inventories before packaging. Component/file generation will retain its existing workflow and eligibility rules.

## Proposal

Authors will declare supplier SBOMs under `images[].manifests[]`, alongside the target platform and optional image digest pin. Zarf will package these documents alongside generated SBOMs and support publishing both with their corresponding images.

SBOM inspection combines generated resources under `sboms/` with explicitly registered supplier artifacts in `images/`.

### Terminology

- **Image reference:** The name a package author writes, such as `registry.example/app:1.2.3`.
- **Platform-specific image:** One build of that image for an operating system, architecture, and optional CPU variant, such as `linux/amd64` or `linux/arm64/v8`.
- **Image manifest:** The OCI object describing one platform-specific image. Its digest is the immutable identifier for that exact image.
- **Image index:** An OCI object that points to multiple platform-specific image manifests.

### Platform-aware image resolution

```yaml
components:
  - name: application
    images:
      - name: registry.example/app:1.2.3
        manifests:
          - platform: linux/amd64
            digest: sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
            sbom:
              format: cyclonedx-json

          - platform: linux/arm64/v8
            sbom:
              format: cyclonedx-json
              local:
                path: ./sboms/app-arm64.json
```

Existing image-reference semantics establish the packaged image graph.

| `images[].name` reference | Packaged content |
| --- | --- |
| Tag resolving to an image index | Resolve the platform-specific image using existing package architecture selection, currently Linux plus the package architecture. |
| Image manifest digest | Package that exact manifest. |
| Image index digest | Preserve the referenced index and all its members, including platforms outside the package architecture. |

Each `manifests[]` entry will use a `platform` string in `os/architecture[/variant]` form, with explicit OS and architecture. Zarf will normalize aliases such as `linux/x86_64` using established rules before matching.

The optional `digest` will identify an image manifest matching the declared platform. An unpinned declaration will need to resolve to exactly one retained manifest.

For tag-based references, a pin will select a manifest in the same repository that is reachable through the tag, including nested indexes. For digest-based references, declarations will match the referenced manifest or a member of the referenced index. Conflicting platforms, digests, or tag membership will fail creation.

The resolved image manifest digest is the association key for SBOM retrieval and publication. Reusing a supplier document for another platform requires a separate declaration.

```go
type Image struct {
	Name      string          `json:"name"`
	Source    string          `json:"source,omitempty" jsonschema:"enum=registry,enum=daemon"`
	Manifests []ImageManifest `json:"manifests,omitempty"`
}

type ImageManifest struct {
	Platform string     `json:"platform" jsonschema:"pattern=^[A-Za-z0-9_-]+/[A-Za-z0-9_-]+(/[A-Za-z0-9_.-]+)?$"`
	Digest   string     `json:"digest,omitempty"`
	SBOM     *ImageSBOM `json:"sbom,omitempty"`
}

type ImageSBOM struct {
	Format string           `json:"format" jsonschema:"enum=syft-json,enum=spdx-json,enum=cyclonedx-json"`
	Local  *SBOMLocalSource `json:"local,omitempty"`
	OCI    *SBOMOCISource   `json:"oci,omitempty"`
}

type SBOMLocalSource struct {
	Path string `json:"path" jsonschema:"minLength=1"`
}

type SBOMOCISource struct {
	ArtifactType string `json:"artifactType,omitempty" jsonschema:"minLength=1"`
	Digest       string `json:"digest,omitempty" jsonschema:"minLength=1"`
}
```

### User Stories

#### Story 1: Consume a supplier SBOM

As a package author, I want to include the SBOM produced by an upstream image builder to the image I package, so the package retains the inventory generated by that release process.

#### Story 2: Prepare and enrich an SBOM

As a package author consuming an image produced by another team or vendor, I want to obtain or generate an SBOM for the exact platform-specific image, enrich it with product or package metadata, and provide the resulting document to Zarf for preservation.

#### Story 3: Consume the published SBOM

As a downstream scanner or operator, I want the preserved SBOM to remain attached to the exact image manifest it describes, so I can retrieve the intended inventory from the target registry.

### Risks and Mitigations

#### Supplier attachment to the wrong image

**Risk:** A supplier artifact's subject or declared platform may disagree with the packaged image identity.

**Mitigation:** Zarf will validate the declared platform against the final packaged image manifest. An OCI supplier artifact's subject will need to identify that manifest. Local documents will receive a wrapper with the same subject.

#### Mutable image references

**Risk:** Mutable tags may resolve to different image content across package creations.

**Mitigation:** Authors can reference an immutable manifest or image index. Inspection will report the identities retained in each package.

#### SBOM correctness and completeness

**Risk:** A supplier SBOM may be validly encoded and correctly associated with an image while still being incomplete, inaccurate, or intentionally misleading. Consumers must evaluate inventory accuracy and completeness as separate properties.

**Mitigation:** Zarf will validate encoding, descriptor integrity, and wrapper-to-image binding. Preserving supplier bytes and provenance alongside generated documents lets consumers apply their own trust and completeness policies.

#### Registry publication failure

**Risk:** Target registries have different referrer capabilities, and concurrent publishers may update the same fallback index.

**Mitigation:** Require confirmed publication and preserve existing referrer entries, including during concurrent fallback-index updates.

## Design Details

### Delivery Phases

#### Phase 1: Accept local SBOM sources

Local supplier SBOMs will be accepted through `sbom.local` and stored as artifacts in `images/`, alongside generated documents under `sboms/`. Inspection and package copy/filter operations will support this layout together.

#### Phase 2: Retrieve SBOMs from OCI sources

Registry retrieval will support format-only declarations and `sbom.oci`, including default discovery, explicit artifact types, digest pins, and the referrers-tag fallback.

#### Phase 3: Publish SBOMs with images

The `sbom-publish` feature will enable deployment-time publication of generated and supplier image SBOMs through native referrers and the standard tag fallback.

### Feature gate and rollout

Supplier declarations will opt package creation into ingestion. The `sbom-publish` feature will control deployment-time publication of both generated and supplier image documents. It will start at alpha, disabled by default, and follow the feature lifecycle in ZEP-0035. CLI and SDK callers will use the same setting, enabled with `--features=sbom-publish=true` in the CLI.

With the feature enabled, deployment will publish the available image SBOMs and confirm the result. With the feature absent or disabled, packages containing generated, supplier, or mixed documents will follow the existing image deployment path and remain available for inspection. Referrer capability checks, artifact uploads, and fallback-tag updates will run within the enabled publication path.

### SBOM selection

#### Image SBOM sources

An optional `sbom` declaration requires a supported `format` and may contain at most one direct source block:

- `local.path` selects a local SBOM document. The path must be nonempty.
- `oci` selects an SBOM artifact in the image repository, using optional `artifactType` and `digest` selectors.

A format-only declaration or `oci: {}` will select OCI discovery. Omitting `sbom` will retain generation alone. Zarf will validate formats, source blocks, and explicit paths/selectors before applying defaults. Invalid or conflicting sources and missing or ambiguous supplier documents will fail creation.

Syft generation will continue for retained images unless the existing SBOM-skip option is enabled. Declared supplier documents will be retrieved and validated in either case. Generation and supplier-input failures will stop creation. Component generation will follow its existing eligibility and skip rules.

Aliases resolving to the same manifest will need to agree on supplier format and payload digest. Generated and supplier documents will retain independent identities, including when their payload bytes match.

#### Document acceptance

Zarf requires successful format-specific decoding before accepting a supplier document. Decoding establishes structural acceptance and may extract format/version metadata. Package creation preserves the original document bytes in their declared format. Any source retrieval or validation failure stops creation.

#### OCI referrer selection

An OCI referrer source requires an artifact in the image repository whose `subject` identifies the resolved platform-specific image manifest. Unpinned discovery uses the OCI Referrers API when available and the standard referrers-tag mechanism otherwise.

Discovery defaults will apply to unpinned requests. Digest pins will accept custom artifact types, constrained by `artifactType` when explicitly supplied.

| OCI selectors | Required behavior |
| --- | --- |
| Default discovery, including a format-only declaration or `oci: {}` | Discover referrers using the format's default artifact type and require exactly one matching artifact. |
| `artifactType` only | Discover referrers using the explicit exact artifact type and require exactly one matching artifact. |
| `digest` only | Retrieve the exact artifact manifest by digest and validate its subject and selected document payload. |
| Both | Retrieve the pinned artifact manifest and require its artifact type to match the explicit `artifactType`. |

`sbom.oci.digest` identifies the artifact manifest. Its layer media types select the document payload, and `sbom.format` selects the decoder. Both discovery mechanisms will follow the same selection and uniqueness rules.

The following example pins the source by artifact digest alone. The digest is illustrative.

```yaml
sbom:
  format: cyclonedx-json
  oci:
    digest: sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
```

For every selection method, Zarf verifies that the artifact's `subject` matches the resolved image manifest digest. The separate referring SBOM artifact uses the OCI image manifest schema (`application/vnd.oci.image.manifest.v1+json`). Its own `layers` array references directly encoded document payloads. Zarf selects the document by its layer descriptor's media type using the mapping below.

| Declared `sbom.format` | Default discovery artifact type and SBOM payload media type |
| --- | --- |
| `syft-json` | [`application/vnd.syft+json`](https://www.iana.org/assignments/media-types/application/vnd.syft+json) |
| `spdx-json` | [`application/spdx+json`](https://www.iana.org/assignments/media-types/application/spdx+json) |
| `cyclonedx-json` | [`application/vnd.cyclonedx+json`](https://www.iana.org/assignments/media-types/application/vnd.cyclonedx+json) |

Each artifact will need exactly one layer matching the declared format's media type. Zarf will verify descriptor digests and sizes and apply [document acceptance](#document-acceptance). Unsupported layouts and ambiguous payloads will fail creation. Artifact-type matching will use the config media type when the explicit `artifactType` is absent.

Accepted OCI sources will retain their exact manifest bytes, config, and all referenced blobs. Package-local context will be stored on the external layout descriptor.

### Storage, discovery, and provenance

#### Resolved image discovery

`zarf package inspect images` and its SDK equivalent will derive component/reference associations, manifest digests, and platforms from the packaged definition and OCI graph. This includes archives, aliases, nested indexes, and all retained members of pinned indexes. Inspection will distinguish runnable images from auxiliary artifacts.

SBOM inspection will combine generated documents under `sboms/` with registered supplier artifacts in `images/` and stream selected payloads through package-backed readers. Generated image documents will use `sboms/images/<digest-key>.json`, where `digest-key` is the unpadded base64url encoding of the full manifest digest. Component documents will retain their existing paths.

#### Supplier artifacts in the image layout

Supplier documents will be stored as OCI image-manifest artifacts in `images/`, with subjects identifying their final packaged image manifests.

For local input, Zarf will construct a deterministic wrapper from the subject, format, and payload. The format's [media type](#oci-referrer-selection) will serve as both `artifactType` and layer media type. The config will use the OCI empty JSON descriptor (`application/vnd.oci.empty.v1+json`) and store its `{}` blob.

Each supplier artifact will be registered at the root of `images/index.json`, as supported by the [OCI layout specification](https://github.com/opencontainers/image-spec/blob/v1.1.1/image-layout.md#indexjson-file). Inspection and package operations will discover it through that descriptor and its subject. Updating the layout index will preserve the referenced upstream image and index blobs.

#### Package-local supplier context

The supplier descriptor in the layout root carries the following package-local annotations:

| Annotation | Value |
| --- | --- |
| `dev.zarf.resource.kind` | `sbom`, identifying an intentionally packaged supplier document |
| `dev.zarf.sbom.format` | The declared supported format, selecting the document layer within the unchanged artifact |
| `dev.zarf.sbom.sources` | A JSON-encoded nonempty array of acquisition locations |

Each source entry will contain either `local.path`, recording the original path, or `oci.repository`, recording the resolved repository including registry overrides. The root descriptor's digest and format will identify the accepted artifact and payload. Aliases selecting the same artifact will share a combined source list.

Identical supplier payloads in distinct wrappers will appear as one logical supplier document with every artifact representation and its acquisition evidence retained.

These annotations will remain external to the supplier artifact, preserving its original digest. Archiving, copying, partial metadata reads, and supported conversions will preserve the descriptor context. Package inspection will expose acquisition evidence, while registries will expose the published artifact's metadata.

#### Generation decisions and coverage

Build data will record the global generation decision, including for packages with zero eligible subjects. Document presence and coverage will be derived through inspection. The existing build data will gain:

```go
type BuildData struct {
	SBOMGeneration *SBOMGeneration `json:"sbomGeneration,omitempty"`
}

type SBOMGeneration struct {
	Skipped bool `json:"skipped"`
}
```

New packages will record `skipped` explicitly. `true` will record the creator's decision to skip generation, while declared supplier inputs remain required. `false` will require generation for eligible subjects. Legacy packages with this field absent will have an unknown generation policy. This records builder intent, with execution assurance assessed through provenance.

Coverage will report generated and supplier presence separately for each eligible image and component, alongside the generation decision. An existence check will report whether any document is present. Missing expected generated documents will be package errors when generation is enabled.

### Registry publication

With `sbom-publish` enabled, deployment will publish generated and supplier documents for each selected image manifest into every applicable destination repository. Generated documents will receive deterministic wrappers using the local-input construction rules. Supplier artifacts and their referenced blobs will be copied byte for byte from the package.

Publication will preserve the packaged image graph and use native referrers or the standard tag fallback. Repeated publication will be idempotent, and fallback updates will preserve unrelated and concurrently added entries. Deployment will confirm publication and fail if confirmation fails.

### Test Plan

- Exercise platform normalization, variants, tag/pin membership, exact manifest references, pinned indexes across package architectures, nested indexes, partial mappings, imports, archives, and aliases. Invalid or ambiguous selections will fail creation.
- Verify supported formats and source declarations, including format-only discovery, empty OCI blocks, explicit types, and digest pins with custom types. Invalid inputs, unsupported phase-one OCI requests, and retrieval failures will produce explicit errors.
- Verify generated and supplier documents together and with generation skipped, including creation failures, conflicting aliases, identical payloads in distinct wrappers, and deduplicated acquisition evidence.
- Verify generated paths, deterministic wrappers, descriptor integrity, and exact upstream artifact preservation, including custom types and additional blobs. Changing external source annotations will preserve supplier artifact digests.
- Exercise both OCI discovery mechanisms, selector combinations, pagination, missing or ambiguous matches, subject/media-type mismatches, and malformed layouts.
- Verify image and SBOM inspection, document selection, separate coverage, explicit generation decisions, zero eligible subjects, unknown legacy policy, and actionable errors for missing or malformed resources.
- Deploy to multiple repositories with publication enabled, including repeated deployment, concurrent fallback updates, registry failures, and package-contained supplier sources. With the flag absent or disabled, ordinary image deployment will succeed and SBOM registry operations will remain gated.
- Verify resource preservation through inspection, copying, filtering, repackaging, and supported schema conversions in both feature states.

### Upgrade / Downgrade Strategy

New packages will carry a `BuildData.VersionRequirements` entry for the first release supporting their storage and discovery capabilities. Compatible releases will use `sbom-publish` as the operator's publication choice and support ordinary deployment with it disabled.

Legacy archive-backed and granular SBOM layouts will remain readable, retaining available provenance and an unknown generation policy where the decision was unrecorded.

### Version Skew Strategy

Native serialization and supported transformations will preserve generation decisions, supplier descriptor context, subjects, artifact/payload identities, and version requirements. Platform strings will retain their OS, architecture, and optional variant constraints.

Conversion will preserve direct supplier source selection and explicit artifact-type constraints, with defaults scoped to discovery. Image-level registry/daemon `source` and package-local acquisition `sources` will retain their existing meanings.

Older-schema companion definitions will follow [ZEP-0048](../0048-schema-update-process/README.md#new-package-compatibility), retaining the resource version requirement while the native definition and resources preserve the full semantics. Standalone conversion and repackaging will require a target capable of preserving this resource contract.

## Implementation History

- 2026-11-16: ZEP-0050 initial proposal drafted.
- 2026-11-16: Restructured the proposal around shared platform-aware image resolution and image-manifest SBOM associations.
- 2026-11-16: Established image SBOM ingestion and publication scope while retaining the existing component/file generation workflow.
- 2026-12-09: Revised after [implementation discussion](https://github.com/zarf-dev/zarf/pull/5758#discussion_r4851561370) to retain both inventories, derive discovery from packaged resources, preserve supplier artifacts in the OCI layout, use platform strings and direct supplier sources, and gate publication with `sbom-publish`.

## Drawbacks

Supplier artifacts add discovery and preservation work to image-layout consumers, including copying, filtering, archiving, garbage collection, and deployment. The storage split needs an inspection API and generated wrappers at publication time. Retaining both inventories adds scanner and storage costs, controlled through the existing generation-skip option.

## Alternatives

### Continue generating SBOMs exclusively with Syft

Syft provides the default scanner inventory. Supplier documents add release-specific context and application identities from their producers.

### Merge multiple SBOMs

Merging independently produced inventories requires reconciling component identities and relationships. Incorrect reconciliation can create false inventory or scanner findings. Upstream reconciliation keeps that policy with the inventory producer.

### Replace generation with supplier documents

Supplier replacement reduces scanning and storage costs. Retaining both documents preserves complementary inventories, while the generation-skip option lets authors control scanner work.

### Persist image and SBOM inventories in build data

Materialized `build.images` and `build.sboms` summaries would support definition-only queries but need synchronization during package transformations. Layout-backed inspection derives inventories from content, while build metadata records the generation decision.

### Publish SBOMs as unrelated files or tags

Sidecar files and tags provide filename- or tag-based access. Subject-bound artifacts associate documents with immutable image manifests and support discovery through native referrers or the standard tag fallback.

### Store every image SBOM in the package OCI layout

Storing generated documents as artifacts would unify image SBOM storage and move wrapper construction to creation. The proposed split preserves existing generated-resource paths and supplier artifact identities, with inspection presenting a unified view.

## Infrastructure Needed

Infrastructure with referrers support will be needed for testing as it is not available in distribution as of this proposal.
