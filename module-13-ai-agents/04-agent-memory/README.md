# Agent Memory

## Learning Objectives

- Apply the memory concepts of Module 8 to long-running agents.
- Implement scratchpads, progress files, and persistent learnings.
- Manage the context across long sessions and between sessions.

## Theory

### Memory Needs of Agents

Agents can run for hours and hundreds of tool calls, far beyond what fits in a context window. They need:

| Need | Technique |
|---|---|
| Current-task state | To-do list, scratchpad in context |
| Long sessions | **Compaction**, tool-result clearing (Module 8.06) |
| Cross-session continuity | **Progress files** (`PROGRESS.md`, `NOTES.md`), git commits, issue trackers |
| Project knowledge | Instruction files (`CLAUDE.md`, `AGENTS.md`), docs |
| Learned lessons | A memory store or file of "gotchas" the agent updates |
| Large data | Files on disk referenced by path, not pasted into context |

### The File System as Memory

Coding agents treat the file system as external memory: they write notes, plans, and intermediate results to files and re-read them later. This approach is transparent, versionable, and inspectable by humans. Anthropic's guidance for long-running agents recommends an initial session that sets up a progress file and a feature checklist, plus incremental commits, so each new session (with a fresh context) can pick up where the last one stopped.

### Memory Tools

Some APIs provide a **memory tool** (the agent creates, reads, and updates files in a memory directory that persists across conversations). You can implement the same thing with simple file tools.

## Practice

### 🧪 Lab 1: Session Handoff

Give your agent a task too large for one session (e.g., implement 6 features). Add instructions to maintain `PROGRESS.md` and commit after each feature. Run it across 3 separate sessions with fresh contexts. Did it resume correctly?

### 🧪 Lab 2: Lessons File

Add a `lessons.md` that the agent appends to when it hits an error that wasted more than 3 steps. Run 10 tasks and inspect what it learned. Are the lessons useful? Are any wrong?

## Key Takeaways

- Long-running agents need external memory: files, commits, progress logs.
- Compaction handles long sessions; progress files handle new sessions.
- Keep memory inspectable and editable by humans.

## References

- Anthropic (2025). *Effective harnesses for long-running agents* (engineering blog).
- Anthropic, *Memory tool* (API docs).
- Packer, C. et al. (2023). *MemGPT*.
