# 📘 Day 21 — Design Patterns: All 23 of the "Gang of Four"

**Duration**: ~5 hours
**Goal**: Explain every pattern in two sentences, write the ten important ones from memory, name where Java and Spring use them, and say honestly when a pattern is too much.

---

## 📑 Table of Contents

1. [What Patterns Are](#1-what-patterns-are)
   - 1.1 The Idea · 1.2 All 23 at a Glance · 1.3 Which Ones Are Asked · 1.4 Reading a Class Diagram
2. [Creational Patterns (5)](#2-creational-patterns-5)
   - 2.1 Singleton · 2.2 Factory Method · 2.3 Abstract Factory · 2.4 Builder · 2.5 Prototype · 2.6 Not in the Book: Object Pool
3. [Structural Patterns (7)](#3-structural-patterns-7)
   - 3.1 Adapter · 3.2 Bridge · 3.3 Composite · 3.4 Decorator · 3.5 Facade · 3.6 Flyweight · 3.7 Proxy
4. [Behavioral Patterns (11)](#4-behavioral-patterns-11)
   - 4.1 Strategy · 4.2 Observer · 4.3 Template Method · 4.4 Chain of Responsibility · 4.5 Command · 4.6 State
   - 4.7 Iterator · 4.8 Mediator · 4.9 Memento · 4.10 Visitor · 4.11 Interpreter
5. [Patterns That Look Alike](#5-patterns-that-look-alike)
6. [Patterns in Java and Spring](#6-patterns-in-java-and-spring)
   - 6.1 Where They Hide · 6.2 Beyond the 23: MVC, Repository, DTO, Dependency Injection · 6.3 Drawings for the Whiteboard
7. [Workshop: From `if`/`else` to Patterns](#7-workshop-from-ifelse-to-patterns)
8. [Practice — Solved](#8-practice--solved)
9. [Common Mistakes & Anti-Patterns (10)](#9-common-mistakes--anti-patterns)
10. [Interview Questions & Answers (55+)](#10-interview-questions--answers)

> [!NOTE]
> Every output in this file comes from running the code on Java 21. The examples are small on purpose. In a real project, the classes would be Spring beans, and section 6 shows how.

---

## 1. What Patterns Are

### 1.1 The Idea

A design pattern is a **proven solution for a problem that returns again and again**. It is not a library and not finished code, but a plan with a name.

Compare it with cooking: "make a roux" is one word for a technique that every cook knows. Nobody has to explain it, and everybody can adapt it. In the same way, "let us use a strategy here" replaces a ten-minute explanation.

The 23 classics come from the book *Design Patterns* (1994) by four authors, the "Gang of Four" (GoF). Two of their principles are behind nearly all patterns:

1. **Program to an interface, not to an implementation.**
2. **Prefer composition over inheritance.** An object that *has* a behaviour can change it. An object that *inherits* it cannot.

### 1.2 All 23 at a Glance

| Group | Question | Patterns |
|---|---|---|
| **Creational** (5) | How are objects created? | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| **Structural** (7) | How are objects put together? | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** (11) | How do objects work together? | Strategy, Observer, Template Method, Chain of Responsibility, Command, State, Iterator, Mediator, Memento, Visitor, Interpreter |

| Pattern | In one sentence |
|---|---|
| Singleton | Only one object of this class exists |
| Factory Method | A method decides which class is created |
| Abstract Factory | Creates a whole family of objects that fit together |
| Builder | Builds a complicated object step by step |
| Prototype | Creates a new object by copying |
| Adapter | Makes an unsuitable interface suitable |
| Bridge | Two dimensions can change independently |
| Composite | A tree in which a part and the whole look the same |
| Decorator | Wraps an object and adds something |
| Facade | One simple entrance to a complicated system |
| Flyweight | Many objects share their common data |
| Proxy | A representative controls the access |
| Strategy | The algorithm can be exchanged |
| Observer | Tell everybody who is interested |
| Template Method | The frame is fixed, single steps are open |
| Chain of Responsibility | The request goes from handler to handler |
| Command | A request becomes an object |
| State | The behaviour depends on the state |
| Iterator | Go through a collection without knowing its structure |
| Mediator | Everybody talks to the centre and not to each other |
| Memento | Save a state and restore it |
| Visitor | A new operation without changing the classes |
| Interpreter | A small language with its own evaluation |

### 1.3 Which Ones Are Asked

| Priority | Patterns | You should |
|---|---|---|
| **Very often** | Singleton, Factory, Builder, Strategy, Observer | Write them without help |
| **Often** | Proxy, Decorator, Adapter, Template Method, Facade | Explain with an example from Spring or the JDK |
| Sometimes | Chain of Responsibility, Command, State, Prototype, Abstract Factory, Composite, Iterator | Explain in two sentences |
| Seldom | Bridge, Flyweight, Mediator, Memento, Visitor, Interpreter | Recognise the name and one example |

A good answer has four parts: **the problem, the idea, an example, and where I have seen it**.

### 1.4 Reading a Class Diagram

Patterns are drawn as class diagrams. Six connections are enough:

| Drawing | Name | Meaning | In Java |
|---|---|---|---|
| `A ──▷ B` | Inheritance | A **is a** B | `class A extends B` |
| `A ┄┄▷ B` | Realization | A fulfils the interface B | `class A implements B` |
| `A ──► B` | Association | A knows B | A field |
| `A ◇── B` | Aggregation | A has B, but B can live alone | Ward and doctor |
| `A ◆── B` | Composition | B belongs to A and ends with it | Order and order lines |
| `A ┄┄► B` | Dependency | A uses B for a short time | A parameter |

Visibility: `+` public, `#` protected, `-` private. *Italic* names are abstract.

The question "is-a or has-a?" decides between inheritance and composition. "A doctor **is an** employee" fits. "A stack **is a** vector" does not, but the JDK was written in this way (Day 19). Since then, `Stack` has had methods that a stack should not have.

---

## 2. Creational Patterns (5)

### 2.1 Singleton

**Problem**: exactly one object should exist, with one known access point. Examples: configuration, cache, connection pool.

**Every variant needs**: a private constructor, a static field, a static method.

**1. Eager**: created when the class is loaded.

```java
class EagerConfig {
    private static final EagerConfig INSTANCE = new EagerConfig();
    private EagerConfig() { System.out.println("EagerConfig created"); }
    static EagerConfig getInstance() { return INSTANCE; }
}
System.out.println("before the first use");
System.out.println(EagerConfig.getInstance() == EagerConfig.getInstance());
```
**Output**:
```
before the first use
EagerConfig created
true
```

Simple and thread-safe, because the JVM initialises a class only once. "Eager" sounds worse than it is: the class is loaded at its first use, as the output shows.

**2. Lazy without protection**: ❌ broken with several threads.

```java
class LazyConfig {
    private static LazyConfig instance;
    // makes the error visible
    private LazyConfig() { try { Thread.sleep(20); } catch (InterruptedException e) { } }
    static LazyConfig getInstance() {
        if (instance == null) instance = new LazyConfig();  // two threads can both see null
        return instance;
    }
}
Set<LazyConfig> found = ConcurrentHashMap.newKeySet();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 8; i++) pool.submit(() -> found.add(LazyConfig.getInstance()));
}
System.out.println("more than one object: " + (found.size() > 1));
```
**Output**:
```
more than one object: true
```

**3. Synchronized method**: correct, but every call needs the lock, even years after the creation.

```java
class SyncConfig {
    private static SyncConfig instance;
    private SyncConfig() { }
    static synchronized SyncConfig getInstance() {
        if (instance == null) instance = new SyncConfig();
        return instance;
    }
}
```

**4. Double-checked locking**: the lock is only needed for the first creation.

```java
class DclConfig {
    private static volatile DclConfig instance;             // volatile is necessary!
    private DclConfig() { }
    static DclConfig getInstance() {
        if (instance == null) {                             // first check, without a lock: fast
            synchronized (DclConfig.class) {
                if (instance == null)                       // second check: another thread may have been faster
                    instance = new DclConfig();
            }
        }
        return instance;
    }
}
Set<DclConfig> found = ConcurrentHashMap.newKeySet();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 1_000; i++) pool.submit(() -> found.add(DclConfig.getInstance()));
}
System.out.println(found.size() + " object");
```
**Output**:
```
1 object
```

**Why `volatile`?** `new DclConfig()` consists of three steps: reserve memory, run the constructor, store the reference. Without `volatile`, the last two may be swapped. Then another thread sees a reference to an object that is **not finished** (Day 6).

**5. Bill Pugh (holder class)**: lazy, thread-safe, and without a lock.

```java
class HolderConfig {
    private HolderConfig() { System.out.println("created only now"); }
    private static class Holder { static final HolderConfig INSTANCE = new HolderConfig(); }
    static HolderConfig getInstance() { return Holder.INSTANCE; }           // loads Holder at the first call
    static void other() { System.out.println("another static method"); }
}
HolderConfig.other();
HolderConfig.getInstance();
```
**Output**:
```
another static method
created only now
```

**6. Enum**: the shortest and the safest.

```java
enum AppConfig {
    INSTANCE;
    private final Map<String, String> values = new ConcurrentHashMap<>();
    void set(String k, String v) { values.put(k, v); }
    String get(String k) { return values.get(k); }
}
AppConfig.INSTANCE.set("ward.max", "20");
System.out.println(AppConfig.INSTANCE.get("ward.max"));
```
**Output**:
```
20
```

| Variant | Lazy | Thread-safe | Safe against reflection | Remark |
|---|---|---|---|---|
| Eager | At class loading | ✅ | ❌ | Good if the object is always needed |
| Lazy, unprotected | ✅ | ❌ | ❌ | Never |
| Synchronized | ✅ | ✅ | ❌ | Slower |
| Double-checked | ✅ | ✅ with `volatile` | ❌ | Asked very often |
| **Holder** | ✅ | ✅ | ❌ | The best class solution |
| **Enum** | At class loading | ✅ | ✅ | Recommended by *Effective Java*; cannot extend a class |

**How to break a singleton**, and how to defend it:

```java
class Config implements Serializable, Cloneable {
    private static final Config INSTANCE = new Config();
    private Config() { }
    static Config getInstance() { return INSTANCE; }
    @Override public Object clone() throws CloneNotSupportedException { return super.clone(); }
}
class SafeConfig implements Serializable, Cloneable {
    private static final SafeConfig INSTANCE = new SafeConfig();
    // against reflection
    private SafeConfig() { if (INSTANCE != null) throw new IllegalStateException("use getInstance()"); }
    static SafeConfig getInstance() { return INSTANCE; }
    @Serial private Object readResolve() { return INSTANCE; }  // against serialization
    @Override public Object clone() { return this; }  // against cloning
}
enum E { INSTANCE }

static Object viaReflection(Class<?> type) {
    try {
        var c = type.getDeclaredConstructors()[0];
        c.setAccessible(true);
        return c.newInstance(new Object[c.getParameterCount()]);
    }
    catch (InvocationTargetException e) { return "refused: " + e.getCause().getMessage(); }
    catch (Exception e) { return "refused: " + e.getMessage(); }
}
static Object viaSerialization(Object o) throws Exception {
    var bytes = new ByteArrayOutputStream();
    new ObjectOutputStream(bytes).writeObject(o);
    return new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray())).readObject();
}
Config c = Config.getInstance();
System.out.println("Config:     same after reflection " + (viaReflection(Config.class) == c)
        + ", serialization " + (viaSerialization(c) == c) + ", clone " + (c.clone() == c));
SafeConfig s = SafeConfig.getInstance();
System.out.println("SafeConfig: reflection " + viaReflection(SafeConfig.class) + ", serialization "
        + (viaSerialization(s) == s) + ", clone " + (s.clone() == s));
System.out.println("enum:       reflection " + viaReflection(E.class) + ", serialization "
        + (viaSerialization(E.INSTANCE) == E.INSTANCE));
```
**Output**:
```
Config:     same after reflection false, serialization false, clone false
SafeConfig: reflection refused: use getInstance(), serialization true, clone true
enum:       reflection refused: Cannot reflectively create enum objects, serialization true
```

**The disadvantages** belong to a good answer: a singleton is a hidden global variable. Classes that call `X.getInstance()` are difficult to test, because you cannot give them a replacement. And "one" means **one per class loader** (per JVM). Three instances of your service have three singletons.

```java
interface Clock { int hour(); }
class SystemClock implements Clock {
    static final SystemClock INSTANCE = new SystemClock();
    static SystemClock getInstance() { return INSTANCE; }
    public int hour() { return LocalTime.now().getHour(); }
}

// which result will the test see?
class HardToTest {
    String greet() { return SystemClock.getInstance().hour() < 12 ? "Good morning" : "Good day"; }
}
class EasyToTest {
    private final Clock clock;
    EasyToTest(Clock clock) { this.clock = clock; }         // the dependency is visible
    String greet() { return clock.hour() < 12 ? "Good morning" : "Good day"; }
}
System.out.println(new EasyToTest(() -> 9).greet() + ", " + new EasyToTest(() -> 15).greet());
```
**Output**:
```
Good morning, Good day
```

The second class does not care whether the clock is a singleton. **That there is only one object is the decision of the application, not of the class.**

**In Spring**, you do not write singletons yourself. A bean has the scope `singleton`: one object **per application context**. The class is completely normal, with a public constructor, and can be tested with a mock (Day 13).

### 2.2 Factory Method

**Problem**: the calling code should not know which class it gets.

People use the word "factory" for two different things. First the **simple factory**, which is not one of the 23 but is meant most often:

```java
interface Document { String title(); }
record AdmissionForm() implements Document { public String title() { return "Admission form"; } }
record ConsentForm() implements Document { public String title() { return "Consent form"; } }
record DischargeSummary() implements Document { public String title() { return "Discharge summary"; } }

class DocumentFactory {
    static Document create(String type) {
        return switch (type) {
            case "ADMISSION" -> new AdmissionForm();
            case "CONSENT"   -> new ConsentForm();
            case "DISCHARGE" -> new DischargeSummary();
            default -> throw new IllegalArgumentException("unknown document type: " + type);
        };
    }
}
for (String type : List.of("CONSENT", "DISCHARGE", "XRAY"))
    try { System.out.println(DocumentFactory.create(type).title()); }
    catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
Consent form
Discharge summary
unknown document type: XRAY
```

The knowledge about the classes is now in **one** place. But each new type changes the `switch`. With a map of constructors, a new type can be registered from outside:

```java
interface Document { String title(); }
class Registry {
    private final Map<String, Supplier<Document>> creators = new TreeMap<>();
    Registry register(String type, Supplier<Document> creator) { creators.put(type, creator); return this; }
    Document create(String type) {
        var creator = creators.get(type);
        if (creator == null)
            throw new IllegalArgumentException("unknown " + type + ", known: " + creators.keySet());
        return creator.get();
    }
}
var registry = new Registry().register("CONSENT", () -> () -> "Consent form")
        .register("LAB", () -> () -> "Laboratory report");
System.out.println(registry.create("LAB").title());
try { registry.create("XRAY"); } catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
Laboratory report
unknown XRAY, known: [CONSENT, LAB]
```

The real **Factory Method** of the book works with inheritance: a superclass knows **when** an object is needed, a subclass decides **which** one.

```
 Exporter                                   Report
  + export()        ── uses ──►              ▲      ▲
  # createReport()  ← factory method    PdfReport  CsvReport
      ▲        ▲
 PdfExporter  CsvExporter
```

```java
interface Report { String render(List<String> rows); }

abstract class Exporter {
    protected abstract Report createReport();               // the factory method
    final String export(List<String> rows) {                // the superclass works with any report
        if (rows.isEmpty()) return "nothing to export";
        return createReport().render(rows);
    }
}
class CsvExporter extends Exporter { protected Report createReport() { return rows -> String.join(";", rows); } }
class HtmlExporter extends Exporter {
    protected Report createReport() {
        return rows -> rows.stream().map(r -> "<li>" + r + "</li>")
                .collect(Collectors.joining("", "<ul>", "</ul>"));
    }
}
for (Exporter e : List.of(new CsvExporter(), new HtmlExporter()))
    System.out.println(e.export(List.of("Asha", "Ravi")));
```
**Output**:
```
Asha;Ravi
<ul><li>Asha</li><li>Ravi</li></ul>
```

**In the JDK**: `Collection.iterator()` is the best example of a factory method. Each collection returns its own iterator class. `Calendar.getInstance()`, `NumberFormat.getInstance()` and `List.of()` are static factories. **In Spring**: `BeanFactory`, `FactoryBean` and `@Bean` methods.

**Static factory methods** instead of constructors also have advantages of their own: they have a name (`Optional.empty()`), they may return an existing object (`Integer.valueOf`), and they may return a subclass (`List.of`).

### 2.3 Abstract Factory

**Problem**: you need several objects that **belong together**, and they must not be mixed.

**Example**: hospitals in different countries need an insurance check, a document format and a tax calculation that fit each other.

```java
interface InsuranceCheck { String check(String patient); }
interface BillFormat { String format(double amount); }

interface CountryFactory {                                  // one method per product
    InsuranceCheck insurance();
    BillFormat bill();
}
class IndiaFactory implements CountryFactory {
    public InsuranceCheck insurance() { return p -> p + ": TPA approval requested"; }
    public BillFormat bill() { return a -> String.format("₹%.2f incl. GST", a); }
}
class GermanyFactory implements CountryFactory {
    public InsuranceCheck insurance() { return p -> p + ": health card read"; }
    public BillFormat bill() { return a -> String.format("%.2f €", a); }
}
class Checkout {
    private final InsuranceCheck insurance; private final BillFormat bill;
    Checkout(CountryFactory f) { insurance = f.insurance(); bill = f.bill(); }  // everything fits together
    void run(String patient, double amount) {
        System.out.println(insurance.check(patient) + " | " + bill.format(amount));
    }
}
new Checkout(new IndiaFactory()).run("Asha", 1500);
new Checkout(new GermanyFactory()).run("Jonas", 80);
```
**Output**:
```
Asha: TPA approval requested | ₹1500.00 incl. GST
Jonas: health card read | 80.00 €
```

| | Factory Method | Abstract Factory |
|---|---|---|
| Creates | One product | A family of products |
| Means | One method, often with inheritance | An object with several factory methods |
| Easy to add | A new product type | A new family |
| Difficult to add | – | A new product (all factories change) |

The classic textbook example is `GUIFactory` with `WindowsFactory` and `MacFactory`: buttons and windows of one operating system. **In the JDK**: `DocumentBuilderFactory`. **In Spring**, you often replace it with profiles: `@Profile("india")` on a configuration class with several `@Bean` methods.

### 2.4 Builder

**Problem**: many parameters, some of them optional. The constructor becomes unreadable:

```java
new Patient("Asha", null, 34, true, false, null, "ICU");     // what is true? what is null?
```

(Exactly this mistake, two `boolean`s in the wrong order, is not found by any compiler.)

```java
class Patient {
    private final String name;
    private final int age;
    private final String ward;
    private final List<String> allergies;

    private Patient(Builder b) {                            // only the builder can create a patient
        name = b.name; age = b.age; ward = b.ward; allergies = List.copyOf(b.allergies);
    }
    static Builder builder(String name) { return new Builder(name); }              // required values here

    static class Builder {
        private final String name;
        private int age;
        private String ward = "OPD";
        private final List<String> allergies = new ArrayList<>();
        private Builder(String name) { this.name = Objects.requireNonNull(name, "name"); }
        Builder age(int age) { this.age = age; return this; }  // "return this" allows the chain
        Builder ward(String ward) { this.ward = ward; return this; }
        Builder allergy(String a) { allergies.add(a); return this; }
        Patient build() {
            // check once, at the end
            if (age < 0 || age > 150) throw new IllegalStateException("age " + age + " is not possible");
            return new Patient(this);
        }
    }
    @Override public String toString() { return name + ", " + age + ", " + ward + ", " + allergies; }
}
System.out.println(Patient.builder("Asha").age(34).allergy("penicillin").allergy("latex").build());
System.out.println(Patient.builder("Ravi").age(51).ward("ICU").build());
try {
    Patient.builder("X").age(200).build();
} catch (IllegalStateException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
Asha, 34, OPD, [penicillin, latex]
Ravi, 51, ICU, []
age 200 is not possible
```

**Advantages**: readable, optional values, the finished object is **immutable**, and it is checked before it exists.

**Required values that the compiler checks**: with a *step builder*, each method returns the next interface. So you cannot forget a value or change the order:

```java
interface NeedsPatient { NeedsWard patient(String name); }
interface NeedsWard { Ready ward(String ward); }
interface Ready { Ready note(String n); String build(); }

class Admission implements NeedsPatient, NeedsWard, Ready {
    private String name, ward; private final List<String> notes = new ArrayList<>();
    static NeedsPatient start() { return new Admission(); }
    public NeedsWard patient(String n) { name = n; return this; }
    public Ready ward(String w) { ward = w; return this; }
    public Ready note(String n) { notes.add(n); return this; }
    public String build() { return name + " → " + ward + " " + notes; }
}
System.out.println(Admission.start().patient("Asha").ward("ICU").note("fasting").build());
// Admission.start().ward("ICU")   does not compile: the patient is missing
```
**Output**:
```
Asha → ICU [fasting]
```

`HttpSecurity` and the request builders of `RestClient` use this idea: after each step, your IDE only offers what makes sense.

**With Lombok**, `@Builder` generates all this code. Three traps: default values need `@Builder.Default`, without it the field is `null` or 0. Required values are not checked unless you add `@NonNull`. And with `@Builder` alone, JPA has no constructor without parameters, so an entity also needs `@NoArgsConstructor` and `@AllArgsConstructor`.

**In the JDK and Spring**: `StringBuilder`, `Stream.Builder`, `HttpRequest.newBuilder()`, `UriComponentsBuilder`, `RestClient.builder()`, `MockMvcRequestBuilders`.

**When not?** With two or three required values, a constructor or a `record` is better.

### 2.5 Prototype

**Problem**: creating an object is expensive or complicated, but a similar one already exists. So copy it.

```java
class Template implements Cloneable {
    String title; List<String> sections = new ArrayList<>();
    Template(String title, String... s) { this.title = title; sections.addAll(List.of(s)); }
    Template shallow() {
        try {
            return (Template) super.clone();
        } catch (CloneNotSupportedException e) { throw new AssertionError(e); }
    }
    // copy constructor: deep
    Template(Template other) { title = other.title; sections = new ArrayList<>(other.sections); }
    @Override public String toString() { return title + sections; }
}
var original = new Template("Discharge", "diagnosis", "medication");
var shallow = original.shallow();
var deep = new Template(original);
shallow.title = "Shallow"; deep.title = "Deep";
shallow.sections.add("ADDED IN SHALLOW");
deep.sections.add("added in deep");
System.out.println(original + "\n" + shallow + "\n" + deep);
```
**Output**:
```
Discharge[diagnosis, medication, ADDED IN SHALLOW]
Shallow[diagnosis, medication, ADDED IN SHALLOW]
Deep[diagnosis, medication, added in deep]
```

| | Shallow copy | Deep copy |
|---|---|---|
| Copies | The fields; references point to the **same** objects | The contained objects as well |
| Danger | A change is visible in the original (see above) | More work, cycles |

A **prototype registry** keeps finished templates and gives out copies:

```java
record Section(String name) {}                              // immutable: it does not have to be copied
class Doc {
    String title;
    final List<Section> sections;
    Doc(String t, List<Section> s) { title = t; sections = new ArrayList<>(s); }
    Doc copy() { return new Doc(title, sections); }
}
class Templates {
    private final Map<String, Doc> prototypes = Map
            .of("CONSENT", new Doc("Consent", List.of(new Section("risks"), new Section("signature"))));
    Doc get(String key) { return prototypes.get(key).copy(); }                 // never the original
}
var t = new Templates();
Doc mine = t.get("CONSENT"); mine.title = "Consent of Asha"; mine.sections.add(new Section("allergy"));
System.out.println(mine.title + " " + mine.sections.size() + " | " + t.get("CONSENT").title + " "
        + t.get("CONSENT").sections.size());
```
**Output**:
```
Consent of Asha 3 | Consent 2
```

`Cloneable` is considered a failed design (Day 3): the interface has no method, and the constructor is not called. Use a **copy constructor** or a `copy()` method. **In Spring**, the scope `prototype` has the same name, but it means: a **new** object for each request, not a copy.

### 2.6 Not in the Book: Object Pool

**Problem**: some objects are expensive to create, such as database connections (network, login, memory on the server). So create a few, lend them, and take them back.

```java
class Pool<T> {
    private final BlockingQueue<T> free;
    Pool(int size, Supplier<T> create) {
        free = new ArrayBlockingQueue<>(size);
        for (int i = 0; i < size; i++) free.add(create.get());
    }
    <R> R use(int maxWaitMs, Function<T, R> work) throws InterruptedException {
        T t = free.poll(maxWaitMs, TimeUnit.MILLISECONDS);
        if (t == null) throw new IllegalStateException("no connection available after " + maxWaitMs + " ms");
        try { return work.apply(t); }
        finally { free.add(t); }                            // give it back, also after an exception
    }
    int free() { return free.size(); }
}
static String slow(String connection) {
    try { Thread.sleep(300); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    return connection;
}
var ids = new int[1];
var pool = new Pool<String>(2, () -> "connection-" + ++ids[0]);
System.out.println(pool.use(50, c -> c + " runs a query") + ", free: " + pool.free());

try { pool.use(50, c -> { throw new IllegalArgumentException("bad SQL"); }); }
catch (IllegalArgumentException e) { System.out.println(e.getMessage() + ", free: " + pool.free()); }

try (var threads = Executors.newFixedThreadPool(2)) {       // two slow queries use both connections
    for (int i = 0; i < 2; i++) threads.submit(() -> pool.use(50, c -> slow(c)));
    Thread.sleep(100);
    try { pool.use(50, c -> c); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
}
```
**Output**:
```
connection-1 runs a query, free: 2
bad SQL, free: 2
no connection available after 50 ms
```

This is HikariCP in small, and the last line is a typical error in production: "Connection is not available, request timed out". The cause is hardly ever a pool that is too small. Usually, a connection is not given back, or a slow external call runs **inside** a transaction.

A pool is only useful for **expensive** objects. For normal Java objects, the garbage collector is faster than any pool.

> [!TIP]
> **From Your Project**: Your story bank contains two creational patterns: a `DocumentFactory` for admission forms, discharge summaries and consent forms, and `@Builder` for search requests with many optional fields. Prepare one sentence about **why**: "Each document type has its own template and rules. Without the factory, the `switch` would be in several services."

---

## 3. Structural Patterns (7)

### 3.1 Adapter

**Problem**: a class can do what you need, but its interface does not fit. Like a travel adapter for a socket: the electricity is the same, only the shape is different.

```
 your code ──► PatientSource (your interface)
                    ▲
              LegacyAdapter ──► OldHisSystem (foreign interface)
```

```java
record Patient(String id, String name) {}
interface PatientSource { Optional<Patient> find(String id); }                 // what WE want

class OldHisSystem {                                        // foreign code that we cannot change
    String LOOKUP(int nr) { return nr == 7 ? "0007|RAO    |ASHA   " : "ERR:404"; }
}
class HisAdapter implements PatientSource {
    private final OldHisSystem old;
    HisAdapter(OldHisSystem old) { this.old = old; }
    public Optional<Patient> find(String id) {
        String raw = old.LOOKUP(Integer.parseInt(id.replace("P-", "")));
        if (raw.startsWith("ERR")) return Optional.empty();                    // error codes become an Optional
        String[] f = raw.split("\\|");
        return Optional.of(new Patient(id, f[2].trim() + " " + f[1].trim()));
    }
}
PatientSource source = new HisAdapter(new OldHisSystem());
System.out.println(source.find("P-7") + " " + source.find("P-8"));
```
**Output**:
```
Optional[Patient[id=P-7, name=ASHA RAO]] Optional.empty
```

**Object adapter or class adapter?** The version above *contains* the old system (composition). A class adapter would *inherit* from it: `class HisAdapter extends OldHisSystem implements PatientSource`. Then all the old methods would be visible as well, and Java allows only one superclass. So take the object adapter.

The strange format is known in **one** class only. If the old system is replaced, only the adapter changes.

**In the JDK**: `Arrays.asList` (array → `List`), `InputStreamReader` (bytes → characters), `Collections.enumeration`. **In Spring**: `HandlerAdapter` in Spring MVC, which lets the `DispatcherServlet` call all kinds of controllers. Your own class around a foreign API client is an adapter, too.

### 3.2 Bridge

**Problem**: something changes in **two directions**. With inheritance, you need a class for each combination: `UrgentMail`, `UrgentSms`, `NormalMail`, `NormalSms` … 3 kinds × 4 channels = 12 classes.

**Solution**: two separate hierarchies, connected by a reference (the bridge). 3 + 4 = 7 classes.

```java
interface Channel { void send(String text); }               // dimension 2: how it is sent
class Mail implements Channel { public void send(String t) { System.out.println("MAIL " + t); } }
class Sms implements Channel {
    public void send(String t) { System.out.println("SMS  " + t.substring(0, Math.min(30, t.length()))); }
}

abstract class Notice {                                     // dimension 1: what kind of message
    protected final Channel channel;                        // ← the bridge
    Notice(Channel channel) { this.channel = channel; }
    abstract void notify(String text);
}
class NormalNotice extends Notice {
    NormalNotice(Channel c) { super(c); }
    void notify(String t) { channel.send(t); }
}
class UrgentNotice extends Notice {
    UrgentNotice(Channel c) { super(c); }
    void notify(String t) { channel.send("!!! " + t); channel.send("(repeated) " + t); }
}

new NormalNotice(new Mail()).notify("Laboratory report of Asha is ready");
new UrgentNotice(new Sms()).notify("Bed 12: critical potassium value, please come");
```
**Output**:
```
MAIL Laboratory report of Asha is ready
SMS  !!! Bed 12: critical potassium
SMS  (repeated) Bed 12: critical po
```

The book example is `Shape` and `Color`: `RedCircle`, `BlueCircle`, `RedSquare` … become a `Shape` that **has** a `Color`. **In the JDK**: JDBC. Your code uses `Connection` and `Statement`, and the drivers of the databases are the other side of the bridge.

### 3.3 Composite

**Problem**: a tree in which a single element and a group should be treated **in the same way**. Folders and files, menus, departments.

```java
interface Unit { int beds(); String show(String indent); }

record Ward(String name, int beds) implements Unit {        // leaf
    public String show(String in) { return in + name + " (" + beds + ")\n"; }
}
class Department implements Unit {                          // composite
    private final String name; private final List<Unit> parts = new ArrayList<>();
    Department(String name, Unit... u) { this.name = name; parts.addAll(List.of(u)); }
    // asks its children, whatever they are
    public int beds() { return parts.stream().mapToInt(Unit::beds).sum(); }
    public String show(String in) {
        return in + name + " [" + beds() + "]\n" + parts.stream().map(p -> p.show(in + "  "))
                .collect(Collectors.joining());
    }
}
Unit hospital = new Department("Hospital",
        new Department("Surgery", new Ward("S1", 20), new Ward("S2", 15)),
        new Department("Medicine", new Ward("M1", 30), new Department("Intensive care", new Ward("ICU", 8))));
System.out.print(hospital.show(""));
```
**Output**:
```
Hospital [73]
  Surgery [35]
    S1 (20)
    S2 (15)
  Medicine [38]
    M1 (30)
    Intensive care [8]
      ICU (8)
```

Where does `add(Unit)` belong? In the interface, all elements look the same, but a ward has to refuse it. In the composite only, it is type-safe, but the caller must know that it has a department. Both are used. The second way is usually better, because an error is found by the compiler.

The calling code never asks "are you a ward or a department?" **In the JDK**: `java.awt.Container`. **In Spring**: `CompositePropertySource`, `CompositeCacheManager`. A chain of `Predicate.and()` is a composite as well.

### 3.4 Decorator

**Problem**: add abilities to an object without inheritance and in any combination.

**Idea**: a wrapper with the **same interface** that contains the original, like a gift that is wrapped several times.

```
 ┌ Retry ───────────────────────────┐
 │ ┌ Logging ─────────────────────┐ │
 │ │  LabClient (does the work)   │ │      each layer has the same interface
 │ └──────────────────────────────┘ │
 └──────────────────────────────────┘
```

```java
interface LabClient { String result(int patient); }

class RealLab implements LabClient {
    private int calls;
    public String result(int p) {
        if (++calls == 1) throw new IllegalStateException("timeout");
        return "Hb 13.5";
    }
}
class LoggingLab implements LabClient {
    private final LabClient inner;
    LoggingLab(LabClient inner) { this.inner = inner; }
    public String result(int p) {
        System.out.println("→ call for " + p);
        try { String r = inner.result(p); System.out.println("← " + r); return r; }
        catch (RuntimeException e) { System.out.println("✘ " + e.getMessage()); throw e; }
    }
}
class RetryLab implements LabClient {
    private final LabClient inner; private final int attempts;
    RetryLab(LabClient inner, int attempts) { this.inner = inner; this.attempts = attempts; }
    public String result(int p) {
        for (int i = 1; ; i++)
            try { return inner.result(p); } catch (RuntimeException e) { if (i == attempts) throw e; }
    }
}
LabClient lab = new RetryLab(new LoggingLab(new RealLab()), 3);
System.out.println("result: " + lab.result(7));
```
**Output**:
```
→ call for 7
✘ timeout
→ call for 7
← Hb 13.5
result: Hb 13.5
```

**The order matters**: here, each attempt is logged. With `new LoggingLab(new RetryLab(…))`, only one call would be visible.

**In the JDK**, Java I/O is the famous example (Day 10): each layer adds one ability.

```java
var file = new ByteArrayOutputStream();
try (var out = new BufferedWriter(new OutputStreamWriter(new java.util.zip.GZIPOutputStream(file)))) {
    out.write("line one\nline two\n".repeat(50));
}
try (var in = new BufferedReader(new InputStreamReader(new java.util.zip
        .GZIPInputStream(new ByteArrayInputStream(file.toByteArray()))))) {
    System.out.println(in.readLine() + ", stored in " + file.size() + " instead of 900 bytes");
}
List<String> view = Collections.unmodifiableList(new ArrayList<>(List.of("a")));  // also a decorator
try {
    view.add("b");
} catch (UnsupportedOperationException e) { System.out.println("unmodifiableList refuses add"); }
```
**Output**:
```
line one, stored in 45 instead of 900 bytes
unmodifiableList refuses add
```

**In Spring**: `HttpServletRequestWrapper` in filters, `BeanPostProcessor` that wraps beans, `TaskDecorator`.

### 3.5 Facade

**Problem**: to do one thing, the caller must know five classes and the right order.

**Idea**: one class with a simple method. Like the reception of a hotel: you ask for a taxi and do not call the taxi company, the driver and the bank yourself.

```java
class Beds { String reserve(String ward) { return ward + "-12"; } }
class Charts { int open(String name) { return 4711; } }
class Wristbands { void print(int chart) { System.out.println("  wristband for chart " + chart); } }
class Kitchen { void order(String bed) { System.out.println("  meals for bed " + bed); } }

class AdmissionFacade {
    private final Beds beds = new Beds();
    private final Charts charts = new Charts();
    private final Wristbands bands = new Wristbands();
    private final Kitchen kitchen = new Kitchen();
    String admit(String name, String ward) {                // the order is known here and nowhere else
        String bed = beds.reserve(ward);
        int chart = charts.open(name);
        bands.print(chart);
        kitchen.order(bed);
        return name + " has bed " + bed;
    }
}
System.out.println(new AdmissionFacade().admit("Asha", "ICU"));
```
**Output**:
```
  wristband for chart 4711
  meals for bed ICU-12
Asha has bed ICU-12
```

The subsystem is still accessible for special cases. A facade simplifies, but it does not lock anything away.

**In Spring**: `JdbcTemplate` (hides connection, statement, result set, exceptions), and in a layered architecture every service class is a small facade for the controller. SLF4J is a "Simple Logging **Facade** for Java". The danger: a facade that knows everything becomes a *God class*.

### 3.6 Flyweight

**Problem**: a very large number of objects needs too much memory, although much of the content is equal.

**Idea**: divide the content.

| | Meaning | Example |
|---|---|---|
| **Intrinsic** state | Shared, immutable | Name, unit and limits of a laboratory test |
| **Extrinsic** state | Different for each use | Patient, value, time |

```java
record TestType(String code, String unit, double min, double max) {}           // shared, immutable
class TestTypes {
    private static final Map<String, TestType> CACHE = new HashMap<>();
    static TestType get(String code) {
        return CACHE.computeIfAbsent(code, c -> {
            System.out.println("  creates " + c);
            return new TestType(c, "mmol/l", 3.5, 5.1);
        });
    }
    static int size() { return CACHE.size(); }
}
record Result(int patient, double value, TestType type) {}  // small: one reference instead of four values
var results = new ArrayList<Result>();
for (int i = 0; i < 100_000; i++) results.add(new Result(i, 4 + i % 3, TestTypes.get(i % 2 == 0 ? "K" : "NA")));
System.out.println(results.size() + " results share " + TestTypes.size() + " types: "
        + (results.get(0).type() == results.get(2).type()));
```
**Output**:
```
  creates K
  creates NA
100000 results share 2 types: true
```

**In the JDK**: the string pool and the `Integer` cache from −128 to 127 (Day 2). Both work only because the objects are **immutable**. `Boolean.TRUE` and enums follow the same idea.

### 3.7 Proxy

**Problem**: the access to an object should be controlled, without the caller noticing.

**Idea**: a representative with the same interface. It decides whether, when and how the real object is called.

| Type | Does | Example |
|---|---|---|
| **Virtual** | Creates the real object only when it is needed | Lazy loading in Hibernate |
| **Protection** | Checks permissions | `@PreAuthorize` |
| **Remote** | The real object is on another computer | Feign client, RMI |
| Caching, logging, transaction | Work before and after the call | `@Cacheable`, `@Transactional` |

```java
interface Chart { String read(String user); }
class RealChart implements Chart {
    RealChart(int id) { System.out.println("  … loads chart " + id + " (expensive)"); }
    public String read(String user) { return "diagnosis: …"; }
}
class ChartProxy implements Chart {
    private final int id; private final Set<String> allowed; private RealChart real;
    ChartProxy(int id, Set<String> allowed) { this.id = id; this.allowed = allowed; }
    public String read(String user) {
        // protection
        if (!allowed.contains(user)) throw new SecurityException(user + " may not read chart " + id);
        if (real == null) real = new RealChart(id);  // virtual: only now
        return real.read(user);
    }
}
Chart chart = new ChartProxy(7, Set.of("dr.rao"));
System.out.println("proxy created, nothing loaded");
try { chart.read("visitor"); } catch (SecurityException e) { System.out.println(e.getMessage()); }
System.out.println(chart.read("dr.rao"));
System.out.println(chart.read("dr.rao"));
```
**Output**:
```
proxy created, nothing loaded
visitor may not read chart 7
  … loads chart 7 (expensive)
diagnosis: …
diagnosis: …
```

**Dynamic proxy**: Java can create the proxy class at runtime. This is how Spring does it for interfaces (for classes it uses CGLIB, Day 13):

```java
interface AdmissionService { void admit(String name); String list(); }
class AdmissionServiceImpl implements AdmissionService {
    private final List<String> names = new ArrayList<>();
    public void admit(String n) { if (n.isBlank()) throw new IllegalArgumentException("no name"); names.add(n); }
    public String list() { return names.toString(); }
}
static <T> T transactional(T target, Class<T> type) {
    return (T) Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, (proxy, method, args) -> {
        System.out.print("BEGIN " + method.getName());
        try { Object r = method.invoke(target, args); System.out.println(" COMMIT"); return r; }
        catch (InvocationTargetException e) { System.out.println(" ROLLBACK"); throw e.getCause(); }
    });
}
AdmissionService service = transactional(new AdmissionServiceImpl(), AdmissionService.class);
service.admit("Asha");
try { service.admit(" "); } catch (IllegalArgumentException e) { }
System.out.println(service.list());
```
**Output**:
```
BEGIN admit COMMIT
BEGIN admit ROLLBACK
BEGIN list COMMIT
[Asha]
```

| | JDK dynamic proxy | CGLIB |
|---|---|---|
| Works with | Interfaces | Classes, as a subclass |
| Cannot | Intercept methods that are not in the interface | Intercept `final` classes and `final` or `private` methods |
| Spring Boot | If you configure it | **Default** |

These few lines are the core of `@Transactional`. They also explain the famous trap: if a method of the class calls **another method of the same class**, the call does not go through the proxy, and there is no transaction (self-invocation).

> [!TIP]
> **From Your Project**: If you name only one structural pattern, take the **proxy**, because you used it every day: `@Transactional`, `@Async`, and LAZY relationships in Hibernate are all proxies. The `LazyInitializationException` is simply a proxy that wants to load its data after the session was closed (Day 15). And your class around the DocuSign API was an **adapter** or **facade**: the rest of the application did not know the foreign API.

---

## 4. Behavioral Patterns (11)

### 4.1 Strategy

**Problem**: there are several ways to do something, and the choice should be exchangeable. The typical sign is a growing `if`/`else` or `switch` about a "type".

**Idea**: each way becomes its own class with a common interface. Like the route planner in your phone: car, train, on foot. The goal is the same, the algorithm is different.

```
 AssessmentService ──uses──► ScoringStrategy
                               ▲     ▲     ▲
                            Pain  FallRisk  Nutrition
```

```java
record Assessment(String type, Map<String, Integer> answers) {}

interface ScoringStrategy {
    String type();
    int score(Assessment a);
}
class PainScore implements ScoringStrategy {
    public String type() { return "PAIN"; }
    public int score(Assessment a) { return a.answers().get("level"); }
}
class FallRiskScore implements ScoringStrategy {
    public String type() { return "FALL"; }
    public int score(Assessment a) {
        return a.answers().get("fallsBefore") * 25 + (a.answers().get("age") > 65 ? 15 : 0);
    }
}
class AssessmentService {
    private final Map<String, ScoringStrategy> strategies;
    AssessmentService(List<ScoringStrategy> all) {          // Spring would inject ALL beans of this type here
        strategies = all.stream().collect(Collectors.toMap(ScoringStrategy::type, s -> s));
    }
    int evaluate(Assessment a) {
        var s = strategies.get(a.type());
        if (s == null) throw new IllegalArgumentException("no scoring for " + a.type());
        return s.score(a);
    }
}
var service = new AssessmentService(List.of(new PainScore(), new FallRiskScore()));
System.out.println(service.evaluate(new Assessment("PAIN", Map.of("level", 7))));
System.out.println(service.evaluate(new Assessment("FALL", Map.of("fallsBefore", 1, "age", 80))));
```
**Output**:
```
7
40
```

A new type means: **one new class**, and no change in `AssessmentService`. This is the open/closed principle (Day 22).

**With lambdas**, a strategy with only one method needs no classes:

```java
Map<String, UnaryOperator<Double>> discount = Map.of(
        "NONE",   p -> p,
        "STAFF",  p -> p * 0.8,
        "SENIOR", p -> p > 1000 ? p - 150 : p * 0.95);
for (String k : List.of("NONE", "STAFF", "SENIOR"))
    System.out.print(k + " " + discount.get(k).apply(2000.0) + "  ");
System.out.println();

var names = new ArrayList<>(List.of("Bina", "asha", "Dev"));
names.sort(String.CASE_INSENSITIVE_ORDER);                  // Comparator is THE strategy of the JDK
System.out.println(names);
```
**Output**:
```
NONE 2000.0  STAFF 1600.0  SENIOR 1850.0  
[asha, Bina, Dev]
```

**When a name is not enough**, let each strategy say whether it is responsible. The order decides, and the last one is the default:

```java
record Bill(double amount, boolean insured, String country) {}
interface PayRule {
    boolean supports(Bill b);
    double toPay(Bill b);
    static PayRule of(Predicate<Bill> when, ToDoubleFunction<Bill> rule) {
        return new PayRule() {
            public boolean supports(Bill b) { return when.test(b); }
            public double toPay(Bill b) { return rule.applyAsDouble(b); }
        };
    }
}
List<PayRule> rules = List.of(
        PayRule.of(b -> b.insured() && b.country().equals("DE"), b -> 10),            // the special ones first
        PayRule.of(Bill::insured, b -> b.amount() * 0.2),
        PayRule.of(b -> true, Bill::amount));                                         // default
for (var b : List.of(new Bill(500, true, "DE"), new Bill(500, true, "IN"), new Bill(500, false, "IN")))
    System.out.print(rules.stream().filter(r -> r.supports(b)).findFirst().orElseThrow().toPay(b) + "  ");
System.out.println();
```
**Output**:
```
10.0  100.0  500.0  
```

Spring MVC finds the right `HandlerAdapter` and Spring Security the right `AuthenticationProvider` in exactly this way, with a method called `supports`.

**In the JDK**: `Comparator`, `RejectedExecutionHandler`, `ThreadFactory`. **In Spring**: `PasswordEncoder`, `PlatformTransactionManager`, `HandlerMapping`, `Resource`.

**When not?** For two cases that never change, an `if` is better.

### 4.2 Observer

**Problem**: something happens, and several others want to react. The sender should not know them.

**Idea**: they subscribe. Like a newspaper: the publisher prints once, and everybody on the list gets a copy.

```java
record PatientAdmitted(String name, String ward) {}

class EventBus {
    // safe if somebody unsubscribes during the loop
    private final List<Consumer<PatientAdmitted>> listeners = new CopyOnWriteArrayList<>();
    Runnable subscribe(Consumer<PatientAdmitted> l) { listeners.add(l); return () -> listeners.remove(l); }
    void publish(PatientAdmitted e) {
        for (var l : listeners)
            try { l.accept(e); }                            // one bad listener must not stop the others
            catch (RuntimeException x) { System.out.println("  listener failed: " + x.getMessage()); }
    }
}
var bus = new EventBus();
bus.subscribe(e -> System.out.println("  audit: " + e));
bus.subscribe(e -> { throw new IllegalStateException("mail server down"); });
Runnable unsubscribe = bus.subscribe(e -> System.out.println("  bed plan: one bed less in " + e.ward()));
System.out.println("Asha:"); bus.publish(new PatientAdmitted("Asha", "ICU"));
unsubscribe.run();
System.out.println("Ravi:"); bus.publish(new PatientAdmitted("Ravi", "OPD"));
```
**Output**:
```
Asha:
  audit: PatientAdmitted[name=Asha, ward=ICU]
  listener failed: mail server down
  bed plan: one bed less in ICU
Ravi:
  audit: PatientAdmitted[name=Ravi, ward=OPD]
  listener failed: mail server down
```

**In Spring**: `ApplicationEventPublisher` and `@EventListener`. Two important details (Day 13):

- By default, listeners run **in the same thread and the same transaction**. A slow listener makes the caller slow.
- `@TransactionalEventListener` waits for the commit. So no mail is sent for an admission that is rolled back afterwards.

| | Observer | Publish/subscribe with a broker (Kafka) |
|---|---|---|
| Place | In one JVM | Between services |
| Sender knows | The list of listeners (as an interface) | Only the topic |
| If the receiver is down | The event is lost | It waits in the broker |

This is how it looks in a real Spring context. `@Order` defines the order, `condition` filters, and a returned value becomes the next event:

```java
record Admitted(String name, String ward) {}
record BedNeeded(String ward) {}

@Component class Audit {
    @EventListener @Order(1) void on(Admitted e) {
        System.out.println("1 audit " + e.name() + " in thread " + Thread.currentThread().getName());
    }
}
@Component class BedPlan {
    // publishes a new event
    @EventListener @Order(2) BedNeeded on(Admitted e) { return new BedNeeded(e.ward()); }
    @EventListener void on(BedNeeded e) { System.out.println("  bed needed in " + e.ward()); }
}
@Component class Alarm {
    @EventListener(condition = "#e.ward == 'ICU'") @Order(3) void on(Admitted e) {
        System.out.println("3 inform intensive care");
    }
}
try (var ctx = new AnnotationConfigApplicationContext(Audit.class, BedPlan.class, Alarm.class)) {
    ctx.publishEvent(new Admitted("Asha", "ICU"));
    ctx.publishEvent(new Admitted("Ravi", "OPD"));
}
```
**Output**:
```
1 audit Asha in thread main
  bed needed in ICU
3 inform intensive care
1 audit Ravi in thread main
  bed needed in OPD
```

The thread name proves it: the listeners run in the thread of the sender.

**Push or pull?** The event can contain all data (push), or only the ID, and the listener loads what it needs (pull). Push saves queries, pull always gives the newest state. Inside one application, push with a small `record` is usual.

**Dangers**: listeners that are never removed (memory leak), and chains of events that nobody can follow any more. `java.util.Observable` has been deprecated since Java 9.

### 4.3 Template Method

**Problem**: several processes have the **same frame**, but single steps are different.

**Idea**: the superclass contains the frame, the subclasses fill in the steps. Like a form: the structure is printed, you fill in the fields.

```java
abstract class AssessmentProcess {
    final void process(String patient) {                    // final: nobody may change the order
        validate(patient);
        int score = score(patient);                         // open step
        System.out.println("  save " + patient + " = " + score);
        if (mustNotify(score)) System.out.println("  notify the ward");
    }
    private void validate(String p) { if (p.isBlank()) throw new IllegalArgumentException("no patient"); }
    protected abstract int score(String patient);           // must be filled in
    protected boolean mustNotify(int score) { return false; }  // hook: can be changed, but does not have to
}
class PainProcess extends AssessmentProcess {
    protected int score(String p) { return 8; }
    @Override protected boolean mustNotify(int s) { return s >= 7; }
}
class NutritionProcess extends AssessmentProcess { protected int score(String p) { return 2; } }

for (AssessmentProcess p : List.of(new PainProcess(), new NutritionProcess())) {
    System.out.println(p.getClass().getSimpleName());
    p.process("Asha");
}
```
**Output**:
```
PainProcess
  save Asha = 8
  notify the ward
NutritionProcess
  save Asha = 2
```

This is the *Hollywood principle*: "Don't call us, we call you."

**Hook or abstract method?** An abstract method **must** be written, a hook with an empty or default body **can** be overridden. Too many hooks are a warning sign: if every step is open, there is no common frame any more.

**In the JDK**: `HttpServlet.service()` calls `doGet` or `doPost`; `AbstractList` needs only `get` and `size`. **In Spring**: `OncePerRequestFilter.doFilterInternal`.

`JdbcTemplate` has the word in its name, but it does not work with inheritance. It takes the variable step as a **callback**, for example a `RowMapper` lambda. This is the modern form:

```java
static <T> T inTransaction(Supplier<T> work) {              // the frame is fixed, the step comes as a lambda
    System.out.println("begin");
    try { T r = work.get(); System.out.println("commit"); return r; }
    catch (RuntimeException e) { System.out.println("rollback"); throw e; }
    finally { System.out.println("connection back to the pool"); }
}
System.out.println("result " + inTransaction(() -> 42));
```
**Output**:
```
begin
commit
connection back to the pool
result 42
```

| | Template Method | Strategy |
|---|---|---|
| Technique | Inheritance | Composition |
| Exchangeable at runtime | No | Yes |
| Changes | Single steps | The complete algorithm |

### 4.4 Chain of Responsibility

**Problem**: a request passes several checks or handlers. Their number and order should be flexible.

```
 request ──► authentication ──► rate limit ──► logging ──► controller
                 │ 401              │ 429
                 ▼                  ▼          each link can stop the chain or pass the request on
```

```java
record Request(String user, String path) {}
interface Filter { String handle(Request r, Function<Request, String> next); }

static Function<Request, String> chain(Function<Request, String> target, Filter... filters) {
    var next = target;
    for (int i = filters.length - 1; i >= 0; i--) {         // from the back to the front
        Filter f = filters[i]; var after = next;
        next = r -> f.handle(r, after);
    }
    return next;
}
Filter auth = (r, next) -> r.user() == null ? "401" : next.apply(r);
Filter admin = (r, next) -> r.path().startsWith("/admin") && !r.user().equals("root") ? "403" : next.apply(r);
// before AND after
Filter time = (r, next) -> { String result = next.apply(r); return result + " (measured)"; };

var app = chain(r -> "200 " + r.path(), time, auth, admin);
for (var r : List.of(new Request("asha", "/patients"), new Request(null, "/patients"),
        new Request("asha", "/admin")))
    System.out.println(app.apply(r));
```
**Output**:
```
200 /patients (measured)
401 (measured)
403 (measured)
```

**The classic form** from the book: each handler knows the next one. It fits approvals, where exactly **one** handler takes the request:

```java
abstract class Approver {
    private Approver next;
    Approver then(Approver n) { next = n; return n; }
    final String approve(int amount) {
        if (canApprove(amount)) return getClass().getSimpleName() + " approves " + amount;
        // the end of the chain must be handled
        return next == null ? "nobody can approve " + amount : next.approve(amount);
    }
    protected abstract boolean canApprove(int amount);
}
class TeamLead extends Approver { protected boolean canApprove(int a) { return a <= 1_000; } }
class Manager extends Approver { protected boolean canApprove(int a) { return a <= 10_000; } }
class Director extends Approver { protected boolean canApprove(int a) { return a <= 100_000; } }

Approver first = new TeamLead();
first.then(new Manager()).then(new Director());
for (int a : new int[]{500, 8_000, 50_000, 900_000}) System.out.println(first.approve(a));
```
**Output**:
```
TeamLead approves 500
Manager approves 8000
Director approves 50000
nobody can approve 900000
```

| Version | Who handles the request | Example |
|---|---|---|
| Classic | Exactly one | Approvals, exception handlers |
| Pipeline | Everybody who wants, until somebody stops it | Servlet filters |

**In practice**: servlet filters, the **filter chain of Spring Security**, interceptors in Spring MVC, handlers of a logger. Also approvals: "up to 1,000 the team lead, up to 10,000 the manager, otherwise the director".

### 4.5 Command

**Problem**: a request should be stored, repeated, put into a queue, or undone.

**Idea**: turn the call into an **object**. Like the order slip in a restaurant: it can be handed over, waits in a row, and at the end shows what was ordered.

```java
interface Command { void execute(); void undo(); }

class Chart { final List<String> entries = new ArrayList<>(); }
record AddEntry(Chart chart, String text) implements Command {
    public void execute() { chart.entries.add(text); }
    public void undo() { chart.entries.remove(chart.entries.size() - 1); }
}
class History {
    private final Deque<Command> done = new ArrayDeque<>(), undone = new ArrayDeque<>();
    void run(Command c) { c.execute(); done.push(c); undone.clear(); }  // a new action deletes the "redo" list
    void undo() { if (!done.isEmpty()) { Command c = done.pop(); c.undo(); undone.push(c); } }
    void redo() { if (!undone.isEmpty()) { Command c = undone.pop(); c.execute(); done.push(c); } }
}
var chart = new Chart(); var history = new History();
history.run(new AddEntry(chart, "fever")); history.run(new AddEntry(chart, "cough"));
history.undo();                 System.out.println("undo: " + chart.entries);
history.redo();                 System.out.println("redo: " + chart.entries);
history.undo(); history.run(new AddEntry(chart, "headache")); history.redo();
System.out.println("new action, then redo: " + chart.entries);
```
**Output**:
```
undo: [fever]
redo: [fever, cough]
new action, then redo: [fever, headache]
```

**Macro command**: a command made of commands, so it is a composite as well. If one step fails, the finished ones are undone in reverse order. This is the idea of a saga (Day 18) in small:

```java
interface Cmd { void run(); void undo(); }
record Step(String name, boolean fails) implements Cmd {
    public void run() {
        if (fails) throw new IllegalStateException(name + " failed");
        System.out.print("+" + name + " ");
    }
    public void undo() { System.out.print("-" + name + " "); }
}
record Macro(List<Cmd> steps) implements Cmd {
    public void run() {
        var done = new ArrayDeque<Cmd>();
        try { for (Cmd c : steps) { c.run(); done.push(c); } }
        catch (RuntimeException e) { while (!done.isEmpty()) done.pop().undo(); throw e; }
    }
    public void undo() { for (int i = steps.size() - 1; i >= 0; i--) steps.get(i).undo(); }
}
new Macro(List.of(new Step("bed", false), new Step("chart", false))).run(); System.out.println();
try { new Macro(List.of(new Step("bed", false), new Step("chart", false), new Step("meals", true))).run(); }
catch (IllegalStateException e) { System.out.println("| " + e.getMessage()); }
```
**Output**:
```
+bed +chart 
+bed +chart -chart -bed | meals failed
```

**In the JDK**: `Runnable` and `Callable` are commands, and an `ExecutorService` is the queue. **In Spring**: tasks for `@Async`, jobs of Spring Batch. In CQRS (Day 18), "command" has the same meaning: an object that describes a wish to change something.

### 4.6 State

**Problem**: an object behaves differently in each state, and every method is full of `if (status == …)`.

**Idea**: one class (or enum constant) per state. It knows what is allowed and which state comes next.

```
 NEW ──pay──► PAID ──ship──► SHIPPED ──deliver──► DELIVERED
  │             │
  └──cancel──►CANCELLED◄──cancel──┘
```

```java
enum OrderState {
    NEW       {
        @Override OrderState pay() { return PAID; }
        @Override OrderState cancel() { return CANCELLED; }
    },
    PAID      {
        @Override OrderState ship() { return SHIPPED; }
        @Override OrderState cancel() { System.out.println("  money back"); return CANCELLED; }
    },
    SHIPPED   { @Override OrderState deliver() { return DELIVERED; } },
    DELIVERED, CANCELLED;

    OrderState pay()     { throw refuse("pay"); }           // the default: not allowed
    OrderState ship()    { throw refuse("ship"); }
    OrderState deliver() { throw refuse("deliver"); }
    OrderState cancel()  { throw refuse("cancel"); }
    private IllegalStateException refuse(String what) {
        return new IllegalStateException(what + " is not possible in " + this);
    }
}
class Order {
    private OrderState state = OrderState.NEW;
    void pay() { state = state.pay(); }
    void ship() { state = state.ship(); }
    void cancel() { state = state.cancel(); }
    OrderState state() { return state; }
}
var a = new Order(); a.pay(); a.ship(); System.out.println(a.state());
try { a.cancel(); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
var b = new Order(); b.pay(); b.cancel(); System.out.println(b.state());
```
**Output**:
```
SHIPPED
cancel is not possible in SHIPPED
  money back
CANCELLED
```

Compare it with the usual code. Every method must know all states, and a new state changes all methods:

```java
void cancel() {
    if (status.equals("NEW")) status = "CANCELLED";
    else if (status.equals("PAID")) { refund(); status = "CANCELLED"; }
    else if (status.equals("SHIPPED")) throw new IllegalStateException("…");
    // and somebody forgets DELIVERED
}
```

**State or strategy?** The class diagram is identical. The difference is the meaning: a strategy is chosen **from outside** and usually does not change. States change **by themselves** and know each other.

**With one class per state**, a state can also have its own data. Here, a door lock counts wrong attempts:

```java
interface LockState { LockState enter(String pin); }
record Closed(int wrong) implements LockState {
    public LockState enter(String pin) {
        return pin.equals("4711") ? new Open() : wrong == 2 ? new Blocked() : new Closed(wrong + 1);
    }
}
record Open() implements LockState { public LockState enter(String pin) { return new Closed(0); } }
// even the right PIN does not help
record Blocked() implements LockState { public LockState enter(String pin) { return this; } }

LockState s = new Closed(0);
for (String pin : List.of("1", "4711", "x", "1", "2", "3", "4711")) {
    s = s.enter(pin);
    System.out.print(s + " ");
}
System.out.println();
```
**Output**:
```
Closed[wrong=1] Open[] Closed[wrong=0] Closed[wrong=1] Closed[wrong=2] Blocked[] Blocked[] 
```

In a hospital: an admission is `PLANNED → ADMITTED → DISCHARGED`. For large processes there is Spring Statemachine, but an enum is enough in most cases.

### 4.7 Iterator

**Problem**: go through a structure without knowing how it is built.

```java
class Shift implements Iterable<LocalDate> {                // every third day until the end
    private final LocalDate start, end;
    Shift(LocalDate start, LocalDate end) { this.start = start; this.end = end; }
    @Override public Iterator<LocalDate> iterator() {
        return new Iterator<>() {
            private LocalDate next = start;
            public boolean hasNext() { return !next.isAfter(end); }
            public LocalDate next() {
                if (!hasNext()) throw new NoSuchElementException();
                LocalDate result = next;
                next = next.plusDays(3);
                return result;
            }
        };
    }
}
for (LocalDate d : new Shift(LocalDate.of(2024, 3, 1), LocalDate.of(2024, 3, 10)))
    System.out.print(d.getDayOfMonth() + " ");
System.out.println();
```
**Output**:
```
1 4 7 10 
```

Whoever implements `Iterable` can be used in the `for-each` loop. The values are calculated only when they are needed. The internal structure stays hidden, and several iterators can run at the same time. In Java, the iterators of `ArrayList` and `HashMap` are *fail-fast* (Day 4).

### 4.8 Mediator

**Problem**: many objects talk to each other. With n participants there are up to n · (n − 1) connections.

**Idea**: all of them talk only to a centre. Aeroplanes do not negotiate with each other who may land. They ask the tower.

```java
class Tower {                                               // the mediator
    private String onRunway; private final Queue<Plane> waiting = new ArrayDeque<>();
    void requestLanding(Plane p) {
        if (onRunway == null) { onRunway = p.name; System.out.println(p.name + " may land"); }
        else { waiting.add(p); System.out.println(p.name + " waits for " + onRunway); }
    }
    void runwayFree() { onRunway = null; if (!waiting.isEmpty()) requestLanding(waiting.poll()); }
}
class Plane {
    final String name; private final Tower tower;
    // it does not know any other plane
    Plane(String name, Tower tower) { this.name = name; this.tower = tower; }
    void land() { tower.requestLanding(this); }
    void left() { tower.runwayFree(); }
}
var tower = new Tower(); var a = new Plane("AI-101", tower); var b = new Plane("LH-760", tower);
a.land(); b.land(); a.left();
```
**Output**:
```
AI-101 may land
LH-760 waits for AI-101
LH-760 may land
```

**In practice**: a chat room, the `DispatcherServlet` (it connects controllers, views and converters, which do not know each other), and the orchestrator of a saga (Day 18). The danger is that the centre becomes too large.

### 4.9 Memento

**Problem**: save a state and restore it later, without opening the inner structure of the object.

```java
class Editor {
    private String text = ""; private int cursor;
    void type(String s) { text = text.substring(0, cursor) + s + text.substring(cursor); cursor += s.length(); }
    Snapshot save() { return new Snapshot(text, cursor); }
    void restore(Snapshot s) { text = s.text; cursor = s.cursor; }
    static final class Snapshot {                           // private fields: only the editor can read them
        private final String text; private final int cursor;
        private Snapshot(String text, int cursor) { this.text = text; this.cursor = cursor; }
    }
    @Override public String toString() { return "\"" + text + "\" cursor " + cursor; }
}
var e = new Editor(); var history = new ArrayDeque<Editor.Snapshot>();
e.type("Patient is "); history.push(e.save());
e.type("critical"); System.out.println(e);
e.restore(history.pop()); e.type("stable"); System.out.println(e);
```
**Output**:
```
"Patient is critical" cursor 19
"Patient is stable" cursor 17
```

**In practice**: undo, games, a **savepoint** in a database transaction. The difference from Command: a memento stores the **state**, a command stores the **action** and its opposite. Mementos of large objects need much memory.

### 4.10 Visitor

**Problem**: the classes of a structure are stable, but new **operations** are needed again and again (export as text, calculate costs, check).

**Idea**: each operation becomes a visitor with one method per class. Each element calls the right one (`accept`). This is called *double dispatch*.

```java
interface Visitor<R> { R medication(Medication m); R surgery(Surgery s); }
interface Treatment { <R> R accept(Visitor<R> v); }
record Medication(String name, int days, double pricePerDay) implements Treatment {
    public <R> R accept(Visitor<R> v) { return v.medication(this); }
}
record Surgery(String name, int minutes) implements Treatment {
    public <R> R accept(Visitor<R> v) { return v.surgery(this); }
}

class Cost implements Visitor<Double> {  // an operation = a class; Medication and Surgery stay unchanged
    public Double medication(Medication m) { return m.days() * m.pricePerDay(); }
    public Double surgery(Surgery s) { return 500 + s.minutes() * 12.0; }
}
class Text implements Visitor<String> {
    public String medication(Medication m) { return m.name() + " for " + m.days() + " days"; }
    public String surgery(Surgery s) { return s.name() + " (" + s.minutes() + " min)"; }
}
List<Treatment> list = List.of(new Surgery("appendix", 45), new Medication("antibiotic", 7, 3.5));
System.out.println(list.stream().map(t -> t.accept(new Text())).toList());
System.out.println(list.stream().mapToDouble(t -> t.accept(new Cost())).sum());
```
**Output**:
```
[appendix (45 min), antibiotic for 7 days]
1064.5
```

**Since Java 21**, a sealed interface with pattern matching does the same with less code (Day 10). The compiler checks that no class is missing:

```java
sealed interface Treatment permits Medication, Surgery {}
record Medication(String name, int days, double pricePerDay) implements Treatment {}
record Surgery(String name, int minutes) implements Treatment {}
static double cost(Treatment t) {
    return switch (t) {
        case Medication m -> m.days() * m.pricePerDay();
        case Surgery s    -> 500 + s.minutes() * 12.0;
    };  // no default: a new class leads to a compile error here
}
System.out.println(cost(new Surgery("appendix", 45)) + cost(new Medication("antibiotic", 7, 3.5)));
```
**Output**:
```
1064.5
```

**In the JDK**: `Files.walkFileTree` with a `FileVisitor`. The price of the pattern: a new element class changes **all** visitors.

### 4.11 Interpreter

**Problem**: evaluate a small language, for example rules that are not known when the program is compiled.

**Idea**: each rule of the grammar is a class. A sentence becomes a tree of objects.

```java
interface Expr { boolean test(Map<String, Integer> p); }
record Greater(String field, int value) implements Expr {
    public boolean test(Map<String, Integer> p) { return p.getOrDefault(field, 0) > value; }
}
record And(Expr l, Expr r) implements Expr {
    public boolean test(Map<String, Integer> p) { return l.test(p) && r.test(p); }
}
record Or(Expr l, Expr r) implements Expr {
    public boolean test(Map<String, Integer> p) { return l.test(p) || r.test(p); }
}

static Expr parse(String s) {                               // OR binds weaker than AND, so it is split first
    int or = s.indexOf(" or ");
    if (or >= 0) return new Or(parse(s.substring(0, or)), parse(s.substring(or + 4)));
    int and = s.indexOf(" and ");
    if (and >= 0) return new And(parse(s.substring(0, and)), parse(s.substring(and + 5)));
    String[] f = s.trim().split("\\s*>\\s*");
    return new Greater(f[0], Integer.parseInt(f[1]));
}
Expr rule = parse("pain > 7 or age > 65 and falls > 1");
System.out.println(rule);
System.out.println(rule.test(Map.of("pain", 9)) + " " + rule.test(Map.of("age", 80, "falls", 0)) + " "
        + rule.test(Map.of("age", 80, "falls", 2)));
```
**Output**:
```
Or[l=Greater[field=pain, value=7], r=And[l=Greater[field=age, value=65], r=Greater[field=falls, value=1]]]
true false true
```

**In practice**: regular expressions, SQL, and **SpEL**, the expression language in `@PreAuthorize("hasRole('ADMIN')")` and `@Value("#{…}")`. You will use interpreters, but hardly ever write one.

> [!TIP]
> **From Your Project**: Three behavioral patterns are in your story bank: **Strategy** for the scoring of assessments, **Template Method** for the common steps (validate, score, save, notify), and **Observer** with `ApplicationEventPublisher` after an admission. Expect the question "Why both strategy and template method?" A good answer: "The frame is the same for all assessments, so it is in the abstract class. The calculation changes independently, so it is a strategy." Use it only if this is how it really was in your code.

---

## 5. Patterns That Look Alike

Interviewers like these comparisons, because they show who has understood the **intention**.

**Four patterns that wrap an object:**

| | Interface | Purpose |
|---|---|---|
| **Adapter** | **Changes** it | Makes it suitable |
| **Decorator** | Keeps it | **Adds** an ability; can be combined several times |
| **Proxy** | Keeps it | **Controls** the access; often creates the object itself |
| **Facade** | A new, simpler one | **Simplifies** several objects |

**Others:**

| Pair | Difference |
|---|---|
| Strategy / State | Chosen from outside / changes by itself |
| Strategy / Template Method | Composition, whole algorithm / inheritance, single steps |
| Strategy / Command | **How** something is done / **what** should be done, and when |
| Factory Method / Abstract Factory | One product / a family |
| Factory / Builder | Which class? One step / how is it put together? Many steps |
| Prototype / Flyweight | Copies / shares |
| Observer / Mediator | One informs many / everybody talks through the centre |
| Command / Memento | Stores the action / stores the state |
| Composite / Decorator | Many children, adds them up / exactly one child, adds an ability |
| Bridge / Adapter | Planned from the beginning / added later |

A small test shows adapter, decorator and proxy side by side:

```java
interface Printer { String print(String s); }
class Plain implements Printer { public String print(String s) { return s; } }
class OldPrinter { String out(char[] c) { return new String(c); } }

Printer adapter = s -> new OldPrinter().out(s.toCharArray());  // another interface is hidden behind it
Printer decorator = s -> "*" + new Plain().print(s) + "*";  // the result has more than before
// decides whether the call happens
Printer proxy = s -> s.contains("secret") ? "not allowed" : new Plain().print(s);
for (Printer p : List.of(adapter, decorator, proxy))
    System.out.print(p.print("report") + " / " + p.print("secret") + "    ");
System.out.println();
```
**Output**:
```
report / secret    *report* / *secret*    report / not allowed    
```

---

## 6. Patterns in Java and Spring

### 6.1 Where They Hide

| You use | Pattern |
|---|---|
| `Comparator`, `PasswordEncoder` | Strategy |
| `JdbcTemplate`, `RestTemplate` | Template method (as a callback), facade |
| `@Transactional`, `@Cacheable`, `@Async` | Proxy |
| Servlet filters, Spring Security | Chain of responsibility |
| `BufferedReader(new FileReader(…))` | Decorator |
| `InputStreamReader`, `HandlerAdapter` | Adapter |
| `ApplicationEventPublisher`, `@EventListener` | Observer |
| `BeanFactory`, `@Bean` | Factory |
| Beans with the default scope | Singleton (per container) |
| Scope `prototype` | Named after the prototype, but creates instead of copying |
| `DispatcherServlet` | Front controller, mediator |
| `StringBuilder`, `HttpRequest.newBuilder()` | Builder |
| `Integer.valueOf`, string pool | Flyweight |
| `Iterator`, `Stream` | Iterator |
| `Runnable`, `Callable` | Command |
| SLF4J | Facade |
| JDBC driver | Bridge |
| SpEL, regular expressions | Interpreter |

Some of this can be proved in a few lines:

```java
System.out.println("flyweight: " + (Integer.valueOf(100) == Integer.valueOf(100)) + " "
        + (Integer.valueOf(1000) == Integer.valueOf(1000)));
System.out.println("adapter:   " + new InputStreamReader(new ByteArrayInputStream("ä".getBytes("UTF-8")),
        "UTF-8").read() + " (one character from two bytes)");
System.out.println("factory:   " + List.of(1).getClass().getSimpleName() + ", "
        + List.of(1, 2, 3).getClass().getSimpleName());
var array = new Integer[]{3, 1, 2}; Arrays.asList(array).sort(Comparator.naturalOrder());
System.out.println("adapter:   sorting the list changed the array: " + Arrays.toString(array));
```
**Output**:
```
flyweight: true false
adapter:   228 (one character from two bytes)
factory:   List12, ListN
adapter:   sorting the list changed the array: [1, 2, 3]
```

**The same strategy as a Spring application.** The container collects all implementations, so that the map builds itself:

```java
interface Scoring { int score(int answer); }
@Component("PAIN") class Pain implements Scoring { public int score(int a) { return a; } }
@Component("FALL") class Fall implements Scoring { public int score(int a) { return a * 25; } }

@Service class Scorer {
    private final Map<String, Scoring> byName;              // Spring: bean name → bean
    Scorer(Map<String, Scoring> byName) { this.byName = byName; }
    int score(String type, int answer) { return byName.get(type).score(answer); }
}
record Admitted(String name) {}
// observer
@Component class Audit {
    @EventListener void on(Admitted e) { System.out.println("audit: " + e.name()); }
}

try (var ctx = new AnnotationConfigApplicationContext(Pain.class, Fall.class, Scorer.class, Audit.class)) {
    System.out.println(ctx.getBean(Scorer.class).score("FALL", 2) + " "
            + ctx.getBean(Scorer.class).score("PAIN", 7));
    ctx.publishEvent(new Admitted("Asha"));
    System.out.println("singleton per container: " + (ctx.getBean(Scorer.class) == ctx.getBean(Scorer.class)));
}
```
**Output**:
```
50 7
audit: Asha
singleton per container: true
```

### 6.2 Beyond the 23: MVC, Repository, DTO, Dependency Injection

These are not in the book, but you will be asked about them:

| Pattern | Idea | In your work |
|---|---|---|
| **MVC** | Model (data), View (presentation), Controller (receives the request) | Spring MVC; with REST, the JSON is the view |
| **Front Controller** | One entrance for all requests | `DispatcherServlet` |
| **Repository / DAO** | Hides the data access. DAO thinks in tables, a repository in business objects | Spring Data interfaces |
| **DTO** | An object only for transport | Request and response classes |
| **Dependency Injection** | An object gets what it needs instead of creating it | The whole of Spring |
| **Service layer** | Business logic between controller and repository | `@Service` classes |
| **Null Object** | An object that does nothing instead of `null` | `Collections.emptyList()` |
| **Circuit breaker, saga, outbox** | Patterns of distributed systems | Days 17 and 18 |

```
 Browser ──► DispatcherServlet ──► Controller ──► Service ──► Repository ──► Database
                (front controller)    (C of MVC)     │             │
                                                     ▼             ▼
                                       DTO ◄── mapping ──► Entity (M of MVC)
```

### 6.3 Drawings for the Whiteboard

"Please draw it" is a common request. These five drawings are enough. A hollow arrow (▲) means "implements", a simple arrow (→) means "has a reference to".

```
 STRATEGY                                         OBSERVER

 Context ──────► Strategy                         Subject ──────────► * Observer
                 + execute()                      + subscribe(o)        + update(event)
                  ▲       ▲                       + publish(event)       ▲        ▲
                  │       │                                              │        │
             StrategyA  StrategyB                                     AuditLog  BedPlan
```

```
 DECORATOR                                        PROXY

        Component ◄───────────┐                          Service
        + run()               │ inner                    + run()
         ▲      ▲             │                           ▲      ▲
         │      │             │                           │      │
   RealThing  Decorator ──────┘                    RealService ◄── Proxy
              + run(): before, inner.run(), after                  + run(): may I? then call
```

```
 TEMPLATE METHOD

 AbstractProcess
 + process()  { validate(); score(); save(); }     ← final: the frame
 # score()    ← abstract: the open step
      ▲               ▲
      │               │
 PainProcess    NutritionProcess
```

Decorator and proxy have the same drawing. So always say the intention as well: "it adds" or "it controls".

**How to draw in an interview**: first the interface in the middle, then the implementations below it, then the user on the left. Write only the one or two methods that matter. Explain while you draw.

---

## 7. Workshop: From `if`/`else` to Patterns

**The starting point.** This class works. But every new requirement makes it longer, and nobody dares to touch it:

```java
class BillingService {
    double bill(String type, double amount, boolean insured, boolean senior, String channel) {
        double result;
        if (type.equals("SURGERY")) result = amount + 500;
        else if (type.equals("LAB")) result = amount * 1.1;
        else if (type.equals("BED")) result = amount + 50;
        else throw new IllegalArgumentException(type);
        if (insured) result = result * 0.2;
        if (senior) result = result * 0.95;
        if (channel.equals("MAIL")) System.out.println("mail: " + result);
        else if (channel.equals("SMS")) System.out.println("sms: " + result);
        return result;
    }
}
new BillingService().bill("SURGERY", 1500, true, true, "MAIL");
```
**Output**:
```
mail: 380.0
```

**What is wrong?**

| Problem | Pattern |
|---|---|
| The price rule per type grows | **Strategy** |
| Discounts are combined in any way | **Decorator** (or a chain of functions) |
| Sending has nothing to do with calculating | **Observer** |
| Five parameters, two of them `boolean` | **Builder** or a parameter object |

**Step 0: tests.** Before changing anything, write down what the old code returns. Otherwise you do not know whether you broke something.

**The result:**

```java
interface Price { double of(double amount); }                                  // strategy for the type
enum Service implements Price {
    SURGERY(a -> a + 500), LAB(a -> a * 1.1), BED(a -> a + 50);
    private final Price rule;
    Service(Price rule) { this.rule = rule; }
    public double of(double a) { return rule.of(a); }
}
// decorators
record Insured(Price inner) implements Price { public double of(double a) { return inner.of(a) * 0.2; } }
record Senior(Price inner) implements Price { public double of(double a) { return inner.of(a) * 0.95; } }

record BillCreated(double amount) {}
class Billing {
    private final List<Consumer<BillCreated>> listeners;  // observer: it does not know mail or SMS
    Billing(List<Consumer<BillCreated>> listeners) { this.listeners = listeners; }
    double bill(Price price, double amount) {
        double result = price.of(amount);
        listeners.forEach(l -> l.accept(new BillCreated(result)));
        return result;
    }
}
class Old {
    static double bill(String t, double a, boolean ins, boolean sen) {
        double r = t.equals("SURGERY") ? a + 500 : t.equals("LAB") ? a * 1.1 : a + 50;
        if (ins) r *= 0.2;
        if (sen) r *= 0.95;
        return r;
    }
}

new Billing(List.of(b -> System.out.println("mail: " + b.amount()),
        b -> System.out.println("audit: " + b.amount())))
        .bill(new Senior(new Insured(Service.SURGERY)), 1500);

int equal = 0, all = 0;                                     // old and new must give the same results
for (Service s : Service.values()) for (boolean ins : new boolean[]{true, false}) for (boolean sen
        : new boolean[]{true, false}) {
    Price p = s; if (ins) p = new Insured(p); if (sen) p = new Senior(p);
    all++; if (Math.abs(p.of(1234) - Old.bill(s.name(), 1234, ins, sen)) < 1e-9) equal++;
}
System.out.println(equal + " of " + all + " combinations are equal to the old code");
```
**Output**:
```
mail: 380.0
audit: 380.0
12 of 12 combinations are equal to the old code
```

**What did we win?** A new service is one line in the enum. A new discount is one small record. A new way of sending is one listener. And each part can be tested alone.

**What did we pay?** More types, and the reader must know the patterns. For three types that never change, the old code would have been **good enough**. Say this in the interview, too: a pattern is an investment in expected change.

### 7.1 A Second Case: Sending Documents for Signature

**Requirement**: consent forms are signed over an external provider. The provider answers later with a callback, sometimes twice. In test systems nothing may be sent. The provider could change next year.

| Requirement | Pattern | Why |
|---|---|---|
| Hide the foreign API | **Adapter** | Its names and error codes stay in one class |
| Nothing is sent in test systems | **Strategy** (or a Null Object) | Chosen by a Spring profile |
| Repeat after a timeout | **Decorator** | Not mixed with the business logic |
| `SENT → SIGNED` or `DECLINED`, callback twice | **State** | A second "signed" changes nothing |
| Ward and archive want to know | **Observer** | The signature part does not know them |
| One simple method for the rest | **Facade** | `sign(document)` |

```java
interface SignatureProvider { String send(String document); }                   // OUR interface

class ForeignApi {
    int tries;
    Map<String, Object> createEnvelope(Map<String, Object> body) {
        if (++tries == 1) throw new IllegalStateException("504");
        return Map.of("envelopeId", "env-" + body.get("doc"));
    }
}
class ForeignAdapter implements SignatureProvider {                             // adapter
    private final ForeignApi api; ForeignAdapter(ForeignApi api) { this.api = api; }
    public String send(String document) {
        return (String) api.createEnvelope(Map.of("doc", document, "status", "sent")).get("envelopeId");
    }
}
record Retrying(SignatureProvider inner, int attempts) implements SignatureProvider {  // decorator
    public String send(String d) {
        for (int i = 1; ; i++) try {
            return inner.send(d);
        } catch (IllegalStateException e) {
            System.out.println("  attempt " + i + ": " + e.getMessage());
            if (i == attempts) throw e;
        }
    }
}
enum Status {                                               // state
    SENT {
        Status on(String event) {
            return event.equals("completed") ? SIGNED : event.equals("declined") ? DECLINED : this;
        }
    },
    SIGNED, DECLINED;
    Status on(String event) { return this; }                // final states ignore every further callback
}
class SignatureService {                                    // facade for the rest of the application
    private final SignatureProvider provider;
    private final Map<String, Status> open = new ConcurrentHashMap<>();
    private final List<BiConsumer<String, Status>> listeners = new ArrayList<>();
    SignatureService(SignatureProvider p) { provider = p; }
    void onChange(BiConsumer<String, Status> l) { listeners.add(l); }
    String sign(String document) { String id = provider.send(document); open.put(id, Status.SENT); return id; }
    void callback(String id, String event) {
        open.computeIfPresent(id, (k, old) -> {
            Status now = old.on(event);
            if (now != old) listeners.forEach(l -> l.accept(id, now));
            return now;
        });
    }
}
var service = new SignatureService(new Retrying(new ForeignAdapter(new ForeignApi()), 3));
service.onChange((id, s) -> System.out.println("  ward: " + id + " is " + s));
String id = service.sign("consent-7");
System.out.println("sent as " + id);
service.callback(id, "completed");
service.callback(id, "completed");                          // the duplicate
System.out.println("the test system needs one line: "
        + new SignatureService(d -> "test-" + d).sign("consent-7"));
```
**Output**:
```
  attempt 1: 504
sent as env-consent-7
  ward: env-consent-7 is SIGNED
the test system needs one line: test-consent-7
```

If you built a signature integration, this is a very good drawing for the whiteboard. Tell it **the way you really did it**, and mention afterwards what you would do differently today.

> [!IMPORTANT]
> Refactoring means changing the structure, not the behaviour. The order is always: tests first, then small steps, and after each step run the tests.

---

## 8. Practice — Solved

### 8.1 Five Singletons From Memory

**Task**: write eager, synchronized, double-checked, holder and enum. Here they are side by side, with a test that checks each of them with many threads:

```java
class S1 { private static final S1 I = new S1(); private S1() { } static S1 get() { return I; } }
class S2 {
    private static S2 i;
    private S2() { }
    static synchronized S2 get() { return i == null ? i = new S2() : i; }
}
class S3 {
    private static volatile S3 i; private S3() { }
    // the local variable saves one volatile read
    static S3 get() {
        S3 r = i;
        if (r == null) synchronized (S3.class) { r = i; if (r == null) i = r = new S3(); }
        return r;
    }
}
class S4 {
    private S4() { }
    private static class H { static final S4 I = new S4(); }
    static S4 get() { return H.I; }
}
enum S5 { I }

static int objects(Supplier<?> get) {
    Set<Object> found = Collections.synchronizedSet(Collections.newSetFromMap(new IdentityHashMap<>()));
    try (var pool = Executors.newFixedThreadPool(8)) {
        for (int k = 0; k < 500; k++) pool.submit(() -> found.add(get.get()));
    }
    return found.size();
}
System.out.println(objects(S1::get) + " " + objects(S2::get) + " " + objects(S3::get) + " "
        + objects(S4::get) + " " + objects(() -> S5.I));
```
**Output**:
```
1 1 1 1 1
```

**Checklist while writing**: private constructor? `static`? `volatile`? Second check **inside** the lock? Lock on the class and not on `this`?

### 8.2 Name the Pattern

| You see | Pattern | Reason |
|---|---|---|
| `JdbcTemplate` | Template method, as a callback | Connection, execution and closing are fixed; you provide SQL and `RowMapper` |
| `@Transactional` | Proxy | `BEGIN` and `COMMIT` around your method |
| `Comparator` | Strategy | The order can be exchanged |
| Servlet filters | Chain of responsibility | Each filter calls `chain.doFilter` or stops |
| `BufferedReader` | Decorator | Same interface, additionally a buffer |
| `Collections.unmodifiableList` | Decorator, some say protection proxy | Same interface, refuses changes |
| `Optional.empty()` | Static factory, close to a null object | No `null` |
| `EntityManager.getReference` | Virtual proxy | Loads only at the first access |

### 8.3 Write a Generic Cache as a Decorator

**Task**: a repository should get a cache without a change in its class.

```java
interface Repo<K, V> { V find(K key); }
class CachingRepo<K, V> implements Repo<K, V> {
    private final Repo<K, V> inner; private final Map<K, V> cache = new ConcurrentHashMap<>();
    CachingRepo(Repo<K, V> inner) { this.inner = inner; }
    public V find(K key) { return cache.computeIfAbsent(key, inner::find); }
}
Repo<Integer, String> db = id -> { System.out.println("  SELECT … WHERE id = " + id); return "Patient " + id; };
Repo<Integer, String> repo = new CachingRepo<>(db);
System.out.println(repo.find(7)); System.out.println(repo.find(7)); System.out.println(repo.find(8));
```
**Output**:
```
  SELECT … WHERE id = 7
Patient 7
Patient 7
  SELECT … WHERE id = 8
Patient 8
```

**Follow-up**: what is missing for production? Removing entries (after an update), a time limit, a maximum size, and several instances of the application. This is why one uses `@Cacheable` with Caffeine or Redis (Day 16).

### 8.4 Repair This Factory

**Task**: find the problems.

```java
class NotificationFactory {
    public Notification create(String type) {
        if (type == "MAIL") return new MailNotification();
        if (type == "SMS") return new SmsNotification();
        return null;
    }
}
```

| # | Problem | Better |
|---|---|---|
| 1 | `==` compares references | `equals`, or an enum as the parameter |
| 2 | `null` for an unknown type: the error appears much later | An exception that names the type |
| 3 | `String`: typing errors are found only at runtime | An enum |
| 4 | Each new type changes this class | A map, or beans collected by Spring |

```java
interface Notification { String send(String to); }
enum Channel {
    MAIL(() -> to -> "mail to " + to), SMS(() -> to -> "sms to " + to);
    private final Supplier<Notification> creator;
    Channel(Supplier<Notification> c) { creator = c; }
    Notification create() { return creator.get(); }         // a channel without a creator does not compile
}
System.out.println(Channel.valueOf("SMS").create().send("ward ICU"));
```
**Output**:
```
sms to ward ICU
```

### 8.5 Undo With a Memento: a Savepoint

**Task**: a booking consists of several steps. If the last one fails, only this one should be undone.

```java
class Booking {
    private Map<String, String> data = new LinkedHashMap<>();
    void set(String k, String v) { data.put(k, v); }
    Map<String, String> savepoint() { return Map.copyOf(data); }               // immutable copy = memento
    void rollbackTo(Map<String, String> s) { data = new LinkedHashMap<>(s); }
    boolean has(String k) { return data.containsKey(k); }
}
var b = new Booking();
b.set("room", "OR-2");
var save = b.savepoint();
try { b.set("surgeon", "Dr. Rao"); throw new IllegalStateException("surgeon is not available"); }
catch (IllegalStateException e) {
    b.rollbackTo(save);
    System.out.println(e.getMessage() + " → room kept: " + b.has("room") + ", surgeon kept: "
            + b.has("surgeon"));
}
```
**Output**:
```
surgeon is not available → room kept: true, surgeon kept: false
```

### 8.6 Which Pattern Would You Choose?

| Requirement | Pattern | Not |
|---|---|---|
| Export as PDF, CSV, Excel; more formats will come | Strategy, chosen by a factory | Inheritance per format and content |
| Every call to an external system must be logged and measured | Decorator, or AOP (proxy) | Copying the code into every client |
| A search with 12 optional filters | Builder | 12 constructors |
| After a discharge, billing, kitchen and archive must react | Observer | The discharge service calls all three |
| Requests go through validation, permission and limits | Chain of responsibility | One long method |
| Old SOAP service behind a new REST API | Adapter, facade | Passing the old classes through the whole code |
| An invoice is a draft, sent, paid or cancelled | State | Strings and `if`s everywhere |
| One configuration for the whole application | A Spring bean | `Config.getInstance()` in 80 classes |

### 8.7 Explain a Pattern in 60 Seconds

> **Interviewer**: "Which design patterns have you used?"
>
> "The one I used most consciously is **strategy**. *(problem)* We had different assessment types, and each one calculates its score in another way. With `if`/`else`, the service would have changed for every new type. *(idea)* So there is an interface with one method, and each type is one implementation. *(technique)* Spring injects all of them as a map, and the service chooses by the type. *(result)* A new type means one new class and one new test. Besides that, I use many patterns through Spring: `@Transactional` is a proxy, the security filters are a chain of responsibility."

One pattern with depth is worth more than ten names. Be ready for the follow-up question: "Show me how the map is filled."

### 8.8 How Many Patterns Are in One Request?

**Task**: follow `POST /admissions` through a Spring application and name the patterns.

| Step | Pattern |
|---|---|
| Security filters check the token | Chain of responsibility |
| `DispatcherServlet` receives the request | Front controller |
| It calls the controller through a `HandlerAdapter` | Adapter |
| JSON becomes a request object | DTO |
| The controller calls `admissionService`, really a CGLIB subclass | Proxy |
| The service has got its repository through the constructor | Dependency injection |
| `repository.save(…)` | Repository, and a dynamic proxy again |
| The patient of the admission is LAZY | Virtual proxy |
| `publisher.publishEvent(…)` | Observer |
| `ResponseEntity.created(uri).body(dto)` | Builder |

This list is an excellent answer to "Do you know patterns in Spring?", because it shows a connection and not a table learned by heart.

### 8.9 A Typed Event Bus

**Task**: listeners should only receive the types of events they are interested in, as in Spring.

```java
class Bus {
    private final Map<Class<?>, List<Consumer<Object>>> listeners = new LinkedHashMap<>();
    <T> void on(Class<T> type, Consumer<? super T> l) {
        listeners.computeIfAbsent(type, k -> new ArrayList<>()).add(e -> l.accept(type.cast(e)));
    }
    void publish(Object event) {
        listeners.forEach((type, list) -> { if (type.isInstance(event)) list.forEach(l -> l.accept(event)); });
    }
}
interface PatientEvent { String name(); }
record Admitted(String name, String ward) implements PatientEvent { }
record Discharged(String name) implements PatientEvent { }

var bus = new Bus();
bus.on(Admitted.class, e -> System.out.println("kitchen: meals for " + e.ward()));
bus.on(PatientEvent.class, e -> System.out.println("audit: " + e));                 // all subtypes, too
bus.publish(new Admitted("Asha", "ICU"));
bus.publish(new Discharged("Asha"));
```
**Output**:
```
kitchen: meals for ICU
audit: Admitted[name=Asha, ward=ICU]
audit: Discharged[name=Asha]
```

**Follow-up**: "And if a listener is slow?" Give the bus an `Executor`. Then the sender no longer waits, but it no longer notices errors either, and the order is not guaranteed.

### 8.10 A Queue of Commands With Retry

**Task**: jobs come in faster than they can be done, and some fail at the first attempt. Command plus a queue:

```java
interface Job { String name(); void run(int attempt); }
record Print(String name) implements Job { public void run(int attempt) { } }
record Upload(String name, int failsUntil) implements Job {
    public void run(int attempt) { if (attempt < failsUntil) throw new IllegalStateException("no connection"); }
}
class Worker {
    private record Entry(Job job, int attempt) {}
    private final Queue<Entry> queue = new ArrayDeque<>();
    final List<String> dead = new ArrayList<>();
    void submit(Job j) { queue.offer(new Entry(j, 1)); }
    void work() {
        while (!queue.isEmpty()) {
            Entry e = queue.poll();
            try {
                e.job().run(e.attempt());
                System.out.println("done " + e.job().name() + ", attempt " + e.attempt());
            }
            catch (RuntimeException x) {
                // at the back: it does not block the others
                if (e.attempt() < 3) queue.offer(new Entry(e.job(), e.attempt() + 1));
                else dead.add(e.job().name());
            }
        }
    }
}
var worker = new Worker();
worker.submit(new Upload("x-ray", 2));
worker.submit(new Upload("archive", 99));
worker.submit(new Print("label"));
worker.work();
System.out.println("given up: " + worker.dead);
```
**Output**:
```
done label, attempt 1
done x-ray, attempt 2
given up: [archive]
```

The worker does not know what a job does. This is the advantage of the command pattern. The list `dead` is a small dead letter queue (Day 18).

### 8.11 Patterns Make Testing Easy

**Task**: test a service without a database, without a mail server and without waiting. Every pattern that works with an interface allows a replacement:

```java
interface Mailer { void send(String to, String text); }  // adapter for the real mail server
interface Patients { Optional<String> mailOf(int id); }                              // repository
class Reminder {
    private final Patients patients; private final Mailer mailer;
    Reminder(Patients p, Mailer m) { patients = p; mailer = m; }
    boolean remind(int id) {
        return patients.mailOf(id).map(to -> {
            mailer.send(to, "Your appointment is tomorrow");
            return true;
        }).orElse(false);
    }
}
var sent = new ArrayList<String>();
var reminder = new Reminder(id -> id == 7
        ? Optional.of("asha@example.com") : Optional.empty(), (to, text) -> sent.add(to));
System.out.println(reminder.remind(7) + " " + reminder.remind(8) + " " + sent);
```
**Output**:
```
true false [asha@example.com]
```

If a class is difficult to test, this is usually a sign that it creates its dependencies itself.

### 8.12 The Next Question

An interviewer seldom stops after the first answer. These follow-up questions are typical:

| After you said | Comes | Short answer |
|---|---|---|
| Singleton | "How do you test a class that uses it?" | Inject it over the constructor |
| Singleton | "How many are there with three servers?" | Three. For one common value you need a database or Redis |
| Factory | "What do you do for an unknown type?" | An exception with the type and the known values |
| Builder | "Why not setters?" | The object would be changeable and incomplete for a while |
| Strategy | "Who chooses the strategy?" | A map by name, or `supports()` |
| Observer | "What if a listener throws an exception?" | In Spring, it goes to the sender and can roll back the transaction |
| Observer | "What if the application crashes after the commit?" | The event is lost. For important events: outbox (Day 18) |
| Proxy | "Why does it not work inside the same class?" | `this` is not the proxy |
| Decorator | "Does the order matter?" | Yes: logging outside or inside of the retry |
| Template method | "Why is the method `final`?" | So that no subclass changes the order of the steps |
| State | "Where do you store it?" | As an enum in the database, with a check at each change |
| Chain | "Who guarantees the order?" | `@Order`, or the position in the `SecurityFilterChain` |

---

## 9. Common Mistakes & Anti-Patterns

### Mistake 1: Patterns Everywhere

A factory for one class, an interface with exactly one implementation "for later". ✅ Start simply. Introduce the pattern when the second or third case appears (YAGNI, Day 22).

### Mistake 2: Double-Checked Locking Without `volatile`

Works on your computer and fails once a month in production. ✅ `volatile`, or better the holder class.

### Mistake 3: A Singleton With Changing State

```java
class CurrentUser { static final CurrentUser I = new CurrentUser(); String name; }
var errors = new java.util.concurrent.atomic.AtomicInteger();
try (var pool = Executors.newFixedThreadPool(4)) {
    for (int k = 0; k < 200; k++) {
        String me = "user" + k;
        pool.submit(() -> {
            CurrentUser.I.name = me;
            Thread.sleep(1);
            if (!me.equals(CurrentUser.I.name)) errors.incrementAndGet();
            return null;
        });
    }
}
System.out.println("requests that saw another user: " + (errors.get() > 0 ? "yes" : "no"));
```
**Output**:
```
requests that saw another user: yes
```

The same is true for fields in Spring beans. ✅ Pass values as parameters.

### Mistake 4: The `switch` Exists Three Times

A factory with a `switch`, a price calculation with the same `switch`, and a third one for the text. ✅ Move the behaviour into the types (strategy, enum with methods).

### Mistake 5: Confusing Decorator and Proxy

✅ Ask for the intention: does it **add** something, or does it **control** the access?

### Mistake 6: A God Class Called "Facade" or "Manager"

3,000 lines that can do everything. ✅ A facade only delegates. Several small facades are allowed.

### Mistake 7: Events for Everything

Nobody can say any more what happens after a click. ✅ Events for side effects that the sender does not need. A direct call if you need the result.

### Mistake 8: Builder Without a Check

```java
class Dose {
    final String drug;
    final int mg;
    Dose(B b) { drug = b.drug; mg = b.mg; }
    static class B {
        String drug;
        int mg;
        B drug(String d) { drug = d; return this; }
        Dose build() { return new Dose(this); }
    }
}
System.out.println("dose of " + new Dose.B().drug("Paracetamol").build().mg + " mg");
```
**Output**:
```
dose of 0 mg
```

The forgotten value silently became 0. ✅ `build()` checks required values.

### Mistake 9: A Shallow Copy Where a Deep One Is Needed

A changed copy also changes the original. ✅ Copy constructor, or immutable parts.

### Mistake 10: Saying a Pattern Name Without a Reason

"We used factory, builder, singleton, observer …" ✅ For each name: the problem, why this pattern, and what it cost.

---

## 10. Interview Questions & Answers

### Category A: Basics (7 Questions)

---

**Q1 🟢: What is a design pattern?**

**Answer**: A proven solution for a problem that occurs again and again, described with a name. It is not code but a plan. Its main advantages are a common language in the team and a structure that is easy to change.

---

**Q2 🟢: What are the three groups of the GoF patterns?**

**Answer**: Creational patterns are about creating objects, for example singleton and builder. Structural patterns put objects together, for example adapter and proxy. Behavioral patterns describe the cooperation, for example strategy and observer.

---

**Q3 🟡: What does "prefer composition over inheritance" mean?**

**Answer**: An object should contain a behaviour as a field and not inherit it. So it can be exchanged at runtime and in tests, and there is no tight connection to a superclass. Strategy, decorator and bridge are based on this.

---

**Q4 🟡: What is the difference between a design pattern and an architectural pattern?**

**Answer**: A design pattern solves a problem between a few classes, for example strategy. An architectural pattern describes the structure of the whole application, for example layers, MVC, microservices or event-driven architecture.

---

**Q5 🟢: What is the difference between aggregation and composition?**

**Answer**: In both cases, one object has another one. With aggregation, the part can exist alone, such as a doctor without a ward. With composition, it belongs to the whole and disappears with it, such as the lines of an order.

---

**Q6 🟡: When should you not use a pattern?**

**Answer**: If the problem does not exist yet. A pattern brings more classes and indirection. For two fixed cases, an `if` is easier to read. I introduce it when change is really expected or the same code appears for the third time.

---

**Q7 🟡: Which patterns have you used in your project?**

**Answer**: I name one or two with a problem and a result, for example strategy for different calculations, and then the patterns that come with Spring: proxy with `@Transactional`, chain of responsibility in the security filters, and builder for request objects.

### Category B: Creational Patterns (12 Questions)

---

**Q8 🟢: What is a singleton, and how do you write it?**

**Answer**: A class with exactly one object. It has a private constructor, a static field and a static access method. I use the holder class, because it is lazy and thread-safe without a lock, or an enum.

---

**Q9 🟡: Explain double-checked locking. Why `volatile`?**

**Answer**: The first check without a lock makes normal calls fast. The second one inside the lock prevents two objects. `volatile` forbids that the reference is visible before the constructor has finished. Without it, another thread could get a half-finished object.

---

**Q10 🟡: Why is the holder class thread-safe?**

**Answer**: The JVM initialises a class exactly once and locks it internally while doing so. The inner class is only loaded at the first call of `getInstance`. So we get lazy creation and safety for free.

---

**Q11 🔴: How can you break a singleton, and how do you prevent it?**

**Answer**: With reflection, deserialization, cloning, and several class loaders. Against the first: the constructor throws an exception if the object exists. Against the second: `readResolve`. Against the third: do not support `clone`. An enum is protected against reflection, serialization and cloning.

---

**Q12 🔴: What are the disadvantages of a singleton?**

**Answer**: It is a global state with hidden dependencies. Classes that call it directly are hard to test. It often mixes its task with the control of its own creation. With dependency injection, there is one object as well, but the classes do not know it.

---

**Q13 🟡: What is the difference between a GoF singleton and a Spring singleton?**

**Answer**: The GoF singleton is one object per class loader, enforced by the class itself. The Spring singleton is one object per bean definition and container. The class stays normal, so I can create a second one in a test.

---

**Q14 🟢: What is the factory pattern good for?**

**Answer**: The caller gets an object without knowing the concrete class. The decision is in one place, and new types do not change the callers. A static factory method also has a name and may return an existing object.

---

**Q15 🟡: What is the difference between factory method and abstract factory?**

**Answer**: A factory method creates one product, and subclasses decide which. An abstract factory is an object with several factory methods for a family of products that must fit together, for example all parts for one country.

---

**Q16 🟡: What is the difference between a factory and a builder?**

**Answer**: A factory decides **which** class is created, in one call. A builder decides **how** an object is put together, step by step, and usually always creates the same class.

---

**Q17 🟢: When do you use a builder?**

**Answer**: If an object has many or optional values. The code is readable, the values are checked in `build()`, and the finished object can be immutable. For two or three required values, a constructor or a record is enough.

---

**Q18 🟡: What do you have to watch out for with Lombok's `@Builder`?**

**Answer**: Default values need `@Builder.Default`, required values are not checked, and for JPA entities the constructors for `@NoArgsConstructor` and `@AllArgsConstructor` are needed as well. With inheritance I need `@SuperBuilder`.

---

**Q19 🟡: What is the prototype pattern? Shallow or deep copy?**

**Answer**: A new object is created by copying an existing one. A shallow copy shares the inner objects, a deep copy duplicates them, too. I prefer a copy constructor to `clone()`, because `Cloneable` has a poor design.

### Category C: Structural Patterns (11 Questions)

---

**Q20 🟢: What is an adapter? Give an example.**

**Answer**: It translates one interface into another one that the caller expects. Examples are `InputStreamReader`, which makes characters from bytes, `Arrays.asList`, and my own class around the client of a foreign API.

---

**Q21 🟡: Explain the decorator with Java I/O.**

**Answer**: `new BufferedReader(new InputStreamReader(new FileInputStream(f)))`: each layer wraps the one before it and adds an ability, such as decoding or buffering. The layers can be combined freely, and no subclass per combination is needed.

---

**Q22 🟡: What is the difference between a decorator and a proxy?**

**Answer**: Both have the same interface as the object inside. A decorator adds behaviour and is put together by the caller, also several times. A proxy controls the access, for example lazy loading or permissions, and the caller usually does not know about it.

---

**Q23 🟡: Where does Spring use the proxy pattern?**

**Answer**: For everything with AOP: `@Transactional`, `@Async`, `@Cacheable`, `@PreAuthorize`. Spring Data creates the implementation of repositories as a proxy. Hibernate uses proxies for LAZY relationships.

---

**Q24 🔴: Why does `@Transactional` not work if I call the method from the same class?**

**Answer**: The transaction is in the proxy around the bean. A call with `this` goes directly to the object inside and past the proxy. The solution is to move the method into another bean.

---

**Q25 🟡: What is the difference between a JDK dynamic proxy and CGLIB?**

**Answer**: The JDK proxy implements the interfaces of the target. CGLIB creates a subclass, so it also works without an interface, but not with `final` classes and methods. Spring Boot uses CGLIB by default.

---

**Q26 🟡: What is an object pool, and where do you use one?**

**Answer**: It keeps expensive objects, lends them and takes them back. The best-known example is the connection pool HikariCP, and thread pools follow the same idea. Normal Java objects do not need a pool, because the garbage collector is very fast.

---

**Q27 🟢: What is a facade?**

**Answer**: A class that offers one simple method for a complicated process with several classes. `JdbcTemplate` hides connections, statements and exceptions. In my applications, a service is a facade for the controller.

---

**Q28 🟡: What is the composite pattern?**

**Answer**: A tree in which leaves and groups have the same interface. A method on a group calls the same method on its children, for example the number of beds of a department. The caller does not distinguish between them.

---

**Q29 🔴: What is the bridge pattern? How is it different from the adapter?**

**Answer**: It separates two dimensions that change independently, for example kinds of messages and channels, so that not every combination needs its own class. It is planned from the beginning. An adapter is added later to connect interfaces that do not fit.

---

**Q30 🔴: Where does the JDK use the flyweight pattern?**

**Answer**: In the string pool and in the `Integer` cache from −128 to 127. Many places share the same object. The condition is that the shared part is immutable. What is different for each use stays outside.

### Category D: Behavioral Patterns (12 Questions)

---

**Q31 🟢: Explain the strategy pattern.**

**Answer**: Several algorithms have the same interface and can be exchanged. It replaces an `if`/`else` chain about types. `Comparator` is the best-known example. In Spring, I inject all implementations as a map and choose by the name.

---

**Q32 🟡: What is the difference between strategy and state?**

**Answer**: The structure is the same. A strategy is chosen from outside and does not know the others. States describe the life of an object, they know their successors and change by themselves.

---

**Q33 🟡: What is the difference between strategy and template method?**

**Answer**: Template method uses inheritance: the frame is fixed in the superclass, and single steps are overridden. Strategy uses composition and exchanges the whole algorithm, also at runtime. I prefer composition.

---

**Q34 🟢: What is the observer pattern, and where is it in Spring?**

**Answer**: One object informs all registered listeners about an event without knowing them. In Spring, I publish with `ApplicationEventPublisher` and receive with `@EventListener`. By default it is synchronous. After a commit, I use `@TransactionalEventListener`.

---

**Q35 🟡: What is the chain of responsibility?**

**Answer**: A request goes through a row of handlers. Each one can handle it, stop it or pass it on. The security filters in Spring work in this way. The order is important: first authentication, then authorization.

---

**Q36 🔴: How do you choose the right strategy if a simple name is not enough?**

**Answer**: Each strategy gets a method `supports(request)`. The service takes the first one that agrees, in a fixed order with `@Order`, and the last one is a default. Spring MVC does the same with `HandlerMapping` and `HandlerAdapter`.

---

**Q37 🟡: What is the command pattern?**

**Answer**: A request becomes an object. So it can be stored, put into a queue, repeated or undone. `Runnable` is the simplest example, and the thread pool is the queue of the commands.

---

**Q38 🟡: Where is the template method pattern in Spring?**

**Answer**: Classic with inheritance in `OncePerRequestFilter`, where I only write `doFilterInternal`. `JdbcTemplate` and `TransactionTemplate` have the same idea, but the variable step comes as a lambda.

---

**Q39 🟡: Why does a collection need an iterator?**

**Answer**: The caller can go through all elements without knowing whether there is an array, a list or a tree inside. If a class implements `Iterable`, it can be used in the `for-each` loop.

---

**Q40 🔴: What is the mediator pattern?**

**Answer**: Objects do not talk to each other directly but only through a centre. So n·(n−1) connections become n. An example is the `DispatcherServlet`, or the orchestrator of a saga. The danger is that the centre knows too much.

---

**Q41 🔴: What is the difference between memento and command for "undo"?**

**Answer**: A memento stores the earlier state and simply puts it back. A command stores the action and must know its opposite. Mementos are simple but need memory, commands are small but need more logic.

---

**Q42 🔴: What does the visitor pattern solve, and what replaces it in modern Java?**

**Answer**: It adds operations to a fixed set of classes without changing them, with a method per class and `accept`. Since Java 21, a sealed interface with a pattern-matching `switch` does the same with less code, and the compiler checks that no type is missing.

### Category E: Situations (5 Questions)

---

**Q43 🟡: You find a method with 15 `if`/`else` branches about a type. What do you do?**

**Answer**: First I write tests for the current behaviour. Then I check whether the branches really differ by type and whether more will come. If yes, I move each branch into a strategy, chosen by a map. If it is only a mapping from a value to a text, a map or an enum is enough.

---

**Q44 🟡: How would you add logging and timing to all service calls?**

**Answer**: With a proxy, in Spring as an aspect with `@Around`. The services do not change. For a single client class, I would write a decorator. For metrics, Micrometer with `@Timed` already exists.

---

**Q45 🔴: A new payment provider must be added every few months. How do you design this?**

**Answer**: One interface of our own, `PaymentGateway`, one adapter per provider, and a selection by configuration or by a map. Repeating and circuit breaking are around it as decorators or with Resilience4j. The business code only knows the interface, and there is one common test for all adapters.

---

**Q46 🟡: Which pattern is behind `Collections.unmodifiableList`?**

**Answer**: A decorator with the same interface that refuses changes. Because it controls access, one can also call it a protection proxy. It is important that it is only a view: changes of the original list are visible.

---

**Q47 🔴: Is a pattern with inheritance still modern?**

**Answer**: Many patterns became shorter with lambdas: strategy, command, template method and observer often need only a functional interface. The idea remains, only the number of classes shrinks. For steps with their own state or several methods, classes are still better.

### Category F: Predict the Output (10 Questions)

---

**Q48 🔴: Predict the output — a singleton and its static field:**
```java
class Counter {
    private static final Counter INSTANCE = new Counter();
    private static int start = 10;
    private int value;
    private Counter() { value = start; }
    static int value() { return INSTANCE.value; }
}
System.out.println(Counter.value());
```
**Answer**:
```
0
```

Static fields are initialised from top to bottom. When the constructor runs, `start` still has its default value 0. If the two lines were exchanged, the result would be 10.

---

**Q49 🟡: Predict the output — the order of decorators:**
```java
UnaryOperator<String> trim = String::trim, star = s -> "*" + s + "*";
System.out.println(star.andThen(trim).apply(" a ") + "|" + star.compose(trim).apply(" a ") + "|");
```
**Answer**:
```
* a *|*a*|
```

`andThen`: first the stars, so the spaces are inside and `trim` finds nothing. `compose`: first `trim`, then the stars.

---

**Q50 🔴: Predict the output — self-invocation with a proxy:**
```java
interface Svc { void a(); void b(); }
class Impl implements Svc {
    public void a() { System.out.print("a "); b(); }
    public void b() { System.out.print("b "); }
}
Impl target = new Impl();
Svc proxy = (Svc) Proxy.newProxyInstance(Svc.class.getClassLoader(), new Class<?>[]{Svc.class},
        (p, m, params) -> {
    System.out.print("[");
    m.invoke(target, params);
    System.out.print("] ");
    return null;
});
proxy.a(); proxy.b();
System.out.println();
```
**Answer**:
```
[a b ] [b ] 
```

`b()` inside of `a()` is a call on `this`, so there are no brackets around it. This is exactly the `@Transactional` trap.

---

**Q51 🟡: Predict the output — a builder that is used twice:**
```java
class B {
    private final List<String> items = new ArrayList<>();
    B add(String s) { items.add(s); return this; }
    List<String> build() { return items; }
}
var b = new B().add("x");
var first = b.build();
var second = b.add("y").build();
System.out.println(first + " " + second);
```
**Answer**:
```
[x, y] [x, y]
```

`build()` returns the internal list instead of a copy, so both results are the same object. `List.copyOf(items)` solves it.

---

**Q52 🟡: Predict the output — a shallow clone:**
```java
int[][] a = {{1, 2}, {3, 4}};
int[][] b = a.clone();
b[0][0] = 99;
b[1] = new int[]{7, 7};
System.out.println(Arrays.deepToString(a));
```
**Answer**:
```
[[99, 2], [3, 4]]
```

`clone()` copies only the outer array. The first row is shared, so 99 is visible. The second assignment changes only the copy.

---

**Q53 🟡: Predict the output — template method and constructor:**
```java
abstract class Base { Base() { System.out.print(name() + " "); } abstract String name(); }
class Child extends Base { private String n = "child"; String name() { return n; } }
System.out.println(new Child().name());
```
**Answer**:
```
null child
```

The constructor of the superclass calls the overridden method **before** the field of the subclass is initialised. Never call open steps in a constructor.

---

**Q54 🔴: Predict the output — a listener that removes itself:**
```java
var plain = new ArrayList<Runnable>(); var safe = new CopyOnWriteArrayList<Runnable>();
for (var list : List.of(plain, safe)) {
    list.add(new Runnable() { public void run() { list.remove(this); } });
    list.add(() -> System.out.print("second "));
    list.add(() -> System.out.print("third "));
    try {
        for (Runnable r : list) r.run();
        System.out.println("ok");
    } catch (ConcurrentModificationException e) { System.out.println(e.getClass().getSimpleName()); }
}
```
**Answer**:
```
ConcurrentModificationException
second third ok
```

An `ArrayList` notices the change at the next step of the loop. `CopyOnWriteArrayList` goes through an old copy. That is why it is the usual list for observers.

---

**Q55 🟡: Predict the output — a chain without passing on:**
```java
interface H { String handle(int x); }
H last = x -> "last " + x;
H middle = x -> x > 10 ? "stop" : last.handle(x + 1);
H first = x -> middle.handle(x * 2);
System.out.println(first.handle(3) + ", " + first.handle(6));
```
**Answer**:
```
last 7, stop
```

3 becomes 6, then 7. 6 becomes 12, and the middle handler stops the chain.

---

**Q56 🔴: Predict the output — enum and strategy:**
```java
enum Op implements IntBinaryOperator {
    ADD("+") { public int applyAsInt(int a, int b) { return a + b; } },
    SUB("-") { public int applyAsInt(int a, int b) { return a - b; } };
    final String s; Op(String s) { this.s = s; }
}
System.out.println(Op.SUB.applyAsInt(5, 3) + " " + Op.ADD.s + " " + (Op.ADD.getClass() == Op.class) + " "
        + (Op.ADD.getDeclaringClass() == Op.class));
```
**Answer**:
```
2 + false true
```

A constant with its own body is an object of an anonymous **subclass**. So `getClass()` is not `Op`, but `getDeclaringClass()` is.

---

**Q57 🟡: Predict the output — flyweight:**
```java
Integer a = 127, b = 127, c = 128, d = 128;
String s = "hi", t = new String("hi");
System.out.println((a == b) + " " + (c == d) + " " + (s == t) + " " + (s == t.intern()));
```
**Answer**:
```
true false false true
```

Shared objects exist only inside the cache and the pool. Compare with `equals`.

---

> [!TIP]
> **Day 21 Completion Checklist** ✅
> - [ ] Can name the three groups with their 23 patterns
> - [ ] Can write five singletons and explain `volatile`
> - [ ] Know four ways to break a singleton
> - [ ] Can explain the difference between a GoF and a Spring singleton
> - [ ] Can explain factory method, abstract factory and simple factory
> - [ ] Can write a builder with a check and an immutable result
> - [ ] Can explain shallow and deep copy
> - [ ] Can compare adapter, decorator, proxy and facade
> - [ ] Can explain `@Transactional` and self-invocation with the proxy pattern
> - [ ] Can write strategy with a map, also in Spring
> - [ ] Can write observer and name the Spring classes for it
> - [ ] Can compare strategy, state and template method
> - [ ] Can explain chain of responsibility with the security filters
> - [ ] Know one example from the JDK for each important pattern
> - [ ] Can turn an `if`/`else` chain into patterns, and say when not to
> - [ ] Can explain one pattern from a project in 60 seconds
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 22)**: SOLID and System Design — five principles with good and bad code, caching, load balancing, sharding, rate limiting, a URL shortener, a parking lot, and dynamic programming 🚀
