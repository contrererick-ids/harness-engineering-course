# Module 10: Working with LLM APIs

**Estimated effort:** 15 hours · **Prerequisites:** Modules 7–8, Python (TypeScript optional)

## Overview

Chat apps are for people; APIs are for programs. This module teaches you to integrate LLMs into software professionally: authentication and secrets, free API options, the messages format and its parameters, streaming, structured outputs, token and cost accounting, prompt caching, rate limits and retries, and idiomatic SDK usage in Python and TypeScript. Everything can be done for **$0** with free tiers and local models. Paid-only examples are marked 💰.

## Learning Objectives

- Authenticate securely and make raw HTTP and SDK calls to LLM APIs.
- Use free API tiers and OpenAI-compatible endpoints to switch providers easily.
- Construct multi-turn conversations with system prompts and tune generation parameters.
- Stream responses token by token to CLIs and web UIs.
- Obtain schema-validated structured outputs.
- Count tokens, estimate costs, and reduce spend.
- Apply prompt caching correctly.
- Handle rate limits, timeouts, and transient errors robustly.
- Write clean, typed client code with official SDKs.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [API Fundamentals and Authentication](01-api-fundamentals-and-authentication/) | 📖 🧪 |
| 02 | [Free API Access](02-free-api-access/) | 📖 🧪 |
| 03 | [Messages, Roles and Parameters](03-messages-roles-and-parameters/) | 📖 🧪 |
| 04 | [Streaming](04-streaming/) | 📖 🧪 |
| 05 | [Structured Outputs](05-structured-outputs/) | 📖 🧪 |
| 06 | [Tokens and Cost Management](06-tokens-and-cost-management/) | 📖 🧪 |
| 07 | [Prompt Caching](07-prompt-caching/) | 📖 🧪 |
| 08 | [Rate Limits and Error Handling](08-rate-limits-and-error-handling/) | 📖 🧪 |
| 09 | [Python and TypeScript SDKs](09-python-and-typescript-sdks/) | 📖 🧪 |

## 🛠️ Module Assignment: `llmkit`, a Provider-Agnostic Client Library

In `submissions/module-10-working-with-llm-apis/`, build a small library (Python **or** TypeScript) with:

1. A unified `chat(messages, model, **params)` interface over at least **three backends**: one free cloud API (e.g., Gemini), one OpenAI-compatible endpoint (Groq or OpenRouter), and **Ollama** locally.
2. **Streaming** support with a callback/async iterator.
3. **Structured output** helper: `extract(prompt, schema: PydanticModel | ZodSchema)` with validation + one repair retry.
4. **Usage tracking:** tokens in/out per call, cumulative cost from a configurable price table, logged to JSONL.
5. **Resilience:** retries with exponential backoff + jitter on 429/5xx/timeouts, configurable timeouts, and a fallback model chain.
6. **Tests** (mocked HTTP) and a CLI demo: `python -m llmkit chat --model ollama/qwen2.5:7b`.
7. A README explaining your design decisions.

## Recommended Resources

- Official API docs: Anthropic (docs.claude.com / platform.claude.com), OpenAI (platform.openai.com/docs), Google Gemini API (ai.google.dev), Groq, OpenRouter, Ollama.
- [LiteLLM](https://docs.litellm.ai/): reference implementation of a provider-agnostic client.

## Solutions

See [solutions/](solutions/).
