# Day 4 – `NULL` Handling and SQL Conditions

> **Today's lesson:** Beginner → Intermediate

---

## 1. What is `NULL` in SQL?

**`NULL`** means a value is missing, unknown, or unavailable.

Imagine an `employees` table:

| id | name | age | salary | manager_id |
| :--- | :--- | :--- | :--- | :--- |
| 101 | Arun | 24 | 20000 | 10 |
| 102 | Kumar | 25 | 25000 | `NULL` |
| 103 | Priya | 23 | 30000 | 12 |
| 104 | Ravi | 26 | `NULL` | 10 |
| 105 | Divya | 24 | 35000 | `NULL` |

Here:
- Kumar doesn't have a manager assigned.
- Ravi's salary is missing.
- Divya doesn't have a manager assigned.

> **Important:** `NULL` is **not** zero, **not** an empty string, and **not** a normal value.

---

## 2. `IS NULL`

**Question:** Find employees whose manager ID is missing.

```sql
SELECT *
FROM employees
WHERE manager_id IS NULL;
```

**Output:**

| id | name | manager_id |
| :--- | :--- | :--- |
| 102 | Kumar | `NULL` |
| 105 | Divya | `NULL` |

> **Tanglish:** Oru column-la value irukka illaya nu check panna `IS NULL` use pannuvom.

---

## 3. `IS NOT NULL`

**Question:** Find employees who have a manager assigned.

```sql
SELECT *
FROM employees
WHERE manager_id IS NOT NULL;
```

**Output:**

| id | name | manager_id |
| :--- | :--- | :--- |
| 101 | Arun | 10 |
| 103 | Priya | 12 |
| 104 | Ravi | 10 |

---

## Interview Trap

### ❌ Wrong

```sql
SELECT *
FROM employees
WHERE manager_id = NULL;
```

### ✅ Correct

```sql
SELECT *
FROM employees
WHERE manager_id IS NULL;
```

> **Why?** Because SQL uses **three-valued logic**: `TRUE`, `FALSE`, and `UNKNOWN`. Comparing a value with `NULL` using `=` produces `UNKNOWN`, not `TRUE`.
