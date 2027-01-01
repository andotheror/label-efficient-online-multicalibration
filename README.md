# Online Multicalibration from Few Labels

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/online-multicalibration-from-few-labels.html) | [DOI](https://doi.org/10.5281/zenodo.25876510)

A deployed forecaster makes many predictions, but checking what actually happened is often expensive. We study online multicalibration against an adversary when the forecaster makes T predictions and may observe only B of the outcomes, which it selects itself. The error is measured on all rounds, including those that are never checked. We show that the optimal normalized L_p error is of order B^(−1/3) + T^(−1/p) for every p ≥ 1, up to logarithmic factors. For every fixed p the horizon can be removed from the number of labels completely. About ε^(−3) labels, up to a logarithm of 1/ε and the number of groups, give error ε for every horizon, however long. Which rounds are checked matters. If labels are requested at random with a constant rate, then the error is at least of order B^(−1/p), which is much worse for p > 3. No other schedule that is fixed in advance closes the gap. Every rule that decides without looking at the forecasts has error at least of order B^(−p/(4p−3)) for p > 3, with an exponent between 1/4 and 1/3. Our forecaster instead requests a label with a probability that is inversely proportional to the number of times the current forecast has been used. New forecasts are checked every time and established ones rarely. The lower bound holds for groups that may depend on the forecast. It uses an adversary that repeats a hidden outcome until the forecaster looks at it.

Keywords: multicalibration, online calibration, label-efficient learning, selective sampling, active querying, label budget, calibration monitoring, adversarial forecasting, partial feedback, Lp calibration error

[Programs](supplement.zip)

The [first release](main_old_2026-12-26.pdf) of December 26, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25666431)).
