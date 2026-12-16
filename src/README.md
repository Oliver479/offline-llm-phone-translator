# src

Shared Python code that the benchmark scripts import, so I'm not copying the same loading and scoring code into every script.

## What goes here

- Model loading (MLX on the Mac, plus whatever the other backends need)
- Translation prompts, including the faithful-translation system prompt
- Metric helpers, for example OpenCC normalisation for Chinese before calculating CER

Nothing is written yet.
