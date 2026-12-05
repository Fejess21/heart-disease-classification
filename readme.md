# Heart Disease Classification

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A machine learning classification project that predicts the presence of heart disease based on clinical patient data. Developed as a semester assignment for a university **Machine Learning** course, this project demonstrates an end-to-end data science workflow: exploratory data analysis (EDA), data preprocessing, baseline modeling, model comparison, and feature importance interpretation.

> **Medical Disclaimer:** This model is intended strictly for educational and screening-aid purposes to highlight potentially high-risk cases. It is **not** a substitute for professional medical diagnosis.

---

## Table of Contents

- [Dataset](#dataset)
- [Exploratory Data Analysis & Preprocessing](#exploratory-data-analysis--preprocessing)
- [Methodology](#methodology)
- [Model Performance & Results](#model-performance--results)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Author](#author)

---

## Dataset

The project uses the **Cleveland** subset of the [UCI Machine Learning Repository – Heart Disease Dataset](https://archive.ics.uci.edu/dataset/45/heart+disease) (ID: `45`), fetched programmatically via the `ucimlrepo` package.

- **Observations:** 303 patients (297 after removing 6 rows with missing values)
- **Features:** 13 clinical attributes
- **Target Variable:** The original `num` column (ranging from `0` to `4`) was binarized according to standard literature practice:
  - `0`: No heart disease (164 samples)
  - `1`: Presence of heart disease (139 samples)

### Feature Summary

| Feature | Type | Description |
| :--- | :--- | :--- |
| `age` | Numerical | Age in years |
| `sex` | Binary | Sex (`1` = male, `0` = female) |
| `cp` | Categorical | Chest pain type (`1` = typical angina, `2` = atypical, `3` = non-anginal, `4` = asymptomatic) |
| `trestbps` | Numerical | Resting blood pressure (mm Hg) |
| `chol` | Numerical | Serum cholesterol (mg/dl) |
| `fbs` | Binary | Fasting blood sugar > 120 mg/dl (`1` = true) |
| `restecg` | Categorical | Resting ECG results (`0` = normal, `1` = ST-T abnormality, `2` = left ventricular hypertrophy) |
| `thalach` | Numerical | Maximum heart rate achieved during exercise |
| `exang` | Binary | Exercise-induced angina (`1` = yes) |
| `oldpeak` | Numerical | ST depression induced by exercise relative to rest |
| `slope` | Categorical | Slope of the peak exercise ST segment (`1`–`3`) |
| `ca` | Numerical | Number of major vessels colored by fluoroscopy (`0`–`3`) |
| `thal` | Categorical | Thallium stress test result (`3` = normal, `6` = fixed defect, `7` = reversible defect) |

---

## Exploratory Data Analysis & Preprocessing

- **Missing Values:** Only 6 rows (2.0% of the dataset) contained missing values (`ca`: 4, `thal`: 2). Due to the minimal proportion, these rows were dropped, leaving 297 complete records.
- **Key Predictive Insights:**
  - **Strong risk indicators:** `oldpeak`, `exang`, `ca`, and `thal` showed strong positive relationships with heart disease presence.
  - **Protective indicator:** `thalach` (maximum heart rate achieved) negatively correlated with heart disease.
  - **Weak predictors:** `chol`, `trestbps`, and `fbs` demonstrated limited standalone discriminative power.

---

## Methodology

1. **Train/Test Split:** Stratified 75% / 25% split (`222` training samples, `75` test samples) to preserve class balance (~46% positive class in both sets).
2. **Feature Scaling:** Applied `StandardScaler` (fitted strictly on the training set to prevent data leakage) for the linear model.
3. **Models Evaluated:**
   - **Baseline:** `DummyClassifier` (`strategy="stratified"`)
   - **Linear Model:** `LogisticRegression` (`max_iter=2000`)
   - **Ensemble Tree Model:** `RandomForestClassifier` (`n_estimators=200`)
4. **Interpretability:** Analyzed Logistic Regression coefficients (risk-increasing vs. protective features) and Random Forest Gini feature importances.

---

## Model Performance & Results

All models were evaluated on the held-out test set across five classification metrics:

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Baseline (DummyClassifier)** | 0.453 | 0.400 | 0.343 | 0.369 | 0.504 |
| **Logistic Regression** | 0.840 | 0.871 | 0.771 | 0.818 | 0.902 |
| **Random Forest** | **0.893** | **0.909** | **0.857** | **0.882** | **0.917** |

### Key Takeaways
- Both trained models substantially outperformed the stratified baseline.
- **Random Forest** achieved the best overall performance across every metric, reaching **89.3% accuracy**, **85.7% recall** (crucial in medical screening to minimize false negatives), and a **0.917 ROC-AUC**.
- **Logistic Regression** also performed strongly (**0.902 ROC-AUC**) while offering direct linear interpretability of risk factors.

---

## Tech Stack

- **Language:** Python
- **Data Manipulation:** `pandas`, `numpy`, `ucimlrepo`
- **Visualization:** `matplotlib`, `seaborn`
- **Machine Learning & Statistics:** `scikit-learn`, `scipy`

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Fejess21/heart-disease-classification.git
   cd heart-disease-classification
   ```

2. **Install the required dependencies:**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn scipy ucimlrepo jupyter
   ```

3. **Run the notebook:**
   ```bash
   jupyter notebook
   ```
   Open the project notebook and run all cells to reproduce the analysis, visualizations, and model evaluations.

---

## Author

**Kristóf Fejes**  
*University Machine Learning Course Project*
