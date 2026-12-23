# Leakage-Free Passive Wireless Intrusion Detection for Evil Twin and Captive Portal Attacks

## Overview

This repository contains the implementation and SHA-256 hash-verified reproducibility artifacts for a passive IEEE 802.11 Wireless Intrusion Detection System (WIDS) targeting Deauthentication, Evil Twin, and Captive Portal (`Website_spoofing`) attacks on the AWID3 benchmark. The pipeline eliminates temporal burst leakage via chronological 20-block splitting with 2.0-second guard gaps, locks operational False Positive Rate (FPR) thresholds strictly on validation data, and stress-tests passive detection under stealth feature-masking ablations.

## System Architecture

```mermaid
flowchart TD
    A["AWID3 Raw Captures<br/>Deauth · Evil_Twin · Website_spoofing<br/>8,073,742 frames | 254 columns"]
    B["Leakage Filtering (NB01)<br/>Strip 18 ID/MAC cols · Drop 176 >90% missing<br/>→ 58 Passive Features (2 Deauth, 13 Radiotap/RF)"]
    C["Chronological 20-Block Split & Windowing (NB01)<br/>2.0s symmetric guard gaps · 60/20/20 Train/Val/Test<br/>→ 5,219 non-overlapping 0.1s windows (93 features)"]
    
    A --> B --> C
    
    subgraph TRAIN["Training & Chronological 5-Block OOF Fusion (NB03)"]
        direction TB
        P["Train-Only Preprocessing<br/>Median Imputation + Z-Score Scaling"]
        MA["Model A+ (Supervised)<br/>4-Class Windowed LightGBM<br/>+ 5-Block OOF Platt Calibration"]
        MB["Model B (Unsupervised)<br/>Isolation Forest (2,860 Normal windows only)<br/>+ Median / Q95 Normalization"]
        FUS["OOF Score Fusion Meta-Learner<br/>L2 Logistic Regression (C=1.0, balanced)<br/>Inputs: 4 OOF Class Probs + OOF IsoScore"]
        P --> MA --> FUS
        P --> MB --> FUS
    end
    
    C -->|"Train (3,296 windows)"| P
    
    VAL["Validation Threshold Locking (NB03)<br/>Lock τ_b on 614 pooled Val Normal windows<br/>(0.1%, 0.5%, 1.0% FPR) → Freeze Bundle"]
    C -->|"Val (812 windows)"| VAL
    FUS --> VAL
    
    subgraph EVAL["Single-Shot Locked Test & Audits (NB04 / NB05)"]
        direction LR
        RQ2["RQ2: Locked Test (N=1,111)<br/>0.9920 PR-AUC · 83.57% Recall @ 0.55% FPR<br/>(+29.47 pp vs. LGBM, p = 3.95e-14)"]
        RQ3["RQ3: Stealth Ablations<br/>No-Deauth 'Flash': +1.93 pp<br/>No-Radiotap / RF: −36.23 pp"]
        LAT["Edge Latency & Reproducibility<br/>22.55 ms P95 (1-core CPU)<br/>SHA-256 Verified Bundle (31 files)"]
    end
    
    C -->|"Untouched Test (1,111 windows)"| EVAL
    VAL -->|"frozen_models_v1.pkl<br/>locked_thresholds_v1.json"| EVAL
```

## Key Contributions

- **Temporal Leakage Audit (RQ1):** Quantifies that random 5-fold packet-level cross-validation inflates frame-level LightGBM PR-AUC by **+0.1003** and Recall at 0.5% FPR by **+0.2176** compared to chronological 20-block splitting.
- **Alarm-Budgeted OOF Score Fusion (RQ2):** Achieves **0.9920 PR-AUC** and **83.57% Recall** at **0.55% realized test FPR** (N = 1,111 locked test windows), outperforming standalone windowed LightGBM (54.11%) by **+29.47 percentage points** (exact two-sided McNemar p = 3.95 × 10⁻¹⁴).
- **Stealth & RF-Dependency Stress Testing (RQ3):** Demonstrates resilience to deauthentication-free ("Flash") attacks (**+1.93 pp** recall at 0.55% FPR) but exposes a **−36.23 pp** recall collapse when physical-layer Radiotap/RF features are masked, motivating layered defense with IEEE 802.11w, VLAN segmentation, and FIDO2/WebAuthn.
- **Real-Time Edge Viability:** Verified single-core CPU latency well within 100 ms windows (**3.51 ms P95** for standalone LightGBM; **22.55 ms P95** for OOF Score Fusion).

## Project Structure

