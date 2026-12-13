---
name: octa-start
description: >-
  Runs the execution phase for one selected octa Issue in the current Git
  repository: establishes the implementation design with the user, claims the
  work, prepares or recovers its workspace, reconstructs prior progress, and
  carries it through generated review and completion.
metadata:
  description-role: documentation
---

# Start or resume octa work

Apply `octa-base` throughout. The octa Issue and its comments are the durable
work record; Git is implementation reality.

## Flow

### 1. List candidates

Confirm the configured states with `octa config issue state list --json` —
report any of the six that is missing rather than substituting another one —
then fetch Issue candidate context in one read:

```graphql
query StartCandidates($offset: Int!) {
  issues(
    filter: { stateType: ["open", "in progress"] }
    offset: $offset
    limit: 100
  ) {
    number
    title
    body
    state
    stateType
    updatedAt
    leased
    project { id name }
    labels { name }
    blockedBy { number state stateType }
  }
}
```

Run the document with `octa query --variables '{"offset": 0}'` and inspect the
response `errors`. Append that page's `data.issues` to one candidate list. When
the page contains exactly 100 Issues, add 100 to `offset` and run the same
document again; when it contains fewer than 100, stop. Thus 100 and 200 total
records require final empty reads at offsets 100 and 200, while 101 and 201
stop after the one-record pages at offsets 100 and 200. Merge all pages before
excluding, ordering, selecting, or reporting any Issue.

Exclude local GitHub work journals whose first body line is
`GitHub Issue: <canonical URL>`. Use `github-start` for these journals, including
when one is selected explicitly. Exclude In Review Issues, then present two
sections across every Project and No Project:

1. **In flight** — In Progress Issues first, most recently updated first. These
   are resume candidates.
2. **Open** — Todo above Backlog, each ordered by Issue number, oldest first.
   octa records no priority; unblocked work and Milestone placement are the
   only ranking signals, so surface them rather than inventing an order.

Exclude In Review Issues: they await a response or integration rather than a
new execution session. If the user explicitly identifies an In Review Issue
to continue feedback, commit, or integration work, accept it as a completion
continuation rather than presenting it as a normal candidate; acquire or
recover its lease through step 3 and resume the implementation completion
procedure.

Show `#number`, title, state, Type, and Project. Type is the matching
`impl`, `design`, or `research` label; show an Issue as untyped rather than
inferring from its title. Let the user choose; do not require a Project
selection first.

### 2. Confirm the selected Issue

Read `octa issue show <number> --json`. If it is a GitHub work journal, use
`github-start` with the recorded URL. For a repository change, inspect the
current code, tests, documentation, and completed inputs read-only before asking
to start. Before changing state, lock, workspace, or files, apply `octa-base`'s
Issue decision brief so the user can understand the problem from first
principles, judge the proposed module responsibilities and runtime flow, and
decide whether that design should govern implementation. The brief is an
implementation-boundary agreement, not a file-by-file task plan or a restatement
of the Issue fields. For a non-trivial change, make the central design change
and a representative before/after flow apparent before introducing its
supporting requirements.

For a Backlog selection, apply the `octa-base` self-completeness gate. Groom it
in place before execution or route to `octa-groom`, using the same Issue
decision brief for the proposal. The confirmation may cover both recording the
presented definition and continuing into execution when both effects are stated
explicitly. Never treat rough capture as an implementation specification.

If any blocker outside the `closed` type remains, report it and do not start.

### 3. Claim ownership

Inspect the selected Issue's `leased` boolean before acquiring its lease:

- false: acquire a new lease and retain its ID in the live session;
- true and this live session already retains the matching lease ID: resume;
- true without the lease ID retained by this live session: stop and report
  contention. Do not force-release it.

For an unleased Issue, capture the one-time lease ID:

    LEASE=$(octa issue lock <number>)

If acquisition races and fails, re-read the Issue and report that it is now
leased. On a new start, move the Issue to In Progress with
`octa issue start <number> --lease "$LEASE"`. A resume already in that state
needs no transition.

After a new start, record the approved problem framing, outcome, major
responsibilities, runtime flow, and scope boundary in a proportional Issue
comment. This is the durable design checkpoint used to detect later divergence
and to inform the completion review; do not copy routine explanation or the
lease ID into it. On resume, reuse the newest approved design checkpoint and
later approved changes rather than posting a duplicate.

Never put the lease ID in an Issue comment, worktree association metadata,
repository file, commit, or user-facing report.

### 4. Prepare or recover the workspace

Choose autonomously from the deliverable:

- `impl` or another repository change: use an isolated worktree when the
  installed `workflow-adapter-worktree-resolve` can resolve a provider; otherwise use
  the current workspace and say so. Do not improvise one with a bare
  `git worktree add`: it bypasses the provider's association metadata, and the
  current-workspace path already handles that case.
- design/research without repository changes: use the current workspace.

When a new isolated worktree is needed, create it from the repository's normal
target branch through `workflow-adapter-worktree-create`, using a descriptive
branch name with no octa number. Pass the local reference as opaque worktree
association metadata, for example:

```text
octa:<repo>#<number> <title>
```

The association metadata identifies the Issue only; it must not contain the
lease ID.

