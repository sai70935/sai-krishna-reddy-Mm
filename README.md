# sai-krishna-reddy-Mm
MSDS692_S40_Data Science Practicum 2
# Do Payments from Drug Manufacturers Influence Prescribing Behavior?

## MSDS 696 – Practicum II

**Author:** Sai Krishna Reddy M  
**University:** Regis University  
**Program:** Master of Science in Data Science  
**Project Period:** October–December 2026

---

## 1. Project Overview

This project investigates the relationship between pharmaceutical manufacturer payments and Jardiance prescribing behavior among Medicare Part D healthcare providers in Colorado. The study examines whether providers with recorded manufacturer payments in 2023 generated more Jardiance prescription claims in 2024 than providers without matching payment records.

The project integrates two publicly available datasets from the Centers for Medicare and Medicaid Services (CMS) using National Provider Identifiers (NPIs). Exploratory data analysis, statistical hypothesis testing, and count regression models are used to examine prescribing patterns and evaluate the relationship between manufacturer payments and prescribing volume.

The findings identify an association rather than a causal relationship and support further investigation before considering policy changes.

## 2. Business Problem and Stakeholder

Pharmaceutical manufacturers provide financial payments to healthcare providers for activities such as consulting, meals, educational programs, and speaking engagements. These financial relationships raise questions about whether manufacturer payments are associated with medication prescribing behavior.

The primary stakeholder for this project is the Director of Medicare Prescription Drug Program Integrity.

The objective is to provide evidence that helps the stakeholder determine whether a targeted review of manufacturer payments and Jardiance prescribing is justified before implementing policy changes.

## 3. Research Question

Are pharmaceutical manufacturer payments recorded in 2023 associated with higher Jardiance prescribing volume among Colorado Medicare Part D healthcare providers in 2024?

### Research Objectives

- Integrate CMS Open Payments and Medicare Part D datasets using provider NPIs.
- Compare Jardiance prescribing volume between providers with and without matching payment records.
- Examine the relationship between payment amounts and prescribing volume.
- Evaluate Poisson Regression and Negative Binomial Regression.
- Examine the association after accounting for provider specialty groups.
- Evaluate model performance against a simple baseline.
- Develop an evidence-based recommendation for the decision-maker.

## 4. Research Scope

| Component | Description |
|---|---|
| Medication | Jardiance |
| Generic name | Empagliflozin |
| Geographic location | Colorado, United States |
| Manufacturer payment period | January–December 2023 |
| Prescribing period | January–December 2024 |
| Population | Medicare Part D Jardiance prescribers |
| Unit of analysis | Individual healthcare provider |
| Primary outcome | Total Jardiance claims per provider |
| Study design | Observational analysis |

## 5. Data Sources

### CMS Open Payments – 2023 General Payments

The Open Payments dataset contains reported financial relationships between healthcare providers and applicable manufacturers.

The Colorado extract used during initial data profiling contained:

- 197,081 records
- 91 columns
- 1,013 missing provider NPIs
- Approximately 0.51% missing provider NPIs

Official source:

https://openpaymentsdata.cms.gov/dataset/fb3a65aa-c901-4a38-a813-b04b00dfa2a9

### Medicare Part D Prescribers by Provider and Drug – 2024

This dataset contains provider-level and medication-specific prescribing information, including prescription claim counts and provider specialties.

Official source:

https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers/medicare-part-d-prescribers-by-provider-and-drug

The initial partial extract contained 202,684 records and 22 columns. Because this extract contained only 20 Colorado Jardiance records, the complete dataset was subsequently used for the analytical population.

The Week 3 report documented approximately 28 million records in the complete national dataset.

## 6. Technologies and Tools

The project uses Python-based data science tools and statistical analysis in Jupyter Notebook.

Relevant technologies include:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- SciPy
- Statsmodels
- GitHub

The exact package dependencies and versions should correspond to the final analytical notebook.

## 7. Data Dictionary

