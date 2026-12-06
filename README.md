# IBM HR Analytics — Attrition EDA

## Project overview
A people-analytics exploration of a public employee-attrition dataset. The analysis profiles the attrition baseline and compares turnover patterns across role, tenure, overtime, and other workforce attributes, then frames findings for retention review.

> The dataset is a public, anonymized analysis dataset; it is not a live IBM workforce feed and should not be presented as current company data.

## Business questions
- What is the overall attrition baseline in the sample?
- Which roles and tenure groups have higher observed attrition?
- How does attrition differ between overtime and non-overtime groups?
- How can descriptive findings inform further retention investigation?

## Dataset
- **Source:** [IBM HR Analytics Employee Attrition & Performance (Kaggle)](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
- **Notebook input:** use the CSV filename referenced in `HR_EDA.ipynb`.
- **Shape:** 1,470 employee records and 35 columns.
- Raw data is not included; use the source dataset and follow its license/terms.

## Tools and methods
Python, pandas, NumPy, Matplotlib, Seaborn; data profiling and integrity checks; categorical/tenure segmentation; conditional attrition rates; visual analysis; an estimated replacement-cost calculation using an explicit assumption.

## Key findings
- 237 of 1,470 records were marked as attrition, for a sample rate of 16.1%.
- Observed attrition was 34.9% for employees in their first year at the company and 8.1% for employees with more than ten years.
- Attrition was 30.5% in the overtime group versus 10.4% in the non-overtime group.
- Sales Representatives had an observed attrition rate of 39.8%; Laboratory Technicians, 23.9%.
- The notebook’s estimated replacement cost uses 1.5× annual salary as an assumption. It is a scenario estimate, not an audited realized cost.

## Limitations and responsible interpretation
This is observational, anonymized data. These are group-level associations, not proof that overtime, tenure, or role causes an individual to leave. Small role groups may have unstable rates. Use the findings to guide further workforce review—not to make automated or individual employment decisions. The financial estimate depends on the stated 1.5× salary assumption.

## Run the notebook
1. Download the source CSV from Kaggle.
2. Place it beside the notebook or update the notebook’s data path.
3. Install `pandas`, `numpy`, `matplotlib`, `seaborn`, and `jupyter`.
4. Open `HR_EDA.ipynb` and run all cells from top to bottom.

## Repository contents
- `HR_EDA.ipynb` — executed analysis notebook.
- `IBM_HR_Attrition_Analysis_Report.pdf` — report with findings and limitations.
- `README.md` — project scope, results, and reproducibility notes.
