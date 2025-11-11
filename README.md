# Kaggle Loan Payback Prediction

Short notebook-based project for the Kaggle "Loan Payback Prediction" competition (Google-sponsored). The goal is to predict whether a borrower will pay back a loan (`loan_paid_back`).

## Files
- [kaggle_loan_comp.ipynb](kaggle_loan_comp.ipynb) — analysis + baseline workflow. See helper function [`get_aligned_bins`](kaggle_loan_comp.ipynb) and variables like [`numerical_cols`](kaggle_loan_comp.ipynb), [`df_train`](kaggle_loan_comp.ipynb).
- [train.csv](train.csv) — training dataset (contains target `loan_paid_back`).
- [test.csv](test.csv) — test dataset for which to produce predictions.
- [sample_submission.csv](sample_submission.csv) — submission format example.
- [.kagglevenv/](.kagglevenv/) — local virtual environment used for development (optional).

## Quick start
1. Open the notebook: [kaggle_loan_comp.ipynb](kaggle_loan_comp.ipynb).
2. Install dependencies (from the notebook or terminal):
   pip install pandas numpy matplotlib seaborn
3. Run the notebook cells top-to-bottom. The notebook reads [train.csv](train.csv), [test.csv](test.csv) and writes predictions following [sample_submission.csv](sample_submission.csv).

## Data overview (as used in the notebook)
Numerical features:
- id, annual_income, debt_to_income_ratio, credit_score, loan_amount, interest_rate

Categorical features:
- gender, marital_status, education_level, employment_status, loan_purpose, grade_subgrade

Target:
- loan_paid_back (binary; only in train set)

These lists are defined/used in the notebook (see [`numerical_cols`](kaggle_loan_comp.ipynb), and grouping/EDA cells in [kaggle_loan_comp.ipynb](kaggle_loan_comp.ipynb)).

## Notebook highlights
- Basic EDA: shape, dtypes, null checks, histograms, boxplots.
- Helper `get_aligned_bins` to compute visually "nice" histogram/bin edges (`[`get_aligned_bins`](kaggle_loan_comp.ipynb)`).
- Automated univariate plots for numerical columns.

## Suggested next steps
1. Data cleaning & feature engineering: handle outliers, create binned features, encode categoricals.
2. Model experimentation: baseline logistic regression / tree-based models (RandomForest, XGBoost).
3. Cross-validation and calibration; produce predictions on [test.csv](test.csv) and format a submission matching [sample_submission.csv](sample_submission.csv).
4. Feature importance & fairness checks.

## Notes
- The notebook installs a minimal set of plotting/analysis packages (`seaborn`, `matplotlib`, `pandas`, `numpy`) via an inline cell.
- Keep reproducibility: consider adding a `requirements.txt` or exporting the environment from `.kagglevenv/`.