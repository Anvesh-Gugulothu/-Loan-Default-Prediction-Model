# Loan Default Prediction Model

## 📌 Project Overview
This project implements a **Loan Default Prediction model** that classifies whether a borrower is likely to default on a loan based on historical financial and demographic data.  
The goal is to help financial institutions **assess credit risk** and make data-driven lending decisions.

---

## 📂 Dataset
The dataset contains borrower details, loan information, and repayment history.  
Key features typically include:
- Borrower demographics (age, income, employment status, education, etc.)  
- Loan details (loan amount, term, interest rate, etc.)  
- Credit history (past defaults, credit score, etc.)  

Target Variable:
- `1` → Loan Defaulted  
- `0` → Loan Repaid  

---

## ⚙️ Methodology
1. **Data Preprocessing**
   - Handled missing values  
   - Encoded categorical variables  
   - Normalized numerical features  

2. **Exploratory Data Analysis (EDA)**
   - Distribution of target variable  
   - Correlation analysis  
   - Feature importance visualization  

3. **Modeling**
   - Implemented multiple machine learning models (e.g., Logistic Regression, Random Forest, XGBoost)  
   - Tuned hyperparameters for best performance  

4. **Evaluation**
   - Accuracy  
   - Precision, Recall, F1-score  
   - ROC-AUC curve  

---

## 📊 Results
- Best model achieved **high ROC-AUC score** and balanced Precision/Recall.  
- Feature importance analysis revealed that **income, loan amount, credit history, and interest rate** are strong predictors of loan default.  

---

## 🛠️ Installation & Usage
### Requirements
- Python 3.8+  
- Jupyter Notebook  
- Required libraries:  
  ```bash
  pip install numpy pandas scikit-learn matplotlib seaborn xgboost
  ```

### Run the Project
1. Open the Jupyter notebook:  
   ```bash
   jupyter notebook Loan_Default_Prediction_Model_code.ipynb
   ```
2. Run all cells step by step to:
   - Load and preprocess data  
   - Train models  
   - Evaluate performance  

---

## 📌 Files
- **`Loan_Default_Prediction_Model_code.ipynb`** → Implementation code  
- **`README.md`** → Project documentation  

---

## 📢 Acknowledgments
- Dataset: (Specify source, e.g., Kaggle Loan Prediction Dataset)  
- Models: Scikit-learn, XGBoost  
