# Choosing the Right Tool

## Learning Objectives

- Apply a structured decision framework to select AI tools and models.
- Balance quality, cost, latency, privacy, and integration requirements.
- Design a personal multi-tool workflow.

## Theory

### Decision Framework

Ask, in order:

1. **What is the task type?** Generation, transformation, extraction, reasoning, coding, research, media.
2. **What does failure cost?** Low (brainstorming) → any tool. High (legal, medical, production code) → strongest model + verification + human review.
3. **Is the data sensitive?** If yes: enterprise/API terms with no training, or local models.
4. **What context is needed?** Long documents → long context or RAG; your files → projects/connectors.
5. **What integrations?** IDE, GitHub, Google Workspace, Microsoft 365.
6. **Latency and volume?** Real-time or high volume → fast/cheap tier; one-off deep work → flagship/reasoning.
7. **Budget?** Free tiers → paid plan → API pay-as-you-go → local.

### Matching Tasks to Tools (Starting Point)

| Task | Good default |
|---|---|
| Quick question, rewriting | Any free assistant |
| Factual/current question | Search-enabled assistant; verify citations |
| Study your own PDFs | NotebookLM or Claude/ChatGPT Projects |
| Deep literature review | Deep research mode + Semantic Scholar + manual verification |
| Coding in a repository | Agentic coding tool (Claude Code with your Pro plan; Module 15) |
| Inline code completion | IDE assistant (GitHub Copilot free for students) |
| Bulk data processing | API with a fast/cheap model, batch API |
| Private/offline work | Local model via Ollama/LM Studio (Module 18) |
| Images/audio/video | Specialized generators (Module 19) |

### Model Routing (Preview)

Production systems often **route** requests: a small model handles easy ones and escalates hard ones to a flagship model. You will implement this in Module 21.

### Avoiding Lock-In

- Keep prompts and evals provider-agnostic.
- Use abstraction layers (LiteLLM, OpenAI-compatible endpoints, MCP).
- Re-evaluate quarterly: the best tool changes often.

## Practice

### ✍️ Exercise: Decision Records

Write three short **Architecture Decision Records** (ADRs) for tool choices:

```markdown
# ADR-001: Tool for <task>
## Context
## Options considered
## Decision
## Consequences (cost, risk, lock-in)
```

### 🧪 Lab: Design Your Personal Stack

Draw a diagram of your personal AI workflow for one week of studying: which tool you use at each step (reading, note-taking, coding, testing, writing, reviewing), and why. Include a privacy rule and a verification rule.

## Key Takeaways

- Choose tools by task, failure cost, data sensitivity, context, integration, latency, and budget.
- Stay provider-agnostic and re-evaluate often.

## References

- Nygard, M. (2011). *Documenting Architecture Decisions*.
- [LiteLLM documentation](https://docs.litellm.ai/).
