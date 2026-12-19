# Internals

Back to [docs](../README.md).

What we build and why the fork is shaped as it is: the project definition, roadmap index, repository boundaries, verification commands, design direction, performance budgets, and design handoff. Pages are numbered in reading order (`NN_topic.md`). Gaps (`05`–`07`, `09`–`15`) are left open until a page has durable content to hold. Open items are written as `TBD`. Page rules: [03_documentation.md](03_documentation.md).

| # | Page | Content |
| :--- | :--- | :--- |
| 00 | [Project](00_project.md) | Goal, parallel `src/revamp/` approach, principles, and scope |
| 01 | [Roadmap](01_roadmap.md) | Milestones R0–R4 and Post-R4 with links to GitHub issues |
| 02 | [Repository](02_repository.md) | Branch model, upstream-owned vs fork-owned paths, release tags |
| 03 | [Documentation](03_documentation.md) | Where a page belongs, page rules, and decision table format |
| 04 | [Verification](04_verification.md) | Verified lint, test, and build commands |
| 08 | [Design direction](08_design-direction.md) | Brand, palette direction, typography, constraints, decisions, quality bar, and operator gates |
| 16 | [Performance budgets](16_performance-budgets.md) | Budgets, motion rules, and data-safety rules from issue #1 |
| 17 | [Design handoff](17_design-handoff.md) | Design source files, tokens, components, screen inventory, coverage matrix, and handoff rules |

Subfolder: [design/](design/README.md) holds the canonical design artifacts (`ezbookkeeping-design-system.figcraft`, `ezbookkeeping-tokens.css`, brand SVG) and ignores raster exports in `_export/`.
