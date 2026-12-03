# Frequently Asked Questions (FAQ)

This page answers questions about the Bank Customer Churn Analysis, including the approach, findings, Excel work, and limitations.

The answers are based on the analysis and calculations documented in the project README, Excel workbook, and supporting files.

---

## A. Understanding the Project

### Q1. "What was the main objective of this project?"

The main objective was to understand which customer groups have higher churn rates and identify areas where the bank could focus its retention efforts.

I analysed 10,000 bank customers and compared churn rates across different characteristics, including:

- Age
- Geography
- Gender
- Number of products
- Account activity
- Credit score
- Tenure
- Credit card ownership

The goal was to identify patterns in the data and turn those findings into practical recommendations.

### Q2. "What does customer churn mean in this analysis?"

Customer churn refers to customers who have left the bank.

In the dataset, this is represented by the `Exited` column:

- `1` means the customer left.
- `0` means the customer remained.

Out of 10,000 customers, 2,037 had left the bank.

This gives an overall churn rate of 20.37%.

### Q3. "Where did the dataset come from?"

The dataset source is listed in the Dataset section of the main [README](Bank-Churn/README.md).

The analysis uses 10,000 customer records across three countries:

- France
- Germany
- Spain

The dataset contains customer information such as age, geography, credit score, account balance, number of products, and account activity.

The source and licence should be checked before redistributing the dataset.

---

## B. Main Findings

### Q4. "What were the most interesting findings?"

The analysis revealed several differences in churn rates across customer groups.

Some of the main findings were:

| Factor | Finding |
|---|---|
| Number of products | Customers with 3 products had an 82.71% churn rate, while those with 4 products had a 100% churn rate. |
| Age | Customers aged 50–59 had the highest churn rate at 56.04%. |
| Geography | Germany had a 32.44% churn rate, compared with 16.15% in France and 16.67% in Spain. |
| Account activity | Inactive members had a 26.85% churn rate, compared with 14.27% for active members. |
| Credit score | The 350–449 credit score group had the highest churn rate at 32.97%. |

These findings helped identify customer groups that may deserve closer attention when planning retention efforts.

### Q5. "Why did customers with 3–4 products catch your attention?"

This was one of the most unusual patterns in the analysis.

| Products Held | Customers | Churn Rate |
|---|---:|---:|
| 1 | 5,084 | 27.71% |
| 2 | 4,590 | 7.58% |
| 3 | 266 | 82.71% |
| 4 | 60 | 100.00% |

Customers with 3–4 products had a combined churn rate of 85.89%.

Although they represent only 3.26% of all customers, they account for 13.75% of all churners.

This stood out because customers holding more products might be expected to have a stronger relationship with the bank.

Instead, the data shows a much higher churn rate among customers with 3–4 products.

### Q6. "Does this mean the bank was overselling its products?"

Not necessarily.

The unusually high churn rate among customers with 3–4 products raised the question of whether the bank's sales approach could be contributing to customer departures.

However, the dataset does not contain:

- Salesperson information.
- Branch or sales channel information.
- Specific product names.
- Dates when products were acquired.
- Reasons why customers left.

Because of this, I cannot determine whether overselling was actually happening.

It is simply an observation that deserves further investigation.

### Q7. "Why is the 1-product group also important?"

Although customers with 3–4 products have much higher churn rates, the 1-product group accounts for the largest number of customers who left.

| Products Held | Customers Who Churned | Share of All Churners |
|---|---:|---:|
| 1 | 1,409 | 69.17% |
| 2 | 348 | 17.08% |
| 3–4 combined | 280 | 13.75% |

This shows why looking at churn rates alone is not enough.

The 3–4 product group has a much higher churn rate, but the 1-product group accounts for most of the customers lost.

Both groups deserve attention, although for different reasons.

---

## C. Understanding the Other Findings

### Q8. "Why do customers aged 50–59 have the highest churn rate?"

