# ZEP-0080: OCI Referrer Preservation and Artifact Attachment

## Summary

Zarf will capture upstream OCI referrers by default and allow package authors to include generated image SBOMs and attach additional artifacts to packaged images, indexes, and other artifacts. The resulting graph will be retained through package operations and optional registry publication while preserving existing artifact identities.

## Motivation

Container images are distributed alongside SBOMs, signatures, provenance, and other release evidence. Preserving those relationships makes the evidence available when images move into disconnected environments.

A shared transport mechanism will let authors retain upstream artifacts and add their own documents through the same package workflow. Consumers can then select evidence for vulnerability scanning, signature verification, or policy evaluation. Separately Zarf can utilize these artifacts as a basis for performing an operation - such as signature verification - on the resolved graph.

### Goals

- Capture discoverable upstream OCI referrers for selected packaged subjects by default.
- Accept additional local payloads and existing remote OCI artifacts.
- Include generated image SBOMs as referrers through an explicit content-selection field.
- Preserve upstream manifests, payloads, subjects, and digests.
- Provide graph-backed inspection and consistent preservation through package transformations.
- Publish retained artifacts alongside their subjects through an operator-controlled feature.

## Proposal

Authors will configure `referrers` at the image and platform-manifest levels. `omitUpstream` will control automatic capture of existing referrers, `includeGeneratedSBOM` will select generated image SBOMs for attachment, and `add` will declare additional artifacts. All three will contribute to the package's image OCI layout.

The following example illustrates the proposed authoring syntax. The digest values are illustrative, and the image reference identifies a multi-platform index.

```yaml
components:
  - name: application
    images:
      - name: registry.example/app@sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
        referrers:
          omitUpstream: false
          includeGeneratedSBOM: true
          add:
            - oci:
                reference: registry.example/evidence@sha256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
        manifests:
          - platform: linux/amd64
            referrers:
              omitUpstream: true
              add:
                - local:
                    path: ./sboms/app-amd64.spdx.json
                  artifactType: application/spdx+json
                  mediaType: application/spdx+json
          - platform: linux/arm64/v8
            referrers:
              includeGeneratedSBOM: false
```

The `linux/amd64` manifest will include generated and local SBOM referrers with upstream discovery disabled. The index and `linux/arm64/v8` manifest will preserve upstream referrers, while the arm64 generated SBOM will retain its existing `sboms/` representation.

### Subjects and image selection

An OCI `subject` is a descriptor identifying another manifest. It can identify a platform-specific image manifest, an image index, or another artifact's manifest. An attachment to an index is associated with that index digest. Platform manifests have their own referrer relationships. See the [OCI manifest](https://github.com/opencontainers/image-spec/blob/v1.1.1/manifest.md#image-manifest-property-descriptions) and [index](https://github.com/opencontainers/image-spec/blob/v1.1.1/image-index.md) specifications.

Existing image selection will establish the retained image graph. Tags will follow package architecture selection, manifest-digest references will retain the exact manifest, and index-digest references will retain the index and its members. Index-level evidence will require retention of its subject index.

`images[].manifests[]` will select platform-specific manifests using `os/architecture[/variant]` strings and optional manifest digest constraints. Zarf will normalize platforms before matching. Invalid constraints and ambiguous selections will fail creation.

Image-level additions will target the retained root of the image reference. Manifest-level additions will target the selected platform manifest. An addition may specify a `subject` digest to target another retained manifest, including an imported artifact. Zarf will resolve that digest to its packaged descriptor and validate the association before completing creation.

### Referrer controls

| Field | Image-level behavior | Manifest-level behavior |
| --- | --- | --- |
| `omitUpstream` | Defaults to `false`, capturing upstream referrers for the retained root and supplying the default for retained platform manifests. | Inherit when omitted, otherwise use the explicit boolean value. |
| `includeGeneratedSBOM` | Defaults to `false`. Supplies the inclusion default for generated SBOMs of retained platform manifests. | Inherit or override the image-level setting. |
| `add` | Attach the declared artifacts to the retained root. | Attach the declared artifacts to the selected manifest. |

Upstream referrers are existing artifacts automatically discovered for a selected subject. Setting `omitUpstream: true` will skip their discovery and capture. Explicit additions, including remote OCI inputs, and generated SBOM inclusion will remain independent. Each `add` list will apply only to its declared target.

An omitted manifest-level `omitUpstream` will inherit the image setting. Explicit `false` will enable capture even when the image setting is `true`. Validation, serialization, and conversion will preserve the distinction between omission and an explicit boolean value.

