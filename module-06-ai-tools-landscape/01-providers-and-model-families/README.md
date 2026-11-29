# Providers and Model Families

## Learning Objectives

- Name the main AI labs and their flagship model families.
- Distinguish closed (API-only), open-weight, and open-source models.
- Understand model tiers (flagship, balanced, fast/cheap) and naming conventions.

## Theory

### The Landscape (Snapshot)

| Provider | Model families (examples) | Access | Notes |
|---|---|---|---|
| **Anthropic** | Claude (Opus, Sonnet, Haiku tiers) | Closed; claude.ai apps, API, AWS Bedrock, Google Vertex AI | Strong in coding, agents, long documents; Claude Code |
| **OpenAI** | GPT series, o-series reasoning models, open-weight gpt-oss | Closed + some open weights; ChatGPT, API, Azure | Largest consumer user base; Codex |
| **Google DeepMind** | Gemini (Pro, Flash, Flash-Lite), Gemma (open) | Closed + open; Gemini app, AI Studio, Vertex AI | Very long context, multimodal, generous free API tier |
| **Meta** | Llama | Open weights (custom license) | Large open ecosystem |
| **Mistral AI** | Mistral Large/Medium/Small, Codestral, Magistral | Open + closed | European; efficient models |
| **xAI** | Grok | Closed (some older weights released) | Integrated with X |
| **DeepSeek** | DeepSeek-V3, R1 | Open weights (MIT) | Efficient MoE; influential reasoning recipe |
| **Alibaba (Qwen)** | Qwen series (dense + MoE, VL, Coder) | Mostly open weights (Apache 2.0) | Many sizes; strong multilingual |
| **Microsoft** | Phi (small models), Copilot (products) | Open (Phi) | Small, data-efficient models |
| Others | Cohere (Command, Embed, Rerank), Moonshot (Kimi), Zhipu (GLM), NVIDIA (Nemotron), AI2 (OLMo, fully open) | Various | |

### Openness Levels

| Level | You get | Examples |
|---|---|---|
| Closed / API-only | Access through API or apps | Claude, GPT, Gemini |
| Open weights | Downloadable weights; license may restrict use | Llama, Gemma, Mistral, Qwen, DeepSeek |
| Fully open source | Weights + training code + data + recipes | AI2 OLMo, Hugging Face SmolLM |

Always read the **license**: Apache 2.0 / MIT are permissive; others restrict commercial use, user count, or use cases.

### Model Tiers

Most providers offer three tiers:

1. **Flagship / frontier:** most capable, slowest, most expensive. Hard reasoning, complex agents.
2. **Balanced:** the best quality per dollar for most work, and often the default.
3. **Fast / small:** cheap and low-latency. Classification, extraction, routing, high volume.

Plus specialized variants: reasoning/thinking modes, coding models, embedding models, speech, image, and video models.

### Model Versioning

Model IDs often include a version or date (e.g., `provider-model-YYYYMMDD`). **Pin explicit versions in production**: aliases like `-latest` can change behavior without notice. Providers **deprecate** old models on published schedules.

### Where Models Are Served

- **First-party apps** (claude.ai, ChatGPT, Gemini).
- **First-party APIs.**
- **Cloud platforms** (AWS Bedrock, Google Vertex AI, Azure AI Foundry).
- **Aggregators/routers** (OpenRouter) and **fast inference providers** for open models (Groq, Together, Fireworks, Cerebras).
- **Local** (Ollama, LM Studio; Module 18).

## Practice

### ✍️ Exercise: Build Your Landscape Map

Create a table of 10 current models (at least 4 open-weight). For each, record the provider, tier, context window, modalities, license, and one standout capability, using **official docs only**. Note the date you collected the data.

### ✍️ Exercise: Read a License

Read the license of one Llama model and one Qwen or Mistral model. Answer: can you use it commercially? Are there user-count limits? Can you use outputs to train other models?

### ❓ Quiz

1. What is the difference between open-weight and open-source?
2. Why should you pin model versions in production?
3. Name two ways to access an open-weight model without your own GPU.

## Key Takeaways

- A handful of labs build frontier models; many more release open weights.
- Choose a tier by task difficulty, latency, and cost.
- Openness and licensing vary widely, so read before you build.

## References

- Provider model overview pages (Anthropic, OpenAI, Google AI, Mistral, Meta Llama, Qwen documentation).
- Stanford CRFM, *Foundation Model Transparency Index*.
- Epoch AI, *Notable AI Models* database ([epoch.ai](https://epoch.ai/data)).
