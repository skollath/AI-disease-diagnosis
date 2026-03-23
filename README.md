# AI-disease-diagnosis
AI-powered disease diagnosis system using ML, FastAPI, and Streamlit

# Disease Prediction Model

This repository contains the machine learning pipeline used to predict diseases based on symptoms.

## Scope

This repository includes:
- Data preprocessing
- Feature engineering
- Model training and evaluation

The application layer (API and UI) is not included.

## Dataset

The dataset maps symptoms to diseases using binary encoding, where each symptom is represented as a feature and the target variable is the disease.

## Model

The model uses an ensemble approach:
- Multinomial Naive Bayes
- Logistic Regression
- Soft voting for final prediction
