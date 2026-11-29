# Agentic Coding Tools

## Learning Objectives

- Explain how terminal coding agents work (a harness around a model; Module 14).
- Compare Claude Code, Codex CLI, Gemini CLI, and Aider.
- Use background agents that work from issues and open PRs.

## Theory

### How They Work

Terminal coding agents are harnesses with:

- **Tools:** read/write/edit files, glob/grep search, bash, web fetch/search, to-do lists, sub-agents, MCP.
- **Context:** project instruction files (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`), file references (`@path`), conversation history with compaction.
- **Permissions and sandboxing:** approval prompts, allowlists, modes (plan, accept edits, auto).
- **Extensibility:** custom commands, skills, hooks, plugins, MCP servers.
- **Automation:** headless/non-interactive modes for scripts and CI.

### Comparison (Snapshot; Verify Current Features)

| | Claude Code | Codex CLI | Gemini CLI | Aider |
|---|---|---|---|---|
| Models | Claude | OpenAI models | Gemini | Any (BYO API key / local) |
| Instructions file | `CLAUDE.md` | `AGENTS.md` | `GEMINI.md` | Conventions file |
| Open source | No (SDK available) | Yes | Yes | Yes |
| Extensibility | Skills, sub-agents, hooks, plugins, MCP | MCP, config | Extensions, MCP | Scripts |
| Cloud/background | Claude Code on the web, GitHub Actions | Codex cloud | GitHub integration | — |
| Access | Claude Pro/Max or API | ChatGPT plans or API | Free tier / API | Free tool; you pay for the API |

### Background Agents

Workflow: write a clear issue (the spec + acceptance criteria) → assign it to an agent → the agent works in an isolated cloud environment → it opens a PR → **you review** → iterate via PR comments → merge. Parallelize: several agents on independent issues.

## Practice

### 🧪 Lab 1: Same Task, Three Agents

Take one task (e.g., "add a `--json` output flag to the CLI, with tests") on a small repository. Complete it with Claude Code, Gemini CLI (free), and Aider with a free API or a local model. Compare the time, number of interventions, diff quality, and tests.

### 🧪 Lab 2: Issue → PR

Write a well-specified GitHub issue in your own repository and have a background agent (e.g., Claude Code on the web or via GitHub Actions, if available to you) produce a PR. Review it as you would a colleague's PR.

## Key Takeaways

- Coding agents are harnesses: tools, context files, permissions, extensibility.
- Background agents turn well-written issues into PRs; your review is the quality gate.

## References

- Claude Code docs: *Overview*, *Common workflows*.
- OpenAI Codex docs; Gemini CLI repository; Aider docs.