| Variable | Description |
|---|---|
| Covered_Recipient_NPI | Healthcare provider identifier in Open Payments |
| Prscrbr_NPI | Healthcare provider identifier in Medicare Part D |
| Total_Amount_of_Payment_USDollars | Reported manufacturer payment amount |
| Date_of_Payment | Date of the reported payment |
| Brnd_Name | Medication brand name |
| Gnrc_Name | Generic medication name |
| Tot_Clms | Total prescription claims, including refills |
| Tot_Benes | Number of Medicare beneficiaries |
| Payment status | Derived indicator of whether a matching payment record exists |
| Provider specialty | Healthcare provider specialty or specialty group |

## 8. Data Preprocessing

Data preparation involved examining dataset structures, identifying missing values, checking duplicate records, filtering relevant observations, and preparing provider identifiers for integration.

### Missing Values

The initial Open Payments dataset contained 1,013 records with missing provider NPIs. These records could not be directly linked to Medicare Part D using NPI and were excluded from direct NPI matching.

The initial Medicare Part D extract contained 110,252 missing beneficiary counts, representing approximately 54.40% of that extract. Suppressed beneficiary counts were not interpreted as zero because CMS suppresses certain information for privacy protection.

Prescription claim counts were selected as the primary outcome.

### Duplicate Records

Open Payments records were examined using payment record identifiers. Medicare Part D records were examined using provider and medication identifiers.

The final analytical dataset was organized at the provider level. The Week 4 validation reported no duplicate or missing NPIs within the training and holdout datasets.

### Data Filtering

The analysis focused on:

- Colorado healthcare providers.
- Jardiance prescribing records from 2024.
- Relevant manufacturer payment records from 2023.
- Providers identifiable through valid NPIs.

### Data Integration

The two datasets were integrated using the National Provider Identifier, a unique 10-digit healthcare provider identifier.

Providers were classified into two groups based on whether a matching manufacturer payment record was identified.

The absence of a matching payment record does not establish that a provider never received manufacturer payments.

## 9. Project Workflow

CMS Open Payments 2023 and Medicare Part D 2024

↓

Data collection and profiling

↓

Missing value and duplicate analysis

↓

Colorado and Jardiance filtering

↓

Provider-level NPI matching

↓

Final analytical dataset

↓

Exploratory data analysis

↓

Statistical hypothesis testing

↓

Poisson and Negative Binomial Regression

↓

Model validation and comparison

↓

Interpretation, limitations, and executive recommendation

## 10. Exploratory Data Analysis

The final analytical dataset consisted of 2,922 Colorado healthcare providers.

| Metric | Result |
|---|---:|
| Total healthcare providers | 2,922 |
| Providers with recorded payments | 268 |
| Providers without matching payments | 2,654 |
| Percentage with recorded payments | 9.17% |
| Percentage without matching payments | 90.83% |
| Total reported Jardiance claims | 111,517 |
| Average claims with recorded payments | 56.81 |
| Average claims without matching payments | 36.28 |
| Difference in average claims | 20.53 |
| Unadjusted relative difference | 56.59% |
| Overall mean claim count | 38.16 |
| Variance | 1,590.70 |
| Variance-to-mean ratio | 41.68 |

Providers with recorded manufacturer payments generated approximately 20.53 additional Jardiance claims per provider compared with providers without matching payment records.

Average claim counts were used instead of total claim counts because the two provider groups differed substantially in size.

## 11. Statistical Hypothesis Testing

### Research Hypotheses

**Null hypothesis (H0):** There is no difference in average Jardiance claim counts between providers with recorded manufacturer payments and providers without matching payment records.

**Alternative hypothesis (H1):** There is a difference in average Jardiance claim counts between the two groups.

### Welch's Independent Samples t-Test

Welch's t-test was used to compare average Jardiance claim counts because the provider groups differed in size and the test does not require equal population variances.

| Statistical measure | Reported result |
|---|---:|
| Mean difference | 20.53 |
| t-statistic | 4.658 |
| p-value | 0.00000494 |
| Reported 95% confidence interval | 11.85–29.20 |

The reported test indicates a statistically significant difference between the two groups.

However, the confidence interval requires independent recalculation using the underlying provider-level data before it can be considered fully validated.

### Spearman Correlation Analysis

Spearman correlation was used to examine the relationship between manufacturer payment amounts and Jardiance prescribing volume.

