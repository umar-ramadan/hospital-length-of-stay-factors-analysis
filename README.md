# Factors Associated with Hospital Length of Stay

**Healthcare Data Analytics Project | Python, Data Cleaning, Statistical Analysis & Regression**

> **Disclaimer:** This project uses AI-generated synthetic data (50,000 raw records; 48,019 analysed) modelled on Nigerian hospital admission records for educational and analytical demonstration. The findings describe statistical patterns within this synthetic dataset only—they do not represent real patients, establish clinical causation, or constitute medical or operational advice.

---

## 1. Project Overview & Business Problem

Hospital length of stay (LOS) is a core operational metric for bed capacity, staffing allocation, infection control, and care costs. Long, unpredictable stays create emergency department bottlenecks and delay elective admissions.

Using **48,019 cleaned hospital admission records**, this project answers two core questions:
1. **Driver Identification:** Which patient and admission characteristics—age, gender, primary diagnosis, previous admissions, 30-day readmission status, admission type, ward, comorbidity count, and payment type—are significantly associated with length of stay, and how large are their practical effects?
2. **Explanatory & Predictive Power:** How much of the overall variation in length of stay do these routine admission factors explain together?

**Tools & Libraries:** Python 3, pandas, NumPy, SciPy, scikit-learn, statsmodels, Matplotlib, Jupyter Notebook

---

## 2. Project Files

* [View Full Project Report (PDF)](Length_of_Stay_Analysis_Report.pdf)
* [View Dirty (Raw) Dataset (CSV)](Dirty_Length_of_Stay_Analysis_Dataset.csv)
* [View Cleaned Dataset (CSV)](Cleaned_Length_of_Stay_Analysis_Dataset.csv)
* [View Analysis Notebook (ipynb)](Length_of_Stay_Analysis_Code.ipynb)

---

## 3. Key Findings

