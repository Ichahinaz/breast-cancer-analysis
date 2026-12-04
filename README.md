# Healthcare Data Analysis: Breast Cancer Cohort

An end-to-end statistical analysis in Python of a breast cancer patient dataset, asking one question: **do patients who are alive and patients who have died differ on the available clinical and protein variables?**

> **Disclaimer:** this is an observational, descriptive analysis for educational and portfolio purposes. It makes no causal claims and gives no clinical or treatment recommendations.

## Key findings

- **Cohort:** 334 patients (330 women, 4 men), median age 58, mostly stage II and infiltrating ductal carcinoma. ER and PR status are positive for every patient.
- **Outcome:** among the 321 patients with a known vital status, 66 (20.6%) died.
- **No variable separates Alive from Dead.** None of the 9 variables tested (age, 4 proteins, tumour stage, histology, HER2 status, surgery type) is significantly associated with vital status after multiple-testing correction (all Holm-adjusted p = 1.0). Effect sizes are negligible to small and all confidence intervals include zero.
- **Protein structure:** three protein pairs are significantly correlated after Holm correction (Protein2–Protein3: ρ = -0.35, Protein1–Protein2: ρ = 0.24, Protein1–Protein4: ρ = 0.23), with weak to moderate strength.

With only 66 events and a short follow-up, this null result is limited evidence, not proof of no effect.
## Key figures

### The cohort
![Patient status distribution](figures/01_patient_status.png)

![Numeric distributions](figures/02_numeric_distributions.png)

![Categorical distributions](figures/03_categorical_distributions.png)

### Do Alive and Dead patients differ?
![Numeric variables by status](figures/07_numeric_by_status.png)

![Proportion of deaths by category](figures/08_pct_dead_by_category.png)

### Relationships between proteins
![Protein correlations](figures/06_protein_correlation.png)

Full report: [reports/report.pdf](reports/report.pdf) 

## Methods

| Step | What was done |
|---|---|
| Data inspection | Shape, types, missing values, duplicates, categorical levels |
| Cleaning | Removed 7 fully empty rows, parsed dates, created follow-up duration, flagged outliers (IQR rule) without removing them, no imputation of vital status |
| EDA | Univariate distributions, comparison of Alive vs Dead, protein correlation matrix |
| Numeric comparisons | Mann-Whitney U, rank-biserial correlation, bootstrap 95% CI for the median difference |
| Categorical comparisons | Chi-square test (permutation test as a check for sparse cells), Cramér's V, Wilson 95% CI for proportions |
| Protein relationships | Spearman correlation with Holm correction |
| Multiple testing | Holm and Benjamini-Hochberg |

## Limitations

1. Only 66 deaths: only moderate to large effects can be detected reliably.
2. Short follow-up (median around one year) and a vital status recorded at last contact, so this is not a survival analysis.
3. Follow-up duration was not compared between groups.
4. 13 patients without a recorded status (likely lost to follow-up) were excluded from target analyses.
5. ER and PR are constant, Gender and HER2 are very unbalanced, and `Surgery_type` has a vague "Other" category.
6. The exact nature of the protein measurements is not documented.
7. Single cohort, no external validation.

## Project structure

```
breast-cancer-analysis/
├── data/
│   ├── raw/          # original dataset (not tracked)
│   └── processed/    # cleaned dataset
├── notebooks/
│   └── analysis.ipynb
├── figures/          # exported figures
├── reports/          # results tables and final report
├── requirements.txt
└── README.md
```

## How to run

The notebook is designed to run in [Google Colab](https://colab.research.google.com).

1. Open `notebooks/analysis.ipynb` in Colab (File > Open notebook > GitHub, or upload it).
2. Upload the dataset to your Google Drive in `breast-cancer-analysis/data/raw/`.
3. In the first cell, update `DATA_PATH` with the name of your file.
4. Run **Runtime > Run all**. Figures and tables are saved in `figures/` and `reports/`.

To run it locally instead, install the dependencies with `pip install -r requirements.txt` and set the paths in the first cell to your own folders.

## Data

The dataset (`BRCA.csv`) was downloaded from Kaggle:
[Breast Cancer Dataset by amandam1](https://www.kaggle.com/amandam1/breastcancerdataset).

- **License:** [CC0: Public Domain](https://creativecommons.org/publicdomain/zero/1.0/)
- **Content:** clinical and protein measurements for 334 patients (some versions of the file contain 7 additional empty rows).
- **Provenance:** patient identifiers follow the TCGA format, but the original data collection is not documented on the Kaggle page. The meaning and scale of the Protein1 to Protein4 variables are also undocumented.
- The raw data file is not included in this repository. Download it from the link above and place it in `data/raw/`.

## Tools

Python, pandas, NumPy, SciPy, statsmodels, Matplotlib, Seaborn.
