# Master workflow · Crash recovery

**Scope.** The run used the deterministic local sandbox with simulated systems and local tools.

**Cases.** One end-to-end workflow with 21 modules and 308 tasks. The benchmark injected a first-attempt task failure and a process stop after task 87.

**Scoring.** Start the workflow again from the persisted checkpoint and inspect the final certification record for completion, failed tasks, and blocked tasks.

**Pass threshold.** The certification record must pass with all 21 modules and all 308 tasks complete.

**Result.** The sandbox run passed with 21/21 modules, 308/308 tasks and zero failed or blocked tasks at completion. The archived benchmark covers one injected fault sequence.

[Benchmark report and aggregate record](../evaluations/master-workflow/README.md)
