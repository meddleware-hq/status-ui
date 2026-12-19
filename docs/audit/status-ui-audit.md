# Security Audit — `status-ui`

**Classification:** Internal security review
**Project:** `repos/status-ui` — Vue 3 SPA showing platform health from `platform-probe`'s `/api/status` (`status.meddleware.co.uk`)
**Project type:** Vue app (display only)
**Template:** AUDIT_TEMPLATE.md (2026-11-01) + AUDIT_TEMPLATE_TS.md (2026-11-01) + AUDIT_TEMPLATE_VUE.md (2026-11-01) + AUDIT_TEMPLATE_IMG.md (2026-10-08) + AUDIT_TEMPLATE_A11Y.md (2026-11-01). Not triggered: `AUDIT_TEMPLATE_SUI_CLIENT.md` (no chain code; the chain index it reports on is read by `platform-probe`, not by this page), `AUDIT_TEMPLATE_AUTH.md` / `AUDIT_TEMPLATE_PROXY.md` (the page holds no credential and forwards nothing; the ingress path rule is platform configuration), `AUDIT_TEMPLATE_PLATFORM.md` (the SOPS-encrypted checks Secret that feeds the status snapshot is mounted by `platform-probe`, not by this image; it is recorded in B.2 for completeness and belongs to the platform audit).
**Package manager / lockfile:** npm 11, committed (361 locked packages; 26 production)   **Module format:** ESM (`type: module`)   **Publish model:** image only (`private: true`)
**Runtime targets:** browser   **Peer dependencies:** none
**Build tool:** vite 8.3.3, @vitejs/plugin-vue 6.0.9, vue 3.5.43, vitest 5.0.3 (jsdom 30)   **Hosting:** container image (static-server 0.1.8) behind Cloudflare; no static host   **Embedding hosts:** none
**VITE_\* inventory:** `VITE_API_BASE` only — base URL of the probe API, baked at build, default empty (same-origin), must be empty for the public image (F4); no per-network IDs; not a secret
**Images:** `quay.io/meddleware/status-ui:0.1.20@sha256:8ec62b1b94764ad75843e2aea08b397f082e6907616d05e82a33678e06e8f115` (Docker Hub `meddleware/status-ui`, same digest; cosign keyless signature verified 2026-10-18 against the workflow-anchored identity, `verify-digests.sh` 16/16; best-effort self-hosted registry mirror, see F18). Superseded 0.1.19 was `sha256:9dd64c5f…2475`
**Base images:** build `node:24-slim@sha256:0e0ff40c…f9b6`; runtime `quay.io/meddleware/static-server:0.1.8@sha256:e32cf42b…4000` (0.1.8; the 0.1.19 image deployed 2026-10-09 carried 0.1.7)
**Runtime user:** 65534:65534 (`USER`, `runAsNonRoot`)   **Runtime FS:** read-only root, nothing writable mounted
**Deployed by:** `k8s/base/apps/status` via the overlay `k8s/clusters/meddleware-org/apps` (digest from `config/images.yaml`)
**Build args:** `VITE_API_BASE` (public, empty) and `CSP` (the response-header policy) — none secret
**Deployment status:** *(Latest, 2026-11-06 follow-up wave: `0.1.28` is released (CI green, signed) and deployed; pinned `sha256:7600fac4…7172` by consensus, the running pods' image digest equals it. It takes `@meddleware/ui` 0.1.39 where the app uses it and the Dependabot merges of 2026-11-06 (image bases, dev tools).)* *(Current, 2026-11-05: `0.1.27` is released (image, CI green, signed) and deployed; `config/images.yaml` pins `sha256:03899cf8…ef8b` by consensus (quay.io and Docker Hub agree, cosign valid) and the running pod's image digest equals it; the public host answers 200 and the rendered footer links to `https://meddleware.co.uk/legal/`. The text below is the earlier history, kept as written.)* image `quay.io/meddleware/status-ui` (+ Docker Hub; best-effort digest-preserving copy to the self-hosted registry, currently without credentials) serving `status.meddleware.co.uk` at 0.1.20 (`sha256:8ec62b1b…f115`; release tag `v0.1.20` = `fe94a6f`; released, signature verified and deployed 2026-10-18, rollout succeeded; 0.1.19 was deployed 2026-10-09; live headers and `/api/status` re-checked 2026-10-18; the snapshot lists Identity & Access, Container Registry and Chain Access → Chain index, all operational)
**Review date:** 2026-09-19 (first pass) · re-verified 2026-10-03 · re-verified 2026-10-09 · fix wave 2026-10-18 (0.1.20, released and deployed 2026-10-18) · image build 2026-10-20 (0.1.21); 0.1.25 released 2026-10-30 (Dependency updates (minor and patch groups) and workflow action bumps); 0.1.26 released 2026-10-31 (Shared shell, status dots from ui and accessibility gates); frontend-wave delta review 2026-11-01 (real review of the 2026-10-19 → 2026-11-01 changes; see the delta section) · 2026-11-07 (mainnet-readiness sweep) · 2026-11-08 (brand mark) · 2026-11-12 (AppToolShell)
**Reviewer:** Internal review
**Severity ceiling:** Low — no backend, accounts, secrets or writes; the worst case is misleading status text from a compromised probe.
**Status:** Part B documentation pass 2026-11-26 (F25 and F26 RESOLVED, unreleased); fix wave 2026-10-18 (0.1.20, released and deployed 2026-10-18, signature verified, rollout succeeded) — 24 findings (10 Positive): 10 RESOLVED, 1 ADJUDICATED, 3 DEFERRED (two maintainer-only; F24 awaits a web-utils fix)

---

## Executive summary

A display-only page: it polls `/api/status` on its own origin every 15 seconds and renders the
snapshot that `platform-probe` computes. It evaluates nothing, stores nothing, and renders every field
as text after `@meddleware/ui`'s `parseSnapshot` has coerced each status to a known level and
sanitised each name. The image serves `connect-src 'self'` and `script-src 'self'`.

All first-pass findings are resolved or positive. The 2026-10-03 pass found:

- **F12 (Info, RESOLVED 0.1.16)** — the same-origin check in the image workflow spliced the
  `VITE_API_BASE` repository variable into its shell script; it now reads it from `env`.

The first-pass open questions are closed: `npm ci` everywhere (F2), a render-escaping test exists
(C.1), and the CSP is a response header from static-server, not a `<meta>` tag (F11).

The 2026-10-09 re-verification (0.1.19, deployed) re-checked every finding against the code, the
live headers and the live snapshot, and applied the container-image lens:

- **F13 (Low, RESOLVED 0.1.19, `988719c`)** — the release runs the full CI workflow, Trivy scans the
  published image before cosign signs it, the lockfile ships in the image and
  `/THIRD_PARTY_LICENSES` is served.
- **F14 (Info, RESOLVED 0.1.18, `c3ae276`)** — static-server 0.1.7 (Go 1.26.9) base and an explicit
  `USER 65534:65534`.
- **F15 (Low, ACCEPTED-RISK at the time; RESOLVED 2026-10-18)** — the vitest suite (the render-escaping
  test) was not run by `node-ci.yml`, so neither CI nor the release executed it.
- **F16–F17 (Info)** — no container probe in CI (ACCEPTED-RISK at the time; RESOLVED 2026-10-18); the
  snapshot size is not bounded before parsing (ADJUDICATED).
