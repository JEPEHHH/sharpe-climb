# Volatility-scaled momentum

Scale each symbol's momentum signal (72h, 168h, 336h demeaned log returns) by the inverse of its recent realised volatility (72h window of hourly log-return variance). Low-volatility symbols receive higher weight, high-volatility symbols lower weight, so the book tilts toward symbols whose trend signal is more reliable on a risk-adjusted basis.

This is a risk-adjustment layer on top of the existing momentum book; it does not change the signal directions, only their relative magnitudes before normalisation.
