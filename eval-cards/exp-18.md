# EXP-18 · Uncertainty decomposition

**Cases.** 16 independent seeds and 180 self-generated experiments per strategy and seed. Five strategies selected continuous two-dimensional actions.

**Scoring.** Compare final mean squared prediction error, area under the error curve, variance correlation, and grid coverage. Paired bootstrap intervals compare strategies by seed.

**Pass threshold.** The experiment used a comparative analysis without a pass/fail cutoff.

**Result and scope.** Decomposed uncertainty had the lowest observed final mean squared error, 0.1626 versus 0.1648 for random exploration. Paired 95% intervals against random, disagreement-only, and noise avoidance included zero. The comparison covers the simulated environment and exploration budget used here.

[Report, intervals, and per-seed results](../experiments/exp-18/report.md)
