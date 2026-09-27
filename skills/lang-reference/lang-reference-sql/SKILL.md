---
name: lang-reference-sql
description: >-
  One-time session reference for SQL conventions: structurally formatted,
  readable, explicit queries, including SQL extracted into an infrastructure
  layer. Load before the first relevant turn and reuse it for later turns.
user-invocable: false
metadata:
  description-role: documentation
---

# SQL

This is a session-scoped reference. After loading it once, retain and apply its
guidance without rereading this file on later turns. Read it again only if the
file changed, its contents are no longer available in context, or a different
agent needs the reference.

## Query style

- Format queries by structure: list selected columns and place `FROM`, each
  `JOIN`, `WHERE`, each `AND`/`OR` group, and `ORDER BY` on separate logical
  lines.
- Prefer an explicit column list when mapping a result into a row or record.
- Preserve the repository's established SQL dialect, formatter, naming, and
  parameter-binding conventions when they are more specific.
- Keep query text readable enough that joins, predicates, ordering, and selected
  columns can be reviewed independently.
