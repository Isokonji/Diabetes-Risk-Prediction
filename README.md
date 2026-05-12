# Diabetes-Risk-Prediction
A complete end‑to‑end machine learning project predicting three diabetes‑risk categories. Prediabetes, Low Risk, High Risk using clinical, lifestyle, and metabolic biomarkers.
Project Overview
This project analyzes a 6,000‑record clinical dataset and builds multiple ML models to classify diabetes risk.
It includes preprocessing, EDA, multicollinearity checks, feature importance, model comparison, hyperparameter tuning, ROC‑AUC evaluation, and SHAP explainability.

**DATASET**
**Rows**: 6000
**Features**: 19

Includes:

*Metabolic markers (glucose, HbA1c, insulin)

*Body composition (BMI, waist circumference)

*Lipids (cholesterol, triglycerides)

*Lifestyle factors (sleep, calories, sugar intake, activity)

*Demographics(Age, Gender)

**No missing values detected.**

**PREPROCESSING**

*Label Encoding for categorical variables

*Outlier inspection → retained (clinically plausible)

*RobustScaler for outlier‑resistant scaling

*SMOTE applied only to training data to balance classes

*Multicollinearity checked using VIF (all features retained for clinical interpretability)

**EXPLORATORY ANALYSIS**

Correlation analysis showed strongest predictors:

*Fasting glucose

*HbA1c

*Insulin

*BMI

*Waist circumference

*Triglycerides & cholesterol

Lifestyle factors had moderate influence; demographics minimal.

**Models Trained**

Logistic Regression

Support Vector Machine (SVM)

Random Forest

K‑Nearest Neighbors (KNN)

**MODEL PERFORMANCE**

This shows the model used and the accuracy score 

**Logistic Regression**:0.935

**SVM**:	0.935

**Random Forest**:	0.917

**KNN**:	0.851

**Best model: Logistic Regression (after tuning)**

**HYPERPARAMETER TUNING**

GridSearchCV optimized:

**C**: [0.01, 0.1, 1, 10]

**Penalty**: L1, L2

**Solver**: liblinear

**Tuned Accuracy**: 0.93


**ROC‑AUC**
Micro‑average AUC: 0.98

Prediabetes: 0.99

Low Risk: 0.99

High Risk: 0.96


**Explainability (SHAP)**

Top contributors:

*Glucose

*HbA1c

*BMI

*Insulin

*Waist circumference


**Conclusion**

The tuned Logistic Regression model provides:

High accuracy

Excellent high‑risk recall

Strong interpretability

Clinically aligned feature importance

Perfect for healthcare analytics and early‑risk screening.


LINK TO GOOGLE COLAB CODE
[https://colab.research.google.com/drive/1nFg8DKhYzUvuQA_1V3Ddz5wqOyFnbv1Q](https://colab.research.google.com/drive/1nFg8DKhYzUvuQA_1V3Ddz5wqOyFnbv1Q?usp=sharing)


