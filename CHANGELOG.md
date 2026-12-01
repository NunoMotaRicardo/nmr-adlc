# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.3.0] - 2026-12-01

### Added
- Dedicated Core agent plugin manifests: `.antigravity-plugin/plugin.json` (with `displayName`, `logo`, and `suggestedPrompts`) and `.codex-plugin/plugin.json` (with Codex `interface`, `composerIcon`, and `logo`).
- Enriched `.cursor-plugin/plugin.json` with `displayName`, `category`, and `logo`.
- NMR family logo assets (`assets/icon.svg` and `assets/logo.png`).
- Manifest validation and release scripts (`scripts/check-versions.sh`, `scripts/release.sh`) and CI workflow (`.github/workflows/ci.yml`).

### Removed
- Root `plugin.json` (replaced by `.antigravity-plugin/plugin.json` so Antigravity loads the dedicated manifest natively; Copilot CLI uses `.claude-plugin/plugin.json`).

## [0.2.0] - 2026-11-12

### Added
- Configurable `specs`, `planning-docs`, and `user-docs` folders in `.sdlc/repo-structure.md` and the `setup` skill.
- Developer lifecycle skills: `brainstorm`, `research`, `prototype`, `diagnose`, `pm`, `implement`, `pr-review`, and `setup`.

[Unreleased]: https://github.com/NunoMotaRicardo/nmr-adlc/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/NunoMotaRicardo/nmr-adlc/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/NunoMotaRicardo/nmr-adlc/releases/tag/v0.2.0
