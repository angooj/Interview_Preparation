# 📘 Day 0 (Bonus) — The Online Assessment

**Duration**: ~8 hours, best divided into two or three parts
**Goal**: Pass the first round: multiple-choice questions on Java, SQL and logic under time pressure, plus one or two coding tasks that are checked by a machine.

---

## 📑 Table of Contents

1. [What an Online Assessment Is](#1-what-an-online-assessment-is)
   - 1.1 The Parts · 1.2 What Is Different From an Interview · 1.3 The Rules
2. [Time and Strategy](#2-time-and-strategy)
   - 2.1 Three Rounds Through the Test · 2.2 Should You Guess? · 2.3 How to Read a Code Question · 2.4 The Day of the Test
3. [Set A: Core Java and OOP](#3-set-a-core-java-and-oop) (20 questions)
4. [Set B: Collections, Exceptions, Threads](#4-set-b-collections-exceptions-threads) (20)
5. [Set C: Java 8 and Spring](#5-set-c-java-8-and-spring) (20)
6. [Set D: SQL](#6-set-d-sql) (15)
7. [Set E: Predict the Output](#7-set-e-predict-the-output) (15)
8. [Aptitude](#8-aptitude) (56)
   - 8.1 Formulas for the Quantitative Part · 8.2 Set Q · 8.3 Methods for Logic · 8.4 Set L · 8.5 Rules for the Verbal Part · 8.6 Set W
9. [Coding Tasks](#9-coding-tasks) (10 tasks with hidden tests)
10. [A Complete Mock Assessment](#10-a-complete-mock-assessment) (75 minutes)
11. [Evaluation](#11-evaluation)
12. [Common Mistakes & Anti-Patterns (10)](#12-common-mistakes--anti-patterns)
13. [Interview Questions & Answers (55+)](#13-interview-questions--answers)

> [!NOTE]
> This file belongs **before Day 1** in the interview process, but not necessarily in your plan: take Set A now to see where you stand, and the complete mock assessment (section 10) after Week 2. All answers were checked: the Java questions were run on Java 21, the SQL questions on SQLite, the calculations were recalculated by a program, and the coding tasks were run with all the tests shown.

---

## 1. What an Online Assessment Is

It is the first filter. Nobody talks to you, a machine counts points, and only those above a limit get an interview. So a good developer can fail here simply because of a lack of practice with the format.

### 1.1 The Parts

| Part | Typical size | What counts |
|---|---|---|
| Technical questions (Java, SQL, web) | 20–40 questions, about one minute each | Knowing details exactly |
| "What is printed?" | Often mixed in | Reading carefully |
| Aptitude: numbers, logic, language | 20–60 questions, often under one minute each | Method and speed |
| Coding | 1–3 tasks, 30–60 minutes | Hidden tests, not beauty |
| Sometimes: writing or speaking | Short texts, recordings | Clear, simple sentences |

The format differs from company to company and from year to year, and for experienced developers the aptitude part is often shorter or missing. **Rely only on the invitation**: it states the parts, the time, and whether wrong answers cost points. If it does not, ask the recruiter. That is a normal question.

### 1.2 What Is Different From an Interview

| | Interview | Online assessment |
|---|---|---|
| Can you explain your answer? | Yes, half an answer counts | No, right or wrong |
| Help when you are stuck | The interviewer gives a hint | None |
| Unclear task | Ask | Read the examples and limits, decide |
| Good code style | Counts | Hardly ever counts |
| Edge cases | Naming them is enough | They are the hidden tests |
| Time | About 5 minutes per topic | About 1 minute per question |

### 1.3 The Rules

Many tests record the camera, the screen and every change of the browser window. Help from other people, search engines or AI tools is almost always forbidden, unless the invitation expressly allows it.

There is a practical reason as well as a moral one: in the next round, somebody opens your solution and asks "Why did you use a stack here?". Whoever did not write it is out, and often cannot apply there again for a while.

---

## 2. Time and Strategy

### 2.1 Three Rounds Through the Test

```
 Round 1 (about 60 % of the time)     Answer what you know at once. More than 60 seconds? Mark it and go on.
 Round 2 (about 30 %)                 The marked ones, the easiest first. Exclude wrong answers.
 Round 3 (about 10 %)                 Nothing may be empty (if there is no penalty). Check marked answers.
```

First find out: **Can you go back?** Some tests show each question only once. Then there is only one round, with a fixed limit per question.

| You have | Per question | Emergency brake |
|---|---|---|
| 30 questions, 30 minutes | 60 s | After 90 s, choose the best remaining answer |
| 20 questions, 15 minutes | 45 s | After 70 s |
| 2 coding tasks, 45 minutes | 15 + 30 min | Read **both** first, start with the easier one |

### 2.2 Should You Guess?

It is a small calculation. With four answers, you are right in one of four cases:

```java
String f = "%-22s %8s %8s %8s%n";
System.out.printf(f, "Penalty per mistake", "0", "1/4", "1/3");
for (int left : new int[]{4, 3, 2}) {
    var row = new ArrayList<Object>(List.of(left + " answers possible"));
    for (double penalty : new double[]{0, 0.25, 1 / 3.0})
        row.add(String.format(Locale.ROOT, "%.2f", 1.0 / left - (left - 1.0) / left * penalty + 0.0));
    System.out.printf(f, row.toArray());
}
```
**Output**:
```
Penalty per mistake           0      1/4      1/3
4 answers possible         0.25     0.06     0.00
3 answers possible         0.33     0.17     0.11
2 answers possible         0.50     0.38     0.33
```

**Read it like this**: a number above zero means that guessing is worth it on average.

- Without a penalty: **never** leave anything empty.
- With a penalty of 1/4 or 1/3: as soon as you can exclude one answer for certain, guess.
- If there is a penalty of a whole point: only answer what you know.

### 2.3 How to Read a Code Question

1. **Does it compile at all?** Look for missing `throws`, unreachable code, changed variables in lambdas, missing casts.
2. **Does it throw an exception?** `null`, lists that cannot be changed, removing within a loop, index.
3. **Only then calculate.** Write down the values of the variables in a small table.
4. Compare the **exact** format: `[1, 2]` or `1 2`, `1` or `1.0`.

| You see | Think of |
|---|---|
| `==` with `String` or `Integer` | Pool, cache from −128 to 127 |
| `x++` inside an expression | Old value first |
| `finally` with `return` | It wins |
| `char` with `+` | Number instead of letter |
| `"" + 1 + 2` | `12`, from left to right |
| `s.concat`, `s.toUpperCase()` without an assignment | Nothing changes |
| `remove(1)` with a `List<Integer>` | Position, not value |
| A field with the same name in parent and child | The type of the variable decides |
| A stream without a terminal operation | Nothing happens |
| `NOT IN` and `NULL` | Empty result |

### 2.4 The Day of the Test

**The day before**: test camera, microphone and browser with the link in the invitation. Open the practice test, if there is one, to get to know the editor. Is Java 8 or a newer version used there? With Java 8, there is no `var`, no `List.of`, no `record`, and no `switch` with arrows.

**One hour before**: charger, second internet connection (phone), water, ID card, paper and pen if allowed, close every other program, switch off notifications.

**During the test**: read the instructions, although the clock is already running. If something technical fails, take a screenshot and write to the support or the recruiter **at once**, not the next day.

> [!TIP]
> **From Your Project**: You already know this situation from a production incident: a limited time, incomplete information, and the need to decide what comes first. If somebody asks later how you deal with time pressure, the assessment itself is an honest example: "I went through once, marked the difficult ones, and came back to them."

---

## 3. Set A: Core Java and OOP

**20 questions, 20 minutes.** One answer is correct. Imports are left out.

**A1.** What is printed?

```java
int x = 5;
x = x++ + ++x;
System.out.println(x);
```

- **A)** `12`
- **B)** `10`
- **C)** `11`
- **D)** `13`

**A2.** Which value does a **local** variable `int n;` have before you assign one?

- **A)** `0`
- **B)** None: reading it does not compile
- **C)** `null`
- **D)** A random value

**A3.** What is printed?

```java
byte b = 127;
b++;
System.out.println(b);
```

- **A)** `-128`
- **B)** `0`
- **C)** `127`
- **D)** `128`

**A4.** Which of these words is **not** reserved in Java?

- **A)** `const`
- **B)** `native`
- **C)** `main`
- **D)** `goto`

**A5.** What is printed?

```java
Integer a = 128, b = 128, c = 100, d = 100;
System.out.println((a == b) + " " + (c == d));
```

- **A)** `true true`
- **B)** `true false`
- **C)** `false true`
- **D)** `false false`

**A6.** What is printed?

```java
String s = "ward";
s.concat(" 3");
System.out.println(s);
```

- **A)** `null`
- **B)** `ward 3`
- **C)** ` 3`
- **D)** `ward`

**A7.** What is printed?

```java
class P {
    static String show(Object o) { return "Object"; }
    static String show(String s) { return "String"; }
}
System.out.println(P.show(null));
```

- **A)** `Object`
- **B)** `String`
- **C)** `null`
- **D)** `Object String`

**A8.** What is printed?

```java
class A { String name = "A"; String get() { return "A"; } }
class B extends A { String name = "B"; @Override String get() { return "B"; } }
A x = new B();
System.out.println(x.name + " " + x.get());
```

- **A)** `B B`
- **B)** `B A`
- **C)** `A A`
- **D)** `A B`

**A9.** What happens?

```java
final List<Integer> list = new ArrayList<>();
list.add(1);
System.out.println(list);
```

- **A)** Compile error at `add`
- **B)** `UnsupportedOperationException`
- **C)** It prints `[]`
- **D)** It prints `[1]`

**A10.** What happens?

```java
class R {
    void read() { throw new Exception("x"); }
}
```

- **A)** It prints nothing
- **B)** Compile error
- **C)** `Exception` at runtime
- **D)** It prints `x`

**A11.** What is printed?

```java
class T1 {
    static int f() { try { return 1; } finally { return 2; } }
}
System.out.println(T1.f());
```

- **A)** `2`
- **B)** `1 2`
- **C)** `1`
- **D)** `2 1`

**A12.** Which statement about abstract classes is **correct**?

- **A)** A class can extend several of them
- **B)** They can have a constructor
- **C)** They can be created with `new`
- **D)** They must have an abstract method

**A13.** What can an interface **not** contain?

- **A)** A constant
- **B)** A constructor
- **C)** A `static` method
- **D)** A `private` method with a body

**A14.** What is printed?

```java
class X { X() { System.out.print("A "); } }
class Y extends X { Y() { System.out.print("B "); } }
class Z extends Y { Z() { System.out.println("C"); } }
new Z();
```

- **A)** `A C`
- **B)** `C`
- **C)** `C B A`
- **D)** `A B C`

**A15.** What is printed?

```java
char c = 'a';
System.out.println((c + 1) + "" + (char) (c + 1));
```

- **A)** `a1b`
- **B)** `98b`
- **C)** `bb`
- **D)** `9898`

**A16.** Which access modifier means: same package **and** subclasses in other packages?

- **A)** `public`
- **B)** `protected`
- **C)** `private`
- **D)** No modifier

**A17.** What is printed?

```java
String a = "java";
System.out.println((a == "ja" + "va") + " " + (a == new String("java")));
```

- **A)** `true true`
- **B)** `false true`
- **C)** `true false`
- **D)** `false false`

**A18.** What is printed?

```java
int day = 2;
switch (day) {
    case 1: System.out.print(1);
    case 2: System.out.print(2);
    case 3: System.out.print(3); break;
    default: System.out.print(4);
}
```

- **A)** `234`
- **B)** `123`
- **C)** `2`
- **D)** `23`

**A19.** Two objects are equal according to `equals`. What must be true?

- **A)** `compareTo` exists
- **B)** Their hash codes are equal
- **C)** `==` gives `true`
- **D)** They have different hash codes

**A20.** What is printed?

```java
System.out.println(0.1 + 0.2 == 0.3);
```

- **A)** `true`
- **B)** `0.30000000000000004`
- **C)** `0.3`
- **D)** `false`

### Key for Set A

> [!CAUTION]
> Write down your answers first, then compare.

| No. | Answer | Text | Why |
|---|---|---|---|
| A1 | **A** | `12` | `x++` gives 5 and makes `x` 6, `++x` makes it 7 and gives 7. 5 + 7 |
| A2 | **B** | None: reading it does not compile | Only fields and array elements get a default value |
| A3 | **A** | `-128` | A `byte` goes from -128 to 127. `b++` contains a hidden cast, so it starts again from the bottom |
| A4 | **C** | `main` | `goto` and `const` are reserved without being used. `main` is an ordinary method name |
| A5 | **C** | `false true` | `Integer` objects from -128 to 127 come from a cache. 128 gives two objects. Always compare with `equals` |
| A6 | **D** | `ward` | Strings never change. The result of `concat` is thrown away here |
| A7 | **B** | `String` | Both fit. The compiler chooses the more specific one |
| A8 | **D** | `A B` | Fields are chosen by the type of the variable, methods by the object |
| A9 | **D** | It prints `[1]` | `final` protects the variable, not the object behind it |
| A10 | **B** | Compile error | `Exception` is checked. The method needs `throws Exception` or a `try` |
| A11 | **A** | `2` | A `return` in `finally` replaces every earlier result, and swallows exceptions as well. Never write it |
| A12 | **B** | They can have a constructor | The constructor is called from the subclass by `super(…)` |
| A13 | **B** | A constructor | An interface has no state that a constructor could set |
| A14 | **D** | `A B C` | First the superclass, always. `super()` is there even if you do not write it |
| A15 | **B** | `98b` | `char` + `int` is an `int`. Only the cast makes a letter of it |
| A16 | **B** | `protected` | Without a modifier, only the package has access |
| A17 | **C** | `true false` | The compiler joins constants, so both come from the pool. `new` always creates a new object |
| A18 | **D** | `23` | Without `break`, the execution falls through to the next `case` |
| A19 | **B** | Their hash codes are equal | The other direction does not hold: equal hash codes do not mean equal objects |
| A20 | **D** | `false` | 0.1 has no exact representation in binary. Use `BigDecimal` for money |

