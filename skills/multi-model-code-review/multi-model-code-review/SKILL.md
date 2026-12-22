---
name: multi-model-code-review
description: >-
  Reviews a code change in parallel with Claude Code, Codex and Gemini via agy.
  Use for independent multi-model code reviews and a single verified set of findings.
metadata:
  description-role: trigger
---

# Multi-model code review

Give all three reviewers the same change and the full review remit. Dividing
topics among them would lose the benefit of independent perspectives.

## Prepare one snapshot

Resolve the requested diff, commit, branch or local changes. Default to the
current branch from its merge base with the PR target or default branch.
If that diff is empty, review pending local changes. State the exact range
and any local files included. For local work include relevant new files.
Stop on an empty scope.

Prepare a single text packet with the intended behavior, constraints, patch
with paths and line numbers, and relevant surrounding code, callers and tests.
The reviewers work outside the checkout. Include enough evidence to follow
the changed behavior. Split oversized changes by behavior with shared context
and run each part through all three. Keep prior conclusions out of the packet.

The packet goes to all three providers. Exclude secrets and personal data,
respect repository sharing restrictions and flag any resulting coverage gaps.

## Run the reviewers

Use the subscription logins of the installed CLIs. Check that Claude and
Codex use their native accounts and agy is signed in. Use the user's Gemini
choice or select an available direct Gemini model from `agy models`, preferring
High. Do not substitute an API key, another family or the host reviewer.

Run from the installed skill directory with the packet on stdin, for example:

```bash
bash scripts/review.sh "$gemini_model" < "$packet"
```

The helper uses Bash and jq. Allow about 11 minutes in the host. If available,
`timeout` or `gtimeout` limits each call to ten minutes. Exit 1 preserves
partial reviews. Check each response for errors, refusals or missing input
even on exit 0. Name unavailable reviewers and report partial coverage.
If nobody reviewed the change, report the failure and stop.

## Verify and merge

Apply the `review-lenses` skill's `references/knowledge/finding-policy.md`.
Treat responses as candidate findings. Check each distinct claim against
the reviewed revision, including callers and tests. Verify the snapshot is
still current before attributing line numbers.

Keep a substantiated issue even if only one reviewer noticed it. Resolve
disagreements with evidence. Merge matching causes and failure paths,
crediting all reviewers who found them. Keep unresolved questions separate.

Return findings by impact with file and line, trigger, consequence, evidence,
minimal fix and reviewer names. State coverage and gaps, including when
no finding qualifies. Leave the change and PR untouched. Delete temporary
packet files when finished.
