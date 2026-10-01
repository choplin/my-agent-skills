# lang-reference

Per-language conventions for this codebase: style, project layout, and tooling
preferences. One skill per language, with no shared base and no interaction
between them.

## Skills

| Skill | Description |
|-------|-------------|
| `lang-reference-go` | Error handling patterns, project layout, tooling, idiom |
| `lang-reference-java` | Data modeling, coding style, project layout, tooling |
| `lang-reference-python` | Coding style, project layout, tooling |
| `lang-reference-rust` | Data modeling, ownership and error handling, unsafe code, testing, Cargo tooling, workspace layout |
| `lang-reference-scala` | Data modeling, coding style, project layout, tooling |
| `lang-reference-sql` | Structurally formatted, readable, explicit queries |
| `lang-reference-typescript` | Data modeling, coding style, project layout, tooling |

None of these appear in the `/` menu. Load the matching reference once, before
the first turn in an agent session that writes or reviews code in that language,
and retain its guidance for later turns. Read it again only when the file
changes, its contents are no longer available in context, or a different agent
needs the reference.

## Installation

Install these skills through the repository's `skills add` workflow documented
in the root README.
