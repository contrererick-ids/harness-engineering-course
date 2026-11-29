# Image Prompting

## Learning Objectives

- Write structured image prompts (subject, composition, style, lighting, medium).
- Iterate systematically with seeds, variations, and references.
- Adapt prompting to different model types.

## Theory

### Prompt Structure

```
[Subject + action] + [setting/context] + [composition/camera] + [style/medium] + [lighting/color] + [details/constraints]
```

Example:

> An infographic poster explaining the transformer architecture: a vertical stack of labeled blocks ("Embedding", "Multi-Head Attention", "Feed-Forward", "Output"), arrows showing data flow, a clean flat vector style, navy and orange palette, white background, large bold title "How Transformers Work" at the top, generous spacing, no extra text.

### Model Differences

| Model type | Prompting style |
|---|---|
| LLM-integrated generators (ChatGPT, Gemini) | Natural-language descriptions; conversational edits ("make the title bigger") |
| Diffusion models with T5 encoders (FLUX, SD3) | Descriptive sentences work well |
| Older CLIP-based models (SD 1.5/SDXL) | Keyword lists, weights `(word:1.3)`, negative prompts |

### Techniques

- **Seeds:** fix the seed to change one variable at a time.
- **Reference images:** style references, image prompts, ControlNet (pose, depth, edges), IP-Adapter.
- **Aspect ratio** matching the use (16:9 slides, 9:16 stories, 1:1 posts).
- **Text in images:** quote the exact text; keep it short; use models known for good text rendering.
- **Consistency across images:** a reusable style block; a character reference sheet; LoRAs for open models.
- **Ask an LLM to expand your idea** into a detailed prompt, then edit it.

## Practice

### 🧪 Lab: Prompt Iteration Log

Choose a goal image (e.g., the module assignment's study poster). Iterate through at least 8 versions, changing one aspect at a time. Log each prompt, seed, change, and result. Summarize which changes mattered most.

## Key Takeaways

- Structured prompts: subject, setting, composition, style, lighting, constraints.
- Iterate one variable at a time with fixed seeds.
- Adapt the style to the model's text encoder and interface.

## References

- Provider prompting guides (OpenAI image generation, Gemini/Imagen, Midjourney docs, Black Forest Labs FLUX guides).
- Oppenlaender, J. (2022). *A Taxonomy of Prompt Modifiers for Text-To-Image Generation*. arXiv:2204.13988.
