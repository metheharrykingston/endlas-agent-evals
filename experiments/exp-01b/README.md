# EXP-01B · Learning meaning from action

The pilot measured whether a learner could ground invented verbs through actions in deterministic simulated worlds, apply them to unseen objects, and combine actions into two-step commands. Each condition used the same demonstrations and the same 12-probe budget across 30 locked worlds.

| Condition | Cases passed | Worlds with all three cases passed | Median probes |
| --- | ---: | ---: | ---: |
| Active cell probing | 90/90 | 30/30 | 3.0 |
| Random cell probing | 88/90 | 29/30 | 4.5 |
| Direct updater with matched evidence | 90/90 | 30/30 | 3.0 (replayed) |
| Example lookup | 0/90 | 0/30 | 3.0 (replayed) |

The grounding and probe-efficiency gates passed. The matched direct updater reproduced the active cell learner's results, with slightly lower measured runtime overhead. In the remapping test, the learner recovered both changed mappings in all 30 worlds and preserved the unchanged mapping and word links.

The learner received the state schema, grammar, and templates for three supplied transition primitives. The pilot measures transfer within those primitives.

[Locked pilot metrics](locked-results.json) · [Remapping results](remap-results.json)