On resume, use `workflow-adapter-worktree-list` to list exact association-metadata
matches before creating anything. If exactly one matches, use it. With several,
ask. With none, inspect current branch, status, commits, Issue comments, and any
linked forge PR; recover plausible existing work before creating a replacement
workspace.

After selecting or recovering an isolated worktree, and only under Codex or
Claude Code, apply `octa-base`'s `references/procedures/terminal-pane-cwd.md` before
reading, editing, or running commands for the Issue. Retain the safe return
directory only in live session context for later cleanup. Under any other host,
skip this procedure.

### 5. Reconstruct a resume

Before touching files, read:

- the newest Handoff note, then earlier Issue comments;
- Git status, commits against the target branch, staged/unstaged changes;
- linked forge PRs recorded in Issue comments, when present;
- the in-flight execution artifact left by whichever mode was running:
  - `orchestration-toolkit-execute` — its run record, kept as checkpoint
    comments on this Issue; there is no local file;
  - `exec-plan` — a plan file under `.agents/exec-plans/`;
  - host-native `/goal` — active goal state, when the host exposes it to this
    session; there is no repository artifact to search;
  - none of these — the work ran in-session with no execution skill.

Also confirm that the current live session still retains the lease ID. If the
Issue is leased but the ID is unavailable, stop instead of guessing or
force-releasing it.

Report what is done, in progress, and next. Do not re-derive the Issue from
scratch or contradict recorded decisions.

### 6. Execute

Preserve the Issue's What, Acceptance, constraints, and approved design
boundary; decide local implementation details without rewriting requirements.
If repository evidence discovered during implementation requires a material
change to the approved module responsibilities, public interface, persisted
state, security or ownership boundary, or main runtime flow, stop before making
that change. Present the updated mental model, reason, consequences, and revised
completion evidence, then continue only after explicit approval and record the
decision on the Issue. Naming, local function structure, and other choices that
leave the approved model intact do not need another gate. Keep durable
checkpoints as Issue comments when the run crosses meaningful boundaries or
must pause.

**Starting.** The Issue is the work unit, so the destination follows from what
it asks for. Do not run a mode questionnaire:

| The selected Issue | Hand off to |
|---|---|
| Entails repository changes toward a commit (normally `impl`) | `orchestration-toolkit-execute` |
| Produces a deliverable that lives outside the repository — analysis, research, or a decision recorded on the Issue | Ordinary in-session work; record the deliverable on the Issue |
| Is a trivial, self-evident change | Implement it directly; for a repository change, satisfy `octa-base`'s implementation completion gate before closing it |

Route by where the deliverable lands, not by the Type label. A `design` or
`research` Issue whose deliverable is repository content is a repository change:
take the first row.

State the choice in one line and proceed. If dependencies on sibling Issues
surface while working, that is the signal to stop and route the Project-sized
dependency graph back to grooming/planning instead of widening this run.

**Resuming.** The execution mode has usually already been chosen — continue it
rather than re-picking one. Route by the artifact found at step 5:

| Artifact found at step 5 | Hand off to |
|---|---|
| Checkpoint comments from `orchestration-toolkit-execute` | `orchestration-toolkit-execute` (continue the existing run record; do not open a new one) |
| Plan file under `.agents/exec-plans/` | `exec-plan` (drive the existing plan; do not write a new one) |
| Active host-native `/goal` | Continue the existing goal through the host |
| None | Apply the Starting table above, but frame the remaining work from step 5 as the task, not the whole Issue |

For an `impl` change, implement and verify without committing, pass the selected
Issue's full record, retained lease, and prepared workspace into the execution
flow, then read and apply `octa-base`'s
`references/procedures/implementation-completion.md` from pre-commit review through its
closing outcome. That procedure owns the generated review explanation, status
transitions, feedback cycle, commit handoff, integration, completion comment,
lease release, and cleanup; do not reproduce those branches here.
Use the retained lease for every operation the `octa` product skill marks as
protected. When the procedure returns Done, continue with step 8. Otherwise
report the exact unresolved gate or explicit commit-only outcome it returned.

This lane covers only design/research whose deliverable stays outside the
repository. Such work records its result and acceptance evidence in the Issue.
Close it to Done with `octa issue close <number> --lease "$LEASE"` after the
user accepts the recorded result, then release the lease normally. Silence is
not acceptance. When the work turned out to change repository content, it is an
`impl` change: apply `implementation-completion.md` instead of closing here.

### 7. Finish or pause

For design/research completion, post the required completion comment, close to
Done with the lease, release it normally, and apply the safe worktree cleanup
procedure when relevant. `impl` completion is already owned by the centralized
procedure in step 6.

If the session ends before review with unfinished work, use `octa-handoff`,
keep the Issue In Progress, and release the lease when another session should
be able to resume. A review or integration stop remains In Review and follows
the centralized procedure's lease-release rule; it is not an In Progress
handoff.

### 8. Show what follows

After Done, show the containing Project tally when present. Suggest related
Todo/Backlog Issues in this order:

1. newly unblocked Issues;
2. same Milestone;
3. explicit related or parent/sub-issues;
4. other unblocked Todo work in the repository, oldest first.

Let the user choose or stop. If they choose, loop back to confirmation before
claiming the next Issue.
