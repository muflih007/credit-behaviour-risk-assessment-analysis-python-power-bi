# Credit Behaviour Analysis and Risk Assessment | Python & Power BI

A business-focused analysis of client-level loan application outcomes, credit enquiry frequency and tradeline activity. The project uses **Python** for data understanding, cleaning, exploratory analysis, feature engineering and behavioural segmentation, then uses **Power BI** to present portfolio KPIs, activity comparisons and rule-based client segments.

> **Project scope:** This is an exploratory credit-behaviour case study. The supplied data does not include repayment, delinquency or confirmed default outcomes. The risk-like labels are rule-based behavioural groups, not validated borrower-risk grades, a bureau score or a default prediction model.

---

## 1. Project overview

Lenders need to understand how clients use and seek credit while making responsible lending decisions. Application counts, enquiry frequency and tradeline activity provide a view of recorded credit behaviour, but they do not independently establish affordability, repayment capacity or future default.

This project combines three client-level datasets to examine application and approval patterns, credit enquiry activity and tradeline behaviour. Python is used to investigate the data and derive descriptive features. Power BI brings the findings together in a three-page interactive report.

The analysis is designed to help stakeholders:
- Understand the coverage and quality of the client-level datasets.
- Examine recorded application and approval counts.
- Compare recent and longer-window enquiry and tradeline activity.
- Explore relationships among the available credit-behaviour indicators.
- Review the rule-based client groupings created in Python and Power BI.
- Identify patterns that may warrant additional assessment or further data collection.

The project is descriptive and diagnostic. It does not prove causation or predict loan defaults.

## 2. Business problem

**How can lenders use client application, credit enquiry and tradeline information to understand observed credit behaviour, identify patterns that may warrant closer review, and support more informed lending assessments?**

The project investigates five connected business questions:

1. How complete and consistent are the three client-level datasets?
2. How do application counts and recorded approvals vary across clients?
3. How do enquiry and tradeline counts compare across six-month, one-year and two-year windows?
4. What relationships appear between credit activity, enquiries, applications and approvals?
5. How do descriptive client segments differ in their observed activity and approval patterns?

## 3. Business objectives

- Assess data quality, completeness and client-ID coverage across the source tables.
- Understand application and approval patterns in the available base file.
- Examine individual distributions and pairwise relationships among credit variables.
- Engineer descriptive measures such as approval rate, weighted enquiry score and activity bands.
- Compare the Python behavioural profile with the separate Power BI trade-activity tiers.
- Present the analysis through an interactive Power BI dashboard.
- Translate observed patterns into review questions and practical data requirements for lenders.

## 4. Dataset overview

The project uses three source datasets.

| Dataset | Analytical grain | Rows | Source columns | Main information |
|---|---|---:|---:|---|
| Base file | Client | 24,800 | 3 | Client ID, applications and approvals |
| Enquiry data | Client | 24,500 | 4 | Enquiry counts over 6-month, 1-year and 2-year windows |
| Tradeline data | Client | 25,000 | 5 | Tradeline counts over 6-month, 1-year and 2-year windows, plus maximum 3-month trade amount |

**Client coverage reported in the executive review:**

| Coverage measure | Result |
|---|---:|
| Combined unique Client IDs | 25,000 |
| IDs present in all three datasets | 24,304 |
| Base clients absent from enquiry data | 496 |
| Enquiry clients absent from base file | 196 |
| Tradeline clients absent from base file | 200 |
| Tradeline clients absent from enquiry data | 500 |

The common join key is `Client_ID`. An absent record should not automatically be converted to zero activity; missing and zero are different states.

> **Data availability:** The repository package contains aggregate findings and a data dictionary. Row-level client files are kept outside the public project folder because the source provenance and public-release permission were not established from the supplied materials. See `Documentation/Data_Dictionary.md` and `Documentation/Business_Analysis.md`.

### Important field definitions

| Field | Meaning |
|---|---|
| `Applied` | Recorded number of loan applications for a client. |
| `Approved` | Recorded number of approvals for a client. |
| `Total_Enquiry_*` | Recorded credit enquiries over the named observation window. |
| `Total_Tradelines_*` | Recorded tradeline counts over the named observation window. |
| `Max_Trade_3m_Out` | Maximum three-month trade/outstanding amount as described in the notebook; unit/currency not confirmed. |
| `Enquiry_score` | Project-defined weighted enquiry index, not a standard bureau score. |

