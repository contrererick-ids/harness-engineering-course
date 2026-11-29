# Image Editing and Inpainting

## Learning Objectives

- Perform inpainting, outpainting, and instruction-based edits.
- Use structural control (ControlNet) and upscaling.
- Combine AI editing with traditional tools.

## Theory

### Editing Modes

| Mode | Description | Tools |
|---|---|---|
| **Inpainting** | Regenerate a masked region | Photoshop Generative Fill, ComfyUI, SD/FLUX fill models |
| **Outpainting** | Extend the image beyond its borders | Same tools |
| **Instruction editing** | "Remove the cup", "make it sunset" | ChatGPT/Gemini image editing, FLUX Kontext, Qwen-Image-Edit |
| **Image-to-image** | Restyle using the input as a starting point (denoising strength) | SD/FLUX img2img |
| **ControlNet** | Condition on edges, depth, pose, segmentation | ComfyUI/diffusers |
| **Upscaling / restoration** | Increase resolution; fix faces | Real-ESRGAN, SUPIR, tile upscalers |
| **Background removal** | Segment the subject | rembg, SAM-based tools |

**Denoising strength** in img2img: low (0.2–0.4) keeps the structure; high (0.7–0.9) reimagines the image.

## Practice

### 🧪 Lab 1: Conversational Editing

With a free tool (ChatGPT, Gemini, or Copilot), take one of your photos (no other people without consent) and perform 5 sequential edits. Note where identity or details drift.

### 🧪 Lab 2: Inpainting and ControlNet Locally

In ComfyUI (subtopic 05), (a) inpaint an object out of an image, (b) generate an image with a ControlNet from a pose or edge map, and (c) upscale the result 2×.

## Key Takeaways

- Instruction editing is the easiest option; masks and ControlNet give precise control.
- Denoising strength controls how much changes.
- Combine AI edits with traditional tools for professional results.

## References

- Zhang, L. et al. (2023). *Adding Conditional Control to Text-to-Image Diffusion Models* (ControlNet). arXiv:2302.05543.
- Brooks, T. et al. (2022). *InstructPix2Pix*. arXiv:2211.09800.
- Hugging Face `diffusers` documentation: inpainting, ControlNet.
