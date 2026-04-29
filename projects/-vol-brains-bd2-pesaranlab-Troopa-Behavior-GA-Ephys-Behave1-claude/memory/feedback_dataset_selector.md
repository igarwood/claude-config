---
name: feedback_dataset_selector
description: Always use the dataset selector pattern when writing analysis scripts that target a specific day/rec group
type: feedback
---

Always use the dataset selector table at the top of analysis scripts instead of hardcoding a single day/rec_group. Pattern from m260316_pca_glm_rate_reach.m:

```matlab
datasets = {
    '250730', '006_007_008'          % 1
    '250730', '009_010_011_012_013'  % 2
    '250805', '003_004_005_006'      % 3
    '250805', '007_008_009'          % 4
    '250807', '004_005_006'          % 5
};
iDataset  = 1;
day       = datasets{iDataset, 1};
rec_group = strsplit(datasets{iDataset, 2}, '_');
```

Then use `recs = intersect(rec_group, GA_recs)` to further filter to recordings with the relevant task.

**Why:** makes it trivial to rerun the same script on any dataset; avoids hardcoded strings scattered across scripts.

**How to apply:** any time a new analysis script is created that operates on a specific day/rec group.
