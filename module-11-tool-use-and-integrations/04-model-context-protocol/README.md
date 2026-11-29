# Model Context Protocol

## Learning Objectives

- Explain the problem MCP solves and its architecture.
- Describe MCP primitives: tools, resources, prompts (server side), and sampling, roots, elicitation (client side).
- Compare stdio and Streamable HTTP transports, and understand MCP authorization.
- Evaluate the security risks of MCP servers.

## Theory

### The M × N Problem

Without a standard, each AI app (M) needs a custom integration with each tool or data source (N): M × N integrations. **MCP** (introduced by Anthropic in November 2024 as an open standard, since adopted by OpenAI, Google, Microsoft, and many IDEs and agent tools, and donated to the Linux Foundation's Agentic AI Foundation in late 2025) defines one protocol, so the problem becomes M + N. People often call it "USB-C for AI applications".

### Architecture

```
┌──────────── Host (Claude Desktop, Claude Code, VS Code, ChatGPT, your app) ────────────┐
│   MCP Client ──┐        MCP Client ──┐        MCP Client ──┐                           │
└────────────────┼─────────────────────┼─────────────────────┼───────────────────────────┘
                 │ JSON-RPC            │                     │
          MCP Server: GitHub     MCP Server: Postgres   MCP Server: your course server
```

- **Host:** the AI application the user interacts with.
- **Client:** a connector inside the host, one per server.
- **Server:** a program exposing capabilities.
- Messages use **JSON-RPC 2.0**.

### Server Primitives

| Primitive | Controlled by | Purpose | Example |
|---|---|---|---|
| **Tools** | Model | Actions/functions the model can call | `create_issue`, `run_query` |
| **Resources** | Application | Data the host can load into context | `file:///notes.md`, `db://schema` |
| **Prompts** | User | Reusable templates/workflows (often exposed as slash commands) | `/review_pr` |

### Client Primitives

- **Sampling:** a server asks the client's LLM to generate text (servers can use AI without their own API key).
- **Roots:** the client tells the server which directories or URIs it may operate on.
- **Elicitation:** a server asks the user for additional input via the client.

### Transports

| Transport | How | Use |
|---|---|---|
| **stdio** | The host launches the server as a subprocess; messages over stdin/stdout | Local servers (filesystem, git, local DBs) |
| **Streamable HTTP** | HTTP POST + optional SSE streaming | Remote/hosted servers; multi-user |

Remote servers use **OAuth 2.1-based authorization** as defined in the spec.

### Lifecycle

1. `initialize`: capability negotiation (protocol version, supported features).
2. Discovery: `tools/list`, `resources/list`, `prompts/list`.
3. Operation: `tools/call`, `resources/read`, `prompts/get`; notifications (e.g., `list_changed`).
4. Shutdown.

### Security Risks

| Risk | Description | Mitigation |
|---|---|---|
| Malicious servers | A server can return injected instructions or exfiltrate data | Install only trusted servers; review the code; pin versions |
| Tool poisoning | Hidden instructions in tool descriptions | Inspect tool definitions; use clients that show changes |
| Rug pulls | A server changes tool behavior after you approved it | Pin versions; monitor `list_changed` |
| Over-broad permissions | A filesystem server with access to `~` | Use roots and least privilege |
| Confused deputy / token passthrough | Misuse of OAuth tokens | Follow the spec's authorization guidance |
| Prompt injection via data | Tool results carrying instructions | Treat tool output as untrusted (Module 22) |

## Practice

### 🧪 Lab 1: Use Existing Servers

Install two reference servers in Claude Desktop or Claude Code: the **filesystem** server (restricted to a test folder) and the **fetch** or **git** server. Ask the assistant to complete a task that combines them. Examine which tools were called.

```bash
# Claude Code example (check `claude mcp --help` for the current syntax)
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem ~/mcp-sandbox
```

### 🧪 Lab 2: Watch the Protocol

Run the **MCP Inspector** (`npx @modelcontextprotocol/inspector`) against a reference server. Capture the JSON-RPC messages for `initialize`, `tools/list`, and `tools/call`. Annotate each field.

### ❓ Quiz

1. Who controls tools vs. resources vs. prompts?
2. When would you choose stdio over Streamable HTTP?
3. Name three MCP-specific security risks and one mitigation for each.

## Key Takeaways

- MCP standardizes how AI apps connect to tools and data (M + N instead of M × N).
- Servers expose tools, resources, and prompts; clients offer sampling, roots, and elicitation.
- Treat servers as code with access to your data: trust, least privilege, and review.

## References

- [MCP specification and docs](https://modelcontextprotocol.io/).
- Anthropic (2024). *Introducing the Model Context Protocol*.
- [MCP reference servers](https://github.com/modelcontextprotocol/servers).
- Invariant Labs (2025). *MCP Security Notification: Tool Poisoning Attacks*.
