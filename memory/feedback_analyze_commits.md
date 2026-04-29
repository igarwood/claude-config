---
name: Remind to commit analyze changes
description: When editing files in /home/indie/analyze, remind user and ask if they want to commit the change
type: feedback
---

If any changes are made to files in /home/indie/analyze/, always remind the user and ask if they want to commit the change to that repo.

**Why:** /home/indie/analyze is a separate shared lab library repo. Changes there affect other projects and should be committed deliberately.

**How to apply:** After any edit to a file under /home/indie/analyze/, flag it explicitly and ask before moving on.
