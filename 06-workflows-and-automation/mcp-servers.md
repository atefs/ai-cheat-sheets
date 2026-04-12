# MCP Servers

> TL;DR: MCP (Model Context Protocol) is an open standard for connecting AI models to external tools and data sources via a uniform client-server interface; any MCP-compatible host can connect to any MCP server without custom integration code.

## What is MCP?

MCP (Model Context Protocol) is an open protocol by Anthropic that standardises how AI models connect to external tools and data sources. It replaces ad-hoc tool integrations with a single client-server model where any MCP-compatible host can connect to any MCP server. Servers expose tools, resources, and prompt templates; the AI host discovers and calls them at runtime.

## Architecture

```text
AI Host (Claude) ↔ MCP Client ↔ MCP Server ↔ [Tool / Data Source]
                                                      │
                                             ┌────────┴────────┐
                                             │                 │
                                        Filesystem           GitHub
```

## Key Concepts

| Concept | Description |
|---|---|
| Host | The AI application (e.g., Claude Desktop, Claude Code) that initiates connections to MCP servers on behalf of the user. |
| Client | A protocol layer embedded in the host that manages a single connection to one MCP server and handles message serialisation. |
| Server | A lightweight process that exposes tools, resources, and prompt templates to any connected MCP client. |
| Tool | A callable function exposed by a server that the AI model can invoke to perform an action or retrieve data. |
| Resource | A read-only data item (file, database record, API response) that a server makes available for the model to reference. |
| Prompt | A reusable prompt template defined by the server that the host can surface to the user as a slash command or shortcut. |
| Transport | The communication channel between client and server; MCP supports stdio for local subprocesses and HTTP/SSE for remote servers. |

## Available MCP Servers

| Server | What it connects to | Use case |
|---|---|---|
| filesystem | Local directories on the host machine | Read, write, and search files without leaving the model interface |
| GitHub | GitHub REST API | Query repos, issues, PRs, and file contents from within the model |
| Slack | Slack Web API | Send messages, read channel history, and manage Slack resources |
| Google Drive | Google Drive API | Read and search documents, spreadsheets, and files in Drive |
| PostgreSQL | PostgreSQL database | Run read-only SQL queries and inspect schema from the model |
| Brave Search | Brave Search API | Perform real-time web searches and return structured results |
| Puppeteer | Headless Chromium browser | Navigate URLs, capture screenshots, and extract web page content |
| memory | In-process key-value store | Persist facts and context across conversation turns in a local store |

## Connecting an MCP Server (Claude Desktop)

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/your-username/Documents"
      ],
      "env": {
        "ALLOWED_DIRECTORIES": "/Users/your-username/Documents"
      }
    }
  }
}
```

## Building a Minimal MCP Server

```python
# requires: pip install mcp
from mcp import FastMCP

# Initialise the MCP server with a display name
mcp = FastMCP("word-counter")


@mcp.tool()
def count_words(text: str) -> int:
    """
    Counts the number of words in the provided text string.

    Use this tool when the user wants to know how many words are in a piece of text.
    Returns an integer word count. Returns 0 for empty or whitespace-only input.

    Args:
        text: The input text whose words should be counted.

    Returns:
        The integer word count of the input text.
    """
    if not text or not text.strip():
        return 0
    return len(text.split())


if __name__ == "__main__":
    mcp.run()
```

In production, validate all inputs inside your tool functions and never return sensitive environment variables or internal credentials in tool output.

## References

- [MCP Specification](https://spec.modelcontextprotocol.io/)
- [MCP Server Registry](https://github.com/modelcontextprotocol/servers)

**See also:** [Claude](../02-models-and-apis/claude.md) · [Cursor and AI IDEs](cursor-and-ai-ides.md)

---

_Last updated: 2026-04_
