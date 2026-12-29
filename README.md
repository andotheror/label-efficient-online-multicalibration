# Online Multicalibration from Few Labels

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/online-multicalibration-from-few-labels.html) | [DOI](https://doi.org/10.5281/zenodo.25735932)

How many outcomes must be checked to keep online forecasts multicalibrated on all rounds, including the unchecked ones?

A forecaster makes T predictions against an adaptive adversary and may observe at most B outcomes of its choice. The paper shows that the optimal normalized L_p multicalibration error is B^(−1/3) + T^(−1/p) for every p ≥ 1, up to logarithmic factors, when groups may depend on the forecast. For every fixed p, a number of labels of order ε^(−3) log(1/ε) gives error of order ε for every horizon T. Which rounds are checked matters. Labels requested at a constant random rate give an error at least of order B^(−1/p), which is much worse for p > 3.

Keywords: multicalibration, online calibration, label-efficient learning, selective sampling, label budget, calibration monitoring, adversarial forecasting

The [first release](main_old_2026-12-26.pdf) of December 26, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25666431)).
