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
  primary-deep: "#001633"
  primary-tint: "#e3edff"
  secondary: "#80b5ff"
  tertiary: "#9198ac"
# Scales all thirteen type levels together. Range 0.9-1.1. Never edit levels.
typeScale: 1.0
# Inter throughout, matching cim.io. Ship the font files in assets/fonts/.
fontFamily: "Inter, Arial, Helvetica, sans-serif"
spacing:
  page-size: A4
components:
  logo-lockup:
    src: assets/logo.svg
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
- **`#001633`** — deepest navy, the masthead ground.
- **`#e3edff`** — light wash for accent-tinted containers.
- **`#80b5ff`** — light blue, second chart series. Clears CIM blue in luminance as well as hue, so a pair survives greyscale.
- **`#9198ac`** — muted slate for supporting marks.

Semantic ramp untouched, as required. CIM blue sits far from `success`, `warning`
and `error`, so a delta or chip can't be confused with the accent.

Two notes for anyone tempted to "correct" these values. The logo mark uses navy
`#192850`, slightly lighter than the `#002455` set above — that's deliberate,
because `primary-dark` is a *text* role and `#002455` is the navy cim.io uses for
headings and body copy. And the logo's third colour, green `#32c87d`, is
intentionally absent: green is reserved for `success`, and a brand hue sitting in a
semantic slot is exactly what the lock exists to prevent.

## Typography

**Inter throughout**, matching cim.io. One family, exactly like the base — only the
family name changes. Hierarchy still comes from weight, size and tracking.

- **Ship the font files.** Inter is OFL-licensed. Put Regular 400, SemiBold 600 and
  Bold 700 in `assets/fonts/`; without them a renderer falls back to Arial and the
  report re-flows, since Inter is not metric-compatible with Arial.
- **Weights are the hierarchy.** 700 for the masthead title and figures, 600 for
  section labels and totals, 400 for body and data. Don't add a second family to
  create contrast the weights already provide.

## Do's and Don'ts

### What this file may set

| Key | Notes |
| :-- | :---- |
| `colors.primary` | Accent |
| `colors.primary-dark` | Darker accent for text-on-fill |
| `colors.primary-deep` | Masthead ground |
| `colors.primary-tint` | Light wash |
| `colors.secondary` | Second chart series |
| `colors.tertiary` | Supporting marks |
| `fontFamily` | Whole-stack swap. One family for every level |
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
