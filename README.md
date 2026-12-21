# Diabetes Prediction from Medical Records

This repository contains the original uploaded Python project file, preserved **without changing its code**. 

## Project file

- `predict_diabetes_from_medical.py` — original uploaded code, copied as-is.

## Run in Google Colab

The original file uses Google Colab functionality (`google.colab.files`) and expects a dataset named `diabetes_dataset.csv`.

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `predict_diabetes_from_medical.py` or paste its contents into a notebook.
3. Run the notebook cells in order.
4. When prompted, upload `diabetes_dataset.csv` if needed.

The original script also contains code that attempts to download the Pima Indians Diabetes CSV automatically.

## Dependencies

The original code imports packages including:

- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- graphviz
- xgboost

In Google Colab, install any missing packages in a notebook cell. The project also uses Colab's built-in `google.colab` module.

## Dataset

The code uses the Pima Indians Diabetes dataset with these features:

`Pregnancies`, `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`, `DiabetesPedigreeFunction`, `Age`, and `Outcome`.

## Important note

This is an educational machine-learning project, not a medical diagnostic tool. Predictions should not be used for diagnosis or treatment decisions.
# 🩺 Diabetes Risk Assessment

A machine learning project that predicts diabetes risk using the
**Pima Indians Diabetes Dataset** (768 records, 8 medical features),
with an interactive frontend for patient input and CSV analysis.

![Dataset Graphs](assets/graphs.png)

## 📊 Dataset Insights

- **Total records:** 768
- **Non-diabetic:** 500 (65.1%)
- **Diabetic:** 268 (34.9%)
- Diabetic patients show clearly higher average **Glucose** (141 vs 110 mg/dL),
  **BMI** (35.1 vs 30.3) and **Age** (37.1 vs 31.2 years)

| Feature | Description |
| --- | --- |
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose, 2-hour test (mg/dL) |
| BloodPressure | Diastolic BP (mm Hg) |
| SkinThickness | Triceps skin fold thickness (mm) |
| Insulin | 2-hour serum insulin |
| BMI | Body mass index |
| DiabetesPedigreeFunction | Family history score |
| Age | Age in years |
| Outcome | 1 = Diabetic, 0 = Non-diabetic |

> ⚠️ Zeros in Glucose, BloodPressure, SkinThickness, Insulin and BMI
> are missing values and are replaced with the median during preprocessing.

## ✨ Features

- Patient risk assessment form with risk percentage
- CSV upload with instant dataset analysis
- Outcome distribution and average-value charts
- Multiple ML models: Logistic Regression, Random Forest, XGBoost

## 🛠️ Tech Stack

- Python, Pandas, NumPy
- Scikit-learn, XGBoost
- Matplotlib, Seaborn, Graphviz
- HTML, CSS, JavaScript, Chart.js

## 📦 Installation

```bash
git clone <your-repo-url>
cd diabetes-risk-assessment
pip install -r requirements.txt
```

`requirements.txt`:
```text
numpy
pandas
matplotlib
seaborn
scikit-learn
graphviz
xgboost
```

## ▶️ Usage

1. Download the dataset and save it as `diabetes_dataset.csv`
2. Open `diabetes_analysis.html` in a browser
3. Enter patient values or upload the CSV to view analysis and graphs

## 📁 Project Structure

```text
├── diabetes_analysis.html   # Frontend
├── diabetes_dataset.csv     # Dataset (768 rows)
├── requirements.txt
├── assets/
│   └── graphs.png           # EDA graphs
└── README.md
```

## ⚠️ Disclaimer

Educational screening tool only, not a medical diagnosis.
Please confirm any result with a doctor and proper lab tests.
