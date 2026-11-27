# Poverty Thresholds and Violent Crime: Evidence of Nonlinear Socioeconomic Distress Across the United States

## Overview

<table>
  <tr>
    <td align="center">
      <img src="output/poverty_threshold_curve.png" width="450"><br>
      <b>Poverty Threshold (16.6%)</b>
    </td>
    <td align="center">
      <img src="output/unemployment_threshold_curve.png" width="450"><br>
      <b>Unemployment Relationship</b>
    </td>
  </tr>
</table>

This project investigates whether the two most correlated variables with crime, poverty and unemployment, influence violent crime at a constant rate across U.S. counties or whether threshold effects arise when communities reach sufficiently high levels of socioeconomic distress.

For this purpose, I use county-level crime data and socioeconomic indicators from the American Community Survey (ACS), and then compare traditional econometric models with machine learning approaches to identify nonlinear relationships and potential tipping points.

The central finding is that poverty exhibits a threshold effect around **16.6%**, beyond which predicted violent crime rates increase much more rapidly. Unemployment, however, displays a positive but more gradual relationship with crime.

## Research Question

> Do poverty and unemployment predict violent crime at a constant rate, or do threshold effects emerge once counties reach sufficiently high levels of socioeconomic distress?

## Data Sources

### Crime Data
- FBI Uniform Crime Reporting (UCR) Program
- County-level violent crime rates per 100,000 residents

### Socioeconomic Data
- American Community Survey (ACS) 2023
- Poverty rate
- Unemployment rate
- Median household income
- Educational attainment

### Final Sample
- 3,123 U.S. counties

## Methods

I begin the analysis with Ordinary Least Squares (OLS) regression to establish a baseline relationship between poverty, unemployment, and violent crime. Although OLS yields interpretable coefficients, it assumes that these relationships are linear and constant across counties.

Now, to evaluate whether this assumption is appropriate, I estimate nonlinear OLS specifications and then apply Random Forest and XGBoost models, which can capture more complex patterns like nonlinear relationships. 

Finally, I use SHAP values to identify the most important predictors of violent crime and conduct threshold detection analysis to determine whether poverty or unemployment exhibit evidence of socioeconomic tipping points.

## Workflow

Run these notebooks in order from the repository root or the `code` folder.

1. `01_data_preprocessing.ipynb` reads the joined county data from `data/raw_data.csv` and writes `data/processed_data.csv`.
2. `02_workflow_eda.ipynb` summarizes the processed data and displays the saved workflow diagram and crime histogram.
3. `03_analysis.ipynb` fits the models, displays the saved figures, and writes `model_comparison.csv` and `threshold_summary.csv` to `output/`.

Install the notebook dependencies with `python -m pip install pandas numpy statsmodels scikit-learn xgboost shap ipython`.

## Main Findings

| Model | Test R² |
|---------|---------|
| OLS | 0.101 |
| Random Forest | 0.197 |
| XGBoost | 0.207 |

The table reports the results from the saved figures. A rerun with XGBoost 3.4.1 gave a test R? of 0.199 and the same 16.6% poverty threshold. The notebooks display the saved figures and print the results from the current run.

- Poverty is the strongest predictor of county-level violent crime.
- Machine learning models outperform linear regression in predictive accuracy.
- A poverty threshold emerges at approximately **16.6%**.
- Counties above this threshold experience substantially higher predicted violent crime rates.
- Unemployment is positively associated with crime but does not exhibit a comparable breakpoint.

## Repository Structure

- `code/` contains the three notebooks.
- `data/` contains the joined and cleaned county CSV files.
- `output/` contains the saved figures and receives the tables from the analysis.
- `website/website/` contains the project site and its figures.

## Author

Luis Ortiz Velasquez  
Dartmouth College  
QSS 45 – AI and Machine Learning for Social Science
