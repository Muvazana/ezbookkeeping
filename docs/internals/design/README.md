# Design source artifacts

Back to [internals](../README.md) · See full specification in [design handoff](../17_design-handoff.md).

Canonical UI/UX source artifacts for the `ezBookkeeping` revamp ([#51](https://github.com/Muvazana/ezbookkeeping/issues/51)). Raster PNG exports live in `_export/` (git-ignored) and are never committed.

| File | Role | Status |
| :--- | :--- | :--- |
| `ezbookkeeping-design-system.figcraft` | Canonical design system and interactive prototype | `TBD` (Phase D) |
| `ezbookkeeping-tokens.css` | Generated CSS custom properties (`Primitives`, `Theme`, `LayoutScale`) — do not edit by hand | `TBD` (Phase D) |
| `ezbookkeeping-logo.svg` | Vector brand mark derived from `public/img/ezbookkeeping-192.png` | `TBD` (Phase D) |

## Google Stitch exploration (reference only)

- **Project link**: `TBD` (Phase C)
- **Style prompt used**: `TBD` (Phase C)
- **Chosen direction**: Warm Copper & Neutral Stone (`proposed`; alternatives recorded in [08_design-direction.md](../08_design-direction.md))
- Stitch output is exploration reference only. Never copy or paste Stitch-generated code into the repository.

## Working rules

- FigCraft is the canonical source; if this folder's documents disagree with the `.figcraft` file, the `.figcraft` file wins.
- Keep local PNG exports inside `docs/internals/design/_export/` (git-ignored via `.gitignore` in this directory). Attach key previews to GitHub pull requests rather than committing rasters.
- Fake sample data only; never include real transactions, credentials, personal paths, or server hostnames.
