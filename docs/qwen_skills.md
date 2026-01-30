# Qwen Code Agent Skills (Experimental)

**Source:** [Qwen Code Docs](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/)

## Overview
Agent Skills are modular capabilities that extend Qwen Code's effectiveness. They consist of organized folders containing instructions (in a `SKILL.md` file) and optional scripts or resources.

**Note:** Skills are currently experimental and must be enabled with `--experimental-skills` or via `settings.json`.

## How to Enable
*   **CLI:** `qwen --experimental-skills`
*   **Settings (`~/.qwen/settings.json`):**
    ```json
    { "tools": { "experimental": { "skills": true } } }
    ```

## Key Concepts
*   **Invocation:** Skills are primarily model-invoked (the model decides when to use them). Users can explicitly invoke them using `/skills <skill-name>`.
*   **Structure:** A skill is a directory containing a `SKILL.md` file.
*   **Personal Skills:** stored in `~/.qwen/skills/`.
*   **Project Skills:** stored in `.qwen/skills/` within a project.

## Creating a Skill
1.  **Directory:** Create a directory for the skill (e.g., `.qwen/skills/my-skill`).
2.  **`SKILL.md`:** Create this file with YAML frontmatter and Markdown instructions.

### Example `SKILL.md`
```markdown
---
name: your-skill-name
description: Brief description of what this Skill does and when to use it
---
# Your Skill Name
## Instructions
Provide clear, step-by-step guidance for Qwen Code.
## Examples
Show concrete examples of using this Skill.
```

### Supporting Files
You can add `reference.md`, `examples.md`, or scripts in subdirectories like `scripts/` and refer to them in `SKILL.md`.

## Managing Skills
*   **List Skills:** `/skills` command or check the filesystem.
*   **Test:** Ask questions matching the skill's description.
*   **Debug:** Use `qwen --experimental-skills --debug`.
*   **Share:** Commit project skills to git.

## Best Practices
*   **Keep Focused:** One skill per capability.
*   **Clear Descriptions:** Specific triggers help the model know when to activate the skill.
