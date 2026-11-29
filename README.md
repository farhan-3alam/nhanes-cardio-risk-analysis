# U.S. Adult Cardiovascular Risk, Anthropometric Limits, and Disparities (CDC NHANES 2021–2023)

An independent epidemiological data analysis project examining blood pressure prevalence, anthropometric risk thresholds, and demographic disparities among U.S. adults using **CDC National Health and Nutrition Examination Survey (NHANES) 2021–2023** data in Python.

## Project Overview & Research Scope

Cardiovascular disease risk assessment frequently relies on generalized blood pressure thresholds and body mass index (BMI) cutoffs that may overlook elevated risk across age groups, racial/ethnic categories, and body-composition profiles. This project investigates:

1. **Examination-weighted blood pressure prevalence** (>= 120/80 mmHg) across U.S. adults aged 20 and older.
2. **Age and sociodemographic disparities**, comparing prevalence across age brackets (20–39, 40–59, and 60+) and race/ethnicity groups.
3. **Anthropometric risk and normal-weight central adiposity**, evaluating how BMI and waist circumference interact—including adults with BMI < 25 who still carry elevated waist circumference and blood pressure risk.
4. **Measurement and classification limitations**, examining how standard anthropometric cutoffs and federal race/ethnicity groupings capture or miss subgroup risk.

## Data Source & Analytical Cohort

* **Dataset:** CDC NHANES 2021–2023 cycle (`_L` public-use SAS transport files: `DEMO_L.xpt`, `BPXO_L.xpt`, `BMX_L.xpt`).
* **Survey Weighting:** Examination weights (`WTMEC2YR`) applied to produce nationally representative estimates for non-institutionalized U.S. adults.
* **Analytical Sample:** **N = 5,863** U.S. adults aged 20+ with valid examination weights and blood pressure measurements.

## Key Findings

* **Overall Elevated Blood Pressure:** **52.60%** of U.S. adults aged 20+ had examination-weighted blood pressure >= 120/80 mmHg.
* **Age Gradient:** Prevalence rises substantially with age—from **34.81%** among adults aged 20–39 to **69.25%** among adults aged 60 and older.
* **Anthropometric & Central Adiposity Risk:** Elevated blood pressure increases across higher BMI and waist circumference strata, and **61.66%** of individuals with BMI < 25 alongside high waist circumference exhibited elevated blood pressure—highlighting the risk missed when looking at standard weight categories alone.

## Repository Contents & Planned Outputs

* **Analysis Notebook (`.ipynb`):** End-to-end Python workflow (built in Google Colab) covering data loading, variable preparation, survey-weighted prevalence calculations, subgroup/sensitivity checks, and visualization code.
* **Summary & Audit Tables (`.csv`):**
  * `nhanes_2021_2023_bp_summary.csv` — Overall and subgroup blood pressure summary metrics.
  * `nhanes_2021_2023_race_age_bp.csv` — Blood pressure breakdown across race/ethnicity and age groups.
  * `nhanes_2021_2023_race_age_n_check.csv` — Sample size and audit check table across race/ethnicity and age strata.
* **Figures (`.png`):** Visual charts illustrating blood pressure distributions, age/demographic patterns, and anthropometric risk relationships.

*(Note: The core notebook is published in this repository; additional output CSVs and figure files generated during analysis can be added alongside the notebook.)*

## Methodological Limitations

* **Race/Ethnicity Groupings:** Standard NHANES race/ethnicity categories group broad populations together, which can mask finer subgroup differences in cardiovascular risk.
* **Anthropometric Thresholds:** BMI alone does not capture fat distribution or visceral/central adiposity, reinforcing the value of pairing waist circumference and blood pressure metrics with weight status.
* **Cross-Sectional Design:** NHANES data capture a single examination snapshot rather than longitudinal cardiovascular events or clinical diagnoses over time.

## Tools & Environment

* **Python** (`pandas`, `numpy`, `matplotlib` / visualization libraries) in **Google Colab**
