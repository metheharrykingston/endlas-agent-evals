# EXP-18 · Uncertainty decomposition

We compared five exploration strategies over 16 independent seeds, with 180 self-generated experiments per strategy.

| Strategy | Final mean MSE ↓ | Error AUC ↓ | Variance correlation ↑ | Grid coverage ↑ |
|---|---:|---:|---:|---:|
| Random | 0.1648 | 0.1923 | 0.195 | 0.858 |
| Disagreement only | 0.1644 | 0.1921 | 0.245 | 1.000 |
| Noise avoidance | 0.1653 | 0.1931 | 0.280 | 1.000 |
| **Decomposed uncertainty** | **0.1626** | **0.1909** | **0.269** | **1.000** |
| Oracle-noise control | 0.1687 | 0.1952 | -0.518 | 1.000 |

### Paired bootstrap comparisons
Each difference subtracts the comparison score from the decomposed strategy’s score. For mean prediction error, a negative difference favors the decomposed strategy.

- vs random mean MSE: **-0.0022**, 95% CI [-0.0046, 0.0003]
- vs disagreement-only mean MSE: **-0.0018**, 95% CI [-0.0044, 0.0008]
- vs noise-avoidance mean MSE: **-0.0027**, 95% CI [-0.0059, 0.0003]
- vs random variance MSE: **0.0003**, 95% CI [-0.0005, 0.0010]
- vs oracle mean MSE: **-0.0061**, 95% CI [-0.0096, -0.0025]

The run compared strategies without a pass/fail cutoff.

## Method

The strategies choose continuous two-dimensional actions. The decomposed version tracks three things separately: how much its predictors disagree, how noisy the environment seems, and how much of the action space it has sampled. The oracle control gets the true noise values and still has to learn the mean from observations.

The decomposed strategy finished with the lowest mean MSE. The gap was small. The paired 95% intervals against random, disagreement-only, and noise avoidance all include zero.

[Per-seed results](all_runs.csv) · [Aggregate metrics](metrics.json)

![Mean prediction error over the experiment](01_mean_learning.png)

![Final mean prediction error by strategy](02_final_mean_error.png)

![Variance learning by strategy](03_variance_learning.png)
