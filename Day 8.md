# Day 8/20 – SQL `JOIN`s (Part 1)

> **Importance:** Important for interviews  
> **Goal:** Innaiku namma SQL-la romba important concept `JOIN`s learn panna porom.

---

## 1. What is `JOIN`?

**`JOIN`** means combining data from two or more tables using a related column.

### Real-World Example

- **`employees` table** – employee details.
- **`departments` table** – department details.

Rendu tables-la irukkura information-a combine panni display panna `JOIN` use pannuvom.

---

## 2. Create Two Sample Tables

### Table 1: `employees`

| emp_id | name | dept_id | salary |
| :--- | :--- | :--- | :--- |
| 101 | Arun | 1 | 20000 |
| 102 | Kumar | 2 | 25000 |
| 103 | Priya | 1 | 30000 |
| 104 | Ravi | 3 | 28000 |
| 105 | Divya | 4 | 35000 |

### Table 2: `departments`

| dept_id | department_name |
| :--- | :--- |
| 1 | IT |
| 2 | HR |
| 3 | Finance |
| 5 | Marketing |

**Notice:**
- Employee Divya has `dept_id = 4`, but department `4` doesn't exist.
- Marketing department has no employees.

Ithu `JOIN` concepts understand panna useful.

---

## 3. `INNER JOIN`

> **Most commonly used**

`INNER JOIN` returns **only matching records** from both tables.

### Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
    ON table1.common_column = table2.common_column;
```

### Example

```sql
SELECT
    employees.emp_id,
    employees.name,
    departments.department_name
FROM employees
INNER JOIN departments
    ON employees.dept_id = departments.dept_id;
```

**Output:**

| emp_id | name | department_name |
| :--- | :--- | :--- |
| 101 | Arun | IT |
| 102 | Kumar | HR |
| 103 | Priya | IT |
| 104 | Ravi | Finance |

- **Why is Divya missing?** Because her `dept_id = 4` doesn't match any department in the `departments` table.
- **Why is Marketing missing?** Because no employee belongs to `dept_id = 5`.

> **Remember:** `INNER JOIN` = Matching records only.

---

## 4. `LEFT JOIN` (`LEFT OUTER JOIN`)

`LEFT JOIN` returns:
- **All records** from the left table.
- **Matching records** from the right table.
- If there is no match, right table columns show `NULL`.

### Example

```sql
SELECT
    employees.emp_id,
    employees.name,
    departments.department_name
FROM employees
LEFT JOIN departments
    ON employees.dept_id = departments.dept_id;
```

**Output:**

| emp_id | name | department_name |
| :--- | :--- | :--- |
| 101 | Arun | IT |
| 102 | Kumar | HR |
| 103 | Priya | IT |
| 104 | Ravi | Finance |
| 105 | Divya | `NULL` |

Divya missing aagala. Because `LEFT JOIN` all employees-a display pannum.

> **Remember:** `LEFT JOIN` = All left table records + matching right records.

---

## 5. `INNER JOIN` vs `LEFT JOIN`

| `INNER JOIN` | `LEFT JOIN` |
| :--- | :--- |
| Matching rows only | All left rows |
| Unmatched rows removed | Unmatched right-side values become `NULL` |
| Divya not displayed | Divya displayed |

---

## 6. Real-World Interview Queries

### Q1. Display employee name and department name

```sql
SELECT e.name, d.department_name
FROM employees e
INNER JOIN departments d
    ON e.dept_id = d.dept_id;
```

Here `e` and `d` are **table aliases**. They make queries shorter.

### Q2. Find employees without a matching department

```sql
SELECT e.name
FROM employees e
LEFT JOIN departments d
    ON e.dept_id = d.dept_id
WHERE d.dept_id IS NULL;
```

**Output:** Divya.

### Q3. Find employee count in each department, including departments with zero employees

```sql
SELECT
    d.department_name,
    COUNT(e.emp_id) AS total_employees
FROM departments d
LEFT JOIN employees e
    ON d.dept_id = e.dept_id
GROUP BY d.department_name
ORDER BY d.department_name;
```

**Output:**

| department_name | total_employees |
| :--- | :--- |
| Finance | 1 |
| HR | 1 |
| IT | 2 |
| Marketing | 0 |

> **Important:** `COUNT(e.emp_id)` use pannirukkom. `COUNT(*)` use panna unmatched Marketing row-um count aagi `1` varum.
