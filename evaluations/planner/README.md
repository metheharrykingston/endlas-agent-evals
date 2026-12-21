# Planner model diagnostic

We gave the local Qwen3.5-4B base model and the fine-tuned variant the same six planning prompts. Both hit the 160-token cap on every case. The observations below come from the visible part of the base model’s answers.

| Configuration | Cases at token cap | Total generation time |
| --- | ---: | ---: |
| Base model | 6/6 | 50.5 min |
| Fine-tuned variant | 6/6 | 31.7 min |

The base model invented dates in one answer and scheduled a prerequisite review after finalization in another. A few answers ended too early to tell whether the model would have asked for clarification or approval. We recorded run times and qualitative observations.
