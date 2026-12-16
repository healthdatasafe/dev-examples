# Changelog

## [Unreleased]

### Changed
- `weight-quickstart`: ws 8.21.3 -> 8.23.3 in the lockfile (Dependabot high, GHSA-37g9-w4hg-h9qr, via engine.io-client 6.6.9).
- Lint toolchain: eslint 10 and neostandard 0.14.1 (dev only, no code change).

## 1.0.0 — 2026-11-17

### Added
- **`weight-quickstart`**: the smallest Health Data Safe web app (plain JavaScript, Vite, `hds-lib`). Sign-in button
  with a commented demo/production switch, a form that stores a weight (`body-weight`, `mass/kg`), and the list of
  stored weights. Permissions built from item keys with `forItemKeys` (`contribute`). Runs on `http://localhost`,
  no HTTPS setup.
- Repository layout: one self-contained folder per example, root lint (neostandard, semicolons), BSD-3-Clause.
