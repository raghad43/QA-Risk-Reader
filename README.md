# QA Risk Radar 🎯

Predicting which software commits are likely to introduce bugs, so QA teams can test the riskiest changes first.

> Machine Learning course project · Demo Day · Built in Google Colab ·Completed as a Machine Learning capstone project.

---

## 📌 Problem

QA teams cannot test every commit with the same effort. Teams make thousands of commits, and testers have limited time, so some risky changes are not checked well.

**QA Risk Radar** is a binary classification model that labels each commit as **Buggy** or **Clean** and ranks commits by risk, so QA can start with the ones most likely to contain a bug.

## 📊 Dataset

[ApacheJIT](https://github.com/ApacheJIT/ApacheJIT) is a public just-in-time defect prediction dataset (Keshavarz and Nagappan, 2022). We used `apachejit_total.csv`.
Dataset: https://zenodo.org/records/5907847

| | |
|---|---|
| Commits | 106,674 (one row = one commit) |
| Projects | 15 Apache projects |
| Time range | 2003 to 2019 |
| Target | `buggy` (about 26.5% Buggy, 73.5% Clean) |

Labels come from the SZZ algorithm: a commit is Buggy when a later bug fix points back to it.

| Feature group | Columns | Meaning |
|---|---|---|
| Size | `la`, `ld` | Lines added and deleted |
| Diffusion | `nf`, `nd`, `ns`, `ent` | Files, directories, subsystems changed, and how spread the change is |
| History | `ndev`, `age`, `nuc` | Developers who touched the files, time since last change, past changes |
| Experience | `aexp`, `arexp`, `asexp` | Author experience: total, recent, in the subsystem |
| Context | `project`, `fix`, `year`, `author_date` | Project, is it a bug-fix commit, and when |

## 🔄 Workflow

1. **Data cleaning**
   - The original file has no missing values, so (as the course requires) we injected 36,269 NaNs at random (3-7% in 7 columns, fixed seed) and filled them with the **median** (the columns are very skewed).
   - Removed **402 duplicate rows** (same project, date and metrics, always with the same label). 106,674 → **106,272** rows.
   - Outliers were investigated and **kept** on purpose: huge commits are real and risky (about 60% of them are Buggy vs 22% of the rest).
2. **EDA:** 9 charts, each with an insight (class balance, bug rate per project, fix commits, commit size, author experience, time, correlations).
3. **Split first, then learn from train only:** 85,017 train / 21,255 test rows, same Buggy ratio (26.6%) in both, 0 shared `commit_id`. Medians, encoders, feature selection and the scaler are fit on the train set only (no data leakage).
4. **Feature engineering:** `lines_per_file`, `la_ratio`, `is_off_hours`.
5. **Preprocessing:** dropped `commit_id`, `author_date` and `year`; one-hot encoding for `project`; removed redundant features (`ent`, `aexp`, correlation above 0.9); `log1p` on skewed columns; scaling on non-binary columns. Final dataset: **28 numeric features**, 8 of 8 readiness checks passed.
6. **Modeling:** 4 models, tuned with GridSearchCV and the same 5-fold cross-validation, class weights for the imbalance.
7. **Evaluation:** Recall, Precision, F1 and PR-AUC (accuracy is misleading here: an always-Clean model gets 73%). The test set is used once, at the end.

## 🤖 Results

| Model | CV Recall | CV Precision | CV F1 | CV PR-AUC | Train-CV gap | Test F1 |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.80 | 0.59 | 0.68 | 0.77 | 0.000 | 0.68 |
| Decision Tree | 0.77 | 0.63 | 0.69 | 0.78 | 0.011 | 0.70 |
| Random Forest | 0.77 | 0.65 | 0.71 | 0.81 | 0.042 | 0.71 |
| **XGBoost** ✅ | 0.79 | 0.66 | **0.72** | **0.83** | 0.053 | **0.72** |

**Best model: XGBoost** (`max_depth=7`, `learning_rate=0.05`, `scale_pos_weight≈2.8`). It has the highest F1, PR-AUC (0.83) and ROC-AUC (0.91), and its test F1 matches cross-validation.

**Overfitting was fixed by tuning.** The train-CV gap dropped from 0.38 → 0.01 (tree), 0.30 → 0.04 (forest) and 0.17 → 0.05 (XGBoost).

### What it means for QA

With the default threshold (0.5), the model flags **32%** of commits and finds **80%** of the real bugs (4,497 of 5,645) with **66%** precision. A random review of 32% of commits would find only about 32%.

| Threshold | Share of commits flagged | Recall | Precision | F1 |
|---|---|---|---|---|
| 0.3 | 47% | 0.90 | 0.51 | 0.66 |
| 0.4 | 39% | 0.85 | 0.59 | 0.70 |
| **0.5 (default)** | 32% | 0.80 | 0.66 | 0.72 |
| 0.6 | 27% | 0.73 | 0.73 | 0.73 |
| 0.7 | 22% | 0.66 | 0.80 | 0.72 |

*(Test set, for discussion only; not used to choose the model.)*

**Main risk signals:** big commits (lines added, files changed), fix commits (72.6% Buggy vs 21.4%), and authors with little experience in the subsystem.

## ⚠️ Limitations

- **Random split:** a quick time-based check (train up to 2016, test 2017+) gave a lower F1 (about 0.64 vs 0.72), while ROC-AUC stayed near 0.91.
- **Noisy labels:** labels come from SZZ; the `hadoop` project has 0 Buggy commits, and recent bugs may not be found yet.
- **Injected missing values** are artificial and filled with the median, so the signal may be slightly weaker.
- **Metrics only:** features are numbers, not code or commit text, so small risky commits are often missed (about 20% of bugs).
- The model ranks commits by risk. It does **not** replace testing.

## 🔮 Future Work

- Add the commit message and code changes as features
- Time-based validation, and testing on a project the model has never seen
- Choose the threshold with the QA team's real review capacity
- Check the `hadoop` labels and wait for late bug reports

## 🛠️ Tech Stack

Python · pandas · NumPy · scikit-learn · XGBoost · Matplotlib · Seaborn · Google Colab

## 🚀 How to Run

```bash
git clone https://github.com/<your-username>/qa-risk-radar.git
cd qa-risk-radar
pip install -r requirements.txt
jupyter notebook QA_Risk_Radar_Final.ipynb
```

Or open the notebook directly in Google Colab and run all cells. Download `apachejit_total.csv` from the [ApacheJIT repository](https://github.com/ApacheJIT/ApacheJIT) and put it in the `data/` folder.

## 📁 Project Structure

```
qa-risk-radar/
├── QA_Risk_Radar_Final.ipynb   # Full notebook (cleaning → EDA → preprocessing → models)
├── data/                       # apachejit_total.csv (not included, see link above)
├── presentation/               # Demo Day slides (T10-QA_Risk_Radar.pptx)
├── requirements.txt
└── README.md
```

## 📚 Reference

Keshavarz, H., and Nagappan, M. (2022). *ApacheJIT: A Large Dataset for Just-In-Time Defect Prediction.*
