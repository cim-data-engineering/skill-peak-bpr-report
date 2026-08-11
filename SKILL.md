---
name: skill-peak-bpr-report
description: >
  Generates a quarterly Building Performance Review (BPR) report for a PEAK site:
  analytics overview, operational impact with modelled labor cost avoided,
  equipment health snapshot and monthly trends, alerts raised vs resolved,
  assignee leaderboard, and key wins. Invoke explicitly with
  /skill-peak-bpr-report.
disable-model-invocation: true
---

# Quarterly Building Performance Review

This skill owns **what the numbers mean**. Appearance is owned by `DESIGN.md`,
assumptions by `MODEL.md`. Don't restate a value those files own, and don't
specify colours, sizes or spacing here.

## Sections

1. [Before you start](#before-you-start)
2. [Output](#output)
3. [Report title](#report-title)
4. [Analytics overview](#analytics-overview)
5. [Operational impact](#operational-impact)
6. [Equipment health snapshot](#equipment-health-snapshot)
7. [Monthly equipment health](#monthly-equipment-health)
8. [Alerts raised vs resolved](#alerts-raised-vs-resolved)
9. [Assignee leaderboard](#assignee-leaderboard)
10. [Key wins](#key-wins)

## Before you start

Resolve all four inputs before pulling any data or generating any section. Do not
guess, do not infer from the site record, and do not proceed with placeholders.

| Input | Source | Used in |
| :---- | :----- | :------ |
| Partner company name | `DESIGN.override.md` if declared, else ask | Report title byline |
| Partner service name | `DESIGN.override.md` if declared, else ask | Report title byline |
| Site name | Ask if not given | Throughout |
| Site currency | Site region | Labor cost avoided |

* Ask for anything unresolved in a single question. Use AskUserQuestion where available.
* Read the partner names from `DESIGN.override.md` when it declares them, so a
  repeat report doesn't re-ask.
* Check the site currency has a rate row in `MODEL.md`. **If it doesn't, stop and
  ask for a rate.** Never fall back to the default and never convert between
  currencies.
* Wait for the answers. Only then start the report.

## Output

Emit `report.md` first, then render it. Two steps, never one.

`report.md` is the artefact a partner edits — they change a sentence, re-render,
and nothing else in the document moves. Going straight to a PDF removes that.

* Prose in plain Markdown.
* Anything with a visual component or a chart in a fenced block: `bpr-metrics`,
  `bpr-impact`, `bpr-table`, `bpr-chart`. Carry data only — values, labels,
  ratings — never colours or sizes.
* Store only what can't be computed. Change, completion rate, ratings, ranks and
  totals derive at render so they can't disagree with their own columns.
* A malformed block fails loudly. Never render it unstyled.
* Write to `reports/<site-slug>-<YYYY-QN>/report.md`.

Read `SCHEMA.md` for the block fields, `DESIGN.md` for how each block presents,
and `MODEL.md` for the assumption values. Choose whatever rendering tools suit the environment, but honour the
output constraints in the DESIGN.md Do's and Don'ts — A4, vector charts and icons
where the format allows, no glyph-font icons, greyscale legible, and the
pagination rules.

## Report title

* [Site name] Quarterly Building Performance Review
  Prepared by: [Partner company name] - [Partner service name]. Powered by PEAK
* Reporting period: [last 3 months date range]
* Issue date: [issue date]

The "Powered by PEAK" line comes from the footer lockup in `DESIGN.override.md`
and may be empty for a white-label partner.

## Analytics overview

Date: as at issue date

Block: `bpr-metrics`

| Display metric | Reference |
| :---- | :---- |
| Building size | Use sqm or sqft per region |
| Equipment | All equipment, including equipment with no scored rule |
| Sensors | Total sensors |
| Rules | Total rules status running |

The snapshot's site row counts only equipment carrying a scored rule, so it will be
lower than this. Label both.

## Operational impact

Date: last 3 months vs last 12 month baseline (exclude current month)

Block: `bpr-impact`

| Rating | Metric label | Value | Subtitle |
| :---- | :---- | :---- | :---- |
| Per equipment health benchmark | [x.x]% equipment health maintained | Site equipment health score last 3 months | Up [x.x] pp vs [y.y]% over the last 12 months |
| Continuous | [x] automated equipment health checks ran 24/7 | Total executions last 3 months | Averaging [x] monthly checks across [y] scored rules |
| Modelled | [currency][x] labor cost avoided | Per the labor cost avoided model | [x] hours and [y.y] working days of inspection time |
| Per alert recovery benchmark | [x] faults resolved with [x]% verified recovery | Alerts with status closed on running rules, resolved in the last 3 months | Median time to resolve of [x] days |

**Recovery rate** is alerts resolved in the period with fault status recovered,
divided by all alerts resolved in the period. Filter to status closed.

**Never count an alert whose rule state is not running.** This applies to every
section that counts alerts. A stopped rule cannot record a recovery, so including
one reports rule housekeeping as unverified work.

**Median time to resolve** is the linked action ticket's creation to resolution.
Not the alert ticket, alerts persist across re-faults, so their age measures ticket
longevity, and the alert's last fault transition can post-date the resolution and
give a negative duration.

`MODEL.md` owns the labor cost formula, the labour rate, the priority
frequencies, and both rating ramps. Generate the priority table, the benchmark
tables and the footnote from it — never restate those numbers here.

## Equipment health snapshot

Date: last complete month vs last 3 months

Block: `bpr-table type=equipment-health`

| Column | Reference |
| :---- | :---- |
| Equipment type | Equipment types with at least one scored rule |
| Equipment | Total equipment count of that type with a scored rule |
| Rules | Total scored rules on that type |
| Last month | Equipment health score, last month by type \[x.x\]% |
| Last 3 months | Equipment health score, last 3 months by type \[x.x\]% |
| Chg | Last month minus last 3 months in pp \[x.x\] |

**Display:**

* Score as a bar on a 0-100 scale with the value beside it  
* Rating chip beside the score, per equipment health benchmark in `MODEL.md`
* Chg signed with a direction glyph. Green up, red down, muted when flat  
* Equipment and Rules as plain numerals. No bars.  
* Sort by biggest positive Chg signed then by biggest negative Chg signed  
* Close with a site row, separated from the sort  
* Display all equipment types, not a sample  
* Exclude equipment type BACER or Bacer (System). These are platform health checks  
* Color the rating, not the bar.

## Monthly equipment health

Date: last 6 months

Block: `bpr-chart`

Chart 1: Site equipment health score
Monthly line chart of equipment health score. Auto scale the Y axis — a 0-100
axis flattens the variation that matters at this range.

Chart 2: Site automated health checks
Monthly bar chart of total automated rule checks.

## Alerts raised vs resolved

Date: 6 months

Block: `bpr-chart type=grouped-bar`, grouped by month.

* **Raised**: actions created in the month. Count the alerts linked to each action, or 1 where an action has none, since work was still raised.
* **Resolved**: actions resolved in the month, counted the same way.
* **Filter**: count only linked alerts whose rule state is running. An action with no linked alert has no rule state and counts as 1.
* **Exclude**: actions marked Not Doing, and actions on equipment type BACER or
  Bacer (System), from both series. BACER is platform health, not building work.

**Notes**

* Raised means an alert ticket is triaged into an action ticket, not when the alert ticket was created. Detection is automatic, raising is a human triage decision.
* The leaderboard counts **actions** and is not rule-filtered — a technician's throughput shouldn't change because someone later stopped a rule.

## Assignee leaderboard

Date: last 6 months

Block: `bpr-table type=leaderboard`

| Column | Reference |
| :---- | :---- |
| Rank | Position by actions resolved |
| Assignee | Action ticket assignee full name |
| Company | Assignee company name |
| Resolved | Actions resolved in the period |
| Completion rate | Resolved / (resolved \+ currently open) \[x\]% |
| Open now | Actions currently open, as at issue date |

**Display:**

* Rank by resolved descending, tie-break on completion rate descending  
* Trophy glyph replaces the rank numeral at \#1. Nothing on \#2 or \#3  
* Completion rate as a bar on a 0-100 scale with the value beside it  
* Open now emphasised when non-zero, muted at zero  
* Resolved and Open now as plain numerals. NO bars  
* Close with a total row, separated from the rank  
* Include assignees with zero resolved but open actions. Exclude actions marked as Not Doing

## Key wins

Date: last 3 months

Highlight resolved or open actions, written for the facilities manager or building owner.

**Audience:**  
Written by the partner maintaining the site, delivered to the facilities manager, forwarded by them to the owner. Each win must evidence custodianship: the building is watched, faults are found and fixed, closures are verified rather than asserted. Write from the partner’s side, not the platform’s.

**Selection:**  
Read the comment history on each candidate. A win needs a physical or control change described by whoever made it. 

Exclude actions resolved by stopping, retuning or ignoring a rule, platform, integration or data mapping work, actions marked as not doing.

**Display:**

* Heading names the outcome and the equipment type and name.  
* Two to three sentences: what was wrong, what was changed, why it matters  
* Lead with the building outcome: comfort, reliability, energy, tenant experience  
* Rank by what the owner cares about. Critical plant over terminal units, permanent fixes over one-off resets  
* Link the action ticket with PEAK url for quick reference evidence  
* Where several tickets form one win link them all  
* Where win appears in the equipment health snapshot say so.