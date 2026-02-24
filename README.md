# Retail Sales MLR Analysis

This project demonstrates the practical use of Multiple Linear Regression (MLR) to analyze and explain retail clothing store sales using a real-world econometrics dataset. The objective is not model complexity, but interpretability, statistical validity, and economic relevance.

The analysis focuses on how operational, investment, and workforce-related factors influence total annual sales, showcasing MLR as a transparent and effective modeling choice for structured economic data.

---

## Dataset Overview

The dataset represents a cross-sectional snapshot of men's clothing stores in the Netherlands from 1990, consisting of 400 observations at the store level. Each observation corresponds to a single retail production unit.

Rather than treating this as a generic machine learning dataset, it is approached as an econometric data source where relationships between variables are economically motivated and statistically testable.

Key characteristics:
- Cross-sectional retail data
- Moderate dimensionality
- Mix of financial, labor, and investment indicators
- Suitable for explanatory modeling

The dataset originates from:
Verbeek, M. (2004). *A Guide to Modern Econometrics*, John Wiley and Sons, Chapter 3.

---

## Modeling Objective

The primary target variable is **total annual sales (`tsales`)**, measured in Dutch guilders.

The goal is to quantify how store characteristics and investment decisions relate to sales outcomes, while controlling for potential confounding effects using a multivariate framework.

Rather than optimizing for black-box prediction accuracy, this project emphasizes:
- Coefficient interpretability
- Statistical significance
- Economic intuition
- Model diagnostics

---

## Feature Selection Rationale

From the full dataset, a subset of variables was selected to reduce redundancy and limit multicollinearity while preserving explanatory power.

Selected features:
- `margin`: gross profit margin
- `nown`: number of owners or managers
- `hourspw`: hours worked per worker
- `inv1`: investment in shop premises
- `inv2`: investment in automation
- `start`: year the business started

Highly correlated or structurally overlapping variables were excluded to mitigate mutual causality bias and improve coefficient stability.

---

## Exploratory Data Analysis

The analysis includes:
- Summary statistics to understand scale and dispersion
- Correlation analysis to identify linear relationships
- Heatmap visualization to detect multicollinearity risks

This step informed both feature selection and model specification before regression was performed.

---

## Model Specification

A Multiple Linear Regression model was estimated using Ordinary Least Squares (OLS).

Formally:

tsales = β₀ + β₁margin + β₂nown + β₃hourspw + β₄inv1 + β₅inv2 + β₆start + ε

A constant term was included explicitly to ensure unbiased coefficient estimation.

---

## Train-Test Evaluation

The dataset was split into training and testing subsets using an 80/20 split with a fixed random seed to ensure reproducibility.

Model performance was evaluated using:
- R-squared
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

This provides both statistical and predictive perspectives on model quality.

---

## Why Multiple Linear Regression

MLR was chosen deliberately for this project because:
- The relationships are approximately linear and economically interpretable
- Coefficients directly quantify marginal effects
- Statistical significance testing is essential for inference
- Transparency matters more than raw predictive power

In applied economics and business analysis, MLR remains a foundational tool precisely because of these properties.

---

## Key Takeaways

- Investment decisions and labor structure have measurable effects on retail sales
- Proper feature selection is critical for stable inference
- Simple models can be powerful when aligned with domain knowledge
- Interpretability remains a competitive advantage in applied analytics

---

## Repository - https://github.com/AnubhavKarki/retail-sales-mlr-analysis

This project is intended as a clean reference implementation of applied regression analysis for retail economics and business intelligence use cases.