# Day 1 – SQL Basics

## 1. What is SQL?

**SQL** = **Structured Query Language**

SQL is a language used to communicate with relational databases.

> **Tanglish explanation:**
>
> Oru company-la thousands of employees details irukku nu imagine pannu. Andha details database-la store panniruppanga.
>
> Unakku:
> - All employees details venum.
> - Particular employee details venum.
> - Employee salary update pannanum.
> - Employee record delete pannanum.

---

## 2. What is a Database?

A **database** is an organized collection of data.

---

## 3. What is a Table?

A **table** stores data in rows and columns.

---

## 4. Types of SQL Commands

SQL commands are commonly classified into five categories:

| Category | Full Form | Purpose |
| :--- | :--- | :--- |
| **DDL** | Data Definition Language | Create or modify structure |
| **DML** | Data Manipulation Language | Insert, update, delete data |
| **DQL** | Data Query Language | Retrieve data |
| **DCL** | Data Control Language | Manage permissions |
| **TCL** | Transaction Control Language | Manage transactions |

---

## 5. Your First Real SQL Table

Now let's create our `employees` table:

```sql
CREATE TABLE employees (
    employee_id INT,
    name VARCHAR(50),
    age INT,
    salary DECIMAL(10,2),
    department VARCHAR(50)
);
```

---

## 6. Insert Data into the Table

```sql
INSERT INTO employees (employee_id, name, age, salary, department)
VALUES
    (101, 'Arun', 24, 20000, 'IT'),
    (102, 'Kumar', 25, 25000, 'HR'),
    (103, 'Priya', 23, 30000, 'IT'),
    (104, 'Ravi', 26, 28000, 'Finance'),
    (105, 'Divya', 24, 35000, 'HR');
```

---

## 7. Retrieve Data Using `SELECT`

This is one of the most important SQL commands.

### Example 1: Display all employees

```sql
SELECT * FROM employees;
```

### Example 2: Display only employee names

```sql
SELECT name FROM employees;
```

### Example 3: Display name and salary

```sql
SELECT name, salary
FROM employees;
```

### Example 4: Display employee ID and department

```sql
SELECT employee_id, department
FROM employees;
```

### Remember

- **`SELECT`** = Which columns do you want?
- **`FROM`** = From which table?
