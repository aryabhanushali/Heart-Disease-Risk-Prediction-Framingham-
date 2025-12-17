
Heart Disease Risk Prediction (Framingham)
This project builds an end-to-end machine learning pipeline to predict 10-year heart disease risk using data from the Framingham Heart Study. The goal is to create an interpretable, high-recall screening model.

Dataset
Framingham Heart Study
Target: TenYearCHD
Includes clinical and lifestyle features such as age, blood pressure, cholesterol, smoking, diabetes, and prior conditions. The outcome is imbalanced (~15% positive).

Approach
* Preprocessed data with imputation and scaling
* Trained Logistic Regression, Random Forest, and XGBoost
* Selected Logistic Regression for best generalization and interpretability

Evaluation
* Primary metric: ROC-AUC (~0.70 for logistic regression)
* Tuned decision threshold to prioritize recall

Threshold Tuning
Using a threshold of 0.30:
* Recall ≈ 0.89
* Few heart disease cases are missed
* Suitable for screening, not diagnosis

Explainability
* Interpreted model using odds ratios and SHAP
* Key risk factors: age, systolic blood pressure, smoking, sex, diabetes, hypertension
