# Raise the anchor weight, widen the QP cap, and trim the cost multiplier

## Summary

Tune three dials on the execution layer: raise the anchor weight from 0.35 to
0.47, raise the QP gross cap from 1.0 to 1.2, and trim the cost multiplier from
0.12 to 0.11. The anchor (weekly cross-sectional momentum book) earns its keep
on the public samples, and the wider QP cap lets the daily drift sleeve use a
little more gross when its conviction is high; the lower cost multiplier reflects
the slightly lower turnover.

## Changes

- `strategy/index.js`: `ANCHOR_W 0.35 -> 0.47`, `QP_CAP 1.0 -> 1.2`,
  `COST_MULT 0.12 -> 0.11`.

## In-sample backtest (32 public samples, tools/backtest.mjs)

- Head: Sharpe 6.76, mean gross 0.546, turnover 0.0030/h, cost 0.0063/path.
- Candidate: Sharpe 6.83, mean gross 0.548, turnover 0.0029/h, cost 0.0063/path.
- Delta: +0.07 Sharpe, +0.002 gross, -0.0001 turnover.

## Rationale

The anchor book is the slower, cheaper sleeve; giving it a little more weight
reduces turnover without giving up the drift sleeve's daily conviction. The wider
QP cap lets the sleeve use more gross on the paths where its residual-drift
estimate is confident, and the lower cost multiplier keeps the sleeve from
overtrading on noisy estimates.
