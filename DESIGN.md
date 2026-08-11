---
version: alpha
name: Performance Review Base
description: >
  Print-first base theme for quarterly building performance reports. Brand-neutral
  by design — identity comes from DESIGN.override.md. Don't edit this file to brand
  a report.
typeScale: 1.0
# One family, office-safe. Hierarchy comes from weight, size and tracking — never
# from a second typeface. A partner theme swaps this single token.
fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
colors:
  # ---- Accent placeholders. The only colours a partner theme replaces. ----
  primary: "#33415c"
  primary-dark: "#1f2836"
  primary-deep: "#141a24"
  primary-200: "#9aa7bd"
  primary-tint: "#eef1f5"
  secondary: "#6e8ca8"
  tertiary: "#a9b4c0"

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
  text-primary: "{colors.neutral-900}"
  text-secondary: "{colors.neutral-700}"
  text-tertiary: "{colors.neutral-500}"
  on-primary: "{colors.white}"
  outline: "{colors.neutral-200}"
  outline-strong: "{colors.neutral-300}"
  hairline: "{colors.neutral-100}"

  masthead: "{colors.primary-deep}"
  on-masthead: "{colors.white}"
  on-masthead-muted: "{colors.primary-200}"
  surface-tinted: "{colors.neutral-25}"

  # ---- Data display ----
  bar-track: "{colors.neutral-100}"
  bar-fill: "{colors.primary}"
  chart-series-1: "{colors.primary}"
  chart-series-2: "{colors.secondary}"
  chart-series-2-outline: "{colors.primary-dark}"
  chart-grid: "{colors.neutral-100}"
  chart-axis: "{colors.neutral-400}"
  chart-label: "{colors.neutral-500}"
