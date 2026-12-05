# Data Cross-check

This document explains how I checked the results of my PivotTables and how the other figures in this project were verified.

The purpose was to make sure that the customer counts, churn rates, and retention rates in the analysis were correct.

**Result: all checked figures matched.**

## How Each Figure Was Verified

| What was checked | Method | Done by |
|---|---|---|
| Geography, number of products, credit score band and age bracket tables (sections 1–4 below) | Excel formulas compared with the PivotTable results | Me, in the `Data Crosscheck` sheet of `Bank_Churn_Analysis.xlsx` |
| The same tables, plus the additional figures in the section "Additional Figures Verified Outside Excel" | Independent recalculation from the cleaned dataset | Claude (AI assistant), in Python |
| Customer lookup | `XLOOKUP` compared with the `Bank_Churn` sheet | Me |

I did not rely on the AI result alone. The Excel formula checks are my own, and the AI recalculation was an additional check.

---

## Methods Used

### 1. COUNTIF

Counts the customers in a group, for example how many customers are from France, Germany or Spain.

### 2. SUMIF and COUNTIF

Used together to calculate the churn rate.

- `SUMIF` adds the number of customers who left (`Exited_numeric` = 1).
- `COUNTIF` counts the total number of customers in the group.

**Churn Rate = Churned Customers ÷ Total Customers in the Group**

### 3. Retention Rate

**Retention Rate = 1 − Churn Rate**

### 4. XLOOKUP

Retrieves a customer's information from their Customer ID, to check that details can be retrieved correctly from the cleaned dataset.

### 5. Data Validation

A dropdown list in cell `J7` contains the available Customer IDs, so a customer can be selected without typing an ID.

---

## Excel Formulas Used

### Customer ID Dropdown List

The list source for the data validation dropdown in cell `J7`:

```excel
=Bank_Churn!$A$2:$A$10001
```

### Customer Lookup Using XLOOKUP

Retrieves the customer's information based on the selected Customer ID:

```excel
=XLOOKUP(J7,Table1[CustomerId],CHOOSE({1,2,3,4,5,6,7,8,9},Table1[CreditScore],Table1[Geography],Table1[Gender],Table1[Age],Table1[Tenure],Table1[Balance],Table1[NumOfProducts],Table1[IsActiveMember],Table1[Exited]))
```

It returns the credit score, geography, gender, age, tenure, balance, number of products, active member status and exited status.

### Customer Count, Churn Rate, and Retention Rate

The following formulas were used for the Geography example.

**Total Users:**

```excel
=COUNTIF(Table1[Geography],H17)
```

**Churn Rate:**

```excel
=SUMIF(Table1[Geography],H17,Table1[Exited_numeric])/COUNTIF(Table1[Geography],H17)
```

**Retention Rate:**

```excel
=1-J17
```

The same approach was used for the other customer groups.

---

## Cross-check Results

The results below were calculated with Excel formulas and compared with the PivotTable results. All results matched.

### 1. Geography

| Country | Total Users | Churn Rate | Retention Rate |
|---|---:|---:|---:|
| France | 5,014 | 16.15% | 83.85% |
| Spain | 2,477 | 16.67% | 83.33% |
| Germany | 2,509 | 32.44% | 67.56% |

### 2. Number of Products

| Products Held | Total Users | Churn Rate | Retention Rate |
|---|---:|---:|---:|
| 1 | 5,084 | 27.71% | 72.29% |
| 2 | 4,590 | 7.58% | 92.42% |
| 3 | 266 | 82.71% | 17.29% |
| 4 | 60 | 100.00% | 0.00% |

### 3. Credit Score Band

| Credit Score Band | Total Users | Churn Rate | Retention Rate |
|---|---:|---:|---:|
| 350–449 | 185 | 32.97% | 67.03% |
| 450–549 | 1,405 | 21.35% | 78.65% |
| 550–649 | 3,310 | 20.79% | 79.21% |
| 650–749 | 3,477 | 19.18% | 80.82% |
| 750–850 | 1,623 | 19.78% | 80.22% |

