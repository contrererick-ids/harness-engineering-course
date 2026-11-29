# Local Model APIs and Integration

## Learning Objectives

- Integrate local models into Python/TypeScript apps via OpenAI-compatible APIs.
- Connect local models to coding assistants, RAG systems, and agents.
- Design hybrid local/cloud routing.

## Practice

### 🧪 Lab 1: Drop-In Replacement

Point your Module 10 `llmkit` at Ollama, LM Studio, and `llama-server` by changing only the `base_url`. Verify that streaming, tool calling, and structured output work (or document what fails for each runtime and model).

### 🧪 Lab 2: Local Coding Assistant

Configure **Continue** or **Cline** in VS Code (or **Aider**/**OpenCode** in the terminal) with a local coding model (e.g., a Qwen Coder 7B at Q4). Complete 3 small coding tasks. Compare the quality and speed with Claude Code.

### 🧪 Lab 3: Fully Local RAG and Agent

Run your Module 12 RAG (local embeddings + local LLM) and your Module 13 agent with a local model. Measure the quality drop vs. cloud models on your eval sets.

### 🧪 Lab 4: Hybrid Router

Implement a router: classify each request's difficulty and sensitivity. Sensitive data → always local. Easy → local. Hard and non-sensitive → a free cloud API. Log the decisions and evaluate the cost/quality outcome.

```python
def route(request: str, contains_private_data: bool) -> str:
    if contains_private_data:
        return "ollama/qwen2.5:7b"
    difficulty = classify_difficulty(request)          # small local model or heuristics
    return "ollama/qwen2.5:7b" if difficulty == "easy" else "gemini/<free-tier-model>"
```

## Key Takeaways

- OpenAI-compatible local servers make local models drop-in replacements.
- Local models are excellent for privacy, cost, and easy tasks; route hard tasks to the cloud.

## References

- Continue, Cline, Aider, and OpenCode documentation (local model setup).
- Ollama and LM Studio OpenAI compatibility docs.
