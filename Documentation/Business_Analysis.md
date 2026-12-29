# Business Analysis and Findings

This document consolidates the findings shown in the supplied executive review and dashboard, while keeping notebook/export issues visible. Values below are report-derived summaries, not a fresh re-execution of the notebook. They should be read as the current reported state of the project.

## 1. Business question

How can lenders use client application counts, credit enquiries and tradeline activity to understand observed credit behaviour and identify patterns that may warrant further review?

The work is descriptive. The supplied datasets do not contain repayment, arrears, delinquency or default outcomes. Therefore, the project does not validate credit-loss prediction or borrower default risk.

## 2. Dataset coverage

| Dataset | Rows | Source columns | Main grain |
|---|---:|---:|---|
| Base file | 24,800 | 3 | One row per client ID |
| Enquiry data | 24,500 | 4 | One row per client ID |
| Tradeline data | 25,000 | 5 | One row per client ID |

The executive review reports 25,000 unique IDs across the union and 24,304 IDs common to all three sources. It also reports 49 missing `Applied` values in the base file, 200 missing six-month tradeline values and 367 missing six-month enquiry values.

## 3. Application and approval profile

| Metric | Reported result |
|---|---:|
| Known applications | 49,118 |
| Total raw approvals | 29,632 |
| Approvals paired with known applications | 29,566 |
| Complete-case weighted approval share | 60.19% |
| Clients with at least one application | 19,731 |

The 49 rows with missing `Applied` values contain 66 approvals. Those approvals are not paired with a known application denominator.

### Approval share by applications per client

| Applications per client | Clients | Applications | Paired approvals | Approval share |
|---:|---:|---:|---:|---:|
| 1 | 5,008 | 5,008 | 4,003 | 79.9% |
| 2 | 4,909 | 9,818 | 6,944 | 70.7% |
| 3 | 4,964 | 14,892 | 8,860 | 59.5% |
| 4 | 4,850 | 19,400 | 9,759 | 50.3% |

**Interpretation:** Approval share decreases across the displayed application-frequency groups. This is a descriptive association. It does not establish the cause, borrower distress or future default. It is a prompt to examine timing, lender breadth, purpose, affordability and other contextual variables.

## 4. Credit activity and enquiries

| Measure | Average | Median |
|---|---:|---:|
| Tradelines — 6 months | 9.49 | 10 |
| Tradelines — 1 year | 18.13 | 18 |
| Tradelines — 2 years | 26.39 | 27 |
| Enquiries — 6 months | 7.04 | 7 |
| Enquiries — 1 year | 14.37 | 14 |
| Enquiries — 2 years | 21.62 | 22 |
| Weighted enquiry index | 9.24 | 9.25 |

The weighted enquiry index is a project-defined measure using 70% of the six-month count and 30% of the one-year count. Since the windows overlap, the score is descriptive and must not be represented as a bureau score.

The maximum three-month trade amount average is shown as 10,471.49 in the executive review; the currency/unit is not confirmed.

## 5. Bivariate analysis

| Variable pair | Pearson correlation |
|---|---:|
| 6-month tradelines vs. 6-month enquiries | +0.0056 |
| 6-month tradelines vs. applications | -0.0019 |
| 6-month enquiries vs. applications | +0.0070 |
| Maximum 3-month trade amount vs. applications | +0.0024 |
| Maximum 3-month trade amount vs. approvals | -0.0044 |
| 1-year enquiries vs. 1-year tradelines | +0.0023 |

These selected correlations are near zero and indicate little linear association in the analysed matched observations. They do not rule out non-linear relationships, demonstrate statistical significance or establish lack of decision value.

## 6. Segmentation results

### Python `Risk_Profile`

| Segment | Clients | Share |
|---|---:|---:|
| Medium Risk | 16,798 | 68.56% |
| High Risk | 4,811 | 19.64% |
| Low Risk | 2,891 | 11.80% |

Rules from the executive review: Low if both six-month counts are ≤5; Medium if not Low and both counts are ≤15; otherwise High.

### Power BI `Credit_Spend_Risk_Segment`

