---
name: Figures directory location
description: Figures go under matlab/mfiles/indie/figures/, NOT under processed_data/
type: feedback
---

Figures should be saved under `matlab/mfiles/indie/figures/`, not `processed_data/figures/`.

**Why:** The project separates figures from data outputs. `processed_data/` is for .mat data files only. Existing figure subfolders (glm_coupling, trt, ensemble_glm, etc.) are all under `indie/figures/`.

**How to apply:** When creating figure save paths in MATLAB scripts, always use `matlab/mfiles/indie/figures/<subfolder>/` as the base.
