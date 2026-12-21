# EXP-08 · Autonomous neural decision-making

We trained a spiking neural engine to navigate a simulated grid, then froze the weights and ran 1,000 held-out episodes across five seeds. It solved 81.9% (95% CI 79.4–84.2%). Random actions got 46.0%, tabular Q-learning with the same budget got 53.8%, and the shortest-path oracle got 100%. On the masked-cue memory test, the engine got 90/100.

Both CPU runs came back **PARTIAL**. The held-out success and latency gates passed, but neither machine reached the 2× sparse-throughput goal. Decision latency at p95 was 1.11 ms on the reference host and 0.69 ms on the workstation.

| Profile | Report | Results |
| --- | --- | --- |
| Reference CPU | [Report and charts](reference/report.md) | [Summary](reference/summary.json) |
| Workstation CPU | [Report and charts](workstation/report.md) | [Summary](workstation/summary.json) · [Held-out scores](workstation/eval.json) · [Baselines](workstation/baselines.json) · [Associative memory](workstation/assoc.json) · [Scaling and latency](workstation/benchmark.json) |
