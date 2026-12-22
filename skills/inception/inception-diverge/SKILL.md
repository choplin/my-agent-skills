---
name: inception-diverge
description: >-
  The divergence phase of an inception session: widens the space of ideas,
  options, and perspectives before judging any of them, capturing everything
  as idea and question nodes.
allowed-tools: Read, Write, Edit, AskUserQuestion, Bash
user-invocable: false
metadata:
  description-role: documentation
---

# Inception — Diverge (発散)

> Assumes `inception-base` is loaded (graph model, CLI, dig rule). Phase map: `inception-base/references/contracts/phases.md`.

**Stance: widen. Generate ideas, options, and perspectives without judging them
yet.** The usual failure is converging after a question or two, before the user
has seen options they had not considered.

## How to run it

- Capture every possibility as an `Idea` node and every open point as a
  `Question` node under the relevant parent. Settle nothing here and leave
  `nextMove` unset; structuring assigns it.
- Ask for the user's own ideas first. Then offer adjacent options for them to
  react to, a few at a time and including unreasonable ones, and build variants
  on what they voice. If they start critiquing, remind them that judgment
  belongs to the deepen phase.
- When the user stalls, draw out their thinking via `discuss-toolkit-dig`
  (subject: "other angles on this central question").

Bring in perspectives the conversation has missed. Useful angles include affected
stakeholders, different time horizons, removing or tightening constraints, prior
art in other fields, SCAMPER on the leading idea, and what would guarantee
failure. Choose the ones that suit the topic; the user sets the pace.

## Exit

When new angles stop producing new options, name any major angle left unexplored
and propose moving to **Structure** (`inception-structure`). The user approves
the transition.
