# Release flow

Back to [operations](README.md).

Release contract copied from [issue #1](https://github.com/Muvazana/ezbookkeeping/issues/1).

## Tag scheme

- Release tags follow `v<upstream>-revamp.<n>` (for example `v2.2.0-revamp.1`).
- Cut release tags from `main-revamp` only.
- Never push upstream tags (`v2.2.0`, etc.) to `origin`.

## Container image

- Tagging `v<upstream>-revamp.<n>` triggers building and publishing `ghcr.io/muvazana/ezbookkeeping:<version>` (full build from source via `Dockerfile.revamp`, tracked in [#6](https://github.com/Muvazana/ezbookkeeping/issues/6)).
- Dev-only components (such as the component gallery in [#19](https://github.com/Muvazana/ezbookkeeping/issues/19)) must be excluded from production builds.

## Deploying

1. Run the backup and scratch-database restore drill ([02_backup-and-restore.md](02_backup-and-restore.md)).
2. Update the `FROM` image version in the private deployment repository (`muvazana-apps`) via pull request.
3. Verify the running app version in About ([#43](https://github.com/Muvazana/ezbookkeeping/issues/43)) and smoke-test critical flows.

## Rollback

- Reverting the `FROM` version pull request in the private deployment repository rolls back the **application container only**.
- **Rollback does not roll back database state or browser storage.** Because the revamp makes no schema changes and preserves browser storage keys (`ebk_app_settings`, `ebk_user_draft_transaction`, language caches, tokens, lock state), rolling back to the previous image remains safe only while those invariants hold.
- PWA upgrade and rollback rehearsal procedure: `TBD` ([#40](https://github.com/Muvazana/ezbookkeeping/issues/40)).