| Segment | Clients | Share | Applications | Approval share |
|---|---:|---:|---:|---:|
| Low Risk | 15,006 | 60.02% | 29,562 | 60.30% |
| High Risk | 8,793 | 35.17% | 17,192 | 59.71% |
| Medium Risk | 1,201 | 4.80% | 2,364 | 62.44% |

The dashboard rule uses six-month tradeline count and the maximum three-month trade amount. These classifications are separate from Python `Risk_Profile`; do not combine them or call them validated risk grades.

### Tradeline activity level

| Activity level | Clients | Share | Approval share |
|---|---:|---:|---:|
| Low activity | 7,419 | 29.68% | 60.72% |
| Medium activity | 12,689 | 50.76% | 60.21% |
| High Activity | 4,892 | 19.57% | 59.35% |

Approval shares are close across the activity groups. Six-month tradeline count alone does not show strong separation in approval outcomes in this sample.

### Engagement mix

| Segment | Clients | Share |
|---|---:|---:|
| Engaged Clients | 10,581 | 42.32% |
| Moderate / Mixed Engagement | 11,028 | 44.11% |
| Less Engaged Clients | 2,891 | 11.56% |
| Unmatched / Missing | 500 | 2.00% |

These labels describe the mix of credit enquiries and tradeline activity, not engagement with a lender's app or digital channel.

## 7. Dashboard pages

### Executive Overview

Presents client/applicant/application/approval KPIs, an application-to-approval funnel, risk/activity segment counts and the average credit activity versus enquiry comparison. The funnel combines different units (clients, applicants, applications, approvals); avoid reading it as a conventional conversion funnel without redesigning or clearly separating the measures.

### Credit Behaviour & Bivariate Drivers

Compares six-month and one-year tradelines and enquiries across activity groups; displays average enquiry score and approval rate by risk tier; and summarises maximum trade amount and application outcomes. The amount unit is not confirmed.

### Risk Segmentation & Client Drilldown

Presents high-risk and engaged-client percentages, approval/application comparisons by tier, a client-level audit table and a risk-versus-engagement matrix. The public screenshot copy masks the visible client ID values. The underlying PBIX has not been included in the public folder because it may contain the full row-level client table.

## 8. Data-quality and analytical caveats observed in supplied files

1. The notebook contains an assignment that can overwrite the entire `Applied` column with `Approved`. The executive review identifies this as a critical defect.
2. The transformed `base_file.txt` replaces missing `Applied` values with zero and contains 34 infinite `Approval_rate` values.
3. The notebook's `Credit_Utilization` formula divides a monetary amount by the sum of an amount and a count. This is not conventional credit utilisation; no credit limit/balance pair is supplied.
4. The dashboard's overall approval card is around 60.33% using all recorded approvals, while the executive review's complete-case paired approval share is 60.19%. The denominators differ because 66 approvals are on 49 records with missing `Applied`.
5. The two risk taxonomies use different features and thresholds.
6. `Max_Trade_3m_Out` has no verified currency/unit in the supplied materials.

This package does not change the notebook's calculations or claim that these issues have been fixed. It documents the current project state and separates source-based reported values from invalid/inconsistent outputs.

## 9. Business recommendations supported by the current descriptive analysis

- Treat repeated applications as a prompt for contextual review, not an automatic decline rule.
- Examine application timing, purpose, lender breadth, affordability and rejection reasons before interpreting repeated applications.
- Keep unknown values distinct from zero and show the denominator behind every rate.
- Preserve Python and Power BI segmentation methods as separate, explicitly named heuristics.
- Do not use the current heuristics for automated lending decisions without validating them against actual repayment outcomes.
- Add credit limits, outstanding balances, affordability variables, application timestamps, lender/product type and repayment/delinquency outcomes to support a stronger future assessment.
- Confirm the unit/currency of `Max_Trade_3m_Out` before displaying it as a monetary KPI.

## 10. Data and risk boundary

The work supports exploratory credit-behaviour analysis and review prioritisation. It does not demonstrate repayment performance, prove default risk, estimate expected credit loss or validate a credit score.
