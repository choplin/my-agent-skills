# ai-council

Skills for putting a question to several AI systems at once and reading their
answers against each other, so a decision rests on more than one model's blind
spots.

## Skills

| Skill | Description |
|-------|-------------|
| `ai-council` | Poll Claude, Codex, and Gemini on one question, blind, and report them side by side |
| `adversarial-panel` | Multi-round adversarial mutual review: panelists critique each other and the facilitator adjudicates |
| `codex-cli` | The calls and constraints that apply when an agent drives Codex as a panelist |

`ai-council` is the one-shot form: every panelist answers independently and
never sees another's answer, which is what makes agreement between them mean
something. `adversarial-panel` is the contested form: panelists read each
other's answers and attack them across rounds. Reach for it when the question is
high-stakes enough that a single blind pass would leave the disagreement
unexamined.

`codex-cli` is applied by the two above when Codex is seated. It is not invoked
on its own.

## Who sits on the panel

`ai-council` seats Claude, Codex, and Gemini by default, one per model family,
and runs each as its own CLI process so that none has seen the conversation.
Name a different panel when you want one.

No model is written into the skills. Each CLI runs its default model, so the
panel follows whatever you have configured, and the report states the model each
panelist used where the CLI reveals it.

## Prerequisites

The three CLIs, each signed in with its own account:

- `claude` (Claude Code)
- `codex` (OpenAI Codex CLI)
- `agy` (Gemini)

**Host command sandbox.** The panelists need network access, and Codex reaches
for the macOS SystemConfiguration API, which some agent hosts block by default —
the call then fails before it reaches the network
([sandbox-runtime#30](https://github.com/anthropic-experimental/sandbox-runtime/issues/30)).
If your host sandboxes commands, the panelist calls need an exemption. The
`codex-cli` skill carries the detail an agent needs at call time.

## Safety

**The panel reads; it never writes.** Claude is given only read tools, Codex
runs `codex exec` under `-s read-only`, and Gemini runs in `agy`'s plan mode.
(`codex review` takes no sandbox flag — it is a review path, not an agent loop.)
A panelist that edits files has exceeded its mandate, and the skills say so
explicitly.

**Answers stay attributed.** Each opinion is labeled with the model family and
vendor that produced it. Two panelists' words are never merged, and the host
model's answer is never presented as a vendor's.

**Named files leave the machine.** Each CLI reads the paths it is given and
sends them, with the prompt, to its vendor. Before pointing a panelist at
anything that may hold credentials, keys, or customer data, confirm with the
user.

## Installation

Install these skills through the repository's `skills add` workflow documented
in the root README.
