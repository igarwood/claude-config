---
name: analyze-surface-stim
description: Generate scripts for modeling current spread from surface electrical stimulation and correlating with calcium imaging responses. Use when the user wants to simulate electrode fields, visualize current density at varying depths, or compare model predictions with 2p imaging data.
argument-hint: "<group> [--part a|b|both] [--type patterned|bipolar|unipolar] [--depth 10,500] [--view topdown|lateral|both]"
---

# Surface Stimulation Analysis Skill

You are generating a script for modeling surface electrical stimulation fields and/or analyzing calcium imaging responses to stimulation. The script is generated but **not executed** — the user runs it themselves.

The analysis is language-agnostic. The reference implementations are in MATLAB (see References sections), but the same analysis can be implemented in Python or any other language. When generating scripts, match the user's language preference or the language of the codebase you are working in.

The skill has two independent parts. The user can request either or both:
- **Part A** — Stimulation field model (electrode configs, current density simulation, top-down and lateral views)
- **Part B** — Calcium imaging response analysis (ROI extraction, dF/F, response metrics, correlation with field model)

Part A is recording-modality-agnostic. Anyone with surface electrode positions and stimulation parameters can use it. Part B is specific to 2-photon calcium imaging.

**TODO:** References to external literature (e.g., disk-source potential theory, half-space boundary conditions, elliptic integral formulations, dF/F conventions) have not yet been added to this skill but should be.

**Tutorial:** For a human-readable walkthrough of this analysis with a worked example (Salsa group 1), see `Resources/Implementation/Data_Analysis/surface_stim_tutorial.md` in the lab KB.

## Instructions

1. **Parse arguments** from `$ARGUMENTS`:
   - Group number (required)
   - `--part a|b|both` (default: `both`)
   - `--type patterned|bipolar|unipolar` (default: infer from group)
   - `--depth 10,500` — observation depths in um (default: `10,500`)
   - `--view topdown|lateral|both` (default: `both`)

2. **Generate a single dated script** in the current working directory. For MATLAB: `mYYMMDD_surface_stim_grp{N}.m`. Use today's date.

3. **Do not execute** the script.

---

## Part A — Stimulation Field Model

This part extracts electrode configurations from hardware files and simulates the electric field using a disk-source half-space model. No imaging data is needed.

### References (MATLAB implementations)
- `m260417_patterned_surface_stim_sim.m` — patterned top-down model (group 1)
- `m260417_bipolar_surface_stim_sim.m` — bipolar top-down model (group 4)
- `m260417_unipolar_surface_stim_sim.m` — unipolar top-down model (groups 7-11)
- `m260422_patterned_lateral_view_stim_sim.m` — patterned lateral cross-sections
- `m260428_bipolar_lateral_view_sim.m` — bipolar lateral cross-sections
- `m260428_unipolar_lateral_view_sim.m` — unipolar lateral cross-sections
- `m260428_interference_depth_comparison.m` — vector vs scalar superposition analysis

All reference scripts are in `MONKEYDIR/matlab/mfiles/indie/`.

### A.1 — Required data

**Per-recording files** (under `MONKEYDIR/{day}/{rec}/`):
- `rec{rec}.intan.stim.mat` — stimulation parameters: `stim.burst_timestamps`, `stim.st_timestamps`, `stim.amps` (channels x timepoints), `stim.channel_names`, `stim.channel_num_map`, `stim.electrodes`
- `rec{rec}.experiment.mat` — hardware config: `experiment.hardware.microdrive.electrodes` array, each with `.position.x`, `.position.y`, `.channelid`

**Helper functions** (MATLAB; equivalent logic needed in other languages):
- `get_burst_config(day, rec, burst_num)` — returns struct:
  - `.elec_config` — struct array with fields: `electrode_acqid`, `x_pos`, `y_pos`, `amps`, `polarity`
  - `.num_pulses` — number of pulses in the burst
  - `.burst_timestamp`, `.st_timestamps` — timing
- Dataset registry function (see "Dataset registry" section below)

### A.2 — Extract electrode configurations

For each recording in the group, loop over bursts and extract electrode config (positions and amplitudes from the stim and experiment files). Match electrode configs across bursts/recs to identify unique stimulation patterns. Extract:
- `elec_positions{config_idx}` — [2 x n_stim_elec] array of (x, y) positions
- `elec_amps{config_idx}` — [1 x n_stim_elec] array of current amplitudes

