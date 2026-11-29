# Data Directory — A1: Breast Cancer Diagnosis

This folder is reserved for dataset documentation. **No raw dataset files are stored or committed in this repository.**

## How the Dataset Is Loaded
- In [A1_notebook.ipynb](../A1_notebook.ipynb), the dataset is loaded directly in Python using:
  ```python
  from sklearn.datasets import load_breast_cancer
  cancer = load_breast_cancer()
  ```
- **Original Source:** Breast Cancer Wisconsin (Diagnostic) dataset on the **UCI Machine Learning Repository (UCI ID: 17)**.
- **Size & Target:** 569 samples, 30 numerical cell-nucleus features, and a binary diagnosis target (`Malignant = 1`, `Benign = 0`).
