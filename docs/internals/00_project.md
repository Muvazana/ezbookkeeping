# Project

Back to [internals](README.md).

Ground rules and roadmap source of truth: [issue #1](https://github.com/Muvazana/ezbookkeeping/issues/1). If a rule here conflicts with issue #1, update issue #1 first and rewrite this page.

## Goal

Modernize the UI of our self-hosted `ezBookkeeping` fork (`v2.2.0` baseline) so it is cleaner, more UX-friendly, and more responsive while keeping performance first, making no database schema or API contract change, and staying cleanly syncable with `mayswind/ezbookkeeping`. Custom features come after the revamp stabilizes.

## Approach

- **Parallel presentation layer**: revamp UI lives under `src/revamp/` and is selected at build time by `vite.revamp.config.ts` using exact-match module aliases over upstream view and component paths.
- **Stock fallback preserved**: upstream views, stores, libraries, router, and backend remain untouched. `npm run build` must always keep working as the stock fallback.
- **Two parallel apps, one token layer**: desktop (`vuetify` `4.3.1`) and mobile (`framework7` `9.3.0` + `framework7-vue` `9.3.0`) remain separate Vue 3 apps sharing one CSS custom-property token layer.
- **Phased rollout**: establish shared design tokens, theme, motion, and accessibility foundations first (R1), then shadow screens incrementally in R2 and R3.

## Principles

1. **Zero upstream churn**: never edit upstream-owned files for revamp work; shadow views via aliases in `vite.revamp.config.ts`.
2. **Performance first**: solid surfaces, restrained shadows, `opacity`/`transform`-only motion, lazy-loaded heavy modules (charts, editors), and strict bundle/Web Vitals budgets ([16_performance-budgets.md](16_performance-budgets.md)).
3. **Data safety**: no schema changes, no API contract changes, no new write payload shapes, and existing browser storage keys stay intact.
4. **Preserve user settings**: keep existing amount color presets, seven mobile font sizes, light/dark/auto theme switching, RTL direction support, locale strings, and configurable overview layouts.
5. **No new runtime dependencies without an issue**: `package.json` changes frequently upstream; stick to Vuetify 4, Framework7 9, ECharts 6, Leaflet, Monaco, and existing icon sets.

## Scope

- **In scope (R0–R4)**: build seam and CI, shared design system (Stitch exploration + canonical FigCraft file + tokens CSS), desktop and mobile shell and screen revamps across every route, performance certification, browser/device QA, PWA upgrade/rollback rehearsal, and first upstream sync rehearsal.
- **Out of scope during revamp**: dedicated tablet breakpoint layout, database schema changes, new backend API contracts, third-party UI/animation libraries, and custom product features (deferred to Post-R4).

## Decisions

| Decision | Reason | Date | Status |
| :--- | :--- | :--- | :--- |
| Parallel `src/revamp/` presentation layer via `vite.revamp.config.ts` | Keeps upstream views/stores/backend untouched and lets `npm run build` stay as fallback | 2026-12-19 | accepted |
| Desktop (Vuetify 4) and mobile (Framework7 9) worked in parallel with one shared token layer | Avoids drifting visual language while preserving both upstream UI stacks | 2026-12-19 | accepted |
| PostgreSQL in production; full source build for container images | Matches owner's deployment baseline recorded in issue #1 | 2026-12-19 | accepted |
| Upstream GitHub Actions workflows disabled in favor of fork CI | Prevents upstream automation noise on the fork | 2026-12-19 | accepted |
