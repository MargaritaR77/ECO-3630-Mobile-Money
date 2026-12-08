# Who is unbanked, and does mobile money help women?

This project asks who remains unbanked globally and whether mobile money helps close the gender gap in account ownership. It measures gaps (male minus female ownership in percentage points) across any account, traditional financial institution accounts, and mobile money accounts. As well as testing whether gender differences persist after accounting for income quintile, education, age, and country fixed effects.

The analysis uses the World Bank’s Global Findex microdata, which surveyed around 1,000 adults per economy across 141 economies on account ownership, borrowing, and digital payments. Records are filtered for valid values and positive survey weights, column names are standardized to lowercase with underscores, and the shares are weighted. Percentage point gaps, regression models, and cross country correlations are computed using weighted averages and tested for significance. 

To run the code, run the notebook from top to bottom in Python with standard data and statistical packages installed (such as pandas, numpy, and statsmodels). The lines clean the survey data, computes weighted country ownership rates and gender gaps, runs the regressions with country fixed effects, and generates the summary charts and correlation results.
