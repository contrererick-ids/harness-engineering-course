# Context Windows and KV Cache

## Learning Objectives

- Define the context window and what consumes it.
- Compute KV cache memory for a given model and context length.
- Explain long-context challenges: cost, "lost in the middle", and effective context.

## Theory

### The Context Window

The **context window** is the maximum number of tokens the model can process at once: system prompt + conversation history + documents + tool results + the output being generated. Typical sizes in 2025–26 ranged from 128k to 1M+ tokens for frontier models. Always check the current limits per model.

Everything the model "knows" about your conversation must be inside the window. **LLMs have no memory between calls**; chat apps resend the history each time (Module 8).

### The KV Cache

During decoding, the keys and values of previous tokens don't change, so they are cached instead of recomputed:

$$\text{KV bytes} = 2\times n_\text{layers}\times n_\text{kv\_heads}\times d_\text{head}\times T\times\text{bytes per value}\times\text{batch}$$

Example: Llama-3-8B (32 layers, 8 KV heads, $d_\text{head} = 128$, BF16) at $T = 128{,}000$:

$$2\times32\times8\times128\times128{,}000\times2 \approx 16.8\text{ GB}$$

That is more than the 16 GB of weights. The KV cache is why long context is expensive, and why GQA/MQA/MLA and KV-cache quantization matter.

### Costs of Long Context

- **Compute:** attention is $O(T^2)$ in prefill.
- **Memory:** the KV cache grows linearly with $T$ and batch size.
- **Price:** APIs charge per input token, so a 200k-token prompt on every call adds up fast. Prompt caching (Module 10) reduces this.
- **Latency:** TTFT grows with prompt length.

### Effective vs. Advertised Context

- **Lost in the middle** (Liu et al., 2023): models recall information at the start and end of the context better than in the middle.
- **Needle-in-a-haystack** tests are easy; multi-hop reasoning over long context (RULER, NoLiMa, LongBench, multi-needle tests) is much harder.
- **Context rot:** performance can degrade as irrelevant context accumulates, a key motivation for **context engineering** (Module 8).

### Approaches to Very Long Context

- Positional extensions (RoPE scaling, YaRN; subtopic 4.06).
- Sparse/sliding-window attention; hybrid architectures with state-space or linear-attention layers.
- Ring attention and sequence parallelism for training.
- **Retrieval (RAG)** instead of stuffing everything in (Module 12).
- **Summarization/compaction** of old history (Module 8).

## Practice

### 🧪 Lab 1: KV Cache Calculator

Write a function `kv_cache_gb(config, T, batch, dtype_bytes)` that reads a Hugging Face `config.json` (`num_hidden_layers`, `num_key_value_heads`, `head_dim` or `hidden_size/num_attention_heads`). Compute the cache size for three open models at 8k, 32k, and 128k. Which ones fit on your GPU with the weights?

### 🧪 Lab 2: Needle in a Haystack

Using a free-tier chat model with a long context (or a local model with 32k context via Ollama), hide a fact ("The secret code is 7-ALPHA-93") at depths of 0%, 25%, 50%, 75%, and 100% in filler text of 4k, 16k, and 32k tokens. Ask for the code, and plot a recall heatmap. Then repeat with a harder variant that requires combining two needles.

### ✍️ Exercises

1. Compute the KV cache of a model with 80 layers, 8 KV heads, $d_\text{head} = 128$, FP16, at 32k tokens, batch 4.
2. Why does GQA reduce the KV cache but not the model's FLOPs per token by the same factor?

## Key Takeaways

- The context window is the model's entire working memory for a request.
- The KV cache can exceed the weights' memory at long contexts.
- Advertised context ≠ effective context; test before relying on it.

## References

- Liu, N. F. et al. (2023). *Lost in the Middle: How Language Models Use Long Contexts*. arXiv:2307.03172.
- Hsieh, C.-P. et al. (2024). *RULER: What's the Real Context Size of Your Long-Context Language Models?* arXiv:2404.06654.
- Pope, R. et al. (2022). *Efficiently Scaling Transformer Inference*. arXiv:2211.05102.
