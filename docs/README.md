# Documentation

Back to [README](../README.md).

| Folder | Content |
| :--- | :--- |
| [internals/](internals/README.md) | What we build and why: project, roadmap, repository rules, decisions, performance budgets, and design handoff. Numbered, in reading order |
| [operations/](operations/README.md) | Maintainer runbooks: change flow, local development, PostgreSQL backup/restore contract, and release flow. Numbered |
| [user/](user/README.md) | User guide: planned guide index per feature area, written in the product's voice |

## Where does it go?

| I want to write down | Put it in |
| :--- | :--- |
| Goal, parallel revamp approach, principles, and scope | [internals/00_project.md](internals/00_project.md) |
| Milestones and links to roadmap issues | [internals/01_roadmap.md](internals/01_roadmap.md); active tasks in GitHub issues (roadmap index: [#1](https://github.com/Muvazana/ezbookkeeping/issues/1)) |
| Branch model, upstream-owned vs fork-owned paths, release tags | [internals/02_repository.md](internals/02_repository.md) |
| Documentation rules and decision row format | [internals/03_documentation.md](internals/03_documentation.md) |
| Commands to lint, test, and build this repository | [internals/04_verification.md](internals/04_verification.md) |
| Visual direction, brand palette, design decisions, quality bar, and operator gates | [internals/08_design-direction.md](internals/08_design-direction.md) |
| Performance budgets, motion rules, and data-safety constraints | [internals/16_performance-budgets.md](internals/16_performance-budgets.md) |
| Design tokens, components, screen inventory, coverage matrix, and handoff rules | [internals/17_design-handoff.md](internals/17_design-handoff.md) |
| Canonical design source artifacts (`.figcraft`, tokens CSS, logo SVG) | [internals/design/README.md](internals/design/README.md) |
| A choice we made, and why | A row in the internals page it belongs to ([how](internals/03_documentation.md#decisions)) |
| Branch, PR, squash-merge, and repository workflow | [operations/00_change-flow.md](operations/00_change-flow.md) |
| Local development prerequisites and verified commands | [operations/01_local-development.md](operations/01_local-development.md) |
| PostgreSQL backup and restore drill contract | [operations/02_backup-and-restore.md](operations/02_backup-and-restore.md) |
| Release tagging, container image, and rollback rules | [operations/03_release-flow.md](operations/03_release-flow.md) |
| How to use a feature | [user/](user/README.md) |

Rules for pages: [internals/03_documentation.md](internals/03_documentation.md).
