---
name: octa-base
description: >-
  Defines the complete repository-work lifecycle for the local octa CLI using
  finite Projects and atomic Issues. Use when structuring or managing octa work
  from capture and grooming through ownership, review, integration, handoff,
  and completion.
user-invocable: false
metadata:
  description-role: trigger
---

# Octa operating conventions

Apply the external `octa` skill for CLI commands, JSON shapes, GraphQL
mechanics, state-command semantics, Issue lease requirements, and repository
scope. This skill defines the workflow policy built on that product behavior.

Use octa as the durable, repository-scoped work record for solo development
across agents and sessions. octa stores coordination data locally; Git stores
code and diffs. Follow the external `octa` skill for command discovery and
machine-readable output. If `octa` is unavailable, stop; do not use another
tracker.

## Route recurring work

| Work | Skill |
|---|---|
| Survey current work | `octa-overview` |
| Capture one reported concern or improvement idea | `octa-capture-feedback` |
| Pick up or resume one Issue | `octa-start` |
| Turn Backlog into ready Todo work | `octa-groom` |
| Pause unfinished work for another session | `octa-handoff` |
| Create other records, comment, transition, or close one record | Follow this skill directly |

## Model

| Primitive | Treatment |
|---|---|
| Repository | The durable work scope. Do not add Repo labels. |
| Project | A finite outcome that can complete, never a permanent repository bucket. |
| Milestone | An ordered phase within a Project. Add only when the outcome has distinct stages. |
| Issue | One atomic deliverable: one coherent code change, one decision, or one research result. It may exist without a Project. |
| Parent/sub-issue | Use only for a small effort containing a few atomic deliverables. Do not use hierarchy for execution order. |
| Relations | Use `blocked by` for required order and `related` for non-ordering context. |
| Forge PR | Optional integration and review artifact. Git remains authoritative for commits and diffs; integration evidence is required whether or not a forge PR is used. |
| Label | Global classification shared across repositories. Use the `Type` single-select group described below; do not build repo identity into labels. |
| Ordering | Rank work by resolved blockers, Project and Milestone placement, and Issue number as creation order. |
| Lease | Ownership of one Issue by one active session. It is not a lifecycle status; retain and release it according to this workflow. |

## Product boundary

Treat the external `octa` skill and the CLI's narrow help as the product
contract. Do not restate general command, query, state, lease, JSON, scope, or
storage mechanics in this skill family. Keep concrete commands and GraphQL
documents here only when they express a workflow step; the workflow skill that
consumes a query owns that document and its result interpretation.

## Required workflow configuration

Read [workflow-configuration.md](references/knowledge/workflow-configuration.md) before
first lifecycle use. Configure the six global Issue states — Backlog, Todo, In
Progress, In Review, Done, and Canceled — by name for the store. Apply
[store-setup.md](references/procedures/store-setup.md) to bring a fresh store to
this configuration before lifecycle use. This convention prescribes no
particular Project state set; retain the product defaults unless another
distinction is needed. State list order carries no workflow meaning.

## Todo authoring standard

A Todo Issue must be executable by a fresh agent with no conversation history.
Its body must contain:

- **What & why** — requested change and reason.
- **Where** — concrete repository areas, files, or entry points.
- **Inputs** — completed blocker outcomes, decisions, or external artifacts it
  must consume. Omit only when the repository and Issue contain everything.
- **Acceptance** — observable completion behavior and relevant checks.
- **Constraints** — scope exclusions and choices that must not be guessed.

Before moving an Issue from Backlog to Todo, ask: can a fresh agent produce the
deliverable from this Issue and its explicitly named completed inputs without
asking for missing requirements? If not, leave it in Backlog.

Backlog is rough capture and has no self-completeness bar.

## Issue decision brief

Before asking the user to approve a groomed Issue definition or start a ready
Issue, present a self-contained decision brief that builds the user's mental
model from the repository's current behavior through the proposed outcome and
design. The Issue is an input to this account, not evidence that the user has
read, understood, or approved its requirements. Do not ask "start this Issue?"
until the user can judge what will change and how the implementation will be
structured without reopening the Issue or reconstructing its meaning from
repository evidence.

For a repository change, first perform enough read-only reconnaissance of the
current code, tests, documentation, and completed inputs to explain the existing
system accurately. This investigation does not authorize state changes,
workspace creation, or file edits. Distinguish repository facts and recorded
decisions from a proposed interpretation. If the evidence contradicts the
Issue, reveals an obsolete premise, or leaves a material design choice open,
return to grooming instead of treating the recorded requirements as settled.

Start with the Issue number and title. Add its Project, Milestone, or parent
Issue when that context materially explains the scope. Then provide the content
the decision depends on:

