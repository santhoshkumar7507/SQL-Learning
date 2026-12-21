# Day 5 – Aggregate Functions

## 1. What Are Aggregate Functions?

**Aggregate functions** perform calculations on multiple rows and return a single result.

For example, imagine a company has 1,000 employees.

The interviewer asks:
- How many employees are there?
- What is the total salary?
- What is the average salary?
- Who receives the highest salary?
- What is the lowest salary?

Instead of calculating manually, we use aggregate functions.

---

## 2. Our Employee Table

Let's use this sample dataset throughout today's lesson:

| employee_id | name | salary | department |
| :--- | :--- | :--- | :--- |
| 101 | Arun | 20000 | IT |
| 102 | Kumar | 25000 | HR |
| 103 | Priya | 30000 | IT |
| 104 | Ravi | 28000 | Finance |
| 105 | Divya | 35000 | HR |
| 106 | Santhosh | 40000 | IT |
| 107 | Karthik | 18000 | Finance |

---

## 3. `COUNT()` – Count Records

**Question:** How many employees are there?

```sql
SELECT COUNT(*)
FROM employees;
```

**Output:**

| count |
| :--- |
| 7 |

`COUNT(*)` counts all rows.

Another example:

```sql
SELECT COUNT(name)
FROM employees;
```

This counts non-`NULL` values in the `name` column.

### Important Difference

```sql
SELECT COUNT(*)
FROM employees;

SELECT COUNT(salary)
FROM employees;
```

- **`COUNT(*)`** counts every row.
- **`COUNT(salary)`** counts only rows where `salary` is `NOT NULL`.

---

## 4. `SUM()` – Calculate Total

**Question:** What is the total salary of all employees?

```sql
SELECT SUM(salary)
FROM employees;
```

**Output:**

| sum |
| :--- |
| 196000 |

> **Tanglish:** Ella employees salary-um add panni total amount return pannum.

You can also filter:

```sql
SELECT SUM(salary)
FROM employees
WHERE department = 'IT';
```

**Output:** `90000`

---

## 5. `AVG()` – Calculate Average

**Question:** Find the average salary of employees.

```sql
SELECT AVG(salary)
FROM employees;
```

**Output:**

| avg |
| :--- |
| 28000 |

**Calculation:**

$$
\frac{20000 + 25000 + 30000 + 28000 + 35000 + 40000 + 18000}{7} = 28000
$$

> **Important:** `AVG()` ignores `NULL` values.

---

## 6. `MIN()` – Find Minimum Value

**Question:** Find the lowest employee salary.

```sql
SELECT MIN(salary)
FROM employees;
```

**Output:** `18000`

---

## 7. `MAX()` – Find Maximum Value

**Question:** Find the highest employee salary.

```sql
SELECT MAX(salary)
FROM employees;
```

**Output:** `40000`

---

## 8. All Five Functions Together

This is a very common interview-style query.

**Question:** Display employee count, total salary, average salary, minimum salary, and maximum salary.

```sql
SELECT
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM employees;
```

**Output:**

| total_employees | total_salary | average_salary | minimum_salary | maximum_salary |
| :--- | :--- | :--- | :--- | :--- |
| 7 | 196000 | 28000 | 18000 | 40000 |

Notice that we can use multiple aggregate functions inside one `SELECT` statement.

---

## 9. Aggregate Functions with `WHERE`

We can combine aggregate functions with filtering conditions.

### Question 1: Find the total salary of IT employees

```sql
SELECT SUM(salary)
FROM employees
WHERE department = 'IT';
```

**Result:** `90000`

### Question 2: Count employees earning more than 25000

```sql
SELECT COUNT(*)
FROM employees
WHERE salary > 25000;
```

**Result:** `4`

### Question 3: Find the highest salary in HR

```sql
SELECT MAX(salary)
FROM employees
WHERE department = 'HR';
```

**Result:** `35000`

### Question 4: Find the average salary of Finance employees

```sql
SELECT AVG(salary)
FROM employees
WHERE department = 'Finance';
```

**Result:** `23000`
