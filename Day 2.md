# Day 2 – `WHERE` Clause and Filtering

## 1. Why Do We Need `WHERE`?

Imagine our `employees` table contains 1,000 employees.

But the interviewer asks:
- Find employees working in IT.
- Find employees whose salary is above ₹25,000.
- Find employees aged 24.
- Find employees earning exactly ₹30,000.

Do we need to display all 1,000 employees?

**No!** We use the `WHERE` clause to filter the required records.

### Syntax

```sql
SELECT column_name
FROM table_name
WHERE condition;
```

---

## 2. Practical Examples

### Example 1: Find employees whose salary is greater than 25000

```sql
SELECT *
FROM employees
WHERE salary > 25000;
```

**Expected result:** Priya, Ravi, Divya, Santhosh.

### Example 2: Find employees working in IT

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

**Expected result:** Arun, Priya, Santhosh.

### Example 3: Find employees whose age is 24

```sql
SELECT *
FROM employees
WHERE age = 24;
```

**Expected result:** Arun and Divya.

---

## 3. Logical Operators – `AND`, `OR`, `NOT`

These are essential for solving multiple-condition questions.

### `AND` Operator

Both conditions must be true.

**Question:** Find employees working in IT `AND` earning more than 25000.

```sql
SELECT *
FROM employees
WHERE department = 'IT'
  AND salary > 25000;
```

**Result:** Priya and Santhosh.

### `OR` Operator

At least one condition must be true.

**Question:** Find employees working in IT `OR` HR.

```sql
SELECT *
FROM employees
WHERE department = 'IT'
   OR department = 'HR';
```

**Result:** Arun, Kumar, Priya, Divya, and Santhosh.

### `NOT` Operator

Reverses a condition.

**Question:** Find employees who are `NOT` working in IT.

```sql
SELECT *
FROM employees
WHERE NOT department = 'IT';
```

**Result:** Kumar, Ravi, Divya, and Karthik.

---

## 4. More Useful Filtering Operators

### `BETWEEN`

Find employees earning between 20000 and 30000 (inclusive).

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 20000 AND 30000;
```

### `IN`

Find employees working in IT or HR.

```sql
SELECT *
FROM employees
WHERE department IN ('IT', 'HR');
```

### `NOT IN`

Find employees not working in IT or HR.

```sql
SELECT *
FROM employees
WHERE department NOT IN ('IT', 'HR');
```

### `LIKE`

Search for matching text patterns.

| Pattern | Meaning |
| :--- | :--- |
| `'A%'` | Starts with `A` |
| `'%a'` | Ends with `a` |
| `'%ar%'` | Contains `ar` |
| `'_a%'` | Second character is `a` |

**Example:**

```sql
SELECT *
FROM employees
WHERE name LIKE 'A%';
```

**Result:** Arun.

> **Tip:** PostgreSQL also provides `ILIKE` for case-insensitive matching.
