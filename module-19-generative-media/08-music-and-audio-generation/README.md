# Music and Audio Generation

## Learning Objectives

- Describe approaches to music and sound generation.
- Generate music and sound effects with free and open tools.
- Understand the copyright landscape for AI music.

## Theory

### Approaches

- **Token-based:** audio codec tokens modeled by transformers (MusicLM, MusicGen, Suno/Udio-style systems).
- **Diffusion in latent audio space:** Stable Audio, AudioLDM.
- **Symbolic (MIDI) generation:** generate notes, then render them with instruments (good for editability).

### Tools (Examples)

| Tool | Access | Use |
|---|---|---|
| Suno, Udio | Free tiers + paid | Full songs with vocals |
| Stable Audio | Free tier / open model (Stable Audio Open) | Music loops, sound effects |
| Meta MusicGen / AudioCraft | Open source, local | Instrumental music from text; melody conditioning |
| ElevenLabs Sound Effects, others | Freemium | Sound effects |

### Copyright

Major record labels have sued AI music companies over training data, and several have since moved toward licensing deals. Check each tool's terms on **ownership and commercial use** (free tiers often prohibit commercial use). Purely AI-generated works may not be copyrightable.

## Practice

### 🧪 Lab: Background Music (Assignment Part 1)

Generate a 2-minute background track for your podcast with MusicGen locally (Colab if your VRAM is limited) and with one free-tier service. Compare them, choose one, and document its license.

```python
from transformers import pipeline
synth = pipeline("text-to-audio", "facebook/musicgen-small")
music = synth("calm lo-fi beat for a study podcast, soft piano, 80 bpm", forward_params={"do_sample": True})
```

## Key Takeaways

- Music generation uses codec-token transformers and latent diffusion.
- Open models (MusicGen, Stable Audio Open) run locally; commercial tools produce full songs.
- Check the license and ownership terms before publishing.

## References

- Copet, J. et al. (2023). *Simple and Controllable Music Generation* (MusicGen). arXiv:2306.05284.
- Evans, Z. et al. (2024). *Stable Audio Open*. arXiv:2407.14358.
