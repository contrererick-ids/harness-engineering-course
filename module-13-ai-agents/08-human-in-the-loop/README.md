# Human-in-the-Loop

## Learning Objectives

- Design approval, review, and intervention points for agents.
- Balance autonomy with oversight based on risk.
- Build UX patterns that keep humans informed without overwhelming them.

## Theory

### Intervention Points

| Point | Example |
|---|---|
| **Before execution** | Approve a plan |
| **Before consequential actions** | Confirm sending email, deleting files, payments, deploys |
| **On uncertainty** | The agent asks a clarifying question |
| **On failure** | Escalate after N failed attempts |
| **After completion** | Review the PR/report before it takes effect |

### Risk-Based Autonomy

Classify actions by **reversibility** and **blast radius**:

| | Reversible | Irreversible |
|---|---|---|
| **Local / low impact** | Auto-approve (read files, run tests) | Confirm (delete local files) |
| **External / high impact** | Confirm (push to a branch) | Require explicit approval + review (deploy to prod, send money, email customers) |

### Permission Modes (as in Coding Agents)

- **Ask every time** (default for risky tools).
- **Allowlists** (e.g., allow `npm test`, deny `rm -rf`).
- **Accept edits** mode for file changes in a sandbox.
- **Plan mode:** the agent proposes, the human approves, then it executes.

### UX Principles

1. **Show intent before action:** "I will modify 3 files: …".
2. **Summarize, don't dump:** concise progress updates; details on demand.
3. **Make interruption easy:** stop, redirect, or edit the plan at any time.
4. **Avoid approval fatigue:** too many prompts train people to click "yes" blindly. Use sandboxes and allowlists to reduce the prompts to those that matter.
5. **Leave an audit trail:** log actions for later review.

## Practice

### 🧪 Lab 1: Permission Policy

Implement a policy engine for `minicode`: a YAML file with `allow`, `ask`, and `deny` rules (glob patterns for commands and paths). Test it with 20 actions.

### 🧪 Lab 2: Plan Mode

Add a `--plan` flag: the agent explores read-only, produces a plan, waits for approval or edits, and then executes.

### ✍️ Exercise

Design the human-in-the-loop policy for an agent that manages a small business's online store (inventory, prices, customer emails, refunds).

## Key Takeaways

- Match oversight to reversibility and blast radius.
- Confirm consequential actions; auto-approve safe ones inside sandboxes.
- Good HITL UX shows intent, allows interruption, and avoids approval fatigue.

## References

- Anthropic, *Claude Code permissions* docs; *Framework for safe and trustworthy agents* (2025).
- Amershi, S. et al. (2019). *Guidelines for Human-AI Interaction*. CHI.
- LangGraph docs: *Human-in-the-loop*.
