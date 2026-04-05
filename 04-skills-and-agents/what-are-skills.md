# What Are Skills

> TL;DR: A Skill is a Markdown file (`SKILL.md`) that provides an AI agent with task-specific instructions, constraints, and decision patterns; loading a skill extends the agent's behaviour for a defined task category without touching the underlying model or system prompt.

## What Is a Skill?

A Skill is a `SKILL.md` file that gives an AI agent specific instructions, constraints, and patterns for a task category. It is mounted at a known path and read by the agent before it begins work. Skills let you extend agent behavior without modifying the underlying model or system prompt.

## Anatomy of a SKILL.md

```markdown
---
name: example-skill
description: >
  Use for [specific task]. Triggers on phrases like "[phrase 1]", "[phrase 2]".
  Do NOT use for [excluded task type].
license: MIT
---

## Overview

[1–2 sentences describing what this skill does and the problem it solves.
Keep it focused on outcomes, not implementation details.]

## Quick Reference

| Task | Approach |
|---|---|
| [Task type 1] | [Concrete approach for this task] |
| [Task type 2] | [Concrete approach for this task] |
| [Task type 3] | [Concrete approach for this task] |

## Usage Examples

**Good use:** "[A prompt that correctly triggers this skill and matches its scope.]"

**Bad use:** "[A prompt that looks related but is outside this skill's intended scope.]"

## Critical Rules

1. [Hard constraint the agent must never violate, even if the user asks.]
2. [Hard constraint — e.g., always validate output format before returning.]
3. [Hard constraint — e.g., never combine this task with unrelated tasks.]
```

## How Skills Are Triggered

- The agent receives a user request describing a task or asking for help with a specific type of work.
- The agent reads the `description` fields of all skills mounted at the configured skills directory path.
- The agent matches the user's request semantically against each skill's `description` field, looking for alignment with the trigger phrases and excluding mismatches flagged with "do NOT use for".
- If no skill matches, the agent proceeds using only its system prompt and the user's message, without any skill-specific guidance.
- If a match is found, the agent reads the full `SKILL.md` and follows its instructions, Quick Reference table, and Critical Rules before proceeding with the task.

## Skill vs System Prompt vs Tool

| Feature | Skill | System Prompt | Tool |
|---|---|---|---|
| Storage location | File on disk at a mounted path (`/mnt/skills/`) | Passed inline in the API request or agent config | Registered in code or config as a callable function |
| Scope | A specific task category (e.g., "process PDFs") | The entire conversation or agent session | A single discrete action (e.g., "search the web") |
| Who defines it | Any developer or user; shareable and versioned | The application developer | The developer who builds the integration |
| Runtime behaviour | Read by the agent at task start; guides strategy and rules | Applied before every model call; sets tone and constraints | Invoked by the model when it decides an external action is needed |
| Reusability | High — clone a skill folder to reuse across projects | Low — embedded per deployment | Moderate — tools can be shared but require code-level integration |

## Real-World Skill Examples

| Skill | Trigger phrase examples | What it does |
|---|---|---|
| `docx` | "edit this Word doc", "update the .docx file" | Reads, edits, and writes `.docx` files using structured content preservation rules. |
| `pdf` | "read this PDF", "summarise the PDF" | Extracts and processes text from PDF files with page-aware formatting. |
| `pptx` | "update the slides", "edit this presentation" | Modifies PowerPoint files slide by slide, preserving layout and speaker notes. |
| `xlsx` | "update the spreadsheet", "edit this Excel file" | Reads and writes `.xlsx` files while preserving formulas and named ranges. |
| `frontend-design` | "build a UI component", "design this page" | Applies consistent design system rules and component patterns to frontend code. |
| `file-reading` | "read this file", "show me the contents" | Reads files of any type using the appropriate tool and returns structured output. |

**See also:** [Installing Skills](installing-skills.md) · [Building Your Own Skill](building-your-own-skill.md)

---

_Last updated: 2026-04_
