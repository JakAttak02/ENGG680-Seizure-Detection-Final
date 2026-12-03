# Seizure detection experiments

The folders and tables follow the **Grouped comparison** sheet in the [master workbook](All_Experiments%20%2B%20Stats_Master_Table.xlsx). Notebook numbers follow first appearance in the sheet. Repeated links point to experiment conditions covered by the same file. Download the workbook from this repository to look up the Excel row numbers.

The notebooks use the original shared Drive paths for Colab inputs and outputs. Several experiments reuse the same prepared features and patient assignments.

## 1. Main preprocessing

### BASELINE / NO PREPROCESSING

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 7 | Unfiltered baseline | [Notebook](01_main_preprocessing/01_baseline_no_preprocessing/01_unfiltered_random_forest_baseline.ipynb) |

### EEG SIGNAL FILTERING

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 9 | Butterworth 0.5-45 Hz | [Notebook](01_main_preprocessing/02_eeg_signal_filtering/02_butterworth_eeg_filtering.ipynb) |
| 10 | Butterworth 0.5-70 Hz | [Notebook](01_main_preprocessing/02_eeg_signal_filtering/02_butterworth_eeg_filtering.ipynb) |
| 11 | Butterworth 0.5-70 Hz + 50 Hz notch | [Notebook](01_main_preprocessing/02_eeg_signal_filtering/02_butterworth_eeg_filtering.ipynb) |

### FEATURE SELECTION / TRANSFORMATION

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 13 | Frequency-only (2A) | [Notebook](01_main_preprocessing/03_feature_selection_transformation/03_frequency_only_features.ipynb) |
| 14 | Time-only (2B) | [Notebook](01_main_preprocessing/03_feature_selection_transformation/04_time_only_features.ipynb) |
| 15 | Relative bandpower (2D) | [Notebook](01_main_preprocessing/03_feature_selection_transformation/05_relative_bandpower_and_z_score.ipynb) |

### FEATURE SCALING

The z-score arm is in the shared notebook under Feature selection / transformation.

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 17 | Z-score normalization (2D) | [Notebook](01_main_preprocessing/03_feature_selection_transformation/05_relative_bandpower_and_z_score.ipynb) |

## 2. Improvement attempts

### DECISION THRESHOLD

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 20 | Threshold: original 0.50 | [Notebook](02_improvement_attempts/01_decision_threshold/06_decision_threshold_optimization.ipynb) |
| 21 | Threshold: validation-selected | [Notebook](02_improvement_attempts/01_decision_threshold/06_decision_threshold_optimization.ipynb) |

### CLASS BALANCING / TRAINING SAMPLES

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 23 | 50/50 balanced training | [Notebook](02_improvement_attempts/02_class_balancing_training_samples/07_balanced_training.ipynb) |
| 24 | Undersampling 1:20 | [Notebook](02_improvement_attempts/02_class_balancing_training_samples/08_background_undersampling.ipynb) |
| 25 | Undersampling 1:50 | [Notebook](02_improvement_attempts/02_class_balancing_training_samples/08_background_undersampling.ipynb) |
| 26 | Hard-negative mining | [Notebook](02_improvement_attempts/02_class_balancing_training_samples/09_hard_negative_mining.ipynb) |

### PATIENT-SPECIFIC FEATURE NORMALIZATION

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 28 | Patient normalization: matched raw control | [Notebook](02_improvement_attempts/03_patient_specific_feature_normalization/10_patient_level_normalization.ipynb) |
| 29 | Patient-level normalization | [Notebook](02_improvement_attempts/03_patient_specific_feature_normalization/10_patient_level_normalization.ipynb) |
| 30 | 60-min cumulative: raw control | [Notebook](02_improvement_attempts/03_patient_specific_feature_normalization/11_cumulative_patient_normalization.ipynb) |
| 31 | 60-min cumulative normalization | [Notebook](02_improvement_attempts/03_patient_specific_feature_normalization/11_cumulative_patient_normalization.ipynb) |

