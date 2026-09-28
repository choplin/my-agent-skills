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

   A non-trivial brief must build one traceable model in this order:

   1. **User-facing change** — identify the affected user or consumer and show
      how they use the capability before and after the change. State the
      observable difference with a concrete interaction, input/output example,
      or scenario appropriate to the interface. For a compatibility-preserving
      internal change, state explicitly that usage and observable behavior do
      not change, then identify the user-relevant property that improves, such
      as latency, reliability, or future extensibility. Do not begin with the
      internal architecture.
   2. **Decision context** — identify the Issue, the observed prior behavior or
      limitation, the required outcome, and the acceptance-critical constraints.
      Add Project or parent context only when it explains the scope.
   3. **Change model** — express the causal argument as a compact numbered flow:
      problem or constraint -> design decision -> resulting behavior. Assign a
      short stable ID to each material decision or invariant. Prefer a table or
      compact structured list to prose so the reviewer can see which conclusion
      follows from which premise.
   4. **Architecture and runtime flow** — draw the relevant components, ownership
      boundaries, data or control flow, and important state transitions. Put the
      actual code anchors on the nodes and annotate the edges with the change-
      model IDs they realize. Use a small text or Mermaid diagram according to
      the rendering environment; show runtime relationships, not a directory
      tree. A diagram is required when understanding the change depends on the
      interaction of three or more components, stages, owners, or states.
   5. **Review matrix** — trace every user-facing scenario, acceptance-critical
      behavior, and material change-model ID to its implementation anchor,
      exercising evidence, and the concrete failure mode, trade-off, or question
      to scrutinize. A code anchor may be a file plus symbol, test name, or narrow
      line reference. Evidence names the exact behavior and important condition
      it does not cover. Use a table when several entries share these fields.
   6. **Decision boundary** — deviations from the Issue, intentionally deferred
      scope, unverified acceptance-critical behavior, and residual risks. State
      `None identified` only after accounting for each category; otherwise name
      the consequence and what evidence is missing.

   The same IDs must connect the user-facing scenario, causal argument,
   architecture diagram, and review matrix. The reviewer should be able to start
   from how the change is used and what the user observes, follow it through the
   responsible runtime path to the exact implementation, and then inspect the
   evidence and remaining risk without reconstructing those relationships from
   prose. Do not present independent topical summaries, disconnected file
   references, or a flat list of behavioral claims.

   A small, low-risk change may collapse this structure into a compact table or
   a few linked statements when no diagram would add information. Do not use the
   small-change exception merely because the diff is short; base it on the
   number of interacting concepts and review decisions.

   Do not substitute a list of passing suites, a file inventory, benchmark
   headline, or an agent's conclusion that a risk review found no findings. A
   performance result must identify the exercised path, comparison, and relevant
   measurement limitation. The availability of an independent reviewer is
   workflow metadata, not a product risk. Use code locations and verification
   details only to make the review path inspectable; omit pass counts, workspace
   metadata, lifecycle narration, and routine checks that do not change the
   decision.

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