Customers aged 50–59 have the highest churn rate in the HTML dashboard, at 56.04%.

This was one of the more noticeable findings because the churn rate is considerably higher than that of younger customer groups.

However, the dataset does not explain why these customers are more likely to leave.

It would be worth investigating whether their product preferences, account balances, or overall banking experience differ from those of other age groups.

For now, the finding simply identifies an age group that deserves closer attention.

### Q9. "Why does Germany have a higher churn rate than France and Spain?"

The geographical comparison showed a noticeable difference in churn rates.

| Country | Churn Rate |
|---|---:|
| Germany | 32.44% |
| France | 16.15% |
| Spain | 16.67% |

Germany has approximately twice the churn rate of France and Spain.

This raises questions about what might be different about the German customer group.

Possible areas to investigate include customer preferences, product combinations, service experience, and banking conditions.

However, the dataset does not provide enough information to explain the difference.

### Q10. "Why do inactive customers churn more?"

The analysis showed that inactive customers have a higher churn rate than active customers.

| Account Activity | Churn Rate |
|---|---:|
| Inactive members | 26.85% |
| Active members | 14.27% |

This suggests that customers who are no longer actively using their accounts may be more likely to leave.

One interesting observation is the overlap between inactivity and age.

Inactive customers aged 40–59 represent 1,769 customers and have a churn rate of 47.1%.

They also account for approximately 41% of all churners.

This makes them a potentially important group to consider when developing customer retention strategies.

### Q11. "Does credit score have a major relationship with churn?"

The credit score comparison showed that the 350–449 group had the highest churn rate at 32.97%.

However, this group contains only 185 customers.

The other credit score groups have much closer churn rates, ranging from 19.18% to 21.35%.

Based on these findings, credit score did not stand out as much as factors such as age, geography, number of products, and account activity.

### Q12. "What about gender, tenure, and credit card ownership?"

These were also included in the analysis.

The gender comparison showed:

- Female customers: 25.07% churn rate.
- Male customers: 16.46% churn rate.

Female customers had a higher observed churn rate in this dataset.

Tenure and credit card ownership did not show particularly noticeable differences in churn.

These findings were considered alongside the other customer characteristics when deciding which results to highlight.

However, the analysis does not explain why these differences exist.

---

## D. Interpreting the Results

### Q13. "Why did you use churn rates instead of just customer counts?"

Customer counts and churn rates provide different information.

Customer counts show how many customers belong to a particular group.

Churn rates show what percentage of that group left the bank.

For example:

- Customers with 3 products have an 82.71% churn rate.
- Customers with 1 product have a 27.71% churn rate.

Looking only at customer counts would not show how differently these groups behave.

Using both measurements provides a clearer picture of where churn is concentrated and how many customers are affected.

### Q14. "Does a higher churn rate mean that a particular group is causing customer churn?"

No.

A higher churn rate only shows that a larger proportion of customers in that group left the bank.

It does not establish that the characteristic itself caused customers to leave.

For example, Germany has a higher churn rate than France and Spain, but the dataset does not explain why.

Other customer characteristics or circumstances may be involved.

The findings should therefore be treated as patterns worth investigating rather than explanations of customer behaviour.

### Q15. "Can these findings be used to predict which customers will leave?"

Not directly.

This project focuses on analysing existing customer data and comparing churn rates across different groups.

It does not build a predictive model that estimates the likelihood of an individual customer leaving.

The findings can help identify groups with higher observed churn rates, but they cannot determine with certainty which individual customers will leave in the future.

A predictive model would be a possible direction for a future project.

---

## E. Excel Work and Validation

### Q16. "How did you analyse the data in Excel?"

I used several Excel features to organise the data, calculate churn rates, and compare customer groups.

The main tools and features used were:

