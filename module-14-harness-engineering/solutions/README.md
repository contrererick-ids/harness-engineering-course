# Module 14 — Solutions

## 07 · Loop Detector (Reference)

```python
import hashlib, json
from collections import Counter

class LoopDetector:
    def __init__(self, max_repeats: int = 3, window: int = 12):
        self.calls, self.max_repeats, self.window = [], max_repeats, window
    def observe(self, name: str, args: dict) -> str | None:
        key = hashlib.sha1(f"{name}:{json.dumps(args, sort_keys=True)}".encode()).hexdigest()
        self.calls = (self.calls + [key])[-self.window:]
        if Counter(self.calls)[key] >= self.max_repeats:
            return ("You have repeated the same action several times without progress. "
                    "Step back: summarize what you know, consider a different approach, "
                    "or stop and explain what is blocking you.")
        return None
```

## 08 · Rescue a Bad Harness (Priority Order)

1. **Remove the admin DB key** from the agent's environment; replace it with scoped, read-mostly API tools with per-user authorization. (Prompt injection + an admin key = data breach.)
2. **Sandbox and permissions:** no shell or direct DB access; consequential actions (refunds, account changes) require confirmation or are restricted by policy.
3. **Bound the loop:** max ~20–30 steps, token/time budgets, escalation to a human.
4. **Add tracing** (every LLM/tool call) and a basic dashboard; start a failure taxonomy.
5. **Consolidate the tools:** 80 → ~10–15 workflow-level tools with clear descriptions; tool search for the rare ones.
6. **Rewrite the system prompt:** ~500–1,000 words of principles + examples at the right altitude; move procedures into skills/retrieved docs.
7. **Build an eval suite** from real tickets before changing anything else, and measure every change.
