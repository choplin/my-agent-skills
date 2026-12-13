# Local octa journal

Apply the installed `octa` product skill for repository scope, commands, and
lease semantics. Confirm the local store is the intended one before copying
Issue context into it. If the store is unavailable, report the blocker.

Resolve the GitHub Issue's canonical URL through GitHub. In the corresponding
local repository, read `octa issue list --all --json` and match the exact first
line of the body, `GitHub Issue: <canonical URL>`. Include closed journals so a
retry can find prior completion. If the URL changed after a repository rename
or Issue transfer, verify the old URL resolves to the same GitHub Issue before
recovering that journal. Stop for disambiguation when several records match.

After design approval, create a journal only if no match exists. Use the GitHub
title and the canonical URL as its first body line. Re-read before creating and
verify uniqueness afterward. Creation and lease acquisition are separate Octa
operations. If concurrent creation produces duplicates, stop for reconciliation
before preparing a workspace or making external changes.

If the journal is closed, verify the recorded outcome against GitHub before
returning completion. If GitHub reopened the Issue and the user approves new
work, reuse the journal and reopen it under lease before moving it to working.

Acquire a lease with `octa issue lock <number>`, retaining the returned ID
only in the live session. Reuse a lease only when this session already has its
ID. If the record is leased by another session, or acquisition loses a race,
stop. Move a newly claimed record to the configured in-progress state with
`octa issue start <number> --lease <id>`. Use explicit review and done states
where configured. Keep review evidence in the journal even if the store has
no dedicated review state.

On approval, record the design boundary, requirements used for approval, and
target branch in a local comment. On pause, record the current phase, approved
decisions, open questions, branch and PR if known, and next action. Keep the
journal in its current phase and release the lease with
`octa issue unlock <number> --lease <id>` when this session will no longer
continue imminently. For completion, record evidence before closing the journal
and release the lease. If a protected operation fails, read back the journal
before retrying. Keep both the lease ID and the journal number out of public
artifacts.
