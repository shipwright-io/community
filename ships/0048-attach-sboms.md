<!--
Copyright The Shipwright Contributors

SPDX-License-Identifier: Apache-2.0
-->

---
title: attach-sboms-to-container-images
authors:
  - "@Yashh56"
reviewers:
  - TBD
approvers:
  - TBD
creation-date: 2026-12-21
last-updated: 2026-12-21
status: provisional
see-also:
  - "https://github.com/shipwright-io/build/issues/2084"
  - "/ships/0026-shipwright-managed-push.md"
  - "/ships/0033-build-output-vulnerability-scanning.md"
replaces: []
superseded-by: []
---

# SHIP-0048 Attach SBOMs to Container Images

## Release Signoff Checklist

- [ ] Enhancement is `implementable`
- [ ] Design details are appropriately documented from clear requirements
- [ ] Test plan is defined
- [ ] Graduation criteria for dev preview, tech preview, GA
- [ ] User-facing documentation is created in [docs](/docs/)

## Open Questions

Each question comes with the answer I'd suggest, so reviewers can simply agree or push back.

1. **What if the registry doesn't support the OCI 1.1 Referrers API?** I suggest using the tag-based fallback from the OCI spec. The `go-containerregistry` version we vendor (v0.22.1) already does this when it pushes a manifest with a `subject`: it checks the referrers endpoint and, if the registry doesn't return `200 OK`, updates the `sha256-<hex>` fallback tag (`defaultReferrersTagFallback = true`). There is nothing for Shipwright to configure in the first version. The catch is that the fallback tag is updated with a read-then-write, so two builds that produce the same digest at the same time can overwrite each other on such a registry. We should document that.
2. **Should we validate the SBOM contents?** I suggest not. Shipwright treats the file as opaque bytes and only checks that it is a regular, non-empty file under a size limit. Validating SPDX or CycloneDX would pull format libraries into `image-processing`, and it cuts against the idea that Shipwright doesn't care how the SBOM was made.
3. **What about multi-platform images?** I suggest one SBOM attached to the image index for now. Per-platform SBOMs can come later.
4. **What if attaching fails?** I suggest failing the `BuildRun`. People who ask for SBOMs usually need them, so a green build should mean the SBOM is there. A best-effort mode can be added later if someone wants it.
5. **What about files in the SBOM directory that we don't recognize?** I suggest logging a warning and skipping them, since a strategy might leave other files around. Reviewers might prefer failing here to stay consistent with question 4.

## Summary

Build strategies will be able to write an SBOM (SPDX or CycloneDX) to a directory that Shipwright provides, and Shipwright will attach it to the image it pushes, using the OCI Referrers API and the push credentials the build already has. The SBOM then shows up when you run `oras discover` against the image digest, and its digest is recorded in the `BuildRun` status.

Shipwright does not generate SBOMs. The strategy does, with whatever tool fits its ecosystem, ideally close to compilation. Shipwright takes care of the part every strategy would otherwise repeat: authentication, TLS settings, and packaging and pushing the OCI artifact.

## Motivation

Regulated industries increasingly require an SBOM for every image they ship. Today Shipwright has no way to tie an SBOM produced during a build to the resulting image. Teams either push SBOM artifacts by hand from every custom strategy, which means copying registry auth, TLS and `--insecure` handling around, or they run a scanner against the finished image.

