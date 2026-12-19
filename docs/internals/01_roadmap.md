# Roadmap

Back to [internals](README.md).

Active tasks live in GitHub issues and the [project board](https://github.com/users/Muvazana/projects/3). The single roadmap checklist is maintained in [issue #1](https://github.com/Muvazana/ezbookkeeping/issues/1); this page summarizes milestones without duplicating task lists.

| Milestone | Focus | Key issues | Status |
| :--- | :--- | :--- | :--- |
| **R0** | Foundations, baseline & seam proof of concept | [#2](https://github.com/Muvazana/ezbookkeeping/issues/2) (done), [#3](https://github.com/Muvazana/ezbookkeeping/issues/3)–[#10](https://github.com/Muvazana/ezbookkeeping/issues/10) | in progress |
| **R1** | Design system (tokens, theme, motion, a11y, harness) | [#51](https://github.com/Muvazana/ezbookkeeping/issues/51) (design & docs), [#11](https://github.com/Muvazana/ezbookkeeping/issues/11)–[#20](https://github.com/Muvazana/ezbookkeeping/issues/20) | in progress |
| **R2** | App shell, dashboard & transaction lists, auth | [#21](https://github.com/Muvazana/ezbookkeeping/issues/21)–[#30](https://github.com/Muvazana/ezbookkeeping/issues/30) | planned |
| **R3** | Transaction entry, accounts & remaining screens | [#31](https://github.com/Muvazana/ezbookkeeping/issues/31)–[#38](https://github.com/Muvazana/ezbookkeeping/issues/38) | planned |
| **R4** | Hardening, performance certification & release | [#39](https://github.com/Muvazana/ezbookkeeping/issues/39)–[#45](https://github.com/Muvazana/ezbookkeeping/issues/45) | planned |
| **Post-R4** | Custom features & upstream contribution policy | [#46](https://github.com/Muvazana/ezbookkeeping/issues/46)–[#50](https://github.com/Muvazana/ezbookkeeping/issues/50) | planned |

## Feature ID scheme

Copied from [issue #1](https://github.com/Muvazana/ezbookkeeping/issues/1) for use in [17_design-handoff.md](17_design-handoff.md):

| ID | Area |
| :--- | :--- |
| `FD` | Foundations, build, CI |
| `TK` | Tokens, theme |
| `MO` | Motion |
| `IN` | Internationalization (i18n / RTL) |
| `A11` | Accessibility |
| `NV` | Navigation shell |
| `HM` | Home / dashboard & overview widgets |
| `TL` | Transaction list & filters |
| `TE` | Transaction entry (add / edit / detail / import helpers) |
| `AC` | Accounts |
| `CT` | Categories, tags, tag groups, templates |
| `ST` | Statistics, analysis, insights/explorer |
| `SC` | Schedules, exchange rates, custom icons, presets |
| `SE` | Settings, user profile, security |
| `AU` | Authentication & app lock |
| `IM` | Import, export, data management |
| `LD` | Loading, empty, error, offline states |
| `PF` | Performance utilities |
| `RL` | Release / version / about |
| `EX` | Custom extensions (Post-R4) |