**Your points**: ____ of 20

---

## 4. Set B: Collections, Exceptions, Threads

**20 questions, 20 minutes.** One answer is correct.

**B1.** What is printed?

```java
Set<String> s = new HashSet<>();
System.out.println(s.add("a") + " " + s.add("a") + " " + s.size());
```

- **A)** `false false 1`
- **B)** `true false 2`
- **C)** `true false 1`
- **D)** `true true 2`

**B2.** Which map accepts one `null` key?

- **A)** `HashMap`
- **B)** `ConcurrentHashMap`
- **C)** `Hashtable`
- **D)** `TreeMap` with natural order

**B3.** What is printed?

```java
List<Integer> list = new ArrayList<>(List.of(5, 1, 2));
list.remove(1);
System.out.println(list);
```

- **A)** `[5, 1]`
- **B)** `[1, 2]`
- **C)** `[5, 2]`
- **D)** `[2]`

**B4.** What happens?

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
for (String s : list) if (s.equals("a")) list.remove(s);
System.out.println(list);
```

- **A)** Compile error
- **B)** `ConcurrentModificationException`
- **C)** `[b, c]` is printed
- **D)** `IndexOutOfBoundsException`

**B5.** What is printed?

```java
System.out.println(new TreeSet<>(List.of("b", "A", "a")));
```

- **A)** `[a, b]`
- **B)** `[A, a, b]`
- **C)** `[a, A, b]`
- **D)** `[A, b, a]`

**B6.** Which operation is **O(n)**?

- **A)** `arrayList.get(i)`
- **B)** `hashMap.get(key)` on average
- **C)** `linkedList.get(i)`
- **D)** `arrayDeque.push(x)` on average

**B7.** What is printed?

```java
var q = new PriorityQueue<>(List.of(5, 1, 3));
System.out.println(q.poll() + " " + q.peek());
```

- **A)** `5 3`
- **B)** `1 3`
- **C)** `1 5`
- **D)** `5 1`

**B8.** What happens?

```java
List<Integer> list = List.of(1);
list.add(2);
System.out.println(list);
```

- **A)** It prints `[1]`
- **B)** It prints `[1, 2]`
- **C)** Compile error
- **D)** `UnsupportedOperationException`

**B9.** Which map keeps the order in which the keys were inserted?

- **A)** `HashMap`
- **B)** `TreeMap`
- **C)** `LinkedHashMap`
- **D)** `Hashtable`

**B10.** What are the default capacity and load factor of a `HashMap`?

- **A)** 10 and 0.75
- **B)** 16 and 0.75
- **C)** 16 and 1.0
- **D)** 12 and 0.5

**B11.** Which exception is **checked**?

- **A)** `IOException`
- **B)** `IllegalArgumentException`
- **C)** `ArithmeticException`
- **D)** `NullPointerException`

**B12.** What happens?

```java
try {
    throw new IOException();
} catch (Exception e) {
    System.out.println("all");
} catch (IOException e) {
    System.out.println("io");
}
```

- **A)** Both are printed
- **B)** `all` is printed
- **C)** `io` is printed
- **D)** Compile error

**B13.** What is printed?

```java
record Res(String n) implements AutoCloseable { public void close() { System.out.print(n + " "); } }
try (var a = new Res("a"); var b = new Res("b")) {
    System.out.print("work ");
}
```

- **A)** `a b work`
- **B)** `b a work`
- **C)** `work b a`
- **D)** `work a b`

**B14.** What happens if you call `t.run()` instead of `t.start()`?

- **A)** A new thread starts
- **B)** Compile error
- **C)** The code runs in the current thread
- **D)** `IllegalThreadStateException`

**B15.** Which call releases the lock of the object while waiting?

- **A)** `Thread.yield()`
- **B)** `wait()`
- **C)** `notify()`
- **D)** `Thread.sleep(100)`

**B16.** What happens?

```java
var t = new Thread(() -> { });
t.start();
t.start();
```

- **A)** The task runs twice
- **B)** The second call is ignored
- **C)** Compile error
- **D)** `IllegalThreadStateException`

**B17.** What does `volatile` guarantee for `count++` with several threads?

- **A)** Nothing at all
- **B)** Visibility, but not the correct sum
- **C)** The correct sum
- **D)** Mutual exclusion

**B18.** What distinguishes `Callable` from `Runnable`?

- **A)** It returns a value and may throw checked exceptions
- **B)** It can only be used once
- **C)** It runs faster
- **D)** It does not need an executor or thread

**B19.** What is printed?

```java
Map<String, Integer> m = new HashMap<>(Map.of("a", 1));
System.out.println(m.put("a", 2) + " " + m.get("a"));
```

- **A)** `null 2`
- **B)** `2 2`
- **C)** `1 1`
- **D)** `1 2`

**B20.** What is printed?

```java
String[] arr = {"x", "y"};
Arrays.asList(arr).set(0, "z");
System.out.println(arr[0]);
```

- **A)** `null`
- **B)** `z`
- **C)** `y`
- **D)** `x`

### Key for Set B

> [!CAUTION]
> Write down your answers first, then compare.

| No. | Answer | Text | Why |
|---|---|---|---|
| B1 | **C** | `true false 1` | `add` says whether the set has changed |
| B2 | **A** | `HashMap` | `HashMap` puts it into bucket 0 |
| B3 | **C** | `[5, 2]` | `remove(int)` removes by **position**. For the value, write `remove(Integer.valueOf(1))` |
| B4 | **B** | `ConcurrentModificationException` | The loop uses an iterator. Use `removeIf` instead |
| B5 | **B** | `[A, a, b]` | Capital letters have smaller numbers than small ones: `A` is 65, `a` is 97 |
| B6 | **C** | `linkedList.get(i)` | The linked list has to walk from one end |
| B7 | **B** | `1 3` | The smallest element comes first. `poll` takes it out, `peek` only looks |
| B8 | **D** | `UnsupportedOperationException` | `List.of` gives a list that cannot be changed. The compiler does not know that |
| B9 | **C** | `LinkedHashMap` | With `accessOrder = true`, it is even the basis of an LRU cache |
| B10 | **B** | 16 and 0.75 | So it grows when the 13th entry arrives. 10 belongs to `ArrayList` |
| B11 | **A** | `IOException` | The other three extend `RuntimeException` |
| B12 | **D** | Compile error | The second `catch` can never be reached. The more specific one comes first |
| B13 | **C** | `work b a` | Resources are closed in reverse order |
| B14 | **C** | The code runs in the current thread | It is a normal method call |
| B15 | **B** | `wait()` | `sleep` keeps every lock |
| B16 | **D** | `IllegalThreadStateException` | A thread can be started only once |
| B17 | **B** | Visibility, but not the correct sum | `count++` is read, add, write. Use `AtomicInteger` |
| B18 | **A** | It returns a value and may throw checked exceptions | `submit(callable)` gives a `Future` |
| B19 | **D** | `1 2` | `put` returns the **old** value, or `null` |
| B20 | **B** | `z` | `Arrays.asList` is only a view of the array |

**Your points**: ____ of 20

---

## 5. Set C: Java 8 and Spring

**20 questions, 20 minutes.** One answer is correct.

**C1.** What is printed?

```java
Stream.of(1, 2, 3).filter(n -> { System.out.print(n + " "); return n > 1; });
System.out.println("end");
```

- **A)** `end 1 2 3`
- **B)** `1 2 3 end`
- **C)** `2 3 end`
- **D)** `end`

**C2.** Which functional interface takes one value and returns a `boolean`?

- **A)** `Predicate<T>`
- **B)** `Supplier<T>`
- **C)** `UnaryOperator<T>`
- **D)** `Consumer<T>`

**C3.** What is printed?

```java
class D { static String make() { System.out.print("created "); return "new"; } }
System.out.println(Optional.of("Asha").orElse(D.make()));
```

- **A)** `created Asha`
- **B)** `new`
- **C)** `created new`
- **D)** `Asha`

**C4.** What is printed?

```java
System.out.println(Stream.of(1, 2, 3, 4).reduce(1, (a, b) -> a * b));
```

- **A)** `0`
- **B)** `24`
- **C)** `25`
- **D)** `10`

**C5.** What is printed?

```java
System.out.println(Stream.of(List.of(1, 2), List.of(3)).flatMap(List::stream).map(n -> n * 2).toList());
```

- **A)** `[[2, 4], [6]]`
- **B)** `[2, 4, 6]`
- **C)** `[1, 2, 3]`
- **D)** `[[1, 2], [3]]`

**C6.** What happens?

```java
int n = 0;
Runnable r = () -> n++;
r.run();
System.out.println(n);
```

- **A)** It prints `1`
- **B)** `IllegalStateException`
- **C)** It prints `0`
- **D)** Compile error

**C7.** What happens at the last line?

```java
var s = Stream.of(1, 2);
s.forEach(x -> { });
System.out.println(s.count());
```

- **A)** It prints `0`
- **B)** `IllegalStateException`
- **C)** It prints `2`
- **D)** Compile error

**C8.** What is printed?

```java
System.out.println(LocalDate.of(2024, 1, 31).plusMonths(1));
```

- **A)** `2024-03-02`
- **B)** `2024-02-31`
- **C)** `2024-02-29`
- **D)** `2024-03-01`

**C9.** What is printed?

```java
Map<Integer, Long> m = Stream.of("ICU", "ER", "OP")
        .collect(Collectors.groupingBy(String::length, TreeMap::new, Collectors.counting()));
System.out.println(m);
```

- **A)** `{2=[ER, OP], 3=[ICU]}`
- **B)** `{ICU=1, ER=1, OP=1}`
- **C)** `{3=1, 2=2}`
- **D)** `{2=2, 3=1}`

**C10.** A class implements two interfaces with the same `default` method. What must it do?

- **A)** Override the method
- **B)** Remove one interface
- **C)** Declare itself `abstract`
- **D)** Nothing, the first one wins

**C11.** What can a `record` **not** have?

- **A)** Additional instance fields
- **B)** Interfaces
- **C)** Its own methods
- **D)** A compact constructor

**C12.** Which scope does a Spring bean have by default?

- **A)** `prototype`
- **B)** `singleton`
- **C)** `session`
- **D)** `request`

**C13.** Which annotations are contained in `@SpringBootApplication`?

- **A)** `@Controller`, `@Service`, `@Repository`
- **B)** `@Configuration`, `@EnableWebMvc`, `@Bean`
- **C)** `@ComponentScan`, `@EnableTransactionManagement`, `@Import`
- **D)** `@SpringBootConfiguration`, `@EnableAutoConfiguration`, `@ComponentScan`

**C14.** Two beans have the same type, and one is injected by type. What happens at the start?

- **A)** The first one is taken
- **B)** `NoUniqueBeanDefinitionException`
- **C)** `NoSuchBeanDefinitionException`
- **D)** `null` is injected

**C15.** A method calls `this.save()`, and only `save` is `@Transactional`. What happens?

- **A)** A transaction is started
- **B)** The code does not compile
- **C)** No transaction is started
- **D)** An exception is thrown

**C16.** When does `@Transactional` roll back by default?

- **A)** Only on `SQLException`
- **B)** On every exception
- **C)** Only on checked exceptions
- **D)** On `RuntimeException` and `Error`

**C17.** Which status code fits best after creating a new patient?

- **A)** 204
- **B)** 201
- **C)** 200
- **D)** 302

**C18.** Which HTTP method is **not** idempotent?

- **A)** `GET`
- **B)** `PUT`
- **C)** `DELETE`
- **D)** `POST`

**C19.** Which annotation reads the `7` from `/patients/7`?

- **A)** `@RequestHeader`
- **B)** `@PathVariable`
- **C)** `@RequestParam`
- **D)** `@RequestBody`

**C20.** What are the JPA default fetch types?

- **A)** Both eager
- **B)** `@OneToMany` eager, `@ManyToOne` lazy
- **C)** Both lazy
- **D)** `@OneToMany` lazy, `@ManyToOne` eager

### Key for Set C

> [!CAUTION]
> Write down your answers first, then compare.

| No. | Answer | Text | Why |
|---|---|---|---|
| C1 | **D** | `end` | Without a terminal operation, a stream does nothing |
| C2 | **A** | `Predicate<T>` | Method: `test` |
| C3 | **A** | `created Asha` | The argument of `orElse` is **always** calculated. `orElseGet` only does it if necessary |
| C4 | **B** | `24` | The start value is 1, then everything is multiplied |
| C5 | **B** | `[2, 4, 6]` | `flatMap` makes one stream out of many |
| C6 | **D** | Compile error | Local variables in a lambda must be effectively final |
| C7 | **B** | `IllegalStateException` | A stream can only be used once |
| C8 | **C** | `2024-02-29` | The day is reduced to the last valid one. 2024 is a leap year |
| C9 | **D** | `{2=2, 3=1}` | Grouped by length, counted, sorted by the `TreeMap` |
| C10 | **A** | Override the method | In it, `First.super.method()` chooses one of the two |
| C11 | **A** | Additional instance fields | Its state is exactly what stands in the brackets. `static` fields are allowed |
| C12 | **B** | `singleton` | One object per container, so no changeable fields in services |
| C13 | **D** | `@SpringBootConfiguration`, `@EnableAutoConfiguration`, `@ComponentScan` | The scan begins in the package of this class |
| C14 | **B** | `NoUniqueBeanDefinitionException` | Solution: `@Primary` or `@Qualifier`. If the name of the parameter equals a bean name, Spring uses that |
| C15 | **C** | No transaction is started | The call does not go through the proxy |
| C16 | **D** | On `RuntimeException` and `Error` | For the rest: `rollbackFor` |
| C17 | **B** | 201 | With a `Location` header that points to the new resource |
| C18 | **D** | `POST` | Sending it twice can create two entries |
| C19 | **B** | `@PathVariable` | `@RequestParam` reads what is behind the `?` |
| C20 | **D** | `@OneToMany` lazy, `@ManyToOne` eager | Rule: "…ToOne" is eager. In a project, set `@ManyToOne` to lazy as well |

**Your points**: ____ of 20

---

## 6. Set D: SQL

**15 questions, 18 minutes.** One answer is correct. All questions refer to these two tables:

```
 dept                 emp
 id  name             id  name   salary  bonus  dept_id  manager_id
 1   IT               1   Asha   900     100    1        NULL
 2   HR               2   Ravi   700     NULL   1        1
 3   Finance          3   Mia    700     300    2        1
                      4   Omar   500     NULL   NULL     2
