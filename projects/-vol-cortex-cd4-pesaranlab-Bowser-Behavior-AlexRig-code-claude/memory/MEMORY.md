# Bowser AlexRig — Claude Memory

## Project
Python port of AlexRig behavioral processing pipeline.
Working dir: `/vol/cortex/cd4/pesaranlab/Bowser_Behavior_AlexRig/code/claude/`
Python env: `source /vol/brains/raid/thalamus_env/bin/activate`
Runner: `p260303_procLoop.py` (day 260220, OUT_SUFFIX='_py')

## Key Architecture
- `proc_pipeline/` — all pipeline modules; `MONKEYDIR` removed from helpers, passed as explicit param
- Every `proc_*` function signature: `(day, rec, monkeydir, out_suffix='')`
- `detect_display_states(day, monkeydir, out_suffix='')`, `save_trials(day, monkeydir, out_suffix='')`
- Only `p260303_procLoop.py` has `MONKEYDIR` hardcoded

## Bugs Fixed (2026-03-04 / 2026-03-05)
See `proc_pipeline/README.md` for full details.

1. **proc_events.py** `_parse_display_events`: `squeeze_me=True` collapses single-element cell arrays
   to strings; fixed by normalising `str → [str]` and scalar float → `np.array([float])`.

2. **proc_eye.py** `_mtfilter`: was using FFT on the full signal (wrong). Now ports `mtfilter.m`/`mtfilt.m`:
   DPSS tapers of length `n=floor(T*Fs)=50`, projection matrix → 100-tap FIR, `np.convolve`, trim
   with `start = N_filt//2 - 1`. Also added `np.interp` NaN-fill before filter call.

3. **proc_saccade.py** `_calc_eye_velocity`: added edge-flattening matching MATLAB's `calcEyeVelocity_v2.m`
   (`vel[:51] = vel[51]`, `vel[-51:] = vel[-52]`).

4. **proc_saccade.py** `_detect_saccade`: no-peaks branch returned early with wrong T1; now returns
   `np.nan, np.nan, max_vel` to match MATLAB's `if isempty(pks)` → always NaN.

5. **helpers.py** `event_match` else-branch: `matched_match` was never assigned (stayed NaN). MATLAB
   initialises `matched_match_events = match_event_times` at start of else branch (line 62). Fixed.

6. **proc_reach.py**: `T1_val != 0` could not distinguish "T1 found at index 0" from "T1 not found".
   Fixed by tracking `T1_found = T1 is not None`.

## Validation Status — day 260220
| Field | MAE | Notes |
|---|---|---|
| StartOn | 0.15 ms | 81 PY-only aborted trials where MATLAB leaves NaN |
| TargsOn/Go/End | 0.27–0.33 ms | clock precision |
| SaccStart | ~2 ms | few outliers at ambiguous velocity peaks |
| Eye trace | 0.01–0.02 deg | over 150 deg range |
| ReachStart/Stop | ❌ | proc_hand wrong scaledhnd for delayed_saccade_touch |

## Outstanding Issues
- **proc_hand.py**: `scaledhnd.dat` wrong for `delayed_saccade_touch`. Python H starts at -132 deg
  (constant), MATLAB starts at -2.4 deg (on-screen position). No-touch sentinel (-100) moves in
  opposite direction. Root cause unknown — likely scaling or sign error in touch transform.
- **StartOn extra values**: 81 PY-only trials (aborted, very short) where Python detects display
  StartOn but MATLAB leaves NaN. MATLAB's `disStartOn=0` for these indicates detection failure.
- **proc_events WARNING**: "unexpected number of trial results" appears every run for all 3 recs.
  Not yet investigated.
