# Factors Associated with Hospital Length of Stay

**Healthcare Data Analytics Project | Python, Data Cleaning, Statistical Analysis & Regression**

## 1. Project Overview

This project looks at which patient and admission factors are linked to how long patients stay in hospital. Length of stay matters because longer stays use more beds, staff time and money.

Using a dataset of 50,000 admission records, I tried to answer:

- Which factors are linked to longer hospital stay?

After data cleaning, 48,019 records were included in the analysis.

**Tools:** Python, pandas, NumPy, SciPy, scikit-learn, statsmodels, Matplotlib and Jupyter Notebook.

**Important:** This project uses AI-generated synthetic data. It shows my skills in healthcare data cleaning, statistical analysis and regression. It does not contain real patient records and does not provide clinical evidence.

## 2. Project Files

- [View Full Project Report (PDF)](Length_of_Stay_Analysis_Report.pdf)
- [View Dirty (Raw) Dataset (CSV)](Dirty_Length_of_Stay_Analysis_Dataset.csv)
- [View Cleaned Dataset (CSV)](Cleaned_Length_of_Stay_Analysis_Dataset.csv)
- [View Analysis Notebook (ipynb)](Length_of_Stay_Analysis_Code.ipynb)

## 3. Data Cleaning

The original dataset contained 50,000 records. The data was deliberately messy, so cleaning was an important part of the project.

The cleaning process involved:

- Removing 750 duplicate records.
- Converting numbers stored as text (for example "45 yrs" or "3 days") into numeric values.
- Standardising inconsistent labels for gender, diagnosis, admission type, ward, payment type and readmission.
- Setting impossible values (such as negative ages or a 999-day stay) to missing.
- Converting mixed date formats into one format.
- Filling missing age, previous admissions and comorbidity counts with the median.
- Labelling missing categories as "Unknown" instead of guessing them.
- Keeping unusual but plausible values, such as long stays.

Records with no usable length of stay (1,231) were removed, because the outcome should never be guessed.

**Final dataset: 48,019 records.**

## 4. Statistical Analysis

I used:

- Descriptive statistics to summarise the data.
- Independent samples t-test and Mann–Whitney U test to compare two groups (gender and 30-day readmission).
- One-way ANOVA and Kruskal–Wallis test to compare three or more groups (age group, diagnosis, admission type, ward and payment type).
- Pearson and Spearman correlation for age, previous admissions and comorbidity count.
- Effect sizes (Cohen's d, eta-squared, epsilon-squared and Mann–Whitney r) to measure how large each difference is, not just whether it is significant.

## 5. Regression Model

I used multiple linear regression on log-transformed length of stay, because length of stay is right-skewed. The data was split 80:20 into training (38,415 records) and test (9,604 records) sets.

Evaluation metrics: R², adjusted R², mean absolute error (MAE) and the overall model p-value.

## 6. Key Findings

### Statistical Associations

Primary diagnosis, comorbidity count, age, ward, previous admissions, admission type and 30-day readmission were all significantly associated with length of stay (p < 0.001). Gender (p = 0.595) and payment type (p = 0.414) were not.

- **Diagnosis** showed the largest group differences (η² = 0.082, a medium effect). Tuberculosis (7.98 days), sepsis (7.42 days) and stroke (7.27 days) had the longest average stays, compared with 4.01 days for gastroenteritis.
- **ICU patients** stayed about 2.4 days longer than medical-ward patients (7.73 vs 5.32 days).
- **Readmitted patients** had longer first stays (7.05 days) than those who were not readmitted (4.99 days).
- **Comorbidity count** and **age** had the strongest correlations with length of stay (ρ = 0.205 and 0.188), although both were weak.

### Model Performance

| Metric | Result |
|---|---|
| R² | 0.1967 |
| Adjusted R² | 0.1961 |
| Mean absolute error (MAE) | 2.61 days |
| Model p-value | < 0.001 |

The recorded factors together explain only about 20% of the variation in length of stay. On average, the model's predictions were about 2.6 days away from the true stay, compared with an average stay of 5.5 days. This means the model is useful for understanding patterns, but not accurate enough to predict the stay of an individual patient.

## 7. Limitations

- The dataset is synthetic.
- The results show associations, not causes.
- With nearly 50,000 records, even small differences are statistically significant, so effect sizes matter more than p-values.
- Clinical severity, procedures and discharge delays were not recorded.
- Missing values were filled with medians, which slightly reduces variation.
- Many tests were run without p-value adjustment.
- R², adjusted R² and the model p-value come from the model fitted on all patients, while MAE comes from the test set.
- No external validation using real-world hospital data was performed.

## 8. Conclusion

Several patient and admission factors, especially diagnosis, were clearly linked to length of stay, but most of the differences were small, and together they explained only about one-fifth of the variation.

The project shows that a statistically significant result is not always a large or useful one, and that records such as severity scores and discharge information would be needed to build a stronger model.


## Disclaimer

This project uses AI-generated synthetic data for educational and analytical demonstration. It does not represent real patients, establish clinical relationships or provide medical advice. It must not be used to make patient-care decisions.
