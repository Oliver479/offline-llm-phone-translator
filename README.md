# Offline LLM Phone Translator

Live speech translation that runs fully offline on an iPhone. You speak, the app works out which language it is, transcribes it, translates it and reads the translation out loud. No internet needed at any step.

The first target is **English ↔ Chinese (Mandarin)**. Japanese, Vietnamese, Thai and Arabic come after that.

> **Status:** work in progress. Currently in the setup and planning phase.

---

## The problem

When I travelled in China I often had weak or no mobile signal. That was exactly when I needed a translator most, and exactly when the usual tools let me down. Google Translate and Apple Translate were close to useless for live Chinese conversation, both online and with offline language packs. A frontier AI model in voice mode worked really well, but only with a good internet connection.

So the gap is clear: good live speech translation that keeps working when the network doesn't.

## The goal

An iPhone app that:

1. Listens while you hold a button
2. Detects the spoken language automatically (no switching languages by hand)
3. Transcribes the speech
4. Translates it
5. Reads the translation aloud

All of it on the phone locally, no network needed.

**Success targets** (to be confirmed by measurement):

- Translation quality clearly better than Google's and Apple's offline translation on real travel phrases
- About 2 seconds or less from releasing the button to the translation starting to play
- The whole pipeline fits comfortably in memory on a 12 GB iPhone

## How it works

```mermaid
flowchart LR
    A[Hold to talk] --> B[Whisper<br/>speech to text<br/>+ language detection]
    B --> C[Small LLM<br/>translation]
    C --> D[Text to speech<br/>offline voice]
    D --> E[Translation<br/>played aloud]
```

Language detection is limited to the languages the app supports (English and Chinese to start). That makes detection a lot more reliable than letting Whisper pick from 99 languages.

I'll also test a second design: **Gemma 4 E4B takes audio as input directly**, so one model could go straight from speech to translation and skip Whisper. Comparing the step-by-step pipeline with this one-model approach on a phone is one of the main experiments.

## Faithful translation

A translator has to translate what was actually said, including rude language, slang and swearing, without softening, censoring or adding comments. If someone is being aggressive with you, a polite translation is misleading, and in tense situations that can matter for your safety.

How I'm handling it:

- A clear system prompt telling the model to translate everything faithfully, before considering any other approach
- A dedicated test set of rude, slang and aggressive phrases
- A **faithfulness rate** for every model: how often it refuses, softens or adds a comment
- NLLB as a comparison point, since dedicated translation models translate without filtering
- If an LLM keeps softening its output, fine-tuning it on faithful translations of informal speech

## Models compared

**Translation**

| Model | Type | Why it's here |
|---|---|---|
| Gemma 4 E4B | Small general LLM | Built for phones, multilingual, also accepts audio input |
| Qwen 3.5 4B | Small general LLM | Strong at this size, strong in Chinese |
| NLLB-200 (distilled 600M) | Dedicated translation model | Baseline: does a general LLM beat a specialist? |
| Google Translate (offline) | Commercial app | The tool that failed me in China |
| Apple Translate (offline) | Commercial app | Built into the iPhone |

Each model runs at its best deployable precision (for example 4-bit for the LLMs, int8 for NLLB), and memory use is reported next to quality so the comparison stays fair. Thinking/reasoning modes are switched off, since they add a lot of delay for no gain in translation.

**Speech recognition**

| Model | Notes |
|---|---|
| Whisper (tiny, base, small, turbo) | Size is a variable: speed vs accuracy on a phone |
| Gemma 4 E4B (audio input) | For the one-model comparison |

## Evaluation

**Datasets**

- **FLORES-200**: standard translation benchmark, includes Chinese
- **FLEURS**: the same sentences as FLORES, but spoken
- **Common Voice (zh-CN)**: Mandarin from many different speakers and accents
- **My own test set**: 50–100 real travel phrases (taxi, restaurant, shop, directions), plus the rude and slang set, with reference translations checked by a native speaker
- **My own recordings**: clips recorded on the iPhone in real conditions

The test sets are never used for fine-tuning, so the before/after numbers stay honest.

**Metrics**

| What | Metric |
|---|---|
| Translation quality | COMET (main), chrF, BLEU (sacreBLEU) |
| Faithfulness | Refusal / softening / commentary rate |
| Speech recognition | CER for Chinese, WER for English |
| Language detection | Accuracy |
| Noise robustness | CER/WER with street and restaurant noise mixed in at 20, 10, 5 and 0 dB SNR |
| Speed | Tokens per second, delay per sentence, end-to-end delay |
| Resources | Memory, battery drain, heat |

