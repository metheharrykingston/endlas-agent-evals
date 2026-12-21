# EndLas EXP-12B results

Verdict **DIAGNOSTIC_READY**

Profile diagnose, 990.1 seconds

Effective configuration 81d52de1bef3d7337057b03c714796220ec35172234f4394227dfcfe0c6809c5
Split 243d227add91a4013df5be7d39edb61f17770c207011f2f97db7ddb7be44daf9

Primary operation arm **T1**

Local diagnostic timings estimate 0.6 hours for full. Probe, scheduling, and I/O overhead can vary.

| Gate | Result | Value | Threshold |
|---|---|---|---|
| r_source | PASS | 1.0 | 0.9 |
| r_target | PASS | 1.0 | 0.8 |
| p_source | PASS | 0.9166666666666666 | 0.9 |
| p_min_seed | PASS | 0.875 | 0.75 |
| p_target | PASS | 0.9166666666666666 | 0.8 |
| p_sampled | PASS | 0.8635416666666667 | 0.7 |
| c2_source | PASS | 0.875 | 0.75 |
| c2_min_seed | PASS | 0.8125 | 0.6 |

The object state, temporal separation, and recurrent application order are designed.
Transition parameters and routing are learned from terminal rewards.
Missing-pair scores test an explicit permutation prior. The non-bijective world tests its limit.
See the [machine-readable summary](summary.json) for the metrics available for this profile.

## EXP-12B interpretation

The A0–A7 contrasts are nested. Each adjacent change is conditional on earlier settings.

Compare sampled success against expected correct-action probability on the same cases. Inspect state, routing, and oracle controls separately. Oracle and supervised probes are diagnostic and never determine readiness or final gates.

### T1 readiness

| Gate | Value | Threshold | Status |
|---|---:|---:|---|
| r_source | 1.0 | 0.9 | PASS |
| r_target | 1.0 | 0.8 | PASS |
| p_source | 0.9166666666666666 | 0.9 | PASS |
| p_min_seed | 0.875 | 0.75 | PASS |
| p_target | 0.9166666666666666 | 0.8 | PASS |
| p_sampled | 0.8635416666666667 | 0.7 | PASS |
| c2_source | 0.875 | 0.75 | PASS |
| c2_min_seed | 0.8125 | 0.6 | PASS |

### T2 readiness

| Gate | Value | Threshold | Status |
|---|---:|---:|---|
| r_source | 1.0 | 0.9 | PASS |
| r_target | 1.0 | 0.8 | PASS |
| p_source | 0.9166666666666666 | 0.9 | PASS |
| p_min_seed | 0.875 | 0.75 | PASS |
| p_target | 0.9166666666666666 | 0.8 | PASS |
| p_sampled | 0.86875 | 0.7 | PASS |
| c2_source | 0.875 | 0.75 | PASS |
| c2_min_seed | 0.8125 | 0.6 | PASS |

T1 source expected success 86.23%; sampled success 86.35%. 2/3 worlds were within the reported sampling interval.

T2 source expected success 86.66%; sampled success 86.88%. 3/3 worlds were within the reported sampling interval.
