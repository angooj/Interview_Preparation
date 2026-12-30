# 📘 Day 27 — Revision Day 1: Core Java, Strings, Collections & Concurrency

**Duration**: ~5 hours
**Goal**: Bring Days 1–7 back into your head in one day: explain each topic in two minutes without notes, predict the output of 20 programs, and answer the 50 most important questions in about 30 seconds each.

---

## 📑 Table of Contents

1. [How to Revise](#1-how-to-revise)
2. [OOP and Core Concepts](#2-oop-and-core-concepts)
   - 2.1 Everything About a Class · 2.2 Access Modifiers · 2.3 `static` and `final` · 2.4 The Order When Creating an Object · 2.5 Polymorphism in Detail · 2.6 Abstract Class or Interface · 2.7 Inner Classes · 2.8 Enums · 2.9 Numbers and Conversions · 2.10 Memory · 2.11 Ten Short OOP Predictions
3. [Strings, Exceptions and `Object`](#3-strings-exceptions-and-object)
   - 3.1 The String Pool · 3.2 The Most Important Methods · 3.3 The Exception Hierarchy · 3.4 `finally` and `try-with-resources` · 3.5 `equals` and `hashCode` · 3.6 Copying Objects · 3.7 All Methods of `Object`
4. [Collections](#4-collections)
   - 4.1 The Hierarchy From Memory · 4.2 Complexity · 4.3 `HashMap` Step by Step · 4.4 Sorted Collections · 4.5 Queues · 4.6 Sorting · 4.7 Changing While Iterating · 4.8 Immutable Collections · 4.9 Generics · 4.10 Which Collection?
5. [Threads and Concurrency](#5-threads-and-concurrency)
   - 5.1 States · 5.2 Three Problems · 5.3 The Tools · 5.4 `wait` and `notify` · 5.5 Deadlock · 5.6 Thread Pools · 5.7 `CompletableFuture` · 5.8 Synchronizers · 5.9 Which Tool? · 5.10 Workshop: Everything in One Program
6. [Predict the Output: 20 Programs](#6-predict-the-output-20-programs)
7. [Explaining Without Notes](#7-explaining-without-notes) (drawings, term pairs, "why?", two conversations, coding warm-up, three classes to build yourself)
8. [Common Mistakes & Anti-Patterns (10)](#8-common-mistakes--anti-patterns)
9. [The 50 Most Important Questions & 10 Predictions (60+)](#9-interview-questions--answers)

> [!NOTE]
> This file repeats, it does not explain from the beginning. If a paragraph is not clear to you, go back to the day mentioned. All outputs come from running the code on Java 21.

---

## 1. How to Revise

Reading everything again feels good and brings little. What helps is **recalling**: first try, then look.

| Block | Time | What to do |
|---|---|---|
| 1 | 60 min | Section 2: before each part, say aloud what you know. Then read |
| 2 | 50 min | Section 3 in the same way |
| 3 | 60 min | Section 4: draw the hierarchy on paper first |
| 4 | 60 min | Section 5 |
| 5 | 30 min | Section 6: write the output on paper before you look |
| 6 | 45 min | Section 9: 50 answers aloud, 30 seconds each, then the 10 predictions |

Mark everything that did not come immediately with a ⭐. At the end of the day, only repeat the stars.

---

## 2. OOP and Core Concepts

📖 In detail: Day 1 and Day 2.

### 2.1 Everything About a Class

One program with most of the terms. **Explain each marked place aloud** before you read the table:

```java
interface Billable { double RATE = 1.18; double net(); default double gross() { return net() * RATE; } }  // A
abstract class Visit implements Billable {  // B
    private static int count;  // C
    protected final String patient;  // D
    Visit(String patient) { this.patient = patient; count++; }  // E
    static int count() { return count; }
    abstract String type();
    @Override public String toString() { return type() + " of " + patient + ": " + Math.round(gross()); }  // F
}
class WardVisit extends Visit {
    private final int days;
    WardVisit(String patient) { this(patient, 1); }  // G
    WardVisit(String patient, int days) { super(patient); this.days = days; }  // H
    @Override public double net() { return days * 1000; }
    @Override String type() { return "ward visit"; }
}
Visit v = new WardVisit("Asha", 3);  // I
System.out.println(v + " | " + new WardVisit("Ravi") + " | " + Visit.count());
```
**Output**:
```
ward visit of Asha: 3540 | ward visit of Ravi: 1180 | 2
```

| Place | Term |
|---|---|
| A | Constant in an interface (automatically `public static final`), default method |
| B | An abstract class does not have to implement the interface completely |
| C | One field for all objects |
| D | Set once; visible in the package and in subclasses |
| E | Constructor of an abstract class: called by the subclass |
| F | *Template method*: the superclass calls the methods of the subclass |
| G | `this(…)` calls another constructor of the same class |
| H | `super(…)` must come first (up to Java 21) |
| I | Variable of the general type, object of the special type |

### 2.2 Access Modifiers

| | Class | Package | Subclass (other package) | Everybody |
|---|:---:|:---:|:---:|:---:|
| `private` | ✅ | | | |
| *(nothing)* | ✅ | ✅ | | |
| `protected` | ✅ | ✅ | ✅ | |
| `public` | ✅ | ✅ | ✅ | ✅ |

**Three questions on this**: a top-level class can only be `public` or without a modifier. When overriding, visibility may only become larger. And `private` applies per **class**, not per object:

```java
class Account {
    private int balance = 100;
    // private field of ANOTHER object: allowed
    boolean richerThan(Account other) { return balance > other.balance; }
}
System.out.println(new Account().richerThan(new Account()));
```
**Output**:
```
false
```

### 2.3 `static` and `final`

```java
class Config {
    static final List<String> WARDS = new ArrayList<>(List.of("ICU"));  // final reference, changeable content
    static int loaded;
    final int no;  // "blank final": set in the constructor
    static { loaded = 1; }
    Config() { no = ++loaded; }
    static String info(final int x) { return "loaded " + loaded + ", x " + x; }   // no this here
}
Config.WARDS.add("ER");
Config none = null;
System.out.println(Config.WARDS + " " + new Config().no + " " + none.info(5));
```
**Output**:
```
[ICU, ER] 2 loaded 2, x 5
```

The last call works although the variable is `null`: for a static method, only the **type** of the variable counts. Write `Config.info(5)`, not `none.info(5)`.

| `static` | `final` |
|---|---|
| Belongs to the class, exists once | Assigned once |
| Methods: no `this`, not overridable | Method: not overridable. Class: not extendable |
| Block: once when loading the class | Local variables in lambdas: *effectively final* is enough |

### 2.4 The Order When Creating an Object

```
 First use of the class:   static parts of the superclass → static parts of the subclass   (once)
 Each new object:          fields and { } of the superclass → constructor of the superclass
                           → fields and { } of the subclass → constructor of the subclass
```

```java
class Log { static String log(String s) { System.out.print(s + " "); return s; } }
class Animal {
    static String s = Log.log("1-static");
    String f = Log.log("3-field");
    { Log.log("4-block"); }
    Animal() { Log.log("5-constructor"); }
}
class Dog extends Animal {
    static String t = Log.log("2-static");
    String g = Log.log("6-field");
    Dog() { super(); Log.log("7-constructor"); }
}
new Dog(); System.out.println(); new Dog(); System.out.println();
```
**Output**:
```
1-static 2-static 3-field 4-block 5-constructor 6-field 7-constructor 
3-field 4-block 5-constructor 6-field 7-constructor 
```

### 2.5 Polymorphism in Detail

| What | Decided by | When |
|---|---|---|
| Overridden instance method | Real object | Runtime |
| Overloaded method: which signature | Type of the arguments in the code | Compile time |
| Static method | Type of the variable | Compile time |
| **Field** | Type of the variable | Compile time |

```java
class A {
    String name = "A";
    String who() { return "A"; }
    static String st() { return "A"; }
    String test(A a) { return "A-A"; }
}
class B extends A {
    String name = "B";
    @Override String who() { return "B"; }
    static String st() { return "B"; }
    String test(B b) { return "B-B"; }
    @Override String test(A a) { return "B-A"; }
}
A x = new B();
System.out.println("method " + x.who() + ", field " + x.name + ", cast field " + ((B) x).name
        + ", static " + x.st());
System.out.println(x.test(new B()));
```
**Output**:
```
method B, field A, cast field B, static A
B-A
```

The last line is the most difficult case: the compiler only knows `A`, and `A` has only `test(A)`. So this signature is fixed. At runtime, the version of `B` with **this** signature is called: `B-A`, not `B-B`.

### 2.6 Abstract Class or Interface

| | Abstract class | Interface |
|---|---|---|
| State (fields) | ✅ | Only constants |
| Constructor | ✅ | ❌ |
| Methods with a body | ✅ | `default`, `static`, `private` |
| How many | One | Any number |
| Meaning | *is a* … with common code | *can* … |

**The short answer**: "If there is common state, an abstract class. If I describe an ability that very different classes can have, an interface. In case of doubt the interface, because a class can only extend one class."

### 2.7 Inner Classes

```java
class Hospital {
    private String name = "City";
    class Ward { String info() { return "ward of " + name; } }  // has a reference to the outer object
    static class Address { String info() { return "no access to name"; } }     // independent
    Runnable report() {
        int beds = 20;                                                         // effectively final
        class Local implements Runnable { public void run() { System.out.print(name + " " + beds + " | "); } }
        return new Local();
    }
}
var h = new Hospital();
Hospital.Ward w = h.new Ward();
System.out.println(w.info() + " | " + new Hospital.Address().info());
h.report().run();
new Hospital() { { System.out.println("anonymous subclass: " + getClass().getSuperclass().getSimpleName()); } };
```
**Output**:
```
ward of City | no access to name
City 20 | anonymous subclass: Hospital
```

**Rule**: make a nested class `static`, unless it needs the outer object.

### 2.8 Enums

```java
enum Status {
    ADMITTED("in"), DISCHARGED("out"), TRANSFERRED("moved");
    private static final Map<String, Status> BY_CODE = Arrays.stream(values())
            .collect(Collectors.toMap(s -> s.code, s -> s));
    private final String code;
    Status(String code) { this.code = code; }                                  // always private
    static Optional<Status> of(String code) { return Optional.ofNullable(BY_CODE.get(code)); }
    boolean finished() { return this != ADMITTED; }                            // == is safe for enums
}
System.out.println(Status.of("out") + " " + Status.of("?") + " " + Status.valueOf("ADMITTED").finished()
        + " " + Status.DISCHARGED.ordinal());
try {
    Status.valueOf("in");
} catch (IllegalArgumentException e) { System.out.println("valueOf needs the name, not the code"); }
var open = EnumSet.complementOf(EnumSet.of(Status.DISCHARGED));
System.out.println(open);
```
**Output**:
```
Optional[DISCHARGED] Optional.empty false 1
valueOf needs the name, not the code
[ADMITTED, TRANSFERRED]
```

Never save `ordinal()` in a database. If somebody inserts a new constant at the top, all old numbers have a different meaning. In JPA: `@Enumerated(EnumType.STRING)`.

### 2.9 Numbers and Conversions

```java
byte b = (byte) 200;                                        // does not fit: −128 to 127
int big = Integer.MAX_VALUE; big++;
long wrong = 100_000 * 100_000, right = 100_000L * 100_000;
System.out.println(b + " " + (big == Integer.MIN_VALUE) + " " + wrong + " " + right);
System.out.println(7 / 2 + " " + -7 / 2 + " " + -7 % 2 + " " + Math.floorMod(-7, 2) + " " + 7 / 2.0);
System.out.println((int) 3.99 + " " + Math.round(3.5) + " " + Math.round(-3.5) + " " + (int) 'A' + " "
        + (char) 98);
System.out.println(0.1 + 0.2 + " " + (0.0 == -0.0) + " " + (Double.NaN == Double.NaN) + " " + 1 / 0.0);
```
**Output**:
```
-56 true 1410065408 10000000000
3 -3 -1 1 3.5
3 4 -3 65 b
0.30000000000000004 true false Infinity
```

| Trap | Sentence for the interview |
|---|---|
| `100_000 * 100_000` | "The calculation is done in `int`, only the result becomes a `long`." |
| `-7 % 2` | "The sign follows the first number. For array indexes I use `floorMod`." |
| `0.1 + 0.2` | "For money, `BigDecimal` from a text, or cents as `long`." |
| `1 / 0.0` | "`Infinity`, no exception. Only integers throw an `ArithmeticException`." |
| `NaN` | "Not equal to itself. Check with `Double.isNaN`." |

### 2.10 Memory

```
 Stack (one per thread)            Heap (common)
 ┌──────────────────────┐          ┌───────────────────────────────────────┐
 │ main: v ─────────────┼────────► │ WardVisit { patient ──► "Asha", days 3 }│
 │       i = 5          │          │ string pool: "Asha", "ICU"            │
 │ next method …        │          │ young generation │ old generation     │
 └──────────────────────┘          └───────────────────────────────────────┘
 Metaspace: classes, methods, static structure (outside the heap)
```

An object can be removed when no path from a *GC root* leads to it any more. Roots are, for example, local variables of running threads and static fields. **A circle of two objects does not prevent the cleanup**:

```java
class Node { Node other; byte[] data = new byte[1000]; }
var a = new Node(); var b = new Node(); a.other = b; b.other = a;
var weak = new java.lang.ref.WeakReference<>(a);
a = null; b = null;                                         // the two only know each other
for (int i = 0; i < 50 && weak.get() != null; i++) { System.gc(); Thread.sleep(10); }
System.out.println("circle removed: " + (weak.get() == null));
```
**Output**:
```
circle removed: true
```

### 2.11 Ten Short OOP Predictions

Cover the output with your hand. These ten are only about section 2.

**1. Private methods and polymorphism**

```java
class A { private String id() { return "A"; } String show() { return id(); } }
class B extends A { String id() { return "B"; } }
System.out.println(new B().show());
```
**Output**:
```
A
```

`id()` in `A` is private, so `B.id()` is a new method and not an override.

**2. Covariant return type**

```java
class Base { Base copy() { return new Base(); } }
class Sub extends Base { @Override Sub copy() { return new Sub(); } }
Base b = new Sub();
System.out.println(b.copy().getClass().getSimpleName());
```
**Output**:
```
Sub
```

The return type may become more specific when overriding.

**3. Constructor without `super`**

```java
class P { final String n; P() { n = "default"; } P(String n) { this.n = n; } }
class C extends P { C(String n) { } }
System.out.println(new C("Asha").n);
```
**Output**:
```
default
```

If `super(…)` is missing, the compiler inserts `super()`. The name is lost.

**4. Instance block and field**

```java
class X { { v = 1; } int v = 2; X() { v += 10; } }
System.out.println(new X().v);
```
**Output**:
```
12
```

Block and field are executed in the order in which they are written: 1, then 2, then 12.

**5. `instanceof` with patterns**

```java
Object o = "ward";
if (!(o instanceof String s)) System.out.println("no text");
else System.out.println(s.length() + " " + (o instanceof Integer));
Object n = null;
System.out.println(n instanceof Object);
```
**Output**:
```
4 false
false
```

`null` is not an instance of anything.

**6. Interface constants**

```java
interface A { int X = 1; } interface B { int X = 2; }
class C implements A, B { int sum() { return A.X + B.X; } }
System.out.println(new C().sum());
```
**Output**:
```
3
```

Two constants with the same name are allowed, as long as you say which one you mean.

**7. Static method over the subclass**

```java
class A { static { System.out.print("A-loaded "); } static void hi() { System.out.print("hi "); } }
class B extends A { static { System.out.print("B-loaded "); } }
B.hi(); System.out.println();
```
**Output**:
```
A-loaded hi 
```

`hi()` belongs to `A`. Therefore `B` is not initialized at all.

**8. Enum with a `switch`**

```java
enum Level { LOW, HIGH }
Level l = Level.HIGH;
int r = switch (l) { case LOW -> 1; case HIGH -> { int x = 5; yield x * 2; } };
System.out.println(r + " " + Level.valueOf("LOW").compareTo(Level.HIGH));
```
**Output**:
```
10 -1
```

`yield` returns the value from a block. Enums are compared in the order of declaration.

**9. Records**

```java
record Bed(int no, String ward) {
    Bed { ward = ward.toUpperCase(); if (no < 1) throw new IllegalArgumentException("no"); }
    static Bed first(String w) { return new Bed(1, w); }
}
System.out.println(Bed.first("icu") + " " + Bed.first("icu").equals(new Bed(1, "ICU")));
```
**Output**:
```
Bed[no=1, ward=ICU] true
```

The compact constructor changes the parameter before it is assigned.

**10. Object in its own constructor**

```java
class Reg {
    static List<Reg> all = new ArrayList<>();
    final int v;
    Reg(int v) { all.add(this); if (v < 0) throw new IllegalArgumentException(); this.v = v; }
}
try { new Reg(-1); } catch (IllegalArgumentException e) { }
System.out.println(Reg.all.size() + " " + Reg.all.get(0).v);
```
**Output**:
```
1 0
```

`this` escaped before the object was finished. Now a half-built object is in the list, although the constructor failed.

> [!TIP]
> **From Your Project**: prepare one sentence for each of the four pillars that comes from the healthcare project, for example the base class for assessments. Have the class names ready, and check that they are really correct. "I do not remember the exact name" is better than an invented one.

---

## 3. Strings, Exceptions and `Object`

📖 In detail: Day 2, section 1, and Day 3.

### 3.1 The String Pool

```java
String a = "icu", b = "icu", c = new String("icu"), d = c.intern();
String part = "ic", e = part + "u";
final String fix = "ic"; String f = fix + "u";
System.out.println("a==b " + (a == b) + ", a==c " + (a == c) + ", a==d " + (a == d) + ", a==e "
        + (a == e) + ", a==f " + (a == f));
System.out.println("all equal: " + Stream.of(b, c, d, e, f).allMatch(a::equals));
```
**Output**:
```
a==b true, a==c false, a==d true, a==e false, a==f true
all equal: true
```

```
 heap
 ┌──────────────────────────────────┐
 │  pool: "icu" ◄── a, b, d, f      │
 │  "icu" ◄── c      "icu" ◄── e    │
 └──────────────────────────────────┘
```

**Rule**: what the **compiler** can calculate goes into the pool. What is created at **runtime** is a new object.

**Four reasons for immutability**: shared literals, stored hash code, thread-safe without a lock, and safe parameters (file names, user names, class names).

### 3.2 The Most Important Methods

```java
String s = "  Asha,Ravi,,Meera,  ";
System.out.println(Arrays.toString(s.strip().split(",")) + " " + s.strip().split(",").length + " "
        + s.strip().split(",", -1).length);
System.out.println("banana".indexOf('a') + " " + "banana".lastIndexOf("an") + " "
        + "banana".replace("an", "*") + " " + "banana".replaceAll("[an]", "") + " " + "banana".substring(2, 4));
System.out.println("b".compareTo("a") + " " + "Apple".compareTo("apple") + " " + "abc".compareTo("ab")
        + " " + "a".equals(null));
System.out.println(String.join("-", List.of("a", "b")) + " "
        + "%05.1f|%-4s|%3d".formatted(3.14159, "x", 7) + " " + "ab".repeat(3) + " " + "x\ny".lines().count());
System.out.println("level".contentEquals(new StringBuilder("level").reverse()) + " "
        + "abc".chars().sum() + " " + "a1b2".chars().filter(Character::isDigit).count());
```
**Output**:
```
[Asha, Ravi, , Meera] 4 5
1 3 b**a b na
1 -32 1 false
a-b 003.1|x   |  7 ababab 2
true 294 2
```

`split(",")` removes empty parts at the **end**, but not in the middle. With `-1`, everything stays.

| | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| Changeable | ❌ | ✅ | ✅ |
| Thread-safe | ✅ | ❌ | ✅ (synchronized) |
| Use | Normal case | Joining in loops | Hardly any more |
| `equals` | Content | **Reference** | **Reference** |

```java
var x = new StringBuilder("a"); var y = new StringBuilder("a");
System.out.println(x.equals(y) + " " + (x.compareTo(y) == 0) + " " + x.toString().equals(y.toString()));
System.out.println(new StringBuilder("abc").insert(1, "-").deleteCharAt(3).append(9).reverse());
```
**Output**:
```
false true true
9b-a
```

### 3.3 The Exception Hierarchy

Draw it from memory first:

```
 Throwable
 ├── Error                          do not catch: OutOfMemoryError, StackOverflowError
 └── Exception                      CHECKED: IOException, SQLException, ClassNotFoundException,
     │                                       InterruptedException
     └── RuntimeException           UNCHECKED: NullPointerException, IllegalArgumentException
                                      (└ NumberFormatException), IllegalStateException,
                                      IndexOutOfBoundsException, ClassCastException,
                                      ArithmeticException, ConcurrentModificationException,
                                      UnsupportedOperationException
```

```java
List<Callable<Object>> cases = List.of(
        () -> Integer.parseInt("x"), () -> new int[2][-1], () -> (String) (Object) 1,
                () -> List.of(1).get(5), () -> List.of().iterator().next(),
        () -> List.of(1).remove(0), () -> 1 / 0, () -> Optional.empty().get(), () -> {
            Object[] o = new String[1];
            o[0] = 1;
            return o;
        }, () -> Class.forName("Nope"));
for (var c : cases) try { c.call(); } catch (Exception e) {
    System.out.print(e.getClass().getSimpleName() + (e instanceof RuntimeException ? "  " : "(checked)  "));
}
System.out.println();
```
**Output**:
```
NumberFormatException  NegativeArraySizeException  ClassCastException  IndexOutOfBoundsException  NoSuchElementException  UnsupportedOperationException  ArithmeticException  NoSuchElementException  ArrayStoreException  ClassNotFoundException(checked)  
```

Name the last but one: an array knows its element type at **runtime**, generics do not. Therefore `ArrayStoreException` only exists for arrays.

### 3.4 `finally` and `try-with-resources`

| Situation | Is `finally` executed? |
|---|---|
| No exception | ✅ |
| Exception, caught or not | ✅ |
| `return`, `break`, `continue` in `try` | ✅, before leaving |
| `System.exit()`, crash of the JVM | ❌ |

```java
record Res(String n) implements AutoCloseable {
    Res { System.out.print("open-" + n + " "); }
    public void close() { System.out.print("close-" + n + " "); }
}
static int run(boolean fail) {
    try (var a = new Res("a"); var b = new Res("b")) {
        System.out.print("work ");
        if (fail) throw new IllegalStateException();
        return 1;
    }
    catch (IllegalStateException e) { System.out.print("catch "); return 2; }
    finally { System.out.print("finally "); }
}
System.out.println(run(false));
System.out.println(run(true));
```
**Output**:
```
open-a open-b work close-b close-a finally 1
open-a open-b work close-b close-a catch finally 2
```

**Remember the order**: the resources are closed **before** `catch` and `finally`, and the last opened one first.

### 3.5 `equals` and `hashCode`

**The five rules of `equals`**: reflexive (`x = x`), symmetric (`x = y` ⇒ `y = x`), transitive, always the same result, `x.equals(null)` is `false`.

**The two rules of `hashCode`**: equal objects ⇒ equal hash. The same object ⇒ always the same hash while nothing changes.

A classic violation of symmetry through inheritance:

```java
class Point {
    final int x;
    Point(int x) { this.x = x; }
    @Override public boolean equals(Object o) { return o instanceof Point p && p.x == x; }
    @Override public int hashCode() { return x; }
}
class ColorPoint extends Point {
    final String c;
    ColorPoint(int x, String c) { super(x); this.c = c; }
    @Override public boolean equals(Object o) {
        return o instanceof ColorPoint p && super.equals(p) && p.c.equals(c);
    }
}
var p = new Point(1); var cp = new ColorPoint(1, "red");
System.out.println(p.equals(cp) + " " + cp.equals(p));
System.out.println(new HashSet<>(List.of(p)).contains(cp) + " " + new HashSet<>(List.of(cp)).contains(p));
```
**Output**:
```
true false
false true
```

The result depends on the direction. ✅ Compare with `getClass()`, or make the class `final`, or use a record.

### 3.6 Copying Objects

```java
class Chart { String name; List<String> notes; Chart(String n, List<String> l) { name = n; notes = l; }
    Chart shallow() { return new Chart(name, notes); }
    Chart deep() { return new Chart(name, new ArrayList<>(notes)); } }
var original = new Chart("Asha", new ArrayList<>(List.of("fever")));
var s = original.shallow(); var d = original.deep();
original.notes.add("cough"); original.name = "Ravi";
System.out.println(s.name + s.notes + " " + d.name + d.notes);
```
**Output**:
```
Asha[fever, cough] Asha[fever]
```

The shallow copy has its own `name` reference, but shares the list. **One sentence**: "A shallow copy copies the references, a deep copy also the objects behind them."

### 3.7 All Methods of `Object`

| Method | Purpose | Override? |
|---|---|---|
| `equals(Object)` | Compare content | If content counts |
| `hashCode()` | Number for hash collections | Always together with `equals` |
| `toString()` | Text for logs | Nearly always useful; without passwords |
| `getClass()` | Class at runtime | `final` |
| `clone()` | Shallow copy, `protected` | Better: copy constructor |
| `finalize()` | Before cleaning up; deprecated | No |
| `wait()`, `wait(ms)`, `wait(ms, ns)` | Wait and release the lock | `final` |
| `notify()`, `notifyAll()` | Wake waiting threads | `final` |

```java
class Plain { }
class Nice { @Override public String toString() { return "Nice!"; } }
var p = new Plain();
System.out.println(p.toString().equals(p.getClass().getName() + "@" + Integer.toHexString(p.hashCode()))
        + " " + new Nice() + " " + p.equals(new Plain()) + " " + (p.getClass() == Plain.class));
System.out.println(Arrays.stream(Object.class.getDeclaredMethods())
        .map(java.lang.reflect.Method::getName).filter(n -> !n.contains("0")).distinct().sorted().toList());
```
**Output**:
```
true Nice! false true
[clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait]
```

> [!TIP]
> **From Your Project**: a good story about exceptions has three parts: where they are thrown (service), where they are translated (`@RestControllerAdvice`), and what the caller sees (status and message without internal details). Tell it only with exception classes that really existed in your project.

---

## 4. Collections

📖 In detail: Day 4 and Day 5.

### 4.1 The Hierarchy From Memory

```
 Iterable
 └── Collection
     ├── List      ArrayList, LinkedList, (Vector → Stack), CopyOnWriteArrayList
     ├── Set       HashSet → LinkedHashSet, EnumSet, CopyOnWriteArraySet
     │   └── SortedSet → NavigableSet      TreeSet, ConcurrentSkipListSet
     └── Queue     PriorityQueue
         ├── Deque             ArrayDeque, LinkedList
         └── BlockingQueue     ArrayBlockingQueue, LinkedBlockingQueue, DelayQueue

 Map  (is NOT a Collection)
 ├── HashMap → LinkedHashMap, Hashtable, WeakHashMap, IdentityHashMap, EnumMap
 ├── SortedMap → NavigableMap      TreeMap, ConcurrentSkipListMap
 └── ConcurrentMap                 ConcurrentHashMap
```

Since Java 21, `SequencedCollection` stands between `Collection` and `List`/`Deque`, with `getFirst`, `getLast` and `reversed`.

```java
var facts = new LinkedHashMap<String, Boolean>();
facts.put("Map is a Collection", Collection.class.isAssignableFrom(Map.class));
facts.put("LinkedList is a List and a Deque", new LinkedList<>() instanceof Deque);
facts.put("LinkedHashSet is a HashSet", new LinkedHashSet<>() instanceof HashSet);
facts.put("TreeMap is a NavigableMap", new TreeMap<>() instanceof NavigableMap);
facts.put("Stack is a List", new Stack<>() instanceof List);
facts.put("ArrayDeque is a List", (Object) new ArrayDeque<>() instanceof List);
facts.forEach((k, v) -> System.out.println((v ? "yes  " : "no   ") + k));
```
**Output**:
```
no   Map is a Collection
yes  LinkedList is a List and a Deque
yes  LinkedHashSet is a HashSet
yes  TreeMap is a NavigableMap
yes  Stack is a List
no   ArrayDeque is a List
```

### 4.2 Complexity

| | Get | Search | Insert | Delete | Order | `null` |
|---|---|---|---|---|---|---|
| `ArrayList` | O(1) by index | O(n) | O(1)* at the end, O(n) in the middle | O(n) | Insertion | ✅ |
| `LinkedList` | O(n) | O(n) | O(1) at the ends | O(1) at the ends | Insertion | ✅ |
| `ArrayDeque` | O(1) at the ends | O(n) | O(1)* | O(1) at the ends | Insertion | ❌ |
| `HashMap`/`HashSet` | O(1) | O(1) | O(1)* | O(1) | None | One key |
| `LinkedHashMap` | O(1) | O(1) | O(1)* | O(1) | Insertion or access | One key |
| `TreeMap`/`TreeSet` | O(log n) | O(log n) | O(log n) | O(log n) | Sorted | ❌ key |
| `PriorityQueue` | O(1) smallest | O(n) | O(log n) | O(log n) smallest | Heap | ❌ |
| `ConcurrentHashMap` | O(1) | O(1) | O(1)* | O(1) | None | ❌ |

\* on average (*amortized*): from time to time, the array is enlarged.

### 4.3 `HashMap` Step by Step

```
 put("Asha", 1)
   1. h = hashCode of the key; h = h ^ (h >>> 16)          null → 0
   2. index = (n - 1) & h                                   n = 16, 32, 64 …
   3. bucket empty?                → new node
      same hash and equals?        → replace the value, return the old one
      otherwise                    → append to the list / insert into the tree
   4. list has 8 or more nodes?    → tree if n ≥ 64, otherwise enlarge the table
   5. size > n × 0.75?             → double the size, distribute again
```

A small `HashMap` of your own is the best test of whether you have understood it:

```java
class MiniMap<K, V> {
    private static class Node<K, V> {
        final int hash;
        final K key;
        V value;
        Node<K, V> next;
        Node(int h, K k, V v, Node<K, V> n) { hash = h; key = k; value = v; next = n; }
    }
    @SuppressWarnings("unchecked") private Node<K, V>[] table = new Node[4];
    private int size;
    private static int hash(Object k) { int h; return k == null ? 0 : (h = k.hashCode()) ^ (h >>> 16); }
    V put(K key, V value) {
        int h = hash(key), i = h & (table.length - 1);
        for (var n = table[i]; n != null; n = n.next) if (n.hash == h && Objects.equals(n.key, key)) {
            V old = n.value;
            n.value = value;
            return old;
        }
        table[i] = new Node<>(h, key, value, table[i]);
        if (++size > table.length * 0.75) resize();
        return null;
    }
    V get(K key) {
        int h = hash(key);
        for (var n = table[h & (table.length - 1)]; n != null; n = n.next)
            if (n.hash == h && Objects.equals(n.key, key)) return n.value;
        return null;
    }
    @SuppressWarnings("unchecked") private void resize() {
        var old = table; table = new Node[old.length * 2];
        for (var n : old) while (n != null) {
            var next = n.next;
            int i = n.hash & (table.length - 1);
            n.next = table[i];
            table[i] = n;
            n = next;
        }
    }
    int size() { return size; } int capacity() { return table.length; }
}
var m = new MiniMap<String, Integer>(); var real = new HashMap<String, Integer>(); var r = new Random(1);
for (int i = 0; i < 5000; i++) { String k = "k" + r.nextInt(800); m.put(k, i); real.put(k, i); }
System.out.println("same as HashMap: " + real.entrySet().stream()
        .allMatch(e -> e.getValue().equals(m.get(e.getKey()))) + ", size " + m.size() + ", capacity "
                + m.capacity());
m.put(null, 1); System.out.println(m.put(null, 2) + " " + m.get(null) + " " + m.get("missing"));
```
**Output**:
```
same as HashMap: true, size 797, capacity 2048
1 2 null
```

**Why `(n - 1) & h`?** Because n is a power of two. For 16, this is `h & 1111`, so the last four bits. **Why `h >>> 16`?** So that the upper bits also have an influence.

### 4.4 Sorted Collections

```java
var t = new TreeMap<>(Map.of(8, "early", 12, "noon", 18, "evening", 22, "night"));
System.out.println(t.floorEntry(15) + " " + t.ceilingKey(15) + " " + t.lowerKey(8) + " " + t.firstKey()
        + " " + t.headMap(12) + " " + t.tailMap(12, false) + " " + t.descendingKeySet());
try {
    new TreeSet<Object>().add(new Object());
} catch (ClassCastException e) { System.out.println("no Comparable and no Comparator → ClassCastException"); }
var set = new TreeSet<>(String.CASE_INSENSITIVE_ORDER);
set.add("ICU");
System.out.println(set.add("icu") + " " + set);
```
**Output**:
```
12=noon 18 null 8 {8=early} {18=evening, 22=night} [22, 18, 12, 8]
no Comparable and no Comparator → ClassCastException
false [ICU]
```

`floorEntry` is the perfect tool for tables such as "which rate applies from which value on".

### 4.5 Queues

| | Throws an exception | Returns `null`/`false` | Waits (`BlockingQueue`) |
|---|---|---|---|
| Insert | `add` | `offer` | `put` |
| Remove | `remove` | `poll` | `take` |
| Look | `element` | `peek` | – |

```java
record Patient(String name, int priority) {}
var er = new PriorityQueue<>(Comparator.comparingInt(Patient::priority).reversed().thenComparing(Patient::name));
er.addAll(List.of(new Patient("Asha", 2), new Patient("Ravi", 9), new Patient("Meera", 5),
        new Patient("John", 9)));
while (!er.isEmpty()) System.out.print(er.poll().name() + " ");
System.out.println(er.poll());
var stack = new ArrayDeque<Integer>(); stack.push(1); stack.push(2); stack.addLast(0);
System.out.println(stack + " pop " + stack.pop());
```
**Output**:
```
John Ravi Meera Asha null
[2, 1, 0] pop 2
```

### 4.6 Sorting

```java
record Emp(String name, String dept, Integer salary) {}
var l = new ArrayList<>(List.of(new Emp("Asha", "IT", 90), new Emp("Dev", "HR", null),
        new Emp("Bilal", "IT", 120), new Emp("Esha", "HR", 70)));
l.sort(Comparator.comparing(Emp::dept).thenComparing(Emp::salary,
        Comparator.nullsLast(Comparator.reverseOrder())));
System.out.println(l.stream().map(Emp::name).toList());
System.out.println(Integer.compare(Integer.MIN_VALUE, 1) + " "
        + (Integer.MIN_VALUE - 1 > 0 ? "with minus: wrong sign" : ""));
```
**Output**:
```
[Esha, Dev, Bilal, Asha]
-1 with minus: wrong sign
```

`Collections.sort` and `List.sort` are **stable** (equal elements keep their order) and use TimSort, O(n log n). `Arrays.sort` for primitives uses a quicksort with two pivots, which is not stable. With numbers, nobody can see that.

### 4.7 Changing While Iterating

```java
Supplier<List<Integer>> fresh = () -> new ArrayList<>(List.of(1, 2, 3, 4));
var a = fresh.get();
try {
    for (var x : a) if (x == 2) a.remove(x);
} catch (ConcurrentModificationException e) { System.out.println("for-each: exception"); }
var b = fresh.get();
for (var x : b) if (x == 3) b.remove(x);
System.out.println("second last element: no exception " + b);
var c = fresh.get();
for (var it = c.iterator(); it.hasNext(); ) if (it.next() % 2 == 0) it.remove();
System.out.println("iterator: " + c);
var d = fresh.get(); d.removeIf(x -> x % 2 == 0); System.out.println("removeIf: " + d);
```
**Output**:
```
for-each: exception
second last element: no exception [1, 2, 4]
iterator: [1, 3]
removeIf: [1, 3]
```

The second line is a favourite trap: after deleting the second last element, `hasNext()` is already `false`, because position and size are equal. The error remains hidden, and the last element is never looked at.

### 4.8 Immutable Collections

```java
var src = new ArrayList<>(List.of("a"));
var view = Collections.unmodifiableList(src); var copy = List.copyOf(src); var collected = src.stream().toList();
src.add("b");
System.out.println(view + " " + copy + " " + collected);
for (Runnable r : List.<Runnable>of(() -> view.add("x"), () -> copy.add("x"), () -> List.of("a", null),
        () -> List.of("a").contains(null), () -> Map.of("k", 1, "k", 2)))
    try {
        r.run();
        System.out.print("fine  ");
    } catch (RuntimeException e) { System.out.print(e.getClass().getSimpleName() + "  "); }
System.out.println();
```
**Output**:
```
[a, b] [a] [a]
UnsupportedOperationException  UnsupportedOperationException  NullPointerException  NullPointerException  IllegalArgumentException  
```

Even `List.of(…).contains(null)` throws an exception. That surprises almost everybody.

### 4.9 Generics

| Notation | Read | Write | Example |
|---|---|---|---|
| `List<T>` | T | T | Normal case |
| `List<? extends T>` | T | Nothing | Source (*producer*) |
| `List<? super T>` | `Object` | T | Target (*consumer*) |
| `List<?>` | `Object` | Nothing | Only size, printing |

```java
static double sum(Collection<? extends Number> c) { return c.stream().mapToDouble(Number::doubleValue).sum(); }
static void fill(Collection<? super Integer> c) { for (int i = 1; i <= 3; i++) c.add(i); }
static <T extends Comparable<? super T>> T max(List<? extends T> l) {
    return l.stream().max(Comparator.naturalOrder()).orElseThrow();
}
List<Number> n = new ArrayList<>(List.of(0.5)); fill(n);
System.out.println(n + " " + sum(n) + " " + sum(List.of(1, 2)) + " " + max(List.of("b", "c", "a")));
List raw = new ArrayList<Integer>(); raw.add("text");       // raw type: only a warning
List<Integer> li = raw;
try {
    int first = li.get(0);
} catch (ClassCastException e) { System.out.println("the error appears only when reading"); }
```
**Output**:
```
[0.5, 1, 2, 3] 6.5 3.0 c
the error appears only when reading
```

### 4.10 Which Collection?

```
 Key → value?
 ├─ yes: several threads?  ConcurrentHashMap (sorted: ConcurrentSkipListMap)
 │       sorted / ranges?  TreeMap
 │       keep the order?   LinkedHashMap
 │       enum as key?      EnumMap
 │       otherwise         HashMap
 └─ no:  each only once?   HashSet / LinkedHashSet / TreeSet / EnumSet
         first in, first out or stack?     ArrayDeque
         always the most important first?  PriorityQueue
         waiting between threads?          ArrayBlockingQueue
         otherwise                         ArrayList
```

> [!TIP]
> **From Your Project**: if you say "We used `LinkedHashMap` for the questionnaire", expect "Why not a list?". A good answer: "We needed both: access by question ID and the order of the questions." If only the order had been needed, a list would have been enough.

---

## 5. Threads and Concurrency

📖 In detail: Day 6 and Day 7.

### 5.1 States

```
              start()                            end of run()
   NEW ────────────────► RUNNABLE ─────────────────────────────► TERMINATED
                          ▲   │
        lock obtained     │   ├── wants a synchronized lock ───► BLOCKED
        notify / join over│   ├── wait(), join(), park() ──────► WAITING
        time over         └───┴── sleep(t), wait(t), join(t) ──► TIMED_WAITING
```

```java
var lock = new Object();
Thread waiting = new Thread(() -> {
    synchronized (lock) { try { lock.wait(); } catch (InterruptedException e) { } }
});
Thread sleeping = new Thread(() -> { try { Thread.sleep(5000); } catch (InterruptedException e) { } });
waiting.start(); sleeping.start(); Thread.sleep(100);
System.out.println(waiting.getState() + " " + sleeping.getState());
waiting.interrupt(); sleeping.interrupt(); waiting.join(); sleeping.join();
System.out.println(waiting.getState());
```
**Output**:
```
WAITING TIMED_WAITING
TERMINATED
```

### 5.2 Three Problems

| Problem | Meaning | Tool |
|---|---|---|
| **Atomicity** | `count++` is three steps: read, add, write | `synchronized`, `Lock`, `AtomicInteger` |
| **Visibility** | A thread may work with an old value | `volatile`, `synchronized` |
| **Order** | Compiler and processor may change the order | *happens-before* rules |

`volatile` solves the second and third problem, **not** the first one.

### 5.3 The Tools

```java
class Tools {
    int plain;
    int sync;
    final AtomicInteger atomic = new AtomicInteger();
    final LongAdder adder = new LongAdder();
    int locked;
    final ReentrantLock lock = new ReentrantLock();
    void hit() {
        plain++;
        synchronized (this) { sync++; }
        atomic.incrementAndGet();
        adder.increment();
        lock.lock(); try { locked++; } finally { lock.unlock(); }
    }
}
var t = new Tools();
try (var pool = Executors.newFixedThreadPool(8)) {
    for (int i = 0; i < 8; i++) pool.submit(() -> { for (int k = 0; k < 25_000; k++) t.hit(); });
}
System.out.println("200000 expected: synchronized " + t.sync + ", atomic " + t.atomic + ", adder "
        + t.adder + ", lock " + t.locked + ", plain correct? " + (t.plain == 200_000));
```
**Output**:
```
200000 expected: synchronized 200000, atomic 200000, adder 200000, lock 200000, plain correct? false
```

⚠️ In this example, `plain` may even come out right by chance, because the other steps force the threads into a line. **A correct result does not prove correct code.**

| | `synchronized` | `ReentrantLock` | `ReadWriteLock` | Atomic classes |
|---|---|---|---|---|
| Release | Automatic | `finally { unlock(); }` | `finally` | No lock |
| Try without waiting | ❌ | `tryLock()` | `tryLock()` | – |
| Interruptible | ❌ | `lockInterruptibly()` | ✅ | – |
| Several conditions | ❌ (one) | `newCondition()` | Write lock only | – |
| Good for | Short, simple sections | Special needs | Many readers | One value |

**Which lock?** `synchronized` on a method locks `this`, on a static method the `Class` object. These are **two** different locks, so both can run at the same time.

### 5.4 `wait` and `notify`

```java
class Door {
    private boolean open; final Set<String> through = new TreeSet<>();
    synchronized void pass(String who) throws InterruptedException { while (!open) wait(); through.add(who); }
    synchronized void unlock() { open = true; notifyAll(); }
}
var door = new Door(); var people = new ArrayList<Thread>();
for (String n : List.of("A", "B", "C")) {
    var t = new Thread(() -> { try { door.pass(n); } catch (InterruptedException e) { } });
    people.add(t);
    t.start();
    Thread.sleep(20);
}
System.out.println("closed, through: " + door.through); door.unlock();
for (var t : people) t.join();
System.out.println("open, through: " + door.through);
```
**Output**:
```
closed, through: []
open, through: [A, B, C]
```

| `sleep` | `wait` |
|---|---|
| Method of `Thread` | Method of `Object` |
| Keeps the locks | Releases the lock |
| Anywhere | Only within `synchronized` |
| Ends after the time | Ends with `notify`, a time or an interrupt |

### 5.5 Deadlock

**Four conditions**: mutual exclusion, hold and wait, no taking away, circle. If you break one, there is no deadlock. The JVM can even find it itself:

```java
var a = new Object(); var b = new Object(); var both = new CountDownLatch(2);
BiConsumer<Object, Object> grab = (x, y) -> {
    synchronized (x) {
        both.countDown();
        try { both.await(); } catch (InterruptedException e) { }
        synchronized (y) { }
    }
};
for (var t : List.of(new Thread(() -> grab.accept(a, b), "T1"), new Thread(() -> grab.accept(b, a), "T2"))) {
    t.setDaemon(true);
    t.start();
}
Thread.sleep(200);
var bean = java.lang.management.ManagementFactory.getThreadMXBean();
for (var i : bean.getThreadInfo(bean.findDeadlockedThreads()))
    System.out.println(i.getThreadName() + " " + i.getThreadState() + ", waits for a lock of "
            + i.getLockOwnerName());
```
**Output**:
```
T1 BLOCKED, waits for a lock of T2
T2 BLOCKED, waits for a lock of T1
```

**Three solutions**: the same order everywhere; `tryLock` with a time limit and then release everything; or one common lock.

### 5.6 Thread Pools

```
 new task ──► fewer than core threads?  ──yes──► start a thread
                    │ no
                    ▼
              room in the queue?        ──yes──► wait there
                    │ no
                    ▼
              fewer than maximum?       ──yes──► start another thread
                    │ no
                    ▼
              rejection policy          Abort | CallerRuns | Discard | DiscardOldest
```

```java
try (var pool = new ThreadPoolExecutor(1, 1, 1, TimeUnit.SECONDS, new ArrayBlockingQueue<>(1),
        r -> new Thread(r, "worker"), new ThreadPoolExecutor.CallerRunsPolicy())) {
    var where = new ConcurrentSkipListMap<Integer, String>();
    for (int i = 1; i <= 3; i++) {
        int k = i;
        pool.execute(() -> {
            where.put(k, Thread.currentThread().getName());
            try { Thread.sleep(50); } catch (InterruptedException e) { }
        });
    }
    Thread.sleep(200);
    System.out.println(where);
}
```
**Output**:
```
{1=worker, 2=worker, 3=main}
```

Task 3 was done by `main` itself. This slows down the sender, and that is exactly the purpose (*back pressure*).

| Factory method | Danger |
|---|---|
| `newFixedThreadPool`, `newSingleThreadExecutor` | Unlimited **queue** |
| `newCachedThreadPool` | Unlimited number of **threads** |
| `newVirtualThreadPerTaskExecutor` (Java 21) | No limit for the systems behind it → `Semaphore` |

### 5.7 `CompletableFuture`

| Method | Meaning |
|---|---|
| `supplyAsync` / `runAsync` | Start, with / without a result |
| `thenApply` / `thenCompose` | Transform / attach another future |
| `thenCombine` / `allOf` / `anyOf` | Two / all / the first one |
| `exceptionally` / `handle` / `whenComplete` | Replacement value / result **or** error / only look |
| `orTimeout` / `completeOnTimeout` | Time limit with an error / with a default value |

```java
static <T> T slow(int ms, T value) { try { Thread.sleep(ms); } catch (InterruptedException e) { } return value; }
var pool = Executors.newFixedThreadPool(4);
long t = System.nanoTime();
var info = CompletableFuture.supplyAsync(() -> slow(200, "Asha"), pool);
var labs = CompletableFuture.supplyAsync(() -> slow(200, List.of(7, 9)), pool);
var insurance = CompletableFuture.<String>supplyAsync(() -> {
    throw new IllegalStateException("down");
}, pool).exceptionally(e -> "unknown");
var notes = CompletableFuture.supplyAsync(() -> slow(2000, "late"), pool)
        .completeOnTimeout("not loaded", 100, TimeUnit.MILLISECONDS);
CompletableFuture.allOf(info, labs, insurance, notes).join();
System.out.println(info.join() + " " + labs.join() + " " + insurance.join() + " " + notes.join()
        + ", in parallel: " + ((System.nanoTime() - t) / 1e6 < 390));
pool.shutdownNow();
```
**Output**:
```
Asha [7, 9] unknown not loaded, in parallel: true
```

### 5.8 Synchronizers

| Class | In one sentence |
|---|---|
| `CountDownLatch` | Wait until n things have happened; once |
| `CyclicBarrier` | n threads wait for each other; repeatable |
| `Semaphore` | At most n at the same time |
| `Phaser` | Barrier with a changing number of participants |
| `Exchanger` | Two threads exchange a value |

```java
var beds = new Semaphore(3); var now = new AtomicInteger(); var most = new AtomicInteger();
try (var pool = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 50; i++) pool.submit(() -> {
        beds.acquire();
        try {
            most.accumulateAndGet(now.incrementAndGet(), Math::max);
            Thread.sleep(5);
            now.decrementAndGet();
        } finally { beds.release(); }
        return null;
    });
}
System.out.println("50 tasks, never more than " + most + " at the same time");
```
**Output**:
```
50 tasks, never more than 3 at the same time
```

### 5.9 Which Tool?

| Need | Take |
|---|---|
| Counter | `AtomicInteger`, with many writers `LongAdder` |
| Flag to stop | `volatile boolean` or `interrupt()` |
| Common map | `ConcurrentHashMap` with `merge`/`compute` |
| Short section with several fields | `synchronized` |
| Give up after some time | `ReentrantLock.tryLock(time)` |
| Hand over work | `BlockingQueue` or an executor |
| Combine several results | `CompletableFuture` |
| Limit parallel access | `Semaphore` |
| Many tasks that wait | Virtual threads |
| **Nothing shared at all** | The best solution: local variables and immutable objects |

### 5.10 Workshop: Everything in One Program

A small admission office. It uses almost everything from Days 1–7. **Task**: read the code and name the topic at each number, before you look at the table.

```java
enum Ward { ICU, ER, OPD }  // 1
record Request(int id, String patient, Ward ward, int priority) implements Comparable<Request> {  // 2
    // 3
    Request {
        if (patient == null || patient.isBlank()) throw new IllegalArgumentException("name is missing");
    }
    public int compareTo(Request o) {
        int c = Integer.compare(o.priority, priority);
        return c != 0 ? c : Integer.compare(id, o.id);
    }
}
class NoBedException extends RuntimeException { NoBedException(Ward w) { super("no bed in " + w); } }  // 4

class Office implements AutoCloseable {
    private final Map<Ward, Semaphore> beds = new EnumMap<>(Ward.class);  // 5
    private final ConcurrentMap<Ward, List<String>> admitted = new ConcurrentHashMap<>();  // 6
    private final BlockingQueue<Request> queue = new PriorityBlockingQueue<>();  // 7
    private final AtomicInteger refused = new AtomicInteger();  // 8
    private final ExecutorService workers = Executors.newFixedThreadPool(3);  // 9
    Office(Map<Ward, Integer> capacity) { capacity.forEach((w, n) -> beds.put(w, new Semaphore(n))); }
    void submit(Request r) { queue.add(r); }
    private String admit(Request r) {
        if (!beds.get(r.ward()).tryAcquire()) throw new NoBedException(r.ward());
        admitted.computeIfAbsent(r.ward(), w -> new CopyOnWriteArrayList<>()).add(r.patient());  // 10
        return r.patient() + "→" + r.ward();
    }
    List<String> processAll() {
        var results = new ArrayList<CompletableFuture<String>>();
        for (Request r; (r = queue.poll()) != null; ) {
            Request now = r;  // 11
            results.add(CompletableFuture.supplyAsync(() -> admit(now), workers)
                    .exceptionally(e -> {
                        refused.incrementAndGet();
                        return now.patient() + ": " + e.getCause().getMessage();
                    }));
            results.getLast().join();  // 12
        }
        return results.stream().map(CompletableFuture::join).toList();
    }
    int refused() { return refused.get(); }
    @Override public void close() { workers.shutdown(); }  // 13
}
try (var office = new Office(Map.of(Ward.ICU, 1, Ward.ER, 2, Ward.OPD, 5))) {
    office.submit(new Request(1, "Asha", Ward.ICU, 3)); office.submit(new Request(2, "Ravi", Ward.ICU, 9));
    office.submit(new Request(3, "Meera", Ward.ER, 5)); office.submit(new Request(4, "John", Ward.OPD, 1));
    try {
        office.submit(new Request(5, " ", Ward.ER, 1));
    } catch (IllegalArgumentException e) { System.out.println("rejected: " + e.getMessage()); }
    office.processAll().forEach(System.out::println);
    System.out.println("refused: " + office.refused());
}
```
**Output**:
```
rejected: name is missing
Ravi→ICU
Meera→ER
Asha: no bed in ICU
John→OPD
refused: 1
```

| # | Topic | Possible question |
|---|---|---|
| 1 | Enum | Why not a `String`? → Typing errors, `EnumMap`, `switch` |
| 2 | Record, `Comparable` | Why the ID as the second criterion? → Fixed order with equal priority |
| 3 | Compact constructor | Why check here and not in the service? → No invalid object can exist |
| 4 | Own unchecked exception | Why not checked? → Lambdas, clean signatures |
| 5 | `EnumMap`, `Semaphore` | Is an `EnumMap` thread-safe? → No, but it is only read after the constructor |
| 6 | `ConcurrentHashMap` | Why not `HashMap`? → Several workers write |
| 7 | `PriorityBlockingQueue` | Can it be full? → No, it is unlimited. That can be a danger |
| 8 | `AtomicInteger` | Why not `volatile int`? → `++` is three steps |
| 9 | Thread pool | What is behind `newFixedThreadPool`? → An unlimited queue |
| 10 | `computeIfAbsent` | Is `add` atomic as well? → No, therefore a thread-safe list inside |
| 11 | *Effectively final* | Why the copy? → `r` changes in the loop |
| 12 | `join` in the loop | What does this cost? → All parallelism. It is only here so that the order is fixed. Discuss alternatives! |
| 13 | `AutoCloseable` | What if `close` is missing? → The program does not end |

**Point 12 is intended as a discussion.** If the priority must be respected strictly, the bed must be allocated in this order. Only the work afterwards may run in parallel. If somebody asks you "What would you improve?", this is the best place.

> [!TIP]
> **From Your Project**: most business applications contain little thread code of their own. That is all right: "Tomcat gives each request its own thread. My task was to make sure that beans had no changeable fields." This shows more understanding than an invented story about a deadlock.

---

## 6. Predict the Output: 20 Programs

Write your prediction on paper **before** you look at the output. One point for each completely correct answer.

### 6.1 Initialization of Fields 🟡

```java
class A { int x = y() + 1; int y = 5; int y() { return y; } }
var a = new A();
System.out.println(a.x + " " + a.y + " " + a.y());
```
**Output**:
```
1 5 5
```

**Why?** Fields are set from top to bottom. When `x` is calculated, `y` still has its default value 0.

### 6.2 `this` Chain 🟡

```java
class Box {
    int size;
    Box() { this(3); size++; }
    Box(int s) { size = s * 2; }
}
System.out.println(new Box().size + " " + new Box(1).size);
```
**Output**:
```
7 2
```

**Why?** `this(3)` sets 6 first, then `size++` makes 7. The second call does not go through the empty constructor.

### 6.3 Objects and Parameters 🟢

```java
static void swap(int[] a, Integer n, String s) { a[0] = 9; a = new int[]{7}; n++; s += "!"; }
int[] a = {1}; Integer n = 1; String s = "x";
swap(a, n, s);
System.out.println(a[0] + " " + n + " " + s);
```
**Output**:
```
9 1 x
```

**Why?** The change to the **content** of the array remains. Everything else only changes local copies of the references.

### 6.4 Operators 🟡

```java
int i = 5;
int j = i++ + ++i;
int k = 3; k = k++;
System.out.println(i + " " + j + " " + k + " " + (5 & 3) + " " + (5 | 3) + " " + (5 ^ 3) + " " + (1 << 4)
        + " " + (-1 >>> 31));
```
**Output**:
```
7 12 3 1 7 6 16 1
```

**Why?** `i++` gives 5 (then 6), `++i` gives 7: total 12. `k = k++`: the old value is written back, so nothing changes.

### 6.5 Ternary With Mixed Types 🔴

```java
Object a = true ? 1 : 2.0;
Object b = true ? (Object) 1 : 2.0;
char c = 'x'; int i = 0;
System.out.println(a + " " + b + " " + (true ? c : 0) + " " + (true ? c : i));
```
**Output**:
```
1.0 1 x 120
```

**Why?** Both sides get a common type: `int` and `double` become `double`. With the constant 0, the result stays a `char`; with the variable `i`, it becomes an `int`.

### 6.6 `switch` Without `break` 🟢

```java
static String old(int d) {
    String r = "";
    switch (d) { case 1: r += "one "; case 2: r += "two "; break; default: r += "other "; }
    return r;
}
static String neu(int d) { return switch (d) { case 1 -> "one"; case 2 -> "two"; default -> "other"; }; }
System.out.println(old(1) + old(2) + old(3) + "| " + neu(1));
```
**Output**:
```
one two two other | one
```

**Why?** Without `break`, it continues into the next `case` (*fall-through*). The arrow form does not have this problem.

### 6.7 Strings and `replace` 🟢

```java
String s = "ward";
s.concat("-1");
s.replace('w', 'W');
String t = s.toUpperCase().toLowerCase();
System.out.println(s + " " + (s == t) + " " + s.equals(t) + " " + "a,b,,".split(",").length);
```
**Output**:
```
ward false true 2
```

**Why?** A `String` never changes; the results were thrown away. `t` is a new object. Empty parts at the end are dropped.

### 6.8 `null` and `+` 🟡

```java
String s = null;
s += "x";
Object o = null;
System.out.println(s + " " + o + " " + (o instanceof String) + " "
        + Objects.requireNonNullElse(null, "default"));
Integer n = null;
try { int i = n; } catch (NullPointerException e) { System.out.println("unboxing null"); }
```
**Output**:
```
nullx null false default
unboxing null
```

**Why?** When joining, `null` becomes the text "null". `instanceof` is `false` for `null`. Unboxing `null` throws an exception.

### 6.9 Exception in `catch` 🔴

```java
static String f() {
    try { throw new RuntimeException("A"); }
    catch (RuntimeException e) { throw new RuntimeException("B"); }
    finally { System.out.print("finally "); }
}
try { f(); } catch (RuntimeException e) {
    System.out.println(e.getMessage() + " " + e.getCause() + " " + e.getSuppressed().length);
}
```
**Output**:
```
finally B null 0
```

**Why?** B leaves the method, but only after `finally`. A is completely lost, because it was not passed on as a cause.

### 6.10 `static` Counter in a Hierarchy 🟡

```java
class P { static int n; P() { n++; } }
class C extends P { C() { n++; } }
new P(); new C(); new C();
System.out.println(P.n + " " + C.n);
```
**Output**:
```
5 5
```

**Why?** 1 + 2 + 2. `C.n` is the same field as `P.n`.

### 6.11 Equal but Not Found 🔴

```java
class Id {
    int v;
    Id(int v) { this.v = v; }
    public boolean equals(Id o) { return o.v == v; }
    @Override public int hashCode() { return v; }
}
var list = List.of(new Id(1));
System.out.println(new Id(1).equals(new Id(1)) + " " + list.contains(new Id(1)));
```
**Output**:
```
true false
```

**Why?** `equals(Id)` **overloads** the method, it does not override `equals(Object)`. The list calls the version with `Object`. `@Override` would have reported the error.

### 6.12 `HashMap` With Its Return Values 🟡

```java
var m = new HashMap<String, Integer>();
System.out.print(m.put("a", 1) + " " + m.put("a", 2) + " " + m.putIfAbsent("a", 3) + " "
        + m.getOrDefault("b", 0) + " ");
System.out.print(m.merge("a", 5, Integer::sum) + " " + m.computeIfAbsent("c", String::length) + " "
        + m.remove("zzz") + " ");
System.out.println(m);
```
**Output**:
```
null 1 2 0 7 1 null {a=7, c=1}
```

**Why?** `put` and `putIfAbsent` return the **old** value. `merge` and `computeIfAbsent` return the **new** one.

### 6.13 `subList` Is a View 🔴

```java
var l = new ArrayList<>(List.of(1, 2, 3, 4, 5));
var part = l.subList(1, 4);
part.set(0, 20); part.remove(Integer.valueOf(3));
System.out.println(l + " " + part);
l.add(6);
try {
    part.size();
} catch (ConcurrentModificationException e) { System.out.println("the view is no longer valid"); }
```
**Output**:
```
[1, 20, 4, 5] [20, 4]
the view is no longer valid
```

**Why?** Changes go through to the original. If the original changes its size, the view is broken.

### 6.14 `TreeSet` With Descending Order 🟢

```java
var s = new TreeSet<Integer>(Comparator.reverseOrder());
s.addAll(List.of(5, 1, 9, 5));
System.out.println(s + " " + s.first() + " " + s.higher(5) + " " + s.headSet(5));
```
**Output**:
```
[9, 5, 1] 9 1 [9]
```

**Why?** *first* and *higher* refer to the order of the set, not to the size of the numbers. "Higher" than 5 is 1 here.

### 6.15 Overloading With Boxing 🔴

```java
static String f(long x) { return "long"; }
static String f(Integer x) { return "Integer"; }
static String f(Object x) { return "Object"; }
static String f(int... x) { return "varargs"; }
byte b = 1;
System.out.println(f(1) + " " + f(b) + " " + f(1L) + " " + f(1.0) + " " + f(1, 2));
```
**Output**:
```
long long long Object varargs
```

**Why?** The order is: widening (`int` → `long`), then boxing, then varargs. `1.0` becomes a `Double` and thus an `Object`.

### 6.16 Thread: `run` and `start` 🟢

```java
Thread t = new Thread(() -> System.out.print(Thread.currentThread().getName() + " "), "worker");
t.run();
t.start(); t.join();
System.out.println(t.isAlive());
```
**Output**:
```
main worker false
```

**Why?** `run()` runs in `main`. Only `start()` creates a new thread.

### 6.17 Exception in a Thread 🟡

```java
Thread t = new Thread(() -> { throw new IllegalStateException("x"); });
t.setUncaughtExceptionHandler((th, e) -> System.out.println("handler: " + e.getMessage()));
try {
    t.start();
    t.join();
    System.out.println("main goes on");
} catch (IllegalStateException e) { System.out.println("caught"); }
```
**Output**:
```
handler: x
main goes on
```

**Why?** An exception does not cross over into another thread. The `catch` in `main` never sees it.

### 6.18 `Future` and Time Limits 🟡

```java
try (var pool = Executors.newSingleThreadExecutor()) {
    Future<String> f = pool.submit(() -> { Thread.sleep(3000); return "done"; });
    try { f.get(50, TimeUnit.MILLISECONDS); } catch (TimeoutException e) { System.out.print("timeout "); }
    System.out.println(f.isDone() + " " + f.cancel(true) + " " + f.isCancelled() + " " + f.isDone());
}
```
**Output**:
```
timeout false true true true
```

**Why?** After the time limit, the task **continues to run**, until you cancel it. A cancelled future counts as *done*.

### 6.19 Lambda and Variables 🟡

```java
var actions = new ArrayList<Supplier<Integer>>();
int[] counter = {0};
for (int i = 0; i < 3; i++) { int copy = i; counter[0]++; actions.add(() -> copy * 10 + counter[0]); }
System.out.println(actions.stream().map(Supplier::get).toList());
```
**Output**:
```
[3, 13, 23]
```

**Why?** `copy` is a separate variable for each round. The array is the same for all, and it is only read at the end: 3.

### 6.20 Initialization on First Use 🔴

```java
class Lazy {
    static final int CONST = 5;
    static final Integer BOXED = 6;
    static { System.out.print("loaded "); }
    static void hi() { System.out.print("hi "); }
}
System.out.print(Lazy.CONST + " ");
Lazy[] none = new Lazy[2]; System.out.print("array ");
System.out.print(Lazy.BOXED + " "); Lazy.hi();
System.out.println();
```
**Output**:
```
5 array loaded 6 hi 
```

**Why?** A compile-time constant is copied directly, and creating an array does not initialize the class either. Only `BOXED` triggers it.

### 6.21 Evaluation

| Correct | Meaning |
|---|---|
| 17–20 | Very good. Continue with section 7 |
| 12–16 | Look for the pattern: is it more initialization, overloading, or collections? Repeat this part |
| Below 12 | Run the programs yourself, change one line and predict again |

**The best exercise**: for each wrong answer, write a second program with the same trap.

---

## 7. Explaining Without Notes

Take a white sheet of paper. One minute to draw, two minutes to explain. Then compare with the right-hand column.

| # | Draw and explain | Must appear |
|---|---|---|
| 1 | JVM architecture | Class loader, stack, heap, metaspace, interpreter + JIT, GC |
| 2 | Creating an object of a subclass | Static once, fields before the constructor, superclass first |
| 3 | String pool | Literal, `new`, `intern`, constant from the compiler |
| 4 | Exception hierarchy | `Throwable`, `Error`, checked, unchecked, three examples each |
| 5 | Collections | `Map` separate, three branches, sorted variants |
| 6 | `HashMap.put` | Hash, index, `equals`, list, tree, resize |
| 7 | Thread states | Six states, BLOCKED ≠ WAITING |
| 8 | Deadlock | Two threads, two locks, circle, order |
| 9 | Thread pool | Core, queue, maximum, rejection |
| 10 | Your project | Browser, application, database, one external system |

### 7.1 An Example: `HashMap.put` in Two Minutes

> "I have an array of buckets, 16 at first. *(draws)* For the key `Asha`, I take the hash code, mix the upper bits in, and calculate the index with *n minus 1 and hash*. Let's say 4. *(draws an arrow)* The bucket is empty, so the entry goes there. Now comes another key with the same index. First I compare the hash, then `equals`. If it is equal, I replace the value. If not, I append it: a collision. *(draws the chain)* From eight entries on, the chain becomes a tree, if the table has at least 64 buckets. And if more than three quarters of the table are used, it is doubled."

About 45 seconds longer than necessary? Good candidates finish here and wait. The next question comes by itself.

### 7.2 Term Pairs in One Sentence

Cover the right-hand column and explain the difference aloud:

| Pair | Difference |
|---|---|
| Overloading – overriding | Same name with other parameters, compiler – same signature in the subclass, runtime |
| Abstraction – encapsulation | Hide complexity – protect data |
| Aggregation – composition | Parts live on alone (department, employee) – parts die too (order, line) |
| `==` – `equals` | Same object – same content |
| `throw` – `throws` | Trigger – announce |
| `Comparable` – `Comparator` | One order inside – any number outside |
| `Iterator` – `ListIterator` | Forwards, `remove` – both directions, also `add` and `set` |
| Fail-fast – weakly consistent | Exception on a change – works on, may miss changes |
| `Collection` – `Collections` | Interface – helper class |
| `sleep` – `wait` | Keeps the lock – releases it |
| `notify` – `notifyAll` | Wakes one – wakes all |
| `Runnable` – `Callable` | No result – result and checked exceptions |
| `submit` – `execute` | Exception in the `Future` – exception goes to the handler |
| Process – thread | Own memory – shared memory |
| Concurrency – parallelism | Several tasks in progress – several really at the same time |
| Shallow – deep copy | References – objects as well |
| Heap – stack | Objects, common – calls and local variables, per thread |
| `HashMap` – `Hashtable` | Fast, one `null` key – old, synchronized, no `null` |

### 7.3 "Why?" Three Times

Each answer should survive three times "why?". Example:

"Strings are immutable." — **Why?** "So that they can be shared." — **Why is that a problem otherwise?** "If one place changed the text, all others would see the change." — **Why do we share them at all?** "Because the same texts occur very often. It saves memory, and comparing in the pool is faster."

Try it with: *`HashMap` uses a power of two* · *`wait` must be in a loop* · *`final` fields in a bean* · *`ArrayList` is usually faster than `LinkedList`*.

### 7.4 Two Practice Conversations

Read the questions aloud and answer yourself **before** you read on.

**Conversation 1: collections**

> **Interviewer**: You have 100,000 patient IDs and must check whether an ID is among them. Which collection?
>
> **You**: A `HashSet`, because `contains` is O(1). With an `ArrayList`, it would go through up to 100,000 entries each time.
>
> **Interviewer**: How does the set know that two IDs are equal?
>
> **You**: Over `hashCode` and then `equals`. For `String` and `Long`, both are already correct.
>
> **Interviewer**: And if the ID is a class of its own?
>
> **You**: Then I must override both methods, or I use a record.
>
> **Interviewer**: Now the list should also be sorted.
>
> **You**: If it must be sorted all the time, a `TreeSet`, with O(log n). If I only need it sorted once at the end, I would sort once.
>
> **Interviewer**: Several threads add IDs.
>
> **You**: `ConcurrentHashMap.newKeySet()`. Sorted: `ConcurrentSkipListSet`.

**Conversation 2: threads**

> **Interviewer**: A counter in your application sometimes shows too few hits. Why?
>
> **You**: I suspect `count++` without protection. These are three steps, and two threads can read the same value.
>
> **Interviewer**: The field is `volatile`.
>
> **You**: That does not help here. `volatile` makes the value visible but does not make the three steps one.
>
> **Interviewer**: What do you do?
>
> **You**: `AtomicInteger`, or `LongAdder` with very many writers. If several fields belong together, `synchronized`.
>
> **Interviewer**: How do you prove that it is right now?
>
> **You**: A test with many threads and a fixed target sum. But a green test proves nothing here. The real argument is that all accesses go over one atomic operation.
>
> **Interviewer**: The application runs on three servers.
>
> **You**: Then a counter in memory is not enough. Either the database adds up with `SET n = n + 1`, or Redis with `INCR`, or each server reports its own value to the monitoring.

### 7.5 Coding Warm-Up

Eleven short tasks that are often asked at the beginning. Aim: five minutes each, on paper. First the question back to the interviewer, then the code, then the test.

**1. Is a Text a Palindrome?** — Ignore upper case and everything that is not a letter or a number.

```java
static boolean pal(String s) {
    int i = 0, j = s.length() - 1;
    while (i < j) {
        if (!Character.isLetterOrDigit(s.charAt(i))) i++;
        else if (!Character.isLetterOrDigit(s.charAt(j))) j--;
        else if (Character.toLowerCase(s.charAt(i++)) != Character.toLowerCase(s.charAt(j--))) return false;
    }
    return true;
}
System.out.println(pal("Never odd or even") + " " + pal("ward") + " " + pal("") + " " + pal("a,"));
```
**Output**:
```
true false true true
```

Two pointers, O(n) time, O(1) memory. Mention the empty text.

**2. Second Largest Number Without Sorting** — What should happen with duplicates?

```java
static OptionalInt second(int[] a) {
    long max = Long.MIN_VALUE, two = Long.MIN_VALUE;  // long, so that Integer.MIN_VALUE is also allowed
    for (int x : a) if (x > max) { two = max; max = x; } else if (x < max && x > two) two = x;
    return two == Long.MIN_VALUE ? OptionalInt.empty() : OptionalInt.of((int) two);
}
System.out.println(second(new int[]{5, 9, 9, 3}) + " " + second(new int[]{4, 4}) + " "
        + second(new int[]{Integer.MIN_VALUE, 0}));
```
**Output**:
```
OptionalInt[5] OptionalInt.empty OptionalInt[-2147483648]
```

One pass. The condition `x < max` ignores duplicates of the largest number.

**3. Count Words** — The most frequent ones first; with the same number alphabetically.

```java
String text = "the ward and the bed and the nurse";
var count = new TreeMap<String, Integer>();
for (String w : text.split("\\s+")) count.merge(w, 1, Integer::sum);
var top = new ArrayList<>(count.entrySet());
top.sort(Map.Entry.<String, Integer>comparingByValue().reversed());
System.out.println(top);
```
**Output**:
```
[the=3, and=2, bed=1, nurse=1, ward=1]
```

The `TreeMap` already sorts alphabetically, and `sort` is stable. So this order remains for equal numbers.

**4. Missing Number From 1 to n** — One number is missing.

```java
static int missing(int[] a) {
    int x = a.length + 1;
    for (int i = 0; i < a.length; i++) x ^= a[i] ^ (i + 1);
    return x;
}
System.out.println(missing(new int[]{3, 1, 5, 2}) + " " + missing(new int[]{}) + " "
        + missing(new int[]{2, 3, 1}));
```
**Output**:
```
4 1 4
```

XOR: equal numbers cancel each other out. The sum formula works as well, but can overflow.

**5. Remove Duplicates and Keep the Order** — For a list.

```java
var in = List.of(4, 1, 4, 2, 1);
System.out.println(new ArrayList<>(new LinkedHashSet<>(in)) + " " + in.stream().distinct().toList());
```
**Output**:
```
[4, 1, 2] [4, 1, 2]
```

Two lines, and you can explain why `HashSet` would not be enough.

**6. Reverse a Linked List** — With your own node class.

```java
class Node {
    int v;
    Node next;
    Node(int v, Node n) { this.v = v; next = n; }
    @Override public String toString() { return v + (next == null ? "" : "→" + next); }
}
static Node reverse(Node h) {
    Node prev = null;
    while (h != null) { Node next = h.next; h.next = prev; prev = h; h = next; }
    return prev;
}
System.out.println(reverse(new Node(1, new Node(2, new Node(3, null)))) + " " + reverse(null));
```
**Output**:
```
3→2→1 null
```

Remember, turn, move on. Draw three nodes while you explain.

**7. Balanced Brackets** — For `()[]{}`.

```java
static boolean ok(String s) {
    var st = new ArrayDeque<Character>();
    for (char c : s.toCharArray())
        switch (c) {
            case '(' -> st.push(')');
            case '[' -> st.push(']');
            case '{' -> st.push('}');
            default -> { if (st.isEmpty() || st.pop() != c) return false; }
        }
    return st.isEmpty();
}
System.out.println(ok("{[()]}") + " " + ok("(]") + " " + ok("((") + " " + ok(")"));
```
**Output**:
```
true false false false
```

Push the **expected** closing bracket. Then one comparison is enough.

**8. Print Even and Odd Alternately With Two Threads** — 1 to 6 in the right order.

```java
class Turn {
    int next = 1; final StringBuilder out = new StringBuilder();
    synchronized void print(int rest) throws InterruptedException {
        while (true) {
            while (next <= 6 && next % 2 != rest) wait();
            if (next > 6) return;
            out.append(next++).append(rest == 1 ? "a " : "b ");
            notifyAll();
        }
    }
}
var t = new Turn();
var a = new Thread(() -> { try { t.print(1); } catch (InterruptedException e) { } });
var b = new Thread(() -> { try { t.print(0); } catch (InterruptedException e) { } });
b.start(); a.start(); a.join(); b.join();
System.out.println(t.out);
```
**Output**:
```
1a 2b 3a 4b 5a 6b 
```

A classic for `wait` and `notifyAll`. Do not forget the exit, otherwise one thread waits for ever.

**9. Merge Two Sorted Lists** — Without sorting again.

```java
static List<Integer> merge(List<Integer> a, List<Integer> b) {
    var out = new ArrayList<Integer>(a.size() + b.size());
    int i = 0, j = 0;
    while (i < a.size() && j < b.size()) out.add(a.get(i) <= b.get(j) ? a.get(i++) : b.get(j++));
    out.addAll(a.subList(i, a.size())); out.addAll(b.subList(j, b.size()));
    return out;
}
System.out.println(merge(List.of(1, 4, 9), List.of(2, 4)) + " " + merge(List.of(), List.of(3)));
```
**Output**:
```
[1, 2, 4, 4, 9] [3]
```

O(n + m). With `<=`, equal elements of the first list come first, so the merge is stable.

**10. Invert a Map** — From patient → ward to ward → patients.

```java
var ward = new TreeMap<>(Map.of("Asha", "ICU", "Ravi", "ER", "Meera", "ICU"));
var inverted = new TreeMap<String, List<String>>();
ward.forEach((p, w) -> inverted.computeIfAbsent(w, k -> new ArrayList<>()).add(p));
System.out.println(inverted);
```
**Output**:
```
{ER=[Ravi], ICU=[Asha, Meera]}
```

Ask first: can several keys have the same value? If so, the result needs a list. `computeIfAbsent` replaces the four lines with `containsKey`.

**11. First Repeated Number** — In the order of the input.

```java
static OptionalInt firstRepeated(int... a) {
    var seen = new HashSet<Integer>();
    for (int x : a) if (!seen.add(x)) return OptionalInt.of(x);
    return OptionalInt.empty();
}
System.out.println(firstRepeated(3, 1, 4, 1, 3) + " " + firstRepeated(1, 2));
```
**Output**:
```
OptionalInt[1] OptionalInt.empty
```

`Set.add` returns `false` if the element was already there. That saves the `contains`.

### 7.6 Build It Yourself: Three Small Classes

Those who have built a class themselves once can explain it without having to learn it by heart.

**1. An `ArrayList` with a fail-fast iterator**

```java
class MiniList<T> implements Iterable<T> {
    private Object[] data = new Object[2];
    private int size, changes;
    void add(T x) {
        if (size == data.length) data = Arrays.copyOf(data, size + (size >> 1) + 1);  // about 1.5 times
        data[size++] = x;
        changes++;
    }
    @SuppressWarnings("unchecked") T get(int i) { Objects.checkIndex(i, size); return (T) data[i]; }
    T remove(int i) {
        T old = get(i);
        System.arraycopy(data, i + 1, data, i, --size - i);
        data[size] = null;                                                     // otherwise a memory leak
        changes++;
        return old;
    }
    int capacity() { return data.length; }
    public Iterator<T> iterator() {
        return new Iterator<>() {
            int pos = 0; final int expected = changes;                         // remembers the state
            public boolean hasNext() { return pos != size; }
            public T next() {
                if (changes != expected) throw new ConcurrentModificationException();
                if (pos >= size) throw new NoSuchElementException();
                return get(pos++);
            }
        };
    }
}
var l = new MiniList<String>();
for (String s : "a b c d e".split(" ")) { l.add(s); System.out.print(l.capacity() + " "); }
System.out.println();
System.out.print(l.remove(1) + " removed: "); for (String s : l) System.out.print(s + " ");
System.out.println();
try {
    for (String s : l) l.add("x");
} catch (ConcurrentModificationException e) { System.out.println("fail-fast"); }
try { l.get(99); } catch (IndexOutOfBoundsException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
2 2 4 4 7 
b removed: a c d e 
fail-fast
Index 99 out of bounds for length 5
```

**Say it**: "The iterator remembers the number of changes. If it does not match any more, it throws the exception. So the reason is not several threads, but a change past the iterator."

**2. A thread pool**

```java
class MiniPool implements AutoCloseable {
    private final BlockingQueue<Runnable> queue = new LinkedBlockingQueue<>();
    private final List<Thread> workers = new ArrayList<>();
    private static final Runnable STOP = () -> { };
    MiniPool(int n) {
        for (int i = 1; i <= n; i++) {
            Thread t = new Thread(() -> {
                try {
                    for (Runnable r; (r = queue.take()) != STOP; )  // waits when there is nothing to do
                        try { r.run(); } catch (RuntimeException e) {
                            System.out.println("task failed: " + e.getMessage());
                        }
                } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            }, "mini-" + i);
            workers.add(t); t.start();
        }
    }
    void execute(Runnable r) { queue.add(r); }
    <T> CompletableFuture<T> submit(Supplier<T> s) {
        var f = new CompletableFuture<T>();
        execute(() -> {
            try { f.complete(s.get()); } catch (RuntimeException e) { f.completeExceptionally(e); }
        });
        return f;
    }
    public void close() throws InterruptedException {
        workers.forEach(w -> queue.add(STOP));                                 // one stop sign for each thread
        for (Thread t : workers) t.join();
    }
}
var names = ConcurrentHashMap.<String>newKeySet();
var sum = new AtomicInteger();
try (var pool = new MiniPool(3)) {
    for (int i = 1; i <= 100; i++) {
        int k = i;
        pool.execute(() -> {
            names.add(Thread.currentThread().getName());
            sum.addAndGet(k);
            try { Thread.sleep(1); } catch (InterruptedException e) { }
        });
    }
    System.out.println("result: " + pool.submit(() -> 6 * 7).join());
    pool.execute(() -> { throw new IllegalStateException("oops"); });
}
System.out.println("sum " + sum + ", threads used " + new TreeSet<>(names));
```
**Output**:
```
result: 42
task failed: oops
sum 5050, threads used [mini-1, mini-2, mini-3]
```

**Three questions that you can answer now**: Why does the pool survive an exception in a task? (It is caught in the loop.) Where does a waiting thread wait? (In `take()`.) Why does the program not end without `close()`? (The workers wait for ever.)

**3. A lock with a time limit instead of a deadlock**

```java
class Account {
    final String name;
    int money = 100;
    final ReentrantLock lock = new ReentrantLock();
    Account(String n) { name = n; }
}
static boolean transfer(Account from, Account to, int amount) throws InterruptedException {
    for (int attempt = 0; attempt < 50; attempt++) {
        if (from.lock.tryLock(10, TimeUnit.MILLISECONDS)) {
            try {
                if (to.lock.tryLock(10, TimeUnit.MILLISECONDS)) {
                    try {
                        if (from.money < amount) return false;
                        from.money -= amount;
                        to.money += amount;
                        return true;
                    }
                    finally { to.lock.unlock(); }
                }
            } finally { from.lock.unlock(); }  // release EVERYTHING, then try again
        }
        Thread.sleep(ThreadLocalRandom.current().nextInt(5));                  // random pause against a livelock
    }
    return false;
}
var a = new Account("A"); var b = new Account("B");
try (var pool = Executors.newFixedThreadPool(2)) {
    for (int i = 0; i < 40; i++) { pool.submit(() -> transfer(a, b, 1)); pool.submit(() -> transfer(b, a, 1)); }
}
System.out.println("no deadlock, total " + (a.money + b.money));
```
**Output**:
```
no deadlock, total 200
```

A fixed order of the locks is simpler. This version is needed when you do not know the locks in advance.

### 7.7 What the Interviewer Really Wants to Know

| Question | What is behind it | So make sure you mention |
|---|---|---|
| "How does `HashMap` work?" | Do you understand your daily tools? | `equals`/`hashCode`, collision, resize |
| "Why is `String` immutable?" | Can you explain design decisions? | At least two reasons with consequences |
| "Checked or unchecked?" | Do you think about error handling? | What you do in **your** project and why |
| "What is a deadlock?" | Can you find errors that seldom occur? | Thread dump, order of locks |
| "`ArrayList` or `LinkedList`?" | Do you choose deliberately? | A clear recommendation, not only a table |
| "Interface or abstract class?" | Can you design? | An example from your project |
| "What does `volatile` do?" | Do you know the limit of a tool? | What it does **not** do |
| "Write a singleton" | Do you think of threads, tests, serialization? | Enum or holder, and why Spring makes it unnecessary |

A correct definition answers the first column. A good answer also answers the second one.

### 7.8 The Star List for the Evening

Write down only what did **not** come immediately. The second column forces you to find out exactly what is missing.

| Topic with ⭐ | What exactly was missing? | My sentence for tomorrow | Repeated |
|---|---|---|---|
| *Example: thread pool* | *Order of queue and maximum* | *"First the queue, only then more threads"* | ☐ |
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |
| `____` | `____` | `____` | ☐ |

Compare the list with the weak topics from the mock interviews on Days 25 and 26. What appears for the **third** time gets half an hour of its own tomorrow morning, before the new material. For everything else, reading your own sentence once is enough.

**How do you know that a topic is finished?** You can explain it without notes, you can write a small example, and you can answer one "why?". If one of the three is missing, the star stays.

---

## 8. Common Mistakes & Anti-Patterns

### Mistake 1: Only Reading

After an hour everything seems known, and in the interview nothing comes. ✅ First speak or write, then compare.

### Mistake 2: `equals` Without `hashCode`

```java
class Key {
    final int id;
    Key(int id) { this.id = id; }
    @Override public boolean equals(Object o) { return o instanceof Key k && k.id == id; }
}
System.out.println(new HashMap<>(Map.of(new Key(1), "x")).get(new Key(1)));
```
**Output**:
```
null
```

✅ Always both, or a record.

### Mistake 3: Comparing `Integer` With `==`

It works in the test with small numbers and fails in production from 128 on. ✅ `equals`, or `int`.

### Mistake 4: An Empty `catch` Block

```java
int age = 30;
try { age = Integer.parseInt("3O"); } catch (NumberFormatException e) { }  // the letter O
System.out.println("saved: " + age);
```
**Output**:
```
saved: 30
```

Nobody will find out why the change did not arrive. ✅ Log it with the cause, or pass it on.

### Mistake 5: `Exception` Instead of the Specific Type

`catch (Exception e)` around 50 lines also hides programming errors. ✅ Small blocks, exact types.

### Mistake 6: Raw Types

`List list = new ArrayList();` ✅ Always with a type. Otherwise the error appears far away from its cause.

### Mistake 7: Synchronizing on the Wrong Object

```java
class Counter { static int n; synchronized void hit() { n++; } }  // locks this …
var threads = new ArrayList<Thread>();
// … but there are 8 objects
for (int i = 0; i < 8; i++) {
    var own = new Counter();
    threads.add(new Thread(() -> { for (int k = 0; k < 50_000; k++) own.hit(); }));
}
threads.forEach(Thread::start); for (var t : threads) t.join();
System.out.println("correct: " + (Counter.n == 400_000));
```
**Output**:
```
correct: false
```

✅ The lock must belong to the data: for a static field, a static lock.

### Mistake 8: Swallowing the `InterruptedException`

✅ Pass it on, or set the marker again with `Thread.currentThread().interrupt()`.

### Mistake 9: Forgetting `shutdown()`

The program does not end, because the threads of the pool are still waiting. ✅ `try (var pool = …)` since Java 19, otherwise `shutdown()` in `finally`.

### Mistake 10: Learning New Topics Today

Today is for repeating. A new topic takes the time for ten known ones. ✅ Write it on a list for after the interview.

---

## 9. Interview Questions & Answers

The first 50 questions are the most frequent ones for Days 1–7. Aim: 30 seconds each. The answers are deliberately short. Whoever asks more will hear more.

### Category A: Core Java (12 Questions)

---

**Q1 🟢: Why is Java platform-independent?**

**Answer**: The compiler creates bytecode, and each system has its own JVM that executes it. The program is portable, the JVM is not.

---

**Q2 🟢: What is the difference between JDK, JRE and JVM?**

**Answer**: The JVM executes bytecode. The JRE is the JVM with the standard library. The JDK also contains compiler and tools.

---

**Q3 🟢: What are the four pillars of OOP?**

**Answer**: Encapsulation protects data, abstraction hides complexity, inheritance takes over behaviour, polymorphism lets the same call act differently.

---

**Q4 🟢: Is Java purely object-oriented?**

**Answer**: No. The eight primitive types are not objects, and static methods belong to no object.

---

**Q5 🟡: Composition or inheritance?**

**Answer**: Inheritance only for a real *is a* relation. Otherwise composition: more flexible, exchangeable, and no dependency on the inside of the superclass.

```java
class CountingList<T> extends ArrayList<T> {
    int added;
    @Override public boolean add(T t) { added++; return super.add(t); }
    @Override public boolean addAll(Collection<? extends T> c) { added += c.size(); return super.addAll(c); }
}
class CountingSet<T> extends HashSet<T> {
    int added;
    @Override public boolean add(T t) { added++; return super.add(t); }
    @Override public boolean addAll(Collection<? extends T> c) { added += c.size(); return super.addAll(c); }
}
var l = new CountingList<Integer>();
l.addAll(List.of(1, 2, 3));
var h = new CountingSet<Integer>();
h.addAll(List.of(1, 2, 3));
System.out.println(l.added + " " + h.added);
```
**Output**:
```
3 6
```

The set counts twice, because `HashSet.addAll` calls `add` internally. You only know this if you know the superclass from the inside. That is exactly the disadvantage.

---

**Q6 🟡: What does `static` mean?**

**Answer**: It belongs to the class and not to an object. There is only one copy. A static method has no `this`.

---

**Q7 🟡: Can you override a static or private method?**

**Answer**: No. Static ones are hidden, private ones are invisible to the subclass. Both are decided at compile time.

```java
class P { static String s() { return "P"; } } class C extends P { static String s() { return "C"; } }
P x = new C(); System.out.println(x.s() + " " + C.s());
```
**Output**:
```
P C
```

---

**Q8 🟢: What does `final` do?**

**Answer**: Variable: assign once. Method: do not override. Class: do not extend. The object behind a final reference can still change.

---

**Q9 🟡: What is a constructor, and can it be private?**

**Answer**: It initializes the object, has the name of the class and no return type. Private for singletons, helper classes and factory methods. If you write none, there is an empty one.

---

**Q10 🟡: `this` and `super`?**

**Answer**: `this` is the present object, `this()` another constructor. `super` accesses the superclass, `super()` its constructor. Only one of the two calls is possible in a constructor.

---

**Q11 🟡: What is a marker interface?**

**Answer**: An interface without methods that only marks something, for example `Serializable`. Today, annotations are usually used for this.

---

**Q12 🟡: What is autoboxing, and what is dangerous about it?**

**Answer**: The automatic change between `int` and `Integer`. Dangers: `NullPointerException` when unboxing, `==` compares references, and many unnecessary objects in loops.

```java
Long sum = 0L; int created = 0;
for (int i = 0; i < 1000; i++) { Long before = sum; sum += i; if (before != sum) created++; }
System.out.println("sum " + sum + ", new objects: more than 900? " + (created > 900));
```
**Output**:
```
sum 499500, new objects: more than 900? true
```

### Category B: Strings, Exceptions, Object (10 Questions)

---

**Q13 🟢: Why is `String` immutable?**

**Answer**: Shared literals in the pool, thread-safe, hash code can be stored, and checked values such as file names cannot be changed afterwards.

---

**Q14 🟢: `String`, `StringBuilder`, `StringBuffer`?**

**Answer**: Immutable; changeable and fast; changeable and synchronized. In loops, `StringBuilder`.

---

**Q15 🟡: What does `intern()` do?**

**Answer**: It returns the text from the pool and puts it there if it is missing.

```java
String a = new String("bed").intern(); System.out.println((a == "bed") + " " + (new String("bed") == "bed"));
```
**Output**:
```
true false
```

---

**Q16 🟢: `==` or `equals`?**

**Answer**: `==` compares references, `equals` the content, if it is overridden.

---

**Q17 🟡: What is the contract between `equals` and `hashCode`?**

**Answer**: Equal objects must have the same hash code. The reverse is not true. Otherwise hash collections do not find objects.

---

**Q18 🟢: Checked or unchecked?**

**Answer**: Checked: the compiler forces handling, for example `IOException`. Unchecked: subclasses of `RuntimeException`, mostly programming errors.

---

**Q19 🟡: Does `finally` always run?**

**Answer**: Almost: also with `return` and exceptions. Not with `System.exit()` or if the JVM crashes.

```java
static int f() {
    for (int i = 0; ; i++) { try { if (i == 1) return i; } finally { System.out.print("finally" + i + " "); } }
}
System.out.println(f());
```
**Output**:
```
finally0 finally1 1
```

---

**Q20 🟡: What does try-with-resources do?**

**Answer**: It closes every `AutoCloseable` automatically, in reverse order, before `catch` and `finally`. Errors when closing are attached as *suppressed*.

---

**Q21 🟡: `NoClassDefFoundError` or `ClassNotFoundException`?**

**Answer**: The exception comes when loading by name, for example `Class.forName`. The error comes when a class was there when compiling but is missing at runtime, or its initialization failed.

---

**Q22 🟡: How do you make a class immutable?**

**Answer**: `final` class, `private final` fields, no setters, copy changeable parameters when they come in and go out. Or a record with `List.copyOf`.

```java
final class Period0 {
    private final Date start;
    Period0(Date s) { start = new Date(s.getTime()); }      // copy in
    Date start() { return new Date(start.getTime()); }      // copy out
}
var d = new Date(0); var p = new Period0(d); d.setTime(99); p.start().setTime(77);
System.out.println(p.start().getTime());
```
**Output**:
```
0
```

### Category C: Collections (14 Questions)

---

**Q23 🟢: `ArrayList` or `LinkedList`?**

**Answer**: Array against nodes. `ArrayList`: fast by index, compact memory; almost always the right choice. `LinkedList` only for changes at the ends, and there `ArrayDeque` is better.

---

**Q24 🟡: How does `HashMap` work?**

**Answer**: Hash → bucket index → compare with `equals`. Collisions as a list, from eight entries on as a tree if there are at least 64 buckets. At 75 % full, it doubles.

---

**Q25 🟡: What happens with a collision?**

**Answer**: Both entries are in the same bucket. When searching, the hash and then `equals` decide.

```java
var m = new HashMap<String, Integer>(); m.put("Aa", 1); m.put("BB", 2);
System.out.println(("Aa".hashCode() == "BB".hashCode()) + " " + m.get("Aa") + " " + m.get("BB"));
```
**Output**:
```
true 1 2
```

---

**Q26 🟢: `HashMap` or `Hashtable`?**

**Answer**: `Hashtable` is old, completely synchronized and allows no `null`. For several threads, `ConcurrentHashMap` is better.

---

**Q27 🟡: How does `ConcurrentHashMap` stay fast?**

**Answer**: Reading without a lock, writing locks only one bucket, an empty bucket is filled with CAS. In addition, atomic methods such as `merge`.

---

**Q28 🟢: How does a `HashSet` work inside?**

**Answer**: It is a `HashMap` in which the elements are the keys and the value is always the same dummy object.

---

**Q29 🟡: `HashMap`, `LinkedHashMap`, `TreeMap`?**

**Answer**: No order; insertion or access order; sorted by key with O(log n).

```java
for (Map<String, Integer> m : List.of(new HashMap<String, Integer>(), new LinkedHashMap<String, Integer>(), new TreeMap<String, Integer>())) {
    for (String k : List.of("ward", "bed", "icu", "a")) m.put(k, k.length());
    System.out.print(m.keySet() + " ");
}
System.out.println();
```
**Output**:
```
[bed, a, icu, ward] [ward, bed, icu, a] [a, bed, icu, ward] 
```

---

**Q30 🟢: `Comparable` or `Comparator`?**

**Answer**: `compareTo` within the class for the natural order; `compare` outside for any others.

---

**Q31 🟡: Fail-fast or fail-safe?**

**Answer**: Fail-fast iterators throw a `ConcurrentModificationException` if the collection is changed from outside. Concurrent collections work on a snapshot or are weakly consistent.

---

**Q32 🟡: How do you delete while iterating?**

**Answer**: `removeIf` or `Iterator.remove()`. Never `list.remove()` in the for-each loop.

---

**Q33 🟡: What is type erasure?**

**Answer**: The compiler checks the generic types and then removes them. At runtime there is only `List`. Therefore no `new T()` and no `instanceof List<String>`.

```java
class Box<T> { T value; } 
System.out.println(Box.class.getDeclaredField("value").getType().getSimpleName() + " "
        + (new Box<String>().getClass() == new Box<Integer>().getClass()));
```
**Output**:
```
Object true
```

---

**Q34 🟡: What does PECS mean?**

**Answer**: *Producer extends, consumer super*. To read `? extends T`, to write `? super T`.

---

**Q35 🔴: Why should a map key be immutable?**

**Answer**: If its hash code changes, the entry is in the wrong bucket and cannot be found any more. It remains in memory all the same.

```java
var key = new HashSet<>(Set.of(1)); var m = new HashMap<Set<Integer>, String>(); m.put(key, "x");
key.add(2); System.out.println(m.get(key) + " " + m.size());
```
**Output**:
```
null 1
```

---

**Q36 🟡: `Iterator` or `ListIterator`?**

**Answer**: `ListIterator` can also go backwards, replace, insert and give the index; but only for lists.

```java
var l = new ArrayList<>(List.of("a", "b", "c"));
for (var it = l.listIterator(); it.hasNext(); ) {
    String x = it.next();
    if (x.equals("b")) { it.set("B"); it.add("b2"); }
}
System.out.println(l);
```
**Output**:
```
[a, B, b2, c]
```

### Category D: Threads (8 Questions)

---

**Q37 🟢: Process or thread?**

**Answer**: A process has its own memory. Threads of a process share the heap, but each has its own stack.

---

**Q38 🟢: `start()` or `run()`?**

**Answer**: `start()` creates a new thread. `run()` is an ordinary method call.

---

**Q39 🟡: Name the states of a thread.**

**Answer**: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED.

---

**Q40 🟢: `sleep()` or `wait()`?**

**Answer**: `sleep` keeps the lock. `wait` releases it, needs `synchronized`, and is woken by `notify`.

```java
var lock = new Object(); var log = Collections.synchronizedList(new ArrayList<String>());
var t = new Thread(() -> {
    synchronized (lock) { try { lock.wait(); } catch (InterruptedException e) { } log.add("woken"); }
});
t.start(); while (t.getState() != Thread.State.WAITING) Thread.sleep(1);
synchronized (lock) { log.add("main has the lock, although t is still inside"); lock.notify(); }
t.join(); System.out.println(log);
```
**Output**:
```
[main has the lock, although t is still inside, woken]
```

---

**Q41 🟡: What does `synchronized` guarantee?**

**Answer**: Only one thread at a time in the section with the same lock, and visibility of all changes for the next one.

---

**Q42 🟡: What does `volatile` guarantee?**

**Answer**: Visibility and order, but no atomicity. Good for a stop flag, not for `count++`.

```java
class Worker { volatile boolean stop; }
var w = new Worker(); var t = new Thread(() -> { long n = 0; while (!w.stop) n++; });
t.start(); Thread.sleep(50); w.stop = true; t.join(2000);
System.out.println("stopped: " + !t.isAlive());
```
**Output**:
```
stopped: true
```

Without `volatile`, this loop might never end, because the thread keeps working with the old value.

---

**Q43 🟡: What is a deadlock, and how do you prevent it?**

**Answer**: Two threads wait for each other's locks for ever. Same order of locks, or `tryLock` with a time limit.

---

**Q44 🟡: Why a thread pool?**

**Answer**: Creating threads is expensive and must be limited. The pool reuses them and has a queue.

### Category E: Concurrency Tools (6 Questions)

---

**Q45 🟡: In what order does the pool use its threads and queue?**

**Answer**: First up to core threads, then the queue, then up to the maximum, then reject.

---

**Q46 🟡: `Future` or `CompletableFuture`?**

**Answer**: With `Future`, `get()` blocks. `CompletableFuture` can be linked, combined, and has error handling.

---

**Q47 🟡: `ReentrantLock` or `synchronized`?**

**Answer**: The lock can do `tryLock`, time limits, interruption and fairness, but must be released in `finally`. Otherwise `synchronized`.

---

**Q48 🟡: What is a `BlockingQueue` for?**

**Answer**: For producers and consumers: `put` waits when it is full, `take` when it is empty.

```java
var q = new ArrayBlockingQueue<Integer>(1);
System.out.println(q.offer(1) + " " + q.offer(2) + " " + q.poll() + " " + q.poll(10, TimeUnit.MILLISECONDS));
```
**Output**:
```
true false 1 null
```

---

**Q49 🔴: How does `AtomicInteger` work without a lock?**

**Answer**: With *compare and swap*: write only if the value is still the expected one, otherwise repeat.

```java
static int addMax10(AtomicInteger a, int d) {
    int old, next;
    do { old = a.get(); next = Math.min(10, old + d); } while (!a.compareAndSet(old, next));
    return next;
}
var a = new AtomicInteger(7);
System.out.println(addMax10(a, 2) + " " + addMax10(a, 5));
```
**Output**:
```
9 10
```

---

**Q50 🟡: What are virtual threads?**

**Answer**: Light threads of the JVM since Java 21. When they wait, they release the operating system thread. For many waiting tasks, not for calculations.

### Category F: Predict the Output (10 Questions)

---

**Q51 🟡: Predict the output — interface and class with the same method:**
```java
interface Shape { default String n() { return "shape"; } }
class Base { public String n() { return "base"; } }
class Circle extends Base implements Shape { }
Shape s = new Circle();
System.out.println(s.n());
```
**Answer**:
```
base
```

The class wins against the interface, regardless of the type of the variable.

---

**Q52 🟢: Predict the output — characters and numbers:**
```java
System.out.println('a' + 'b' + "c" + 'd' + 1);
System.out.println((char) ('a' + 1) + "" + (int) '0');
```
**Answer**:
```
195cd1
b48
```

`'a' + 'b'` = 97 + 98 = 195. As soon as a text appears, joining begins.

---

**Q53 🔴: Predict the output — generic method and list of `Object`:**
```java
static <T> List<T> twice(T a, T b) { return Arrays.asList(a, b); }
var l = twice(1, "x");
System.out.println(l.get(0).getClass().getSimpleName() + " " + l.size() + " "
        + Arrays.asList(new int[]{1, 2}).size() + " " + Arrays.asList(new Integer[]{1, 2}).size());
```
**Answer**:
```
Integer 2 1 2
```

T becomes a common supertype. An `int[]` is **one** object for `asList`, because primitives cannot be a T.

---

**Q54 🟡: Predict the output — `continue` with a label:**
```java
outer:
for (int i = 0; i < 3; i++) for (int j = 0; j < 3; j++) {
    if (j == i) continue outer;
    System.out.print(i + "" + j + " ");
}
System.out.println();
```
**Answer**:
```
10 20 21 
```

`continue outer` goes to the next `i`. For i = 0, nothing is printed at all.

---

**Q55 🟡: Predict the output — `LinkedHashMap` when overwriting:**
```java
var m = new LinkedHashMap<String, Integer>();
m.put("a", 1); m.put("b", 2); m.put("a", 3);
System.out.print(m + " ");
m.remove("a"); m.put("a", 4);
System.out.println(m);
```
**Answer**:
```
{a=3, b=2} {b=2, a=4}
```

Overwriting does not change the position. Only deleting and inserting again does.

---

**Q56 🔴: Predict the output — static nested singletons:**
```java
class S { static S one = new S(); static int n = 10; int seen; S() { seen = n; n++; } }
System.out.println(S.one.seen + " " + S.n);
```
**Answer**:
```
0 10
```

The static parts run from top to bottom. The constructor sees `n = 0` and makes it 1. Then `n = 10` overwrites it.

---

**Q57 🟡: Predict the output — comparing arrays:**
```java
int[] a = {1, 2}, b = {1, 2}; int[][] c = {{1}}, d = {{1}};
System.out.println(a.equals(b) + " " + Arrays.equals(a, b) + " " + Arrays.equals(c, d) + " "
        + Arrays.deepEquals(c, d));
```
**Answer**:
```
false true false true
```

Arrays do not override `equals`. For nested arrays, you need `deepEquals`.

---

**Q58 🔴: Predict the output — suppressed exceptions:**
```java
class R implements AutoCloseable { public void close() { throw new IllegalStateException("close"); } }
try (var r = new R()) { System.out.print("body "); }
catch (IllegalStateException e) { System.out.println(e.getMessage() + " " + e.getSuppressed().length); }
```
**Answer**:
```
body close 0
```

If only closing fails, this **is** the main exception, and nothing is suppressed.

---

**Q59 🔴: Predict the output — locks and reentrancy:**
```java
var lock = new ReentrantLock();
lock.lock(); lock.lock(); lock.unlock();
System.out.print(lock.isLocked() + " " + lock.getHoldCount() + " ");
lock.unlock();
try { lock.unlock(); } catch (IllegalMonitorStateException e) { System.out.println("one too many"); }
```
**Answer**:
```
true 1 one too many
```

The lock counts. It must be released as often as it was taken.

---

**Q60 🟡: Predict the output — `CompletableFuture` with two errors:**
```java
var f = CompletableFuture.<Integer>supplyAsync(() -> { throw new RuntimeException("a"); })
        .exceptionally(e -> 1)
        .thenApply(x -> x / 0)
        .exceptionally(e -> 2)
        .thenApply(x -> x + 10);
System.out.println(f.join());
```
**Answer**:
```
12
```

Each `exceptionally` repairs the chain up to this point. Afterwards it continues normally.

---

> [!TIP]
> **Day 27 Completion Checklist** ✅
> - [ ] First recalled each topic, only then read
> - [ ] Can explain the order when creating an object
> - [ ] Can explain why fields and static methods are not polymorphic
> - [ ] Can draw the exception hierarchy with ten classes
> - [ ] Know what the compiler puts into the string pool
> - [ ] Can name the two rules of `hashCode`
> - [ ] Drawn the collection hierarchy from memory
> - [ ] Can explain `HashMap.put` in five steps
> - [ ] Know why deleting the second last element throws no exception
> - [ ] Can explain PECS
> - [ ] Can draw the six thread states
> - [ ] Can explain atomicity, visibility and order
> - [ ] Can explain the four steps of a thread pool
> - [ ] At least 15 of the 20 programs correct
> - [ ] Solved at least eight of the eleven warm-up tasks on paper
> - [ ] Can build a small `ArrayList` with a fail-fast iterator
> - [ ] Can explain how a thread pool is built inside
> - [ ] Answered the 50 questions aloud in 30 seconds each
> - [ ] Repeated the topics with a ⭐ in the evening
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 28)**: Revision Day 2 — Java 8 to 21, Spring, JPA, microservices, SQL and design patterns, with 40 rapid-fire questions 🚀
