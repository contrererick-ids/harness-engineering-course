# Module 8 — Solutions

> Most labs are empirical; below are reference implementations for the core pieces.

## Rolling Summary (Reference)

```python
import tiktoken
enc = tiktoken.get_encoding("o200k_base")
ntok = lambda msgs: sum(len(enc.encode(m["content"])) for m in msgs)

SUMMARY_PROMPT = """Update the running summary with the new conversation excerpt.
Keep: user goals, decisions, facts about the user, open questions, and next steps.
Drop: greetings, repetition, and resolved tangents. Max 250 words. Use the headings
Goal / Decisions / Facts / Open / Next.

<running_summary>{summary}</running_summary>
<excerpt>{excerpt}</excerpt>"""

def compact(history, summary, llm, budget=4000):
    if ntok(history) <= budget:
        return history, summary
    half = len(history) // 2
    old, recent = history[:half], history[half:]
    excerpt = "\n".join(f'{m["role"]}: {m["content"]}' for m in old)
    summary = llm(SUMMARY_PROMPT.format(summary=summary, excerpt=excerpt))
    return recent, summary

def build_messages(system, summary, memories, history, user_msg):
    sys = f"{system}\n\n<user_memories>\n{memories}\n</user_memories>\n\n<conversation_summary>\n{summary}\n</conversation_summary>"
    return [{"role": "system", "content": sys}, *history, {"role": "user", "content": user_msg}]
```

## Fact Extraction Prompt (Reference)

```text
From the conversation below, extract only DURABLE facts about the user that would help
in future, unrelated conversations (preferences, background, long-term goals, constraints).
Exclude: one-off requests, temporary states ("I'm tired"), and facts about third parties.
Return a JSON array: [{"fact": str, "category": "preference"|"background"|"goal"|"constraint",
"confidence": 0-1}]. Return [] if there are none.
<conversation>…</conversation>
```

## Expected Results (Typical)

- **Distraction test (8.01):** accuracy usually degrades gradually as irrelevant pages are added, more for smaller models.
- **Quote-first (8.02):** improves citation correctness markedly; overall accuracy gains depend on the model.
- **Structured vs. free-form compaction (8.06):** structured summaries retain noticeably more decisions and open tasks.
