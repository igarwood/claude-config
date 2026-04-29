---
name: ROI app new pipeline integration
description: ROI_app (app2.mlapp) updated with new pipeline data loading, freedraw ROI with snap-to-cell; cells often have dark nuclei (GCaMP cytoplasmic)
type: project
---

ROI_app (analyze_ASC/roiSelectApp/app2.mlapp) has been updated with:
- New pipeline data options in dropdown: 'new: motion corrected', 'new: kalman+pca', 'new: raw'
- New pipeline paths on cortex: /vol/cortex/cd4/pesaranlab/gemini/bijan/hexascope/salsa_functional_{day}/{rec}/
- Metadata normalization: new pipeline uses .mmap_meta.mat with n_frames/dtype vs old .mat with nfr/format
- mean_image from new pipeline is 492x492 (cropped), padded to 512x512 to match data dimensions
- Free draw ROI button with snap-to-cell (handles dark nuclei ring cells)
- loadDatasetMap.m and loadOneDataset.m updated to recognize z00001 as single-channel

**Why:** New Python pipeline replaces old deep interpolation chain; cells in this dataset often have dark nuclei requiring freehand + snap approach rather than pure threshold segmentation.

**How to apply:** The .mlapp is a ZIP file — edits require extracting XML, doing raw string replacement (not ET.write which strips CDATA), and repacking. Working copy kept at /tmp/app2_fix/.
