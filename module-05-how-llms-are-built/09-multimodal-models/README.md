# Multimodal Models

## Learning Objectives

- Explain how images, audio, and video are converted into tokens or embeddings.
- Describe CLIP-style contrastive pretraining and vision-language model architectures.
- Understand native multimodal and any-to-any models.

## Theory

### Vision Transformers (ViT, Dosovitskiy et al., 2020)

Split an image into patches (e.g., 16×16 pixels), flatten each one, project it linearly to $d$ dimensions, add position embeddings, and run a transformer encoder. **An image becomes a sequence of patch tokens.** A 224×224 image with 16×16 patches gives 196 tokens.

### CLIP (Radford et al., 2021)

Train an image encoder and a text encoder jointly on 400M image–caption pairs with a **contrastive** loss. Matching pairs get high cosine similarity and mismatched pairs low:

$$\mathcal L = -\frac1N\sum_i\log\frac{\exp(\mathrm{sim}(I_i,T_i)/\tau)}{\sum_j\exp(\mathrm{sim}(I_i,T_j)/\tau)}\quad(+\text{symmetric term})$$

Results: zero-shot image classification ("a photo of a {label}"), image search, and the text encoder used to condition early text-to-image models (Module 19). SigLIP replaces softmax with a sigmoid loss.

### Vision-Language Models (VLMs)

Common architecture (LLaVA, Qwen-VL, many open VLMs):

```
image ─► Vision encoder (ViT/SigLIP) ─► Projector (MLP) ─► "visual tokens" ─┐
                                                                            ├─► LLM decoder ─► text
text prompt ─────────────────────────────────────────────► text tokens ────┘
```

Training: (1) align the projector on caption data; (2) instruction-tune on visual Q&A.

**Native multimodal models** (e.g., Gemini, GPT-4o-style models) are trained on interleaved multimodal data from the start and can input and output several modalities.

### Audio

- **Speech-to-text:** Whisper (encoder-decoder on log-mel spectrograms).
- **Audio tokens:** neural codecs (EnCodec, SoundStream) turn audio into discrete tokens that a transformer can model, enabling speech-to-speech voice assistants with low latency (Module 19).

### Video

Video = frames over time. Models sample frames or use spatiotemporal patches. Long videos consume enormous token budgets.

### Image Token Costs

Images consume context tokens, often hundreds to thousands each depending on resolution and the provider's tiling scheme. Resize images before sending them through an API to control cost.

### Limitations

Counting objects, reading small text, spatial reasoning, fine-grained charts, and hallucinating details not present in the image.

## Practice

### 🧪 Lab 1: Zero-Shot CLIP

```python
from transformers import CLIPModel, CLIPProcessor
from PIL import Image
import requests, torch
model = CLIPModel.from_pretrained("openai/clip-vit-base-patch32"); proc = CLIPProcessor.from_pretrained("openai/clip-vit-base-patch32")
img = Image.open(requests.get("http://images.cocodataset.org/val2017/000000039769.jpg", stream=True).raw)
labels = ["a photo of cats", "a photo of a dog", "a photo of a remote control", "a photo of a car"]
inp = proc(text=labels, images=img, return_tensors="pt", padding=True)
print(model(**inp).logits_per_image.softmax(-1))
```

Build a mini image search engine over 100 of your own photos using CLIP embeddings.

### 🧪 Lab 2: VLM Stress Test

Using free tiers (Claude, ChatGPT, Gemini) or a local VLM (e.g., a Qwen-VL or Gemma vision model via Ollama), test 10 images: a chart, a handwritten note, a crowded scene (count people), a screenshot of code, a math diagram, and a meme. Document the successes and failures in a comparison table.

### ✍️ Exercises

1. How many patch tokens does a 336×336 image produce with 14×14 patches?
2. Why does contrastive training need large batch sizes?

## Key Takeaways

- Every modality can become a sequence of tokens or embeddings for a transformer.
- CLIP aligned images and text in one embedding space.
- VLMs bolt a vision encoder onto an LLM; native multimodal models train jointly.

## References

- Dosovitskiy, A. et al. (2020). *An Image is Worth 16x16 Words*. arXiv:2010.11929.
- Radford, A. et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision* (CLIP). arXiv:2103.00020.
- Liu, H. et al. (2023). *Visual Instruction Tuning* (LLaVA). arXiv:2304.08485.
- Radford, A. et al. (2022). *Robust Speech Recognition via Large-Scale Weak Supervision* (Whisper).
