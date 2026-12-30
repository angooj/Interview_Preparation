# 📘 Day 25 — Mock Interview 1: Core Java, Collections & Java 8

**Duration**: ~5 hours (90 minutes interview, the rest is evaluation and closing gaps)
**Goal**: Answer 30 questions aloud under time pressure, solve small coding tasks while speaking, score yourself honestly, and know exactly which topics you must study again.

---

## 📑 Table of Contents

1. [How This Mock Interview Works](#1-how-this-mock-interview-works)
   - 1.1 Rules · 1.2 The 90 Minutes · 1.3 Points · 1.4 The Structure of a Good Answer
2. [Question Sheet](#2-question-sheet)
   - 2.1 Part A: Core Java and Collections · 2.2 Part B: Java 8 and Later · 2.3 Part C: Coding
3. [Model Answers: Core Java and Collections](#3-model-answers-core-java-and-collections) (questions 1–20)
4. [Model Answers: Java 8 and Later](#4-model-answers-java-8-and-later) (questions 21–30)
5. [Model Solutions: Coding](#5-model-solutions-coding) (tasks C1–C6, points, code review round)
6. [Excerpt From a Real Conversation](#6-excerpt-from-a-real-conversation)
7. [Evaluation and Gap Analysis](#7-evaluation-and-gap-analysis)
   - 7.1 Calculate Your Result · 7.2 From Points to a Plan · 7.3 The Most Common Gaps · 7.4 Second Round
8. [Common Mistakes in Technical Interviews (10)](#8-common-mistakes)
9. [Second Question Set & Answers (55+)](#9-interview-questions--answers)

> [!IMPORTANT]
> Do sections 1 and 2 first, **without** scrolling to the answers. A mock interview in which you read the answers at the same time only trains reading.

> [!NOTE]
> Every output in this file comes from running the code on Java 21. Where the result depends on timing, the program prints a comparison and no measured time.

---

## 1. How This Mock Interview Works

### 1.1 Rules

1. **Speak aloud.** In your head, every answer sounds complete.
2. **Use a timer** for each question. When the time is over, finish the sentence and go on.
3. **Record yourself** with the phone. You will need it in section 7.
4. **No looking things up.** If you do not know something, say what you would say in the interview.
5. **Write code on paper** or in an editor without completion.
6. **Do not repeat a question.** In the real interview, there is no second attempt either.

With a second person it is even better: they read the question, look at the clock and are allowed to ask "why?" twice.

### 1.2 The 90 Minutes

| Minute | Part | What to do |
|---|---|---|
| 0–2 | Introduction | The 30-second version from Day 23 |
| 2–35 | Part A | Questions 1–20 |
| 35–50 | Part B | Questions 21–30 |
| 50–55 | Break | Drink something, do not evaluate yet |
| 55–85 | Part C | Three of the six coding tasks, 10 minutes each |
| 85–90 | End | Ask two questions of your own, aloud |

The times of parts A and B are calculated from the question sheet:

```java
int[] a = {60, 90, 75, 60, 75, 75, 120, 60, 75, 60, 60, 75, 90, 90, 75, 90, 90, 60, 60, 75};
int[] b = {60, 45, 60, 75, 60, 75, 45, 60, 75, 90};
int think = 15;                                             // seconds to read the question and think
int ta = Arrays.stream(a).sum() + think * a.length, tb = Arrays.stream(b).sum() + think * b.length;
System.out.printf("part A: %d questions, %.0f minutes; part B: %d questions, %.0f minutes%n", a.length,
        ta / 60.0, b.length, tb / 60.0);
```
**Output**:
```
part A: 20 questions, 30 minutes; part B: 10 questions, 13 minutes
```

### 1.3 Points

Each question has three points that must appear in the answer. They are listed below each model answer. One point each.

| Points | Meaning | Mark |
|---|---|---|
| 3 | Complete and fluent, within the time | ✅ |
| 2 | Correct, but something important was missing | ⚠️ |
| 1 | The direction was right | ⚠️ |
| 0 | Wrong, or no answer | ❌ |

**Subtract one point** if you clearly went over the time, or if you only found the answer after a long pause. Be strict: the interviewer will be, too.

### 1.4 The Structure of a Good Answer

```
 1. Direct answer        one sentence that answers the question
 2. Explanation          how or why, two or three sentences
 3. Example or boundary  from the project, or: "but if …"
 4. Stop                 silence is all right
```

**Example** for "Is `HashMap` thread-safe?":

> *(1)* "No. *(2)* If two threads write at the same time, entries can be lost and the size can be wrong. *(3)* For shared data, I use `ConcurrentHashMap`, which locks only one bucket. As a local variable, a `HashMap` is no problem."

Fifteen seconds, four pieces of information, and a natural next question: "How does `ConcurrentHashMap` do it?"

---

## 2. Question Sheet

Start the timer. Write only the points into the last column.

### 2.1 Part A: Core Java and Collections

| # | Question | Time | Points (0–3) |
|---|---|---|---|
| 1 | JDK, JRE and JVM | 60 s | ☐ |
| 2 | The four OOP pillars | 90 s | ☐ |
| 3 | Overloading, overriding, static methods | 75 s | ☐ |
| 4 | `final`, `finally`, `finalize()` | 60 s | ☐ |
| 5 | Why is `String` immutable? The String pool | 75 s | ☐ |
| 6 | `==`, `equals()` and the `hashCode()` contract | 75 s | ☐ |
| 7 | How does `HashMap` work in Java 8? | 120 s | ☐ |
| 8 | `ArrayList` or `LinkedList`? | 60 s | ☐ |
| 9 | `ConcurrentHashMap`, `Hashtable`, `synchronizedMap` | 75 s | ☐ |
| 10 | Checked and unchecked exceptions | 60 s | ☐ |
| 11 | `try-with-resources` and `AutoCloseable` | 60 s | ☐ |
| 12 | Thread life cycle, `start()` and `run()` | 75 s | ☐ |
| 13 | Deadlock: detect and prevent | 90 s | ☐ |
| 14 | Generics: bounds, wildcards, PECS | 90 s | ☐ |
| 15 | Serialization, `transient`, `serialVersionUID` | 75 s | ☐ |
| 16 | `ThreadPoolExecutor`: core thread, queue or new thread? | 90 s | ☐ |
| 17 | `synchronized`, `ReentrantLock`, `volatile` | 90 s | ☐ |
| 18 | `thenApply()` or `thenCompose()`? | 60 s | ☐ |
| 19 | Fail-fast and fail-safe iterators | 60 s | ☐ |
| 20 | `Comparable` or `Comparator`? Sort by department, then salary descending | 75 s | ☐ |

### 2.2 Part B: Java 8 and Later

| # | Question | Time | Points (0–3) |
|---|---|---|---|
| 21 | Functional interfaces | 60 s | ☐ |
| 22 | Lambda: filter even numbers and find the sum | 45 s | ☐ |
| 23 | `map()` and `flatMap()` | 60 s | ☐ |
| 24 | Intermediate and terminal operations | 75 s | ☐ |
| 25 | Lazy evaluation in streams | 60 s | ☐ |
| 26 | `Optional` against `NullPointerException` | 75 s | ☐ |
| 27 | `orElse()` or `orElseGet()`? | 45 s | ☐ |
| 28 | Method references: four types | 60 s | ☐ |
| 29 | Default methods and the diamond problem | 75 s | ☐ |
| 30 | New in Java 9, 11, 17 and 21 | 90 s | ☐ |

### 2.3 Part C: Coding

Choose three. Ten minutes each. Speak while you write, and test with an example at the end.

| # | Task | Level |
|---|---|---|
| C1 | Find the first character in a text that appears only once | 🟢 |
| C2 | Group words that are anagrams of each other | 🟡 |
| C3 | Employees: the best-paid person of each department, with streams | 🟡 |
| C4 | Write a thread-safe counter for page views, and return the three most viewed pages | 🟡 |
| C5 | Producer and consumer with a limited buffer | 🔴 |
| C6 | An immutable class with a list as a field | 🟡 |

**Stop here until you have finished the interview.**

---

## 3. Model Answers: Core Java and Collections

Only open this section **after** you have answered aloud. The first paragraphs are what you say. The code is what you write if somebody asks for an example.

### 3.1 Question 1: JDK, JRE and JVM

**Say it** (about 60 seconds):

> The JVM runs bytecode. It loads classes, compiles hot code to machine code, and cleans up memory. The JRE is the JVM plus the standard library: enough to run a program. The JDK is the JRE plus tools for developers, such as `javac`, `jar` and `jdb`.
>
> Java source is compiled once to bytecode. The JVM is different for each operating system, the bytecode is not. That is why Java programs run everywhere.

**Show it:**

```java
System.out.println("specification: " + System.getProperty("java.specification.version"));
System.out.println("bytecode major version of this class: " + (44 + Runtime.version().feature()));
System.out.println("processors seen by the JVM: " + (Runtime.getRuntime().availableProcessors() > 0));
```
**Output**:
```
specification: 21
bytecode major version of this class: 65
processors seen by the JVM: true
```

| The interviewer asks next | Short answer |
|---|---|
| Is there still a separate JRE? | Oracle has not offered one since Java 11. With `jlink`, you build your own small runtime |
| Is Java compiled or interpreted? | Both: `javac` creates bytecode, the JVM interprets it first and compiles hot methods with the JIT |
| `UnsupportedClassVersionError`? | The class was compiled with a newer Java version than the one that runs it |

**Points** (one each): ☐ JVM runs bytecode · ☐ JRE = JVM + library · ☐ JDK = plus tools

**Study again**: Day 1, section 1

### 3.2 Question 2: The four OOP pillars

**Say it** (about 90 seconds):

> Encapsulation: the data is private, and access goes over methods that can check it. Abstraction: I show what something does and hide how. Inheritance: a class takes over fields and methods from another one. Polymorphism: the same call behaves differently, depending on the real object.
>
> In my project, there was a base class for assessments. The service calls `score()` without knowing which type it is. A new type did not change the service.

**Show it:**

```java
abstract class Assessment {                                 // abstraction: what, not how
    private int answers;                                    // encapsulation
    void answer(int points) {
        if (points < 0) throw new IllegalArgumentException("negative points");
        answers += points;
    }
    protected int answers() { return answers; }
    abstract String result();
}
// inheritance
class Pain extends Assessment {
    String result() { return answers() >= 7 ? "strong pain" : "light pain"; }
}
class FallRisk extends Assessment { String result() { return "fall risk " + answers() * 2; } }

// polymorphism
for (Assessment a : List.of(new Pain(), new FallRisk())) { a.answer(8); System.out.println(a.result()); }
```
**Output**:
```
strong pain
fall risk 16
```

| The interviewer asks next | Short answer |
|---|---|
| Abstraction or encapsulation: what is the difference? | Abstraction hides **complexity** (design), encapsulation hides **data** (implementation) |
| Why composition over inheritance? | Less connected, exchangeable at runtime, no surprise when the superclass changes |
| Abstract class or interface? | Common state and code: abstract class. An ability for different classes: interface |

**Points** (one each): ☐ four names with one sentence each · ☐ one own example · ☐ polymorphism explained with the real object

**Study again**: Day 1, sections 7–11

### 3.3 Question 3: Overloading, overriding, static methods

**Say it** (about 75 seconds):

> Overloading: same name, different parameters, in one class. The compiler decides which one is called. Overriding: a subclass replaces a method with the same signature. The JVM decides at runtime by the real object.
>
> A static method cannot be overridden. If the subclass has the same one, it is only hidden, and the type of the variable decides.

**Show it:**

```java
class Base {
    static String kind() { return "Base"; }
    String name() { return "base"; }
    String show(Object o) { return "object"; }
    String show(String s) { return "string"; }
}
class Child extends Base {
    static String kind() { return "Child"; }                // hiding, not overriding
    @Override String name() { return "child"; }
}
Base b = new Child();
Object text = "hi";
System.out.println(b.name() + " " + ((Base) new Child()).kind() + " " + b.show("hi") + " " + b.show(text));
```
**Output**:
```
child Base string object
```

The last value is `object`: overloading looks at the type of the **variable**, and this is `Object`.

| The interviewer asks next | Short answer |
|---|---|
| May the return type change? | When overriding yes, to a subtype (*covariant*). When overloading, the return type alone is not enough |
| May the visibility change? | Only to more visible |
| Can you override private or final methods? | No. Private ones are not visible, final ones are forbidden |

**Points** (one each): ☐ compiler versus runtime · ☐ static is hidden, not overridden · ☐ one rule about exceptions or visibility

**Study again**: Day 1, section 10

### 3.4 Question 4: `final`, `finally`, `finalize()`

**Say it** (about 60 seconds):

> `final` is a keyword: a variable is assigned only once, a method cannot be overridden, a class cannot be extended. `finally` is a block that runs after `try`, with or without an exception. `finalize()` was a method that the garbage collector could call before removing an object.
>
> `finalize()` has been deprecated since Java 9, because nobody knows when it runs, or whether it runs at all. Today I use try-with-resources.

**Show it:**

```java
static int test() {
    int x = 1;
    try { return x; } finally { x = 2; System.out.println("finally runs, x = " + x); }
}
System.out.println("returned: " + test());
final List<String> list = new ArrayList<>();
list.add("allowed");                                        // the reference is final, not the content
System.out.println(list);
```
**Output**:
```
finally runs, x = 2
returned: 1
[allowed]
```

| The interviewer asks next | Short answer |
|---|---|
| When does `finally` not run? | `System.exit()`, a crash of the JVM, or an endless loop in `try` |
| What happens with `return` in `finally`? | It replaces the value and swallows an exception. Never do this |
| What does *effectively final* mean? | A variable that is never changed. Lambdas may use it without the word `final` |

**Points** (one each): ☐ three clear meanings · ☐ reference is final, not the object · ☐ `finalize` is deprecated

**Study again**: Day 1, section 14 and Day 3, section 2

### 3.5 Question 5: Why is `String` immutable? The String pool

**Say it** (about 75 seconds):

> Once created, a `String` never changes. There are four reasons: literals can be shared in a pool, a string is thread-safe without a lock, the hash can be stored, and nobody can change a file name or a user name after it has been checked.
>
> The pool is part of the heap. Literals go there automatically. `new String("a")` always creates another object, and `intern()` returns the one from the pool.

**Show it:**

```java
String a = "ward", b = "ward", c = new String("ward");
String part = "wa", d = part + "rd";
final String fixed = "wa"; String e = fixed + "rd";         // constant, joined by the compiler
System.out.println((a == b) + " " + (a == c) + " " + (a == c.intern()) + " " + (a == d) + " " + (a == e));
String s = "icu"; s.toUpperCase();
System.out.println(s);                                      // unchanged: the result was thrown away
```
**Output**:
```
true false true false true
icu
```

| The interviewer asks next | Short answer |
|---|---|
| How many objects does `new String("x")` create? | Up to two: the literal in the pool, if it is not there yet, and the new object |
| `StringBuilder` or `StringBuffer`? | `StringBuilder`: faster, not synchronized. `StringBuffer` is hardly needed any more |
| Why not a `String` for passwords? | It cannot be erased and stays in memory. `char[]` can be overwritten |

**Points** (one each): ☐ two reasons for immutability · ☐ pool and literal · ☐ `new` creates another object

**Study again**: Day 2, section 1

### 3.6 Question 6: `==`, `equals()` and the `hashCode()` contract

**Say it** (about 75 seconds):

> `==` compares references for objects and values for primitives. `equals()` compares the content, if the class overrides it. Otherwise it is the same as `==`.
>
> The contract: if two objects are equal, they must have the same hash code. The other direction does not apply: different objects may have the same hash code. If I override only `equals`, a `HashMap` or `HashSet` does not find my object any more.

**Show it:**

```java
class Bad {
    final int id;
    Bad(int id) { this.id = id; }
    @Override public boolean equals(Object o) { return o instanceof Bad b && b.id == id; }
}
record Good(int id) {}

var bad = new HashSet<Object>(); bad.add(new Bad(1)); bad.add(new Bad(1));
var good = new HashSet<Object>(); good.add(new Good(1)); good.add(new Good(1));
System.out.println("equal: " + new Bad(1).equals(new Bad(1)) + ", in the set: " + bad.size());
System.out.println("record: " + good.size());
System.out.println("same hash, not equal: " + ("Aa".hashCode() == "BB".hashCode()));
```
**Output**:
```
equal: true, in the set: 2
record: 1
same hash, not equal: true
```

| The interviewer asks next | Short answer |
|---|---|
| What is wrong with a constant hash code? | Allowed, but all objects land in one bucket: O(log n) or O(n) instead of O(1) |
| `getClass()` or `instanceof` in `equals`? | `getClass()` is stricter; `instanceof` allows subclasses, then use a `final` method. For JPA proxies `instanceof` |
| What if a field changes after inserting into a `HashSet`? | The object is in the wrong bucket and cannot be found |

**Points** (one each): ☐ reference versus content · ☐ equal → same hash · ☐ effect in a `HashMap`

**Study again**: Day 3, section 4

### 3.7 Question 7: How does `HashMap` work in Java 8?

**Say it** (about 120 seconds):

> A `HashMap` has an array of buckets, 16 at the beginning. For `put`, it mixes the hash code of the key and takes the index with `(n - 1) & hash`. If the bucket is empty, the entry goes in. If there is a key with the same hash and `equals` is true, the value is replaced. Otherwise it is a collision, and the entry is added to a linked list.
>
> If a list reaches 8 entries and the table has at least 64 buckets, it becomes a red-black tree. So the worst case is O(log n) instead of O(n). If more than 75 % are full, the table doubles in size, and the entries are distributed again.

**Show it:**

```java
static int index(Object key, int n) { int h = key.hashCode(); return (h ^ (h >>> 16)) & (n - 1); }
for (String k : List.of("Aa", "BB", "Asha", "Ravi")) System.out.print(k + "→" + index(k, 16) + "  ");
System.out.println();

record Slow(int id) implements Comparable<Slow> {           // all in ONE bucket
    static int compared;
    public int hashCode() { return 1; }
    public int compareTo(Slow o) { compared++; return Integer.compare(id, o.id); }
}
var map = new HashMap<Slow, Integer>();
for (int i = 0; i < 1000; i++) map.put(new Slow(i), i);
Slow.compared = 0;
map.get(new Slow(777));
System.out.println("1000 entries in one bucket, comparisons for one get: "
        + (Slow.compared <= 20 ? "at most 20 (tree)" : "many"));
```
**Output**:
```
Aa→0  BB→0  Asha→4  Ravi→4  
1000 entries in one bucket, comparisons for one get: at most 20 (tree)
```

| The interviewer asks next | Short answer |
|---|---|
| Why is the size always a power of two? | Then `hash & (n - 1)` replaces the slow `%`, and with doubling, each entry stays or moves by exactly the old size |
| Why load factor 0.75? | Compromise between memory and collisions |
| Is `null` allowed as a key? | Yes, one; it is in bucket 0. Not in `ConcurrentHashMap` and `Hashtable` |
| Two threads write at the same time? | Lost entries, wrong size. Use `ConcurrentHashMap` |

**Points** (one each): ☐ bucket index from the hash · ☐ list → tree at 8 (table ≥ 64) · ☐ resize at 75 %

**Study again**: Day 4, section 4

### 3.8 Question 8: `ArrayList` or `LinkedList`?

**Say it** (about 60 seconds):

> `ArrayList` is an array that grows by about 50 %. Access by index is O(1), adding at the end is O(1) on average, inserting in the middle is O(n), because everything behind it moves. `LinkedList` consists of nodes with two references. Adding at the ends is O(1), but access by index is O(n).
>
> In practice I almost always take `ArrayList`. Its elements are next to each other in memory. For a queue, I take `ArrayDeque`.

**Show it:**

```java
int n = 20_000;
var array = new ArrayList<Integer>(); var linked = new LinkedList<Integer>();
for (int i = 0; i < n; i++) { array.add(i); linked.add(i); }
long t = System.nanoTime();
long s1 = 0;
for (int i = 0; i < n; i++) s1 += array.get(i);
long a = System.nanoTime() - t;
t = System.nanoTime();
long s2 = 0;
for (int i = 0; i < n; i++) s2 += linked.get(i);
long l = System.nanoTime() - t;
System.out.println("same sum: " + (s1 == s2) + ", get(i) in a loop: LinkedList is "
        + (l > a * 10 ? "more than 10 times slower" : "similar"));
```
**Output**:
```
same sum: true, get(i) in a loop: LinkedList is more than 10 times slower
```

| The interviewer asks next | Short answer |
|---|---|
| When is `LinkedList` really better? | Very seldom: many changes with an iterator in the middle of a long list |
| What does `ArrayList` do when it is full? | New array with 1.5 times the size, copy everything. With a known size: `new ArrayList<>(n)` |
| Remove elements in a loop? | `removeIf`, or `Iterator.remove()` |

**Points** (one each): ☐ array versus nodes · ☐ complexity of get and insert · ☐ clear recommendation

**Study again**: Day 4, section 2

### 3.9 Question 9: `ConcurrentHashMap`, `Hashtable`, `synchronizedMap`

**Say it** (about 75 seconds):

> `Hashtable` and `Collections.synchronizedMap` use one lock for the whole map. Only one thread can do something at a time. `ConcurrentHashMap` locks only a single bucket when writing, and an empty bucket is filled without a lock, with CAS. Reading does not lock at all.
>
> In addition, it has atomic methods such as `computeIfAbsent` and `merge`. That is important, because `get` and then `put` are two steps, and another thread can come in between.

**Show it:**

```java
var map = new ConcurrentHashMap<String, Integer>(Map.of("a", 0, "b", 0));
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 10_000; i++) pool.submit(() -> {
        map.put("a", map.get("a") + 1);                     // ❌ two steps
        map.merge("b", 1, Integer::sum);                    // ✅ atomic
    });
}
System.out.println("get + put correct: " + (map.get("a") == 10_000) + ", merge correct: "
        + (map.get("b") == 10_000));
try { map.put(null, 1); } catch (NullPointerException e) { System.out.println("no null keys"); }
```
**Output**:
```
get + put correct: false, merge correct: true
no null keys
```

A correct result of `get + put` in a small test proves nothing. The error depends on timing.

| The interviewer asks next | Short answer |
|---|---|
| Why no `null`? | `get` returning `null` would be ambiguous: missing, or stored as null? |
| What did Java 7 do? | 16 segments with one lock each. Since Java 8, one lock per bucket |
| Is `size()` exact? | Only an estimate while other threads write |

**Points** (one each): ☐ one lock versus one per bucket · ☐ reading without a lock · ☐ atomic methods needed for two steps

**Study again**: Day 5, section 1

### 3.10 Question 10: Checked and unchecked exceptions

**Say it** (about 60 seconds):

> Checked exceptions extend `Exception`. The compiler forces me to catch or declare them, for example `IOException`. They stand for problems outside my program. Unchecked ones extend `RuntimeException`, for example `NullPointerException` or `IllegalArgumentException`. Usually they are programming errors or violated rules.
>
> In Spring projects, I write my own exceptions as unchecked. Then the method signatures stay clean, and `@Transactional` rolls back by default.

**Show it:**

```java
class PatientNotFound extends RuntimeException {
    PatientNotFound(long id, Throwable cause) { super("patient " + id + " not found", cause); }
}
static void load(long id) {
    try { throw new IOException("connection lost"); }
    catch (IOException e) { throw new PatientNotFound(id, e); }                // keep the cause!
}
try { load(7); } catch (PatientNotFound e) { System.out.println(e.getMessage() + " ← " + e.getCause()); }
```
**Output**:
```
patient 7 not found ← java.io.IOException: connection lost
```

| The interviewer asks next | Short answer |
|---|---|
| Where does `Error` belong? | Neither: serious problems of the JVM, such as `OutOfMemoryError`. Do not catch it |
| `throw` or `throws`? | `throw` triggers one, `throws` announces it in the signature |
| What is bad about `catch (Exception e) {}`? | The error disappears, and nobody finds the reason |

**Points** (one each): ☐ compiler forces checked ones · ☐ two examples each · ☐ cause is passed on

**Study again**: Day 3, sections 1 and 3

### 3.11 Question 11: `try-with-resources` and `AutoCloseable`

**Say it** (about 60 seconds):

> Everything that implements `AutoCloseable` can stand in the brackets after `try`. It is closed automatically at the end, also after an exception, in reverse order of opening.
>
> If closing fails as well, the first exception remains the main one. The second one is attached as *suppressed*. With the old `finally`, the original error was often lost.

**Show it:**

```java
class Res implements AutoCloseable {
    final String name;
    Res(String name) { this.name = name; System.out.println("open " + name); }
    public void close() {
        System.out.println("close " + name);
        throw new IllegalStateException("closing " + name);
    }
}
try (var a = new Res("A"); var b = new Res("B")) { throw new RuntimeException("work failed"); }
catch (RuntimeException e) {
    System.out.println(e.getMessage() + ", suppressed: "
            + Arrays.stream(e.getSuppressed()).map(Throwable::getMessage).toList());
}
```
**Output**:
```
open A
open B
close B
close A
work failed, suppressed: [closing B, closing A]
```

| The interviewer asks next | Short answer |
|---|---|
| `Closeable` or `AutoCloseable`? | `Closeable` is older, for I/O, throws `IOException`, and may be called several times |
| What if the resource is `null`? | It is simply not closed; no error |
| Can I use an existing variable? | Since Java 9 yes, if it is effectively final |

**Points** (one each): ☐ `AutoCloseable` · ☐ reverse order · ☐ suppressed exceptions

**Study again**: Day 3, section 2

### 3.12 Question 12: Thread life cycle, `start()` and `run()`

**Say it** (about 75 seconds):

> A thread has six states: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING and TERMINATED. After `start()`, it is RUNNABLE, whether it is running or waiting for the processor. BLOCKED means waiting for a `synchronized` lock. WAITING means waiting for another thread, for example with `join`.
>
> `start()` creates a new thread that calls `run()`. If I call `run()` directly, it is a normal method call in the present thread.

**Show it:**

```java
var lock = new Object();
Thread t = new Thread(() -> { synchronized (lock) { } }, "worker");
System.out.print(t.getState() + " ");
synchronized (lock) {
    t.start();
    while (t.getState() != Thread.State.BLOCKED) Thread.onSpinWait();
    System.out.print(t.getState() + " ");
}
t.join();
System.out.println(t.getState());
new Thread(() -> System.out.println("run() in " + Thread.currentThread().getName()), "other").run();
try { t.start(); } catch (IllegalThreadStateException e) {
    System.out.println("a thread can only be started once");
}
```
**Output**:
```
NEW BLOCKED TERMINATED
run() in main
a thread can only be started once
```

| The interviewer asks next | Short answer |
|---|---|
| `sleep()` or `wait()`? | `sleep` keeps the lock; `wait` releases it and needs `synchronized` |
| `Runnable` or `Callable`? | `Callable` returns a value and may throw checked exceptions |
| How do you stop a thread? | `interrupt()`, and the thread must react to it. Not `stop()` |

**Points** (one each): ☐ six states · ☐ BLOCKED versus WAITING · ☐ `run()` creates no thread

**Study again**: Day 6, sections 2–4

### 3.13 Question 13: Deadlock: detect and prevent

**Say it** (about 90 seconds):

> A deadlock means that two threads wait for each other for ever. Thread 1 has lock A and wants B, thread 2 has B and wants A. Four conditions must be true together: mutual exclusion, hold and wait, no taking away, and a circle.
>
> I break the circle: always take the locks in the same order. Or use `tryLock` with a time limit. I find one with a thread dump, `jstack` or `jcmd`. The JVM itself writes *Found one Java-level deadlock*.

**Show it:**

```java
record Account(int id, ReentrantLock lock, int[] money) {
    Account(int id) { this(id, new ReentrantLock(), new int[]{1000}); }
}
static void transfer(Account from, Account to, int sum) {
    // ALWAYS the smaller ID first
    Account first = from.id() < to.id() ? from : to, second = first == from ? to : from;
    first.lock().lock();
    try {
        second.lock().lock();
        try { from.money()[0] -= sum; to.money()[0] += sum; } finally { second.lock().unlock(); }
    }
    finally { first.lock().unlock(); }
}
var a = new Account(1); var b = new Account(2);
try (var pool = Executors.newFixedThreadPool(4)) {
    for (int i = 0; i < 1000; i++) {
        pool.submit(() -> transfer(a, b, 1));
        pool.submit(() -> transfer(b, a, 1));
    }
}
System.out.println("finished, balances " + a.money()[0] + " " + b.money()[0]);
```
**Output**:
```
finished, balances 1000 1000
```

| The interviewer asks next | Short answer |
|---|---|
| What is a livelock? | The threads work and react to each other, but nobody makes progress |
| What is starvation? | A thread never gets its turn, for example because others always overtake it |
| Can a deadlock happen in a thread pool? | Yes: a task waits for a second task in the same full pool |

**Points** (one each): ☐ definition with two locks · ☐ fixed order · ☐ thread dump

**Study again**: Day 6, section 7

### 3.14 Question 14: Generics: bounds, wildcards, PECS

**Say it** (about 90 seconds):

> Generics let the compiler check types, so I need no casts. `<T extends Number>` is a bound: T must be a number. `? extends T` means *some subtype*: I can read a T from it but add nothing. `? super T` means *some supertype*: I can add a T, but only read `Object`.
>
> The rule is PECS: *producer extends, consumer super*. `Collections.copy` is the classic example. At runtime, the types are erased. A `List<String>` and a `List<Integer>` are the same class.

**Show it:**

```java
static <T> void copy(List<? extends T> from, List<? super T> to) { for (T t : from) to.add(t); }
static <T extends Comparable<? super T>> T max(Collection<? extends T> c) {
    var it = c.iterator(); T best = it.next();
    while (it.hasNext()) { T x = it.next(); if (x.compareTo(best) > 0) best = x; }
    return best;
}
var target = new ArrayList<Number>(List.of(0.5));
copy(List.of(1, 2, 3), target);                             // Integer → Number
System.out.println(target + " max " + max(List.of(4, 9, 2)));
System.out.println(new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass());
```
**Output**:
```
[0.5, 1, 2, 3] max 9
true
```

| The interviewer asks next | Short answer |
|---|---|
| Is `List<Integer>` a `List<Number>`? | No, otherwise somebody could add a `Double`. But it is a `List<? extends Number>` |
| Why can't you write `new T()`? | T is erased; the JVM does not know the class. Pass a `Supplier<T>` |
| `List<?>` or `List<Object>`? | `List<?>` accepts every list, but you cannot add anything to it |

**Points** (one each): ☐ compile-time safety · ☐ PECS with an example · ☐ type erasure

**Study again**: Day 5, section 3

### 3.15 Question 15: Serialization, `transient`, `serialVersionUID`

**Say it** (about 75 seconds):

> Serialization turns an object into bytes, for a file or the network. The class implements `Serializable`, which has no methods. Fields with `transient` are left out, for example a password, and have their default value afterwards. Static fields are not saved either.
>
> The `serialVersionUID` is the version of the class. If it does not match when reading, there is an `InvalidClassException`. Without my own value, the compiler calculates one, and each change of the class can break old data. Today, I would rather use JSON: readable and safer.

**Show it:**

```java
class Login implements Serializable {
    private static final long serialVersionUID = 1L;
    String user = "asha"; transient String password = "secret"; transient int tries = 3;
}
var bytes = new ByteArrayOutputStream();
new ObjectOutputStream(bytes).writeObject(new Login());
var back = (Login) new ObjectInputStream(new ByteArrayInputStream(bytes.toByteArray())).readObject();
System.out.println(back.user + " " + back.password + " " + back.tries);
```
**Output**:
```
asha null 0
```

| The interviewer asks next | Short answer |
|---|---|
| Is the constructor called when reading? | Not that of the serializable class, only that of the first superclass that is not serializable |
| Why is it dangerous? | Data from outside can create any classes and execute code. Never read unknown data in this way |
| `Externalizable`? | I write and read everything myself; needs a public constructor without parameters |

**Points** (one each): ☐ `Serializable` marker · ☐ `transient` → default value · ☐ version number and exception

**Study again**: Day 10, section 6

### 3.16 Question 16: `ThreadPoolExecutor`: core thread, queue or new thread?

**Say it** (about 90 seconds):

> The order surprises many people. First: if fewer threads than *core* are running, a new one is started, even if others are idle. Second: otherwise, the task goes into the queue. Third: only if the queue is full, more threads are started, up to *maximum*. Fourth: if that is full as well, the task is rejected.
>
> That means: with an unlimited queue, as in `newFixedThreadPool`, there are never more than *core* threads, and memory can fill up. In production, I use a limited queue and `CallerRunsPolicy`.

**Show it:**

```java
var release = new CountDownLatch(1);
var pool = new ThreadPoolExecutor(2, 4, 1, TimeUnit.SECONDS, new ArrayBlockingQueue<>(3));
for (int i = 1; i <= 8; i++) {
    try {
        pool.execute(() -> { try { release.await(); } catch (InterruptedException e) { } });
        System.out.println("task " + i + ": threads " + pool.getPoolSize() + ", queue "
                + pool.getQueue().size());
    }
    catch (RejectedExecutionException e) { System.out.println("task " + i + ": rejected"); }
}
release.countDown(); pool.shutdown();
```
**Output**:
```
task 1: threads 1, queue 0
task 2: threads 2, queue 0
task 3: threads 2, queue 1
task 4: threads 2, queue 2
task 5: threads 2, queue 3
task 6: threads 3, queue 3
task 7: threads 4, queue 3
task 8: rejected
```

| The interviewer asks next | Short answer |
|---|---|
| How many threads for calculations? | About the number of processors. For waiting (database, network), clearly more |
| Which rejection policies are there? | Abort (exception), CallerRuns, Discard, DiscardOldest |
| `shutdown()` or `shutdownNow()`? | The first finishes what is open. The second interrupts and returns the waiting tasks |
| And virtual threads? | No pool: one per task, since Java 21 |

**Points** (one each): ☐ core → queue → maximum → reject · ☐ unlimited queue is dangerous · ☐ one rejection policy

**Study again**: Day 7, section 1

### 3.17 Question 17: `synchronized`, `ReentrantLock`, `volatile`

**Say it** (about 90 seconds):

> `volatile` guarantees visibility: a change is seen by other threads immediately. But it does not make `count++` atomic. `synchronized` guarantees both, visibility and that only one thread is inside. The lock is released automatically.
>
> `ReentrantLock` can do the same and more: `tryLock` with a time limit, interruptible waiting, fairness, several conditions. In return, I must release it in `finally`. I take `volatile` for a flag, `synchronized` for short simple sections, the lock if I need its functions, and an `AtomicInteger` for counters.

**Show it:**

```java
class Counter {
    volatile int unsafe; int safe; final AtomicInteger atomic = new AtomicInteger();
    void hit() { unsafe++; atomic.incrementAndGet(); synchronized (this) { safe++; } }
}
var c = new Counter();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 8; i++) pool.submit(() -> { for (int k = 0; k < 50_000; k++) c.hit(); });
}
System.out.println("volatile++ correct: " + (c.unsafe == 400_000) + ", synchronized: " + c.safe
        + ", atomic: " + c.atomic);

var lock = new ReentrantLock(); lock.lock();
var other = CompletableFuture.supplyAsync(() -> lock.tryLock() ? "got it" : "busy, I do something else");
System.out.println(other.join()); lock.unlock();
```
**Output**:
```
volatile++ correct: false, synchronized: 400000, atomic: 400000
busy, I do something else
```

| The interviewer asks next | Short answer |
|---|---|
| What does *reentrant* mean? | The same thread may take the lock again, without blocking itself |
| On what does a `static synchronized` method lock? | On the `Class` object, a normal one on `this` |
| When `ReadWriteLock`? | Many readers, few writers, and longer sections |

**Points** (one each): ☐ `volatile` = visibility only · ☐ `synchronized` = also exclusion · ☐ `unlock` in `finally`

**Study again**: Day 6, sections 5–6 and Day 7, section 3

### 3.18 Question 18: `thenApply()` or `thenCompose()`?

**Say it** (about 60 seconds):

> `thenApply` transforms the result with a normal function, like `map` in a stream. `thenCompose` is for a function that itself returns a `CompletableFuture`, like `flatMap`. With `thenApply`, I would get a future inside a future.
>
> For two independent calls, I use `thenCombine`. Errors are handled by `exceptionally` or `handle`.

**Show it:**

```java
static CompletableFuture<Integer> findId(String name) {
    return CompletableFuture.supplyAsync(() -> name.length());
}
static CompletableFuture<String> loadChart(int id) { return CompletableFuture.supplyAsync(() -> "chart " + id); }

System.out.println(findId("Asha").thenApply(id -> id * 10).join());
System.out.println(findId("Asha").thenCompose(id -> loadChart(id)).join());
System.out.println(findId("Asha").thenCombine(loadChart(9), (id, chart) -> id + " + " + chart).join());
System.out.println(CompletableFuture.supplyAsync(() -> {
    if (true) throw new IllegalStateException("down");
    return "x";
}).exceptionally(e -> e.getClass().getSimpleName() + " / " + e.getCause().getMessage()).join());
```
**Output**:
```
40
chart 4
4 + chart 9
CompletionException / down
```

| The interviewer asks next | Short answer |
|---|---|
| `join()` or `get()`? | Same effect; `get` throws checked exceptions |
| In which thread does it run? | Without an executor in the common pool. For database and network, pass your own |
| How do you wait for many? | `CompletableFuture.allOf(...)`, then `join` on each one |

**Points** (one each): ☐ `map` versus `flatMap` · ☐ `thenCombine` for two · ☐ error handling

**Study again**: Day 7, section 2

### 3.19 Question 19: Fail-fast and fail-safe iterators

**Say it** (about 60 seconds):

> Fail-fast iterators, for example of `ArrayList` and `HashMap`, remember the number of changes. If the collection is changed during the loop by something other than the iterator, they throw a `ConcurrentModificationException` at the next step. This also happens with a single thread.
>
> Fail-safe, or more exactly *weakly consistent*, are the collections from `java.util.concurrent`. `CopyOnWriteArrayList` works on a copy, `ConcurrentHashMap` shows changes or not, but never throws.

**Show it:**

```java
var list = new ArrayList<>(List.of("a", "b", "c", "d"));
try { for (String s : list) if (s.equals("a")) list.remove(s); }
catch (ConcurrentModificationException e) {
    System.out.println("ArrayList: " + e.getClass().getSimpleName() + ", list " + list);
}

var copy = new CopyOnWriteArrayList<>(List.of("a", "b", "c", "d"));
for (String s : copy) if (s.equals("a")) copy.remove(s);
System.out.println("CopyOnWrite: " + copy);
list.removeIf(s -> s.equals("b"));
System.out.println("removeIf: " + list);
```
**Output**:
```
ArrayList: ConcurrentModificationException, list [b, c, d]
CopyOnWrite: [b, c, d]
removeIf: [c, d]
```

| The interviewer asks next | Short answer |
|---|---|
| Is the exception guaranteed? | No, only *best effort*. If the second-last element is removed, the loop simply ends |
| How do you delete correctly? | `removeIf`, `Iterator.remove()`, or collect and `removeAll` |
| The price of `CopyOnWriteArrayList`? | Each write copies the whole array. Only for many readers |

**Points** (one each): ☐ counter of changes · ☐ also with one thread · ☐ a correct way to delete

**Study again**: Day 4, section 5

### 3.20 Question 20: `Comparable` or `Comparator`? Sort by department, then salary descending

**Say it** (about 75 seconds):

> `Comparable` is the natural order **inside** the class, with `compareTo`, and there is only one. `Comparator` is an order **from outside**, and there can be as many as I like. For employees, I would write a comparator here, because this order is only needed for one report.

**Show it:**

```java
record Employee(String name, String dept, int salary) {}
var staff = List.of(new Employee("Asha", "IT", 120), new Employee("Dev", "HR", 70),
        new Employee("Bilal", "IT", 90), new Employee("Esha", "HR", 75), new Employee("Chitra", "IT", 90));
staff.stream().sorted(Comparator.comparing(Employee::dept)
        .thenComparing(Employee::salary, Comparator.reverseOrder()).thenComparing(Employee::name))
        .forEach(e -> System.out.print(e.dept() + "/" + e.name() + "/" + e.salary() + "  "));
System.out.println();
```
**Output**:
```
HR/Esha/75  HR/Dev/70  IT/Asha/120  IT/Bilal/90  IT/Chitra/90  
```

| The interviewer asks next | Short answer |
|---|---|
| What goes wrong with `.thenComparing(Employee::salary).reversed()`? | `reversed()` turns around the **whole** comparison, also the department |
| Why not `a.salary - b.salary`? | Overflow with large or negative numbers. `Integer.compare` |
| Where do `null` values go? | `Comparator.nullsLast(...)` |

**Points** (one each): ☐ natural versus external order · ☐ correct chain · ☐ `reversed` trap

**Study again**: Day 4, section 6

---

## 4. Model Answers: Java 8 and Later

### 4.1 Question 21: Functional interfaces

**Say it** (about 60 seconds):

> A functional interface has exactly one abstract method, so a lambda can stand for it. Default and static methods do not count. The annotation `@FunctionalInterface` lets the compiler check it.
>
> The four most important ones: `Predicate<T>` tests and returns a boolean, `Function<T,R>` transforms, `Consumer<T>` uses something up, `Supplier<T>` provides something. In addition, there are the variants for two parameters and for primitives.

**Show it:**

```java
Predicate<String> isEmpty = String::isBlank;
Function<String, Integer> length = String::length;
Consumer<String> print = s -> System.out.print(s + " ");
Supplier<List<String>> create = ArrayList::new;
print.accept("" + isEmpty.negate().test("x"));
print.accept("" + length.andThen(n -> n * 2).apply("abc"));
print.accept("" + create.get());
System.out.println();
```
**Output**:
```
true 6 [] 
```

| The interviewer asks next | Short answer |
|---|---|
| Is `Comparator` a functional interface? It has two abstract methods. | Yes. `equals` comes from `Object` and does not count |
| Why `IntPredicate`? | No boxing from `int` to `Integer` |
| `Runnable` or `Supplier<Void>`? | `Runnable`: no parameter, no result |

**Points** (one each): ☐ one abstract method · ☐ four with their purpose · ☐ annotation is optional

**Study again**: Day 8, section 3

### 4.2 Question 22: Lambda: filter even numbers and find the sum

**Say it** (about 45 seconds):

> I create a stream, filter with a predicate, and change to an `IntStream`, because this has `sum()`. With `reduce` it would also work, but with more boxing.

**Show it:**

```java
var numbers = List.of(3, 8, 5, 2, 10);
System.out.println(numbers.stream().filter(n -> n % 2 == 0).mapToInt(Integer::intValue).sum());
System.out.println(numbers.stream().filter(n -> n % 2 == 0).reduce(0, Integer::sum));
System.out.println(IntStream.of(-3, -2).filter(n -> n % 2 != 0).sum() + " " + (-3 % 2 == 1));
```
**Output**:
```
20
20
-3 false
```

| The interviewer asks next | Short answer |
|---|---|
| How do you test for odd numbers? | `n % 2 != 0`. With `== 1`, negative numbers are lost |
| What if the sum becomes too large? | `mapToLong` |
| And the average? | `mapToInt(...).average()` returns an `OptionalDouble`, because the list can be empty |

**Points** (one each): ☐ correct filter · ☐ `mapToInt().sum()` · ☐ says something about an empty list (0)

**Study again**: Day 8, section 12

### 4.3 Question 23: `map()` and `flatMap()`

**Say it** (about 60 seconds):

> `map` turns each element into exactly one other element. `flatMap` turns each element into a stream and joins all these streams into one. I need it for nested lists, or if an element can produce zero, one or many results.

**Show it:**

```java
record Patient(String name, List<String> allergies) {}
var patients = List.of(new Patient("Asha", List.of("latex", "nuts")), new Patient("Ravi", List.of()),
        new Patient("Meera", List.of("nuts")));
System.out.println(patients.stream().map(Patient::allergies).toList());
System.out.println(patients.stream().flatMap(p -> p.allergies().stream()).distinct().sorted().toList());
System.out.println(Optional.of("7").flatMap(s -> Optional.of(Integer.parseInt(s))) + " "
        + Optional.of("7").map(s -> Optional.of(Integer.parseInt(s))));
```
**Output**:
```
[[latex, nuts], [], [nuts]]
[latex, nuts]
Optional[7] Optional[Optional[7]]
```

| The interviewer asks next | Short answer |
|---|---|
| What is `mapMulti`? | Since Java 16: like `flatMap`, but with a consumer instead of small streams |
| How do you count words in lines? | `lines.flatMap(l -> Arrays.stream(l.split(" ")))`, then `groupingBy` |
| And with `Optional`? | `flatMap` if the function already returns an `Optional` |

**Points** (one each): ☐ 1:1 versus 1:n · ☐ example with nested lists · ☐ `Optional.flatMap`

**Study again**: Day 8, section 6

### 4.4 Question 24: Intermediate and terminal operations

**Say it** (about 75 seconds):

> Intermediate operations return a stream again and are lazy: `filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `peek`. Terminal operations start the processing and return a result or nothing: `collect`, `forEach`, `reduce`, `count`, `anyMatch`, `findFirst`, `toList`.
>
> After a terminal operation, the stream is used up. A second one throws an `IllegalStateException`.

**Show it:**

```java
var stream = Stream.of(1, 2, 3).peek(n -> System.out.print("[" + n + "]"));
System.out.println("nothing has happened yet");
System.out.println(stream.anyMatch(n -> n == 2));
try { stream.count(); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
nothing has happened yet
[1][2]true
stream has already been operated upon or closed
```

| The interviewer asks next | Short answer |
|---|---|
| Which intermediate operations are *stateful*? | `sorted`, `distinct`, `limit`, `skip`: they must remember other elements |
| What does short-circuiting mean? | `anyMatch`, `findFirst`, `limit` stop as soon as the result is clear |
| `peek` for real work? | No, only for looking. With `count()`, it may be skipped completely |

**Points** (one each): ☐ five of each kind · ☐ lazy · ☐ used up afterwards

**Study again**: Day 8, sections 6–7

### 4.5 Question 25: Lazy evaluation in streams

**Say it** (about 60 seconds):

> The intermediate steps are only noted at first. Only the terminal operation pulls elements through, one after the other through **all** steps, and not step by step for all elements. So the stream can stop early, and even infinite streams work.

**Show it:**

```java
var first = Stream.of("Asha", "Bo", "Chitra", "Dev")
        .filter(s -> { System.out.print("filter " + s + " | "); return s.length() > 2; })
        .map(s -> { System.out.print("map " + s + " | "); return s.toUpperCase(); })
        .skip(1).findFirst();
System.out.println(first.get());
System.out.println(Stream.iterate(1, n -> n * 3).filter(n -> n > 100).findFirst().get());
```
**Output**:
```
filter Asha | map Asha | filter Bo | filter Chitra | map Chitra | CHITRA
243
```

| The interviewer asks next | Short answer |
|---|---|
| Where does `sorted()` interrupt this? | It must collect all elements first |
| Why put `filter` before `map`? | Fewer elements for the expensive steps |
| What if the source changes before the terminal operation? | The stream sees the change; with a change **during** it, there can be an exception |

**Points** (one each): ☐ only terminal starts · ☐ element by element · ☐ early stop

**Study again**: Day 8, section 10

### 4.6 Question 26: `Optional` against `NullPointerException`

**Say it** (about 75 seconds):

> `Optional` is a box with a value or without one. As a return type, it tells the caller: there may be no result, take care of it. I use `map`, `filter` and `flatMap` for further steps, and at the end `orElse`, `orElseGet` or `orElseThrow`.
>
> I do not use it for fields, parameters or collections: there, an empty list is better. And I do not write `isPresent()` plus `get()`, because this is only a longer null check.

**Show it:**

```java
record Doctor(String name) {}
record Patient(String name, Doctor doctor) { Optional<Doctor> primary() { return Optional.ofNullable(doctor); } }
for (var p : List.of(new Patient("Asha", new Doctor("Rao")), new Patient("Ravi", null)))
    System.out.print(p.name() + ": " + p.primary().map(Doctor::name).map(n -> "Dr. " + n)
            .orElse("not assigned") + "  ");
System.out.println();
try {
    Optional.of(null);
} catch (NullPointerException e) { System.out.println("of(null) → NullPointerException, use ofNullable"); }
```
**Output**:
```
Asha: Dr. Rao  Ravi: not assigned  
of(null) → NullPointerException, use ofNullable
```

| The interviewer asks next | Short answer |
|---|---|
| `orElseThrow()` or `get()`? | The same, but the name says what can happen |
| What does `ifPresentOrElse` do? | Since Java 9: one action for a value, one for empty |
| Why not as a field? | Not serializable, additional object, no advantage over a clear method |

**Points** (one each): ☐ return type · ☐ `map` … `orElse` · ☐ no `isPresent` + `get`

**Study again**: Day 9, section 1

### 4.7 Question 27: `orElse()` or `orElseGet()`?

**Say it** (about 45 seconds):

> `orElse` takes a finished value. Its expression is always calculated, even if it is not needed. `orElseGet` takes a `Supplier` and calls it only if the `Optional` is empty. For a constant, it makes no difference. For a database call or a new object, I take `orElseGet`.

**Show it:**

```java
static String expensive() { System.out.print("(database call) "); return "default"; }
System.out.println(Optional.of("value").orElse(expensive()));
System.out.println(Optional.of("value").orElseGet(() -> expensive()));
System.out.println(Optional.<String>empty().orElseGet(() -> expensive()));
```
**Output**:
```
(database call) value
value
(database call) default
```

| The interviewer asks next | Short answer |
|---|---|
| Can this be a real error and not only slow? | Yes: `orElse(createUser())` creates a user although one exists |
| Is `orElseThrow(new X())` right? | No, it needs a supplier: `orElseThrow(() -> new X())` or `X::new` |
| Does the same exist elsewhere? | `computeIfAbsent` instead of `putIfAbsent`, `log.debug(() -> ...)` |

**Points** (one each): ☐ always versus only if empty · ☐ example with side effect · ☐ constant: no difference

**Study again**: Day 9, section 1

### 4.8 Question 28: Method references: four types

**Say it** (about 60 seconds):

> A method reference is a short form of a lambda that only calls one method. There are four types: a static method, a method of a certain object, a method of any object of a type, and a constructor. With the third type, the first parameter becomes the object on which it is called.

**Show it:**

```java
Function<String, Integer> parse = Integer::parseInt;        // 1 static
var prefix = "Dr. ";
Function<String, String> title = prefix::concat;            // 2 a certain object
Function<String, String> upper = String::toUpperCase;       // 3 any object of the type
Function<String, StringBuilder> build = StringBuilder::new; // 4 constructor
System.out.println(parse.apply("7") + 1 + " " + title.apply("Rao") + " " + upper.apply("icu") + " "
        + build.apply("abc").reverse());
BiFunction<String, String, Boolean> same = String::equalsIgnoreCase;           // 3 with one more parameter
System.out.println(same.apply("ICU", "icu"));
```
**Output**:
```
8 Dr. Rao ICU cba
true
```

| The interviewer asks next | Short answer |
|---|---|
| When is a lambda better? | If it does more than one call, or if the name of the method says less than the code |
| `this::check`? | Type 2: the object is `this` |
| `Integer::toString` does not compile. Why? | Ambiguous: static `toString(int)` and instance `toString()` |

**Points** (one each): ☐ four types with an example · ☐ type 3 explained · ☐ constructor reference

**Study again**: Day 8, section 4

### 4.9 Question 29: Default methods and the diamond problem

**Say it** (about 75 seconds):

> Default methods have a body in the interface. They were added so that old interfaces such as `Collection` could get new methods like `stream()`, without breaking all implementations.
>
> If a class inherits the same default method from two interfaces, the compiler demands a decision: I must override the method, and can call one with `A.super.method()`. Two more rules: a class wins over an interface, and the more specific interface wins over the more general one.

**Show it:**

```java
interface Audited { default String info() { return "audited"; } }
interface Signed { default String info() { return "signed"; } }
class Doc implements Audited, Signed {
    public String info() { return Audited.super.info() + " + " + Signed.super.info(); }
}

class Parent { public String info() { return "class wins"; } }
class Child extends Parent implements Audited { }
System.out.println(new Doc().info() + " | " + new Child().info());
```
**Output**:
```
audited + signed | class wins
```

| The interviewer asks next | Short answer |
|---|---|
| So interface or abstract class? | An interface still has no fields for state and no constructor |
| Static and private methods in interfaces? | Static since Java 8 (called over the interface), private since Java 9 for helpers |
| Can a default method override `toString`? | No, the compiler refuses methods of `Object` |

**Points** (one each): ☐ reason: compatibility · ☐ override and `X.super` · ☐ class wins

**Study again**: Day 9, section 3

### 4.10 Question 30: New in Java 9, 11, 17 and 21

**Say it** (about 90 seconds):

> Java 9: modules, `List.of`, JShell, private methods in interfaces. Java 11: `var` in lambdas, new `String` methods such as `isBlank` and `strip`, the new HTTP client, starting a file without compiling. Java 17: records, sealed classes, text blocks, pattern matching for `instanceof`, `switch` expressions – most of them came between 12 and 17. Java 21: virtual threads, pattern matching for `switch`, record patterns, sequenced collections.
>
> 11, 17 and 21 are long-term versions. I use `____` in the project. The ones I like best are records and the new `switch`.

**Show it:**

```java
sealed interface Event permits Admitted, Discharged { }
record Admitted(String name, String ward) implements Event { }
record Discharged(String name) implements Event { }
static String text(Event e) {
    return switch (e) {                                     // complete without default
        case Admitted(var n, var w) when w.equals("ICU") -> n + " needs a monitor";
        case Admitted a -> a.name() + " → " + a.ward();
        case Discharged d -> d.name() + " goes home";
    };
}
for (Event e : List.of(new Admitted("Asha", "ICU"), new Admitted("Ravi", "OPD"), new Discharged("Meera")))
    System.out.print(text(e) + " | ");
System.out.println(List.of(1, 2, 3).reversed() + " " + "ab".repeat(2) + " " + " x ".strip());
```
**Output**:
```
Asha needs a monitor | Ravi → OPD | Meera goes home | [3, 2, 1] abab x
```

| The interviewer asks next | Short answer |
|---|---|
| What is a virtual thread? | A light thread of the JVM. Blocking costs almost nothing, so one per request is possible |
| Is a record immutable? | The fields are final, but a list inside can still change. `List.copyOf` in the constructor |
| What comes after 21? | The next long-term version is 25 |

**Points** (one each): ☐ at least two per version · ☐ long-term versions · ☐ own experience named honestly

**Study again**: Day 10, sections 1–5

---

## 5. Model Solutions: Coding

For each task: first the **clarifying questions**, then the simple idea, then the solution, then a test. This is exactly the order in which you should speak.

### 5.1 Task C1: First Character That Appears Only Once

**Clarify**: "Do upper and lower case count as different? What do I return if there is none?"

**Think aloud**: "For each character I could search the rest of the text: O(n²). It is better to count first and then go through the text a second time: O(n)."

```java
static OptionalInt firstUnique(String s) {
    var count = new HashMap<Character, Integer>();
    for (char c : s.toCharArray()) count.merge(c, 1, Integer::sum);
    for (int i = 0; i < s.length(); i++) if (count.get(s.charAt(i)) == 1) return OptionalInt.of(i);
    return OptionalInt.empty();
}
for (String s : List.of("swiss", "aabb", "", "level", "x"))
    System.out.println("'" + s + "' → " + firstUnique(s).stream().mapToObj(i -> i + " " + s.charAt(i))
            .findFirst().orElse("none"));
```
**Output**:
```
'swiss' → 1 w
'aabb' → none
'' → none
'level' → 2 v
'x' → 0 x
```

**With streams**, if the interviewer asks for it. The `LinkedHashMap` keeps the order:

```java
String s = "swiss";
Optional<Character> first = s.chars().mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()))
        .entrySet().stream().filter(e -> e.getValue() == 1).map(Map.Entry::getKey).findFirst();
System.out.println(first);
```
**Output**:
```
Optional[w]
```

| They ask | You answer |
|---|---|
| "Complexity?" | Time O(n), memory O(k) for k different characters |
| "Only the letters a–z?" | `int[26]` instead of the map: no boxing |
| "The text is a stream that never ends?" | A `LinkedHashSet` for candidates and a set for repeated ones; the first candidate is the answer at any time |

The third question is the hard one. Here is the answer as code:

```java
class Watcher {
    private final Set<Character> once = new LinkedHashSet<>(), repeated = new HashSet<>();
    void add(char c) { if (repeated.contains(c)) return; if (!once.add(c)) { once.remove(c); repeated.add(c); } }
    String first() { return once.isEmpty() ? "-" : "" + once.iterator().next(); }
}
var w = new Watcher();
for (char c : "abacbd".toCharArray()) { w.add(c); System.out.print(c + ":" + w.first() + "  "); }
System.out.println();
```
**Output**:
```
a:a  b:a  a:b  c:b  b:c  d:c  
```

### 5.2 Task C2: Group Anagrams

**Clarify**: "Only lower-case letters? Does the order of the groups matter?"

**Think aloud**: "Two words are anagrams if their sorted letters are the same. The sorted word is the key of a map."

```java
static String key(String w) { char[] c = w.toCharArray(); Arrays.sort(c); return new String(c); }

var words = List.of("listen", "ward", "silent", "draw", "nurse", "enlist", "runes");
var groups = words.stream().collect(Collectors.groupingBy(w -> key(w), TreeMap::new, Collectors.toList()));
groups.forEach((k, v) -> System.out.println(k + " → " + v));
```
**Output**:
```
adrw → [ward, draw]
eilnst → [listen, silent, enlist]
enrsu → [nurse, runes]
```

**Complexity**: n words with length k: O(n · k log k).

**"Can you do it without sorting?"** Count the letters and use the counts as a key: O(n · k).

```java
static String countKey(String w) {
    int[] n = new int[26];
    for (char c : w.toCharArray()) n[c - 'a']++;
    return Arrays.toString(n);
}
System.out.println(countKey("draw").equals(countKey("ward")) + " " + countKey("draw").equals(countKey("raw")));

int[] x = {1, 2}, y = {1, 2};
System.out.println("array as a key would be wrong: " + x.equals(y) + ", list works: "
        + List.of(1, 2).equals(List.of(1, 2)));
```
**Output**:
```
true false
array as a key would be wrong: false, list works: true
```

The second line shows a typical mistake: arrays do not override `equals` and `hashCode`. An `int[]` as a map key never finds anything.

### 5.3 Task C3: The Best-Paid Person of Each Department

**Clarify**: "What happens with a tie? One person or all of them? What about people without a department?"

```java
record Emp(String name, String dept, int salary) {}
var staff = List.of(new Emp("Asha", "IT", 120), new Emp("Bilal", "IT", 90), new Emp("Dev", "HR", 70),
        new Emp("Esha", "HR", 75), new Emp("Gita", "FIN", 85), new Emp("Farhan", "FIN", 85));

Map<String, Optional<Emp>> v1 = staff.stream()
        .collect(Collectors.groupingBy(Emp::dept, TreeMap::new,
        Collectors.maxBy(Comparator.comparingInt(Emp::salary))));
v1.forEach((d, e) -> System.out.print(d + "=" + e.get().name() + " "));
System.out.println("← maxBy");

Map<String, Emp> v2 = staff.stream().collect(Collectors
        .toMap(Emp::dept, Function.identity(),
        BinaryOperator.maxBy(Comparator.comparingInt(Emp::salary)), TreeMap::new));
v2.forEach((d, e) -> System.out.print(d + "=" + e.name() + " "));
System.out.println("← toMap, no Optional");
```
**Output**:
```
FIN=Gita HR=Esha IT=Asha ← maxBy
FIN=Gita HR=Esha IT=Asha ← toMap, no Optional
```

**"And all people with the highest salary?"** This is the question that separates good from very good candidates:

```java
record Emp(String name, String dept, int salary) {}
var staff = List.of(new Emp("Asha", "IT", 120), new Emp("Bilal", "IT", 90), new Emp("Esha", "HR", 75),
        new Emp("Gita", "FIN", 85), new Emp("Farhan", "FIN", 85));
var result = staff.stream().collect(Collectors.groupingBy(Emp::dept, TreeMap::new,
        Collectors.collectingAndThen(Collectors.toList(), l -> {
            int max = l.stream().mapToInt(Emp::salary).max().orElseThrow();
            return l.stream().filter(e -> e.salary() == max).map(Emp::name).sorted().toList();
        })));
System.out.println(result);
```
**Output**:
```
{FIN=[Farhan, Gita], HR=[Esha], IT=[Asha]}
```

`orElseThrow()` is safe here, because `groupingBy` never creates an empty group. Say that sentence. It shows that you did not simply forget the empty case.

### 5.4 Task C4: Page Views From Many Threads

**Clarify**: "Must the counter be exact? Is the list of the top three allowed to be slightly old?"

```java
class PageViews {
    private final ConcurrentHashMap<String, LongAdder> views = new ConcurrentHashMap<>();
    void hit(String page) { views.computeIfAbsent(page, p -> new LongAdder()).increment(); }
    List<String> top(int n) {
        // read each value ONCE
        return views.entrySet().stream().map(e -> Map.entry(e.getKey(), e.getValue().sum()))
                .sorted(Map.Entry.<String, Long>comparingByValue().reversed()
                        .thenComparing(Map.Entry.comparingByKey()))
                .limit(n).map(e -> e.getKey() + "=" + e.getValue()).toList();
    }
}
var pv = new PageViews();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 6000; i++) {
        int k = i;
        pool.submit(() -> pv.hit(k % 6 < 3 ? "/chart" : k % 6 < 5 ? "/login" : "/help"));
    }
}
System.out.println(pv.top(3));
```
**Output**:
```
[/chart=3000, /login=2000, /help=1000]
```

**Speaking points**

- `computeIfAbsent` is atomic, so two threads never create two counters for the same page
- `LongAdder` spreads the counting over several cells. With many writers, it is faster than `AtomicLong`
- In `top`, I read each sum once **before** sorting. If the values changed during sorting, the comparison would contradict itself

**"Why not simply `synchronized`?"** "It would be correct, too. But then all requests of the application would wait for one lock, only for counting."

### 5.5 Task C5: Producer and Consumer

**Clarify**: "May I use classes from `java.util.concurrent`, or do you want to see `wait` and `notify`?" Prepare both.

```java
final String END = "END";                                   // the "poison pill"
var queue = new ArrayBlockingQueue<String>(2);
var out = new ConcurrentLinkedQueue<String>();
Thread producer = new Thread(() -> {
    try { for (int i = 1; i <= 5; i++) queue.put("job" + i); queue.put(END); }  // put waits when full
    catch (InterruptedException e) { Thread.currentThread().interrupt(); }
});
Thread consumer = new Thread(() -> {
    try { for (String s; !(s = queue.take()).equals(END); ) out.add(s); }  // take waits when empty
    catch (InterruptedException e) { Thread.currentThread().interrupt(); }
});
producer.start(); consumer.start(); producer.join(); consumer.join();
System.out.println(out);
```
**Output**:
```
[job1, job2, job3, job4, job5]
```

**The same by hand.** Three details decide whether it is correct:

```java
class Buffer<T> {
    private final Deque<T> items = new ArrayDeque<>();
    private final int capacity;
    Buffer(int capacity) { this.capacity = capacity; }
    synchronized void put(T x) throws InterruptedException {
        while (items.size() == capacity) wait();            // 1. while, not if
        items.addLast(x);
        notifyAll();                                        // 2. notifyAll, not notify
    }
    synchronized T take() throws InterruptedException {     // 3. both methods lock the same object
        while (items.isEmpty()) wait();
        T x = items.removeFirst();
        notifyAll();
        return x;
    }
}
var b = new Buffer<Integer>(3);
var sum = new AtomicInteger();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int p = 0; p < 4; p++) {
        pool.submit(() -> { for (int i = 1; i <= 1000; i++) b.put(i); return null; });
        pool.submit(() -> { for (int i = 0; i < 1000; i++) sum.addAndGet(b.take()); return null; });
    }
}
System.out.println("expected " + 4 * 1000 * 1001 / 2 + ", got " + sum);
```
**Output**:
```
expected 2002000, got 2002000
```

| Detail | Why |
|---|---|
| `while` instead of `if` | After waking up, another thread may have been faster. There are also wake-ups without a reason (*spurious wakeups*) |
| `notifyAll` instead of `notify` | `notify` could wake another producer although a consumer is needed. Then everybody waits |
| `return null` in the lambda | Makes it a `Callable`, which is allowed to throw `InterruptedException` |

### 5.6 Task C6: An Immutable Class With a List

```java
final class Prescription {
    private final String patient;
    private final List<String> drugs;
    Prescription(String patient, List<String> drugs) {
        this.patient = Objects.requireNonNull(patient, "patient");
        this.drugs = List.copyOf(drugs);                    // copy when it comes in
    }
    String patient() { return patient; }
    List<String> drugs() { return drugs; }                  // already unmodifiable
    Prescription with(String drug) {                        // a "change" creates a new object
        var next = new ArrayList<>(drugs); next.add(drug);
        return new Prescription(patient, next);
    }
}
var source = new ArrayList<>(List.of("aspirin"));
var p = new Prescription("Asha", source);
source.add("sneaked in");
System.out.println(p.drugs() + " " + p.with("ibuprofen").drugs() + " " + p.drugs());
try { p.drugs().add("x"); } catch (UnsupportedOperationException e) { System.out.println("cannot be changed"); }
```
**Output**:
```
[aspirin] [aspirin, ibuprofen] [aspirin]
cannot be changed
```

**The five rules to say aloud**: class `final`, fields `private final`, no setters, copy mutable data on the way in, and give out only copies or unmodifiable views.

**"Would a record be enough?"** Almost. The list still has to be copied:

```java
record Naive(List<String> drugs) {}
record Safe(List<String> drugs) { Safe { drugs = List.copyOf(drugs); } }
var source = new ArrayList<>(List.of("a"));
var naive = new Naive(source); var safe = new Safe(source);
source.add("b");
System.out.println(naive + " " + safe);
```
**Output**:
```
Naive[drugs=[a, b]] Safe[drugs=[a]]
```

### 5.7 Points for the Coding Part

| Point | What counts |
|---|---|
| ☐ Clarified | At least one question before the first line of code |
| ☐ Spoken | The interviewer could follow without looking |
| ☐ Correct | Runs for the normal case |
| ☐ Edge cases | Empty, one element, duplicates, `null` mentioned |
| ☐ Complexity | Time and memory named without being asked |

Five points for each task, so 15 for three tasks.

### 5.8 The Code Review Round: Find the Error

Many interviewers show a piece of code and ask: "What do you think about this?" Look for 60 seconds, speak aloud, and only then read on. This order helps: **Is the result correct? What happens with `null` and empty? Several threads? Resources closed? Only then style.**

#### Review 1 — Remove All Short Names

The method should remove all names with fewer than four characters.

```java
static void clean(List<String> names) {
    for (int i = 0; i < names.size(); i++) if (names.get(i).length() < 4) names.remove(i);
}
var names = new ArrayList<>(List.of("Bo", "Al", "Asha", "Jo", "Ravi"));
clean(names);
System.out.println(names);
```
**Output**:
```
[Al, Asha, Ravi]
```

**What is wrong?** After `remove(i)`, the rest moves up by one, but `i` is increased anyway. The next element is skipped, so *Al* stays. No exception, only a wrong result.

**Better:**

```java
var names = new ArrayList<>(List.of("Bo", "Al", "Asha", "Jo", "Ravi"));
names.removeIf(n -> n.length() < 4);
System.out.println(names);
```
**Output**:
```
[Asha, Ravi]
```

#### Review 2 — The Discount

A price of 0.10 is added three times.

```java
double total = 0;
for (int i = 0; i < 3; i++) total += 0.1;
System.out.println(total + " " + (total == 0.3));
System.out.println(new java.math.BigDecimal(0.1).setScale(20, java.math.RoundingMode.HALF_UP));
```
**Output**:
```
0.30000000000000004 false
0.10000000000000000555
```

**What is wrong?** `double` cannot represent 0.1 exactly. And `new BigDecimal(0.1)` takes over the inexact value.

**Better:**

```java
var total = java.math.BigDecimal.ZERO;
for (int i = 0; i < 3; i++) total = total.add(new java.math.BigDecimal("0.10"));  // the text, not the double
System.out.println(total + " " + total.equals(new java.math.BigDecimal("0.3")) + " "
        + (total.compareTo(new java.math.BigDecimal("0.3")) == 0));
```
**Output**:
```
0.30 false true
```

Note the second value: `equals` also compares the number of decimal places. For amounts, use `compareTo`.

#### Review 3 — Lazy Singleton

It should create only one object, but the application has several threads.

```java
class Config {
    static final AtomicInteger created = new AtomicInteger();
    private static Config instance;
    private Config() { created.incrementAndGet(); try { Thread.sleep(20); } catch (InterruptedException e) { } }
    static Config get() { if (instance == null) instance = new Config(); return instance; }
}
try (var pool = Executors.newFixedThreadPool(8)) { for (int i = 0; i < 8; i++) pool.submit(Config::get); }
System.out.println("more than one created: " + (Config.created.get() > 1));
```
**Output**:
```
more than one created: true
```

**What is wrong?** All threads see `null` before the first one is finished.

**Better:**

```java
class Config {
    static final AtomicInteger created = new AtomicInteger();
    private Config() { created.incrementAndGet(); }
    private static class Holder { static final Config INSTANCE = new Config(); }  // loaded on first use, once
    static Config get() { return Holder.INSTANCE; }
}
try (var pool = Executors.newFixedThreadPool(8)) { for (int i = 0; i < 8; i++) pool.submit(Config::get); }
System.out.println("created: " + Config.created.get());
```
**Output**:
```
created: 1
```

#### Review 4 — The Lost Exception

The error is caught and passed on, but operations complains that they cannot find the reason.

```java
static void save() {
    try { Integer.parseInt("12a"); }
    catch (NumberFormatException e) { throw new RuntimeException("saving failed"); }
}
try { save(); } catch (RuntimeException e) { System.out.println(e.getMessage() + ", cause: " + e.getCause()); }
```
**Output**:
```
saving failed, cause: null
```

**What is wrong?** The original exception is missing as the second argument. The log shows only *saving failed*.

**Better:**

```java
static void save(String input) {
    try { Integer.parseInt(input); }
    catch (NumberFormatException e) { throw new IllegalArgumentException("invalid age '" + input + "'", e); }
}
try {
    save("12a");
} catch (RuntimeException e) { System.out.println(e.getMessage() + ", cause: " + e.getCause()); }
```
**Output**:
```
invalid age '12a', cause: java.lang.NumberFormatException: For input string: "12a"
```

#### Review 5 — A Set of Patients

After changing the ward, the patient cannot be found any more.

```java
class P {
    String name, ward; P(String n, String w) { name = n; ward = w; }
    @Override public boolean equals(Object o) {
        return o instanceof P p && p.name.equals(name) && p.ward.equals(ward);
    }
    @Override public int hashCode() { return Objects.hash(name, ward); }
}
var p = new P("Asha", "ER"); var set = new HashSet<>(Set.of(p));
p.ward = "ICU";
System.out.println(set.contains(p) + " " + set.remove(p) + " " + set.size() + " "
        + (set.iterator().next() == p));
```
**Output**:
```
false false 1 true
```

**What is wrong?** The hash code depends on a field that changes. The object is in the bucket of the old hash.

**Better:**

```java
class P {
    final long id; String ward; P(long id, String w) { this.id = id; ward = w; }
    @Override public boolean equals(Object o) { return o instanceof P p && p.id == id; }
    @Override public int hashCode() { return Long.hashCode(id); }  // only the field that never changes
}
var p = new P(1, "ER"); var set = new HashSet<>(Set.of(p));
p.ward = "ICU";
System.out.println(set.contains(p) + " " + set.remove(p) + " " + set.size());
```
**Output**:
```
true true 0
```

**The sentence for every review**: "The result is wrong in this case: … I would change … . In addition, I would write a test for it." First the error, then the improvement, never only taste.

---

## 6. Excerpt From a Real Conversation

The questions in a mock are separate. In a real interview, one leads to the next. This is an invented example of a chain about `HashMap`. Read it aloud with two voices.

> **Interviewer**: How does a `HashMap` find a value?
>
> **You**: From the hash code of the key, it calculates the bucket. In the bucket, it compares with `equals` until it finds the key.
>
> **Interviewer**: And if many keys are in the same bucket?
>
> **You**: First they are in a linked list. From eight entries on, the list becomes a tree, if the table is large enough.
>
> **Interviewer**: How large?
>
> **You**: 64, I think. I am not sure about the exact number, but the idea is: in a small table, it makes more sense to enlarge the table.
>
> **Interviewer**: That is right. What happens if I change a key after inserting it?
>
> **You**: I'd have to think for a moment. … The hash code changes, so `get` looks in a different bucket and finds nothing. The entry is still there, but cannot be reached.
>
> **Interviewer**: So how do you choose keys?
>
> **You**: Immutable ones: `String`, `Integer`, or a record. No, wait, I have to correct myself: a record only if its components are immutable as well.
>
> **Interviewer**: Have you had such a case?
>
> **You**: In our project, the keys were always IDs, so it did not happen. But in a review, I did once ask a colleague to remove a setter from a key class.

**What went well**

| Moment | Why it helps |
|---|---|
| "I am not sure about the exact number" | Honest, and followed by what **is** known |
| "I'd have to think for a moment" | Better than ten seconds of "ehm" |
| Correcting an own mistake | Shows control instead of insecurity |
| A short example from the project | Turns book knowledge into experience |

### 6.1 The Same Chain, Done Badly

> **Interviewer**: How does a `HashMap` find a value?
>
> **You**: With hashing.
>
> **Interviewer**: Can you explain that in more detail?
>
> **You**: It is O(1). It is very fast.
>
> **Interviewer**: Always O(1)?
>
> **You**: Yes, always.
>
> **Interviewer**: What if all keys have the same hash code?
>
> **You**: That cannot happen. Hash codes are unique.

Three problems: no explanation, a guess that sounds like knowledge, and an argument about a fact. The knowledge of both candidates may be the same!

### 6.2 Three More Chains With Answers

**Chain 1: from `String` to memory**

> **Interviewer**: Why is `String` immutable?
>
> **You**: So that literals can be shared, and because file names, user names and map keys must not change after they have been checked.
>
> **Interviewer**: Where are the shared literals?
>
> **You**: In the string pool, which is part of the heap.
>
> **Interviewer**: What is wrong with `text += line` in a loop with 10,000 lines?
>
> **You**: Each round creates a new text and copies the old one. That is quadratic. I would use a `StringBuilder`.
>
> **Interviewer**: Is `StringBuilder` thread-safe?
>
> **You**: No, but as a local variable, only one thread sees it. So it does not matter here.
>
> **Interviewer**: And if the file is larger than the memory?
>
> **You**: Then I would not collect the text at all, but process it line by line, for example with `Files.lines` in a try-with-resources block.

**Chain 2: from the thread to the pool**

> **Interviewer**: How would you load data from four services for one page?
>
> **You**: If the calls are independent, in parallel: four `CompletableFuture`s and then `allOf`.
>
> **Interviewer**: In which threads?
>
> **You**: In my own executor. Without one, it would be the common pool, and there, waiting tasks would block other parts of the application.
>
> **Interviewer**: What if one of the four services does not answer?
>
> **You**: `orTimeout` with, for example, two seconds, and `exceptionally` with an empty value, if the page is useful without this part.
>
> **Interviewer**: Which part would you not replace with an empty value?
>
> **You**: Allergies, for example. An empty list looks like *no allergies*. There, the page must clearly say that the data is missing.
>
> **Interviewer**: How large do you make the pool?
>
> **You**: I would start with the number of parallel requests times four, set a limit, and then measure. The services behind it must be able to handle it, too.

**Chain 3: from the stream to the database**

> **Interviewer**: How do you group patients by ward?
>
> **You**: `collect(groupingBy(Patient::ward))`. With `counting()` as the second argument, I get the number.
>
> **Interviewer**: There are two million patients.
>
> **You**: Then I should not load them all. The database does this better, with `GROUP BY ward`.
>
> **Interviewer**: When do you do it in Java, then?
>
> **You**: If the data is already in memory, if there are few rows, or if the rule cannot be expressed well in SQL.
>
> **Interviewer**: Would `parallelStream` be a solution?
>
> **You**: No. The time is lost in loading and in memory, not in grouping.

**What the three have in common**: the last question always leads out of the textbook and into practice. Those who can say "it depends on …, and here I would …" win the most there.

### 6.3 Chains to Practise

For each start, find five further questions yourself. That is how interviewers think.

```
HashMap      → collision → tree → hashCode contract → mutable key → ConcurrentHashMap
String       → pool → immutable → StringBuilder → == → memory (heap)
Exception    → checked → custom → finally → try-with-resources → @Transactional
Thread       → start/run → synchronized → deadlock → pool → CompletableFuture → virtual threads
Stream       → lazy → map/flatMap → collect → groupingBy → parallel → side effects
Interface    → default → diamond → abstract class → functional interface → lambda
```

> [!TIP]
> **From Your Project**: if caching patient records in a `HashMap` really was part of your work, be ready for the chain that starts there: "Shared between requests? How is it cleaned? What if two servers are running?" A map that lives only within one request is harmless. Say so explicitly, if it is true.

---

## 7. Evaluation and Gap Analysis

Listen to your recording and compare each answer with the three points.

### 7.1 Calculate Your Result

| Part | Maximum | Mine |
|---|---|---|
| A: questions 1–20 | 60 | `____` |
| B: questions 21–30 | 30 | `____` |
| C: three coding tasks | 15 | `____` |
| **Total** | **105** | `____` |

| Result | Meaning | Next step |
|---|---|---|
| 90–105 | Ready | Only repeat the ❌ topics, then Day 26 |
| 70–89 | Good base | Study the ⚠️ topics today, second round tomorrow |
| 50–69 | Gaps | Read the sections again, then repeat only parts A and B |
| Below 50 | Too early for a mock | Go back to Days 1–10, one topic after the other |

These limits are a suggestion, not a scientific scale. More important is whether your **second** result is better than the first.

A small program can sort your gaps by topic. Enter your own points:

```java
record Result(int question, String topic, int points) {}
var results = List.of(                                      // invented example values
        new Result(7, "Collections", 2), new Result(9, "Collections", 1), new Result(19, "Collections", 3),
        new Result(12, "Threads", 1), new Result(13, "Threads", 2), new Result(16, "Threads", 0),
                new Result(17, "Threads", 1),
        new Result(23, "Streams", 3), new Result(25, "Streams", 2), new Result(5, "Basics", 3),
                new Result(6, "Basics", 3));
results.stream().collect(Collectors.groupingBy(Result::topic, Collectors.averagingInt(Result::points)))
        .entrySet().stream().sorted(Map.Entry.comparingByValue())
        .forEach(e -> System.out.printf("%-12s %3.0f %%  %s%n", e.getKey(), e.getValue() / 3 * 100,
                e.getValue() < 1.5 ? "study again today" : e.getValue() < 2.5 ? "repeat" : "fine"));
System.out.println("start with question "
        + results.stream().filter(r -> r.points() == 0).map(Result::question).toList());
```
**Output**:
```
Threads       33 %  study again today
Collections   67 %  repeat
Streams       83 %  fine
Basics       100 %  fine
start with question [16]
```

### 7.2 From Points to a Plan

Not every gap has the same cause. Look for the cause, not only for the topic:

| What happened? | Cause | What helps |
|---|---|---|
| I had no idea | Missing knowledge | Read the section, write the example yourself |
| I knew it, but could not say it | Missing practice in speaking | Say the answer aloud five times, no reading |
| I talked too long | No structure | Write the first sentence down and learn only this |
| I mixed two things up | Similar terms | A table with two columns, by hand |
| I was right, but unsure | Missing experience with the code | Change the example and predict the output |
| "Why?" stopped me | Learned by heart | Ask "why?" three times for each answer |

**Your list for today** (at most five lines, otherwise you will not do it):

| Question | Cause | Action | Done |
|---|---|---|---|
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |

### 7.3 The Most Common Gaps

These places cause trouble again and again. For each one there is a short experiment, so that you can see the reason yourself.

**Gap 1 — "A thread pool starts new threads as soon as there is a lot to do."** Only when the queue is full:

```java
var stop = new CountDownLatch(1);
var pool = new ThreadPoolExecutor(1, 100, 1, TimeUnit.SECONDS, new LinkedBlockingQueue<>());  // unlimited queue
for (int i = 0; i < 500; i++) pool.execute(() -> { try { stop.await(); } catch (InterruptedException e) { } });
System.out.println("maximum 100, but threads: " + pool.getPoolSize() + ", waiting: " + pool.getQueue().size());
stop.countDown(); pool.shutdown();
```
**Output**:
```
maximum 100, but threads: 1, waiting: 499
```

**Gap 2 — "`List<? extends Number>` is for adding."** The opposite is true:

```java
List<? super Integer> in = new ArrayList<Number>(); in.add(5);            // consumer: super
List<? extends Number> from = List.of(1, 2.5); Number n = from.get(1);    // producer: extends
Object o = in.get(0);                                                    // only Object comes out
// from.add(1);                                                          // does not compile
System.out.println(o + " " + n);
```
**Output**:
```
5 2.5
```

**Gap 3 — "`parallelStream` makes everything faster."** And it can even be wrong:

```java
var list = Collections.synchronizedList(new ArrayList<Integer>());
IntStream.range(0, 1000).parallel().forEach(list::add);
var ok = IntStream.range(0, 1000).parallel().boxed().toList();
System.out.println("size " + list.size() + ", order kept with forEach: " + list.equals(ok)
        + ", with toList: " + ok.equals(IntStream.range(0, 1000).boxed().toList()));
```
**Output**:
```
size 1000, order kept with forEach: false, with toList: true
```

**Gap 4 — "`finally` can change the returned value."** Not for primitives, but for the content of an object:

```java
static int number() { int x = 1; try { return x; } finally { x = 99; } }
static StringBuilder text() { var s = new StringBuilder("a"); try { return s; } finally { s.append("b"); } }
System.out.println(number() + " " + text());
```
**Output**:
```
1 ab
```

**Gap 5 — "Two equal hash codes mean two equal objects."**

```java
String a = "Aa", b = "BB";
System.out.println(a.hashCode() + " " + b.hashCode() + " " + a.equals(b));
var m = new HashMap<String, Integer>(Map.of(a, 1, b, 2));
System.out.println(m.get("Aa") + " " + m.get("BB") + " (same bucket, still two entries)");
```
**Output**:
```
2112 2112 false
1 2 (same bucket, still two entries)
```

**Gap 6 — "`Integer` values can be compared with `==`."** Only by chance, in the cache from −128 to 127:

```java
Integer a = 127, b = 127, c = 128, d = 128;
System.out.println((a == b) + " " + (c == d) + " " + c.equals(d));
Long x = 128L;
System.out.println(x.equals(128) + " " + x.equals(128L));
```
**Output**:
```
true false true
false true
```

**Gap 7 — "An exception in `submit` is printed."** It disappears in the `Future`:

```java
try (var pool = Executors.newSingleThreadExecutor()) {
    Future<?> f = pool.submit(() -> { throw new IllegalStateException("lost?"); });
    Thread.sleep(50);
    System.out.println("nothing printed so far, done: " + f.isDone());
    try { f.get(); } catch (ExecutionException e) { System.out.println("only get() shows it: " + e.getCause()); }
}
```
**Output**:
```
nothing printed so far, done: true
only get() shows it: java.lang.IllegalStateException: lost?
```

### 7.4 Second Round

Repeat the interview after one or two days, **only** with the questions that had 0–2 points. Shuffle them, so that you do not learn the order:

```java
var open = new ArrayList<>(List.of(7, 9, 12, 13, 16, 17, 25));             // your question numbers
Collections.shuffle(open, new Random(1));
System.out.println(open);
System.out.println("minutes needed with 90 seconds each: " + Math.ceil(open.size() * 1.5));
```
**Output**:
```
[13, 7, 17, 9, 12, 25, 16]
minutes needed with 90 seconds each: 11.0
```

| Round | Part A | Part B | Part C | Questions with 0 points |
|---|---|---|---|---|
| 1 | `____` | `____` | `____` | `____` |
| 2 | `____` | `____` | `____` | `____` |
| 3 | `____` | `____` | `____` | `____` |

### 7.5 Six Situations and What to Say

| Situation | Sentence |
|---|---|
| I do not understand the question | "Do you mean … or …?" |
| I need time | "Let me think about that for a moment." |
| I know only one half | "I am sure about the first part. For the second, I would expect that …, but I would check it." |
| I have no idea | "I haven't worked with that yet. It sounds similar to …, is that the right direction?" |
| I made a mistake | "I have to correct myself: …" |
| The interviewer says I am wrong | "Interesting, I had understood it like this: … Where is my mistake?" |

> [!TIP]
> **From Your Project**: note for each of the topics OOP, collections, exceptions, streams and threads one place in your project where **you** used it. One line is enough. If there is no such place for threads, say it and explain what you know: "The parallel part was done by Tomcat and Spring. I have used `CompletableFuture` in my own exercises."

---

## 8. Common Mistakes

### Mistake 1: Reciting Instead of Answering

The question was "When do you use `LinkedList`?", and the answer is its whole history. ✅ First the direct answer in one sentence, then the reason.

### Mistake 2: Starting With the Code Immediately

After five minutes, it turns out that the task was a different one. ✅ One or two questions and one example first.

### Mistake 3: Writing in Silence

The interviewer sees only the result, not your way of thinking. ✅ Speak about what you are doing: "I need a map here, because …"

### Mistake 4: Guessing Confidently

"The load factor is 0.8, I'm sure." One wrong number makes the correct ones doubtful as well. ✅ Say what you are sure about, and mark the rest as an assumption.

### Mistake 5: "It Is Thread-Safe, Because I Use a `ConcurrentHashMap`"

```java
var stock = new ConcurrentHashMap<String, Integer>(Map.of("bed", 1));
var got = new AtomicInteger(); var ready = new CountDownLatch(2);
Runnable book = () -> {
    if (stock.get("bed") > 0) {                             // both see 1
        // makes the bad moment certain
        ready.countDown(); try { ready.await(); } catch (InterruptedException e) { }
        stock.merge("bed", -1, Integer::sum); got.incrementAndGet();
    }
};
var t1 = new Thread(book); var t2 = new Thread(book); t1.start(); t2.start(); t1.join(); t2.join();
System.out.println(got + " people got the only bed, stock " + stock.get("bed"));
```
**Output**:
```
2 people got the only bed, stock -1
```

✅ The check and the change must be **one** step, for example within `compute`.

### Mistake 6: Only Knowing the New or Only the Old Way

"I always use streams" sounds as one-sided as "I never use streams". ✅ Name both, and say when you take which.

### Mistake 7: No Edge Cases

The solution works for the example of the interviewer, but not for the empty list. ✅ Before you say "done": empty, one element, duplicates, `null`, very large.

### Mistake 8: Learning Answers Word for Word

One changed word in the question, and the text does not fit any more. ✅ Learn three key points for each question and form the sentences freshly each time.

### Mistake 9: Mentioning Topics You Cannot Explain

Those who say "red-black tree" will be asked what it is. ✅ Only use words for which you can say one more sentence.

### Mistake 10: Not Evaluating the Mock

The interview is over, and everybody goes on. ✅ The hour afterwards, with the recording and the points, is where you really learn.

---

## 9. Interview Questions & Answers

These questions are **new**. Use them for the second round, or let somebody pick ten of them at random.

### Category A: Core Java (12 Questions)

---

**Q1 🟢: Is Java pass-by-value or pass-by-reference?**

**Answer**: Always by value. For objects, the **reference** is copied. The method can change the object, but it cannot make the variable of the caller point to another object.

```java
static void change(StringBuilder s) { s.append("!"); s = new StringBuilder("new"); }
var text = new StringBuilder("hi"); change(text);
System.out.println(text);
```
**Output**:
```
hi!
```

---

**Q2 🟢: What are the access modifiers, from strict to open?**

**Answer**: `private` (class), no modifier (package), `protected` (package and subclasses), `public` (everybody). Always start with the strictest one.

---

**Q3 🟡: In what order do static blocks, instance blocks and constructors run?**

**Answer**: First static, once when loading the class, superclass first. Then for each object: superclass (block, constructor), then subclass (block, constructor).

```java
class A { static { System.out.print("sA "); } { System.out.print("iA "); } A() { System.out.print("cA "); } }
class B extends A {
    static { System.out.print("sB "); }
    { System.out.print("iB "); }
    B() { System.out.print("cB "); }
}
new B(); System.out.print("| "); new B(); System.out.println();
```
**Output**:
```
sA sB iA cA iB cB | iA cA iB cB 
```

---

**Q4 🟡: What is the difference between an inner class and a static nested class?**

**Answer**: An inner class has a hidden reference to an object of the outer class and can use its fields. A static nested class has none. Use the static one, unless you need the reference. Otherwise the outer object stays in memory unnecessarily.

---

**Q5 🟡: What can an `enum` do besides constants?**

**Answer**: Have fields, constructors and methods, implement interfaces, and have its own behaviour for each constant. It is also the simplest safe singleton. `EnumMap` and `EnumSet` are very fast for it.

```java
enum Priority {
    LOW(120) { boolean call() { return false; } }, HIGH(5) { boolean call() { return true; } };
    final int minutes; Priority(int m) { minutes = m; } abstract boolean call();
}
for (var p : Priority.values()) System.out.print(p + " " + p.minutes + " " + p.call() + " | ");
System.out.println(new EnumMap<>(Map.of(Priority.HIGH, 1, Priority.LOW, 9)));
```
**Output**:
```
LOW 120 false | HIGH 5 true | {LOW=9, HIGH=1}
```

---

**Q6 🟡: What is the difference between stack and heap?**

**Answer**: Each thread has its own stack with method calls, local variables and references. The heap is shared and holds the objects. Too deep recursion: `StackOverflowError`. Too many objects that are still reachable: `OutOfMemoryError`.

---

**Q7 🟡: How does garbage collection work?**

**Answer**: The JVM starts at the *GC roots*, for example local variables of running threads and static fields. Everything reachable from there is alive, the rest is removed. Most objects die young, therefore there is a young and an old generation. G1, the default since Java 9, divides the heap into regions and cleans first where there is most garbage.

---

**Q8 🔴: Can there be a memory leak in Java?**

**Answer**: Yes: objects that nobody needs any more but that are still reachable. Typical: static collections that only grow, caches without a limit, listeners that are never removed, `ThreadLocal` in a thread pool. I would take two heap dumps and compare what is growing.

---

**Q9 🔴: What does `clone()` do, and why is it avoided?**

**Answer**: `Object.clone()` copies the fields, so nested objects are shared (*shallow copy*). The class must implement `Cloneable`, although this interface has no method. A copy constructor or a static method is clearer.

```java
int[][] a = {{1, 2}, {3}};
int[][] shallow = a.clone(), deep = Arrays.stream(a).map(int[]::clone).toArray(int[][]::new);
a[0][0] = 99;
System.out.println(shallow[0][0] + " " + deep[0][0]);
```
**Output**:
```
99 1
```

---

**Q10 🟡: What is the difference between `&` and `&&`?**

**Answer**: `&&` stops as soon as the result is clear (*short-circuit*). `&` always calculates both sides, and with numbers it works on bits.

```java
static boolean check(String s) { System.out.print(s + " "); return false; }
boolean a = check("a") && check("b");
boolean b = check("c") & check("d");
System.out.println((6 & 3) + " " + a + b);
```
**Output**:
```
a c d 2 falsefalse
```

---

**Q11 🟡: What happens when an `int` overflows?**

**Answer**: No exception: it continues from the other end. `Math.addExact` throws an `ArithmeticException`. For large values, use `long`.

```java
System.out.println(Integer.MAX_VALUE + 1);
System.out.println(1000 * 60 * 60 * 24 * 30 + " instead of " + 1000L * 60 * 60 * 24 * 30);
try {
    Math.addExact(Integer.MAX_VALUE, 1);
} catch (ArithmeticException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
-2147483648
-1702967296 instead of 2592000000
integer overflow
```

---

**Q12 🟡: What happens with an exception in a static block?**

**Answer**: The class cannot be initialized: `ExceptionInInitializerError`. Each further access throws `NoClassDefFoundError`. The second message is confusing, so look for the first one in the log.

```java
class Broken { static int x = Integer.parseInt("oops"); static void use() { } }
for (int i = 0; i < 2; i++) try {
    Broken.use();
} catch (Throwable t) { System.out.println(t.getClass().getSimpleName()); }
```
**Output**:
```
ExceptionInInitializerError
NoClassDefFoundError
```

### Category B: Strings, Exceptions, Object (7 Questions)

---

**Q13 🟢: How do you reverse a text without `reverse()`?**

**Answer**: With two pointers on a `char[]`. O(n).

```java
static String rev(String s) {
    char[] c = s.toCharArray();
    for (int i = 0, j = c.length - 1; i < j; i++, j--) { char t = c[i]; c[i] = c[j]; c[j] = t; }
    return new String(c);
}
System.out.println(rev("ward") + " '" + rev("") + "'");
```
**Output**:
```
draw ''
```

---

**Q14 🟡: What is the difference between `trim()` and `strip()`?**

**Answer**: `strip()` (Java 11) knows all Unicode spaces, `trim()` only characters up to U+0020.

```java
String s = "\u2003icu ";                                    // begins with a wide Unicode space
System.out.println(s.trim().length() + " " + s.strip().length() + " " + "  ".isBlank() + " " + "  ".isEmpty());
```
**Output**:
```
4 3 true false
```

---

**Q15 🟡: What does `+` do in a loop?**

**Answer**: It creates a new text in each round and copies everything: O(n²). Outside of loops, `+` is fine, because the compiler optimizes it. In a loop, use `StringBuilder` or `String.join`.

---

**Q16 🟡: In what order do you write several `catch` blocks?**

**Answer**: From the special to the general one. The other way round is a compile error, because the second block could never be reached. For the same handling: `catch (IOException | SQLException e)`.

---

**Q17 🟡: When do you write your own exception?**

**Answer**: If the caller should react to exactly this case, or if a certain HTTP status belongs to it, for example `PatientNotFoundException` → 404. Not for every small thing: `IllegalArgumentException` already exists.

---

**Q18 🔴: What may an overriding method do with exceptions?**

**Answer**: Declare the same checked exceptions, more specific ones or none, but no new or more general ones. Otherwise the caller, who only knows the superclass, would be surprised. Unchecked ones are always allowed.

---

**Q19 🟡: Name the methods of `Object`.**

**Answer**: `equals`, `hashCode`, `toString`, `getClass`, `clone`, `finalize` (deprecated), `wait` (three variants), `notify`, `notifyAll`. `wait` and `notify` are there because every object can be a lock.

### Category C: Collections and Generics (9 Questions)

---

**Q20 🟢: `List`, `Set`, `Map`: when do you use which?**

**Answer**: `List`: order and duplicates. `Set`: every element only once. `Map`: find a value by a key. `Map` does not extend `Collection`.

---

**Q21 🟡: `HashSet`, `LinkedHashSet`, `TreeSet`?**

**Answer**: No order, O(1). Insertion order, O(1). Sorted, O(log n) and with methods such as `floor` and `ceiling`.

```java
var in = List.of(30, 5, 100, 17);
System.out.println(new LinkedHashSet<>(in) + " " + new TreeSet<>(in) + " " + new TreeSet<>(in).floor(29)
        + " " + new TreeSet<>(in).headSet(30));
```
**Output**:
```
[30, 5, 100, 17] [5, 17, 30, 100] 17 [5, 17]
```

---

**Q22 🟡: `TreeSet` and `equals`: what is the trap?**

**Answer**: `TreeSet` uses only `compareTo` or the comparator. If this returns 0, the element counts as a duplicate, even if `equals` is false.

```java
var byLength = new TreeSet<String>(Comparator.comparingInt(String::length));
byLength.addAll(List.of("ICU", "OPD", "Ward"));
System.out.println(byLength);
```
**Output**:
```
[ICU, Ward]
```

---

**Q23 🟡: How do you build an LRU cache with the JDK?**

**Answer**: `LinkedHashMap` with `accessOrder = true` and `removeEldestEntry`. It is not thread-safe. For production: Caffeine or Spring Cache with a limit.

```java
var lru = new LinkedHashMap<Integer, String>(16, 0.75f, true) {
    protected boolean removeEldestEntry(Map.Entry<Integer, String> e) { return size() > 3; }
};
for (int i = 1; i <= 3; i++) lru.put(i, "v" + i);
lru.get(1); lru.put(4, "v4");
System.out.println(lru.keySet());
```
**Output**:
```
[3, 1, 4]
```

---

**Q24 🟡: How does a `PriorityQueue` work?**

**Answer**: As a binary heap in an array. The smallest element is always at the front. `offer` and `poll` are O(log n), `peek` O(1). When you print it or run through it, it is **not** sorted.

```java
var pq = new PriorityQueue<>(List.of(5, 1, 4, 2, 3));
System.out.print(pq + " → ");
while (!pq.isEmpty()) System.out.print(pq.poll() + " ");
System.out.println();
```
**Output**:
```
[1, 2, 4, 5, 3] → 1 2 3 4 5 
```

---

**Q25 🟡: What is the difference between `List.of`, `Collections.unmodifiableList` and `Arrays.asList`?**

**Answer**: `List.of`: really unchangeable, no `null`. `unmodifiableList`: only a view, changes in the original are visible. `Arrays.asList`: fixed size, but `set` is allowed.

```java
var base = new ArrayList<>(List.of("a"));
var view = Collections.unmodifiableList(base);
var copy = List.copyOf(base);
base.add("b");
var fixed = Arrays.asList("x", "y"); fixed.set(0, "z");
System.out.println(view + " " + copy + " " + fixed);
```
**Output**:
```
[a, b] [a] [z, y]
```

---

**Q26 🟡: How do you go through a `Map`, and how do you change values on the way?**

**Answer**: With `entrySet()`: key and value in one step, while `keySet()` plus `get` searches again each time. For changes, there are `replaceAll`, `merge` and `compute`.

```java
var stock = new TreeMap<>(Map.of("aspirin", 5, "insulin", 0, "morphine", 2));
stock.replaceAll((drug, n) -> n + 1);
// null removes the entry
stock.merge("aspirin", 10, Integer::sum); stock.computeIfPresent("insulin", (k, n) -> null);
for (var e : stock.entrySet()) System.out.print(e.getKey() + "=" + e.getValue() + " ");
System.out.println();
```
**Output**:
```
aspirin=16 morphine=3 
```

---

**Q27 🔴: What are the disadvantages of type erasure?**

**Answer**: At runtime, the type is missing: no `new T()`, no `instanceof List<String>`, no array of generics, and no two methods that differ only in `List<String>` and `List<Integer>`. The advantage was compatibility with old code.

---

**Q28 🔴: Why is `ConcurrentHashMap.computeIfAbsent` sometimes dangerous?**

**Answer**: During the calculation, the bucket is locked. A long calculation blocks other keys in the same bucket. And if it changes the same map, there may be an `IllegalStateException` (*Recursive update*) or a deadlock.

```java
var m = new ConcurrentHashMap<String, Integer>();
try { m.computeIfAbsent("Aa", k -> m.computeIfAbsent("BB", x -> 1)); }                 // same hash, same bucket
catch (IllegalStateException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
Recursive update
```

### Category D: Threads and Concurrency (8 Questions)

---

**Q29 🟢: What are the ways to create a thread?**

**Answer**: Extend `Thread`, pass a `Runnable`, submit a `Callable` to an `ExecutorService`, or since Java 21 `Thread.ofVirtual()`. In practice, almost always the executor.

---

**Q30 🟡: What is a race condition?**

**Answer**: The result depends on which thread is faster. Typical patterns: *check, then act* (`if (!map.containsKey(k)) map.put(...)`) and *read, change, write* (`count++`). The solution is to make both steps one.

---

**Q31 🟡: `wait()` and `notify()`: what must you observe?**

**Answer**: Only within `synchronized` on the same object, otherwise `IllegalMonitorStateException`. Always wait in a `while` loop. Usually `notifyAll`.

```java
try { new Object().wait(); } catch (IllegalMonitorStateException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
current thread is not owner
```

---

**Q32 🟡: `CountDownLatch` or `CyclicBarrier`?**

**Answer**: A latch counts down once, and others wait for it: *wait until 3 services are ready*. A barrier lets a group wait for each other and can be used again: *each round starts together*.

```java
var log = new ConcurrentLinkedQueue<String>();
var barrier = new CyclicBarrier(3, () -> log.add("round finished"));
try (var pool = Executors.newFixedThreadPool(3)) {
    for (int i = 0; i < 3; i++) pool.submit(() -> { for (int r = 0; r < 2; r++) barrier.await(); return null; });
}
System.out.println(log);
```
**Output**:
```
[round finished, round finished]
```

---

**Q33 🟡: What is a `ThreadLocal`, and what is its risk?**

**Answer**: Each thread has its own value, for example the logged-in user or a transaction. In a pool, threads live on. Without `remove()`, the next request sees the old value.

```java
var user = new ThreadLocal<String>();
try (var pool = Executors.newFixedThreadPool(1)) {
    pool.submit(() -> user.set("asha")).get();              // request 1, remove() forgotten
    System.out.println("request 2 sees: " + pool.submit(user::get).get());
}
```
**Output**:
```
request 2 sees: asha
```

---

**Q34 🔴: What does *happens-before* mean?**

**Answer**: A rule of the Java memory model: if A *happens-before* B, B sees everything that A wrote. It is created by unlocking and locking the same lock, by writing and reading a `volatile` field, by `start()` and by `join()`. Without such a connection, a thread may see old values for ever.

---

**Q35 🔴: How does compare-and-swap work?**

**Answer**: The processor changes a value only if it still has the expected value, in one step. If not, you try again. That is how `AtomicInteger` works without a lock. With very many writers, there are many repetitions; then `LongAdder` is better.

```java
var a = new AtomicInteger(5);
System.out.println(a.compareAndSet(5, 6) + " " + a.compareAndSet(5, 7) + " " + a + " "
        + a.updateAndGet(x -> x * 2));
```
**Output**:
```
true false 6 12
```

---

**Q36 🔴: Virtual threads: when do they help, and when not?**

**Answer**: With many tasks that mostly wait, for example for a database or network. They do not speed up calculations. Do not pool them. On Java 21, blocking within `synchronized` can also block the carrier thread (*pinning*).

```java
var start = System.nanoTime();
try (var ex = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 5000; i++) ex.submit(() -> { Thread.sleep(200); return null; });
}
System.out.println("5000 tasks of 200 ms, finished in under 5 seconds: "
        + ((System.nanoTime() - start) / 1e9 < 5));
```
**Output**:
```
5000 tasks of 200 ms, finished in under 5 seconds: true
```

### Category E: Java 8 and Later (10 Questions)

---

**Q37 🟢: Lambda or anonymous class?**

**Answer**: A lambda is only possible for functional interfaces, has no state of its own, and `this` means the surrounding object. An anonymous class can have fields and several methods, and `this` is itself.

---

**Q38 🟡: `groupingBy` or `partitioningBy`?**

**Answer**: `partitioningBy` divides by a condition and always has both keys, `true` and `false`. `groupingBy` has any keys, but only those that occur.

```java
var n = List.of(1, 3, 5);
System.out.println(n.stream().collect(Collectors.partitioningBy(x -> x % 2 == 0)) + " "
        + n.stream().collect(Collectors.groupingBy(x -> x % 2 == 0)));
```
**Output**:
```
{false=[1, 3, 5], true=[]} {false=[1, 3, 5]}
```

---

**Q39 🟡: What happens in `Collectors.toMap` with duplicate keys?**

**Answer**: `IllegalStateException`. As the third argument, you pass a function that decides. The fourth one chooses the map.

```java
var w = List.of("asha", "amit", "bo");
try {
    w.stream().collect(Collectors.toMap(s -> s.charAt(0), s -> s));
} catch (IllegalStateException e) { System.out.println(e.getMessage()); }
System.out.println(w.stream().collect(Collectors.toMap(s -> s.charAt(0), s -> s, (a, b) -> a + "+" + b)));
```
**Output**:
```
Duplicate key a (attempted merging values asha and amit)
{a=asha+amit, b=bo}
```

---

**Q40 🟡: When does a parallel stream make sense?**

**Answer**: Many elements, expensive calculation, an easily divisible source (`ArrayList`, array, range), no shared state, and measured. Not for database or network: it uses the common pool of the whole application.

---

**Q41 🟡: `reduce` or `collect`?**

**Answer**: `reduce` combines values into a new value, for example a sum. `collect` fills a changeable container such as a list or map. Collecting lists with `reduce` copies again and again.

---

**Q42 🟡: What is new in the Date/Time API?**

**Answer**: Immutable, thread-safe and clearly divided: `LocalDate`, `LocalDateTime`, `ZonedDateTime`, `Instant`, `Period` (days) and `Duration` (time). `SimpleDateFormat` was not thread-safe, `DateTimeFormatter` is.

```java
var d = LocalDate.of(2024, 1, 31);
System.out.println(d.plusMonths(1) + " " + d.plusMonths(1).plusMonths(1) + " "
        + Period.between(d, LocalDate.of(2024, 3, 1)));
```
**Output**:
```
2024-02-29 2024-03-29 P1M1D
```

---

**Q43 🟡: What is a record, and what can it not do?**

**Answer**: A short form for data: final fields, constructor, accessors, `equals`, `hashCode` and `toString`. It cannot extend a class, and it has no other instance fields. It is not suitable as a JPA entity, but very good as a DTO.

---

**Q44 🔴: What are sealed classes for?**

**Answer**: The author determines who may extend the class. The compiler then knows all cases, and a `switch` needs no `default`. If a new type is added, all incomplete `switch` expressions become compile errors. That is intended.

---

**Q45 🔴: Write your own collector that joins the first letters.**

**Answer**: `Collector.of(supplier, accumulator, combiner, finisher)`.

```java
Collector<String, StringBuilder, String> initials = Collector
        .of(StringBuilder::new, (b, s) -> b.append(s.charAt(0)), StringBuilder::append, StringBuilder::toString);
System.out.println(Stream.of("Intensive", "Care", "Unit").collect(initials));
```
**Output**:
```
ICU
```

---

**Q46 🟡: How do you handle checked exceptions in a lambda?**

**Answer**: `Function` does not allow them. Either catch them inside and throw an unchecked one with the cause, or write your own functional interface with `throws`, or use a normal loop. The last one is often the most readable.

### Category F: Predict the Output (10 Questions)

---

**Q47 🟡: Predict the output — overloading and boxing:**
```java
static void f(Object o) { System.out.print("object "); }
static void f(String s) { System.out.print("string "); }
static void f(int... x) { System.out.print("varargs "); }
f("x"); f((Object) "x"); f(); f('a');
System.out.println();
```
**Answer**:
```
string object varargs object 
```

`'a'` can become a `Character` and thus an `Object` by boxing, and that comes before varargs. By the way, `f(null)` would not compile here: `null` fits `String` as well as `int[]`, and neither is more specific.

---

**Q48 🟢: Predict the output — calling a method from the constructor:**
```java
class P { P() { show(); } void show() { System.out.print("P "); } }
class C extends P {
    int x = 5;
    C() { System.out.print(x + " "); }
    void show() { System.out.print("C" + x + " "); }
}
new C(); System.out.println();
```
**Answer**:
```
C0 5 
```

`show()` is already the one of `C`, but `x` has not been set yet: 0. Therefore, never call overridable methods in a constructor.

---

**Q49 🔴: Predict the output — `finally` against `return`:**
```java
static int f() {
    try { throw new RuntimeException("x"); } catch (RuntimeException e) { return 1; } finally { return 2; }
}
static int g() {
    for (int i = 0; ; i++) try { if (i == 2) return i; continue; } finally { System.out.print("f" + i + " "); }
}
System.out.println(g() + " " + f());
```
**Answer**:
```
f0 f1 f2 2 2
```

`finally` runs with `continue` as well, in each round. The `return` in `finally` replaces the 1.

---

**Q50 🟡: Predict the output — text pool:**
```java
String a = "java", b = "ja";
b += "va";
System.out.println((a == b) + " " + (a == b.intern()) + " " + a.equals(b) + " " + ("ja" + "va" == a));
```
**Answer**:
```
false true true true
```

`+=` creates a new object at runtime. Two literals are joined by the compiler and land in the pool.

---

**Q51 🟡: Predict the output — `remove` with two meanings:**
```java
var list = new ArrayList<>(List.of(3, 1, 2));
list.remove(1);
list.remove(Integer.valueOf(3));
System.out.println(list);
```
**Answer**:
```
[2]
```

`remove(int)` deletes by position (the 1), `remove(Object)` by value.

---

**Q52 🔴: Predict the output — a map with a changed key:**
```java
var key = new ArrayList<>(List.of(1));
var map = new HashMap<List<Integer>, String>();
map.put(key, "x"); key.add(2);
System.out.println(map.get(key) + " " + map.get(List.of(1)) + " " + map.size() + " " + map.containsValue("x"));
```
**Answer**:
```
null null 1 true
```

`get(key)` looks in the wrong bucket. `get([1])` finds the right hash, but `equals` compares with `[1, 2]`. The entry is lost, although it is still there.

---

**Q53 🟡: Predict the output — streams and `limit`:**
```java
System.out.println(Stream.iterate(1, x -> x + 1).peek(x -> System.out.print(x + " "))
        .filter(x -> x % 3 == 0).limit(2).toList());
```
**Answer**:
```
1 2 3 4 5 6 [3, 6]
```

After the second match, the stream stops. 7 is never created.

---

**Q54 🔴: Predict the output — `thenApply` after an error:**
```java
var f = CompletableFuture.supplyAsync(() -> 10 / 0)
        .thenApply(x -> { System.out.print("apply "); return x + 1; })
        .handle((x, e) -> { System.out.print("handle "); return e == null ? x : -1; })
        .thenApply(x -> x * 2);
System.out.println(f.join());
```
**Answer**:
```
handle -2
```

`thenApply` is skipped after an error. `handle` always runs and turns the error into a value again.

---

**Q55 🟡: Predict the output — `char` and `int`:**
```java
char c = 'a'; c += 1;
int i = 'a' + 1;
System.out.println(c + " " + i + " " + (char) i + " " + (c + 1) + " " + 'a' + 1);
```
**Answer**:
```
b 98 b 99 a1
```

`+=` contains a hidden cast. `c + 1` is an `int`. At the end, we are already joining text: `a` and then `1`.

---

**Q56 🔴: Predict the output — interrupted while sleeping:**
```java
Thread t = new Thread(() -> {
    try { Thread.sleep(10_000); }
    catch (InterruptedException e) {
        System.out.print(Thread.currentThread().isInterrupted() + " ");
        Thread.currentThread().interrupt();
    }
    System.out.println(Thread.currentThread().isInterrupted());
});
t.start(); t.interrupt(); t.join();
```
**Answer**:
```
false true
```

When the exception is thrown, the marker is cleared. Therefore you set it again, so that the code further up notices it.

---

> [!TIP]
> **Day 25 Completion Checklist** ✅
> - [ ] Answered all 30 questions aloud, with a timer and without looking
> - [ ] Recorded the interview and listened to it
> - [ ] Solved three coding tasks in 10 minutes each
> - [ ] Asked at least one question before each coding task
> - [ ] Named edge cases and complexity without being asked
> - [ ] Filled in the points and the percentage for each topic
> - [ ] Written down the cause of each gap, not only the topic
> - [ ] Have at most five entries on my list for today, and worked through them
> - [ ] Can explain the order core → queue → maximum → reject
> - [ ] Can explain the `HashMap` chain up to `ConcurrentHashMap`
> - [ ] Can say PECS with an example
> - [ ] Found the error in at least four of the five code reviews
> - [ ] Know one place in my project for each of the five main topics
> - [ ] Planned the second round
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 26)**: Mock Interview 2 — Spring Boot, microservices and SQL, 35 questions, with the queries written on paper 🚀
