# Bugs Found & Fixed

## procEvents_patched.m
1. **Fs_rec from wrong source**: Was loading from `recorder_meta.mat` (1000 Hz) but fiducial data is 30x upsampled (30000 Hz). Fixed: load from `experiment.hardware.acquisition(1).samplingrate` (matching `procEvents.m`).

2. **StartOn overwritten to NaN**: When `displayEvents` has valid trialNumbers but empty `eventTimes_in_ms`, the display override block's `else` branch set `StartOn = NaN`. Fix: block is now commented out, line 506 `StartOn = StartTrial` sticks.

3. **Typo crashing simple tasks**: `behave_result_struct` (line 827) should be `behav_result_struct`. Crashed every `simple_touch_and_look_task` trial.

4. **Target2 overwrite for simple tasks**: `presented_targ2_id` check after simple task block overwrote the correct `gaze_target_id`. Fixed: guard with `~contains(trial_type, 'simple')`.

5. **Missing TargsOn for simple tasks**: Simple tasks have no `targs_on` event — targets appear at `start_on`. Added fallback: `TargsOn = StartTrial` for simple tasks.

## m260211_procLoop.m
- Error messages for procEye and procSaccade were mislabeled as "procHand error"
- Error messages lacked stack trace info (function, line, file)

## procThalamus_indie.py + procHand.m — Hand Data Pipeline (fixed)
- **Wrong node**: Was reading Node 3 (TOUCH_SCREEN, pre-transformed). Fixed to Node 2 (SERIAL_TOUCH_SCREEN, raw coordinates).
- **Wrong transform lookup**: Was grabbing first TOUCH_SCREEN node, which could be the vestigial `Touch Screen` node (Source='Touch Picker'). Fixed: filter for `Source == 'Node 2'`.
- **Output format**: procThalamus now saves `serialhnd.mat` (timestamps + X, Y) in `bag/mat/`. The `.hnd.dat` flat binary is produced by procHand.m, not procThalamus.
- **procHand.m**: Reads `serialhnd.mat`, applies `w_drift_ros` clock alignment, interpolates to 1ms grid (`interp1(...,'previous')`), applies touch transform M to mm then degrees (400mm eye-screen dist). `notouch_val=[0;0]` for serial touch. Saves `.hnd.dat` and `.scaledhnd.dat`.

## 260211 Data
- Fiducial data was stored at 30000 Hz but `recorder_meta.mat` says `Fs_rec = 1000`. Root cause: 30x upsample was added to `procThalamus_indie.py` after 260210 was processed but `recorder_meta` wasn't updated. Fix: use `experiment.mat` for Fs_rec instead.
