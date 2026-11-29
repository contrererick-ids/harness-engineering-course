# Module 15 — Solutions

## 03 · Headless Changelog Script (Reference)

```bash
#!/usr/bin/env bash
set -euo pipefail
last_tag=$(git describe --tags --abbrev=0 2>/dev/null || git rev-list --max-parents=0 HEAD)
git log "${last_tag}..HEAD" --pretty=format:'%h %s' > /tmp/commits.txt
claude -p "Write a Keep-a-Changelog style entry (Added/Changed/Fixed) for these commits. \
Group related commits, omit chores, and output Markdown only:
$(cat /tmp/commits.txt)"
```

## 06 · Expected Results for "Catch the Plants"

AI reviewers usually catch the SQL injection and the off-by-one reliably. The missing auth check is caught only when the reviewer sees the routing/authorization context. Hallucinated functions are caught when the reviewer can search the codebase. The weakened test is often missed unless the rubric explicitly asks it to review test changes, which is a good argument for including that line in your rubric.

## 07 · Example Personal AI Coding Rules

1. Read the code before asking for changes; reference files explicitly.
2. Plan mode for anything touching more than 3 files.
3. Never accept a diff I can't explain.
4. Tests first for bug fixes (reproduce → fix → regression test).
5. Agents may not modify existing tests without my explicit approval.
6. One task per session; `/clear` between tasks.
7. Commit after each verified step.
8. Verify every new dependency exists and is maintained.
9. No secrets or personal data in prompts.
10. Weekly no-AI practice: one algorithm problem, one debugging session.
