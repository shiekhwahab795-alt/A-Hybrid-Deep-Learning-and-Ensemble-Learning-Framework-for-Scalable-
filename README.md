[README.md](https://github.com/user-attachments/files/36765487/README.md)
# A hybrid deep learning and ensemble learning framework for scalable and privacy-preserving intrusion detection in Internet of Things networks

Code and results for the PLOS ONE manuscript **PONE-D-26-41155** (revision 2).

Authors: Sheikh Abdul Wahab, Ayesha Saadia (corresponding author), Noshina Tariq

**Release v2.0** belongs to the second revision of the manuscript. Use this release to reproduce the numbers in the paper. The repository contains code, configurations, split assignments and result tables. It does not contain the datasets or the trained model files.

---

## 1. What the framework does

The framework detects malicious traffic in flow records from IoT networks and assigns each flow to one of eight CICIoT2023 classes: Benign, DDoS, DoS, Mirai, Reconnaissance, Spoofing, Web-based and Brute-Force.

Three base learners are trained on the same 42 flow features:

| Learner | Summary |
|---|---|
| 1D-CNN | Two convolution blocks (32 and 64 channels, kernel 3), projection to 128 units, 179,720 parameters |
| FT-Transformer | One token per feature plus a CLS token, 2 pre-norm encoder layers, 4 heads, d = 64, 73,032 parameters |
| Random Forest | 300 trees, Gini criterion, `max_features='sqrt'`, `class_weight='balanced_subsample'` |

A **stacking layer** combines the base learners. It is a multinomial logistic regression (C = 1) on their log-probabilities, fitted on validation flows only. Equal-weight soft voting and a CNN–Transformer fusion network are kept as baselines. The fusion network is also the model used for federated training.

## 2. Main results (CICIoT2023, 8 classes)

Protocol: five-fold `StratifiedGroupKFold`, with each source CSV file as a group. Each fold is trained with three seeds (42, 123, 2024). Test folds keep the natural class frequencies, 4,667,887 test flows in total. Values are means ± SD across folds.

| Model | Accuracy (%) | Macro-F1 | MCC | Benign false alarms (%) |
|---|---|---|---|---|
| MLP | 99.21 | 0.797 ± 0.009 | 0.982 | 9.18 |
| CNN | 99.22 | 0.805 ± 0.007 | 0.982 | 8.85 |
| Transformer | 99.27 | 0.824 ± 0.007 | 0.983 | 6.83 |
| CNN–Transformer fusion | 99.23 | 0.823 ± 0.010 | 0.983 | 7.34 |
| XGBoost | 99.51 | 0.825 ± 0.003 | 0.989 | 6.69 |
| Random Forest | 99.37 | 0.852 ± 0.003 | 0.986 | 7.08 |
| Voting (CNN + Transformer + RF) | 99.41 | 0.852 ± 0.005 | 0.987 | 6.61 |
| **Hybrid (stacked CNN + Transformer + RF)** | **99.60** | **0.887 ± 0.006** | **0.991** | **3.17** |

Compared with the Random Forest, the hybrid's macro-F1 is higher by 0.035 (95% CI 0.011–0.059). The corrected resampled t-test gives p = 0.015, and the hybrid was ahead in all five folds.

Additional analyses reported in the paper:

- **Federated learning:** FedAvg and FedProx with 5–100 clients, IID and Dirichlet (α = 1.0, 0.3) partitions, 40 rounds. See Table 12.
- **Scalability and resources:** effect of training-data size, latency and throughput on one CPU thread and on a GPU host, 2 and 4 GiB memory budgets, INT8 quantisation. See Table 7.
- **External data:** transfer to CSE-CIC-IDS2018 and UNSW-NB15, which failed, and a within-dataset experiment on CIC IIoT 2025. See Table 11.
- **Unseen attack families:** leave-one-family-out tests and few-shot updates with 1%, 5% and 10% of labels. See S1 Tables G–H.
- **Adversarial robustness:** a constrained threat model with evasion and false-alarm attacks, before and after adversarial training. See S1 Tables I–K.

## 3. Repository layout

```
code/
  PLOS_ONE_R2_Multiclass_v7.ipynb    main experiments (centralised, ablation, statistics, federated, benchmarks, external data)
  PLOS_ONE_R2_Multiclass_v8.ipynb    unseen attack families, few-shot update, unconstrained perturbation test
  PLOS_ONE_R2_Multiclass_v9.ipynb    constrained threat model and adversarial training
  ids_models.py                      model definitions used by the benchmark worker
  bench_worker.py                    isolated latency / memory benchmark worker
  preliminary_checks/                Hybrid_quick_check_v1/v2 and NN_improve_v1 (the checks that led to the stacking layer and the quantile input layer)
results/
  v7_report/tables/                  every result table of the main run (CSV; ALL_TABLES.xlsx combines them)
  v7_report/figures/                 every figure of the main run (PNG)
  v7_report/RESULTS_SUMMARY.md       summary of the main run; REVIEWER_COMPLIANCE_REPORT.md maps results to reviewer comments
  v8_extra/                          unseen families (A), few-shot update (A2), perturbation test (B), V8_SUMMARY.md
  v9_extra/                          constrained threat model and hardening (C, D), V9_SUMMARY.md
  preliminary_checks/                outputs of the preliminary checks
manifests/
  ciciot2023_manifest.json           169 CICIoT2023 files with SHA-256, size and row counts (also T00_ciciot2023_file_manifest.csv)
  ids2018_manifest.json, unsw_nb15_manifest.json, cic_iiot2025_manifest.json   external-dataset manifests
  split_assignments.csv              source file -> fold and role (train / validation / test)
  sampling_plan.json, sample_stamp.json   sampling rates, caps and identifiers of the sample used
  fold*_preprocessing_metadata.json  retained features, imputation medians and scaling parameters per fold
  fold*_preproc.joblib               the fitted preprocessing objects per fold
  T02_sample_ledger.csv, T03_label_mapping_34_to_8.csv, T07_features_per_fold.csv, T08_model_configurations.csv, T09_rf_get_params_per_fold_seed.csv
  MANIFEST.json, stage_times.csv, README_RERUN.md
requirements.txt                     main package versions
environment_pip_freeze.txt           complete Colab environment of the main run
README.md
```

## 4. Data

The datasets are not redistributed. Obtain them from their original providers:

| Dataset | Source | Use |
|---|---|---|
| CICIoT2023 | https://www.unb.ca/cic/datasets/iotdataset-2023.html (Kaggle release `madhavmalhotra/unb-cic-iot-dataset`, version 1, 169 CSV files) | training and evaluation |
| CSE-CIC-IDS2018 | https://www.unb.ca/cic/datasets/ids-2018.html (10 daily CICFlowMeter CSV files) | transfer evaluation only |
| UNSW-NB15 | https://research.unsw.edu.au/projects/unsw-nb15-dataset (UNSW-NB15_1.csv to _4.csv) | transfer evaluation only |
| CIC IIoT 2025 | public mirror of the 10-second window files | separate within-dataset experiment |

The v7 notebook checks every CICIoT2023 file against `manifests/ciciot2023_manifest.json` (SHA-256 and row counts) before running.

## 5. How to reproduce

**Environment:** the notebooks were run on Google Colab with a T4 GPU and High-RAM. Main packages are Python 3.10+, PyTorch, scikit-learn, XGBoost, imbalanced-learn, pandas, NumPy and pyarrow (exact versions in `requirements.txt`; the complete environment is in `environment_pip_freeze.txt`).

1. **Main experiments (v7).** Open `code/PLOS_ONE_R2_Multiclass_v7.ipynb`, set `PROJECT_DIR` in the configuration cell and choose *Run all*. The notebook downloads or locates the data, verifies the manifest, builds the file-grouped folds, trains all models with three seeds, and writes every table and figure to `<PROJECT_DIR>/.../report/`. The run can resume: after a disconnect, run all cells again and finished steps are skipped.
2. **Unseen families and perturbation test (v8).** Run `code/PLOS_ONE_R2_Multiclass_v8.ipynb` in the same account. It reads the v7 fold-0 data and models without modifying them and writes to `<PROJECT_DIR>/v8_extra/`.
3. **Adversarial robustness (v9).** Run `code/PLOS_ONE_R2_Multiclass_v9.ipynb`. It reads v7 and writes to `<PROJECT_DIR>/v9_extra/`.

Both v8 and v9 record SHA-256 checksums of the v7 files at the start and check them at the end. Each writes the result of this check to its summary file.

All randomness is seeded: the fold split uses seed 42, and the models use seeds 42, 123 and 2024. Results on different hardware can differ in the last decimal place because of GPU non-determinism.

## 6. Notes and limitations

- **Privacy:** raw traffic stays on the simulated clients. The framework does not use differential privacy or secure aggregation. Only the CNN–Transformer fusion network is trained federatedly.
- **Resources:** the full hybrid needs about 4.6 GB of memory, mostly for the Random Forest, so it suits gateways and edge servers. The neural models alone need less than 0.9 GB.
- **Transfer:** models trained on CICIoT2023 did not transfer to other datasets without retraining.
- **Adversarial robustness:** adversarial training reduced false-alarm flooding substantially. It did not stop targeted evasion of the low-volume attack families.

## 7. Versions

| Release | Manuscript version | Contents |
|---|---|---|
| v2.0 | Revision 2 (this release) | 8-class protocol, notebooks v7–v9, all result tables, manifests and split assignments |
| v1.x | Revision 1 | earlier binary experiments; superseded, do not use to reproduce the current paper |

