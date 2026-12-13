# Predicting Diabetes Mellitus from Early ICU Data

Binary classification of **diabetes mellitus** in ICU patients using demographics, APACHE scores, and first-hour / first-day vitals and labs. Three models are compared; the best, a **deeper LogitBoost** ensemble, reaches a **test ROC AUC of 0.850** and **PR AUC of 0.605**.

> **Status:** research / educational project. Not a medical device and not validated for clinical use.

---

## Results at a glance

All numbers are from the held-out **test set** (19,523 patients; 4,222 with diabetes, a prevalence of about 21.6%). Each model is evaluated at its own decision threshold.

| Model | Threshold | ROC AUC | PR AUC | Recall | Precision | F1 |
|---|---|---|---|---|---|---|
| Logistic regression | 0.23 | 0.816 | 0.535 | 0.685 | 0.484 | 0.567 |
| LogitBoost (shallow) | 0.12 | 0.846 | 0.593 | **0.717** | 0.510 | 0.596 |
| **LogitBoost (deeper)** | 0.15 | **0.850** | **0.605** | 0.692 | **0.533** | **0.602** |

Validation-set AUCs (used for model selection) show the same ranking:

| Model | Val ROC AUC | Val PR AUC |
|---|---|---|
| Logistic regression | 0.823 | 0.543 |
| LogitBoost (shallow) | 0.851 | 0.607 |
| LogitBoost (deeper) | 0.855 | 0.619 |

Both boosted models outperform logistic regression on ROC AUC and PR AUC. The gap between the two boosted models is small (+0.004 ROC AUC, +0.012 PR AUC on test), so treat "deeper" as a modest improvement rather than a decisive one.

<p align="center">
  <img src="figures/test_roc_all.png" width="48%" alt="Test ROC curves for all models">
  <img src="figures/test_pr_all.png" width="48%" alt="Test precision-recall curves for all models">
</p>

### Final model: LogitBoost (deeper)

Operating point at threshold **0.15**, compared with the default 0.5:

| Threshold | Accuracy | Recall (sensitivity) | Specificity | Precision | F1 |
|---|---|---|---|---|---|
| 0.50 (default) | 0.829 | 0.439 | 0.936 | 0.654 | 0.525 |
| **0.15 (chosen)** | 0.802 | **0.692** | 0.833 | 0.533 | **0.602** |

Lowering the threshold from 0.5 to 0.15 trades some accuracy and precision for a large gain in recall (0.44 to 0.69). With a roughly 22% positive rate, the default 0.5 cutoff misses more than half of true diabetes cases.

**Confusion matrix (test set, threshold 0.15):**

| | Predicted: No diabetes | Predicted: Diabetes |
|---|---|---|
| **True: No diabetes** | 12,739 | 2,562 |
| **True: Diabetes** | 1,302 | 2,920 |

<p align="center">
  <img src="figures/confusion_boost_deeper.png" width="60%" alt="Confusion matrix for LogitBoost (deeper)">
</p>

More figures: [`test_metrics_all.png`](figures/test_metrics_all.png) (recall / precision / F1 per model), [`test_auc_all.png`](figures/test_auc_all.png) (AUC per model), and confusion matrices for the [shallow LogitBoost](figures/confusion_boost_shallow.png) and [logistic regression](figures/confusion_logistic.png).

### Top predictors

Feature importance from the shallow LogitBoost model. The same ranking has **not** been confirmed for the deeper model.

<p align="center">
  <img src="figures/feature_importance.png" width="60%" alt="Top predictors">
</p>

Maximum day-1 glucose (`d1_glucose_max`) dominates, followed by `bmi`, `age`, `d1_glucose_min`, and `glucose_apache`. This is clinically plausible, since glucose is the most direct marker of the condition. It also means the model leans heavily on a measurement closely tied to the diagnosis itself.

---

## Data

- **Rows in test set:** 19,523 ICU patients
- **Features:** 118 predictors, covering:
  - Demographics and admission context: `age`, `bmi`, `gender`, `ethnicity`, `icu_type`, `icu_admit_source`, and similar
  - APACHE II/III diagnosis and severity variables (`*_apache`)
  - First-hour (`h1_*`) and first-day (`d1_*`) vitals and lab min/max values
  - Comorbidity flags: `aids`, `cirrhosis`, `hepatic_failure`, `immunosuppression`, `leukemia`, `lymphoma`, `solid_tumor_with_metastasis`
  - `num_missing`, a count of missing values per patient
- **Target:** diabetes mellitus (1 = diabetes, 0 = no diabetes)
- **Class balance:** about 21.6% positive

