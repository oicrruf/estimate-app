# App CI phases

The existing workflow triggers, read-only `contents` permission, Node `24.15.0`, and protected `verify` context remain. Each visible phase uses `npm ci` from the lockfile; setup-node's npm cache avoids repeated package downloads.

| Status check | Commands and scope |
| --- | --- |
| `angular-quality` | `npm run lint`, `npm run typecheck` |
| `angular-tests` | `npm run test` |
| `contracts` | `npm run contract:check`, then the fixed-source canonical API lineage check |
| `openspec-metadata` | `npm run policy:check`, `npm run openspec:check`, plus PR-only title and exact-head commit identity validation |
| `production-build` | `npm run build` |
| `secrets` | Existing Gitleaks job, unchanged |
| `dependency-review` | Existing high-severity npm audit job, unchanged |
| `verify` | Protected summary, succeeds only when every preceding job reports `success` |

`verify` uses `always()` and explicitly depends on all seven jobs. A failure, skipped job, cancelled job, missing dependency, or unknown result makes it fail. If the entire workflow is cancelled before the summary can run, the required context cannot turn green. `npm run policy:check` includes synthetic status tests for all seven dependencies. On a push, the PR-specific title and identity step is skipped as before; every other check still runs.

The jobs remain separate to show failures by phase. The existing `npm run check` remains the local one-command equivalent of the app checks. No branch ruleset, deployment, credentials, or API code execution changes are part of this split.

## Pinned transitive dependency correction

The unchanged `develop` lockfile at `574a3a54c643da77097a7a72271950c42322da93`
resolved `@fission-ai/openspec@2.2.0` to `cross-spawn@7.0.6`, which npm audit
flags under [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m).
OpenSpec pins that transitive version exactly. An npm override scoped to OpenSpec
selects `cross-spawn@7.1.2`, a patched 7.x release, without changing the
OpenSpec version or any other lockfile package. This is dev tooling only; the
Angular runtime bundle and the audit threshold are unchanged. Verify with a
clean `npm ci`, `npm audit --audit-level=high`, and `npm run check`. Remove the
override only after a reviewed upstream OpenSpec release resolves a patched
version and those same checks pass without it.