typography:
  display:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.04
    letterSpacing: -0.022em
  display-sub:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.01em
  eyebrow:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 10px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.18em
  section-label:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.15em
  section-note:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 12.5px
    fontWeight: 400
    lineHeight: 1.5
  figure:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
    fontFeature: "tnum"
  figure-label:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
  spec-value:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
    fontFeature: "tnum"
  meta-key:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 9.5px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.14em
  meta-value:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.35
  data:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 12.5px
    fontWeight: 400
    lineHeight: 1.4
    fontFeature: "tnum"
  data-strong:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 12.5px
    fontWeight: 600
    lineHeight: 1.4
    fontFeature: "tnum"
  table-header:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 9.5px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0.1em
  tag:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 9px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.1em
  body-md:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 13.5px
    fontWeight: 400
    lineHeight: 1.62
  body-sm:
    fontFamily: "Arial, Liberation Sans, Helvetica, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.5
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
  section-pad-x: 22mm
  section-pad-y: 12mm
  masthead-pad-x: 22mm
  masthead-pad-y: 14mm
  meta-gap: 26px
  rule-ink: 2px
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
  masthead:
    backgroundColor: "{colors.masthead}"
    textColor: "{colors.on-masthead}"
    padding: "{spacing.masthead-pad-y} {spacing.masthead-pad-x}"
  masthead-eyebrow:
    typography: "{typography.eyebrow}"
    textColor: "{colors.on-masthead-muted}"
  masthead-title:
    typography: "{typography.display}"
    textColor: "{colors.on-masthead}"
  masthead-sub:
    typography: "{typography.display-sub}"
    textColor: "{colors.on-masthead-muted}"
  masthead-partner:
    typography: "{typography.meta-value}"
    textColor: "{colors.on-masthead}"
  meta-key:
    typography: "{typography.meta-key}"
    textColor: "{colors.on-masthead-muted}"
  meta-value:
    typography: "{typography.meta-value}"
    textColor: "{colors.on-masthead}"
  section:
    backgroundColor: "{colors.surface}"
    padding: "{spacing.section-pad-y} {spacing.section-pad-x}"
  section-tinted:
    backgroundColor: "{colors.surface-tinted}"
  section-label:
    typography: "{typography.section-label}"
    textColor: "{colors.primary}"
  section-note:
    typography: "{typography.section-note}"
    textColor: "{colors.text-tertiary}"
  spec-key:
    typography: "{typography.meta-key}"
    textColor: "{colors.text-tertiary}"
  spec-value:
    typography: "{typography.spec-value}"
    textColor: "{colors.text-primary}"
  spec-unit:
    typography: "{typography.body-sm}"
    textColor: "{colors.text-tertiary}"
  figure:
    typography: "{typography.figure}"
    textColor: "{colors.text-primary}"
  figure-label:
    typography: "{typography.figure-label}"
    textColor: "{colors.text-secondary}"
  delta:
    typography: "{typography.data}"
    textColor: "{colors.text-tertiary}"
  delta-up:
    typography: "{typography.data}"
    textColor: "{colors.success-dark}"
  delta-down:
    typography: "{typography.data}"
    textColor: "{colors.error-dark}"
  delta-flat:
    typography: "{typography.data}"
    textColor: "{colors.text-tertiary}"
  score-bar-track:
    backgroundColor: "{colors.bar-track}"
    height: "{spacing.bar-height}"
    width: "{spacing.bar-width}"
    rounded: "{rounded.full}"
  score-bar-fill:
    backgroundColor: "{colors.bar-fill}"
    height: "{spacing.bar-height}"
    rounded: "{rounded.full}"
  delta-warn:
    typography: "{typography.data}"
    textColor: "{colors.warning-dark}"
  rating-chip:
    typography: "{typography.tag}"
    rounded: "{rounded.sm}"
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
    typography: "{typography.table-header}"
    textColor: "{colors.text-secondary}"
  data-table-header-rule:
    backgroundColor: "{colors.text-primary}"
    height: "{spacing.rule-ink}"
  data-table-cell:
    typography: "{typography.body-md}"
    textColor: "{colors.text-secondary}"
    padding: "{spacing.table-cell-y} {spacing.table-cell-x}"
  data-table-cell-numeric:
    typography: "{typography.data}"
    textColor: "{colors.text-secondary}"
  data-table-rule:
    backgroundColor: "{colors.hairline}"
    height: 0.5pt
  data-table-total-row:
    typography: "{typography.data-strong}"
    textColor: "{colors.text-primary}"
  data-flag:
    textColor: "{colors.warning-dark}"
    typography: "{typography.data-strong}"
  data-zero:
    textColor: "{colors.neutral-400}"
    typography: "{typography.data}"
  data-positive:
    textColor: "{colors.primary}"
    typography: "{typography.data}"
  note:
    typography: "{typography.section-note}"
    textColor: "{colors.text-tertiary}"
    padding: "{spacing.sm}"
  note-rule:
    backgroundColor: "{colors.outline}"
    width: 2px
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
    typography: "{typography.tag}"
    textColor: "{colors.chart-label}"
  legend-label:
    typography: "{typography.body-sm}"
    textColor: "{colors.text-tertiary}"
  win-heading:
    typography: "{typography.meta-value}"
    textColor: "{colors.text-primary}"
  win-body:
    typography: "{typography.body-md}"
    textColor: "{colors.text-secondary}"
  win-link:
    typography: "{typography.body-sm}"
    textColor: "{colors.primary-dark}"
  footnote:
    typography: "{typography.body-sm}"
    textColor: "{colors.text-tertiary}"
  page-footer:
    typography: "{typography.tag}"
    textColor: "{colors.text-tertiary}"
  logo-lockup:
    height: 9mm
  footer-lockup:
    typography: "{typography.tag}"
    textColor: "{colors.text-tertiary}"

---

## Brand & Style

Print-first. The artefact is a paginated A4 document read on screen, forwarded to a
building owner, and often printed. Quiet institutional confidence: density and
precision, no decoration. Numbers are the loudest thing on the page.

Brand-neutral by design — `colors.primary` is a placeholder, not an identity.

## Colors

**Three brand steps and three text steps.** Everything else is neutral.

- **`primary`** — the accent. Section labels, chart series 1, links. The one hue a
  partner replaces.
- **`secondary`** — a lighter companion to the accent, used for the second chart
  series so a pair reads apart in colour *and* luminance.
