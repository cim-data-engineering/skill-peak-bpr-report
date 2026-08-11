---
version: 1
name: BPR Model Defaults
description: >
  Assumption defaults for the modelled figures in the quarterly BPR report.
  Don't edit this file — put partner changes in MODEL.override.md.
currency:
  # Per-currency defaults selected by the site's region. Never FX-converted:
  # labour markets don't track exchange rates. No row for the site's currency
  # means stop and ask, never fall back to the default.
  default: AUD
  rates:
    AUD: { symbol: "$", code: AUD, labourRatePerHour: 150 }
    USD: { symbol: "$", code: USD, labourRatePerHour: 110 }
    GBP: { symbol: "£", code: GBP, labourRatePerHour: 80 }
    EUR: { symbol: "€", code: EUR, labourRatePerHour: 90 }
# Inspection each rule priority replaces. Inputs only — derived figures are computed.
priorities:
  P1:   { annualChecks: 365, minsPerCheck: 0.5, frequency: daily }
  P2:   { annualChecks: 52,  minsPerCheck: 1.0, frequency: weekly }
  P3:   { annualChecks: 12,  minsPerCheck: 1.0, frequency: monthly }
  P4-5: { annualChecks: 4,   minsPerCheck: 1.0, frequency: quarterly }
# Locked — not partner-overridable, so thresholds stay comparable across partners.
benchmarks:
  equipmentHealth:
    - { rating: Excellent, min: 99 }
    - { rating: Good,      min: 97 }
    - { rating: Average,   min: 90 }
    - { rating: Poor,      min: null }
  alertRecovery:
    - { rating: Excellent, min: 99 }
    - { rating: Good,      min: 95 }
    - { rating: Average,   min: 90 }
    - { rating: Poor,      min: null }
---

## Labour cost avoided

Each rule replaces a manual inspection at a frequency set by its priority. The
model prorates that annual effort over the window and values it at the site's rate.

```
labourCostAvoided = Σ over priorities (
  uniqueRulesScored[p]
  × annualChecks[p] × minsPerCheck[p]      # annual mins saved per rule
  × (daysInWindow / 365)                   # prorate to the window
  × labourRatePerHour / 60                 # value per minute
)
```

`annualMinsSavedPerRule` and `annualCostSavedPerRule` are **computed, never
stored** — a stored figure silently disagrees with the arithmetic the moment a rate
changes. At the AUD default: P1 = 182.5 mins = $456.25/yr, then $130.00, $30.00,
$10.00.

## Footnote

Generated from this file, so it can't contradict the arithmetic:

> Each rule replaces a manual inspection at a set frequency by priority:
> `{P1.frequency}` at `{P1.minsPerCheck}` mins per check, `{P2.frequency}`,
> `{P3.frequency}`, `{P4-5.frequency}`, all at `{P2.minsPerCheck}` min. Savings
> prorate that annual effort over the period, valued at
> `{currency.symbol}{labourRatePerHour}/hr`.

Same for the priority table and both benchmark tables.

## What a partner may override

| Key | Notes |
| :-- | :---- |
| `currency.rates.<CODE>.labourRatePerHour` | Their charge-out rate |
| `currency.rates.<CODE>` | A new currency row, all fields required |
| `priorities.<P>.annualChecks` | Frequency they actually run |
| `priorities.<P>.minsPerCheck` | Time that check takes them |

Locked: `benchmarks` and the formula. Any other key is rejected at build time.

Whatever a partner sets is what the footnote discloses — the model is an argument
made in public.