<!-- TODO: add dataset name, source, license, and link (e.g. the competition or repository the data came from). -->
<!-- TODO: add the train / validation / test split sizes and how the split was made (random, stratified, by hospital, etc.). -->

The raw data is not included in this repository.

---

## Method

1. **Preprocessing:** <!-- TODO: describe missing-value handling, encoding of categorical variables, any scaling. -->
2. **Models compared:**
   - Logistic regression
   - LogitBoost, shallow trees
   - LogitBoost, deeper trees
3. **Model selection:** models ranked by validation ROC AUC and PR AUC. PR AUC is reported alongside ROC AUC because the classes are imbalanced.
4. **Thresholding:** each model gets its own decision threshold instead of the default 0.5, chosen to balance recall and precision (F1). <!-- TODO: state which set the thresholds were tuned on. They should be tuned on validation, not test. -->
5. **Final evaluation:** one pass on the held-out test set.

<!-- TODO: add hyperparameters (number of learning cycles, learning rate, max splits / tree depth, etc.). -->

---

## Repository contents

```
.
├── README.md
├── figures/
│   ├── test_roc_all.png            # ROC curves, all models
│   ├── test_pr_all.png             # Precision-recall curves, all models
│   ├── test_auc_all.png            # ROC / PR AUC bar chart
│   ├── test_metrics_all.png        # Recall / precision / F1 bar chart
│   ├── confusion_boost_deeper.png  # Final model confusion matrix
│   ├── confusion_boost_shallow.png
│   ├── confusion_logistic.png
│   ├── feature_importance.png      # Top predictors (shallow LogitBoost)
│   ├── roc_curve.png               # Final model ROC
│   └── confusion_matrix.png        # Final model confusion matrix
├── results/
│   ├── test_all_models.csv         # Test metrics for each model
│   ├── model_comparison.csv        # Validation AUCs
│   ├── test_metrics.csv            # Final model at thresholds 0.5 and 0.15
│   ├── summary.txt                 # One-line summary of final model
│   └── test_predictions_logistic_boost_deeper.xlsx
└── models/
    └── final_model.mat             # Trained final model (MATLAB)
```

### Output files

| File | Description |
|---|---|
| `test_all_models.csv` | Threshold, ROC AUC, PR AUC, recall, precision, and F1 for each model on the test set |
| `model_comparison.csv` | Validation ROC AUC and PR AUC per model |
| `test_metrics.csv` | Final model accuracy, recall, specificity, precision, and F1 at thresholds 0.5 and 0.15 |
| `test_predictions_logistic_boost_deeper.xlsx` | Per-patient test predictions for logistic regression (`Logistic` sheet) and deeper LogitBoost (`Boost_Deeper` sheet). Includes the input features plus `Actual_Label`, `Predicted_Prob`, `Threshold_Used`, `Predicted_Label`, and `Correct` |
| `final_model.mat` | Saved final LogitBoost (deeper) model |

> **Note on file size:** `final_model.mat` is about 100 MB, which is at GitHub's per-file limit. Use [Git LFS](https://git-lfs.com/) or attach it to a GitHub Release instead of committing it directly.

---

## Usage

The model is saved as a MATLAB `.mat` file, so it can be loaded in MATLAB (requires the Statistics and Machine Learning Toolbox):

```matlab
S = load('models/final_model.mat');
disp(fieldnames(S))                      % inspect what was saved

% Example: score new patients and apply the chosen threshold
% (replace `mdl` with the actual variable name in the file)
% [~, scores] = predict(S.mdl, Xnew);
% yhat = scores(:, 2) >= 0.15;           % threshold for the final model
```

<!-- TODO: confirm the variable name stored in final_model.mat and add a runnable example, plus the training script if you plan to include it. -->

---

## Limitations

- **Precision is modest.** At the chosen threshold, about 47% of patients flagged as diabetic are false positives (2,562 false positives vs. 2,920 true positives). This is a screening-style operating point, not a diagnostic one.
- **Threshold is a choice.** Recall, precision, and accuracy all move with it. The right threshold depends on the relative cost of missed cases versus false alarms in the intended use.
- **Glucose dependence.** The strongest predictors are glucose measurements, which are close to the target definition. The model may add little over a simple glucose rule in some settings.
- **Single data source and split.** Performance on other hospitals, time periods, or populations is untested, and no confidence intervals are reported.
- **Feature importance** is shown for the shallow LogitBoost model only.

---

## License

<!-- TODO: choose a license (e.g. MIT) and confirm the data license permits redistribution of any derived files. -->
