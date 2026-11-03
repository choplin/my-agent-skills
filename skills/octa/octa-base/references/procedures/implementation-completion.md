# Implementation review and completion procedure

Read and apply this procedure from before committing an `impl` Issue until it
reaches Done or a genuine external, permission, safety, or materially ambiguous
integration gate stops progress. Retain the Issue's live lease ID throughout;
pass it to every protected Issue mutation.

## Pre-commit human review

1. Finish the implementation and run the relevant checks without committing.
2. If the user explicitly asked to commit without review, skip to step 8.
   Otherwise require the external `diff-explainer` skill and verify that it can
   be loaded before preparing review material. If it is unavailable, stop with
   the Issue's current lifecycle state unchanged and report that exact
   prerequisite; do not replace the missing explanation with an ad-hoc reduced
   brief.
3. Re-read the complete Issue and comments, the approved start-design
   checkpoint, the actual diff, relevant surrounding code and documentation,
   and the verification results. Implementation-time recollection and a prior
   agent review are not sufficient evidence. Delegate generation to
   `diff-explainer` with:

   - **Diff:** the complete uncommitted Issue scope against its target branch;
   - **Context material:** the Issue record, approved start-design checkpoint,
     later approved design changes, implementation decisions and reasons,
     relevant check results, and repository documentation;
   - **Output path:** a dedicated temporary directory outside the repository,
     such as `${TMPDIR:-/tmp}/octa-review-<repo>-<number>/index.html`, so the
     review artifact cannot enter the prospective commit.

   Retain the exact dedicated directory path in live session context for final
   cleanup. Do not reconstruct it later from a pattern or record it on the
   Issue.

   In addition to `diff-explainer`'s own contract, require the generated page to
   stand alone: the reviewer must not need the Issue, the start brief, or earlier
   conversation to understand it. It must reconstruct only the background
   needed for review, then move from purpose and observable before/after
   behavior through the system-level mental model, module responsibilities and
   runtime flow, into the consequential implementation. Connect design choices
   to code anchors and behavioral evidence with meaningful domain names and
   scenarios, not reviewer-visible artificial IDs. Identify what deserves close
   inspection, why it can fail, what the tests establish, what they do not
   establish, deviations from the approved design or Issue, deferred scope, and
   residual risks. A diagram is required when three or more interacting
   components, stages, owners, or states are needed to understand the change.

   A small change may produce a compact page, but it must still explain the
   purpose, observable change, implementation approach, evidence, and concrete
   review decision. Do not substitute a passing-suite list, file inventory,
   benchmark headline, or an agent's conclusion that another review found no
   issues. A performance result must identify the exercised path, comparison,
   and measurement limitation.
4. Inspect the generated artifact against the actual diff before presenting it.
   Correct and regenerate it when it omits Issue scope, misstates behavior,
   depends on the start brief, hides an acceptance gap, or gives the reviewer no
   concrete decision path.
5. Present a concise review handoff containing:

   - a link to the generated explanation;
   - the Issue and exact prospective change being approved;
   - the small set of deviations, unverified acceptance behavior, residual
     risks, or human-judgment questions that most affect approval; and
   - the specific implementation approval requested.

   Do not paste a second version of the explanation into the conversation. The
   generated page is the review brief; the handoff orients the reviewer to the
   decision. Approval authorizes the established commit and integration
   workflow unless the user explicitly limits it.
6. Move the Issue to In Review with `issue set --as "In Review"` and the lease,
   then wait for explicit approval before invoking `git-helpers-commit`. Silence
   is not approval, and requesting implementation earlier is not approval of the
   resulting change.
7. Keep the Issue in review while addressing feedback. If feedback materially
   changes the prospective commit, implement the correction, rerun relevant
   checks, regenerate and re-check the explanation, and present the updated
   handoff without changing status. Return it to working only when the user
   explicitly sends it back.
8. Once approved, keep the Issue in review; when review was explicitly skipped,
   keep it In Progress. Stage exactly the Issue scope and invoke
   `git-helpers-commit` as a nested operation. After it returns, automatically
   continue through the established integration path, verify the target branch,
   post or finish the completion comment, close the Issue to Done with
   `issue close`, release the lease normally, remove the generated review
   artifact as specified below, and apply `worktree-cleanup.md`. Select the
   integration path from repository conventions and existing Git and forge PR
   artifacts; do not stop merely to offer it as a next action. Continue until
   Done or a genuine external, permission, safety, or materially ambiguous
   integration gate blocks progress, then return that exact outcome to the
   caller.
9. Stop after the commit only when the user explicitly limits the request to
   **commit only** (for example, "commit only", "do not merge", or "stop after
   committing"). A plain approval or ordinary "commit" request is not that
   limitation, even in a later user turn; it authorizes resuming this workflow
   after `git-helpers-commit`. If explicitly limited, verify the commit, keep
   the Issue In Review after an approved review or In Progress when review was
   explicitly skipped, and report that integration and completion remain.
10. Skip the review gate only when the user explicitly asks to commit this work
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

## Generated review artifact cleanup

After the Issue reaches Done, delete the generated `diff-explainer` page and
any companion assets by removing only the exact dedicated temporary directory
retained when the artifact was created. Before deletion, verify that the path is
outside the repository and is the dedicated directory for this Issue's review;
never derive the target from a glob, repository root, or broad temporary
directory. Do not delete it on a commit-only outcome or any stop before Done,
because the explanation may still be needed when the workflow resumes. If
cleanup fails, keep the Issue Done and report the leftover path and failure.

## Stops before Done and lease release

When the procedure stops before Done because of an explicit commit-only limit
or a genuine gate, keep the lifecycle state required above. Keep the lease only
while this same live session will continue imminently. Otherwise release it
normally so a later session can explicitly resume the review or integration
work with a fresh lease. Never put the lease ID in the completion comment,
handoff note, worktree association metadata, repository file, commit, or
user-facing report.
