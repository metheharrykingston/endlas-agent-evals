# EXP-12B · Smoke test

This early run checked the EXP-12B pipeline on the small profile.

**Run status** · SMOKE_ONLY

Run time 62.7 seconds

Effective configuration 6d8e86cbe794e76d9d2b22be9701c821c8379c2063c360150fb9a8099cd29e02
Split 8acffed8525f44fce918feea0e6d69734020f25233be0f73d53ca1db835c1c69

The experiment supplies the object state, timing, and order of operations. The learner uses terminal rewards to learn the transition parameters and routing. The missing-pair cases test the permutation prior, and the non-bijective world puts that prior under strain.

[Run data](summary.json)

## Reading the ablations

A0 through A7 build on each other. Each comparison depends on the settings already in place.

Compare sampled success against expected correct-action probability on the same cases. Inspect state, routing, and oracle controls separately. Oracle and supervised probes are diagnostic and never determine readiness or final gates.
