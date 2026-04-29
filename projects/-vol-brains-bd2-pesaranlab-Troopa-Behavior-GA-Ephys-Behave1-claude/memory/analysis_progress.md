# Analysis Progress — Troopa 2025

All scripts in `matlab/mfiles/indie/2025/`. Naming: `mYYMMDD_description.m`.

## Thematic Groups

### 1. Preprocessing & Pipeline
- `m241210_procLoop.m`, `m250107_procJustBehavior.m` — PyTaskCtrl v7 pipeline setup
- `m250114_checkproc.m`, `m250114_fixProcErrors.m` — validation and error correction
- `m250121_procNPClfp.m` — extract Neuropixel continuous LFP
- `m250917_procKilosort.m` — Kilosort4 spike sorting
- `m250922_procIsoClu.m` — IsolationClusters processing
- `m251003_procKilosort_grouped_recs.m` — Kilosort on grouped recordings

### 2. Evoked LFP, MUA & Spectral
- `m250207–m250211_evoked_LFP_for250109.m` — iterative evoked LFP (day 250109)
- `m250220_evoked_LFP_spec.m`, `m250220_evoked_LFP_spec_loop.m` — spectral analysis
- `m250224_evoked_LFP_VEP_depth.m` — VEP by probe depth
- `m250804_evoked_LFP_VEP_check.m`, `m250806_evoked_mu_check.m` — MUA/VEP validation
- `m250810_evoked_mu_dayloop.m`, `m250811_evoked_LFP_saccEP_check.m` — saccade evoked potential
- `m250917_evoked_mu_dayloop.m`, `m250930_stable_merge_evoked_activity.m` — cross-day merging
- `m251006_grouped_evoked_activity.m` — pooled across grouped recordings

### 3. Single-Unit Activity (SUA)
- `m250225_sua_GA_v_DSS_np1/np2.m` — GA vs DSS task comparison (both probes)
- `m250325_sua_np1/np2_target_selectivity.m` — spatial target selectivity
- `m250325_sua_COR_target_selectivity.m` — correct-trial selectivity
- `m250326_sua_np1_target_selective_spatial_map.m` — probe depth map of selective units
- `m250409_sua_np1_reach_history.m` — reach history effects on firing
- `m250606_LIP_selectivity_simple.m`, `m251001_LIP_selectivity_simple.m` — LIP selectivity
- `m250819_LIP_selectivity_fromTarg0.m` — reference-frame analysis
- `m251008_2np_selectivity_simple.m`, `m251016_2np_grouped_selectivity_simple.m` — 2NP summary

### 4. Phase Coupling & Oscillatory Activity
- `m250227_test_phase_precession.m` — phase precession
- `m250228_oscillatory_sua.m` — oscillatory single units
- `m250305_spike_field_lip.m`, `m250305_spike_field_prr.m` — spike-field coupling per area
- `m250327_gamma_np1_target_selectivity.m` — gamma selectivity (NP1)
- `m250408_gamma_np1_target_selectivity.m` — gamma selectivity follow-up

### 5. dPCA (Demixed PCA)
Extensive development from Apr–Dec 2025. Uses SUA firing rates and gamma LFP power.
Key task variables decomposed: target2 identity, reach history, targ2Delay, SSRT.

- `m250401_dPCA_SUA_targ2_reach_history.m` — initial dPCA
- `m250401_dPCA_SUA_targ2_SSRT.m`, `m250401_dPCA_SUA_targ2_targ2Delay.m`
- `m250408_dPCA_gamma_targ2_reach_history.m` — gamma-band dPCA
- `m250409_dPCA_gamma_targ2Delay_SSRT.m`, `m250409_dPCA_SUA_targ2Delay_SSRT.m`
- `m250610_dPCA_SUA_targ2_reach_history.m` — refined
- `m250820_dPCA_SUA_targ2_reach_history.m`
- `m251027_dPCA_SUA_targ2_reach_history.m`
- `m251028_dPCA_SUA_targ2_dynamic_reach_history.m` — dynamic (trial-by-trial) reach history
- `m251029_dPCA_trajectories.m` — trajectory analysis in dPCA space
- `m251030_dPCA_SUA_targ2_dynamic_reach_v2.m` — refined
- `m251112/113/217_dPCA_SUA_targ2_dynamic_reach_v2.m` — most recent iterations

**Finding**: dPCA separates target2 choice, reach history, and timing dimensions in population.
dPCA toolbox lives in `matlab/mfiles/indie/dPCA/` (matlab + python).

### 6. PCA on Firing Rates
- `m250307_num_pcas.m` — optimal PCA components
- `m250611_pca_targets.m`, `m250612_pca_reach_targets_compare.m`
- `m250709_pca_fast_vs_slow.m`, `m250714_pca_fast_vs_slow.m` — fast vs slow reaches
- `m250711_pca_include_fail_trials.m`
- `m250819_pca_reach_targets_compare_v2.m`
- `m251001_pca_reach_targets_compare_PRR.m` — PRR-specific
- `m251013_pca_reach_targets_compare_both_NP.m`, `_grouped.m` — both probes
- `m251021_pca_test_standardization.m`
- `m251112_reach_vs_targs_axes.m`, `m251113_pca_contributions.m`

