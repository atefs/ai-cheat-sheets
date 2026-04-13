# Prompting Best Practices

> TL;DR: Well-structured prompts — with explicit role, context, output format, and examples — consistently outperform vague ones; treat prompting as an iterative engineering process, not a one-shot guess.

## The 5 Principles

1. **Be specific:** State the exact task, success criteria, and scope in concrete terms so the model has no room to misinterpret the request.
2. **Provide context:** Give the model the background it needs — the audience, the system it operates in, or the data it should consider — rather than assuming it can infer this.
3. **Use examples:** Include at least one input/output example when the desired style, format, or reasoning pattern is non-obvious or domain-specific.
4. **Specify output format:** Explicitly name the format you expect — JSON, Markdown, bullet list, table — and describe its structure so the model produces machine-usable output on the first try.
5. **Iterate:** Treat the first response as a diagnostic; identify the single biggest failure and make exactly one targeted change per iteration rather than rewriting the entire prompt.

## Do's and Don'ts

| Do | Don't |
|---|---|
| Assign a role and provide relevant context in the system prompt | Give no background and expect the model to infer the task domain |
| Specify the exact output format, length, and structure you need | Leave format unspecified and clean up the output in post-processing |
| Include at least one concrete input/output example for non-obvious tasks | Describe the desired output abstractly without showing what it looks like |
| Break a complex multi-step task into sequenced sub-tasks | Pack multiple independent questions or tasks into a single prompt |
| Use positive instructions ("return only X") alongside negative ones | Rely solely on negative constraints ("don't return Y") with no positive guidance |
| Test your prompt against edge cases and unusual inputs | Only test the happy path and assume the model generalises correctly |
| Adjust one prompt element at a time and re-evaluate after each change | Rewrite the entire prompt after one failure without diagnosing the root cause |
| Use the system prompt to set persistent rules and role | Repeat standing instructions in every user message, increasing token cost |
| Use delimiters (XML tags, triple quotes) to separate instruction text from input data | Mix instruction and input data in one unstructured block with no visual separation |

## Prompt Anti-Patterns

| Anti-pattern | Why it fails | Fix |
|---|---|---|
| Vague task description | The model cannot distinguish between multiple valid interpretations and picks one arbitrarily | Rewrite the task as a single concrete imperative with a clear success criterion |
| No output format specified | The model selects a format that is convenient for text generation but not for downstream processing | Add an `OUTPUT FORMAT:` block specifying structure, field names, and length limits |
| Asking multiple questions at once | The model answers the easiest sub-question fully and gives shallow coverage to the rest | Split into separate prompts or number each sub-task and request answers in the same order |
| No examples provided | The model defaults to generic style when the task requires a domain-specific or unusual output pattern | Add at least one input/output pair that demonstrates exactly the format and tone expected |
| Ambiguous pronoun references | Pronouns like "it" or "they" can refer to different entities in a complex prompt, causing the model to reason about the wrong subject | Replace ambiguous pronouns with explicit noun phrases or use XML tags to delimit each entity |
| Asking the model to "try its best" | This phrase provides no actionable constraint and effectively permits any output quality | Replace with a specific quality criterion such as a length limit, a format requirement, or a concrete definition of done |

## Output Format Control

```text
OUTPUT FORMAT:

JSON (with schema):
Return a JSON object with exactly these keys:
{ "summary": "<string>", "sentiment": "positive|negative|neutral", "confidence": <float 0.0-1.0> }

Markdown (with heading structure):
Return a Markdown document with ## Introduction, ## Findings, and ## Recommendations sections only.

Bullet list (with max items):
Return exactly 5 bullet points. Each bullet is one sentence. No sub-bullets.

Table (with column names):
Return a Markdown table with columns: | Model | Context | Best for |
```

## System Prompt Best Practices

- Set the agent's role in the first sentence of the system prompt so every subsequent instruction is interpreted through the correct persona and domain lens.
- Define hard constraints explicitly — list what the model must never do, what topics are out of scope, and what formats are prohibited.
- Specify the default output format so responses are structured consistently even when the user's message does not mention format.
- Add 1–2 worked examples for non-obvious behaviour — for example, how to handle ambiguous input, how to format a table with missing data, or when to ask a clarifying question.
- State explicitly what the agent must NOT do as a separate section at the end of the system prompt, so it is not buried in positive instructions.

## JSON Output Tips

For JSON output, include a literal schema example rather than describing the structure in prose; models produce fewer key-name errors when shown a concrete object alongside the field descriptions.

## Iterative Prompting

1. **Start broad** — send an initial prompt and evaluate the full output to get a baseline; do not pre-optimise before seeing the first result.
2. **Identify the failure** — pinpoint the specific failure mode: missing context, wrong output format, ambiguous task definition, or incorrect reasoning, before making any changes.
3. **Add one constraint or example** — make exactly one targeted change per iteration (add an example, specify a format, narrow the scope) and re-evaluate; changing multiple variables at once makes it impossible to know which change caused the improvement.

## Worked Example

**Bad prompt:**
```text
Summarise this article and tell me if it's good.
```

**Improved prompt:**
```text
ROLE: You are a technical editor reviewing developer blog posts.

CONTEXT: The article below is a draft post for a developer audience familiar with Python
and REST APIs but new to vector databases.

TASK: Summarise the article and evaluate its technical accuracy and clarity.

OUTPUT FORMAT:
Return exactly 3 sections:
1. Summary: 2–3 sentences covering the main argument.
2. Strengths: a bullet list of up to 3 specific things done well.
3. Issues: a bullet list of up to 3 technical inaccuracies or unclear sections,
   each with a one-sentence suggested fix.

CONSTRAINTS: Do not comment on writing style or grammar. Focus only on technical
accuracy and logical structure.

ARTICLE:
{{article_text}}
```

**See also:** [Prompt Engineering](../01-foundations/prompt-engineering.md) · [Agent Design Patterns](agent-design-patterns.md)

---

_Last updated: 2026-04_
