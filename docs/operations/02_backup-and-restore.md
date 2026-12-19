# Backup and restore

Back to [operations](README.md).

Production uses PostgreSQL. Deployment details, credentials, backup schedules, and encryption keys live in the private deployment/infrastructure repositories (`muvazana-apps` and `muvazana-server-infra`), never in this repository.

## Contract

- Rolling back an application image does **not** roll back the database.
- Every production deploy must be preceded by a verified backup and a restore drill into a scratch database.
- Never add custom columns or indexes to upstream-owned tables; the backend runs xorm `Sync2` on startup.

## Backup (`pg_dump -Fc`)

Create a custom-format PostgreSQL dump using connection parameters supplied via environment variables (`PGHOST`, `PGPORT`, `PGUSER`, `PGDATABASE`, and password via `.pgpass` or `PGPASSWORD` from your secret store):

```sh
pg_dump -Fc --no-owner --no-acl -f "<backup-file>.dump"
```

Verify the dump table of contents is readable:

```sh
pg_restore --list "<backup-file>.dump" | head
```

## Restore drill into a scratch database

Restore into a **separate scratch database** — never overwrite the production database during a drill:

```sh
createdb "<scratch_db>"
pg_restore --no-owner --no-acl -d "<scratch_db>" "<backup-file>.dump"
```

Verify row counts and key totals match the source snapshot before dropping the scratch database:

```sh
psql -d "<scratch_db>" -c "SELECT table_name, (xpath('/row/cnt/text()', query_to_xml(format('SELECT count(*) AS cnt FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count FROM information_schema.tables WHERE table_schema = 'public' ORDER BY table_name;"
```

Compare critical ledger totals (for example transaction count, account count, and sum of account balances/amounts in integer minor units) against the production read-only baseline, record the check result in the deploy checklist ([#10](https://github.com/Muvazana/ezbookkeeping/issues/10)), and then remove the scratch database (`dropdb "<scratch_db>"`).

Exact automated scripts and retention schedules: `TBD` (tracked in the private infra repositories and [#10](https://github.com/Muvazana/ezbookkeeping/issues/10)).
