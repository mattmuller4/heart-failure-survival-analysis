# Statistical Analysis of Mortality and Survival Among Heart Failure Patients

**Author:** Matthew Muller  
**Course:** MA 541, Stevens Institute of Technology | Fall 2026

An exploratory statistical analysis of clinical characteristics associated with recorded mortality and differences in survival among heart failure patients.

## Project overview

This project combines descriptive statistics, hypothesis testing, multivariable logistic regression, and Kaplan–Meier survival analysis to investigate associations between clinical and demographic variables and patient outcomes.

The objectives are to identify differences between patients with observed deaths and those whose observations were censored, estimate adjusted associations with recorded mortality, compare full and reduced logistic regression models, and evaluate differences in survival over the recorded follow-up period.

## Dataset

The project uses the publicly available [Heart Failure Clinical Records dataset](https://doi.org/10.24432/C5Z89R) from the UCI Machine Learning Repository.

| Characteristic | Value |
|---|---:|
| Patient records | 299 |
| Total variables | 13 |
| Baseline clinical and demographic predictors | 11 |
| Recorded deaths | 96 (32.11%) |
| Right-censored observations | 203 (67.89%) |
| Follow-up duration | 4–285 days |
| Mean follow-up duration | 130.26 days |

The outcome `DEATH_EVENT` indicates whether a death was observed during the recorded follow-up (1) or not observed before censoring (0). The variable `time` records the follow-up duration in days. Follow-up time is excluded from the logistic regression predictors and used only in survival analysis and descriptive summaries.

### Predictors

- Continuous: age, creatinine phosphokinase (CPK), ejection fraction, platelet count, serum creatinine, and serum sodium.
- Categorical: anaemia, diabetes, high blood pressure, sex, and smoking status.

## Methodology

```mermaid
flowchart TD
    A[UCI clinical records] --> B[Data validation and descriptive statistics]
    B --> C[Distribution checks and Spearman correlation]
    B --> D[Welch t-tests and Pearson chi-square tests]
    D --> E[Bonferroni correction]
    B --> F[Full logistic regression]
    F --> G[Reduced logistic regression]
    F --> H[Stratified 5-fold CV and ROC analysis]
    G --> H
    B --> I[Kaplan-Meier survival analysis]
    I --> J[Median-split curves and log-rank tests]
```

- **Exploratory analysis:** summary statistics, histograms, boxplots, normal and lognormal maximum-likelihood fits, Q-Q plots, Shapiro–Wilk tests, and Spearman correlations.
- **Hypothesis testing:** Welch's two-sample t-tests for six continuous baseline variables and Pearson chi-square tests for five categorical variables. Bonferroni correction controls the family-wise error rate over the 11 primary comparisons (adjusted significance threshold = 0.05/11 ≈ 0.004545).
- **Logistic regression:** unpenalized binomial GLMs with original clinical measurement units, adjusted odds ratios, 95% confidence intervals, and a comparison of the full 11-predictor model with a reduced four-predictor model.
- **Model evaluation:** pooled out-of-fold predictions from stratified five-fold cross-validation, with a 0.50 classification threshold and ROC-AUC.
- **Survival analysis:** Kaplan–Meier survival curves accounting for right-censoring, plus unadjusted log-rank tests comparing groups defined by sample medians. The overall curve includes pointwise Greenwood-based confidence intervals.

## Results

### Primary hypothesis tests

Four baseline numerical variables met the Bonferroni-adjusted threshold.

| Predictor | Welch t-statistic | Raw p-value | Bonferroni-adjusted p-value |
|---|---:|---:|---:|
| Age | 4.186 | 0.00004735 | 0.000521 |
| Ejection fraction | -4.567 | 0.00000965 | 0.000106 |
| Serum creatinine | 4.153 | 0.00006399 | 0.000704 |
| Serum sodium | -3.165 | 0.001872 | 0.020596 |

Deaths were associated with higher mean age and serum creatinine and lower mean ejection fraction and serum sodium. None of the remaining seven primary comparisons met the corrected significance threshold; this is not evidence that their associations are absent.

### Reduced logistic regression

The reduced model used age, CPK, ejection fraction, and serum creatinine. CPK was statistically significant in the initial full model but was not statistically significant in the reduced model.

| Predictor | Coefficient | Adjusted odds ratio | 95% confidence interval for OR | p-value |
|---|---:|---:|---|---:|
| Age (per year) | 0.053524 | 1.0550 | 1.0295–1.0811 | <0.0001 |
| CPK (per mcg/L) | 0.0001935 | 1.000194 | 0.999932–1.000455 | 0.1469 |
| Ejection fraction (per percentage point) | -0.070447 | 0.9320 | 0.9060–0.9587 | <0.0001 |
| Serum creatinine (per mg/dL) | 0.670765 | 1.9557 | 1.4231–2.6877 | <0.0001 |

The fitted intercept was -2.575286. In the reduced model, holding the other included predictors constant, each additional year of age was associated with approximately 5.5% higher odds of recorded death. A one-percentage-point increase in ejection fraction was associated with approximately 6.8% lower odds, and a 1 mg/dL increase in serum creatinine was associated with approximately 95.6% higher odds. Odds ratios describe associations, not causal changes in probability.

### Predictive performance

| Performance metric | Full model (11 predictors) | Reduced model (4 predictors) |
|---|---:|---:|
| Accuracy | 75.25% | **76.59%** |
| Precision | 65.28% | **70.31%** |
| Recall | **48.96%** | 46.88% |
| ROC-AUC | 0.759 | **0.775** |

The reduced model improved accuracy, precision, and ROC-AUC slightly, while recall fell. It correctly identified fewer than half of the observed deaths at the 0.50 threshold; the resulting model is not suitable for clinical use without further development and validation. There is no external test cohort, and the reduced predictor set was chosen using the full dataset before cross-validation, potentially favoring the reduced model's evaluation.

### Kaplan–Meier survival and log-rank comparisons

The final observed Kaplan–Meier survival estimate was approximately 0.576 (about 0.6 as reported in the course paper). The comparison groups were defined using the sample medians, not clinically validated thresholds.

| Predictor | Sample median split | Unadjusted log-rank p-value |
|---|---:|---:|
| Age | 60 years | 0.026064 |
| CPK | 250 mcg/L | 0.813630 |
| Ejection fraction | 38% | 0.002089 |
| Serum creatinine | 1.1 mg/dL | 0.00000416 |

The patterns showed lower estimated survival in the older age, lower ejection fraction, and higher serum creatinine groups. CPK showed little evidence of a survival difference. These are exploratory, unadjusted group comparisons; censoring and median splitting are important interpretive limitations.

## Key findings

Age, ejection fraction, and serum creatinine showed consistent associations across the primary hypothesis tests, reduced logistic regression, and Kaplan–Meier comparisons. The four-predictor logistic regression model preserved moderate discrimination while using substantially fewer variables than the full model.

The project illustrates the distinction between statistical association, classification performance, and time-to-event analysis.

## Technologies

Python, pandas, NumPy, SciPy, statsmodels, scikit-learn, Matplotlib, seaborn, and Jupyter Notebook.

## Repository contents

- [heart_failure_analysis.ipynb](heart_failure_analysis.ipynb): reproducible workflow including exploratory plots, distribution fitting, hypothesis tests, GLMs, cross-validation, ROC curves, and survival analysis.
- [final_report.pdf](final_report.pdf): original academic research report.
- [heart_failure_clinical_records_dataset.csv](heart_failure_clinical_records_dataset.csv): original publicly licensed UCI dataset used in the project.
- [requirements.txt](requirements.txt): suggested Python environment dependencies.

## Running the notebook

1. Clone or download the repository, keeping the notebook and CSV dataset together.
2. Install the required libraries:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Launch Jupyter Notebook or upload the files to Google Colab.
4. Run every cell in order. The notebook validates the dataset and automatically creates numbered subfolders inside `output/` containing CSV summaries, regression results, and figures.
5. If the dataset is absent, the notebook attempts to retrieve it from the UCI repository. Alternatively, obtain the CSV from the [official dataset page](https://archive.ics.uci.edu/dataset/519/heart+failure+clinical+records).

The repository preserves the original saved notebook results and removes local machine filesystem paths from saved outputs. The main hypothesis-test statistics, unpenalized logistic regression coefficients and cross-validation metrics, Kaplan–Meier estimate, and log-rank tests were independently recomputed using the supplied dataset. They agree with the reported results to the displayed precision. The original statsmodels notebook itself was not rerun end to end in the verification environment.

## Limitations

- The dataset contains only 299 patients and may not generalize to other populations.
- Variables are observational; statistical associations do not establish causal effects.
- Binary logistic regression models recorded death during variable-length follow-up rather than death at a fixed forecast horizon.
- Reduced-model predictor selection was not nested within validation folds. An independent cohort or nested validation would offer a stronger comparison.
- Recall at the chosen threshold is limited, and no external clinical validation or deployment evaluation has been performed.
- Median splits lose information from continuous predictors; individual log-rank tests are exploratory and unadjusted. The analysis does not include a multivariable Cox proportional hazards model.
- This is an academic research project, not a diagnostic or clinical decision-support tool.

## Dataset attribution

Heart Failure Clinical Records [Dataset]. (2020). UCI Machine Learning Repository. [https://doi.org/10.24432/C5Z89R](https://doi.org/10.24432/C5Z89R). Distributed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The CSV is redistributed without modification.

Related study: Chicco, D., & Jurman, G. (2020). Machine learning can predict survival of patients with heart failure from serum creatinine and ejection fraction alone. *BMC Medical Informatics and Decision Making, 20*, 16. [https://doi.org/10.1186/s12911-020-1023-5](https://doi.org/10.1186/s12911-020-1023-5).
