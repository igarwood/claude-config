---
name: Require user confirmation before delete commands
description: Always ask the user before writing any code or scripts that delete files
type: feedback
---

Always require explicit user confirmation before including any file deletion commands (e.g., `delete()`, `rm`, `rmdir`) in scripts or code.

**Why:** User accidentally ran a merge script that deleted chunk files before they were complete, causing data loss and requiring defensive code changes to recover.

**How to apply:** When writing or editing MATLAB scripts, shell commands, or any other code that includes file deletion, pause and confirm with the user before proceeding. This applies even when deletions are commented out — flag them and ask whether the user wants them included at all.
