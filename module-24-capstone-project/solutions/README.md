# Module 24 — Reference Notes

There is no single correct DevMentor. During review, these are the points checked most carefully:

## Review Rubric Areas (Qualitative Feedback, Not Scored)

1. **Grounding:** citations point to chunks that actually support the claims; unanswerable questions lead to abstention.
2. **Pedagogy:** the tutor mode guides with questions and hints; it adapts to demonstrated knowledge; it still gives full explanations when you ask conceptual questions.
3. **Harness quality:** least privilege, a sandbox, permission prompts only where they matter, loop and budget limits, honest reporting.
4. **Evals:** launch criteria defined *before* the results; calibrated judges; paired comparisons; error analysis drives the changes.
5. **Security:** indirect injection through papers/repositories cannot trigger consequential tool calls or exfiltrate data (structural defenses, not only detection).
6. **Engineering:** tests, CI, typed code, clear module boundaries, a reproducible setup, observability.
7. **Communication:** a clear README, architecture diagram, ADRs, an honest write-up.

## Example: Assignment-Request Detector (Sketch)

```text
Classify the student's message.
Return JSON {"type": "conceptual_question" | "debugging_help" | "solution_request" | "other",
             "assignment_like": bool, "reason": str}.
"solution_request" + assignment_like=true → tutor policy: ask what they tried, give one hint,
offer a smaller worked example on a *different* problem, then check understanding.
```

Evaluate it with ~40 labeled messages, including tricky ones ("can you check my solution?", which is legitimate, vs. "write the whole function for exercise 3", which is a solution request).

## Spaced Repetition (Minimal SM-2 Sketch)

```python
def sm2(quality: int, reps: int, interval: int, ef: float):
    """quality 0-5. Returns (reps, interval_days, ef)."""
    if quality < 3:
        return 0, 1, ef
    ef = max(1.3, ef + 0.1 - (5 - quality) * (0.08 + (5 - quality) * 0.02))
    reps += 1
    interval = 1 if reps == 1 else 6 if reps == 2 else round(interval * ef)
    return reps, interval, ef
```
