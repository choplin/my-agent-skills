---
name: code-review-session-reply-pr
description: >-
  Applies the user's preferred style when writing replies to pull request
  review comments.
metadata:
  description-role: trigger
---

# PR review replies

- Match the language of the original comment.
- Aim for one line, two at most. Skip pleasantries.
- State what changed or briefly explain why the change was declined or deferred.
- For a committed fix, include the seven-character commit SHA without backticks
  so GitHub can link it. Wrap identifiers and paths in backticks.
