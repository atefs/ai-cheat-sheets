# Ollama

> TL;DR: Ollama is a tool for running open-source LLMs locally with a single command; it exposes a REST API and Python library so models can be swapped into any application without cloud dependencies.

## Install

```bash
# macOS
brew install ollama

# Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows
winget install Ollama.Ollama
```

## Common Commands

| Command | Description |
|---|---|
| `ollama pull` | Downloads a model from the Ollama model library to local storage. |
| `ollama run` | Pulls (if needed) and starts an interactive chat session with the specified model. |
| `ollama list` | Displays all locally available models and their sizes. |
| `ollama rm` | Removes a downloaded model and frees its disk space. |
| `ollama serve` | Starts the Ollama server daemon and REST API on `http://localhost:11434`. |
| `ollama ps` | Lists all models currently loaded in memory and actively running. |

## REST API

```bash
curl http://localhost:11434/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3",
    "prompt": "Why is the sky blue? Answer in one sentence.",
    "stream": false
  }'

# Sample JSON response:
# {
#   "model": "llama3",
#   "response": "The sky appears blue due to Rayleigh scattering, where shorter blue wavelengths of sunlight are scattered more than other colours.",
#   "done": true
# }
```

## Python Usage

```python
# requires: pip install ollama
import ollama

response = ollama.chat(
    model="llama3",
    messages=[
        {"role": "user", "content": "Explain tokenization in two sentences."},
    ],
)

print(response["message"]["content"])
```

## Open WebUI Integration

- Open WebUI is a browser-based chat interface for Ollama that provides a ChatGPT-like UI accessible at `http://localhost:3000`, with support for model switching, chat history, and multimodal input.
- Run Open WebUI with: `docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main`
- Connect Open WebUI to Ollama by setting the `OLLAMA_BASE_URL` environment variable to `http://host.docker.internal:11434` in the Docker run command so the container can reach the host's Ollama instance.

## Model Library

- llama3 — `ollama pull llama3`
- mistral — `ollama pull mistral`
- codellama — `ollama pull codellama`
- phi3 — `ollama pull phi3`
- gemma — `ollama pull gemma`
- qwen2 — `ollama pull qwen2`

## Environment Variables

Set `OLLAMA_HOST=0.0.0.0:11434` to expose Ollama on the local network instead of localhost only; pair this with a firewall rule to limit access to trusted clients.

**See also:** [Open Source Models](../02-models-and-apis/open-source-models.md) · [HuggingFace](huggingface.md)

---

_Last updated: 2026-04_
