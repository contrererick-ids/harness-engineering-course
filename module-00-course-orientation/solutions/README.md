# Module 0 — Solutions

> Attempt each exercise before reading this file.

## 03 · Hardware Assessment

### Capacity Planning (example: 6 GB VRAM)

Usable memory: $6 - 1.5 = 4.5$ GB.

- **Q4 (~4.5 bits/weight):** $P = \frac{4.5 \times 8}{4.5} = 8$B parameters → 7–8B models fit.
- **Q8 (8 bits/weight):** $P = \frac{4.5 \times 8}{8} = 4.5$B parameters → 3–4B models fit.

For 8 GB VRAM: Q4 ≈ 11.5B, Q8 ≈ 6.5B.

### Quiz

1. Each new token requires a full pass over the active weights, so the GPU spends most of its time *moving* weights from memory rather than computing. Throughput is bounded by bytes per second divided by bytes per token.
2. It does not fit entirely in VRAM. Runtimes like `llama.cpp`/Ollama offload some layers to system RAM and the CPU, which works but is much slower. Options: use a smaller model, use a more aggressive quantization (Q3), reduce the context length, or accept the slowdown.
3. The KV cache stores keys and values for every past token in every layer: memory grows linearly with context length (see Module 5).

## 04 · Commit Messages

1. `chore: add initial project files` (describe what *stuff* actually was)
2. `fix(rag): handle empty retrieval results`
3. Split into three commits:
   - `feat(module-03): add neural network exercises`
   - `docs: update README with module 3 instructions`
   - `docs: fix typo in module 2 README`
