# Fraud Detection

**Internship:** Oasis Infobyte (OIBSIP) | **Track:** Data Analytics | **Level:** 2

## Objective
Build a machine learning pipeline that detects fraudulent credit card transactions in a highly imbalanced dataset, using class imbalance handling (SMOTE) and metrics suited to fraud (Precision, Recall, F1, ROC-AUC).

## Dataset
Credit Card Fraud Detection (Kaggle): https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

The CSV file (about 150 MB) is not included in this repository because of GitHub's size limit. Download it from the link above and place it in this folder as `creditcard.csv`.

## Tools
Python, pandas, NumPy, scikit-learn, imbalanced-learn, matplotlib, seaborn, Jupyter Notebook

## Files
- `Fraud_Detection.ipynb`: the full pipeline (EDA, SMOTE, models, evaluation, discussion)

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
jupyter notebook Fraud_Detection.ipynb
```

## Results
Model performance and the discussion (best metric, scalability) are presented in the demo video and in the notebook.

