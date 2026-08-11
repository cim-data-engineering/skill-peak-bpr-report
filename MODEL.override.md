---
version: 1
name: Model Override
description: >
  Partner assumption override. Layers on MODEL.md — only the keys below are read,
  everything else is inherited. Uncomment what you need, delete the rest.
# currency:
#   rates:
#     GBP: { symbol: "£", code: GBP, labourRatePerHour: 95 }
# priorities:
#   P2: { annualChecks: 26, minsPerCheck: 1.5, frequency: fortnightly }
---

## Nothing overridden

CIM runs the MODEL.md defaults, so every key is commented out. An all-commented
frontmatter parses to empty — treat that as no overrides, not an error.

## Worked example

A UK partner at £95/hr who inspects P2 fortnightly, 90 seconds per check:

```yaml
currency:
  rates:
    GBP: { symbol: "£", code: GBP, labourRatePerHour: 95 }
priorities:
  P2: { annualChecks: 26, minsPerCheck: 1.5, frequency: fortnightly }
```

Every derived figure recomputes from that. Note the two P2 changes partly offset:
halving the frequency and adding 50% per check nets 39 annual mins against the
default 52.

## Rules

- Do set `frequency` alongside `annualChecks` — the footnote quotes it in words,
  and a mismatch means claiming "weekly" over a fortnightly number.
- Do include `symbol`, `code` and `labourRatePerHour` when adding a currency.
- Don't override `benchmarks` — thresholds stay comparable across partners.
- Don't edit `MODEL.md`; a skill update overwrites it. This file survives.
- Don't set a rate you wouldn't defend to the building owner. It appears in the
  footnote.
