# Day 12/20 – Correlated Subqueries + `EXISTS` + `NOT EXISTS`

> **Level:** Advanced SQL  
> **Goal:** Day 11-la normal subqueries, `IN`, `NOT IN`, `ANY`, `ALL` kathukittom. Innaiku interview-la frequently asked concepts: **Correlated Subquery**, **`EXISTS`**, **`NOT EXISTS`**.

---

## 1. Correlated Subquery

Normal subquery and correlated subquery difference enna?
- **Normal subquery:** Inner query usually runs independently of the outer query.
- **Correlated subquery:** Inner query refers to a column from the outer query.

**Example:** Find employees earning more than their department's average salary.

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

### Query

```sql
SELECT
    e.name,
    e.department,
    e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department = e.department
);
```

**Output:**

| name | department | salary |
| :--- | :--- | :--- |
| Ravi | Finance | 28000 |
| Divya | HR | 35000 |
| Santhosh | IT | 40000 |

### How Does It Work?

- **For Arun:**
  - Department = IT, IT average salary = `30000`.
  - Arun salary = `20000` → Condition **false**.
- **For Priya:**
  - Department = IT, IT average salary = `30000`.
  - Priya salary = `30000` (`30000 > 30000`) → Condition **false**.
- **For Ravi:**
  - Department = Finance, Finance average salary = `23000`.
  - Ravi salary = `28000` → Condition **true**.
- **For Santhosh:**
  - Department = IT, IT average salary = `30000`.
  - Santhosh salary = `40000` → Condition **true**.

This comparison happens for each outer employee row.

> **Interview point:** Correlated subqueries depend on values from the outer query.

---

## 2. `EXISTS` Operator

**`EXISTS`** checks whether a subquery returns at least one row. It returns `TRUE` if at least one matching row exists.

Let's use these tables:

### `departments`

| dept_id | department_name |
| :--- | :--- |
| 1 | IT |
| 2 | HR |
| 3 | Finance |
| 4 | Marketing |

### `employees`

| emp_id | name | dept_id |
| :--- | :--- | :--- |
| 101 | Arun | 1 |
| 102 | Kumar | 2 |
| 103 | Priya | 1 |
| 104 | Ravi | 3 |

**Question:** Find departments having employees.

```sql
SELECT
    d.department_name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.dept_id = d.dept_id
);
```

**Output:**

| department_name |
| :--- |
| IT |
| HR |
| Finance |

Marketing excluded because no employee exists in that department.

> **Why `SELECT 1`?** `EXISTS` only checks whether a matching row exists. It doesn't need the actual column values.

---

## 3. `NOT EXISTS`

**`NOT EXISTS`** returns rows for which the subquery finds no matching record.

**Question:** Find departments without employees.

```sql
SELECT
    d.department_name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.dept_id = d.dept_id
);
```

**Output:**

| department_name |
| :--- |
| Marketing |

This is a very common interview question.

---

## 4. `EXISTS` vs `IN`

| `EXISTS` | `IN` |
| :--- | :--- |
| Checks whether matching rows exist | Checks whether a value belongs to a result set |
| Often used with correlated subqueries | Often used with lists of values |
| Doesn't need selected values | Uses returned values for comparison |

> **Note:** Both can solve similar problems. Don't assume `EXISTS` is always faster; actual performance depends on the database, indexes, and query plan.

---

## 5. Real-World Interview Problems

### Q1. Find employees who are earning more than their department's minimum salary

```sql
SELECT e.name, e.salary, e.department
FROM employees e
WHERE e.salary > (
    SELECT MIN(e2.salary)
    FROM employees e2
    WHERE e2.department = e.department
);
```

### Q2. Find employees who belong to departments with more than one employee

```sql
SELECT e.name, e.department
FROM employees e
WHERE EXISTS (
    SELECT 1
    FROM employees e2
    WHERE e2.department = e.department
    GROUP BY e2.department
    HAVING COUNT(*) > 1
);
```

### Q3. Find employees who do not have matching department records

```sql
SELECT e.name
FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM departments d
    WHERE d.dept_id = e.dept_id
);
```

---

## 6. Interview Questions

### Q1. What is a correlated subquery?

**Answer:** A correlated subquery is an inner query that depends on the outer query and references its columns.

### Q2. What is `EXISTS`?

**Answer:** `EXISTS` checks whether a subquery returns at least one row.

### Q3. What is `NOT EXISTS`?

**Answer:** `NOT EXISTS` checks whether a subquery returns no matching rows.

### Q4. What does `SELECT 1` mean inside `EXISTS`?

**Answer:** It selects a constant value because `EXISTS` only checks whether rows are returned.

### Q5. Difference between normal and correlated subquery?

**Answer:** A normal subquery can execute independently, while a correlated subquery depends on values from the outer query.