Whisper sometimes mixes Simplified and Traditional characters, so Chinese output is normalised with OpenCC before CER is calculated.

## Devices

**Development and testing**

- **MacBook**: main development machine, MLX benchmarks, scoring
- **NVIDIA Jetson Orin Nano Super**: edge test bench (GGUF models through llama.cpp / Ollama)
- **Google Colab**: fine-tuning
- **iPhone 17 Pro Max**: main test phone

**Target phones**

| Support                                     | Phones |
|---------------------------------------------|---|
| Target (12 GB RAM or above)                 | iPhone 17 Pro, 17 Pro Max, iPhone Air, iPhone 18 Pro, 18 Pro Max |
| To check                                    | iPhone Duo, base iPhone 18 (not out yet) |
| Stretch goal (8 GB RAM, smaller 1–2B model) | iPhone 17, iPhone 16 models, iPhone 15 Pro |
| Not supported (6 GB or less)                | iPhone 15 and older |

## Tools

- **Python** in PyCharm for benchmarks, evaluation and fine-tuning
- **llama.cpp / Ollama** on the Jetson
- **MLX** on the Mac and iPhone (optimised for Apple chips)
- **Xcode + SwiftUI** for the app, starting from Apple's MLX Swift examples
- **Colab** with LoRA for fine-tuning

## Roadmap

- [ ] **Phase 1 – Setup:** repo, folder structure, test sets with reference translations, Google and Apple baseline outputs
- [ ] **Phase 2 – Translation benchmark (text only):** Gemma vs Qwen vs NLLB vs Google vs Apple, quality and speed
- [ ] **Quick prototype:** rough end-to-end version on the Mac (mic → Whisper → LLM → speech)
- [ ] **Phase 3 – Speech recognition benchmark:** Whisper sizes, language detection, noise test, step-by-step pipeline vs Gemma audio
- [ ] **Phase 4 – Fine-tuning where it's weak:** only where the numbers show a real problem, with honest before/after results
- [ ] **Phase 5 – iPhone app:** convert the best models to MLX, hold-to-talk SwiftUI app, offline voice output
- [ ] **Phase 6 – Compare and document:** Jetson vs iPhone, charts, tables and a demo video in airplane mode

## Results

*Coming soon.* This section will hold the comparison tables, charts and the demo video.

| Model | COMET | chrF | BLEU | Faithfulness | Delay / sentence | Memory |
|---|---|---|---|---|---|---|
| Gemma 4 E4B | – | – | – | – | – | – |
| Qwen 3.5 4B | – | – | – | – | – | – |
| NLLB-200 600M | – | – | – | – | – | – |
| Google Translate (offline) | – | – | – | – | – | – |
| Apple Translate (offline) | – | – | – | – | – | – |

## Project structure

```
offline-llm-phone-translator/
├── docs/
│   ├── analysis/    # problem statement, personas, use cases, MoSCoW requirements
│   ├── design/      # architecture, flow and deployment diagrams, wireframes
│   └── decisions/   # one short note per decision (why X over Y)
├── data/            # where the datasets come from (downloads are not committed)
│   └── test_sets/   # my own travel and rude/slang test sets, never used for fine-tuning
├── src/             # shared Python code: model loading, prompts, metrics
├── benchmarks/      # scripts that run the models and measure quality, speed and memory
├── results/         # score tables, charts and raw benchmark outputs
├── notebooks/       # exploring and visualising the results
├── finetuning/      # Colab notebooks, LoRA configs and before/after notes
└── app/             # the iPhone app (Xcode, SwiftUI, MLX Swift)
```

## Rules I'm sticking to

- Start narrow. Make English–Chinese work well before adding more languages.
- A finished, working version beats a big unfinished one.
- Measure first, then improve.

## How I work

I work alone on this project, but I still use a proper branching and review flow so the history stays clean and every change is traceable.

- **`main`**: stable versions only. Updated at the end of each phase and tagged (e.g. `v0.1-translation-benchmark`).
- **`dev`**: where finished work comes together.
- **Work branches**: created from `dev` for every issue, named by type:
  - `feature/...` for new functionality
  - `fix/...` for bug fixes
  - `docs/...` for documentation
  - `experiment/...` for benchmarks and tests that might not work out

Each branch goes back into `dev` through a pull request that references its issue and, for benchmarks, includes the main numbers. After merging, the branch is deleted.

Planning happens on the [project board](https://github.com/users/Oliver479/projects/1/views/1): **Backlog → Ready → In progress → In review → Done**. Issues are grouped into milestones, one per phase.

## License

[MIT](LICENSE). This covers the code in this repo. The models keep their own licences, and model weights aren't included here.