# RAG Best Practices

> TL;DR: Retrieval-Augmented Generation improves LLM accuracy on private or recent data by fetching relevant document chunks at inference time; quality depends heavily on chunking strategy, embedding choice, and retrieval tuning.

## RAG Pipeline Overview

```text
Documents → Chunking → Embedding → Vector Store
                                         │
                                         ▼
               Query ──────────→ Retrieval → LLM → Answer
```

## Chunking Strategies

| Strategy | Chunk size | Best for |
|---|---|---|
| Fixed-size | 256–512 tokens | Uniform documents where paragraph boundaries are not meaningful |
| Sentence | 20–100 tokens | FAQ-style or short-answer content where each sentence is self-contained |
| Paragraph | 100–300 tokens | Narrative or explanatory text where context spans a full paragraph |
| Semantic | varies | Complex documents where topic shifts mid-paragraph require boundary detection |
| Sliding window | 256–512 tokens with 50–100 token overlap | Dense technical content where important context may span chunk boundaries |

## Embedding Model Comparison

| Model | Provider | Dimensions | Best for |
|---|---|---|---|
| text-embedding-3-small | OpenAI | 1,536 | General-purpose retrieval with low latency and cost |
| text-embedding-3-large | OpenAI | 3,072 | High-precision tasks where recall quality justifies extra cost |
| all-MiniLM-L6-v2 | Hugging Face (open-source) | 384 | Local or privacy-first deployments with lightweight compute requirements |
| nomic-embed-text | Nomic AI (open-source) | 768 | On-device RAG where a balance of speed and quality is required |

## Retrieval Tuning

- **Top-k selection** — start at k=3–5 and increase only if answers consistently lack detail; higher k increases context length and cost without always improving quality.
- **Similarity threshold** — set a minimum cosine similarity (e.g., 0.75) to filter irrelevant results; without a threshold, low-quality chunks pollute the context window.
- **Hybrid search** — combine dense (embedding-based) and sparse (BM25 keyword) retrieval to cover both semantic similarity and exact keyword matches, improving recall for technical queries.
- **MMR (Maximal Marginal Relevance)** — select retrieved chunks that are both relevant to the query and dissimilar to each other, reducing redundancy when the same passage appears across multiple stored chunks.
- **Re-ranking** — use a cross-encoder model to re-score the top-k candidates after initial retrieval; cross-encoders are slower than bi-encoders but more accurate at ranking relevance.

## Common Failure Modes

| Problem | Cause | Fix |
|---|---|---|
| Wrong chunks retrieved | Chunk boundaries split related context, or embedding space does not capture domain-specific terminology | Use semantic chunking and fine-tune or swap the embedding model for the target domain |
| Hallucinated answer not in context | The model generates plausible-sounding text when retrieved chunks do not contain the answer | Add a system prompt instruction: "Only answer using the provided context; if unsure, say so." |
| Context too long for model window | Large k or large chunk size pushes total context beyond the model's limit | Reduce k, reduce chunk size, or enable prompt caching and context compression |
| Duplicate content retrieved | The same passage is stored multiple times in the vector store after re-indexing | Deduplicate chunks before indexing using content hashing or upsert on a stable document ID |
| Stale data in vector store | The source documents changed but the vector store was not re-indexed | Implement an incremental update pipeline that re-embeds modified documents on change |

## Evaluation Metrics

- **Faithfulness** — measures whether every claim in the generated answer is supported by the retrieved context, detecting hallucinations introduced by the LLM.
- **Answer relevancy** — measures how directly the generated answer addresses the original question, penalising responses that are accurate but off-topic.
- **Context precision** — measures the proportion of retrieved chunks that are actually relevant to the question, indicating retrieval efficiency.
- **Context recall** — measures how much of the ground-truth answer is covered by the retrieved chunks, indicating whether the retrieval step is missing important content.

## Tools

| Tool | Purpose |
|---|---|
| LangChain | Provides pre-built RAG chain components including document loaders, text splitters, and retrieval chains |
| LlamaIndex | Offers first-class indexing and query engine primitives optimised for document-centric RAG pipelines |
| Ragas | Evaluates RAG pipeline quality; run `ragas.evaluate()` against a test set to produce per-metric scores for faithfulness, relevancy, context precision, and recall |
| Chroma | Open-source, embeddable vector database suitable for local development and prototyping |
| Pinecone | Managed vector database service with built-in metadata filtering and horizontal scaling |
| Weaviate | Open-source vector database with native hybrid search (vector + BM25) and a GraphQL API |

**See also:** [LlamaIndex](../03-tools-and-frameworks/llamaindex.md) · [LangChain](../03-tools-and-frameworks/langchain.md)

---

_Last updated: 2026-04_