- **PivotTables:** To summarise customer data and compare churn rates across different groups.
- **COUNTIF and SUMIF:** To independently check customer counts and churn calculations.
- **XLOOKUP:** To retrieve individual customer information.
- **Data validation:** To create a dropdown containing Customer IDs for the customer lookup.
- **Slicers:** To filter the dashboard by activity, geography, and tenure.
- **Charts:** To make the findings easier to understand and compare.

The Excel workbook contains the cleaned data, PivotTables, formula cross-checks, and dashboard.

### Q17. "How did you check whether the PivotTable results were correct?"

I used Excel formulas to check the figures produced by the PivotTables.

For example, I used COUNTIF and SUMIF to independently calculate customer counts and churn rates.

The churn rate was calculated using:

```excel
=SUMIF(Table1[Geography],H17,Table1[Exited_numeric])/COUNTIF(Table1[Geography],H17)
```

### Q18. "Where does the data come from? Is it real?"

- The dataset is a public dataset used for learning and portfolio work.
- It may be synthetic or simplified, so the findings describe this dataset and should not be treated as claims about a specific real bank.
- The dataset does not contain dates, so it shows which customers had left but not when they left.
- Churn is identified using the `Exited` column.

### Q19. "Why did you remove the Surname column?"

- Surname was not needed for the churn analysis.
- `CustomerId` already identifies each customer uniquely.
- Removing Surname also avoided including unnecessary personal information in the public GitHub repository.
- The column contained three blank values, which did not need to be filled in because the column was removed.

### Q20. "What would you do next?"

Based on the findings, I would:

- Investigate why customers with 3–4 products have such high churn rates.
- Look into why inactive customers aged 40–59 have a higher churn rate.
- Understand why Germany has a higher churn rate than France and Spain.
- Explore ways to retain the large number of customers holding only one product.
- Collect customer feedback to better understand why people leave.

More details are available in [Recommendations](Recommendations.md).

### Q21. "What are the limitations of this analysis?"

- The analysis shows patterns and relationships in the data, but it does not prove what causes customers to leave.
- The dataset does not contain dates, so changes in churn over time cannot be examined.
- The 3-product group (266 customers) and 4-product group (60 customers) are relatively small compared with the other groups.
- The dataset does not include salesperson information, specific product types, or reasons for leaving.
- The findings are based on one dataset and do not include comparisons with other banks.

### Q22. "Why are some columns missing from the cleaned dataset?"

- `Surname` was removed because it was not needed for the analysis and `CustomerId` already identifies each customer.
- `EstimatedSalary` was removed because it was not used in the analysis and contained placeholder values.
- The remaining columns were kept because they were relevant to the churn analysis or supported the PivotTables and dashboard.

See the [Cleaning Log](Bank-Churn/Cleaning_Log.md) for the full explanation.

### Q23. "Did the cleaning process change the original customer data?"

- Duplicate records were removed, the two worksheets were combined, and inconsistent Geography values were standardised.
- Balance values were converted from text into numbers.
- Surname and EstimatedSalary were removed.
- Age was converted into whole numbers.
- The `Exited` field was prepared with readable Yes/No labels while keeping a numerical copy for calculations.
- The original values of CreditScore, Gender, Tenure, Balance, NumOfProducts, IsActiveMember and Exited were checked against the cleaned dataset.
- The comparison confirmed that these values matched the original records.

See the [Cleaning Log](Bank-Churn/Cleaning_Log.md) for the cleaning steps and final checks.
---

## G. Limitations and Recommendations

### Q24. "What are the limitations of this analysis?"

There are several things the dataset cannot tell us.

**No information about why customers left**

The dataset shows which customers exited, but it does not contain their reasons for leaving.

This means I can identify patterns but cannot explain the actual reasons behind customer churn.

**No sales information**

The dataset does not include salesperson, branch, sales channel, or product acquisition details.

Because of this, I cannot determine whether the high churn among customers with 3–4 products is related to the bank's sales practices.

**Small customer groups**

