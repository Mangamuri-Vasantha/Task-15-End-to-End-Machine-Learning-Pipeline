# Task-15-End-to-End-Machine-Learning-Pipeline
# AI & ML Internship - Task 15  
## End-to-End Machine Learning Pipeline (Breast Cancer Dataset)

### 📌 Task Objective
The goal of this task is to build a complete **end-to-end machine learning pipeline** using Scikit-learn.  
The pipeline includes preprocessing (scaling + encoding) and model training in one flow to reduce data leakage and improve deployment readiness.

---

### 📂 Dataset Used
- **breast-cancer.csv**
- Dataset contains breast cancer features and a target label (example: `diagnosis`).

---

### 🛠 Tools & Libraries Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Joblib  

---

### ⚙️ Workflow Steps Followed
1. Load the dataset  
2. Separate features (X) and target variable (y)  
3. Identify numerical and categorical columns  
4. Apply preprocessing using:
   - `StandardScaler` for numerical features  
   - `OneHotEncoder` for categorical features  
   - Missing value handling using `SimpleImputer`  
5. Build a complete pipeline using:
   - `ColumnTransformer`
   - `Pipeline`
6. Split dataset into train/test sets  
7. Train pipeline and generate predictions  
8. Evaluate using:
   - Accuracy  
   - Precision  
   - Recall  
   - F1-score  
9. Save the trained pipeline as a `.pkl` file  

---

### 🧠 ML Pipeline Used
The pipeline includes:

- **Preprocessing**
  - Numerical columns → Median imputation + Scaling  
  - Categorical columns → Most frequent imputation + OneHotEncoding  

- **Model**
  - Logistic Regression

---

### 📊 Evaluation Metrics
The pipeline is evaluated on test data using:

- Accuracy  
- Precision  
- Recall  
- F1 Score  
- Classification Report  

---
