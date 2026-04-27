# Linear and Logistic Regression Projects

This repository contains beginner-friendly machine learning projects focused on linear regression and logistic regression. Each folder includes a dataset (`.csv`) and a Jupyter Notebook (`.ipynb`) with model development, training, and evaluation.

## Project Overview

### 1. Brain Weight (Linear Regression)
- **Goal:** Predict brain weight from related numerical features.
- **Type of model:** Linear Regression
- **Folder:** `Brain Weight/`
- **Files:**
  - `brainweight.csv`
  - `linear_regression.ipynb`

### 2. Breast Cancer Classification (Logistic Regression)
- **Goal:** Classify whether a tumor is likely benign or malignant.
- **Type of model:** Logistic Regression (binary classification)
- **Folder:** `Breast Cancer Classification/`
- **Files:**
  - `breast-cancer.csv`
  - `Breast Cancer Classification.ipynb`

### 3. SUV Sales Prediction (Logistic Regression)
- **Goal:** Predict whether a customer is likely to purchase an SUV based on input features.
- **Type of model:** Logistic Regression (classification)
- **Folder:** `SUV sales Prediction/`
- **Files:**
  - `SUV_Predictions.csv`
  - `SUV sales Prediction.ipynb`

### 4. Titanic Dataset Logistic Regression
- **Goal:** Predict passenger survival on the Titanic dataset.
- **Type of model:** Logistic Regression (binary classification)
- **Folder:** `Titanic dataset logistic regression/`
- **Files:**
  - `Titanic-Dataset.csv`
  - `Titanic dataset logistic regression.ipynb`

## Common Workflow Used in the Notebooks

Most notebooks typically follow this process:
1. Import libraries (NumPy, Pandas, Matplotlib/Seaborn, scikit-learn).
2. Load and inspect the dataset.
3. Clean and preprocess data (missing values, encoding, scaling if needed).
4. Split into training and testing sets.
5. Train the model.
6. Evaluate performance:
   - **Linear Regression:** MAE, MSE, RMSE, R²
   - **Logistic Regression:** Accuracy, confusion matrix, precision, recall, F1-score
7. Interpret results and predictions.

## Requirements

To run the notebooks, install:
- Python 3.8+
- Jupyter Notebook or JupyterLab
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

Install dependencies with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

## How to Run

1. Open this project in VS Code or Jupyter.
2. Navigate to any folder.
3. Open the corresponding `.ipynb` notebook.
4. Run cells from top to bottom.

## Learning Focus

This repository is useful for practicing:
- Difference between regression and classification
- End-to-end ML workflow in notebooks
- Model evaluation and interpretation
- Working with real CSV datasets

## Notes

- These projects are educational and may be extended with feature engineering and hyperparameter tuning.
- You can compare model outputs across datasets to understand where linear vs logistic regression is most appropriate.