The supplied source data does not contain names, DOB, gender, income, loan product type, application dates, credit limits, outstanding balances, repayment history or confirmed default labels. The sample data dictionary shared during planning included some example fields that are not present in the actual files.

Full field definitions are in [`Documentation/Data_Dictionary.md`](Documentation/Data_Dictionary.md).

## 5. Analysis workflow

The Python notebook follows six main stages.

### 5.1 Data understanding
- Reviewed dimensions, columns, data types and descriptive summaries.
- Checked unique client IDs, duplicates and missing values.
- Compared Client_ID coverage across the three source tables.
- Reviewed logical ordering of the time-window counts.

### 5.2 Data cleaning and quality assessment
- Investigated missing values and invalid values.
- Checked data types and non-negative count fields.
- Reviewed the logical relationship between applications and approvals.
- Investigated outliers and applied the documented upper-tail capping approach to selected six-month count variables.

### 5.3 Univariate analysis
- Examined distributions of application and approval counts.
- Reviewed enquiry counts across three observation windows.
- Reviewed tradeline counts across three observation windows.
- Examined the distribution of maximum three-month trade amount and derived enquiry score.

### 5.4 Bivariate analysis
- Compared six-month tradelines with six-month enquiries.
- Examined selected credit activity and application/approval relationships.
- Calculated Pearson correlations on matched observations.
- Compared approval results across activity and application-frequency groups.

### 5.5 Feature engineering
- Created client approval-rate fields.
- Created a weighted enquiry index.
- Categorised tradeline activity.
- Built a Python `Risk_Profile` using enquiry and tradeline thresholds.
- Built separate Power BI risk and credit-activity engagement categories.

### 5.6 Advanced analysis and segmentation
- Compared client groups by credit behaviour.
- Examined application-frequency patterns.
- Compared descriptive approval shares across activity and rule-based risk tiers.
- Summarised segment-level metrics for Power BI and management review.

The notebook is included in the repository at `Python/Credit Behaviour Analysis and Risk Assessment.ipynb`. Its calculations have not been corrected or recalculated. Review its saved outputs for client-level identifiers before public distribution; the data-quality issues are documented rather than presented as resolved.

## 6. Key findings, trends and patterns

This section summarises the findings reported in the supplied executive presentation and dashboard. The detailed interpretation is also documented in `Documentation/Business_Analysis.md`.

### Finding 1 — Recorded approval share declines across higher application-frequency groups

| Applications per client | Clients | Applications | Paired approvals | Approval share |
|---:|---:|---:|---:|---:|
| 1 | 5,008 | 5,008 | 4,003 | 79.9% |
| 2 | 4,909 | 9,818 | 6,944 | 70.7% |
| 3 | 4,964 | 14,892 | 8,860 | 59.5% |
| 4 | 4,850 | 19,400 | 9,759 | 50.3% |

**Business meaning:** Approval share is lower in the higher application-frequency groups. This is a descriptive association; the data does not establish why the pattern occurs. Lenders could investigate application timing, lender breadth, purpose, product fit and affordability rather than treating frequency as an automatic decline trigger.

### Finding 2 — Applications and approvals require a clear denominator

| Metric | Reported value |
|---|---:|
| Known applications | 49,118 |
| Total raw approvals | 29,632 |
| Paired approvals on rows with known applications | 29,566 |
| Complete-case weighted approval share | 60.19% |
| Clients with at least one recorded application | 19,731 |

There are 49 rows with missing `Applied` values and 66 recorded approvals across those rows. Those approvals cannot be paired with a known application denominator. The complete-case weighted share is 29,566 ÷ 49,118.

### Finding 3 — Recorded tradeline and enquiry activity increases across longer observation windows

| Measure | Average | Median |
|---|---:|---:|
| Tradelines — 6 months | 9.49 | 10 |
| Tradelines — 1 year | 18.13 | 18 |
| Tradelines — 2 years | 26.39 | 27 |
| Enquiries — 6 months | 7.04 | 7 |
| Enquiries — 1 year | 14.37 | 14 |
| Enquiries — 2 years | 21.62 | 22 |
| Weighted enquiry index | 9.24 | 9.25 |

