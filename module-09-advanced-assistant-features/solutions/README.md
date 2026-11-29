# Module 9 — Solutions

## 03 · Skills: Reference `validate_cards.py`

```python
#!/usr/bin/env python3
"""Validate a flashcard CSV: question,answer,tags. Exit 1 on errors."""
import csv, sys

def main(path: str) -> int:
    errors, seen = [], set()
    with open(path, newline="", encoding="utf-8") as f:
        for i, row in enumerate(csv.reader(f), start=1):
            if len(row) != 3:
                errors.append(f"line {i}: expected 3 columns, got {len(row)}"); continue
            q, a, tags = (c.strip() for c in row)
            if not q or not a:
                errors.append(f"line {i}: empty question or answer")
            if len(a.split()) > 40:
                errors.append(f"line {i}: answer longer than 40 words")
            key = q.lower()
            if key in seen:
                errors.append(f"line {i}: duplicate question")
            seen.add(key)
            if not tags:
                errors.append(f"line {i}: missing tags")
    print("\n".join(errors) or f"OK: {len(seen)} cards")
    return 1 if errors else 0

if __name__ == "__main__":
    sys.exit(main(sys.argv[1]))
```

**Good description example:**
> `description: Converts lecture notes, course READMEs, or documents into Anki-compatible flashcard CSV files with tags. Use when the user asks for flashcards, study cards, spaced repetition, or exam review material from provided content.`

**Trigger test expectations:** should trigger on "make flashcards from these notes" and "I need Anki cards for Module 4"; should **not** trigger on "explain attention" or "summarize this paper".

## 04 · Connector Policy (Example)

- Connect: Google Calendar (read), Google Drive (read, only a course folder), GitHub (only my repositories).
- Never connect: banking, health portals, my primary email with write access.
- Rules: write actions always require confirmation; disconnect after the project ends; never process documents from unknown senders with connectors active.

## 08 · Browser Agent Task Classification (Example)

| Task | Class | Reason |
|---|---|---|
| Compare laptop prices across stores | Safe | Read-only, public data |
| Fill a university form with my data | Needs confirmation | Personal data; review before submit |
| Book a flight | Needs confirmation | Financial and irreversible |
| Collect free course listings | Safe | Read-only |
| Log in to my bank to download statements | Never delegate | High-value credentials; injection risk |
