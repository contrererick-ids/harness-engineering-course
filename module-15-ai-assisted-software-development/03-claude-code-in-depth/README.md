# Claude Code in Depth

## Learning Objectives

- Install and authenticate Claude Code with your Claude Pro account on Windows/WSL.
- Use its core workflows: exploration, planning, editing, testing, git operations.
- Configure CLAUDE.md, permissions, slash commands, skills, sub-agents, hooks, MCP, and plugins.
- Automate tasks with headless mode and CI.

> Claude Code evolves quickly. Commands and settings below reflect its documented features at the time of writing; check `claude --help`, `/help`, and the official docs for the current details.

## Theory

### Installation

Follow the official install instructions at [code.claude.com/docs](https://code.claude.com/docs) (native installer, or npm), on Windows natively or inside WSL. Then run:

```bash
claude            # start in your project directory; log in with your Claude account (Pro plan)
```

Also available: IDE integrations (VS Code, JetBrains), the desktop app, and Claude Code on the web (cloud sessions on GitHub repositories).

### Core Workflow

1. **Explore:** "Read the code related to retrieval and explain how a query flows through it. Don't write code yet."
2. **Plan:** use **plan mode** (toggle with Shift+Tab) to get a plan you approve before any edits. For hard problems, ask it to think harder.
3. **Implement:** let it edit; review the diffs.
4. **Verify:** have it run the tests and linters; give it a way to check its own work (tests, screenshots, expected output).
5. **Commit/PR:** ask it to write the commit message and open the PR (with the `gh` CLI or the GitHub MCP server).

Useful interactions: reference files with `@path`, paste screenshots or images, press Esc to interrupt and redirect, use `/clear` between unrelated tasks, `/compact` to summarize long sessions, `/context` to inspect the context usage, and `/rewind` (or checkpoints) to undo.

### Memory: CLAUDE.md

`/init` generates a starting `CLAUDE.md`. Files are loaded hierarchically: user-level (`~/.claude/CLAUDE.md`), project (`./CLAUDE.md`, checked in), and subdirectories. Keep them concise (commands, architecture, conventions, gotchas; Module 14.03). You can import other files with `@path` syntax.

### Configuration Files

```
~/.claude/settings.json          # user settings
.claude/settings.json            # project settings (checked in)
.claude/settings.local.json      # personal project overrides (git-ignored)
.claude/commands/*.md            # custom slash commands
.claude/agents/*.md              # custom sub-agents
.claude/skills/*/SKILL.md        # skills
.mcp.json                        # project MCP servers
```

### Permissions (Example)

```json
{
  "permissions": {
    "allow": ["Bash(uv run pytest:*)", "Bash(uv run ruff:*)", "Bash(git status)", "Bash(git diff:*)"],
    "ask":   ["Bash(git push:*)"],
    "deny":  ["Read(./.env)", "Read(./.env.*)", "Bash(curl:*)"]
  }
}
```

Use `/permissions` to manage them interactively. Permission modes include default (ask), accept edits, plan, and bypass modes (only in isolated sandboxes).

### Custom Slash Commands

`.claude/commands/review.md`:

```markdown
---
description: Review the current diff for bugs, security issues, and missing tests
---
Review the staged and unstaged changes (`git diff HEAD`). Report findings as a table:
file:line | severity | issue | suggested fix. Focus on correctness and security; skip style nits
covered by the linter. Argument (optional focus area): $ARGUMENTS
```

Run it with `/review retrieval module`.

### Sub-Agents

`.claude/agents/test-writer.md`:

```markdown
---
name: test-writer
description: Writes and runs pytest tests for a given module. Use after implementing a feature.
tools: Read, Grep, Glob, Edit, Write, Bash
---
You write focused pytest tests. Read the module and its existing tests first. Cover happy paths,
edge cases, and error handling. Run the tests and fix failures in the tests (not the source code)
unless you find a real bug; report real bugs instead of hiding them.
```

Sub-agents run in **separate contexts** (Module 13.05), which keeps the main conversation clean.

### Hooks

Hooks run shell commands at lifecycle events (e.g., `PreToolUse`, `PostToolUse`, `Stop`, `SessionStart`, `UserPromptSubmit`, `Notification`). Example (format Python files after every edit):

```json
{
  "hooks": {
    "PostToolUse": [
      { "matcher": "Edit|Write",
        "hooks": [{ "type": "command", "command": "uv run ruff format . --quiet" }] }
    ]
  }
}
```

Use `/hooks` to configure them. Hooks run with your permissions, so review them carefully.

### MCP and Plugins

```bash
claude mcp add course -- uv --directory /abs/path/course-mcp run server.py
claude mcp list
```

Install plugins with `/plugin` (Module 11.06), and skills as described in Module 9.03.

### Headless Mode and Automation

```bash
claude -p "Run the tests and summarize the failures as JSON" --output-format json
```

Use it in scripts, pre-commit checks, or CI (e.g., the official Claude Code GitHub Action responds to `@claude` mentions in PRs and issues). For programmatic control, use the **Claude Agent SDK** (Module 13.06).

### Usage Limits

Pro-plan usage is shared between the Claude apps and Claude Code, with session and weekly limits. Check `/status` (or the usage pages). Save usage by: clearing the context between tasks, preferring targeted file references, and delegating exploration to sub-agents.

## Practice

### 🧪 Lab 1: Onboard a Repository

In your Module 12 RAG project: run `/init`, edit `CLAUDE.md`, configure the permissions above, and ask Claude Code to explain the architecture and propose three improvements (plan mode). Evaluate the quality of the explanation.

### 🧪 Lab 2: Customize

Create the `/review` command, the `test-writer` sub-agent, and the formatting hook. Use all three on a real change.

### 🧪 Lab 3: Headless Script

Write a script `scripts/ai_changelog.sh` that uses `claude -p` to generate a changelog entry from `git log` since the last tag.

## Key Takeaways

- Explore → plan → implement → verify → commit, with you steering at each step.
- CLAUDE.md, permissions, commands, sub-agents, hooks, skills, and MCP turn Claude Code into *your* harness.
- Headless mode and the Agent SDK bring it into scripts and CI.

## References

- Claude Code docs: *Quickstart*, *Common workflows*, *Settings*, *Memory*, *Slash commands*, *Sub-agents*, *Hooks*, *MCP*, *Headless mode*, *GitHub Actions*.
- Anthropic, *Claude Code: Best practices for agentic coding*.