The 3-product group contains 266 customers, while the 4-product group contains only 60.

Their churn rates are unusually high, but the smaller group sizes should be kept in mind when interpreting the results.

**No time dimension**

The dataset does not contain dates showing when customers joined or left.

Therefore, I cannot analyse changes in churn over time or identify seasonal patterns.

**Limited dataset**

The analysis uses one public dataset covering 10,000 customers across three countries.

The findings describe this dataset and may not represent customer behaviour in other banks or markets.

### Q25. "What recommendations came from the analysis?"

The findings led to several recommendations.

**Focus on inactive customers aged 40–59**

This group has a churn rate of 47.1% and represents approximately 41% of all churners.

The bank could consider re-engagement offers or other ways to encourage these customers to use their accounts again.

**Investigate customers with 3–4 products**

Their unusually high churn rates deserve further investigation.

The bank could:

- Review how these customers acquired their products.
- Examine whether products were bundled or sold together.
- Collect feedback from customers who left.
- Check whether particular sales channels or branches have higher concentrations of these customers.

**Look into the Germany results**

Germany has a churn rate of 32.44%, compared with approximately 16% in France and Spain.

The bank could investigate whether differences in customer experience, product offerings, or other local conditions might help explain the pattern.

**Review the 1-product customer group**

This group accounts for 69.17% of all churners.

The bank could explore suitable additional products or services for these customers, provided they meet their actual needs.

The goal should be to improve customer retention rather than simply increase the number of products held.

**Test retention offers before implementing them widely**

Any proposed retention strategy should first be tested with a small group of customers.

The results can then be compared against a group that did not receive the offer to see whether the strategy actually helped.

More details are available in [Recommendations](Recommendations.md).

### Q26. "What additional data would make this analysis better?"

Additional information would help explain the patterns found in the current dataset.

Some useful additions would be:

| Additional Data | Why It Would Help |
|---|---|
| Reason for leaving | Helps understand why customers decided to leave. |
| Product names and types | Shows which products are associated with higher churn. |
| Product acquisition dates | Helps identify whether customers leave shortly after acquiring products. |
| Salesperson information | Helps investigate whether certain sales patterns are associated with churn. |
| Branch and sales channel | Allows comparisons across different branches and sales channels. |
| Customer feedback | Provides direct insight into customer experiences and concerns. |
| Account activity history | Helps identify changes in customer engagement before leaving. |
| Customer join and exit dates | Allows churn trends to be monitored over time. |

Having these details would make it easier to investigate the reasons behind the findings rather than relying only on customer characteristics.

### Q27. "What would you improve or explore in a future project?"

There are several directions I would consider.

- **More detailed customer segmentation:** Compare combinations of customer characteristics to identify other groups with high churn.
- **Time-based analysis:** Examine when customers leave and whether churn changes over time, provided date information is available.
- **Customer feedback analysis:** Include survey responses or exit reasons to better understand customer decisions.
- **Sales analysis:** Investigate the relationship between product acquisition, sales practices, and customer departures.
- **Churn prediction:** Explore whether customer information can be used to build a model that estimates the likelihood of future churn.

These are possible extensions of the current project, not work completed as part of this analysis.

---

## H. Final Thoughts

### Q28. "What is the biggest takeaway from this project?"

The biggest takeaway is that customer churn is not evenly distributed across all customer groups.

Some groups have noticeably higher churn rates than others.

The most interesting finding was the unusually high churn among customers with 3–4 products. However, the 1-product group accounts for the largest share of customers who left.

The analysis also highlighted inactive customers aged 40–59 and customers in Germany as groups worth investigating.

More importantly, the project showed me that analysing data is not just about calculating percentages or creating charts.

It is also about asking questions, checking whether the numbers are correct, recognising patterns, and understanding what the available data can and cannot tell us.

The findings provide a starting point for further investigation and possible improvements in customer retention.
