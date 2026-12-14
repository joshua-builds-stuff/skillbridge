# Verification

**TL;DR:** A disposable copy passes all six required checks with 30 fixture tests.

<!-- wtfm:revision -->
> Documents **v0.1.0** (`dd58a45`) · Doc revision **3** · Updated 2026-12-14
> Latest change: Verified SDK 2.5.1 compatibility, dependency updates, and hook redaction
<!-- /wtfm:revision -->

This proves the build and simulated-host behavior, not every OpenCode client or platform.

## Current checks

| Check | Observed result |
| --- | --- |
| Clean dependency install | Pass: `npm ci --offline --ignore-scripts --no-audit --no-fund` |
| Typecheck | Pass: `npm run typecheck` |
| Fixture tests | Pass: `npm test`, 30 tests |
| Build | Pass: `npm run build` |
| Root entrypoint | Pass: `npm run test:entrypoint` |
| Package dry run | Pass: `npm pack --dry-run` |

Offline verification uses macOS, Node.js 24, Bun 1.4.4, the locked dependency graph, a
temporary home, and an isolated local npm cache (`--offline --ignore-scripts`); Linux
`unshare` network-namespace enforcement in `wtfm-verify.sh` is omitted on macOS. No live
Executor credential is supplied. `.wtfm.yaml` defines commands and timeouts. The GitHub
workflow runs the same typecheck, test, build, entrypoint, and dry-run package checks on
Linux (`ubuntu-latest`) with Node.js 22 and Bun 1.4.2. Online registry advisory audits
are not run during offline verification; see [security-audit.md](security-audit.md).

The tests cover manifest integrity, binary and Unicode data, safe paths, duplicate
catalog IDs, read-only transport, registration, permission-denial fixtures, concurrent
hydration, offline reuse, refresh/cache races, cleanup retries, extended v2.5 hook
failure redaction, and credential files.

Privacy regressions cover stale-cache recovery across restart, paginated and
unchanged-catalog cleanup, and redaction of synthetic response and filename data
from remote errors.

## Live-host scope

An earlier T3 Code smoke test activated the pre-rename plugin, exposed qualified
skills and commands, and loaded selected remote instructions. That result does not
verify every client control, current catalog, SDK version, or platform.

The renamed plugin's build and simulated host are verified here. A full stock-host
integration suite is not included. The GitHub workflow runs the local checks but
does not contact Executor or test T3 Code's frontend.

## Documentation migration

The README now starts with Git installation and a data-flow diagram. Configuration
and task details also appear in the user guide. Implementation details are in the
maintenance guide. The HTTP-versus-MCP rationale is preserved. Initial review notes
remain in `AUDIT.md`; change history is in `CHANGELOG.md`.

No screenshots are captured: the plugin has no standalone UI. Static secret and
infrastructure checks are reported in [security-audit.md](security-audit.md).