- **F18 (Low, DEFERRED)** — registry pushes use long-lived tokens (`OPERATOR_TASKS.md` "Image
  registry credentials").
- **F20 (Info, DEFERRED)** — the best-effort self-hosted mirror job used to rebuild and sign without a scan or SBOM; since 2026-10-19 `mirror-private`
  copies the published image by digest (so the scan, SBOM and provenance travel with it) and the design question is settled. Only the `PRIVATE_REGISTRY_*` credentials remain, a maintainer item; the job has never run to completion.
- **F21 (Low, MITIGATED at the time; RESOLVED 2026-10-18)** — no build-time check that the bundle emits
  no inline script; the build emitted none and `script-src` has no `'unsafe-inline'`, so a future one
  would have failed closed in the browser only.
- **F19 (Positive)** — the new Chain Access → Chain index check needs no page change; the check
  definitions stay in the SOPS-encrypted `status-checks` Secret that `platform-probe` mounts.

The 2026-10-18 fix wave (0.1.20, released and deployed 2026-10-18) closed the three code findings:

- **F15 (RESOLVED)** — `npm test` runs in `node-ci.yml` (commit `19860cf`), and the release reaches it
  through `verify`. **F16 (RESOLVED)** — a CI job builds the image and probes the running container
  with `scripts/smoke.sh`. **F21 (RESOLVED)** — `scripts/check-csp-inline.mjs` fails the image build and
  CI on an inline script the CSP does not allow.
- Dependencies: design-tokens ^0.1.10 (ui 0.1.31 is already the latest), image base static-server 0.1.8.
  platform-probe 0.1.7's default (a check without `expect_status` is operational only for a 2xx) changes
  the verdict the probe computes, not the snapshot shape: the page parses the same four levels (F19).

No High or Critical; the severity ceiling is unchanged.

**2026-11-01 update.** The status page was rebuilt on the shared shell and the shared status composable. This review found nothing to fix in the app: the page still renders only what the probe reports, a failed poll never reads as healthy (F22), and the four states pass the shared sweep on five browsers (F23). It picks up the new default body cap and the field-edge, header and hint fixes through ui 0.1.38 and web-utils 0.0.2.

## Threat model / trust boundaries

| Actor | Holds / proves | Can do | Bounded by |
| --- | --- | --- | --- |
| Visitor | nothing | read | display only |
| Dependency author (direct and transitive) | code that runs at build and in the bundle | lockfile, `npm ci`, audit gate, Trivy, 26 production packages with licence texts (B.TS-2, F3) |
| `platform-probe` | the snapshot | send any names and statuses | `parseSnapshot` (known levels, sanitised names); text rendering (I2) |
| Build configuration | `VITE_API_BASE` (repository variable) | point the poll at another origin | empty by default; the publish job fails on any value (F4, F12); CSP `connect-src 'self'` |
| Network | — | tamper in transit | HTTPS with HSTS (zone and static-server) |
| Static host / CDN (Cloudflare, static-server) | headers, served bytes | CSP and HSTS on every path (B.VUE-1, live-checked 2026-10-09); digest-pinned image; cosign signature |
| Base-image publisher, registry, CI publish job | the layers, the manifest for a tag, what is signed | digest-pinned bases and deployment; Trivy then keyless cosign, SBOM and provenance attestations (F13) |
| Holder of the checks Secret (SOPS age key on the node) | which internal endpoints the probe checks, and so which names appear in the snapshot | not this project: mounted by `platform-probe`; the page shows names only, never URLs (F19) |

## Severity scale

Critical / High / Medium / Low / Info / Positive.

## Scope

- **In scope (0.1.20):** `src/**` (`config.ts`, `composables/useStatus.ts`, `StatusBanner`,
  `StatusGroup`, `StatusDot`, `App.vue`, `main.ts`), `index.html`, `Dockerfile`, `.dockerignore`,
  workflows, `scripts/third-party-licenses.mjs`, `scripts/check-csp-inline.mjs`, `scripts/smoke.sh`, `SECURITY.md`, and the deployment in
  `k8s/base/apps/status` plus the overlay (read-only).
- **Out of scope:** `platform-probe` and `@meddleware/ui` (own audits; `parseSnapshot` is ui's), the
  contents of the `status-checks` Secret.
- **Environment (2026-10-09, re-run 2026-10-18):** `npm test` 8/8 (vitest 5.0.3; also in CI, F15); `vue-tsc`; stylelint, eslint,
  html-validate; production build; Trivy filesystem scan (vuln, misconfig, secret) in CI; audit gate
  (1 allowlisted dev-tooling advisory, 0 open; `npm audit --omit=dev` 0 vulnerabilities);
  `npm run check:licenses` (26 production packages, all with a licence file); `npm run check:csp`;
  `scripts/smoke.sh` against the image built with rootless podman (2026-10-18). Live: `curl -I` of
  `status.meddleware.co.uk/`, `/api/status` and `/THIRD_PARTY_LICENSES`; repository variables,
  secrets (names) and recent runs read with `gh`.

## Findings

### F1 — Snapshot fields reached the template unvalidated

**Severity:** Low   **Disposition:** RESOLVED — `parseSnapshot` (ui `status.ts`) walks every group
and component, coercing `status` to a known level and sanitising `name`; malformed input lands on the
error path.
**Remediation / evidence:** re-verified 2026-10-09 against ui 0.1.31 (`status.ts` `parseSnapshot`:
rejects a non-object, an unknown `overall`, a non-string `generated_at` and a non-array `groups`;
groups and components that do not parse are dropped); `useStatus` shows the error panel when it
returns `null`. The parser is tested in ui (`status.test.ts`).

### F2 — `npm install` in the image and CI

**Severity:** Low   **Disposition:** RESOLVED — `npm ci` everywhere.
**Remediation / evidence:** the Dockerfile and every `node-ci.yml` job run `npm ci` (re-read
2026-10-09); the release reaches them through the `verify` job (F13).

### F3 — No `npm audit` in CI

**Severity:** Low   **Disposition:** RESOLVED — the audit gate (TS lens B.TS-3, expiring allowlist)
runs in CI and before publishing, alongside Trivy.
**Remediation / evidence:** `node-ci.yml` runs `node .github/audit-gate.mjs` after `npm ci`, and the
release calls `node-ci.yml` (F13). `.github/audit-allowlist.json` holds one entry
(GHSA-vfj7-8cjw-p6xm, `braces`, dev tooling only, expires 2027-01-01); `npm audit --omit=dev` reports
0 vulnerabilities (2026-10-10).

### F4 — Cross-origin API base could be baked in

**Severity:** Low   **Disposition:** RESOLVED — the public publish job fails when `VITE_API_BASE` is
set; the CSP's `connect-src 'self'` would block a cross-origin poll in any case.
**Remediation / evidence:** the "Assert same-origin API base" step is in `docker-publish.yml` and runs
before the build (F12); the repository variable `VITE_API_BASE` is unset (`gh variable list`
2026-10-10: only `QUAY_NAMESPACE` and `DOCKERHUB_NAMESPACE`); the live CSP carries `connect-src 'self'`.

### F5 — No HTML sinks

**Severity:** Positive — no `v-html`, `innerHTML` or `eval`; labels come from fixed maps.

### F6 — No persistence

**Severity:** Positive — the snapshot lives only in memory.

### F7 — No health evaluation in the browser

**Severity:** Positive — the page renders the probe's verdict verbatim.

### F8 — Same-origin default

**Severity:** Positive — `API_BASE` defaults to `''`; it is the only `VITE_*` value.

### F9 — Signed, attested images

**Severity:** Positive — multi-arch, SBOM, SLSA provenance, keyless cosign; digest-pinned bases.

### F10 — Best-effort private-registry push

**Severity:** Positive — `continue-on-error` so the self-hosted registry cannot block the public
publish; that image is also cosign-signed.

### F11 — CSP is a response header

**Severity:** Positive — the policy is a Dockerfile build argument served by static-server with a
per-response script nonce; `index.html` carries no `<meta>` CSP (browsers would enforce both, and the
header is the one that can set `frame-ancestors`).

### F12 — Repository variable spliced into a shell script

**Severity:** Info   **Disposition:** RESOLVED (0.1.16)
**Where:** `.github/workflows/docker-publish.yml`, "Assert same-origin API base"
**Issue / impact:** `${{ vars.VITE_API_BASE }}` was expanded into the `run:` script, so a value
containing shell syntax would have run as code in a job holding registry secrets and an OIDC token.
Only maintainers can set the variable, so this was hardening, not an open path.
**Remediation / evidence:** the value is passed through `env` and quoted; actionlint clean. A sweep of
every workflow found no other step that splices an operator-set value into shell logic (the rest echo
build digests or maintainer variables into the job summary).

### F13 — Release tag ran no checks; image published unscanned; no bundled-package SBOM or notices

**Severity:** Low   **Disposition:** RESOLVED (0.1.19, `988719c`)
**Where:** `.github/workflows/docker-publish.yml`, `Dockerfile`, `scripts/third-party-licenses.mjs`
**Issue:** before 0.1.19 the tag-triggered release did not run CI (the workflow header said keeping
CI green before tagging was the gate), the pushed image was signed without a vulnerability scan, the
image's SBOM could not list the npm packages the bundle was built from (the bundle carries no package
metadata), and the licence texts of the bundled dependencies were not redistributed with the site.
**Impact:** a tag on a red commit could publish and sign an image; a fixable CRITICAL/HIGH base or
library advisory would not have stopped the signature; SBOM and licence tooling saw only the base layers.
**Remediation / evidence:** (a) the `verify` job calls `node-ci.yml` through `workflow_call`
(audit gate, `vue-tsc`, three linters, build, licence check, Trivy filesystem scan) and both publish
jobs `needs: verify`. (b) "Scan the published image" (Trivy v0.74.0, `CRITICAL,HIGH`, `exit-code: 1`,
`ignore-unfixed`) runs after the build and push and **before** "Install cosign" and "Sign images", so a
failing image is never signed (it stays an unsigned tag; the cluster deploys by digest and
`verify-digests.sh` rejects unsigned images). (c) The Dockerfile copies `package-lock.json` to
`/usr/share/doc/status-ui/` outside the served directory, so the post-push `anchore/sbom-action`
SBOM (SPDX, attested with cosign) lists the 26 production packages. (d) `npm run licenses` writes
`dist/THIRD_PARTY_LICENSES` in the build stage; it is served (live `curl -I` 2026-10-10: 200,
`text/plain`, 41271 bytes, CSP present); CI runs `check:licenses` (26 production packages, 0 without a
licence file) and `test -s dist/THIRD_PARTY_LICENSES`. The v0.1.19 release run (37971840210) was green
on 2026-10-09 and the image was cosign-verified (`verify-digests.sh`, 16/16). Residual notes: the
scan step's image reference uses `vars.QUAY_NAMESPACE` without the `|| 'meddleware-org'` fallback the
other steps carry (the variable is set, 2026-10-01), and the vitest suite is not part of `node-ci.yml`
(F15).

### F14 — Base on an older Go toolchain; runtime user only inherited

**Severity:** Info   **Disposition:** RESOLVED (0.1.18, `c3ae276`)
**Where:** `Dockerfile`, `k8s/base/apps/status`
**Issue:** the runtime stage was static-server 0.1.6 (built on a Go release with stdlib advisories;
govulncheck on 2026-10-09 found 11 in Go 1.26.7), and the Dockerfile did not state its non-root user.
**Impact:** the served binary carried fixable stdlib advisories; the Dockerfile did not document the
user it relies on.
**Remediation / evidence:** the runtime stage is
`quay.io/meddleware/static-server:0.1.7@sha256:2e227311…2379` (Go 1.26.9; as found 2026-10-09; the 0.1.20 image is built on 0.1.8, `sha256:e32cf42b…4000`) and the Dockerfile sets `USER 65534:65534`. The pod runs `runAsNonRoot`
(uid/gid 65534), `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, all capabilities
dropped, `seccompProfile: RuntimeDefault` and `automountServiceAccountToken: false`; readiness and
liveness probes hit `/`; requests 5m/16Mi, limits 100m/32Mi; a default-deny ingress NetworkPolicy
admits only the nginx-ingress namespace on 8080. The deployed ref is the digest in `config/images.yaml`
(0.1.20, `sha256:8ec62b1b…f115` since 2026-10-18; 0.1.19 was `sha256:9dd64c5f…2475`), stamped into `k8s/clusters/meddleware-org/apps/kustomization.yaml`;
the `status-ui:0.1.3` tag in the base Deployment is only the readable default that the overlay
`images:` digest replaces.

### F15 — The vitest suite is not run by CI or the release

**Severity:** Low   **Disposition:** RESOLVED (0.1.20, commit `8ce8d13`)
**Where:** `.github/workflows/node-ci.yml`
**Issue:** `node-ci.yml` had no `npm test` step, so neither CI nor the release (which calls it, F13)
executes `tests/render-escaping.test.ts`. The TS lens (Section C) calls a test project that CI never
runs a GAP. The suite passes locally (2/2, vitest 5.0.3, 2026-10-10).
**Impact:** a regression in how `StatusGroup` renders names (invariant I2) would not fail a pull
request or a tag; the lint rules in use do not forbid `v-html`.
**Remediation / evidence:** commit `19860cf` added the "Unit tests" step (`npm test`) to the
`type-check` job of `node-ci.yml`, verified 2026-10-18; the release calls `node-ci.yml` through the
`verify` job of `docker-publish.yml` (F13), so a tag runs the suite too (there is no `npm-publish.yml`:
the package is `private`, image only). The suite is `tests/render-escaping.test.ts` (2) and
`tests/check-csp-inline.test.ts` (6), 8/8. Before: no template used `v-html`, `innerHTML`, `eval` or a
URL sink (grep of `src/`, 2026-10-10), `parseSnapshot` normalises every status and name, and the CSP
blocks inline script.

### F16 — No container probe of the built image in CI

**Severity:** Info   **Disposition:** RESOLVED (0.1.20, commit `8ce8d13`)
**Where:** `.github/workflows/`
**Issue:** the IMG lens (Section C) asks CI to probe the running container: health, served headers
and non-root execution. Neither workflow started the image. The Dockerfile is covered by the Trivy
filesystem scan (`misconfig` scanner) in `node-ci.yml`; the manifests live in the workspace, not this
repository.
**Impact:** a regression in the served headers or in the user would be found at deployment or in a
manual sweep, not at the pull request.
**Remediation / evidence:** the `image` job of `node-ci.yml` builds the Dockerfile (not pushed) and
runs `scripts/smoke.sh` (adapted from static-server's): the image user is `65534:65534`; the container
runs read-only with no capabilities and `no-new-privileges`; the in-image `-healthcheck` succeeds; `/`
is 200 with the SPA shell, `Cache-Control: no-cache` and nosniff, X-Frame-Options, Referrer-Policy,
HSTS, Permissions-Policy and the CSP (`script-src 'self'` plus nonce, `connect-src 'self'`,
`frame-ancestors 'self'`, no inline-script allowance); the bundle is served with an immutable
`Cache-Control`; `/THIRD_PARTY_LICENSES` is served; an unknown route returns the shell; a missing
`/assets/` file is a 404 without `Cache-Control`; `/.env` is 404; `POST /` is 405. Ran green locally
with rootless podman against static-server 0.1.8 on 2026-10-18. The release runs it through `verify`.

### F17 — Snapshot size not bounded before parsing

**Severity:** Info   **Disposition:** ADJUDICATED
**Where:** `src/composables/useStatus.ts`
**Issue:** the TS lens asks that size be checked before parsing untrusted JSON; `res.json()` reads
the whole body, and the fetch has a 10 s timeout but no size cap.
**Impact:** an oversized body from the probe would be parsed in the visitor's browser.
**Remediation / evidence:** not a defect here: the only source is the same-origin probe (a first-party
service the page already trusts for the verdict itself, CSP `connect-src 'self'`), the live snapshot is
about 500 bytes (`content-length: 516`, 2026-10-10), and the worst case is a slow tab, not an escalation.
The shape and types of every field are checked by `parseSnapshot` (F1). The cap would belong to the
probe's response contract. Re-checked 2026-10-18: unchanged, no single page-side fix (a streamed read
with a byte cap would duplicate a limit the probe's contract should own), so it stays ADJUDICATED.

### F18 — Registry pushes use long-lived tokens

**Severity:** Low   **Disposition:** DEFERRED (FU-0009; maintainer: `OPERATOR_TASKS.md` "Image registry
credentials")
**Where:** repository secrets `QUAY_TOKEN`, `DOCKERHUB_TOKEN` (set 2026-08-27)
**Issue:** the publish job holds the registry credentials (a push cannot be keyless), so a runner
compromise could push to the image repositories. Scope and rotation date of each token are not
recorded in the repository.
**Impact:** an attacker with a token could publish an unsigned image, which digest pinning and
`verify-digests.sh` reject; they could not forge the keyless signature.
**Remediation / evidence:** the maintainer records each token's scope and rotation date in the quay
and Docker Hub consoles. Bounds in place: the actions are pinned by commit SHA, the workflow runs only
on `v*` tags with `contents: read` (plus `id-token` and `attestations` on the publish job), and the
cluster verifies the signature. The documented verification command pins the OIDC issuer and the
identity regexp `https://github.com/meddleware-hq/status-ui/.*` (repository-wide, any workflow and
ref). The cluster check `verify-digests.sh` no longer uses that pattern: since 2026-10-18 its default is
workflow-anchored (`^https://github\.com/meddleware-hq/${name}/\.github/workflows/docker-publish\.yml@refs/tags/v`; 16/16 valid), so only the README command stays repository-wide.
Narrowing the README command to the publish workflow and tag refs is in the implementation suggestions.

