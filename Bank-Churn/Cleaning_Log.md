# Data Cleaning Log

This document explains how the original dataset was cleaned and prepared for the Bank Customer Churn Analysis.

It covers the issues found in the original Excel file, the changes made, and why each step was necessary.

## About This Log

The project came with two versions of the data: a messy file (`Bank_Churn_Messy.xlsx`) and a cleaned version.

I cleaned the messy file myself, then compared my result row by row with the cleaned version that came with the project (with help from Claude, an AI assistant). The two matched 1:1, with two exceptions that I could not verify myself:

- Three customers had blank ages in the messy file (step 6).
- The `HasCrCard` column in the messy file cannot be reproduced (step 7).

For those, I used the values from the provided cleaned version. Both are documented openly below.

---

## Original Dataset

The original file was `Bank_Churn_Messy.xlsx`, which contained two separate worksheets.

| Worksheet | Rows | Columns |
|---|---:|---:|
| Customer_Info | 10,001 | 8 |
| Account_Info | 10,002 | 7 |

The customer information and account information were stored separately. There were also duplicate records, inconsistent country names, text-formatted numerical values, and some missing or placeholder values.

### Final Dataset

After cleaning, both worksheets were combined into one worksheet named `Bank_Churn`.

| Description | Result |
|---|---:|
| Total customers | 10,000 |
| Unique Customer IDs | 10,000 |
| Missing values | 0 |
| Churned customers | 2,037 |
| Overall churn rate | 20.37% |

---

## Cleaning Process

### 1. Removed Duplicate Records

**Issue found:**

- `Customer_Info` contained 1 exact duplicate row (CustomerId 15628319).
- `Account_Info` contained 2 exact duplicate rows (CustomerId 15634602 and 15628319).

**What I did:**

Removed all 3 duplicate rows.

**Why:**

Each customer should appear only once. Duplicates would count some customers more than once and distort customer totals and churn calculations.

**Rows affected:** 3

**Importance:** Essential

### 2. Combined the Two Worksheets

**Issue found:**

Customer details were in `Customer_Info`, while account details, including `Exited`, were in `Account_Info`.

**What I did:**

Combined the two worksheets using `CustomerId` as the matching field. All 10,000 customer IDs matched one-to-one.

The `Tenure` column appeared in both worksheets with identical values, so I kept only one copy.

**Why:**

The analysis needs customer information and churn status in the same row, so that PivotTables can compare churn rates across customer characteristics.

**Rows affected:** 10,000

**Importance:** Essential

### 3. Standardised Geography Values

**Issue found:**

France was represented using three different values (counts after removing the duplicate row):

| Original Value | Customer Count |
|---|---:|
| France | 1,741 |
| French | 1,655 |
| FRA | 1,618 |

**What I did:**

Changed `French` and `FRA` to `France`.

| Country | Customers |
|---|---:|
| France | 5,014 |
| Germany | 2,509 |
| Spain | 2,477 |
| **Total** | **10,000** |

**Why:**

Without this, PivotTables would treat the three values as separate countries, splitting France into three groups and producing misleading comparisons.

**Rows affected:** 3,273

**Importance:** Essential

### 4. Fixed the Balance Data Type

**Issue found:**

- `Balance` was stored as text because the values included a euro symbol (for example `€83807.86`).
- The formatting was also inconsistent. Some values had one decimal place (`€0.0`) and others had two (`€83807.86`).
- 3,618 customers have a balance of `€0.0`. These are genuine zero balances, not missing values.

**What I did:**

Removed the euro symbol and converted the values into numbers with two decimal places. The zero balances were kept as 0.00.

**Why:**

Text values cannot be used properly in sums and averages. The final dashboard does not use Balance, so this made the dataset cleaner rather than being required.

**Rows affected:** 10,000

**Importance:** Good practice

### 5. Removed Surname and EstimatedSalary

**Issue found:**

- `Surname` contained 3 blank values (customers 15728693, 15580203 and 15756954).
- `Surname` also had a text encoding problem. In 92 surnames, characters such as accented letters appear as a question mark (for example `H?`).
- `EstimatedSalary` was stored as text with a euro symbol and inconsistent decimal places, and the same 3 customers had the placeholder value `-€999999`, which is not a real salary.

**What I did:**

Removed both columns from the cleaned dataset.

**Why:**

- **Surname:** it was not relevant to the churn comparisons, `CustomerId` already identifies every customer uniquely, and removing it avoids publishing unnecessary personal information in a public repository. The blank values and the encoding problem were additional reasons not to keep it.
- **EstimatedSalary:** it was not used in the analysis or dashboard, and the real salaries for the 3 placeholder customers could not be determined. I later checked the original column and found no relationship with churn: the churn rate was about 20% in every salary group (lowest to highest fifth), so removing it did not lose any useful information. This check was run by Claude on the messy file and was manually validated before publishing.

