# 📉 Customer Churn Prediction, Decision Tree & K-Means

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Supervised and unsupervised learning side by side: logistic regression for telecom churn, a decision tree for Iris species, and K-Means clustering to find groups without labels.

## 📊 Results

| Task | Model | Result |
|---|---|---|
| Telecom churn (2,132 train / 534 test) | Logistic Regression | 85.0% accuracy · ROC-AUC **0.74** · recall 0.27 |
| Iris species (30 test samples) | Decision Tree | **96.7%** accuracy |
| Iris without labels | K-Means (+ PCA for plotting) | clusters compared with the true species |

## ⚙️ How it works

1. **Churn:** one-hot encoding (68 features), scaling, logistic regression, ROC curve and confusion matrix.
2. **Decision tree:** trained on Iris, tree plotted, evaluated with precision/recall/F1.
3. **K-Means:** elbow method to pick *k*, clusters shown on 2 PCA components.

## 📁 Data

Put the files in a `data/` folder next to the notebook:
* `data/churn-bigml-80.csv` — [Telecom churn (BigML)](https://www.kaggle.com/datasets/mnassrib/telecom-churn-datasets) (also in this repo)
* `data/1) iris.csv` — Iris dataset (also in this repo)

## 🚀 Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook "Level_2.ipynb"
```

---

Built by **Zeyad Tantawy** as part of the Codveda Machine Learning internship (Level 2) · [LinkedIn](https://www.linkedin.com/in/zeyad-tantawy-6a5859314/) · [GitHub](https://github.com/Zeyad-Tantawy1)