### F19 — Chain index health check needs no page change

**Severity:** Positive — the "Chain Access → Chain index" check (`sui-indexer` `/healthz`, 200 and
`"ok":true`) was added to the `status-checks` Secret on 2026-10-09 and the live snapshot lists it
operational (`curl /api/status`, 2026-10-10: Identity & Access, Container Registry and Chain Access,
each operational). Re-checked 2026-10-18 against platform-probe 0.1.7, whose default makes a check
without `expect_status` operational only for a 2xx: it changes which verdict the probe computes, not
the snapshot shape, and `parseSnapshot` and the fixtures (the four levels `operational`, `degraded`,
`down`, `unknown`) are unaffected; no page change. The page rendered it unchanged: groups and components are data, the page holds no
check list and shows names, never URLs. The Secret is SOPS-encrypted (age) and mounted by
`platform-probe`, not by this image (B.2).

### F20 — Self-hosted mirror image is signed but not scanned or attested

**Severity:** Info   **Disposition:** DEFERRED (FU-0009; maintainer: the private-registry mirror job fails
without `PRIVATE_REGISTRY_*` credentials; `OPERATOR_TASKS.md` "Image registry credentials")
**Where:** `.github/workflows/docker-publish.yml`, job `mirror-private` (it was `publish-private`, a rebuild; since 2026-10-19 it copies the published image by digest, so the scan, SBOM and provenance of `publish-public` travel with it)
**Update 2026-10-22:** since 2026-10-19 the job (`mirror-private`) no longer rebuilds: it copies the published quay.io image by digest, with its cosign artifacts, and fails unless the digest and signature match, so the scan, SBOM attestation and provenance of `publish-public` travel with the image. What remains is the credentials (`PRIVATE_REGISTRY_USERNAME`/`_TOKEN`, a maintainer item); the disposition stays DEFERRED until the job has run once for real.
**Issue:** (as found) the best-effort mirror job (`continue-on-error`) built and pushed with BuildKit
provenance and keyless-signed the image, but ran no Trivy scan before signing, attached no SBOM
attestation and no `attest-build-provenance`. `PRIVATE_REGISTRY_USERNAME`/`_TOKEN` are not set
(`gh secret list`, 2026-10-10), so the job fails at login and publishes nothing today.
**Impact:** none now (nothing is pushed, nothing deploys from the mirror: the cluster uses
`quay.io`). If credentials are restored, a mirror image could be signed without the scan and
attestations of the public path (IMG-M7, IMG-M8).
**Remediation / evidence:** when the maintainer restores or retires the mirror, the job either gains
the scan, SBOM attestation and provenance steps of `publish-public` or is removed; until then it is
listed as best-effort in B.2. Addressed in the workflow (local, unreleased): the job no longer rebuilds.

### F21 — No build-time check for inline scripts

