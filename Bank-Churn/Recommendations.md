# Recommendations and Next Steps

This document outlines possible actions based on the findings of the Bank Customer Churn Analysis. See the [README](README.md) for the full analysis and the [Summary](Summary.md) for a short overview.

The recommendations focus on customer groups with higher churn rates, questions raised during the analysis, and additional information that could help the bank understand why customers leave.

These are suggestions for further investigation and testing. The analysis identifies patterns in the data but does not establish the reasons behind customer churn.

---

## At a Glance

| Customer Group | Customers | Churn Rate | Share of All Churners | Suggested First Step |
|---|---:|---:|---:|---|
| Inactive customers aged 40–59 | 1,769 | 47.1% | about 41% | Test a re-engagement campaign |
| One-product customers | 5,084 | 27.71% | 69.17% | Understand their needs and test suitable offers |
| Germany | 2,509 | 32.44% | about 40% | Investigate experience, fees and competition |
| Customers with 3–4 products | 326 | 85.89% | 13.75% | Review how products were sold and ask for feedback |

These groups overlap (for example, an inactive customer in Germany appears in more than one row), so the shares should not be added together.

Overall churn is 20.37% (2,037 of 10,000 customers). A high churn rate shows where customers are most likely to leave. A high share of churners shows where the most customers are lost. Both matter when prioritising.

---

## Recommendations Based on the Findings

### 1. Focus on Inactive Customers Aged 40–59

**Finding:**

- 1,769 customers.
- 47.1% churn rate.
- Approximately 41% of all churners (833 of 2,037).

This group combines two characteristics associated with higher churn: age and account inactivity.

**Recommendation:**

The bank could consider a re-engagement campaign for these customers. Possible actions include:

- Contacting customers to understand why they have stopped using their accounts.
- Offering assistance or services that match their needs.
- Providing suitable incentives to encourage account activity.
- Monitoring whether their account activity improves after being contacted.

The goal should be to understand what these customers need, not simply to encourage them to use their accounts again. Test the campaign with a comparison group (see "Test a Re-engagement Campaign" under Suggested Next Steps).

### 2. Look at Customers with Only One Product

**Finding:**

- 5,084 customers.
- 27.71% churn rate.
- 1,409 customers who left.
- 69.17% of all churners.

Although their churn rate is lower than that of customers with 3–4 products, this group accounts for the largest number of customers who left.

**Recommendation:**

The bank could explore whether these customers would benefit from an additional product or service. The focus should be on finding something suitable for each customer, not on increasing the number of products they hold.

**Caution:** customers with two products have the lowest churn rate (7.58%), but this does not show that adding a second product reduces churn. Customers who take a second product may already be more engaged. Any product offer should be tested in a pilot before assuming it improves retention.

### 3. Investigate Customers with 3–4 Products

**Finding:**

- 326 customers.
- 85.89% combined churn rate.
- 280 customers who left.
- 13.75% of all churners.

This was one of the most unusual findings in the analysis. Customers holding 3–4 products had considerably higher churn rates than those holding 1–2 products.

**Recommendation:**

The bank should investigate this group before encouraging customers to acquire additional products. Possible actions include:

- Reviewing how customers acquired their products.
- Checking whether products were sold individually or as bundles.
- Understanding whether customers actually needed all the products they held.
- Contacting current customers in this group to understand their experience.
- Reviewing the sales process to see whether customers were offered products that suited their needs.

**Cautions:**

- The 4-product group has only 60 customers, and all of them left (100% churn). A rate this extreme can also reflect how accounts are recorded or closed (for example, a bundle closed together), so the bank's records should be checked before drawing conclusions.
- The analysis raised a possible concern about overselling, but it does not prove that overselling was happening. More information would be needed.

### 4. Investigate the Higher Churn Rate in Germany

**Finding:**

| Country | Customers | Churn Rate |
|---|---:|---:|
| Germany | 2,509 | 32.44% |
| France | 5,014 | 16.15% |
| Spain | 2,477 | 16.67% |

Germany has a noticeably higher churn rate than the other two countries and accounts for about 40% of all churners (814 of 2,037).

**Recommendation:**

The bank could investigate what might be different about its German customers. Areas worth looking into include:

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

**Recommendation:**

Before taking action, the bank could examine whether the products, services or account characteristics of these two groups differ. It would be premature to assume that gender itself explains the difference. The purpose of further investigation is to understand whether other factors are behind the pattern.

### 6. Monitor Customer Groups with Higher Churn

The analysis identified several customer groups worth monitoring:

- Inactive customers aged 40–59.
- Customers holding only one product.
- Customers in Germany.
- Customers holding 3–4 products.

**Recommendation:**

The bank could maintain a simple monthly report showing customer counts and churn rates for these groups, so it can see whether the patterns stay similar or change. The current dataset does not contain dates, so monthly monitoring would require updated data from the bank.

---

## Finding Out Why Customers Leave

One of the biggest limitations of the current dataset is that it shows which customers left but does not explain why. To understand the reasons, the bank would need to collect feedback directly from customers.

