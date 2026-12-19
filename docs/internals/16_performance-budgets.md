# Performance budgets

Back to [internals](README.md).

Copied from [issue #1](https://github.com/Muvazana/ezbookkeeping/issues/1) (single source of truth). Do not invent alternate budgets here; update issue #1 first if a target changes.

## Budgets (measured against the stock `v2.2.0` baseline)

| Metric | Budget | Notes |
| :--- | :--- | :--- |
| Initial gzip JS per platform | Baseline `+3%` at most | Long-term goal: `-15%` |
| Added theme CSS | `15 KiB` gzip per platform at most | Shared tokens + Vuetify / Framework7 overrides |
| LCP (p75) | `<= 2.5 s` | Low-end Android profile with production-like dataset |
| INP (p75) | `<= 200 ms` | Low-end Android profile with production-like dataset |
| CLS (p75) | `<= 0.1` | Low-end Android profile with production-like dataset |

Baseline measurements are tracked in [#4](https://github.com/Muvazana/ezbookkeeping/issues/4); final certification is tracked in [#41](https://github.com/Muvazana/ezbookkeeping/issues/41).

## Rendering and motion rules

- **Solid surfaces only**: use solid fills, 1 px borders, and restrained shadows. Do not use `backdrop-filter` blur, glass effects, or heavy decorative gradients/images.
- **Compositor-only motion**: animate `opacity` and `transform` only. Express durations as CSS tokens.
- **Respect user preferences**: honor `prefers-reduced-motion` and the existing app animation setting.
- **No JS animation library**: do not introduce third-party motion packages.
- **Lazy-load heavy modules**: keep charts (ECharts), code/script editors (Monaco), and maps (Leaflet) lazy-loaded.
- **Zero dev code in prod**: dev-only code (such as the component gallery in [#19](https://github.com/Muvazana/ezbookkeeping/issues/19)) must never appear in production bundles.

## Data-safety rules (non-negotiable)

- **No schema or API contract change**: amounts stay integers, IDs stay strings, timezone headers and write payload shapes stay unchanged.
- **Do not touch upstream tables with custom indexes/columns**: the backend uses xorm `Sync2` on startup, which can drop and recreate unmatched indexes on upstream tables. Future custom data belongs in `mvz_`-prefixed tables (or a separate schema/service) with explicit versioned migrations.
- **Rollback does not roll back data**: every production deploy requires a verified backup and restore test into a scratch database beforehand ([operations/02_backup-and-restore.md](../operations/02_backup-and-restore.md)).
- **Preserve browser storage**: keep existing storage keys (`ebk_app_settings`, `ebk_user_draft_transaction`, language caches, tokens, lock state) and shapes. Never clear storage during an upgrade.
