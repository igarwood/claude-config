---
name: Save figures to indie/figs
description: MATLAB figures should save to matlab/mfiles/indie/figs/<subfolder>, not to the top-level figures/ directory
type: feedback
---

Save MATLAB figures to `MONKEYDIR/matlab/mfiles/indie/figs/<subfolder>/`, not `MONKEYDIR/figures/`.

**Why:** All scripts in `matlab/mfiles/indie/` save their figures under `matlab/mfiles/indie/figs/`. The top-level `figures/` directory is not the standard location.

**How to apply:** When creating a new script that saves figures, use:
```matlab
fig_dir = fullfile(MONKEYDIR, 'matlab/mfiles/indie/figs', '<subfolder>');
if ~exist(fig_dir, 'dir'), mkdir(fig_dir); end
```
