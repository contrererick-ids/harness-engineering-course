# Module 15: AI-Assisted Software Development

**Estimated effort:** 15 hours · **Prerequisites:** Modules 7, 11, 13, 14

## Overview

Software engineering is the domain where AI agents have advanced fastest. This module makes you a professional user of AI coding tools: inline assistants, AI-native IDEs, terminal coding agents, and background agents that open pull requests. It goes deep on **Claude Code** (included in your Claude Pro plan) and covers spec-driven development, AI-assisted testing and debugging, AI code review, and the habits that separate engineers who get 10× leverage from those who get 10× bugs.

## Learning Objectives

- Compare inline assistants, AI IDEs, CLI agents, and cloud/background agents.
- Configure and operate Claude Code professionally: CLAUDE.md, permissions, slash commands, skills, sub-agents, hooks, MCP, headless mode.
- Drive development from specifications and tests.
- Use AI to generate tests, debug, and refactor safely.
- Run AI code reviews and review AI-generated code critically.
- Apply best practices for security, quality, and learning while using AI.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Code Assistants Landscape](01-code-assistants-landscape/) | 📖 |
| 02 | [Agentic Coding Tools](02-agentic-coding-tools/) | 📖 🧪 |
| 03 | [Claude Code in Depth](03-claude-code-in-depth/) | 📖 🧪 |
| 04 | [Spec-Driven Development](04-spec-driven-development/) | 📖 🧪 |
| 05 | [AI-Assisted Testing and Debugging](05-ai-assisted-testing-and-debugging/) | 📖 🧪 |
| 06 | [AI Code Review](06-ai-code-review/) | 📖 🧪 |
| 07 | [Best Practices and Pitfalls](07-best-practices-and-pitfalls/) | 📖 🧪 |

## 🛠️ Module Assignment: Ship a Feature with an AI Pair

In a project of your own (or the course RAG system from Module 12), in `submissions/module-15-ai-assisted-software-development/`:

1. Write a **spec** (`SPEC.md`) for a non-trivial feature (e.g., add a web UI with streaming answers and citation previews; add user feedback collection; add evaluation dashboards).
2. Configure Claude Code for the repository: `CLAUDE.md`, permission settings, one custom slash command, one sub-agent (e.g., a `test-writer` or `reviewer`), one hook (e.g., run the linter after edits), and your Module 11 MCP server.
3. Implement the feature with Claude Code using a plan → implement → test loop, with **small commits** and a PR.
4. Run an **AI code review** on the PR (Claude Code or another reviewer), and respond to the findings.
5. **Write-up:** the session log highlights (where the agent excelled or failed, and the interventions you made), the time spent compared with your estimate for doing it manually, and the lessons for your workflow.

## Recommended Resources

- Claude Code docs ([code.claude.com/docs](https://code.claude.com/docs)) and *Claude Code best practices* (Anthropic).
- OpenAI Codex docs; Gemini CLI docs; GitHub Copilot docs.
- Willison, S. *Here's how I use LLMs to help me write code* and his writing on agentic coding (simonwillison.net).

## Solutions

See [solutions/](solutions/).
