# Data

Test data for the benchmarks. The public datasets are too big to commit and have their own licences, so they stay out of git. This README explains where each one comes from so the benchmarks can be reproduced. My own test sets are committed and live in [`test_sets/`](test_sets/).

## Downloaded datasets

| Dataset | What I use it for | Where it comes from |
|---|---|---|
| FLORES-200 | Text translation benchmark (English and Chinese) | Hugging Face (`openlanguagedata/flores_plus`, the maintained version of FLORES-200) |
| FLEURS | The same sentences as FLORES, spoken, for speech recognition | Hugging Face (`google/fleurs`, configs `en_us` and `cmn_hans_cn`) |
| Common Voice (zh-CN) | Mandarin from many speakers and accents | Mozilla Common Voice, which needs you to accept their terms before downloading |
| Noise clips | Street and restaurant noise to mix into the audio | Not chosen yet |

I plan to add a download script so all of this can be fetched with one command. Until then, the datasets have to be downloaded by hand into `data/`.

## Not committed

Everything in `data/` except this README and `test_sets/`. The `.gitignore` handles that.
