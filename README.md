# Stroke Risk Factor & Predictive Data Analysis

An exploratory and statistical analysis in R investigating demographic, lifestyle, and clinical predictors of stroke using the Kaggle Stroke Prediction Dataset.

## Overview
This project examines which patient characteristics are truly associated with stroke incidence and separates direct clinical drivers from age-confounded variables. Using hypothesis testing, stratified linear modeling, correlation matrices, and multivariable regression, the analysis demonstrates how age acts as a major threshold confounder in observational health data.

## Dataset
* **Source:** [Stroke Prediction Dataset on Kaggle](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset/data) (by `fedesoriano`)
* **Raw Observations:** 5,110 patient records
* **Cleaned Observations:** 3,426 complete records (1,684 rows removed due to `"N/A"` BMI values or `"Unknown"` smoking status)
* **Features Analyzed:** Age, gender, hypertension, heart disease, marital status, work type, residence type, average glucose level, BMI, and smoking status.

## Key Results
* **Independent Predictors:** Age ($p < 2 \times 10^{-16}$), hypertension (14.0% vs. 4.08% stroke rate, $p < 2.2 \times 10^{-16}$), heart disease (17.5% vs. 4.5% stroke rate, $p = 5.07 \times 10^{-16}$), and average glucose level ($p < 2.2 \times 10^{-16}$) remained statistically significant after multivariable adjustment.
* **Age Threshold Effect:** Stroke incidence begins accelerating around age 35; restricting the linear trend model to patients aged $>35$ increased the estimated annual risk slope by ~1.7× ($0.44$ percentage points/year).
* **Confounding Isolation:** Marital status, work type, and smoking status appeared significant in unadjusted bivariate tests ($p < 0.05$) but lost significance when controlling for age in multivariable regression.
* **Null Findings:** Gender ($p = 0.47$), urban vs. rural residence ($p = 0.72$), and BMI ($p = 0.34$) showed no significant association with stroke occurrence.

## Repository Structure
```text
├── healthcare-dataset-stroke-data.csv   # Raw dataset (download from Kaggle)
├── stroke-analysis.Rmd                  # Main R Markdown analysis script
├── stroke-analysis.pdf                  # Rendered PDF report with plots and statistical outputs
└── README.md                            # Project documentation
