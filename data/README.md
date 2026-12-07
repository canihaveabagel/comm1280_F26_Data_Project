# Data

This directory contains the source data and processed datasets used in the *Beyond AI Adoption* research project.

## Data Sources

### 1. U.S. Census Bureau — Business Trends and Outlook Survey (BTOS)

https://www.census.gov/hfp/btos/data_downloads

The dataset provides estimates of reported AI use across U.S. industries and employee-size groups.

- Selected baseline: survey period 202621
- Reference period: September 21–October 4, 2026
- Industries: manufacturing, wholesale, retail and professional services
- Employee-size groups: 1–4, 5–9, 10–19, 20–49, 50–99 and 100–249
- Selected observations: 24 industry-size estimates

The published standard errors are used to calculate approximate 90% confidence intervals.

### 2. U.S. Census Bureau — 2026 AI Supplement

https://www.census.gov/hfp/btos/downloads/AI_Supplement_Table_2026.xlsx

This dataset provides information about AI use across 15 business functions in manufacturing, wholesale and retail, producing 45 industry-function estimates.

The estimates cover in-scope employer businesses across employee sizes and are not restricted to small businesses or existing AI users.

### 3. Federal Reserve — Small Business Credit Survey

https://www.fedsmallbusiness.org/reports/survey/2026-report-on-employer-firms

The analysis uses the Industry sheet of the Excel appendix accompanying the 2026 Report on Employer Firms, based on the 2025 Small Business Credit Survey.

The dataset provides information about AI integration, adoption barriers, implementation challenges and self-reported business outcomes among employer firms with 1–499 employees.

The survey uses a weighted convenience sample, and sample sizes vary across questions.

### 4. U.S. Chamber of Commerce

https://www.uschamber.com/technology/2026-empowering-small-business-report

This report serves as supplementary background research and is not used in the primary quantitative analysis.

## Raw Data

The `raw/` folder contains the original Excel files, CSV versions of selected worksheets and supplementary research materials.

The four primary CSV inputs are:

| File | Description |
|---|---|
| `census_adoption.csv` | AI adoption estimates by industry and employee size |
| `census_errors.csv` | Published standard errors |
| `census_supplement.csv` | AI use across business functions |
| `fed_industry.csv` | Industry-level integration, barriers and outcomes |

## Cleaned Data

The `clean/` folder contains processed datasets generated during data cleaning and exploratory analysis.

| File | Description |
|---|---|
| `cleaned_census_adoption.csv` | Selected industry-size adoption estimates |
| `cleaned_census_adoption_with_ci.csv` | Adoption estimates with confidence intervals |
| `cleaned_census_functions.csv` | AI use across business functions |
| `cleaned_fed_challenges.csv` | Implementation challenges |
| `cleaned_fed_integration.csv` | AI integration levels |
| `cleaned_fed_core_business.csv` | Importance of AI to core business activities |
| `cleaned_fed_outcomes.csv` | Reported business outcomes |
| `cleaned_fed_non_adopters.csv` | Reasons for not planning to use AI |
| `cleaned_fed_prospective_users.csv` | Challenges among prospective AI users |
| `cleaned_fed_integration_comparison.csv` | Manufacturing and retail integration comparison |
| `cleaned_fed_outcomes_comparison.csv` | Manufacturing and retail outcomes comparison |
| `cleaned_census_adoption_trends.csv` | Adoption estimates across four survey periods |
| `cleaned_census_industry_gap_trends.csv` | Industry adoption differences across survey periods |

## Data Cleaning and Transformation

The selected Excel worksheets were converted into CSV files and imported into Python using pandas.

The data preparation process includes:

- Filtering relevant survey questions and responses.
- Mapping industry and employee-size codes to descriptive labels.
- Converting percentage values into numeric values.
- Checking missing values and duplicate observations.
- Calculating percentage-point differences.
- Calculating approximate 90% confidence intervals using published Census standard errors.
- Restructuring datasets for industry comparisons and data visualization.

Missing or suppressed estimates were not treated as zero.

## Data Limitations

The datasets contain aggregate survey estimates rather than individual business records.

The surveys are analyzed separately because their populations, definitions and collection periods differ. Their results cannot be interpreted as tracking the same businesses through successive stages of AI adoption.

Reported business outcomes are self-reported and do not establish causal effects or financial returns.

The four-period supplementary analysis provides a short-window descriptive comparison rather than evidence of long-term trends.

## Reproducibility

The data cleaning, transformation and visualization procedures are documented in the project notebooks.

Both analytical notebooks were successfully executed from fresh kernels on December 7, 2026. The workflow generated 13 cleaned datasets, 11 exploratory figures and eight final visualizations. All implemented data validation checks passed.

For additional information, see:

- [Data Analysis](../data_analysis/)
- [Data Story and Creative Output](../data_story/)