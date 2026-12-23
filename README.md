# Leakage-Free Passive Wireless Intrusion Detection for Evil Twin and Captive Portal Attacks

## Overview

This repository contains the complete implementation and reproducible research artifacts for a passive wireless intrusion detection system (WIDS) designed to detect Evil Twin and Captive Portal attacks. The project addresses critical temporal data leakage issues in prior work and demonstrates a leakage-free evaluation methodology.

## Key Contributions

- **Temporal Leakage Audit (RQ1)**: Demonstrates that random cross-validation inflates performance metrics by up to 21.76% compared to chronological splits
- **High-Performance Detection (RQ2)**: Achieves 83.57% recall at 0.5% FPR on locked test data using ensemble methods
- **Stealth Attack Analysis (RQ3)**: Evaluates model robustness against attackers who suppress deauthentication frames or RF signatures

## Project Structure

```
.
├── NB01_data_audit_and_splits.ipynb          # Data preprocessing and chronological splits
├── NB02_baselines_and_leakage_audit.ipynb    # Baseline models and RQ1 leakage analysis
├── NB03_proposed_models_and_val_tuning.ipynb # Advanced models and threshold calibration
├── NB04_locked_test_and_stealth_ablations.ipynb # Final evaluation and RQ3 ablations
├── NB05_evidence_figures_and_tables.ipynb    # Publication-ready visualizations
├── figures/                                   # Generated figures (PNG & SVG)
│   ├── fig1_rq1_leakage_inflation.*
│   ├── fig2_rq2_pr_curves_and_fpr_recall.*
│   ├── fig3_rq2_confusion_matrices.*
│   └── fig4_rq3_stealth_degradation.*
└── tables/                                    # Results tables (CSV)
    ├── table1_dataset_and_splits.csv
    ├── table2_rq1_leakage_audit.csv
    ├── table3_rq2_locked_test_comparison.csv
    ├── table4_rq3_stealth_ablations.csv
    └── table5_latency_and_seeds.csv
```

## Methodology

### Dataset
- **Source**: AWID3 (Aegean WiFi Intrusion Dataset v3)
- **Attack Types**: Deauthentication, Evil Twin, Website Spoofing (Captive Portal)
- **Total Frames**: 8,073,742 raw 802.11 frames
- **Windows**: 4,219 non-overlapping 2-second windows

### Data Splits
Strict chronological 70/15/15 train/validation/test splits to prevent temporal leakage:

| Capture | Raw Frames | Train Windows | Val Windows | Test Windows |
|---------|------------|---------------|-------------|--------------|
| Deauth | 1,626,469 | 2,264 | 523 | 517 |
| Evil Twin | 3,778,706 | 681 | 173 | 476 |
| Website Spoofing | 2,668,567 | 351 | 116 | 118 |

### Models

**Baseline Models:**
- **Baseline 0a**: Deauth-rate heuristic (rule-based)
- **Baseline 0b**: L2 Logistic Regression
- **Model A**: Frame-level LightGBM

**Proposed Models:**
- **Model A+**: Windowed LightGBM with temporal aggregation features
- **Model B**: Isolation Forest (unsupervised anomaly detection on Normal traffic only)
- **OOF Fusion**: Out-of-fold score fusion combining Model A+ and Model B

## Key Results

### RQ1: Temporal Leakage Impact

![Leakage Inflation](figures/fig1_rq1_leakage_inflation.png)

Random 5-fold cross-validation inflates performance compared to chronological splits:
- **PR-AUC Inflation**: +0.1003 (10.03%)
- **Recall Inflation**: +0.2176 (21.76%) at 0.5% FPR

### RQ2: Locked Test Performance

![PR Curves and Performance](figures/fig2_rq2_pr_curves_and_fpr_recall.png)

Performance on held-out test set with frozen models and locked thresholds:

| Model | PR-AUC | Recall @ 0.5% FPR | Macro F1 |
|-------|--------|-------------------|----------|
| Model A+ (Windowed LightGBM) | 0.9872 | 54.11% | 0.822 |
| Model B (Isolation Forest) | 0.7578 | 1.45% | 0.462 |
| **OOF Score Fusion** | **0.9920** | **83.57%** | **0.939** |

### RQ3: Stealth Attack Robustness

![Stealth Degradation](figures/fig4_rq3_stealth_degradation.png)

Performance degradation under stealth attack scenarios:

| Model | Full Recall | No-Deauth Recall | No-RF Recall |
|-------|-------------|------------------|--------------|
| Model A+ | 54.11% | 55.56% (+1.45%) | 14.49% (-39.61%) |
| OOF Fusion | 83.57% | 85.51% (+1.93%) | 47.34% (-36.23%) |

**Key Finding**: Models show resilience to deauth suppression but significant degradation when RF/radiotap features are removed, indicating reliance on physical-layer signals.

## Performance Characteristics

**Latency (Single-Core CPU, per 0.1s window)**:
- Model A+: Median 2.36 ms, P95 3.51 ms
- OOF Fusion: Median 16.55 ms, P95 22.55 ms

**Stability**: 3-seed evaluation (seeds 42, 100, 2026) shows PR-AUC stability: 0.9872 ± 0.0000

## Reproducibility

### Requirements
- Python 3.13+
- pandas 2.2.3
- numpy 2.4.6
- scikit-learn 1.6.1
- lightgbm 4.6.0
- matplotlib 3.10.0

### Configuration
- **Seed**: 42 (fixed across all experiments)
- **Config Version**: v1.1
- **Data Version**: awid3_subset_v2

### Execution Order
Run notebooks sequentially:
1. `NB01` - Data audit and chronological splits
2. `NB02` - Baselines and leakage audit (RQ1)
3. `NB03` - Proposed models and threshold locking on validation
4. `NB04` - Single-shot locked test evaluation (RQ2, RQ3)
5. `NB05` - Generate publication figures and tables

## Research Questions Addressed

1. **RQ1**: How much does temporal leakage inflate performance metrics in WiFi intrusion detection?
2. **RQ2**: What detection performance can be achieved with leakage-free evaluation on a locked test set?
3. **RQ3**: How robust are detection models against stealth attack variants?

## Citation

If you use this work, please cite:
```
[Citation information to be added upon publication]
```

## License

[License to be determined]

## Contact

For questions or collaboration, please open an issue in this repository.

## Acknowledgments

This research uses the AWID3 dataset and was developed to advance the state of passive wireless intrusion detection systems.
