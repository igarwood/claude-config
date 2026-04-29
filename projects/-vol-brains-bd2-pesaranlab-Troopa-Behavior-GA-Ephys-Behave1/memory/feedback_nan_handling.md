---
name: Always use NaN-safe operations in MATLAB
description: Use nanmean/omitnan whenever data may contain NaNs from trial boundaries, masking, or missing data
type: feedback
---

Always use `nanmean`, `nanstd`, and `movmean(..., 'omitnan')` in MATLAB when operating on data that passes through trial-boundary masking, spike/no-spike selection, or any pipeline where NaN values are introduced. Standard `mean` and `movmean` propagate NaN silently, producing all-NaN outputs that are hard to catch until visualization.

**Why:** The X files use NaN at trial boundaries (from `nan_mask = isnan(y_real)`), and any operation on concatenated trial data will encounter these. This caused all-NaN Dll temporal profiles in the coupling simulation while other metrics (that happened to use `'omitnan'`) worked fine — an inconsistency that should have been caught at write time.

**How to apply:** When writing any MATLAB code that computes means, smoothing, or aggregation over neural data vectors: default to NaN-safe variants. Don't selectively add `'omitnan'` only where you happen to think about it — apply it uniformly across all parallel operations on the same data.
