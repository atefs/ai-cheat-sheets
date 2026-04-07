# N8n AI Workflows

> TL;DR: n8n is a self-hostable, open-source workflow automation tool with native AI Agent nodes and LLM provider integrations; it lets you build AI-powered pipelines visually without managing infrastructure.

## What is n8n?

n8n is a self-hostable, open-source workflow automation tool with a visual node editor that connects hundreds of services and APIs without writing code. It is relevant for AI because it has native AI Agent nodes and direct integrations with major LLM providers including OpenAI, Anthropic, and Hugging Face.

## AI-Relevant Nodes

| Node | Purpose |
|---|---|
| AI Agent | Orchestrates a multi-step task by selecting and calling tools in a loop until the goal is reached. |
| LLM Chain | Passes a structured prompt through a single LLM call and returns the generated text to the next node. |
| OpenAI | Integrates with the OpenAI API to access GPT-4o and related models for text generation, embeddings, and image tasks. |
| Anthropic | Integrates with the Anthropic API to access Claude models for instruction-following, analysis, and tool use. |
| Vector Store | Stores and retrieves document embeddings for semantic search in RAG workflows. |
| Embeddings | Converts text into numerical vector representations using a configured embedding model for downstream retrieval. |
| Document Loader | Ingests documents from files, URLs, or cloud storage and prepares them for chunking and embedding. |
| Memory | Persists conversation history or intermediate state across nodes in a workflow to support multi-turn interactions. |

## Self-Hosting

```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -e GENERIC_TIMEZONE="Europe/London" \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

For concurrent execution, add `-e EXECUTIONS_MODE=queue` and a Redis connection string to the Docker run command; queue mode offloads workflow runs to background workers so the main process does not block.

## Example Workflow Pattern

```text
       Webhook
          │
          ▼
       AI Agent
          │
     ┌────┴────┐
     ▼         ▼
   Tool 1    Tool 2
(Web Search) (Calculator)
     │         │
     └────┬────┘
          ▼
       Response
```

The AI Agent receives the incoming webhook request, selects and calls the appropriate tools based on the task, and returns the aggregated result as a response.

## Useful AI Workflow Templates

- **Email Summariser:** Polls a mailbox for new messages, passes each email body to an LLM Chain node, and posts a 3-bullet summary to a configured Slack channel.
- **RAG over Documents:** Watches a Google Drive folder, chunks and embeds new files via the Document Loader and Vector Store nodes, and answers natural-language queries via an LLM Chain.
- **Slack AI Bot:** Listens for @mentions in a Slack channel, routes the message to an AI Agent node with web search and calculator tools, and posts the response back to the thread.
- **Data Extraction Pipeline:** Accepts a document via webhook, uses an LLM Chain to extract structured fields into JSON, and writes the result to a Google Sheet row or database table.
- **Scheduled Report Generator:** Runs on a cron schedule, queries a data source, passes the results to an LLM Chain for narrative summarisation, and emails the formatted report to a distribution list.

## References

- [n8n Official Documentation](https://docs.n8n.io/)
- [n8n Community Templates](https://n8n.io/workflows/)

**See also:** [MCP Servers](mcp-servers.md) · [Agent Design Patterns](../05-best-practices/agent-design-patterns.md)

---

_Last updated: 2026-04_