### COMBINED PREPROCESSING

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 33 | Combined experiment: Butterworth control | [Notebook](02_improvement_attempts/04_combined_preprocessing/12_combined_preprocessing.ipynb) |
| 34 | Combined preprocessing pipeline | [Notebook](02_improvement_attempts/04_combined_preprocessing/12_combined_preprocessing.ipynb) |

## 3. Generalization / split protocol

### SAME-PATIENT REPEATED SPLITS / TRAINING FRACTIONS

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 37 | Same-patient repeated: unfiltered | [Saved results CSV](03_generalization_split_protocol/01_same_patient_repeated_splits_training_fractions/37_unfiltered_five_runs.csv) |
| 38 | Same-patient repeated: Butterworth | [Saved results CSV](03_generalization_split_protocol/01_same_patient_repeated_splits_training_fractions/38_butterworth_five_runs.csv) |

### SAME-PATIENT RANDOM VS. CHRONOLOGICAL

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 40 | Same-patient random-window split | [Notebook](03_generalization_split_protocol/02_same_patient_random_vs_chronological/13_random_vs_chronological_splits.ipynb) |
| 41 | Same-patient chronological + 60s gap | [Notebook](03_generalization_split_protocol/02_same_patient_random_vs_chronological/13_random_vs_chronological_splits.ipynb) |
| 42 | Butterworth same-patient chronological | [Notebook](03_generalization_split_protocol/02_same_patient_random_vs_chronological/14_butterworth_chronological_split.ipynb) |

## 4. Movement (MOV) experiments

### MOV-ELIGIBLE MATCHED CROSS-PATIENT DATA

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 45 | EEG only — matched MOV subset | [Notebook](04_movement_experiments/01_mov_eligible_matched_cross_patient_data/15_matched_eeg_vs_eeg_mov.ipynb) |
| 46 | EEG + MOV — matched subset | [Notebook](04_movement_experiments/01_mov_eligible_matched_cross_patient_data/15_matched_eeg_vs_eeg_mov.ipynb) |

### EEG FILTERING + MOVEMENT FEATURES (CHRONOLOGICAL FRACTIONS)

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 48 | 0.5–45 Hz — EEG only | [Notebook](04_movement_experiments/02_eeg_filtering_movement_features_chronological_fractions/16_filtered_eeg_vs_eeg_mov_chronological.ipynb) |
| 49 | 0.5–45 Hz — EEG + MOV | [Notebook](04_movement_experiments/02_eeg_filtering_movement_features_chronological_fractions/16_filtered_eeg_vs_eeg_mov_chronological.ipynb) |
| 50 | 0.5–70 Hz — EEG only | [Notebook](04_movement_experiments/02_eeg_filtering_movement_features_chronological_fractions/16_filtered_eeg_vs_eeg_mov_chronological.ipynb) |
| 51 | 0.5–70 Hz — EEG + MOV | [Notebook](04_movement_experiments/02_eeg_filtering_movement_features_chronological_fractions/16_filtered_eeg_vs_eeg_mov_chronological.ipynb) |
| 52 | 0.5–70 Hz + notch — EEG only | [Notebook](04_movement_experiments/02_eeg_filtering_movement_features_chronological_fractions/16_filtered_eeg_vs_eeg_mov_chronological.ipynb) |
| 53 | 0.5–70 Hz + notch — EEG + MOV | [Notebook](04_movement_experiments/02_eeg_filtering_movement_features_chronological_fractions/16_filtered_eeg_vs_eeg_mov_chronological.ipynb) |

### EEG-ONLY (Unfiltered) VS MOV-ONLY VS COMBINED (CHRONOLOGICAL FRACTIONS)

