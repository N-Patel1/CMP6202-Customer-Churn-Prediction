# CMP6202 - Customer Churn Prediction

## Project Overview

In this project, we explore the topic of customer churn using supervised machine learning algorithms, specifically in the telecom industry. The purpose of the study was to predict the probability that a customer will leave a particular company, utilizing two algorithms, namely Logistic Regression and Random Forest.

## Dataset

- Dataset: Iranian Churn
- Source: UCI Machine Learning Repository
- Original records: 3,150
- Records after cleaning: 2,850
- Target variable: Churn
- Licence: Creative Commons Attribution 4.0 International (CC BY 4.0)

Dataset reference: Iranian Churn (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C5JW3Z

Licence: https://creativecommons.org/licenses/by/4.0/

## Machine Learning Models

- Dummy Classifier (Baseline)
- Logistic Regression
- Random Forest
- Tuned Logistic Regression
- Tuned Random Forest

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## How to Run

1. Download the notebook and CSV dataset from this repository.
2. Open the notebook using Google Colab 
3. Ensure the Customer Churn.csv file is available in the working directory.
4. Install the required Python libraries if necessary.
5. Run all code cells from top to bottom.

## Results

The original Random Forest achieved the highest test accuracy of 95.79% and an F1-score of 85.54%. The tuned Random Forest achieved the highest cross-validation F1-score of 85.73%.

## AI Assistance

ChatGPT was used to assist with some Python code i was unsure about, debugging and code documentation
