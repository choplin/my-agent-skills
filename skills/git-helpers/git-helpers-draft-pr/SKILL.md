---
name: git-helpers-draft-pr
description: >-
  Pushes the current branch and opens a pull request in draft mode. Applies
  when a PR should go up for early visibility rather than for merge — opening
  a draft PR, putting a branch up before it is finished, or pushing and
  creating a PR that is not ready yet.
allowed-tools: Bash(git *), Bash(gh *), Read, Glob
user-invocable: false
metadata:
  description-role: trigger
---

# Draft PR Creation

Push the current branch and open a pull request in draft mode.

1. Stop if the current branch is `main` or `master`. If the branch already has a
   PR, report it instead of creating another.
2. Look for a PR template: `pull_request_template.md` in `.github/`, `docs/`, or
   the repository root, in either case, and any files in
   `.github/PULL_REQUEST_TEMPLATE/`.
3. Push with `git push -u origin <branch>` when the remote is not up to date.
4. Create the PR with `gh pr create --draft` and report its URL.

## Title and body

Write both in **English** unless the user explicitly asks for another language.
Use a conventional-commit title: `type(scope): description`.

Without a repository template, use this structure:

```markdown
## Summary

This PR <what it does, in one sentence>.

<Background: the problem and why the change is needed.>

## Approach

<How it solves the problem, the key decisions and their reasons, and the file or
module where each part lives.>

## Review notes

<What the reviewer needs before approving: what was and was not verified, where
to start or focus, risks, and deferred work.>
```

Scale it to the change. Omit Approach when the Summary already explains a small
change; keep Review notes at least for the verification status. Never describe a
planned check as done.

With a template, keep every section in its original order and write `N/A` where
one does not apply. Open the first descriptive section with the `This PR <what>.`
sentence, and place the approach and review notes in the sections that fit best.

Confirm with the user before overwriting an existing description that review
comments refer to.
