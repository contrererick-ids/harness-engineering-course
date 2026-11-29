# Module 13 — Solutions

## 01 · Workflow or Agent?

1. **Workflow** (batch map with a fixed prompt; maybe a quality-check step).
2. **Agent** (unknown steps: read logs, reproduce, edit, re-run; the environment gives feedback).
3. **Workflow** (RAG pipeline), with an escalation route to humans.
4. **Agent** (open-ended research), possibly multi-agent for breadth.
5. **Workflow** (single structured extraction call + validation).
6. **Agent** with a plan and to-do list, verified by tests. Large migrations benefit from a workflow wrapper that runs the agent file by file.

## 07 · Missing Tool Schemas (Reference)

```python
{"type": "function", "function": {"name": "edit_file",
  "description": "Replace one exact, unique occurrence of `old` with `new` in a file. Read the file first; include enough surrounding text in `old` to make it unique. Fails if `old` occurs 0 or 2+ times.",
  "parameters": {"type": "object", "properties": {
      "path": {"type": "string", "description": "Path relative to the repository root"},
      "old": {"type": "string"}, "new": {"type": "string"}},
    "required": ["path", "old", "new"], "additionalProperties": False}}}
```

## 08 · Online Store HITL Policy (Example)

| Action | Policy |
|---|---|
| Read inventory and orders, draft replies | Auto |
| Update stock counts from supplier feed | Auto with daily summary |
| Change prices by ≤ 5% | Confirm in batch (daily digest) |
| Change prices by > 5%, launch discounts | Explicit approval |
| Send emails to customers | Approve templates once; individual emails auto-sent only from approved templates; free-form emails need approval |
| Refunds | ≤ $20 auto with log; above that, explicit approval |
| Delete products / customer data | Never autonomous |
