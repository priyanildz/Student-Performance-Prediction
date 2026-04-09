# Student Performance Prediction using Machine Learning

## Overview

This project develops and evaluates multiple machine learning models to predict student final grades based on academic and behavioral features.

The goal is to understand key factors affecting performance and build a reliable regression model for prediction.

---

## Problem Statement

Predict a student’s **FinalGrade** using features such as:

* attendance rate
* study hours
* previous academic performance
* parental support
* extracurricular activities

---

## Dataset

* File: `student_performance_dataset.csv`

### Features:

* `StudentID`
* `Gender`
* `AttendanceRate`
* `StudyHoursPerWeek`
* `PreviousGrade`
* `ExtracurricularActivities`
* `ParentalSupport`
* `FinalGrade` (Target)

---

## Workflow

### 1. Data Preprocessing

* Handled missing values:

  * numerical → mean
  * categorical → mode
* Encoded categorical features using `LabelEncoder`

### 2. Exploratory Data Analysis (EDA)

* Distribution of final grades
* Study hours vs performance (boxplot)
* Attendance vs performance (correlation + regression plot)

### 3. Model Training

Trained and compared:

* Decision Tree Regressor
* Random Forest Regressor
* Linear Regression
* Gradient Boosting Regressor 

### 4. Model Evaluation

Used:

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* R² Score
* Cross-validation (5-fold)

---

## Results

| Model             | Performance |
| ----------------- | ----------- |
| Decision Tree     | Moderate    |
| Random Forest     | Good        |
| Linear Regression | Baseline    |
| Gradient Boosting | Best      |

**Best Model:** Gradient Boosting Regressor
**R² Score:** ~0.85–0.87
**Insight:** Model explains ~85% of variance in student performance

---

## 🔍 Key Insights

* **Previous Grade** is the strongest predictor
* Study hours and attendance show positive correlation
* Extracurricular activities have minor impact
* Gender has negligible influence on performance

---

## Validation

* Train vs Test R² checked → no major overfitting
* 5-fold cross-validation confirms model stability

---

## Tech Stack

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

1. Open the notebook
2. Run all cells sequentially
3. Analyze outputs and visualizations

---

## Future Improvements

* Use `OneHotEncoder` for better categorical handling
* Build pipeline using `Pipeline`
* Hyperparameter tuning (`GridSearchCV`)
* Deploy model using Streamlit
* Save model using `joblib`
