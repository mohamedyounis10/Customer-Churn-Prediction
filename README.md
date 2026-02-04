<div align="center">
  <h1>Customer Churn Prediction 📉👋</h1>
  <p>End-to-end churn prediction workflow (EDA 🔍 → preprocessing 🧹 → modeling 🤖) using scikit-learn pipelines and XGBoost 🚀.</p>

  <p>
    <a href="#overview">Overview 🧾</a> •
    <a href="#project-structure">Project Structure 🗂️</a> •
    <a href="#how-to-run">How to Run ▶️</a> •
    <a href="#results">Results 📊</a>
  </p>

  <p>
    <img alt="Python" src="https://img.shields.io/badge/Python-3.12-blue" />
    <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-Notebook-orange" />
    <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-ML-F89939" />
    <img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-Classifier-4C8CBF" />
  </p>
</div>

---

## Table of Contents 🧭

- [Overview 🧾](#overview)
- [Project Structure 🗂️](#project-structure)
- [Dataset 🧩](#dataset)
- [Notebook (`notebook.ipynb`) 📒](#notebook)
- [Results 📊](#results)
- [How to Run ▶️](#how-to-run)
- [Notes 📝](#notes)
- [Author ✍️](#author-️)
- [Acknowledgements 🙏](#acknowledgements-)

---

<a id="overview"></a>
## Overview 🧾

This repository contains a **customer churn prediction** project implemented in a single Jupyter notebook:

- **EDA 🔍** and basic data checks (missing values, duplicates, distributions)
- **Preprocessing 🧹** using `ColumnTransformer`:
  - Numeric 🔢: median imputation + `RobustScaler`
  - Categorical 🔤: most-frequent imputation + `OneHotEncoder`
- **Modeling 🤖** using a unified scikit-learn `Pipeline`
- **Evaluation ✅** using 5-fold cross-validation (AUC / Recall / Accuracy) and a final test-set classification report

> ملاحظة 🧠: الـ notebook هو المصدر الأساسي لكل الخطوات والنتائج.

---

<a id="project-structure"></a>
## Project Structure 🗂️

اضغط على أي عنصر 👇 علشان يودّيك للقسم الخاص بيه:

- [`Dataset/` 🧩](#dataset) — training & testing CSV files
  - [`customer_churn_dataset-training-master.csv`](#dataset)
  - [`customer_churn_dataset-testing-master.csv`](#dataset)
- [`notebook.ipynb` 📒](#notebook) — full workflow (EDA → modeling → evaluation)

Tree 🌳:

```text
Customer churn system/
├─ Dataset/
│  ├─ customer_churn_dataset-training-master.csv
│  └─ customer_churn_dataset-testing-master.csv
└─ notebook.ipynb
```

---

<a id="dataset"></a>
## Dataset 🧩

Files 📁:

- **Train 🏋️‍♂️**: `Dataset/customer_churn_dataset-training-master.csv`
- **Test 🧪**: `Dataset/customer_churn_dataset-testing-master.csv`

Shapes (from the notebook) 📐:

- **Train**: \(440,833 \times 12\)
- **Test**: \(64,374 \times 12\)

Target column 🎯:

- **`Churn`** (binary)

Feature columns (as shown in the notebook preview) 🧾:

- `Age`, `Gender`, `Tenure`, `Usage Frequency`, `Support Calls`, `Payment Delay`,
  `Subscription Type`, `Contract Length`, `Total Spend`, `Last Interaction`

---

<a id="notebook"></a>
## Notebook (`notebook.ipynb`) 📒

What you’ll find inside 👇:

- **Libraries 📚**: `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `xgboost`
- **Split ✂️**: `train_test_split(..., stratify=y, test_size=0.2, random_state=42)`
- **Models compared (CV) 🧠**:
  - Logistic Regression (balanced)
  - Naive Bayes
  - Decision Tree (balanced)
  - Random Forest (balanced)
  - XGBoost

---

<a id="results"></a>
## Results 📊

### Cross-validation (5-fold) summary (sorted by AUC) 🧪

From the notebook output 🖨️:

| Model | AUC | Recall | Accuracy |
|---|---:|---:|---:|
| XGBoost | 0.997118 | 0.965895 | 0.977625 |
| Random Forest | 0.994896 | 0.961685 | 0.975243 |
| Decision Tree | 0.980909 | 0.961320 | 0.978056 |
| Naive Bayes | 0.978534 | 0.644580 | 0.798376 |
| Logistic Regression | 0.959670 | 0.871520 | 0.896440 |

### Test-set report (best CV model) 🧾

The notebook then fits the **best model by AUC 🏆** and prints a `classification_report` on the provided test file.

> Note ⚠️: The test report in the notebook shows **very high recall for class 1** and **very low recall for class 0**.  
> This usually indicates a threshold / calibration issue, class imbalance, or metric/label considerations. If you want, we can add:
> confusion matrix 🧩, ROC curve 📈, PR curve 📉, and threshold tuning 🎚️.

---

<a id="how-to-run"></a>
## How to Run ▶️

### 1) Create and activate a virtual environment (Windows) 🧪

```bash
python -m venv .venv
.\.venv\Scripts\activate
```

### 2) Install dependencies 📦

```bash
pip install -U pip
pip install pandas matplotlib seaborn scikit-learn xgboost jupyter
```

### 3) Launch Jupyter 🚀

```bash
jupyter notebook
```

Then open `notebook.ipynb` 📒.

---

## Notes 📝

- **Python version (from notebook metadata) 🐍**: 3.12.x
- The notebook reads data using relative paths like 🧭:
  - `Dataset\\customer_churn_dataset-training-master.csv`
  - `Dataset\\customer_churn_dataset-testing-master.csv`
  So keep the same folder structure ✅.

---

## Author ✍️

- **Name**: Mohammed

---

## Acknowledgements 🙏

- **Internship 🏢**: _Add the company/organization name here_
- **Mentors / Team 👥**: _Add names (or roles) of people who supported you_
- **Special thanks 💛**: _Anyone else you want to mention_

