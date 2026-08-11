---
version: alpha
name: Performance Review Base
description: >
  Print-first base theme for quarterly building performance reports. Brand-neutral
  by design — identity comes from DESIGN.override.md. Don't edit this file to brand
  a report.
typeScale: 1.0
# Office-safe pairing. Every fallback is metric-compatible with the one before it,
# so pagination doesn't shift between machines. A partner may swap either or both.
fontFamilyHeading: "Cambria, Caladea, Georgia, serif"
fontFamilyBody: "Arial, Liberation Sans, Helvetica, sans-serif"
colors:
  # ---- Accent placeholders. The only colours a partner theme replaces. ----
  primary: "#33415c"
  primary-dark: "#1f2836"
  primary-tint: "#eef1f5"

  # ---- Neutral ramp. Locked. ----
  white: "#ffffff"
  neutral-25: "#fafbfc"
  neutral-50: "#f4f6f8"
  neutral-100: "#e8ebef"
  neutral-200: "#d8dde3"
  neutral-300: "#bcc3cb"
  neutral-400: "#939ca7"
  neutral-500: "#6d7681"
  neutral-600: "#535b66"
  neutral-700: "#3c434d"
  neutral-800: "#272d35"
  neutral-900: "#171c22"

  # ---- Semantic roles. Locked — the report encodes meaning in these. ----
  success: "#12b76a"
  success-dark: "#027a48"
  success-tint: "#ecfdf3"
  warning: "#f79009"
  warning-dark: "#b54708"
  warning-tint: "#fffaeb"
  error: "#f04438"
  error-dark: "#b42318"
  error-tint: "#fef3f2"

  # ---- Surface roles ----
  surface: "{colors.white}"
  surface-sunken: "{colors.neutral-50}"
  on-surface: "{colors.neutral-800}"
  on-surface-strong: "{colors.neutral-900}"
  on-surface-secondary: "{colors.neutral-700}"
  on-surface-muted: "{colors.neutral-500}"
  on-primary: "{colors.white}"
  outline: "{colors.neutral-200}"
  outline-strong: "{colors.neutral-300}"
  hairline: "{colors.neutral-100}"

  # ---- Data display ----
  bar-track: "{colors.neutral-100}"
  bar-fill: "{colors.primary}"
  chart-series-1: "{colors.primary}"
  chart-series-2: "{colors.neutral-300}"
  chart-series-2-outline: "{colors.neutral-500}"
  chart-grid: "{colors.neutral-100}"
  chart-axis: "{colors.neutral-400}"
  chart-label: "{colors.neutral-500}"
typography:
  display:
    fontFamily: "Cambria, Caladea, Georgia, serif"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.01em
  metric-display:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 30px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.02em
    fontFeature: "tnum"
  headline-lg:
    fontFamily: "Cambria, Caladea, Georgia, serif"
    fontSize: 21px
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: -0.005em
  headline-md:
    fontFamily: "Cambria, Caladea, Georgia, serif"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 1.35
  headline-sm:
    fontFamily: "Cambria, Caladea, Georgia, serif"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.4
  body-lg:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.55
  body-md:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
  body-sm:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
  label-lg:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: 0.01em
  label-md:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.05em
  label-sm:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 10px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.07em
  numeric-md:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
    fontFeature: "tnum"
  numeric-lg:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 17px
    fontWeight: 600
    lineHeight: 1.3
    fontFeature: "tnum"
rounded:
  none: 0px
  sm: 3px
  md: 6px
  lg: 10px
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  section-gap: 28px
  heading-gap: 10px
  card-gap: 12px
  card-padding: 14px
  table-cell-x: 10px
  table-cell-y: 7px
  chip-x: 8px
  chip-y: 3px
  bar-height: 6px
  bar-width: 76px
  chart-height: 180px
  chart-gap: 20px
  # ---- Print geometry. In spacing so the dimensions survive token export;
  # page-size and page-columns are non-dimension and are dropped by exporters. ----
  page-size: A4
  page-width: 210mm
  page-height: 297mm
  page-margin-top: 20mm
  page-margin-bottom: 18mm
  page-margin-left: 18mm
  page-margin-right: 18mm
  page-header-height: 12mm
  page-footer-height: 10mm
  page-columns: 1
  page-hairline-weight: 0.5pt
