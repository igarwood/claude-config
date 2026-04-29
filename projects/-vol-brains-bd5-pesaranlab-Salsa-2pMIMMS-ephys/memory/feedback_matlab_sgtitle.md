---
name: MATLAB figure title and subplot spacing
description: Subplot titles collide with sgtitle and with each other in multi-row layouts — must manually position axes to leave headroom
type: feedback
---

Do not use `sgtitle()` or `subplot()` default positioning in MATLAB figures. Titles collide with content above them.

**Why:** This happens repeatedly. MATLAB's default subplot positions extend to the top of the figure, and sgtitle doesn't reliably push them down. Multi-row layouts also have the top of one row's xlabel/ticks colliding with the bottom row's title.

**How to apply:** Always use `axes('Position', [left, bottom, width, height])` instead of `subplot()` when there is an overall figure title or multiple rows. Reserve the top ~10-15% of the figure for the overall title (via `annotation('textbox', ...)`), and set subplot height so that titles and labels fit without overlap. For multi-row figures, compute row positions with enough vertical gap between rows (~0.08-0.10 in normalized units) to accommodate both the lower row's title and the upper row's x-axis labels.
