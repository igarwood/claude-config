---
name: Search paths preference
description: When looking for data files, check the project's own directory tree first before searching elsewhere
type: feedback
---

When searching for data files (like manual ROIs), look in the project directory tree first — don't search random or stale paths like /mnt/raid. The parent directory of the working dir (/vol/brains/bd5/pesaranlab/Salsa_2pMIMMS_ephys/) contains the session data organized by day/rec.

**Why:** User was frustrated by searching in /mnt/raid (which doesn't exist) and other unrelated locations when the files were in the obvious project directory.

**How to apply:** Always start searches in MONKEYDIR (/vol/brains/bd5/pesaranlab/Salsa_2pMIMMS_ephys/) and its subdirectories before branching out.
