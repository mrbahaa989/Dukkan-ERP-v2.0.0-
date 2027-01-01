# Changelog

All notable changes to **Dukkan ERP** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.0] — 2027-01-01

### Added
- **Storefront account module**: Extracted customer account modal logic (auth, orders, addresses, profile) into `public/store-account.js` using 100% `safeHtml` / `DK_SAFE.setHtml`, automatically bundled by `scripts/build-assets.mjs`.
- **Backend & frontend modularization wave**:
  - Backend: Extracted `src/routes-sales-csv.js`, `src/field-reps-sales.js`, `src/command-center-engines.js`, `src/sync-apply-sales.js`, `src/eta-docs.js`, `src/routes-reps-owner.js`, `src/app-wiring.js`, and `src/rep-security-risk.js` while preserving 100% of exports.
  - Frontend: Extracted `public/pages-reps-tabs.js` (`window.DK_REPS_TABS`), `public/pages-rep-app-views.js` (`window.DK_REP_APP_VIEWS`), and `public/saas-admin-views.js` (`window.DK_SAAS_ADMIN_VIEWS`).
- **Expanded automated tests**:
  - Added `test/admin-modules.test.js` and `test/sqlite-migration-contracts.test.js` (PG schema parity, `VACUUM INTO` & JSON backup integrity/restore round-trip, idempotent legacy `dukkan.json` migration, and dual-process exclusive locking).
  - Added static XSS regression test in `test/security-xss.test.js` enforcing zero direct `.innerHTML =` or `insertAdjacentHTML(` writes across `public/*.js` outside `public/safe-html.js`.
  - Added Playwright E2E coverage in `test/e2e/hardened-pages.spec.mjs` and `test/e2e/full-coverage.spec.mjs` covering `#purchases`, `#accounting`, `#reps`, `#eta`, `#hardware`, `#owner`, `#command` (all 6 tabs), `#pos` discount & mixed split-payment checkout, `#launch`, `/inbox`, XSS payload regression, and mobile RTL/LTR overflow checks.

### Changed
- **Completed `safeHtml` / `DK_SAFE.setHtml` rollout across all `public/*.js`**: Eliminated all direct `.innerHTML =` and `insertAdjacentHTML(` writes across public, customer-facing, ERP, POS, command, admin, and SaaS scripts (loaded `/safe-html.js` on `track.html`, `receipt.html`, `portal.html`, `signup.html`, and `inbox.html`), keeping `public/pos-ui.js` under 700 lines.
- **Modularization waves**: Split `src/routes-admin.js` (`routes-admin-sync.js`, `routes-admin-backups.js`), `src/hq-store.js` (`hq-store-schema.js`, `hq-store-licenses.js`), `src/books.js` (`books-purchases.js`), `src/routes-sales.js`, `src/field-reps.js`, `src/command-center.js`, `src/sync-apply.js`, `src/eta.js`, `src/routes-reps.js`, `src/app.js`, `src/rep-security.js`, `public/pages-reps.js`, `public/pages-rep-app.js`, and `public/saas-admin.js`.
- **Cleaned duplicate script tags** in `public/saas-admin.html` (`safe-html.js` and `saas-admin-tabs.js`).

## [2.0.0] — 2026-12-31

### Added
- **Full asset bundling for all 15 HTML pages**: `scripts/build-assets.mjs` now flattens CSS `@import` rules (`landing.css`, `public-pages.css`), minifies JS/CSS with SHA-256 hashes, and rewrites all 14 standalone HTML pages in addition to `index.html`.
- **Standalone HTML resolution helper**: `resolvePublicHtmlPath()` in `src/app-static.js` serves bundled `dist/public/*.html` and `dist/public/sw.js` with `no-cache` while serving hashed `/dist-assets/*` with `public, max-age=31536000, immutable`.
- **External vault key enforcement**: Added `getVaultKeyStatus()` and `REQUIRE_EXTERNAL_VAULT_KEY=true` support in `src/secrets-vault.js`, `src/integrations-readiness.js`, `scripts/production-preflight.mjs`, and `.env.example`.
- **PostgreSQL contract & performance tests**: Added `test/pg-contract.test.js` and `test/e2e/perf-and-bundle.spec.mjs`, plus HTTP p50/p95 and bundle-budget metrics in `scripts/load-benchmark.mjs`.
- **New npm scripts**: `test:security`, `test:pg`, and `format:check:all` (now enforced in `.github/workflows/ci.yml`).
- **Release documentation**: Added `CHANGELOG.md` and `docs/RELEASE_NOTES_v2.0.0.md`.

### Changed
- **Unified version to `2.0.0`**: Updated `package.json`, `package-lock.json`, `desktop/package.json`, `public/sw.js`, `public/cloud-sync.js`, `public/landing-schema.json`, `public/guide.html`, `src/rep-security.js`, `README.md`, and delivery documentation.
- **Template & URL hardening**: Rolled out `safeHtml` / `DK_SAFE.setHtml` and `safeUrl` sanitization across `public/store.js`, `public/pos-ui.js`, `public/pages-fin.js`, `public/pages-reps.js`, `public/pages-enterprise.js`, `public/core-pages.js`, `public/receipt.js`, `public/track.js`, `public/portal.js`, and `public/app.js`.
- **Modularized `src/routes-admin.js`**: Extracted multi-device sync transport & branch summary into `src/routes-admin-sync.js` and tamper-safe backup/restore routes into `src/routes-admin-backups.js`.
- **Single lockfile**: Removed duplicate `bun.lock` and synchronized `package-lock.json` to `2.0.0`.
- **Dependency hygiene**: Added `overrides.minimatch` (`^11.0.33`) and unified Prettier formatting across all JS/TS/MJS/test files.

### Fixed
- **Onboarding wizard name collision**: Renamed the 3-step command-center template wizard in `public/pages-command.js` to `openCommandOnboardingWizard` so it no longer overwrites the 5-step onboarding wizard (`#onbWiz`) used by `#launch`.
- **Duplicate floating language toggle on mobile**: Updated `public/i18n-pages.js` to skip/remove `#dkFloatingLangBtn` inside `#app` views that already provide a native language toggle, preventing overlap with the password input on mobile viewports.
- **Playwright E2E runner compatibility**: Added optional `PLAYWRIGHT_EXECUTABLE_PATH` support in `playwright.config.mjs`.

## [1.9.0] — Prior Release
- Commercial readiness pack, `#owner` central console, `#command` 5-engine decision center, ETA e-Invoice/e-Receipt sandbox pipeline, SQLite v2 indexes, multi-tenant SaaS architecture, WhatsApp Cloud API inbox, and Windows/Android packaging workflows.
