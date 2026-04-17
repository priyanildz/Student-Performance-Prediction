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

# <img src="https://img.icons8.com/fluency/48/artificial-intelligence.png" width="40"/> Student Performance Prediction

### Machine Learning Model • Data-Driven Insights • Predictive Analytics

<p>
A machine learning-based web application that predicts student academic performance based on multiple input factors, helping identify trends and improve decision-making through data-driven insights.
</p>

<br/>

<a href="YOUR_LIVE_LINK_HERE" target="_blank">
  <img src="https://img.shields.io/badge/Live%20Application-Open-1E88E5?style=for-the-badge&logo=google-chrome&logoColor=white" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Machine%20Learning-Model-FF6F00?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Flask-WebApp-000000?style=for-the-badge&logo=flask&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-Data%20Processing-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/License-MIT-2E7D32?style=for-the-badge"/>

</div>

---

## Overview

**Student Performance Prediction** is a machine learning application designed to estimate a student's academic score based on various influencing factors such as study habits, background, and previous performance.

The system uses a trained ML model integrated with a Flask web interface to provide real-time predictions based on user input.

---

## Screenshots

<div align="center">

| Input Form | Prediction Result |
|------------|------------------|
| <img src="assets/input.png" width="400"/> | <img src="assets/output.png" width="400"/> |

</div>

---

## Understanding the Prediction (Based on Screenshots)

- The **Input Screen** allows users to enter student-related attributes such as:
  - Study time
  - Previous scores
  - Attendance or other influencing factors

- The **Prediction Screen** displays:
  - The **predicted performance score**
  - A clean and focused result output

### What the Model is Doing

- The model takes multiple input features
- Processes them using a trained algorithm
- Outputs a **numerical prediction (student score/performance)**

This reflects how different factors influence academic outcomes.

---

## Key Features

- Machine learning-based prediction system  
- Real-time prediction using Flask backend  
- User-friendly input form  
- Clean output display  
- Trained model integration  
- Data preprocessing using Pandas & NumPy  
- Scalable and modular project structure  

---

## Technology Stack

<div align="center">

| Category | Technology |
|----------|-----------|
| Language | <img src="https://img.icons8.com/color/20/python.png"/> Python |
| ML Library | <img src="https://img.icons8.com/color/20/artificial-intelligence.png"/> Scikit-learn |
| Backend | <img src="https://img.icons8.com/ios-filled/20/000000/flask.png"/> Flask |
| Data Processing | <img src="https://img.icons8.com/color/20/pandas.png"/> Pandas |
| Numerical Ops | <img src="https://img.icons8.com/color/20/numpy.png"/> NumPy |
| Model Storage | <img src="https://img.icons8.com/ios-filled/20/database.png"/> Pickle |

</div>

---

## Project Structure

```
13_student_performance_prediction/
├── app.py
├── model/
│   └── model.pkl
├── templates/
│   ├── index.html
│   └── result.html
├── static/
│   └── style.css
├── notebook/
│   └── training.ipynb
├── requirements.txt
└── assets/
    ├── input.png
    └── output.png
```

---

## Getting Started

### Prerequisites

- Python 3.8+
- pip installed

---

### Installation

```bash
git clone https://github.com/priyanildz/Student-Performance-Prediction.git
cd Student-Performance-Prediction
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

## Run Application

```bash
python app.py
```

Open:

```
http://127.0.0.1:5000
```

---

## Usage Flow

1. Enter student-related input values  
2. Submit the form  
3. Model processes input  
4. View predicted performance score  

---

## Machine Learning Workflow

1. Data Collection  
2. Data Preprocessing  
3. Feature Selection  
4. Model Training  
5. Model Serialization (Pickle)  
6. Integration with Flask  
7. Real-time Prediction  

---

## Model Details

- Supervised learning model  
- Trained on structured dataset  
- Outputs numerical prediction  
- Stored using Pickle for fast inference  

---

## Deployment

```bash
gunicorn app:app
```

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