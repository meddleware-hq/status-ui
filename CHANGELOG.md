# Changelog

All notable changes to status-page are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- CI: the green-CI read is pinned to the web-foundation commit that refuses a tag on a commit that is not on main, even when the CI fallback would pass (workspace FU-0361).
- Dependencies: an override gives postcss-html (stylelint's HTML/Vue syntax, development only) htmlparser2 ^12, so domutils is 4.1.2 and the high advisories of 2026-12-24 no longer fail the audit.

## [0.1.40] - 2026-12-20

### Changed

- Platform packages moved to their latest releases (`@meddleware/design-tokens` 0.1.19, `@meddleware/ui` 0.1.52, `@meddleware/web-utils` 0.0.10, `@meddleware/frontend-config` 0.0.24).
- The browser-test workflow is read from `meddleware-hq/web-foundation` (the foundation packages moved into that one repository).

## [0.1.39] - 2026-12-19

### Changed

- Published from the GitHub organisation `meddleware-hq`: the repository moved, so the release signature, provenance and registry namespace follow. No code change.

## [0.1.38] - 2026-12-17

### Changed
- The runtime image moves to static-server 0.1.16 (Go 1.26.12): the 0.1.14 base carried five fixable HIGH stdlib advisories (CVE-2026-97044, -97047, -97048, -97049, -97053).

## [0.1.37] - 2026-12-12

- The head advertises the platform's updates feed (RSS, JSON Feed and Atom) for autodiscovery (FU-0188).

## [0.1.36] - 2026-12-10

## [0.1.35] - 2026-12-05

### Added
- The footer carries the trading disclosure a company's website must show ("Meddleware is a trading name of Meddleware Ltd, registered in
  England and Wales, company no. 17599393. Registered office: …" and a contact address), from `AppToolShell` in `@meddleware/ui` 0.1.49.

### Changed
- `@meddleware/ui` ^0.1.49 and `@meddleware/design-tokens` ^0.1.16.

## [0.1.34] - 2026-11-27

- Documentation pass (workspace documentation standard): every file has a header and line-level comments, every declaration a doc comment; `CONTRIBUTING.md` is new. The files synced from `@meddleware/frontend-config` now carry that package's commented templates (`npx mw-sync --write`). `index.html` gains one header comment, which ships in the built page.
- The image workflow no longer repeats the `VITE_API_BASE` repository variable in its error when the variable is set for a public image (audit F26).
- CI: `HOME=/root` is set on the browser-test command only, not the whole job, so the runner no longer warns that it cannot read
  `/root/.docker/config.json`.
- `overrides.chrome-launcher: ^1.2.3`: Lighthouse CI (`@lhci/cli` 0.16.1, the newest) still asks for chrome-launcher 0.13, which pulls
  the deprecated `rimraf` 3, `glob` 7 and `inflight`; 1.2.3 drops them and Lighthouse CI runs unchanged (checked locally). Remove the
  override when `@lhci/cli` moves to chrome-launcher 1.

## [0.1.33] - 2026-11-19

- **Security:** the image is built on static-server 0.1.13 (Go 1.26.11), which fixes CVE-2026-97054 (HIGH, `net/http`) found in
  the 0.1.12 server by the release scan.

## [0.1.32] - 2026-11-19

- Shared packages for the storage rule (D134): nothing is stored before the visitor acts (`@meddleware/ui` remembers the colour
  mode only when asked, `wallet-adapter` keeps a chosen network for the tab only, the docs theme stores no colour mode, expired upload
  records are swept); `e2e/storage.spec.ts` checks it on every build.

## [0.1.31] - 2026-11-12

### Changed

- The page uses the shared tool shell (`AppToolShell`, `@meddleware/ui` ^0.1.43) instead of a hand-written header and footer: its explanatory note ("The platform checks its own services regularly …") sits in the shell's `footer-note` slot, after the copyright line, and the shell's documentation and developer links and hidden heading are left out. The header (the mark and "Meddleware"), the page width, the wording and the copyright line are unchanged.
- Internal: a test of the shell (one visible heading, the note after the copyright line, no documentation links).

## [0.1.30] - 2026-11-12

### Changed

- The header shows the Meddleware mark beside "Meddleware" (`@meddleware/ui` ^0.1.42), and the browser tab, home-screen and web-manifest icons are the shared brand icon set. The app keeps no icon of its own: `public/favicon.svg` and the `<link rel="icon">` in `index.html` are removed, and `meddlewareApp` (`@meddleware/frontend-config` ^0.0.8, `name: 'Service Status'`) emits `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` and `site.webmanifest` and injects the links. The footer wording and the copyright line are unchanged.
- No third-party fonts, scripts, styles, images or analytics: the page's only call is the same-origin status request. CI workflows set `DO_NOT_TRACK=1`.
- Internal: new tests: the mark in the header (unit and end-to-end), and, over the built `dist/` (run in CI after the build with `REQUIRE_DIST=1`), the icon set once per page, no font file or font host, no third-party load and no origin beyond this site.

## [0.1.29] - 2026-11-08

_Also takes `@meddleware/web-utils` 0.0.4, so a group named "Identity & Access" is no longer shown as "Identity  Access"._

### Changed

- Wording for visitors: the header reads "Meddleware"; the footer explains in plain words that the platform checks its own services regularly, that the page refreshes itself about every 15 seconds and what "Unknown" means (no more "server-side", "cached" or "probes"); a failed refresh says what the page will do (try again) and no longer prints the technical cause on the page (it goes to the console).
- Internal: shared build tooling from `@meddleware/frontend-config` 0.0.7 (`mw-audit-gate`, `mw-third-party-licenses`, `mw-check-csp-inline`, `mw-sync`; the local copies and their test are removed), `meddlewareApp`, `vueTestConfig` and the shared tsconfig base; `tsconfig.build.json` removed (the build is `vue-tsc --noEmit && vite build`); `mw-sync --check` in CI.
- Takes `@meddleware/ui` ^0.1.40 and `@meddleware/web-utils` ^0.0.3.
- Tests: a page-level test of the visitor's wording and of failed refreshes; the end-to-end smoke tests check the brand, the lists, the time and the error text. `AGENTS.md` is a pointer to `CLAUDE.md`.

## [0.1.28] - 2026-11-06

### Changed

- Takes `@meddleware/ui` ^0.1.39 (the tab list items use `role="none"`) and the Dependabot merges of 2026-11-06: image bases `static-server` 0.1.12 and a refreshed `node` build image, and newer dev tools.

## [0.1.27] - 2026-11-05

### Changed

- Dependency alignment: `@meddleware/ui` ^0.1.38 (form-field edge contrast, sticky-offset and focus-not-obscured fixes), `@meddleware/design-tokens` ^0.1.13, `@meddleware/web-utils` ^0.0.2 and `@meddleware/frontend-config` ^0.0.2.

## [0.1.26] - 2026-10-31

- Shared shell, status dots from ui and accessibility gates

## [0.1.25] - 2026-10-30

- Dependency updates (minor and patch groups) and workflow action bumps. No source change.

## [0.1.24] - 2026-10-24

### Changed

- Ships its own `robots.txt` (Content Signals `search=yes, ai-input=yes`) and `llms.txt` instead of static-server's defaults.

## [0.1.23] - 2026-10-24

### Changed

- Renamed from `status-page` to `status-ui` (workspace naming convention, `docs/architecture/ADR-0003-naming.md`). No code change beyond names, paths, hostnames and dependency names; the history below keeps the old names.

## [0.1.22] - 2026-10-22

### Changed

- Image base: static-server 0.1.11 (Go 1.26.10 standard library, CVE-2026-111943, so the scan-before-sign gate passes)

## [0.1.21] - 2026-10-20

### Changed

- **Image build: native, no QEMU.** The build stage is `FROM --platform=$BUILDPLATFORM node:…-slim`: the
  output is architecture-independent static files, so the release no longer emulates arm64 and
  `docker-publish.yml` no longer has the `docker/setup-qemu-action` step (a privileged binfmt step). The
  runtime stage still starts from the multi-arch static-server image and only receives `COPY`.
  Proof (rootless podman): the 0.1.20 sources with only this Dockerfile change give a served tree (`/app/public`, the lockfile and `THIRD_PARTY_LICENSES`) with the same
  SHA-256 as the published 0.1.20 image (`sha256:8ec62b1b…`), for every file of the amd64 image,
  and for every file the build stage produces in the arm64 image (the static-server binary comes from the base
  image, which rootless podman 4.9 resolves to the host architecture for the final stage; BuildKit does not).
  No file differs.
- Also ships what merged since 0.1.20: the Node 26 build baseline (`node:26-slim`, `@types/node`), the
  static-server 0.1.9 base image, and the dependency updates in `package-lock.json`.

## [0.1.20] - 2026-10-18

### Added

- Build-time inline-script check (`scripts/check-csp-inline.mjs`, `npm run check:csp`): the image build and CI fail if `dist/` carries an inline `<script>` the CSP does not allow
- Container probe in CI (`scripts/smoke.sh`): the built image runs read-only and non-root, and `/`, the security headers and CSP, the bundle cache header, `/THIRD_PARTY_LICENSES`, the SPA fallback, dot-file and method refusals are checked
- Unit tests for the inline-script check

### Changed

- Depends on design-tokens ^0.1.10; image base moved to static-server 0.1.8
- CI runs the vitest suite in the release gate through `node-ci.yml`

## [0.1.19] - 2026-10-09

### Changed

- Release gate: the release runs the full CI workflow, the image is scanned (fixable CRITICAL/HIGH fail) before it is signed, third-party licence notices are served at /THIRD_PARTY_LICENSES and the lockfile ships in the image for SBOM tools

## [0.1.18] - 2026-10-09

### Changed

- Image base static-server 0.1.7 (Go 1.26.9) and an explicit non-root USER; merged tooling updates; Node CI workflow added (landing)

## [0.1.17] - 2026-10-09

### Changed

- Depends on ui ^0.1.31 and design-tokens ^0.1.9; image base moved to static-server 0.1.6 (OpenRoot, dotfile refusal)

## [0.1.16] - 2026-10-03

### Changed

- `@meddleware/ui` 0.1.30 and `@meddleware/design-tokens` 0.1.8.
- The same-origin API check in the image workflow reads the variable through `env` instead of
  splicing it into the script; CI gates `npm audit` through an expiring allowlist.

## [0.1.15] - 2026-10-02

### Fixed

- Ships the brand favicon (`/favicon.svg`); browsers no longer log a 404 for `/favicon.ico`.

## [0.1.14] - 2026-10-01

### Security

- Dropped the `<meta>` CSP: the response-header policy (with static-server's per-response nonce) is
  the only policy, so Cloudflare's nonce-tagged JavaScript Detections script is no longer blocked.

## [0.1.13] - 2026-10-01

### Security

- Runs on static-server 0.1.3: a per-response CSP `script-src` nonce (lets Cloudflare's injected
  JavaScript Detections script run without `'unsafe-inline'`), HSTS and Permissions-Policy.

## [0.1.12] - 2026-10-01

### Security

- The image now serves a Content-Security-Policy header (static-server `CONTENT_SECURITY_POLICY`),
  scoped to same-origin: `connect-src 'self'`, `base-uri 'none'`, `form-action 'none'`.

### Changed

- `/api/status` fetches time out after 10 s.

## [0.1.0] - 2026-08-27

### Added

- Initial Vue 3 SPA consuming `/api/status` from
  [`platform-probe`](https://github.com/meddleware-hq/platform-probe). Polls every 15 s,
  renders capability-grouped status using `@meddleware/design-tokens` and `@meddleware/ui`.
- `StatusBanner` — hero row: overall status dot + human label + snapshot timestamp.
- `StatusDot` — small coloured indicator mapped to `operational`/`degraded`/`down`/`unknown`.
- `StatusGroup` — card listing component statuses within a capability group.
- Loading skeleton state while the first snapshot loads.
- Error notice via `UiNotice` when polling fails.
- `VITE_API_BASE` build arg for pointing at a remote probe (empty = same-origin in prod).
- Multi-arch Docker image (`linux/amd64`, `linux/arm64`) built on
  `quay.io/meddleware/static-server`, with SBOM, SLSA provenance, and keyless cosign
  signatures.
- CI workflow: tag-triggered publish to quay.io, Docker Hub, and self-hosted registry.
