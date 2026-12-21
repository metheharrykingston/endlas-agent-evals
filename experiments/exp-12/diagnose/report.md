# EXP-12 · Rule acquisition diagnostic

Recall passed on both splits. Learning the primitives and combining them were the harder parts.

**Run status** · DIAGNOSTIC_FAIL

Run time 335.8 seconds

Effective configuration 2c0db85902e57d63c40884ca73d33fbdca50ef511a974febe503a91daac79f66
Split 243d227add91a4013df5be7d39edb61f17770c207011f2f97db7ddb7be44daf9

Local diagnostic timings estimate 0.4 hours for full. Probe, scheduling, and I/O overhead can vary.

| Gate | Result | Value | Threshold |
|---|---|---|---|
| r_source | PASS | 1.0 | 0.9 |
| p_source | FAIL | 0.6875 | 0.9 |
| r_target | PASS | 1.0 | 0.8 |
| p_target | FAIL | 0.6875 | 0.8 |
| c2_source | FAIL | 0.421875 | 0.75 |

The experiment supplies the object state, timing, and order of operations. The learner uses terminal rewards to learn the transition parameters and routing. The missing-pair cases test the permutation prior, and the non-bijective world puts that prior under strain.

[Run data](summary.json)
