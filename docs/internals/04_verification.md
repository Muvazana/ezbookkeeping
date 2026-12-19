# Verification

Back to [internals](README.md).

Commands verified in `package.json` and `build.sh` on this branch (`v2.2.0` baseline).

## Frontend checks

| Check | Command | Source |
| :--- | :--- | :--- |
| Type check + lint | `npm run lint` (`vue-tsc --noEmit && eslint . --fix`) | `package.json` |
| Unit tests | `npm run test` (`vitest run`) | `package.json` |
| Stock production build | `npm run build` (`cross-env NODE_ENV=production vite build`) | `package.json` |
| Preview built output | `npm run serve:dist` (`vite preview`) | `package.json` |
| Revamp production build | `TBD` (pending `vite.revamp.config.ts` in [#5](https://github.com/Muvazana/ezbookkeeping/issues/5)) | — |

> [!NOTE]
> `npm run lint` runs `eslint . --fix` and may modify files in place. Check `git status` after running it so upstream-owned files stay clean.

## Scripted builds (`build.sh`)

| Target | Command | Notes |
| :--- | :--- | :--- |
| Frontend bundle | `./build.sh frontend` | Supports `--no-lint`, `--no-test`, `-r`/`--release` |
| Backend binary | `./build.sh backend` | Builds Go backend binary |
| Package archive | `./build.sh package -o <filename>` | Bundles backend and frontend |
| Docker image | `./build.sh docker -t <tag>` | Stock Dockerfile; revamp image uses `Dockerfile.revamp` ([#6](https://github.com/Muvazana/ezbookkeeping/issues/6)) |

## Design & UI verification (planned)

| Check | Tooling | Issue |
| :--- | :--- | :--- |
| Design audit | FigCraft `design.audit` / `design.fix` on `ezbookkeeping-design-system.figcraft` | [#51](https://github.com/Muvazana/ezbookkeeping/issues/51) |
| Visual regression & a11y | Playwright harness | [#20](https://github.com/Muvazana/ezbookkeeping/issues/20) |
| Write-contract safety | Write-contract test harness | [#21](https://github.com/Muvazana/ezbookkeeping/issues/21) |
| Performance budgets | Bundle size + Web Vitals profile | [#4](https://github.com/Muvazana/ezbookkeeping/issues/4), [#41](https://github.com/Muvazana/ezbookkeeping/issues/41) |

## Docs-only changes

Docs-only pull requests verify:

- Every modified path is under `docs/` (or the fork allowlist).
- No secrets, personal local paths, server hostnames, or raster PNG exports are committed.
- Links resolve to real files or GitHub URLs.
- No upstream-owned files or code were modified.
