# Day 7/20 – Advanced `GROUP BY` + `HAVING` & Revision Test

> **Level:** SQL Intermediate  
> **Progress:** 35% of the 20-day plan  
> **Goal:** Today namma `GROUP BY` and `HAVING` concepts-a interview-level-ku practice pannuvom. New concepts + practical problems + revision test.

---

## Part 1 – `GROUP BY` with Multiple Columns

Suppose `employees` table:

| id | name | department | age | salary |
| :--- | :--- | :--- | :--- | :--- |
| 101 | Arun | IT | 24 | 20000 |
| 102 | Kumar | HR | 25 | 25000 |
| 103 | Priya | IT | 24 | 30000 |
| 104 | Ravi | Finance | 26 | 28000 |
| 105 | Divya | HR | 24 | 35000 |
| 106 | Santhosh | IT | 27 | 40000 |
| 107 | Karthik | Finance | 22 | 18000 |

**Question:** Department and age-wise employee count find pannanum.

```sql
SELECT
    department,
    age,
    COUNT(*) AS total
FROM employees
GROUP BY department, age
ORDER BY department, age;
```

**Result:**

| department | age | total |
| :--- | :--- | :--- |
| Finance | 22 | 1 |
| Finance | 26 | 1 |
| HR | 24 | 1 |
| HR | 25 | 1 |
| IT | 24 | 2 |
| IT | 27 | 1 |

> **Explanation:** `GROUP BY department, age` means department-um age-um same-a irukkura rows oru group-a form aagum.

---

## Part 2 – `COUNT(DISTINCT)`

Oru department-la unique ages ethana irukku nu find pannanum.

```sql
SELECT
    department,
    COUNT(DISTINCT age) AS unique_ages
FROM employees
GROUP BY department;
```

**Result:**

| department | unique_ages |
| :--- | :--- |
| Finance | 2 |
| HR | 2 |
| IT | 2 |

### Difference

- **`COUNT(*)`** – total rows count.
- **`COUNT(age)`** – non-`NULL` age values count.
- **`COUNT(DISTINCT age)`** – unique, non-`NULL` age values count.

---

## Part 3 – Conditional Aggregation

Idhu romba important. Oru query-la multiple conditions count panna use aagum.

**Question:** Each department-la salary 25,000-ku mela irukkura employees ethana peru?

### Method 1 – `CASE WHEN`

```sql
SELECT
    department,
    SUM(
        CASE
            WHEN salary > 25000 THEN 1
            ELSE 0
        END
    ) AS high_salary_count
FROM employees
GROUP BY department;
```

**Result:**

| department | high_salary_count |
| :--- | :--- |
| Finance | 1 |
| HR | 1 |
| IT | 2 |

`CASE WHEN` condition true-na `1`, false-na `0`. `SUM()` total count calculate pannum.

### Method 2 – PostgreSQL `FILTER`

```sql
SELECT
    department,
    COUNT(*) FILTER (WHERE salary > 25000) AS high_salary_count
FROM employees
GROUP BY department;
```

> **Tip:** Both methods are correct. `FILTER` PostgreSQL-la useful; `CASE WHEN` is more portable across SQL databases.

---

## Part 4 – `WHERE` + `GROUP BY` + `HAVING` + `ORDER BY`

**Question:** Salary 20,000-ku mela irukkura employees-la, minimum 2 employees irukkura departments mattum display pannanum. Highest employee count first varanum.

```sql
SELECT
    department,
    COUNT(*) AS total_employees,
    AVG(salary) AS average_salary
FROM employees
WHERE salary > 20000
GROUP BY department
HAVING COUNT(*) >= 2
ORDER BY total_employees DESC;
```

### Understand the Flow

1. **`WHERE`** – salary 20,000-ku mela irukkura rows mattum.
2. **`GROUP BY`** – department-wise grouping.
3. **`HAVING`** – 2 or more employees irukkura groups mattum.
4. **`SELECT`** – output columns.
5. **`ORDER BY`** – employee count descending order.

---

## Part 5 – Important Interview Mistakes

### Mistake 1: Aggregate Condition in `WHERE`

#### ❌ Incorrect

```sql
SELECT department, COUNT(*)
FROM employees
WHERE COUNT(*) > 2
GROUP BY department;
```

#### ✅ Correct

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

### Mistake 2: Selecting a Column Without Grouping or Aggregating It

#### ❌ Incorrect

```sql
SELECT department, name, COUNT(*)
FROM employees
GROUP BY department;
```

> **Beginner rule:** Every selected column must either be included in `GROUP BY` or used inside an aggregate function.
