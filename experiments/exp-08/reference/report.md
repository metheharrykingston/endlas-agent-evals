# EXP-08 on the reference CPU

- Machine: Intel(R) Xeon(R) Processor, 2 cores, 4159.6 MB RAM, Python 3.12.16
- Verdict: **PARTIAL**

The engine reached the navigation and memory targets on this host. The result stayed partial because sparse throughput fell short of 2×.

## Held-out navigation with frozen weights

| model | success | timeout | median steps/oracle |
|---|---|---|---|
| seed_0 | 0.810 | 0.190 | 1.00 |
| seed_1 | 0.780 | 0.220 | 1.00 |
| seed_2 | 0.850 | 0.150 | 1.25 |
| seed_3 | 0.835 | 0.165 | 1.00 |
| seed_4 | 0.820 | 0.180 | 1.00 |
| no_recurrence_seed_0 | 0.730 | 0.270 | 1.00 |
| no_recurrence_seed_1 | 0.780 | 0.220 | 1.00 |
| no_stdp_seed_0 | 0.805 | 0.195 | 1.00 |
| no_stdp_seed_1 | 0.800 | 0.200 | 1.00 |
| no_learning_seed_0 | 0.035 | 0.965 | 1.00 |
| no_learning_seed_1 | 0.035 | 0.965 | 1.00 |

Aggregate success 0.819 (95% CI 0.794-0.842 over 1000 episodes); min seed 0.780; median path ratio 1.00

### Stress suite

| model | success | timeout |
|---|---|---|
| seed_0 | 0.640 | 0.360 |
| seed_1 | 0.600 | 0.400 |
| seed_2 | 0.640 | 0.360 |
| seed_3 | 0.680 | 0.320 |
| seed_4 | 0.580 | 0.420 |

### Partial-observation suite

| model | success | timeout |
|---|---|---|
| seed_0 | 0.800 | 0.200 |
| seed_1 | 0.780 | 0.220 |
| seed_2 | 0.840 | 0.160 |
| seed_3 | 0.780 | 0.220 |
| seed_4 | 0.740 | 0.260 |

## Baselines

- Uniform random: 0.460
- Tabular Q-learning (matched budget): 0.538
- BFS shortest-path oracle: 1.000 (ceiling)

## Associative memory probe

- Correct cue choice with 20% masked: **90.0%** (90/100, gate >= 80%)

## Performance and scaling

| size | activity | mode | threads | median ms | Mev/s | peak RSS MB |
|---|---|---|---|---|---|---|
| 1000 | 1% | event | 1 | 9 | 37.0 | 36 |
| 1000 | 1% | full | 1 | 11 | 28.3 | 36 |
| 1000 | 1% | event | 2 | 9 | 37.1 | 36 |
| 1000 | 1% | full | 2 | 12 | 26.8 | 36 |
| 1000 | 5% | event | 1 | 28 | 53.4 | 36 |
| 1000 | 5% | full | 1 | 33 | 44.7 | 36 |
| 1000 | 5% | event | 2 | 27 | 53.6 | 36 |
| 1000 | 5% | full | 2 | 34 | 43.0 | 36 |
| 1000 | 20% | event | 1 | 68 | 66.9 | 37 |
| 1000 | 20% | full | 1 | 76 | 60.0 | 37 |
| 1000 | 20% | event | 2 | 67 | 67.3 | 37 |
| 1000 | 20% | full | 2 | 80 | 56.3 | 37 |
| 10000 | 1% | event | 1 | 96 | 33.4 | 40 |
| 10000 | 1% | full | 1 | 129 | 24.9 | 40 |
| 10000 | 1% | event | 2 | 113 | 28.4 | 40 |
| 10000 | 1% | full | 2 | 136 | 23.7 | 40 |
| 10000 | 5% | event | 1 | 357 | 41.1 | 46 |
| 10000 | 5% | full | 1 | 379 | 38.7 | 46 |
| 10000 | 5% | event | 2 | 320 | 45.9 | 46 |
| 10000 | 5% | full | 2 | 459 | 32.0 | 46 |
| 10000 | 20% | event | 1 | 812 | 55.8 | 63 |
| 10000 | 20% | full | 1 | 878 | 51.7 | 63 |
| 10000 | 20% | event | 2 | 828 | 54.7 | 63 |
| 10000 | 20% | full | 2 | 1159 | 39.1 | 63 |
| 100000 | 1% | event | 1 | 1348 | 23.8 | 97 |
| 100000 | 1% | full | 1 | 1726 | 18.6 | 97 |
| 100000 | 1% | event | 2 | 1376 | 23.4 | 97 |
| 100000 | 1% | full | 2 | 2046 | 15.7 | 97 |
| 100000 | 5% | event | 1 | 4296 | 34.2 | 160 |
| 100000 | 5% | full | 1 | 5007 | 29.3 | 160 |
| 100000 | 5% | event | 2 | 4900 | 30.0 | 164 |
| 100000 | 5% | full | 2 | 5437 | 27.0 | 164 |
| 100000 | 20% | event | 1 | 10154 | 44.6 | 317 |
| 100000 | 20% | full | 1 | 11029 | 41.1 | 317 |
| 100000 | 20% | event | 2 | 10090 | 44.9 | 402 |
| 100000 | 20% | full | 2 | 11340 | 40.0 | 402 |

Decision latency (1024 neurons): p50 0.85 ms, p95 1.11 ms (target <= 50 ms)

Event-vs-full speedup at 1% activity: n=1000: 1.31x, n=10000: 1.34x, n=100000: 1.28x

## Gates

- aggregate_success: PASS
- min_seed_success: PASS
- median_ratio_of_successful: PASS
- aggregate_success_ge_80: PASS
- each_seed_ge_70: PASS
- margin_over_random: PASS
- margin_ge_20pp: PASS
- assoc_recall_ge_80pct: PASS
- sparse_2x_throughput: FAIL
- p95_decision_le_50ms: PASS
- correctness: PASS

## Charts

![Training success over time](charts/training_curves.png)
![Held-out success by model](charts/eval_comparison.png)
![Ablation results](charts/ablations.png)
![Masked-cue recall confusion matrix](charts/assoc_confusion.png)
![Event-driven and full-tick benchmark](charts/benchmark.png)
