# Frequently Asked Questions (FAQ)

This page answers questions about the Bank Customer Churn Analysis, including the approach, findings, Excel work, and limitations.

The answers are based on the project [README](README.md), the Excel workbook, and the supporting documents.

---

## Understanding the Project

### Q1. "What was the main objective of this project?"

The objective was to answer one business question:

**What customer characteristics are associated with higher churn, and which customer segments should the bank prioritise for retention?**

I analysed 10,000 bank customers and compared churn across:

- Age
- Geography
- Gender
- Number of products held
- Account activity
- Credit score
- Tenure
- Credit card ownership

### Q2. "What does customer churn mean in this analysis?"

Churn refers to customers who left the bank, recorded in the `Exited` column.

**Churn Rate = Churned Customers / Total Customers in the Group**

Overall, 2,037 of the 10,000 customers churned, an overall churn rate of 20.37%.

### Q3. "Where does the data come from?"

The dataset is [Maven Analytics – Bank Customer Churn](https://mavenanalytics.io/data-playground/bank-customer-churn).

- **Records:** 10,000 customers
- **Geography:** France, Germany, and Spain
- **Data:** customer demographics, account information, and churn status

The dataset has no date columns, so it shows which customers left but not when.

See the [Cleaning Log](Cleaning_Log.md) for the documented preparation steps.

---

## Main Findings

### Q4. "What were the most interesting findings?"

| Factor | Finding |
|---|---|
| Age | Customers aged 50–59 have the highest churn rate at 56.04%; customers aged 18–29 have the lowest at 7.56% |
| Geography | Germany: 32.44% · France: 16.15% · Spain: 16.67% |
| Account activity | Inactive: 26.85% · Active: 14.27% |
| Number of products | 1 product: 27.71% · 2 products: 7.58% · 3 products: 82.71% · 4 products: 100.00% |
| Credit score | The 350–449 credit score band has the highest churn rate at 32.97%; other bands range from 19.18% to 21.35% |
| Inactive customers aged 40–59 | 1,769 customers, 47.1% churn rate, about 41% of all churners |

### Q5. "Why did customers with 3–4 products catch your attention?"

This was the most significant discovery, because the relationship between products held and churn was unexpected.

| Products Held | Customers | Churn Rate |
|---|---:|---:|
| 1 | 5,084 | 27.71% |
| 2 | 4,590 | 7.58% |
| 3 | 266 | 82.71% |
| 4 | 60 | 100.00% |

- Customers holding three or four products have a combined churn rate of 85.89%.
- They represent only 3.26% of the dataset but account for 13.75% of all churners.
- Customers holding two products have the lowest churn rate at 7.58%.

Customers holding more products might be expected to have a stronger relationship with the bank. Instead, the data shows much higher churn.

### Q6. "The 3–4 product group is small. Is that result reliable?"

The group is small, so the result should be treated with care. This is a limitation I list in the README.

- 326 customers hold three or four products, and 280 of them left.
- The 3-product group has 266 customers (220 left) and the 4-product group only 60 (all 60 left).
- Both groups show very high churn (82.71% and 100.00%), compared with 20.37% overall, so the result does not depend on one unusual small group.
- This is a descriptive analysis. It identifies a strong association, but it cannot establish why customers leave.

For these reasons, I treat this as a pattern that warrants further investigation, not as a proven conclusion. The 4-product figure in particular should be read with caution.

### Q7. "Does this mean the bank was overselling its products?"

Not necessarily.

The pattern is consistent with overselling, unsuitable product combinations or a problem in the bank's sales and retention practices. This data cannot confirm which. It also raises the question of who sold these products, which could be an early indicator of a problem in a particular area.

The dataset does not contain salesperson, branch, sales channel, transaction history, specific products or combinations, product acquisition dates, or customer feedback. This relationship is an association, not causation, and further investigation would be needed before drawing conclusions about the sales process.

### Q8. "Why is the 1-product group also important?"

Customers with 3–4 products have a much higher churn rate, but the 1-product group accounts for the largest number of customers who left.

| Products Held | Customers Who Churned | Share of All Churners |
|---|---:|---:|
| 1 | 1,409 | 69.17% |
| 2 | 348 | 17.08% |
| 3–4 combined | 280 | 13.75% |

Group size matters as much as the churn rate. Retention efforts should consider both the rates and the number of customers affected.

---

## Other Findings

### Q9. "Why do customers aged 50–59 have the highest churn rate?"

In the dashboard, customers aged 50–59 have the highest churn rate at 56.04%, compared with 7.56% for customers aged 18–29.

The Excel workbook uses slightly different age brackets (for example 48–57, with a churn rate of 55.26%), so the exact figures differ by bracket, but the pattern is the same.

The dataset cannot explain why. My recommendation is to investigate the reasons behind higher churn among customers aged 40–59, particularly those aged 50–59, and to test targeted engagement initiatives.

### Q10. "Why does Germany have a higher churn rate than France and Spain?"

| Country | Customers | Churn Rate |
|---|---:|---:|
| Germany | 2,509 | 32.44% |
| France | 5,014 | 16.15% |
| Spain | 2,477 | 16.67% |

Germany has about twice the churn rate of France and Spain, and accounts for about 40% of all churners (814 of 2,037).

The dataset cannot explain the difference. My recommendation is to investigate potential differences in customer experience, service quality, and market conditions in Germany.

### Q11. "Why do inactive customers churn more?"

| Account Activity | Churn Rate |
|---|---:|
| Inactive members | 26.85% |
| Active members | 14.27% |

Inactivity overlaps with age. Inactive customers aged 40–59 number 1,769 and have a churn rate of 47.1%. They account for about 41% of all churners (833 of 2,037).

My recommendation is to introduce re-engagement campaigns and monitor whether increased account activity is associated with improved retention.

### Q12. "Does credit score have a major relationship with churn?"

Only in one band. The 350–449 credit score band has the highest churn rate at 32.97%, but it contains only 185 customers. The other bands range from 19.18% to 21.35%, close to the overall rate of 20.37%.

### Q13. "What about gender, tenure, and credit card ownership?"

- **Gender:** female customers (4,543) had a churn rate of 25.07%, compared with 16.46% for male customers (5,457). The analysis does not explain why, and gender alone should not be assumed to be the cause.
- **Tenure:** churn rates by year of tenure ranged from 17.22% to 23.00%, with no clear trend.
- **Credit card ownership:** customers without a credit card had a 20.81% churn rate, compared with 20.18% for those with one. These values come from the provided cleaned version of the data, because the column in the messy file could not be verified (see the [Cleaning Log](Cleaning_Log.md)).

---

## Interpreting the Results

### Q14. "Why look at both churn rates and the number of customers?"

They show different things. A churn rate shows how likely a group is to leave, while the number of customers shows how much of the total churn the group represents.

For example, 3–4 product customers have the highest rate (85.89%) but account for 13.75% of churners, whereas one-product customers have a lower rate (27.71%) but account for 69.17% of churners.

### Q15. "Does a higher churn rate mean a group is causing customer churn?"

No. The analysis identifies associations, but it cannot establish why customers leave.

The dataset has no customer feedback or reasons for leaving, so the findings are patterns to investigate, not explanations of customer behaviour.

### Q16. "Can these findings be used to predict which customers will leave?"

Not directly. This project compares churn rates across groups. It does not build a predictive model for individual customers.

---

## Excel Work and Data Preparation

### Q17. "How did you analyse the data in Excel?"

- **Data cleaning and preparation** of the dataset.
- **PivotTables and PivotCharts** to analyse churn across age, geography, product count, account activity, credit score, and tenure.
- **COUNTIF and SUMIF** to independently verify churn calculations.
- **XLOOKUP** to retrieve individual customer records.
- **Data validation** to create a Customer ID dropdown.
- **Slicers** (geography, activity and tenure) and an interactive dashboard.

### Q18. "How did you check that the results were correct?"

I used `COUNTIF` and `SUMIF` to independently verify the churn calculations, and compared the formula-based results against the PivotTable calculations. All checked figures matched.

For example, the churn rate by country was checked with:

```excel
=SUMIF(Table1[Geography],H17,Table1[Exited_numeric])/COUNTIF(Table1[Geography],H17)
```

Figures that are not part of the Excel formula checks, such as the gender, activity and inactive-aged-40–59 figures, were recalculated independently by Claude and are listed in the Data Cross-check.

See the [Data Cross-check](Data_Crosscheck.md) for the details.

### Q19. "What data cleaning did you do?"

I cleaned the messy file myself, then compared my result with the messy file and with the cleaned version provided with the project. The main steps were:

- Removed 3 duplicate records and combined the two worksheets.
- Standardised inconsistent Geography values.
- Converted Balance values from text to numbers, and Age to whole numbers.
- Removed Surname and EstimatedSalary.
- Gave `Exited` readable Yes/No labels, with a numerical copy kept for calculations.
- Added helper columns (`Count`, credit score and age brackets).

My cleaned data matched the provided cleaned version 1:1, with two exceptions I could not verify myself:

- **Three missing ages:** these were blank in the messy file, so I used the ages from the provided version.
- **`HasCrCard`:** in the messy file this column is identical to `IsActiveMember`, so I used the values from the provided version. It is not used in the dashboard or the main findings.

The values of CreditScore, Gender, Tenure, Balance, NumOfProducts, IsActiveMember and Exited matched the original file exactly. See the [Cleaning Log](Cleaning_Log.md) for each step and the reasons.

### Q20. "Why were Surname and EstimatedSalary removed?"

- **Surname:**
  - It was not needed for the churn analysis.
  - `CustomerId` already identifies each customer uniquely, and is complete.
  - Surname contained 3 blank values, and 92 surnames had encoding errors (a `?` in place of accented letters).
  - Removing it also avoids publishing unnecessary personal information in a public repository.
- **EstimatedSalary:** it was not used in the analysis, it was stored as text, and 3 customers had the placeholder value `-€999999` instead of a real salary. A later check of the original column showed no relationship with churn (about 20% churn in every salary group), so removing it did not lose any useful information.

### Q21. "Why is there both an Excel dashboard and an HTML dashboard?"

The Excel dashboard is the original, with KPI cards, churn analysis charts, and geography, activity and tenure slicers.

The HTML and JavaScript version recreates it as an interactive web version, with the same analysis and corresponding filters.

### Q22. "Did you use AI in this project?"

Yes. After completing the Excel analysis and dashboard, I used Claude (Anthropic's AI assistant) to review the workbook, check calculations, and suggest improvements. I evaluated the suggestions and decided which changes to implement.

- **My contributions:** data cleaning and preparation, PivotTables and exploratory analysis, formula-based validation, the Excel dashboard, and the interpretation of findings and recommendations.
- **AI contributions:** recalculating figures independently, suggesting chart and KPI improvements, identifying small sample sizes as a limitation, and assisting with the HTML dashboard and its filter behaviour.
- **Verification:** every figure on the HTML dashboard was compared against the Excel PivotTables and formula-based cross-checks. I did not accept figures that I could not trace back to the original dataset and Excel analysis.

---

## Limitations and Next Steps

### Q23. "What are the limitations of this analysis?"

- **Small customer segments:** the three-product group contains 266 customers, and the four-product group only 60.
- **Correlation vs. causation:** the analysis identifies associations but cannot establish why customers leave.
- **Limited sales information:** no salesperson, branch, sales channel, or transaction history is available.
- **Limited product information:** the dataset shows the number of products held, not the specific products or combinations.
- **No customer feedback:** the dataset does not explain customers' reasons for leaving.
- **No time dimension:** there are no dates, so changes in churn over time cannot be examined.
- **One dataset:** the findings describe this dataset and may not apply to other banks or markets.
- **Descriptive analysis:** the project identifies differences between customer segments but does not establish independent causal relationships.
- **Data provenance:** three missing ages and the `HasCrCard` column could not be verified against the messy file, and were taken from the provided cleaned version. They do not affect the main findings.

### Q24. "What recommendations came from the analysis?"

1. **Customers aged 40–59:** investigate the reasons behind higher churn and test targeted engagement initiatives, particularly for customers aged 50–59.
2. **Inactive customers:** introduce re-engagement campaigns and monitor whether increased account activity is associated with improved retention.
3. **Geographic differences:** investigate potential differences in customer experience, service quality, and market conditions in Germany.
4. **Multi-product customers:** investigate product combinations, acquisition practices, sales channels, and customer feedback to understand the unusually high churn among customers holding three or more products.
5. **Retention initiatives:** test proposed strategies through a pilot programme with an untouched comparison group before wider implementation.

See [Recommendations](Recommendations.md) for additional recommendations, survey ideas, and data requirements.

### Q25. "What is the biggest takeaway from this project?"

Churn in this dataset is concentrated in specific groups rather than spread evenly across customers.

The highest rates were among customers aged 50–59 (56.04%), inactive customers aged 40–59 (47.1%), customers in Germany (32.44%) and inactive members overall (26.85%), compared with 20.37% overall. Customers holding three or four products churned at a combined rate of 85.89%.

The analysis shows association, not cause. The next steps are to collect sales and customer feedback data and to pilot a retention offer against a comparison group.

---

## Related Documents

| File | Description |
|---|---|
| [README](README.md) | Full project overview and analysis |
| [Summary](Summary.md) | Overview of the analysis and main findings |
| [Cleaning Log](Cleaning_Log.md) | Data cleaning and preparation steps |
| [Data Cross-check](Data_Crosscheck.md) | Formula-based validation of PivotTable results |
| [Recommendations](Recommendations.md) | Detailed recommendations, survey ideas, and additional data requirements |
