# Credit Card Fraud Detection using Random Forest

## Task 9 – AI & ML Internship

### Objective
Detect fraudulent credit card transactions using machine learning with Random Forest.

### Dataset
Kaggle Credit Card Fraud Detection Dataset

### Models Used
- Logistic Regression (Baseline)
- Random Forest Classifier

### Evaluation Metrics
- Precision
- Recall
- F1-Score

### Results
Random Forest performed better than Logistic Regression on imbalanced data.

### Deliverables
- Jupyter Notebook
- Feature Importance Plot
- Saved Model (.pkl)

### Tools
- Python
- Pandas
- Scikit-learn

## Recorded Notebook Results (Minority Fraud Class `1`)
Dataset is heavily imbalanced (`284,315` non-fraud vs `492` fraud), so minority-class Precision/Recall/F1 are more informative than overall accuracy (`1.00`).

| Model | Precision (Fraud) | Recall (Fraud) | F1 (Fraud) | Support |
|---|---:|---:|---:|---:|
| Logistic Regression | `0.84` | `0.69` | `0.76` | 98 |
| Random Forest | `0.94` | `0.82` | `0.87` | 98 |

## Setup Note
- `creditcard.csv.zip` is not bundled in this repository; download the dataset separately before re-running the notebook.
- Completed as part of the Elevate Labs AI & ML Internship (guided learning assignment).
