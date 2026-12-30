# Parameter tuning: risk model and momentum blend

## Summary
Tuned the joint-book risk model, challenger gamma, and momentum blend parameters to improve risk-adjusted returns.

## Changes (relative to head f83ba547)

### strategy/index.js
- `ANCHOR_W`: 0.35 → 0.58
- `MOM_DAMP`: 0.55 → 0.80
- `PRIM_MOM`: 0.06 → 0.18
- `INIT_L2`: 2.4 → 2.0
- `QP_CAP`: 1.0 → 1.2

### strategy/joint-book.js
- `AVERSION`: 38 → 42
- `REFERENCE`: 55 → 70

### strategy/challenger.js
- `CHAL_GAMMA`: 3.5 → 5.0

## Rationale
Higher anchor weight improves persistence; faster momentum decay reduces churn; higher primary momentum captures more alpha; lower L2 and higher QP capacity allow more aggressive optimization. Higher risk aversion with stronger reference pull keeps portfolio closer to reference. Higher challenger gamma lets active sleeve respond more decisively to alpha signals.

## In-sample result (32 public paths, not predictive)
- Sharpe: 6.70 → 6.87 (+0.17)
- Mean gross: 0.547 → 0.540
- Turnover: 0.0030/h → 0.0029/h
- Floors: pass
