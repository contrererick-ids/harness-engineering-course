# Agent Frameworks

## Learning Objectives

- Survey agent frameworks and SDKs and their abstractions.
- Choose a framework, or none, for a given project.
- Build the same agent in two frameworks.

## Theory

### Landscape (Examples)

| Framework / SDK | Style | Notes |
|---|---|---|
| **Claude Agent SDK** | The Claude Code harness as a library (built-in file/bash/search tools, sub-agents, hooks, MCP) | Python and TypeScript |
| **OpenAI Agents SDK** | Agents, tools, handoffs, guardrails, tracing | Python/TypeScript; works with other providers through compatible APIs |
| **Google ADK** (Agent Development Kit) | Code-first agents, multi-agent, Gemini-optimized | Python/Java/others |
| **LangGraph** | Graph/state-machine orchestration with persistence and human-in-the-loop | Fine-grained control |
| **CrewAI** | Role-based crews of agents | Fast prototyping |
| **Microsoft Agent Framework** (successor to AutoGen and Semantic Kernel) | Multi-agent conversations and workflows | .NET/Python |
| **Pydantic AI**, **smolagents** (Hugging Face), **Mastra** (TypeScript), **Vercel AI SDK** | Lightweight, typed, or code-agent styles | |
| **Managed agent platforms** (provider-hosted agents with sandboxes) | The provider runs the loop and the tool sandbox | Less infrastructure to own |

The landscape changes fast. Evaluate by: control vs. convenience, provider lock-in, observability, state persistence, human-in-the-loop support, maturity, and documentation.

### Framework or Not?

- **No framework:** maximum understanding and control; the agent loop is about 100 lines (subtopic 07). Recommended while learning.
- **Framework:** faster development of complex flows (persistence, retries, tracing, multi-agent).
- Beware **abstraction leakage**: you still need to understand prompts, tools, and context.

## Practice

### 🧪 Lab: One Agent, Two Frameworks

Implement a "GitHub repository analyst" agent (tools: list files, read file, search code; it answers architecture questions) in **two** frameworks of your choice (e.g., LangGraph + OpenAI Agents SDK pointed at a free OpenAI-compatible endpoint, or Google ADK with the Gemini free tier). Compare the lines of code, debugging experience, tracing, and flexibility. Write a one-page recommendation.

## Key Takeaways

- Frameworks trade control for convenience; understand the raw loop first.
- Choose by orchestration needs, observability, persistence, and lock-in.

## References

- Docs: Claude Agent SDK, OpenAI Agents SDK, Google ADK, LangGraph, CrewAI, Microsoft Agent Framework, Pydantic AI, smolagents.
