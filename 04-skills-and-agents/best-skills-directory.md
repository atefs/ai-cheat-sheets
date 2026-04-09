# Best Skills Directory

> TL;DR: A curated directory of battle-tested skills for Claude Code and compatible agents; use the trigger phrases column to know when each skill activates and the notable rules column to understand its hard constraints.

## How to Read This Directory

Each entry shows the skill name, what it does, trigger phrases, and any notable rules. Use the trigger phrases column to know when an agent will activate a given skill.

## Document Skills

| Skill | Trigger phrases | What it handles | Notable rules |
|---|---|---|---|
| `docx` | "edit this Word doc", "update the .docx", "modify the Word file" | Reading, editing, and writing `.docx` files while preserving styles and structure | Never flatten tracked changes without explicit user confirmation. |
| `pdf` | "read this PDF", "summarise the PDF", "extract from PDF" | Extracting and processing text from PDF files with page-aware formatting | Never fabricate content when a page is unreadable; report the extraction failure instead. |
| `pdf-reading` | "read the PDF", "parse this PDF", "show me the PDF text" | Low-level PDF text extraction optimised for accuracy over formatting | Always return raw extracted text before any summarisation or transformation. |
| `xlsx` | "update the spreadsheet", "edit this Excel file", "modify the .xlsx" | Reading and writing `.xlsx` files while preserving formulas, named ranges, and sheet structure | Never overwrite a formula cell with a literal value unless the user explicitly requests it. |
| `pptx` | "update the slides", "edit this presentation", "modify the PowerPoint" | Modifying PowerPoint files slide by slide, preserving layout, animations, and speaker notes | Never reorder slides without explicit user confirmation of the new order. |

## Web & Frontend Skills

| Skill | Trigger phrases | What it handles | Notable rules |
|---|---|---|---|
| `frontend-design` | "build a UI component", "design this page", "create a React component" | Applying consistent design system rules, accessibility patterns, and component conventions to frontend code | Never hard-code colour values; always use design token variables. |

## File Utility Skills

| Skill | Trigger phrases | What it handles | Notable rules |
|---|---|---|---|
| `file-reading` | "read this file", "show me the contents", "open this file" | Reading files of any supported type using the appropriate tool and returning structured, readable output | Always confirm the file exists and is readable before attempting extraction. |

## Agent & Workflow Skills

| Skill | Trigger phrases | What it handles | Notable rules |
|---|---|---|---|
| `code-review` | "review this code", "check my PR", "look for issues" | Performs a structured code review with severity ratings and concrete improvement suggestions for each finding. |
| `skill-creator` | "create a new skill", "write a SKILL.md", "build a skill for" | Scaffolding new `SKILL.md` files that follow the full template with all required sections and a well-formed description field | Never publish a skill without at least 3 confirmed trigger phrases tested against the agent. |

## Skill Quality Signals

- The `description` field contains specific trigger words that distinguish it from other skills and includes at least one "do NOT use for" exclusion to prevent false positives.
- A Quick Reference table covers all common task variants so the agent makes consistent decisions without improvising.
- Explicit "do NOT use for" cases are listed in the description to prevent the skill from firing on adjacent but out-of-scope requests.
- A Critical Rules section with hard constraints is present and every rule is phrased as an unambiguous imperative.
- The skill has been tested with at least 3 different real prompts and confirmed to trigger correctly and follow all rules in each case.

## Contributing a Skill

- Read `building-your-own-skill.md` before creating a new skill to understand the required template structure and description conventions.
- Follow the contribution guidelines in `CONTRIBUTING.md` for branch naming, PR format, and content standards.
- Open a PR with the skill folder and a test prompt that demonstrates it triggering correctly and producing the expected output.

**See also:** [What Are Skills](what-are-skills.md) · [Building Your Own Skill](building-your-own-skill.md)

---

_Last updated: 2026-04_
