# Module 14: Harness Engineering

**Estimated effort:** 18 hours · **Prerequisites:** Modules 8, 11, 13

## Overview

The same model can be mediocre or excellent depending on what surrounds it. A **harness** is the engineered system around a model: the loop, the tools, the context management, the instructions, the permissions, the guardrails, the observability, and the recovery logic. Products like Claude Code, Codex, Cursor, and deep research agents are, at their core, carefully engineered harnesses around frontier models. This module, the namesake of the course, teaches you to design, build, and improve harnesses deliberately.

## Learning Objectives

- Define a harness and explain why it determines real-world agent performance.
- Decompose a harness into its components and design each one.
- Write agent system prompts that encode operating procedures.
- Implement input/output guardrails and policy enforcement.
- Sandbox agents and design permission systems.
- Instrument agents with traces, metrics, and logs.
- Build robust error recovery: retries, fallbacks, checkpoints, and resumption.
- Recognize proven harness patterns and common anti-patterns.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [What Is a Harness](01-what-is-a-harness/) | 📖 |
| 02 | [Harness Components](02-harness-components/) | 📖 🧪 |
| 03 | [System Prompt Design for Agents](03-system-prompt-design-for-agents/) | 📖 🧪 |
| 04 | [Guardrails](04-guardrails/) | 📖 🧪 |
| 05 | [Sandboxing and Permissions](05-sandboxing-and-permissions/) | 📖 🧪 |
| 06 | [Observability and Tracing](06-observability-and-tracing/) | 📖 🧪 |
| 07 | [Error Recovery and Retries](07-error-recovery-and-retries/) | 📖 🧪 |
| 08 | [Harness Patterns and Anti-Patterns](08-harness-patterns-and-anti-patterns/) | 📖 🧪 |

## 🛠️ Module Assignment: Harden `minicode` into a Production-Grade Harness

Extend your Module 13 agent in `submissions/module-14-harness-engineering/`:

1. **Sandbox:** run all commands in a Docker container with the repository mounted, no network by default, and CPU/memory/time limits.
2. **Permission policy:** a YAML allow/ask/deny engine for tools, commands, and paths.
3. **Guardrails:** secret detection on outputs (block writing API keys to files), a dangerous-command blocklist, and prompt-injection screening of tool results (flag and quarantine suspicious content).
4. **Observability:** OpenTelemetry-style traces (spans per LLM call and tool call, with tokens, latency, cost), exported to Langfuse or Arize Phoenix (both have free/self-hosted options), plus a summary report per run.
5. **Recovery:** checkpoint the conversation state to disk after every step; `--resume` restarts a crashed run; a fallback model on repeated API errors; loop detection.
6. **Configurable context policy:** compaction thresholds, tool-result truncation, and a project instruction file (`AGENTS.md`) loaded at startup.
7. **Evaluation:** rerun the 10 tasks from Module 13 and add 5 adversarial tasks (e.g., a README with an injected instruction to exfiltrate `.env`). Compare the metrics before and after hardening.
8. **Design document:** an architecture diagram and the reasoning behind each harness decision.

## Recommended Resources

- Anthropic engineering blog: *Building Effective Agents*, *Effective context engineering for AI agents*, *Writing effective tools for agents*, *Effective harnesses for long-running agents*, *How we built our multi-agent research system*, *Claude Code: best practices for agentic coding*.
- OpenAI (2025). *A practical guide to building agents*; *Harness engineering* (on building with Codex).
- The Claude Agent SDK and OpenAI Codex CLI source and docs (open-source harnesses to study).
- OWASP *Top 10 for LLM Applications* (2025) and *Agentic AI Threats and Mitigations*.

## Solutions

See [solutions/](solutions/).
