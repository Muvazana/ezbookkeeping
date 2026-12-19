# Design direction

Back to [internals](README.md).

Visual direction, brand decisions, constraints, quality bar, and operator review gates for the `ezBookkeeping` UI revamp ([#51](https://github.com/Muvazana/ezbookkeeping/issues/51)). All decisions start as `proposed`; the owner flips them to `accepted` during PR review. Rewrite rows when a decision changes.

## Decisions

| Decision | Reason | Date | Status |
| :--- | :--- | :--- | :--- |
| **Brand identity**: keep the `ezBookkeeping` name, receipt silhouette, and warm copper anchor (`#C67E48` from `public/img/` and `vite.config.ts` `theme_color`) | Preserves continuity for existing users and matches the installed PWA icon and manifest | 2026-12-19 | proposed |
| **Visual direction — Warm Copper & Neutral Stone** (recommended): warm off-white/stone surfaces in Light (`#F7F5F2` app canvas, `#FFFFFF` cards, `#EFECE7` elevated) and warm charcoal in Dark (`#121110` canvas, `#1C1A18` cards, `#262320` elevated), with WCAG-tuned copper interactive accents | Gives financial ledgers calm contrast, clear hierarchy, and brand coherence without cold generic-fintech styling | 2026-12-19 | proposed |
| **Alternative considered — Cool Slate & Indigo/Emerald**: rejected for disconnect from the `#C67E48` copper brand mark and generic template look | Kept here for review traceability | 2026-12-19 | proposed |
| **Alternative considered — High-Contrast Monochrome & Copper Accent**: rejected because neutral-only surfaces gave weaker hierarchy for dense overview widgets and active nav states | Kept here for review traceability | 2026-12-19 | proposed |
| **Brand logo mark (SVG)**: crisp monoline/flat geometric receipt mark on a rounded copper tile (`#C67E48`), scaling cleanly from `16 px` favicon to `512 px` app icon | Vector replacement referencing `public/img/ezbookkeeping-192.png` without drop-shadow raster artifacts | 2026-12-19 | proposed |
| **Surfaces & elevation**: solid surfaces, `1 px` borders, subtle shadows; **no** backdrop blur, glass effects, or heavy gradients | Performance-first rule from [issue #1](https://github.com/Muvazana/ezbookkeeping/issues/1) and [16_performance-budgets.md](16_performance-budgets.md) | 2026-12-19 | proposed |
| **Motion**: `opacity` and `transform` only; token durations (`120 ms` fast, `180 ms` normal, `240 ms` slow); reduced-motion variants eliminate displacement | Compositor-only motion, respects `prefers-reduced-motion` and existing animation setting, zero JS animation library | 2026-12-19 | proposed |
| **Typography & numerals**: system-first sans stack (`Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`) for UI and headings, **tabular lining numerals** (`font-variant-numeric: tabular-nums`) on all monetary amounts, balances, percentages, and dates; monospace (`"JetBrains Mono", ui-monospace, SFMono-Regular, monospace`) for scripts/tokens/rates | Zero extra font-download bloat required by default while ensuring aligned financial columns and clean script editing | 2026-12-19 | proposed |
| **Preserved appearance settings**: income/expense/transfer amount color presets (`src/core/color.ts`: Green, Red, Yellow, Blue, Black/White), all 7 mobile font sizes (`Small` through `XXXXLarge` in `src/core/font.ts`), Light/Dark/Auto theme modes, RTL direction, 24+ locales with ~40% text expansion headroom, configurable overview layout | Required so upgrading users lose no preference or accessibility option | 2026-12-19 | proposed |
| **Semantic amount presentation**: never convey income/expense/transfer by color alone; always pair with explicit sign (`+` / `-` / `⇄`) and/or icon or label | WCAG 2.2 AA non-color meaning + preserves custom amount color presets cleanly | 2026-12-19 | proposed |
| **Platform layout scope**: Desktop (`>= 960 px` / Vuetify 4 breakpoint layouts) and Mobile (phone layouts / Framework7 9) in parallel; **no dedicated tablet layout** | Matches [issue #1](https://github.com/Muvazana/ezbookkeeping/issues/1) and keeps maintenance lean | 2026-12-19 | proposed |
| **Component vocabulary**: strictly map to existing Vuetify 4 (desktop) and Framework7 9 (mobile) primitives (`buttons`, `lists`, `cards`, `text fields`, `selects`, `dialogs`, `menus`, `data tables`, `tabs`, `chips`, `snackbars`, `sheets`, `popups`, `action sheets`, `navbar`, `tabbar`, `swipeout`, `skeletons`) | Keeps implementation free of new JS dependencies | 2026-12-19 | proposed |
| **Themes & variable modes**: Light and Dark from day one via FigCraft `Theme` variable modes; `LayoutScale` modes for Desktop and Mobile | Prevents single-mode assumptions and exports directly to `ezbookkeeping-tokens.css` | 2026-12-19 | proposed |
| **Design tooling & storage**: explore directions and screens in Google Stitch (reference only; no generated code committed); implement canonically in FigCraft (`docs/internals/design/ezbookkeeping-design-system.figcraft`), export `ezbookkeeping-tokens.css` and SVG logo; ignore raster PNG exports under `_export/` | One portable, versioned design source of truth | 2026-12-19 | proposed |

## Stitch exploration record

| Item | Value |
| :--- | :--- |
| Project link | `TBD` (filled in Phase C) |
| Chosen direction | Warm Copper & Neutral Stone (`proposed`) |
| Alternatives explored | `TBD` (filled in Phase C) |
| Reusable style prompt | `TBD` (filled in Phase C) |

## Quality bar

- **Design system before screens**: define `Foundations` variables and `Components` sets before assembling screens.
- **Complete components**: every component defines variants and states (`default`, `hover`, `focus-visible`, `pressed`, `selected`, `disabled`, `error`, `loading` where relevant) using `Property=value` naming.
- **Accessibility (WCAG 2.2 AA)**:
  - Text contrast `>= 4.5:1` (`>= 3:1` for large text and interactive UI borders/controls).
  - Touch/target sizes: `>= 44 × 44 px` on mobile, `>= 24 × 24 px` on desktop.
  - Visible focus rings (`--border-focus`), reduced-motion variants, and non-color indicators for transaction direction/status.
  - Tabular numerals on all amounts; layouts survive longest mobile font size (`XXXXLarge`) and ~40% locale expansion.
- **States & coverage**: every must-have screen covers `normal`, `empty`, `loading` (skeleton), `error`, and `offline` where applicable; key screens cover Dark mode and at least one RTL mirrored screen per platform.
- **Interactive flows**: prototype links in FigCraft `Flows` page covering sign-in, add transaction (desktop & mobile), browse/filter transactions, edit/delete with undo, switch account, view statistics, and import→export.
- **Verification**: check with FigCraft `screenshot`, `inspect_document`, `design.audit`, and `design.fix`.

## Operator gates

| Item | Status |
| :--- | :--- |
| Visual direction: Warm Copper & Neutral Stone + palette decisions | awaiting owner approval |
| Design system & screen handoff (`ezbookkeeping-design-system.figcraft`, `ezbookkeeping-tokens.css`, `ezbookkeeping-logo.svg`) | awaiting owner approval |
| Documentation scaffold (`docs/`) and issue #1 allowlist update (`docs/**`) | awaiting owner approval |

## Open / TBD

| Item | Notes |
| :--- | :--- |
| Real-device and screen-reader testing | Deferred to implementation QA ([#39](https://github.com/Muvazana/ezbookkeeping/issues/39)) |
| Exact bundled webfont vs pure system font stack | Confirm during [#14](https://github.com/Muvazana/ezbookkeeping/issues/14) against the JS/CSS/LCP budget |
| Command palette & global quick-add | Post-R4 ([#50](https://github.com/Muvazana/ezbookkeeping/issues/50)); not designed as part of R1–R3 |
