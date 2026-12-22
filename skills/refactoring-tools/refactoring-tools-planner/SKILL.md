---
name: refactoring-tools-planner
description: >-
  Analyzes a repository and produces an evidence-based, implementation-ready
  refactor-instructions.md without touching production code: a technical-debt
  map and a safe phased plan with repository-specific validation, bounded
  changes, and explicit stop-and-ask gates.
metadata:
  description-role: documentation
---

# Refactoring Tools Planner

Inspect a repository and write a refactoring plan that a fresh implementation
agent can execute without this skill or the conversation. Do not perform the
refactor: the plan is the only file to change.

Write it in English to `.agents/refactoring-tools/refactor-instructions.md`
unless the user names another language or path. Open it by stating that it is
the complete execution contract, and give the intended invocation:

```text
/goal .agents/refactoring-tools/refactor-instructions.md に書かれたことを完遂しろ
```

`/goal` enforces nothing by itself, so the document must spell out every
constraint.

During analysis, run only cheap, safe checks. Leave expensive, destructive, or
credentialed commands to the plan, with their prerequisites. Do not use network
research unless the task requires it.

## Scope

Use the scope the user named. For a whole repository, survey it broadly, then
select a few high-value slices and state what was not inspected.

Include a finding only when evidence shows that the structure impedes a concrete
change or creates a concrete risk. Age, size, and style are not evidence. Keep
features, bug fixes, migrations, dependency upgrades, and public-contract changes
out of the refactor; record a high-risk redesign as a proposal only.

Ask the user before finalizing when the repository cannot settle a question that
changes scope, preserved behavior, or a one-way decision. For lesser
uncertainties, leave the dependent change out and record the condition under
which the implementation agent must stop and ask.

## What the plan contains

- **Objective** — the structural outcome and how completion is observed.
- **Behavior to preserve** — the specific contracts at risk, with their evidence
  and how to verify each one.
- **Findings** — the problem, evidence by path and symbol, consequence, and
  whether to implement, characterize with tests first, or only propose.
- **Phases** — small, reversible steps in dependency order. Each names its
  scope, the findings it resolves, its verification, and its exit condition. Add
  characterization tests before moving behavior that lacks coverage.
- **Commands** — exact repository commands, with the result observed during
  analysis or `not run` and the reason.
- **Stop conditions and exclusions** — specific triggers and tempting adjacent
  work, not "ask if unsure".

Distinguish observed facts from inference throughout. Leave local coding choices
to the implementation agent.

Tell that agent to check `git status` and preserve unrelated changes, record the
baseline before editing, verify after every phase, stop on an unexplained
regression, and report any validation it skipped.

## Return

Report the path, the selected scope and phases, proposal-only items, and the
checks actually run. If a question is blocking, ask it instead of presenting the
plan as final.
