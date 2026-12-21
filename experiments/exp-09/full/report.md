# EndLas EXP-09 - Multi-Task Neural Intelligence Report

- Protocol: **full**
- Verdict: **FAIL** (exit code 3)
- Seeds: 0, 1, 2, 3, 4
- Config hash: `56bf71f95fb543538a972ec312e492ff5b8c127db7730af75af917cafd6ef635`
- Hardware: Intel(R) Core(TM) i5-10310U CPU @ 1.70GHz, 15673.6 MB RAM
- Total wall time: 18001.88 s

## Acceptance gates

| Gate | Value | Status |
|---|---|---|
| correctness_tests | `True` | PASS |
| deterministic_replay | `True` | PASS |
| checkpoint_restoration | `True` | PASS |
| decision_latency_p95_ms | `0.436` | PASS |
| no_oom | `True` | PASS |
| nav_aggregate | `mean=0.699, min_seed=0.625, seeds=[0.745, 0.655, 0.705, 0.625, 0.765]` | FAIL |
| pattern_aggregate | `mean=0.807, min_seed=0.485` | FAIL |
| recall_aggregate | `mean=0.59, min_seed=0.5` | FAIL |
| nav_margin_over_random | `margin_pp=21.9, random=0.48` | PASS |
| nav_path_ratio | `1.6` | PASS |
| retention_vs_specialist | `` | PASS |
| variant_transfer | `gains={'navigation': 0.4218, 'pattern': 0.4907, 'recall': 0.0208}, positive_variants=2` | PASS |
| cross_task_transfer | `gains={'navigation': 0.0328, 'pattern': -0.0606, 'recall': -0.0292}, mean=-0.019` | FAIL |
| adaptation | `navigation={'final': 0.42800000000000005, 'zero_shot': 0.48600000000000004, 'improvement_pp': -5.8, 'status': 'FAIL'}, pattern={'final': 0.7779999999999999, 'zero_shot': 0.764, 'improvement_pp': 1.4, 'status': 'FAIL'}, recall={'final': 0.244, 'zero_shot': 0.278, 'improvement_pp': -3.4, 'status': 'FAIL'}` | FAIL |
| retention_after_adaptation | `worst_drop_pp=44.0, per_seed_drops_pp={'navigation': [11.0, 9.0, 33.0, 13.0, 0.0, 25.0, 7.0, 0.0, 24.0, 7.0, 0.0, 37.0, 11.0, 0.0, 33.0], 'pattern': [37.0, 1.0, 19.0, 21.0, 1.0, 5.0, 44.0, 0.0, 19.0, 12.0, 0.0, 31.0, 30.0, 0.0, 33.0], 'recall': [16.0, 5.0, 32.0, -12.0, 0.0, 25.0, 4.0, 0.0, 38.0, 2.0, 0.0, 38.0, 11.0, 2.0, 32.0]}` | FAIL |

## Multi-task competency (frozen evaluation)

| Seed | Navigation | Pattern | Recall |
|---|---|---|---|
| 0 | 0.745 | 1.000 | 0.565 |
| 1 | 0.655 | 0.805 | 0.500 |
| 2 | 0.705 | 0.485 | 0.565 |
| 3 | 0.625 | 0.745 | 0.690 |
| 4 | 0.765 | 1.000 | 0.630 |

## Single-task specialists vs multi-task model

| Seed | Task | Specialist | Multi-task | Drop (pp) |
|---|---|---|---|---|
| 0 | navigation | 0.400 | 0.745 | -34.5 |
| 0 | pattern | 1.000 | 1.000 | +0.0 |
| 0 | recall | 0.505 | 0.565 | -6.0 |
| 1 | navigation | 0.580 | 0.655 | -7.5 |
| 1 | pattern | 0.805 | 0.805 | +0.0 |
| 1 | recall | 0.500 | 0.500 | +0.0 |
| 2 | navigation | 0.540 | 0.705 | -16.5 |
| 2 | pattern | 0.730 | 0.485 | +24.5 |
| 2 | recall | 0.500 | 0.565 | -6.5 |
| 3 | navigation | 0.535 | 0.625 | -9.0 |
| 3 | pattern | 0.730 | 0.745 | -1.5 |
| 3 | recall | 0.380 | 0.690 | -31.0 |
| 4 | navigation | 0.775 | 0.765 | +1.0 |
| 4 | pattern | 0.770 | 1.000 | -23.0 |
| 4 | recall | 0.440 | 0.630 | -19.0 |

## Variant transfer (normalized learning-curve areas)

| Variant | Zero-shot (T1) | T3_reset_readout | T4_frozen_recurrent | T1_inherited | T2_scratch |
|---|---|---|---|---|---|
| navigation | 0.486 | 0.058 | 0.495 | 0.469 | 0.047 |
| pattern | 0.764 | 0.265 | 0.786 | 0.777 | 0.286 |
| recall | 0.278 | 0.254 | 0.352 | 0.286 | 0.266 |

## Cross-task transfer (leave-one-family-out)

| Held-out family | reset_readout | inherited | scratch |
|---|---|---|---|
| navigation | 0.054 | 0.103 | 0.070 |
| pattern | 0.260 | 0.253 | 0.313 |
| recall | 0.250 | 0.234 | 0.264 |

## Adaptation and retention

| Variant | Zero-shot | Final target | Pre (nav/pat/rec) | Post (nav/pat/rec) | Retention pp |
|---|---|---|---|---|---|
| navigation | 0.486 | 0.428 | 0.69/0.82/0.59 | 0.59/0.80/0.29 | 9.8/1.8/30.4 |
| pattern | 0.764 | 0.778 | 0.69/0.82/0.59 | 0.40/0.81/0.38 | 28.8/0.4/21.4 |
| recall | 0.278 | 0.244 | 0.69/0.82/0.59 | 0.65/0.80/0.26 | 4.2/1.4/33.0 |

## Diagnostics

- Decision latency p95: 0.43642300367355347 ms
- Peak RSS: 50.05859375 MB
- Throughput speedups (event vs full-tick): {'activity_0.01': 1.07, 'activity_0.05': 1.13, 'activity_0.2': 1.76}

The sparse-throughput diagnostic carries EXP-08's unresolved
limitation forward (event delivery dominates both kernels at
the spec operating point); it is reported, not gated.

## Scope

This report measures learning, transfer and adaptation on the
defined task families. It does not claim general intelligence,
human-like cognition or universal transfer; negative results are
reported as-is.

See the [machine-readable summary](summary.json) and [transfer curves](transfer_curves.csv).
