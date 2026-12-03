# Recommendations and Next Steps

This document outlines possible actions based on the findings of the Bank Customer Churn Analysis.

The recommendations focus on customer groups with higher churn rates, questions raised during the analysis, and additional information that could help the bank better understand why customers leave.

These are suggestions for further investigation and testing. The analysis identifies patterns in the data but does not establish the reasons behind customer churn.

---

## A. Recommendations Based on the Findings

### 1. Focus on Inactive Customers Aged 40–59

**Finding:**

- 1,769 customers.
- 47.1% churn rate.
- Approximately 41% of all churners.

This group stood out because it combines two characteristics associated with higher churn: age and account inactivity.

**Recommendation:**

The bank could consider a re-engagement campaign for these customers.

Possible actions include:

- Contacting customers to understand why they have stopped using their accounts.
- Offering assistance or services that match their needs.
- Providing suitable incentives to encourage account activity.
- Monitoring whether their account activity improves after being contacted.

The goal should be to understand what these customers need rather than simply encouraging them to use their accounts again.

### 2. Look at Customers with Only One Product

**Finding:**

- 5,084 customers.
- 27.71% churn rate.
- 1,409 customers who left.
- 69.17% of all churners.

Although their churn rate is lower than that of customers with 3–4 products, this group accounts for the largest number of customers who left.

**Recommendation:**

The bank could explore whether these customers would benefit from an additional product or service.

However, the focus should be on finding something suitable for each customer rather than simply increasing the number of products they hold.

Customers should only be offered additional products when those products meet their actual needs.

### 3. Investigate Customers with 3–4 Products

**Finding:**

- 326 customers.
- 85.89% combined churn rate.
- 280 customers who left.
- 13.75% of all churners.

This was one of the most unusual findings in the analysis.

Customers holding 3–4 products had considerably higher churn rates than those holding 1–2 products.

**Recommendation:**

The bank should investigate this group before encouraging customers to acquire additional products.

Possible actions include:

- Reviewing how customers acquired their products.
- Checking whether products were sold individually or as bundles.
- Understanding whether customers actually needed all the products they held.
- Contacting current customers in this group to understand their experience.
- Reviewing the sales process to see whether customers were being offered products that suited their needs.

The analysis raised a possible concern about overselling, but it does not prove that overselling was happening.

More information would be needed to understand this pattern.

### 4. Investigate the Higher Churn Rate in Germany

**Finding:**

| Country | Churn Rate |
|---|---:|
| Germany | 32.44% |
| France | 16.15% |
| Spain | 16.67% |

Germany has a noticeably higher churn rate than the other two countries.

**Recommendation:**

The bank could investigate what might be different about its German customers.

Areas worth looking into include:

- Customer experience and satisfaction.
- Differences in products and services offered.
- Fees and account charges.
- Customer service.
- Other banking options available to customers.

The current dataset cannot explain why Germany has a higher churn rate, so these areas would need to be investigated separately.

### 5. Understand the Difference in Churn Between Female and Male Customers

**Finding:**

- Female customers: 25.07% churn rate.
- Male customers: 16.46% churn rate.

Female customers had a higher observed churn rate in the dataset.

**Recommendation:**

Before taking action, the bank could examine whether there are differences in the products, services, or account characteristics of these customer groups.

It would be premature to assume that gender itself explains the difference.

The purpose of further investigation would be to understand whether there are other factors behind the observed pattern.

### 6. Monitor Customer Groups with Higher Churn

The analysis identified several customer groups worth monitoring:

- Inactive customers.
- Customers aged 40–59.
- Customers holding 3–4 products.
- Customers in Germany.
- Customers holding only one product.

**Recommendation:**

The bank could maintain a simple monthly report showing customer counts and churn rates for these groups.

This would make it easier to see whether the patterns remain similar or change over time.

However, the current dataset does not contain dates, so monthly monitoring would require updated data from the bank.

---

## B. Finding Out Why Customers Leave

One of the biggest limitations of the current dataset is that it shows which customers left but does not explain why they left.

To understand the reasons behind customer churn, the bank would need to collect feedback directly from customers.

### 1. Ask Former Customers for Feedback

The bank could send a short survey to customers who have already left.

This would help identify possible reasons behind their decisions.

The survey could focus on:

- Customers with 3–4 products.
- Inactive customers aged 40–59.
- Customers from Germany.
- Other customer groups with noticeable churn rates.

**Things to consider:**