| Statistical measure | Reported result |
|---|---:|
| Spearman correlation coefficient | 0.0264 |
| p-value | 0.6671 |

The correlation coefficient indicates a very weak positive relationship, and the reported p-value does not provide statistically significant evidence of an association between payment amount and claim volume.

This result is important because the presence of recorded payments was associated with higher average claims, but larger payment amounts were not significantly associated with higher claim counts in the reported correlation analysis.

### Provider Specialty Comparison

The reported comparison between Family Practice and Nurse Practitioner groups produced a p-value of 0.5175.

This comparison did not provide statistically significant evidence of a difference between those two groups. It does not establish that provider specialty is irrelevant across the entire population.

## 12. Statistical Modeling

### Dependent Variable

The total number of Jardiance prescription claims per healthcare provider.

### Independent Variable

Recorded manufacturer payment status.

### Control Variable

Provider specialty groups.

### Baseline Model

The baseline model predicts the average Jardiance claim count calculated from the training dataset for every holdout provider.

The training mean was 38.49 claims per provider.

The baseline model provides a reference for evaluating whether the regression models improve predictive performance.

### Poisson Regression

Poisson Regression was evaluated because the dependent variable represents nonnegative integer count data.

However, the standard Poisson model assumes equality between the conditional mean and conditional variance.

The observed overall variance of 1,590.70 was substantially greater than the mean of 38.16, suggesting that a model capable of accommodating overdispersion should also be evaluated.

### Negative Binomial Regression

Negative Binomial Regression was selected as the primary model because it accommodates greater variability in count data.

The observed variance-to-mean ratio was approximately 41.68, indicating substantial marginal overdispersion.

Both Poisson Regression and Negative Binomial Regression were evaluated using the same explanatory variables and holdout validation approach.

Negative Binomial Regression also provides interpretable coefficients and incidence rate ratios that help explain the association between payment status and expected claim counts.

### Why Other Models Were Not Selected

Traditional Linear Regression does not naturally accommodate count distributions and may generate negative predictions.

Logistic Regression is designed primarily for categorical outcomes rather than claim counts.

Random Forest and other machine learning models could be considered for prediction, but the primary objective of this project was to examine an interpretable statistical association rather than solely maximize predictive performance.

## 13. Model Validation

The final analytical dataset was divided into approximately 80% training data and 20% holdout data.

| Validation metric | Result |
|---|---:|
| Total providers | 2,922 |
| Training providers | 2,337 |
| Holdout providers | 585 |
| Training percentage | Approximately 80% |
| Holdout percentage | Approximately 20% |
| Overlapping NPIs | 0 |
| Reported missing NPIs | 0 |
| Reported duplicate NPIs | 0 |

The provider-level holdout approach evaluates performance on providers not included in model training.

It does not establish predictive performance in a future year.

### Evaluation Metric

Mean Absolute Error (MAE) was selected to evaluate predictive performance.

MAE measures the average absolute difference between actual and predicted claim counts.

Lower MAE indicates better predictive performance.

## 14. Model Performance Comparison

| Model | Holdout MAE |
|---|---:|
| Baseline model | 22.10 |
| Poisson Regression | 21.26 |
| Negative Binomial Regression | 21.26 |

The regression models reduced the average prediction error by 0.84 claims compared with the baseline, representing approximately a 3.80% relative improvement.

Both regression models achieved the same MAE at the reported precision.

Negative Binomial Regression was selected because of its statistical suitability for overdispersed count data, not because it achieved better predictive performance than Poisson Regression.

Additional conditional dispersion diagnostics and repeated validation would strengthen the model selection.

## 15. Negative Binomial Regression Results

| Statistical measure | Reported result |
|---|---:|
| Incidence Rate Ratio (IRR) | 1.4657 |
| Lower 95% confidence bound | 1.3272 |
| Upper 95% confidence bound | 1.6185 |
| Specialty-adjusted relative difference | 46.57% |
| p-value | Less than 0.001 |
| Model convergence | Successful |

After accounting for provider specialty groups, providers with recorded manufacturer payments had approximately 46.57% higher expected Jardiance claim counts than providers without matching payment records.

The reported confidence interval corresponds to approximately 32.72% to 61.85% higher expected claim counts.