```

**D1.** What is the result?

```sql
SELECT COUNT(*), COUNT(dept_id) FROM emp;
```

- **A)** `3 3`
- **B)** `4 3`
- **C)** `4 4`
- **D)** `3 4`

**D2.** Which names are returned?

```sql
SELECT name FROM emp WHERE dept_id <> 1;
```

- **A)** `Omar`
- **B)** `Mia Omar`
- **C)** `Asha Ravi`
- **D)** `Mia`

**D3.** What is the result?

```sql
SELECT COUNT(*) FROM emp e JOIN dept d ON e.dept_id = d.id;
```

- **A)** `3`
- **B)** `4`
- **C)** `2`
- **D)** `12`

**D4.** What is the result?

```sql
SELECT COUNT(*) FROM dept d LEFT JOIN emp e ON e.dept_id = d.id;
```

- **A)** `3`
- **B)** `5`
- **C)** `6`
- **D)** `4`

**D5.** What is the result?

```sql
SELECT COUNT(*) FROM emp WHERE dept_id = NULL;
```

- **A)** `4`
- **B)** `1`
- **C)** `0`
- **D)** `NULL`

**D6.** Which department IDs are returned?

```sql
SELECT dept_id FROM emp GROUP BY dept_id HAVING COUNT(*) > 1;
```

- **A)** `1 2`
- **B)** `NULL 2`
- **C)** `1`
- **D)** `2`

**D7.** What is the result?

```sql
SELECT MAX(salary) FROM emp WHERE salary < (SELECT MAX(salary) FROM emp);
```

- **A)** `NULL`
- **B)** `500`
- **C)** `900`
- **D)** `700`

**D8.** What is the result?

```sql
SELECT COUNT(*) FROM (SELECT salary FROM emp UNION SELECT salary FROM emp) x;
```

- **A)** `8`
- **B)** `7`
- **C)** `4`
- **D)** `3`

**D9.** In which order is a query processed logically?

- **A)** `FROM`, `WHERE`, `SELECT`, `GROUP BY`, `HAVING`, `ORDER BY`
- **B)** `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`
- **C)** `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`
- **D)** `FROM`, `GROUP BY`, `WHERE`, `HAVING`, `SELECT`, `ORDER BY`

**D10.** What is the result?

```sql
SELECT COUNT(*) FROM dept WHERE id NOT IN (SELECT dept_id FROM emp);
```

- **A)** `2`
- **B)** `1`
- **C)** `0`
- **D)** `3`

**D11.** Which command can remove **some** rows and keeps the table?

- **A)** `DROP`
- **B)** `ALTER`
- **C)** `TRUNCATE`
- **D)** `DELETE`

**D12.** What is the result?

```sql
SELECT r FROM (SELECT name, DENSE_RANK() OVER (ORDER BY salary DESC) AS r FROM emp) x
WHERE name = 'Omar';
```

- **A)** `2`
- **B)** `3`
- **C)** `4`
- **D)** `1`

**D13.** What is the result?

```sql
SELECT CAST(AVG(bonus) AS INT) FROM emp;
```

- **A)** `100`
- **B)** `400`
- **C)** `NULL`
- **D)** `200`

**D14.** Which statement is **correct**?

- **A)** A foreign key must be unique
- **B)** A primary key always has exactly one column
- **C)** A primary key can contain `NULL`
- **D)** A table has at most one primary key but can have several `UNIQUE` constraints

**D15.** What is the result?

```sql
SELECT m.name FROM emp e JOIN emp m ON e.manager_id = m.id WHERE e.name = 'Omar';
```

- **A)** `Ravi`
- **B)** `Mia`
- **C)** `Asha`
- **D)** `Omar`

### Key for Set D

> [!CAUTION]
> Write down your answers first, then compare.

| No. | Answer | Text | Why |
|---|---|---|---|
| D1 | **B** | `4 3` | `COUNT(column)` leaves out `NULL` |
| D2 | **D** | `Mia` | Omar's department is `NULL`, and `NULL <> 1` is *unknown*, not true |
| D3 | **A** | `3` | Omar has no department, and Finance has no employees |
| D4 | **D** | `4` | IT twice, HR once, and Finance once with `NULL` |
| D5 | **C** | `0` | `= NULL` is never true. Use `IS NULL` |
| D6 | **C** | `1` | Only group 1 has more than one row |
| D7 | **D** | `700` | The classic way to find the second highest salary |
| D8 | **D** | `3` | `UNION` removes duplicates, also those inside one part. `UNION ALL` would give 8 |
| D9 | **B** | `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY` | That is why an alias from `SELECT` does not work in `WHERE` |
| D10 | **C** | `0` | The subquery contains `NULL`. Then `NOT IN` is never true. Use `NOT EXISTS` |
| D11 | **D** | `DELETE` | `TRUNCATE` always empties the whole table |
| D12 | **B** | `3` | 900 → 1, twice 700 → 2, 500 → 3. With `RANK`, it would be 4 |
| D13 | **D** | `200` | `AVG` divides by the two existing values, not by four |
| D14 | **D** | A table has at most one primary key but can have several `UNIQUE` constraints | A primary key can consist of several columns |
| D15 | **A** | `Ravi` | A self join: `e` is the employee, `m` the manager |

**Your points**: ____ of 15

---

## 7. Set E: Predict the Output

**15 questions, 15 minutes.** One answer is correct. Do it without a computer. Paper is allowed.

**E1.** What is printed?

```java
int[] a = {1, 2, 3};
int[] b = a;
b[0] = 9;
System.out.println(a[0]);
```

- **A)** `0`
- **B)** `9`
- **C)** `1`
- **D)** `2`

**E2.** What is printed?

```java
System.out.println(10 + 20 + "30" + 10 + 20);
```

- **A)** `303030`
- **B)** `1020301020`
- **C)** `60 20`
- **D)** `30301020`

**E3.** What is printed?

```java
int c = 0;
outer:
for (int i = 0; i < 3; i++)
    for (int j = 0; j < 3; j++) {
        if (j == 1) continue outer;
        c++;
    }
System.out.println(c);
```

- **A)** `9`
- **B)** `6`
- **C)** `3`
- **D)** `0`

**E4.** What is printed?

```java
class K { static int all; int own; K() { all++; own++; } }
new K(); new K(); var k = new K();
System.out.println(K.all + " " + k.own);
```

- **A)** `1 3`
- **B)** `3 3`
- **C)** `1 1`
- **D)** `3 1`

**E5.** What is printed?

```java
String s = null;
System.out.println(s + "x");
```

- **A)** `NullPointerException`
- **B)** `x`
- **C)** `nullx`
- **D)** `null`

**E6.** What is printed?

```java
System.out.println((int) 3.9 + Math.round(3.5));
```

- **A)** `8`
- **B)** `7.5`
- **C)** `7`
- **D)** `6`

**E7.** What is printed?

```java
System.out.println(-7 / 3 + " " + -7 % 3);
```

- **A)** `-2 -1`
- **B)** `-2 1`
- **C)** `-3 -1`
- **D)** `-3 2`

**E8.** What is printed?

```java
System.out.println(new StringBuilder("abc").reverse().append("d").insert(0, "x"));
```

- **A)** `dcbax`
- **B)** `xdcba`
- **C)** `xcbad`
- **D)** `xabcd`

**E9.** What is printed?

```java
try { System.out.print("a"); int x = 1 / Integer.parseInt("0"); System.out.print("b"); }
catch (ArithmeticException e) { System.out.print("c"); }
finally { System.out.print("d"); }
System.out.println("e");
```

- **A)** `acde`
- **B)** `abcde`
- **C)** `acd`
- **D)** `ade`

**E10.** What is printed?

```java
Object o = true ? 1 : 2.0;
System.out.println(o);
```

- **A)** `1.0`
- **B)** `true`
- **C)** `2.0`
- **D)** `1`

**E11.** What is printed?

```java
System.out.println("a,b,,".split(",").length + " " + "a,b,,".split(",", -1).length);
```

- **A)** `3 4`
- **B)** `2 2`
- **C)** `2 4`
- **D)** `4 4`

**E12.** What is printed?

```java
class G { static int f(int n) { return n <= 0 ? 0 : n + f(n - 2); } }
System.out.println(G.f(4));
```

- **A)** `6`
- **B)** `8`
- **C)** `10`
- **D)** `4`

**E13.** What is printed?

```java
int i = 5;
do { System.out.print(i++ + " "); } while (i < 5);
System.out.println(i);
```

- **A)** `6 7`
- **B)** `5`
- **C)** `5 6`
- **D)** `6`

**E14.** What is printed?

```java
System.out.println((5 & 3) + " " + (5 | 3) + " " + (5 ^ 3) + " " + (5 << 1));
```

- **A)** `8 8 6 10`
- **B)** `1 7 6 10`
- **C)** `1 7 6 5`
- **D)** `1 8 6 10`

**E15.** What is printed?

```java
int max = Integer.MAX_VALUE;
System.out.println(max + 1);
```

- **A)** `0`
- **B)** `-1`
- **C)** `2147483648`
- **D)** `-2147483648`

### Key for Set E

> [!CAUTION]
> Write down your answers first, then compare.

| No. | Answer | Text | Why |
|---|---|---|---|
| E1 | **B** | `9` | Both variables point to the same array |
| E2 | **D** | `30301020` | From left to right: as soon as a text appears, everything is joined |
| E3 | **C** | `3` | `j == 0` counts once per round, and at `j == 1` the outer loop continues |
| E4 | **D** | `3 1` | There is one `static` field for the class, but one normal field per object |
| E5 | **C** | `nullx` | `null` becomes the text `null` when joined |
| E6 | **C** | `7` | The cast cuts off (3), `round` rounds (4) |
| E7 | **A** | `-2 -1` | Java rounds towards zero, and the remainder has the sign of the first number |
| E8 | **C** | `xcbad` | Reverse, append, insert at the front. `StringBuilder` changes itself |
| E9 | **A** | `acde` | After the exception, `b` is skipped. After `finally`, it continues normally |
| E10 | **A** | `1.0` | Both branches are brought to a common type, here `double` |
| E11 | **C** | `2 4` | `split` removes empty parts at the end. A negative limit keeps them |
| E12 | **A** | `6` | 4 + 2 + 0 |
| E13 | **C** | `5 6` | `do` runs at least once, before the condition is checked |
| E14 | **B** | `1 7 6 10` | 101 and 011: AND 001, OR 111, XOR 110. A shift to the left doubles |
| E15 | **D** | `-2147483648` | An overflow is silent. `Math.addExact` throws an exception instead |

**Your points**: ____ of 15

---

## 8. Aptitude

Nobody tests higher mathematics here. The same 15 patterns appear again and again, and whoever knows the pattern needs 30 seconds instead of three minutes.

### 8.1 Formulas for the Quantitative Part

| Topic | Rule | Shortcut |
|---|---|---|
| Percent | part / whole × 100 | First 10 %, then multiply |
| Up and down again | (1 + p) × (1 − p) | +10 % and −10 % = −1 % |
| Backwards | new / (1 ± p) | After −20 %: divide by 0.8 |
| Profit in percent | (sale − purchase) / **purchase** | |
| Ratio a : b | Sum / (a + b) = one part | |
| Average | Sum = average × number | Always calculate with the **sum** |
| Simple interest | capital × rate × years | |
| Compound interest | capital × (1 + rate)ⁿ − capital | For 2 years: 2r + r² |
| Work together | 1/a + 1/b = 1/together | a × b / (a + b) |
| Speed | distance / time | km/h × 5/18 = m/s |
| There and back | 2ab / (a + b) | Always below the simple average |
| Train passes a platform | (train + platform) / speed | For a pole, only the train |
| Current | (down − up) / 2 | Boat: (down + up) / 2 |
| Probability | good cases / all cases | "At least one" = 1 − "none" |
| Arrangements | n! / (repetitions!) | |
| Choosing | n! / (k! × (n − k)!) | Two out of n: n (n − 1) / 2 |
| Meet again | Least common multiple | |
| Divide evenly | Greatest common divisor | |

**Three habits save time:**

1. **Put in numbers.** "By how many percent …?" is easy with 100.
2. **Test the answers.** With ages and equations, trying four answers is often faster than calculating.
3. **Estimate.** If the answers are 24 %, 33 %, 41 % and 90 %, you do not need decimals.

**An example, step by step:** *A alone needs 10 days, B alone 15 days. They start together, but A leaves after 3 days. How long does B still need?*

```
 per day:      A = 1/10     B = 1/15     together = 3/30 + 2/30 = 1/6
 3 days:       3 × 1/6 = 1/2 done
 rest:         1/2 left, B alone:  1/2 ÷ 1/15 = 7.5 days
