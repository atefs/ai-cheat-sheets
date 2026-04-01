# Prompt Engineering

> TL;DR: Prompt engineering is the practice of structuring inputs to language models to reliably produce useful outputs; mastering it lets you improve accuracy, control format, and reduce hallucinations without changing the model.

## Prompting Techniques

| Technique | Description | When to use |
|---|---|---|
| Zero-shot | Send a task instruction with no examples | Simple, well-defined tasks where the model likely has sufficient prior knowledge |
| Few-shot | Provide 2–5 input/output examples before the task | When output format or style needs to be demonstrated explicitly |
| Chain-of-thought | Ask the model to reason step by step before answering | Complex reasoning, math, or multi-step logic problems |
| Role prompting | Assign the model a persona in the system prompt | When a specific tone, expertise, or perspective improves the output |
| System prompt | Separate standing instructions from the user turn | Setting persistent behaviour, rules, or context across a conversation |
| Negative prompting | Explicitly state what the model should not do or include | Preventing unwanted content, formats, or hallucinated details |
| XML-tagged prompts | Wrap sections of the prompt in XML tags | Improving structure and reducing ambiguity in complex multi-part prompts |
| Self-Consistency | Sample multiple chain-of-thought completions independently and select the majority answer to improve reliability on reasoning tasks. |

## Few-Shot Example

**Bad prompt:**
```text
Translate this to French.
```

**Good few-shot prompt:**
```text
Translate English sentences to French. Follow the examples exactly.

English: The meeting is at 3 pm.
French: La réunion est à 15h.

English: Please submit the report by Friday.
French: Veuillez soumettre le rapport d'ici vendredi.

English: The deployment failed due to a network timeout.
French:
```

## Chain-of-Thought Example

```text
Prompt:
A server processes 120 requests per minute. After a deployment, throughput
drops by 25%. How many requests per minute does it now process?
Think step by step.

Expected model output:
Step 1: Identify the original throughput — 120 requests per minute.
Step 2: Calculate the reduction — 25% of 120 = 0.25 × 120 = 30 requests.
Step 3: Subtract the reduction — 120 − 30 = 90 requests per minute.
Answer: The server now processes 90 requests per minute.
```

## Using XML Tags (Claude-specific)

Wrapping distinct sections of a prompt in XML tags helps Claude distinguish instructions from content and reduces misinterpretation of nested or multi-part inputs.

```xml
<instructions>
  Summarise the document below in exactly 3 bullet points.
  Focus on technical decisions, not business context.
</instructions>

<document>
  {{PASTE_DOCUMENT_HERE}}
</document>

<example>
  • Decision 1: Migrated auth service to OAuth 2.0 for stateless tokens.
</example>
```

## Common Anti-Patterns

| Anti-pattern | Better approach |
|---|---|
| Vague task description | State the task in one concrete imperative sentence with a clear success criterion |
| No output format specified | Explicitly request the format: "Return a JSON object with keys X, Y, Z" |
| Asking multiple questions at once | Break into separate prompts or number each sub-task |
| No examples provided | Add at least one input/output example when the desired style is non-obvious |
| Relying on "do your best" phrasing | Define what good looks like with constraints, length limits, or examples |

## Prompt Template Starter

```text
ROLE: [Describe the persona or expertise the model should adopt, e.g. "You are a senior Python engineer."]

CONTEXT: [Provide any background information the model needs, e.g. "The codebase uses FastAPI and PostgreSQL."]

TASK: [State the single, concrete action you want the model to perform, e.g. "Refactor the function below to remove the nested loops."]

OUTPUT FORMAT: [Specify structure, length, and format, e.g. "Return only the refactored function as a Python code block, no explanation."]

CONSTRAINTS: [List what the model must not do, e.g. "Do not change the function signature. Do not add new dependencies."]
```

## References

- [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Google Prompting Guide](https://ai.google.dev/gemini-api/docs/prompting-intro)

**See also:** [Prompting Best Practices](../05-best-practices/prompting-best-practices.md) · [LLM Concepts](llm-concepts.md)

---

_Last updated: 2026-04_
