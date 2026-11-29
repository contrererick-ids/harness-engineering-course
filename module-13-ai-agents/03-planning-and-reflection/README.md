# Planning and Reflection

## Learning Objectives

- Implement plan-and-execute agents.
- Use reflection and self-critique to improve agent outcomes.
- Use task lists (to-dos) and verification as practical planning tools.

## Theory

### Planning Approaches

| Approach | Description |
|---|---|
| **Plan-and-execute** | Generate a plan first, then execute the steps (optionally replanning). Good for long tasks |
| **To-do lists** | The agent maintains a checklist tool (`todo_write`) and updates it as it goes. Used by coding agents; simple and effective |
| **Hierarchical planning** | High-level goals → subgoals → actions |
| **Tree search** | Explore alternatives and backtrack (Tree of Thoughts, LATS) |

### Reflection

- **Reflexion** (Shinn et al., 2023): after a failure, the agent writes a verbal reflection ("I failed because I didn't check the edge case…") and stores it in memory for the next attempt.
- **Self-critique / evaluator-optimizer:** a critic (the same or another model) reviews the output against criteria.
- **Verification by environment:** run tests, linters, type checkers; check that outputs match the requirements. **External verification beats self-assessment**: models are often poor judges of their own correctness without feedback (Huang et al., 2023).

### Practical Recipe for Long Tasks

1. **Understand:** explore the environment and restate the goal.
2. **Plan:** write a to-do list with verifiable steps.
3. **Execute** step by step, updating the list.
4. **Verify** each step with concrete checks.
5. **Reflect** on failures and adjust the plan.
6. **Report** what was done, what was verified, and what remains.

## Practice

### 🧪 Lab 1: To-Do-Driven Agent

Add a `todo_write(items: list[{content, status}])` tool to your agent. Compare task success on 5 multi-step tasks with and without the tool.

### 🧪 Lab 2: Reflexion on Coding Problems

On 15 programming problems with unit tests, compare a single attempt, retrying with test feedback, and retrying with test feedback + a verbal reflection. Report pass@1 after up to 3 attempts.

## Key Takeaways

- Explicit plans and to-do lists keep agents on track over many steps.
- Reflection works best when grounded in environment feedback (tests, errors).
- Always end with verification and an honest report.

## References

- Shinn, N. et al. (2023). *Reflexion*. arXiv:2303.11366.
- Wang, L. et al. (2023). *Plan-and-Solve Prompting*. arXiv:2305.04091.
- Huang, J. et al. (2023). *Large Language Models Cannot Self-Correct Reasoning Yet*. arXiv:2310.01798.
- Zhou, A. et al. (2023). *Language Agent Tree Search (LATS)*. arXiv:2310.04406.
