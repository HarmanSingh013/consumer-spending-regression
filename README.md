## Consumer Spending Using Multi-Model Regression

Direct mail marketing campaigns are expensive, and ROI depends on accurate predictions of how much individual customers will spend after receiving a catalog. This project builds and evaluates multiple regression models to forecast post-mailing consumer spending, comparing performance across the full customer base and among confirmed purchasers only.

---

## Problem Statement

Given behavioral and demographic features from a catalog company's customer database, predict the dollar amount a customer will spend following a mailing. The dataset contains 2,000 customers, with roughly half spending $0 (non-purchasers), creating a skewed distribution that challenges standard regression approaches.

---

## Scope of Work

- Load and explore the catalog mailing dataset (2,000 customers, mixed numeric and binary features)
- Normalize continuous features (`Freq`, `last_update_days_ago`, `1st_update_days_ago`) using `StandardScaler`
- Compare six regression models: Linear Regression, k-Nearest Neighbors, Regression Tree, SVM, Neural Network, and Ensemble Methods
- Apply nested cross-validation (5-fold outer, 3-fold inner) with `GridSearchCV` for hyperparameter tuning
- Evaluate on a held-out test set using RMSE
- Test two modeling approaches: (A) full dataset including non-purchasers, (B) purchasers-only subset

---

## How I Achieved It

The dataset was loaded from an Excel file (`consumer_spending_data.xlsx`, sheet `All Data`). The target variable `Spending` was separated from behavioral features. Numeric features were standardized while binary features were left unchanged. An 80/20 holdout split was applied before any fitting.

A nested cross-validation loop evaluated each model: the inner loop tuned hyperparameters using GridSearchCV, the outer loop estimated generalization performance. The model with the lowest mean RMSE was selected, retrained on the full 80% training set with best parameters, and evaluated on the 20% holdout.

---

## Technical Stack

- Language: Python
- Libraries: scikit-learn, pandas, numpy, LightGBM, XGBoost, matplotlib
- Data: `consumer_spending_data.xlsx` (catalog company customer dataset)

---

## Results

Task A (Full Dataset — All Customers):

| Model            | Nested CV RMSE | Best Parameters                              |
|------------------|----------------|----------------------------------------------|
| Linear Regression| 125.31         | N/A                                          |
| k-NN             | 137.18         | k=10, metric=euclidean                       |
| Regression Tree  | 143.43         | max_depth=5, min_samples_leaf=5              |
| SVM              | 133.13         | C=10, epsilon=1, kernel=linear               |
| Neural Network   | 123.33         | relu, (20,10) hidden layers, lr=0.001        |

Best model on holdout (Neural Network): RMSE = 125.18

The Neural Network marginally outperformed Linear Regression, suggesting that non-linear spending patterns exist but are difficult to capture given the high zero-inflation in the target variable.
