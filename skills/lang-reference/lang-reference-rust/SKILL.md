---
name: lang-reference-rust
description: >-
  One-time session reference for Rust conventions: data modeling, ownership and
  error handling, unsafe code, testing, Cargo tooling, and workspace layout.
  Load before the first relevant turn and reuse it for later turns.
user-invocable: false
metadata:
  description-role: documentation
---

# Rust

This is a session-scoped reference. After loading it once, retain and apply its
guidance without rereading this file on later turns. Read it again only if the
file changed, its contents are no longer available in context, or a different
agent needs the reference.

## Crate boundaries

- Start with one package and organize it with modules. Do not create a workspace
  member merely because a module is large or represents a distinct concept.
- Keep library and binary targets in the same package when they share one
  dependency and release boundary.
- Split out a crate only when it needs independent publication or reuse, a
  different crate type or target, deliberate dependency or feature isolation,
  or a stable API boundary that must be enforced across packages.
- Before adding a workspace member, state which boundary requires a crate and
  why a module cannot enforce it. Account for the added manifests, dependency
  wiring, feature coordination, and CI surface.

## Defaults

- Use Rust 2024 for new projects unless compatibility requirements demand an
  older edition. Respect the repository's edition and MSRV in existing projects.
- Declare a supported MSRV with `rust-version` and check dependency compatibility
  against it.
- Run `cargo clippy --all-targets --all-features -- -D warnings` when all
  features can be enabled together; otherwise check each supported feature
  combination instead.
- Do not add `clone()`, allocation, `Box`, `Rc`, or `Arc` merely to silence
  ownership errors. Decide the intended ownership and sharing model first.
- Prefer enums and exhaustive matching for closed state spaces. Avoid Boolean
  parameters when named states make the call clearer.
- Avoid `unwrap`, `expect`, `panic!`, `todo!`, and unchecked indexing in
  recoverable production paths. Permit them in tests or proven invariants when
  the reason is local and evident.
- Do not discard errors with empty matches, `let _ =`, or unconditional fallback
  values unless ignoring the failure is explicitly part of the behavior.
- Keep each `unsafe` block minimal, document the safety invariants, and expose a
  safe API only after validating those invariants at its boundary.
- Do not hold a blocking lock guard across `.await`. Minimize other guards and
  mutable borrows that remain live across suspension points.
- Avoid unbounded task, thread, channel, or buffer growth.

## Data modeling

- Make impossible states impossible (make illegal states unrepresentable). Model
  alternatives as enum variants (sum types), keep data that must coexist in
  structs or variant payloads (product types), and combine the two so each
  variant contains exactly the data valid for that state.
- Do not represent mutually exclusive states with a struct of Boolean flags or
  several `Option` fields whose valid combinations require runtime checks.
  Use `Option<T>` only when the presence or absence of one `T` is itself the
  complete, independent state being modeled—not as a substitute for an enum
  variant and its required payload.
- Keep exhaustive matching intact so adding a state forces every affected
  decision point to handle it.

## Tests

- Keep module-scoped unit tests beside the implementation in
  `#[cfg(test)] mod tests`. Test the module's behavior rather than private
  helpers in isolation.
- Keep unit tests inline by default. If a test module must be split into another
  file, give it an explicit source-related name: declare
  `#[cfg(test)] #[path = "foo_tests.rs"] mod tests;` in `src/foo.rs` and place
  the tests in `src/foo_tests.rs`. Retain access through `super`.
- Put tests in the top-level `tests/` directory only when they exercise the
  package through its public API or verify behavior across module boundaries.
  Remember that each integration test file is compiled as a separate crate.
- Do not mirror the `src/` tree under `tests/` or move tests there merely to
  shorten production files.
- For a binary package, expose testable behavior through the package's library
  target when integration tests need it; do not create another workspace member.

## Releases

- Respect an existing repository's release process. Do not introduce or replace
  release tooling merely to conform to these defaults.
- For libraries and binary applications published to a Cargo registry, prefer
  `cargo-release` to coordinate version updates, workspace publication order,
  release commits, tags, and registry publication.
- For binary applications distributed as prebuilt artifacts or installers,
  additionally prefer `dist` (formerly `cargo-dist`) to generate and verify
  release CI, platform artifacts, checksums, installers, and GitHub Releases.
- When using both, let `cargo-release` own versioning, release commits, tags, and
  Cargo registry publication. Let `dist` react to the resulting tag to build and
  publish binary artifacts. Configure both tools to use the same tag scheme, and
  ensure that each release side effect has exactly one owner.
- Do not require either tool for unpublished packages or require `dist` for a
  library that has no binary artifacts to distribute.
- Exercise each tool's dry-run or planning path before enabling publication. Keep
  registry tokens, signing keys, and release credentials in the CI secret store,
  not in repository files.

## Libraries

- Use `sqlx` for relational database access. Prefer its compile-time checked
  query macros when the schema can be made available to local development and CI.
- Use `tokio` when an asynchronous runtime is required.
- Use `reqwest` for HTTP clients.
- Use `serde` for serialization and deserialization.
- Use `thiserror` for specific, inspectable library and domain errors. Use
  `anyhow` for contextual error reporting at application boundaries.
- Use `clap` for command-line argument parsing.
- Prefer a non-interactive CLI (flags and stdout/log) when the flow can be fully
  specified up front. Use `indicatif` for progress bars or spinners in that mode.
  For richer non-interactive styling (colors, borders, layout, tables), use
  `lipgloss` (whit3rabbit/lipgloss-rs; `lipgloss-extras` when lists/tables/trees
  are needed) as a provisional stand-in until an in-house styling layer replaces
  it. Do not treat Charm ports (`charmed_*`, bubbletea-rs) as the default stack.
- Use `cliclack` for prompt-driven interactive CLIs (input, select, confirm,
  intro/outro wizards) and for progress within those flows. Prefer it over
  dialoguer when the UX should be opinionated and Clack-style. Its `Theme` and
  `log` cover Clack-session chrome only — not a general lipgloss-like styling
  foundation for arbitrary non-interactive output.
- Use `ratatui` for full-screen TUI apps (layouts, widgets, event loops). Do not
  use it for line-oriented prompts, progress, or non-interactive rich output —
  those belong to `cliclack`, `indicatif`, or `lipgloss`. Rich showcase looks are
  usually app-local themes on ratatui's built-in `Style` / `Color` / `Block` /
  `symbols` and widgets; reach for `tachyonfx` when shader-like effects are
  needed. There is no Charm/lipgloss-style shared styling layer in the mainstream
  ratatui ecosystem.
- Use `log` as the lightweight logging facade. Let the executable choose and
  initialize the concrete logger implementation.
