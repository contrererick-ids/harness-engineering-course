# Open-Weight Model Ecosystem

## Learning Objectives

- Identify the major open-weight families and their strengths.
- Understand model variants (base, instruct, reasoning, coder, vision, embedding) and naming.
- Read licenses and model cards.

## Theory

### Major Families (Snapshot; New Releases Are Frequent)

| Family | Organization | Notes |
|---|---|---|
| Llama | Meta | Large ecosystem; custom license |
| Qwen | Alibaba | Many sizes (sub-1B to very large MoE), coder/VL/embedding variants, Apache 2.0 for most |
| Gemma | Google | Small/medium, strong per size, multimodal variants |
| Mistral / Ministral / Magistral / Devstral | Mistral AI | Efficient; Apache 2.0 for many |
| DeepSeek (V3, R1 and distills) | DeepSeek | MoE frontier-class; reasoning distills; MIT |
| Phi | Microsoft | Small, data-efficient |
| gpt-oss | OpenAI | Open-weight reasoning MoE models |
| GLM, Kimi, MiniMax | Zhipu, Moonshot, MiniMax | Strong agentic/coding open models |
| OLMo, SmolLM | AI2, Hugging Face | Fully open (data + code) |
| Embedding/reranker models | BAAI (bge), Nomic, Jina, Qwen3-Embedding, mixedbread | For RAG |

### Naming Conventions

`Qwen2.5-Coder-7B-Instruct-GGUF` → family + version, specialization, size, tuning, format. Others: `-A3B` (MoE active params), `-it` (instruction-tuned, Gemma), `-bnb-4bit`, `-AWQ`, `Q4_K_M` (quantization).

### Base vs. Instruct vs. Reasoning

- **Base:** raw pretrained; for fine-tuning or completion.
- **Instruct/chat:** SFT + preference-tuned for conversations. **Use this for apps.**
- **Reasoning/thinking:** trained to produce long reasoning; slower, better on hard problems. Some models toggle thinking on and off.

### Model Cards

Read the intended use, training data summary, evaluation, limitations, license, the **chat template**, and the recommended sampling settings.

## Practice

### ✍️ Exercise

Pick 6 open models that could run on your laptop (≤ 14B, or MoE with small active parameters). Build a table: license, context length, modalities, recommended use, and the quantized size at Q4_K_M.

## Key Takeaways

- Open-weight models cover every size and specialization; new ones appear monthly.
- Use instruct variants for apps, and read the model card and license.

## References

- Hugging Face model cards for each family; Epoch AI open model trackers.
