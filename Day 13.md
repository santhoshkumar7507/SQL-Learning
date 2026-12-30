# Day 13/20 – CTE (Common Table Expressions)

> **Level:** Advanced SQL  
> **Goal:** Innaiku namma **CTE – Common Table Expression** learn panna porom. Day 11, 12-la Subqueries kathukittom. Ippo complex queries-a simple and readable-a write panna CTE use pannuvom.

---

## 1. What is CTE?

**CTE** means **Common Table Expression**.

Simple-a sonna, SQL query execute aagurathukku munnaadi temporary named result set create pannuvom. Adha main query-la use pannalaam.

CTE starts with the `WITH` keyword.

### Syntax

```sql
WITH cte_name AS (
    SELECT column1, column2
    FROM table_name
    WHERE condition
)
SELECT *
FROM cte_name;
```

### Remember

- **`WITH`** – CTE start.
- **`cte_name`** – temporary result name.
- **Inside brackets** – query that creates the result.
- **Main query** – uses that result.

---

## 2. First Practical Example

### Our `employees` Table

| id | name | department | salary |
| :--- | :--- | :--- | :--- |
| 101 | Arun | IT | 20000 |
| 102 | Kumar | HR | 25000 |
| 103 | Priya | IT | 30000 |
| 104 | Ravi | Finance | 28000 |
| 105 | Divya | HR | 35000 |
| 106 | Santhosh | IT | 40000 |
| 107 | Karthik | Finance | 18000 |

**Question:** Find employees earning more than 25,000 using CTE.

```sql
WITH high_salary AS (
    SELECT *
    FROM employees
    WHERE salary > 25000
)
SELECT *
FROM high_salary;
```

**Output:**

| name | department | salary |
| :--- | :--- | :--- |
| Priya | IT | 30000 |
| Ravi | Finance | 28000 |
| Divya | HR | 35000 |
| Santhosh | IT | 40000 |

`high_salary` is the CTE name. It acts like a temporary named result for this statement.

---

## 3. CTE vs Subquery

Same problem-a rendu methods-la solve pannalaam.

### Using Subquery

```sql
SELECT *
FROM (
    SELECT *
    FROM employees
    WHERE salary > 25000
) AS high_salary;
```

### Using CTE

```sql
WITH high_salary AS (
    SELECT *
    FROM employees
    WHERE salary > 25000
)
SELECT *
FROM high_salary;
```

| Subquery | CTE |
| :--- | :--- |
| Query inside another query | Named query using `WITH` |
| Can become difficult to read when nested | Often easier to read |
| Can be used in many query positions | Can be referenced in the main statement |
| Useful for simple nested logic | Useful for organizing complex logic |

> **Interview answer:** CTE improves query readability and makes complex SQL easier to organize. It is **not** automatically faster than a subquery.

---

## 4. CTE with `GROUP BY`

**Question:** Find departments whose average salary is greater than 25,000.

```sql
WITH department_salary AS (
    SELECT
        department,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department
)
SELECT *
FROM department_salary
WHERE average_salary > 25000;
```

**Output:**

| department | average_salary |
| :--- | :--- |
| HR | 30000 |
| IT | 30000 |

First, the CTE calculates department-wise average. The main query filters the result.

---

## 5. Multiple CTEs

One query-la multiple CTEs create pannalaam.

**Question:** Display department-wise employee count and average salary, only for departments with more than one employee.

```sql
WITH department_count AS (
    SELECT
        department,
        COUNT(*) AS total_employees
    FROM employees
    GROUP BY department
),
department_average AS (
    SELECT
        department,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department
)
SELECT
    dc.department,
    dc.total_employees,
    da.average_salary
FROM department_count dc
JOIN department_average da
    ON dc.department = da.department
WHERE dc.total_employees > 1;
```

**Output:**

| department | total_employees | average_salary |
| :--- | :--- | :--- |
| IT | 3 | 30000 |
| HR | 2 | 30000 |
| Finance | 2 | 23000 |

Notice how we created two separate CTEs and joined their results.

---

## 6. CTE with `JOIN`

**Question:** Find employees earning above their department's average salary.

```sql
WITH department_avg AS (
    SELECT
        department,
        AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
)
SELECT
    e.name,
    e.department,
    e.salary,
    da.avg_salary
FROM employees e
JOIN department_avg da
    ON e.department = da.department
WHERE e.salary > da.avg_salary;
```

**Common mistake (including Priya):**

| name | department | salary | avg_salary |
| :--- | :--- | :--- | :--- |
| Priya | IT | 30000 | 30000 |
| Santhosh | IT | 40000 | 30000 |
| Divya | HR | 35000 | 30000 |
| Ravi | Finance | 28000 | 23000 |

> **Correction to remember:** Priya's salary is exactly `30000`, so `>` does **not** include her. Always check the comparison operator carefully!

**Correct Output:**

| name | department | salary | avg_salary |
| :--- | :--- | :--- | :--- |
| Santhosh | IT | 40000 | 30000 |
| Divya | HR | 35000 | 30000 |
| Ravi | Finance | 28000 | 23000 |

---

## 7. Recursive CTE – Introduction

This is an advanced concept.

A **recursive CTE** refers to itself. It is useful for hierarchical data such as employee-manager structures, category trees, and organization charts.

**Example:** Generate numbers from 1 to 5.

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS num

    UNION ALL

    SELECT num + 1
    FROM numbers
    WHERE num < 5
)
SELECT *
FROM numbers;
```

**Output:**

| num |
| :--- |
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |

### How It Works

1. Initial query creates `1`.
2. Recursive query adds `1`.
3. It repeats until the value reaches `5`.
4. Final query displays the results.

> **Important:** A recursive CTE needs a stopping condition. Otherwise, it may continue until the database's recursion or execution limits are reached.

---

## 8. Interview Questions

### Q1. What is a CTE?

**Answer:** A CTE is a named temporary result set defined using the `WITH` clause. It helps organize complex SQL queries.

### Q2. What is the difference between CTE and subquery?

**Answer:** A CTE is named and defined before the main query, whereas a subquery is embedded inside another query.

### Q3. Can we create multiple CTEs?

**Answer:** Yes, we can define multiple CTEs separated by commas.

### Q4. What is a recursive CTE?

**Answer:** A recursive CTE is a CTE that references itself and is useful for hierarchical or repetitive data.

### Q5. Does CTE always improve performance?

**Answer:** No. CTE mainly improves readability. Performance depends on the database optimizer and query structure.
