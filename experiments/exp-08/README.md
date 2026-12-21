# EXP-08 · Autonomous neural decision-making

A spiking neural engine learned a policy in a simulated grid world. Frozen evaluation over five seeds measured 81.9% success across 1,000 held-out episodes (95% CI 79.4–84.2%), compared with 46.0% for uniform random, 53.8% for matched-budget tabular Q-learning, and a 100% shortest-path oracle. The masked-cue associative-memory probe scored 90/100.

Both archived hardware profiles reported **PARTIAL**. Held-out success and latency gates passed. The 2× sparse-throughput target failed on both profiles, with measured p95 decision latency of 1.11 ms on the reference host and 0.69 ms on the workstation.

| Profile | Report | Results |
| --- | --- | --- |
| Reference CPU | [Report and charts](reference/report.md) | [Summary](reference/summary.json) |
| Workstation CPU | [Report and charts](workstation/report.md) | [Summary](workstation/summary.json) · [Held-out scores](workstation/eval.json) · [Baselines](workstation/baselines.json) · [Associative memory](workstation/assoc.json) · [Scaling and latency](workstation/benchmark.json) |
