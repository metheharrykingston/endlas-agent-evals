# EXP-01B · Learning meaning from action

**Cases.** 30 locked simulated worlds with three cases per world, or 90 cases for each of four conditions. Each condition had a 12-probe budget per world.

**Scoring.** Compare the observed end state with the expected state. For the world-level metric, all three cases have to pass. An abstention on a solvable case counts as a miss.

**Pass thresholds.** At least 27/30 worlds must pass the unseen one-step case and at least 27/30 must pass both two-step cases. Active exploration must use at least 25% fewer median probes than random while maintaining or improving verified success.

**Result and scope.** Active probing passed 90/90 cases and reduced the median probe count from 4.5 to 3.0. The matched direct updater also passed 90/90. These are deterministic worlds with supplied transition templates and grammar.

[Locked pilot and remapping results](../experiments/exp-01b/README.md)
