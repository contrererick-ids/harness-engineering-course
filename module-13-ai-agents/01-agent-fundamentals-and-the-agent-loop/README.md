# Agent Fundamentals and the Agent Loop

## Learning Objectives

- Define an agent and its components.
- Distinguish workflows from agents, and know when to use each.
- Describe the agent loop and its termination conditions.

## Theory

### Definition

> Agents are systems where LLMs **dynamically direct their own processes and tool usage**, maintaining control over how they accomplish tasks. Workflows are systems where LLMs and tools are orchestrated through **predefined code paths**. (Anthropic, *Building Effective Agents*)

### Components

```
           ┌──────────────── Agent ────────────────┐
 goal ───► │  Model (reasoning, decisions)          │
           │  Instructions (system prompt)          │ ◄─── observations
           │  Tools (actions on the environment)    │ ───► actions
           │  Memory (context + external stores)    │
           │  Harness (loop, permissions, limits)   │
           └────────────────────────────────────────┘
```

### The Agent Loop

```python
while not done and steps < max_steps:
    response = model(context)                    # think + decide
    if response.has_tool_calls:
        results = execute(response.tool_calls)   # act
        context += [response, results]           # observe
    else:
        done = True                              # final answer
```

Termination: final answer, step or budget limit, an explicit `finish` tool, a human stop, or unrecoverable errors.

### When to Use an Agent

Use an agent when the task is **open-ended**, the number of steps is **unpredictable**, the environment provides **feedback** (tests, search results, errors), and errors are **recoverable** or caught by checks. Prefer workflows (Module 7.06) when the steps are known: they are cheaper, faster, and more predictable.

### Autonomy Levels

| Level | Description | Example |
|---|---|---|
| 0 | Single LLM call | Summarize |
| 1 | Workflow/chain | RAG pipeline |
| 2 | Tool-using agent with approvals | Coding agent asking before edits |
| 3 | Autonomous agent with guardrails | Background agent fixing CI failures |
| 4 | Multi-agent, long-horizon | Research swarm |

Capability and risk grow together, so match autonomy to the cost of errors.

### Why Agents Work Now

Better reasoning, reliable tool calling, long context, and **training on agentic tasks with RL** (models practiced in real environments such as terminals, browsers, and repositories). The length of tasks that frontier agents can complete has been growing rapidly (METR, 2025, *Measuring AI Ability to Complete Long Tasks*).

## Practice

### ✍️ Exercise: Workflow or Agent?

Classify and justify: (1) translate 1,000 product descriptions; (2) fix a failing CI build; (3) answer customer FAQs from a knowledge base; (4) research a new market and write a report; (5) extract invoice fields; (6) migrate a codebase from Python 3.8 to 3.12.

### 📖 Reading

Read *Building Effective Agents* in full and summarize each pattern in one sentence with a use case from your own experience.

## Key Takeaways

- Agent = model + tools + loop, where the model decides the next step.
- Use agents for open-ended tasks with feedback; use workflows otherwise.
- Autonomy should match the cost of errors.

## References

- Anthropic (2024). *Building Effective Agents*.
- METR (2025). *Measuring AI Ability to Complete Long Tasks*. arXiv:2503.14499.
- Russell & Norvig, *AIMA*, Chapter 2 (Intelligent Agents).
