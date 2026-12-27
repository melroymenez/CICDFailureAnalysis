# CI/CD Pipeline Failure Analysis

**Master's thesis:** Empirical analysis of CI/CD pipeline failures using public DevOps log datasets  
**Institution:** IU University of Applied Sciences  
**Submission tag:** `v1.0-thesis-submission`

## Overview

This project investigates CI/CD execution outcomes using publicly available DevOps data. The analysis covers failure frequency, triggering events, code-change characteristics, recorded execution duration, workflow-level time to next success, and monthly execution trends.

The notebook standardizes execution outcomes and retains one record per repository and run identifier using metadata completeness. It applies descriptive statistics, Mann–Whitney U tests with rank-biserial effect sizes, and repository-clustered logistic regression. Duration and time to next success are observational indicators rather than direct measures of technical recovery or production deployment.

## Repository structure

```text
.
├── UC_14954.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset

The required input file is `final_research_dataset_MASTER.csv`. The dataset contains 303,079 raw records. Outcome filtering retains 241,801 eligible records, and deduplication produces 197,326 unique executions from 654 repositories.

The raw CSV is not redistributed in the repository because it exceeds GitHub's 100 MB file limit. Obtain the original file from Mendeley Data and observe the dataset license and usage terms provided by its authors.

- **Dataset:** Faruna, J., & Sanusi, F. (2026). *A comprehensive GitHub Actions dataset for CI/CD pipeline failure forecasting* (Version 1) [Data set]. Mendeley Data. https://doi.org/10.17632/mggwn7rj9f.1
- **Data paper:** Sanusi, F. A., & Faruna, J. O. (2026). An empirical dataset combining repository metrics and pipeline workflows for predictive software analytics. *Data in Brief, 68*, Article 113128. https://doi.org/10.1016/j.dib.2026.113128

The notebook reads the original CSV from `/content/final_research_dataset_MASTER.csv`. Keep the filename and column structure unchanged.

## Environment

The notebook was executed from start to finish on a CPU using Python 3.13.5. The package versions used for that execution are pinned in `requirements.txt`. No GPU is required.

## Reproduction

### Google Colab

1. Open `UC_14954.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Select a CPU runtime using **Runtime > Change runtime type**.
3. Upload `final_research_dataset_MASTER.csv` and `requirements.txt` to the Colab session's `/content/` directory.
4. In a temporary code cell at the top of the session, install the pinned dependencies:

   ```python
   %pip install -r /content/requirements.txt
   ```

5. Restart the Python session after installation. Remove the temporary installation cell before running the analysis. Ensure the dataset remains available at `/content/final_research_dataset_MASTER.csv`.
6. Select **Runtime > Run all** to execute the notebook sequentially.
7. Review the displayed tables, figures and exported CSV files.

Colab manages its own Python runtime. For the exact tested Python version, use the local environment below.

### Local Jupyter (Linux or WSL)

Use Python 3.13.5. Open a terminal in the project directory and place the separately downloaded dataset there. Create an isolated environment and install the dependencies:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --user --name uc14954 --display-name "Python (UC-14954)"
```

The notebook uses absolute `/content/` paths. In a fresh Linux or WSL environment where `/content/` does not yet exist, create a writable directory:

```bash
sudo install -d -o "$(id -u)" -g "$(id -g)" /content
```

If `/content/` already exists, ensure it is writable by your account. Link the dataset to the location expected by the notebook:

```bash
ln -s "$(pwd)/final_research_dataset_MASTER.csv" /content/final_research_dataset_MASTER.csv
```

Start JupyterLab:

```bash
jupyter lab
```

Open `UC_14954.ipynb`, select the **Python (UC-14954)** kernel, and use **Kernel > Restart Kernel and Run All Cells**. The notebook displays its analysis results and writes the CSV exports to `/content/`.

## Thesis result mapping

Code-cell numbers below count executable cells from the top of `UC_14954.ipynb`, excluding Markdown cells.

| Thesis item | Notebook analysis | Code cells |
| --- | --- | --- |
| Table 1 | Dataset ingestion, outcome filtering, duplicate checks, deduplication and repository coverage | 1, 3, 8, 10, 12, 46 |
| Table 2 | Event metadata availability and analytical sample coverage | 16 |
| Table 3 | Overall execution outcomes and percentages | 46 |
| Table 4 | Triggering-event counts and failure rates | 14, 47 |
| Table 5 | Median modified files and code churn by outcome | 17 |
| Table 6 | Mann–Whitney U tests and rank-biserial effect sizes for code-change characteristics | 18 |
| Table 7 | Repository-clustered logistic regression and model information | 28–32 |
| Table 8 | Recorded duration statistics and 99th-percentile winsorization | 19, 25 |
| Table 9 | Workflow-level time to next observed success and matching coverage | 35, 37–40 |
| Table 10 | Execution outcomes by observation period | 48 |
| Figure 2 | Recorded duration by outcome (logarithmic scale) | 27 |
| Figure 3 | Time to next success within the same workflow (up to 48 hours) | 41 |
| Figure 4 | Monthly workflow execution activity | 43–44 |
| Figure 5 | Monthly failure-rate trends | 43, 45 |

## Generated outputs

| Output | Description |
| --- | --- |
| `/content/Corrected_Mann_Whitney_Results.csv` | Mann–Whitney U statistics, p-values and effect sizes for modified files and code churn. |
| `/content/RO2_Regression_Results.csv` | Regression coefficients, clustered standard errors, odds ratios, p-values and confidence intervals. |

Additional summary tables and figures are displayed within the notebook.

## Reproduction checks

| Measure | Expected result |
| --- | ---: |
| Raw records | 303,079 |
| Eligible records before deduplication | 241,801 |
| Unique eligible executions | 197,326 |
| Unique repositories | 654 |
| Successful executions | 182,331 |
| Failed executions | 14,995 |
| Overall failure rate | 7.60% |
| Executions with triggering-event metadata | 146,110 |
| Event-subset failure rate | 6.12% |
| Regression repository clusters | 32 |
| Eligible workflow-level failures | 8,942 |
| Failures matched to later same-workflow success | 7,170 |
| Median time to next observed success | 2.72 hours |
