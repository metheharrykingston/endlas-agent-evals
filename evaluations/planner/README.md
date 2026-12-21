# Planner model diagnostic

The local Qwen3.5-4B base model and a fine-tuned variant each generated responses for the same six synthetic planning cases. All 12 generations reached the 160-token cap. The available qualitative review covers the visible base-model responses.

| Configuration | Cases at token cap | Total generation time |
| --- | ---: | ---: |
| Base model | 6/6 | 50.5 min |
| Fine-tuned variant | 6/6 | 31.7 min |

The visible base responses included invented dates and a schedule that placed a prerequisite review after finalization. Other cases ended before the expected clarification or approval behavior could be assessed. No automated quality score was recorded, and time differences are descriptive across the recorded runs.
