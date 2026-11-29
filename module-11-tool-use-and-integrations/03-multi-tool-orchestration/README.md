# Multi-Tool Orchestration

## Learning Objectives

- Handle sequential dependencies and parallel tool calls.
- Manage tool results in context efficiently.
- Implement confirmation, timeouts, and safety controls in the tool layer.

## Theory

### Patterns

| Pattern | Example |
|---|---|
| Sequential | `search_flights` → `get_flight_details(id)` → `book_flight(id)` |
| Parallel | `get_weather(A)` + `get_weather(B)` + `get_weather(C)` in one turn |
| Conditional | if `check_inventory` fails → `notify_supplier` |
| Iterative | search → read → refine query → search again |

### Executor Responsibilities

Your harness should:

1. **Dispatch** calls to registered functions (a registry pattern).
2. **Run independent calls concurrently** (with `asyncio.gather`) when they have no side-effect conflicts.
3. **Apply timeouts** per tool.
4. **Validate** arguments (JSON Schema / Pydantic).
5. **Authorize:** check permissions; require **human confirmation** for destructive or external actions.
6. **Truncate/summarize** large results before adding them to the context.
7. **Log** every call (name, arguments, duration, result size, errors).
8. **Limit** iterations and total tool calls per task.

### Tool Search for Large Toolsets

With dozens or hundreds of tools, sending all definitions wastes context and confuses selection. Solutions: **tool search** (retrieve relevant tool definitions on demand, a built-in feature in some APIs), grouping tools into MCP servers that are enabled per task, or a router that preselects tool subsets.

### Code Execution as a Meta-Tool

Instead of many small tools, give the model a sandboxed **code execution** tool and let it write code that calls your APIs (sometimes called "programmatic tool calling" or "code mode"). This reduces round-trips and keeps intermediate data out of the context. It requires strong sandboxing (Module 14).

## Practice

### 🧪 Lab 1: Travel Planner

Implement 5 mock tools (`search_flights`, `search_hotels`, `get_weather`, `convert_currency`, `create_itinerary`) with realistic latency (`asyncio.sleep`). Build an executor with concurrency, timeouts, validation, and a confirmation step for `create_itinerary`. Measure the total latency with sequential vs. parallel execution.

### 🧪 Lab 2: Tool Result Budgeting

Give the agent a `read_file` tool over a repository with large files. Implement result truncation (first N lines + "use `read_file(path, start, end)` for more"). Compare the context usage and success rate with and without truncation.

## Key Takeaways

- The harness, not the model, enforces concurrency, validation, timeouts, and permissions.
- Keep tool results lean; page through large data.
- Use tool search or code execution for large tool surfaces.

## References

- Anthropic docs: *Parallel tool use*, *Tool search tool*, *Programmatic tool calling*.
- Anthropic (2025). *Code execution with MCP: building more efficient agents* (engineering blog).
