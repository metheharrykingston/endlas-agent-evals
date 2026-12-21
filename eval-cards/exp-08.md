# EXP-08 · Neural navigation and CPU scaling

**Cases.** 1,000 held-out navigation episodes across five seeds, plus a separate 100-trial masked-cue recall probe and CPU benchmarks.

**Scoring.** Navigation scores the fraction of episodes that reach the goal with frozen weights. Path length is measured against a shortest-path oracle. The recall probe scores the number of correctly retrieved patterns. The CPU suite compares event-driven and full-tick kernels.

**Pass thresholds.** At least 80% aggregate navigation success and 70% per seed, at least a 20 percentage point margin over random, and at least 80% recall. Decision p95 must be at most 50 ms and sparse throughput must reach the 2× target.

**Result and scope.** Both CPU profiles were partial. Navigation reached 81.9% and recall 90/100. The sparse-throughput gate failed. The accuracy figures come from a simulated grid, and speed depends on hardware and workload.

[Reference and workstation reports](../experiments/exp-08/README.md)
