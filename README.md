# ICU Diabetes Prediction (WiDS 2021)

MATLAB machine-learning project to predict diabetes mellitus from ICU patient records.

## Requirements
- MATLAB **R2020a or newer**.
- **Statistics and Machine Learning Toolbox**.

## Dataset
Download the WiDS 2021 CSV files and place them in the `dataset/` folder:
- `TrainingWiDS2021.csv`
- `UnlabeledWiDS2021.csv`
- `SolutionTemplateWiDS2021.csv` (for the competition submission)

The dataset is not included in this repository.

## How to Run
1. Open the project folder in MATLAB.
2. Run the main training script first (`main.m`).
3. Run the test-analysis script in the same MATLAB session to evaluate the trained models and export test results.

If your main script is still named `CodeScript`, rename it to `main.m` or update the `main` command in the test-analysis script.

## Outputs
The analysis script saves model metrics, ROC and precision-recall plots, confusion matrices, and prediction details in the `results/` folder.

The unlabeled prediction step generates `submission.csv`.
