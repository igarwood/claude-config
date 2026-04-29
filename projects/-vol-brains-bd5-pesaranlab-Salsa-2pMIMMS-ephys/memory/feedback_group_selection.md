---
name: Don't blindly change group numbers
description: When adapting analysis scripts, don't substitute a different group just because it's available — groups map to specific experimental conditions
type: feedback
---

Don't change analysis group numbers to whatever is currently available in the data. Groups correspond to specific experimental conditions (e.g., group 7 = unipolar, group 1 = patterned). If the required group isn't processed yet, flag it and tell the user to run the upstream pipeline for that group.

**Why:** Changing group 7 (unipolar) to group 2 (unknown stim type) just because group 2 was available in configs_new.mat is wrong — the analysis is about unipolar stimulation specifically.

**How to apply:** When adapting scripts that reference specific groups, keep the original group number and note any upstream processing needed.
