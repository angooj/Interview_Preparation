# 📘 Day 10 — Java 9–21 Features, Serialization, I/O & NIO, Reflection & Annotations

**Duration**: ~4 hours
**Goal**: Name and use the features added after Java 8, and master the "infrastructure" topics that frameworks are built on: serialization, files, reflection, annotations and reference types.

---

## 📑 Table of Contents

1. [The Java Release Map](#1-the-java-release-map)
2. [Java 9 Features](#2-java-9-features)
   - 2.1 Modules (JPMS)
   - 2.2 Immutable Collection Factories
   - 2.3 Private Interface Methods & try-with-resources
   - 2.4 Stream, Optional and Process Additions
   - 2.5 JShell
3. [Java 10 and 11](#3-java-10-and-11)
   - 3.1 `var` — Where It Works and Where It Does Not
   - 3.2 String and Files Additions
   - 3.3 The HttpClient API
4. [Java 12 to 17](#4-java-12-to-17)
   - 4.1 Switch Expressions
   - 4.2 Text Blocks
   - 4.3 Records
   - 4.4 Pattern Matching for `instanceof`
   - 4.5 Sealed Classes
   - 4.6 Helpful NullPointerExceptions
   - 4.7 Smaller Additions
5. [Java 21](#5-java-21)
   - 5.1 Pattern Matching for `switch`
   - 5.2 Record Patterns
   - 5.3 Sequenced Collections
   - 5.4 Virtual Threads
   - 5.5 Migrating a Project From Java 8 to 17 or 21
   - 5.6 One Problem, Three Java Versions
   - 5.7 Java 22 to 25 in Brief
6. [Serialization](#6-serialization)
   - 6.1 The Basics · 6.2 serialVersionUID · 6.3 Inheritance · 6.4 Customising
   - 6.5 Externalizable · 6.6 Proxy Pattern · 6.7 Security · 6.8 Shared References and Cycles
7. [I/O Streams](#7-io-streams)
   - 7.1 The Two Families · 7.2 Buffering and Decorator · 7.3 Copying a Stream
   - 7.4 Closing Resources and Suppressed Exceptions · 7.5 Scanner, PrintWriter, Data Streams
8. [NIO — Path, Files, Channels](#8-nio--path-files-channels)
   - 8.1 io vs nio · 8.2 Path and Files · 8.3 Channels and Buffers · 8.4 Workshop: CSV Import
9. [Reflection](#9-reflection)
   - 9.1 The Class Object · 9.2 Inspecting and Invoking · 9.3 Frameworks · 9.4 The Cost
   - 9.5 Generics and Records Through Reflection
10. [Annotations](#10-annotations)
   - 10.1 Built-in and Meta · 10.2 A Custom Annotation · 10.3 Repeatable and Inherited · 10.4 Workshop: A Mini Test Runner
11. [Reference Types](#11-reference-types)
   - 11.1 The Four Strengths · 11.2 WeakHashMap · 11.3 Cleaner · 11.4 Three Caches Compared
12. [Practice — Solved](#12-practice--solved)
13. [Common Mistakes & Anti-Patterns (10)](#13-common-mistakes--anti-patterns)
14. [Interview Questions & Answers (60+)](#14-interview-questions--answers)

---

## 1. The Java Release Map

Since Java 9 there is a new release every **six months**. Only some are **LTS** (Long-Term Support), and those are what companies use.

```
 8 (LTS)      9    10    11 (LTS)    12 ... 16    17 (LTS)    18 ... 20    21 (LTS)    22 ... 24    25 (LTS)
 2014        2017  2018  2018                     2021                     2023                     2025
 lambdas   modules  var  HttpClient  records,     sealed                   virtual
 streams                 single-file switch expr, classes                  threads,
                         run         text blocks                           pattern switch
```

| Version | Headline features to name |
|---|---|
| **9** | Modules, `List.of()`, private interface methods, JShell, G1 as default GC |
| **10** | `var` for local variables |
| **11** | `String.isBlank/strip/repeat/lines`, `Files.readString`, `HttpClient`, run a `.java` file directly; Java EE modules removed |
| **14** | `switch` expressions (final), helpful NullPointerExceptions |
| **15** | Text blocks (final) |
| **16** | Records (final), pattern matching for `instanceof` (final), `Stream.toList()` |
| **17** | Sealed classes (final), strong encapsulation of JDK internals |
| **21** | Virtual threads, pattern matching for `switch`, record patterns, sequenced collections |
| **25** | Compact source files and instance `main` methods, scoped values |

> [!TIP]
> **"Which Java version do you use, and what is new in 17?"** is close to a guaranteed question. If your project is on Java 8, say so without apology, then show that you follow the platform: "We run Java 8 in production. I have used records, switch expressions and text blocks in Java 17 on my own, and Spring Boot 3 requires 17 anyway." Never claim production use you cannot defend.

---

## 2. Java 9 Features

### 2.1 Modules (JPMS)

> A **module** is a named group of packages that states what it **needs** (`requires`) and what it **offers** (`exports`). The descriptor is `module-info.java` in the source root.

```java
module com.hospital.billing {
    requires java.sql;                          // needs this module
    requires transitive com.hospital.common;    // and so does everyone who uses me
    exports com.hospital.billing.api;           // public to other modules
    exports com.hospital.billing.spi to com.hospital.admin;   // only to this module
    opens com.hospital.billing.model;           // allows deep reflection (Hibernate, Jackson)
    uses com.hospital.billing.api.TaxRule;      // service lookup
    provides com.hospital.billing.api.TaxRule with com.hospital.billing.GstRule;
}
```

**What problem does it solve?** On the classpath, `public` means public to the whole world. A library cannot say "this package is internal". And a missing JAR is noticed only when a class is first needed, as a `NoClassDefFoundError`.

| | Classpath | Module path |
|---|---|---|
| Encapsulation | `public` is visible to all | Only **exported** packages are visible |
| Missing dependency | Fails at runtime, sometimes hours later | Fails at **startup** |
| Same package in two JARs | Silently uses the first one found | Error |
| JDK size | The whole runtime | `jlink` builds a small custom runtime |

| Directive | Meaning |
|---|---|
| `requires` | Depends on a module |
| `requires transitive` | …and passes that dependency on |
| `exports` | Compile-time and runtime access to public types |
| `opens` | Runtime **reflection** access, including private members |
| `uses` / `provides … with` | Service loading |

`java.base` (with `java.lang`, `java.util` and so on) is required automatically.

> [!NOTE]
> **Be honest about adoption.** Most Spring applications still run on the classpath and never write a `module-info.java`. Where you do meet modules is after upgrading: errors such as `InaccessibleObjectException: … module java.base does not "opens java.lang"`. That is strong encapsulation, enforced since Java 16/17. The fix is to upgrade the library. The temporary workaround is `--add-opens java.base/java.lang=ALL-UNNAMED`.

### 2.2 Immutable Collection Factories

```java
List<String> wards = List.of("ICU", "OPD");
Set<Integer> beds = Set.of(1, 2, 3);
Map<String, Integer> floor = Map.of("ICU", 2, "OPD", 0);
Map<String, Integer> many = Map.ofEntries(Map.entry("ER", 1), Map.entry("LAB", 3));
System.out.println(wards + " " + beds.size() + " " + floor.get("ICU") + " " + many.get("LAB"));
wards.add("ER");
```
**Output**:
```
[ICU, OPD] 3 2 3
Exception: java.lang.UnsupportedOperationException
```

| Property | `List.of()` | `Arrays.asList()` | `Collections.unmodifiableList()` |
|---|---|---|---|
| `add` / `remove` | ❌ | ❌ | ❌ |
| `set` | ❌ | ✅ | ❌ |
| Allows `null` | ❌ NPE | ✅ | Depends on the source |
| Independent of the source | ✅ | ❌ Writes through to the array | ❌ A view |

**Three surprises with these factories:**

```java
try { Set.of("a", "b", "a"); } catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
try { List.of(1, 2).contains(null); } catch (NullPointerException e) { System.out.println("contains(null) throws NPE"); }

List<String> source = new ArrayList<>(List.of("x"));
List<String> copy = List.copyOf(source), view = Collections.unmodifiableList(source);
source.add("y");
System.out.println(copy + " " + view);
```
**Output**:
```
duplicate element: a
contains(null) throws NPE
[x] [x, y]
```

`List.copyOf` takes a snapshot, `unmodifiableList` is a window onto the original. And `Map.of` accepts at most ten pairs; beyond that use `Map.ofEntries`.

The iteration order of `Set.of` and `Map.of` is deliberately randomised **per JVM run**, so that nobody writes code that depends on it.

### 2.3 Private Interface Methods & try-with-resources

Private interface methods share code between default methods (Day 9, §3.2). The second change removes a small annoyance:

```java
// Java 7 and 8: the resource must be declared inside the parentheses
void before(BufferedReader reader) throws IOException {
    try (BufferedReader r = reader) { System.out.println(r.readLine()); }
}
// Java 9: an existing variable is enough if it is effectively final
void after(BufferedReader reader) throws IOException {
    try (reader) { System.out.println(reader.readLine()); }
}
before(new BufferedReader(new StringReader("line 1")));
after(new BufferedReader(new StringReader("line 2")));
```
**Output**:
```
line 1
line 2
```

### 2.4 Stream, Optional and Process Additions

```java
System.out.println(Stream.of(1, 2, 5, 3, 1).takeWhile(n -> n < 4).toList());
System.out.println(Stream.of(1, 2, 5, 3, 1).dropWhile(n -> n < 4).toList());
System.out.println(Stream.ofNullable(null).count());
System.out.println(Stream.iterate(1, n -> n < 50, n -> n * 3).toList());
System.out.println(Optional.empty().or(() -> Optional.of("backup")).get());
System.out.println(ProcessHandle.current().isAlive());
```
**Output**:
```
[1, 2]
[5, 3, 1]
0
[1, 3, 9, 27]
backup
true
```

### 2.5 JShell

A **REPL** (Read-Eval-Print Loop): type Java and see the result, with no class and no `main`.

```
$ jshell
jshell> int x = 5
x ==> 5
jshell> Stream.of(1,2,3).map(n -> n * x).toList()
$2 ==> [5, 10, 15]
jshell> /exit
```

It is ideal for checking "predict the output" questions while you study.

---

## 3. Java 10 and 11

### 3.1 `var` — Where It Works and Where It Does Not

`var` asks the compiler to infer the type of a **local variable** from its initialiser.

```java
var name = "Amit";                               // String
var patients = new HashMap<String, List<Integer>>();   // no repeated generic type
patients.put(name, List.of(1, 2));
for (var e : patients.entrySet()) {              // Map.Entry<String, List<Integer>>
    var visits = e.getValue();
    System.out.println(e.getKey() + " " + visits.size());
}
```
**Output**:
```
Amit 2
```

> [!IMPORTANT]
> **`var` is not dynamic typing.** The type is fixed at **compile time**: after `var x = 5;`, the line `x = "five";` does not compile. The bytecode is identical to writing the type yourself. Comparing it to JavaScript's `var` is the wrong answer interviewers wait for.

| ✅ Allowed | ❌ Not allowed |
|---|---|
| Local variables with an initialiser | Fields |
| `for` and for-each variables | Method parameters and return types |
| try-with-resources variables | `var x;` (no initialiser) |
| Lambda parameters (Java 11) | `var x = null;` |
| | `var f = () -> 1;` (a lambda needs a target type) |
| | `var a = {1, 2};` (array initialiser without `new`) |
| | `var a = 1, b = 2;` (several variables) |

In lambdas, `(var a, var b) -> a + b` means the same as `(a, b) -> a + b`. The only reason to write it is an annotation: `(@NonNull var a, var b) -> …`.

`var` is a **reserved type name**, not a keyword, so an old variable called `var` still compiles.

**Two surprises:**

```java
var list = new ArrayList<>();        // no type argument: this is ArrayList<Object>
list.add("text");
list.add(42);
System.out.println(list);

var number = 10 / 4;                 // int division, inferred as int
var price = 10 / 4.0;
System.out.println(number + " " + price);
```
**Output**:
```
[text, 42]
2 2.5
```

**When to use it**: when the right-hand side already shows the type (`var out = new ByteArrayOutputStream()`). Avoid it when it does not (`var result = service.process(data)`), because the reader has to guess.

### 3.2 String and Files Additions

```java
System.out.println("  ".isBlank() + " " + "  ".isEmpty());
System.out.println("[" + "  x ".strip() + "] " + "ab".repeat(3));
System.out.println("a\nb\nc".lines().map(String::toUpperCase).toList());
System.out.println("%s is %d".formatted("Amit", 28));                        // Java 15

Path tmp = Files.createTempFile("notes", ".txt");
Files.writeString(tmp, "first\nsecond");
System.out.println(Files.readString(tmp).length() + " " + Files.readAllLines(tmp));
Files.delete(tmp);

System.out.println(Stream.of("a", " ", "b").filter(Predicate.not(String::isBlank)).count());
```
**Output**:
```
true false
[x] ababab
[A, B, C]
Amit is 28
12 [first, second]
2
```

| Method | Since | Difference from the old way |
|---|---|---|
| `strip()` | 11 | Unicode-aware; `trim()` removes only characters up to U+0020 |
| `isBlank()` | 11 | `true` for whitespace only; `isEmpty()` needs length 0 |
| `lines()` | 11 | Handles `\n`, `\r` and `\r\n` |
| `repeat(n)` | 11 | |
| `Files.readString`, `writeString` | 11 | One line instead of a reader loop; UTF-8 |

**Java 11 also runs a source file directly**: `java Hello.java`, no `javac` step. And it **removed** the Java EE modules (JAXB, JAX-WS), so projects upgrading from 8 must add `jakarta.xml.bind-api` as a normal dependency.

### 3.3 The HttpClient API

```java
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(5))
    .build();                                    // reuse one client: it holds a connection pool

HttpRequest request = HttpRequest.newBuilder(URI.create("https://api.example.com/envelopes/42"))
    .header("Accept", "application/json")
    .timeout(Duration.ofSeconds(10))
    .GET()
    .build();

// Synchronous
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.statusCode());

// Asynchronous: returns a CompletableFuture (Day 7)
client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
    .thenApply(HttpResponse::body)
    .thenAccept(this::process);
```

| | `HttpURLConnection` | `HttpClient` (11) | `RestTemplate` / `RestClient` / `WebClient` |
|---|---|---|---|
| HTTP/2 | ❌ | ✅ | Depends on the engine |
| Async | ❌ | ✅ `CompletableFuture` | `WebClient` |
| JSON mapping | Manual | Manual | ✅ Automatic |
| Use when | Never in new code | No framework available | In Spring applications |

Note that `HttpClient` does **not** throw for a 404 or 500: check `statusCode()` yourself.

---

## 4. Java 12 to 17

### 4.1 Switch Expressions

```java
enum Day { MON, TUE, SAT, SUN }

// Old statement: falls through if you forget break
String kind(Day d) {
    String r;
    switch (d) {
        case SAT:
        case SUN: r = "weekend"; break;
        default:  r = "weekday";
    }
    return r;
}

// New expression: a value, no fall-through
String kindNew(Day d) {
    return switch (d) {
        case SAT, SUN -> "weekend";
        case MON -> {
            String mood = "slow";
            yield "weekday (" + mood + " start)";       // yield gives the value of a block
        }
        case TUE -> "weekday";
    };                                                   // no default: all constants are covered
}
System.out.println(kind(Day.SUN) + ", " + kindNew(Day.SUN) + ", " + kindNew(Day.MON));
```
**Output**:
```
weekend, weekend, weekday (slow start)
```

| | Old `switch` statement | `switch` expression |
|---|---|---|
| Produces a value | ❌ | ✅ |
| Fall-through | ✅ Default behaviour, needs `break` | ❌ None with `->` |
| Several labels | `case A: case B:` | `case A, B ->` |
| Must cover all cases | ❌ | ✅ **Exhaustive**, or a compile error |
| Value from a block | — | `yield` |

**Exhaustiveness is the real benefit.** Leave out `default` for an enum, and when someone adds a constant, every switch that forgot it stops compiling. With a `default` branch the new constant would be handled wrongly in silence.

### 4.2 Text Blocks

```java
String json = """
    {
      "name": "Amit",
      "ward": "ICU"
    }
    """;
System.out.print(json);

String oneLine = """
    SELECT id, name \
    FROM patients \
    WHERE ward = ?""";
System.out.println(oneLine);
```
**Output**:
```
{
  "name": "Amit",
  "ward": "ICU"
}
SELECT id, name FROM patients WHERE ward = ?
```

- The opening `"""` must be followed by a line break
- Common leading spaces are removed; the **leftmost** line (including the closing `"""`) sets the margin
- `\` at the end of a line joins it with the next one; `\s` keeps a trailing space
- Quotes need no escaping
- It is an ordinary `String` constant and goes into the string pool

Best use: SQL, JSON and HTML in tests and `@Query` annotations.

### 4.3 Records

> A **record** is a class that is a transparent carrier for immutable data. You state the components; the compiler writes the rest.

```java
record Patient(String mrn, String name, int age) { }

Patient a = new Patient("P1", "Amit", 28), b = new Patient("P1", "Amit", 28);
System.out.println(a);
System.out.println(a.equals(b) + " " + (a == b) + " " + (a.hashCode() == b.hashCode()));
System.out.println(a.name());                    // accessor: name(), not getName()
```
**Output**:
```
Patient[mrn=P1, name=Amit, age=28]
true false true
Amit
```

One line gives you: private final fields, a constructor, accessors, `equals`, `hashCode` and `toString`.

**Validation with a compact constructor, plus extra methods:**

```java
record Admission(String mrn, LocalDate in, LocalDate out, List<String> tags) {
    static int created = 0;                              // static fields are allowed

    public Admission {                                   // compact constructor: no parameter list
        Objects.requireNonNull(mrn, "mrn");
        if (out.isBefore(in)) throw new IllegalArgumentException("discharge before admission");
        tags = List.copyOf(tags);                        // defensive copy: reassign the PARAMETER
        created++;
    }
    Admission(String mrn, LocalDate day) { this(mrn, day, day, List.of()); }   // must delegate
    long nights() { return ChronoUnit.DAYS.between(in, out); }
}
var adm = new Admission("P1", LocalDate.of(2024, 3, 1), LocalDate.of(2024, 3, 5), List.of("vip"));
System.out.println(adm.nights() + " " + new Admission("P2", LocalDate.of(2024, 3, 1)).nights() + " " + Admission.created);
new Admission("P3", LocalDate.of(2024, 3, 5), LocalDate.of(2024, 3, 1), List.of());
```
**Output**:
```
4 0 2
Exception: java.lang.IllegalArgumentException: discharge before admission
```

| A record can | A record cannot |
|---|---|
| Implement interfaces | Extend a class (it already extends `java.lang.Record`) |
| Have static fields and methods | Have extra **instance** fields |
| Have instance methods | Be extended: it is `final` |
| Be generic, nested, or local to a method | Have setters: fields are `final` |
| Override the accessors and `equals` | Be `abstract` |

> [!CAUTION]
> **Records are only shallowly immutable.** `record Team(List<String> members)` stores the reference it is given. If the caller keeps the list, they can still change it. Copy it in the compact constructor with `List.copyOf`.

```java
record Team(List<String> members) { }
List<String> l = new ArrayList<>(List.of("Asha"));
Team t = new Team(l);
l.add("Intruder");
System.out.println(t);
```
**Output**:
```
Team[members=[Asha, Intruder]]
```

**Record vs Lombok `@Data` / `@Value` vs JPA entity**

| | Record | Lombok `@Value` | Lombok `@Data` |
|---|---|---|---|
| Mutable | ❌ | ❌ | ✅ |
| Needs a library | ❌ | ✅ | ✅ |
| Accessor name | `name()` | `getName()` | `getName()` |
| JPA **entity** | ❌ | ❌ | ✅ (with care) |
| DTO, projection, map key | ✅ Ideal | ✅ | ⚠️ Mutable key |

Records cannot be JPA entities, because Hibernate needs a no-argument constructor, non-final fields and a class it can subclass for lazy proxies. They are excellent for DTOs and query projections.

> [!TIP]
> **From Your Project**: Your Healthcare request and response DTOs (`PatientDto`, `ErrorResponse(int status, String message, LocalDateTime timestamp)`) would each be one line as records. MapStruct supports them. On Java 8 the same classes need Lombok or 40 lines each.

### 4.4 Pattern Matching for `instanceof`

```java
Object o = "Healthcare";

// Before Java 16: test, cast, assign
if (o instanceof String) {
    String s = (String) o;
    System.out.println(s.length());
}
// Now: test and bind in one step
if (o instanceof String s && s.length() > 5) {
    System.out.println(s.toUpperCase());
}
```
**Output**:
```
10
HEALTHCARE
```

The variable exists only where the test is known to be true. That is called **flow scoping**, and it also works with an early return:

```java
static String describe(Object o) {
    if (!(o instanceof Integer n)) return "not a number";
    return n > 100 ? "big" : "small";              // n is in scope here
}
System.out.println(describe("x") + ", " + describe(500));
```
**Output**:
```
not a number, big
```

`o instanceof String s || s.length() > 5` does not compile: with `||`, `s` may not have been bound.

**A cleaner `equals`:**

```java
class Bed {
    final int no; Bed(int no) { this.no = no; }
    @Override public boolean equals(Object o) { return o instanceof Bed b && b.no == no; }
    @Override public int hashCode() { return Integer.hashCode(no); }
}
System.out.println(new Bed(4).equals(new Bed(4)) + " " + new Bed(4).equals(null));
```
**Output**:
```
true false
```

### 4.5 Sealed Classes

> A **sealed** type names exactly which classes may extend or implement it.

```java
sealed interface Payment permits Cash, Card, Insurance { }
record Cash(double amount) implements Payment { }
record Card(double amount, String last4) implements Payment { }
non-sealed class Insurance implements Payment { }       // open again: anyone may extend it
```

```
                Payment  (sealed)
        ┌──────────┼──────────────┐
      Cash       Card         Insurance (non-sealed)
     record     record             │
     (final)    (final)      any subclass allowed
```

| Each permitted subclass must be | Meaning |
|---|---|
| `final` (records are) | The hierarchy ends here |
| `sealed` | Restricted again, with its own `permits` |
| `non-sealed` | Open to everyone |

Permitted subclasses must be in the same package (or the same module). If all are in the **same source file**, `permits` can be left out.

**Why use it?** `final` means nobody may extend and a normal class means everybody may. Sealed is the middle: *only these*. The compiler then knows the full list and can check a `switch` for completeness (§5.1).

### 4.6 Helpful NullPointerExceptions

```java
class Address { String city; }
class Person { Address address; }
Person p = new Person();
System.out.println(p.address.city);
```
**Output**:
```
Exception: java.lang.NullPointerException: Cannot read field "city" because "p.address" is null
```

Since Java 14 the message states exactly which part was null. On Java 8 you got only a line number, and with `a.b.c.d` on one line you had to guess.

### 4.7 Smaller Additions

```java
// mapMulti (16): like flatMap without creating a stream per element
System.out.println(Stream.of(1, 2, 3).<Integer>mapMulti((n, out) -> { if (n != 2) { out.accept(n); out.accept(n * 10); } }).toList());

// teeing (12): two collectors in one pass
String avg = Stream.of(4, 8, 6).collect(Collectors.teeing(
    Collectors.summingInt(n -> n), Collectors.counting(), (sum, n) -> sum + "/" + n));
System.out.println(avg);

// Compact number format (12), String.transform (12), indent (12)
System.out.println(NumberFormat.getCompactNumberInstance(Locale.US, NumberFormat.Style.SHORT).format(12_500));
String tag = "icu".transform(s -> s + "-" + s.length());
System.out.println(tag);

// Local records, enums and interfaces inside a method (16)
record Pair(String k, int v) { }
System.out.println(Stream.of("a", "bbb").map(s -> new Pair(s, s.length())).max(Comparator.comparingInt(Pair::v)).get());

// Collectors.toUnmodifiableList (10) and Stream.toList (16)
System.out.println(Stream.of(1, 2).collect(Collectors.toUnmodifiableList()).equals(Stream.of(1, 2).toList()));
```
**Output**:
```
[1, 10, 3, 30]
18/3
12K
icu-3
Pair[k=bbb, v=3]
true
```

**Removed: Nashorn.** Java 8 brought *Nashorn*, an engine that runs JavaScript inside the JVM (`new ScriptEngineManager().getEngineByName("nashorn")`). It was deprecated in 11 and **removed in 15**. Whoever still needs it uses GraalVM JavaScript or the separate Nashorn library. On Java 21, the call simply returns `null`:

```java
System.out.println(new javax.script.ScriptEngineManager().getEngineByName("nashorn"));
```
**Output**:
```
null
```

| Preview, incubator, final | What it means |
|---|---|
| **Preview** | Complete but may change; needs `--enable-preview`. Never use it in production |
| **Incubator** | An experimental API in a `jdk.incubator` module |
| **Final** | Permanent |

This explains why sources disagree about "which version has records": preview in 14 and 15, final in **16**. Always quote the final version. String templates are the warning example: they were a preview feature in 21 and 22 and were then withdrawn.

---

## 5. Java 21

### 5.1 Pattern Matching for `switch`

```java
static String format(Object o) {
    return switch (o) {
        case null                  -> "nothing";            // no NPE if null is handled
        case Integer i when i > 99 -> "large number " + i;  // a guard
        case Integer i             -> "number " + i;
        case String s              -> "text of length " + s.length();
        case int[] arr             -> "array of " + arr.length;
        default                    -> o.getClass().getSimpleName();
    };
}
for (Object x : new Object[]{500, 7, "ward", new int[3], null, 2.5}) System.out.println(format(x));
```
**Output**:
```
large number 500
number 7
text of length 4
array of 3
nothing
Double
```

**Order matters.** `case Integer i` placed before `case Integer i when i > 99` is a compile error: "this case label is dominated by a preceding case label".

Without a `case null`, a `null` value still throws `NullPointerException`, exactly as in the old `switch`. A `default` branch does **not** catch null.

### 5.2 Record Patterns

Take a record apart directly in the pattern. Together with sealed types you need no `default`:

```java
sealed interface Shape permits Circle, Rect { }
record Circle(double r) implements Shape { }
record Point(int x, int y) { }
record Rect(Point topLeft, Point bottomRight) implements Shape { }

static double area(Shape s) {
    return switch (s) {
        case Circle(double r) -> Math.round(Math.PI * r * r * 100) / 100.0;
        case Rect(Point(var x1, var y1), Point(var x2, var y2)) -> Math.abs(x2 - x1) * Math.abs(y2 - y1);
    };                                    // exhaustive: Shape is sealed
}
System.out.println(area(new Circle(1)) + " " + area(new Rect(new Point(0, 0), new Point(4, 3))));
```
**Output**:
```
3.14 12.0
```

If someone adds `record Triangle(...) implements Shape`, this method stops compiling until it is handled. With `if/else instanceof` chains you would find out in production.

**Is this better than polymorphism?** They solve opposite problems. Use a method on the type (`shape.area()`) when new **types** are added often. Use a sealed type with `switch` when the set of types is stable and new **operations** are added often.

### 5.3 Sequenced Collections

Before Java 21, getting the last element looked different for every collection. Now there is one interface for everything with a defined order.

```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
System.out.println(list.getFirst() + " " + list.getLast() + " " + list.reversed());
list.addFirst(0);
System.out.println(list.removeLast() + " " + list);

LinkedHashSet<String> set = new LinkedHashSet<>(List.of("a", "b", "c"));
System.out.println(set.getLast() + " " + set.reversed());

LinkedHashMap<String, Integer> map = new LinkedHashMap<>(Map.of("x", 1));
map.putLast("y", 2);
System.out.println(map.firstEntry() + " " + map.lastEntry() + " " + map.reversed());
```
**Output**:
```
1 3 [3, 2, 1]
3 [0, 1, 2]
c [c, b, a]
x=1 y=2 {y=2, x=1}
```

| Last element of | Before | Java 21 |
|---|---|---|
| `List` | `list.get(list.size() - 1)` | `list.getLast()` |
| `Deque` | `deque.getLast()` | `deque.getLast()` |
| `SortedSet` | `set.last()` | `set.getLast()` |
| `LinkedHashSet` | Iterate over everything | `set.getLast()` |

```
        Collection                    Map
            ▲                          ▲
   SequencedCollection            SequencedMap
      ▲           ▲                 ▲       ▲
    List        Deque        LinkedHashMap  SortedMap
      SequencedSet ◄── LinkedHashSet, SortedSet

HashSet and HashMap are NOT sequenced: they have no defined order.
```

`reversed()` returns a **view**, not a copy. `getFirst()` on an empty list throws `NoSuchElementException`.

### 5.4 Virtual Threads

A recap from Day 7: threads managed by the JVM instead of the operating system, cheap enough to have one per request.

```java
try (var pool = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<Integer>> results = new ArrayList<>();
    for (int i = 0; i < 1000; i++) {
        int n = i;
        results.add(pool.submit(() -> { Thread.sleep(50); return n; }));
    }
    int sum = 0;
    for (var f : results) sum += f.get();
    System.out.println(sum);
}
```
**Output**:
```
499500
```

A thousand tasks that each sleep 50 ms finish in roughly 50 ms and not in 50 seconds, because a sleeping virtual thread releases its carrier thread. They help **I/O-bound** work, not CPU-bound work. In Spring Boot 3.2+: `spring.threads.virtual.enabled=true`.

> [!CAUTION]
> **Do not pool virtual threads**, and do not use a pool size to limit concurrency. Use a `Semaphore` for limits. On Java 21, blocking inside a `synchronized` block **pins** the carrier thread; `ReentrantLock` avoids that, and Java 24 largely removed the problem.

### 5.5 Migrating a Project From Java 8 to 17 or 21

| Problem you will meet | Cause | Fix |
|---|---|---|
| `NoClassDefFoundError: javax/xml/bind/JAXBException` | Java EE modules removed in 11 | Add the JAXB dependency |
| `InaccessibleObjectException` | Strong encapsulation (16/17) | Upgrade the library; `--add-opens` for now |
| Old Lombok, Mockito or ByteBuddy crashes | They use JDK internals | Upgrade them **first** |
| `javax.*` imports do not compile | Spring Boot 3 uses `jakarta.*` | Migrate the package names (OpenRewrite can do it) |
| Unknown JVM option: the application does not start | CMS and PermGen flags were removed | Clean up the startup script |
| Different order from `HashSet` in tests | Tests relied on an unspecified order | Fix the tests |
| Default charset changed | UTF-8 everywhere since Java 18 | Always name the charset explicitly |

**A sensible order**: upgrade build tools and libraries on Java 8 → run on 11 → 17 → then Spring Boot 3 → 21. One step at a time, with the test suite green after each.

### 5.6 One Problem, Three Java Versions

The same small task, calculating a bill from different kinds of items, shows how the language changed. This is a strong answer to "why should we upgrade?".

**Java 8** — classes with boilerplate, and `instanceof` chains:

```java
interface Item { }
class Room implements Item {
    private final int nights; private final double rate;
    Room(int n, double r) { nights = n; rate = r; }
    int getNights() { return nights; }
    double getRate() { return rate; }
    // equals, hashCode, toString: 25 more lines
}
class Medicine implements Item {
    private final double price; private final int qty;
    Medicine(double p, int q) { price = p; qty = q; }
    double getPrice() { return price; }
    int getQty() { return qty; }
}
double total8(List<Item> items) {
    double sum = 0;
    for (Item i : items) {
        if (i instanceof Room) {
            Room r = (Room) i;
            sum += r.getNights() * r.getRate();
        } else if (i instanceof Medicine) {
            Medicine m = (Medicine) i;
            sum += m.getPrice() * m.getQty();
        }                                   // a new Item type is silently charged 0
    }
    return sum;
}
System.out.println(total8(List.of(new Room(2, 2500), new Medicine(40, 5))));
```
**Output**:
```
5200.0
```

**Java 17** — records and a sealed interface remove the boilerplate:

```java
sealed interface Item permits Room, Medicine { }
record Room(int nights, double rate) implements Item { }
record Medicine(double price, int qty) implements Item { }

double total17(List<Item> items) {
    double sum = 0;
    for (Item i : items) {
        if (i instanceof Room r) sum += r.nights() * r.rate();
        else if (i instanceof Medicine m) sum += m.price() * m.qty();
    }
    return sum;
}
System.out.println(total17(List.of(new Room(2, 2500), new Medicine(40, 5))));
```
**Output**:
```
5200.0
```

**Java 21** — record patterns, and the compiler checks completeness:

```java
sealed interface Item permits Room, Medicine, Scan { }
record Room(int nights, double rate) implements Item { }
record Medicine(double price, int qty) implements Item { }
record Scan(String type) implements Item { }

double price(Item item) {
    return switch (item) {
        case Room(int nights, double rate) -> nights * rate;
        case Medicine(double price, int qty) -> price * qty;
        case Scan(String type) when type.equals("MRI") -> 6000;
        case Scan s -> 1500;
    };                                      // remove a case and this no longer compiles
}
System.out.println(Stream.of(new Room(2, 2500), new Medicine(40, 5), new Scan("MRI"))
    .mapToDouble(i -> price(i)).sum());
```
**Output**:
```
11200.0
```

| | Java 8 | Java 17 | Java 21 |
|---|---|---|---|
| Lines for the data classes | About 60 with `equals` and the rest | 3 | 4 |
| Casts | By hand | None | None |
| Forgotten type | Silent bug: charged 0 | Silent bug | **Compile error** |

The last row is the argument that convinces a team lead: the compiler finds a billing bug that a test might miss.

### 5.7 Java 22 to 25 in Brief

Java 25 is the LTS version after 21. The examples in this section were run on **Java 25**; they do not compile on 21.

| Version | Final since then | In one sentence |
|---|---|---|
| **22** | Unnamed variables `_` | A name for "I do not need this" |
| **24** | Stream gatherers | Write your own intermediate operations, for example windows |
| **24** | Virtual threads and `synchronized` | Blocking in a `synchronized` block no longer pins the carrier thread |
| **25** | Compact source files, instance `main` | A program without a class around it |
| **25** | Module import declarations | `import module java.base;` |
| **25** | Flexible constructor bodies | Statements **before** `super(…)` |
| **25** | Scoped values | A safer relative of `ThreadLocal` for many virtual threads |
| **25** | Compact object headers | Smaller objects; switched on with a JVM option |

Still a preview in 25: *structured concurrency* and primitive types in patterns. Do not present them as finished.

**A complete file `Bed.java`**, started with `java Bed.java`:

```java
void main() {                                              // no class, no public static, no String[]
    var beds = List.of("ICU-1", "ICU-2", "ER-1");          // java.util is imported automatically here
    IO.println("beds: " + beds.size());
}
```
**Output**:
```
beds: 3
```

**Underscore, module import and gatherers:**

```java
import module java.base;                                    // 25: all packages of the module at once

record Visit(String name, String ward, int bill) { }

void main() {
    var visits = List.of(new Visit("Asha", "ICU", 900), new Visit("Ravi", "ER", 300),
            new Visit("Mia", "ICU", 500));

    int count = 0;
    for (Visit _ : visits) count++;                         // 22: "_" for a variable that nobody needs
    IO.println(count);

    Object o = visits.getFirst();
    if (o instanceof Visit(var name, _, _)) IO.println(name);
    try { Integer.parseInt("x"); } catch (NumberFormatException _) { IO.println("not a number"); }

    // 24: own intermediate steps
    IO.println(Stream.of(1, 2, 3, 4, 5).gather(Gatherers.windowFixed(2)).toList());
    IO.println(Stream.of(1, 2, 3, 4).gather(Gatherers.windowSliding(3)).toList());
}
```
**Output**:
```
3
Asha
not a number
[[1, 2], [3, 4], [5]]
[[1, 2, 3], [2, 3, 4]]
```

**Check before `super()`**: until now, the check had to be hidden in a static helper method, or it only came after the superclass had already done its work.

```java
class Person { Person(String name) { IO.println("created: " + name); } }
class Patient extends Person {
    Patient(String name) {
        // before super()
        if (name == null || name.isBlank()) throw new IllegalArgumentException("name is missing");
        super(name.strip());
    }
}
void main() {
    new Patient("  Asha ");
    try { new Patient(" "); } catch (IllegalArgumentException e) { IO.println(e.getMessage()); }
}
```
**Output**:
```
created: Asha
name is missing
```

**Scoped values** are set for one block and cannot be changed inside. After the block they are gone, so nobody can forget `remove()`:

```java
static final ScopedValue<String> USER = ScopedValue.newInstance();
void save() { IO.println("saved by " + USER.get()); }
void main() {
    ScopedValue.where(USER, "asha").run(() -> {
        save();
        ScopedValue.where(USER, "system").run(this::save);   // only inside this block
        save();
    });
    IO.println("outside: " + USER.isBound());
}
```
**Output**:
```
saved by asha
saved by system
saved by asha
outside: false
```

> **Interviewer**: Would you move from 21 to 25?
>
> **You**: Yes, but without hurry. Both are LTS versions. The step from 21 to 25 is small compared with the one from 8 to 17. First I would check whether our build tool and libraries support 25, then run the tests, and only later use the new language features.

---

## 6. Serialization

> **Serialization** turns an object, and everything it refers to, into bytes. **Deserialization** rebuilds the object from those bytes.

```
 Object graph in memory                    byte stream                       new object graph
 ┌─────────┐   ┌─────────┐   writeObject   ┌──────────────┐   readObject   ┌─────────┐   ┌─────────┐
 │ Patient │──►│ Address │ ──────────────► │ AC ED 00 05… │ ─────────────► │ Patient │──►│ Address │
 └─────────┘   └─────────┘                 └──────────────┘                └─────────┘   └─────────┘
                                         file, socket, session,          constructor NOT called
                                         cache
```

### 6.1 The Basics

```java
class Address implements Serializable {
    String city;
    Address(String city) { this.city = city; }
}
class Patient implements Serializable {
    private static final long serialVersionUID = 1L;
    static String hospital = "City Hospital";
    String name;
    transient String password;                 // not written
    transient int age;                         // not written
    Address address;                           // must be Serializable too

    Patient(String name, String password, int age, Address a) {
        System.out.println("constructor");
        this.name = name; this.password = password; this.age = age; this.address = a;
    }
}
byte[] write(Object o) throws IOException {
    var bytes = new ByteArrayOutputStream();
    try (var out = new ObjectOutputStream(bytes)) { out.writeObject(o); }
    return bytes.toByteArray();
}
Object read(byte[] b) throws Exception {
    try (var in = new ObjectInputStream(new ByteArrayInputStream(b))) { return in.readObject(); }
}

Patient original = new Patient("Amit", "s3cret", 28, new Address("Pune"));
Patient copy = (Patient) read(write(original));
System.out.println(copy.name + " " + copy.password + " " + copy.age + " " + copy.address.city);
System.out.println(copy == original);
```
**Output**:
```
constructor
Amit null 0 Pune
false
```

Three facts to read from this output:
1. "constructor" is printed **once**: deserialization does not call the constructor of a `Serializable` class
2. `transient` fields come back as **default values**: `null`, `0`, `false`
3. The result is a **new object**: a deep copy

| Field | Serialized? |
|---|---|
| Ordinary instance field | ✅ |
| `transient` | ❌ Default value after reading |
| `static` | ❌ Belongs to the class, not the object |
| Field of a non-serializable type | 💥 `NotSerializableException` |

`Serializable` is a **marker interface**: it has no methods. It only tells the JVM that you permit this.

```java
class Engine { }
class Car implements Serializable { Engine engine = new Engine(); }
new ObjectOutputStream(new ByteArrayOutputStream()).writeObject(new Car());
```
**Output**:
```
Exception: java.io.NotSerializableException: Engine
```

### 6.2 serialVersionUID

A version number for the class, written into the stream and checked when reading.

```
Written with class v1 (UID = 1)  ──► read with class v2 (UID = 1)  ✅ new fields get defaults
Written with class v1 (UID = 1)  ──► read with class v2 (UID = 2)  💥 InvalidClassException
No UID declared                  ──► the compiler-dependent default is calculated from the
                                     class details: ANY small change breaks old data
```

| Change to the class (same UID) | Result |
|---|---|
| Add a field | ✅ Compatible: default value for old data |
| Remove a field | ✅ Compatible: the old value is ignored |
| Change the type of a field | ❌ `InvalidClassException` |
| Rename a field | ⚠️ Treated as remove + add: the data is silently lost |
| Change `static`/`transient` to a normal field | Like adding a field |

**Seeing the failure.** Changing the constant needs a second version of the class, so this demo changes the version number inside the **stream** instead. The effect is the same:

```java
class Bed implements Serializable { private static final long serialVersionUID = 1L; int no = 12; }

var bos = new ByteArrayOutputStream();
new ObjectOutputStream(bos).writeObject(new Bed());
byte[] b = bos.toByteArray();

int nameLength = ((b[6] & 0xFF) << 8) | (b[7] & 0xFF);     // header: magic, version, two tags, then the class name
b[8 + nameLength + 7] = 2;                                 // last byte of the 8-byte serialVersionUID: 1 → 2
new ObjectInputStream(new ByteArrayInputStream(b)).readObject();
```
**Output**:
```
Exception: java.io.InvalidClassException: Bed; local class incompatible: stream classdesc serialVersionUID = 2, local class serialVersionUID = 1
```

**Rule**: always declare `private static final long serialVersionUID = 1L;` and change it only when you deliberately want to reject old data.

### 6.3 Inheritance

```java
class Person {                                 // NOT Serializable
    String name = "default";
    Person() { System.out.println("Person()"); }
}
class Doctor extends Person implements Serializable {
    String dept;
    Doctor(String n, String d) { name = n; dept = d; }
}
var bytes = new ByteArrayOutputStream();
new ObjectOutputStream(bytes).writeObject(new Doctor("Rao", "ICU"));
System.out.println("-- reading --");
Doctor d = (Doctor) new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray())).readObject();
System.out.println(d.name + " " + d.dept);
```
**Output**:
```
Person()
-- reading --
Person()
default ICU
```

| Parent | Child | What happens |
|---|---|---|
| `Serializable` | Anything | The child is serializable automatically |
| **Not** `Serializable` | `Serializable` | The parent's **no-arg constructor runs** on reading; its fields are not restored |
| Not `Serializable`, no accessible no-arg constructor | `Serializable` | `InvalidClassException` when **reading** |

To forbid serialization in a child of a serializable parent, declare `writeObject` and `readObject` and throw `NotSerializableException`.

### 6.4 Customising — `writeObject`, `readObject`, `readResolve`

```java
class Account implements Serializable {
    private static final long serialVersionUID = 1L;
    String user;
    transient String pin;
    Account(String u, String p) { user = u; pin = p; }

    private void writeObject(ObjectOutputStream out) throws IOException {
        out.defaultWriteObject();                                      // the normal fields
        out.writeObject(new StringBuilder(pin).reverse().toString());  // demo only: this is NOT encryption
    }
    private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
        in.defaultReadObject();
        pin = new StringBuilder((String) in.readObject()).reverse().toString();
        if (user == null) throw new InvalidObjectException("user is required");   // validate!
    }
}
var bos = new ByteArrayOutputStream();
new ObjectOutputStream(bos).writeObject(new Account("asha", "1234"));
Account a = (Account) new ObjectInputStream(new ByteArrayInputStream(bos.toByteArray())).readObject();
System.out.println(a.user + " " + a.pin);
```
**Output**:
```
asha 1234
```

The methods must be `private` with exactly these signatures. The JVM finds them by reflection. Read in the **same order** you wrote.

**`readResolve` protects a singleton.** Without it, deserialization creates a second instance:

```java
class Broken implements Serializable { static final Broken INSTANCE = new Broken(); }
class Safe implements Serializable {
    static final Safe INSTANCE = new Safe();
    private Object readResolve() { return INSTANCE; }       // replaces the object just read
}
Object copy(Object o) throws Exception {
    var b = new ByteArrayOutputStream();
    new ObjectOutputStream(b).writeObject(o);
    return new ObjectInputStream(new ByteArrayInputStream(b.toByteArray())).readObject();
}
System.out.println(copy(Broken.INSTANCE) == Broken.INSTANCE);
System.out.println(copy(Safe.INSTANCE) == Safe.INSTANCE);
System.out.println(copy(Thread.State.NEW) == Thread.State.NEW);
```
**Output**:
```
false
true
true
```

An **enum** is safe without any code: only its name is written. That is one of the reasons for the enum singleton (Day 3).

### 6.5 Externalizable

You write everything yourself.

```java
public class Bed implements Externalizable {
    int number; String ward;
    public Bed() { System.out.println("no-arg constructor"); }       // required, and must be public
    public Bed(int n, String w) { number = n; ward = w; }

    public void writeExternal(ObjectOutput out) throws IOException { out.writeInt(number); out.writeUTF(ward); }
    public void readExternal(ObjectInput in) throws IOException { number = in.readInt(); ward = in.readUTF(); }
}
var b = new ByteArrayOutputStream();
new ObjectOutputStream(b).writeObject(new Bed(12, "ICU"));
Bed bed = (Bed) new ObjectInputStream(new ByteArrayInputStream(b.toByteArray())).readObject();
System.out.println(bed.number + " " + bed.ward);
```
**Output**:
```
no-arg constructor
12 ICU
```

| | `Serializable` | `Externalizable` |
|---|---|---|
| Methods to implement | None (marker) | `writeExternal`, `readExternal` |
| Who controls the format | The JVM | You |
| Constructor on reading | Not called | **Public no-arg constructor called** |
| `transient` | Respected | Irrelevant: only what you write is stored |
| Speed and size | Slower, larger | Faster, smaller |
| Effort when fields change | None | Update both methods |

### 6.6 The Serialization Proxy Pattern

The most robust approach (Effective Java, Item 90): serialize a small, simple stand-in and rebuild the real object through its **constructor**, so that validation always runs.

```java
class Stay implements Serializable {
    private final LocalDate in, out;
    Stay(LocalDate in, LocalDate out) {
        if (out.isBefore(in)) throw new IllegalArgumentException("bad range");
        this.in = in; this.out = out;
    }
    public String toString() { return in + ".." + out; }

    private Object writeReplace() { return new Proxy(in, out); }          // write the proxy instead
    private void readObject(ObjectInputStream s) throws InvalidObjectException {
        throw new InvalidObjectException("proxy required");               // block forged streams
    }
    private static class Proxy implements Serializable {
        private final LocalDate in, out;
        Proxy(LocalDate i, LocalDate o) { in = i; out = o; }
        private Object readResolve() { return new Stay(in, out); }        // validation runs here
    }
}
var buf = new ByteArrayOutputStream();
new ObjectOutputStream(buf).writeObject(new Stay(LocalDate.of(2024, 3, 1), LocalDate.of(2024, 3, 5)));
System.out.println(new ObjectInputStream(new ByteArrayInputStream(buf.toByteArray())).readObject());
```
**Output**:
```
2024-03-01..2024-03-05
```

**Records do this for you**: a record is always deserialized through its canonical constructor, so its checks cannot be bypassed.

### 6.7 Security, and What to Use Instead

> [!CAUTION]
> **Never deserialize untrusted data with `ObjectInputStream`.** The bytes decide which classes are created. With the right library on the classpath, a crafted stream can execute code *before* your cast is reached. This class of bug caused serious incidents in many Java products.

| Protection | How |
|---|---|
| Avoid it | Use JSON, Protocol Buffers or Avro for data exchange |
| Filter classes | `ObjectInputFilter` (Java 9+): an allow-list |
| Keep secrets out | `transient` for passwords and tokens |

| Format | Readable | Other languages | Schema | Typical use |
|---|---|---|---|---|
| Java serialization | ❌ | ❌ | The class itself | Legacy sessions, RMI |
| **JSON** (Jackson) | ✅ | ✅ | Optional | REST APIs |
| Protocol Buffers / Avro | ❌ | ✅ | Required | gRPC, Kafka |

> [!TIP]
> **From Your Project**: Healthcare sends JSON through Jackson, not Java serialization. `@JsonIgnore` plays the role of `transient` there. The two are independent: a password field needs `@JsonProperty(access = WRITE_ONLY)` for the API, whatever its `transient` setting. Where Java serialization still appears is in HTTP sessions stored outside the JVM and in some cache setups: objects placed there must be `Serializable`.

### 6.8 Shared References and Cycles

What happens if two objects point to the same third one, or to each other?

```java
class Node implements Serializable { String name; Node friend; Node(String n) { name = n; } }

Node a = new Node("a"), b = new Node("b");
a.friend = b;
b.friend = a;                                     // a cycle
var bos = new ByteArrayOutputStream();
var out = new ObjectOutputStream(bos);
out.writeObject(a);
a.name = "changed";
out.writeObject(a);                               // the SAME object, written again
out.flush();

var in = new ObjectInputStream(new ByteArrayInputStream(bos.toByteArray()));
Node first = (Node) in.readObject(), second = (Node) in.readObject();
System.out.println(first.friend.friend == first);
System.out.println(first == second);
System.out.println(second.name);
```
**Output**:
```
true
true
a
```

- Every object gets a **handle** in the stream. Meeting it again writes only the handle, so cycles are not endless and shared references stay shared.
- The consequence in the last line surprises people: the second `writeObject` wrote only a handle, so the change to `name` was **lost**. Call `out.reset()` before writing a modified object again. This also releases memory: a long-lived `ObjectOutputStream` keeps a reference to everything it has written.

JSON has no handles: Jackson runs into `StackOverflowError`, or reports infinite recursion, for a bidirectional JPA relation. Solve it with DTOs, or `@JsonManagedReference` / `@JsonBackReference`.

---

## 7. I/O Streams

### 7.1 The Two Families

```
                       java.io
        ┌─────────────────┴──────────────────┐
   BYTE streams                         CHARACTER streams
   8-bit, any data                      16-bit char, text only
   ┌──────┴────────┐                    ┌──────┴──────┐
 InputStream   OutputStream           Reader        Writer
   │               │                    │             │
 FileInputStream FileOutputStream     FileReader    FileWriter
 BufferedInputStream                  BufferedReader BufferedWriter
               BufferedOutputStream
 DataInput…      DataOutput…          StringReader  PrintWriter
 ObjectInput…    ObjectOutput…        InputStreamReader ◄── bridge from bytes
```

| | Byte streams | Character streams |
|---|---|---|
| Base types | `InputStream` / `OutputStream` | `Reader` / `Writer` |
| Unit | `byte` | `char` |
| Use for | Images, PDF, ZIP, network | Text |
| Encoding | None | **Always involved** |

**Bridge classes** `InputStreamReader` and `OutputStreamWriter` convert between them, and this is where the encoding is chosen:

```java
byte[] utf8 = "₹500 é".getBytes(StandardCharsets.UTF_8);
System.out.println(utf8.length + " bytes for " + "₹500 é".length() + " chars");

try (var r = new BufferedReader(new InputStreamReader(new ByteArrayInputStream(utf8), StandardCharsets.UTF_8))) {
    System.out.println("right: " + r.readLine());
}
try (var r = new BufferedReader(new InputStreamReader(new ByteArrayInputStream(utf8), StandardCharsets.ISO_8859_1))) {
    System.out.println("wrong charset gives " + r.readLine().length() + " chars");
}
```
**Output**:
```
9 bytes for 6 chars
right: ₹500 é
wrong charset gives 9 chars
```

> [!CAUTION]
> **Always name the charset.** Before Java 18, `new FileReader(file)` used the operating system's default: correct on a Linux server, garbled on a Windows laptop. Since Java 18 the default is UTF-8 everywhere. Being explicit works in every version.

### 7.2 Buffering and the Decorator Pattern

```java
try (BufferedReader in = new BufferedReader(          // adds readLine() and a buffer
         new InputStreamReader(                       // adds decoding
             new FileInputStream("patients.csv"),     // reads bytes from disk
             StandardCharsets.UTF_8))) {
    String line;
    while ((line = in.readLine()) != null) {
        process(line);
    }
}
```

Each wrapper adds one ability and has the same interface: this is the **Decorator pattern**, and java.io is the standard example to give.

**Why buffer?** Without a buffer each `read()` is a system call. With one, 8 KB is fetched at a time.

```java
Path f = Files.createTempFile("io", ".bin");
Files.write(f, new byte[300_000]);

long unbuffered, buffered;
int n = 0;
try (InputStream in = new FileInputStream(f.toFile())) {
    long t = System.nanoTime(); while (in.read() != -1) n++; unbuffered = System.nanoTime() - t;
}
try (InputStream in = new BufferedInputStream(new FileInputStream(f.toFile()))) {
    long t = System.nanoTime(); while (in.read() != -1) n++; buffered = System.nanoTime() - t;
}
Files.delete(f);
System.out.println(n + " reads, buffered at least 5x faster: " + (unbuffered > 5 * buffered));
```
**Output**:
```
600000 reads, buffered at least 5x faster: true
```

Closing the outermost stream closes the inner ones. For writers, `close()` also **flushes**: forgetting it is why "my file is empty" happens.

### 7.3 Copying a Stream

```java
byte[] source = "discharge summary".getBytes(StandardCharsets.UTF_8);
var in = new ByteArrayInputStream(source);
var out = new ByteArrayOutputStream();

byte[] buffer = new byte[8];
int read;
while ((read = in.read(buffer)) != -1) {
    out.write(buffer, 0, read);          // ⭐ only 'read' bytes, not the whole buffer
}
System.out.println(out.toString(StandardCharsets.UTF_8));

// Java 9: one line
System.out.println(new ByteArrayInputStream(source).transferTo(OutputStream.nullOutputStream()) + " bytes");
```
**Output**:
```
discharge summary
17 bytes
```

Writing `out.write(buffer)` is a classic bug: the last block is usually not full, so old bytes from the previous round are appended to the file.

### 7.4 Closing Resources and Suppressed Exceptions

```java
class Res implements AutoCloseable {
    final String n; Res(String n) { this.n = n; System.out.println("open " + n); }
    public void close() { System.out.println("close " + n); throw new IllegalStateException("close " + n + " failed"); }
}
try (Res a = new Res("A"); Res b = new Res("B")) {
    throw new RuntimeException("work failed");
} catch (Exception e) {
    System.out.println(e.getMessage() + " + " + e.getSuppressed().length + " suppressed");
}
```
**Output**:
```
open A
open B
close B
close A
work failed + 2 suppressed
```

Resources close in **reverse order**, before the `catch` block runs. The original exception is kept and the failures from `close()` are attached as suppressed. With an old `finally { r.close(); }` the exception from `close()` would replace the real one, and you would search for the wrong bug.

### 7.5 Scanner, PrintWriter, Data Streams

| Class | Use | Note |
|---|---|---|
| `Scanner` | Parsing console input | Slow; swallows `IOException` |
| `BufferedReader` | Fast line reading | The better choice for large input and online judges |
| `PrintWriter` | `println`, `printf` to a file | Never throws: check `checkError()` |
| `DataInputStream` / `DataOutputStream` | Primitive values in binary form | Read in the order you wrote |
| `RandomAccessFile` | Jump to a position with `seek()` | Neither an `InputStream` nor an `OutputStream` |
| `SequenceInputStream` | Read several streams as one | |

```java
Scanner sc = new Scanner("28\nAmit Kumar\n");
int age = sc.nextInt();
String name = sc.nextLine();                      // reads the REST of line 1: empty!
System.out.println(age + " [" + name + "] [" + sc.nextLine() + "]");

var out = new ByteArrayOutputStream();
var data = new DataOutputStream(out);
data.writeInt(12); data.writeUTF("ICU"); data.writeBoolean(true);
var in = new DataInputStream(new ByteArrayInputStream(out.toByteArray()));
System.out.println(in.readInt() + " " + in.readUTF() + " " + in.readBoolean() + ", " + out.size() + " bytes");
```
**Output**:
```
28 [] [Amit Kumar]
12 ICU true, 10 bytes
```

The first example is the best-known `Scanner` trap: `nextInt()` leaves the line break behind, so the following `nextLine()` returns an empty string. Call an extra `nextLine()`, or read whole lines and parse them.

---

## 8. NIO — Path, Files, Channels

### 8.1 java.io vs java.nio

| | `java.io` | `java.nio` (1.4), `java.nio.file` (7) |
|---|---|---|
| Model | **Stream**: one byte after another | **Buffer**: read a block, move around in it |
| Direction | One way | A channel can do both |
| Blocking | Always | Network channels can be **non-blocking** |
| Many connections | One thread each | One thread with a `Selector` |
| File errors | `file.delete()` returns `false`, no reason | `Files.delete()` throws a precise exception |
| Used by | Simple file work | Netty, Tomcat, Kafka |

### 8.2 Path and Files

`Path.of(…)` (Java 11) and the older `Paths.get(…)` do the same.

```java
Path p = Path.of("/data", "reports", "..", "patients.csv");
System.out.println(p.normalize() + " | " + p.getFileName() + " | " + p.getParent());
System.out.println(Path.of("/data").resolve("x.txt") + " | " + Path.of("/data/a").relativize(Path.of("/data/b/c.txt")));
```
**Output**:
```
/data/patients.csv | patients.csv | /data/reports/..
/data/x.txt | ../b/c.txt
```

```java
Path dir = Files.createTempDirectory("demo");
Path file = dir.resolve("wards.txt");

Files.write(file, List.of("ICU,5", "OPD,12", "ER,3"));                     // create
Files.writeString(file, "LAB,1\n", StandardOpenOption.APPEND);             // append
System.out.println(Files.readAllLines(file) + " size " + Files.size(file));

try (Stream<String> lines = Files.lines(file)) {                           // lazy, must be closed
    System.out.println(lines.mapToInt(l -> Integer.parseInt(l.split(",")[1])).sum());
}
Files.copy(file, dir.resolve("copy.txt"), StandardCopyOption.REPLACE_EXISTING);
Files.createDirectories(dir.resolve("a/b"));
Files.move(dir.resolve("copy.txt"), dir.resolve("a/b/moved.txt"));

try (Stream<Path> tree = Files.walk(dir)) {
    System.out.println(tree.filter(Files::isRegularFile).map(x -> dir.relativize(x).toString()).sorted().toList());
}
// delete a directory tree: children first
try (Stream<Path> tree = Files.walk(dir)) {
    for (Path x : tree.sorted(Comparator.reverseOrder()).toList()) Files.delete(x);
}
System.out.println(Files.exists(dir));
```
**Output**:
```
[ICU,5, OPD,12, ER,3, LAB,1] size 24
21
[a/b/moved.txt, wards.txt]
false
```

| Method | Memory | Close it? | For |
|---|---|---|---|
| `Files.readString` / `readAllLines` | The whole file | No | Small files |
| `Files.lines` | One line at a time | **Yes** | Large files |
| `Files.newBufferedReader` | One line at a time | Yes | Large files with loop logic |
| `Files.list` | Direct children | **Yes** | One folder |
| `Files.walk` / `find` | The tree, lazily | **Yes** | Recursive search |

> [!IMPORTANT]
> `Files.lines`, `list`, `walk` and `find` hold an open file handle. Use try-with-resources, or a busy server ends with "Too many open files".

**Write a file safely**: write to a temporary file in the same directory, then use `Files.move(tmp, target, ATOMIC_MOVE)`. Readers see either the old or the new file and never half of one.

### 8.3 Channels and Buffers

A **buffer** is an array with three markers. Understanding `flip()` is the usual question.

```
allocate(8)          position=0            limit=capacity=8     (ready to write)
put 3 bytes          [A][B][C][ ][ ][ ][ ][ ]
                               ▲pos=3              ▲limit=8
flip()               ▲pos=0    ▲limit=3                         (ready to read those 3)
clear()              position=0, limit=8                        (ready to write again)
```

```java
ByteBuffer buf = ByteBuffer.allocate(8);
buf.put((byte) 'A').put((byte) 'B').put((byte) 'C');
System.out.println("after put : pos=" + buf.position() + " limit=" + buf.limit());
buf.flip();
System.out.println("after flip: pos=" + buf.position() + " limit=" + buf.limit());
while (buf.hasRemaining()) System.out.print((char) buf.get());
buf.clear();
System.out.println("\nafter clear: pos=" + buf.position() + " limit=" + buf.limit());
```
**Output**:
```
after put : pos=3 limit=8
after flip: pos=0 limit=3
ABC
after clear: pos=0 limit=8
```

```java
// Copy a file with a channel: the OS can move the data without it passing through the JVM heap
try (FileChannel in = FileChannel.open(source, StandardOpenOption.READ);
     FileChannel out = FileChannel.open(target, StandardOpenOption.CREATE, StandardOpenOption.WRITE)) {
    long position = 0, size = in.size();
    while (position < size) {
        position += in.transferTo(position, size - position, out);     // may transfer less than asked
    }
}
```

**The Selector idea**: one thread asks the operating system "which of my 10,000 connections has data?" and handles only those. That is how Netty and Tomcat's NIO connector serve many idle clients with few threads.

> [!TIP]
> **From Your Project**: If asked about large files in Healthcare or the Central Tower, describe the streaming habit: read a CSV with `Files.lines`, process it in batches of 500, and write with JDBC batch updates. The file size then has no effect on heap use. Loading everything with `readAllLines` is what causes `OutOfMemoryError`.

### 8.4 Workshop — A CSV Import That Survives Bad Rows

A typical task from the Supply Chain project: load a file with thousands of rows, keep the good ones, report the bad ones with line numbers, and never load the whole file.

```java
record Stock(String sku, String warehouse, int qty) { }
record Report(int ok, List<String> errors) { }

Report importCsv(Path file, int batchSize, Consumer<List<Stock>> sink) throws IOException {
    List<String> errors = new ArrayList<>();
    List<Stock> batch = new ArrayList<>(batchSize);
    int ok = 0, lineNo = 0;
    try (BufferedReader r = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
        r.readLine(); lineNo++;                                    // skip the header
        String line;
        while ((line = r.readLine()) != null) {
            lineNo++;
            String[] c = line.split(",", -1);                      // -1 keeps empty trailing columns
            try {
                if (c.length != 3) throw new IllegalArgumentException("expected 3 columns, got " + c.length);
                int qty = Integer.parseInt(c[2].strip());
                if (qty < 0) throw new IllegalArgumentException("negative quantity");
                batch.add(new Stock(c[0].strip(), c[1].strip(), qty));
                ok++;
            } catch (IllegalArgumentException e) {                 // NumberFormatException is a subclass
                errors.add("line " + lineNo + ": " + e.getMessage());
            }
            if (batch.size() == batchSize) { sink.accept(List.copyOf(batch)); batch.clear(); }
        }
    }
    if (!batch.isEmpty()) sink.accept(List.copyOf(batch));         // ⭐ do not forget the last batch
    return new Report(ok, errors);
}

Path f = Files.createTempFile("stock", ".csv");
Files.write(f, List.of("sku,warehouse,qty", "A1,Pune,5", "B2,Delhi,x", "C3,Pune", "D4,Delhi,7", "E5,Pune,-1", "F6,Pune,2"));
Report rep = importCsv(f, 2, b -> System.out.println("save batch of " + b.size()));
System.out.println(rep.ok() + " imported");
rep.errors().forEach(System.out::println);
Files.delete(f);
```
**Output**:
```
save batch of 2
save batch of 1
3 imported
line 3: For input string: "x"
line 4: expected 3 columns, got 2
line 6: negative quantity
```

**What the interviewer listens for**:
1. Constant memory: a reader and a batch, not `readAllLines`
2. One bad row does not stop the import, and the error has a **line number**
3. The last, partly filled batch is saved
4. The caller decides what "save" means (`Consumer`), so the method can be tested without a database
5. For real CSV with quotes and commas inside values, use a library such as Apache Commons CSV: `split(",")` is not enough

**Watching a folder** instead of asking every minute:

```java
try (WatchService ws = FileSystems.getDefault().newWatchService()) {
    inbox.register(ws, StandardWatchEventKinds.ENTRY_CREATE);
    while (true) {
        WatchKey key = ws.take();                         // blocks until something happens
        for (WatchEvent<?> e : key.pollEvents()) {
            process(inbox.resolve((Path) e.context()));   // the file may still be being written!
        }
        if (!key.reset()) break;                          // forget this and no more events arrive
    }
}
```

---

## 9. Reflection

> **Reflection** lets a program inspect and use classes, methods and fields at **runtime** whose names were not known at compile time.

### 9.1 Getting the Class Object

```java
Class<?> a = String.class;                       // known at compile time
Class<?> b = "text".getClass();                  // from an object
Class<?> c = Class.forName("java.lang.String");  // from a name; also initialises the class
System.out.println((a == b) + " " + (b == c) + " " + a.getSimpleName() + " " + int.class);
```
**Output**:
```
true true String int
```

There is exactly one `Class` object per class **and class loader**.

### 9.2 Inspecting and Invoking

```java
class Patient {
    private String name = "Amit";
    public int age = 28;
    public Patient() { }
    private Patient(String n) { name = n; }
    public String greet(String prefix) { return prefix + " " + name; }
    private String secret() { return "diagnosis of " + name; }
}
Class<?> k = Patient.class;

// Create through a private constructor
Constructor<?> ctor = k.getDeclaredConstructor(String.class);
ctor.setAccessible(true);
Object p = ctor.newInstance("Bina");

// Call a public and a private method
System.out.println(k.getMethod("greet", String.class).invoke(p, "Hello"));
Method m = k.getDeclaredMethod("secret");
m.setAccessible(true);
System.out.println(m.invoke(p));

// Read and change a private field
Field f = k.getDeclaredField("name");
f.setAccessible(true);
f.set(p, "Carl");
System.out.println(f.get(p));

System.out.println(Arrays.stream(k.getDeclaredFields()).map(Field::getName).sorted().toList());
System.out.println(Modifier.toString(k.getDeclaredField("name").getModifiers()));
```
**Output**:
```
Hello Bina
diagnosis of Bina
Carl
[age, name]
private
```

| Method | Returns |
|---|---|
| `getMethods()` / `getFields()` | **Public** members, including **inherited** ones |
| `getDeclaredMethods()` / `getDeclaredFields()` | **All** members of **this class only**, also private |
| `getConstructors()` / `getDeclaredConstructors()` | Public constructors / all constructors of this class |
| `setAccessible(true)` | Switches off the access check for this object |
| `newInstance(...)` on a `Constructor` | Creates an object |

`Class.newInstance()` is deprecated since Java 9. Use `getDeclaredConstructor().newInstance()`, which wraps exceptions properly.

**An exception thrown inside the called method** arrives wrapped:

```java
class Svc { public void save() { throw new IllegalStateException("db down"); } }
try {
    Svc.class.getMethod("save").invoke(new Svc());
} catch (InvocationTargetException e) {
    System.out.println(e.getMessage() + " / cause: " + e.getCause());
}
```
**Output**:
```
null / cause: java.lang.IllegalStateException: db down
```

Forgetting `getCause()` is why stack traces from proxies are confusing.

### 9.3 Where Frameworks Use It

| Framework | What it does with reflection |
|---|---|
| **Spring** | Creates beans, injects `@Autowired` fields, finds `@GetMapping` methods |
| **Hibernate** | Calls the no-arg constructor, sets entity fields |
| **Jackson** | Finds getters, builds objects from JSON |
| **JUnit** | Finds and calls `@Test` methods |
| **JDK dynamic proxies** | Intercept calls: the basis of `@Transactional` on interfaces |

**A dynamic proxy in ten lines** — this is how Spring AOP works on interfaces:

```java
interface PatientService { String find(int id); }
class RealService implements PatientService { public String find(int id) { return "Patient-" + id; } }

PatientService withLogging(PatientService target) {
    InvocationHandler h = (proxy, method, args) -> {
        System.out.println("before " + method.getName() + Arrays.toString(args));
        Object result = method.invoke(target, args);
        System.out.println("after");
        return result;
    };
    return (PatientService) java.lang.reflect.Proxy.newProxyInstance(
        PatientService.class.getClassLoader(), new Class<?>[]{PatientService.class}, h);
}
System.out.println(withLogging(new RealService()).find(7));
```
**Output**:
```
before find[7]
after
Patient-7
```

### 9.4 The Cost

| Disadvantage | Detail |
|---|---|
| Slower | Lookup and access checks. Cache the `Method` object; modern JVMs then narrow the gap |
| No compile-time safety | A renamed method fails at runtime |
| Breaks encapsulation | Private state can be changed |
| Restricted since Java 9 | Modules must `open` a package |
| Hard to refactor and to compile natively | GraalVM needs reflection configuration |

**Rule**: reflection is for frameworks and tools. In business code there is nearly always a better answer: an interface, a map of handlers, or an enum.

### 9.5 Generics and Records Through Reflection

**Type erasure, seen at runtime.** Objects do not know their type argument, but **declarations** do:

```java
class Repo { List<String> names = new ArrayList<>(); }
Field f = Repo.class.getDeclaredField("names");
System.out.println(f.getType().getSimpleName());                 // erased
System.out.println(f.getGenericType());                          // kept in the class file
System.out.println(new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass());

// How Jackson's TypeReference and Spring's ParameterizedTypeReference work: a subclass records T
abstract class TypeRef<T> {
    java.lang.reflect.Type type() {
        return ((ParameterizedType) getClass().getGenericSuperclass()).getActualTypeArguments()[0];
    }
}
System.out.println(new TypeRef<Map<String, Integer>>() { }.type());
```
**Output**:
```
List
java.util.List<java.lang.String>
true
java.util.Map<java.lang.String, java.lang.Integer>
```

This answers a common question: "Why do I write `new TypeReference<List<Patient>>() {}` with braces?" The braces create an anonymous **subclass**, and a subclass stores the type argument of its superclass.

**Records can describe themselves**, which makes generic mappers simple:

```java
record Patient(String name, int age) { }
Patient p = new Patient("Amit", 28);
for (RecordComponent c : Patient.class.getRecordComponents()) {
    System.out.println(c.getName() + " : " + c.getType().getSimpleName() + " = " + c.getAccessor().invoke(p));
}
```
**Output**:
```
name : String = Amit
age : int = 28
```

**`Class.forName` and initialisation**:

```java
class Driver { static { System.out.println("static block runs"); } static final int PORT = 1433; }
System.out.println(Driver.PORT);                 // compile-time constant: no initialisation
Class<?> k = Driver.class;                       // no initialisation
System.out.println("before forName");
Class.forName(k.getName());                      // initialises
```
**Output**:
```
1433
before forName
static block runs
```

That is how old JDBC code worked: `Class.forName("com.microsoft.sqlserver.jdbc.SQLServerDriver")` ran the driver's static block, which registered it with `DriverManager`. Since JDBC 4 the `ServiceLoader` finds drivers by itself, so the line is no longer needed.

---

## 10. Annotations

> An **annotation** is metadata attached to code. **By itself it does nothing.** Something must read it: the compiler, an annotation processor, or a framework through reflection.

### 10.1 Built-in and Meta-Annotations

| Built-in | Effect |
|---|---|
| `@Override` | Compile error if nothing is overridden |
| `@Deprecated(since, forRemoval)` | A warning for callers |
| `@SuppressWarnings("unchecked")` | Silences a compiler warning |
| `@FunctionalInterface` | Enforces exactly one abstract method |
| `@SafeVarargs` | Promises safe use of generic varargs |

**Meta-annotations** are annotations for annotations:

| Meta-annotation | Controls | Values |
|---|---|---|
| `@Retention` | How long it is kept | `SOURCE`, `CLASS` (**default**), `RUNTIME` |
| `@Target` | Where it may be written | `TYPE`, `METHOD`, `FIELD`, `PARAMETER`, … |
| `@Inherited` | Subclasses get it (classes only) | — |
| `@Documented` | Appears in Javadoc | — |
| `@Repeatable` | May be used several times on one element | A container annotation |

```
SOURCE  ──► discarded by the compiler      @Override, Lombok's @Getter
CLASS   ──► in the .class file, NOT visible to reflection   (the default!)
RUNTIME ──► visible to reflection          @Autowired, @Entity, @Test
```

### 10.2 Building a Custom Annotation

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
@interface Required {
    String message() default "is required";       // an element with a default value
    int minLength() default 1;
}

class RegisterRequest {
    @Required String name;
    @Required(message = "must have 10 digits", minLength = 10) String phone;
    String note;
    RegisterRequest(String n, String p) { name = n; phone = p; }
}

List<String> validate(Object o) throws IllegalAccessException {
    List<String> errors = new ArrayList<>();
    for (Field f : o.getClass().getDeclaredFields()) {
        Required r = f.getAnnotation(Required.class);
        if (r == null) continue;                  // no annotation: nothing to check
        f.setAccessible(true);
        Object v = f.get(o);
        if (v == null || v.toString().length() < r.minLength()) errors.add(f.getName() + " " + r.message());
    }
    return errors;
}
System.out.println(validate(new RegisterRequest("Amit", "9876543210")));
System.out.println(validate(new RegisterRequest(null, "123")));
```
**Output**:
```
[]
[name is required, phone must have 10 digits]
```

In 20 lines this is what Bean Validation's `@NotNull` and `@Size` do. Writing it once makes "how do annotations work?" an easy question.

**Rules for annotation elements**: only primitives, `String`, `Class`, enums, other annotations, and arrays of these. The value must be a compile-time constant and can never be `null`. An element called `value` may be given without its name: `@Service("billing")`.

> [!CAUTION]
> **The most common mistake: forgetting `@Retention(RUNTIME)`.** The default is `CLASS`, so `getAnnotation()` returns `null` and your annotation appears to be ignored, with no error at all.

> [!TIP]
> **From Your Project**: Audit logging in Healthcare is a good use case to describe: an `@Auditable("DISCHARGE")` annotation on service methods, read by a Spring AOP aspect that writes the audit row, would keep audit code out of every method. It shows an interviewer annotations, reflection and AOP in one example.

### 10.3 Repeatable and Inherited Annotations

```java
@Retention(RetentionPolicy.RUNTIME) @interface Schedules { Schedule[] value(); }          // the container
@Retention(RetentionPolicy.RUNTIME) @Repeatable(Schedules.class) @interface Schedule { String cron(); }
@Retention(RetentionPolicy.RUNTIME) @Inherited @interface Secured { String role(); }

@Secured(role = "DOCTOR")
class BaseReport { }
@Schedule(cron = "0 0 6 * * *") @Schedule(cron = "0 0 18 * * *")
class WardReport extends BaseReport { }

System.out.println(WardReport.class.getAnnotationsByType(Schedule.class).length);
System.out.println(WardReport.class.getAnnotation(Schedule.class));               // hidden in the container
System.out.println(WardReport.class.getAnnotation(Secured.class).role());         // inherited
System.out.println(WardReport.class.getDeclaredAnnotation(Secured.class));        // declared here: none
```
**Output**:
```
2
null
DOCTOR
null
```

Use `getAnnotationsByType` for repeatable annotations. `@Inherited` works only for **classes**: annotations on interfaces or on overridden methods are not inherited. Spring closes that gap with its own search (`AnnotatedElementUtils`), which also understands **composed annotations**: `@RestController` is `@Controller` plus `@ResponseBody`.

**Three moments at which annotations are processed**:

| When | Who reads it | Example |
|---|---|---|
| Compile time, changes or creates code | Annotation processor | Lombok, MapStruct, Dagger |
| Compile time, only checks | The compiler | `@Override` |
| Runtime | Reflection | Spring, Hibernate, JUnit |

MapStruct generates ordinary Java code before the application runs. That is why it is faster than reflection-based mappers and reports mapping errors at build time.

### 10.4 Workshop — A Mini Test Runner

JUnit's core idea in 20 lines:

```java
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.METHOD)
@interface Check { Class<? extends Throwable> expects() default None.class; class None extends Throwable { } }

public static class BillTest {
    public BillTest() { }
    @Check public void addsTax()   { if (Math.round(100 * 1.18) != 118) throw new AssertionError(); }
    @Check public void wrongTotal() { throw new AssertionError("expected 5 but was 4"); }
    @Check(expects = ArithmeticException.class) public void divides() { int x = 1 / (Integer.parseInt("0")); }
    public void helper() { }
}
void run(Class<?> suite) throws ReflectiveOperationException {
    Method[] ms = suite.getDeclaredMethods();
    Arrays.sort(ms, Comparator.comparing(Method::getName));          // reflection gives no fixed order
    for (Method m : ms) {
        Check c = m.getAnnotation(Check.class);
        if (c == null) continue;
        Object instance = suite.getDeclaredConstructor().newInstance();   // a new object per test, like JUnit
        try {
            m.invoke(instance);
            System.out.println((c.expects() == Check.None.class ? "PASS " : "FAIL ") + m.getName());
        } catch (InvocationTargetException e) {
            boolean ok = c.expects().isInstance(e.getCause());
            System.out.println((ok ? "PASS " : "FAIL ") + m.getName() + (ok ? "" : " - " + e.getCause().getMessage()));
        }
    }
}
run(BillTest.class);
```
**Output**:
```
PASS addsTax
PASS divides
FAIL wrongTotal - expected 5 but was 4
```

A new instance per test method is exactly why JUnit tests cannot share state through instance fields.

---

## 11. Reference Types

### 11.1 The Four Strengths

| Type | Collected when | Typical use |
|---|---|---|
| **Strong** | Never, while reachable | Every normal variable |
| **`SoftReference`** | Memory is running low; always before an `OutOfMemoryError` | A memory-sensitive cache |
| **`WeakReference`** | At the next GC, if nothing stronger refers to it | Metadata about objects, listeners |
| **`PhantomReference`** | After it is collectable; `get()` **always** returns `null` | Cleanup of native resources |

```
Strong ───────► Soft ─────────────► Weak ───────────► Phantom ─────────► gone
normal use      kept until memory   gone at next GC   cleanup notice
                is needed
```

```java
Object strong = new Object();
WeakReference<Object> weak = new WeakReference<>(strong);
SoftReference<byte[]> soft = new SoftReference<>(new byte[1024]);
PhantomReference<Object> phantom = new PhantomReference<>(strong, new ReferenceQueue<>());

System.gc();
System.out.println("strongly held : " + (weak.get() != null));
strong = null;
System.gc();
System.out.println("after release : " + (weak.get() != null));
System.out.println("soft survives : " + (soft.get() != null));
System.out.println("phantom.get() : " + phantom.get());
```
**Output**:
```
strongly held : true
after release : false
soft survives : true
phantom.get() : null
```

`System.gc()` is only a request, so never rely on this timing in real code.

A **`ReferenceQueue`** tells you afterwards: when the object is collected, the JVM puts the `Reference` into the queue, and your code can clean up.

### 11.2 WeakHashMap

Its **keys** are weak. When a key is no longer used anywhere else, the whole entry disappears.

```java
Map<Object, String> meta = new WeakHashMap<>();
Object session = new Object();
meta.put(session, "opened by asha");
meta.put("literal", "string literals are never collected");
System.gc();
System.out.println(meta.size());
session = null;
System.gc();
Thread.sleep(100);
System.out.println(meta.size());
```
**Output**:
```
2
1
```

> [!CAUTION]
> **`WeakHashMap` is not a cache.** Entries vanish at any GC, needed or not. Its **values** are strong, so if a value refers to its own key, the entry can never be removed. For a cache use Caffeine, with a size limit and an expiry time. `SoftReference` caches are discouraged too: they fill the heap and make GC slow before they give anything back.

`ThreadLocalMap` also uses weak keys but strong values. That is why a `ThreadLocal` in a pool must be cleaned with `remove()` (Day 7).

### 11.3 Cleaner — the Replacement for `finalize()`

`finalize()` is deprecated (for removal since Java 18): it may run late or never, it can bring objects back to life, and it slows down GC. Use `AutoCloseable` with try-with-resources, and `Cleaner` (Java 9) only as a safety net.

```java
class NativeBuffer implements AutoCloseable {
    private static final Cleaner CLEANER = Cleaner.create();
    private static class State implements Runnable {          // static: must NOT refer to the buffer
        public void run() { System.out.println("memory released"); }
    }
    private final Cleaner.Cleanable cleanable = CLEANER.register(this, new State());
    @Override public void close() { cleanable.clean(); }      // runs at most once
}
try (var b = new NativeBuffer()) { System.out.println("in use"); }
```
**Output**:
```
in use
memory released
```

### 11.4 Three Caches Compared

```java
// 1) A bounded LRU cache with LinkedHashMap (Day 5)
class Lru<K, V> extends LinkedHashMap<K, V> {
    private final int max;
    Lru(int max) { super(16, 0.75f, true); this.max = max; }            // true = access order
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> e) { return size() > max; }
}
Lru<Integer, String> lru = new Lru<>(2);
lru.put(1, "a"); lru.put(2, "b"); lru.get(1); lru.put(3, "c");
System.out.println("LRU " + lru.keySet());

// 2) A weak-value registry: entries live only as long as somebody uses the object
Map<Integer, WeakReference<Object>> registry = new HashMap<>();
Object inUse = new Object();
registry.put(1, new WeakReference<>(inUse));
registry.put(2, new WeakReference<>(new Object()));
System.gc();
Thread.sleep(50);
registry.values().removeIf(r -> r.get() == null);
System.out.println("registry " + registry.keySet() + " " + (inUse != null));
```
**Output**:
```
LRU [1, 3]
registry [1] true
```

| Cache | Removes when | Good for | Problem |
|---|---|---|---|
| `HashMap` with no limit | Never | Nothing | A memory leak with a nice name |
| LRU with a size limit | The limit is reached | Small, single-threaded | Not thread-safe |
| Weak values | Nobody uses the object | Sharing objects already in use | Gone at the next GC |
| Soft values | Memory is low | Rarely | Long GC pauses, unpredictable |
| **Caffeine** | Size, time, or both | Production code | One dependency |

> [!TIP]
> **From Your Project**: "Which cache did you use and what limited it?" is the follow-up to any caching claim. A solid answer names three things: the maximum size, the expiry time, and how an entry is removed when the patient record changes (`@CacheEvict`).

---

## 12. Practice — Solved

**Problem 1 — Replace a Java 8 class hierarchy with sealed types, records and a pattern switch**

```java
sealed interface Notification permits Sms, Email, Push { }
record Sms(String phone, String text) implements Notification { }
record Email(String to, String subject, String body) implements Notification { }
record Push(String device, String text) implements Notification { }

static String route(Notification n) {
    return switch (n) {
        case Sms(var phone, var text) when text.length() > 160 -> "split SMS to " + phone;
        case Sms(var phone, var text) -> "SMS to " + phone;
        case Email e -> "mail '" + e.subject() + "'";
        case Push p -> "push to " + p.device();
    };
}
System.out.println(route(new Sms("111", "Bed ready")));
System.out.println(route(new Sms("222", "x".repeat(200))));
System.out.println(route(new Email("a@example.com", "Discharge", "...")));
```
**Output**:
```
SMS to 111
split SMS to 222
mail 'Discharge'
```

**Problem 2 — Convert a value object to a record without losing its rules**

```java
record Money(BigDecimal amount, String currency) implements Comparable<Money> {
    public Money {
        if (amount.signum() < 0) throw new IllegalArgumentException("negative amount");
        currency = currency.toUpperCase();
        amount = amount.setScale(2, RoundingMode.HALF_UP);          // so 5.0 equals 5.00
    }
    static Money inr(String v) { return new Money(new BigDecimal(v), "INR"); }
    Money plus(Money o) {
        if (!currency.equals(o.currency)) throw new IllegalArgumentException("currency mismatch");
        return new Money(amount.add(o.amount), currency);
    }
    public int compareTo(Money o) { return amount.compareTo(o.amount); }
}
System.out.println(Money.inr("99.5").plus(Money.inr("0.505")));
System.out.println(Money.inr("5.0").equals(Money.inr("5")));
```
**Output**:
```
Money[amount=100.01, currency=INR]
true
```

Without `setScale`, the second line would print `false`: `BigDecimal.equals` treats 5.0 and 5 as different (Day 1).

**Problem 3 — Deep copy through serialization, and with constructors**

```java
class Ward implements Serializable {
    String name; List<String> beds;
    Ward(String n, List<String> b) { name = n; beds = b; }
    Ward(Ward other) { this(other.name, new ArrayList<>(other.beds)); }      // copy constructor
}
@SuppressWarnings("unchecked")
<T extends Serializable> T deepCopy(T o) throws Exception {
    var b = new ByteArrayOutputStream();
    try (var out = new ObjectOutputStream(b)) { out.writeObject(o); }
    try (var in = new ObjectInputStream(new ByteArrayInputStream(b.toByteArray()))) { return (T) in.readObject(); }
}
Ward w = new Ward("ICU", new ArrayList<>(List.of("B1")));
Ward viaStream = deepCopy(w), viaCtor = new Ward(w);
w.beds.add("B2");
System.out.println(viaStream.beds + " " + viaCtor.beds + " " + w.beds);
```
**Output**:
```
[B1] [B1] [B1, B2]
```

The serialization version works for any depth but is slow and needs everything to be `Serializable`. Prefer the copy constructor.

**Problem 4 — Count words in a large file without loading it**

```java
Path f = Files.createTempFile("log", ".txt");
Files.write(f, List.of("ERROR db timeout", "INFO started", "ERROR disk full", "WARN slow query"));

try (Stream<String> lines = Files.lines(f)) {
    Map<String, Long> levels = lines
        .map(l -> l.substring(0, l.indexOf(' ')))
        .collect(Collectors.groupingBy(Function.identity(), TreeMap::new, Collectors.counting()));
    System.out.println(levels);
}
Files.delete(f);
```
**Output**:
```
{ERROR=2, INFO=1, WARN=1}
```

**Problem 5 — Print the longest lines of a directory of `.sql` files**

```java
Path dir = Files.createTempDirectory("sql");
Files.writeString(dir.resolve("a.sql"), "SELECT 1\nSELECT name FROM patients");
Files.createDirectories(dir.resolve("sub"));
Files.writeString(dir.resolve("sub/b.sql"), "DELETE");
Files.writeString(dir.resolve("notes.txt"), "a very long line that must be ignored");

record Hit(String file, String line) {}
List<Hit> hits = new ArrayList<>();
try (Stream<Path> tree = Files.walk(dir)) {
    for (Path p : tree.filter(x -> x.toString().endsWith(".sql")).sorted().toList()) {
        for (String line : Files.readAllLines(p)) hits.add(new Hit(p.getFileName().toString(), line));
    }
}
hits.stream().max(Comparator.comparingInt(h -> h.line().length())).ifPresent(System.out::println);
```
**Output**:
```
Hit[file=a.sql, line=SELECT name FROM patients]
```

**Problem 6 — A mini dependency-injection container**

This is a small version of what Spring does at startup, and a memorable whiteboard answer.

```java
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.FIELD) @interface Inject { }

public static class Repo { public Repo() { } String find() { return "Amit"; } }
public static class Service { public Service() { } @Inject Repo repo; String hello() { return "Hello " + repo.find(); } }
public static class Controller { public Controller() { } @Inject Service service; @Inject Repo repo; }

class Container {
    private final Map<Class<?>, Object> beans = new HashMap<>();          // singletons

    <T> T get(Class<T> type) throws ReflectiveOperationException {
        if (beans.containsKey(type)) return type.cast(beans.get(type));
        T bean = type.getDeclaredConstructor().newInstance();
        beans.put(type, bean);                                            // before injecting: allows cycles
        for (Field f : type.getDeclaredFields()) {
            if (f.isAnnotationPresent(Inject.class)) {
                f.setAccessible(true);
                f.set(bean, get(f.getType()));                            // recursion builds dependencies
            }
        }
        return bean;
    }
}
Container c = new Container();
Controller ctl = c.get(Controller.class);
System.out.println(ctl.service.hello() + " " + (ctl.repo == ctl.service.repo));
```
**Output**:
```
Hello Amit true
```

Both fields received the same `Repo`: singleton scope. Storing the bean **before** its fields are filled is also, in simplified form, how Spring resolves circular field dependencies (Day 13).

**Problem 7 — A generic `toString` with reflection**

```java
String dump(Object o) throws IllegalAccessException {
    StringJoiner j = new StringJoiner(", ", o.getClass().getSimpleName() + "{", "}");
    for (Field f : o.getClass().getDeclaredFields()) {
        if (Modifier.isStatic(f.getModifiers())) continue;
        f.setAccessible(true);
        j.add(f.getName() + "=" + (Modifier.isTransient(f.getModifiers()) ? "***" : f.get(o)));
    }
    return j.toString();
}
class Login { String user = "asha"; transient String password = "s3cret"; static int count = 5; }
System.out.println(dump(new Login()));
```
**Output**:
```
Login{user=asha, password=***}
```

**Problem 8 — A custom `@Retry` annotation with a dynamic proxy**

```java
@Retention(RetentionPolicy.RUNTIME) @Target(ElementType.METHOD) @interface Retry { int times() default 3; }

interface EnvelopeApi { @Retry(times = 3) String send(String doc) throws IOException; }

<T> T retrying(Class<T> type, T target) {
    return type.cast(java.lang.reflect.Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type}, (p, m, args) -> {
        Retry r = m.getAnnotation(Retry.class);
        int max = r == null ? 1 : r.times();
        for (int attempt = 1; ; attempt++) {
            try {
                return m.invoke(target, args);
            } catch (InvocationTargetException e) {
                System.out.println("attempt " + attempt + ": " + e.getCause().getMessage());
                if (attempt == max) throw e.getCause();
            }
        }
    }));
}
int[] calls = {0};
EnvelopeApi flaky = doc -> { if (++calls[0] < 3) throw new IOException("timeout"); return "sent " + doc; };
System.out.println(retrying(EnvelopeApi.class, flaky).send("consent.pdf"));
```
**Output**:
```
attempt 1: timeout
attempt 2: timeout
sent consent.pdf
```

It combines annotations, reflection, proxies and exception unwrapping. Real projects use Spring Retry or Resilience4j, which add a delay between attempts.

**Problem 9 — Bounded log reader: the last N lines**

```java
List<String> tail(Path file, int n) throws IOException {
    Deque<String> last = new ArrayDeque<>(n);
    try (BufferedReader r = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
        String line;
        while ((line = r.readLine()) != null) {
            if (last.size() == n) last.pollFirst();
            last.addLast(line);
        }
    }
    return new ArrayList<>(last);
}
Path log = Files.createTempFile("app", ".log");
Files.write(log, IntStream.rangeClosed(1, 1000).mapToObj(i -> "line " + i).toList());
System.out.println(tail(log, 3));
Files.delete(log);
```
**Output**:
```
[line 998, line 999, line 1000]
```

Memory use is O(n) for the N lines kept, whatever the size of the file.

**Problem 10 — Modernise a Java 8 method**

```java
// BEFORE (Java 8)
String summaryOld(Object o) {
    String result;
    if (o instanceof Integer) {
        Integer i = (Integer) o;
        result = i > 0 ? "positive" : "non-positive";
    } else if (o instanceof List) {
        List<?> l = (List<?>) o;
        result = l.isEmpty() ? "empty list" : "last is " + l.get(l.size() - 1);
    } else {
        result = "unknown";
    }
    return result;
}
// AFTER (Java 21)
String summary(Object o) {
    return switch (o) {
        case Integer i when i > 0 -> "positive";
        case Integer i            -> "non-positive";
        case List<?> l when l.isEmpty() -> "empty list";
        case List<?> l            -> "last is " + l.getLast();
        default                   -> "unknown";
    };
}
for (Object o : List.of(5, -1, List.of(), List.of("a", "b"), 2.0)) {
    System.out.print(summary(o) + (summary(o).equals(summaryOld(o)) ? " ✓  " : " ✗  "));
}
System.out.println();
```
**Output**:
```
positive ✓  non-positive ✓  empty list ✓  last is b ✓  unknown ✓  
```

---

## 13. Common Mistakes & Anti-Patterns

### Mistake 1: Thinking `var` Is Dynamic Typing

```java
// ❌ BAD — does not compile: x is an int for ever
var x = 5;
x = "five";

// ❌ BAD — legal, but the reader cannot tell the type
var data = service.process(input);

// ✅ CORRECT — the type is visible on the right
var patientsByWard = new HashMap<String, List<Patient>>();
```

### Mistake 2: Mutable Components in a Record

```java
// ❌ BAD — the caller can still change the list
record Team(List<String> members) { }

// ✅ CORRECT
record Team(List<String> members) {
    Team { members = List.copyOf(members); }
}
```

### Mistake 3: Adding `default` to a Switch Over an Enum or Sealed Type

```java
// ❌ BAD — a new Payment type silently falls into default
return switch (payment) {
    case Cash c -> 0;
    default -> 2;
};

// ✅ CORRECT — a new type becomes a compile error here
return switch (payment) {
    case Cash c -> 0;
    case Card c -> 2;
    case Insurance i -> 1;
};
```

### Mistake 4: No `serialVersionUID`

```java
// ❌ BAD — adding one method changes the computed default: old sessions cannot be read
class SessionUser implements Serializable { String name; }

// ✅ CORRECT
class SessionUser implements Serializable {
    private static final long serialVersionUID = 1L;
    String name;
}
```

### Mistake 5: Serializing Secrets

```java
// ❌ BAD — the password lands in the file or session store
class Login implements Serializable { String password; }

// ✅ CORRECT
class Login implements Serializable { private transient String password; }
```

### Mistake 6: Ignoring the Charset

```java
// ❌ BAD — platform default before Java 18
new FileReader("names.txt");
text.getBytes();

// ✅ CORRECT
Files.newBufferedReader(path, StandardCharsets.UTF_8);
text.getBytes(StandardCharsets.UTF_8);
```

### Mistake 7: Not Closing `Files.lines` and `Files.walk`

```java
// ❌ BAD — the file handle leaks; the server ends with "Too many open files"
long n = Files.lines(path).count();

// ✅ CORRECT
try (Stream<String> lines = Files.lines(path)) {
    long n = lines.count();
}
```

### Mistake 8: Writing the Whole Buffer

```java
// ❌ BAD — the last block contains leftovers of the previous one
while (in.read(buffer) != -1) out.write(buffer);

// ✅ CORRECT
int n;
while ((n = in.read(buffer)) != -1) out.write(buffer, 0, n);
```

### Mistake 9: A Custom Annotation Without `RUNTIME` Retention

```java
// ❌ BAD — default retention is CLASS: getAnnotation() returns null
@interface Auditable { }

// ✅ CORRECT
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Auditable { String value(); }
```

### Mistake 10: Reflection in Business Code

```java
// ❌ BAD — a typo in "aprove" is found in production
obj.getClass().getMethod("aprove").invoke(obj);

// ✅ CORRECT — the compiler checks it
interface Approvable { void approve(); }
((Approvable) obj).approve();
```

---

## 14. Interview Questions & Answers

### Category A: Java 9 to 21 (18 Questions)

---

**Q1 🟢: What is an LTS release, and which versions are LTS?**

**Answer**: Long-Term Support: a version that vendors patch for years. They are 8, 11, 17, 21 and 25. Other versions get updates for only six months, so companies normally go from LTS to LTS.

---

**Q2 🟢: What are the main features of Java 17?**

**Answer**: Sealed classes became final in 17, and JDK internals are strongly encapsulated. As the LTS after 11, it also brings everything finalised in 12–16: records, switch expressions, text blocks, pattern matching for `instanceof`, and `Stream.toList()`. Spring Boot 3 requires Java 17.

---

**Q3 🟡: What is the Java module system?**

**Answer**: Since Java 9, code can be grouped in modules described by `module-info.java`. A module states what it `requires` and which packages it `exports`. This gives real encapsulation (`public` is no longer visible to everybody), a missing dependency is reported at startup, and `jlink` can build a small runtime. Most Spring applications still use the classpath.

---

**Q4 🟡: What is the difference between `exports` and `opens`?**

**Answer**: `exports` lets other modules use the **public** types of a package at compile time and runtime. `opens` allows **reflection**, including private members, but only at runtime. Entities usually need `opens`, because Hibernate and Jackson work by reflection.

---

**Q5 🟢: What is `var`? Is Java now dynamically typed?**

**Answer**: `var` lets the compiler infer the type of a local variable. Java remains statically typed: the type is fixed at compile time and the bytecode is the same. It is not allowed for fields, method parameters, return types or without an initialiser.

---

**Q6 🟡: What is the difference between `List.of()` and `Arrays.asList()`?**

**Answer**: `List.of()` is fully immutable, rejects `null` and copies the data. `Arrays.asList()` is a fixed-size **view of the array**: `set()` works and changes the array, `null` is allowed, only `add` and `remove` fail.

---

**Q7 🟢: What is a record?**

**Answer**: A concise, immutable data class. The compiler generates private final fields, the canonical constructor, accessors such as `name()`, and `equals`, `hashCode` and `toString`. It is implicitly final, extends `java.lang.Record`, and may implement interfaces.

---

**Q8 🟡: What is a compact constructor?**

**Answer**: A record constructor without a parameter list, used for validation and normalisation. It runs before the fields are assigned: you change the **parameters**, for example `tags = List.copyOf(tags);`, and the compiler assigns the fields afterwards. Assigning `this.tags` there is a compile error.

---

**Q9 🟡: Can a record be a JPA entity? Where would you use it in Spring?**

**Answer**: Not an entity: Hibernate needs a no-arg constructor, mutable fields and a class it can subclass for proxies. Records are ideal for request and response DTOs, query projections, `@ConfigurationProperties` and map keys. Since Hibernate 6.2 they can also be used as `@Embeddable`.

---

**Q10 🟡: What is a sealed class? How does it differ from a final class?**

**Answer**: `final` allows no subclass, sealed allows only those listed in `permits`. Each permitted subclass must be `final`, `sealed` or `non-sealed`. The benefit is that the compiler knows every subtype, so a pattern `switch` can be checked for completeness without `default`.

---

**Q11 🟡: What is the difference between a `switch` statement and a `switch` expression?**

**Answer**: An expression returns a value, uses `->` without fall-through, accepts several labels in one case and must cover all possibilities. `yield` returns the value from a block. The old statement falls through without `break` and does not have to be complete.

---

**Q12 🟡: What does pattern matching for `instanceof` give you?**

**Answer**: Test, cast and variable in one step: `if (o instanceof String s && s.length() > 5)`. The variable is in scope only where the test must have succeeded, for example also after `if (!(o instanceof String s)) return;`.

---

**Q13 🔴: When would you choose a sealed interface with `switch` over polymorphism?**

**Answer**: When the set of types is fixed and the operations on it grow. With `switch`, a new operation is one new method in one place, while a new type breaks every switch at compile time, which shows you what to update. With polymorphism, a new type is one new class, but a new operation touches every class. For open sets of types, such as payment plug-ins, use polymorphism.

---

**Q14 🟡: What are sequenced collections?**

**Answer**: Java 21 added `SequencedCollection`, `SequencedSet` and `SequencedMap` for collections with a defined order. They provide `getFirst`, `getLast`, `addFirst`, `addLast`, `removeFirst`, `removeLast` and `reversed()`. `reversed()` is a view. `HashSet` and `HashMap` do not implement them.

---

**Q15 🟡: What are the problems when migrating from Java 8 to 17?**

**Answer**: Removed Java EE modules such as JAXB must be added as dependencies; strong encapsulation breaks libraries that use JDK internals (`InaccessibleObjectException`), so Lombok, Mockito and similar must be upgraded first; removed JVM flags stop the application from starting; and Spring Boot 3 also needs the change from `javax.*` to `jakarta.*`. Go step by step: libraries, then 11, then 17.

---

**Q16 🟡: What was added to `String` in Java 11 and later?**

**Answer**: Java 11: `isBlank()`, `strip()`, `stripLeading()`, `stripTrailing()`, `lines()` and `repeat(n)`. Java 12: `indent()` and `transform()`. Java 15: `formatted()` and text blocks. `strip()` differs from `trim()` because it recognises all Unicode whitespace.

---

**Q17 🟡: What is a preview feature? Would you use it in production?**

**Answer**: A complete language feature released for feedback, switched on with `--enable-preview`. It can change or disappear in the next release, and class files compiled with it run only on that exact version. So not in production. String templates were previewed in 21 and 22 and then withdrawn.

---

**Q18 🟡: What is the difference between virtual threads and platform threads?**

**Answer**:

| | Platform thread | Virtual thread (Java 21) |
|---|---|---|
| Managed by | The operating system | The JVM |
| Memory | About 1 MB of stack reserved | A few hundred bytes to start with, on the heap |
| Practical number | Thousands | Millions |
| While blocked on I/O | Occupies the OS thread | Releases its carrier thread |
| Pooling | Yes | No: create one per task |
| Best for | CPU-bound work | I/O-bound work |

They do not make code faster. They let far more requests **wait** at the same time.

### Category B: Serialization (10 Questions)

---

**Q19 🟢: What is serialization?**

**Answer**: Converting an object and everything it references to a byte stream, to store or send it. Deserialization is the reverse. The class must implement `Serializable`, a marker interface.

---

**Q20 🟢: What does `transient` do?**

**Answer**: The field is skipped during serialization. After deserialization it has its default value: `null`, `0` or `false`. Use it for passwords, derived values, and fields whose type is not serializable, such as a `Connection` or a logger.

---

**Q21 🟡: What is `serialVersionUID` and what happens without it?**

**Answer**: The version number of the class, stored in the stream. If it differs on reading, you get `InvalidClassException`. Without it the value is computed from the class structure, so even adding a method can make old data unreadable. Always declare it.

---

**Q22 🟡: Are static fields serialized?**

**Answer**: No. They belong to the class and not to the object. After reading, a static field has whatever value the class has in **that** JVM at the time. A demo in one JVM hides this, because the static value is still there.

---

**Q23 🟡: Is the constructor called during deserialization?**

**Answer**: Not for a `Serializable` class. The no-arg constructor of the first **non-serializable** superclass is called. For `Externalizable` the public no-arg constructor is called. For a record, the canonical constructor is called.

---

**Q24 🟡: What is the difference between `Serializable` and `Externalizable`?**

**Answer**: `Serializable` is a marker, and the JVM does the work by reflection. `Externalizable` has `writeExternal` and `readExternal`, so you control the format. It is faster and smaller, but it needs a public no-arg constructor and more maintenance.

---

**Q25 🔴: How does serialization break a singleton, and how do you prevent it?**

**Answer**: `readObject` creates a new instance without the private constructor. Add `private Object readResolve() { return INSTANCE; }`, or use an enum singleton, which is safe by design, because only its name is written.

---

**Q26 🔴: Why is Java deserialization considered dangerous?**

**Answer**: The bytes decide which classes are instantiated, and their `readObject` methods run before your code sees the result. With certain libraries on the classpath an attacker can chain these into remote code execution. Do not deserialize untrusted data; use JSON or Protocol Buffers, and set an `ObjectInputFilter` where you cannot avoid it.

---

**Q27 🔴: What happens if you write the same object twice to an `ObjectOutputStream` and change it in between?**

**Answer**: The second write stores only a handle to the first copy, so the change is lost. Call `reset()` before the second write, or use `writeUnshared()`. The same handle mechanism is what makes cycles and shared references work.

---

**Q28 🟡: A parent class is not `Serializable` but the child is. What happens?**

**Answer**: It works if the parent has an accessible no-arg constructor. That constructor runs on reading, so the parent's fields have their initial values and not the saved ones. If you need them, write them yourself in the child's `writeObject`. Without such a constructor, reading fails with `InvalidClassException`.

### Category C: I/O and NIO (9 Questions)

---

**Q29 🟢: What is the difference between byte streams and character streams?**

**Answer**: Byte streams (`InputStream`, `OutputStream`) handle raw 8-bit data such as images. Character streams (`Reader`, `Writer`) handle text and use a charset. `InputStreamReader` is the bridge from bytes to characters.

---

**Q30 🟢: Why use `BufferedReader` instead of `FileReader`?**

**Answer**: `BufferedReader` reads a block of 8,192 characters at a time, so there are far fewer system calls, and it adds `readLine()` and `lines()`.

---

**Q31 🟡: Which design pattern does `java.io` use?**

**Answer**: **Decorator**: `new BufferedReader(new InputStreamReader(new FileInputStream(f)))`. Each wrapper adds a feature while keeping the same abstract type. `InputStreamReader` is also an **Adapter**, because it changes the interface from bytes to characters.

---

**Q32 🟡: What is the difference between IO and NIO?**

**Answer**: IO is stream-based and blocking: one thread per connection. NIO uses channels and buffers, can be non-blocking, and with a `Selector` one thread can serve many connections. NIO.2 (Java 7) added `Path` and `Files`, with better error reporting and directory walking.

---

**Q33 🟡: How do you read a 10 GB file in Java?**

**Answer**: Line by line: `Files.lines(path)` in try-with-resources or a `BufferedReader`, never `readAllLines` or `readString`. Process in batches, and write batches to the database. Memory use stays constant.

---

**Q34 🟡: What does `ByteBuffer.flip()` do?**

**Answer**: It switches from writing to reading: `limit` is set to the current position and `position` to 0. Without it you would read from after the data you wrote. `clear()` resets both for writing again, without erasing the content.

---

**Q35 🟡: What is the difference between `Files.lines()` and `Files.readAllLines()`?**

**Answer**: `readAllLines` loads the whole file into a `List` and closes it. `lines` returns a lazy `Stream` that keeps the file open, so you must close the stream.

---

**Q36 🔴: How do you update a file so that readers never see it half-written?**

**Answer**: Write to a temporary file in the **same directory**, then `Files.move(tmp, target, StandardCopyOption.ATOMIC_MOVE, REPLACE_EXISTING)`. On one file system, a rename is atomic: readers see the old version or the new one.

---

**Q37 🟡: In which order does try-with-resources close resources, and what is a suppressed exception?**

**Answer**: In reverse order of opening, before `catch` and `finally`. If the body throws and `close()` throws too, the body's exception is the one you catch and the others are attached: `e.getSuppressed()`. In old `finally` code the exception from `close()` hid the real one.

### Category D: Reflection & Annotations (10 Questions)

---

**Q38 🟢: What is reflection?**

**Answer**: The ability to inspect and use classes, methods and fields at runtime, even private ones. Frameworks depend on it: Spring for injection, Hibernate for entities, JUnit for finding tests, Jackson for JSON.

---

**Q39 🟢: What are the ways to get a `Class` object?**

**Answer**: `String.class`, `obj.getClass()` and `Class.forName("java.lang.String")`. The last one loads **and initialises** the class, so its static block runs; `String.class` does not trigger initialisation.

---

**Q40 🟡: What is the difference between `getMethods()` and `getDeclaredMethods()`?**

**Answer**: `getMethods()` returns all **public** methods, including inherited ones. `getDeclaredMethods()` returns all methods of **this class only**, whatever their visibility.

---

**Q41 🟡: Can you access a private field with reflection? Is that always possible?**

**Answer**: Yes: `getDeclaredField(name)` and `setAccessible(true)`. Since Java 9 it fails with `InaccessibleObjectException` if the class is in a module that does not `open` the package; for JDK classes this is enforced from Java 16/17 on. Final fields of records cannot be changed even then.

---

**Q42 🟡: What are the disadvantages of reflection?**

**Answer**: It is slower, errors appear only at runtime, it breaks encapsulation, refactoring tools miss the names, and it needs extra configuration for modules and native images. It belongs in frameworks, not business code.

---

**Q43 🟡: What are the retention policies?**

**Answer**: `SOURCE`: removed by the compiler (`@Override`, Lombok). `CLASS`: in the class file but not visible to reflection; this is the default. `RUNTIME`: readable by reflection (`@Autowired`, `@Entity`).

---

**Q44 🟡: How do you create a custom annotation, and who processes it?**

**Answer**: Declare `@interface` with `@Retention(RUNTIME)` and `@Target`. Something must read it: your own reflection code, a Spring AOP aspect (`@Around("@annotation(auditable)")`), or an annotation processor at compile time. Without a reader an annotation has no effect.

---

**Q45 🔴: How does a JDK dynamic proxy work, and how does it differ from CGLIB?**

**Answer**: `Proxy.newProxyInstance` creates, at runtime, a class that implements your **interfaces** and sends every call to an `InvocationHandler`. CGLIB creates a **subclass** of the concrete class, so it needs no interface but cannot intercept `final` or `private` methods. Spring Boot uses CGLIB by default. In both cases a call from inside the same object bypasses the proxy, which is why `@Transactional` self-calls do not work.

---

**Q46 🔴: If generics are erased, how does `new TypeReference<List<Patient>>() {}` know the type?**

**Answer**: The braces create an anonymous subclass. Erasure removes type arguments from **objects**, but a class file keeps the generic signature of its superclass, fields and methods. The library reads it with `getClass().getGenericSuperclass()`.

---

**Q47 🟡: What is the difference between Lombok and Spring in how they use annotations?**

**Answer**: Lombok works at **compile time** as an annotation processor: `@Getter` has `SOURCE` retention, the method is written into the class file and nothing remains at runtime. Spring reads its annotations at **runtime** by reflection, so they have `RUNTIME` retention.

### Category E: Reference Types (3 Questions)

---

**Q48 🟡: What is the difference between strong, soft, weak and phantom references?**

**Answer**: Strong: never collected while reachable. Soft: collected when memory is low. Weak: collected at the next GC once no strong or soft reference exists. Phantom: `get()` always returns null; used with a `ReferenceQueue` to learn that an object is gone and clean up native resources.

---

**Q49 🟡: What is a `WeakHashMap`, and when would you use it?**

**Answer**: A map with weak **keys**: when a key is no longer referenced elsewhere, its entry disappears. Use it to attach data to objects whose life you do not control. It is not suitable as a general cache, and not with string-literal keys, which are never collected.

---

**Q50 🔴: Why was `finalize()` deprecated? What replaces it?**

**Answer**: There is no guarantee when or whether it runs, it can resurrect the object, exceptions in it are ignored, and it slows the garbage collector. Use `AutoCloseable` with try-with-resources. For a safety net on native resources use `java.lang.ref.Cleaner`.

### Category F: Predict the Output (10 Questions)

---

**Q51 🟡: Predict the output — `var` and inference:**
```java
var a = 5 / 2;
var b = 5 / 2.0;
var c = 'a' + 1;
var d = (char) ('a' + 1);
System.out.println(a + " " + b + " " + c + " " + d);
```
**Answer**:
```
2 2.5 98 b
```

`var` changes nothing in the arithmetic: int division, double division, `char + int` is `int`, and the cast makes a `char`.

---

**Q52 🟡: Predict the output — record equality:**
```java
record P(String name, int[] data) { }
P x = new P("a", new int[]{1}), y = new P("a", new int[]{1});
System.out.println(x.equals(y) + " " + new P("a", null).equals(new P("a", null)));
```
**Answer**:
```
false true
```

A record compares each component with its `equals`. Arrays use identity, so two arrays with the same content are not equal. Use a `List` instead of an array in records.

---

**Q53 🟡: Predict the output — a compact constructor:**
```java
record Range(int lo, int hi) {
    public Range { if (lo > hi) { int t = lo; lo = hi; hi = t; } }
}
System.out.println(new Range(9, 2) + " " + new Range(9, 2).equals(new Range(2, 9)));
```
**Answer**:
```
Range[lo=2, hi=9] true
```

The compact constructor swaps the **parameters** before the fields are assigned.

---

**Q54 🔴: Predict the output — `static` and `transient`:**
```java
class User implements Serializable {
    static int count = 10;
    transient int age = 28;
    final transient String role = "nurse";
    String name = "Asha";
}
var bytes = new ByteArrayOutputStream();
new ObjectOutputStream(bytes).writeObject(new User());
User.count = 99;
User u = (User) new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray())).readObject();
System.out.println(User.count + " " + u.age + " " + u.role + " " + u.name);
```
**Answer**:
```
99 0 nurse Asha
```

`count` is not in the stream, so it shows the current value. `age` is reset to 0; its initialiser does not run. The surprise is `role`: a `final` field set to a compile-time constant is **inlined** by the compiler, so the constant is printed although the field was not restored.

---

**Q55 🟡: Predict the output — switch with patterns:**
```java
static String t(Object o) {
    return switch (o) {
        case Integer i when i > 10 -> "A";
        case Integer i -> "B";
        case CharSequence s -> "C" + s.length();
        default -> "D";
    };
}
System.out.println(t(11) + t(10) + t("ab") + t(new StringBuilder("abc")) + t(10L));
```
**Answer**:
```
ABC2C3D
```

`StringBuilder` is a `CharSequence` too. `10L` is a `Long`, not an `Integer`.

---

**Q56 🟡: Predict the output — text block indentation:**
```java
String s = """
      a
        b
      """;
System.out.println(s.length() + " " + s.lines().toList());
```
**Answer**:
```
6 [a,   b]
```

Six common spaces are removed. That leaves `a`, newline, two spaces, `b`, newline: 6 characters.

---

**Q57 🔴: Predict the output — `flip` forgotten:**
```java
ByteBuffer b = ByteBuffer.allocate(4);
b.put((byte) 1).put((byte) 2);
System.out.print(b.get() + " ");
b.flip();
System.out.println(b.remaining() + " " + b.get());
```
**Answer**:
```
0 3 1
```

Without `flip`, `get()` reads position 2, which is still 0, and moves on to 3. `flip()` then sets the limit to 3, so one unwritten byte is included.

---

**Q58 🟡: Predict the output — annotation retention:**
```java
@interface Hidden { }
@Retention(RetentionPolicy.RUNTIME) @interface Visible { }
@Hidden @Visible class T { }
System.out.println(T.class.getAnnotations().length + " " + T.class.isAnnotationPresent(Hidden.class));
```
**Answer**:
```
1 false
```

`Hidden` has the default `CLASS` retention, so reflection cannot see it.

---

**Q59 🔴: Predict the output — reflection and overloads:**
```java
class Calc {
    public String f(int x) { return "int"; }
    public String f(Integer x) { return "Integer"; }
    public String f(Object x) { return "Object"; }
}
Object c = new Calc();
System.out.println(Calc.class.getMethod("f", int.class).invoke(c, 5) + " "
    + Calc.class.getMethod("f", Integer.class).invoke(c, 5) + " "
    + Calc.class.getMethod("f", Object.class).invoke(c, 5));
```
**Answer**:
```
int Integer Object
```

You choose the overload yourself through the parameter types; the argument plays no part. `int.class` and `Integer.class` are different types.

---

**Q60 🟡: Predict the output — sequenced views:**
```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
List<Integer> rev = list.reversed();
list.add(4);
rev.add(0);
System.out.println(rev + " " + list);
```
**Answer**:
```
[4, 3, 2, 1, 0] [0, 1, 2, 3, 4]
```

`reversed()` is a live view. Adding at the **end** of the reversed view adds at the **start** of the original list.

---

> [!TIP]
> **Day 10 Completion Checklist** ✅
> - [ ] Can name the headline features of Java 9, 11, 17 and 21
> - [ ] Know the LTS versions and why companies move between them
> - [ ] Can explain modules, `requires`, `exports` and `opens`
> - [ ] Know five places where `var` is not allowed
> - [ ] Can write a record with validation and a defensive copy
> - [ ] Know why a record cannot be a JPA entity
> - [ ] Can write a sealed hierarchy with an exhaustive pattern `switch`
> - [ ] Know what sequenced collections added
> - [ ] Can list four problems of a Java 8 → 17 migration
> - [ ] Know what `transient`, `static` and `serialVersionUID` do
> - [ ] Can explain which constructors run during deserialization
> - [ ] Know how to protect a singleton with `readResolve`
> - [ ] Know why deserializing untrusted data is dangerous
> - [ ] Know byte vs character streams, and why the charset matters
> - [ ] Can explain `flip()`, and IO vs NIO
> - [ ] Can read a huge file with constant memory
> - [ ] Can create an object, call a private method and read an annotation by reflection
> - [ ] Know the three retention policies and the default
> - [ ] Know the four reference types and one use of each
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 11)**: SQL Fundamentals & Joins — DDL/DML/DCL/TCL, WHERE and NULL logic, GROUP BY and HAVING, every type of JOIN, subqueries, and set operations 🚀
