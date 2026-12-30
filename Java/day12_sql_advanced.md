# 📘 Day 12 — Advanced SQL: CTEs, Window Functions, Indexes, Procedures, Transactions

**Duration**: ~5 hours
**Goal**: Answer the SQL questions that separate a developer who "knows SELECT" from one who has worked with a real database: ranking and running totals, reading an execution plan, choosing an index, isolation levels and deadlocks.

---

## 📑 Table of Contents

1. [CTEs — Common Table Expressions](#1-ctes--common-table-expressions)
   - 1.1 Why and How
   - 1.2 Several CTEs
   - 1.3 Recursive CTEs
   - 1.4 CTE vs Temp Table vs Derived Table vs View
   - 1.5 Protecting a Recursion Against Cycles
2. [CASE and NULL Functions](#2-case-and-null-functions)
3. [Window Functions](#3-window-functions)
   - 3.1 The Idea
   - 3.2 ROW_NUMBER, RANK, DENSE_RANK, NTILE
   - 3.3 Top N per Group
   - 3.4 LAG and LEAD
   - 3.5 Running Totals and Moving Averages
   - 3.6 Frames — ROWS vs RANGE
   - 3.7 FIRST_VALUE and the LAST_VALUE Trap
   - 3.8 Gaps and Islands
   - 3.9 Workshop — Sessions, Overlaps and Cohorts
   - 3.10 Window Function, Self Join or Subquery?
   - 3.11 Paper Exercise — Fill In the Columns
4. [Indexes and Query Optimization](#4-indexes-and-query-optimization)
   - 4.1 What an Index Is
   - 4.2 Clustered vs Non-Clustered
   - 4.3 Composite Indexes and Column Order
   - 4.4 Covering Indexes and Key Lookups
   - 4.5 Unique, Filtered and Full-Text Indexes
   - 4.6 Seek vs Scan and Sargability
   - 4.7 Reading an Execution Plan
   - 4.8 When Not to Index
   - 4.9 Tuning a Slow Query Step by Step
   - 4.10 An Index Experiment You Can Run Yourself
   - 4.11 Workshop — A Slow Dashboard Procedure
   - 4.12 When One Table Gets Too Big
   - 4.13 Query Hints
5. [Stored Procedures, Functions, Triggers, Cursors](#5-stored-procedures-functions-triggers-cursors)
   - 5.1 Procedures · 5.2 Error Handling · 5.3 Dynamic SQL · 5.4 Functions
   - 5.5 Triggers · 5.6 Cursors · 5.7 T-SQL vs PL/SQL · 5.8 Workshop: Staging Import
6. [Normalization](#6-normalization)
   - 6.1 The Problem · 6.2 The Normal Forms · 6.3 Denormalization · 6.4 Workshop
7. [Transactions, Isolation and Locking](#7-transactions-isolation-and-locking)
   - 7.1 ACID · 7.2 Read Phenomena · 7.3 Isolation Levels · 7.4 Locks
   - 7.5 Pessimistic vs Optimistic · 7.6 Deadlocks · 7.7 Two-Session Demos · 7.8 From Spring's Side · 7.9 Row Versioning
8. [Temp Tables, MERGE, PIVOT](#8-temp-tables-merge-pivot)
   - 8.1 Temp Tables · 8.2 MERGE · 8.3 PIVOT · 8.4 Passing a List to a Procedure · 8.5 JSON
9. [String and Date Functions](#9-string-and-date-functions)
10. [Views](#10-views)
11. [Practice — Solved](#11-practice--solved)
12. [Common Mistakes & Anti-Patterns (10)](#12-common-mistakes--anti-patterns)
13. [Interview Questions & Answers (60+)](#13-interview-questions--answers)

---

> [!NOTE]
> The examples continue with the practice tables of Day 11: `employees`, `departments`, `patients`, `visits`. Two more are used today:

```sql
SELECT * FROM sales;
```
**Result**:

| sale_date  | region | amount |
|------------|--------|--------|
| 2024-01-05 | North  | 100    |
| 2024-01-20 | South  | 200    |
| 2024-02-03 | North  | 150    |
| 2024-02-03 | South  | 50     |
| 2024-02-18 | North  | 250    |
| 2024-03-09 | South  | 300    |
| 2024-03-15 | North  | 50     |

```sql
SELECT * FROM attendance WHERE emp = 'Asha';       -- P = present, A = absent
```
**Result**:

| emp  |    day     | status |
|------|------------|--------|
| Asha | 2024-03-04 | P      |
| Asha | 2024-03-05 | A      |
| Asha | 2024-03-06 | A      |
| Asha | 2024-03-07 | A      |
| Asha | 2024-03-08 | P      |

The syntax is T-SQL. Result tables were produced by running the query, in an equivalent standard form where a feature exists only in SQL Server. SQL Server plans, lock behaviour and procedure code are described, not captured from a run; the plans in §4.10 are real ones from SQLite.

---

## 1. CTEs — Common Table Expressions

### 1.1 Why and How

> A **CTE** is a named query that exists only for the one statement that follows it. It makes a query readable from top to bottom.

```sql
WITH dept_avg AS (
    SELECT dept_id, AVG(salary * 1.0) AS avg_salary
    FROM employees
    GROUP BY dept_id
)
SELECT e.name, e.salary, a.avg_salary
FROM employees e
JOIN dept_avg a ON a.dept_id = e.dept_id
WHERE e.salary > a.avg_salary
ORDER BY e.name;
```
**Result**:

|  name  | salary | avg_salary |
|--------|--------|------------|
| Asha   | 120000 | 100000.0   |
| Esha   | 75000  | 72500.0    |
| Farhan | 85000  | 72500.0    |

It is the same as Day 11's derived table, but named and placed before its use. In T-SQL the previous statement must end with a semicolon; that is why you see `;WITH` in old scripts.

> [!IMPORTANT]
> **A CTE in SQL Server is not stored anywhere.** It is only a name for the text. If you refer to it three times, its query may **run three times**. If the result is expensive and used repeatedly, write it to a temp table.

### 1.2 Several CTEs

Separate them with commas; a later one may use an earlier one.

```sql
WITH monthly AS (
    SELECT MONTH(sale_date) AS m, SUM(amount) AS total
    FROM sales
    GROUP BY MONTH(sale_date)
),
overall AS (
    SELECT AVG(total * 1.0) AS avg_month FROM monthly
)
SELECT m.m AS month, m.total, CAST(o.avg_month AS DECIMAL(10,2)) AS avg_month,
       CASE WHEN m.total > o.avg_month THEN 'above' ELSE 'below' END AS verdict
FROM monthly m CROSS JOIN overall o
ORDER BY m.m;
```
**Result**:

| month | total | avg_month | verdict |
|-------|-------|-----------|---------|
| 1     | 300   | 366.67    | below   |
| 2     | 450   | 366.67    | above   |
| 3     | 350   | 366.67    | below   |

### 1.3 Recursive CTEs

A CTE that refers to itself. It has two parts joined by `UNION ALL`:

```
WITH cte AS (
    anchor query          ← runs once: the starting rows
    UNION ALL
    recursive query       ← runs again and again on the rows of the PREVIOUS round,
)                            until it returns no rows
```

**The organisation chart**, for any number of levels:

```sql
WITH org AS (
    SELECT id, name, manager_id, 0 AS lvl, CAST(name AS VARCHAR(200)) AS path
    FROM employees
    WHERE manager_id IS NULL                              -- anchor: the top
    UNION ALL
    SELECT e.id, e.name, e.manager_id, o.lvl + 1, CAST(o.path + ' > ' + e.name AS VARCHAR(200))
    FROM employees e
    JOIN org o ON e.manager_id = o.id                     -- recursion: the people below
)
SELECT lvl, name, path FROM org ORDER BY path;
```
**Result**:

| lvl |  name  |         path         |
|-----|--------|----------------------|
| 0   | Asha   | Asha                 |
| 1   | Bilal  | Asha > Bilal         |
| 1   | Chitra | Asha > Chitra        |
| 1   | Dev    | Asha > Dev           |
| 2   | Esha   | Asha > Dev > Esha    |
| 1   | Farhan | Asha > Farhan        |
| 2   | Gita   | Asha > Farhan > Gita |
| 1   | Hari   | Asha > Hari          |

```
Round 0 (anchor)   Asha
Round 1            Bilal, Chitra, Dev, Farhan, Hari      manager is Asha
Round 2            Esha (Dev), Gita (Farhan)
Round 3            nobody → stop
```

**Generating a series of dates** — needed for "show days without data as 0":

```sql
WITH days AS (
    SELECT CAST('2024-03-01' AS DATE) AS d
    UNION ALL
    SELECT DATEADD(DAY, 1, d) FROM days WHERE d < '2024-03-05'
)
SELECT days.d, COUNT(v.id) AS admissions
FROM days LEFT JOIN visits v ON v.admitted = days.d
GROUP BY days.d
ORDER BY days.d
OPTION (MAXRECURSION 400);
```
**Result**:

|     d      | admissions |
|------------|------------|
| 2024-03-01 | 0          |
| 2024-03-02 | 0          |
| 2024-03-03 | 0          |
| 2024-03-04 | 0          |
| 2024-03-05 | 1          |

> [!CAUTION]
> SQL Server stops after **100** levels by default ("The maximum recursion 100 has been exhausted"). Raise it with `OPTION (MAXRECURSION n)`; `0` means no limit. If the data contains a cycle (A manages B, B manages A), the recursion never ends by itself: keep a `path` and stop when an id is already in it.

MySQL and PostgreSQL need the word `RECURSIVE`: `WITH RECURSIVE org AS (…)`. Oracle also offers the older `CONNECT BY PRIOR`, which you may know from PL/SQL.

### 1.4 CTE vs Temp Table vs Derived Table vs View

| | CTE | Derived table | Temp table `#t` | Table variable `@t` | View |
|---|---|---|---|---|---|
| Lives for | One statement | One statement | The session or procedure | The batch or procedure | Until dropped |
| Stored | ❌ | ❌ | ✅ in `tempdb` | ✅ in `tempdb` | Only the text |
| Used several times | Re-evaluated | Must be repeated | ✅ | ✅ | Re-evaluated |
| Indexes | ❌ | ❌ | ✅ | Limited | Only an indexed view |
| Statistics | — | — | ✅ | ❌ | — |
| Recursion | ✅ | ❌ | ❌ | ❌ | ✅ through a CTE inside |

### 1.5 Protecting a Recursion Against Cycles

Bad data exists: A reports to B, B to C, and C to A. Without protection the query runs until `MAXRECURSION` stops it with an error. Keep the path of visited ids and do not enter one twice:

```sql
WITH emp AS (SELECT * FROM (VALUES (1, 'A', 3), (2, 'B', 1), (3, 'C', 2)) v(id, name, manager_id)),
walk AS (
    SELECT id, name, 0 AS lvl, CAST('/1/' AS VARCHAR(200)) AS path FROM emp WHERE id = 1
    UNION ALL
    SELECT e.id, e.name, w.lvl + 1, CAST(w.path + CAST(e.id AS VARCHAR(10)) + '/' AS VARCHAR(200))
    FROM emp e JOIN walk w ON e.manager_id = w.id
    WHERE w.path NOT LIKE '%/' + CAST(e.id AS VARCHAR(10)) + '/%'      -- not visited yet
)
SELECT lvl, name, path FROM walk ORDER BY lvl;
```
**Result**:

| lvl | name |  path   |
|-----|------|---------|
| 0   | A    | /1/     |
| 1   | B    | /1/2/   |
| 2   | C    | /1/2/3/ |

The slashes matter: without them, id 1 would be "found" inside id 11. A graph search needs the same `visited` set in Java.

---

## 2. CASE and NULL Functions

```sql
SELECT name, salary,
       CASE WHEN salary >= 100000 THEN 'high'            -- searched CASE: the first TRUE wins
            WHEN salary >= 75000  THEN 'medium'
            ELSE 'low' END AS band,
       CASE dept_id WHEN 1 THEN 'Tech' WHEN 2 THEN 'People' ELSE 'Other' END AS area
FROM employees
ORDER BY id;
```
**Result**:

|  name  | salary |  band  |  area  |
|--------|--------|--------|--------|
| Asha   | 120000 | high   | Tech   |
| Bilal  | 90000  | medium | Tech   |
| Chitra | 90000  | medium | Tech   |
| Dev    | 70000  | low    | People |
| Esha   | 75000  | medium | People |
| Farhan | 85000  | medium | Other  |
| Gita   | 60000  | low    | Other  |
| Hari   | 50000  | low    | Other  |

- Conditions are checked from top to bottom, so put the strictest first
- Without `ELSE` the result is NULL
- `CASE dept_id WHEN NULL` never matches, because it means `dept_id = NULL`. Use `WHEN dept_id IS NULL`
- It works in `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY` and inside aggregates

**A custom sort order with `CASE`:**

```sql
SELECT DISTINCT ward FROM visits
ORDER BY CASE ward WHEN 'ICU' THEN 1 WHEN 'ER' THEN 2 ELSE 3 END;
```
**Result**:

| ward |
|------|
| ICU  |
| ER   |
| OPD  |

(T-SQL requires `ORDER BY` items to be in the list for `SELECT DISTINCT`, so there you write `SELECT ward … GROUP BY ward ORDER BY CASE …`.)

| Function | Database | Meaning |
|---|---|---|
| `IIF(cond, a, b)` | SQL Server | A short `CASE` |
| `DECODE(x, 1, 'a', 2, 'b', 'c')` | Oracle | A simple `CASE`; treats NULL = NULL as true |
| `COALESCE(a, b, …)` | All | First non-null |
| `ISNULL(a, b)` / `IFNULL` / `NVL` | SQL Server / MySQL / Oracle | Two-argument version |
| `NULLIF(a, b)` | All | NULL if equal: prevents division by zero |

```sql
SELECT d.name,
       SUM(a.hours) AS hours,
       COUNT(DISTINCT a.emp_id) AS people,
       SUM(a.hours) / NULLIF(COUNT(DISTINCT a.emp_id), 0) AS hours_per_person
FROM departments d
LEFT JOIN employees e   ON e.dept_id = d.id
LEFT JOIN assignments a ON a.emp_id = e.id
GROUP BY d.name
ORDER BY d.name;
```
**Result**:

|  name   | hours | people | hours_per_person |
|---------|-------|--------|------------------|
| Finance | 30    | 1      | 30               |
| HR      | 90    | 1      | 90               |
| IT      | 300   | 3      | 100              |
| Legal   | NULL  | 0      | NULL             |

Without `NULLIF`, Legal would stop the whole report with "Divide by zero error encountered".

---

## 3. Window Functions

### 3.1 The Idea

> A **window function** calculates over a set of related rows **without collapsing them** into one.

```
GROUP BY                                 Window function
┌──────┬──────┐                          ┌──────┬──────┬─────────┐
│ IT   │ 120  │                          │ IT   │ 120  │ sum 300 │
│ IT   │  90  │ ──►  IT 300              │ IT   │  90  │ sum 300 │   every row stays,
│ IT   │  90  │                          │ IT   │  90  │ sum 300 │   the result is added
└──────┴──────┘                          └──────┴──────┴─────────┘
```

```sql
SELECT name, dept_id, salary,
       SUM(salary) OVER (PARTITION BY dept_id)                        AS dept_total,
       CAST(100.0 * salary / SUM(salary) OVER (PARTITION BY dept_id) AS DECIMAL(5,1)) AS pct,
       COUNT(*) OVER ()                                               AS all_rows
FROM employees
WHERE dept_id IS NOT NULL
ORDER BY dept_id, salary DESC, id;
```
**Result**:

|  name  | dept_id | salary | dept_total | pct  | all_rows |
|--------|---------|--------|------------|------|----------|
| Asha   | 1       | 120000 | 300000     | 40.0 | 7        |
| Bilal  | 1       | 90000  | 300000     | 30.0 | 7        |
| Chitra | 1       | 90000  | 300000     | 30.0 | 7        |
| Esha   | 2       | 75000  | 145000     | 51.7 | 7        |
| Dev    | 2       | 70000  | 145000     | 48.3 | 7        |
| Farhan | 3       | 85000  | 145000     | 58.6 | 7        |
| Gita   | 3       | 60000  | 145000     | 41.4 | 7        |

```
function(...) OVER ( PARTITION BY …   which rows belong together (optional)
                     ORDER BY …       in which order (needed for ranking, running totals)
                     ROWS BETWEEN …   how much of the partition (optional frame) )
```

They are calculated in the `SELECT` step, after `WHERE`, `GROUP BY` and `HAVING`. You therefore **cannot** use them in `WHERE`; wrap the query in a CTE.

### 3.2 ROW_NUMBER, RANK, DENSE_RANK, NTILE

```sql
SELECT name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC, id) AS row_num,
       RANK()       OVER (ORDER BY salary DESC)     AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC)     AS dense_rnk,
       NTILE(3)     OVER (ORDER BY salary DESC, id) AS third
FROM employees
ORDER BY salary DESC, id;
```
**Result**:

|  name  | salary | row_num | rnk | dense_rnk | third |
|--------|--------|---------|-----|-----------|-------|
| Asha   | 120000 | 1       | 1   | 1         | 1     |
| Bilal  | 90000  | 2       | 2   | 2         | 1     |
| Chitra | 90000  | 3       | 2   | 2         | 1     |
| Farhan | 85000  | 4       | 4   | 3         | 2     |
| Esha   | 75000  | 5       | 5   | 4         | 2     |
| Dev    | 70000  | 6       | 6   | 5         | 2     |
| Gita   | 60000  | 7       | 7   | 6         | 3     |
| Hari   | 50000  | 8       | 8   | 7         | 3     |

| Function | Ties | After a tie | Use for |
|---|---|---|---|
| `ROW_NUMBER()` | Different numbers | Continues: 1, 2, 3, 4 | Exactly one row per group, paging, deleting duplicates |
| `RANK()` | Same number | **Gap**: 1, 2, 2, 4 | Sports ranking |
| `DENSE_RANK()` | Same number | No gap: 1, 2, 2, 3 | "Nth highest" |
| `NTILE(n)` | — | n groups of nearly equal size | Quartiles, percentiles |

**Analogy**: two athletes share silver. `RANK` gives the next one 4th place, as in the Olympics; `DENSE_RANK` gives bronze.

> [!CAUTION]
> **`ROW_NUMBER()` with ties in the `ORDER BY` is not deterministic**: Bilal and Chitra could swap between two runs. Add a unique column such as `id`.

### 3.3 Top N per Group

The most frequently asked window-function question. Learn this pattern by heart:

```sql
WITH ranked AS (
    SELECT d.name AS department, e.name, e.salary,
           DENSE_RANK() OVER (PARTITION BY e.dept_id ORDER BY e.salary DESC) AS rnk
    FROM employees e JOIN departments d ON d.id = e.dept_id
)
SELECT department, name, salary
FROM ranked
WHERE rnk <= 2
ORDER BY department, salary DESC, name;
```
**Result**:

| department |  name  | salary |
|------------|--------|--------|
| Finance    | Farhan | 85000  |
| Finance    | Gita   | 60000  |
| HR         | Esha   | 75000  |
| HR         | Dev    | 70000  |
| IT         | Asha   | 120000 |
| IT         | Bilal  | 90000  |
| IT         | Chitra | 90000  |

- `DENSE_RANK`: the top 2 different **salaries**, so IT returns three people
- `ROW_NUMBER`: exactly 2 **people** per department

Ask which one is wanted.

### 3.4 LAG and LEAD

They look at the previous or next row, without a self join.

```sql
WITH monthly AS (
    SELECT MONTH(sale_date) AS m, SUM(amount) AS total FROM sales GROUP BY MONTH(sale_date)
)
SELECT m, total,
       LAG(total)  OVER (ORDER BY m)          AS previous,
       total - LAG(total) OVER (ORDER BY m)   AS change,
       LEAD(total, 1, 0) OVER (ORDER BY m)    AS next_or_0
FROM monthly;
```
**Result**:

| m | total | previous | change | next_or_0 |
|---|-------|----------|--------|-----------|
| 1 | 300   | NULL     | NULL   | 450       |
| 2 | 450   | 300      | 150    | 350       |
| 3 | 350   | 450      | -100   | 0         |

The arguments are `(column, offset, default)`. The first row has no previous one, so it gets NULL unless you give a default.

**Days since the previous visit of the same patient:**

```sql
SELECT p.name, v.admitted,
       DATEDIFF(DAY, LAG(v.admitted) OVER (PARTITION BY v.patient_id ORDER BY v.admitted), v.admitted) AS days_since_last
FROM visits v JOIN patients p ON p.id = v.patient_id
WHERE p.name IN ('Amit', 'Carl')
ORDER BY p.name, v.admitted;
```
**Result**:

| name |  admitted  | days_since_last |
|------|------------|-----------------|
| Amit | 2024-01-05 | NULL            |
| Amit | 2024-02-10 | 36              |
| Amit | 2024-02-15 | 5               |
| Carl | 2023-12-15 | NULL            |
| Carl | 2024-02-01 | 48              |

`PARTITION BY` prevents Carl's first visit from being compared with Amit's last.

### 3.5 Running Totals and Moving Averages

```sql
SELECT sale_date, region, amount,
       SUM(amount) OVER (ORDER BY sale_date, region
                         ROWS UNBOUNDED PRECEDING)                         AS running_total,
       SUM(amount) OVER (PARTITION BY region ORDER BY sale_date
                         ROWS UNBOUNDED PRECEDING)                         AS running_in_region,
       AVG(amount * 1.0) OVER (ORDER BY sale_date, region
                         ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)         AS moving_avg_3
FROM sales
ORDER BY sale_date, region;
```
**Result**:

| sale_date  | region | amount | running_total | running_in_region | moving_avg_3 |
|------------|--------|--------|---------------|-------------------|--------------|
| 2024-01-05 | North  | 100    | 100           | 100               | 100.0        |
| 2024-01-20 | South  | 200    | 300           | 200               | 150.0        |
| 2024-02-03 | North  | 150    | 450           | 250               | 150.0        |
| 2024-02-03 | South  | 50     | 500           | 250               | 133.33       |
| 2024-02-18 | North  | 250    | 750           | 500               | 150.0        |
| 2024-03-09 | South  | 300    | 1050          | 550               | 200.0        |
| 2024-03-15 | North  | 50     | 1100          | 550               | 200.0        |

### 3.6 Frames — ROWS vs RANGE

The **frame** says which rows of the partition are included.

```
PARTITION (all rows of the group, ordered)
┌───┬───┬───┬───┬───┬───┬───┐
│ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │         current row = 4
└───┴───┴───┴───┴───┴───┴───┘
 ◄──────────────►                      ROWS UNBOUNDED PRECEDING  (up to the current row)
         ◄──────►                      ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
         ◄──────────►                  ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
 ◄──────────────────────────►          ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
```

> [!IMPORTANT]
> **If you write `ORDER BY` without a frame, the default is `RANGE UNBOUNDED PRECEDING`**, and `RANGE` includes all rows that **tie** with the current one.

```sql
SELECT sale_date, region, amount,
       SUM(amount) OVER (ORDER BY sale_date)                             AS default_range,
       SUM(amount) OVER (ORDER BY sale_date ROWS UNBOUNDED PRECEDING)    AS rows_frame
FROM sales
WHERE sale_date BETWEEN '2024-01-20' AND '2024-02-18'
ORDER BY sale_date, region;
```
**Result**:

| sale_date  | region | amount | default_range | rows_frame |
|------------|--------|--------|---------------|------------|
| 2024-01-20 | South  | 200    | 200           | 200        |
| 2024-02-03 | North  | 150    | 400           | 350        |
| 2024-02-03 | South  | 50     | 400           | 400        |
| 2024-02-18 | North  | 250    | 650           | 650        |

On 3 February there are two sales. `RANGE` gives both rows the total **after both**, `ROWS` adds one at a time. (With `ROWS`, which of the two comes first is not defined; add `region` to the `ORDER BY` to fix it.) With unique dates in the test data you never notice the difference. `ROWS` is also faster in SQL Server, because `RANGE` uses a work table on disk.

### 3.7 FIRST_VALUE and the LAST_VALUE Trap

```sql
SELECT name, salary,
       FIRST_VALUE(name) OVER (ORDER BY salary DESC, id)                 AS best_paid,
       LAST_VALUE(name)  OVER (ORDER BY salary DESC, id)                 AS wrong_last,
       LAST_VALUE(name)  OVER (ORDER BY salary DESC, id
            ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)    AS lowest_paid
FROM employees
WHERE dept_id = 1
ORDER BY salary DESC, id;
```
**Result**:

|  name  | salary | best_paid | wrong_last | lowest_paid |
|--------|--------|-----------|------------|-------------|
| Asha   | 120000 | Asha      | Asha       | Chitra      |
| Bilal  | 90000  | Asha      | Bilal      | Chitra      |
| Chitra | 90000  | Asha      | Chitra     | Chitra      |

`LAST_VALUE` seems to be broken, because the default frame ends at the **current row**, so the last value is the row itself. Give the full frame, or use `FIRST_VALUE` with the opposite order.

### 3.8 Gaps and Islands

*"Find employees with three or more consecutive days of absence."* This is a well-known hard question with an elegant solution.

**The trick**: subtract a row number from the date. For consecutive days both grow by one, so the difference stays **constant** and identifies the group.

```sql
WITH absent AS (
    SELECT emp, day,
           DATEADD(DAY, -ROW_NUMBER() OVER (PARTITION BY emp ORDER BY day), day) AS grp
    FROM attendance
    WHERE status = 'A'
)
SELECT emp, day, grp FROM absent ORDER BY emp, day;
```
**Result**:

| emp  |    day     |    grp     |
|------|------------|------------|
| Asha | 2024-03-05 | 2024-03-04 |
| Asha | 2024-03-06 | 2024-03-04 |
| Asha | 2024-03-07 | 2024-03-04 |
| Dev  | 2024-03-04 | 2024-03-03 |
| Dev  | 2024-03-06 | 2024-03-04 |
| Dev  | 2024-03-07 | 2024-03-04 |

Dev's 4 March stands alone; 6 and 7 March share a group. Now group and count:

```sql
WITH absent AS ( … as above … )
SELECT emp, MIN(day) AS from_day, MAX(day) AS to_day, COUNT(*) AS days
FROM absent
GROUP BY emp, grp
HAVING COUNT(*) >= 3;
```
**Result**:

| emp  |  from_day  |   to_day   | days |
|------|------------|------------|------|
| Asha | 2024-03-05 | 2024-03-07 | 3    |

> [!TIP]
> **From Your Project**: This is a natural question for the Timesheet & Attendance project. Mention the catch yourself: weekends and holidays break the chain of dates. The solution is to number the days of a **working-day calendar** first and use that number instead of the date.

### 3.9 Workshop — Sessions, Overlaps and Cohorts

Three harder patterns. Each uses the same two-step thinking: **mark** the row where something new starts, then make a **running sum** of the marks to get a group number.

**Pattern 1 — Sessions**: a new session begins after more than 30 minutes without activity.

```sql
WITH clicks(usr, minute) AS (VALUES ('asha', 0), ('asha', 10), ('asha', 25), ('asha', 90), ('asha', 95), ('dev', 5), ('dev', 50)),
marked AS (
    SELECT usr, minute,
           CASE WHEN minute - LAG(minute) OVER (PARTITION BY usr ORDER BY minute) <= 30 THEN 0 ELSE 1 END AS is_new
    FROM clicks
),
grouped AS (
    SELECT usr, minute,
           SUM(is_new) OVER (PARTITION BY usr ORDER BY minute ROWS UNBOUNDED PRECEDING) AS session_no
    FROM marked
)
SELECT usr, session_no, MIN(minute) AS started, MAX(minute) AS ended, COUNT(*) AS clicks
FROM grouped
GROUP BY usr, session_no
ORDER BY usr, session_no;
```
**Result**:

| usr  | session_no | started | ended | clicks |
|------|------------|---------|-------|--------|
| asha | 1          | 0       | 25    | 3      |
| asha | 2          | 90      | 95    | 2      |
| dev  | 1          | 5       | 5     | 1      |
| dev  | 2          | 50      | 50    | 1      |

The first click of each user has `LAG = NULL`. The comparison is UNKNOWN, so `ELSE 1` marks it as new. The order of the `CASE` branches was chosen for exactly that reason.

**Pattern 2 — Merge overlapping periods**: a bed was booked for several overlapping stays; when was it really occupied?

```sql
WITH stays(s, e) AS (VALUES (1, 5), (3, 8), (4, 6), (10, 12), (12, 15), (20, 21)),
marked AS (
    SELECT s, e,
           CASE WHEN s <= MAX(e) OVER (ORDER BY s, e ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING)
                THEN 0 ELSE 1 END AS is_new
    FROM stays
),
grouped AS (
    SELECT s, e, SUM(is_new) OVER (ORDER BY s, e ROWS UNBOUNDED PRECEDING) AS grp FROM marked
)
SELECT MIN(s) AS from_day, MAX(e) AS to_day FROM grouped GROUP BY grp ORDER BY from_day;
```
**Result**:

| from_day | to_day |
|----------|--------|
| 1        | 8      |
| 10       | 15     |
| 20       | 21     |

Comparing with the **maximum of all earlier ends** is the important part. `LAG(e)` alone fails when a short stay lies completely inside a longer one: after (3, 8) and (4, 6), a stay starting on day 7 would look like a new period. The Java version of this problem, "merge intervals", is a DSA classic, so you prepare for two rounds at once.

**Pattern 3 — Cohort**: in which month did each patient first come, and how many of them came back in a later month?

```sql
WITH f AS (
    SELECT patient_id, FORMAT(admitted, 'yyyy-MM') AS mon,
           MIN(FORMAT(admitted, 'yyyy-MM')) OVER (PARTITION BY patient_id) AS cohort
    FROM visits
)
SELECT cohort,
       COUNT(DISTINCT patient_id)                                      AS patients,
       COUNT(DISTINCT CASE WHEN mon > cohort THEN patient_id END)      AS came_back
FROM f
GROUP BY cohort
ORDER BY cohort;
```
**Result**:

| cohort  | patients | came_back |
|---------|----------|-----------|
| 2023-12 | 1        | 1         |
| 2024-01 | 2        | 2         |
| 2024-02 | 1        | 0         |

### 3.10 Window Function, Self Join or Subquery?

The same requirement, "each employee with the difference to the best salary of the department", in three forms:

```sql
-- 1) Window function: one pass over the table
SELECT name, MAX(salary) OVER (PARTITION BY dept_id) - salary AS gap
FROM employees WHERE dept_id = 1 ORDER BY id;
```
**Result**:

|  name  |  gap  |
|--------|-------|
| Asha   | 0     |
| Bilal  | 30000 |
| Chitra | 30000 |

```sql
-- 2) Correlated subquery: logically one lookup per row
SELECT e.name, (SELECT MAX(x.salary) FROM employees x WHERE x.dept_id = e.dept_id) - e.salary AS gap
FROM employees e WHERE e.dept_id = 1;

-- 3) Join with a grouped derived table: two passes
SELECT e.name, m.top - e.salary AS gap
FROM employees e
JOIN (SELECT dept_id, MAX(salary) AS top FROM employees GROUP BY dept_id) m ON m.dept_id = e.dept_id
WHERE e.dept_id = 1;
```

| | Window | Correlated subquery | Join + `GROUP BY` |
|---|---|---|---|
| Reads the table | Once | Logically once per row | Twice |
| NULL department | One partition of its own | No match: gap is NULL | The row disappears |
| Works in very old databases | ❌ | ✅ | ✅ |
| Readability with 4 or more measures | ✅ Best | ❌ | ⚠️ |

An index on `(dept_id, salary)` helps all three: the window function finds the rows already sorted and needs no sort step.

### 3.11 Paper Exercise — Fill In the Columns

Cover the result, take a pencil and fill in all five columns for each row. If you get them all right, you are ready for any ranking question.

```
ward   nurse   patients
ICU    Asha    4
ICU    Bina    6
ICU    Carl    6
OPD    Dev     9
OPD    Esha    3
```

```sql
WITH t(ward, nurse, patients) AS (VALUES ('ICU', 'Asha', 4), ('ICU', 'Bina', 6), ('ICU', 'Carl', 6), ('OPD', 'Dev', 9), ('OPD', 'Esha', 3))
SELECT ward, nurse, patients,
       RANK()       OVER (PARTITION BY ward ORDER BY patients DESC)                             AS c1,
       DENSE_RANK() OVER (ORDER BY patients DESC)                                               AS c2,
       SUM(patients) OVER (PARTITION BY ward ORDER BY nurse ROWS UNBOUNDED PRECEDING)           AS c3,
       LEAD(nurse)  OVER (PARTITION BY ward ORDER BY nurse)                                     AS c4,
       patients - AVG(patients) OVER (PARTITION BY ward)                                        AS c5
FROM t
ORDER BY ward, nurse;
```
**Result**:

| ward | nurse | patients | c1 | c2 | c3 |  c4  | c5 |
|------|-------|----------|----|----|----|------|----|
| ICU  | Asha  | 4        | 3  | 3  | 4  | Bina | -1 |
| ICU  | Bina  | 6        | 1  | 2  | 10 | Carl | 1  |
| ICU  | Carl  | 6        | 1  | 2  | 16 | NULL | 1  |
| OPD  | Dev   | 9        | 1  | 1  | 9  | Esha | 3  |
| OPD  | Esha  | 3        | 2  | 4  | 12 | NULL | -3 |

- `c1` for Asha is 3, not 2: `RANK` leaves a gap after the tie
- `c2` ignores the ward: Dev is 1st in the hospital, Bina and Carl share 2nd place
- `c4` is NULL for the last nurse of **each** ward
- `c5` uses integer division in T-SQL: the ICU average 5.33 becomes 5. Write `AVG(patients * 1.0)` for the exact value

---

## 4. Indexes and Query Optimization

### 4.1 What an Index Is

> An **index** is a separate, **sorted** structure that lets the database find rows without reading the whole table.

**Analogy**: to find "deadlock" in a 900-page book you can read every page (**table scan**) or look in the index at the back, which is sorted and tells you the page number (**index seek**).

SQL Server stores indexes as **B+ trees**:

```
                         ┌───────────────┐
                         │   50  |  100  │                     root page
                         └──┬────┬────┬──┘
              ┌─────────────┘    │    └─────────────┐
        ┌─────┴─────┐      ┌─────┴─────┐      ┌─────┴─────┐
        │ 10 | 30   │      │ 60 | 80   │      │ 120 | 150 │    intermediate level
        └─────┬─────┘      └─────┬─────┘      └─────┬─────┘
     ┌────────┴──┐       ┌───────┴───┐        ┌─────┴─────┐
     │1..9│10..29│ ◄───► │50..59│60… │ ◄────► │100…│120…  │    leaf pages, linked in both
     └───────────┘       └───────────┘        └───────────┘    directions → fast range scans
```

Three or four levels are enough for hundreds of millions of rows. A lookup reads 3–4 pages of 8 KB instead of the complete table: **O(log n)** instead of O(n).

**The price**: every `INSERT`, `DELETE` and relevant `UPDATE` must change every affected index, and each index takes disk space and memory.

### 4.2 Clustered vs Non-Clustered

| | Clustered | Non-clustered |
|---|---|---|
| Leaf level contains | **The rows themselves** | The key plus a pointer to the row |
| Per table | **One** (rows can be in only one order) | Up to 999 |
| Created by default for | `PRIMARY KEY` | `UNIQUE` |
| Extra step to read other columns | None | A **key lookup** |
| Good for | Range queries, the primary key | Selective filters, joins, covering queries |
| Analogy | A dictionary: the words **are** the order | The index at the back of a book |

```
Clustered index on id                   Non-clustered index on email
leaf = full row                         leaf = (email, clustered key)
┌───────────────────────────┐           ┌──────────────────────┐
│ 1 | Asha  | IT | 120000   │ ◄──────── │ asha@…  → id 1       │
│ 2 | Bilal | IT |  90000   │ ◄──────── │ bilal@… → id 2       │
└───────────────────────────┘  lookup   └──────────────────────┘
```

A table without a clustered index is called a **heap**; its non-clustered indexes point to a physical row id (RID).

**A good clustered key** is narrow, unique, unchanging and always increasing. `INT IDENTITY` has all four properties. A random GUID has none of the last: new rows go into the middle of full pages, and **page splits** follow. The key is also copied into every non-clustered index, so a wide key makes all of them larger.

> [!NOTE]
> MySQL's InnoDB always has a clustered index: the primary key. Oracle tables are heaps by default; the clustered equivalent is called an index-organized table.

### 4.3 Composite Indexes and Column Order

```sql
CREATE INDEX ix_emp_dept_salary ON employees (dept_id, salary);
```

It is sorted by `dept_id` first and by `salary` within each department, like a phone book: last name, then first name.

| Query condition | Uses the index for a seek? |
|---|---|
| `dept_id = 1` | ✅ Leftmost column |
| `dept_id = 1 AND salary > 80000` | ✅ Both columns |
| `salary > 80000 AND dept_id = 1` | ✅ The order in `WHERE` does not matter |
| `salary > 80000` | ❌ Leading column missing: a scan at best |
| `dept_id > 1 AND salary = 90000` | ⚠️ Seek on `dept_id` only; `salary` is filtered afterwards |
| `dept_id = 1 ORDER BY salary` | ✅ And no sort is needed |

This is the **leftmost prefix rule**: the phone book does not help to find everybody whose *first* name is Asha.

**Choosing the order**: columns tested with `=` first, then the range or sort column. "Most selective first" is only a tie-breaker between columns that are both used with `=`.

### 4.4 Covering Indexes and Key Lookups

If an index contains **every** column a query needs, the table is never touched. The index **covers** the query.

```sql
-- Frequent query
SELECT name, email FROM employees WHERE dept_id = 1;

-- Finds the rows, but needs a key lookup for each one to get name and email
CREATE INDEX ix_emp_dept ON employees (dept_id);

-- Covering: INCLUDE stores extra columns in the leaf level only
CREATE INDEX ix_emp_dept_cov ON employees (dept_id) INCLUDE (name, email);
```

| | Key column | `INCLUDE` column |
|---|---|---|
| Stored at | All levels | Leaf level only |
| Usable for seek and sort | ✅ | ❌ |
| Counts towards the key size limit | ✅ | ❌ |

**Why does the optimizer ignore my index?** Because of lookups. Each one is a separate random read. If a query returns more than roughly a few per cent of the table, thousands of lookups cost more than one scan, so the optimizer scans. The answer is a covering index, not an index hint. And `SELECT *` can almost never be covered.

### 4.5 Unique, Filtered and Full-Text Indexes

```sql
CREATE UNIQUE INDEX ux_patients_mrn ON patients (mrn);

-- Filtered index (SQL Server): only the rows you search for
CREATE INDEX ix_visits_open ON visits (ward) INCLUDE (patient_id) WHERE discharged IS NULL;

-- Several NULLs but unique values: works around SQL Server's "only one NULL" rule
CREATE UNIQUE INDEX ux_emp_email ON employees (email) WHERE email IS NOT NULL;
```

| Type | Use |
|---|---|
| Unique | A business rule; also tells the optimizer "at most one row" |
| Filtered | A small, frequently used part of a large table, e.g. open cases |
| Full-text | Words in long text: `CONTAINS(notes, 'fracture')` instead of `LIKE '%fracture%'` |
| Columnstore | Reports over millions of rows: stored by column, highly compressed |
| Hash (in-memory tables; also MySQL's MEMORY engine) | Equality only, no ranges |

If 2 million visits are closed and 300 are open, `ix_visits_open` holds 300 entries. That is one of the cheapest big wins available.

### 4.6 Seek vs Scan and Sargability

| Operation | What happens |
|---|---|
| **Table scan / clustered index scan** | Reads every row of the table |
| **Index scan** | Reads every row of a (smaller) index |
| **Index seek** | Goes down the tree directly to the matching range |

> A condition is **sargable** ("Search ARGument able") if the database can use an index seek for it. The rule: **leave the column alone** on one side of the comparison.

| ❌ Not sargable | ✅ Sargable |
|---|---|
| `YEAR(hire_date) = 2024` | `hire_date >= '2024-01-01' AND hire_date < '2025-01-01'` |
| `salary * 12 > 1000000` | `salary > 1000000 / 12.0` |
| `LEFT(name, 1) = 'A'` | `name LIKE 'A%'` |
| `name LIKE '%sha'` | Not possible; full-text or a reversed computed column |
| `ISNULL(dept_id, 0) = 1` | `dept_id = 1` |
| `CONVERT(DATE, created_at) = '2024-03-15'` | A half-open range (SQL Server can rewrite this one itself, but do not rely on it) |
| `varchar_col = N'text'` | `varchar_col = 'text'`: avoid the implicit conversion |
| `dept_id = 1 OR email = 'x'` | Two indexes and `UNION`, if the optimizer does not do it |

**Why does a function prevent the seek?** The index is sorted by `hire_date`, not by `YEAR(hire_date)`. The database does not know that the function preserves the order, so it must calculate it for every row.

> [!CAUTION]
> The rewrite must keep the meaning. `1000000 / 12` with integers is 83333, so an employee earning exactly 83333.20 would be handled differently from `salary * 12 > 1000000`. Use `12.0`.

### 4.7 Reading an Execution Plan

The **estimated** plan is shown without running the query (Ctrl+L in SSMS). The **actual** plan (Ctrl+M, then run) also has real row counts. As text: `SET SHOWPLAN_TEXT ON`. MySQL: `EXPLAIN`; Oracle: `EXPLAIN PLAN FOR …` and `DBMS_XPLAN.DISPLAY`.

Read graphical plans from **right to left**: data flows from the tables on the right to the result on the left.

```
SELECT ◄── Nested Loops ◄──┬── Index Seek (ix_visits_ward)           est. 10 rows   actual 48,000 ⚠️
            (Inner Join)   └── Key Lookup (pk_visits)                48,000 times  ⚠️
```

**What to look for, in this order**:

| Sign | Meaning | Typical fix |
|---|---|---|
| Estimated and actual rows differ by 10× or more | Outdated statistics or parameter sniffing | `UPDATE STATISTICS`; review the query |
| Key Lookup with a high count | The index does not cover the query | `INCLUDE` the missing columns |
| Clustered index scan on a large table with few rows returned | No useful index, or a non-sargable condition | Create an index, rewrite the condition |
| Thick arrow that becomes thin late | Rows are filtered too late | Filter earlier; index the filter column |
| Sort with a warning | Too little memory, spilled to `tempdb` | An index that delivers the order |
| Yellow triangle: `CONVERT_IMPLICIT` | Parameter and column types differ | Use the matching type |

```sql
SET STATISTICS IO, TIME ON;      -- logical reads per table: the most reliable number to compare
```

Compare **logical reads** before and after a change. Duration depends on the cache and on other users; reads do not.

> [!NOTE]
> **Parameter sniffing**: SQL Server creates a procedure's plan for the parameter values of the **first** call and reuses it. If the first call was for a tiny warehouse and the next is for the largest one, nested loops designed for 10 rows run for 10 million. Signs: "fast in SSMS, slow from the application" or "slow since this morning". Remedies: `OPTION (RECOMPILE)` on that statement, `OPTIMIZE FOR`, or better indexes, so that one plan suits both.

### 4.8 When Not to Index

- Small tables: a scan of 10 pages is already fast
- Columns with few different values (**low cardinality**), such as gender or a boolean, unless the rare value is wanted (then use a filtered index)
- Tables that are mostly written: each index slows every insert
- Columns that no query filters, joins or sorts on
- Duplicates: an index on `(a)` is redundant if you have one on `(a, b)`

Unused indexes can be found in `sys.dm_db_index_usage_stats`: many `user_updates` with no `user_seeks`.

**Fragmentation**: after many page splits the logical and physical order differ. The usual rule is `ALTER INDEX … REORGANIZE` for 5–30 % and `REBUILD` above that. On SSDs it matters far less than statistics being up to date.

### 4.9 Tuning a Slow Query Step by Step

```
1. MEASURE      actual plan + STATISTICS IO; write down the reads and the duration
2. FIND         the operator with the most reads, or the first big difference between estimate and actual
3. ASK          Is all this data needed? (columns, rows, joins, DISTINCT, a loop that could be one statement)
4. REWRITE      sargable conditions; pre-aggregate; EXISTS instead of join + DISTINCT; set-based instead of cursor
5. INDEX        filter and join columns, then INCLUDE
6. STATISTICS   update them if estimates are wrong
7. VERIFY       same result? fewer reads? what happens to the writes?
```

> [!TIP]
> **From Your Project**: Your "stored procedure from 45 seconds to 2 seconds" will be examined in detail. Prepare it as steps 1–7 with **your** real answers: which operator was the most expensive, which index you created and why its columns are in that order, what you rewrote, and how you proved that the result was still correct. "I added an index" is a claim. "Logical reads fell from X to Y, because the scan became a seek" is evidence.

### 4.10 An Index Experiment You Can Run Yourself

SQLite is already installed on every Mac and most Linux systems, and it shows its plan in one line. `SCAN` means "read everything", `SEARCH` is a seek. The wording differs from SQL Server, but the rules are the same.

```sql
CREATE TABLE stock (id INTEGER PRIMARY KEY, warehouse_id INT, sku TEXT, qty INT, updated_at TEXT);
-- fill it with 50,000 rows
WITH RECURSIVE n(i) AS (SELECT 1 UNION ALL SELECT i + 1 FROM n WHERE i < 50000)
INSERT INTO stock SELECT i, i % 50, 'SKU' || (i % 5000), i % 300, date('2023-01-01', '+' || (i % 700) || ' day') FROM n;

CREATE INDEX ix_wh_qty ON stock (warehouse_id, qty);
CREATE INDEX ix_upd    ON stock (updated_at);
EXPLAIN QUERY PLAN SELECT sku FROM stock WHERE warehouse_id = 7 AND qty < 10;
```

These plans were captured from real runs:

| Query condition | Plan | Rule it demonstrates |
|---|---|---|
| `warehouse_id = 7 AND qty < 10`, before the index | `SCAN stock` | No index: read all 50,000 rows |
| The same, with `ix_wh_qty` | `SEARCH … USING INDEX (warehouse_id=? AND qty<?)` | Equality first, then range: both used |
| `qty < 10` | `SCAN stock` | Leftmost prefix is missing |
| `SELECT warehouse_id, qty … WHERE warehouse_id = 7 AND qty < 10` | `SEARCH … USING COVERING INDEX` | The table is not touched |
| `warehouse_id = 7 ORDER BY qty` | `SEARCH … (warehouse_id=?)` | The index already delivers the order |
| `warehouse_id = 7 ORDER BY updated_at` | `SEARCH …` + `USE TEMP B-TREE FOR ORDER BY` | An extra sort |
| `strftime('%Y', updated_at) = '2024'` | `SCAN stock` | A function hides the column |
| `updated_at >= '2024-01-01' AND updated_at < '2025-01-01'` | `SEARCH … (updated_at>? AND updated_at<?)` | The sargable form |
| `warehouse_id + 0 = 7` | `SCAN stock` | Arithmetic hides the column |

Ten minutes with this table teach more than an hour of reading. Change the order of the index columns and predict each line before you run it.

### 4.11 Workshop — A Slow Dashboard Procedure

A constructed example, similar to many real ones. Find the problems before you read on.

```sql
CREATE PROCEDURE dbo.usp_dashboard @region VARCHAR(10), @year INT AS
BEGIN
    SELECT DISTINCT w.name,
           (SELECT COUNT(*) FROM stock s WHERE s.warehouse_id = w.id AND s.qty = 0)              AS out_of_stock,
           (SELECT COUNT(*) FROM stock s WHERE s.warehouse_id = w.id AND s.qty BETWEEN 1 AND 9)  AS low,
           (SELECT SUM(m.qty) FROM movements m WHERE m.warehouse_id = w.id AND YEAR(m.moved_at) = @year) AS moved,
           dbo.fn_last_check(w.id)                                                               AS last_check
    FROM warehouses w
    LEFT JOIN stock s2 ON s2.warehouse_id = w.id
    WHERE ISNULL(w.region, '') = @region;
END;
```

| # | Problem | Why it is slow |
|---|---|---|
| 1 | Two subqueries on `stock` | The same rows are read twice |
| 2 | `LEFT JOIN stock s2` is not used | Multiplies the rows by the number of SKUs, and the subqueries may run for each |
| 3 | `DISTINCT` | Only there to hide problem 2; it sorts a huge result |
| 4 | `YEAR(m.moved_at) = @year` | Not sargable: reads all years |
| 5 | A scalar function per row | Hidden cost, prevents parallelism |
| 6 | `ISNULL(w.region, '')` | Not sargable (harmless on a small table) |

```sql
CREATE OR ALTER PROCEDURE dbo.usp_dashboard @region VARCHAR(10), @year INT AS
BEGIN
    SET NOCOUNT ON;
    DECLARE @from DATE = DATEFROMPARTS(@year, 1, 1), @to DATE = DATEFROMPARTS(@year + 1, 1, 1);

    WITH st AS (                                             -- stock: one pass
        SELECT s.warehouse_id,
               SUM(CASE WHEN s.qty = 0 THEN 1 ELSE 0 END)             AS out_of_stock,
               SUM(CASE WHEN s.qty BETWEEN 1 AND 9 THEN 1 ELSE 0 END) AS low
        FROM stock s
        GROUP BY s.warehouse_id
    ),
    mv AS (                                                  -- movements: a range the index can use
        SELECT m.warehouse_id, SUM(m.qty) AS moved
        FROM movements m
        WHERE m.moved_at >= @from AND m.moved_at < @to
        GROUP BY m.warehouse_id
    ),
    ck AS (
        SELECT c.warehouse_id, MAX(c.checked_at) AS last_check FROM checks c GROUP BY c.warehouse_id
    )
    SELECT w.name, COALESCE(st.out_of_stock, 0) AS out_of_stock, COALESCE(st.low, 0) AS low, mv.moved, ck.last_check
    FROM warehouses w
    LEFT JOIN st ON st.warehouse_id = w.id
    LEFT JOIN mv ON mv.warehouse_id = w.id
    LEFT JOIN ck ON ck.warehouse_id = w.id
    WHERE w.region = @region;
END;

CREATE INDEX ix_stock_wh     ON stock (warehouse_id, qty);
CREATE INDEX ix_mov_date     ON movements (moved_at) INCLUDE (warehouse_id, qty);
CREATE INDEX ix_checks_wh    ON checks (warehouse_id, checked_at);
```

**Proving that the result is still right**: run old and new for several parameter values into two temp tables and compare them with `EXCEPT` in both directions. Two details need attention. The old version returned 0 for a warehouse without stock, because `COUNT(*)` over nothing is 0; `COALESCE` keeps that. And with an empty `@region` the old version also found warehouses with a NULL region. Ask whether that was intended.

> [!TIP]
> **From Your Project**: Use this as a checklist while you recall your real 45-second procedure. Which of the six did it have? Interviewers can tell a remembered case from an invented one by the small complications, such as "the totals differed for warehouses without stock".

### 4.12 When One Table Gets Too Big

"The table has 500 million rows. What now?" Go through the options from cheap to expensive:

| Step | What it does | Limits |
|---|---|---|
| 1. Right indexes and sargable queries | Most "big table" problems end here | — |
| 2. Archive | Move old rows to another table or cheaper storage | Reports may need both |
| 3. **Partitioning** | Splits one table by a key, usually the month; the server skips the parts not needed (**partition elimination**) | The query must filter on the partition key |
| 4. Read replicas | Reports run on a copy | Slightly old data |
| 5. Columnstore | Aggregates over millions of rows | Not for single-row lookups |
| 6. **Sharding** | Splits the data over several servers, e.g. by customer | Joins and transactions across shards are hard |

```
                    movements, partitioned by month
 ┌──────────┬──────────┬──────────┬──────────┐
 │ 2024-01  │ 2024-02  │ 2024-03  │ 2024-04  │    WHERE moved_at >= '2024-03-01'
 └──────────┴──────────┴──────────┴──────────┘      AND moved_at <  '2024-04-01'
                            ▲                       → reads one partition only
```

Partitioning is mainly a **maintenance** tool: removing a month is a `SWITCH` or `TRUNCATE` of one partition, finished in moments, instead of a delete of 40 million rows. For a query that already has a good index it brings little extra speed. Sharding is a different thing: partitions live in one database, shards on different servers.

### 4.13 Query Hints

A hint **tells** the optimizer what to do instead of letting it decide. T-SQL, not run here:

| Hint | Effect | When it can make sense |
|---|---|---|
| `OPTION (RECOMPILE)` | New plan for each execution | Very different parameters (*parameter sniffing*), rare queries |
| `OPTION (OPTIMIZE FOR (@x = 5))` | Plan for a typical value | One value is much more frequent |
| `OPTION (OPTIMIZE FOR UNKNOWN)` | Plan for the average | Stable instead of sometimes perfect |
| `OPTION (MAXDOP 1)` | No parallel execution | A report that takes away all processors |
| `WITH (INDEX(ix_name))` | Forces an index | Almost never permanently |
| `WITH (FORCESEEK)` | Seek instead of scan | Wrong estimates that you cannot correct |
| `INNER HASH JOIN` | Forces the join method, and the join order too | Only for testing |
| `OPTION (MAXRECURSION n)` | Limit for recursive CTEs | Deep hierarchies |
| `WITH (UPDLOCK)`, `WITH (NOLOCK)` | Change the locks | See 7.4 and 7.3; `NOLOCK` almost never |

```sql
SELECT id, bill FROM visits WHERE ward = @ward OPTION (RECOMPILE);
SELECT id, bill FROM visits WITH (INDEX(ix_visits_ward)) WHERE ward = @ward;
```

What a hint does can be seen in SQLite too, where it is called `INDEXED BY` and `NOT INDEXED`:

```sql
CREATE INDEX ix_ward ON visits(ward);
CREATE INDEX ix_adm ON visits(admitted);
EXPLAIN QUERY PLAN SELECT id FROM visits WHERE ward = 'ICU' AND admitted > '2024-01-01';
EXPLAIN QUERY PLAN SELECT id FROM visits INDEXED BY ix_adm WHERE ward = 'ICU' AND admitted > '2024-01-01';
EXPLAIN QUERY PLAN SELECT id FROM visits NOT INDEXED WHERE ward = 'ICU' AND admitted > '2024-01-01';
```
**Plan**:
```
SEARCH visits USING INDEX ix_ward (ward=?)
SEARCH visits USING INDEX ix_adm (admitted>?)
SCAN visits
```

> **Interviewer**: The query is slow. Would you force the index with a hint?
>
> **You**: Only as a last resort. First I would look at why the optimizer decides like this: outdated statistics, a function on the column, different types, or an index that does not cover. A hint is a snapshot. In a year the data will look different, but the hint will still be there. If I need one, I add a comment with the reason and the date.

---

## 5. Stored Procedures, Functions, Triggers, Cursors

### 5.1 Stored Procedures

> A **stored procedure** is a named set of SQL statements stored in the database, with parameters, logic and error handling.

```sql
CREATE OR ALTER PROCEDURE dbo.usp_transfer_stock
    @sku       VARCHAR(20),
    @from_wh   INT,
    @to_wh     INT,
    @qty       INT,
    @remaining INT OUTPUT
AS
BEGIN
    SET NOCOUNT ON;                -- no "rows affected" messages: less traffic, no confusion for JDBC
    SET XACT_ABORT ON;             -- any runtime error rolls back the whole transaction

    IF @qty <= 0
        THROW 50001, 'Quantity must be positive.', 1;

    BEGIN TRY
        BEGIN TRAN;

        UPDATE stock SET qty = qty - @qty
        WHERE sku = @sku AND warehouse_id = @from_wh AND qty >= @qty;     -- check and change in ONE statement

        IF @@ROWCOUNT = 0
            THROW 50002, 'Not enough stock.', 1;

        UPDATE stock SET qty = qty + @qty
        WHERE sku = @sku AND warehouse_id = @to_wh;

        IF @@ROWCOUNT = 0
            THROW 50003, 'Target warehouse does not hold this SKU.', 1;

        SELECT @remaining = qty FROM stock WHERE sku = @sku AND warehouse_id = @from_wh;
        COMMIT;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0 ROLLBACK;
        THROW;                     -- pass the original error to the caller
    END CATCH
END;
```

```sql
DECLARE @left INT;
EXEC dbo.usp_transfer_stock @sku = 'A1', @from_wh = 1, @to_wh = 2, @qty = 10, @remaining = @left OUTPUT;
SELECT @left;
```

Three details to point out:
1. `AND qty >= @qty` inside the `UPDATE` makes the check **atomic**. A `SELECT` first and an `UPDATE` afterwards leaves a gap for another session
2. `@@ROWCOUNT` must be read **immediately**; the next statement overwrites it
3. `THROW` without arguments re-raises the original error with its number and line

**Calling it from Java:**

```java
try (CallableStatement cs = con.prepareCall("{call dbo.usp_transfer_stock(?, ?, ?, ?, ?)}")) {
    cs.setString(1, "A1");
    cs.setInt(2, 1);
    cs.setInt(3, 2);
    cs.setInt(4, 10);
    cs.registerOutParameter(5, Types.INTEGER);
    cs.execute();
    int remaining = cs.getInt(5);
}
```

In Spring Data: `@Procedure(procedureName = "dbo.usp_transfer_stock")`, or `SimpleJdbcCall`.

| Advantages | Disadvantages |
|---|---|
| Many steps with one network round trip | Business logic in two places |
| Plan reuse | Tied to one database product |
| Permission on the procedure instead of the tables | Harder to unit-test, version and debug |
| Set-based work next to the data | Scaling the database is harder than scaling the application |

> [!TIP]
> **From Your Project**: Expect "why was that logic in stored procedures and not in Java?" A balanced answer: heavy aggregation over millions of stock rows belongs close to the data, because moving the rows to Java would cost more than the calculation. Rules that change often, and calls to other systems, belong in the service layer.

### 5.2 Error Handling

| Function | Returns (inside `CATCH`) |
|---|---|
| `ERROR_NUMBER()` | The error code, e.g. 2627 |
| `ERROR_MESSAGE()` | The text |
| `ERROR_LINE()`, `ERROR_PROCEDURE()` | Where it happened |
| `XACT_STATE()` | 1 = can commit, -1 = must roll back, 0 = no transaction |

`THROW` (2012+) is preferred to `RAISERROR`: it is simpler, keeps the original error number and always ends the batch. Very old code checks `@@ERROR` after every statement; it is reset by the next one, so one forgotten check hides an error. In Oracle PL/SQL the equivalents are `EXCEPTION WHEN … THEN`, `SQLCODE`, `SQLERRM` and `RAISE`.

### 5.3 Dynamic SQL

SQL text built at runtime. It is needed when a **name** or the number of conditions varies.

```sql
-- ❌ BAD: open to injection, and a new plan for every value
EXEC('SELECT * FROM employees WHERE name = ''' + @name + '''');

-- ✅ CORRECT: values as parameters, names checked and quoted
DECLARE @sql NVARCHAR(MAX) = N'SELECT id, name FROM dbo.employees WHERE 1 = 1';
IF @name    IS NOT NULL SET @sql += N' AND name = @p_name';
IF @dept_id IS NOT NULL SET @sql += N' AND dept_id = @p_dept';
IF @sort IN ('name', 'salary')                     -- allow-list for the column name
    SET @sql += N' ORDER BY ' + QUOTENAME(@sort);

EXEC sp_executesql @sql, N'@p_name NVARCHAR(50), @p_dept INT', @p_name = @name, @p_dept = @dept_id;
```

| | `EXEC(@sql)` | `sp_executesql` |
|---|---|---|
| Parameters | ❌ | ✅ |
| Injection | Exposed | Safe for values |
| Plan reuse | Rarely | ✅ |

It is also the best solution for a search form with many optional filters. The common `WHERE (@name IS NULL OR name = @name) AND …` produces one plan that suits no combination well.

### 5.4 User-Defined Functions

```sql
-- Scalar function: one value
CREATE FUNCTION dbo.fn_age(@dob DATE, @on DATE) RETURNS INT AS
BEGIN
    RETURN DATEDIFF(YEAR, @dob, @on)
         - CASE WHEN DATEADD(YEAR, DATEDIFF(YEAR, @dob, @on), @dob) > @on THEN 1 ELSE 0 END;
END;

-- Inline table-valued function: a view with parameters. The optimizer merges it into the query
CREATE FUNCTION dbo.fn_dept_staff(@dept INT) RETURNS TABLE AS
RETURN (SELECT id, name, salary FROM dbo.employees WHERE dept_id = @dept);

SELECT * FROM dbo.fn_dept_staff(1) WHERE salary > 80000;
```

A third kind, the **multi-statement** table-valued function, fills a declared table variable step by step (`RETURNS @t TABLE (…) AS BEGIN … RETURN END`). The optimizer cannot look inside and estimates a fixed number of rows, so prefer the inline form.

| | Stored procedure | Function |
|---|---|---|
| Used in `SELECT` / `WHERE` / `JOIN` | ❌ | ✅ |
| May change table data | ✅ | ❌ |
| Return value | Result sets, `OUTPUT`, a status code | One value or one table: required |
| `TRY … CATCH`, transactions | ✅ | ❌ |
| Can call the other | ✅ Calls functions | ❌ Cannot call procedures |

> [!CAUTION]
> **Scalar functions in a `SELECT` over many rows are a classic performance killer**: they run once per row, hide their cost in the plan and prevent parallel execution. SQL Server 2019 can inline many of them automatically. Prefer an inline table-valued function or write the expression directly.

`DATEDIFF(YEAR, dob, today)` alone counts year **boundaries**: from 31 December to 1 January it returns 1. That is why the correction above is needed; it is the SQL version of Day 9's age problem.

### 5.5 Triggers

Code that runs automatically after or instead of an `INSERT`, `UPDATE` or `DELETE`.

```sql
CREATE TRIGGER trg_salary_audit ON employees AFTER UPDATE AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO salary_audit (emp_id, old_salary, new_salary, changed_at, changed_by)
    SELECT d.id, d.salary, i.salary, SYSUTCDATETIME(), SUSER_SNAME()
    FROM deleted d                                  -- values before
    JOIN inserted i ON i.id = d.id                  -- values after
    WHERE d.salary <> i.salary;
END;
```

| Statement | `inserted` | `deleted` |
|---|---|---|
| `INSERT` | New rows | Empty |
| `DELETE` | Empty | Old rows |
| `UPDATE` | New values | Old values |

> [!CAUTION]
> **In SQL Server a trigger fires once per statement, not once per row.** Code like `SELECT @id = id FROM inserted` works for a single row and silently handles only one row of a 500-row update. Always treat `inserted` and `deleted` as sets. (Oracle has `FOR EACH ROW` triggers; MySQL has only those.)

An **`INSTEAD OF`** trigger replaces the statement, for example to make a view over several tables updatable or to turn a `DELETE` into `active = 0`. Triggers are also used for cascading changes that a foreign key cannot express.

Triggers are good for audit records that must not be bypassed. Their weakness is invisibility: nobody reading the application code knows they exist, and a slow trigger slows every write. Business logic belongs in the service layer.

### 5.6 Cursors, and Why to Avoid Them

```sql
-- ❌ Row by row: 100,000 single updates
DECLARE c CURSOR LOCAL FAST_FORWARD FOR SELECT id FROM employees WHERE dept_id = 1;
OPEN c;
FETCH NEXT FROM c INTO @id;
WHILE @@FETCH_STATUS = 0
BEGIN
    UPDATE employees SET salary = salary * 1.1 WHERE id = @id;
    FETCH NEXT FROM c INTO @id;
END
CLOSE c;
DEALLOCATE c;

-- ✅ Set-based: one statement
UPDATE employees SET salary = salary * 1.1 WHERE dept_id = 1;
```

| Cursor type | Sees changes by others | Cost |
|---|---|---|
| `STATIC` | None: works on a copy in `tempdb` | Medium |
| `KEYSET` | Updates and deletes, but no new rows | Medium |
| `DYNAMIC` | Everything | High |
| `FORWARD_ONLY` / `FAST_FORWARD` | Only moves forward; `FAST_FORWARD` is also read-only | Lowest |

SQL engines are built to work with sets. Row-by-row processing is sometimes called RBAR: "row by agonizing row". A cursor is justified when each row needs something that has no set form, such as calling a procedure per row or running maintenance commands per table. For very large updates use **batches** (§11, Practice 8), not a cursor.

### 5.7 T-SQL vs PL/SQL

You have both on your resume (Central Tower: SQL Server; Timesheet: Oracle), so "what is the difference?" is a fair question.

| | T-SQL (SQL Server) | PL/SQL (Oracle) |
|---|---|---|
| Variable | `DECLARE @n INT = 5;` | `n NUMBER := 5;` in a `DECLARE` section |
| Block | `BEGIN … END` | `DECLARE … BEGIN … EXCEPTION … END;` |
| Select into a variable | `SELECT @n = COUNT(*) FROM t` | `SELECT COUNT(*) INTO n FROM t;` |
| No row found | The variable keeps its old value ⚠️ | Raises `NO_DATA_FOUND` |
| Errors | `TRY … CATCH`, `THROW` | `EXCEPTION WHEN … THEN`, `RAISE` |
| Grouping of code | Schemas | **Packages**: specification and body, private members |
| Same type as a column | — | `emp.salary%TYPE`, `emp%ROWTYPE` |
| Rows affected | `@@ROWCOUNT` | `SQL%ROWCOUNT` |
| Bulk work | Set-based statements | `BULK COLLECT` and `FORALL` |
| Return a result set | A plain `SELECT` | `SYS_REFCURSOR` as `OUT` parameter |
| Commit | Each statement by itself, unless `BEGIN TRAN` | A transaction starts by itself; you must `COMMIT` |
| Row triggers | ❌ Per statement | ✅ `FOR EACH ROW`, `:OLD`, `:NEW` |

```sql
-- PL/SQL: monthly overtime for one employee
CREATE OR REPLACE PACKAGE BODY attendance_pkg AS
    FUNCTION overtime_hours(p_emp IN punches.emp_id%TYPE, p_month IN DATE) RETURN NUMBER IS
        v_total NUMBER;
    BEGIN
        SELECT NVL(SUM(GREATEST(worked_hours - 8, 0)), 0)
        INTO   v_total
        FROM   daily_hours
        WHERE  emp_id = p_emp
        AND    work_day >= TRUNC(p_month, 'MM')
        AND    work_day <  ADD_MONTHS(TRUNC(p_month, 'MM'), 1);
        RETURN v_total;
    END overtime_hours;
END attendance_pkg;
```

**`BULK COLLECT` and `FORALL`** are the best-known PL/SQL optimization. A normal loop switches between the PL/SQL engine and the SQL engine once per row. They transfer whole arrays instead:

```sql
DECLARE
    TYPE t_ids IS TABLE OF employees.id%TYPE;
    v_ids t_ids;
    CURSOR c IS SELECT id FROM employees WHERE dept_id = 1;
BEGIN
    OPEN c;
    LOOP
        FETCH c BULK COLLECT INTO v_ids LIMIT 1000;      -- LIMIT protects the memory
        FORALL i IN 1 .. v_ids.COUNT
            UPDATE employees SET salary = salary * 1.1 WHERE id = v_ids(i);
        EXIT WHEN c%NOTFOUND;                            -- after the work, or the last part is lost
    END LOOP;
    CLOSE c;
    COMMIT;
END;
```

If one `UPDATE` can do the job, it is still the best solution.

### 5.8 Workshop — A Staging Import Procedure

The usual way to load files from other systems: write everything to a **staging** table without checks, validate with set-based queries, move the good rows and report the rest.

```
file ──► staging_stock (all columns VARCHAR) ──► validate ──► MERGE into stock
                                                    │
                                                    └──► import_errors (row number, reason)
```

```sql
CREATE OR ALTER PROCEDURE dbo.usp_import_stock @batch_id INT AS
BEGIN
    SET NOCOUNT, XACT_ABORT ON;

    IF EXISTS (SELECT 1 FROM import_log WHERE batch_id = @batch_id AND status = 'DONE')
        RETURN;                                                   -- idempotent: a repeated call does no harm

    BEGIN TRY
        BEGIN TRAN;

        -- 1) One set-based check per rule, with a reason that a person can understand
        INSERT INTO import_errors (batch_id, row_no, reason)
        SELECT batch_id, row_no,
               CASE WHEN TRY_CAST(qty AS INT) IS NULL THEN 'quantity is not a number'
                    WHEN TRY_CAST(qty AS INT) < 0     THEN 'negative quantity'
                    ELSE 'unknown product' END
        FROM staging_stock s
        WHERE batch_id = @batch_id
          AND (TRY_CAST(qty AS INT) IS NULL OR TRY_CAST(qty AS INT) < 0
               OR NOT EXISTS (SELECT 1 FROM products p WHERE p.sku = s.sku));

        -- 2) Good rows only; the last line wins if a SKU occurs twice
        WITH good AS (
            SELECT sku, warehouse_id, TRY_CAST(qty AS INT) AS qty,
                   ROW_NUMBER() OVER (PARTITION BY sku, warehouse_id ORDER BY row_no DESC) AS rn
            FROM staging_stock s
            WHERE batch_id = @batch_id
              AND NOT EXISTS (SELECT 1 FROM import_errors e WHERE e.batch_id = s.batch_id AND e.row_no = s.row_no)
        )
        MERGE stock WITH (HOLDLOCK) AS t
        USING (SELECT sku, warehouse_id, qty FROM good WHERE rn = 1) AS g
           ON t.sku = g.sku AND t.warehouse_id = g.warehouse_id
        WHEN MATCHED AND t.qty <> g.qty THEN UPDATE SET qty = g.qty
        WHEN NOT MATCHED THEN INSERT (sku, warehouse_id, qty) VALUES (g.sku, g.warehouse_id, g.qty);

        INSERT INTO import_log (batch_id, status, finished_at) VALUES (@batch_id, 'DONE', SYSUTCDATETIME());
        COMMIT;
    END TRY
    BEGIN CATCH
        IF @@TRANCOUNT > 0 ROLLBACK;
        THROW;
    END CATCH
END;
```

Four ideas worth naming in an interview:

| Idea | Where |
|---|---|
| **Idempotent**: running it twice has the same effect as once | The check on `import_log` |
| One bad row does not stop the import | `import_errors` with a reason |
| Duplicates inside the file are handled before `MERGE` | `ROW_NUMBER … rn = 1` |
| Data and log are committed **together** | One transaction |

Compare it with the Java version of the same task, Day 10 §8.4. Java is better if each row needs other services or complex rules; the procedure is better if the check needs lookups in large tables.

---

## 6. Normalization

### 6.1 The Problem

> **Normalization** organises columns into tables so that each fact is stored **once**.

```
appointments_flat
┌────────┬──────────────┬───────┬──────────┬───────────┬──────────────────┐
│ patient│ phones       │ doctor│ dept     │ dept_head │ visit_date       │
├────────┼──────────────┼───────┼──────────┼───────────┼──────────────────┤
│ Amit   │ 111, 222     │ Rao   │ ICU      │ Sen       │ 2024-01-05       │
│ Amit   │ 111, 222     │ Iyer  │ OPD      │ Das       │ 2024-02-10       │
│ Carl   │ 333          │ Rao   │ ICU      │ Sen       │ 2024-02-01       │
└────────┴──────────────┴───────┴──────────┴───────────┴──────────────────┘
```

| Anomaly | Example |
|---|---|
| **Update** | The head of the ICU changes: every ICU row must be updated, and one is forgotten |
| **Insert** | A new department without appointments cannot be stored |
| **Delete** | Deleting Amit's OPD visit also deletes the fact that Das heads the OPD |

### 6.2 The Normal Forms

| Form | Rule | Violation in the example | Fix |
|---|---|---|---|
| **1NF** | Atomic values, no lists or repeating groups | `phones = '111, 222'` | A table `patient_phones` |
| **2NF** | 1NF + no **partial dependency**: no column depends on only part of a composite key | In `(patient, doctor, date)`, `dept` depends on `doctor` only | A table `doctors(doctor, dept)` |
| **3NF** | 2NF + no **transitive dependency**: no column depends on another non-key column | `dept_head` depends on `dept` | A table `departments(dept, head)` |
| **BCNF** | Every determinant is a candidate key | A stricter 3NF for overlapping keys | Split again |
| **4NF** | No two independent multi-valued facts in one table | `(doctor, language, certificate)` | Two tables |
| **5NF** | Cannot be split further into joins without losing information | Rare in practice | Three pairwise tables |

A memory aid for 3NF, after William Kent: every non-key column depends on **the key, the whole key, and nothing but the key**.

```
patients(id, name)          patient_phones(patient_id, phone)
doctors(id, name, dept_id)  departments(id, name, head)
appointments(id, patient_id, doctor_id, visit_date)
```

**A BCNF example**: `(student, course) → teacher`, and each teacher gives only one course: `teacher → course`. The table is in 3NF, because `course` is part of a candidate key. It is not in BCNF, because `teacher` is not a candidate key. The remedy is `teaches(teacher, course)` and `attends(student, teacher)`.

### 6.3 Denormalization

Deliberately storing something twice to make reads faster.

| Normalize | Denormalize |
|---|---|
| Many writes, correctness first (OLTP) | Many reads, reports (OLAP) |
| Each fact in one place | Fewer joins |
| Example: patient master data | Example: daily stock totals per warehouse |

**It is not an excuse for a bad design.** Start with 3NF, measure, then denormalize a specific point and decide how the copy stays correct: an indexed view, a computed column, a trigger or a nightly job. Copying a price into an invoice row is **not** denormalization: it is a different fact, "the price on that day".

### 6.4 Workshop — Normalize an Order Sheet

A client sends this spreadsheet; the task is to design the tables.

```
order_no │ date       │ customer │ cust_city │ items                       │ prices
1001     │ 2024-03-01 │ Medico   │ Pune      │ A1:Gloves x10, B2:Mask x50  │ 5, 2
1002     │ 2024-03-02 │ Apollo   │ Delhi     │ A1:Gloves x20               │ 5
```

**Step 1 — 1NF: one value per cell, one row per item**

```
order_lines(order_no, sku, date, customer, cust_city, product, qty, price)
primary key: (order_no, sku)
```

**Step 2 — write down the dependencies**

```
order_no         → date, customer, cust_city      only part of the key  → violates 2NF
sku              → product                        only part of the key  → violates 2NF
customer         → cust_city                      non-key → non-key     → violates 3NF
(order_no, sku)  → qty, price                     the whole key         ✅
```

**Step 3 — one table per dependency**

```
customers(id, name, city)
products(sku, name, current_price)
orders(order_no, order_date, customer_id)
order_lines(order_no, sku, qty, unit_price)
```

`unit_price` stays in `order_lines` although `products` has a price as well. It is the price **at the time of the order**, a different fact. Removing it "because of normalization" is the mistake this exercise is designed to find: next month's price increase would change last month's invoices.

**Test the design with the three anomalies**: can I add a customer who has not ordered yet? Yes. Does deleting an order delete the product? No. Is a customer's city stored once? Yes.

---

## 7. Transactions, Isolation and Locking

### 7.1 ACID

| Property | Meaning | How SQL Server does it |
|---|---|---|
| **Atomicity** | All or nothing | The transaction log allows undo |
| **Consistency** | From one valid state to another | Constraints, triggers, your code |
| **Isolation** | Parallel transactions do not disturb each other | Locks or row versions |
| **Durability** | A commit survives a crash | **Write-ahead logging**: the log is on disk before `COMMIT` returns |

### 7.2 The Read Phenomena

| Phenomenon | What happens |
|---|---|
| **Dirty read** | You read a change that is later rolled back |
| **Non-repeatable read** | You read the same **row** twice and get different values |
| **Phantom read** | You run the same **query** twice and new rows have appeared |
| **Lost update** | Two sessions read 100, one writes 90, the other 80: the first change is gone |

```
Lost update
  Session A                         Session B
  SELECT qty → 100
                                    SELECT qty → 100
  UPDATE qty = 100 - 10  (90)
                                    UPDATE qty = 100 - 20  (80)     ← A's sale has disappeared
```

### 7.3 Isolation Levels

| Level | Dirty | Non-repeatable | Phantom | How |
|---|---|---|---|---|
| `READ UNCOMMITTED` | ⚠️ Possible | ⚠️ | ⚠️ | Takes no shared locks (`NOLOCK`) |
| **`READ COMMITTED`** (default in SQL Server, Oracle, PostgreSQL) | ✅ Prevented | ⚠️ | ⚠️ | Shared lock only while reading |
| `REPEATABLE READ` (default in MySQL) | ✅ | ✅ | ⚠️ (InnoDB largely prevents it) | Shared locks held until the end |
| `SERIALIZABLE` | ✅ | ✅ | ✅ | Also locks key **ranges** |
| `SNAPSHOT` | ✅ | ✅ | ✅ | Row versions; an update conflict raises an error |

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

In Spring: `@Transactional(isolation = Isolation.REPEATABLE_READ)`.

**`READ COMMITTED SNAPSHOT` (RCSI)** is a database option: readers see the last committed version and no longer block writers, or the other way round. Azure SQL has it on by default, and Oracle and PostgreSQL have always worked this way.

> [!CAUTION]
> **`WITH (NOLOCK)` is not a speed switch.** It allows dirty reads, and it can also skip rows or read them twice while pages are being moved. For a rough dashboard it may be acceptable; for a bill or a stock count it is not. RCSI solves the same blocking problem with correct data.

### 7.4 Locks

| Lock | Taken by | Compatible with |
|---|---|---|
| **Shared (S)** | Reading | S, U |
| **Update (U)** | Reading with the intention to change | S |
| **Exclusive (X)** | `INSERT`, `UPDATE`, `DELETE` | Nothing |
| **Intent (IS, IX)** | A sign on the table: "somebody has locks on rows below" | Most others |

Locks exist at row, page and table level. When one statement holds more than about **5,000** locks on a table, SQL Server converts them into one table lock: **lock escalation**. That is why one large `UPDATE` can stop an entire application, and why large changes are made in batches of under 5,000 rows.

**Blocking is normal**: a session waits until the lock is released. It becomes a problem when transactions are long, for example when an HTTP call is made inside `@Transactional`.

### 7.5 Pessimistic vs Optimistic

```sql
-- Pessimistic: lock first, then work. Others wait
BEGIN TRAN;
SELECT qty FROM stock WITH (UPDLOCK, ROWLOCK) WHERE sku = 'A1' AND warehouse_id = 1;   -- Oracle/MySQL: FOR UPDATE
UPDATE stock SET qty = qty - 10 WHERE sku = 'A1' AND warehouse_id = 1;
COMMIT;

-- Optimistic: no lock; check at the end that nobody changed the row
UPDATE stock SET qty = 90, version = version + 1
WHERE sku = 'A1' AND warehouse_id = 1 AND version = 7;      -- 0 rows → somebody was faster: reload and retry
```

| | Pessimistic | Optimistic |
|---|---|---|
| Assumes conflicts are | Frequent | Rare |
| Cost | Waiting, danger of deadlock | A retry after a conflict |
| JPA | `@Lock(LockModeType.PESSIMISTIC_WRITE)` | `@Version` |
| Good for | The last seat, the last bed | Editing a patient's record in a web form |

The third and often best way is **one atomic statement**: `UPDATE stock SET qty = qty - 10 WHERE … AND qty >= 10`.

### 7.6 Deadlocks

```
   Session A                              Session B
   UPDATE stock  (locks row 1) ✔          UPDATE orders (locks row 9) ✔
   UPDATE orders (wants row 9) … waits    UPDATE stock  (wants row 1) … waits
          └──────────────► each waits for the other ◄──────────────┘
```

SQL Server checks about every 5 seconds, ends the session that is **cheapest to roll back**, and returns error **1205**. The other one continues.

| Prevention | Why it works |
|---|---|
| Access tables and rows **in the same order** everywhere | No cycle can form |
| Short transactions, no user input or HTTP calls inside | Less time to collide |
| Indexes on the filter columns | Fewer rows are locked |
| RCSI | Readers take no part |
| `UPDLOCK` when you read before writing | Prevents the S-to-X conversion deadlock |
| **Retry** in the application | Some deadlocks always remain |

```java
@Retryable(retryFor = CannotAcquireLockException.class, maxAttempts = 3, backoff = @Backoff(delay = 100, multiplier = 2))
@Transactional
public void reserve(String sku, int qty) { ... }
```

The retry must wrap the **whole** transaction, not the single failed statement, because everything has been rolled back.

To investigate, read the **deadlock graph** from the `system_health` Extended Events session: it shows both statements and the locks involved. Compare it with Day 7: the four conditions and the cure, consistent lock ordering, are the same as for Java threads.

### 7.7 Two-Session Demos

Open two query windows and run the steps in the order of the numbers. Seeing it once is worth ten definitions.

**Demo 1 — Dirty read**

| Step | Session A | Session B |
|---|---|---|
| 1 | `BEGIN TRAN; UPDATE stock SET qty = 0 WHERE id = 1;` | |
| 2 | | `SELECT qty FROM stock WITH (NOLOCK) WHERE id = 1;` → **0** |
| 3 | `ROLLBACK;` | |
| 4 | | B has worked with a value that never existed |

Without `NOLOCK`, step 2 **waits** under `READ COMMITTED`. With RCSI it returns the old, committed value immediately.

**Demo 2 — Non-repeatable read**

| Step | Session A (`READ COMMITTED`) | Session B |
|---|---|---|
| 1 | `BEGIN TRAN; SELECT qty FROM stock WHERE id = 1;` → 100 | |
| 2 | | `UPDATE stock SET qty = 60 WHERE id = 1;` (commits) |
| 3 | `SELECT qty FROM stock WHERE id = 1;` → **60** | |

Under `REPEATABLE READ`, step 2 waits until A ends its transaction, and step 3 returns 100.

**Demo 3 — Phantom read**

| Step | Session A (`REPEATABLE READ`) | Session B |
|---|---|---|
| 1 | `BEGIN TRAN; SELECT COUNT(*) FROM visits WHERE ward = 'ICU';` → 2 | |
| 2 | | `INSERT INTO visits … 'ICU' …;` succeeds: no existing row is touched |
| 3 | The same `COUNT(*)` → **3** | |

Under `SERIALIZABLE`, A's first query locks the key **range** 'ICU', and B's insert waits.

**Demo 4 — A deadlock, on purpose**

| Step | Session A | Session B |
|---|---|---|
| 1 | `BEGIN TRAN; UPDATE stock SET qty = 1 WHERE id = 1;` | |
| 2 | | `BEGIN TRAN; UPDATE stock SET qty = 2 WHERE id = 2;` |
| 3 | `UPDATE stock SET qty = 1 WHERE id = 2;` waits | |
| 4 | | `UPDATE stock SET qty = 2 WHERE id = 1;` → one session gets **error 1205** |

Now change B so that it also updates id 1 first. The deadlock becomes a short wait: that is lock ordering.

### 7.8 The Same Thing From Spring's Side

| Database | Spring |
|---|---|
| `BEGIN TRAN` … `COMMIT` | `@Transactional` on a public method, called from another bean |
| `ROLLBACK` | An unchecked exception leaves the method; checked ones need `rollbackFor` |
| Isolation level | `@Transactional(isolation = …)` |
| `SAVE TRAN` | `Propagation.NESTED` |
| A separate transaction, e.g. for an audit row | `Propagation.REQUIRES_NEW` |
| Lock timeout | `@Transactional(timeout = 5)`, `jakarta.persistence.lock.timeout` |

> [!CAUTION]
> `REQUIRES_NEW` needs a **second connection** while the first is still in use. If 10 threads hold the pool's 10 connections and each asks for another, all wait for ever: a deadlock that no database log will show. Day 15 returns to this.

### 7.9 Row Versioning — How Readers Stop Blocking Writers

The general name is **MVCC**, multi-version concurrency control. With RCSI or `SNAPSHOT`, an update first copies the old row version to `tempdb`. Readers follow the pointer to the version they are allowed to see.

```
            current row (locked by writer)          version store in tempdb
            ┌──────────────────────────┐            ┌─────────────────────────┐
 writer ──► │ id 1 │ qty 60 │ tx 105   │ ─────────► │ id 1 │ qty 100 │ tx 98  │ ◄── reader sees 100,
            └──────────────────────────┘            └─────────────────────────┘     without waiting
```

| | `READ COMMITTED` with locks | `READ COMMITTED SNAPSHOT` | `SNAPSHOT` |
|---|---|---|---|
| Reader waits for a writer | ✅ Yes | ❌ No | ❌ No |
| Sees data as of | The moment of reading each row | The start of the **statement** | The start of the **transaction** |
| Two reads in one transaction can differ | Yes | Yes | No |
| Update conflict | The second one waits | The second one waits | Error 3960: retry |
| Switched on by | Default | A database option; no code change | A database option **and** `SET TRANSACTION ISOLATION LEVEL SNAPSHOT` |
| Cost | Blocking | Load on `tempdb` | Load on `tempdb`, retries |

> [!CAUTION]
> Versioning does **not** prevent a lost update under RCSI if your Java code reads a value, calculates and writes it back. You still need `@Version`, `UPDLOCK` or an atomic `UPDATE`.

**Write skew** is the anomaly that remains even under `SNAPSHOT`. The rule is "at least one doctor must be on call". Two doctors check at the same time, both see two on call, and both sign off: they changed **different** rows, so no conflict is detected. Only `SERIALIZABLE`, or locking a common row first, prevents it.

---

## 8. Temp Tables, MERGE, PIVOT

### 8.1 Temp Tables and Table Variables

```sql
SELECT ward, COUNT(*) AS n INTO #ward_counts FROM visits GROUP BY ward;
CREATE INDEX ix ON #ward_counts (ward);
DROP TABLE IF EXISTS #ward_counts;

DECLARE @ids TABLE (id INT PRIMARY KEY);
INSERT INTO @ids VALUES (1), (2);
```

| | `#temp` | `##global` | `@table` variable |
|---|---|---|---|
| Visible to | Your session and nested procedures | All sessions | The batch or procedure |
| Statistics | ✅ | ✅ | ❌: estimated as 1 row before SQL Server 2019 |
| Indexes later | ✅ | ✅ | Only inline in the declaration |
| Affected by `ROLLBACK` | ✅ | ✅ | ❌ **Keeps its data** |
| Best for | More than a few hundred rows | Rarely | A few rows; keeping log rows after a rollback |

Both live in `tempdb`. "Table variables are only in memory" is a myth.

### 8.2 MERGE — Insert, Update or Delete in One Statement

```sql
MERGE stock WITH (HOLDLOCK) AS t                    -- HOLDLOCK: avoids a race between check and insert
USING staging_stock AS s ON t.sku = s.sku AND t.warehouse_id = s.warehouse_id
WHEN MATCHED AND t.qty <> s.qty THEN
    UPDATE SET t.qty = s.qty, t.updated_at = SYSUTCDATETIME()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (sku, warehouse_id, qty) VALUES (s.sku, s.warehouse_id, s.qty)
WHEN NOT MATCHED BY SOURCE THEN
    DELETE                                          -- careful: deletes everything missing from the file!
OUTPUT $action, inserted.sku, deleted.sku;          -- the semicolon after MERGE is mandatory
```

| Database | "Upsert" |
|---|---|
| SQL Server, Oracle | `MERGE` |
| MySQL | `INSERT … ON DUPLICATE KEY UPDATE` |
| PostgreSQL, SQLite | `INSERT … ON CONFLICT … DO UPDATE` |

If the source contains the same key twice, `MERGE` fails: "attempted to UPDATE or DELETE the same row more than once". Remove duplicates from the staging table first.

### 8.3 PIVOT and UNPIVOT

Turn rows into columns:

```sql
SELECT region, [1] AS jan, [2] AS feb, [3] AS mar
FROM (SELECT region, MONTH(sale_date) AS m, amount FROM sales) src
PIVOT (SUM(amount) FOR m IN ([1], [2], [3])) p;
```
**Result**:

| region | jan | feb | mar |
|--------|-----|-----|-----|
| North  | 100 | 400 | 50  |
| South  | 200 | 50  | 300 |

The portable form, which I would write in an interview because it works everywhere:

```sql
SELECT region,
       SUM(CASE WHEN MONTH(sale_date) = 1 THEN amount ELSE 0 END) AS jan,
       SUM(CASE WHEN MONTH(sale_date) = 2 THEN amount ELSE 0 END) AS feb,
       SUM(CASE WHEN MONTH(sale_date) = 3 THEN amount ELSE 0 END) AS mar
FROM sales
GROUP BY region;
```
**Result**:

| region | jan | feb | mar |
|--------|-----|-----|-----|
| North  | 100 | 400 | 50  |
| South  | 200 | 50  | 300 |

- Always select from a **derived table** with only the needed columns: `PIVOT` groups by every column that is left over
- The list of columns is fixed. For unknown months you need dynamic SQL
- `UNPIVOT` does the reverse, columns to rows; it drops NULLs

### 8.4 Passing a List to a Procedure

"The user selects 200 SKUs in the UI. How do you send them to the database?"

| Option | Rating |
|---|---|
| Concatenated `IN ('A1', 'B2', …)` | ❌ Injection, and a new plan each time |
| `IN (?, ?, …)` | ⚠️ Works; the limit is about 2,100 parameters, and each count has its own plan |
| `STRING_SPLIT(@list, ',')` | ✅ Simple |
| `OPENJSON(@json)` | ✅ Structured data with several fields |
| **Table-valued parameter** | ✅ Best in T-SQL: typed and set-based |

```sql
CREATE TYPE dbo.SkuList AS TABLE (sku VARCHAR(20) PRIMARY KEY);
GO
CREATE PROCEDURE dbo.usp_stock_for @skus dbo.SkuList READONLY AS
    SELECT s.sku, SUM(s.qty) AS total
    FROM stock s JOIN @skus x ON x.sku = s.sku
    GROUP BY s.sku;
```

From Java, `SQLServerPreparedStatement.setStructured(...)` sends it. With JPA the usual solution is to split the list into parts of about 1,000 and combine the results.

### 8.5 JSON in SQL Server

```sql
-- JSON to rows
SELECT j.sku, j.qty
FROM OPENJSON(N'[{"sku":"A1","qty":5},{"sku":"B2","qty":7}]')
     WITH (sku VARCHAR(20) '$.sku', qty INT '$.qty') AS j;

-- Rows to JSON
SELECT id, name FROM departments FOR JSON PATH;

-- One value out of a JSON column
SELECT id, JSON_VALUE(payload, '$.patient.name') AS patient FROM events WHERE ISJSON(payload) = 1;
```

JSON columns suit data whose structure varies, such as raw messages from another system. Fields that you filter or join on belong in real columns: they have types, constraints and indexes. If you must filter on a JSON field, create a computed column from `JSON_VALUE` and index that.

---

## 9. String and Date Functions

| T-SQL | Result | Note |
|---|---|---|
| `LEN('abc  ')` | 3 | Ignores trailing spaces; `DATALENGTH` counts bytes |
| `SUBSTRING('ICU-12', 5, 2)` | `12` | Positions start at **1** |
| `CHARINDEX('-', 'ICU-12')` | 4 | 0 if not found |
| `REPLACE('a-b', '-', '')` | `ab` | |
| `CONCAT('a', NULL, 'b')` | `ab` | `+` would return NULL |
| `CONCAT_WS(', ', 'a', NULL, 'b')` | `a, b` | Skips NULL |
| `STRING_SPLIT('a,b', ',')` | 2 rows | Order guaranteed only with `enable_ordinal` (2022) |
| `RIGHT('000' + '7', 3)` | `007` | Padding |
| `STUFF('abcdef', 2, 3, 'X')` | `aXef` | Deletes 3 characters from position 2 and inserts |
| `PATINDEX('%[0-9]%', 'ICU12')` | 4 | Like `CHARINDEX`, but with a pattern |
| `REVERSE('abc')`, `UPPER`, `LOWER` | `cba` | |
| `TRIM('  x ')` | `x` | 2017+; before: `LTRIM(RTRIM())` |
| `TRY_CAST('abc' AS INT)` | NULL | `CAST` would fail |

| T-SQL date function | Result |
|---|---|
| `GETDATE()`, `SYSDATETIME()`, `SYSUTCDATETIME()` | Now (server time), the same with more precision, now in UTC |
| `DATEADD(MONTH, 1, '2024-01-31')` | 2024-02-29 |
| `DATEDIFF(DAY, '2024-03-01', '2024-03-15')` | 14 |
| `DATEDIFF(YEAR, '2023-12-31', '2024-01-01')` | **1**: counts boundaries |
| `EOMONTH('2024-02-10')` | 2024-02-29 |
| `DATENAME(MONTH, '2024-03-15')` | `March`: text, in the language of the session |
| `DATEPART(WEEKDAY, d)` | 1–7; depends on `SET DATEFIRST` |
| `DATEFROMPARTS(2024, 3, 1)` | 2024-03-01 |
| `CONVERT(VARCHAR(10), d, 23)` | `yyyy-mm-dd` |

```sql
-- First and last day of the current month, and the start of the next one
SELECT DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1) AS first_day,
       EOMONTH(GETDATE())                                  AS last_day,
       DATEADD(DAY, 1, EOMONTH(GETDATE()))                 AS next_month;
```

> [!CAUTION]
> Write date literals as `'20240315'` or `'2024-03-15T00:00:00'`. With the old `DATETIME` type, `'2024-03-04'` is read as 3 April if the login's language uses day-month order.

### 9.1 Common String Tasks

| Task | T-SQL |
|---|---|
| Domain of an email | `SUBSTRING(email, CHARINDEX('@', email) + 1, LEN(email))` |
| Mask a phone number | `CONCAT(REPLICATE('*', LEN(phone) - 4), RIGHT(phone, 4))` |
| Count a character | `LEN(s) - LEN(REPLACE(s, ',', ''))` |
| First letter upper case | `UPPER(LEFT(s, 1)) + LOWER(SUBSTRING(s, 2, LEN(s)))` |
| Only digits? | `s NOT LIKE '%[^0-9]%'` |

```sql
SELECT email,
       SUBSTRING(email, CHARINDEX('@', email) + 1, LEN(email)) AS domain,
       CONCAT(LEFT(email, 2), '***', SUBSTRING(email, CHARINDEX('@', email), LEN(email))) AS masked
FROM employees
WHERE email IS NOT NULL AND id <= 4;
```
**Result**:

|       email       |   domain    |      masked       |
|-------------------|-------------|-------------------|
| asha@example.com  | example.com | as***@example.com |
| bilal@example.com | example.com | bi***@example.com |
| dev@example.com   | example.com | de***@example.com |

Careful with the replace trick for commas: `LEN` ignores trailing spaces, so `'a ,'` counts 2 commas instead of 1: after the replace only `'a '` is left, whose length is 1. Use `DATALENGTH` for exact results. For permanent masking SQL Server has **Dynamic Data Masking**, which hides values from users without the `UNMASK` permission; it is a display feature, not encryption.

---

## 10. Views

> A **view** is a stored `SELECT` that can be used like a table. It normally holds no data.

```sql
CREATE VIEW dbo.v_open_visits AS
SELECT v.id, p.name, v.ward, v.admitted
FROM dbo.visits v JOIN dbo.patients p ON p.id = v.patient_id
WHERE v.discharged IS NULL;

SELECT * FROM dbo.v_open_visits WHERE ward = 'ICU';
```

**Why use one**: hide a complex join, give access to some columns or rows only, or keep a stable interface while tables change. **A view does not make a query faster**: its text is inserted into your query.

**Updating through a view** works if each change affects one base table and there is no `GROUP BY`, `DISTINCT`, aggregate or set operation. `WITH CHECK OPTION` prevents changes that would make the row disappear from the view:

```sql
CREATE VIEW dbo.v_it_staff AS
SELECT id, name, dept_id FROM dbo.employees WHERE dept_id = 1
WITH CHECK OPTION;

UPDATE dbo.v_it_staff SET dept_id = 2 WHERE id = 2;      -- refused: the row would leave the view
```

**Indexed views** really store the result and keep it up to date:

```sql
CREATE VIEW dbo.v_stock_totals WITH SCHEMABINDING AS
SELECT warehouse_id, SUM(qty) AS total, COUNT_BIG(*) AS cnt      -- COUNT_BIG(*) is required with GROUP BY
FROM dbo.stock
GROUP BY warehouse_id;

CREATE UNIQUE CLUSTERED INDEX ix_v_stock_totals ON dbo.v_stock_totals (warehouse_id);
```

| | Normal view | Indexed view (SQL Server) | Materialized view (Oracle) |
|---|---|---|---|
| Stores data | ❌ | ✅ | ✅ |
| Up to date | Always | Always: maintained with **every write** | At refresh (on demand, on commit, by schedule) |
| Cost | None | Slower writes | Possibly old data |
| Restrictions | Few | Many: `SCHEMABINDING`, no outer joins, no `MIN`/`MAX` | Fewer |

### 10.1 Views as a Security Layer

A receptionist may see who is admitted, but not the bill:

```sql
CREATE VIEW dbo.v_reception AS
SELECT p.name, v.ward, v.admitted            -- no bill, no date of birth
FROM dbo.visits v JOIN dbo.patients p ON p.id = v.patient_id
WHERE v.discharged IS NULL;

GRANT SELECT ON dbo.v_reception TO reception_role;      -- and no rights on the tables themselves
```

It works because view and tables have the same owner (**ownership chaining**), so SQL Server checks only the permission on the view. For "each doctor sees only their own patients", use **Row-Level Security** (a filter predicate on the table), which applies to every query, including those written later.

---

## 11. Practice — Solved

**Practice 1 — Running total of salaries, by hire date**

```sql
SELECT name, hire_date, salary,
       SUM(salary) OVER (ORDER BY hire_date, id ROWS UNBOUNDED PRECEDING) AS payroll_so_far
FROM employees
ORDER BY hire_date, id;
```
**Result**:

|  name  | hire_date  | salary | payroll_so_far |
|--------|------------|--------|----------------|
| Dev    | 2017-03-20 | 70000  | 70000          |
| Asha   | 2018-04-01 | 120000 | 190000         |
| Bilal  | 2019-07-15 | 90000  | 280000         |
| Farhan | 2020-02-14 | 85000  | 365000         |
| Chitra | 2021-01-10 | 90000  | 455000         |
| Esha   | 2022-08-01 | 75000  | 530000         |
| Gita   | 2023-11-05 | 60000  | 590000         |
| Hari   | 2024-02-20 | 50000  | 640000         |

**Practice 2 — The same running total without window functions**

```sql
SELECT e.name, e.salary,
       (SELECT SUM(x.salary) FROM employees x WHERE x.hire_date <= e.hire_date) AS payroll_so_far
FROM employees e
WHERE e.dept_id = 1
ORDER BY e.hire_date;
```
**Result**:

|  name  | salary | payroll_so_far |
|--------|--------|----------------|
| Asha   | 120000 | 190000         |
| Bilal  | 90000  | 280000         |
| Chitra | 90000  | 455000         |

It works in very old databases but is O(n²): for each row all earlier rows are read again. (The total includes the other departments' earlier hires, because the subquery is not restricted.) Say this when you show it.

**Practice 3 — Salary quartile and percentile**

```sql
SELECT name, salary,
       NTILE(4) OVER (ORDER BY salary DESC, id)                 AS quartile,
       CAST(100 * PERCENT_RANK() OVER (ORDER BY salary) AS INT) AS percentile
FROM employees
ORDER BY salary DESC, id;
```
**Result**:

|  name  | salary | quartile | percentile |
|--------|--------|----------|------------|
| Asha   | 120000 | 1        | 100        |
| Bilal  | 90000  | 1        | 71         |
| Chitra | 90000  | 2        | 71         |
| Farhan | 85000  | 2        | 57         |
| Esha   | 75000  | 3        | 42         |
| Dev    | 70000  | 3        | 28         |
| Gita   | 60000  | 4        | 14         |
| Hari   | 50000  | 4        | 0          |

`PERCENT_RANK` gives the share of rows that are lower, from 0 to 1. To find "the top 10 %", filter `PERCENT_RANK() OVER (ORDER BY salary DESC) <= 0.1` in an outer query.

**Practice 4 — Median salary**

```sql
WITH o AS (
    SELECT salary,
           ROW_NUMBER() OVER (ORDER BY salary) AS rn,
           COUNT(*) OVER ()                    AS n
    FROM employees
)
SELECT AVG(salary * 1.0) AS median
FROM o
WHERE rn IN ((n + 1) / 2, (n + 2) / 2);
```
**Result**:

| median  |
|---------|
| 80000.0 |

With 8 rows it averages the 4th and 5th; with 7 rows both expressions give 4. In T-SQL there is also `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) OVER ()`.

**Practice 5 — Latest visit per patient, all columns**

```sql
WITH r AS (
    SELECT v.*, ROW_NUMBER() OVER (PARTITION BY patient_id ORDER BY admitted DESC, id DESC) AS rn
    FROM visits v
)
SELECT p.name, r.ward, r.admitted, r.bill
FROM r JOIN patients p ON p.id = r.patient_id
WHERE r.rn = 1
ORDER BY p.name;
```
**Result**:

| name  | ward |  admitted  | bill  |
|-------|------|------------|-------|
| Amit  | ER   | 2024-02-15 | 15000 |
| Bina  | OPD  | 2024-03-05 | 1100  |
| Carl  | ICU  | 2024-02-01 | NULL  |
| Divya | OPD  | 2024-02-28 | 900   |

Compare with Day 11, Report 5: the window version reads the table once and always returns **one** row per patient, even if two visits have the same date.

**Practice 6 — Month-over-month growth in per cent**

```sql
WITH m AS (
    SELECT MONTH(sale_date) AS mon, SUM(amount) AS total FROM sales GROUP BY MONTH(sale_date)
)
SELECT mon, total,
       CAST(100.0 * (total - LAG(total) OVER (ORDER BY mon))
            / NULLIF(LAG(total) OVER (ORDER BY mon), 0) AS DECIMAL(6,1)) AS growth_pct
FROM m;
```
**Result**:

| mon | total | growth_pct |
|-----|-------|------------|
| 1   | 300   | NULL       |
| 2   | 450   | 50.0       |
| 3   | 350   | -22.2      |

`LAG` returns the previous **row**, not the previous month. If February had no sales, March would be compared with January. Join a calendar first if months can be missing. With data from several years, group by year and month; **year-over-year** is then `LAG(total, 12) OVER (ORDER BY yr, mon)`, provided that no month is missing.

**Practice 7 — Everyone below a given manager, with the total payroll**

```sql
WITH team AS (
    SELECT id, name, salary FROM employees WHERE name = 'Dev'
    UNION ALL
    SELECT e.id, e.name, e.salary FROM employees e JOIN team t ON e.manager_id = t.id
)
SELECT COUNT(*) AS people, SUM(salary) AS payroll FROM team;
```
**Result**:

| people | payroll |
|--------|---------|
| 2      | 145000  |

**Practice 8 — Delete 10 million old rows without stopping the application**

```sql
DECLARE @rows INT = 1;
WHILE @rows > 0
BEGIN
    DELETE TOP (4000) FROM audit_log WHERE created_at < '2020-01-01';
    SET @rows = @@ROWCOUNT;
    WAITFOR DELAY '00:00:00.100';          -- let other sessions work
END
```

One `DELETE` of 10 million rows would escalate to a table lock and fill the transaction log. Batches below 5,000 rows avoid escalation, each commits by itself, and the job can be stopped and continued. If most of the table must go, copy the rows to keep into a new table and swap the names; with partitioning, `SWITCH` a partition out.

**Practice 9 — First and last status of each day (sessions in a log)**

```sql
WITH log(emp, t, action) AS (VALUES
    ('Asha', '09:02', 'IN'), ('Asha', '13:00', 'OUT'), ('Asha', '13:40', 'IN'), ('Asha', '18:10', 'OUT'),
    ('Dev', '09:30', 'IN'), ('Dev', '17:45', 'OUT')),
paired AS (
    SELECT emp, t AS in_time, action,
           LEAD(t) OVER (PARTITION BY emp ORDER BY t) AS out_time
    FROM log
)
SELECT emp, in_time, out_time FROM paired WHERE action = 'IN' ORDER BY emp, in_time;
```
**Result**:

| emp  | in_time | out_time |
|------|---------|----------|
| Asha | 09:02   | 13:00    |
| Asha | 13:40   | 18:10    |
| Dev  | 09:30   | 17:45    |

`LEAD` pairs each IN with the event after it. In real data check that the next event **is** an OUT: people forget to punch out, and then two INs follow each other.

**Practice 10 — Rows where the value changed**

```sql
WITH h(patient, d, ward) AS (VALUES
    ('Amit', '2024-01-01', 'ER'), ('Amit', '2024-01-02', 'ER'), ('Amit', '2024-01-03', 'ICU'),
    ('Amit', '2024-01-04', 'ICU'), ('Amit', '2024-01-05', 'ER')),
x AS (SELECT *, LAG(ward) OVER (PARTITION BY patient ORDER BY d) AS prev FROM h)
SELECT patient, d, prev, ward FROM x WHERE prev IS NULL OR prev <> ward ORDER BY d;
```
**Result**:

| patient |     d      | prev | ward |
|---------|------------|------|------|
| Amit    | 2024-01-01 | NULL | ER   |
| Amit    | 2024-01-03 | ER   | ICU  |
| Amit    | 2024-01-05 | ICU  | ER   |

The daily log is reduced to transfers. `prev IS NULL` keeps the first row; without it, `NULL <> 'ER'` is UNKNOWN and the admission is lost.

**Practice 11 — Pareto: which products make up 80 % of sales?**

```sql
WITH s(sku, amount) AS (VALUES ('A1', 500), ('B2', 250), ('C3', 120), ('D4', 80), ('E5', 50)),
c AS (
    SELECT sku, amount,
           SUM(amount) OVER (ORDER BY amount DESC, sku ROWS UNBOUNDED PRECEDING) AS running,
           SUM(amount) OVER ()                                                   AS total
    FROM s
)
SELECT sku, amount, CAST(100.0 * running / total AS DECIMAL(5,1)) AS cumulative_pct
FROM c
WHERE running - amount < 0.8 * total            -- the row that crosses the limit is included
ORDER BY amount DESC;
```
**Result**:

| sku | amount | cumulative_pct |
|-----|--------|----------------|
| A1  | 500    | 50.0           |
| B2  | 250    | 75.0           |
| C3  | 120    | 87.0           |

**Practice 12 — How many patients were in the hospital on each day?**

```sql
WITH days AS (
    SELECT CAST('2024-01-04' AS DATE) AS d
    UNION ALL
    SELECT DATEADD(DAY, 1, d) FROM days WHERE d < '2024-01-13'
)
SELECT days.d, COUNT(v.id) AS occupied
FROM days
LEFT JOIN visits v ON v.admitted <= days.d AND (v.discharged > days.d OR v.discharged IS NULL)
GROUP BY days.d
HAVING COUNT(v.id) > 0
ORDER BY days.d;
```
**Result**:

|     d      | occupied |
|------------|----------|
| 2024-01-05 | 1        |
| 2024-01-06 | 1        |
| 2024-01-07 | 1        |
| 2024-01-08 | 1        |
| 2024-01-09 | 1        |
| 2024-01-10 | 1        |
| 2024-01-11 | 1        |

A range join with a generated calendar. The day of discharge does not count, because the bed is free again: another business rule to confirm.

**Practice 13 — Swap neighbouring seats (1↔2, 3↔4, an odd last seat stays)**

```sql
WITH seats(id, name) AS (VALUES (1, 'Asha'), (2, 'Bilal'), (3, 'Chitra'), (4, 'Dev'), (5, 'Esha'))
SELECT id,
       CASE WHEN id % 2 = 1 THEN COALESCE(LEAD(name) OVER (ORDER BY id), name)
            ELSE LAG(name) OVER (ORDER BY id) END AS name
FROM seats
ORDER BY id;
```
**Result**:

| id |  name  |
|----|--------|
| 1  | Bilal  |
| 2  | Asha   |
| 3  | Dev    |
| 4  | Chitra |
| 5  | Esha   |

**Practice 14 — Numbers that appear at least three times in a row**

```sql
WITH logs(id, num) AS (VALUES (1, 1), (2, 1), (3, 1), (4, 2), (5, 1), (6, 2), (7, 2)),
x AS (SELECT num, LAG(num) OVER (ORDER BY id) AS p1, LAG(num, 2) OVER (ORDER BY id) AS p2 FROM logs)
SELECT DISTINCT num FROM x WHERE num = p1 AND num = p2;
```
**Result**:

| num |
|-----|
| 1   |

For "N times in a row" with a large N, use the gaps-and-islands method instead of N `LAG`s.

**Practice 15 — Histogram: how many employees per salary band?**

```sql
SELECT (salary / 25000) * 25000 AS band_from, COUNT(*) AS people, REPLICATE('#', COUNT(*)) AS bar
FROM employees
GROUP BY salary / 25000
ORDER BY band_from;
```
**Result**:

| band_from | people | bar  |
|-----------|--------|------|
| 50000     | 3      | ###  |
| 75000     | 4      | #### |
| 100000    | 1      | #    |

Integer division does the grouping here (if `salary` is a `DECIMAL`, use `FLOOR(salary / 25000)`). Bands without people are missing; join a list of bands if the chart needs them.

**Practice 16 — How many people can board? (running limit)**

```sql
WITH q(turn, name, kg) AS (VALUES (1, 'Asha', 60), (2, 'Bilal', 85), (3, 'Chitra', 55), (4, 'Dev', 90), (5, 'Esha', 50)),
r AS (SELECT turn, name, SUM(kg) OVER (ORDER BY turn ROWS UNBOUNDED PRECEDING) AS load FROM q)
SELECT turn, name, load FROM r WHERE load <= 250 ORDER BY turn;
```
**Result**:

| turn |  name  | load |
|------|--------|------|
| 1    | Asha   | 60   |
| 2    | Bilal  | 145  |
| 3    | Chitra | 200  |

The last person who fits is `ORDER BY turn DESC` with `TOP 1`. The same query answers "which orders can we fill from the stock on hand, first come first served?"

**Practice 17 — Design the index**

For each query, which index would you create?

| Query | Index |
|---|---|
| `WHERE ward = 'ICU' AND admitted >= '2024-01-01'` | `(ward, admitted)`: equality first, then range |
| `WHERE patient_id = 5 ORDER BY admitted DESC` | `(patient_id, admitted DESC)`: no sort needed |
| `SELECT bill FROM visits WHERE patient_id = 5` | `(patient_id) INCLUDE (bill)` |
| `WHERE discharged IS NULL AND ward = 'ICU'` | `(ward) WHERE discharged IS NULL` |
| `WHERE YEAR(admitted) = 2024` | None yet: rewrite the condition first |
| `WHERE status = 'ACTIVE'`, 95 % of rows match | None: a scan is right |
| All of the first three at once | `(patient_id, admitted) INCLUDE (bill)` and `(ward, admitted)`: two indexes, not three |

The last row is the skill that matters: serve **many** queries with **few** indexes.

---

## 12. Common Mistakes & Anti-Patterns

### Mistake 1: A Window Function in WHERE

```sql
-- ❌ BAD — "Windowed functions can only appear in the SELECT or ORDER BY clauses"
SELECT name FROM employees WHERE ROW_NUMBER() OVER (ORDER BY salary DESC) = 1;

-- ✅ CORRECT
WITH r AS (SELECT name, ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn FROM employees)
SELECT name FROM r WHERE rn = 1;
```

### Mistake 2: `ROW_NUMBER` for "Nth Highest"

```sql
-- ❌ BAD — with two people on the top salary, row 2 is still the HIGHEST salary
ROW_NUMBER() OVER (ORDER BY salary DESC) = 2

-- ✅ CORRECT
DENSE_RANK() OVER (ORDER BY salary DESC) = 2
```

### Mistake 3: Forgetting the Frame

```sql
-- ❌ BAD — returns the current row, not the last one
LAST_VALUE(name) OVER (ORDER BY salary)

-- ✅ CORRECT
LAST_VALUE(name) OVER (ORDER BY salary ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
```

### Mistake 4: An Index per Column

```sql
-- ❌ BAD — three single-column indexes; the query can usually use only one well
CREATE INDEX i1 ON visits (ward); CREATE INDEX i2 ON visits (admitted); CREATE INDEX i3 ON visits (bill);

-- ✅ CORRECT — one index built for the query
CREATE INDEX ix_visits_ward_adm ON visits (ward, admitted) INCLUDE (bill);
```

### Mistake 5: `NOLOCK` Everywhere

```sql
-- ❌ BAD — dirty reads, missing rows and duplicate rows in a bill
SELECT SUM(amount) FROM bills WITH (NOLOCK) WHERE patient_id = 5;

-- ✅ CORRECT — readers do not block writers, and the data is right
ALTER DATABASE hospital SET READ_COMMITTED_SNAPSHOT ON;
```

### Mistake 6: A Trigger Written for One Row

```sql
-- ❌ BAD — an UPDATE of 500 rows writes one audit record
DECLARE @id INT; SELECT @id = id FROM inserted;
INSERT INTO audit (emp_id) VALUES (@id);

-- ✅ CORRECT
INSERT INTO audit (emp_id) SELECT id FROM inserted;
```

### Mistake 7: Swallowing Errors in CATCH

```sql
-- ❌ BAD — the caller believes that everything worked; the transaction may still be open
BEGIN CATCH
    PRINT 'error';
END CATCH

-- ✅ CORRECT
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK;
    THROW;
END CATCH
```

### Mistake 8: Read, Then Write, Without Protection

```sql
-- ❌ BAD — two sessions both read 10 and both sell
SELECT @q = qty FROM stock WHERE sku = 'A1';
IF @q >= 10 UPDATE stock SET qty = @q - 10 WHERE sku = 'A1';

-- ✅ CORRECT — check and change in one statement, then look at @@ROWCOUNT
UPDATE stock SET qty = qty - 10 WHERE sku = 'A1' AND qty >= 10;
```

### Mistake 9: A Cursor for a Set Operation

```sql
-- ❌ BAD — 100,000 loops to add 10 %
WHILE @@FETCH_STATUS = 0 BEGIN UPDATE employees SET salary = salary * 1.1 WHERE id = @id; ... END

-- ✅ CORRECT
UPDATE employees SET salary = salary * 1.1 WHERE dept_id = 1;
```

### Mistake 10: Remote Calls Inside a Transaction

```java
// ❌ BAD — locks are held while waiting for another company's server
@Transactional
public void discharge(Long id) {
    visitRepository.close(id);
    docuSign.sendEnvelope(id);          // 3 seconds, with locks
}

// ✅ CORRECT — commit first, then call (Day 15: @TransactionalEventListener)
public void discharge(Long id) {
    visitService.close(id);             // a short transaction
    docuSign.sendEnvelope(id);
}
```

---

## 13. Interview Questions & Answers

### Category A: CTEs and Window Functions (10 Questions)

---

**Q1 🟢: What is a CTE, and how does it differ from a temp table?**

**Answer**: A CTE is a named query, valid for one statement only and not stored. A temp table is stored in `tempdb`, lives until the session or procedure ends, and can have indexes and statistics. Use a CTE for readability and recursion, a temp table when an expensive result is used several times.

---

**Q2 🟡: What is a recursive CTE? Give an example.**

**Answer**: A CTE that refers to itself, with an anchor query and a recursive part joined by `UNION ALL`. The recursive part runs on the rows of the previous round until it returns nothing. Examples: an organisation chart, a category tree, generating a list of dates. SQL Server stops at 100 levels unless `MAXRECURSION` is raised.

---

**Q3 🟢: What is a window function? How is it different from `GROUP BY`?**

**Answer**: It calculates over a set of rows related to the current row and **keeps every row**. `GROUP BY` returns one row per group. With `SUM(salary) OVER (PARTITION BY dept_id)` you see each employee together with the department's total.

---

**Q4 🟢: What is the difference between `ROW_NUMBER`, `RANK` and `DENSE_RANK`?**

**Answer**: For salaries 100, 90, 90, 80: `ROW_NUMBER` gives 1, 2, 3, 4; `RANK` gives 1, 2, 2, 4; `DENSE_RANK` gives 1, 2, 2, 3. Use `DENSE_RANK` for "Nth highest", `ROW_NUMBER` for exactly one row per group.

---

**Q5 🟡: How do you get the top 3 salaries per department?**

**Answer**: `DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC)` in a CTE and `WHERE rnk <= 3` outside. With `ROW_NUMBER` you get three people instead of three salary levels.

---

**Q6 🟡: Why can a window function not be used in `WHERE`?**

**Answer**: It is calculated in the `SELECT` phase, after `WHERE`, `GROUP BY` and `HAVING`. Put it in a CTE or derived table and filter outside. Some databases, such as Snowflake, offer `QUALIFY` for this; SQL Server and MySQL do not.

---

**Q7 🟡: What do `LAG` and `LEAD` do?**

**Answer**: They return a value from an earlier or later row of the partition: `LAG(total, 1, 0) OVER (ORDER BY month)`. Typical uses are month-over-month change, days between visits, and pairing IN and OUT events. Before window functions this needed a self join.

---

**Q8 🔴: What is the difference between `ROWS` and `RANGE` in a window frame?**

**Answer**: `ROWS` counts physical rows. `RANGE` works with values and includes all rows that tie with the current one. With `ORDER BY` and no frame the default is `RANGE UNBOUNDED PRECEDING`, so a running total jumps for equal dates. Write `ROWS UNBOUNDED PRECEDING` explicitly; it is also faster in SQL Server.

---

**Q9 🔴: How do you find consecutive days (gaps and islands)?**

**Answer**: Subtract `ROW_NUMBER()` from the date, per person. Consecutive days give the same result, so group by it: `DATEADD(DAY, -ROW_NUMBER() OVER (PARTITION BY emp ORDER BY day), day)`. Then `HAVING COUNT(*) >= 3`. Remove duplicate days first, and use working-day numbers if weekends should not break the chain.

---

**Q10 🟡: How do you delete duplicate rows but keep one?**

**Answer**: `WITH d AS (SELECT ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn FROM users) DELETE FROM d WHERE rn > 1;` SQL Server allows deleting through the CTE. Then add a unique constraint.

### Category B: Indexes and Tuning (13 Questions)

---

**Q11 🟢: What is an index, and what does it cost?**

**Answer**: A sorted B+ tree structure that lets the database find rows in a few page reads instead of scanning the table. It costs disk space and memory, and slows `INSERT`, `UPDATE` and `DELETE`, because each affected index must be maintained.

---

**Q12 🟢: What is the difference between a clustered and a non-clustered index?**

**Answer**: A clustered index **is** the table: its leaf level holds the rows in key order, so there can be only one. A non-clustered index is a separate structure whose leaf holds the key and a pointer to the row; there can be many. Reading other columns through it needs a key lookup.

---

**Q13 🟡: What is a composite index, and why does the column order matter?**

**Answer**: An index over several columns, sorted by the first, then the second. It supports a seek only if the **leading** column is in the condition. For `(dept_id, salary)`, a filter on `salary` alone cannot seek. Put equality columns first, then the range or sort column.

---

**Q14 🟡: What is a covering index?**

**Answer**: One that contains all columns of a query, as keys or in `INCLUDE`, so the table is not read and there are no key lookups. It is often the largest single improvement for a frequent query.

---

**Q15 🟡: What is the difference between an index seek and an index scan?**

**Answer**: A seek goes through the tree directly to the matching rows. A scan reads the entire index. A scan is not always bad: for a small table, or if most rows are needed, it is the cheaper choice.

---

**Q16 🟡: What does sargable mean? Give an example.**

**Answer**: The condition can use an index seek. `YEAR(hire_date) = 2024` is not sargable, because the function hides the column. `hire_date >= '2024-01-01' AND hire_date < '2025-01-01'` is. Leading wildcards, arithmetic on the column and implicit type conversions have the same effect as a function.

---

**Q17 🔴: You created an index but the query does not use it. Why?**

**Answer**: Possible reasons: the condition is not sargable; the leading column is not filtered; the query returns a large share of the rows, so lookups would cost more than a scan; statistics are out of date; the types differ and cause an implicit conversion; or the table is small. I read the actual plan, compare estimated with actual rows, and then fix that cause. I use an index hint only as a last resort.

---

**Q18 🔴: How do you tune a slow query?**

**Answer**: "I measure first: actual plan and `STATISTICS IO`. I look for the operator with the most reads and for large differences between estimated and actual rows. Then I check whether all the data is needed, make conditions sargable, aggregate before joining, and replace cursors and per-row functions with set-based code. After that I add or extend an index, normally a covering one. Finally I compare the reads, check that the result is the same, and check the effect on writes."

---

**Q19 🔴: What is parameter sniffing?**

**Answer**: The plan of a procedure is compiled for the parameter values of the first call and then reused. If the data is unevenly distributed, that plan can be very bad for other values. Signs: the same procedure is sometimes fast and sometimes slow. Solutions: `OPTION (RECOMPILE)`, `OPTIMIZE FOR`, better indexes, or Query Store to force a good plan.

---

**Q20 🟡: What are statistics?**

**Answer**: Information about how values are distributed in a column: a histogram, density and row count. The optimizer uses them to estimate how many rows a step returns, and chooses the join type and index accordingly. If they are old, the estimates and therefore the plan are wrong. They update automatically after enough changes, or with `UPDATE STATISTICS`.

---

**Q21 🟡: What is a key lookup, and how do you get rid of it?**

**Answer**: The extra step from a non-clustered index to the table to read columns the index does not contain. For a few rows it is cheap; for thousands it dominates the plan or makes the optimizer choose a scan. Remove it by adding the missing columns with `INCLUDE`, or by selecting fewer columns.

---

**Q22 🟡: What makes a good clustered index key?**

**Answer**: Narrow, unique, static and ever-increasing, such as an `INT` or `BIGINT IDENTITY`. A random GUID causes page splits and fragmentation, and because the clustered key is stored in every non-clustered index, a wide key makes them all larger.

---

**Q23 🟡: Can you have too many indexes?**

**Answer**: Yes. Each one slows writes, takes memory and makes the optimizer's work longer. Merge overlapping indexes, `(a)` is redundant next to `(a, b)`, and remove those that `sys.dm_db_index_usage_stats` shows as written but never read. Check over a full business cycle first: an index may be needed only at month end.

### Category C: Procedures, Functions, Triggers (8 Questions)

---

**Q24 🟢: What is the difference between a stored procedure and a function?**

**Answer**: A function must return a value or table, can be used inside a `SELECT`, and may not change data. A procedure is called with `EXEC`, can change data, use transactions and `TRY…CATCH`, and return several result sets and `OUTPUT` parameters. A procedure can call a function, not the other way round.

---

**Q25 🟡: What are the advantages and disadvantages of stored procedures?**

**Answer**: Advantages: fewer round trips, plan reuse, permissions on the procedure instead of on tables, and efficient set-based work next to the data. Disadvantages: vendor lock-in, harder testing and version control, and logic split between database and application. I use them for heavy data processing and keep business rules in the service layer.

---

**Q26 🟡: What is a trigger? What are the `inserted` and `deleted` tables?**

**Answer**: Code that runs automatically on `INSERT`, `UPDATE` or `DELETE`, either `AFTER` or `INSTEAD OF`. `inserted` holds the new rows, `deleted` the old ones; an update fills both. In SQL Server a trigger fires once per **statement**, so it must handle many rows.

---

**Q27 🟡: What is dynamic SQL, and how do you make it safe?**

**Answer**: SQL text built at runtime. Pass values as parameters with `sp_executesql`, check column names against an allow-list and wrap them with `QUOTENAME()`. Never concatenate user input. A typical use is a search screen with many optional filters.

---

**Q28 🟡: What is a cursor, and why should you avoid it?**

**Answer**: It processes rows one at a time. SQL engines are optimized for sets, so a cursor over 100,000 rows can take minutes where one `UPDATE` takes a second, and it holds locks longer. It is acceptable for administrative loops or if a procedure must be called per row.

---

**Q29 🔴: How do you handle errors and transactions in a stored procedure?**

**Answer**: `SET XACT_ABORT ON`, then `BEGIN TRY` with `BEGIN TRAN … COMMIT`, and in `BEGIN CATCH` `IF @@TRANCOUNT > 0 ROLLBACK; THROW;`. `XACT_ABORT` also covers errors and client timeouts that would leave a transaction open. `THROW` passes the original error to Java, where it becomes an `SQLException`.

---

**Q30 🟡: What are the main differences between T-SQL and PL/SQL?**

**Answer**: PL/SQL has packages, `%TYPE`, row-level triggers and an `EXCEPTION` section, and returns result sets through `SYS_REFCURSOR`. T-SQL uses `TRY…CATCH`, returns result sets directly, has temp tables in `tempdb` and fires triggers once per statement. `SELECT INTO` a variable without a row raises `NO_DATA_FOUND` in PL/SQL, while T-SQL silently keeps the old value. For bulk work PL/SQL offers `BULK COLLECT` and `FORALL`.

---

**Q31 🟡: How do you pass a list of values to a stored procedure?**

**Answer**: In SQL Server with a table-valued parameter; for simple cases `STRING_SPLIT`, for structured data `OPENJSON`. Not by concatenating an `IN` list. A prepared `IN (?, ?, …)` is limited to about 2,100 parameters.

### Category D: Normalization and Views (5 Questions)

---

**Q32 🟢: What is normalization? Explain 1NF, 2NF and 3NF.**

**Answer**: Organising tables so that each fact is stored once. 1NF: atomic values, no lists in a column. 2NF: no non-key column depends on only part of a composite key. 3NF: no non-key column depends on another non-key column. In short, every column depends on the key, the whole key and nothing but the key.

---

**Q33 🟡: What is the difference between 3NF and BCNF?**

**Answer**: BCNF requires that **every** determinant is a candidate key. 3NF allows an exception if the dependent column is part of a candidate key. They differ only for tables with overlapping candidate keys, for example `(student, course) → teacher` together with `teacher → course`.

---

**Q34 🟡: When would you denormalize?**

**Answer**: When a measured read problem cannot be solved with indexes: reports, dashboards, aggregates over many rows. I keep the normalized tables as the source and add a derived copy, such as an indexed view or a summary table filled by a job, and define how it stays correct.

---

**Q35 🟢: What is a view? Does it improve performance?**

**Answer**: A stored query that is used like a table. It simplifies queries and limits access, but a normal view does not improve performance: its text is merged into your query. An **indexed view** stores the result physically and can speed up aggregates, at the cost of slower writes.

---

**Q36 🟡: Can you update data through a view?**

**Answer**: Yes, if the change affects one base table and the view has no aggregates, `DISTINCT`, `GROUP BY` or set operation. Otherwise use an `INSTEAD OF` trigger. `WITH CHECK OPTION` rejects changes that would make the row invisible in the view.

### Category E: Transactions and Locking (10 Questions)

---

**Q37 🟢: Explain ACID.**

**Answer**: Atomicity: all statements succeed or none. Consistency: constraints hold before and after. Isolation: parallel transactions do not see each other's unfinished work. Durability: committed data survives a crash, because the log is written to disk first.

---

**Q38 🟡: What are the isolation levels, and which problems do they prevent?**

**Answer**: `READ UNCOMMITTED` prevents nothing. `READ COMMITTED` prevents dirty reads. `REPEATABLE READ` also prevents non-repeatable reads. `SERIALIZABLE` also prevents phantoms. `SNAPSHOT` prevents all three with row versions instead of locks. SQL Server's default is `READ COMMITTED`, MySQL's is `REPEATABLE READ`.

---

**Q39 🟡: What is the difference between a non-repeatable read and a phantom read?**

**Answer**: Non-repeatable: the **same row** has a different value on the second read, because somebody updated it. Phantom: the same **condition** returns additional or fewer rows, because somebody inserted or deleted. Row locks prevent the first; range locks are needed for the second.

---

**Q40 🟡: What is a deadlock, and how do you prevent it?**

**Answer**: Two sessions each hold a lock that the other needs. SQL Server ends one with error 1205. Prevention: use the same order of access everywhere, keep transactions short, create indexes so that fewer rows are locked, use RCSI for readers, and retry the whole transaction in the application.

---

**Q41 🔴: Is `NOLOCK` a good way to speed up queries?**

**Answer**: Usually not. It reads uncommitted data, and it can skip or duplicate rows when pages split during a scan. It removes blocking, not slowness. If blocking is the problem, use `READ_COMMITTED_SNAPSHOT`. I would accept `NOLOCK` only for approximate monitoring figures.

---

**Q42 🟡: What is the difference between optimistic and pessimistic locking?**

**Answer**: Pessimistic locks the row when reading (`UPDLOCK`, `FOR UPDATE`), so others wait: right if conflicts are frequent. Optimistic does not lock; it checks a version column when writing, and a conflict is reported: right if conflicts are rare and the user thinks for minutes. In JPA: `@Lock(PESSIMISTIC_WRITE)` and `@Version`.

---

**Q43 🔴: What is the difference between `READ COMMITTED SNAPSHOT` and `SNAPSHOT` isolation?**

**Answer**: Both read row versions instead of waiting for locks. RCSI shows the data as of the start of each **statement**, is a database option and needs no code change. `SNAPSHOT` shows the data as of the start of the **transaction**, must be requested, and raises error 3960 if another transaction has changed a row that you want to update. Neither prevents write skew; that needs `SERIALIZABLE` or an explicit lock.

---

**Q44 🟡: What is a write-ahead log?**

**Answer**: Each change is written to the transaction log on disk **before** `COMMIT` returns; the data pages follow later. After a crash the database replays committed changes from the log and undoes unfinished ones. It delivers the A and the D of ACID, and is also the basis of log backups and replication.

---

**Q45 🔴: What is lock escalation?**

**Answer**: To save memory, SQL Server replaces many row or page locks by one table lock once a statement holds about 5,000 of them. Everybody else on that table then waits. Avoid it by changing data in batches under that number, and with indexes that make a statement touch fewer rows.

---

**Q46 🔴: Two users transfer stock at the same time, one from A to B, the other from B to A. What can happen?**

**Answer**: A deadlock: session 1 locks A and wants B, session 2 locks B and wants A. Lock in a fixed order, for example always the lower warehouse id first, or change both rows with a single `UPDATE … CASE` statement. Add a retry for error 1205. It is the same solution as for two Java threads transferring between accounts.

### Category F: Data Tasks and Project (7 Questions)

---

**Q47 🟡: What is the difference between a temp table and a table variable?**

**Answer**: Both are in `tempdb`. A temp table has statistics, can be indexed later and is visible in nested procedures. A table variable has no statistics, so before SQL Server 2019 the optimizer assumed one row, and it is not affected by `ROLLBACK`. Use temp tables for more than a few hundred rows.

---

**Q48 🟡: What is `MERGE`? What are its risks?**

**Answer**: Insert, update and delete in one statement by comparing a source with a target: good for synchronising a staging table. Risks: without `HOLDLOCK` two sessions can both decide to insert; duplicate keys in the source cause an error; and `NOT MATCHED BY SOURCE THEN DELETE` removes everything missing from an incomplete file.

---

**Q49 🟡: How do you turn rows into columns?**

**Answer**: `PIVOT`, or conditional aggregation: `SUM(CASE WHEN month = 1 THEN amount END) AS jan`. The second works in every database. If the columns are not known in advance, build the list with `STRING_AGG(QUOTENAME(...))` and run it with `sp_executesql`.

---

**Q50 🔴: Tell me about a stored procedure you optimized.**

**Answer**: Use your real story from the Central Tower project, in this order: "The dashboard procedure took 45 seconds. I looked at the actual plan with `STATISTICS IO` on and found [your most expensive operator]. The cause was [scan because of …, key lookups, repeated subqueries]. I changed [rewrite] and added [index with its columns, and the reason for the order]. It then took about 2 seconds. I checked that the result was identical by comparing old and new output with `EXCEPT`, and watched the effect on inserts." Fill the brackets **before** the interview; the follow-up questions will be about exactly those.

---

**Q51 🔴: How do you remove millions of old rows from a table that is in use?**

**Answer**: In batches of fewer than 5,000 rows, each its own transaction, with a short pause: `DELETE TOP (4000) … WHERE created_at < @limit` in a loop until `@@ROWCOUNT` is 0. This avoids lock escalation and a full transaction log, and can be resumed. An index on the date column is needed. If old data is removed regularly, partition by month and switch the partition out.

---

**Q52 🔴: How do you make sure that an optimized query still returns the same result?**

**Answer**: Run old and new for several parameter sets, including edge cases such as an empty group and NULLs, store both results and compare them with `EXCEPT` in both directions plus the row counts. Then keep one such case as an automated test.

---

**Q53 🟡: What is table partitioning? How is it different from sharding?**

**Answer**: Partitioning splits one table by a key, such as the month, inside one database. Queries that filter on the key read only some partitions, and an old month can be removed almost instantly. Sharding spreads the data over several servers to scale writes and storage, but makes joins, transactions and unique constraints across shards difficult. I would try indexes, archiving and partitioning first.

### Category G: Predict the Output (10 Questions)

---

**Q54 🟡: Predict the output — three ranking functions:**
```sql
WITH t(v) AS (VALUES (10), (20), (20), (20), (30))
SELECT v, ROW_NUMBER() OVER (ORDER BY v DESC) AS rn, RANK() OVER (ORDER BY v DESC) AS r, DENSE_RANK() OVER (ORDER BY v DESC) AS dr
FROM t ORDER BY rn;
```
**Answer**:

| v  | rn | r | dr |
|----|----|---|----|
| 30 | 1  | 1 | 1  |
| 20 | 2  | 2 | 2  |
| 20 | 3  | 2 | 2  |
| 20 | 4  | 2 | 2  |
| 10 | 5  | 5 | 3  |

After three equal values `RANK` jumps to 5, `DENSE_RANK` continues with 3.

---

**Q55 🔴: Predict the output — a running sum with ties:**
```sql
WITH t(d, x) AS (VALUES (1, 10), (2, 20), (2, 30), (3, 40))
SELECT d, x, SUM(x) OVER (ORDER BY d) AS running FROM t ORDER BY d, x;
```
**Answer**:

| d | x  | running |
|---|----|---------|
| 1 | 10 | 10      |
| 2 | 20 | 60      |
| 2 | 30 | 60      |
| 3 | 40 | 100     |

The default frame is `RANGE`, so both rows with `d = 2` get the total of the complete tie group.

---

**Q56 🟡: Predict the output — COUNT with and without ORDER BY:**
```sql
WITH t(g, x) AS (VALUES ('a', 1), ('a', 2), ('b', 3))
SELECT g, x, COUNT(*) OVER (PARTITION BY g) AS c1, COUNT(*) OVER (PARTITION BY g ORDER BY x) AS c2
FROM t ORDER BY g, x;
```
**Answer**:

| g | x | c1 | c2 |
|---|---|----|----|
| a | 1 | 2  | 1  |
| a | 2 | 2  | 2  |
| b | 3 | 1  | 1  |

Adding `ORDER BY` changes the frame from the entire partition to "up to the current row".

---

**Q57 🟡: Predict the output — CASE order:**
```sql
WITH t(s) AS (VALUES (95), (70), (40), (NULL))
SELECT s, CASE WHEN s >= 50 THEN 'pass' WHEN s >= 90 THEN 'top' ELSE 'fail' END AS r FROM t;
```
**Answer**:

|  s   |  r   |
|------|------|
| 95   | pass |
| 70   | pass |
| 40   | fail |
| NULL | fail |

95 never reaches "top": the first true condition wins. NULL falls through to `ELSE`, probably not what the author wanted.

---

**Q58 🟡: Predict the output — LAG across partitions:**
```sql
WITH t(p, d) AS (VALUES ('a', 1), ('a', 4), ('b', 6))
SELECT p, d, LAG(d) OVER (ORDER BY d) AS l1, LAG(d) OVER (PARTITION BY p ORDER BY d) AS l2 FROM t ORDER BY d;
```
**Answer**:

| p | d |  l1  |  l2  |
|---|---|------|------|
| a | 1 | NULL | NULL |
| a | 4 | 1    | 1    |
| b | 6 | 4    | NULL |

Without `PARTITION BY`, b's first row looks back into a's data.

---

**Q59 🔴: Predict the output — LAST_VALUE:**
```sql
WITH t(x) AS (VALUES (1), (2), (3))
SELECT x, FIRST_VALUE(x) OVER (ORDER BY x) AS f, LAST_VALUE(x) OVER (ORDER BY x) AS l, MAX(x) OVER () AS m FROM t ORDER BY x;
```
**Answer**:

| x | f | l | m |
|---|---|---|---|
| 1 | 1 | 1 | 3 |
| 2 | 1 | 2 | 3 |
| 3 | 1 | 3 | 3 |

The default frame ends at the current row. `MAX(x) OVER ()` has no `ORDER BY`, so it sees everything.

---

**Q60 🔴: Predict the output — a window function together with GROUP BY:**
```sql
SELECT dept_id, SUM(salary) AS dept_sum, SUM(SUM(salary)) OVER () AS grand, RANK() OVER (ORDER BY SUM(salary) DESC) AS rnk
FROM employees WHERE dept_id IS NOT NULL
GROUP BY dept_id ORDER BY dept_id;
```
**Answer**:

| dept_id | dept_sum | grand  | rnk |
|---------|----------|--------|-----|
| 1       | 300000   | 590000 | 1   |
| 2       | 145000   | 590000 | 2   |
| 3       | 145000   | 590000 | 2   |

The window functions run **after** grouping, on three rows. `SUM(SUM(x)) OVER ()` is legal: the inner one is the aggregate, the outer one the window function.

---

**Q61 🟡: Predict the output — a recursive CTE:**
```sql
WITH RECURSIVE n(i, f) AS (                 -- T-SQL: without the word RECURSIVE
    SELECT 1, 1
    UNION ALL
    SELECT i + 1, f * (i + 1) FROM n WHERE i < 5
)
SELECT i, f FROM n ORDER BY i;
```
**Answer**:

| i |  f  |
|---|-----|
| 1 | 1   |
| 2 | 2   |
| 3 | 6   |
| 4 | 24  |
| 5 | 120 |

Factorials. The condition `i < 5` is tested on the **previous** row, so 5 itself is still produced.

---

**Q62 🟡: Predict the output — NULLIF and COALESCE:**
```sql
SELECT NULLIF(5, 5) AS a, NULLIF(5, 0) AS b, COALESCE(NULLIF(0, 0), -1) AS c, 10 / NULLIF(0, 0) AS d;
```
**Answer**:

|  a   | b | c  |  d   |
|------|---|----|------|
| NULL | 5 | -1 | NULL |

`10 / NULL` is NULL, not an error. That is the purpose of `NULLIF` in a division.

---

**Q63 🔴: Predict the output — filtering before and after the window:**
```sql
SELECT 'inside' AS filter_at, name, ROW_NUMBER() OVER (ORDER BY salary DESC, id) AS rn FROM employees WHERE dept_id = 3
UNION ALL
SELECT 'outside', name, rn FROM (SELECT name, dept_id, ROW_NUMBER() OVER (ORDER BY salary DESC, id) AS rn FROM employees) t WHERE dept_id = 3;
```
**Answer**:

| filter_at |  name  | rn |
|-----------|--------|----|
| inside    | Farhan | 1  |
| inside    | Gita   | 2  |
| outside   | Farhan | 4  |
| outside   | Gita   | 7  |

`WHERE` in the same query runs first, so the numbers are 1 and 2. Filtering outside keeps the rank within the whole company.

---

> [!TIP]
> **Day 12 Completion Checklist** ✅
> - [ ] Can write several CTEs and a recursive one for a hierarchy
> - [ ] Know that a CTE is not stored, and when to use a temp table
> - [ ] Can explain `ROW_NUMBER`, `RANK` and `DENSE_RANK` with one example
> - [ ] Can write "top N per group" from memory
> - [ ] Can use `LAG` and `LEAD` for change over time
> - [ ] Can write a running total and explain `ROWS` vs `RANGE`
> - [ ] Know the `LAST_VALUE` trap
> - [ ] Can solve consecutive days (gaps and islands)
> - [ ] Can explain clustered vs non-clustered with a drawing
> - [ ] Know the leftmost prefix rule and how to order index columns
> - [ ] Can explain covering index, key lookup and `INCLUDE`
> - [ ] Can turn three non-sargable conditions into sargable ones
> - [ ] Can name five things to look for in an execution plan
> - [ ] Can write a procedure with `TRY…CATCH`, `THROW` and a transaction
> - [ ] Know procedure vs function, and why triggers must handle many rows
> - [ ] Can explain 1NF to BCNF with one example
> - [ ] Can draw the isolation level table
> - [ ] Know why `NOLOCK` is dangerous and what RCSI does
> - [ ] Can explain a deadlock and four ways to prevent it
> - [ ] Know temp table vs table variable, `MERGE` and pivoting with `CASE`
> - [ ] Have written down the real details of the 45 s → 2 s story
> - [ ] Can predict the output for every question in Category G

---

**Tomorrow (Day 13)**: Spring Core — IoC, dependency injection, bean scopes and lifecycle, configuration, AOP and how Spring really creates your objects 🚀
