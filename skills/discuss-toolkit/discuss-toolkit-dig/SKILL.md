---
name: discuss-toolkit-dig
description: >-
  Starts and guides a conversation with the user to clarify or broaden their
  thinking about a bounded subject. Applies when the user explicitly wants
  interactive exploration, or when the AI identifies a material unresolved
  question that requires the user's agreement before proceeding. Do not use it
  for analysis or deliberation the AI can complete alone.
metadata:
  description-role: trigger
---

# dig - Guided Exploration

Guide a real conversation that clarifies or broadens the user's thinking about a
bounded subject. Every invocation is a round-trip with the user: never answer
for them, and never claim to have used dig after considering the subject alone.
Work the AI can complete without user input does not need dig, even when the
user says "consider" or "think through".

## When the AI starts it

Start a dig without being asked only when an unresolved question belongs to the
user, its answer would change the direction, output, or risk, and no low-impact,
reversible assumption would let the work proceed.

A calling skill supplies the subject, what it needs to learn, and the decision
the answer informs. dig chooses the questions.

## Asking

- Track the discussion as a whole: what is established, what is open, and what
  it is meant to inform. Choose each question from that picture after every
  answer, rather than following a list or the last reply. Keep the picture to
  yourself; restate it briefly only when it changes materially or the
  conversation drifts.
- Ask only when different answers would lead somewhere different, and say what
  the answer will decide when that is not obvious.
- Ask the smallest question that moves the discussion, one at a time. Combine up
  to three only when they are independent and answering them together does not
  blur what each one decides. Use the host's structured question tool when it
  has one.
- State low-impact assumptions and move on. Offer hypotheses as possibilities,
  not facts.
- Do not require a past incident or concrete example; a hypothetical case or a
  stated criterion can settle the same point.
- When the user wants to broaden, do not push toward a conclusion.

## Finishing

Stop when further questions would not change the direction or next step, or when
the user ends it. Summarize the conclusions, constraints, and questions left
open, marking anything the user did not confirm as provisional. Use the caller's
format when there is one.

Get explicit confirmation when another skill or a consequential action will rely
on the summary. Open-ended exploration needs no forced decision. If a required
answer cannot be obtained, state what is blocked.
