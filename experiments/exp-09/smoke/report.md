# EndLas EXP-09 - Multi-Task Neural Intelligence Report

- Protocol: **smoke**
- Verdict: **SMOKE_ONLY** (exit code 0)
- Seeds: 0
- Config hash: `74c65e551659e57e3f01c163c028f5b5d8e8516adc703f838cc4482792f5eeb9`
- Hardware: Intel(R) Core(TM) i5-10310U CPU @ 1.70GHz, 15673.6 MB RAM
- Total wall time: 702.45 s

## Acceptance gates

| Gate | Value | Status |
|---|---|---|
| correctness_tests | `True` | PASS |
| deterministic_replay | `True` | PASS |
| checkpoint_restoration | `True` | PASS |
| decision_latency_p95_ms | `0.477` | PASS |
| no_oom | `True` | PASS |
| nav_aggregate | `mean=0.7, min_seed=0.7, seeds=[0.7]` | FAIL |
| pattern_aggregate | `mean=1.0, min_seed=1.0` | PASS |
| recall_aggregate | `mean=0.6, min_seed=0.6` | FAIL |
| nav_margin_over_random | `margin_pp=40.0, random=0.3` | PASS |
| nav_path_ratio | `2.2` | FAIL |
| retention_vs_specialist | `None` | UNMEASURED |
| variant_transfer | `gains={'pattern': 0.6}, positive_variants=1` | FAIL |
| cross_task_transfer | `None` | UNMEASURED |
| adaptation | `pattern={'final': 1.0, 'zero_shot': 0.9, 'improvement_pp': 10.0, 'status': 'PASS'}` | PASS |
| retention_after_adaptation | `worst_drop_pp=15.0, per_seed_drops_pp={'pattern': [0.0, 0.0, 15.0]}` | FAIL |

## Multi-task competency (frozen evaluation)

| Seed | Navigation | Pattern | Recall |
|---|---|---|---|
| 0 | 0.700 | 1.000 | 0.600 |

## Variant transfer (normalized learning-curve areas)

| Variant | Zero-shot (T1) | T2_scratch | T1_inherited |
|---|---|---|---|
| pattern | 0.900 | 0.350 | 0.950 |

## Adaptation and retention

| Variant | Zero-shot | Final target | Pre (nav/pat/rec) | Post (nav/pat/rec) | Retention pp |
|---|---|---|---|---|---|
| pattern | 0.900 | 1.000 | 0.80/1.00/0.60 | 0.80/1.00/0.45 | 0.0/0.0/15.0 |

## Diagnostics

- Decision latency p95: 0.4773789942264557 ms
- Peak RSS: 46.97265625 MB
- Throughput speedups (event vs full-tick): {'activity_0.01': 1.53, 'activity_0.05': 1.09, 'activity_0.2': 1.18}

The sparse-throughput diagnostic carries EXP-08's unresolved
limitation forward (event delivery dominates both kernels at
the spec operating point); it is reported, not gated.

## Scope

This report measures learning, transfer and adaptation on the
defined task families. It does not claim general intelligence,
human-like cognition or universal transfer; negative results are
reported as-is.

See the [machine-readable summary](summary.json) and [transfer curves](transfer_curves.csv).
