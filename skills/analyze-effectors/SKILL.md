---
name: analyze-effectors
description: Analyze eye and hand effector data for Bowser AlexRig sessions. Use when the user wants to visualize eye traces, hand reaches, saccade detection, or combined effector summaries for specific recording days/recs.
argument-hint: "<day> [rec] [--eye-only|--hand-only] [--trials 1-10]"
---

# Effector Analysis Skill

You are generating analysis scripts (Python + MATLAB) for eye and hand effector data from the Bowser AlexRig behavioral neuroscience setup, then running them to produce figures.

## Instructions

1. **Parse arguments**: Extract the day (YYMMDD), rec number(s), and any flags from `$ARGUMENTS`.
   - Day is required (e.g., `260212`)
   - Rec defaults to all available recs if not specified
   - `--eye-only` or `--hand-only` restricts analysis
   - `--trials N-M` restricts to specific trial range

2. **Verify data exists** before generating scripts:
   - Day directory: `/vol/cortex/cd4/pesaranlab/Bowser_Behavior_AlexRig/<day>/`
   - Eye data: `rec00X.lp.seye.dat` (2-channel float32, 1000 Hz, H/V in degrees)
   - Hand data: `rec00X.scaledhnd.dat` (2-channel float32, 1000 Hz, X/Y in degrees, -100 = no touch)
   - Events: `rec00X.Events.mat` (timestamps in ms)

3. **Generate BOTH Python and MATLAB scripts** in the effectors directory:
   - `/vol/cortex/cd4/pesaranlab/Bowser_Behavior_AlexRig/claude/effectors/analyze_effectors_<day>_rec<NNN>.py`
   - `/vol/cortex/cd4/pesaranlab/Bowser_Behavior_AlexRig/claude/effectors/analyze_effectors_<day>_rec<NNN>.m`

4. **Run the Python script** to produce figures, saved to the effectors directory.

5. **Report** a summary of findings (trial counts, success rates, effector statistics).

## Data Format Reference

### Eye Data (`rec00X.lp.seye.dat`)
- Flat float32 array, 2 interleaved channels: H (horizontal), V (vertical)
- 1000 Hz sampling rate
- Units: degrees of visual angle
- Load: `data = np.fromfile(path, dtype='float32').reshape(-1, 2)`

### Hand Data (`rec00X.hnd.dat`)
- Flat float32 array, 2 interleaved channels: X, Y
- 1000 Hz sampling rate, session-aligned (same length as eye data)
- Units: **raw touchscreen pixels** (X: 0–3226, Y: 0–1840); `0` = no touch
- Source: Node 3 (TOUCH_SCREEN) in the behave file — calibration transform already applied by thalamus
- Node 2 (SERIAL_TOUCH_SCREEN) is the raw serial stream before the transform; not used directly
- **Zero-fill behaviour**: the touchscreen is event-driven and only sends position updates when the finger moves. procThalamus forward-fills the last known position across gaps so that stable holds do not appear as false hand-off periods. An explicit `(0, 0)` event from the hardware resets the fill and marks genuine hand-off.
- **First valid day**: 260212 (earlier days have empty hnd.dat files — Node 3 was not recording)
- Load: `data = np.fromfile(path, dtype='float32').reshape(-1, 2)`

### Scaled Hand Data (`rec00X.scaledhnd.dat`)
- Flat float32 array, 2 interleaved channels: X, Y
- 1000 Hz sampling rate
- Units: degrees of visual angle (procHand applies the mm→deg calibration); `-100` = no touch
- **Known issue (AlexRig)**: procHand's no-touch threshold (`prctile(hnd, 25) * 0.7`) assumes negative baseline voltages (Behave1 convention). AlexRig pixel values are always ≥ 0, so the threshold evaluates to 0 and nothing is ever flagged as no-touch. As a result, **scaledhnd.dat for AlexRig never contains -100** and no-touch detection is broken. Use `hnd.dat` zeros directly for hand-off detection until procHand is fixed.
- Load: `data = np.fromfile(path, dtype='float32').reshape(-1, 2)`

### Events (`rec00X.Events.mat`)
- Load with `scipy.io.loadmat` (or `hdf5storage` if v7.3)
- Key fields (all in ms):
  - Timing: `StartTrial`, `StartAq`, `TargsOn`, `Go`, `TargAq`, `End`
  - Eye: `SaccStart`, `SaccStop`, `EyeTargetLocation` [N x 2]
  - Hand: `ReachStart`, `ReachStop`, `HandTargetLocation` [N x 2]
  - Task: `PyTaskType`, `Success`, `Trial`

