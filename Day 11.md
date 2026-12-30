# Day 11/20 – SQL Subqueries (Part 1)

> **Level:** Intermediate SQL  
> **Goal:** Innaiku namma SQL-la romba important concept **Subqueries** learn panna porom. `JOIN` use panni multiple tables connect pannom. Ippo oru SQL query-kulla innoru SQL query write panna kathukkaporom.

---

## 1. What is a Subquery?

A **subquery** is a SQL query written inside another SQL query.

### Simple Example

**Question:** Find employees who earn more than the company's average salary.

First, average salary find pannanum:

```sql
SELECT AVG(salary)
FROM employees;
```

**Result:** `28000`

Now employees earning above `28000`:

```sql
SELECT *
FROM employees
WHERE salary > 28000;
```

But rendu queries-a separate-a execute pannama, **one query-la** write pannalaam:

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

Idhudhaan **subquery**!

### Execution Concept

1. Inner query calculates the average salary.
2. Outer query gets employees whose salary is greater than that value.

---

## 2. Single-Row Subquery

A **single-row subquery** returns one value or one row.

### Example: Find the employee earning the highest salary

```sql
SELECT *
FROM employees
WHERE salary = (
    SELECT MAX(salary)
    FROM employees
);
```

Inner query:

```sql
SELECT MAX(salary)
FROM employees;
```

Returns one value: `40000`. Outer query returns **Santhosh**.

### Other Examples

Employees earning less than average salary:

```sql
SELECT name, salary
FROM employees
WHERE salary < (
    SELECT AVG(salary)
    FROM employees
);
```

Employees earning equal to minimum salary:

```sql
SELECT name, salary
FROM employees
WHERE salary = (
    SELECT MIN(salary)
    FROM employees
);
```

---

## 3. Multiple-Row Subquery – `IN`

The `IN` operator checks whether a value matches any value returned by the subquery.

**Question:** Find employees working in departments that have employees older than 25.

```sql
SELECT name, department
FROM employees
WHERE department IN (
    SELECT department
    FROM employees
    WHERE age > 25
);
```

Inner query returns departments: `Finance`, `IT`.  
Outer query finds all employees in those departments.

**Result:**

| name | department |
| :--- | :--- |
| Arun | IT |
| Priya | IT |
| Ravi | Finance |
| Santhosh | IT |
| Karthik | Finance |

> **Remember:**
> - **`=`** is useful when the subquery returns one value.
> - **`IN`** is useful when the subquery returns multiple values.

---

## 4. `NOT IN`

`NOT IN` returns records whose values are not present in the subquery result.

```sql
SELECT name, department
FROM employees
WHERE department NOT IN (
    SELECT department
    FROM employees
    WHERE age > 25
);
```

This excludes departments returned by the inner query.

> **Important interview point:** If a `NOT IN` subquery returns `NULL`, the comparison can produce unexpected results. For reliable exclusion, `NOT EXISTS` is often safer.

---

## 5. `ANY` Operator

`ANY` means the condition must be true for **at least one** value returned by the subquery.

```sql
SELECT name, salary
FROM employees
WHERE salary > ANY (
    SELECT salary
    FROM employees
    WHERE department = 'HR'
);
```

HR salaries are `25000` and `35000`.  
`salary > ANY` means salary greater than at least one of those values. In this case, salary greater than `25000` is enough.

---

## 6. `ALL` Operator

`ALL` means the condition must be true for **every** value returned by the subquery.

```sql
SELECT name, salary
FROM employees
WHERE salary > ALL (
    SELECT salary
    FROM employees
    WHERE department = 'HR'
);
```

HR salaries are `25000` and `35000`.  
`salary > ALL` means salary must be greater than both values. So salary must be above `35000`.

### `ANY` vs `ALL`

| `ANY` | `ALL` |
| :--- | :--- |
| At least one value | Every value |
| One comparison must be true | All comparisons must be true |
| Similar to minimum threshold for `>` | Similar to maximum threshold for `>` |

---

## 7. Subquery in `SELECT`

Subqueries can also be used inside `SELECT`.

**Example:** Display each employee's salary and company average salary.

```sql
SELECT
    name,
    salary,
    (SELECT AVG(salary) FROM employees) AS company_average
FROM employees;
```

**Output concept:**

| name | salary | company_average |
| :--- | :--- | :--- |
| Arun | 20000 | 28000 |
| Kumar | 25000 | 28000 |
| Priya | 30000 | 28000 |
| Ravi | 28000 | 28000 |

The average value is repeated for each employee.

---

## 8. Interview Questions

### Q1. What is a subquery?

**Answer:** A subquery is a query written inside another SQL query. It helps retrieve data based on the result of another query.

### Q2. What is the difference between `IN` and `EXISTS`?

**Answer:** `IN` checks whether a value matches any value in a list. `EXISTS` checks whether the subquery returns at least one row.

### Q3. What is the difference between `ANY` and `ALL`?

**Answer:** `ANY` requires at least one comparison to be true, whereas `ALL` requires every comparison to be true.

### Q4. Can we use a subquery inside `SELECT`?

**Answer:** Yes, a scalar subquery can be used inside `SELECT` if it returns one value.
