# Implementation review and completion procedure

Read and apply this procedure from before committing an `impl` Issue until it
reaches Done or a genuine external, permission, safety, or materially ambiguous
integration gate stops progress. Retain the Issue's live lease ID throughout;
pass it to every protected Issue mutation.

## Pre-commit human review

1. Finish the implementation and run the relevant checks without committing.
2. Present a concise, self-contained review brief that enables the user to
   inspect the implementation and then decide whether it satisfies the Issue
   and is safe to approve. Re-read the Issue and the actual diff before writing
   it; implementation-time recollection and a prior agent review are not
   sufficient evidence.

   A non-trivial brief must visibly separate:

   - **Decision context** — the Issue number and title, the original problem,
     and the acceptance-critical behavior. Add Project or parent context only
     when it explains the scope.
   - **Review map** — a small set of material review areas. For each area,
     connect the behavior or invariant at stake to the implementation mechanism,
     give the most useful code anchor, identify the evidence that exercises it,
     and state the concrete failure mode, trade-off, or question the reviewer
     should scrutinize. A code anchor may be a file plus symbol, test name, or
     narrow line reference; do not make the reviewer hunt through a directory.
   - **Decision boundary** — deviations from the Issue, intentionally deferred
     scope, unverified acceptance-critical behavior, and residual risks. State
     `None identified` only after accounting for each category; otherwise name
     the consequence and what evidence is missing.

   The relationships above are required even when different headings better fit
   the change. A small, low-risk change may express them in a few sentences. A
   larger change needs grouped sections; do not flatten it into one bullet list
   of behavioral claims.

   Evidence must be decision-specific. Explain which acceptance behavior each
   cited test or check establishes and any important condition it does not
   cover. Do not substitute a list of passing suites, a file inventory, or an
   agent's conclusion that a risk review found no findings. The availability of
   an independent reviewer is workflow metadata, not a product risk. Use code
   locations and verification details only to make the review path inspectable;
   omit pass counts, workspace metadata, lifecycle narration, and routine checks
   that do not change the decision.

   Finish with the specific implementation approval requested. Approval
   authorizes the established commit and integration workflow unless the user
   explicitly limits it.
3. Move the Issue to In Review with `issue set --as "In Review"` and the lease,
   then wait for explicit approval before invoking `git-helpers-commit`. Silence is not
   approval, and requesting implementation earlier is not approval of the
   resulting change.
4. Keep the Issue in review while addressing feedback. If feedback materially
   changes the prospective commit, implement the correction, rerun relevant
   checks, and present the result again without changing status. Return it to
   working only when the user explicitly sends it back.
5. Once approved, keep the Issue in review, stage exactly the reviewed Issue
   scope, and invoke `git-helpers-commit` as a nested operation. After it
   returns, automatically continue through the established integration path,
   verify the target branch, post or finish the completion comment, close the
   Issue to Done with `issue close`, release the lease normally, and apply
   `worktree-cleanup.md`. Select the integration path from repository
   conventions and existing Git and forge PR artifacts; do not stop
   merely to offer it as a next action. Continue until Done or a genuine
   external, permission, safety, or materially ambiguous integration gate
   blocks progress, then return that exact outcome to the caller.
6. Stop after the commit only when the user explicitly limits the request to
   **commit only** (for example, "commit only", "do not merge", or "stop after
   committing"). A plain approval or ordinary "commit" request is not that
   limitation, even in a later user turn; it authorizes resuming this workflow
   after `git-helpers-commit`. If explicitly limited, verify the commit, keep
   the Issue in review, and report that integration and completion remain.
7. Skip the review gate only when the user explicitly asks to commit this work
   without review.

## Commit and integration evidence

1. Resolve target branch and work branch.
2. Verify all Issue-related work is committed and no related staged, unstaged,
   or untracked content remains. A failed cleanliness check leaves an approved
   Issue in review, or an explicitly unreviewed Issue in working.
3. Determine status from evidence:
   - approved work branch only, no integration PR → review;
   - review explicitly skipped and work branch not integrated → working;
   - open PR against target → review;
   - merged PR, verified cherry-pick/merge, equivalent target-tree result, or
     direct commit on target → Done;
   - intentionally unintegrated deliverable → Done only after explicit user
     acceptance recorded in the completion comment.
4. Do not infer integration from cleanliness, a pushed branch, approval, or
   commit existence alone. Verify forge metadata or target branch history/tree.
5. Record target branch and evidence in the Issue completion comment. Keep octa
   numbers out of Git artifacts.

## Stops before Done and lease release

When the procedure stops before Done because of an explicit commit-only limit
or a genuine gate, keep the lifecycle state required above. Keep the lease only
while this same live session will continue imminently. Otherwise release it
normally so a later session can explicitly resume the review or integration
work with a fresh lease. Never put the lease ID in the completion comment,
handoff note, worktree association metadata, repository file, commit, or
user-facing report.
