---
name: repository-context-codebase
description: >-
  Establishes, refreshes, or reviews repository-owned developer documentation,
  including architecture docs and mutable design-decision records. Use whenever
  a request creates, changes, reviews, organizes, or discusses files under the
  repository's docs/ directory; when developer-documentation architecture or
  placement is at issue; or when repository-local instructions do not define
  where durable developer context belongs.
---

# Maintain codebase developer documentation

Create or maintain developer documentation that gives readers a coherent mental
model and preserves the rationale for current design decisions that need it.
Keep those purposes distinct and give each settled claim one canonical home.

Apply `repository-context-base`, then read
[references/developer-documentation-model.md](references/developer-documentation-model.md)
in full. Repository-local rules and existing canonical documentation take
precedence over the default shape here. If the base skill is unavailable, stop
before changing or judging the canonical developer documentation.

At the start of repository work, inspect repository-local instructions for an
established developer-documentation policy. When none exists, apply this skill
even if the immediate request is not phrased as a documentation task. Applying
it does not require creating a document; it governs whether durable explanation
is warranted and, if so, where it belongs.

## Establish the operation

Infer the operation from the request:

- **Create** — no canonical developer-documentation set exists and the work
  produces durable developer context worth sharing; establish the smallest
  useful entry path and its governing policy.
- **Refresh** — compare existing documents with the implementation and settled
  design direction, then correct drift without rewriting material that remains
  useful.
- **Review** — report inaccuracies and comprehension gaps without changing files
  unless the user also asks for revision.

Treat the current worktree, including in-scope uncommitted changes, as the
implementation under examination unless the user names another snapshot. This
does not authorize unrelated dirty changes to redefine the documentation;
distinguish them and keep them out of scope. A documented target architecture
must be established repository direction, not an agent's proposal. Use
`codebase-explainer` instead when the requested deliverable is a standalone,
snapshot-specific explanation of one question. Use `codebase-structure` when
the task is to design or implement a target structure rather than document the
one the repository has already established.

## Inspect before authoring

Read repository instructions and inventory the existing README, developer docs,
architecture documents, design-decision records, ADRs, decision logs, manifests,
module boundaries, generated-code markers, entry points, configuration, and
representative tests. Load an
installed `lang-reference-<language>` skill only when a material architectural
claim depends on language semantics or language-specific repository conventions.

Start broad and shallow. Identify the smallest set of components and flows that
reveals:

- the system purpose and structural priorities;
- the core vocabulary and its code representations;
- owners of decisions, state, capabilities, and side effects;
- allowed dependency directions and binding invariants;
- representative end-to-end behavior;
- the starting points and constraints for recurring classes of change.

Then inspect definitions, construction or registration, important call sites,
configuration, and tests together before assigning responsibility. Do not read
every file or infer architecture from the directory tree alone.

## Build an evidence map

Separate:

- **observed implementation** — supported directly by current code,
  configuration, or tests;
- **established direction** — stated by canonical repository documentation or
  accepted decisions, whether already implemented or still tracked as work;
- **unknown** — plausible rationale or ownership that the evidence does not
  establish.

Resolve material unknowns through further repository evidence or leave them out.
Never present an inference as established direction. Attach rationale only when
it still explains a binding choice, constraint, or trade-off.

## Select the canonical shape

Apply the reference's documentation structure and placement test. Extend the
repository's existing equivalents; when none exist, use the reference's default
shape. Use its claim-level inclusion test and mental-model lenses to select
content, not to manufacture headings. Prefer stable repository-relative paths
and symbols over line numbers, commit-pinned links, or exhaustive file lists.

## Author or review

For **Create**, write the smallest documentation set that meets the
comprehension criteria and makes the purposes unambiguous. For **Refresh**, apply
the reference's maintenance contract across the canonical documentation set.
Follow the changed subject through related documents and leave the set as one
coherent current state; an accurate addition alone is not a complete refresh.

For **Review**, return prioritized findings. For each one, state the unsupported
or missing claim, current repository evidence, its effect on developer
understanding or safe change, and the smallest correction. Do not turn style
preferences into architecture findings.

When a relationship, ownership model, or multi-step flow is materially harder
to understand in prose, establish what the visual must communicate, its
evidence, and its document placement. Then read
[references/visual-production-routing.md](references/visual-production-routing.md)
to select a production path; load production skills only after selecting that
path.

If the main README needs a substantial content or reader-journey revision, apply
`repository-context-readme`. A small, factual link to the canonical developer
documentation entry point does not require rewriting the README workflow.

## Verify and deliver

Before completing a write:

1. re-check each architectural claim against implementation or explicit,
   established repository direction;
2. confirm source anchors, document links, and diagram paths resolve;
3. apply every completion criterion in the reference to the finished
   documentation set;
4. read the entry path once from the perspective of a developer building an
   accurate mental model of the system.

Report the canonical entry-point path, the operation performed, the principal
placement decisions, evidence examined, and any material area that could not be
verified. When this skill was applied only because the repository lacked a
documentation policy and no document was warranted, say so briefly. Do not
claim the documentation covers the entire repository when the investigation was
scoped.
