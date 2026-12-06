# Bank Customer Churn Analysis (Excel)

An end-to-end data analytics project analysing 10,000 bank customers to identify churn patterns, understand customer behaviour, and develop data-driven retention recommendations.

The project includes data cleaning, exploratory data analysis (EDA), PivotTables, formula-based validation, and interactive dashboard development using Excel. An additional HTML and JavaScript version of the dashboard is also available.

**Overall Churn Rate: 20.37% (2,037 out of 10,000 customers)**

### Where to Start

| If you want... | Open |
|---|---|
| A 1-minute overview | [Summary](Summary.md) |
| The full analysis | This README (keep scrolling) |
| What the bank should do | [Recommendations](Recommendations.md) |
| How the data was prepared and checked | [Cleaning Log](Cleaning_Log.md) and [Data Cross-check](Data_Crosscheck.md) |
| Answers to likely questions | [FAQ](FAQ.md) |

## Dashboard

### [Interactive HTML Dashboard](https://jerllandicho.github.io/Excel-Portfolio/Bank-Churn/)

<img width="1077" height="969" alt="Interactive Bank Customer Churn Dashboard" src="https://github.com/user-attachments/assets/e11da62c-d3e4-4be6-9fbc-9ddc25d12159" />

### Excel Dashboard

<img width="1046" height="899" alt="Excel Bank Customer Churn Dashboard" src="https://github.com/user-attachments/assets/58250777-9209-44d1-ae16-38273fdcd059" />

The dashboards provide KPI cards, churn analysis charts, and interactive filters for exploring customer segments.

---

## Business Question

**What customer characteristics are associated with higher churn, and which customer segments should the bank prioritise for retention?**

The analysis examines customer churn across age, geography, number of products held, account activity, credit score, and tenure.

## Key Findings

| Factor | Finding |
|---|---|
| Age | Customers aged 50–59 have the highest churn rate at 56.04%; customers aged 18–29 have the lowest at 7.56% |
| Geography | Germany: 32.44% · France: 16.15% · Spain: 16.67% |
| Account activity | Inactive: 26.85% · Active: 14.27% |
| Number of products | 1 product: 27.71% · 2 products: 7.58% · 3 products: 82.71% · 4 products: 100.00% |
| Credit score | The 350–449 credit score band has the highest churn rate at 32.97%; other bands range from 19.18% to 21.35% |
| Inactive customers aged 40–59 | 1,769 customers, 47.1% churn, about 41% of all churners |

### Most Significant Discovery: Multi-Product Customer Churn

An unexpected relationship emerged between the number of products held and customer churn.

| Products Held | Customers | Churn Rate |
|---|---:|---:|
| 1 | 5,084 | 27.71% |
| 2 | 4,590 | 7.58% |
| 3 | 266 | 82.71% |
| 4 | 60 | 100.00% |

**What stood out:**

- Customers holding three or four products have a combined churn rate of 85.89%.
- They represent only 3.26% of the dataset but account for 13.75% of all churners.
- Customers holding two products have the lowest churn rate at 7.58%.

This raises a potential business question: could certain multi-product acquisition practices be associated with customer dissatisfaction?

The dataset does not contain salesperson, sales channel, specific product combinations, or customer feedback. Therefore, this relationship indicates an association, not causation. Further investigation would be necessary before drawing conclusions about the sales process.

---

## Dataset

- **Records:** 10,000 customers
- **Geography:** France, Germany, and Spain
- **Data:** Customer demographics, account information, and churn status

Relevant columns include `CustomerId`, `CreditScore`, `Geography`, `Gender`, `Age`, `Tenure`, `Balance`, `NumOfProducts`, `HasCrCard`, `IsActiveMember`, and `Exited`.

`Surname` and `EstimatedSalary` were removed during data preparation.

