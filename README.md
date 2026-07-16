# Ecommerce Analysis

This is my analysis of a synthetic e-commerce dataset for the "Analyzing Customer Behavior for
E-commerce Insights" assignment. Since I did not have access to a real company's data, I
generated a fake dataset that looks like what a real online store might collect (customers,
website sessions, and orders).

## What this project does

1. Generates a synthetic dataset with customers, browsing sessions, and orders
2. Explores the data and cleans it (missing values, duplicate rows, bad entries)
3. Uses PySpark to process and aggregate the data
4. Engineers features like calendar info and lag features
5. Builds a simple model to forecast daily revenue (Linear Regression vs Random Forest)
6. Creates visualizations and pulls out some business insights

## Files

- `ecommerce.ipynb` is the main notebook, already run with all outputs and charts

## How to run it

```bash
pip install pandas numpy matplotlib scikit-learn pyspark jupyter
jupyter notebook ecommerce.ipynb
```

Note: PySpark needs Java installed on your machine (Java 11 or newer works fine). If you get a
Java related error when the Spark section runs, that is usually the fix.

## Summary of findings

- Cleaned bad ages, duplicate rows, and missing values in the raw data
- Used PySpark to aggregate daily revenue from the orders table
- Built calendar features (day of week, month, holiday season) and lag features (revenue from
  previous days)
- Compared a Linear Regression and a Random Forest for forecasting next day revenue, both landed
  around an R2 of 0.33 to 0.35
- Revenue is concentrated in a handful of product categories
- Revenue rises noticeably in November and December
- Conversion rate differs by device (mobile, desktop, tablet)

## Limitations

This dataset is synthetic, so it is cleaner and simpler than real customer data would be. The
forecasting model performance is decent but not great, which makes sense given the small number
of features used. With real data, more signals like marketing spend, promotions, or weather could
likely improve it further.
