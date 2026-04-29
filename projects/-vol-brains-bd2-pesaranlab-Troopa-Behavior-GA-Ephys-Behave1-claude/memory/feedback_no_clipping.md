---
name: No eta or intermediate variable clipping
description: Never clip eta or other intermediate variables in GLM-HMM emission/mstep code; use softplus for numerical stability instead
type: feedback
---

Never add `eta = max(min(eta, X), -X)` or equivalent clipping to any intermediate variable in GLM-HMM code.

**Why:** Clipping eta changes the model's likelihood surface — it makes extreme-valued bins contribute as if they were at the clip boundary, which silently distorts gradients and log-likelihoods. This is a model modification, not a numerical fix. It was discovered that clipping had been added to many files (B, Ba, C, Ea emission and mstep functions) without authorization, and also partly obscured the Poisson emission failure due to refractoriness. All such clipping was removed 2026-03-24.

**How to apply:**
- Numerical stability for sigmoid: use `1./(1+exp(-eta))` directly — MATLAB handles this fine for any real eta.
- Numerical stability for Bernoulli log-lik: use softplus `max(eta,0) + log(1+exp(-abs(eta)))` — this is exact and stable for all eta with no clipping needed.
- Numerical stability for logsumexp: use the standard `m + log(sum(exp(X - m)))` shift — already in `logsumexp_rows.m` / `logsumexp_cols.m`.

**Permitted parameter-level bounds (explicitly approved):**
- `g = max(min(g, 20), -20)` — hard bound on free offset parameters after Newton step
- `sigma = max(sigma - step, 1e-3)` — positivity floor on distributional sigma (Model Ea)
- These operate on *estimated parameters*, not on intermediate computation variables, and have been explicitly discussed and approved.