Also load the full electrode array geometry from the experiment file:
- `all_x`, `all_y` — positions of all electrodes
- `ecog_x`, `ecog_y` — positions of ECoG electrodes only (those with non-NaN `channelid`)

**Electrode map validation.** Electrode positions can be a source of error — there may be multiple candidate maps (e.g., the stim file vs the experiment/hardware file) that disagree on which physical position corresponds to which channel. To verify, exploit the fact that nearby electrodes recording the same neural population should have correlated signals: compute pairwise temporal correlations from stimulation-free ECoG recordings, then check which candidate map better predicts that spatially adjacent pairs have higher correlation than distant pairs.

Reference: `m260414_config_response.m` lines 69-273 (config extraction logic), `get_burst_config.m`, `m260417_definitive_elec_map.m` (electrode map validation).

### A.3 — Disk-source half-space model

**Physics.** Each electrode is a disk of radius `a` (typically 0.10 mm = 200 um diameter contacts) on an insulating boundary. The potential at lateral distance `rho` and depth `d` is:

```
V(rho, d) = (2 / (pi^2 * a^2)) * integral_0^a K(m) * r' / sqrt((rho+r')^2 + d^2) dr'
```

where `m = 4*rho*r' / ((rho+r')^2 + d^2)` and `K` is the complete elliptic integral of the first kind.

Current density is proportional to `|grad V|`, computed from lateral (`dV/drho`) and vertical (`dV/dz`) gradient components.

**Always use vector field superposition.** Sum the signed potential contributions from all electrodes, then compute the magnitude of the total gradient. This captures constructive/destructive interference between electrodes. Never sum current magnitudes from individual electrodes — this is not physically principled.

**Superposition convention by stim type:**
- Bipolar: use actual signed amplitudes (source +I, sink -I)
- Patterned: use `abs(amps)` (all sources, no sinks)
- Unipolar: single electrode, `abs(amps)`

**Implementation steps:**

1. Precompute lookup tables (rho_table, potential_table, grad_potential_table, dVdz_table) for a unit-current disk at each observation depth. Use 2000 points over 0-15 mm range, 500-point quadrature for the radial integral. In Python, `scipy.special.ellipk` provides the complete elliptic integral.

2. For each config, compute `|grad V|` at every electrode position (for per-electrode metrics) and on a continuous 2D grid (for heatmap visualization). Grid resolution: quarter electrode spacing (~0.19 mm).

3. Loop over requested observation depths. Include depth in all figure titles and filenames.

Reference: `m260417_patterned_surface_stim_sim.m` lines 119-252 (lookup tables and grid computation).

### A.4 — Top-down view figures

At each observation depth, generate:

- **All-configs heatmaps sorted by focus electrode density** — `log10(|grad V|)` on the continuous grid, sorted by density at a user-specified focus electrode. ECoG electrodes drawn as white circles, active stim electrodes as cyan circles (or cyan/red for bipolar source/sink).
- **All-configs heatmaps sorted by response** — same layout, sorted by peak calcium response (if Part B data available; otherwise skip).
- **Selected config heatmaps** — detailed view of user-highlighted configs.
- **Signed potential heatmap** (bipolar only) — shows dipolar field pattern using a balanced diverging colormap. Color limits symmetric: `[-V_absmax, V_absmax]`.

Reference: `m260417_patterned_surface_stim_sim.m` lines 322-502 (top-down figures), `m260417_bipolar_surface_stim_sim.m` lines 340-379 (signed potential).

### A.5 — Lateral view figures

Compute current density on 2D cross-section grids (lateral_position x depth) by evaluating the lookup tables at a range of depths (typically 200 depths from 10 um to 2 mm).

Two slice orientations:
- **Y-slice**: fix x at focus electrode x-coordinate, vary y and depth
- **X-slice**: fix y at focus electrode y-coordinate, vary x and depth

Generate:
- **All-configs lateral heatmaps** — sorted by response, showing how current density varies with depth for each config
- **Selected config detailed views** — 3-panel per config: top-down + Y-slice + X-slice, with slice position markers
- **Config-specific 3x3 views** (bipolar) — top-down, Y-slice, X-slice at source, sink, and midpoint positions

