# EXP-01B · Learning meaning from action

The pilot gave the learner invented verbs and let it figure out what they meant by acting in a simulated world. Then we tried the verbs on objects it hadn’t seen with those verbs before, and combined them in two-step commands. Each condition got the same demonstrations and up to 12 probes in each of the 30 locked worlds.

| Condition | Cases passed | Worlds with all three cases passed | Median probes |
| --- | ---: | ---: | ---: |
| Active cell probing | 90/90 | 30/30 | 3.0 |
| Random cell probing | 88/90 | 29/30 | 4.5 |
| Direct updater with matched evidence | 90/90 | 30/30 | 3.0 (replayed) |
| Example lookup | 0/90 | 0/30 | 3.0 (replayed) |

Active probing cleared the grounding and probe-efficiency gates. The direct updater got the same answers from the same evidence and used slightly less CPU time. We also swapped two mappings. The learner recovered both in all 30 worlds and kept the third mapping and the word links.

The state schema, grammar, and three transition templates were supplied up front. That’s the scope of the transfer result.

[Locked pilot metrics](locked-results.json) · [Remapping results](remap-results.json)
