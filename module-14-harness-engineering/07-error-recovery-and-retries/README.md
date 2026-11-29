# Error Recovery and Retries

## Learning Objectives

- Classify failure types in agent systems.
- Implement recovery at the API, tool, step, and session levels.
- Build checkpointing and resumption for long-running agents.

## Theory

### Failure Levels

| Level | Examples | Recovery |
|---|---|---|
| API | 429, 5xx, timeouts, overloaded | Backoff + jitter, fallback model (Module 10.08) |
| Model output | Invalid tool arguments, malformed JSON, refusals, truncation | Validation error back to the model; repair retry; raise `max_tokens`; rephrase/route |
| Tool | Command failed, file not found, timeouts | Return a clear error to the model; let it adapt |
| Behavioral | Loops, drift, premature completion, hallucinated success | Loop detection; goal restatement; verification hooks; step limits |
| Session | Crash, context overflow, machine restart | Checkpoints, compaction, resumption |

### Key Techniques

1. **Errors are observations.** Return tool errors to the model with actionable messages instead of crashing. Models are good at recovering when the errors are informative.
2. **Loop detection:** hash the (tool, arguments) pairs; if the same call repeats N times or there has been no progress for K steps, inject a nudge ("You've tried this 3 times; consider a different approach or ask the user") or stop.
3. **Verification gates:** an on-stop hook runs tests; if they fail, the agent continues with the failure output (bounded attempts).
4. **Checkpointing:** persist the messages, to-dos, and environment state (git commit or snapshot) after each step. Resume from the last checkpoint.
5. **Idempotent tools:** retried actions must not duplicate side effects (use idempotency keys for external APIs).
6. **Graceful degradation:** when the budget or steps run out, stop with an honest status report and the next steps, not a fabricated "done".
7. **Escalation:** after N failures, ask the human.

### Checkpoint Format (Example)

```json
{
  "run_id": "2026-11-29T18-00-12Z-ab12",
  "harness_version": "minicode-2.1.0",
  "model": "<model-id>",
  "step": 17,
  "messages_path": "runs/ab12/messages.jsonl",
  "todos": [{"content": "Add validation", "status": "done"}, {"content": "Write tests", "status": "in_progress"}],
  "git_commit": "e3f1c9a",
  "usage": {"input_tokens": 182340, "output_tokens": 9120}
}
```

## Practice

### 🧪 Lab 1: Chaos Testing

Inject faults into `minicode`: random 429/500 errors (10%), tool timeouts, malformed tool output, and a forced process kill at step 8. Implement recovery so that 9/10 tasks still succeed. Report how each fault was handled.

### 🧪 Lab 2: Loop Detector

Implement the loop detector and nudging. Create 3 tasks that tend to cause loops (e.g., an impossible test to fix) and verify that the agent stops gracefully with an honest report.

## Key Takeaways

- Handle failures at every level: API, output, tool, behavior, session.
- Errors are observations; informative messages enable self-recovery.
- Checkpoint, detect loops, verify before "done", and degrade gracefully.

## References

- Anthropic (2025). *Effective harnesses for long-running agents*.
- Temporal.io / durable execution concepts (for production agent orchestration).
