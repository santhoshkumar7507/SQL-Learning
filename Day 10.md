# Day 10/20 – Real-World SQL `JOIN`s & Multiple Table `JOIN`s

> **Focus:** Practical SQL  
> **Goal:** Innaiku namma real-time company database-la `JOIN` epdi use pannuvanga nu learn pannuvom. Yesterday 6 `JOIN` types kathukittom. Today multiple tables connect panni queries write panna porom.

---

## 1. Real-World Database Structure

Suppose namma oru company employee management system develop panrom. Database-la 4 tables irukku:

### Table 1 – `employees`

| emp_id | name | dept_id | manager_id |
| :--- | :--- | :--- | :--- |
| 101 | Arun | 1 | `NULL` |
| 102 | Kumar | 2 | 101 |
| 103 | Priya | 1 | 101 |
| 104 | Ravi | 3 | 102 |
| 105 | Divya | 2 | 102 |

### Table 2 – `departments`

| dept_id | department_name |
| :--- | :--- |
| 1 | IT |
| 2 | HR |
| 3 | Finance |

### Table 3 – `projects`

| project_id | project_name |
| :--- | :--- |
| 201 | Website |
| 202 | Payroll |
| 203 | CRM |

### Table 4 – `employee_projects`

| emp_id | project_id |
| :--- | :--- |
| 101 | 201 |
| 102 | 202 |
| 103 | 201 |
| 104 | 203 |
| 105 | 202 |

### Important Relationships

- `employees.dept_id` → `departments.dept_id`
- `employee_projects.emp_id` → `employees.emp_id`
- `employee_projects.project_id` → `projects.project_id`

---

## 2. `JOIN` Multiple Tables

**Question:** Display employee name, department name, and project name.

```sql
SELECT
    e.name,
    d.department_name,
    p.project_name
FROM employees e
INNER JOIN departments d
    ON e.dept_id = d.dept_id
INNER JOIN employee_projects ep
    ON e.emp_id = ep.emp_id
INNER JOIN projects p
    ON ep.project_id = p.project_id;
```

**Output:**

| name | department_name | project_name |
| :--- | :--- | :--- |
| Arun | IT | Website |
| Kumar | HR | Payroll |
| Priya | IT | Website |
| Ravi | Finance | CRM |
| Divya | HR | Payroll |

### How Does This Work?

- `employees` + `departments` connect through `dept_id`.
- `employees` + `employee_projects` connect through `emp_id`.
- `employee_projects` + `projects` connect through `project_id`.

One query-la **four tables** connect pannitom!

---

## 3. Multiple `JOIN` with `GROUP BY`

**Question:** Find how many employees are assigned to each project.

```sql
SELECT
    p.project_name,
    COUNT(ep.emp_id) AS total_employees
FROM projects p
LEFT JOIN employee_projects ep
    ON p.project_id = ep.project_id
GROUP BY p.project_name
ORDER BY total_employees DESC;
```

**Output:**

| project_name | total_employees |
| :--- | :--- |
| Website | 2 |
| Payroll | 2 |
| CRM | 1 |

> **Why `LEFT JOIN`?** Employees illadha projects irundhaalum display aaganum.

---

## 4. `JOIN` + `WHERE`

**Question:** Find employees working in IT department and their projects.

```sql
SELECT
    e.name,
    d.department_name,
    p.project_name
FROM employees e
INNER JOIN departments d
    ON e.dept_id = d.dept_id
INNER JOIN employee_projects ep
    ON e.emp_id = ep.emp_id
INNER JOIN projects p
    ON ep.project_id = p.project_id
WHERE d.department_name = 'IT';
```

**Output:**

| name | department_name | project_name |
| :--- | :--- | :--- |
| Arun | IT | Website |
| Priya | IT | Website |

---

## 5. `JOIN` + `HAVING`

**Question:** Find departments having more than one employee.

```sql
SELECT
    d.department_name,
    COUNT(e.emp_id) AS total_employees
FROM departments d
INNER JOIN employees e
    ON d.dept_id = e.dept_id
GROUP BY d.department_name
HAVING COUNT(e.emp_id) > 1;
```

**Output:**

| department_name | total_employees |
| :--- | :--- |
| IT | 2 |
| HR | 2 |

---

## 6. Find Employees Who Are Not Assigned to Any Project

This is a very common interview question.

```sql
SELECT
    e.emp_id,
    e.name
FROM employees e
LEFT JOIN employee_projects ep
    ON e.emp_id = ep.emp_id
WHERE ep.emp_id IS NULL;
```

Our sample data-la all employees assigned to projects, so output empty. If an employee doesn't have a project assignment, that employee will appear.

---

## 7. Find the Highest-Paid Employee in Each Department

`JOIN` + `GROUP BY` mattum illaama, **subquery** use panni solve pannalaam.

```sql
SELECT
    e.name,
    d.department_name,
    e.salary
FROM employees e
INNER JOIN departments d
    ON e.dept_id = d.dept_id
WHERE e.salary = (
    SELECT MAX(e2.salary)
    FROM employees e2
    WHERE e2.dept_id = e.dept_id
);
```

> **Note:** Indha example-ku `employees` table-la `salary` column irukkanum. Previous employee table-la `salary` irundhadhu; above four-table sample structure-la `salary` column omitted in display for simplicity. This query assumes that column exists.
