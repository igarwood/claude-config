---
name: Never transpose data, transpose ROIs/masks instead
description: Data should stay in its native orientation; transform ROIs and other overlays to match
type: feedback
---

Never transpose or permute the image data. Always keep data in its native storage orientation. Instead, transform ROIs, masks, and other overlays to match the data orientation.

**Why:** The previous approach of transposing data in different places (projectROIsDat, display code) led to orientation errors and confusion about which transform was applied where.

**How to apply:** When loading ROIs for projection onto new pipeline data, apply the necessary rotation/flip to the ROI masks so they match the data's native orientation. Do not add `permute` or transpose calls on the image data itself.
