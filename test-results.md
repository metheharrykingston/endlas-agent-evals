# Endlas test results

These checks cover specific harness behavior, deterministic replay, and software correctness. Experiment verdicts and performance gates are linked separately for each run.

| Suite | Source run | Result |
| --- | --- | --- |
| [EXP-01 smoke](experiments/exp-01/smoke-results.json) | Archived | Event-driven runtime 10/10, direct dispatch 8/10, simulated LLM 10/10. |
| [EXP-01B evaluator self-checks](experiments/exp-01b/README.md) | Archived | Scorer detected a wrong expected value and unrelated state changes. A hard-coded mapping failed in 9/10 shuffled development worlds, and fixed-seed replay matched. |
| [EXP-08 correctness](experiments/exp-08/README.md) | Rechecked 21 December 2026 | Native CTest 1/1 and Python pytest 27/27. |
| [EXP-09 correctness](experiments/exp-09/full/report.md) | Archived full and smoke | Python pytest 58/58 in each run. Deterministic replay and checkpoint restoration passed. |
| [EXP-10 correctness](experiments/exp-10/README.md) | Archived smoke, diagnostic, and full attempt | Native CTest 1/1 and Python pytest 60/60 in each run. |
| [EXP-11 correctness](experiments/exp-11/README.md) | Archived smoke, diagnostic, and full | Native CTest 1/1 and Python pytest 64/64 in each run. |
| [EXP-12 correctness](experiments/exp-12/README.md) | Archived smoke and diagnostic | Native CTest 1/1 and Python pytest 68/68 in each run. |
| [EXP-12B correctness](experiments/exp-12b/README.md) | Archived smoke, diagnostic, full attempt, and full retry | Native CTest 1/1 and Python pytest 73/73 in each run. |
| [Master workflow crash recovery](evaluations/master-workflow/README.md) | Rechecked 21 December 2026 | 21/21 modules and 308/308 tasks completed after checkpoint restart in the local sandbox. |
| [ERPNext mock holdout](evaluations/erpnext/results.json) | Archived | 13/13 fixture cases passed. |

The EXP-09 through EXP-12B software suites come from successive versions of the same experiment package, so their test counts overlap.
