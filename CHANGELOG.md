# Changelog

## [1.4.3](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/compare/v1.4.2...v1.4.3) (2027-01-02)


### Bug Fixes

* **ci:** align CI and dev compose on the Dockerfile's Node major ([#86](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/issues/86)) ([3c2e842](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/3c2e8426264f715cb697b357d6905f7fc9b8a2bf))
* **ci:** pin Dockerfile and dev compose Go to the go.mod minor ([#83](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/issues/83)) ([51669b7](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/51669b7ff45f87984535f4dd646169cdfed76efc))
* **deps:** bump Go to 1.26.12 for stdlib vulnerability fixes ([#79](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/issues/79)) ([a6c6ecc](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/a6c6ecc22a4fcce12998e2258fd4d0ce01b24007))
* **deps:** override workbox-build glob to drop vulnerable minimatch ([#89](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/issues/89)) ([f543480](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/f54348075eae03696a983b1f789fd4c91288f84d))

## [1.4.2](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/compare/v1.4.1...v1.4.2) (2026-08-26)


### Bug Fixes

* **deps:** bump Go toolchain to 1.25.14 for seven stdlib CVEs ([59835a6](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/59835a62b62aeb4267d687370978bd98032f1d3e))
* **deps:** bump Go toolchain to 1.25.14 for seven stdlib CVEs ([2676878](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/2676878a4e6f444595da91ef96b08d74cb0b5c45))

## [1.4.1](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/compare/v1.4.0...v1.4.1) (2026-07-12)


### Bug Fixes

* split X-authentik-groups on "|", not "," ([edf0995](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/edf0995bfb7eb34d8638992b860621e02c695b0d))
* split X-authentik-groups on "|", not "," ([07d0d6c](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/07d0d6c234a85e77943809a7af2d5cb28157b99a))

## [1.4.0](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/compare/v1.3.0...v1.4.0) (2026-07-12)


### Features

* allow live-editing Traefik instances from the UI ([c626ace](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/c626ace519ab37afa25040536261c0ceeca4ec37))


### Bug Fixes

* **deps:** bump Go toolchain to 1.25.12 for GO-2026-5856 ([9b24893](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/9b24893300be0c4eb823c13a09621371169146be))

## [1.3.0](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/compare/v1.2.0...v1.3.0) (2026-06-19)


### Features

* expose app build version via /api/config and sidebar rail ([#22](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/issues/22)) ([5071796](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/50717968a5d767c3e5472e8db62e915220dde55c))
* highlight external routes, inline backends, label internal services ([#27](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/issues/27)) ([5d61594](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/5d61594c77ecdab76614e29e90ee1dda04cdf771))
* **web:** expand chain middlewares inline as a recursive config tree ([#26](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/issues/26)) ([aa1e107](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/aa1e107cbf2accf27bdde5c3b1eeafe5808d49bc))
* **web:** resolve chain middlewares to clickable member nodes ([#25](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/issues/25)) ([0f20d86](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/0f20d86acef6bfde1955d9bc2d8e1094cc7c2dd7))
* **web:** route externals through ingress — per-source dashed boxes + bottom rail ([#28](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/issues/28)) ([61173c9](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/61173c9375dd798c55696792092169b26a85db6b))
* **web:** topology polish — per-source external connectors, mobile spacing, ext flow packets ([#29](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/issues/29)) ([64a5b77](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/64a5b77d5290c31efbf05bbaa254d46e5f8c0e24))


### Bug Fixes

* remove unused React hook imports flagged by CodeQL ([4df384c](https://github.com/s3ntin3l8/traefik-dashboard-aggregator/commit/4df384c4ea06ca623ca73c45ed05a930c76b39ce))

## [v1.2.0] — 2026-06-06

### Features

- **Authentik enrichment** — routers protected by an authentik forward-auth
  middleware now show the authentik **application / provider / outpost** (and
  proxy mode) guarding them in the router drawer; authentik middlewares get an
  `authentik` badge in the tables and the request chain, and their drawer lists
  the applications reached through them. Matching mirrors authentik's own
  routing: the router's host is resolved against the proxy provider's
  `external_host` (single-app mode, exact) or `cookie_domain` (domain mode,
  longest suffix). `chain` middlewares are resolved transitively, so the common
  `strip-identity + forwardAuth` chain pattern is attributed correctly.
  Optional and off by default: set `authentik.url` + a **read-only** API token
  in `config.yaml` (see [docs/authentik.md](docs/authentik.md)); the index
  refreshes at most once per minute, keeps last-good data on errors, and never
  blocks the Traefik poll.

### Changes

- **`LOKI_URL` / `AUTHENTIK_URL` from the environment** — the config examples
  and docs now reference both URLs as `${VAR:-}` loaded from `.env` (via
  compose `env_file`), matching how the credentials already work. Unset vars
  expand to empty, which keeps the "empty disables the feature" semantics.

---

## [v1.1.2] — 2026-06-03

### Fixes

- **Crisp PWA splash logo on Android** — added 1024×1024 `any` and `maskable` icons to the web manifest. Android 12+ renders the launch/splash logo at ~288 dp (≈576–1152 px on 2×–4× screens), so the previous 512 source was upscaled and looked soft. Chrome now has a large enough source to render the splash sharply. Regenerated via `scripts/gen-icons.mjs`.
  - **Note:** Android bakes PWA icons into a cached WebAPK at install time. To see the new splash you must **uninstall the installed app, clear the site's data in Chrome, then reinstall** — a reload or in-place reinstall will keep showing the old cached splash.

---

## [v1.1.1] — 2026-06-03

### Fixes

- **App icon / favicon refresh** — the installed-app (PWA) and browser-tab icons now use a flat `#7c6cff` badge carrying the same waveform glyph as the in-app logo, replacing the earlier gradient badge with a different waveform. Regenerated the full icon set (favicon, apple-touch, PWA 192/512, maskable) from the updated `web/branding/` sources via `scripts/gen-icons.mjs`. Note: already-installed PWAs cache the old home-screen icon; remove and re-add the shortcut to see the new one.

---

## [v1.1.0] — 2026-06-03

### Features

- **Mobile-responsive layout** — below 860 px CSS the app switches to a phone-first layout without touching the desktop view:
  - Off-canvas sidebar triggered by a hamburger in a floating bottom bar; closes on scrim tap, nav selection, or Escape.
  - Floating bottom bar (menu · search · filter pill) with frosted-glass backdrop and safe-area-inset spacing; ≥16 px input font prevents iOS focus-zoom.
  - Instance filter as a multi-select bottom sheet; count badge on the filter button; "Show N nodes" confirm action. Desktop topbar chips also upgraded to multi-select.
  - Card-style rows replace dense tables on all data views (Routers, Services, Middlewares, TCP/UDP, Certificates); detail drawers open full-screen at ≤480 px.
  - Topology switches to a vertical layout on mobile (gateway left, instances stacked, packets flow top→down); desktop horizontal layout unchanged.
  - `100dvh` app container (with `100vh` fallback) and `viewport-fit=cover` fix mobile browser-chrome clipping and activate safe-area env vars.
- **PWA / installable app** — Vite PWA plugin adds a Workbox service worker that pre-caches the shell; the app is installable from the browser.

### Fixes

- Workbox service worker no longer bypasses Authentik forward-auth on the first load (SW scope restricted so auth-gated paths are never served from cache before the proxy can challenge them).

### Maintenance

- Go bumped to 1.25.11, addressing two stdlib CVEs reported by govulncheck:
  - `GO-2026-5039` — `net/textproto` unescaped inputs in errors
  - `GO-2026-5037` — `crypto/x509` inefficient hostname parsing

---

## [v1.0.2] — 2026-06-03

### Features

- Global omnibox search modal on the Overview page: typing opens a grouped results panel (HTTP Routers, Services, Middlewares, TCP/UDP, Certificates); clicking a result navigates to the target tab with the search term pre-applied and the detail drawer opened.
- Clear button (×) in the search field.

### Fixes

- Search modal correctly overlays page content (stacking context fix).
- Modal scoped to Overview only; all other tabs use inline row filtering.
- Clicking outside the modal dismisses it.
- Search term preserved when navigating from the modal so the target tab opens pre-filtered.
- Router cert resolver errors surfaced in the Overview attention panel.
- Cert resolver detection improved: cross-references actual certificates instead of relying on resolver name matching.
- TLS cert coverage detection uses host matching rather than resolver name.

---

## [v1.0.1] — 2026-06-02

### Features

- Search bar and instance filter chips work on the Overview page: filters the "Routes needing attention" panel (searches name, rule, service, and instance) and the instance health cards. When more than 10 results match, a "+N more" footer links to the full HTTP Routers view.

### Maintenance

- Release image publishing moved to tag-triggered workflow only; pushes to `main` build-validate without pushing to GHCR.

---

## [v1.0.0] — initial release
