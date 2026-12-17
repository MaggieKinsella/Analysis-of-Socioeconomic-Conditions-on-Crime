# Analysis of Socioeconomic Conditions on Crime

An analysis of how socioeconomic conditions, demographic characteristics, and law-enforcement presence relate to violent-crime arrest rates across major U.S. cities using data cleaning, exploratory analysis, and multiple linear regression in [R](https://www.r-project.org/).

> **Measurement Note:** The outcome is constructed from violent-crime arrest counts per 100,000 residents. Arrest rates are not the same as the number of crimes committed and may be affected by reporting and enforcement practices.

## Research Question

How are socioeconomic conditions, demographic characteristics, and law-enforcement presence associated with violent-crime arrest rates across major U.S. cities?

## Methods

- Clean and preprocess city-year data, including city-level mean imputation for selected missing values.
- Construct a violent-arrest rate per 100,000 residents.
- Explore distributions, trends, scatterplots, and correlations.
- Estimate full and reduced multiple linear regression models.
- Evaluate model assumptions using residual plots, the Breusch-Pagan test, Durbin-Watson test, Shapiro-Wilk test, and variance inflation factors (VIF).
- Explore log and square-root transformations and perform an outlier sensitivity analysis.

## Main Findings

- The recorded full-model results explain approximately **13.25%** of the variation in the violent-arrest rate.
- A reduced model excluding per-capita income and public transportation has similar explanatory power; the partial F-test did not show a statistically significant loss of fit from removing those terms (*p* ≈ **0.437**).
- Diagnostic tests on the original reduced model indicate **heteroskedasticity** and **non-normal residuals**.
- The Durbin-Watson test also indicates autocorrelation in the ordered residual sequence, though this test must be interpreted cautiously for repeated city-year observations.
- All findings represent **associations**, not causal effects.

## Visualizations

**Model Diagnostics & Residual Checks**
![Residual diagnostics for the multiple linear regression model](figures/residual%20plots.png)

**Violent-Arrest Rate & Feature Correlations**
![Average violent-crime arrest rate and predictor correlation matrix](figures/corr%20matrix.png)

*For additional plots (including average crime rate trends and exploratory visuals in `vis/`), see the [figures folder](figures/).*

## Tools & Setup

- **[R](https://www.r-project.org/)**
- `readxl`
- `dplyr`
- `tidyr`
- `ggplot2`
- `corrplot`
- `lmtest`
- `car`

## Data Source & Attribution

This analysis uses a compiled city-level dataset (`US City Crime Data Apllied Stats Version(BaselineData).csv`, covering 2005–2024 across U.S. cities, including offense breakdowns, demographic/labor-force indicators, police/law-enforcement counts, and commuting/transport variables).

- **Dataset Compilation & Access:** Compiled for this project by a research/project collaborator Maxime Holletschek. To respect data-sharing permissions and licensing terms, the raw compiled CSV is **not** hosted in this repository.

- **Underlying Sources:** Underlying city crime, policing, and demographic/economic figures reflect standard public U.S. sources.
  - [FBI Crime Data Explorer / Uniform Crime Reporting](https://cde.ucr.cjis.gov/)
  - [U.S. Census Bureau American Community Survey](https://www.census.gov/programs-surveys/acs)
  - [U.S. Census Bureau Data Portal](https://data.census.gov/)

> *Note: Because this is observational city-level data compiled from external sources, arrest and reporting counts reflect recorded incidents and agency reporting rather than true crime incidence.*

## Limitations

- The analysis is **observational** and relies on arrest data rather than a direct measure of all crimes committed.
- Selected missing values are imputed using city means, and the upper 1% of the outcome is trimmed.
- The model does not fully account for dependence among repeated observations from the same city, and unobserved city-level factors may influence results.
- Overall explanatory power is modest.

## Repository Contents

```text
Analysis-of-Socioeconomic-Conditions-on-Crime/
├── figures/
│   ├── avg crime rate.png
│   ├── corr matrix.png
│   └── residual plots.png
├── .gitignore
├── Analysis_on_Crime_Rates.ipynb
├── README.md
└── requirements.txt
```
