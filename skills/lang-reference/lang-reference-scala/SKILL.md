---
name: lang-reference-scala
description: >-
  One-time session reference for Scala conventions: data modeling, coding
  style, project layout, and tooling preferences. Load before the first relevant
  turn and reuse it for later turns.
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

## Data modeling

- Make impossible states impossible (make illegal states unrepresentable). Model
  alternatives with enums or sealed traits (sum types), put coexisting data in
  case classes or enum case parameters (product types), and give each case
  exactly the data valid for that state.
- Do not model mutually exclusive states with Boolean flags or several `Option`
  fields whose valid combinations require runtime checks. Use `Option[A]` only
  when the presence or absence of one `A` is itself the complete, independent
  state being modeled—not as a substitute for a sum-type case and its payload.
- Preserve exhaustive pattern matching so adding a state exposes every decision
  point that must handle it.
