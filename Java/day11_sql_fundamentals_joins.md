# 📘 Day 11 — SQL Fundamentals & Joins

**Duration**: ~5 hours
**Goal**: Write correct SQL without hesitation: table design and constraints, filtering with NULL, grouping, every join, subqueries and set operations, plus the classic interview queries in several forms.

---

## 📑 Table of Contents

1. [Basics and the Practice Database](#1-basics-and-the-practice-database)
   - 1.1 Why SQL Still Decides Interviews
   - 1.2 The Practice Database
   - 1.3 The Five Command Groups
2. [DDL — Tables and Constraints](#2-ddl--tables-and-constraints)
   - 2.1 CREATE TABLE
   - 2.2 Constraints
   - 2.3 Foreign Key Actions
   - 2.4 ALTER TABLE
   - 2.5 DELETE vs TRUNCATE vs DROP
   - 2.6 Data Types Worth Discussing
   - 2.7 Workshop — From Requirement to Schema
3. [DML, TCL and DCL](#3-dml-tcl-and-dcl)
   - 3.1 INSERT
   - 3.2 UPDATE and DELETE Safely
   - 3.3 Transactions
   - 3.4 GRANT, REVOKE, DENY
4. [SELECT and Filtering](#4-select-and-filtering)
   - 4.1 Logical Order of Execution
   - 4.2 WHERE Operators
   - 4.3 LIKE and Wildcards
   - 4.4 NULL and Three-Valued Logic
   - 4.5 ORDER BY, DISTINCT and Paging
5. [Aggregates and Grouping](#5-aggregates-and-grouping)
   - 5.1 Aggregate Functions and NULL
   - 5.2 GROUP BY
   - 5.3 WHERE vs HAVING
   - 5.4 Conditional Aggregation
   - 5.5 STRING_AGG, ROLLUP and Friends
   - 5.6 Questions About Whole Groups
6. [Joins](#6-joins)
   - 6.1 The Picture
   - 6.2 INNER JOIN
   - 6.3 LEFT and RIGHT JOIN
   - 6.4 FULL OUTER JOIN
   - 6.5 SELF JOIN
   - 6.6 CROSS JOIN and NATURAL JOIN
   - 6.7 Joining More Than Two Tables
   - 6.8 ON vs WHERE in an Outer Join
   - 6.9 The Row-Multiplication Trap
   - 6.10 Non-Equi Joins
   - 6.11 How the Database Executes a Join
   - 6.12 Debugging a Query That Returns Wrong Numbers
   - 6.13 Paper Exercise — Every Join on Two Tiny Tables
7. [Subqueries](#7-subqueries)
   - 7.1 The Five Shapes
   - 7.2 Correlated Subqueries
   - 7.3 EXISTS vs IN vs JOIN
   - 7.4 The NOT IN NULL Trap
   - 7.5 Derived Tables and APPLY
   - 7.6 One Question, Five Solutions
8. [Set Operations](#8-set-operations)
9. [Classic Interview Queries — Solved](#9-classic-interview-queries--solved)
   - 9.1 Workshop — Hospital Reports
   - 9.2 The Same Task in Three Databases
   - 9.3 Workshop — Timesheets and Stock
10. [SQL From Java](#10-sql-from-java)
11. [Common Mistakes & Anti-Patterns (10)](#11-common-mistakes--anti-patterns)
12. [Interview Questions & Answers (55+)](#12-interview-questions--answers)

---

## 1. Basics and the Practice Database

### 1.1 Why SQL Still Decides Interviews

> **SQL** (Structured Query Language) is **declarative**: you describe the result you want, and the database's optimizer decides how to get it.

For a Java developer with two to three years of experience, SQL is often the round that decides. Two points matter: you must write joins and grouping **correctly, on paper, without autocomplete**, and you must know the traps: NULL, duplicates after a join, filtering in the wrong place.

> [!NOTE]
> **Dialect**: the examples use **MS SQL Server** (T-SQL) syntax, because two of your projects use it. Differences in MySQL and Oracle are pointed out where they matter. The result tables were produced by running each query, in an equivalent standard form where the syntax exists only in SQL Server.

### 1.2 The Practice Database

Everything today uses these four small tables. Create them once and run every query yourself.

```
departments                employees                                      assignments         projects
┌────┬─────────┐ 1      N ┌────┬────────┬─────────┬────────────┐ 1     N ┌────────┬────────────┐ N   1 ┌────┐
│ id │ name    │◄─────────│ id │ name   │ dept_id │ manager_id │◄────────│ emp_id │ project_id │──────►│ id │
└────┴─────────┘          └────┴────────┴─────────┴────────────┘         └────────┴────────────┘       └────┘
                             ▲                          │
                             └──────────────────────────┘  self reference: a manager is an employee
```

```sql
SELECT * FROM employees;
```
**Result**:

| id |  name  | dept_id | manager_id | salary | hire_date  |       email       |
|----|--------|---------|------------|--------|------------|-------------------|
| 1  | Asha   | 1       | NULL       | 120000 | 2018-04-01 | asha@example.com  |
| 2  | Bilal  | 1       | 1          | 90000  | 2019-07-15 | bilal@example.com |
| 3  | Chitra | 1       | 1          | 90000  | 2021-01-10 | NULL              |
| 4  | Dev    | 2       | 1          | 70000  | 2017-03-20 | dev@example.com   |
| 5  | Esha   | 2       | 4          | 75000  | 2022-08-01 | esha@example.com  |
| 6  | Farhan | 3       | 1          | 85000  | 2020-02-14 | NULL              |
| 7  | Gita   | 3       | 6          | 60000  | 2023-11-05 | gita@example.com  |
| 8  | Hari   | NULL    | 1          | 50000  | 2024-02-20 | NULL              |

```sql
SELECT * FROM departments;
```
**Result**:

| id |  name   | location |
|----|---------|----------|
| 1  | IT      | Pune     |
| 2  | HR      | Mumbai   |
| 3  | Finance | Delhi    |
| 4  | Legal   | Pune     |

```sql
SELECT p.id, p.name AS project, a.emp_id, a.hours
FROM projects p JOIN assignments a ON a.project_id = p.id
ORDER BY p.id, a.emp_id;
```
**Result**:

| id |    project    | emp_id | hours |
|----|---------------|--------|-------|
| 10 | Healthcare    | 1      | 40    |
| 10 | Healthcare    | 2      | 120   |
| 10 | Healthcare    | 3      | 80    |
| 20 | Timesheet     | 5      | 90    |
| 20 | Timesheet     | 6      | 30    |
| 30 | Central Tower | 2      | 60    |

**The special rows were chosen on purpose**; remember them, because they create every interesting case today:
- **Hari** has no department (`dept_id` is NULL)
- **Legal** has no employees
- **Asha** has no manager
- **Bilal and Chitra** earn the same
- **Esha** earns more than her manager Dev
- Three employees have no email

### 1.3 The Five Command Groups

| Group | Full name | Commands | Can be rolled back? |
|---|---|---|---|
| **DDL** | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | SQL Server: yes. Oracle, MySQL: **no**, it auto-commits |
| **DML** | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE`, `MERGE` | ✅ |
| **DQL** | Data Query Language | `SELECT` | Changes nothing |
| **DCL** | Data Control Language | `GRANT`, `REVOKE`, `DENY` | — |
| **TCL** | Transaction Control Language | `BEGIN TRAN`, `COMMIT`, `ROLLBACK`, `SAVE TRAN` | — |

> [!IMPORTANT]
> **"DDL cannot be rolled back" is only half true.** In Oracle and MySQL a DDL statement commits implicitly. In SQL Server and PostgreSQL, `CREATE`, `ALTER`, `DROP` and even `TRUNCATE` can be rolled back inside a transaction. Naming the database in your answer shows real experience.

---

## 2. DDL — Tables and Constraints

### 2.1 CREATE TABLE

```sql
CREATE TABLE departments (
    id        INT IDENTITY(1,1),                       -- auto-number: MySQL AUTO_INCREMENT, Oracle GENERATED AS IDENTITY
    name      VARCHAR(50) NOT NULL,
    location  VARCHAR(50) NULL,
    CONSTRAINT pk_departments      PRIMARY KEY (id),
    CONSTRAINT uq_departments_name UNIQUE (name)
);

CREATE TABLE employees (
    id          INT IDENTITY(1,1)  CONSTRAINT pk_employees PRIMARY KEY,
    name        NVARCHAR(50)       NOT NULL,
    dept_id     INT                NULL,
    manager_id  INT                NULL,
    salary      DECIMAL(12,2)      NOT NULL,
    hire_date   DATE               NOT NULL CONSTRAINT df_employees_hired DEFAULT CAST(GETDATE() AS DATE),
    email       VARCHAR(100)       NULL,
    CONSTRAINT fk_employees_dept    FOREIGN KEY (dept_id)    REFERENCES departments(id),
    CONSTRAINT fk_employees_manager FOREIGN KEY (manager_id) REFERENCES employees(id),
    CONSTRAINT ck_employees_salary  CHECK (salary > 0)
);
```

**Always name your constraints.** Otherwise SQL Server invents names such as `FK__employees__dept___3B75D760`, different on every server, and your migration script cannot drop them.

### 2.2 Constraints

| Constraint | Guarantees | NULL allowed? | How many per table |
|---|---|---|---|
| `NOT NULL` | A value is present | ❌ | Any |
| `UNIQUE` | No duplicates | One NULL in SQL Server; many in MySQL, Oracle, PostgreSQL | Any |
| `PRIMARY KEY` | Unique **and** not null: identifies the row | ❌ | **One** (may have several columns) |
| `FOREIGN KEY` | The value exists in the parent table | ✅ | Any |
| `CHECK` | A condition holds | ✅ The check passes if it is *unknown* | Any |
| `DEFAULT` | A value when none is given | — | One per column |

**Primary key vs unique key**

| | `PRIMARY KEY` | `UNIQUE` |
|---|---|---|
| Number | One | Many |
| NULL | Never | Allowed |
| Default index in SQL Server | **Clustered** | Non-clustered |
| Purpose | Identity of the row | A business rule, e.g. unique email |

**Constraints reject bad data, whatever application sends it.** Each of these fails:

```sql
INSERT INTO employees (name, dept_id, salary, hire_date) VALUES ('Ivan', 99, 50000, '2024-03-01');   -- no department 99
```

```
The INSERT statement conflicted with the FOREIGN KEY constraint "fk_employees_dept".
```

```sql
INSERT INTO employees (name, dept_id, salary, hire_date) VALUES ('Ivan', 1, -5, '2024-03-01');       -- violates CHECK
DELETE FROM departments WHERE id = 1;                                                               -- employees still refer to it
```

**Kinds of keys** — a frequent warm-up question:

| Key | Meaning | Example |
|---|---|---|
| Super key | Any set of columns that is unique | `{id, name}` |
| Candidate key | A **minimal** super key | `{id}`, `{email}` if mandatory |
| Primary key | The candidate key you chose | `id` |
| Alternate key | The candidate keys you did not choose | `email` |
| Composite key | More than one column | `(emp_id, project_id)` |
| Foreign key | Refers to a key in another table | `dept_id` |
| Surrogate key | Artificial, without business meaning | `IDENTITY`, UUID |
| Natural key | From the real world | Passport number |

> [!TIP]
> **Surrogate or natural primary key?** Usually surrogate: business values change (an email, even a medical record number after merging two patients), and a change would have to be copied to every child table. Keep the natural key as a `UNIQUE` constraint so that duplicates are still impossible.

### 2.3 Foreign Key Actions

```sql
CONSTRAINT fk_assignment_emp FOREIGN KEY (emp_id) REFERENCES employees(id) ON DELETE CASCADE
```

| Action | When the parent row is deleted |
|---|---|
| `NO ACTION` (default) | The delete is refused |
| `CASCADE` | The children are deleted too |
| `SET NULL` | The children's foreign key becomes NULL |
| `SET DEFAULT` | …becomes the default value |

Use `CASCADE` only for true "part of" relations, such as order and order lines. A cascade from `patients` to `medical_records` could erase legal records with one mistaken delete.

> [!CAUTION]
> **SQL Server does not create an index on a foreign key column.** (MySQL's InnoDB does.) Without one, joins and parent deletes scan the child table. Creating the index is one of the easiest performance wins; see Day 12.

### 2.4 ALTER TABLE

```sql
ALTER TABLE employees ADD phone VARCHAR(15) NULL;                       -- add a column
ALTER TABLE employees ALTER COLUMN phone VARCHAR(20) NOT NULL;          -- change it (MySQL: MODIFY)
ALTER TABLE employees DROP COLUMN phone;
ALTER TABLE employees ADD CONSTRAINT uq_email UNIQUE (email);
ALTER TABLE employees DROP CONSTRAINT uq_email;
EXEC sp_rename 'employees.name', 'full_name', 'COLUMN';                 -- MySQL/Oracle: RENAME COLUMN
```

**Adding a `NOT NULL` column to a table that has rows** needs a `DEFAULT`, or it fails. The safe order for a large live table: add it as nullable, fill it in batches, then change it to `NOT NULL`.

### 2.5 DELETE vs TRUNCATE vs DROP

| | `DELETE` | `TRUNCATE` | `DROP` |
|---|---|---|---|
| Removes | Selected rows | **All** rows | Rows **and** the table |
| Type | DML | DDL | DDL |
| `WHERE` | ✅ | ❌ | ❌ |
| Speed on a large table | Slow: logs each row | Fast: **minimally logged**, only the page releases | Fast |
| Fires `DELETE` triggers | ✅ | ❌ | ❌ |
| Resets `IDENTITY` | ❌ | ✅ | — |
| Allowed if a foreign key refers to it | If no child rows | ❌ Even if the child table is empty | ❌ |
| Roll back in SQL Server | ✅ | ✅ | ✅ |
| Roll back in Oracle / MySQL | ✅ | ❌ | ❌ (Oracle: `FLASHBACK TABLE`) |

**Analogy**: `DELETE` crosses names out of a notebook one by one. `TRUNCATE` tears out all the pages. `DROP` throws the notebook away.

### 2.6 Data Types Worth Discussing

| Choice | Rule |
|---|---|
| `VARCHAR` vs `NVARCHAR` | `NVARCHAR` is Unicode, 2 bytes per character: names in Indian languages. Comparing an indexed `VARCHAR` column with an `NVARCHAR` parameter can prevent an index seek |
| `CHAR(n)` vs `VARCHAR(n)` | `CHAR` is padded to a fixed length: country codes |
| `DECIMAL` vs `FLOAT` | **`DECIMAL` for money**; `FLOAT` cannot store 0.1 exactly |
| `DATETIME` vs `DATETIME2` | `DATETIME2` is more precise, has a wider range, and is the recommendation |
| `INT` vs `BIGINT` | `INT` ends at about 2.1 billion: think ahead for event tables |
| `IDENTITY` vs `UNIQUEIDENTIFIER` | Random GUIDs as a clustered key cause fragmentation; use `NEWSEQUENTIALID()` if you need GUIDs |

### 2.7 Workshop — From Requirement to Schema

*"Design the tables for a hospital: patients, doctors, appointments, and which medicines were prescribed."* This is a common 15-minute exercise. Work in this order:

**Step 1 — Find the entities** (nouns): Patient, Doctor, Appointment, Medicine.

**Step 2 — Find the relationships and their cardinality**:

| Relationship | Cardinality | How it is stored |
|---|---|---|
| Patient – Appointment | 1 : N | Foreign key `patient_id` in `appointments` |
| Doctor – Appointment | 1 : N | Foreign key `doctor_id` in `appointments` |
| Appointment – Medicine | **M : N** | A **junction table** `prescriptions` |
| Patient – Insurance details | 1 : 1 | Foreign key that is also `UNIQUE` or the primary key |

```
patients 1 ──── N appointments N ──── 1 doctors
    │ 1               │ 1
    │                 │
    1                 N
insurance        prescriptions N ──── 1 medicines
```

**Step 3 — Write the DDL, with the business rules as constraints**:

```sql
CREATE TABLE patients (
    id    INT IDENTITY CONSTRAINT pk_patients PRIMARY KEY,
    mrn   VARCHAR(20)   NOT NULL CONSTRAINT uq_patients_mrn UNIQUE,       -- natural key, protected
    name  NVARCHAR(100) NOT NULL,
    dob   DATE          NOT NULL CONSTRAINT ck_patients_dob CHECK (dob <= GETDATE())
);

CREATE TABLE insurance (                                                  -- 1 : 1
    patient_id INT CONSTRAINT pk_insurance PRIMARY KEY
                   CONSTRAINT fk_insurance_patient REFERENCES patients(id),
    policy_no  VARCHAR(30) NOT NULL
);

CREATE TABLE appointments (
    id         INT IDENTITY CONSTRAINT pk_appointments PRIMARY KEY,
    patient_id INT          NOT NULL CONSTRAINT fk_appt_patient REFERENCES patients(id),
    doctor_id  INT          NOT NULL CONSTRAINT fk_appt_doctor  REFERENCES doctors(id),
    starts_at  DATETIME2(0) NOT NULL,
    ends_at    DATETIME2(0) NOT NULL,
    status     VARCHAR(12)  NOT NULL CONSTRAINT df_appt_status DEFAULT 'BOOKED',
    CONSTRAINT ck_appt_period CHECK (ends_at > starts_at),
    CONSTRAINT ck_appt_status CHECK (status IN ('BOOKED', 'DONE', 'CANCELLED')),
    CONSTRAINT uq_appt_doctor_slot UNIQUE (doctor_id, starts_at)          -- no double booking
);

CREATE TABLE prescriptions (                                              -- M : N junction
    appointment_id INT NOT NULL CONSTRAINT fk_presc_appt REFERENCES appointments(id),
    medicine_id    INT NOT NULL CONSTRAINT fk_presc_med  REFERENCES medicines(id),
    dose           VARCHAR(50) NOT NULL,                                  -- the relation has its own data
    CONSTRAINT pk_prescriptions PRIMARY KEY (appointment_id, medicine_id)
);

CREATE INDEX ix_appt_patient ON appointments(patient_id);                 -- foreign keys are not indexed for you
```

(`doctors` and `medicines` are plain master tables with an `id` and a `name`.)

**Step 4 — Say what you would ask**: May two medicines be repeated in one prescription? Do we keep the history when a doctor leaves (`active` flag instead of `DELETE`)? Can the price of a medicine change? If so, copy the price into the prescription row, because an old bill must not change.

> [!TIP]
> **From Your Project**: You already have a real model for this in Healthcare: `patients`, `assessments`, `documents`, and a join table for the M:N relation. Draw that one instead of a generic shop. When the interviewer asks "why did you not use `@ManyToMany`?", the answer is above: the junction table usually gets its own columns, so it becomes an entity.

---

## 3. DML, TCL and DCL

### 3.1 INSERT

```sql
INSERT INTO departments (name, location) VALUES ('Lab', 'Pune');              -- always name the columns
INSERT INTO departments (name) VALUES ('Radiology'), ('Pharmacy');            -- several rows

INSERT INTO employees_archive (id, name, salary)                              -- copy from a query
SELECT id, name, salary FROM employees WHERE hire_date < '2018-01-01';

SELECT * INTO employees_backup FROM employees;                                -- new table; keys and indexes are NOT copied

INSERT INTO departments (name) OUTPUT inserted.id VALUES ('ICU');             -- return the generated id
```

To get the last generated id in T-SQL use `OUTPUT inserted.id` or `SCOPE_IDENTITY()`. Avoid `@@IDENTITY`: it returns the last id from **any** table in your session, including one filled by a trigger.

### 3.2 UPDATE and DELETE Safely

```sql
UPDATE employees SET salary = salary * 1.10 WHERE dept_id = 1;

-- UPDATE with a join (T-SQL)
UPDATE e
SET e.salary = e.salary * 1.05
FROM employees e
JOIN departments d ON d.id = e.dept_id
WHERE d.location = 'Pune';

-- The portable form: works in every database
UPDATE employees SET salary = salary * 1.05
WHERE dept_id IN (SELECT id FROM departments WHERE location = 'Pune');
```

**The habit that saves careers**: write the `WHERE` as a `SELECT` first, check the row count, and run the change in a transaction.

```sql
BEGIN TRAN;
UPDATE employees SET salary = 0 WHERE dept_id = 3;
SELECT @@ROWCOUNT;            -- 2 expected; anything else → ROLLBACK
ROLLBACK;                     -- or COMMIT
```

An `UPDATE` or `DELETE` **without** `WHERE` changes every row, and no confirmation is asked.

**All assignments in an UPDATE see the old values**, so a swap needs no temporary variable:

```sql
UPDATE t SET a = b, b = a;    -- a real swap in SQL Server and Oracle; MySQL evaluates left to right!
```

### 3.3 Transactions

> A **transaction** is a group of statements that succeed or fail **together**.

```sql
BEGIN TRY
    BEGIN TRAN;
        UPDATE accounts SET balance = balance - 500 WHERE id = 1;
        UPDATE accounts SET balance = balance + 500 WHERE id = 2;
    COMMIT;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK;
    THROW;                     -- never swallow the error
END CATCH;
```

| Command | Effect |
|---|---|
| `COMMIT` | Make the changes permanent |
| `ROLLBACK` | Undo everything since `BEGIN TRAN` |
| `SAVE TRAN sp1` / `ROLLBACK TRAN sp1` | Undo only up to a savepoint (standard: `SAVEPOINT sp1`, `ROLLBACK TO sp1`) |
| `SET TRANSACTION ISOLATION LEVEL …` | How strictly parallel transactions are separated (Day 12) |

In Java, Spring's `@Transactional` sends exactly these commands. ACID, isolation levels and locks are Day 12.

### 3.4 GRANT, REVOKE, DENY

```sql
GRANT  SELECT, INSERT ON employees TO app_user;
REVOKE INSERT ON employees FROM app_user;          -- removes the permission
DENY   DELETE ON employees TO app_user;            -- SQL Server only: forbids, and wins over GRANT
```

The principle is **least privilege**: the application's login needs no right to drop tables. That limits the damage from an SQL injection, too.

---

## 4. SELECT and Filtering

### 4.1 Logical Order of Execution

You write `SELECT` first; the database evaluates it almost last. This one diagram explains half of all SQL questions.

```
Written:                          Evaluated logically:
SELECT   DISTINCT TOP             1. FROM / JOIN ... ON     collect the rows
FROM ... JOIN ... ON              2. WHERE                  filter rows
WHERE                             3. GROUP BY               form groups
GROUP BY                          4. HAVING                 filter groups
HAVING                            5. SELECT                 calculate columns, aliases, window functions
ORDER BY                          6. DISTINCT               remove duplicates
OFFSET/FETCH                      7. ORDER BY               sort
                                  8. TOP / OFFSET / FETCH   cut
```

| Question | Answer from the diagram |
|---|---|
| Why can `WHERE` not use a column alias? | The alias is created in step 5, after step 2 |
| Why can `ORDER BY` use it? | Step 7 comes after step 5 |
| Why can `WHERE` not use `SUM()`? | Groups do not exist until step 3. Use `HAVING` |
| Why can `WHERE` not use `ROW_NUMBER()`? | Window functions are calculated in step 5. Wrap the query (Day 12) |

```sql
SELECT name, salary * 12 AS yearly
FROM employees
WHERE salary * 12 > 1000000          -- WHERE yearly > 1000000 fails: "Invalid column name 'yearly'"
ORDER BY yearly DESC;                -- the alias is fine here
```
**Result**:

|  name  | yearly  |
|--------|---------|
| Asha   | 1440000 |
| Bilal  | 1080000 |
| Chitra | 1080000 |
| Farhan | 1020000 |

### 4.2 WHERE Operators

```sql
SELECT name, dept_id, salary, hire_date
FROM employees
WHERE dept_id IN (1, 3)
  AND salary BETWEEN 60000 AND 90000
  AND hire_date >= '2020-01-01'
ORDER BY name;
```
**Result**:

|  name  | dept_id | salary | hire_date  |
|--------|---------|--------|------------|
| Chitra | 1       | 90000  | 2021-01-10 |
| Farhan | 3       | 85000  | 2020-02-14 |
| Gita   | 3       | 60000  | 2023-11-05 |

- `BETWEEN` **includes both ends**
- `<>` is the standard for "not equal"; `!=` also works almost everywhere
- `AND` binds more tightly than `OR`. Use parentheses:

```sql
-- Intended: Pune OR Delhi departments, and only those named 'IT'
SELECT name FROM departments WHERE location = 'Pune' OR location = 'Delhi' AND name = 'IT';
```
**Result**:

| name  |
|-------|
| IT    |
| Legal |

This returned Legal as well, because it means `Pune OR (Delhi AND IT)`. Correct: `WHERE (location = 'Pune' OR location = 'Delhi') AND name = 'IT'`.

> [!CAUTION]
> **`BETWEEN` with date-times loses almost a whole day.** `BETWEEN '2024-03-01' AND '2024-03-31'` ends at 31 March **00:00:00**. Use a half-open range: `>= '2024-03-01' AND < '2024-04-01'`.

### 4.3 LIKE and Wildcards

| Pattern | Matches |
|---|---|
| `'A%'` | Starts with A |
| `'%a'` | Ends with a |
| `'%sh%'` | Contains "sh" |
| `'_e%'` | Second letter is e (`_` = exactly one character) |
| `'[AC]%'` | SQL Server only: starts with A or C |
| `'[^A]%'` | SQL Server only: does not start with A |
| `'50[%]'` or `'50!%' ESCAPE '!'` | A literal percent sign |

```sql
SELECT name FROM employees WHERE name LIKE '_e%' OR name LIKE '%sh%' ORDER BY name;
```
**Result**:

| name |
|------|
| Asha |
| Dev  |
| Esha |

`LIKE 'abc%'` can use an index; `LIKE '%abc'` cannot, because an index is sorted from the first letter on. Whether `'asha' = 'Asha'` depends on the **collation**: SQL Server and MySQL ignore case by default, Oracle and PostgreSQL do not.

### 4.4 NULL and Three-Valued Logic

> **NULL means "unknown"**, not zero and not an empty string. A comparison with something unknown gives **UNKNOWN**, and `WHERE` keeps only rows that are TRUE.

| Expression | Result |
|---|---|
| `NULL = NULL` | UNKNOWN |
| `NULL <> 5` | UNKNOWN |
| `5 + NULL`, `'a' + NULL` | NULL |
| `TRUE OR UNKNOWN` | TRUE |
| `FALSE AND UNKNOWN` | FALSE |
| `TRUE AND UNKNOWN` | UNKNOWN |
| `NOT UNKNOWN` | UNKNOWN |

```sql
SELECT
  (SELECT COUNT(*) FROM employees WHERE dept_id = 1)       AS in_it,
  (SELECT COUNT(*) FROM employees WHERE dept_id <> 1)      AS not_in_it,
  (SELECT COUNT(*) FROM employees WHERE dept_id = NULL)    AS eq_null,
  (SELECT COUNT(*) FROM employees WHERE dept_id IS NULL)   AS is_null,
  (SELECT COUNT(*) FROM employees)                         AS total;
```
**Result**:

| in_it | not_in_it | eq_null | is_null | total |
|-------|-----------|---------|---------|-------|
| 3     | 4         | 0       | 1       | 8     |

`3 + 4` is not 8. Hari disappears from **both** queries. If "not in IT" should include people without a department, say so: `WHERE dept_id <> 1 OR dept_id IS NULL`.

**Replacing NULL**:

| Function | Database |
|---|---|
| `COALESCE(a, b, c)` | Standard, everywhere: the first non-null value |
| `ISNULL(a, b)` | SQL Server; takes the **type of the first** argument |
| `IFNULL(a, b)` | MySQL |
| `NVL(a, b)` | Oracle |
| `NULLIF(a, b)` | NULL if equal: `total / NULLIF(count, 0)` avoids division by zero |

```sql
SELECT name, COALESCE(email, 'no email') AS email FROM employees WHERE id IN (2, 3);
```
**Result**:

|  name  |       email       |
|--------|-------------------|
| Bilal  | bilal@example.com |
| Chitra | no email          |

> [!NOTE]
> **Oracle treats the empty string `''` as NULL.** SQL Server and MySQL do not. If you move PL/SQL code to T-SQL, `WHERE name = ''` changes its meaning.

### 4.5 ORDER BY, DISTINCT and Paging

```sql
SELECT DISTINCT dept_id FROM employees ORDER BY dept_id;
```
**Result**:

| dept_id |
|---------|
| NULL    |
| 1       |
| 2       |
| 3       |

`DISTINCT` treats NULLs as equal to each other, and applies to the **whole row**: `SELECT DISTINCT dept_id, salary` removes only rows equal in both columns.

| | SQL Server | MySQL | Oracle 12c+ |
|---|---|---|---|
| First 3 rows | `SELECT TOP 3 …` | `LIMIT 3` | `FETCH FIRST 3 ROWS ONLY` |
| With ties | `TOP 3 WITH TIES` | — | `FETCH FIRST 3 ROWS WITH TIES` |
| Page 2 of size 3 | `OFFSET 3 ROWS FETCH NEXT 3 ROWS ONLY` | `LIMIT 3 OFFSET 3` | Same as SQL Server |
| NULLs when ascending | First | First | **Last** |

```sql
SELECT id, name, salary
FROM employees
ORDER BY salary DESC, id                         -- a unique last column makes paging stable
OFFSET 3 ROWS FETCH NEXT 3 ROWS ONLY;            -- page 2
```
**Result**:

| id |  name  | salary |
|----|--------|--------|
| 6  | Farhan | 85000  |
| 5  | Esha   | 75000  |
| 4  | Dev    | 70000  |

> [!IMPORTANT]
> **Without `ORDER BY`, the order of rows is not guaranteed**, even if it looks sorted today. And `TOP` without `ORDER BY` returns *any* rows.

**Keyset paging** for deep pages: `OFFSET 100000` still reads and throws away 100,000 rows. Remember the last row of the previous page instead:

```sql
SELECT TOP 3 id, name, salary
FROM employees
WHERE salary < 85000 OR (salary = 85000 AND id > 6)     -- the last row seen was (85000, id 6)
ORDER BY salary DESC, id;
```
**Result**:

| id | name | salary |
|----|------|--------|
| 5  | Esha | 75000  |
| 4  | Dev  | 70000  |
| 7  | Gita | 60000  |

---

## 5. Aggregates and Grouping

### 5.1 Aggregate Functions and NULL

```sql
SELECT COUNT(*)              AS all_rows,
       COUNT(email)          AS with_email,
       COUNT(DISTINCT dept_id) AS departments,
       SUM(salary)           AS total,
       MIN(hire_date)        AS first_hire,
       MAX(salary)           AS top_salary
FROM employees;
```
**Result**:

| all_rows | with_email | departments | total  | first_hire | top_salary |
|----------|------------|-------------|--------|------------|------------|
| 8        | 5          | 3           | 640000 | 2017-03-20 | 120000     |

| Expression | Counts |
|---|---|
| `COUNT(*)` | All rows |
| `COUNT(1)` | The same; **not** faster. A persistent myth |
| `COUNT(email)` | Rows where `email` is not NULL |
| `COUNT(DISTINCT dept_id)` | Different non-NULL values |

**All aggregates except `COUNT(*)` ignore NULL.** That changes averages: `AVG(bonus)` over 100, NULL and 200 is 150, not 100. If NULL means zero, write `AVG(COALESCE(bonus, 0))`.

**On an empty set** `COUNT` returns 0, while `SUM`, `AVG`, `MIN` and `MAX` return **NULL**:

```sql
SELECT COUNT(*) AS cnt, SUM(salary) AS total, COALESCE(SUM(salary), 0) AS safe_total
FROM employees WHERE dept_id = 4;
```
**Result**:

| cnt | total | safe_total |
|-----|-------|------------|
| 0   | NULL  | 0          |

In Java this NULL becomes a `NullPointerException` when a repository method returns a primitive `long`.

> [!CAUTION]
> In SQL Server, `AVG` of an **INT** column gives an INT: the average of 1 and 2 is `1`. Use `AVG(salary * 1.0)` or `CAST`. MySQL and Oracle return a decimal.

### 5.2 GROUP BY

```sql
SELECT dept_id, COUNT(*) AS people, SUM(salary) AS payroll, MAX(salary) AS top
FROM employees
GROUP BY dept_id
ORDER BY dept_id;
```
**Result**:

| dept_id | people | payroll |  top   |
|---------|--------|---------|--------|
| NULL    | 1      | 50000   | 50000  |
| 1       | 3      | 300000  | 120000 |
| 2       | 2      | 145000  | 75000  |
| 3       | 2      | 145000  | 85000  |

NULLs form **one group**.

**The golden rule**: every column in `SELECT` must be in `GROUP BY` or inside an aggregate function.

```sql
SELECT dept_id, name, MAX(salary) FROM employees GROUP BY dept_id;
-- SQL Server: Column 'employees.name' is invalid in the select list because it is not
-- contained in either an aggregate function or the GROUP BY clause.
```

Three people are in department 1, so which `name` should be shown? MySQL with `ONLY_FULL_GROUP_BY` switched off picks an arbitrary one: a wrong result with no error. To get the name of the best-paid person, see §9.

### 5.3 WHERE vs HAVING

```sql
SELECT d.name, COUNT(*) AS people, SUM(e.salary) AS payroll
FROM employees e
JOIN departments d ON d.id = e.dept_id
WHERE e.hire_date < '2023-01-01'       -- filters ROWS, before grouping
GROUP BY d.name
HAVING SUM(e.salary) > 100000          -- filters GROUPS, after grouping
ORDER BY payroll DESC;
```
**Result**:

| name | people | payroll |
|------|--------|---------|
| IT   | 3      | 300000  |
| HR   | 2      | 145000  |

| | `WHERE` | `HAVING` |
|---|---|---|
| Filters | Rows | Groups |
| Runs | Before `GROUP BY` | After it |
| Aggregates allowed | ❌ | ✅ |
| Can use an index | ✅ | Rarely |

If a condition can go in `WHERE`, put it there: fewer rows are grouped. `HAVING dept_id = 1` works but does the grouping for all departments first.

### 5.4 Conditional Aggregation

`CASE` inside an aggregate produces several counts in **one** pass over the table. This is the most useful reporting technique you will learn today.

```sql
SELECT d.name,
       COUNT(*)                                             AS total,
       SUM(CASE WHEN e.salary >= 80000 THEN 1 ELSE 0 END)   AS high_paid,
       COUNT(CASE WHEN e.email IS NULL THEN 1 END)          AS no_email,
       SUM(CASE WHEN e.hire_date >= '2021-01-01' THEN 1 ELSE 0 END) AS joined_since_2021
FROM employees e JOIN departments d ON d.id = e.dept_id
GROUP BY d.name
ORDER BY d.name;
```
**Result**:

|  name   | total | high_paid | no_email | joined_since_2021 |
|---------|-------|-----------|----------|-------------------|
| Finance | 2     | 1         | 1        | 1                 |
| HR      | 2     | 0         | 0        | 1                 |
| IT      | 3     | 3         | 1        | 1                 |

`COUNT(CASE … THEN 1 END)` works without `ELSE`: the missing branch gives NULL, and `COUNT` ignores it. With `ELSE 0` it would count **every** row, a classic slip.

> [!TIP]
> **From Your Project**: The Central Tower dashboard needed counts per warehouse for "in stock", "low" and "out of stock". Three separate queries read the table three times; one query with conditional aggregation reads it once. If this was one of the changes behind your "45 seconds to 2 seconds" result, name it next to the indexes of Day 12; claim only the changes you really made.

### 5.5 STRING_AGG, ROLLUP and Friends

```sql
SELECT d.name, STRING_AGG(e.name, ', ') WITHIN GROUP (ORDER BY e.name) AS team
FROM employees e JOIN departments d ON d.id = e.dept_id
GROUP BY d.name;
```
**Result**:

|  name   |        team         |
|---------|---------------------|
| Finance | Farhan, Gita        |
| HR      | Dev, Esha           |
| IT      | Asha, Bilal, Chitra |

| Database | Function |
|---|---|
| SQL Server 2017+ | `STRING_AGG(x, ',') WITHIN GROUP (ORDER BY x)` |
| SQL Server, older | `STUFF((SELECT … FOR XML PATH('')), 1, 1, '')` |
| MySQL | `GROUP_CONCAT(x ORDER BY x SEPARATOR ',')`, cut at 1,024 bytes by default |
| Oracle | `LISTAGG(x, ',') WITHIN GROUP (ORDER BY x)` |

**Subtotals** with `ROLLUP`:

```sql
SELECT COALESCE(d.location, 'ALL') AS location, COALESCE(d.name, 'subtotal') AS department, SUM(e.salary) AS payroll
FROM employees e JOIN departments d ON d.id = e.dept_id
GROUP BY ROLLUP (d.location, d.name);
```
**Result**:

| location | department | payroll |
|----------|------------|---------|
| Delhi    | Finance    | 145000  |
| Delhi    | subtotal   | 145000  |
| Mumbai   | HR         | 145000  |
| Mumbai   | subtotal   | 145000  |
| Pune     | IT         | 300000  |
| Pune     | subtotal   | 300000  |
| ALL      | subtotal   | 590000  |

`ROLLUP (a, b)` gives totals for (a, b), (a) and everything. `CUBE` adds every combination, and `GROUPING SETS` lets you list exactly the ones you want.

### 5.6 Questions About Whole Groups

Some requirements describe a **group**, not a row: "all of them", "none of them", "only", "at least two". They follow a small set of patterns:

| Requirement | `HAVING` condition |
|---|---|
| All members satisfy X | `COUNT(CASE WHEN X THEN 1 END) = COUNT(*)` |
| No member satisfies X | `COUNT(CASE WHEN X THEN 1 END) = 0` |
| At least one | `COUNT(CASE WHEN X THEN 1 END) >= 1` |
| Both A and B occur | `COUNT(DISTINCT CASE WHEN col IN ('A','B') THEN col END) = 2` |
| Only one distinct value | `MIN(col) = MAX(col)` |

```sql
-- Departments in which EVERYONE earns at least 70,000
SELECT d.name
FROM departments d JOIN employees e ON e.dept_id = d.id
GROUP BY d.id, d.name
HAVING COUNT(CASE WHEN e.salary >= 70000 THEN 1 END) = COUNT(*)
ORDER BY d.name;
```
**Result**:

| name |
|------|
| HR   |
| IT   |

```sql
-- The same thought, shorter: the lowest salary decides
SELECT d.name
FROM departments d JOIN employees e ON e.dept_id = d.id
GROUP BY d.id, d.name
HAVING MIN(e.salary) >= 70000
ORDER BY d.name;
```
**Result**:

| name |
|------|
| HR   |
| IT   |

A `WHERE salary >= 70000` would answer a **different** question ("departments with at least one such person"). Translating the sentence into the right pattern is what is being tested.

---

## 6. Joins

### 6.1 The Picture

> A **join** combines rows of two tables that satisfy a condition.

```
      INNER JOIN             LEFT JOIN              RIGHT JOIN           FULL OUTER JOIN
     ┌────┐┌────┐          ┌────┐┌────┐           ┌────┐┌────┐           ┌────┐┌────┐
     │  A ▓▓ B  │          │▓▓▓▓▓▓ B  │           │  A ▓▓▓▓▓▓│           │▓▓▓▓▓▓▓▓▓▓│
     └────┘└────┘          └────┘└────┘           └────┘└────┘           └────┘└────┘
     only matches          all of A +             all of B +             everything,
                           matches from B         matches from A         NULL where no match
```

Venn diagrams are good for remembering **which rows survive**, but they hide the most important fact: a join can produce **more** rows than either table. If one row on the left matches three on the right, you get three rows.

| Join | Employees × departments in our data | Rows |
|---|---|---|
| `INNER` | Employees with a department | 7 |
| `LEFT` | All employees; Hari with NULLs | 8 |
| `RIGHT` | All departments; Legal with NULLs | 8 |
| `FULL OUTER` | Both Hari and Legal | 9 |
| `CROSS` | Every combination, 8 × 4 | 32 |

If you can produce this table without running the queries, you understand joins.

### 6.2 INNER JOIN

```sql
SELECT e.name, d.name AS department
FROM employees e
INNER JOIN departments d ON d.id = e.dept_id      -- INNER is the default and may be omitted
ORDER BY d.name, e.name;
```
**Result**:

|  name  | department |
|--------|------------|
| Farhan | Finance    |
| Gita   | Finance    |
| Dev    | HR         |
| Esha   | HR         |
| Asha   | IT         |
| Bilal  | IT         |
| Chitra | IT         |

Hari is missing (NULL matches nothing) and so is Legal.

### 6.3 LEFT and RIGHT JOIN

```sql
SELECT e.name, d.name AS department
FROM employees e
LEFT JOIN departments d ON d.id = e.dept_id
WHERE e.id >= 6;
```
**Result**:

|  name  | department |
|--------|------------|
| Farhan | Finance    |
| Gita   | Finance    |
| Hari   | NULL       |

**Anti-join — "rows without a match"**: `LEFT JOIN` and then keep only the NULLs. Asked in nearly every SQL round.

```sql
-- Departments with no employees
SELECT d.name
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id
WHERE e.id IS NULL;                     -- test a column that can never be NULL in a real match: the key
```
**Result**:

| name  |
|-------|
| Legal |

`A RIGHT JOIN B` is the same as `B LEFT JOIN A`. Most teams use only `LEFT JOIN`, because "start with the main table and add to it" is easier to read.

**Counting with a LEFT JOIN** — a favourite trap:

```sql
SELECT d.name, COUNT(*) AS wrong, COUNT(e.id) AS correct
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id
GROUP BY d.name
ORDER BY d.name;
```
**Result**:

|  name   | wrong | correct |
|---------|-------|---------|
| Finance | 2     | 2       |
| HR      | 2     | 2       |
| IT      | 3     | 3       |
| Legal   | 1     | 0       |

Legal has zero employees, but the LEFT JOIN still produces one row (full of NULLs) and `COUNT(*)` counts it. Count a column of the **right** table.

### 6.4 FULL OUTER JOIN

```sql
SELECT e.name AS employee, d.name AS department
FROM employees e
FULL OUTER JOIN departments d ON d.id = e.dept_id
WHERE e.id IS NULL OR d.id IS NULL;     -- only the unmatched rows of both sides
```
**Result**:

| employee | department |
|----------|------------|
| Hari     | NULL       |
| NULL     | Legal      |

The typical use is **reconciliation**: compare two systems and list what is missing on either side. MySQL has no `FULL JOIN`; use `LEFT JOIN … UNION ALL … RIGHT JOIN … WHERE left.id IS NULL`.

### 6.5 SELF JOIN

A table joined to itself. The aliases are what make it possible: think of two copies.

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id
ORDER BY e.id;
```
**Result**:

| employee | manager |
|----------|---------|
| Asha     | NULL    |
| Bilal    | Asha    |
| Chitra   | Asha    |
| Dev      | Asha    |
| Esha     | Dev     |
| Farhan   | Asha    |
| Gita     | Farhan  |
| Hari     | Asha    |

`LEFT` keeps Asha, who has no manager.

**Pairs without duplicates** — employees with the same salary:

```sql
SELECT a.name AS first, b.name AS second, a.salary
FROM employees a
JOIN employees b ON b.salary = a.salary AND a.id < b.id;
```
**Result**:

| first | second | salary |
|-------|--------|--------|
| Bilal | Chitra | 90000  |

With `a.id <> b.id` you would get each pair twice; with no condition, everybody is also paired with themselves.

### 6.6 CROSS JOIN and NATURAL JOIN

`CROSS JOIN` returns every combination (the **Cartesian product**). It is useful for generating combinations that should exist:

```sql
-- Every department with every project: who has logged nothing?
SELECT d.name AS department, p.name AS project, COALESCE(SUM(a.hours), 0) AS hours
FROM departments d
CROSS JOIN projects p
LEFT JOIN employees e   ON e.dept_id = d.id
LEFT JOIN assignments a ON a.emp_id = e.id AND a.project_id = p.id
WHERE d.id <= 2
GROUP BY d.name, p.name
ORDER BY d.name, p.name;
```
**Result**:

| department |    project    | hours |
|------------|---------------|-------|
| HR         | Central Tower | 0     |
| HR         | Healthcare    | 0     |
| HR         | Timesheet     | 90    |
| IT         | Central Tower | 60    |
| IT         | Healthcare    | 240   |
| IT         | Timesheet     | 0     |

The old comma syntax `FROM a, b` without a condition is an **accidental** cross join. With `JOIN … ON` the parser forces you to write one.

`NATURAL JOIN` joins on **all columns with the same name**. Avoid it: here `employees` and `departments` share both `id` and `name`, so it would join on those and return nonsense. Adding a column later could silently change the result. SQL Server does not support it, which is no loss.

### 6.7 Joining More Than Two Tables

```sql
SELECT e.name, d.name AS department, p.name AS project, a.hours
FROM employees e
LEFT JOIN departments d ON d.id = e.dept_id
LEFT JOIN assignments a ON a.emp_id = e.id
LEFT JOIN projects p    ON p.id = a.project_id
WHERE e.id IN (2, 4, 8)
ORDER BY e.id, p.name;
```
**Result**:

| name  | department |    project    | hours |
|-------|------------|---------------|-------|
| Bilal | IT         | Central Tower | 60    |
| Bilal | IT         | Healthcare    | 120   |
| Dev   | HR         | NULL          | NULL  |
| Hari  | NULL       | NULL          | NULL  |

Bilal appears twice, because he works on two projects.

> [!CAUTION]
> **An INNER JOIN after a LEFT JOIN cancels it.** `… LEFT JOIN assignments a … JOIN projects p ON p.id = a.project_id` removes Dev and Hari again, because their `a.project_id` is NULL and matches nothing. Once you start with `LEFT`, stay with `LEFT` along that chain.

### 6.8 ON vs WHERE in an Outer Join

For an `INNER JOIN` it makes no difference where you put a condition. For a `LEFT JOIN` it changes the result completely.

```sql
-- Condition in ON: all departments stay; only high earners are attached
SELECT d.name, e.name AS high_earner
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id AND e.salary > 80000
ORDER BY d.name, e.name;
```
**Result**:

|  name   | high_earner |
|---------|-------------|
| Finance | Farhan      |
| HR      | NULL        |
| IT      | Asha        |
| IT      | Bilal       |
| IT      | Chitra      |
| Legal   | NULL        |

```sql
-- Condition in WHERE: the NULL rows fail the test, so it behaves like an INNER JOIN
SELECT d.name, e.name AS high_earner
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id
WHERE e.salary > 80000
ORDER BY d.name, e.name;
```
**Result**:

|  name   | high_earner |
|---------|-------------|
| Finance | Farhan      |
| IT      | Asha        |
| IT      | Bilal       |
| IT      | Chitra      |

```
ON     decides which rows of the right table MATCH      (left rows are never lost)
WHERE  decides which rows of the RESULT are kept        (NULL > 80000 is UNKNOWN → removed)
```

This is the most valuable join question. If you can explain it with a small example, the interviewer usually moves on.

### 6.9 The Row-Multiplication Trap

Join one parent to **two** independent child tables and the children multiply each other. (The sample rows use the standard `VALUES` form. In T-SQL write `FROM (VALUES ('Amit', 100), ('Amit', 200)) AS bills(patient, amount)`.)

```sql
WITH bills(patient, amount) AS (VALUES ('Amit', 100), ('Amit', 200)),
     visits(patient, doctor) AS (VALUES ('Amit', 'Rao'), ('Amit', 'Sen'), ('Amit', 'Iyer'))
SELECT b.patient, SUM(b.amount) AS wrong_total, COUNT(*) AS joined_rows
FROM bills b JOIN visits v ON v.patient = b.patient
GROUP BY b.patient;
```
**Result**:

| patient | wrong_total | joined_rows |
|---------|-------------|-------------|
| Amit    | 900         | 6           |

The real total is 300. Two bills × three visits gave six rows, so each bill was added three times.

**Fix**: aggregate each child **before** joining.

```sql
WITH bills(patient, amount) AS (VALUES ('Amit', 100), ('Amit', 200)),
     visits(patient, doctor) AS (VALUES ('Amit', 'Rao'), ('Amit', 'Sen'), ('Amit', 'Iyer')),
     b AS (SELECT patient, SUM(amount) AS total FROM bills GROUP BY patient),
     v AS (SELECT patient, COUNT(*) AS visit_count FROM visits GROUP BY patient)
SELECT b.patient, b.total, v.visit_count
FROM b JOIN v ON v.patient = b.patient;
```
**Result**:

| patient | total | visit_count |
|---------|-------|-------------|
| Amit    | 300   | 3           |

> [!CAUTION]
> **`SELECT DISTINCT` is not the fix.** It hides the duplicate rows but not the wrong sums, and `SUM(DISTINCT amount)` drops two bills that happen to have the same amount. When a query "needs" `DISTINCT`, ask first which join created the duplicates.

> [!TIP]
> **From Your Project**: This is a real risk in a stock report: one SKU joined to both inbound shipments and outbound orders doubles or triples the quantities. If you met it on the Central Tower, tell how you noticed it. If not, describe the method: compare the total with a trusted source, then count the rows before and after each join.

### 6.10 Non-Equi Joins

The condition does not need to be `=`.

```sql
WITH grades(grade, lo, hi) AS (VALUES ('A', 100000, 999999), ('B', 80000, 99999), ('C', 0, 79999))
SELECT e.name, e.salary, g.grade
FROM employees e
JOIN grades g ON e.salary BETWEEN g.lo AND g.hi
WHERE e.id <= 5
ORDER BY e.id;
```
**Result**:

|  name  | salary | grade |
|--------|--------|-------|
| Asha   | 120000 | A     |
| Bilal  | 90000  | B     |
| Chitra | 90000  | B     |
| Dev    | 70000  | C     |
| Esha   | 75000  | C     |

Typical uses are salary grades, tax brackets, price lists with valid-from dates, and overlapping bookings: `a.start < b.end AND b.start < a.end` (the same rule as Day 9, Problem 6).

### 6.11 How the Database Executes a Join

| Algorithm | How it works | The optimizer picks it when |
|---|---|---|
| **Nested loops** | For each row of the outer input, look up matches in the inner one | One input is small and the other has an index |
| **Hash match** | Build a hash table from the smaller input, probe with the larger | Large, unsorted inputs without a useful index |
| **Merge join** | Walk through two sorted inputs together | Both are already sorted on the join key |

You do not choose the algorithm; you influence it with indexes and up-to-date statistics. Nested loops over 10 million rows without an index on the join column is the usual cause of "the query was fast in test and takes a minute in production".

### 6.12 Debugging a Query That Returns Wrong Numbers

A method you can describe in the interview, and use at work:

```
1. Count the driving table alone                    SELECT COUNT(*) FROM employees                → 8
2. Add ONE join, count again                        … LEFT JOIN departments                       → 8   ✅ same
3. Add the next join, count again                   … LEFT JOIN assignments                       → 9   ⚠️ grew
4. Find the key that multiplies                     GROUP BY e.id HAVING COUNT(*) > 1             → Bilal
5. Decide: is that right (he has two projects) or must the child be aggregated first?
```

```sql
SELECT
  (SELECT COUNT(*) FROM employees)                                                         AS step1,
  (SELECT COUNT(*) FROM employees e LEFT JOIN departments d ON d.id = e.dept_id)           AS step2,
  (SELECT COUNT(*) FROM employees e LEFT JOIN departments d ON d.id = e.dept_id
                                    LEFT JOIN assignments a ON a.emp_id = e.id)            AS step3;
```
**Result**:

| step1 | step2 | step3 |
|-------|-------|-------|
| 8     | 8     | 9     |

| Symptom | Usual cause |
|---|---|
| Too **many** rows | A one-to-many join you did not expect, or an incomplete join condition on a composite key |
| Too **few** rows | An `INNER JOIN` that drops unmatched rows, or a `WHERE` on the right table of a `LEFT JOIN` |
| Totals too high | Aggregating after a multiplying join (§6.9) |
| Totals slightly too low | NULLs lost by `<>`, `NOT IN` or an inner join |
| Different order on each run | No unique column in `ORDER BY` |

### 6.13 Paper Exercise — Every Join on Two Tiny Tables

Interviewers like to hand you two small tables and ask for the result of each join. Cover the answers and write them down first.

```
Table a: (1, a1) (2, a2) (3, a3)          Table b: (2, b2) (2, b2x) (4, b4)
```

**INNER JOIN on id** — only id 2 matches, twice:

```sql
WITH a(id, val) AS (VALUES (1, 'a1'), (2, 'a2'), (3, 'a3')),
     b(id, val) AS (VALUES (2, 'b2'), (2, 'b2x'), (4, 'b4'))
SELECT a.id AS a_id, a.val AS a_val, b.id AS b_id, b.val AS b_val
FROM a INNER JOIN b ON b.id = a.id;
```
**Result**:

| a_id | a_val | b_id | b_val |
|------|-------|------|-------|
| 2    | a2    | 2    | b2    |
| 2    | a2    | 2    | b2x   |

**LEFT JOIN** — the two matches plus the unmatched rows 1 and 3:

```sql
WITH a(id, val) AS (VALUES (1, 'a1'), (2, 'a2'), (3, 'a3')),
     b(id, val) AS (VALUES (2, 'b2'), (2, 'b2x'), (4, 'b4'))
SELECT a.id AS a_id, a.val AS a_val, b.id AS b_id, b.val AS b_val
FROM a LEFT JOIN b ON b.id = a.id
ORDER BY a.id, b.val;
```
**Result**:

| a_id | a_val | b_id | b_val |
|------|-------|------|-------|
| 1    | a1    | NULL | NULL  |
| 2    | a2    | 2    | b2    |
| 2    | a2    | 2    | b2x   |
| 3    | a3    | NULL | NULL  |

**FULL OUTER JOIN** — also row 4 of b:

```sql
WITH a(id, val) AS (VALUES (1, 'a1'), (2, 'a2'), (3, 'a3')),
     b(id, val) AS (VALUES (2, 'b2'), (2, 'b2x'), (4, 'b4'))
SELECT a.id AS a_id, a.val AS a_val, b.id AS b_id, b.val AS b_val
FROM a FULL OUTER JOIN b ON b.id = a.id
ORDER BY COALESCE(a.id, b.id), b.val;
```
**Result**:

| a_id | a_val | b_id | b_val |
|------|-------|------|-------|
| 1    | a1    | NULL | NULL  |
| 2    | a2    | 2    | b2    |
| 2    | a2    | 2    | b2x   |
| 3    | a3    | NULL | NULL  |
| NULL | NULL  | 4    | b4    |

**The follow-up: `ON b.id > a.id`** — a join condition is any true/false expression:

```sql
WITH a(id, val) AS (VALUES (1, 'a1'), (2, 'a2'), (3, 'a3')),
     b(id, val) AS (VALUES (2, 'b2'), (2, 'b2x'), (4, 'b4'))
SELECT a.id AS a_id, b.val AS b_val
FROM a JOIN b ON b.id > a.id
ORDER BY a.id, b.val;
```
**Result**:

| a_id | b_val |
|------|-------|
| 1    | b2    |
| 1    | b2x   |
| 1    | b4    |
| 2    | b4    |
| 3    | b4    |

**How to solve it reliably on paper**: take the rows of the left table one at a time, run your finger down the right table, and write one output row for **every** match. For `LEFT`, write one row with NULLs if there was none. For `FULL`, finish by adding the right rows you never touched. Doing it mechanically is faster than being clever.

---

## 7. Subqueries

### 7.1 The Five Shapes

| Shape | Returns | Used with | Example |
|---|---|---|---|
| **Scalar** | One value | `=`, `>`, in `SELECT` | `(SELECT AVG(salary) FROM employees)` |
| **Column** | One column, many rows | `IN`, `ANY`, `ALL` | `(SELECT id FROM departments …)` |
| **Row** | One row, several columns | `(a, b) = (…)` — MySQL, Oracle; not SQL Server | |
| **Table** | Rows and columns | `FROM` (a derived table) | `FROM (SELECT …) x` |
| **Correlated** | Depends on the outer row | `EXISTS`, `WHERE`, `SELECT` | `WHERE e.salary > (SELECT … WHERE dept_id = e.dept_id)` |

```sql
-- Scalar: above the company average
SELECT name, salary FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees)
ORDER BY salary DESC, name;
```
**Result**:

|  name  | salary |
|--------|--------|
| Asha   | 120000 |
| Bilal  | 90000  |
| Chitra | 90000  |
| Farhan | 85000  |

A scalar subquery that returns more than one row fails at **runtime**: "Subquery returned more than 1 value". It may pass every test and break on production data.

**`ANY` and `ALL`**: `salary > ALL (subquery)` means greater than every value; `> ANY` means greater than at least one.

```sql
SELECT name, salary FROM employees
WHERE salary > ALL (SELECT salary FROM employees WHERE dept_id = 2);   -- more than everyone in HR
```
**Result**:

|  name  | salary |
|--------|--------|
| Asha   | 120000 |
| Bilal  | 90000  |
| Chitra | 90000  |
| Farhan | 85000  |

`> (SELECT MAX(salary) …)` is clearer. Beware of the difference on an empty set: `> ALL (empty)` is TRUE, while `> MAX of nothing` compares with NULL and returns no rows.

**A subquery in `HAVING`** — departments whose average is above the company average:

```sql
SELECT d.name, AVG(e.salary * 1.0) AS avg_salary
FROM employees e JOIN departments d ON d.id = e.dept_id
GROUP BY d.name
HAVING AVG(e.salary * 1.0) > (SELECT AVG(salary * 1.0) FROM employees);
```
**Result**:

| name | avg_salary |
|------|------------|
| IT   | 100000.0   |

### 7.2 Correlated Subqueries

It refers to the outer query, so logically it runs **once per outer row**.

```sql
-- Everyone who earns more than the average of their OWN department
SELECT e.name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (SELECT AVG(x.salary) FROM employees x WHERE x.dept_id = e.dept_id)
ORDER BY e.id;
```
**Result**:

|  name  | dept_id | salary |
|--------|---------|--------|
| Asha   | 1       | 120000 |
| Esha   | 2       | 75000  |
| Farhan | 3       | 85000  |

```
outer row: Asha  (dept 1, 120000) ─► AVG of dept 1 = 100000 ─► keep
outer row: Bilal (dept 1,  90000) ─► AVG of dept 1 = 100000 ─► drop
outer row: Hari  (dept NULL)      ─► AVG of nothing = NULL  ─► UNKNOWN → drop
```

The same with a join on a grouped derived table, where the averages are calculated once:

```sql
SELECT e.name, e.dept_id, e.salary, a.avg_salary
FROM employees e
JOIN (SELECT dept_id, AVG(salary * 1.0) AS avg_salary FROM employees GROUP BY dept_id) a
  ON a.dept_id = e.dept_id
WHERE e.salary > a.avg_salary
ORDER BY e.id;
```
**Result**:

|  name  | dept_id | salary | avg_salary |
|--------|---------|--------|------------|
| Asha   | 1       | 120000 | 100000.0   |
| Esha   | 2       | 75000  | 72500.0    |
| Farhan | 3       | 85000  | 72500.0    |

A modern optimizer often turns the first form into the second. A window function (Day 12) is a third way.

### 7.3 EXISTS vs IN vs JOIN

"Employees who are assigned to at least one project":

```sql
SELECT name FROM employees e
WHERE EXISTS (SELECT 1 FROM assignments a WHERE a.emp_id = e.id)
ORDER BY name;
```
**Result**:

|  name  |
|--------|
| Asha   |
| Bilal  |
| Chitra |
| Esha   |
| Farhan |

```sql
SELECT e.name FROM employees e JOIN assignments a ON a.emp_id = e.id ORDER BY e.name;   -- Bilal twice!
```
**Result**:

|  name  |
|--------|
| Asha   |
| Bilal  |
| Bilal  |
| Chitra |
| Esha   |
| Farhan |

| | `IN` | `EXISTS` | `JOIN` |
|---|---|---|---|
| Question it asks | Is the value in this list? | Is there at least one row? | Combine the rows |
| Duplicates in the result | No | No | **Yes**, if several rows match |
| Columns of the second table available | No | No | **Yes** |
| Stops at the first match | — | ✅ | ❌ |
| Several key columns | Awkward | ✅ Easy | ✅ |
| `NOT` version safe with NULL | ❌ **No** | ✅ Yes | ✅ (`LEFT JOIN … IS NULL`) |

**Performance**: for `IN` and `EXISTS`, SQL Server and Oracle normally produce the **same plan** (a semi-join). The old rule "`EXISTS` is always faster" is out of date. Choose by meaning, and check the plan if it is slow. Inside `EXISTS`, `SELECT 1` and `SELECT *` are identical, because the columns are never read.

### 7.4 The NOT IN NULL Trap

"Who is **not** a manager?"

```sql
SELECT name FROM employees
WHERE id NOT IN (SELECT manager_id FROM employees);
```
**Result**:

*(no rows)*

**No rows at all**, although five people manage nobody. Asha's `manager_id` is NULL, so the condition for Bilal becomes:

```
2 NOT IN (NULL, 1, 4, 6)
= NOT (2 = NULL OR 2 = 1 OR 2 = 4 OR 2 = 6)
= NOT (UNKNOWN OR FALSE OR FALSE OR FALSE)
= NOT UNKNOWN
= UNKNOWN            → the row is not returned
```

```sql
SELECT e.name FROM employees e
WHERE NOT EXISTS (SELECT 1 FROM employees x WHERE x.manager_id = e.id)
ORDER BY e.name;
```
**Result**:

|  name  |
|--------|
| Bilal  |
| Chitra |
| Esha   |
| Gita   |
| Hari   |

> [!IMPORTANT]
> **One NULL in the subquery makes `NOT IN` return nothing**, with no error. Use `NOT EXISTS` as a habit. If you do use `NOT IN`, add `WHERE manager_id IS NOT NULL` inside. (`IN` without `NOT` is safe.)

### 7.5 Derived Tables and APPLY

A **derived table** is a subquery in `FROM`. It must have an alias.

```sql
SELECT d.name, t.people
FROM (SELECT dept_id, COUNT(*) AS people FROM employees GROUP BY dept_id) t
JOIN departments d ON d.id = t.dept_id
WHERE t.people >= 2
ORDER BY t.people DESC, d.name;
```
**Result**:

|  name   | people |
|---------|--------|
| IT      | 3      |
| Finance | 2      |
| HR      | 2      |

A derived table cannot see the other tables of the `FROM`. **`CROSS APPLY`** (SQL Server, Oracle 12c+; `LATERAL` in MySQL 8 and PostgreSQL) removes that limit: it runs a subquery for each left row. The classic use is "top N per group":

```sql
SELECT d.name, t.name AS employee, t.salary
FROM departments d
CROSS APPLY (SELECT TOP 1 e.name, e.salary
             FROM employees e
             WHERE e.dept_id = d.id
             ORDER BY e.salary DESC, e.id) t;
```
**Result**:

|  name   | employee | salary |
|---------|----------|--------|
| IT      | Asha     | 120000 |
| HR      | Esha     | 75000  |
| Finance | Farhan   | 85000  |

`OUTER APPLY` keeps departments with no employees, like a `LEFT JOIN`.

### 7.6 One Question, Five Solutions

*"Which employees are not assigned to any project?"* Showing several solutions, and saying which one you prefer, is the best way to stand out in an SQL round.

```sql
-- 1) NOT EXISTS: my default. Clear, NULL-safe, stops at the first match
SELECT e.name FROM employees e
WHERE NOT EXISTS (SELECT 1 FROM assignments a WHERE a.emp_id = e.id)
ORDER BY e.name;
```
**Result**:

| name |
|------|
| Dev  |
| Gita |
| Hari |

```sql
-- 2) LEFT JOIN ... IS NULL
SELECT e.name FROM employees e
LEFT JOIN assignments a ON a.emp_id = e.id
WHERE a.emp_id IS NULL;

-- 3) NOT IN: safe here only because emp_id is part of the primary key and never NULL
SELECT name FROM employees WHERE id NOT IN (SELECT emp_id FROM assignments);

-- 4) EXCEPT: works on the ids, then join back for the name
SELECT e.name
FROM (SELECT id FROM employees EXCEPT SELECT emp_id FROM assignments) x
JOIN employees e ON e.id = x.id;

-- 5) GROUP BY ... HAVING: useful if you want the count as well
SELECT e.name
FROM employees e LEFT JOIN assignments a ON a.emp_id = e.id
GROUP BY e.id, e.name
HAVING COUNT(a.project_id) = 0;
```

All five return the same three people:

```sql
SELECT
 (SELECT COUNT(*) FROM employees e LEFT JOIN assignments a ON a.emp_id = e.id WHERE a.emp_id IS NULL)       AS v2,
 (SELECT COUNT(*) FROM employees WHERE id NOT IN (SELECT emp_id FROM assignments))                          AS v3,
 (SELECT COUNT(*) FROM (SELECT id FROM employees EXCEPT SELECT emp_id FROM assignments) x)                  AS v4,
 (SELECT COUNT(*) FROM (SELECT e.id FROM employees e LEFT JOIN assignments a ON a.emp_id = e.id
                        GROUP BY e.id HAVING COUNT(a.project_id) = 0) y)                                    AS v5;
```
**Result**:

| v2 | v3 | v4 | v5 |
|----|----|----|----|
| 3  | 3  | 3  | 3  |

| Version | Prefer it when |
|---|---|
| `NOT EXISTS` | Always a good choice |
| `LEFT JOIN … IS NULL` | You already have the join for another reason |
| `NOT IN` | A short constant list: `NOT IN ('A', 'B')` |
| `EXCEPT` | Comparing complete result sets |
| `HAVING COUNT = 0` | You also need "fewer than N" |

---

## 8. Set Operations

They combine the **rows** of two queries (a join combines columns).

| Operator | Returns | Duplicates |
|---|---|---|
| `UNION` | Rows of either | Removed |
| `UNION ALL` | Rows of both | **Kept**; faster, no comparison |
| `INTERSECT` | Rows in both | Removed |
| `EXCEPT` (Oracle: `MINUS`) | Rows in the first but not the second | Removed |

**Rules**: the same number of columns, compatible types, column names come from the **first** query, and only one `ORDER BY`, at the end.

```sql
SELECT location AS city FROM departments
UNION
SELECT 'Pune'
ORDER BY city;
```
**Result**:

|  city  |
|--------|
| Delhi  |
| Mumbai |
| Pune   |

```sql
SELECT id FROM employees            -- employees without any assignment
EXCEPT
SELECT emp_id FROM assignments;
```
**Result**:

| id |
|----|
| 4  |
| 7  |
| 8  |

> [!TIP]
> **Use `UNION ALL` unless you need duplicates removed.** `UNION` has to sort or hash the complete result. If the two parts cannot overlap (this year's archive and last year's), `UNION` only costs time.

`INTERSECT` and `EXCEPT` treat two NULLs as **equal**, unlike `=`. That makes `EXCEPT` a handy way to compare two tables row by row: `SELECT * FROM a EXCEPT SELECT * FROM b` must be empty, and so must the reverse.

---

## 9. Classic Interview Queries — Solved

**Query 1 — Second highest salary, three ways**

```sql
-- 1) Subquery: simple, and returns NULL if there is none
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```
**Result**:

| second_highest |
|----------------|
| 90000          |

```sql
-- 2) OFFSET: change the number for the Nth. DISTINCT is essential because of ties
SELECT DISTINCT salary FROM employees ORDER BY salary DESC OFFSET 1 ROWS FETCH NEXT 1 ROWS ONLY;
```
**Result**:

| salary |
|--------|
| 90000  |

```sql
-- 3) DENSE_RANK: also gives the people (window functions, Day 12)
SELECT name, salary
FROM (SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk FROM employees) t
WHERE rnk = 2;
```
**Result**:

|  name  | salary |
|--------|--------|
| Bilal  | 90000  |
| Chitra | 90000  |

Always ask first: *"If two people share the top salary, what is the second highest?"* That question alone earns points.

**Query 2 — Nth highest without window functions**

```sql
SELECT DISTINCT e.salary                             -- N = 3
FROM employees e
WHERE 3 - 1 = (SELECT COUNT(DISTINCT x.salary) FROM employees x WHERE x.salary > e.salary);
```
**Result**:

| salary |
|--------|
| 85000  |

Read it as: "a salary is the 3rd highest if exactly 2 different salaries are higher."

**Query 3 — Employees who earn more than their manager**

```sql
SELECT e.name AS employee, e.salary, m.name AS manager, m.salary AS manager_salary
FROM employees e
JOIN employees m ON m.id = e.manager_id
WHERE e.salary > m.salary;
```
**Result**:

| employee | salary | manager | manager_salary |
|----------|--------|---------|----------------|
| Esha     | 75000  | Dev     | 70000          |

**Query 4 — Highest paid employee in each department**

```sql
SELECT d.name AS department, e.name, e.salary
FROM employees e
JOIN departments d ON d.id = e.dept_id
WHERE e.salary = (SELECT MAX(x.salary) FROM employees x WHERE x.dept_id = e.dept_id)
ORDER BY d.name;
```
**Result**:

| department |  name  | salary |
|------------|--------|--------|
| Finance    | Farhan | 85000  |
| HR         | Esha   | 75000  |
| IT         | Asha   | 120000 |

If two people tie for the top, both appear. That is usually what is wanted.

**Query 5 — Departments with more than N employees, including the count**

```sql
SELECT d.name, COUNT(e.id) AS people
FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id
GROUP BY d.id, d.name
HAVING COUNT(e.id) > 2;
```
**Result**:

| name | people |
|------|--------|
| IT   | 3      |

For "departments with **no** employees" the same query works with `HAVING COUNT(e.id) = 0`.

**Query 6 — Employees who joined in the last 30 days**

```sql
SELECT name, hire_date FROM employees
WHERE hire_date >= DATEADD(DAY, -30, CAST(GETDATE() AS DATE));       -- SQL Server
-- MySQL:  hire_date >= CURDATE() - INTERVAL 30 DAY
-- Oracle: hire_date >= TRUNC(SYSDATE) - 30
```

With "today" fixed at 2024-03-01:

```sql
SELECT name, hire_date FROM employees WHERE hire_date >= DATEADD(DAY, -30, '2024-03-01');
```
**Result**:

| name | hire_date  |
|------|------------|
| Hari | 2024-02-20 |

Keep the function on the **constant** side. `WHERE DATEDIFF(DAY, hire_date, GETDATE()) <= 30` gives the same rows but cannot use an index on `hire_date`.

**Query 7 — Find duplicates**

```sql
SELECT salary, COUNT(*) AS times
FROM employees
GROUP BY salary
HAVING COUNT(*) > 1;
```
**Result**:

| salary | times |
|--------|-------|
| 90000  | 2     |

**Query 8 — Delete duplicates, keep the lowest id**

```sql
WITH d AS (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM contacts
)
DELETE FROM d WHERE rn > 1;                 -- SQL Server allows deleting through the CTE

-- Works everywhere except MySQL, which needs the subquery wrapped once more:
DELETE FROM contacts
WHERE id NOT IN (SELECT MIN(id) FROM contacts GROUP BY email);
```

`MIN(id)` can never be NULL here, so this `NOT IN` is safe. Afterwards add a `UNIQUE` constraint so that the duplicates cannot come back; interviewers wait for that sentence.

**Query 9 — Employees on all projects of a given person ("relational division")**

```sql
-- Employees who work on EVERY project that Asha works on
SELECT e.name
FROM employees e
JOIN assignments a ON a.emp_id = e.id
WHERE a.project_id IN (SELECT project_id FROM assignments WHERE emp_id = 1) AND e.id <> 1
GROUP BY e.id, e.name
HAVING COUNT(DISTINCT a.project_id) = (SELECT COUNT(*) FROM assignments WHERE emp_id = 1);
```
**Result**:

|  name  |
|--------|
| Bilal  |
| Chitra |

The pattern: filter to the wanted set, then check that each group has **all** of it.

**Query 10 — Department payroll as a percentage of the total**

```sql
SELECT d.name, SUM(e.salary) AS payroll,
       ROUND(100.0 * SUM(e.salary) / (SELECT SUM(salary) FROM employees), 1) AS pct
FROM departments d JOIN employees e ON e.dept_id = d.id
GROUP BY d.name
ORDER BY pct DESC, d.name;
```
**Result**:

|  name   | payroll | pct  |
|---------|---------|------|
| IT      | 300000  | 46.9 |
| Finance | 145000  | 22.7 |
| HR      | 145000  | 22.7 |

`100.0` and not `100`: with integers the division would cut off the decimals. The sum is not 100 %, because Hari's salary is in the total but in no department. Point that out yourself.

**Query 11 — Hierarchy, two levels up**

```sql
SELECT e.name, m.name AS manager, g.name AS managers_manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id
LEFT JOIN employees g ON g.id = m.manager_id
WHERE e.id IN (1, 4, 5, 7)
ORDER BY e.id;
```
**Result**:

| name | manager | managers_manager |
|------|---------|------------------|
| Asha | NULL    | NULL             |
| Dev  | Asha    | NULL             |
| Esha | Dev     | Asha             |
| Gita | Farhan  | Asha             |

For any number of levels you need a recursive CTE (Day 12).

**Query 12 — Hires per year, including the number without email**

```sql
SELECT YEAR(hire_date) AS yr, COUNT(*) AS hires, COUNT(*) - COUNT(email) AS without_email
FROM employees
GROUP BY YEAR(hire_date)
ORDER BY yr;
```
**Result**:

|  yr  | hires | without_email |
|------|-------|---------------|
| 2017 | 1     | 0             |
| 2018 | 1     | 0             |
| 2019 | 1     | 0             |
| 2020 | 1     | 1             |
| 2021 | 1     | 1             |
| 2022 | 1     | 0             |
| 2023 | 1     | 0             |
| 2024 | 1     | 1             |

**Query 13 — Swap two values in one statement**

```sql
UPDATE seats SET status = CASE status WHEN 'free' THEN 'taken' WHEN 'taken' THEN 'free' ELSE status END;
```

**Query 14 — People with the most hours, using only today's tools**

```sql
SELECT e.name, SUM(a.hours) AS hours
FROM employees e JOIN assignments a ON a.emp_id = e.id
GROUP BY e.id, e.name
HAVING SUM(a.hours) = (SELECT MAX(h) FROM (SELECT SUM(hours) AS h FROM assignments GROUP BY emp_id) t);
```
**Result**:

| name  | hours |
|-------|-------|
| Bilal | 180   |

An aggregate of an aggregate, `MAX(SUM(hours))`, is not allowed in SQL Server, so the inner sums go in a derived table.

### 9.1 Workshop — Hospital Reports

Two more tables, close to your main project. Each task states the requirement the way a business user would.

```sql
SELECT * FROM patients;
```
**Result**:

| id | name  |  city  |    dob     |
|----|-------|--------|------------|
| 1  | Amit  | Pune   | 1990-03-15 |
| 2  | Bina  | Delhi  | 1985-07-01 |
| 3  | Carl  | Pune   | 1950-11-20 |
| 4  | Divya | Mumbai | 2001-01-05 |
| 5  | Emil  | Delhi  | 1978-09-09 |

```sql
SELECT * FROM visits;
```
**Result**:

| id  | patient_id | ward |  admitted  | discharged | bill  |
|-----|------------|------|------------|------------|-------|
| 101 | 1          | ICU  | 2024-01-05 | 2024-01-12 | 70000 |
| 102 | 1          | OPD  | 2024-02-10 | 2024-02-10 | 1500  |
| 103 | 2          | ER   | 2024-01-20 | 2024-01-22 | 18000 |
| 104 | 3          | ICU  | 2024-02-01 | NULL       | NULL  |
| 105 | 3          | OPD  | 2023-12-15 | 2023-12-15 | 1200  |
| 106 | 4          | OPD  | 2024-02-28 | 2024-02-28 | 900   |
| 107 | 1          | ER   | 2024-02-15 | 2024-02-17 | 15000 |
| 108 | 2          | OPD  | 2024-03-05 | 2024-03-05 | 1100  |

Carl's ICU stay is still open: no discharge date and no bill. Emil has never been admitted.

**Report 1 — "Show me every patient with the number of visits and the total bill, including those who never came."**

```sql
SELECT p.name, COUNT(v.id) AS visits, COALESCE(SUM(v.bill), 0) AS total_bill
FROM patients p
LEFT JOIN visits v ON v.patient_id = p.id
GROUP BY p.id, p.name
ORDER BY total_bill DESC, p.name;
```
**Result**:

| name  | visits | total_bill |
|-------|--------|------------|
| Amit  | 3      | 86500      |
| Bina  | 2      | 19100      |
| Carl  | 2      | 1200       |
| Divya | 1      | 900        |
| Emil  | 0      | 0          |

"Including those who never came" means `LEFT JOIN`, `COUNT(v.id)` and `COALESCE`. One sentence, three decisions.

**Report 2 — "Who is in the hospital right now?"**

```sql
SELECT p.name, v.ward, v.admitted
FROM visits v JOIN patients p ON p.id = v.patient_id
WHERE v.discharged IS NULL;
```
**Result**:

| name | ward |  admitted  |
|------|------|------------|
| Carl | ICU  | 2024-02-01 |

**Report 3 — "Average length of stay per ward."**

```sql
SELECT ward, COUNT(*) AS finished_stays,
       AVG(DATEDIFF(DAY, admitted, discharged) * 1.0) AS avg_days
FROM visits
WHERE discharged IS NOT NULL
GROUP BY ward
ORDER BY avg_days DESC;
```
**Result**:

| ward | finished_stays | avg_days |
|------|----------------|----------|
| ICU  | 1              | 7.0      |
| ER   | 2              | 2.0      |
| OPD  | 4              | 0.0      |

Ask how open stays should count. Excluding them makes the ICU look better than it is, because the longest stays are the ones still running.

**Report 4 — "Patients seen in both the ICU and the OPD."**

```sql
SELECT p.name
FROM patients p JOIN visits v ON v.patient_id = p.id
WHERE v.ward IN ('ICU', 'OPD')
GROUP BY p.id, p.name
HAVING COUNT(DISTINCT v.ward) = 2
ORDER BY p.name;
```
**Result**:

| name |
|------|
| Amit |
| Carl |

`WHERE ward = 'ICU' AND ward = 'OPD'` returns nothing: one row cannot have two wards. "Both" questions need grouping, two `EXISTS`, or `INTERSECT`.

**Report 5 — "Each patient's latest visit."**

```sql
SELECT p.name, v.ward, v.admitted
FROM patients p
JOIN visits v ON v.patient_id = p.id
WHERE v.admitted = (SELECT MAX(x.admitted) FROM visits x WHERE x.patient_id = p.id)
ORDER BY p.name;
```
**Result**:

| name  | ward |  admitted  |
|-------|------|------------|
| Amit  | ER   | 2024-02-15 |
| Bina  | OPD  | 2024-03-05 |
| Carl  | ICU  | 2024-02-01 |
| Divya | OPD  | 2024-02-28 |

**Report 6 — "Patients who came back within 30 days of a discharge" (readmission rate, a real hospital metric).**

```sql
SELECT DISTINCT p.name, a.discharged, b.admitted AS readmitted, b.ward
FROM visits a
JOIN visits b   ON b.patient_id = a.patient_id
               AND b.id <> a.id
               AND b.admitted >= a.discharged
               AND b.admitted <= DATEADD(DAY, 30, a.discharged)
JOIN patients p ON p.id = a.patient_id
ORDER BY p.name, a.discharged, b.admitted;
```
**Result**:

| name | discharged | readmitted | ward |
|------|------------|------------|------|
| Amit | 2024-01-12 | 2024-02-10 | OPD  |
| Amit | 2024-02-10 | 2024-02-15 | ER   |

A self join with a range condition. The open stay drops out by itself: comparing with a NULL discharge date is UNKNOWN.

**Report 7 — "Occupancy on 10 January: who was in a bed that day?"**

```sql
SELECT p.name, v.ward
FROM visits v JOIN patients p ON p.id = v.patient_id
WHERE v.admitted <= '2024-01-10'
  AND (v.discharged > '2024-01-10' OR v.discharged IS NULL);
```
**Result**:

| name | ward |
|------|------|
| Amit | ICU  |

Forgetting `OR discharged IS NULL` is the classic bug here: it removes exactly the patients who are still in the hospital.

**Report 8 — "Visits per month and ward, as a grid."**

```sql
SELECT FORMAT(admitted, 'yyyy-MM') AS month,
       SUM(CASE WHEN ward = 'ICU' THEN 1 ELSE 0 END) AS icu,
       SUM(CASE WHEN ward = 'ER'  THEN 1 ELSE 0 END) AS er,
       SUM(CASE WHEN ward = 'OPD' THEN 1 ELSE 0 END) AS opd
FROM visits
GROUP BY FORMAT(admitted, 'yyyy-MM')
ORDER BY month;
```
**Result**:

|  month  | icu | er | opd |
|---------|-----|----|-----|
| 2023-12 | 0   | 0  | 1   |
| 2024-01 | 1   | 1  | 0   |
| 2024-02 | 1   | 1  | 2   |
| 2024-03 | 0   | 0  | 1   |

`FORMAT` is convenient but slow on large tables; `YEAR(admitted), MONTH(admitted)` is much faster. A month without any visit is missing from the grid. If it must appear with zeros, join from a calendar table.

### 9.2 The Same Task in Three Databases

| Task | SQL Server | MySQL | Oracle |
|---|---|---|---|
| Today | `CAST(GETDATE() AS DATE)` | `CURDATE()` | `TRUNC(SYSDATE)` |
| Add 7 days | `DATEADD(DAY, 7, d)` | `d + INTERVAL 7 DAY` | `d + 7` |
| Days between | `DATEDIFF(DAY, a, b)` | `DATEDIFF(b, a)` ⚠️ | `b - a` |
| Concatenate | `CONCAT(a, b)` or `a + b` | `CONCAT(a, b)` | `a \|\| b` |
| Length | `LEN(s)` (ignores trailing spaces) | `CHAR_LENGTH(s)` | `LENGTH(s)` |
| Part of a string | `SUBSTRING(s, 1, 3)` | `SUBSTRING(s, 1, 3)` | `SUBSTR(s, 1, 3)` |
| Replace NULL | `ISNULL(a, b)` | `IFNULL(a, b)` | `NVL(a, b)` |
| First rows | `TOP 5` | `LIMIT 5` | `FETCH FIRST 5 ROWS ONLY` |
| Auto number | `IDENTITY` | `AUTO_INCREMENT` | `IDENTITY` or a sequence |
| Set difference | `EXCEPT` | `EXCEPT` (8.0.31+) | `MINUS` |
| Query without a table | `SELECT 1` | `SELECT 1` | `SELECT 1 FROM dual` (needed before 23ai) |

The argument order of `DATEDIFF` is **reversed** between SQL Server and MySQL. Code moved without care returns negative numbers.

### 9.3 Workshop — Timesheets and Stock

The sample rows are written inside each query with `WITH`, so that you can run it directly. (T-SQL form: `WITH punches AS (SELECT * FROM (VALUES ('Asha', 10, 38), …) AS v(emp, wk, hours))`.)

**Task 1 — Hours per employee and week, with a flag for overtime (more than 40)**

```sql
WITH punches(emp, wk, hours) AS (VALUES
    ('Asha', 10, 38), ('Asha', 11, 45), ('Dev', 10, 40), ('Dev', 11, 20), ('Dev', 11, 25))
SELECT emp, wk, SUM(hours) AS total,
       CASE WHEN SUM(hours) > 40 THEN SUM(hours) - 40 ELSE 0 END AS overtime
FROM punches
GROUP BY emp, wk
ORDER BY emp, wk;
```
**Result**:

| emp  | wk | total | overtime |
|------|----|-------|----------|
| Asha | 10 | 38    | 0        |
| Asha | 11 | 45    | 5        |
| Dev  | 10 | 40    | 0        |
| Dev  | 11 | 45    | 5        |

Dev's week 11 has two rows. Testing `hours > 40` in `WHERE` would look at each row alone and find no overtime.

**Task 2 — Who did not submit a timesheet for week 11?**

```sql
WITH staff(emp) AS (VALUES ('Asha'), ('Dev'), ('Esha')),
     sheets(emp, wk) AS (VALUES ('Asha', 10), ('Asha', 11), ('Dev', 11), ('Esha', 10))
SELECT s.emp
FROM staff s
LEFT JOIN sheets t ON t.emp = s.emp AND t.wk = 11
WHERE t.emp IS NULL;
```
**Result**:

| emp  |
|------|
| Esha |

The week belongs in `ON`. In `WHERE t.wk = 11 AND t.emp IS NULL` the two conditions can never both be true, so the result would always be empty.

**Task 3 — Current stock from a movement log**

```sql
WITH moves(sku, kind, qty) AS (VALUES
    ('A1', 'IN', 100), ('A1', 'OUT', 30), ('B2', 'IN', 20), ('B2', 'OUT', 25), ('A1', 'IN', 10), ('C3', 'IN', 5))
SELECT sku,
       SUM(CASE kind WHEN 'IN' THEN qty ELSE -qty END) AS on_hand,
       CASE WHEN SUM(CASE kind WHEN 'IN' THEN qty ELSE -qty END) < 0 THEN 'CHECK DATA'
            WHEN SUM(CASE kind WHEN 'IN' THEN qty ELSE -qty END) < 10 THEN 'LOW'
            ELSE 'OK' END AS status
FROM moves
GROUP BY sku
ORDER BY sku;
```
**Result**:

| sku | on_hand |   status   |
|-----|---------|------------|
| A1  | 80      | OK         |
| B2  | -5      | CHECK DATA |
| C3  | 5       | LOW        |

Negative stock is physically impossible, so it means that data is missing. Reporting it as a data problem instead of showing "-5" is the kind of detail a client remembers.

**Task 4 — Which warehouses do NOT hold every product?**

```sql
WITH products(sku) AS (VALUES ('A1'), ('B2')),
     stock(wh, sku) AS (VALUES ('Pune', 'A1'), ('Pune', 'B2'), ('Delhi', 'A1'), ('Mumbai', 'B2'))
SELECT w.wh, p.sku AS missing
FROM (SELECT DISTINCT wh FROM stock) w
CROSS JOIN products p
WHERE NOT EXISTS (SELECT 1 FROM stock s WHERE s.wh = w.wh AND s.sku = p.sku)
ORDER BY w.wh;
```
**Result**:

|   wh   | missing |
|--------|---------|
| Delhi  | B2      |
| Mumbai | A1      |

The pattern is "generate everything that **should** exist, then subtract what does". It works for missing timesheets, missing invoices and missing daily readings.

**Task 5 — Price valid on a given date**

```sql
WITH prices(sku, valid_from, price) AS (VALUES
    ('A1', '2024-01-01', 100), ('A1', '2024-02-01', 110), ('A1', '2024-06-01', 130), ('B2', '2024-03-01', 50))
SELECT p.sku, p.price
FROM prices p
WHERE p.valid_from = (SELECT MAX(x.valid_from) FROM prices x
                      WHERE x.sku = p.sku AND x.valid_from <= '2024-03-15')
ORDER BY p.sku;
```
**Result**:

| sku | price |
|-----|-------|
| A1  | 110   |
| B2  | 50    |

"The latest one that is not in the future" appears in exchange rates, tax rates and contract versions.

**Task 6 — Reconcile two systems**

```sql
WITH erp(sku, qty) AS (VALUES ('A1', 80), ('B2', 15), ('C3', 5)),
     wms(sku, qty) AS (VALUES ('A1', 80), ('B2', 12), ('D4', 7))
SELECT COALESCE(e.sku, w.sku) AS sku, e.qty AS erp_qty, w.qty AS wms_qty,
       CASE WHEN e.sku IS NULL THEN 'missing in ERP'
            WHEN w.sku IS NULL THEN 'missing in WMS'
            ELSE 'quantity differs' END AS problem
FROM erp e
FULL OUTER JOIN wms w ON w.sku = e.sku
WHERE e.sku IS NULL OR w.sku IS NULL OR e.qty <> w.qty
ORDER BY sku;
```
**Result**:

| sku | erp_qty | wms_qty |     problem      |
|-----|---------|---------|------------------|
| B2  | 15      | 12      | quantity differs |
| C3  | 5       | NULL    | missing in WMS   |
| D4  | NULL    | 7       | missing in ERP   |

**Task 7 — Comparing two tables completely with `EXCEPT`**

```sql
WITH old_rows(id, name, ward) AS (VALUES (1, 'Amit', 'ICU'), (2, 'Bina', NULL), (3, 'Carl', 'ER')),
     new_rows(id, name, ward) AS (VALUES (1, 'Amit', 'OPD'), (2, 'Bina', NULL), (4, 'Divya', 'ER'))
SELECT 'only in old' AS side, x.* FROM (SELECT * FROM old_rows EXCEPT SELECT * FROM new_rows) x
UNION ALL
SELECT 'only in new', y.* FROM (SELECT * FROM new_rows EXCEPT SELECT * FROM old_rows) y
ORDER BY id, side DESC;
```
**Result**:

|    side     | id | name  | ward |
|-------------|----|-------|------|
| only in old | 1  | Amit  | ICU  |
| only in new | 1  | Amit  | OPD  |
| only in old | 3  | Carl  | ER   |
| only in new | 4  | Divya | ER   |

Amit appears on both sides, because his ward changed. Bina does not appear although her ward is NULL in both: `EXCEPT` treats NULLs as equal. This is the quickest check after a data migration.

> [!TIP]
> **From Your Project**: Task 6 is what a central tower exists for: several systems report on the same goods, and somebody must find the differences. If you worked on such a comparison, describe it with this query. If you did not, it is still the best answer to "how would you check that two systems agree?"

---

## 10. SQL From Java

### 10.1 Statement vs PreparedStatement

```java
// ❌ SQL injection: name = "x' OR '1'='1" returns every patient
String sql = "SELECT * FROM patients WHERE name = '" + name + "'";
statement.executeQuery(sql);

// ✅ The value is sent separately and can never become SQL
String sql = "SELECT id, name, ward FROM patients WHERE name = ? AND ward = ?";
try (Connection con = dataSource.getConnection();
     PreparedStatement ps = con.prepareStatement(sql)) {
    ps.setString(1, name);                       // indexes start at 1
    ps.setString(2, ward);
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            result.add(new Patient(rs.getInt("id"), rs.getString("name"), rs.getString("ward")));
        }
    }
}
```

| | `Statement` | `PreparedStatement` | `CallableStatement` |
|---|---|---|---|
| Parameters | String concatenation | `?` | `?`, with `OUT` parameters |
| SQL injection | ❌ Open to it | ✅ Safe | ✅ Safe |
| Execution plan reused | Rarely | ✅ | ✅ |
| Batch | ✅ | ✅ Best | ✅ |
| Use | DDL scripts | **Default** | Stored procedures |

> [!CAUTION]
> **`?` can replace values only, not table or column names.** For a sort column that the user can choose, check it against a fixed allow-list: `if (!Set.of("name", "salary").contains(sort)) throw …`.

### 10.2 Reading NULL

```java
int dept = rs.getInt("dept_id");         // SQL NULL becomes 0!
if (rs.wasNull()) { ... }                // the old way to find out

Integer dept = rs.getObject("dept_id", Integer.class);   // null stays null
```

### 10.3 Batches

```java
con.setAutoCommit(false);
try (PreparedStatement ps = con.prepareStatement("INSERT INTO stock (sku, qty) VALUES (?, ?)")) {
    int n = 0;
    for (Stock s : stocks) {
        ps.setString(1, s.sku());
        ps.setInt(2, s.qty());
        ps.addBatch();
        if (++n % 500 == 0) ps.executeBatch();
    }
    ps.executeBatch();                   // the rest
    con.commit();
} catch (SQLException e) {
    con.rollback();
    throw e;
}
```

One network round trip per 500 rows instead of one per row.

### 10.4 The Same Query in JPA

| SQL | Spring Data / JPQL |
|---|---|
| `WHERE dept_id = 1 AND salary > 5` | `findByDepartmentIdAndSalaryGreaterThan(1, 5)` |
| `JOIN departments d ON …` | `SELECT e FROM Employee e JOIN e.department d` (through the relation) |
| `LEFT JOIN` and load it | `LEFT JOIN FETCH e.department`: avoids N+1 (Day 15) |
| `OFFSET … FETCH` | `PageRequest.of(1, 20, Sort.by("name"))` |
| Window functions, `CROSS APPLY` | `@Query(value = "…", nativeQuery = true)` |

> [!TIP]
> **From Your Project**: You used all three levels. Healthcare: Spring Data JPA for normal work and native queries for reports. Central Tower: stored procedures called through `CallableStatement` or `@Procedure`. Timesheet: PL/SQL packages. Being able to say *why* each was chosen (portability, control, moving logic close to the data) is worth more than knowing any one of them.

### 10.5 Database Errors as Java Exceptions

| SQL Server error | Meaning | Spring exception | Sensible reaction |
|---|---|---|---|
| 2627 / 2601 | Duplicate key | `DuplicateKeyException` / `DataIntegrityViolationException` | HTTP 409 |
| 547 | Foreign key or `CHECK` violated | `DataIntegrityViolationException` | HTTP 409 or 400 |
| 515 | NULL in a `NOT NULL` column | `DataIntegrityViolationException` | 400: validate earlier |
| 1205 | Chosen as a **deadlock** victim | `CannotAcquireLockException` / `DeadlockLoserDataAccessException` | **Retry** the transaction |
| -2 / timeout | The query took too long | `QueryTimeoutException` | Find out why (Day 12) |
| 208 | Unknown table | `BadSqlGrammarException` | A bug, or a migration that did not run |

Spring translates the vendor-specific `SQLException` codes into one hierarchy of unchecked exceptions, so that your service code does not depend on the database product.

**Check first or catch the exception?** `if (!existsByEmail(e)) save(user)` looks tidy, but two requests can both pass the check and both insert. The unique constraint is the only real protection; catch the exception it raises. The check beforehand is only for a friendlier message.

---

## 11. Common Mistakes & Anti-Patterns

### Mistake 1: Comparing With NULL Using `=`

```sql
-- ❌ BAD — always UNKNOWN: returns no rows
SELECT * FROM employees WHERE dept_id = NULL;

-- ✅ CORRECT
SELECT * FROM employees WHERE dept_id IS NULL;
```

### Mistake 2: `NOT IN` With a Nullable Subquery

```sql
-- ❌ BAD — one NULL manager_id and the result is empty
SELECT name FROM employees WHERE id NOT IN (SELECT manager_id FROM employees);

-- ✅ CORRECT
SELECT e.name FROM employees e
WHERE NOT EXISTS (SELECT 1 FROM employees x WHERE x.manager_id = e.id);
```

### Mistake 3: Filtering the Right Table of a LEFT JOIN in WHERE

```sql
-- ❌ BAD — silently becomes an INNER JOIN
SELECT d.name, e.name FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id
WHERE e.salary > 80000;

-- ✅ CORRECT — the condition belongs to the match
SELECT d.name, e.name FROM departments d
LEFT JOIN employees e ON e.dept_id = d.id AND e.salary > 80000;
```

### Mistake 4: `COUNT(*)` After a LEFT JOIN

```sql
-- ❌ BAD — an empty department counts as 1
SELECT d.name, COUNT(*) FROM departments d LEFT JOIN employees e ON e.dept_id = d.id GROUP BY d.name;

-- ✅ CORRECT
SELECT d.name, COUNT(e.id) FROM departments d LEFT JOIN employees e ON e.dept_id = d.id GROUP BY d.name;
```

### Mistake 5: Hiding a Bad Join With DISTINCT

```sql
-- ❌ BAD — duplicates are hidden, the sums stay wrong, and the query is slower
SELECT DISTINCT p.name, SUM(b.amount) OVER (PARTITION BY p.id)
FROM patients p JOIN bills b ON b.patient_id = p.id JOIN visits v ON v.patient_id = p.id;

-- ✅ CORRECT — use EXISTS if you only need to know that a visit exists
SELECT p.name, SUM(b.amount)
FROM patients p JOIN bills b ON b.patient_id = p.id
WHERE EXISTS (SELECT 1 FROM visits v WHERE v.patient_id = p.id)
GROUP BY p.id, p.name;
```

### Mistake 6: A Function on the Filtered Column

```sql
-- ❌ BAD — the index on hire_date cannot be used for a seek
WHERE YEAR(hire_date) = 2024

-- ✅ CORRECT — a range on the plain column
WHERE hire_date >= '2024-01-01' AND hire_date < '2025-01-01'
```

### Mistake 7: `BETWEEN` on Date-Times

```sql
-- ❌ BAD — loses everything after midnight on 31 March
WHERE created_at BETWEEN '2024-03-01' AND '2024-03-31'

-- ✅ CORRECT
WHERE created_at >= '2024-03-01' AND created_at < '2024-04-01'
```

### Mistake 8: `SELECT *` in Application Code

```sql
-- ❌ BAD — reads columns nobody needs, prevents covering indexes, breaks when a column is added
SELECT * FROM patients WHERE ward = 'ICU';

-- ✅ CORRECT
SELECT id, name, admitted_on FROM patients WHERE ward = 'ICU';
```

### Mistake 9: UPDATE or DELETE Without a Check

```sql
-- ❌ BAD — you selected only the first line in the editor and pressed F5
DELETE FROM employees
WHERE id = 7;

-- ✅ CORRECT
BEGIN TRAN;
DELETE FROM employees WHERE id = 7;
SELECT @@ROWCOUNT;        -- 1? then COMMIT, otherwise ROLLBACK
```

### Mistake 10: Building SQL by Concatenation

```java
// ❌ BAD — SQL injection, and a new plan for every value
"SELECT * FROM users WHERE name = '" + name + "'"

// ✅ CORRECT
con.prepareStatement("SELECT id, name FROM users WHERE name = ?");
```

---

## 12. Interview Questions & Answers

### Category A: Basics, DDL and DML (11 Questions)

---

**Q1 🟢: What is the difference between DDL, DML, DCL and TCL?**

**Answer**: DDL defines structure (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`). DML changes data (`INSERT`, `UPDATE`, `DELETE`, `MERGE`). DCL manages permissions (`GRANT`, `REVOKE`). TCL controls transactions (`COMMIT`, `ROLLBACK`, savepoints). `SELECT` is often listed separately as DQL.

---

**Q2 🟢: What is the difference between `DELETE`, `TRUNCATE` and `DROP`?**

**Answer**: `DELETE` removes selected rows, logs each one, fires triggers and keeps the identity value. `TRUNCATE` removes all rows by releasing pages: fast, no `WHERE`, no triggers, resets the identity, and not possible if a foreign key refers to the table. `DROP` removes the table itself. In SQL Server all three can be rolled back inside a transaction; in Oracle and MySQL `TRUNCATE` and `DROP` commit implicitly.

---

**Q3 🟢: What is the difference between a primary key and a unique key?**

**Answer**: One primary key per table, never NULL, and by default the clustered index in SQL Server. A table can have many unique keys, they allow NULL (one in SQL Server, many in MySQL and Oracle), and they create a non-clustered index.

---

**Q4 🟢: What is a foreign key?**

**Answer**: A column that must contain a value existing in the referenced key of another table, or NULL. It enforces **referential integrity**: no employee with a department that does not exist, and no deletion of a department that still has employees, unless `ON DELETE CASCADE` or `SET NULL` is defined.

---

**Q5 🟡: What types of keys are there?**

**Answer**: A super key is any unique column set. A candidate key is a minimal super key. The primary key is the chosen candidate; the others are alternate keys. A composite key has several columns. A surrogate key is artificial (`IDENTITY`), a natural key comes from the business (passport number). A foreign key refers to another table.

---

**Q6 🟡: Does a foreign key create an index automatically?**

**Answer**: Not in SQL Server or Oracle; MySQL InnoDB does. You should normally add one, because joins and deletes on the parent table search the child by that column.

---

**Q7 🟡: What is the difference between `CHAR`, `VARCHAR` and `NVARCHAR`?**

**Answer**: `CHAR(n)` always uses n bytes and pads with spaces. `VARCHAR(n)` stores the actual length. `NVARCHAR(n)` stores Unicode with 2 bytes per character. Passing an `NVARCHAR` parameter for an indexed `VARCHAR` column causes an implicit conversion that may turn a seek into a scan. The Microsoft JDBC driver sends strings as `NVARCHAR` by default, so this matters for Java developers (`sendStringParametersAsUnicode=false`).

---

**Q8 🟡: How do you add a NOT NULL column to a large table?**

**Answer**: Either with a constant `DEFAULT`, which recent versions store as metadata without touching the rows, or in steps: add it as nullable, update in batches, then `ALTER COLUMN … NOT NULL`. A single update of 50 million rows would hold locks and fill the transaction log.

---

**Q9 🟡: Should you use `FLOAT` for money?**

**Answer**: No. `FLOAT` is binary and cannot store 0.1 exactly, so sums drift. Use `DECIMAL(12,2)`, which maps to `BigDecimal` in Java.

---

**Q10 🟡: How do you model a many-to-many relationship?**

**Answer**: With a junction table holding both foreign keys, whose combination is the primary key: `assignments(emp_id, project_id, hours)`. Data about the relation itself, such as hours or a role, belongs there. In JPA this becomes its own entity as soon as it has extra columns.

---

**Q11 🟡: What is the difference between a surrogate and a natural key? Which do you prefer?**

**Answer**: A surrogate key is generated and has no meaning; a natural key comes from the business. I prefer a surrogate primary key, because natural keys change and are often long, **plus** a unique constraint on the natural key, so that duplicates remain impossible.

### Category B: Filtering, NULL and Grouping (11 Questions)

---

**Q12 🟢: In which order is a SELECT statement evaluated?**

**Answer**: `FROM` and `JOIN`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT` (including window functions), `DISTINCT`, `ORDER BY`, `TOP`/`OFFSET`. That is why a column alias can be used in `ORDER BY` but not in `WHERE`. It is the logical order; the optimizer may physically work differently.

---

**Q13 🟢: What is the difference between `WHERE` and `HAVING`?**

**Answer**: `WHERE` filters rows before grouping and cannot contain aggregates. `HAVING` filters groups after grouping. Conditions on plain columns belong in `WHERE`, because fewer rows then need to be grouped and an index can help.

---

**Q14 🟢: What is NULL?**

**Answer**: A marker for an unknown or missing value. It is not zero or an empty string. Any comparison with NULL gives UNKNOWN, so use `IS NULL`. Aggregates other than `COUNT(*)` ignore it.

---

**Q15 🟡: What is three-valued logic?**

**Answer**: Conditions can be TRUE, FALSE or UNKNOWN. `WHERE` returns only TRUE rows. So `dept_id <> 1` does not return rows with a NULL department, and `NOT (dept_id = 1)` does not either. A `CHECK` constraint is the opposite: it rejects only FALSE, so NULL passes.

---

**Q16 🟡: What is the difference between `COUNT(*)`, `COUNT(1)` and `COUNT(column)`?**

**Answer**: `COUNT(*)` and `COUNT(1)` are identical: they count rows. `COUNT(column)` counts non-NULL values in that column. `COUNT(DISTINCT column)` counts different non-NULL values.

---

**Q17 🟡: What is the difference between `ISNULL` and `COALESCE`?**

**Answer**: `COALESCE` is standard SQL, takes many arguments and uses the data type with the highest precedence. `ISNULL` is specific to SQL Server, takes two arguments and uses the **type of the first**, so `ISNULL(CAST(NULL AS VARCHAR(3)), 'unknown')` returns `'unk'`.

---

**Q18 🟡: Why does "column is invalid in the select list because it is not contained in an aggregate function or GROUP BY" occur?**

**Answer**: Each group becomes one row. A column that is neither grouped nor aggregated could have several values, and the database cannot choose. Add it to `GROUP BY`, aggregate it, or use a window function if you want both the detail row and the total.

---

**Q19 🟡: How do you count two different conditions in one query?**

**Answer**: Conditional aggregation: `SUM(CASE WHEN status = 'OPEN' THEN 1 ELSE 0 END) AS open_count, SUM(CASE WHEN status = 'CLOSED' THEN 1 ELSE 0 END) AS closed_count`. One pass over the table instead of two queries.

---

**Q20 🟡: What is the difference between `DISTINCT` and `GROUP BY`?**

**Answer**: Without aggregates they return the same rows, usually with the same plan. `DISTINCT` states "remove duplicates"; `GROUP BY` is for calculating something per group. If you need an aggregate, you need `GROUP BY`.

---

**Q21 🟡: How do you page through results, and what is wrong with a large OFFSET?**

**Answer**: `ORDER BY … OFFSET n ROWS FETCH NEXT m ROWS ONLY`, with a unique column at the end of the `ORDER BY`. A large offset reads and discards all earlier rows. For deep paging use keyset paging: `WHERE (salary < @last) OR (salary = @last AND id > @lastId)`.

---

**Q22 🟡: How do you find customers who bought both product A and product B?**

**Answer**: `WHERE product IN ('A','B') GROUP BY customer_id HAVING COUNT(DISTINCT product) = 2`. `WHERE product = 'A' AND product = 'B'` is always false for a single row. Alternatives are two `EXISTS` conditions or `INTERSECT`.

### Category C: Joins (10 Questions)

---

**Q23 🟢: What are the types of joins?**

**Answer**: `INNER` returns only matching rows. `LEFT` returns all rows of the left table and matches from the right, or NULLs. `RIGHT` is the mirror image. `FULL OUTER` returns all rows of both. `CROSS` returns every combination. A self join is any of these with the same table on both sides.

---

**Q24 🟡: What is the difference between a condition in `ON` and in `WHERE`?**

**Answer**: For an inner join there is none. For a left join, `ON` decides which right rows match and never removes a left row. `WHERE` runs afterwards and removes result rows, including those with NULLs from unmatched rows. A filter on the right table in `WHERE` therefore turns the left join into an inner join.

---

**Q25 🟡: How do you find rows in one table that have no match in another?**

**Answer**: `NOT EXISTS (SELECT 1 …)`, or `LEFT JOIN … WHERE right.id IS NULL`. Avoid `NOT IN` if the subquery column can be NULL. In SQL Server `NOT EXISTS` is usually as fast or faster.

---

**Q26 🟡: What is a self join? Give an example.**

**Answer**: A table joined to itself with two aliases, for example employees with their managers: `FROM employees e LEFT JOIN employees m ON m.id = e.manager_id`. `LEFT` keeps the top manager. It is also used to compare rows with each other, such as finding overlapping bookings.

---

**Q27 🟡: Table A has 5 rows, table B has 3. What is the minimum and maximum number of rows for each join?**

**Answer**:

| Join | Minimum | Maximum |
|---|---|---|
| `INNER` | 0 | 15 |
| `LEFT` | 5 | 15 |
| `RIGHT` | 3 | 15 |
| `FULL OUTER` | 5 | 15 |
| `CROSS` | 15 | 15 |

The maximum occurs if every row has the same key value. The minimum of a full join is 5: all three B rows match, each with a different row of A, and the other two A rows are kept without a match.

---

**Q28 🔴: Your SUM is too high after adding a join. Why?**

**Answer**: The new join has several matches per row, so each amount is counted several times. Compare the row count before and after the join. Fix it by aggregating the child table in a derived table or CTE before joining, or by using `EXISTS` if you only need to check that a match exists. `DISTINCT` does not repair the sum.

---

**Q29 🟡: What is the difference between a join and a subquery? Which is faster?**

**Answer**: A join combines columns of both tables; a subquery is often used only to filter or to calculate a value. The optimizer frequently creates the same plan for both. Use a join if you need columns from both, `EXISTS` for a check, and look at the actual plan instead of a rule of thumb.

---

**Q30 🟡: What is a NATURAL JOIN, and why avoid it?**

**Answer**: It joins on all columns with equal names, without you naming them. Adding a column such as `created_at` to both tables silently changes the result. SQL Server does not support it.

---

**Q31 🔴: What are nested loops, hash and merge joins?**

**Answer**: Physical algorithms. Nested loops look up matches for each outer row: good for small inputs with an index. A hash join builds a hash table of the smaller input: good for large unsorted inputs, but it needs memory. A merge join walks through two sorted inputs. A nested loop chosen on a wrong row estimate is a common cause of a slow query; update the statistics or add an index.

---

**Q32 🟡: How do you simulate a FULL OUTER JOIN in MySQL?**

**Answer**:
```sql
SELECT … FROM a LEFT JOIN b ON b.id = a.id
UNION ALL
SELECT … FROM a RIGHT JOIN b ON b.id = a.id WHERE a.id IS NULL;
```
The `WHERE` in the second part avoids returning the matches twice.

### Category D: Subqueries and Set Operations (7 Questions)

---

**Q33 🟢: What is a correlated subquery?**

**Answer**: A subquery that uses a column of the outer query, so logically it is evaluated once per outer row. Example: employees above the average of their own department. It can often be rewritten as a join on a grouped derived table or with a window function.

---

**Q34 🟡: What is the difference between `IN` and `EXISTS`?**

**Answer**: `IN` compares a value with a list. `EXISTS` checks whether the subquery returns at least one row, and works well with several columns. For the positive form, modern optimizers usually produce the same plan. For the negative form use `NOT EXISTS`, because `NOT IN` returns nothing if the list contains a NULL.

---

**Q35 🔴: Explain step by step why `NOT IN` with a NULL returns no rows.**

**Answer**: `5 NOT IN (1, NULL)` means `5 <> 1 AND 5 <> NULL`, which is `TRUE AND UNKNOWN`, which is UNKNOWN. `WHERE` keeps only TRUE. For a value that is in the list it is FALSE. So no row can ever qualify.

---

**Q36 🟢: What is the difference between `UNION` and `UNION ALL`?**

**Answer**: `UNION` removes duplicates, which needs a sort or a hash. `UNION ALL` keeps everything and is faster. Use `UNION ALL` unless duplicates are possible **and** unwanted.

---

**Q37 🟡: What are the rules for `UNION`?**

**Answer**: The same number of columns, in the same order, with compatible types. The names come from the first query. `ORDER BY` is allowed once, at the end, and sorts the combined result.

---

**Q38 🟡: What is the difference between `EXCEPT` and `NOT EXISTS`?**

**Answer**: `EXCEPT` compares **complete rows** of two queries, removes duplicates and treats NULLs as equal. `NOT EXISTS` uses the condition you write, keeps duplicates and can return other columns.

---

**Q39 🔴: What is `CROSS APPLY`?**

**Answer**: It runs a table expression for each row of the left table, and that expression may use the row's columns. A normal derived table cannot. Typical uses are "top 3 orders per customer" and calling a table-valued function per row. `OUTER APPLY` also keeps rows without a result. In PostgreSQL and MySQL 8 it is called `LATERAL`.

### Category E: Write the Query & Java (9 Questions)

---

**Q40 🟡: Find the second highest salary.**

**Answer**: `SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees)`. For the Nth: `DENSE_RANK() OVER (ORDER BY salary DESC) = N` in a derived table. Use `DENSE_RANK` and not `ROW_NUMBER`, because of ties.

---

**Q41 🟡: Find duplicate emails and how often each occurs.**

**Answer**: `SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1`. To list the complete rows, join this back to the table or use `COUNT(*) OVER (PARTITION BY email)`.

---

**Q42 🟡: Find departments in which nobody earns more than 100,000.**

**Answer**: `SELECT d.name FROM departments d WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.id AND e.salary > 100000)`. This includes departments without employees. If they should be left out, use `GROUP BY` with `HAVING MAX(salary) <= 100000`. Ask which one is meant.

---

**Q43 🟡: What is SQL injection and how do you prevent it?**

**Answer**: User input is concatenated into SQL and changes its meaning, for example `' OR '1'='1`. Prevent it with `PreparedStatement` or JPA parameters, which send values separately. Add an allow-list for dynamic column names, and give the application's login only the rights it needs. Escaping by hand is not reliable.

---

**Q44 🟡: What is the difference between `Statement` and `PreparedStatement`?**

**Answer**: `PreparedStatement` has `?` placeholders, is safe from injection, lets the database reuse the plan, and supports efficient batches. `Statement` sends complete text each time. Use `PreparedStatement` by default.

---

**Q45 🔴: A report query is correct in test but shows wrong totals in production. How do you investigate?**

**Answer**: "I take one entity whose total is wrong and compare it with the source rows by hand. Then I build the query up join by join and check the row count each time, to find the join that multiplies or drops rows. Usual causes are data that did not exist in test: NULL in a join or `NOT IN` column, two rows where I assumed one, or a missing part of a composite key. After the fix I add a test with exactly that data, and a unique constraint if the duplicates should not exist."

---

**Q46 🟡: Two requests try to register the same email at the same moment. How do you prevent duplicates?**

**Answer**: With a `UNIQUE` constraint in the database. Checking first with a `SELECT` is not enough, because both requests can check before either inserts. Let the second insert fail, catch `DataIntegrityViolationException` and return HTTP 409.

---

**Q47 🔴: Find the employees who work on every project.**

**Answer**: `SELECT emp_id FROM assignments GROUP BY emp_id HAVING COUNT(DISTINCT project_id) = (SELECT COUNT(*) FROM projects)`. This is called relational division. The other form is a double `NOT EXISTS`: "there is no project for which there is no assignment of this employee".

---

**Q48 🟡: How would you check after a migration that two tables contain the same data?**

**Answer**: Compare the row counts, then run `EXCEPT` in **both** directions; both results must be empty. `EXCEPT` treats NULLs as equal, which a join with `=` does not. Since it removes duplicates, compare `COUNT(*)` as well. For very large tables compare sums or checksums per day or per key range first, and look closer only where they differ.

### Category F: Predict the Output (10 Questions)

These use the practice tables of §1.2.

---

**Q49 🟡: Predict the output — NULL in a comparison:**
```sql
SELECT COUNT(*) AS cnt FROM employees WHERE NOT (dept_id = 1);
```
**Answer**:

| cnt |
|-----|
| 4   |

Not 5. For Hari the comparison is UNKNOWN, and `NOT UNKNOWN` is still UNKNOWN.

---

**Q50 🟡: Predict the output — COUNT variants:**
```sql
SELECT COUNT(*) AS a, COUNT(dept_id) AS b, COUNT(DISTINCT dept_id) AS c, COUNT(DISTINCT salary) AS d
FROM employees;
```
**Answer**:

| a | b | c | d |
|---|---|---|---|
| 8 | 7 | 3 | 7 |

`dept_id` has one NULL. Two people share the salary 90000.

---

**Q51 🟡: Predict the output — LEFT JOIN with a WHERE:**
```sql
SELECT COUNT(*) AS cnt
FROM departments d LEFT JOIN employees e ON e.dept_id = d.id
WHERE e.salary < 80000;
```
**Answer**:

| cnt |
|-----|
| 3   |

Dev, Esha and Gita. Legal's NULL salary fails the test, and Hari has no department at all.

---

**Q52 🟡: Predict the output — join on a column with duplicates:**
```sql
WITH a(x) AS (VALUES (1), (1), (2), (NULL)),
     b(x) AS (VALUES (1), (1), (3), (NULL))
SELECT (SELECT COUNT(*) FROM a JOIN b ON a.x = b.x)           AS inner_rows,
       (SELECT COUNT(*) FROM a LEFT JOIN b ON a.x = b.x)      AS left_rows,
       (SELECT COUNT(*) FROM a FULL JOIN b ON a.x = b.x)      AS full_rows;
```
**Answer**:

| inner_rows | left_rows | full_rows |
|------------|-----------|-----------|
| 4          | 6         | 8         |

Two 1s × two 1s = 4 rows. NULL does not match NULL. Left adds `2` and `NULL`; full also adds `3` and `NULL` from b. This exact question is asked again and again.

---

**Q53 🔴: Predict the output — `UNION` and NULL:**
```sql
SELECT COUNT(*) AS cnt FROM (
    SELECT NULL AS x UNION SELECT NULL UNION SELECT 1 UNION ALL SELECT 1
) t;
```
**Answer**:

| cnt |
|-----|
| 3   |

The three `UNION`s give NULL and 1, since `UNION` treats NULLs as equal. Then `UNION ALL` adds another 1 without removing duplicates. Operators are applied from top to bottom.

---

**Q54 🟡: Predict the output — operator precedence:**
```sql
SELECT name FROM employees
WHERE dept_id = 2 OR dept_id = 3 AND salary > 80000
ORDER BY name;
```
**Answer**:

|  name  |
|--------|
| Dev    |
| Esha   |
| Farhan |

`AND` first: all of department 2, plus those in department 3 above 80,000.

---

**Q55 🟡: Predict the output — aggregates on an empty set:**
```sql
SELECT COUNT(*) AS c, SUM(salary) AS s FROM employees WHERE 1 = 0;
```
**Answer**:

| c |  s   |
|---|------|
| 0 | NULL |

Without `GROUP BY` there is always exactly **one** result row. With `GROUP BY dept_id` the same query would return **no** rows.

---

**Q56 🔴: Predict the output — AVG with NULL:**
```sql
WITH t(bonus) AS (VALUES (100), (NULL), (200), (NULL))
SELECT AVG(bonus) AS a, SUM(bonus) / COUNT(*) AS b, AVG(COALESCE(bonus, 0)) AS c FROM t;
```
**Answer**:

|   a   | b  |  c   |
|-------|----|------|
| 150.0 | 75 | 75.0 |

`AVG` divides by the 2 known values. The other two divide by 4 rows. (Some databases show 150.0000 or 150; the values are equal.)

---

**Q57 🟡: Predict the output — HAVING without the expected group:**
```sql
SELECT dept_id, COUNT(*) AS n FROM employees GROUP BY dept_id HAVING COUNT(email) = COUNT(*);
```
**Answer**:

| dept_id | n |
|---------|---|
| 2       | 2 |

Only groups in which everybody has an email. IT has Chitra, Finance has Farhan, and Hari's NULL group has Hari, all without one.

---

**Q58 🔴: Predict the output — correlated EXISTS:**
```sql
SELECT name FROM employees e
WHERE EXISTS (SELECT 1 FROM employees x WHERE x.manager_id = e.id AND x.salary > e.salary);
```
**Answer**:

| name |
|------|
| Dev  |

"Managers with a direct report who earns more than they do": the mirror image of Query 3.

---

> [!TIP]
> **Day 11 Completion Checklist** ✅
> - [ ] Can create tables with named constraints of all six types
> - [ ] Know `DELETE` vs `TRUNCATE` vs `DROP`, with the rollback difference per database
> - [ ] Can explain primary, unique, candidate, surrogate and foreign keys
> - [ ] Can recite the logical order of execution and use it to explain alias errors
> - [ ] Know three-valued logic and why `<>` loses NULL rows
> - [ ] Know `COUNT(*)` vs `COUNT(column)`
> - [ ] Can explain `WHERE` vs `HAVING`
> - [ ] Can write conditional aggregation without help
> - [ ] Can draw all joins and state the row counts for a small example
> - [ ] Can explain `ON` vs `WHERE` in a LEFT JOIN
> - [ ] Can find rows without a match in two ways
> - [ ] Can explain and fix the row-multiplication trap
> - [ ] Know why `NOT IN` with NULL returns nothing
> - [ ] Know `IN` vs `EXISTS` vs `JOIN`
> - [ ] Know `UNION` vs `UNION ALL`, `INTERSECT`, `EXCEPT`
> - [ ] Can write the second highest salary in three ways
> - [ ] Can find duplicates and delete them, keeping one
> - [ ] Can find who earns more than their manager
> - [ ] Know why `PreparedStatement` prevents SQL injection
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 12)**: Advanced SQL — CTEs and recursion, window functions, indexes and execution plans, stored procedures and triggers, normalization, transactions and locking 🚀