components:
  report-title:
    typography: "{typography.display}"
    textColor: "{colors.on-surface-strong}"
  report-byline:
    typography: "{typography.body-lg}"
    textColor: "{colors.on-surface-muted}"
  report-meta:
    typography: "{typography.label-lg}"
    textColor: "{colors.on-surface-muted}"
  section-heading:
    typography: "{typography.headline-lg}"
    textColor: "{colors.on-surface-strong}"
  accent-rule:
    backgroundColor: "{colors.primary}"
    height: 2px
  callout:
    backgroundColor: "{colors.primary-tint}"
    textColor: "{colors.primary-dark}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.card-padding}"
  metric-tile:
    backgroundColor: "{colors.surface-sunken}"
    textColor: "{colors.on-surface-strong}"
    typography: "{typography.numeric-lg}"
    rounded: "{rounded.md}"
    padding: "{spacing.card-padding}"
  metric-tile-label:
    typography: "{typography.label-md}"
    textColor: "{colors.on-surface-muted}"
  impact-value:
    typography: "{typography.metric-display}"
    textColor: "{colors.on-surface-strong}"
  impact-label:
    typography: "{typography.headline-sm}"
    textColor: "{colors.on-surface}"
  impact-subtitle:
    typography: "{typography.body-sm}"
    textColor: "{colors.on-surface-muted}"
  rating-chip:
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.chip-y} {spacing.chip-x}"
  rating-chip-excellent:
    backgroundColor: "{colors.success-dark}"
    textColor: "{colors.on-primary}"
  rating-chip-good:
    backgroundColor: "{colors.success-tint}"
    textColor: "{colors.success-dark}"
  rating-chip-average:
    backgroundColor: "{colors.warning-tint}"
    textColor: "{colors.warning-dark}"
  rating-chip-poor:
    backgroundColor: "{colors.error-dark}"
    textColor: "{colors.on-primary}"
  rating-chip-neutral:
    backgroundColor: "{colors.neutral-100}"
    textColor: "{colors.neutral-600}"
  data-table-header:
    typography: "{typography.label-md}"
    textColor: "{colors.on-surface-secondary}"
    backgroundColor: "{colors.surface}"
  data-table-cell:
    typography: "{typography.body-md}"
    textColor: "{colors.on-surface}"
    padding: "{spacing.table-cell-y} {spacing.table-cell-x}"
  data-table-cell-numeric:
    typography: "{typography.numeric-md}"
    textColor: "{colors.on-surface}"
  data-table-row-alt:
    backgroundColor: "{colors.neutral-25}"
  data-table-rule:
    backgroundColor: "{colors.hairline}"
    height: 0.5pt
  data-table-outline:
    backgroundColor: "{colors.outline}"
    height: 0.5pt
  data-table-summary-row:
    typography: "{typography.label-lg}"
    textColor: "{colors.on-surface-strong}"
    backgroundColor: "{colors.surface-sunken}"
  container-outline:
    backgroundColor: "{colors.outline-strong}"
    height: 0.5pt
  score-bar-track:
    backgroundColor: "{colors.bar-track}"
    rounded: "{rounded.full}"
    height: "{spacing.bar-height}"
    width: "{spacing.bar-width}"
  score-bar-fill:
    backgroundColor: "{colors.bar-fill}"
    rounded: "{rounded.full}"
    height: "{spacing.bar-height}"
  delta-up:
    textColor: "{colors.success-dark}"
    typography: "{typography.numeric-md}"
  delta-down:
    textColor: "{colors.error-dark}"
    typography: "{typography.numeric-md}"
  delta-flat:
    textColor: "{colors.on-surface-muted}"
    typography: "{typography.numeric-md}"
  rank-medal:
    textColor: "{colors.warning-dark}"
    size: 13px
  chart-frame:
    height: "{spacing.chart-height}"
    backgroundColor: "{colors.surface}"
  chart-series-primary:
    backgroundColor: "{colors.chart-series-1}"
  chart-series-secondary:
    backgroundColor: "{colors.chart-series-2}"
  chart-series-secondary-outline:
    backgroundColor: "{colors.chart-series-2-outline}"
    height: 0.75pt
  chart-gridline:
    backgroundColor: "{colors.chart-grid}"
    height: 0.5pt
  chart-axis-line:
    backgroundColor: "{colors.chart-axis}"
    height: 0.5pt
  chart-axis-label:
    typography: "{typography.label-sm}"
    textColor: "{colors.chart-label}"
  win-heading:
    typography: "{typography.headline-md}"
    textColor: "{colors.on-surface-strong}"
  win-body:
    typography: "{typography.body-md}"
    textColor: "{colors.on-surface}"
  win-link:
    typography: "{typography.body-sm}"
    textColor: "{colors.primary-dark}"
  footnote:
    typography: "{typography.body-sm}"
    textColor: "{colors.on-surface-muted}"
  page-header:
    typography: "{typography.label-md}"
    textColor: "{colors.on-surface-muted}"
  page-footer:
    typography: "{typography.label-sm}"
    textColor: "{colors.on-surface-muted}"
  logo-lockup:
    height: 9mm
  footer-lockup:
    typography: "{typography.label-sm}"
    textColor: "{colors.on-surface-muted}"
---

## Brand & Style

Print-first. The artefact is a paginated A4 document read on screen, forwarded to a
building owner, and often printed. Quiet institutional confidence: density and
precision, no decoration. Numbers are the loudest thing on the page.

Brand-neutral by design — `colors.primary` is a placeholder, not an identity.

## Colors

A cool neutral ramp, one accent, three locked semantic roles. Colour marks state
and the accent; everything else is neutral.

- **`primary`** — accent rule, score-bar fills, chart series 1, links. The only
  hue a partner replaces.
- **Neutral ramp** — all structure. Body `neutral-800`, headings `neutral-900`,
  table headers `neutral-700`, secondary `neutral-500`, hairlines `neutral-100`.
