<!-- # Student Performance Prediction using Machine Learning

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
* Save model using `joblib` -->

<div align="center">

# <img src="https://img.icons8.com/fluency/48/artificial-intelligence.png" width="40"/> Predicting Student Performance Using ML

### Data-Driven Insights • Predictive Modeling • Educational Analytics

<p>
A machine learning-based application that predicts student performance using historical academic data, enabling data-driven insights and early intervention strategies.
</p>

<br/>

<a href="YOUR_LIVE_LINK_HERE" target="_blank">
  <img src="https://img.shields.io/badge/Live%20Application-Open-1E88E5?style=for-the-badge&logo=google-chrome&logoColor=white" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Machine%20Learning-Model-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/Scikit--Learn-Framework-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-Data%20Processing-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=plotly&logoColor=white"/>
<img src="https://img.shields.io/badge/License-MIT-2E7D32?style=for-the-badge"/>

</div>

---

## Overview

**Predicting Student Performance Using ML** is a machine learning project designed to analyze student data and predict academic performance based on various influencing factors.

The system processes input features such as study habits, previous scores, and demographic factors to generate predictions, helping educators identify at-risk students and improve outcomes through early intervention.

---

## Screenshots & Model Insights

<div align="center">

| Model Visualization | Prediction Output |
|--------------------|------------------|
| <img src="assets/model.png" width="400"/> | <img src="assets/output.png" width="400"/> |

</div>

### Explanation of Visuals

- **Model Visualization Image**  
  This image represents how the machine learning model understands relationships between different input features (such as study time, attendance, etc.) and student performance.  
  It may include plots like feature importance, regression lines, or distribution graphs used during training.

- **Prediction Output Image**  
  This shows the final prediction generated by the model.  
  Based on user input or dataset values, the model outputs a predicted score or performance category (e.g., pass/fail, grade, or score range).

---

## Key Features

- Predicts student academic performance using ML algorithms  
- Data preprocessing and feature engineering  
- Model training and evaluation  
- Visualization of data trends and model behavior  
- Real-time or batch prediction support  
- Helps identify performance patterns and risk factors  

---

## Technology Stack

<div align="center">

| Category | Technology |
|----------|-----------|
| Language | <img src="https://img.icons8.com/color/20/python.png"/> Python |
| ML Framework | <img src="https://img.icons8.com/color/20/artificial-intelligence.png"/> Scikit-learn |
| Data Processing | <img src="https://img.icons8.com/color/20/pandas.png"/> Pandas |
| Numerical Computing | <img src="https://img.icons8.com/color/20/numpy.png"/> NumPy |
| Visualization | <img src="https://img.icons8.com/color/20/combo-chart.png"/> Matplotlib |
| Notebook | <img src="https://img.icons8.com/fluency/20/jupyter.png"/> Jupyter |

</div>

---

## Project Structure

```
13_student_performance_ml/
├── dataset/
│   └── student_data.csv
├── notebooks/
│   └── model_training.ipynb
├── model/
│   └── trained_model.pkl
├── app.py (if applicable)
├── requirements.txt
└── assets/
    ├── model.png
    └── output.png
```

---

## Machine Learning Workflow

1. Data Collection  
2. Data Cleaning & Preprocessing  
3. Feature Selection / Engineering  
4. Model Training  
5. Model Evaluation  
6. Prediction Generation  

---

## Model Details

- Algorithm: (e.g., Linear Regression / Random Forest / Decision Tree)  
- Input Features: Study time, attendance, previous scores, etc.  
- Output: Predicted student performance (score/grade)  

---

## Getting Started

### Prerequisites

- Python 3.8+  
- Jupyter Notebook  

---

### Installation

```bash
git clone https://github.com/priyanildz/Student-Performance-ML.git
cd Student-Performance-ML
```

```bash
python -m venv venv
```

```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

```bash
pip install -r requirements.txt
```

---

### Run Project

#### Option 1: Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and run all cells.

#### Option 2: Python Script (if app.py exists)

```bash
python app.py
```

---

## Example Prediction Flow

1. Input student details (study hours, attendance, etc.)  
2. Data is preprocessed  
3. Model processes input  
4. Output predicted score/performance  

---

## Evaluation Metrics

- Accuracy / R² Score  
- Mean Squared Error (MSE)  
- Model comparison (if multiple models used)  

---

## Use Cases

- Educational institutions  
- Student performance tracking  
- Early risk detection  
- Academic analytics  

---

## Contributing

1. Fork repository  
2. Create new branch  
3. Commit changes  
4. Push to GitHub  
5. Open pull request  

---

## License

This project is licensed under the MIT License.

---

<div align="center">

Developed by  
<strong>priyanildz</strong>

</div>