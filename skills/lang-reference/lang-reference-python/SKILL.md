---
name: lang-reference-python
description: >-
  One-time session reference for Python conventions: coding style, project
  layout, and tooling preferences. Load before the first relevant turn and reuse
  it for later turns.
user-invocable: false
metadata:
  description-role: documentation
---

# Python

This is a session-scoped reference. After loading it once, retain and apply its
guidance without rereading this file on later turns. Read it again only if the
file changed, its contents are no longer available in context, or a different
agent needs the reference.

- Use `uv` for package management and virtual environments
- Use `ruff` for linting and formatting
- Use `pytest` for testing
- Always use type hints with proper annotations
- Use `pyproject.toml` for project configuration
- Follow conventional project structure: `src/`, `tests/`, `docs/`
