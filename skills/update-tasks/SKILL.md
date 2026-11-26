---
name: update-tasks
description: Import GitHub issues into local task records in a fresh conversation, or synchronize current project-task progress when the conversation contains active work.
argument-hint: "Optional issue IDs, project scope, or an explicit import/current-session request"
disable-model-invocation: true
metadata:
  opencode/autoinvoke: "false"
  opencode/slash: "true"
---

# Update Tasks

Synchronize task records only. Invoking this skill authorizes reconciliation of existing records and creation of records for clearly approved tasks. It does not authorize implementation, new product decisions, dependency installation, branch changes, commits, pushes, or a new planning/interview workflow.

Follow the [ticket synchronization policy](../../rules/tickets.md), [execution policy](../../rules/execution.md), and [Git rules](../../rules/version-control.md), plus the target repository's instructions and tracker policy. Use the question tool for missing permissions, unresolved conflicts, or ambiguous task scope.

## 1. Select the mode from task context

- **GitHub import:** there is no meaningful prior project-task context in this conversation. Fetch GitHub issues and reconcile their facts into the project's local records. Merely invoking this command, discussing the skill, or seeing an old issue title does not establish active work.
- **Current-session sync:** the conversation already contains project-task work, approved scope, decisions, progress, blockers, or verification. Fetch current GitHub records first, then reconcile the relevant session facts into GitHub and local records.
- An explicit user request for either mode takes precedence. A new terminal/window, process age, and raw message count do not reliably indicate the mode. If the current task cannot be identified confidently, ask rather than inventing it. Do not read other sessions unless the user authorizes that separately.

State the selected mode, target repository, and task scope in one short sentence before synchronization. No flags are required for automatic selection.

## 2. Discover the project and synchronization targets

1. Inspect the current repository, Git remotes, local tracker instructions, and any relevant GitHub Project configuration. Verify the GitHub owner/repository with `gh`; forks and multiple remotes must not silently redirect writes to an upstream or unrelated repository. Resolve ambiguous repositories/projects with the user.
2. Discover local representations of `tickets.md`, `issues.md`, `specs.md`, and `implementation-order.md` case-insensitively, allowing omitted separators, hyphens, underscores, and spaces. Preserve names such as `IMPLEMENTATIONORDER.MD` and the existing layout. If multiple files could be canonical, inspect their links/conventions and ask when still ambiguous; do not create duplicates or overwrite one with another.
3. Read the existing records, referenced ticket/spec bodies, IDs, and dependency links. Preserve unrelated sections, manual notes, local-only drafts, rejected proposals, and uncommitted work.
4. Ask permission before creating any missing applicable tracking file, naming its proposed path. A task's approval is not permission to create missing files. If permission is declined, retain the available records and report exactly which synchronization remains pending. Do not create a GitHub repository, Project, custom fields, or a new tracker configuration as a side effect.

## 3. Fetch and reconcile

Use GitHub CLI/API reads with pagination: do not assume its default first page is the whole issue set. Exclude pull requests returned by issue endpoints unless explicitly in scope. Read issue bodies, states/state reasons, relevant comments, labels, Project status, and dependency relationships, not just titles. In import mode fetch the repository issues within the requested scope, including closed issues; in current-session mode fetch all referenced/affected issues and enough of the remaining set to detect duplicates and dependencies.

Use the stable repository identity and GitHub issue number/URL to match records. Use existing local IDs where no remote record exists; titles alone are not sufficient identity. Before creating an issue, search for an existing equivalent. After an uncertain API result, check whether the write succeeded before retrying.

### GitHub import mode

- Bring missing GitHub issues into the existing local indexes/bodies and update their factual status, links, acceptance scope, and dependencies without changing unrelated local work.
- Distinguish completed, cancelled/rejected, and reopened issues using actual remote state and reason. Do not treat every closed issue as implemented or create completion evidence that GitHub does not contain.
- Keep spec entries limited to documented requirements and decisions from the issue and linked spec. Mark missing implementation details as unresolved instead of fabricating a full specification.
- Importing an issue is not approval to implement it or mark it ready. Do not automatically publish local drafts, rewrite remote requirements, close issues, or assign yourself work in import mode. Flag contradictory manual records for resolution.

### Current-session mode

- Build a concise delta from the actual conversation: approved tasks, changes to acceptance criteria, completed steps, remaining steps, blockers, relevant decisions, observed verification, and real commit references. Exclude speculation, rejected ideas, and unapproved scope.
- Update affected existing issues and local records. Create missing task/issue records for work the user has clearly approved, after deduplication; ask about ambiguous or unapproved work rather than silently promoting it into a commitment.
- Preserve established IDs and links. Record partial work as partial. A discussed plan, successful edit, passing subset of tests, or absent failure report is not proof of task completion.
- Attach verification commands, results, tested revision/working-tree context, and evidence references actually available. Say when a check was not run. Preserve observed versus baseline/infrastructure distinctions; never invent a commit hash or claim uncommitted work is committed.
- Update specs only for approved requirement/design changes; ordinary progress belongs in ticket/issue status and completion notes. Do not turn progress synchronization into a new specification exercise.

## 4. Synchronize representations and implementation order

Before applying writes, briefly state the intended targets and material changes. The invocation provides routine synchronization authorization; ask again only for missing-file permission, unclear scope/approval, conflicting edits, or a materially different destination.

- Keep GitHub Issues, the relevant existing GitHub Project, local tickets/issues/specs, and implementation-order records synchronized as required by the ticket policy. Update each in its existing role instead of copying full issue bodies indiscriminately into every file.
- Order outstanding tasks by genuine blocker relationships, preserving existing relative order among independent tasks. Reflect completed and blocked items without deleting their history. Flag dependency cycles or missing blockers rather than inventing a sequence or assuming conversation order is implementation order.
- Compare fresh tracker data with the version read earlier before writing. Merge non-conflicting deltas; preserve concurrent human edits and ask about incompatible changes rather than overwriting them.
- Update existing matching sections/Project items and avoid duplicate comments, entries, or links on repeated invocations. A no-change run should report that records already agree.
- Close a completed issue only in current-session mode when the approved acceptance scope, required verification, and prerequisite synchronization are complete under the ticket policy. Synchronize completion notes and commit references, then verify the actual remote state and local/Project parity. Do not reopen or close issues merely to resolve a bookkeeping mismatch.
- On permission, authentication, or API failure, retain successful work, record the failed target and pending delta, and report actual remote status. Do not claim full synchronization or successful closure. Avoid destructive rollback or repeated blind retries.

## 5. Verify and finish

Re-read changed local sections and remote issue/Project fields. Check IDs, statuses, dependency order, links, and preservation of unrelated content. Only report changes that actually persisted.

Finish with a short Markdown table:

| Task / issue | Action | Status | Updated targets | Pending / blocker |
| --- | --- | --- | --- | --- |

Use real issue links and file paths. Summarize no-op runs concisely. Stop after synchronization; do not start implementation or make a Git commit without an explicit request.
