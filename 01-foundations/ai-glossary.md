# AI Glossary

> TL;DR: An alphabetical reference of AI and LLM terms for developers.

### A

**Agent** — A system in which a language model is given tools and a goal, then autonomously decides which actions to take and in what order to achieve the goal.

**Attention Mechanism** — A component of transformer models that assigns a weight to each input token relative to every other token, allowing the model to focus on the most relevant parts of the input when generating each output token.

### C

**Chain-of-Thought** — A prompting technique that instructs the model to reason through a problem step by step before producing a final answer, improving accuracy on multi-step reasoning tasks.

**Context Window** — The maximum number of tokens — input plus output combined — that a model can process in a single inference call.

### E

**Embedding** — A dense numerical vector representation of a piece of text that encodes semantic meaning, enabling operations like similarity search and clustering.

### F

**Fine-tuning** — The process of continuing to train a pre-trained model on a smaller, task-specific dataset to adapt its behaviour, style, or domain knowledge.

### G

**Grounding** — The practice of connecting a model's outputs to verified, external information sources to reduce hallucination and increase factual accuracy.

### H

**Hallucination** — A model output that is fluent and confident but factually incorrect or entirely fabricated, typically caused by gaps in training data or over-reliance on statistical patterns.

### I

**In-context Learning** — The ability of a model to learn a task from examples provided directly in the prompt, without any weight updates or retraining.

**Inference** — The process of running a trained model on new input to produce an output; distinct from training, which updates model weights.

### K

**Knowledge Cutoff** — The date beyond which a model has no awareness of world events, because its training data was collected before that date.

### L

**Latency** — The elapsed time between submitting a request to a model and receiving the first token of the response, a key metric for interactive applications.

**LLM** — A Large Language Model is a neural network with billions of parameters trained on large text corpora to predict and generate natural language.

### M

**MCP (Model Context Protocol)** — An open protocol by Anthropic that standardises how AI models connect to external tools and data sources via a client-server architecture.

**Multi-modal** — A model or system capable of processing and generating more than one data modality, such as text, images, audio, or video, within the same architecture.

### P

**Prompt** — The input text sent to a language model that provides instructions, context, and any examples needed to guide the model's response.

### R

**RAG (Retrieval-Augmented Generation)** — An architecture that combines a retrieval step — fetching relevant documents from a knowledge base — with a generation step, giving the model access to current or private information at inference time.

**RLHF** — Reinforcement Learning from Human Feedback is a training technique in which human preferences are used to train a reward model, which then guides fine-tuning of the LLM to produce more helpful and aligned outputs.

### S

**Softmax** — A function that converts a vector of raw model logits into a probability distribution over the vocabulary at each decoding step; the model samples the next token from this distribution.

**Skill** — A packaged, reusable set of instructions or tools that can be loaded into an AI coding agent (such as Claude Code) to give it domain-specific capabilities or enforce specific workflows.

**System Prompt** — Instructions passed to a model before the user turn that establish its persona, constraints, and standing rules for the entire conversation.

### T

**Temperature** — A sampling parameter that controls the randomness of a model's output; lower values produce more deterministic responses and higher values produce more varied ones.

**Tokenization** — The process of splitting raw text into tokens — the atomic units a model processes — typically word fragments based on a byte-pair or unigram vocabulary.

**Tool Use** — A model capability that allows the LLM to call predefined external functions or APIs, receive their results, and incorporate those results into its response.

### V

**Vector Database** — A database optimised for storing and querying high-dimensional embedding vectors by similarity, used as the retrieval layer in RAG pipelines.

### Z

**Zero-shot** — A prompting approach in which the model is given only a task description with no examples, relying entirely on knowledge acquired during pre-training.

**See also:** [LLM Concepts](llm-concepts.md) · [Prompt Engineering](prompt-engineering.md)

---

_Last updated: 2026-04_