The workbook subgroup says “Unfiltered.” The row protocols and notebook use 0.5–70 Hz Butterworth filtering with a 50 Hz notch.

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 55 | MOV-only comparison — EEG only | [Notebook](04_movement_experiments/03_eeg_mov_and_combined_chronological_fractions/17_eeg_vs_mov_vs_combined.ipynb) |
| 56 | MOV-only comparison — MOV only | [Notebook](04_movement_experiments/03_eeg_mov_and_combined_chronological_fractions/17_eeg_vs_mov_vs_combined.ipynb) |
| 57 | MOV-only comparison — EEG + MOV | [Notebook](04_movement_experiments/03_eeg_mov_and_combined_chronological_fractions/17_eeg_vs_mov_vs_combined.ipynb) |

### SAME-PATIENT CHRONOLOGICAL EEG VS EEG + MOV

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 59 | Same-patient chronological MOV — EEG only | [Notebook](04_movement_experiments/04_same_patient_chronological_eeg_vs_eeg_mov/18_same_patient_eeg_vs_eeg_mov.ipynb) |
| 60 | Same-patient chronological MOV — EEG + MOV | [Notebook](04_movement_experiments/04_same_patient_chronological_eeg_vs_eeg_mov/18_same_patient_eeg_vs_eeg_mov.ipynb) |

### SAME-PATIENT CHRONOLOGICAL TRAINING FRACTIONS

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 62 | Chronological five fractions — EEG only | [Saved results CSV](04_movement_experiments/05_same_patient_chronological_training_fractions/62_all_runs_results.csv) |
| 63 | Chronological five fractions — EEG + MOV | [Saved results CSV](04_movement_experiments/05_same_patient_chronological_training_fractions/62_all_runs_results.csv) |

### EEG FILTERING + MOV (FIVE INDEPENDENT PATIENT SPLITS — RUNS 1–5)

| Excel row | Experiment | Notebook or saved results |
|---:|---|---|
| 66 | 0.5–45 Hz — EEG only | [Notebook](04_movement_experiments/06_eeg_filtering_mov_five_independent_patient_splits_runs_1_5/19_filtered_eeg_vs_eeg_mov_independent_splits.ipynb) |
| 67 | 0.5–45 Hz — EEG + MOV | [Notebook](04_movement_experiments/06_eeg_filtering_mov_five_independent_patient_splits_runs_1_5/19_filtered_eeg_vs_eeg_mov_independent_splits.ipynb) |
| 68 | 0.5–70 Hz — EEG only | [Notebook](04_movement_experiments/06_eeg_filtering_mov_five_independent_patient_splits_runs_1_5/19_filtered_eeg_vs_eeg_mov_independent_splits.ipynb) |
| 69 | 0.5–70 Hz — EEG + MOV | [Notebook](04_movement_experiments/06_eeg_filtering_mov_five_independent_patient_splits_runs_1_5/19_filtered_eeg_vs_eeg_mov_independent_splits.ipynb) |
| 70 | 0.5–70 Hz + 50 Hz notch — EEG only | [Notebook](04_movement_experiments/06_eeg_filtering_mov_five_independent_patient_splits_runs_1_5/19_filtered_eeg_vs_eeg_mov_independent_splits.ipynb) |
| 71 | 0.5–70 Hz + 50 Hz notch — EEG + MOV | [Notebook](04_movement_experiments/06_eeg_filtering_mov_five_independent_patient_splits_runs_1_5/19_filtered_eeg_vs_eeg_mov_independent_splits.ipynb) |

## Notes on the comparison

- Rows 28–29 summarize three runs in the workbook. The linked notebook is configured for five runs.
- Rows 37–38 and 62–63 link to original per-fraction results. All five metric means and sample standard deviations match the workbook to its displayed precision.
- Rows 48–53 use chronological fractions within patients. Rows 66–71 use five original patient-disjoint splits.
- The alternative-classifier comparison appears only on the Filterable data sheet. The workbook excludes its metrics for potential target leakage.