- **`success` / `warning` / `error`** — state only. Locked: if the accent
  collides with error, a red delta stops meaning anything.

**Colour is always redundant.** Chips carry a label, deltas carry a sign and a
direction mark, chart series differ in luminance. Nothing is encoded by hue alone —
that's what survives greyscale printing and colour-blind readers.

**Contrast:** text on a tint uses the `-dark` step of that ramp, never the
mid-tone. `success` on `success-tint` is 2.49:1 and fails AA.

## Typography

Cambria headings, Arial everywhere else — both ubiquitous in Windows, macOS and
Office, so nothing is embedded or downloaded. The serif/sans split separates
narrative from data without relying on weight.

**Fallbacks are metric-compatible, not just similar** — Caladea for Cambria,
Liberation Sans for Arial. Same advance widths means line breaks land in the same
place, so pagination doesn't move on a renderer missing the first choice. This is
why the pairing isn't Georgia: equally available, but no metric-compatible
substitute exists.

**Numerals stay in the sans**, including `metric-display`. Arial's digits are
uniform-width by construction; `tnum` is declared so a fallback still aligns.
Georgia would have been worse than a width mismatch — it ships old-style figures
that won't align in a column at all.

Labels are the only uppercase, always with positive tracking, never in the serif.
Sizes are px against a 96dpi reference (1px ≈ 0.75pt) because the spec admits px,
em and rem but not pt. Partners scale with `typeScale`, never per level.

## Layout

Single column, 4px base grid. Three vertical gaps only: `section-gap` between
sections, `heading-gap` below a heading, `card-gap` between peers. Sections stack —
the only row is the four Analytics tiles, which are one fact, not four.

Tables run full column width. Columns sized by content class: labels take the
remainder, numerics fit their widest value, bars fixed at `bar-width`.

**Page geometry** lives in `spacing` under `page-*` rather than a top-level
section, because unknown top-level groups survive in the file but are silently
dropped by `export`. The dimension values then survive as real CSS variables;
`page-size` and `page-columns` are non-dimension and still drop, so a consumer
must read those from the file. A4 base; `Letter` is the one geometry value a
partner may override, being regional rather than taste.

Rules are 0.5pt hairlines, horizontal only — no vertical rules, no full grids.

**Pagination is content-aware.** A heading never ends a page. A table header never
leaves its first row, nor a summary row its body. Charts and key wins never split.

## Elevation & Depth

None. Shadows are a screen affordance and muddy in print. Hierarchy comes from
tonal fill (`surface-sunken`, `neutral-25` zebra), 0.5pt hairlines, and type scale
— reach for scale before fill.

## Shapes

`sm` for small marks, `md` for tiles and containers, `lg` for the title block.
Chips are `full` — a pill reads as state, not container.

Icons are **vector marks, never glyph-font characters**. A glyph bets the renderer
has that codepoint embedded, and that bet loses silently.

## Components

- **Metric tiles** — four equal tiles, caption above value, no icons or bars.
  Establishing facts, not performance.
- **Impact rows** — chip *before* the value, so the verdict lands before the
  number. `metric-display` is the largest type after the title.
- **Rating chips** — a fill ladder, not four flat tints: Excellent solid
  `success-dark`, Good `success-tint`, Average `warning-tint`, Poor solid
  `error-dark`. Ends solid, middle tinted, every pair clears AA. Never without text.
- **Tables** — uppercase `label-md` header, `numeric-md` right-aligned, `neutral-25`
  zebra. Summary rows sit behind a rule on `surface-sunken`: they don't participate
  in the ranking. **Bars appear only on 0–100 values** (health scores, completion
  rate); counts stay plain numerals, because a bar on an unbounded count implies a
  scale that doesn't exist. A count that demands attention is emphasised when
  non-zero and muted at zero.
- **Score bars** — fixed track, proportional fill, value beside it. **Never
  coloured by rating** — rating is the chip's job. A bar that changes colour makes
  length and hue compete, and length loses.
- **Deltas** — sign, direction mark, and colour. All three, always.
- **Charts** — gridlines on the value axis only. No borders, no legend for a single
  series, no data labels where an axis already says it. Grouped series differ in
  luminance as well as hue so the pair survives greyscale. Vector where the format
  permits.
- **Key wins** — heading, two to three sentences, a link. No card, no fill; wins
  read as prose.

## Do's and Don'ts

- Do treat colour as redundant encoding — every state also carries a label, sign
  or shape.
- Do use the `-dark` step for text on a tint.
- Do use `tnum` levels for every figure in a column.
- Do keep headings with their content, table headers with their first row, summary
  rows with their body.
- Do render charts and icons as vectors, and check the page in greyscale before
  shipping a theme.
- Don't introduce a hue that isn't a token — a third chart series comes from the
  neutral ramp.
- Don't use `success` / `warning` / `error` decoratively or as an accent.
- Don't exceed weight 700, or use more than two weights in a section.
- Don't override individual type levels to fit content — cut content or move
  `typeScale`.
- Don't split a chart or a key win across pages, or use vertical table rules.
- Don't rely on a glyph font, or communicate anything with a shadow.
- Don't edit this file to brand a report. Use `DESIGN.override.md`.
