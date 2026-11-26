# skills-and-prompts
AI skills and prompts that have improved my DX with my coding agents.

## Improve code standards

Research a language or framework, compare existing rules, approve recommendations individually, then save only the selected standards. This is the reusable workflow used to build Angular and .NET guidelines.

- [Skill](skills/improve-code-standards/SKILL.md)
- [Copyable prompt](skills/improve-code-standards/improve-code-standards.md) — replace `{{TECHNOLOGY}}`; the other inputs are optional.

The prompt is bundled beside the skill so the package is self-contained and the workflow has one source of truth.

### OpenCode usage

Copy the whole `skills/improve-code-standards/` directory into `~/.config/opencode/skills/`, preserving `improve-code-standards.md` beside `SKILL.md`, then restart OpenCode.

```text
/improve-code-standards Angular
/improve-code-standards C# / .NET 10
/improve-code-standards PHP / Laravel; focus on validation and service boundaries
```

The skill researches first and shows a sourced candidate table. It asks about each rule before adoption and brings conflicting existing standards back for a separate decision. It does not silently install packages, upgrade projects, or impose another project's architecture.

### Other agents or plain chat

Copy the prompt, provide the technology, and optionally supply versions, existing standards, and a destination. Without file tools, it returns the approved rules for you to save. Online research requires browsing tools; unavailable sources must be reported rather than invented.
