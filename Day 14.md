# Day 14/20 – SQL Set Operators

> **Level:** Intermediate to Advanced  
> **Goal:** Day 13-la CTE kathukittom. Innaiku `UNION`, `UNION ALL`, `INTERSECT`, and `EXCEPT` learn pannuvom. Set operators are used to combine or compare the results of two or more `SELECT` queries.

---

## 1. Sample Tables

Let's create two tables:

### Table 1 – `employees_2025`

| id | name |
| :--- | :--- |
| 101 | Arun |
| 102 | Kumar |
| 103 | Priya |
| 104 | Ravi |

### Table 2 – `employees_2026`

| id | name |
| :--- | :--- |
| 103 | Priya |
| 104 | Ravi |
| 105 | Divya |
| 106 | Santhosh |

Notice **Priya** and **Ravi** are present in both tables.

---

## 2. `UNION`

> **Removes duplicates**

`UNION` combines the results of two `SELECT` queries and removes duplicate rows.

```sql
SELECT name FROM employees_2025
UNION
SELECT name FROM employees_2026;
```

**Output:**

| name |
| :--- |
| Arun |
| Kumar |
| Priya |
| Ravi |
| Divya |
| Santhosh |

Priya and Ravi appear only once.

> **Remember:** `UNION` = Combine + Remove duplicates.

---

## 3. `UNION ALL`

> **Keeps duplicates**

`UNION ALL` combines the results without removing duplicate rows.

```sql
SELECT name FROM employees_2025
UNION ALL
SELECT name FROM employees_2026;
```

**Output** *(8 rows)*:

| name |
| :--- |
| Arun |
| Kumar |
| Priya |
| Ravi |
| Priya |
| Ravi |
| Divya |
| Santhosh |

Priya and Ravi appear twice.

> **Interview point:** `UNION ALL` can be more efficient because it doesn't need duplicate elimination.

---

## 4. `INTERSECT`

`INTERSECT` returns only the **common rows** in both query results.

```sql
SELECT name FROM employees_2025
INTERSECT
SELECT name FROM employees_2026;
```

**Output:**

| name |
| :--- |
| Priya |
| Ravi |

Only common employees are returned.

> **Remember:** `INTERSECT` = Common records.

---

## 5. `EXCEPT`

`EXCEPT` returns rows from the first query that are **not** present in the second query.

```sql
SELECT name FROM employees_2025
EXCEPT
SELECT name FROM employees_2026;
```

**Output:**

| name |
| :--- |
| Arun |
| Kumar |

> **Remember:** `EXCEPT` = First query minus second query. **Order is important!**

```sql
SELECT name FROM employees_2026
EXCEPT
SELECT name FROM employees_2025;
```

**Output:** Divya, Santhosh.

---

## 6. Comparison of All Four

| Operator | Result |
| :--- | :--- |
| **`UNION`** | Combines, removes duplicates |
| **`UNION ALL`** | Combines, keeps duplicates |
| **`INTERSECT`** | Common rows |
| **`EXCEPT`** | Rows in first query but not second |

---

## 7. Important Rules of Set Operators

Both `SELECT` statements should have:
1. **Same number of columns.**
2. **Corresponding columns with compatible data types.**
3. **Matching column positions.**

### ✅ Valid Query

```sql
SELECT id, name FROM employees_2025
UNION
SELECT id, name FROM employees_2026;
```

### ❌ Invalid Query

```sql
SELECT id, name FROM employees_2025
UNION
SELECT name FROM employees_2026;
```

**Reason:** First `SELECT` returns 2 columns; second returns 1.

> **Important:** The output column names generally come from the first `SELECT`.

---

## 8. `ORDER BY` with `UNION`

To sort the combined result, put `ORDER BY` at the end:

```sql
SELECT name FROM employees_2025
UNION
SELECT name FROM employees_2026
ORDER BY name ASC;
```

Don't put `ORDER BY` between the two `SELECT` statements unless you're using a properly structured subquery or parentheses for a specific purpose.

---

## 9. Real-World Example

Suppose an e-commerce application has:
- `online_customers`
- `store_customers`

### Get all unique customers from both sources

```sql
SELECT customer_name
FROM online_customers

UNION

SELECT customer_name
FROM store_customers;
```

### Find customers who exist in both sources

```sql
SELECT customer_name
FROM online_customers

INTERSECT

SELECT customer_name
FROM store_customers;
```

### Find online customers who are not in store customers

```sql
SELECT customer_name
FROM online_customers

EXCEPT

SELECT customer_name
FROM store_customers;
```

---

## 10. Interview Questions

### Q1. What is the difference between `UNION` and `UNION ALL`?

**Answer:** `UNION` removes duplicate records, whereas `UNION ALL` keeps duplicate records.

### Q2. What is `INTERSECT`?

**Answer:** `INTERSECT` returns common records from two `SELECT` query results.

### Q3. What is `EXCEPT`?

**Answer:** `EXCEPT` returns records from the first query that are not present in the second query.

### Q4. Can we use `ORDER BY` with `UNION`?

**Answer:** Yes. We can apply `ORDER BY` to the combined result at the end.

### Q5. Can `UNION` combine tables with different column names?

**Answer:** Yes, provided the `SELECT` statements return the same number of columns with compatible data types. Column names don't have to match.
