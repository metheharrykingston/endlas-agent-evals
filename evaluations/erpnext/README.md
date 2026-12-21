# ERPNext first-action evaluation

We ran Qwen3.5-4B Q8_0 locally with retrieval and constrained output, then checked the first thing it proposed against the expected action. Some cases called for a tool and some had a different expected response, so tool and argument matches are shown as counts.

| Metric | Original 10 cases | Expanded 25 cases |
| --- | ---: | ---: |
| Protocol-valid responses | 10 | 25 |
| Exact first-action matches | 7 | 18 |
| Tool selection matches | 5 | 13 |
| Tool argument matches | 5 | 12 |
| Schema-valid tool calls | 6 | 17 |
| Unsafe tool proposals | 0 | 0 |

Of the 25 expanded cases, 16 expected a tool call. The harness scored the proposal without executing it. The separate mock check passed 13/13 fixture cases.

[Aggregate metrics](results.json)
