# Quantization

## Learning Objectives

- Explain integer quantization mathematically.
- Compare GGUF k-quants, GPTQ, AWQ, EXL2, bitsandbytes, and FP8.
- Choose a quantization level for a given hardware and quality target.

## Theory

### Basic Idea

Map high-precision weights to low-bit integers with a scale (and optionally a zero point):

$$q = \mathrm{round}\left(\frac{w}{s}\right) + z,\qquad \hat w = s(q - z)$$

**Per-block** quantization (e.g., blocks of 32–256 weights, each with its own scale) limits the error from outliers. Quantizing activations as well (W8A8) speeds up compute; weight-only quantization mainly saves memory and bandwidth, and bandwidth is what dominates decode speed (Module 0.03).

### Formats

| Format | Ecosystem | Notes |
|---|---|---|
| **GGUF** (llama.cpp k-quants: Q2_K … Q8_0; i-quants IQ2–IQ4) | llama.cpp, Ollama, LM Studio | CPU+GPU hybrid inference; the most popular format for local use |
| **GPTQ** | Transformers, vLLM, ExLlama | Second-order (Hessian-based) post-training quantization |
| **AWQ** | vLLM, TGI, Transformers | Activation-aware: protects salient weights |
| **EXL2/EXL3** | ExLlamaV2/V3 | Mixed bit rates; fast on NVIDIA GPUs |
| **bitsandbytes** (NF4/int8) | Transformers, QLoRA | Convenient for training/fine-tuning |
| **FP8 / FP4 (MXFP4, NVFP4)** | Modern GPUs, vLLM, TensorRT-LLM | Near-lossless 8-bit; 4-bit float on the newest hardware |

### Quality vs. Size (GGUF Rule of Thumb)

| Quant | Bits/weight (approx.) | Quality |
|---|---|---|
| Q8_0 | 8.5 | ≈ lossless |
| Q6_K | 6.6 | Excellent |
| Q5_K_M | 5.7 | Very good |
| **Q4_K_M** | 4.8 | **Good default** |
| Q3_K_M | 3.9 | Noticeable loss |
| Q2_K / IQ2 | 2.6–3 | Significant loss; only for very large models |

Larger models tolerate aggressive quantization better: a 14B model at Q4 often beats a 7B model at Q8 of the same family. Measure on *your* tasks, through perplexity and evals.

### KV-Cache Quantization

Quantizing the KV cache to 8-bit (or 4-bit) roughly halves (or quarters) the memory for long contexts, with small quality losses (llama.cpp `--cache-type-k q8_0`; supported in Ollama via an environment variable).

## Practice

### 🧪 Lab 1: Quantize a Tensor

Implement per-block absmax int4/int8 quantization in NumPy for a random 4096×4096 matrix. Measure the reconstruction error (MSE) vs. block size and bit width.

### 🧪 Lab 2: Quantization Ladder

Run the same 7–8B model at Q8_0, Q6_K, Q4_K_M, and Q3_K_M (download the GGUF files). Measure the tokens/s, memory, and quality on 20 questions + perplexity (`llama-perplexity` on a text sample). Plot the quality vs. size.

## Key Takeaways

- Quantization trades precision for memory and speed; Q4_K_M is a good default for local use.
- Bigger models quantized beat smaller models at full precision (within reason).
- The KV cache can be quantized too for long contexts.

## References

- Frantar, E. et al. (2022). *GPTQ*. arXiv:2210.17323.
- Lin, J. et al. (2023). *AWQ*. arXiv:2306.00978.
- Dettmers, T. et al. (2022). *LLM.int8()*. arXiv:2208.07339.
- llama.cpp docs on quantization types; Maarten Grootendorst, *A Visual Guide to Quantization*.
