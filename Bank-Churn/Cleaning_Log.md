# Data Cleaning Log

This document explains how the original dataset was cleaned and prepared for the Bank Customer Churn Analysis.

It covers the issues found in the original Excel file, the changes made, and why each step was necessary.

The goal was to prepare one consistent dataset that could be used for PivotTables, calculations, and the interactive dashboard.

---

## A. Original Dataset

The original file was `Bank_Churn_Messy.xlsx`, which contained two separate worksheets.

| Worksheet | Rows | Columns |
|---|---:|---:|
| Customer_Info | 10,001 | 8 |
| Account_Info | 10,002 | 7 |

The customer information and account information were stored separately.

There were also duplicate records, inconsistent country names, text-formatted numerical values, and some missing or placeholder values.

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

## B. Cleaning Process

### 1. Removed Duplicate Records

**Issue found:**

There were duplicate records in both worksheets.

- `Customer_Info` contained 1 exact duplicate row (CustomerId 15628319).
- `Account_Info` contained 2 exact duplicate rows (CustomerId 15634602 and 15628319).

**What I did:**

Removed all 3 duplicate rows.

**Why:**

Each customer should appear only once in the dataset.

If duplicate records were left in place, some customers could be counted more than once, affecting customer totals and churn calculations.

**Rows affected:** 3

**Importance:** Essential

### 2. Combined the Two Worksheets

**Issue found:**

Customer information and account information were stored in separate worksheets.

The `Customer_Info` worksheet contained customer details, while `Account_Info` contained account-related information, including the `Exited` field.

**What I did:**

Combined the two worksheets using `CustomerId` as the matching field.

All 10,000 customer IDs matched one-to-one.

The `Tenure` column appeared in both worksheets with identical values, so I kept only one copy.

**Why:**

The analysis required customer information and churn status to be available in the same row.

Combining the worksheets made it possible to compare churn rates across different customer characteristics using PivotTables.

**Rows affected:** 10,000

**Importance:** Essential

### 3. Standardised Geography Values

**Issue found:**

France was represented using three different values:

| Original Value | Customer Count |
|---|---:|
| France | 1,741 |
| French | 1,655 |
| FRA | 1,618 |

These values referred to the same country but were treated as separate categories.

**What I did:**

Changed `French` and `FRA` to `France`.

The final country counts were:

| Country | Customers |
|---|---:|
| France | 5,014 |
| Germany | 2,509 |
| Spain | 2,477 |
| **Total** | **10,000** |

**Why:**

Without standardising these values, Excel PivotTables would treat them as different countries.

This would split France into three groups and produce misleading comparisons.

**Rows affected:** 3,273

**Importance:** Essential

### 4. Fixed the Balance Data Type

**Issue found:**

The `Balance` column was stored as text because the values included a euro symbol.

For example:

`€83807.86`

**What I did:**

Removed the euro symbol and converted the values into numbers.

**Why:**

Text-formatted values cannot be properly used for numerical calculations such as sums and averages.

Although the final dashboard does not use Balance, converting it into a numerical field made the dataset cleaner and easier to work with.

**Rows affected:** 10,000

**Importance:** Good practice

### 5. Checked Missing and Placeholder Values

**Issue found:**

Three customers (IDs 15728693, 15580203, and 15756954) had blank `Surname` values.

Their `EstimatedSalary` values were also recorded as `-€999999`, which was a placeholder rather than an actual salary.

The `Age` values for these customers were already present.

**What I did:**

Left the missing Surname values and placeholder salaries unchanged because both columns were removed later.

**Why:**

Neither column was needed for the churn analysis.

Removing them avoided inventing missing information or using placeholder values in calculations.

**Rows affected:** 3

**Importance:** Good practice

### 6. Removed Surname and EstimatedSalary

**Issue found:**

Neither column was needed for the analysis.

- `Surname` contained 3 blank values.
- `EstimatedSalary` contained 3 placeholder values (`-€999999`) and was stored as text with a euro symbol.

**What I did:**

Removed both columns from the cleaned dataset.

**Why:**

**Surname**

Surname was not relevant to the churn comparisons.

