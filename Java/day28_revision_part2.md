# 📘 Day 28 — Revision Day 2: Java 8–21, Spring, SQL & Design Patterns

**Duration**: ~5 hours
**Goal**: Repeat Days 8–22 in one day: solve ten stream problems and 15 SQL queries by hand, explain the most important mechanisms of Spring with a drawing, assign each pattern to one sentence, and answer 40 questions in 30 seconds each.

---

## 📑 Table of Contents

1. [Plan for Today](#1-plan-for-today)
2. [Java 8 to 21](#2-java-8-to-21)
   - 2.1 Functional Interfaces · 2.2 Method References · 2.3 Stream Operations · 2.4 `Collectors` · 2.5 `Optional` · 2.6 Date and Time · 2.7 What Came When · 2.8 Ten Stream Problems · 2.9 Ten Stream Predictions · 2.10 `CompletableFuture` and Parallel Streams
3. [Spring Core and Boot](#3-spring-core-and-boot)
   - 3.1 One Program, Ten Terms · 3.2 Life Cycle · 3.3 Scopes · 3.4 Auto-Configuration and Profiles · 3.5 Annotations by Purpose · 3.6 Eight Spring Predictions · 3.7 Testing
4. [Spring MVC, REST and Security](#4-spring-mvc-rest-and-security)
   - 4.1 The Path of a Request · 4.2 One Controller, All Annotations · 4.3 Status Codes · 4.4 Security
5. [JPA, Hibernate and Transactions](#5-jpa-hibernate-and-transactions)
   - 5.1 Entity States · 5.2 Relations · 5.3 N+1 and Four Solutions · 5.4 Propagation · 5.5 When `@Transactional` Does Not Work
6. [Microservices](#6-microservices)
7. [SQL: 15 Queries](#7-sql-15-queries)
8. [SQL Theory in Short](#8-sql-theory-in-short)
9. [Design Patterns and SOLID](#9-design-patterns-and-solid)
   - 9.1 23 Patterns, One Sentence Each · 9.2 Three Look-Alikes · 9.3 SOLID · 9.4 Eight Patterns as Code · 9.5 System Design in Ten Minutes
10. [Rapid Fire: 40 Questions](#10-rapid-fire-40-questions)
11. [Your Own Four Pages](#11-your-own-four-pages)
12. [Common Mistakes & Traps (10)](#12-common-mistakes--traps)
13. [Interview Questions & Answers (55+)](#13-interview-questions--answers)

> [!NOTE]
> The outputs come from running the code on Java 21, Spring Boot 3.3 and MySQL. The SQL results were created with SQLite and the practice tables from Days 11 and 12. What was not run is marked.

---

## 1. Plan for Today

| Block | Time | Section | Method |
|---|---|---|---|
| 1 | 60 min | 2 | Solve the ten stream problems before looking at the solution |
| 2 | 75 min | 3 and 4 | Draw the life cycle and the path of a request |
| 3 | 45 min | 5 | Say the SQL statements for each example in advance |
| 4 | 20 min | 6 | Draw an architecture and explain it |
| 5 | 60 min | 7 and 8 | Write each query on paper |
| 6 | 30 min | 9 | One sentence per pattern |
| 7 | 20 min | 10 | With a timer |
| 8 | 30 min | 11 to 13 | Only the topics with a ⭐ |

As yesterday: first recall, then read.

---

## 2. Java 8 to 21

📖 In detail: Days 8, 9 and 10.

### 2.1 Functional Interfaces

| Interface | Method | Purpose | Example |
|---|---|---|---|
| `Predicate<T>` | `boolean test(T)` | Check | `filter` |
| `Function<T,R>` | `R apply(T)` | Transform | `map` |
| `Consumer<T>` | `void accept(T)` | Use | `forEach` |
| `Supplier<T>` | `T get()` | Provide | `orElseGet` |
| `UnaryOperator<T>` | `T apply(T)` | Same type | `replaceAll` |
| `BinaryOperator<T>` | `T apply(T, T)` | Two become one | `reduce` |
| `BiFunction<T,U,R>` | `R apply(T, U)` | Two inputs | `Map.compute` |
| `BiPredicate<T,U>` | `boolean test(T, U)` | Check two | Comparison |
| `BiConsumer<T,U>` | `void accept(T, U)` | Use two | `Map.forEach` |

```java
Function<Integer, Integer> plus1 = x -> x + 1, times2 = x -> x * 2;
Predicate<String> blank = String::isBlank;
UnaryOperator<String> up = String::toUpperCase;
BinaryOperator<Integer> larger = BinaryOperator.maxBy(Comparator.naturalOrder());
System.out.println(plus1.andThen(times2).apply(5) + " " + plus1.compose(times2).apply(5) + " "
        + blank.negate().or(s -> s.isEmpty()).test("x") + " " + up.apply("icu") + " " + larger.apply(3,
        9) + " " + Function.<String>identity().apply("same"));
```
**Output**:
```
12 11 true ICU 9 same
```

`f.andThen(g)`: first f, then g. `f.compose(g)`: first g, then f.

### 2.2 Method References

| Type | Example | As a lambda |
|---|---|---|
| Static | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Certain object | `System.out::println` | `x -> System.out.println(x)` |
| Any object of the type | `String::length` | `s -> s.length()` |
| Constructor | `ArrayList::new` | `() -> new ArrayList<>()` |

### 2.3 Stream Operations

```
 Source  ──►  intermediate (lazy, any number)                          ──►  terminal (one, starts everything)
 list         filter  map  flatMap  mapMulti  distinct  sorted              collect  toList  forEach  reduce
 array        peek  limit  skip  takeWhile  dropWhile                       count  min  max  anyMatch  allMatch
 range        mapToInt  boxed  parallel  unordered                          noneMatch  findFirst  findAny  toArray
 file lines
```

```java
var n = List.of(1, 2, 3, 4, 5, 1, 2);
System.out.println(n.stream().takeWhile(x -> x < 4).toList() + " "
        + n.stream().dropWhile(x -> x < 4).toList() + " " + n.stream().filter(x -> x < 4).toList());
System.out.println(n.stream().skip(2).limit(3).toList() + " " + n.stream().distinct().count() + " "
        + n.stream().reduce(1, (a, b) -> a * b));
System.out.println(Stream.<Integer>empty().allMatch(x -> x > 100) + " "
        + Stream.<Integer>empty().anyMatch(x -> true) + " " + IntStream.rangeClosed(1, 5).summaryStatistics());
System.out.println(Stream.of(1, 2, 3).<String>mapMulti((x, out) -> {
    if (x != 2) { out.accept("n" + x); out.accept("m" + x); }
}).toList());
```
**Output**:
```
[1, 2, 3] [4, 5, 1, 2] [1, 2, 3, 1, 2]
[3, 4, 5] 5 240
true false IntSummaryStatistics{count=5, sum=15, min=1, average=3.000000, max=5}
[n1, m1, n3, m3]
```

**Trap in the third line**: `allMatch` on an empty stream is `true`. "All of nobody" fulfil every condition.

### 2.4 `Collectors`

```java
record Emp(String name, String dept, int salary) {}
var staff = List.of(new Emp("Asha", "IT", 120), new Emp("Bilal", "IT", 90), new Emp("Dev", "HR", 70),
        new Emp("Esha", "HR", 75), new Emp("Gita", "FIN", 60));
Map<String, Object> r = new LinkedHashMap<>();
r.put("joining", staff.stream().map(Emp::name).collect(Collectors.joining(", ", "[", "]")));
r.put("counting", staff.stream().collect(Collectors.groupingBy(Emp::dept, TreeMap::new, Collectors.counting())));
r.put("averaging", staff.stream().collect(Collectors
        .groupingBy(Emp::dept, TreeMap::new, Collectors.averagingInt(Emp::salary))));
r.put("mapping", staff.stream().collect(Collectors
        .groupingBy(Emp::dept, TreeMap::new, Collectors.mapping(Emp::name, Collectors.toList()))));
r.put("filtering", staff.stream().collect(Collectors
        .groupingBy(Emp::dept, TreeMap::new, Collectors
                .filtering(e -> e.salary() > 70, Collectors.counting()))));
r.put("partitioningBy", staff.stream().collect(Collectors
        .partitioningBy(e -> e.salary() >= 75, Collectors.mapping(Emp::name, Collectors.joining("/")))));
r.put("toMap", staff.stream().collect(Collectors.toMap(Emp::dept, Emp::salary, Integer::sum, TreeMap::new)));
r.put("collectingAndThen", staff.stream()
        .collect(Collectors.collectingAndThen(Collectors.maxBy(Comparator.comparingInt(Emp::salary)),
        o -> o.map(Emp::name).orElse("-"))));
r.put("teeing", staff.stream().collect(Collectors
        .teeing(Collectors.summingInt(Emp::salary), Collectors.counting(), (sum, c) -> sum + "/" + c)));
r.put("flatMapping", staff.stream().collect(Collectors
        .flatMapping(e -> e.name().chars().mapToObj(c -> (char) c).filter(Character::isUpperCase),
        Collectors.toCollection(TreeSet::new))));
r.put("reducing", staff.stream().collect(Collectors.reducing(0, Emp::salary, Math::max)));
r.forEach((k, v) -> System.out.printf("%-18s %s%n", k, v));
```
**Output**:
```
joining            [Asha, Bilal, Dev, Esha, Gita]
counting           {FIN=1, HR=2, IT=2}
averaging          {FIN=60.0, HR=72.5, IT=105.0}
mapping            {FIN=[Gita], HR=[Dev, Esha], IT=[Asha, Bilal]}
filtering          {FIN=0, HR=1, IT=2}
partitioningBy     {false=Dev/Gita, true=Asha/Bilal/Esha}
toMap              {FIN=60, HR=145, IT=210}
collectingAndThen  Asha
teeing             415/5
flatMapping        [A, B, D, E, G]
reducing           120
```

With `filtering`, FIN remains in the result with 0. With a `filter` **before** `groupingBy`, the group would be missing.

### 2.5 `Optional`

| Create | Transform | Take out | React |
|---|---|---|---|
| `of(x)` – not `null` | `map(f)` | `orElse(x)` | `ifPresent(c)` |
| `ofNullable(x)` | `flatMap(f)` | `orElseGet(supplier)` | `ifPresentOrElse(c, r)` |
| `empty()` | `filter(p)`, `or(supplier)` | `orElseThrow()` | `isPresent()`, `isEmpty()`, `stream()` |

```java
Function<String, Optional<Integer>> parse = s -> {
    try { return Optional.of(Integer.parseInt(s)); } catch (NumberFormatException e) { return Optional.empty(); }
};
System.out.println(parse.apply("42").filter(x -> x > 40).map(x -> x * 2).orElse(0) + " "
        + parse.apply("x").or(() -> Optional.of(-1)).get());
parse.apply("x").ifPresentOrElse(x -> System.out.println("value " + x), () -> System.out.println("nothing"));
System.out.println(Stream.of("1", "a", "3").map(parse).flatMap(Optional::stream).toList() + " "
        + Optional.of("x").map(s -> (String) null).isEmpty());
```
**Output**:
```
84 -1
nothing
[1, 3] true
```

If the function in `map` returns `null`, the result is an empty `Optional` and not an exception.

### 2.6 Date and Time

| Class | Meaning | Example |
|---|---|---|
| `LocalDate` | Day without a time | Date of birth |
| `LocalDateTime` | Without a zone | Appointment in the ward |
| `ZonedDateTime` | With a zone | Meeting with other countries |
| `Instant` | Point on the time line (UTC) | Log, database |
| `Period` / `Duration` | Years, months, days / hours, seconds | Age / length of an operation |

```java
var birth = LocalDate.of(1990, 3, 15); var day = LocalDate.of(2024, 3, 14);
System.out.println(Period.between(birth, day).getYears() + " years, "
        + java.time.temporal.ChronoUnit.DAYS.between(birth, day) + " days");
System.out.println(day.with(java.time.temporal.TemporalAdjusters.lastDayOfMonth()) + " "
        + day.getDayOfWeek() + " " + day.isLeapYear() + " "
                + day.plusDays(1).equals(LocalDate.parse("2024-03-15")));
var india = ZonedDateTime.of(2024, 3, 14, 9, 0, 0, 0, ZoneId.of("Asia/Kolkata"));
System.out.println(india.withZoneSameInstant(ZoneId.of("Europe/London")).toLocalTime() + " "
        + india.toInstant() + " " + Duration.ofMinutes(135) + " "
        + day.format(java.time.format.DateTimeFormatter.ofPattern("dd.MM.yyyy")));
day.plusYears(5);
System.out.println(day);                                    // immutable: the result was thrown away
```
**Output**:
```
33 years, 12418 days
2024-03-31 THURSDAY true true
03:30 2024-03-14T03:30:00Z PT2H15M 14.03.2024
2024-03-14
```

### 2.7 What Came When

| Version | Must know |
|---|---|
| **8** | Lambda, stream, `Optional`, `java.time`, default methods, `CompletableFuture` |
| 9 | Modules, `List.of`, private interface methods, `takeWhile`, `ifPresentOrElse` |
| 10 | `var` |
| **11** | `isBlank`, `strip`, `lines`, `repeat`, `HttpClient`, `Files.readString` |
| 14 | `switch` as an expression |
| 15 | Text blocks |
| 16 | Records, `instanceof` with a pattern, `Stream.toList()` |
| **17** | Sealed classes |
| **21** | Virtual threads, `switch` with patterns, record patterns, sequenced collections |
| 25 | Next long-term version after 21 |

```java
sealed interface Bill permits Cash, Card {}
record Cash(int amount) implements Bill {}
record Card(int amount, String number) implements Bill {}
static String show(Object o) {
    return switch (o) {
        case null -> "nothing";
        case Cash(int a) when a > 1000 -> "large cash " + a;
        case Cash c -> "cash " + c.amount();
        case Card(var a, var n) -> "card **" + n.substring(n.length() - 2) + " " + a;
        case Integer i -> "number " + i;
        default -> "unknown";
    };
}
System.out.println(Stream.of(new Cash(5000), new Cash(10), new Card(70, "4711"), 3, "x")
        .map(b -> show(b)).toList() + " " + show(null));
System.out.println("""
        {
          "ward": "%s"
        }""".formatted("ICU"));
```
**Output**:
```
[large cash 5000, cash 10, card **11 70, number 3, unknown] nothing
{
  "ward": "ICU"
}
```

### 2.8 Ten Stream Problems

The data for all ten. **Write your solution first**, then compare:

```java
record Visit(String patient, String ward, int days, int bill, List<String> drugs) {}
class Data { static final List<Visit> V = List.of(
        new Visit("Asha", "ICU", 5, 700, List.of("aspirin", "insulin")),
                new Visit("Ravi", "ER", 1, 90, List.of()),
        new Visit("Meera", "ICU", 2, 300, List.of("aspirin")),
                new Visit("Asha", "OPD", 0, 20, List.of("vitamin")),
        new Visit("John", "OPD", 0, 25, List.of("aspirin", "vitamin")),
                new Visit("Ravi", "ICU", 3, 400, List.of("insulin"))); }
```

| # | Task |
|---|---|
| 1 | Total bill per ward, highest first |
| 2 | All different drugs, sorted |
| 3 | The three most frequent drugs with their number |
| 4 | Patients with more than one visit |
| 5 | The most expensive visit of each ward |
| 6 | Is there a stay in the ICU of more than four days? Are all bills positive? |
| 7 | Second highest bill |
| 8 | Patient → set of their wards |
| 9 | Average number of days, only for real stays (days > 0) |
| 10 | From drug to the patients who take it |

```java
var v = Data.V;
System.out.println("1  " + v.stream().collect(Collectors
        .groupingBy(Visit::ward, Collectors.summingInt(Visit::bill))).entrySet().stream()
        .sorted(Map.Entry.<String, Integer>comparingByValue().reversed())
                .map(e -> e.getKey() + "=" + e.getValue()).toList());
System.out.println("2  " + v.stream().flatMap(x -> x.drugs().stream()).distinct().sorted().toList());
System.out.println("3  " + v.stream().flatMap(x -> x.drugs().stream())
        .collect(Collectors.groupingBy(d -> d, TreeMap::new, Collectors.counting())).entrySet().stream()
        .sorted(Map.Entry.<String, Long>comparingByValue().reversed()).limit(3).toList());
System.out.println("4  " + v.stream().collect(Collectors
        .groupingBy(Visit::patient, TreeMap::new, Collectors.counting())).entrySet().stream()
        .filter(e -> e.getValue() > 1).map(Map.Entry::getKey).toList());
System.out.println("5  " + v.stream().collect(Collectors
        .toMap(Visit::ward, x -> x, BinaryOperator.maxBy(Comparator.comparingInt(Visit::bill)), TreeMap::new))
        .values().stream().map(x -> x.ward() + ":" + x.patient()).toList());
System.out.println("6  " + v.stream().anyMatch(x -> x.ward().equals("ICU") && x.days() > 4) + " "
        + v.stream().allMatch(x -> x.bill() > 0));
System.out.println("7  " + v.stream().map(Visit::bill).distinct().sorted(Comparator.reverseOrder())
        .skip(1).findFirst().orElseThrow());
System.out.println("8  " + v.stream().collect(Collectors
        .groupingBy(Visit::patient, TreeMap::new, Collectors.mapping(Visit::ward,
        Collectors.toCollection(TreeSet::new)))));
System.out.println("9  " + v.stream().mapToInt(Visit::days).filter(d -> d > 0).average().orElse(0));
System.out.println("10 " + v.stream().flatMap(x -> x.drugs().stream().map(d -> Map.entry(d, x.patient())))
        .collect(Collectors.groupingBy(Map.Entry::getKey, TreeMap::new,
                Collectors.mapping(Map.Entry::getValue, Collectors.toCollection(TreeSet::new)))));
```
**Output**:
```
1  [ICU=1400, ER=90, OPD=45]
2  [aspirin, insulin, vitamin]
3  [aspirin=3, insulin=2, vitamin=2]
4  [Asha, Ravi]
5  [ER:Ravi, ICU:Asha, OPD:John]
6  true true
7  400
8  {Asha=[ICU, OPD], John=[OPD], Meera=[ICU], Ravi=[ER, ICU]}
9  2.75
10 {aspirin=[Asha, John, Meera], insulin=[Asha, Ravi], vitamin=[Asha, John]}
```

| Pattern | Problems |
|---|---|
| Group, then sort the `entrySet()` | 1, 3, 4 |
| `flatMap` for nested lists | 2, 3, 10 |
| `toMap` with `maxBy` instead of `groupingBy` + `Optional` | 5 |
| `distinct` before the second highest | 7 |
| Pairs as `Map.entry` for turning around | 10 |

### 2.9 Ten Stream Predictions

First the prediction, then look.

**1. Order of the steps**

```java
Stream.of(3, 1, 2).filter(x -> {
    System.out.print("f" + x + " ");
    return x > 1;
}).sorted().map(x -> { System.out.print("m" + x + " ");
return x;
}).forEach(x -> System.out.print("e" + x + " "));
System.out.println();
```
**Output**:
```
f3 f1 f2 m2 e2 m3 e3 
```

`sorted` needs all elements. So all `f` come first, afterwards `m` and `e` alternate.

**2. `findFirst` after `sorted`**

```java
System.out.println(Stream.of("ccc", "a", "bb").sorted(Comparator.comparing(String::length).reversed())
        .findFirst().get());
```
**Output**:
```
ccc
```

Longest first.

**3. `reduce` with a wrong start value**

```java
System.out.println(Stream.of(1, 2, 3).reduce(10, Integer::sum) + " "
        + Stream.of(1, 2, 3, 4).parallel().reduce(10, Integer::sum));
```
**Output**:
```
16 50
```

In parallel, the start value is used **once per part** (here four times; the number of parts depends on the machine). It must be neutral: 0 for a sum, 1 for a product.

**4. `toList` and `Collectors.toList`**

```java
var a = Stream.of(1, 2).collect(Collectors.toList()); a.add(3);
var b = Stream.of(1, 2).toList();
try { b.add(3); } catch (UnsupportedOperationException e) { System.out.println(a + " " + b); }
```
**Output**:
```
[1, 2, 3] [1, 2]
```

`Stream.toList()` is unmodifiable. `Collectors.toList()` guarantees nothing, but today it is an `ArrayList`.

**5. `groupingBy` with a `null` key**

```java
try {
    Stream.of("a", "bb", "").collect(Collectors.groupingBy(s -> s.isEmpty() ? null : s.length()));
} catch (NullPointerException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
element cannot be mapped to a null key
```

Before grouping, replace `null` with a text such as "unknown".

**6. `toMap` with a `null` value**

```java
try {
    Stream.of("a").collect(Collectors.toMap(s -> s, s -> (String) null));
} catch (NullPointerException e) {
    System.out.println("NullPointerException, although HashMap allows null values");
}
```
**Output**:
```
NullPointerException, although HashMap allows null values
```

`toMap` uses `merge` inside, and that does not allow `null`.

**7. Boxing and `distinct`**

```java
System.out.println(Stream.of(1000, 1000, 1000L).distinct().count() + " "
        + IntStream.of(1, 1, 2).distinct().sum());
```
**Output**:
```
2 3
```

`Integer` 1000 and `Long` 1000 are not `equal`.

**8. `limit` before and after `sorted`**

```java
var l = List.of(5, 3, 9, 1);
System.out.println(l.stream().limit(2).sorted().toList() + " " + l.stream().sorted().limit(2).toList());
```
**Output**:
```
[3, 5] [1, 3]
```

The order of the steps changes the result, not only the speed.

**9. `anyMatch` and `noneMatch`**

```java
var l = List.of(2, 4, 6);
System.out.println(l.stream().noneMatch(x -> x % 2 != 0) + " " + l.stream().allMatch(x -> x % 2 == 0)
        + " " + l.stream().filter(x -> x > 100).noneMatch(x -> true));
```
**Output**:
```
true true true
```

"None is odd" means the same as "all are even". On an empty stream, `noneMatch` is `true`.

**10. Changing the source late**

```java
var l = new ArrayList<>(List.of("a"));
var s = l.stream(); l.add("b");
System.out.println(s.count());
```
**Output**:
```
2
```

The stream only looks at the list when the terminal operation starts.

### 2.10 `CompletableFuture` and Parallel Streams in Short

```java
static int square(int x) { try { Thread.sleep(50); } catch (InterruptedException e) { } return x * x; }
var pool = Executors.newFixedThreadPool(8);
long t = System.nanoTime();
// toList() first: start all of them
var futures = IntStream.rangeClosed(1, 8)
        .mapToObj(i -> CompletableFuture.supplyAsync(() -> square(i), pool)).toList();
int sum = futures.stream().mapToInt(CompletableFuture::join).sum();
System.out.println(sum + ", parallel: " + ((System.nanoTime() - t) / 1e6 < 300));
t = System.nanoTime();
// ❌
sum = IntStream.rangeClosed(1, 8).mapToObj(i -> CompletableFuture.supplyAsync(() -> square(i), pool))
        .mapToInt(CompletableFuture::join).sum();
System.out.println(sum + ", parallel: " + ((System.nanoTime() - t) / 1e6 < 300));
pool.shutdown();
```
**Output**:
```
204, parallel: true
204, parallel: false
```

The second version looks almost the same, but because of **lazy evaluation**, each future is started and immediately waited for. This is a very good example for an interview, because it connects two topics.

| Parallel stream: yes | Parallel stream: no |
|---|---|
| Large amount of data in an array or `ArrayList` | A few thousand elements |
| Pure calculation | Database, network |
| No common state | Order matters, `synchronized` inside |
| Measured | "It is certainly faster" |

> [!TIP]
> **From Your Project**: name one place where a stream made the code clearer, and one where you deliberately kept a loop. The second example shows that you decide and do not simply follow a fashion.

---

## 3. Spring Core and Boot

📖 In detail: Days 13 and 14.

### 3.1 One Program, Ten Terms

Name the term at each number before you read the table:

```java
interface Sender { String send(String m); }
// 1
@Component @Primary class MailSender implements Sender {
    public String send(String m) { return "mail:" + m; }
}
@Component("sms") class SmsSender implements Sender { public String send(String m) { return "sms:" + m; } }  // 2
record Discharged(String patient) {}
@Service class DischargeService {
    private final Sender sender; private final ApplicationEventPublisher events;
    // 3
    DischargeService(Sender sender, ApplicationEventPublisher events) {
        this.sender = sender;
        this.events = events;
    }
    // 4
    void discharge(String p) {
        events.publishEvent(new Discharged(p));
        System.out.println(sender.send(p));
    }
}
// 5
@Component class BillingListener {
    @EventListener void on(Discharged e) { System.out.println("bill for " + e.patient()); }
}
@Configuration @ComponentScan(useDefaultFilters = false) class AppConfig {  // 6
    @Bean Clock clock() { return Clock.fixed(Instant.EPOCH, ZoneOffset.UTC); }  // 7
    @Bean @org.springframework.context.annotation.Profile("prod") String mode() { return "production"; }  // 8
}
var ctx = new AnnotationConfigApplicationContext(AppConfig.class, MailSender.class, SmsSender.class,
        DischargeService.class, BillingListener.class);
ctx.getBean(DischargeService.class).discharge("Asha");
// 9
System.out.println(ctx.getBean("sms", Sender.class).send("x") + " " + ctx.getBean(Clock.class).instant()
        + " " + ctx.containsBean("mode") + " " + (ctx.getBean(Clock.class) == ctx.getBean(Clock.class)));
ctx.close();  // 10
```
**Output**:
```
bill for Asha
mail:Asha
sms:x 1970-01-01T00:00:00Z false true
```

| # | Term |
|---|---|
| 1 | Default if there are several candidates |
| 2 | Bean with its own name, selected with `@Qualifier("sms")` |
| 3 | Constructor injection without `@Autowired` |
| 4 | Event: the service does not know who listens |
| 5 | Listener, by default synchronous in the same thread |
| 6 | Configuration class |
| 7 | Bean of a foreign class. A `Clock` as a bean makes time testable |
| 8 | Only with the active profile `prod` |
| 9 | Singleton: always the same object |
| 10 | Triggers `@PreDestroy` |

### 3.2 Life Cycle

Draw it from memory, then compare:

```
 constructor → inject fields/setters → Aware methods → BeanPostProcessor before
 → @PostConstruct → afterPropertiesSet → initMethod → BeanPostProcessor after (proxy!)
 → IN USE → @PreDestroy → destroy → destroyMethod
```

**Three conclusions that are asked about**: in the constructor, `@Autowired` fields are still `null`. In `@PostConstruct`, `@Transactional` does not work yet. And for prototypes, nobody calls `@PreDestroy`.

### 3.3 Scopes

| Scope | How long | Typical |
|---|---|---|
| `singleton` | As long as the container | Service, repository |
| `prototype` | New each time it is requested | Object with a state |
| `request` | One HTTP request | Correlation data |
| `session` | One user session | Shopping basket |
| `application`, `websocket` | Web application, connection | Rare |

### 3.4 Auto-Configuration and Profiles

```
 @SpringBootApplication
   ├── @SpringBootConfiguration
   ├── @ComponentScan             my classes, from this package downwards
   └── @EnableAutoConfiguration   META-INF/spring/….AutoConfiguration.imports
                                    └── @ConditionalOnClass          is the library there?
                                        @ConditionalOnProperty       is it switched on?
                                        @ConditionalOnMissingBean    nothing of my own?  → create the bean
```

**Order of settings, the strongest first**: command line → environment variables → `application-{profile}.yml` → `application.yml` → `@PropertySource` → default values in the code.

```java
@Component class Info { @Value("${app.name:unknown}") String name; @Value("${app.limit:10}") int limit; }
var ctx = new AnnotationConfigApplicationContext();
ctx.getEnvironment().getPropertySources()
        .addLast(new org.springframework.core.env.MapPropertySource("file", Map.of("app.name",
        "from the file", "app.limit", "20")));
ctx.getEnvironment().getPropertySources()
        .addFirst(new org.springframework.core.env.MapPropertySource("command line", Map.of("app.name",
        "from the command line")));
ctx.register(Info.class); ctx.refresh();
System.out.println(ctx.getBean(Info.class).name + ", limit " + ctx.getBean(Info.class).limit);
```
**Output**:
```
from the command line, limit 20
```

### 3.5 Annotations by Purpose

| Purpose | Annotations |
|---|---|
| Create beans | `@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController`, `@Configuration` + `@Bean` |
| Inject | `@Autowired`, `@Qualifier`, `@Primary`, `@Value`, `@ConfigurationProperties` |
| Control | `@Scope`, `@Lazy`, `@Profile`, `@Conditional…`, `@Order`, `@DependsOn` |
| Life cycle | `@PostConstruct`, `@PreDestroy`, `@EventListener` |
| Over a proxy | `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`, own `@Aspect` |
| Switch on | `@EnableCaching`, `@EnableAsync`, `@EnableScheduling`, `@EnableMethodSecurity` |
| Web | `@RequestMapping`, `@GetMapping` …, `@PathVariable`, `@RequestParam`, `@RequestBody`, `@RequestHeader`, `@ResponseStatus`, `@Valid` |
| Errors | `@ExceptionHandler`, `@RestControllerAdvice` |
| Data | `@Entity`, `@Id`, `@GeneratedValue`, `@Column`, `@OneToMany` …, `@Version`, `@Query`, `@Modifying`, `@EntityGraph` |
| Tests | `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`, `@MockBean` (since 3.4: `@MockitoBean`) |

The row *over a proxy* is the most important one. The same trap applies to all of them: **a call within the same class has no effect**.

### 3.6 Eight Spring Predictions

These short programs contain the traps that are most often asked about.

**1. Two beans of the same type**

```java
interface Store { } @Component class A implements Store { } @Component class B implements Store { }
@Component class User { @Autowired Store store; }
try {
    new AnnotationConfigApplicationContext(A.class, B.class, User.class);
} catch (UnsatisfiedDependencyException e) {
    System.out.println(e.getMostSpecificCause().getClass().getSimpleName() + ", found: "
            + ((NoUniqueBeanDefinitionException) e.getMostSpecificCause()).getNumberOfBeansFound());
}
```
**Output**:
```
NoUniqueBeanDefinitionException, found: 2
```

Startup fails. `@Primary` or `@Qualifier` solves it.

**2. The name of the field decides**

```java
interface Store { String n(); }
@Component class Fast implements Store { public String n() { return "fast"; } }
@Component class Slow implements Store { public String n() { return "slow"; } }
@Component class User { @Autowired Store slow; }
try (var c = new AnnotationConfigApplicationContext(Fast.class, Slow.class, User.class)) {
    System.out.println(c.getBean(User.class).slow.n());
}
```
**Output**:
```
slow
```

If there are several candidates, Spring uses the name of the field or parameter as a last resort. This is fragile: renaming the field changes the behaviour.

**3. An optional dependency**

```java
interface Sms { }
@Component class Alarm { final boolean sms; Alarm(Optional<Sms> s) { sms = s.isPresent(); } }
try (var c = new AnnotationConfigApplicationContext(Alarm.class)) {
    System.out.println(c.getBean(Alarm.class).sms);
}
```
**Output**:
```
false
```

With `Optional` or `ObjectProvider`, a missing bean is not an error.

**4. A cycle of two beans**

```java
@Component class A { A(B b) { } } @Component class B { B(A a) { } }
try {
    new AnnotationConfigApplicationContext(A.class, B.class);
} catch (UnsatisfiedDependencyException e) {
    System.out.println(e.getMostSpecificCause().getClass().getSimpleName());
}
```
**Output**:
```
BeanCurrentlyInCreationException
```

With constructors, neither of the two can be created first.

**5. The class behind a proxy**

```java
@Service class Bills { @Transactional public void pay() { } }
@Service class Plain { public void x() { } }
System.out.println(bean(Bills.class).getClass().getSimpleName().contains("$$") + " "
        + (bean(Bills.class) instanceof Bills) + " "
                + bean(Plain.class).getClass().getSimpleName().contains("$$"));
```
**Output**:
```
true true false
```

Only beans that need it get a proxy. It is a generated subclass, therefore `instanceof` is still true.

**6. Rollback and the object in memory**

```java
Patient[] kept = new Patient[1];
try {
    tx("", () -> {
        kept[0] = new Patient("Asha", "ICU");
        em.persist(kept[0]);
        throw new IllegalStateException();
    });
} catch (IllegalStateException e) { }
tx("", () -> System.out.println("id in the object: " + kept[0].getId() + ", rows: "
        + em.createQuery("select count(p) from Patient p", Long.class).getSingleResult()));
```
**Output**:
```
id in the object: 1, rows: 0
```

The database is clean, but the Java object keeps its ID. Do not continue to use an object after a rollback.

**7. A JPQL update past the cache**

```java
tx("", () -> em.persist(new Patient("Asha", "ER")));
tx("", () -> {
    var p = em.find(Patient.class, 1L);
    em.createQuery("update Patient p set p.ward = 'ICU'").executeUpdate();
    System.out.print(p.getWard() + " ");
    em.refresh(p);
    System.out.println(p.getWard());
});
```
**Output**:
```
ER ICU
```

The update goes directly to the database. The object in the persistence context knows nothing about it. With Spring Data: `@Modifying(clearAutomatically = true)`.

**8. `@Async` returns immediately**

```java
@Component class Mailer {
    @org.springframework.scheduling.annotation.Async public CompletableFuture<String> send() {
        try { Thread.sleep(100); } catch (InterruptedException e) { }
        return CompletableFuture.completedFuture(Thread.currentThread().getName().startsWith("main")
                ? "main" : "other thread");
    }
}
@Configuration @org.springframework.scheduling.annotation.EnableAsync class Cfg { }
try (var c = new AnnotationConfigApplicationContext(Cfg.class, Mailer.class)) {
    var f = c.getBean(Mailer.class).send();
    System.out.println(f.isDone() + " " + f.join());
}
```
**Output**:
```
false other thread
```

The proxy passes the call on to an executor. As before: a call within the class would stay in the same thread.

### 3.7 Testing in Short

| Annotation | Loads | For |
|---|---|---|
| None, only Mockito | Nothing | Business logic; the most tests |
| `@WebMvcTest` | Controller, JSON, validation, security | Paths and status codes |
| `@DataJpaTest` | Repositories, transaction with rollback | Own queries |
| `@SpringBootTest` | Everything | A few tests of whole processes |

```java
interface BedRepository { int free(String ward); void occupy(String ward); }
class AdmissionService {
    private final BedRepository beds;
    AdmissionService(BedRepository beds) { this.beds = beds; }
    String admit(String ward) {
        if (beds.free(ward) == 0) throw new IllegalStateException("full");
        beds.occupy(ward);
        return "admitted";
    }
}
class AdmissionServiceTest {
    BedRepository beds = mock(BedRepository.class); AdmissionService service = new AdmissionService(beds);
    @Test void admitsWhenFree() {
        when(beds.free("ICU")).thenReturn(1);
        assertEquals("admitted", service.admit("ICU"));
        verify(beds).occupy("ICU");
    }
    @Test void refusesWhenFull() {
        assertThrows(IllegalStateException.class, () -> service.admit("ICU"));
        verify(beds, never()).occupy(any());
    }
}
```
**Output**:
```
AdmissionServiceTest
  ✔ admitsWhenFree()
  ✔ refusesWhenFull()
2 passed, 0 failed
```

In the second test, nothing is prepared: a mock returns 0, `false`, `null` or an empty list by default.

---

## 4. Spring MVC, REST and Security

📖 In detail: Days 14 and 16.

### 4.1 The Path of a Request

```
 Browser
   │  POST /api/patients   Authorization: Bearer …
   ▼
 Tomcat (one thread per request)
   ▼
 Filter chain ── … ── Spring Security ──► 401 / 403
   ▼
 DispatcherServlet ──► HandlerMapping: which method?           404 / 405
   ▼
 Interceptor.preHandle
   ▼
 Arguments: JSON → DTO (HttpMessageConverter), @Valid          400 / 415
   ▼
 Controller ──► Service (@Transactional) ──► Repository ──► database
   ▼                      │ exception
 return value → JSON      └──► @RestControllerAdvice ──► status + ProblemDetail
   ▼
 Interceptor.afterCompletion → filters backwards → response
```

### 4.2 One Controller, All Annotations

```java
@SpringBootApplication class App { }
record PatientDto(Long id, @NotBlank String name, @Pattern(regexp = "ICU|ER|OPD") String ward) { }
@RestController @RequestMapping("/api/patients")
class PatientController {
    private final Map<Long, PatientDto> db = new TreeMap<>(); private long next = 1;

    @GetMapping List<PatientDto> search(@RequestParam(required = false) String ward,
            @RequestParam(defaultValue = "10") int size) {
        return db.values().stream().filter(p -> ward == null || p.ward().equals(ward)).limit(size).toList();
    }
    @GetMapping("/{id}") ResponseEntity<PatientDto> one(@PathVariable long id) {
        return ResponseEntity.of(Optional.ofNullable(db.get(id)));
    }
    @PostMapping ResponseEntity<PatientDto> add(@Valid @RequestBody PatientDto in,
            @RequestHeader(value = "X-User", defaultValue = "?") String user) {
        var p = new PatientDto(next++, in.name(), in.ward()); db.put(p.id(), p);
        return ResponseEntity.created(java.net.URI.create("/api/patients/" + p.id()))
                .header("X-Created-By", user).body(p);
    }
    @DeleteMapping("/{id}") @ResponseStatus(HttpStatus.NO_CONTENT) void delete(@PathVariable long id) {
        db.remove(id);
    }
}
@RestControllerAdvice class Errors {
    @ExceptionHandler ProblemDetail invalid(MethodArgumentNotValidException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST,
                e.getFieldErrors().stream().map(f -> f.getField()).sorted().toList() + " invalid");
    }
}
```
**Requests and responses**:
```http
POST /api/patients {"name":"Asha","ward":"ICU"}
X-User: rao
→ 201 Created   application/json
  location: /api/patients/1
  x-created-by: rao
{"id":1,"name":"Asha","ward":"ICU"}

POST /api/patients {"name":" ","ward":"XX"}
→ 400 Bad Request   application/problem+json
{"type":"about:blank","title":"Bad Request","status":400,"detail":"[name, ward] invalid","instance":"/api/patients"}

GET /api/patients?ward=ICU
→ 200 OK   application/json
[{"id":1,"name":"Asha","ward":"ICU"}]

GET /api/patients/99
→ 404 Not Found

DELETE /api/patients/1
→ 204 No Content
```

### 4.3 Status Codes

| Code | When | Typical mistake |
|---|---|---|
| 200 / 201 / 204 | OK / created (with `Location`) / nothing to return | 200 for everything |
| 400 / 422 | Input invalid | 500, because nobody handles it |
| 401 / 403 | Not logged in / not allowed | Mixed up |
| 404 / 409 | Not there / conflict (version, duplicate) | 200 with `null` |
| 415 / 429 | Wrong format / too many requests | |
| 500 / 502 / 503 / 504 | Our error / bad answer from behind / overloaded / time over | Stack trace in the response |

### 4.4 Security

| Question | Answer in one sentence |
|---|---|
| Authentication or authorization? | Who are you – what are you allowed to do |
| Where does Spring Security sit? | In a filter chain before the `DispatcherServlet` |
| How are passwords stored? | BCrypt: slow, with a salt per password |
| What is in a JWT? | Header, payload, signature; readable, not encrypted |
| What does the server check? | Signature, expiry, issuer |
| Log out with JWT? | Short validity + refresh token that can be deleted |
| CSRF on or off? | On for cookies, off for a token in the header |
| Rules on methods? | `@EnableMethodSecurity` and `@PreAuthorize("hasRole('DOCTOR')")` |

```java
var enc = new BCryptPasswordEncoder(4);  // 4 only for speed in this example, normally 10 or more
String a = enc.encode("secret"), b = enc.encode("secret");
System.out.println("same hash: " + a.equals(b) + ", both match: "
        + (enc.matches("secret", a) && enc.matches("secret", b)) + ", wrong one: " + enc.matches("Secret", a));
String payload = new String(Base64.getUrlDecoder().decode("eyJzdWIiOiJyYW8iLCJyb2xlIjoiRE9DVE9SIn0"));
System.out.println("anybody can read the payload: " + payload);
```
**Output**:
```
same hash: false, both match: true, wrong one: false
anybody can read the payload: {"sub":"rao","role":"DOCTOR"}
```

---

## 5. JPA, Hibernate and Transactions

📖 In detail: Day 15.

### 5.1 Entity States

```
            persist()                    commit / flush → INSERT, UPDATE
 NEW ─────────────────► MANAGED ──────────────────────────────────────► database
 (transient)              │  ▲
        detach(), clear() │  │ merge()  (returns the managed copy!)
        end of transaction▼  │
                        DETACHED             remove(): MANAGED → REMOVED → DELETE
```

```java
tx("dirty checking", () -> { var p = new Patient("Asha", "ER"); em.persist(p); p.setWard("ICU"); });
Patient detached = Db.tt.execute(s -> em.find(Patient.class, 1L));
detached.setWard("OPD");                                    // nobody is watching any more
tx("merge", () -> {
    Patient managed = em.merge(detached);
    System.out.println("same object: " + (managed == detached));
});
```
**Output**:
```
-- dirty checking
SQL: insert into patients (name,ward) values (?,?)
SQL: update patients set name=?,ward=? where id=?
-- merge
SQL: select p1_0.id,p1_0.name,p1_0.ward,a1_0.patient_id,a1_0.id,a1_0.reason from patients p1_0 left join admissions a1_0 on p1_0.id=a1_0.patient_id where p1_0.id=?
same object: false
SQL: update patients set name=?,ward=? where id=?
```

**Predict first**: why is there an `UPDATE` in the first block, although nobody called `save`?

### 5.2 Relations

| Annotation | Default | Foreign key is in | Own rule |
|---|---|---|---|
| `@ManyToOne` | EAGER ⚠️ | This table (owning side) | Always set `LAZY` |
| `@OneToMany(mappedBy = …)` | LAZY | The other table | `mappedBy` = name of the field over there |
| `@OneToOne` | EAGER ⚠️ | The side with `@JoinColumn` | `LAZY`, does not work on the `mappedBy` side |
| `@ManyToMany` | LAZY | A join table | With additional columns: an entity of its own |

**Only the owning side is saved.** Those who only fill the list on the `mappedBy` side find `NULL` in the foreign key:

```java
// ❌ a.setPatient(p) is missing
tx("", () -> {
    var p = new Patient("Asha", "ICU");
    em.persist(p);
    var a = new Admission("fever");
    em.persist(a);
    p.getAdmissions().add(a);
});
tx("", () -> System.out.println("admissions with a patient: "
        + em.createQuery("select count(a) from Admission a where a.patient is not null",
        Long.class).getSingleResult()));
```
**Output**:
```
admissions with a patient: 0
```

### 5.3 N+1 and Four Solutions

| Solution | When |
|---|---|
| `JOIN FETCH` | One relation, no paging |
| `@EntityGraph` | The same, declaratively on the repository method |
| `@BatchSize` / `default_batch_fetch_size` | Several lists, or with paging |
| DTO projection | Only a few columns are shown – usually the best one |

```java
tx("", () -> {
    for (String n : List.of("Asha", "Ravi", "Meera", "John")) {
        var p = new Patient(n, "ICU");
        p.addAdmission(new Admission("a"));
        em.persist(p);
    }
});
tx("one query for all lists", () -> {
    for (var p : em.createQuery("select p from Patient p", Patient.class).getResultList()) p
            .getAdmissions().size();
});
```
**Output**:
```
-- one query for all lists
SQL: select p1_0.id,p1_0.name,p1_0.ward from patients p1_0
SQL: select a1_0.patient_id,a1_0.id,a1_0.reason from admissions a1_0 where a1_0.patient_id in (?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?)
```

The unused places in the list are filled up, so that the statement always looks the same and the database can reuse its plan.

### 5.4 Propagation

| Type | Transaction exists | No transaction |
|---|---|---|
| `REQUIRED` (default) | Join | New |
| `REQUIRES_NEW` | Pause it, new one | New |
| `NESTED` | Savepoint | New |
| `SUPPORTS` | Join | Without |
| `MANDATORY` | Join | Exception |
| `NOT_SUPPORTED` | Pause it, without | Without |
| `NEVER` | Exception | Without |

A frequent surprise with `REQUIRED`: the inner method fails, and the outer one catches the exception. It is rolled back all the same:

```java
@Service class Inner { @Transactional public void fail() { throw new IllegalStateException("inner"); } }
@Service class Outer {
    @Autowired Inner inner; @Autowired EntityManager em;
    @Transactional public void run() {
        em.persist(new Patient("Asha", "ICU"));
        try { inner.fail(); } catch (IllegalStateException e) { System.out.println("caught, I go on"); }
    }
}
try { bean(Outer.class).run(); } catch (Exception e) { System.out.println(e.getClass().getSimpleName()); }
tx("", () -> System.out.println("saved: "
        + em.createQuery("select count(p) from Patient p", Long.class).getSingleResult()));
```
**Output**:
```
caught, I go on
UnexpectedRollbackException
saved: 0
```

Both share **one** transaction. The inner proxy has marked it as *rollback-only*, and the outer one can no longer commit.

### 5.5 When `@Transactional` Does Not Work

| Case | Reason | Solution |
|---|---|---|
| Call within the same class | Past the proxy | Another bean |
| Checked exception | Default rule: commit | `rollbackFor` or unchecked |
| Exception caught inside | Spring does not see it | Pass it on or `setRollbackOnly()` |
| `private` method | Cannot be overridden by the proxy | `public` |
| New thread, `@Async`, parallel stream | Transaction belongs to the thread | Open it in the new thread |
| Object created with `new` | Not a bean | Let Spring create it |

> [!TIP]
> **From Your Project**: choose one operation in which several tables change together (for example admission or discharge) and explain where the transaction begins, where it ends, and what happens in case of an error. This one example answers half of all questions about transactions.

---

## 6. Microservices

📖 In detail: Days 17 and 18.

```
              ┌──────────────┐      login      ┌───────────────┐
 Browser ───► │ API gateway  │ ◄─────────────► │ Auth service  │
              └──┬────────┬──┘                 └───────────────┘
                 │ REST   │ REST
        ┌────────▼───┐ ┌──▼─────────┐  REST + timeout + breaker  ┌────────────┐
        │ Patients   │ │ Admissions │ ─────────────────────────► │ Insurance  │
        │ + own DB   │ │ + own DB   │                            │ (external) │
        └────────────┘ └──┬─────────┘                            └────────────┘
                          │ event "PatientDischarged"
                    ┌─────▼──────┐      ┌─────────┐   ┌────────────────┐
                    │ Broker     │ ───► │ Billing │   │ Notifications  │
                    └────────────┘ ───────────────────►                │
                                        └─────────┘   └────────────────┘
        everywhere: trace ID, metrics, central logs, configuration from outside
```

**Exercise**: draw this picture from memory and explain at each arrow what happens if the target does not answer.

| Pattern | Problem | In one sentence |
|---|---|---|
| API gateway | Many services, many clients | One entrance for routing, login, limits |
| Service discovery | Addresses change | Ask for the name, get an address |
| Circuit breaker | A dead service slows down everybody | Refuse at once after many errors, test again later |
| Bulkhead | One service uses up all threads | Own limited pool for each target |
| Retry with backoff | Short disturbances | Again with a growing, random pause; only if idempotent |
| Saga | No common transaction | Local steps plus compensations |
| Outbox | Database saved, message lost | Store the event in the same transaction |
| CQRS | Reading and writing need different things | Separate models |
| Database per service | Coupling over tables | Access only over the API |
| Strangler fig | Large old application | Replace piece by piece |

**The 12 factors in three groups**

- *Code*: one codebase, explicit dependencies, separate build, release and run
- *Environment*: configuration from outside, databases as exchangeable resources, port binding, similar environments
- *Operation*: stateless processes, scaling by number, fast start and clean stop, logs as a stream, admin tasks as single processes

**Docker in four sentences**: The `Dockerfile` describes the image. The image consists of layers and never changes. The container is a running instance. `docker compose` starts several of them together, for example application and database.

---

## 7. SQL: 15 Queries

📖 In detail: Days 11 and 12. The tables are those of Day 26, section 2.4, plus `projects`, `assignments` and `sales`.

Write each query on paper. In parentheses: what the task trains.

### 7.1 Employees with department, including those without one

*Trains: outer join*

```sql
SELECT e.name, COALESCE(d.name, '–') AS department FROM employees e LEFT JOIN departments d ON d.id = e.dept_id ORDER BY e.id;
```
**Result**:

|  name  | department |
|--------|------------|
| Asha   | IT         |
| Bilal  | IT         |
| Chitra | IT         |
| Dev    | HR         |
| Esha   | HR         |
| Farhan | Finance    |
| Gita   | Finance    |
| Hari   | –          |

`COALESCE` only for the display.

### 7.2 Number of employees per department, including empty ones

*Trains: `COUNT` of a column*

```sql
SELECT d.name, COUNT(e.id) AS people FROM departments d LEFT JOIN employees e ON e.dept_id = d.id GROUP BY d.id, d.name ORDER BY d.name;
```
**Result**:

|  name   | people |
|---------|--------|
| Finance | 2      |
| HR      | 2      |
| IT      | 3      |
| Legal   | 0      |

`COUNT(*)` would show 1 for *Legal*, because the row with `NULL` counts.

### 7.3 Pairs of employees in the same department

*Trains: self join*

```sql
SELECT a.name AS first, b.name AS second FROM employees a JOIN employees b ON a.dept_id = b.dept_id AND a.id < b.id ORDER BY a.id, b.id;
```
**Result**:

| first  | second |
|--------|--------|
| Asha   | Bilal  |
| Asha   | Chitra |
| Bilal  | Chitra |
| Dev    | Esha   |
| Farhan | Gita   |

`<` instead of `<>`, otherwise each pair appears twice.

### 7.4 Departments with an average above that of the whole company

*Trains: `HAVING` with a subquery*

```sql
SELECT d.name, AVG(e.salary) AS average FROM employees e JOIN departments d ON d.id = e.dept_id
GROUP BY d.id, d.name HAVING AVG(e.salary) > (SELECT AVG(salary) FROM employees);
```
**Result**:

| name | average  |
|------|----------|
| IT   | 100000.0 |

### 7.5 The best-paid person of each department

*Trains: correlated subquery*

```sql
SELECT e.name, e.dept_id, e.salary FROM employees e
WHERE e.salary = (SELECT MAX(x.salary) FROM employees x WHERE x.dept_id = e.dept_id) ORDER BY e.dept_id;
```
**Result**:

|  name  | dept_id | salary |
|--------|---------|--------|
| Asha   | 1       | 120000 |
| Esha   | 2       | 75000  |
| Farhan | 3       | 85000  |

With a tie, all of them appear. Hari is missing: `NULL = NULL` is not true.

### 7.6 Employees who work on no project

*Trains: `NOT EXISTS`*

```sql
SELECT e.name FROM employees e WHERE NOT EXISTS (SELECT 1 FROM assignments a WHERE a.emp_id = e.id) ORDER BY e.id;
```
**Result**:

| name |
|------|
| Dev  |
| Gita |
| Hari |

### 7.7 Top 2 salaries per department

*Trains: `DENSE_RANK`*

```sql
WITH r AS (SELECT name, dept_id, salary, DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS n FROM employees WHERE dept_id IS NOT NULL)
SELECT dept_id, n, name, salary FROM r WHERE n <= 2 ORDER BY dept_id, n, name;
```
**Result**:

| dept_id | n |  name  | salary |
|---------|---|--------|--------|
| 1       | 1 | Asha   | 120000 |
| 1       | 2 | Bilal  | 90000  |
| 1       | 2 | Chitra | 90000  |
| 2       | 1 | Esha   | 75000  |
| 2       | 2 | Dev    | 70000  |
| 3       | 1 | Farhan | 85000  |
| 3       | 2 | Gita   | 60000  |

IT has three people, because Bilal and Chitra share second place.

### 7.8 Running total of sales

*Trains: window with `ORDER BY`*

```sql
SELECT sale_date, amount, SUM(amount) OVER (ORDER BY sale_date, region) AS so_far FROM sales ORDER BY sale_date, region;
```
**Result**:

| sale_date  | amount | so_far |
|------------|--------|--------|
| 2024-01-05 | 100    | 100    |
| 2024-01-20 | 200    | 300    |
| 2024-02-03 | 150    | 450    |
| 2024-02-03 | 50     | 500    |
| 2024-02-18 | 250    | 750    |
| 2024-03-09 | 300    | 1050   |
| 2024-03-15 | 50     | 1100   |

The second column makes the order unique.

### 7.9 Change compared with the previous month

*Trains: `LAG` over groups*

```sql
WITH m AS (SELECT SUBSTR(sale_date, 1, 7) AS month, SUM(amount) AS total FROM sales GROUP BY SUBSTR(sale_date, 1, 7))
SELECT month, total, total - LAG(total) OVER (ORDER BY month) AS change,
       LEAD(total) OVER (ORDER BY month) AS next_month FROM m ORDER BY month;
```
**Result**:

|  month  | total | change | next_month |
|---------|-------|--------|------------|
| 2024-01 | 300   | NULL   | 450        |
| 2024-02 | 450   | 150    | 350        |
| 2024-03 | 350   | -100   | NULL       |

First aggregate, then compare.

### 7.10 Moving average over three sales

*Trains: frame*

```sql
SELECT sale_date, amount, ROUND(AVG(amount) OVER (ORDER BY sale_date, region ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 1) AS average_3 FROM sales ORDER BY sale_date, region;
```
**Result**:

| sale_date  | amount | average_3 |
|------------|--------|-----------|
| 2024-01-05 | 100    | 100.0     |
| 2024-01-20 | 200    | 150.0     |
| 2024-02-03 | 150    | 150.0     |
| 2024-02-03 | 50     | 133.3     |
| 2024-02-18 | 250    | 150.0     |
| 2024-03-09 | 300    | 200.0     |
| 2024-03-15 | 50     | 200.0     |

### 7.11 Sales per month with the regions as columns

*Trains: `CASE` in an aggregate*

```sql
SELECT SUBSTR(sale_date, 1, 7) AS month, SUM(CASE WHEN region = 'North' THEN amount ELSE 0 END) AS north,
       SUM(CASE WHEN region = 'South' THEN amount ELSE 0 END) AS south FROM sales GROUP BY SUBSTR(sale_date, 1, 7) ORDER BY month;
```
**Result**:

|  month  | north | south |
|---------|-------|-------|
| 2024-01 | 100   | 200   |
| 2024-02 | 400   | 50    |
| 2024-03 | 50    | 300   |

### 7.12 All people below Asha with their level

*Trains: recursive CTE*

```sql
WITH RECURSIVE t AS (SELECT id, name, 0 AS level FROM employees WHERE name = 'Asha'
  UNION ALL SELECT e.id, e.name, t.level + 1 FROM employees e JOIN t ON e.manager_id = t.id)
SELECT level, COUNT(*) AS people, GROUP_CONCAT(name, ', ') AS names FROM t GROUP BY level;
```
**Result**:

| level | people |              names               |
|-------|--------|----------------------------------|
| 0     | 1      | Asha                             |
| 1     | 5      | Bilal, Chitra, Dev, Farhan, Hari |
| 2     | 2      | Esha, Gita                       |

`STRING_AGG` in SQL Server and PostgreSQL, `GROUP_CONCAT` in MySQL and SQLite.

### 7.13 Longest series of absences per person

*Trains: gaps and islands*

```sql
WITH a AS (SELECT emp, day, JULIANDAY(day) - ROW_NUMBER() OVER (PARTITION BY emp ORDER BY day) AS grp FROM attendance WHERE status = 'A'),
     s AS (SELECT emp, MIN(day) AS first_day, COUNT(*) AS days FROM a GROUP BY emp, grp)
SELECT emp, first_day, days FROM s s1 WHERE days = (SELECT MAX(days) FROM s s2 WHERE s2.emp = s1.emp) ORDER BY emp;
```
**Result**:

| emp  | first_day  | days |
|------|------------|------|
| Asha | 2024-03-05 | 3    |
| Dev  | 2024-03-06 | 2    |

Day minus running number is constant within a series. This constant becomes the group.

### 7.14 Patients with an ICU stay but without a visit to the OPD

*Trains: set operation*

```sql
SELECT p.name FROM patients p JOIN visits v ON v.patient_id = p.id WHERE v.ward = 'ICU'
EXCEPT
SELECT p.name FROM patients p JOIN visits v ON v.patient_id = p.id WHERE v.ward = 'OPD';
```
**Result**:

*(no rows)*

Nobody: Amit and Carl were also in the OPD. An empty result can be the right one. Check it by hand.

### 7.15 Salary bands

*Trains: `CASE` in the `GROUP BY`*

```sql
SELECT CASE WHEN salary >= 100000 THEN 'high' WHEN salary >= 75000 THEN 'medium' ELSE 'low' END AS band, COUNT(*) AS people, MIN(salary) AS from_salary, MAX(salary) AS to_salary
FROM employees GROUP BY band ORDER BY from_salary DESC;
```
**Result**:

|  band  | people | from_salary | to_salary |
|--------|--------|-------------|-----------|
| high   | 1      | 120000      | 120000    |
| medium | 4      | 75000       | 90000     |
| low    | 3      | 50000       | 70000     |

SQL Server does not allow the alias in the `GROUP BY`; there you repeat the `CASE` or use a CTE.

### 7.16 Stored Procedure

T-SQL, not run here. Write it from memory and check the five marked places:

```sql
CREATE OR ALTER PROCEDURE dbo.usp_raise_salary @dept_id INT, @percent DECIMAL(5,2)
AS
BEGIN
    SET NOCOUNT ON; SET XACT_ABORT ON;                                          -- 1
    IF @percent NOT BETWEEN 0 AND 20 THROW 50010, 'Percent must be 0 to 20.', 1; -- 2
    BEGIN TRY
        BEGIN TRAN;
        UPDATE employees SET salary = salary * (1 + @percent / 100) WHERE dept_id = @dept_id;   -- 3: one statement, no cursor
        IF @@ROWCOUNT = 0 THROW 50011, 'No employees in this department.', 1;
        COMMIT;
    END TRY
    BEGIN CATCH
        IF XACT_STATE() <> 0 ROLLBACK;                                          -- 4
        THROW;                                                                  -- 5: pass it on, do not swallow it
    END CATCH
END;
```

---

## 8. SQL Theory in Short

| Topic | Answer in 20 seconds |
|---|---|
| Clustered index | The table itself, sorted by the key; only one |
| Non-clustered index | Separate structure with a pointer; many |
| Covering index | Contains all needed columns, no access to the table |
| Column order | Equality first, then range; the first column must be in the condition |
| Sargable | The column stands alone, without a function |
| 1NF / 2NF / 3NF | Single values / the whole key / nothing but the key |
| Denormalization | Deliberate copies for fast reading |
| ACID | All or nothing, rules kept, undisturbed, permanent |
| Dirty / non-repeatable / phantom | Uncommitted / changed row / new rows |
| Deadlock | Circle of locks; the database chooses a victim; repeat |
| `DELETE` / `TRUNCATE` / `DROP` | Rows / all rows / table |
| Procedure / function | Action / value in a query |
| View | Stored query without data |
| Trigger | Runs automatically with a change; hidden, so rarely |
| Primary key / unique | One, not null / several |

**Order of execution**: `FROM` → `ON`/`JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` (windows) → `DISTINCT` → `ORDER BY` → `LIMIT`.

A small experiment with the column order. For which queries does the index help?

```sql
CREATE INDEX ix ON visits(ward, admitted);
EXPLAIN QUERY PLAN SELECT id FROM visits WHERE ward = 'ICU';
EXPLAIN QUERY PLAN SELECT id FROM visits WHERE ward = 'ICU' AND admitted > '2024-01-01';
EXPLAIN QUERY PLAN SELECT id, bill FROM visits WHERE admitted > '2024-01-01';
EXPLAIN QUERY PLAN SELECT id FROM visits WHERE ward = 'ICU' ORDER BY admitted;
```
**Plan**:
```
SEARCH visits USING INDEX ix (ward=?)
SEARCH visits USING INDEX ix (ward=? AND admitted>?)
SCAN visits
SEARCH visits USING INDEX ix (ward=?)
```

The last plan contains no separate sorting: within a ward, the index is already sorted by date.

### 8.1 Rewriting Slow Queries

The interviewer shows the left-hand version and asks: "What would you improve?" Say **why** first, then the solution.

**1. A subquery for each row → one join with a group**

```sql
SELECT p.name,
       (SELECT COUNT(*) FROM visits v WHERE v.patient_id = p.id) AS visits,
       (SELECT SUM(bill) FROM visits v WHERE v.patient_id = p.id) AS total
FROM patients p ORDER BY p.id;
```
**Result**:

| name  | visits | total |
|-------|--------|-------|
| Amit  | 3      | 86500 |
| Bina  | 2      | 19100 |
| Carl  | 2      | 1200  |
| Divya | 1      | 900   |
| Emil  | 0      | NULL  |

```sql
SELECT p.name, COUNT(v.id) AS visits, SUM(v.bill) AS total
FROM patients p LEFT JOIN visits v ON v.patient_id = p.id
GROUP BY p.id, p.name ORDER BY p.id;
```
**Result**:

| name  | visits | total |
|-------|--------|-------|
| Amit  | 3      | 86500 |
| Bina  | 2      | 19100 |
| Carl  | 2      | 1200  |
| Divya | 1      | 900   |
| Emil  | 0      | NULL  |

The same result, but the visits are read only once.

**2. `OR` across two columns → two searches**

```sql
CREATE INDEX i1 ON employees(dept_id); CREATE INDEX i2 ON employees(manager_id);
SELECT id, name FROM employees WHERE dept_id = 3
UNION
SELECT id, name FROM employees WHERE manager_id = 4;
```
**Result**:

| id |  name  |
|----|--------|
| 5  | Esha   |
| 6  | Farhan |
| 7  | Gita   |

Each half can use its own index. `UNION` removes people who fulfil both conditions. Modern optimizers often do this themselves, so check the plan first.

**3. `SELECT *` → only the needed columns**

Three advantages: less data over the network, a *covering* index becomes possible, and a new column does not break the application.

**4. A loop in the application → one statement**

500 updates in a loop mean 500 trips over the network. Send one `UPDATE … WHERE id IN (…)`, or use batches with `jdbcTemplate.batchUpdate`.

### 8.2 Isolation Levels in a Table

| Level | Protects against | Price |
|---|---|---|
| Read uncommitted | Nothing | Wrong data possible |
| Read committed (default in SQL Server, Oracle, PostgreSQL) | Dirty reads | Two reads can differ |
| Repeatable read (default in MySQL) | + changed rows | More locks or versions |
| Serializable | + new rows | Waiting, deadlocks, repeating |
| Snapshot (SQL Server) | Consistent state from the start, without blocking readers | Conflict when writing, versions in `tempdb` |

---

## 9. Design Patterns and SOLID

📖 In detail: Days 21 and 22.

### 9.1 23 Patterns, One Sentence Each

| Pattern | Sentence | Where you know it from |
|---|---|---|
| **Creating** | | |
| Singleton | Exactly one object | `Runtime`, enum; Spring beans are similar |
| Factory Method | The subclass decides which object is created | `Collection.iterator()` |
| Abstract Factory | Families of matching objects | `DocumentBuilderFactory` |
| Builder | Many optional parameters, step by step | `HttpRequest.newBuilder()` |
| Prototype | Copy instead of creating anew | `clone()`, prototype scope |
| **Structure** | | |
| Adapter | Makes two interfaces fit | `InputStreamReader`, `HandlerAdapter` |
| Bridge | Separates abstraction and implementation | JDBC API and driver |
| Composite | Part and whole are treated the same | Menus, folders |
| Decorator | Adds something, same interface | `BufferedInputStream` |
| Facade | One simple entrance | Service layer, `JdbcTemplate` |
| Flyweight | Share small objects | `Integer.valueOf`, string pool |
| Proxy | Controls access, same interface | `@Transactional`, lazy loading |
| **Behaviour** | | |
| Chain of Responsibility | Pass on until somebody is responsible | Servlet filters |
| Command | An action as an object | `Runnable` |
| Interpreter | Evaluates a small language | `Pattern`, SpEL |
| Iterator | Go through without knowing the inside | `Iterator` |
| Mediator | Everybody only talks to one | `DispatcherServlet` |
| Memento | Save and restore a state | Undo |
| Observer | Informs all who are interested | `@EventListener` |
| State | Behaviour depends on the state | Order status, circuit breaker |
| Strategy | Exchangeable algorithm | `Comparator` |
| Template Method | Fixed process, variable steps | `HttpServlet.service` |
| Visitor | New operation without changing the classes | `FileVisitor` |

### 9.2 Three Look-Alikes in One Program

Decorator, proxy and strategy look similar in the code. The **purpose** makes the difference:

```java
interface Price { int of(int days); }
// strategy: WHICH calculation
class Strategies {
    static final Price NORMAL = d -> d * 1000, WEEKLY = d -> d >= 7 ? d * 800 : d * 1000;
}
// decorator: adds something
record WithTax(Price inner) implements Price { public int of(int d) { return inner.of(d) * 118 / 100; } }
class Cached implements Price {  // proxy: controls the access
    final Price inner; final Map<Integer, Integer> cache = new HashMap<>(); int calls;
    Cached(Price p) { inner = p; }
    public int of(int d) { return cache.computeIfAbsent(d, x -> { calls++; return inner.of(x); }); }
}
var p = new Cached(new WithTax(Strategies.WEEKLY));
System.out.println(p.of(7) + " " + p.of(7) + " " + p.of(2) + ", calculated " + p.calls + " times");
```
**Output**:
```
6608 6608 2360, calculated 2 times
```

### 9.3 SOLID

| Letter | Sentence | Question for my own code |
|---|---|---|
| S | One reason to change | Who can demand a change to this class? |
| O | Extend without changing | Must I touch an `if` for a new type? |
| L | A subclass must be usable everywhere | Does a method throw `UnsupportedOperationException`? |
| I | Small interfaces | Are there empty methods? |
| D | Depend on abstractions | Is there a `new` for something external? |

A single example that improves all five:

```java
interface Channel { String name(); String send(String to, String text); }  // I: small, D: abstraction
record Mail() implements Channel {
    public String name() { return "mail"; }
    public String send(String to, String t) { return "mail to " + to; }
}
// O: new class, no change; L: replaceable
record Sms() implements Channel {
    public String name() { return "sms"; }
    public String send(String to, String t) { return "sms to " + to; }
}
class Notifier {  // S: only distributes
    private final Map<String, Channel> channels;
    Notifier(List<Channel> all) { channels = all.stream().collect(Collectors.toMap(Channel::name, c -> c)); }
    String notify(String channel, String to, String text) {
        return Optional.ofNullable(channels.get(channel)).map(c -> c.send(to, text))
                .orElseThrow(() -> new IllegalArgumentException("unknown: " + channel));
    }
}
var n = new Notifier(List.of(new Mail(), new Sms()));
System.out.println(n.notify("sms", "asha", "bed ready"));
try { n.notify("fax", "x", "y"); } catch (IllegalArgumentException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
sms to asha
unknown: fax
```

### 9.4 Eight Patterns, Written in Three Minutes Each

These eight are asked for most often as code. Write each one from memory.

**1. Singleton: the two best versions**

```java
enum Registry { INSTANCE; int next; int id() { return ++next; } }
class Config {
    private Config() { }
    private static class Holder { static final Config I = new Config(); }
    static Config get() { return Holder.I; }
}
System.out.println(Registry.INSTANCE.id() + " " + Registry.INSTANCE.id() + " " + (Config.get() == Config.get()));
```
**Output**:
```
1 2 true
```

The enum is also safe against reflection and serialization. The holder is lazy and needs no lock.

**2. Builder**

```java
class Query {
    final String table; final int limit; final List<String> where;
    private Query(B b) { table = b.table; limit = b.limit; where = List.copyOf(b.where); }
    static B from(String t) { return new B(t); }
    static class B {
        final String table;
        int limit = 100;
        final List<String> where = new ArrayList<>();
        B(String t) { table = t; }
        B limit(int n) { limit = n; return this; }
        B where(String w) { where.add(w); return this; }
        Query build() { if (limit < 1) throw new IllegalStateException("limit"); return new Query(this); }
    }
    @Override public String toString() { return table + where + limit; }
}
System.out.println(Query.from("visits").where("ward = 'ICU'").limit(5).build());
```
**Output**:
```
visits[ward = 'ICU']5
```

Required values in the first method, optional ones as steps, the check in `build()`.

**3. Factory with a registry**

```java
interface Report { String render(); }
class Reports {
    private static final Map<String, Supplier<Report>> MAP = Map
            .of("pdf", () -> () -> "PDF", "csv", () -> () -> "CSV");
    static Report of(String type) {
        return Optional.ofNullable(MAP.get(type)).orElseThrow(() -> new IllegalArgumentException(type)).get();
    }
}
System.out.println(Reports.of("csv").render());
```
**Output**:
```
CSV
```

Instead of a growing `switch`.

**4. Observer**

```java
class Bus {
    private final Map<Class<?>, List<Consumer<Object>>> m = new HashMap<>();
    <T> void on(Class<T> c, Consumer<T> f) {
        m.computeIfAbsent(c, k -> new ArrayList<>()).add(o -> f.accept(c.cast(o)));
    }
    void publish(Object e) { m.getOrDefault(e.getClass(), List.of()).forEach(f -> f.accept(e)); }
}
record Admitted(String name) { }
var bus = new Bus();
bus.on(Admitted.class, a -> System.out.print("bed for " + a.name() + " | "));
bus.on(Admitted.class, a -> System.out.println("meal for " + a.name()));
bus.publish(new Admitted("Asha")); bus.publish("nobody listens");
```
**Output**:
```
bed for Asha | meal for Asha
```

This is the principle behind Spring events.

**5. Strategy as an enum**

```java
enum Discount {
    NONE(p -> p), SENIOR(p -> p * 80 / 100), CHILD(p -> p / 2);
    final IntUnaryOperator f;
    Discount(IntUnaryOperator f) { this.f = f; }
}
for (var d : Discount.values()) System.out.print(d + " " + d.f.applyAsInt(1000) + "  ");
System.out.println();
```
**Output**:
```
NONE 1000  SENIOR 800  CHILD 500  
```

Short if the strategies are fixed. If others are to add some: an interface.

**6. Decorator with functions**

```java
UnaryOperator<String> trim = String::strip, mask = s -> s.replaceAll("\\d(?=\\d{2})", "*");
Function<String, String> clean = trim.andThen(mask).andThen(s -> "[" + s + "]");
System.out.println(clean.apply("  card 12345678 "));
```
**Output**:
```
[card ******78]
```

`andThen` is a decorator for functions.

**7. Template method**

```java
abstract class Import {
    final String run(List<String> lines) {
        int ok = 0;
        for (String l : lines) if (valid(l)) { save(l); ok++; }
        return name() + ": " + ok + "/" + lines.size();
    }
    abstract String name();
    abstract boolean valid(String l);
    void save(String l) { }
}
System.out.println(new Import() {
    String name() { return "patients"; }
    boolean valid(String l) { return l.contains(";"); }
}.run(List.of("1;Asha", "broken", "2;Ravi")));
```
**Output**:
```
patients: 2/3
```

The process is `final`, the steps are open.

**8. State**

```java
enum Order {
    NEW { Order next() { return PAID; } },
    PAID { Order next() { return SENT; } },
    SENT { Order next() { throw new IllegalStateException("already sent"); } };
    abstract Order next();
}
var o = Order.NEW; o = o.next(); o = o.next(); System.out.print(o + " ");
try { o.next(); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
SENT already sent
```

Forbidden transitions are an error, and not a forgotten `if`.

### 9.5 System Design in Ten Minutes

📖 In detail: Day 22. Say these steps for a **URL shortener** from memory:

```
 1. Clarify       short link → long link; expiry? statistics? how many per day?
 2. Estimate      see the calculation below
 3. API           POST /links {url} → 201 {code}      GET /{code} → 302 Location
 4. Data          links(code PK, url, created_at, expires_at)
 5. Drawing       client → load balancer → app (stateless, several) → cache → database
 6. Go deeper     how is the code created? what if the cache fails? hot links?
 7. Weak points   single database → replica; same code twice → unique key
```

```java
long perDay = 1_000_000, readsPerWrite = 100;
System.out.printf("writes %.0f/s, reads %.0f/s, peak about %.0f/s%n", perDay / 86400.0,
        perDay * readsPerWrite / 86400.0, perDay * readsPerWrite / 86400.0 * 3);
System.out.printf("5 years: %.1f billion links, about %.0f GB with 500 bytes each%n",
        perDay * 365 * 5 / 1e9, perDay * 365 * 5 * 500 / 1e9);
String abc = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";
LongFunction<String> encode = n -> {
    var s = new StringBuilder();
    do { s.append(abc.charAt((int) (n % 62))); n /= 62; } while (n > 0);
    return s.reverse().toString();
};
System.out.println("7 characters: " + (long) Math.pow(62, 7) + " codes, ID 1000000000 → "
        + encode.apply(1_000_000_000L));
```
**Output**:
```
writes 12/s, reads 1157/s, peak about 3472/s
5 years: 1.8 billion links, about 913 GB with 500 bytes each
7 characters: 3521614606208 codes, ID 1000000000 → 15ftgG
```

| Building block | Why | Price |
|---|---|---|
| Load balancer | Several instances, failures do not matter | The application must be stateless |
| Cache | Reads are much more frequent than writes | Old data, memory, one more system |
| Replica | More reads, security against failure | Copies are slightly behind |
| Sharding | More data than one machine can hold | Joins and transactions across shards |
| Queue | Work that nobody waits for | Double messages, delay |
| CDN | Files close to the user | Invalidate when changing |

**CAP in one sentence**: if the network between two parts breaks, you must choose whether to refuse answers (consistency) or to give possibly old ones (availability).

> [!TIP]
> **From Your Project**: write one example of your own for each letter, and one pattern that you have **consciously** used. Patterns that come from Spring count, if you say it like this: "`@Transactional` uses a proxy" — not "I implemented the proxy pattern".

---

## 10. Rapid Fire: 40 Questions

Set the timer to 30 seconds per question: 20 minutes in total. Cover the right-hand column. One point for each answer that was correct **and** fast.

**Java**

| # | Question | Answer in short |
|---|---|---|
| 1 | Why is `String` immutable? | Pool, thread-safe, stored hash, safe parameters |
| 2 | `==` or `equals`? | Reference – content |
| 3 | When does a bucket become a tree? | From 8 entries on, with a table of at least 64 |
| 4 | What does `volatile` not do? | Make `count++` atomic |
| 5 | `wait` or `sleep`? | `wait` releases the lock |
| 6 | Four conditions of a deadlock? | Exclusion, hold and wait, no taking away, circle |
| 7 | PECS? | Producer extends, consumer super |
| 8 | Checked exception: example? | `IOException` |
| 9 | When does `finally` not run? | `System.exit`, crash |
| 10 | Order in the thread pool? | Core, queue, maximum, reject |

**Java 8+**

| # | Question | Answer in short |
|---|---|---|
| 11 | `map` or `flatMap`? | One to one – one to many |
| 12 | `orElse` or `orElseGet`? | Always calculated – only when empty |
| 13 | What starts a stream? | The terminal operation |
| 14 | What are records for? | Unchangeable data without boilerplate |
| 15 | What are virtual threads for? | Many tasks that wait |

**Spring**

| # | Question | Answer in short |
|---|---|---|
| 16 | Which injection, and why? | Constructor: `final`, testable, complete |
| 17 | Default scope? | `singleton`, per container |
| 18 | `@RestController`? | `@Controller` + `@ResponseBody` |
| 19 | Default rollback? | Only unchecked exceptions and `Error` |
| 20 | Why does a call within the class not work? | It does not go through the proxy |
| 21 | N+1: solution? | `JOIN FETCH`, entity graph, batch, DTO |
| 22 | Default of `@ManyToOne`? | `EAGER` |
| 23 | Filter or interceptor? | Servlet, before MVC – Spring MVC, knows the method |
| 24 | 401 or 403? | Not logged in – not allowed |
| 25 | How does my own bean replace the auto-configured one? | `@ConditionalOnMissingBean` |

**SQL**

| # | Question | Answer in short |
|---|---|---|
| 26 | `WHERE` or `HAVING`? | Before – after grouping |
| 27 | `RANK` or `DENSE_RANK`? | With a gap – without |
| 28 | How many clustered indexes? | One |
| 29 | What does non-sargable mean? | The index cannot be searched, for example a function on the column |
| 30 | `NOT IN` with `NULL`? | No rows; use `NOT EXISTS` |
| 31 | Dirty read? | Reading uncommitted data |
| 32 | 3NF? | No dependency between non-key columns |
| 33 | `UNION` or `UNION ALL`? | Without – with duplicates |
| 34 | `TRUNCATE` or `DELETE`? | Everything, fast – selected rows, logged |
| 35 | Second highest salary? | `DENSE_RANK() … = 2` |

**Microservices**

| # | Question | Answer in short |
|---|---|---|
| 36 | States of the circuit breaker? | Closed, open, half-open |
| 37 | Saga? | Local transactions + compensations |
| 38 | What does the gateway do? | Routing, login, limits |
| 39 | Why idempotent receivers? | Messages can arrive twice |
| 40 | When no microservices? | Small team, unclear borders, no automation |

| Points | Meaning |
|---|---|
| 35–40 | Ready for the last mock interview |
| 25–34 | Repeat the open ones tonight and tomorrow morning |
| Below 25 | Look at which block is weak, and read the matching day again |

---

## 11. Your Own Four Pages

The plan suggests four handwritten pages for the last day. **Writing them is the exercise**, so there is no finished version here. A finished sheet by somebody else is hardly of any use for learning.

| Page | What belongs on it | What does not |
|---|---|---|
| Java | Your ⭐ topics from Day 27, three drawings (`HashMap`, thread states, pool) | Everything that you always know |
| Spring | Life cycle, path of a request, cases without `@Transactional` | Lists of annotations |
| SQL | Order of execution, three query patterns (top n, running total, gaps) | Syntax that you never confuse |
| Design | SOLID with your own examples, five patterns from your project | All 23 patterns |

**Rules**: one page each, by hand, only keywords. If a word is not enough to remember the topic, study the topic and do not write more text.

---

## 12. Common Mistakes & Traps

### Mistake 1: Using a Stream Twice

```java
var s = Stream.of(3, 1, 2);
System.out.println(s.sorted().toList());
try { s.count(); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
[1, 2, 3]
stream has already been operated upon or closed
```

✅ Create a new stream from the source each time.

### Mistake 2: `Optional.get()` Without a Check

It is the same problem as with `null`, only with another exception. ✅ `orElseThrow(() -> new PatientNotFound(id))` says what is missing.

### Mistake 3: Side Effects in `map` or `peek`

```java
var seen = new ArrayList<Integer>();
long n = Stream.of(1, 2, 3).peek(seen::add).count();
System.out.println(n + " " + seen);
```
**Output**:
```
3 []
```

The stream already knows its size and skips `peek`. ✅ Only calculate in the pipeline, and save the result at the end.

### Mistake 4: Mixing Up `@Bean` and `@Component`

✅ `@Component` on your own class, `@Bean` on a method that creates the object.

### Mistake 5: `EAGER` as a Solution to N+1

✅ `EAGER` only moves the problem to every other query. Load it per query.

### Mistake 6: `HAVING` for Normal Conditions

`HAVING ward = 'ICU'` groups everything first and then throws it away. ✅ `WHERE`.

### Mistake 7: `LEFT JOIN` and a Condition in `WHERE`

✅ The condition for the right-hand table belongs in the `ON`.

### Mistake 8: A `BETWEEN` for Whole Days

```sql
WITH log(at) AS (VALUES ('2024-03-31 09:00'), ('2024-03-31 23:30'), ('2024-04-01 00:00'))
SELECT (SELECT COUNT(*) FROM log WHERE at BETWEEN '2024-03-01' AND '2024-03-31') AS with_between,
       (SELECT COUNT(*) FROM log WHERE at >= '2024-03-01' AND at < '2024-04-01') AS half_open;
```
**Result**:

| with_between | half_open |
|--------------|-----------|
| 0            | 2         |

✅ From inclusive, to exclusive.

### Mistake 9: Naming a Pattern Without the Problem

"I used the strategy pattern." Why? ✅ "There were three ways of calculating, and new ones came every few months. Therefore …"

### Mistake 10: Working Through Everything Again

✅ Today counts what is on your ⭐ list. Going to bed early brings more than section 13 at midnight.

---

## 13. Interview Questions & Answers

### Category A: Java 8 to 21 (11 Questions)

---

**Q1 🟢: What was new in Java 8, and why was it so important?**

**Answer**: Lambdas, streams, `Optional`, the new date API, default methods and `CompletableFuture`. For the first time, functions could be passed on like values. That changed how collections are processed.

---

**Q2 🟡: Why must variables in a lambda be *effectively final*?**

**Answer**: The lambda gets a copy of the value and may run later or in another thread. If the original could change, copy and original would contradict each other. For a counter: `AtomicInteger`, or better `reduce`.

```java
var actions = new ArrayList<Runnable>(); var sum = new AtomicInteger();
for (int i = 1; i <= 3; i++) { int n = i; actions.add(() -> sum.addAndGet(n)); }  // i itself is not allowed
actions.forEach(Runnable::run); System.out.println(sum);
```
**Output**:
```
6
```

---

**Q3 🟡: What does `this` mean in a lambda?**

**Answer**: The surrounding object. In an anonymous class, it is the anonymous object itself.

```java
class Ward { String name = "ICU"; void test() {
    Runnable lambda = () -> System.out.print(this.name + " ");
    Runnable anonymous = new Runnable() {
        String name = "inner";
        public void run() { System.out.println(this.name); }
    };
    lambda.run(); anonymous.run(); } }
new Ward().test();
```
**Output**:
```
ICU inner
```

---

**Q4 🟡: How do you write a functional interface that may throw exceptions?**

**Answer**: Your own one with `throws`, and a small adapter that turns it into a normal `Function`.

```java
interface Risky<T, R> { R apply(T t) throws Exception; }
static <T, R> Function<T, R> safe(Risky<T, R> f) {
    return t -> {
        try { return f.apply(t); } catch (Exception e) { throw new IllegalStateException("for " + t, e); }
    };
}
Function<String, Class<?>> load = safe(Class::forName);
System.out.println(load.apply("java.lang.String").getSimpleName());
try {
    load.apply("nope.X");
} catch (IllegalStateException e) {
    System.out.println(e.getMessage() + " ← " + e.getCause().getClass().getSimpleName());
}
```
**Output**:
```
String
for nope.X ← ClassNotFoundException
```

---

**Q5 🟡: How do you process a very large file with little memory?**

**Answer**: `Files.lines` reads line by line. The stream must be closed, therefore try-with-resources.

```java
Path f = Files.createTempFile("log", ".txt");
Files.write(f, List.of("INFO start", "ERROR db", "INFO ok", "ERROR net"));
try (Stream<String> lines = Files.lines(f)) {
    System.out.println(lines.filter(l -> l.startsWith("ERROR")).map(l -> l.substring(6)).toList());
}
Files.delete(f);
```
**Output**:
```
[db, net]
```

---

**Q6 🟡: `findFirst` or `findAny`?**

**Answer**: `findFirst` respects the order. `findAny` may return any hit and is therefore faster in parallel. Without parallelism, both usually return the same.

---

**Q7 🔴: What are the limits of records?**

**Answer**: No other instance fields, no superclass, always final. Lists inside remain changeable, and there is no `with` method: for a change, you create a new record.

```java
record Bed(int no, String patient) {
    Bed free() { return new Bed(no, null); }
    Bed(int no) { this(no, "nobody"); }
}
System.out.println(new Bed(7, "Asha").free() + " " + new Bed(3));
```
**Output**:
```
Bed[no=7, patient=null] Bed[no=3, patient=nobody]
```

---

**Q8 🟡: What does `var` do, and where is it not allowed?**

**Answer**: The compiler determines the type from the right-hand side; it stays fixed. Only for local variables. Not for fields, parameters, return types, or `var x = null`.

```java
var list = new ArrayList<Map<String, Integer>>(); list.add(Map.of("a", 1));
for (var e : list.getFirst().entrySet()) { var v = e.getValue(); System.out.println(e.getKey() + (v + 1)); }
```
**Output**:
```
a2
```

---

**Q9 🟡: How do you turn a list into a map with the position?**

**Answer**: With `IntStream.range` over the indexes, because a stream element does not know its position.

```java
var wards = List.of("ICU", "ER", "OPD");
Map<String, Integer> position = IntStream.range(0, wards.size()).boxed()
        .collect(Collectors.toMap(wards::get, i -> i, (a, b) -> a, LinkedHashMap::new));
System.out.println(position);
```
**Output**:
```
{ICU=0, ER=1, OPD=2}
```

---

**Q10 🟡: How do you merge two maps?**

**Answer**: With `merge` for each entry, or with a stream over both `entrySet()`s and `toMap` with a function for duplicates.

```java
var a = new TreeMap<>(Map.of("mask", 5, "glove", 2)); var b = Map.of("mask", 1, "gown", 4);
b.forEach((k, v) -> a.merge(k, v, Integer::sum));
System.out.println(a);
```
**Output**:
```
{glove=2, gown=4, mask=6}
```

---

**Q11 🔴: How does the JVM execute 10,000 virtual threads?**

**Answer**: On a few carrier threads, about as many as processors. If a virtual thread waits, its stack is moved to the heap and the carrier takes another one.

### Category B: Spring Core and Boot (8 Questions)

---

**Q12 🟢: What is the difference between IoC and DI?**

**Answer**: IoC is the principle: control lies with the container. DI is the most common way to implement it: dependencies are handed in.

---

**Q13 🟡: How do you react to an event only after the commit?**

**Answer**: With `@TransactionalEventListener`. By default it runs after the commit, so not at all if there is a rollback.

```java
record Saved(String name) { }
@Component class Mailer {
    @TransactionalEventListener void on(Saved s) { System.out.println("mail for " + s.name()); }
}
@Service class Desk {
    @Autowired ApplicationEventPublisher ev;
    @Transactional public void admit(String n, boolean fail) {
        ev.publishEvent(new Saved(n));
        System.out.println("in the transaction: " + n);
        if (fail) throw new IllegalStateException();
    }
}
bean(Desk.class).admit("Asha", false);
try {
    bean(Desk.class).admit("Ravi", true);
} catch (IllegalStateException e) { System.out.println("rollback, no mail"); }
```
**Output**:
```
in the transaction: Asha
mail for Asha
in the transaction: Ravi
rollback, no mail
```

---

**Q14 🟡: How do you run code when the application starts?**

**Answer**: `CommandLineRunner` or `ApplicationRunner` as a bean, or an `@EventListener` on `ApplicationReadyEvent`. Then all beans and proxies are ready.

```java
@Configuration class Start {
    @Bean @Order(2) CommandLineRunner second() { return a -> System.out.println("second"); }
    @Bean @Order(1) CommandLineRunner first() { return a -> System.out.println("first"); }
}
var app = new org.springframework.boot.SpringApplication(Start.class);
app.setBannerMode(org.springframework.boot.Banner.Mode.OFF);
app.setLogStartupInfo(false);
app.setWebApplicationType(org.springframework.boot.WebApplicationType.NONE);
app.run().close();
```
**Output**:
```
first
second
```

---

**Q15 🟡: `BeanFactory` or `ApplicationContext`?**

**Answer**: `BeanFactory` is the simple container that creates beans on request. `ApplicationContext` can also do events, profiles, messages and AOP, and creates singletons at startup. In practice, always the second one.

---

**Q16 🔴: What does a `BeanPostProcessor` do?**

**Answer**: It gets every bean before and after the initialization and may replace it. That is how Spring puts proxies in front of beans.

```java
interface Greeter { String hi(); }
@Component class Real implements Greeter { public String hi() { return "hi"; } }
@Component class Loud implements BeanPostProcessor {
    public Object postProcessAfterInitialization(Object b, String n) {
        return b instanceof Greeter g ? (Greeter) () -> g.hi().toUpperCase() + "!" : b;
    }
}
try (var c = new AnnotationConfigApplicationContext(Loud.class, Real.class)) {
    System.out.println(c.getBean(Greeter.class).hi());
}
```
**Output**:
```
HI!
```

---

**Q17 🟡: How do you check settings at startup?**

**Answer**: `@ConfigurationProperties` with `@Validated`. If a value is missing, the application does not start at all. That is better than an error at night.

```java
@ConfigurationProperties("mail") @Validated record MailProps(@NotBlank String host, @Min(1) int port) { }
@Configuration @EnableConfigurationProperties(MailProps.class) class Cfg { }
var runner = new org.springframework.boot.test.context.runner.ApplicationContextRunner()
        .withUserConfiguration(Cfg.class);
runner.withPropertyValues("mail.host=smtp.example.com", "mail.port=25")
        .run(c -> System.out.println(c.getBean(MailProps.class)));
runner.withPropertyValues("mail.host=", "mail.port=0")
        .run(c -> System.out.println("started: " + (c.getStartupFailure() == null)));
```
**Output**:
```
MailProps[host=smtp.example.com, port=25]
started: false
```

---

**Q18 🟡: What is a starter?**

**Answer**: A dependency that only bundles others in matching versions, for example `spring-boot-starter-web` with MVC, Jackson and Tomcat.

---

**Q19 🟡: Why should a bean have no state?**

**Answer**: A singleton is used by all threads at the same time. State belongs in local variables, in the database, or in an object that is created for each call.

```java
@Service class Totals {
    private int total;
    int bad(int... x) { total = 0; for (int i : x) { total += i; Thread.yield(); } return total; }
    int good(int... x) { int t = 0; for (int i : x) t += i; return t; }
}
try (var c = new AnnotationConfigApplicationContext(Totals.class); var pool = Executors.newFixedThreadPool(8)) {
    var b = c.getBean(Totals.class);
    int[] in = IntStream.rangeClosed(1, 100).toArray();
    var wrong = new AtomicInteger();
    var ok = new AtomicInteger();
    var jobs = IntStream.range(0, 2000).mapToObj(i -> CompletableFuture.runAsync(() -> {
        if (b.bad(in) != 5050) wrong.incrementAndGet();
        if (b.good(in) == 5050) ok.incrementAndGet();
    }, pool)).toList();
    jobs.forEach(CompletableFuture::join);
    System.out.println("with a field, errors: " + (wrong.get() > 0) + "; local, all correct: "
            + (ok.get() == 2000));
    }
```
**Output**:
```
with a field, errors: true; local, all correct: true
```

### Category C: Web and Security (8 Questions)

---

**Q20 🟡: In what order do filter and interceptor run?**

**Answer**: Filter → interceptor → controller → interceptor → filter. Like the layers of an onion.

```java
@SpringBootApplication class App implements WebMvcConfigurer {
    static final List<String> LOG = new ArrayList<>();
    @Bean Filter f() { return (q, r, c) -> { LOG.add("filter in"); c.doFilter(q, r); LOG.add("filter out"); }; }
    public void addInterceptors(InterceptorRegistry reg) { reg.addInterceptor(new HandlerInterceptor() {
        public boolean preHandle(HttpServletRequest q, HttpServletResponse r, Object h) {
            LOG.add("pre");
            return true;
        }
        public void afterCompletion(HttpServletRequest q, HttpServletResponse r, Object h, Exception e) {
            LOG.add("after");
        }
        }).excludePathPatterns("/log"); }
}
@RestController class Api {
    @GetMapping("/x") String x() { App.LOG.add("controller"); return "ok"; }
    @GetMapping("/log") String log() { return String.join(" → ", App.LOG); }
}
```
**Requests and responses**:
```http
GET /x
→ 200 OK   text/plain;charset=UTF-8
ok

GET /log
→ 200 OK   text/plain;charset=UTF-8
filter in → pre → controller → after → filter out → filter in
```

---

**Q21 🟡: What is the difference between a DTO and an entity?**

**Answer**: The entity belongs to the database, the DTO to the API. Separated, I can change the table without breaking the API, and internal fields do not get out.

---

**Q22 🟡: How do you return a page of results?**

**Answer**: With `Pageable` in Spring Data, or with `page` and `size` and an upper limit. In the answer: content, page number and total number.

```java
@SpringBootApplication class App { }
record PageOf<T>(List<T> content, int page, long total) { }
@RestController class Api { final List<Integer> all = IntStream.rangeClosed(1, 45).boxed().toList();
    @GetMapping("/items") PageOf<Integer> page(@RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "10") int size) {
        int s = Math.min(size, 20);                         // nobody may request a million rows
        return new PageOf<>(all.stream().skip((long) page * s).limit(s).toList(), page, all.size()); } }
```
**Requests and responses**:
```http
GET /items?page=4&size=10
→ 200 OK   application/json
{"content":[41,42,43,44,45],"page":4,"total":45}

GET /items?page=9
→ 200 OK   application/json
{"content":[],"page":9,"total":45}
```

---

**Q23 🟡: What does idempotent mean, and which methods are it?**

**Answer**: Executing it several times has the same effect as once. `GET`, `PUT` and `DELETE` yes, `POST` no, `PATCH` depends.

---

**Q24 🔴: Where do you store a JWT in the browser?**

**Answer**: In a cookie with `HttpOnly`, `Secure` and `SameSite`, scripts cannot read it, but then CSRF must be considered. In `localStorage`, any injected script can read it. In memory only, it is gone after reloading.

---

**Q25 🟡: What is OAuth2 in two sentences?**

**Answer**: A user allows an application to access certain data of another service, without giving it the password. The application gets an access token from the authorization server. OpenID Connect adds who the user is.

---

**Q26 🟡: How do you upload a file safely?**

**Answer**: As `MultipartFile`, with a limit for the size, a check of the type and a file name of your own. Never use the name from the client as a path.

```java
@SpringBootApplication class App { }
@RestController class Api { @PostMapping("/files") ResponseEntity<String> up(@RequestParam MultipartFile file) {
    String name = file.getOriginalFilename();
    if (!name.endsWith(".txt")) return ResponseEntity.status(415).body("only .txt");
    return ResponseEntity.ok("stored as " + UUID.nameUUIDFromBytes(name.getBytes()) + ".txt, "
            + file.getSize() + " bytes");
    } }
```
**Requests and responses**:
```http
POST /files file=@note.txt hello
Content-Type: multipart/form-data; boundary=XX
→ 200 OK   text/plain;charset=UTF-8
stored as 8d8ec6a4-1c49-3864-9a5b-1a4e72be405e.txt, 5 bytes

POST /files file=@run.exe x
Content-Type: multipart/form-data; boundary=XX
→ 415 Unsupported Media Type   text/plain;charset=UTF-8
only .txt
```

---

**Q27 🟡: How do you protect against SQL injection?**

**Answer**: Parameters instead of joined text, in JPQL, native SQL and stored procedures. For column names that come from outside, only a fixed list of allowed values.

### Category D: JPA and Transactions (7 Questions)

---

**Q28 🟡: `persist` or `merge`?**

**Answer**: `persist` makes a new object managed. `merge` copies the state of a detached object into a managed one and returns **that one**. The object passed in stays detached.

---

**Q29 🟡: What does `readOnly = true` do?**

**Answer**: Hibernate does not compare the entities at the end and does not write them. That saves time and memory for large lists.

```java
@Service class Reader {
    @Autowired EntityManager em;
    @Transactional(readOnly = true) public void change() { em.find(Patient.class, 1L).setWard("OPD"); }
}
tx("", () -> em.persist(new Patient("Asha", "ICU")));
bean(Reader.class).change();
tx("", () -> System.out.println("ward: " + em.find(Patient.class, 1L).getWard()));
```
**Output**:
```
ward: ICU
```

---

**Q30 🟡: How do you write a DTO projection?**

**Answer**: With a constructor expression in JPQL, or in Spring Data with an interface or record as the return type. Only the needed columns are read.

```java
tx("", () -> { em.persist(new Patient("Asha", "ICU")); em.persist(new Patient("Ravi", "ER")); });
tx("projection", () -> System.out.println(em
        .createQuery("select p.name from Patient p where p.ward = :w", String.class).setParameter("w",
        "ICU").getResultList()));
```
**Output**:
```
-- projection
SQL: select p1_0.name from patients p1_0 where p1_0.ward=?
[Asha]
```

---

**Q31 🟡: How do you delete or change many rows with JPA?**

**Answer**: With one JPQL statement, not in a loop. It goes past the persistence context, therefore clear it afterwards. Cascade and `@Version` do not apply.

```java
tx("", () -> { for (int i = 0; i < 3; i++) em.persist(new Patient("P" + i, "ER")); });
tx("one statement", () -> System.out.println("changed: "
        + em.createQuery("update Patient p set p.ward = 'ICU' where p.ward = 'ER'").executeUpdate()));
```
**Output**:
```
-- one statement
SQL: update patients p1_0 set ward='ICU' where p1_0.ward='ER'
changed: 3
```

---

**Q32 🔴: What is the second-level cache?**

**Answer**: A cache across transactions, for entities that are often read and rarely changed. Must be switched on for each entity. With several instances, all of them must know about changes, otherwise there is old data.

---

**Q33 🟡: How do you change the database structure in a team?**

**Answer**: With Flyway or Liquibase: numbered scripts in the repository, executed automatically at startup. In production, `ddl-auto` is `validate` or `none`, never `update`.

---

**Q34 🔴: How should `equals` look in an entity?**

**Answer**: Compare the ID, but only if it is set, and use a constant hash code. The ID is only given when saving, so a hash based on it would change while the object is already in a `HashSet`.

```java
class Doc {
    Long id;
    @Override public boolean equals(Object o) {
        return this == o || o instanceof Doc d && id != null && id.equals(d.id);
    }
    @Override public int hashCode() { return Doc.class.hashCode(); }
}
class Bad {
    Long id;
    @Override public boolean equals(Object o) { return o instanceof Bad d && Objects.equals(id, d.id); }
    @Override public int hashCode() { return Objects.hashCode(id); }
}
var a = new Doc(); var set = new HashSet<>(Set.of(a)); a.id = 1L;
var b = new Bad(); var set2 = new HashSet<>(Set.of(b)); b.id = 1L;  // saving sets the ID
System.out.println(set.contains(a) + " " + set2.contains(b));
```
**Output**:
```
true false
```

### Category E: SQL, Microservices, Design (12 Questions)

---

**Q35 🟡: What is the difference between `RANK` and `NTILE`?**

**Answer**: `RANK` numbers by value. `NTILE(n)` divides the rows into n groups of the same size, for example quarters.

```sql
SELECT name, salary, NTILE(4) OVER (ORDER BY salary DESC) AS quarter FROM employees ORDER BY salary DESC, id;
```
**Result**:

|  name  | salary | quarter |
|--------|--------|---------|
| Asha   | 120000 | 1       |
| Bilal  | 90000  | 1       |
| Chitra | 90000  | 2       |
| Farhan | 85000  | 2       |
| Esha   | 75000  | 3       |
| Dev    | 70000  | 3       |
| Gita   | 60000  | 4       |
| Hari   | 50000  | 4       |

---

**Q36 🟡: How do you insert a row or update it if it already exists?**

**Answer**: *Upsert*: `MERGE` in SQL Server and Oracle, `ON DUPLICATE KEY UPDATE` in MySQL, `ON CONFLICT` in PostgreSQL and SQLite.

```sql
CREATE TABLE stock(item TEXT PRIMARY KEY, n INT);
INSERT INTO stock VALUES ('mask', 5);
INSERT INTO stock VALUES ('mask', 3) ON CONFLICT(item) DO UPDATE SET n = n + excluded.n;
SELECT * FROM stock;
```
**Result**:

| item | n |
|------|---|
| mask | 8 |

---

**Q37 🔴: How do you prevent a double booking with SQL alone?**

**Answer**: With a condition in the `UPDATE` and a look at the number of changed rows. Or with a unique key. Checking first with a `SELECT` is not safe.

```sql
CREATE TABLE beds(no INT PRIMARY KEY, patient TEXT);
INSERT INTO beds VALUES (7, NULL);
UPDATE beds SET patient = 'Asha' WHERE no = 7 AND patient IS NULL;
SELECT changes() AS first_try;
UPDATE beds SET patient = 'Ravi' WHERE no = 7 AND patient IS NULL;
SELECT changes() AS second_try, patient FROM beds;
```
**Result**:

| first_try |
|-----------|
| 1         |

| second_try | patient |
|------------|---------|
| 0          | Asha    |

---

**Q38 🟡: How do you begin when a query is slow?**

**Answer**: Look at the execution plan: scan of a large table, wrong estimates, many lookups. Then transform the condition or add an index, measure, and check whether inserts have become slower.

---

**Q39 🔴: How do you find patients who came back within 30 days?**

**Answer**: `LAG` for the previous discharge, then filter outside. In SQL Server with `DATEDIFF`.

```sql
WITH t AS (SELECT patient_id, admitted, LAG(discharged) OVER (PARTITION BY patient_id ORDER BY admitted) AS before FROM visits)
SELECT p.name, t.before, t.admitted, CAST(JULIANDAY(t.admitted) - JULIANDAY(t.before) AS INT) AS days
FROM t JOIN patients p ON p.id = t.patient_id WHERE JULIANDAY(t.admitted) - JULIANDAY(t.before) <= 30;
```
**Result**:

| name |   before   |  admitted  | days |
|------|------------|------------|------|
| Amit | 2024-01-12 | 2024-02-10 | 29   |
| Amit | 2024-02-10 | 2024-02-15 | 5    |

---

**Q40 🟡: What is eventual consistency?**

**Answer**: After a change, not all services are at the same state immediately, but they get there after a while if nothing new happens. The user interface should show this honestly, for example with *in progress*.

---

**Q41 🔴: What happens if a consumer always fails for one message?**

**Answer**: Without a rule, it blocks the others (*poison message*). After a few attempts, it goes to a *dead letter queue*, somebody is informed, and the rest continues.

```java
var queue = new ArrayDeque<>(List.of("a", "broken", "b"));
var tries = new HashMap<String, Integer>();
var dead = new ArrayList<String>();
var done = new ArrayList<String>();
while (!queue.isEmpty()) {
    String m = queue.poll();
    try { if (m.equals("broken")) throw new IllegalStateException(); done.add(m); }
    catch (IllegalStateException e) { if (tries.merge(m, 1, Integer::sum) < 3) queue.add(m); else dead.add(m); }
}
System.out.println("done " + done + ", dead letter " + dead + ", tries " + tries);
```
**Output**:
```
done [a, b], dead letter [broken], tries {broken=3}
```

---

**Q42 🟡: Decorator or proxy?**

**Answer**: The same structure. The decorator adds a function and is chosen by the caller. The proxy controls access and is usually invisible to the caller.

---

**Q43 🟡: Factory Method or Abstract Factory?**

**Answer**: Factory Method creates one product, and the subclass decides which. Abstract Factory creates a family of matching products.

---

**Q44 🟡: Which SOLID principle is violated most often?**

**Answer**: In my view the first one: a service that checks, calculates, stores and sends. You recognize it by a constructor with ten parameters and by the *and* when you describe the class.

---

**Q45 🔴: When is a pattern harmful?**

**Answer**: When it solves a problem that does not exist. A factory for a single class only costs reading time. First the simple code, then the pattern when the second or third case comes.

---

**Q46 🟡: What is the difference between authentication at the gateway and in the service?**

**Answer**: The gateway checks whether the token is valid. The service checks whether this person may do exactly this, for example see only their own patients. The gateway cannot know that.

### Category F: Predict the Output (10 Questions)

---

**Q47 🟡: Predict the output — `compose` and `andThen`:**
```java
Function<String, String> a = s -> s + "a", b = s -> s + "b";
System.out.println(a.andThen(b).compose(b).apply("-") + " " + a.compose(a.andThen(b)).apply("-"));
```
**Answer**:
```
-bab -aba
```

`compose` runs first: b, a, b. Then: a, b and only then a.

---

**Q48 🔴: Predict the output — lazy and `peek`:**
```java
var out = new StringBuilder();
var l = Stream.of(4, 1, 3).peek(x -> out.append(x)).sorted().peek(x -> out.append("s" + x)).limit(1).toList();
System.out.println(out + " " + l);
```
**Answer**:
```
413s1 [1]
```

All three must go through before `sorted`. Afterwards, only one is still needed.

---

**Q49 🟡: Predict the output — `Optional` chain:**
```java
Optional<String> o = Optional.of("  ");
System.out.println(o.map(String::strip).filter(s -> !s.isEmpty()).or(() -> Optional.of("default"))
        .map(String::length).get() + " " + Optional.ofNullable((String) null).map(String::length).orElse(-1));
```
**Answer**:
```
7 -1
```

After `strip`, the text is empty, so the filter removes it.

---

**Q50 🟢: Predict the output — dates:**
```java
var d = LocalDate.of(2023, 12, 31);
System.out.println(d.plusDays(1).getYear() + " " + d.plusMonths(2) + " " + d.withMonth(6) + " " + d.isBefore(d));
```
**Answer**:
```
2024 2024-02-29 2023-06-30 false
```

Two months after 31 December is the end of February 2024 (leap year). June has only 30 days, so it is corrected as well.

---

**Q51 🟡: Predict the output — conditional beans:**
```java
@Configuration class Beans {
    @Bean String a() { System.out.print("a "); return "a"; }
    @Bean @org.springframework.context.annotation.Profile("!prod") Integer b() {
        System.out.print("b ");
        return 1;
    }
    @Bean @Lazy Long c() { System.out.print("c "); return 1L; }
}
try (var ctx = new AnnotationConfigApplicationContext(Beans.class)) {
    System.out.print("| " + ctx.containsBean("c") + " ");
    ctx.getBean(Long.class);
    ctx.getBean("a");
}
System.out.println();
```
**Answer**:
```
a b | true c 
```

`!prod` applies, since no profile is active. `c` is known, but is only created when requested. `a` is not created again.

---

**Q52 🔴: Predict the output — aspect order:**
```java
@Aspect @Component @Order(1) class Outer {
    @Around("execution(* Job.run())") Object a(ProceedingJoinPoint p) throws Throwable {
        System.out.print("1( ");
        Object r = p.proceed();
        System.out.print(") ");
        return r;
    }
}
@Aspect @Component @Order(2) class Inner {
    @Before("execution(* Job.run())") void b() { System.out.print("2 "); }
    @After("execution(* Job.run())") void c() { System.out.print("3 "); }
}
@Component class Job { public void run() { System.out.print("run "); } }
@Configuration @EnableAspectJAutoProxy class Cfg { }
try (var c = new AnnotationConfigApplicationContext(Cfg.class, Outer.class, Inner.class, Job.class)) {
    c.getBean(Job.class).run();
    System.out.println();
}
```
**Answer**:
```
1( 2 run 3 ) 
```

The smaller number is further outside.

---

**Q53 🔴: Predict the output — flush before a query:**
```java
tx("", () -> {
    em.persist(new Patient("Asha", "ICU"));
    System.out.print(em.createQuery("select count(p) from Patient p", Long.class).getSingleResult() + " ");
    em.persist(new Patient("Ravi", "ER"));
    em.clear();
});
tx("", () -> System.out.println(em.createQuery("select count(p) from Patient p", Long.class).getSingleResult()));
```
**Answer**:
```
1 2
```

Before a query, Hibernate writes pending changes. `clear()` does not undo the second `INSERT`: with `IDENTITY`, it was sent immediately at `persist`.

---

**Q54 🟡: Predict the output — `COUNT` with `CASE`:**
```sql
SELECT COUNT(CASE WHEN salary > 80000 THEN 1 END) AS a,
       COUNT(CASE WHEN salary > 80000 THEN 1 ELSE 0 END) AS b,
       SUM(CASE WHEN salary > 80000 THEN 1 ELSE 0 END) AS c
FROM employees;
```
**Answer**:

| a | b | c |
|---|---|---|
| 4 | 8 | 4 |

`COUNT` counts everything that is not `NULL`, so 0 as well.

---

**Q55 🔴: Predict the output — `LAST_VALUE`:**
```sql
SELECT name, salary,
       FIRST_VALUE(name) OVER (ORDER BY salary DESC, id) AS first,
       LAST_VALUE(name)  OVER (ORDER BY salary DESC, id) AS last
FROM employees WHERE dept_id = 1 ORDER BY salary DESC, id;
```
**Answer**:

|  name  | salary | first |  last  |
|--------|--------|-------|--------|
| Asha   | 120000 | Asha  | Asha   |
| Bilal  | 90000  | Asha  | Bilal  |
| Chitra | 90000  | Asha  | Chitra |

The frame ends at the current row, so `LAST_VALUE` is always yourself. It needs `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.

---

**Q56 🟡: Predict the output — `UNION` with `NULL`:**
```sql
SELECT COUNT(*) AS n FROM (SELECT NULL AS x UNION SELECT NULL UNION SELECT 1 UNION ALL SELECT 1);
```
**Answer**:

| n |
|---|
| 3 |

Set operations treat two `NULL` values as equal: `NULL` and 1 remain. `UNION ALL` adds one more 1.

---

> [!TIP]
> **Day 28 Completion Checklist** ✅
> - [ ] Know the nine functional interfaces with their method
> - [ ] Solved the ten stream problems without help
> - [ ] Can explain `filtering` as opposed to `filter` before `groupingBy`
> - [ ] Can explain why lazy evaluation can prevent parallelism
> - [ ] Drawn the bean life cycle from memory
> - [ ] Drawn the path of a request with the possible status codes
> - [ ] Can name six cases in which `@Transactional` does not work
> - [ ] Can explain entity states with the SQL statements
> - [ ] Drawn an architecture and explained at each arrow what happens in case of a failure
> - [ ] Written the 15 SQL queries on paper
> - [ ] Know the order of execution of a query
> - [ ] One sentence for each of the 23 patterns
> - [ ] One example of my own for each SOLID letter
> - [ ] At least 30 of the 40 rapid-fire questions correct
> - [ ] Written my own four pages by hand
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 29)**: Mock Interview 3 — a complete interview with introduction, technical questions, coding, design and HR round 🚀
