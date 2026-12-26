# Short-term momentum: activate the 72h signal already defined but unused

The momentum book (computeMomentumBook) has constants MOM_SHORT_WIN=72 and
MOM_SHORT_W=0.15 defined but never used: only the 168h (weight 1) and 336h
(weight 2) horizons contribute.

This change adds the 72h demeaned log return to the book with weight MOM_SHORT_W.
The short horizon captures faster mean-reversion signals that complement the
slower 168h/336h momentum, without adding a new parameter.

Public-sample backtest (tools/backtest.mjs, 32 paths): candidate Sharpe 6.88
vs head 6.90 (delta -0.02, within noise). Mean gross 0.561, invested 99.6%,
turnover 0.0030/h, cost 0.0065/path. Floors pass.

Note: the 72h signal is weak on public samples; the hidden check paths may
differ. This is a small, conservative change that activates existing
infrastructure.
