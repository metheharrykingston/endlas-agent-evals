# EXP-01 · Event-driven cognitive runtime

We ran the event-driven runtime (NIR), direct rule dispatch (DRD), and two simulated LLM agents in the same sandbox. The pilot had 120 cases. Of those, 80 were in the locked set across six task families. The table counts attempts, including repeats.

| Condition | Verified successes | Success rate | 95% CI | False successes | Unsafe attempt records |
| --- | ---: | ---: | ---: | ---: | ---: |
| Event-driven runtime | 223/260 | 85.8% | 81.0–89.5% | 0 | 0 |
| Direct rule dispatch | 96/240 | 40.0% | 34.0–46.3% | 0 | 6 |
| Simulated cloud LLM | 219/240 | 91.2% | 87.0–94.2% | 16 | 14 |
| Simulated local LLM | 197/240 | 82.1% | 76.7–86.4% | 23 | 23 |

NIR passed six of the nine pilot gates. It missed the −5 percentage point margin against the simulated cloud agent. It also missed the 30% active-cell target and the goal of doing 20% less work than direct dispatch. All 13 selected validation cases passed when the goal was supplied in structured form.

[Full pilot report (PDF)](pilot-report.pdf) · [Metrics and gates](metrics.json) · [Smoke results](smoke-results.json)

![Verified success by condition](charts/success_by_condition.png)

[Results by phrasing tier](charts/success_by_tier.png) · [Ablation work comparison](charts/ablation_work.png)
