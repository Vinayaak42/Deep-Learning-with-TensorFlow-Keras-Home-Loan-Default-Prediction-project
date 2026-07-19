# Home Loan Default Prediction using Deep Learning

## Project Overview

Banks receive thousands of loan applications every day.
Predicting whether a customer will default on a loan helps reduce financial risk.

This project uses TensorFlow/Keras Deep Learning to classify whether a customer is likely to default.

---

## Technologies Used

- Python
- TensorFlow
- Keras
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Streamlit
- Scikit-Learn

---

## Dataset

Source:
Historical Home Loan Dataset

Target Variable:
loan_status

Classes

0 -> Fully Paid

1 -> Charged Off

---

## Features

- Data Cleaning
- Missing Value Handling
- Feature Engineering
- One Hot Encoding
- Scaling
- Deep Neural Network
- Model Evaluation
- Prediction UI using Streamlit

---

## Model Architecture

Input Layer

↓

Dense(128, ReLU)

↓

Dropout

↓

Dense(64, ReLU)

↓

Dropout

↓

Dense(32, ReLU)

↓

Output Layer (Sigmoid)

---

## Accuracy

Training Accuracy:
98%

Validation Accuracy:
95%

---

## Project Workflow

Dataset

↓

EDA

↓

Preprocessing

↓

Feature Engineering

↓

Train Test Split

↓

Deep Learning Model

↓

Evaluation

↓

Save Model


---

## Prediction Result
### Training Accuracy

![Training_Accuracy](Training_Accuracy.png)

### Training Loss

![Training_Loss](Training_Loss.png)

### ROC Curve

![ROC_Curve](ROC_Curve.png)


---

