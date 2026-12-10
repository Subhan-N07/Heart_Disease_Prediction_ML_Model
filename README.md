# Heart_Disease_Prediction_ML_Model
This repository contains an exploratory data analysis (EDA), data preprocessing pipeline, and predictive modeling workflow for the Heart Failure Prediction Dataset (heart.csv). The primary objective is to uncover key clinical indicators associated with cardiovascular disease and prepare the dataset for machine learning classification.

# Heart Disease Prediction App

An interactive Streamlit web application that predicts heart disease risk from clinical input features using a trained machine learning model.

**Live Demo:** `https://cardiopredict-ml.streamlit.app/` 

> **Note:** This app is built for educational and demonstration purposes and is not a substitute for professional medical advice or clinical diagnosis.

## Features
* Interactive web interface built with **Streamlit** for entering patient clinical attributes.
* Real-time risk prediction powered by a pre-trained model loaded with `joblib` / `pickle`.
* Clean project structure ready for local execution and cloud deployment.

## Input Features
The model takes clinical inputs from the heart disease dataset (`heart.csv`):
* **Numeric:** `Age`, `RestingBP`, `Cholesterol`, `FastingBS`, `MaxHR`, `Oldpeak`
* **Categorical:** `Sex`, `ChestPainType`, `RestingECG`, `ExerciseAngina`, `ST_Slope`

## Project Structure
```text
├── app.py              # Streamlit application entry point
├── requirements.txt    # Python dependencies
├── model.pkl           # Trained model / preprocessing artifact (or .joblib)
└── README.md           # Project documentation
