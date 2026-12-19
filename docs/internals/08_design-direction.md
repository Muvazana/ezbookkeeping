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

## Token sheet (proposed)

Source of truth for step 2 (FigCraft `Foundations` variables). Collections: `Primitives` (single mode), `Theme` (modes `Light`, `Dark`), `LayoutScale` (modes `Desktop`, `Mobile`). Semantic tokens alias primitives; screens use semantic tokens only. Every value below is `proposed`.

### Colour primitives

| Ramp | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `copper` | `#FBF3EC` | `#F5E6D8` | `#EBC9AC` | `#E0A274` | `#D38F5C` | `#C67E48` (brand) | `#9E5927` | `#8A4C20` | `#75401B` | `#533116` |
| `stone` | `#F7F5F2` | `#EFECE7` | `#E3DFD8` | `#CFC9C0` | `#A1988E` | `#857C72` | `#6B645C` | `#57504A` | `#3A3531` | `#1F1C1A` |
| `stone-dark` | `#C9C1B8` | `#857C72` | `#3A2B20` | `#33302C` | `#2A2724` | `#262320` | `#1C1A18` | `#121110` | `#1A120C` | `#F3EFEA` (text) |

Extra primitives: `white #FFFFFF`, `stone-25 #FBFAF8`, `stone-hover #F1EEEA`, `stone-pressed #E8E4DE`, `copper-dark-subtle #33251A`, `copper-dark-hover #EAB48A`, `border-control-light #8C847B`.

### Semantic colour roles

| Role | Light | Dark | Use |
| :--- | :--- | :--- | :--- |
| `surface-app` | `#F7F5F2` | `#121110` | Page canvas, behind cards |
| `surface-card` | `#FFFFFF` | `#1C1A18` | Cards, list groups, table body, sidebar |
| `surface-elevated` | `#FFFFFF` | `#262320` | Dialogs, menus, sheets, popovers (Light relies on shadow) |
| `surface-hover` | `#F1EEEA` | `#2A2724` | Row / item hover |
| `surface-pressed` | `#E8E4DE` | `#33302C` | Active press, mobile tap state |
| `surface-selected` | `#F5E6D8` | `#3A2B20` | Selected nav item, selected row, active chip |
| `text-primary` | `#1F1C1A` | `#F3EFEA` | Body, titles, amounts in neutral context |
| `text-secondary` | `#57504A` | `#C9C1B8` | Labels, supporting text |
| `text-muted` | `#6B645C` | `#A1988E` | Captions, meta, placeholders (still AA) |
| `text-on-accent` | `#FFFFFF` | `#1A120C` | Text/icons on `accent-primary` fills |
| `accent-primary` | `#9E5927` | `#E0A274` | Primary buttons, links, active indicators |
| `accent-hover` | `#8A4C20` | `#EAB48A` | Hover of primary fill |
| `accent-pressed` | `#75401B` | `#D38F5C` | Pressed of primary fill |
| `accent-subtle` | `#FBF3EC` | `#33251A` | Tonal button, highlight background (text on it: `#8A4C20` / `#E0A274`) |
| `brand` | `#C67E48` | `#C67E48` | Logo tile, decorative only; never body text (3.24:1 on white) |
| `border-subtle` | `#EFECE7` | `#262320` | Dividers inside cards (decorative, no contrast requirement) |
| `border-default` | `#E3DFD8` | `#33302C` | Card outlines, table grid (decorative) |
| `border-control` | `#8C847B` | `#857C72` | Input, checkbox, switch track outlines (>= 3:1) |
| `border-focus` | `#9E5927` | `#E0A274` | 2 px focus ring, 2 px offset |
| `status-success` / `-bg` | `#1D7348` / `#E8F4EC` | `#5CC48D` / `#15291E` | Saved, reconciled |
| `status-warning` / `-bg` | `#8A5A00` / `#FCF1DC` | `#E8B45A` / `#2E2413` | Budget near limit, stale rate |
| `status-error` / `-bg` | `#B42318` / `#FCEBE9` | `#F2877B` / `#331B18` | Validation, failed sync |
| `status-info` / `-bg` | `#2B5F95` / `#E8F0F9` | `#7FB2E8` / `#172433` | Tips, neutral notices |