### Statistical Associations (Univariate & Bivariate Analysis)
Across the **48,019 admissions**, length of stay was right-skewed with a **mean of 5.50 days** and a **median of 4.00 days** (IQR: 3–7 days; range: 1–46 days). Because large sample sizes make even trivial differences statistically significant, effect sizes ($\eta^2$, Cohen's $d$, Spearman $\rho$) were prioritised alongside $p$-values:

| Factor | Key Group / Trend Comparison | $p$-value | Effect Size | Practical Magnitude |
| :--- | :--- | :---: | :---: | :--- |
| **Primary Diagnosis** | Tuberculosis (7.98 d) vs. Gastroenteritis (4.01 d) | $< 0.001$ | $\eta^2 = 0.082$ | **Medium** (strongest factor) |
| **30-Day Readmission** | Readmitted (7.05 d) vs. Not Readmitted (4.99 d) | $< 0.001$ | $\|d\| = 0.511$ ($r = 0.18$) | **Medium** ($t$-test) / Small ($U$-test) |
| **Ward** | ICU (7.73 d) vs. Medical (5.32 d) & Emergency (5.24 d) | $< 0.001$ | $\eta^2 = 0.027$ | **Small** (driven by ICU) |
| **Comorbidity Count** | 0 conditions (4.33 d) to 5+ conditions (7.80 d) | $< 0.001$ | $\rho = 0.205$ ($\eta^2 = 0.043$) | **Small / Weak** |
| **Age** | 5–17 yrs (4.36 d) to 65+ yrs (6.93 d) | $< 0.001$ | $\rho = 0.188$ ($\eta^2 = 0.034$) | **Small / Weak** |
| **Admission Type** | Emergency (5.84 d) vs. Elective (5.07 d) | $< 0.001$ | $\eta^2 = 0.008$ | **Negligible** |
| **Previous Admissions** | 0 prior (5.19 d) to 4+ prior (6.75 d) | $< 0.001$ | $\rho = 0.082$ ($\eta^2 = 0.007$) | **Negligible / Very Weak** |
| **Gender** | Male (5.51 d) vs. Female (5.49 d) | $0.595$ | $d = 0.005$ | **Not significant** |
| **Payment Type** | HMO (5.41 d) to Waiver/Exempt (5.52 d) | $0.414$ | $\eta^2 = 0.0001$ | **Not significant** |

<img width="1674" height="1094" alt="los_page_15_img_0_FormXob 5f9383018c7d2e1aa3fe837e06a0a95c" src="https://github.com/user-attachments/assets/b379030c-537b-4d92-8225-64e7ada51f24" />


* **Diagnosis & Ward Dynamics:** Tuberculosis (7.98 days), sepsis (7.42 days), stroke (7.27 days), chronic kidney disease (6.92 days), and heart failure (6.81 days) required the longest stays. Across hospital wards, **ICU patients stayed ~2.4 days longer** than general medical-ward patients, while all non-ICU wards clustered tightly between 5.24 and 5.37 days.

<img width="1574" height="854" alt="los_page_17_img_0_FormXob 3662b39c26526685795b159aea357824" src="https://github.com/user-attachments/assets/03387205-a817-4588-ae09-8c87b2a8866d" />


### Explanatory & Predictive Performance (Log-Linear Regression)
A Multiple Linear Regression model fitted on natural-log-transformed length of stay ($\ln(\text{LOS})$) across 34 one-hot-encoded predictors (evaluated on a 20% unseen hold-out test set of **9,604 records**) achieved:

| Metric | Result | Benchmark / Context |
| :--- | :---: | :--- |
| **$R^2$ (Variance Explained)** | **0.1967** | Recorded factors explain **~19.7%** of log-LOS variation |
| **Adjusted $R^2$** | **0.1961** | Virtually identical to $R^2$ given $n = 48,019$ |
| **Mean Absolute Error (MAE)** | **2.61 days** | Evaluated on unseen test set ($n = 9,604$) vs. 5.50-day mean stay |
| **Overall Model $F$-test** | **$p < 0.001$** | Statistically significant overall fit, but high residual variance |

* **Core Takeaway:** While seven patient and admission factors show statistically significant associations with length of stay ($p < 0.001$), **~80% of the variation remains unexplained** by admission demographics and administrative labels alone—reflecting unrecorded clinical severity, procedural complexity, complications, and discharge bottlenecks.

---

## 4. Illustrative Recommendations & Next Steps

### Operational & Analytical Recommendations (Illustrative)
* **Target Diagnosis-Specific Care Pathways:** Prioritise standardised clinical pathways and early discharge milestones for high-stay diagnoses—specifically **tuberculosis, sepsis, stroke, chronic kidney disease, and heart failure**.
* **Trigger Early Discharge Planning at Admission:** Flag patients aged **65+**, those with **3+ comorbidities**, and patients with **multiple prior admissions** for early social-support and discharge coordination.
* **Audit ICU Step-Down & Post-Discharge Transitions:** Review ICU step-down criteria (where stays average 2.4 days longer) and implement structured discharge checklists for extended-stay patients, who exhibited higher 30-day readmission rates.
* **Standardise Point-of-Entry Data Capture:** Enforce structured drop-down fields (e.g., ICD-10 diagnosis codes, standardised ward/payment labels) and mandatory numeric validation at registration to eliminate the 74 diagnosis spellings and 1,231 invalid LOS records seen in raw logs.

### Technical Next Steps
1. **Post-Hoc & Interaction Modelling:** Run Holm-adjusted Tukey/Games-Howell pairwise tests across diagnoses and wards, and test interaction terms (e.g., `age × diagnosis`, `ICU × comorbidity_count`).
2. **Count & Skewed-Outcome Distributions:** Benchmark the log-linear OLS model against **Gamma**, **Poisson**, and **Negative Binomial** generalised linear models (GLMs) tailored for positive, right-skewed stay counts.
3. **Non-Linear Ensembles & Survival Analysis:** Evaluate tree-based ensembles (Random Forest, Gradient Boosting) on identical train/test splits and apply **time-to-discharge survival analysis** (Kaplan–Meier / Cox models).
4. **Real-World Clinical Validation:** Validate on anonymised Nigerian teaching hospital records enriched with physiological severity scores, surgical procedures, and documented discharge-delay reasons.

---

## 5. Methodology & Reproducibility

<details>
<summary><strong>Click to expand Data Cleaning, Hypothesis Testing & Regression Details</strong></summary>

### Data Cleaning & Validation Pipeline
The raw dataset (`50,000 rows × 12 columns`) underwent an 11-step logged cleaning workflow:
* **Deduplication & Standardisation:** Removed **750 duplicate rows** (`516` exact duplicates + `234` post-standardisation `patient_id` duplicates), stripped text units/words from **2,861 numeric cells** (`"45 yrs"`, `"3 days"`, `"two"`), and mapped **74 diagnosis variants**, **27 ward labels**, **14 gender spellings**, **13 payment labels**, **12 readmission codes**, and **10 admission types** into clean canonical categories.
* **Plausibility & Outcome Integrity:** Replaced **924 impossible values** (e.g., negative ages, 999-day stays) with `NaN` and excluded **1,231 records** lacking a valid `length_of_stay` without imputing the outcome, leaving **48,019 valid admissions** (96.0% retention).
* **Missing-Data Handling & Feature Grouping:** Applied median imputation for missing `age` (40 yrs; 939 records), `previous_admissions` (1; 1,615 records), and `comorbidity_count` (2; 2,585 records); labelled missing categoricals as `"Unknown"`; retained plausible IQR outliers; and derived `age_group`, `previous_admission_group`, and `comorbidity_group` (exporting 15 columns).

### Statistical & Regression Setup
* **Bivariate & Multi-Group Testing:** Paired parametric and non-parametric tests throughout—**Student $t$-test / Mann–Whitney $U$** (Cohen's $d$, rank $r$) for binary factors (`gender`, `readmitted_30d`), **One-Way ANOVA / Kruskal–Wallis** ($\eta^2$, $\epsilon^2$) for multi-category factors, and **Pearson $r$ / Spearman $\rho$** for numerical predictors ($\alpha = 0.05$).
* **Regression Specification:** Stratified/random 80:20 train-test split (`38,415` train / `9,604` test, fixed seed `42`). Fitted `LinearRegression()` and `statsmodels.OLS()` on $\ln(\text{length\_of\_stay})$ with 34 one-hot-encoded predictors (`drop_first=True`), computing hold-out MAE in days after exponential back-transformation.

</details>

---

## 6. Limitations

* **Synthetic Data Generation:** Records were synthetically generated to mirror Nigerian hospital patterns; associations and model fit reflect generator structure rather than real clinical evidence.
* **Unrecorded Clinical Severity & Delays:** Illness acuity scores, diagnostic/surgical procedures, in-hospital complications, and administrative discharge delays were not captured, accounting for ~80% unexplained variance.
* **Large-Sample Significance & Unadjusted Multiple Tests:** With $n = 48,019$, trivial differences reach $p < 0.001$ (e.g., admission type $\eta^2 = 0.008$), and multiple bivariate tests were conducted without Bonferroni/FDR adjustment.
* **Median Imputation & Post-Discharge Variables:** Median imputation concentrated 939 missing ages into the `35–49` bracket, and `30-day readmission` reflects a post-discharge outcome analysed strictly as an associative marker.

---

**Author:** Nrs Umar Ramadan — Healthcare / Clinical Data Analyst | Registered Nurse  
**Connect:** [LinkedIn](https://www.linkedin.com/in/umar-ramadan-b11a1a445) | [Email](mailto:umarramadan206@gmail.com)
