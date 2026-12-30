# Momentum parameter tuning: faster rebalance, tighter damping, more momentum weight

## What changed

Three constants in `strategy/index.js` only:

- `MOM_REB_MS`: 168h → 120h — momentum book rebalanced every 120 hours instead of weekly.
- `MOM_DAMP`: 0.55 → 0.45 — dampened momentum adapts faster to new readings.
- `ANCHOR_MOM`: 0.20 → 0.30 — momentum book carries more weight in the anchor sleeve.

No new files, no new imports, no logic changes. All other modules unchanged.

## Why

The head's primary momentum sleeve rebases weekly (168h) and damps slowly (0.55),
so the book takes a long time to reflect a regime shift. Shortening the rebalance
interval and loosening the damping lets the momentum book track recent cross-
sectional drift more closely; increasing `ANCHOR_MOM` gives that faster book more
weight in the blended anchor sleeve.

## In-sample backtest (tools/backtest.mjs, 32 public paths)

| Metric        | Head    | Candidate | Delta   |
|---------------|---------|-----------|---------|
| Sharpe        | 6.7001  | 6.7363    | +0.0362 |
| Mean gross    | 0.5466  | 0.5443    | −0.0023 |
| Invested share| 0.9942  | 0.9942    | 0.0000  |
| Turnover      | 0.00297 | 0.00298   | +0.00001|
| Deterministic  | true    | true      | —       |

Floors: mean gross ≥ 0.5 (0.5443) and invested ≥ 50% (99.42%) — pass.
