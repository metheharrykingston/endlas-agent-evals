# EXP-09 · Multi-task transfer and adaptation

**Cases.** Five seeds and 200 frozen-evaluation episodes per seed per task family. That gives 1,000 episodes each for navigation, pattern classification, and recall, plus separate transfer and adaptation runs.

**Scoring.** Report success for each family. Transfer compares normalized learning-curve area for inherited and scratch training. Adaptation compares final target success with zero-shot success. Retention measures the loss on original tasks after adaptation.

**Pass thresholds.** Mean success must reach 80% navigation, 85% pattern, and 80% recall, with at least 70% on each seed. Cross-task transfer requires a mean area gain of 0.05. Adaptation requires at least 70% final success and a 10 percentage point gain unless zero-shot success is already at least 85%. The largest retention loss may be at most 10 points.

**Result and scope.** The full run failed. Variant transfer passed, while all three main task gates, cross-task transfer, adaptation, and post-adaptation retention failed. The comparisons cover these three task families and five seeds.

[Full report and transfer curves](../experiments/exp-09/full/report.md) · [Failure analysis](../failure-analysis.md#exp-09-transfer-adaptation-and-retention)
