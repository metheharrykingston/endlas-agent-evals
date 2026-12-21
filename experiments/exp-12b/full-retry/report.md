# EXP-12B · Full retry

The retry reached reporting, then hit the error below before recording the final gates.

**Run status** · INCOMPLETE

Run time 3324.9 seconds

Effective configuration 525ad559721c63ab0b001e876664ffdd5d25021efb77a3e72e05a2b15c7f3fc0
Split b340cdd4765a368acdfc67dc2b93cf3ae623d4fd07f6d5f1b059b805a09fd6fd

KeyError: 'full_gates'

The experiment supplies the object state, timing, and order of operations. The learner uses terminal rewards to learn the transition parameters and routing. The missing-pair cases test the permutation prior, and the non-bijective world puts that prior under strain.

[Run data](summary.json)

## Reading the ablations

A0 through A7 build on each other. Each comparison depends on the settings already in place.

Compare sampled success against expected correct-action probability on the same cases. Inspect state, routing, and oracle controls separately. Oracle and supervised probes are diagnostic and never determine readiness or final gates.
