# Day 4 – Excel Lookup Functions

## Topics Covered

1. VLOOKUP
2. HLOOKUP
3. INDEX
4. MATCH
5. INDEX + MATCH
6. XLOOKUP – Concept and Syntax
7. Exact Match vs Approximate Match
8. Lookup Errors and Troubleshooting
9. IFERROR with Lookup Functions

---

## 1. VLOOKUP

### What is VLOOKUP?

VLOOKUP stands for Vertical Lookup.

It searches for a value in the first column of a selected table and returns a corresponding value from another column in the same row.

### Syntax

```excel
=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])
```

### Arguments

- `lookup_value` – Value to search for.
- `table_array` – Complete table range.
- `col_index_num` – Column number from which to return the result.
- `range_lookup` – FALSE for exact match, TRUE for approximate match.

### Example

Find the company of Data Analyst Trainee.

```excel
=VLOOKUP("Data Analyst Trainee",$A:$H,2,FALSE)
```

**Expected result:** JASP Labs

### Important Points

- VLOOKUP searches only in the first column of the selected range.
- It returns a value from a column to the right.
- It returns the first matching record when duplicates exist.
- Use `$` to lock ranges when copying formulas.

---

## 2. HLOOKUP

### What is HLOOKUP?

HLOOKUP stands for Horizontal Lookup.

It searches for a value in the first row of a table and returns a value from another row in the same column.

### Syntax

```excel
=HLOOKUP(lookup_value, table_array, row_index_num, [range_lookup])
```

### Arguments

- `lookup_value` – Value to search for.
- `table_array` – Complete table range.
- `row_index_num` – Row number from which to return the result.
- `range_lookup` – FALSE for exact match, TRUE for approximate match.

### Example

Suppose the horizontal table is in A1:C3:

```excel
=HLOOKUP("Database Developer",A1:C3,2,FALSE)
```

**Expected result:** Inventrax

### Important Points

- HLOOKUP searches in the first row.
- It returns a value from a row below the lookup row.
- Row index numbers are counted from the beginning of the selected range.

---

## 3. INDEX Function

### What is INDEX?

INDEX returns a value from a specific position within a selected range.

### Syntax

```excel
=INDEX(array, row_num, [column_num])
```

### Arguments

- `array` – Selected range.
- `row_num` – Position of the row.
- `column_num` – Position of the column.

### Example

```excel
=INDEX(A2:A6,3)
```

This returns the third value in the selected range.

**Expected result:** Database Developer (using the example list from practice).

### Important Point

INDEX returns a value based on its position in the selected range.

---

## 4. MATCH Function

### What is MATCH?

MATCH finds the position of a particular value within a selected range.

It returns the position, not the actual value.

### Syntax

```excel
=MATCH(lookup_value, lookup_array, [match_type])
```

### Arguments

- `lookup_value` – Value to search for.
- `lookup_array` – Range in which to search.
- `match_type` – Type of matching required.

### Match Types

| Match Type | Meaning |
|---|---|
| 0 | Exact match |
| 1 | Largest value less than or equal to lookup value; ascending sorted data |
| -1 | Smallest value greater than or equal to lookup value; descending sorted data |

### Example

```excel
=MATCH("Analyst",A2:A6,0)
```

Returns the position of Analyst in the selected range, if found.

---

## 5. INDEX + MATCH

### What is INDEX + MATCH?

INDEX + MATCH combines two functions to perform flexible lookups.

- MATCH finds the position of a value.
- INDEX returns the value at that position.

### Syntax

```excel
=INDEX(return_range,MATCH(lookup_value,lookup_range,0))
```

### Example

Find the company of Business Analyst.

```excel
=INDEX(B2:B100,MATCH("Business Analyst",A2:A100,0))
```

This searches for Business Analyst in column A and returns the corresponding company from column B.

### Advantages

- Can search in either direction.
- Does not require a fixed column index number.
- Useful when columns are inserted or rearranged.
- Works in Excel 2016.

---

## 6. XLOOKUP – Concept and Syntax

### What is XLOOKUP?

XLOOKUP is a modern lookup function used to search for a value and return its corresponding result.

### Syntax

```excel
=XLOOKUP(lookup_value, lookup_array, return_array)
```

### Example

```excel
=XLOOKUP("Business Analyst",A2:A100,B2:B100)
```

This searches for Business Analyst in column A and returns the corresponding company from column B.

### Advantages

- Supports left and right lookups.
- Uses separate lookup and return ranges.
- Exact match is the default.
- Can return a custom message when a value is missing.

### Excel Version Note

XLOOKUP is not supported in Excel 2016.

I learned its concept and syntax. INDEX + MATCH can be used as an alternative for many lookup tasks in Excel 2016.

---

## 7. Exact Match vs Approximate Match

### Exact Match

Exact match searches for the exact lookup value.

For VLOOKUP and HLOOKUP, use FALSE or 0.

Example:

```excel
=VLOOKUP("Business Analyst",$A:$H,2,FALSE)
```

### Approximate Match

Approximate match searches for the closest appropriate value.

For VLOOKUP and HLOOKUP, use TRUE or 1.

Example:

```excel
=VLOOKUP(75,A2:B10,2,TRUE)
```

For approximate VLOOKUP, the first column should be sorted in ascending order.

### Difference

| Exact Match | Approximate Match |
|---|---|
| FALSE or 0 | TRUE or 1 |
| Looks for an exact value | Finds an appropriate approximate value |
| Useful for job titles and names | Useful for score bands and salary ranges |

---

## 8. Lookup Errors and Troubleshooting

### Common Lookup Errors

| Error | Meaning | Possible Reason |
|---|---|---|
| #N/A | Value not available | Lookup value not found |
| #REF! | Invalid reference | Column index exceeds selected range |
| #VALUE! | Invalid value | Incorrect argument or value type |

### Example 1: #N/A

```excel
=VLOOKUP("Data Analyst Manager",$A:$H,2,FALSE)
```

If the job title does not exist, Excel returns #N/A.

**Solution:** Check spelling, spaces and whether the value exists.

### Example 2: #REF!

```excel
=VLOOKUP("Data Analyst Trainee",$A:$H,10,FALSE)
```

The selected range A:H has only eight columns, but the formula requests column 10.

**Solution:** Use a valid column index.

### Example 3: Wrong Result

```excel
=VLOOKUP("Data Analyst Trainee",$A:$H,3,FALSE)
```

This returns the Location instead of the Company.

**Solution:** Check the column index number.

---

## 9. IFERROR with Lookup Functions

IFERROR helps display a custom message instead of an Excel error.

### Syntax

```excel
=IFERROR(value,value_if_error)
```

### Example

```excel
=IFERROR(VLOOKUP("Data Analyst Manager",$A:$H,2,FALSE),"Not Found")
```

**Result:** Not Found

### Benefits

- Makes reports easier to read.
- Avoids displaying unwanted errors.
- Helps create cleaner dashboards and reports.

---

## Day 4 – What I Practised

- VLOOKUP for finding company names, locations, experience, skills and job details.
- HLOOKUP using a horizontal table.
- INDEX for retrieving values by position.
- MATCH for finding the position of a value.
- INDEX + MATCH for flexible lookups.
- XLOOKUP concept and syntax.
- Exact and approximate matching.
- Identifying #N/A and #REF! errors.
- Using IFERROR with VLOOKUP.
- Troubleshooting incorrect lookup results.

## Key Learning

Lookup functions are important for retrieving and combining information from datasets. These functions help Data Analysts work with large datasets more efficiently.

**Day 4 – Lookup Functions: Completed.**