```

### 8.2 Set Q: Quantitative

**28 questions, 28 minutes.** The last four refer to this table:

| Patients | January | February | March |
|---|---|---|---|
| ICU | 40 | 50 | 60 |
| ER | 120 | 150 | 90 |
| General | 200 | 180 | 220 |

**Q1.** A test has 450 questions in its pool. 20 % of them are about SQL. How many?

- **A)** 100
- **B)** 80
- **C)** 45
- **D)** 90

**Q2.** A salary rises by 10 % and then falls by 10 %. What is the total change?

- **A)** -10 %
- **B)** 0 %
- **C)** -1 %
- **D)** +1 %

**Q3.** After a discount of 20 %, a device costs 640. What was the original price?

- **A)** 800
- **B)** 768
- **C)** 780
- **D)** 820

**Q4.** A is 25 % more than B. By how many percent is B less than A?

- **A)** 20 %
- **B)** 25 %
- **C)** 30 %
- **D)** 15 %

**Q5.** Two numbers have the ratio 3 : 5 and the sum 64. What is the larger one?

- **A)** 24
- **B)** 45
- **C)** 40
- **D)** 32

**Q6.** The average of 5 numbers is 20. One is removed, and the average becomes 18. Which one was removed?

- **A)** 20
- **B)** 28
- **C)** 38
- **D)** 22

**Q7.** Something is bought for 400 and sold for 500. What is the profit in percent?

- **A)** 25 %
- **B)** 20 %
- **C)** 15 %
- **D)** 100 %

**Q8.** What is the simple interest on 5,000 at 8 % per year for 3 years?

- **A)** 400
- **B)** 1200
- **C)** 1500
- **D)** 1298

**Q9.** What is the compound interest on 10,000 at 10 % per year for 2 years?

- **A)** 2100
- **B)** 1100
- **C)** 2200
- **D)** 2000

**Q10.** A needs 10 days for a job, B needs 15 days. How long do they need together?

- **A)** 5 days
- **B)** 7.5 days
- **C)** 6 days
- **D)** 12.5 days

**Q11.** A and B together need 12 days, A alone 20 days. How long does B need alone?

- **A)** 24 days
- **B)** 32 days
- **C)** 30 days
- **D)** 8 days

**Q12.** A pipe fills a tank in 4 hours, a drain empties it in 6 hours. Both are open. When is it full?

- **A)** 10 hours
- **B)** 24 hours
- **C)** 2 hours
- **D)** 12 hours

**Q13.** A train of 150 m drives at 54 km/h. How long does it take to pass a pole?

- **A)** 2.8 seconds
- **B)** 36 seconds
- **C)** 10 seconds
- **D)** 15 seconds

**Q14.** You go to work at 40 km/h and back at 60 km/h. What is the average speed?

- **A)** 48 km/h
- **B)** 45 km/h
- **C)** 52 km/h
- **D)** 50 km/h

**Q15.** A boat goes 18 km/h downstream and 12 km/h upstream. How fast is the current?

- **A)** 2 km/h
- **B)** 3 km/h
- **C)** 15 km/h
- **D)** 6 km/h

**Q16.** Two dice are thrown. What is the probability of a sum of 7?

- **A)** 1/12
- **B)** 1/6
- **C)** 7/36
- **D)** 1/7

**Q17.** A bag contains 3 red and 5 blue balls. Two are drawn without putting them back. Probability that both are red?

- **A)** 3/8
- **B)** 1/4
- **C)** 3/28
- **D)** 9/64

**Q18.** How many different arrangements do the letters of LEVEL have?

- **A)** 120
- **B)** 30
- **C)** 20
- **D)** 60

**Q19.** Six people shake hands, everybody once with everybody. How many handshakes?

- **A)** 30
- **B)** 15
- **C)** 36
- **D)** 12

**Q20.** Three devices beep every 6, 8 and 12 minutes. They have just beeped together. When is the next time?

- **A)** 26 minutes
- **B)** 48 minutes
- **C)** 12 minutes
- **D)** 24 minutes

**Q21.** What is the last digit of 7 to the power of 23?

- **A)** 3
- **B)** 7
- **C)** 9
- **D)** 1

**Q22.** A parent is four times as old as the child. In 20 years, twice as old. How old is the child now?

- **A)** 20
- **B)** 10
- **C)** 15
- **D)** 5

**Q23.** 40 litres of a solution contain 10 % salt. How much water must be added to get 8 %?

- **A)** 10 litres
- **B)** 2 litres
- **C)** 8 litres
- **D)** 5 litres

**Q24.** 48 and 60 forms are to be put in piles of equal size, without mixing. What is the largest possible size?

- **A)** 24
- **B)** 12
- **C)** 6
- **D)** 4

**Q25.** *(Table)* How many patients were there in February?

- **A)** 360
- **B)** 390
- **C)** 370
- **D)** 380

**Q26.** *(Table)* By how many percent did the ICU grow from January to March?

- **A)** 33 %
- **B)** 60 %
- **C)** 50 %
- **D)** 20 %

**Q27.** *(Table)* What share did the ER have in March, approximately?

- **A)** 90 %
- **B)** 41 %
- **C)** 33 %
- **D)** 24 %

**Q28.** *(Table)* What was the average number of patients per month in the general ward?

- **A)** 180
- **B)** 200
- **C)** 220
- **D)** 210

#### Key for Set Q

| No. | Answer | Text | Why |
|---|---|---|---|
| Q1 | **D** | 90 | 10 % is 45, twice that is 90 |
| Q2 | **C** | -1 % | 1.1 × 0.9 = 0.99 |
| Q3 | **A** | 800 | 640 is 80 %, so 640 / 0.8. **Not** 640 + 20 % |
| Q4 | **A** | 20 % | Take B = 100, A = 125. 25 / 125 |
| Q5 | **C** | 40 | 8 parts = 64, one part = 8, five parts = 40 |
| Q6 | **B** | 28 | Sum before 100, after 72 |
| Q7 | **A** | 25 % | Profit always refers to the purchase price: 100 / 400 |
| Q8 | **B** | 1200 | 5,000 × 0.08 × 3 |
| Q9 | **A** | 2100 | 10,000 × 1.1 × 1.1 = 12,100, minus the 10,000 |
| Q10 | **C** | 6 days | 1/10 + 1/15 = 5/30 = 1/6 per day |
| Q11 | **C** | 30 days | 1/12 − 1/20 = 2/60 |
| Q12 | **D** | 12 hours | 1/4 − 1/6 = 1/12 per hour |
| Q13 | **C** | 10 seconds | 54 × 5/18 = 15 m/s. 150 / 15 |
| Q14 | **A** | 48 km/h | 2 × 40 × 60 / 100. You drive **longer** at the lower speed, so it is less than 50 |
| Q15 | **B** | 3 km/h | Half of the difference. Half of the sum (15) is the boat itself |
| Q16 | **B** | 1/6 | 6 of 36 pairs |
| Q17 | **C** | 3/28 | 3/8 × 2/7 |
| Q18 | **B** | 30 | 5! / (2! × 2!), because L and E occur twice |
| Q19 | **B** | 15 | 6 × 5 / 2 |
| Q20 | **D** | 24 minutes | Least common multiple |
| Q21 | **A** | 3 | The last digits repeat: 7, 9, 3, 1. 23 divided by 4 leaves 3, so the third one |
| Q22 | **B** | 10 | 4x + 20 = 2 (x + 20) |
| Q23 | **A** | 10 litres | The 4 litres of salt stay. 4 / 0.08 = 50 litres in total |
| Q24 | **B** | 12 | Greatest common divisor |
| Q25 | **D** | 380 | 50 + 150 + 180 |
| Q26 | **C** | 50 % | 20 / 40. Always divide by the **old** value |
| Q27 | **D** | 24 % | 90 / 370, a little less than a quarter. Estimating is enough |
| Q28 | **B** | 200 | 600 / 3 |

**Your points**: ____ of 28

### 8.3 Methods for Logic

| Kind | Method |
|---|---|
| Number series | Write down the differences, then the differences of the differences. Growing quickly? × 2 plus or minus something. Up and down? Two series mixed together |
| Letters | Replace them with numbers: A = 1 … Z = 26. Memory aid: E 5, J 10, O 15, T 20, Y 25 |
| Coding | Compare the first letter with its code, then check with the second |
| Family | Draw it: generations one below the other, `=` for married, `│` for children |
| Directions | A small cross with N, E, S, W, and draw each step |
| Seating | Draw the seats, enter the fixed facts first, then what follows from them |
| "All, some, none" | Draw circles. What is **possible** does not follow **for certain** |
| Calendar | Days modulo 7. A normal year moves on by 1 weekday, a leap year by 2 |
| Clock | Minute hand 6° per minute, hour hand 30° per hour **plus** 0.5° per minute |

**"All, some, none" as a table:**

| Statement | What follows for certain | What does not follow |
|---|---|---|
| All A are B | Some B are A (if there are any A) | All B are A |
| Some A are B | Some B are A | Some A are not B |
| No A is B | No B is A | |
| All A are B, all B are C | All A are C | All C are A |
| All A are B, some B are C | Nothing about A and C | Some A are C |

### 8.4 Set L: Logic

**15 questions, 18 minutes.**

**L1.** 2, 6, 12, 20, 30, ?

- **A)** 36
- **B)** 42
- **C)** 44
- **D)** 40

**L2.** 3, 5, 9, 17, 33, ?

- **A)** 66
- **B)** 64
- **C)** 49
- **D)** 65

**L3.** 7, 10, 8, 11, 9, 12, ?

- **A)** 10
- **B)** 11
- **C)** 13
- **D)** 15

**L4.** A, C, F, J, O, ?

- **A)** T
- **B)** S
- **C)** V
- **D)** U

**L5.** CAT is written as DBU. How is DOG written?

- **A)** EPG
- **B)** CNF
- **C)** EPH
- **D)** FQI

**L6.** ACE = 9. What is BED?

- **A)** 10
- **B)** 11
- **C)** 9
- **D)** 12

**L7.** A is a man. The mother of B is the only daughter of the mother of A. How is A related to B?

- **A)** Brother
- **B)** Father
- **C)** Uncle
- **D)** Grandfather

**L8.** You walk 3 km north and then 4 km east. How far are you from the start in a straight line?

- **A)** 7 km
- **B)** 5 km
- **C)** 1 km
- **D)** 6 km

**L9.** You face north, then turn right, right again, and left. Which direction are you facing?

- **A)** East
- **B)** South
- **C)** North
- **D)** West

**L10.** All doctors are readers. Some readers are runners. What follows **for certain**?

- **A)** None of these statements
- **B)** All readers are doctors
- **C)** No doctor is a runner
- **D)** Some doctors are runners

**L11.** P, Q, R, S and T sit in a row. Q sits in the middle, P directly to the left of Q, T at the right end. R does not sit next to P. Who sits at the left end?

- **A)** T
- **B)** S
- **C)** P
- **D)** R

**L12.** 1 January 2024 was a Monday. Which weekday was 1 March 2024?

- **A)** Friday
- **B)** Thursday
- **C)** Wednesday
- **D)** Saturday

**L13.** What angle do the hands of a clock form at 3:30?

- **A)** 60 degrees
- **B)** 75 degrees
- **C)** 105 degrees
- **D)** 90 degrees

**L14.** Which number does not belong: 121, 144, 169, 200?

- **A)** 169
- **B)** 121
- **C)** 144
- **D)** 200

**L15.** In a race, you overtake the person in second place. Which place are you in now?

- **A)** First
- **B)** Last
- **C)** Third
- **D)** Second

#### Key for Set L

| No. | Answer | Text | Why |
|---|---|---|---|
| L1 | **B** | 42 | The differences are 4, 6, 8, 10, 12. Or n × (n + 1) |
| L2 | **D** | 65 | Double and subtract 1 |
| L3 | **A** | 10 | Alternately +3 and −2 |
| L4 | **D** | U | The distances are 2, 3, 4, 5, 6 |
| L5 | **C** | EPH | Each letter moves on by one |
| L6 | **B** | 11 | Add the positions in the alphabet: 2 + 5 + 4 |
| L7 | **C** | Uncle | The only daughter of A's mother is A's sister. B is the sister's child |
| L8 | **B** | 5 km | Right-angled triangle: 9 + 16 = 25 |
| L9 | **A** | East | North → east → south → east |
| L10 | **A** | None of these statements | Draw circles: the runners can overlap with the doctors, but do not have to |
| L11 | **B** | S | For R, only seat 4 remains, so S gets seat 1 |
| L12 | **A** | Friday | 31 + 29 = 60 days later. 60 divided by 7 leaves 4 |
| L13 | **B** | 75 degrees | Minute hand 180, hour hand 105 (it has moved on by half an hour) |
| L14 | **D** | 200 | The others are squares of 11, 12 and 13 |
| L15 | **D** | Second | You take over **their** place |

**Your points**: ____ of 15

### 8.5 Rules for the Verbal Part

| Topic | Rule | Example |
|---|---|---|
| Each, every, nobody | Singular | *Every file **has** a name* |
| Neither … nor, either … or | The verb follows the nearer noun | *Neither the test nor the logs **show** it* |
| Since / for | Point in time / duration | *since Monday, for two weeks* |
| Condition 1 | if + present, will | *If it fails, we **will** retry* |
| Condition 2 | if + past, would | *If it failed, we **would** retry* |
| Condition 3 | if + had done, would have done | *If it **had failed**, we **would have** retried* |
| No plural | information, software, advice, feedback, equipment | *a piece of advice* |
| Fewer / less | Countable / not countable | *fewer errors, less time* |
| Fixed prepositions | depend on, consist of, responsible for, interested in, different from | |
| Its / it's | Possession / *it is* | *the server and **its** port* |

**Reading a text**: first the questions, then the text. The correct answer is usually written there **in other words**. Answers with *always*, *never* and *only* are usually wrong. What is true in reality but is not in the text is wrong, too.

### 8.6 Set W: Verbal

**13 questions, 12 minutes.** The last two refer to this text:

> *Many hospitals still print consent forms, let patients sign them, and scan them afterwards. This takes only a few minutes per form, but the scans often end up in the wrong record or cannot be read. Electronic signing removes these steps. However, it does not remove the conversation: the patient must still understand what they agree to. Projects that only counted the minutes saved were therefore often disappointed. Those that asked first which errors should disappear were more satisfied.*

**W1.** Each of the reports ____ been checked.

- **A)** have
- **B)** has
- **C)** are
- **D)** were

**W2.** Neither the doctor nor the nurses ____ available.

- **A)** was
- **B)** is
- **C)** were
- **D)** has

**W3.** If I ____ about the outage, I would have called you.

- **A)** would know
- **B)** knew
- **C)** have known
- **D)** had known

**W4.** They have worked on this project ____ 2021.

- **A)** since
- **B)** from
- **C)** for
- **D)** during

**W5.** The module depends ____ the database.

- **A)** on
- **B)** from
- **C)** to
- **D)** of

**W6.** The change will ____ all users.

- **A)** affection
- **B)** effects
- **C)** effect
- **D)** affect

**W7.** Which word means the same as **reliable**?

- **A)** recent
- **B)** expensive
- **C)** flexible
- **D)** dependable

**W8.** What is the opposite of **temporary**?

- **A)** permanent
- **B)** sudden
- **C)** short
- **D)** modern

**W9.** Which sentence is correct?

- **A)** The information you sent is helpful.
- **B)** The informations you sent is helpful.
- **C)** The informations you sent are helpful.
- **D)** The information you sent are helpful.

**W10.** "The nurse signs the form." – What is the passive?

- **A)** The form is being signed by the nurse.
- **B)** The form was signed by the nurse.
- **C)** The form has signed the nurse.
- **D)** The form is signed by the nurse.

**W11.** Put into order: (P) Then the build failed. (Q) A developer pushed a change in the morning. (R) After the correction, the release went out in the evening. (S) The team found the reason within an hour.

- **A)** Q S P R
- **B)** Q P S R
- **C)** Q P R S
- **D)** P Q S R

**W12.** *(Text)* What is the main statement?

- **A)** Electronic signing replaces the conversation with the patient
- **B)** Printing is faster than electronic signing
- **C)** Electronic signing helps most if the goal is fewer errors
- **D)** Hospitals should not scan forms

**W13.** *(Text)* Why were some projects disappointed?

- **A)** The devices were too expensive
- **B)** They only looked at the time saved
- **C)** Patients refused to sign
- **D)** The forms were too long

#### Key for Set W

| No. | Answer | Text | Why |
|---|---|---|---|
| W1 | **B** | has | "Each" is singular |
| W2 | **C** | were | The verb follows the nearer noun: nurses |
| W3 | **D** | had known | Third conditional: *had* + participle, *would have* + participle |
| W4 | **A** | since | *Since* + point in time, *for* + duration |
| W5 | **A** | on | Always "depend **on**" |
| W6 | **D** | affect | *Affect* is the verb, *effect* usually the noun |
| W7 | **D** | dependable | A system that you can depend on |
| W8 | **A** | permanent | A *temporary* solution is meant to be replaced later. A *permanent* one stays |
| W9 | **A** | The information you sent is helpful. | *Information* has no plural. The same applies to *software*, *advice* and *feedback* |
| W10 | **D** | The form is signed by the nurse. | The tense stays the same |
| W11 | **B** | Q P S R | Look for the sentence without a reference to something earlier. "Then" and "the reason" need a predecessor |
| W12 | **C** | Electronic signing helps most if the goal is fewer errors | The last two sentences compare the two kinds of projects |
| W13 | **B** | They only looked at the time saved | It is stated literally. Only answer with what is in the text |

**Your points**: ____ of 13

---

## 9. Coding Tasks

In contrast to the tasks in Day 19 and Day 20, you write a **complete program** here: it reads from the standard input and prints exactly what is required. A missing line break or an additional "Result: " is enough for zero points.

### Before You Start: Six Things

**1. The frame.** You must be able to write it without thinking. The class is usually called `Main` (or `Solution`, look at the example):

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        // read, calculate, print
    }
}
```

