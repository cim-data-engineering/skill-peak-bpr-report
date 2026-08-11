---
version: alpha
name: CIM
description: >
  Partner theme override. Layers on DESIGN.md — only the keys below are read,
  everything else is inherited. Copy this file, change the values, keep the shape.
omitted:
  - section: typography
    reason: "Overlay — type levels inherited from DESIGN.md"
  - section: spacing
    reason: "Overlay — inherited from DESIGN.md"
  - section: rounded
    reason: "Overlay — inherited from DESIGN.md"
colors:
  primary: "#006cff"
  primary-dark: "#002455"
  primary-tint: "#e3edff"
# Scales all thirteen type levels together. Range 0.9-1.1. Never edit levels.
typeScale: 1.0
# Inter throughout, matching cim.io. Requires font files in assets/fonts/ —
# see Typography for the pagination consequence.
fontFamilyHeading: "Inter, Arial, Helvetica, sans-serif"
fontFamilyBody: "Inter, Arial, Helvetica, sans-serif"
spacing:
  page-size: A4
components:
  logo-lockup:
    src: assets/logo.svg
    height: 9mm
  footer-lockup:
    text: Powered by PEAK
---

## Brand & Style

CIM is a technical blue against deep navy. The base theme's restraint is already
the right register, so this override changes nothing but hue. That's the model for
a good override: **short, and mostly colour.**

## Colors

- **`#006cff`** — CIM blue. Accent rule, score-bar fills, chart series 1, links.
- **`#002455`** — CIM navy. Accent under text or holding a dark fill.
- **`#e3edff`** — light wash for accent-tinted containers.

Semantic ramp untouched, as required. CIM blue sits far from `success`, `warning`
and `error`, so a delta or chip can't be confused with the accent.

Two notes for anyone tempted to "correct" these values. The logo mark uses navy
`#192850`, slightly lighter than the `#002455` set above — that's deliberate,
because `primary-dark` is a *text* role and `#002455` is the navy cim.io uses for
headings and body copy. And the logo's third colour, green `#32c87d`, is
intentionally absent: green is reserved for `success`, and a brand hue sitting in a
semantic slot is exactly what the lock exists to prevent.

## Typography

**Inter throughout**, matching cim.io, which sets Inter for both headings and body
with Arial as its fallback. This replaces the base's Cambria/Arial serif-sans
pairing with a single family.

Three consequences of the swap, accepted deliberately:

- **Font files are required.** Inter is OFL-licensed, so ship `Inter-Regular`,
  `-Medium`, `-SemiBold` and `-Bold` in `assets/fonts/`. Without them a renderer
  falls back to Arial.
- **Pagination differs from the base.** Inter is not metric-compatible with Arial,
  so line breaks land in different places. That's fine — it just means CIM's
  pagination is CIM's, and a missing-font fallback will re-flow.
- **Narrative and data no longer separate by family.** The base leaned on the
  serif-sans split to distinguish prose from figures; with one family that
  distinction rests on size and weight alone. Headings stay at weight 700 as
  locked, which reads heavier than the 500 cim.io uses on the web — correct for
  print, where a heading competes with dense tabular matter rather than whitespace.

## Do's and Don'ts

### What this file may set

| Key | Notes |
| :-- | :---- |
| `colors.primary` | Accent |
| `colors.primary-dark` | Darker accent for text-on-fill |
| `colors.primary-tint` | Light wash |
| `fontFamilyHeading` | Whole-stack swap, four heading levels |
| `fontFamilyBody` | Whole-stack swap, remaining nine levels |
| `typeScale` | Single multiplier, 0.9–1.1 |
| `spacing.page-size` | `A4` or `Letter` only |
| `components.logo-lockup.src` | Partner logo path |
| `components.footer-lockup.text` | Co-brand line, or empty to suppress |

Any other key is rejected at build time, not silently applied.

### Locked in the base

Type scale relationships, spacing, radius, elevation, table and chart anatomy, and
pagination rules — proportion and rhythm are what make the report one system; hue
isn't. Semantic colours are locked because the rating ramp and direction-of-change
are encoded in them.

### Checks a theme must pass

- **Semantic collision** — `primary` must sit a clear colour distance from
  `success`, `warning`, `error`. A red or green brand needs a shifted accent, not a
  shifted semantic.
- **Contrast** — `primary` on white and white on `primary` both meet WCAG AA at the
  sizes used. Use the `-dark` step for text on a tint; a mid-tone fails.
- **Greyscale** — print a sample. Chips distinguishable by label, deltas by sign,
  series by luminance.

### Expected lint output

`design.md lint` on this file reports warnings that are correct for an overlay, not
defects: `orphaned-tokens` on `primary-dark` (the component consuming it lives in the
base), and `broken-ref` on `logo-lockup.src` / `footer-lockup.text`
(the spec's sub-token list has no asset path or text string, and its documented
behaviour for an unknown component property is "accept with warning"). Lint the
**merged** system for a clean report.

### Rules

- Do keep this file to the table above — a short override can't drift.
- Do supply the logo as SVG; it's constrained to `logo-lockup.height`. `assets/`
  holds `logo.svg` (325×94, 3.46:1 — about 31mm wide at the 9mm lockup height) and
  `logo-white.svg` for use on a dark fill.
- Don't edit `DESIGN.md` to brand a report; it's shared by every partner.
- Don't override individual type levels to fit content — cut content or move
  `typeScale`.
