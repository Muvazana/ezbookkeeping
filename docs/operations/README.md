# Operations

Back to [docs](../README.md).

Runbooks for the maintainer. Pages are numbered in reading order (`NN_topic.md`).

| # | Page | Content |
| :--- | :--- | :--- |
| 00 | [Change flow](00_change-flow.md) | Branch, pull request, squash merge, and repository workflow |
| 01 | [Local development](01_local-development.md) | Prerequisites and verified commands from `package.json`, `build.sh`, and `conf/` |
| 02 | [Backup and restore](02_backup-and-restore.md) | PostgreSQL backup (`pg_dump -Fc`), scratch-database restore test, and verification |
| 03 | [Release flow](03_release-flow.md) | Tag scheme, GHCR container image, deployment handoff, and rollback rules |

## Scope boundary

- Live host configuration, reverse-proxy rules, TLS certificates, backup schedules/keys, and server debugging do **not** live in this repository. They belong in the private deployment and infrastructure repositories (`muvazana-apps` and `muvazana-server-infra` — named only for reference).
- Never record server hostnames, credentials, personal paths, or real financial data here.

End-user guidance belongs in [user](../user/README.md).
