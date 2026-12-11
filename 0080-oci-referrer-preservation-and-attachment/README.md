# ZEP-0080: OCI Referrer Preservation and Artifact Attachment

## Summary

Zarf will keep image attachments such as SBOMs, signatures, and provenance by default when packaging images. Authors can add local or remote artifacts and include Zarf-generated image SBOMs. Deployment will publish the packaged attachments alongside the images by default, and operators can skip publication when it is not needed.

## Motivation

Images and their release evidence need to remain available together when moved into disconnected environments.

Zarf will use a shared workflow to collect upstream artifacts and add author-supplied documents, so new artifact types can use the same package controls. Zarf and other tools can use the packaged documents for vulnerability scanning, signature verification, and policy checks.

### Goals

- Collect upstream OCI referrers by default and preserve their bytes and digests.
- Convert legacy Cosign signatures and attestations to supported OCI formats while keeping the originals.
- Accept local documents, remote OCI artifacts, and generated image SBOMs.
- Keep the index files needed to verify a selected platform image.
- Let users inspect attachments and retain them when packages are copied, filtered, or repackaged.
- Publish attachments with their images by default, with an operator opt-out.

## Proposal

Authors will configure attachments through `referrers`. The same fields can be set on an image or one of its platform manifests.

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

The index and arm64 manifest will keep upstream attachments. The amd64 manifest will include the local document and generated SBOM, with upstream discovery disabled. Both platforms will keep their existing generated files under `sboms/`.

### Subjects and image selection

An artifact's OCI `subject` identifies the manifest it is attached to. This can be an image manifest, a multi-platform index, or another artifact. Each has its own attachments. See the [OCI manifest](https://github.com/opencontainers/image-spec/blob/v1.1.1/manifest.md#image-manifest-property-descriptions) and [index](https://github.com/opencontainers/image-spec/blob/v1.1.1/image-index.md) specifications.

Tags will follow package architecture selection. An image-manifest digest will select that exact image. An explicit index-digest image reference will keep the index and all referenced images.

`images[].manifests[]` will select platform manifests using `os/architecture[/variant]` strings and optional digest constraints. Zarf will normalize platform names before matching. Invalid or ambiguous selections will fail creation.

Image-level additions will attach to the packaged image manifest or index. Platform-level additions will attach to that platform manifest. An addition can use `subject` to name another packaged manifest by digest, including an imported artifact or an index saved for verification.

#### Keeping indexes for verification

An image may be signed at its multi-platform index even when Zarf packages one platform. Zarf will keep the original index files and their attachments so a verifier can check that the selected image belongs to the signed index.

The image-level `omitUpstream` setting will control this collection. Zarf will save indexes read during platform selection, including nested indexes. Platform-level overrides will control attachments found directly on the platform manifest.

For example, an arm64 package can contain the arm64 image plus the index files and evidence needed to verify it. An explicit index-digest image reference will still include all referenced images.

### Referrer controls

| Field | Image-level behavior | Manifest-level behavior |
| --- | --- | --- |
| `omitUpstream` | Defaults to `false`. Controls upstream collection for the image and source indexes, and supplies the platform default. | Inherit when omitted, otherwise use the explicit value for direct platform attachments. |
| `includeGeneratedSBOM` | Defaults to `false`. Supplies the default for attaching each platform's generated SBOM. | Inherit or override the image setting. |
| `add` | Attach to the packaged image manifest or index. | Attach to this platform manifest. |

Upstream collection includes OCI referrers and legacy Cosign signatures and attestations. `omitUpstream: true` will skip their discovery and conversion. Generated SBOM inclusion and explicit additions, including remote inputs, will remain independent. Each `add` list applies to its declared target.

Collecting by default keeps newly published evidence with the release, while the opt-out lets authors limit package size or sensitive attachments.

An omitted platform-level `omitUpstream` will inherit the image setting. Explicit `false` will override an image-level `true`. Serialization and conversion will preserve that distinction.

