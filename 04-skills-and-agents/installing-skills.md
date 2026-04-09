# Installing Skills

> TL;DR: Skills are installed by cloning or creating a folder containing a `SKILL.md` file into the agent's configured skills directory; the agent discovers them automatically on the next request.

## Prerequisites

- `git` must be installed and available on your `PATH`.
- A Claude-based agent that supports skill mounting, such as the Claude Code CLI or a custom agent setup with the skills directory path configured in its settings.

## Directory Structure

```text
/mnt/skills/
├── public/          # community and third-party skills cloned from GitHub
│   └── <skill-name>/
│       └── SKILL.md
├── user/            # personal skills you have written for your own workflows
│   └── <skill-name>/
│       └── SKILL.md
└── examples/        # sample skills provided for reference and testing
    └── <skill-name>/
        └── SKILL.md
```

## Installing a Public Skill

1. Find the skill's GitHub repository (check the `best-skills-directory.md` or the skills community index).
2. Clone the repository into `/mnt/skills/public/<skill-name>/` — for example: `git clone https://github.com/org/skill-pdf /mnt/skills/public/pdf`.
3. Verify that `SKILL.md` exists at the root of the cloned folder: `ls /mnt/skills/public/<skill-name>/SKILL.md`.
4. Test by sending a trigger phrase to your agent and confirming it reads the skill before responding.
5. To pin a specific version, check out a tagged release after cloning: `git -C /mnt/skills/public/<skill-name> checkout v1.0.0`.

## Installing a Custom Skill

1. Create a new folder at `/mnt/skills/user/<your-skill-name>/` — for example: `mkdir -p /mnt/skills/user/my-api-skill`.
2. Write a `SKILL.md` file inside that folder using the anatomy template from `what-are-skills.md` as your starting point.
3. Ensure the `description` field contains specific trigger words that describe exactly when the skill should activate and includes at least one "do NOT use for" exclusion.
4. Test with at least 2 different prompt phrasings to confirm the agent picks up the skill in both cases.

## Testing a Skill

- [ ] The agent reads the skill before starting the task (check verbose output or agent logs).
- [ ] The agent follows the Quick Reference table for task decisions rather than improvising an approach.
- [ ] The agent respects every item in the Critical Rules list, including under edge-case or adversarial prompts.

## Troubleshooting

| Problem | Fix |
|---|---|
| Skill not triggered | Check that the `description` field contains the specific words used in your test prompt; broaden the trigger phrase list. |
| Wrong skill triggered | Add a "do NOT use for" exclusion to the competing skill's description to narrow its activation scope. |
| `SKILL.md` file not found | Verify the file is named exactly `SKILL.md` (case-sensitive) and is at the root of the skill folder, not in a subdirectory. |
| Agent ignores Critical Rules | Rewrite each rule as an explicit imperative ("Never do X") and move the most important rule to position 1 in the numbered list. |

**See also:** [What Are Skills](what-are-skills.md) · [Building Your Own Skill](building-your-own-skill.md)

---

_Last updated: 2026-04_
