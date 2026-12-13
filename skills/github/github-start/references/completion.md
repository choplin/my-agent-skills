# GitHub Issue completion

The GitHub Issue and target branch supply completion evidence. The local octa
journal retains review state and the evidence needed to resume.

1. For a repository change, verify acceptance and run repository checks.
   Apply the review preparation and feedback steps in the octa-base
   implementation completion procedure, with the GitHub Issue as the
   requirement and the local journal as the review record. Generate and inspect
   the local diff explanation for the prospective commit and request explicit
   approval, unless the user explicitly skipped review. Record approval against
   the reviewed scope. If that scope materially changes, refresh verification
   and approval before committing.
2. Commit through `git-helpers-commit`. Respect a commit-only limit. Follow the
   repository's PR and integration conventions and applicable authorization.
   Reuse an existing PR for the branch. Describe the change and its verification
   in the PR using public-facing context. If the authorized integration should
   close the Issue on merge, use GitHub's closing reference where the target
   branch supports it. Keep review or integration waits resumable in the
   journal and release the local lease on pause.
3. Verify integration on the intended target using merged PR evidence or
   target-branch history/tree. Opening a PR, pushing, and committing are
   intermediate outcomes. If review, CI, permissions, or an integration
   decision blocks completion, record the exact gate locally and preserve the
   workspace.
4. After verified integration, or explicit user acceptance of a deliverable
   outside the repository, re-read the GitHub Issue. If already closed, verify
   the outcome independently of its state. If still open, close it as completed
   only when the user has authorized closure. Use the state change alone.
5. Record the GitHub outcome, target and PR or commit where applicable, and
   acceptance evidence or gaps locally. Close the journal and release its
   lease after confirming GitHub closure. If closure remains pending, retain
   enough context to resume from that step without repeating integration.
   After completion apply the safe artifact and worktree cleanup rules in
   octa-base, preserving anything with unresolved work.
