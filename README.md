# MSCS 634 — Lab 4: Regression Analysis with Regularization Techniques

## Purpose

This lab explores multiple regression techniques on the **Diabetes Dataset** from `sklearn.datasets`. The goal is to predict disease progression using various regression models and to understand how regularization can improve generalization.

**Models implemented:**  
- Simple Linear Regression (single feature — BMI)  
- Multiple Regression (all 10 features)  
- Polynomial Regression (degrees 2–5)  
- Ridge Regression (L2 regularization)  
- Lasso Regression (L1 regularization)  

**Evaluation metrics:** MAE, MSE, RMSE, R²

---

## Key Insights

1. **BMI alone** is a reasonable predictor but explains only a fraction of the variance.  
2. **Using all 10 features** (Multiple Regression) substantially improves R², confirming that multiple health indicators collectively offer stronger predictive power.  
3. **Polynomial Regression** at degree 2 provides marginal test-set improvement but at degree 3+ the model begins to overfit — training R² rises while test R² drops.  
4. **Ridge Regression** achieves similar performance to ordinary regression while shrinking coefficients, making the model more robust to multicollinearity.  
5. **Lasso Regression** drives some coefficients to exactly zero, performing automatic feature selection. This is especially useful when model interpretability is important.  
6. Moderate to small `alpha` values provide the best balance between bias and variance for both Ridge and Lasso on this dataset.

---

## Challenges & Decisions

- **Feature selection for Simple Regression:** BMI was chosen because it showed the highest correlation with the target variable.  
- **Polynomial degree selection:** Higher-degree polynomials (≥ 3) suffer from severe overfitting with only 442 samples and 10 features, producing more polynomial features than data points.  
- **Alpha tuning:** A grid of alpha values (0.01–100) was tested to illustrate the bias–variance trade-off inherent in regularization.

---

## Repository Contents

| File | Description |
|------|-------------|
| `Lab4_Regression_Analysis.ipynb` | Jupyter Notebook with all code, visualizations, and analysis |
| `README.md` | This file |

---

## How to Run

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
jupyter notebook Lab4_Regression_Analysis.ipynb
```