Reference: `m260422_patterned_lateral_view_stim_sim.m` (patterned lateral), `m260428_bipolar_lateral_view_sim.m` (bipolar lateral), `m260428_unipolar_lateral_view_sim.m` (unipolar lateral).

### A.6 — Depth sweep

Evaluate the model at many depths (e.g., 10 um to 1 mm in 50 um steps) and compute correlation between current density at the focus electrode and measured responses (if Part B data available). Test multiple transforms of the density predictor: linear, sqrt, cbrt, log10.

Generate:
- **R^2 vs depth and transform** — shows which observation depth and which transform of J best predicts the measured response. Report both Pearson and Spearman correlations.
- **Single-config depth sweep heatmap** — top-down heatmaps at multiple depths for a user-specified config, showing how field shape evolves.

Reference: `m260417_patterned_surface_stim_sim.m` lines 615-794 (depth sweep), `m260422_patterned_lateral_view_stim_sim.m` lines 650-716 (R^2 vs depth transforms).

---

## Part B — Calcium Imaging Response Analysis

This part extracts fluorescence traces from 2-photon imaging data, computes response metrics, and correlates them with the field model from Part A.

### References (MATLAB implementations)
- `m260414_config_response.m` — config extraction and dF/F computation
- `m260429_patterned_surface_stim_sim.m` — scatter plots, R^2 maps, response-sorted heatmaps
- `m260414_pattern_ROIresponses.m` — per-ROI response visualization
- `m260416_pulse_num_ROIresponses.m` — pulse-number-dependent responses

### B.1 — Required data (in addition to Part A)

**Per-recording files:**
- `rec{rec}.meta.mat` — contains `image_meta.t_rec` (frame timestamps for aligning stim to imaging)
- `rec{rec}.manual_rois_v{N}.mat` — manual ROI definitions (binary and scaled masks, 512x512 x nROIs)

**Pipeline-processed imaging data** (memory-mapped binary files):
- Located at pipeline output directory (e.g., `pipeline_base/salsa_functional_{day}/{rec}/`)
- Format: int16 with scale/offset encoding, shape `[width, height, nframes]`
- Accompanying `.mmap_meta.mat` sidecar: `width`, `height`, `n_frames`, `scale`, `offset`, `range`

**Helper functions** (MATLAB; equivalent logic needed in other languages):
- `load_cropped_ROIs(day, rec, ref_rec)` — loads ROIs from reference rec, aligns to target rec via `dftregistration`, transforms to data space, crops edges. Returns ROIs struct and crop_range.
- `projectROIsDat(mmap, ROIs, nfr, scale, offset, crop_range, range_val)` — extracts fluorescence traces [nROIs x nframes] from memory-mapped data
- `loadManualROIs(day, rec)` — loads raw ROI file (called internally by `load_cropped_ROIs`)
- `get_median_image(day, rec)` — returns median projection for cross-rec registration

### B.2 — Build configs table

For each recording in the group:
1. Memory-map pipeline data (int16 format with scale/offset)
2. Load and align ROIs from reference rec to target rec via subpixel registration
3. Extract fluorescence traces by projecting ROI masks onto imaging frames
4. Compute dF/F: `100 * (f - f0) / f0` where `f0 = 8th percentile of f`

For each burst:
1. Align burst to imaging frames using frame timestamps and burst timestamps
2. Extract peri-stimulus window: -20 to +80 frames relative to burst onset
3. Extract spatial images: mean of 50 stim frames and 50 baseline frames (for response maps)
4. Match to existing electrode config or create new entry
5. Track pulse count per burst

Save configs structure containing per-config:
- Count, electrode config, day, rec list, burst indices
- dF/F traces per trial
- Mean stim and baseline images (grouped by pulse count)
- Pulse counts per trial

**Chunking rule:** Never load an entire movie into memory at once. Process in chunks (~500 frames) for whole-movie statistics.

Reference: `m260414_config_response.m` (full script).

### B.3 — Response metrics

Compute median peak dF/F per config:
- Baseline window: frames 1-20
- Response window: frames 21-60
- Filter to 50-pulse bursts only
- Subtract per-trial baseline, take median across trials, then peak of median trace

```
baseline = mean(traces[1:20, :])        % per-trial baseline
traces = traces - baseline
median_trace = median(traces[21:60, :]) % across trials
peak_response = max(median_trace)
```