`CustomerId` was already available and uniquely identified every customer, so keeping Surname was unnecessary.

Removing it also avoided including unnecessary personal information in the public GitHub repository.

**EstimatedSalary**

EstimatedSalary was not used in the analysis or dashboard.

Since it also contained placeholder values and required additional cleaning, I decided to remove it.

**Columns removed:** 2

**Importance:** Good practice

---

## C. Final Data Preparation

### 7. Converted Age into Whole Numbers

**Issue found:**

The `Age` column contained decimal values, such as `42.0`.

**What I did:**

Converted the values into whole numbers.

**Why:**

Age is represented in whole years in this dataset.

This made the column easier to read and work with.

The age groupings would have worked with decimal values as well, so this was mainly a formatting improvement.

**Rows affected:** 10,000

**Importance:** Optional

### 8. Prepared the Exited Column

**Issue found:**

The original `Exited` column used numerical values:

- `1` = Customer left.
- `0` = Customer stayed.

**What I did:**

Created readable `Yes` and `No` values for the `Exited` field.

I also kept a separate numerical column named `Exited_numeric`.

- `1` = Churned.
- `0` = Stayed.

**Why:**

The `Yes` and `No` values make the data easier to read and filter in Excel.

The numerical copy is used for calculating churn rates.

Churn rate is calculated as:

**Churned customers ÷ Total customers in the group**

**Rows affected:** 10,000

**Importance:** Keeping `Exited_numeric` was essential for the calculations. The `Yes` and `No` labels were added for readability.

### 9. Added Helper Columns

**Issue found:**

Some customer information, such as age and credit score, contained too many individual values to make comparisons easy.

Additional columns were also needed to support the PivotTable calculations.

**What I did:**

Added the following helper columns:

| Helper Column | Purpose |
|---|---|
| `Count` | Assigns a value of 1 to each customer to support customer counts and PivotTable calculations. |
| `Credit Score Bracket` | Groups credit scores into ranges, starting from 350–449 through 750–850. |
| `Age Bracket` | Groups customers into 10-year age ranges, starting from 18–27. |

**Why:**

Grouping ages and credit scores makes it easier to compare customer segments without having to examine every individual value.

The `Count` column also supports the calculated churn rate in the PivotTables.

**Rows affected:** 10,000

**Importance:** The brackets were needed for the grouped charts. The Count column was added as a supporting calculation field.

### 10. Checked the Remaining Fields

**Issue found:**

After cleaning the dataset, I checked the remaining columns for possible inconsistencies.

**What I checked:**

| Field | Check |
|---|---|
| Text fields | Checked for extra spaces. |
| Gender | Confirmed that the values were limited to Male and Female. |
| CreditScore | Checked the values against the range of 350–850. |
| Tenure | Checked the values against the range of 0–10. |
| Age | Checked the values against the range of 18–92. |
| Missing values | Confirmed that no missing values remained. |

**What I found:**

No additional issues were identified during these checks.

**Why:**

This helped ensure that the remaining fields were consistent before creating the PivotTables and dashboard.

**Importance:** Essential

---

## D. Final Result

After completing the cleaning process, the dataset contained:

| Description | Final Result |
|---|---:|
| Total rows | 10,000 |
| Unique customers | 10,000 |
| Missing values | 0 |
| Churned customers | 2,037 |
| Overall churn rate | 20.37% |
| Countries | 3 |

The final dataset was saved in a single worksheet named `Bank_Churn`.

It was then used for the PivotTables, formula cross-checks, and Excel dashboard.

---

## E. Final Data Check

After removing duplicates and combining the two worksheets, I checked the cleaned data against the original file.

The following fields matched the original records:

- CreditScore
- Gender
- Tenure
- Balance
- NumOfProducts
- IsActiveMember
- Exited

The comparison confirmed that the cleaning process did not change the actual values in these fields.

The changes were limited to removing duplicate records, combining the worksheets, standardising inconsistent values, removing unused columns, and preparing the data for analysis.

The final result was a cleaner dataset with 10,000 unique customers and no missing values, ready for the churn analysis.
