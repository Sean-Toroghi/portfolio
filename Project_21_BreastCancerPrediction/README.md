# Project: Breast cancer progression prediction

__TL;DR__ A survival modeling + domain-shift modeling project, aim at predicting the breast cancer progression during the treatment. 

__Brief summay__: 
- A machine learning pipeline and survival analysis framework predicting whether and when advanced breast cancer progresses—and identifying key clinical drivers—using only patient data from the first 99 days of treatment.
- Built to handle real-world longitudinal oncology data and cross-study domain shift between an observational registry (`STUDYTYPE = 2`) and an interventional clinical trial (`STUDYTYPE = 1`).

__🎯 Problem Statement & Clinical Context__

In oncology trials and real-world registries, early indicators of treatment response, tolerability, and quality-of-life trajectory can inform long-term progression-free survival (PFS).
- Landmark Risk Set: All patients remained progression-free and under observation past Day 99 (PROGRESSDAY > 99), and all input features are strictly capped at <= 99 days from Baseline (Day 0) to prevent lookahead leakage.
- Targets:
  - PROGRESS: Event indicator (1 = documented progression, 0 = right-censored).
  - PROGRESSDAY: Days from Baseline to progression or censoring (> 99).
- Evaluation: Risk score ranking (prediction), where higher scores correspond to shorter expected PFS (evaluated via Harrell's/Uno's C-index and time-dependent survival metrics).


__📑Dataset__
- Two patient level datasets (`train.csv` and `test.csv`), containing information such as Demographics, staging (STAGEINIT/STAGEBSL), receptor status, metastatic sites, MedDRA SAE/CTCAE counts, ATC concomitant meds, and combination therapies.
- Four Longitudinal datasets, containing information about vital signs, ECOG performance status, 12-lead ECG intervals, patient-reported QoL
- Three datasets containing prior information about:
  - systemic therapies, settings, best response, and discontinuation reason.
  - radiotherapy courses and irradiated anatomical sites.
  - surgeries and post-surgical residual disease status.


__⚠️ Challenge: domain shift across study types:__
- Training set contains exclusively observational registry patients (`STUDYTYPE = 2`).
- Inference needs to be done on a real-world test set that contains a mix of observational (`STUDYTYPE = 2`) and interventional clinical trial patients (`STUDYTYPE = 1`).

__🥇Model development strategies__
- Alias Column Filtering: Columns that are all-zero or all-NaN in train.csv (such as THERAPY5 and 59 other STUDYTYPE = 1 alias features) are detected dynamically and excluded from modeling to prevent undefined weights or spurious splits.
- Systematic Missingness Guard: QRSINTERV and PRINTERV in ECG.csv are always missing for STUDYTYPE = 1 and are explicitly excluded so models cannot use missingness as a proxy for study type.
- Uncoded SAE Flags: Patients with SAECOUNT > 0 whose MedDRA SOC/HLG terms were pruned during de-identification are captured via an explicit SAE_UNCODED_POSITIVE_FLAG.
- Rerun-Safe Dynamic I/O: No hardcoded row counts, IDs, or table assumptions—runs identically on the 6-row synthetic schema test set and the full hidden rerun cohort.


__🧠 Modeling Approach__
- Leakage-Free Feature Engineering:
  - All longitudinal rows are filtered to <= 99 days prior to aggregation.
  - Extracted temporal summaries: mean, std, min, max, first, last, delta (last - first), and recency (99 - last_day).
  - Derived clinical proxies: BMI trajectory and outlier-clipped QTCFTIME (with an extreme-value flag).
- Validation Strategy:
  - 5-Fold Event-and-Time-Quantile Stratified K-Fold to maintain balanced censoring rates and follow-up durations across folds.
- Survival Ensemble:
  - Penalized Cox Proportional Hazards (CoxPHSurvivalAnalysis) for interpretable linear log-hazard drivers.
  - Gradient Boosted Survival Analysis (GradientBoostingSurvivalAnalysis) for nonlinear interactions.
  - Random Survival Forest (RandomSurvivalForest) for variance reduction.
  - Rank-averaged ensemble predictions for scale-invariant risk ranking.
