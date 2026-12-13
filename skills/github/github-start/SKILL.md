---
name: github-start
description: >-
  Starts or resumes one GitHub Issue, agrees the implementation boundary,
  recovers its worktree and local octa checkpoints, and carries the work
  through review and verified integration. Use a GitHub Issue URL or number,
  or list candidates from the current repository.
metadata:
  description-role: documentation
---

# Start or resume a GitHub Issue

Use the GitHub Issue as the work unit and requirements source. Refer to it by
GitHub repository and number in candidate lists, decisions, and handoffs. Use
octa as a local journal for design, progress, review state, and ownership. All
starts and resumes go through this skill.

## Select and confirm

Resolve an explicit Issue URL first. Resolve a bare number or a candidate list
against the current repository's configured GitHub remote. Ask if multiple
targets remain plausible. Prefer the GitHub connector when it exposes the
required operation, with an authenticated `gh` CLI as fallback. Use full
GitHub pagination for candidate lists and linked PRs. Verify the local
checkout corresponds to the Issue repository before preparing a worktree.

Read [the local journal procedure](references/local-journal.md). With no Issue
specified, list open Issues. Present Issues with unfinished local work first,
including review continuations, then other open Issues. Show GitHub numbers,
titles, and known blockers. Let the user choose. Resume an explicitly selected
closed Issue only to reconcile completion or recover unpublished work.

Read the selected Issue, relevant discussion, blocking relations, linked PRs,
and existing local evidence. In addition to linked PRs, look up the PR for the
recovered branch where known. Surface another contributor's active work before
claiming the local journal. If an unresolved blocker or missing acceptance
prevents execution, stop and explain what needs resolution.

For a new start, inspect the relevant repository paths read-only. Apply the
Issue decision brief from `octa-base` using the GitHub Issue as input. Obtain
approval for the proposed implementation boundary before claiming the journal
or workspace. On resume, compare current GitHub requirements with the approved
local checkpoint and check Git status, diffs, commits, and PR status. Summarize
what is done, current, and next. Seek renewed approval only for material changes
to requirements or the approved boundary.

## Prepare and execute

Claim or recover the local journal using its procedure. For repository changes,
resolve a worktree provider through `workflow-adapter-worktree-resolve` and look
for an exact association matching the canonical GitHub Issue URL. Reuse a
unique match. With several candidates, ask. If none matches, inspect the
current branch, Git history, journal, and PR before creating a replacement.
Use `workflow-adapter-worktree-create` from the normal target branch and a
descriptive branch name. If no provider is available, report the workspace
choice and use the current checkout only when it can safely isolate the change.
Use the octa-base terminal-pane procedure where applicable.

For a groomed repository change, invoke `orchestration-toolkit-execute` with
the fully read GitHub Issue and blockers, prepared workspace, local octa Issue
as the checkpoint destination, retained lease, and
[the GitHub completion procedure](references/completion.md). Resume from the
latest checkpoint or continue at the outstanding review or integration gate.
For a trivial change, execute directly and use the same completion procedure.
For research or design delivered outside the repository, record the result
locally, deliver it to the user, and require acceptance before completion.

Keep design decisions, progress, and handoff details in the local journal.
Use GitHub Issue reads throughout. Issue comments, assignments, and labels
require a separate explicit request. Keep octa identifiers and private
journal contents out of GitHub and Git artifacts.
