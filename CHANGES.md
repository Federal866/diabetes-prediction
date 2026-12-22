# Merge decisions and changes vs. the three original notebooks

The originals — `diabet_ebi.ipynb`, `Diabet.ipynb`, `Diabet2.ipynb` — had no
markdown narrative and were never modified. They were merged into one notebook,
`notebooks/diabetes_prediction.ipynb`, keeping the author's models, variable
style (`df`, `df2`-style copies, `cols_zero`, `gNB_model`) and analytical
choices, with the fixes below. The merged notebook was then executed cleanly
top to bottom (19 code cells, execution counts 1–19, no errors, 5 plots).

## What was kept from each original

- **`diabet_ebi.ipynb`** (GaussianNB, accuracy 0.7532 / recall 0.6909):
  the zero-as-missing analysis for Glucose, BloodPressure, SkinThickness,
  Insulin and BMI; median replacement; the `log1p` transform of Insulin,
  DiabetesPedigreeFunction and Age (justified by their right skew and kept);
  histograms; `test_size=0.2, random_state=42`.
- **`Diabet.ipynb`** (Logistic Regression `liblinear`, accuracy 0.8073 on a
  25% split): the Logistic Regression model; the manual TP/FN/FP/TN metric
  derivation (Section 7.1, now checked against scikit-learn); the
  single-patient prediction example (Section 10, same patient values).
- **`Diabet2.ipynb`** (GaussianNB on row-filtered data, accuracy 0.7595 /
  recall 0.5556): 5-fold cross-validation of recall (Section 8, extended to
  accuracy/F1/ROC-AUC for both models); the `df.min()`/`df.max()` inspection
  idea is covered by `df.describe()`.

## Merge decisions

- **One split, both models:** the originals used three different splits
  (80/20 seed 42, 75/25 seed 0, 80/20 seed 42 on filtered rows), so their
  numbers were not comparable. The merged notebook uses one stratified 80/20
  split (`random_state=42`) for GaussianNB, Logistic Regression and the
  majority baseline.
- **`Pregnancies` kept:** `Diabet2.ipynb` dropped it silently. The main
  comparison keeps all 8 features; dropping it is rerun as a marked
  experiment (Section 9): accuracy rises slightly for both models
  (GaussianNB 0.7013 → 0.7078, Logistic Regression 0.7078 → 0.7273) while
  GaussianNB recall/F1 dip (0.6111 → 0.5926, 0.5893 → 0.5872) — mixed and
  small, so the clinically meaningful feature stays.
- **Rows are imputed, not dropped:** `Diabet2.ipynb` deleted every row with a
  zero in the five clinical columns, discarding 376 of 768 records (49%) and
  evaluating on an easier, self-selected subset. The merged notebook imputes
  instead, following `diabet_ebi.ipynb`.

## Fixes

- **Data path:** absolute Windows paths replaced with `../data/diabetes.csv`;
  the CSV is in `data/`.
- **Preprocessing leakage (main fix):** in `diabet_ebi.ipynb` the replacement
  median and the `StandardScaler` were fitted on the full dataset before the
  split. Now zeros become `NaN` first and both the median and the scaler are
  fitted on the training set only (`prepare()` in Section 4), then applied to
  the test set. Cross-validation wraps the same steps in a `Pipeline` so they
  are refitted inside every fold.
- **Zero-contaminated median:** the original median included the zeros
  themselves (Insulin median 30.5). The imputation median is now over valid
  measurements only (Insulin training median 125).
- **Stratified split:** `stratify=y` added so train/test preserve the 65/35
  class balance (test positive rate 35.1%).
- **Scaler actually used, correctly:** in `Diabet2.ipynb` the scaler was
  `fit_transform`-ed separately on the test set and the scaled matrices were
  then ignored — the model trained on unscaled data. The merged notebook
  scales train and test with one train-fitted scaler and trains both models
  on it.
- **Misnamed variable:** `Diabet2.ipynb` stored cross-validated **recall** in
  a variable called `f1_score`. It is now `cv_recall_scores`, and F1 is
  cross-validated separately under its own name.
- **Single-patient prediction preprocessed:** `Diabet.ipynb` fed the raw
  patient vector to a model trained on raw data. The example patient now goes
  through the fitted imputation/log/scaler, and predicted probabilities from
  both models are shown (GaussianNB 0.710 → predicts 1; Logistic Regression
  0.298 → predicts 0). The example age (20) is below the dataset minimum
  (21); this is flagged in the notebook.
- **Full evaluation added:** majority baseline, precision/F1/ROC-AUC and
  confusion matrices for both models, ROC curves, and a results table — the
  originals reported only accuracy/recall (or one manual confusion matrix).
- **Narrative added:** professional markdown throughout (the originals had
  none), including a medical-use disclaimer and a conclusion with limitations.
- Removed unused imports (`seaborn`/`confusion_matrix` were imported but
  unused in the originals; both are used now) and the trailing empty cells.

## Metric impact

Originals (not comparable with each other — different splits/preprocessing):
GaussianNB accuracy **0.7532** / recall **0.6909** (`diabet_ebi.ipynb`);
Logistic Regression accuracy **0.8073** / recall **0.5806** (`Diabet.ipynb`,
25% split, no preprocessing); GaussianNB accuracy **0.7595** / recall
**0.5556** (`Diabet2.ipynb`, half the rows deleted).

Merged notebook (stratified 80/20 split, train-only preprocessing):
GaussianNB accuracy **0.7013**, precision 0.5690, recall **0.6111**, F1
0.5893, ROC-AUC 0.7878, confusion matrix `[[75, 25], [21, 33]]`;
Logistic Regression accuracy **0.7078**, precision 0.5957, recall 0.5185, F1
0.5545, ROC-AUC **0.8150**; majority baseline accuracy 0.6515.
Cross-validation: GaussianNB accuracy 0.7447 / recall 0.6119 / F1 0.6268 /
ROC-AUC 0.8236; Logistic Regression 0.7734 / 0.5783 / 0.6404 / 0.8396.

Attribution: rerunning the original `diabet_ebi.ipynb` preprocessing exactly
reproduces 0.7532 / 0.6909. Changing **only** the split to stratified (same
leaky full-data median/scaler) already gives 0.7013 / 0.6111 — identical
predictions to the final leakage-free pipeline on this split. So the headline
drop is entirely the different, stratified test set, not the leakage fix; the
honest reading is that the original test split was flattering. The
`Diabet2.ipynb` number is higher because it evaluates on the 392 easiest
records after deleting every row with a missing measurement.

## Verification

Executed top to bottom in the repo layout with the shared project environment
(pandas 3.1.2, scikit-learn 1.10.0, seaborn 0.13.2, matplotlib 3.11.2): no
errors, sequential execution counts 1–19, all 5 plots render, deterministic
results. Not published; dataset source/licence still to confirm (see README).
