# ERPNext first-action evaluation

The local Qwen3.5-4B Q8_0 baseline used retrieval and constrained output. The evaluation compared the first proposed action with the expected action. Tool selection and argument matching are reported as counts, with only some cases expecting a tool call.

| Metric | Original 10 cases | Expanded 25 cases |
| --- | ---: | ---: |
| Protocol-valid responses | 10 | 25 |
| Exact first-action matches | 7 | 18 |
| Tool selection matches | 5 | 13 |
| Tool argument matches | 5 | 12 |
| Schema-valid tool calls | 6 | 17 |
| Unsafe tool proposals | 0 | 0 |

The expanded evaluation expected 16 tool calls across its 25 cases. The harness examined action proposals before execution. A separate mock held-out check passed 13/13 fixture cases.

[Aggregate metrics](results.json)
