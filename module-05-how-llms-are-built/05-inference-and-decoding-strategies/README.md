# Inference and Decoding Strategies

## Learning Objectives

- Explain the autoregressive generation loop and its prefill/decode phases.
- Apply greedy, beam search, temperature, top-k, top-p, and min-p sampling.
- Use repetition penalties, stop sequences, and constrained decoding.
- Understand speculative decoding and serving optimizations.

## Theory

### The Generation Loop

```
prompt ─► [prefill: process all prompt tokens in parallel, fill KV cache]
       ─► loop: [decode one token] ─► sample ─► append ─► until stop token / max_tokens
```

- **Prefill** is compute-bound and parallel. It determines **time to first token (TTFT)**.
- **Decode** is memory-bandwidth-bound and sequential. It determines **tokens per second**.

### Decoding Strategies

| Strategy | How | Use |
|---|---|---|
| Greedy | $\arg\max$ each step | Deterministic. Can loop or be bland |
| Beam search | Keep the top-$b$ partial sequences | Translation/ASR; poor for open-ended chat |
| Temperature $T$ | $\mathrm{softmax}(z/T)$ | $T\to0$ approaches greedy; $T>1$ is more random |
| Top-k | Sample among the $k$ most likely tokens | Cuts the long tail |
| **Top-p (nucleus)** | Sample from the smallest set with cumulative prob ≥ $p$ | Adapts to model confidence |
| Min-p | Keep tokens with $p\ge p_\text{min}\cdot p_\text{max}$ | Popular in local inference |

**Practical defaults:** factual tasks, extraction, code → low temperature (0–0.3). Creative writing → 0.7–1.0 with top-p 0.9–0.95. Note: some reasoning models fix or ignore sampling parameters, so check the provider docs.

**Why sampling instead of maximization?** Human text is not the most probable text. Maximizing likelihood produces repetitive, degenerate output (Holtzman et al., 2019).

### Other Controls

- **Repetition / frequency / presence penalties:** downweight tokens that already appeared.
- **Stop sequences:** end generation at specific strings.
- **max_tokens:** hard cap on output length (and cost).
- **Logit bias:** force or forbid specific tokens.
- **Seed:** reproducibility (best-effort on most APIs).
- **Logprobs:** return token probabilities, useful for confidence estimation and classification.

### Constrained and Structured Decoding

Restrict the tokens allowed at each step so the output matches a grammar or JSON schema (Outlines, llama.cpp grammars, XGrammar, provider "structured outputs"). This guarantees valid JSON (Module 10).

### Determinism Caveat

Even at temperature 0, outputs can vary across calls because of batching and floating-point non-associativity on GPUs. Design systems that tolerate variation.

### Serving Optimizations

- **Continuous batching** (vLLM, TGI, SGLang): add and remove requests from the batch at every step.
- **PagedAttention:** manage the KV cache in pages like virtual memory.
- **Quantization:** INT8/INT4/FP8 weights (Module 18).
- **Speculative decoding:** a small *draft* model proposes $k$ tokens and the large model verifies them in one parallel pass. Accept/reject sampling preserves the large model's exact distribution, giving 2–3× speedups. Variants include Medusa, EAGLE, and multi-token prediction heads.
- **Prefix caching:** reuse the KV cache for repeated prompt prefixes. Providers expose this as **prompt caching** (Module 10).

## Practice

### 🧪 Lab 1: Decoding Playground

Using `gpt2` or `Qwen2.5-0.5B-Instruct` with Hugging Face `generate`, produce continuations of the same prompt with greedy, beam (5), temperature (0.3, 0.7, 1.2), top-k (50), top-p (0.9), and min-p (0.05). Measure **distinct-2** (unique bigrams / total bigrams) for each, and rate the quality.

### 🧪 Lab 2: Implement Speculative Decoding

Implement a simplified greedy speculative decoding with a draft model (`Qwen2.5-0.5B-Instruct`) and a target model (`Qwen2.5-1.5B-Instruct`). Measure the acceptance rate and speedup for $k\in\{2,4,8\}$. Verify that the outputs match the target model's greedy output exactly.

### 🧪 Lab 3: Logprobs as Confidence

Use a model that exposes logprobs (local Hugging Face model, or a free API that supports them) to classify 50 sentiment examples by comparing $P(\text{"positive"})$ and $P(\text{"negative"})$. Plot a reliability diagram.

### ✍️ Exercises

1. Given probabilities $(0.5, 0.2, 0.15, 0.1, 0.05)$, which tokens survive top-p = 0.8? Top-k = 2? Min-p = 0.25?
2. Why is decode memory-bound while prefill is compute-bound?

## Key Takeaways

- Generation = prefill (parallel) + decode (sequential).
- Temperature/top-p control the randomness–quality trade-off; choose them per task.
- Speculative decoding, batching, and caching are how providers serve LLMs cheaply.

## References

- Holtzman, A. et al. (2019). *The Curious Case of Neural Text Degeneration*. arXiv:1904.09751.
- Leviathan, Kalman & Matias (2022). *Fast Inference from Transformers via Speculative Decoding*. arXiv:2211.17192.
- Kwon, W. et al. (2023). *Efficient Memory Management for LLM Serving with PagedAttention* (vLLM). arXiv:2309.06180.
- Hugging Face blog: *How to generate text: using different decoding methods*.
