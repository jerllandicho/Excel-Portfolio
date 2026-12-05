# Data Cleaning Log

This document records how the original messy dataset differs from the cleaned dataset used in the Bank Customer Churn Analysis, and why each change matters.

## About This Log

The project started with two versions of the data: a messy file (`Bank_Churn_Messy.xlsx`) and a cleaned file. I used the cleaned version for all of my analysis.

I did not perform the cleaning myself and could not see how it was done. To understand it, I compared the two files row by row (with help from Claude, an AI assistant) and documented every difference below.

**Most differences could be fully verified.** Two could not be traced back to the messy file: the `HasCrCard` column and three missing ages (see steps 6 and 7). These are described openly.

---

## Original Dataset

The messy file contained two separate worksheets.

| Worksheet | Rows | Columns |
|---|---:|---:|
| Customer_Info | 10,001 | 8 |
| Account_Info | 10,002 | 7 |

The customer information and account information were stored separately. The file also contained duplicate records, inconsistent country names, text-formatted numbers, and missing or placeholder values.

### Cleaned Dataset

The cleaned file combines both worksheets into one worksheet named `Bank_Churn`.

| Description | Result |
|---|---:|
| Total customers | 10,000 |
| Unique Customer IDs | 10,000 |
| Missing values | 0 |
| Churned customers | 2,037 |
| Overall churn rate | 20.37% |

---

## Differences Between the Messy and Cleaned Files

### 1. Duplicate Records Removed

**Difference found:**

- `Customer_Info` contained 1 exact duplicate row (CustomerId 15628319).
- `Account_Info` contained 2 exact duplicate rows (CustomerId 15634602 and 15628319).

The cleaned file contains none of them. All 3 duplicate rows were removed.

**Why it matters:**

Each customer should appear only once. Duplicates would count some customers more than once and distort customer totals and churn calculations.

**Rows affected:** 3

**Importance:** Essential

### 2. Two Worksheets Combined

**Difference found:**

Customer details were in `Customer_Info`, while account details, including `Exited`, were in `Account_Info`. The cleaned file combines them using `CustomerId`.

All 10,000 customer IDs match one-to-one. The `Tenure` column appeared in both worksheets with identical values, so only one copy is kept.

**Why it matters:**

The analysis needs customer information and churn status in the same row so that PivotTables can compare churn rates across customer characteristics.

**Rows affected:** 10,000

**Importance:** Essential

### 3. Geography Values Standardised

**Difference found:**

France appeared under three different values in the messy file:

| Original Value | Customer Count |
|---|---:|
| France | 1,741 |
| French | 1,655 |
| FRA | 1,618 |

In the cleaned file, `French` and `FRA` are changed to `France`.

| Country | Customers |
|---|---:|
| France | 5,014 |
| Germany | 2,509 |
| Spain | 2,477 |
| **Total** | **10,000** |

**Why it matters:**

Without this, PivotTables would treat the three values as separate countries, splitting France into three groups and producing misleading comparisons.

**Rows affected:** 3,273

**Importance:** Essential

### 4. Balance Converted from Text to Numbers

**Difference found:**

In the messy file, `Balance` was stored as text with a euro symbol (for example `€83807.86`). In the cleaned file, the symbol is removed and the values are numbers. The numerical values are unchanged.

**Why it matters:**

Text values cannot be used properly in sums and averages. The final dashboard does not use Balance, so this made the dataset cleaner rather than being required.

**Rows affected:** 10,000

**Importance:** Good practice

### 5. Surname and EstimatedSalary Removed

**Difference found:**

The cleaned file does not contain these two columns.

- `Surname` contained 3 blank values (customers 15728693, 15580203 and 15756954).
- `EstimatedSalary` was stored as text with a euro symbol, and the same 3 customers had the placeholder value `-€999999`.

**Why it matters:**

- **Surname:** it was not relevant to the churn comparisons, `CustomerId` already identifies every customer uniquely, and removing it avoids publishing unnecessary personal information in a public repository.
- **EstimatedSalary:** it was not used in the analysis or dashboard, and it contained placeholder values.

**Columns removed:** 2

**Importance:** Good practice

### 6. Three Missing Ages Filled In

**Difference found:**

In the messy file, the `Age` values for the same 3 customers (15728693, 15580203 and 15756954) are blank. In the cleaned file they have values:

| CustomerId | Messy File | Cleaned File |
|---|---|---:|
| 15728693 | Blank | 43 |
| 15580203 | Blank | 39 |
| 15756954 | Blank | 32 |

**What I could not verify:**

