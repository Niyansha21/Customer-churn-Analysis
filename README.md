# 📊 Telco Customer Churn Analysis & Prediction

## 📌 Project Overview
This project analyzes the **Telco Customer Churn dataset** to understand customer behavior and predict whether a customer is likely to churn.  
It includes **data cleaning, exploratory data analysis (EDA), feature analysis, visualization, and machine learning model training** using multiple classification algorithms.

---

## 📂 Dataset Used
- **Dataset:** [Telco Customer Churn ](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
---

## 🛠 Tools & Technologies Used
- **Python**
- **Pandas & NumPy** – data manipulation
- **Matplotlib & Seaborn** – data visualization
- **Scikit-learn** – machine learning & evaluation
- **Jupyter Notebook**
---

## 🔄 Project Workflow

### 1️⃣ Data Loading
- Loaded dataset using `pandas.read_csv`
- Identified categorical and numerical columns

### 2️⃣ Data Cleaning & Preprocessing
- Dropped unique identifier column (`customerID`)
- Converted `TotalCharges` from object to numeric
- Handled missing values generated during conversion
- Removed customers with `tenure = 0`
- Verified no remaining null values

---

## 📊 Exploratory Data Analysis (EDA)

### 🔹 Churn Distribution
- Count plot used to understand overall churn ratio

### 🔹 Categorical Feature Analysis
Churn analyzed across multiple categorical variables:
- Gender  
- PhoneService  
- Dependents  
- Partner  
- SeniorCitizen  
- MultipleLines  
- OnlineSecurity  
- StreamingMovies  
- Contract  
- PaperlessBilling  
- PaymentMethod  

These comparisons help identify **high-risk churn segments**.

---

### 🔹 Numerical Feature Analysis
Used **violin plots, box plots, and KDE plots** for:
- `MonthlyCharges`
- `TotalCharges`
- `tenure`

This analysis highlights differences between churned and retained customers.

---

### 🔹 Correlation Analysis
- Converted categorical variables using factorization
- Generated correlation matrix
- Visualized using a masked heatmap

This helps identify relationships between features and churn.

---

## 🤖 Machine Learning Models

### 🔹 Train-Test Split
- 80% training, 20% testing
- Stratified split to preserve churn distribution

### 🔹 Models Implemented

#### 1️⃣ Logistic Regression
- Baseline classification model
- Evaluated using precision, recall, and F1-score

#### 2️⃣ Random Forest Classifier
- Ensemble-based model
- Improved performance over baseline

#### 3️⃣ CatBoost Classifier
- Handles categorical features directly
- Trained using identified categorical columns
- Achieved the best overall performance

---

## 📈 Model Evaluation
- Used **classification report**
- Visualized results using a **confusion matrix heatmap**

---

## 📌 Key Insights
- Month-to-month contract customers show higher churn
- Higher monthly charges increase churn probability
- Short-tenure customers are more likely to churn
- Electronic check payment method shows higher churn
- Long-term contracts improve customer retention

---
