# octa

Skills for running repository work through the local octa CLI.

| Skill | Description |
|---|---|
| `octa-base` | Operating model, setup, authoring standard, lifecycle, review, and completion policy |
| `octa-overview` | Read-only snapshot of active Projects and Project-unassigned work |
| `octa-capture-feedback` | Capture one reported concern or improvement idea as a Backlog Issue |
| `octa-start` | Agree the design for one Issue, claim or recover its work, and carry it through generated review and completion |
| `octa-groom` | Turn one Project's Backlog into self-complete Todo work |
| `octa-handoff` | Record resumable context on unfinished In Progress work |

Install the whole group because the workflow skills depend on `octa-base`.
Also install the `octa` product skill shipped by Octa; it owns CLI commands,
JSON, GraphQL, state, lease, scope, and storage behavior. The `octa` executable
is a separate runtime dependency. Implementation review also requires the
external `diff-explainer` skill from the `explainer-studio` repository; Octa
passes it the Issue, approved design, diff, and verification context to generate
the pre-commit review artifact. This group owns only the workflow policy and the
concrete queries used by its workflows.
