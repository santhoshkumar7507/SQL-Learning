# Day 9/20 – SQL `JOIN`s (Part 2)

> **Goal:** Yesterday `INNER JOIN` and `LEFT JOIN` kathukittom. Innaiku remaining 4 `JOIN` concepts learn pannuvom.

---

## 1. `RIGHT JOIN` (`RIGHT OUTER JOIN`)

`RIGHT JOIN` returns:
- **All records** from the right table.
- **Matching records** from the left table.
- No match-na left table columns `NULL`.

Using our previous tables:

### `employees`

| emp_id | name | dept_id |
| :--- | :--- | :--- |
| 101 | Arun | 1 |
| 102 | Kumar | 2 |
| 103 | Priya | 1 |
| 104 | Ravi | 3 |
| 105 | Divya | 4 |

### `departments`

| dept_id | department_name |
| :--- | :--- |
| 1 | IT |
| 2 | HR |
| 3 | Finance |
| 5 | Marketing |

### Query

```sql
SELECT
    e.name,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.dept_id = d.dept_id;
```

**Output:**

| name | department_name |
| :--- | :--- |
| Arun | IT |
| Priya | IT |
| Kumar | HR |
| Ravi | Finance |
| `NULL` | Marketing |

Marketing display aagum because RIGHT table-la irukku.

> **Remember:** `RIGHT JOIN` = All right table records + matching left records.

---

## 2. `FULL OUTER JOIN`

`FULL OUTER JOIN` returns:
- **All matching records**.
- **All unmatched records** from the left table.
- **All unmatched records** from the right table.

### Query

```sql
SELECT
    e.name,
    d.department_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.dept_id = d.dept_id;
```

**Output:**

| name | department_name |
| :--- | :--- |
| Arun | IT |
| Priya | IT |
| Kumar | HR |
| Ravi | Finance |
| Divya | `NULL` |
| `NULL` | Marketing |

Divya and Marketing rendu perum display aagum.

> **Remember:** `FULL OUTER JOIN` = Everything from both tables.

---

## 3. `SELF JOIN`

**`SELF JOIN`** means joining a table with itself.

**Example:** Employee and their manager details.

Let's create this table:

### `employees`

| emp_id | name | manager_id |
| :--- | :--- | :--- |
| 101 | Arun | `NULL` |
| 102 | Kumar | 101 |
| 103 | Priya | 101 |
| 104 | Ravi | 102 |
| 105 | Divya | 102 |

Here:
- Arun is manager of Kumar and Priya.
- Kumar is manager of Ravi and Divya.

**Question:** Display employee name and manager name.

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.emp_id;
```

**Output:**

| employee | manager |
| :--- | :--- |
| Arun | `NULL` |
| Kumar | Arun |
| Priya | Arun |
| Ravi | Kumar |
| Divya | Kumar |

**Explanation:**
- `e` = employee table alias.
- `m` = manager table alias.
- Both aliases refer to the same table.
- `e.manager_id = m.emp_id` connects employee to manager.

> **Interview point:** `SELF JOIN` is commonly used for employee-manager relationships and hierarchical data.

---

## 4. `CROSS JOIN`

**`CROSS JOIN`** creates every possible combination of rows from two tables.

### Example

#### `colors`

| color |
| :--- |
| Red |
| Blue |

#### `sizes`

| size |
| :--- |
| S |
| M |
| L |

### Query

```sql
SELECT
    c.color,
    s.size
FROM colors c
CROSS JOIN sizes s;
```

**Output:**

| color | size |
| :--- | :--- |
| Red | S |
| Red | M |
| Red | L |
| Blue | S |
| Blue | M |
| Blue | L |

2 colors × 3 sizes = 6 combinations.

**Formula:**

$$
\text{Output rows} = m \times n
$$

---

## 5. All `JOIN` Types – Quick Revision

| `JOIN` | What It Returns |
| :--- | :--- |
| **`INNER JOIN`** | Matching records only |
| **`LEFT JOIN`** | All left + matching right |
| **`RIGHT JOIN`** | All right + matching left |
| **`FULL OUTER JOIN`** | All records from both |
| **`SELF JOIN`** | A table joined with itself |
| **`CROSS JOIN`** | Every possible combination |
