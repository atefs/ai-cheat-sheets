# Cursor and AI IDEs

> TL;DR: AI IDEs and coding agents accelerate development by embedding LLMs directly into the editor or CLI; choosing the right tool depends on whether you need inline autocomplete, agentic file-editing, or full CLI autonomy.

## AI IDE Overview

| Tool | Underlying model(s) | Key feature |
|---|---|---|
| Cursor | GPT-4o, Claude Sonnet, and user-configurable providers | Full codebase context via `@` references and inline diff editing across multiple files |
| Windsurf | Claude 3.5 Sonnet, GPT-4o, and user-configurable providers | Cascade agentic flow that writes, runs, and debugs code in a continuous multi-step loop |
| GitHub Copilot | GPT-4o, Claude 3.5 Sonnet, Gemini 1.5 Pro | Inline autocomplete and a chat panel with awareness of the open file and repository |
| Cline (VS Code extension) | Any API-compatible provider (OpenAI, Anthropic, Ollama, etc.) | Autonomous agent that reads, writes, and executes terminal commands with per-action user approval |
| Claude Code | Claude Sonnet 4.6 and Opus 4.6 | CLI-first agent with full filesystem access, git integration, MCP support, and loadable skills |

## Cursor Setup

1. Download and install Cursor from [cursor.com](https://www.cursor.com).
2. Open Settings → Models and add your API key for the provider of choice (OpenAI, Anthropic, or another compatible provider).
3. Select your default model from the model dropdown in Settings → Models.
4. Create a `.cursorrules` file at the repo root to configure project-specific behaviour such as language version, code style rules, and test requirements.

## .cursorrules Template

```text
# Language and framework
Language: TypeScript
Framework: Next.js 14 (App Router)
Runtime: Node.js 20

# Code style rules
Use named exports, not default exports.
Prefer async/await over Promise chains.
Use Zod for all input validation.
Keep React components under 150 lines; extract logic into custom hooks.

# Test requirements
Write Jest unit tests for all utility functions.
Use React Testing Library for component tests.
Aim for 80% line coverage on all new files.

# Things NOT to do
Do not use the `any` TypeScript type.
Do not write console.log statements in production code.
Do not import from server-only modules in client components.
Do not bypass ESLint rules with eslint-disable comments.
```

## Claude Code Quickstart

```bash
# Step 1: Install Claude Code globally via npm
npm install -g @anthropic-ai/claude-code

# Step 2: Authenticate with your Anthropic account
claude auth

# Step 3: Navigate to your project and launch Claude Code
cd /path/to/your/project
claude
```

## Best Prompts for Coding Agents

| Task | Prompt pattern |
|---|---|
| Refactor a function | "Refactor this function to remove the nested loops; preserve the existing function signature and ensure all existing tests still pass." |
| Add unit tests | "Write Jest unit tests for the function below; cover the happy path, a null input, and at least two edge cases." |
| Explain a code block | "Explain what this code does step by step; assume I understand JavaScript but am unfamiliar with this codebase." |
| Fix a bug | "This function returns undefined when the input array is empty; fix the bug without changing the function signature or breaking existing tests." |
| Generate API docs | "Generate JSDoc comments for every function in this file; include @param, @returns, and @throws tags where applicable." |
| Generate TypeScript types from a JSON sample | "Generate TypeScript interfaces for the JSON object below; use strict types with no `any` and export each interface." |

## References

- [Cursor Documentation](https://docs.cursor.com/)
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code/overview)

**See also:** [MCP Servers](mcp-servers.md) · [What Are Skills](../04-skills-and-agents/what-are-skills.md)

---

_Last updated: 2026-04_
