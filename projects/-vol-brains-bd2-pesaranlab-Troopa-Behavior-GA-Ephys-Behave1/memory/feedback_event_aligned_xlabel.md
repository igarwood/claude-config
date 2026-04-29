---
name: Event-aligned x-axis labels
description: When plotting time aligned to an event, x-axis label must say 'Time since XX (ms)' not just 'Time (ms)'
type: feedback
---

Always use 'Time since <event_name> (ms)' as the x-axis label when the time axis is aligned to a behavioral event (e.g., disTarg2On, ReachStart). Do not use generic 'Time (ms)'.

**Why:** The user wants axis labels to be self-documenting — a reader should know the alignment event from the label alone.

**How to apply:** Any plot with event-aligned time on the x-axis. Use the variable name of the alignment event (e.g., disTarg2On, ReachStart, StartOn).
