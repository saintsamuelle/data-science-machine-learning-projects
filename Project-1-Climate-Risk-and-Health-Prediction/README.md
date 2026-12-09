# Climate Sensitivity Analysis Using Machine Learning

## Project Overview

This project applies data science and machine learning techniques to investigate patterns in climate sensitivity data and develop predictive classification models.

The objective is to explore the dataset, identify relevant patterns, preprocess the data, train machine learning models, evaluate their performance, and determine the features that contribute most to the model's predictions.

## Objectives

- Perform exploratory data analysis (EDA).
- Clean and preprocess the dataset.
- Engineer relevant features.
- Identify patterns and relationships within the data.
- Develop and compare classification models.
- Optimise model performance.
- Interpret model predictions and communicate findings.

## Dataset

The dataset contains 3,146 records and 13 original columns, including:

- Age
- Gender
- Geographical zone
- Average temperature
- Maximum temperature
- Minimum temperature
- Precipitation
- Latitude and longitude
- Climate sensitivity classification

A new feature, `temperature_range`, was created during feature engineering.

## Methodology

The project follows these stages:

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Feature engineering
5. Train-test splitting
6. Feature encoding and scaling
7. Model development
8. Model evaluation
9. Hyperparameter optimisation
10. Feature importance analysis

## Machine Learning Models

Three classification approaches were implemented:

- Logistic Regression
- Random Forest Classifier
- Optimised Random Forest Classifier using GridSearchCV

## Model Evaluation

Logistic Regression achieved the highest reported test-set performance among the three models, with:

- Accuracy: 73.65%
- Precision: 75.10%
- Recall: 89.02%
- F1 Score: 81.47%

## Key Findings

The analysis identified age as the most influential feature in the optimised Random Forest model, accounting for approximately 41.62% of its feature importance.

Other influential features included precipitation, temperature range, average temperature, and minimum temperature.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Project Files

- `Climate_Sensitivity_Analysis.ipynb`: Main analysis and machine learning notebook.
- `Climate_Sensitivity_Analysis.html`: Exported notebook for convenient viewing.
- `data/`: Dataset used in the analysis.
- `images/`: Supporting visualisations, where applicable.

## Conclusion

This project demonstrates the application of an end-to-end machine learning workflow, from exploratory data analysis and preprocessing to model development, evaluation, optimisation, and interpretation.

The results provide insights into the dataset and demonstrate how classification algorithms can be applied to investigate climate sensitivity patterns.

*Note: Model performance represents predictive associations in the available dataset and should not be interpreted as evidence of causal relationships.*
