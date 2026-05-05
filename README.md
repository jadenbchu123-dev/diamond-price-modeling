# Diamond Price Modeling

Analyzes how a diamond's physical characteristics (carat, cut, color, clarity) influence its price using linear regression.

## Dataset
The classic `diamonds` dataset — 53,940 diamonds with price and quality attributes from ggplot2/seaborn.

## What This Project Does
- Cleans the dataset (removes physically impossible records where dimensions equal zero)
- Explores price distributions across cut, color, and clarity grades
- Ordinally encodes quality features to preserve their natural ranking
- Builds two regression models: raw linear regression and a log-transformed version
- Compares model fit and prediction accuracy between both approaches
- Visualizes actual vs. predicted prices and feature coefficients

## Results
| Model | R² | MAE | RMSE |
|-------|----|-----|------|
| Linear Regression (raw) | 0.9125 | $787 | $1,174 |
| Log-Transformed Regression | 0.9523 | $455 | $867 |

## Key Finding
`carat` is the dominant price driver. Counterintuitively, `Ideal` cut diamonds average a lower price than `Premium` — because smaller diamonds (which are cheaper) more frequently receive Ideal cuts.

## Tools
Python, pandas, NumPy, scikit-learn, matplotlib, Jupyter Notebook

## How to Run
```bash
jupyter notebook diamond_price_modeling.ipynb
```
Run all cells top to bottom. The notebook will download the dataset automatically.
