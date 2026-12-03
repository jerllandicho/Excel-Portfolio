
# Bank Customer Churn Analysis (Excel)

An end-to-end Excel data analytics project analysing 10,000 bank customers to identify churn patterns, understand customer behaviour, and develop data-driven retention recommendations.

The project includes data cleaning, exploratory data analysis using PivotTables, formula-based validation, and an interactive Excel dashboard. An additional HTML version of the dashboard is also available for online viewing.

**Key Result:** 2,037 out of 10,000 customers (20.37%) have left the bank.

**Read the Summary:** [Click here](Summary.md) 

## Dashboard
<img width="1077" height="969" alt="image" src="https://github.com/user-attachments/assets/e11da62c-d3e4-4be6-9fbc-9ddc25d12159" />

*(Rebuilt in HTML from the Excel analysis, with the same filters.)*

**Explore the Project:** [View Interactive Dashboard](https://jerllandicho.github.io/Excel-Portfolio/Bank-Churn/)

---
## Business Question and Context

**Main Question:** What drives customer churn, and which customers should the bank focus on retaining?

### Business Context

- 2,037 of 10,000 customers (20.37%) in the dataset have left the bank.
- Customer churn can result in lost revenue and increased customer acquisition costs.
- Understanding which customer segments have higher churn rates can help the bank develop more targeted retention strategies.

The analysis examines churn patterns across age, geography, number of products, account activity, credit score, and other customer characteristics to identify where churn is concentrated.

## Key Findings

The analysis identified several customer segments with noticeably different churn rates.

| Factor | Finding |
|---|---|
| Number of products | 1 product: 27.71% · 2 products: 7.58% · 3 products: 82.71% · 4 products: 100.00% |
| Age | Highest churn among customers aged 50–59 (56.04%); lowest among customers aged 18–29 (7.56%) |
| Geography | Germany: 32.44% · France: 16.15% · Spain: 16.67% |
| Account activity | Inactive members: 26.85% · Active members: 14.27% |
| Credit score | Highest churn in the 350–449 credit score band (32.97%); other bands range from 19.18% to 21.35% |

**Notable observations:**

- Customers aged 50–59 have a considerably higher churn rate than younger customers.
- German customers leave at approximately twice the rate of customers in France and Spain.
- Inactive members have a higher churn rate than active members.
- Customers holding 3–4 products have particularly high churn rates, which warrants further investigation.

## Additional Business Observation: Is Multi-Product Adoption Associated with Higher Churn?

This was a separate question that emerged during the analysis, rather than the original focus of the project.

> Are customers being encouraged to take on more banking products than they actually need? Could this be an indication of a potential issue in the sales process?

The number of products held showed an unexpected relationship with customer churn.

| Products Held | Customers | Churn Rate |
|---|---:|---:|
| 1 | 5,084 | 27.71% |
| 2 | 4,590 | 7.58% |
| 3 | 266 | 82.71% |
| 4 | 60 | 100.00% |

### What Stood Out

- Customers holding 3–4 products have a combined churn rate of 85.89%.
- These customers represent only 3.26% of the dataset but account for 13.75% of all churners.
- Customers holding two products have the lowest churn rate at 7.58%.

This pattern raises a question about whether multi-product sales practices are contributing to customer dissatisfaction.

However, the data shows an association, not a cause. It does not identify who sold the products, which products customers held, or why they eventually left.

Further investigation would be needed before drawing conclusions about the sales process.

## Dataset

- **Total records:** 10,000 customers
- **Geographical coverage:** France, Germany, and Spain
- **Data type:** Customer demographics, account information, and churn status

### Relevant Columns

- `CustomerId`
- `CreditScore`
- `Geography`
- `Gender`
- `Age`
- `Tenure`
- `Balance`
- `NumOfProducts`
- `HasCrCard`
- `IsActiveMember`
- `Exited`

`Surname` and `EstimatedSalary` were removed during data preparation.

See the [Cleaning Log](excel/Cleaning_Log.md) for the documented cleaning steps.

**Dataset Source:** [Maven Analytics](https://mavenanalytics.io/data-playground/bank-customer-churn)

## Analysis Process

The project followed these steps:

### Data Cleaning and Preparation

- Reviewed the dataset and its columns.
- Removed unnecessary columns (`Surname` and `EstimatedSalary`).
- Prepared the data for analysis in Excel.

See: [Cleaning Log](Bank-Churn/Cleaning_Log.md)

### Exploratory Data Analysis (EDA)

- Created PivotTables to analyse customer churn across different variables.
- Examined churn rates by age, geography, number of products, account activity, credit score, and tenure.
- Compared customer segments to identify patterns and areas requiring further investigation.

**Churn Rate Calculation:**

Churn rate = Churned customers ÷ Total customers in the group

### Data Validation and Cross-checking

- Verified PivotTable results using COUNTIF and SUMIF.
- Used XLOOKUP for individual customer record lookup.
- Added a data-validation dropdown for Customer ID selection.
- Compared formula results against PivotTable calculations.

All checked figures matched.

See: [Data Cross-check](Bank-Churn/Data_Crosscheck.md)

### Excel Dashboard Development

<img width="1046" height="899" alt="image" src="https://github.com/user-attachments/assets/58250777-9209-44d1-ae16-38273fdcd059" />

Created an interactive dashboard featuring:

- Overall KPI cards
- Customer churn analysis charts
- Geography, activity, and tenure slicers
- Dynamic charts that respond to slicer selections

### HTML Dashboard

Recreated the Excel dashboard as an interactive web version using HTML and JavaScript.

The web version uses the same analysis and provides matching filters for exploring customer segments.

To access, go to the first part of this documentation then go to "Explore the Project".

## Data Cross-check

To improve the reliability of the analysis, PivotTable results were independently checked using Excel formulas.

### Customer Lookup (XLOOKUP)

Created a customer lookup using XLOOKUP and a data-validation dropdown containing every Customer ID.

The formula retrieves the selected customer's information from the dataset.

```excel
=XLOOKUP(J7,Table1[CustomerId],CHOOSE({1,2,3,4,5,6,7,8,9},Table1[CreditScore],Table1[Geography],Table1[Gender],Table1[Age],Table1[Tenure],Table1[Balance],Table1[NumOfProducts],Table1[IsActiveMember],Table1[Exited]))
```

### Churn Rate Calculation (COUNTIF and SUMIF)

Used SUMIF to calculate churned customers within each group and COUNTIF to calculate the total number of customers in that group.

```excel
=SUMIF(Table1[Geography],H17,Table1[Exited_numeric])/COUNTIF(Table1[Geography],H17)
```

The formula was used to independently verify the churn rates generated by the PivotTables.

**Validation Result:** All checked figures matched the PivotTable results.

Full documentation: [Data Cross-check](Bank-Churn/Data_Crosscheck.md)

![Data Crosscheck](images/data-crosscheck.png)

## Business Recommendations

Based on the findings, the following actions could be considered:

### Prioritise Customers Aged 40–59

- Investigate the reasons behind higher churn among older customers.
- Develop targeted engagement and retention initiatives.
- Test whether personalised services or relevant offers improve retention.

### Re-engage Inactive Customers

- Identify customers who have become less active.
- Introduce targeted re-engagement campaigns.
- Monitor whether increased account activity is associated with improved retention.

### Investigate Geographic Differences

- Examine why German customers have a churn rate of 32.44%, compared with approximately 16% in France and Spain.
- Investigate possible differences in customer experience, service quality, and market conditions.

### Review Multi-Product Customer Churn

Customers holding three or more products have an unusually high churn rate. Further investigation is recommended.

Suggested actions:

- Collect salesperson, branch, and sales channel information, including when each product was sold.
- Review the sales process for customers who acquired three or more products, including whether products were bundled or incentivised.
- Interview or survey customers who left after acquiring multiple products.
- Monitor the churn rate of customers holding three or more products monthly as an early-warning indicator.

### Validate Retention Strategies

Before implementing retention initiatives across the entire customer base, test proposed offers through a pilot programme with an untouched comparison group.

This would help determine whether the interventions actually improve customer retention.

For the full recommendations, survey ideas, and additional data requirements, see [Recommendations](Bank-Churn/Recommendations.md).

## Limitations

Several limitations should be considered when interpreting the findings:

- **Small customer segments:** The 3-product group contains 266 customers, while the 4-product group contains only 60. Their high churn rates should be interpreted with caution.
- **Correlation vs. causation:** The analysis identifies relationships between customer characteristics and churn but cannot establish what caused customers to leave.
- **Limited sales information:** The dataset does not contain salesperson, branch, sales channel, or transaction history.
- **Limited product information:** The dataset only provides the number of products held, not the specific products or their individual characteristics.
- **No customer feedback:** There is no direct information about why customers decided to leave.

Additional data and investigation would be needed to validate the hypotheses and recommendations.

For anticipated reviewer questions and further explanations, see the [FAQ](Bank-Churn/FAQ.md).

## Skills Demonstrated

### Excel

- Data cleaning and preparation
- PivotTables and PivotCharts
- Excel formulas: COUNTIF, SUMIF, XLOOKUP
- Data validation and dropdown lists
- Interactive dashboards and slicers
- KPI development and reporting

### Data Analytics

- Exploratory Data Analysis (EDA)
- Customer segmentation
- Churn rate analysis
- Data validation and accuracy checks
- Business insights and recommendations
- Analytical interpretation and limitations

### Additional Tools

- HTML and JavaScript for interactive dashboard development
- Claude for AI-assisted review and improvements

## AI-Assisted Review and Improvements

After completing the Excel analysis and dashboard, I used Claude (Anthropic's AI assistant) to review the workbook and dashboard screenshots, independently check calculations, and suggest improvements.

I evaluated each suggestion, tested it against the data, and decided which changes to implement.

### What I Built Myself

- Data cleaning and preparation
- PivotTables and exploratory analysis
- Formula-based cross-checking
- Excel dashboard and visualisations
- Interpretation of findings and business recommendations

### AI Contributions

| Area | AI Contribution | My Decision |
|---|---|---|
| Audit | Independently recalculated figures and reviewed the PivotTables and dashboard | Retained the results after verification |
| KPI cards | Suggested making KPI cards static to represent overall figures | Applied |
| Charts | Suggested replacing the tenure chart with an age chart and identified overlapping labels | Applied and corrected the labels |
| Chart titles and labels | Suggested clearer titles and removing overlapping data labels | Applied selectively |
| Small groups | Highlighted the small sample sizes of the 3- and 4-product groups | Added to Limitations |
| HTML dashboard | Helped rebuild the Excel dashboard as an interactive web version | Reviewed figures against Excel results |
| Filter behaviour | Suggested filter interactions using replacement on click and combination with Ctrl/Cmd + click | Requested and applied |
| Count and rate view | Added customer counts and churned customer counts beneath each chart | Requested and applied |
| Formatting | Standardised percentage formatting to two decimal places | Requested and applied |

### How I Verified the AI's Work

Every figure displayed on the HTML dashboard was compared against the Excel PivotTables and formula-based cross-checks.

I did not accept any figure that I could not trace back to the original dataset and Excel analysis.

### What I Learned

AI can be useful for auditing calculations, identifying presentation issues, and accelerating development.

However, the responsibility for analytical decisions, interpreting results, validating outputs, and making recommendations remains with the analyst.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, analysis, formulas, PivotTables, and dashboard development |
| HTML | Web dashboard structure |
| JavaScript | Interactive dashboard functionality |
| Claude | AI-assisted review, auditing, and development improvements |

### Main Project Files

- [Cleaning Log](Cleaning_Log.md) – Documents the data cleaning and preparation steps.
- [Data Cross-check](Data_Crosscheck.md) – Contains the formula-based validation of PivotTable results.
- [FAQ](FAQ.md) – Answers anticipated questions about the analysis, calculations, and limitations.
- [Recommendations](Recommendations.md) – Provides detailed business recommendations, survey ideas, and additional data requirements.

---

## Conclusion

This project demonstrates how Excel can be used to transform raw customer data into meaningful business insights.

The analysis identified customer segments with significantly higher churn rates, particularly customers aged 50–59, inactive members, German customers, and customers holding three or more products.

Beyond identifying churn patterns, the project demonstrates the importance of validating calculations, questioning unexpected results, recognising analytical limitations, and translating findings into actionable business recommendations.

The findings provide a starting point for targeted customer retention strategies, while highlighting areas where additional data and investigation are needed before making business decisions.
