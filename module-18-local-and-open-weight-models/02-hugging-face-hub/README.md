# Hugging Face Hub

## Learning Objectives

- Search, filter, and evaluate models and datasets on the Hub.
- Download models with the CLI and Python, and manage the cache.
- Use Spaces and inference providers for quick testing.

## Theory

The **Hugging Face Hub** hosts millions of models, datasets, and Spaces (demo apps). Key features: filtering by task, library, language, license, and size; model cards; **GGUF** filters for local runtimes; gated models (accept a license to download); and community quantizations (e.g., from bartowski, unsloth, lmstudio-community, and official org repos).

### Downloading

```bash
uv pip install -U "huggingface_hub[cli]"
huggingface-cli login            # token from hf.co/settings/tokens (read scope)
huggingface-cli download Qwen/Qwen2.5-7B-Instruct-GGUF qwen2.5-7b-instruct-q4_k_m.gguf --local-dir ./models
```

(The CLI command is also available as `hf` in recent versions; check `--help`.)

```python
from huggingface_hub import snapshot_download
snapshot_download("sentence-transformers/all-MiniLM-L6-v2", local_dir="./models/minilm")
```

The cache lives in `~/.cache/huggingface` (set `HF_HOME` to move it to a larger drive). Clean it with `huggingface-cli delete-cache`.

### Evaluating Before Downloading

Downloads, likes, model card quality, evaluation results, license, and community discussion. Beware of unofficial uploads: prefer official organizations or well-known quantizers. Prefer **safetensors** over pickle-based `.bin` files (pickle can execute code).

## Practice

### 🧪 Lab

1. Find 3 GGUF quantizations of the same 7–8B instruct model from different uploaders; compare the files available and the documentation.
2. Download one embedding model and one small chat model with the Python API; load them with `sentence-transformers` and `transformers`.
3. Try a model in a Hugging Face Space before downloading it.

## Key Takeaways

- The Hub is the package registry of open AI.
- Prefer official/trusted sources and safetensors; manage the cache size.

## References

- [Hugging Face Hub documentation](https://huggingface.co/docs/hub).
- Hugging Face security docs: *Pickle scanning*, *safetensors*.
