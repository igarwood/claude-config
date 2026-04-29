---
name: No zero-fill for missing/masked data
description: Never replace NaN or missing neural data with zeros — zeros are real values (no spikes) and bias downstream rate estimates
type: feedback
---

Never suggest replacing NaN or missing data with zeros without thinking through what zero means in context.

**Why:** In spike train data, 0 means "no spike in this bin" — it's a real observation, not a placeholder. Replacing NaN with 0 creates a false period of zero firing rate, biasing smoothed rate estimates and any downstream comparison. In the specific case that prompted this: Y in X files has NaN in the first max_win bins per trial (GLM history mask). Replacing with 0 would make every neuron appear silent at the start of every trial.

**How to apply:** When encountering NaN or missing data, always ask: what does a zero (or any fill value) mean in this data domain? If there's no neutral fill value, the fix is to either (a) store the unmasked data separately (e.g. Y_full alongside Y), (b) load from an upstream source that doesn't have the mask, or (c) restrict the analysis window. Never patch masked data with fill values that carry domain meaning.
