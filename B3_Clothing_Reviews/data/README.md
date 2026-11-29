# Data Directory — B3: Women's E-Commerce Clothing Reviews

This folder is reserved for the dataset used in **Project B3: Women's E-Commerce Clothing Reviews**.

> [!NOTE]
> Per the repository `.gitignore`, raw dataset files inside `data/` are never committed to git.

---

## Dataset Overview
- **Name:** Women's E-Commerce Clothing Reviews
- **Kaggle Source:** [nicapotato/womens-ecommerce-clothing-reviews](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews)
- **Total Records:** 23,486 customer reviews
- **Target Variable:** `Rating` (1 to 5 stars)
- **Key Features:**
  - `Title`: Review headline (merged with review text)
  - `Review Text`: Main review content
  - `Age`: Customer age
  - `Division Name`, `Department Name`, `Class Name`: Product taxonomy categories
  - `Positive Feedback Count`: Number of other customers finding the review helpful
  - *(Excluded)* `Recommended IND`: Excluded from model features to avoid target leakage

---

## How to Download and Set Up the Dataset

### Option 1: Manual Download (Recommended)
1. Visit the Kaggle dataset page:
   [https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews)
2. Log in and click the **Download** button to download `archive.zip` (or `womens-ecommerce-clothing-reviews.zip`).
3. Extract the downloaded ZIP archive.
4. Copy the file `Womens Clothing E-Commerce Reviews.csv` into this directory:
   ```text
   AI101-ML-Assignment/B3_Clothing_Reviews/data/
   ```

### Option 2: Using the Kaggle CLI
If you have configured your Kaggle API token (`~/.kaggle/kaggle.json`), you can download and extract it with:
```powershell
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews -p B3_Clothing_Reviews/data --unzip
```

Once the CSV file is placed in this folder, [B3_notebook.ipynb](../B3_notebook.ipynb) will automatically detect and load it.
