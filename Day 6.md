# Day 6 – `GROUP BY` and `HAVING`

> **Level:** Beginner → Intermediate  
> **Today's goal:** Group records based on common values and perform calculations for each group.

---

## 1. Why Do We Need `GROUP BY`?

Imagine a company has 1,000 employees working across different departments.

The interviewer asks:
1. How many employees are working in each department?
2. What is the total salary of each department?
3. What is the average salary in each department?
4. Which department has the highest total salary?

Can we calculate each department separately using individual queries?

We could, but there's a better way: **`GROUP BY`**.

> **Tanglish explanation:**
>
> Same department-la work panra employees ellarayum oru group-ah separate panni, andha group-ku calculations perform panrathuthan `GROUP BY`.

---

## 2. `GROUP BY` Syntax

```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name;
```

Let's use our `employees` table:

| id | name | salary | department |
| :--- | :--- | :--- | :--- |
| 101 | Arun | 20000 | IT |
| 102 | Kumar | 25000 | HR |
| 103 | Priya | 30000 | IT |
| 104 | Ravi | 28000 | Finance |
| 105 | Divya | 35000 | HR |
| 106 | Santhosh | 40000 | IT |
| 107 | Karthik | 18000 | Finance |

---

## 3. Practical Examples

### Example 1: Count employees in each department

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employees
GROUP BY department;
```

**Output:**

| department | total_employees |
| :--- | :--- |
| Finance | 2 |
| HR | 2 |
| IT | 3 |

**Explanation:**
- IT → 3 employees
- HR → 2 employees
- Finance → 2 employees

### Example 2: Total salary for each department

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

**Output:**

| department | total_salary |
| :--- | :--- |
| Finance | 46000 |
| HR | 60000 |
| IT | 90000 |

### Example 3: Average salary for each department

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

**Output:**

| department | average_salary |
| :--- | :--- |
| Finance | 23000 |
| HR | 30000 |
| IT | 30000 |

### Example 4: Highest salary in each department

```sql
SELECT
    department,
    MAX(salary) AS highest_salary
FROM employees
GROUP BY department;
```

### Example 5: Lowest salary in each department

```sql
SELECT
    department,
    MIN(salary) AS lowest_salary
FROM employees
GROUP BY department;
```

---

## 4. `GROUP BY` Using Multiple Columns

This is an important interview concept.

Suppose your `employees` table has:

| name | department | age | salary |
| :--- | :--- | :--- | :--- |
| Arun | IT | 24 | 20000 |
| Priya | IT | 24 | 30000 |
| Santhosh | IT | 27 | 40000 |
| Kumar | HR | 25 | 25000 |
| Divya | HR | 24 | 35000 |

**Question:** Count employees based on department and age.

```sql
SELECT
    department,
    age,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department, age;
```

**Output:**

| department | age | employee_count |
| :--- | :--- | :--- |
| IT | 24 | 2 |
| IT | 27 | 1 |
| HR | 25 | 1 |
| HR | 24 | 1 |

> **Remember:** When grouping by multiple columns, SQL creates groups based on unique combinations of those column values.

---

## 5. `HAVING` Clause

Now comes a very important concept.

Suppose the interviewer asks: **Find departments having more than 2 employees.**

We already know `GROUP BY`. But how do we filter the groups after aggregation?

We use **`HAVING`**.

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

**Output:**

| department | total_employees |
| :--- | :--- |
| IT | 3 |

> **Tanglish:**
> - **`WHERE`** → Group create aagurathukku munnaadi individual records filter pannum.
> - **`HAVING`** → `GROUP BY` mudinju aggregate result base panni groups filter pannum.

---

## 6. `WHERE` vs `HAVING`

> **Important interview comparison**

| `WHERE` | `HAVING` |
| :--- | :--- |
| Filters individual rows | Filters groups |
| Used before `GROUP BY` | Used after `GROUP BY` |
| Normally doesn't use aggregate conditions | Can use aggregate functions |
| Filters raw data | Filters grouped results |

### `WHERE` Example

**Question:** Consider only employees earning above ₹20,000, then count employees in each department.

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employees
WHERE salary > 20000
GROUP BY department;
```

### `HAVING` Example

**Question:** Find departments where the average salary is above ₹25,000.

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 25000;
```

### Using `WHERE` and `HAVING` Together

**Question:** Consider employees earning above ₹20,000. Find departments having at least 2 such employees.

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employees
WHERE salary > 20000
GROUP BY department
HAVING COUNT(*) >= 2;
```

This combination is very common in technical interviews.

---

## 7. SQL Execution Order

You write SQL in one order, but logically SQL processes the clauses in a different order.

### Logical Query Processing Order

1. **`FROM`** – Identify the table.
2. **`WHERE`** – Filter individual records.
3. **`GROUP BY`** – Create groups.
4. **`HAVING`** – Filter groups.
5. **`SELECT`** – Select the output columns.
6. **`ORDER BY`** – Sort results.
7. **`LIMIT` / `OFFSET`** – Restrict and skip rows.

---

## Practice Questions

### Question 1: Find departments having total salary greater than ₹50,000

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 50000;
```

### Question 2: Find departments having average salary greater than ₹25,000, sorted descending

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 25000
ORDER BY average_salary DESC;
```

### Question 3: Find the number of employees in each department whose age is above 23

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employees
WHERE age > 23
GROUP BY department;
```