## Task Types and Required Effectors

`PyTaskType` determines which effectors are required. **Always filter by task type before computing effector-specific metrics** (RT, kinematics, scatter) — pooling across task types contaminates results with trials where that effector was not required.

| PyTaskType | Saccade required | Reach required | Notes |
|---|---|---|---|
| `delayed_saccade` | YES | NO | Eye only; hand on start pad during delay |
| `delayed_saccade_touch` | YES | YES | Both; saccade + touch to same target |
| `delayed_reach_and_saccade` | YES | YES | Both; may be dissociated targets |
| `simple_touch_task` | NO | YES | Touch only; no fixation or saccade required |
| `simple_saccade_touch_task` | YES | YES | Simplified version; no delay period |

### Filtering rules
- **Saccade RT** (`SaccStart - Go`): only include trials where saccade is required (`delayed_saccade`, `delayed_saccade_touch`, `delayed_reach_and_saccade`, `simple_saccade_touch_task`)
- **Reach RT** (`ReachStart - Go`): only include trials where reach is required (`delayed_saccade_touch`, `delayed_reach_and_saccade`, `simple_touch_task`, `simple_saccade_touch_task`)
- **ReachStart validity check**: many trials have `ReachStart` set to a fixed timeout value rather than the actual touch onset (a known pipeline artifact). Before plotting reach RT, check that values are not suspiciously clustered at a single integer — if >50% of reach RTs share an identical value, flag it and exclude that cluster.

### Helper (Python)
```python
REQUIRES_SACCADE = {'delayed_saccade', 'delayed_saccade_touch',
                    'delayed_reach_and_saccade', 'simple_saccade_touch_task'}
REQUIRES_REACH   = {'delayed_saccade_touch', 'delayed_reach_and_saccade',
                    'simple_touch_task', 'simple_saccade_touch_task'}

sacc_mask  = np.array([t in REQUIRES_SACCADE for t in ttypes]) & ~np.isnan(sacc_start)
reach_mask = np.array([t in REQUIRES_REACH   for t in ttypes]) & ~np.isnan(reach_start)
```

## Script Requirements

### Python
- Use `matplotlib.use('Agg')` (no display server)
- Activate env: `source /vol/brains/raid/thalamus_env/bin/activate`
- Use `scipy.io.loadmat` for Events
- Save figures as PNG to the effectors directory

### MATLAB
- Use `figure('Visible', 'off')` for all figures
- Use `saveas(fig, 'path.png')` or `print('-dpng', 'path.png')`
- Use `addpath('/vol/brains/raid/analyze/load')` for helper functions
- Can use `loadlpeye(rec_pref, Events, trial, 'Go', [t_start, t_end])` for windowed eye data
- Can use `loadroshnd(rec_pref, Events, trial, 'Go', [t_start, t_end])` for windowed hand data

## Standard Analyses to Include

### Eye Analysis
1. **Eye position trace** — Full-session H and V over time
2. **Trial-aligned eye traces** — Eye position aligned to Go cue, overlaid across trials
3. **Saccade scatter** — Endpoint scatter plot of `EyeTargetLocation` vs actual target positions
4. **Eye velocity profile** — Velocity traces around saccade times (use Savitzky-Golay derivative)

### Hand Analysis
1. **Touch timeline** — Binary touch/no-touch over session. Use `hnd.dat != 0` (not scaledhnd -100, which is broken for AlexRig).
2. **Trial-aligned hand traces** — Hand X/Y aligned to Go cue
3. **Reach scatter** — Endpoint scatter of `HandTargetLocation` vs target positions
4. **Reach kinematics** — Speed profiles around ReachStart

### Combined
1. **Effector comparison** — Overlay eye saccade and hand reach times per trial
2. **Success by effector** — Success rates broken down by task type and required effector
3. **Latency distributions** — Histograms of saccade RT (SaccStart - Go) and reach RT (ReachStart - Go), **filtered by task type** (see Task Types section above) and with ReachStart validity check applied

## Figure Layout

Use a multi-panel figure layout. Suggested arrangement:
- Figure 1: Eye overview (4 panels: trace, trial-aligned, scatter, velocity)
- Figure 2: Hand overview (4 panels: timeline, trial-aligned, scatter, kinematics)
- Figure 3: Combined summary (3 panels: comparison, success rates, latency distributions)

Name output files:
- `effectors_<day>_rec<NNN>_eye.png`
- `effectors_<day>_rec<NNN>_hand.png`
- `effectors_<day>_rec<NNN>_combined.png`
