---
name: matlab_ram_retention
description: MATLAB desktop sessions retain RAM after variables are cleared and must be killed to free memory
type: feedback
---

MATLAB holds onto allocated RAM internally even after `clear` is called on variables — it does not release memory back to the OS until the session itself is closed. A high-RSS MATLAB process on cortex/brains is not necessarily doing useful work; it may just be an idle open desktop that previously loaded large variables.

**Why:** Confirmed Mar 18 2026 — a 25.9 GB MATLAB process turned out to be an open desktop with cleared variables. Killing the PID freed the memory immediately.

**How to apply:** When triaging high-RAM MATLAB processes, consider that they may be idle desktops, not active computations. Killing them is safe if the user confirms no active work is in progress.
