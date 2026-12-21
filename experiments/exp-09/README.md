# EXP-09 · Multi-task transfer and adaptation

Could one neural engine handle navigation, pattern classification, and delayed recall? We ran the shared model alongside single-task specialists and controls trained from scratch.

| Run | Verdict | Evidence |
| --- | --- | --- |
| Full, five seeds | **Fail** | [Report](full/report.md) · [Summary](full/summary.json) · [Transfer curves](full/transfer_curves.csv) |
| Smoke, one seed | **Smoke only** | [Report](smoke/report.md) · [Summary](smoke/summary.json) · [Transfer curves](smoke/transfer_curves.csv) |

Correctness, replay, checkpoint restoration, and latency all passed. The model still missed the main score on each task family. Transfer to task variants passed. Across task families, mean transfer was −1.9 percentage points, and the worst retention drop after adaptation was 44 points.
