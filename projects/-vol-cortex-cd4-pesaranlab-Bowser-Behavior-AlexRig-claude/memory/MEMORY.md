# Bowser Behavior AlexRig - Memory

## Project Structure
- See `CLAUDE.md` in the project root for full details
- Key processing scripts live in `/vol/brains/raid/` (not version controlled)
- MATLAB analysis scripts: `/vol/cortex/cd4/pesaranlab/Bowser_Behavior_AlexRig/matlab/mfiles/indie/`
- Python env: `source /vol/brains/raid/thalamus_env/bin/activate`

## Critical Bugs Found & Fixed
- See [bugs.md](bugs.md) for details

## Session History
- **260211**: No hand data (touchscreen nodes not yet recorded — empty placeholders); no valid fiducial
- **260212**: First day with valid hand data (all recs have hand XY); first day with valid fiducial

## Task Color Coding
- **Always consult [task_summary.md](task_summary.md) when color-coding task types in any plot.**
- Uses Tableau 10 palette. Includes ready-to-paste MATLAB and Python code blocks.

## Hardware / Rig Settings History
- **Before 260225**: Serial touch had a 1s synthetic hold — after the hand left the screen, the last touch position was held for 1 second (and would update if a new position was touched during that window). This means hold durations are unreliable before this date, and many ITI-touch failures are explained by this artifact. Do not interpret hold times from sessions before 260225.

## Data Conventions
- `AllTrials.End` already has `StartOn` subtracted — it IS the trial duration (in ms)
- `dbAlldatabasePyTask.m` subtracts `Events.StartOn` from nearly every timestamp field — if StartOn is NaN, all timestamps in AllTrials become NaN
- `TargetValues` target order varies trial-to-trial — must use `tv.name` ('touch'/'look') not positional index
- `simple_touch_and_look_task` events: only `start_on`, `start_acq`, `success`/`fail` (no `targs_on`, `go`)
- `behav_results` for simple tasks: `touch_target_id`, `gaze_target_id`, `selected_target_id` (success only)

## Naming Conventions
- Analysis scripts: `mYYMMDD_description.m` (MATLAB) / `pYYMMDD_description.py` (Python) where YYMMDD is the creation date

## User Preferences
- Always produce both Python and MATLAB versions of analysis scripts
- User edits code in MATLAB directly — watch for system-reminder diffs showing their changes
- User prefers functions over scripts where possible (e.g. `detect_display_states(day)`)
- User wants stack traces in error messages (function name, line number, file path)
