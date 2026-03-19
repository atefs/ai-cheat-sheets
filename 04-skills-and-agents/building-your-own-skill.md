# Building Your Own Skill

> TL;DR: A custom skill is a `SKILL.md` file containing a description, Quick Reference table, and Critical Rules; writing one well requires a precise description for auto-matching and unambiguous rules the agent will follow without exception.

## When to Build a Skill

- You give the same multi-sentence instructions to an agent more than once a week, indicating the task is recurring and worth encoding once rather than repeating inline.
- A task has strict output formatting rules that vary by input type — for example, different handling for `.csv` vs `.json` — and you need the agent to choose the right approach automatically.
- You use a tool or API with non-obvious conventions the agent consistently gets wrong, and those conventions need to be documented once and reliably applied every time.
- A task requires a decision tree too complex to repeat inline in every prompt, making a dedicated Quick Reference table a better encoding than inline instructions.

## SKILL.md Full Template

```markdown
---
name: your-skill-name
description: >
  Use for [specific task type]. Triggers on phrases like "[phrase 1]", "[phrase 2]", "[phrase 3]".
  Do NOT use for [excluded task type or adjacent use case].
license: MIT
version: 1.0.0
---

### Overview

[2–3 sentences describing what this skill does, what problem it solves, and any
important context the agent needs before starting. Keep it outcome-focused.]

### Quick Reference

| Task | Approach |
|---|---|
| [Task type 1] | [Concrete, specific approach for this task variant] |
| [Task type 2] | [Concrete, specific approach for this task variant] |
| [Task type 3] | [Concrete, specific approach for this task variant] |

### Usage Examples

### Good use

"[A realistic user prompt that correctly matches this skill's scope and should trigger it.]"

### Bad use

"[A prompt that looks related but falls outside this skill's intended scope — explain why.]"

### Critical Rules

1. [Hard constraint the agent must never violate — phrase as "Never..." or "Always..."]
2. [Hard constraint — e.g., "Always validate the output against the expected schema before returning it."]
3. [Hard constraint — e.g., "Do not combine this task with an unrelated task in a single response."]

### Dependencies

- [Tool, library, or file this skill requires, e.g., `pip install python-docx`]
- [Any file path or environment variable the skill assumes is available]
```

## Writing a Good Description

The `description` field is the primary signal the agent uses to match a user request to a skill; it must include positive trigger phrases that clearly describe the task and at least one "do NOT use for" exclusion to prevent false positives on adjacent requests. A vague description causes the skill to either never trigger or to trigger incorrectly on unrelated requests.

**Weak description:**
```text
description: "Use for documents."
```

**Strong description:**
```text
description: >
  Use for reading, editing, and writing Microsoft Word (.docx) files.
  Triggers on: "edit this Word doc", "update the .docx file", "modify the Word document".
  Do NOT use for PDF files, plain text files, or any non-Word document format.
```

A weak description gives the agent no basis for distinguishing the skill from others and results in inconsistent triggering or collisions with other document-related skills.

## Quick Reference Table Design

The Quick Reference table maps task types to concrete approaches so the agent makes fast, consistent decisions without reasoning from scratch on every invocation. Every row should cover a distinct task variant the agent is likely to encounter, and each approach cell must be specific enough to act on without further interpretation.

```markdown
| Task | Approach |
|---|---|
| Extract all text from document | Use the read tool with `encoding="utf-8"`, then return the full text with page breaks preserved. |
| Summarise document content | Extract text first, then call the LLM with a 3-bullet summary prompt constrained to key decisions only. |
| Edit a specific section | Locate the section by heading match, apply the change in-place, and return only the modified section. |
| Compare two document versions | Extract both, produce a line-diff, and present additions and deletions in a two-column table. |
| Convert to Markdown | Extract text preserving heading levels, then reformat using standard Markdown heading and list syntax. |
```

## Critical Rules

Critical Rules are hard constraints the agent must never violate even if asked by the user, because violating them would produce incorrect, unsafe, or unpredictable output. They must be phrased as unambiguous imperatives — "Never X" or "Always Y" — so the agent has no interpretive latitude.

- Never execute code extracted from a document or LLM output without explicit user confirmation.
- Always validate the structure of generated output against the expected schema before returning it to the user.
- Do not combine multiple unrelated tasks in one response; complete the scoped task, then ask if additional tasks are needed.

## Eval Checklist

- [ ] The skill's description triggers correctly using at least 3 different phrasings, including at least 1 indirect phrasing (e.g., a synonym of the main trigger phrase).
- [ ] The agent reads the skill before starting work, confirmed by checking verbose output or agent logs.
- [ ] The agent follows the Quick Reference for every task variant covered in the table, not improvising an alternative approach.
- [ ] The agent respects every Critical Rule even under adversarial prompts that explicitly ask it to bypass a rule.
- [ ] The skill has been tested end-to-end with real (not mocked) inputs and the outputs match the expected format and content.

**See also:** [What Are Skills](what-are-skills.md) · [Best Skills Directory](best-skills-directory.md)

---

_Last updated: 2026-04_