#### Amount colours

Upstream lets the user pick the income and the expense colour from five presets (`src/core/color.ts`; upstream default: expense = Green, income = Red). The revamp keeps the five presets and the setting, but ships AA-tuned values. `amount-income` and `amount-expense` are aliases resolved at runtime to the preset the user picked; mock-ups use income = Green, expense = Red (the most common choice) and must always show the sign (`+` / `−`) or a direction icon.

| Preset token | Light (upstream value → revamp) | Dark (upstream value → revamp) |
| :--- | :--- | :--- |
| `amount-green` | `#009688` → `#00796B` | `#009688` → `#3DB8A8` |
| `amount-red` | `#D43F3F` → `#C0392B` | `#D43F3F` → `#F07A6E` |
| `amount-yellow` | `#E2B60A` → `#8A6A00` | `#E2B60A` → `#E2B60A` |
| `amount-blue` | `#3873BF` → `#2F66AD` | `#3873BF` → `#78A8E6` |
| `amount-black-or-white` | `#413935` → `#413935` | `#FCF0E3` → `#FCF0E3` |
| `amount-transfer` (fixed, not a preset) | `#57504A` | `#C9C1B8` |

Transfer amounts use the neutral `amount-transfer` plus the `⇄` glyph, so they never compete with the two user-chosen colours.

#### Chart categorical series

Used in order; each series also gets a distinct legend label and, where lines overlap, a distinct dash pattern. All >= 3:1 against `surface-card`.

| Series | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Light | `#A85F2A` | `#2F6FA8` | `#2A8467` | `#7A5AA6` | `#C0453A` | `#857312` | `#B8467F` | `#5E6B78` |
| Dark | `#E0A274` | `#6FA8DC` | `#4FB894` | `#A98BD6` | `#EE7F72` | `#C9B44A` | `#E07FB0` | `#9AA7B4` |

The existing chart colour scheme setting (`ChartColorSchemeDialog`) stays; this palette becomes the revamp default scheme.

### Contrast check

Computed with the WCAG 2.x relative-luminance formula. Required: 4.5 for text, 3 for UI borders, focus rings and chart marks. All pairs pass; none needed a fix after the first tuning pass (upstream `#E2B60A` yellow on white, 1.8:1, and brand `#C67E48` as text, 3.24:1, were the two values replaced).

