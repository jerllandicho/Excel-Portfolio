
# Data Cross-check

This document explains how I checked the results of my PivotTables using Excel formulas.

The purpose was to make sure that the customer counts, churn rates, and retention rates in the analysis were correct.

I used formulas on the `Data Crosscheck` sheet of `Bank_Churn_Analysis.xlsx` to calculate the results separately from the PivotTables.

All the figures matched.

---

## A. Methods Used

I used the following Excel features and formulas to check the results.

### 1. COUNTIF

Used to count the number of customers belonging to a particular group.

For example, it counts how many customers are from France, Germany, or Spain.

### 2. SUMIF and COUNTIF

Used together to calculate the churn rate.

- `SUMIF` adds the number of customers who left (`Exited_numeric` = 1).
- `COUNTIF` counts the total number of customers in the group.

**Churn Rate = Churned Customers ÷ Total Customers**

### 3. Retention Rate

Calculated by subtracting the churn rate from 1.

**Retention Rate = 1 − Churn Rate**

### 4. XLOOKUP

Used to retrieve a customer's information using their Customer ID.

This allowed me to check whether customer details could be retrieved correctly from the cleaned dataset.

### 5. Data Validation

Added a dropdown list to cell `J7`, containing the available Customer IDs.

This makes it easier to select a customer for the XLOOKUP formula without manually typing an ID.

---

## B. Excel Formulas Used

### 1. Customer ID Dropdown List

The following formula was used as the list source for the data validation dropdown in cell `J7`.

```excel
=Bank_Churn!$A$2:$A$10001
```

### 2. Customer Lookup Using XLOOKUP

The following formula retrieves the customer's information based on the selected Customer ID.

```excel
=XLOOKUP(J7,Table1[CustomerId],CHOOSE({1,2,3,4,5,6,7,8,9},Table1[CreditScore],Table1[Geography],Table1[Gender],Table1[Age],Table1[Tenure],Table1[Balance],Table1[NumOfProducts],Table1[IsActiveMember],Table1[Exited]))
```

The formula returns:

- Credit Score
- Geography
- Gender
- Age
- Tenure
- Balance
- Number of Products
- Active Member Status
- Exited Status

### 3. Customer Count, Churn Rate, and Retention Rate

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

## C. Cross-check Results

The results below were calculated using Excel formulas and compared with the PivotTable results.

Every figure was also recalculated independently outside Excel.

All results matched.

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

### 4. Age Bracket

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

## D. Customer Lookup Example

I also tested the XLOOKUP formula using an actual Customer ID.

**Customer ID:** `15699507`

The formula returned the following information:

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

The returned information matches the customer's record in the `Bank_Churn` sheet.

This confirmed that the customer lookup was returning the expected information.

---

## E. Note About the Age Groups

The Excel PivotTables and HTML dashboard use different age groupings.

**Excel PivotTables:**

- 18–27
- 28–37
- 38–47
- 48–57
- 58–67
- And so on.

**HTML Dashboard:**

- 18–29
- 30–39
- 40–49
- 50–59
- 60–69
- 70+

Because the age ranges are different, their customer counts and churn percentages will also differ.

Both sets of results are correct for their respective age groups.

---

## F. Final Result

The formula cross-check confirmed that the customer counts, churn rates, and retention rates matched the PivotTable results for the groups checked.

The XLOOKUP formula also returned the expected customer information when tested with an actual Customer ID.

This gave me an additional way to check the accuracy of my Excel analysis rather than relying on the PivotTables alone.
