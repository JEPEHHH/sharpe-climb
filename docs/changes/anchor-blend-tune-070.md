# Anchor Blend and Challenger Tuning 070

## Summary

Raises anchor weight and retunes the challenger sleeve to improve Sharpe ratio.

## Changes

### strategy/index.js
- ANCHOR_W: 0.35 → 0.75 (more weight on anchor book)
- PRIM_MOM: 0.06 → 0.12 (more primary momentum)
- MOM_SHORT_W: 0.25 → 0.15 (less short momentum weight)
- QP_CAP: 1.0 → 1.45 (higher QP capacity)
- ANCHOR_GAMMA: 12.2 → 14.0 (higher anchor risk aversion)
- COST_MULT: 0.11 → 0.10 (lower cost multiplier)

### strategy/challenger.js
- ANC_LAMBDA: 2.0 → 2.2 (higher anchor lambda)
- CHAL_GAMMA: 3.5 → 4.0 (higher challenger gamma)

### strategy/joint-book.js
- AVERSION: 38 → 40 (higher risk aversion)
- REFERENCE: 55 → 58 (higher reference weight)

### strategy/execution.js
- FEE_MULT: 1.0 → 1.25 (higher fee multiplier)

## Expected Effect

- Sharpe improvement on public samples: +0.061 (6.9217 → 6.9826)
- More conservative trading with higher anchor blend