| Pair | Foreground | Background | Ratio | Need | Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `L.text-primary/app` | `#1F1C1A` | `#F7F5F2` | 15.57 | 4.5 | OK |
| `L.text-primary/card` | `#1F1C1A` | `#FFFFFF` | 16.95 | 4.5 | OK |
| `L.text-secondary/app` | `#57504A` | `#F7F5F2` | 7.28 | 4.5 | OK |
| `L.text-secondary/card` | `#57504A` | `#FFFFFF` | 7.92 | 4.5 | OK |
| `L.text-muted/app` | `#6B645C` | `#F7F5F2` | 5.36 | 4.5 | OK |
| `L.text-muted/card` | `#6B645C` | `#FFFFFF` | 5.83 | 4.5 | OK |
| `L.text-muted/hover` | `#6B645C` | `#F1EEEA` | 5.04 | 4.5 | OK |
| `L.text-secondary/selected` | `#57504A` | `#F5E6D8` | 6.48 | 4.5 | OK |
| `L.text-primary/selected` | `#1F1C1A` | `#F5E6D8` | 13.87 | 4.5 | OK |
| `L.on-accent/accent` | `#FFFFFF` | `#9E5927` | 5.37 | 4.5 | OK |
| `L.on-accent/accent-hover` | `#FFFFFF` | `#8A4C20` | 6.70 | 4.5 | OK |
| `L.on-accent/accent-pressed` | `#FFFFFF` | `#75401B` | 8.38 | 4.5 | OK |
| `L.accent-text/card` | `#9E5927` | `#FFFFFF` | 5.37 | 4.5 | OK |
| `L.accent-text/app` | `#9E5927` | `#F7F5F2` | 4.93 | 4.5 | OK |
| `L.accent-text/subtle` | `#8A4C20` | `#FBF3EC` | 6.10 | 4.5 | OK |
| `L.brand#C67E48/white` | `#C67E48` | `#FFFFFF` | 3.24 | 3 | OK |
| `L.border-control/card` | `#8C847B` | `#FFFFFF` | 3.68 | 3 | OK |
| `L.border-control/app` | `#8C847B` | `#F7F5F2` | 3.38 | 3 | OK |
| `L.border-focus/card` | `#9E5927` | `#FFFFFF` | 5.37 | 3 | OK |
| `L.border-focus/app` | `#9E5927` | `#F7F5F2` | 4.93 | 3 | OK |
| `L.success/card` | `#1D7348` | `#FFFFFF` | 5.84 | 4.5 | OK |
| `L.success/bg` | `#1D7348` | `#E8F4EC` | 5.16 | 4.5 | OK |
| `L.warning/card` | `#8A5A00` | `#FFFFFF` | 5.93 | 4.5 | OK |
| `L.warning/bg` | `#8A5A00` | `#FCF1DC` | 5.29 | 4.5 | OK |
| `L.error/card` | `#B42318` | `#FFFFFF` | 6.57 | 4.5 | OK |
| `L.error/bg` | `#B42318` | `#FCEBE9` | 5.70 | 4.5 | OK |
| `L.info/card` | `#2B5F95` | `#FFFFFF` | 6.62 | 4.5 | OK |
| `L.info/bg` | `#2B5F95` | `#E8F0F9` | 5.75 | 4.5 | OK |
| `L.amt-green/card` | `#00796B` | `#FFFFFF` | 5.32 | 4.5 | OK |
| `L.amt-green/app` | `#00796B` | `#F7F5F2` | 4.89 | 4.5 | OK |
| `L.amt-red/card` | `#C0392B` | `#FFFFFF` | 5.44 | 4.5 | OK |
| `L.amt-red/app` | `#C0392B` | `#F7F5F2` | 5.00 | 4.5 | OK |
| `L.amt-yellow/card` | `#8A6A00` | `#FFFFFF` | 5.07 | 4.5 | OK |
| `L.amt-yellow/app` | `#8A6A00` | `#F7F5F2` | 4.66 | 4.5 | OK |
| `L.amt-blue/card` | `#2F66AD` | `#FFFFFF` | 5.79 | 4.5 | OK |
| `L.amt-blue/app` | `#2F66AD` | `#F7F5F2` | 5.32 | 4.5 | OK |
| `L.amt-blackwhite/card` | `#413935` | `#FFFFFF` | 11.28 | 4.5 | OK |
| `L.amt-transfer/card` | `#57504A` | `#FFFFFF` | 7.92 | 4.5 | OK |
| `L.chart1/card` | `#A85F2A` | `#FFFFFF` | 4.84 | 3 | OK |
| `L.chart2/card` | `#2F6FA8` | `#FFFFFF` | 5.30 | 3 | OK |
| `L.chart3/card` | `#2A8467` | `#FFFFFF` | 4.57 | 3 | OK |
| `L.chart4/card` | `#7A5AA6` | `#FFFFFF` | 5.47 | 3 | OK |
| `L.chart5/card` | `#C0453A` | `#FFFFFF` | 5.06 | 3 | OK |
| `L.chart6/card` | `#857312` | `#FFFFFF` | 4.71 | 3 | OK |
| `L.chart7/card` | `#B8467F` | `#FFFFFF` | 4.98 | 3 | OK |
| `L.chart8/card` | `#5E6B78` | `#FFFFFF` | 5.45 | 3 | OK |
| `D.text-primary/app` | `#F3EFEA` | `#121110` | 16.48 | 4.5 | OK |
| `D.text-primary/card` | `#F3EFEA` | `#1C1A18` | 15.16 | 4.5 | OK |
| `D.text-primary/elevated` | `#F3EFEA` | `#262320` | 13.65 | 4.5 | OK |
| `D.text-secondary/card` | `#C9C1B8` | `#1C1A18` | 9.75 | 4.5 | OK |
| `D.text-secondary/elevated` | `#C9C1B8` | `#262320` | 8.78 | 4.5 | OK |
| `D.text-muted/app` | `#A1988E` | `#121110` | 6.64 | 4.5 | OK |
| `D.text-muted/card` | `#A1988E` | `#1C1A18` | 6.11 | 4.5 | OK |
| `D.text-muted/elevated` | `#A1988E` | `#262320` | 5.51 | 4.5 | OK |
| `D.text-muted/hover` | `#A1988E` | `#2A2724` | 5.23 | 4.5 | OK |
| `D.text-primary/selected` | `#F3EFEA` | `#3A2B20` | 11.86 | 4.5 | OK |
| `D.text-secondary/selected` | `#C9C1B8` | `#3A2B20` | 7.63 | 4.5 | OK |
| `D.on-accent/accent` | `#1A120C` | `#E0A274` | 8.44 | 4.5 | OK |
| `D.on-accent/accent-hover` | `#1A120C` | `#EAB48A` | 10.03 | 4.5 | OK |
| `D.on-accent/accent-pressed` | `#1A120C` | `#D38F5C` | 6.91 | 4.5 | OK |
| `D.accent-text/card` | `#E0A274` | `#1C1A18` | 7.92 | 4.5 | OK |
| `D.accent-text/app` | `#E0A274` | `#121110` | 8.61 | 4.5 | OK |
| `D.accent-text/subtle` | `#E0A274` | `#33251A` | 6.75 | 4.5 | OK |
| `D.border-control/card` | `#857C72` | `#1C1A18` | 4.23 | 3 | OK |
| `D.border-control/app` | `#857C72` | `#121110` | 4.60 | 3 | OK |
| `D.border-control/elevated` | `#857C72` | `#262320` | 3.81 | 3 | OK |
| `D.border-focus/card` | `#E0A274` | `#1C1A18` | 7.92 | 3 | OK |
| `D.success/card` | `#5CC48D` | `#1C1A18` | 8.04 | 4.5 | OK |
| `D.success/bg` | `#5CC48D` | `#15291E` | 7.12 | 4.5 | OK |
| `D.warning/card` | `#E8B45A` | `#1C1A18` | 9.18 | 4.5 | OK |
| `D.warning/bg` | `#E8B45A` | `#2E2413` | 8.06 | 4.5 | OK |
| `D.error/card` | `#F2877B` | `#1C1A18` | 7.05 | 4.5 | OK |
| `D.error/bg` | `#F2877B` | `#331B18` | 6.51 | 4.5 | OK |
| `D.info/card` | `#7FB2E8` | `#1C1A18` | 7.80 | 4.5 | OK |
| `D.info/bg` | `#7FB2E8` | `#172433` | 7.06 | 4.5 | OK |
| `D.amt-green/card` | `#3DB8A8` | `#1C1A18` | 7.12 | 4.5 | OK |
| `D.amt-green/app` | `#3DB8A8` | `#121110` | 7.74 | 4.5 | OK |
| `D.amt-red/card` | `#F07A6E` | `#1C1A18` | 6.37 | 4.5 | OK |
| `D.amt-red/app` | `#F07A6E` | `#121110` | 6.93 | 4.5 | OK |
| `D.amt-yellow/card` | `#E2B60A` | `#1C1A18` | 9.03 | 4.5 | OK |
| `D.amt-blue/card` | `#78A8E6` | `#1C1A18` | 7.06 | 4.5 | OK |
| `D.amt-blackwhite/card` | `#FCF0E3` | `#1C1A18` | 15.46 | 4.5 | OK |
| `D.amt-transfer/card` | `#C9C1B8` | `#1C1A18` | 9.75 | 4.5 | OK |
| `D.chart1/card` | `#E0A274` | `#1C1A18` | 7.92 | 3 | OK |
| `D.chart2/card` | `#6FA8DC` | `#1C1A18` | 6.87 | 3 | OK |
| `D.chart3/card` | `#4FB894` | `#1C1A18` | 7.12 | 3 | OK |
| `D.chart4/card` | `#A98BD6` | `#1C1A18` | 6.07 | 3 | OK |
| `D.chart5/card` | `#EE7F72` | `#1C1A18` | 6.54 | 3 | OK |
| `D.chart6/card` | `#C9B44A` | `#1C1A18` | 8.35 | 3 | OK |
| `D.chart7/card` | `#E07FB0` | `#1C1A18` | 6.47 | 3 | OK |
| `D.chart8/card` | `#9AA7B4` | `#1C1A18` | 7.07 | 3 | OK |
| `D.border-focus/app` | `#E0A274` | `#121110` | 8.61 | 3 | OK |
| `D.border-focus/elevated` | `#E0A274` | `#262320` | 7.14 | 3 | OK |
| `D.accent-text/selected` | `#E0A274` | `#3A2B20` | 6.20 | 4.5 | OK |
| `L.accent-text/selected` | `#8A4C20` | `#F5E6D8` | 5.48 | 4.5 | OK |
| `L.on-accent/brand-tile` | `#FFFFFF` | `#C67E48` | 3.24 | 3 | OK |

