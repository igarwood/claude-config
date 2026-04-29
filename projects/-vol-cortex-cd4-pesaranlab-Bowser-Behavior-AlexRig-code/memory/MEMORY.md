# Bowser AlexRig — Claude Memory

## Project
Behavioral neuroscience processing pipeline for monkey "Bowser" on the AlexRig (single-machine rig).
Working dir: `/vol/cortex/cd4/pesaranlab/Bowser_Behavior_AlexRig/code/claude/`
Python env: `source /vol/brains/raid/thalamus_env/bin/activate`

## .mat Variable Naming Convention
- `Trials.mat` saves variable named `Trials`
- `AllTrials.mat` saves variable named `AllTrials`
Always match the variable name to the file name — never save `AllTrials` under key `'Trials'`.

## proc_pipeline Status (day 260220, validated 2026-03-05)
Python port in `proc_pipeline/`. Run via `p260303_procLoop.py`. See `proc_pipeline/README.md` for full detail.

| Module | Status | MAE vs MATLAB |
|---|---|---|
| proc_events | ✅ | Go/TargAq/End: 0.01–0.33 ms |
| proc_eye | ✅ | 0.01–0.02 deg |
| proc_saccade | ✅ (few outliers) | SaccStart/SaccStop median ~0.7–1.1 ms (clock only); 2–4 outlier/rec from peak disambiguation |
| proc_hand | ✅ (fixed 2026-03-05) | scaledhnd coordinates match MATLAB exactly |
| proc_reach | ✅ | ReachStart: 1.3–1.5 ms (within sampling limits) |
| save_trials | not yet validated | — |

## Key Bugs Fixed in proc_pipeline

### proc_events.py — ev_times_rec spurious t=0 edge (CRITICAL)
MATLAB: `find([0, diff(fiducial)>0])` is 1-indexed → the transition at sample 1 is never a rising edge.
Python was: `np.where(np.diff(np.concatenate([[0], fiducial_rec])) > 0)[0]` → index 0 IS returned if fiducial_rec[0] > 0.
Fix: conditionally drop only if edge is at position 0: `if len(_edges)>0 and _edges[0]==0: _edges=_edges[1:]`
Do NOT use unconditional `[1:]` — that drops the first legitimate pulse on normal days, causing ~1 fiducial period misalignment.

### MATLAB AllTrials/Trials: Rec and Trial fields may be cell arrays of chars
ALWAYS use `cell_or_vec_to_int32(x)` (not `int32(x(:))`) when converting Rec/Trial/Day to integers in MATLAB.
In Python, `load_trials()` MUST handle the case where Rec/Trial/Day are strings (e.g. '001'). Use the version in `p260309_per_rec_compare.py` — do NOT write a new inline version. The key fix: add `elif isinstance(v, str): try: vals.append(float(v)) ...` in the list-of-dicts branch.
`int32()` on a cell array raises "Conversion to int32 from cell is not possible."
```matlab
function v = cell_or_vec_to_int32(x)
    if iscell(x), v = int32(cellfun(@(c) str2double(string(c)), x(:)));
    else,          v = int32(x(:)); end
end
```

### save_trials.py — StimStart must NOT subtract StartOn
`stim_start` in trial_config is a timing parameter (e.g. 0.01s), not an event timestamp. Store with `_scalar()`, not `_ts()`.



### proc_saccade.py — SaccStop end_ind off-by-one
MATLAB `end_ind = sacc_loc + find(vel_after < thresh)` is 1-indexed → gives E+1 (one past threshold crossing).
Python 0-indexed gives E. Fix: add `+1` to end_ind (both paths in `_detect_saccade`).

### helpers.py — touch transform reshape (CRITICAL)
`touch_tform` is stored column-major (Fortran order) by procThalamus_indie.py.
Must use `reshape(3, 3, order='F')` NOT `reshape(3, 3)`.
Wrong reshape gives transposed matrix → coords ~−130 deg instead of ±15 deg.

