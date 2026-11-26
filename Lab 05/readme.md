# Lab 05 · Simple Linear Regression

**Course:** CS-3105 Machine Learning Lab
**Lab Instructor:** Engr. Muhammad Awais
**Name:** __Sughra Mumshad____________  **Roll No:** ____2024-SE-13__________

## Overview

This lab builds a price predictor for a used **Toyota Corolla GLI** in Pakistan using only the car's **age**. It covers the full workflow: preparing the data, splitting it into train and test sets, fitting a simple linear regression with the least squares method, testing it on unseen ads, and using it to predict prices.

**CLO 7 (C-3 Apply, PLO 4 Investigation):** Apply machine learning algorithms and assess their performance using appropriate evaluation metrics.

## Dataset

- **File:** `pakistan_used_cars_clean.csv` (cleaned OLX Pakistan used-car ads from Lab 03, Open Data Pakistan, 2021)
- **Full data:** 20,484 ads, 10 columns
- **Filter used (Corolla GLI only):** `Model == "Corolla GLI"`, `Transaction Type == "Cash"`, `Year` 2005 to 2018, `Price_lakh` between 5 and 40
- **After filtering:** 796 ads
- **Feature:** `Age = 2020 - Year` (created in the notebook)
- **Target:** `Price_lakh` (price in lakh PKR)

## Tasks

| Task | What was done |
|---|---|
| 1 | Loaded and filtered the data, summary statistics, correlation, scatter plot |
| 2 | Built `X` (Age, 2-D) and `y` (Price_lakh), 80/20 split with `random_state=42` |
| 3 | Least squares slope and intercept with NumPy (training data only) |
| 4 | Trained `LinearRegression` and confirmed it matches the NumPy result |
| 5 | MAE, MSE, RMSE, R² (formulas and sklearn), train vs test R², baseline |
| 6 | Fitted line plot, residual plot, five largest errors |
| 7 | Predicted prices for 2018, 2015, 2010 and 1995 cars |
| 8 | Written reflection |

## Results

| Item | Value |
|---|---|
| Correlation (Age, Price_lakh) | -0.896 |
| Train / test size | 636 / 160 ads |
| Slope b₁ | -1.146 lakh per year |
| Intercept b₀ | 23.967 lakh |
| Test MAE | 1.18 lakh PKR |
| Test RMSE | 1.64 lakh PKR |
| Test R² | 0.845 (train R² 0.790) |
| Baseline (training mean) | MAE 3.50 lakh, R² ≈ 0 |

**Predictions**

| Car | Age | Predicted price |
|---|---|---|
| 2018 Corolla GLI | 2 | 21.67 lakh |
| 2015 Corolla GLI | 5 | 18.24 lakh |
| 2010 Corolla GLI | 10 | 12.51 lakh |
| 1995 Corolla GLI | 25 | -4.68 lakh (not believable) |

## Key Findings

- Age has a strong negative relationship with price: each extra year lowers the predicted price by about 1.15 lakh PKR.
- The model does not overfit (test R² is not lower than train R²) and cuts the average error from 3.50 to 1.18 lakh compared with always guessing the mean.
- The largest errors come mostly from suspicious or incomplete ads (missing mileage or city), not from the line itself.
- The 1995 prediction is negative because a straight line extrapolates outside the 2 to 15 year range it was trained on.
- Limitation: age alone ignores mileage, condition and city.

## Files

- `Lab05.ipynb`: the completed lab notebook
  