### Typography

- Family: `Inter` is **not** bundled by default; use the system stack `system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans", "Helvetica Neue", Arial, sans-serif` (Inter only if [#14](https://github.com/Muvazana/ezbookkeeping/issues/14) proves it fits the budget). Arabic/Persian fall back to `"Noto Sans Arabic"` / system. Monospace: `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace` (scripts, API tokens, rates).
- Money, balances, percentages, dates in tables: `font-variant-numeric: tabular-nums lining-nums`; amounts right-aligned in LTR (start-aligned to the trailing edge in RTL), currency code in `text-muted` at one step smaller.
- Weights: 400 regular, 500 medium, 600 semibold. No 700+ except `display`.

| Token | Desktop size / line height | Mobile size / line height | Weight | Use |
| :--- | :--- | :--- | :--- | :--- |
| `display` | 32 / 40 | 30 / 36 | 600 | Net worth hero amount |
| `headline` | 24 / 32 | 22 / 28 | 600 | Page title |
| `title-lg` | 20 / 28 | 20 / 26 | 600 | Dialog title, big amount input |
| `title` | 16 / 24 | 17 / 22 | 600 | Card title, navbar title (F7) |
| `body` | 14 / 20 | 16 / 22 | 400 | Default text |
| `body-strong` | 14 / 20 | 16 / 22 | 500 | List primary line, amounts in lists |
| `label` | 13 / 18 | 14 / 20 | 500 | Buttons, chips, field labels |
| `caption` | 12 / 16 | 13 / 18 | 400 | Meta, timestamps, helper text |
| `overline` | 11 / 16 | 12 / 16 | 500, +0.04em, uppercase only in Latin scripts | Section headers |
| `amount-input` | 32 / 40 | 40 / 48 | 600, tabular | Add-transaction amount field |

Mobile sizes are the `Default` step of the seven text-size settings (`src/core/font.ts`, values in `src/styles/mobile/font-size-*.scss`). Upstream sets the root size to 13 / 14 / 15 / 16 / 17 / 19 / 21 px (`Small` … `XXXXLarge`). Proposed: keep the seven steps and their names, but shift the body size to 14 / 16 / 17 / 18 / 19 / 21 / 23 px so `Default` is 16 px (iOS Safari zooms into inputs below 16 px, and 14 px body is small for a phone); every other mobile token scales by the same ratio as `body`. Layouts must wrap, not truncate amounts, at `XXXXLarge` (23 px body, 58 px amount input). This shift is listed under Open / TBD for the owner.

### Spacing, radius, elevation

- Spacing scale (4 px base): `space-0 0`, `space-1 4`, `space-2 8`, `space-3 12`, `space-4 16`, `space-5 20`, `space-6 24`, `space-8 32`, `space-10 40`, `space-12 48`, `space-16 64`.
- Radius: `radius-xs 4` (chips inside tables, checkboxes), `radius-sm 6` (inputs, buttons desktop), `radius-md 10` (cards, buttons mobile, menus), `radius-lg 14` (dialogs, bottom sheets top corners), `radius-full 999` (pills, FAB, avatars).
- Elevation (shadows only on Light; on Dark use the lighter surface step plus `border-default`, shadow kept for separation):

| Level | Use | Light | Dark |
| :--- | :--- | :--- | :--- |
| `elevation-0` | Cards on canvas | none + `1px border-default` | none + `1px border-default` |
| `elevation-1` | Sticky header, raised card, FAB | `0 1px 2px rgba(31,28,26,.06), 0 1px 3px rgba(31,28,26,.08)` | `0 1px 2px rgba(0,0,0,.40)` |
| `elevation-2` | Menus, popovers, snackbars | `0 4px 12px rgba(31,28,26,.10), 0 2px 4px rgba(31,28,26,.06)` | `0 4px 12px rgba(0,0,0,.50)` |
| `elevation-3` | Dialogs, sheets | `0 12px 32px rgba(31,28,26,.14), 0 4px 8px rgba(31,28,26,.08)` | `0 12px 32px rgba(0,0,0,.60)` |

- Scrim: `rgba(18,17,16,.48)` Light, `rgba(0,0,0,.64)` Dark. No `backdrop-filter`.

### Motion

| Token | Value | Use |
| :--- | :--- | :--- |
| `duration-instant` | 80 ms | Press feedback, ripple fade |
| `duration-fast` | 120 ms | Hover, toggle, chip select |
| `duration-normal` | 180 ms | Menus, tabs indicator, snackbars |
| `duration-slow` | 240 ms | Dialog / sheet enter, page transition |
| `ease-standard` | `cubic-bezier(0.2, 0, 0, 1)` | Most transitions |
| `ease-enter` | `cubic-bezier(0, 0, 0, 1)` | Elements appearing |
| `ease-exit` | `cubic-bezier(0.3, 0, 1, 1)` | Elements leaving (use 0.8 × duration) |

Only `opacity` and `transform` animate. Skeleton shimmer: an opacity pulse 0.55 → 1 over 1200 ms, no moving gradient. With `prefers-reduced-motion` or the app's animation setting off: durations become 0 except opacity fades capped at 80 ms; no translate/scale.

### Target sizes and layout scale

| Token | Desktop (Vuetify 4, canvas 1440 × 900) | Mobile (Framework7 9, canvas 390 × 844) |
| :--- | :--- | :--- |
| `size-body` / `size-ui` | 14 px / 13 px | 16 px / 14 px |
| `target-min` | 24 × 24 px (aim 32 for icon buttons) | 44 × 44 px |
| `control-height` | 36 px (dense 32) | 48 px |
| `list-row-height` | 48 px (two-line 60) | 56 px (two-line 72) |
| `content-max-width` | 1200 px (forms and settings 720 px) | full width, 16 px side gutter |
| `sidebar-width` | 248 px expanded, 72 px rail | n/a |
| `top-bar-height` | 64 px | 44 px navbar + safe area |
| `bottom-bar-height` | n/a | 56 px tabbar + safe area (`env(safe-area-inset-bottom)`) |
| `grid` | 12 columns, 24 px gutter | 4 columns, 16 px gutter |
| `card-padding` | 20 px | 16 px |
| `focus-ring` | 2 px `border-focus`, 2 px offset | same (visible on keyboard focus only) |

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
| Mobile text-size steps shifted by +2 px (`Default` = 16 px body) | Proposed in the token sheet; owner to accept or keep upstream 13–21 px |
| Default amount colours in mock-ups (income = Green, expense = Red) | Upstream default is the reverse (expense = Green, income = Red); the setting stays, only the mock-up choice and possibly the revamp default are open |
| Command palette & global quick-add | Post-R4 ([#50](https://github.com/Muvazana/ezbookkeeping/issues/50)); not designed as part of R1–R3 |
