# IKEA Furniture Price Prediction

## Overview
- **Course:** Statistics & Data Science - Master's in Computational Social Science, UC3M
- **Tools:** R, glmnet, tidyverse, ggplot
- **Methods:** Regularized regression (Ridge, LASSO, Elastic Net), cross-validation, model comparison

## Project Description
This project analyzes IKEA furniture data to predict prices based on product features.
Multiple regularized regression techniques were compared to determine the optimal predictive model while managing multicollinearity.
Also, a final classification model to predict item discounts.

## Key Features
- Data preprocessing and exploratory analysis
- Implementation of Ridge, LASSO, and Elastic Net regression
- Cross-validation for hyper parameter tuning
- Model performance comparison and evaluation

## Files
- `code/analysis.rmarkdown` - Main analysis and Script Markdown
- `outputs/analysis.html` - Markdown html report output
- `outputs/eda.html` - Exploratory Data Analysis report and visualizations
- `data/ikea_data.csv` - data set

## Results
After applying a log transformation to the target variable price...
Elastic Net provided the best predictive performance for IKEA furniture pricing.
For the classification model, the best output was Lasso regression.
