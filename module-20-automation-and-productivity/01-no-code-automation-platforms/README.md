# No-Code Automation Platforms

## Learning Objectives

- Compare n8n, Zapier, Make, and others.
- Build workflows with triggers, AI steps, conditions, and integrations.
- Use AI agent nodes and MCP inside automation platforms.

## Theory

| Platform | Model | Free option | Notes |
|---|---|---|---|
| **n8n** | Fair-code, self-hostable | Self-host (Docker) | AI/LangChain nodes, agent nodes, MCP support, code nodes |
| **Zapier** | SaaS | Limited free tier | Huge integration catalog, AI actions, MCP |
| **Make** | SaaS | Free tier | Visual scenarios, good for complex branching |
| Power Automate | Microsoft | Included in some M365 plans | Microsoft ecosystem |
| Activepieces, Node-RED | Open source | Self-host | Alternatives |

### Workflow Anatomy

```
Trigger (schedule / webhook / new email / new file)
   → Fetch data (HTTP, RSS, API)
   → AI step (summarize / classify / extract / agent with tools)
   → Condition (if category == "urgent")
   → Actions (send message, update sheet, create task)
   → Error handling (retry, notify)
```

### Run n8n Locally

```bash
docker volume create n8n_data
docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
# open http://localhost:5678
```

Connect the AI nodes to Ollama (`http://host.docker.internal:11434`) or a free API.

## Practice

### 🧪 Lab: arXiv Digest (Assignment Part 1)

Build the workflow: Schedule trigger → HTTP request to the arXiv API (or RSS) → split items → LLM summary node (structured output: title, 2-sentence summary, relevance 1–5) → filter relevance ≥ 4 → send a digest. Add error handling. Export the workflow JSON (without credentials).

## Key Takeaways

- Automation platforms connect triggers, data, AI steps, and actions visually.
- Self-hosted n8n + Ollama gives free, private AI automation.

## References

- [n8n docs](https://docs.n8n.io/) (AI agents, LangChain nodes, MCP); Zapier and Make docs.
