# Diabetes Prediction

Predicting diabetes from clinical measurements in the Pima Indians Diabetes
dataset, comparing **Gaussian Naive Bayes** and **Logistic Regression** on the
same stratified train/test split and the same leakage-free preprocessing.

This project merges three earlier notebooks by the author on the same dataset —
a GaussianNB version with zero-as-missing handling and log transforms, a
Logistic Regression version with manual confusion-matrix metrics, and a
GaussianNB version with cross-validation — keeping the best parts of each.
Merge decisions and every fix are documented in [`CHANGES.md`](CHANGES.md).

> **Medical disclaimer:** this is a machine-learning exercise on a historical
> research dataset. It is **not** a medical device and must not be used to
> diagnose, screen or treat any person.

## Notebook

| Notebook | What it does |
|---|---|
| [`notebooks/diabetes_prediction.ipynb`](notebooks/diabetes_prediction.ipynb) | EDA, zero-as-missing analysis, stratified split, train-only median imputation + log transform + scaling, majority baseline, GaussianNB vs Logistic Regression (full metrics, confusion matrices, ROC), manual metric derivation, 5-fold cross-validation, a drop-`Pregnancies` experiment, and a single-patient prediction example |

## Dataset

| File | Shape | Contents |
|---|---|---|
| `data/diabetes.csv` | 768 × 9 | Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age, and the binary target `Outcome` (268 positive / 500 negative) |

Zeros in Glucose (0.7%), BloodPressure (4.6%), SkinThickness (29.6%), Insulin
(48.7%) and BMI (1.4%) are physiologically impossible and encode missing
measurements; they are imputed, not dropped — dropping those rows would
discard 376 of 768 records.

> **Dataset source/licence:** this is the well-known Pima Indians Diabetes
> dataset (originally from the National Institute of Diabetes and Digestive
> and Kidney Diseases, commonly distributed via the UCI Machine Learning
> Repository / Kaggle). The file was provided with the project; confirm the
> exact source and licence terms before redistributing the data publicly. If
> redistribution is not permitted, replace `data/` with a download link and
> keep the same filename.
>
> **The dataset is not included in this repository** (source/licence
> unconfirmed, so it is not redistributed). To run the notebook(s), obtain
> the dataset from its original source and place it under `data/` with the
> filename(s) shown above.

## Methods

- **Split:** stratified 80/20 train/test split (`random_state=42`):
  614 train / 154 test records, ~35% positive in both.
- **Imputation:** zeros in the five clinical columns become `NaN`, then are
  filled with the **training-set median of the valid values** (e.g. Insulin
  median 125, not the zero-contaminated 30.5).
- **Log transform:** `log1p` on the right-skewed `Insulin`,
  `DiabetesPedigreeFunction` and `Age` (author's original choice, kept).
- **Scaling:** `StandardScaler` fitted on the training set only.
- **Models:** Gaussian Naive Bayes and Logistic Regression
  (`solver='liblinear'`), plus a majority-class baseline.
- **Validation:** stratified 5-fold cross-validation of the full pipeline
  (preprocessing refitted inside every fold).

## Key results

Test set: 154 records, 54 positive (35.1%). All numbers are from the executed
notebook in this repository.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Majority baseline | 0.6515 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |
| GaussianNB | 0.7013 | 0.5690 | **0.6111** | **0.5893** | 0.7878 |
| Logistic Regression | **0.7078** | **0.5957** | 0.5185 | 0.5545 | **0.8150** |

GaussianNB confusion matrix: `[[75, 25], [21, 33]]` (TN, FP, FN, TP).

Stratified 5-fold cross-validation (mean ± std, full 768 records):

| Model | Accuracy | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| GaussianNB | 0.7447 ± 0.0382 | **0.6119 ± 0.0501** | 0.6268 ± 0.0440 | 0.8236 ± 0.0243 |
| Logistic Regression | **0.7734 ± 0.0188** | 0.5783 ± 0.0386 | **0.6404 ± 0.0245** | **0.8396 ± 0.0201** |

Logistic Regression is the stronger overall model; GaussianNB keeps a small
recall advantage — it finds more of the diabetic patients, at the cost of more
false alarms. Both clearly beat the majority baseline, which finds none.

## Repository structure

```
diabetes-prediction/
├── notebooks/
│   └── diabetes_prediction.ipynb   # merged notebook, executed top to bottom
├── data/
│   └── diabetes.csv                # 768 × 9
├── requirements.txt
├── CHANGES.md                      # merge decisions and fixes vs. the originals
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook diabetes_prediction.ipynb
```

Run all cells top to bottom; the notebook reads `../data/diabetes.csv` and
needs no other input. Results are deterministic (fixed seeds).

## Limitations

- **Not for medical use.** Small, old, single-population dataset (Pima Indian
  women aged 21+); results do not generalise to other populations.
- **Heavy missingness:** Insulin is missing for 48.7% of records and is
  imputed with a single median; multiple imputation or missingness indicators
  could do better.
- **Default threshold:** recall of ~0.52–0.61 at the 0.5 threshold means
  roughly two in five diabetic patients are missed; threshold selection or
  class weighting is the obvious next step.
- **No tuning/calibration:** default hyperparameters, no probability
  calibration, and a single train/test split (backed by cross-validation).
