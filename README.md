# 🚢 Titanic Survival Predictor

An interactive Machine Learning web application that predicts the survival probability of a Titanic passenger based on their personal and travel details.

The project uses a **Random Forest classification model** and is deployed as an interactive application using **Streamlit Community Cloud**.

## 📌 Project Overview

This project demonstrates an end-to-end Machine Learning workflow:

- Exploratory Data Analysis (EDA)
- Data preprocessing
- Feature preparation
- Classification model training
- Model evaluation
- Random Forest model selection
- Model serialization using Pickle
- Interactive prediction interface using Streamlit
- Cloud deployment

Users can enter passenger details such as passenger class, sex, age, fare, family information, and port of embarkation to obtain a predicted survival outcome and probability.

## 🤖 Machine Learning Model

The application uses a **Random Forest Classifier** to predict whether a passenger would have survived.

The trained model is saved as:

```text
titanic_best_model.pkl
