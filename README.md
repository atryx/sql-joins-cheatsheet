<!-- GitAds-Verify: 5I3V1TMWL4EKMAMCKL3T4LIKQ42GIHAI -->

# SQL JOINs Cheat Sheet (2026)

## GitAds Sponsored
[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=atryx/sql-joins-cheatsheet@github)](https://gitads.dev/v1/ad-track?source=atryx/sql-joins-cheatsheet@github)

> **Every SQL JOIN explained with visuals, syntax, and real examples.** INNER, LEFT, RIGHT, FULL, CROSS, SELF, and advanced patterns — one page, no fluff. Bookmark this.

[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Table of Contents

- [Sample Data](#-sample-data)
- [Quick Reference](#-quick-reference)
- [INNER JOIN](#-inner-join)
- [LEFT JOIN](#-left-join-left-outer-join)
- [RIGHT JOIN](#-right-join-right-outer-join)
- [FULL OUTER JOIN](#-full-outer-join)
- [CROSS JOIN](#-cross-join)
- [SELF JOIN](#-self-join)
- [Multiple JOINs](#-multiple-joins)
- [JOIN with Aggregation](#-join-with-aggregation)
- [Anti Joins (NOT IN / NOT EXISTS)](#-anti-joins)
- [Semi Joins (EXISTS)](#-semi-joins)
- [LATERAL JOIN](#-lateral-join)
- [Performance Tips](#-performance-tips)

---

## 📊 Sample Data

All examples use these two tables:

**`employees`**

| id | name | department_id | salary |
|----|------|--------------|--------|
| 1 | Alice | 10 | 90000 |
| 2 | Bob | 20 | 85000 |
| 3 | Carol | 10 | 95000 |
| 4 | Dave | 30 | 80000 |
| 5 | Eve | NULL | 70000 |

**`departments`**

| id | name | budget |
|----|------|--------|
| 10 | Engineering | 500000 |
| 20 | Marketing | 300000 |
| 30 | Sales | 250000 |
| 40 | HR | 200000 |

> Notice: Eve has **no department** (NULL). HR has **no employees**. These edge cases show why different JOINs matter.

---

## 📋 Quick Reference

| JOIN Type | Returns | Rows |
|-----------|---------|------|
| `INNER JOIN` | Only matching rows from both tables | A ∩ B |
| `LEFT JOIN` | All rows from left + matching from right | A + (A ∩ B) |
| `RIGHT JOIN` | All rows from right + matching from left | B + (A ∩ B) |
| `FULL OUTER JOIN` | All rows from both tables | A ∪ B |
| `CROSS JOIN` | Every combination of rows | A × B |
| `SELF JOIN` | Table joined to itself | Depends on condition |

---

## 🔵 INNER JOIN

**Returns only rows that match in both tables.**

```
┌───────────┐   ┌───────────┐
│ employees │   │departments│
│           ├───┤           │
│     ██████████████        │
│           ├───┤           │
└───────────┘   └───────────┘
         matched rows
```

```sql
SELECT e.name, d.name AS department
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;
```

**Result:**

| name | department |
|------|-----------|
| Alice | Engineering |
| Bob | Marketing |
| Carol | Engineering |
| Dave | Sales |

> Eve is excluded (no matching department). HR is excluded (no matching employee).

**When to use:** You only want rows with data in **both** tables.

---

## 🟢 LEFT JOIN (LEFT OUTER JOIN)

**Returns all rows from the left table + matching rows from the right. NULLs where no match.**

```
┌───────────┐   ┌───────────┐
│ employees │   │departments│
│ ██████████████████        │
│ ████████████──┤           │
│           ├───┤           │
└───────────┘   └───────────┘
  all left + matching right
```

```sql
SELECT e.name, d.name AS department
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;
```

**Result:**

| name | department |
|------|-----------|
| Alice | Engineering |
| Bob | Marketing |
| Carol | Engineering |
| Dave | Sales |
| Eve | NULL |

> Eve appears with NULL department. HR still excluded (it's not in the left table).

**When to use:** You want **all** records from the main table, even those without related data.

---

## 🟠 RIGHT JOIN (RIGHT OUTER JOIN)

**Returns all rows from the right table + matching rows from the left. NULLs where no match.**

```sql
SELECT e.name, d.name AS department
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;
```

**Result:**

| name | department |
|------|-----------|
| Alice | Engineering |
| Carol | Engineering |
| Bob | Marketing |
| Dave | Sales |
| NULL | HR |

> HR appears with NULL employee. Eve is excluded.

**When to use:** Rarely — most developers rewrite as a LEFT JOIN with tables swapped. Same result, easier to read.

```sql
-- This RIGHT JOIN:
SELECT e.name, d.name FROM employees e RIGHT JOIN departments d ON e.department_id = d.id;

-- Is equivalent to this LEFT JOIN:
SELECT e.name, d.name FROM departments d LEFT JOIN employees e ON e.department_id = d.id;
```

---

## 🟣 FULL OUTER JOIN

**Returns all rows from both tables. NULLs where no match on either side.**

```
┌───────────┐   ┌───────────┐
│ employees │   │departments│
│ ██████████████████████████│
│ ██████████████████████████│
│           ├───┤           │
└───────────┘   └───────────┘
       all rows from both
```

```sql
SELECT e.name, d.name AS department
FROM employees e
FULL OUTER JOIN departments d ON e.department_id = d.id;
```

**Result:**

| name | department |
|------|-----------|
| Alice | Engineering |
| Bob | Marketing |
| Carol | Engineering |
| Dave | Sales |
| Eve | NULL |
| NULL | HR |

> Both Eve (no department) and HR (no employees) appear.

**When to use:** You want a complete picture of both tables, including unmatched rows on both sides.

> ⚠️ **MySQL note:** MySQL doesn't support `FULL OUTER JOIN`. Use `UNION` of LEFT + RIGHT JOIN instead.

```sql
-- MySQL workaround:
SELECT e.name, d.name AS department
FROM employees e LEFT JOIN departments d ON e.department_id = d.id
UNION
SELECT e.name, d.name AS department
FROM employees e RIGHT JOIN departments d ON e.department_id = d.id;
```

---

## 🔴 CROSS JOIN

**Returns every combination of rows (Cartesian product). No ON clause.**

```sql
SELECT e.name, d.name AS department
FROM employees e
CROSS JOIN departments d;
```

**Result:** 5 employees × 4 departments = **20 rows** (every possible pairing).

**When to use:** Generating combinations — sizes × colors, date ranges × categories, test data.

```sql
-- Practical example: generate a report template for all months × departments
SELECT m.month_name, d.name
FROM months m CROSS JOIN departments d;
```

---

## 🔄 SELF JOIN

**A table joined to itself — useful for hierarchies and comparisons.**

```sql
-- Find employees in the same department
SELECT e1.name, e2.name AS colleague
FROM employees e1
INNER JOIN employees e2
  ON e1.department_id = e2.department_id
  AND e1.id < e2.id;  -- Avoid duplicates and self-pairs
```

**Result:**

| name | colleague |
|------|-----------|
| Alice | Carol |

```sql
-- Manager hierarchy (if employees had a manager_id column)
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

---

## 🔗 Multiple JOINs

**Chain JOINs to connect 3+ tables.**

```sql
-- Employees + Departments + Projects
SELECT e.name, d.name AS department, p.title AS project
FROM employees e
INNER JOIN departments d ON e.department_id = d.id
INNER JOIN projects p ON e.id = p.assigned_to;
```

```sql
-- Mix JOIN types
SELECT e.name, d.name AS department, p.title AS project
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
LEFT JOIN projects p ON e.id = p.assigned_to;
```

> **Rule:** Each JOIN adds one table. Read left-to-right: start from the first table, join the second, then join the third to the result.

---

## 📈 JOIN with Aggregation

```sql
-- Count employees per department
SELECT d.name, COUNT(e.id) AS employee_count
FROM departments d
LEFT JOIN employees e ON d.id = e.department_id
GROUP BY d.name;
```

| name | employee_count |
|------|---------------|
| Engineering | 2 |
| Marketing | 1 |
| Sales | 1 |
| HR | 0 |

```sql
-- Average salary per department (only departments with employees)
SELECT d.name, AVG(e.salary) AS avg_salary
FROM departments d
INNER JOIN employees e ON d.id = e.department_id
GROUP BY d.name
HAVING AVG(e.salary) > 85000;
```

---

## 🚫 Anti Joins

**Find rows in one table that have NO match in another.**

```sql
-- Employees without a department (using LEFT JOIN + IS NULL)
SELECT e.name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
WHERE d.id IS NULL;
-- Result: Eve

-- Departments with no employees (using NOT EXISTS)
SELECT d.name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1 FROM employees e WHERE e.department_id = d.id
);
-- Result: HR

-- Using NOT IN (careful with NULLs!)
SELECT d.name
FROM departments d
WHERE d.id NOT IN (
    SELECT department_id FROM employees WHERE department_id IS NOT NULL
);
```

> ⚠️ `NOT IN` returns no rows if the subquery contains NULL. Always filter NULLs or prefer `NOT EXISTS`.

---

## ✅ Semi Joins

**Find rows in one table that HAVE a match in another (without duplicating).**

```sql
-- Departments that have at least one employee
SELECT d.name
FROM departments d
WHERE EXISTS (
    SELECT 1 FROM employees e WHERE e.department_id = d.id
);
-- Result: Engineering, Marketing, Sales
```

> **Why not INNER JOIN?** If a department has 5 employees, INNER JOIN returns 5 rows. EXISTS returns 1 row per department.

---

## ↔️ LATERAL JOIN

**Run a subquery for each row of the outer table (like a correlated subquery in the FROM clause).**

```sql
-- Top 2 highest-paid employees per department (PostgreSQL)
SELECT d.name, t.employee_name, t.salary
FROM departments d
CROSS JOIN LATERAL (
    SELECT e.name AS employee_name, e.salary
    FROM employees e
    WHERE e.department_id = d.id
    ORDER BY e.salary DESC
    LIMIT 2
) t;
```

> **Supported:** PostgreSQL, MySQL 8.0+ (`LATERAL`), SQL Server (`CROSS APPLY` / `OUTER APPLY`).

```sql
-- SQL Server equivalent
SELECT d.name, t.employee_name, t.salary
FROM departments d
CROSS APPLY (
    SELECT TOP 2 e.name AS employee_name, e.salary
    FROM employees e
    WHERE e.department_id = d.id
    ORDER BY e.salary DESC
) t;
```

---

## ⚡ Performance Tips

| Tip | Why |
|-----|-----|
| **Index JOIN columns** | `CREATE INDEX idx_dept_id ON employees(department_id)` — huge speed boost |
| **Use INNER JOIN over OUTER when possible** | Optimizer has more options with smaller result sets |
| **Filter early with WHERE** | Reduce rows before joining, not after |
| **Prefer EXISTS over IN for subqueries** | EXISTS stops at first match; IN evaluates all |
| **Avoid SELECT * in JOINs** | Fetch only the columns you need |
| **Use EXPLAIN / EXPLAIN ANALYZE** | See the actual execution plan |
| **Watch for N+1 in ORMs** | Check that your ORM generates proper JOINs, not per-row queries |

```sql
-- Always check your query plan
EXPLAIN ANALYZE
SELECT e.name, d.name
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;
```

---

## Related Cheat Sheets

- [Git Cheat Sheet](https://github.com/atryx/git-cheatsheet)
- [Docker Cheat Sheet](https://github.com/atryx/docker-cheatsheet)
- [Regex Cheat Sheet](https://github.com/atryx/regex-cheatsheet)
- [Linux One-Liners](https://github.com/atryx/linux-one-liners)
- [Prompt Engineering Cheat Sheet](https://github.com/atryx/prompt-engineering-cheatsheet)
- [PostgreSQL vs MySQL](https://github.com/atryx/postgres-vs-mysql)

---

## Contributing

Found a missing pattern? See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

---

> **Last updated:** April 2026 | Works with PostgreSQL, MySQL, SQL Server, SQLite
