# Context Compression and Summarization

## Learning Objectives

- Implement rolling summaries and conversation compaction.
- Apply selective context techniques: retrieval, filtering, and tool-result trimming.
- Measure the information loss caused by compression.

## Theory

### Why Compress?

Long sessions (especially agents) accumulate history and tool outputs until they hit the window, the cost becomes prohibitive, or quality degrades from context rot. Compression keeps the **signal** and drops the **noise**.

### Techniques

| Technique | Description |
|---|---|
| **Truncation / sliding window** | Keep the last N turns |
| **Rolling summary** | Summarize older turns into a running summary; keep recent turns verbatim |
| **Compaction** | Periodically replace the whole history with a structured summary: goals, decisions, current state, open tasks, key facts (used by coding agents when the context fills up) |
| **Tool-result clearing** | Drop or shorten old tool outputs (file contents, search results) once used |
| **Selective retrieval** | Store everything externally; retrieve only the relevant pieces |
| **Structured note-taking** | The model maintains a notes file it can re-read (agentic memory) |
| **Sub-agent isolation** | Delegate a sub-task to a separate context; return only a condensed result (Module 13) |
| **Prompt compression** | Algorithms that drop low-information tokens (LLMLingua) |

### A Good Compaction Summary

```markdown
## Session state (compacted at turn 57)
- **Goal:** build a CLI chatbot with memory for the Module 8 assignment.
- **Decisions:** Python + SQLite; token budget 8k; summaries via a free Gemini model.
- **Done:** token counter, rolling summary.
- **In progress:** fact extraction (bug: duplicates on restart).
- **Next steps:** dedupe facts by embedding similarity > 0.9.
- **Key facts:** user prefers Spanish explanations; tests run with `pytest -q`.
```

Structured summaries preserve **decisions and open threads**, which free-form summaries tend to lose.

### Measuring Information Loss

Create question sets about early parts of a conversation ("What database did we choose?") and compare the answer accuracy with full context vs. compressed context.

## Practice

### 🧪 Lab 1: Rolling Summary

Implement a rolling summary that triggers when the history exceeds 4,000 tokens: summarize the oldest half into the running summary. Test it with a 60-turn conversation and probe its recall with 10 questions.

### 🧪 Lab 2: Compaction Prompt Showdown

Compare a free-form summary prompt and the structured compaction template above. Measure recall of decisions, facts, and open tasks.

### 🧪 Lab 3: Observe a Real Agent

Use Claude Code (Module 15 preview) on a small repository for a long session, and observe how it handles context (e.g., the `/compact` and `/context` commands, if available in your version). Note what it keeps.

## Key Takeaways

- Compress to keep signal: summaries, compaction, tool-result clearing, retrieval.
- Structured summaries preserve decisions and open tasks.
- Always measure what compression loses.

## References

- Jiang, H. et al. (2023). *LLMLingua: Compressing Prompts for Accelerated Inference*. arXiv:2310.05736.
- Anthropic (2025). *Effective context engineering for AI agents* (compaction, note-taking, sub-agents).
- Claude Code documentation: context management commands.
