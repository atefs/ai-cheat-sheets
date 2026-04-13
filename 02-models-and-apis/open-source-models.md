# Open Source Models

> TL;DR: Open-source LLMs can be run locally or via third-party inference APIs, trading off full data control and no per-token costs against higher setup complexity and lower raw capability compared to frontier proprietary models.

## Model Comparison

| Model | Creator | Params | Context | License | Best for |
|---|---|---|---|---|---|
| Llama 3.1 8B | Meta | 8B | 128,000 tokens | Meta Llama 3.1 | Lightweight local inference and rapid prototyping |
| Llama 3.1 70B | Meta | 70B | 128,000 tokens | Meta Llama 3.1 | Balanced performance on reasoning and instruction-following |
| Mistral 7B | Mistral AI | 7B | 32,000 tokens | Apache 2.0 | Fast, efficient general-purpose inference |
| Mixtral 8x7B | Mistral AI | 8×7B MoE | 32,000 tokens | Apache 2.0 | High throughput with mixture-of-experts architecture |
| Phi-3 Mini | Microsoft | 3.8B | 128,000 tokens | MIT | Edge and on-device deployment where memory is constrained |
| Qwen2.5 | Alibaba | 7B–72B | 128,000 tokens | Apache 2.0 | Multilingual tasks and long-document processing |

## Where to Run

| Option | Best for | Example |
|---|---|---|
| Ollama (local) | Privacy-first, fully offline inference | `ollama run llama3` |
| HuggingFace Inference API | Quick API access without managing infrastructure | `https://api-inference.huggingface.co/models/meta-llama/Llama-3.1-8B-Instruct` |
| Replicate | Serverless model hosting with a simple REST API | `https://replicate.com/meta/llama-3` |
| Groq | Ultra-low-latency inference via dedicated LPU hardware | `https://console.groq.com/` |
| Together AI | Broad model selection with competitive pricing | `https://api.together.xyz/` |

## Running Locally with Ollama

```bash
# Install Ollama on macOS
brew install ollama

# Or use the universal installer (Linux / macOS)
curl -fsSL https://ollama.com/install.sh | sh

# Pull the Llama 3 model (downloads model weights)
ollama pull llama3

# Run with an inline prompt
ollama run llama3 "Explain the difference between RAG and fine-tuning in three bullet points."
```

## HuggingFace Inference API

```python
# requires: pip install huggingface_hub
from huggingface_hub import InferenceClient

client = InferenceClient(
    model="meta-llama/Llama-3.1-8B-Instruct",
    token="hf_your_token_here",  # replace with your HuggingFace API token
)

result = client.text_generation(
    "Summarise the key ideas behind transformer models in two sentences.",
    max_new_tokens=150,
    temperature=0.7,
)

print(result)
```

## Choosing a Model

| If you need… | Use… |
|---|---|
| Fastest and cheapest inference | Phi-3 Mini (local via Ollama) or Llama 3.1 8B on Groq |
| Best code generation | Qwen2.5 Coder 7B or Llama 3.1 70B |
| Multilingual support | Qwen2.5 (supports 29+ languages) |
| Longest context window | Llama 3.1 8B or 70B (128K tokens) |
| No data leaving your device | Any model pulled with `ollama pull` and run via `ollama run` |

## Quantisation

Quantised models (e.g., Q4_K_M) reduce memory requirements significantly with minimal quality loss — a 7B model at Q4 typically runs in 4–5 GB of VRAM versus ~14 GB at full float16 precision. Use `ollama pull llama3:8b-instruct-q4_K_M` to pull a specific quant.

**See also:** [Ollama](../03-tools-and-frameworks/ollama.md) · [HuggingFace](../03-tools-and-frameworks/huggingface.md)

---

_Last updated: 2026-04_
