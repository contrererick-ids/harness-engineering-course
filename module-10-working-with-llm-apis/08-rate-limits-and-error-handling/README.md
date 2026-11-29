# Rate Limits and Error Handling

## Learning Objectives

- Understand rate-limit dimensions (RPM, TPM, RPD) and quota headers.
- Implement retries with exponential backoff and jitter.
- Distinguish retryable from non-retryable errors, and design fallbacks.

## Theory

### Rate Limits

Providers limit **requests per minute (RPM)**, **tokens per minute (TPM)** (input and output, sometimes separately), and **requests per day (RPD)**. Exceeding them returns **HTTP 429**, often with a `retry-after` header. Free tiers have much lower limits.

### Error Classes

| Status | Meaning | Retry? |
|---|---|---|
| 400 | Invalid request (bad params, context too long) | **No**: fix the request |
| 401 / 403 | Auth/permission | No |
| 404 | Unknown model/endpoint | No |
| 408 / timeouts / connection errors | Transient | Yes |
| 409 | Conflict | Sometimes |
| 429 | Rate limited | Yes, after `retry-after` |
| 500 / 502 / 503 / 529 (overloaded) | Server-side | Yes, with backoff |

Also handle "successful" responses that are not useful: truncated output (`max_tokens`), refusals, invalid JSON, and empty content.

### Exponential Backoff with Jitter

$$\text{delay}_n = \min(\text{cap},\; \text{base}\times 2^n) \times \text{random}(0.5, 1.0)$$

Jitter prevents synchronized retry storms.

```python
import random, time, httpx

RETRYABLE = {408, 409, 429, 500, 502, 503, 504, 529}

def call_with_retries(fn, max_retries=5, base=1.0, cap=30.0):
    for attempt in range(max_retries + 1):
        try:
            return fn()
        except httpx.HTTPStatusError as e:
            status = e.response.status_code
            if status not in RETRYABLE or attempt == max_retries:
                raise
            retry_after = e.response.headers.get("retry-after")
            delay = float(retry_after) if retry_after else min(cap, base * 2 ** attempt) * random.uniform(0.5, 1.0)
        except (httpx.TimeoutException, httpx.TransportError):
            if attempt == max_retries:
                raise
            delay = min(cap, base * 2 ** attempt) * random.uniform(0.5, 1.0)
        time.sleep(delay)
```

Official SDKs already retry common transient errors (configurable `max_retries`). Don't double-wrap aggressively.

### Resilience Patterns

- **Timeouts** on every call (connect + read).
- **Fallback chains:** primary model → secondary model/provider on persistent failure.
- **Circuit breaker:** stop calling a failing provider for a cooldown period.
- **Client-side rate limiting:** token-bucket throttling to stay under limits.
- **Idempotency:** make retried operations safe (especially when tools have side effects).
- **Concurrency control:** use semaphores with async clients.

## Practice

### 🧪 Lab 1: Trigger and Handle 429s

Fire 50 concurrent requests at a free tier with `asyncio` and observe the 429s. Then add a semaphore + token bucket + backoff, and achieve 100% success. Report the total wall-clock time.

### 🧪 Lab 2: Fallback Chain

Implement `chat_with_fallback(messages, chain=["gemini/...", "groq/...", "ollama/qwen2.5:7b"])`. Simulate failures (wrong key, unreachable host) and verify the fallback order and logging.

## Key Takeaways

- Retry only transient errors, with backoff + jitter, honoring `retry-after`.
- Set timeouts, limit concurrency, and plan fallbacks.
- Treat truncation, refusals, and invalid output as errors to handle too.

## References

- AWS Architecture Blog: *Exponential Backoff and Jitter*.
- Provider docs on rate limits and errors.
