# Gemini

> TL;DR: Gemini is Google's multimodal model family, available via the Google AI API for prototyping or Vertex AI for enterprise workloads; this sheet covers model selection, API usage, and multimodal input.

## Model Overview

| Model | Context | Multimodal | Best for |
|---|---|---|---|
| Gemini 2.5 Pro | 1,000,000 tokens | Yes (text, image, audio, video) | Complex reasoning, long-document analysis, agentic tasks |
| Gemini 2.0 Flash | 1,000,000 tokens | Yes (text, image, audio, video) | Fast, cost-effective inference for high-volume workloads |

## API Quickstart

```python
import google.generativeai as genai
import os

# Reads GOOGLE_API_KEY from environment variable
genai.configure(api_key=os.environ["GOOGLE_API_KEY"])

model = genai.GenerativeModel(model_name="gemini-2.0-flash")

response = model.generate_content(
    "Explain the attention mechanism in a transformer model in three sentences."
)

print(response.text)
```

## Multimodal Input

```python
import google.generativeai as genai
import os
from PIL import Image

genai.configure(api_key=os.environ["GOOGLE_API_KEY"])

# Load image from disk
image = Image.open("architecture_diagram.png")

model = genai.GenerativeModel(model_name="gemini-2.0-flash")

response = model.generate_content(
    [
        image,
        "Describe the system architecture shown in this diagram.",
    ]
)

print(response.text)
```

## Vertex AI vs API

| Feature | Google AI API | Vertex AI |
|---|---|---|
| Authentication method | API key via `genai.configure(api_key=...)` | Google Cloud service account / ADC credentials |
| Pricing model | Pay-per-token; see Google AI pricing page | Pay-per-token with enterprise discounts and committed use |
| Enterprise SLA | No formal SLA | Formal SLA with uptime guarantees |
| Best use case | Prototyping, personal projects, low-volume apps | Production systems requiring compliance, VPC, or audit logging |
| SDK used | `google-generativeai` | `google-cloud-aiplatform` or `vertexai` Python SDK |

## References

- [Google AI Studio](https://aistudio.google.com/)
- [Vertex AI Generative AI Documentation](https://cloud.google.com/vertex-ai/generative-ai/docs/overview)
- [Grounding with Google Search](https://ai.google.dev/gemini-api/docs/grounding)

**See also:** [OpenAI](openai.md) · [LLM Concepts](../01-foundations/llm-concepts.md)

---

_Last updated: 2026-04_