```
.
├── NB01_data_audit_and_splits.ipynb             # Schema audit, leakage filtering, 20-block chronological splits
├── NB02_baselines_and_leakage_audit.ipynb       # Baselines (0a, 0b, Model A) and RQ1 leakage audit
├── NB03_proposed_models_and_val_tuning.ipynb    # Model A+, Model B, OOF Score Fusion, validation threshold locking
├── NB04_locked_test_and_stealth_ablations.ipynb # Single-shot locked test (RQ2), stealth ablations (RQ3), latency & seeds
├── NB05_evidence_figures_and_tables.ipynb       # Publication figures, CSV tables, and SHA-256 bundle verification
├── figures/                                     # Publication figures (300 DPI PNG & vector SVG)
│   ├── fig1_rq1_leakage_inflation.*
│   ├── fig2_rq2_pr_curves_and_fpr_recall.*
│   ├── fig3_rq2_confusion_matrices.*
│   └── fig4_rq3_stealth_degradation.*
└── tables/                                      # Publication tables (CSV)
    ├── table1_dataset_and_splits.csv
    ├── table2_rq1_leakage_audit.csv
    ├── table3_rq2_locked_test_comparison.csv
    ├── table4_rq3_stealth_ablations.csv
    └── table5_latency_and_seeds.csv
```

## Methodology

### Dataset & Access

- **Source:** AWID3 (Aegean Wi-Fi Intrusion Dataset v3), officially distributed by the University of the Aegean for academic research upon request; accessed in `NB01` via the public Kaggle mirror (`suumia/awid3-dataset`).
- **Attack Scenarios:** `Deauth`, `Evil_Twin`, and `Website_spoofing` (Captive Portal).
- **Scale:** **8,073,742** raw IEEE 802.11 frames across 163 CSV partitions and 254 common columns.
- **Leakage Filtering:** Stripped **18** identifier/hardware-address columns (MACs, BSSIDs, IPs, SSIDs, `radiotap.mactime`) and dropped **176** columns exceeding 90% missingness, retaining **58 passive features** (2 `wlan.fc.type/subtype` and 13 Radiotap/RF features).
- **Windowing:** Aggregated into **5,219 non-overlapping 0.1-second (100 ms) windows** with **93 window-level features**.

### Chronological 20-Block Splits

Each capture is partitioned into **20 contiguous, equal-duration chronological blocks** separated by **2.0-second symmetric guard gaps** (1.0 s per side) to eliminate burst-level boundary leakage. Preserving chronological order within normal-only and attack-active blocks, blocks are assigned **60% train / 20% validation / 20% test**:

| Capture | Raw Frames | Train Windows | Val Windows | Test Windows | Total Windows |
|---------|------------|---------------|-------------|--------------|---------------|
| Deauth | 1,626,469 | 2,264 (2,152/112) | 523 (495/28) | 517 (487/30) | 3,304 |
| Evil_Twin | 3,778,706 | 681 (426/255) | 173 (90/83) | 476 (388/88) | 1,330 |
| Website_spoofing | 2,668,567 | 351 (282/69) | 116 (29/87) | 118 (29/89) | 585 |
| **Pooled Total** | **8,073,742** | **3,296 (2,860/436)** | **812 (614/198)** | **1,111 (904/207)** | **5,219** |

### Models

**Baselines (Validation):**
- **Baseline 0a:** Univariate `wlan.fc.subtype_mean` heuristic
- **Baseline 0b:** L2-regularized Logistic Regression (C = 0.01, balanced class weights)
- **Model A:** Frame-level LightGBM aggregated to 0.1 s windows via maximum frame probability

**Proposed Detectors:**
- **Model A+:** 4-class windowed LightGBM (`Normal`, `Deauth`, `Evil_Twin`, `Website_spoofing`) with logit-transformed Platt calibration via 5-block chronological out-of-fold (OOF) predictions
- **Model B:** Unsupervised Isolation Forest trained exclusively on the 2,860 `Normal` training windows and normalized using training-normal median and 95th percentile
- **OOF Score Fusion:** L2 Logistic Regression meta-learner (C = 1.0, balanced) combining Model A+'s 4-class OOF probabilities with Model B's normalized OOF anomaly score under validation-locked FPR thresholds (614 pooled val Normal windows)

## Key Results

### RQ1: Temporal Leakage Inflation

![Temporal Leakage Impact](figures/fig1_rq1_leakage_inflation.png)

Comparing identical frame-level LightGBM models under random 5-fold CV versus chronological 20-block splitting:

- **PR-AUC Inflation:** +0.1003 (0.9999 vs. 0.8996)
- **Recall @ 0.5% FPR Inflation:** +0.2176 (0.9998 vs. 0.7822)
- **Macro-F1 Inflation:** +0.0573 (0.9775 vs. 0.9203)

### RQ2: Locked Test Performance (N = 1,111 Windows)

![PR Curves and Performance](figures/fig2_rq2_pr_curves_and_fpr_recall.png)

Single-shot evaluation on the untouched held-out test set using frozen models and validation-locked thresholds:

