---
name: lang-reference-java
description: >-
  One-time session reference for Java conventions: coding style, project layout,
  and tooling preferences. Load before the first relevant turn and reuse it for
  later turns.
user-invocable: false
metadata:
  description-role: documentation
---

# Java

This is a session-scoped reference. After loading it once, retain and apply its
guidance without rereading this file on later turns. Read it again only if the
file changed, its contents are no longer available in context, or a different
agent needs the reference.

- Use `Gradle` for build management
- Use `JUnit 5` for testing
- Use `Spotless` for code formatting with Google Java Format compatible rules
- Follow Google Java Style Guide
- Use proper package structure: `com.company.project`
- Prefer modern Java features (records, switch expressions, etc.)
- Use `var` for local variable type inference when appropriate
