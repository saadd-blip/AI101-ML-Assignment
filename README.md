# AI-101 Machine Learning Assignment — Project A1

**University of Lahore — AI-101**  
**Project A1:** Breast Cancer Diagnosis from Cell-Nucleus Measurements

---

## Repository Structure

```text
AI101-ML-Assignment/
├── .gitignore
├── AI_DISCLOSURE.md
├── README.md
├── requirements.txt
└── A1_Breast_Cancer/
    ├── A1_notebook.ipynb
    ├── data/
    │   └── README.md
    ├── figures/
    │   ├── class_distribution.png
    │   ├── confusion_matrices.png
    │   ├── correlation_heatmap.png
    │   ├── roc_curves.png
    │   ├── top10_logreg_features.png
    │   └── top10_rf_features.png
    └── report/
```

---

## Dataset
- **Source:** Breast Cancer Wisconsin (Diagnostic) — loaded via `sklearn.datasets.load_breast_cancer()` (UCI Machine Learning Repository ID: 17).
- **Size:** 569 samples, 30 numerical features (`212` Malignant encoded as `1`, `357` Benign encoded as `0`).
- **Storage:** No raw dataset files are committed; see [A1_Breast_Cancer/data/README.md](A1_Breast_Cancer/data/README.md).

---

## Setup & Running the Notebook

1. Create and activate a Python 3.11 virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
3. Open and run [A1_Breast_Cancer/A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) from top to bottom.

---

## Key Results Summary
- **Models Compared (5-fold Stratified CV, `random_state=42`):** Logistic Regression, SVM (RBF), and Random Forest, with `StandardScaler` inside scikit-learn `Pipeline`s to prevent data leakage.
- **Best Model:** Logistic Regression (`C=1.0`, test ROC-AUC = `0.9960`).
- **Threshold Study (chosen on Training CV):** Lowering the decision threshold from `0.50` to `0.31` reduced test False Negatives from `3` to `1` and raised Malignant Recall from `0.9286` to `0.9762` (with False Positives unchanged at `1` and test Precision moving from `0.9750` to `0.9762`).
