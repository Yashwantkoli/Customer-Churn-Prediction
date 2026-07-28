# Customer Churn Prediction using Machine Learning

## 📌 Project Overview

Customer Churn Prediction is a Machine Learning project that predicts whether a customer is likely to leave (churn) or continue using a company's services. Predicting churn helps businesses identify at-risk customers and take proactive retention measures.

This project uses the **Telco Customer Churn Dataset** and applies data preprocessing, exploratory data analysis (EDA), feature engineering, and machine learning models to predict customer churn.

---

## 🎯 Objective

The primary objectives of this project are to:

* Analyze customer behavior and service usage.
* Identify the factors responsible for customer churn.
* Build and compare multiple machine learning models.
* Predict whether a customer will churn or not.
* Evaluate model performance using classification metrics.

---

## 📂 Dataset

**Dataset:** Telco Customer Churn Dataset

The dataset contains customer information such as:

* Customer ID
* Gender
* Senior Citizen
* Partner
* Dependents
* Tenure
* Phone Service
* Internet Service
* Contract Type
* Payment Method
* Monthly Charges
* Total Charges
* Churn (Target Variable)

**Target Variable**

* **Yes** → Customer Churn
* **No** → Customer Retained

---

## 🛠 Technologies Used

* Python
* Jupyter Notebook
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn (SMOTEENN)

---

## 📊 Project Workflow

### 1. Data Collection

* Load the Telco Customer Churn dataset.

### 2. Data Cleaning

* Handle missing values
* Convert data types
* Remove unnecessary columns

### 3. Exploratory Data Analysis (EDA)

* Customer distribution
* Churn distribution
* Correlation analysis
* Feature visualization
* Monthly charges analysis
* Tenure analysis

### 4. Data Preprocessing

* Label Encoding
* One-Hot Encoding
* Feature Scaling (if required)
* Train-Test Split

### 5. Handling Imbalanced Data

The dataset is imbalanced, so **SMOTEENN** is applied to balance the classes before model training.

### 6. Machine Learning Models

The following models can be trained and compared:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* Support Vector Machine (SVM)
* K-Nearest Neighbors (KNN)
* Gradient Boosting (Optional)

### 7. Model Evaluation

Performance is evaluated using:

* Accuracy Score
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Classification Report
* ROC-AUC Score

---

## 📈 Exploratory Data Analysis

The project includes visualizations such as:

* Churn Distribution
* Gender Distribution
* Contract Type Analysis
* Payment Method Analysis
* Monthly Charges Distribution
* Tenure Distribution
* Correlation Heatmap
* KDE Plots
* Count Plots

---

## 📁 Project Structure

```text
Customer-Churn-Prediction/
│
├── Customer_Churn_Prediction.ipynb
├── README.md
├── requirements.txt
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── images/
│   ├── churn_distribution.png
│   ├── correlation_heatmap.png
│   └── confusion_matrix.png
└── models/
    └── churn_model.pkl
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/Yashwantkoli/Customer-Churn-Prediction.git
```

Go to the project directory:

```bash
cd Customer-Churn-Prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
Customer_Churn_Prediction.ipynb
```

---

## 📊 Machine Learning Pipeline

```
Dataset
      │
      ▼
Data Cleaning
      │
      ▼
EDA
      │
      ▼
Feature Engineering
      │
      ▼
Train-Test Split
      │
      ▼
SMOTEENN
      │
      ▼
Model Training
      │
      ▼
Prediction
      │
      ▼
Model Evaluation
```

---

## 📌 Business Impact

Customer churn prediction enables businesses to:

* Improve customer retention
* Reduce revenue loss
* Identify high-risk customers
* Develop personalized marketing strategies
* Increase customer lifetime value

---

## 📚 Future Improvements

* Hyperparameter tuning using GridSearchCV or RandomizedSearchCV
* XGBoost implementation
* LightGBM implementation
* Model deployment using Flask or Streamlit
* Docker containerization
* Cloud deployment (Render, Railway, or AWS)
* Real-time churn prediction API

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

## 👨‍💻 Author

**Yashwant Kumar Koli**

GitHub: https://github.com/Yashwantkoli

---

## ⭐ If you found this project useful

Please consider giving this repository a **Star ⭐** to support the project and encourage future development.
