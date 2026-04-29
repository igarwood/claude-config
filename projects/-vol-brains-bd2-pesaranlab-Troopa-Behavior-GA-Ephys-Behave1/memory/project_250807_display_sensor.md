---
name: 250807 display sensor failure
description: On 250807 the display sensor was not working, so disTarg2On is unreliable/all-NaN — use Targ2On for that day
type: project
---

On 250807, the display sensor was not working. As a result, `disTarg2On` (display-detected target-2 onset) is unreliable / all-NaN for that session's recordings, and any analysis that needs precise display-onset timing must use `Targ2On` (the task-controller event) instead, or exclude 250807 entirely.

**Why:** The display sensor hardware was non-functional that day. `procDisplay_new` therefore couldn't tag a `disTarg2On` event for any trial, so timing-critical analyses lose this dataset.

**How to apply:** When aggregating across datasets with `X_alignment_event = 'disTarg2On'`, exclude 250807 (datasets 6 and 7 in the standard registry: `250807 rec004_005_006` and `250807 rec008`) — or fall back to `Targ2On` if the analysis can tolerate the sub-ms timing offset. The Dll vis-grouping aggregation script (`m260410_glm_Dll_vis_grouping_all_datasets.m`) skips it via a pre-check that counts non-NaN alignment events.
