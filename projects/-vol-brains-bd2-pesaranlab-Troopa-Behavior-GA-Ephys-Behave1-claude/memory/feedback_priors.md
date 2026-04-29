---
name: No priors without explicit approval
description: Never add statistical priors (Dirichlet, regularization, pseudo-counts, etc.) to models without explicit user authorization
type: feedback
---

Never add priors, regularization, pseudo-counts, or intermediate-variable clipping to any statistical model without explicit user approval — even if it would "fix" a convergence or degeneracy problem.

**Why:** These are major scientific decisions that must be driven by scientific background and justification, not by a desire to make results look better or fix algorithmic inconveniences. Clamping intermediate variables (e.g. `eta = max(min(eta,50),-50)`) silently changes the model's likelihood surface and can mask real problems (e.g. the Poisson emission failure due to refractoriness was partly obscured by eta clipping).

**How to apply:** If a prior, regularizer, or clamp seems warranted, document it as a *next step* or *recommendation* and wait for explicit approval. See `feedback_no_clipping.md` for the specific rule on eta/intermediate variable clipping. The only permitted numerical safeguards are: (a) softplus for log(1+exp(eta)), (b) parameter-level bounds on explicitly free parameters (e.g. `g = max(min(g,20),-20)`, `sigma >= 1e-3`) that have been explicitly approved.