- Driver Analysis:
  - Top positive/negative hazard drivers extracted from out-of-fold penalized Cox coefficients alongside estimated median PFS correlation checks.

---
## Key Engineering Highlights

* **Domain-Shift Hardening (`STUDYTYPE=2` → `STUDYTYPE=1 & 2`):**
  * Training contains only observational registry records (`STUDYTYPE=2`), while test data mixes registry and interventional trial (`STUDYTYPE=1`) cohorts.
  * Explicitly strips `STUDYTYPE` and study-alias columns (`STUDY_*`, train-zero/constant columns—filtering **291 → 231** static features before in-fold pruning).
  * Clips physiological outliers (e.g., `QTCFTIME` to `[250, 650]`) and encodes per-visit missingness fractions rather than relying on fragile trial-specific visit cadence.
* **Leakage-Free In-Fold Pipeline:**
  * All imputers, scalers, sequence normalizers, and **Top-K Spearman static feature selection (`K=64`)** are fit strictly inside each fold of a **5-fold Stratified CV** (stratified on event status × survival-time quartiles).
* **Multi-Variant × Multi-Seed GRU Architecture:**
  * **3 complementary GRU variants × 3 seeds each** (45 total models averaged in rank space):
    * **`attn_gru`:** Event-level GRU with additive temporal attention pooling + last-valid-token concatenation + static residual skip.
    * **`coarse_gru`:** Protocol-agnostic summary GRU over 3 coarse time windows (`[<=0d, 1–49d, 50–99d]`) to stay resilient under shifted trial visit schedules.
    * **`res_gru`:** Compact regularized GRU with a direct L2-regularized linear skip path from static features to hazard logits as a safe fallback for sparse sequences.
* **Discrete-Time Survival Objective:**
  * Joint loss combining **censored binary cross-entropy (NLL)** across 8 quantile time bins, **second-difference log-hazard smoothness**, and **softplus pairwise ranking loss**.
* **Production & Rerun Safety:**
  * Decoupled `DATA_ROOT` (read-only mount) and `OUTPUT_DIR` (writable artifacts).
  * Dual-T4 `nn.DataParallel` training with clean `unwrap_model` checkpointing, `tqdm` monitoring, cosine LR annealing, and strict `USUBJID` alignment assertions.
 
---


## Architecture Flow

```text
Longitudinal CSVs (<= Day 99)                 Static Baseline CSV
  [VS, ECOG, ECG, QS1, QS2]                 [STUDYTYPE & Aliases Stripped]
            │                                            │
   ┌────────┴────────┐                         In-Fold Top-K Pruning
   │                 │                         + Median Impute / Scale
Event-Level     Coarse Windows                           │
Seq (N,64,22)   (N,3,38)                                 │
   │                 │                                   │
   ├─► attn_gru ─────┤                                   │
   ├─► res_gru  ─────┼──► Fusion + Static Residual Skip ─┘
   └─► coarse_gru ───┘               │
                                     ▼
                       8-Bin Discrete-Time Hazards
                       S(t_k) = ∏ (1 - h_j)
                       Risk = -mean(S(t_k))
                                     │
                                     ▼
                     Rank-Normalized Blending
              (Multi-GRU + CoxPH + GBSurvival + RSF)
```

---

## Results & Progression

| Model / Stage | Features / Setup | OOF Harrell C-index | Notes |
| :--- | :--- | :---: | :--- |
| Initial Deep Temporal Baseline | 231 static + 1× GRU (`mean pool`, 1 seed) | **0.5870** | Baseline proof-of-concept |
| Multi-GRU Ensemble | Top-64 in-fold static + 3 GRU variants × 3 seeds | *Run pending* | Adds `attn_gru`, `coarse_gru`, `res_gru` |
| Final Rank Blend | `CoxPH` + `GBSurvival` + `RSF` + `temporal_deep` | *Run pending* | Optimized via OOF rank-grid search |


---

 

---

## Tech Stack

`Python` • `PyTorch` • `scikit-survival` • `scikit-learn` • `NumPy` • `Pandas` • `SciPy`  
