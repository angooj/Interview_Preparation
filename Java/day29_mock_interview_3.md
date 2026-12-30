# 📘 Day 29 — Mock Interview 3: The Complete Interview With HR Round

**Duration**: ~6 hours (2 hours interview, the rest is evaluation, gaps and the speed run)
**Goal**: Go through a complete interview in five rounds without interruption: introduction, technical questions, coding, design and HR. Then bring together the results of all three mock interviews and study only what is really missing.

---

## 📑 Table of Contents

1. [Preparation](#1-preparation)
   - 1.1 Schedule · 1.2 Alone or With a Second Person · 1.3 Scorecard · 1.4 If Something Goes Wrong
2. [The Script: Questions Only](#2-the-script-questions-only)
3. [Round 1: Introduction and Project](#3-round-1-introduction-and-project)
4. [Round 2: Technical](#4-round-2-technical)
   - 4.1 Core Java and Java 8 · 4.2 Spring Boot and Microservices · 4.3 SQL on Paper · 4.4 Points · 4.5 Replacement Questions
5. [Round 3: Coding](#5-round-3-coding)
   - 5.1 Problem 1 · 5.2 Problem 2 · 5.3 The Pool: Ten More Problems · 5.4 When You Get Stuck · 5.5 Word for Word
6. [Round 4: Design](#6-round-4-design)
   - 6.1 Three Patterns · 6.2 SOLID · 6.3 A System in Ten Minutes · 6.4 The Pool: Ten Design Questions
7. [Round 5: HR](#7-round-5-hr)
8. [Evaluation of All Three Interviews](#8-evaluation-of-all-three-interviews)
9. [Speed Run: The 80 Most Important Questions](#9-speed-run-the-80-most-important-questions)
10. [Common Mistakes (10)](#10-common-mistakes)
11. [Interview Questions & Answers (55+)](#11-interview-questions--answers)

> [!IMPORTANT]
> Print or copy section 2 and do **not** look at sections 3 to 7 before you are finished. Blanks (`____`) are for your own facts. Fill them in on a private copy and not in this repository.

> [!NOTE]
> The outputs come from running the code on Java 21 (database examples: Spring Boot 3.3 and MySQL; SQL results: SQLite with the practice tables). The interviewer and the answers are invented examples.

---

## 1. Preparation

### 1.1 Schedule

| Time | Round | Length | Content |
|---|---|---|---|
| 0:00 | 1 | 5 + 10 min | Introduction, project |
| 0:15 | 2 | 45 min | Java, Spring and microservices, SQL: 15 minutes each |
| 1:00 | – | 5 min | Break: stand up, drink something |
| 1:05 | 3 | 30 min | Two coding problems |
| 1:35 | 4 | 15 min | Patterns, SOLID, a small system |
| 1:50 | 5 | 15 min | HR |
| 2:05 | – | 5 min | Your own questions, goodbye |

Behave as in the real case: suitable clothes, tidy table, phone away, camera on. It sounds exaggerated, but this is exactly how you notice **today** that the microphone is too quiet.

### 1.2 Alone or With a Second Person

**With somebody**: they do not have to know Java. They read the question, look at the clock and at the three key words, and ask "Can you give an example?" twice per round.

**Alone**: record the questions with your phone, leaving a pause after each one. Or let the computer choose them:

```java
var java = List.of("HashMap internals", "String pool", "equals and hashCode", "volatile", "deadlock",
        "thread pool", "PECS", "checked exceptions", "orElse and orElseGet", "map and flatMap");
var spring = List.of("bean life cycle", "auto-configuration", "@Transactional traps", "N+1", "JWT",
        "circuit breaker", "saga", "exception handling", "scopes", "testing");
int interview = 1;                                          // change the number for a new selection
for (var pool : List.of(java, spring)) {
    var l = new ArrayList<>(pool);
    Collections.shuffle(l, new Random(interview));
    System.out.println(l.subList(0, 5));
}
```
**Output**:
```
[PECS, map and flatMap, checked exceptions, orElse and orElseGet, deadlock]
[saga, testing, exception handling, scopes, JWT]
```

### 1.3 Scorecard

This is roughly how interviewers write their notes. Fill it in **after** the interview, with the recording:

| Criterion | 1 | 2 | 3 | 4 | Mine |
|---|---|---|---|---|---|
| Clarity | Confused | With questions, understandable | Clear | Clear and brief | `____` |
| Technical depth | Only terms | Knows how | Knows why | Knows limits and alternatives | `____` |
| Problem solving | Starts immediately | Needs help | Structured | Structured, tests alone | `____` |
| Code | Does not run | With mistakes | Correct | Correct, readable, edge cases | `____` |
| Communication | Silent | Answers | Thinks aloud | Conversation at eye level | `____` |
| Project experience | "We" and general | Own part unclear | Own part clear | Decisions with reasons | `____` |
| Motivation | Unclear | General | Fits the position | Specific and believable | `____` |

An average of 3 is a good interview. Nobody has a 4 everywhere.

### 1.4 If Something Goes Wrong During the Mock

| Situation | Do this, just like in the real case |
|---|---|
| You lose the thread | "Let me start again from the beginning." Then one sentence with the core |
| You notice a mistake three questions later | "I would like to correct something about the pool …" That is allowed |
| The doorbell or the phone rings | Apologize briefly, switch it off, continue |
| Your code does not work | Say what you expected, what happens, and where you would look |
| You want to stop | Do not stop. Weak interviews in particular show what is missing |

---

## 2. The Script: Questions Only

Start the recording now.

### Round 1 — Introduction and Project (15 minutes)

1. "Please introduce yourself." *(2 minutes)*
2. "Tell me about your most important project." *(3 minutes)*
3. "What exactly was your part?"
4. "Draw the architecture."
5. "What was the most difficult technical problem?"
6. "What would you do differently today?"

### Round 2 — Technical (45 minutes)

**Java (15 minutes)**

7. "What happens, step by step, when I call `map.put(key, value)` in a `HashMap`?"
8. "This class is used as a map key. What do you notice?" *(code in 4.1)*
9. "Two threads increase a counter. The result is too small. Why, and what do you do?"
10. "Find the three employees with the highest salary of each department, with streams."
11. "What is the difference between `orElse` and `orElseGet`? When does it matter?"

**Spring and microservices (15 minutes)**

12. "What happens between an HTTP request and your controller method?"
13. "A method has `@Transactional`, but the data is saved in spite of an exception. Which reasons are possible?"
14. "A page sends 101 SQL statements. What is happening?"
15. "Service A calls service B, and B is slow. What happens to A, and what do you do?"
16. "How do you secure a REST API?"

**SQL, on paper (15 minutes)**

17. "For each department: name and salary of the second best-paid employees."
18. "Which patients have never been in the ICU?"
19. "For each visit: how many days since the same patient's previous discharge?"
20. "This query is slow: `WHERE YEAR(admitted) = 2024`. Why, and what do you change?"

### Round 3 — Coding (30 minutes)

21. "You get a list of appointments with start and end. Merge all that overlap."
22. "You get an array of numbers and a value k. How many continuous sections have the sum k?"

### Round 4 — Design (15 minutes)

23. "Explain three design patterns that you have really used."
24. "Which SOLID principle do you find most important in everyday work? With an example."
25. "Design a system that reminds patients of their appointments."

### Round 5 — HR (15 minutes)

26. "Why do you want to change?"
27. "Tell me about a situation that was really difficult."
28. "How do you deal with criticism?"
29. "What are your salary expectations? What is your notice period?"
30. "Do you have any questions for us?"

**Stop the recording. Take a break. Only then continue reading.**

---

## 3. Round 1: Introduction and Project

### 3.1 The Introduction

Check your recording against this list:

| Second | Part | Said? |
|---|---|---|
| 0–10 | Name, role, years of experience | ☐ |
| 10–50 | Present: project, technology, own area | ☐ |
| 50–85 | One result that you are proud of | ☐ |
| 85–110 | Why this position | ☐ |
| 110–120 | A clear last sentence, then silence | ☐ |

**Measure the length.** People speak about 130 words per minute. A small check for your own text:

```java
String text = "I'm a Java backend developer. At the moment I work at Cognizant on a hospital application, mainly with Spring Boot and SQL Server. "
        // your own text here
        + "My area is the patient chart. The part I like most is finding out why something is slow.";
int words = text.split("\\s+").length;
System.out.printf("%d words, about %.0f seconds; for two minutes you need about %d words%n", words,
        words / 130.0 * 60, 260);
```
**Output**:
```
41 words, about 19 seconds; for two minutes you need about 260 words
```

**Typical deductions**

- Begins with school and lists everything until today → start with the present
- Contains three technologies per sentence → one per idea
- Ends with "… yes, that's it" → prepare the last sentence word for word

### 3.2 "Tell Me About Your Most Important Project"

Structure for three minutes: **What is it for? – Who uses it? – How is it built? – What was my part? – What is the result?**

> "The application is a system for managing patients in a hospital. Nurses and doctors use it for admission, assessments and the electronic patient chart.
>
> It is a Spring Boot application in layers: controller, service, repository. The data is in SQL Server. For signatures, we are connected to DocuSign.
>
> My part was `____`. For example, I `____`.
>
> The result was that `____`. I learned that `____`."

**After three minutes, stop.** The interviewer then chooses what is interesting. Everything you add uses up time for questions that would show your strengths.

### 3.3 "What Exactly Was Your Part?"

| ❌ | ✅ |
|---|---|
| "We implemented the assessments." | "Two of us did the assessments. I wrote the service and the tables, my colleague the interface." |
| "I was involved in the architecture." | "The architecture was already there. I decided how the new module fits in." |
| "I did everything in the backend." | "My area was `____`. I have only read the other modules." |

The honest version is smaller and sounds larger, because it is concrete.

### 3.4 "Draw the Architecture"

```
 ┌─────────┐  HTTPS   ┌─────────────────────────────────────────┐   JDBC   ┌────────────┐
 │ Browser │ ───────► │ Spring Boot                             │ ───────► │ SQL Server │
 └─────────┘   JSON   │  security filter → controller → service │          └────────────┘
                      │                      → repository (JPA) │
                      └───────────────┬─────────────────────────┘
                                      │ REST, answer by webhook
                                      ▼
                               ┌─────────────┐
                               │  DocuSign   │
                               └─────────────┘
```

**Say while drawing**: the user on the left, data on the right, external systems below. After each box, one sentence. Then the path of **one** request: "A nurse saves an assessment. The request …".

**Prepare for these three follow-up questions:**

> **Interviewer**: What happens if DocuSign does not answer?
>
> **You**: The document stays in the status *sent*. Nothing in our transaction waits for it. When the webhook comes, the status changes. For the case that it never comes, `____` *(for example a job that asks after some hours)*.
>
> **Interviewer**: Where is the weak point in your drawing?
>
> **You**: The one database. If it fails, everything stops. `____` *(what your operations team had: backup, a second server; or: "I do not know, that was the responsibility of operations")*.
>
> **Interviewer**: How many users does the system have?
>
> **You**: `____`. *(If you do not know: "I do not know the exact number. In one ward, there were about … at the same time.")*

### 3.5 "What Was the Most Difficult Technical Problem?"

Use one story from Day 24 with this time allocation: situation 15 %, task 10 %, **action 60 %**, result 15 %. Listen to your recording and write down the seconds:

```java
// example, enter your own
var seconds = new LinkedHashMap<String, Integer>();
seconds.put("situation", 55);
seconds.put("task", 15);
seconds.put("action", 40);
seconds.put("result", 5);
var target = Map.of("situation", 15, "task", 10, "action", 60, "result", 15);
int total = seconds.values().stream().mapToInt(Integer::intValue).sum();
seconds.forEach((k, v) -> System.out.printf("%-10s %3d s = %2d %%  (target %d %%)%s%n", k, v,
        v * 100 / total, target.get(k), v * 100 / total > target.get(k)
        + 15 ? "  ← too long" : v * 100 / total < target.get(k) - 9 ? "  ← too short" : ""));
```
**Output**:
```
situation   55 s = 47 %  (target 15 %)  ← too long
task        15 s = 13 %  (target 10 %)
action      40 s = 34 %  (target 60 %)  ← too short
result       5 s =  4 %  (target 15 %)  ← too short
```

This example is typical: half of the time for the background, almost nothing for the result.

### 3.6 "What Would You Do Differently Today?"

A question with a trap: "nothing" sounds uncritical, "everything" sounds bitter. **One** concrete point with a reason:

> "I would write tests for the calculation rules earlier. At first we tested by hand. When the rules changed, we had to check everything again each time. Later we added tests for the most important rules, and it became much calmer."

Alternatives, if they apply to you: smaller releases · DTOs from the beginning instead of entities in the response · conditions in the database that hold in every case, such as a unique key · a clearer agreement with the interface team.

---
## 4. Round 2: Technical

### 4.1 Core Java and Java 8

**Question 7 — `map.put` step by step**

> "The map calculates the hash code of the key and mixes in the upper bits. From this, it takes the bucket, with *length minus 1 and hash*. If the bucket is empty, the entry goes in. If there is an entry with the same hash and `equals`, the value is replaced, and `put` returns the old one. Otherwise it is a collision: the entry is appended, and from eight entries on the list becomes a tree, if the table has at least 64 buckets. At the end, the map checks whether it is more than 75 percent full, and if so, it doubles the table."

```java
var m = new HashMap<String, Integer>();
System.out.println(m.put("icu", 1) + " " + m.put("icu", 2) + " " + m.put(null, 3) + " " + m);
```
**Output**:
```
null 1 null {null=3, icu=2}
```

*Next question*: "What is the initial size, and when is it created?" → "16, and only with the first `put`."

**Question 8 — The class as a map key**

> "Three things. First: `equals` is there, but not `hashCode`. Second: the field can change. Third: `equals` crashes with `null` or another type. I would turn it into a record."

```java
class PatientKey {
    String id;
    PatientKey(String id) { this.id = id; }
    void setId(String s) { id = s; }
    @Override public boolean equals(Object o) { return ((PatientKey) o).id.equals(id); }
}
var m = new HashMap<PatientKey, String>(); m.put(new PatientKey("P1"), "Asha");
System.out.println(m.get(new PatientKey("P1")));
try {
    new PatientKey("P1").equals("P1");
} catch (ClassCastException e) { System.out.println("ClassCastException"); }
record Key(String id) { }
var good = new HashMap<Key, String>();
good.put(new Key("P1"), "Asha");
System.out.println(good.get(new Key("P1")));
```
**Output**:
```
null
ClassCastException
Asha
```

*Next question*: "What if two different patients have the same hash code?" → "Allowed. `equals` then decides."

**Question 9 — The counter that is too small**

> "`count++` is three steps: read, add, write. If both threads read 5, both write 6. One count is lost. I would use an `AtomicInteger`. If several values belong together, `synchronized`. `volatile` is not enough."

```java
class C { volatile int v; final AtomicInteger a = new AtomicInteger(); }
var c = new C(); Runnable r = () -> { for (int i = 0; i < 100_000; i++) { c.v++; c.a.incrementAndGet(); } };
var t1 = new Thread(r); var t2 = new Thread(r); t1.start(); t2.start(); t1.join(); t2.join();
System.out.println("volatile reaches 200000: " + (c.v == 200_000) + ", atomic: " + c.a);
```
**Output**:
```
volatile reaches 200000: false, atomic: 200000
```

*Next question*: "And with two servers?" → "Then only something shared helps: the database with `SET n = n + 1`, or Redis."

**Question 10 — Top three per department with streams**

> "Group by department, and within each group: sort, limit, only the names. For the second part, I use `collectingAndThen`."

```java
record Emp(String name, String dept, int salary) { }
var staff = List.of(new Emp("A", "IT", 50), new Emp("B", "IT", 90), new Emp("C", "IT", 70),
        new Emp("D", "IT", 60), new Emp("E", "HR", 40));
Function<List<Emp>, List<String>> top3 = l -> l.stream()
        .sorted(Comparator.comparingInt(Emp::salary).reversed()).limit(3).map(Emp::name).toList();
Map<String, List<String>> best = staff.stream()
        .collect(Collectors.groupingBy(Emp::dept, TreeMap::new,
        Collectors.collectingAndThen(Collectors.toList(), top3)));
System.out.println(best);
```
**Output**:
```
{HR=[E], IT=[B, C, D]}
```

*Next question*: "If the fourth earns the same as the third?" → "Then `limit` cuts at random. I would ask what is wanted, and in SQL take `DENSE_RANK`."

**Question 11 — `orElse` or `orElseGet`**

> "`orElse` gets a finished value, so the expression is always executed. `orElseGet` only calls the function if the `Optional` is empty. It matters if the replacement is expensive or has an effect, for example creates something in the database."

```java
var created = new AtomicInteger(); Supplier<String> create = () -> "user" + created.incrementAndGet();
Optional.of("asha").orElse(create.get()); System.out.print(created + " ");
Optional.of("asha").orElseGet(create); System.out.println(created);
```
**Output**:
```
1 1
```

*Next question*: "And `orElseThrow`?" → "Also takes a function, so the exception is only created when needed."

### 4.2 Spring Boot and Microservices

**Question 12 — From the request to the controller**

> "Tomcat accepts the request and gives it a thread. Then the filters come, including Spring Security: here it is decided whether there is a 401 or 403. After that, the `DispatcherServlet` looks for the matching method. The JSON becomes an object, and with `@Valid` it is checked. Only then is my method called. The return value goes back as JSON, and exceptions end up in my `@RestControllerAdvice`."

*Next question*: "Where would you measure the time of each request?" → "In a filter or an interceptor, or simply with Actuator and Micrometer, which already do it."

**Question 13 — `@Transactional` without a rollback**

> "I would check in this order. First, was it a checked exception? By default, there is no rollback for it. Second, was the method called from the same class? Then it does not go through the proxy. Third, is the exception caught somewhere inside? Fourth, is the method private, or was the object created with `new`? And fifth, does the work run in another thread?"

```java
@Service class Desk {
    @Autowired EntityManager em;
    @Transactional public void a() throws Exception {
        em.persist(new Patient("checked", "ER"));
        throw new Exception();
    }
    @Transactional(rollbackFor = Exception.class) public void b() throws Exception {
        em.persist(new Patient("rollbackFor", "ER"));
        throw new Exception();
    }
    @Transactional public void c() {
        em.persist(new Patient("unchecked", "ER"));
        throw new IllegalStateException();
    }
}
for (Callable<Void> c : List.<Callable<Void>>of(() -> {
    bean(Desk.class).a();
    return null;
}, () -> { bean(Desk.class).b();
return null;
}, () -> { bean(Desk.class).c();
return null;
})) try { c.call(); } catch (Exception e) { }
tx("", () -> System.out.println("saved: "
        + em.createQuery("select p.name from Patient p", String.class).getResultList()));
```
**Output**:
```
saved: [checked]
```

*Next question*: "How would you prove your suspicion?" → "With the log for `org.springframework.transaction` on TRACE, or a test that checks the number of rows after the error."

**Question 14 — 101 SQL statements**

> "That is N+1. One query loads 100 objects, and then for each one a lazy relation is loaded. I would load it at once with `JOIN FETCH` or an `@EntityGraph`. If the page only shows a few columns, I would rather query a DTO directly. And I would secure it with a test that counts the statements."

```java
tx("", () -> {
    for (int i = 1; i <= 3; i++) {
        var p = new Patient("P" + i, "ICU");
        p.addAdmission(new Admission("a"));
        em.persist(p);
    }
});
tx("projection: one statement, only what is shown",
        () -> em.createQuery("select p.name, count(a) from Patient p left join p.admissions a group by p.name order by p.name", Object[].class).getResultList().forEach(r -> System.out.println(r[0] + " " + r[1])));
```
**Output**:
```
-- projection: one statement, only what is shown
SQL: select p1_0.name,count(a1_0.id) from patients p1_0 left join admissions a1_0 on p1_0.id=a1_0.patient_id group by p1_0.name order by p1_0.name
P1 1
P2 1
P3 1
```

*Next question*: "Would `EAGER` help?" → "No. The queries only come earlier, and every other page would load the data too."

**Question 15 — A slow service**

> "The threads of A wait for B. When all are waiting, A cannot answer any more either, although A itself is healthy. First, I set a timeout. Second, a circuit breaker, so that after many errors we no longer ask. Third, a limit for parallel calls to B. And I consider what A can show without B: old data, or an honest message."

```java
int threads = 200, normal = 50, slow = 10_000, timeout = 500;                          // milliseconds
System.out.println("requests per second: normal " + threads * 1000 / normal + ", B slow "
        + threads * 1000 / slow + ", with a timeout " + threads * 1000 / timeout);
```
**Output**:
```
requests per second: normal 4000, B slow 20, with a timeout 400
```

*Next question*: "Would you repeat the call?" → "Only if it is idempotent, at most two or three times, with a growing pause. Otherwise I make the overload even worse."

**Question 16 — Securing a REST API**

> "Only over HTTPS. Login with Spring Security, and a short-lived token that every request carries. Rights by role, and in the service also whether this user may see exactly this patient. Validate the input, use parameters in SQL. No internal details in error messages. Limit the number of requests, and write down who accessed which data."

*Next question*: "What is the most common gap?" → "Changing the number in the address: `/patients/7` becomes `/patients/8`. The login is right, but nobody checks whether this person may see patient 8."

### 4.3 SQL on Paper

**Question 17 — Second best-paid per department**

> "One row of the result is one employee. I number within each department and take `DENSE_RANK`, so that a tie counts as one place."

```sql
WITH r AS (SELECT d.name AS department, e.name, e.salary, DENSE_RANK() OVER (PARTITION BY e.dept_id ORDER BY e.salary DESC) AS place
           FROM employees e JOIN departments d ON d.id = e.dept_id)
SELECT department, name, salary FROM r WHERE place = 2 ORDER BY department, name;
```
**Result**:

| department |  name  | salary |
|------------|--------|--------|
| Finance    | Gita   | 60000  |
| HR         | Dev    | 70000  |
| IT         | Bilal  | 90000  |
| IT         | Chitra | 90000  |

*Next question*: "What if a department has only one person?" → "Then it is missing. If it should be shown, I start with `departments` and use `LEFT JOIN`."

**Question 18 — Never in the ICU**

> "A patient without any visit also counts. Therefore `NOT EXISTS`. With a simple `WHERE ward <> 'ICU'`, I would get people who were in the ICU **and** in another ward."

```sql
SELECT p.name FROM patients p
WHERE NOT EXISTS (SELECT 1 FROM visits v WHERE v.patient_id = p.id AND v.ward = 'ICU') ORDER BY p.id;
```
**Result**:

| name  |
|-------|
| Bina  |
| Divya |
| Emil  |

*Next question*: "And with `NOT IN`?" → "Works as long as no `patient_id` is `NULL`. I prefer `NOT EXISTS`."

**Question 19 — Days since the previous discharge**

> "One row is one visit, so a window function: `LAG` within the patient, sorted by date. The first visit has no predecessor and shows `NULL`."

```sql
SELECT p.name, v.admitted, CAST(JULIANDAY(v.admitted) - JULIANDAY(LAG(v.discharged) OVER (PARTITION BY v.patient_id ORDER BY v.admitted)) AS INT) AS days
FROM visits v JOIN patients p ON p.id = v.patient_id ORDER BY p.name, v.admitted;
```
**Result**:

| name  |  admitted  | days |
|-------|------------|------|
| Amit  | 2024-01-05 | NULL |
| Amit  | 2024-02-10 | 29   |
| Amit  | 2024-02-15 | 5    |
| Bina  | 2024-01-20 | NULL |
| Bina  | 2024-03-05 | 43   |
| Carl  | 2023-12-15 | NULL |
| Carl  | 2024-02-01 | 48   |
| Divya | 2024-02-28 | NULL |

*Next question*: "What about SQL Server?" → "There it is `DATEDIFF(DAY, …, …)`."

**Question 20 — `YEAR(admitted) = 2024`**

> "The function must be calculated for each row, so an index on `admitted` cannot be searched. I write a range, from the first day inclusive to the first day of the next year exclusive."

```sql
CREATE INDEX ix ON visits(admitted);
EXPLAIN QUERY PLAN SELECT * FROM visits WHERE CAST(strftime('%Y', admitted) AS INT) = 2024;
EXPLAIN QUERY PLAN SELECT * FROM visits WHERE admitted >= '2024-01-01' AND admitted < '2025-01-01';
```
**Plan**:
```
SCAN visits
SEARCH visits USING INDEX ix (admitted>? AND admitted<?)
```

*Next question*: "Is the index always used now?" → "Not necessarily. If almost all rows are from 2024, a scan is cheaper."

### 4.4 Points for Round 2

14 questions, two points each: one for the correct core, one for the depth ("why", limit, or alternative).

| Points | Assessment |
|---|---|
| 24–28 | Strong. Work on your weakest question |
| 17–23 | Good. Look at which of the three blocks is weakest |
| Below 17 | Tomorrow, repeat only the two weakest topics, not everything |

### 4.5 Replacement Questions for Another Round

If you want to repeat round 2 with somebody else, use these six. They have the same difficulty.

**1 — "What does this print, and why?"**

```java
class Base { String name() { return "base"; } Base() { System.out.print(name() + " "); } }
class Child extends Base { private String n = "child"; @Override String name() { return n; } }
new Child();
System.out.println(new Child().name());
```
**Output**:
```
null null child
```

> "The constructor of `Base` runs first and calls the overridden method. At this time, the field of `Child` is not set yet, so it is `null`. Therefore, never call overridable methods in a constructor."

**2 — "Write a method that divides a list into parts of size n."**

```java
class Parts {
    static <T> List<List<T>> of(List<T> l, int n) {
        if (n < 1) throw new IllegalArgumentException("n");
        return IntStream.iterate(0, i -> i < l.size(), i -> i + n)
                .mapToObj(i -> List.copyOf(l.subList(i, Math.min(i + n, l.size())))).toList();
    }
}
System.out.println(Parts.of(List.of(1, 2, 3, 4, 5), 2) + " " + Parts.of(List.of(), 3));
```
**Output**:
```
[[1, 2], [3, 4], [5]] []
```

> "`Math.min` for the last part, and a copy, because `subList` is only a view. I use this for `IN` lists that would be too long for the database."

**3 — "Three services are called one after another, each takes 100 milliseconds. How do you make it faster?"**

```java
static String call(String s) { try { Thread.sleep(100); } catch (InterruptedException e) { } return s; }
long t = System.nanoTime();
try (var pool = Executors.newVirtualThreadPerTaskExecutor()) {
    var a = CompletableFuture.supplyAsync(() -> call("patient"), pool);
    var b = CompletableFuture.supplyAsync(() -> call("beds"), pool);
    var c = CompletableFuture.supplyAsync(() -> call("bills"), pool);
    System.out.println(Stream.of(a, b, c).map(CompletableFuture::join).collect(Collectors.joining(", ")));
}
System.out.println("under 250 ms instead of 300: " + ((System.nanoTime() - t) / 1_000_000 < 250));
```
**Output**:
```
patient, beds, bills
under 250 ms instead of 300: true
```

> "At the same time, if they do not need each other. The slowest one then determines the time. Each call gets a timeout, and for each one I decide whether the page works without it."

**4 — "How do you make sure that a bean is only created in the test environment?"**

> "With `@Profile("test")`, or with `@ConditionalOnProperty` if a single setting should decide. In tests themselves, `@TestConfiguration` is better, because it does not get into the real application at all."

**5 — "Show the salary of each person and the difference from the best-paid person of the department."**

```sql
SELECT name, dept_id, salary, MAX(salary) OVER (PARTITION BY dept_id) - salary AS difference
FROM employees WHERE dept_id IS NOT NULL ORDER BY dept_id, salary DESC, id;
```
**Result**:

|  name  | dept_id | salary | difference |
|--------|---------|--------|------------|
| Asha   | 1       | 120000 | 0          |
| Bilal  | 1       | 90000  | 30000      |
| Chitra | 1       | 90000  | 30000      |
| Esha   | 2       | 75000  | 0          |
| Dev    | 2       | 70000  | 5000       |
| Farhan | 3       | 85000  | 0          |
| Gita   | 3       | 60000  | 25000      |

> "A window function, because I need each single row **and** a value for the group. With `GROUP BY`, the names would be gone."

**6 — "Which months had higher sales than the average month?"**

```sql
WITH m AS (SELECT SUBSTR(sale_date, 1, 7) AS month, SUM(amount) AS total FROM sales GROUP BY SUBSTR(sale_date, 1, 7))
SELECT month, total FROM m WHERE total > (SELECT AVG(total) FROM m);
```
**Result**:

|  month  | total |
|---------|-------|
| 2024-02 | 450   |

> "The CTE is used twice: once for the rows and once for the average. That is exactly when it is worth it."

> [!TIP]
> **From Your Project**: questions 13 to 15 are the best places for a short example of your own. One sentence is enough: "We had exactly this on the patient list." But only if it is true. Otherwise: "I know this from an exercise."

---

## 5. Round 3: Coding

For each problem: 2 minutes for questions and examples, 2 minutes for the idea, 8 minutes for the code, 3 minutes for testing.

### 5.1 Problem 1: Merge Overlapping Appointments

*"You get a list of appointments with start and end. Merge all that overlap."*

**First ask:**

- Are the appointments sorted? *(No.)*
- Is 9–10 and 10–11 an overlap? *(Yes, merge them.)*
- Can the list be empty? *(Yes.)*

**Example, before the code**: `[9–11] [13–14] [10–12]` becomes `[9–12] [13–14]`.

**Say the idea**: "I sort by the start. Then only the last merged appointment can overlap with the next one. If the next one starts before the end, I extend. Otherwise I begin a new one."

```java
record Slot(int start, int end) { public String toString() { return start + "–" + end; } }
class Merger {
    static List<Slot> merge(List<Slot> in) {
        // do not change the input
        var sorted = in.stream().sorted(Comparator.comparingInt(Slot::start)).toList();
        var out = new ArrayList<Slot>();
        for (Slot s : sorted) {
            if (!out.isEmpty() && s.start() <= out.getLast().end())
                out.set(out.size() - 1, new Slot(out.getLast().start(), Math.max(out.getLast().end(), s.end())));
            else out.add(s);
        }
        return out;
    }
}
System.out.println(Merger.merge(List.of(new Slot(13, 14), new Slot(9, 11), new Slot(10, 12))));
System.out.println(Merger.merge(List.of(new Slot(9, 17), new Slot(10, 11))) + " contained");
System.out.println(Merger.merge(List.of(new Slot(9, 10), new Slot(10, 11))) + " touching");
System.out.println(Merger.merge(List.of()) + " empty");
```
**Output**:
```
[9–12, 13–14]
[9–17] contained
[9–11] touching
[] empty
```

**Cost**: sorting O(n log n), then one pass O(n). Memory O(n) for the result.

**The most common mistake** is to forget `Math.max`. With 9–17 and 10–11, the end would then be 11:

```java
int[][] a = {{9, 17}, {10, 11}};
int[] last = a[0].clone();
last[1] = a[1][1];                                       // ❌ without Math.max
System.out.println("wrong end: " + last[1] + ", right end: " + Math.max(a[0][1], a[1][1]));
```
**Output**:
```
wrong end: 11, right end: 17
```

**If there is time left**, the interviewer extends the task: "How many rooms do you need at least?"

```java
class Rooms {
    static int min(int[][] slots) {
        int[] start = Arrays.stream(slots).mapToInt(s -> s[0]).sorted().toArray(),
                end = Arrays.stream(slots).mapToInt(s -> s[1]).sorted().toArray();
        int rooms = 0, e = 0;
        for (int s : start) { if (s < end[e]) rooms++; else e++; }  // nobody has left yet → one more room
        return rooms;
    }
}
System.out.println(Rooms.min(new int[][]{{9, 11}, {10, 12}, {11, 13}, {10, 11}}) + " "
        + Rooms.min(new int[][]{{9, 10}, {10, 11}}));
```
**Output**:
```
3 1
```

### 5.2 Problem 2: Sections With the Sum k

*"You get an array of numbers and a value k. How many continuous sections have the sum k?"*

**First ask:**

- Are there negative numbers? *(Yes – and this excludes the sliding window.)*
- May sections overlap? *(Yes, all are counted.)*

**Begin with the simple solution** and name its cost: "Two loops, all start and end points, O(n²). I can improve this."

**Say the better idea**: "I add up as I go along. If the sum up to here is *s*, I need a place where the sum was *s − k*. The section between them is then exactly *k*. I count in a map how often each sum has occurred."

```java
class Sections {
    static int slow(int[] a, int k) {
        int n = 0;
        for (int i = 0; i < a.length; i++) {
            int s = 0;
            for (int j = i; j < a.length; j++) { s += a[j]; if (s == k) n++; }
        }
        return n;
    }
    static int fast(int[] a, int k) {
        var seen = new HashMap<Integer, Integer>(); seen.put(0, 1);                       // the empty beginning
        int sum = 0, n = 0;
        for (int x : a) { sum += x; n += seen.getOrDefault(sum - k, 0); seen.merge(sum, 1, Integer::sum); }
        return n;
    }
}
System.out.println(Sections.fast(new int[]{1, 2, 3, -3, 3}, 3) + " " + Sections.fast(new int[]{0, 0}, 0)
        + " " + Sections.fast(new int[]{}, 1));
var r = new Random(7); boolean same = true;
for (int t = 0; t < 2000; t++) {
    int[] a = r.ints(8, -3, 4).toArray();
    int k = r.nextInt(5) - 2;
    same &= Sections.slow(a, k) == Sections.fast(a, k);
}
System.out.println("2000 random arrays, both solutions agree: " + same);
```
**Output**:
```
5 3 0
2000 random arrays, both solutions agree: true
```

**Cost**: O(n) time, O(n) memory.

**Trace it by hand** for `1 2 3 -3 3` and `k = 3`. This table is worth more to the interviewer than a second explanation:

| x | sum | needed (sum − 3) | how often seen | hits so far |
|---|---|---|---|---|
| 1 | 1 | −2 | 0 | 0 |
| 2 | 3 | 0 | 1 | 1 |
| 3 | 6 | 3 | 1 | 2 |
| −3 | 3 | 0 | 1 | 3 |
| 3 | 6 | 3 | 2 | 5 |

**Two typical mistakes**: the entry `(0, 1)` at the beginning is missing, so sections from index 0 are not counted. Or the sum is put into the map **before** the search, and then with `k = 0` each place finds itself.

**Points for round 3** (per problem): ☐ asked questions · ☐ own example · ☐ said the idea before the code · ☐ correct code · ☐ tested an edge case · ☐ named the cost.

### 5.3 The Pool: Ten More Problems

Pick two for each further practice interview. Set the timer to 15 minutes each and write without the help of the IDE.

**Pool 1: Two Sum**

*Task*: Return the indexes of two numbers that add up to the target.

*Ask first*: Is there always exactly one solution? May I use the same element twice?

*Idea*: For each number, ask the map whether the missing part has already been seen.

```java
class P {
    static int[] twoSum(int[] a, int t) {
        var m = new HashMap<Integer, Integer>();
        for (int i = 0; i < a.length; i++) {
            Integer j = m.get(t - a[i]);
            if (j != null) return new int[]{j, i};
            m.put(a[i], i);
        }
        return new int[0];
    }
}
System.out.println(Arrays.toString(P.twoSum(new int[]{3, 2, 4}, 6)) + " "
        + Arrays.toString(P.twoSum(new int[]{3, 3}, 6)) + " " + Arrays.toString(P.twoSum(new int[]{1}, 2)));
```
**Output**:
```
[1, 2] [0, 1] []
```

*Cost*: O(n) time, O(n) memory · *Trap*: Putting the number in before searching: 3 + 3 = 6 would find itself

**Pool 2: Reverse a linked list**

*Task*: Turn the direction of all pointers.

*Ask first*: Singly linked? In place?

*Idea*: Three pointers: previous, current, next.

```java
class Node {
    int v;
    Node next;
    Node(int v, Node n) { this.v = v; next = n; }
    public String toString() { return v + (next == null ? "" : "→" + next); }
}
class P {
    static Node reverse(Node h) {
        Node prev = null;
        while (h != null) { Node next = h.next; h.next = prev; prev = h; h = next; }
        return prev;
    }
}
System.out.println(P.reverse(new Node(1, new Node(2, new Node(3, null)))) + " " + P.reverse(null) + " "
        + P.reverse(new Node(1, null)));
```
**Output**:
```
3→2→1 null 1
```

*Cost*: O(n) time, O(1) memory · *Trap*: Overwriting `h.next` before the rest has been saved

**Pool 3: Balanced parentheses**

*Task*: Is every bracket closed in the right order?

*Ask first*: Which kinds? What about other characters?

*Idea*: Put the expected closing bracket on the stack.

```java
class P {
    static boolean ok(String s) {
        var st = new ArrayDeque<Character>();
        for (char c : s.toCharArray()) {
            switch (c) {
                case '(' -> st.push(')');
                case '[' -> st.push(']');
                case '{' -> st.push('}');
                case ')', ']', '}' -> { if (st.isEmpty() || st.pop() != c) return false; }
                default -> { }
            }
        }
        return st.isEmpty();
    }
}
for (String s : List.of("{[()]}", "([)]", "((", ")", "a(b)c", ""))
    System.out.print("'" + s + "' " + P.ok(s) + "  ");
System.out.println();
```
**Output**:
```
'{[()]}' true  '([)]' false  '((' false  ')' false  'a(b)c' true  '' true  
```

*Cost*: O(n) time and memory · *Trap*: Forgetting `isEmpty()` at the end: `((` would be correct

**Pool 4: Kth largest element**

*Task*: Find the kth largest number without sorting everything.

*Ask first*: Do duplicates count? Is k always valid?

*Idea*: A min-heap with k elements. The smallest in it is the answer.

```java
class P {
    static int kth(int[] a, int k) {
        var h = new PriorityQueue<Integer>();
        for (int x : a) { h.add(x); if (h.size() > k) h.poll(); }
        return h.peek();
    }
}
System.out.println(P.kth(new int[]{3, 2, 1, 5, 6, 4}, 2) + " " + P.kth(new int[]{5, 5, 4}, 2) + " "
        + P.kth(new int[]{7}, 1));
```
**Output**:
```
5 5 7
```

*Cost*: O(n log k) time, O(k) memory · *Trap*: A max-heap with all elements works too, but needs more memory

**Pool 5: First occurrence with binary search**

*Task*: Sorted array with duplicates: the first index of the target, otherwise −1.

*Ask first*: Sorted ascending? What if it is missing?

*Idea*: If there is a hit, remember it and continue to search on the left.

```java
class P {
    static int first(int[] a, int t) {
        int lo = 0, hi = a.length - 1, r = -1;
        while (lo <= hi) {
            int m = lo + (hi - lo) / 2;
            if (a[m] >= t) { if (a[m] == t) r = m; hi = m - 1; } else lo = m + 1;
        }
        return r;
    }
}
int[] a = {1, 2, 2, 2, 5};
System.out.println(P.first(a, 2) + " " + P.first(a, 5) + " " + P.first(a, 3) + " " + P.first(new int[]{}, 1));
```
**Output**:
```
1 4 -1 -1
```

*Cost*: O(log n) time, O(1) memory · *Trap*: Going back step by step after a hit: with only equal numbers, this is O(n)

**Pool 6: Level order of a binary tree**

*Task*: Return the values level by level.

*Ask first*: One list per level or one for all?

*Idea*: A queue. Its size at the beginning of a round is the width of the level.

```java
record Tree(int v, Tree l, Tree r) { Tree(int v) { this(v, null, null); } }
class P {
    static List<List<Integer>> levels(Tree root) {
        var out = new ArrayList<List<Integer>>();
        if (root == null) return out;
        var q = new ArrayDeque<Tree>(List.of(root));
        while (!q.isEmpty()) {
            var level = new ArrayList<Integer>();
            for (int n = q.size(); n > 0; n--) {
                Tree t = q.poll();
                level.add(t.v());
                if (t.l() != null) q.add(t.l());
                if (t.r() != null) q.add(t.r());
            }
            out.add(level);
        }
        return out;
    }
}
System.out.println(P.levels(new Tree(1, new Tree(2, new Tree(4), null), new Tree(3))) + " " + P.levels(null));
```
**Output**:
```
[[1], [2, 3], [4]] []
```

*Cost*: O(n) time, O(width) memory · *Trap*: Using `i < q.size()` in the loop, although the queue grows

**Pool 7: Cycle in a linked list**

*Task*: Does the list have a loop?

*Ask first*: May I use additional memory?

*Idea*: Two pointers, one twice as fast. In a loop, the fast one catches up with the slow one.

```java
class Node { Node next; }
class P {
    static boolean cycle(Node h) {
        Node slow = h, fast = h;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) return true;
        }
        return false;
    }
}
Node a = new Node(), b = new Node(), c = new Node(); a.next = b; b.next = c;
System.out.print(P.cycle(a) + " "); c.next = b; System.out.println(P.cycle(a) + " " + P.cycle(null));
```
**Output**:
```
false true false
```

*Cost*: O(n) time, O(1) memory · *Trap*: Comparing values instead of references

**Pool 8: Maximum subarray sum**

*Task*: Largest sum of a continuous section.

*Ask first*: May the section be empty? Are there only negative numbers?

*Idea*: At each number: continue the section, or start again here.

```java
class P {
    static int max(int[] a) {
        int here = a[0], best = a[0];
        for (int i = 1; i < a.length; i++) { here = Math.max(a[i], here + a[i]); best = Math.max(best, here); }
        return best;
    }
}
System.out.println(P.max(new int[]{-2, 1, -3, 4, -1, 2, 1, -5, 4}) + " " + P.max(new int[]{-3, -1, -2}));
```
**Output**:
```
6 -1
```

*Cost*: O(n) time, O(1) memory · *Trap*: Starting with 0: with only negative numbers, the result would be 0

**Pool 9: Merge two sorted arrays**

*Task*: The second array should go into the free places at the end of the first one.

*Ask first*: Is there enough space? In place?

*Idea*: From behind, because there is space there and nothing is overwritten.

```java
class P {
    static void merge(int[] a, int m, int[] b, int n) {
        int i = m - 1, j = n - 1, k = m + n - 1;
        while (j >= 0) a[k--] = i >= 0 && a[i] > b[j] ? a[i--] : b[j--];
    }
}
int[] a = {1, 3, 5, 0, 0}; P.merge(a, 3, new int[]{2, 6}, 2); int[] e = {0}; P.merge(e, 0, new int[]{1}, 1);
System.out.println(Arrays.toString(a) + " " + Arrays.toString(e));
```
**Output**:
```
[1, 2, 3, 5, 6] [1]
```

*Cost*: O(m + n) time, O(1) memory · *Trap*: Checking only `j >= 0` without `i >= 0`, when the first array is used up

**Pool 10: Longest substring without repetition**

*Task*: Length of the longest section in which no character occurs twice.

*Ask first*: Upper and lower case different? Any characters?

*Idea*: A window. The map knows the last position of each character. If there is a repetition, the start jumps behind it.

```java
class P {
    static int longest(String s) {
        var last = new HashMap<Character, Integer>();
        int best = 0, start = 0;
        for (int i = 0; i < s.length(); i++) {
            Integer p = last.put(s.charAt(i), i);
            if (p != null) start = Math.max(start, p + 1);
            best = Math.max(best, i - start + 1);
        }
        return best;
    }
}
System.out.println(P.longest("abcabcbb") + " " + P.longest("abba") + " " + P.longest("bbbb") + " "
        + P.longest(""));
```
**Output**:
```
3 2 1 0
```

*Cost*: O(n) time, O(alphabet) memory · *Trap*: Without `Math.max`, the start jumps back: `abba` would give 3

### 5.4 When You Get Stuck

| Situation | Say this |
|---|---|
| No idea at all | "I start with the simple solution, so that we have something correct." |
| An idea, but unsure | "I would like to try it with a small example before I write it." |
| A bug that you cannot see | "I go through it line by line with the input 1, 2." |
| Forgotten a method name | "I call it `getOrDefault` here. I would look up the exact name." |
| The interviewer gives a hint | "Thank you, so you mean …" – and use it. A hint is an offer, not a deduction |
| Time is running out | "The code is missing the case of the empty list. I would check it here." |

### 5.5 A Coding Round, Word for Word

This is what a good round sounds like, including a mistake. *"Find the first character that occurs only once."*

> **Interviewer**: You get a text. Return the first character that occurs only once.
>
> **You**: Are upper and lower case different? And what do I return if there is none?
>
> **Interviewer**: Different. You decide the second one.
>
> **You**: Then I return an empty `Optional`, so that the caller has to think about it. An example: with "swiss", it is the "w".
>
> **Interviewer**: Right.
>
> **You**: The simple way: for each character, search the whole text. That is O(n²). Better: count once, then go through a second time and take the first with the number 1. That is O(n).
>
> **Interviewer**: Write the second one.
>
> **You**: I take a `HashMap` for counting. *(writes)* Then I go through the map and take the first entry with 1. … One moment. A `HashMap` has no guaranteed order. I must go through the **text**, not the map.
>
> **Interviewer**: Good. Is there another way?
>
> **You**: With a `LinkedHashMap`, going through the map would also work.
>
> **Interviewer**: Test it, please.
>
> **You**: "swiss": s three times, w once, i once. In the text: s no, w yes. Then "aabb" gives empty, and the empty text too.

```java
class First {
    static Optional<Character> once(String s) {
        var n = new HashMap<Character, Integer>();
        for (char c : s.toCharArray()) n.merge(c, 1, Integer::sum);
        // through the text, because it has the order
        for (char c : s.toCharArray()) if (n.get(c) == 1) return Optional.of(c);
        return Optional.empty();
    }
}
System.out.println(First.once("swiss") + " " + First.once("aabb") + " " + First.once(""));
```
**Output**:
```
Optional[w] Optional.empty Optional.empty
```

**What was good here?** Two short questions, an own example, both solutions with the cost, and the mistake was found **by thinking aloud**. The correction made a better impression than a perfect solution in silence.

---

## 6. Round 4: Design

### 6.1 "Explain Three Patterns That You Have Really Used"

One pattern = three sentences: **Which problem? – What did I do? – What did it bring?**

| Pattern | Honest version for a Spring project |
|---|---|
| Strategy | "The rules for calculating overtime are different for each location. Each rule is a class with the same interface, and a map chooses. A new location means a new class, and the old ones stay untouched." |
| Observer | "After a discharge, several things must happen. The service publishes an event, and the listeners do their work after the commit. The service does not know them." |
| Proxy | "I did not write it myself, but I use it every day: `@Transactional`. Knowing this helped me when a call within the class had no transaction." |

> [!IMPORTANT]
> These are model texts. Only use examples from your own code. One pattern that you really used beats three that you read about.

The first one as code, as you would write it on the board:

```java
interface OvertimeRule { String location(); double hours(double worked); }
record Standard() implements OvertimeRule {
    public String location() { return "A"; }
    public double hours(double w) { return Math.max(0, w - 8); }
}
record WithBuffer() implements OvertimeRule {
    public String location() { return "B"; }
    public double hours(double w) { return w <= 8.5 ? 0 : w - 8; }
}
class Overtime {
    private final Map<String, OvertimeRule> rules;
    // Spring injects the list
    Overtime(List<OvertimeRule> all) {
        rules = all.stream().collect(Collectors.toMap(OvertimeRule::location, r -> r));
    }
    double of(String location, double worked) {
        return Optional.ofNullable(rules.get(location))
                .orElseThrow(() -> new IllegalArgumentException("no rule for " + location)).hours(worked);
    }
}
var o = new Overtime(List.of(new Standard(), new WithBuffer()));
System.out.println(o.of("A", 8.4) > 0 ? "A counts 8.4 h" : "A does not");
System.out.println(o.of("B", 8.4) > 0 ? "B counts 8.4 h" : "B does not count 8.4 h");
System.out.println(o.of("B", 10));
```
**Output**:
```
A counts 8.4 h
B does not count 8.4 h
2.0
```

> **Interviewer**: Why not a `switch`?
>
> **You**: With two rules, a `switch` is fine. We had more, and each one had its own tests. When the third one came, I would have changed.
>
> **Interviewer**: What is the disadvantage of your solution?
>
> **You**: You can no longer see all rules in one place. And if somebody forgets to register one, you only notice at runtime. Therefore the clear exception.

### 6.2 "Which SOLID Principle Is Most Important?"

There is no right answer, but there is a reasoned one:

> "For me, the first one: one reason to change. Most of the difficult classes I have seen had grown because it was convenient to add something. When I describe a class and need the word *and*, I look at whether it should be two."

A before and after that fits on a board:

```java
class Before {                                             // three reasons to change: rule, format, sending
    String discharge(String name, int days) {
        int bill = days * 1000;
        String text = "Bill for " + name + ": " + bill;
        return "mail: " + text;
    }
}
class Billing {
    int bill(int days) { if (days < 0) throw new IllegalArgumentException("days"); return days * 1000; }
}
class Letter { String text(String name, int amount) { return "Bill for " + name + ": " + amount; } }
interface Sender { String send(String text); }
record Discharge(Billing billing, Letter letter, Sender sender) {
    String run(String name, int days) { return sender.send(letter.text(name, billing.bill(days))); }
}
System.out.println(new Before().discharge("Asha", 3));
// the sender can be exchanged, also in the test
System.out.println(new Discharge(new Billing(), new Letter(), t -> "sms: " + t).run("Asha", 3));
```
**Output**:
```
mail: Bill for Asha: 3000
sms: Bill for Asha: 3000
```

> **Interviewer**: Is that not too much for three lines?
>
> **You**: For three lines, yes. I would divide it when the rule becomes more complicated or a second way of sending comes. The principle says where to cut, not when.

### 6.3 "A System That Reminds Patients of Appointments"

**Ten minutes, seven steps.** First the questions:

- How many appointments per day? *(100,000)*
- Which channels? *(SMS and e-mail)*
- When? *(24 hours before; ten minutes earlier or later does not matter)*
- What must never happen? *(Two reminders, or one for a cancelled appointment)*

**Calculate:**

```java
int perDay = 100_000, hours = 10;
System.out.printf("average %.1f per second, peak (three times) %.0f per second%n",
        perDay / (hours * 3600.0), perDay / (hours * 3600.0) * 3);
System.out.println("a job every 5 minutes handles about " + perDay / (hours * 12) + " reminders");
```
**Output**:
```
average 2.8 per second, peak (three times) 8 per second
a job every 5 minutes handles about 833 reminders
```

"This is little. One application and one database are enough. The difficulty is not the amount but the reliability."

**Draw:**

```
 Appointment  ──► ┌───────────────┐  every 5 min   ┌───────────┐        ┌────────┐      ┌──────────────┐
 service          │ appointments  │ ◄───────────── │ Scheduler │ ─────► │ Queue  │ ───► │ Sender (2×)  │ ──► SMS / mail provider
                  │ reminders     │   which are    └───────────┘        └───┬────┘      └──────┬───────┘
                  └───────▲───────┘   due?                                  │ after 5 failures │
                          │                                             ┌───▼────┐             │
                          └──────────────── status SENT ────────────────│  DLQ   │─────────────┘
                                                                        └────────┘
```

**The core is the table**, with a unique key against double sending:

```sql
CREATE TABLE reminders(appointment_id INT, channel TEXT, due_at TEXT, status TEXT DEFAULT 'OPEN', UNIQUE(appointment_id, channel));
INSERT INTO reminders(appointment_id, channel, due_at) VALUES (1, 'SMS', '09:00'), (2, 'SMS', '09:05'), (3, 'SMS', '12:00');
INSERT OR IGNORE INTO reminders(appointment_id, channel, due_at) VALUES (1, 'SMS', '09:00');       -- the job ran twice
UPDATE reminders SET status = 'CANCELLED' WHERE appointment_id = 2;                               -- appointment cancelled
SELECT appointment_id, due_at, status FROM reminders WHERE status = 'OPEN' AND due_at <= '09:10';
```
**Result**:

| appointment_id | due_at | status |
|----------------|--------|--------|
| 1              | 09:00  | OPEN   |

**The most important detail is claiming the work.** Two schedulers may run at the same time, but only one may win:

```java
class Table {
    private final Map<Integer, String> status = new ConcurrentHashMap<>(Map.of(1, "OPEN", 2, "OPEN", 3, "OPEN"));
    // like UPDATE … WHERE id = ? AND status = 'OPEN' → 1 row or 0
    boolean claim(int id) { return status.replace(id, "OPEN", "SENDING"); }
}
var table = new Table(); var sent = new ConcurrentLinkedQueue<Integer>();
Runnable scheduler = () -> { for (int id = 1; id <= 3; id++) if (table.claim(id)) sent.add(id); };
var a = new Thread(scheduler); var b = new Thread(scheduler); a.start(); b.start(); a.join(); b.join();
System.out.println("sent: " + new TreeSet<>(sent) + ", messages: " + sent.size());
```
**Output**:
```
sent: [1, 2, 3], messages: 3
```

**Prepare for these questions:**

> **Interviewer**: The sender crashes after sending, before it saves the status. What happens?
>
> **You**: Then I do not know whether the message went out. Exactly once cannot be guaranteed here. If the provider accepts an ID of my own, I send the same one again, and it recognizes the duplicate. Otherwise we must decide: rather one too many or one too few. For a reminder, I would take one too many.
>
> **Interviewer**: The SMS provider is down for an hour.
>
> **You**: The messages stay in the queue. A circuit breaker prevents constant attempts. Before sending, I check whether the appointment is still in the future.
>
> **Interviewer**: What do you monitor?
>
> **You**: The number of reminders that are due but not sent, and the length of the queue. An alarm if something is more than 30 minutes late.
>
> **Interviewer**: What about data protection?
>
> **You**: As little as possible in the text: date and place, no department and no diagnosis. "Appointment in cardiology" already says something about the health.

**Points for 6.3**: ☐ asked questions first · ☐ calculated · ☐ drawing with a data flow · ☐ double sending solved · ☐ failure of the provider · ☐ named a limit yourself.

### 6.4 The Pool: Ten Design Questions

**Design 1: Singleton, thread-safe**

> Best as an enum: the JVM guarantees one instance, also with reflection and serialization. If it should be created lazily, the holder class. Double-checked locking also works, but only with `volatile`. In Spring, I need none of this, because a bean is a singleton in the container anyway.

```java
class Lazy {
    private static volatile Lazy instance;
    static int created;
    private Lazy() { created++; }
    static Lazy get() {
        Lazy l = instance;
        if (l == null) synchronized (Lazy.class) { l = instance; if (l == null) instance = l = new Lazy(); }
        return l;
    }
}
var set = ConcurrentHashMap.<Lazy>newKeySet();
try (var pool = Executors.newFixedThreadPool(16)) {
    for (int i = 0; i < 1000; i++) pool.submit(() -> set.add(Lazy.get()));
}
System.out.println(set.size() + " instance, created " + Lazy.created + " time");
```
**Output**:
```
1 instance, created 1 time
```

*Next question*: "Why is a singleton problematic in tests?" → "It keeps its state from one test to the next, and I cannot exchange it."

**Design 2: Factory or Abstract Factory**

> A factory creates **one** product, and the caller only knows the interface. An abstract factory creates a **family** that fits together, for example connection, statement and dialect for one database.

```java
interface Button { String draw(); } interface Menu { String open(); }
interface Ui { Button button(); Menu menu(); }  // abstract factory: a family
class Web implements Ui {
    public Button button() { return () -> "<button>"; }
    public Menu menu() { return () -> "<nav>"; }
}
class Text implements Ui {
    public Button button() { return () -> "[OK]"; }
    public Menu menu() { return () -> "1) Open"; }
}
Function<String, Ui> factory = s -> s.equals("web") ? new Web() : new Text();  // simple factory: one decision
for (String s : List.of("web", "text")) {
    Ui ui = factory.apply(s);
    System.out.print(ui.button().draw() + " " + ui.menu().open() + "   ");
}
System.out.println();
```
**Output**:
```
<button> <nav>   [OK] 1) Open   
```

**Design 3: Observer with a real example**

> One object reports a change, and others react without it knowing them. In Spring, these are `ApplicationEventPublisher` and `@EventListener`. For example: after a discharge, billing and housekeeping are informed. Watch out for the transaction: the mail should only go out after the commit, therefore `@TransactionalEventListener`.

*Next question*: "What is the difference from a message broker?" → "Spring events stay in one process and are lost in a crash. A broker keeps them and reaches other services."

**Design 4: Strategy in Java itself**

> `Comparator` is the best-known example: `sort` contains the algorithm, and I hand in the way of comparing. With lambdas, a strategy often needs no class of its own.

```java
var names = new ArrayList<>(List.of("ravi", "Asha", "Jo"));
Map<String, Comparator<String>> by = new LinkedHashMap<>();
by.put("natural", Comparator.naturalOrder());
by.put("ignore case", String.CASE_INSENSITIVE_ORDER);
by.put("length", Comparator.comparingInt(String::length));
by.forEach((k, c) -> { names.sort(c); System.out.print(k + " " + names + "  "); });
System.out.println();
```
**Output**:
```
natural [Asha, Jo, ravi]  ignore case [Asha, Jo, ravi]  length [Jo, Asha, ravi]  
```

**Design 5: SOLID in one minute**

> S: one reason to change. O: new behaviour through new classes. L: a subclass keeps the promises of the superclass. I: several small interfaces. D: business logic depends on interfaces, not on details.

| Letter | Violation that you see quickly |
|---|---|
| S | Class name with *Manager* or *Util*, ten dependencies |
| O | The same `switch` in several places |
| L | `throw new UnsupportedOperationException()` |
| I | Empty methods in the implementation |
| D | `new SmtpClient()` in a service |

*Next question*: "Which one does Spring help with most?" → "With D. The container hands in the implementation."

**Design 6: DRY**

> Every piece of knowledge has one place. It is about **knowledge**, not about similar lines. Two rules that happen to look the same today may stay separate, because they change for different reasons. I combine at the third repetition, not at the second.

*Next question*: "An example of too much DRY?" → "A method with five `boolean` parameters, because three callers wanted almost the same."

**Design 7: Architecture of a URL shortener**

> Writing: check the address, create an ID, encode it in Base62, save. Reading: first the cache, then the database, then 302. There are about a hundred reads per write, so the cache is the most important part.

```
 Client ─► Load balancer ─► App (3×, stateless) ─► Cache (code → url)
                                  │                    │ miss
                                  ▼                    ▼
                            ID generator          Database + replica
```

| Decision | Alternative | Why |
|---|---|---|
| 302 | 301 | With 301 the browser remembers the target, and there are no statistics |
| Counter + Base62 | Hash of the address | No collisions, but codes can be guessed |
| Cache-aside | Everything in the cache | Few links get most of the clicks |

**Design 8: Caching and cache-aside**

> The application asks the cache first. If the value is missing, it reads from the database and puts it in the cache with an expiry time. When changing: write the database, then **delete** the entry. The price is that the data can be old for a short time.

```java
class Patients {
    final Map<Integer, String> db = new HashMap<>(Map.of(1, "ICU")), cache = new HashMap<>(); int reads;
    String ward(int id) { return cache.computeIfAbsent(id, i -> { reads++; return db.get(i); }); }
    void move(int id, String w) { db.put(id, w); cache.remove(id); }  // delete, do not update
}
var p = new Patients();
p.ward(1);
p.ward(1);
System.out.print(p.reads + " read; ");
p.move(1, "OPD");
System.out.println(p.ward(1) + ", " + p.reads + " reads");
```
**Output**:
```
1 read; OPD, 2 reads
```

*Next question*: "What must not go into a cache?" → "Data that must be correct at every moment, such as whether a bed is free when it is assigned."

**Design 9: Load balancing**

> Distributes requests over several instances and takes out broken ones by a health check. Layer 4 only sees addresses and ports, layer 7 sees HTTP and can decide by path.

```java
var servers = List.of("A", "B", "C");
var turn = new AtomicInteger();
var open = new TreeMap<>(Map.of("A", 5, "B", 1, "C", 3));
System.out.println("round robin: " + IntStream.range(0, 5)
        .mapToObj(i -> servers.get(turn.getAndIncrement() % 3)).toList());
System.out.println("least connections: " + Collections.min(open.entrySet(), Map.Entry.comparingByValue())
        .getKey());
System.out.println("by client: " + Stream.of("10.0.0.1", "10.0.0.2", "10.0.0.1")
        .map(ip -> servers.get(Math.floorMod(ip.hashCode(), 3))).toList());
```
**Output**:
```
round robin: [A, B, C, A, B]
least connections: B
by client: [C, A, C]
```

| Method | Good for |
|---|---|
| Round robin | Similar servers, similar requests |
| Least connections | Requests of very different length |
| By client (hash) | Caches or sessions per server |
| Weighted | Servers of different strength |

**Design 10: CAP theorem**

> In a distributed system, the network can break. Then I must decide: do I refuse the answer so that nothing wrong is said (CP), or do I answer with what I know (AP)? As long as the network works, I can have both. For a booking, I would choose consistency. For a list of articles, availability.

*Next question*: "And a single SQL Server?" → "Then there is no partition between copies. CAP only becomes a question with several nodes."

---

## 7. Round 5: HR

Listen to your recording. For each question, there is a model, what the HR person writes down, and the usual follow-up question.

### 7.1 "Why Do You Want to Change?"

> "I have learned a lot at Cognizant, especially how a large application is operated over years. In my current project, the technology is fixed, and that is right for the customer. I would like to work more on the design of new services. Your position describes exactly this."

| Written down | Because of |
|---|---|
| ✅ Positive, no complaint | "I have learned a lot" |
| ✅ A reason that lies in the future | "I would like to …" |
| ✅ Refers to us | "Your position …" |

**Follow-up**: "And if your employer offers you the same?" → "`____`. *(For example: 'It is not mainly about the salary. The project would still be the same.')*"

### 7.2 "A Situation That Was Really Difficult"

Not technically difficult (that was round 1), but **between people** or under pressure. The structure stays STAR:

> *(S)* "Two days before a release, the client found that a form did not fit the new regulation. *(T)* I was responsible for the module. *(A)* I first asked what was mandatory from day one, and what could come later. There were two fields. I discussed with the tester which cases we needed to repeat, and I told the project lead in the evening what would be finished and what would not. *(R)* The two fields were there on the release day, the rest came two weeks later. Since then, I ask about the mandatory minimum at the beginning."

*An invented example. Use your own story from Day 24.*

**Follow-up**: "What did you find hardest?" → A feeling is allowed here: "Saying in the evening that not everything would be finished."

### 7.3 "How Do You Deal With Criticism?"

> "I ask for an example first, because then I can change something. In a review, somebody wrote that my methods were too long. At first I was annoyed. Then I looked at it again the next day, and it was true. Today I divide them before the review."

| ❌ | Why |
|---|---|
| "I have no problem with criticism." | A statement without proof |
| "My boss was often unfair." | Conflict from the past |
| "I always accept everything." | No opinion of your own |

### 7.4 "Salary and Notice Period?"

Two sentences, then silence:

> "For this position and with my experience, I imagine a fixed salary between `____` and `____`. My notice period is `____` days, and I could start on `____` at the earliest."

**If they answer "That is above our budget"**:

> **HR**: That is above what we planned.
>
> **You**: Thank you for saying it openly. What range did you plan?
>
> **HR**: Around `____`.
>
> **You**: That is less than I had in mind. How is the rest made up – a variable part, a review after six months, further training?
>
> **HR**: There is a review after a year.
>
> **You**: Then I would like to see the complete offer in writing and think about it for two days. Is that all right?

What works here: no immediate yes, no immediate no, a question instead of a justification. The details are in Day 23, section 4.

### 7.5 "Do You Have Any Questions for Us?"

Choose three that you really want to know:

| Question | What you learn from it |
|---|---|
| "What should the new person have achieved after six months?" | Whether the task is clear |
| "How does a change get from the ticket to production?" | Tests, reviews, automation |
| "What annoys the team most at the moment?" | Honesty, old problems |
| "Why is the position open?" | Growth or people leaving |
| "How do you decide on technical questions?" | How much say you have |
| "What are the next steps?" | Always as the last question |

### 7.6 The Whole HR Round as a Dialogue

> **HR**: How did the technical part go for you?
>
> **You**: Good, I think. The design question was interesting. With the second coding problem, I needed a hint, but then it went quickly.
>
> **HR**: What did you like most in your last project?
>
> **You**: That the users were close by. When a nurse says that a page now opens immediately, you know why you did it.
>
> **HR**: And what did you like least?
>
> **You**: The long time until a release. I understand the reason in a hospital. With more automatic tests, it became a little better.
>
> **HR**: Are you talking to other companies?
>
> **You**: Yes, with `____`. *(Only true information, and no names necessary.)* Your position fits best with what I want to do, because `____`.
>
> **HR**: When could you decide?
>
> **You**: If I have the offer in writing, within `____` days.
>
> **HR**: Is there anything we should know?
>
> **You**: I have a holiday booked from `____` to `____`. Otherwise nothing.

**Notice**: honest about the hint, a criticism with understanding, no pressure with other offers, and practical matters **before** the contract instead of after it.

### 7.7 Points for Rounds 1, 4 and 5

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| Answer in the first sentence | Never | Sometimes | Always |
| Concrete example | None | General | With my part and result |
| Length | Over 3 min | Up to 2 min | 60–90 s |
| Tone about others | Negative | Neutral | Appreciative |
| Own questions | None | From the internet | Fit the conversation |

8 to 10 points: ready. 5 to 7: practise the two weakest once more aloud. Below 5: write the stories down again tomorrow, in key words.

---

## 8. Evaluation of All Three Interviews

### 8.1 Bring the Results Together

Take the scorecards of Day 25, Day 26 and today. Enter the points in percent:

| Topic | Interview 1 | Interview 2 | Interview 3 | Trend | ⭐ |
|---|---|---|---|---|---|
| OOP, strings, exceptions | `____` | – | `____` | | |
| Collections, generics | `____` | – | `____` | | |
| Threads | `____` | – | `____` | | |
| Java 8+ | `____` | – | `____` | | |
| Spring core, Boot | – | `____` | `____` | | |
| REST, security | – | `____` | `____` | | |
| JPA, transactions | – | `____` | `____` | | |
| Microservices | – | `____` | `____` | | |
| SQL | – | `____` | `____` | | |
| Coding | `____` | – | `____` | | |
| Design | – | – | `____` | | |
| Introduction, project, HR | – | – | `____` | | |

**What is urgent?** Not the topic with the fewest points, but the one with the largest **effect**: how often is it asked, times how much is missing.

```java
// asked: 1 rarely, 2 often, 3 almost always
record Topic(String name, int percent, int asked) { int effect() { return (100 - percent) * asked; } }
// example values
var topics = List.of(new Topic("SQL windows", 55, 3), new Topic("Threads", 50, 2),
        new Topic("Patterns", 40, 1), new Topic("Transactions", 70, 3), new Topic("Collections", 90, 3));
topics.stream().sorted(Comparator.comparingInt(Topic::effect).reversed())
        .forEach(t -> System.out.printf("%-13s %3d %%  effect %d%n", t.name(), t.percent(), t.effect()));
```
**Output**:
```
SQL windows    55 %  effect 135
Threads        50 %  effect 100
Transactions   70 %  effect 90
Patterns       40 %  effect 60
Collections    90 %  effect 30
```

In this example, *Patterns* has the fewest points, but it is in last place but one. Two hours of SQL bring more.

### 8.2 Three Kinds of Gaps

| Kind | How to recognize it | What helps |
|---|---|---|
| **Knowledge** | "I did not know that" | Read the section, then explain it aloud without the text |
| **Retrieval** | "I knew it, but it did not come to me" | Do not read! Ask yourself again after 1 hour, tonight and tomorrow |
| **Presentation** | Known, but confused or too long | Record the answer three times, each time in 60 seconds |

Most people treat every gap as a knowledge gap and read again. For the second and third kinds, this hardly helps.

### 8.3 One Page per Gap

At most **three** topics. For each one, fill in a page like this by hand:

```
 TOPIC   ______________________________     kind: knowledge / retrieval / presentation

 The question I failed:       _______________________________________________

 The answer in ONE sentence:  _______________________________________________

 A drawing or five lines of code:

 The trap:                    _______________________________________________

 My example from the project: _______________________________________________

 Tested again:   after 1 hour ☐     tonight ☐     tomorrow morning ☐
```

**A filled-in example** (topic *`REQUIRES_NEW`*):

| Field | Content |
|---|---|
| Question I failed | "Order fails, but the log entry should be kept. How?" |
| One sentence | "The log runs in its own transaction, which is committed independently of the outer one" |
| Code | `@Transactional(propagation = REQUIRES_NEW)` on a method of **another** bean |
| Trap | It needs a second connection from the pool; with a full pool, everything waits |
| Example | `____` |

**A second example** (topic *`COUNT` with an outer join*):

| Field | Content |
|---|---|
| Question I failed | "Number of employees per department, including empty departments" |
| One sentence | "Count a column of the right-hand table, not the row, because the empty department also has one row" |
| Code | `LEFT JOIN employees e … COUNT(e.id)` |
| Trap | A condition for `e` in the `WHERE` turns it into an inner join again |
| Example | `____` |

### 8.4 Your Four Own Pages

Now take the pages that you wrote on Day 28, 30 minutes each. **Do not read them through**, but do this:

| Page | Cover it and … | Finished when |
|---|---|---|
| Java | draw the `HashMap`, the six thread states, the path of a task through the pool | Three drawings without looking |
| Spring | say the bean life cycle, seven propagation types, five cases without `@Transactional` | Without a pause |
| SQL | write a join with a group, top n per group, running total, recursive CTE | Four queries without a mistake |
| Design | one sentence for each pattern of your project, five letters with an example | Under five minutes |

Add at most five words per page. If a page is full, delete what you now know for certain.

### 8.5 Listen to Yourself: the Same Question, Three Levels

Compare your recording with these three answers to *"How does `@Transactional` work?"*

**Level 1 — knows the term (1 point)**

> "You write `@Transactional` above the method, and then everything is in a transaction, and if there is an error, it is rolled back."

**Level 2 — knows how (3 points)**

> "Spring puts a proxy in front of my bean. The proxy opens the transaction before the method and commits afterwards. With an unchecked exception, it rolls back."

**Level 3 — knows why and where it ends (4 points)**

> "Spring puts a proxy in front of my bean, which opens and closes the transaction. Two things follow from this. A call within the class has no transaction, because it does not go through the proxy. And with a checked exception, it is committed, unless I set `rollbackFor`. I once looked for exactly this for a long time."

The step from level 1 to level 2 is **knowledge**. The step from 2 to 3 is the word **"therefore"**: name one consequence of the way it works.

**Count these in ten minutes of your recording:**

| What | Good | Mine |
|---|---|---|
| "Um", "actually", "somehow" | Under 15 | `____` |
| Longest pause without an announcement | Under 8 seconds | `____` |
| Answers with an example | More than half | `____` |
| Answers with "therefore" or "the disadvantage is" | At least 5 | `____` |
| Interviewer interrupted | 0 | `____` |

### 8.6 The Three Interviews as One Picture

```java
// example values, 0 = not asked
var results = new LinkedHashMap<String, int[]>();
results.put("Collections", new int[]{60, 0, 85});
results.put("Spring", new int[]{0, 55, 70});
results.put("SQL", new int[]{0, 65, 60});
results.forEach((topic, p) -> {
    int[] asked = Arrays.stream(p).filter(x -> x > 0).toArray(); int change = asked[asked.length - 1] - asked[0];
    System.out.printf("%-12s %-10s %3d %%  %s%n", topic, "█".repeat(asked[asked.length - 1] / 10),
            asked[asked.length - 1], change > 5 ? "better by " + change : change < 0 ? "worse by "
            + -change + " → look at it today" : "the same");
});
```
**Output**:
```
Collections  ████████    85 %  better by 25
Spring       ███████     70 %  better by 15
SQL          ██████      60 %  worse by 5 → look at it today
```

A topic that gets **worse** is usually a retrieval gap: you once knew it, but have not repeated it. That is good news, because 20 minutes are enough.

---

## 9. Speed Run: The 80 Most Important Questions

45 seconds per question = 60 minutes. Cover the key words. Tick only if the answer came **immediately**. The column *Day* tells you where to look it up.

**Core Java (1–15)**

| # | Question | Key words | Day | ☐ |
|---|---|---|---|---|
| 1 | 4 pillars of OOP | Encapsulation, inheritance, polymorphism, abstraction – with one example each | 1 | ☐ |
| 2 | `HashMap` internally | Hash → bucket → list → tree from 8 entries and 64 buckets; doubles at 75 % | 4 | ☐ |
| 3 | `==`, `equals`, `hashCode` | Reference, content; equal objects → equal hash code | 3 | ☐ |
| 4 | `String` immutable, pool | Sharing, safe hash, threads; literals in the pool, `new` outside | 2 | ☐ |
| 5 | `ArrayList` or `LinkedList` | Array and index – nodes; `ArrayList` almost always | 4 | ☐ |
| 6 | `Comparable` or `Comparator` | One natural order inside – many outside | 4 | ☐ |
| 7 | Checked or unchecked | Compiler demands handling – `RuntimeException` and `Error` not | 3 | ☐ |
| 8 | `final`, `finally`, `finalize` | Unchangeable – always runs – outdated cleanup | 3 | ☐ |
| 9 | 6 thread states | NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED | 6 | ☐ |
| 10 | `synchronized`, `volatile`, `ReentrantLock` | Lock + visibility – only visibility – lock with `tryLock` and fairness | 6 | ☐ |
| 11 | Deadlock | Circle of waiting; fixed order or `tryLock` | 6 | ☐ |
| 12 | `ConcurrentHashMap` or `Hashtable` | Locks per bucket – one lock for everything | 5 | ☐ |
| 13 | Type erasure, PECS | Types only at compile time; producer `extends`, consumer `super` | 5 | ☐ |
| 14 | Fail-fast or fail-safe | `ConcurrentModificationException` – works on a copy or weakly consistent | 4 | ☐ |
| 15 | Garbage collection | Reachable from the GC roots; young and old; G1 with regions | 1 | ☐ |

**Java 8+ (16–25)**

| # | Question | Key words | Day | ☐ |
|---|---|---|---|---|
| 16 | Functional interface | One abstract method; `Function`, `Predicate`, `Consumer`, `Supplier`, `UnaryOperator`, `BinaryOperator`, `Bi…` | 8 | ☐ |
| 17 | Lambda or anonymous class | `this` is outside, no state, only one method | 8 | ☐ |
| 18 | Intermediate or terminal | `filter map flatMap sorted distinct` – `collect forEach reduce count findFirst` | 8 | ☐ |
| 19 | `map` or `flatMap` | 1:1 – 1:n and flat | 8 | ☐ |
| 20 | `groupingBy` or `partitioningBy` | Any keys – always `true` and `false` | 8 | ☐ |
| 21 | Parallel streams | Lots of data, pure calculation, no shared state | 8 | ☐ |
| 22 | `Optional` | Return value; `map`, `orElseGet`, `orElseThrow`; not as a field, no `get` | 9 | ☐ |
| 23 | `orElse` or `orElseGet` | Always calculated – only when empty | 9 | ☐ |
| 24 | `CompletableFuture` | `supplyAsync` → `thenApply` → `exceptionally` | 7 | ☐ |
| 25 | Java 9, 11, 17, 21 | `List.of`, modules – `strip`, HTTP client – records, sealed – virtual threads, pattern `switch` | 10 | ☐ |

**Spring Boot (26–40)**

| # | Question | Key words | Day | ☐ |
|---|---|---|---|---|
| 26 | IoC and DI | Container creates; constructor injection because of `final` and tests | 13 | ☐ |
| 27 | `@Component`, `@Service`, `@Repository` | The same technically; `@Repository` translates exceptions | 13 | ☐ |
| 28 | Bean life cycle | Create → inject → aware → before → `@PostConstruct` → after (proxy) → use → `@PreDestroy` | 13 | ☐ |
| 29 | 6 scopes | singleton, prototype, request, session, application, websocket; `ObjectProvider` | 13 | ☐ |
| 30 | Auto-configuration | `AutoConfiguration.imports` + `@Conditional…`; own beans win | 14 | ☐ |
| 31 | `@RestController` or `@Controller` | Body as JSON – name of a view | 14 | ☐ |
| 32 | Path, param, body | `/patients/7` – `?ward=ICU` – JSON | 14 | ☐ |
| 33 | Global error handling | `@RestControllerAdvice` + `@ExceptionHandler`, `ProblemDetail` | 14 | ☐ |
| 34 | Propagation | REQUIRED joins, REQUIRES_NEW new, NESTED savepoint | 15 | ☐ |
| 35 | Isolation, rollback | From the database; rollback only for unchecked | 15 | ☐ |
| 36 | LAZY, EAGER, N+1 | `…ToOne` EAGER, `…ToMany` LAZY; `JOIN FETCH`, graph, batch, DTO | 15 | ☐ |
| 37 | JWT login | Login → token signed → header → filter checks → context | 16 | ☐ |
| 38 | AOP | Proxy; `@Around` with `proceed()`; `@Transactional` is exactly that | 13 | ☐ |
| 39 | Filter or interceptor | Servlet container – Spring MVC; filter outside | 14 | ☐ |
| 40 | Testing | `@WebMvcTest` + MockMvc, `@MockBean` (from 3.4 on `@MockitoBean`) | 16 | ☐ |

**Microservices (41–48)**

| # | Question | Key words | Day | ☐ |
|---|---|---|---|---|
| 41 | Monolith or microservices | Simple, one transaction – independent, but distributed | 17 | ☐ |
| 42 | API gateway | Routing, login, limits, one address | 17 | ☐ |
| 43 | Service discovery | Register, heartbeat, ask, call | 17 | ☐ |
| 44 | Circuit breaker | Closed → open → half-open; fallback | 17 | ☐ |
| 45 | Sync or async | Answer needed immediately – or event and decoupled | 17 | ☐ |
| 46 | Saga | Choreography (events) or orchestration (central); compensation | 18 | ☐ |
| 47 | 12 factors | Three groups, see Day 28, section 6 | 17 | ☐ |
| 48 | Docker | Dockerfile → image → container; compose for several | 18 | ☐ |

**SQL (49–68)**

| # | Question | Key words | Day | ☐ |
|---|---|---|---|---|
| 49 | Joins | Both – all left – all – every combination | 11 | ☐ |
| 50 | `WHERE` or `HAVING` | Before – after grouping | 11 | ☐ |
| 51 | `ROW_NUMBER`, `RANK`, `DENSE_RANK` | 1234 – 1224 – 1223 | 12 | ☐ |
| 52 | 2nd highest salary, 3 ways | See 9.1 | 11 | ☐ |
| 53 | nth per department | See 9.1 | 12 | ☐ |
| 54 | More than the manager | See 9.1 | 11 | ☐ |
| 55 | Running total | See 9.1 | 12 | ☐ |
| 56 | Duplicates | See 9.1 | 11 | ☐ |
| 57 | `LEAD`, `LAG` | Next – previous row in the window | 12 | ☐ |
| 58 | CTE | Readable, usable several times, recursive | 12 | ☐ |
| 59 | Index types | Table itself – extra – several columns – all columns needed | 12 | ☐ |
| 60 | When to use an index | Large table, selective, `WHERE`/`JOIN`; not with many writes or few values | 12 | ☐ |
| 61 | ACID | All or nothing, rules, undisturbed, permanent | 12 | ☐ |
| 62 | Isolation levels | Uncommitted, committed, repeatable, serializable | 12 | ☐ |
| 63 | Procedure or function | `EXEC`, may change – in the query, only returns | 12 | ☐ |
| 64 | `DELETE`, `TRUNCATE`, `DROP` | Rows – all rows – table | 11 | ☐ |
| 65 | 1NF, 2NF, 3NF | Single values – whole key – only the key | 12 | ☐ |
| 66 | Denormalization | Deliberate copy for frequent reading | 12 | ☐ |
| 67 | Deadlock in SQL | Same order, short transactions, index, repeat | 12 | ☐ |
| 68 | Scan or seek | Read everything – jump to it | 12 | ☐ |

**Patterns and architecture (69–80)**

| # | Question | Key words | Day | ☐ |
|---|---|---|---|---|
| 69 | 5 singletons | Eager, synchronized, double-checked, holder, enum – enum is best | 21 | ☐ |
| 70 | Factory Method | Decide in one place which class | 21 | ☐ |
| 71 | Builder | Many optional values; Lombok `@Builder` | 21 | ☐ |
| 72 | Observer | Spring events | 21 | ☐ |
| 73 | Strategy | `Comparator` | 21 | ☐ |
| 74 | Decorator | `new BufferedInputStream(new FileInputStream(…))` | 21 | ☐ |
| 75 | Template Method | Fixed process; `JdbcTemplate` in the variant with callbacks | 21 | ☐ |
| 76 | SOLID | One example of your own each | 22 | ☐ |
| 77 | DRY, KISS, YAGNI | Knowledge once, simple, only what is needed now | 22 | ☐ |
| 78 | Layers | Controller → service → repository, only downwards | 22 | ☐ |
| 79 | CAP | If the network breaks: consistent or available | 22 | ☐ |
| 80 | URL shortener | Counter + Base62, cache, 302 | 22 | ☐ |

### 9.1 The Queries From Questions 52 to 56

Write these five from memory and compare only afterwards:

**52. Second highest salary, three ways**

```sql
SELECT MAX(salary) AS a FROM employees WHERE salary < (SELECT MAX(salary) FROM employees);
SELECT DISTINCT salary AS b FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
SELECT DISTINCT salary AS c FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS n FROM employees) t WHERE n = 2;
```
**Result**:

|   a   |
|-------|
| 90000 |

|   b   |
|-------|
| 90000 |

|   c   |
|-------|
| 90000 |

SQL Server: `ORDER BY salary DESC OFFSET 1 ROWS FETCH NEXT 1 ROWS ONLY`. The first version returns `NULL` if there is no second one, the others return no row.

**53. Nth salary per department (here n = 2)**

```sql
SELECT DISTINCT dept_id, salary FROM (SELECT dept_id, salary, DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS n FROM employees WHERE dept_id IS NOT NULL) t
WHERE n = 2 ORDER BY dept_id;
```
**Result**:

| dept_id | salary |
|---------|--------|
| 1       | 90000  |
| 2       | 70000  |
| 3       | 60000  |

**54. Employees who earn more than their manager**

```sql
SELECT e.name, e.salary, m.name AS manager, m.salary AS manager_salary FROM employees e JOIN employees m ON m.id = e.manager_id WHERE e.salary > m.salary;
```
**Result**:

| name | salary | manager | manager_salary |
|------|--------|---------|----------------|
| Esha | 75000  | Dev     | 70000          |

For Asha, the join finds no manager. This row is missing from the result, and that is right here.

**55. Running total**

```sql
SELECT sale_date, region, amount, SUM(amount) OVER (PARTITION BY region ORDER BY sale_date ROWS UNBOUNDED PRECEDING) AS so_far FROM sales ORDER BY region, sale_date;
```
**Result**:

| sale_date  | region | amount | so_far |
|------------|--------|--------|--------|
| 2024-01-05 | North  | 100    | 100    |
| 2024-02-03 | North  | 150    | 250    |
| 2024-02-18 | North  | 250    | 500    |
| 2024-03-15 | North  | 50     | 550    |
| 2024-01-20 | South  | 200    | 200    |
| 2024-02-03 | South  | 50     | 250    |
| 2024-03-09 | South  | 300    | 550    |

**56. Find duplicates, and delete all but the first**

```sql
CREATE TABLE mails(id INT PRIMARY KEY, email TEXT);
INSERT INTO mails VALUES (1,'a@x.example'), (2,'b@x.example'), (3,'a@x.example'), (4,'a@x.example');
SELECT email, COUNT(*) AS n FROM mails GROUP BY email HAVING COUNT(*) > 1;
DELETE FROM mails WHERE id NOT IN (SELECT MIN(id) FROM mails GROUP BY email);
SELECT * FROM mails;
```
**Result**:

|    email    | n |
|-------------|---|
| a@x.example | 3 |

| id |    email    |
|----|-------------|
| 1  | a@x.example |
| 2  | b@x.example |

First run the `DELETE` as a `SELECT`, and in a transaction.

### 9.2 Result of the Speed Run

| Ticks | Meaning | Tomorrow |
|---|---|---|
| 70–80 | Ready | Only introduction and project |
| 55–69 | Good | 30 minutes for the open questions, no more |
| Below 55 | Fundamentals are there, retrieval is missing | The same list again in the morning, only the open ones |

---

## 10. Common Mistakes

### Mistake 1: Starting to Write Immediately

The interviewer sees typing, but no thinking.

> **Interviewer**: Find the duplicate in this array.
>
> **You**: Is there exactly one? And may I change the array?
>
> **Interviewer**: Exactly one. Please do not change it.
>
> **You**: Then I go through once and put each number in a set. The first one that is already in there is the answer.

✅ First two questions, an example, and the idea in one sentence.

### Mistake 2: Long Silence While Coding

✅ Say **what** you are deciding: "I use a map here, because I search for each element." Nobody expects a commentary on every line.

### Mistake 3: Not Testing the Own Code

✅ Go through it with a small input, line by line, and then the empty one. Those who find their own bug make a better impression than those who had none.

### Mistake 4: Defending a Wrong Answer

> **Interviewer**: Are you sure that `HashMap` keeps the order?
>
> **You**: No, you are right. That is `LinkedHashMap`. With `HashMap`, the order is not guaranteed.

✅ Correct yourself in one sentence and go on.

### Mistake 5: Inventing When Something Is Unknown

✅ "I have not used that. I know that it solves the problem … I would start with the documentation and a small example." The next question is usually easier.

### Mistake 6: Taking a Bad Round Into the Next One

The interviewers of round 4 usually do not know how round 3 was. ✅ Stand up, drink, breathe out. New round, new page.

### Mistake 7: Answering More Than Was Asked

After 90 seconds, attention falls. ✅ Finish and offer: "I can go into more detail about the locks."

### Mistake 8: A Design Without Questions

✅ The first two minutes of every design belong to the questions: how many, how fast, what must never happen?

### Mistake 9: The Own Part Remains Unclear

"We" in every sentence. ✅ "We" for the project, "I" for the action.

### Mistake 10: Learning New Topics Today

✅ Today, only what was missing in the three interviews. A new framework the evening before pushes out what you already know.

---

## 11. Interview Questions & Answers

These questions connect several topics, as in a last round. Answer aloud, then compare.

### Category A: Java in Practice (10 Questions)

---

**Q1 🟡: An application becomes slower every day until it is restarted. How do you proceed?**

**Answer**: That sounds like a memory leak. I look at the memory after each garbage collection: if it keeps rising, objects are being held. Then a heap dump (`jmap` or `-XX:+HeapDumpOnOutOfMemoryError`), and in the analysis tool the question of who is holding them. Typical causes: a static map without a limit, listeners that are never removed, `ThreadLocal` in a pool.

```java
class Cache<K, V> extends LinkedHashMap<K, V> {
    final int max;
    Cache(int m) { super(16, 0.75f, true); max = m; }
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> e) { return size() > max; }
}
var unlimited = new HashMap<Integer, String>(); var limited = new Cache<Integer, String>(100);
for (int i = 0; i < 10_000; i++) { unlimited.put(i, "x"); limited.put(i, "x"); }
System.out.println(unlimited.size() + " held, with a limit " + limited.size());
```
**Output**:
```
10000 held, with a limit 100
```

---

**Q2 🟡: The processor is at 100 percent. What do you do?**

**Answer**: Take several thread dumps with `jstack` a few seconds apart. The thread that is in the same method in all of them is suspicious. Typical: an endless loop, a bad regular expression, constant garbage collection.

---

**Q3 🟡: How do you read a stack trace?**

**Answer**: From the last *Caused by* upwards: that is the actual reason. Then the first line from my own package.

```java
class Repo { String load() { return ((String) null).trim(); } }
class Service {
    String get() {
        try {
            return new Repo().load();
        } catch (RuntimeException e) { throw new IllegalStateException("could not load the patient", e); }
    }
}
try {
    new Service().get();
} catch (IllegalStateException e) {
    Throwable t = e;
    while (t.getCause() != null) t = t.getCause();
    System.out.println(e.getMessage() + " ← " + t.getClass().getSimpleName() + " in "
            + t.getStackTrace()[0].getMethodName());
}
```
**Output**:
```
could not load the patient ← NullPointerException in load
```

---

**Q4 🟡: You get a method with 200 lines. How do you improve it?**

**Answer**: First tests that record today's behaviour. Then small steps: extract sections with good names, return early instead of nesting deeply, run the tests after each step. Behaviour and structure never in the same commit.

```java
class Rules {
    static String before(Integer age, boolean insured) {
        if (age != null) {
            if (age >= 0) { if (insured) { return "ok"; } else { return "pay"; } } else { return "invalid"; }
        } else { return "invalid"; }
    }
    static String after(Integer age, boolean insured) {
        if (age == null || age < 0) return "invalid";
        return insured ? "ok" : "pay";
    }
}
boolean same = true;
for (Integer a : Arrays.asList(null, -1, 0, 50))
    for (boolean i : new boolean[]{true, false}) same &= Rules.before(a, i).equals(Rules.after(a, i));
System.out.println("same behaviour: " + same);
```
**Output**:
```
same behaviour: true
```

---

**Q5 🔴: Two users change the same record. How do you prevent changes from being lost?**

**Answer**: With a version number. The update only succeeds if the version is still the one that was read. The second user gets a 409 and sees the new state. In JPA: `@Version`.

```java
record Row(String ward, int version) { }
var row = new AtomicReference<>(new Row("ER", 1));
BiFunction<String, Integer, Boolean> save = (ward, readVersion) -> {
    Row r = row.get();
    return r.version() == readVersion && row.compareAndSet(r, new Row(ward, readVersion + 1));
};
System.out.println(save.apply("ICU", 1) + " " + save.apply("OPD", 1) + " " + row.get());
```
**Output**:
```
true false Row[ward=ICU, version=2]
```

---

**Q6 🟡: How do you log well?**

**Answer**: With SLF4J and placeholders, one line per event, with an ID for searching. `ERROR` only if somebody has to act. Never passwords, tokens or patient data. Log an exception **or** pass it on, not both.

---

**Q7 🟡: How do you compare two amounts of money?**

**Answer**: `BigDecimal` from text, compared with `compareTo`. `equals` also looks at the number of decimal places.

```java
var a = new BigDecimal("10.0"); var b = new BigDecimal("10.00");
System.out.println(a.equals(b) + " " + (a.compareTo(b) == 0) + " " + (0.1 + 0.2 == 0.3) + " "
        + new BigDecimal("0.1").add(new BigDecimal("0.2")));
```
**Output**:
```
false true false 0.3
```

---

**Q8 🔴: How do you write a cache that calculates each value only once, even with many threads?**

**Answer**: With `ConcurrentHashMap` and a `CompletableFuture` as the value. The first thread puts in the future, all others wait for the same one.

```java
var calls = new AtomicInteger(); var cache = new ConcurrentHashMap<String, CompletableFuture<Integer>>();
Function<String, Integer> get = k -> {
    var mine = new CompletableFuture<Integer>();
    var old = cache.putIfAbsent(k, mine);
    if (old != null) return old.join();
    try { Thread.sleep(50); } catch (InterruptedException e) { }
    calls.incrementAndGet();
    mine.complete(k.length());
    return mine.join();
};
try (var pool = Executors.newFixedThreadPool(20)) {
    for (int i = 0; i < 20; i++) pool.submit(() -> get.apply("report"));
}
System.out.println("value " + get.apply("report") + ", calculated " + calls + " time");
```
**Output**:
```
value 6, calculated 1 time
```

In case of an error, the entry must be removed, otherwise it stays broken forever.

---

**Q9 🟡: How do you find out which change caused an error?**

**Answer**: First reproduce it reliably, best as a test. Then `git bisect`: it halves the commits between the last good and the first bad state. With 1,000 commits, about ten steps are enough.

```java
int bad = 734, lo = 1, hi = 1000, steps = 0;                       // the first bad commit, which we do not know
while (lo < hi) { int mid = (lo + hi) / 2; steps++; if (mid >= bad) hi = mid; else lo = mid + 1; }
System.out.println("commit " + lo + " after " + steps + " steps");
```
**Output**:
```
commit 734 after 10 steps
```

---

**Q10 🟡: What do you look for in a code review?**

**Answer**: First: does it do what the ticket demands, and is there a test? Then errors at the edges, transactions, security. Then readability. Formatting is done by a tool. I ask instead of ordering: "What happens here if the list is empty?"

### Category B: Spring in Practice (9 Questions)

---

**Q11 🟡: The application does not start: *required a bean of type … that could not be found*. What do you check?**

**Answer**: Is there an annotation on the class? Is the package below the main class? Is a profile or a condition not fulfilled? Is it an interface without an implementation? And in the test: does a slice such as `@WebMvcTest` leave out exactly this bean?

---

**Q12 🟡: How do you write a REST API that can be called twice safely?**

**Answer**: The client sends a key of its own. The server saves it with the result and returns the same answer the second time.

```java
@SpringBootApplication class App { }
@RestController class Payments {
    private final Map<String, String> done = new ConcurrentHashMap<>();
    private final AtomicInteger no = new AtomicInteger();
    @PostMapping("/payments") String pay(@RequestHeader("Idempotency-Key") String key) {
        return done.computeIfAbsent(key, k -> "receipt " + no.incrementAndGet());
    }
}
```
**Requests and responses**:
```http
POST /payments
Idempotency-Key: k1
→ 200 OK   text/plain;charset=UTF-8
receipt 1

POST /payments
Idempotency-Key: k1
→ 200 OK   text/plain;charset=UTF-8
receipt 1

POST /payments
Idempotency-Key: k2
→ 200 OK   text/plain;charset=UTF-8
receipt 2
```

---

**Q13 🟡: A test is green on your computer and red on the server. Why?**

**Answer**: Time zone or language, order of the tests, a shared database, fixed ports, dependence on the time. I make the cause visible: pass in the clock, own data for each test, and start the database in a container.

```java
Instant t = Instant.parse("2024-03-31T23:30:00Z");
System.out.println(LocalDate.ofInstant(t, ZoneId.of("UTC")) + " "
        + LocalDate.ofInstant(t, ZoneId.of("Asia/Kolkata")));
```
**Output**:
```
2024-03-31 2024-04-01
```

---

**Q14 🔴: The log entry should be kept, although the transaction fails. How?**

**Answer**: In another bean with `REQUIRES_NEW`. This transaction is committed independently of the outer one.

```java
@Service class Audit {
    @Autowired EntityManager em;
    @Transactional(propagation = Propagation.REQUIRES_NEW) public void log(String t) {
        em.persist(new Admission("audit: " + t));
    }
}
@Service class Desk {
    @Autowired EntityManager em;
    @Autowired Audit audit;
    @Transactional public void admit() {
        em.persist(new Patient("Asha", "ICU"));
        audit.log("attempt");
        throw new IllegalStateException();
    }
}
try { bean(Desk.class).admit(); } catch (IllegalStateException e) { }
tx("", () -> System.out.println("patients "
        + em.createQuery("select count(p) from Patient p", Long.class).getSingleResult() + ", audit "
        + em.createQuery("select a.reason from Admission a", String.class).getResultList()));
```
**Output**:
```
patients 0, audit [audit: attempt]
```

---

**Q15 🟡: How do you import 100,000 rows with JPA?**

**Answer**: In batches: `hibernate.jdbc.batch_size`, `flush()` and `clear()` every 50 to 100 rows, no `IDENTITY` key. For really large amounts, `JdbcTemplate.batchUpdate` or the import tool of the database is better.

---

**Q16 🟡: Where do passwords for the database belong?**

**Answer**: Not in the repository. In environment variables or in a secret store such as Vault. If one was committed by mistake, it must be **changed**. Deleting it is not enough, because it is still in the history.

---

**Q17 🟡: How do you limit the number of requests per user?**

**Answer**: Best at the gateway. In the application: a counter for each user and time window, and then 429 with `Retry-After`.

```java
@SpringBootApplication class App { }
@RestController class Api { private final Map<String, AtomicInteger> n = new ConcurrentHashMap<>();
    @GetMapping("/search") ResponseEntity<String> s(@RequestHeader("X-User") String u) {
        return n.computeIfAbsent(u, k -> new AtomicInteger()).incrementAndGet() > 2
                ? ResponseEntity.status(429).header("Retry-After", "60").body("too many") : ResponseEntity.ok("ok");
    }
    }
```
**Requests and responses**:
```http
GET /search
X-User: rao
→ 200 OK   text/plain;charset=UTF-8
ok

GET /search
X-User: rao
→ 200 OK   text/plain;charset=UTF-8
ok

GET /search
X-User: rao
→ 429 Too Many Requests   text/plain;charset=UTF-8
  retry-after: 60
too many

GET /search
X-User: mia
→ 200 OK   text/plain;charset=UTF-8
ok
```

---

**Q18 🔴: How would you take a first service out of a monolith?**

**Answer**: Choose a part with a clear border and few dependencies, for example notifications. First separate it inside the monolith, with an interface and its own tables. Then put it behind the gateway, redirect the traffic step by step, and only delete the old code when nothing uses it any more.

---

**Q19 🟡: What do you do if a library has a security gap?**

**Answer**: Check whether we use the affected part, then update to the corrected version. With Spring Boot, often only the version property. Run the tests, release. If there is no update: switch off the function or replace the library. A scanner in the build reports it automatically.

### Category C: SQL in Practice (9 Questions)

---

**Q20 🟡: The sum is too high after a join. Why?**

**Answer**: The join multiplies the rows. If a patient has two visits and three invoices, there are six rows. Solution: aggregate first, then join.

```sql
CREATE TABLE inv(patient_id INT, amount INT);
INSERT INTO inv VALUES (1, 100), (1, 200);
SELECT 'wrong' AS way, SUM(i.amount) AS total FROM visits v JOIN inv i ON i.patient_id = v.patient_id WHERE v.patient_id = 1
UNION ALL
SELECT 'right', SUM(amount) FROM inv WHERE patient_id = 1;
```
**Result**:

|  way  | total |
|-------|-------|
| wrong | 900   |
| right | 300   |

---

**Q21 🟡: Show for each patient only the last visit.**

**Answer**: `ROW_NUMBER` per patient, sorted descending by date, and take number 1.

```sql
SELECT name, ward, admitted FROM (SELECT p.name, v.ward, v.admitted, ROW_NUMBER() OVER (PARTITION BY p.id ORDER BY v.admitted DESC, v.id DESC) AS n
  FROM patients p JOIN visits v ON v.patient_id = p.id) t WHERE n = 1 ORDER BY name;
```
**Result**:

| name  | ward |  admitted  |
|-------|------|------------|
| Amit  | ER   | 2024-02-15 |
| Bina  | OPD  | 2024-03-05 |
| Carl  | ICU  | 2024-02-01 |
| Divya | OPD  | 2024-02-28 |

---

**Q22 🟡: Which departments have no employees?**

**Answer**: `LEFT JOIN` and look for `NULL` in the key of the right-hand table. Or `NOT EXISTS`.

```sql
SELECT d.name FROM departments d LEFT JOIN employees e ON e.dept_id = d.id WHERE e.id IS NULL;
```
**Result**:

| name  |
|-------|
| Legal |

---

**Q23 🔴: Which employees work on project 10 **and** on project 30?**

**Answer**: A row has only one project, so `project_id = 10 AND project_id = 30` never applies. Take both with `IN` and count: whoever has two different ones, has both. The principle is called relational division.

```sql
SELECT e.name FROM employees e JOIN assignments a ON a.emp_id = e.id
WHERE a.project_id IN (10, 30)
GROUP BY e.id, e.name HAVING COUNT(DISTINCT a.project_id) = 2;
```
**Result**:

| name  |
|-------|
| Bilal |

---

**Q24 🟡: Show all days of a week, including those without sales.**

**Answer**: Create the days with a recursive CTE and append the sales with a `LEFT JOIN`.

```sql
WITH RECURSIVE d(day) AS (SELECT '2024-02-01' UNION ALL SELECT DATE(day, '+1 day') FROM d WHERE day < '2024-02-05')
SELECT d.day, COALESCE(SUM(s.amount), 0) AS total FROM d LEFT JOIN sales s ON s.sale_date = d.day GROUP BY d.day ORDER BY d.day;
```
**Result**:

|    day     | total |
|------------|-------|
| 2024-02-01 | 0     |
| 2024-02-02 | 0     |
| 2024-02-03 | 200   |
| 2024-02-04 | 0     |
| 2024-02-05 | 0     |

---

**Q25 🟡: How do you change a column in a table with 100 million rows without interruption?**

**Answer**: In steps: add the new column (nullable), let the application write both, fill in the old rows in small batches, switch the reading, and remove the old column later. Each step can be undone.

---

**Q26 🟡: An `UPDATE` without `WHERE` was executed. What now?**

**Answer**: If the transaction is still open: `ROLLBACK`. Otherwise report it immediately, stop further changes, and restore the state from before from a backup into a separate database. To avoid it: first a `SELECT` with the same condition, then the `UPDATE` in a transaction, and look at the number of rows.

---

**Q27 🔴: The same query is fast in the morning and slow in the afternoon. What is possible?**

**Answer**: Locks by other transactions, a different execution plan because of other parameters or outdated statistics, a full cache in the morning, or simply more load. I compare the plans and look at the wait times.

---

**Q28 🟡: How do you swap two values in one statement?**

**Answer**: The right-hand sides all see the old state of the row. This is how the standard and most databases do it. MySQL evaluates from left to right, and there both columns would have the same value.

```sql
CREATE TABLE b(no INT, x TEXT, y TEXT);
INSERT INTO b VALUES (1, 'left', 'right');
UPDATE b SET x = y, y = x;
SELECT * FROM b;
```
**Result**:

| no |   x   |  y   |
|----|-------|------|
| 1  | right | left |

### Category D: Coding (10 Questions)

---

**Q29 🟢: How do you check whether two words are anagrams?**

**Answer**: Count the letters: plus for the first word, minus for the second. In the end, everything must be 0.

```java
BiPredicate<String, String> anagram = (a, b) -> {
    if (a.length() != b.length()) return false;
    int[] n = new int[128];
    for (int i = 0; i < a.length(); i++) { n[a.charAt(i)]++; n[b.charAt(i)]--; }
    return Arrays.stream(n).allMatch(x -> x == 0);
};
System.out.println(anagram.test("listen", "silent") + " " + anagram.test("aab", "abb"));
```
**Output**:
```
true false
```

---

**Q30 🟡: Product of all numbers except the own one, without division.**

**Answer**: Two passes: the product of everything on the left, then multiplied by everything on the right.

```java
int[] a = {1, 2, 3, 4}, r = new int[4]; int p = 1;
for (int i = 0; i < 4; i++) { r[i] = p; p *= a[i]; }
p = 1; for (int i = 3; i >= 0; i--) { r[i] *= p; p *= a[i]; }
System.out.println(Arrays.toString(r));
```
**Output**:
```
[24, 12, 8, 6]
```

---

**Q31 🟡: The most frequent k words of a text.**

**Answer**: Count in a map, then sort descending by number, and alphabetically in case of a tie.

```java
Map<String, Long> n = Arrays.stream("er icu er opd icu er lab".split(" "))
        .collect(Collectors.groupingBy(w -> w, Collectors.counting()));
System.out.println(n.entrySet().stream().sorted(Map.Entry.<String,
        Long>comparingByValue().reversed().thenComparing(Map.Entry.comparingByKey())).limit(2).toList());
```
**Output**:
```
[er=3, icu=2]
```

---

**Q32 🟡: Is a number happy? (Replace it by the sum of the squares of its digits until it is 1.)**

**Answer**: It is a hidden cycle problem: a set, or a slow and a fast pointer without additional memory.

```java
IntUnaryOperator next = n -> { int s = 0; for (; n > 0; n /= 10) s += (n % 10) * (n % 10); return s; };
for (int start : new int[]{19, 2}) {
    int slow = start, fast = next.applyAsInt(start);
    while (fast != 1 && slow != fast) {
        slow = next.applyAsInt(slow);
        fast = next.applyAsInt(next.applyAsInt(fast));
    }
    System.out.print(start + " " + (fast == 1) + "  ");
}
System.out.println();
```
**Output**:
```
19 true  2 false  
```

---

**Q33 🔴: Longest series of consecutive numbers in an unsorted array, in O(n).**

**Answer**: Everything into a set. Only begin to count where the predecessor is missing. So each number is visited at most twice.

```java
int[] a = {100, 4, 200, 1, 3, 2, 2};
var set = Arrays.stream(a).boxed().collect(Collectors.toSet());
int best = 0;
for (int x : set) if (!set.contains(x - 1)) {
    int e = x;
    while (set.contains(e + 1)) e++;
    best = Math.max(best, e - x + 1);
}
System.out.println(best);
```
**Output**:
```
4
```

---

**Q34 🟡: How many ways are there to climb n stairs with one or two steps?**

**Answer**: Fibonacci: the last step comes from n−1 or n−2. Two variables are enough.

```java
IntUnaryOperator ways = n -> {
    int a = 1, b = 1;
    for (int i = 2; i <= n; i++) { int c = a + b; a = b; b = c; }
    return b;
};
System.out.println(IntStream.rangeClosed(1, 6).map(ways).boxed().toList());
```
**Output**:
```
[1, 2, 3, 5, 8, 13]
```

---

**Q35 🟡: Rotate an array by k places to the right, without additional memory.**

**Answer**: Reverse everything, then the first k and the rest separately. First `k % n`, because k can be larger than the array.

```java
class R {
    static void rev(int[] a, int i, int j) { while (i < j) { int t = a[i]; a[i++] = a[j]; a[j--] = t; } }
    static int[] rotate(int[] a, int k) {
        if (a.length == 0) return a;
        k %= a.length;
        rev(a, 0, a.length - 1);
        rev(a, 0, k - 1);
        rev(a, k, a.length - 1);
        return a;
    }
}
System.out.println(Arrays.toString(R.rotate(new int[]{1, 2, 3, 4, 5}, 2)) + " "
        + Arrays.toString(R.rotate(new int[]{1, 2}, 5)) + " " + Arrays.toString(R.rotate(new int[]{}, 1)));
```
**Output**:
```
[4, 5, 1, 2, 3] [2, 1] []
```

---

**Q36 🔴: Implement a cache with `get` and `put` in O(1) that removes the entry not used for the longest time.**

**Answer**: `HashMap` for finding, doubly linked list for the order. With the JDK, `LinkedHashMap` with `accessOrder = true` is enough. I ask whether I may use it.

```java
class Lru { final int max; final LinkedHashMap<Integer,
        String> m = new LinkedHashMap<>(16, 0.75f, true); Lru(int n) { max = n; }
    String get(int k) { return m.get(k); }
    void put(int k, String v) { m.put(k, v); if (m.size() > max) m.remove(m.keySet().iterator().next()); }
    }
var c = new Lru(2); c.put(1, "a"); c.put(2, "b"); c.get(1); c.put(3, "c");
System.out.println(c.m.keySet() + " " + c.get(2));
```
**Output**:
```
[1, 3] null
```

---

**Q37 🟡: How do you recognize which technique fits?**

**Answer**: Sorted → binary search or two pointers. Continuous section → window or prefix sum. Seen before? → `HashMap`. The k largest → heap. Brackets, next larger → stack. Shortest path in equal steps → BFS. All combinations → backtracking.

---

**Q38 🟡: What is better: O(n) with a map or O(n log n) without additional memory?**

**Answer**: It depends on the amount. I name both and ask what is scarce. For normal amounts, I take the simpler solution.

### Category E: Design and Conversation (9 Questions)

---

**Q39 🟡: How do you design an API for a hospital's bed management?**

**Answer**: Resources as nouns: `GET /wards/7/beds?status=free`, `POST /admissions`, `PATCH /admissions/12`. Occupying a bed is an admission and not `POST /occupyBed`. A conflict gives 409. Reading and writing are separated by role.

---

**Q40 🔴: How do you guarantee that a bed is never given twice?**

**Answer**: The database guarantees it: a unique key on the bed for open admissions, or a conditional `UPDATE`. A check in Java alone is not enough with several instances. The application turns the error into an understandable 409.

---

**Q41 🟡: How do you decide between two technologies?**

**Answer**: Write down the requirements, not more than five criteria, and a small trial with the riskiest point. Then decide with the team and write down the reason. The best-known technology often wins, because operation costs more than development.

---

**Q42 🟡: Your manager wants a function by Friday, but it takes two weeks. What do you say?**

**Answer**: I do not say no, but show choices: "By Friday, the entry without the report is possible. The complete version takes until the 14th. What is more important to you?" And I say what it would cost to leave out the tests.

---

**Q43 🟡: What do you do if a colleague's code has a serious bug and they are on holiday?**

**Answer**: I look at how large the damage is. If it is urgent, I fix it with a test and a second person for the review, and leave them a short note. If not, it waits as a ticket. No comment about the person in the chat.

---

**Q44 🟡: How do you keep up to date?**

**Answer**: Honestly and concretely: "At the moment, I am going through `____`. Last month, I tried `____` in a small program." One real example is better than a list of ten blogs.

---

**Q45 🟡: How do you explain a technical problem to somebody without technical knowledge?**

**Answer**: With the effect, a comparison and a choice. "The page is slow because the program walks to the archive for each patient separately. We let it fetch all files at once. That takes two days." No terms such as N+1.

---

**Q46 🟢: How do you say that you do not know something?**

**Answer**: "I have not worked with that yet. From the name, I assume … Is that the right direction?" Short, without an excuse, with a thought.

---

**Q47 🔴: The interviewer says your design is wrong, but you think it is right. What do you do?**

**Answer**: Ask what case they have in mind. Often there is a requirement I did not know. If I still disagree: say the reason once, name the disadvantage of my solution, and offer the alternative. The aim is a good conversation, not being right.

### Category F: Predict the Output (10 Questions)

---

**Q48 🟡: Predict the output — changing a list inside a record:**
```java
record Team(String name, List<String> people) { }
var l = new ArrayList<>(List.of("Asha")); var t = new Team("IT", l); var u = new Team("IT", List.of("Asha"));
System.out.print(t.equals(u) + " "); l.add("Ravi"); System.out.println(t.equals(u) + " " + t.people().size());
```
**Answer**:
```
true false 2
```

A record only protects the reference. `List.copyOf` in the constructor would help.

---

**Q49 🔴: Predict the output — `switch` with patterns:**
```java
Function<Object, String> f = o -> switch (o) {
    case null -> "null";
    case Integer i when i > 10 -> "big";
    case Integer i -> "int " + i;
    case String s when s.isBlank() -> "blank";
    case CharSequence c -> "text " + c.length();
    default -> o.getClass().getSimpleName();
};
System.out.println(Stream.of(11, 10, " ", new StringBuilder("ab"), 'x', 2.0).map(f).toList() + " "
        + f.apply(null));
```
**Answer**:
```
[big, int 10, blank, text 2, Character, Double] null
```

From top to bottom, the first match wins. `StringBuilder` is a `CharSequence`, `Character` is not.

---

**Q50 🟡: Predict the output — nested `Optional` and stream:**
```java
System.out.println(Stream.of(Optional.of(1), Optional.<Integer>empty(), Optional.of(3))
        .flatMap(Optional::stream).mapToInt(x -> x).summaryStatistics().getAverage());
```
**Answer**:
```
2.0
```

The empty one disappears: (1 + 3) / 2.

---

**Q51 🔴: Predict the output — `finally` and a changed object:**
```java
class X {
    static StringBuilder a() { var s = new StringBuilder("a"); try { return s; } finally { s.append("b"); } }
    static String b() { String s = "a"; try { return s; } finally { s += "b"; } }
}
System.out.println(X.a() + " " + X.b());
```
**Answer**:
```
ab a
```

The reference is returned in both cases. The object behind it can still be changed, the text cannot.

---

**Q52 🟡: Predict the output — integer division and `char`:**
```java
System.out.println(7 / 2 * 2.0 + " " + 7 / 2.0 * 2 + " " + -7 / 2 + " " + -7 % 2 + " "
        + Math.floorMod(-7, 2) + " " + (char) ('a' + 1));
```
**Answer**:
```
6.0 7.0 -3 -1 1 b
```

`7 / 2` is calculated first and gives 3. Division cuts off towards 0.

---

**Q53 🟢: Predict the output — loop with a method reference:**
```java
var m = new TreeMap<String, Integer>(); for (String w : "b a b c a b".split(" ")) m.merge(w, 1, Integer::sum);
System.out.println(m + " " + m.firstKey() + " " + m.headMap("c") + " " + m.ceilingKey("bb"));
```
**Answer**:
```
{a=2, b=3, c=1} a {a=2, b=3} c
```

`headMap` is exclusive. The next key from `bb` on is `c`.

---

**Q54 🔴: Predict the output — wait or not?:**
```java
var pool = Executors.newSingleThreadExecutor(); var log = new ConcurrentLinkedQueue<String>();
var f = pool.submit(() -> { log.add("task"); throw new IllegalStateException("lost?"); });
pool.shutdown(); pool.awaitTermination(1, TimeUnit.SECONDS); log.add("done");
try { f.get(); } catch (ExecutionException e) { log.add(e.getCause().getMessage()); }
System.out.println(log);
```
**Answer**:
```
[task, done, lost?]
```

With `submit`, nobody sees the exception until `get()` is called. In real programs, it is often lost this way.

---

**Q55 🔴: Predict the output — three transactions:**
```java
@Service class In {
    @Autowired EntityManager em;
    @Transactional(propagation = Propagation.REQUIRES_NEW) public void a(String n, boolean fail) {
        em.persist(new Patient(n, "ER"));
        if (fail) throw new IllegalStateException();
    }
}
@Service class Out {
    @Autowired EntityManager em;
    @Autowired In in;
    @Transactional public void run() {
        em.persist(new Patient("outer", "ER"));
        in.a("one", false);
        try { in.a("two", true); } catch (IllegalStateException e) { }
    }
}
bean(Out.class).run();
tx("", () -> System.out.println(em.createQuery("select p.name from Patient p order by p.name",
        String.class).getResultList()));
```
**Answer**:
```
[one, outer]
```

With `REQUIRES_NEW`, the error only affects its own transaction. With `REQUIRED`, everything would be gone.

---

**Q56 🟡: Predict the output — `LEFT JOIN` and counting:**
```sql
SELECT p.name, COUNT(*) AS a, COUNT(v.id) AS b, COUNT(DISTINCT v.ward) AS c
FROM patients p LEFT JOIN visits v ON v.patient_id = p.id GROUP BY p.id, p.name ORDER BY p.id;
```
**Answer**:

| name  | a | b | c |
|-------|---|---|---|
| Amit  | 3 | 3 | 3 |
| Bina  | 2 | 2 | 2 |
| Carl  | 2 | 2 | 2 |
| Divya | 1 | 1 | 1 |
| Emil  | 1 | 0 | 0 |

Emil has no visit, but there is still one row for the join.

---

**Q57 🔴: Predict the output — `NOT` with `NULL`:**
```sql
SELECT (SELECT COUNT(*) FROM employees WHERE dept_id = 1) AS a,
       (SELECT COUNT(*) FROM employees WHERE NOT dept_id = 1) AS b,
       (SELECT COUNT(*) FROM employees) AS total;
```
**Answer**:

| a | b | total |
|---|---|-------|
| 3 | 4 | 8     |

3 and 4 are not 8: for Hari, both conditions are *unknown*.

---

> [!TIP]
> **Day 29 Completion Checklist** ✅
> - [ ] Did all five rounds without interruption and recorded them
> - [ ] Filled in the scorecard with the recording
> - [ ] Introduction between 1:45 and 2:15 minutes
> - [ ] In the STAR story, more than half of the time for the action
> - [ ] Merged the appointments with `Math.max` and an empty list
> - [ ] Solved the sections with the sum k in O(n) and traced it by hand
> - [ ] Solved at least four problems from the pool
> - [ ] Explained three patterns from my own code, each in three sentences
> - [ ] Asked questions before every design
> - [ ] Salary answer in two sentences, then silence
> - [ ] Brought together the results of all three interviews
> - [ ] Determined the kind of each gap: knowledge, retrieval or presentation
> - [ ] At most three pages for gaps
> - [ ] Went through my own four pages without reading them
> - [ ] Speed run with at least 55 of 80 ticks
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 30)**: Confidence Day — final introduction, project in 3 and 7 minutes, documents, company research and a calm evening 🚀