When declarations share an image or artifact, Zarf will keep their collected attachments together and record all source locations.

### Additional artifacts

Each addition will select exactly one source. This lets authors include vendor-delivered files or organization-specific release evidence alongside discovered artifacts.

| Source | Required information | Creation behavior |
| --- | --- | --- |
| `local` | Nonempty `path`, `artifactType`, and payload `mediaType` | Wrap the file as an OCI artifact attached to the selected subject. |
| `oci` | Fully qualified `reference` pinned to an artifact manifest digest | Copy the artifact and its content unchanged. |

For local input, Zarf will use the original file bytes as one layer in an OCI manifest, with the declared types, selected subject, and [OCI empty JSON config](https://github.com/opencontainers/image-spec/blob/v1.1.1/manifest.md#guidance-for-an-empty-descriptor). The same file, types, and subject will produce the same wrapper.

An explicit `oci` input will need an existing subject matching the selected target. A missing or different subject will fail creation. Zarf will copy its types and content unchanged and use `omitUpstream` to decide whether to collect its attachments.

Zarf will check source declarations and the digests and sizes of copied content. Invalid input or a failed integrity check will stop creation.

### Generated image SBOMs

`includeGeneratedSBOM` will attach image SBOMs produced by the existing generation workflow. The generation and skip settings will continue to apply independently of upstream collection and explicit additions. This makes Zarf's inventory available to registry-based consumers while authors choose whether to store the additional OCI copy.

Zarf will use the [local-input wrapper](#additional-artifacts) with the original Syft JSON bytes and `application/vnd.syft+json` as both artifact and payload type. Its subject will be the final platform-manifest digest.

Generated files will remain under `sboms/` for existing consumers. An image-level setting will apply to the generated SBOMs of its platform manifests. Component SBOM generation and storage will stay as they are.

## Design Details

### Referrer capture

Zarf will use the native Referrers API when available and the standard referrers-tag fallback otherwise, following the [OCI distribution specification](https://github.com/opencontainers/distribution-spec/blob/v1.1.1/spec.md#listing-referrers). It will read every page, collect nested attachments, and copy the content needed by packaged images and artifacts. Source indexes kept for verification will use the [index-evidence format](#index-evidence-artifacts).

Discovery will use each subject's source repository. Zarf will deduplicate content by digest and keep its source locations. Limits on artifact count, transferred bytes, and traversal depth will bound collection. Lookup errors, missing required content, integrity failures, or exceeded limits will fail creation.

Attachments can change while an image digest stays the same. Each package will keep the set collected during creation. Recreating that set will require the recorded artifact digests or an immutable bundle prepared by the producer.

#### Legacy signatures and attestations

Zarf will also look for Cosign `.sig` and `.att` tags derived from each subject digest. A missing tag will mean an empty result. Found tags will be resolved to manifest digests. This is separate from the standard referrers-tag fallback. See [Cosign legacy storage](https://github.com/sigstore/cosign/blob/main/specs/SIGNATURE_SPEC.md#storage).

Objects with matching OCI subjects will be copied unchanged. Legacy objects will be converted to OCI referrers in formats supported by Cosign, after checking each entry's claimed target. Conversion lets older evidence use the same registry discovery and publication path as newer releases.

Zarf will keep the original manifests, configs, layers, and annotations byte for byte. Conversion will preserve every entry's signed payload, signatures, DSSE envelope, certificate chain, and bundled verification material. Keeping the originals also lets consumers audit the conversion.

Converted artifacts will get new manifest digests and record the original artifact digest and converter version. Their wrappers will link the evidence to the selected subject. Producer signatures will continue to cover the original signed payloads.

### Storage and inspection

Artifacts will be stored in the existing `images/` OCI layout and registered in its root `images/index.json`, as allowed by the [OCI layout specification](https://github.com/opencontainers/image-spec/blob/v1.1.1/image-layout.md#indexjson-file). Original image indexes and artifact manifests will keep their bytes and digests.

#### Index-evidence artifacts

Storing indexes as files keeps the signed index available while image downloads follow the package's platform selection. Zarf will wrap each saved index path in an artifact attached to the selected platform manifest:

| Part | Value |
| --- | --- |
| Artifact type | `application/vnd.zarf.image-index-evidence.v1` |
| Subject | The selected platform manifest |
| Config | OCI empty JSON config |
| Layers | Original index files, ordered from the outer index toward the selected platform |
| Layer media type | `application/octet-stream` |
| Layer annotation | `dev.zarf.evidence.original-media-type` records the original index media type |

Copying will treat these layers as files, while verification readers will parse them as indexes. Layer digests and sizes will match the original index bytes. The same subject and index path will produce the same artifact, and shared index files will be stored once.

#### Inspecting and copying packages

Layout descriptor annotations will record local paths, source repositories, discovery methods, and added or generated origins. Legacy objects will record their target and source tag. Converted artifacts will identify their originals. These records will stay outside original artifact manifests, preserving their digests. Identical artifacts will retain all their source records.

CLI and SDK inspection will show packaged images, attachments, saved indexes, and source details, and provide readers for their content. Copying, filtering, archiving, repackaging, and supported schema conversion will keep the attachments and index files needed by retained images, including legacy originals and converted artifacts. Shared content will remain available to every retained image that uses it.

### Publication

Deployment and resource mirroring will publish selected images and their OCI attachments using the packaged digests. Index signatures and provenance will keep their original subjects. Legacy originals will remain available in the package.

Complete indexes will be published with all referenced images. Saved index copies will be published as files inside index-evidence artifacts. Their attachments will keep the original index subject digests, as allowed by the [OCI publication contract](https://github.com/opencontainers/distribution-spec/blob/v1.1.1/spec.md#push).

A verifier that understands index-evidence artifacts will read the saved files and check the index signatures. Publishing the original index and all referenced images will support tools that fetch the index through the registry manifest endpoint.

Deployment and resource mirroring will publish attachments by default. Operators can skip publication with `--skip-referrers` on `zarf package deploy` and `zarf package mirror-resources`, and SDK callers will use the corresponding deploy and mirror option. Skipping publication reduces deployment time and avoids registry writes when the target environment does not need the attachments. Publication will cover all included OCI attachments, including converted legacy objects and saved indexes. While the [`referrers` feature](#feature-flag) is in development, publication will run only when the feature is enabled.

When publication is skipped, deployment will copy the selected images and their normal content and will report that packaged attachments were not published. Attachments will remain available for package inspection. Referrer checks, additional artifact uploads, and fallback-tag updates will run only when publication is enabled. Packages without attachments will deploy as they do today.

Publication errors will stop deployment or mirroring. Zarf will confirm publication. Repeated publication will reuse existing artifacts and referrer entries while preserving unrelated referrers. Fallback-index updates will require conditional writes or an enforced single-writer policy.

### Evidence consumption

Consumers will choose which documents to scan or verify and keep each document's identity and associated manifest with the result. Checksums and digests will check content integrity. Verification workflows will apply signer and trust policies.

A verifier using saved index files will:

1. Verify the signature or provenance for the original index digest using the configured trust policy and packaged verification material.
2. Check each index file's digest and size, including intermediate indexes.
3. Follow the index entries to the selected platform-manifest digest.
4. Check that this is the manifest being deployed.

### Compatibility and rollout

Upstream collection will be enabled by default, with `omitUpstream` as the opt-out. Authors will choose generated SBOM inclusion and explicit additions. Publication will be enabled by default, with `--skip-referrers` as the operator opt-out.

Packages will record the minimum Zarf version needed to read and preserve their attachments and saved indexes. Supported conversions will retain image and artifact digests, index files, source records, and links between original and converted artifacts.

#### Feature flag

The capability will be developed behind a single alpha `referrers` feature, disabled by default. CLI users will enable it with `--features=referrers=true`.

The feature will gate operations that produce or publish attachments:

| Operation | Feature disabled | Feature enabled |
| --- | --- | --- |
| Package creation | Zarf will not collect upstream attachments. A definition that declares `referrers` will fail with an error that names the feature. | Zarf will collect, add, and generate attachments as configured. |
| Deployment and resource mirroring | Zarf will deploy images without publishing attachments. `--skip-referrers` will be accepted and have no effect. | Zarf will publish attachments by default. Operators can skip publication with `--skip-referrers`. |

The feature will not gate preservation or inspection. Any Zarf version that understands attachments will keep them when copying, filtering, archiving, or repackaging packages, and will show them during inspection, whether or not the feature is enabled. A disabled feature will never remove attachments from an existing package.

At general availability, the feature will be retired. Upstream collection will then be enabled by default with `omitUpstream` as the opt-out, and publication will be enabled by default with `--skip-referrers` as the opt-out.

## Risks and Mitigations

- **Larger packages or sensitive evidence:** Collection limits and `omitUpstream` will give authors control over what is collected.
- **Wrong image association:** Creation will check imported subjects and resolve declared targets to packaged manifests.
- **Index handling:** Inspection and copying will distinguish complete image indexes from saved index files.
- **Loss during legacy conversion:** Zarf will keep originals, reject unsupported conversions, and verify compatibility with supported consumers.
- **Untrusted claims:** Source records will identify where evidence came from, and verification policies will determine whether to trust it.
- **Registry differences:** Publication will confirm attachments and use safe fallback-index updates. Because publication is enabled by default, a target registry that rejects artifact manifests or fallback-tag updates will stop deployment. The error will identify the registry and point operators to `--skip-referrers`.

## Test Plan

- Exercise platform selection, manifest and index references, nested indexes, and invalid or ambiguous selections.
- Verify default collection, inherited `omitUpstream`, explicit `true` opt-outs and `false` overrides, and separate image-index and platform settings.
- Package a selected platform with index-only signatures and provenance. Keep the required index files and verify offline with other platforms absent. Explicit index-digest references will retain all images.
- Exercise both OCI discovery mechanisms, pagination, nested attachments, unknown artifact types, changing attachment sets, duplicate evidence, and repository boundaries.
- Discover legacy `.sig` and `.att` objects, including missing and changing tags. Verify every original entry, payload, and verification record survives conversion, with repeatable output and source links.
- Verify converted signatures and attestations with supported Cosign consumers. Tampered signed material will fail verification. Unsupported or lossy conversions and mismatched target claims will fail creation.
- Verify local and pinned OCI additions, source validation, missing or mismatched subjects, exact bytes, and deterministic wrappers.
- Exercise generated SBOM inclusion defaults, inheritance, overrides, and skipped generation. Keep existing `sboms/` output and component behavior.
- Copy, filter, archive, repackage, and convert packages while retaining attachments, source links, and shared index files. Check that index-evidence layers are copied as files. Missing or modified index files and a different deployed manifest will fail verification.
- Exercise collection limits, missing required content, and integrity failures. Publish all attachment types to multiple repositories, including index evidence and complete indexes. Cover repeat publication, concurrent updates, registry failures, and deployment with and without `--skip-referrers`.
- With the `referrers` feature disabled, verify that creation rejects `referrers` declarations and skips collection, that deployment does not publish attachments, and that copying, filtering, and inspecting packages that contain attachments preserves and shows them.

## Drawbacks

Upstream collection adds registry requests and package data. Legacy conversion needs format-specific code and verifier testing. Saved indexes need supporting readers, and keeping SBOMs in both `sboms/` and the OCI layout can duplicate storage. Consumers will still need policies for selecting and trusting evidence.

## Alternatives

- **Explicit artifact selection:** Listing artifact digests gives authors precise control at the cost of more configuration.
- **Producer-curated bundles:** Producers can assemble immutable bundles containing images and their release evidence.
- **External staging:** Registry tools can prepare the content before packaging, with Zarf keeping it intact through package operations.
