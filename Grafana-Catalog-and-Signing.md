# Grafana catalog and signing

The project requests the free **Community** classification. It is Apache-2.0, public, open source, non-commercial, testable without external services, and contains no telemetry.

For a first public submission:

1. Publish the unsigned, provenance-attested GitHub release archive.
2. Sign in to Grafana Cloud as the `digitalrcs` organization administrator.
3. Open **Org Settings > My Plugins > Submit New Plugin**.
4. Submit the release ZIP URL, SHA1, tagged source URL, and reviewer guidance.

For `v1.2.2`, use the immutable URLs and testing guidance in the repository's [catalog submission guide](https://github.com/digitalrcs/grafana-current-view-exporter/blob/main/docs/CATALOG_SUBMISSION.md).

- Release: <https://github.com/digitalrcs/grafana-current-view-exporter/releases/tag/v1.2.2>
- Plugin ZIP: <https://github.com/digitalrcs/grafana-current-view-exporter/releases/download/v1.2.2/digitalrcs-currentviewexporter-app-1.2.2.zip>
- SHA1 file: <https://github.com/digitalrcs/grafana-current-view-exporter/releases/download/v1.2.2/digitalrcs-currentviewexporter-app-1.2.2.zip.sha1>
- Tagged source: <https://github.com/digitalrcs/grafana-current-view-exporter/tree/v1.2.2>

### Verified v1.2.2 artifact

- SHA1: `36912cb91e8f364a37441467c1f3d2ee6a5409c1` (verified from an unauthenticated public download).
- [Official validator run](https://github.com/digitalrcs/grafana-current-view-exporter/actions/runs/35386572936): passed, with no reported errors. GitHub build provenance also verifies.
- The [tagged validation configuration](https://github.com/digitalrcs/grafana-current-view-exporter/blob/v1.2.2/validator-frontend.yaml) documents a Go-only exception for this frontend app; the workflow rejects Go sources/backend metadata before using it. All other analyzers remain enabled.
- The unsigned-plugin warning is expected while initial Community approval is pending. v1.2.1 was a source tag only; submit the v1.2.2 release above.

Grafana reviews public plugins before granting a signature level. After Community approval, create a `plugins:write` access-policy token, save it only as the GitHub secret `GRAFANA_ACCESS_POLICY_TOKEN`, enable the repository variable `GRAFANA_PUBLIC_SIGNING_ENABLED`, and tag the next release.

See the repository's [catalog submission guide](https://github.com/digitalrcs/grafana-current-view-exporter/blob/main/docs/CATALOG_SUBMISSION.md) for form-ready text.
