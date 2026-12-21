# Endlas Agent Evaluations

This is where we keep the public results from Endlas experiments and agent tests. Start with the run you’re interested in. Each report gives the setup and results, with charts or data tables where we have them.

[Eval cards](eval-cards/README.md) · [Versioned scorecard](scorecard.md) · [Failure analysis](failure-analysis.md) · [Public synthetic examples](synthetic-examples.md)

## Research scope

EndLas investigates how autonomous software systems can perceive tasks, make decisions, adapt to feedback, and execute work reliably. The research combines agent evaluation with experimental cognitive architectures, including neuromorphic-inspired computation and learning mechanisms that are studied independently of conventional language-model pipelines.

This repository is a **public evidence and benchmarking archive**, not the full EndLas implementation. Its purpose is to make research progress inspectable through explicit test conditions, measured outcomes, limitations, and failure reports.

### Research directions

- **Event-driven cognitive computation:** programmable activation, inhibition, state transitions, and sparse processing rather than assuming every decision needs a full model inference.
- **Learning through interaction:** testing whether a system can discover task-relevant rules from actions, observations, and feedback.
- **Memory and generalisation:** measuring delayed recall, compositional reasoning, abstract rule acquisition, and transfer to unfamiliar cases.
- **Self-organising architectures:** evaluating whether computational structure can adapt while remaining measurable and testable.
- **Autonomous agents:** assessing planning, first-action selection, workflow execution, checkpoint recovery, and failure handling.
- **Uncertainty and reliability:** separating prediction uncertainty from observed noise and documenting where apparent improvements do not survive comparison.

### How to read the results

Each result should be interpreted in the context of its own benchmark, data split, baseline, and acceptance criteria. A **pass** indicates only that the specified gates were met; it is not a claim of general intelligence or production readiness. A **fail** or **partial** result remains valuable evidence about current limitations. Simulated comparisons are identified as such, and diagnostic results are not presented as completed full evaluations.

Public reports may include aggregate metrics, experimental configurations, acceptance thresholds, synthetic examples, scorecards, and failure analysis. Internal source code, sensitive workflow details, private datasets, and proprietary implementations are not required for a result to be documented here.

The goal is rigorous, reproducible reporting wherever enough public detail is available, not a collection of inflated performance claims.

## Standalone browser previews

These downloads install the desktop browser. The Windows preview includes a Workflows panel that connects to a separately running Qwen planner and EndLas API. The API connects to your n8n instance. A full-stack installer is still pending.

- [Windows x64 setup (.exe)](https://github.com/metheharrykingston/endlas-agent-evals/releases/tag/desktop-v0.3.0-windows-preview.2) — unsigned preview with the Workflows panel. Install and uninstall verified in Wine. Native Windows launch is pending.
- [Ubuntu 24.04 x86-64 installer (.deb)](https://github.com/metheharrykingston/endlas-agent-evals/releases/tag/desktop-v0.3.0-preview.1) — install and browser launch verified on Ubuntu 24.04.

Both downloads include installation steps and a checksum.

## Experiments

| Experiment | Run | What happened |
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

| Evaluation | What happened |
| --- | --- |
| [Master workflow crash recovery](evaluations/master-workflow/README.md) | Resumed from a persisted checkpoint and completed 21/21 modules and 308/308 tasks in the local sandbox. |
| [ERPNext first-action evaluation](evaluations/erpnext/README.md) | 18/25 exact first-action matches for the local baseline. The evaluation scored proposals before tool execution. |
| [Planner model diagnostic](evaluations/planner/README.md) | Six synthetic cases per model configuration. All generations reached the 160-token cap. |
| [Test results](test-results.md) | Smoke tests, evaluator self-checks, and native and Python correctness suites. |

Smoke runs are quick checks that the setup works. Diagnostic runs use a development set to see if a full run is worth starting. The full result uses the experiment’s acceptance criteria and full set of cases.
