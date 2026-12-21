# EXP-08 on the workstation

- Machine: Intel(R) Core(TM) i5-10310U CPU @ 1.70GHz, 8 cores, 15673.6 MB RAM, Python 3.12.3
- Verdict: **PARTIAL**

This run includes the benchmark up to 1 million neurons. Latency passed, but the event-driven kernel still missed the sparse-throughput target.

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
| 1000 | 1% | event | 1 | 6 | 54.3 | 35 |
| 1000 | 1% | full | 1 | 6 | 52.5 | 35 |
| 1000 | 1% | event | 4 | 7 | 45.4 | 35 |
| 1000 | 1% | full | 4 | 9 | 35.7 | 35 |
| 1000 | 1% | event | 8 | 8 | 49.4 | 35 |
| 1000 | 1% | full | 8 | 12 | 26.7 | 35 |
| 1000 | 5% | event | 1 | 17 | 87.1 | 36 |
| 1000 | 5% | full | 1 | 19 | 77.2 | 36 |
| 1000 | 5% | event | 4 | 18 | 81.6 | 36 |
| 1000 | 5% | full | 4 | 24 | 62.3 | 36 |
| 1000 | 5% | event | 8 | 18 | 86.7 | 36 |
| 1000 | 5% | full | 8 | 29 | 51.9 | 36 |
| 1000 | 20% | event | 1 | 35 | 129.1 | 39 |
| 1000 | 20% | full | 1 | 41 | 109.6 | 39 |
| 1000 | 20% | event | 4 | 36 | 127.4 | 39 |
| 1000 | 20% | full | 4 | 51 | 88.2 | 39 |
| 1000 | 20% | event | 8 | 35 | 127.9 | 39 |
| 1000 | 20% | full | 8 | 61 | 73.9 | 39 |
| 10000 | 1% | event | 1 | 74 | 42.8 | 45 |
| 10000 | 1% | full | 1 | 69 | 46.4 | 45 |
| 10000 | 1% | event | 4 | 76 | 42.0 | 45 |
| 10000 | 1% | full | 4 | 82 | 39.9 | 45 |
| 10000 | 1% | event | 8 | 74 | 43.5 | 46 |
| 10000 | 1% | full | 8 | 96 | 33.9 | 46 |
| 10000 | 5% | event | 1 | 212 | 69.3 | 52 |
| 10000 | 5% | full | 1 | 223 | 66.2 | 52 |
| 10000 | 5% | event | 4 | 212 | 69.1 | 52 |
| 10000 | 5% | full | 4 | 267 | 55.0 | 52 |
| 10000 | 5% | event | 8 | 212 | 69.8 | 52 |
| 10000 | 5% | full | 8 | 309 | 47.8 | 52 |
| 10000 | 20% | event | 1 | 500 | 90.6 | 70 |
| 10000 | 20% | full | 1 | 511 | 88.8 | 70 |
| 10000 | 20% | event | 4 | 465 | 96.5 | 70 |
| 10000 | 20% | full | 4 | 613 | 74.0 | 76 |
| 10000 | 20% | event | 8 | 461 | 98.4 | 76 |
| 10000 | 20% | full | 8 | 716 | 58.9 | 76 |
| 100000 | 1% | event | 1 | 1084 | 29.6 | 142 |
| 100000 | 1% | full | 1 | 1198 | 26.6 | 144 |
| 100000 | 1% | event | 4 | 1266 | 29.0 | 144 |
| 100000 | 1% | full | 4 | 1289 | 25.1 | 144 |
| 100000 | 1% | event | 8 | 1090 | 29.5 | 144 |
| 100000 | 1% | full | 8 | 1500 | 21.4 | 144 |
| 100000 | 5% | event | 1 | 3634 | 41.9 | 239 |
| 100000 | 5% | full | 1 | 3625 | 40.5 | 239 |
| 100000 | 5% | event | 4 | 4113 | 35.7 | 239 |
| 100000 | 5% | full | 4 | 3997 | 37.0 | 239 |
| 100000 | 5% | event | 8 | 4519 | 31.7 | 239 |
| 100000 | 5% | full | 8 | 4456 | 33.1 | 239 |
| 100000 | 20% | event | 1 | 7881 | 56.8 | 395 |
| 100000 | 20% | full | 1 | 8290 | 55.0 | 395 |
| 100000 | 20% | event | 4 | 8532 | 53.1 | 479 |
| 100000 | 20% | full | 4 | 8973 | 51.0 | 479 |
| 100000 | 20% | event | 8 | 9178 | 49.4 | 486 |
| 100000 | 20% | full | 8 | 9693 | 47.2 | 486 |
| 1000000 | 1% | event | 1 | 27373 | 11.9 | 1168 |
| 1000000 | 1% | full | 1 | 28554 | 11.6 | 1176 |
| 1000000 | 1% | event | 4 | 27341 | 11.7 | 1191 |
| 1000000 | 1% | full | 4 | 28308 | 11.3 | 1191 |
| 1000000 | 1% | event | 8 | 29729 | 11.0 | 1191 |
| 1000000 | 1% | full | 8 | 30408 | 10.6 | 1191 |
| 1000000 | 5% | event | 1 | 85425 | 17.2 | 1706 |
| 1000000 | 5% | full | 1 | 85156 | 17.3 | 1738 |
| 1000000 | 5% | event | 4 | 83278 | 17.6 | 1846 |
| 1000000 | 5% | full | 4 | 86155 | 17.1 | 1976 |
| 1000000 | 5% | event | 8 | 85973 | 17.4 | 1976 |
| 1000000 | 5% | full | 8 | 108134 | 13.6 | 1976 |
| 1000000 | 20% | event | 1 | 109793 | 19.3 | 3224 |
| 1000000 | 20% | full | 1 | 112111 | 19.8 | 3224 |
| 1000000 | 20% | event | 4 | 104272 | 20.3 | 3329 |
| 1000000 | 20% | full | 4 | 108055 | 21.5 | 3337 |
| 1000000 | 20% | event | 8 | 82935 | 23.4 | 3455 |
| 1000000 | 20% | full | 8 | 98752 | 23.5 | 3455 |

Decision latency (1024 neurons): p50 0.54 ms, p95 0.69 ms (target <= 50 ms)

Event-vs-full speedup at 1% activity: n=1000: 1.04x, n=10000: 0.94x, n=100000: 1.10x, n=1000000: 1.04x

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
