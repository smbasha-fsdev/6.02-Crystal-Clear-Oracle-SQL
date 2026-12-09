# 10-NOT-BETWEEN-Operator

## 1. What is NOT BETWEEN?

`NOT BETWEEN` is used when we want to find values **outside a particular range**.

In very simple words:

> **NOT BETWEEN means: "Is the value below the starting value or above the ending value?"**

For example:

```text
10 ----------- 20
      ↑
  NOT BETWEEN
```

If we ask whether `25` is NOT BETWEEN `10` and `20`, the answer is **Yes**.

If we ask whether `15` is NOT BETWEEN `10` and `20`, the answer is **No**.

---

# 2. Syntax

```sql
SELECT column_name
FROM table_name
WHERE column_name NOT BETWEEN lower_value AND higher_value;
```

### Remember the order

```text
NOT BETWEEN
      ↓
Starting value
      ↓
     AND
      ↓
Ending value
```

Example:

```sql
salary NOT BETWEEN 20000 AND 40000
```

means:

```sql
salary < 20000
OR
salary > 40000
```

**Important:** `BETWEEN` includes both boundary values. Therefore, `NOT BETWEEN` excludes both boundary values from its result.

```text
20000 → excluded
30000 → excluded
40000 → excluded
```

Values below `20000` or above `40000` are selected.

---

# 3. Why do we use NOT BETWEEN?

Suppose we want employees whose salary is **not in the range ₹20,000 to ₹40,000**.

We can write:

```sql
WHERE salary < 20000
OR salary > 40000
```

Instead, we can write the same range condition more simply:

```sql
WHERE salary NOT BETWEEN 20000 AND 40000
```

It is easier to read when we want values outside a range.

---

# 4. Question 1

### Question

**Write a query to display the employee ID, first name and salary of employees whose salary is NOT between 12000 and 36000.**

### Answer / Query

```sql
SELECT emp_id, f_name, salary
FROM emp
WHERE salary NOT BETWEEN 12000 AND 36000;
```

### Explanation

Oracle checks the `SALARY` of every employee in the `EMP` table.

The condition:

```sql
salary NOT BETWEEN 12000 AND 36000
```

means:

```sql
salary < 12000
OR
salary > 36000
```

### Expected output

| EMP_ID | F_NAME | SALARY |
| -----: | ------ | -----: |
| 2 | Prabhakaran | 45000 |
| 3 | DEEP | 55000 |
| 7 | Shashi | 85000 |
| 10 | Adam | 53000 |
| 11 | Meghana | 53000 |
| 13 | Braven | 45500 |
| 14 | Mamatha | 46000 |
| 17 | Pankaj | 39500 |
| 20 | Jinnath | 9500 |

### What is happening?

```text
EMP
 ↓
Take EMP_ID, F_NAME and SALARY
 ↓
Check each employee's SALARY
 ↓
Is SALARY below 12000 or above 36000?
 ↓
Yes → Display the employee
No  → Do not display the employee
```

---

# 5. Question 2

### Question

**Write a query to display employee ID, first name and commission percentage where commission percentage is NOT between 0.5 and 1.2.**

### Answer / Query

```sql
SELECT emp_id, f_name, commission_pct
FROM emp
WHERE commission_pct NOT BETWEEN 0.5 AND 1.2;
```

### Expected output

| EMP_ID | F_NAME | COMMISSION_PCT |
| -----: | ------ | --------------: |
| 5 | John | 1.5 |
| 12 | Madavan | 0.3 |
| 13 | Braven | 0.2 |
| 14 | Mamatha | 0.2 |
| 15 | Savitha | 0.15 |

### Explanation

The condition selects commission percentages below `0.5` or above `1.2`.

The values `0.5` and `1.2` are boundary values, so they are excluded. Rows where `COMMISSION_PCT` is `NULL` are also not returned because a comparison with `NULL` evaluates to UNKNOWN.

---

# 6. Question 3

### Question

**Write a query to display grade and low salary where low salary is NOT between 2000 and 40000.**

### Answer / Query

```sql
SELECT grade, low_sal
FROM j_grade
WHERE low_sal NOT BETWEEN 2000 AND 40000;
```

### Expected output

| GRADE | LOW_SAL |
| ----- | ------: |
| D | 1001 |
| I | 45001 |
| J | 55001 |

### Explanation

Oracle checks each `LOW_SAL` value in `J_GRADE` and returns values below `2000` or above `40000`.

Rows with `LOW_SAL` values from `2000` through `40000` are excluded. Grade `D` is below the range, while grades `I` and `J` are above it.

