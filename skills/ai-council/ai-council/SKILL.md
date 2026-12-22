---
name: ai-council
description: >-
  Puts one question to Claude, Codex, and Gemini in a single blind pass and
  reports their opinions side by side. The one-shot member of the ai-council
  group: each panelist answers independently, without seeing the others.
metadata:
  description-role: documentation
---

# AI Council

Put one question to three model families, blind, and report where they agree
and differ.

## Panel

Seat Claude, Codex, and Gemini (through `agy`) unless the user names a
different panel. Each runs as its own CLI process, so none of them has seen this
conversation, including Claude when Claude is the host.

Use each CLI's default model. Pass a model only when the user names one for this
run; do not choose one yourself.

If a panelist cannot answer, say which seat is empty and ask whether to proceed.
Never quietly shrink the panel: how many families agreed is part of the result.

## Calls

Run the three from the repository root, concurrently, with the same brief:

```bash
claude -p --no-session-persistence --tools "Read,Grep,Glob" --output-format json "<brief>"
codex exec -s read-only "<brief>"
agy --no-server --sandbox --disable-slash-commands --mode plan --output-format json -p "<brief>"
```

- **Claude** answers in `.result`; the model it used is the key of
  `.modelUsage`.
- **Codex**: apply `ai-council-codex-cli`. The header it prints before the
  answer names the model.
- **Gemini** answers in `.response`. The output does not name the model, so
  report it as the `agy` default unless the user chose one.

These calls need network access and each CLI's own sign-in. Where the host
sandboxes commands, run them outside the sandbox. They read the files the brief
names and send them to Anthropic, OpenAI, and Google: confirm with the user
before naming a path that may hold credentials, keys, or customer data.

Verified with `claude` 2.1.353, `codex-cli` 0.179.0, and `agy` 1.6.1. For
anything else, ask each CLI's `--help`.

## Brief

Write one self-contained brief: the specific target with file paths, the
decision to be made, and the aspects to weigh. Ask for a position with its
reasoning, the file and line behind each observation, at least one trade-off or
alternative, and anything the panelist could not judge. Tell panelists to read
and analyze only, never to modify files. Do not mention what another panelist
said or is expected to say.

## Report

Present, in this order:

1. the question;
2. each panelist's opinion, labeled with vendor and model;
3. points of agreement, and disagreements with each side's reasoning;
4. your recommendation, citing the opinions it rests on and what remains
   unresolved.

Never merge panelists' words, attribute one panelist's view to another, or
force a consensus.
