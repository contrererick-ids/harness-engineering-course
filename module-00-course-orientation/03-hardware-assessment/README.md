# Hardware Assessment

## Learning Objectives

- Identify your CPU, RAM, GPU, and VRAM.
- Understand why VRAM and memory bandwidth dominate local AI performance.
- Estimate which model sizes your machine can run.

## Theory

### What Matters for Local AI

Running a neural network means repeatedly multiplying huge weight matrices. For LLM inference, generating each token requires reading **every active weight** from memory once. As a result:

$$
\text{tokens/s} \approx \frac{\text{memory bandwidth (GB/s)}}{\text{model size in memory (GB)}}
$$

That is why **VRAM size** (does it fit?) and **memory bandwidth** (how fast?) matter more than raw compute for chat-style inference.

| Component | Typical role |
|---|---|
| GPU VRAM | Holds model weights + KV cache. The main limit |
| System RAM | Fallback when layers do not fit in VRAM (much slower) |
| CPU | Runs models when no GPU is available; fine for small models |
| Disk (SSD) | Model files are several GB each |

### Estimating Model Memory

$$
\text{Memory (GB)} \approx \frac{\text{parameters (billions)} \times \text{bits per weight}}{8} + \text{overhead}
$$

| Model size | FP16 (16-bit) | Q8 (8-bit) | Q4 (≈4.5-bit) |
|---|---|---|---|
| 1B | 2 GB | 1 GB | 0.6 GB |
| 3B | 6 GB | 3 GB | 1.8 GB |
| 7–8B | 16 GB | 8 GB | 4.5 GB |
| 14B | 28 GB | 14 GB | 8.5 GB |
| 32B | 64 GB | 32 GB | 19 GB |

Add about 10–30% for the KV cache and runtime overhead, more with long contexts. Quantization is covered in depth in Module 18.

### HP Victus Laptops

HP Victus laptops usually ship with an **NVIDIA GeForce RTX** GPU (commonly 4–8 GB VRAM, e.g., RTX 3050, 4050, 4060) or, in some configurations, an AMD Radeon GPU. With **16 GB RAM** and a 6–8 GB GPU you can typically run:

- 7–8B models at Q4 comfortably on the GPU.
- 12–14B models at Q4 with partial CPU offload (slower).
- Stable Diffusion-class image models (SD 1.5, SDXL with optimizations).

Confirm your actual hardware in the lab below before relying on these estimates.

## Practice

### 🧪 Lab 1: Identify Your Hardware (Windows)

```powershell
# CPU and RAM
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB, 1)
# GPUs (integrated + discrete)
Get-CimInstance Win32_VideoController | Select-Object Name, DriverVersion
# NVIDIA details (if available)
nvidia-smi
```

You can also open **Task Manager → Performance → GPU 1** to see "Dedicated GPU memory".

### 🧪 Lab 2: Verify GPU Access from WSL2

```bash
nvidia-smi   # Should show the same GPU inside WSL2
```

If it fails, update the NVIDIA driver on Windows (the Windows driver provides CUDA to WSL; **do not** install a Linux display driver inside WSL).

### ✍️ Exercise: Capacity Planning

Using your VRAM, compute the largest model (in billions of parameters) you can fully load at Q4 and at Q8, leaving 1.5 GB for overhead. Show your formula.

### ❓ Quiz

1. Why does token generation speed depend mostly on memory bandwidth?
2. A 14B model at Q4 needs ~8.5 GB. Your GPU has 6 GB. What happens, and what are your options?
3. Why does a longer context window increase memory use?

## Key Takeaways

- VRAM decides *what fits*; bandwidth decides *how fast it runs*.
- Quantization trades a little quality for big memory savings.
- Measure your hardware; don't guess.

## References

- [NVIDIA-SMI documentation](https://developer.nvidia.com/nvidia-system-management-interface)
- [LLM inference memory estimation (Hugging Face blog)](https://huggingface.co/docs/transformers/main/en/llm_tutorial_optimization)