**2. The trap with `Scanner`.** `nextInt` leaves the line break behind, so the following `nextLine` returns an empty text:

```java
var in = new Scanner("3\nAsha Rao\n");
int n = in.nextInt();
System.out.println("[" + in.nextLine() + "] then [" + in.nextLine() + "]");
```
**Output**:
```
[] then [Asha Rao]
```

Solution: one additional `in.nextLine()` after the number.

**3. Fast reading and printing.** From about 100,000 values on, `Scanner` can be too slow. The second place where time is lost is printing line by line:

```java
String data = "123456 ".repeat(500_000);
long t0 = System.nanoTime();
long a = 0; var slow = new Scanner(data); while (slow.hasNextInt()) a += slow.nextInt();
long t1 = System.nanoTime();
long b = 0; var fast = new StringTokenizer(data); while (fast.hasMoreTokens()) b += Integer.parseInt(fast.nextToken());
long t2 = System.nanoTime();
System.out.println("same sum: " + (a == b) + ", StringTokenizer at least twice as fast: " + (t1 - t0 > 2 * (t2 - t1)));
```
**Output**:
```
same sum: true, StringTokenizer at least twice as fast: true
```

**4. The limits tell you the algorithm.** As a rule of thumb, about 10⁸ simple steps fit into one second:

| n up to | Allowed | Typical |
|---|---|---|
| 20 | O(2ⁿ) | Try everything |
| 500 | O(n³) | Three loops |
| 5,000 | O(n²) | All pairs, simple DP |
| 200,000 | O(n log n) | Sorting, `TreeMap`, heap |
| 10,000,000 | O(n) | Window, counting, two pointers |

**5. `int` or `long`?** If the values go up to 10⁹, two of them already do not fit into an `int`. Use `long` for sums and products.

**6. Partial points.** Most platforms count each hidden test individually. A slow but correct solution gets part of the points. So: **first something that works**, then something faster.

**Before you submit**, go through this list: smallest input (0 or 1 element) · all the same · negative · largest number · nothing found · already sorted or reversed.

### 9.1 Task 🟢: The Second Largest Value (8 Minutes)

Print the second largest **different** value, or `-1` if there is none.

**Input**: `n`, then `n` numbers  
**Limits**: 1 ≤ n ≤ 100,000, values from −10⁹ to 10⁹

```
Input              Output
5                  7
7 3 9 9 4
```

⏱️ *Stop here and solve it first.*

**Idea**: Go through once and remember the two largest. Sorting works too, but it costs O(n log n) and duplicates still need care.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        Long first = null, second = null;                         // null = not there yet
        for (int i = 0; i < n; i++) {
            long x = in.nextLong();
            if (first == null || x > first) { second = first; first = x; }
            else if (x < first && (second == null || x > second)) second = x;
        }
        System.out.println(second == null ? -1 : second);
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `3 ⏎ 5 5 5` | `-1` | Only equal values |
| `1 ⏎ 4` | `-1` | A single value |
| `3 ⏎ -5 -2 -9` | `-5` | Negative numbers: starting with 0 would be wrong |
| `2 ⏎ -1000000000 1000000000` | `-1000000000` | The limits |

**Cost**: O(n) time, O(1) memory.

⚠️ **Where points are lost**: starting with `first = 0`, and `>=` instead of `>`, which counts duplicates as second place.

### 9.2 Task 🟢: The First Character That Occurs Once (8 Minutes)

Print the first character that occurs exactly once in the line, or `NONE`. Spaces do not count.

**Input**: one line  
**Limits**: up to 100,000 characters, may be empty

```
Input              Output
see patients       p
```

⏱️ *Stop here and solve it first.*

**Idea**: Count first, then go through the text a second time in the same order.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        String line = in.hasNextLine() ? in.nextLine() : "";
        Map<Character, Integer> count = new HashMap<>();
        for (char c : line.toCharArray()) count.merge(c, 1, Integer::sum);
        for (char c : line.toCharArray()) {
            if (c != ' ' && count.get(c) == 1) { System.out.println(c); return; }
        }
        System.out.println("NONE");
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `aabb` | `NONE` | Nobody is alone |
| *(empty)* | `NONE` | An empty line |
| `Aa` | `A` | Capital and small letters are different |
| `a b a` | `b` | Spaces inside |

**Cost**: O(n) time. The map has only as many entries as there are different characters.

⚠️ **Where points are lost**: `next()` instead of `nextLine()` reads only the first word. And nested loops with `indexOf` are O(n²).

### 9.3 Task 🟡: Check Many Bracket Lines (12 Minutes)

For each line, print `YES` if the brackets `()[]{}` are closed correctly, otherwise `NO`. The number of lines is **not** given.

**Input**: lines until the end of the input  
**Limits**: up to 1,000 lines with 10,000 characters each

```
Input              Output
{[()]}             YES
([)]               NO
((                 NO
```

⏱️ *Stop here and solve it first.*

**Idea**: An opening bracket puts its partner on the stack. A closing one must be exactly the one on top.

```java
import java.io.*;
import java.util.*;

public class Main {
    static boolean valid(String s) {
        Deque<Character> open = new ArrayDeque<>();
        for (char c : s.toCharArray()) {
            switch (c) {
                case '(' -> open.push(')');
                case '[' -> open.push(']');
                case '{' -> open.push('}');
                case ')', ']', '}' -> { if (open.isEmpty() || open.pop() != c) return false; }
                default -> { }                                    // other characters are ignored
            }
        }
        return open.isEmpty();                                    // nothing may be left
    }
    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        StringBuilder out = new StringBuilder();
        for (String line; (line = in.readLine()) != null; ) out.append(valid(line) ? "YES" : "NO").append('\n');
        System.out.print(out);
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `)` | `NO` | Closing without opening: the stack is empty |
| `a(b)c` | `YES` | Other characters |
| `() ⏎  ⏎ []` | `YES ⏎ YES ⏎ YES` | An empty line in the middle is valid |

**Cost**: O(length) per line.

⚠️ **Where points are lost**: stopping at an empty line, forgetting `isEmpty()` before `pop()`, and returning `true` although something is still open.

### 9.4 Task 🟡: Count the Pairs With a Given Sum (12 Minutes)

How many pairs of positions `i < j` have the sum `k`?

**Input**: `n k`, then `n` numbers  
**Limits**: 1 ≤ n ≤ 200,000

```
Input              Output
5 6                4
1 5 3 3 3
```

⏱️ *Stop here and solve it first.*

**Idea**: For each number, ask how often its partner `k − x` has **already** occurred. Then put the number itself into the map.

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws IOException {
        StreamTokenizer in = new StreamTokenizer(new BufferedReader(new InputStreamReader(System.in)));
        in.nextToken(); int n = (int) in.nval;
        in.nextToken(); long k = (long) in.nval;
        Map<Long, Integer> seen = new HashMap<>();
        long pairs = 0;                                           // can be larger than int
        for (int i = 0; i < n; i++) {
            in.nextToken(); long x = (long) in.nval;
            pairs += seen.getOrDefault(k - x, 0);
            seen.merge(x, 1, Integer::sum);
        }
        System.out.println(pairs);
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `1 2 ⏎ 1` | `0` | One number is not a pair with itself |
| `4 0 ⏎ 0 0 0 0` | `6` | All equal: 4 × 3 / 2 |
| `3 -3 ⏎ -1 -2 5` | `1` | Negative numbers |
| `100000 2 ⏎ 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 …` | `4999950000` | 100,000 ones: does not fit into an `int` |

**Cost**: O(n) time, O(n) memory. Two nested loops would need 20 billion steps for 200,000 numbers.

⚠️ **Where points are lost**: `int` for the result, and putting the number into the map **before** asking.

### 9.5 Task 🟡: Turn a Grid by 90 Degrees (12 Minutes)

Print the grid turned to the right by 90 degrees.

**Input**: `rows columns`, then the rows  
**Limits**: 1 ≤ rows, columns ≤ 500

```
Input              Output
2 3                4 1
1 2 3              5 2
4 5 6              6 3
```

⏱️ *Stop here and solve it first.*

**Idea**: The new row `r` consists of the old column `r`, read from bottom to top. The result has the sizes swapped.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int rows = in.nextInt(), cols = in.nextInt();
        int[][] a = new int[rows][cols];
        for (int[] row : a) for (int c = 0; c < cols; c++) row[c] = in.nextInt();

        StringBuilder out = new StringBuilder();
        for (int c = 0; c < cols; c++) {
            for (int r = rows - 1; r >= 0; r--) out.append(a[r][c]).append(r > 0 ? " " : "\n");
        }
        System.out.print(out);
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `1 1 ⏎ 7` | `7` | The smallest grid |
| `1 3 ⏎ 1 2 3` | `1 ⏎ 2 ⏎ 3` | A row becomes a column |
| `3 1 ⏎ 1 ⏎ 2 ⏎ 3` | `3 2 1` | A column becomes a row |

**Cost**: O(rows × columns).

⚠️ **Where points are lost**: assuming that the grid is square, and printing with `System.out.print` 250,000 times.

### 9.6 Task 🟡: The Most Frequent Words (15 Minutes)

Print the `k` most frequent words with their number. With the same number, in alphabetical order. Capital letters do not matter.

**Input**: `k`, then the text over several lines  
**Limits**: up to 100,000 words

```
Input              Output
2                  icu 3
ICU er icu         er 2
op ER icu
```

⏱️ *Stop here and solve it first.*

**Idea**: Count in a map, sort the entries by two criteria, take `k`.

```java
import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int k = in.nextInt();
        Map<String, Integer> count = new HashMap<>();
        while (in.hasNext()) count.merge(in.next().toLowerCase(), 1, Integer::sum);

        System.out.println(count.entrySet().stream()
                .sorted(Map.Entry.<String, Integer>comparingByValue(Comparator.reverseOrder())
                        .thenComparing(Map.Entry.comparingByKey()))
                .limit(k)
                .map(e -> e.getKey() + " " + e.getValue())
                .collect(Collectors.joining("\n")));
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `5 ⏎ b a` | `a 1 ⏎ b 1` | `k` is larger than the number of words; equal numbers |
| `1` | *(empty)* | No words at all |
| `3 ⏎ A a B b C` | `a 2 ⏎ b 2 ⏎ c 1` | Capital and small letters |

**Cost**: O(n + w log w) with `w` different words.

⚠️ **Where points are lost**: the second criterion. Exactly this case is always among the hidden tests.

### 9.7 Task 🟡: How Many Beds Are Needed? (15 Minutes)

Each patient has an arrival and a departure hour. A bed is free again in the hour of departure. How many beds are needed at least?

**Input**: `n`, then `n` lines `from to`  
**Limits**: 1 ≤ n ≤ 100,000, from < to

```
Input              Output
3                  2
8 12
9 11
11 14
```

⏱️ *Stop here and solve it first.*

