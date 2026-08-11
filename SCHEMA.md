# report.md schema

The contract between the skill and the renderer. Blocks carry **data only** — no
colours, sizes or spacing. Presentation is `DESIGN.md`.

## Frontmatter

```yaml
---
site: Northbank Tower
siteSlug: northbank-tower
partnerCompany: Acme Facilities
partnerService: Managed Building Services
periodStart: 2026-04-01
periodEnd: 2026-06-30
issueDate: 2026-07-08
currency: AUD
buildingSize: { value: 24800, unit: sqm }
---
```

Feeds the title block and the running header. `currency` must match a rate row in
`MODEL.md`.

## Two rules for every block

**Store only what can't be computed.** Change, completion rate, ratings, ranks and
totals are derived at render, so they can't disagree with the values they come
from. A stored `chg` that contradicts its own columns is the failure this prevents.

**Fail loudly.** An unknown block type, a missing required field, or a series
length that doesn't match `xLabels` is an error. Never render a malformed block as
an unstyled table.

## `bpr-metrics`

Analytics overview. Exactly four items.

````
```bpr-metrics
items:
  - { label: Building size, value: 24800, unit: sqm }
  - { label: Equipment, value: 412 }
  - { label: Sensors, value: 6840 }
  - { label: Rules, value: 1216 }
```
````

Renders as `metric-tile` + `metric-tile-label`.

## `bpr-impact`

Operational impact. Four rows, order fixed. `rating` is one of the benchmark
ratings, or the literals `Continuous` / `Modelled`.

````
```bpr-impact
rows:
  - rating: Good
    label: 97.8% equipment health maintained
    value: Site equipment health score last 3 months
    subtitle: Up 1.4 pp vs 96.4% over the last 12 months
  - rating: Modelled
    label: $48,120 labor cost avoided
    value: Per the labor cost avoided model
    subtitle: 321 hours and 40.1 working days of inspection time
```
````

Renders as `rating-chip-*` + `impact-value` + `impact-label` + `impact-subtitle`.
The chip precedes the value.

## `bpr-table type=equipment-health`

One row per equipment type with at least one scored rule, plus a site row outside
the sort. Exclude BACER / Bacer (System).

````
```bpr-table type=equipment-health
rows:
  - { type: AHU, equipment: 12, rules: 96, lastMonth: 98.4, last3Months: 96.1 }
  - { type: Chiller, equipment: 4, rules: 52, lastMonth: 94.2, last3Months: 97.0 }
site: { equipment: 412, rules: 1216, lastMonth: 97.9, last3Months: 97.8 }
```
````

Derived: `chg` = `lastMonth − last3Months` in pp; rating per the equipment health
benchmark; sort by biggest positive `chg`, then biggest negative.

Renders as `data-table-*` with `score-bar-*` on the two score columns,
`rating-chip-*`, and `delta-up|down|flat` on `chg`. `equipment` and `rules` are
counts — plain numerals, no bars. The site row is a `data-table-summary-row`.

## `bpr-table type=leaderboard`

Include assignees with zero resolved but open actions. Exclude actions marked Not
Doing.

````
```bpr-table type=leaderboard
rows:
  - { assignee: Dana Whitfield, company: Acme Facilities, resolved: 47, openNow: 3 }
  - { assignee: Sam Oduya, company: Northbank Services, resolved: 31, openNow: 0 }
  - { assignee: Ravi Menon, company: Acme Facilities, resolved: 0, openNow: 5 }
```
````

Derived: `completionRate` = `resolved / (resolved + openNow)`; rank by `resolved`
descending, tie-break on `completionRate` descending; total row.

Renders as `data-table-*` with `score-bar-*` on completion rate and `rank-medal`
at rank 1. `resolved` and `openNow` are counts — no bars, emphasised when non-zero.

Guard the zero case: `resolved: 0, openNow: 0` gives a 0/0 completion rate. Render
it as `—`, not `0%` or `NaN`.

## `bpr-chart`

`type` is `line`, `bar` or `grouped-bar`. Every series must be the same length as
`xLabels`.

````
```bpr-chart type=line
title: Site equipment health score
xLabels: [Jan, Feb, Mar, Apr, May, Jun]
yAxis: auto
series:
  - { name: Health score, values: [96.1, 96.8, 97.2, 97.0, 97.6, 97.9] }
```

```bpr-chart type=grouped-bar
title: Alerts raised vs resolved
xLabels: [Jan, Feb, Mar, Apr, May, Jun]
yAxis: zero
series:
  - { name: Raised, values: [42, 38, 51, 44, 39, 47] }
  - { name: Resolved, values: [40, 41, 47, 46, 37, 45] }
```
````

`yAxis: auto` for health scores — a 0-100 axis flattens the variation that matters
at that range. `yAxis: zero` for counts, where a truncated axis exaggerates
differences.

Renders as `chart-frame`, `chart-series-primary` / `chart-series-secondary`,
`chart-gridline`, `chart-axis-line`, `chart-axis-label`.

## Key wins

Plain Markdown, no block. `###` heading naming the outcome and the equipment, two
to three sentences, then the ticket link(s). Renders as `win-heading` / `win-body`
/ `win-link`.
