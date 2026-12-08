# Who is unbanked, and does mobile money help women?

This project asks who remains unbanked globally and whether mobile money helps close the gender gap in account ownership. It measures gaps (male minus female ownership, in percentage points) across all accounts, accounts at traditional financial institutions, and mobile money accounts. It also tests whether gender differences persist after accounting for income quintile, education, age, and country fixed effects.

The analysis uses the World Bank’s Global Findex microdata, which surveyed around 1,000 adults per economy across 141 economies on account ownership, borrowing, and digital payments. We filter records for valid values and positive survey weights, standardize column names to lowercase with underscores, and the shares are weighted. We compute percentage-point gaps, regression models, and cross-country correlations using weighted averages, then test for significance. 

To execute the code, run the notebook from top to bottom in Python with standard data and statistical packages installed (such as pandas, numpy, and statsmodels). The lines clean the survey data, compute weighted country ownership rates and gender gaps, run the regressions with country fixed effects, and generate the summary charts and correlation results.
