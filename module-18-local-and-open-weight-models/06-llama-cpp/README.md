# llama.cpp

## Learning Objectives

- Build or download llama.cpp with GPU support.
- Use `llama-cli`, `llama-server`, and benchmarking tools.
- Tune performance flags and convert models to GGUF.

## Theory

**llama.cpp** is the C/C++ inference engine underneath much of the local ecosystem (Ollama and LM Studio build on it or on its GGML library). Using it directly gives you maximum control and the newest features first.

## Practice

### 🧪 Lab 1: Get llama.cpp

Download a prebuilt release with CUDA support for Windows from the GitHub releases page, or build it in WSL:

```bash
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
cmake -B build -DGGML_CUDA=ON && cmake --build build --config Release -j
```

### 🧪 Lab 2: Run and Serve

```bash
./build/bin/llama-cli -m models/qwen2.5-7b-instruct-q4_k_m.gguf -ngl 99 -c 8192 -cnv
./build/bin/llama-server -m models/qwen2.5-7b-instruct-q4_k_m.gguf -ngl 99 -c 16384 --port 8080 -fa on
# OpenAI-compatible API at http://localhost:8080/v1; built-in web UI at http://localhost:8080
```

Key flags: `-ngl` (layers offloaded to the GPU), `-c` (context), `-fa` (flash attention), `--cache-type-k/--cache-type-v` (KV-cache quantization), `-t` (CPU threads), `--jinja` (use the model's chat template), and `-md` (draft model for speculative decoding). Flag spellings change between versions, so check `--help`.

### 🧪 Lab 3: Benchmark

```bash
./build/bin/llama-bench -m models/qwen2.5-7b-instruct-q4_k_m.gguf -ngl 0,20,99 -p 512 -n 128
```

Report prompt-processing (pp) and token-generation (tg) speeds for CPU-only, partial, and full GPU offload.

### 🧪 Lab 4: Convert and Quantize

Convert a small Hugging Face model (or your Module 17 fine-tune) to GGUF with `convert_hf_to_gguf.py`, then quantize it with `llama-quantize model-f16.gguf model-q4_k_m.gguf Q4_K_M`.

### 🧪 Lab 5 (Stretch): Speculative Decoding

Run `llama-server` with a 0.5B draft model and a 7B target model of the same family. Measure the speedup (Module 5.05).

## Key Takeaways

- llama.cpp is the engine of local AI: fast, flexible, and OpenAI-compatible.
- Tune `-ngl`, the context, flash attention, and KV-cache types for your hardware.

## References

- [llama.cpp repository and docs](https://github.com/ggml-org/llama.cpp) (README, `tools/server`, quantization docs).