### 1. Ask Former Customers for Feedback

The bank could send a short survey to customers who have already left. It could focus on:

- Customers with 3–4 products.
- Inactive customers aged 40–59.
- Customers from Germany.
- Other customer groups with noticeable churn rates.

**Things to consider:**

- **Privacy:** the customers are in France, Germany and Spain, so EU data protection rules (GDPR) apply. The bank's compliance team should approve the contact first. Marketing or win-back offers in the same message need explicit consent.
- **Response rate:** not everyone will respond, so the survey should be short and easy to complete.
- **Timing:** asking customers soon after they leave may help them remember their reasons.
- **Response bias:** customers who respond may have different experiences from those who do not, so their answers should not automatically be treated as representative of everyone who left.

A survey could also be run during the account closure process, where appropriate.

### 2. Ask Current Customers for Feedback

It would also be useful to ask existing customers about their experience before they decide to leave. The bank could focus on the same groups identified in the analysis, which may reveal problems that can still be addressed.

For example, customers holding 3–4 products could be asked whether their products meet their needs or whether they find it difficult to manage multiple products.

### 3. Suggested Survey Questions

1. What was the main reason you decided to leave the bank? *(choose one)*
   - Fees or charges
   - Quality of customer service
   - A better offer from another bank
   - The products did not meet my needs
   - I felt pressured to take more products than I needed
   - Personal reasons (for example, moving)
   - Other (please explain)
2. How satisfied were you with the products and services you received?
3. Did you feel that the products offered to you were suitable for your needs?
4. Was there anything the bank could have done to encourage you to stay?
5. Is there anything else you would like to share about your experience?

A fixed list for question 1 lets the bank count the answers, which free text alone does not.

For customers with multiple products, an additional question could be included: **"Did you feel pressured to take more products than you actually needed?"** This would help investigate the concern raised during the analysis about possible overselling.

---

## Additional Data That Would Improve the Analysis

The current dataset provides useful information about customer characteristics, but additional information would help explain the findings in more detail.

| Additional Information | Why It Would Help |
|---|---|
| Salesperson information | Helps identify who sold the products and whether certain sales patterns are associated with churn. |
| Branch and sales channel | Allows comparisons between different branches and ways of selling products. |
| Product names and types | Shows which specific products customers held instead of only the number of products. |
| Product acquisition dates | Helps determine whether customers left shortly after acquiring additional products. |
| Churn date and definition of churn | Shows when customers left, and whether "exited" means a closed account or something else. |
| Reason for leaving and customer feedback | Provides direct information about why customers left and how satisfied they were. |
| Customer satisfaction scores (for example NPS) | Gives an early signal of unhappy customers before they leave. |
| Customer service history | Helps identify whether complaints, service issues or other interactions are related to churn. |
| Transaction history | Helps identify changes in customer activity before they leave. |

For example, knowing that a customer holds four products is useful, but knowing which four products they hold and when they acquired them would provide much more information.

---

## Suggested Next Steps

Based on the findings, the next steps could follow this order.

### 1. Review the Existing Customer and Sales Records

Before collecting new information, the bank could check whether it already has:

- Sales records.
- Product acquisition dates.
- Customer service records.
- Customer complaints.
- Reasons for account closure.

This could provide additional information without a new data collection process.

### 2. Collect Customer Feedback

Run a short survey with former and existing customers. The initial focus could be on customers with 3–4 products and inactive customers aged 40–59. The aim is to understand whether their experiences explain the higher churn rates.

### 3. Test a Re-engagement Campaign

The bank could test a re-engagement campaign for inactive customers aged 40–59. A simple design:

- **Select** the eligible customers.
- **Split them at random** into two groups: one receives the offer, and a comparison group does not.
- **Decide the success measure in advance** (for example, account activity and churn rate after 3 to 6 months).
- **Keep conditions the same** for both groups apart from the offer.
- **Compare the results** after the defined period.

As a rough guide, splitting the 1,769 customers into two groups of about 880 can reliably detect a drop in churn of roughly 7 percentage points or more (assuming 80% power and a 5% significance level). Smaller improvements could be missed. The bank should also compare the cost of the campaign with the value of the customers retained.

### 4. Investigate the Multi-Product Customer Group

Review how customers with 3–4 products acquired them. The bank could examine product combinations, sales records and customer feedback to understand why this group has such a high churn rate.

### 5. Repeat the Analysis with More Information

Once additional data becomes available, the analysis could be updated to include reasons for leaving, product acquisition history, customer feedback, sales information and changes in account activity over time.

---

## Summary

The current analysis identifies several customer groups with higher churn, but it does not explain exactly why they leave. The most important areas to look into are:

- Why inactive customers aged 40–59 are leaving.
- The unusually high churn among customers with 3–4 products.
- Why Germany has a higher churn rate than France and Spain.
- How to retain the large number of customers holding only one product.

Rather than implementing changes immediately, the bank should first gather more information, understand customers' experiences and test possible solutions.

**The goal is to move from identifying patterns in customer data to understanding the reasons behind them and finding ways to improve customer retention.**
