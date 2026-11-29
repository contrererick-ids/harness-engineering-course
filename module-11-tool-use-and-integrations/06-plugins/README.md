# Plugins

## Learning Objectives

- Describe plugin and extension ecosystems for AI tools.
- Understand how Claude Code plugins bundle skills, commands, agents, hooks, and MCP servers.
- Evaluate plugins for security and maintainability.

## Theory

### From Plugins to Standards

| Generation | Example | Mechanism |
|---|---|---|
| 2023 | ChatGPT Plugins (retired) | OpenAPI spec + manifest |
| 2023–24 | Custom GPT Actions | OpenAPI-based actions |
| 2024– | **MCP servers** | Open protocol across clients |
| 2025– | **Agent plugins/extensions** (Claude Code plugins, Gemini CLI extensions, ChatGPT apps built on MCP, IDE extensions) | Bundles of MCP servers + skills + commands + configuration |

### Claude Code Plugins (Example of a Modern Plugin System)

A plugin is a directory (often distributed through a **marketplace**, a Git repository with a catalog) that can contain:

```
my-plugin/
├── .claude-plugin/plugin.json   ← manifest (name, version, description, author)
├── commands/                    ← custom slash commands (Markdown prompts)
├── agents/                      ← sub-agent definitions
├── skills/                      ← Agent Skills (Module 9.03)
├── hooks/                       ← hooks that run on events (e.g., before a tool call)
└── .mcp.json                    ← MCP servers to start
```

Users install plugins with the `/plugin` command and can enable and disable them per project. Teams use plugins to share standardized workflows (code review procedures, deployment commands, internal tool access).

### Evaluating a Plugin or Extension

1. **Source and maintainer:** official, well-known, or anonymous?
2. **Permissions:** which tools, files, network access, and credentials does it need?
3. **Code review:** read hooks, scripts, and MCP server code. Hooks and MCP servers run code on your machine.
4. **Version pinning and updates.**
5. **Context cost:** how many tokens do its tools/skills add?
6. **Overlap:** does it duplicate something you already have?

## Practice

### 🧪 Lab 1: Explore a Marketplace

Browse an official plugin marketplace for Claude Code (or Gemini CLI extensions / VS Code AI extensions). Pick two plugins, read their source, and write a short security and usefulness review using the checklist above.

### 🧪 Lab 2: Package Your Work as a Plugin

Bundle your Module 9 skill and your Module 11 MCP server into a Claude Code plugin with a manifest and one slash command (e.g., `/study`). Install it locally from a directory or a local marketplace and test it. (This will be reused in Module 15.)

## Key Takeaways

- Plugin ecosystems now bundle MCP servers, skills, commands, and hooks.
- Plugins run code with your privileges: review them like dependencies.
- Packaging your own workflows as plugins makes them shareable and reproducible.

## References

- Claude Code docs: *Plugins*, *Plugin marketplaces*, *Hooks*.
- Gemini CLI docs: *Extensions*.
- OpenAI: *Apps SDK* (built on MCP).