Although the association remained positive after accounting for specialty groups, the regression does not establish causation.

## 16. Key Findings

1. The final analytical population consisted of 2,922 Colorado Medicare Part D Jardiance prescribers.

2. Providers with recorded manufacturer payments generated an average of 56.81 Jardiance claims compared with 36.28 claims among providers without matching payment records.

3. The observed unadjusted difference was 20.53 additional claims per provider.

4. The reported Spearman correlation did not identify a statistically significant relationship between payment amounts and prescribing volume.

5. Negative Binomial Regression indicated approximately 46.57% higher expected claims after accounting for provider specialty groups.

6. Both regression models demonstrated modest predictive improvement over the baseline model.

7. The findings demonstrate an association rather than causation.

## 17. Statistical Validity – Four Questions

### What Defines the Label?

The outcome variable is the total number of Jardiance claims per provider during 2024, represented by Tot_Clms in the Medicare Part D dataset.

The exposure variable is whether a matching manufacturer payment record was identified during 2023.

### Where Do the Negatives Come From?

The comparison group consists of Colorado Medicare Part D Jardiance prescribers without matching manufacturer payment records under the study's filtering and matching procedures.

These providers are not necessarily confirmed to have received no manufacturer payments.

### Which Features Existed at Decision Time?

Manufacturer payment status was obtained from 2023 records, preceding the 2024 prescribing outcome.

Provider specialty groups were included in the regression. However, the timing of specialty information requires confirmation before claiming that all explanatory variables were available before the outcome period.

The holdout analysis should therefore be interpreted as provider-level validation rather than a prospective forecasting exercise.

### What Is the Sampling Frame?

The sampling frame consists of Colorado Medicare Part D healthcare providers with Jardiance prescribing records represented in the available CMS data.

Providers outside Colorado, providers outside Medicare Part D, and prescribing records excluded or suppressed under CMS reporting rules are not fully represented.

## 18. Changes from the Original Week 1 Proposal

The original proposal considered comparing Jardiance's share of drug-class prescriptions using propensity score matching, reweighting, bootstrapped confidence intervals, and E-value sensitivity analysis.

The final analysis focused on total Jardiance claims per provider using exploratory comparisons, statistical hypothesis testing, and count regression models.

| Original proposal | Final analytical approach |
|---|---|
| Jardiance share of drug-class claims | Total Jardiance claims per provider |
| Propensity score matching or reweighting | Specialty-adjusted count regression |
| Bootstrapped confidence interval | Reported statistical confidence intervals |
| E-value sensitivity analysis | Identified as additional work |
| State Medicaid pharmacy director | Medicare Prescription Drug Program Integrity Director |
| Prescriber education | Targeted review before policy changes |

The final outcome was defined using the available prescription claim count variable, making Poisson and Negative Binomial Regression appropriate methods to evaluate.

The stakeholder was refined to align more closely with the Medicare Part D population.

Propensity score matching and E-value sensitivity analysis are not presented as completed analyses.

These changes limit the strength of causal conclusions and are reflected in the final recommendation.

## 19. Project Milestones

| Week | Project activity |
|---|---|
| Week 1 | Research proposal, medication selection, and research scope |
| Week 2 | Data collection, profiling, missing values, and data quality assessment |
| Week 3 | Full dataset extraction, NPI matching, exploratory analysis, and statistical testing |
| Week 4 | Distribution analysis, baseline development, regression modeling, and validation |
| Week 5 | Interpretation of findings and executive recommendation |
| Week 6 | Executive memo and communication of statistical limitations |
| Week 7 | Final presentation preparation, question bank, and identification of remaining validation needs |
| Week 8 | Final presentation, project documentation, and reflection |

## 20. New Technique and Academic Learning

An important statistical technique explored during this project was Negative Binomial Regression for overdispersed count data.

The project provided practical experience in:

- Identifying count data distributions.
- Examining overdispersion.
- Comparing Poisson and Negative Binomial Regression.
- Interpreting incidence rate ratios.
- Evaluating predictive performance against a baseline.
- Distinguishing statistical association from causation.

