# Troopa Project Memory

## Critical Data Rules
- **NEVER delete X files** (`*_X_StartOn.mat` etc.) — take hours to build
- **NEVER delete model files** (`*_pairwise_ensemble_glm_*.mat`) — take hours to compute

## MATLAB Conventions
- Underscores in title/sgtitle strings (e.g. `rec_str = '006_007_008'`) get rendered as subscripts by MATLAB's TeX interpreter. Always add `'Interpreter','none'` to any title/sgtitle/xlabel/ylabel call that includes variable strings containing underscores.

## Key Files Created
- `CLAUDE.md` — project guide (naming conventions, pipeline, rig info, pesaranlab skills)
- `task_summary.md` — full task type reference (copied from Bowser + Troopa tasks added)
- See `analysis_progress.md` for full 2025 analysis history

## Task Landscape
Primary tasks in this project (see task_summary.md for full details):
- **`gaze_anchoring_fast`** — the main task: hand+eye reach targ1, then eye saccades to targ2 while hand holds targ1 (gaze-anchoring paradigm)
- **`doublestep_saccade_and_touch_sequence`** — hand holds start throughout; eye: fixates periph during delay → returns to center at Go → saccades to targ2
- **`doublestep_saccade_fast`** — eye-only double-step; touch prohibited
- **`delayed_saccade_touch`** — hand holds start, eye moves to periph at Go
- Calibration tasks (`calibrate_eye_saccade`, `calibrate_eye_reach`) used occasionally

## Data
- 16 recording days with Trials.mat: 241206 through 250908
- All data: MT = IPL_SPL_Neuropixel (two Neuropixels probes, IPL and SPL)
- NP1 = PRR (reach-selective, parietal reach region); NP2 = LIP (saccade/gaze-selective)
- Days 250829, 250905: only 1 probe (Ch=2880 instead of 5760)
- Primary analysis day: **250730** (15 recordings, most extensively analyzed)
- Task source code: `/vol/cortex/cd4/pesaranlab/Bowser_Behavior_AlexRig/Thalamus/thalamus/task_controller/`

## Analysis State (as of Dec 2025)
All scripts in `matlab/mfiles/indie/2025/`. See `analysis_progress.md` for full details.

**What has been done:**
- Full preprocessing pipeline (procThalamus, procEvents, procEye, procHand, procSaccade, Kilosort4)
- Evoked LFP, MUA, VEP depth profiles across multiple days
- SUA characterization: target selectivity, reach history, GA vs DSS comparison, waveform classification
- Phase coupling of spikes to LFP; oscillatory SUA
- **dPCA**: SUA and gamma, aligned to targ2/reach/SSRT/targ2Delay — extensively developed (Apr–Dec 2025)
- PCA on firing rates: target, reach, fast/slow, both probes
- Decoding: target identity from population (>80%), cross-session
- Spike-field coherence (LIP and PRR), dimensionality of spike-field coupling
- **Pairwise GLM**: single-probe and two-probe, monosynaptic connectivity, CCG/cCCG comparison
- **Ensemble GLM**: multi-neuron input effects, partitioned analysis, 2NP grouped
- Neuron tracking across recordings: GLM fingerprinting + waveform similarity
- Stable merged evoked activity across sessions

**Current/most recent focus (Mar 2026):**
- Full 2NP pairwise ensemble GLM (all 4 pair types) — speed overhaul
- `fitglm_mem` fixed to include leftover chunk
- `fitglm_mem_pairwise_batch` (new): reads matfile once per chunk per IRLS iteration across all n_drop pairwise models simultaneously (~n_drop× speedup); MaxIter=5 (warm-started); per-chunk progress printing
- `m260310_pairwise_glm_ensemble_estimate_2np_full` — uses batch function, saves to v5.mat
- `m260310_pairwise_glm_ensemble_2np_chunked` + `m260310_pairwise_glm_wrapper` — splits iCl_a into 5 chunks for parallel MATLAB sessions; chunk-specific save files; restart logic preserved
- `m260310_merge_pairwise_chunks` — merges 5 chunk files into v5_merged.mat, deletes chunk files
- `m260310_compare_pairwise_v4_v5` — comparison script for iCl_a=1 between sequential (v4) and batch (v5)
- Bottleneck is compute (matrix multiplies), not I/O — chunk size does not help
- Each iCl_a pairwise batch takes ~145 min; n_chunks=5 uses ~20% RAM → can scale to more chunks

## Key Findings
- NP1 (PRR): reach-selective; NP2 (LIP): saccade/gaze-selective
- Reach subspace and target subspace are largely orthogonal in PCA
- PRR→LIP excitatory monosynaptic connections identified via GLM
- Strong target selectivity; reach history (previous trial) modulates firing
- Ensemble decodes target (>80%) and predicts reaction time
- Alpha/beta coherence between areas; some units phase-locked to LFP
- dPCA separates target2 choice, reach history, and timing components

## Active Runs (as of 2026-03-10)
- 5 pairwise GLM sessions launched for day 250730, recs 006_007_008
- All 5 chunks now running the chunked script, saving to `_v5_chunk{N}.mat`. Merge script is uniform.
- **On session start: prompt user to check whether any sessions need attention.**
- 5 concurrent sessions uses ~20% of memory allocation — can likely run more chunks (e.g. 10+) in the future if needed

## Python Environment
`source /vol/brains/raid/thalamus_env/bin/activate` (has scipy, numpy, etc.)

## MCP / Tools
- [feedback_mcp_server.md](feedback_mcp_server.md) — analyze MCP server should not connect automatically; user initiates manually

## GLM / Launch
- [feedback_glm_launch.md](feedback_glm_launch.md) — use `./launch_pairwise_glm.sh` (shell script), not the MATLAB wrapper

## Script Conventions
- [feedback_dataset_selector.md](feedback_dataset_selector.md) — always use dataset selector table at top of scripts; never hardcode a single day/rec_group

## Server / Memory
- [feedback_matlab_ram.md](feedback_matlab_ram.md) — MATLAB retains RAM after `clear`; idle desktop sessions can hold tens of GB until the PID is killed

## Performance
- [feedback_dgemm_batch.md](feedback_dgemm_batch.md) — batch GLM predictions across units using zero-padded beta matrices + single DGEMM per chunk; reduced TRT chunk time from ~160s to a few seconds

## Git
- [feedback_git_commits.md](feedback_git_commits.md) — do not add Claude as co-author on commits

## Behavioral Rules
- [feedback_delete_confirmation.md](feedback_delete_confirmation.md) — always require user confirmation before including any file deletion commands in scripts or code
- [feedback_priors.md](feedback_priors.md) — never add priors/regularization to models without explicit approval; scientific justification required, not computational convenience
- [feedback_no_clipping.md](feedback_no_clipping.md) — never clip eta or intermediate variables in GLM-HMM code; use softplus for stability; only approved parameter-level bounds (g±20, sigma≥1e-3) are permitted
