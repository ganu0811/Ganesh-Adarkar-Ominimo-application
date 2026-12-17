# Motor Insurance Claim Frequency Analysis

## Project Overview

This project focuses on analyzing motor insurance policy data to understand the factors influencing claim frequency and develop predictive models for estimating expected insurance claims.

The objective is to build an end-to-end analytical workflow covering **data cleaning, exploratory data analysis (EDA), feature engineering, and frequency modeling** using actuarial and machine learning techniques.

The analysis aims to identify key risk factors associated with motor insurance claims and evaluate statistical models that can accurately estimate claim frequency at the policy level.

## Project Objectives

- Perform data quality assessment and preprocess raw motor insurance policy data.
- Identify anomalies, outliers, and inconsistencies in policy-level variables.
- Conduct exploratory data analysis to understand claim frequency distributions and relationships between risk factors.
- Engineer relevant features to improve model interpretability and predictive performance.
- Develop and evaluate statistical and machine learning models for claim frequency prediction.
- Assess model performance using actuarial evaluation metrics.

## Project Structure

The project is organized into three main stages:

### 1. Data Cleaning and Preprocessing

This stage focuses on understanding the raw dataset, addressing data quality issues, and preparing a modeling-ready dataset.

**Key activities:**

- **Data Inspection:** Examined dataset dimensions, data types, missing values, and descriptive statistics for key variables such as `ClaimNb`, `Exposure`, `VehAge`, `DrivAge`, `BonusMalus`, and `Density`.
- **Outlier Detection:** Identified extreme observations and suspicious values, particularly in `ClaimNb` and `Exposure`.
- **Outlier Treatment:** Applied predefined upper thresholds to selected variables:
  - `VehAge`: 30
  - `DrivAge`: 90
  - `BonusMalus`: 150
  - `ClaimNb`: 4
  - `Exposure`: 1
- **Feature Engineering:** Created a logarithmic transformation of population density (`LogDensity`) to address the skewness in the original `Density` variable.
- **Portfolio-Level Analysis:** Calculated key portfolio metrics, including total exposure, total claims, and annualized claim frequency.
- **Data Export:** Saved the processed dataset as `data_cleaned.parquet` for downstream analysis and modeling.

### 2. Exploratory Data Analysis (EDA)

This stage investigates the distribution of insurance claims and explores relationships between policy characteristics and claim frequency.

**Key activities:**

- **Claim Distribution Analysis:** Examined the distribution of `ClaimNb` to understand claim patterns across the insurance portfolio.
- **Zero-Claim Analysis:** Evaluated the proportion of policies with zero claims to understand the prevalence of zero-claim observations.
- **Risk Factor Analysis:** Investigated relationships between claim behavior and categorical variables, including vehicle fuel type (`VehGas`).
- **Exposure-Weighted Analysis:** Compared claim frequency across different risk groups using total claims divided by total exposure, rather than relying solely on raw claim counts.

The EDA provides insights into portfolio characteristics and helps identify potentially significant predictors for frequency modeling.

### 3. Claim Frequency Modeling

The modeling stage focuses on predicting the expected number of claims for each insurance policy while accounting for differences in policy exposure.

**Target Variable:**

The analysis considers policy-level claim frequency:

\[
\text{Claim Frequency} = \frac{\text{ClaimNb}}{\text{Exposure}}
\]

However, the modeling framework uses claim counts (`ClaimNb`) as the response variable and accounts for exposure through an appropriate offset or weighting mechanism.

**Key activities:**

- **Target and Exposure Handling:** Incorporated exposure into the modeling framework to account for varying policy durations.
- **Train-Test Split:** Divided the dataset into training and testing subsets to evaluate model generalization on unseen observations.
- **Model Development:** Explored statistical and machine learning approaches suitable for count data.

**Models Considered:**

1. **Poisson Generalized Linear Model (GLM)**
   - Used as an interpretable actuarial baseline.
   - Applies a log link function to model expected claim counts.
   - Incorporates log exposure as an offset to estimate claim frequency.

2. **Gradient Boosting Models (LightGBM / XGBoost)**
   - Designed to capture nonlinear relationships and interactions between risk factors.
   - Uses Poisson-based objectives for count prediction.
   - Provides a flexible alternative to traditional parametric frequency models.

**Model Evaluation:**

Models are evaluated using the following metrics:

- **Poisson Deviance:** Primary evaluation metric for assessing the goodness of fit of count-based predictions.
- **Actual vs. Predicted Claims:** Compares aggregate predicted claims against actual claims to assess portfolio-level calibration and balance.

## Key Variables

The dataset contains policy-level information and risk characteristics relevant to motor insurance claim frequency analysis.

| Variable | Description |
|---|---|
| `ClaimNb` | Number of claims reported by the policyholder |
| `Exposure` | Duration of insurance coverage, expressed in years |
| `VehAge` | Age of the insured vehicle |
| `DrivAge` | Age of the driver |
| `BonusMalus` | Bonus-malus insurance rating factor |
| `Density` | Population density of the policyholder's region |
| `VehGas` | Fuel type of the insured vehicle |
| `LogDensity` | Log-transformed population density |

## Technology Stack

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Data Storage:** Parquet
- **Statistical Modeling:** Statsmodels / Scikit-learn
- **Machine Learning:** LightGBM / XGBoost
- **Development Environment:** Jupyter Notebook

## Project Workflow

The overall analytical workflow follows these stages:

1. Raw Data
2. Data Inspection and Cleaning
3. Outlier Detection and Treatment
4. Feature Engineering
5. Exploratory Data Analysis
6. Train-Test Split
7. Claim Frequency Modeling
8. Model Evaluation and Portfolio Calibration

## Expected Outcomes

The project aims to:

- Develop a structured and reproducible motor insurance claim frequency modeling workflow.
- Understand how policyholder and vehicle characteristics influence claim frequency.
- Establish an interpretable actuarial baseline using Poisson GLM.
- Evaluate machine learning approaches for capturing complex risk relationships.
- Assess predictive performance and aggregate portfolio-level calibration.

## Conclusion

This project demonstrates the application of statistical modeling and machine learning techniques to motor insurance claim frequency analysis.

By combining actuarial modeling principles with exploratory data analysis and predictive techniques, the workflow provides a foundation for understanding insurance risk characteristics and estimating expected claim frequency at the policy level.