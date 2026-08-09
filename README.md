# 📊 Customer Churn Prediction

A Machine Learning project that predicts whether a customer is likely to **churn (leave a service)** based on customer and service-related information.

The project uses **Logistic Regression** and **Random Forest** classification algorithms to predict customer churn and compare their performance.

## 📌 Project Overview

Customer churn is an important problem for businesses because losing customers can directly affect revenue.

This project applies machine learning techniques to identify customers who are likely to leave based on their historical and service-related information.

The system takes customer information as input and predicts whether the customer is likely to churn.

```text
Customer Data
      ↓
Data Preprocessing
      ↓
Feature Engineering
      ↓
Train/Test Split
      ↓
 ┌───────────────────┐
 │ Machine Learning  │
 │     Models        │
 └───────────────────┘
      ↓
 ┌──────────────┬──────────────┐
 │   Logistic   │   Random     │
 │  Regression  │   Forest     │
 └──────────────┴──────────────┘
      ↓
 Churn Prediction
```

## 🎯 Objectives

* Predict whether a customer is likely to churn.
* Analyze factors that contribute to customer churn.
* Apply classification algorithms to customer data.
* Compare Logistic Regression and Random Forest models.
* Help businesses identify customers who may be at risk of leaving.

## 🤖 Machine Learning Models

### 1. Logistic Regression

Logistic Regression is used as a classification model to predict the probability of a customer churning.

It provides an interpretable baseline for the churn prediction problem.

### 2. Random Forest

Random Forest is an ensemble learning algorithm that combines multiple decision trees to make predictions.

It can capture non-linear relationships between different customer attributes and churn behavior.

## 🔄 Machine Learning Workflow

1. Load the customer dataset.
2. Explore and understand the data.
3. Handle missing and duplicate values.
4. Perform data preprocessing.
5. Encode categorical variables.
6. Select relevant features.
7. Split the data into training and testing sets.
8. Train the Logistic Regression model.
9. Train the Random Forest model.
10. Evaluate and compare both models.
11. Predict customer churn for new customer data.

## 📊 Model Evaluation

The models can be evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

For churn prediction, **Precision and Recall** are particularly useful because identifying customers who are actually at risk of leaving is important.

## 📂 Dataset

The dataset contains customer-related information that can be used to identify churn patterns.

Typical customer attributes may include:

* Customer demographics
* Account information
* Service details
* Contract information
* Payment information
* Monthly charges
* Total charges

### Target Variable

```text
Churn
```

The target indicates whether a customer has left the service.

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **Matplotlib**
* **Seaborn**
* **Machine Learning**

## 📁 Project Structure

```text
Customer-Churn-Prediction/
│
├── dataset/
│   └── churn_data.csv
│
├── notebook/
│   └── customer_churn_prediction.ipynb
│
├── model/
│   ├── logistic_regression.pkl
│   └── random_forest.pkl
│
├── requirements.txt
└── README.md
```

> Update the folder and file names according to your actual project structure.

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Navigate to the Project

```bash
cd Customer-Churn-Prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Project

```bash
python app.py
```

## 🔮 Future Improvements

* Improve model performance through hyperparameter tuning.
* Handle class imbalance using suitable techniques.
* Add explainable AI techniques to understand churn predictions.
* Develop a web-based interface for customer churn prediction.
* Deploy the model for real-time predictions.

## 👩‍💻 Author

**Priyadharshini Venkatesan**

B.Tech – Artificial Intelligence & Data Science
Shiv Nadar University, Chennai