**Business meaning:** The longer windows contain more recorded activity, as expected for cumulative look-back periods. These measures describe recorded credit activity; they do not show outstanding debt burden, affordability or repayment performance.

### Finding 4 — Selected linear correlations are near zero

| Variable pair | Pearson correlation |
|---|---:|
| 6-month tradelines vs. 6-month enquiries | +0.0056 |
| 6-month tradelines vs. applications | -0.0019 |
| 6-month enquiries vs. applications | +0.0070 |
| Maximum 3-month trade amount vs. applications | +0.0024 |
| Maximum 3-month trade amount vs. approvals | -0.0044 |
| 1-year enquiries vs. 1-year tradelines | +0.0023 |

**Business meaning:** These selected variables show little linear association in the matched observations used. This does not rule out non-linear relationships, establish statistical significance or prove the measures have no decision value.

### Finding 5 — Two different rule-based risk classifications were created

**Python `Risk_Profile` — 24,500 enquiry/tradeline matched clients**

| Segment | Clients | Share |
|---|---:|---:|
| Medium Risk | 16,798 | 68.56% |
| High Risk | 4,811 | 19.64% |
| Low Risk | 2,891 | 11.80% |

Rules: Low if both 6-month counts are ≤5; Medium if not Low and both are ≤15; otherwise High.

**Power BI `Credit_Spend_Risk_Segment` — 25,000 tradeline clients**

| Segment | Clients | Share | Applications | Approval share |
|---|---:|---:|---:|---:|
| Low Risk | 15,006 | 60.02% | 29,562 | 60.30% |
| High Risk | 8,793 | 35.17% | 17,192 | 59.71% |
| Medium Risk | 1,201 | 4.80% | 2,364 | 62.44% |

The Power BI segment uses six-month tradeline count and maximum three-month trade amount. These two classification methods are different and must not be interpreted as the same risk model. Neither is validated against repayment outcomes.

### Finding 6 — Tradeline activity groups have similar approval shares

| Activity group | Clients | Share | Approval share |
|---|---:|---:|---:|
| Low activity | 7,419 | 29.68% | 60.72% |
| Medium activity | 12,689 | 50.76% | 60.21% |
| High Activity | 4,892 | 19.57% | 59.35% |

**Business meaning:** Approval shares are close across the three activity groups. Tradeline count alone is not a strong differentiator of approval outcomes in this sample.

### Finding 7 — Engagement groups describe credit-activity mix

| Group | Clients | Share |
|---|---:|---:|
| Engaged Clients | 10,581 | 42.32% |
| Moderate / Mixed Engagement | 11,028 | 44.11% |
| Less Engaged Clients | 2,891 | 11.56% |
| Unmatched / Missing | 500 | 2.00% |

These labels describe credit-activity combinations, not digital engagement with a lender or app.

## 7. Business insights and recommendations

| Observed finding | Business interpretation | Recommendation | Business purpose |
|---|---|---|---|
| Approval share declines across application-frequency groups | Repeated applications may reflect different client circumstances; cause is not established. | Review timing, lender breadth, purpose, product fit and affordability. | Add context before making a lending decision. |
| Tradeline activity bands have similar approval shares | Tradeline counts alone show limited separation in observed approvals. | Avoid using a single activity count as a standalone decision rule. | Reduce reliance on one-dimensional screening. |
| Selected Pearson correlations are near zero | The selected variables have little linear association in the tested sample. | Investigate richer features and possible non-linear relationships. | Improve analytical coverage before operational use. |
| Python and Power BI risk taxonomies differ | The two sets of labels describe different rule systems. | Keep rules, denominators and names explicit in reporting. | Prevent confusion in management interpretation. |
| Missing application counts coexist with approvals | Approval totals and application denominators are not fully paired. | Preserve missingness and disclose the complete-case denominator. | Maintain KPI integrity. |
| Maximum trade amount has an unconfirmed unit | Monetary interpretation may be misleading. | Confirm source definition and unit before applying currency formatting. | Improve metric governance. |

### Recommended management approach

