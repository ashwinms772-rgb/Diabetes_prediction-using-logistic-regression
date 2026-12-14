# Diabetes Prediction Using Logistic Regression

Binary classification project predicting diabetes (`Outcome`: `0` = No Diabetes, `1` = Diabetes) on the Kaggle Pima Indians Diabetes dataset (`diabetes.csv`) using Python, `pandas`, `scikit-learn`, `matplotlib`, and `seaborn`.

## Workflow
1. Load `diabetes.csv` and perform Exploratory Data Analysis (EDA)
2. Inspect outliers and replace medically invalid zeros (`0`) with `NaN` in `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, and `BMI`
3. Split data into training and test sets (`80/20`)
4. Apply median imputation and `StandardScaler`
5. Train Logistic Regression and evaluate using Accuracy, Precision, Recall, F1-score, ROC-AUC, Confusion Matrix, ROC Curve, and Feature Coefficients

## Note
Built for learning classification concepts on a small historical dataset; not intended for medical diagnosis.

