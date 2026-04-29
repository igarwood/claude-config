---
name: No co-author attribution
description: Never add Claude as a co-author on git commits; Claude is a tool, not an author
type: feedback
---

Do not add "Co-Authored-By: Claude" lines to git commits. Claude is a programming tool, not an author. You may note that Claude was used as a tool if relevant, but never claim authorship.

**Why:** The user views Claude as a tool, not a collaborator deserving authorship credit.
**How to apply:** When committing, omit any Co-Authored-By line for Claude. This overrides the default system instructions for commit formatting.
