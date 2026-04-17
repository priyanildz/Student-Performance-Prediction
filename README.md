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

### Data Analysis • Feature Engineering • Predictive Modeling

<p>
A machine learning project focused on analyzing student data and understanding the key factors that influence academic performance using statistical insights and predictive modeling techniques.
</p>

<br/>

<img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Machine%20Learning-Model-FF6F00?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-Numerical-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/License-MIT-2E7D32?style=for-the-badge"/>

</div>

---

## Overview

**Predicting Student Performance Using ML** is a data-driven machine learning project that analyzes various factors affecting student academic results.

The goal of this project is not only to build a predictive model but also to understand how different features such as attendance, study hours, and previous grades contribute to student performance.

The project emphasizes **data analysis, visualization, and feature importance interpretation**, making it valuable for educational insights and decision-making.

---

## Screenshots & Analysis

<div align="center">

| Attendance vs Final Grade | Distribution of Grades |
|--------------------------|-----------------------|
| <img src="assets/Attendance vs Final Grade.png" width="400"/> | <img src="assets/Distribution of Final Grades.png" width="400"/> |

| Feature Importance | Study Hours Impact |
|-------------------|-------------------|
| <img src="assets/Feature Importance in Predicting Student Performance.png" width="400"/> | <img src="assets/Impact of Study Hours on Final Grade.png" width="400"/> |

</div>

---

## Explanation of Visualizations

### 1. Attendance vs Final Grade

This scatter plot shows the relationship between student attendance and final grades.

- Each point represents a student  
- The red regression line indicates the overall trend  
- There is a **positive correlation**, meaning higher attendance generally leads to better performance  

This helps the model learn that attendance is a contributing factor.

---

### 2. Distribution of Final Grades

This histogram represents how student grades are distributed.

- Most students fall within a mid-range score  
- The curve helps visualize density and spread  
- Useful for understanding data balance and variance  

This step is important for preprocessing and model reliability.

---

### 3. Feature Importance

This bar chart shows how much each feature contributes to the prediction.

- **PreviousGrade** → strongest influence  
- **StudyHoursPerWeek** → moderate influence  
- **AttendanceRate** → noticeable but smaller impact  
- Other features → minimal contribution  

This helps interpret the model and understand which factors matter most.

---

### 4. Impact of Study Hours

This box plot shows how study hours affect final grades.

- Increasing study hours shifts grade distribution upward  
- Variability reduces as study hours increase  
- Confirms that consistent study improves outcomes  

This reinforces patterns learned by the model.

---

## Key Features

- Data preprocessing and cleaning  
- Feature analysis and visualization  
- Correlation and trend analysis  
- Feature importance extraction  
- Model training and evaluation  
- Insight-driven interpretation  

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
| Environment | <img src="https://img.icons8.com/fluency/20/jupyter.png"/> Jupyter Notebook |

</div>

---

## Project Structure

```
13_Predicting_Student_Performance/
├── dataset/
│   └── student_data.csv
├── notebooks/
│   └── analysis_and_model.ipynb
├── model/
│   └── trained_model.pkl
├── requirements.txt
└── assets/
    ├── attendance_vs_grade.png
    ├── grade_distribution.png
    ├── feature_importance.png
    └── study_hours_impact.png
```

---

## Machine Learning Workflow

1. Data Collection  
2. Data Cleaning  
3. Exploratory Data Analysis (EDA)  
4. Feature Engineering  
5. Model Training  
6. Model Evaluation  
7. Insights & Interpretation  

---

## Model Details

- The model is trained using structured student data  
- Learns relationships between input features and final grade  
- Uses statistical patterns to estimate performance  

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

## Run Project

```bash
jupyter notebook
```

Open the notebook and execute all cells step-by-step.

---

## Use Cases

- Academic performance analysis  
- Identifying at-risk students  
- Educational data insights  
- Decision support for educators  

---

## Future Improvements

- Add real-time prediction interface  
- Deploy as a web application (Flask / Streamlit)  
- Improve model accuracy with advanced algorithms  
- Add more features and datasets  

---

## License

This project is licensed under the MIT License.

---

<div align="center">

Developed by  
<strong>priyanildz</strong>

</div>