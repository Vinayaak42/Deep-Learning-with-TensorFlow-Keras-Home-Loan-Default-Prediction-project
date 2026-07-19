# 🏦 Home Loan Default Prediction using Deep Learning

<p align="center">

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange?style=for-the-badge&logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-Neural%20Network-red?style=for-the-badge&logo=keras)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20Application-FF4B4B?style=for-the-badge&logo=streamlit)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</p>

---

# 📌 Project Overview

Financial institutions process thousands of loan applications every day. Determining whether an applicant is likely to repay a loan or default is one of the most critical challenges in the banking sector.

This project develops an **End-to-End Deep Learning model** using **TensorFlow and Keras** to predict the probability of loan default based on historical customer loan records.

The objective is to assist banks and lending institutions in making **data-driven lending decisions**, reducing financial losses, and improving overall risk management.

The complete pipeline includes:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Preprocessing
- Deep Learning Model Development
- Model Evaluation
- Prediction using Streamlit Web Application

---

# 🎯 Problem Statement

Banks face significant financial losses due to loan defaults.

Traditional manual assessment methods are time-consuming and often inaccurate. Machine Learning and Deep Learning techniques can analyze customer information efficiently and identify high-risk applicants before approving loans.

This project aims to classify loan applicants into:

- ✅ Fully Paid (Low Risk)
- ❌ Charged Off / Default (High Risk)

---

# 🚀 Technologies Used

| Category | Technologies |
|-----------|--------------|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-Learn |
| Deployment | Streamlit |
| Model Serialization | Joblib |

---

# 📂 Dataset Information

### Dataset Source

Historical Home Loan Dataset

### Target Variable

```
loan_status
```

### Target Classes

| Value | Meaning |
|--------|---------|
| 0 | Fully Paid |
| 1 | Charged Off (Default) |

The dataset contains both **categorical** and **numerical** customer attributes, including loan information, employment details, credit history, annual income, interest rate, and more.

---

# ✨ Features Implemented

✔ Data Cleaning

✔ Handling Missing Values

✔ Feature Engineering

✔ One-Hot Encoding

✔ Feature Scaling

✔ Train-Test Split

✔ Deep Neural Network

✔ Model Evaluation

✔ ROC Curve Analysis

✔ Prediction Probability

✔ Streamlit User Interface

---

# 🧠 Deep Learning Model Architecture

```
Input Layer
      │
      ▼
Dense (128, ReLU)
      │
Dropout
      │
Dense (64, ReLU)
      │
Dropout
      │
Dense (32, ReLU)
      │
Dense (1, Sigmoid)
```

### Activation Functions

- ReLU
- Sigmoid

### Loss Function

Binary Crossentropy

### Optimizer

Adam Optimizer

---

# 🔄 Project Workflow

```
Loan Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Feature Engineering
      │
      ▼
Data Preprocessing
      │
      ▼
Train-Test Split
      │
      ▼
Deep Learning Model
      │
      ▼
Model Training
      │
      ▼
Model Evaluation
      │
      ▼
Model Saving
      │
      ▼
Streamlit Deployment
```

---

# 📊 Model Performance

| Metric | Score |
|---------|-------|
| Training Accuracy | **98%** |
| Validation Accuracy | **95%** |

The model achieved high classification accuracy while maintaining good generalization performance on unseen data.

---

# 📈 Model Evaluation

## Training Accuracy

![Training Accuracy](Training_Accuracy.png)

---

## Training Loss

![Training Loss](Training_Loss.png)

---

## ROC Curve

![ROC Curve](ROC_Curve.png)

---

# 🌐 Streamlit Web Application

The trained Deep Learning model is deployed using **Streamlit**.

The application allows users to:

- Enter customer details
- Predict loan default probability
- Display prediction confidence
- Classify customers into Low Risk or High Risk

Run locally using:

```bash
streamlit run app.py
```

---

# 📁 Project Structure

```
Home-Loan-Default-Prediction
│
├── data
│
├── notebooks
│
├── models
│
├── screenshots
│
├── src
│
├── app.py
│
├── requirements.txt
│
├── README.md
│
└── LICENSE
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Home-Loan-Default-Prediction.git
```

Move into the project folder

```bash
cd Home-Loan-Default-Prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run app.py
```

---

# 💡 Applications

This project can be used by:

- Banks
- Credit Unions
- NBFCs
- Financial Institutions
- Lending Platforms
- Credit Risk Analysts

to reduce the risk of approving loans for customers who are likely to default.

---

# 📝 Conclusion

This project demonstrates how **Deep Learning** can be effectively applied to solve real-world financial risk assessment problems. By leveraging historical loan data, the model successfully predicts whether an applicant is likely to default, enabling financial institutions to make informed lending decisions.

The complete workflow—from data preprocessing and feature engineering to model training, evaluation, and deployment through a Streamlit web application—illustrates an end-to-end machine learning pipeline suitable for practical business use.

The developed solution achieves strong predictive performance while providing a user-friendly interface for real-time loan default prediction. This project highlights the potential of artificial intelligence in improving credit risk analysis, reducing financial losses, and supporting smarter lending strategies.

---

# 👨‍💻 Author

**Vinayak Kesti**

📧 Email: vinayakkesti42@gmail.com

🔗 LinkedIn: https://www.linkedin.com/in/vinayak-kesti-23148b244/

💻 GitHub: https://github.com/Vinayaak42

---

## ⭐ If you found this project helpful, please consider giving it a Star!
