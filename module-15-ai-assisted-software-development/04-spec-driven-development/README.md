# Spec-Driven Development

## Learning Objectives

- Write specifications that AI agents can implement reliably.
- Use requirements → design → tasks workflows with agents.
- Combine specs with test-driven development (TDD).

## Theory

### Why Specs?

"Vibe coding" (prompting loosely and accepting whatever comes back) works for prototypes but produces inconsistent, hard-to-maintain code at scale. **Spec-driven development** makes intent explicit and reviewable *before* code exists, and gives the agent a stable reference across sessions. Tools such as GitHub Spec Kit and Kiro formalize this workflow.

### A Spec Template

```markdown
# Feature: Streaming answers with citation previews

## Problem / motivation
Users wait ~8 s for full answers and can't see sources quickly.

## Requirements
- R1: Answers stream token by token to the web UI.
- R2: Each citation [id] renders as a chip; hovering shows the chunk title and first 200 chars.
- R3: If retrieval returns nothing relevant, show "Not found in course materials".

## Non-goals
- No authentication; no chat history persistence.

## Design
- Backend: FastAPI SSE endpoint `/api/ask?q=` streaming `{"type": "token"|"citation"|"done"}` events.
- Frontend: vanilla JS + EventSource; citations parsed client-side.

## Acceptance criteria
- [ ] TTFT < 1.5 s on the local model for the 20 benchmark questions (p50).
- [ ] Integration test: the stream contains ≥ 1 citation event for answerable questions.
- [ ] Unanswerable questions show the fallback message (3 test cases).

## Tasks
1. SSE endpoint + unit tests  2. Citation parser + tests  3. UI  4. E2E test with Playwright
```

### Workflow with an Agent

1. **Draft the spec with the AI:** "Interview me about this feature, then write SPEC.md." It can ask you good questions.
2. **Review and edit the spec yourself.** This is where your judgment matters most.
3. **Have the agent create a task plan** from the spec; approve it.
4. **Implement task by task**, each with tests and a commit.
5. **Check against the acceptance criteria**; update the spec if the requirements changed.

### Test-First with Agents

Agents thrive on **clear success signals**: write (or have the agent write) failing tests from the acceptance criteria first, *confirm that they fail*, then ask for an implementation that makes them pass without modifying the tests.

## Practice

### 🧪 Lab: Spec → Tests → Code

For a small feature of your choice, use Claude Code to (1) interview you and draft `SPEC.md`, (2) write failing tests from the acceptance criteria, (3) implement the code until the tests pass, and (4) verify each criterion. Commit at each stage.

## Key Takeaways

- Specs make intent explicit, reviewable, and durable across agent sessions.
- Acceptance criteria → tests → implementation gives agents a verifiable target.
- Your highest-leverage work moves to requirements and review.

## References

- GitHub (2025). *Spec-driven development with AI* and the Spec Kit repository.
- Beck, K. *Test-Driven Development: By Example*.
