# Explainable Financial Fraud Detection and Transaction Risk Analytics

## Project Overview

This project focuses on detecting potentially fraudulent financial transactions using machine learning and explaining model predictions through SHAP (SHapley Additive exPlanations).

We developed a transaction risk analytics workflow using the IEEE-CIS Fraud Detection dataset, compared multiple classification models, and created interactive visualizations in Tableau.

## Objectives

- Detect fraudulent transactions using machine learning.
- Address the challenges of class imbalance.
- Compare Logistic Regression, Random Forest, LightGBM, and XGBoost.
- Evaluate model performance using fraud-relevant metrics.
- Explain predictions using SHAP.
- Classify transactions into risk categories.
- Present insights through interactive Tableau dashboards.

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- XGBoost
- LightGBM
- SHAP
- Plotly
- Tableau Public

## Dataset

We used the **IEEE-CIS Fraud Detection** dataset from Kaggle.

The original training dataset contains approximately 590,540 transactions. Due to computational constraints, we used a chronologically ordered subset of 160,000 transactions for model development.

Dataset: https://www.kaggle.com/competitions/ieee-fraud-detection

## Methodology

1. Data exploration and visualization.
2. Data cleaning and preprocessing.
3. Feature selection and transformation.
4. Chronological train, validation, and test splitting.
5. Training and comparison of four machine learning models.
6. Threshold optimization using validation data.
7. Final evaluation on unseen holdout data.
8. SHAP explainability analysis.
9. Transaction risk scoring and segmentation.
10. Interactive Tableau dashboard development.

## Model Performance

We selected XGBoost based on validation PR-AUC performance.

| Metric | Final Holdout Result |
|---|---|
| Accuracy | 97.11% |
| Precision | 64.34% |
| Recall | 42.89% |
| F1-Score | 51.47% |
| ROC-AUC | 0.8786 |
| PR-AUC | 0.5173 |

The decision threshold was optimized using validation data. Although the model achieved high overall accuracy, the recall indicates that some fraudulent transactions were still missed.

These results represent an academic prototype rather than a production-ready fraud detection system.

## Explainable AI

We used SHAP to understand how individual features contributed to model predictions.

This improves transparency by helping us identify which transaction characteristics influenced the model's fraud risk estimates.

## Transaction Risk Categories

We converted model scores into a 0–100 risk scale and grouped transactions into four categories:

- **Low:** Below 20
- **Medium:** 20 to below 50
- **High:** 50 to below 80
- **Critical:** 80 and above

These categories support risk analysis and visualization. They are separate from the optimized fraud classification threshold.

## Tableau Dashboards

We developed three dashboards:

1. **Fraud Detection Overview** — Risk distribution, fraud cases, and average risk scores.
2. **Transaction Risk Analysis** — Transaction amount versus risk score and transaction-level details.
3. **Model Performance & Explainability** — Model comparison and SHAP feature importance.

The Tableau workbook is included in this repository as a `.twbx` file.

## Repository Contents

This repository includes:

- Jupyter notebook containing the project implementation.
- Tableau packaged workbook containing the interactive dashboards.
- Final PowerPoint presentation.
- Six biweekly team progress reports.

## Limitations and Future Improvements

The project has several limitations, including class imbalance, missed fraud cases, a limited modeling subset, and evidence of overfitting.

Future work could include probability calibration, improved fraud recall, model monitoring, more extensive validation, and deployment testing.