- **Privacy:** The bank should obtain the necessary approval before contacting former customers and follow applicable data protection requirements.
- **Response rate:** Not everyone will respond, so the survey should be short and easy to complete.
- **Timing:** Asking customers soon after they leave may help them remember their reasons.
- **Response bias:** Customers who respond may have different experiences from those who do not. Their answers should not automatically be treated as representative of everyone who left.

A survey could also be conducted during the account closure process, where appropriate.

### 2. Ask Current Customers for Feedback

It would also be useful to ask existing customers about their experience before they decide to leave.

The bank could focus on the same customer groups identified in the analysis.

This may help identify problems that can still be addressed.

For example, customers holding 3–4 products could be asked whether their products meet their needs or whether they find it difficult to manage multiple products.

### 3. Suggested Survey Questions

The following questions could be used in a short customer survey.

1. What is the main reason you decided to leave the bank?
2. How satisfied were you with the products and services you received?
3. Did you feel that the products offered to you were suitable for your needs?
4. Was there anything the bank could have done to encourage you to stay?
5. Is there anything else you would like to share about your experience?

For customers with multiple products, an additional question could be included:

**"Did you feel pressured to take more products than you actually needed?"**

This would help investigate the concern raised during the analysis about possible overselling.

---

## C. Additional Data That Would Improve the Analysis

The current dataset provides useful information about customer characteristics, but additional information would help explain the findings in more detail.

The following data would be particularly useful:

| Additional Information | Why It Would Help |
|---|---|
| Salesperson information | Helps identify who sold the products and whether certain sales patterns are associated with churn. |
| Branch and sales channel | Allows comparisons between different branches and ways of selling products. |
| Product names and types | Shows which specific products customers held instead of only showing the number of products. |
| Product acquisition dates | Helps determine whether customers left shortly after acquiring additional products. |
| Churn date | Makes it possible to examine when customers leave and how churn changes over time. |
| Reason for leaving | Provides information about why customers decided to leave. |
| Customer service history | Helps identify whether complaints, service issues, or other customer interactions are related to churn. |
| Transaction history | Helps identify changes in customer activity before they leave. |
| Customer feedback | Provides direct information about customer satisfaction and concerns. |

Having these details would make it easier to investigate the patterns found in the current analysis.

For example, knowing that a customer holds four products is useful, but knowing which four products they hold and when they acquired them would provide much more information.

---

## D. Suggested Next Steps

Based on the findings, I would approach the next steps in the following order.

### 1. Review the Existing Customer and Sales Records

Before collecting new information, the bank could check whether it already has:

- Sales records.
- Product acquisition dates.
- Customer service records.
- Customer complaints.
- Reasons for account closure.

This could provide additional information without requiring an entirely new data collection process.

### 2. Collect Customer Feedback

Conduct a short survey with former and existing customers.

The initial focus could be on customers with 3–4 products and inactive customers aged 40–59.

The aim would be to understand whether their experiences provide any explanation for the higher churn rates.

### 3. Test a Re-engagement Campaign

The bank could test a re-engagement campaign for inactive customers aged 40–59.

For example:

- Select a group of eligible customers.
- Divide them into a group that receives the offer and a comparison group that does not.
- Monitor their account activity and retention.
- Compare the results after a defined period.

This would help determine whether the campaign actually makes a difference.

### 4. Investigate the Multi-Product Customer Group

Review how customers with 3–4 products acquired them.

The bank could examine product combinations, sales records, and customer feedback to better understand why this group has such a high churn rate.

### 5. Repeat the Analysis with More Information

Once additional data becomes available, the analysis could be updated to include:

- Reasons for leaving.
- Product acquisition history.
- Customer feedback.
- Sales information.
- Changes in account activity over time.

This would provide a more complete picture of customer churn.

---

## E. Final Thoughts

The current analysis identifies several customer groups with higher churn rates, but it does not explain exactly why they leave.

The recommendations in this document are intended to help investigate those findings further.

The most important areas to look into are:

- Understanding why inactive customers aged 40–59 are leaving.
- Investigating the unusually high churn among customers with 3–4 products.
- Understanding why Germany has a higher churn rate than France and Spain.
- Finding ways to retain the large number of customers holding only one product.

Rather than immediately implementing changes based on the findings, the bank should first gather more information, understand the customers' experiences, and test possible solutions.

**The goal is to move from identifying patterns in customer data to understanding the reasons behind them and finding ways to improve customer retention.**
