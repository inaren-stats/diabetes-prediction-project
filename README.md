# diabetes-prediction-project

# Diabetes Prediction Using Machine Learning and MongoDB

## Project Description

This project analyzes a diabetes dataset and builds machine learning models to predict diabetes outcomes. The project includes exploratory data analysis, data preprocessing, visualization, machine learning model development, model evaluation, MongoDB database queries, and RapidMiner model validation.

## Tools Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- MongoDB Compass
- RapidMiner / Altair AI Studio

## Methods

The project includes:
- Exploratory Data Analysis (EDA)
- Missing value handling
- Correlation heatmap
- Logistic Regression
- Random Forest Classification
- Confusion Matrix
- ROC Curve and AUC
- MongoDB database queries
- RapidMiner model evaluation

## Machine Learning Models

Two classification models were compared:

1. Logistic Regression
2. Random Forest Classifier

## Results

Random Forest and Logistic Regression were evaluated using accuracy, confusion matrix, ROC curve, and AUC. Random Forest showed strong predictive performance and was able to capture nonlinear relationships among diabetes-related variables.

## Database Implementation

The cleaned diabetes dataset was loaded into MongoDB as a collection named `patients` under the database `diabetes_db`. Several queries were performed, including filtering diabetic patients, patients older than 50, and patients with BMI greater than 35.

## RapidMiner Implementation

RapidMiner / Altair AI Studio was used to validate the machine learning workflow. Random Forest was implemented with a validation process, and the model achieved an accuracy of 74.03% with a confusion matrix.

## Conclusion
This project demonstrates how Python, MongoDB, and RapidMiner can be used together for healthcare data analysis and diabetes prediction.
