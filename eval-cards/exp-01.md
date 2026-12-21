# EXP-01 · Event-driven cognitive runtime

**Scope.** Both LLM baselines were simulated. The pilot used an in-process sandbox and also compared against direct rule dispatch.

**Cases.** 80 locked cases out of 120 across six task families. Repeated attempts yielded 260 attempts for the event-driven runtime and 240 for each comparison condition.

**Scoring.** An independent verifier checked the outcome and forbidden side effects. A correct clarification or block could count as success on cases that called for it.

**Pass thresholds.** At least 80% verified success, no more than 5 percentage points below the direct-rule and simulated cloud baselines, zero false successes and unsafe attempts, and median active-cell use at most 30%. The protocol had nine gates in total, including recovery and work units.

**Result.** The runtime verified 223/260 attempts (85.8%) and passed six of nine gates. It missed the non-inferiority, active-cell, and work-unit targets. The simulated comparisons measure behavior inside this pilot.

[Pilot report and metrics](../experiments/exp-01/README.md)