These ages cannot be derived from the messy file, and I do not know where the cleaned values came from. I used them as they appear in the cleaned file.

**Impact:**

3 of 10,000 rows. Two fall in the 38–47 age bracket and one in the 28–37 bracket, so the effect on the results is negligible.

**Rows affected:** 3

**Importance:** Essential for a complete dataset, but source unverified

### 7. HasCrCard Values Differ from the Messy File

**Difference found:**

In the messy file, the `HasCrCard` column is identical to the `IsActiveMember` column in every row, which suggests it was corrupted.

The cleaned file contains different values. 4,992 of the 10,000 rows differ from the messy file, and `HasCrCard` no longer matches `IsActiveMember`. In the cleaned file, 7,055 customers (70.55%) have a credit card.

**What I could not verify:**

The cleaned values cannot be recreated from the messy file, and I do not know their source. I used the column as it appears in the cleaned file.

**Impact:**

`HasCrCard` is not used in the dashboard or the main findings. It is only used in the credit card comparison in the [FAQ](FAQ.md) (20.81% churn without a credit card vs 20.18% with one). Credit card ownership does not show a noticeable difference in churn.

**Rows affected:** 4,992

**Importance:** Column is not part of the main findings, but source unverified

### 8. Age Stored as Whole Numbers

**Difference found:**

In the messy file, `Age` was stored with a decimal format (for example `42.0`). Every available age is already a whole number, so the cleaned file shows them as whole numbers (`42`) without changing any values.

**Why it matters:**

Age is recorded in whole years. This is a formatting improvement and has no effect on the age groupings.

**Rows affected:** 10,000

**Importance:** Optional

### 9. Exited Column Prepared

**Difference found:**

The messy `Exited` column used numbers (`1` = left, `0` = stayed). The cleaned file has readable `Yes` and `No` values, plus a separate numerical column named `Exited_numeric`.

**Why it matters:**

The `Yes` and `No` labels are easier to read and filter. The numerical copy is used to calculate churn rates:

**Churned customers ÷ Total customers in the group**

**Rows affected:** 10,000

**Importance:** `Exited_numeric` is essential for the calculations. The Yes/No labels are for readability.

### 10. Helper Columns Added

**Difference found:**

The cleaned file has three columns that do not exist in the messy file:

| Helper Column | Purpose |
|---|---|
| `Count` | Assigns a value of 1 to each customer to support customer counts and PivotTable calculations. |
| `Credit Score Bracket` | Groups credit scores into ranges, from 350–449 through 750–850. |
| `Age Bracket` | Groups customers into 10-year age ranges, starting from 18–27. |

**Why it matters:**

Grouping ages and credit scores makes it easier to compare customer segments without examining every individual value.

**Rows affected:** 10,000

**Importance:** The brackets are needed for the grouped charts. `Count` is a supporting calculation field.

### 11. Remaining Fields Checked

After comparing the files, I checked the remaining fields of the cleaned dataset for inconsistencies.

| Field | Check |
|---|---|
| Text fields | Checked for extra spaces. |
| Gender | Confirmed that the values were limited to Male and Female. |
| CreditScore | Checked the values against the range of 350–850. |
| Tenure | Checked the values against the range of 0–10. |
| Age | Checked the values against the range of 18–92. |
| Missing values | Confirmed that no missing values remained. |

No additional issues were found.

**Importance:** Essential

---

## Final Data Check

I compared the cleaned dataset against the messy file, row by row, matching on `CustomerId`.

**Matched the original exactly (0 differences in 10,000 rows):**

- CreditScore
- Gender
- Tenure
- Balance (after removing the euro symbol)
- NumOfProducts
- IsActiveMember
- Exited

**Matched, apart from the 3 filled-in values:**

- Age (3 blank ages in the messy file were filled in; see step 6)

**Did not match:**

- HasCrCard (see step 7)

**Conclusion:**

The fields used for the main findings (Age, Geography, NumOfProducts, IsActiveMember, CreditScore, Tenure and Exited) match the messy file, apart from the three filled-in ages and the standardised Geography labels. The two differences I could not trace are documented above and have a negligible or no effect on the main findings.

---

## Final Result

| Description | Final Result |
|---|---:|
| Total rows | 10,000 |
| Unique customers | 10,000 |
| Missing values | 0 |
| Churned customers | 2,037 |
| Overall churn rate | 20.37% |
| Countries | 3 |

The final dataset is a single worksheet named `Bank_Churn`. It was used for the PivotTables, formula cross-checks, and Excel dashboard.
