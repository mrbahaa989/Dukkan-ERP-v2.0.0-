# Changelog

All notable changes to **Dukkan ERP** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
