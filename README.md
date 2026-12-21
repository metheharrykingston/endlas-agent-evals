# Endlas Agent Evaluations

Public archive of Endlas experiment reports, evaluation results, and test outcomes. Reports record the evaluation protocol, baselines, and limitations where available. Published artifacts include aggregate metrics, selected result tables, and figures.

## Research experiments

| Experiment | Evidence | Main result |
| --- | --- | --- |
| [EXP-01 · Event-driven cognitive runtime](experiments/exp-01/README.md) | Locked pilot | 223/260 verified successes (85.8%) for the event-driven runtime. Six of nine gates passed. Both LLM baselines were simulated. |
| [EXP-01B · Learning meaning from action](experiments/exp-01b/README.md) | Locked pilot | Active probing solved 90/90 cases with 33.3% fewer median probes than random. A matched direct updater also solved 90/90. |
| [EXP-08 · Autonomous neural decision-making](experiments/exp-08/README.md) | Held-out evaluation and CPU benchmark · **Partial** | 81.9% success over 1,000 held-out episodes and 90% masked-cue recall. The 2× sparse-throughput gate failed. |
| [EXP-09 · Multi-task transfer and adaptation](experiments/exp-09/README.md) | Five-seed full run · **Fail** | Navigation 69.9%, pattern 80.7%, recall 59.0%. Variant transfer passed, while cross-task transfer and adaptation failed their gates. |
| [EXP-10 · Self-organising neural architecture](experiments/exp-10/README.md) | **Diagnostic fail** | Best delayed-recall candidate reached 33.5% source and 27.0% target accuracy. A full attempt stopped before evaluation. |
| [EXP-11 · Compositional neural reasoning](experiments/exp-11/README.md) | Full run · **Fail** | Compositional accuracy missed source and target gates (65.0% and 63.75%). The complementary unseen-pair score was 0% in both splits. |
| [EXP-12 · Abstract rule acquisition](experiments/exp-12/README.md) | **Diagnostic fail** | Recall gates passed at 100%. Primitive and source composition gates failed. |
| [EXP-12B · Neural learning stabilisation](experiments/exp-12b/README.md) | **Diagnostic ready** · full retry **incomplete** | Diagnostic gates passed, including 87.5% source composition. Full-run reporting stopped before a final verdict. |
| [EXP-18 · Uncertainty decomposition](experiments/exp-18/report.md) | 16-seed simulation | Lowest observed mean prediction error. Paired intervals against random, disagreement-only, and noise avoidance included zero. |

## Agent evaluations and tests

| Evaluation | Main result |
| --- | --- |
| [Master workflow crash recovery](evaluations/master-workflow/README.md) | Resumed from a persisted checkpoint and completed 21/21 modules and 308/308 tasks in the local sandbox. |
| [ERPNext first-action evaluation](evaluations/erpnext/README.md) | 18/25 exact first-action matches for the local baseline. The evaluation scored proposals before tool execution. |
| [Planner model diagnostic](evaluations/planner/README.md) | Six synthetic cases per model configuration. All generations reached the 160-token cap. |
| [Test results](test-results.md) | Smoke tests, evaluator self-checks, and native and Python correctness suites. |

A smoke run checks that a small profile executes. A diagnostic run checks development gates or readiness for a full run. A full verdict applies the experiment's acceptance gates to its full protocol. These profiles use different case counts and serve different purposes.
