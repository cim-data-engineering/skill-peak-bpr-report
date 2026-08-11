# Plan — DESIGN.md theming for the quarterly BPR report

Branch: `design-md-theming`

## Objective

Standardise the look of the BPR report so it is beautiful, consistent and
repeatable across partners, without the partner ever editing layout code.

The skill owns **business logic**. `DESIGN.md` owns **appearance**. `MODEL.md`
owns **assumptions**. No file prescribes a toolchain — the client picks how to
render.

## Architecture

```
SKILL.md              business logic; emits report.md
SCHEMA.md             report.md block contract
MODEL.md              model assumptions: labour rate, mins per check. Edit in place
DESIGN.md             base theme, brand-neutral (ours — don't edit)
DESIGN.override.md    partner theme: colours, font, logo, lockup
assets/
  logo.svg            partner logo (vector preferred)
  fonts/              partner font files, if overriding the family
reports/
  <site>-<YYYY-QN>/
    report.md         the editable artefact
    report.pdf        rendered output
```

**`DESIGN.override.md` is the partner's, everything else is ours** — a skill update
never clobbers their theme.

`MODEL.md` deliberately has no override file. It's four numbers and a benchmark
table, so a second file costs more than it saves; partners edit it in place and
keep a copy, since a skill update replaces it. DESIGN.md gets the override
treatment because it's a large shared baseline where the risk is over-reach, not
where to put a rate.

## Pipeline

```
PEAK data ──▶ report.md ──▶ report.pdf
            (model writes)  (render step, no model)
```

Two steps, not one. `report.md` is the editable surface: a partner reads it,
changes a sentence, re-renders, and nothing else in the document moves. The
skill prescribes this **artefact contract** but not the tooling.

`report.md` structure: prose in plain Markdown; anything with a visual component
or a chart in a fenced `bpr-*` YAML block. Malformed blocks fail loudly rather
than rendering unstyled.

## Theming model

Base is **brand-neutral**. CIM ships its own `DESIGN.override.md`, so the
override path is the same one partners use and cannot be half-built.

Partner may override:

- `colors.primary`, `colors.primary-dark`, `colors.primary-tint`
- `fontFamilyHeading`, `fontFamilyBody` (whole-stack swaps only)
- `typeScale` — a single multiplier, not 13 independent sizes
- logo path, footer lockup text
- `spacing.page-size` (A4 ↔ Letter only)

Locked in base: type scale relationships, spacing, radius, elevation, table
anatomy, chart anatomy, and all semantic colours. Semantic colours are locked
because the report encodes meaning in green-up/red-down and a four-level rating
ramp; a partner whose brand *is* red would silently break that encoding.

Checks: reject an accent within a small colour distance of any semantic colour;
run `design.md lint` for WCAG contrast on accent-on-white and white-on-accent.

## Model assumptions

Per-currency labour rates, selected by site currency. **No FX conversion** —
labour markets don't track exchange rates, and a converted rate is both
non-deterministic and wrong on the merits.

| Currency | Rate/hr |
| :------- | ------: |
| AUD | 150 |
| USD | 110 |
| GBP | 80 |
| EUR | 90 |

Unknown currency: stop and ask, never invent.

The report footnote and the priority table are **generated** from the model
files, so the prose can never contradict the arithmetic.

The model is *inspection time avoided* — the manual check a rule replaces. Not
time-to-fix. Fix-time would be an additional model, not a rename.

## Steps

1. **`DESIGN.md`** — base theme, brand-neutral, print-first. Done
2. **`DESIGN.override.md`** — CIM as the worked example. Done
3. `MODEL.md` — model assumptions, edited in place. No override file. Done
4. `SKILL.md` split on the semantic/visual seam. Done. Sort order, row inclusion and
   exclusion rules stay; "green up, red down", "trophy at #1", "colour the
   rating not the bar" move into DESIGN.md Components
5. `report.md` schema in SCHEMA.md — block fields and their component tokens. Done
6. Sample render for sign-off against both theme files

## Deferred

`.docx` side-output from the same `report.md`. Build on request, label
reduced-fidelity.

## Known tension

Tool-agnostic rendering caps how deterministic the output can be — tokens pin
colour, type and component anatomy, but not where a page breaks. Mitigated by
outcome constraints in Do's and Don'ts (A4, vector charts where the format
allows, no heading orphaned from its table, no glyph-font icons, greyscale
legible). Mitigated, not eliminated.