The original proposal identified propensity score matching and E-value sensitivity analysis as new techniques. The final project instead emphasized count regression because the analytical outcome was defined as prescription claim counts.

The original academic coverage map should be considered alongside the final notebook to identify which course applications were demonstrated and which planned applications remained incomplete.

## 21. Limitations

The following limitations should be considered when interpreting the findings:

- The study is observational and cannot establish causation.
- Provider specialty groups do not account for every clinical or provider-level difference.
- Patient volume and underlying medical conditions may influence prescribing behavior.
- Missing or unmatched payment records may affect provider classification.
- CMS suppression rules may exclude low-volume prescribing records.
- The provider groups differ substantially in size.
- Prescription claims do not necessarily represent unique patients.
- Previous prescribing preferences may influence both manufacturer payments and subsequent prescribing.
- The study is limited to one medication, one state, and two consecutive reporting years.
- The reported unadjusted confidence interval requires additional verification.
- Exact manufacturer filtering and payment matching should be validated against the original analytical code.
- Predictive performance improvement was modest.

## 22. Executive Recommendation

Based on the observed difference of 20.53 additional Jardiance claims per provider and the positive specialty-adjusted association, this project recommends that the Director of Medicare Prescription Drug Program Integrity approve a targeted review of manufacturer payments and Jardiance prescribing among Colorado Medicare providers.

The targeted review should focus on:

- Validating manufacturer payment records and NPI matching.
- Examining provider characteristics and historical prescribing patterns.
- Verifying statistical estimates and confidence intervals.
- Investigating potential confounding factors.
- Assessing whether the observed relationship remains after additional adjustments.

If the prescribing difference becomes small or disappears after accounting for additional provider characteristics, expanding the review would not be recommended based on this evidence alone.

Immediate regulatory action, prescribing restrictions, or conclusions about individual healthcare providers are not supported by the current analysis.

## 23. Future Work

Future research could extend the analysis by:

- Including additional years of payment and prescribing data.
- Examining prior-year prescribing behavior.
- Including patient volume and clinical characteristics where available.
- Performing propensity score matching or reweighting.
- Conducting additional sensitivity analysis.
- Examining different payment categories.
- Evaluating other medications and geographical regions.
- Conducting repeated model validation and conditional dispersion diagnostics.
- Independently recalculating the reported confidence intervals.

## 24. Reproducibility

To reproduce the analysis:

1. Clone or download this GitHub repository.
2. Download the original CMS datasets from the official sources listed above.
3. Install the Python dependencies used in the analytical notebook.
4. Update the dataset paths in the notebook to match the local environment.
5. Run the notebook cells sequentially.
6. Review the generated descriptive statistics, statistical tests, visualizations, and model evaluation results.
7. Compare the generated results with the reported findings in this README and final presentation.

The original CMS datasets may not be included in the repository because of their large file sizes. Official data source links are provided to support data retrieval.

The notebook outputs are the primary evidence for the analytical results. Reported figures should be checked against those outputs, and any discrepancies should be documented.

## 25. Conclusion

This project examined the relationship between pharmaceutical manufacturer payments and Jardiance prescribing behavior among 2,922 Colorado Medicare Part D healthcare providers.

Providers with recorded manufacturer payments generated an average of 20.53 additional Jardiance claims per provider compared with providers without matching payment records.

Negative Binomial Regression indicated approximately 46.57% higher expected claim counts after accounting for provider specialty groups.

Although these findings demonstrate a positive association, they do not establish that manufacturer payments caused increased prescribing.

The final recommendation is to conduct a targeted review to validate the findings and investigate alternative explanations before considering policy changes.

## 26. References

Centers for Medicare and Medicaid Services. CMS Open Payments.

https://openpaymentsdata.cms.gov/

Centers for Medicare and Medicaid Services. Medicare Part D Prescribers by Provider and Drug.

https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers/medicare-part-d-prescribers-by-provider-and-drug

## 27. Author

**Sai Krishna Reddy M**

Master of Science in Data Science

Regis University

MSDS 696 – Practicum II

December 2026

---

*This project was completed for academic research purposes. The findings should not be interpreted as evidence of inappropriate prescribing, individual provider misconduct, or a causal relationship between manufacturer payments and medication prescribing.*
