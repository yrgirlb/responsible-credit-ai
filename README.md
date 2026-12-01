# responsible-credit-ai
A research project investigating deep learning, explainable AI and algorithmic fairness in credit-default prediction using Python.
# Responsible Credit AI
### Deep Learning, Explainable AI & Algorithmic Fairness in Financial Risk Prediction

**An independent research project exploring the trade-off between predictive performance, interpretability, and demographic fairness in machine-learning-based credit-default prediction.**

---

## 1. Overview

Artificial intelligence is increasingly used in financial institutions to assess credit risk and support lending decisions. Although advanced machine-learning models can improve predictive performance, they may also introduce challenges related to transparency, reliability, and algorithmic discrimination.

This project investigates whether deep-learning models can improve credit-default prediction while maintaining interpretability, calibration, and demographic fairness.

Using a publicly available financial dataset, the study compares traditional statistical learning methods with advanced machine-learning and deep-learning architectures.

## 2. Research Question

**Can deep learning improve credit-default prediction while maintaining interpretability, calibration, and demographic fairness?**

### Research objectives

- Compare statistical, machine-learning, and deep-learning approaches to credit-default prediction.
- Investigate the predictive performance of neural networks on structured financial data.
- Apply explainable AI techniques to understand model predictions.
- Evaluate demographic fairness across different population groups.
- Investigate the trade-off between predictive performance and fairness mitigation.

## 3. Dataset

**Default of Credit Card Clients — UCI Machine Learning Repository**

- 30,000 observations.
- 23 explanatory variables.
- Binary classification target: default payment next month.
- Demographic, credit, repayment-history, and financial variables.

Dataset: https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients

Citation: Yeh, I. (2009). Default of Credit Card Clients. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H

## 4. Methodology

The experimental framework will compare four predictive approaches:

| Model | Category |
|---|---|
| Logistic Regression | Statistical baseline |
| XGBoost | Gradient boosting |
| Multilayer Perceptron (MLP) | Deep learning |
| FT-Transformer | Attention-based deep learning |

### Explainability

- SHAP feature attribution.
- Global feature importance.
- Individual prediction explanations.
- Comparison of influential variables across models.

### Fairness evaluation

- Demographic parity difference.
- Equal opportunity difference.
- Equalized odds.
- Group-level precision and recall.
- Fairness mitigation experiments.

### Model evaluation

- Precision, Recall and F1-score.
- ROC-AUC and PR-AUC.
- Brier score.
- Probability calibration.
- Bootstrap confidence intervals.

## 5. Technology Stack

- **Programming:** Python
- **Deep Learning:** PyTorch
- **Machine Learning:** Scikit-learn, XGBoost
- **Explainable AI:** SHAP
- **Fairness:** Fairlearn
- **Data Analysis:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Development:** Jupyter Notebook, Google Colab

## 6. Repository Structure

```text
responsible-credit-ai/
│
├── data/
├── notebooks/
├── src/
├── results/
│   ├── figures/
│   └── tables/
├── reports/
├── app/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 7. Research Status

**Current stage:** Research design and data exploration.

The project is being developed through a reproducible experimental workflow. Results, visualisations, and research conclusions will be added after the experiments have been conducted.

## 8. Limitations and Ethical Considerations

This research uses historical data from Taiwan and does not establish the suitability of any credit-scoring model for Algeria or other populations.

Demographic fairness metrics are context-dependent and do not independently establish that a model is ethically or legally acceptable.

The project is intended for academic and educational research, not real-world lending decisions.

## 9. Future Directions

- Investigate robustness under different training sample sizes.
- Explore alternative tabular deep-learning architectures.
- Examine uncertainty estimation and model calibration.
- Extend the analysis to additional financial datasets.
- Investigate the implications of responsible AI for financial inclusion.

---

**Project type:** Independent Research Project  
**Domain:** Artificial Intelligence · Data Science · Responsible AI · Financial Analytics