| Model | PR-AUC [95% CI] | Recall @ 0.5% FPR [95% CI] | Realized Test FPR | Macro-F1 @ 0.5% |
|-------|-----------------|----------------------------|-------------------|-----------------|
| Model A+ (Windowed LightGBM) | 0.9872 [0.9715, 1.0000] | 54.11% [47.37%, 60.70%] | 0.33% (3/904) | 0.8220 |
| Model B (Isolation Forest) | 0.7578 [0.6944, 0.8294] | 1.45% [0.00%, 3.16%] | 0.44% (4/904) | 0.4622 |
| **OOF Score Fusion (A+ & B)** | **0.9920 [0.9844, 0.9979]** | **83.57% [78.15%, 88.43%]** | **0.55% (5/904)** | **0.9387** |

**Key Findings:**
- **Paired Overlap (207 Attack Windows):** 106 detected by both, 67 recovered exclusively by OOF Fusion, 6 exclusively by Model A+, and 28 missed by both (exact two-sided McNemar p = 3.95 × 10⁻¹⁴).
- **Per-Class Binary Detection (OOF Fusion @ 0.5% FPR):** `Evil_Twin` **97.7%** (86/88), `Deauth` **80.0%** (24/30), `Website_spoofing` **70.8%** (63/89).

### RQ3: Stealth Attack Stress Tests (Locked 0.5% FPR)

![Stealth Degradation Analysis](figures/fig4_rq3_stealth_degradation.png)

| Model | Full Passive | No-Deauth "Flash" | No-Radiotap/RF |
|-------|--------------|-------------------|----------------|
| Model A+ | 54.11% / 0.33% | 55.56% (+1.45 pp) / 0.33% | 14.49% (−39.61 pp) / 0.00% |
| Model B | 1.45% / 0.44% | 2.90% (+1.45 pp) / 0.44% | 1.45% (0.00 pp) / 0.00% |
| **OOF Fusion** | **83.57% / 0.55%** | **85.51% (+1.93 pp) / 0.55%** | **47.34% (−36.23 pp) / 0.00%** |

**Key Finding:** Passive WIDS survives deauthentication suppression ("Flash" Evil Twins) without recall loss, but masking physical-layer Radiotap/RF features collapses recall by 36.23–39.61 percentage points—confirming that passive WIDS must be paired with IEEE 802.11w, VLAN segmentation, and FIDO2/WebAuthn authentication.

## Performance Characteristics

**Latency (Single-Core CPU, per 0.1s window):**
- Model A+: Median 2.364 ms, P95 3.512 ms
- OOF Fusion: Median 16.548 ms, P95 22.547 ms

**Stability:** 3-seed evaluation (seeds 42, 100, 2026) shows PR-AUC stability: 0.9872 ± 0.0000

## Reproducibility

### Reference Environment

- **OS / CPU:** Linux 6.6.159+ (x86_64), Intel Xeon CPU @ 2.20 GHz
- **Python:** 3.13.18
- **Packages:** `numpy==2.4.6`, `pandas==2.2.3`, `scikit-learn==1.6.1`, `lightgbm==4.6.0`, `pyarrow==23.0.1`, `joblib==1.6.0`, `matplotlib==3.10.0`

### Pinned Configuration

- `config_version = "v1.1"`
- `data_version = "awid3_subset_v2"`
- `SEED = 42`

### Execution Order

Run the five self-auditing notebooks sequentially (each verifies upstream SHA-256 hashes before executing):

1. `NB01_data_audit_and_splits.ipynb` — Dataset audit, leakage filtering, and 20-block chronological splits
2. `NB02_baselines_and_leakage_audit.ipynb` — Baselines and RQ1 temporal-leakage audit
3. `NB03_proposed_models_and_val_tuning.ipynb` — Model A+, Model B, OOF Fusion, and validation threshold locking
4. `NB04_locked_test_and_stealth_ablations.ipynb` — Single-shot locked test (RQ2), stealth ablations (RQ3), latency, and seed stability
5. `NB05_evidence_figures_and_tables.ipynb` — Publication figures, CSV tables, and evidence bundle export

## Citation

If you use this code or experimental protocol, please cite:

```bibtex
@article{bulti2026passivewids,
  title   = {Leakage-Free Passive Wireless Intrusion Detection for Evil Twin and Captive Portal Attacks: Out-of-Fold Score Fusion, Operational False-Alarm Budgets, and Stealth Stress Testing on AWID3},
  author  = {Bulti, Dule Abera},
  year    = {2026},
  note    = {Manuscript under review}
}
```

## License

MIT License (code and reproducibility scripts). Raw AWID3 captures remain subject to the University of the Aegean's dataset license terms.

## Contact

**Dule Abera Bulti** — Master of Informatics (Data Science), Universitas Nusa Putra

ORCID: [0009-0000-8303-051X](https://orcid.org/0009-0000-8303-051X) | GitHub: [@duleab](https://github.com/duleab)

For questions or issues, please open a GitHub issue in this repository.

## Acknowledgments

This research utilizes the AWID3 dataset created by Chatzoglou, Kambourakis, and Kolias (University of the Aegean).
