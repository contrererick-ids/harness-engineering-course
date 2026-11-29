# Module 11: Tool Use and Integrations

**Estimated effort:** 15 hours · **Prerequisites:** Module 10

## Overview

Tools turn a language model from a text generator into a system that can **act**: query databases, call APIs, run code, read files, and control applications. This module covers function calling from first principles, the design of tools that models use well, orchestration of multiple tools, the **Model Context Protocol (MCP)** as the open standard for connecting AI to tools and data, building your own MCP server, and the plugin ecosystems built on top of these ideas.

## Learning Objectives

- Implement the function-calling loop from scratch with free APIs and local models.
- Design tool names, descriptions, and schemas that models use reliably.
- Orchestrate sequential and parallel tool calls with error handling.
- Explain MCP's architecture: hosts, clients, servers, tools, resources, prompts, transports.
- Build, test, and connect an MCP server to Claude Desktop/Claude Code and other clients.
- Understand plugin systems and their security implications.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Function Calling](01-function-calling/) | 📖 🧪 |
| 02 | [Tool Schema Design](02-tool-schema-design/) | 📖 🧪 |
| 03 | [Multi-Tool Orchestration](03-multi-tool-orchestration/) | 📖 🧪 |
| 04 | [Model Context Protocol](04-model-context-protocol/) | 📖 🧪 |
| 05 | [Building an MCP Server](05-building-an-mcp-server/) | 🧪 |
| 06 | [Plugins](06-plugins/) | 📖 🧪 |

## 🛠️ Module Assignment: Course Companion MCP Server

Build an MCP server in `submissions/module-11-tool-use-and-integrations/` (Python or TypeScript) that exposes **this course repository** to AI clients:

1. **Tools:** `search_course(query)` (keyword or BM25 search over all READMEs), `get_subtopic(module, subtopic)`, `list_assignments()`, `log_progress(module, subtopic, notes)` (writes to a local JSON file), `quiz_me(module)` (returns random exercises from the module).
2. **Resources:** each module README as a resource (`course://module-07/README`).
3. **Prompts:** a `study_session` prompt template.
4. Input validation, helpful error messages, and path-traversal protection.
5. Tests with the MCP Inspector and automated tests for each tool.
6. Configuration instructions for Claude Desktop **and** Claude Code (or another MCP client), with screenshots of a real session.

## Recommended Resources

- [modelcontextprotocol.io](https://modelcontextprotocol.io/): specification, SDKs, and tutorials.
- Anthropic, *Tool use* docs and *Writing effective tools for agents* (engineering blog, 2025).
- OpenAI, *Function calling* guide; Google, *Function calling with the Gemini API*.

## Solutions

See [solutions/](solutions/).