**Finding**: Target selectivity dominates PC1; reach selectivity on PC2-3. Reach and target subspaces largely orthogonal.

### 7. Decoding
- `m250304_sua_decoding.m`, `m250305_sua_decoding_held_out_trials.m`
- `m250306_sua_decoding_across_sessions.m`
- `m250325_sua_np1_target_decoding_held_out_trials.m`
- `m250304_rate_field.m` — spatial tuning fields

**Finding**: Target identity decoded >80% from population.

### 8. Spike-Field Coherence & Dimensionality
- `m250422/1022_evoked_coher.m` — evoked coherence between probes
- `m250423_spike_field_lip_partitions.m`
- `m250425_spike_field_dimensionality.m`, `m250429_spike_field_dimensionality_cont.m`
- `m250430_coh_v_behavior.m` — coherence vs behavioral outcomes
- `m250501_spike_field_basic.m`
- `m250528_LFP_spec.m`

**Finding**: Alpha/beta coherence peak between areas; changes with task demands.

### 9. Pairwise GLM — Single Probe
- `m250502_pairwise_glm.m`, `m250502_pairwise_glm_ensemble.m`
- `m250505–507_pairwise_glm_infer*.m`
- `m250509_burst_vs_monosynaptic.m`, `m250516_burst_vs_monosynaptic_waveforms.m`
- `m250521_waveform_class_activity/pairs.m`, `m250520_template_map.m`
- `m250522_basic_ACG_CCG_vs_glm.m`, `m250527_cCCG.m`
- `m250620/624_pairwise_glm_infer_single_cluster_stats.m`

### 10. Pairwise + Ensemble GLM — Two Probes (Core Current Work)
- `m250507_pairwise_glm_infer_2np.m` — first 2NP GLM
- `m250514_pairwise_glm_2np.m`, `_trialcovar.m`
- `m250519_pairwise_glm_infer_2np*.m` — predictions & variants
- `m250529_pairwise_glm_infer_2np_trialcovar.m`
- `m250530_cCCG_2np_trialcovar.m`
- `m251007_pairwise_glm_ensemble_estimated_2np_grouped.m`
- `m251103_pairwise_glm_ensemble_2np_infer_coupling.m`
- `m251104_pairwise_glm_ensemble_2np_mdl_compare.m` — model comparison starts
- `m251106_*_AllTrials.m`, `m251106_*_disTarg2On.m` — event-aligned variants
- `m251110_pairwise_glm_ensemble_2np_grouped_infer.m`
- `m251120_*_disTarg2On.m` — refined
- `m251203_*_TargAq.m`, `m251205/209_*_Sacc2Start.m`
- `m251209/210_estimate_2np_grouped_memory.m` — memory/history effects
- `m251211/223_*_disTarg2On_v2.m`
- `m251219_*_StartOn.m`
- Design matrices: `m251120_load_and_save_glm_X.m`, `m251205_load_and_save_X.m`
- Wrapper: `m251210_runglm_wrapper.m`

**Finding**: PRR→LIP excitatory monosynaptic connections via GLM. Ongoing model comparison across events.

### 11. Ensemble Inference
- `m250603_ensemble_infer.m`, `m250604/624_ensemble_infer_partitions.m`
- `m250625_ensemble_infer_GA_cand_partition_1_2.m`
- `m250701_partition_selectivity.m`
- `m251007_ensemble_infer_2np_grouped.m`
- `m251008_pairwise_glm_ensemble_2np_grouped_infer.m`
- `m251110_response_connectivity_map_v2.m` — spatial connectivity maps
- `m250821/823/827_response_connectivity_map.m`

### 12. Neuron Tracking Across Recordings
- `m250922_glm_match.m`, `_part2.m`, `m250923_glm_match_within_rec.m`
- `m250929_estimate_single_cluster.m`, `m250929_get_cluster_recs.m`
- `m250929_merge_across_recs_part2.m`
- `m250930_stable_merge_evoked_activity.m`, `m251001_stable_merge_evoked_activity_lip.m`

**Method**: GLM fingerprint (spike history + connectivity pattern) + waveform similarity.

### 13. Behavioral Analysis
- `m250114_GA_summary.m`, `m250205_behavior_summary_statistics.m`
- `m250716_newGA.m`, `m250808_newGA.m`, `m250910_newGA.m`
- `m250814_getBehaveStats.m`, `m250814_trialcounts.m`
- `m250912_procEyeSaccade.m`, eye upsampling scripts
- `m250916_hold_dur_vs_ssrt.m`
- `m250731_missed_Targ2Saccades.m`, `m250731_probe_slow_saccades.m`
- `m251216_PRR_long_holds.m`, `m251217_GA_targ1.m`
- `m251215_2np_sua_saccade.m`, `m251215_eye_video.m`
