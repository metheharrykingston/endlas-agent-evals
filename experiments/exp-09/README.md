# EXP-09 · Multi-task transfer and adaptation

The evaluation compared a single neural engine across navigation, pattern classification, and delayed recall against task specialists and training-from-scratch controls.

| Run | Verdict | Evidence |
| --- | --- | --- |
| Full, five seeds | **Fail** | [Report](full/report.md) · [Summary](full/summary.json) · [Transfer curves](full/transfer_curves.csv) |
| Smoke, one seed | **Smoke only** | [Report](smoke/report.md) · [Summary](smoke/summary.json) · [Transfer curves](smoke/transfer_curves.csv) |

The full run passed correctness, deterministic replay, checkpoint restoration, and latency gates. It missed all three aggregate competency gates. Transfer to variants passed, while mean cross-task transfer was −1.9 percentage points and the worst post-adaptation retention drop was 44 points.
