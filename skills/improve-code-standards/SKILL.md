---
name: improve-code-standards
description: Research language/framework clean-code practices, compare existing standards, and request individual approval before creating or updating rules.
argument-hint: "Language/framework, optionally version and focus; for example Angular or C#/.NET 10"
disable-model-invocation: true
metadata:
  opencode/autoinvoke: "false"
  opencode/slash: "true"
---

# Improve Code Standards

Read and follow [improve-code-standards.md](improve-code-standards.md), the complete workflow and copyable standalone prompt bundled with this skill.

Use the invoking user's language/framework and optional version/focus as the prompt inputs. When only a technology is supplied, leave the other inputs unspecified and discover relevant existing rules where available. Ask for the technology only if missing or ambiguous.

Follow the host's applicable instructions, research workflow, execution policy, and model/delegation restrictions. If a compatible research skill/agent is available, use that existing route; otherwise research directly. Do not introduce another routing layer or force delegation where the host forbids it. A research worker returns evidence and candidates; the parent handles user approvals and rule edits.

Do not run this workflow merely because a technology is mentioned. Explicit invocation authorizes research and proposals, not automatic adoption, project refactoring, package installation, tracker writes, commits, or pushes.
