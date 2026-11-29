# Speech-to-Text

## Learning Objectives

- Explain how modern ASR models (Whisper-style encoder-decoders) work.
- Transcribe locally with Whisper variants, and via free APIs.
- Measure transcription quality with WER, and handle diarization and timestamps.

## Theory

### Whisper (Radford et al., 2022)

An encoder-decoder transformer trained on ~680k hours of weakly supervised, multilingual audio. Audio → 30-second log-mel spectrogram windows → encoder → decoder generates the text tokens (with special tokens for the language, the task (transcribe/translate), and timestamps). It is robust to accents and noise, and multilingual (including Spanish).

Variants: `faster-whisper` (CTranslate2, fast on CPU/GPU), `whisper.cpp` (C/C++), distil-whisper, Whisper large-v3-turbo. Other options: NVIDIA Parakeet/Canary, and cloud APIs (Groq's hosted Whisper free tier, Google, Deepgram, AssemblyAI, OpenAI transcription models).

### Metrics

**Word Error Rate:**

$$\text{WER} = \frac{S + D + I}{N}$$

(substitutions + deletions + insertions over the number of reference words).

### Pipeline Features

- **Voice activity detection (VAD)** to skip silence.
- **Timestamps** (segment- and word-level).
- **Speaker diarization:** "who spoke when" (pyannote.audio, WhisperX).
- **Post-processing with an LLM:** punctuation, summaries, action items.

## Practice

### 🧪 Lab 1: Local Transcription

```python
from faster_whisper import WhisperModel
model = WhisperModel("small", device="cuda", compute_type="float16")   # or device="cpu", compute_type="int8"
segments, info = model.transcribe("lecture_es.mp3", vad_filter=True)
print(info.language)
for s in segments:
    print(f"[{s.start:6.1f} → {s.end:6.1f}] {s.text}")
```

Transcribe 5 minutes of Spanish and 5 minutes of English audio with `tiny`, `small`, and `large-v3-turbo`. Measure the WER (with `jiwer`) against a manual transcript, plus the speed.

### 🧪 Lab 2: Meeting Notes Pipeline

Transcribe a recording (of yourself or with consent) → diarize it → summarize it with an LLM into decisions and action items (JSON).

## Key Takeaways

- Whisper-style models give robust multilingual ASR, locally and for free.
- Measure WER; add VAD, timestamps, diarization, and LLM post-processing.

## References

- Radford, A. et al. (2022). *Robust Speech Recognition via Large-Scale Weak Supervision*. arXiv:2212.04356.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper), [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [WhisperX](https://github.com/m-bain/whisperX).
