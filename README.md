# Chen Ze

Speech and audio machine learning — text-to-speech, speech recognition, audio
language models, and the evaluation harnesses that hold them to account.

I build speech/audio systems end to end: neural audio codecs and token-based
TTS, streaming ASR over a whisper-style encoder with pluggable LLM backends,
and model-agnostic benchmarking for audio language models. The projects below
are implemented from scratch in Python/PyTorch, fully tested, and
MIT-licensed.

## Featured projects

| Project | What it is |
| --- | --- |
| [canto](https://github.com/naivestud/canto) | Zero-shot text-to-speech over a neural audio codec: discrete acoustic tokens, a decoder-only acoustic-token language model, a neural vocoder, and a voice-cloning CLI. |
| [auricle](https://github.com/naivestud/auricle) | Streaming ASR, audio captioning and speech QA over a whisper-style encoder with pluggable LLM backends, plus a WER/CER evaluation suite. |
| [diapason](https://github.com/naivestud/diapason) | Reproducible evaluation harness for audio language models: ASR, sound-event detection and audio QA benchmarks with Markdown/JSON report generation. |
| [roomkit](https://github.com/naivestud/roomkit) | Speech enhancement and room acoustics toolkit: denoising, dereverberation, VAD and speaker diarization |

> **Scope note:** these projects deliver architecture, pipelines, and
> evaluation tooling — fully functional and tested — rather than pretrained
> weights. Where a repo ships randomly-initialised models by default, that is
> stated in its README.

## How the pieces fit together

- **Synthesis** — *canto*: waveform ⇄ discrete tokens via an RVQ codec, with
  prompt-conditioned generation for zero-shot voice cloning.
- **Understanding** — *auricle*: log-mel encoder → CTC decoding → chunked
  streaming; captioning and QA via pluggable backends (deterministic echo,
  OpenAI-compatible HTTP, optional HuggingFace).
- **Measurement** — *diapason*: model-agnostic scoring (WER/CER, event F1,
  PSDS-lite, exact match / token F1) with shareable reports.

## Tech stack

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.1%2B-EE4C2C?logo=pytorch&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Code style](https://img.shields.io/badge/code%20style-ruff-D7FF65)
![License](https://img.shields.io/badge/license-MIT-blue)

## Research interests

- Discrete-token modelling of speech (neural codecs, acoustic language models)
- Streaming / low-latency speech recognition
- Zero-shot speaker adaptation and voice cloning
- Reproducible evaluation methodology for audio language models

---

*This profile intentionally omits identifying information.*
