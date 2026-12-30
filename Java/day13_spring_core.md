# 📘 Day 13 — Spring Core: IoC, Dependency Injection, Bean Lifecycle, Scopes & AOP

**Duration**: ~4 hours
**Goal**: Understand what the Spring container does for you, so that every annotation you use in Spring Boot has a reason behind it and not just a habit.

---

## 📑 Table of Contents

1. [Why Spring Exists](#1-why-spring-exists)
   - 1.1 The Problem: Objects That Build Their Own Dependencies
   - 1.2 IoC and DI in One Minute
   - 1.3 The Spring Family and Its Versions
2. [The IoC Container](#2-the-ioc-container)
   - 2.1 Your First Context · 2.2 `BeanFactory` vs `ApplicationContext`
   - 2.3 What Happens at Startup · 2.4 Asking for Beans
3. [Dependency Injection](#3-dependency-injection)
   - 3.1 Constructor · 3.2 Setter · 3.3 Field · 3.4 Which One and Why
   - 3.5 Optional Dependencies · 3.6 Circular Dependencies
4. [When Several Beans Match](#4-when-several-beans-match)
   - 4.1 The Error · 4.2 `@Primary` and `@Qualifier` · 4.3 Injecting All of Them
   - 4.4 `@Autowired` vs `@Resource` vs `@Inject`
5. [Declaring Beans](#5-declaring-beans)
   - 5.1 Stereotype Annotations · 5.2 Component Scanning · 5.3 `@Configuration` and `@Bean`
   - 5.4 Full Mode vs Lite Mode · 5.5 `@Lazy`, `@DependsOn`, `@Order`, `@Import`
   - 5.6 XML vs Java vs Annotations
6. [Properties and Profiles](#6-properties-and-profiles)
   - 6.1 `@Value` and `@PropertySource` · 6.2 SpEL · 6.3 Profiles · 6.4 Conditional Beans
7. [Bean Lifecycle](#7-bean-lifecycle)
   - 7.1 The Full Sequence · 7.2 Init and Destroy: Three Ways · 7.3 `BeanPostProcessor`
   - 7.4 `BeanFactoryPostProcessor` · 7.5 Startup Hooks Compared
8. [Bean Scopes](#8-bean-scopes)
   - 8.1 Singleton and Prototype · 8.2 Prototype Inside a Singleton · 8.3 Web Scopes
   - 8.4 Singletons and Thread Safety
9. [Aspect-Oriented Programming](#9-aspect-oriented-programming)
   - 9.1 The Vocabulary · 9.2 The Five Advice Types · 9.3 Pointcut Expressions
   - 9.4 A Custom Annotation With an Aspect · 9.5 Proxies: JDK vs CGLIB
   - 9.6 Self-Invocation · 9.7 Several Aspects
10. [Other Container Services](#10-other-container-services)
    - 10.1 Events · 10.2 Messages in Several Languages · 10.3 Resources · 10.4 Testing With the Container
11. [Workshop: Write a Mini Spring](#11-workshop-write-a-mini-spring)
12. [Practice — Solved](#12-practice--solved)
13. [Common Mistakes & Anti-Patterns (10)](#13-common-mistakes--anti-patterns)
14. [Interview Questions & Answers (55+)](#14-interview-questions--answers)

> [!NOTE]
> Every output in this file comes from really running the code on Java 21 with Spring Framework 6.1 (the version inside Spring Boot 3.3). All classes are in the package `com.hospital`. Imports are left out to keep the examples short.

---

## 1. Why Spring Exists

### 1.1 The Problem: Objects That Build Their Own Dependencies

```java
class SmtpMailer {
    void send(String to, String text) { System.out.println("SMTP to " + to + ": " + text); }
}

class AdmissionService {
    private final SmtpMailer mailer = new SmtpMailer();      // the class builds what it needs

    void admit(String patient) {
        mailer.send("ward@hospital.example", patient + " admitted");
    }
}
new AdmissionService().admit("Ravi");
```
**Output**:
```
SMTP to ward@hospital.example: Ravi admitted
```

The code works, but it has four problems:

| Problem | What it means in practice |
|---|---|
| **Tight coupling** | Changing to an SMS sender means editing `AdmissionService` |
| **Hard to test** | A unit test of `admit()` sends a real e-mail |
| **Hidden dependencies** | You must read the whole class to learn what it needs |
| **Uncontrolled creation** | Ten services create ten mailers, each with its own connection |

The first step to fix this needs no framework at all. Depend on an **interface**, and let somebody else hand the object in:

```java
interface Notifier { void send(String to, String text); }

class SmsNotifier implements Notifier {
    public void send(String to, String text) { System.out.println("SMS to " + to + ": " + text); }
}

class AdmissionService {
    private final Notifier notifier;
    AdmissionService(Notifier notifier) { this.notifier = notifier; }     // given from outside
    void admit(String patient) { notifier.send("ward", patient + " admitted"); }
}

new AdmissionService(new SmsNotifier()).admit("Ravi");
new AdmissionService((to, text) -> System.out.println("TEST captured: " + text)).admit("Asha");
```
**Output**:
```
SMS to ward: Ravi admitted
TEST captured: Asha admitted
```

This is **dependency injection**, done by hand. The second line shows the immediate benefit: a test passes a lambda and no message is sent.

With 5 classes, you can wire them by hand in `main`. With 500 classes, some of them needing transactions, some one instance per request, that wiring code becomes a project of its own. **Spring is that wiring code, written once for everybody.**

### 1.2 IoC and DI in One Minute

> **Inversion of Control (IoC)** is the principle: your code no longer controls the creation and connection of objects; a container does. **Dependency Injection (DI)** is the technique Spring uses to do it: the container passes each object the things it depends on.

```
   WITHOUT IoC                                WITH IoC

   AdmissionService                           ┌────────────────────────────┐
        │ new                                 │      Spring container      │
        ▼                                     │  1. creates SmsNotifier    │
   SmtpMailer                                 │  2. creates AdmissionService(notifier)
        │ new                                 │  3. gives you the result   │
        ▼                                     └──────────────┬─────────────┘
   SmtpConnection                                            ▼
                                                     AdmissionService (ready)
   The class controls                         The container controls
```

The nickname is the **Hollywood principle**: "Don't call us, we'll call you."

| Term | Meaning |
|---|---|
| **Bean** | An object that is created and managed by the Spring container |
| **Container / context** | The object that holds all beans: `ApplicationContext` |
| **Wiring** | Connecting beans to each other |
| **Configuration metadata** | How you tell Spring what to create: annotations, Java config or XML |

IoC is wider than DI. Template Method, servlet callbacks and event listeners are also IoC, because the framework calls you.

> [!TIP]
> **From Your Project**: In the Healthcare application, the chain Controller → Service → Repository is a ready example. "My service never calls `new` for a repository. It declares it as a constructor parameter, Spring passes it in, and in unit tests I pass a Mockito mock instead." This one sentence covers IoC, DI and the reason for both.

### 1.3 The Spring Family and Its Versions

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        SPRING BOOT  (auto-configuration, starters, server)    │
│  ┌────────────┬──────────────┬────────────────┬──────────────┬─────────────┐ │
│  │ Spring MVC │ Spring Data  │ Spring Security│ Spring Cloud │ Spring Batch│ │
│  └────────────┴──────────────┴────────────────┴──────────────┴─────────────┘ │
│  ┌──────────────────────────────────────────────────────────────────────────┐│
│  │ SPRING FRAMEWORK:  Core container (beans, context, SpEL) · AOP · Data    ││
│  │                    access and transactions · Web · Test                  ││
│  └──────────────────────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────────────────────┘
```

| Spring Framework | Spring Boot | Java baseline | Remember |
|---|---|---|---|
| 5.3 | 2.4 – 2.7 | 8 | `javax.*` packages. Many company projects are still here |
| 6.0 – 6.2 | 3.0 – 3.5 | 17 | `jakarta.*` packages, native images, `ProblemDetail`, `RestClient` (6.1) |
| 7.0 | 4.0 | 17 | Released at the end of 2025. Null-safety with JSpecify, built-in API versioning and `@Retryable` |

**Spring vs Spring Boot** in one sentence: Spring Framework gives you the container and the modules; Spring Boot configures them for you with sensible defaults and adds an embedded server. Day 14 covers Boot. Today is about the container itself, without Boot.

---

## 2. The IoC Container

### 2.1 Your First Context

```java
@Repository
class PatientRepository {
    String findName(long id) { return "Patient-" + id; }
}

@Service
class PatientService {
    private final PatientRepository repo;
    PatientService(PatientRepository repo) { this.repo = repo; }
    String greet(long id) { return "Hello " + repo.findName(id); }
}

@Configuration
@ComponentScan("com.hospital")
class AppConfig {}

try (var ctx = new AnnotationConfigApplicationContext(AppConfig.class)) {
    PatientService service = ctx.getBean(PatientService.class);
    System.out.println(service.greet(7));
    for (String name : ctx.getBeanDefinitionNames())
        if (!name.startsWith("org.springframework")) System.out.println("bean: " + name);
}
```
**Output**:
```
Hello Patient-7
bean: appConfig
bean: patientRepository
bean: patientService
```

What happened, step by step:

1. `@ComponentScan` made Spring read the classes of the package `com.hospital`.
2. It found `@Repository` and `@Service` and registered a **bean definition** (a recipe) for each.
3. It created `PatientRepository` first, because `PatientService` needs it.
4. It called `new PatientService(patientRepository)`.
5. The bean names are the class names with a lower-case first letter.

You never wrote `new PatientService(...)`.

### 2.2 `BeanFactory` vs `ApplicationContext`

`BeanFactory` is the basic container. `ApplicationContext` **extends** it and adds what real applications need.

```java
@Component class SlowReport {
    SlowReport() { System.out.println("   SlowReport created"); }
}

System.out.println("1. BeanFactory");
var factory = new DefaultListableBeanFactory();
factory.registerBeanDefinition("slowReport", new RootBeanDefinition(SlowReport.class));
System.out.println("   registered, not created yet");
factory.getBean("slowReport");

System.out.println("2. ApplicationContext");
var ctx = new AnnotationConfigApplicationContext(SlowReport.class);
System.out.println("   context is ready");
```
**Output**:
```
1. BeanFactory
   registered, not created yet
   SlowReport created
2. ApplicationContext
   SlowReport created
   context is ready
```

| | `BeanFactory` | `ApplicationContext` |
|---|---|---|
| Creates singletons | **Lazily**, on the first `getBean` | **Eagerly**, at startup |
| Finds `BeanPostProcessor`s by itself | ❌ You register them by hand | ✅ |
| `@Autowired`, `@PostConstruct`, AOP | ❌ Not without extra setup | ✅ |
| Events, messages (i18n), resources, `Environment` | ❌ | ✅ |
| When to use | Almost never directly | Always |

**Why is eager creation better?** A missing dependency or a wrong property stops the application at **startup**, in front of the person who deploys it, and not at 2 a.m. when the first user opens the report.

Common implementations of `ApplicationContext`:

| Class | Used for |
|---|---|
| `AnnotationConfigApplicationContext` | Java config, no web |
| `ClassPathXmlApplicationContext` | Old XML configuration |
| `AnnotationConfigServletWebServerApplicationContext` | What Spring Boot creates for a web application |
| `GenericApplicationContext` | Registering beans in code |

### 2.3 What Happens at Startup

```
 new AnnotationConfigApplicationContext(AppConfig.class)
        │
        ▼
 1. READ CONFIGURATION       scan packages, read @Configuration classes
        │
        ▼
 2. BEAN DEFINITIONS         one recipe per bean: class, scope, dependencies, lazy?, init method
        │
        ▼
 3. BeanFactoryPostProcessor may CHANGE THE RECIPES  (e.g. resolve ${...} placeholders)
        │
        ▼
 4. REGISTER BeanPostProcessors
        │
        ▼
 5. CREATE SINGLETONS        in dependency order; each bean goes through its lifecycle (section 7)
        │
        ▼
 6. ContextRefreshedEvent    the application is ready
```

> The key idea is the difference between a **bean definition** (the recipe) and a **bean** (the cooked dish). Steps 1–3 work only with recipes. Many "magic" features are changes to recipes before anything is cooked.

You can look at a recipe:

```java
@Service @Scope("prototype") @Lazy class LabService {}

var ctx = new AnnotationConfigApplicationContext(LabService.class);
BeanDefinition d = ctx.getBeanDefinition("labService");
System.out.println(d.getBeanClassName() + " scope=" + d.getScope() + " lazy=" + d.isLazyInit());
```
**Output**:
```
com.hospital.LabService scope=prototype lazy=true
```

### 2.4 Asking for Beans

```java
interface Ward {}
@Component class Icu implements Ward {}
@Component class Opd implements Ward {}

var ctx = new AnnotationConfigApplicationContext(Icu.class, Opd.class);
System.out.println(ctx.getBean("icu").getClass().getSimpleName());          // by name, returns Object
System.out.println(ctx.getBean(Opd.class).getClass().getSimpleName());      // by type
System.out.println(ctx.getBeansOfType(Ward.class).keySet());                // all of one type
System.out.println(ctx.containsBean("lab"));
try { ctx.getBean("lab"); } catch (NoSuchBeanDefinitionException e) { System.out.println(e.getMessage()); }
try { ctx.getBean(Ward.class); } catch (NoUniqueBeanDefinitionException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
Icu
Opd
[icu, opd]
false
No bean named 'lab' available
No qualifying bean of type 'com.hospital.Ward' available: expected single matching bean but found 2: icu,opd
```

> [!WARNING]
> Calling `getBean()` in business code is an anti-pattern called **Service Locator**. It hides dependencies and ties your class to Spring. It is fine in `main`, in demos such as these, and in framework code. Everywhere else, use injection.

---

## 3. Dependency Injection

### 3.1 Constructor Injection

```java
@Repository class BedRepository { int free() { return 3; } }
@Component  class AuditLog { void write(String s) { System.out.println("audit: " + s); } }

@Service
class BedService {
    private final BedRepository beds;
    private final AuditLog audit;

    BedService(BedRepository beds, AuditLog audit) {      // no @Autowired needed: only one constructor
        this.beds = beds;
        this.audit = audit;
    }
    void assign() { audit.write("assigned, free beds were " + beds.free()); }
}

var ctx = new AnnotationConfigApplicationContext(BedRepository.class, AuditLog.class, BedService.class);
ctx.getBean(BedService.class).assign();
```
**Output**:
```
audit: assigned, free beds were 3
```

**Rules for constructors:**

| Situation | What Spring does |
|---|---|
| One constructor | Uses it. `@Autowired` is optional (since Spring 4.3) |
| Several constructors, one with `@Autowired` | Uses that one |
| Several constructors, none marked, a no-arg one exists | Uses the no-arg constructor |
| Several constructors, none marked, no no-arg one | Fails at startup |

With Lombok, `@RequiredArgsConstructor` generates the constructor for all `final` fields, which is what you will see in many projects.

### 3.2 Setter Injection

```java
@Component class AuditLog { void write(String s) { System.out.println("audit: " + s); } }

@Service
class DischargeService {
    private AuditLog audit;

    @Autowired
    void setAudit(AuditLog audit) {
        System.out.println("setter called");
        this.audit = audit;
    }
    void discharge() { audit.write("discharged"); }
}

var ctx = new AnnotationConfigApplicationContext(AuditLog.class, DischargeService.class);
ctx.getBean(DischargeService.class).discharge();
```
**Output**:
```
setter called
audit: discharged
```

The object exists before the setter is called, so for a short time it is incomplete. Use setter injection for **optional** dependencies that have a reasonable default.

### 3.3 Field Injection

```java
@Component class AuditLog { void write(String s) { System.out.println("audit: " + s); } }

@Service
class TransferService {
    @Autowired private AuditLog audit;                 // set by reflection after the constructor

    void transfer() { audit.write("transferred"); }
}

new AnnotationConfigApplicationContext(AuditLog.class, TransferService.class)
        .getBean(TransferService.class).transfer();

new TransferService().transfer();                      // what a plain unit test would do
```
**Output**:
```
audit: transferred
Exception: java.lang.NullPointerException: Cannot invoke "com.hospital.AuditLog.write(String)" because "this.audit" is null
```

The last line shows the main problem. Java allows `new TransferService()`, although the object is unusable. Nothing in the public API tells you that `AuditLog` is required.

### 3.4 Which One and Why

| | Constructor ✅ | Setter | Field ❌ |
|---|---|---|---|
| Fields can be `final` | ✅ | ❌ | ❌ |
| Object is always complete | ✅ | ❌ | ❌ |
| Unit test without Spring | `new Service(mock)` | `s.setX(mock)` | Reflection or `@InjectMocks` |
| Dependencies are visible | ✅ In one place | Partly | Hidden |
| Too many dependencies are noticed | ✅ An 8-parameter constructor hurts | ❌ | ❌ |
| Circular dependency | Fails at startup, which is good | Possible | Possible |
| Use it for | **Everything required** | Optional things | Test classes only |

**Say this in the interview**: "I use constructor injection. The fields are final, the object can never exist without its dependencies, and I can test it with plain `new`. If the constructor gets too long, that tells me the class does too much."

### 3.5 Optional Dependencies

What if a bean may or may not exist?

```java
interface SmsGateway { default void send(String s) { System.out.println("sms " + s); } }

@Service class ReminderService {
    ReminderService(Optional<SmsGateway> a,                  // 1. Optional
                    @Nullable SmsGateway b,                  // 2. null when missing
                    ObjectProvider<SmsGateway> c) {          // 3. lazy lookup, the most flexible
        System.out.println(a.isPresent() + " " + b + " " + c.getIfAvailable());
        c.ifAvailable(g -> g.send("never printed"));
    }
    @Autowired(required = false)                             // 4. method is not called at all
    void setGateway(SmsGateway g) { System.out.println("not called"); }
}
new AnnotationConfigApplicationContext(ReminderService.class);
```
**Output**:
```
false null null
```

`ObjectProvider<T>` can do more: `getIfUnique()`, `stream()`, `orderedStream()`, and it fetches the bean only when you ask. Spring Boot's own auto-configuration classes use it everywhere.

### 3.6 Circular Dependencies

`A` needs `B` in its constructor and `B` needs `A`. Neither can be created first.

```java
@Service class AdmissionService { AdmissionService(BillingService b) {} }
@Service class BillingService   { BillingService(AdmissionService a) {} }

try {
    new AnnotationConfigApplicationContext(AdmissionService.class, BillingService.class);
} catch (UnsatisfiedDependencyException e) {
    System.out.println(e.getMostSpecificCause().getMessage());
}
```
**Output**:
```
Error creating bean with name 'admissionService': Requested bean is currently in creation: Is there an unresolvable circular reference?
```

**With setter or field injection plain Spring can solve it.** It creates `A` with `new`, puts a reference to the unfinished object in a cache, creates `B` with that early reference, and then finishes `A`.

```java
@Service class AdmissionService {
    @Autowired BillingService billing;
    AdmissionService() { System.out.println("1. new AdmissionService"); }
    @PostConstruct void init() { System.out.println("4. AdmissionService finished"); }
}
@Service class BillingService {
    @Autowired AdmissionService admissions;
    BillingService() { System.out.println("2. new BillingService"); }
    @PostConstruct void init() { System.out.println("3. BillingService finished, admissions.billing = " + admissions.billing); }
}
new AnnotationConfigApplicationContext(AdmissionService.class, BillingService.class);
```
**Output**:
```
1. new AdmissionService
2. new BillingService
3. BillingService finished, admissions.billing = null
4. AdmissionService finished
```

Line 3 shows why this is risky: `BillingService` is told that it is ready while it holds an `AdmissionService` that is only half built.

> [!WARNING]
> **Spring Boot 2.6 and later forbid circular dependencies by default**, for field and setter injection as well. There is a switch, `spring.main.allow-circular-references=true`, but it only hides the design problem.

**How to really fix it**, best first:

1. **Extract the shared part** into a third class that both can use.
2. **Publish an event** instead of calling back (section 10.1).
3. `@Lazy` on one constructor parameter: Spring injects a proxy, and the real bean is fetched on the first call. This is a quick repair, not a design.

```java
@Service class AdmissionService {
    final BillingService billing;
    AdmissionService(@Lazy BillingService b) { billing = b; System.out.println("got " + (b.getClass() == BillingService.class ? "real bean" : "a proxy")); }
}
@Service class BillingService {
    BillingService(AdmissionService a) { System.out.println("BillingService created"); }
    String total() { return "total 500"; }
}
var ctx = new AnnotationConfigApplicationContext(AdmissionService.class, BillingService.class);
System.out.println(ctx.getBean(AdmissionService.class).billing.total());
```
**Output**:
```
got a proxy
BillingService created
total 500
```

---

## 4. When Several Beans Match

### 4.1 The Error

`@Autowired` looks for a bean **by type**. Two candidates are one too many:

```java
interface Notifier { String name(); }
@Component class EmailNotifier implements Notifier { public String name() { return "email"; } }
@Component class SmsNotifier   implements Notifier { public String name() { return "sms"; } }

@Service class AlertService {
    AlertService(Notifier n) { System.out.println("using " + n.name()); }
}
try {
    new AnnotationConfigApplicationContext(EmailNotifier.class, SmsNotifier.class, AlertService.class);
} catch (UnsatisfiedDependencyException e) {
    System.out.println(e.getMostSpecificCause().getMessage());
}
```
**Output**:
```
No qualifying bean of type 'com.hospital.Notifier' available: expected single matching bean but found 2: emailNotifier,smsNotifier
```

### 4.2 `@Primary` and `@Qualifier`

```java
interface Notifier { String name(); }
@Component @Primary class EmailNotifier implements Notifier { public String name() { return "email"; } }
@Component          class SmsNotifier   implements Notifier { public String name() { return "sms"; } }

@Service class AlertService {
    AlertService(Notifier any,                                   // @Primary wins
                 @Qualifier("smsNotifier") Notifier exact,       // bean name wins over @Primary
                 Notifier smsNotifier) {                         // what will this be?
        System.out.println(any.name() + ", " + exact.name() + ", " + smsNotifier.name());
    }
}
new AnnotationConfigApplicationContext(EmailNotifier.class, SmsNotifier.class, AlertService.class);
```
**Output**:
```
email, sms, email
```

The third parameter surprises people. The parameter **name** matches a bean name, but `@Primary` is checked first, so the answer is "email". Without `@Primary`, the name would decide.

```
Find candidates BY TYPE
   │
   ├─ 0 found ──────────────► NoSuchBeanDefinitionException  (unless optional)
   ├─ 1 found ──────────────► inject it
   └─ several
        │
        ├─ @Qualifier given? ─► keep only the matching ones
        ├─ one is @Primary? ──► inject it
        ├─ @Priority value? ──► the highest priority (smallest number)
        ├─ name of the field or parameter = bean name? ──► inject it
        └─ otherwise ─────────► NoUniqueBeanDefinitionException
```

Two details for newer versions: since Spring 6.2 the name is compared **before** `@Priority`, and there is `@Fallback`, the opposite of `@Primary` ("use me only if there is nobody else").

| | `@Primary` | `@Qualifier` |
|---|---|---|
| Written on | The bean | The injection point (and optionally the bean) |
| Meaning | "Use me unless somebody asks for another" | "I want exactly this one" |
| Which wins | | ✅ `@Qualifier` |

**A custom qualifier** avoids strings, which can contain typing errors:

```java
@Qualifier @Retention(RetentionPolicy.RUNTIME) @interface Urgent {}

interface Notifier { String name(); }
@Component         class EmailNotifier implements Notifier { public String name() { return "email"; } }
@Component @Urgent class SmsNotifier   implements Notifier { public String name() { return "sms"; } }

@Service class AlertService {
    AlertService(@Urgent Notifier n) { System.out.println("urgent goes by " + n.name()); }
}
new AnnotationConfigApplicationContext(EmailNotifier.class, SmsNotifier.class, AlertService.class);
```
**Output**:
```
urgent goes by sms
```

### 4.3 Injecting All of Them

Ask for a `List` or a `Map` and you get every bean of that type. This is the cleanest way to build the **Strategy** pattern in Spring:

```java
interface DocumentExporter { String type(); String export(String doc); }
@Component @Order(2) class PdfExporter implements DocumentExporter {
    public String type() { return "pdf"; }
    public String export(String d) { return "PDF(" + d + ")"; }
}
@Component @Order(1) class CsvExporter implements DocumentExporter {
    public String type() { return "csv"; }
    public String export(String d) { return "CSV(" + d + ")"; }
}

@Service class ExportService {
    private final Map<String, DocumentExporter> byType;

    ExportService(List<DocumentExporter> all, Map<String, DocumentExporter> byBeanName) {
        System.out.println("list: " + all.stream().map(DocumentExporter::type).toList());      // @Order applies
        System.out.println("map keys: " + new TreeSet<>(byBeanName.keySet()));                 // bean names
        byType = all.stream().collect(Collectors.toMap(DocumentExporter::type, Function.identity()));
    }
    String export(String type, String doc) {
        DocumentExporter e = byType.get(type);
        if (e == null) throw new IllegalArgumentException("No exporter for " + type + ", known: " + new TreeSet<>(byType.keySet()));
        return e.export(doc);
    }
}
var s = new AnnotationConfigApplicationContext(PdfExporter.class, CsvExporter.class, ExportService.class).getBean(ExportService.class);
System.out.println(s.export("pdf", "chart"));
s.export("xls", "chart");
```
**Output**:
```
list: [csv, pdf]
map keys: [csvExporter, pdfExporter]
PDF(chart)
Exception: java.lang.IllegalArgumentException: No exporter for xls, known: [csv, pdf]
```

To support Excel, you add **one new class**. No `if`, no `switch`, no change in `ExportService`. That is the Open/Closed Principle working for real.

> [!TIP]
> **From Your Project**: If your Healthcare module treats different assessment types or document types differently, this is a strong design answer: "one interface, one bean per type, Spring injects the map". If the real code used a `switch`, say that, and offer this as the improvement you would make. An honest "what I would change" is worth more than an invented design.

**Generics count as part of the type.** This is how Spring Data can inject the right repository, and it is useful in your own code:

```java
interface Validator1<T> { String check(T t); }
record Patient(String name) {}
record Bill(int amount) {}
@Component class PatientValidator implements Validator1<Patient> { public String check(Patient p) { return p.name().isBlank() ? "name missing" : "ok"; } }
@Component class BillValidator implements Validator1<Bill> { public String check(Bill b) { return b.amount() < 0 ? "negative" : "ok"; } }

@Service class Intake {
    Intake(Validator1<Patient> p, Validator1<Bill> b) { System.out.println(p.check(new Patient(" ")) + ", " + b.check(new Bill(10))); }
}
new AnnotationConfigApplicationContext(PatientValidator.class, BillValidator.class, Intake.class);
```
**Output**:
```
name missing, ok
```

Two beans implement `Validator1`, and still no `@Qualifier` is needed.

### 4.4 `@Autowired` vs `@Resource` vs `@Inject`

| | `@Autowired` | `@Resource` | `@Inject` |
|---|---|---|---|
| From | Spring | Jakarta Annotations (JSR-250) | Jakarta Inject (JSR-330) |
| First looks **by** | Type, then name | **Name**, then type | Type, then name |
| `required = false` | ✅ | ❌ | ❌ Use `Optional` |
| On constructors | ✅ | ❌ Fields and setters only | ✅ |

```java
interface Notifier { String name(); }
@Component class EmailNotifier implements Notifier { public String name() { return "email"; } }
@Component class SmsNotifier   implements Notifier { public String name() { return "sms"; } }

@Component class Demo {
    @Resource Notifier smsNotifier;                       // by field name
    @Resource(name = "emailNotifier") Notifier other;     // by explicit name
}
var d = new AnnotationConfigApplicationContext(EmailNotifier.class, SmsNotifier.class, Demo.class).getBean(Demo.class);
System.out.println(d.smsNotifier.name() + " " + d.other.name());
```
**Output**:
```
sms email
```

---

## 5. Declaring Beans

### 5.1 Stereotype Annotations

All of them register a bean. `@Service`, `@Repository`, `@Controller` and `@Configuration` are themselves marked with `@Component`.

```
                      @Component
        ┌─────────────┬────┴────────┬──────────────────┐
     @Service    @Repository    @Controller      @Configuration
                                    │
                              @RestController  (= @Controller + @ResponseBody)
```

| Annotation | Layer | What it adds beyond `@Component` |
|---|---|---|
| `@Component` | Any helper | Nothing |
| `@Service` | Business logic | Nothing technical, only meaning for readers and pointcuts |
| `@Repository` | Data access | **Exception translation**: driver and JPA exceptions become `DataAccessException` |
| `@Controller` | Web | Spring MVC looks here for `@RequestMapping` methods |
| `@RestController` | Web | …and writes return values directly to the response body |
| `@Configuration` | Setup | `@Bean` methods run in **full mode** (5.4) |

**"Can I put `@Service` on a repository?"** The bean would be created and would work. You lose the exception translation, and you confuse the reader. **"Can I use `@Component` on a controller?"** No: since Spring 6, only `@Controller` classes are searched for request mappings.

**Exception translation shown:**

```java
@Repository class ChartRepository {
    void save() { throw new jakarta.persistence.EntityExistsException("chart 5 exists"); }      // a JPA exception
}
@Component class ChartHelper {
    void save() { throw new jakarta.persistence.EntityExistsException("chart 5 exists"); }
}
@Configuration class Cfg {
    @Bean static org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor translation() {
        return new org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor();   // Boot adds this for you
    }
    @Bean org.springframework.dao.support.PersistenceExceptionTranslator jpa() {
        return org.springframework.orm.jpa.EntityManagerFactoryUtils::convertJpaAccessExceptionIfPossible;
    }
}
var ctx = new AnnotationConfigApplicationContext(Cfg.class, ChartRepository.class, ChartHelper.class);
try { ctx.getBean(ChartRepository.class).save(); } catch (RuntimeException e) { System.out.println("@Repository: " + e.getClass().getName()); }
try { ctx.getBean(ChartHelper.class).save(); }     catch (RuntimeException e) { System.out.println("@Component:  " + e.getClass().getName()); }
```
**Output**:
```
@Repository: org.springframework.dao.DataIntegrityViolationException
@Component:  jakarta.persistence.EntityExistsException
```

The benefit: the service layer catches one Spring exception family, whichever database or persistence library is below.

### 5.2 Component Scanning

```java
@Configuration
@ComponentScan(
    basePackages = {"com.hospital.patient", "com.hospital.billing"},
    // basePackageClasses = PatientModule.class,          // safer: survives a package rename
    excludeFilters = @ComponentScan.Filter(type = FilterType.REGEX, pattern = ".*Legacy.*"))
class ScanConfig {}
```

- Without arguments, it scans the package of the annotated class and everything **below** it.
- `@SpringBootApplication` contains a `@ComponentScan` without arguments. That is why the main class belongs in the **root** package.
- The most common beginner error, "required a bean of type … that could not be found", very often means that the class is outside the scanned package.

**Bean names**: `PatientService` → `patientService`. If the first **two** letters are capitals, the name stays as it is:

```java
@Service class PatientService {}
@Service class HISGateway {}
@Service("labs") class LabService {}
System.out.println(new TreeSet<>(new AnnotationConfigApplicationContext(PatientService.class, HISGateway.class, LabService.class)
        .getBeansWithAnnotation(Service.class).keySet()));
```
**Output**:
```
[HISGateway, labs, patientService]
```

Two classes with the same simple name in different packages give the same bean name and stop the startup with a `ConflictingBeanDefinitionException`. Give one of them an explicit name.

### 5.3 `@Configuration` and `@Bean`

You cannot put `@Component` on a class from a library. A `@Bean` method builds the object for you:

```java
class SignatureClient {                                       // imagine: comes from a third-party JAR
    final String url; final Duration timeout;
    SignatureClient(String url, Duration timeout) { this.url = url; this.timeout = timeout; }
    public void close() { System.out.println("client closed"); }
}

@Configuration class IntegrationConfig {
    @Bean
    Clock clock() { return Clock.fixed(Instant.parse("2024-03-15T10:00:00Z"), ZoneOffset.UTC); }

    @Bean                                                     // the bean name is the method name
    SignatureClient signatureClient(Clock clock) {            // parameters are injected
        System.out.println("building client at " + clock.instant());
        return new SignatureClient("https://sign.example.com", Duration.ofSeconds(5));
    }
}
try (var ctx = new AnnotationConfigApplicationContext(IntegrationConfig.class)) {
    System.out.println(ctx.getBean("signatureClient", SignatureClient.class).timeout);
}
```
**Output**:
```
building client at 2024-03-15T10:00:00Z
PT5S
client closed
```

"client closed" appears although nobody asked for it. For `@Bean` methods, Spring **infers a destroy method**: a **public** no-arg method named `close` or `shutdown` is called when the context closes. Turn it off with `@Bean(destroyMethod = "")`.

| | `@Component` | `@Bean` |
|---|---|---|
| Written on | A class | A method |
| Found by | Component scan | Reading a `@Configuration` class |
| You control creation | ❌ Spring calls the constructor | ✅ Any code you like |
| For classes you cannot edit | ❌ | ✅ |
| Several beans of one class | ❌ | ✅ One method each |
| Typical use | Your own services | `RestClient`, `ObjectMapper`, `PasswordEncoder`, `Clock` |

### 5.4 Full Mode vs Lite Mode

What happens when one `@Bean` method calls another?

```java
class Pool { Pool() { System.out.println("  new Pool"); } }
class Repo { final Pool p; Repo(Pool p) { this.p = p; } }

@Configuration class Full {
    @Bean Pool pool() { return new Pool(); }
    @Bean Repo a() { return new Repo(pool()); }
    @Bean Repo b() { return new Repo(pool()); }
}
@Configuration(proxyBeanMethods = false) class Lite {
    @Bean Pool pool() { return new Pool(); }
    @Bean Repo a() { return new Repo(pool()); }
    @Bean Repo b() { return new Repo(pool()); }
}
for (Class<?> c : List.of(Full.class, Lite.class)) {
    System.out.println(c.getSimpleName());
    var ctx = new AnnotationConfigApplicationContext(c);
    System.out.println("  same pool: " + (ctx.getBean("a", Repo.class).p == ctx.getBean("b", Repo.class).p)
            + ", config class: " + ctx.getBean(c).getClass().getSimpleName());
}
```
**Output**:
```
Full
  new Pool
  same pool: true, config class: Full$$SpringCGLIB$$0
Lite
  new Pool
  new Pool
  new Pool
  same pool: false, config class: Lite
```

- **Full mode** (`@Configuration`): Spring creates a CGLIB **subclass** of your configuration class. The call `pool()` is intercepted and returns the existing singleton.
- **Lite mode** (`proxyBeanMethods = false`, or `@Bean` methods in a plain `@Component`): `pool()` is an ordinary Java call and creates a **new object each time**.

Lite mode starts faster, which is why Spring Boot uses it internally. It is safe if you pass dependencies as **method parameters** instead of calling the other method. That style works in both modes, so make it your habit.

Because of the subclass, a full `@Configuration` class must not be `final`, and its `@Bean` methods must not be `private` or `final`.

### 5.5 `@Lazy`, `@DependsOn`, `@Order`, `@Import`

```java
@Component @Lazy class HeavyReport { HeavyReport() { System.out.println("HeavyReport created"); } }
@Component("schema") class SchemaMigration { SchemaMigration() { System.out.println("schema migrated"); } }
@Component @DependsOn("schema") class CacheWarmer { CacheWarmer() { System.out.println("cache warmed"); } }

var ctx = new AnnotationConfigApplicationContext(HeavyReport.class, CacheWarmer.class, SchemaMigration.class);
System.out.println("-- ready --");
ctx.getBean(HeavyReport.class);
```
**Output**:
```
schema migrated
cache warmed
-- ready --
HeavyReport created
```

| Annotation | Effect | Do not confuse |
|---|---|---|
| `@Lazy` | Create on first use | If an eager bean injects it, it is created anyway |
| `@DependsOn("x")` | Create `x` first, although there is no injection | A normal dependency already gives this order |
| `@Order(n)` | Sorting inside an injected `List`, order of aspects, filters and runners | It does **not** control the creation order |
| `@Priority(n)` | Like `@Order`, and also decides between several candidates | |
| `@Import(Other.class)` | Adds another configuration class | |

For a whole Boot application there is `spring.main.lazy-initialization=true`. It makes startup faster in development, but in production it moves errors from startup to the first request.

**Composed annotations.** Spring reads annotations **on** annotations, so you can bundle several into one of your own:

```java
@Target(ElementType.TYPE) @Retention(RetentionPolicy.RUNTIME)
@Service @Lazy @Scope("prototype")
@interface UseCase {}

@UseCase class AdmitPatient {}

var ctx = new AnnotationConfigApplicationContext(AdmitPatient.class);
var d = ctx.getBeanDefinition("admitPatient");
System.out.println("bean found, scope " + d.getScope() + ", lazy " + d.isLazyInit());
```
**Output**:
```
bean found, scope prototype, lazy true
```

`@RestController`, `@GetMapping`, `@RequestScope` and `@SpringBootApplication` are all made in this way. The `@EnableXxx` annotations are a relative: they contain an `@Import` that adds the configuration for a feature.

### 5.6 XML vs Java vs Annotations

You will meet XML in older projects. The same bean in all three styles:

```xml
<!-- beans.xml: the style before Spring 3 -->
<beans xmlns="http://www.springframework.org/schema/beans" …>
    <bean id="auditLog" class="com.hospital.AuditLog"/>
    <bean id="bedService" class="com.hospital.BedService" init-method="start">
        <constructor-arg ref="auditLog"/>      <!-- constructor injection -->
        <property name="limit" value="20"/>    <!-- setter injection -->
    </bean>
</beans>
```

```java
class AuditLog {}
class BedService {
    private final AuditLog audit; private int limit;
    public BedService(AuditLog audit) { this.audit = audit; }
    public void setLimit(int limit) { this.limit = limit; }
    public void start() { System.out.println("started, limit " + limit + ", audit " + (audit != null)); }
}

String xml = """
    <beans xmlns="http://www.springframework.org/schema/beans"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
      <bean id="auditLog" class="com.hospital.AuditLog"/>
      <bean id="bedService" class="com.hospital.BedService" init-method="start">
        <constructor-arg ref="auditLog"/>
        <property name="limit" value="20"/>
      </bean>
    </beans>""";
var ctx = new GenericApplicationContext();
new org.springframework.beans.factory.xml.XmlBeanDefinitionReader(ctx)
        .loadBeanDefinitions(new org.springframework.core.io.ByteArrayResource(xml.getBytes()));
ctx.refresh();
```
**Output**:
```
started, limit 20, audit true
```

| | XML (Spring 1–2) | Annotations (2.5) | Java config (3.0) |
|---|---|---|---|
| Errors found | At runtime | Compile time and startup | Compile time and startup |
| Refactoring in the IDE | Weak | ✅ | ✅ |
| Configures library classes | ✅ | ❌ | ✅ |
| Where the information is | Central, separate file | In each class | Central, in Java |
| Today | Legacy only (`@ImportResource` includes it) | **Your own classes** | **Library classes and setup** |

---

## 6. Properties and Profiles

### 6.1 `@Value` and `@PropertySource`

```java
@Configuration
@PropertySource("file:hospital.properties")                // usually "classpath:hospital.properties"
class PropsConfig {
    @Bean static PropertySourcesPlaceholderConfigurer placeholders() { return new PropertySourcesPlaceholderConfigurer(); }
}

@Service class WardSettings {
    WardSettings(@Value("${ward.capacity}") int capacity,                  // text converted to int
                 @Value("${ward.names}") List<String> names,               // comma-separated
                 @Value("${ward.color:white}") String color,               // default after the colon
                 Environment env) {
        System.out.println(capacity + 1);
        System.out.println(names.size() + " " + names);
        System.out.println(color);
        System.out.println(env.getProperty("ward.capacity", Integer.class) + " " + env.getProperty("missing"));
    }
}
```
**Output**:
```
21
3 [ICU, OPD, ER]
white
20 null
```

`hospital.properties` contained `ward.capacity=20` and `ward.names=ICU,OPD,ER`.

**What if the property is missing and there is no default?**

```java
@Service class LabSettings { LabSettings(@Value("${lab.url}") String url) {} }
@Configuration class C {
    @Bean static PropertySourcesPlaceholderConfigurer p() { return new PropertySourcesPlaceholderConfigurer(); }
}
try { new AnnotationConfigApplicationContext(C.class, LabSettings.class); }
catch (BeansException e) { System.out.println(e.getMostSpecificCause().getMessage()); }
```
**Output**:
```
Could not resolve placeholder 'lab.url' in value "${lab.url}"
```

The application does not start, which is what you want. Do not hide it with an empty default such as `${lab.url:}`.

| | `@Value` | `Environment` | `@ConfigurationProperties` (Boot, Day 14) |
|---|---|---|---|
| Good for | One or two values | Dynamic lookup in code | A **group** of related values |
| Type-safe object, validation | ❌ | ❌ | ✅ |
| Relaxed names (`ward-capacity`) | Partly | Partly | ✅ |

**Three reasons why a `@Value` field is `null`:** you created the object with `new`; you read the field in the constructor, before it is injected; or the field is `static`.

### 6.2 SpEL — the Spring Expression Language

`${…}` reads a **property**. `#{…}` evaluates an **expression**.

```java
@Component("rates") class Rates { public double gst = 0.18; public List<String> codes() { return List.of("A1", "B2"); } }

@Component class Bill {
    Bill(@Value("#{rates.gst * 100}") double percent,
         @Value("#{rates.codes().size() > 1 ? 'many' : 'one'}") String size,
         @Value("#{T(java.lang.Math).max(3, 8)}") int max,
         @Value("#{systemProperties['user.home2'] ?: 'no value'}") String elvis) {
        System.out.println(percent + " " + size + " " + max + " " + elvis);
    }
}
new AnnotationConfigApplicationContext(Rates.class, Bill.class);
```
**Output**:
```
18.0 many 8 no value
```

You will use SpEL mainly inside other annotations: `@PreAuthorize("hasRole('DOCTOR') and #id == principal.id")`, `@Cacheable(key = "#patientId")`, `@EventListener(condition = "#event.urgent")`.

### 6.3 Profiles

A **profile** is a named switch. Beans marked with it exist only when the profile is active.

```java
interface PaymentGateway { String pay(); }
@Component @Profile("prod")  class RealGateway implements PaymentGateway { public String pay() { return "real money"; } }
@Component @Profile("!prod") class FakeGateway implements PaymentGateway { public String pay() { return "pretend"; } }

for (String profile : List.of("dev", "prod")) {
    var ctx = new AnnotationConfigApplicationContext();
    ctx.getEnvironment().setActiveProfiles(profile);              // must happen before refresh()
    ctx.register(RealGateway.class, FakeGateway.class);
    ctx.refresh();
    System.out.println(profile + ": " + ctx.getBean(PaymentGateway.class).pay());
}
```
**Output**:
```
dev: pretend
prod: real money
```

| Way to activate | Example |
|---|---|
| Command line | `java -jar app.jar --spring.profiles.active=prod` |
| Environment variable | `SPRING_PROFILES_ACTIVE=prod` |
| Tests | `@ActiveProfiles("test")` |
| No profile set | Beans with `@Profile("default")` are active |

Expressions are allowed: `@Profile("prod & !eu")`, `@Profile({"dev", "test"})` means **or**.

> [!WARNING]
> A misspelled profile gives no error. If `prdo` is active, every `@Profile("!prod")` bean is created in production, including the fake gateway above. For dangerous choices, make the safe variant the default and require an explicit switch for the unsafe one.

### 6.4 Conditional Beans

`@Profile` is itself built on a more general mechanism, `@Conditional`. A condition decides whether a bean definition is registered:

```java
class HasPrinter implements Condition {
    public boolean matches(ConditionContext c, org.springframework.core.type.AnnotatedTypeMetadata m) {
        return "true".equals(c.getEnvironment().getProperty("printer.enabled"));
    }
}
@Component @Conditional(HasPrinter.class) class LabelPrinter {}

System.out.println(new AnnotationConfigApplicationContext(LabelPrinter.class).getBeansOfType(LabelPrinter.class).size());
System.setProperty("printer.enabled", "true");
System.out.println(new AnnotationConfigApplicationContext(LabelPrinter.class).getBeansOfType(LabelPrinter.class).size());
```
**Output**:
```
0
1
```

**This small mechanism is the foundation of Spring Boot.** `@ConditionalOnClass`, `@ConditionalOnMissingBean` and `@ConditionalOnProperty` are ready-made conditions. Tomorrow you will see how auto-configuration is nothing more than many `@Configuration` classes with conditions.

---

## 7. Bean Lifecycle

### 7.1 The Full Sequence

```
        ┌──────────────────────────────────────────────────────────────────────┐
        │ 1. INSTANTIATION          constructor (constructor injection here)    │
        │ 2. POPULATE PROPERTIES    @Autowired fields and setters, @Value       │
        │ 3. AWARE CALLBACKS        setBeanName → setBeanFactory →              │
        │                           setApplicationContext                       │
        │ 4. BeanPostProcessor.postProcessBeforeInitialization                  │
        │ 5. INITIALISATION         @PostConstruct → afterPropertiesSet() →     │
        │                           @Bean(initMethod)                           │
        │ 6. BeanPostProcessor.postProcessAfterInitialization  ← proxies here   │
        ├──────────────────────────────────────────────────────────────────────┤
        │                     ★  BEAN READY, IN USE  ★                          │
        ├──────────────────────────────────────────────────────────────────────┤
        │ 7. DESTRUCTION            @PreDestroy → destroy() →                   │
        │    (context.close())      @Bean(destroyMethod)                        │
        └──────────────────────────────────────────────────────────────────────┘
```

Do not learn it only from the picture. Here is a bean that reports every step:

```java
@Component class Helper {}

class LifecycleBean implements BeanNameAware, BeanFactoryAware, ApplicationContextAware, InitializingBean, DisposableBean {
    LifecycleBean()                                  { System.out.println(" 1  constructor"); }
    @Autowired void setHelper(Helper h)              { System.out.println(" 2  dependencies injected"); }
    public void setBeanName(String n)                { System.out.println(" 3a BeanNameAware: " + n); }
    public void setBeanFactory(BeanFactory f)        { System.out.println(" 3b BeanFactoryAware"); }
    public void setApplicationContext(ApplicationContext c) { System.out.println(" 3c ApplicationContextAware"); }
    @PostConstruct void post()                       { System.out.println(" 5a @PostConstruct"); }
    public void afterPropertiesSet()                 { System.out.println(" 5b afterPropertiesSet"); }
    void customInit()                                { System.out.println(" 5c initMethod"); }
    void work()                                      { System.out.println("    ... working ..."); }
    @PreDestroy void pre()                           { System.out.println(" 7a @PreDestroy"); }
    public void destroy()                            { System.out.println(" 7b DisposableBean.destroy"); }
    void customDestroy()                             { System.out.println(" 7c destroyMethod"); }
}

@Component class Watcher implements BeanPostProcessor {
    public Object postProcessBeforeInitialization(Object b, String n) { if (b instanceof LifecycleBean) System.out.println(" 4  postProcessBeforeInitialization"); return b; }
    public Object postProcessAfterInitialization(Object b, String n)  { if (b instanceof LifecycleBean) System.out.println(" 6  postProcessAfterInitialization"); return b; }
}

@Configuration class Cfg {
    @Bean(initMethod = "customInit", destroyMethod = "customDestroy") LifecycleBean demo() { return new LifecycleBean(); }
}

try (var ctx = new AnnotationConfigApplicationContext(Helper.class, Watcher.class, Cfg.class)) {
    ctx.getBean(LifecycleBean.class).work();
}
```
**Output**:
```
 1  constructor
 2  dependencies injected
 3a BeanNameAware: demo
 3b BeanFactoryAware
 3c ApplicationContextAware
 4  postProcessBeforeInitialization
 5a @PostConstruct
 5b afterPropertiesSet
 5c initMethod
 6  postProcessAfterInitialization
    ... working ...
 7a @PreDestroy
 7b DisposableBean.destroy
 7c destroyMethod
```

**A detail for extra credit:** `@PostConstruct` is itself executed by a `BeanPostProcessor` (`CommonAnnotationBeanPostProcessor`), in its "before initialization" step. Spring puts its own internal processors at the end of the list, so yours run first and the textbook order holds.

### 7.2 Init and Destroy: Three Ways

| Way | Init | Destroy | Verdict |
|---|---|---|---|
| Annotations | `@PostConstruct` | `@PreDestroy` | ✅ Default choice for your classes |
| Interfaces | `InitializingBean` | `DisposableBean` | Ties the class to Spring; framework code |
| `@Bean` attributes | `initMethod` | `destroyMethod` | ✅ For library classes |

**What is `@PostConstruct` for, if there is a constructor?** With field or setter injection, dependencies are still `null` in the constructor:

```java
@Repository class CodeRepository { List<String> all() { return List.of("A00", "B01"); } }

@Service class CodeCache {
    @Autowired private CodeRepository repo;
    private Map<String, Boolean> codes = new HashMap<>();

    CodeCache()                 { System.out.println("constructor: repo = " + repo); }
    @PostConstruct void load()  { repo.all().forEach(c -> codes.put(c, true)); System.out.println("loaded " + codes.size()); }
}
new AnnotationConfigApplicationContext(CodeRepository.class, CodeCache.class);
```
**Output**:
```
constructor: repo = null
loaded 2
```

With constructor injection this difference disappears, but `@PostConstruct` is still the better place for real **work**, such as loading a cache.

> [!WARNING]
> `@PostConstruct` runs **before the proxy is created** (step 6). So `@Transactional`, `@Async` and `@Cacheable` on methods that you call from there have no effect. If you need a transaction at startup, use an `ApplicationRunner` (Boot) or `@EventListener(ApplicationReadyEvent.class)`.

**When is `@PreDestroy` called?** When the context is closed normally. Spring Boot registers a shutdown hook, so `Ctrl+C` and `kill` (SIGTERM) work. `kill -9` does not. **Prototype** beans never get a destroy call (8.1).

### 7.3 `BeanPostProcessor`

> A `BeanPostProcessor` sees **every bean** before and after initialization and may **replace it**. This is how Spring adds behaviour without touching your class.

A tiny version of what Spring does for `@Transactional`:

```java
@Retention(RetentionPolicy.RUNTIME) @interface Timed {}
interface Reports { String daily(); }

@Component class ReportsImpl implements Reports {
    @Timed public String daily() { return "daily report"; }
}

@Component class TimingProcessor implements BeanPostProcessor {
    public Object postProcessAfterInitialization(Object bean, String name) {
        boolean timed = Arrays.stream(bean.getClass().getMethods()).anyMatch(m -> m.isAnnotationPresent(Timed.class));
        if (!timed) return bean;                                              // most beans pass unchanged
        return Proxy.newProxyInstance(bean.getClass().getClassLoader(), bean.getClass().getInterfaces(), (p, m, args) -> {
            System.out.println("> start " + m.getName());
            try { return m.invoke(bean, args); } finally { System.out.println("< end " + m.getName()); }
        });
    }
}
var ctx = new AnnotationConfigApplicationContext(TimingProcessor.class, ReportsImpl.class);
Reports r = ctx.getBean(Reports.class);
System.out.println(r.daily());
System.out.println("is it ReportsImpl? " + (r instanceof ReportsImpl));
```
**Output**:
```
> start daily
< end daily
daily report
is it ReportsImpl? false
```

The object in the container is no longer your object. It is a **proxy** around it. Remember this picture; sections 9.5 and 9.6 build on it.

| Well-known processor | What it does |
|---|---|
| `AutowiredAnnotationBeanPostProcessor` | `@Autowired`, `@Value` |
| `CommonAnnotationBeanPostProcessor` | `@PostConstruct`, `@PreDestroy`, `@Resource` |
| `AnnotationAwareAspectJAutoProxyCreator` | Wraps beans in AOP proxies |
| `AsyncAnnotationBeanPostProcessor` | `@Async` |

### 7.4 `BeanFactoryPostProcessor`

It runs **earlier**, when only the recipes exist, and can change them:

```java
@Component class Badge { Badge() { System.out.println("Badge created"); } }

@Component class MakeEverythingPrototype implements BeanFactoryPostProcessor {
    public void postProcessBeanFactory(ConfigurableListableBeanFactory f) {
        System.out.println("changing the recipe, no Badge exists yet");
        f.getBeanDefinition("badge").setScope("prototype");
    }
}
var ctx = new AnnotationConfigApplicationContext(Badge.class, MakeEverythingPrototype.class);
System.out.println(ctx.getBean(Badge.class) == ctx.getBean(Badge.class));
```
**Output**:
```
changing the recipe, no Badge exists yet
Badge created
Badge created
false
```

| | `BeanFactoryPostProcessor` | `BeanPostProcessor` |
|---|---|---|
| Works on | Bean **definitions** | Bean **instances** |
| Runs | Once, before any bean is created | For every bean |
| Typical example | `PropertySourcesPlaceholderConfigurer` fills in `${…}` | AOP proxy creation |
| Declared as `@Bean` | Must be a **`static`** method, so that the configuration class need not be created too early | `static` is recommended too |

### 7.5 Startup Hooks Compared

"Where do I put code that must run at startup?" There are several places, and they run at different moments. This example uses Spring Boot, because the last two exist only there:

```java
@SpringBootApplication class App {
    @PostConstruct void a()                                         { System.out.println("1 @PostConstruct: only this bean is ready"); }
    @Bean SmartInitializingSingleton b()                            { return () -> System.out.println("2 all singletons are created"); }
    @EventListener(ContextRefreshedEvent.class) void c()            { System.out.println("3 context refreshed"); }
    @Bean org.springframework.boot.ApplicationRunner d()            { return args -> System.out.println("4 ApplicationRunner, args " + args.getNonOptionArgs()); }
    @EventListener(org.springframework.boot.context.event.ApplicationReadyEvent.class) void e() { System.out.println("5 application ready"); }
}
org.springframework.boot.SpringApplication.run(App.class, "import", "--spring.main.web-application-type=none", "--spring.main.banner-mode=off", "--spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration,org.springframework.boot.autoconfigure.orm.jpa.HibernateJpaAutoConfiguration");
```
**Output**:
```
1 @PostConstruct: only this bean is ready
2 all singletons are created
3 context refreshed
4 ApplicationRunner, args [import]
5 application ready
```

| You want to | Use |
|---|---|
| Prepare this one bean | `@PostConstruct` |
| Run a job with other beans, with working proxies and command-line arguments | `ApplicationRunner` or `CommandLineRunner` |
| Do something when the application already accepts requests | `ApplicationReadyEvent` |

If an `ApplicationRunner` throws an exception, the application stops. That is right for a required step and wrong for an optional one.

---

## 8. Bean Scopes

| Scope | One instance per | Destroy callback | Available |
|---|---|---|---|
| `singleton` (default) | Container | ✅ | Always |
| `prototype` | **Request to the container** (each injection or `getBean`) | ❌ | Always |
| `request` | HTTP request | ✅ | Web |
| `session` | HTTP session | ✅ | Web |
| `application` | `ServletContext` | ✅ | Web |
| `websocket` | WebSocket session | ✅ | Web |

### 8.1 Singleton and Prototype

```java
@Component class Registry { @PreDestroy void bye() { System.out.println("Registry destroyed"); } }
@Component @Scope("prototype") class FormDraft { @PreDestroy void bye() { System.out.println("never printed"); } }

try (var ctx = new AnnotationConfigApplicationContext(Registry.class, FormDraft.class)) {
    System.out.println("singleton same: " + (ctx.getBean(Registry.class) == ctx.getBean(Registry.class)));
    System.out.println("prototype same: " + (ctx.getBean(FormDraft.class) == ctx.getBean(FormDraft.class)));
}
```
**Output**:
```
singleton same: true
prototype same: false
Registry destroyed
```

For a prototype, Spring creates, injects and initialises the object, hands it over, and forgets it. If it holds a resource, **you** must close it.

**Spring singleton vs the Singleton design pattern:**

| | GoF Singleton | Spring singleton |
|---|---|---|
| One instance per | Class (per class loader) | **Bean definition**, per container |
| Enforced by | Private constructor | The container only; `new` still works |
| Two instances of the class possible | ❌ | ✅ Two `@Bean` methods |
| Testing | Hard, global state | Easy, pass a mock |

```java
class Mailbox {}
@Configuration class C { @Bean Mailbox inbound() { return new Mailbox(); } @Bean Mailbox outbound() { return new Mailbox(); } }
var ctx = new AnnotationConfigApplicationContext(C.class);
System.out.println(ctx.getBean("inbound") == ctx.getBean("outbound"));
System.out.println(ctx.isSingleton("inbound") + " " + ctx.isSingleton("outbound"));
```
**Output**:
```
false
true true
```

Both are singletons, and there are two of them.

### 8.2 Prototype Inside a Singleton

This is a favourite interview question. What does the second call print?

```java
@Component @Scope("prototype") class Token { final int id = ThreadLocalRandom.current().nextInt(); }

@Service class LoginService {
    private final Token token;
    LoginService(Token token) { this.token = token; }
    int login() { return token.id; }
}
LoginService s = new AnnotationConfigApplicationContext(Token.class, LoginService.class).getBean(LoginService.class);
System.out.println("new token each time? " + (s.login() != s.login()));
```
**Output**:
```
new token each time? false
```

The singleton is created **once**, so its dependency is injected **once**. The prototype effectively becomes a singleton. Three solutions:

```java
@Component @Scope("prototype") class Token { static int n; final int id = ++n; }

@Service class A {                                         // 1. ObjectProvider (or ObjectFactory, or jakarta Provider)
    private final ObjectProvider<Token> tokens;
    A(ObjectProvider<Token> tokens) { this.tokens = tokens; }
    int login() { return tokens.getObject().id; }
}
@Service abstract class B {                                // 2. @Lookup: Spring overrides the method
    @Lookup abstract Token newToken();
    int login() { return newToken().id; }
}
@Component @Scope(value = "prototype", proxyMode = ScopedProxyMode.TARGET_CLASS)
class Ticket { static int n; private final int id = ++n; int id() { return id; } }
@Service class C {                                         // 3. scoped proxy
    private final Ticket ticket;
    C(Ticket ticket) { this.ticket = ticket; }
    int login() { return ticket.id(); }                    // every CALL goes to a new Ticket
}
var ctx = new AnnotationConfigApplicationContext(Token.class, Ticket.class, A.class, B.class, C.class);
System.out.println(ctx.getBean(A.class).login() + " " + ctx.getBean(A.class).login());
System.out.println(ctx.getBean(B.class).login() + " " + ctx.getBean(B.class).login());
System.out.println(ctx.getBean(C.class).login() + " " + ctx.getBean(C.class).login());
```
**Output**:
```
1 2
3 4
1 2
```

| Solution | Comment |
|---|---|
| `ObjectProvider<T>` | ✅ Best: explicit, easy to test |
| `@Lookup` | Works, but the class is changed by CGLIB |
| Scoped proxy | A new object for **every method call**, which is rarely what you want for a prototype. It is the right tool for request and session scope |

### 8.3 Web Scopes

```java
@Component @RequestScope  class RequestInfo { static int n; private final int no = ++n; public int no() { return no; } }
@Component @SessionScope  class Basket implements java.io.Serializable { private final List<String> items = new ArrayList<>(); public List<String> items() { return items; } }

@RestController class BasketController {
    private final RequestInfo info; private final Basket basket;         // proxies, injected once
    BasketController(RequestInfo info, Basket basket) { this.info = info; this.basket = basket; }

    @PostMapping("/basket/{item}")
    String add(@PathVariable String item) {
        basket.items().add(item);
        return "request object #" + info.no() + ", again #" + info.no() + ", basket " + basket.items();
    }
}
```
**Requests and responses**:
```http
POST /basket/gloves
→ 200 OK   text/plain;charset=UTF-8
request object #1, again #1, basket [gloves]

POST /basket/masks
→ 200 OK   text/plain;charset=UTF-8
request object #2, again #2, basket [gloves, masks]
```

The controller is a singleton and is shared by all users. It holds **proxies**. On every call, the proxy finds the real object that belongs to the current request or session. `@RequestScope` is short for `@Scope(value = "request", proxyMode = TARGET_CLASS)`.

```
 BasketController (singleton)
        │ basket.items()
        ▼
   Basket PROXY ──► "which session does this thread serve?" ──► session A → Basket A
                                                            └─► session B → Basket B
```

REST APIs that use tokens are normally **stateless** and do not use session scope at all. A request-scoped bean is still useful, for example for the current user or a correlation ID.

**The trap: another thread has no current request.**

```java
@Component @RequestScope class CurrentUser { public String name() { return "asha"; } }

@RestController class WhoController {
    private final CurrentUser user;
    WhoController(CurrentUser user) { this.user = user; }

    @GetMapping("/who")
    String who() {
        String here = user.name();
        String other = CompletableFuture.supplyAsync(user::name)
                .exceptionally(e -> e.getCause().getCause().getMessage().split(":")[0]).join();
        return "request thread: " + here + "\nother thread:   " + other;
    }
}
```
**Requests and responses**:
```http
GET /who
→ 200 OK   text/plain;charset=UTF-8
request thread: asha
other thread:   No thread-bound request found
```

Read the value **before** you switch threads and pass it as a parameter. The same rule applies to the `SecurityContext` and to the logging MDC, which are also stored per thread.

### 8.4 Singletons and Thread Safety

**"Are Spring beans thread-safe?"** No. Spring guarantees one instance, nothing about threads. A web server calls the same service from 200 threads at the same time.

```java
@Service class UnsafeCounter { private int count; void hit() { count++; } int get() { return count; } }
@Service class SafeCounter { private final AtomicInteger count = new AtomicInteger(); void hit() { count.incrementAndGet(); } int get() { return count.get(); } }

var ctx = new AnnotationConfigApplicationContext(UnsafeCounter.class, SafeCounter.class);
UnsafeCounter bad = ctx.getBean(UnsafeCounter.class); SafeCounter good = ctx.getBean(SafeCounter.class);
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int t = 0; t < 8; t++) pool.submit(() -> { for (int i = 0; i < 100_000; i++) { bad.hit(); good.hit(); } });
}
System.out.println("safe:   " + good.get());
System.out.println("unsafe lost updates: " + (bad.get() < 800_000));
```
**Output**:
```
safe:   800000
unsafe lost updates: true
```

The usual answer is not a lock but **no mutable state**: services keep only `final` references to other beans, and everything about one request lives in local variables and parameters.

> [!TIP]
> **From Your Project**: A typical bug to look for in a review is a field such as `private Patient currentPatient;` in a service. With one tester it works. With two users at the same time, one of them may see the other's patient, which in healthcare is a data privacy incident. Being able to explain **why** this happens (singleton scope plus shared field) shows real understanding.

---

## 9. Aspect-Oriented Programming

### 9.1 The Vocabulary

Logging, security, transactions and timing are needed in **many** classes. They are called **cross-cutting concerns**. Without AOP they are copied into every method:

```
 WITHOUT AOP                                   WITH AOP
 admit()     { log; begin tx; ★work; commit }  admit()     { ★work }
 discharge() { log; begin tx; ★work; commit }  discharge() { ★work }
 transfer()  { log; begin tx; ★work; commit }  transfer()  { ★work }
                                                   ▲
                                               one aspect: log + tx around all of them
```

| Term | Meaning | Memory aid |
|---|---|---|
| **Aspect** | The class that holds the cross-cutting code | WHAT module |
| **Join point** | A place where code could be added. In Spring AOP: always a **method execution** | POSSIBLE places |
| **Pointcut** | An expression that selects join points | WHERE exactly |
| **Advice** | The code to run there | WHAT and WHEN |
| **Target** | The original bean | |
| **Proxy** | The object that callers really get | |
| **Weaving** | Connecting aspects to targets. Spring does it at **runtime**; AspectJ can do it at compile or load time | |

### 9.2 The Five Advice Types

```java
@Service class BillingService {
    String bill(int amount) {
        System.out.println("      [target] bill " + amount);
        if (amount < 0) throw new IllegalArgumentException("negative");
        return "INV-" + amount;
    }
}

@Aspect @Component class AllAdvice {
    @Pointcut("execution(* com.hospital.BillingService.*(..))") void billing() {}       // a reusable name

    @Around("billing()") Object around(ProceedingJoinPoint pjp) throws Throwable {
        System.out.println("1 around: before");
        try { return pjp.proceed(); } finally { System.out.println("6 around: after"); }
    }
    @Before("billing()") void before(JoinPoint jp) { System.out.println("2 before " + jp.getSignature().getName() + Arrays.toString(jp.getArgs())); }
    @AfterReturning(pointcut = "billing()", returning = "r") void ok(Object r) { System.out.println("4 afterReturning " + r); }
    @AfterThrowing(pointcut = "billing()", throwing = "e") void failed(Exception e) { System.out.println("4 afterThrowing " + e.getMessage()); }
    @After("billing()") void after() { System.out.println("5 after (finally)"); }
}

@Configuration @EnableAspectJAutoProxy class Cfg {}

var ctx = new AnnotationConfigApplicationContext(Cfg.class, AllAdvice.class, BillingService.class);
var billing = ctx.getBean(BillingService.class);
billing.bill(500);
System.out.println("--- now with an exception ---");
try { billing.bill(-1); } catch (IllegalArgumentException e) { System.out.println("caller got: " + e.getMessage()); }
```
**Output**:
```
1 around: before
2 before bill[500]
      [target] bill 500
4 afterReturning INV-500
5 after (finally)
6 around: after
--- now with an exception ---
1 around: before
2 before bill[-1]
      [target] bill -1
4 afterThrowing negative
5 after (finally)
6 around: after
caller got: negative
```

| Advice | Runs | Can it change the result or stop the call? |
|---|---|---|
| `@Before` | Before the method | Only by throwing |
| `@AfterReturning` | After success, sees the result | ❌ (it can change a mutable result object) |
| `@AfterThrowing` | After an exception | ❌ It cannot swallow the exception, only throw another |
| `@After` | Always, like `finally` | ❌ |
| `@Around` | Around everything | ✅ Everything: skip, repeat, replace |

Use the weakest advice that does the job. `@Around` is the most powerful one, and the easiest to get wrong: if you forget `pjp.proceed()`, the real method never runs; if you forget to return its result, the caller gets `null`.

In Spring Boot, `spring-boot-starter-aop` switches on `@EnableAspectJAutoProxy` for you.

### 9.3 Pointcut Expressions

```
 execution( public    String    com.hospital.service.*Service.find*   (Long, ..)   throws Exception )
            └──┬──┘   └──┬──┘   └──────────┬───────────────┘ └──┬──┘   └───┬───┘
            modifier  return type     package and class       method   parameters
            optional  required (*)    optional                required  required
```

| Expression | Matches |
|---|---|
| `execution(* com.hospital.service.*.*(..))` | Every method of every class in the package `service` |
| `execution(* com.hospital.service..*.*(..))` | …and in its sub-packages (two dots) |
| `execution(public * *(..))` | Every public method |
| `execution(* find*(Long))` | Methods starting with `find` with exactly one `Long` |
| `within(com.hospital.service..*)` | All methods inside these types |
| `@annotation(com.hospital.Audited)` | Methods that carry `@Audited` |
| `@within(org.springframework.stereotype.Service)` | All methods in classes marked with `@Service` |
| `bean(*Service)` | Beans by name (Spring only) |
| `args(java.lang.String, ..)` | First argument is a `String` at runtime |

`..` means "any number" of parameters or packages, and `*` means "one of any kind". Combine with `&&`, `||` and `!`.

```java
@Service class PatientService { void findOne(Long id) {} void findAll() {} void save(String name) {} }
@Repository class PatientRepository { void findOne(Long id) {} }

@Aspect @Component class Spy {
    @Before("execution(* find*(..))")                                             void a(JoinPoint j) { show("find*        ", j); }
    @Before("execution(* *(Long))")                                               void b(JoinPoint j) { show("one Long     ", j); }
    @Before("@within(org.springframework.stereotype.Service) && !execution(* find*(..))") void c(JoinPoint j) { show("service !find", j); }
    void show(String p, JoinPoint j) { System.out.println(p + " → " + j.getSignature().toShortString()); }
}
@Configuration @EnableAspectJAutoProxy class Cfg {}

var ctx = new AnnotationConfigApplicationContext(Cfg.class, Spy.class, PatientService.class, PatientRepository.class);
ctx.getBean(PatientService.class).findOne(1L);
ctx.getBean(PatientService.class).findAll();
ctx.getBean(PatientService.class).save("Ravi");
ctx.getBean(PatientRepository.class).findOne(1L);
```
**Output**:
```
find*         → PatientService.findOne(..)
one Long      → PatientService.findOne(..)
find*         → PatientService.findAll()
service !find → PatientService.save(..)
find*         → PatientRepository.findOne(..)
one Long      → PatientRepository.findOne(..)
```

### 9.4 A Custom Annotation With an Aspect

This is the practical form you will use at work: mark a method, and one aspect does the rest.

```java
@Target(ElementType.METHOD) @Retention(RetentionPolicy.RUNTIME) @interface Audited { String value(); }

@Service class ChartService {
    @Audited("CHART_VIEW") String view(long patientId) { return "chart of " + patientId; }
    @Audited("CHART_DELETE") void delete(long patientId) { throw new IllegalStateException("chart is signed"); }
}

@Aspect @Component class AuditAspect {
    @Around("@annotation(audited)")                                      // binds the annotation to the parameter
    Object audit(ProceedingJoinPoint pjp, Audited audited) throws Throwable {
        String line = audited.value() + " args=" + Arrays.toString(pjp.getArgs());
        try {
            Object result = pjp.proceed();
            System.out.println("AUDIT ok     " + line);
            return result;                                               // never forget this
        } catch (Throwable t) {
            System.out.println("AUDIT failed " + line + " reason=" + t.getMessage());
            throw t;                                                     // rethrow, do not swallow
        }
    }
}
@Configuration @EnableAspectJAutoProxy class Cfg {}

var s = new AnnotationConfigApplicationContext(Cfg.class, AuditAspect.class, ChartService.class).getBean(ChartService.class);
System.out.println(s.view(7));
s.delete(7);
```
**Output**:
```
AUDIT ok     CHART_VIEW args=[7]
chart of 7
AUDIT failed CHART_DELETE args=[7] reason=chart is signed
Exception: java.lang.IllegalStateException: chart is signed
```

Do not log full arguments in a real healthcare system: they contain patient data. Log the ID, the user and the action.

**Another classic, a retry aspect:**

```java
@Retention(RetentionPolicy.RUNTIME) @interface Retry { int times() default 3; }

@Service class LabClient {
    int calls;
    @Retry(times = 4) String fetch() {
        if (++calls < 3) throw new IllegalStateException("timeout on call " + calls);
        return "result after " + calls + " calls";
    }
}
@Aspect @Component class RetryAspect {
    @Around("@annotation(retry)") Object run(ProceedingJoinPoint pjp, Retry retry) throws Throwable {
        for (int i = 1; ; i++) {
            try { return pjp.proceed(); }
            catch (IllegalStateException e) {
                System.out.println("attempt " + i + " failed: " + e.getMessage());
                if (i == retry.times()) throw e;
            }
        }
    }
}
@Configuration @EnableAspectJAutoProxy class Cfg {}
System.out.println(new AnnotationConfigApplicationContext(Cfg.class, RetryAspect.class, LabClient.class).getBean(LabClient.class).fetch());
```
**Output**:
```
attempt 1 failed: timeout on call 1
attempt 2 failed: timeout on call 2
result after 3 calls
```

In production you would use Resilience4j or Spring Retry (Day 17), which also wait between attempts.

### 9.5 Proxies: JDK vs CGLIB

```
  caller ──► ┌────────────── PROXY ──────────────┐
             │ 1. run advice (begin tx, log…)     │
             │ 2. call the target ────────────────┼──► real bean: ★ your code ★
             │ 3. run advice (commit, log…)       │
             └────────────────────────────────────┘
```

```java
interface Lab { String test(); }
@Service class LabService implements Lab { public String test() { return "ok"; } }
@Service class WardService { String name() { return "ICU"; } }                      // no interface

@Aspect @Component class Any { @Before("within(com.hospital.*Service)") void x() {} }
@Configuration @EnableAspectJAutoProxy(proxyTargetClass = false) class Cfg {}       // Spring's own default

var ctx = new AnnotationConfigApplicationContext(Cfg.class, Any.class, LabService.class, WardService.class);
Object lab = ctx.getBean("labService"), ward = ctx.getBean("wardService");
System.out.println("lab:  JDK proxy " + AopUtils.isJdkDynamicProxy(lab) + ", is a LabService " + (lab instanceof LabService));
System.out.println("ward: CGLIB     " + AopUtils.isCglibProxy(ward) + ", " + ward.getClass().getSimpleName());
System.out.println("behind the proxy: " + AopUtils.getTargetClass(lab).getSimpleName());
ctx.getBean(LabService.class);
```
**Output**:
```
lab:  JDK proxy true, is a LabService false
ward: CGLIB     true, WardService$$SpringCGLIB$$0
behind the proxy: LabService
Exception: org.springframework.beans.factory.NoSuchBeanDefinitionException: No qualifying bean of type 'com.hospital.LabService' available
```

| | JDK dynamic proxy | CGLIB proxy |
|---|---|---|
| How | Implements the same **interfaces** | Creates a **subclass** at runtime |
| Needs | At least one interface | A class that is not `final` |
| Cannot intercept | Methods that are not in the interface | `final`, `private` and `static` methods |
| Inject by class type | ❌ Fails, as above | ✅ |
| Default in | Plain Spring, when there is an interface | **Spring Boot, always** (`spring.aop.proxy-target-class=true`) |

**What happens with a `final` method?** No error, which is the dangerous part:

```java
@Service class PharmacyService {
    private String name = "Main pharmacy";
    String open()          { return "open(): "  + name; }
    final String closed()  { return "closed(): " + name; }              // cannot be overridden by the proxy
}
@Aspect @Component class Any { @Before("within(com.hospital.PharmacyService)") void x() { System.out.println("advice runs"); } }
@Configuration @EnableAspectJAutoProxy class Cfg {}

var p = new AnnotationConfigApplicationContext(Cfg.class, Any.class, PharmacyService.class).getBean(PharmacyService.class);
System.out.println(p.open());
System.out.println(p.closed());
```
**Output**:
```
advice runs
open(): Main pharmacy
closed(): null
```

The second call skips the advice, and it even reads `null`, because it runs on the proxy object itself, whose fields were never set. This matters for Kotlin and for people who add `final` to everything.

### 9.6 Self-Invocation

**The most important practical fact about Spring AOP**, and the cause of most "my `@Transactional` does not work" questions:

```java
@Retention(RetentionPolicy.RUNTIME) @interface Tx {}

@Service class AdmissionService {
    void admitAll() { System.out.println("admitAll"); admit("Ravi"); this.admit("Asha"); }     // internal calls
    @Tx void admit(String name) { System.out.println("  admit " + name); }
}
@Aspect @Component class TxAspect {
    @Around("@annotation(com.hospital.Tx)") Object tx(ProceedingJoinPoint p) throws Throwable {
        System.out.println("  BEGIN"); try { return p.proceed(); } finally { System.out.println("  COMMIT"); }
    }
}
@Configuration @EnableAspectJAutoProxy class Cfg {}

var s = new AnnotationConfigApplicationContext(Cfg.class, TxAspect.class, AdmissionService.class).getBean(AdmissionService.class);
System.out.println("called from outside:"); s.admit("Meera");
System.out.println("called from inside:");  s.admitAll();
```
**Output**:
```
called from outside:
  BEGIN
  admit Meera
  COMMIT
called from inside:
admitAll
  admit Ravi
  admit Asha
```

```
 outside ──► PROXY.admit() ──► advice ──► target.admit()          ✅ advice runs

 outside ──► PROXY.admitAll() ──► target.admitAll()
                                      │ this.admit()               ❌ "this" is the target,
                                      └──► target.admit()             the proxy is not involved
```

**Fixes**, best first:

| Fix | Comment |
|---|---|
| Move the method to **another bean** | ✅ Clean, and usually a better design |
| Put the annotation on the **outer** method | ✅ If that is really what you want |
| Inject yourself with `@Lazy` and call `self.admit()` | Works, looks strange, needs a comment |
| `AopContext.currentProxy()` | Needs `exposeProxy = true`; ties the code to Spring |
| AspectJ weaving instead of proxies | No proxy, no problem, but a heavier build |

```java
@Retention(RetentionPolicy.RUNTIME) @interface Tx {}
@Service class AdmissionService {
    private final AdmissionService self;
    AdmissionService(@Lazy AdmissionService self) { this.self = self; }
    void admitAll() { self.admit("Ravi"); }                               // goes through the proxy
    @Tx void admit(String name) { System.out.println("  admit " + name); }
}
@Aspect @Component class TxAspect {
    @Around("@annotation(com.hospital.Tx)") Object tx(ProceedingJoinPoint p) throws Throwable {
        System.out.println("  BEGIN"); try { return p.proceed(); } finally { System.out.println("  COMMIT"); }
    }
}
@Configuration @EnableAspectJAutoProxy class Cfg {}
new AnnotationConfigApplicationContext(Cfg.class, TxAspect.class, AdmissionService.class).getBean(AdmissionService.class).admitAll();
```
**Output**:
```
  BEGIN
  admit Ravi
  COMMIT
```

The same rule applies to **everything** that is built on proxies: `@Transactional`, `@Async`, `@Cacheable`, `@PreAuthorize`, `@Retryable`, `@Validated`.

### 9.7 Several Aspects

`@Order` decides who is on the outside. A lower number means **further outside**: first in, last out.

```java
@Service class Work { void run() { System.out.println("    work"); } }
@Aspect @Component @Order(1) class Security {
    @Around("within(com.hospital.Work)") Object a(ProceedingJoinPoint p) throws Throwable {
        System.out.println("security in"); try { return p.proceed(); } finally { System.out.println("security out"); } } }
@Aspect @Component @Order(2) class Transaction {
    @Around("within(com.hospital.Work)") Object a(ProceedingJoinPoint p) throws Throwable {
        System.out.println("  tx begin"); try { return p.proceed(); } finally { System.out.println("  tx end"); } } }
@Configuration @EnableAspectJAutoProxy class Cfg {}
new AnnotationConfigApplicationContext(Cfg.class, Transaction.class, Security.class, Work.class).getBean(Work.class).run();
```
**Output**:
```
security in
  tx begin
    work
  tx end
security out
```

The order matters in practice. A retry aspect must be **outside** the transaction, so that each attempt gets a new one. If it is inside, the second attempt runs in a transaction that is already marked for rollback.

**Where Spring itself uses these proxies:**

| Annotation | What the advice does | Day |
|---|---|---|
| `@Transactional` | Begin, commit or roll back | 15 |
| `@Cacheable`, `@CacheEvict` | Look in the cache before calling the method | 16 |
| `@Async` | Hand the call to a thread pool | 16 |
| `@PreAuthorize` | Check the permission, throw `AccessDeniedException` | 16 |
| `@Validated` on a class | Validate the parameters | 14 |
| `@CircuitBreaker`, `@Retry` (Resilience4j) | Protect remote calls | 17 |

Because all of them are proxies, all of them share the rules of 9.5 and 9.6: no self-invocation, no `private` and no `final` methods.

**Spring AOP compared with full AspectJ:**

| | Spring AOP | AspectJ |
|---|---|---|
| Works with | Proxies at runtime | Changed bytecode (compile time or load time) |
| Join points | Method execution on Spring beans | Also constructors, field access, static methods, any object |
| Self-invocation | ❌ | ✅ |
| Setup | None | Special compiler or Java agent |
| Relation | Uses AspectJ's **annotations and pointcut language** | The complete AOP system |

---

## 10. Other Container Services

### 10.1 Events

Events let one bean react to another without either knowing the other:

```java
record PatientAdmitted(long id, boolean urgent) {}                        // any object can be an event

@Service class AdmissionService {
    private final ApplicationEventPublisher events;
    AdmissionService(ApplicationEventPublisher events) { this.events = events; }
    void admit(long id, boolean urgent) {
        System.out.println("saved patient " + id);
        events.publishEvent(new PatientAdmitted(id, urgent));
        System.out.println("admit() finished");
    }
}
@Component class BedListener     { @EventListener @Order(1) void on(PatientAdmitted e) { System.out.println("  reserve bed for " + e.id()); } }
@Component class OnCallListener  { @EventListener(condition = "#e.urgent") @Order(2) void on(PatientAdmitted e) { System.out.println("  page the doctor on call"); } }

var ctx = new AnnotationConfigApplicationContext(AdmissionService.class, BedListener.class, OnCallListener.class);
ctx.getBean(AdmissionService.class).admit(1, false);
ctx.getBean(AdmissionService.class).admit(2, true);
```
**Output**:
```
saved patient 1
  reserve bed for 1
admit() finished
saved patient 2
  reserve bed for 2
  page the doctor on call
admit() finished
```

**Events are synchronous by default.** The listeners run in the same thread and inside the same transaction, before `admit()` finishes. An exception in a listener reaches the publisher.

| Need | Use |
|---|---|
| Run in another thread | `@Async` on the listener, with `@EnableAsync` |
| Run only after the commit (e-mail, message) | `@TransactionalEventListener(phase = AFTER_COMMIT)` (Day 15) |
| Tell another **application** | Kafka or RabbitMQ (Day 18). Spring events never leave the JVM |

| Built-in event | When |
|---|---|
| `ContextRefreshedEvent` | All singletons are created |
| `ContextClosedEvent` | Shutdown begins |
| `ApplicationReadyEvent` (Boot) | The application accepts requests |

### 10.2 Messages in Several Languages

```java
var messages = new StaticMessageSource();                       // real projects: messages_en.properties, messages_hi.properties
messages.addMessage("welcome", Locale.ENGLISH, "Welcome, {0}. You have {1} appointments.");
messages.addMessage("welcome", Locale.FRENCH, "Bienvenue, {0}. Vous avez {1} rendez-vous.");
Object[] args = {"Asha", 2};
System.out.println(messages.getMessage("welcome", args, Locale.ENGLISH));
System.out.println(messages.getMessage("welcome", args, Locale.FRENCH));
System.out.println(messages.getMessage("unknown.key", null, "default text", Locale.ENGLISH));
```
**Output**:
```
Welcome, Asha. You have 2 appointments.
Bienvenue, Asha. Vous avez 2 rendez-vous.
default text
```

`ApplicationContext` is itself a `MessageSource`. In Spring Boot you only create `messages.properties` files.

### 10.3 Resources

```java
org.springframework.core.io.ResourceLoader loader = new AnnotationConfigApplicationContext();
for (String s : List.of("classpath:logback.xml", "file:/etc/hosts", "https://example.com/a.json"))
    System.out.println(loader.getResource(s).getClass().getSimpleName());
System.out.println(loader.getResource("classpath:missing.txt").exists());
```
**Output**:
```
ClassPathResource
FileUrlResource
UrlResource
false
```

One interface, `Resource`, for files, the classpath and URLs. You can inject one with `@Value("classpath:codes.csv") Resource codes`. In a packaged JAR, use `getInputStream()` and not `getFile()`: a file inside a JAR is not a file on disk.

### 10.4 Testing With the Container

Most of your tests need no Spring at all: call the constructor and pass mocks. When you want to test the **wiring** itself, let the test start a small context:

```java
@Service class DoseService { private final Clock clock; DoseService(Clock clock) { this.clock = clock; } String next() { return LocalTime.now(clock).plusHours(8).toString(); } }

@Configuration @Import(DoseService.class) class TestConfig {
    @Bean Clock clock() { return Clock.fixed(Instant.parse("2024-03-15T10:00:00Z"), ZoneOffset.UTC); }
}

@SpringJUnitConfig(TestConfig.class)                          // = JUnit 5 extension + context configuration
class DoseServiceTest {
    @Autowired DoseService service;                           // field injection is fine in tests
    static ApplicationContext first;

    @Test void nextDoseIsEightHoursLater() { assertEquals("18:00", service.next()); }
    @Test void contextIsReused(@Autowired ApplicationContext ctx) {
        if (first == null) first = ctx;
        assertSame(first, ctx);
    }
}
```
**Output**:
```
DoseServiceTest
  ✔ contextIsReused(ApplicationContext)
  ✔ nextDoseIsEightHoursLater()
2 passed, 0 failed
```

Spring **caches** the context between test classes that use the same configuration. This is why 200 integration tests do not start the application 200 times. `@DirtiesContext` throws the cached context away, so use it only when a test really changes it. Day 16 covers testing in depth.

---

## 11. Workshop: Write a Mini Spring

If you can build a tiny container, you will never again find Spring mysterious. This one supports constructor injection, `@PostConstruct`, lookup by interface, singletons and the detection of circular dependencies, in about 35 lines:

```java
@Retention(RetentionPolicy.RUNTIME) @interface MiniComponent {}

class MiniContext {
    private final List<Class<?>> definitions = new ArrayList<>();        // the recipes
    private final Map<Class<?>, Object> singletons = new LinkedHashMap<>();
    private final Deque<Class<?>> inCreation = new ArrayDeque<>();

    MiniContext(Class<?>... classes) {
        for (Class<?> c : classes) if (c.isAnnotationPresent(MiniComponent.class)) definitions.add(c);
        definitions.forEach(this::create);                               // eager, like ApplicationContext
    }

    <T> T getBean(Class<T> type) {
        List<Class<?>> found = definitions.stream().filter(type::isAssignableFrom).toList();
        if (found.isEmpty()) throw new IllegalStateException("No bean of type " + type.getSimpleName());
        if (found.size() > 1) throw new IllegalStateException("Expected 1 but found " + found.size() + " beans of type " + type.getSimpleName());
        return type.cast(create(found.get(0)));
    }

    private Object create(Class<?> c) {
        if (singletons.containsKey(c)) return singletons.get(c);
        if (inCreation.contains(c)) throw new IllegalStateException("Circular dependency: " + c.getSimpleName());
        inCreation.push(c);
        try {
            Constructor<?> k = c.getDeclaredConstructors()[0];
            Object[] params = Arrays.stream(k.getParameterTypes()).map(this::getBean).toArray();   // recursion = injection
            k.setAccessible(true);
            Object bean = k.newInstance(params);
            for (Method m : c.getDeclaredMethods())
                if (m.isAnnotationPresent(PostConstruct.class)) { m.setAccessible(true); m.invoke(bean); }
            singletons.put(c, bean);
            return bean;
        } catch (ReflectiveOperationException e) { throw new IllegalStateException(e); }
        finally { inCreation.pop(); }
    }
}

interface Repo { String find(); }
@MiniComponent class Service1 { final Repo repo; Service1(Repo repo) { this.repo = repo; }
    @PostConstruct void init() { System.out.println("Service1 ready with " + repo.getClass().getSimpleName()); } }
@MiniComponent class SqlRepo implements Repo { SqlRepo() { System.out.println("new SqlRepo"); } public String find() { return "row"; } }
@MiniComponent class Chicken { Chicken(Egg e) {} }
@MiniComponent class Egg { Egg(Chicken c) {} }

var ctx = new MiniContext(Service1.class, SqlRepo.class);
System.out.println(ctx.getBean(Service1.class).repo.find() + " " + (ctx.getBean(Repo.class) == ctx.getBean(SqlRepo.class)));
new MiniContext(Chicken.class, Egg.class);
```
**Output**:
```
new SqlRepo
Service1 ready with SqlRepo
row true
Exception: java.lang.IllegalStateException: Circular dependency: Chicken
```

| Mini version | Real Spring |
|---|---|
| `definitions` | `BeanDefinition` objects in `DefaultListableBeanFactory` |
| `singletons` map | The **singleton cache** (`singletonObjects`, a `ConcurrentHashMap`) |
| `inCreation` | `singletonsCurrentlyInCreation` |
| Recursion in `create` | Exactly the same idea |
| Missing here | Scopes, qualifiers, post-processors, proxies, destroy callbacks |

---

## 12. Practice — Solved

### 12.1 Task: Refactor This Class

**Given:**

```java
class DischargeService {
    private JdbcPatientRepository repo = new JdbcPatientRepository();
    private static AuditLog audit = AuditLog.getInstance();

    void discharge(long id) {
        if (LocalDateTime.now().getHour() < 8) throw new IllegalStateException("too early");
        repo.markDischarged(id);
        audit.write("discharged " + id);
    }
}
```

**What is wrong?** It creates its own repository; it uses a global singleton; and it reads the system clock, so a test gives different results in the morning and in the afternoon.

**Solution:** turn all three into constructor parameters. Time is a dependency too.

```java
interface PatientRepository { void markDischarged(long id); }
interface AuditLog { void write(String s); }

@Service class DischargeService {
    private final PatientRepository repo; private final AuditLog audit; private final Clock clock;
    DischargeService(PatientRepository repo, AuditLog audit, Clock clock) { this.repo = repo; this.audit = audit; this.clock = clock; }

    void discharge(long id) {
        if (LocalTime.now(clock).getHour() < 8) throw new IllegalStateException("too early");
        repo.markDischarged(id);
        audit.write("discharged " + id);
    }
}

// A test without Spring, without a mocking library, and with full control over the time:
List<String> log = new ArrayList<>();
Clock nine  = Clock.fixed(Instant.parse("2024-03-15T09:00:00Z"), ZoneOffset.UTC);
Clock seven = Clock.fixed(Instant.parse("2024-03-15T07:00:00Z"), ZoneOffset.UTC);
new DischargeService(id -> log.add("db " + id), log::add, nine).discharge(7);
System.out.println(log);
new DischargeService(id -> log.add("db " + id), log::add, seven).discharge(8);
```
**Output**:
```
[db 7, discharged 7]
Exception: java.lang.IllegalStateException: too early
```

### 12.2 Task: Explain the Bean Lifecycle in 60 Seconds

Say it aloud:

> "Spring first reads the configuration and creates **bean definitions**. For each singleton it calls the **constructor**, then **injects** fields and setters, then calls the **Aware** interfaces, for example with the bean name. Next, every **BeanPostProcessor** runs its *before* method, then the initialisation callbacks run: **`@PostConstruct`**, `afterPropertiesSet` and the custom init method. Then the *after* methods run; this is where **AOP proxies** are created. Now the bean is ready. When the context closes, **`@PreDestroy`**, `destroy` and the custom destroy method are called. Prototype beans do not get the destroy part."

### 12.3 Task: Same Interface, Different Bean per Environment

**Requirement**: in production, documents go to a remote signature provider; in development and tests, nothing leaves the machine.

```java
interface SignatureProvider { String requestSignature(String doc); }

@Configuration class SignatureConfig {
    @Bean @Profile("prod")  SignatureProvider remote(Environment env) { return doc -> "sent " + doc + " to " + env.getProperty("sign.url"); }
    @Bean @Profile("!prod") SignatureProvider local()                 { return doc -> "pretended to sign " + doc; }
}
@Service class ConsentService {
    private final SignatureProvider provider;
    ConsentService(SignatureProvider provider) { this.provider = provider; }     // knows nothing about profiles
    String start() { return provider.requestSignature("consent.pdf"); }
}
System.setProperty("sign.url", "https://sign.example.com");
for (String p : List.of("test", "prod")) {
    var ctx = new AnnotationConfigApplicationContext();
    ctx.getEnvironment().addActiveProfile(p);
    ctx.register(SignatureConfig.class, ConsentService.class);
    ctx.refresh();
    System.out.println(p + ": " + ctx.getBean(ConsentService.class).start());
}
```
**Output**:
```
test: pretended to sign consent.pdf
prod: sent consent.pdf to https://sign.example.com
```

### 12.4 Task: Measure Slow Methods Without Touching Them

```java
@Service class ReportService { void slow() throws Exception { Thread.sleep(120); } void fast() {} }

@Aspect @Component class SlowMethodAspect {
    private static final long LIMIT_MS = 100;
    @Around("@within(org.springframework.stereotype.Service)")
    Object measure(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.nanoTime();
        try { return pjp.proceed(); }
        finally {
            long ms = (System.nanoTime() - start) / 1_000_000;
            if (ms > LIMIT_MS) System.out.println("SLOW: " + pjp.getSignature().toShortString());
        }
    }
}
@Configuration @EnableAspectJAutoProxy class Cfg {}
var r = new AnnotationConfigApplicationContext(Cfg.class, SlowMethodAspect.class, ReportService.class).getBean(ReportService.class);
r.fast();
r.slow();
```
**Output**:
```
SLOW: ReportService.slow()
```

### 12.5 Task: Read the Startup Error

Startup errors are long. **Go to the last "nested exception" or "Caused by" and read that line first.** The rest only tells you who needed whom.

| Exception | Meaning | First things to check |
|---|---|---|
| `NoSuchBeanDefinitionException` | No bean of this type or name | Annotation missing? Outside the scanned package? Profile not active? Interface without implementation? |
| `NoUniqueBeanDefinitionException` | Several candidates | `@Primary` or `@Qualifier` |
| `UnsatisfiedDependencyException` | Wrapper: a dependency of this bean failed | Read its cause |
| `BeanCurrentlyInCreationException` | Circular dependency | Section 3.6 |
| `BeanCreationException` | The constructor or an init method threw | Read its cause |
| `BeanDefinitionOverrideException` (Boot) | Two beans with the same name | Rename one |
| `BeanNotOfRequiredTypeException` | You asked for a class, but got a JDK proxy | Inject the interface |
| `IllegalArgumentException: Could not resolve placeholder` | Property missing | Name, file, profile |

### 12.6 Task: Put It All Together

**Requirement**: when a patient is admitted, save the record, choose the cheapest free ward, tell the ward, and write an audit line for every service call. New wards must be addable without changing the service.

```java
// --- domain -----------------------------------------------------------------
record Admission(long id, String patient, String ward) {}
record PatientAdmitted(Admission admission) {}

// --- strategy: one bean per ward --------------------------------------------
interface Ward { String name(); int price(); int freeBeds(); }
@Component class GeneralWard implements Ward { public String name() { return "General"; } public int price() { return 1000; } public int freeBeds() { return 0; } }
@Component class SharedRoom  implements Ward { public String name() { return "Shared";  } public int price() { return 2500; } public int freeBeds() { return 2; } }
@Component class PrivateRoom implements Ward { public String name() { return "Private"; } public int price() { return 6000; } public int freeBeds() { return 5; } }

// --- repository ---------------------------------------------------------------
interface AdmissionRepository { Admission save(String patient, String ward); }
@Repository class InMemoryAdmissionRepository implements AdmissionRepository {
    private final Map<Long, Admission> rows = new ConcurrentHashMap<>();
    private final AtomicLong ids = new AtomicLong();                                  // thread-safe state
    public Admission save(String patient, String ward) {
        var a = new Admission(ids.incrementAndGet(), patient, ward);
        rows.put(a.id(), a);
        return a;
    }
}

// --- service --------------------------------------------------------------------
@Service class AdmissionService {
    private final AdmissionRepository repo; private final List<Ward> wards; private final ApplicationEventPublisher events;
    AdmissionService(AdmissionRepository repo, List<Ward> wards, ApplicationEventPublisher events) {
        this.repo = repo; this.wards = wards; this.events = events;
    }
    Admission admit(String patient) {
        Ward ward = wards.stream().filter(w -> w.freeBeds() > 0).min(Comparator.comparingInt(Ward::price))
                .orElseThrow(() -> new IllegalStateException("hospital is full"));
        Admission a = repo.save(patient, ward.name());
        events.publishEvent(new PatientAdmitted(a));
        return a;
    }
}

// --- side effects, unknown to the service ------------------------------------------
@Component class WardNotifier { @EventListener void on(PatientAdmitted e) { System.out.println("notify ward " + e.admission().ward()); } }
@Aspect @Component class ServiceAudit {
    @AfterReturning(pointcut = "@within(org.springframework.stereotype.Service)", returning = "r")
    void audit(JoinPoint jp, Object r) { System.out.println("audit " + jp.getSignature().getName() + " → " + r); }
}

@Configuration @ComponentScan @EnableAspectJAutoProxy class HospitalConfig {}

try (var ctx = new AnnotationConfigApplicationContext(HospitalConfig.class)) {
    var service = ctx.getBean(AdmissionService.class);
    service.admit("Ravi");
    service.admit("Asha");
}
```
**Output**:
```
notify ward Shared
audit admit → Admission[id=1, patient=Ravi, ward=Shared]
notify ward Shared
audit admit → Admission[id=2, patient=Asha, ward=Shared]
```

**Which concept is where?** Stereotypes and scanning find the beans; constructor injection connects them; `List<Ward>` is the Strategy pattern; the event keeps the notifier out of the service; the aspect keeps the audit out of the service; and the repository, the only bean with state, uses thread-safe classes. If you can explain this one listing, you can explain Spring Core.

### 12.7 Task: "My Annotation Does Nothing"

`@Transactional`, `@Async`, `@Cacheable` or your own aspect is ignored, and there is no error. Go through this list in order:

1. Is the object a **bean**, or did somebody create it with `new`?
2. Is the call coming from **another** bean, or from `this`?
3. Is the method `private`, `final` or `static`?
4. Is the feature **switched on**: `@EnableAsync`, `@EnableCaching`, `@EnableScheduling`, the AOP starter?
5. Is it called from the constructor or `@PostConstruct`, before the proxy exists?
6. Does the pointcut really match? Set a breakpoint and look at the class name of the injected object. `$$SpringCGLIB$$` or `$Proxy` means that a proxy is there.

---

## 13. Common Mistakes & Anti-Patterns

### Mistake 1: Creating a Bean With `new`

```java
@Repository class Repo {}
@Service class LabService { @Autowired Repo repo; }

new AnnotationConfigApplicationContext(Repo.class, LabService.class);
System.out.println(new LabService().repo);              // ❌ Spring knows nothing about this object
```
**Output**:
```
null
```

Injection, `@Transactional`, `@Value`: nothing works on an object that you created yourself. ✅ Let Spring inject it.

### Mistake 2: Field Injection Everywhere

```java
@Service class A1 { @Autowired private PatientDao dao; }                               // ❌ hidden, not final
@Service class A2 { private final PatientDao dao; A2(PatientDao dao) { this.dao = dao; } }   // ✅
class PatientDao {}
```

It is short to write, and that is its only advantage. See section 3.4.

### Mistake 3: Mutable State in a Singleton

```java
@Service class DashboardService {
    private String currentUser;                                    // ❌ shared by all requests
    String load(String user) { currentUser = user; pause(); return "data for " + currentUser; }
    static void pause() { try { Thread.sleep(50); } catch (InterruptedException e) {} }
}
var s = new AnnotationConfigApplicationContext(DashboardService.class).getBean(DashboardService.class);
var a = CompletableFuture.supplyAsync(() -> s.load("asha"));
Thread.sleep(10);
var r = CompletableFuture.supplyAsync(() -> s.load("ravi"));
System.out.println("asha sees: " + a.join());
```
**Output**:
```
asha sees: data for ravi
```

✅ Use a local variable or a parameter.

### Mistake 4: Calling an Annotated Method Through `this`

`this.saveInNewTransaction()` bypasses the proxy, so `@Transactional`, `@Async` and `@Cacheable` are silently ignored. ✅ Move the method to another bean (section 9.6).

### Mistake 5: Injecting a Prototype Into a Singleton Directly

You get the same object forever. ✅ Inject `ObjectProvider<T>` and call `getObject()` (section 8.2).

### Mistake 6: Using Dependencies in the Constructor With Field Injection

```java
@Repository class CodeRepo { int count() { return 5; } }
@Service class Codes { @Autowired CodeRepo repo; int n; Codes() { n = repo.count(); } }        // ❌ repo is still null
try { new AnnotationConfigApplicationContext(CodeRepo.class, Codes.class); }
catch (BeansException e) { System.out.println(e.getMostSpecificCause().getClass().getSimpleName()); }
```
**Output**:
```
NullPointerException
```

✅ Constructor injection, or `@PostConstruct`.

### Mistake 7: The Main Class in the Wrong Package

```
com.hospital.app.HospitalApplication        ← @SpringBootApplication scans com.hospital.app and below
com.hospital.patient.PatientService         ← ❌ never found
```

✅ Put the main class in the common root `com.hospital`. Listing extra packages in `scanBasePackages` works, but `@EntityScan` and `@EnableJpaRepositories` then need the same treatment.

### Mistake 8: An `@Around` Advice That Loses the Result

```java
@Service class Price { Integer get() { return 500; } }
@Aspect @Component class LogAspect {
    @Around("within(com.hospital.Price)") Object log(ProceedingJoinPoint p) throws Throwable { p.proceed(); return null; }     // ❌
}
@Configuration @EnableAspectJAutoProxy class Cfg {}
System.out.println(new AnnotationConfigApplicationContext(Cfg.class, LogAspect.class, Price.class).getBean(Price.class).get());
```
**Output**:
```
null
```

✅ `return p.proceed();`. In the same way, never catch an exception in an aspect without rethrowing it.

### Mistake 9: `getBean()` in Business Code

```java
@Service class Bad { @Autowired ApplicationContext ctx; void run() { ctx.getBean(Helper.class).help(); } }            // ❌ hidden dependency
@Service class Good { private final Helper h; Good(Helper h) { this.h = h; } void run() { h.help(); } }               // ✅
@Component class Helper { void help() {} }
```

### Mistake 10: Heavy Work in Constructors and `@PostConstruct`

Calling a remote service during startup means that the application cannot start when that service is down, and Kubernetes restarts it again and again. ✅ Start first, then load in an `ApplicationReadyEvent` listener with a timeout and a retry, and report the state through a health check.

---

## 14. Interview Questions & Answers

### Category A: IoC, DI and the Container (11 Questions)

---

**Q1 🟢: What is Inversion of Control?**

**Answer**: A principle: the framework, and not your class, controls the creation and connection of objects and calls your code when needed. In Spring the container does this. Dependency injection is the technique it uses.

---

**Q2 🟢: What is dependency injection and what are its benefits?**

**Answer**: An object receives its dependencies from outside instead of creating them. Benefits: loose coupling, because the class knows only an interface; easy unit tests with mocks; dependencies are visible in the constructor; and configuration is in one place.

---

**Q3 🟢: What is a Spring bean?**

**Answer**: An object that is created, wired and managed by the Spring container. It is described by a bean definition: class, scope, dependencies, init and destroy methods. An object created with `new` is not a bean, even if its class has `@Service`.

---

**Q4 🟡: What is the difference between `BeanFactory` and `ApplicationContext`?**

**Answer**: `BeanFactory` is the basic container and creates beans lazily. `ApplicationContext` extends it: it creates singletons at startup, detects post-processors automatically (so `@Autowired` and AOP work), and adds events, messages, resources and the `Environment`. Applications always use `ApplicationContext`.

---

**Q5 🟡: Why does Spring create singletons at startup?**

**Answer**: To fail early. A missing bean, a wrong property or a circular dependency stops the deployment, and no user sees it. The price is a longer startup. `@Lazy` changes it for one bean.

---

**Q6 🟢: What types of dependency injection does Spring support? Which do you prefer?**

**Answer**: Constructor, setter and field injection. I prefer the constructor: fields can be `final`, the object is never incomplete, tests need only `new`, and a long parameter list shows that a class does too much. Setters are for optional dependencies.

---

**Q7 🟡: Why is field injection discouraged?**

**Answer**: The dependencies are hidden, the fields cannot be `final`, the class can be created in an unusable state, and a test needs reflection or `@InjectMocks`. It also makes it too easy to add a tenth dependency.

---

**Q8 🟢: Is `@Autowired` required on a constructor?**

**Answer**: Not if the class has exactly one constructor (since Spring 4.3). With several constructors, mark the one that Spring should use.

---

**Q9 🟡: What is a circular dependency, and how do you solve it?**

**Answer**: Bean A needs B and B needs A. With constructor injection the context fails with `BeanCurrentlyInCreationException`. Since Boot 2.6, it is forbidden for field and setter injection too. The right solution is to move the shared logic to a third bean or to use an event. `@Lazy` on one side is a workaround.

---

**Q10 🔴: How can plain Spring resolve a circular dependency with setter injection?**

**Answer**: It separates creation from injection. After calling the constructor of A, it stores a factory for the **early reference** in a cache. While A's fields are being filled, B is created, asks for A and receives this early reference. Then A is finished. There are three caches: finished singletons, early references, and singleton factories. The third exists so that an early reference can already be a proxy. With constructor injection there is no object yet that could be handed out.

---

**Q11 🟡: What is the difference between Spring and Spring Boot?**

**Answer**: Spring Framework provides the container, AOP, MVC, data access and transactions, and you configure them. Spring Boot sits on top: starters bring matching library versions, auto-configuration creates the usual beans, and an embedded server lets you run a JAR. Boot does not replace Spring.

### Category B: Wiring and Configuration (15 Questions)

---

**Q12 🟢: How does `@Autowired` find the right bean?**

**Answer**: By type first. If there are several candidates, `@Qualifier` filters them, then `@Primary` decides, then the name of the field or parameter. If it is still not clear, you get `NoUniqueBeanDefinitionException`, and if there is no candidate, `NoSuchBeanDefinitionException`.

---

**Q13 🟢: What is the difference between `@Primary` and `@Qualifier`?**

**Answer**: `@Primary` marks a bean as the default choice. `@Qualifier` is written where you inject and names exactly one bean. `@Qualifier` wins over `@Primary`.

---

**Q14 🟡: What is the difference between `@Autowired`, `@Resource` and `@Inject`?**

**Answer**: `@Autowired` is from Spring and matches by type. `@Resource` is from Jakarta Annotations and matches by **name** first. `@Inject` is from Jakarta Inject and works like `@Autowired` without the `required` attribute.

---

**Q15 🟡: How do you inject an optional dependency?**

**Answer**: `Optional<T>`, `@Nullable`, `@Autowired(required = false)` on a setter, or `ObjectProvider<T>`. `ObjectProvider` is the most flexible, because it also looks the bean up lazily.

---

**Q16 🟡: What do you get when you inject a `List<PaymentStrategy>` or a `Map<String, PaymentStrategy>`?**

**Answer**: All beans of the type. The list is sorted by `@Order`; the map uses the bean names as keys. It is the simplest way to implement the Strategy pattern: a new strategy is one new class, and nothing else changes.

---

**Q17 🟢: What is the difference between `@Component`, `@Service`, `@Repository` and `@Controller`?**

**Answer**: All create beans. `@Service` only expresses the layer. `@Repository` adds the translation of persistence exceptions to `DataAccessException`. `@Controller` makes Spring MVC look for request mappings. `@RestController` is `@Controller` plus `@ResponseBody`.

---

**Q18 🟢: What is the difference between `@Component` and `@Bean`?**

**Answer**: `@Component` is on a class and is found by scanning; Spring calls the constructor. `@Bean` is on a method in a configuration class; you write the creation code yourself. Use `@Bean` for classes from libraries, or when you need several differently configured instances.

---

**Q19 🔴: What happens if one `@Bean` method calls another `@Bean` method?**

**Answer**: In a `@Configuration` class you still get the one singleton, because Spring creates a CGLIB subclass that intercepts the call. In lite mode (`proxyBeanMethods = false`, or `@Bean` in a plain `@Component`) it is a normal Java call and creates a new object. Passing the dependency as a method parameter is right in both modes.

---

**Q20 🟡: Can a `@Configuration` class be `final`?**

**Answer**: No, not in the default mode, because CGLIB has to create a subclass. Spring reports it at startup. With `proxyBeanMethods = false` it can be `final`.

---

**Q21 🟡: How does component scanning decide what to scan?**

**Answer**: `@ComponentScan` scans the given packages, or the package of the annotated class and everything below it. It registers classes with `@Component` or an annotation based on it. Filters can include or exclude classes. In Boot, the main class therefore has to be in the root package.

---

**Q22 🟡: What is the difference between `${...}` and `#{...}`?**

**Answer**: `${ward.capacity}` is a property placeholder. `#{...}` is a SpEL expression that is evaluated and can use beans and methods. They can be combined: `#{'${ward.names}'.split(',')}`.

---

**Q23 🟡: What are Spring profiles?**

**Answer**: Named groups of beans and properties that are active only in certain environments. `@Profile("dev")` on a bean, `application-dev.yml` for properties, `spring.profiles.active` to switch them on. A typing error in the profile name gives no error, so design the default safely.

---

**Q24 🔴: What is `@Conditional`, and why is it important?**

**Answer**: It registers a bean only if a `Condition` returns true. `@Profile` is built on it, and so is all of Spring Boot's auto-configuration: `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`.

---

**Q25 🟡: Does `@Order` control the order in which beans are created?**

**Answer**: No. It controls the order inside an injected list, of aspects, filters and runners. The creation order follows the dependencies; `@DependsOn` can force it when the dependency is not visible.

---

**Q26 🟡: What is the use of `@Lazy`?**

**Answer**: On a bean: it is created on first use instead of at startup. On an injection point: a proxy is injected, and the real bean is fetched on the first call, which can break a circular dependency. The disadvantage is that errors appear later.

### Category C: Lifecycle and Scopes (11 Questions)

---

**Q27 🟡: Explain the lifecycle of a Spring bean.**

**Answer**: Constructor → dependency injection → Aware callbacks → `BeanPostProcessor` before → `@PostConstruct`, `afterPropertiesSet`, init method → `BeanPostProcessor` after (AOP proxies are created) → in use → on shutdown `@PreDestroy`, `destroy`, destroy method.

---

**Q28 🟢: What is the difference between the constructor and `@PostConstruct`?**

**Answer**: In the constructor only constructor parameters are available. `@PostConstruct` runs after all injection is complete, so fields and setters are filled. It is the place for initialisation work such as loading a cache.

---

**Q29 🔴: Why does `@Transactional` not work on a `@PostConstruct` method?**

**Answer**: The method is called on the raw object, before the proxy that starts the transaction is created. Use an `ApplicationRunner` or a listener for `ApplicationReadyEvent`, or call another bean that is already proxied.

---

**Q30 🔴: What is a `BeanPostProcessor`? Where does Spring use it?**

**Answer**: A hook that sees every bean before and after initialisation and may return another object in its place. Spring uses it for `@Autowired`, for `@PostConstruct`, for `@Async`, and for creating AOP proxies.

---

**Q31 🔴: What is the difference between `BeanPostProcessor` and `BeanFactoryPostProcessor`?**

**Answer**: `BeanFactoryPostProcessor` runs once before any bean exists and changes bean **definitions**, for example to fill in `${…}`. `BeanPostProcessor` works on bean **instances**, for each bean.

---

**Q32 🟢: Which bean scopes do you know?**

**Answer**: `singleton` (default), `prototype`, and in web applications `request`, `session`, `application` and `websocket`.

---

**Q33 🟡: What is the difference between a Spring singleton and the Singleton pattern?**

**Answer**: The pattern guarantees one instance per class loader through a private constructor. Spring's singleton means one instance per **bean definition** and container. Two `@Bean` methods can create two singletons of the same class, and `new` still works.

---

**Q34 🟡: Are singleton beans thread-safe?**

**Answer**: Not automatically. All request threads share the instance. They are safe as long as they have no mutable fields, which is the normal case for controllers, services and repositories. For shared state use concurrent classes or, better, the database or a cache.

---

**Q35 🔴: You inject a prototype bean into a singleton. What happens, and how do you get a new instance each time?**

**Answer**: Injection happens once, so the singleton keeps one instance forever. Inject `ObjectProvider<T>` and call `getObject()`, or use a `@Lookup` method. A scoped proxy gives a new object for each method call, which is normally only right for request or session scope.

---

**Q36 🔴: How can a request-scoped bean be injected into a singleton controller?**

**Answer**: Spring injects a **proxy**. `@RequestScope` sets `proxyMode = TARGET_CLASS`. At each call the proxy finds the real object that belongs to the current request, which Spring keeps in a `ThreadLocal`. In another thread, for example in `@Async`, there is no current request and the call fails.

---

**Q37 🟡: Is `@PreDestroy` always called?**

**Answer**: Only for a normal shutdown of the context, and not for prototype beans. `kill -9`, a crash or a power failure skips it. So never rely on it for something that must happen, such as saving data.

### Category D: AOP (12 Questions)

---

**Q38 🟢: What is AOP? Where have you used it?**

**Answer**: Aspect-Oriented Programming separates cross-cutting concerns such as logging, security and transactions from business code. Everybody who uses `@Transactional` uses it. Typical own aspects are audit logging and measuring slow methods.

---

**Q39 🟡: Explain aspect, advice, pointcut and join point.**

**Answer**: A join point is a place where code can be added; in Spring that is always a method execution. A pointcut selects some of them. An advice is the code that runs there. An aspect is the class that contains pointcuts and advice.

---

**Q40 🟡: What are the types of advice?**

**Answer**: `@Before`, `@AfterReturning`, `@AfterThrowing`, `@After` (always, like `finally`) and `@Around`, which surrounds the call and must call `proceed()` and return the result.

---

**Q41 🟡: What is the difference between a JDK dynamic proxy and a CGLIB proxy?**

**Answer**: The JDK proxy implements the interfaces of the bean, so you can inject it only by interface. CGLIB creates a subclass, so it needs no interface but cannot override `final` or `private` methods. Spring Boot uses CGLIB by default.

---

**Q42 🔴: Why does `@Transactional` not work when I call the method from the same class?**

**Answer**: Spring AOP works with proxies. A call from outside goes through the proxy, which starts the transaction. A call through `this` goes directly to the target. Move the method to another bean, annotate the outer method, or inject a `@Lazy` self reference.

---

**Q43 🟡: What is the difference between Spring AOP and AspectJ?**

**Answer**: Spring AOP uses runtime proxies and supports only method executions on Spring beans. AspectJ changes the bytecode, so it also covers constructors, fields, static methods, self-invocation and ordinary objects, but it needs a special compiler or agent. Spring borrows AspectJ's annotations.

---

**Q44 🔴: What does `execution(* com.hospital.service..*.find*(Long, ..))` match?**

**Answer**: Methods with any return type, in any class of the package `com.hospital.service` or a sub-package, whose name starts with `find`, whose first parameter is `Long`, followed by any number of parameters.

---

**Q45 🔴: Two aspects apply to one method. How do you control the order, and why does it matter?**

**Answer**: With `@Order` on the aspect classes. The lowest number is outermost: its "before" part runs first and its "after" part last. For example, a retry aspect must be outside the transaction, so that every attempt has a new transaction.

---

**Q46 🟡: How do Spring events work? Are they asynchronous?**

**Answer**: `ApplicationEventPublisher.publishEvent(obj)` calls all matching `@EventListener` methods. By default this is synchronous, in the same thread and transaction. `@Async` makes a listener asynchronous, and `@TransactionalEventListener` delays it until after the commit. They work only inside one application.

---

**Q47 🟡: What is a composed annotation? Give an example.**

**Answer**: An annotation that carries other Spring annotations, so that one word stands for several. `@RestController` contains `@Controller` and `@ResponseBody`; `@SpringBootApplication` contains three annotations. You can write your own, for example `@UseCase` with `@Service` and `@Transactional`.

---

**Q48 🔴: How does Spring's test support avoid starting the context for each test class?**

**Answer**: It caches the context under a key made of the configuration classes, profiles, properties and mocked beans. Test classes with the same key share it. Each different combination of profiles or mock beans starts another context, so slow test suites often have too many combinations.

---

**Q49 🟡: Which design patterns does Spring use?**

**Answer**: Singleton and Prototype (scopes), Factory (`BeanFactory`), Proxy (AOP), Template Method (`JdbcTemplate`, `RestTemplate`), Observer (events), Strategy (`PlatformTransactionManager`, `Resource`), Front Controller (`DispatcherServlet`), Adapter (`HandlerAdapter`), Decorator (request wrappers such as `ContentCachingRequestWrapper`).

### Category E: Predict the Output (10 Questions)

---

**Q50 🟡: Predict the output — creation order:**
```java
@Component class A { A(B b) { System.out.print("A "); } }
@Component class B { B() { System.out.print("B "); } }
@Component class C { @Autowired A a; C() { System.out.print("C "); } @PostConstruct void i() { System.out.print("c! "); } }
new AnnotationConfigApplicationContext(C.class, A.class, B.class);
```
**Answer**:
```
C B A c! 
```

C is registered first and its constructor needs nothing. Then its field needs A, whose constructor needs B. Only after the injection is complete does `@PostConstruct` run.

---

**Q51 🟡: Predict the output — how many objects?**
```java
@Component @Scope("prototype") class Slip { Slip() { System.out.print("new "); } }
@Component class X { @Autowired Slip s; }
@Component class Y { @Autowired Slip s; }
var ctx = new AnnotationConfigApplicationContext(Slip.class, X.class, Y.class);
ctx.getBean(X.class); ctx.getBean(X.class);
System.out.print(ctx.getBean(X.class).s == ctx.getBean(Y.class).s);
```
**Answer**:
```
new new false
```

One per injection point. A prototype is **not** created at startup for itself, and `getBean(X)` returns the finished singleton.

---

**Q52 🔴: Predict the output — the parameter name:**
```java
interface Scanner1 { }
@Component class MriScanner implements Scanner1 {}
@Component class CtScanner implements Scanner1 {}
@Component class Room { Room(Scanner1 ctScanner) { System.out.println(ctScanner.getClass().getSimpleName()); } }
new AnnotationConfigApplicationContext(MriScanner.class, CtScanner.class, Room.class);
```
**Answer**:
```
CtScanner
```

There are two candidates and no `@Primary`, so the parameter name `ctScanner` decides. This needs the compiler flag `-parameters`, which the Spring Boot build plugins set. Renaming a parameter could break the application, so an explicit `@Qualifier` is better.

---

**Q53 🔴: Predict the output — the config class:**
```java
class Conn { static int n; Conn() { n++; } }
@Component class Setup {
    @Bean Conn conn() { return new Conn(); }
    @Bean List<Conn> pair() { return List.of(conn(), conn()); }
}
new AnnotationConfigApplicationContext(Setup.class);
System.out.println(Conn.n);
```
**Answer**:
```
3
```

`@Component` and not `@Configuration`: this is lite mode, so each call of `conn()` is a normal Java call. One object is the bean and two are in the list. With `@Configuration` the answer would be 1.

---

**Q54 🟡: Predict the output — a lazy bean:**
```java
@Component @Lazy class Heavy { Heavy() { System.out.print("heavy "); } }
@Component class User1 { User1(Heavy h) { System.out.print("user "); } }
new AnnotationConfigApplicationContext(Heavy.class, User1.class);
System.out.print("ready");
```
**Answer**:
```
heavy user ready
```

`@Lazy` on the bean does not help if an eager bean needs it in its constructor. To delay it, put `@Lazy` on the **parameter** as well.

---

**Q55 🔴: Predict the output — advice and self-invocation:**
```java
@Service class Doc { public void a() { System.out.print("a "); b(); } public void b() { System.out.print("b "); } }
@Aspect @Component class Star { @Before("execution(* com.hospital.Doc.*(..))") void s() { System.out.print("* "); } }
@Configuration @EnableAspectJAutoProxy class Cfg {}
var d = new AnnotationConfigApplicationContext(Cfg.class, Star.class, Doc.class).getBean(Doc.class);
d.a(); System.out.print("| "); d.b();
```
**Answer**:
```
* a b | * b 
```

The inner call to `b()` does not pass through the proxy, so there is only one star before the bar.

---

**Q56 🔴: Predict the output — an exception with `@Around` and `@AfterReturning`:**
```java
@Service class Ward1 { int beds() { throw new IllegalStateException("db down"); } }
@Aspect @Component class Safe {
    @Around("within(com.hospital.Ward1)") Object w(ProceedingJoinPoint p) { try { return p.proceed(); } catch (Throwable t) { System.out.print("caught "); return -1; } }
    @AfterReturning(pointcut = "within(com.hospital.Ward1)", returning = "r") void ok(Object r) { System.out.print("ok " + r + " "); }
}
@Configuration @EnableAspectJAutoProxy class Cfg {}
System.out.print(new AnnotationConfigApplicationContext(Cfg.class, Safe.class, Ward1.class).getBean(Ward1.class).beds());
```
**Answer**:
```
caught -1
```

`@AfterReturning` is **inside** `@Around`. At that level the method failed, so it does not run. Only the outer advice turns the failure into `-1`. An aspect that swallows exceptions like this hides a broken database behind a strange number.

---

**Q57 🟡: Predict the output — events:**
```java
@Component class L { @EventListener void on(String s) { System.out.print("[" + s + "] "); if (s.equals("b")) throw new IllegalStateException("boom"); } }
var ctx = new AnnotationConfigApplicationContext(L.class);
for (String s : List.of("a", "b", "c")) {
    try { ctx.publishEvent(s); System.out.print("sent "); } catch (IllegalStateException e) { System.out.print(e.getMessage() + " "); }
}
```
**Answer**:
```
[a] sent [b] boom [c] sent 
```

Events are synchronous, so the exception of the listener reaches the publisher.

---

**Q58 🔴: Predict the output — destroy callbacks:**
```java
@Component class S1 { @PreDestroy void d() { System.out.print("S1 "); } }
@Component class S2 { S2(S1 s) {} @PreDestroy void d() { System.out.print("S2 "); } }
@Component @Scope("prototype") class P1 { @PreDestroy void d() { System.out.print("P1 "); } }
var ctx = new AnnotationConfigApplicationContext(S1.class, S2.class, P1.class);
ctx.getBean(P1.class);
ctx.close();
```
**Answer**:
```
S2 S1 
```

Destruction runs in the reverse order: S2 depends on S1, so S2 goes first while S1 still works. The prototype gets no callback.

---

**Q59 🟡: Predict the output — `@Value` in the constructor:**
```java
@Component class Cfg1 {
    @Value("#{40 + 2}") int size;
    Cfg1() { System.out.print(size + " "); }
    @PostConstruct void show() { System.out.print(size); }
}
new AnnotationConfigApplicationContext(Cfg1.class);
```
**Answer**:
```
0 42
```

Fields are filled after the constructor. In the constructor, the field still has its default value.

---

> [!TIP]
> **Day 13 Completion Checklist** ✅
> - [ ] Can explain IoC and DI in two sentences, with an example from a project
> - [ ] Know the differences between `BeanFactory` and `ApplicationContext`
> - [ ] Can defend constructor injection with four reasons
> - [ ] Know how Spring chooses between several beans, step by step
> - [ ] Can build a Strategy with an injected `List` or `Map`
> - [ ] Can explain a circular dependency and three ways out
> - [ ] Know what each stereotype annotation adds
> - [ ] Know `@Component` vs `@Bean`, and full mode vs lite mode
> - [ ] Can use `@Value`, defaults, SpEL and profiles
> - [ ] Can recite the bean lifecycle in 60 seconds
> - [ ] Know what a `BeanPostProcessor` does and that proxies are created there
> - [ ] Know all scopes, and the prototype-in-singleton problem with its solution
> - [ ] Can explain why singletons are not automatically thread-safe
> - [ ] Know the five advice types and their order
> - [ ] Can read a pointcut expression
> - [ ] Can write an aspect for a custom annotation
> - [ ] Can explain JDK vs CGLIB proxies and the self-invocation problem
> - [ ] Can read a Spring startup error from the bottom
> - [ ] Can predict the output for every question in Category E

---

**Tomorrow (Day 14)**: Spring Boot & Spring MVC — auto-configuration, starters, profiles and Actuator, the `DispatcherServlet` request flow, controllers, validation, exception handling, and filters vs interceptors 🚀
