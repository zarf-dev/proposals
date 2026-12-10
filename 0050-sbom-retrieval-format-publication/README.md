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

- Associate each supplier document with a platform-specific image manifest selected through an unambiguous mapping or immutable pin.
- Accept directly encoded JSON documents from local files and OCI artifact layers.
- Preserve generated and supplier inventories as independent documents, with reconciliation and enrichment performed by their producers before packaging.
- Retain the existing component/file generation workflow and its eligibility rules.

## Proposal

Authors declare supplier SBOMs under `images[].manifests[]`, alongside the target platform and optional image digest pin. Zarf packages the accepted documents and publishes image SBOMs with their corresponding images.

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

`manifests[]` provides platform-specific digest constraints and SBOM associations for these images. Each entry requires a `platform` string in the established `os/architecture[/variant]` form, such as `linux/amd64`, `linux/arm64`, or `linux/arm64/v8`. OS and architecture must both be explicit and nonempty.

Parse and normalize strings with established container-platform rules, such as those provided by [containerd/platforms](https://github.com/containerd/platforms), into structured OCI platform values internally. Normalize equivalent OS/architecture aliases, such as `linux/x86_64` and `linux/amd64`, before validation and matching.

The optional `digest` identifies an image manifest, distinct from an index digest. A supplied pin must match the normalized OS/architecture constraint. An unpinned declaration must resolve to exactly one retained image manifest after those constraints are applied.

For tag-based registry references, an applicable explicit pin selects the immutable image manifest from the same repository, and the tag must identify that manifest directly or through a nested index. A mismatch fails creation. For digest-based references, a declaration must match the referenced image manifest or a manifest reachable through the referenced index. A conflicting platform or digest fails package creation.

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

**Mitigation:** Resolve the platform declaration to the final packaged image manifest and validate its platform. For OCI sources, require the supplier artifact's subject to identify that exact manifest. For local documents, construct an artifact whose subject identifies that manifest.

#### Mutable image references

**Risk:** Mutable tags may resolve to different image content across package creations.

**Mitigation:** Authors can reference an immutable manifest or image index. Tag-based manifest pins must remain members of the tag. Inspection reports the identities retained in each package.

#### SBOM correctness and completeness

**Risk:** A supplier SBOM may be validly encoded and correctly associated with an image while still being incomplete, inaccurate, or intentionally misleading. Consumers must evaluate inventory accuracy and completeness as separate properties.

**Mitigation:** Preserve supplier bytes and source evidence while retaining normal scanner generation as a separate document. Zarf validates encoding, descriptor integrity, and wrapper-to-image binding. Generated documents provide build evidence, while downstream consumers apply their own execution-assurance, trust, and completeness policies.

#### Registry publication failure

**Risk:** Target registries have different referrer capabilities, and concurrent publishers may update the same fallback index.

**Mitigation:** Require confirmed publication and preserve existing referrer entries, including during concurrent fallback-index updates.

## Design Details

### Delivery Phases

#### Phase 1: Accept local SBOM sources

Accept local supplier image SBOMs through `sbom.local` and construct their subject-bound artifacts in `images/`, while retaining normal generated image/component documents under `sboms/`. Update inspection and package copy/filter behavior together to preserve and expose every accepted document. This phase reports explicit capability errors for OCI and format-only supplier declarations.

#### Phase 2: Retrieve SBOMs from OCI sources

Add registry retrieval through `sbom.oci` and format-only supplier declarations, including default artifact-type discovery, explicit type overrides, pinned retrieval, and the referrers-tag discovery fallback. Preserve accepted upstream artifact identities and all referenced blobs byte for byte.

#### Phase 3: Publish SBOMs with images

Introduce the default-disabled `sbom-publish` feature around deployment-time publication of generated and supplier image SBOMs. When enabled, construct wrappers for generated documents and copy the exact stored supplier artifacts. Support both native referrer registration and safe referrers-tag publication, including explicit supplier enumeration and confirmation of publication.

### Feature gate and rollout

A valid supplier declaration opts package creation into supplier ingestion. Creation validates the declaration and executes the source behavior supported by that release.

The `sbom-publish` feature controls all deployment-time image SBOM publication, covering generated and supplier documents. It starts at alpha and is disabled by default. Operators enable it with `--features=sbom-publish=true`. CLI and SDK callers use the same feature setting.

| `sbom-publish` | Deployment behavior |
| --- | --- |
| Absent or disabled | Follow the existing image deployment path and retain packaged SBOMs for inspection. |
| Enabled | Publish available generated and supplier image SBOMs for the deployed images and confirm the result. |

Deployment evaluates the flag before entering the SBOM publication path, including registry referrer capability checks and artifact uploads. Valid packages containing generated, supplier, or mixed SBOM documents complete the existing image deployment path in that state.

Supplier declarations select packaged content, and the deployment feature setting selects publication behavior. Package version requirements describe the storage and discovery capabilities needed to read and preserve that content. Creation and deployment apply these decisions at their respective stages.

Graduation of the publication feature requires registry interoperability through native referrers and safe fallback updates, repeatable publication, exact artifact preservation, and exercised failure recovery. Default changes follow the feature lifecycle in ZEP-0035.

### SBOM selection

#### Image SBOM sources

An optional `sbom` declaration requires a supported `format` and may contain at most one direct source block:

- `local.path` selects a local SBOM document. The path must be nonempty.
- `oci` selects an SBOM artifact in the image repository, using optional `artifactType` and `digest` selectors.

Source selection uses the direct `local` or `oci` object when supplied and defaults to OCI referrer discovery when both fields are absent. An empty `oci: {}` selects that default explicitly. Validate the format, source-object types, and explicit paths/selectors before resolving defaults.

A manifest using generation alone omits `sbom`. A format-only `sbom` declaration requests supplier retrieval in that format. Missing, ambiguous, unsupported, or invalid supplier input fails creation.

For every retained platform-specific image, Zarf generates a document through the current Syft integration unless the existing SBOM-skip option is enabled. Retrieve, validate, and package every declared supplier document alongside the generated output, including in generation-skipped builds. Generation or supplier-input failures stop creation. Component generation follows its existing eligibility and skip rules.

Declarations for aliases resolving to the same image manifest must agree on supplier document format and payload digest. Conflicts fail package creation. Identical supplier documents form one logical document with all distinct source locations retained. Preserve each distinct accepted OCI wrapper by artifact digest. Generated and supplier documents retain independent identities even when their payload bytes match.

#### Document acceptance

Zarf requires successful format-specific decoding before accepting a supplier document. Decoding establishes structural acceptance and may extract format/version metadata. Package creation preserves the original document bytes in their declared format. Any source retrieval or validation failure stops creation.

#### OCI referrer selection

An OCI referrer source requires an artifact in the image repository whose `subject` identifies the resolved platform-specific image manifest. Unpinned discovery uses the OCI Referrers API when available and the standard referrers-tag mechanism otherwise.

Resolve source defaults before OCI selection. Unpinned discovery uses an explicit `sbom.oci.artifactType` or the format's default artifact type from the mapping below. Digest-pinned retrieval derives its artifact-type constraint from an explicit `sbom.oci.artifactType`. Track discovery defaults and authored constraints separately so conversion preserves the selected retrieval behavior.

| OCI selectors | Required behavior |
| --- | --- |
| Default discovery, including a format-only declaration or `oci: {}` | Discover referrers using the format's default artifact type and require exactly one matching artifact. |
| `artifactType` only | Discover referrers using the explicit exact artifact type and require exactly one matching artifact. |
| `digest` only | Retrieve the exact artifact manifest by digest and validate its subject and selected document payload. |
| Both | Retrieve the pinned artifact manifest and require its artifact type to match the explicit `artifactType`. |

`sbom.oci.digest` identifies the artifact manifest, distinct from the image manifest and SBOM payload digests. `artifactType` selects or constrains the artifact. The layer descriptor's `mediaType` selects its document payload, and `sbom.format` selects the decoder. Native Referrers API discovery and the standard referrers-tag fallback implement the same OCI source contract.

The following example pins the source by artifact digest alone. A custom upstream artifact type is permitted as long as the image subject and selected document payload satisfy validation. The digest is illustrative.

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

The artifact must contain exactly one layer matching the media type for the declared format. Zarf verifies the selected payload's descriptor digest and size, then applies the [document acceptance](#document-acceptance) requirements. An unsupported artifact layout or zero or multiple matching layers fails package creation. Artifact-type matching follows OCI discovery semantics, using the config media type when the artifact's explicit `artifactType` is absent.

Unpinned discovery requires exactly one artifact matching the requested type, with the same uniqueness rule through either discovery mechanism. A missing or ambiguous match fails creation.

For an accepted OCI source, retain the exact artifact manifest bytes, config, and all referenced payload blobs. Verify descriptor digests and sizes as content is copied. Store package-local context on the external layout descriptor.

### Storage, discovery, and provenance

#### Resolved image discovery

`zarf package inspect images` and the corresponding SDK operation provide a resolved-image view derived from the packaged definition and image OCI graph. Each distinct component/reference association exposes its retained platform-specific manifest digests and platforms, including archive-selected images, aliases, and all retained members of a pinned index. Inspection reads those identities from packaged metadata.

The definition provides component/reference associations. Layout descriptors and, where necessary, image configs provide final manifest identities and platforms. Traversal follows nested indexes and classifies runnable container images and auxiliary artifacts. The image view reports runnable image associations, and the SBOM view includes the registered supplier artifacts.

#### Supplier artifacts in the image layout

Store supplier image documents as OCI image-manifest artifacts in the existing `images/` OCI layout. Each artifact's `subject` identifies a final packaged platform-specific image manifest. Validate that subject against the packaged image graph.

For local input, construct a deterministic artifact with the document as one directly encoded layer. Use the format's payload media type from the [selection table](#oci-referrer-selection) as both `artifactType` and layer media type, and use the OCI empty JSON config descriptor:

```json
{
  "mediaType": "application/vnd.oci.empty.v1+json",
  "digest": "sha256:44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a",
  "size": 2
}
```

Store the referenced `{}` config blob as well. Construct the wrapper deterministically from the subject, format, and payload so repeated packaging produces the same artifact. Generated-image publication uses the same construction rules. Accepted upstream artifacts retain their original manifests, referenced blobs, digests, and artifact types, including custom types.

Register every accepted supplier artifact as an auxiliary descriptor in the layout's root `images/index.json`. Updating this package-level index preserves the exact upstream image-index and image-manifest blobs it references. The [OCI layout specification](https://github.com/opencontainers/image-spec/blob/v1.1.1/image-layout.md#indexjson-file) permits auxiliary descriptors at this entry point.

Discover supplier artifacts by enumerating registered root descriptors and matching their subjects, or through an equivalent predecessor lookup. Register each accepted artifact at the layout root so inspection and package operations can find and preserve it.

#### Package-local supplier context

The supplier descriptor in the layout root carries the following package-local annotations:

| Annotation | Value |
| --- | --- |
| `dev.zarf.resource.kind` | `sbom`, identifying an intentionally packaged supplier document |
| `dev.zarf.sbom.format` | The declared supported format, selecting the document layer within the unchanged artifact |
| `dev.zarf.sbom.sources` | A JSON-encoded nonempty array of acquisition locations |

Each acquisition location contains exactly one of `local` or `oci`. A local entry records the original supplier `path`. An OCI entry records the actual resolved `repository`, including any registry override. The root descriptor supplies the immutable artifact digest, and the selected format identifies exactly one accepted payload layer. Together these values preserve the resolved acquisition result for mutable supplier selectors.

The following supplier descriptor excerpt uses illustrative digest and size values.

```yaml
mediaType: application/vnd.oci.image.manifest.v1+json
digest: sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
size: 1234
annotations:
  dev.zarf.resource.kind: sbom
  dev.zarf.sbom.format: cyclonedx-json
  dev.zarf.sbom.sources: '[{"oci":{"repository":"registry.example/app"}}]'
```

Merge acquisition locations when aliases select the same artifact. When identical supplier payloads arrive in distinct immutable wrappers, retain each wrapper and its acquisition evidence and expose them as representations of the same logical supplier document.

External descriptor annotations are part of the package layout index, while the referenced supplier artifact retains its original digest. Preserve this context through package archiving, copying, partial metadata reads, and supported conversions. Package inspection provides acquisition evidence, and the destination registry exposes the metadata contained in the published artifact.

#### Generation decisions and coverage

Build data records the explicit global generation decision. Resource inspection derives document presence and coverage. The decision records builder intent when different invocations can produce the same resources, such as a package with zero eligible subjects. This distinguishes intentional omission from missing expected output. Add the following field to the existing build data:

```go
type BuildData struct {
	SBOMGeneration *SBOMGeneration `json:"sbomGeneration,omitempty"`
}

type SBOMGeneration struct {
	Skipped bool `json:"skipped"`
}
```

New creation records `skipped` explicitly. A value of `true` records the creator's decision to disable generation while retaining declared supplier inputs. A value of `false` requires normal generation for eligible subjects. Absent legacy metadata carries an unknown generation policy. Treat this field as a builder claim and assess execution assurance through the package's provenance.

```yaml
build:
  sbomGeneration:
    skipped: false
```

Image coverage compares eligible subjects from the resolved-image view with actual generated and supplier documents. Component coverage follows existing file-generation eligibility. Report generated and supplier presence separately for every eligible subject, together with the generation-skip decision. An existence predicate reports the presence of at least one document, and the coverage view reports presence per subject.

With generation enabled, a missing expected generated document is a package error. With generation skipped, declared supplier documents remain mandatory, and the coverage view reports subjects with absent generated or supplier documents. Coverage measures resource presence. Consumers evaluate execution assurance, inventory accuracy, and completeness using the available documents and provenance.

### Registry publication

Deployment preserves the packaged image graph, including retained indexes and their members. When `sbom-publish` is enabled, find generated and supplier documents for each selected deployed image by final image-manifest digest. Publish them into every applicable destination repository and confirm the result.

For generated image documents, construct deterministic subject-bound artifacts using the canonical format/media-type mapping and empty config. For supplier documents, copy each distinct stored artifact and all referenced content byte for byte. Deployment reads payloads from the package, and identical resulting artifacts are published once by digest.

### Test Plan

- Exercise tag-based platform resolution and tag/pin membership checks, exact image-manifest references, full index-digest preservation despite package architecture, nested indexes, partial mappings, invalid membership, ambiguous OS/architecture pairs, component imports, archives, and aliases.
- Verify the derived image view against packaged descriptors and configs, including generation-skipped builds and shared component/reference associations. Classify runnable images and auxiliary artifacts correctly in each inspection view.
- Verify all supported supplier formats and exact payload bytes. Generation-enabled builds retain generated and supplier documents together. Generation-skipped builds retain declared supplier documents. Supplier retrieval failures and generation failures must stop creation.
- Exercise omitted `sbom`, format-only declarations, explicit local sources, and empty/explicit OCI blocks. Verify each format's discovery default, explicit type overrides, and digest-only pins with custom artifact types. Reject conflicting source blocks, missing/unsupported formats, null blocks, empty explicit paths/selectors, and malformed input before defaulting. Supplier discovery failures and unsupported phase-one OCI requests must produce explicit errors.
- Cover conflicting alias declarations, identical supplier payloads in distinct OCI wrappers, deduplicated acquisition locations, and generated/supplier documents with identical bytes. Preserve all distinct accepted upstream artifact identities.
- Verify generated image digest-based paths and existing component paths, subject matching, empty-config blob identity, deterministic local/generated wrappers, and supported format/media-type mappings.
- Register supplier descriptors at the layout root and verify exact upstream image/index and supplier manifest identities. Cover existing annotations, custom artifact types, config blobs, and additional referenced layers. Verify that supplier artifact digests remain stable when package-local source annotations change.
- Exercise both OCI discovery mechanisms and every selector combination, pagination, artifact/payload ambiguity, subject and media-type mismatches, unsupported wrappers, and descriptor integrity failures.
- Inspect the union of generated and supplier resources with subject, origin, and explicit document selections. Reject malformed supplier metadata, invalid paths, conflicting mappings, missing blobs, and incomplete enumeration with actionable errors.
- Verify explicit generation decisions, empty document sets for ineligible subjects, separate generated/supplier coverage, and unknown legacy generation policy. Distinguish enabled and skipped builds for packages with zero eligible subjects.
- Enable `sbom-publish` and deploy to multiple repositories, preserving index identities and publishing both document categories with exact subjects and payloads. Repeated deployment must preserve artifact identities and unrelated referrers. Exercise deployment with the original supplier sources unavailable.
- Enable publication and exercise native and fallback failures and concurrent fallback updates. Multiple published artifacts of the same type must produce an ambiguity error for unpinned retrieval.
- Verify that inspection, copying, filtering, and repackaging preserve the resource contract for both feature states. Exercise registry publication failures with the flag enabled and ordinary image deployment against the same registry with the flag absent or disabled.

### Upgrade / Downgrade Strategy

New packages carry a `BuildData.VersionRequirements` entry for the first Zarf release that understands and preserves the storage and discovery behavior they use. Deployment validates those resource compatibility requirements and applies `sbom-publish` as the operator's publication choice. Releases supporting the resource format can perform ordinary image deployment with the feature disabled, including for supplier-bearing packages.

Discovery supports [legacy packages](#unified-inspection-and-legacy-packages) through their package API and resource-layout conventions. Existing generated-resource layouts remain readable, and conversion retains their available provenance and unknown generation policy. Third-party consumers adopt the discovery/coverage contract and evaluate package version requirements.

### Version Skew Strategy

This feature extends the v1beta1 authoring/build schema and the package resource contract. Native serialization and supported package transformations preserve generation decisions, supplier descriptor annotations, image subjects, artifact/payload identities, and version requirements. Packaged resources provide the authoritative content identities.

The authored `manifests[].platform` field uses a string, and implementations may use structured OCI platform types internally. Serialization and conversion preserve the declared OS, architecture, and variant constraint, including the distinction between an omitted and explicit variant.

Supplier-source authoring uses the direct `sbom.local` and `sbom.oci` fields. Conversion preserves explicit source selection and authored artifact-type constraints. Discovery defaults remain scoped to discovery requests. Image-level registry/daemon `source` and package-local acquisition `sources` retain their respective meanings.

Automatic older-schema companion definitions follow [ZEP-0048](../0048-schema-update-process/README.md#new-package-compatibility). They present the fields supported by the older API while the authoritative native definition and package resources retain the complete semantics. Every companion retains the resource compatibility version requirement. Explicit standalone conversion and repackaging require a target that preserves resource discovery, artifact and payload identities, provenance, and the generation decision. Reject targets with insufficient representational capabilities.

## Implementation History

- 2026-11-16: ZEP-0050 initial proposal drafted.
- 2026-11-16: Restructured the proposal around shared platform-aware image resolution and image-manifest SBOM associations.
- 2026-11-16: Established image SBOM ingestion and publication scope while retaining the existing component/file generation workflow.
- 2026-12-09: Revised after [implementation discussion](https://github.com/zarf-dev/zarf/pull/5758#discussion_r4851561370): retain generated and supplier documents together, derive inventories from the layout, and preserve supplier artifact identities in the image OCI layout with context on external root descriptors.
- 2026-12-09: Migrated authored platforms to standard `os/architecture[/variant]` strings with explicit OS/architecture, normalized matching, and structured OCI values retained internally.
- 2026-12-09: Flattened supplier sources to `sbom.local` and `sbom.oci`, defaulted format-only declarations to OCI discovery, and kept default artifact types separate from explicit constraints on digest-pinned retrieval.
- 2026-12-09: Made supplier declarations the create-time opt-in and introduced an alpha `sbom-publish` gate controlling all image SBOM publication. Its absent/disabled state follows the existing image deployment path, and its enabled state publishes generated and supplier image documents.

## Drawbacks

This adds supplier artifacts to an image layout whose consumers previously focused on image content. Inspection, copy/filter operations, archiving, garbage collection, and deployment must distinguish and preserve those artifacts. The hybrid storage requires two discovery paths behind one supported API, and publication constructs wrappers for generated documents. Retaining generation alongside suppliers carries scanner cost and additional document storage. The existing generation-skip option controls that work. Package inspection provides acquisition evidence, and destination referrer discovery exposes the published artifact metadata.

## Alternatives

### Continue generating SBOMs exclusively with Syft

Syft remains the default generator, but exclusive generation discards an application producer's inventory and cannot reliably infer every primary application identity.

### Merge multiple SBOMs

Merging independently produced inventories requires reconciling component identities and relationships. Incorrect reconciliation can create false inventory or scanner findings. Upstream reconciliation keeps that policy with the inventory producer.

### Replace generation with supplier documents

A supplier-replacement workflow reduces scanning work and document storage. Retaining generated and supplier documents together preserves the scanner baseline and producer inventory as distinct evidence. The generation-skip option gives authors an explicit choice over scanner work.

### Persist image and SBOM inventories in build data

Materialized `build.images` and `build.sboms` summaries would support definition-only queries and require synchronization with the package graph during every transformation. Layout-backed inspection derives its query results from the packaged resources. Build metadata records generation decisions, and supplier descriptors retain acquisition evidence.

### Publish SBOMs as unrelated files or tags

Sidecar files and tag-based publication make documents addressable through filenames or mutable references. Subject-bound OCI artifacts associate each document with its immutable image manifest. Native referrers and the standard referrers-tag fallback provide discovery across registry implementations.

### Store every image SBOM in the package OCI layout

Storing generated documents as artifacts as well would give both document categories the same physical representation and avoid constructing generated wrappers during publication. It would also migrate existing generated resources and require new storage conventions for component documents if the layout were to become the sole SBOM store.

The proposal keeps generated Syft JSON resources under `sboms/` and uses OCI artifacts for supplier image documents. This preserves the existing generated-resource model while retaining upstream supplier artifact identities. Inspection API's hide the physical split from consumers.

## Infrastructure Needed

Infrastructure with referrers support will be needed for testing as it is not available in distribution as of this proposal.