---

# 7. Understanding NOT BETWEEN Visually

For:

```sql
salary NOT BETWEEN 20000 AND 40000
```

think:

```text
Below range       Included range        Above range
     ↓                  ↓                    ↓
---- 19999 | 20000 ================= 40000 | 40001 ----
   INCLUDED       NOT INCLUDED          INCLUDED
```

Everything below `20000` and above `40000` is selected. The boundary values `20000` and `40000` are not selected.

---

# 8. NOT BETWEEN vs BETWEEN

| `BETWEEN` | `NOT BETWEEN` |
| --------- | ------------- |
| Selects values inside the range | Selects values outside the range |
| Includes both boundary values | Excludes both boundary values |
| `salary BETWEEN 20000 AND 40000` | `salary NOT BETWEEN 20000 AND 40000` |
| Equivalent to `>=` and `<=` | Equivalent to `<` or `>` |

---

# 9. NOT BETWEEN vs Relational Operators

These conditions are logically equivalent for ordinary non-NULL numeric values.

### Using NOT BETWEEN

```sql
WHERE salary NOT BETWEEN 20000 AND 40000;
```

### Using relational operators

```sql
WHERE salary < 20000
   OR salary > 40000;
```

Both conditions select salaries outside the inclusive range.

---

# 10. Important Point: NULL Values

A comparison involving `NULL` does not return TRUE or FALSE; it returns UNKNOWN.

For example:

```sql
SELECT emp_id, f_name, commission_pct
FROM emp
WHERE commission_pct NOT BETWEEN 0.5 AND 1.2;
```

Employees whose `COMMISSION_PCT` is `NULL` are not returned by this condition.

If we want to include those employees too, we must write an additional condition:

```sql
SELECT emp_id, f_name, commission_pct
FROM emp
WHERE commission_pct NOT BETWEEN 0.5 AND 1.2
   OR commission_pct IS NULL;
```

---

# 11. Common Mistakes

### Mistake 1 — Thinking the boundary values are included

```sql
salary NOT BETWEEN 10000 AND 20000
```

This does **not** include `10000` or `20000`. Both boundary values are excluded.

### Mistake 2 — Using AND instead of OR in the equivalent condition

Incorrect:

```sql
salary < 20000
AND salary > 40000
```

A value cannot normally be both below `20000` and above `40000` at the same time.

Correct:

```sql
salary < 20000
OR salary > 40000
```

### Mistake 3 — Forgetting NULL

`NOT BETWEEN` does not automatically include NULL values. Use `IS NULL` separately when required.

---

# 12. Important Rules

### Rule 1

`NOT BETWEEN` is used with a range condition in the `WHERE` clause.

```sql
WHERE column_name NOT BETWEEN lower_value AND higher_value
```

### Rule 2

It returns values outside the range.

### Rule 3

Both range boundaries are excluded from the result.

### Rule 4

The equivalent condition uses `OR`:

```sql
column_name < lower_value
OR column_name > higher_value
```

### Rule 5

NULL values are not selected unless `IS NULL` is added separately.

---

# 13. Interview Questions

### Q1. What is NOT BETWEEN?

**Answer:**

> `NOT BETWEEN` is an SQL operator used to select values that fall outside a specified range.

### Q2. What is the syntax of NOT BETWEEN?

**Answer:**

```sql
column_name NOT BETWEEN lower_value AND higher_value
```

### Q3. Does NOT BETWEEN include the boundary values?

**Answer:**

> No. It excludes both boundary values because `BETWEEN` includes them and `NOT BETWEEN` returns the opposite condition.

### Q4. What is the equivalent condition for NOT BETWEEN?

**Answer:**

```sql
column_name < lower_value
OR column_name > higher_value
```

### Q5. What is the difference between BETWEEN and NOT BETWEEN?

**Answer:**

> `BETWEEN` selects values within an inclusive range, whereas `NOT BETWEEN` selects values outside that range.

### Q6. Does NOT BETWEEN return rows where the tested column is NULL?

**Answer:**

> No. A comparison with NULL evaluates to UNKNOWN. Use `OR column_name IS NULL` when NULL rows must also be included.

---

# 14. Interview-Ready Answer

> **NOT BETWEEN is an SQL operator used to retrieve values outside a specified range. For example, `salary NOT BETWEEN 20000 AND 40000` is equivalent to `salary < 20000 OR salary > 40000`. The lower and upper boundary values are excluded, and NULL values are not returned unless handled separately with `IS NULL`.**
