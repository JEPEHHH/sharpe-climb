# Spread persistence and trend-block tuning

The head's spread signal (the JITOSOL–SOL pair hedge in `drift.js`) decays at
`SP_DECAY = 0.994` per scored hour, an e-folding of about 167 scored hours. The
synthetic paths are 504 scored hours long, so the spread regressor still carries
roughly e^{−504/167} ≈ 5% of its initial value at the end of a path — slow
enough that a stale spread estimate can persist into hours where the true spread
has moved. This change shortens that e-folding to about 92 scored hours
(`SP_DECAY = 0.989`), so the regressor tracks the live spread more closely,
especially in the later scored hours where the head's pair hedge is weakest.

The trend-level block size (`BLOCK = 6` in `trend-level.js`) reads non-stress
hours in blocks of 6 before updating the market-level estimate. On the public
samples the forward pass over 6-hour blocks under-weights the evidence from
short trending stretches. This change widens the block to 8 hours, so each
block carries more hours of width evidence and the level estimate is less noisy;
the backward pass is unchanged.

No other file is touched. The execution layer, the optimizer, and the posterior
estimator are unmodified.
