# Harness Components

## Learning Objectives

- Describe each harness component and its design options.
- Make explicit design decisions for each component of an agent.

## Theory

### Component Reference

| Component | Responsibilities | Key design questions |
|---|---|---|
| **Agent loop** | Call model → execute tools → append results → repeat | Max steps? Streaming? Parallel tools? Interruptibility? |
| **Instructions** | System prompt, project files (`AGENTS.md`/`CLAUDE.md`), skills | What is always loaded vs. loaded on demand? |
| **Tools** | Actions on the environment | Generic (bash) vs. specific? Granularity? Output size? |
| **Context manager** | Assemble, order, budget, and compact context | Compaction trigger? Tool-result clearing? What persists? |
| **Memory** | Cross-step and cross-session state | Files, DB, vector store? Who writes it? |
| **Permissions** | Decide which actions need approval | Allow/ask/deny policy? Modes? |
| **Sandbox** | Isolate execution | Container/VM? Network? Filesystem scope? |
| **Guardrails** | Validate inputs/outputs, enforce policy | What is blocked, flagged, or rewritten? |
| **Verification** | Check work | Tests, linters, validators, LLM judges? |
| **Recovery** | Handle failures | Retries, fallbacks, checkpoints, resumption? |
| **Observability** | Traces, metrics, logs | What do we record? Where? Privacy? |
| **Interface** | CLI, IDE, chat, API, background jobs | How does the human steer and review? |
| **Model configuration** | Model choice, effort, routing | One model or several? Effort per step? |

### Configuration as Code

Mature harnesses expose their behavior through **configuration files** checked into the repository, for example:

```
.agent/
├── AGENTS.md            # project instructions (architecture, commands, conventions)
├── settings.yaml        # model, permissions, sandbox, context policy
├── skills/              # on-demand procedures
├── commands/            # reusable slash commands
├── hooks/               # scripts run on events (pre-tool, post-edit, on-stop)
└── mcp.json             # external tool servers
```

Claude Code (`CLAUDE.md`, `.claude/settings.json`, skills, commands, sub-agents, hooks, MCP) and Codex (`AGENTS.md`, `config.toml`) follow this structure. You will configure one in depth in Module 15.

### Hooks

**Hooks** are deterministic scripts the harness runs at lifecycle events, for example: before a tool call (block dangerous commands), after a file edit (run the formatter/linter), when the agent stops (run tests and send the failures back), or at session start (load context). They move rules from "please remember to…" in a prompt into **guaranteed behavior**.

## Practice

### 🧪 Lab: Design Document

Write a design document for `minicode` v2 that fills in the component table with your concrete choices and the reasoning behind each one. Include a sequence diagram of one full step (model call → permission check → sandboxed tool execution → guardrail check → context update → trace emission).

### 🧪 Lab: Implement Hooks

Add a hooks system to `minicode`: `pre_tool(name, args) -> allow|deny|modify`, `post_tool(name, args, result)`, `on_stop(final_message) -> continue_with(feedback) | stop`. Implement a post-edit formatter hook and an on-stop hook that runs the tests and feeds the failures back to the agent.

## Key Takeaways

- A harness is a set of components, each with explicit design choices.
- Configuration as code makes harness behavior reviewable and shareable.
- Hooks turn soft prompt rules into hard guarantees.

## References

- Claude Code docs: *Settings*, *Hooks*, *Memory (CLAUDE.md)*, *Sub-agents*.
- [AGENTS.md](https://agents.md/) open format.
- OpenAI Codex CLI documentation.
