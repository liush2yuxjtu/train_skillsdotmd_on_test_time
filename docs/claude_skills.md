# Claude Code Skills

**Source:** [Claude Code Docs](https://code.claude.com/docs/en/skills)

## Overview
Skills extend Claude Code's capabilities. They consist of a `SKILL.md` file with instructions that Claude follows when the skill is invoked. Claude can use skills automatically based on your request or you can invoke them directly using `/skill-name`.

## Where Skills Live
*   **Enterprise:** Managed settings (highest priority).
*   **Personal:** `~/.claude/skills/<skill-name>/SKILL.md` (all projects).
*   **Project:** `.claude/skills/<skill-name>/SKILL.md` (project-specific).
*   **Plugin:** `<plugin>/skills/<skill-name>/SKILL.md`.

## Creating a Skill
1.  **Directory:** Create a directory (e.g., `~/.claude/skills/my-skill`).
2.  **`SKILL.md`:** Create this file with YAML frontmatter and Markdown instructions.

### Example `SKILL.md`
```markdown
---
name: my-skill
description: Explains code with visual diagrams and analogies.
disable-model-invocation: false
user-invocable: true
allowed-tools: Read, Grep
---

When explaining code, always include:
1. **Start with an analogy**: Compare the code to something from everyday life
2. **Draw a diagram**: Use ASCII art to show the flow, structure, or relationships
```

### Frontmatter Reference
*   `name`: Display name / slash command.
*   `description`: Recommended. Helps Claude decide when to use it.
*   `disable-model-invocation`: If true, only you can invoke it manually.
*   `user-invocable`: If false, only Claude can invoke it.
*   `allowed-tools`: List tools Claude can use without asking permission.
*   `model`: Model to use.
*   `context`: Set to `fork` to run in a subagent.
*   `agent`: Subagent type if `context: fork`.
*   `hooks`: Skill lifecycle hooks.

## Advanced Patterns
*   **String Substitutions:** `$ARGUMENTS`, `$0`, `$1`, `${CLAUDE_SESSION_ID}`.
*   **Dynamic Context:** Run shell commands (e.g., `!gh pr diff`) and inject output.
*   **Subagents:** Run skills in isolation using `context: fork`.
*   **Visual Output:** Generate interactive HTML files.
*   **Supporting Files:** Reference other files (`reference.md`, `examples.md`) in `SKILL.md`.

## Troubleshooting
*   **Not Triggering:** Check description, verify availability, try manual invocation.
*   **Too Often:** Make description specific or use `disable-model-invocation: true`.
*   **Missing:** Check character budget warning (`/context`).