**Source:** [Maven Analytics – Bank Customer Churn](https://mavenanalytics.io/data-playground/bank-customer-churn)

See the [Cleaning Log](Cleaning_Log.md) for the documented preparation steps.

---

## Analysis Process

### 1. Data Cleaning and Preparation
- Reviewed the messy dataset (two worksheets) and its columns.
- Removed 3 duplicate records and combined the two worksheets into one.
- Standardised inconsistent Geography values (France appeared as `France`, `French` and `FRA`) and converted Balance from text to numbers.
- Removed unnecessary columns (`Surname` and `EstimatedSalary`).
- Added `Exited_numeric`, `Count`, and credit score and age bracket columns to support the PivotTables.
- Compared my cleaned data with the messy file and the cleaned version provided with the project. They matched 1:1, except for three missing ages and the `HasCrCard` column, which I could not verify and took from the provided version (see the [Cleaning Log](Cleaning_Log.md)).

### 2. Exploratory Data Analysis
- Created PivotTables and PivotCharts.
- Analysed churn across age, geography, product count, account activity, credit score, and tenure.
- Compared customer segments to identify notable patterns.

**Churn Rate = Churned Customers / Total Customers in the Group**

### 3. Data Validation
- Used `COUNTIF` and `SUMIF` to independently verify churn calculations.
- Used `XLOOKUP` for individual customer record retrieval.
- Created a Customer ID dropdown using data validation.
- Compared formula-based results against PivotTable calculations.

**Validation Result:** All checked figures matched.

See: [Data Cross-check](Data_Crosscheck.md)

### 4. Dashboard Development

**Excel:**
- KPI cards and churn analysis charts.
- Geography, activity, and tenure slicers.
- Dynamic charts responding to slicer selections.

**HTML and JavaScript:**
- Recreated the Excel dashboard as an interactive web version.
- Maintained the same analysis and corresponding filters.

---

## Business Recommendations

Based on the observed patterns, the following actions could be considered:

1. **Customers aged 40–59:** Investigate the reasons behind higher churn and test targeted engagement initiatives, particularly for customers aged 50–59.

2. **Inactive customers:** Introduce re-engagement campaigns and monitor whether increased account activity is associated with improved retention.

3. **Geographic differences:** Investigate potential differences in customer experience, service quality, and market conditions in Germany.

4. **Multi-product customers:** Investigate product combinations, acquisition practices, sales channels, and customer feedback to understand the unusually high churn among customers holding three or more products.

5. **Retention initiatives:** Test proposed strategies through a pilot programme with an untouched comparison group before wider implementation.

See [Recommendations](Recommendations.md) for additional recommendations, survey ideas, and data requirements.

---

## Limitations

The findings should be interpreted with the following limitations in mind:

- **Small customer segments:** The three-product group contains 266 customers, while the four-product group contains only 60. Their high churn rates warrant further investigation.
- **Correlation vs. causation:** The analysis identifies associations but cannot establish why customers leave.
- **Limited sales information:** No salesperson, branch, sales channel, or transaction history is available.
- **Limited product information:** The dataset identifies the number of products held, not the specific products or combinations.
- **No customer feedback:** The dataset does not explain customers' reasons for leaving.
- **Descriptive analysis:** The project identifies differences between customer segments but does not establish independent causal relationships.
- **Data provenance:** Three missing ages and the `HasCrCard` column could not be verified against the messy file. They were taken from the provided cleaned version. They do not affect the main findings (see the [Cleaning Log](Cleaning_Log.md)).

Additional information and investigation would be needed to validate the hypotheses and recommendations.

See the [FAQ](FAQ.md) for anticipated reviewer questions and further explanations.

---

## Skills and Tools Demonstrated

| Category | Skills and Technologies |
|---|---|
| Excel | Data cleaning, PivotTables, PivotCharts, COUNTIF, SUMIF, XLOOKUP, data validation, slicers, and interactive dashboards |
| Data Analytics | EDA, customer segmentation, churn analysis, data validation, analytical interpretation, and business recommendations |
| Web Dashboard | HTML/JavaScript version of the dashboard, built with Claude and verified by me against the Excel results |
| AI-Assisted Work | Claude for analytical review, calculation auditing, and development improvements |

---

## AI-Assisted Review

After completing the Excel analysis and dashboard, I used Claude (Anthropic's AI assistant) to review the workbook, check calculations, and suggest improvements.

I evaluated the suggestions and decided which changes to implement.

### My Contributions
- Data cleaning and preparation.
- PivotTables and exploratory analysis.
- Formula-based validation.
- Excel dashboard and visualisations.
- Interpretation of findings and business recommendations.

### AI Contributions
- Independently recalculating figures and reviewing analytical outputs.
- Suggesting KPI and chart presentation improvements.
- Identifying small sample sizes as an important limitation.
- Building the HTML and JavaScript version of the dashboard from my Excel design, including the filter behaviour. I reviewed it and checked every number against my Excel results.
- Suggesting improvements to chart labels, counts, and percentage formatting.
- Comparing my cleaned dataset against the messy file and the provided cleaned version.

### Verification

Every figure displayed on the HTML dashboard was compared against the Excel PivotTables and formula-based cross-checks.

I did not accept figures that I could not trace back to the original dataset and Excel analysis.

**Key Learning:** AI can accelerate analytical review and development, but responsibility for validating results, interpreting findings, and making business decisions remains with the analyst.

---

## Supporting Project Documentation

| File | Description |
|---|---|
| [Summary](Summary.md) | Overview of the analysis and main findings |
| [Cleaning Log](Cleaning_Log.md) | Data cleaning and preparation steps |
| [Data Cross-check](Data_Crosscheck.md) | Formula-based validation of PivotTable results |
| [Recommendations](Recommendations.md) | Detailed recommendations, survey ideas, and additional data requirements |
| [FAQ](FAQ.md) | Answers to anticipated questions about the analysis and its limitations |

---

## Conclusion

Churn in this dataset is concentrated in specific groups rather than spread evenly across customers. The highest rates were among customers aged 50–59 (56.04%), inactive customers aged 40–59 (47.1%), customers in Germany (32.44%) and inactive members overall (26.85%), compared with 20.37% overall.

The number of products held also showed a strong relationship with churn. Customers with two products were the most loyal (7.58%), while customers with three or four products churned at a combined rate of 85.89%. This group is small (3.26% of customers), but the pattern is consistent with overselling, unsuitable product combinations or a problem in the bank's sales and retention practices. This data cannot confirm which.

Group size matters as much as the rate: one-product customers made up 69.17% of all churners, and inactive customers aged 40–59 made up about 41%. Retention efforts should consider both churn rates and the number of customers affected.

The analysis shows association, not cause. These findings show where to focus retention efforts first and where to investigate further. The next steps are to collect sales and customer feedback data and to pilot a retention offer against a comparison group (see [Recommendations](Recommendations.md)).
