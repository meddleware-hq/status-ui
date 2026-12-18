# status-ui

A Vue 3 SPA that displays the live status of the Meddleware platform. It polls
[`platform-probe`](https://github.com/meddleware-org/platform-probe)'s `/api/status`
endpoint every 15 s and renders the result as a capability-grouped status board. The page
never probes any service directly — all health evaluation is server-side in platform-probe.

- **Runtime base:** `quay.io/meddleware-org/static-server` (zero OS footprint, nginx-based)
- **Stack:** Vue 3 + Vite + `@meddleware/design-tokens` + `@meddleware/ui`; shared build and CI tooling from `@meddleware/frontend-config`
- **License:** BSD Zero Clause ([0BSD](LICENSE))

## Dev

How to run the checks and propose a change: [CONTRIBUTING.md](CONTRIBUTING.md).

```bash
npm ci
npm run dev     # http://localhost:5173 — proxies /api → http://localhost:8080
```

The Vite dev proxy forwards `/api` to `localhost:8080`. Run platform-probe locally alongside:

```bash
# In a separate terminal (from the platform-probe repo):
CHECKS_CONFIG_FILE=config.example.json go run ./cmd/server
```

## Build

```bash
npm run type-check   # vue-tsc type check only
npm run build        # type-check + Vite production build → dist/
npm run check:csp    # after a build: fail if dist/ has an inline <script> the Dockerfile CSP does not allow (mw-check-csp-inline)
```

CI also builds the image and probes the running container (`scripts/smoke.sh <image>`; set
`CONTAINER_ENGINE=podman` for rootless podman): non-root user, `/`, the security headers and CSP, the
bundle's cache header, `/THIRD_PARTY_LICENSES`, the SPA fallback.

## Environment variables

| Variable | Default | Description |
| --- | --- | --- |
| `VITE_API_BASE` | `""` | API origin prefix. Empty = same-origin `/api/status`. Set at build time to point at a remote platform-probe in dev or staging. |

In production, nginx routes `/api/` to platform-probe on the same hostname, so `VITE_API_BASE`
stays empty (the default).

## Run, upgrade and back up

- **Run.** The image is a static file server (`static-server`) holding the built page; it needs no configuration, no database and no secret, and runs as a non-root user with a read-only root file system. The page calls `/api/status` on its own origin, so put it and [`platform-probe`](https://github.com/meddleware-org/platform-probe) behind one hostname and route `/api/` to the probe (the manifests in `k8s/base/apps/status` of the workspace show the shape). `scripts/smoke.sh <image>` is the quickest check that a container is healthy.
- **Upgrade.** Replace the image by its new digest (after the `cosign verify` below) and restart; there is no state to migrate, and an old and a new replica can run side by side because the bundle's file names carry a content hash. Roll back by pointing at the previous digest.
- **Back up.** Nothing: the page holds no data. The source and the signed images are the backup; the live status itself belongs to `platform-probe`, which keeps none either.

## Verifying published images

Images are multi-arch, carry an SBOM + SLSA provenance, and are signed with keyless
[cosign](https://docs.sigstore.dev/):

```bash
cosign verify \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/meddleware-org/status-ui/\.github/workflows/docker-publish\.yml@refs/tags/v' \
  quay.io/meddleware-org/status-ui:<tag>
```

## License

[0BSD](LICENSE) — BSD Zero Clause License.

## Open standards

What this project speaks, what is planned and where you can extend it: [docs/INTEROP.md](docs/INTEROP.md).