Use the current segments only as exploratory review prompts. Do not automatically reject, price or restrict an application based on enquiry frequency, tradeline counts, maximum trade amount or the current heuristic segment labels.

For a stronger future credit-risk assessment, add repayment status, delinquency history, outstanding balances, credit limits, income/affordability, application timestamps, lender/product type and rejection reasons. Any future risk score should be back-tested against a defined repayment outcome and observation window.

## 8. Power BI dashboard

The supplied report contains three pages. The Risk Segmentation & Client Drilldown screenshot contains a client-level audit table. Confirm its identifiers are synthetic or authorised for public release before sharing.

### 8.1 Executive Overview

![Executive Overview](<PowerBI/Dashboard%20Screenshots/Executive%20Overview.png>)

**Purpose:** Provide a portfolio-level view of client counts, applicant counts, applications, approvals, application rate and enquiry score, alongside the application/approval funnel and activity/risk breakdown.

**Business use:** Start a management review by looking at application volume and approval outcomes, then explore activity and enquiry patterns. The funnel combines different units (clients, applicants, applications and approvals), so it should not be interpreted as a conventional conversion funnel without separating those units.

### 8.2 Credit Behaviour & Bivariate Drivers

![Credit Behaviour and Drivers](<PowerBI/Dashboard%20Screenshots/Credit%20Behaviour%20and%20Drivers.png>)

**Purpose:** Compare six-month and one-year tradeline/enquiry averages by activity segment, show enquiry score and approval-rate comparisons across tiers, and summarise maximum three-month trade amount with application outcomes.

**Business use:** Examine how recorded credit activity differs across groups. The amount unit is not confirmed, and the risk tiers are heuristic classifications.

### 8.3 Risk Segmentation & Client Drilldown

![Risk Segmentation and Client Drilldown](<PowerBI/Dashboard%20Screenshots/Risk%20Segmentation%20and%20Client%20Drilldown.png>)

**Purpose:** Present high-risk and engaged-client percentages, application/approval comparisons by tier, a client-level audit table and a risk-versus-engagement matrix.

**Business use:** Explore how the dashboard's trade-activity tiers overlap with credit-activity mix. The screenshot contains a client-level audit table; verify that its Client_ID values are synthetic or approved for public release. The tier is a descriptive heuristic, not a validated borrower-risk grade.

### 8.4 Power BI data model

The model uses `Dim_Client` as a shared client key connected to `base_file`, `enquiry_data` and `tradeline_data`. Validate cardinality, filter direction and unmatched-client behaviour in Power BI Desktop before relying on cross-table measures.

## 9. Important KPIs and definitions

| KPI | Meaning | Governance note |
|---|---|---|
| Total Clients | Distinct Client_ID count in `Dim_Client` | Depends on the dimension table and filter context. |
| Total Applicants | Clients with `Applied > 0` | Client count, not application count. |
| Total Applications | Sum of `Applied` | Application volume. |
| Total Approvals | Sum of `Approved` | Must be paired with the appropriate known application denominator. |
| Overall Approval Rate | Total approvals ÷ total applications | Weighted rate; the complete-case baseline reported in the executive review is 60.19%. |
| Avg Client Approval Rate | Average of each applicant's `Approved / Applied` ratio | Client-average measure; different from weighted overall approval rate. |
| Avg Enquiry Score | Average of the custom weighted index | Not a bureau score. |
| Avg Tradelines 6m | Average six-month tradeline count | Describes recorded account activity. |
| Avg Enquiries 6m | Average six-month enquiry count | Describes recorded credit enquiry activity. |
| Avg Max Trade 3m | Average of `Max_Trade_3m_Out` | Unit/currency not confirmed. |
| High Risk Clients % | High Risk client count ÷ total clients | Heuristic classification share, not actual default rate. |
| Engaged Clients % | Engaged client count ÷ total clients | Credit-activity mix, not digital engagement. |

See [`PowerBI/DAX_Measures_and_KPIs.md`](PowerBI/DAX_Measures_and_KPIs.md) for the measures transcribed from the supplied DAX document.

## 10. Data quality, limitations and interpretation boundary

The supplied executive review identifies several issues that remain part of the current project state:

