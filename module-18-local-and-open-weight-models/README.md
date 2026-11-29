# Module 18: Local and Open-Weight Models

**Estimated effort:** 12 hours · **Prerequisites:** Modules 0.03, 5, 10

## Overview

Running models on your own hardware gives you privacy, offline access, zero marginal cost, and full control. This module covers the open-weight ecosystem, the Hugging Face Hub, quantization in depth, the main local runtimes (Ollama, LM Studio, llama.cpp), hardware optimization for a laptop like your HP Victus (16 GB RAM + an NVIDIA GPU), and integrating local models into your applications through OpenAI-compatible APIs.

## Learning Objectives

- Navigate open-weight model families, sizes, licenses, and variants.
- Find, evaluate, and download models from the Hugging Face Hub.
- Explain quantization formats (GGUF k-quants, GPTQ, AWQ, EXL2, FP8) and their trade-offs.
- Run and customize models with Ollama, LM Studio, and llama.cpp.
- Size and tune models for your hardware (GPU offload, context length, KV-cache quantization).
- Integrate local models into apps, agents, coding tools, and RAG systems.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Open-Weight Model Ecosystem](01-open-weight-model-ecosystem/) | 📖 |
| 02 | [Hugging Face Hub](02-hugging-face-hub/) | 📖 🧪 |
| 03 | [Quantization](03-quantization/) | 📖 🧪 |
| 04 | [Ollama](04-ollama/) | 🧪 |
| 05 | [LM Studio](05-lm-studio/) | 🧪 |
| 06 | [llama.cpp](06-llama-cpp/) | 🧪 |
| 07 | [Hardware Requirements and Optimization](07-hardware-requirements-and-optimization/) | 📖 🧪 |
| 08 | [Local Model APIs and Integration](08-local-model-apis-and-integration/) | 🧪 |

## 🛠️ Module Assignment: Your Private AI Stack

In `submissions/module-18-local-and-open-weight-models/`:

1. **Benchmark** at least 5 local models (different families/sizes/quantizations) on your laptop: tokens/s (prompt processing and generation), VRAM/RAM use, and quality on a 30-question eval (reuse Module 16), with a Pareto chart.
2. **Configure** a recommended setup: a chat model, a coding model, an embedding model, and a small fast model for routing, with justified choices.
3. **Integrate** them: run your Module 12 RAG system and Module 13 agent fully locally, and configure one coding assistant (Continue, Cline, Aider, or OpenCode) with your local model.
4. **Report:** where local models are good enough vs. where you still need cloud models.

## Recommended Resources

- [Ollama docs](https://github.com/ollama/ollama/tree/main/docs); [LM Studio docs](https://lmstudio.ai/docs); [llama.cpp repository](https://github.com/ggml-org/llama.cpp).
- Hugging Face Hub documentation; r/LocalLLaMA community (useful but verify claims).
- Dettmers, T. et al. (2022). *LLM.int8()*; Frantar, E. et al. (2022). *GPTQ*; Lin, J. et al. (2023). *AWQ*.

## Solutions

See [solutions/](solutions/).
