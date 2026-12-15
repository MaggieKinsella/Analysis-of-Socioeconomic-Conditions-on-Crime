# Analysis-of-Socioeconomic-Conditions-on-Crime
An analysis of how socioeconomic conditions, demographic characteristics, and policing relate to violent crime rates across major U.S. cities using data cleaning, exploratory analysis, and multiple linear regression in R.

**Measurement note:** The outcome is constructed from violent-crime arrest counts per 100,000 residents. Arrest rates are not the same as the number of crimes committed and may be affected by reporting and enforcement practices.

## Research Question
How are socioeconomic conditions, demographic characteristics, and law-enforcement presence associated with violent-crime arrest rates across major U.S. cities?

## Methods
- Clean and preprocess city-year data, including city-level mean imputation for selected missing values.
- Construct a violent-arrest rate per 100,000 residents.
- Explore distributions, trends, scatterplots, and correlations.
- Estimate full and reduced multiple linear regression models.
- Evaluate model assumptions using residual plots, the Breusch-Pagan test, Durbin-Watson test, Shapiro-Wilk test, and variance inflation factors.
- Explore log and square-root transformations and perform an outlier sensitivity analysis.

## Main Findings
The recorded full-model results explain approximately 13.25% of the variation in the violent-arrest rate. A reduced model excluding per-capita income and public transportation has similar explanatory power; the partial F-test did not show a statistically significant loss of fit from removing those terms (p approximately 0.437).

The original reduced model's diagnostic tests indicate heteroskedasticity and non-normal residuals. The Durbin-Watson test also indicates autocorrelation in the ordered residual sequence, although this test must be interpreted cautiously for repeated city-year observations. The findings are associations, not causal effects.

## Tools
- R
- `readxl`
- `dplyr`
- `tidyr`
- `ggplot2`
- `corrplot`
- `lmtest`
- `car`


Place the source workbook, `US City Crime Data Apllied Stats Version.xlsx`, in the notebook's working directory before running the notebook. The workbook is not included here; only share it if its license, source terms, and course rules permit redistribution.

## Data Sources
The assembled workbook draws on:
- FBI Crime Data Explorer / Uniform Crime Reporting: https://cde.ucr.cjis.gov/
- U.S. Census Bureau American Community Survey: https://www.census.gov/programs-surveys/acs
- U.S. Census Bureau data portal: https://data.census.gov/

The dataset used in this project was independently compiled and prepared by my project partner using information from multiple sources. It contains city-level data on socioeconomic conditions, demographics, law-enforcement presence, and violent-crime arrest rates. The dataset was created specifically for this analysis.

## Limitations
The analysis is observational, uses arrest data rather than a direct measure of all crimes, imputes selected missing values using city means, trims the upper 1% of the outcome, and does not fully account for dependence among repeated observations from the same city. Model fit is modest, and unobserved city-level factors may influence the results.