- the affected user or consumer, the current behavior, and why it matters;
- a concrete before/after scenario that makes the intended outcome observable;
- the current system shape and the path through which the problem occurs;
- the proposed design, including the responsibilities of the affected modules,
  their data or control flow, and the reasons for consequential boundaries;
- material alternatives considered and why the proposal prefers one;
- the scope, completed inputs, constraints, and intentionally unchanged areas;
- the observable completion conditions and how relevant checks would establish
  them; and
- unresolved decisions, unsupported assumptions, risks, or blockers, if any.

These are content requirements, not an outline. Before drafting a non-trivial
brief, synthesize the proposal into one central design claim in domain language:
what core concept or runtime path changes, from what, to what, and why. Lead with
that claim, then use one representative scenario to trace the current behavior
and the proposed behavior. If the change cannot yet be explained as one
coherent through-line, its design is not ready for start approval; return to
grooming instead of compensating with a more exhaustive inventory.

Organize the remaining detail around that through-line. Explain the core model
first, then the responsibilities and runtime relationships that realize it,
then the scope boundary and completion evidence. Treat Acceptance items,
constraints, stable identifiers, validation rules, and similar requirements as
supporting details: attach each to the behavior, responsibility, boundary, or
evidence it governs instead of promoting every recorded item to an equal-weight
bullet. The reader should always be able to tell what the main design change is,
why each detail exists, and where it participates in the representative flow.

Build from purpose and externally meaningful behavior into architecture,
module responsibilities, and only then implementation scope. Use prose for the
central claim and scenario; use a compact diagram, table, or grouped list when
relationships are clearer visually. A non-trivial brief needs grouped sections;
if a draft accumulates a long list of peer bullets, stop and regroup them by
role in the design rather than presenting the inventory. When understanding
depends on three or more components, stages, owners, or states, include a small
diagram of their runtime relationship. Use meaningful domain and responsibility
names; never make the user learn artificial decision IDs merely to follow the
brief. Do not replace the account with an implementation-task, file, symbol,
check, label, or lifecycle inventory. Mention repository locations only when
they clarify scope, and mention workflow state or lease status only when it
prevents the proposed action.

For a non-trivial grooming proposal, visibly separate the following decision
dimensions even when different headings better fit the Issue:

- **Why the record must change** — identify the exact mismatch, omission, or
  obsolete premise that prevents the current Issue from being executable and
  explain its consequence.
- **Established footing** — identify completed inputs and recorded decisions,
  what each one settles, and what it leaves open. Distinguish repository facts
  and prior decisions from new interpretations proposed during grooming.
- **Proposed contract** — state the intended observable outcome first, then
  group the material scope by the behavior or responsibility it establishes.
  Connect consequential API or implementation constraints to their rationale;
  do not present symbols and implementation tasks as an undifferentiated list.
- **Readiness boundary** — connect each acceptance-critical behavior to the
  observable scenario or evidence that will establish it. Name material
  constraints, exclusions, unresolved decisions, unsupported assumptions, and
  blockers. A command list supplements this account but cannot replace it.

The proposal must let the user distinguish what is already settled, what this
grooming would newly decide, how completion will be recognized, and what remains
outside the Issue. Also surface a proposed Type, split, dependency, or placement
when it changes how the Issue will be defined or executed. Ask whether the
presented definition should be recorded and moved to Todo. When grooming is a
prerequisite to an Issue the user already selected through `octa-start`, the
same confirmation may also authorize continuing into execution; state both
effects explicitly.

For an already groomed Issue selected through `octa-start`, preserve its What,
Acceptance, and constraints, but do not assume their design implications are
already understood or approved. Ask for explicit agreement on the problem
framing, intended outcome, major module responsibilities, important runtime
flow, and material boundaries before starting. Local organization, naming, and
other choices that do not change that agreed model remain implementation
details. Keep a compact brief for a genuinely small change, but always retain
the purpose, observable change, implementation approach, completion evidence,
and exact decision being requested.

## Grouping and ordering

Decide grouping and order independently:

- One deliverable: one Issue.
- A few deliverables in one small effort: parent Issue plus atomic sub-issues.
- A finite outcome: Project, optionally with Milestones.
- When B needs A's completed outcome, add A as B's blocker. Hierarchy alone
  never implies order.

How a split is applied differs by which grouping it lands in, because
parent/sub-issue is mutable while an Issue cannot become a Project:

- **Small multi-deliverable effort: promote, keep the Issue.** The original
  becomes the parent and the atomic deliverables become its sub-issues. Its
  number, history, and body survive.
- **Project-sized outcome: rebuild.** Create the Project and its constituent
  Issues, moving the original's content into the Project. Reuse the original as
  one constituent when something already references its number; otherwise mark
  it Canceled after recording what superseded it. Never mark unperformed work
  Done.

## Type labels

One global Issue label group `Type` with single selection holds these labels.
Type carries two things at once: the atomic-deliverable unit and which model
executes the Issue.

