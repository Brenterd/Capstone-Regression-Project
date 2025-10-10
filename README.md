# Capstone-Regression-Project


---

# 🧠 Mental Health Analysis using Machine Learning

## 📋 Project Overview

This project explores how factors like **screen time, social media activity, sleep duration, and stress levels** influence a person’s **mood score**. The aim is to build predictive machine learning models that can estimate mood levels and reveal key behavioral patterns affecting mental health.

---

## ⚙️ Workflow

### **1. Data Preprocessing**

* Cleaned and standardized all numeric features.
* Checked **multicollinearity using VIF (Variance Inflation Factor)** — although features were correlated, all were retained due to their psychological importance.

### **2. PCA (Principal Component Analysis)**

* Performed PCA to reduce dimensionality while preserving ~95% of the data variance.
* Helped simplify feature space, remove redundancy, and improve training efficiency.

### **3. SMOTE (Synthetic Minority Oversampling Technique)**

* Balanced the dataset by generating synthetic samples for minority classes.
* Ensured fair model learning and reduced bias.

### **4. Model Training and Evaluation**

Tested multiple regression algorithms across 5 different data splits (including the standard 80–20 split):

* **Linear Regression**
* **Linear SVR**
* **Decision Tree Regressor**
* **Random Forest Regressor**
* **AdaBoost Regressor**
* **Gradient Boosting Regressor**
* **XGBoost Regressor**
* **Artificial Neural Network (ANN)**

---

## 🧩 Key Insights

* High feature correlation required PCA for dimensional reduction.
* SMOTE effectively handled data imbalance and improved consistency.
* Ensemble and neural models showed potential for capturing non-linear relationships.

---

## 💡 Technologies Used

* **Python**
* **scikit-learn**, **xgboost**, **tensorflow/keras**
* **pandas**, **numpy**, **matplotlib**, **seaborn**

---

## 🚀 Future Work

* Hyperparameter tuning for optimal model performance.
* Model deployment using **Streamlit** or **Flask**.
* Integration of real-time data for continuous prediction.

---

## 👨‍💻 Author

**Charan Sai**
*Data Science Enthusiast | Machine Learning | AI*

---

