# Pandas_profiling
# 🩺 Diabetes Dataset Analysis

This project explores a medical dataset containing physiological measurements and indicators related to diabetes diagnosis. The goal is to identify trends, correlations, and potential issues such as missing or anomalous values.

---

## 📊 Column Descriptions

| Column                    | Description                                                                 |
|---------------------------|-----------------------------------------------------------------------------|
| `Pregnancies`             | Number of times the patient was pregnant                                    |
| `Glucose`                 | Plasma glucose concentration (oral glucose tolerance test)                  |
| `BloodPressure`           | Diastolic blood pressure (mm Hg)                                            |
| `SkinThickness`           | Triceps skinfold thickness (mm)                                             |
| `Insulin`                 | 2-Hour serum insulin (mu U/ml)                                              |
| `BMI`                     | Body Mass Index (weight in kg / height in m²)                               |
| `DiabetesPedigreeFunction`| Diabetes pedigree function (genetic influence measure)                      |
| `Age`                     | Age of the patient (years)                                                  |
| `Outcome`                 | Diabetes diagnosis result (0 = No, 1 = Yes)                                 |

---

## 🧮 Step 1: Exploration with Pandas

### 🔍 Loading and General Info
- Load the dataset using `pandas.read_csv()`
- Display column names, data types, and memory usage with `info()`
- Identify missing or zero values (e.g., `df.isnull().sum()`)

### 📈 Descriptive Analysis
- Use `describe()` to get statistics:
  - Mean, min, max, quartiles
- Detect unrealistic values (e.g., `Glucose = 0`, `BMI = 0`)

---

## 📑 Step 2: Exploration with ydata-profiling

### 📋 Interactive Report
- Generate report using `ProfileReport(df)`
- Report includes:
  - Column types, unique values, missing values
  - Distributions of numerical variables
  - Correlation matrices
  - Detection of outliers

### 🔎 Report Analysis
- Key columns with missing values: `Glucose`, `Insulin`, `BMI`
- Notable correlations:
  - `Glucose` strongly correlated with `Outcome`
  - `Age` and `Pregnancies` show trends with diagnosis
- Anomalies found in `SkinThickness` and `Insulin`

---

## 📝 Step 3: Summary of Observations

### 📌 Key Findings
- High glucose levels often linked to positive diagnosis
- Moderate correlation between `BMI` and `Outcome`
- Frequent zero or missing values in `Insulin`, `SkinThickness`, `BloodPressure`

### 🛠️ Recommendations
- Impute missing values (mean, median, or model-based)
- Handle outliers (e.g., winsorization or removal)
- Explore predictive modeling (logistic regression, decision trees)

---

## 🚀 Next Steps

- Deep data cleaning
- Visualizations with `matplotlib` or `seaborn`
- Modeling with `scikit-learn`
- Performance evaluation (accuracy, recall, precision)

---

> 📂 This file accompanies the notebook [`profiling_checkpoint1.ipynb`](https://github.com/Adamliman/Pandas_profiling/blob/main/profiling_checkpoint1.ipynb).