Upstream capture will be additive across declarations. Capture of a shared subject will contribute its artifacts to the shared content store, with acquisition locations retained for inspection.

### Additional artifacts

Each addition will select exactly one source.

| Source | Required information | Creation behavior |
| --- | --- | --- |
| `local` | Nonempty `path`, `artifactType`, and payload `mediaType` | Read the payload and construct a subject-bound OCI artifact. |
| `oci` | A fully qualified `reference` pinned to an artifact manifest digest | Import the artifact and its referenced content with their original identities. |

For local input, Zarf will preserve the payload bytes and construct an OCI image manifest with the selected subject, declared artifact type, one payload layer, and the [OCI empty JSON config](https://github.com/opencontainers/image-spec/blob/v1.1.1/manifest.md#guidance-for-an-empty-descriptor). Wrapper construction will be deterministic for the same subject, types, and payload. Remote documents can be supplied as existing OCI artifacts.

For OCI input, Zarf will validate the artifact's existing subject against the selected target. A mismatch will fail creation. Artifact types and payload media types will come from the imported descriptors. Imported OCI artifacts will use the effective `omitUpstream` setting to control discovery of their own referrers in their source repositories.

Zarf will validate source declarations, OCI structures, and descriptor integrity. Payload interpretation and trust assessment will be consumer operations. SBOM tools and signing tools can produce artifacts for this attachment mechanism.

### Generated image SBOMs

When `includeGeneratedSBOM` is enabled for a platform manifest, Zarf will add its generated SBOM to the OCI layout during creation. Existing generation settings will determine which documents are produced. Generation-skipped builds will continue applying `omitUpstream` and `add` while retaining their existing generation-skip behavior.

Zarf will wrap the generated Syft JSON bytes using the [local-input construction rules](#additional-artifacts), with `application/vnd.syft+json` as the artifact type and payload media type. Each wrapper will target the final platform-manifest digest described by the document. Wrapper construction will be deterministic for the same subject and payload.

Generated documents will remain available under `sboms/` for existing consumers. For an index, the image-level setting will apply to its retained platform manifests. Component SBOMs will retain their existing generation and storage workflow.

## Design Details

### Referrer capture

Subjects selected for upstream capture will seed discovery through the native OCI Referrers API or the standard referrers-tag fallback. Zarf will enumerate every page, follow referrer relationships recursively, and copy the required manifests, configs, layers, and index members. This will preserve attachments to artifacts, such as signatures targeting an SBOM manifest. Discovery follows the [OCI distribution contract](https://github.com/opencontainers/distribution-spec/blob/v1.1.1/spec.md#listing-referrers).

Discovery will use the source repository associated with each retained subject. Repeated encounters will be deduplicated by digest while retaining their acquisition locations. Limits on artifact count, transferred bytes, and traversal depth will bound the work. Discovery failures, unavailable referenced content, integrity failures, and exceeded limits will fail creation.

An image digest fixes image content while its referrer set can continue to change. The package will retain the artifact set observed during creation. Repeated use of that package will use the captured content. Recreating the same set will require its captured descriptors or a producer-curated immutable bundle.

The discovery boundary will cover OCI subject relationships exposed by the configured source repositories. Legacy digest-tag conventions and alternate artifact repositories will require explicit discovery adapters or artifact declarations.

### Storage and inspection

Zarf will store artifact manifests and blobs in the existing `images/` OCI layout. Retained artifact roots will be registered in the package-level `images/index.json`, which supports auxiliary descriptors under the [OCI layout specification](https://github.com/opencontainers/image-spec/blob/v1.1.1/image-layout.md#indexjson-file). Upstream image indexes and artifact manifests will retain their exact bytes and digests.

Package-local descriptor annotations will carry acquisition and origin context, including local paths, resolved source repositories, and whether artifacts were discovered, explicitly added, or generated. Identical artifacts will share content-addressed storage while retaining all applicable origins. Context will remain external to immutable upstream artifacts. Inspection will derive identities and subject relationships from the layout and expose their provenance alongside them.

CLI and SDK inspection will distinguish runnable images from attached artifacts and provide readers for selected payloads. Archiving, copying, filtering, repackaging, and supported conversions will preserve the artifacts associated with retained subjects, including nested attachments. A shared artifact will remain reachable for every retained subject that uses it.

### Publication

Deployment and resource mirroring will use a shared publication path for the retained graph. For each selected image destination, Zarf will publish the applicable subjects and artifacts with their existing digests and register their referrer relationships. Publication will read the captured content from the package.

The `referrers-publish` feature will start at alpha and be disabled by default. CLI operators will enable it with `--features=referrers-publish=true`, and SDK callers will use the same feature setting. When enabled, it will publish the additional graph, covering preserved artifacts, explicit additions, and included generated image SBOMs.

With the feature absent or disabled, deployment will follow the existing image path, including content referenced by retained image indexes and manifests. Captured referrers will remain available for inspection. Additional referrer capability checks, artifact uploads, and fallback-tag updates will run within the enabled publication path.

Enabled publication will require confirmation of the resulting referrer relationships. Failures will stop the operation. Repeated publication will be idempotent and preserve unrelated destination referrers. Safe fallback-index updates will require conditional writes or an enforced single-writer policy.

### Evidence consumption

Consumers will choose which evidence to scan or verify and retain its document and subject attribution. Checksums and digests will establish content integrity. Verification workflows and consumer policies will assess signer trust and payload claims.

### Compatibility and rollout

Creation will capture upstream referrers by default, with `omitUpstream` providing an opt-out. Generated SBOM inclusion and explicit additions will opt creation into their respective behaviors. Publication will remain an operator choice applied at deployment or mirroring time.

Packages using the artifact graph will record the minimum Zarf version required to read and preserve it. Compatible versions will support ordinary image deployment with publication disabled. Supported package transformations will retain subjects, artifact identities, acquisition context, and resource version requirements.

## Risks and Mitigations

- **Unexpected package growth or sensitive evidence:** Upstream capture will be bounded by resource limits and visible through artifact inspection. Authors can opt out with `omitUpstream: true`.
- **Changing upstream attachments:** Packages will retain resolved artifact identities and their acquisition context, providing a fixed captured set for deployment.
- **Incorrect subject association:** Creation will validate imported subjects and resolve explicit targets against the retained graph. Locally constructed wrappers will record the author's selected association.
- **Confusion between preservation and trust:** Inspection will expose source evidence, while verification and scanning policies will evaluate its suitability.
- **Destination interoperability:** Publication will exercise native referrers and safe fallback behavior, confirm relationships, and preserve concurrent destination entries.

## Test Plan

- Exercise manifest and index subjects, platform normalization, root targeting, inherited defaults, explicit overrides, and shared subjects.
- Verify default upstream capture, inherited `omitUpstream` settings, explicit `true` opt-outs, and explicit `false` overrides. Confirm explicit additions remain available when upstream capture is omitted.
- Capture direct and nested referrers through both discovery mechanisms, including pagination, shared content, changing attachment sets, and unknown artifact types.
- Import pinned OCI artifacts and wrap local payloads. Verify source validation, explicit subject resolution, mismatch errors, deterministic construction, and exact byte preservation.
- Exercise default-disabled generated SBOM inclusion, image-level inheritance, and manifest overrides independently of `omitUpstream` and additions. Verify exact payloads, deterministic wrappers, platform subjects, retained `sboms/` output, generation-skipped builds, and existing component behavior.
- Inspect images and artifacts separately and verify identity, acquisition context, and graph preservation through copying, filtering, archiving, repackaging, and conversion.
- Exercise discovery failures, unavailable content, descriptor mismatches, and resource limits with explicit creation errors.
- Publish preserved, added, and generated artifacts to multiple repositories with native and fallback discovery, repeated operations, concurrent destination changes, and publication failures. Verify ordinary image operations with the publication feature absent or disabled.

## Drawbacks

Default upstream capture adds discovery and storage work to package creation. Captured evidence can increase package size, and upstream attachment changes can alter newly created packages. Including generated image SBOMs adds wrapper metadata and can duplicate payload storage alongside `sboms/`. Image-layout consumers will need to preserve auxiliary artifacts and distinguish them from runnable images. Payload interpretation will continue to depend on consumer support and policy.

## Alternatives

- **Explicit artifact selection:** Authors can enumerate artifact digests to curate a bounded evidence set. This provides precise inputs and increases configuration work.
- **Producer-curated bundles:** Producers can assemble immutable OCI bundles containing the image and its release evidence. Zarf can preserve the declared graph, with bundle assembly owned by the producer.
- **External staging:** Registry tools can prepare a curated graph before packaging. Zarf will still need graph-preserving package operations to carry that content into disconnected environments.
