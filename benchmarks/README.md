# Benchmarks

Scripts that run the models on the test data and measure how well they do. They use the shared code in [`src/`](../src/) and save their output to [`results/`](../results/).

## What gets measured

- Translation quality: COMET (main metric), chrF and BLEU
- Speech recognition: CER for Chinese, WER for English, and language detection accuracy
- Faithfulness rate: how often a model refuses, softens or comments instead of translating
- Speed and delay: tokens per second, delay per sentence, end-to-end delay
- Memory use

No scripts exist yet. The text-only translation benchmark comes first.
