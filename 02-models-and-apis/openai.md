# OpenAI

> TL;DR: OpenAI provides the GPT-4o and o-series model families via a REST API and Python SDK; this sheet covers model selection, chat completions, function calling, the Assistants API, and image generation.

## Model Overview

| Model | Type | Context | Best for |
|---|---|---|---|
| GPT-4o | Multimodal (text + vision + audio) | 128,000 tokens | General-purpose, vision tasks, production workloads |
| o3 | Reasoning model | 200,000 tokens | Complex multi-step reasoning, math, science, code |
| o4-mini | Fast reasoning model | 200,000 tokens | Cost-effective reasoning with lower latency than o3 |

o3 and o4-mini produce internal reasoning tokens that are not visible in the response but are counted in usage billing. Control reasoning depth with the `reasoning_effort` parameter (`low`, `medium`, or `high`).

## API Quickstart

```python
from openai import OpenAI

# Reads OPENAI_API_KEY from environment variable
client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": "You are a concise technical assistant."},
        {"role": "user", "content": "What is the difference between top-p and temperature?"},
    ],
    max_tokens=256,
)

print(response.choices[0].message.content)
```

## Function Calling

```python
from openai import OpenAI
import json

client = OpenAI()

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_stock_price",
            "description": "Returns the current price of a stock given its ticker symbol.",
            "parameters": {
                "type": "object",
                "properties": {
                    "ticker": {
                        "type": "string",
                        "description": "Stock ticker symbol, e.g. 'AAPL'.",
                    }
                },
                "required": ["ticker"],
            },
        },
    }
]

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "What is the current price of Apple stock?"}],
    tools=tools,
    tool_choice="auto",
)

# Extract function call name and arguments
tool_call = response.choices[0].message.tool_calls[0]
print(f"Function: {tool_call.function.name}")
print(f"Arguments: {json.loads(tool_call.function.arguments)}")
```

## Assistants API

- The Assistants API provides stateful AI threads with persistent memory, allowing multi-turn conversations and long-running tasks without manually managing message history.
- Use it instead of raw chat completions when you need persistent conversation state, built-in file retrieval, or code interpreter capabilities across multiple turns.
- The three key concepts are: **Thread** (a conversation session that stores messages), **Assistant** (a configured model with instructions and tools), and **Run** (a single execution of an Assistant on a Thread).

## DALL·E / Image Generation

DALL·E 3 is OpenAI's image generation model, accessible via the Images API with a text prompt.

```python
from openai import OpenAI

client = OpenAI()

response = client.images.generate(
    model="dall-e-3",
    prompt="A diagram of a RAG pipeline with vector search, rendered as a clean technical illustration",
    n=1,
    size="1024x1024",
)

print(response.data[0].url)
```

## References

- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)
- [OpenAI Models Overview](https://platform.openai.com/docs/models)

**See also:** [Claude](claude.md) · [LangChain](../03-tools-and-frameworks/langchain.md)

---

_Last updated: 2026-04_
