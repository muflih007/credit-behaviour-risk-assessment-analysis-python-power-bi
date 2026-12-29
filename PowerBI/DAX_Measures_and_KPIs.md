# DAX Measures and KPIs

The following measures were transcribed from the supplied DAX documentation. They are documented as implemented, not corrected or redefined here. Validate model relationships, filter context, denominators and missing-value handling before using them for operational lending decisions.

## Application and approval measures

### Application Rate %
```dax
Application Rate % = DIVIDE([Total Applicants], [Total Clients], 0)
```

### Approval Rate vs Overall
```dax
Approval Rate vs Overall =
[Overall Approval Rate] - CALCULATE([Overall Approval Rate], ALLSELECTED('tradeline_data'))
```

### Avg Client Approval Rate
```dax
Avg Client Approval Rate =
AVERAGEX(
    FILTER('base_file', 'base_file'[Applied] > 0),
    DIVIDE('base_file'[Approved], 'base_file'[Applied], 0)
)
```

### Overall Approval Rate
```dax
Overall Approval Rate = DIVIDE([Total Approvals], [Total Applications], 0)
```

### Total Applicants
```dax
Total Applicants =
SUMX(
    FILTER('base_file', 'base_file'[Applied] > 0),
    1
)
```

### Total Applications
```dax
Total Applications = SUMX('base_file', 'base_file'[Applied])
```

### Total Approvals
```dax
Total Approvals = SUMX('base_file', 'base_file'[Approved])
```

### Total Clients
```dax
Total Clients = DISTINCTCOUNT('Dim_Client'[Client_ID])
```

## Credit activity and spending measures

```dax
Avg Max Trade 3m = AVERAGE('tradeline_data'[Max_Trade_3m_Out])
Avg Tradelines 1y = AVERAGE('tradeline_data'[Total_Tradelines_1y_In])
Avg Tradelines 6m = AVERAGE('tradeline_data'[Total_Tradelines_6m_In])
```

### Maximum and total measures
```dax
Max Spend 3m =
MAXX('tradeline_data', 'tradeline_data'[Max_Trade_3m_Out])

Total Max Trade 3m = SUM('tradeline_data'[Max_Trade_3m_Out])
Total Tradelines 1y = SUM('tradeline_data'[Total_Tradelines_1y_In])
Total Tradelines 2y = SUM('tradeline_data'[Total_Tradelines_2y_In])
Total Tradelines 6m = SUM('tradeline_data'[Total_Tradelines_6m_In])
```

### Tradeline Growth 6m vs 1y
```dax
Tradeline Growth 6m vs 1y =
DIVIDE(
    [Avg Tradelines 6m] - [Avg Tradelines 1y],
    [Avg Tradelines 1y],
    0
)
```

## Credit enquiry measures

```dax
Avg Enquiries 1y = AVERAGE('enquiry_data'[Total_Enquiry_1y_In])
Avg Enquiries 6m = AVERAGE('enquiry_data'[Total_Enquiry_6m_In])
Avg Enquiry Score = AVERAGE('enquiry_data'[Enquiry_score])
```

### Enquiry Growth 6m vs 1y
```dax
Enquiry Growth 6m vs 1y =
DIVIDE(
    [Avg Enquiries 6m] - [Avg Enquiries 1y],
    [Avg Enquiries 1y],
    0
)
```

### Total enquiries
```dax
Total Enquiries 1y = SUM('enquiry_data'[Total_Enquiry_1y_In])
Total Enquiries 2y = SUM('enquiry_data'[Total_Enquiry_2y_In])
Total Enquiries 6m = SUM('enquiry_data'[Total_Enquiry_6m_In])
```

## Segmentation and cross-tab measures

```dax
Engaged Clients % = DIVIDE([Engaged Clients Count], [Total Clients], 0)

Engaged Clients Count =
CALCULATE(
    DISTINCTCOUNT('Dim_Client'[Client_ID]),
    'tradeline_data'[Engagement_Segment] = "Engaged Clients",
    CROSSFILTER('tradeline_data'[Client_ID], 'Dim_Client'[Client_ID], BOTH)
)
```

```dax
Enquiries per Tradeline 6m =
DIVIDE([Avg Enquiries 6m], [Avg Tradelines 6m], 0)
```

```dax
High Risk Clients % = DIVIDE([High Risk Clients Count], [Total Clients], 0)

High Risk Clients Count =
CALCULATE(
    DISTINCTCOUNT('Dim_Client'[Client_ID]),
    'tradeline_data'[Credit_Spend_Risk_Segment] = "High Risk",
    CROSSFILTER('tradeline_data'[Client_ID], 'Dim_Client'[Client_ID], BOTH)
)
```

```dax
High Risk Share % =
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT('Dim_Client'[Client_ID]),
        'tradeline_data'[Credit_Spend_Risk_Segment] = "High Risk"
    ),
    [Total Clients],
    0
)
```

## KPI interpretation and governance notes

- **Overall Approval Rate** is a weighted rate: total approvals divided by total applications.
- **Avg Client Approval Rate** is the average of individual client approval rates for clients with `Applied > 0`. It is not the same as the weighted overall rate.
- **Application Rate %** uses applicants divided by distinct clients. Its value depends on the current filter context and on how missing application records are represented.
- **Avg Max Trade 3m** is an average of the supplied maximum trade amount. The currency/unit was not confirmed in the provided materials; avoid adding a currency symbol until verified.
- **Enquiry Score** is a project-defined weighted index, not a bureau score or validated risk score.
- **Credit_Spend_Risk_Segment** and **Engagement_Segment** are descriptive, rule-based categories, not validated credit-risk grades or lender/digital engagement measures.
- A valid credit-utilisation ratio cannot be derived from the supplied maximum trade amount and tradeline count; it requires a balance and a credit limit.
- The data model screenshot shows `Dim_Client` related to the three client tables. Verify relationship direction, filter propagation and unmatched-client behaviour in Power BI Desktop before using cross-table measures.

**Source:** `Dax Measures and KPIs Used(3).docx`, supplied with the project. Formulas above are transcribed from that reference.
