# LLM Concepts

> TL;DR: Large Language Models are transformer-based neural networks trained on text to predict the next token; understanding their key parameters and architectural concepts lets you control quality, cost, and behaviour at inference time.

## Key Parameters

| Parameter | What it does | Typical range |
|---|---|---|
| temperature | Controls randomness of token sampling; higher values produce more varied output | 0.0–2.0 |
| top-p | Nucleus sampling — restricts sampling to the smallest token set whose cumulative probability exceeds p | 0.0–1.0 |
| top-k | Restricts sampling to the k most probable next tokens at each step | 1–500 |
| max tokens | Sets the maximum number of tokens the model will generate in a single response | 1–varies |
| frequency penalty | Reduces the probability of tokens that have already appeared frequently in the output | 0.0–2.0 |
| presence penalty | Reduces the probability of tokens that have appeared at all in the output, encouraging topic diversity | 0.0–2.0 |

## Context Window

The context window is the maximum number of tokens — including both the input prompt and the generated output — that a model can process in a single call. Exceeding the context window causes the model to truncate or reject the input.

| Model | Context window |
|---|---|
| GPT-4o | 128,000 tokens |
| Claude 3.5 Sonnet | 200,000 tokens |
| Gemini 1.5 Pro | 1,000,000 tokens |
| Llama 3 | ~8,000–128,000 tokens |

## Tokenization

- A token is a unit of text that the model processes, typically a word fragment — for example, "unbelievable" is split into `["un", "bel", "iev", "able"]`.
- Token count directly affects API cost (billed per token) and determines how much content fits in a single request.
- A practical rule of thumb is ~4 characters per token for English text, or roughly 75 words per 100 tokens.
- The [Tiktokenizer](https://tiktokenizer.vercel.app) web tool estimates token count for any model interactively without writing code.

```python
# requires: pip install tiktoken
import tiktoken

def count_tokens(text: str, model: str = "gpt-4o") -> int:
    enc = tiktoken.encoding_for_model(model)
    tokens = enc.encode(text)
    return len(tokens)

text = "Large Language Models process text as sequences of tokens."
print(count_tokens(text))  # outputs token count for the string
```

## Embeddings

Embeddings are dense numerical vector representations of text that capture semantic meaning, enabling tasks like similarity search, clustering, and retrieval-augmented generation. They are most commonly used to index documents and retrieve the most relevant chunks for a given query.

```python
from openai import OpenAI

client = OpenAI()  # uses OPENAI_API_KEY from environment

def get_embedding(text: str, model: str = "text-embedding-3-small") -> list[float]:
    text = text.replace("\n", " ")
    response = client.embeddings.create(
        input=[text],
        model=model,
    )
    return response.data[0].embedding

embedding = get_embedding("What is retrieval-augmented generation?")
print(f"Dimensions: {len(embedding)}")  # e.g. 1536 for text-embedding-3-small
```

## RAG vs Fine-Tuning

| Aspect | RAG | Fine-Tuning |
|---|---|---|
| Cost | Low — no training, pay only for retrieval and inference | High — requires GPU compute for training runs |
| Use case | Adding fresh or private knowledge the model wasn't trained on | Teaching the model new skills, styles, or domain-specific behaviour |
| Knowledge freshness | Real-time — update the vector store without retraining | Stale after training cutoff; requires a new fine-tuning run to update |
| Implementation complexity | Moderate — needs a vector store, chunking pipeline, and retrieval step | High — requires labelled data, training infrastructure, and evaluation |

## Inference Modes

- **Function calling** — the model returns a structured JSON payload matching a defined tool schema instead of prose, enabling deterministic integration with downstream code without parsing free text.
- **Streaming** — the model returns tokens incrementally as they are generated, suitable for chat interfaces and any UX requiring low perceived latency.
- **Batch** — multiple requests are grouped and processed together off peak; use it for high-volume, non-interactive workloads where latency is not critical.
- **Async** — requests are submitted and results are polled or delivered via webhook, allowing the calling process to do other work while waiting; ideal for long-running tasks in pipelines.

**See also:** [Prompt Engineering](prompt-engineering.md) · [RAG Best Practices](../05-best-practices/rag-best-practices.md)

---

_Last updated: 2026-04_
