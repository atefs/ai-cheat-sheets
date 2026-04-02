# Claude

> TL;DR: Claude is Anthropic's model family, ranging from Haiku (fast/cheap) to Opus (most capable); this sheet covers model selection, the Python SDK, tool use, vision, and prompt caching.

## Model Family

| Model | Strengths | Context Window | Best for |
|---|---|---|---|
| Claude Opus 4.6 | Highest reasoning and instruction-following capability | 200,000 tokens | Complex analysis, multi-step reasoning, agentic tasks |
| Claude Sonnet 4.6 | Balanced performance and cost | 200,000 tokens | Production workloads, coding, RAG, general-purpose use |
| Claude Haiku 4.5 | Fastest response time and lowest cost | 200,000 tokens | High-volume, latency-sensitive, or simple classification tasks |

## API Quickstart

```python
import anthropic

# Reads ANTHROPIC_API_KEY from environment variable
client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": "Explain the difference between RAG and fine-tuning in two sentences.",
        }
    ],
)

print(message.content[0].text)
```

## Tool Use (Function Calling)

```python
import anthropic

client = anthropic.Anthropic()

tools = [
    {
        "name": "get_weather",
        "description": "Returns current weather conditions for a given city.",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {
                    "type": "string",
                    "description": "The city name, e.g. 'London'.",
                },
                "unit": {
                    "type": "string",
                    "enum": ["celsius", "fahrenheit"],
                    "description": "Temperature unit.",
                },
            },
            "required": ["city"],
        },
    }
]

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "What is the weather in Tokyo right now?"}],
)

# Extract tool call from response
for block in response.content:
    if block.type == "tool_use":
        print(f"Tool called: {block.name}")
        print(f"Input: {block.input}")
```

## Vision / Multimodal

```python
import anthropic
import base64

# Load image from disk and encode as base64
with open("diagram.png", "rb") as image_file:
    image_data = base64.standard_b64encode(image_file.read()).decode("utf-8")

client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": "image/png",
                        "data": image_data,
                    },
                },
                {
                    "type": "text",
                    "text": "Describe the architecture shown in this diagram.",
                },
            ],
        }
    ],
)

print(message.content[0].text)
```

## Key Parameters

| Parameter | Description | Default |
|---|---|---|
| `model` | The Claude model ID to use for the request | None — required |
| `max_tokens` | Maximum number of tokens to generate in the response | None — required |
| `temperature` | Sampling randomness; 0.0 is deterministic, 1.0 is default creativity | 1.0 |
| `system` | System prompt string setting persistent instructions for the conversation | None |
| `stream` | If `True`, returns tokens incrementally via a streaming response | `False` |

## Prompt Caching

- Prompt caching stores a prefix of the input prompt server-side so that subsequent API calls reusing the same prefix skip reprocessing, reducing both latency and cost for the cached portion.
- Use it when you send the same large system prompt, long document, or tool definitions repeatedly across many requests — the cache benefit grows with the number of reuses and the size of the cached block.
- The minimum cacheable block size is 1,024 tokens for Claude Sonnet 4.6 and Haiku 4.5, and 2,048 tokens for Claude Opus 4.6; blocks smaller than the minimum are not eligible and are processed without caching.
- Enable caching by adding `"cache_control": {"type": "ephemeral"}` to the content block you want cached; for example, add it to a system prompt content block or to a document content block in the `messages` array.

## Rate Limits & Pricing

For current rate limits and token pricing, refer to the official [Anthropic pricing page](https://www.anthropic.com/pricing).

## References

- [Anthropic API Reference](https://docs.anthropic.com/en/api/getting-started)
- [Anthropic Claude Documentation](https://docs.anthropic.com/en/docs/welcome)

**See also:** [Prompt Engineering](../01-foundations/prompt-engineering.md) · [MCP Servers](../06-workflows-and-automation/mcp-servers.md)

---

_Last updated: 2026-04_
