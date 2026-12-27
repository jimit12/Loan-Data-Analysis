# Loan Data Analysis

Which states and occupations appear most often in a sample of 10,000 loans? How do interest rates vary across homeownership groups? This Python notebook explores borrower profiles, loan purposes and lending terms across 55 fields.

[View the notebook](./Case_Study_1.ipynb) · [View the Python export](./case_study_1.py)

## What the sample shows

California, Texas, New York and Florida together account for **3,661 loans (36.61%)**. These counts describe the records in the sample. Comparing borrowing rates across states would also require population data.

| State | Loan records | Share of sample |
| --- | ---: | ---: |
| California | 1,330 | 13.30% |
| Texas | 806 | 8.06% |
| New York | 793 | 7.93% |
| Florida | 732 | 7.32% |

The most frequent job titles were manager (218), owner (204) and teacher (201). Another 833 records had no job title. The notebook also compares loan purposes, income distributions, credit grades and individual versus joint applications.

## Reading the analysis

1. **Data quality.** The notebook checks for duplicates and missing values, fills missing employment length with zero and removes a constant delinquency field. A zero in the cleaned employment field can therefore mean either zero years or an unknown value.
2. **Visual analysis.** Matplotlib and Seaborn show counts by category and distributions of income and interest rates.
3. **Modeling experiment.** The linear regression uses interest rate as the input and annual income as the target. The heading describes the reverse task. The later classification experiment is unfinished, so the results above come from the exploratory analysis.

## Run the exploration

The notebook includes saved results. Running it again requires the source CSV, which the loading cell retrieves from Google Drive. The repository contains no local copy.

1. Install the Python dependencies.

   ```bash
   python -m pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn
   python -m jupyter lab
   ```

2. Open `Case_Study_1.ipynb`. If you have an authorized local copy of the same dataset, replace the Drive loading cell with `df = pd.read_csv("loans.csv")` and place the CSV beside the notebook.
3. Run the cells through **Visuals** before the modeling section. To reproduce the state counts above, run this immediately after loading the original data.

   ```python
   counts = df["state"].value_counts().head(4)
   print(counts.to_frame("loans").assign(share_pct=(100 * counts / len(df)).round(2)))
   ```
