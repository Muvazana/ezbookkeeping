# Change flow

Back to [operations](README.md).

## Standard revamp change

1. Sync `main-revamp` locally and cut a short-lived branch named `feat/<id>-<slug>` (for example `feat/51-design-docs`).
2. Keep every change inside the fork-owned allowlist ([repository](../internals/02_repository.md)). Never commit directly to `main` or `main-revamp`.
3. Verify locally ([04_verification.md](../internals/04_verification.md)).
4. Open a pull request against `main-revamp` using `.github/pull_request_template.md`, linking the issue (`Closes #<id>`).
5. Squash-merge into `main-revamp` after review.

## Upstream release sync

1. Fast-forward `main` to `upstream/main` (`mayswind/ezbookkeeping`). Do not commit revamp work to `main`.
2. Merge the target upstream tag into `main-revamp` using a **merge commit** (`git config rerere.enabled true`). Never rebase `main-revamp`.
3. Resolve conflicts, verify stock and revamp builds, and run regression checks.

## Repository settings

| Setting | Expected value |
| :--- | :--- |
| Default branch | `main-revamp` |
| Feature PR merge strategy | Squash merge only |
| Upstream sync merge strategy | Merge commit into `main-revamp` |
| Upstream GitHub Actions workflows | Disabled in favor of fork CI |
| Upstream tags on `origin` | Never pushed (use `v<upstream>-revamp.<n>` instead) |
