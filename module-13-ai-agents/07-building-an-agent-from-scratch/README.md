# Building an Agent from Scratch

## Learning Objectives

- Implement a complete, safe coding agent without frameworks.
- Combine tools, a system prompt, loop control, approvals, and compaction.
- Evaluate the agent on automated tasks.

## Practice

### 🧪 Lab: `minicode` Reference Skeleton (Python, OpenAI-Compatible)

```python
import json, os, subprocess, pathlib
from openai import OpenAI

ROOT = pathlib.Path(os.environ.get("AGENT_ROOT", ".")).resolve()
client = OpenAI(base_url=os.environ["LLM_BASE_URL"], api_key=os.environ.get("LLM_API_KEY", "x"))
MODEL = os.environ["LLM_MODEL"]
SAFE_CMDS = ("pytest", "python", "ls", "cat", "git status", "git diff")

def safe(path: str) -> pathlib.Path:
    p = (ROOT / path).resolve()
    if ROOT != p and ROOT not in p.parents:
        raise ValueError("path escapes the workspace")
    return p

def read_file(path: str, start: int = 1, end: int = 400) -> str:
    lines = safe(path).read_text().splitlines()
    return "\n".join(f"{i}\t{l}" for i, l in enumerate(lines[start-1:end], start)) + \
           (f"\n… ({len(lines)} lines total)" if len(lines) > end else "")

def edit_file(path: str, old: str, new: str) -> str:
    p = safe(path); text = p.read_text()
    if text.count(old) != 1:
        return f"error: old string found {text.count(old)} times; it must be unique"
    if not approve(f"edit {path}"): return "error: user rejected the edit"
    p.write_text(text.replace(old, new)); return "ok"

def write_file(path: str, content: str) -> str:
    if not approve(f"write {path}"): return "error: user rejected the write"
    safe(path).write_text(content); return "ok"

def run_command(cmd: str, timeout: int = 60) -> str:
    if not cmd.startswith(SAFE_CMDS) and not approve(f"run: {cmd}"):
        return "error: user rejected the command"
    r = subprocess.run(cmd, shell=True, cwd=ROOT, capture_output=True, text=True, timeout=timeout)
    out = (r.stdout + r.stderr)[-6000:]          # keep the tail; truncate huge outputs
    return f"exit={r.returncode}\n{out}"

def approve(action: str) -> bool:
    return os.environ.get("AUTO_APPROVE") == "1" or input(f"Allow {action}? [y/N] ").lower() == "y"

TOOLS_IMPL = {"read_file": read_file, "edit_file": edit_file, "write_file": write_file, "run_command": run_command}
TOOLS = [  # JSON Schemas for each tool. TODO: complete descriptions (Module 11.02) and add list_dir, grep, todo_write
    {"type": "function", "function": {"name": "read_file", "description": "Read a text file with line numbers.",
     "parameters": {"type": "object", "properties": {"path": {"type": "string"}, "start": {"type": "integer"},
     "end": {"type": "integer"}}, "required": ["path"]}}},
    # ...
]

SYSTEM = """You are minicode, a careful software engineering agent working in a repository.
Procedure: (1) explore relevant files, (2) write a short plan, (3) make minimal, focused edits,
(4) run the tests to verify, (5) report what you changed and how you verified it.
Never claim tests pass unless you ran them. Ask for clarification if the task is ambiguous."""

def run(task: str, max_steps: int = 30):
    messages = [{"role": "system", "content": SYSTEM}, {"role": "user", "content": task}]
    for step in range(max_steps):
        msg = client.chat.completions.create(model=MODEL, messages=messages, tools=TOOLS).choices[0].message
        messages.append(msg.model_dump(exclude_none=True))
        if not msg.tool_calls:
            return msg.content
        for call in msg.tool_calls:
            try:
                result = TOOLS_IMPL[call.function.name](**json.loads(call.function.arguments))
            except Exception as e:
                result = f"error: {type(e).__name__}: {e}"
            messages.append({"role": "tool", "tool_call_id": call.id, "content": str(result)})
        # TODO: token accounting + compaction when near the budget (Module 8.06)
    return "Stopped: step limit reached."
```

### Evaluation Harness

1. Create a sample repository (e.g., a small Python library with tests).
2. Write 10 tasks, each with a verification command (`pytest tests/test_x.py`).
3. For each task: reset the repository (`git checkout . && git clean -fd`), run the agent with `AUTO_APPROVE=1` inside a **disposable copy or container**, then run the verification.
4. Report the success rate, average steps and tokens, and the failure categories.

### Safety Reminder

Run agents that execute commands inside a **container, VM, or disposable directory**, never against your home directory with broad permissions (Module 14.05).

## Key Takeaways

- A useful agent is mostly harness: safe tools, clear procedure, limits, approvals, verification.
- Evaluate agents with automated, reproducible tasks.

## References

- Anthropic, *Claude Code best practices* (as inspiration for the procedure).
- Yang, J. et al. (2024). *SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering*. arXiv:2405.15793.