**Idea**: Turn each stay into two events: +1 at arrival, −1 at departure. Sort them and count along. At the same hour, departures come first.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        List<int[]> events = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            events.add(new int[]{in.nextInt(), 1});
            events.add(new int[]{in.nextInt(), -1});
        }
        events.sort(Comparator.<int[]>comparingInt(e -> e[0]).thenComparingInt(e -> e[1]));    // -1 before +1

        int now = 0, most = 0;
        for (int[] e : events) { now += e[1]; most = Math.max(most, now); }
        System.out.println(most);
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `2 ⏎ 8 10 ⏎ 10 12` | `1` | Departure and arrival in the same hour |
| `3 ⏎ 1 9 ⏎ 2 8 ⏎ 3 7` | `3` | All at the same time |
| `1 ⏎ 5 6` | `1` | One patient |

**Cost**: O(n log n) because of the sorting.

⚠️ **Where points are lost**: the rule for the same hour. Read it twice in the text: "is free again" decides whether the answer is 1 or 2.

### 9.8 Task 🟢: The Best k Days in a Row (10 Minutes)

Find the largest sum of `k` neighbouring values.

**Input**: `n k`, then `n` numbers  
**Limits**: 1 ≤ k ≤ n ≤ 200,000, values from −10⁹ to 10⁹

```
Input              Output
6 3                9
2 1 5 1 3 2
```

⏱️ *Stop here and solve it first.*

**Idea**: A window of the fixed size `k`: add the new value and subtract the one that drops out.

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer t = new StringTokenizer(in.readLine());
        int n = Integer.parseInt(t.nextToken()), k = Integer.parseInt(t.nextToken());
        t = new StringTokenizer(in.readLine());
        int[] a = new int[n];
        long sum = 0, best = Long.MIN_VALUE;
        for (int i = 0; i < n; i++) {
            a[i] = Integer.parseInt(t.nextToken());
            sum += a[i];
            if (i >= k) sum -= a[i - k];
            if (i >= k - 1) best = Math.max(best, sum);
        }
        System.out.println(best);
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `3 2 ⏎ -4 -2 -7` | `-6` | Everything negative: a start with 0 would be wrong |
| `3 3 ⏎ 1000000000 1000000000 1000000000` | `3000000000` | Larger than an `int` |
| `1 1 ⏎ 5` | `5` | The smallest input |

**Cost**: O(n), no matter how large `k` is.

⚠️ **Where points are lost**: `int` for the sum, and calculating each window from scratch: O(n · k) runs into the time limit.

### 9.9 Task 🟡: Count the Infected Areas (18 Minutes)

A ward plan consists of `1` (infected) and `0`. Neighbours are up, down, left and right. How many connected infected areas are there?

**Input**: `rows columns`, then the rows without spaces  
**Limits**: up to 1,000 × 1,000

```
Input              Output
3 4                2
1100
0010
0011
```

⏱️ *Stop here and solve it first.*

**Idea**: Every `1` that you find begins a new area. Then delete the whole area, so that it is not counted again. With a queue of our own instead of recursion, because an area of a million fields would cause a `StackOverflowError`.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int rows = in.nextInt(), cols = in.nextInt();
        char[][] g = new char[rows][];
        for (int r = 0; r < rows; r++) g[r] = in.next().toCharArray();

        int areas = 0;
        int[] dr = {1, -1, 0, 0}, dc = {0, 0, 1, -1};
        Deque<int[]> queue = new ArrayDeque<>();
        for (int r = 0; r < rows; r++) for (int c = 0; c < cols; c++) {
            if (g[r][c] != '1') continue;
            areas++;
            g[r][c] = '0'; queue.add(new int[]{r, c});            // mark when adding, not when taking out
            while (!queue.isEmpty()) {
                int[] p = queue.poll();
                for (int d = 0; d < 4; d++) {
                    int y = p[0] + dr[d], x = p[1] + dc[d];
                    if (y >= 0 && y < rows && x >= 0 && x < cols && g[y][x] == '1') {
                        g[y][x] = '0'; queue.add(new int[]{y, x});
                    }
                }
            }
        }
        System.out.println(areas);
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `2 2 ⏎ 10 ⏎ 01` | `2` | Diagonal does not count as a neighbour |
| `1 3 ⏎ 000` | `0` | Nothing infected |
| `1 1 ⏎ 1` | `1` | One field |
| `1000 1000 ⏎ 111111111111111111111111111111 …` | `1` | A million fields: recursion would crash |

**Cost**: O(rows × columns).

⚠️ **Where points are lost**: rows and columns swapped, recursion on large grids, marking too late.

### 9.10 Task 🔴: The Fewest Notes (20 Minutes)

You have unlimited notes of the given values. What is the smallest number of notes for the amount? `-1` if it is impossible.

**Input**: `n amount`, then `n` values  
**Limits**: n ≤ 50, amount ≤ 100,000

```
Input              Output
3 6                2
1 3 4
```

⏱️ *Stop here and solve it first.*

**Idea**: "Always take the largest" fails: with 1, 3, 4 and the amount 6, it takes 4 + 1 + 1, but 3 + 3 is better. So calculate the best number for **every** amount from 1 upwards.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt(), amount = in.nextInt();
        int[] notes = new int[n];
        for (int i = 0; i < n; i++) notes[i] = in.nextInt();

        int impossible = amount + 1;                              // more than any real answer
        int[] best = new int[amount + 1];
        Arrays.fill(best, impossible);
        best[0] = 0;
        for (int a = 1; a <= amount; a++)
            for (int v : notes)
                if (v <= a) best[a] = Math.min(best[a], best[a - v] + 1);
        System.out.println(best[amount] == impossible ? -1 : best[amount]);
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `1 3 ⏎ 2` | `-1` | Impossible |
| `2 0 ⏎ 1 5` | `0` | Amount 0 |
| `3 100000 ⏎ 100 200 500` | `200` | The limit |
| `2 7 ⏎ 5 10` | `-1` | Notes larger than the amount |

**Cost**: O(n × amount) time, O(amount) memory.

⚠️ **Where points are lost**: the greedy solution passes the example tests of many platforms and fails in the hidden ones. And `Integer.MAX_VALUE` as a start value overflows with `+ 1`.

---

## 10. A Complete Mock Assessment

**75 minutes, 100 points.** Set a timer, put the phone away, use no IDE for the questions and no search. For the coding tasks, a simple editor and `java Main.java < input.txt` are allowed.

| Part | Content | Time | Points |
|---|---|---|---|
| 1 | 20 questions | 25 min | 40 (2 each, no penalty) |
| 2 | Coding task 1 | 15 min | 20 (5 per test) |
| 2 | Coding task 2 | 30 min | 40 (10 per test) |
| – | Reserve | 5 min | |

### Part 1: Questions

The SQL questions refer to the tables `emp` and `dept` from section 6.

**M1.** What is printed?

```java
int i = 2;
int r = ++i + i++;
System.out.println(r);
```

- **A)** `4`
- **B)** `6`
- **C)** `7`
- **D)** `5`

**M2.** What is printed?

```java
String a = "bed", b = "bed", c = new String("bed");
System.out.println((a == b) + " " + a.equals(c) + " " + (a == c));
```

- **A)** `true true true`
- **B)** `true true false`
- **C)** `false true true`
- **D)** `true false false`

**M3.** What is printed?

```java
class Pa { void hi() { System.out.println("parent"); } }
class Ch extends Pa { @Override void hi() { System.out.println("child"); } }
Pa p = new Ch();
p.hi();
```

- **A)** `child`
- **B)** `child parent`
- **C)** `parent child`
- **D)** `parent`

**M4.** Which statement is **wrong**?

- **A)** An abstract class can be `final`
- **B)** A `static` method cannot use `this`
- **C)** A constructor can be `private`
- **D)** A `final` method cannot be overridden

**M5.** What is printed?

```java
System.out.println(new LinkedHashSet<>(List.of("c", "a", "b", "a")));
```

- **A)** `[a, c, b]`
- **B)** `[c, a, b, a]`
- **C)** `[c, a, b]`
- **D)** `[a, b, c]`

**M6.** You override `equals` but not `hashCode`. What goes wrong first?

- **A)** The code does not compile
- **B)** `equals` is ignored in an `ArrayList`
- **C)** `toString` changes
- **D)** A `HashSet` can contain "equal" objects twice

**M7.** What is printed?

```java
try {
    try { throw new IllegalStateException(); }
    finally { System.out.print("finally "); }
} catch (IllegalStateException e) { System.out.println("caught"); }
```

- **A)** `finally`
- **B)** `finally caught`
- **C)** `caught`
- **D)** `caught finally`

**M8.** Ten threads increase a normal `int` 1,000 times each. What is the result?

- **A)** An exception
- **B)** At most 10,000, often less
- **C)** Always 10,000
- **D)** Always 1,000

**M9.** What is printed?

```java
System.out.println(Stream.of(3, 4, 5, 2).filter(n -> n % 2 == 0).max(Integer::compare).get());
```

- **A)** `2`
- **B)** `10`
- **C)** `3`
- **D)** `4`

**M10.** What is printed?

```java
System.out.println(Stream.of("Asha", "Ravi", "Mia").filter(s -> s.endsWith("a")).collect(Collectors.joining("-")));
```

- **A)** `[Asha-Mia]`
- **B)** `Asha,Mia`
- **C)** `Asha-Ravi-Mia`
- **D)** `Asha-Mia`

**M11.** Where should a Spring service get its repository from?

- **A)** From `ApplicationContext.getBean` in every method
- **B)** From `new PatientRepository()`
- **C)** From the constructor
- **D)** From a `static` field

**M12.** A client sends invalid data. Which status code fits?

- **A)** 500
- **B)** 404
- **C)** 400
- **D)** 401

**M13.** What is the result?

```sql
SELECT COUNT(DISTINCT dept_id) FROM emp;
```

- **A)** `3`
- **B)** `4`
- **C)** `1`
- **D)** `2`

**M14.** What is the result?

```sql
SELECT d.name FROM dept d LEFT JOIN emp e ON e.dept_id = d.id WHERE e.id IS NULL;
```

- **A)** `IT`
- **B)** `HR`
- **C)** `Finance`
- **D)** `Finance HR`

**M15.** Which clause filters **groups**?

- **A)** `DISTINCT`
- **B)** `ORDER BY`
- **C)** `HAVING`
- **D)** `WHERE`

**M16.** What is the result?

```sql
SELECT 'Asha', total FROM (SELECT id, SUM(salary) OVER (ORDER BY id) AS total FROM emp) x WHERE id = 2;
```

- **A)** `Asha 1600`
- **B)** `NULL 1600`
- **C)** `Asha 900`
- **D)** `Ravi 1600`

**M17.** A machine makes 120 parts in 5 hours. How many in 8 hours?

- **A)** 192
- **B)** 200
- **C)** 160
- **D)** 180

**M18.** A price of 250 is increased by 12 %. What is the new price?

- **A)** 300
- **B)** 280
- **C)** 262
- **D)** 275

**M19.** 5, 11, 23, 47, ?

- **A)** 94
- **B)** 90
- **C)** 95
- **D)** 71

**M20.** Everybody in the team speaks English. Some of them speak French. What follows for certain?

- **A)** Nobody speaks only English
- **B)** Most of them speak French
- **C)** Some people who speak French speak English
- **D)** Everybody who speaks English speaks French

### Part 2: Coding

#### Task 1 🟢: The Smallest Free Bed Number (10 Minutes)

Beds are numbered from 1. Print the smallest number that is not in the list.

**Input**: `n`, then `n` bed numbers  
**Limits**: 0 ≤ n ≤ 100,000

```
Input              Output
4                  3
1 2 4 2
```

#### Task 2 🟡: Join the Visiting Hours (20 Minutes)

Visits that overlap or touch are combined into one. Print the result, sorted by start.

**Input**: `n`, then `n` lines `from to`  
**Limits**: 1 ≤ n ≤ 100,000

```
Input              Output
4                  8 12
8 10               14 15
14 15
9 11
11 12
```

---

> [!CAUTION]
> **Time is up?** Only now scroll on.

---

### Solutions

| No. | Answer | Text | Why |
|---|---|---|---|
| M1 | **B** | `6` | `++i` makes 3, `i++` gives 3 and only then becomes 4 |
| M2 | **B** | `true true false` | Same pool object, same content, but `new` gives a new object |
| M3 | **A** | `child` | The object decides, not the variable |
| M4 | **A** | An abstract class can be `final` | `abstract` needs a subclass, `final` forbids it |
| M5 | **C** | `[c, a, b]` | No duplicates, but the order of insertion |
| M6 | **D** | A `HashSet` can contain "equal" objects twice | The set looks in the wrong bucket |
| M7 | **B** | `finally caught` | The inner `finally` runs before the outer `catch` |
| M8 | **B** | At most 10,000, often less | Updates get lost. Use `AtomicInteger` or a lock |
| M9 | **D** | `4` | Only the even numbers are left, and the largest is taken |
| M10 | **D** | `Asha-Mia` | Filter, then join |
| M11 | **C** | From the constructor | The field can then be `final`, and tests need no Spring |
| M12 | **C** | 400 | 401: not logged in. 500: our own fault |
| M13 | **D** | `2` | Two departments have employees |
| M14 | **C** | `Finance` | The department without a partner |
| M15 | **C** | `HAVING` | `WHERE` filters rows before the grouping |
| M16 | **A** | `Asha 1600` | A running total: 900 + 700. With the same salary, the ID decides |
| M17 | **A** | 192 | 24 per hour |
| M18 | **B** | 280 | 12 % of 250 is 30 |
| M19 | **C** | 95 | Double and add 1 |
| M20 | **C** | Some people who speak French speak English | These "some" belong to the team, so they speak English |

#### Solution for Task 1

**Idea**: Put all numbers into a set and count up from 1. After at most n + 1 steps, there is a gap.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        Set<Integer> taken = new HashSet<>();
        for (int i = 0; i < n; i++) taken.add(in.nextInt());
        int bed = 1;
        while (taken.contains(bed)) bed++;
        System.out.println(bed);
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `0` | `1` | No bed is taken |
| `3 ⏎ 1 2 3` | `4` | No gap: the next one after the end |
| `2 ⏎ 7 9` | `1` | The 1 is already free |

