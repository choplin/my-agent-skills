---
name: lang-reference-typescript
description: >-
  One-time session reference for TypeScript conventions: coding style, project
  layout, and tooling preferences. Load before the first relevant turn and reuse
  it for later turns.
user-invocable: false
metadata:
  description-role: documentation
---

# TypeScript

This is a session-scoped reference. After loading it once, retain and apply its
guidance without rereading this file on later turns. Read it again only if the
file changed, its contents are no longer available in context, or a different
agent needs the reference.

- Use `pnpm` as preferred package manager (over npm/yarn)
- Use `Bun` for CLI tool development
- Use `Vite` as bundler
- Use `Biome` for linting and formatting (over ESLint + Prettier)
- Configure strict TypeScript settings in `tsconfig.json`
- Prefer TypeScript over JavaScript
- **Do not reach for `any`** — it disables checking for every value that flows
  out of it, so one `any` silently un-types the code downstream. When a value
  genuinely arrives untyped (a JSON boundary, a third-party module with no
  types), use `unknown` and narrow it, which keeps the check at the boundary
  where it belongs.
- Prefer named exports over default exports
- Follow conventional project structure: `src/`, `tests/`, `dist/`
