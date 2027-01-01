# Clinical Biomarkers and Mortality in Heart Failure: A Retrospective Statistical Analysis

**Evan Crowden**  
Campus High School | Haysville, Kansas | Class of 2029

[GitHub Repository](https://github.com/ECrowden/heart-failure-biomarker-analysis)

## Project Overview

This independent research project investigates associations between clinical biomarkers and mortality outcomes in patients with heart failure. Using a publicly available retrospective clinical dataset of 299 patients, I conducted statistical comparisons of cardiac function, renal function, and electrolyte measurements between surviving and non-surviving patient groups.

The analysis focuses on identifying clinically relevant differences in routine laboratory and cardiac measurements, applying statistical hypothesis testing, and interpreting findings within the context of cardiovascular and renal health.

**Research Areas:** Cardiovascular Medicine · Clinical Research · Biostatistics · Data Science

**Technologies:** Python · Pandas · SciPy · Matplotlib · Seaborn


## Research Question

Which clinical and demographic measurements, including age, ejection fraction, serum creatinine, and serum sodium, differ most between heart failure patients who survived and those who did not (n = 299)?

## Background and Objective

Heart failure can affect multiple organ systems, potentially placing additional strain on organs such as the kidneys when cardiac pumping function is impaired.

This study uses retrospective clinical records to examine differences in routine clinical measurements between patients who survived and those who did not during the recorded follow-up period.


## Dataset and Statistical Methodology

### Dataset

This study uses the publicly available Heart Failure Clinical Records Dataset, containing 299 adult patient records and 13 clinical and demographic variables.

Patients were separated into two groups according to the `DEATH_EVENT` variable:

- **Survivors (DEATH_EVENT = 0):** 203 patients
- **Non-survivors (DEATH_EVENT = 1):** 96 patients

Four clinical and demographic measurements were selected for statistical comparison:

- Age (years)
- Ejection Fraction (%)
- Serum Creatinine (mg/dL)
- Serum Sodium (mEq/L)

### Data Processing and Descriptive Statistics

The dataset was imported using Pandas. Patients were arranged by survival outcome using the `DEATH_EVENT` variable.

Group means and standard deviations were calculated for all four selected variables using Pandas `groupby()` and `agg()` functions. Results were rounded to two decimal places for presentation.

### Statistical Analysis

Independent two-sample Welch's t-tests were conducted using `scipy.stats.ttest_ind()` to evaluate differences in the four selected measurements between survivors and non-survivors.

Welch's t-test was performed with the equal variance assumption disabled (`equal_var=False`), allowing for unequal population variances between the two groups.

A significance threshold of α = 0.05 was used to evaluate statistical significance.

### Data Visualization

Two clinical measurements were selected for graphical comparison:

- **Ejection Fraction:** A combined box-and-strip plot was generated to compare distributions and display individual patient observations across survival groups.
- **Serum Creatinine:** A combined box-and-strip plot was generated to compare renal function measurements, with the y-axis restricted to 0–6 mg/dL for improved visualization of the distributions.

Visualizations were created using Seaborn and Matplotlib and exported as high-resolution PNG files at 300 DPI.

## Research Skills Demonstrated

- **Data Management:** Importing, organizing, and stratifying clinical records using Python and Pandas.
- **Statistical Analysis:** Applying independent two-sample Welch's t-tests to compare clinical measurements between patient outcome groups.
- **Descriptive Statistics:** Calculating and interpreting group means and standard deviations.
- **Scientific Visualization:** Creating box-and-strip plots using Seaborn and Matplotlib.
- **Scientific Interpretation:** Evaluating statistical differences within a clinical context and recognizing the limitations of retrospective observational data.
