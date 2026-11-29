# Hardware Requirements and Optimization

## Learning Objectives

- Predict whether a model fits and how fast it will run on given hardware.
- Optimize local inference on a laptop with 16 GB RAM and a consumer NVIDIA GPU.
- Understand other platforms (Apple Silicon, AMD, CPU-only) and when to rent GPUs.

## Theory

### Fit and Speed Estimates

$$\text{VRAM needed} \approx \text{weights (GB)} + \text{KV cache (GB)} + \text{overhead (0.5–1.5 GB)}$$

$$\text{decode tokens/s} \approx \frac{\text{effective memory bandwidth}}{\text{bytes read per token}}$$

Example: an RTX 4060 Laptop GPU (8 GB, ~256 GB/s) with an 8B model at Q4_K_M (~4.9 GB) gives a theoretical ceiling of ~50 tok/s; real numbers are typically 60–80% of that. If layers spill into system RAM (DDR5 at ~60–80 GB/s, shared with the CPU), the speed drops sharply.

### Practical Recommendations for Your Laptop (16 GB RAM, NVIDIA GPU)

| VRAM | Comfortable on GPU | Possible with offload |
|---|---|---|
| 4 GB | 1–4B at Q4 | 7–8B (slow) |
| 6 GB | 7–8B at Q4 (short context) | 12–14B (slow) |
| 8 GB | 7–8B at Q4–Q6 with 8–16k context | 12–14B at Q4 (partial offload) |

With 16 GB of system RAM, keep the total (model in RAM + OS + apps) below ~12 GB. Close browsers and other GPU-heavy apps while running models.

### Optimization Checklist

1. Update the NVIDIA drivers; confirm GPU use (`nvidia-smi`, `ollama ps`).
2. Choose the largest quant that **fits fully on the GPU**.
3. Set the context length to what you actually need (the KV cache grows linearly).
4. Enable flash attention and KV-cache quantization.
5. Plug in the laptop and use a high-performance power mode (laptop GPUs throttle on battery).
6. For MoE models (e.g., ~30B total / 3B active), offload the expert layers to the CPU and keep attention on the GPU (llama.cpp tensor-override options). They can run surprisingly fast given their size.
7. Use speculative decoding for extra speed.

### Other Platforms

- **Apple Silicon:** unified memory (up to 128+ GB) makes large models feasible; MLX framework.
- **AMD GPUs:** ROCm (Linux) or Vulkan backends in llama.cpp/LM Studio.
- **CPU-only:** small models (1–4B) are usable; memory bandwidth limits the speed.
- **Rent GPUs (💰):** RunPod, Vast.ai, Lambda, and cloud providers for 30B–70B+ models or fast fine-tuning.

## Practice

### 🧪 Lab: Hardware Report and Benchmarks (Assignment Part 1)

Using your hardware data from Module 0, predict the tokens/s for 3 models, then measure them with `llama-bench` or `ollama run --verbose`. Compare the predictions with the measurements and explain the gaps.

## Key Takeaways

- VRAM decides the fit; bandwidth decides the speed.
- Fit the model fully on the GPU, size the context deliberately, and quantize the KV cache.
- Rent GPUs only when the local hardware truly limits you.

## References

- NVIDIA GPU specifications (memory bandwidth); llama.cpp performance discussions.
- [Can I Run This LLM?](https://huggingface.co/spaces) style calculators on Hugging Face Spaces (verify their estimates).
