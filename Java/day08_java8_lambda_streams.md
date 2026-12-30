# 📘 Day 8 — Java 8 (Part 1): Lambda Expressions, Functional Interfaces & Streams

**Duration**: ~4 hours
**Goal**: Write lambdas, method references and stream pipelines without hesitation, and explain what happens underneath — because "Java 8 features" is the most common follow-up to any Core Java answer.

---

## 📑 Table of Contents

1. [Why Java 8 Matters](#1-why-java-8-matters)
   - 1.1 What Shipped in Java 8
   - 1.2 Imperative vs Declarative
2. [Lambda Expressions](#2-lambda-expressions)
   - 2.1 From Anonymous Class to Lambda, Step by Step
   - 2.2 Every Syntax Form
   - 2.3 Target Typing — Where a Lambda Gets Its Type
   - 2.4 Variable Capture & "Effectively Final"
   - 2.5 `this` Inside a Lambda
   - 2.6 What the Compiler Generates
   - 2.7 Checked Exceptions in Lambdas
3. [Functional Interfaces](#3-functional-interfaces)
   - 3.1 The One-Abstract-Method Rule
   - 3.2 The Big Four — Predicate, Function, Consumer, Supplier
   - 3.3 Two-Argument Versions
   - 3.4 UnaryOperator & BinaryOperator
   - 3.5 Primitive Specializations
   - 3.6 Composing Functions
   - 3.7 Writing Your Own
   - 3.8 Higher-Order Functions
4. [Method References](#4-method-references)
   - 4.1 The Four Types
   - 4.2 Bound vs Unbound — The Confusing Pair
   - 4.3 Constructor References
   - 4.4 When a Lambda Is Better
5. [Stream Fundamentals](#5-stream-fundamentals)
   - 5.1 What a Stream Is (and Is Not)
   - 5.2 The Sample Data
   - 5.3 Creating Streams
   - 5.4 Pipeline Anatomy & Lazy Evaluation
6. [Intermediate Operations](#6-intermediate-operations)
7. [Terminal Operations](#7-terminal-operations)
8. [Collectors in Detail](#8-collectors-in-detail)
9. [Primitive Streams](#9-primitive-streams)
10. [Pipeline Internals](#10-pipeline-internals)
11. [Parallel Streams](#11-parallel-streams)
12. [Stream Coding Problems — Solved](#12-stream-coding-problems--solved)
    - 12.1 Refactoring Workshop — Three Real Methods
    - 12.2 Debugging a Stream
13. [Common Mistakes & Anti-Patterns (10)](#13-common-mistakes--anti-patterns)
14. [Interview Questions & Answers (60+)](#14-interview-questions--answers)

---

## 1. Why Java 8 Matters

Java 8 (2014) is still the version most service-based projects were built on, and it changed how everyday Java is written. Interviewers use it as a quick filter: a candidate who has only read about lambdas is easy to spot once asked to write a `groupingBy`.

### 1.1 What Shipped in Java 8

| Feature | What It Gives You | Covered |
|---------|-------------------|---------|
| **Lambda expressions** | Pass behaviour as an argument | Today |
| **Functional interfaces** (`java.util.function`) | Ready-made types for lambdas | Today |
| **Method references** | Shorter lambdas that only call one method | Today |
| **Stream API** | Declarative processing of data | Today |
| **`Optional`** | An explicit "might be absent" return type | Day 9 |
| **Date/Time API** (`java.time`) | Immutable, thread-safe dates | Day 9 |
| **Default & static interface methods** | Evolve interfaces without breaking code | Day 9 |
| **`CompletableFuture`** | Composable async code | Day 7 |
| **Metaspace** | Replaced PermGen | Day 1 |

These are not separate ideas. The Stream API needed lambdas to be usable, lambdas needed functional interfaces to have a type, and adding `stream()` to `Collection` needed default methods so that every existing implementation did not break.

```
            Stream API  ── the goal: declarative data processing
                │
     ┌──────────┼────────────────┐
     ▼          ▼                ▼
  Lambdas   Default methods   Optional
     │      (Collection.stream()  (findFirst() may
     ▼       added safely)         find nothing)
 Functional
 interfaces ── every lambda needs a target type
```

> [!TIP]
> **Say this in an interview**: "The features of Java 8 support each other. Streams were the goal, lambdas made them practical, functional interfaces gave lambdas a type, and default methods let `Collection` gain `stream()` without breaking existing code." It shows you understand the design, not just the list.

### 1.2 Imperative vs Declarative

**Imperative** code describes *how*: create a list, loop, check, add. **Declarative** code describes *what*: keep these, transform those, collect the result.

```java
// Imperative (Java 7): HOW
List<String> result = new ArrayList<>();
for (Employee e : employees) {
    if (e.salary() > 70000) {
        result.add(e.name().toUpperCase());
    }
}
Collections.sort(result);
System.out.println(result);

// Declarative (Java 8): WHAT
List<String> names = employees.stream()
    .filter(e -> e.salary() > 70000)
    .map(e -> e.name().toUpperCase())
    .sorted()
    .collect(Collectors.toList());
System.out.println(names);
```
**Output**:
```
[ASHA, BILAL, DEEPAK, ESHA]
[ASHA, BILAL, DEEPAK, ESHA]
```

| | Imperative loop | Stream pipeline |
|---|---|---|
| Describes | Steps | Result |
| Mutable variables | Usually needed | None |
| Reading order | Nested, inside out | Top to bottom |
| Parallelising | Rewrite by hand | `.parallelStream()` |
| Debugging | Easy, step through | Harder, use `peek()` |
| Early exit / index access | Natural (`break`, `i`) | Awkward |

> [!NOTE]
> **Streams are not automatically faster.** For a small list a plain loop is often slightly quicker, because a pipeline has setup cost. The benefit is readability and fewer bugs. Say that openly; claiming "streams are faster" is a common wrong answer.

> [!TIP]
> **From Your Project**: In your Healthcare project, the Patient E-Chart needed patients filtered by admission date, sorted by severity and grouped by department. As nested loops that is about 25 lines with two temporary maps. As a pipeline it is one statement: `filter → sorted → collect(groupingBy(...))`.

---

## 2. Lambda Expressions

> A **lambda expression** is an anonymous function: a block of code with parameters and a body, but no name, that can be stored in a variable, passed to a method or returned.

**Analogy**: Before Java 8, handing someone an instruction meant wrapping it in a formal letter with a header, an address and a signature (an anonymous class), even if the instruction was "sort by name". A lambda is a sticky note with just the instruction.

### 2.1 From Anonymous Class to Lambda, Step by Step

```java
List<String> names = new ArrayList<>(List.of("Chitra", "Asha", "Bilal"));

// Step 0 — anonymous inner class (Java 7)
names.sort(new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.compareTo(b);
    }
});

// Step 1 — drop the class and method boilerplate; keep parameters and body
names.sort((String a, String b) -> { return a.compareTo(b); });

// Step 2 — the compiler already knows the parameter types
names.sort((a, b) -> { return a.compareTo(b); });

// Step 3 — single expression: drop the braces and return
names.sort((a, b) -> a.compareTo(b));

// Step 4 — it only calls one existing method: use a method reference
names.sort(String::compareTo);

System.out.println(names);
```
**Output**:
```
[Asha, Bilal, Chitra]
```

Why can the compiler drop so much? `List.sort()` expects a `Comparator<String>`, and `Comparator` has exactly **one** abstract method, `compare(T, T)`. So the method name, parameter types and return type are all already known. Only the body is new information.

### 2.2 Every Syntax Form

```
     (a, b)        ->        a + b
   ─────────     ─────    ───────────
   parameters    arrow       body
```

| Form | Example | Rule |
|------|---------|------|
| No parameters | `() -> 42` | Empty parentheses are required |
| One parameter | `x -> x * 2` | Parentheses optional if the type is omitted |
| One typed parameter | `(int x) -> x * 2` | Parentheses required once a type is written |
| Many parameters | `(a, b) -> a + b` | Parentheses required |
| Expression body | `x -> x * 2` | Value is returned automatically; no `return` |
| Block body | `x -> { int y = x * 2; return y; }` | `return` required if a value is expected |
| Void body | `s -> System.out.println(s)` | Nothing is returned |
| `var` parameters (Java 11) | `(var a, var b) -> a + b` | Lets you add annotations; all or none |

```java
Supplier<Integer> noArgs   = () -> 42;
Function<Integer, Integer> oneArg  = x -> x * 2;
BinaryOperator<Integer> twoArgs = (a, b) -> a + b;
Function<Integer, String> block = n -> {
    String parity = (n % 2 == 0) ? "even" : "odd";
    return n + " is " + parity;
};
Runnable task = () -> System.out.println("no input, no output");

System.out.println(noArgs.get() + " " + oneArg.apply(5) + " " + twoArgs.apply(3, 4));
System.out.println(block.apply(7));
task.run();
```
**Output**:
```
42 10 7
7 is odd
no input, no output
```

**Forms that do NOT compile**:

```java
// ❌ (a, int b) -> a + b          mixing typed and untyped parameters
// ❌ x, y -> x + y                 two parameters need parentheses
// ❌ x -> return x * 2;            'return' needs a block: x -> { return x * 2; }
// ❌ x -> { x * 2 }                a block needs 'return' and a semicolon
// ❌ () -> { return; }  as a Supplier    must return a value
```

### 2.3 Target Typing — Where a Lambda Gets Its Type

A lambda has **no type of its own**. The compiler looks at where it is used, the **target type**, and checks that it fits. The same text can therefore become different types:

```java
Predicate<String>         p = s -> s.isEmpty();   // T -> boolean
Function<String, Boolean> f = s -> s.isEmpty();   // T -> R
System.out.println(p.test("") + " " + f.apply("abc"));

Callable<Integer> c = () -> 1;                    // same text...
Supplier<Integer> s = () -> 1;                    // ...different type
System.out.println(c.call() + s.get());
```
**Output**:
```
true false
2
```

Consequences that show up as interview questions:

```java
// ❌ var x = () -> 1;               no target type: "cannot infer type for local variable x"
// ❌ Object o = () -> 1;            Object is not a functional interface
Object o = (Supplier<Integer>) () -> 1;    // ✅ a cast supplies the target type
System.out.println(o instanceof Supplier);
```
**Output**:
```
true
```

> [!CAUTION]
> **Overloads can make a lambda ambiguous.** If a class has both `run(Callable<T>)` and `run(Supplier<T>)`, the call `run(() -> 1)` fails with "reference to run is ambiguous". The fix is a cast at the call site or, better, different method names. This is why `ExecutorService.submit(() -> { throw new Exception(); })` resolves to `Callable`: only `Callable.call()` is allowed to throw a checked exception.

### 2.4 Variable Capture & "Effectively Final"

A lambda can use variables from the enclosing scope. It **captures** them.

| What is captured | Allowed? | Rule |
|---|---|---|
| Local variable / method parameter | ✅ | Must be `final` or **effectively final** (never reassigned) |
| Instance field | ✅ | No restriction; `this` is captured |
| Static field | ✅ | No restriction |

```java
int bonus = 500;                             // never reassigned → effectively final
Function<Integer, Integer> addBonus = s -> s + bonus;
System.out.println(addBonus.apply(1000));
```
**Output**:
```
1500
```

```java
void calculate() {
    int total = 0;
    employees.forEach(e -> total += e.age());
    // ❌ local variables referenced from a lambda expression
    //    must be final or effectively final
}
```

**Why the restriction?** A local variable lives on the **stack frame** of its method. A lambda may run later, on another thread, after that frame is gone. So the lambda receives a **copy** of the value. If both sides could change their own copy, they would silently disagree. Java forbids the situation instead.

```
Method frame (stack)                 Lambda object (heap)
┌───────────────────┐    copy       ┌────────────────────┐
│ bonus = 500       │ ────────────► │ captured: 500      │
└───────────────────┘               └────────────────────┘
   frame is popped when                may still run later,
   the method returns                  perhaps on another thread

Fields need no copy: they live on the heap, and the lambda captures `this`.
```

**The right ways around it**:

```java
// ❌ A one-element array compiles, but it is a hack and not thread-safe
int[] box = {0};
employees.forEach(e -> box[0] += e.age());

// ✅ Let the stream do the accumulating
int total = employees.stream().mapToInt(Employee::age).sum();

System.out.println(box[0] + " " + total);
```
**Output**:
```
268 268
```

> [!IMPORTANT]
> **"Effectively final" applies to the reference, not the object.** `List<String> list = new ArrayList<>()` is effectively final if you never write `list = …` again. The lambda may still call `list.add(...)`. That compiles, but changing shared state from a lambda is what breaks parallel streams (see §11).

### 2.5 `this` Inside a Lambda

In an anonymous class, `this` is the anonymous object. In a lambda, `this` is the **enclosing** object, because a lambda does not create a new scope.

```java
class Screen {
    String name = "Screen";
    void show() {
        Runnable anon = new Runnable() {
            String name = "Anonymous";
            public void run() { System.out.println("anonymous: " + this.name); }
        };
        Runnable lambda = () -> System.out.println("lambda: " + this.name);
        anon.run();
        lambda.run();
    }
}
new Screen().show();
```
**Output**:
```
anonymous: Anonymous
lambda: Screen
```

| | Anonymous class | Lambda |
|---|---|---|
| `this` means | The anonymous object | The enclosing object |
| Can implement | Any interface or class, any number of methods | Only a functional interface |
| Can have fields / state | ✅ Yes | ❌ No |
| Can shadow an outer local variable | ✅ Yes | ❌ No, same scope |
| Class file generated | `Outer$1.class` | None at compile time |
| Object creation | New object per evaluation | JVM may reuse non-capturing lambdas |

```java
String s = "outer";
// ❌ Function<String, String> f = s -> s + "!";
//    "variable s is already defined": a lambda parameter shares the enclosing scope
```

### 2.6 What the Compiler Generates

A common wrong answer is "a lambda is just a shorter anonymous class". It is not compiled that way:

1. The lambda **body** becomes a private method in the same class, e.g. `lambda$main$0`.
2. The place where the lambda appears becomes an **`invokedynamic`** instruction.
3. On **first** execution, the JVM calls `LambdaMetafactory`, which creates an implementation of the interface at runtime and links it.
4. Later executions reuse that link. If nothing is captured, HotSpot reuses the same object.

```
Source:      Runnable r = () -> System.out.println("hi");

Bytecode:    invokedynamic run:()Ljava/lang/Runnable;
                  │  first call only
                  ▼
             LambdaMetafactory ──► class implementing Runnable
                                        │ run() calls
                                        ▼
             private static void lambda$main$0() { println("hi"); }
```

```java
Runnable[] a = new Runnable[2];
for (int i = 0; i < 2; i++) a[i] = () -> System.out.println("hi");
System.out.println("non-capturing, same object: " + (a[0] == a[1]));

Runnable[] b = new Runnable[2];
for (int i = 0; i < 2; i++) { int n = i; b[i] = () -> System.out.println(n); }
System.out.println("capturing, same object:     " + (b[0] == b[1]));
```
**Output**:
```
non-capturing, same object: true
capturing, same object:     false
```

> [!NOTE]
> The specification does **not** promise either result, so never rely on lambda identity (`==`). What you should say is: "a non-capturing lambda does not need a new object each time, and HotSpot takes advantage of that."

**Why `invokedynamic`?** It keeps the class files small, avoids loading one class per lambda from disk, and leaves the JVM free to improve the strategy later without recompiling your code.

### 2.7 Checked Exceptions in Lambdas

The standard functional interfaces declare no checked exceptions, so this does not compile:

```java
// ❌ unreported exception IOException; must be caught or declared to be thrown
List<String> contents = paths.stream()
    .map(p -> Files.readString(p))
    .collect(Collectors.toList());
```

**Option 1 — catch inside, wrap in an unchecked exception** (move it to a named method):

```java
private static String read(Path p) {
    try {
        return Files.readString(p);
    } catch (IOException e) {
        throw new UncheckedIOException("Cannot read " + p, e);   // keeps the cause
    }
}
// usage
paths.stream().map(ReportService::read).collect(Collectors.toList());
```

**Option 2 — a reusable wrapper**:

```java
@FunctionalInterface
interface ThrowingFunction<T, R> {
    R apply(T t) throws Exception;

    static <T, R> Function<T, R> unchecked(ThrowingFunction<T, R> f) {
        return t -> {
            try { return f.apply(t); }
            catch (Exception e) { throw new RuntimeException(e); }
        };
    }
}

Function<String, Integer> length = ThrowingFunction.unchecked(s -> {
    if (s.isEmpty()) throw new Exception("empty input");
    return s.length();
});
System.out.println(length.apply("hello"));
try {
    length.apply("");
} catch (RuntimeException e) {
    System.out.println("cause: " + e.getCause().getMessage());
}
```
**Output**:
```
5
cause: empty input
```

> [!CAUTION]
> **Do not swallow the exception inside the lambda** (`catch (IOException e) { return null; }`). The pipeline carries on with a `null` in it, and you get a `NullPointerException` three steps later with no trace of the real cause.

---

## 3. Functional Interfaces

### 3.1 The One-Abstract-Method Rule

> A **functional interface** has exactly **one abstract method** (a *SAM* interface: Single Abstract Method). It may have any number of `default`, `static` and `private` methods.

```java
@FunctionalInterface
interface Validator<T> {
    boolean validate(T value);                       // the ONE abstract method

    default Validator<T> and(Validator<T> other) {   // ✅ default: allowed
        return v -> this.validate(v) && other.validate(v);
    }
    static <T> Validator<T> notNull() {              // ✅ static: allowed
        return v -> v != null;
    }
    boolean equals(Object o);                        // ✅ does not count: it is from Object
}

Validator<String> notNull = Validator.notNull();
Validator<String> ok = notNull.and(s -> s.length() >= 3);
System.out.println(ok.validate("abc") + " " + ok.validate("ab") + " " + ok.validate(null));
```
**Output**:
```
true false false
```

**Is `@FunctionalInterface` required?** No. Any interface with one abstract method works. The annotation asks the compiler to **check** it, so nobody can add a second abstract method later and break every lambda in the codebase. It is like `@Override`: optional but always worth writing.

| Interface | Functional? | Why |
|---|---|---|
| `Runnable`, `Callable`, `Comparator`, `ActionListener` | ✅ | One abstract method each |
| `Comparator` (it also declares `equals`) | ✅ | Public `Object` methods do not count |
| `Serializable` | ❌ | Zero abstract methods |
| `List`, `Iterator` | ❌ | More than one |
| Interface extending a functional interface, adding nothing | ✅ | Still one |
| Interface extending it and adding an abstract method | ❌ | Now two |

> [!TIP]
> **Favourite trick question**: "`Comparator` has two abstract methods, `compare` and `equals`. How is it a functional interface?" Because `equals(Object)` is a public method of `Object`, every implementing class already has it, so the specification excludes it from the count.

### 3.2 The Big Four — Predicate, Function, Consumer, Supplier

| Interface | Abstract method | Shape | Think of it as | Used by |
|---|---|---|---|---|
| `Predicate<T>` | `boolean test(T t)` | T → boolean | A **question** | `filter`, `removeIf`, `anyMatch` |
| `Function<T,R>` | `R apply(T t)` | T → R | A **converter** | `map`, `computeIfAbsent`, `toMap` |
| `Consumer<T>` | `void accept(T t)` | T → nothing | An **action** | `forEach`, `ifPresent`, `peek` |
| `Supplier<T>` | `T get()` | nothing → T | A **factory** | `orElseGet`, `generate`, `orElseThrow` |

```java
Predicate<Employee> wellPaid = e -> e.salary() >= 80000;
Function<Employee, String> toLabel = e -> e.name() + " (" + e.dept() + ")";
Consumer<String> print = s -> System.out.println("-> " + s);
Supplier<Employee> guest = () -> new Employee(0, "Guest", "None", 0, 0, "-");

for (Employee e : employees) {
    if (wellPaid.test(e)) {
        print.accept(toLabel.apply(e));
    }
}
print.accept(toLabel.apply(guest.get()));
```
**Output**:
```
-> Asha (IT)
-> Deepak (Finance)
-> Esha (IT)
-> Guest (None)
```

> [!IMPORTANT]
> **Remember the method names**, because interviewers ask for them directly: `test`, `apply`, `accept`, `get`. A quick way: a Predicate is *tested*, a Function is *applied*, a Consumer *accepts*, and from a Supplier you *get*.

### 3.3 Two-Argument Versions

| Interface | Abstract method | Example use |
|---|---|---|
| `BiPredicate<T,U>` | `boolean test(T, U)` | Compare two objects |
| `BiFunction<T,U,R>` | `R apply(T, U)` | `Map.compute`, `Map.replaceAll` |
| `BiConsumer<T,U>` | `void accept(T, U)` | `Map.forEach` |
| *(BiSupplier)* | — | Does not exist: a method cannot return two values |

```java
BiPredicate<String, Integer> longerThan = (s, n) -> s.length() > n;
BiFunction<Double, Double, Double> raise = (salary, pct) -> salary * (1 + pct / 100);
BiConsumer<String, Integer> row = (k, v) -> System.out.println(k + " = " + v);

System.out.println(longerThan.test("Healthcare", 5));
System.out.println(raise.apply(50000.0, 20.0));
new TreeMap<>(Map.of("beds", 40, "wards", 6)).forEach(row);
```
**Output**:
```
true
60000.0
beds = 40
wards = 6
```

There is no `TriFunction` in the JDK. If you need three arguments, write your own interface or, better, pass one object that holds them.

### 3.4 UnaryOperator & BinaryOperator

These are special cases where input and output types are the **same**:

```java
UnaryOperator<String> trim = String::trim;           // extends Function<String, String>
BinaryOperator<Integer> max = BinaryOperator.maxBy(Comparator.naturalOrder());

System.out.println("[" + trim.apply("  ward 5 ") + "]");
System.out.println(max.apply(3, 9));

List<String> cities = new ArrayList<>(List.of("pune", "mumbai"));
cities.replaceAll(String::toUpperCase);              // takes a UnaryOperator
System.out.println(cities);
System.out.println(Stream.of(5, 8, 2).reduce(0, Integer::sum));   // takes a BinaryOperator
```
**Output**:
```
[ward 5]
9
[PUNE, MUMBAI]
15
```

```
Function<T, R>            BiFunction<T, U, R>
     ▲                          ▲
     │ T = R                    │ T = U = R
UnaryOperator<T>          BinaryOperator<T>
```

### 3.5 Primitive Specializations

Generics cannot use primitives, so `Function<Integer, Integer>` boxes every value. For hot code there are primitive versions:

| Family | Examples | Abstract method |
|---|---|---|
| Takes a primitive | `IntPredicate`, `IntFunction<R>`, `IntConsumer` | `test(int)`, `apply(int)`, `accept(int)` |
| Returns a primitive | `ToIntFunction<T>`, `ToDoubleFunction<T>`, `IntSupplier` | `applyAsInt(T)`, `getAsInt()` |
| Both | `IntUnaryOperator`, `IntBinaryOperator`, `IntToDoubleFunction` | `applyAsInt(int)`, … |
| Mixed | `ObjIntConsumer<T>`, `ToIntBiFunction<T,U>` | `accept(T, int)` |

The same names exist for `Long` and `Double`. `BooleanSupplier` is the only boolean one.

```java
IntPredicate even = n -> n % 2 == 0;
ToDoubleFunction<Employee> pay = Employee::salary;
IntBinaryOperator area = (w, h) -> w * h;
IntToDoubleFunction half = n -> n / 2.0;

System.out.println(even.test(10) + " " + pay.applyAsDouble(employees.get(0)));
System.out.println(area.applyAsInt(4, 5) + " " + half.applyAsDouble(5));
```
**Output**:
```
true 90000.0
20 2.5
```

> [!NOTE]
> This is why `mapToInt(Employee::age).sum()` is better than `map(Employee::age).reduce(0, Integer::sum)`: the first uses `ToIntFunction` and never creates `Integer` objects.

### 3.6 Composing Functions

The interfaces have default methods for building bigger functions out of small ones.

**Predicate**: `and`, `or`, `negate`, and static `isEqual`, `not` (Java 11)

```java
Predicate<Employee> isIT = e -> e.dept().equals("IT");
Predicate<Employee> isYoung = e -> e.age() < 35;

System.out.println(employees.stream().filter(isIT.and(isYoung)).map(Employee::name).collect(Collectors.toList()));
System.out.println(employees.stream().filter(isIT.or(isYoung)).map(Employee::name).collect(Collectors.toList()));
System.out.println(employees.stream().filter(isIT.negate().and(isYoung.negate())).map(Employee::name).collect(Collectors.toList()));
System.out.println(Stream.of("a", "", "b").filter(Predicate.not(String::isEmpty)).count());
```
**Output**:
```
[Asha, Bilal]
[Asha, Bilal, Esha, Farhan, Hari]
[Chitra, Deepak, Gita]
2
```

`and` and `or` **short-circuit**, just like `&&` and `||`.

**Function**: `andThen` (left to right) and `compose` (right to left)

```java
Function<Integer, Integer> doubleIt = x -> x * 2;
Function<Integer, Integer> addTen   = x -> x + 10;

System.out.println(doubleIt.andThen(addTen).apply(5));   // (5 * 2) + 10
System.out.println(doubleIt.compose(addTen).apply(5));   // (5 + 10) * 2
System.out.println(Function.<Integer>identity().apply(5));
```
**Output**:
```
20
30
5
```

```
f.andThen(g):   x ──► f ──► g ──► result      "f, and then g"
f.compose(g):   x ──► g ──► f ──► result      "f composed with g": g goes first
```

**Consumer**: `andThen` only

```java
List<String> audit = new ArrayList<>();
Consumer<String> save = s -> audit.add("saved " + s);
Consumer<String> notifyUser = s -> audit.add("notified " + s);
save.andThen(notifyUser).accept("P001");
System.out.println(audit);
```
**Output**:
```
[saved P001, notified P001]
```

> [!TIP]
> **From Your Project**: Patient search in your Healthcare project has optional filters: department, status, doctor. Instead of eight `if` combinations, start with `Predicate<Patient> p = x -> true` and add `p = p.and(...)` for each filter the user filled in. Spring Data's `Specification` is the same idea applied to database queries.

### 3.7 Writing Your Own

Write a custom functional interface only when a built-in one does not fit: it must throw a checked exception, it takes three or more arguments, or the domain name adds real meaning.

```java
@FunctionalInterface
interface ScoringStrategy {
    int score(int pain, int mobility, int nutrition);
}

ScoringStrategy fallRisk = (pain, mobility, nutrition) -> mobility * 3 + pain;
ScoringStrategy general  = (pain, mobility, nutrition) -> pain + mobility + nutrition;

Map<String, ScoringStrategy> strategies = Map.of("FALL", fallRisk, "GENERAL", general);
System.out.println(strategies.get("FALL").score(2, 5, 1));
System.out.println(strategies.get("GENERAL").score(2, 5, 1));
```
**Output**:
```
17
8
```

That is the **Strategy pattern** without a class per strategy. If a strategy grows beyond a few lines or needs its own dependencies, move it back into a class; a lambda is not better by default.

### 3.8 Higher-Order Functions

A **higher-order function** takes a function as an argument, returns one, or both.

```java
// Returns a function: a configurable predicate factory
Function<Double, Predicate<Employee>> earnsMoreThan = min -> e -> e.salary() > min;

System.out.println(employees.stream().filter(earnsMoreThan.apply(80000.0)).count());
System.out.println(employees.stream().filter(earnsMoreThan.apply(60000.0)).count());

// Takes a function: "execute around" — setup and cleanup live in ONE place
<T> T timed(String label, Supplier<T> work) {
    long start = System.nanoTime();
    try {
        return work.get();
    } finally {
        long ms = (System.nanoTime() - start) / 1_000_000;
        System.out.println(label + " finished" + (ms >= 0 ? "" : "?"));
    }
}
int sum = timed("sum of ages", () -> employees.stream().mapToInt(Employee::age).sum());
System.out.println(sum);
```
**Output**:
```
3
5
sum of ages finished
268
```

Spring uses the "execute around" idea everywhere: `transactionTemplate.execute(status -> …)` and `jdbcTemplate.query(sql, (rs, n) -> …)` open and close the resources, and you pass only the part that changes.

`min -> e -> e.salary() > min` is a **curried** function: it takes its arguments one at a time. You rarely need it in business code, but you should be able to read it.

---

## 4. Method References

> A **method reference** (`::`) is shorthand for a lambda that does nothing except call one existing method.

### 4.1 The Four Types

| # | Type | Syntax | Example | Equivalent lambda |
|---|---|---|---|---|
| 1 | Static method | `Class::staticMethod` | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| 2 | Instance method of a **particular** object (bound) | `object::method` | `System.out::println` | `x -> System.out.println(x)` |
| 3 | Instance method of an **arbitrary** object (unbound) | `Class::method` | `String::toLowerCase` | `s -> s.toLowerCase()` |
| 4 | Constructor | `Class::new` | `ArrayList::new` | `() -> new ArrayList<>()` |

```java
// 1. Static
System.out.println(Stream.of("1", "2", "3").map(Integer::parseInt).mapToInt(i -> i).sum());

// 2. Bound: the object is fixed before the stream starts
String prefix = "Dr. ";
System.out.println(Stream.of("Asha", "Bilal").map(prefix::concat).collect(Collectors.toList()));

// 3. Unbound: each element becomes the object the method is called on
System.out.println(Stream.of("ICU", "OPD").map(String::toLowerCase).collect(Collectors.toList()));

// 4. Constructor
Supplier<List<String>> newList = ArrayList::new;
System.out.println(newList.get().size());
```
**Output**:
```
6
[Dr. Asha, Dr. Bilal]
[icu, opd]
0
```

### 4.2 Bound vs Unbound — The Confusing Pair

Types 2 and 3 both call an instance method. The difference is **where the object comes from**.

```
Bound:    prefix::concat         prefix is chosen now.
          s -> prefix.concat(s)         element = the ARGUMENT

Unbound:  String::toLowerCase    no object yet.
          s -> s.toLowerCase()          element = the OBJECT itself
```

With two parameters, an unbound reference uses the **first** as the object and the **second** as the argument:

```java
Comparator<String> byIgnoreCase = String::compareToIgnoreCase;   // (a, b) -> a.compareToIgnoreCase(b)
List<String> list = new ArrayList<>(List.of("b", "A", "c"));
list.sort(byIgnoreCase);
System.out.println(list);

BiPredicate<String, String> starts = String::startsWith;         // (s, p) -> s.startsWith(p)
System.out.println(starts.test("Healthcare", "Heal"));
```
**Output**:
```
[A, b, c]
true
```

> [!CAUTION]
> **A bound reference evaluates its object immediately.** `service::save` with a null `service` throws `NullPointerException` on that line, even if the reference is never called. The lambda `x -> service.save(x)` fails only when it runs.

```java
String text = null;
Supplier<Integer> lambda = () -> 1;
try {
    Supplier<Integer> ref = text::length;        // fails HERE, not at get()
} catch (NullPointerException e) {
    System.out.println("NPE while creating the reference");
}
```
**Output**:
```
NPE while creating the reference
```

### 4.3 Constructor References

The compiler picks the constructor whose parameters match the target type:

```java
class Ward {
    final String name; final int beds;
    Ward(String name) { this(name, 10); }
    Ward(String name, int beds) { this.name = name; this.beds = beds; }
    public String toString() { return name + ":" + beds; }
}

Function<String, Ward> one = Ward::new;               // Ward(String)
BiFunction<String, Integer, Ward> two = Ward::new;    // Ward(String, int)
System.out.println(one.apply("ICU") + " " + two.apply("OPD", 25));

// Array constructor reference: int -> array
String[] arr = Stream.of("x", "y").toArray(String[]::new);
System.out.println(arr.length + " " + arr.getClass().getSimpleName());

// Choosing a collection type
TreeSet<String> sorted = Stream.of("b", "a", "b").collect(Collectors.toCollection(TreeSet::new));
System.out.println(sorted);
```
**Output**:
```
ICU:10 OPD:25
2 String[]
[a, b]
```

### 4.4 When a Lambda Is Better

| Situation | Prefer |
|---|---|
| Lambda only passes its arguments to one method | Method reference: `map(Patient::getName)` |
| You need an extra argument or some logic | Lambda: `map(p -> format(p, locale))` |
| The class name is long and hides the meaning | Lambda: `map(o -> o.id())` rather than `map(OutpatientAppointmentRequest::id)` |
| The reference is ambiguous | Lambda |

A well-known ambiguity:

```java
// ❌ Stream.of(1, 2).map(Integer::toString)
//    Both toString() [unbound] and static toString(int) match → compile error
System.out.println(Stream.of(1, 2).map(i -> Integer.toString(i)).collect(Collectors.toList()));
System.out.println(Stream.of(1, 2).map(String::valueOf).collect(Collectors.toList()));
```
**Output**:
```
[1, 2]
[1, 2]
```

---

## 5. Stream Fundamentals

### 5.1 What a Stream Is (and Is Not)

> A **stream** is a sequence of elements from a source, on which you declare a pipeline of operations. It does **not** store data; it carries elements from a source through the operations.

**Analogy**: A collection is a **warehouse**: the goods sit there. A stream is a **conveyor belt** running out of the warehouse: goods pass stations that inspect, change or drop them. The belt holds nothing, and once it has run you cannot rewind it.

| | Collection | Stream |
|---|---|---|
| Purpose | Store data | Process data |
| Holds elements | ✅ Yes | ❌ No |
| Traversable | Many times | **Once** |
| Iteration | External (you write the loop) | Internal (the library loops) |
| Evaluation | Eager: all elements exist | Lazy: computed on demand |
| Size | Finite | Can be infinite |
| Modifies the source | You can add/remove | ❌ Never |

### 5.2 The Sample Data

The rest of this chapter uses one small dataset, so you can check every result by eye. It is written as a `record` to stay short; on Java 8 it would be an ordinary class with a constructor and getters.

```java
record Employee(int id, String name, String dept, double salary, int age, String city) {}

List<Employee> employees = List.of(
    new Employee(1, "Asha",   "IT",      90000, 30, "Pune"),
    new Employee(2, "Bilal",  "IT",      75000, 26, "Bengaluru"),
    new Employee(3, "Chitra", "HR",      50000, 41, "Pune"),
    new Employee(4, "Deepak", "Finance", 82000, 35, "Mumbai"),
    new Employee(5, "Esha",   "IT",      90000, 38, "Mumbai"),
    new Employee(6, "Farhan", "HR",      62000, 29, "Bengaluru"),
    new Employee(7, "Gita",   "Finance", 58000, 45, "Pune"),
    new Employee(8, "Hari",   "Sales",   45000, 24, "Mumbai"));
```

Note the details that make it useful: Asha and Esha **tie** on salary, Sales has only **one** employee, and the departments are not in sorted order.

### 5.3 Creating Streams

| Source | Code | Notes |
|---|---|---|
| Collection | `list.stream()` | The usual way |
| Map | `map.entrySet().stream()` | `Map` itself has no `stream()` |
| Array | `Arrays.stream(arr)` | Also `Arrays.stream(arr, from, to)` |
| Values | `Stream.of("a", "b")` | Varargs |
| Empty | `Stream.empty()` | Return this instead of `null` |
| Maybe-null value | `Stream.ofNullable(x)` | Java 9; 0 or 1 element |
| Infinite, from a seed | `Stream.iterate(1, x -> x * 2)` | Needs `limit()` |
| Infinite, independent values | `Stream.generate(Math::random)` | Needs `limit()` |
| Bounded iterate | `Stream.iterate(1, x -> x < 100, x -> x * 2)` | Java 9 |
| Number range | `IntStream.range(0, 5)` / `rangeClosed(1, 5)` | End excluded / included |
| Characters | `"abc".chars()` | Returns an **`IntStream`** |
| File lines | `Files.lines(path)` | Must be closed: use try-with-resources |
| Two streams | `Stream.concat(a, b)` | |
| Builder | `Stream.<String>builder().add("a").build()` | When elements arrive one by one |

```java
System.out.println(Stream.iterate(1, x -> x * 2).limit(8).collect(Collectors.toList()));
System.out.println(Stream.iterate(1, x -> x < 100, x -> x * 3).collect(Collectors.toList()));
System.out.println(Stream.generate(() -> "bed").limit(3).collect(Collectors.toList()));
System.out.println(IntStream.range(0, 5).boxed().collect(Collectors.toList()));
System.out.println(IntStream.rangeClosed(1, 5).sum());
System.out.println("abc".chars().mapToObj(c -> (char) c).collect(Collectors.toList()));
System.out.println(Stream.concat(Stream.of(1, 2), Stream.of(3)).count());
System.out.println(new TreeMap<>(Map.of("b", 2, "a", 1)).entrySet().stream().map(Object::toString).collect(Collectors.joining(",")));
```
**Output**:
```
[1, 2, 4, 8, 16, 32, 64, 128]
[1, 3, 9, 27, 81]
[bed, bed, bed]
[0, 1, 2, 3, 4]
15
[a, b, c]
3
a=1,b=2
```

```java
// Files.lines() holds an open file handle — always close it
try (Stream<String> lines = Files.lines(Path.of("app.log"))) {
    long errors = lines.filter(l -> l.contains("ERROR")).count();
}
```

> [!CAUTION]
> **`Stream.of(intArray)` is not a stream of ints.** With `int[]`, `Stream.of(arr)` gives a `Stream<int[]>` with **one** element, the array. Use `Arrays.stream(arr)` or `IntStream.of(arr)`.

```java
int[] nums = {1, 2, 3};
System.out.println(Stream.of(nums).count() + " vs " + Arrays.stream(nums).count());
```
**Output**:
```
1 vs 3
```

### 5.4 Pipeline Anatomy & Lazy Evaluation

```
 employees.stream()   .filter(...)   .map(...)   .sorted()   .collect(toList())
 └──── SOURCE ─────┘  └──────── INTERMEDIATE ───────────┘   └─── TERMINAL ────┘
                       return a Stream, LAZY,                 returns a result,
                       0..n of them                           triggers everything,
                                                              exactly 1
```

**Nothing happens until the terminal operation runs.** Intermediate operations only record what to do.

```java
Stream<String> s = Stream.of("a", "b")
    .filter(x -> { System.out.println("filter " + x); return true; });
System.out.println("pipeline built");
System.out.println("count of matches: " + s.collect(Collectors.toList()).size());
```
**Output**:
```
pipeline built
filter a
filter b
count of matches: 2
```

**Elements travel one at a time** (vertically), not stage by stage:

```java
Optional<String> first = employees.stream()
    .filter(e -> { System.out.println("filter " + e.name()); return e.dept().equals("HR"); })
    .map(e -> { System.out.println("map    " + e.name()); return e.name().toUpperCase(); })
    .findFirst();
System.out.println(first.get());
```
**Output**:
```
filter Asha
filter Bilal
filter Chitra
map    Chitra
CHITRA
```

Only three of the eight employees were examined. `findFirst()` **short-circuits**: as soon as it has an answer, the source stops producing.

```
              filter        map        findFirst
Asha    ───►   ✗
Bilal   ───►   ✗
Chitra  ───►   ✓   ───►   CHITRA ───►  got it, STOP
Deepak ... Hari   never touched
```

This is **loop fusion**: the pipeline makes a single pass over the data no matter how many `filter` and `map` steps you write.

**A stream can be used only once**:

```java
Stream<String> st = Stream.of("a", "b");
st.forEach(System.out::println);
st.forEach(System.out::println);
```
**Output**:
```
a
b
Exception: java.lang.IllegalStateException: stream has already been operated upon or closed
```

If you need the pipeline twice, store a `Supplier<Stream<T>>` and call `get()` each time, or simply call `list.stream()` again. It is cheap.

---

## 6. Intermediate Operations

Each returns a new stream and is lazy.

| Operation | Signature idea | Stateful? | Short-circuits? |
|---|---|---|---|
| `filter` | `Predicate<T>` | No | No |
| `map` | `Function<T,R>` | No | No |
| `flatMap` | `Function<T, Stream<R>>` | No | No |
| `mapToInt/Long/Double` | `ToIntFunction<T>` … | No | No |
| `peek` | `Consumer<T>` | No | No |
| `distinct` | uses `equals`/`hashCode` | **Yes** | No |
| `sorted` | natural or `Comparator` | **Yes** (needs all elements) | No |
| `limit(n)` | first n | **Yes** | **Yes** |
| `skip(n)` | drop first n | **Yes** | No |
| `takeWhile` / `dropWhile` (Java 9) | `Predicate<T>` | **Yes** | `takeWhile` yes |

**Stateless** operations handle each element independently. **Stateful** ones must remember something about earlier elements, which costs memory and makes parallel execution harder.

### 6.1 filter

Keeps elements for which the predicate is `true`.

```java
System.out.println(employees.stream()
    .filter(e -> e.city().equals("Pune"))
    .filter(e -> e.age() > 35)
    .map(Employee::name)
    .collect(Collectors.toList()));
```
**Output**:
```
[Chitra, Gita]
```

Two `filter` calls and one `filter` with `&&` do the same work. Use whichever reads better.

### 6.2 map

Transforms each element: **one in, one out**.

```java
System.out.println(employees.stream()
    .map(Employee::dept)
    .map(String::length)
    .collect(Collectors.toList()));
```
**Output**:
```
[2, 2, 2, 7, 2, 2, 7, 5]
```

### 6.3 flatMap

Each element becomes a **stream**, and all those streams are joined into one: **one in, 0..n out**.

```
map:      [[a,b],[c]]  ──►  [[a,b],[c]].map(size)   = [2, 1]
flatMap:  [[a,b],[c]]  ──►   [a, b, c]                (one level of nesting removed)
```

```java
record Patient(String name, List<String> allergies) {}
List<Patient> patients = List.of(
    new Patient("Amit", List.of("Dust", "Penicillin")),
    new Patient("Bina", List.of()),
    new Patient("Carl", List.of("Penicillin", "Latex")));

System.out.println(patients.stream().map(Patient::allergies).collect(Collectors.toList()));
System.out.println(patients.stream().flatMap(p -> p.allergies().stream()).collect(Collectors.toList()));
System.out.println(patients.stream().flatMap(p -> p.allergies().stream()).distinct().sorted().collect(Collectors.toList()));

// Words from lines
System.out.println(Stream.of("fever and cough", "cough").flatMap(l -> Arrays.stream(l.split(" "))).distinct().collect(Collectors.toList()));
```
**Output**:
```
[[Dust, Penicillin], [], [Penicillin, Latex]]
[Dust, Penicillin, Penicillin, Latex]
[Dust, Latex, Penicillin]
[fever, and, cough]
```

Notice that Bina, with an empty list, simply disappears after `flatMap`.

| | `map` | `flatMap` |
|---|---|---|
| Function returns | A value `R` | A `Stream<R>` |
| Elements out per element in | Exactly 1 | 0, 1 or many |
| Result type | `Stream<R>` | `Stream<R>` (flattened) |
| Typical use | `Patient → name` | `Patient → all their allergies` |

> [!TIP]
> **From Your Project**: In Healthcare, one patient has many admissions and one admission has many assessments. "All assessments for a ward" is two `flatMap` calls: `patients.stream().flatMap(p -> p.getAdmissions().stream()).flatMap(a -> a.getAssessments().stream())`. Mention that with JPA each `getAdmissions()` may trigger a query (the N+1 problem), so for large sets the join belongs in SQL.

### 6.4 distinct

Removes duplicates using `equals()` and `hashCode()`, keeping the **first** occurrence.

```java
System.out.println(Stream.of(3, 1, 3, 2, 1).distinct().collect(Collectors.toList()));

class Tag { String v; Tag(String v) { this.v = v; } }        // no equals/hashCode
System.out.println(Stream.of(new Tag("x"), new Tag("x")).distinct().count());
```
**Output**:
```
[3, 1, 2]
2
```

There is no `distinctBy(field)` in the JDK. Use `toMap` with a merge function, or this stateful predicate:

```java
<T> Predicate<T> distinctBy(Function<? super T, ?> key) {
    Set<Object> seen = ConcurrentHashMap.newKeySet();
    return t -> seen.add(key.apply(t));                       // add() returns false for a repeat
}
System.out.println(employees.stream().filter(distinctBy(Employee::dept)).map(Employee::name).collect(Collectors.toList()));
```
**Output**:
```
[Asha, Chitra, Deepak, Hari]
```

### 6.5 sorted

```java
Comparator<Employee> bySalaryDescThenName =
    Comparator.comparingDouble(Employee::salary).reversed().thenComparing(Employee::name);

employees.stream()
    .sorted(bySalaryDescThenName)
    .limit(4)
    .forEach(e -> System.out.println(e.name() + " " + e.salary()));
```
**Output**:
```
Asha 90000.0
Esha 90000.0
Deepak 82000.0
Bilal 75000.0
```

- `sorted()` with no argument needs `Comparable` elements, otherwise it throws `ClassCastException` **when the terminal operation runs**.
- For ordered streams the sort is **stable**: equal elements keep their order.
- It is a **barrier**: it must receive every element before it can emit the first one.

> [!CAUTION]
> **`reversed()` breaks type inference on lambdas.** `Comparator.comparing(e -> e.name()).reversed()` does not compile, because `e` is inferred as `Object`. Use a method reference (`Employee::name`) or a typed parameter (`(Employee e) -> e.name()`).

### 6.6 limit and skip

```java
int page = 2, size = 3;                                // pages counted from 1
System.out.println(employees.stream()
    .sorted(Comparator.comparing(Employee::name))
    .skip((long) (page - 1) * size)
    .limit(size)
    .map(Employee::name)
    .collect(Collectors.toList()));
```
**Output**:
```
[Deepak, Esha, Farhan]
```

This is in-memory paging. For database data, page in the query (`Pageable`, `OFFSET … FETCH`) instead of loading every row and skipping most of them.

### 6.7 peek

Runs an action on each element and passes it on unchanged. It exists for **debugging**.

```java
int total = Stream.of(1, 2, 3, 4)
    .peek(n -> System.out.print("in:" + n + " "))
    .filter(n -> n % 2 == 0)
    .peek(n -> System.out.print("kept:" + n + " "))
    .mapToInt(n -> n)
    .sum();
System.out.println("-> " + total);
```
**Output**:
```
in:1 in:2 kept:2 in:3 in:4 kept:4 -> 6
```

> [!CAUTION]
> **Never put business logic in `peek()`.** Since Java 9, `count()` may skip the pipeline when it can work out the size directly from the source, and then `peek()` never runs:

```java
long n = List.of(1, 2, 3).stream().peek(x -> System.out.println("peek " + x)).count();
System.out.println("count = " + n);
```
**Output**:
```
count = 3
```

### 6.8 takeWhile and dropWhile (Java 9)

```java
List<Integer> readings = List.of(98, 99, 101, 98, 97);
System.out.println("filter    " + readings.stream().filter(t -> t < 100).collect(Collectors.toList()));
System.out.println("takeWhile " + readings.stream().takeWhile(t -> t < 100).collect(Collectors.toList()));
System.out.println("dropWhile " + readings.stream().dropWhile(t -> t < 100).collect(Collectors.toList()));
```
**Output**:
```
filter    [98, 99, 98, 97]
takeWhile [98, 99]
dropWhile [101, 98, 97]
```

`filter` looks at every element. `takeWhile` **stops** at the first failure. On sorted data that makes it much cheaper.

---

## 7. Terminal Operations

A terminal operation starts the pipeline and produces a result or a side effect. After it, the stream is consumed.

| Operation | Returns | Short-circuits? |
|---|---|---|
| `forEach`, `forEachOrdered` | `void` | No |
| `collect` | Whatever the collector builds | No |
| `toArray` | `Object[]` or typed array | No |
| `toList()` (Java 16) | Unmodifiable `List` | No |
| `reduce` | `T` or `Optional<T>` | No |
| `count` | `long` | No |
| `min`, `max` | `Optional<T>` | No |
| `findFirst`, `findAny` | `Optional<T>` | **Yes** |
| `anyMatch`, `allMatch`, `noneMatch` | `boolean` | **Yes** |

### 7.1 forEach vs forEachOrdered

On a sequential stream both behave the same. On a **parallel** stream, `forEach` makes no promise about order, while `forEachOrdered` keeps it (and gives up some of the parallel benefit).

```java
IntStream.rangeClosed(1, 6).parallel().forEachOrdered(i -> System.out.print(i + " "));
System.out.println();
```
**Output**:
```
1 2 3 4 5 6 
```

| | `collection.forEach()` | `stream.forEach()` |
|---|---|---|
| Declared in | `Iterable` | `Stream` |
| Order | The collection's order | Not guaranteed when parallel |
| Creates a stream | No | Yes |
| Use for | Simply doing something per element | The last step of a pipeline |

### 7.2 reduce

Combines all elements into one value by repeatedly applying a function.

```
reduce(0, Integer::sum)  on [5, 8, 2]

identity 0 ──(+5)──► 5 ──(+8)──► 13 ──(+2)──► 15
```

| Form | Returns | When |
|---|---|---|
| `reduce(accumulator)` | `Optional<T>` | No sensible default; the stream may be empty |
| `reduce(identity, accumulator)` | `T` | You have an identity value |
| `reduce(identity, accumulator, combiner)` | `U` | Result type differs from the element type |

```java
System.out.println(Stream.of(5, 8, 2).reduce(Integer::max));
System.out.println(Stream.<Integer>empty().reduce(Integer::max));
System.out.println(Stream.of(1, 2, 3, 4).reduce(1, (a, b) -> a * b));

// Three-argument form: Employee -> int
System.out.println(employees.stream().reduce(0, (sum, e) -> sum + e.age(), Integer::sum));
```
**Output**:
```
Optional[8]
Optional.empty
24
268
```

> [!IMPORTANT]
> **Two rules for `reduce`.** The identity must not change any value (`0` for sum, `1` for product, `""` for concatenation), and the function must be **associative**: `(a op b) op c == a op (b op c)`. Subtraction is not associative, so `reduce(0, (a, b) -> a - b)` gives a different answer on a parallel stream.

**`reduce` vs `collect`**: `reduce` makes a **new** value at every step, which is right for numbers. `collect` **mutates one container**, which is right for lists, maps and strings. Building a string with `reduce("", String::concat)` copies the whole text each time, O(n²); `Collectors.joining()` does not.

### 7.3 Finding and Matching

```java
System.out.println(employees.stream().anyMatch(e -> e.age() < 25));
System.out.println(employees.stream().allMatch(e -> e.salary() > 50000));
System.out.println(employees.stream().noneMatch(e -> e.dept().equals("Legal")));

System.out.println("empty anyMatch:  " + Stream.<Integer>empty().anyMatch(x -> x > 0));
System.out.println("empty allMatch:  " + Stream.<Integer>empty().allMatch(x -> x > 0));
System.out.println("empty noneMatch: " + Stream.<Integer>empty().noneMatch(x -> x > 0));
```
**Output**:
```
true
false
true
empty anyMatch:  false
empty allMatch:  true
empty noneMatch: true
```

> [!CAUTION]
> **`allMatch` on an empty stream is `true`.** "All approvers have approved" is true when there are no approvers. If that matters, check `!list.isEmpty()` as well. This has caused real authorization bugs.

| | `findFirst()` | `findAny()` |
|---|---|---|
| Returns | The first element in encounter order | Any element |
| Sequential stream | First | Usually the first too, but not promised |
| Parallel stream | Must coordinate between threads | Faster |
| Null element selected | `NullPointerException` | `NullPointerException` |

### 7.4 min, max, count

```java
System.out.println(employees.stream().max(Comparator.comparingDouble(Employee::salary)).map(Employee::name).orElse("-"));
System.out.println(employees.stream().min(Comparator.comparingInt(Employee::age)).map(Employee::name).orElse("-"));
System.out.println(employees.stream().filter(e -> e.dept().equals("IT")).count());
```
**Output**:
```
Asha
Hari
3
```

Asha and Esha both earn 90000, and `max` returned **Asha**. In the current JDK both `max` and `min` keep the **first** of the equal elements, but the documentation does not promise it. If ties matter, add a tie-breaker with `thenComparing`, or collect all the winners (Problem 6 in §12).

`max` and `min` return an `Optional` because the stream might be empty; `count` returns a plain `long`, because zero is a perfectly good answer.

### 7.5 toArray and the Three Ways to Get a List

```java
Object[] objects = Stream.of("a", "b").toArray();
String[] strings = Stream.of("a", "b").toArray(String[]::new);
System.out.println(objects.getClass().getSimpleName() + " " + strings.getClass().getSimpleName());

List<Integer> l1 = Stream.of(1, 2).collect(Collectors.toList());
List<Integer> l3 = Stream.of(1, 2).toList();
l1.add(3);
System.out.println(l1);
l3.add(3);
```
**Output**:
```
Object[] String[]
[1, 2, 3]
Exception: java.lang.UnsupportedOperationException
```

| | Since | Modifiable? | Allows `null` elements? |
|---|---|---|---|
| `collect(Collectors.toList())` | 8 | In practice an `ArrayList`, but not guaranteed | ✅ |
| `collect(Collectors.toUnmodifiableList())` | 10 | ❌ | ❌ throws NPE |
| `stream.toList()` | 16 | ❌ | ✅ |

> [!CAUTION]
> **Replacing `collect(Collectors.toList())` with `.toList()` is not always safe.** IDEs suggest it, but any later `add()` or `sort()` on that list now throws `UnsupportedOperationException`. If you need a mutable list, say so: `Collectors.toCollection(ArrayList::new)`.

---

## 8. Collectors in Detail

`collect()` takes a `Collector`: a recipe that says how to create a container, how to add an element, how to merge two containers and how to finish.

```
Collector<T, A, R>
   │     │  │  └── R: final result            (String)
   │     │  └───── A: mutable accumulator     (StringBuilder)
   │     └──────── T: input elements          (String)
   │
   ├─ supplier()     () -> new StringBuilder()
   ├─ accumulator()  (sb, s) -> sb.append(s)
   ├─ combiner()     (sb1, sb2) -> sb1.append(sb2)     used by parallel streams
   └─ finisher()     sb -> sb.toString()
```

### 8.1 The Complete List

| Collector | Result |
|---|---|
| `toList()`, `toSet()` | A `List`, a `Set` |
| `toUnmodifiableList()`, `toUnmodifiableSet()` (Java 10) | Unmodifiable versions |
| `toCollection(TreeSet::new)` | The collection type you choose |
| `toMap(k, v)`, `toMap(k, v, merge)`, `toMap(k, v, merge, factory)` | A `Map` |
| `joining()`, `joining(sep)`, `joining(sep, prefix, suffix)` | A `String` |
| `counting()` | `Long` |
| `summingInt/Long/Double` | A sum |
| `averagingInt/Long/Double` | `Double` |
| `summarizingInt/Long/Double` | count, sum, min, average and max together |
| `minBy`, `maxBy` | `Optional<T>` |
| `groupingBy(f)` and its 2- and 3-argument forms | `Map<K, …>` |
| `partitioningBy(p)`, `partitioningBy(p, downstream)` | `Map<Boolean, …>` |
| `mapping`, `reducing`, `collectingAndThen` | Adapters for other collectors |
| `filtering`, `flatMapping` (Java 9), `teeing` (Java 12) | More adapters |

### 8.2 toList, toSet, toCollection, joining

```java
TreeSet<String> depts = employees.stream().map(Employee::dept).collect(Collectors.toCollection(TreeSet::new));
System.out.println(depts);
System.out.println(employees.stream().map(Employee::name).limit(3).collect(Collectors.joining(", ", "[", "]")));
System.out.println(Stream.<String>empty().collect(Collectors.joining(",", "{", "}")));
```
**Output**:
```
[Finance, HR, IT, Sales]
[Asha, Bilal, Chitra]
{}
```

`joining` works only on `CharSequence` elements, so map to `String` first. The prefix and suffix appear even when the stream is empty.

> [!CAUTION]
> **`System.out.println(stream.collect(Collectors.toCollection(TreeSet::new)))` does not compile.** `TreeSet::new` could mean several constructors, so the compiler cannot use it while choosing a `println` overload. It settles on `println(char[])` and then fails with a confusing "incompatible bounds" error. The same happens with `groupingBy(f, TreeMap::new, …)`. Assign the result to a variable first, as above. Remember this one: it bites people in live coding rounds.

### 8.3 toMap — and Its Three Traps

```java
Map<Integer, String> byId = employees.stream()
    .collect(Collectors.toMap(Employee::id, Employee::name));
System.out.println(byId.get(4));
```
**Output**:
```
Deepak
```

**Trap 1 — duplicate keys throw:**

```java
employees.stream().collect(Collectors.toMap(Employee::dept, Employee::name));
```
**Output**:
```
Exception: java.lang.IllegalStateException: Duplicate key IT (attempted merging values Asha and Bilal)
```

Supply a **merge function** to decide what happens:

```java
System.out.println(new TreeMap<>(employees.stream()
    .collect(Collectors.toMap(Employee::dept, Employee::name, (a, b) -> a + "|" + b))));

// Highest-paid employee per department; LinkedHashMap keeps encounter order
Map<String, Employee> top = employees.stream()
    .collect(Collectors.toMap(Employee::dept, Function.identity(),
        BinaryOperator.maxBy(Comparator.comparingDouble(Employee::salary)),
        LinkedHashMap::new));
top.forEach((d, e) -> System.out.println(d + " -> " + e.name()));
```
**Output**:
```
{Finance=Deepak|Gita, HR=Chitra|Farhan, IT=Asha|Bilal|Esha, Sales=Hari}
IT -> Asha
HR -> Farhan
Finance -> Deepak
Sales -> Hari
```

**Trap 2 — a `null` value throws `NullPointerException`**, even though `HashMap` allows null values, because `toMap` explicitly rejects null values:

```java
Map<String, String> phones = new HashMap<>();
phones.put("Asha", null);
phones.entrySet().stream().collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));
```
**Output**:
```
Exception: java.lang.NullPointerException
```

**Trap 3 — the order is lost.** The default result is a `HashMap`. If you sorted the stream first, pass `LinkedHashMap::new` as the fourth argument.

### 8.4 groupingBy — The One They Always Ask

**One argument**: group into lists.

```java
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::dept));
new TreeMap<>(byDept).forEach((d, list) ->
    System.out.println(d + ": " + list.stream().map(Employee::name).collect(Collectors.toList())));
```
**Output**:
```
Finance: [Deepak, Gita]
HR: [Chitra, Farhan]
IT: [Asha, Bilal, Esha]
Sales: [Hari]
```

**Two arguments**: add a **downstream collector** that processes each group.

```java
System.out.println(new TreeMap<>(employees.stream().collect(
    Collectors.groupingBy(Employee::dept, Collectors.counting()))));
System.out.println(new TreeMap<>(employees.stream().collect(
    Collectors.groupingBy(Employee::dept, Collectors.averagingDouble(Employee::salary)))));
System.out.println(new TreeMap<>(employees.stream().collect(
    Collectors.groupingBy(Employee::dept, Collectors.mapping(Employee::name, Collectors.joining("/"))))));
```
**Output**:
```
{Finance=2, HR=2, IT=3, Sales=1}
{Finance=70000.0, HR=56000.0, IT=85000.0, Sales=45000.0}
{Finance=Deepak/Gita, HR=Chitra/Farhan, IT=Asha/Bilal/Esha, Sales=Hari}
```

**Three arguments**: also choose the map type.

```java
Map<String, Set<String>> citiesByDept = employees.stream().collect(
    Collectors.groupingBy(Employee::dept, TreeMap::new,
        Collectors.mapping(Employee::city, Collectors.toCollection(TreeSet::new))));
System.out.println(citiesByDept);
```
**Output**:
```
{Finance=[Mumbai, Pune], HR=[Bengaluru, Pune], IT=[Bengaluru, Mumbai, Pune], Sales=[Mumbai]}
```

**Multi-level grouping**: the downstream collector is another `groupingBy`.

```java
Map<String, Map<String, List<String>>> nested = employees.stream().collect(
    Collectors.groupingBy(Employee::city, TreeMap::new,
        Collectors.groupingBy(Employee::dept, TreeMap::new,
            Collectors.mapping(Employee::name, Collectors.toList()))));
nested.forEach((city, depts) -> System.out.println(city + " " + depts));
```
**Output**:
```
Bengaluru {HR=[Farhan], IT=[Bilal]}
Mumbai {Finance=[Deepak], IT=[Esha], Sales=[Hari]}
Pune {Finance=[Gita], HR=[Chitra], IT=[Asha]}
```

```
groupingBy(classifier, mapFactory, downstream)
              │             │           │
      which group?   which Map type?   what to do with each group?
      default: —     default: HashMap  default: toList()
```

It is the same thing as SQL:

| SQL | Stream |
|---|---|
| `GROUP BY dept` | `groupingBy(Employee::dept)` |
| `COUNT(*)` | `counting()` downstream |
| `AVG(salary)` | `averagingDouble(Employee::salary)` downstream |
| `WHERE salary > 50000` | `.filter(...)` **before** `collect` |
| `HAVING COUNT(*) > 1` | Filter the resulting map's `entrySet()` |

> [!CAUTION]
> **`groupingBy` rejects a null key**: "element cannot be mapped to a null key" (`NullPointerException`). If a department can be null, use `groupingBy(e -> e.getDept() == null ? "UNASSIGNED" : e.getDept())`.

### 8.5 partitioningBy

Splits into exactly two groups with a predicate. **Both keys are always present**, even when a group is empty. That is the difference from `groupingBy` with a boolean function.

```java
Map<Boolean, List<String>> split = employees.stream().collect(
    Collectors.partitioningBy(e -> e.salary() >= 70000,
        Collectors.mapping(Employee::name, Collectors.toList())));
System.out.println(split);

System.out.println(Stream.of(1, 3).collect(Collectors.partitioningBy(n -> n % 2 == 0)));
System.out.println(Stream.of(1, 3).collect(Collectors.groupingBy(n -> n % 2 == 0)));
```
**Output**:
```
{false=[Chitra, Farhan, Gita, Hari], true=[Asha, Bilal, Deepak, Esha]}
{false=[1, 3], true=[]}
{false=[1, 3]}
```

### 8.6 Summaries

```java
DoubleSummaryStatistics st = employees.stream()
    .collect(Collectors.summarizingDouble(Employee::salary));
System.out.println(st.getCount() + " " + st.getSum() + " " + st.getMin() + " " + st.getAverage() + " " + st.getMax());
```
**Output**:
```
8 552000.0 45000.0 69000.0 90000.0
```

One pass over the data gives all five numbers. Calling `min`, `max` and `average` separately would need three streams.

### 8.7 collectingAndThen, reducing, filtering, flatMapping, teeing

```java
// collectingAndThen: post-process the result
List<String> fixed = employees.stream().map(Employee::name)
    .collect(Collectors.collectingAndThen(Collectors.toList(), Collections::unmodifiableList));
System.out.println(fixed.size());

// Unwrap the Optional from maxBy inside a grouping
Map<String, String> topEarner = employees.stream().collect(Collectors.groupingBy(Employee::dept, TreeMap::new,
    Collectors.collectingAndThen(
        Collectors.maxBy(Comparator.comparingDouble(Employee::salary)),
        o -> o.get().name())));
System.out.println(topEarner);

// reducing: a general reduction as a downstream collector
Map<String, Integer> ageByCity = employees.stream().collect(Collectors.groupingBy(Employee::city, TreeMap::new,
    Collectors.reducing(0, Employee::age, Integer::sum)));
System.out.println(ageByCity);

// filtering (Java 9): keeps groups that end up empty
Map<String, Long> highPaid = employees.stream().collect(Collectors.groupingBy(Employee::dept, TreeMap::new,
    Collectors.filtering(e -> e.salary() > 80000, Collectors.counting())));
System.out.println(highPaid);

// teeing (Java 12): two collectors, one pass
String sumAndCount = Stream.of(4, 8, 15).collect(
    Collectors.teeing(Collectors.summingInt(n -> n), Collectors.counting(), (sum, cnt) -> sum + "/" + cnt));
System.out.println(sumAndCount);
```
**Output**:
```
8
{Finance=Deepak, HR=Farhan, IT=Asha, Sales=Hari}
{Bengaluru=55, Mumbai=97, Pune=116}
{Finance=1, HR=0, IT=2, Sales=0}
27/3
```

`o.get()` is safe inside `groupingBy`, because a group exists only if at least one element landed in it.

**`filter` before vs `filtering` inside**: with `.filter(e -> e.salary() > 80000)` first, HR and Sales would be missing from the map entirely. With `Collectors.filtering` they appear with `0`. For a report that must list every department, that difference matters.

### 8.8 Writing a Custom Collector

```java
Collector<String, StringJoiner, String> csv = Collector.of(
    () -> new StringJoiner(";"),     // supplier
    StringJoiner::add,               // accumulator
    StringJoiner::merge,             // combiner
    StringJoiner::toString);         // finisher
System.out.println(Stream.of("P001", "Amit", "ICU").collect(csv));
```
**Output**:
```
P001;Amit;ICU
```

You will rarely need one, but being able to name the four parts is a good answer to "how does `collect` work?"

> [!TIP]
> **From Your Project**: The "patients grouped by department" view from the Patient E-Chart is `groupingBy(Patient::getDepartment)`. A dashboard tile such as "admitted count per ward" is `groupingBy(Patient::getWard, counting())`. In your Supply Chain project the same aggregation belonged in a stored procedure, because it ran over millions of rows. The rule to say aloud: **aggregate in the database when the data is large, in streams when it is already in memory.**

---

## 9. Primitive Streams

`IntStream`, `LongStream` and `DoubleStream` avoid boxing and add numeric operations.

| Conversion | Method |
|---|---|
| `Stream<T>` → `IntStream` | `mapToInt(ToIntFunction)` |
| `IntStream` → `Stream<Integer>` | `boxed()` |
| `IntStream` → `Stream<R>` | `mapToObj(IntFunction)` |
| `IntStream` → `DoubleStream` | `asDoubleStream()` / `mapToDouble` |

```java
System.out.println(employees.stream().mapToInt(Employee::age).sum());
System.out.println(employees.stream().mapToInt(Employee::age).average());
System.out.println(employees.stream().mapToDouble(Employee::salary).max().getAsDouble());
System.out.println(IntStream.empty().sum() + " " + IntStream.empty().average());
System.out.println(IntStream.rangeClosed(1, 5).mapToObj(i -> "Bed-" + i).collect(Collectors.joining(" ")));
System.out.println(IntStream.of(3, 1, 2).summaryStatistics());
```
**Output**:
```
268
OptionalDouble[33.5]
90000.0
0 OptionalDouble.empty
Bed-1 Bed-2 Bed-3 Bed-4 Bed-5
IntSummaryStatistics{count=3, sum=6, min=1, average=2.000000, max=3}
```

Two return-type details interviewers like:
- `sum()` returns a plain `int`: the sum of nothing is `0`.
- `average()`, `max()` and `min()` return `OptionalDouble` / `OptionalInt`: the average of nothing does not exist.

> [!CAUTION]
> **`IntStream.sum()` overflows silently**, exactly like `int` arithmetic. For large totals use `mapToLong(...).sum()`.

```java
System.out.println(IntStream.of(Integer.MAX_VALUE, 1).sum());
System.out.println(IntStream.of(Integer.MAX_VALUE, 1).asLongStream().sum());
```
**Output**:
```
-2147483648
2147483648
```

**Iterating with an index**: streams have no index, so stream over the indexes instead:

```java
List<String> beds = List.of("A1", "A2", "B1");
IntStream.range(0, beds.size())
    .filter(i -> i % 2 == 0)
    .forEach(i -> System.out.println(i + ":" + beds.get(i)));
```
**Output**:
```
0:A1
2:B1
```

---

## 10. Pipeline Internals

### 10.1 Spliterator and Sinks

A stream source is a **`Spliterator`** ("splittable iterator"). It can hand out elements one by one (`tryAdvance`) and split itself in two for parallel work (`trySplit`). Each intermediate operation adds a stage. When the terminal operation starts, the stages are wrapped into a chain of **sinks**, and each element is pushed through the chain.

```
Spliterator ──push──► [filter sink] ──► [map sink] ──► [collect sink]
   (source)                                                 │
      ▲                                                     │
      └───────── "cancellationRequested?" ◄─────────────────┘
                 (how findFirst / limit stop the source)
```

### 10.2 Stateful Operations Are Barriers

```java
Stream.of(3, 1, 2)
    .peek(n -> System.out.print("a" + n + " "))
    .sorted()
    .peek(n -> System.out.print("b" + n + " "))
    .forEach(n -> System.out.print("c" + n + " "));
System.out.println();
```
**Output**:
```
a3 a1 a2 b1 c1 b2 c2 b3 c3 
```

All the `a` lines come first: `sorted()` had to receive everything. After it, elements flow one at a time again (`b1 c1 b2 c2 …`).

### 10.3 Order of Operations Matters

```java
AtomicInteger calls = new AtomicInteger();
employees.stream().map(e -> { calls.incrementAndGet(); return e.name(); }).filter(n -> n.startsWith("A")).count();
int mapFirst = calls.getAndSet(0);
employees.stream().filter(e -> e.name().startsWith("A")).map(e -> { calls.incrementAndGet(); return e.name(); }).collect(Collectors.toList());
System.out.println("map first: " + mapFirst + " calls, filter first: " + calls.get() + " call");
```
**Output**:
```
map first: 8 calls, filter first: 1 call
```

**Guidelines**:
1. `filter` as early as possible, so fewer elements reach the expensive steps.
2. `limit` **after** `sorted` gives "top N"; `limit` **before** `sorted` sorts only the first N. They mean different things.
3. `distinct` before `sorted` means fewer elements to sort.

```java
System.out.println(Stream.of(5, 1, 4, 2).sorted().limit(2).collect(Collectors.toList()));
System.out.println(Stream.of(5, 1, 4, 2).limit(2).sorted().collect(Collectors.toList()));
```
**Output**:
```
[1, 2]
[1, 5]
```

### 10.4 Infinite Streams and Short-Circuiting

```java
System.out.println(Stream.iterate(1, n -> n + 1).filter(n -> n % 7 == 0).limit(3).collect(Collectors.toList()));
```
**Output**:
```
[7, 14, 21]
```

This ends because `limit(3)` cancels the source after three matches. Swap to `.limit(3).filter(...)` and you get an empty list (1, 2, 3 contain no multiple of 7). Remove `limit` and it never ends.

> [!CAUTION]
> **`Stream.iterate(...).distinct().limit(n)` can hang.** `Stream.iterate(0, x -> (x + 1) % 3).distinct().limit(5)` waits forever for a fourth distinct value that never comes. Similarly, `sorted()` on an infinite stream never finishes and eventually runs out of memory.

### 10.5 Do Not Modify the Source

```java
List<Integer> data = new ArrayList<>(List.of(1, 2, 3));
data.stream().forEach(n -> { if (n == 2) data.remove(n); });
```
**Output**:
```
Exception: java.lang.NullPointerException: Cannot invoke "java.lang.Integer.intValue()" because "<parameter1>" is null
```

Removing an element shifted the array while the stream was still walking it, so it read past the end. Depending on the position you get this `NullPointerException` or a `ConcurrentModificationException`.

Pipelines must be **non-interfering**: do not change the source while the stream runs. Use `data.removeIf(n -> n == 2)`.

Because streams are lazy, changes made **before** the terminal operation are visible:

```java
List<String> list = new ArrayList<>(List.of("a", "b"));
Stream<String> later = list.stream();
list.add("c");
System.out.println(later.count());
```
**Output**:
```
3
```

---

## 11. Parallel Streams

```java
long evens = IntStream.rangeClosed(1, 1_000_000).parallel().filter(n -> n % 2 == 0).count();
System.out.println(evens);
```
**Output**:
```
500000
```

`list.parallelStream()` and `stream.parallel()` do the same thing: set a flag on the whole pipeline. The **last** call of `parallel()` / `sequential()` wins; you cannot make half of a pipeline parallel.

### 11.1 How It Works

```
                    [1 .. 8]                      common ForkJoinPool
                   /        \                     size ≈ cores - 1, plus the
            [1 .. 4]        [5 .. 8]              calling thread
            /     \          /     \
        [1,2]   [3,4]    [5,6]   [7,8]            1. split (trySplit)
          │       │        │       │              2. process each part
          3       7       11      15
           \     /         \      /               3. combine
             10               26
                \            /
                     36
```

All parallel streams in the JVM share **one** pool, `ForkJoinPool.commonPool()` (Day 7).

### 11.2 When to Use It

| Factor | Good for parallel | Bad for parallel |
|---|---|---|
| Amount of data | Large (tens of thousands or more) | Small: overhead dominates |
| Work per element | CPU-heavy | Trivial, or **blocking I/O** |
| Source | `ArrayList`, arrays, `IntStream.range` (split cheaply) | `LinkedList`, `Stream.iterate`, `Files.lines` |
| Operations | Stateless: `filter`, `map` | `sorted`, `distinct`, `limit` on ordered streams |
| Reduction | Associative, cheap to merge | `groupingBy` (merging maps is slow) |
| Environment | Batch job, idle cores | Web server already running 200 request threads |

A rule of thumb from the JDK team: **N × Q**, number of elements times cost per element, should be large (around 10,000 simple operations or more) before parallel can pay off.

### 11.3 The Thread-Safety Trap

```java
// ❌ Race condition: ArrayList is not thread-safe
List<Integer> unsafe = new ArrayList<>();
IntStream.range(0, 10_000).parallel().forEach(unsafe::add);
// Result: a size below 10000, null elements, or ArrayIndexOutOfBoundsException. Different every run.

// ✅ Let collect() handle it: each thread fills its own list, then they are merged
List<Integer> safe = IntStream.range(0, 10_000).parallel().boxed().collect(Collectors.toList());
System.out.println(safe.size() + " " + safe.get(9_999));
```

> [!IMPORTANT]
> **`collect(toList())` on a parallel stream is safe and keeps the order**, although `ArrayList` is not thread-safe, because each thread works on its own container and the combiner joins them in encounter order. The unsafe thing is **your own shared variable** inside `forEach`.

### 11.4 Wrong Results Without Any Exception

```java
// ❌ 10 is not a neutral identity for addition
int wrong = IntStream.rangeClosed(1, 4).reduce(10, Integer::sum);
// sequential: 10 + 1 + 2 + 3 + 4 = 20
// parallel:   10 is added once PER CHUNK. With 4 chunks: 11 + 12 + 13 + 14 = 50

// ✅ Neutral identity; add the starting value outside
System.out.println(wrong + " " + (10 + IntStream.rangeClosed(1, 4).parallel().sum()));
```
**Output**:
```
20 20
```

No exception, no warning: the parallel version simply returns a different number depending on how many cores the machine has.

> [!TIP]
> **From Your Project**: In Healthcare, the dashboard loaded patient info, history and labs in parallel with `CompletableFuture`, not with `parallelStream()`. Be ready to say why: those are **blocking I/O** calls. A parallel stream would run them on the shared common pool, which has only about one thread per core, and slow down everything else in the JVM. `CompletableFuture` accepts its own executor.

| | `parallelStream()` | `CompletableFuture` + own pool | `ExecutorService` |
|---|---|---|---|
| Best for | CPU work on a large collection | Combining a few independent I/O calls | General background tasks |
| Thread pool | Common pool (shared) | Yours | Yours |
| Error handling | Exception stops the pipeline | `exceptionally`, `handle` | `Future.get()` |
| Timeouts | ❌ None | ✅ `orTimeout` (Java 9) | ✅ `get(timeout)` |

---

## 12. Stream Coding Problems — Solved

These are the problems interviewers actually set. Cover the solution, write your own, then compare.

**Problem 1 — Sum of the even numbers**

```java
System.out.println(Stream.of(1, 2, 3, 4, 5, 6).filter(n -> n % 2 == 0).mapToInt(Integer::intValue).sum());
```
**Output**:
```
12
```

**Problem 2 — Find the duplicates in a list**

```java
List<Integer> nums = List.of(4, 7, 4, 9, 7, 1);

Set<Integer> seen = new HashSet<>();                          // short, but stateful: sequential only
System.out.println(nums.stream().filter(n -> !seen.add(n)).collect(Collectors.toSet()));

System.out.println(nums.stream()                              // pure version, works in parallel too
    .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()))
    .entrySet().stream().filter(e -> e.getValue() > 1).map(Map.Entry::getKey).collect(Collectors.toList()));
```
**Output**:
```
[4, 7]
[4, 7]
```

**Problem 3 — Count each character in a string**

```java
Map<Character, Long> freq = "success".chars().mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()));
System.out.println(freq);
```
**Output**:
```
{s=3, u=1, c=2, e=1}
```

`LinkedHashMap::new` keeps the order in which characters first appear, which Problem 4 needs.

**Problem 4 — First non-repeated character**

```java
System.out.println("success".chars().mapToObj(c -> (char) c)
    .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()))
    .entrySet().stream().filter(e -> e.getValue() == 1).map(Map.Entry::getKey).findFirst().orElse(null));
```
**Output**:
```
u
```

**Problem 5 — Nth highest salary**

```java
int nth = 2;
System.out.println(employees.stream()
    .map(Employee::salary).distinct()
    .sorted(Comparator.reverseOrder())
    .skip(nth - 1).findFirst());
```
**Output**:
```
Optional[82000.0]
```

`distinct()` is the important word. Two people earn 90000, so without it the "2nd highest" would also be 90000. Ask the interviewer whether ties count; that question alone earns credit.

**Problem 6 — Everyone who earns the highest salary (ties included)**

```java
System.out.println(employees.stream()
    .collect(Collectors.groupingBy(Employee::salary, TreeMap::new,
        Collectors.mapping(Employee::name, Collectors.toList())))
    .lastEntry());
```
**Output**:
```
90000.0=[Asha, Esha]
```

**Problem 7 — Highest-paid employee in each department**

```java
employees.stream().collect(Collectors.groupingBy(Employee::dept, TreeMap::new,
        Collectors.maxBy(Comparator.comparingDouble(Employee::salary))))
    .forEach((d, e) -> System.out.println(d + ": " + e.get().name()));
```
**Output**:
```
Finance: Deepak
HR: Farhan
IT: Asha
Sales: Hari
```

**Problem 8 — Department with the most employees**

```java
System.out.println(employees.stream()
    .collect(Collectors.groupingBy(Employee::dept, Collectors.counting()))
    .entrySet().stream().max(Map.Entry.comparingByValue()).get());
```
**Output**:
```
IT=3
```

**Problem 9 — Sort a map by value, descending**

```java
Map<String, Integer> beds = Map.of("ICU", 12, "OPD", 40, "ER", 8);
Map<String, Integer> sorted = beds.entrySet().stream()
    .sorted(Map.Entry.<String, Integer>comparingByValue().reversed())
    .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue, (a, b) -> a, LinkedHashMap::new));
System.out.println(sorted);
```
**Output**:
```
{OPD=40, ICU=12, ER=8}
```

The explicit `<String, Integer>` is required: calling `reversed()` stops the compiler from inferring the types.

**Problem 10 — Partition by salary and average each side**

```java
System.out.println(employees.stream().collect(Collectors.partitioningBy(
    e -> e.salary() > 60000, Collectors.averagingInt(Employee::age))));
```
**Output**:
```
{false=36.666666666666664, true=31.6}
```

**Problem 11 — Flatten, clean and count words**

```java
String text = "Fever, cough. Fever and COUGH and fever";
Map<String, Long> words = Arrays.stream(text.toLowerCase().split("\\W+"))
    .collect(Collectors.groupingBy(w -> w, TreeMap::new, Collectors.counting()));
System.out.println(words);
```
**Output**:
```
{and=2, cough=2, fever=3}
```

**Problem 12 — Is the string a palindrome?**

```java
String w = "level";
System.out.println(IntStream.range(0, w.length() / 2).allMatch(i -> w.charAt(i) == w.charAt(w.length() - 1 - i)));
```
**Output**:
```
true
```

**Problem 13 — Prime numbers up to 30**

```java
System.out.println(IntStream.rangeClosed(2, 30)
    .filter(n -> IntStream.rangeClosed(2, (int) Math.sqrt(n)).noneMatch(d -> n % d == 0))
    .boxed().collect(Collectors.toList()));
```
**Output**:
```
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
```

**Problem 14 — First ten Fibonacci numbers**

```java
System.out.println(Stream.iterate(new int[]{0, 1}, f -> new int[]{f[1], f[0] + f[1]})
    .limit(10).map(f -> f[0]).collect(Collectors.toList()));
```
**Output**:
```
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

**Problem 15 — Common elements of two lists**

```java
List<String> wardA = List.of("Amit", "Bina", "Carl"), wardB = List.of("Carl", "Amit", "Dev");
Set<String> lookup = new HashSet<>(wardB);                    // O(1) contains
System.out.println(wardA.stream().filter(lookup::contains).collect(Collectors.toList()));
```
**Output**:
```
[Amit, Carl]
```

Writing `filter(wardB::contains)` on the list works, but it is O(n × m). Converting to a `HashSet` first makes it O(n + m). Say this before the interviewer asks.

**Problem 16 — Refactor: anonymous class → lambda → method reference**

```java
List<Employee> copy = new ArrayList<>(employees);
copy.sort(new Comparator<Employee>() {
    @Override public int compare(Employee a, Employee b) { return Integer.compare(a.age(), b.age()); }
});
copy.sort((a, b) -> Integer.compare(a.age(), b.age()));
copy.sort(Comparator.comparingInt(Employee::age));
System.out.println(copy.get(0).name() + " is the youngest, " + copy.get(copy.size() - 1).name() + " the oldest");
```
**Output**:
```
Hari is the youngest, Gita the oldest
```

### 12.1 Refactoring Workshop — Three Real Methods

**Workshop 1 — Nested loops with a map of lists**

```java
// BEFORE: a mutable map, one easy-to-forget null check
Map<String, List<String>> namesByCity = new TreeMap<>();
for (Employee e : employees) {
    if (e.age() >= 30) {
        List<String> names = namesByCity.get(e.city());
        if (names == null) {
            names = new ArrayList<>();
            namesByCity.put(e.city(), names);
        }
        names.add(e.name());
    }
}
System.out.println(namesByCity);

// AFTER
Map<String, List<String>> refactored = employees.stream()
    .filter(e -> e.age() >= 30)
    .collect(Collectors.groupingBy(Employee::city, TreeMap::new,
        Collectors.mapping(Employee::name, Collectors.toList())));
System.out.println(refactored.equals(namesByCity));
```
**Output**:
```
{Mumbai=[Deepak, Esha], Pune=[Asha, Chitra, Gita]}
true
```

**Workshop 2 — Early return inside a loop**

```java
// BEFORE
String findFirstSenior(List<Employee> list) {
    for (Employee e : list) {
        if (e.age() > 40) return e.name();
    }
    return "none";
}

// AFTER: findFirst + map + orElse is the exact equivalent
String findFirstSeniorStream(List<Employee> list) {
    return list.stream().filter(e -> e.age() > 40).findFirst().map(Employee::name).orElse("none");
}
System.out.println(findFirstSenior(employees) + " " + findFirstSeniorStream(employees));
System.out.println(findFirstSeniorStream(List.of()));
```
**Output**:
```
Chitra Chitra
none
```

**Workshop 3 — Several totals in one loop**

```java
// BEFORE: one loop, three mutable variables
int count = 0; double sum = 0, max = 0;
for (Employee e : employees) {
    if (e.dept().equals("IT")) { count++; sum += e.salary(); max = Math.max(max, e.salary()); }
}
System.out.println(count + " " + sum + " " + max);

// AFTER: still ONE pass, no mutable variables
DoubleSummaryStatistics it = employees.stream()
    .filter(e -> e.dept().equals("IT"))
    .mapToDouble(Employee::salary)
    .summaryStatistics();
System.out.println(it.getCount() + " " + it.getSum() + " " + it.getMax());
```
**Output**:
```
3 255000.0 90000.0
3 255000.0 90000.0
```

**When to stop refactoring**: if the stream version needs a mutable array, an index and a nested block lambda, the loop was better. Interviewers respect "I would leave this one as a loop" when you can say why.

### 12.2 Debugging a Stream

| Problem | What to do |
|---|---|
| "Where do my elements disappear?" | Add `peek` before and after each `filter` |
| "The breakpoint never hits" | Check that there is a terminal operation |
| "The stack trace says `lambda$main$3`" | Extract the lambda into a named method |
| "It works on my machine, not with real data" | Look for `parallel()` with shared state, or `toMap` duplicates |
| "Which element caused the NPE?" | Move the mapping into a method and log the element there |

```java
List<String> result = employees.stream()
    .peek(e -> System.out.println("source : " + e.name()))
    .filter(e -> e.dept().equals("Finance"))
    .peek(e -> System.out.println("finance: " + e.name()))
    .filter(e -> e.salary() > 60000)
    .peek(e -> System.out.println("salary : " + e.name()))
    .map(Employee::name)
    .collect(Collectors.toList());
System.out.println(result);
```
**Output**:
```
source : Asha
source : Bilal
source : Chitra
source : Deepak
finance: Deepak
salary : Deepak
source : Esha
source : Farhan
source : Gita
finance: Gita
source : Hari
[Deepak]
```

Read it vertically: Deepak passes all three points, Gita stops at the salary filter, and everyone else stops at the first one. IntelliJ shows the same thing graphically: stop at a breakpoint on the pipeline and choose **Trace Current Stream Chain**.

---

## 13. Common Mistakes & Anti-Patterns

### Mistake 1: Reusing a Stream

```java
// ❌ BAD — the second call throws IllegalStateException
Stream<Employee> it = employees.stream().filter(e -> e.dept().equals("IT"));
long count = it.count();
List<Employee> list = it.collect(Collectors.toList());

// ✅ CORRECT — keep the collection (or a Supplier) and open a new stream each time
Supplier<Stream<Employee>> it = () -> employees.stream().filter(e -> e.dept().equals("IT"));
long count = it.get().count();
List<Employee> list = it.get().collect(Collectors.toList());
```

### Mistake 2: Forgetting the Terminal Operation

```java
// ❌ BAD — compiles, runs, and does absolutely nothing
employees.stream().map(e -> auditService.log(e));

// ✅ CORRECT — a terminal operation starts the pipeline
employees.forEach(auditService::log);
```
There is no error and no warning. If "my lambda is never called", look for a missing terminal operation first.

### Mistake 3: `toMap` Without a Merge Function

```java
// ❌ BAD — works in testing, throws "Duplicate key" in production
Map<String, Patient> byName = patients.stream()
    .collect(Collectors.toMap(Patient::getName, Function.identity()));

// ✅ CORRECT — use a unique key, or decide what a duplicate means
Map<String, Patient> byName = patients.stream()
    .collect(Collectors.toMap(Patient::getName, Function.identity(), (first, second) -> first));
```
If duplicates should never happen, leaving the merge function out is fine: failing loudly is then the right behaviour. Decide on purpose.

### Mistake 4: Collecting With `forEach` and an External List

```java
// ❌ BAD — side effects; breaks as soon as someone adds parallel()
List<String> names = new ArrayList<>();
employees.stream().filter(e -> e.age() > 30).forEach(e -> names.add(e.name()));

// ✅ CORRECT
List<String> names = employees.stream().filter(e -> e.age() > 30)
    .map(Employee::name).collect(Collectors.toList());
```

### Mistake 5: Boxing in Numeric Pipelines

```java
// ❌ BAD — creates an Integer for every element and every partial sum
int total = employees.stream().map(Employee::age).reduce(0, Integer::sum);

// ✅ CORRECT — a primitive stream, no boxing
int total = employees.stream().mapToInt(Employee::age).sum();
```

### Mistake 6: Using Streams for Everything

```java
// ❌ BAD — hard to read, hard to debug
IntStream.range(0, orders.size()).forEach(i -> {
    if (orders.get(i).isUrgent()) { process(orders.get(i)); orders.get(i).setPosition(i); }
});

// ✅ CORRECT — an index, side effects and a condition: that is a loop
for (int i = 0; i < orders.size(); i++) {
    Order o = orders.get(i);
    if (o.isUrgent()) { process(o); o.setPosition(i); }
}
```
Streams suit *transform and collect*. Loops suit side effects, early exits and index work.

### Mistake 7: Filtering in Java What the Database Should Filter

```java
// ❌ BAD — loads 500,000 rows to keep 40
List<Patient> icu = patientRepository.findAll().stream()
    .filter(p -> p.getWard().equals("ICU")).collect(Collectors.toList());

// ✅ CORRECT — let the index do the work
List<Patient> icu = patientRepository.findByWard("ICU");
```

### Mistake 8: Blocking Calls in `parallelStream()`

```java
// ❌ BAD — occupies the JVM-wide common pool with waiting threads
List<Lab> labs = ids.parallelStream().map(labClient::fetch).collect(Collectors.toList());

// ✅ CORRECT — your own pool, sized for I/O
List<CompletableFuture<Lab>> futures = ids.stream()
    .map(id -> CompletableFuture.supplyAsync(() -> labClient.fetch(id), ioPool))
    .collect(Collectors.toList());                       // collect first, so all calls start
List<Lab> labs = futures.stream().map(CompletableFuture::join).collect(Collectors.toList());
```
Joining in the *same* pipeline (`.map(supplyAsync).map(join)`) would run the calls one after another, because elements flow vertically (§5.4).

### Mistake 9: `limit` in the Wrong Place

```java
// ❌ BAD — takes the first three people, then sorts them
employees.stream().limit(3).sorted(Comparator.comparingDouble(Employee::salary).reversed());

// ✅ CORRECT — sorts everyone, then takes the top three
employees.stream().sorted(Comparator.comparingDouble(Employee::salary).reversed()).limit(3);
```

### Mistake 10: Unreadable Lambda Blocks

```java
// ❌ BAD — fifteen lines of logic inside map()
patients.stream().map(p -> {
    PatientDto dto = new PatientDto();
    dto.setName(p.getName());
    // ... 12 more lines
    return dto;
}).collect(Collectors.toList());

// ✅ CORRECT — name it, test it, reference it
patients.stream().map(patientMapper::toDto).collect(Collectors.toList());
```
More than about three lines in a lambda means it wants to be a method. A stack trace showing `patientMapper.toDto` is also far more useful than `lambda$getAll$7`.

---

## 14. Interview Questions & Answers

### Category A: Lambda Expressions (12 Questions)

---

**Q1 🟢: What is a lambda expression?**

**Answer**: An anonymous function: parameters, an arrow and a body, with no name. It lets you pass behaviour as a value: store it in a variable, hand it to a method, or return it. It can be used only where a **functional interface** is expected. Example: `(a, b) -> a + b`.

---

**Q2 🟢: What are the main features of Java 8?**

**Answer**: Lambda expressions, functional interfaces (`java.util.function`), method references, the Stream API, `Optional`, the `java.time` Date/Time API, `default` and `static` methods in interfaces, `CompletableFuture`, and Metaspace replacing PermGen. Pick two and connect them: "default methods were needed so that `Collection` could gain `stream()` without breaking existing implementations."

---

**Q3 🟢: What is the syntax of a lambda? When can you drop the parentheses, braces and `return`?**

**Answer**: `(parameters) -> body`.
- **Parentheses**: optional only for exactly one parameter with no declared type (`x -> x + 1`)
- **Braces and `return`**: optional when the body is a single expression
- With braces, `return` is required if a value is expected

---

**Q4 🟡: What is the difference between a lambda and an anonymous inner class?**

**Answer**:

| | Anonymous class | Lambda |
|---|---|---|
| `this` | The anonymous object | The enclosing object |
| Can implement | Any class or interface | Functional interfaces only |
| State (fields) | Yes | No |
| Compiled to | A separate `Outer$1.class` | `invokedynamic` + a private method |
| Can shadow local variables | Yes | No |

The most important difference is the meaning of `this`.

---

**Q5 🟡: What does "effectively final" mean, and why is it required?**

**Answer**: A local variable that is never reassigned after its first assignment, even without the `final` keyword. A lambda gets a **copy** of the local variable, because the variable lives on the method's stack frame and the lambda may outlive it or run on another thread. If reassignment were allowed, the copy and the original could differ. Instance and static fields have no such rule, because they live on the heap.

---

**Q6 🟡: Can a lambda modify a variable from the enclosing method?**

**Answer**: Not a local variable: reassigning it is a compile error. It can change the **state of an object** the variable refers to (`list.add(x)`), and it can change instance or static fields. All of those are side effects and unsafe in parallel streams. Prefer returning a result with `reduce` or `collect`.

---

**Q7 🔴: How is a lambda implemented internally?**

**Answer**: The compiler moves the body into a private synthetic method (`lambda$main$0`) and emits an `invokedynamic` instruction. On the first execution, `LambdaMetafactory` generates a class implementing the functional interface at runtime and links the call site to it. Compared with an anonymous class there is no extra `.class` file, and a lambda that captures nothing can be reused instead of creating a new object each time.

---

**Q8 🟡: Does a lambda have a type?**

**Answer**: Not by itself. It takes the **target type** from its context: an assignment, a method parameter, a return statement or a cast. That is why `var f = x -> x + 1;` and `Object o = () -> 1;` do not compile, and why the same text can be a `Callable` in one place and a `Supplier` in another.

---

**Q9 🟡: How do you handle checked exceptions inside a lambda?**

**Answer**: The built-in interfaces do not declare any, so you must (1) catch inside and rethrow as an unchecked exception with the cause, ideally in a named method; (2) write your own functional interface that declares `throws Exception` plus a small wrapper; or (3) use a loop when the error handling is complex. Never catch and return `null`.

---

**Q10 🟡: Can a lambda be recursive?**

**Answer**: Not through a local variable, because the variable is not definitely assigned inside its own initializer. It works through a field:
```java
static Function<Integer, Integer> fact;
static { fact = n -> n <= 1 ? 1 : n * fact.apply(n - 1); }
```
In practice, write a normal method.

---

**Q11 🟡: What is the difference between a lambda expression and a closure?**

**Answer**: A closure is a function together with the variables it captured from its surroundings. A lambda that uses an outer variable behaves like a closure, but Java captures **values**, not variables, so the captured local cannot change. Languages such as JavaScript capture the variable itself.

---

**Q12 🟡: In your project, where did you use Java 8 features?**

**Answer**: "In the Healthcare project, for the Patient E-Chart I replaced nested loops with streams: filter by admission date and status, sort by severity, then `groupingBy` department. I used `Comparator.comparing().thenComparing()` for multi-field sorting, method references in our DTO mapping, and `CompletableFuture` to load dashboard sections in parallel." Then stop, and let them choose what to ask next.

### Category B: Functional Interfaces & Method References (12 Questions)

---

**Q13 🟢: What is a functional interface?**

**Answer**: An interface with exactly one abstract method. It can also have any number of `default`, `static` and `private` methods. Public methods of `Object` that it redeclares, such as `equals`, do not count. Examples: `Runnable`, `Callable`, `Comparator`, `Predicate`, `Function`.

---

**Q14 🟢: Is the `@FunctionalInterface` annotation mandatory?**

**Answer**: No. It makes the compiler reject the interface if it does not have exactly one abstract method. Its value is protection: without it, someone can add a second abstract method and break every lambda that uses the interface.

---

**Q15 🟢: Name the four main functional interfaces and their methods.**

**Answer**: `Predicate<T>` with `boolean test(T)`, `Function<T,R>` with `R apply(T)`, `Consumer<T>` with `void accept(T)`, and `Supplier<T>` with `T get()`. In streams, `filter` takes a Predicate, `map` a Function, `forEach` a Consumer, and `generate` a Supplier.

---

**Q16 🟡: What is the difference between `Function` and `UnaryOperator`?**

**Answer**: `UnaryOperator<T>` extends `Function<T, T>`: input and output are the same type. `List.replaceAll()` takes a `UnaryOperator`, because replacing an element must not change its type. In the same way `BinaryOperator<T>` extends `BiFunction<T, T, T>`.

---

**Q17 🟡: `Comparator` declares both `compare()` and `equals()`. How is it a functional interface?**

**Answer**: `equals(Object)` overrides a public method of `Object`. Every class inherits an implementation of it, so the Java specification does not count it as an abstract method. Only `compare` counts.

---

**Q18 🟡: What is the difference between `andThen()` and `compose()`?**

**Answer**: `f.andThen(g)` runs `f` first, then `g`. `f.compose(g)` runs `g` first, then `f`. With `f = x*2` and `g = x+10` on 5, `andThen` gives 20 and `compose` gives 30.

---

**Q19 🟡: Why do `IntPredicate`, `ToIntFunction` and similar interfaces exist?**

**Answer**: Generics work only with objects, so `Predicate<Integer>` boxes every `int`. The primitive versions avoid creating wrapper objects, which matters in large numeric pipelines. That is what makes `mapToInt(...).sum()` cheaper than `map(...).reduce(0, Integer::sum)`.

---

**Q20 🟡: Can a functional interface extend another interface?**

**Answer**: Yes, as long as the total number of abstract methods stays at one. If it inherits one abstract method and adds none, it is functional. If it adds another, it is not, and `@FunctionalInterface` would fail to compile.

---

**Q21 🟢: What is a method reference? What are its types?**

**Answer**: Shorthand for a lambda that only calls an existing method. Four types:
1. Static: `Integer::parseInt`
2. Instance method of a particular object: `System.out::println`
3. Instance method of an arbitrary object of a type: `String::toLowerCase`
4. Constructor: `ArrayList::new`

---

**Q22 🔴: What is the difference between `System.out::println` and `String::toLowerCase`?**

**Answer**: Both call instance methods. In `System.out::println` the object is fixed (**bound**) and the stream element becomes the **argument**. In `String::toLowerCase` no object is given (**unbound**), so the element becomes the **object** the method is called on. A second difference: a bound reference evaluates its object immediately, so a null object throws an NPE when the reference is created.

---

**Q23 🟡: Lambda or method reference: which is better?**

**Answer**: They perform the same for practical purposes. Use a method reference when the lambda does nothing but pass its arguments to one method, and a lambda when there is extra logic, an extra argument, or the reference would be long or ambiguous (`Integer::toString`). Readability decides.

---

**Q24 🟡: `Runnable`, `Callable` and `Supplier`: what is the difference?**

**Answer**: `Runnable.run()` takes nothing and returns nothing. `Callable.call()` returns a value **and may throw a checked exception**; it is meant for executors. `Supplier.get()` returns a value but declares no checked exception; it is a general-purpose factory.

### Category C: Streams (16 Questions)

---

**Q25 🟢: What is the Stream API? How is a stream different from a collection?**

**Answer**: An API for processing sequences of elements declaratively. A collection **stores** data and can be traversed many times. A stream **processes** data: it stores nothing, is lazy, can be infinite, does not change its source, and can be consumed only **once**.

---

**Q26 🟢: What is the difference between intermediate and terminal operations?**

**Answer**: Intermediate operations (`filter`, `map`, `sorted`) return a stream and are lazy: nothing runs. A terminal operation (`collect`, `forEach`, `count`) produces a result or side effect, starts the whole pipeline and consumes the stream. A pipeline has any number of intermediate operations and exactly one terminal operation.

---

**Q27 🟢: What is the difference between `map()` and `flatMap()`?**

**Answer**: `map` turns each element into exactly one other element. `flatMap` turns each element into a **stream** and joins all of them into a single stream, removing one level of nesting. Use `flatMap` for "list of lists" problems: patients to all allergies, sentences to all words.

---

**Q28 🟡: What does it mean that streams are lazy? Why is that useful?**

**Answer**: Intermediate operations are only recorded; work starts with the terminal operation, and only as much as needed is done. Benefits: one pass for many operations, early stop with `findFirst` or `limit`, and support for infinite streams.

---

**Q29 🟡: Can you reuse a stream?**

**Answer**: No. After a terminal operation, or even after linking another intermediate operation to it, using the same stream object again throws `IllegalStateException: stream has already been operated upon or closed`. Create a new stream from the source, or keep a `Supplier<Stream<T>>`.

---

**Q30 🟡: What is short-circuiting? Which operations do it?**

**Answer**: Finishing without examining every element. Intermediate: `limit`, `takeWhile`. Terminal: `findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch`. They are what makes infinite streams usable.

---

**Q31 🟡: What is the difference between `findFirst()` and `findAny()`?**

**Answer**: `findFirst` returns the first element in encounter order. `findAny` may return any element, which lets a parallel stream return as soon as any thread finds a match. On a sequential stream both normally give the first, but only `findFirst` promises it. Both return `Optional`.

---

**Q32 🟡: What is the difference between `reduce()` and `collect()`?**

**Answer**: `reduce` combines immutable values into a new value at each step: sums, products, maximums. `collect` performs a **mutable** reduction into a container: lists, maps, strings. Building a list or string with `reduce` copies it at every step.

---

**Q33 🟡: What is `peek()` for?**

**Answer**: Debugging: it shows elements as they pass a point in the pipeline. Do not use it for business logic. It runs only for elements that actually flow through, and since Java 9 `count()` may skip the pipeline entirely.

---

**Q34 🟡: What is the difference between `Collection.forEach()` and `Stream.forEach()`?**

**Answer**: `Collection.forEach` (from `Iterable`) iterates directly in the collection's order without creating a stream. `Stream.forEach` is a terminal operation with no order guarantee on parallel streams; use `forEachOrdered` for that. If you only want to loop, call `list.forEach()`.

---

**Q35 🟡: Which stream operations are stateful, and why does it matter?**

**Answer**: `sorted`, `distinct`, `limit`, `skip`, `takeWhile` and `dropWhile`. They need information about other elements. `sorted` must buffer the entire input before emitting anything. In parallel streams they need coordination between threads, which can cancel the benefit.

---

**Q36 🟡: Why do we need `IntStream` when there is `Stream<Integer>`?**

**Answer**: To avoid boxing and to get numeric operations: `sum()`, `average()`, `max()`, `range()`, `summaryStatistics()`. Convert with `mapToInt()` and back with `boxed()` or `mapToObj()`.

---

**Q37 🟡: How do you convert a `List<Employee>` to a `Map<Integer, Employee>`?**

**Answer**: `list.stream().collect(Collectors.toMap(Employee::id, Function.identity()))`. Then mention the trap unprompted: duplicate keys throw `IllegalStateException` unless you pass a merge function, and the result has no defined order unless you pass `LinkedHashMap::new`.

---

**Q38 🔴: Is a stream faster than a loop?**

**Answer**: Usually not. For small collections a loop is often a little faster, because a stream creates pipeline objects. For large or non-trivial work the difference is negligible. Choose streams for clarity, `IntStream` to avoid boxing, and `parallel()` only after measuring with a tool like JMH.

---

**Q39 🟡: What happens if you modify the collection while streaming over it?**

**Answer**: The behaviour is undefined. With `ArrayList` you typically get a `ConcurrentModificationException`, or a `NullPointerException` when an element is removed. Streams require a **non-interfering** pipeline. Use `removeIf`, or collect a new list.

---

**Q40 🟡: `Collectors.toList()` vs `Stream.toList()`?**

**Answer**: `Stream.toList()` (Java 16) returns an **unmodifiable** list. `Collectors.toList()` makes no promise about the type, but in practice returns a modifiable `ArrayList`. Swapping one for the other can cause `UnsupportedOperationException` later. If you need a mutable list, use `Collectors.toCollection(ArrayList::new)`.

### Category D: Collectors & Parallel Streams (12 Questions)

---

**Q41 🟢: What does `groupingBy()` do? Write an example.**

**Answer**: It groups elements by a key into a `Map`. `groupingBy(Employee::dept)` gives `Map<String, List<Employee>>`. A second argument processes each group: `groupingBy(Employee::dept, Collectors.counting())` gives `Map<String, Long>`. It is the stream version of SQL `GROUP BY`.

---

**Q42 🟡: What is the difference between `groupingBy()` and `partitioningBy()`?**

**Answer**: `partitioningBy` takes a `Predicate` and always returns a map with **both** keys, `true` and `false`, even if one side is empty. `groupingBy` takes any classifier function, can make many groups, and contains only keys that actually occurred.

---

**Q43 🟡: What is a downstream collector?**

**Answer**: A collector applied to the elements of each group. In `groupingBy(Employee::dept, averagingDouble(Employee::salary))`, `averagingDouble` is the downstream collector. They can be nested: `groupingBy(city, groupingBy(dept, counting()))`.

---

**Q44 🟡: What happens with duplicate keys in `Collectors.toMap()`?**

**Answer**: The two-argument form throws `IllegalStateException: Duplicate key …`. The three-argument form takes a merge function: `(a, b) -> a` keeps the first, `(a, b) -> b` the last. A null **value** also causes a `NullPointerException`.

---

**Q45 🟡: How do you get several statistics in one pass?**

**Answer**: `summarizingInt/Long/Double`, or `summaryStatistics()` on a primitive stream. It returns count, sum, min, average and max together. For two different collectors in one pass, use `Collectors.teeing` (Java 12).

---

**Q46 🔴: What are the parts of a `Collector`?**

**Answer**: **Supplier** creates the container, **accumulator** adds an element, **combiner** merges two containers (parallel streams), and **finisher** converts the container into the result. `Collector.of(...)` builds one from those four functions.

---

**Q47 🟡: What is a parallel stream? Which thread pool does it use?**

**Answer**: A stream that splits its source and processes the parts on several threads, then combines the results. It uses the shared `ForkJoinPool.commonPool()`, whose default size is the number of cores minus one, plus the calling thread.

---

**Q48 🔴: When should you NOT use parallel streams?**

**Answer**: Small data; blocking I/O; sources that split badly (`LinkedList`, `iterate`); stateful or order-dependent operations; lambdas that change shared state; and inside a web request, where all requests would compete for the same common pool. Measure before and after.

---

**Q49 🔴: Is `collect(Collectors.toList())` thread-safe on a parallel stream?**

**Answer**: Yes. Each thread fills its own container and the combiner merges them, preserving encounter order. What is unsafe is `forEach(list::add)` on a shared `ArrayList`.

---

**Q50 🟡: Write a query to find the second highest salary.**

**Answer**:
```java
employees.stream().map(Employee::salary)
    .distinct().sorted(Comparator.reverseOrder())
    .skip(1).findFirst();              // Optional: there may be no second salary
```
Explain `distinct()` (ties) and why the result is `Optional`.

---

**Q51 🟡: How do you sort by multiple fields?**

**Answer**: `Comparator.comparing(Employee::dept).thenComparing(Employee::salary, Comparator.reverseOrder())`. Note that `.reversed()` at the end would reverse the **whole** comparator, including the department.

---

**Q52 🟡: How do you remove duplicates based on one field?**

**Answer**: `distinct()` uses `equals`, so it does not help directly. Collect to a map keyed by the field: `toMap(Employee::dept, identity(), (a, b) -> a, LinkedHashMap::new).values()`, or filter with a `Set` that remembers keys already seen.

### Category E: Predict the Output (10 Questions)

---

**Q53 🟡: Predict the output — laziness:**
```java
List<Integer> list = List.of(1, 2, 3);
Stream<Integer> s = list.stream().filter(n -> { System.out.print("f" + n + " "); return n > 1; });
System.out.print("start ");
System.out.println(s.findFirst().get());
```
**Answer**:
```
start f1 f2 2
```

Nothing runs while the pipeline is built, so "start" is first. `findFirst()` stops at the first match, so 3 is never tested.

---

**Q54 🔴: Predict the output — `sorted()` as a barrier:**
```java
Stream.of("c", "a", "b")
    .filter(x -> { System.out.print("F" + x + " "); return true; })
    .sorted()
    .map(x -> { System.out.print("M" + x + " "); return x; })
    .limit(1)
    .forEach(x -> System.out.print("[" + x + "]"));
System.out.println();
```
**Answer**:
```
Fc Fa Fb Ma [a]
```

`sorted()` needs every element, so all three filters run first. After the sort, the pipeline is lazy again, and `limit(1)` stops it after one `map`.

---

**Q55 🟡: Predict the output — using a stream twice:**
```java
Stream<String> s = Stream.of("x", "y");
System.out.println(s.count());
System.out.println(s.count());
```
**Answer**:
```
2
Exception: java.lang.IllegalStateException: stream has already been operated upon or closed
```

The first `count()` consumes the stream.

---

**Q56 🟡: Predict the output — `reduce` with an identity:**
```java
System.out.println(Stream.of(1, 2, 3).reduce(10, (a, b) -> a + b));
System.out.println(Stream.<Integer>empty().reduce(10, (a, b) -> a + b));
System.out.println(Stream.of(1, 2, 3).reduce((a, b) -> a - b).get());
```
**Answer**:
```
16
10
-4
```

The identity is returned for an empty stream. The last line computes `(1 - 2) - 3`.

---

**Q57 🟡: Predict the output — composition order:**
```java
Function<Integer, Integer> f = x -> x + 1;
Function<Integer, Integer> g = x -> x * 3;
System.out.println(f.andThen(g).apply(2) + " " + f.compose(g).apply(2));
```
**Answer**:
```
9 7
```

`andThen`: (2 + 1) × 3. `compose`: (2 × 3) + 1.

---

**Q58 🔴: Predict the output — changing the source before the terminal operation:**
```java
List<String> list = new ArrayList<>(List.of("a", "b"));
Stream<String> s = list.stream().map(String::toUpperCase);
list.add("c");
System.out.println(s.collect(Collectors.toList()));
```
**Answer**:
```
[A, B, C]
```

The source is read only when the terminal operation starts, so "c" is included. This is called late binding.

---

**Q59 🟡: Predict the output — `map` and nested lists:**
```java
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(), List.of(3));
System.out.println(nested.stream().map(List::size).collect(Collectors.toList()));
System.out.println(nested.stream().flatMap(List::stream).map(n -> n * n).collect(Collectors.toList()));
System.out.println(nested.stream().filter(l -> !l.isEmpty()).count());
```
**Answer**:
```
[2, 0, 1]
[1, 4, 9]
2
```

`map` keeps one result per inner list, including the empty one. `flatMap` joins the contents, so the empty list contributes nothing.

---

**Q60 🟡: Predict the output — matching on an empty stream:**
```java
List<Integer> none = List.of();
System.out.println(none.stream().allMatch(n -> n > 100) + " " + none.stream().anyMatch(n -> n > 100)
    + " " + none.stream().noneMatch(n -> n > 100));
System.out.println(none.stream().mapToInt(n -> n).sum() + " " + none.stream().mapToInt(n -> n).max());
```
**Answer**:
```
true false true
0 OptionalInt.empty
```

`allMatch` is true when there is nothing to contradict it. `sum()` of nothing is 0, while `max()` of nothing does not exist.

---

**Q61 🔴: Predict the output — grouping and key order:**
```java
Map<Boolean, Long> m = Stream.of(5, 7, 9).collect(
    Collectors.partitioningBy(n -> n > 100, Collectors.counting()));
System.out.println(m);
Map<Integer, List<String>> byLen = Stream.of("kiwi", "fig", "plum", "nut")
    .collect(Collectors.groupingBy(String::length));
System.out.println(byLen);
```
**Answer**:
```
{false=3, true=0}
{3=[fig, nut], 4=[kiwi, plum]}
```

`partitioningBy` always has both keys, so `true=0` appears. `groupingBy` keeps the elements of each group in encounter order.

---

**Q62 🔴: Predict the output — `iterate` with `limit` and `skip`:**
```java
System.out.println(Stream.iterate(1, n -> n * 2)
    .skip(2).limit(3).mapToInt(Integer::intValue).sum());
System.out.println(Stream.iterate(1, n -> n + 1)
    .limit(5).skip(3).collect(Collectors.toList()));
```
**Answer**:
```
28
[4, 5]
```

First: skip 1 and 2, take 4, 8 and 16. Second: take 1 to 5, then skip three.

---

> [!TIP]
> **Day 8 Completion Checklist** ✅
> - [ ] Can turn an anonymous class into a lambda and then a method reference
> - [ ] Know every lambda syntax form and when `return` is required
> - [ ] Can explain "effectively final" using the stack-frame copy
> - [ ] Know what `this` means in a lambda vs an anonymous class
> - [ ] Can say how lambdas compile (`invokedynamic`, `LambdaMetafactory`)
> - [ ] Know `test`, `apply`, `accept`, `get` and where streams use each
> - [ ] Can explain why `Comparator` is a functional interface
> - [ ] Know `andThen` vs `compose`
> - [ ] Know all four method-reference types, and bound vs unbound
> - [ ] Can explain laziness and vertical processing with an example
> - [ ] Know `map` vs `flatMap` with a real use case
> - [ ] Know stateful vs stateless and short-circuiting operations
> - [ ] Know `reduce` vs `collect`
> - [ ] Can write `groupingBy` with one, two and three arguments
> - [ ] Know the three `toMap` traps
> - [ ] Know `partitioningBy` always returns both keys
> - [ ] Can say when NOT to use a parallel stream, and which pool it uses
> - [ ] Can solve all 16 stream problems without looking
> - [ ] Can predict the output for every question in Category E

---

**Tomorrow (Day 9)**: Java 8 Part 2 — `Optional` (and how not to use it), the `java.time` Date/Time API, `default` and `static` interface methods with the diamond problem, and the Java 8 additions to `Collection`, `Comparator` and `Map` 🚀
