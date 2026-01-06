## Employee Mental Health Prediction
This project implements an end-to-end Employee Mental Health Prediction system using Machine Learning to classify whether an employee needs mental health treatment or not.
Built with Python in Jupyter Notebook, this repository walks through data processing, model training, evaluation, and inference on employee mental health survey data.

## Project Overview
Employee mental health is critical for both individuals and organizations. By leveraging Machine Learning, this project aims to identify patterns in survey data to determine whether an employee might need mental health support. Early insights like these can help employers deploy support systems proactively, potentially reducing absenteeism and improving overall productivity

## Dataset
The repository uses employee survey data containing various features (demographic, workplace, personal history, etc.) that influence mental health conditions. The target label typically represents whether an employee is classified as needing treatment or not.
Dataset source: Included within this repository as .csv files.

## Machine Learning Workflow
1. Data Preprocessing
- Handle missing values
- Encode categorical features
- Normalize / scale data
- Train-test split

2. Model Training
Train classification models using algorithms such as:
- Logistic Regression
- Decision Tree
- Random Forest with Hyper Parameter Tuning such as GridsearchCV
- XGBoost
- AdaBoost

3. Model Evaluation
- Use accuracy and other metrics to evaluate model effectiveness
- Choose model with best performance for prediction

4. Inference
- Save the best model
- Use test data to generate predictions

## Results
The best performing model in this project achieved an accuracy of around 73% on the validation/test set — demonstrating reasonable predictive performance and offering insights into the factors associated with mental health needs.
