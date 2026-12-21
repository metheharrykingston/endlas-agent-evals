# Master workflow crash-recovery benchmark

The benchmark ran in the deterministic local sandbox on 21 December 2026. The runner injected a first-attempt failure and a deliberate crash after task 87, then restarted from the persisted checkpoint.

| Check | Result |
| --- | ---: |
| Modules completed | 21/21 |
| Tasks completed | 308/308 |
| Failed tasks at completion | 0 |
| Blocked tasks at completion | 0 |

The result covers the sandbox's simulated systems and installed local tools. Live third-party connectors were outside the benchmark scope.

[Aggregate run result](results.json)
