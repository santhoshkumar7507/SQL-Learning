# Day 3 – `DISTINCT`, `ORDER BY`, `LIMIT`, and `OFFSET`

> **Today's target:** Learn how to remove duplicate records, sort results, and control how many records are displayed.

---

## 1. `DISTINCT` – Remove Duplicate Values

Imagine your `employees` table contains:

| id | name | department |
| :--- | :--- | :--- |
| 101 | Arun | IT |
| 102 | Kumar | HR |
| 103 | Priya | IT |
| 104 | Ravi | Finance |
| 105 | Divya | HR |
| 106 | Santhosh | IT |

**Question:** Display all unique departments.

```sql
SELECT DISTINCT department
FROM employees;
```

**Output:**

| department |
| :--- |
| IT |
| HR |
| Finance |

---

## 2. `ORDER BY` – Sort Records

Suppose the interviewer asks:
- Display employees in ascending salary order.
- Display employees in descending salary order.
- Display employees alphabetically.

We use `ORDER BY`.

### Syntax

```sql
SELECT *
FROM employees
ORDER BY column_name ASC;
```

### `ASC` – Ascending Order

```sql
SELECT *
FROM employees
ORDER BY salary ASC;
```

**Output** *(assuming the sample salaries from our earlier lesson)*:

| Name | Salary |
| :--- | :--- |
| Karthik | 18000 |
| Arun | 20000 |
| Kumar | 25000 |
| Ravi | 28000 |
| Priya | 30000 |
| Divya | 35000 |
| Santhosh | 40000 |

### `DESC` – Descending Order

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

Highest salary first.

### Remember

- **`ASC`** = Smallest to largest.
- **`DESC`** = Largest to smallest.
- **`ASC`** is the default if you don't specify the direction.

### Sort Using Multiple Columns

**Question:** Sort employees by department alphabetically and then by salary from highest to lowest within each department.

```sql
SELECT *
FROM employees
ORDER BY department ASC, salary DESC;
```

This is particularly useful in real projects.

---

## 3. `LIMIT` – Restrict the Number of Records

**Question:** Display only the top 3 highest-paid employees.

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

**Output:**

| Name | Salary |
| :--- | :--- |
| Santhosh | 40000 |
| Divya | 35000 |
| Priya | 30000 |

> **Important:** `LIMIT` without `ORDER BY` doesn't guarantee which records you'll receive.

---

## 4. `OFFSET` – Skip Records

Suppose you want to skip the first 2 employees and display the next 3 employees according to salary.

```sql
SELECT *
FROM employees
ORDER BY salary ASC
LIMIT 3 OFFSET 2;
```

**Output:**

| Name | Salary |
| :--- | :--- |
| Kumar | 25000 |
| Ravi | 28000 |
| Priya | 30000 |

> **Tanglish:**
> - **`LIMIT`** = Ethana records venum?
> - **`OFFSET`** = Starting-la ethana records skip pannanum?

### Real-World Example: Pagination

Imagine an e-commerce application with 100 products:
- **Page 1:** First 10 products.
- **Page 2:** Skip 10, show next 10.
- **Page 3:** Skip 20, show next 10.

```sql
-- Page 1
SELECT * FROM products LIMIT 10 OFFSET 0;

-- Page 2
SELECT * FROM products LIMIT 10 OFFSET 10;

-- Page 3
SELECT * FROM products LIMIT 10 OFFSET 20;
```

This is called **pagination**.

---

## 5. Combining All Concepts

Let's solve a real interview question.

**Question:** Find the top 3 highest-paid employees working in IT.

Think about the requirements:
1. **Required table:** `employees`
2. **Required condition:** `department = 'IT'`
3. **Sorting:** `salary` descending
4. **Number of records:** `3`

### Solution

```sql
SELECT *
FROM employees
WHERE department = 'IT'
ORDER BY salary DESC
LIMIT 3;
```

> **Tip:** This is how you should approach SQL problems: break the question into smaller requirements before writing the query.