**Cost**: O(n).

⚠️ **Where points are lost**: `contains` on a list instead of a set: O(n²).

#### Solution for Task 2

**Idea**: Sort by start. If the next visit begins before the end of the current one, extend it. Otherwise, a new one begins.

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        int[][] v = new int[n][2];
        for (int[] x : v) { x[0] = in.nextInt(); x[1] = in.nextInt(); }
        Arrays.sort(v, Comparator.comparingInt(x -> x[0]));

        StringBuilder out = new StringBuilder();
        int from = v[0][0], to = v[0][1];
        for (int[] x : v) {
            if (x[0] <= to) to = Math.max(to, x[1]);              // max: the next one may be completely inside
            else { out.append(from + " " + to + "\n"); from = x[0]; to = x[1]; }
        }
        out.append(from + " " + to);                              // do not forget the last one
        System.out.println(out);
    }
}
```

**Hidden tests** (all were run):

| Input | Output | What is tested |
|---|---|---|
| `2 ⏎ 1 10 ⏎ 2 3` | `1 10` | One is completely inside the other |
| `1 ⏎ 5 6` | `5 6` | A single visit |
| `3 ⏎ 5 6 ⏎ 3 4 ⏎ 1 2` | `1 2 ⏎ 3 4 ⏎ 5 6` | Not sorted, nothing to join |

**Cost**: O(n log n).

⚠️ **Where points are lost**: `to = x[1]` without `max`, and the forgotten last one.

---

## 11. Evaluation

| Points of 100 | Meaning | Next step |
|---|---|---|
| 80–100 | Safe for most limits | Only repeat what was wrong |
| 60–79 | Good chances, depends on the limit | Work on the weakest part, then a second attempt after a week |
| 40–59 | Too risky | Two hours each for the weakest two topics, daily practice |
| Below 40 | Basics are missing or the time was the problem | Finish Weeks 1 and 2 first |

The limits are different in each company and are usually not published. The table is a rule of thumb for practising and not a promise.

**Why was it wrong?** That matters more than the number:

| Cause | How you recognise it | Remedy |
|---|---|---|
| **K** – not known | You had no idea | Read the section in the day file |
| **R** – read too fast | "Oh, there is no `break`!" | Follow the four steps in 2.3 |
| **T** – no time | You would have managed it afterwards | Set a limit per question, practise skipping |
| **C** – careless mistake | Calculation, letter mixed up | Write down intermediate results |

**Where to repeat it:**

| Set | Topic | File |
|---|---|---|
| A | Types, OOP, constructors, strings | Day 1, Day 2 |
| B | Exceptions, collections, threads | Day 3, Day 4, Day 5, Day 6, Day 7 |
| C | Lambdas, streams, `Optional`, dates | Day 8, Day 9, Day 10 |
| C | Spring, JPA, REST | Day 13, Day 14, Day 15, Day 16 |
| D | SQL | Day 11, Day 12 |
| E | Output | Category F in each day file |
| Coding | Arrays, strings, stack, DP | Day 19, Day 20, Day 22 |
| W | Clear language | Day 23 (section 1.7) |

**A plan for one week** before a test, one hour per day:

| Day | Content |
|---|---|
| 1 | Set A and Set E, note the causes |
| 2 | Set B and Set C |
| 3 | Set D, plus write three queries by hand |
| 4 | 8.1, Set Q |
| 5 | Set L and Set W, one coding task |
| 6 | Three coding tasks with a timer |
| 7 | The complete mock assessment (section 10) |

| My result | Sets A–E | Set Q | Set L | Set W | Mock |
|---|---|---|---|---|---|
| First attempt | ____ / 90 | ____ / 28 | ____ / 15 | ____ / 13 | ____ / 100 |
| Second attempt | ____ / 90 | ____ / 28 | ____ / 15 | ____ / 13 | ____ / 100 |

---

## 12. Common Mistakes & Anti-Patterns

### Mistake 1: Spending Five Minutes on One Question

Each question has the same number of points. ✅ After one minute, mark it and go on. Three easy ones are worth more than one difficult one.

### Mistake 2: Not Reading "Which Is **Not** Correct?"

Under pressure, the eye skips the small word. ✅ Read the last line of the question twice, and say the task in your own words: "I'm looking for the wrong one."

### Mistake 3: Calculating Before Checking Whether It Compiles

```java
final int n = 1;
n++;
System.out.println(n);
```

You calculate 2, and the answer is "Compile error". ✅ First the compiler, then exceptions, then values.

### Mistake 4: Printing More Than Required

```java
int sum = 42;
System.out.println("The sum is " + sum);      // ❌ 0 points
System.out.println(sum);                      // ✅
```
**Output**:
```
The sum is 42
42
```

✅ Compare your output with the example character by character. Remove every debug output.

### Mistake 5: Only Testing the Example

The example is the friendly case. ✅ Spend two minutes on your own tests: one element, all equal, negative, largest number.

### Mistake 6: `int` Overflow

```java
int[] bills = {2_000_000_000, 2_000_000_000};
int wrong = 0; long right = 0;
for (int b : bills) { wrong += b; right += b; }
System.out.println(wrong + " / " + right);
```
**Output**:
```
-294967296 / 4000000000
```

✅ For sums, use `long`, always.

### Mistake 7: Optimising First

After 25 minutes, there is a clever idea and no running program. ✅ First the simple solution, submit it, take the partial points, then improve it.

### Mistake 8: Leaving Questions Empty Without a Penalty

An empty answer has 0 % chance, a guessed one 25 %. ✅ In the last minute, fill in everything. If there is a penalty: exclude first, see 2.2.

### Mistake 9: Preparing Only for Java

Many people fail because of percentages and number series, not because of `HashMap`. ✅ Look at the invitation. If there is an aptitude part, half of the practice time belongs to it.

### Mistake 10: Learning Answers by Heart

The questions in the test are different. ✅ After each wrong answer, change the code a little and predict again: another number, another order, `final` added. Only then have you understood the rule.

---

## 13. Interview Questions & Answers

Short questions about the test itself, and those details that multiple-choice questions like to ask about. They are new and do not repeat the sets.

### Category A: The Assessment Itself (10 Questions)

---

**Q1 🟢: What is the purpose of an online assessment?**

**Answer**: It is a filter before the interviews. It checks basic knowledge and basic programming with little effort. It does not say whether somebody is a good developer. That is what the following rounds are for.

---

**Q2 🟢: What do you do in the first two minutes?**

**Answer**: I read the instructions: number of parts, time per part, penalty for wrong answers, going back possible or not. Then I calculate the time per question. For coding, I read all tasks and start with the easiest one.

---

**Q3 🟡: When is guessing worth it?**

**Answer**: Without a penalty, always. With a penalty of a quarter of a point and four answers, even blind guessing is slightly positive: 0.25 − 0.75 × 0.25 = 0.06. With a third, it is exactly zero, and as soon as I can exclude one answer, it is worth it.

---

**Q4 🟡: How do you exclude wrong answers quickly?**

**Answer**: I look for a detail that cannot be right: the wrong format (`1` instead of `1.0`), a wrong sign, a wrong size. With calculations, I estimate. With statements, I am careful with *always*, *never* and *only*. Often two answers differ in one small thing, and the question is exactly about that.

---

**Q5 🟡: The coding task is unclear. What do you do?**

**Answer**: I cannot ask anybody, so I work with the examples: I calculate them by hand and check my understanding. Then I look at the limits: do they allow empty input or negative numbers? If it is still open, I choose the most natural interpretation and note it in a comment.

---

**Q6 🟡: You cannot solve a task completely. Do you submit anyway?**

**Answer**: Yes. Most platforms give points per hidden test. A simple solution with two loops often passes the small tests. I submit it, and only then try to make it faster. An unfinished clever solution is worth nothing.

---

**Q7 🟡: Three of ten hidden tests fail, and you do not see them. How do you proceed?**

**Answer**: I follow the message. "Time limit" means: the algorithm is too slow, look at the limits. "Wrong answer" means: overflow, equal values, negative numbers, empty input, format. "Runtime error" means: index, `null`, division by zero, recursion too deep. I test these cases myself, one after another.

---

**Q8 🟡: Are you allowed to use your own IDE?**

**Answer**: It depends on the test. Some forbid leaving the browser window. So I practise in a simple editor without completion. I should know the most important imports, `Scanner`, `Arrays.sort`, `Map.merge` and the `Comparator` methods by heart.

---

**Q9 🔴: The interviewer opens your solution from the test and asks why you did it like that. What do you say?**

**Answer**: I name the idea, the cost, and one alternative: "I used a map because I need the partner of each number. That is O(n). Sorting with two pointers would need less memory, but O(n log n)." If I notice a mistake, I say so myself and explain the correction. This question is also a check whether I wrote it myself.

---

**Q10 🔴: Your internet connection breaks off during the test. What do you do?**

**Answer**: I reconnect, preferably via the phone. Many platforms save the answers and let you continue. I take a screenshot with the time, write to the support immediately, and inform the recruiter briefly and factually: what happened, when, and which part is affected. Then I ask for a new attempt. After three days, this looks like an excuse.

### Category B: Java Traps in Multiple-Choice Questions (9 Questions)

---

**Q11 🟢: Why is `0.1 + 0.2` not exactly `0.3`?**

**Answer**: `double` stores numbers in binary, and 0.1 has infinitely many digits there. It is rounded, and the errors add up. For money, I use `BigDecimal` with a text in the constructor.

```java
System.out.println(0.1 + 0.2);
System.out.println(new BigDecimal("0.1").add(new BigDecimal("0.2")));
```
**Output**:
```
0.30000000000000004
0.3
```

---

**Q12 🟢: What are the default values of fields?**

**Answer**: Numbers 0, `boolean` false, `char` the character with the number 0, references `null`. This applies to fields and array elements. Local variables have none and must be assigned before they are read.

---

**Q13 🟡: How does the compiler choose between overloaded methods?**

**Answer**: In three steps: first an exact match or widening (`int` → `long`), then boxing (`int` → `Integer`), and only at the end varargs. Within a step, the most specific method wins. If there is none, it is a compile error.

```java
class O {
    static String f(long x) { return "long"; }
    static String f(Integer x) { return "Integer"; }
    static String f(int... x) { return "varargs"; }
}
System.out.println(O.f(5));
```
**Output**:
```
long
```

---

**Q14 🟡: What is the difference between hiding and overriding?**

**Answer**: Overriding applies to instance methods and is decided at runtime by the object. `static` methods and fields are only **hidden**: the type of the variable decides, at compile time. That is why `@Override` on a `static` method is a compile error.

---

**Q15 🟡: Which conversions happen silently, and which need a cast?**

**Answer**: From small to large silently: `byte` → `short` → `int` → `long` → `float` → `double`, and `char` → `int`. In the other direction, a cast is necessary, and something can get lost. Exceptions: constants that fit (`byte b = 10`) and the operators `+=`, `++`, which contain a hidden cast.

```java
int i = 10;
i += 3.7;                                                   // like i = (int) (i + 3.7)
long big = 3_000_000_000L;
System.out.println(i + " " + (int) big + " " + (byte) 200);
```
**Output**:
```
13 -1294967296 -56
```

---

**Q16 🟡: Which code is recognised as unreachable?**

**Answer**: Everything after `return`, `throw`, `break`, `continue`, and after `while (true)` without a `break`. The same applies to a `catch` for a checked exception that cannot be thrown in the `try`. `if (false)` is allowed on purpose, so that code can be switched off.

---

**Q17 🟡: What must an overriding method observe?**

**Answer**: Same name and parameters, the same or a more specific return type, access not narrower, and no new or broader **checked** exceptions. `private`, `static` and `final` methods cannot be overridden.

---

**Q18 🔴: In which order does the output appear when an object of a subclass is created?**

**Answer**: First the static parts of the parent class, then those of the child class, once each. Then for each object: instance blocks and constructor of the parent, instance blocks and constructor of the child.

```java
class Up { static { System.out.print("1 "); } { System.out.print("3 "); } Up() { System.out.print("4 "); } }
class Down extends Up {
    static { System.out.print("2 "); }
    { System.out.print("5 "); }
    Down() { System.out.print("6 "); }
}
new Down(); System.out.print("| "); new Down();
```
**Output**:
```
1 2 3 4 5 6 | 3 4 5 6 
```

---

**Q19 🔴: How many `String` objects are created by `String s = new String("abc");`?**

**Answer**: Up to two. The text `"abc"` lies in the pool, and it is created there if it is not yet present. `new` then always creates another object on the heap. The expected answer is usually "two, or one if the text is already in the pool".

### Category C: Collections, Java 8 and Spring in Brief (9 Questions)

---

**Q20 🟢: Which collection do you choose for which task?**

**Answer**: `ArrayList` for a list, `HashMap` for searching by key, `HashSet` against duplicates, `TreeMap` for sorted keys, `LinkedHashMap` for the order of insertion, `ArrayDeque` for stack and queue, `PriorityQueue` if the smallest is always needed first.

---

**Q21 🟢: What is the difference between intermediate and terminal operations?**

**Answer**: Intermediate ones such as `filter` and `map` return a stream and do nothing yet. Terminal ones such as `toList`, `count` and `forEach` start the processing. After that, the stream is used up.

---

**Q22 🟡: What are the average costs of the most important operations?**

**Answer**: See the table. In a tree, everything costs O(log n), and in return, the keys are sorted.

| | Get / contains | Add | Remove |
|---|---|---|---|
| `ArrayList` | O(1) by index, O(n) by value | O(1) at the end | O(n) |
| `HashMap`, `HashSet` | O(1) | O(1) | O(1) |
| `TreeMap`, `TreeSet` | O(log n) | O(log n) | O(log n) |
| `PriorityQueue` | O(1) for the smallest | O(log n) | O(log n) for the smallest |

---

**Q23 🟡: What does `Map.merge` do?**

**Answer**: If the key is missing, it puts in the value. If it is there, it combines the old and the new value with the function. If the function returns `null`, the entry is removed. For counting, one line is enough.

```java
Map<Character, Integer> m = new TreeMap<>();
for (char c : "ward".concat("a").toCharArray()) m.merge(c, 1, Integer::sum);
System.out.println(m);
```
**Output**:
```
{a=2, d=1, r=1, w=1}
```

---

**Q24 🟡: How do you sort by two criteria?**

**Answer**: With `Comparator.comparing(…).thenComparing(…)`. For the reverse direction of only **one** criterion, I put `Comparator.reverseOrder()` in as the second argument. `reversed()` at the end would turn everything around.

```java
record P(String name, int age) { }
var list = List.of(new P("Mia", 30), new P("Asha", 40), new P("Ravi", 40));
System.out.println(list.stream().sorted(Comparator.comparing(P::age, Comparator.reverseOrder())
        .thenComparing(P::name)).map(P::name).toList());
