# Multi-Agent Systems

## Learning Objectives

- Describe multi-agent architectures: orchestrator–workers, handoffs, pipelines, debate.
- Understand when multiple agents help and when they hurt.
- Implement a sub-agent pattern with context isolation.

## Theory

### Architectures

| Pattern | Description | Example |
|---|---|---|
| **Orchestrator–workers** | A lead agent decomposes the task and spawns sub-agents in parallel; it synthesizes their results | Deep research (Anthropic's multi-agent research system) |
| **Sub-agents for context isolation** | Delegate a noisy sub-task (search a codebase, read 50 files) to a fresh context; return a summary | Coding agents' "explore" sub-agents |
| **Handoffs** | Specialized agents transfer control (triage → billing agent) | Customer support (OpenAI Agents SDK handoffs) |
| **Pipeline / assembly line** | Fixed roles in sequence (planner → coder → reviewer → tester) | Code generation systems (MetaGPT, ChatDev) |
| **Debate / critique** | Agents argue or review each other's answers | Improving factuality (Du et al., 2023) |
| **Generator–verifier** | One proposes, another checks | Math, code |

### When Multi-Agent Helps

- **Parallelizable breadth:** many independent sub-questions or files.
- **Context isolation:** sub-tasks that would pollute the main context.
- **Specialization:** different tools, prompts, or models per role.

Anthropic reported that its multi-agent research system outperformed a single agent on breadth-heavy research, but it used about **15× more tokens** than chat. Token usage explained much of the performance variance.

### When It Hurts

- Tightly coupled tasks (e.g., most coding edits) where agents need shared, consistent context, which causes conflicting decisions (Cognition, 2025, *Don't Build Multi-Agents*).
- Cost and latency multiply.
- Coordination failures: duplicated work, lost information in handoffs, error cascades (Cemri et al., 2025, *Why Do Multi-Agent LLM Systems Fail?*).

**Rule of thumb:** start with a single agent. Add sub-agents for clearly separable, read-heavy, or parallel sub-tasks with **explicit task descriptions and output formats**.

### Writing Good Sub-Agent Tasks

Each delegation should state the objective, the context it needs, constraints, tools allowed, the output format, and the effort/scope limit (e.g., "Search for at most 10 minutes; return a list of ≤ 5 files with reasons").

## Practice

### 🧪 Lab 1: Research Orchestrator

Build an orchestrator that decomposes a research question into 3–5 sub-questions, runs a sub-agent per sub-question in parallel (each with search + fetch tools), and synthesizes a cited report. Compare the quality, tokens, and time with a single agent.

### 🧪 Lab 2: Explore Sub-Agent

Add a `delegate_explore(task)` tool to your coding agent that runs a read-only sub-agent and returns a summary. Measure the main agent's context usage on large-repository tasks with and without it.

## Key Takeaways

- Multi-agent systems excel at parallel, separable, read-heavy work.
- They cost more and fail at coordination on tightly coupled tasks.
- Delegate with precise briefs; isolate context; synthesize carefully.

## References

- Anthropic (2025). *How we built our multi-agent research system* (engineering blog).
- Cognition (2025). *Don't Build Multi-Agents*.
- Cemri, M. et al. (2025). *Why Do Multi-Agent LLM Systems Fail?* arXiv:2503.13657.
- Du, Y. et al. (2023). *Improving Factuality and Reasoning through Multiagent Debate*. arXiv:2305.14325.
