# Online Multicalibration from Few Labels

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/online-multicalibration-from-few-labels.html) | [DOI](https://doi.org/10.5281/zenodo.25666431)

How many outcomes must be checked to keep online forecasts multicalibrated on all rounds, including the unchecked ones?

A forecaster makes T predictions against an adaptive adversary and may observe at most B outcomes of its choice. We show that the optimal normalized Lp multicalibration error is B^(-1/3) + T^(-1/p) for every p at least 1, up to logarithmic factors, when groups may depend on the forecast. About ε^(-3) labels therefore give error ε, up to a factor log² T. Which rounds are checked matters. Requesting labels at a constant random rate forces error at least of order B^(-1/p), which is much worse for p > 3. The optimal forecaster requests a label with probability inversely proportional to how often the current forecast value has been used, so new forecasts are always checked and established ones rarely. For vector outcomes in fixed dimension d we prove the upper bound B^(-1/(d+2)) + T^(-1/p).

Keywords: multicalibration, online calibration, label-efficient learning, selective sampling, label budget, calibration monitoring, adversarial forecasting
