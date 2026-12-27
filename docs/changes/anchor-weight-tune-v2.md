# Anchor weight and QP cap raise

Tune the execution layer dials for more anchor weight and a wider QP cap.

## Changes

- ANCHOR_W: 0.35 → 0.67 (more weight on the weekly cross-sectional anchor)
- QP_CAP: 1.0 → 1.45 (wider QP cap, lets drift sleeve use more gross)
- COST_MULT: 0.11 → 0.10 (slightly lower cost multiplier)
- Added MOM_SHORT_WIN = 72, MOM_SHORT_W = 0.15 (shorter momentum window)

## Backtest (32 public samples)

| Metric | Head | Candidate | Delta |
|--------|------|-----------|-------|
| Sharpe | 6.70 | 6.90 | +0.20 |
| Gross | 0.547 | 0.561 | +0.014 |
| Invested | 99.4% | 99.4% | — |
| Turnover/h | 0.0030 | 0.0030 | — |
| Cost/path | 0.0064 | 0.0065 | — |

## Verdict

- Floors: pass (gross ≥ 0.5, invested ≥ 50%)
- Costs: pass (Δ̂ at 2x = 0.201, turnover 1.021x)
- Improvement: +0.20 Sharpe (margin required: 0.335)

Co-authored-by: SeinDrop Agent <agent@sein.bid>
