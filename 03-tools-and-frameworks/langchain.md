# LangChain

> TL;DR: LangChain is a Python framework for composing LLM applications from chains, agents, and tools; it provides a unified interface over multiple providers and pre-built components for RAG, memory, and agent orchestration.

## Core Concepts

| Concept | Description |
|---|---|
| Chain | A sequence of calls — to LLMs, tools, or other chains — assembled into a single reusable unit. |
| Agent | A loop in which an LLM reasons about which tool to call next, executes it, and repeats until the task is complete. |
| Memory | A component that persists state across chain or agent invocations, enabling multi-turn conversations. |
| Tool | A named, callable function exposed to an agent so it can interact with external systems or APIs. |
| LCEL (LangChain Expression Language) | A declarative syntax using the `|` pipe operator to compose runnables into chains without boilerplate. |
| Retriever | An interface that accepts a query and returns a ranked list of relevant documents from a data source. |

## Installation

```bash
pip install langchain langchain-openai langchain-community
```

## Simple LLM Chain (LCEL)

```python
# requires: pip install langchain langchain-openai
from langchain_openai import ChatOpenAI
from langchain.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser

# Define prompt template
prompt = PromptTemplate.from_template(
    "Summarise the following topic in one sentence: {topic}"
)

# Build LCEL chain with pipe operator
llm = ChatOpenAI(model="gpt-4o", temperature=0)
chain = prompt | llm | StrOutputParser()

# Invoke chain with input dict
result = chain.invoke({"topic": "retrieval-augmented generation"})
print(result)
```

## RAG Pipeline

```python
# requires: pip install langchain langchain-openai langchain-community chromadb
from langchain_community.document_loaders import TextLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_community.vectorstores import Chroma
from langchain.chains import RetrievalQA

# Load document from disk
loader = TextLoader("docs/knowledge_base.txt")
documents = loader.load()

# Split into chunks
splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
chunks = splitter.split_documents(documents)

# Create embeddings and store in Chroma vector store
embeddings = OpenAIEmbeddings()
vectorstore = Chroma.from_documents(chunks, embeddings)

# Create retriever (top-3 results)
retriever = vectorstore.as_retriever(search_kwargs={"k": 3})

# Build retrieval-augmented QA chain
llm = ChatOpenAI(model="gpt-4o", temperature=0)
chain = RetrievalQA.from_chain_type(llm=llm, retriever=retriever)

# Query the chain
result = chain.invoke({"query": "What are the main topics covered in the document?"})
print(result["result"])
```

## Agents

```python
# requires: pip install langchain langchain-openai
from langchain_openai import ChatOpenAI
from langchain.agents import create_react_agent, AgentExecutor
from langchain.tools import tool
from langchain import hub

# Define a tool with the @tool decorator
@tool
def word_count(text: str) -> int:
    """Counts the number of words in the provided text string."""
    return len(text.split())

llm = ChatOpenAI(model="gpt-4o", temperature=0)
tools = [word_count]

# Pull the standard ReAct prompt from LangChain Hub
prompt = hub.pull("hwchase17/react")

# Build and execute agent
agent = create_react_agent(llm=llm, tools=tools, prompt=prompt)
executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

result = executor.invoke({
    "input": "How many words are in: 'The quick brown fox jumps over the lazy dog'?"
})
print(result["output"])
```

## When to Use LangChain

- Use LangChain when you need a battle-tested set of integrations and abstractions to quickly wire together LLMs, retrievers, and tools without writing boilerplate.
- Use LangChain when building multi-step pipelines that combine document loading, chunking, embedding, retrieval, and generation in a single composable chain.
- Use LangChain when you need streaming output; every LCEL chain exposes a `.stream()` method that yields tokens incrementally rather than waiting for the full completion.
- Avoid LangChain when your application requires only a single direct LLM call with no chaining, as the abstraction overhead is unnecessary for that use case.

## References

- [LangChain Python Docs](https://python.langchain.com/docs/introduction/)
- [LangChain Expression Language (LCEL) Docs](https://python.langchain.com/docs/concepts/lcel/)

## Version Notes

LangChain v0.3 (October 2024) dropped Python 3.8 support, made Pydantic v2 the default, and moved provider integrations to `langchain-community`. See the [v0.3 migration guide](https://python.langchain.com/docs/versions/migrating_chains/) when upgrading from v0.1.

**See also:** [LlamaIndex](llamaindex.md) · [RAG Best Practices](../05-best-practices/rag-best-practices.md)

---

_Last updated: 2026-04_