### 4. Age Bracket (Excel PivotTables)

| Age Bracket | Total Users | Churn Rate | Retention Rate |
|---|---:|---:|---:|
| 18–27 | 1,020 | 7.16% | 92.84% |
| 28–37 | 4,067 | 9.56% | 90.44% |
| 38–47 | 3,203 | 24.54% | 75.46% |
| 48–57 | 1,055 | 55.26% | 44.74% |
| 58–67 | 463 | 39.52% | 60.48% |
| 68–77 | 168 | 13.10% | 86.90% |
| 78–87 | 21 | 4.76% | 95.24% |
| 88–97 | 3 | 0.00% | 100.00% |

---

## Additional Figures Verified Outside Excel

Some figures used in the README, FAQ and Summary are not part of the Excel formula cross-check above. These were recalculated independently by Claude from the cleaned dataset and matched the figures used in the project.

| Figure | Customers | Churned | Churn Rate | Share of All Churners |
|---|---:|---:|---:|---:|
| All customers | 10,000 | 2,037 | 20.37% | 100.00% |
| Inactive members | 4,849 | 1,302 | 26.85% | 63.92% |
| Active members | 5,151 | 735 | 14.27% | 36.08% |
| Female customers | 4,543 | 1,139 | 25.07% | 55.92% |
| Male customers | 5,457 | 898 | 16.46% | 44.08% |
| Germany | 2,509 | 814 | 32.44% | 39.96% |
| 1 product | 5,084 | 1,409 | 27.71% | 69.17% |
| 2 products | 4,590 | 348 | 7.58% | 17.08% |
| 3–4 products combined | 326 | 280 | 85.89% | 13.75% |
| Inactive customers aged 40–59 | 1,769 | 833 | 47.09% | 40.89% |

The inactive customers aged 40–59 figure appears as 47.1% and "about 41%" in the README, FAQ and Summary.

---

## Customer Lookup Example

I tested the `XLOOKUP` formula with an actual Customer ID.

**Customer ID:** `15699507`

| Field | Result |
|---|---|
| Credit Score | 542 |
| Geography | France |
| Gender | Female |
| Age | 25 |
| Tenure | 7 |
| Balance | 0 |
| Number of Products | 2 |
| Active Member | Yes |
| Exited | No |

The returned information matches the customer's record in the `Bank_Churn` sheet, which confirmed that the lookup returns the expected information.

---

## Note About the Age Groups

The Excel PivotTables and the HTML dashboard use different age groupings, so their customer counts and churn rates differ. Both are correct for their own groups.

This is why the Excel table shows 55.26% for ages 48–57, while the README and dashboard show 56.04% for ages 50–59.

**HTML dashboard age groups:**

| Age Group | Total Users | Churned | Churn Rate |
|---|---:|---:|---:|
| 18–29 | 1,641 | 124 | 7.56% |
| 30–39 | 4,346 | 473 | 10.88% |
| 40–49 | 2,618 | 806 | 30.79% |
| 50–59 | 869 | 487 | 56.04% |
| 60–69 | 375 | 132 | 35.20% |
| 70+ | 151 | 15 | 9.93% |

---

## What This Cross-check Does and Does Not Verify

**It verifies:**

- That the PivotTable counts and churn rates match independent formula calculations on the cleaned dataset.
- That the customer lookup returns the correct record.
- That the additional figures used in the project documents match the cleaned dataset.

**It does not verify:**

- That the cleaned dataset matches the original raw data. See the [Cleaning Log](Cleaning_Log.md), which also documents the items I could not verify.
- Why customers left. The figures describe patterns and do not establish causes.

---

## Final Result

The formula cross-check confirmed that the customer counts, churn rates and retention rates matched the PivotTable results for the groups checked, and the additional figures matched an independent recalculation. This gave me a way to check the accuracy of my Excel analysis rather than relying on the PivotTables alone.
