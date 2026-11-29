# Module 11 — Solutions

## 01 · Safe Calculator (Reference)

```python
import ast, operator as op
OPS = {ast.Add: op.add, ast.Sub: op.sub, ast.Mult: op.mul, ast.Div: op.truediv,
       ast.Pow: op.pow, ast.USub: op.neg, ast.Mod: op.mod}
def calculate(expression: str) -> float:
    def ev(node):
        if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)): return node.value
        if isinstance(node, ast.BinOp) and type(node.op) in OPS: return OPS[type(node.op)](ev(node.left), ev(node.right))
        if isinstance(node, ast.UnaryOp) and type(node.op) in OPS: return OPS[type(node.op)](ev(node.operand))
        raise ValueError(f"Unsupported expression element: {ast.dump(node)}")
    if len(expression) > 200: raise ValueError("Expression too long")
    return ev(ast.parse(expression, mode="eval").body)
```

## 02 · Todo Toolset Redesign

- `todo_list(status: "open"|"done"|"all" = "open", query: str | None, limit: int = 20, cursor: str | None)`: filtered, paginated, concise output (id, title, due date, status).
- `todo_create(title: str, due_date: str | None (YYYY-MM-DD), tags: list[str] = [])`.
- `todo_update(todo_id: str, title?: str, due_date?: str, status?: "open"|"done", tags?: list[str])`: explicit fields instead of an opaque `data` object; `additionalProperties: false`.
- `todo_delete(todo_id: str)`: description states it is irreversible; the harness requires confirmation.

Namespaced names, explicit fields, enums, pagination, and clear side effects.

## 04 · MCP Quiz

1. Tools: the **model** decides to call them. Resources: the **application/host** decides what to load. Prompts: the **user** chooses them (e.g., slash commands).
2. stdio for local, single-user servers launched by the host (filesystem, local git, local DB). Streamable HTTP for remote, shared, or hosted servers.
3. Tool poisoning → inspect definitions and use clients that surface changes; rug pulls → pin versions and review updates; over-broad access → roots and least-privilege configuration; injection through results → treat tool output as untrusted data and require confirmation for consequential actions.
