# Text-to-Speech and Voice Cloning

## Learning Objectives

- Explain how neural TTS works (acoustic models, vocoders, codec language models).
- Generate speech with local and cloud TTS.
- Understand voice cloning, its risks, consent, and the legal safeguards.

## Theory

### Architectures

1. **Two-stage:** text → acoustic features (mel spectrogram) → **vocoder** (HiFi-GAN) → waveform (Tacotron, FastSpeech, VITS).
2. **Codec language models:** text → discrete audio tokens (EnCodec/SoundStream codecs) predicted by a transformer → decoded audio (VALL-E style). They enable **zero-shot voice cloning** from a few seconds of reference audio.
3. **Flow-matching / diffusion TTS** and **speech-native LLMs** (end-to-end voice assistants).

### Tools (Examples; Verify Licenses)

| Tool | Type | Notes |
|---|---|---|
| **Piper** | Local, fast, lightweight | Many voices incl. Spanish; great for offline use |
| **Kokoro** | Local, small, high quality | Open weights (check the license) |
| Coqui XTTS-v2, F5-TTS, Chatterbox, others | Local, cloning-capable | Check the licenses (some are non-commercial) |
| ElevenLabs 💰 (free tier) | Cloud | High quality, voice design, consent requirements for cloning |
| OpenAI, Google, Azure, AWS TTS | Cloud APIs | Production-grade; free tiers on some |
| Edge/OS built-in voices | Local | Free, decent quality |

### Ethics and Law of Voice Cloning

- Cloning a voice **without consent** can violate publicity/personality rights, fraud laws, and platform terms. Voice-cloning scams are widespread.
- Reputable services require **consent verification** and add watermarks or detection.
- In this course: **only clone your own voice** (or someone's with documented consent), and **disclose** synthetic speech.

## Practice

### 🧪 Lab 1: Local TTS

Generate the same Spanish and English paragraph with Piper and Kokoro (or another local model). Rate the naturalness (MOS-style 1–5, by you and two friends) and measure the real-time factor.

### 🧪 Lab 2: Two-Voice Podcast (Assignment Part 1)

Write a script with two speakers (an LLM-generated draft that you edit), synthesize each line with a different voice, and concatenate them with `pydub`/`ffmpeg`, adding short pauses.

## Key Takeaways

- Neural TTS ranges from fast local voices to zero-shot cloning codec models.
- Use consent, disclosure, and licensed voices only.

## References

- Wang, C. et al. (2023). *Neural Codec Language Models are Zero-Shot Text to Speech Synthesizers* (VALL-E). arXiv:2301.02111.
- Kim, J. et al. (2021). *VITS*. arXiv:2106.06103.
- [Piper](https://github.com/OHF-Voice/piper1-gpl); Kokoro model card on Hugging Face.
- US FTC guidance on voice cloning fraud.
