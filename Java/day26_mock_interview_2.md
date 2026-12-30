# 📘 Day 26 — Mock Interview 2: Spring Boot, Microservices & SQL

**Duration**: ~5 hours (90 minutes interview, the rest is evaluation and closing gaps)
**Goal**: Answer 35 questions aloud, write SQL queries on paper and check them by hand, read unknown Spring code critically, and find out where your answers are only learned by heart.

---

## 📑 Table of Contents

1. [Rules and Time Plan](#1-rules-and-time-plan)
   - 1.1 The 90 Minutes · 1.2 SQL on Paper · 1.3 Points
2. [Question Sheet](#2-question-sheet)
   - 2.1 Part A: Spring Boot · 2.2 Part B: Microservices · 2.3 Part C: SQL · 2.4 The Tables
3. [Model Answers: Spring Boot](#3-model-answers-spring-boot) (questions 1–15)
4. [Model Answers: Microservices](#4-model-answers-microservices) (questions 16–20)
5. [Model Answers: SQL](#5-model-answers-sql) (questions 21–35)
6. [SQL on Paper: Eight More Tasks](#6-sql-on-paper-eight-more-tasks)
7. [Code Review Round: Spring](#7-code-review-round-spring)
8. [From Question to Conversation](#8-from-question-to-conversation)
9. [Evaluation and Gap Analysis](#9-evaluation-and-gap-analysis)
10. [Common Mistakes in This Interview (10)](#10-common-mistakes)
11. [Second Question Set & Answers (55+)](#11-interview-questions--answers)

> [!IMPORTANT]
> First do the interview with section 2 only. The answers begin in section 3.

> [!NOTE]
> The Java outputs come from running the code on Java 21 with Spring Boot 3.3 (security and test examples: Spring Boot 3.1) and MySQL. The SQL results were created with SQLite and the practice tables of Day 11. T-SQL that was not run is marked. In the database examples, `tx(name, …)` runs the code in one transaction and prints the SQL, and `bean(X.class)` gets a bean, as in Day 15.

---

## 1. Rules and Time Plan

The rules are the same as yesterday (Day 25, section 1): aloud, with a timer, recorded, nothing looked up, no question twice.

### 1.1 The 90 Minutes

| Minute | Part | What to do |
|---|---|---|
| 0–2 | Introduction | The 30-second version |
| 2–24 | Part A | Spring Boot, questions 1–15 |
| 24–32 | Part B | Microservices, questions 16–20 |
| 32–55 | Part C | SQL, questions 21–35, queries on paper |
| 55–60 | Break | |
| 60–85 | Part D | Two tasks from section 6 and one code review from section 7 |
| 85–90 | End | Two questions of your own |

```java
int[][] parts = {{75, 60, 75, 75, 90, 45, 75, 120, 75, 60, 120, 75, 75, 60, 45}, {75, 60, 75, 60, 90},
        {45, 75, 90, 45, 60, 75, 90, 75, 60, 60, 90, 120, 90, 75, 45}};
String[] names = {"Spring", "Microservices", "SQL"};
for (int i = 0; i < 3; i++) {
    int answer = Arrays.stream(parts[i]).sum(), think = 15 * parts[i].length;
    System.out.printf("%-14s %2d questions, %4.1f minutes%n", names[i], parts[i].length,
            (answer + think) / 60.0);
}
```
**Output**:
```
Spring         15 questions, 22.5 minutes
Microservices   5 questions,  7.3 minutes
SQL            15 questions, 22.0 minutes
```

### 1.2 SQL on Paper

In many interviews there is no editor. Work in this order:

```
 1. Repeat the task            "So per department, and with a tie I show both?"
 2. Which tables, which keys   write them down at the edge of the paper
 3. What is one result row?    "one row per department" → tells you the GROUP BY or PARTITION BY
 4. FROM and JOIN first        only then WHERE, then SELECT
 5. Test with two or three rows   by hand, also one with NULL
```

Step 3 is the most important one. Those who know what **one row** of the result means almost never write a wrong `GROUP BY`.

### 1.3 Points

Three points per question, as yesterday. For queries, the three points are:

| Point | Condition |
|---|---|
| 1 | The right tables are connected correctly |
| 1 | The result is correct for the example data |
| 1 | You spoke about ties, `NULL` or missing partners without being asked |

Small spelling mistakes do not cost points on paper. A forgotten join condition does.

---

## 2. Question Sheet

### 2.1 Part A: Spring Boot

| # | Question | Time | Points (0–3) |
|---|---|---|---|
| 1 | Spring IoC and the types of dependency injection | 75 s | ☐ |
| 2 | `@Component`, `@Service`, `@Repository`, `@Controller` | 60 s | ☐ |
| 3 | The bean life cycle | 75 s | ☐ |
| 4 | Bean scopes; a prototype in a singleton | 75 s | ☐ |
| 5 | How does auto-configuration work? | 90 s | ☐ |
| 6 | `@RestController` or `@Controller` | 45 s | ☐ |
| 7 | Global exception handling | 75 s | ☐ |
| 8 | `@Transactional`: propagation and isolation | 120 s | ☐ |
| 9 | The N+1 problem | 75 s | ☐ |
| 10 | `LAZY` or `EAGER`? | 60 s | ☐ |
| 11 | Spring Security and JWT | 120 s | ☐ |
| 12 | AOP and `@Around` | 75 s | ☐ |
| 13 | Testing a REST API | 75 s | ☐ |
| 14 | `@Cacheable`, `@CachePut`, `@CacheEvict` | 60 s | ☐ |
| 15 | `PUT` or `PATCH` | 45 s | ☐ |

### 2.2 Part B: Microservices

| # | Question | Time | Points (0–3) |
|---|---|---|---|
| 16 | Monolith or microservices: when not? | 75 s | ☐ |
| 17 | What does an API gateway do? | 60 s | ☐ |
| 18 | The circuit breaker and its states | 75 s | ☐ |
| 19 | Synchronous or asynchronous communication? | 60 s | ☐ |
| 20 | The saga pattern | 90 s | ☐ |

### 2.3 Part C: SQL

| # | Question | Time | Points (0–3) |
|---|---|---|---|
| 21 | `WHERE` or `HAVING` | 45 s | ☐ |
| 22 | All join types | 75 s | ☐ |
| 23 | Second highest salary: three ways | 90 s | ☐ |
| 24 | Employees who earn more than their manager | 45 s | ☐ |
| 25 | `ROW_NUMBER`, `RANK`, `DENSE_RANK` | 60 s | ☐ |
| 26 | The nth highest salary per department | 75 s | ☐ |
| 27 | CTE; recursive for an organization chart | 90 s | ☐ |
| 28 | Clustered and non-clustered index | 75 s | ☐ |
| 29 | What makes a query non-sargable? | 60 s | ☐ |
| 30 | The ACID properties | 60 s | ☐ |
| 31 | Isolation levels and dirty reads | 90 s | ☐ |
| 32 | A stored procedure with error handling | 120 s | ☐ |
| 33 | Normalization up to the third normal form | 90 s | ☐ |
| 34 | Deadlock in the database | 75 s | ☐ |
| 35 | `DELETE`, `TRUNCATE`, `DROP` | 45 s | ☐ |

### 2.4 The Tables

For the queries, use these tables. Look at them for one minute before you begin.

```sql
SELECT e.id, e.name, d.name AS department, m.name AS manager, e.salary, e.hire_date
FROM employees e
LEFT JOIN departments d ON d.id = e.dept_id
LEFT JOIN employees m ON m.id = e.manager_id
ORDER BY e.id;
```
**Result**:

| id |  name  | department | manager | salary | hire_date  |
|----|--------|------------|---------|--------|------------|
| 1  | Asha   | IT         | NULL    | 120000 | 2018-04-01 |
| 2  | Bilal  | IT         | Asha    | 90000  | 2019-07-15 |
| 3  | Chitra | IT         | Asha    | 90000  | 2021-01-10 |
| 4  | Dev    | HR         | Asha    | 70000  | 2017-03-20 |
| 5  | Esha   | HR         | Dev     | 75000  | 2022-08-01 |
| 6  | Farhan | Finance    | Asha    | 85000  | 2020-02-14 |
| 7  | Gita   | Finance    | Farhan  | 60000  | 2023-11-05 |
| 8  | Hari   | NULL       | Asha    | 50000  | 2024-02-20 |

```sql
SELECT v.id, p.name AS patient, v.ward, v.admitted, v.discharged, v.bill
FROM visits v JOIN patients p ON p.id = v.patient_id
ORDER BY v.id;
```
**Result**:

| id  | patient | ward |  admitted  | discharged | bill  |
|-----|---------|------|------------|------------|-------|
| 101 | Amit    | ICU  | 2024-01-05 | 2024-01-12 | 70000 |
| 102 | Amit    | OPD  | 2024-02-10 | 2024-02-10 | 1500  |
| 103 | Bina    | ER   | 2024-01-20 | 2024-01-22 | 18000 |
| 104 | Carl    | ICU  | 2024-02-01 | NULL       | NULL  |
| 105 | Carl    | OPD  | 2023-12-15 | 2023-12-15 | 1200  |
| 106 | Divya   | OPD  | 2024-02-28 | 2024-02-28 | 900   |
| 107 | Amit    | ER   | 2024-02-15 | 2024-02-17 | 15000 |
| 108 | Bina    | OPD  | 2024-03-05 | 2024-03-05 | 1100  |

There is also a department *Legal* without employees and a patient *Emil* without visits.

**Stop here until you have finished the interview.**

---

## 3. Model Answers: Spring Boot

### 3.1 Question 1: Spring IoC and the types of dependency injection

**Say it** (about 75 seconds):

> Inversion of control means: I do not create my objects with `new`, the container does it, and it connects them. Dependency injection is the way: the dependencies come from outside.
>
> There are three types: constructor, setter and field. I use the constructor: the fields can be `final`, the object is complete from the beginning, and in a test I simply pass a mock.

**Show it:**

```java
interface Notifier { String send(String text); }
@Component class Sms implements Notifier { public String send(String t) { return "SMS: " + t; } }
@Component class AdmissionService {
    private final Notifier notifier;                        // final is only possible with the constructor
    AdmissionService(Notifier notifier) { this.notifier = notifier; }
    String admit(String name) { return notifier.send(name + " admitted"); }
}
try (var ctx = new AnnotationConfigApplicationContext(Sms.class, AdmissionService.class)) {
    System.out.println(ctx.getBean(AdmissionService.class).admit("Asha"));
}
System.out.println(new AdmissionService(t -> "test: " + t).admit("Asha"));     // a test needs no Spring
```
**Output**:
```
SMS: Asha admitted
test: Asha admitted
```

| The interviewer asks next | Short answer |
|---|---|
| Do you need `@Autowired` on the constructor? | No, not with a single constructor (since Spring 4.3) |
| What if there are two implementations? | `@Primary`, `@Qualifier`, or inject a `List`/`Map` of all |
| Circular dependency? | With constructors, startup fails. Better: move the common part into a third class |

**Points** (one each): ☐ container creates and connects · ☐ three types · ☐ constructor with reasons

**Study again**: Day 13, sections 2–4

### 3.2 Question 2: `@Component`, `@Service`, `@Repository`, `@Controller`

**Say it** (about 60 seconds):

> All four create a bean when scanning. The last three contain `@Component` and also say which layer the class belongs to.
>
> There are two technical differences. With `@Repository`, database exceptions are translated into Spring's `DataAccessException`. With `@Controller`, Spring MVC looks for request mappings. `@Service` is only documentation.

**Show it:**

```java
@Service class PatientService { }
@Repository class PatientRepository { }
try (var ctx = new AnnotationConfigApplicationContext(PatientService.class, PatientRepository.class)) {
    System.out.println(ctx.getBeansWithAnnotation(Component.class).keySet().stream()
            .filter(n -> n.startsWith("patient")).toList());
}
```
**Output**:
```
[patientService, patientRepository]
```

| The interviewer asks next | Short answer |
|---|---|
| `@Component` or `@Bean`? | `@Component` on my own class; `@Bean` on a method, for foreign classes or if I need to configure the object |
| How is the bean name formed? | Class name with a small first letter |
| What does `@ComponentScan` scan by default? | The package of the class it is on, and everything below |

**Points** (one each): ☐ all are components · ☐ exception translation · ☐ request mappings

**Study again**: Day 13, section 5

### 3.3 Question 3: The bean life cycle

**Say it** (about 75 seconds):

> Spring creates the object with the constructor. Then it injects fields and setters. Then come the *Aware* methods, for example with the bean name. After that, the initialization: `@PostConstruct`, `afterPropertiesSet` and the `initMethod`. A `BeanPostProcessor` can step in before and after. Here, after the initialization, proxies for `@Transactional` are usually created.
>
> When closing: `@PreDestroy`, `destroy` and the `destroyMethod`.

**Show it:**

```java
@Component class Cache {
    Cache() { System.out.println("1 constructor"); }
    @Autowired void env(Environment e) { System.out.println("2 dependencies"); }
    @PostConstruct void load() { System.out.println("3 @PostConstruct: load data"); }
    @PreDestroy void close() { System.out.println("5 @PreDestroy: clean up"); }
}
try (var ctx = new AnnotationConfigApplicationContext(Cache.class)) { System.out.println("4 in use"); }
```
**Output**:
```
1 constructor
2 dependencies
3 @PostConstruct: load data
4 in use
5 @PreDestroy: clean up
```

| The interviewer asks next | Short answer |
|---|---|
| Why not load data in the constructor? | Fields and setters are not injected yet, and there is no proxy |
| When is `@PreDestroy` not called? | For prototype beans, and if the process is killed |
| Does `@Transactional` work in `@PostConstruct`? | No, the proxy does not exist yet. Use `ApplicationReadyEvent` |

**Points** (one each): ☐ constructor → injection → init → use → destroy · ☐ `@PostConstruct` / `@PreDestroy` · ☐ where the proxy is created

**Study again**: Day 13, section 7

### 3.4 Question 4: Bean scopes; a prototype in a singleton

**Say it** (about 75 seconds):

> `singleton` is the default: one object per container. `prototype`: a new one each time it is requested. For web applications there are also `request`, `session`, `application` and `websocket`.
>
> If I inject a prototype into a singleton, this happens only once, when the singleton is created. So I always have the same object. The solution is an `ObjectProvider`, or a scoped proxy.

**Show it:**

```java
@Component @Scope("prototype") class Report { static int n; final int no = ++n; }
@Component class Wrong { @Autowired Report r; int no() { return r.no; } }
@Component class Right { @Autowired ObjectProvider<Report> p; int no() { return p.getObject().no; } }
try (var ctx = new AnnotationConfigApplicationContext(Report.class, Wrong.class, Right.class)) {
    var w = ctx.getBean(Wrong.class); var r = ctx.getBean(Right.class);
    System.out.println("injected: " + w.no() + " " + w.no() + ", provider: " + r.no() + " " + r.no());
}
```
**Output**:
```
injected: 1 1, provider: 2 3
```

| The interviewer asks next | Short answer |
|---|---|
| Is a singleton bean thread-safe? | Not automatically. Without changeable fields, there is no problem |
| Is the Spring singleton the same as the pattern? | No: one per container and bean name, not per JVM |
| Who closes prototype beans? | You do. Spring forgets them after handing them over |

**Points** (one each): ☐ singleton is the default · ☐ injected only once · ☐ `ObjectProvider` or proxy

**Study again**: Day 13, section 8

### 3.5 Question 5: How does auto-configuration work?

**Say it** (about 90 seconds):

> `@SpringBootApplication` contains `@EnableAutoConfiguration`. Spring Boot reads a list of configuration classes from the libraries, in the file `AutoConfiguration.imports`. Each class has conditions: is a certain class there, is a property set, is there no bean of my own yet?
>
> Therefore my own bean always has priority. If I want to know why something is active, I start with `--debug` and get the *condition evaluation report*.

**Show it:**

```java
class SmsClient { final String url; SmsClient(String u) { url = u; } }
@AutoConfiguration @ConditionalOnClass(SmsClient.class) @ConditionalOnProperty("sms.url")
class SmsAutoConfig {
    @Bean @ConditionalOnMissingBean SmsClient client(@Value("${sms.url}") String url) {
        return new SmsClient("auto " + url);
    }
}
@Configuration class Own { @Bean SmsClient mine() { return new SmsClient("my own"); } }

var runner = new org.springframework.boot.test.context.runner.ApplicationContextRunner()
        .withConfiguration(AutoConfigurations.of(SmsAutoConfig.class));
runner.run(c -> System.out.println("no property: " + c.getBeansOfType(SmsClient.class).size() + " beans"));
runner.withPropertyValues("sms.url=https://sms.example.com")
        .run(c -> System.out.println("property set: " + c.getBean(SmsClient.class).url));
runner.withPropertyValues("sms.url=x").withUserConfiguration(Own.class)
        .run(c -> System.out.println("own bean: " + c.getBean(SmsClient.class).url));
```
**Output**:
```
no property: 0 beans
property set: auto https://sms.example.com
own bean: my own
```

| The interviewer asks next | Short answer |
|---|---|
| What does a starter contain? | Only dependencies that fit together, no code |
| How do you exclude something? | `@SpringBootApplication(exclude = ...)` or `spring.autoconfigure.exclude` |
| Where was the list before Spring Boot 2.7? | In `META-INF/spring.factories` |

**Points** (one each): ☐ list from the libraries · ☐ conditions · ☐ own bean wins

**Study again**: Day 14, section 2

### 3.6 Question 6: `@RestController` or `@Controller`

**Say it** (about 45 seconds):

> `@RestController` is `@Controller` plus `@ResponseBody`. The returned object goes directly into the response, usually as JSON over Jackson. With `@Controller`, the returned text is the name of a view, for example a Thymeleaf page.

**Show it:**

```java
@SpringBootApplication class App { }
record Patient(int id, String name) { }
@RestController class Api { @GetMapping("/api/patients/7") Patient one() { return new Patient(7, "Asha"); } }
@Controller class Pages {
    @ResponseBody @GetMapping("/plain") String plain() { return "text, because of @ResponseBody"; }
}
```
**Requests and responses**:
```http
GET /api/patients/7
→ 200 OK   application/json
{"id":7,"name":"Asha"}

GET /plain
→ 200 OK   text/plain;charset=UTF-8
text, because of @ResponseBody
```

| The interviewer asks next | Short answer |
|---|---|
| Who converts to JSON? | An `HttpMessageConverter`, selected by the `Accept` header |
| How do you set the status? | `ResponseEntity` or `@ResponseStatus` |
| What if the record becomes an entity? | Better not: lazy fields, circles, and internal data get out. DTO |

**Points** (one each): ☐ `@ResponseBody` included · ☐ JSON versus view · ☐ message converter

**Study again**: Day 14, section 5

### 3.7 Question 7: Global exception handling

**Say it** (about 75 seconds):

> I have a class with `@RestControllerAdvice` and one method per type of error with `@ExceptionHandler`. `PatientNotFoundException` becomes 404, validation errors 400 with the fields, everything else 500 without internal details, but with the full stack trace in the log.
>
> As the format, I like `ProblemDetail`, which Spring 6 brings with it. So all errors look the same for the frontend.

**Show it:**

```java
@SpringBootApplication class App { }
class PatientNotFound extends RuntimeException {
    PatientNotFound(long id) { super("patient " + id + " not found"); }
}
record NewPatient(@NotBlank String name, @Min(0) int age) { }
@RestController class Api {
    @GetMapping("/patients/{id}") String one(@PathVariable long id) { throw new PatientNotFound(id); }
    @PostMapping("/patients") String add(@Valid @RequestBody NewPatient p) { return "ok"; }
}
@RestControllerAdvice class Errors {
    @ExceptionHandler ProblemDetail notFound(PatientNotFound e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }
    @ExceptionHandler ProblemDetail invalid(MethodArgumentNotValidException e) {
        var p = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "invalid input");
        p.setProperty("fields", e.getFieldErrors().stream().map(f -> f.getField() + ": " + f.getCode())
                .sorted().toList());
        return p;
    }
}
```
**Requests and responses**:
```http
GET /patients/9
→ 404 Not Found   application/problem+json
{"type":"about:blank","title":"Not Found","status":404,"detail":"patient 9 not found","instance":"/patients/9"}

POST /patients {"name":"","age":-1}
→ 400 Bad Request   application/problem+json
{"type":"about:blank","title":"Bad Request","status":400,"detail":"invalid input","instance":"/patients","fields":["age: Min","name: NotBlank"]}
```

| The interviewer asks next | Short answer |
|---|---|
| Which handler wins if several fit? | The most specific exception type; handlers in the controller come before the global ones |
| Does it also catch errors in filters? | No, filters run before the `DispatcherServlet` |
| What must not be in a 500 response? | Stack trace, SQL, class names |

**Points** (one each): ☐ `@RestControllerAdvice` + `@ExceptionHandler` · ☐ status per type · ☐ no internal details

**Study again**: Day 14, section 9

### 3.8 Question 8: `@Transactional`: propagation and isolation

**Say it** (about 120 seconds):

> The annotation starts a transaction before the method, commits at the end, and rolls back for a `RuntimeException`. For checked exceptions it does **not** roll back, unless I specify `rollbackFor`.
>
> Propagation: `REQUIRED` joins an existing transaction, this is the default. `REQUIRES_NEW` pauses it and starts its own, for example for an audit log. `NESTED` uses a savepoint. Isolation says how much I see of others: from *read uncommitted* to *serializable*. The default is that of the database.

**Show it:**

```java
@Entity class Audit {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) Long id;
    String text;
    Audit() {}
    Audit(String t) { text = t; }
}
@Service class AuditService {
    @Autowired EntityManager em;
    @Transactional(propagation = Propagation.REQUIRES_NEW) public void log(String t) {
        em.persist(new Audit(t));
    }
}
@Service class Booking {
    @Autowired EntityManager em; @Autowired AuditService audit;
    @Transactional public void unchecked() {
        audit.log("tried");
        em.persist(new Audit("booking 1"));
        throw new IllegalStateException("full");
    }
    @Transactional public void checked() throws Exception {
        em.persist(new Audit("booking 2"));
        throw new Exception("full");
    }
}
for (int i = 0; i < 2; i++) try {
    if (i == 0) bean(Booking.class).unchecked();
    else bean(Booking.class).checked();
} catch (Exception e) { }
tx("", () -> System.out.println("saved: "
        + em.createQuery("select a.text from Audit a order by a.id", String.class).getResultList()));
```
**Output**:
```
saved: [tried, booking 2]
```

*booking 1* was rolled back, *tried* has survived in its own transaction. *booking 2* was saved, although an exception flew: it was a checked one. This is the example that you should be able to explain without thinking.

| The interviewer asks next | Short answer |
|---|---|
| Why does calling a `@Transactional` method within the same class not work? | The call does not go over the proxy. Move it to another bean |
| What does `readOnly = true` do? | Hibernate does no dirty checking and does not flush; some drivers use a replica |
| On which methods? | Service, public. Not controller, not every repository method |

**Points** (one each): ☐ rollback rule · ☐ `REQUIRED` versus `REQUIRES_NEW` · ☐ proxy and own calls

**Study again**: Day 15, section 7

### 3.9 Question 9: The N+1 problem

**Say it** (about 75 seconds):

> I load a list with one query. Then I touch a lazy relation in a loop, and Hibernate sends one more query for each element: one plus N. With 100 patients, 101 queries.
>
> I see it in the SQL log. The solution is `JOIN FETCH` or an `@EntityGraph`, or a DTO query that only loads the needed columns. For several lists, `@BatchSize`.

**Show it:**

```java
tx("", () -> {
    for (String n : List.of("Asha", "Ravi", "Meera")) {
        var p = new Patient(n, "ICU");
        p.addAdmission(new Admission("a"));
        em.persist(p);
    }
});

tx("the problem", () -> {
    for (var p : em.createQuery("select p from Patient p", Patient.class).getResultList()) p
            .getAdmissions().size();
});
tx("the solution", () -> {
    for (var p : em.createQuery("select p from Patient p left join fetch p.admissions", Patient.class)
            .getResultList()) p.getAdmissions().size();
});
```
**Output**:
```
-- the problem
SQL: select p1_0.id,p1_0.name,p1_0.ward from patients p1_0
SQL: select a1_0.patient_id,a1_0.id,a1_0.reason from admissions a1_0 where a1_0.patient_id=?
SQL: select a1_0.patient_id,a1_0.id,a1_0.reason from admissions a1_0 where a1_0.patient_id=?
SQL: select a1_0.patient_id,a1_0.id,a1_0.reason from admissions a1_0 where a1_0.patient_id=?
-- the solution
SQL: select p1_0.id,a1_0.patient_id,a1_0.id,a1_0.reason,p1_0.name,p1_0.ward from patients p1_0 left join admissions a1_0 on p1_0.id=a1_0.patient_id
```

`Patient` and `Admission` are the two entities from Day 15, section 3.2. The three queries for the three patients are identical except for the parameter.

| The interviewer asks next | Short answer |
|---|---|
| Does `EAGER` solve it? | No. With JPQL, Hibernate still sends N queries, only earlier |
| `JOIN FETCH` with paging? | Dangerous for collections: Hibernate loads everything and cuts in memory. Load IDs first, or `@BatchSize` |
| How do you prevent it permanently? | A test that counts the statements |

**Points** (one each): ☐ definition with numbers · ☐ seen in the log · ☐ `JOIN FETCH` / entity graph / DTO

**Study again**: Day 15, section 5

### 3.10 Question 10: `LAZY` or `EAGER`?

**Say it** (about 60 seconds):

> `LAZY` loads a relation only on first access, `EAGER` immediately. The default for `@ManyToOne` and `@OneToOne` is `EAGER`, for `@OneToMany` and `@ManyToMany` `LAZY`.
>
> I set everything to `LAZY` and load what I need in the query. If I touch it after the end of the transaction, there is a `LazyInitializationException`.

**Show it:**

```java
tx("", () -> {
    for (String n : List.of("Asha", "Ravi", "Meera")) {
        var p = new Patient(n, "ICU");
        p.addAdmission(new Admission("a"));
        em.persist(p);
    }
});

Patient p = Db.tt.execute(s -> em.find(Patient.class, 1L));                    // the transaction ends here
System.out.println(p.getName() + ", loaded: " + Hibernate.isInitialized(p.getAdmissions()));
try {
    p.getAdmissions().size();
} catch (LazyInitializationException e) { System.out.println(e.getClass().getSimpleName()); }
```
**Output**:
```
Asha, loaded: false
LazyInitializationException
```

| The interviewer asks next | Short answer |
|---|---|
| How do you repair the exception? | Load it in the query or turn it into a DTO within the transaction. Not `EAGER` |
| What is `open-in-view`? | Keeps the session open until the response is written. On by default, hides the problem |
| What is behind a lazy `@ManyToOne`? | A proxy, a generated subclass with only the ID |

**Points** (one each): ☐ defaults · ☐ own rule: all `LAZY` · ☐ the exception and its cause

**Study again**: Day 15, section 5

### 3.11 Question 11: Spring Security and JWT

**Say it** (about 120 seconds):

> Before my controller there is a chain of filters. One reads the login data, another checks whether the path is allowed. Without a login 401, without the right 403.
>
> With JWT: the user logs in with name and password. The server checks the BCrypt hash and signs a token with user, roles and expiry. The client sends it in the `Authorization: Bearer` header. A filter checks signature and expiry and sets the user in the `SecurityContext`. The server stores no session, so every instance can check the token. The disadvantage: it cannot be withdrawn easily. Hence short validity plus a refresh token.

**Show it:**

```java
@Configuration @EnableWebSecurity class Sec {
    static final SecretKeySpec KEY = new SecretKeySpec("only-for-this-example-32-bytes-long!".getBytes(),
            "HmacSHA256");
    @Bean SecurityFilterChain chain(HttpSecurity http) throws Exception {
        return http.csrf(c -> c.disable()).sessionManagement(s -> s
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(a -> a.requestMatchers("/login").permitAll().requestMatchers("/admin")
                    .hasAuthority("SCOPE_admin").anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults())).build();
    }
    @Bean JwtDecoder decoder() { return NimbusJwtDecoder.withSecretKey(KEY).build(); }
    @Bean PasswordEncoder encoder() { return new BCryptPasswordEncoder(); }
}
record Login(String user, String password) { }
@RestController class Api {
    @Autowired PasswordEncoder encoder; String hash;
    @PostMapping("/login") ResponseEntity<Map<String, String>> login(@RequestBody Login in) {
        if (hash == null) hash = encoder.encode("d1");      // real project: from the user table
        if (!"rao".equals(in.user()) || !encoder.matches(in.password(), hash))
            return ResponseEntity.status(401).build();
        var claims = JwtClaimsSet.builder().subject(in.user()).claim("scope", "patient")
                .expiresAt(Instant.now().plusSeconds(900)).build();
        var jwt = new NimbusJwtEncoder(new ImmutableSecret<>(Sec.KEY))
                .encode(JwtEncoderParameters.from(JwsHeader.with(MacAlgorithm.HS256).build(), claims));
        return ResponseEntity.ok(Map.of("token", jwt.getTokenValue()));
    }
    @GetMapping("/me") String me(@AuthenticationPrincipal Jwt jwt) { return "hello " + jwt.getSubject(); }
    @GetMapping("/admin") String admin() { return "secret"; }
}
```
**Requests and responses**:
```http
GET /me
→ 401 Unauthorized

POST /login {"user":"rao","password":"wrong"}
→ 401 Unauthorized

POST /login {"user":"rao","password":"d1"}
→ 200 OK   application/json

GET /me
Authorization: Bearer <token>
→ 200 OK   text/plain;charset=UTF-8
hello rao

GET /admin
Authorization: Bearer <token>
→ 403 Forbidden
```

| The interviewer asks next | Short answer |
|---|---|
| Is a JWT encrypted? | No, only signed. Everybody can read it; no secrets inside |
| Why BCrypt and not SHA-256? | Deliberately slow and with a salt per password |
| Why is CSRF switched off here? | The token is in a header that the browser does not send by itself. With cookies, CSRF protection stays on |
| 401 or 403? | 401: who are you? 403: I know you, but you may not |

**Points** (one each): ☐ filter chain · ☐ login → signed token → header → check · ☐ disadvantage and refresh token

**Study again**: Day 16, sections 2 and 5

### 3.12 Question 12: AOP and `@Around`

**Say it** (about 75 seconds):

> Aspect-oriented programming takes out tasks that occur everywhere: logging, timing, transactions, security. The aspect contains the code, the *pointcut* says where it applies, the *advice* when.
>
> `@Around` surrounds the method and is the strongest one: it can change the arguments, not call the method at all, or replace the result. Spring implements it with a proxy. So it does not work for calls within the same class.

**Show it:**

```java
@Retention(RetentionPolicy.RUNTIME) @interface Audited { String value(); }
@Aspect @Component class AuditAspect {
    @Around("@annotation(audited)") Object log(ProceedingJoinPoint jp, Audited audited) throws Throwable {
        System.out.println("→ " + audited.value() + " " + Arrays.toString(jp.getArgs()));
        // do not forget: proceed and return
        try { Object r = jp.proceed(); System.out.println("← " + r); return r; }
        catch (Exception e) { System.out.println("✗ " + e.getMessage()); throw e; }
    }
}
@Component class Ward {
    @Audited("discharge") public String discharge(int id) {
        if (id < 0) throw new IllegalArgumentException("no such patient");
        return "patient " + id + " left";
    }
    public String all() { return discharge(1); }            // call within the class: no aspect
}
@Configuration @EnableAspectJAutoProxy class Cfg { }
try (var ctx = new AnnotationConfigApplicationContext(Cfg.class, AuditAspect.class, Ward.class)) {
    var w = ctx.getBean(Ward.class);
    w.discharge(7); try { w.discharge(-1); } catch (IllegalArgumentException e) { }
    System.out.println("from inside: " + w.all());
}
```
**Output**:
```
→ discharge [7]
← patient 7 left
→ discharge [-1]
✗ no such patient
from inside: patient 1 left
```

| The interviewer asks next | Short answer |
|---|---|
| Which other types are there? | `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing` |
| JDK proxy or CGLIB? | JDK for interfaces, CGLIB creates a subclass. Spring Boot uses CGLIB by default |
| What if you forget `proceed()`? | The real method is never executed |

**Points** (one each): ☐ cross-cutting tasks · ☐ `proceed()` · ☐ proxy and its limit

**Study again**: Day 13, section 9

### 3.13 Question 13: Testing a REST API

**Say it** (about 75 seconds):

> I have three levels. Many unit tests for the service with JUnit and Mockito, without Spring. For the controller `@WebMvcTest` with `MockMvc`: that checks paths, JSON, validation and status, and the service is a mock. And a few complete tests with `@SpringBootTest` and a real database, for example in a container.
>
> I also test the error cases: 400, 404, and 403 without the right.

**Show it:**

```java
@SpringBootApplication class HospitalApp { }
record Patient(long id, String name) { }
interface PatientService { Optional<Patient> find(long id); }
@RestController class PatientController {
    @Autowired PatientService service;
    @GetMapping("/patients/{id}") ResponseEntity<Patient> one(@PathVariable long id) {
        return ResponseEntity.of(service.find(id));
    }
}
@WebMvcTest(PatientController.class) @AutoConfigureMockMvc(addFilters = false)  // security has its own tests
class PatientControllerTest {
    @Autowired MockMvc mvc; @MockBean PatientService service;
    @Test void found() throws Exception {
        when(service.find(7)).thenReturn(Optional.of(new Patient(7, "Asha")));
        mvc.perform(get("/patients/7")).andExpect(status().isOk()).andExpect(jsonPath("$.name").value("Asha"));
    }
    @Test void missing() throws Exception { mvc.perform(get("/patients/8")).andExpect(status().isNotFound()); }
    @Test void wrongType() throws Exception {
        mvc.perform(get("/patients/abc")).andExpect(status().isBadRequest());
    }
}
```
**Output**:
```
PatientControllerTest
  ✔ wrongType()
  ✔ found()
  ✔ missing()
3 passed, 0 failed
```

| The interviewer asks next | Short answer |
|---|---|
| `@Mock` or `@MockBean`? | `@Mock` is only Mockito. `@MockBean` replaces the bean in the context. Since Spring Boot 3.4: `@MockitoBean` |
| Why not H2 instead of the real database? | Different SQL and different types. Testcontainers starts the real one |
| What do you verify in a unit test? | Mainly results, `verify` only where the call itself matters |

**Points** (one each): ☐ three levels · ☐ `@WebMvcTest` + `MockMvc` · ☐ error cases

**Study again**: Day 16, section 7

### 3.14 Question 14: `@Cacheable`, `@CachePut`, `@CacheEvict`

**Say it** (about 60 seconds):

> `@Cacheable` first looks in the cache and executes the method only if nothing is found. `@CachePut` always executes it and stores the result, for updates. `@CacheEvict` removes an entry, or with `allEntries` all of them.
>
> It needs `@EnableCaching`. Without anything else, Spring takes a `ConcurrentHashMap` without expiry. In production, I use Caffeine or Redis with a limit and an expiry time.

**Show it:**

```java
@Service class Wards {
    final Map<Integer, String> db = new HashMap<>(Map.of(1, "ICU"));
    @Cacheable("wards") public String find(int id) { System.out.print("(database) "); return db.get(id); }
    @CachePut(value = "wards", key = "#id") public String rename(int id, String n) { db.put(id, n); return n; }
    @CacheEvict("wards") public void delete(int id) { db.remove(id); }
}
@Configuration @EnableCaching class Cfg {
    @Bean CacheManager cm() { return new org.springframework.cache.concurrent.ConcurrentMapCacheManager(); }
}
try (var ctx = new AnnotationConfigApplicationContext(Cfg.class, Wards.class)) {
    var w = ctx.getBean(Wards.class);
    System.out.println(w.find(1)); System.out.println(w.find(1));
    w.rename(1, "ICU-A"); System.out.println(w.find(1));
    w.delete(1); System.out.println(w.find(1));
}
```
**Output**:
```
(database) ICU
ICU
ICU-A
(database) null
```

| The interviewer asks next | Short answer |
|---|---|
| Two servers with a local cache? | The second one keeps the old value. Common cache (Redis) or a short expiry |
| What do you not cache? | Data that changes constantly or must be exact, for example free beds during booking |
| Does it work for calls within the class? | No, proxy again |

**Points** (one each): ☐ three annotations with purpose · ☐ proxy · ☐ expiry and limit

**Study again**: Day 16, section 8

### 3.15 Question 15: `PUT` or `PATCH`

**Say it** (about 45 seconds):

> `PUT` replaces the whole object: what is not sent is empty afterwards. `PATCH` changes only the fields sent. `PUT` is idempotent: sending it twice has the same effect as once. `PATCH` does not have to be.
>
> Practical problem with `PATCH`: is a field missing, or is it meant to be deleted? In a DTO, both are `null`. A `Map` or `JsonNode` can tell the difference.

**Show it:**

```java
record Patient(String name, String phone) { }
var db = new Patient("Asha", "555-1");
var mapper = new ObjectMapper();
var body = "{\"name\":\"Asha Rao\"}";
System.out.println("PUT   " + mapper.readValue(body, Patient.class));
JsonNode n = mapper.readTree(body);
System.out.println("PATCH " + new Patient(n.has("name")
        ? n.get("name").asText() : db.name(), n.has("phone") ? n.get("phone").asText(null) : db.phone()));
```
**Output**:
```
PUT   Patient[name=Asha Rao, phone=null]
PATCH Patient[name=Asha Rao, phone=555-1]
```

| The interviewer asks next | Short answer |
|---|---|
| Is `POST` idempotent? | No. For payments, use an idempotency key |
| Is `DELETE` idempotent? | Yes, the state is the same afterwards, even if the second answer is 404 |
| Which status codes? | 200 with content, 204 without, 201 if `PUT` created something |

**Points** (one each): ☐ replace versus change · ☐ idempotent · ☐ missing or `null`

**Study again**: Day 16, section 1

---

## 4. Model Answers: Microservices

### 4.1 Question 16: Monolith or microservices: when not?

**Say it** (about 75 seconds):

> A monolith is one application with one deployment. Microservices are several small ones, each with its own data and its own deployment. They can be scaled and released separately.
>
> I would not use them for a small team, a new product with unclear borders, or without automated deployment and monitoring. You pay with network errors, data without common transactions and a more difficult search for errors. I would start with a well-structured monolith and cut out a part when there is a real reason.

**Show it:**

```java
double one = 0.999;                                         // each service is available 99.9 % of the time
for (int n : new int[]{1, 5, 10, 30})
    System.out.printf("%2d services in a row: %.1f %% → %.1f hours down per month%n", n,
            Math.pow(one, n) * 100, (1 - Math.pow(one, n)) * 720);
```
**Output**:
```
 1 services in a row: 99.9 % → 0.7 hours down per month
 5 services in a row: 99.5 % → 3.6 hours down per month
10 services in a row: 99.0 % → 7.2 hours down per month
30 services in a row: 97.0 % → 21.3 hours down per month
```

| The interviewer asks next | Short answer |
|---|---|
| How do you find the borders? | Along the business areas (*bounded context*), not along the layers |
| Common database for all? | No. Then a change in a table affects everybody: a distributed monolith |
| How do you split step by step? | *Strangler fig*: a gateway in front, then one function after the other |

**Points** (one each): ☐ advantages of both · ☐ when not · ☐ start with a structured monolith

**Study again**: Day 17, section 1

### 4.2 Question 17: What does an API gateway do?

**Say it** (about 60 seconds):

> It is the only entrance for clients. It forwards requests to the right service, checks the token, limits the number of requests, ends TLS and collects logs. The clients do not need to know how many services there are.
>
> It must not contain business rules, otherwise it becomes a monolith again. And it must run several times, because without it nothing works.

**Show it:**

```java
record Route(String prefix, String service, boolean login) { }
var routes = List.of(new Route("/patients", "patient-service:8081", true),
        new Route("/public", "content-service:8083", false));
BiFunction<String, String, String> gateway = (path, token) -> routes.stream()
        .filter(r -> path.startsWith(r.prefix())).findFirst()
        .map(r -> r.login() && token == null ? "401" : "→ " + r.service() + path).orElse("404");
System.out.println(gateway.apply("/patients/7", "abc") + " | " + gateway.apply("/patients/7", null)
        + " | " + gateway.apply("/public/faq", null) + " | " + gateway.apply("/x", null));
```
**Output**:
```
→ patient-service:8081/patients/7 | 401 | → content-service:8083/public/faq | 404
```

| The interviewer asks next | Short answer |
|---|---|
| Gateway or load balancer? | The load balancer distributes among the same instances, the gateway selects by path and rules |
| Do the services still check the token? | Yes, at least the rights. Never trust only the outer door |
| What is a BFF? | *Backend for frontend*: a gateway of its own for app and web |

**Points** (one each): ☐ one entrance · ☐ three tasks · ☐ no business rules

**Study again**: Day 17, section 4

### 4.3 Question 18: The circuit breaker and its states

**Say it** (about 75 seconds):

> It protects against a service that is failing. *Closed*: everything runs normally, errors are counted. If too many calls fail, it changes to *open*: calls are refused immediately, without waiting. After a time comes *half-open*: some test calls. If they are successful, it closes again, otherwise it stays open.
>
> That way, my threads do not wait for a dead service, and the other one can recover. In Spring, I would use Resilience4j with a fallback.

**Show it:**

```java
class Breaker {
    String state = "CLOSED"; int failures; int calls;
    String call(boolean serviceOk, boolean waited) {
        if (state.equals("OPEN")) { if (!waited) return "refused"; state = "HALF_OPEN"; }
        calls++;
        if (serviceOk) { failures = 0; state = "CLOSED"; return "ok"; }
        if (++failures >= 3 || state.equals("HALF_OPEN")) state = "OPEN";
        return "failed";
    }
}
var b = new Breaker();
for (int i = 0; i < 6; i++) System.out.print(b.call(false, false) + "/" + b.state + " ");
System.out.println();
System.out.println(b.call(false, true) + "/" + b.state + "  " + b.call(true, true) + "/" + b.state
        + "  real calls: " + b.calls + " of 8");
```
**Output**:
```
failed/CLOSED failed/CLOSED failed/OPEN refused/OPEN refused/OPEN refused/OPEN 
failed/OPEN  ok/CLOSED  real calls: 5 of 8
```

| The interviewer asks next | Short answer |
|---|---|
| Circuit breaker or retry? | Retry for short errors, breaker for longer ones. Combined: retry with a pause, limited, only for idempotent calls |
| What is a good fallback? | Old data from the cache, clearly marked, or an honest error message |
| What is a bulkhead? | Own limited pool per service, so that one cannot use up all threads |

**Points** (one each): ☐ three states with transitions · ☐ purpose: fail fast, recover · ☐ fallback

**Study again**: Day 17, section 7

### 4.4 Question 19: Synchronous or asynchronous communication?

**Say it** (about 60 seconds):

> Synchronous, for example REST or gRPC: I need the answer immediately. Simple, but both services must be running. Asynchronous over messages, for example Kafka or RabbitMQ: I report that something has happened, and others react when they can. Less connected, but the data is only consistent after a while.
>
> I ask: does the user need the result now? Checking the insurance: synchronous. Sending the mail after discharge: asynchronous.

**Show it:**

```java
int ownTime = 20, mail = 300, billing = 200, report = 500;  // milliseconds
System.out.println("all synchronous, one after the other: " + (ownTime + mail + billing + report) + " ms");
System.out.println("synchronous in parallel: " + (ownTime + Math.max(mail, Math.max(billing, report))) + " ms");
System.out.println("save + send one event (5 ms): " + (ownTime + 5) + " ms");
```
**Output**:
```
all synchronous, one after the other: 1020 ms
synchronous in parallel: 520 ms
save + send one event (5 ms): 25 ms
```

| The interviewer asks next | Short answer |
|---|---|
| What if a message arrives twice? | Normal (*at least once*). The receiver must be idempotent: remember the message ID |
| What if the database is saved, but the message is lost? | Outbox pattern: write both into one transaction, then send |
| Kafka or RabbitMQ? | Kafka: a log that can be read again, very large quantities. RabbitMQ: distributing tasks, flexible routing |

**Points** (one each): ☐ both with example · ☐ coupling · ☐ double messages

**Study again**: Day 17, section 2 and Day 18, section 2

### 4.5 Question 20: The saga pattern

**Say it** (about 90 seconds):

> A business process over several services cannot have one common transaction. A saga divides it into local transactions. If a step fails, the previous ones are undone by *compensations*, in reverse order.
>
> There are two types. With choreography, each service reacts to events; good for few steps. With orchestration, one service controls the process; easier to follow with many steps. Between the steps, others see an intermediate state. The process must be able to deal with that.

**Show it:**

```java
record Step(String name, boolean ok, String undo) { }
static void run(List<Step> steps) {
    var done = new ArrayDeque<Step>();
    for (var s : steps) {
        if (!s.ok()) {
            System.out.print(s.name() + " FAILED");
            while (!done.isEmpty()) System.out.print(" → " + done.pop().undo());
            System.out.println();
            return;
        }
        System.out.print(s.name() + " → "); done.push(s);
    }
    System.out.println("finished");
}
run(List.of(new Step("reserve bed", true, "free bed"),
        new Step("check insurance", true, "cancel request"), new Step("create bill", true, "cancel bill")));
run(List.of(new Step("reserve bed", true, "free bed"),
        new Step("check insurance", true, "cancel request"), new Step("create bill", false, "-")));
```
**Output**:
```
reserve bed → check insurance → create bill → finished
reserve bed → check insurance → create bill FAILED → cancel request → free bed
```

| The interviewer asks next | Short answer |
|---|---|
| What if the compensation fails? | Repeat until it works; therefore it must be idempotent. In the end, a person |
| Why not two-phase commit? | All must wait for the slowest, and locks are held over the network |
| What cannot be undone? | A mail that has been sent. Do such steps last |

**Points** (one each): ☐ local transactions + compensation · ☐ choreography / orchestration · ☐ intermediate states

**Study again**: Day 18, section 1

---

## 5. Model Answers: SQL

The result tables use the practice database from Day 11 (`employees`, `departments`, `patients`, `visits`). They were created with SQLite. Where the syntax of SQL Server is different, the table below the answer says so.

### 5.1 Question 21: `WHERE` or `HAVING`

**Say it** (about 45 seconds):

> `WHERE` filters rows before grouping, `HAVING` filters groups afterwards. That is why aggregates such as `COUNT` can only be in `HAVING`. What can be in `WHERE` belongs there, because then fewer rows are grouped.

**Show it:**

```sql
SELECT dept_id, COUNT(*) AS people, AVG(salary) AS average
FROM employees
WHERE dept_id IS NOT NULL AND salary > 60000                -- rows
GROUP BY dept_id
HAVING COUNT(*) >= 2                                        -- groups
ORDER BY dept_id;
```
**Result**:

| dept_id | people | average  |
|---------|--------|----------|
| 1       | 3      | 100000.0 |
| 2       | 2      | 72500.0  |

| The interviewer asks next | Short answer |
|---|---|
| In which order does the database work? | `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY` |
| May I use an alias from `SELECT` in `WHERE`? | No, it does not exist yet. In `ORDER BY` yes |
| `HAVING` without `GROUP BY`? | Allowed: the whole table is one group |

**Points** (one each): ☐ before / after grouping · ☐ aggregates only in `HAVING` · ☐ faster in `WHERE`

**Study again**: Day 11, section 5

### 5.2 Question 22: All join types

**Say it** (about 75 seconds):

> `INNER JOIN`: only pairs. `LEFT JOIN`: all rows on the left, on the right `NULL` if nothing fits. `RIGHT JOIN` the other way round. `FULL OUTER JOIN`: all from both sides. `CROSS JOIN`: each with each. A *self join* is a table with itself, for example employee and manager.

**Show it:**

```sql
SELECT e.name AS employee, d.name AS department
FROM employees e
FULL OUTER JOIN departments d ON d.id = e.dept_id
WHERE e.id IS NULL OR d.id IS NULL OR e.salary >= 90000
ORDER BY e.id;
```
**Result**:

| employee | department |
|----------|------------|
| NULL     | Legal      |
| Asha     | IT         |
| Bilal    | IT         |
| Chitra   | IT         |
| Hari     | NULL       |

Hari has no department, Legal has no employees. Only the full join shows both.

| The interviewer asks next | Short answer |
|---|---|
| Difference between `ON` and `WHERE` with a `LEFT JOIN`? | A condition on the right table in `WHERE` removes the `NULL` rows: it becomes an inner join |
| How do you find rows without a partner? | `LEFT JOIN … WHERE right.id IS NULL`, or `NOT EXISTS` |
| Does MySQL know `FULL OUTER JOIN`? | No. `LEFT JOIN` `UNION` `RIGHT JOIN` |

**Points** (one each): ☐ inner / left / full / cross / self · ☐ `NULL` for a missing partner · ☐ filter in `ON` or `WHERE`

**Study again**: Day 11, section 6

### 5.3 Question 23: Second highest salary: three ways

**Say it** (about 90 seconds):

> First with a subquery: the maximum below the maximum. Second with `DISTINCT`, sort and skip one. Third with `DENSE_RANK`, which can be used for any place. I ask first: does the same salary count once? And what should come out if there is no second one?

**Show it:**

```sql
SELECT
  (SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees)) AS subquery,
  (SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1)          AS sort_and_skip,
  (SELECT DISTINCT salary FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r FROM employees) t WHERE r = 2) AS dense_rank_2;
```
**Result**:

| subquery | sort_and_skip | dense_rank_2 |
|----------|---------------|--------------|
| 90000    | 90000         | 90000        |

| The interviewer asks next | Short answer |
|---|---|
| SQL Server does not know `LIMIT`. | `ORDER BY salary DESC OFFSET 1 ROWS FETCH NEXT 1 ROW ONLY` |
| Why not `ROW_NUMBER`? | With two people at the top, place 2 would have the same salary |
| If there is no second one? | `MAX` returns `NULL`, the others no row (as a subquery: `NULL`) |

**Points** (one each): ☐ three ways · ☐ `DISTINCT` or `DENSE_RANK` · ☐ edge case

**Study again**: Day 11, section 9

### 5.4 Question 24: Employees who earn more than their manager

**Say it** (about 45 seconds):

> A self join: the table once as employee and once as manager. The one without a manager drops out because of the inner join, and that is correct here.

**Show it:**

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

| The interviewer asks next | Short answer |
|---|---|
| And if everybody should appear, with their manager? | `LEFT JOIN`, otherwise the boss is missing |
| Which index? | On `manager_id`, and `id` is the primary key already |
| Who has the most direct employees? | `GROUP BY manager_id`, `COUNT(*)`, sort descending |

**Points** (one each): ☐ self join · ☐ correct condition · ☐ who drops out

**Study again**: Day 11, section 9

### 5.5 Question 25: `ROW_NUMBER`, `RANK`, `DENSE_RANK`

**Say it** (about 60 seconds):

> All three number the rows in an order. The difference is with equal values: `ROW_NUMBER` always gives different numbers, `RANK` the same and then leaves a gap, `DENSE_RANK` the same without a gap.

**Show it:**

```sql
SELECT name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_number,
       RANK()       OVER (ORDER BY salary DESC) AS rank,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank
FROM employees
WHERE salary >= 75000
ORDER BY salary DESC, name;
```
**Result**:

|  name  | salary | row_number | rank | dense_rank |
|--------|--------|------------|------|------------|
| Asha   | 120000 | 1          | 1    | 1          |
| Bilal  | 90000  | 2          | 2    | 2          |
| Chitra | 90000  | 3          | 2    | 2          |
| Farhan | 85000  | 4          | 4    | 3          |
| Esha   | 75000  | 5          | 5    | 4          |

| The interviewer asks next | Short answer |
|---|---|
| Is `ROW_NUMBER` predictable with equal values? | No. Add a unique column to the `ORDER BY` |
| What do you use to delete duplicates? | `ROW_NUMBER` with `PARTITION BY` and delete everything greater than 1 |
| Why not in `WHERE`? | Window functions are calculated after `WHERE`. Use a CTE around it |

**Points** (one each): ☐ equal values · ☐ gap or no gap · ☐ purpose of each

**Study again**: Day 12, section 3

### 5.6 Question 26: The nth highest salary per department

**Say it** (about 75 seconds):

> `DENSE_RANK` with `PARTITION BY` department, and around it a CTE with a filter on the number. The number can then be a parameter.

**Show it:**

```sql
WITH ranked AS (
  SELECT d.name AS department, e.name, e.salary,
         DENSE_RANK() OVER (PARTITION BY e.dept_id ORDER BY e.salary DESC) AS place
  FROM employees e JOIN departments d ON d.id = e.dept_id
)
SELECT department, name, salary FROM ranked WHERE place = 2 ORDER BY department, name;
```
**Result**:

| department |  name  | salary |
|------------|--------|--------|
| Finance    | Gita   | 60000  |
| HR         | Dev    | 70000  |
| IT         | Bilal  | 90000  |
| IT         | Chitra | 90000  |

| The interviewer asks next | Short answer |
|---|---|
| What if a department has only one employee? | It does not appear. If it should: `LEFT JOIN` from departments |
| Top 3 instead of the 2nd? | `WHERE place <= 3` |
| How would you do it without a window function? | Correlated subquery: count how many different higher salaries there are |

**Points** (one each): ☐ `PARTITION BY` · ☐ `DENSE_RANK` · ☐ filter outside

**Study again**: Day 12, section 3

### 5.7 Question 27: CTE; recursive for an organization chart

**Say it** (about 90 seconds):

> A CTE is a named query result that exists only for one statement. It makes long queries readable, and it can refer to itself. The recursive one has two parts, joined with `UNION ALL`: the start, here the person without a manager, and the step that finds the employees of the previous level. It ends when nothing new is found.

**Show it:**

```sql
WITH RECURSIVE org AS (
  SELECT id, name, 0 AS level, name AS path FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.name, o.level + 1, o.path || ' > ' || e.name
  FROM employees e JOIN org o ON e.manager_id = o.id
)
SELECT level, name, path FROM org ORDER BY path;
```
**Result**:

| level |  name  |         path         |
|-------|--------|----------------------|
| 0     | Asha   | Asha                 |
| 1     | Bilal  | Asha > Bilal         |
| 1     | Chitra | Asha > Chitra        |
| 1     | Dev    | Asha > Dev           |
| 2     | Esha   | Asha > Dev > Esha    |
| 1     | Farhan | Asha > Farhan        |
| 2     | Gita   | Asha > Farhan > Gita |
| 1     | Hari   | Asha > Hari          |

| The interviewer asks next | Short answer |
|---|---|
| How is that written in SQL Server? | Without `RECURSIVE`, with `+` for joining text. Limit: 100 levels, `OPTION (MAXRECURSION n)` |
| What if there is a circle? | Endless recursion. Carry the path along and exclude IDs that are already in it |
| CTE or temporary table? | CTE: once, readable. Temporary table: used several times, with an index |

**Points** (one each): ☐ named result · ☐ start + step · ☐ end condition

**Study again**: Day 12, section 1

### 5.8 Question 28: Clustered and non-clustered index

**Say it** (about 75 seconds):

> With a clustered index, the table itself is sorted by the key. So there can be only one, usually the primary key. A non-clustered index is a separate structure with the key and a pointer to the row. There can be many.
>
> If the index contains all columns of the query, it is *covering*, and the table is not needed at all. Without it, there is a *key lookup* for each row found.

**Show it:**

```sql
CREATE INDEX ix_visits_ward ON visits(ward, admitted);
EXPLAIN QUERY PLAN SELECT ward, admitted FROM visits WHERE ward = 'ICU' AND admitted >= '2024-01-01';
EXPLAIN QUERY PLAN SELECT * FROM visits WHERE ward = 'ICU' AND admitted >= '2024-01-01';
EXPLAIN QUERY PLAN SELECT * FROM visits WHERE admitted >= '2024-01-01';
```
**Plan**:
```
SEARCH visits USING COVERING INDEX ix_visits_ward (ward=? AND admitted>?)
SEARCH visits USING INDEX ix_visits_ward (ward=? AND admitted>?)
SCAN visits
```

These plans come from SQLite. The wording is different in SQL Server (*Index Seek*, *Key Lookup*, *Table Scan*), but the three cases are the same: only the index, index plus table, whole table.

| The interviewer asks next | Short answer |
|---|---|
| Order of the columns in a composite index? | First those with `=`, then the one with a range or sorting |
| Disadvantages of indexes? | Each `INSERT`, `UPDATE` and `DELETE` gets slower, and they need space |
| When does the database ignore an index? | If a large part of the table is needed, or with a function on the column |

**Points** (one each): ☐ table sorted versus separate structure · ☐ only one clustered · ☐ covering index

**Study again**: Day 12, section 4

### 5.9 Question 29: What makes a query non-sargable?

**Say it** (about 60 seconds):

> *Sargable* means: the condition can use an index for a targeted search. It is lost if I do something with the column: a function such as `YEAR(date)`, a calculation, `LIKE '%text'`, or an automatic type conversion.
>
> I transform the condition so that the column stands alone, for example as a range.

**Show it:**

```sql
CREATE INDEX ix_adm ON visits(admitted);
EXPLAIN QUERY PLAN SELECT id FROM visits WHERE strftime('%Y', admitted) = '2024';
EXPLAIN QUERY PLAN SELECT id FROM visits WHERE admitted >= '2024-01-01' AND admitted < '2025-01-01';
```
**Plan**:
```
SCAN visits
SEARCH visits USING INDEX ix_adm (admitted>? AND admitted<?)
```

| The interviewer asks next | Short answer |
|---|---|
| Why `<` on the next day and not `BETWEEN`? | With a time of day, `BETWEEN` loses the last day after midnight |
| `LIKE 'Ash%'`? | Can use the index, because the beginning is known |
| Optional parameters: `@x IS NULL OR col = @x`? | Often a bad plan for all cases. `OPTION (RECOMPILE)` or dynamic SQL with parameters |

**Points** (one each): ☐ definition · ☐ two examples · ☐ column stands alone

**Study again**: Day 12, section 4

### 5.10 Question 30: The ACID properties

**Say it** (about 60 seconds):

> *Atomicity*: all or nothing. *Consistency*: the rules of the database are true before and after. *Isolation*: parallel transactions do not disturb each other. *Durability*: after the commit, the data is safe, even if the power fails, because of the transaction log.
>
> Example: transferring a patient. Free the old bed and occupy the new one, both or neither.

**Show it:**

```sql
CREATE TABLE beds(no INT PRIMARY KEY, patient TEXT UNIQUE);
INSERT INTO beds VALUES (1, 'Asha'), (2, 'Ravi');
BEGIN;
UPDATE beds SET patient = NULL WHERE no = 1;
-- now the program crashes, before Asha has a new bed
ROLLBACK;                                                   -- the database does this itself after a crash
SELECT * FROM beds;
```
**Result**:

| no | patient |
|----|---------|
| 1  | Asha    |
| 2  | Ravi    |

| The interviewer asks next | Short answer |
|---|---|
| Which letter do indexes belong to? | None, they are only for speed |
| Which one is configurable? | Isolation, with the levels |
| And in microservices? | No common ACID: saga and *eventual consistency* |

**Points** (one each): ☐ four terms explained · ☐ one example · ☐ log for durability

**Study again**: Day 12, section 7

### 5.11 Question 31: Isolation levels and dirty reads

**Say it** (about 90 seconds):

> A *dirty read* reads data that another transaction has not committed yet and may still roll back. *Non-repeatable read*: the same row has a different value the second time. *Phantom*: a repeated search finds new rows.
>
> *Read uncommitted* allows everything. *Read committed* prevents dirty reads; this is the default in SQL Server. *Repeatable read* also protects the rows that were read. *Serializable* prevents phantoms as well. The stricter, the more waiting. *Snapshot* works with versions of rows, so readers do not block writers.

| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| Read uncommitted | possible | possible | possible |
| Read committed | – | possible | possible |
| Repeatable read | – | – | possible |
| Serializable | – | – | – |

| The interviewer asks next | Short answer |
|---|---|
| What does `WITH (NOLOCK)` do? | *Read uncommitted* for this table: faster, but possibly wrong, double or missing rows |
| What is a *lost update*? | Two read the same value and both write. `@Version`, or `UPDATE … SET n = n - 1 WHERE n > 0` |
| What is the default in MySQL? | *Repeatable read* |

**Points** (one each): ☐ three phenomena · ☐ four levels · ☐ trade-off

**Study again**: Day 12, section 7

### 5.12 Question 32: A stored procedure with error handling

**Say it** (about 120 seconds):

> I write `SET NOCOUNT ON` and `SET XACT_ABORT ON`, then `BEGIN TRY` with the transaction. In `CATCH`, I roll back if a transaction is open, write the error to a log table, and pass it on with `THROW`. So the caller finds out about it.

**Show it** (T-SQL, not run here):

```sql
CREATE OR ALTER PROCEDURE dbo.usp_transfer_patient @patient_id INT, @from_bed INT, @to_bed INT
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;
    BEGIN TRY
        BEGIN TRANSACTION;
        UPDATE beds SET patient_id = NULL        WHERE bed_no = @from_bed AND patient_id = @patient_id;
        IF @@ROWCOUNT = 0 THROW 50001, 'The patient is not in this bed.', 1;

        UPDATE beds SET patient_id = @patient_id WHERE bed_no = @to_bed AND patient_id IS NULL;
        IF @@ROWCOUNT = 0 THROW 50002, 'The new bed is occupied.', 1;
        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        IF XACT_STATE() <> 0 ROLLBACK TRANSACTION;
        INSERT INTO error_log(proc_name, message, happened_at) VALUES (ERROR_PROCEDURE(), ERROR_MESSAGE(), SYSDATETIME());
        THROW;
    END CATCH
END;
```

The condition `patient_id IS NULL` in the second `UPDATE` prevents two people from occupying the same bed at the same time. Checking first with a `SELECT` would not be safe.

| The interviewer asks next | Short answer |
|---|---|
| What does `XACT_ABORT` do? | With almost every runtime error, the whole transaction is aborted |
| Why log **after** the rollback? | Otherwise the log entry would be rolled back as well |
| How do you call it from Java? | `CallableStatement`, `SimpleJdbcCall`, or `@Procedure` in Spring Data |
| Procedure or function? | A function returns a value, can be used in `SELECT` and must not change data |

**Points** (one each): ☐ `TRY … CATCH` · ☐ `ROLLBACK` with check · ☐ `THROW`

**Study again**: Day 12, section 5

### 5.13 Question 33: Normalization up to the third normal form

**Say it** (about 90 seconds):

> The aim: each fact is stored only once. First normal form: only single values, no lists in a column. Second: with a composite key, each column depends on the **whole** key. Third: no column depends on another non-key column.
>
> Memory aid: the key, the whole key, and nothing but the key. For reports, one sometimes deliberately goes back, so that fewer joins are needed.

**Show it:**

```sql
-- 1NF broken: the list cannot be searched reliably
WITH bad(patient, drugs) AS (VALUES ('Asha', 'aspirin,codeine'), ('Ravi', 'dihydrocodeine'))
SELECT patient, drugs FROM bad WHERE drugs LIKE '%codeine%';
```
**Result**:

| patient |      drugs      |
|---------|-----------------|
| Asha    | aspirin,codeine |
| Ravi    | dihydrocodeine  |

*Ravi* gets a different drug, but is found as well. With a table `patient_drugs(patient_id, drug_id)`, this could not happen.

| The interviewer asks next | Short answer |
|---|---|
| Example of a violation of 2NF? | `(order_id, product_id, product_name)`: the name depends only on the product |
| Of 3NF? | `(patient_id, ward_id, ward_name)`: the name depends on the ward |
| When do you denormalize? | For reports and lists with many reads, if someone takes care of the copies |

**Points** (one each): ☐ each fact once · ☐ 1NF, 2NF, 3NF with examples · ☐ deliberate denormalization

**Study again**: Day 12, section 6

### 5.14 Question 34: Deadlock in the database

**Say it** (about 75 seconds):

> Two transactions wait for each other's locks. The database notices this and ends one of them with an error, in SQL Server number 1205. The application should repeat this transaction.
>
> To prevent it: always change tables in the same order, keep transactions short, create matching indexes so that fewer rows are locked, and make no calls to other systems within a transaction.

**Show it:**

```java
static <T> T retry(int max, Callable<T> work) throws Exception {
    for (int i = 1; ; i++) {
        try { return work.call(); }
        catch (java.sql.SQLTransactionRollbackException e) {                   // deadlock victim
            if (i == max) throw e;
            System.out.println("attempt " + i + " was the victim, trying again");
            // random pause, otherwise they meet again
            Thread.sleep(ThreadLocalRandom.current().nextInt(10, 30) * i);
        }
    }
}
var n = new AtomicInteger();
System.out.println(retry(3, () -> {
    if (n.incrementAndGet() < 3) throw new java.sql.SQLTransactionRollbackException("deadlock", "40001", 1205);
    return "saved";
}));
```
**Output**:
```
attempt 1 was the victim, trying again
attempt 2 was the victim, trying again
saved
```

| The interviewer asks next | Short answer |
|---|---|
| Deadlock or blocking? | Blocking ends when the other one is finished; a deadlock never does |
| How do you analyse one? | Deadlock graph from *Extended Events* in SQL Server |
| What must be repeated? | The **whole** transaction, not only the last statement |

**Points** (one each): ☐ definition and victim · ☐ same order, short · ☐ repeat

**Study again**: Day 12, section 7

### 5.15 Question 35: `DELETE`, `TRUNCATE`, `DROP`

**Say it** (about 45 seconds):

> `DELETE` removes selected rows, with `WHERE`, logs each row and triggers run. `TRUNCATE` empties the whole table quickly and resets the identity counter. `DROP` removes the table itself, with its structure and rights.

| | `DELETE` | `TRUNCATE` | `DROP` |
|---|---|---|---|
| Removes | Selected rows | All rows | The table |
| `WHERE` | Yes | No | No |
| Triggers | Yes | No (SQL Server) | No |
| Identity counter | Stays | Starts again | Gone |
| Category | DML | DDL | DDL |

| The interviewer asks next | Short answer |
|---|---|
| Can `TRUNCATE` be rolled back? | In SQL Server and PostgreSQL within a transaction yes; in MySQL and Oracle no |
| When is `TRUNCATE` refused? | If a foreign key refers to the table |
| Delete ten million rows? | In portions, for example 5,000 at a time, otherwise the log grows and the table is locked |

**Points** (one each): ☐ rows / all rows / table · ☐ `WHERE` and triggers only with `DELETE` · ☐ rollback depends on the database

**Study again**: Day 11, section 3

---

## 6. SQL on Paper: Eight More Tasks

Cover the solution. Write the query on paper, then calculate the result by hand with the tables from section 2.4. Only then compare.

### 6.1 Task S1: Departments Without Employees

**One row means**: one department.

```sql
SELECT d.name
FROM departments d
WHERE NOT EXISTS (SELECT 1 FROM employees e WHERE e.dept_id = d.id);
```
**Result**:

| name  |
|-------|
| Legal |

**The trap**: `NOT IN` looks the same, but Hari has `dept_id = NULL`:

```sql
SELECT d.name FROM departments d
WHERE d.id NOT IN (SELECT dept_id FROM employees);
```
**Result**:

*(no rows)*

A comparison with `NULL` is neither true nor false, so no row ever passes. ✅ Say: "I use `NOT EXISTS`, because it also works with `NULL`."

### 6.2 Task S2: Running Total of the Bills

**Task**: for each patient, list the visits in order, with the bill and the sum so far.

**One row means**: one visit. So no `GROUP BY`, but a window function.

```sql
SELECT p.name, v.admitted, v.bill,
       SUM(v.bill) OVER (PARTITION BY v.patient_id ORDER BY v.admitted, v.id) AS so_far
FROM visits v JOIN patients p ON p.id = v.patient_id
ORDER BY p.name, v.admitted;
```
**Result**:

| name  |  admitted  | bill  | so_far |
|-------|------------|-------|--------|
| Amit  | 2024-01-05 | 70000 | 70000  |
| Amit  | 2024-02-10 | 1500  | 71500  |
| Amit  | 2024-02-15 | 15000 | 86500  |
| Bina  | 2024-01-20 | 18000 | 18000  |
| Bina  | 2024-03-05 | 1100  | 19100  |
| Carl  | 2023-12-15 | 1200  | 1200   |
| Carl  | 2024-02-01 | NULL  | 1200   |
| Divya | 2024-02-28 | 900   | 900    |

**Speak about**: Carl's open stay has no bill. `SUM` skips `NULL`, so the total stays at 1200. And `v.id` in the `ORDER BY` ensures a fixed order if there are two visits on one day.

### 6.3 Task S3: Find Duplicates and Keep One

```sql
WITH mails(id, email) AS (VALUES (1, 'a@example.com'), (2, 'b@example.com'), (3, 'A@example.com'), (4, 'a@example.com'))
SELECT LOWER(email) AS email, COUNT(*) AS times, MIN(id) AS keep
FROM mails
GROUP BY LOWER(email)
HAVING COUNT(*) > 1;
```
**Result**:

|     email     | times | keep |
|---------------|-------|------|
| a@example.com | 3     | 1    |

**Delete in SQL Server** (not run here):

```sql
WITH numbered AS (
  SELECT id, ROW_NUMBER() OVER (PARTITION BY LOWER(email) ORDER BY id) AS n FROM mails
)
DELETE FROM numbered WHERE n > 1;
```

**Speak about**: "Afterwards, I would create a unique index, otherwise the duplicates come back."

### 6.4 Task S4: Days Since the Previous Visit

```sql
SELECT p.name, v.admitted,
       LAG(v.admitted) OVER (PARTITION BY v.patient_id ORDER BY v.admitted) AS previous,
       CAST(JULIANDAY(v.admitted) - JULIANDAY(LAG(v.discharged) OVER (PARTITION BY v.patient_id ORDER BY v.admitted)) AS INT) AS days_at_home
FROM visits v JOIN patients p ON p.id = v.patient_id
WHERE v.patient_id IN (1, 2)
ORDER BY p.name, v.admitted;
```
**Result**:

| name |  admitted  |  previous  | days_at_home |
|------|------------|------------|--------------|
| Amit | 2024-01-05 | NULL       | NULL         |
| Amit | 2024-02-10 | 2024-01-05 | 29           |
| Amit | 2024-02-15 | 2024-02-10 | 5            |
| Bina | 2024-01-20 | NULL       | NULL         |
| Bina | 2024-03-05 | 2024-01-20 | 43           |

In SQL Server: `DATEDIFF(DAY, previous_discharged, admitted)`. The first visit of each patient has no predecessor, so `NULL`. A typical continuation: "Show all patients who came back within 30 days." → put this query into a CTE and filter outside.

### 6.5 Task S5: Turn Rows Into Columns

**Task**: number of visits per month and ward, with the wards as columns.

```sql
SELECT SUBSTR(admitted, 1, 7) AS month,
       SUM(CASE WHEN ward = 'ICU' THEN 1 ELSE 0 END) AS icu,
       SUM(CASE WHEN ward = 'ER'  THEN 1 ELSE 0 END) AS er,
       SUM(CASE WHEN ward = 'OPD' THEN 1 ELSE 0 END) AS opd,
       COUNT(*) AS total
FROM visits
GROUP BY SUBSTR(admitted, 1, 7)
ORDER BY month;
```
**Result**:

|  month  | icu | er | opd | total |
|---------|-----|----|-----|-------|
| 2023-12 | 0   | 0  | 1   | 1     |
| 2024-01 | 1   | 1  | 0   | 2     |
| 2024-02 | 1   | 1  | 2   | 4     |
| 2024-03 | 0   | 0  | 1   | 1     |

**Speak about**: `COUNT(CASE WHEN … THEN 1 END)` works as well, but `COUNT(CASE WHEN … THEN 1 ELSE 0 END)` counts **everything**, because 0 is not `NULL`.

### 6.6 Task S6: People Who Work on All Projects of Bilal

**Task**: who works on every project that Bilal works on? (*relational division*)

```sql
SELECT e.name, COUNT(*) AS common_projects
FROM assignments a JOIN employees e ON e.id = a.emp_id
WHERE a.project_id IN (SELECT project_id FROM assignments WHERE emp_id = 2)
GROUP BY e.id, e.name
HAVING COUNT(*) = (SELECT COUNT(*) FROM assignments WHERE emp_id = 2);
```
**Result**:

| name  | common_projects |
|-------|-----------------|
| Bilal | 2               |

Only Bilal. **Speak about**: "Should Bilal appear in the result?" Such a question shows that you check the result, not only the syntax.

### 6.7 Task S7: The Most Expensive Visit of Each Patient, With All Columns

**The wrong first idea**: `GROUP BY patient_id` with `MAX(bill)`, but then the ward is missing, or in MySQL without strict mode, it is any ward.

```sql
WITH ranked AS (
  SELECT v.*, ROW_NUMBER() OVER (PARTITION BY patient_id ORDER BY bill DESC, id) AS n
  FROM visits v WHERE bill IS NOT NULL
)
SELECT p.name, r.ward, r.admitted, r.bill
FROM patients p LEFT JOIN ranked r ON r.patient_id = p.id AND r.n = 1
ORDER BY p.name;
```
**Result**:

| name  | ward |  admitted  | bill  |
|-------|------|------------|-------|
| Amit  | ICU  | 2024-01-05 | 70000 |
| Bina  | ER   | 2024-01-20 | 18000 |
| Carl  | OPD  | 2023-12-15 | 1200  |
| Divya | OPD  | 2024-02-28 | 900   |
| Emil  | NULL | NULL       | NULL  |

The condition `r.n = 1` is in the `ON`. In `WHERE`, Emil would disappear.

### 6.8 Task S8: Was the ICU Ever Occupied Twice at the Same Time?

**Two periods overlap if each one starts before the other one ends.** An open stay ends "never".

```sql
SELECT p1.name AS first, p2.name AS second, a.admitted, b.admitted AS admitted_2
FROM visits a
JOIN visits b ON b.id > a.id AND b.ward = a.ward
             AND b.admitted <= COALESCE(a.discharged, '9999-12-31')
             AND a.admitted <= COALESCE(b.discharged, '9999-12-31')
JOIN patients p1 ON p1.id = a.patient_id JOIN patients p2 ON p2.id = b.patient_id
WHERE a.ward = 'ICU';
```
**Result**:

*(no rows)*

No overlap in our data: Amit left on 12 January, Carl came on 1 February. `b.id > a.id` prevents each pair from appearing twice and each row from being compared with itself.

### 6.9 How Did You Do?

| Task | Tables right | Result right | Spoken about edge cases |
|---|---|---|---|
| S1 without employees | ☐ | ☐ | ☐ `NOT IN` with `NULL` |
| S2 running total | ☐ | ☐ | ☐ same day, missing bill |
| S3 duplicates | ☐ | ☐ | ☐ unique index afterwards |
| S4 previous visit | ☐ | ☐ | ☐ first visit |
| S5 rows into columns | ☐ | ☐ | ☐ `ELSE 0` with `COUNT` |
| S6 all projects | ☐ | ☐ | ☐ the person themselves |
| S7 top row per group | ☐ | ☐ | ☐ patients without visits |
| S8 overlap | ☐ | ☐ | ☐ open stay |

---

## 7. Code Review Round: Spring

The interviewer shows code and asks: "Would you approve this pull request?" Take one minute per example.

### 7.1 Admission With a Bill

An admission is saved, then the insurance is asked. If that fails, nothing should be saved.

```java
@Entity class Stay {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) Long id;
    String name;
    Stay() {}
    Stay(String n) { name = n; }
}
class InsuranceException extends Exception { InsuranceException(String m) { super(m); } }
@Service class AdmissionService {
    @Autowired EntityManager em;
    @Transactional public void admit(String name) throws InsuranceException {
        em.persist(new Stay(name));
        throw new InsuranceException("not reachable");
    }
}
try {
    bean(AdmissionService.class).admit("Asha");
} catch (Exception e) { System.out.println("error: " + e.getMessage()); }
tx("", () -> System.out.println("saved anyway: "
        + em.createQuery("select count(s) from Stay s", Long.class).getSingleResult()));
```
**Output**:
```
error: not reachable
saved anyway: 1
```

**What is wrong?** `InsuranceException` is a checked exception, so Spring **commits**. Second problem: the call to the insurance keeps the transaction and the database connection open while waiting.

**Better:**

```java
@Entity class Stay {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) Long id;
    String name;
    Stay() {}
    Stay(String n) { name = n; }
}
class InsuranceException extends RuntimeException { InsuranceException(String m) { super(m); } }
@Service class AdmissionStore {
    @Autowired EntityManager em;
    @Transactional public void save(String name) { em.persist(new Stay(name)); }
}
@Service class AdmissionService {
    @Autowired AdmissionStore store;
    // ask first, then a short transaction
    public void admit(String name) { askInsurance(name); store.save(name); }
    void askInsurance(String name) { throw new InsuranceException("not reachable"); }
}
try {
    bean(AdmissionService.class).admit("Asha");
} catch (Exception e) { System.out.println("error: " + e.getMessage()); }
tx("", () -> System.out.println("saved: "
        + em.createQuery("select count(s) from Stay s", Long.class).getSingleResult()));
```
**Output**:
```
error: not reachable
saved: 0
```

### 7.2 The List of Patients

The page shows name and number of admissions.

```java
tx("", () -> {
    for (String n : List.of("Asha", "Ravi", "Meera")) {
        var p = new Patient(n, "ICU");
        p.addAdmission(new Admission("a"));
        p.addAdmission(new Admission("b"));
        em.persist(p);
    }
});

tx("page", () -> {
    for (Patient p : em.createQuery("select p from Patient p", Patient.class).getResultList())
        System.out.println(p.getName() + " " + p.getAdmissions().size());
});
```
**Output**:
```
-- page
SQL: select p1_0.id,p1_0.name,p1_0.ward from patients p1_0
SQL: select a1_0.patient_id,a1_0.id,a1_0.reason from admissions a1_0 where a1_0.patient_id=?
Asha 2
SQL: select a1_0.patient_id,a1_0.id,a1_0.reason from admissions a1_0 where a1_0.patient_id=?
Ravi 2
SQL: select a1_0.patient_id,a1_0.id,a1_0.reason from admissions a1_0 where a1_0.patient_id=?
Meera 2
```

**What is wrong?** N+1: four statements for three patients. And all admissions are loaded, only to count them.

**Better:**

```java
record Row(String name, long count) { }
tx("", () -> {
    for (String n : List.of("Asha", "Ravi", "Meera")) {
        var p = new Patient(n, "ICU");
        p.addAdmission(new Admission("a"));
        p.addAdmission(new Admission("b"));
        em.persist(p);
    }
});

tx("page", () -> em.createQuery("select p.name, count(a) from Patient p left join p.admissions a group by p.id, p.name order by p.id", Object[].class)
        .getResultList().forEach(r -> System.out.println(new Row((String) r[0], (Long) r[1]))));
```
**Output**:
```
-- page
SQL: select p1_0.name,count(a1_0.id) from patients p1_0 left join admissions a1_0 on p1_0.id=a1_0.patient_id group by p1_0.id,p1_0.name order by p1_0.id
Row[name=Asha, count=2]
Row[name=Ravi, count=2]
Row[name=Meera, count=2]
```

In a repository, you would use a constructor expression (`select new …`) or an interface projection. `left join`, so that patients without admissions do not disappear.

### 7.3 A Counter in the Controller

Each response should contain the name of the logged-in person.

```java
@Component class GreetingController {
    private String user;                                    // ❌ one field for ALL requests
    String greet(String name) { user = name; pause(); return "hello " + user; }
    void pause() { try { Thread.sleep(400); } catch (InterruptedException e) { } }
}
try (var ctx = new AnnotationConfigApplicationContext(GreetingController.class)) {
    var c = ctx.getBean(GreetingController.class);
    var a = CompletableFuture.supplyAsync(() -> c.greet("asha")); Thread.sleep(100);
    var b = CompletableFuture.supplyAsync(() -> c.greet("ravi"));
    System.out.println("asha gets: " + a.join() + ", ravi gets: " + b.join());
}
```
**Output**:
```
asha gets: hello ravi, ravi gets: hello ravi
```

**What is wrong?** The bean is a singleton. A field is shared by all threads, so Asha sees Ravi's name. In a hospital, this is a data protection incident. In the tests with one user, everything was fine.

**Better:**

```java
// local values only
@Component class GreetingController { String greet(String name) { return "hello " + name; } }
try (var ctx = new AnnotationConfigApplicationContext(GreetingController.class)) {
    var c = ctx.getBean(GreetingController.class);
    System.out.println(CompletableFuture.supplyAsync(() -> c.greet("asha")).join());
}
```
**Output**:
```
hello asha
```

### 7.4 Search by Name

The search text comes directly from the browser.

```java
tx("", () -> { em.persist(new Patient("Asha", "ICU")); em.persist(new Patient("Ravi", "ER")); });
String input = "x' or '1'='1";
tx("", () -> System.out.println("found: "
        + em.createNativeQuery("select name from patients where name = '" + input + "'").getResultList()));
```
**Output**:
```
found: [Asha, Ravi]
```

**What is wrong?** SQL injection. The input becomes part of the command, and everybody sees all patients.

**Better:**

```java
tx("", () -> { em.persist(new Patient("Asha", "ICU")); em.persist(new Patient("Ravi", "ER")); });
String input = "x' or '1'='1";
tx("", () -> System.out.println("found: "
        + em.createNativeQuery("select name from patients where name = :n").setParameter("n", input)
                .getResultList()));
```
**Output**:
```
found: []
```

The same applies in stored procedures: dynamic SQL only over `sp_executesql` with parameters.

### 7.5 Calling Another Service

A dashboard asks a second service for laboratory values.

```java
Callable<String> labService = () -> { Thread.sleep(3000); return "values"; };  // is slow today
long t = System.nanoTime();
String values = labService.call();                          // ❌ no timeout
System.out.println(values + " after more than 2 seconds: " + (System.nanoTime() - t > 2e9));
```
**Output**:
```
values after more than 2 seconds: true
```

**What is wrong?** No timeout. If the laboratory service hangs, all threads of our application hang after a short time, although we ourselves have no error.

**Better:**

```java
Supplier<String> labService = () -> {
    try { Thread.sleep(3000); } catch (InterruptedException e) { }
    return "values";
};
long t = System.nanoTime();
String values = CompletableFuture.supplyAsync(labService).orTimeout(200, TimeUnit.MILLISECONDS)
        .exceptionally(e -> "currently not available").join();
System.out.println(values + ", under 1 second: " + (System.nanoTime() - t < 1e9));
```
**Output**:
```
currently not available, under 1 second: true
```

With `RestClient`, set the timeouts for connecting and reading in the request factory. With many errors, add a circuit breaker.

### 7.6 Returning the Entity

The controller returns the user object as it comes from the database.

```java
@SpringBootApplication class App { }
class UserEntity {
    public long id = 7;
    public String name = "asha";
    public String passwordHash = "$2a$10$abc";
    public boolean admin = false;
}
@RestController class Users {
    @GetMapping("/users/7") UserEntity one() { return new UserEntity(); }
    @PostMapping("/users") String add(@RequestBody UserEntity u) { return u.name + " admin=" + u.admin; }
}
```
**Requests and responses**:
```http
GET /users/7
→ 200 OK   application/json
{"id":7,"name":"asha","passwordHash":"$2a$10$abc","admin":false}

POST /users {"name":"ravi","admin":true}
→ 200 OK   text/plain;charset=UTF-8
ravi admin=true
```

**What is wrong?** Two gaps at once: the password hash leaves the server, and anybody can make themselves an administrator (*mass assignment*).

**Better:**

```java
@SpringBootApplication class App { }
class UserEntity { long id = 7; String name = "asha"; String passwordHash = "$2a$10$abc"; boolean admin; }
record UserResponse(long id, String name) { }
record NewUser(@NotBlank String name) { }
@RestController class Users {
    @GetMapping("/users/7") UserResponse one() {
        var u = new UserEntity();
        return new UserResponse(u.id, u.name);
    }
    @PostMapping("/users") String add(@Valid @RequestBody NewUser u) { return u.name() + " admin=false"; }
}
```
**Requests and responses**:
```http
GET /users/7
→ 200 OK   application/json
{"id":7,"name":"asha"}

POST /users {"name":"ravi","admin":true}
→ 200 OK   text/plain;charset=UTF-8
ravi admin=false
```

The additional field `admin` is simply ignored.

### 7.7 Review Checklist for Spring Code

```
 ☐ Constructor injection, no changeable fields in beans
 ☐ Is @Transactional on public service methods, and does the call come from outside?
 ☐ Which exceptions do NOT roll back?
 ☐ Queries in a loop? Relation without JOIN FETCH?
 ☐ Entity in the response instead of a DTO?
 ☐ Is the input validated, does @Valid stand there?
 ☐ Calls to other systems: timeout? within a transaction?
 ☐ Passwords, tokens or patient data in the log or in the repository?
 ☐ Is there a test for the error case?
```

> [!TIP]
> **From Your Project**: the review of a stored procedure works the same way. If you really have worked on procedures for the supply-chain project, prepare one example of an improvement: what was slow, how you found it, what you changed, and how you measured it. If you do not have exact numbers, do not invent any: "noticeably faster, I do not remember the exact value".

---

## 8. From Question to Conversation

### 8.1 A Chain About Transactions

An invented example. Read it with two voices.

> **Interviewer**: Where do you put `@Transactional`?
>
> **You**: On the public methods of the service. That is where a business operation starts and ends.
>
> **Interviewer**: Why not on the repository?
>
> **You**: Then each statement would have its own transaction. If the second one fails, the first one is already saved.
>
> **Interviewer**: Your method throws an exception, but the data is saved anyway. What could be the reason?
>
> **You**: The most common one: a checked exception. Then a call from within the same class, so that the proxy is skipped. Or somebody catches the exception inside and does not pass it on.
>
> **Interviewer**: The audit entry should also be there if the main operation fails.
>
> **You**: Then I put it into a second bean with `REQUIRES_NEW`. But it needs a second connection from the pool, so I would not do that in a loop.
>
> **Interviewer**: And if the operation also has to send a mail?
>
> **You**: That would be a separate step. A mail cannot be rolled back. I would send it only after the commit, for example with `@TransactionalEventListener`.
>
> **Interviewer**: What if the server crashes between commit and mail?
>
> **You**: Then the mail is lost. If that is not acceptable, I write a task into a table in the same transaction, and a job sends it. That is the outbox idea.

**Notice**: the candidate draws a border several times: "that would be a separate step". Knowing where a tool ends is worth more than knowing all its options.

### 8.2 A Chain About a Slow Page

> **Interviewer**: A page needs eight seconds. What do you do?
>
> **You**: First measure where the time goes: database, other services or our own code. I would look at the log with times, or at the SQL.
>
> **Interviewer**: There are 201 SQL statements.
>
> **You**: That looks like N+1: one for the list and one for each of the 200 rows. I would load the relation with a `JOIN FETCH` or directly query a DTO.
>
> **Interviewer**: Now there is one statement, but it still takes four seconds.
>
> **You**: Then the execution plan. I look for a scan of a large table, and whether the condition can use an index.
>
> **Interviewer**: It says `WHERE CONVERT(date, created_at) = @day`.
>
> **You**: The function prevents the search in the index. I would write a range: from the day up to, but not including, the next day. And check whether there is an index on `created_at`.
>
> **Interviewer**: Now it is 50 milliseconds. Finished?
>
> **You**: Almost. I would add a test for the number of statements, and page the list. 200 rows today are perhaps 20,000 next year.

The order was: **measure, find the cause, repair, protect**. Those who begin with "I'd add a cache" have skipped the first two steps.

### 8.3 A Chain About Microservices

> **Interviewer**: Did your project use microservices?
>
> **You**: No, it was one Spring Boot application, deployed as a whole. For our team size, that was right.
>
> **Interviewer**: What would you cut out first if you had to?
>
> **You**: The notifications. They have few connections, may be late, and their load is different.
>
> **Interviewer**: How do the two parts communicate?
>
> **You**: Over events. The main application reports *patient discharged*, and the notification service decides what to send.
>
> **Interviewer**: What gets more difficult?
>
> **You**: Finding errors: one operation is now in two logs. I would pass on a correlation ID. And messages may arrive twice, so the receiver has to remember what it has already sent.

**"We didn't need them" is a good answer.** Many teams regret an early split. What matters is that you can give reasons.

### 8.4 Answers That Sound Learned by Heart

| Sounds like a book | Sounds like experience |
|---|---|
| "Spring provides loose coupling." | "I can replace the mail service with a fake in the test, without touching the service." |
| "Microservices are scalable." | "Only the search was under load. With a monolith, we would have to start everything twice." |
| "Indexes improve performance." | "The query searched all rows because there was a function on the date column." |
| "`@Transactional` manages transactions." | "If the second insert fails, the first one is gone as well. That is what I need for a transfer." |
| "JWT is stateless." | "The second server can check the token without asking anybody. In return, logging out is difficult." |

Only use the right-hand column where it is **true** for you. Otherwise, begin with: "For example, if …"

---

## 9. Evaluation and Gap Analysis

### 9.1 Your Result

| Part | Maximum | Mine | Percent |
|---|---|---|---|
| A: Spring (15) | 45 | `____` | `____` |
| B: Microservices (5) | 15 | `____` | `____` |
| C: SQL (15) | 45 | `____` | `____` |
| D: two paper tasks, one review | 9 | `____` | `____` |
| **Total** | **114** | `____` | `____` |

| Percent | Next step |
|---|---|
| Above 85 | Only the ❌ topics, then on to Day 27 |
| 65–85 | Today the two weakest topics, tomorrow repeat the ⚠️ questions |
| Below 65 | Study Days 13–18 and 11–12 again for the weakest part before the next mock |

### 9.2 Knowing or Only Recognizing?

You read a model answer and think: "I knew that." Often you only **recognized** it. The test: close the file and explain the topic to an empty chair. If you get stuck, it was only recognition.

| Topic | Say it without looking | Done |
|---|---|---|
| Bean life cycle | Draw the five steps | ☐ |
| Auto-configuration | From `@SpringBootApplication` to the finished bean | ☐ |
| `@Transactional` | Three cases in which it does **not** work | ☐ |
| N+1 | Draw the SQL statements for three patients | ☐ |
| JWT | The path of a request, from login to 403 | ☐ |
| Circuit breaker | Three states with arrows | ☐ |
| Window functions | A table with a tie and three columns | ☐ |
| Indexes | Why `(ward, admitted)` does not help with `WHERE admitted = …` | ☐ |

### 9.3 The Most Common Gaps

**Gap 1 — "`@Transactional` always works."** Not for a call within the same class. The proof:

```java
@Service class Calls {
    @Transactional public void inner() {
        System.out.println("transaction active: "
                + TransactionSynchronizationManager.isActualTransactionActive());
    }
    public void outer() { inner(); }                        // this.inner(), past the proxy
}
bean(Calls.class).inner();
bean(Calls.class).outer();
```
**Output**:
```
transaction active: true
transaction active: false
```

**Gap 2 — "I must call `save()` after every change."** Not within a transaction. Hibernate notices the change itself (*dirty checking*):

```java
tx("", () -> em.persist(new Patient("Asha", "ER")));
tx("change without save", () -> em.find(Patient.class, 1L).setWard("ICU"));
```
**Output**:
```
-- change without save
SQL: select p1_0.id,p1_0.name,p1_0.ward from patients p1_0 where p1_0.id=?
SQL: update patients set name=?,ward=? where id=?
```

**Gap 3 — "`COUNT(*)` and `COUNT(column)` are the same."**

```sql
SELECT COUNT(*) AS all_rows, COUNT(bill) AS with_bill, COUNT(DISTINCT patient_id) AS patients,
       ROUND(AVG(bill), 1) AS avg_bill, ROUND(SUM(bill) * 1.0 / COUNT(*), 1) AS open_as_zero
FROM visits;
```
**Result**:

| all_rows | with_bill | patients | avg_bill | open_as_zero |
|----------|-----------|----------|----------|--------------|
| 8        | 7         | 4        | 15385.7  | 13462.5      |

`AVG` skips the open bill. Whether `NULL` should count as 0 is a question for the business side, not a detail.

**Gap 4 — "The order of the query is the order of execution."** It explains many error messages:

```
 written:    SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY
 calculated: FROM → WHERE → GROUP BY → HAVING → SELECT (with windows) → DISTINCT → ORDER BY → LIMIT
```

Therefore a window function cannot be in `WHERE`, but it can be in `ORDER BY`.

**Gap 5 — "A retry never does any harm."**

```java
var charged = new AtomicInteger();
var seen = ConcurrentHashMap.<String>newKeySet();
// charged, but the answer gets lost
Supplier<Boolean> payment = () -> { charged.addAndGet(500); return false; };
for (int i = 0; i < 3 && !payment.get(); i++) { }
System.out.println("without a key: " + charged);
charged.set(0);
Function<String, Boolean> safe = key -> { if (seen.add(key)) charged.addAndGet(500); return false; };
for (int i = 0; i < 3 && !safe.apply("order-7"); i++) { }
System.out.println("with an idempotency key: " + charged);
```
**Output**:
```
without a key: 1500
with an idempotency key: 500
```

**Gap 6 — "A bean is thread-safe because Spring manages it."**

```java
@Service class Stats { int requests; void hit() { requests++; } }
try (var ctx = new AnnotationConfigApplicationContext(Stats.class)) {
    var s = ctx.getBean(Stats.class);
    try (var pool = Executors.newFixedThreadPool(8)) {
        for (int i = 0; i < 8; i++) pool.submit(() -> { for (int k = 0; k < 50_000; k++) s.hit(); });
    }
    System.out.println("all counted: " + (s.requests == 400_000));
}
```
**Output**:
```
all counted: false
```

### 9.4 Your List

| Question | Cause (knowledge, speaking, mix-up) | Action today | Done |
|---|---|---|---|
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |

**Compare with yesterday**: is there a pattern in both lists, for example "talked too long" or "forgot edge cases"? One general habit brings more than ten individual facts.

---

## 10. Common Mistakes

### Mistake 1: Answering With Annotations Only

"For this I use `@Transactional`." And what does it do? ✅ First the effect, then the annotation.

### Mistake 2: Saying "Best Practice" Instead of a Reason

✅ "Constructor injection, because then I can make the fields final and need no Spring in the test."

### Mistake 3: Writing `SELECT` First

You begin with the columns and get lost. ✅ What is one row of the result? Then `FROM`, `JOIN`, `WHERE`, and only then `SELECT`.

### Mistake 4: Forgetting the People Without a Partner

```sql
SELECT p.name, COUNT(v.id) AS visits FROM patients p JOIN visits v ON v.patient_id = p.id GROUP BY p.name HAVING COUNT(v.id) < 2;
```
**Result**:

| name  | visits |
|-------|--------|
| Divya | 1      |

Emil with zero visits is missing. ✅ "Fewer than two" includes zero, so `LEFT JOIN`.

### Mistake 5: Passing Off a Tutorial as Project Experience

"We used Kafka" — and at the question "How many partitions?" the story ends. ✅ "I know it from an example project. In production, we used …"

### Mistake 6: Microservices as the Answer to Everything

✅ Name the price first: network, data, operation. Then the reason for which it is worth it.

### Mistake 7: Suggesting a Cache Before Measuring

The query was missing an index, and now there is old data in addition. ✅ Measure → query → index → only then the cache.

### Mistake 8: Overlooking the Checked Exception

The method throws an `IOException`, and half of the data is saved. ✅ `rollbackFor = Exception.class`, or own unchecked exceptions.

### Mistake 9: Silent Dialect

`LIMIT` in SQL Server, `TOP` in MySQL. ✅ Say it: "In MySQL with `LIMIT`; in SQL Server it would be `OFFSET … FETCH`." This is one more point, not one less.

### Mistake 10: Not Testing on Paper

Three minutes are left, and you say "done". ✅ Go through it with two rows and one `NULL`. Many mistakes can still be found then.

---

## 11. Interview Questions & Answers

New questions for the second round.

### Category A: Spring Core and Boot (9 Questions)

---

**Q1 🟢: What is the difference between Spring and Spring Boot?**

**Answer**: Spring is the framework: container, MVC, transactions, security. Spring Boot adds auto-configuration, starters, an embedded server and tools for operation. Boot does not replace Spring, it configures it.

---

**Q2 🟡: How do you inject all implementations of an interface?**

**Answer**: As a `List` or as a `Map` with the bean name as key. `@Order` determines the order. That is how a strategy without `if` is built.

```java
interface Exporter { String to(); }
@Component("pdf") @Order(2) class Pdf implements Exporter { public String to() { return "PDF"; } }
@Component("csv") @Order(1) class Csv implements Exporter { public String to() { return "CSV"; } }
@Component class Export { @Autowired List<Exporter> all; @Autowired Map<String, Exporter> byName; }
try (var ctx = new AnnotationConfigApplicationContext(Pdf.class, Csv.class, Export.class)) {
    var e = ctx.getBean(Export.class);
    System.out.println(e.all.stream().map(Exporter::to).toList() + " " + e.byName.get("pdf").to());
}
```
**Output**:
```
[CSV, PDF] PDF
```

---

**Q3 🟡: `@Primary` or `@Qualifier`?**

**Answer**: `@Primary` marks the default. `@Qualifier` selects a specific bean at the injection point and has priority.

```java
interface Store { String name(); }
@Component @Primary class Sql implements Store { public String name() { return "sql"; } }
@Component class Memory implements Store { public String name() { return "memory"; } }
@Component class User { @Autowired Store normal; @Autowired @Qualifier("memory") Store special; }
try (var ctx = new AnnotationConfigApplicationContext(Sql.class, Memory.class, User.class)) {
    var u = ctx.getBean(User.class);
    System.out.println(u.normal.name() + " " + u.special.name());
}
```
**Output**:
```
sql memory
```

---

**Q4 🟢: What does `@SpringBootApplication` consist of?**

**Answer**: `@SpringBootConfiguration` (a `@Configuration`), `@EnableAutoConfiguration` and `@ComponentScan`. Because the scan begins in the package of this class, it belongs in the topmost package.

---

**Q5 🟡: In what order are configuration values taken?**

**Answer**: Command line, then environment variables, then the profile file `application-prod.yml`, then `application.yml`, then default values. The further outside, the stronger. So the same JAR can run everywhere.

---

**Q6 🟡: What are profiles for?**

**Answer**: To activate beans and settings depending on the environment, for example `dev`, `test`, `prod`. Set with `spring.profiles.active`. Passwords do not belong in profile files, but in environment variables or a vault.

---

**Q7 🟡: `@Value` or `@ConfigurationProperties`?**

**Answer**: `@Value` for a single value. `@ConfigurationProperties` for a group: typed, checked with validation and in one place.

```java
@Component class Mail { @Value("${mail.host:localhost}") String host; @Value("#{2 * 30}") int seconds; }
try (var ctx = new AnnotationConfigApplicationContext(Mail.class)) {
    var m = ctx.getBean(Mail.class);
    System.out.println(m.host + " " + m.seconds);
}
```
**Output**:
```
localhost 60
```

---

**Q8 🟡: What does the Actuator offer?**

**Answer**: Endpoints for operation: `/actuator/health`, `metrics`, `info`, `loggers`. By default, only `health` is reachable over HTTP. The rest must be protected, because `env` and `heapdump` can reveal internal data.

---

**Q9 🔴: What is special about `@Configuration` compared with `@Component`?**

**Answer**: Spring creates a proxy of the class. If one `@Bean` method calls another, it gets the existing bean. In a normal `@Component`, it is an ordinary Java call and creates a second object.

```java
class Pool { }
class Repo { final Pool p; Repo(Pool p) { this.p = p; } }
@Configuration class Full {
    @Bean Pool pool() { return new Pool(); }
    @Bean Repo repo() { return new Repo(pool()); }
}
@Component class Lite { @Bean Pool pool() { return new Pool(); } @Bean Repo repo() { return new Repo(pool()); } }
for (var c : List.of(Full.class, Lite.class)) try (var ctx = new AnnotationConfigApplicationContext(c)) {
    System.out.println(c.getSimpleName() + ": same pool "
            + (ctx.getBean(Pool.class) == ctx.getBean(Repo.class).p));
}
```
**Output**:
```
Full: same pool true
Lite: same pool false
```

### Category B: Web, REST and Security (9 Questions)

---

**Q10 🟢: `@PathVariable`, `@RequestParam`, `@RequestBody`?**

**Answer**: Part of the path (`/patients/7`) for the identity, parameter after the question mark (`?ward=ICU`) for filters, content of the request (JSON) for data to be stored.

---

**Q11 🟡: What is the path of a request through Spring MVC?**

**Answer**: Filters → `DispatcherServlet` → `HandlerMapping` finds the method → interceptor → arguments are converted and checked → controller → return value to JSON → back over the interceptor and the filters.

---

**Q12 🟡: Filter or interceptor?**

**Answer**: A filter belongs to the servlet and sees every request, also those without a controller. An interceptor belongs to Spring MVC and knows which method will be called. Security is in filters.

---

**Q13 🟡: How do you validate the input?**

**Answer**: Annotations on the DTO, `@Valid` in the controller, and one global handler for the answer. Rules across several fields as an own annotation or in the service.

```java
@SpringBootApplication class App { }
record Admission(@NotBlank @Size(max = 50) String name, @Pattern(regexp = "ICU|ER|OPD") String ward) { }
@RestController class Api {
    @PostMapping("/admissions") @ResponseStatus(HttpStatus.CREATED) Admission add(@Valid @RequestBody Admission a) { return a; }
}
```
**Requests and responses**:
```http
POST /admissions {"name":"Asha","ward":"ICU"}
→ 201 Created   application/json
{"name":"Asha","ward":"ICU"}

POST /admissions {"name":"Asha","ward":"XYZ"}
→ 400 Bad Request   application/json

POST /admissions {"name":
→ 400 Bad Request   application/json
```

---

**Q14 🟡: What is CORS?**

**Answer**: A rule of the **browser**: a page from `app.example.com` may only read answers from `api.example.com` if this server allows it with a header. It does not protect the server from other clients such as `curl`.

---

**Q15 🔴: What is CSRF, and when do you need protection?**

**Answer**: A foreign page makes the browser of a logged-in user send a request. The cookie goes along automatically. So it is needed for login with cookies, not for a token in the header.

---

**Q16 🔴: Role or authority?**

**Answer**: An authority is any right, for example `patient:write`. A role is an authority with the prefix `ROLE_`. `hasRole("ADMIN")` checks for `ROLE_ADMIN`. A mix-up leads to a 403 that is hard to find.

---

**Q17 🟡: How do you test that a path is protected?**

**Answer**: With `@WebMvcTest` and the real security configuration: without login 401, with `@WithMockUser(roles = "NURSE")` 403 where only doctors are allowed, and 200 for the right role. The forbidden cases are the important ones.

---

**Q18 🟡: How do you version an API?**

**Answer**: Mostly in the path (`/api/v2`), because it is visible and easy to test. A new version only for breaking changes. New optional fields do not need one.

### Category C: Data and Transactions (8 Questions)

---

**Q19 🟢: JPA, Hibernate, Spring Data JPA?**

**Answer**: JPA is the specification, Hibernate an implementation, Spring Data JPA a layer above it that creates repositories from interfaces.

---

**Q20 🟡: What states can an entity have?**

**Answer**: *Transient* (new, unknown), *managed* (changes are saved automatically), *detached* (the session is closed), *removed* (will be deleted).

---

**Q21 🟡: What does the first-level cache do?**

**Answer**: Within one transaction, each entity exists only once. A second `find` with the same ID sends no SQL and returns the same object.

```java
tx("", () -> em.persist(new Patient("Asha", "ICU")));
tx("twice the same", () -> System.out.println(em.find(Patient.class, 1L) == em.find(Patient.class, 1L)));
```
**Output**:
```
-- twice the same
SQL: select p1_0.id,p1_0.name,p1_0.ward from patients p1_0 where p1_0.id=?
true
```

---

**Q22 🟡: `CascadeType.ALL` or `orphanRemoval`?**

**Answer**: Cascade passes on operations from parent to child, for example saving and deleting. `orphanRemoval` deletes a child that is removed from the list, although the parent stays. Never cascade `REMOVE` for many-to-many: deleting one doctor would delete the departments.

---

**Q23 🟡: `save()` or `saveAndFlush()`?**

**Answer**: `save` marks the entity; the SQL comes at the latest at the commit. `saveAndFlush` sends it immediately, for example to notice a violated unique rule right here. Neither is a commit.

---

**Q24 🔴: Optimistic or pessimistic locking?**

**Answer**: Optimistic with `@Version`: no lock, but whoever saves second gets an error. Good if conflicts are rare. Pessimistic with `SELECT … FOR UPDATE`: others wait. Good if conflicts are frequent and short.

```java
@Entity class Bed { @Id Long id; String patient; @Version int version; Bed() {} Bed(long i) { id = i; } }
tx("", () -> em.persist(new Bed(1)));
// two users open the page
Bed a = Db.tt.execute(s -> em.find(Bed.class, 1L)), b = Db.tt.execute(s -> em.find(Bed.class, 1L));
a.patient = "Asha"; tx("first", () -> em.merge(a));
b.patient = "Ravi";
try {
    tx("second", () -> em.merge(b));
} catch (Exception e) { System.out.println(e.getClass().getSimpleName()); }
```
**Output**:
```
-- first
SQL: select b1_0.id,b1_0.patient,b1_0.version from bed b1_0 where b1_0.id=?
SQL: update bed set patient=?,version=? where id=? and version=?
-- second
SQL: select b1_0.id,b1_0.patient,b1_0.version from bed b1_0 where b1_0.id=?
OptimisticLockException
```

---

**Q25 🔴: Why is an `IDENTITY` key bad for many inserts?**

**Answer**: Hibernate only knows the ID after each `INSERT` and so cannot combine them into batches. With a sequence, it can fetch many IDs in advance.

---

**Q26 🟡: What is a connection pool, and how large should it be?**

**Answer**: Creating a connection is expensive, so they are kept and reused. HikariCP has 10 by default. More is often slower, because the database can only work on a limited number at the same time. Long transactions empty the pool.

### Category D: Microservices (8 Questions)

---

**Q27 🟢: What is service discovery?**

**Answer**: Instances register with their address, for example with Eureka, and others ask for it by name. In Kubernetes, the platform does this over a service with a DNS name.

---

**Q28 🟡: What belongs in a health check?**

**Answer**: *Liveness*: is the process still alive? If not, restart it. *Readiness*: may it receive requests? If the database is missing, only readiness should fail. Otherwise all instances are restarted in a circle.

---

**Q29 🟡: How do you find an error across five services?**

**Answer**: With a trace ID that is created at the entrance and passed on in every call and every log line. A tool such as Zipkin or Tempo shows the times of the individual steps.

---

**Q30 🔴: What is the outbox pattern?**

**Answer**: The change and the event are written into the same database in **one** transaction. A second process reads the table and sends the events. So no event is lost. It can be sent twice, therefore the receiver must be idempotent.

---

**Q31 🟡: Name six of the 12 factors.**

**Answer**: One codebase, explicit dependencies, configuration in the environment, databases as attached resources, separate build and run, stateless processes. The others: port binding, scaling over processes, fast start and stop, equal environments, logs as a stream, admin tasks as single processes.

---

**Q32 🟡: How do you release a new version without interruption?**

**Answer**: Rolling: replace one instance after the other. Blue-green: a second complete environment, then switch. Canary: first a few percent of the users. In every case, old and new run at the same time, so the database change must fit both: first add, later remove.

---

**Q33 🔴: How do you change the format of an event without breaking others?**

**Answer**: Only add optional fields, never rename or remove. The receivers ignore unknown fields. If a break is necessary, send the old and the new version in parallel until everybody has changed over.

---

**Q34 🟡: Image or container?**

**Answer**: The image is the unchangeable template, the container a running instance with its own writable layer. This layer is lost when the container is deleted. Therefore data belongs in a volume.

### Category E: SQL (12 Questions)

---

**Q35 🟢: `UNION` or `UNION ALL`?**

**Answer**: `UNION` removes duplicates and has to compare for that. `UNION ALL` keeps everything and is faster.

```sql
SELECT city FROM patients UNION SELECT location FROM departments ORDER BY 1;
```
**Result**:

|  city  |
|--------|
| Delhi  |
| Mumbai |
| Pune   |

---

**Q36 🟡: What do `COALESCE` and `NULLIF` do?**

**Answer**: `COALESCE` returns the first value that is not `NULL`. `NULLIF(a, b)` returns `NULL` if both are equal, for example against dividing by zero.

```sql
SELECT COALESCE(NULL, NULL, 'x') AS a, NULLIF(5, 5) AS b, 100 / NULLIF(0, 0) AS c;
```
**Result**:

| a |  b   |  c   |
|---|------|------|
| x | NULL | NULL |

---

**Q37 🟡: Show each department with its share of all salaries.**

**Answer**: Aggregate first, then a window function over the groups.

```sql
SELECT dept_id, SUM(salary) AS total,
       ROUND(100.0 * SUM(salary) / SUM(SUM(salary)) OVER (), 1) AS percent
FROM employees WHERE dept_id IS NOT NULL GROUP BY dept_id ORDER BY dept_id;
```
**Result**:

| dept_id | total  | percent |
|---------|--------|---------|
| 1       | 300000 | 50.8    |
| 2       | 145000 | 24.6    |
| 3       | 145000 | 24.6    |

---

**Q38 🟡: Who earns more than the average of their own department?**

**Answer**: A correlated subquery, or `AVG` as a window function in a CTE.

```sql
WITH t AS (SELECT name, dept_id, salary, AVG(salary) OVER (PARTITION BY dept_id) AS average FROM employees WHERE dept_id IS NOT NULL)
SELECT name, dept_id, salary, average FROM t WHERE salary > average ORDER BY name;
```
**Result**:

|  name  | dept_id | salary | average  |
|--------|---------|--------|----------|
| Asha   | 1       | 120000 | 100000.0 |
| Esha   | 2       | 75000  | 72500.0  |
| Farhan | 3       | 85000  | 72500.0  |

---

**Q39 🟡: How do you page through a large table?**

**Answer**: `OFFSET` is simple, but has to read and discard all previous rows. With *keyset* paging, you remember the last value and continue from there. That stays fast, but you cannot jump to page 500.

```sql
SELECT id, name FROM employees ORDER BY id LIMIT 3 OFFSET 3;
SELECT id, name FROM employees WHERE id > 3 ORDER BY id LIMIT 3;
```
**Result**:

| id |  name  |
|----|--------|
| 4  | Dev    |
| 5  | Esha   |
| 6  | Farhan |

| id |  name  |
|----|--------|
| 4  | Dev    |
| 5  | Esha   |
| 6  | Farhan |

Same result twice. In SQL Server: `OFFSET 3 ROWS FETCH NEXT 3 ROWS ONLY`.

---

**Q40 🟡: How do you find the median?**

**Answer**: Number the rows, count them, and take the middle one or the two middle ones. SQL Server also has `PERCENTILE_CONT(0.5)`.

```sql
WITH t AS (SELECT salary, ROW_NUMBER() OVER (ORDER BY salary) AS n, COUNT(*) OVER () AS c FROM employees)
SELECT AVG(salary) AS median FROM t WHERE n IN ((c + 1) / 2, (c + 2) / 2);
```
**Result**:

| median  |
|---------|
| 80000.0 |

---

**Q41 🟡: View, materialized view or table?**

**Answer**: A view is a stored query without data. A materialized (in SQL Server *indexed*) view stores the result: fast reading, slower writing. A summary table that I fill at night is the simple alternative.

---

**Q42 🟡: Primary key or unique key?**

**Answer**: A table has one primary key, never `NULL`, usually clustered. There can be several unique keys. SQL Server allows one `NULL` in them, other databases several.

---

**Q43 🟡: What does `EXISTS` do better than `IN`?**

**Answer**: It stops at the first hit and has no problem with `NULL` in `NOT EXISTS`. With `IN`, today's optimizers are usually equally fast.

```sql
SELECT p.name FROM patients p WHERE EXISTS (SELECT 1 FROM visits v WHERE v.patient_id = p.id AND v.ward = 'ICU') ORDER BY p.name;
```
**Result**:

| name |
|------|
| Amit |
| Carl |

---

**Q44 🔴: What is parameter sniffing?**

**Answer**: SQL Server creates the plan for the first parameter value and reuses it. If this value was unusual, the plan is bad for all others. Typical: *sometimes fast, sometimes slow, with the same procedure*. Help: updated statistics, `OPTION (RECOMPILE)`, or `OPTIMIZE FOR`.

---

**Q45 🔴: Why is a cursor slow, and when is it allowed?**

**Answer**: It works row by row instead of on the whole set, with locks and round trips for each row. Allowed if each row needs a call, for example another procedure. Otherwise `UPDATE … FROM`, window functions or `MERGE`.

---

**Q46 🔴: Find gaps in a sequence of numbers.**

**Answer**: With `LEAD`: if the next number is not the next one, there is a gap.

```sql
WITH t(no) AS (VALUES (1), (2), (5), (6), (9)), n AS (SELECT no, LEAD(no) OVER (ORDER BY no) AS next FROM t)
SELECT no + 1 AS gap_from, next - 1 AS gap_to FROM n WHERE next > no + 1;
```
**Result**:

| gap_from | gap_to |
|----------|--------|
| 3        | 4      |
| 7        | 8      |

### Category F: Predict the Output (10 Questions)

---

**Q47 🟡: Predict the output — which constructor?:**
```java
@Component class Clock { }
@Component class Job {
    Job() { System.out.println("empty"); }
    Job(Clock c) { System.out.println("with clock"); }
}
@Component class Job2 {
    Job2() { System.out.println("empty 2"); }
    @Autowired Job2(Clock c) { System.out.println("with clock 2"); }
}
new AnnotationConfigApplicationContext(Clock.class, Job.class, Job2.class).close();
```
**Answer**:
```
empty
with clock 2
```

With several constructors, Spring takes the empty one, unless one has `@Autowired`.

---

**Q48 🔴: Predict the output — singleton with a prototype list:**
```java
@Component @Scope("prototype") class Item { static int made; Item() { made++; } }
@Component class Box { Box(Item a, Item b) { } }
try (var ctx = new AnnotationConfigApplicationContext(Item.class, Box.class)) {
    ctx.getBean(Box.class);
    ctx.getBean(Box.class);
    ctx.getBean(Item.class);
    System.out.println(Item.made);
}
```
**Answer**:
```
3
```

Two when `Box` is created, once only. One more for the direct `getBean`.

---

**Q49 🟡: Predict the output — `@Lazy`:**
```java
@Component @Lazy class Heavy { Heavy() { System.out.print("heavy "); } void run() { System.out.print("run "); } }
@Component class Light { Light() { System.out.print("light "); } }
try (var ctx = new AnnotationConfigApplicationContext(Heavy.class, Light.class)) {
    System.out.print("started ");
    ctx.getBean(Heavy.class).run();
}
System.out.println();
```
**Answer**:
```
light started heavy run 
```

Singletons are normally created at startup. With `@Lazy`, only on first use: faster start, but errors appear later.

---

**Q50 🔴: Predict the output — what is saved?:**
```java
@Entity class Note { @Id Long id; String text; Note() {} Note(long i, String t) { id = i; text = t; } }
tx("", () -> { var n = new Note(1, "a"); em.persist(n); n.text = "b"; em.flush(); em.detach(n); n.text = "c"; });
tx("", () -> System.out.println(em.find(Note.class, 1L).text));
```
**Answer**:
```
b
```

"b" was still changed while managed. After `detach`, Hibernate no longer watches the object.

---

**Q51 🟡: Predict the output — status codes:**
```java
@SpringBootApplication class App { }
@RestController class Api {
    @GetMapping("/beds/{no}") ResponseEntity<String> bed(@PathVariable int no) {
        return no < 10 ? ResponseEntity.ok("bed " + no) : ResponseEntity.notFound().build();
    }
}
```
**Answer**:
```http
GET /beds/3
→ 200 OK   text/plain;charset=UTF-8
bed 3

GET /beds/30
→ 404 Not Found

GET /beds/x
→ 400 Bad Request   application/json

POST /beds/3
→ 405 Method Not Allowed   application/json
```

Found, not found, not a number (400 comes from Spring), and the wrong method.

---

**Q52 🟢: Predict the output — three times counting:**
```sql
SELECT COUNT(*) AS a, COUNT(discharged) AS b, COUNT(DISTINCT ward) AS c FROM visits;
```
**Answer**:

| a | b | c |
|---|---|---|
| 8 | 7 | 3 |

Eight rows, one without a discharge date, three different wards.

---

**Q53 🟡: Predict the output — filter in `ON` and in `WHERE`:**
```sql
SELECT (SELECT COUNT(*) FROM patients p LEFT JOIN visits v ON v.patient_id = p.id AND v.ward = 'ICU') AS in_on,
       (SELECT COUNT(*) FROM patients p LEFT JOIN visits v ON v.patient_id = p.id WHERE v.ward = 'ICU') AS in_where;
```
**Answer**:

| in_on | in_where |
|-------|----------|
| 5     | 2        |

In `ON`, all five patients stay. In `WHERE`, only the two with an ICU stay are left.

---

**Q54 🔴: Predict the output — `NULL` in conditions:**
```sql
SELECT COUNT(*) AS all_rows,
       SUM(CASE WHEN dept_id = 1 THEN 1 ELSE 0 END) AS is_1,
       SUM(CASE WHEN dept_id <> 1 THEN 1 ELSE 0 END) AS is_not_1
FROM employees;
```
**Answer**:

| all_rows | is_1 | is_not_1 |
|----------|------|----------|
| 8        | 3    | 4        |

3 + 4 = 7, not 8. For Hari, neither of the two conditions is true, because `NULL <> 1` is unknown.

---

**Q55 🔴: Predict the output — default frame with equal values:**
```sql
SELECT name, salary, SUM(salary) OVER (ORDER BY salary DESC) AS range_sum,
       SUM(salary) OVER (ORDER BY salary DESC, id ROWS UNBOUNDED PRECEDING) AS rows_sum
FROM employees WHERE dept_id = 1 ORDER BY salary DESC, id;
```
**Answer**:

|  name  | salary | range_sum | rows_sum |
|--------|--------|-----------|----------|
| Asha   | 120000 | 120000    | 120000   |
| Bilal  | 90000  | 300000    | 210000   |
| Chitra | 90000  | 300000    | 300000   |

Without a frame, `RANGE` applies: equal values are added together at once. `ROWS` goes row by row.

---

**Q56 🟡: Predict the output — `ROW_NUMBER` and `DISTINCT`:**
```sql
SELECT (SELECT COUNT(*) FROM (SELECT DISTINCT dept_id FROM employees)) AS departments,
       (SELECT COUNT(*) FROM (SELECT DISTINCT dept_id, ROW_NUMBER() OVER (ORDER BY id) AS n FROM employees)) AS with_number;
```
**Answer**:

| departments | with_number |
|-------------|-------------|
| 4           | 8           |

`DISTINCT` works **after** the window function. Every row has its own number, so no row is a duplicate any more. In addition, `NULL` counts as a group of its own: 4 instead of 3.

---

> [!TIP]
> **Day 26 Completion Checklist** ✅
> - [ ] Answered all 35 questions aloud with a timer
> - [ ] Written the SQL queries on paper and checked them by hand
> - [ ] Said for each query first what **one row** of the result is
> - [ ] Solved at least two of the eight additional tasks without help
> - [ ] Found the errors in the six code reviews
> - [ ] Can name three cases in which `@Transactional` does not work as expected
> - [ ] Can draw the path of a JWT request
> - [ ] Can explain N+1 with the SQL statements
> - [ ] Can explain the circuit breaker with three states
> - [ ] Can say when I would **not** use microservices
> - [ ] Can explain `NOT IN` with `NULL`
> - [ ] Can explain the difference between `ROW_NUMBER`, `RANK` and `DENSE_RANK`
> - [ ] Can explain why an index is not used
> - [ ] Filled in points and percentages, and compared them with yesterday
> - [ ] Have a list with at most four actions, and done them
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 27)**: Revision Day 1 — core Java, strings, collections and concurrency, with the 50 most important answers and 20 output predictions 🚀
