# Scripted Automations with LLMs

## Learning Objectives

- Write production-quality automation scripts that call LLMs.
- Schedule them with cron, GitHub Actions, or the Windows Task Scheduler.
- Make them idempotent, observable, and safe.

## Theory

### Design Principles

1. **Idempotency:** re-running does not duplicate work (track processed items by hash/ID in a state file or a database).
2. **Batching and rate limits:** respect free-tier limits (Module 10.08); use batch APIs where available.
3. **Structured outputs + validation** (Module 10.05).
4. **Logging and alerts:** log every run; notify on failures.
5. **Secrets:** environment variables / CI secrets only.
6. **Dry-run mode** for anything with side effects.

### Scheduling Options

| Option | Notes |
|---|---|
| GitHub Actions `schedule` (cron) | Free for public repositories (minutes quotas for private ones); runs in the cloud |
| Windows Task Scheduler | Local; can use Ollama |
| cron (WSL/Linux) | Local |
| n8n schedule trigger | Visual |

```yaml
# .github/workflows/weekly-notes.yml
on:
  schedule: [{ cron: "0 14 * * 1" }]   # Mondays 14:00 UTC
  workflow_dispatch:
jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r requirements.txt && python scripts/process_notes.py
        env: { GEMINI_API_KEY: "${{ secrets.GEMINI_API_KEY }}" }
      - run: |
          git config user.name "notes-bot" && git config user.email "notes-bot@users.noreply.github.com"
          git add notes/ && git commit -m "chore: weekly notes" || echo "nothing to commit"
          git push
```

## Practice

### 🧪 Lab: Idempotent Notes Processor (Assignment Part 2)

Write `process_notes.py`: scan `inbox/` for PDFs/Markdown → skip the ones already processed (via a hash in `state.json`) → extract the text → generate structured notes + flashcards → write to `notes/` → update the state → log a summary. Add `--dry-run`. Schedule it.

## Key Takeaways

- Automations must be idempotent, rate-limited, validated, logged, and secret-safe.
- GitHub Actions cron jobs are free and reliable for cloud API workflows.

## References

- GitHub Actions docs: *Events that trigger workflows — schedule*.
- Microsoft Learn: *Task Scheduler*.
