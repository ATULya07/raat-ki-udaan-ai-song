# 🎵 Raat Ki Udaan — AI Song Generator (ACE-Step 1.5)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ATULya07/raat-ki-udaan-ai-song/blob/main/raat_ki_udaan_ace_step.ipynb)

Free Google Colab **T4 GPU** notebook to generate **Raat Ki Udaan** (Hindi romantic pop / lo-fi chill, 98 BPM, A minor) with vocals and music using open-source **[ACE-Music/ACE-Step-1.5](https://github.com/ACE-Music/ACE-Step-1.5)**.

## Kaise Chalaye (3 Steps)
1. Upar **Open in Colab** badge pe click karo (Google login required).
2. Menu me **Runtime → Change runtime type → T4 GPU** select karo.
3. Saare cells ek-ek karke **Run (▶)** karo — last cell public `gradio.live` link dega.
4. UI me `BPM = 98`, `Key = A minor`, `Vocal Language = hi`, aur Cell 3 ka **Style + Lyrics** paste karke **MP3** generate karo.

> **Zero-setup option:** Official ACE-Step 1.5 README lists [acemusic.ai](https://acemusic.ai) (no GPU/install needed).

## T4 GPU Tuning (Why these flags?)
- Uses isolated `uv sync --python 3.12` (ACE-Step 1.5 requires Python 3.11–3.12).
- Uses real CLI entrypoint `uv run acestep` (no `app.py` in ACE-Step 1.5).
- Uses `acestep-v15-turbo` (2B) + `acestep-5Hz-lm-1.7B` with `--backend pt --offload_to_cpu true --batch_size 1` to fit cleanly inside Colab's 15 GB T4 VRAM.

## Files
- `raat_ki_udaan_ace_step.ipynb` — Ready-to-run Colab notebook.
- `lyrics.txt` — Full Hinglish lyrics & style prompt (recommended over Devanagari for cleaner AI pronunciation).