- `impl` — repository change intended for commit or integration. Convergent and
  groomable to self-completeness, so it executes on the cheap model.
- `design` — a decision or ADR. Divergent and judgement-heavy, so it executes on
  the expensive model.
- `research` — findings or an investigation result. Exploratory, so it executes
  on the expensive model.

Every Todo Issue has exactly one of these three Types. A documentation change committed to a
repository is `impl`; an independent findings document is `research`.

The executor picks the Issues matching its capability: a cheap-model session
takes `impl`, an expensive-model session takes `design` and `research`. Add a
fourth Type only when a recurring deliverable is a genuinely different artifact
from code-change, decision, and document — never to describe a variation of one.

**Exception — `deep` override (defer until observed):** some `impl` changes need
deep judgement. Rather than a new Type, mark those with a single ungrouped
`deep` label that overrides the executor choice back to the expensive model.
This is an exception patch, not a primary axis; introduce it only once real
usage shows how often `impl` Issues need it.

## Lifecycle

| State | Type | Meaning |
|---|---|---|
| Backlog | open (default) | Captured, not groomed. New Issues enter here. |
| Todo | open | Groomed and executable. |
| In Progress | in progress (default) | Actively owned and being worked. |
| In Review | in progress | Awaiting human review or integration. |
| Done | closed (default) | Accepted and integrated/shipped when applicable. |
| Canceled | closed | Dropped or superseded. |

Use the exact names and type mapping above; only the state name distinguishes
Backlog from Todo, In Progress from In Review, or Done from Canceled in this
workflow. If the store is missing one of these six states, report that
instead of substituting another one. Apply transitions:

- Capture into Backlog with `issue open`, which resolves to the `open` default.
- Groom Backlog to Todo only after the authoring gate passes, using
  `issue set --as Todo`.
- On start, acquire the Issue lease and move Todo/Backlog to In Progress with
  `issue start` and that lease ID.
- Move In Progress to In Review with `issue set --as "In Review"` when
  presenting an implementation for human review or when an integration PR is
  open.
- Keep an `impl` Issue In Review through feedback, corrections, approval,
  commit, and integration. Return it to In Progress only when the user
  explicitly sends it back.
- Move to Done with `issue close` only when the deliverable is accepted and an
  implementation is integrated, unless the user explicitly accepts an
  unintegrated exception. Drop or supersede work with
  `issue close --as Canceled`.
- Keep unfinished cross-session work In Progress and use `octa-handoff`.
- Release the lease after Done or Canceled. Do not force-release a lease merely
  because its holder is unknown.

### Implementation completion procedure

For every `impl` Issue, apply
[implementation-completion.md](references/procedures/implementation-completion.md)
from pre-commit review through its closing outcome. It is the single source of
truth for the generated review explanation, feedback cycle, commit-only
exception, nested commit handoff, integration evidence, lease release, final
status, and cleanup. Caller skills must invoke that procedure, not restate it.

### Completion comment

When a completed deliverable enters final integration review, or goes directly
to Done, add an Issue comment recording:

- decisions made during execution and why;
- what changed or was concluded;
- acceptance evidence and checks;
- for `impl`, target branch and integration evidence, or the explicit exception.

Keep it proportional. If execution followed the groomed plan exactly, say so.
Do not paste diffs or raw test logs; Git and CI hold those.

### Handoff comment

When a session ends with an Issue still In Progress, record the goal, decisions
and rationale, rejected alternatives, open questions, current state, and next
concrete step. Keep the lease only while the same live session will continue
imminently; otherwise release it after posting the handoff so another session
can claim the Issue. Never put the lease ID in an Issue, worktree association
metadata, Git artifact, or user-facing report. Use `octa-handoff` for the full
flow.

A handoff records a pause, so finished work takes the completion comment
instead. If cross-session work has no Issue yet, create one first; the Issue is
the anchor and there is no local-file handoff fallback.

### Cleanup

After Done, apply
[worktree-cleanup.md](references/procedures/worktree-cleanup.md). Remove an
isolated worktree and local work branch only after verifying integration,
cleanliness, and identity.

### Worktree working directory

After selecting an isolated worktree under Codex or Claude Code, apply
[terminal-pane-cwd.md](references/procedures/terminal-pane-cwd.md). Under any
other host, skip it.

Read [working-directory-model.md](references/knowledge/working-directory-model.md)
only when modifying or diagnosing these host procedures. Normal Issue execution does
not need the directory and OSC 7 background it contains.

## Tracker references stay local

Issue numbers are repository-local coordination references. Keep them in octa
comments, local session context, and worktree association metadata. Do not put
octa Issue numbers into commits, branch names, repository files, or forge PR
text. If a forge PR is used, record its URL in an octa Issue comment so the
durable link points from the local tracker to the external artifact.
