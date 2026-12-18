# Project: Breast cancer progression prediction

__TL;DR__ A survival modeling + domain-shift modeling project, aim at predicting the breast cancer progression during the treatment. 

__Brief summay__: 
- A machine learning pipeline and survival analysis framework predicting whether and when advanced breast cancer progresses—and identifying key clinical drivers—using only patient data from the first 99 days of treatment.
- Built to handle real-world longitudinal oncology data and cross-study domain shift between an observational registry (`STUDYTYPE = 2`) and an interventional clinical trial (`STUDYTYPE = 1`).

🎯 __Problem Statement & Clinical Context__

In oncology trials and real-world registries, early indicators of treatment response, tolerability, and quality-of-life trajectory can inform long-term progression-free survival (PFS).
- Landmark Risk Set: All patients remained progression-free and under observation past Day 99 (PROGRESSDAY > 99), and all input features are strictly capped at <= 99 days from Baseline (Day 0) to prevent lookahead leakage.
- Targets:
  - PROGRESS: Event indicator (1 = documented progression, 0 = right-censored).
  - PROGRESSDAY: Days from Baseline to progression or censoring (> 99).
- Evaluation: Risk score ranking (prediction), where higher scores correspond to shorter expected PFS (evaluated via Harrell's/Uno's C-index and time-dependent survival metrics).


__Dataset__
- Two patient level datasets (`train.csv` and `test.csv`), containing information such as Demographics, staging (STAGEINIT/STAGEBSL), receptor status, metastatic sites, MedDRA SAE/CTCAE counts, ATC concomitant meds, and combination therapies.
- Four Longitudinal datasets, containing information about vital signs, ECOG performance status, 12-lead ECG intervals, patient-reported QoL
- Three datasets containing prior information about:
  - systemic therapies, settings, best response, and discontinuation reason.
  - radiotherapy courses and irradiated anatomical sites.
  - surgeries and post-surgical residual disease status.
