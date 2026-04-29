---
name: Git conventions
description: Git commit and repository conventions (no co-author, use main branch)
type: feedback
---

1. Do not include "Co-Authored-By: Claude" in commit messages.
2. Always use `main` as the default branch name for new repositories (not `master`).

**Why:** User preference.

**How to apply:** Omit Co-Authored-By trailers entirely. When running `git init`, immediately follow with `git branch -m master main` before the first commit.
