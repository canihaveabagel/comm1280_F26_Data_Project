# Beyond AI Adoption

## AI Use, Workflow Integration and Implementation Challenges in Traditional U.S. Businesses

**Rylee Lin | University of Pennsylvania | COMM 1280 | Fall 2026**

## Project Overview

Artificial intelligence is increasingly used across industries, but reported adoption alone does not establish whether AI is effectively integrated into business workflows or generates meaningful business value.

This project examines AI use in U.S. manufacturing, wholesale and retail businesses, using professional services as a comparison industry. It explores differences across employee-size groups, business functions, integration levels, implementation challenges and self-reported business outcomes.

The project also develops research-informed recommendations for AI product teams and forward deployed engineers working with traditional businesses.

## Final Deliverables

- [**2026 Industry Insights Report (PDF)**](data_story/Beyond_AI_Adoption_Industry_Insights_Report.pdf) — Final creative output presenting research findings, visualizations and strategic implications.
- [**Data Story**](data_story/README.md) — Detailed research narrative with eight supporting visualizations.
- [**Data Analysis**](data_analysis/) — Data cleaning, exploratory analysis and final analytical notebooks.
- [**Research Data**](data/) — Source datasets, processed datasets and data documentation.

## Research Questions

1. How does reported AI use vary across industries and employee-size groups?
2. What do separate survey datasets reveal about business functions, workflow integration, implementation challenges and reported outcomes?
3. What should AI product teams and implementation engineers investigate before proposing an AI solution?

## Key Findings

### 1. Industry differences persist across business sizes

Among businesses with 20–49 employees, 47.8% of professional services firms report using AI, compared with 23.0% of manufacturing firms.

### 2. AI use differs across business functions

Manufacturing businesses report higher AI use in sales and marketing (12.8%) than in sourcing and purchasing (3.4%) or production (2.2%).

### 3. Experimentation is more common than full integration

Among responding manufacturing AI users, 60% report experimentation, while 6% report full integration.

### 4. Accuracy and business fit are important implementation concerns

Among responding manufacturing AI users, 51% report accuracy concerns and 45% report difficulty adapting tools to their business needs. However, 31% report no challenges.

### 5. Reported productivity improvements do not establish financial returns

Among responding manufacturing AI users, 62% report higher productivity, compared with 23% reporting higher sales and 14% reporting lower labor costs.

These estimates describe different survey populations and question-specific respondent groups. They do not establish causal relationships or track individual businesses through successive stages of adoption.

## Data Sources

- [U.S. Census Bureau — Business Trends and Outlook Survey](https://www.census.gov/hfp/btos/data_downloads)
- [U.S. Census Bureau — 2026 AI Supplement](https://www.census.gov/hfp/btos/downloads/AI_Supplement_Table_2026.xlsx)
- [Federal Reserve — 2026 Report on Employer Firms](https://www.fedsmallbusiness.org/reports/survey/2026-report-on-employer-firms)

## Repository Structure

| Directory | Description |
|---|---|
| `data/raw/` | Source datasets and supplementary research materials |
| `data/clean/` | Processed datasets |
| `data_analysis/` | Data preparation and analytical notebooks |
| `data_story/` | Research narrative and final Industry Insights Report |
| `data_story/figures/` | Eight visualizations generated through Python analysis |

## Methodology

The analysis uses Python, pandas and matplotlib to clean aggregate survey datasets, compare industries and employee-size groups, calculate percentage-point differences and visualize research findings.

Approximate 90% confidence intervals are calculated using published Census standard errors. Federal Reserve estimates and published uncertainty intervals are documented separately.

The proposed implementation framework and hypothetical procurement pilot translate descriptive research findings into practical questions for further investigation. Neither has been empirically validated.

## Reproducibility

The analytical workflow is documented in the project notebooks and supporting README files.

Both analytical notebooks were successfully executed from fresh kernels on December 7, 2026. The workflow generated 13 cleaned datasets, 11 exploratory figures and eight final visualizations. All implemented data validation checks passed.
    
## AI Assistance Disclosure

AI tools were used throughout the research, analytical and report development process.

### Models and Applications

- OpenAI ChatGPT (6.2 Sol): Assisted with research question refinement, Python code development, debugging, statistical interpretation, data visualization and notebook documentation

### Human Oversight and Verification

AI-generated code and interpretations were reviewed against the original survey datasets and published source documentation. The analytical notebooks were executed in Jupyter Notebook, with validation checks for missing values, duplicate observations, percentage ranges and expected dataset dimensions.

I retained responsibility for the research direction, selection of datasets, interpretation of findings and final conclusions.

AI-generated suggestions were treated as analytical assistance rather than independent empirical evidence.
