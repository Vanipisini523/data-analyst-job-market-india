# Day 3 – Excel Logical Functions & Data Management

## Overview

On Day 3, I practised logical functions and data management techniques in Microsoft Excel using my Data Analyst Job Market dataset.

**Topics Covered:**
1. IF Function
2. Nested IF
3. IFS Function
4. AND Function
5. OR Function
6. IF with AND and OR
7. IFERROR Function
8. Conditional Formatting
9. Find & Replace
10. Remove Duplicates

---

## 1. IF Function

The IF function checks a condition and returns one value if TRUE and another value if FALSE.

**Syntax:**
```excel
=IF(logical_test, value_if_true, value_if_false)
```

**Practical Example:**

```excel
=IF(I2="Yes","SQL Available","SQL Not Mentioned")
```

This checks whether SQL is available in a job posting.

## 2. Nested IF

Nested IF means using one IF function inside another IF function to check multiple conditions.

**Syntax:**
```excel
=IF(condition1,result1,IF(condition2,result2,default_result))
```

**Practical Example:**

```excel
=IF(I2="Yes",IF(J2="Yes","Both Skills","SQL Only"),IF(J2="Yes","Python Only","Neither"))
```

This classifies job postings based on SQL and Python requirements.

## 3. IFS Function

The IFS function checks multiple conditions and returns the result for the first TRUE condition.

**Syntax:**
```excel
=IFS(condition1,result1,condition2,result2,TRUE,default_result)
```

**Practical Example:**
```excel
=IFS(C2="Hyderabad","Hyderabad",C2="Bengaluru","Bengaluru",C2="Visakhapatnam","Visakhapatnam",TRUE,"Other")
```

**Important:** IFS is not supported in Excel 2016. I practised its logic using Nested IF as an alternative.

## 4. AND Function

AND checks whether all given conditions are TRUE.

**Syntax:**
```excel
=AND(condition1,condition2)
```

**Practical Example:**
```excel
=AND(I2="Yes",K2="Yes")
```

Returns TRUE only when both SQL and Python are marked Yes.

## 5. OR Function

OR checks whether at least one condition is TRUE.

**Syntax:**
```excel
=OR(condition1,condition2)
```

**Practical Example:**
```excel
=OR(M2="Yes",N2="Yes")
```

Returns TRUE if either Excel or Power BI is marked Yes.

## 6. IF with AND and OR

These functions can be combined to make decisions based on multiple conditions.

**IF + AND Example:**
```excel
=IF(AND(I2="Yes",K2="Yes"),"Qualified","Not Qualified")
```

**IF + OR Example:**
```excel
=IF(OR(M2="Yes",N2="Yes"),"Skill Available","No Skill")
```

## 7. IFERROR Function

IFERROR handles formula errors by displaying a specified result instead of an error message.

**Syntax:**
```excel
=IFERROR(value,value_if_error)
```

**Practical Example:**
```excel
=IFERROR(SEARCH("Power BI",F2),"Not Mentioned")
```

This searches for Power BI in the Skills Mentioned column and displays its position. If it is not found, Excel displays "Not Mentioned".

---

## 8. Conditional Formatting

Conditional Formatting automatically changes cell formatting based on specified conditions.

**Practical Exercises:**

- Highlighted Yes values in the Has_SQL column in green.
- Highlighted No values in the Has_SQL column in red.
- Highlighted blank Salary cells in yellow.
- Highlighted duplicate Company names.

**Learning:** Conditional Formatting helps identify patterns, missing values and repeated entries quickly.

## 9. Find & Replace

Find & Replace helps locate specific text and replace it with another value.

**Shortcuts:**
- Ctrl + F – Find
- Ctrl + H – Find and Replace

**Practical Exercises:**

- Replaced `On-site` with `Onsite` in the Job Type column.
- Searched for `Data Analyst` and found 22 matching cells.

## 10. Remove Duplicates

Remove Duplicates identifies and removes repeated records from a selected dataset.

**Steps:**

1. Created a backup copy of the worksheet.
2. Selected the original dataset columns.
3. Opened Data → Remove Duplicates.
4. Selected My data has headers.
5. Selected all original data columns.
6. Removed completely identical records.

**Important Learning:**

Repeated company names or job titles do not automatically mean duplicate records. Records should be checked using all relevant columns before removing them.

---

## Key Learnings

- Used IF and Nested IF to classify job postings.
- Practised AND and OR for multiple-condition checks.
- Understood IFS and its Excel 2016 compatibility limitation.
- Used IFERROR to handle formula errors.
- Applied Conditional Formatting to identify important data patterns.
- Used Find & Replace to standardize job types.
- Practised removing duplicate records safely.

## Day 3 Status

**Completed:** Logical Functions & Data Management

**Tools Used:** Microsoft Excel

**Dataset:** Data Analyst Job Market Dataset

**Next:** Day 4 – Lookup Functions (VLOOKUP, HLOOKUP, XLOOKUP, INDEX and MATCH).
