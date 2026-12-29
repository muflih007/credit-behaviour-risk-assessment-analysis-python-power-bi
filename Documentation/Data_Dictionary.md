# Data Dictionary

This dictionary describes the fields present in the three supplied source tables and their processed counterparts. It does not add the sample-only fields from the planning notes that were not found in the actual files.

## 1. `base_file`

| Field | Type / role | Description |
|---|---|---|
| `Client_ID` | Identifier | Client-level key used to relate records across the three source tables. |
| `Applied` | Numeric count | Recorded number of loan applications for the client. |
| `Approved` | Numeric count | Recorded number of approved applications for the client. |

Processed export additionally includes:

| Field | Type / role | Description |
|---|---|---|
| `Approval_rate` | Derived numeric rate | Client approval ratio as represented in the supplied processed export. The export contains invalid/infinite values and is not a publication-ready validated metric. |

## 2. `enquiry_data`

| Field | Type / role | Description |
|---|---|---|
| `Client_ID` | Identifier | Client-level key. |
| `Total_Enquiry_6m_In` | Numeric count | Recorded credit enquiries in the six-month look-back window. |
| `Total_Enquiry_1y_In` | Numeric count | Recorded credit enquiries in the one-year look-back window. |
| `Total_Enquiry_2y_In` | Numeric count | Recorded credit enquiries in the two-year look-back window. |
| `Enquiry_score` | Derived numeric index | Project-defined weighted index shown in the processed data. The executive review describes it as 0.7 × 6-month enquiries + 0.3 × 1-year enquiries. It is not a bureau score. |

## 3. `tradeline_data`

| Field | Type / role | Description |
|---|---|---|
| `Client_ID` | Identifier | Client-level key. |
| `Total_Tradelines_6m_In` | Numeric count | Recorded tradeline count in the six-month look-back window. |
| `Total_Tradelines_1y_In` | Numeric count | Recorded tradeline count in the one-year look-back window. |
| `Total_Tradelines_2y_In` | Numeric count | Recorded tradeline count in the two-year look-back window. |
| `Max_Trade_3m_Out` | Numeric amount | Maximum three-month trade/outstanding amount as described in the notebook. Currency/unit is not confirmed in the supplied material. |
| `Activity_level` | Categorical feature | Rule-based activity band created from the six-month tradeline count: Low, Medium or High Activity. |

## 4. Additional derived fields shown in Power BI

| Field | Table | Description |
|---|---|---|
| `Credit_Spend_Risk_Segment` | `tradeline_data` | Dashboard rule-based trade-activity tier using six-month tradeline count and `Max_Trade_3m_Out`. |
| `Engagement_Segment` | `tradeline_data` | Credit-activity mix classification using tradeline and enquiry counts; this is not digital engagement with a lender. |
| `Risk_Profile` | Python merged analysis | Separate Python behavioural band using six-month enquiry and tradeline counts. It is not the same as the Power BI risk tier. |

## 5. Fields not present in the supplied source tables

The supplied CSVs do not contain client names, date of birth, gender, income, application dates, loan product types, credit limits, outstanding balances, repayment status, delinquency history or confirmed default outcomes. These should not be claimed as analysed features.
