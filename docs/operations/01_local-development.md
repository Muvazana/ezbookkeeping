# Local development

Back to [operations](README.md).

Only commands verified in `package.json`, `build.sh`, and `conf/ezbookkeeping.ini` on this branch (`v2.2.0`).

## Prerequisites

- Node.js compatible with `@tsconfig/node26` / Vite 8 and npm (for frontend tooling in `package.json`).
- Go toolchain (for `./build.sh backend`; check `go.mod` for exact version).
- Fake/sample data only when capturing design references, screenshots, or local test fixtures.

## Verified frontend commands (`package.json`)

| Action | Command |
| :--- | :--- |
| Install dependencies | `npm install` (or `npm ci` to match `package-lock.json`) |
| Start Vite dev server | `npm run serve` |
| Type-check and lint | `npm run lint` (`vue-tsc --noEmit && eslint . --fix`) |
| Run unit tests | `npm run test` (`vitest run`) |
| Build stock production bundle | `npm run build` |
| Preview built bundle | `npm run serve:dist` |

## Verified build script (`build.sh`)

```sh
./build.sh frontend              # frontend build (supports --no-lint, --no-test, -r)
./build.sh backend               # Go backend binary
./build.sh package -o <archive>  # backend + frontend archive
./build.sh docker -t <tag>       # stock Docker image
```

## Configuration

- Stock default configuration lives in `conf/ezbookkeeping.ini`. Do not modify `conf/ezbookkeeping.ini` for revamp work; pass overrides via environment variables or untracked local config files outside git.
- Revamp dev/build commands using `vite.revamp.config.ts` are `TBD` until [#5](https://github.com/Muvazana/ezbookkeeping/issues/5) lands.
