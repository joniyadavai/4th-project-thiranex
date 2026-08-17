# 🩺 Real-World Data Project — Health Domain

**Breast Cancer Diagnosis: Exploratory Analysis & Prediction**

An end-to-end applied data science project on the real-world **Breast Cancer Wisconsin (Diagnostic) dataset** — exploring diagnostic cell-nuclei measurements and building a predictive model to classify tumors as **Malignant** or **Benign**.

![Feature Importance](images/feature_importance.png)

## 📌 Project Overview

- **Domain:** Health / Medical Diagnostics
- **Dataset:** 569 patient records, 30 numeric diagnostic features derived from digitized images of fine needle aspirate (FNA) of breast masses (via `sklearn.datasets.load_breast_cancer`)
- **Task:** End-to-end binary classification — predict Malignant vs. Benign
- **Approach:** EDA → correlation analysis → preprocessing → model training (Logistic Regression & Random Forest) → evaluation → feature importance → conclusions

## 🗂️ Repository Structure

```
├── data/
│   └── breast_cancer_data.csv              # Dataset (569 records, 30 features + diagnosis)
├── notebooks/
│   └── Health_Prediction_Project.ipynb     # Full EDA + modeling notebook (outputs pre-rendered)
├── images/
│   ├── class_distribution.png
│   ├── feature_distributions.png
│   ├── concave_points_boxplot.png
│   ├── correlation_heatmap.png
│   ├── confusion_matrices.png
│   ├── roc_curve.png
│   └── feature_importance.png
├── reports/
│   └── Health_Prediction_Report.docx       # Structured findings report
├── requirements.txt
└── README.md
```

## 🔬 Methodology

1. **EDA** — class balance, feature distributions by diagnosis, correlation heatmap
2. **Preprocessing** — stratified 80/20 train/test split, feature standardization
3. **Modeling** — Logistic Regression (interpretable baseline) and Random Forest (ensemble, feature importances)
4. **Evaluation** — accuracy, precision, recall, F1-score, confusion matrices, ROC/AUC
5. **Interpretation** — top predictive features and clinical implications

## 📈 Model Results

| Model | Accuracy | Precision | Recall | F1-Score | AUC |
|---|---|---|---|---|---|
| Logistic Regression | 96.5% | 97.5% | 92.9% | 0.951 | 0.996 |
| Random Forest | 97.4% | 100.0% | 92.9% | 0.963 | 0.994 |

## 🔑 Key Findings

- Cell nuclei size and shape irregularity (`worst perimeter`, `worst area`, `worst/mean concave points`) are the strongest predictors of malignancy.
- Both models achieve over 96% accuracy and AUC above 0.99 — the features are highly separable and predictive.
- Random Forest slightly outperforms Logistic Regression on accuracy and precision, at the cost of interpretability.
- Recall for the malignant class (92.9%) is the most clinically important metric — a missed malignant case is far costlier than a false alarm.

## 💡 Recommendations

- Favor a decision threshold that boosts recall on the malignant class, since false negatives carry the highest clinical risk.
- Use the top 5–10 important features for a lighter, faster screening model.
- Pair model predictions with specialist review rather than fully automating diagnosis.
- Collect more malignant-class samples to reduce class imbalance in future iterations.

## 🛠️ Tech Stack

- Python 3, Pandas, NumPy, Matplotlib, Seaborn
- Scikit-learn (Logistic Regression, Random Forest, model evaluation)
- Jupyter Notebook
- Report generated as a Word document (`.docx`)

## 🚀 Getting Started

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
jupyter notebook notebooks/Health_Prediction_Project.ipynb
```

> The notebook already contains pre-run outputs, so all charts and results render directly on GitHub without needing to re-run any cells. The structured findings report is available separately in `reports/Health_Prediction_Report.docx`.

## ⚠️ Disclaimer

This project is for educational and applied-learning purposes only. It is **not** a certified diagnostic tool and should not be used for real clinical decision-making.

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
