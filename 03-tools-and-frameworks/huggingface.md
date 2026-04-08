# HuggingFace

> TL;DR: HuggingFace is the central hub for open-source ML models, datasets, and hosted inference; its `transformers` library provides a unified API for running and fine-tuning thousands of pre-trained models.

## Key Libraries

| Library | Purpose |
|---|---|
| `transformers` | Provides the `pipeline`, `AutoModel`, and `AutoTokenizer` APIs for loading and running pre-trained models across NLP, vision, and audio tasks. |
| `datasets` | Offers a standardised interface for loading, streaming, and processing thousands of public datasets with efficient caching. |
| `accelerate` | Abstracts away hardware configuration (CPU, GPU, multi-GPU, TPU) so training and inference code runs unchanged across environments. |
| `peft` | Implements parameter-efficient fine-tuning methods such as LoRA and prefix tuning, enabling model adaptation with minimal compute. |
| `diffusers` | Provides pipelines and model classes for diffusion-based generative models including Stable Diffusion for image and audio synthesis. |
| `tokenizers` | Delivers fast, Rust-backed tokenizer implementations for training custom vocabularies and encoding text at high throughput. |

## Pipeline Quickstart

```python
# requires: pip install transformers torch
from transformers import pipeline

# Task 1: Text generation
generator = pipeline("text-generation", model="gpt2")
gen_result = generator("The future of AI infrastructure is", max_new_tokens=50, num_return_sequences=1)
print("Text generation:", gen_result[0]["generated_text"])

# Task 2: Text classification (sentiment analysis)
classifier = pipeline(
    "text-classification",
    model="distilbert-base-uncased-finetuned-sst-2-english",
)
cls_result = classifier("This library makes model deployment remarkably straightforward.")
print("Classification:", cls_result)
```

## Inference API

```python
# requires: pip install huggingface_hub
from huggingface_hub import InferenceClient

client = InferenceClient(
    model="meta-llama/Llama-3.1-8B-Instruct",
    token="hf_your_token_here",  # replace with your HuggingFace API token
)

result = client.text_generation(
    "Explain what an attention mechanism does in a transformer in one sentence.",
    max_new_tokens=100,
    temperature=0.7,
)

print(result)
```

## Fine-Tuning with PEFT/LoRA

```python
# requires: pip install transformers peft torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import LoraConfig, get_peft_model

# Load base model and tokenizer
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3.1-8B")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.1-8B")

# Configure LoRA adapter
lora_config = LoraConfig(
    r=16,                                    # rank of the low-rank update matrices
    lora_alpha=32,                           # scaling factor for LoRA weights
    target_modules=["q_proj", "v_proj"],     # attention projection layers to adapt
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM",
)

# Wrap base model with PEFT adapter
peft_model = get_peft_model(model, lora_config)

# Print trainable vs total parameter counts
peft_model.print_trainable_parameters()
# ... proceed with a standard Trainer or training loop using peft_model
```

## Spaces

- HuggingFace Spaces are free-hosted ML demo applications deployed directly on `huggingface.co`, backed by CPU or GPU compute managed by HuggingFace.
- Spaces natively support the Gradio and Streamlit frameworks, allowing interactive model demos to be built and deployed from a single Python file.
- Use Spaces when you want to share a live model demo with the public or your team without provisioning or managing any infrastructure yourself.

## References

- [HuggingFace Documentation Hub](https://huggingface.co/docs)
- [Transformers Library Docs](https://huggingface.co/docs/transformers/index)

## GPU Acceleration

Pass `device_map="auto"` to `from_pretrained()` to let the `accelerate` library automatically distribute model weights across all available GPUs, avoiding manual device placement.

**See also:** [Open Source Models](../02-models-and-apis/open-source-models.md) · [Ollama](ollama.md)

---

_Last updated: 2026-04_
