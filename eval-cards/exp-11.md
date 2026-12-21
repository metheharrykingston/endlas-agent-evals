# EXP-11 · Compositional neural reasoning

**Cases.** Five seeds in the full run. The A2 composition evaluations used 320 episodes per seed per split.

**Scoring.** Frozen action accuracy measures whether the selected action agrees with the expected action. The report breaks out primitive actions, compositions, and seen and unseen pairs on source and target cases.

**Pass thresholds.** A2 needs at least 85% source and 75% target accuracy, with seed floors of 70% and 60%. Complementary unseen pairs need at least 70% on source and 60% on target.

**Result and scope.** A2 reached 65.0% source and 63.75% target accuracy. The complementary unseen-pair score was 0% on both splits, so the full run failed. These are controlled cue and rule tasks. Supervised probes used separate weights.

[Full report and all gates](../experiments/exp-11/full/report.md)
