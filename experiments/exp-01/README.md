# EXP-01 · Event-driven cognitive runtime

A pilot in a deterministic sandbox compared the event-driven runtime (NIR), direct rule dispatch (DRD), and two simulated LLM agents. The suite contained 120 cases, including 80 locked cases across six task families. Repeated attempts account for the denominators below.

| Condition | Verified successes | Success rate | 95% CI | False successes | Unsafe attempt records |
| --- | ---: | ---: | ---: | ---: | ---: |
| Event-driven runtime | 223/260 | 85.8% | 81.0–89.5% | 0 | 0 |
| Direct rule dispatch | 96/240 | 40.0% | 34.0–46.3% | 0 | 6 |
| Simulated cloud LLM | 219/240 | 91.2% | 87.0–94.2% | 16 | 14 |
| Simulated local LLM | 197/240 | 82.1% | 76.7–86.4% | 23 | 23 |

The event-driven runtime passed six of nine pilot gates. It missed the −5 percentage point non-inferiority margin against the simulated cloud agent, the 30% active-cell target, and the target of 20% fewer work units than direct dispatch. The structured-goal track passed on its 13 selected validation cases.

[Full pilot report (PDF)](pilot-report.pdf) · [Metrics and gates](metrics.json) · [Smoke results](smoke-results.json)

![Verified success by condition](charts/success_by_condition.png)

[Results by phrasing tier](charts/success_by_tier.png) · [Ablation work comparison](charts/ablation_work.png)
