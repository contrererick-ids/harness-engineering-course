# Module 8: Context Engineering

**Estimated effort:** 10 hours · **Prerequisites:** Modules 5 and 7

## Overview

Prompt engineering is about *how you ask*. **Context engineering** is about *what the model sees*: every token in the window (instructions, history, documents, tool results, memories) and how it gets there. As tasks get longer and more agentic, the quality of the curated context, not clever wording, becomes the main driver of performance. This module covers window budgeting, long-context strategies, memory architectures, personalization, knowledge bases, and compression.

## Learning Objectives

- Budget and structure the context window for quality and cost.
- Apply strategies that make long-context use reliable.
- Design short-term, long-term, and episodic memory for LLM applications.
- Configure custom instructions and memory features in consumer assistants.
- Use projects and knowledge bases effectively.
- Compress context through summarization, compaction, and selective retrieval.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Context Window Management](01-context-window-management/) | 📖 🧪 |
| 02 | [Long-Context Strategies](02-long-context-strategies/) | 📖 🧪 |
| 03 | [Memory Systems](03-memory-systems/) | 📖 🧪 |
| 04 | [Custom Instructions and Personalization](04-custom-instructions-and-personalization/) | 📖 🧪 |
| 05 | [Projects and Knowledge Bases](05-projects-and-knowledge-bases/) | 📖 🧪 |
| 06 | [Context Compression and Summarization](06-context-compression-and-summarization/) | 📖 🧪 |

## 🛠️ Module Assignment: A Chatbot with Memory

Build a command-line chatbot (Python or TypeScript) in `submissions/module-08-context-engineering/` using a free API or a local model:

1. **Token budgeting:** count tokens and keep the window under a configurable budget.
2. **Rolling summarization:** compact old turns into a running summary when the budget is exceeded.
3. **Long-term memory:** extract durable facts about the user ("prefers Go", "studies at…") into a JSON/SQLite store, and inject relevant ones into the system prompt.
4. **Memory tools:** `/remember`, `/forget`, `/memories` commands for transparency and user control.
5. **Evaluation:** a 40-turn scripted conversation that tests recall of facts from turn 3 at turn 38, plus a report comparing (a) no memory, (b) truncation only, and (c) your full system.

## Recommended Resources

- Anthropic (2025). *Effective context engineering for AI agents* (engineering blog).
- Liu, N. F. et al. (2023). *Lost in the Middle*.
- Packer, C. et al. (2023). *MemGPT: Towards LLMs as Operating Systems*. arXiv:2310.08560.
- LangChain blog, *Context Engineering for Agents* (write, select, compress, isolate).

## Solutions

See [solutions/](solutions/).