```
**Output**:
```
[Asha, Ravi, Mia]
```

---

**Q25 🟡: What is the difference between `@Component`, `@Service`, `@Repository` and `@Controller`?**

**Answer**: All four create a bean by scanning. `@Service` only shows the meaning. `@Repository` also translates database exceptions into those of Spring. `@Controller` makes the class known to Spring MVC, and `@RestController` adds `@ResponseBody`.

---

**Q26 🟡: Which status codes should you know by heart?**

**Answer**: 200 OK, 201 created, 204 without content, 400 invalid input, 401 not logged in, 403 not allowed, 404 not found, 409 conflict, 429 too many requests, 500 error in the server, 502 bad answer from behind, 503 not available, 504 timeout behind.

---

**Q27 🟡: What does `findFirst` return if nothing was found?**

**Answer**: An empty `Optional`, not `null`. Then `orElse`, `orElseThrow` or `ifPresent` decide what happens. Calling `get()` without checking leads to a `NoSuchElementException`.

---

**Q28 🔴: What happens with a mutable key in a `HashMap` that is changed later?**

**Answer**: The hash code no longer fits the bucket. `get` finds nothing, although the entry is still visible when you print the map. So keys should be unchangeable: `String`, `Integer`, `record`.

```java
var key = new ArrayList<>(List.of(1));
Map<List<Integer>, String> m = new HashMap<>(); m.put(key, "bed");
key.add(2);
System.out.println(m.get(key) + " " + m + " " + m.containsKey(List.of(1)));
```
**Output**:
```
null {[1, 2]=bed} false
```

### Category D: SQL and Databases (9 Questions)

---

**Q29 🟢: What is the difference between `WHERE` and `HAVING`?**

**Answer**: `WHERE` filters rows before the grouping, `HAVING` filters groups afterwards. Therefore, aggregates such as `COUNT(*)` are only possible in `HAVING`.

---

**Q30 🟢: How do `INNER JOIN` and `LEFT JOIN` differ?**

**Answer**: `INNER JOIN` only returns rows with a partner on both sides. `LEFT JOIN` keeps every row on the left and fills the right side with `NULL`.

---

**Q31 🟡: How many rows does a join return?**

**Answer**: For each row on the left, as many as there are partners on the right. In a multiple-choice question, I count it per key: 2 rows on the left and 3 on the right with the same key give 6. `NULL` never has a partner. A `LEFT JOIN` adds one row for each one without a partner.

---

**Q32 🟡: Which traps does `NULL` have?**

**Answer**: Every comparison with `NULL` is *unknown*, so `= NULL` and `<> 5` do not find these rows. `COUNT(column)`, `SUM` and `AVG` skip them. `NOT IN` with a `NULL` in the list returns nothing. And `SUM` without rows gives `NULL`, not 0.

---

**Q33 🟡: How do you find the n-th highest salary?**

**Answer**: With `DENSE_RANK() OVER (ORDER BY salary DESC)` in a subquery and `WHERE rank = n` outside. This works with equal salaries, too. For the second highest, `MAX(salary)` below the maximum is enough.

---

**Q34 🟡: What is the difference between `DELETE`, `TRUNCATE` and `DROP`?**

**Answer**: `DELETE` removes rows, also with `WHERE`, and starts triggers. `TRUNCATE` empties the whole table quickly and in SQL Server resets the identity value. `DROP` removes the table itself. In SQL Server, all three can be rolled back within a transaction, which is a popular trick question. In Oracle and MySQL, the last two cannot.

---

**Q35 🟡: What is a clustered index?**

**Answer**: It determines the order in which the rows themselves are stored. So there can be only one per table, and in SQL Server, it belongs to the primary key by default. A non-clustered index is a separate list with a reference to the row.

---

**Q36 🔴: A filter on the right table of a `LEFT JOIN` stands in `WHERE`. What happens?**

**Answer**: The rows without a partner have `NULL` there, so they do not pass the filter, and the `LEFT JOIN` becomes an `INNER JOIN`. If they are to stay, the condition belongs in `ON`.

---

**Q37 🔴: Which isolation level prevents which problem?**

**Answer**: *Read committed* prevents dirty reads. *Repeatable read* also prevents a row that I have read from changing. *Serializable* also prevents phantoms, that is, new rows that match my condition. The higher the level, the more waiting. SQL Server uses *read committed* by default, MySQL *repeatable read*.

### Category E: Aptitude and Coding (10 Questions)

---

**Q38 🟢: How do you calculate percentages quickly in your head?**

**Answer**: I start with 10 % and 1 % and put the number together: 17 % of 300 is 30 + 15 + 6 = 51. And one can swap: 16 % of 25 is the same as 25 % of 16, which is 4.

---

**Q39 🟢: How do you recognise the pattern of a number series?**

**Answer**: First the differences, then the differences of the differences. If it grows quickly, I test × 2 or × 3 with a small addition. If it goes up and down, I look at every second number. Then come squares and primes.

---

**Q40 🟡: Two work together. Why may you not simply take the average of the days?**

**Answer**: Days cannot be added, but the work per day can. A does 1/10 and B 1/15 per day, together 1/6, so 6 days. As a check: together, it must always be faster than the faster one alone.

---

**Q41 🟡: Why is the average speed for there and back not the middle?**

**Answer**: Because you drive longer at the lower speed. For 40 and 60, it is 2 × 40 × 60 / 100 = 48. The middle (50) would only be correct if you drove for the same **time** at both speeds.

---

**Q42 🟡: How do you calculate "at least one"?**

**Answer**: Through the opposite: 1 minus the probability for "none". Throwing a coin three times, at least one head: 1 − 1/8 = 7/8. Adding up all the good cases takes longer and is more error-prone.

---

**Q43 🟡: Which algorithm fits which limit?**

**Answer**: With n up to about 20, I may try everything. Up to 5,000, two loops are fine. Up to 200,000, it must be O(n log n), so sorting or a map. Beyond that, O(n). I read the limits before I think about the solution.

---

**Q44 🟡: Why does recursion sometimes fail in hidden tests?**

**Answer**: Each call needs space on the stack, and with some tens of thousands of nested calls comes a `StackOverflowError`. For large grids or long lists, I use a loop with my own `ArrayDeque`.

```java
class Deep { static int f(int n) { return n == 0 ? 0 : 1 + f(n - 1); } }
System.out.println(Deep.f(1_000));
try { Deep.f(10_000_000); } catch (StackOverflowError e) { System.out.println("too deep"); }
```
**Output**:
```
1000
too deep
```

---

**Q45 🟡: How do you test your solution without the hidden tests?**

**Answer**: I write a second, simple and slow solution and compare both with many small random inputs. As soon as they differ, I have a small example of the mistake. This takes three minutes and finds almost everything.

```java
class Best {
    static int fast(int[] a) {
        int best = a[0], now = a[0];
        for (int i = 1; i < a.length; i++) { now = Math.max(a[i], now + a[i]); best = Math.max(best, now); }
        return best;
    }
    static int slow(int[] a) {
        int best = a[0];
        for (int i = 0; i < a.length; i++) {
            int s = 0;
            for (int j = i; j < a.length; j++) { s += a[j]; best = Math.max(best, s); }
        }
        return best;
    }
}
var r = new Random(1); int different = 0;
for (int t = 0; t < 10_000; t++) {
    int[] a = r.ints(1 + r.nextInt(6), -9, 10).toArray();
    if (Best.fast(a) != Best.slow(a)) different++;
}
System.out.println("different: " + different);
```
**Output**:
```
different: 0
```

---

**Q46 🔴: Your solution is correct but "time limit exceeded". What do you check?**

**Answer**: First the algorithm against the limits. Then the hidden loops: `list.contains`, `list.remove(0)`, `s += x` and `substring` inside a loop make O(n²) out of O(n). Then input and output: `BufferedReader` instead of `Scanner`, one `StringBuilder` instead of many `println`.

---

**Q47 🔴: When does the greedy approach fail, and how do you notice it?**

**Answer**: When the best step now blocks a better combination later. With notes of 1, 3 and 4 and the amount 6, it takes 4 + 1 + 1 instead of 3 + 3. I look for a small counterexample. If I find one, it becomes dynamic programming. If I find none, I try to say **why** the choice cannot hurt.

### Category F: Predict the Output (10 Questions)

---

**Q48 🟢: Predict the output — joining and calculating:**
```java
System.out.println("Bed " + 1 + 2);
System.out.println("Bed " + (1 + 2));
System.out.println(1 + 2 + " beds");
```
**Answer**:
```
Bed 12
Bed 3
3 beds
```

From left to right. In the last line, two numbers come first, so they are added.

---

**Q49 🟡: Predict the output — overloading and types:**
```java
class W {
    static void p(Object o) { System.out.print("object "); }
    static void p(int i) { System.out.print("int "); }
    static void p(double d) { System.out.print("double "); }
}
W.p('a'); W.p(5L); W.p("a"); W.p(3f);
```
**Answer**:
```
int double object double 
```

`char` becomes `int`, `long` and `float` become `double`. Widening comes before boxing.

---

**Q50 🟡: Predict the output — constructor calls an overridden method:**
```java
class Base { Base() { show(); } void show() { System.out.println("base"); } }
class Sub extends Base { String s = "ready"; @Override void show() { System.out.println(s); } }
new Sub().show();
```
**Answer**:
```
null
ready
```

The constructor of the parent runs first, but the method belongs to the child, whose field is not set yet. So: never call overridable methods in a constructor.

---

**Q51 🟡: Predict the output — change in the loop:**
```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 2, 3));
for (int i = 0; i < list.size(); i++) if (list.get(i) == 2) list.remove(i);
System.out.println(list);
```
**Answer**:
```
[1, 2, 3]
```

No exception, but one 2 is left: after the removal, the next one slides to position `i`, and `i++` skips it. Use `removeIf`.

---

**Q52 🟡: Predict the output — exception in the middle:**
```java
static int f(int n) {
    try { return 10 / n; }
    catch (ArithmeticException e) { return -1; }
    finally { System.out.print("f" + n + " "); }
}
int r = f(5) + f(0);
System.out.println(r);
```
**Answer**:
```
f5 f0 1
```

`finally` runs in both cases, before the value is given back. 2 + (−1).

---

**Q53 🟡: Predict the output — order in a stream:**
```java
Stream.of("b", "a", "c").peek(s -> System.out.print(s + " ")).filter(s -> !s.equals("a"))
        .map(String::toUpperCase).forEach(s -> System.out.print(s + " "));
```
**Answer**:
```
b B a c C 
```

Each element goes through the whole chain before the next one comes. `a` is only seen by `peek`.

---

**Q54 🟡: Predict the output — reference and copy:**
```java
int[] a = {1, 2};
int[] b = a.clone();
int[][] m = {{1}, {2}};
int[][] n = m.clone();
b[0] = 9; n[0][0] = 9;
System.out.println(a[0] + " " + m[0][0]);
```
**Answer**:
```
1 9
```

`clone` only copies the outer level. The inner arrays are shared.

---

**Q55 🟡: Predict the output — switch with a value:**
```java
for (int d = 1; d <= 3; d++) {
    String s = switch (d) { case 1, 2 -> "week"; default -> { String t = "end"; yield t + d; } };
    System.out.print(s + " ");
}
```
**Answer**:
```
week week end3 
```

The arrow form does not fall through. A block gives its result with `yield`.

---

**Q56 🔴: Predict the output — three times `Integer`:**
```java
Integer a = 100, b = 100, c = 1000, d = 1000;
Long e = 100L;
System.out.println((a == b) + " " + (c == d) + " " + (c <= d && c >= d) + " " + e.equals(100));
```
**Answer**:
```
true false true false
```

100 is cached, 1000 is not. `<=` compares values. `Long.equals` returns `false` for an `Integer`, even with the same number.

---

**Q57 🔴: Predict the output — `finally` and a changed variable:**
```java
static int g() { int x = 1; try { return x; } finally { x = 5; } }
static StringBuilder h() { var s = new StringBuilder("a"); try { return s; } finally { s.append("b"); } }
System.out.println(g() + " " + h());
```
**Answer**:
```
1 ab
```

The value to be returned is noted before `finally`. For the number, that is a copy. For the object, it is the reference, and the object itself can still be changed.

---

> [!TIP]
> **Day 0 Completion Checklist** ✅
> - [ ] Know the parts, the time and the penalty rule of my next test
> - [ ] Tried out camera, browser and editor
> - [ ] Set A: at least 16 of 20
> - [ ] Set B: at least 16 of 20
> - [ ] Set C: at least 16 of 20
> - [ ] Set D: at least 12 of 15
> - [ ] Set E: at least 12 of 15, without a computer
> - [ ] Know the formulas in 8.1 without looking
> - [ ] Sets Q, L and W finished within the time
> - [ ] Can write the frame with `Scanner` and with `BufferedReader` from memory
> - [ ] Solved at least six coding tasks with a timer
> - [ ] Tested each solution with my own edge cases before looking at the hidden tests
> - [ ] Did the complete mock assessment in one go, with a timer
> - [ ] Noted the cause (K, R, T, C) for each mistake
> - [ ] Can predict the output for every question in Category F

---

**Next (Day 1)**: Java Basics & OOP — the foundation for almost every question in Set A 🚀
