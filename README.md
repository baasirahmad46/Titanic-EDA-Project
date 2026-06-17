# Titanic Survival Prediction

**Tools used:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Overview
This project analyzes the Titanic passenger dataset to understand what factors 
influenced survival, and builds machine learning models to predict whether a 
passenger survived or not. The project covers the full data science workflow - 
from raw data to cleaned data, exploratory analysis, feature encoding, and 
model comparison.

## Dataset
The dataset used is the classic Titanic dataset from Kaggle, containing details 
of 891 passengers including age, sex, passenger class, fare, and survival status.

## What This Project Covers

**Exploratory Data Analysis (EDA)**
- Investigated survival patterns by sex, passenger class, age, and fare
- Visualized findings using count plots and histograms

**Data Cleaning**
- Handled missing values in Age (filled with mean), Cabin (dropped, 77% missing), 
  and Embarked (dropped 2 rows with missing values)
- Removed non-predictive columns: Name, Ticket, PassengerId

**Feature Encoding**
- Converted Sex into binary numeric values (0/1)
- One-hot encoded Embarked (port of boarding) into separate numeric columns

**Model Training and Comparison**
- Split data into training (80%) and testing (20%) sets
- Trained and compared Logistic Regression (with and without feature scaling) 
  and Random Forest classifiers
- Evaluated models using accuracy score and confusion matrix

## Results

| Model | Accuracy |
|---|---|
| Logistic Regression (no scaling) | 78.65% |
| Logistic Regression (scaled) | 77.53% |
| Random Forest | 75.28% |

Logistic Regression (without scaling) performed best and was selected as the 
final model, achieving 78.65% accuracy on unseen test data.

## Key Insights
- Women had a significantly higher survival rate than men
- 1st class passengers survived more often than 3rd class passengers
- Higher fare (linked to passenger class) was associated with higher survival
- Children had a relatively higher survival rate compared to other age groups

## Project Structure
Titanic_Project/

├── Data/

│   └── Titanic-Dataset.csv

└── Titanic_Survival_Prediction.ipynb

## How To Run
1. Clone this repository
2. Open `Titanic_Survival_Prediction.ipynb` in Jupyter Notebook
3. Run all cells in order