**Columns removed:** 2

**Importance:** Good practice

### 6. Three Missing Ages

**Issue found:**

The same 3 customers (15728693, 15580203 and 15756954) had blank `Age` values in the messy file.

**What I did:**

I could not verify the correct ages myself, so I used the values from the provided cleaned version:

| CustomerId | Messy File | Cleaned File |
|---|---|---:|
| 15728693 | Blank | 43 |
| 15580203 | Blank | 39 |
| 15756954 | Blank | 32 |

**Why:**

The analysis needs a value for every customer's age. I do not know the source of these three values, so they are unverified.

**Impact:**

3 of 10,000 rows. Two fall in the 38–47 age bracket and one in the 28–37 bracket, so the effect on the results is negligible.

**Rows affected:** 3

**Importance:** Needed for a complete dataset, but the source is unverified

### 7. HasCrCard Column

**Issue found:**

In the messy file, the `HasCrCard` column is identical to the `IsActiveMember` column in every row, which suggests it was corrupted.

**What I did:**

I used the `HasCrCard` values from the cleaned version, where the column differs from `IsActiveMember`: 4,992 of the 10,000 rows differ from the messy file, and 7,055 customers (70.55%) have a credit card.

These values cannot be reproduced from the messy file, and I do not know their source.

**Impact:**

`HasCrCard` is not used in the dashboard or the main findings. It is only used in the credit card comparison in the [FAQ](FAQ.md) (20.81% churn without a credit card vs 20.18% with one), which shows no noticeable difference.

**Rows affected:** 4,992

**Importance:** Not part of the main findings, but the source is unverified

### 8. Converted Age into Whole Numbers

**Issue found:**

The `Age` column was stored in a decimal format (for example `42.0`).

**What I did:**

Converted the values into whole numbers. Every available age was already a whole number, so no values changed.

**Why:**

Age is recorded in whole years. This is a formatting improvement and has no effect on the age groupings.

**Rows affected:** 10,000

**Importance:** Optional

### 9. Prepared the Exited Column

**Issue found:**

The original `Exited` column used numbers (`1` = left, `0` = stayed).

**What I did:**

Created readable `Yes` and `No` values, and kept a separate numerical column named `Exited_numeric`.

**Why:**

The `Yes` and `No` labels are easier to read and filter. The numerical copy is used to calculate churn rates:

**Churned customers ÷ Total customers in the group**

**Rows affected:** 10,000

**Importance:** `Exited_numeric` is essential for the calculations. The Yes/No labels are for readability.

### 10. Added Helper Columns

**Issue found:**

Age and credit score contain too many individual values to compare easily, and the PivotTables needed a supporting calculation field.

**What I did:**

| Helper Column | Purpose |
|---|---|
| `Count` | Assigns a value of 1 to each customer to support customer counts and PivotTable calculations. |
| `Credit Score Bracket` | Groups credit scores into ranges, from 350–449 through 750–850. |
| `Age Bracket` | Groups customers into 10-year age ranges, starting from 18–27. |

**Why:**

Grouping makes it easier to compare customer segments without examining every individual value.

**Rows affected:** 10,000

**Importance:** The brackets are needed for the grouped charts. `Count` is a supporting calculation field.

### 11. Checked the Remaining Fields

I checked every column of the messy file for inconsistencies. These fields had no issues:

| Field | Check | Result |
|---|---|---|
| CustomerId | Format and uniqueness | All IDs have 8 digits. The same 10,000 IDs appear in both worksheets once the duplicates are removed. |
| Text fields | Extra or double spaces | None found. |
| Gender | Possible values | Only Male and Female. |
| CreditScore | Range | 350 to 850, no unusual values. |
| Age | Range | 18 to 92. Fifteen customers are aged 80 or over, which is plausible, so they were kept. |
| Tenure | Range and consistency | 0 to 10, and identical in both worksheets. |
| NumOfProducts | Range | 1 to 4. |
| IsActiveMember | Possible values | Only Yes and No. |
| Exited | Possible values | Only 0 and 1. |
| Missing values | After cleaning | None remaining. |

No further issues were identified.

**Importance:** Essential

---

## Final Data Check

I compared my cleaned dataset with the messy file and with the cleaned version provided with the project, row by row, matching on `CustomerId`.

**Matched the original messy file exactly (0 differences in 10,000 rows):**

- CreditScore
- Gender
- Tenure
- Balance (after removing the euro symbol)
- NumOfProducts
- IsActiveMember
- Exited

**Matched, apart from the 3 filled-in values:**

- Age (see step 6)

**Could not be verified against the messy file:**

- HasCrCard (see step 7)

**Conclusion:**

My cleaning matched the provided cleaned version 1:1, apart from the two items I could not verify myself (the 3 missing ages and the `HasCrCard` column). Both are documented above, and neither affects the main findings.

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
