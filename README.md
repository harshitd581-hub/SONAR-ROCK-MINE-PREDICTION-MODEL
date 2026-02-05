# Designed a SONAR-based Rock vs Mine prediction system using Machine Learning techniques.

### PROBLEM = This project is a Machine Learning–based binary classification system that predicts whether an object detected by SONAR signals is a Rock or a Mine.

It is a well-known benchmark problem used in data science and machine learning** to demonstrate classification techniques.


## Objective

The main goal of this project is to build a predictive model that can accurately classify underwater objects as:
- Rock (R) – Safe object  
  - Mine (M) – Dangerous object  

based on sonar signal reflections.


## Dataset Description

- Dataset Name: Sonar Dataset
- Total Samples: 208
- Features: 60 numerical attributes
- Target Variable:
  - `R` → Rock
  - `M` → Mine

Each feature represents the energy of a sonar signal reflected at a particular frequency.


## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook


## Machine Learning Algorithm

- Logistic Regression**
- Train-Test Split method
- Accuracy evaluation using `accuracy_score`

## Project Workflow

1. Import required libraries  
2. Load and analyze the dataset  
3. Data preprocessing  
4. Split data into training and testing sets  
5. Train the machine learning model  
6. Evaluate model performance  
7. Make predictions on new data 

##  Prediction Output

The model accepts 60 numerical input values** and predicts one of the following:
- Rock
- mine


## Model Performance

- Accuracy is calculated on both:
  - Training data
  - Testing data
- Performance may vary based on random state and data split


