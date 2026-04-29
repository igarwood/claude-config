---
name: Avoid edge artifacts from smoothing/convolution
description: Always pad data before smoothing and trim afterward to avoid edge artifacts — this should be standard, not optional
type: feedback
---

When smoothing or convolving signals (e.g., movmean on Δll, Gaussian kernel on binned spike rates), always trim half the smoothing window from both edges of the plot range. This is standard practice, not a special case.

Concrete pattern:
1. Compute/extract data over a wider window than the final plot range
2. Smooth (movmean, conv, etc.)
3. Trim by half the smooth window on each side before plotting

Example: smooth_win = 200 bins (100 ms), data window [-1000, 1000] ms, NaN zone ends at -500 ms → plot from -450 ms to 950 ms (trim 50 ms each side).

**Why:** `conv(..., 'same')` zero-pads edges; `movmean(..., 'omitnan')` uses fewer samples near edges — both distort values. User expects this trimming as default behavior for any smoothed plot.

**How to apply:** Every time you write smoothing code, also write the trim. Set `plot_ind` to exclude the edge regions. For movmean window W, trim W/2 bins from each end of the valid data range.
