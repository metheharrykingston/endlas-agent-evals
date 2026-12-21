# EXP-11 · Full compositional reasoning run

The primitive tests cleared their gates. The A2 composition tests and the complementary unseen-pair tests fell short.

**Run status** · FAIL

Run time 5217.1 seconds

Effective configuration 0642028ad6e084338df4ce62d7fc2e115274159370fd524e5e35132a111192de
Split 20b163f4728d6338517a5e593e80b061c7fc1b9a18c614c6682ee27d20c027ae

| Gate | Status | Value | Threshold |
|---|---|---|---|
| correctness | PASS |  |  |
| a0 | PASS | 1.0 | 0.95 |
| a0_min_seed | PASS | 1.0 | 0.7 |
| a1_source | PASS | 1.0 | 0.9 |
| a1_source_min_seed | PASS | 1.0 | 0.7 |
| a1_target | PASS | 0.95 | 0.8 |
| a1_target_min_seed | PASS | 0.75 | 0.7 |
| a2_source | FAIL | 0.65 | 0.85 |
| a2_source_min_seed | FAIL | 0.625 | 0.7 |
| a2_target | FAIL | 0.6375 | 0.75 |
| a2_target_min_seed | FAIL | 0.5625 | 0.6 |
| source_per_rule | FAIL | 0.3 | 0.8 |
| source_per_cell | FAIL | 0.2 | 0.6 |
| zero_loss | PASS | 0.2 | 0.15 |
| memory_agreement | PASS | 0.645625 | 0.6 |
| context_agreement | PASS | 0.65 | 0.6 |
| b_seen_source | PASS | 1.0 | 0.85 |
| b_unseen_source | FAIL | 0.0 | 0.7 |
| b_seen_target | PASS | 0.9625 | 0.75 |
| b_unseen_target | FAIL | 0.0 | 0.6 |
| cpu | PASS | p95 1.170 ms, peak RSS 231.4 MiB | {'p95_ms': 50.0, 'rss_fraction': 0.6} |

The supervised probes used separate weights from the reward-trained checkpoints. [Run data](summary.json)
