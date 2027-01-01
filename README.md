# SQL-Learning

A structured, hands-on collection of daily SQL notes covering fundamentals through intermediate querying patterns, complete with practical examples, sample tables, and interview tips.

## Progress

- **Completed:** 14 / 20 days (70%) — `Day 1.md` through `Day 14.md`
- **SQL Focus:** Standard SQL with occasional PostgreSQL-specific tips (such as `ILIKE` and `FILTER`)
- **Format:** One Markdown file per day with step-by-step explanations, query examples, and common mistakes to avoid

## Curriculum

### Foundations & Aggregation (Days 1–7)

| Day | Topic | Key Concepts |
| --- | --- | --- |
| [Day 1](Day%201.md) | SQL Basics | Databases, tables, SQL command types, `CREATE TABLE`, `INSERT`, `SELECT` |
| [Day 2](Day%202.md) | `WHERE` Clause & Filtering | Filtering conditions, `AND`, `OR`, `NOT`, pattern matching (`ILIKE` tip) |
| [Day 3](Day%203.md) | `DISTINCT`, `ORDER BY`, `LIMIT`, `OFFSET` | Removing duplicates, multi-column sorting (`ASC`/`DESC`), pagination |
| [Day 4](Day%204.md) | `NULL` Handling | Meaning of `NULL`, `IS NULL`, `IS NOT NULL`, common interview trap |
| [Day 5](Day%205.md) | Aggregate Functions | `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`, aggregates with `WHERE` |
| [Day 6](Day%206.md) | `GROUP BY` & `HAVING` | Single/multi-column grouping, `HAVING`, `WHERE` vs `HAVING`, SQL execution order |
| [Day 7](Day%207.md) | Advanced `GROUP BY`, `HAVING` & Revision | `COUNT(DISTINCT)`, conditional aggregation (`CASE WHEN` & PostgreSQL `FILTER`), interview mistakes |

### JOINs, Subqueries, CTEs & Set Operators (Days 8–14)

| Day | Topic | Key Concepts |
| --- | --- | --- |
| [Day 8](Day%208.md) | SQL `JOIN`s (Part 1) | `INNER JOIN`, `LEFT JOIN` (`LEFT OUTER JOIN`), comparing join results |
| [Day 9](Day%209.md) | SQL `JOIN`s (Part 2) | `RIGHT JOIN`, `FULL OUTER JOIN`, `SELF JOIN`, `CROSS JOIN` |
| [Day 10](Day%2010.md) | Real-World & Multi-Table `JOIN`s | Relational schemas (`employees`, `departments`, `projects`, `employee_projects`), `JOIN` + `WHERE`/`GROUP BY`/`HAVING` |
| [Day 11](Day%2011.md) | SQL Subqueries (Part 1) | Single-row subqueries, `IN`, `NOT IN`, `ANY`, `ALL` |
| [Day 12](Day%2012.md) | Correlated Subqueries & `EXISTS` | Correlated subqueries, `EXISTS`, `NOT EXISTS`, `EXISTS` vs `IN`, interview problems |
| [Day 13](Day%2013.md) | Common Table Expressions (CTEs) | `WITH` syntax, CTE vs subquery, `GROUP BY` with CTE, multiple CTEs, CTE with `JOIN`, `WITH RECURSIVE` |
| [Day 14](Day%2014.md) | SQL Set Operators | `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`, compatibility rules |

## Key Topics Covered