**Severity:** Low   **Disposition:** RESOLVED (0.1.20, commit `8ce8d13`)
**Where:** `.github/workflows/node-ci.yml`, `Dockerfile`
**Issue:** B.VUE-1 asks for a build-time check that fails when the build emits an inline script not
covered by the CSP. There was none. Then the build emits none: `dist/index.html` carries one
`<script type="module" src="/assets/…js">` and no inline script (checked 2026-10-10); the only inline
script on the live page is Cloudflare's, injected at the edge and covered by the response nonce.
**Impact:** a future dependency or plugin that injected an inline script would be blocked by the
browser rather than caught in CI.
**Remediation / evidence:** `scripts/check-csp-inline.mjs` (the pattern of `docs`/`dev`) scans every
HTML file in `dist/` and fails on an inline `<script>` whose sha256 is not in the CSP's `script-src`
(none are listed), and on a `script-src` that allows `'unsafe-inline'`. It runs in the Dockerfile build
stage against the `CSP` build argument, so the release image cannot be built with one, and in CI
(`npm run check:csp`, reading the Dockerfile's CSP default). Since 0.1.29 the check is the shared `mw-check-csp-inline` bin of `@meddleware/frontend-config` (the local script and its test were removed; its tests live in that package). Pinned by `tests/check-csp-inline.test.ts` (until 0.1.28)
(external module passes, inline fails, hashed inline passes, `'unsafe-inline'` fails, empty dist
fails, Dockerfile CSP read). The compensating control stays: `script-src 'self'` plus the nonce, no
`'unsafe-inline'` (live header 2026-10-10).

### Frontend wave delta review (2026-11-01) — 0.1.25 to 0.1.26 reviewed · 0.1.27 released and deployed 2026-11-05

Scope: the changes since the last substantive entry (2026-10-24, which logged the rename and `robots.txt`/`llms.txt`): `App.vue` rebuilt on `UiAppShell` and `useStatusSnapshot` (its own `useStatus` composable and `StatusDot` deleted: both now come from `@meddleware/ui`), `StatusBanner` and `StatusGroup` slimmed to the shared components, the Dockerfile's CSP check, the five-browser sweep and Lighthouse CI. The package is private (the image is the artefact). The release tool's "re-verified" marks for these releases recorded no review; this section is the review. Read: `App.vue`, `StatusBanner.vue`, `StatusGroup.vue`, `config.ts`, `main.ts`, the Dockerfile and its CSP, `scripts/smoke.sh`, the workflows, and ui's `useStatusSnapshot` and `parseSnapshot` (what the page now delegates to). Ran (with the locally packed `ui` 0.1.38, `design-tokens` 0.1.13, `web-utils` 0.0.2, `frontend-config` 0.0.2): the audit gate (0 not allowlisted; the two `extract-zip` advisories are allowlisted until 2027-01-31), `vue-tsc`, lint (stylelint, eslint, html-validate), `vitest` (2 files, 14 tests), the production build and `check:csp` (no inline script in the built page: the image serves `script-src 'self'`), `npm pack --dry-run` (not applicable: the package is private and ships as an image), and the browser suite on Chromium, Firefox, WebKit, a Pixel 7 and an iPhone 14 with the CI font (DejaVu Sans through fontconfig): **315 passed in 5.1 minutes**.

### F22 — Positive: the page renders exactly what the probe reports, and a failed poll never reads as healthy
**Severity:** Positive
**Where:** `src/App.vue`, `@meddleware/ui` `useStatusSnapshot`
**Evidence:** `useStatusSnapshot` (ui 0.1.38; web-utils 0.0.2) polls `GET /api/status` on the same origin (`connect-src 'self'`), every 15 s while the tab is visible, with a 10 s timeout and a 1 MiB body cap, and accepts only a body `parseSnapshot` validates (unknown statuses become `unknown`, names lose HTML-sensitive characters); an invalid body is an error, never "operational". A failed poll keeps the last good snapshot and says on screen that it may be out of date; with no snapshot yet it shows the error. The sweep covers all four: operational, outage and unknown components, the probe failing (HTTP 503) and the request hanging (loading).

### F23 — Positive: the shared sweep covers every screen and passes on five browsers with the CI font
**Severity:** Positive
**Where:** e2e/a11y.spec.ts (`defineA11ySuite`, AAA `gate`)
**Evidence:** four states — operational, an outage with an unknown component, the probe failing and the request never answering — each at AA and AAA (gating) in all ten theme × season looks, at 320 px, 200% text, in forced colours, under reduced motion and by keyboard, on five browser projects: 315 tests passed with the CI font. The responses are served by the specs through `page.route`; their shape (`generated_at`, `overall`, groups with `name`, `status` and components) equals the live `https://status.meddleware.co.uk/api/status`, compared on 2026-11-05.

### F24 — The shared parser removes `&` from group and component names

**Severity:** Info   **Disposition:** RESOLVED (2026-12-10: `@meddleware/web-utils` 0.0.4 keeps ampersands and quotes, FU-0073 closed; this repository takes ^0.0.5)
**Where:** `@meddleware/web-utils` `parseSnapshot` (`sanitizeName`), shown by `src/components/StatusGroup.vue`
**Issue:** `parseSnapshot` strips `< > & "` from every name "as defence in depth". The page renders names as text (`{{ }}`, proven by `tests/render-escaping.test.ts`), so the stripping adds no protection here, and a name that legitimately contains an ampersand loses it: a group called `Identity & Access` is shown as `Identity  Access` (two spaces; reproduced on 2026-11-07 with web-utils 0.0.3).
**Impact:** wording only; no status is affected. The group and component names come from the platform's checks configuration, so which names are affected is not known to this repository.
**Remediation / evidence:** not fixable in this repository (the parser is shared with the widgets of the other apps). Follow-up: keep the angle brackets and quote out (they are the markup characters) and let `&` through, or drop the stripping and rely on text rendering; then add a case to web-utils' status tests. The page needs no change.

### F25 — Drift: no `CONTRIBUTING.md`, most declarations, workflows and files undocumented
**Severity:** Low   **Disposition:** RESOLVED (2026-11-26, unreleased)
**Where:** the repository had no `CONTRIBUTING.md`, and most files (the configurations, the workflows, the scripts, the components' templates and styles, the tests and the e2e helpers) had no header or line-level comments.
**Remediation / evidence:** `CONTRIBUTING.md` is written; every file carries a header and line-level comments and every declaration a doc comment (`node scripts/check-docs.mjs --report status-ui` in the workspace: all 39 measured files meet the standard). The files synced from `@meddleware/frontend-config` (dependabot, postcss, stylelint, the allow-list) were refreshed from its commented templates with `npx mw-sync --write`; they match the published package only after that package's next release (Phase 5). The built bundle is unchanged: the JavaScript and the stylesheet are byte-identical to the build of the previous commit once the scoped-style hashes (`data-v-…`, which change with any source edit) are normalised; the only shipped difference is one header comment in `index.html`.

### F26 — The image workflow repeated a repository variable in its error
**Severity:** Info   **Disposition:** RESOLVED (2026-11-26, unreleased)
**Where:** `.github/workflows/docker-publish.yml`, step "Assert same-origin API base": when `VITE_API_BASE` was set it printed `Got: <value>`.
**Issue:** the value is a configured address, and the platform's no-echo rule (D146) is to name the key, not repeat the value (an address can carry a user name or a token in its path).
**Impact:** none in practice (the check only fires when someone sets the variable for a public image, and the value would have been an origin); recorded because the rule has no exceptions.
**Remediation / evidence:** the message now says the repository variable is set, and names it. The step still reads the value through `env`, never spliced into the script (F12).

### Delta notes (A11Y lens, `AUDIT_TEMPLATE_A11Y.md`)
- **Support promise:** the shared browserslist (`@meddleware/frontend-config/browserslist-config`); build target through `viteTarget()`; compat lints on.
- **Accessibility gates:** the shared sweep over four states (axe AA and AAA `gate`; 320 px reflow; 200% text; forced colours; reduced motion; keyboard incl. focus not obscured), Lighthouse CI on the production build, `check:csp` for the image's policy, five browser projects in CI.
- **Known exceptions:** none disabled; the 44 px enhanced target size, link purpose, reading order and screen-reader announcements are reviewed from screenshots (`npm run shots`), not automated.
- **Supply chain:** `.github/audit-gate.mjs` with two dated `extract-zip` allowlist entries (dev-only, via `@lhci/cli`, expiry 2027-01-31, D104; OPERATOR_TASKS.md) and the `basic-ftp`/`tmp`/`zod` overrides; Dependabot (npm, Actions, Docker); `@meddleware/frontend-config` is a dev dependency (its audit F5).

## Part B documentation pass (2026-11-26)

Scope: every tracked file of the repository (the app, its two components, the configurations, the tests and the browser tests, the scripts, the workflows and the documents; 45 files, 39 measured by the documentation standard's file measure, 3 excluded) read against the workspace's `docs/operations/DOCUMENTATION_STANDARD.md` and annotated (Part B Phase 1, the thirty-second repository, the first frontend app); the DOCS, RFC, IOP, PRIV and CONF lenses applied for the first time.
After: `npm ci`, `npm run type-check`, `npm run lint:js`, `npm run lint:css`, `npm run lint:html`, `npm test` (22 passed; the 6 built-app checks run with `REQUIRE_DIST=1`), `npm run build`, and `npm run test:e2e` on Chromium (68 passed, the shared storage suite included). The documentation change is comment-only: the built JavaScript and stylesheet are identical to the previous commit's with the scoped-style hashes normalised.
**Not run here:** the four other browser projects, Lighthouse CI, the image build and `scripts/smoke.sh` (they need the CI image, Docker or network access; the changes to those files are comments).

**Front matter (DOCS, RFC, IOP, PRIV and CONF lenses, added 2026-11-26):**

| Field | Value |
| --- | --- |
| Documentation status | ledger (workspace `docs/audit/DOCS_LEDGER.tsv`): 45 tracked files, 39 measured and meeting the standard, 3 excluded (the lockfile, `LICENSE` and the generated `docs/INTEROP.md`), the rest data |
| Required documents | README, CHANGELOG, SECURITY, CONTRIBUTING (added 2026-11-26), LICENSE (0BSD), CLAUDE.md, AGENTS.md: all present |
| Doc lints | `check-docs.mjs` (workspace) is the gate. The shared `eslint-plugin-jsdoc` fragment is switched on here after the Phase 5 release of `@meddleware/frontend-config` |
| Standards spoken | Content Security Policy (W3C), sent as a response header; HSTS (RFC 6797); Web App Manifest (W3C); robots.txt (RFC 9309) and `llms.txt` (a community convention); HTML living standard (`<output>` as the live region, `<time datetime>`, a definition list); WCAG 2.2 AA with AAA contrast; RFC 3339 timestamps; the JSON snapshot of `platform-probe` (`docs/INTEROP.md` lists these and the planned ones) |
| Deviations | none |
| Drafts relied on | none |
| Data a person can take away | none: the page holds no data about anyone |
| Personal data | none |
| Browser storage | none of its own; the colour mode is the shared package's, stored only after the visitor ticks "Remember on this device" (shared `e2e/storage.spec.ts` checks nothing is stored or requested before an action) |
| Requests to other hosts | none: the page polls its own origin's `/api/status` (a build-time `VITE_API_BASE` can name another origin, and must be empty for the public image) |
| Dependencies and exit | `platform-probe` (the snapshot), the static-server image, Cloudflare (tunnel, DNS, cache), quay.io, Docker Hub and the self-hosted registry, GitHub Actions, npm, Sigstore, Trivy and Dependabot; the page is a static bundle and can be served by any static host that sends the documented headers |
| Configuration | `VITE_API_BASE` (build argument, not a secret) and the Dockerfile's `CSP` build argument; no runtime configuration. The workflow's check of `VITE_API_BASE` no longer repeats its value (F26) |

**B.RFC-3 Deviations:** none. **B.IOP:** the snapshot's JSON shape is the interface other software can read from `/api/status`; an OpenAPI description of it is planned (`docs/INTEROP.md`). There is no written deprecation policy beyond the platform's rule that releases before mainnet are patch bumps.

## Section A — Invariant verification matrix

| # | Invariant | Enforced at | Proven by | Status |
| --- | --- | --- | --- | --- |
| I1 | No health evaluation in the browser | `useStatus`; label maps | source | HOLDS (F7) |
| I2 | Every API field renders as text | templates; `parseSnapshot` | `render-escaping.test.ts`; ui `status.test.ts` | HOLDS (F1, F5) |
| I3 | No persistence | `useStatus` | source | HOLDS (F6) |
| I4 | Same-origin API only | `config.ts`; publish assertion; CSP `connect-src 'self'` | workflow; Dockerfile | HOLDS (F4, F8, F12) |
| I5 | Polling is bounded | 10 s timeout, 15 s interval | source | HOLDS |

### Lens categories

| Lens | Category | Status |
| --- | --- | --- |
| TS | Compiler strictness | HOLDS — `strict: true`; `noUncheckedIndexedAccess` is off, and nothing in `src/` indexes untrusted data (the shape is walked by ui's `parseSnapshot`); `vue-tsc` runs in CI and in the build |
| TS | Assertions at trust boundaries | HOLDS — no `any`, `!` or `eslint-disable` in `src/` (grep 2026-10-10); the one untrusted value is `res.json()`, passed straight to `parseSnapshot(raw: unknown)` |
| TS | Runtime validation | HOLDS for shape and types (F1); no size cap before parsing — ADJUDICATED (F17) |
| TS | Network I/O | HOLDS — one `fetch`, 10 s `AbortSignal.timeout`; the URL is `API_BASE` + a fixed path, empty base by default (F4) |
| TS | Promise handling | HOLDS — the one `catch` in `poll` sets the visible error; the `catch` in `formatTime` returns the raw string, rendered as text |
| TS | Money, encoding, secrets in output, dynamic code, caller-keyed lookups | N/A or HOLDS — no amounts, no base64, no logging, no `eval`/`new Function`/dynamic `import()`, label maps keyed by the parsed `StatusLevel` union |
| TS | Supply chain | HOLDS — `npm ci`, audit gate (F3), Trivy, lockfile; no lifecycle scripts of its own (B.TS-2) |
| TS | Publishing | HOLDS — `private: true`; image only |
| TS | Test coverage in CI | HOLDS — `npm test` (8 tests) runs in `node-ci.yml` and so in the release (F15) |
| VUE | Untrusted rendering | HOLDS (I2, F5) — no URL sink, no `v-html` |
| VUE | Colour & links | Covered upstream — every colour is a design-token variable (CLAUDE.md invariant 4); contrast per theme × season is gated in design-tokens/ui, and this repository runs no axe sweep of its own; no running-text links |
| VUE | Build-time configuration | HOLDS (I4) — `VITE_API_BASE` is documented in the Dockerfile, README and `.env.example` and its default matches (empty); not a secret |
| VUE | Test hooks, signing UX, shared wallet, lazy boundaries, dual app/library | N/A — no test mode, wallet, library entry or heavy SDK |
| VUE | Browser storage | none of its own (no `localStorage`/`sessionStorage` in `src/`); colour mode through ui |
| VUE | Estimates | N/A — the "Updated hh:mm:ss" label formats the probe's timestamp; no client-computed values |
| VUE | Chain-access layering | N/A — no chain code |
| VUE | Hosting headers (B.VUE-1) | HOLDS — live headers below; inline-script build check in the image build and CI (F21) |
| IMG | Base images, build context | HOLDS — `node:24-slim` and static-server 0.1.8 digest-pinned; the runtime stage is the first-party static-server; `.dockerignore` excludes `node_modules`, `dist`, `.git`, `.env*.local` |
| IMG | Reproducible build, no secrets in layers | HOLDS — `npm ci`; build args are `VITE_API_BASE` (empty) and `CSP`, none secret; only `dist`, the lockfile and licence notices reach the runtime stage |
| IMG | Build host and emulation | HOLDS (0.1.21) — the build stage is `FROM --platform=$BUILDPLATFORM` (its output is architecture-independent static files) and the runtime stage only `COPY`s into the multi-arch static-server image; `docker-publish.yml` has no `docker/setup-qemu-action` step, so no privileged binfmt step runs in the release; rootless podman build with the 0.1.20 sources: the served tree, lockfile and `THIRD_PARTY_LICENSES` hash identically to the published 0.1.20 image |
| IMG | Runtime user & filesystem | HOLDS — `USER 65534:65534`; pod `runAsNonRoot`, read-only root, no escalation, capabilities dropped, `RuntimeDefault` seccomp, `automountServiceAccountToken: false` (F14) |
| IMG | Runtime configuration | HOLDS — `SERVE_DIR`, `SPA_FALLBACK`, `CACHE_IMMUTABLE_PREFIX` (manifest and image), `CONTENT_SECURITY_POLICY` (image; owner lens VUE B.VUE-1) |
| IMG | Health & resources | HOLDS — probes on `/`; 5m/16Mi requests, 100m/32Mi limits |
| IMG | SBOM & notices | HOLDS — lockfile in the image, SPDX SBOM attested; `/THIRD_PARTY_LICENSES` served (F13) |
| IMG | Scan before sign | HOLDS on the public path (Trivy, then cosign); the mirror job copies that image by digest since 2026-10-19 (no scan of its own needed; F20: credentials only) |
| IMG | Verification command | HOLDS with a note — the cluster check pins `docker-publish.yml@refs/tags/v` (since 2026-10-18); the README command still pins issuer and repository only, not the workflow file or tag ref (F18) |
| IMG | Deployment pinning | HOLDS — digest from `config/images.yaml` in the overlay |
| IMG | Container probe, inline-script build check | HOLDS — `scripts/smoke.sh` in CI; `mw-check-csp-inline` (`@meddleware/frontend-config`) in the build (F16, F21) |

## Section B — Supply-chain, publish-authority & capability matrix

### B.1 Dependency & CVE risk

| Dependency | Pinned version | Liveness dependency? | CVE / audit status | Notes |
| --- | --- | --- | --- | --- |
| `@meddleware/ui` | `^0.1.31` (0.1.31) | `parseSnapshot`, components | clean | latest |
| `@meddleware/design-tokens` | `^0.1.10` (0.1.10) | CSS | clean | latest |
| `vue` | `^3.5.43` | rendering | clean | |
| `vite` / `@vitejs/plugin-vue` | `^8.3.3` / `^6.0.9` | build | clean | |
| `typescript` / `vitest` | `^6.0.0` (6.0.3) / `~5.0.3` | build, test | clean | TypeScript 7 deferred (decision); vitest 5 is the workspace line |
| dev tooling | lockfile | no | GHSA-vfj7-8cjw-p6xm allowlisted to 2027-01-01; `npm audit --omit=dev`: 0 | TS lens B.TS-3 |
| `node:24-slim` (build) | `@sha256:0e0ff40c…f9b6` | no | Trivy filesystem scan in CI; image scan at release (F13) | Node 24 LTS only |
| `static-server` (runtime) | `0.1.8@sha256:e32cf42b…4000` | serves the page | Trivy image scan at release | first-party |

Shared-dependency matrix (TS lens B.1): the project uses none of the `@mysten/*` packages that
ADR-0001 baselines; `vue` ^3.5.43, `typescript` ^6.0.0 and `vitest` ~5.0.3 are in line with the other
Vue repositories (dashboard, landing, treasury-ui, ui: vue ^3.5.43, TypeScript 6, vitest ~5.0.x; the
`~`/`^` spelling of the TypeScript range varies, which is harmless here). There are no first-party
`0.0.x` ranges (both `@meddleware/*` ranges are `^0.1.x`), and the page builds or signs nothing.

### B.TS-2 Install-time code

`package.json` has no `preinstall`, `install`, `postinstall`, `prepare` or `prepublishOnly` script, no
`overrides` and no `allowScripts`. In the lockfile only `fsevents` (macOS-only optional file watcher
for dev tooling) declares an install script; it is not installed on Linux or in the image build.
`npm ci` in the Dockerfile and in CI.

### B.VUE-1 Hosting headers

The only hosting path is the image behind Cloudflare. Seen with `curl -I https://status.meddleware.co.uk/`
on 2026-10-10 (0.1.19; re-checked 2026-10-18 on 0.1.20: HTTP 200 with the same CSP, HSTS, `nosniff`, `X-Frame-Options`, `Referrer-Policy` and `Permissions-Policy` headers):

| Header | Observed |
| --- | --- |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'nonce-…'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'self'; upgrade-insecure-requests` — the per-response nonce is static-server's, for the edge's own script; `'unsafe-inline'` is for styles only; same header on `/THIRD_PARTY_LICENSES`; no `<meta>` CSP |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |
| `Referrer-Policy`, `Permissions-Policy`, `X-Content-Type-Options` | `strict-origin-when-cross-origin`; camera, geolocation, microphone, payment off; `nosniff` |
| Framing | `frame-ancestors 'self'` and `X-Frame-Options: SAMEORIGIN` (no embedding by other hosts) |

`/api/status` is served by `platform-probe`, not this image: `Content-Security-Policy: default-src
'none'; frame-ancestors 'none'`, `Cache-Control: no-store`, `nosniff`, `Access-Control-Allow-Origin: *`
(public, read-only; the other sites' status widget reads it). The build-time inline-script check is
in the image build and CI (F21).

### B.VUE-2 Build inputs and artifacts

Production sourcemaps: none (`vite build` defaults; no `build.sourcemap`). Docker build args are
`VITE_API_BASE` (empty; asserted empty before the public build) and `CSP`; neither is a test-mode
switch (there is no test mode). `.dockerignore` keeps `.env*.local` out of the context (IMG §A).

### B.IMG-1 Publish & attestation

Public path (`publish-public`): multi-arch build (amd64, arm64) with BuildKit provenance (`mode=max`),
Trivy, keyless cosign signature, SPDX SBOM attested with cosign, and GitHub build-provenance
attestations, on quay.io and Docker Hub, none with `continue-on-error`; signed at the index digest.
The self-hosted registry mirror is best-effort (`continue-on-error`), a digest-preserving copy of the published image (so it carries the same signature, SBOM and provenance; no rebuild), and currently fails for lack of credentials (F20). Verification: the README's `cosign
verify` pins the issuer and the repository identity (F18); the cluster check `verify-digests.sh` pins the publish workflow and tag refs since 2026-10-18.

### B.2 Publish authority, capabilities & secret custody

| Authority / secret | Where held | Custody | Gates | Rotation |
| --- | --- | --- | --- | --- |
| `QUAY_TOKEN`, `DOCKERHUB_TOKEN` | GitHub secrets (set 2026-08-27) | robot accounts | image push | scope and rotation date to be recorded (F18) |
| `PRIVATE_REGISTRY_*` | not set | registry robot | best-effort push; the job fails without them | maintainer: restore or retire (F20) |
| image signing | GitHub Actions | cosign keyless | quay.io and Docker Hub (and the mirror when it runs) | n/a |
| `VITE_API_BASE` | repository variable (unset) | not a secret | must be empty (F4) | n/a |
| `status-checks` Secret (`k8s/clusters/meddleware-org/apps/status-checks-secret.enc.yaml`) | cluster, namespace `apps`; SOPS (age) encrypted in the workspace | the age private key stays on the node; the file is safe to commit and keep a durable copy (`OPERATOR_TASKS.md`, done 2026-10-09) | mounted read-only by `platform-probe` only (directory mount, `fsGroup` 65534, mode 0440); this image never sees it | key custody and rotation belong to the platform audit |
| Workflow action pins | `.github/workflows/*` | every action pinned by commit SHA; Dependabot weekly, grouped | `permissions: contents: read`; `id-token` and `attestations: write` only on the publish job | n/a |

## Section C — Test-coverage & hermetic/live split

### C.1 Coverage grade — C (8/8, re-run 2026-10-18)

The render-escaping test mounts `StatusGroup` with HTML in names and asserts it renders as text, and
that an unknown status renders an empty label; `parseSnapshot` itself is tested in ui. Since 0.1.29
`tests/app.test.ts` (6 tests) mounts the whole page against a stubbed `fetch`: the snapshot as a heading and per-group lists,
the visitor's wording, a failed first poll (error, no technical cause, cause on the console), a failed later poll (last status kept and marked out of date) and a body
that is not a snapshot. The inline-script build check (F21) is the shared `mw-check-csp-inline`, tested in `@meddleware/frontend-config`. The suite runs in CI and in the release (F15), and the
built image is probed in CI (F16). Quality gates in CI: `vue-tsc`, stylelint, eslint
(vue-a11y), html-validate, the production build, the licence check, the inline-script check and the Trivy filesystem scan; the
linters and html-validate are quality gates, not security evidence.

### C.2 Hermetic vs. live paths

| Path | Hermetic? | Deferred to | Tracking |
| --- | --- | --- | --- |
| Rendering and parsing | yes | — | `npm test` (CI and release); ui tests (CI) |
| Polling against the real probe | no | live sweep | Phase 7 Chromium sweep; live `/api/status` and `/` headers read with `curl` on 2026-10-10 |
| Built image: served headers, `/THIRD_PARTY_LICENSES`, non-root pod | no | live deployment | manual `curl -I` 2026-10-10 and 2026-10-18; `bootstrap/images/verify-digests.sh` (16/16 valid 2026-10-09 and 2026-10-18); `scripts/smoke.sh` in CI (F16) |

## Section D — Deployment-readiness gates

### pre-localnet

- [x] builds; type-check, three linters, tests green; no secrets — `vue-tsc`, linters and build in CI; `npm test` 8/8 in CI (F15)
- [x] no `v-html`; no dynamic href/src; no secret `VITE_*` value; `VITE_*` inventory matches `.env.example` (F5, F8)
- [x] every `FROM` digest-pinned; `.dockerignore` excludes local env files and installs; lockfile installs (`npm ci`); no secret in `ARG`/`ENV`/`COPY`/`RUN`
- [x] strict type-check; untrusted parser validates every field (F1); no swallowed promises on security paths

### pre-testnet

- [x] deployed with digest pinning; CSP and HSTS verified; `SECURITY.md` present — 0.1.20 digest in `config/images.yaml` and the overlay, headers seen 2026-10-10 (0.1.19) and again 2026-10-18 (0.1.20, `curl -I`) (B.VUE-1)
- [x] 0.1.20 deployed (2026-10-18; 0.1.19 on 2026-10-09); release run green; cosign signature valid against the workflow-anchored identity (`verify-digests.sh` 16/16, 2026-10-18)
- [x] non-root runtime; pod security context complete; probes and limits set (F14)
- [x] audit gate in CI and in the release (via `node-ci.yml`); no install-time code (B.TS-2); nothing to `npm pack` (`private: true`)
- [x] test-mode guards: none needed — no test mode exists (B.VUE-2)
- [x] release gate equals CI for the image (F13)
- [x] every test project runs in CI — `npm test` in `node-ci.yml` (`19860cf`), reached by the release through `verify` (F15)
- [x] container probe in CI — the `image` job runs `scripts/smoke.sh` (F16); inline-script build check — `scripts/check-csp-inline.mjs` in the Dockerfile and CI (F21); 0.1.20, commit `8ce8d13`

### pre-mainnet

- [x] signed images on every public registry; non-root runtime — SBOM attestation and provenance on quay.io and Docker Hub, no `continue-on-error` on that path (B.IMG-1)
- [x] CSP and HSTS deployed on every hosting path — the only path is the image behind Cloudflare (B.VUE-1)
- [x] image scan clean at the release (Trivy, fixable CRITICAL/HIGH) and `npm audit --omit=dev` 0 on 2026-10-10
- [x] every fetch has a timeout; no raw `btoa`/`atob`; no `any`/`as`/`!` at trust boundaries (Section A)
- [ ] registry token scope and rotation recorded — maintainer-only (F18, `OPERATOR_TASKS.md` "Image registry credentials")
- [ ] self-hosted mirror restored with scan and attestations, or retired — maintainer-only (F20): by design settled 2026-10-19 (`mirror-private` copies the published image by digest, so scan, SBOM and provenance travel with it); only the `PRIVATE_REGISTRY_*` credentials remain

## Cross-project themes

- **Supply chain** — signed, attested, digest-pinned images; Trivy (filesystem in CI, image before
  signing at release) plus the npm audit gate; the lockfile and licence notices travel with the image (F13).
- **Workflow hygiene** — operator-set values reach shell steps only through `env` (F12).

## Normative requirements (MUST / MUST NOT)

- **TS-M1–TS-M8** — hold where applicable (TS-M3 and TS-M4 not applicable; exceptions below).
- **VUE-M1–VUE-M9** — M1, M2, M8 hold (M2: no commission IDs, `VITE_API_BASE` is not secret); M3–M7 and
  M9 are not applicable (no test mode, wallet, storage or library entry).
- **IMG-M1–IMG-M8** — hold on the public path (digest-pinned bases, `.dockerignore`, lockfile install,
  no secrets, non-root restricted pod, deploy by digest, signature with SBOM and provenance, scan
  before sign, licence notices, verification command); the self-hosted mirror is best-effort and, since 2026-10-19, a digest copy that carries the public path's scan, signature and attestations (M7/M8 hold once it has run; F20: credentials only); the README verification command pins the repository, not the workflow (F18; the cluster check is workflow-anchored since 2026-10-18).
- **TS-M1–TS-M8 exceptions** — no size cap before parsing (F17).

## Implementation suggestions (SHOULD / MAY)

- MAY add a `useStatus` test with a mocked `fetch` (timeout, non-OK, malformed body).
- (Done 0.1.20) `npm test` in `node-ci.yml` (F15); the inline-script build check (F21); the container
  probe job (F16).
- MAY narrow the documented (README) `cosign verify` identity to the publish workflow and tag refs, as `verify-digests.sh` already does, e.g.
  `--certificate-identity-regexp '^https://github.com/meddleware-hq/status-ui/\.github/workflows/docker-publish\.yml@refs/tags/v.*$'`
  (F18).
- MAY give the Trivy step the same `|| 'meddleware-org'` namespace fallback as the other steps (F13).

## Open questions (`OQ#`)

- **OQ1** — (Decided 2026-09-19: `parseSnapshot` is the validation gate — see F1.)
- **OQ2** — Was `npm install` deliberate? (Decided: no — `npm ci` — see F2.)
- **OQ3** — Is the missing test suite intentional? (Decided: no — render-escaping test added; see C.1.)
- **OQ4** — (Decided: the private-registry image is signed — see F10.)
- **OQ5** — Where does the CSP live? (Decided 2026-10-01: the static-server response header with a
  per-response nonce; no `<meta>` CSP — see F11.)

## Risks

- **Probe liveness** — when `platform-probe` is down the page shows the fetch error.
- **Check content** — the page shows what the probe's `status-checks` Secret lists; a wrong or
  missing check shows as a wrong or missing row, not an error (the Secret's custody: B.2).
- **Edge-injected script** — the page relies on Cloudflare's nonce-tagged script being the only inline
  script; a change in the edge product is caught by the CSP, not by CI (F21).

## Re-verification log

- 2026-09-19 — first-pass baseline (F1–F11).
- 2026-10-01 — static-server 0.1.3 base; CSP moved to the response header (F11).
- 2026-10-03 — re-verified under AUDIT_TEMPLATE.md + TS + VUE + IMG (Phase 7): rewritten to the
  current template (stale versions, test grade and OQs corrected). F12 RESOLVED in 0.1.16 (with ui
  0.1.30, design-tokens 0.1.8). Counts: 2/2.
- 2026-10-03 — 0.1.16 deployed; live sweep clean.
- 2026-10-08 — Lens dates reconciled with the registry (`check-template-dates.mjs`): base 2026-10-08, and SUI_CLIENT/GO 2026-10-08 and TS 2026-10-03 where cited. The changes (AUTH/PLATFORM/MCP/DB registered, the GO token row moved to AUTH, JSR in trusted publishing, layered injection guards) alter no disposition here.
- 2026-10-09 — re-verified at 0.1.19 (deployed; run `v0.1.19` green): every finding re-checked
  against the code, workflows, the manifests, the live headers and the live snapshot. F13 (release =
  full CI, Trivy before cosign, lockfile in the image, `/THIRD_PARTY_LICENSES`) and F14 (static-server
  0.1.7, `USER 65534:65534`) RESOLVED; F15 (vitest not in CI) and F16 (no container probe) ACCEPTED-RISK;
  F17 ADJUDICATED; F18 DEFERRED (`OPERATOR_TASKS.md`); F19 (Chain index check) recorded. Added F20
  (mirror job: no scan or attestations; DEFERRED, maintainer) and F21 (no inline-script build check;
  MITIGATED). Added the IMG, TS and VUE lens categories, B.TS-2, B.VUE-1/2, B.IMG-1 and the
  `status-checks` Secret row to B.2, and ticked Section D with evidence. Stale facts corrected
  (static-server 0.1.3 to 0.1.7, ui 0.1.31, design-tokens 0.1.9). PLATFORM lens not triggered: the Secret
  is the platform's and is mounted by `platform-probe`.
- 2026-10-18 — fix wave (0.1.20, commit `8ce8d13`): design-tokens ^0.1.10, static-server 0.1.8
  (`sha256:e32cf42b…4000`, verified against the quay.io tag API). platform-probe 0.1.7's default-2xx
  rule needs no page change (snapshot shape unchanged; F19). F15 RESOLVED (`npm test` in CI since
  `19860cf`, release via `verify`), F16 RESOLVED (`scripts/smoke.sh` + `image` CI job, run green with
  rootless podman), F21 RESOLVED (`scripts/check-csp-inline.mjs` in the Dockerfile and CI, 6 tests).
  F17 re-checked (stays ADJUDICATED), F18 and F20 left (maintainer). Counts: 8/8 tests; 10 RESOLVED,
  1 ADJUDICATED, 2 DEFERRED. Section D: the two code gates ticked; the two maintainer gates stay open.
- 2026-10-18 — released and deployed (`v0.1.20` = `fe94a6f`, `0.1.20@sha256:8ec62b1b94764ad75843e2aea08b397f082e6907616d05e82a33678e06e8f115`), verified live. Cosign keyless signature verified against the workflow-anchored identity (`verify-digests.sh` 16/16); rollout (`kubectl apply -k`, apps overlay) succeeded; the live page answers 200 with the security headers and the status API reads all components operational (re-read 2026-10-18), consistent with platform-probe 0.1.7's stricter default changing no state. F18 and F20 (maintainer) unchanged.
- 2026-10-18 — cosign identity: the default identity in `bootstrap/images/verify-digests.sh` is now workflow-anchored (`^https://github\.com/meddleware-hq/${name}/\.github/workflows/docker-publish\.yml@refs/tags/v`); all 16 deployed and contingency images verified valid against it (`STRICT=0 bash bootstrap/images/verify-digests.sh`). This audit has no separate cosign finding (the point sits inside F18, DEFERRED for the token inventory), so no disposition changes; the README `cosign verify` command still pins the repository only (`https://github.com/meddleware-hq/status-ui/.*`), which is what remains.
- 2026-10-19 — dependency-bot status checked (read-only): `.github/dependabot.yml` carries the `ignore` rules and the repository has no open Dependabot pull requests (`gh pr list`, 2026-10-19). Versions, findings and gates were not re-examined in this pass.
  - `Dockerfile` on GitHub `main` now pins the `static-server` base at `0.1.9@sha256:af6cc284…edc72` (merged Dependabot docker PR); this repo was not re-released or redeployed for it, so the deployed image is still built on the 0.1.8 base (the stock default CSP added in 0.1.9 is replaced by this repo's own `CONTENT_SECURITY_POLICY`).
  - Dependabot policy encoded in .github/dependabot.yml (majors declined); open PRs merged 2026-10-19
  - `docker-publish.yml`: the private rebuild jobs are replaced by one `mirror-private` job that copies the published quay.io image (and its cosign artifacts) to the self-hosted registry by digest and fails unless the digest and the signature match (build once, promote by digest; committed locally, not yet released; the `PRIVATE_REGISTRY_*` credentials are still unset).
- 2026-10-20 — image build moved off QEMU in 0.1.21 (commit 53243d7): the build stage is `FROM --platform=$BUILDPLATFORM` (its output is architecture-independent static files) and the runtime stage only `COPY`s into the multi-arch static-server image; `docker-publish.yml` has no `docker/setup-qemu-action` step, so no privileged binfmt step runs in the release. Proof with rootless podman: the 0.1.20 sources with only the Dockerfile change give the same SHA-256 for every served file, the lockfile and `THIRD_PARTY_LICENSES` as the published 0.1.20 image, for amd64 (the whole image) and for the former arm64 build (every file the build stage produces; the static-server binary comes from the base, which podman 4.9 resolves to the host architecture). Checks: `npm ci`, type-check, lint, unit tests, build, `check:licenses`, `check:csp`/audit gate. No finding changed.
- 2026-10-22 (audit close-out) — release 0.1.22 (`v0.1.22` = `7a31cbf`; `Publish (Docker)` succeeded; 0.1.21 was the native-cross-compile build of 2026-10-20). Image base: static-server 0.1.11 (Go 1.26.10 standard library, CVE-2026-111943, so the scan-before-sign gate passes; static-server F13). No source change.
  - Stale text fixed: the F20 summary line, the F20 finding, the B.2 IMG row, the supply-chain note and the Section D mirror box now say the mirror is a digest copy since 2026-10-19 and that only credentials remain (maintainer); F20 stays DEFERRED and the box stays unticked. Counts unchanged (10 RESOLVED, 1 ADJUDICATED, 2 DEFERRED, 8 Positive, as last counted).
- 2026-10-24 — repository renamed from `status-page` to `status-ui` (workspace naming convention, `docs/architecture/ADR-0003-naming.md`): package, image, host and path names updated throughout. No finding, disposition or evidence changed.
- 2026-10-24 — ships its own `robots.txt` (Content Signals `search=yes, ai-input=yes`) and `llms.txt` instead of static-server defaults (workspace ADR-0005). No finding changed.
- 2026-11-01 — frontend-wave delta review of 0.1.25 to 0.1.26. Read the app, the two components, the build configuration, the Dockerfile and CSP, the workflows, and the shared status composable it now uses; ran the gates and the five-browser suite with the CI font (315 passed in 5.1 minutes). Nothing to fix in the app's own code: the status path now runs through the shared composable (which web-utils 0.0.2 gave a default 1 MiB body cap); F22–F23 recorded as Positive. The release tool's bare "re-verified" marks were reworded to "released". `**Template:**` dates reconciled to the 2026-11-01 registry (TS/VUE changes add rows; the VUE colour row moved to A11Y, applied in full here) with no disposition change.
- 2026-11-07 — mainnet-readiness sweep (0.1.29). **Wording and audience (D117):** the header brand read "meddleware" and is now "Meddleware"; the footer note "Checks run server-side every 15 s. Results are cached — this page never probes internal services directly." (server-side, cached and probes are not a visitor's words, and the probe interval is configurable, so "every 15 s" was a claim about the platform) is now "The platform checks its own services regularly. This page shows the latest result and refreshes itself about every 15 seconds. “Unknown” means no result is available yet for that service." (the 15 comes from the page's own poll constant); the failed-poll messages no longer show the technical cause ("Could not load status: HTTP 503" is now "Could not load the current status. This page will try again automatically."; "The latest check failed (…). This is the last status received, and it may be out of date." is now "The status could not be refreshed just now. What is shown is the last status received and may be out of date. This page will try again automatically."), and the cause goes to the console once per failure. No group or component name is written in the page or its text (they come from the platform's checks configuration); no network claim exists in the page (nothing says which chains are live), so `networkAvailability` is not needed. Checked and found not real: no `br`, `b`, inline style or click handler in any template; the groups are already headings (`h2` in a card) with a description list of components, the snapshot time is a `<time datetime>`, heading levels do not skip; no `public/CNAME`, `_headers` or `_redirects`; no "operator", "coming soon", "MeddleWare" or build-variable name in anything a visitor sees (`VITE_API_BASE` appears only in README, `.env.example`, `config.ts` and the Dockerfile). `index.html` title and description are accurate. **Shell decision:** `App.vue` keeps its own `UiAppShell` + `AppHeader` + `AppFooter` rather than `AppToolShell`: that component adds a visually hidden `h1` (this page has a visible "Service Status" `h1`, so the page would carry two) and links the footer to a documentation and a developer page for a tool slug that does not exist for the status page; the wallet `actions` slot is unused. **Shared tooling:** `@meddleware/frontend-config` 0.0.7 (`mw-audit-gate`, `mw-third-party-licenses`, `mw-check-csp-inline`, `mw-sync`; `.github/audit-gate.mjs`, `scripts/third-party-licenses.mjs`, `scripts/check-csp-inline.mjs` and the test of the last deleted; `"meddleware": { kind: app, csp: static-strict, lhci: true }`, the allowlist equals the lhci template), `meddlewareApp` (wallet false, the dev `/api` proxy kept) / `vueTestConfig` / the `vue-app` tsconfig base; `tsconfig.build.json` removed (the build is `vue-tsc --noEmit && vite build`, as in the other apps: it emitted declaration files for an app), `@meddleware/ui` 0.1.40 and `@meddleware/web-utils` 0.0.3 (the `parseSnapshot` / `STATUS_LABEL` / `STATUS_HEADLINE` range moved from ^0.0.2 to ^0.0.3; no API change affects the page); `mw-sync --check` added to CI. App-specific and kept: `scripts/smoke.sh` (the image probe). `AGENTS.md` merged into `CLAUDE.md` (package layout, build and run, wording; each statement checked against the code) and reduced to the pointer. **New finding F24 (Info, DEFERRED, FU-0073):** `parseSnapshot` removes `&` from names, so a group called "Identity & Access" is shown as "Identity  Access"; the fix belongs to `@meddleware/web-utils`. **Verified:** `vue-tsc` clean; stylelint, eslint and html-validate clean without disabled rules; 2 test files, 14 tests (new `tests/app.test.ts`, 6: the page's structure, the company spelling, the footer wording without jargon or build names, a failed first poll with no technical cause and the cause on the console, a failed later poll keeping the last status, a body that is not a snapshot; the 6 tests of the removed script went with it, its bin is tested in frontend-config); `vite build`, `check:csp` (no inline script in the built page), `check:licenses` (27 production packages), `mw-audit-gate` (0 not allowlisted; the two `extract-zip` entries still match, FU-0060), `mw-sync --check` ok, Lighthouse CI passed; five-browser Playwright suite with the CI font, 315 passed in 9.5 minutes (the same 315 as 0.1.28; the smoke tests now also check the brand, one list per group, the `<time>`, the footer wording and the error text). Findings F1–F23 unchanged.
2026-11-08 — brand mark and de-enshittification (0.1.30). **Brand:** the header shows the company mark (the Kopimi "K", `BrandMark` from `@meddleware/ui` 0.1.42) before the brand text "Meddleware". **Shell decision:** `AppToolShell` can now omit its documentation links and its hidden heading, but it still does not fit: the page's explanatory footer note ("The platform checks its own services regularly …", which the task keeps word for word) has no slot in `AppToolShell`'s footer (it holds only the copyright line and the links), and moving the note into the page body would change where the wording sits and what the footer contains. So `App.vue` keeps `UiAppShell` + `AppHeader` + `AppFooter`, with `<BrandMark />` added; the footer wording and the Kopimi `CopyrightLine` are unchanged. The app's own `public/favicon.svg` and the `<link rel="icon">` in `index.html` are deleted; `meddlewareApp({ name: 'Service Status' })` (`@meddleware/frontend-config` 0.0.8) emits `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` and `site.webmanifest` and injects the links. **De-enshittification:** grepped `src`, `index.html`, `public`, `README.md`, the Dockerfile and `e2e` for font hosts, `@fontsource`, CDNs, gravatar, analytics, gtag and plausible: none; the page's only network call is the same-origin `GET /api/status`, and no chain endpoint is used. `DO_NOT_TRACK: "1"` is in the `env:` of both workflows. The Dockerfile CSP already equals the `static-strict` profile (`mw-sync --write` changed nothing). `@meddleware/ui` ^0.1.42, `@meddleware/web-utils` ^0.0.4 (already). **Verified:** `vue-tsc` clean; stylelint, eslint and html-validate clean; 3 test files, 21 tests (new: the mark in the header as a decorative image, and `tests/dist.test.ts` over the built `dist/` with `REQUIRE_DIST=1`: the icon set and manifest name "Service Status", one icon, apple-touch-icon and manifest link in `index.html`, no font file or font host, no third-party script/style/image/`url()` load, and no origin beyond this site, namespaces and library strings; added to CI after the build); `vite build` emits the icon set; `check:csp`, `check:licenses` (27 production packages), `mw-audit-gate` (0 not allowlisted; the two `extract-zip` entries still match), `mw-sync --check` ok; Lighthouse CI assertions pass; five-browser Playwright suite with the CI font, 315 passed in 14.6 minutes (the smoke test now also checks the mark is visible and sized). No finding changed status.
2026-11-12 — shared tool shell (0.1.31, FU-0097). **Shell decision reversed:** `@meddleware/ui` 0.1.43 gave `AppToolShell` a `footer-note` slot (rendered after the copyright line) and a `contained` prop (default true), which were the two things the 2026-11-07 and 2026-11-08 decisions named as missing. `App.vue` now uses `<AppToolShell title="Meddleware" slug="status" :docs-url="false" :dev-url="false" :page-heading="false">`: the brand is the shell's default `BrandMark` plus the text "Meddleware"; the docs and developer links are off (the status page has no tool pages on those sites) and the hidden heading is off (the page keeps its own visible `h1`, so there is exactly one); `contained` keeps its default (true), the width the page had; the explanatory note ("The platform checks its own services regularly …", wording unchanged) is in `<template #footer-note>`, so the footer now reads the copyright line first and the note after it (before, the note came first). The hand-written `UiAppShell` + `AppHeader` + `AppFooter` + `ColorModeControl` markup and the local `useColorMode('dark')` call are deleted (the shell's default mode is dark). No finding changed. **Verified:** `vue-tsc` clean; stylelint, eslint and html-validate clean without disabled rules; 3 test files, 22 tests with `REQUIRE_DIST=1` (new: the shell test: one visible `h1`, the note after the copyright line, no documentation or developer link, one brand mark); `vite build`, `check:csp`, `check:licenses` (27 production packages), `mw-audit-gate` (0 not allowlisted; the two `extract-zip` entries still match), `mw-sync --check` ok; five-browser Playwright suite with the CI font, 315 passed in 9.1 minutes.
- 2026-11-26 — Part B documentation pass (0.1.33 plus unreleased): read every tracked file against the documentation standard and annotated it (39 measured files meet it); recorded F25 (documentation drift, RESOLVED) and fixed F26 (the image workflow repeated a repository variable); applied the RFC, IOP, PRIV and CONF lenses for the first time (front matter in the Part B section); type-check, the three linters, 22 unit tests and 68 Chromium browser tests pass, and the built bundle is unchanged.
