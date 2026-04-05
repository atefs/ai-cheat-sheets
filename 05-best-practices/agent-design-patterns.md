# Agent Design Patterns

> TL;DR: Agent design patterns are reusable architectures for LLM-driven systems; choosing the right pattern depends on task complexity, latency constraints, and whether the problem requires autonomous multi-step reasoning or structured delegation.

## Core Patterns

| Pattern | Description | When to use |
|---|---|---|
| ReAct | The model alternates between reasoning (Thought) and acting (Action/Observation) in a loop until it reaches an answer. | Open-ended tasks requiring dynamic tool selection and multi-step reasoning over unknown terrain. |
| Plan-and-Execute | A planner LLM generates a step-by-step plan upfront; a separate executor LLM carries out each step. | Long-horizon tasks where upfront planning reduces wasted tool calls and improves coherence. |
| Reflection | The model generates an output, then critiques and revises it in subsequent passes before returning the final result. | Tasks where output quality is critical and a single-pass response is likely to miss edge cases. |
| Tool Use | The model selects and calls predefined external functions to retrieve data or trigger actions. | Any task requiring access to real-time information, computation, or external system state. |
| Multi-Agent | Multiple specialised agents operate in parallel or sequence, each solving a sub-problem, with results aggregated. | Tasks too broad for a single agent's context window or that benefit from parallel specialisation. |
| Supervisor-Worker | A coordinator agent decomposes tasks and delegates sub-tasks to worker agents, then synthesises their outputs. | Complex pipelines where different sub-tasks require different tools, prompts, or expertise. |

## ReAct Pattern

```text
Thought: I need to find the current population of Tokyo to answer the question accurately.
Action: search("Tokyo population 2024")
Observation: Tokyo Metropolis has a population of approximately 14 million (city) and 37.4 million (metro).

Thought: The question asks for the city population. I should confirm the administrative boundary used.
Action: search("Tokyo Metropolis administrative definition")
Observation: Tokyo Metropolis (Tokyo-to) comprises 23 special wards and surrounding cities, totalling ~14 million residents.

Thought: I now have a precise, sourced figure for the city population and can give a definitive answer.
Action: finish("Provide the city population figure with source context.")
Observation: Sufficient information collected to form a complete answer.

Answer: The population of Tokyo Metropolis is approximately 14 million people within the city boundary.
```

## Multi-Agent Pattern

```text
              Supervisor
             /     |     \
            ↓      ↓      ↓
        Agent A  Agent B  Agent C
       (Research) (Code)  (Review)
```

The Supervisor decomposes an incoming task into sub-tasks, dispatches each to the most appropriate worker agent, and synthesises the individual outputs into a unified final response.

## Tool Design Rules

- One tool = one clearly scoped action; a tool that does two things is a hidden source of agent errors because the model cannot predict which side-effect it will trigger.
- The tool's description must be specific enough for the agent to choose it without ambiguity — include what it does, what inputs it expects, and any notable limitations or failure modes.
- Define explicit input types and output types in the tool schema so the model generates valid arguments and downstream code can safely consume the result.
- Handle errors inside the tool and return a structured error message rather than raising an exception; an unhandled exception crashes the agent loop, while a structured error lets the agent decide how to recover.
- Summarise or truncate long tool outputs before returning them; a tool that returns thousands of tokens risks saturating the context window and degrading reasoning on subsequent steps.

## When NOT to Use Agents

- The task can be solved with a single well-structured prompt, making the overhead of an agent loop — extra latency, extra tokens, extra failure modes — unnecessary.
- The task requires deterministic, auditable output at every step, where the model's freedom to choose tools and reasoning paths introduces unacceptable unpredictability.
- Latency is critical and each additional agent step adds a full LLM roundtrip, making a single-pass prompt or a hardcoded pipeline the better engineering choice.
- The cost of tool errors is high and human review is required at every step, meaning the autonomy that defines an agent actively works against the workflow's safety requirements.

**See also:** [What Are Skills](../04-skills-and-agents/what-are-skills.md) · [AI Security](ai-security.md)

---

_Last updated: 2026-04_