- **`tertiary`** — a further-muted step for supporting marks and light fills.
- **`text-primary` / `text-secondary` / `text-tertiary`** — headings and figures,
  then body, then captions. Scope notes, deltas and comparisons are **tertiary**:
  they are context for the figure, not competitors to it. Never set supporting text
  in the accent — accent-coloured body text reads as a link and shouts louder than
  the number it explains.
- **`success` / `warning` / `error`** — state only, locked.

Colour is always redundant: chips carry a label, deltas a sign and a direction mark,
chart series differing luminance. Text on a tint uses the `-dark` step of that ramp;
a mid-tone on its own tint fails AA.

## Typography

**One family, sixteen levels.** Hierarchy comes from weight, size, tracking and case
— never from a second typeface. A partner swaps the single `fontFamily` token and
nothing else moves.

Arial by default: universally present, and metric-compatible with Liberation Sans so
pagination holds on a Linux renderer. Weights do the work — 700 for the masthead
title and figures, 600 for section labels and totals, 400 for body and data.

Three levels carry `tnum` and every level forces lining figures, because a fallback
family may default to old-style numerals that will not align in a column.

Sizes are px against a 96dpi reference (1px ≈ 0.75pt); the spec admits px, em and rem
but not pt. Partners scale with `typeScale`, never per level.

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

**Masthead.** Dark `masthead` panel: mono-tracked eyebrow, the site name at
`display`, the city beneath, then a labelled key/value strip — reporting period,
comparison basis, preparer, issue date. Dates live here as labelled fields, not
buried in a byline. Partner logo sits opposite, reversed out.

**Sections.** `h2` is a *quiet* label — small, uppercase, tracked, in the accent
colour — followed by a one-line scope note naming the window and the basis. The
figures are the loud thing on the page, not the headings. Sections alternate white
and `surface-tinted` to separate them without rules.

**Spec strip.** Establishing facts in a divided grid under a 2px ink rule: mono key
above a `spec-value` figure, unit in small muted text.

**Impact rows.** Rating chip in a fixed column, then the figure and its label on one
line — `98.8%` at `figure` weight against *equipment health maintained* at
`figure-label` — with the comparison beneath at `data`. One line per metric, no
stacked restatement.

**Tables.** Mono `data` numerals, right-aligned. 2px ink rule under the header and
above the total row; 0.5pt hairlines between rows; no zebra, no vertical rules.
Header cells carry the actual window on a second line (`Last month / Jul 2026`).

**Score bars.** A fixed track on a 0–100 scale with the value beside it, and the
rating chip alongside. **Colour the rating, not the bar** — the fill is always
`bar-fill`, so length and hue never compete to say the same thing. Counts stay plain
numerals: a bar on an unbounded count implies a scale that doesn't exist.

Note the honest limitation: health scores cluster between 95% and 100%, so bar
lengths sit within a few pixels of each other. The chip and the signed change are
what a reader actually discriminates on.

**Charts.** Line, bar, grouped bar. Value-axis gridlines only, rounded tick values, no
chart junk. Grouped series differ in luminance as well as hue so the pair survives
greyscale. Vector wherever the format permits.

**Notes.** Interpretation sits under its table or chart at `section-note`, behind a
2px left rule. That is where a finding gets explained — never in the section label.

**Key wins.** A short heading, two to three sentences, and the ticket links. No card,
no fill; wins read as prose.

## Do's and Don'ts

- Do keep `h2` quiet and the figures loud. A section label is a signpost, not a headline.
- Do give every section a scope note naming its window and basis.
- Do set scope notes, deltas and comparisons in `text-tertiary`, never the accent.
- Do treat colour as redundant encoding — every state also carries a label or sign.
- Do use the `-dark` step of a ramp for text on its tint. Mid-tone on tint fails AA.
- Do force lining figures and use `tnum` for any column of numbers.
- Don't add a second typeface. Weight, size, tracking and case are the hierarchy.
- Don't colour a score bar by rating — the chip carries state, the bar carries length.
- Don't use `success` / `warning` / `error` decoratively or as an accent.
- Don't use zebra striping or vertical rules; hairlines and ink rules only.
- Don't split a chart, a table row, or a key win across pages.
- Don't communicate anything with a shadow, or depend on a glyph font for an icon.
- Don't edit this file to brand a report. Use `DESIGN.override.md`.
