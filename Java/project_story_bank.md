# 🏦 Project Story Bank — Interview-Ready Stories

> **Purpose**: When an interviewer asks about a topic, do not only explain the concept. Connect it to your real project work. This file has one story for each important topic.
>
> **How to use it**: Read the 30-second version, tell the long one in your own words, then answer the follow-up questions aloud. The detailed versions of the most important stories, with dialogues, are in Day 24.

---

## 📑 Contents

- [Before You Use a Story](#before-you-use-a-story)
- [Your Projects — Quick Reference](#your-projects--quick-reference)
- [Part 1: Core Java Stories](#part-1-core-java-stories) — OOP, Java 8, exceptions, collections, threads
- [Part 2: Spring Boot Stories](#part-2-spring-boot-stories) — architecture, REST, validation, JPA, transactions, security, caching, integration, communication
- [Part 3: SQL and Database Stories](#part-3-sql-and-database-stories) — slow queries, Supply Chain, Timesheet, procedures, design, locks
- [Part 4: Design and Working Method](#part-4-design-and-working-method) — patterns, SOLID, tests, production problems, Git and releases, Agile
- [Part 5: Behavioral Stories (STAR)](#part-5-behavioral-stories-star) — 12 stories
- [Part 6: Topics You Have Not Used in a Project](#part-6-topics-you-have-not-used-in-a-project)
- [Part 7: Truth Check](#part-7-truth-check) — every number and claim in one list
- [Part 8: Which Story for Which Question?](#part-8-which-story-for-which-question)

---

## Before You Use a Story

> [!IMPORTANT]
> These stories are **drafts built around your three projects**. They are not a record of what you did. Tell only what is true for you, change every detail that was different, and delete the rest. An interviewer finds out with two follow-up questions whether you were there.

Each story shows what it is based on:

| Mark | Meaning | What you do |
|---|---|---|
| ✅ **Notes** | The main fact is in your project notes (`init.md`) | Check the details |
| ✏️ **Check** | Plausible for the project, but not in the notes | Confirm it, change it or delete it |
| `____` | Only you know it | Fill it in on a **private copy**, not in this repository |

**Three rules for telling them:**

1. **"I" for your part, "we" for the team.** "We introduced it" does not say what you did.
2. **No internal information.** No names of clients, patients or colleagues, no server names, no real data. "A hospital application" is enough.
3. **Say what you do not know.** "Another colleague built the login. I know how it works, but I did not write it" is a strong sentence.

---

## Your Projects — Quick Reference

| # | Project | What it is for | Technology | Your topics |
|---|---|---|---|---|
| 1 | **Healthcare** (main project) | Patients from admission to discharge: chart, assessments, documents to sign | Java 8, Spring Boot, Spring MVC, JPA/Hibernate, MS SQL Server | REST APIs, Patient E-Chart, Admission Assessment, DocuSign |
| 2 | **Timesheet & Attendance** | Working time, overtime, absences | Oracle, PL/SQL packages | Calculation, batch runs, error tables |
| 3 | **Supply Chain Central Tower** | Overview of orders and warehouses | SQL Server, stored procedures | Reports, aggregation, tuning |

**One sentence for each**, for the moment when somebody asks "What did you work on?":

> **Healthcare**: "An application that accompanies hospital patients from admission to discharge. I worked on the backend: the electronic chart, the admission assessment and the electronic signature."
>
> **Timesheet**: "It calculates working hours, overtime and absences from check-in and check-out times. The logic was in PL/SQL packages in Oracle."
>
> **Supply Chain**: "An overview of orders and stock over many warehouses. I wrote and tuned the stored procedures for the reports."

---

## Part 1: Core Java Stories

---

### When asked: "Have you used OOP principles in your project?"

**Based on**: ✏️ Check (class names, `Signable`)

**In 30 seconds**: "Yes, most clearly in the assessments. There is a common base class, each type calculates its score differently, and the calling code does not need to know which type it has."

**Your story**:

> "The best example is the assessment module.
>
> **Abstraction and inheritance**: `Assessment` is an abstract class with the common fields: date, author, notes. `AdmissionAssessment` and `DischargeAssessment` extend it.
>
> **Polymorphism**: The service calls `process(assessment)` and gets the right behaviour for each type. We did not need a long `if` chain.
>
> **Encapsulation**: The score has no setter. It is calculated from the answers. So nobody can store a score that does not match them.
>
> For documents we used a small interface, `Signable`. Everything that implements it can be sent for signature, no matter what kind of document it is."

| They ask next | Short answer |
|---|---|
| "Why an abstract class and not an interface?" | Common fields and common steps. An interface has no state |
| "Was inheritance the right choice?" | For the type, yes. The **calculation** is better as its own object (strategy), because it changes independently |
| "What is encapsulation besides private fields?" | The object protects its rules. Getters and setters for everything are not encapsulation |

---

### When asked: "Have you used Java 8 features? Give examples."

**Based on**: ✅ Notes (Java 8) · ✏️ Check (the example)

**In 30 seconds**: "Yes, mainly streams for filtering and grouping patients, `Optional` for values that can be missing, and lambdas for comparators."

**Your story**:

> "For an overview in the E-Chart, we needed the admitted patients since a certain date, the most severe first, grouped by department. Before, that was a nested loop with a map. With a stream, you can read it like a sentence:"

```java
static Map<String, List<Patient>> overview(List<Patient> patients, LocalDate since) {
    return patients.stream()
            .filter(p -> p.getStatus() == AdmissionStatus.ADMITTED)
            .filter(p -> p.getAdmissionDate().isAfter(since))
            .sorted(Comparator.comparing(Patient::getSeverity).reversed()
                    .thenComparing(Patient::getAdmissionDate))
            .collect(Collectors.groupingBy(Patient::getDepartment));
}
static String doctorOf(Patient p) {
    return p.getPrimaryDoctor().map(Doctor::getName).orElse("Not assigned");
}
```

> "`Optional` was useful for the doctor in charge, who is not assigned at the beginning. The return type already says that the value can be missing."

| They ask next | Short answer |
|---|---|
| "Why not do this in the database?" | For large amounts, I would: `WHERE` and `ORDER BY` in SQL. In Java only if the list is already loaded and small |
| "Is a stream faster than a loop?" | Usually not. It is easier to read. With small lists, the difference does not matter |
| "What is lazy here?" | `filter` only runs when `collect` asks. `sorted` is the exception: it must collect everything first |
| "Did you use `parallelStream`?" | No. In a web application, all requests share the same pool. It rarely pays off for small lists |
| "`Optional` as a field or parameter?" | No, only as a return type. It is not `Serializable`, and it makes calling awkward |

---

### When asked: "How did you handle exceptions in your project?"

**Based on**: ✅ Notes (`HealthcareException` hierarchy, `@RestControllerAdvice`)

**In 30 seconds**: "Our own unchecked exceptions with a common base class, thrown in the service, and one central handler that turns them into status codes and a uniform error message."

**Your story**:

> "At first, controllers had their own `try` blocks, and each one answered differently. We changed three things.
>
> **First**, our own exceptions: `HealthcareException` as the base, with `PatientNotFoundException` and `DuplicateAdmissionException` below it. They are unchecked, so that the transaction is rolled back by default.
>
> **Second**, one central class with `@RestControllerAdvice` that decides which exception becomes which status.
>
> **Third**, the answer for unexpected errors contains no internal details, only a number. We find the complete error with this number in the log."

```java
@RestControllerAdvice
class ErrorHandler {
    private static final Logger log = LoggerFactory.getLogger(ErrorHandler.class);
    record ErrorBody(int status, String message, String reference) {}

    @ExceptionHandler(PatientNotFoundException.class)
    ResponseEntity<ErrorBody> notFound(PatientNotFoundException e) {
        return ResponseEntity.status(404).body(new ErrorBody(404, e.getMessage(), null));
    }
    @ExceptionHandler(Exception.class)
    ResponseEntity<ErrorBody> unexpected(Exception e) {
        String reference = UUID.randomUUID().toString();
        log.error("unexpected error, reference={}", reference, e);
        return ResponseEntity.status(500).body(new ErrorBody(500, "Unexpected error", reference));
    }
}
```

| They ask next | Short answer |
|---|---|
| "Why unchecked?" | The caller cannot repair a missing patient. And Spring only rolls back for unchecked exceptions by default |
| "Which status for a double admission?" | 409, because the request contradicts the present state |
| "What about validation errors?" | `MethodArgumentNotValidException` → 400 with the list of the fields |
| "What does the general handler hide?" | Without care, also 405 and 415 become 500. Extending `ResponseEntityExceptionHandler` prevents that |
| "Where do you log?" | Once, in the handler. Otherwise the same error is in the log five times |

---

### When asked: "Which collections did you use, and why?"

**Based on**: ✅ Notes (caches) · ✏️ Check (other examples)

**In 30 seconds**: "`ArrayList` for results, `HashMap` to look up records by ID within a request, `LinkedHashMap` where the order of the questions matters, `HashSet` against duplicates, and `ConcurrentHashMap` for data that several requests share."

**Your story**:

> "The most useful one was a simple `HashMap`. For a list of assessments, we needed the patient for each of them. A search in a list for each assessment is slow. So I loaded the patients once, put them into a map by ID, and looked them up directly.
>
> For the questions of a form, we took a `LinkedHashMap`, because they must appear in the defined order. And for master data such as wards, which all requests read, a `ConcurrentHashMap`, because a normal `HashMap` can break if several threads change it."

| They ask next | Short answer |
|---|---|
| "How does a `HashMap` work inside?" | Hash → bucket → `equals`. A long bucket becomes a tree (threshold 8, if there are at least 64 buckets). Details in Day 4 |
| "Did you cache patient data in memory?" | Only within **one** request. An old allergy entry could be dangerous |
| "How does `ConcurrentHashMap` do it?" | Since Java 8: CAS for an empty bucket, otherwise a lock on the first entry of the bucket. Segments were Java 7 |
| "`TreeMap` with the admission date as the key?" | Careful: two patients with the same date overwrite each other. Key = date **and** ID, or simply sort |

---

### When asked: "Have you worked with multithreading?"

**Based on**: ✅ Notes (`@Async`, `CompletableFuture`) · ✏️ Check (3 s → 1 s)

**In 30 seconds**: "Not with raw threads, but with Spring's tools: the callbacks of the signature are processed in the background, and the patient overview loads its parts in parallel."

**Your story**:

> "Every request already runs in its own thread from Tomcat, so services must not have changeable fields. That is the most important multithreading rule in our project.
>
> I used it actively in two places. **First**, the overview of a patient: personal data, admissions and assessments are independent of each other. One after another, that took about three seconds. I started them at the same time, with our own thread pool, and it took as long as the slowest part, about one second.
>
> **Second**, the callbacks from DocuSign. The receiving part only saves the message, and the processing runs afterwards with `@Async`."

```java
record Overview(PatientInfo info, List<Admission> admissions) {}

class OverviewLoader {
    private final ExecutorService pool = Executors.newFixedThreadPool(8);       // our own, limited pool
    private final PatientService patients = new PatientService();
    private final AdmissionService admissions = new AdmissionService();

    Overview load(int id) {
        var info = CompletableFuture.supplyAsync(() -> patients.getInfo(id), pool);
        var history = CompletableFuture.supplyAsync(() -> admissions.getHistory(id), pool)
                .completeOnTimeout(List.of(), 2, TimeUnit.SECONDS);
        return new Overview(info.join(), history.join());
    }
}
```

| They ask next | Short answer |
|---|---|
| "Why your own pool?" | Without it, everything runs in the common pool, which is small and shared |
| "What about the transaction?" | It does not travel to another thread. Each part reads in its own transaction |
| "And the logged-in user?" | The security context is also bound to the thread. It must be passed on |
| "Does this load the database more?" | Yes: several connections per request. The connection pool must be large enough |
| "What if the server stops during `@Async`?" | The task would be lost. That is why the message is in a table first |
| "`completeOnTimeout` in Java 8?" | No, only since Java 9. With Java 8: `get(2, TimeUnit.SECONDS)` with a fallback |

---

## Part 2: Spring Boot Stories

---

### When asked: "Explain the architecture of your project."

**Based on**: ✅ Notes (layers, DTO, MapStruct) · ✏️ Check (Angular, API gateway or not)

**In 30 seconds**: "A web frontend, a Spring Boot backend in three layers, a SQL Server database, and DocuSign as an external system."

**Your story** (draw it while you speak):

```
 Browser (Angular ✏️)
     │  HTTPS, JSON, token in the header
     ▼
 ┌────────────────────────── Spring Boot ──────────────────────────┐
 │  Controller    receives, checks the form, chooses the status     │        ┌──────────┐
 │  Service       rules, transactions, order of the steps  ─────────┼──────► │ DocuSign │
 │  Repository    access to the data                                │ ◄──────┤ (callback)│
 └───────────────────────────────┬─────────────────────────────────┘        └──────────┘
                                 ▼
                           MS SQL Server
```

> "A request passes through three layers. The **controller** only knows HTTP: it checks the input with `@Valid` and chooses the status. The **service** contains the rules, for example that a patient cannot be admitted twice, and it opens the transaction. The **repository** talks to the database.
>
> To the outside, we only give DTOs and never entities. So we can change a table without breaking the interface, and no field gets out by accident. MapStruct generates the conversion.
>
> The documents for signature go to DocuSign, and the answer comes back later as a callback."

| They ask next | Short answer |
|---|---|
| "Why not return entities?" | Internal fields become visible, lazy relationships cause errors or endless loops, and each change of a table changes the interface |
| "Where does a rule belong?" | In the service, or in the entity itself. Never in the controller |
| "Monolith or microservices?" | `____`. If it was one application: say so. It was easier to operate, and an admission stays **one** transaction |
| "What would you change today?" | A queue for the callbacks, migration scripts from the beginning (Day 24, 5.10) |

---

### When asked: "How did you design your REST APIs?"

**Based on**: ✅ Notes (`@RestController`, `ResponseEntity`, `@Valid`)

**In 30 seconds**: "Nouns in the address, the HTTP method says what happens, clear status codes, and lists always with pages."

**Your story**:

> "For the admission, I first wrote down with the frontend team what the interface should look like, before anybody programmed.
>
> An admission is its own resource: `POST /admissions` creates it and answers with 201 and the address of the new entry. `GET /patients/7/admissions` gives the history of a patient, in pages. For the discharge we did not use `DELETE`, because nothing is deleted. It is a change of the status.
>
> The part that needed most discussion was the errors: 400 for a wrong input, 404 if the patient does not exist, 409 if the patient has already been admitted. The frontend can show the right message for each one."

```java
@RestController
@RequestMapping("/admissions")
class AdmissionController {
    private final AdmissionService service;
    AdmissionController(AdmissionService service) { this.service = service; }

    @PostMapping
    ResponseEntity<AdmissionResponse> admit(@Valid @RequestBody AdmissionRequest request) {
        AdmissionResponse created = service.admit(request);
        return ResponseEntity.created(URI.create("/admissions/" + created.id())).body(created);
    }
    @GetMapping("/{id}")
    AdmissionResponse one(@PathVariable int id) { return service.find(id); }
}
```

| They ask next | Short answer |
|---|---|
| "PUT or PATCH for the discharge?" | PATCH changes one part. Many teams also use `POST /admissions/7/discharge`, because it is an action with its own rules |
| "The user clicks twice on *Admit*." | The database only allows one open admission per patient. The second request gets 409 |
| "How did you document it?" | `____` (OpenAPI/Swagger, Postman collection) |
| "How did you change an interface in use?" | Only add optional fields. For everything else, a new version for a transition period |

---

### When asked: "How did you validate the input?"

**Based on**: ✅ Notes (`@Valid`) · ✏️ Check (the example)

**In 30 seconds**: "The form in the controller with `@Valid`, the rules in the service, and the last protection in the database."

**Your story**:

> "We had three levels. In the **DTO**, annotations check whether a field is there and has a valid form: `@NotNull`, `@Size`, `@PastOrPresent`. In the **service** come the rules that need data: does this patient exist, is there a free bed? And the **database** has constraints, because two requests can come at the same moment, and both pass the check in Java.
>
> In the assessment, there were also rules across several fields, for example: if the answer to *pain* is yes, a level is required. For this, we used `____` (own annotation, check in the service)."

| They ask next | Short answer |
|---|---|
| "Why again, if the frontend checks it?" | Anybody can call the interface without the frontend |
| "`@NotNull`, `@NotEmpty`, `@NotBlank`?" | Not null / also not empty / also not only spaces |
| "Nested objects?" | `@Valid` on the field, otherwise they are not checked |

---

### When asked: "How did you use Spring Data JPA and Hibernate?"

**Based on**: ✅ Notes (mapping, LAZY, N+1 with JOIN FETCH, `@EntityGraph`) · ✏️ Check (101 queries)

**In 30 seconds**: "For daily work with entities and derived queries. The most important lesson was the N+1 problem: 101 queries for one list, and one after the correction."

**Your story**:

> "A patient has many admissions, so `@OneToMany` and `@ManyToOne`, everything lazy. A list with 100 patients and their admissions was surprisingly slow. I switched on the SQL log, and saw one query for the patients and then one for each patient: 101.
>
> The reason was a loop that touched the admissions of each patient. I wrote a query that loads both together:"

```java
interface PatientOverviewRepository extends JpaRepository<SbPatient, Long> {
    @Query("select distinct p from SbPatient p left join fetch p.admissions where p.department = :department")
    List<SbPatient> withAdmissions(@Param("department") String department);
}
```

> "Then it was one query. For other places, we used `@EntityGraph`, which does the same without writing the query by hand."

| They ask next | Short answer |
|---|---|
| "Why `left` join fetch?" | With an inner join, patients **without** an admission would disappear from the list |
| "Why `distinct`?" | The join returns a patient once per admission. Hibernate 6 removes the duplicates itself, Hibernate 5 does not |
| "Does it work with pages?" | No: Hibernate loads everything into memory and warns. Better: first the IDs of the page, then the details, or a batch size |
| "Why not simply `EAGER`?" | Then it is always loaded, also where nobody needs it, and with queries it still causes N+1 |
| "When not JPA?" | For large reports. There we called stored procedures |

---

### When asked: "How did you handle transactions?"

**Based on**: ✅ Notes (`rollbackFor`, `REQUIRES_NEW` for the audit) · ✏️ Check (bed, first assessment)

**In 30 seconds**: "The admission changes several tables, and all of it happens or nothing. Only the audit entry has its own transaction, because it must remain even if the admission fails."

**Your story**:

> "When a patient is admitted, we create the admission, occupy a bed and prepare the first assessment. If the bed is taken, no admission may remain. So the whole method is one transaction.
>
> The audit entry is the exception. If somebody tries something and it fails, we want to know exactly that. So it runs with `REQUIRES_NEW`. It is in **its own bean**, because a call within the same class does not go through the Spring proxy, and the annotation would have no effect."

```java
@Service
class AdmitPatient {
    private final SbPatientRepository patients; private final SbAdmissionRepository admissions;
    private final BedService beds; private final AssessmentService assessments; private final AuditLog audit;
    AdmitPatient(SbPatientRepository p, SbAdmissionRepository a, BedService b, AssessmentService s, AuditLog l) {
        patients = p; admissions = a; beds = b; assessments = s; audit = l;
    }
    @Transactional(rollbackFor = Exception.class)
    public Long admit(AdmitCommand command) {
        audit.record("ADMIT", "patient=" + command.patientId());        // remains in any case
        var admission = new SbAdmission();
        admission.patient = patients.findById(command.patientId()).orElseThrow();
        admissions.save(admission);
        beds.occupy(admission, command.ward());                         // no bed → exception → all undone
        assessments.prepareFirst(admission);
        return admission.id;
    }
}
@Service
class AuditLog {
    private final AuditRepository repository;
    AuditLog(AuditRepository repository) { this.repository = repository; }
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void record(String action, String details) { repository.save(new AuditEntry(action, details)); }
}
```

| They ask next | Short answer |
|---|---|
| "Why `rollbackFor`?" | By default, only unchecked exceptions roll back. With it, checked ones as well |
| "What does `REQUIRES_NEW` cost?" | A second connection at the same time. Under load, the pool can run dry |
| "Two nurses want the last bed." | A unique constraint or a lock on the bed. The second one gets a clear message |
| "Do you call DocuSign inside the transaction?" | No. A slow external call would hold the connection and the locks. First commit, then send |

---

### When asked: "How did you secure your application?"

**Based on**: ✅ Notes (JWT) · ✏️ Check (roles, ward rule, who built it)

**In 30 seconds**: "The user logs in once and gets a token with a limited lifetime. A filter checks it in each request, and roles decide who may do what."

**Your story**:

> "The browser sends the JWT with each request. A filter checks the signature and the expiry, and puts the user into the security context. At the service methods, `@PreAuthorize` checks the role.
>
> In a hospital, the role alone is not enough: a nurse may see patients, but only those of the own ward. That is a rule with data, so we check it in the service.
>
> My part was `____` *(for example: I protected my own endpoints and wrote the tests for them. The login itself was built by a colleague)*."

| They ask next | Short answer |
|---|---|
| "What is in the token?" | User, roles, expiry. No medical data, because anybody can read the content |
| "How do you log somebody out immediately?" | Difficult with a JWT. Short lifetime plus refresh token, or a list of blocked tokens |
| "401 or 403?" | 401: we do not know who you are. 403: we know, but you may not |
| "Somebody changes the patient number in the address." | The service checks the access for **each** patient, and the attempt is in the audit log |
| "Where is the secret key?" | Not in the code or in Git, but in `____` |

---

### When asked: "Did you use caching?"

**Based on**: ✅ Notes (`HashMap` per request, `ConcurrentHashMap` shared)

**In 30 seconds**: "Yes, but only for master data such as wards and types of assessments. Never for patient data."

**Your story**:

> "Some data is read in almost every request and hardly ever changes: wards, types of assessments, texts. We kept them in memory in a `ConcurrentHashMap`. The load on the database became smaller, and the forms opened faster.
>
> We decided against patient data. An old allergy entry could harm somebody. This boundary was more important to us than the speed.
>
> Today, I would use Caffeine with Spring's `@Cacheable`, because our own map had no time limit and no maximum size."

| They ask next | Short answer |
|---|---|
| "How is it updated?" | `____`. Usual ways: a time limit, `@CacheEvict` when changing, or a restart (honest, but not nice) |
| "And with two servers?" | Each has its own copy. For master data and a few minutes, that is all right. Otherwise Redis |
| "How do you prevent double loading?" | `computeIfAbsent` is atomic per key |

---

### When asked: "How did you integrate DocuSign, or any external API?"

**Based on**: ✅ Notes (JWT grant, callbacks, retries, idempotent handler)

**In 30 seconds**: "Sending was easy. The difficult part was the answer: it comes later, sometimes twice, sometimes not at all. With a unique key, save-first and retries, the status became reliable."

**Your story**: the complete version with dialogue is in Day 24, section 2.1. The steps:

> "1. **Login**: our backend signs a request with its private key and gets an access token (OAuth 2.0, JWT grant). We keep the token until shortly before it expires.
>
> 2. **Sending**: we create an *envelope* with the document and store its ID.
>
> 3. **Answer**: DocuSign calls our address when somebody has signed. We check that the message is genuine, save it and answer immediately. The processing comes afterwards.
>
> 4. **Errors**: timeouts, 429 and 5xx are repeated with growing pauses. A 400 is not repeated, because it will never work."

```java
@RestController
class SignatureCallback {
    private final CallbackSignature signature; private final CallbackInbox inbox;
    SignatureCallback(CallbackSignature s, CallbackInbox i) { signature = s; inbox = i; }

    @PostMapping("/callbacks/signature")
    ResponseEntity<Void> receive(@RequestBody String body, @RequestHeader("X-Signature") String sign,
                                 @RequestHeader("X-Envelope") String envelope, @RequestHeader("X-Event") String event) {
        if (!signature.isGenuine(body, sign)) return ResponseEntity.status(401).build();
        inbox.saveIfNew(envelope, event, body);                 // unique key; a repeated message changes nothing
        return ResponseEntity.ok().build();                     // answer quickly, process later
    }
}
```

*(The header names are simplified and not those of DocuSign.)*

| They ask next | Short answer |
|---|---|
| "What if the callback never comes?" | A job asks for the status of old, open documents. Was there one? `____` |
| "Why check the body as a `String`?" | The HMAC is calculated over the unchanged text. After converting it, a space can be different |
| "`RestTemplate` or `WebClient`?" | We had `RestTemplate`. Today `RestClient`, for blocking calls |
| "How did you test it?" | The test environment of the provider, and a simulated server in our tests ✏️ |
| "What if DocuSign is down?" | The admission goes on, and the document waits with the status *open*. An external system must not stop the ward |

---

### When asked: "Have you worked with microservices? How do services communicate?"

**Based on**: ✏️ Check (how many applications were there really?)

This question decides a lot, because it is easy to exaggerate. Choose the version that is true:

> **Version A – there were several services**: "Yes. `____` and `____` were separate services. They talked over REST. For my part, that meant timeouts, retries only for reading, and a correlation ID in the log, so that we could follow a request over both."
>
> **Version B – one application**: "The hospital backend was one Spring Boot application with clear modules. But I know the problems of distributed systems from the DocuSign connection: timeouts, duplicate messages, a partner that is down. I learned the other patterns, such as circuit breaker and saga, on my own, and built small examples."

| They ask next | Short answer |
|---|---|
| "Would you have split it?" | "Only with a reason: different load or separate teams. The documents module would be the first candidate, because it already works asynchronously" |
| "Which pattern would DocuSign need?" | Circuit breaker, so that we do not wait for a system that is down |
| "What is the hardest part?" | Data over several services: no common transaction any more (Day 18, saga and outbox) |

---

## Part 3: SQL and Database Stories

---

### When asked: "How did you optimize a slow query?" (Healthcare)

**Based on**: ✏️ Check (8 s → 300 ms, 500,000 rows, full-text index)

**In 30 seconds**: "The patient search needed about eight seconds. The execution plan showed that the whole table was read. With a full-text index and fewer columns, it was about 300 milliseconds."

**Your story**:

> "The search in the E-Chart was slow, with about 500,000 patients. I took the SQL from the log and looked at the actual execution plan. The query was like this:"

```sql
SELECT * FROM patients WHERE LOWER(name) LIKE '%john%' AND status = 'ACTIVE';
```

> "There were three problems. `LOWER(name)` is a function on the column. The `%` **at the beginning** means that an index cannot help: nobody can look up a name in a phone book if the beginning is missing. And `SELECT *` fetched more than 30 columns, although the list shows five.
>
> I talked to the department: they search for whole names and beginnings of names, never for the middle. So we created a full-text index, selected only the necessary columns, and returned the result in pages."

```sql
-- T-SQL, not run here
SELECT patient_id, name, department, admission_date
FROM   patients
WHERE  CONTAINS(name, '"john*"') AND status = 'ACTIVE'
ORDER BY name, patient_id
OFFSET 0 ROWS FETCH NEXT 20 ROWS ONLY;
```

| They ask next | Short answer |
|---|---|
| "Why did a normal index not help?" | It is sorted from the first letter. It works for `LIKE 'john%'` but not for `'%john%'` |
| "Is `LOWER` necessary at all?" | In SQL Server usually not: most installations use a collation that ignores capital letters |
| "What can the full-text search **not** do?" | Find parts inside a word: `ohn` finds nothing. Here that was accepted |
| "How did you measure it?" | `____` (`SET STATISTICS IO, TIME ON`, log of the application), same parameters before and after |

⚠️ An older version of this story said that an index on `(name, status)` solved it. **Do not say that.** It is the first thing an experienced interviewer attacks.

---

### When asked: "What was your biggest performance improvement?" (Supply Chain)

**Based on**: ✅ Notes (45 s → 2 s, composite index, correlated subquery → CTE + JOIN) · ✏️ Check (2 million rows, columns)

**In 30 seconds**: "A report needed 45 seconds. The plan showed a subquery that ran for each row and a missing index. After the change it was two seconds, with identical numbers."

**Your story** (complete version: Day 24, section 2.2):

> "First I saved the old result, so that I could compare it later. Then I looked at the plan. A subquery calculated the total again for **each** row. I replaced it with a CTE that calculates all totals once, and joined it. Then I added a composite index. After each step I measured, and at the end I compared old and new with `EXCEPT` in both directions."

```sql
-- before: the subquery runs once per order
SELECT o.order_id, o.warehouse_id,
       (SELECT SUM(i.quantity) FROM order_items i WHERE i.order_id = o.order_id) AS total
FROM   orders o WHERE o.status = 'OPEN';

-- after: calculate all totals once, then join
WITH totals AS (SELECT order_id, SUM(quantity) AS total FROM order_items GROUP BY order_id)
SELECT o.order_id, o.warehouse_id, t.total
FROM   orders o LEFT JOIN totals t ON t.order_id = o.order_id
WHERE  o.status = 'OPEN';
```

| They ask next | Short answer |
|---|---|
| "Which order do the columns of the index have?" | Columns with `=` first, then the range: `(status, warehouse_id, order_date)`. What was it really? `____` |
| "Why `LEFT JOIN`?" | Orders without items stay in the report, exactly as before |
| "Did you force a hash join?" | No. I changed the query and the index, and the optimizer chose it |
| "What did the index cost?" | Slower inserts and storage. For a table that is mostly read, that was fine |
| "Who noticed the improvement?" | `____` *(the most convincing sentence of the story)* |

---

### When asked: "Tell me about the Timesheet project."

**Based on**: ✅ Notes (PL/SQL packages, cursors, `EXCEPTION`, error tables) · ✏️ Check (rules)

**In 30 seconds**: "It calculates hours, overtime and absences for the monthly summary, in PL/SQL packages. The arithmetic is easy. The special cases are the work: night shifts, missing check-outs, public holidays."

**Your story**:

> "Employees check in and out, and at the end of the month there must be correct totals, because the payroll is based on them. I wrote and extended packages for `____`.
>
> The interesting point was the error handling. We process thousands of entries in one run. One wrong entry must not stop the others. So each entry has its own block with `EXCEPTION`. An error is written into a table with the reason, and the run continues. In the morning, somebody only looks at this table."

```sql
-- PL/SQL, not run here
FOR e IN c_entries LOOP
  BEGIN
    calculate_hours(e.employee_id, e.check_in, e.check_out);
  EXCEPTION
    WHEN OTHERS THEN
      log_error(e.entry_id, SQLERRM);       -- writes with PRAGMA AUTONOMOUS_TRANSACTION
  END;
END LOOP;
```

| They ask next | Short answer |
|---|---|
| "Why an autonomous transaction?" | The entry in the error table remains, even if the run is rolled back. The same idea as `REQUIRES_NEW` in Spring |
| "Isn't `WHEN OTHERS` bad?" | Bad if it hides the error. Here it is logged, with the entry it belongs to |
| "Row by row is slow." | Yes. For large amounts: `BULK COLLECT` with `LIMIT` and `FORALL … SAVE EXCEPTIONS`, or one single SQL statement |
| "A shift from 22:00 to 06:00?" | Store date **and** time. Which day it belongs to is a rule of the department: `____` |
| "What happens if the run is started twice?" | It must not count twice: mark processed entries, or delete and recalculate the period |
| "Package or single procedures?" | Things that belong together, private helpers, constants in one place, and callers do not have to be recompiled if only the body changes |

---

### When asked: "Have you written stored procedures?"

**Based on**: ✅ Notes

**In 30 seconds**: "Yes, in two databases: PL/SQL packages in Oracle for the timesheets, and T-SQL procedures in SQL Server for the supply chain reports."

**Your story**:

> "In the supply chain project, the procedures filled the reports: date range and warehouse as parameters, totals for each warehouse, and updates in batches. Each one has the same structure: `SET NOCOUNT ON`, check the parameters, `TRY … CATCH` with a rollback, and the error is passed on with `THROW`.
>
> I avoided cursors where possible. For *the latest order per warehouse*, for example, `ROW_NUMBER()` is one statement instead of a loop."

| They ask next | Short answer |
|---|---|
| "Differences between PL/SQL and T-SQL?" | Packages only in Oracle; `EXCEPTION` instead of `TRY … CATCH`; Oracle does not commit by itself, SQL Server does for each statement; `SYSDATE` / `GETDATE()` |
| "Optional filters in a report?" | `sp_executesql` with **parameters**. Never put values together into the text: SQL injection |
| "Logic in the database or in Java?" | Mass data in the database, rules for a single case in Java, where they are easier to test |
| "How do you call one from Spring?" | `@Procedure`, a native query, or `SimpleJdbcCall` |

---

### When asked: "Have you worked with database design?"

**Based on**: ✏️ Check (was it designed by you, or did you extend it?)

**In 30 seconds**: "In the supply chain project, I worked on the tables: normalised for daily work, plus one prepared table with monthly totals for the overview."

**Your story**:

> "One example: the city of the warehouse was in each order. If a warehouse moved, thousands of rows had to be changed. So the city belongs in the table of warehouses: third normal form. And a list of warehouse numbers in one column became a table of its own.
>
> For the monthly overview, we did the opposite on purpose. The totals are calculated at night and stored. The overview opens immediately. The price: during the day, it is some hours behind. The users knew that, and it was written above the table."

| They ask next | Short answer |
|---|---|
| "What is third normal form?" | Each column depends on the key, the whole key, and nothing but the key |
| "What if an order needs the address at that time?" | Then a copy in the order is right. It is history and no duplicate |
| "How do you store the status?" | A table with the allowed values and a foreign key, or a `CHECK` |

---

### When asked: "Have you had problems with locks or deadlocks?"

**Based on**: ✏️ Check (only tell it if it happened)

> **If yes**: "Two processes changed the same tables in a different order: `____` and `____`. SQL Server ended one of them with error 1205. I read the deadlock graph and gave both the same order. In addition, the process that was ended tries again."
>
> **If no**: "Not a deadlock of my own. I know the typical cause: two transactions take the same rows in a different order. I would read the deadlock graph, make the order the same, keep transactions short, and repeat the one that was ended."

| They ask next | Short answer |
|---|---|
| "Would `NOLOCK` help?" | It reads data that may never be committed. For numbers that somebody relies on: no |
| "How do you find who is blocking?" | `sys.dm_exec_requests`, column `blocking_session_id` |

---

## Part 4: Design and Working Method

---

### When asked: "Which design patterns have you used?"

**Based on**: ✏️ Check (which ones did **you** write?)

**In 30 seconds**: "Consciously the strategy for the scores and events after an admission. Others come with Spring: singleton beans, proxies for transactions, the template method in `JdbcTemplate`."

**Your story**: tell **two** in detail instead of listing six.

> "**Strategy**: pain, risk of falling and nutrition are scored differently. Each calculation is its own class with the same interface. Spring gives us all of them as a list, and we choose by type. A new type is a new class, and the service does not change.
>
> **Observer**: after an admission, the bed overview has to be updated and a notification sent. The service only publishes an event with `ApplicationEventPublisher`. The listeners do not know each other."

| Pattern | Where | A sentence |
|---|---|---|
| Factory | `DocumentFactory` ✏️ | Creates the admission form, discharge summary or consent form from a code |
| Template method | Processing of an assessment ✏️ | Fixed order: validate, score, save, notify. Subclasses fill in single steps |
| Builder | Search requests with many optional fields ✏️ | Lombok `@Builder` |
| Adapter | DocuSign behind our own interface ✏️ | If the provider changes, one class changes |

| They ask next | Short answer |
|---|---|
| "Are Spring events asynchronous?" | No, by default they run in the same thread and transaction. With `@TransactionalEventListener`, only after the commit |
| "What if sending the notification fails?" | It must not undo the admission. So after the commit, and with a repeat |
| "Is a Spring singleton the GoF singleton?" | No. One object per container, not per JVM, and without a private constructor |
| "Where was a pattern too much?" | `____`. For example: an interface with a single implementation that nobody ever replaced |

---

### When asked: "How did you apply SOLID?"

**Based on**: ✏️ Check

> "Two examples that I can defend.
>
> **Single responsibility**: the notifications were in `PatientService` at first. When the text of a mail changed, we had to touch the most important class. I moved them into `NotificationService`.
>
> **Open/closed**: a new type of assessment is a new scoring class. The existing ones are not opened again, so their tests stay valid.
>
> The other three in one sentence each: subtypes of `Assessment` can replace each other (**L**), a consent form is `Signable` and `Printable` but does not have to know export (**I**), and the services depend on interfaces, which makes them easy to test (**D**)."

| They ask next | Short answer |
|---|---|
| "Who implements the repository interface?" | Spring Data creates a proxy at the start. We do not write a class |
| "Give me an example of a violation." | `____`. For example: a service class with 1,500 lines that grew over time |

---

### When asked: "How did you test your code?"

**Based on**: ✏️ Check (nothing about tests is in the notes)

> "Unit tests with `____` (JUnit, Mockito) for the services, above all for the scores, because a mistake there is dangerous. I test the limits: with a limit of 7, I test 6, 7 and 8. For the controllers, `____` (MockMvc): status codes and validation. By hand, I used Postman."

**If there were few tests**: "Honestly, the older parts had few tests. When I changed something there, I first wrote a test for the present behaviour, and only then changed it."

| They ask next | Short answer |
|---|---|
| "What do you not test with a mock?" | Queries. A mock always agrees. That needs a real database |
| "Which coverage?" | `____` %. "More important to me is whether the special cases are covered" |
| "A bug came from production." | First a test that fails because of the bug, then the correction |

More: Day 24, section 5.4.

---

### When asked: "Tell me about a problem in production."

**Based on**: ✏️ Check (choose a real one)

The structure is more important than the drama: **notice → limit the damage → find the cause → prevent it**.

> "`____` *(What did the users notice?)* First I checked since when it had been like that, and what had changed: a release, more data, an external system? In the log, I searched for the time and the number of the request. The cause was `____`.
>
> As an immediate measure, we `____` *(went back to the old version / switched off a function / corrected data)*. The real solution was `____`. And so that we notice it earlier next time, we `____` *(alarm, test, check)*."

**Three topics from your projects that fit, if they happened**: a missing column after a release (Part 5, story 5), duplicate callbacks from DocuSign, a slow search with growing data.

| They ask next | Short answer |
|---|---|
| "How did you find it in the log?" | Time, request number, first error instead of the last one, *Caused by* at the bottom |
| "The error cannot be reproduced." | Compare data and configuration, add log lines, look for simultaneous requests |
| "Whose fault was it?" | "The more interesting question for us was why the test did not find it" |

---

### When asked: "How do you work with Git, and how does your code get into production?"

**Based on**: ✅ Notes (Git) · ✏️ Check (everything else)

> "One branch per story, small commits, then a pull request. `____` *(one or two)* colleagues review. After the merge, `____` *(Jenkins, Azure DevOps …)* builds and runs the tests. Then it goes to the test system, and after the approval to production. We released every `____` weeks."

| They ask next | Short answer |
|---|---|
| "Merge or rebase?" | Rebase for my own branch before the pull request, never for a branch that others use |
| "What do you look for in a review?" | Is it correct, are the edge cases covered, do I understand it? Style is for the tools |
| "A conflict?" | Look at both intentions, talk to the colleague if unclear, then run the tests |
| "Did you deploy yourself?" | The truth. "Another team did it, I prepared the notes for it" is a normal answer |

---

### When asked: "Explain your Agile process."

**Based on**: ✏️ Check (length of the sprint, velocity, Flyway)

> "Two-week sprints. In the planning, the product owner presented the stories, and we estimated them together with Fibonacci numbers. Every day 15 minutes in the team: progress, plan, obstacles. A story was finished when it was reviewed and tested, not when the code was written. At the end, we showed the result to the users. I presented the assessment with the signature there. Then the retrospective.
>
> One result of a retrospective that remained: changes of the database became scripts in the repository, after a release had failed because of a missing column."

| They ask next | Short answer |
|---|---|
| "What was your velocity?" | `____` points with `____` people. It is for planning and not for comparing teams |
| "A story is not finished at the end of the sprint." | Back to the backlog and estimated again. No half points |
| "What did not work well in your Scrum?" | `____`. For example: dailies that became reports to the lead |

---

## Part 5: Behavioral Stories (STAR)

**S**ituation and **T**ask briefly, **A**ction in detail (about 60 % of the time), **R**esult with a number or a clear before and after. About 90 seconds. Stories 1 to 7 have a longer version with follow-up questions in Day 24.

---

### 1. A Difficult Technical Problem

**Based on**: ✅ Notes

> **S**: Consent forms were to be signed electronically over DocuSign. **T**: I was responsible for the connection in the backend. **A**: The answers came twice or not at all. I stored the ID with a unique key, saved first and processed later, and repeated failed calls with growing pauses. **R**: The status was reliable, also with duplicate messages. I learned to write down first what can go wrong.

**Alternative**: the slow report, 45 s → 2 s (Part 3). **Day 24**: 2.1, 2.2

---

### 2. A Tight Deadline

**Based on**: ✅ Notes (the module) · ✏️ Check (2 weeks, one day early)

> **S**: The admission assessment had to be ready for the user test in two weeks, and the requirements were final only three days before. **T**: I was responsible for the backend. **A**: I divided the work into small parts and delivered the interface first, with example data, so that the frontend could begin. I reused the existing base class, wrote the tests for the scores together with the code, and said on the fourth day what would not be finished. **R**: Ready one day before the test, two small display errors, corrected on the same day.

**Day 24**: 2.4

---

### 3. A Disagreement in the Team

**Based on**: ✏️ Check (take a real one)

> **S**: A colleague wanted a calculation in a stored procedure, I wanted it in Java. **T**: We needed a decision in this sprint. **A**: After too many comments, I suggested talking for 20 minutes, and first asked about the reason. It was good: the nightly mass run. Mine was the single case during the day, which is easier to test. **R**: Java for the single case, the procedure for the night, and one common test for both. Since then I pick up the phone after the third comment.

**Day 24**: 2.3

---

### 4. Learning Something New Quickly

**Based on**: ✏️ Check (order of your projects)

> **S**: After a project with a lot of PL/SQL, I came to one with Spring Boot. **T**: I was to deliver my own stories soon. **A**: I followed one request with the debugger from the controller to the database and drew it on one page. What I did not understand came on a list, one point per evening. I took small tickets in different places. **R**: After `____` weeks, my first own story. In return, I helped the team with slow queries.

**Day 24**: 2.5

---

### 5. A Mistake and What You Learned

**Based on**: ✏️ Check (take a real one; prepare a second, smaller one)

> **S**: I released a version that needed a new column in the database. **T**: The release was my responsibility, and I had not arranged the change with the database team. **A**: The admission did not work. I went back to the old version first, then said openly that it was my mistake, and released again together with the database team. In the retrospective, I suggested scripts that run automatically with the release (Flyway). **R**: About 30 minutes of downtime, and this kind of error has not happened again.

**Day 24**: 2.6

---

### 6. Helping a Colleague

**Based on**: ✏️ Check

> **S**: A new colleague joined us straight from university. **T**: Nobody had been assigned, and I offered to help. **A**: We programmed the first two stories together, with the colleague at the keyboard. In reviews, I explained the *why*. The questions that came again and again became a short guide. **R**: After about three weeks, the colleague worked alone, and the guide is still used.

**Day 24**: 2.7

---

### 7. Your Greatest Achievement

**Based on**: `____` — this one must be completely yours

> **S**: `____` *(where, how large, who took part)*
>
> **T**: `____` *(the goal, your role)*
>
> **A**: `____` *(three steps with "I")*
>
> **R**: `____` *(a number, a place or a clear effect; what you still use today)*

**Nothing suitable?** Take the report from 45 to 2 seconds. A measurable improvement with your own analysis is a good achievement. **Day 24**: 2.8

---

### 8. A Conversation With a Difficult User or Client

**Based on**: ✏️ Check

> **S**: A department was dissatisfied with `____` *(for example: too many mandatory fields in the assessment)*. **T**: I was to find out what was behind it. **A**: I asked them to show me how they work with it, instead of explaining the software. I saw that `____`. I separated what we could change immediately from what needed a decision, and gave a date for both. **R**: `____`

**The core**: listen → watch → offer something small quickly → be honest about the rest.

---

### 9. Unclear Requirements

**Based on**: ✅ Notes (the module) · ✏️ Check (the example)

> **S**: For the assessment, it only said "calculate the risk". **T**: I was to build it but did not know which limits apply. **A**: I wrote a table with ten examples: answers on the left, my expected score on the right, and asked the department to correct it. Two of them were wrong. **R**: In 20 minutes, we had a rule and at the same time the test cases. Since then I ask for examples and not for descriptions.

---

### 10. Several Urgent Things at Once

**Based on**: ✏️ Check

> **S**: On the same day came a production error, a review that somebody was waiting for, and my own story. **T**: I had to decide what comes first. **A**: First the error, because users were affected. Before that, I told the other two in one sentence when I would be ready. The review took 15 minutes and unblocked somebody, so it came second. **R**: `____`. My rule: users first, then whoever is waiting for me, then my own work. If two leads disagree, they decide together, not I.

---

### 11. Critical Feedback

**Based on**: ✏️ Check

> **S**: In a review, I was told that my pull requests were too large. **T**: I wanted to change that and not defend myself. **A**: I asked for an example and saw the point: 900 lines, three topics. From then on, I divided each story into two or three small ones. After two weeks, I asked whether it was better. **R**: The reviews came on the same day instead of after three days.

---

### 12. Initiative

**Based on**: ✏️ Check

> **S**: `____` *(something that annoyed everybody and belonged to nobody: setting up the project took a day, the same check by hand before each release …)* **T**: Nobody had asked me. **A**: I built a small version in `____` hours, showed it to two colleagues, and only then suggested it to the team. **R**: `____` *(time saved, how many people use it)*

**The follow-up question is always**: "Did you neglect your own work?" → "No. I had agreed on half a day with the lead."

---

## Part 6: Topics You Have Not Used in a Project

Advertisements ask for more than any project has. A made-up story is the worst answer. The good one has three parts: **honest → what I know → the bridge to my project.**

| Topic | A true answer (if it applies) |
|---|---|
| **Kafka / RabbitMQ** | "Not in the project. I know topics, partitions and consumer groups, and I have built small examples. Our callbacks would be a good case: today they are in a table, and with more load I would use a queue." |
| **Redis** | "We had caches in memory, because the data was small. With several servers, I would take Redis for shared data." |
| **Docker** | "The deployment was done by another team. I can write a Dockerfile for a Spring Boot application, and I know layers, volumes and Compose from my own examples." |
| **Kubernetes** | "I know the terms: pod, deployment, service, probes. I have not operated a cluster." |
| **Cloud** | `____` (course, own small project, or "not yet") |
| **Java 17 or 21** | "The project runs on Java 8. On my own, I use records, switch expressions and text blocks, and I know what has to be changed for an upgrade." |
| **Spring Boot 3** | "Our project was on `____`. The main steps are clear to me: Java 17, `jakarta` instead of `javax`, a new security configuration." |
| **Testcontainers, WireMock** | "I tried them in a small project. In ours, we used `____`." |
| **AI tools** | See Day 23, section 3.21 |

> **Interviewer**: So you have no experience with Kafka?
>
> **You**: Not in production. I know the concepts and have written a producer and a consumer. What I do have is experience with the problem behind it: messages that come twice or too late. I solved that with a unique key, and I would do exactly the same with Kafka.

---

## Part 7: Truth Check

Go through this list **once with a pencil**. These are all the numbers and claims that an interviewer can ask about. What you cannot confirm, you delete or replace with "about" or a before and after.

| Claim | Where | Confirmed? | How do I know it? |
|---|---|---|---|
| Report 45 s → 2 s | Part 3 | ☐ | `____` |
| Tables with more than 2 million rows | Part 3 | ☐ | `____` |
| Search 8 s → 300 ms | Part 3 | ☐ | `____` |
| 500,000 patients | Part 3 | ☐ | `____` |
| Overview 3 s → 1 s | Part 1 | ☐ | `____` |
| 101 queries → 1 | Part 2 | ☐ | `____` |
| Full-text index was used | Part 3 | ☐ | `____` |
| Downtime of 30 minutes | Part 5 | ☐ | `____` |
| Flyway was introduced, on my suggestion | Parts 4, 5 | ☐ | `____` |
| Assessment in 2 weeks, one day early | Part 5 | ☐ | `____` |
| New colleague independent after 3 weeks | Part 5 | ☐ | `____` |
| Frontend in Angular | Part 2 | ☐ | `____` |
| One application or several services | Part 2 | ☐ | `____` |
| Scores as separate strategy classes | Parts 1, 4 | ☐ | `____` |
| Two-week sprints, Fibonacci numbers | Part 4 | ☐ | `____` |
| I designed / extended the tables | Part 3 | ☐ | `____` |

**Facts that are missing and will be asked** (fill in for each project): size of the team `____`, your role `____`, how long `____`, number of users `____`, versions of Java, Spring Boot and database `____`, how often it was released `____`.

**The three-question test** for each story: *Why did you do it like that? What was the alternative? What went wrong?* If you have an answer to all three, the story is yours.

---

## Part 8: Which Story for Which Question?

### Technical Topics

| Topic | Project | Key point | More in |
|---|---|---|---|
| OOP | Healthcare | Assessment types, `Signable` | Day 1 |
| Exceptions | Healthcare | Own hierarchy, one central handler | Day 3, Day 14 |
| Collections | Healthcare | Map by ID instead of searching in a list | Day 4, Day 5 |
| Threads | Healthcare | Overview in parallel, callbacks in the background | Day 7 |
| Java 8 | Healthcare | Filter and group patients, `Optional` | Day 8, Day 9 |
| SQL tuning | Supply Chain, Healthcare | 45 s → 2 s, search with full-text index | Day 12 |
| Stored procedures | Timesheet, Supply Chain | Packages, error table, `TRY … CATCH` | Day 12 |
| Database design | Supply Chain | 3NF, prepared monthly totals | Day 12 |
| Architecture, REST, validation | Healthcare | Three layers, DTOs, 201/404/409 | Day 14, Day 16 |
| JPA | Healthcare | N+1 with `left join fetch` | Day 15 |
| Transactions | Healthcare | Admission as a whole, audit separately | Day 15 |
| Security | Healthcare | JWT, role **and** ward | Day 16 |
| Tests | Healthcare | Limits of the scores | Day 16 |
| Communication, integration | Healthcare | DocuSign: twice, late, never | Day 17, Day 18 |
| Patterns, SOLID | Healthcare | Strategy, events | Day 21, Day 22 |
| Agile | All | Sprint, result of a retrospective | Day 23 |

### Behavioral Questions

| The question contains … | Story | Second choice |
|---|---|---|
| difficult, complex, challenge | 1 | Report 45 s → 2 s |
| deadline, pressure, stress | 2 | 10 |
| conflict, disagreement, convince | 3 | 8 |
| learn, new, comfort zone | 4 | 11 |
| mistake, failure, responsibility | 5 | Your second mistake `____` |
| team, help, lead, mentor | 6 | 3 |
| proud, achievement, success | 7 | Report 45 s → 2 s |
| client, user, dissatisfied | 8 | 9 |
| unclear, incomplete, assumption | 9 | 2 |
| priorities, several tasks | 10 | 2 |
| feedback, criticism, weakness | 11 | 5 |
| initiative, improvement, idea | 12 | 5 (Flyway) |

**Do not use one story for everything.** For one interview, you need at least four different ones: a technical one, a team one, a mistake and a success.

---

> [!TIP]
> **How to Practise**: Tell each story in three lengths:
> - **30 seconds** – the answer to "Have you used …?"
> - **2 minutes** – with the reason and the result
> - **5 minutes** – with a drawing and follow-up questions
>
> Start with the short one and stop. If the interviewer is interested, a question will come. Choose **six** stories that you know perfectly, rather than thirty that you have only read.
