# Changelog

All notable changes are documented here. This project follows Keep a Changelog.

## [Unreleased]

### Added

- Standalone OpenCode V2 plugin for live Executor skill catalogs and on-demand bundles.
- Qualified native skills and slash commands, plus verified remote-file tools.
- Integrity checks, protected credential-file support, and location-scoped cache storage.
- Git-based installation, user and implementation guides, and security documentation.

### Changed

- Renamed the package, plugin ID, repository folder, and virtual skill root to SkillBridge.
- Kept `executor-org-*`, `executor-user-*`, `executor_skill_load`, and `executor_skill_file` names stable.
- Updated the pinned development `@opencode/plugin` SDK to `2.5.1` (`#3`) while keeping the `>=2.0.17 <3` peer range.

### Security

- Refresh warnings no longer print exception messages from remote validation failures.
- Credential-file validation and reading use the same opened file handle.
- Remote parsing, schema, integrity, and transport failures use fixed diagnostic messages without response bodies or private filenames.
- Stale bundle keys are reconciled against the active catalog so failed cleanup is recovered after restart.
- Pinned patched `undici` override ranges (`^8.12.2` and `node-gyp` `^6.29.1`) and updated indirect `cross-spawn` to `7.1.2` (`#2`, `#3`).
- Added regression coverage for extended v2.5 `execute.before` hook redaction and retry hydration, and refreshed verification records.

### Fixed

- Refresh cleanup cannot delete a newly hydrated revision's cached bundle.
- Cache cleanup retries survive persistence and registry reload failures.
- Duplicate qualified skill IDs are rejected before registration.
- Credential-file fixtures use the system temporary directory on clean CI runners.
