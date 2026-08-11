---
version: 1
name: BPR Model Defaults
description: >
  Assumption defaults for the modelled figures in the quarterly BPR report.
  Don't edit this file — put partner changes in MODEL.override.md.
currency:
  # Selected by the site's region. No FX conversion — see Rates.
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
# Locked — not partner-overridable. See Benchmarks.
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

**Limitations, to state rather than hide:**

- A rule scored for part of the window prorates across all of it, slightly
  overstating. Acceptable at quarterly granularity.
- Values inspection time avoided only — not time to fix, avoided callouts, or
  avoided damage. Those are separate models.
- Assumes the inspection would have happened at that frequency. Generous for P1
  daily, which is why 0.5 mins per check is set low.

## Rates

**Per-currency defaults, not FX conversions.** Labour markets don't track exchange
rates — AUD 150 converted to GBP reads as too low to a UK facilities manager. Each
rate is a locally defensible charge-out figure, held stable, so no lookup and no
drift between two renders of the same quarter.

If the site's currency has no row, **stop and ask.** Never fall back to the
default, never convert.

## Benchmarks

**Locked, unlike the rates.** A partner who can move the Excellent threshold can
flatter their own performance, and cross-partner comparability goes with it.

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