1. A notebook assignment can overwrite the entire `Applied` column with the `Approved` column. The original notebook code is not changed in this package.
2. The transformed `base_file.txt` replaces 49 missing `Applied` values with zero and contains 34 infinite `Approval_rate` values.
3. The notebook's `Credit_Utilization` formula divides an amount by the sum of that amount and a tradeline count. This is not a valid conventional utilisation measure; the supplied data does not include a credit limit and balance pair.
4. The dashboard's approval KPI is reported at approximately 60.33%, while the complete-case paired approval share is 60.19%. The difference reflects 66 approvals attached to 49 records with missing application counts.
5. The Python and Power BI risk taxonomies use different features and thresholds.
6. The unit/currency of `Max_Trade_3m_Out` is unconfirmed.
7. No repayment, arrears, delinquency or default outcomes are supplied.

This repository does not correct or recalculate the submitted analytical logic. The findings are presented as reported in the current executive review and dashboard and the discrepancies are documented rather than hidden.

## 11. Technical stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI Desktop
- DAX

Install the listed Python dependencies with:

```bash
pip install -r requirements.txt
```

## 12. Repository structure

```text
credit-behaviour-risk-assessment-analysis-python-power-bi/
├── README.md
├── .gitignore
├── requirements.txt
├── Documentation/
│   ├── Business_Analysis.md
│   ├── Credit_Behaviour_DAX_Measures_and_KPIs_Professional.docx
│   └── Data_Dictionary.md
├── PowerBI/
│   ├── DAX_Measures_and_KPIs.md
│   ├── Dashboard Screenshots/
│   │   ├── Executive Overview.png
│   │   ├── Credit Behaviour and Drivers.png
│   │   └── Risk Segmentation and Client Drilldown.png
│   └── Power BI File/
│       └── Credit_risk_assesment_Dashboard.pbix
├── Presentation/
│   └── Credit_Behaviour_Risk_Assessment_Executive_Review.pptx
└── Python/
    └── Credit Behaviour Analysis and Risk Assessment.ipynb
```

The Power BI report file is stored in `PowerBI/Power BI File/`, while the three exported dashboard page images are kept separately in `PowerBI/Dashboard Screenshots/`.

## 13. How to access the project

1. Start with this README to understand the business problem, datasets and findings.
2. Review `Documentation/Data_Dictionary.md` for the actual fields in the source tables.
3. Review `Documentation/Business_Analysis.md` for the detailed findings and caveats.
4. Open `Python/Credit Behaviour Analysis and Risk Assessment.ipynb` to inspect the six-stage Python workflow. Review saved outputs for client-level identifiers before public distribution.
5. Review the three dashboard screenshots in `PowerBI/Dashboard Screenshots/`.
6. Open `PowerBI/Power BI File/Credit_risk_assesment_Dashboard.pbix` in Power BI Desktop to explore the interactive report.
7. Review the DAX measures and executive presentation for the management-reporting approach.

The notebook expects source files named `base_file.csv`, `enquiry_data.csv` and `tradeline_data.csv` in its working directory. The row-level source files are not included in this repository pending confirmation of source provenance and release permission. If you have authorised local copies, place them in the notebook's working directory before running it.

## 14. Publication and data privacy

The supplied source and processed datasets contain client-level identifiers alongside credit-behaviour and application information. The source provenance and public-release permission were not established from the uploaded materials. For that reason, row-level CSVs are not included in this public repository. The PBIX file is included under `PowerBI/Power BI File/`; verify that its model, report pages, and any drill-through or tooltip views do not expose identifiable or unauthorised client-level information before public distribution.

The dashboard drilldown screenshot, saved notebook outputs and executive presentation should be checked for client identifiers before public distribution. The video walkthrough is not included because it is not needed to understand, run or review the project. Do not assume numeric or pseudonymous Client_ID values are anonymous; confirm the records are synthetic or that public release is authorised.

## 15. Author

**Mohammed Muflih PM**  
Data Analytics Portfolio Project  
Python | Power BI | Financial Analytics

---

*This project demonstrates the analytical journey from understanding a financial business question to preparing data, analysing credit behaviour, building descriptive client segments, communicating findings through Power BI and translating results into review-focused business recommendations.*
