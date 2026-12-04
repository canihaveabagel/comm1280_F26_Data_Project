# Data

## Data Sources

### U.S. Census Bureau — Business Trends and Outlook Survey

https://www.census.gov/hfp/btos/data_downloads

The dataset provides estimates of AI adoption across U.S. industries and employee-size groups. The initial analysis focuses on survey period 202621.

### U.S. Census Bureau — 2026 AI Supplement

https://www.census.gov/hfp/btos/downloads/AI_Supplement_Table_2026.xlsx

This dataset provides information about AI use across business functions, including marketing, production, customer service and supply chain management.

### Federal Reserve — Small Business Credit Survey

https://www.fedsmallbusiness.org/reports/survey/2026-report-on-employer-firms

This dataset provides information about AI adoption, integration and implementation challenges among smaller U.S. employer firms.

### U.S. Chamber of Commerce

https://www.uschamber.com/technology/2026-empowering-small-business-report

This report serves as supplementary background research.

## Raw Data

The `raw/` folder contains the original Excel files, CSV versions of selected worksheets and supplementary research materials.

## Cleaned Data

The `clean/` folder contains:

- `cleaned_census_adoption.csv`
- `cleaned_census_adoption_with_ci.csv`
- `cleaned_census_functions.csv`
- `cleaned_fed_challenges.csv`
- `cleaned_fed_integration.csv`
- `cleaned_fed_core_business.csv`

## Data Cleaning

The Excel worksheets were converted into CSV files for analysis using pandas. Industry and employee-size codes were mapped to descriptive labels, relevant survey questions were selected and percentage values were converted into numeric values.

Missing or suppressed estimates were treated as missing values rather than zero.

The datasets are analyzed separately because their survey populations, definitions and collection periods differ.