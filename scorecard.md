# Endlas evaluation scorecard · v1.0

This snapshot covers the main public runs through 21 December 2026. The version or run ID identifies the protocol, configuration, or model where that information was recorded. Configuration hashes below are prefixes of the full hashes in the linked reports. Sample sizes refer to the stated phase of each run.

An asterisk marks the date on the archived artifact. Where the record gives neither a run date nor a dated output we can tie to the result, the date is listed as unrecorded.

| Evaluation | Run date | Version or run ID | Sample | Baseline or control | Result |
| --- | --- | --- | --- | --- | --- |
| [EXP-01 locked pilot](experiments/exp-01/README.md) | 2026-12-12* | `EXP01-v1.0` | 80 locked cases, 260 runtime attempts | Direct rules and two simulated LLM agents | 85.8% verified success, **6/9 gates** |
| [EXP-01B locked pilot](experiments/exp-01b/README.md) | 2026-12-13* | Protocol v1.0 | 30 worlds, 90 cases per condition | Random probing, matched direct updater, lookup | **Pilot gates passed**, 90/90 with active probes |
| [EXP-08 reference CPU](experiments/exp-08/reference/report.md) | 2026-12-15* | EXP-08 v1.0.0, full reference | 1,000 navigation episodes, 100 recall trials | Random, Q-learning, shortest-path oracle | **Partial**, 81.9% navigation, sparse throughput below target |
| [EXP-08 workstation CPU](experiments/exp-08/workstation/report.md) | 2026-12-15* | EXP-08 v1.0.0, full workstation | 1,000 navigation episodes, 100 recall trials | Random, Q-learning, shortest-path oracle | **Partial**, 0.69 ms p95 decision latency, sparse throughput below target |
| [EXP-09 full](experiments/exp-09/full/report.md) | 2026-12-16 | `56bf71f9` | 5 seeds, 1,000 frozen episodes per task | Random, task specialists, training from scratch | **Fail**, 69.9% navigation, 80.7% pattern, 59.0% recall |
| [EXP-10 diagnostic](experiments/exp-10/diagnose/report.md) | 2026-12-17* | `5f38877f` | 3 seeds, 200 episodes per seed and split per candidate | Legacy memory, no recurrence, trace and reward variants | **Diagnostic fail**, best target recall 27.0% |
| [EXP-11 full](experiments/exp-11/full/report.md) | 2026-12-17* | `0642028a` | 5 seeds, 320 A2 episodes per seed and split | Primitive checks and seen/unseen pair controls | **Fail**, 65.0% source and 63.75% target on A2 |
| [EXP-12 diagnostic](experiments/exp-12/diagnose/report.md) | 2026-12-17* | `2c0db859` | 3 seeds, 320-episode evaluation budget per seed and split | T1 and T2 operator arms | **Diagnostic fail**, 42.19% source composition on T1 |
| [EXP-12B diagnostic](experiments/exp-12b/diagnose/report.md) | 2026-12-17* | `81d52de1` | 3 seeds, 320-episode evaluation budget per seed and split | Nested ablations and T1/T2 operator arms | **Diagnostic ready**, 87.5% source composition on T1 |
| [EXP-12B full retry](experiments/exp-12b/full-retry/report.md) | 2026-12-17* | `525ad559` | 5 seeds in the full protocol | Ablation and operator controls | **Incomplete**, gate report stopped |
| [EXP-18 exploration](experiments/exp-18/report.md) | 2026-09-13* | EXP-18, version unrecorded | 16 seeds, 180 experiments per seed and strategy | Random, disagreement, noise avoidance, noise oracle | **Comparative result**, mean MSE 0.1626 for decomposed uncertainty |
| [Master workflow crash recovery](evaluations/master-workflow/README.md) | 2026-12-21 | Sandbox crash-resume profile | 1 workflow, 21 modules, 308 tasks | Expected checkpoint recovery and complete task record | **Pass**, 21/21 modules and 308/308 tasks completed after restart |
| [ERPNext first action](evaluations/erpnext/README.md) | 2026-12-09* | Qwen3.5-4B Q8_0 with retrieval | 10 original cases and 25 expanded cases, reported separately | Expected first action for each case | **Baseline result**, 7/10 original and 18/25 expanded |
| [Planner diagnostic](evaluations/planner/README.md) | Unrecorded | Qwen3.5-4B base and fine-tuned variant | 6 prompts per configuration | Base checkpoint | **Diagnostic**, all 12 outputs reached the token cap |

For a future run, add a row with its own date, protocol identifier, and denominator. Keep the earlier row so readers can see which protocol and sample produced each result.

[Scoring details by evaluation](eval-cards/README.md) · [Archived correctness and smoke tests](test-results.md)
