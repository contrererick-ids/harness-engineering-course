# Module 13: AI Agents

**Estimated effort:** 18 hours · **Prerequisites:** Modules 10–12

## Overview

An **agent** is an LLM that uses tools in a loop to accomplish a goal, deciding its own next steps based on feedback from the environment. This module covers the agent loop, the ReAct pattern, planning and reflection, agent memory, multi-agent systems, frameworks, a from-scratch implementation, and human-in-the-loop design. It prepares you for Module 14, where you will learn to engineer the **harness** that makes agents reliable.

## Learning Objectives

- Define agents and distinguish them from workflows (chains).
- Implement the ReAct loop and explain why interleaving reasoning and acting works.
- Add planning, reflection, and self-correction to agents.
- Design memory for long-running agents.
- Architect multi-agent systems (orchestrator–workers, handoffs, debate) and know when they help.
- Compare agent frameworks and SDKs.
- Build a capable coding/research agent from scratch.
- Design approval and intervention points for humans.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Agent Fundamentals and the Agent Loop](01-agent-fundamentals-and-the-agent-loop/) | 📖 |
| 02 | [ReAct Pattern](02-react-pattern/) | 📖 🧪 |
| 03 | [Planning and Reflection](03-planning-and-reflection/) | 📖 🧪 |
| 04 | [Agent Memory](04-agent-memory/) | 📖 🧪 |
| 05 | [Multi-Agent Systems](05-multi-agent-systems/) | 📖 🧪 |
| 06 | [Agent Frameworks](06-agent-frameworks/) | 📖 🧪 |
| 07 | [Building an Agent from Scratch](07-building-an-agent-from-scratch/) | 🧪 |
| 08 | [Human-in-the-Loop](08-human-in-the-loop/) | 📖 🧪 |

## 🛠️ Module Assignment: `minicode`, a Coding Agent from Scratch

In `submissions/module-13-ai-agents/`, build a terminal coding agent **without agent frameworks** (raw API/SDK calls only):

1. Tools: `read_file`, `write_file`, `edit_file` (string replacement), `list_dir`, `grep`, `run_command` (sandboxed working directory, timeout, allowlist), `todo_write` (a task list the agent maintains).
2. A system prompt with an operating procedure: explore → plan → implement → test → report.
3. A loop with step limits, token budget tracking, and context compaction when nearing the limit.
4. Human approval for writes and commands (with an `--auto-approve` flag for safe commands).
5. Works with at least two backends (e.g., a free API + Ollama).
6. Evaluation: 10 small tasks on a sample repository (e.g., "add a CLI flag", "fix the failing test", "add input validation") with automated checks (tests pass). Report the success rate, steps, tokens, and failure analysis.

## Recommended Resources

- Anthropic (2024). *Building Effective Agents*.
- Yao, S. et al. (2022). *ReAct: Synergizing Reasoning and Acting in Language Models*. arXiv:2210.03629.
- Wang, L. et al. (2023). *A Survey on Large Language Model based Autonomous Agents*. arXiv:2308.11432.
- OpenAI (2025). *A practical guide to building agents*.

## Solutions

See [solutions/](solutions/).
