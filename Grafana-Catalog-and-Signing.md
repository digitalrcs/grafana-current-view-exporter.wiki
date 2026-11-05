# Grafana catalog and signing

The project has been approved for **Community** signing. It is Apache-2.0, public, free and open source, testable without external services, and contains no telemetry. Signing and successful automated validation do not themselves constitute catalog approval.

## PDF release: v1.3.0

- [Release](https://github.com/digitalrcs/grafana-current-view-exporter/releases/tag/v1.3.0)
- [Plugin ZIP](https://github.com/digitalrcs/grafana-current-view-exporter/releases/download/v1.3.0/digitalrcs-currentviewexporter-app-1.3.0.zip)
- [SHA1 file](https://github.com/digitalrcs/grafana-current-view-exporter/releases/download/v1.3.0/digitalrcs-currentviewexporter-app-1.3.0.zip.sha1)
- [Tagged source](https://github.com/digitalrcs/grafana-current-view-exporter/tree/v1.3.0)

This version adds image-based, landscape A4 PDF downloads alongside PNG. Both formats reuse the same frozen capture. Use the checksum file's hash value in Grafana's SHA1 field, and confirm the release validator passed before submitting. See the [submission guide](https://github.com/digitalrcs/grafana-current-view-exporter/blob/v1.3.0/docs/CATALOG_SUBMISSION.md) for PDF and tall-dashboard reviewer checks.

### Verified v1.3.0 artifact

- SHA1: `455a2a40eb89b92f2b3d5566ebd91cc96f07d09e` (verified from an unauthenticated public download).
- SHA256: `6e0e7d01b3e66cc1598804c3161dbba58fcd3f0e5ea41335f95b4f9488eb0dc9`.
- Community-signed by `digitalrcs`; all 21 manifest file hashes match. Grafana 12.4.0 loaded the exact archive with a valid Community signature and no unsigned-plugin override.
- GitHub build provenance verifies for tag `v1.3.0` and source commit `98e0c7ff55cd36197ea1db9c83b037010bd2d2f9`.
- [CI](https://github.com/digitalrcs/grafana-current-view-exporter/actions/runs/42101115533) passed: 37 unit tests and browser checks across seven Grafana versions, including exact 12.4.0 and 13.3.0.
- The [official published-release validator](https://github.com/digitalrcs/grafana-current-view-exporter/actions/runs/42103019333) passed against the public ZIP, checksum, tagged source, and provenance. The [frontend-only configuration](https://github.com/digitalrcs/grafana-current-view-exporter/blob/v1.3.0/validator-frontend.yaml) retains the documented Go-only gosec exception; all other analyzers remain enabled.
- Updating the Grafana portal submission is a separate action; these checks do not claim catalog approval.

## Update the existing submission

Sign in to Grafana.com, open **My plugins**, select **Grafana Current View Exporter**, and use **Update submission** on [the existing review](https://grafana.com/orgs/digitalrcs/plugin-submissions/digitalrcs-currentviewexporter-app). Do not create a duplicate submission or rely on a discussion comment to change the reviewed archive.

Provide a new release ZIP URL, the matching SHA1 hash value, and source code at that same release tag. The catalog README is bundled from `src/README.md`; changing the GitHub README alone does not update the submitted plugin. Publish a new archive containing the updated documentation and screenshots, then update the submission.

## First public submission (reference)

For a plugin that has no submission yet:

1. Publish the unsigned, provenance-attested GitHub release archive.
2. Sign in to Grafana Cloud as the `digitalrcs` organization administrator.
3. Open **Org Settings > My Plugins > Submit New Plugin**.
4. Submit the release ZIP URL, SHA1, tagged source URL, and reviewer guidance.

For `v1.2.3`, use the immutable URLs and testing guidance in the repository's [catalog submission guide](https://github.com/digitalrcs/grafana-current-view-exporter/blob/main/docs/CATALOG_SUBMISSION.md). This release includes the illustrated catalog README and refreshed screenshots, alongside the capture fixes from v1.2.2.

- Release: <https://github.com/digitalrcs/grafana-current-view-exporter/releases/tag/v1.2.3>
- Plugin ZIP: <https://github.com/digitalrcs/grafana-current-view-exporter/releases/download/v1.2.3/digitalrcs-currentviewexporter-app-1.2.3.zip>
- SHA1 file: <https://github.com/digitalrcs/grafana-current-view-exporter/releases/download/v1.2.3/digitalrcs-currentviewexporter-app-1.2.3.zip.sha1>
- Tagged source: <https://github.com/digitalrcs/grafana-current-view-exporter/tree/v1.2.3>

### Verified v1.2.3 artifact

- SHA1: `254cf1c37f151553fa46a25cab210da35528dc11` (verified from an unauthenticated public download).
- SHA256: `9eb8053cf8841afd2f4770a68ff79ff018d47521613d89ebda8bc2799596a03a`.
- GitHub build provenance verifies for release tag `v1.2.3` and source commit `dfeac69d830cacdf6f262f1e0c3528c10f0bb777`.
- [Official validator run](https://github.com/digitalrcs/grafana-current-view-exporter/actions/runs/36333729156): passed with no reported validator errors. Source, checksum, and provenance checks passed; the dependency scan inspected 1,081 packages from `package-lock.json`.
- The [tagged validation configuration](https://github.com/digitalrcs/grafana-current-view-exporter/blob/v1.2.3/validator-frontend.yaml) retains the documented Go-only exception for this frontend app. The workflow rejects Go sources or backend metadata before using it; all other analyzers remain enabled. The raw Go scanner exits unsuccessfully on the empty Go source tree, but its configured analyzer does not fail validation.
- The validator reports **unsigned plugin**, expected during initial Community review. The source clone also prints a warning about the annotated tag object not being a commit, then correctly resolves it to the source commit above.

## Historical v1.2.2 reference

The following artifact checks apply only to the previously published `v1.2.2` release, not to `v1.2.3`.

- Release: <https://github.com/digitalrcs/grafana-current-view-exporter/releases/tag/v1.2.2>
- Plugin ZIP: <https://github.com/digitalrcs/grafana-current-view-exporter/releases/download/v1.2.2/digitalrcs-currentviewexporter-app-1.2.2.zip>
- SHA1 file: <https://github.com/digitalrcs/grafana-current-view-exporter/releases/download/v1.2.2/digitalrcs-currentviewexporter-app-1.2.2.zip.sha1>
- Tagged source: <https://github.com/digitalrcs/grafana-current-view-exporter/tree/v1.2.2>

### Verified v1.2.2 artifact

- SHA1: `36912cb91e8f364a37441467c1f3d2ee6a5409c1` (verified from an unauthenticated public download).
- [Official validator run](https://github.com/digitalrcs/grafana-current-view-exporter/actions/runs/35386572936): passed, with no reported errors. GitHub build provenance also verifies.
- The [tagged validation configuration](https://github.com/digitalrcs/grafana-current-view-exporter/blob/v1.2.2/validator-frontend.yaml) documents a Go-only exception for this frontend app; the workflow rejects Go sources/backend metadata before using it. All other analyzers remain enabled.
- The unsigned-plugin warning was expected while initial Community approval was pending. v1.2.1 was a source tag only; v1.2.2 was the published review artifact at that time.

Grafana reviews public plugins before granting a signature level. After Community approval, create a `plugins:write` access-policy token, save it only as the GitHub secret `GRAFANA_ACCESS_POLICY_TOKEN`, enable the repository variable `GRAFANA_PUBLIC_SIGNING_ENABLED`, and tag the next release.

See the repository's [catalog submission guide](https://github.com/digitalrcs/grafana-current-view-exporter/blob/main/docs/CATALOG_SUBMISSION.md) for form-ready text.
