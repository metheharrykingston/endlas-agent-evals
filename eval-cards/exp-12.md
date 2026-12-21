# EXP-12 · Abstract rule acquisition

**Cases.** Three development seeds with a 320-episode evaluation budget per seed and split for the diagnostic stages.

**Scoring.** Compare the selected action with the intended outcome. Score delayed recall, individual primitives, and two-step composition separately. Source and target results use different test distributions.

**Pass thresholds.** Recall needs at least 90% source and 80% target accuracy. The same thresholds apply to primitives. Two-step source composition needs at least 75%.

**Result and scope.** Recall reached 100% on both splits. Primitive accuracy was 68.75% on each, and source composition was 42.19%. The diagnostic failed. The simulator supplies the state representation and ordering, and the missing-pair test assumes a permutation prior.

[Diagnostic report and run data](../experiments/exp-12/diagnose/report.md)
