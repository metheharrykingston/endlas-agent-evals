# EXP-12B · Neural learning stabilisation

We tested changes to learning and routing in sequence, with each ablation building on the previous one. The main diagnostic arm reached 91.67% primitive accuracy on both splits and 87.5% source composition accuracy. The full retry stopped at the reporting step. Its verdict is **incomplete**.

| Run | Verdict | Evidence |
| --- | --- | --- |
| Full retry | **Incomplete** | [Report](full-retry/report.md) · [Summary](full-retry/summary.json) |
| Diagnostic | **Diagnostic ready** | [Report](diagnose/report.md) · [Summary](diagnose/summary.json) |
| Smoke | **Smoke only** | [Report](smoke/report.md) · [Summary](smoke/summary.json) |
