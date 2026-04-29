---
name: dgemm_batch_glm_prediction
description: Replace per-unit column-subset GLM predictions with two batch DGEMMs using zero-padded beta matrices
type: feedback
---

When computing GLM predictions for many units where each unit uses a different subset of columns from a shared design matrix (e.g. pairwise ensemble GLM where unit iCl_a uses all "other" units' spike history columns), replace the per-unit loop with two batch DGEMMs:

**Pattern**: Pre-compute zero-padded beta matrices `B_full` and `B_local` (n_cols_Xb × n_all). For each unit, fill only the rows corresponding to its "other" units with the relevant betas; leave the rest zero. Then in the loop body, replace the column-subset + matmul with:

```matlab
eta_b_full  = X_b_chunk * B_full;   % n_idx × n_all — single DGEMM
eta_b_local = X_b_chunk * B_local;  % n_idx × n_all — single DGEMM
```

The per-unit inner loop then just does cheap additions:
```matlab
eta = eta_b_full(:,iCl_a) + X_a_unit*B_a_full(:,iCl_a) + beta_0(iCl_a);
```

**Why:** Confirmed 2026-03-18. Per-unit approach for 152 units was allocating ~440 MB of temporaries per unit per chunk (column subset + concatenation), thrashing the allocator and running at ~160s/chunk. DGEMM approach reduced this to a few seconds. Peak RAM also halved (~840 MB → ~420 MB) because no large intermediates are created.

**How to apply:** Any time you have `X * beta` where X is shared across units but beta selects different columns per unit. The zero-padding is exact — unused columns have beta=0 so their contribution is zero. Works for both full-ensemble and local-model variants simultaneously.
