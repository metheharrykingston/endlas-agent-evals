# EXP-12B · Learning stabilisation

**Cases.** Three development seeds in the diagnostic, with a 320-episode evaluation budget per seed and split. The full retry used a five-seed protocol.

**Scoring.** Score frozen decisions on recall, primitives and composition. Compare greedy accuracy, sampled success, and the expected correct-action probability where reported.

**Pass thresholds.** Diagnostic readiness requires at least 90%/80% source/target recall and primitive accuracy, at least 70% sampled primitive success, and at least 75% source two-step composition. The minimum seed scores are 75% for primitives and 60% for composition.

**Result and scope.** The T1 diagnostic reached 91.67% primitive accuracy on both splits and 87.5% source composition. The changes in the nested ablations depend on earlier settings. Full reporting stopped with a missing gate field, so the full retry is incomplete.

[Diagnostic gates](../experiments/exp-12b/diagnose/report.md) · [Full retry](../experiments/exp-12b/full-retry/report.md)
