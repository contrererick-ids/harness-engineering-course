# Video Generation

## Learning Objectives

- Explain how text-to-video and image-to-video models work.
- Use current video generation tools within free tiers.
- Recognize the limitations and the ethical issues (deepfakes).

## Theory

### How It Works

Video diffusion transformers operate on **spatiotemporal latent patches** (Sora-style "visual patches"), conditioned on text and/or images. Challenges: temporal consistency, physics, long durations, and enormous compute. Some systems generate synchronized audio as well.

### Tools (Snapshot; Verify Access and Limits)

| Tool | Access |
|---|---|
| Google Veo (in Gemini / Flow / AI Studio) | Limited free access + paid |
| OpenAI Sora | App/ChatGPT plans, region-limited |
| Runway, Kling, Luma Dream Machine, Pika, Hailuo (MiniMax) | Free credits + paid |
| Open models: Wan, HunyuanVideo, LTX-Video, CogVideoX | Local (high VRAM; some quantized versions fit 8–12 GB) or Colab |

### Prompting Video

Describe the **subject + action + camera movement + style + duration**: "Slow dolly-in on a laptop screen showing a glowing attention heatmap, soft studio lighting, shallow depth of field, 5 seconds." Image-to-video (animate a still) gives more control.

### Limitations and Ethics

Artifacts (hands, text, physics), short clips, and cost. **Deepfakes:** never generate realistic videos of real people without consent. Disclosure laws are emerging (e.g., EU AI Act transparency obligations; Module 22). Use provenance metadata where available.

## Practice

### 🧪 Lab: Teaser Video (Assignment Part 4)

Create a 15–30 second teaser for your podcast: generate 2–4 short clips with a free-tier tool (or an open model such as LTX-Video on Colab), and/or animate your poster (image-to-video). Edit them together with `ffmpeg` and add your podcast audio:

```bash
ffmpeg -i teaser.mp4 -i podcast_intro.mp3 -c:v copy -c:a aac -shortest final_teaser.mp4
```

## Key Takeaways

- Video models are spatiotemporal diffusion transformers: impressive, but short and costly.
- Image-to-video gives more control; open models need significant VRAM.
- Consent and disclosure are non-negotiable for realistic people.

## References

- OpenAI (2024). *Video generation models as world simulators* (Sora technical report).
- Wan Team (2025). *Wan: Open and Advanced Large-Scale Video Generative Models*. arXiv:2503.20314.
- Blattmann, A. et al. (2023). *Stable Video Diffusion*. arXiv:2311.15127.
