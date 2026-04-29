# Task Color Coding

**Always use this palette when color-coding task types in any plot.**
Uses the Tableau 10 palette — muted, harmonious, distinguishable, print-friendly.

## Fixed Panels
| Panel       | Color      | RGB (0–255)     | Hex       |
|-------------|------------|-----------------|-----------|
| All Trials  | Warm gray  | 186, 176, 172   | `#BAB0AC` |
| Reach Trials| Teal       | 118, 183, 178   | `#76B7B2` |

## Task Types
| Task                        | Label                | Color         | RGB (0–255)   | Hex       |
|-----------------------------|----------------------|---------------|---------------|-----------|
| `simple_touch_task`         | Simple Touch         | Steel blue    | 78, 121, 167  | `#4E79A7` |
| `simple_saccade_touch_task` | Simple Sacc+Touch    | Amber         | 242, 142, 43  | `#F28E2B` |
| `simple_touch_and_look_task`| Simple Touch+Look    | Leaf green    | 89, 161, 79   | `#59A14F` |
| `delayed_saccade`           | Delayed Saccade      | Muted red     | 225, 87, 89   | `#E15759` |
| `delayed_saccade_touch`     | Delayed Sacc+Touch   | Dusty purple  | 176, 122, 161 | `#B07AA1` |
| `delayed_reach_and_saccade` | Delayed Reach+Sacc   | Warm brown    | 156, 117, 95  | `#9C755F` |
| `luminance_reward_selection`| Luminance Reward     | Golden yellow | 237, 201, 72  | `#EDC948` |

## Code Snippets

### MATLAB
```matlab
TASK_COLORS = containers.Map({ ...
    'simple_touch_task',          ...
    'simple_saccade_touch_task',  ...
    'simple_touch_and_look_task', ...
    'delayed_saccade',            ...
    'delayed_saccade_touch',      ...
    'delayed_reach_and_saccade',  ...
    'luminance_reward_selection'}, ...
    {[ 78 121 167]/255, [242 142  43]/255, [ 89 161  79]/255, ...
     [225  87  89]/255, [176 122 161]/255, [156 117  95]/255, ...
     [237 201  72]/255});

TASK_LABELS = containers.Map({ ...
    'simple_touch_task',          ...
    'simple_saccade_touch_task',  ...
    'simple_touch_and_look_task', ...
    'delayed_saccade',            ...
    'delayed_saccade_touch',      ...
    'delayed_reach_and_saccade',  ...
    'luminance_reward_selection'}, ...
    {'Simple Touch', 'Simple Sacc+Touch', 'Simple Touch+Look', ...
     'Delayed Saccade', 'Delayed Sacc+Touch', 'Delayed Reach+Sacc', ...
     'Luminance Reward'});

COLOR_ALL_TRIALS  = [186 176 172]/255;
COLOR_REACH       = [118 183 178]/255;
```

### Python
```python
import numpy as np

TASK_COLORS = {
    'simple_touch_task':          np.array([ 78, 121, 167]) / 255,
    'simple_saccade_touch_task':  np.array([242, 142,  43]) / 255,
    'simple_touch_and_look_task': np.array([ 89, 161,  79]) / 255,
    'delayed_saccade':            np.array([225,  87,  89]) / 255,
    'delayed_saccade_touch':      np.array([176, 122, 161]) / 255,
    'delayed_reach_and_saccade':  np.array([156, 117,  95]) / 255,
    'luminance_reward_selection': np.array([237, 201,  72]) / 255,
}

TASK_LABELS = {
    'simple_touch_task':          'Simple Touch',
    'simple_saccade_touch_task':  'Simple Sacc+Touch',
    'simple_touch_and_look_task': 'Simple Touch+Look',
    'delayed_saccade':            'Delayed Saccade',
    'delayed_saccade_touch':      'Delayed Sacc+Touch',
    'delayed_reach_and_saccade':  'Delayed Reach+Sacc',
    'luminance_reward_selection': 'Luminance Reward',
}

COLOR_ALL_TRIALS = np.array([186, 176, 172]) / 255
COLOR_REACH      = np.array([118, 183, 178]) / 255
```
