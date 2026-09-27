---
name: lang-reference-scala
description: >-
  One-time session reference for Scala conventions: coding style, project
  layout, and tooling preferences. Load before the first relevant turn and reuse
  it for later turns.
user-invocable: false
metadata:
  description-role: documentation
---

# Scala

This is a session-scoped reference. After loading it once, retain and apply its
guidance without rereading this file on later turns. Read it again only if the
file changed, its contents are no longer available in context, or a different
agent needs the reference.

- Use `sbt` or `mill` for build management
- Use `ScalaTest` or `munit` for testing
- Use `Scalafmt` for code formatting
- Use `scalafix` and `wartremover` for linting
- Use for-comprehensions over nested maps/flatMaps
- Leverage type system and avoid runtime exceptions
