# Module 10 — Solutions

## 01 · Frontend Keys

Anything shipped to the browser is visible to users (DevTools, network tab). A leaked key lets anyone spend your credits, hit your rate limits, and access your account's data. Correct architecture: **browser → your backend (auth, rate limiting, validation) → LLM API**, with the key stored as a server-side secret.

## 03 · Truncation Continuation (Sketch)

```python
def complete(client, model, messages, max_tokens=512, max_rounds=5):
    out = ""
    for _ in range(max_rounds):
        r = client.chat.completions.create(model=model, messages=messages, max_tokens=max_tokens)
        piece = r.choices[0].message.content or ""
        out += piece
        if r.choices[0].finish_reason != "length":
            return out
        messages = messages + [{"role": "assistant", "content": piece},
                               {"role": "user", "content": "Continue exactly where you stopped. Do not repeat anything."}]
    return out
```

## 07 · Cache-Friendly Ordering

`[tool definitions] [system rules] [company handbook] [current date] [user question]`. The static parts go first; the date (which changes daily) and the question (which changes every call) go last, after the cacheable prefix.

## 08 · Token Bucket (Sketch)

```python
import asyncio, time
class TokenBucket:
    def __init__(self, rate_per_sec: float, capacity: int):
        self.rate, self.capacity, self.tokens, self.t = rate_per_sec, capacity, capacity, time.monotonic()
        self.lock = asyncio.Lock()
    async def acquire(self):
        async with self.lock:
            while True:
                now = time.monotonic()
                self.tokens = min(self.capacity, self.tokens + (now - self.t) * self.rate); self.t = now
                if self.tokens >= 1:
                    self.tokens -= 1; return
                await asyncio.sleep((1 - self.tokens) / self.rate)
```
