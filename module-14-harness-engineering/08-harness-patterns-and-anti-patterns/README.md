# Harness Patterns and Anti-Patterns

## Learning Objectives

- Apply proven harness patterns.
- Recognize and avoid common anti-patterns.
- Review a harness design critically.

## Theory

### Patterns

| Pattern | Description |
|---|---|
| **Explore → Plan → Execute → Verify** | The default operating procedure for agents |
| **Verification-first environment** | Give the agent tests, linters, type checkers, screenshot tools: anything that turns "done" into a checkable fact |
| **Just-in-time context** | Keep lightweight references (paths, URLs, IDs) and load the content with tools when needed, instead of pre-loading everything |
| **Progressive disclosure** | Skills and tool search: load details only when relevant |
| **Compaction + notes** | Summarize history and keep durable notes/progress files for long tasks |
| **Sub-agents for isolation** | Delegate noisy exploration; return condensed results |
| **Deterministic hooks** | Enforce rules with code (format on save, test on stop, block secrets) |
| **Agent-friendly interfaces** | Concise outputs, pagination, actionable errors, line numbers, unique-match editing |
| **Least privilege by default** | Sandbox + allowlists; escalate permissions explicitly |
| **Configuration in the repository** | `AGENTS.md`, settings, skills, commands under version control |
| **Eval-driven iteration** | Change → measure on a task suite → keep or revert |
| **Model-agnostic core** | Abstract the provider; route by task; easy upgrades |

### Anti-Patterns

| Anti-pattern | Why it hurts | Instead |
|---|---|---|
| **Prompt-only safety** ("never delete files") | Models can err or be manipulated | Permissions + sandbox + hooks |
| **Kitchen-sink context** | Distraction, cost, context rot | Curate; retrieve just in time |
| **Tool explosion** (100 thin API wrappers) | Confused selection, token waste | Fewer workflow-level tools; tool search |
| **Unbounded loops** | Runaway cost | Step/token/time budgets |
| **Silent failure** | Agent claims success | Verification gates; honest reporting |
| **Opaque operation** | Impossible to debug | Tracing from day one |
| **Premature multi-agent** | Cost and coordination failures | Single agent first; add sub-agents for clear wins |
| **Over-scaffolding for old weaknesses** | Complexity that newer models don't need | Re-evaluate the scaffolding each model upgrade |
| **Approval fatigue** | Users rubber-stamp everything | Sandboxes and allowlists reduce prompts to what matters |
| **Ambient credentials** | Prompt injection → account compromise | Scoped, short-lived tokens; no secrets in the sandbox |
| **Unversioned prompts/config** | Untraceable regressions | Prompts as code + evals in CI |

## Practice

### 🧪 Lab: Harness Review

Review a teammate's (or an open-source) agent harness, for example the Codex CLI or a GitHub agent project. Produce a written review with: a component map, three patterns used well, three anti-patterns or risks, and prioritized recommendations.

### ✍️ Exercise: Rescue a Bad Harness

A startup's support agent has a 6,000-word system prompt, 80 tools, no sandbox, an admin database key in an environment variable, no traces, and a "max_steps=1000" loop. List the problems in priority order and propose a redesign.

## Key Takeaways

- Good harnesses make success verifiable, context lean, privileges minimal, and behavior observable.
- Most agent failures trace back to harness anti-patterns, not the model.

## References

- Anthropic engineering blog series on agents and Claude Code.
- OpenAI (2025). *A practical guide to building agents*.
- Huyen, C. (2025). *AI Engineering* (O'Reilly), chapters on agents and evaluation.
