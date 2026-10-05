# Developer Documentation Model

Developer documentation under `docs/` supports people changing the repository.
Its main body builds a comprehensive mental model. `docs/design/` is narrower:
it holds mutable records of current design decisions whose rationale is worth
preserving, with one question per file. It is not product-user documentation, a
file catalog, an issue tracker, an implementation journal, or an immutable ADR
archive.

## Contents

- [The inclusion test](#the-inclusion-test)
- [Compose the top-level mental model](#compose-the-top-level-mental-model)
- [What to leave out](#what-to-leave-out)
- [Evidence and rationale](#evidence-and-rationale)
- [Documentation structure](#documentation-structure)
- [Placement test](#placement-test)
- [Maintenance contract](#maintenance-contract)
- [Completion criteria](#completion-criteria)

## The inclusion test

Include a claim only when the first three conditions and one layer-specific
condition hold:

1. **It changes understanding or action.** It helps a reader predict where a
   behavior belongs, identify ownership, trace an important path, or preserve a
   boundary or invariant during change.
2. **It is stable enough to maintain.** It describes a durable concept,
   responsibility, relationship, flow, or constraint rather than incidental
   implementation detail.
3. **It is established now.** Current code, configuration, tests, or explicit
   repository decisions support it as present behavior or accepted direction.
   A plausible inference or an agent-proposed design is not a shared fact.
4. **Its layer needs it.** Apply the matching test:
   - In the main body of `docs/`, reconstructing the claim from code would
     require joining evidence across modules or guessing at ownership, intent,
     or relationships.
   - In `design/`, the claim answers one explicit design question and preserves
     rationale needed to understand, protect, or reconsider the current answer.
     A contract or implementation detail without such a decision does not qualify.

Use the test at claim level. A useful section can still contain one line that
does not earn its maintenance cost.

## Compose the top-level mental model

The top level is a compressed explanation of an architectural unit: enough of
its purpose, shape, relationships, and governing constraints for a developer to
reason about it without reconstructing those connections from code. It is not a
coverage report or a fixed section template.

Choose the elements that make that mental model coherent for the documented
unit. Use the inclusion test for each claim, combine related elements under
natural headings, and omit an element when it adds no material understanding.
The following are reasoning lenses; they do not define a coverage checklist or
section taxonomy:

- **Purpose and design priorities** — state the unit's role and the qualities or
  trade-offs that actually shape it. Do not repeat product positioning from the
  README.
- **Core concepts** — define the small vocabulary needed to reason about the
  unit and connect it to code representations where the mapping is not obvious.
- **Components and ownership** — map the important components and the decisions,
  state, capabilities, or side effects each owns. Explain a boundary's reason
  when it still constrains change.
- **Boundaries, dependencies, and invariants** — explain allowed dependency
  directions, prohibited coupling, data ownership, side-effect boundaries, and
  rules that must remain true.
- **Representative flows** — trace only the end-to-end behavior needed to make
  the architecture legible, from an external entry through state transitions
  and side effects to observable output or failure.

Other relationships may carry the mental model for a particular unit: data
lifecycle, external integrations, runtime topology, security and trust,
concurrency and failure semantics, or generated-code boundaries. A change map
earns inclusion only when a recurring change crosses several owners or has
non-obvious extension points and constraints that the rest of the explanation
does not already reveal.

## What to leave out

- exhaustive directory, file, class, endpoint, or schema inventories;
- API details already owned by generated reference or source-level docs;
- tentative hypotheses, unresolved discussion, and session narration;
- open work, milestones, migration progress, and implementation gaps;
- a chronological record of decisions, discarded answers, or implementation
  steps that no longer explain the current system;
- low-level call graphs or diagrams whose upkeep follows code churn;
- claims copied from stale docs without checking the implementation.

## Evidence and rationale

Prefer direct evidence in current code, configuration, and tests for
implemented behavior. Treat existing documentation and accepted decisions as
evidence of established direction. If implementation and established
architecture differ, document the architecture without annotating the gap;
track the work to close it outside canonical documentation. If neither behavior
nor direction can be established, do not invent one.

Attach current rationale to the choice it explains. For example:

> The application layer depends on ports rather than adapters so CLI and HTTP
> entry points share the same use cases.

The first half is a boundary; the second makes the boundary predictable. Keep
the rationale only while that reason remains true and relevant. When preserving
that rationale is necessary for future judgment, keep the current answer and
rationale in one canonical design-decision document. Rewrite it when the answer
or rationale changes; do not retain the superseded state in the document.

Use stable anchors such as `internal/orders`, `OrderRepository`, or a manifest
name. Avoid line coordinates, commit-pinned links, and lists of every participant
in a pattern. The documentation must remain useful across ordinary refactors.

## Documentation structure

Use the repository's existing developer-documentation structure when it has
clear equivalents for these responsibilities. Otherwise use:

```text
docs/
├── README.md
├── architecture.md
├── <unit>.md
└── design/
    └── <question>.md
```

### `docs/README.md`: organization policy

Define who `docs/` is for, what each layer owns, and how to choose placement.
Do not list or summarize individual documents. Adding or removing a document
must not require editing this file.

### Top level: the mental model

Use `docs/architecture.md` as the entry point. Let every other top-level
document cover one coherent architectural unit, such as a component, module,
or subsystem, and make it reachable by following links from the entry point.

A top-level document states the unit's shape, relationships, governing
principles, background, and goals at the depth needed to hold its mental model.
It is deliberately not exhaustive. It describes the architecture the
repository is built toward when that direction is established. Do not annotate
it with temporary implementation gaps; track those as work. Do not use it to
defend the chosen shape against rejected alternatives. Preserve that rationale
in `docs/design/` only when it meets the design-decision placement test.

Order the selected material by explanatory dependency. Usually orient the
reader to purpose and priorities before introducing the concepts and ownership
needed to understand any boundaries or flows. This is a reading direction, not
a required section sequence.

### `docs/design/`: mutable design-decision records

Treat each file as a mutable ADR for one explicit question about the current
design. A file belongs here only when the question could reasonably have been
answered another way and preserving the rationale will help a future developer
protect or reconsider the answer. State the question, current answer, rationale,
and only the alternatives or consequences still needed to understand that
judgment.

Use exactly one question per file. If a proposed document explains an area,
feature, component, workflow, or collection of related decisions, it belongs in
the main body of `docs/` or must be split into independently useful decision
questions. If the question cannot be stated in one sentence, do not place the
document in `docs/design/`.

Rewrite the file in place when the answer or rationale changes. Do not append a
decision chronology, superseded rationale, implementation diary, migration
record, or session narrative. Git already retains file history.

Procedures, edge cases, canonical forms, and worked examples do not qualify a
document for `docs/design/`. Include them elsewhere in `docs/` only when they
materially improve the comprehensive understanding or mental model being built;
otherwise leave implementation-local detail in code or its existing reference
home.

Do not introduce immutable ADRs or a decision log by default. When a repository
already requires either, follow that convention without turning
`docs/design/` into a chronology.

### Existing decision logs: a scannable decision history

When a repository already maintains `decision-log.md`, `decision-logs.md`, or an
equivalent, treat it as the record portion of an ADR and make the history of
design decisions scannable. Each entry may contain the date, a stable identifier
or question, a concise statement of the decision, and a link to the mutable
design-decision document that owns the full current answer and rationale. Keep
the statement short enough that the log remains an index rather than a second
source of design detail.

Design decisions are the only events the log owns. Do not use it for work
performed, files changed, investigation notes, implementation steps,
verification output, migration progress, status updates, or session narration.
Put unfinished and completed execution context in the work tracker, and put
durable explanations in their canonical developer documentation or
implementation-local home.

### Single source of truth

Give every settled claim exactly one canonical home. A top-level document may
summarize a decision at the depth needed for the mental model and link to
`design/` for the current answer and rationale. The design-decision document
owns that judgment and does not become a broader explanation of the area.

## Placement test

Put a passage at the top level when a reader needs it to hold the shape of an
architectural unit in mind. Put it in `design/` only when it answers one explicit
design question and its rationale must remain available for future judgment. A
broad explanation stays in the main body of `docs/` even when it contains design
detail. In an existing decision log, record the decision event and, when useful
for scanning the history, its concise outcome; link to its current owner for
detail. Put an implementation gap, migration step, or work record in the work
tracker.

Diagrams are optional. Use one when it makes a relationship, ownership model,
or multi-step flow materially easier to understand than prose. Keep its source
with the documentation and verify it whenever the described structure changes.

## Maintenance contract

The documentation describes established architecture and current design rules.
Therefore:

- treat an update as a consistency-preserving change to the canonical
  documentation set, not as an additive patch;
- follow an affected subject through architectural summaries, design-decision
  records, terminology, and cross-references, then reconcile every place whose
  meaning, placement, or currentness changed;
- change a documented claim in the same changeset as the decision that
  invalidates it;
- rewrite or remove superseded material rather than retaining before/after
  narration;
- merge duplicate explanations into one canonical location and link to it;
- preserve useful local detail in code comments or reference docs when it does
  not materially improve the comprehensive mental model;
- keep implementation-gap narration in the tracker rather than canonical
  architecture documents;
- periodically compare the documents with implementation and accepted
  decisions so accidental drift is visible.

Git already records document history; a maintained `last updated` date does not
prove freshness and is not required.

## Completion criteria

The documentation set is sufficient when a developer unfamiliar with the
implementation can:

- identify the documentation purposes and place a new passage without consulting
  an inventory of current files;
- reach every top-level architectural-unit overview from the architecture entry
  point;
- verify that each top-level unit document contains one coherent, sufficiently
  comprehensive mental model without becoming a work record;
- verify that each design document answers exactly one explicit question,
  records the current answer and rationale, and contains no superseded history;
- verify that an existing decision log is a scannable history of decisions and
  contains no non-decision execution narration;
- verify that implementation gaps and tentative proposals remain in the work
  tracker and that each settled claim has one canonical home;
- form a coherent mental model of each documented unit from the elements that
  materially explain its purpose, shape, relationships, and constraints;
- locate the current answer and rationale for each documented design question;
- distinguish current design judgment, comprehensive explanation, and
  implementation work.

More pages, components, and diagrams do not improve the documentation unless
they close one of these comprehension gaps.
