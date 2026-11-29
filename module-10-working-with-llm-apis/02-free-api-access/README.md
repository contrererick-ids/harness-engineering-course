# Free API Access

## Learning Objectives

- Set up free access to cloud LLM APIs and a local OpenAI-compatible server.
- Use one SDK to talk to multiple providers through OpenAI-compatible endpoints.
- Understand free-tier limits and data policies.

## Theory

### Free Options (Verify Current Terms)

| Provider | Base URL (OpenAI-compatible) | Notes |
|---|---|---|
| Google Gemini (AI Studio key) | `https://generativelanguage.googleapis.com/v1beta/openai/` | Free tier with per-minute/per-day limits; also a native API |
| Groq | `https://api.groq.com/openai/v1` | Very fast open models; free rate-limited tier |
| OpenRouter | `https://openrouter.ai/api/v1` | Aggregator; some free model variants |
| GitHub Models | See GitHub Models docs | Free prototyping with a GitHub token |
| Hugging Face Inference Providers | See HF docs | Monthly free credits |
| **Ollama (local)** | `http://localhost:11434/v1` | Unlimited, private; limited by your hardware |
| LM Studio (local) | `http://localhost:1234/v1` | GUI + local server |

> **Data policy:** free tiers may use your inputs to improve products. Never send private or sensitive data to them.

### One SDK, Many Providers

```python
# pip install openai python-dotenv
import os
from openai import OpenAI
from dotenv import load_dotenv
load_dotenv()

PROVIDERS = {
    "gemini": dict(base_url="https://generativelanguage.googleapis.com/v1beta/openai/", api_key=os.getenv("GEMINI_API_KEY")),
    "groq":   dict(base_url="https://api.groq.com/openai/v1", api_key=os.getenv("GROQ_API_KEY")),
    "ollama": dict(base_url="http://localhost:11434/v1", api_key="ollama"),  # any non-empty string
}

def chat(provider: str, model: str, prompt: str) -> str:
    client = OpenAI(**PROVIDERS[provider])
    resp = client.chat.completions.create(model=model, messages=[{"role": "user", "content": prompt}])
    return resp.choices[0].message.content

print(chat("ollama", "qwen2.5:7b", "Give me 3 tips for learning PyTorch."))
```

Compatibility layers cover the common subset (messages, streaming, often tools/JSON). Provider-specific features (e.g., Gemini grounding, Claude's prompt caching controls, citations) usually need the **native SDK**.

### 💰 Native Claude SDK (Paid API, Optional)

Your Claude Pro subscription covers the apps and Claude Code, **not** API usage, which is billed separately in the Claude Console. If you add API credits later:

```python
# pip install anthropic
import anthropic
client = anthropic.Anthropic()           # reads ANTHROPIC_API_KEY
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    system="You are a concise tutor.",
    messages=[{"role": "user", "content": "Explain the KV cache in 3 sentences."}],
)
for block in response.content:
    if block.type == "text":
        print(block.text)
print(response.usage)
```

## Practice

### 🧪 Lab 1: Set Up Three Backends

1. Create Gemini and Groq API keys.
2. Install Ollama (Windows installer from ollama.com) and run `ollama pull qwen2.5:7b` (or `llama3.2:3b` if VRAM is limited).
3. Run the `chat()` function above against all three backends with the same prompt. Record the latency, output length, and quality.

### 🧪 Lab 2: Limits Discovery

Read the rate-limit docs for each free tier and fill in a table: requests per minute, tokens per minute, requests per day. Write a tiny script that respects the strictest limit (sleeping between calls).

## Key Takeaways

- You can build everything in this course with free cloud tiers + Ollama.
- OpenAI-compatible endpoints let one client code path reach many providers.
- Use native SDKs for provider-specific features.

## References

- Gemini API: *OpenAI compatibility* docs.
- Groq and OpenRouter quickstarts.
- [Ollama OpenAI compatibility](https://github.com/ollama/ollama/blob/main/docs/openai.md).
