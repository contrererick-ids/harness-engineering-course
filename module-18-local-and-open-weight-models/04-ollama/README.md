# Ollama

## Learning Objectives

- Install and use Ollama on Windows.
- Pull, run, and manage models; customize them with Modelfiles.
- Use the Ollama API (native and OpenAI-compatible).

## Practice

### 🧪 Lab 1: Install and Run

Install Ollama from [ollama.com](https://ollama.com) (Windows installer; it uses your NVIDIA GPU automatically when supported). Then:

```bash
ollama pull qwen2.5:7b              # or llama3.1:8b, gemma3, mistral, phi4-mini… (check the library)
ollama run qwen2.5:7b "Explain LoRA in two sentences."
ollama list                          # installed models
ollama ps                            # running models + GPU/CPU split
ollama rm <model>                    # free disk space
```

Check `ollama ps`: "100% GPU" means the model fits in VRAM; a CPU/GPU split means partial offload (slower).

### 🧪 Lab 2: Modelfile Customization

```
# Modelfile
FROM qwen2.5:7b
PARAMETER temperature 0.3
PARAMETER num_ctx 8192
SYSTEM """You are a concise tutor for the Harness Engineering course. Answer in the user's language."""
```

```bash
ollama create course-tutor -f Modelfile
ollama run course-tutor
```

Experiment with `num_ctx` (context length) and observe the memory use in `ollama ps`. The default context length may be smaller than the model's maximum, so set it explicitly for long documents.

### 🧪 Lab 3: API Access

```bash
curl http://localhost:11434/api/chat -d '{"model": "qwen2.5:7b", "messages": [{"role": "user", "content": "Hi"}], "stream": false}'
```

```python
import ollama
r = ollama.chat(model="qwen2.5:7b", messages=[{"role": "user", "content": "List 3 vector databases"}])
print(r["message"]["content"])
# Embeddings
e = ollama.embed(model="nomic-embed-text", input=["hello world"])
```

The OpenAI-compatible endpoint is at `http://localhost:11434/v1` (Module 10.02).

### 🧪 Lab 4: Tool Calling and Structured Output

Use a tool-capable model with the `tools` parameter, and use the `format` parameter with a JSON Schema for structured outputs. Reuse your Module 11 calculator tools.

## Key Takeaways

- Ollama is the simplest way to run local models, with a CLI, an API, and Modelfiles.
- Watch the GPU offload and the context length settings.

## References

- Ollama documentation: *API*, *Modelfile*, *OpenAI compatibility*, *FAQ (environment variables such as OLLAMA_MODELS, OLLAMA_KV_CACHE_TYPE)*.