### B.4 — Correlation and scatter figures

Using the field model from Part A and response metrics from B.3:

- **Scatter: model vs measured** — test multiple predictors against peak response:
  - sqrt(total_current), sqrt(peak_density), sqrt(density at control electrode), sqrt(density at focus electrode), density 2mm above focus electrode
  - log10 versions of each
  - Report both Pearson and Spearman correlations
  - Color-code highlighted configs using response-mapped colormap

- **Per-electrode R^2 map** — for each electrode position, compute R^2 between `log10(density)` and peak response across configs. Plot as colored scatter on the electrode array.

- **Depth profile at focus electrode** — current density vs depth for each config, colored by response magnitude. Shows which configs produce strong fields at which depths.

Reference: `m260429_patterned_surface_stim_sim.m` lines 530-612 (scatter), lines 504-528 (R^2 map). `m260422_patterned_lateral_view_stim_sim.m` lines 650-716 (R^2 vs depth transforms), lines 590-640 (depth profiles).

---

## Dataset Registry

Both parts require a dataset registry function that returns recording metadata for a given group. For the Salsa experiment this is `salsa_datasets(group)`.

**For a new experiment**, the user must create an equivalent function. It should return a table or structured array with per-recording rows:

| Column | Type | Description |
|--------|------|-------------|
| `day` | string | Recording day (e.g., `'190911'`) |
| `rec` | string | Recording number (e.g., `'010'`) |
| `has_roi` | logical | Whether manual ROIs exist for this rec |
| `group` | integer | Alignment group number. Recs in the same group share a FOV and are registered to a common reference. `0` = ungrouped. |
| `max_shift` | integer | Max pixel shift allowed for cross-rec alignment |

The reference rec should be listed first within each group.

**How to construct it:**

1. **Identify recording days and rec numbers** from your data directory structure (`MONKEYDIR/{day}/{rec}/`)
2. **Group recs that share a FOV** — same day, same imaging field position. If the microscope was repositioned mid-session, recs before and after the move belong to different groups.
3. **Pick a reference rec per group** — choose one with good manual ROIs, stable position (minimal drift), and representative field of view. List it first in the group.
4. **Estimate max_shift** — if you have alignment notes (e.g., "shifted a lot"), use larger values (50-100 px). For stable recs, use 30 px. This constrains the registration search range.
5. **Check ROI availability** — set `has_roi = true` only for recs with manual ROI files.

When filtering by group number, the function should return only recs in that group with the reference rec first.

Reference: `salsa_datasets.m` in `MONKEYDIR/matlab/mfiles/indie/functions/`. Precursor: `ECoGStim2p_Database.m` in `MONKEYDIR/m/` (older format with deep-interpolation model suffixes, now obsolete).

---

## Group-specific parameters

The generated script needs group-specific parameters. Ask the user for these or use defaults if known:

| Parameter | Description | Example (group 1) |
|-----------|-------------|---------------------|
| `focus_elec_coords` | [x, y] of the electrode used for density sorting | `[6.0, 5.25]` |
| `highlight_configs` | Config indices to color-code in scatter plots | `[15 33 29 18 34 36]` |
| `selected_configs` | Configs for detailed heatmap panels | `[15 33 29 18 34 36]` |
| `ctrl_elec_coords` | [x, y] of control electrode for comparison | `[8.25, 3.0]` |
| `disk_radius` | Electrode contact radius in mm | `0.10` |

For a new experiment, the user must specify at minimum `focus_elec_coords` and `disk_radius`. The rest can be omitted (highlights, selected configs) and those figure sections will be skipped.

---

## Figure conventions

- All figures include observation depth in the title (e.g., "10 um", "500 um")
- All filenames include depth tag (e.g., `_10um.png`, `_500um.png`)
- Use `hot` colormap (or equivalent) for current density heatmaps
- Use a balanced diverging colormap for signed potential (bipolar)
- Color limits for signed potential plots are always symmetric: `[-absmax, absmax]`
- Allocate sufficient space per subplot for titles, axis labels, and colorbars not to overlap
- Save figures as PNG

---

## Output

The skill generates a single script file. Report:
- The filename and location
- Which parts (A, B, or both) were included
- Which parameters were set vs left for the user to fill in
- A brief summary of the figures the script will produce when run
