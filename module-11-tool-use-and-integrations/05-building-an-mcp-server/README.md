# Building an MCP Server

## Learning Objectives

- Build an MCP server with the official Python (or TypeScript) SDK.
- Expose tools, resources, and prompts with proper validation.
- Test the server with the MCP Inspector and connect it to real clients.

## Theory

### Python SDK (FastMCP API)

```bash
uv init course-mcp && cd course-mcp
uv add "mcp[cli]"
```

```python
# server.py
from pathlib import Path
from mcp.server.fastmcp import FastMCP

COURSE_ROOT = Path("~/harness-engineering-course").expanduser().resolve()
mcp = FastMCP("course-companion")

def _safe_path(rel: str) -> Path:
    p = (COURSE_ROOT / rel).resolve()
    if COURSE_ROOT not in p.parents and p != COURSE_ROOT:
        raise ValueError("Path outside the course repository is not allowed")
    return p

@mcp.tool()
def search_course(query: str, limit: int = 5) -> list[dict]:
    """Search all course READMEs for a keyword or phrase.

    Returns up to `limit` matches with the file path and a short snippet.
    Use this to find which module covers a concept."""
    q, results = query.lower(), []
    for readme in sorted(COURSE_ROOT.glob("module-*/**/README.md")):
        text = readme.read_text(encoding="utf-8")
        idx = text.lower().find(q)
        if idx != -1:
            results.append({"path": str(readme.relative_to(COURSE_ROOT)),
                            "snippet": text[max(0, idx - 80): idx + 120].replace("\n", " ")})
        if len(results) >= limit:
            break
    return results

@mcp.tool()
def get_readme(path: str) -> str:
    """Return the full Markdown of a course README given its relative path
    (for example 'module-04-language-modeling-and-transformers/04-attention-mechanism/README.md')."""
    p = _safe_path(path)
    if p.name != "README.md" or not p.exists():
        raise ValueError(f"No README at '{path}'. Use search_course to find valid paths.")
    return p.read_text(encoding="utf-8")

@mcp.resource("course://modules")
def list_modules() -> str:
    """List of all modules in the course."""
    return "\n".join(d.name for d in sorted(COURSE_ROOT.glob("module-*")) if d.is_dir())

@mcp.prompt()
def study_session(module: str) -> str:
    """Start a focused study session on a module."""
    return (f"I'm studying {module}. First, use get_readme to read its README. "
            "Then quiz me with 5 questions, one at a time, and give feedback after each answer.")

if __name__ == "__main__":
    mcp.run()          # stdio transport by default
```

Key points:

- **Type hints and docstrings become the tool schema and description.** Write them carefully (subtopic 02).
- Raise exceptions with **actionable messages**; the SDK returns them as tool errors.
- **Never print to stdout** in a stdio server (it corrupts the protocol); log to stderr.
- Validate paths and inputs: the model is not trusted.

### Test

```bash
uv run mcp dev server.py          # opens the MCP Inspector
```

### Connect to Clients

**Claude Code:**
```bash
claude mcp add course -- uv --directory /absolute/path/to/course-mcp run server.py
```

**Claude Desktop** (`claude_desktop_config.json`; open it from Settings → Developer):
```json
{
  "mcpServers": {
    "course": {
      "command": "uv",
      "args": ["--directory", "C:\\path\\to\\course-mcp", "run", "server.py"]
    }
  }
}
```

Other clients (VS Code, Cursor, Gemini CLI, ChatGPT developer mode for remote servers) have similar configuration. Check their MCP docs.

### Going Remote

Switch to the Streamable HTTP transport (`mcp.run(transport="streamable-http")`), deploy it behind HTTPS, and add authentication (OAuth per the MCP authorization spec) before exposing it publicly.

### TypeScript Alternative

The official `@modelcontextprotocol/sdk` package provides `McpServer` with `registerTool`/`registerResource`/`registerPrompt` and Zod schemas. Follow the TypeScript quickstart at modelcontextprotocol.io.

## Practice

### 🧪 Lab: Build the Assignment Server

Implement the module assignment step by step:

1. Start with `search_course` and `get_readme`; test them in the Inspector.
2. Add `log_progress` (writes to `progress.json`) and `quiz_me`.
3. Add resources and the prompt.
4. Write pytest tests that call the tool functions directly.
5. Connect it to Claude Code and Claude Desktop. Record a session in which the assistant plans your study week using your progress log.

## Key Takeaways

- With FastMCP, a typed, documented Python function becomes an MCP tool.
- Validate everything, log to stderr, and test with the Inspector.
- Local stdio servers are easy to start with; remote servers need auth and hardening.

## References

- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) and [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk).
- MCP docs: *Build an MCP server* quickstart; *Connect local servers*.
- Claude Code docs: *Connect Claude Code to tools via MCP*.
