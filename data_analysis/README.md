# Data Analysis

This directory documents the analytical workflow for *Beyond AI Adoption: AI Use, Workflow Integration and Implementation Challenges in Traditional U.S. Businesses*.

## Research Questions

1. How does reported AI use vary across industries and employee-size groups?
2. What do separate survey datasets reveal about AI use across business functions, workflow integration, implementation challenges and reported business outcomes?
3. What implications do these findings have for AI product teams and forward deployed engineers?

## Research Hypothesis

Within each selected industry, businesses with 100–249 employees will report higher AI adoption than businesses with 1–4 employees.

## Analytical Notebooks

### 01 — Data Cleaning and Exploratory Analysis

`01_data_cleaning_and_exploration.ipynb`

This notebook documents the data preparation and exploratory analysis process, including:

- Importing source datasets using pandas.
- Filtering relevant survey questions and observations.
- Mapping industry and employee-size codes.
- Converting percentage values into numeric values.
- Checking missing values and duplicate observations.
- Calculating approximate 90% confidence intervals.
- Exploring industry differences, implementation challenges and reported outcomes.
- Exporting cleaned datasets for further analysis.

### 02 — Final Data Analysis

`02_ai_adoption_analysis.ipynb`

This notebook uses the cleaned datasets to develop the final research findings and supporting visualizations.

The analysis includes:

- AI adoption across industries and business sizes.
- Industry comparisons with confidence intervals.
- AI use across business functions.
- AI integration levels.
- Reasons for not planning to use AI.
- Implementation challenges among AI users.
- Self-reported business outcomes.
- Supplementary comparisons across four survey periods.

## Tools and Libraries

- Python
- pandas
- matplotlib
- pathlib

## Execution Order

1. Run `01_data_cleaning_and_exploration.ipynb` to prepare the cleaned datasets.
2. Run `02_ai_adoption_analysis.ipynb` to generate the final analysis and supporting figures.

The intended workflow uses the raw datasets in `data/raw/`, processed datasets in `data/clean/` and final visualizations in `data_story/figures/`.

Both analytical notebooks were successfully executed from fresh kernels on December 7, 2026. The workflow generated 13 cleaned datasets, 11 exploratory figures and eight final visualizations. All implemented data validation checks passed.

## Analysis Outputs

The final analysis produces eight supporting visualizations:

| Figure | Description |
|---|---|
| `01_adoption.png` | AI adoption by industry and business size |
| `02_confidence_intervals.png` | Industry comparison with approximate 90% confidence intervals |
| `03_business_functions.png` | AI use across business functions |
| `04_integration.png` | AI integration levels |
| `05_non_adoption.png` | Reasons for not planning to use AI |
| `06_implementation_challenges.png` | Challenges reported by manufacturing AI users |
| `07_business_outcomes.png` | Reported business outcomes |
| `08_adoption_trends.png` | Supplementary four-period adoption comparison |

These visualizations are incorporated into the final data story and Industry Insights Report.

## Analytical Limitations

The analysis uses aggregate survey estimates rather than individual