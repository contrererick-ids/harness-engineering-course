# Glossary

Key terms used throughout the course, with the module where each is covered in depth.

| Term | Definition | Module |
|---|---|---|
| **Agent** | An LLM that uses tools in a loop and decides its own next steps to reach a goal | 13 |
| **Agent loop** | Call model → execute tool calls → append results → repeat until done | 13.01 |
| **Agent Skill** | A folder (`SKILL.md` + resources + scripts) of expertise loaded on demand via progressive disclosure | 9.03 |
| **AGENTS.md / CLAUDE.md** | Project instruction files that coding agents load automatically | 14.03, 15.03 |
| **Artifact / Canvas** | Side-panel documents and live apps created inside a chat assistant | 9.01 |
| **Attention** | $\mathrm{softmax}(QK^\top/\sqrt{d_k})V$: each token gathers information from the other tokens | 4.04 |
| **Backpropagation** | Efficient computation of gradients via the chain rule in reverse topological order | 3.03 |
| **BM25** | A lexical ranking function based on term frequency and inverse document frequency | 12.06 |
| **BPE** | Byte-Pair Encoding: subword tokenization by iteratively merging frequent pairs | 4.02 |
| **Chain of thought (CoT)** | Generating intermediate reasoning steps before the answer | 5.08, 7.04 |
| **Chunking** | Splitting documents into retrievable units | 12.04 |
| **Classifier-free guidance** | Steering diffusion toward the conditioning by extrapolating from the unconditional prediction | 19.01 |
| **Compaction** | Summarizing or condensing the context to continue long sessions | 8.06 |
| **Constitutional AI** | Alignment using written principles and AI feedback | 5.04 |
| **Context engineering** | Curating everything the model sees: instructions, history, documents, tools, memory | 8 |
| **Context window** | The maximum number of tokens a model processes in one request | 5.06 |
| **Cross-encoder** | A model that scores a (query, document) pair jointly; used for reranking | 12.06 |
| **Cross-entropy** | $-\sum P\log Q$; the standard loss for classification and language modeling | 1.05 |
| **Diffusion model** | A generative model that learns to reverse gradual noising | 19.01 |
| **Distillation** | Training a small student model to imitate a large teacher | 17.06 |
| **DPO** | Direct Preference Optimization: preference alignment without a reward model or an RL loop | 5.04 |
| **Embedding** | A dense vector representation in which geometric closeness reflects semantic similarity | 4.03, 12.01 |
| **Eval** | A systematic measurement of system quality on a dataset with metrics | 16 |
| **Fine-tuning** | Further training of a pretrained model on task-specific data | 17 |
| **Function calling / tool use** | The model emits structured requests to call external functions | 11.01 |
| **GGUF** | The file format for quantized models used by llama.cpp, Ollama, and LM Studio | 18.03 |
| **Gradient descent** | Iteratively updating parameters against the gradient of the loss | 1.06 |
| **GRPO** | Group Relative Policy Optimization: an RL algorithm with group-normalized advantages, used for reasoning models | 5.08 |
| **Guardrail** | A check that validates or blocks inputs, tool calls, tool results, or outputs | 14.04 |
| **Hallucination** | Fluent but false or unsupported output | 5.10, 22.01 |
| **Harness** | All the software around a model that turns its capability into reliable task completion | 14 |
| **HNSW** | A graph-based approximate nearest neighbor index | 12.02 |
| **Hook** | A deterministic script run by a harness at lifecycle events (e.g., before a tool call) | 14.02, 15.03 |
| **In-context learning** | Learning a task from examples in the prompt without weight updates | 7.02 |
| **KL divergence** | $\sum P\log(P/Q)$: a measure of distribution difference; used in RLHF and distillation | 1.05 |
| **KV cache** | Stored keys and values of past tokens that speed up decoding | 5.06 |
| **LLM-as-a-judge** | Using a model to grade outputs against criteria | 16.04 |
| **LoRA / QLoRA** | Low-rank adapters for efficient fine-tuning; QLoRA uses a 4-bit quantized base model | 17.03 |
| **MCP** | Model Context Protocol: an open standard connecting AI apps to tools, resources, and prompts | 11.04 |
| **Mixture of Experts (MoE)** | An architecture that routes each token to a few expert sub-networks | 5.07 |
| **Perplexity** | $e^{\text{cross-entropy}}$: the standard language modeling metric | 1.05 |
| **Plugin** | An installable bundle of skills, commands, sub-agents, hooks, and MCP servers | 11.06 |
| **Prompt caching** | Reusing the computation for repeated prompt prefixes at lower cost and latency | 10.07 |
| **Prompt injection** | Malicious instructions in user input or processed content that hijack model behavior | 22.02 |
| **Quantization** | Representing weights (and/or activations) with fewer bits | 18.03 |
| **RAG** | Retrieval-Augmented Generation: retrieve relevant documents and generate grounded answers | 12 |
| **ReAct** | An agent pattern that interleaves reasoning and acting | 13.02 |
| **Reasoning model** | A model trained (often with RL) to think at length before answering | 5.08 |
| **Reranking** | Re-scoring retrieved candidates with a more precise model | 12.06 |
| **Residual connection** | $x + f(x)$; enables training very deep networks | 3.06, 4.05 |
| **RLHF** | Reinforcement Learning from Human Feedback: a reward model + KL-regularized RL | 5.04 |
| **RoPE** | Rotary Position Embedding: rotates queries and keys to encode relative position | 4.06 |
| **Sandbox** | An isolated execution environment that limits an agent's blast radius | 14.05 |
| **Scaling laws** | Power-law relationships between loss and parameters, data, and compute | 5.01 |
| **SFT** | Supervised Fine-Tuning on instruction–response demonstrations | 5.03 |
| **Softmax** | Converts logits to probabilities: $e^{z_i}/\sum_j e^{z_j}$ | 1.05 |
| **Speculative decoding** | A draft model proposes tokens that a large model verifies in parallel | 5.05 |
| **Structured output** | Model output constrained to a schema (e.g., JSON Schema) | 10.05 |
| **Sub-agent** | A delegated agent with its own context that returns a condensed result | 13.05 |
| **Sycophancy** | The model's tendency to agree with or flatter the user at the expense of truth | 5.04 |
| **System prompt** | Persistent instructions from the application builder | 7.03 |
| **Temperature** | A logit scaling factor controlling sampling randomness | 5.05 |
| **Token** | The unit of text a model processes (a subword piece) | 4.02 |
| **Top-p (nucleus) sampling** | Sampling from the smallest set of tokens with cumulative probability ≥ p | 5.05 |
| **Transformer** | The attention-based architecture behind modern LLMs | 4.05 |
| **Vector database** | A store optimized for similarity search over embeddings | 12.03 |
