# Excel Practice – Pivot Tables

## Topics Learned

1. Introduction to Pivot Tables
2. Creating Pivot Tables
3. Understanding Pivot Table Fields
4. Summarizing Data Using Pivot Tables
5. Grouping Data Using Helper Columns
6. Analysing Job Market Data

---

## 1. What is a Pivot Table?

A Pivot Table is an Excel feature used to summarize, organize and analyse large amounts of data.

It helps Data Analysts understand data without manually calculating every result.

### Uses of Pivot Tables

- Count job postings by company.
- Analyse job postings by location.
- Summarize experience categories.
- Compare different groups of data.
- Identify patterns and trends.

---

## 2. Creating a Pivot Table

### Steps

1. Open the dataset in Excel.
2. Select any cell inside the dataset.
3. Go to **Insert → PivotTable**.
4. Check the selected table or range.
5. Select **New Worksheet**.
6. Click OK.
7. Use the PivotTable Fields panel to arrange fields.

---

## 3. Understanding Pivot Table Fields

A Pivot Table contains four main areas.

| Area | Purpose |
|---|---|
| Filters | Filters the entire Pivot Table |
| Columns | Displays categories horizontally |
| Rows | Displays categories vertically |
| Values | Performs calculations such as Count, Sum and Average |

### Example

To find the number of job postings by location:

- Rows → Location
- Values → Job Title
- Value Field Settings → Count

This displays the number of job postings in each location.

---

## 4. Summarizing Data Using Pivot Tables

Pivot Tables can summarize data using different calculations.

### Common Calculations

| Calculation | Purpose |
|---|---|
| Count | Counts records or non-empty values |
| Sum | Adds numeric values |
| Average | Calculates the average |
| Max | Finds the highest value |
| Min | Finds the lowest value |

### Practical 1: Job Postings by Location

**Field arrangement:**

- Rows → Location
- Values → Job Title
- Calculation → Count

**My result:**

| Location | Job Count |
|---|---:|
| Ameerpet, Hyderabad | 1 |
| Bengaluru | 12 |
| Hyderabad | 11 |
| Madhapur, Hyderabad | 1 |
| Visakhapatnam | 10 |
| Visakhapatnam (Duvvada) | 1 |
| **Grand Total** | **36** |

### Practical 2: Job Postings by Company

**Field arrangement:**

- Rows → Company
- Values → Job Title
- Calculation → Count

Examples from my result:

| Company | Job Count |
|---|---:|
| JASP Labs | 2 |
| Tata Consultancy Services | 2 |
| Other listed companies | Mostly 1 each |
| **Grand Total** | **36** |

### Important Observation

Some records contain blank values in the source fields. Pivot Tables display these as `(blank)`.

Missing values should be investigated before deciding whether to correct or remove them.

---

## 5. Grouping Data Using Helper Columns

### What is Grouping?

Grouping means combining related categories into larger categories to make data easier to analyse.

Excel supports grouping of text items, numeric values and dates in Pivot Tables.

### Issue Faced During Practice

I tried to group the following Experience Required categories directly using **PivotTable Analyze → Group Selection**:

- 0-1 yrs
- 0-1 yrs (fresher)
- 0-1 yrs (intern)
- 0-2 yrs

Excel displayed the error:

`Cannot group that selection.`

### Solution: Creating a Helper Column

Instead of grouping the text categories directly, I created a new column called `Experience Group` in my original dataset.

I used the following formula:

```excel
=IF(OR(D2="0-1 yrs",D2="0-1 yrs (fresher)",D2="0-1 yrs (intern)",D2="0-2 yrs"),"Entry Level","Other Experience")
```

### Formula Explanation

- `IF` checks a condition and returns a result.
- `OR` checks whether at least one condition is TRUE.
- Matching experience categories are classified as `Entry Level`.
- Other categories are classified as `Other Experience`.

### Practical Steps

1. Add a new column named `Experience Group`.
2. Enter the IF and OR formula in the first data row.
3. Fill the formula down for all records.
4. Return to the Pivot Table.
5. Right-click and select Refresh.
6. Remove `Experience Required` from Rows.
7. Add `Experience Group` to Rows.
8. Keep `Job Title` in Values with Count calculation.

### Final Result

| Experience Group | Job Count |
|---|---:|
| Entry Level | 24 |
| Other Experience | 12 |
| **Grand Total** | **36** |

This helped me summarize 36 job postings into two experience categories.

---

## 6. Important Concepts Learned

- Pivot Tables help summarize large datasets quickly.
- Rows and Columns organize data into categories.
- Values perform calculations on selected fields.
- Count helps calculate the number of records.
- Grand Total displays the overall result.
- Refresh updates the Pivot Table after changes to the source data.
- Helper columns can standardize categories before analysis.
- IF and OR can be combined to classify records.
- Blank values should be investigated rather than automatically deleted.

---

## Practical Learning Summary

Using my Job Market dataset, I practised:

- Creating Pivot Tables.
- Analysing job postings by location.
- Analysing job postings by company.
- Counting job postings using Count of Job Title.
- Understanding Rows, Columns, Values and Filters.
- Identifying blank categories.
- Creating an Experience Group helper column.
- Categorizing job experience using IF and OR.
- Refreshing Pivot Tables after updating the source data.
- Summarizing 36 job postings into experience groups.

## Key Takeaway

Pivot Tables help Data Analysts summarize and understand datasets efficiently. Combining Pivot Tables with helper columns and logical functions makes data analysis more flexible and meaningful.

**Status: Pivot Table fundamentals, summarization and helper-column-based grouping practised.**
