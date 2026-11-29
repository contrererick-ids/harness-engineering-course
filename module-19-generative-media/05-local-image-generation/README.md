# Local Image Generation

## Learning Objectives

- Install and use ComfyUI on Windows with an NVIDIA GPU.
- Run SDXL, FLUX-family, and other open models within your VRAM limits.
- Build reusable node workflows, and use LoRAs.

## Practice

### 🧪 Lab 1: Install ComfyUI

Download the **ComfyUI portable package for Windows (NVIDIA)** or ComfyUI Desktop from the official GitHub/website, extract it, and run it. Put the models in `ComfyUI/models/checkpoints` (or the appropriate subfolders) and open the web UI.

Model suggestions by VRAM (verify the current versions and licenses):

| VRAM | Models |
|---|---|
| 4–6 GB | SD 1.5 fine-tunes, SDXL Turbo/Lightning variants (with low-VRAM flags), quantized FLUX (GGUF Q4) |
| 8 GB | SDXL comfortably; FLUX schnell/dev in quantized (GGUF/FP8) form |
| 12 GB+ | FLUX/SD3.5/Qwen-Image at higher precision |

Read the license: some models restrict commercial use (e.g., FLUX.1 [dev] is non-commercial; [schnell] is Apache 2.0).

### 🧪 Lab 2: Workflows

1. Load the default text-to-image workflow; generate images; change the sampler, steps, CFG, and seed.
2. Build an img2img workflow and an inpainting workflow.
3. Add a LoRA (style) from a trusted source and compare the outputs.
4. Save the workflows as JSON in your submission folder (they are reproducible artifacts).

### 🧪 Lab 3: Python with `diffusers`

```python
import torch
from diffusers import AutoPipelineForText2Image
pipe = AutoPipelineForText2Image.from_pretrained("stabilityai/sdxl-turbo", torch_dtype=torch.float16, variant="fp16").to("cuda")
pipe.enable_model_cpu_offload()            # helps on low-VRAM GPUs
img = pipe("a minimalist poster of a neural network, flat vector style", num_inference_steps=4, guidance_scale=0.0).images[0]
img.save("poster.png")
```

Check the model's license on its Hugging Face page before use.

### ⚠️ Safety

Only download models, LoRAs, and custom nodes from trusted sources. Prefer `.safetensors`. ComfyUI custom nodes run arbitrary Python code.

## Key Takeaways

- ComfyUI + open models = private, free, controllable image generation.
- Quantized models and offloading make FLUX-class models usable on laptops.
- Workflows are reproducible artifacts; review licenses and custom-node code.

## References

- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) and the ComfyUI examples repository.
- Hugging Face `diffusers` documentation.
