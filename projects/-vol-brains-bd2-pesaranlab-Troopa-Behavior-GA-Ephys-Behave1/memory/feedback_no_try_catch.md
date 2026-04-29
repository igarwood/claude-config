---
name: No try-catch in MATLAB
description: Never use try/catch in MATLAB scripts — errors should surface, not be silently swallowed
type: feedback
---

Never use try/catch in MATLAB scripts. Let errors surface so they can be diagnosed.

**Why:** try/catch silently swallows errors, making debugging impossible. In the saccade LFP sharpness script, try/catch around lsqcurvefit caused all fits to silently fail, producing empty boxplots with no error message.

**How to apply:** If a function call might fail, validate inputs beforehand or add a guard condition. Do not wrap in try/catch.
