# LlamaIndex

> TL;DR: LlamaIndex is a Python framework purpose-built for indexing and querying private or domain-specific data with LLMs; it provides first-class primitives for document ingestion, chunking, embedding, retrieval, and response synthesis.

## Core Concepts

| Concept | Description |
|---|---|
| Index | A data structure built from ingested documents that enables efficient retrieval by embedding and organising text nodes. |
| Node | The atomic unit of data in LlamaIndex, representing a chunk of text along with its metadata and relationships to other nodes. |
| Query Engine | A high-level interface that takes a natural-language question, retrieves relevant nodes, and synthesises a response. |
| Retriever | A component responsible for fetching the most relevant nodes from an index given a query. |
| Response Synthesizer | A component that takes retrieved nodes and a query, then calls an LLM to produce a final answer. |

## Installation

```bash
pip install llama-index llama-index-llms-openai llama-index-embeddings-openai
```

## Index + Query Quickstart

```python
# requires: pip install llama-index llama-index-llms-openai llama-index-embeddings-openai
from llama_index.core import SimpleDirectoryReader, VectorStoreIndex

# Load all documents from a local directory
documents = SimpleDirectoryReader("./docs").load_data()

# Build a vector index from the loaded documents
index = VectorStoreIndex.from_documents(documents)

# Create a default query engine
query_engine = index.as_query_engine()

# Query the index with a natural-language question
response = query_engine.query("What are the key topics covered in these documents?")
print(response)
```

## RAG Pipeline

```python
# requires: pip install llama-index llama-index-llms-openai llama-index-embeddings-openai
from llama_index.core import (
    SimpleDirectoryReader,
    VectorStoreIndex,
    Settings,
    get_response_synthesizer,
)
from llama_index.llms.openai import OpenAI
from llama_index.embeddings.openai import OpenAIEmbedding
from llama_index.core.retrievers import VectorIndexRetriever
from llama_index.core.query_engine import RetrieverQueryEngine

# Configure LLM and embedding model globally
Settings.llm = OpenAI(model="gpt-4o", temperature=0)
Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")

# Load documents and build vector index
documents = SimpleDirectoryReader("./docs").load_data()
index = VectorStoreIndex.from_documents(documents)

# Create retriever with top_k=5
retriever = VectorIndexRetriever(index=index, similarity_top_k=5)

# Create response synthesizer in compact mode
response_synthesizer = get_response_synthesizer(response_mode="compact")

# Assemble query engine from retriever and synthesizer
query_engine = RetrieverQueryEngine(
    retriever=retriever,
    response_synthesizer=response_synthesizer,
)

# Execute query
response = query_engine.query("Summarise the main findings in the documents.")
print(response)
```

## LlamaIndex vs LangChain

| Aspect | LlamaIndex | LangChain |
|---|---|---|
| Primary focus | Data indexing and RAG pipelines over private documents | General-purpose LLM application orchestration |
| RAG support | Native first-class support with fine-grained retrieval control | Supported via chains; less opinionated about data ingestion |
| Agent support | Supported but secondary to indexing workflows | Core feature with many pre-built agent types and tools |
| Learning curve | Moderate; optimised for document-centric workflows | Steeper; larger API surface spans more use cases |
| Best use case | Question-answering and search over large private document corpora | Multi-tool agents, complex chains, and multi-provider LLM pipelines |

## References

- [LlamaIndex Documentation](https://docs.llamaindex.ai/)
- [LlamaIndex GitHub Repository](https://github.com/run-llama/llama_index)

## Document Parsing

Use `LlamaParse` for complex document types such as PDFs with tables or scanned images when `SimpleDirectoryReader` produces incomplete or unstructured output; LlamaParse returns clean, layout-aware Markdown.

**See also:** [LangChain](langchain.md) · [RAG Best Practices](../05-best-practices/rag-best-practices.md)

---

_Last updated: 2026-04_
