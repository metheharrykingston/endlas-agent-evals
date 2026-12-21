# Master workflow crash-recovery benchmark

On 21 December 2026 we ran the master workflow in the local sandbox. We made one task fail on its first try, stopped the workflow after task 87, then restarted it from the saved checkpoint.

| Check | Result |
| --- | ---: |
| Modules completed | 21/21 |
| Tasks completed | 308/308 |
| Failed tasks at completion | 0 |
| Blocked tasks at completion | 0 |

These results cover the simulated systems and local tools used by the sandbox.

[Aggregate run result](results.json)
