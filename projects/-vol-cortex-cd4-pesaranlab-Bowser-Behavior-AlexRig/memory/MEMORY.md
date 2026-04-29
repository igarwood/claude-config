# Project Memory — Bowser Behavior AlexRig

## MATLAB Figures
- **MATLAB figures must always be visible** — do NOT use `figure('Visible', 'off')`.
- **Headless MATLAB rendering (Xvfb)**: dark backgrounds appear blank (axes interiors white) because OpenGL doesn't fill axes backgrounds without hardware GPU. Fix: add `opengl software;` at the very top of the script (before any figure calls). Also set `set(0, 'DefaultFigureInvertHardcopy', 'off')` and use `drawnow; frame=getframe(fig); imwrite(frame.cdata, out_path)` instead of `print`. Run with `Xvfb :42 -screen 0 1920x1200x24 & DISPLAY=:42 matlab ...`. Still unresolved — TODO next session.

## Rules
- Always produce both Python and MATLAB versions of every analysis script.
- Python scripts must use `matplotlib.use('Agg')` (no display server).

## 260216 Hand Calibration
- Use `.hnd.dat` (NOT `.scaledhnd.dat` — it is double-calibrated and wrong).
- HND_CX=2879, HND_CY=1630, **HND_SX=-0.041** (touchscreen X is MIRRORED), HND_SY=-0.022.
- Non-touch in `.hnd.dat` is raw (0,0). Detect BEFORE calibration (`x_raw==0 & y_raw==0`) and set deg_x=-100 so the downstream `x > -50` filter works correctly. With negative HND_SX, raw (0,0) would calibrate to +118 deg (passes filter) without this fix.
- rec001 eye data is corrupted (H values up to 62071 deg). Put rec001 last in RECS iteration.
