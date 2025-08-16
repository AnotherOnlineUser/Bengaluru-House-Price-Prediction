# Bengaluru House Price Prediction using Machine Learning

This project explores **regression models** to predict **house prices** based on multiple housing features.  
The workflow includes **data preprocessing, feature engineering, model training, hyperparameter tuning, and evaluation**.

---

## 📌 Project Overview
The goal of this project is to build and compare machine learning models for predicting house prices.  
We implemented:
- **Linear Regression**
- **Lasso Regression**
- **Decision Tree Regressor**

We also applied **GridSearchCV** to fine-tune hyperparameters and select the best model.

---

## 📂 Dataset
- The dataset used: `Bengaluru_House_Data.csv`
- Contains housing features such as:
  - Location
  - Size (BHK)
  - Square footage
  - Number of bathrooms
  - Price

---

## ⚙️ Workflow
1. **Data Cleaning**
   - Removed missing values
   - Handled categorical features
   - Removed outliers  

2. **Feature Engineering**
   - Converted location into numerical values using one-hot encoding
   - Normalized numerical features  

3. **Modeling**
   - Applied multiple regression models
   - Used **GridSearchCV** for hyperparameter optimization  

4. **Evaluation**
   - Compared models using accuracy score (R²)
   - Selected best-performing model  

---

## 📊 Results
- The **best model** was selected using **GridSearchCV**.
- Achieved good prediction performance with reduced overfitting.

---


## 🛠️ Requirements
Since this project is based only on a Jupyter Notebook, you just need to install the dependencies manually.

### Install Jupyter
```bash
pip install notebook
```

### Install dependencies
```bash
pip install scikit-learn pandas numpy matplotlib
```

---
## 🚀 How to Run
- Clone or download this repository (or copy the notebook file).
- Open Jupyter Notebook:
```bash
jupyter notebook
```
- Navigate to the project notebook (.ipynb) and open it.
- Run all cells step by step to train and evaluate the models.
---

## 📈 Future Improvements
1. Add more advanced models (Random Forest, XGBoost, Gradient Boosting)

2. Deploy using Flask/Django + HTML frontend

3. Create an interactive dashboard (Streamlit/Power BI)

---