- [x] SQL command categories (`DDL`, `DML`, `DQL`, `DCL`, `TCL`)
- [x] Filtering rows with `WHERE`, logical operators, and pattern matching
- [x] Deduplication, sorting, and pagination (`DISTINCT`, `ORDER BY`, `LIMIT`, `OFFSET`)
- [x] `NULL` handling (`IS NULL`, `IS NOT NULL`) and interview traps
- [x] Aggregate functions (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`), `GROUP BY`, `HAVING`, and conditional aggregation
- [x] Combining tables with `INNER`, `LEFT`, `RIGHT`, `FULL OUTER`, `SELF`, and `CROSS JOIN`
- [x] Single-row, multi-row, and correlated subqueries (`IN`, `NOT IN`, `ANY`, `ALL`, `EXISTS`, `NOT EXISTS`)
- [x] Common Table Expressions (`WITH` and `WITH RECURSIVE`)
- [x] Set operators (`UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`)
- [ ] Days 15–20 (upcoming)

## Repository Structure

```text
SQL-Learning/
├── README.md          # Overview, progress, and curriculum index
├── Day 1.md – Day 7.md   # SQL foundations, filtering, aggregates, GROUP BY & HAVING
└── Day 8.md – Day 14.md  # JOINs, subqueries, EXISTS, CTEs, and set operators
```

---

## How to Use These Notes

1. Start from [Day 1](Day%201.md) and follow the notes sequentially, or jump directly to a topic from the curriculum tables above.
2. Run the sample table creation and `INSERT` statements in your preferred SQL environment (PostgreSQL, MySQL, SQLite, etc.).
3. Note that a few examples highlight PostgreSQL-specific syntax (such as `ILIKE` in Day 2 and `FILTER` in Day 7); portable alternatives like `CASE WHEN` are noted alongside them.

---

## Quick Reference

| Comparison | Key Distinction | Covered In |
| --- | --- | --- |
| `WHERE` vs `HAVING` | `WHERE` filters individual rows before grouping; `HAVING` filters grouped results after `GROUP BY` | [Day 6](Day%206.md), [Day 7](Day%207.md) |
| `INNER JOIN` vs `LEFT JOIN` | `INNER JOIN` returns only matching rows; `LEFT JOIN` keeps all rows from the left table | [Day 8](Day%208.md) |
| `EXISTS` vs `IN` | `EXISTS` checks for row existence in correlated subqueries; `IN` matches against a result list | [Day 12](Day%2012.md) |
| CTE vs Subquery | CTEs (`WITH`) name intermediate results for readability and reuse across joins/steps | [Day 13](Day%2013.md) |
| `UNION` vs `UNION ALL` | `UNION` removes duplicate rows; `UNION ALL` preserves all rows including duplicates | [Day 14](Day%2014.md) |

### Logical SQL Execution Order

From [Day 6](Day%206.md) — SQL processes clauses logically in this order, not top-to-bottom as written:

1. `FROM` / `JOIN` — Identify tables and combine them
2. `WHERE` — Filter individual rows
3. `GROUP BY` — Group rows
4. `HAVING` — Filter grouped results
5. `SELECT` — Choose output columns
6. `ORDER BY` — Sort results
7. `LIMIT` / `OFFSET` — Restrict and skip rows

### `JOIN` Types at a Glance

| `JOIN` | What It Returns | Covered In |
| --- | --- | --- |
| **`INNER JOIN`** | Matching rows only | [Day 8](Day%208.md) |
| **`LEFT JOIN`** | All left rows + matching right rows | [Day 8](Day%208.md) |
| **`RIGHT JOIN`** | All right rows + matching left rows | [Day 9](Day%209.md) |
| **`FULL OUTER JOIN`** | All rows from both tables | [Day 9](Day%209.md) |
| **`SELF JOIN`** | A table joined with itself | [Day 9](Day%209.md) |
| **`CROSS JOIN`** | Every possible combination of rows | [Day 9](Day%209.md) |

### Set Operators at a Glance

From [Day 14](Day%2014.md):

| Operator | Result |
| --- | --- |
| **`UNION`** | Combines results and removes duplicates |
| **`UNION ALL`** | Combines results and keeps duplicates |
| **`INTERSECT`** | Returns only rows common to both queries |
| **`EXCEPT`** | Returns rows from the first query not present in the second (order matters) |

Both `SELECT` statements must have the **same number of columns**, **compatible data types**, and **matching column positions**.

### Common Interview Traps

- **`NULL` comparisons ([Day 4](Day%204.md)):** Use `IS NULL` / `IS NOT NULL` instead of `= NULL` or `!= NULL`.
- **Aggregates in `WHERE` ([Day 7](Day%207.md)):** Put aggregate conditions in `HAVING`, not `WHERE`.
- **Ungrouped columns ([Day 7](Day%207.md)):** Every selected column with `GROUP BY` must be grouped or wrapped in an aggregate function.
- **Recursive CTE termination ([Day 13](Day%2013.md)):** Always include a stopping condition in a `WITH RECURSIVE` query.
- **Set operator column mismatch ([Day 14](Day%2014.md)):** Both queries in `UNION` / `INTERSECT` / `EXCEPT` must match in column count, order, and compatible types.

---

## Next Steps

- Complete Days 15–20 to finish the 20-day SQL learning series.
- Keep updating the curriculum table and progress counter as new daily notes are added.

---

> Happy querying! Consistency beats cramming—one day at a time.