### proc_hand.py / proc_eye.py — t_rec_ds grid endpoint
MATLAB: `t_rec(1):step:t_rec(end)` — stops at t_rec(end).
Python fix: `n_ds = int(np.floor((t_rec[-1]-t_rec[0])/step))+1; t_rec[0]+np.arange(n_ds)*step`
(using `np.arange(t_rec[0], t_rec[-1]+step, step)` adds one extra sample due to fractional endpoint).

## serialhnd.mat Format
- Written by procThalamus_indie.py from Node 2 (SERIAL_TOUCH_SCREEN) — raw serial sensor values
- Data range: X ~0–4095, Y ~0–4095 (12-bit ELO sensor, NOT 0–65535)
- No-touch = (0, 0), both channels zero together
- Event rate: ~44 Hz during contact; ~50 Hz nominal
- Keys: `header_stamp_sec`, `header_stamp_nanosec`, `x`, `y`

## ReachStart Timing (1.3ms MAE is expected, not a bug)
The 1.3–1.5 ms mean / 2.1 ms max error comes from:
1. ~0.28 ms clock alignment residual (Python vs MATLAB proc_events gives slightly different w_drift_ros)
2. 1 ms grid quantization when clock shift crosses a 1 ms boundary
The fundamental limit from 44 Hz touch sampling is ±11 ms — 2 ms Python/MATLAB agreement is well within this.

### proc_display.py — median_display_latency guard removed (CRITICAL for some recs)
MATLAB's `procDisplay_new.m` computes per-trial median_display_latency: for each trial find nearest display transition, compute latency = display_time - trial_start. No floor guard exists.
Python had a `< 10ms` guard that fell back to 30ms. For rec007 (260217), the per-trial median = −84.6ms (negative, because nearest display event precedes trial start). The guard fired → fallback to 30ms → wrong Gaussian kernel in event_match → large StartOn errors (~2000ms) for many rec007 trials.
Fix (applied 2026-03-09): simply remove the `< 10ms` guard. The per-trial formula was already correct.
Effect: 260217 rec007 dropped from 25.2% → 0.2% errors; day total: 3.8% → 0.2%.

### proc_reach.py — reach distance index correction (2026-03-10)
MATLAB procReach.m line 146: `Hextend(1,T1-1)` and `Hextend(1,T2+1)` (1-indexed).
Python T1/T2 are 0-indexed, so MATLAB's T1-1 = Python's T1, and MATLAB's T2+1 = Python's T2+2.
Initial d: `Hextend[0, T1]` and `Hextend[0, T2+2]` (was `T1-1` and `T2+1` — wrong).
While-loop d (line 155): `Hextend[0, T1-1]` and `Hextend[0, T2+2]` (was `T1-2` and `T2+1` — wrong).
This only affects the spurious-reach filter (d < 0.5 deg), not timing. Did not change 260217 error counts.

### proc_display → proc_events dependency (CRITICAL)
proc_events.py calls proc_display internally and reads displayEvents.mat to populate Events['StartOn'] and Events['dis*'] fields. After fixing proc_display, you MUST re-run proc_events (not just proc_display+save_trials) for the fix to take effect in AllTrials.

## Validated Days
260217: all 8 recs, 0.2% error rate (16/7088 events > 5ms, all SaccStart/SaccStop outliers from peak disambiguation).
260220: rec001/002/003. Output with suffix `_py` preserved alongside MATLAB outputs for comparison.

All 9 days re-run 2026-03-11 after proc_eye median fix. Overall 0.2% error rate (180/84258 events > 5ms).

## Known MATLAB Data Issues (resolved)
- **260302 rec002 lp.seye.dat**: Was corrupted (H=~11M deg constant) due to an outlier throwing off the mean in procEye.m lines 125-126 (`nanmean` → switched to `nanmedian`). Full MATLAB rerun fixed it. After fix: 260302 error rate 0.2% (22/10504), rec002 0.0%.