Scanning the finished image is the weaker option. It cannot see build-time dependencies, statically linked libraries or much of what is in a distroless image, which is why [#2084](https://github.com/shipwright-io/build/issues/2084) asks for the SBOM to come from the build itself. Since `image-processing` already deals with registry credentials, TLS, digests, and both the `TaskRun` and `PipelineRun` execution paths, it is the natural place to attach the result.

### Goals

- Any `BuildStrategy` or `ClusterBuildStrategy` can produce an SBOM through one simple, tool-independent contract.
- Shipwright attaches it to the pushed image digest via the OCI 1.1 Referrers API, reusing `spec.output.pushSecret` and the `--insecure` setting.
- It works for both `TaskRun` and `PipelineRun`, and for both Shipwright-managed and strategy-managed pushes.
- The attached SBOM's digest and type are visible in `BuildRun.Status.Output`.
- Builds and strategies that don't use the feature behave exactly as before.

### Non-Goals

- Bundling an SBOM generator (Syft, Trivy or anything else) in Shipwright.
- Signing or attesting SBOMs with Cosign, Sigstore or in-toto.
- Storing SBOM contents in the `BuildRun` status. They can be megabytes. Only the digest and type are recorded.
- Changing how vulnerability scanning works.
- Custom artifact types and per-platform SBOMs in the first version.

## Proposal

### User Stories

#### Story 1: Strategy author

As a strategy author, I write an SPDX or CycloneDX file to a directory Shipwright gives me and move on. I don't deal with registry credentials or the Referrers API.

#### Story 2: Platform engineer

As a platform engineer in a regulated organization, I want strategies such as `ko`, `buildpacks-v3` or `buildah` to emit SBOMs from their own build tooling, so that compliance checks can find an accurate SBOM by querying the registry with the image digest.

#### Story 3: Downstream consumer

As a CI/CD pipeline or developer, I want to see the SBOM's digest in the `BuildRun` status, so I can confirm it was attached and refer to it by an immutable digest in policy checks.

### Implementation Notes

**Note:** *These details are provisional and will change as the open questions are settled. File and function names refer to `shipwright-io/build` as it is today.*

#### The contract for strategies

A strategy already opts into Shipwright-managed pushing by referencing `$(params.shp-output-directory)`. SBOMs work the same way, with a new system parameter, `shp-sbom-directory`. If a step references it, Shipwright provides the directory; if nothing is written to it, nothing happens.

- **TaskRun:** the directory is an `emptyDir` mounted at `/workspace/shp-sbom`. A new `SetupSBOMDirectory`, modelled on `SetupOutputDirectory` in `image_processing.go`, adds the volume and parameter and mounts it read-write into the steps that reference it. The `image-processing` step gets it read-only.
- **PipelineRun:** the managed output directory lives in the shared `source` workspace (`/workspace/source/output-image`) and is passed between tasks as a pipeline parameter. The SBOM directory does the same, for example at `/workspace/source/shp-sbom`. The helpers in `resource_builders.go` that handle `shp-output-directory` need SBOM equivalents (`doesTaskSpecReferenceOutputDirectory`, `addOutputDirectoryParamToPipelineSpec`, `hasOutputDirectoryParam`, `createBuildStrategyPipelineTask` and `createOutputImagePipelineTask`), as does the parameter wiring in `pipelinerun_generator.go`.

Nothing needs to change in validation. `IsSystemReservedParameter` (`pkg/reconciler/buildrun/resources/params.go`) already reserves every parameter that starts with `shp-`, so a `Build` or `BuildRun` can't set this one.

#### Recognizing SBOM files

`image-processing` picks the media type from the file name:

| Suffix | `artifactType` and layer `mediaType` |
|--------|--------------------------------------|
| `*.spdx.json` | `application/spdx+json` |
| `*.cdx.json` | `application/vnd.cyclonedx+json` |
| `*.spdx` | `text/spdx` |
| `*.cdx.xml` | `application/vnd.cyclonedx+xml` |

To keep things bounded, the first version accepts at most 10 files of up to 50 MiB each. Only regular files are read. Symlinks and anything that resolves outside the directory are rejected.

#### Changes in `image-processing`

The `image-processing` step only exists when `BuildImageProcessingArgs` returns arguments. Adding a `hasSBOMDirectory` parameter that contributes `--sbom-directory` is enough to make the step appear for strategies that otherwise have no use for it. The existing `--image`, `--insecure` and result-file arguments are then added as usual. Both generators call this function, so their tests change too.

In `cmd/image-processing/main.go`, we add `--sbom-directory` and `--result-file-image-sboms`. SBOM attachment runs after the existing push. This works for strategy-managed pushes as well, because `runImageProcessing` always pushes: it loads the image from the `--push` directory or from the registry, then pushes it, so the digest is known either way. The downside is that a strategy that pushes its own image and only wants SBOMs will see the image pulled and pushed once more, unchanged. Skipping that when there's nothing to mutate would be a worthwhile optimization.

The new `pkg/image/sbom.go` does the packaging, using `image.GetOptions` so authentication, TLS, headers and user agent behave like a normal push. Three details are worth calling out:

- The artifact is a regular OCI 1.1 image manifest with `subject`, `artifactType`, an empty config (`application/vnd.oci.empty.v1+json`, content `{}`) and one layer holding the SBOM. The standalone "artifact manifest" type from earlier drafts of the spec no longer exists.
- The `subject` needs the media type, digest and manifest size of the pushed image or index. `PushImageOrImageIndex` returns the digest and the summed layer size, which is not the same thing, so the descriptor has to be computed from the loaded image or index (for example with `partial.Descriptor`).
- Referrers detection and the tag fallback come from `remote.Write` (see open question 1). The `v1.Manifest` type in the vendored library has `Subject` and `ArtifactType` fields, and `mutate.Subject` exists, but the exact way to build the manifest and layer should be settled during implementation. `pkg/v1/static` isn't vendored today, so either we vendor it or build the layer another way.

#### Status

No new fields on `Build` or `BuildRun` specs. `BuildRun.Status.Output` gains a list of attached SBOMs:

```go
type Output struct {
	// ...existing fields...

	// SBOMs holds references to SBOM OCI artifacts attached to the output image.
	// +optional
	SBOMs []SBOMResult `json:"sboms,omitempty"`
}

// SBOMResult describes an SBOM OCI artifact attached to the output image.
type SBOMResult struct {
	// Digest is the digest of the attached SBOM artifact manifest.
	Digest string `json:"digest"`

	// ArtifactType is the OCI artifactType of the SBOM artifact.
	ArtifactType string `json:"artifactType"`
}
```

The data travels as a new `shp-image-sboms` task result, following `results.go`. Task results are size-limited, which is why the vulnerability result is already capped (`VULNERABILITY_COUNT_LIMIT`, default 50). The SBOM result is a small JSON list, bounded by the 10-file limit above.

#### Documentation

`docs/buildstrategies.md` gets the new parameter and result next to `shp-output-directory`, and `docs/buildrun.md` documents `status.output.sboms`.

### Test Plan

Mostly unit tests, plus one end-to-end test.

- **Unit tests in `pkg/image`** cover file discovery and media type detection, manifest construction for both a single image and an index (the subject descriptor is the part most likely to go wrong), and pushing to a mock registry (`httptest.Server`) that behaves in three ways: supports the Referrers API, only supports the tag fallback, and rejects the push.
- **Unit tests for `image-processing`** cover the new flags, an empty directory, and unreadable or unrecognized files.
- **Unit tests for the generators** check that the volume, mounts and parameters are wired for both `TaskRun` and `PipelineRun`, and only when a strategy references `shp-sbom-directory`.
- **End-to-end:** run a `BuildRun` with a small test strategy that writes an SPDX and a CycloneDX file, against a local registry with Referrers support. Check that the SBOM can be found through the Referrers API and matches the file. Cover both execution modes and both push styles. Existing tests for strategies that don't use the parameter should pass unchanged.

The tricky part is the registry. The CI registry has to support OCI 1.1 Referrers, and the fallback path needs a mock registry because it is hard to get a real one to behave that way.

### Release Criteria

- **Dev preview:** the `TaskRun` path, both push styles, unit tests, and the status field.
- **Tech preview:** the `PipelineRun` path, end-to-end tests against a Referrers-capable registry, and at least one sample strategy under `samples/v1beta1/buildstrategy/` updated to emit an SBOM (`ko` and `buildpacks-v3` are candidates).
- **GA:** documentation complete, behavior on registries without Referrers documented, and at least one release of user feedback.

#### Upgrade Strategy

Existing installations don't need to change anything, because `shp-sbom-directory` is opt-in. On downgrade, older controllers ignore `status.output.sboms`, and a strategy that references `$(params.shp-sbom-directory)` won't find the parameter. We should check whether that fails at validation or only at runtime, and document it.

### Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| The registry doesn't support the Referrers API | The tag fallback from `go-containerregistry` handles it. Document supported registries. |
| Concurrent builds with the same digest race on the fallback tag | Known limitation of the fallback, documented. Registries with native Referrers support aren't affected. |
| Large SBOMs use a lot of disk or memory | Stream files to the registry instead of loading them whole, enforce the size and count limits, and never put contents in the status. |
| A strategy writes unexpected files or symlinks into the directory | Mount it read-only in `image-processing` and reject symlinks and paths that escape it. |
| Extra work for builds that don't use the feature | None: with no `--sbom-directory`, nothing runs. |

Security-sensitive pieces are the file handling (symlinks, size limits) and the use of the push credentials. Both reuse existing patterns, but I'd like a maintainer with security context to review them. The UX surface is small (one parameter, one status field), so a review of naming and docs should be enough.

## Drawbacks

- Strategy authors have to opt in by writing to the new directory. Nothing changes for them until they do.
- Registries without native Referrers support depend on the tag fallback, which has the race described above.
- Strategies that currently skip `image-processing` get an extra step, and for strategy-managed pushes the image is pulled and pushed again unless we add the optimization mentioned earlier.

## Alternatives

- **Run Syft inside `image-processing`.** This is what [#2084](https://github.com/shipwright-io/build/issues/2084) considered and rejected. Scanning the finished image can't see build-time information, and it would make the `image-processing` image bigger and tie Shipwright to one tool.
- **Let every strategy attach its own SBOM.** It's possible today with `oras`, but each strategy would repeat the credential, TLS and Referrers handling.
- **Have strategies produce a finished OCI artifact instead of a file.** That removes the file-name convention, but it moves the packaging and registry logic back into every strategy.
- **Put the SBOM inside the image or in a ConfigMap.** An SBOM inside the image changes its digest and mixes metadata with the runtime content. A ConfigMap can hit etcd size limits and separates the SBOM from the image's lifecycle in the registry.

## Infrastructure Needed

Nothing new, as long as the CI registry image supports OCI 1.1 Referrers. If it doesn't, the version used in e2e tests needs a bump.

## Implementation History

- 2026-01-07: Feature request opened as [shipwright-io/build#2084](https://github.com/shipwright-io/build/issues/2084).
- 2026-12-21: Initial provisional draft of SHIP-0048.