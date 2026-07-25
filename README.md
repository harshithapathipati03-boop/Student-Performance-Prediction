# Student Performance Prediction Using Machine Learning

## Project Overview

This project uses Machine Learning techniques to predict a student's final academic score based on different academic and lifestyle factors.

The model considers features such as study hours, attendance percentage, previous score, sleep hours, and number of practice papers completed.

## Features Used

The following input features are used for prediction:

- Study Hours
- Attendance Percentage
- Previous Score
- Sleep Hours
- Practice Papers

The target variable is:

- Final Score

## Dataset

The dataset contains 500 student records with the following columns:

- Study_Hours
- Attendance
- Previous_Score
- Sleep_Hours
- Practice_Papers
- Final_Score

The dataset used in this project is synthetically generated for educational and demonstration purposes.

## Machine Learning Models

Two regression algorithms were implemented and compared:

1. Linear Regression
2. Random Forest Regression

## Model Performance

### Linear Regression

- MAE: 3.98
- RMSE: 4.80
- R² Score: 0.8465

### Random Forest Regression

- MAE: 4.49
- RMSE: 5.47
- R² Score: 0.8013

Linear Regression achieved the better R² score and was therefore selected as the final prediction model.

## Project Workflow

The project includes:

- Data Loading
- Data Exploration
- Data Cleaning
- Exploratory Data Analysis
- Data Visualization
- Correlation Analysis
- Feature Selection
- Train-Test Split
- Linear Regression
- Random Forest Regression
- Model Evaluation
- Model Comparison
- Feature Importance Analysis
- Student Performance Prediction

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Prediction System

The final system accepts student information such as:

- Study Hours
- Attendance
- Previous Score
- Sleep Hours
- Number of Practice Papers

It then predicts the student's final score and displays a performance category such as Excellent, Very Good, Good, Average, or Needs Improvement.

## Example Prediction

Example input:

- Study Hours: 8
- Attendance: 90%
- Previous Score: 82
- Sleep Hours: 7
- Practice Papers: 8

Example output:

Predicted Final Score: 91.87

Performance Level: Excellent

## Conclusion

The project demonstrates how Machine Learning regression algorithms can be used to analyze student-related factors and predict academic performance. Based on the model evaluation results, Linear Regression performed better than Random Forest Regression for this dataset.