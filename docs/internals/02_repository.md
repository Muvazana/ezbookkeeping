# Repository

Back to [internals](README.md).

Branch strategy, ownership boundaries, and tag naming copied from [issue #1](https://github.com/Muvazana/ezbookkeeping/issues/1).

## Branches

| Branch | Purpose | Rules |
| :--- | :--- | :--- |
| `main` | Pure fast-forward mirror of `upstream/main` (`mayswind/ezbookkeeping`) | Never commit or open revamp PRs here |
| `main-revamp` | Default branch and the only deployed branch (created from upstream tag `v2.2.0`) | Receive feature PRs via squash merge; receive upstream releases via merge commits (`rerere` enabled), never rebase |
| `feat/<id>-<slug>` | Short-lived task branch cut from `main-revamp` | One topic per PR; squash-merged into `main-revamp` |

## Upstream-owned vs fork-owned paths

| Ownership | Paths | Notes |
| :--- | :--- | :--- |
| **Upstream-owned** (do not modify for revamp) | `pkg/`, `cmd/`, `conf/`, `go.mod`, `go.sum`, `src/stores/`, `src/lib/`, `src/models/`, `src/core/`, `src/consts/`, `src/locales/`, `src/views/` (including `src/views/base/`), `src/components/`, `src/router/`, `src/styles/`, `Dockerfile`, `build.sh`, `package.json`, `package-lock.json`, `vite.config.ts` | Shadow a view by aliasing it from `vite.revamp.config.ts` to a file under `src/revamp/`. Adding an npm dependency modifies `package.json` and requires its own issue |
| **Fork-owned** (allowlist) | `src/revamp/**`, `scripts/revamp/**`, `docs/**` (see note below), `.revamp/**`, `vite.revamp.config.ts`, `Dockerfile.revamp`, `.github/**`, `AGENTS.md` | Keep all revamp work inside these paths |

> [!NOTE]
> Issue #1 currently lists `docs/revamp/**` as the documentation allowlist path. Because upstream `v2.2.0` has no top-level `docs/` directory and issue [#51](https://github.com/Muvazana/ezbookkeeping/issues/51) specifies `docs/` (`docs/README.md`, `docs/internals/`, `docs/operations/`, `docs/user/`), update the allowlist line in issue #1 to `docs/**` when approved.

## Release tags

- Never push upstream tags to `origin`.
- Fork release tags follow `v<upstream>-revamp.<n>` (for example `v2.2.0-revamp.1`).
- See [operations/03_release-flow.md](../operations/03_release-flow.md) for the release contract.
