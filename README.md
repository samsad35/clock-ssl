# A clock inside every word

Interactive companion to the paper *A Clock Inside Every Word: Probing Within-Word Timing in Self-Supervised Speech Representations* (Samir Sadok).

A single 20 ms frame of a self-supervised speech model such as HuBERT knows how far into the current word it is. The page lets you play real recordings and watch a clock hand turn once per word, compare speech representations and network layers, and test the clock on invented words and other languages.

## View it

Open `index.html` through a local web server (the page loads `data.json` and the audio files):

```
python -m http.server 8000
```

then go to http://localhost:8000. With GitHub Pages enabled on this repository, the same page is served as is.

## Contents

- `index.html`: the page (no build step, no library)
- `data.json`: probe phases, word alignments, spectrograms and 2-D trajectories used by the figures
- `audio/`: the recordings played by the figures

## Data

Recordings from LibriSpeech test-clean (CC BY 4.0) and the FLEURS test sets (CC BY 4.0); synthetic sentences generated with Kyutai Pocket TTS.

## Citation

```bibtex
@misc{sadok2026clock,
  title  = {A Clock Inside Every Word: Probing Within-Word
            Timing in Self-Supervised Speech Representations},
  author = {Sadok, Samir},
  year   = {2026},
  url    = {https://github.com/samsad35/clock-ssl}
}
```
