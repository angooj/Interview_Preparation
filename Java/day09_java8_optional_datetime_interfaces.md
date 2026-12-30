# 📘 Day 9 — Java 8 (Part 2): Optional, Date/Time API, Interface Methods & Map Additions

**Duration**: ~4.5 hours
**Goal**: Use `Optional` the way it was designed, handle dates and time zones without bugs, resolve default-method conflicts, and replace old `if (map.containsKey…)` code with the Java 8 methods.

---

## 📑 Table of Contents

1. [Optional](#1-optional)
   - 1.1 The Problem It Solves
   - 1.2 Creating an Optional
   - 1.3 Checking and Consuming
   - 1.4 Getting the Value Out — `orElse` vs `orElseGet`
   - 1.5 Transforming — `map`, `flatMap`, `filter`
   - 1.6 Java 9–11 Additions
   - 1.7 Optional With Streams
   - 1.8 Primitive Optionals
   - 1.9 Where Optional Belongs — and Where It Does Not
   - 1.10 Workshop — Removing Nested Null Checks
   - 1.11 Optional in Spring Data and Controllers
   - 1.12 Refactoring Table — Old Habit to Better Form
   - 1.13 How Optional Works Inside
2. [The Date/Time API](#2-the-datetime-api)
   - 2.1 What Was Wrong With Date and Calendar
   - 2.2 The Map of Classes
   - 2.3 LocalDate
   - 2.4 LocalTime and LocalDateTime
   - 2.5 Period vs Duration vs ChronoUnit
   - 2.6 TemporalAdjusters
   - 2.7 Formatting and Parsing
   - 2.8 Instant and Epoch Time
   - 2.9 Time Zones — ZonedDateTime and OffsetDateTime
   - 2.10 Daylight Saving Time Traps
   - 2.11 Converting From and To Legacy Classes
   - 2.12 Dates in Spring, JPA and JSON
   - 2.13 Testable Time With Clock
   - 2.14 Workshop — A Monthly Attendance Report
   - 2.15 Which Class for Which Requirement?
   - 2.16 Java Types and Database Types
   - 2.17 Date Recipes You Will Be Asked For
3. [Default & Static Methods in Interfaces](#3-default--static-methods-in-interfaces)
   - 3.1 Why Default Methods Exist
   - 3.2 Static Methods in Interfaces
   - 3.3 The Diamond Problem and the Three Rules
   - 3.4 Interface vs Abstract Class After Java 8
   - 3.5 Workshop — Default Methods in Real Designs
   - 3.6 What Compiles and What Does Not
4. [Java 8 Collection, Comparator & Map Additions](#4-java-8-collection-comparator--map-additions)
   - 4.1 Collection and List Additions
   - 4.2 Comparator Additions
   - 4.3 Map Additions — The Full Set
   - 4.4 Which Map Method When?
   - 4.5 Atomicity in ConcurrentHashMap
   - 4.6 Workshop — Java 7 Code, Rewritten
   - 4.7 Other Java 8 Additions Worth Knowing
   - 4.8 Comparators for Business Order
5. [Practice Problems — Solved](#5-practice-problems--solved)
6. [Common Mistakes & Anti-Patterns (10)](#6-common-mistakes--anti-patterns)
7. [Interview Questions & Answers (60+)](#7-interview-questions--answers)

---

## 1. Optional

### 1.1 The Problem It Solves

A method that may find nothing used to return `null`. The signature did not say so, and the compiler did not remind you:

```java
Patient p = repository.findByMrn("P999");     // may return null: nothing here tells you
System.out.println(p.getName());              // 💥 NullPointerException, maybe months later
```

> **`Optional<T>`** is a container that holds either one non-null value or nothing. As a return type it says, in the signature itself: "there may be no result, and you must deal with that."

```java
Optional<Patient> findByMrn(String mrn);      // the signature now tells the truth
```

**Analogy**: `null` is an empty parcel handed over with a smile; you find out when you open it. `Optional` is a transparent box: you can see at once whether something is inside, and it makes you decide what to do if there is not.

```
   Optional.of("Amit")            Optional.empty()
   ┌───────────────┐              ┌───────────────┐
   │ value ──► Amit│              │ value: none   │
   └───────────────┘              └───────────────┘
     isPresent() = true             isPresent() = false
```

> [!IMPORTANT]
> **`Optional` does not remove `NullPointerException` from Java.** An `Optional` variable can itself be null, and `get()` on an empty one throws `NoSuchElementException`. What it does is make absence **visible in the API** and give you tools to handle it without nested `if` statements. Say it that way; "Optional avoids NPE" on its own sounds memorised.

### 1.2 Creating an Optional

| Method | When | If the value is null |
|---|---|---|
| `Optional.of(value)` | You are certain it is not null | Throws `NullPointerException` at once |
| `Optional.ofNullable(value)` | It might be null | Returns an empty Optional |
| `Optional.empty()` | You know there is no result | — |

```java
System.out.println(Optional.of("Amit"));
System.out.println(Optional.ofNullable(null));
System.out.println(Optional.empty().isPresent());
System.out.println(Optional.of("a").equals(Optional.of("a")));
Optional.of(null);
```
**Output**:
```
Optional[Amit]
Optional.empty
false
true
Exception: java.lang.NullPointerException
```

`of()` failing fast is a feature: if null there would be a bug, you want to know at that line, not later.

### 1.3 Checking and Consuming

| Method | Since | Does |
|---|---|---|
| `isPresent()` | 8 | `true` if there is a value |
| `isEmpty()` | 11 | The opposite |
| `ifPresent(consumer)` | 8 | Runs the action only if there is a value |
| `ifPresentOrElse(consumer, runnable)` | 9 | Handles both cases |

```java
Optional<String> name = Optional.of("Amit");
Optional<String> none = Optional.empty();

name.ifPresent(n -> System.out.println("Found " + n));
none.ifPresent(n -> System.out.println("never printed"));
none.ifPresentOrElse(
    n -> System.out.println("Found " + n),
    () -> System.out.println("Not found"));
System.out.println(none.isEmpty());
```
**Output**:
```
Found Amit
Not found
true
```

> [!CAUTION]
> **`if (opt.isPresent()) { use(opt.get()); }` is a null check with extra typing.** It is legal, but it gives away every advantage. Interviewers look for it. Use `ifPresent`, `map` or `orElse…` instead.

### 1.4 Getting the Value Out — `orElse` vs `orElseGet`

| Method | If empty | Default evaluated |
|---|---|---|
| `get()` | Throws `NoSuchElementException` | — |
| `orElse(value)` | Returns `value` | **Always**, even if not needed |
| `orElseGet(supplier)` | Calls the supplier | **Only if empty** |
| `orElseThrow(supplier)` | Throws your exception | Only if empty |
| `orElseThrow()` (Java 10) | Throws `NoSuchElementException` | — |

This is the most asked `Optional` question:

```java
String loadDefault() {
    System.out.println("  ...expensive call to the database");
    return "Guest";
}
Optional<String> user = Optional.of("Amit");

System.out.println("orElse:");
System.out.println("  " + user.orElse(loadDefault()));
System.out.println("orElseGet:");
System.out.println("  " + user.orElseGet(() -> loadDefault()));
```
**Output**:
```
orElse:
  ...expensive call to the database
  Amit
orElseGet:
  Amit
```

With `orElse`, the expensive call ran although the value was present, because Java evaluates **arguments before calling the method**. `orElseGet` receives a `Supplier`, which is only called when needed.

- Use `orElse` for a constant or a value you already have: `orElse("N/A")`, `orElse(0)`
- Use `orElseGet` when computing the default costs something or has a **side effect**

> [!CAUTION]
> **`orElse` with a side effect is a real production bug.** `repository.findById(id).orElse(repository.save(new Patient()))` inserts a new row on **every** call, including when the patient exists.

```java
String findName(Map<Integer, String> db, int id) {
    return Optional.ofNullable(db.get(id))
        .orElseThrow(() -> new IllegalArgumentException("Patient not found: " + id));
}
System.out.println(findName(Map.of(1, "Amit"), 1));
findName(Map.of(1, "Amit"), 7);
```
**Output**:
```
Amit
Exception: java.lang.IllegalArgumentException: Patient not found: 7
```

> [!TIP]
> **From Your Project**: This is exactly your Healthcare service layer: `patientRepository.findById(id).orElseThrow(() -> new PatientNotFoundException(id))`, with `@RestControllerAdvice` turning the exception into a `404`. One line handles the missing case, and the controller has no `if`.

### 1.5 Transforming — `map`, `flatMap`, `filter`

If the Optional is empty, each of these simply returns an empty Optional, so a whole chain is safe.

```java
Optional<String> raw = Optional.of("  p-1024 ");
System.out.println(raw.map(String::trim).map(String::toUpperCase));
System.out.println(raw.map(String::trim).map(String::length).filter(n -> n > 10));
System.out.println(Optional.of("x").map(s -> null));
```
**Output**:
```
Optional[P-1024]
Optional.empty
Optional.empty
```

The last line matters: if the mapping function returns `null`, `map` gives an **empty** Optional and not `Optional[null]`. That is why `map` can walk through getters that may return null.

**`map` vs `flatMap`**: use `flatMap` when the function already returns an `Optional`.

```java
class Doctor {
    String name; Doctor(String n) { name = n; }
    String getName() { return name; }
}
class Patient {
    Doctor doctor; Patient(Doctor d) { doctor = d; }
    Optional<Doctor> getPrimaryDoctor() { return Optional.ofNullable(doctor); }
}
Optional<Patient> p = Optional.of(new Patient(new Doctor("Dr. Rao")));

Optional<Optional<Doctor>> nested = p.map(Patient::getPrimaryDoctor);      // awkward
Optional<Doctor> flat = p.flatMap(Patient::getPrimaryDoctor);              // right
System.out.println(nested.isPresent() + " " + flat.map(Doctor::getName).orElse("Not Assigned"));

Optional<Patient> noDoctor = Optional.of(new Patient(null));
System.out.println(noDoctor.flatMap(Patient::getPrimaryDoctor).map(Doctor::getName).orElse("Not Assigned"));
```
**Output**:
```
true Dr. Rao
Not Assigned
```

```
map      : T ──► R             result wrapped for you      Optional<R>
flatMap  : T ──► Optional<R>   not wrapped again           Optional<R>

Same rule as streams (Day 8): flatMap removes one level of nesting.
```

### 1.6 Java 9–11 Additions

```java
Optional<String> cache = Optional.empty();
Optional<String> db = Optional.of("from database");

// or(): try another Optional source, lazily (Java 9)
System.out.println(cache.or(() -> db).get());

// stream(): 0 or 1 element (Java 9)
System.out.println(Stream.of(Optional.of("a"), Optional.<String>empty(), Optional.of("c"))
    .flatMap(Optional::stream).collect(Collectors.toList()));

// isEmpty() (Java 11), orElseThrow() without arguments (Java 10)
System.out.println(cache.isEmpty() + " " + db.orElseThrow());
```
**Output**:
```
from database
[a, c]
true from database
```

| Need | Method |
|---|---|
| A default **value** | `orElse` / `orElseGet` |
| Another **Optional** to try | `or` |
| An **exception** | `orElseThrow` |

Prefer `orElseThrow()` to `get()`. They do the same thing, but the name warns the reader that it may throw.

### 1.7 Optional With Streams

```java
record Emp(String name, Optional<String> phone) {}
List<Emp> staff = List.of(new Emp("Asha", Optional.of("111")), new Emp("Bilal", Optional.empty()), new Emp("Esha", Optional.of("333")));

// Java 8
System.out.println(staff.stream().map(Emp::phone).filter(Optional::isPresent).map(Optional::get).collect(Collectors.toList()));
// Java 9+
System.out.println(staff.stream().map(Emp::phone).flatMap(Optional::stream).collect(Collectors.toList()));

// Terminal operations that return Optional
System.out.println(staff.stream().map(Emp::name).filter(n -> n.startsWith("Z")).findFirst().orElse("nobody"));
System.out.println(Stream.of(3, 9, 4).max(Comparator.naturalOrder()).get());
```
**Output**:
```
[111, 333]
[111, 333]
nobody
9
```

(The `Optional` field in this record exists only to keep the example short; see §1.9.)

### 1.8 Primitive Optionals

`OptionalInt`, `OptionalLong` and `OptionalDouble` avoid boxing. They are returned by primitive streams.

```java
OptionalInt max = IntStream.of(4, 9, 2).max();
OptionalDouble avg = IntStream.empty().average();
System.out.println(max.getAsInt() + " " + avg.orElse(0.0) + " " + avg.isPresent());
```
**Output**:
```
9 0.0 false
```

They have **no** `map`, `flatMap` or `filter`, and the getter is `getAsInt()`, not `get()`.

### 1.9 Where Optional Belongs — and Where It Does Not

| Place | Use Optional? | Why |
|---|---|---|
| **Return type** when "no result" is normal | ✅ Yes | This is what it was designed for |
| Method **parameter** | ❌ No | The caller must wrap; can still pass `null`; an overload is clearer |
| **Field** of a class or entity | ❌ No | Not `Serializable`; extra object per field; JPA cannot map it |
| **Collection** return type | ❌ No | Return an empty collection: `List.of()` |
| Elements inside a collection | ❌ No | Leave the missing elements out |
| Getter of a nullable JPA relation | ✅ Often good | Keep the field plain, return `Optional.ofNullable(doctor)` |

```java
// ❌ BAD: an Optional parameter has THREE states: null, empty, present
void search(Optional<String> ward) { }

// ✅ GOOD: overloads
void search() { }
void search(String ward) { }

// ❌ BAD                                  ✅ GOOD
// Optional<List<Patient>> findAll();      List<Patient> findAll();   // empty list = none
```

> [!NOTE]
> The JDK documentation itself says `Optional` is "primarily intended for use as a method return type where there is a clear need to represent 'no result'". Quoting the design intent settles most Optional discussions.

### 1.10 Workshop — Removing Nested Null Checks

**Task**: get the city of a patient's insurance company, or `"UNKNOWN"`. Any link in the chain may be null.

```java
class Address { String city; Address(String c) { city = c; } String getCity() { return city; } }
class Insurance { Address address; Insurance(Address a) { address = a; } Address getAddress() { return address; } }
class Pat { Insurance insurance; Pat(Insurance i) { insurance = i; } Insurance getInsurance() { return insurance; } }

// BEFORE: the "arrow" anti-pattern
String cityOld(Pat p) {
    if (p != null) {
        Insurance i = p.getInsurance();
        if (i != null) {
            Address a = i.getAddress();
            if (a != null && a.getCity() != null) {
                return a.getCity().toUpperCase();
            }
        }
    }
    return "UNKNOWN";
}

// AFTER: each step may return null, and map() handles it
String cityNew(Pat p) {
    return Optional.ofNullable(p)
        .map(Pat::getInsurance)
        .map(Insurance::getAddress)
        .map(Address::getCity)
        .map(String::toUpperCase)
        .orElse("UNKNOWN");
}

Pat full = new Pat(new Insurance(new Address("Pune")));
Pat partial = new Pat(new Insurance(null));
System.out.println(cityOld(full) + " " + cityNew(full));
System.out.println(cityOld(partial) + " " + cityNew(partial) + " " + cityNew(null));
```
**Output**:
```
PUNE PUNE
UNKNOWN UNKNOWN UNKNOWN
```

```
ofNullable(p) ─► map(getInsurance) ─► map(getAddress) ─► map(getCity) ─► orElse
   Pat              Insurance            null! ──► empty ──► empty ──► "UNKNOWN"
                                          the rest of the chain is skipped
```

> [!TIP]
> **Do not overdo it.** For a single null check, `if (x != null)` or `Objects.requireNonNullElse(x, fallback)` (Java 9) is clearer and creates no object. `Optional` pays off for chains and return types.

### 1.11 Optional in Spring Data and Controllers

```java
public interface PatientRepository extends JpaRepository<Patient, Long> {
    Optional<Patient> findByMrn(String mrn);          // zero or one row
    List<Patient> findByWard(String ward);            // many: an empty list, never Optional<List>
}

@Service
public class PatientService {
    public PatientDto get(String mrn) {
        return repository.findByMrn(mrn)
            .map(mapper::toDto)
            .orElseThrow(() -> new PatientNotFoundException(mrn));
    }

    public Patient findOrRegister(RegisterRequest r) {
        return repository.findByMrn(r.mrn())
            .orElseGet(() -> repository.save(mapper.toEntity(r)));   // ⭐ orElseGet, NOT orElse
    }
}

@GetMapping("/patients/{mrn}/doctor")
public ResponseEntity<DoctorDto> doctor(@PathVariable String mrn) {
    return ResponseEntity.of(service.findDoctor(mrn));   // 200 with a body, or 404 if empty
}
```

| Method | Returns | If there is no row |
|---|---|---|
| `findById(id)` | `Optional<T>` | Empty Optional |
| `getReferenceById(id)` (was `getOne`) | A lazy proxy | `EntityNotFoundException` on first use |
| Your `Optional<T> findByX` | `Optional<T>` | Empty; throws if **more than one** row matches |
| Your `T findByX` | `T` | `null` |

The third row is a good detail to mention: an `Optional` return type does not mean "take the first". Two matching rows cause `IncorrectResultSizeDataAccessException`. Use `findFirstBy…` if several are possible.

### 1.12 Refactoring Table — Old Habit to Better Form

| Instead of | Write |
|---|---|
| `if (o.isPresent()) return o.get(); else return x;` | `return o.orElse(x);` |
| `if (o.isPresent()) return o.get(); else return build();` | `return o.orElseGet(this::build);` |
| `if (!o.isPresent()) throw new X();` | `o.orElseThrow(X::new)` |
| `if (o.isPresent()) use(o.get());` | `o.ifPresent(this::use);` |
| `o.isPresent() ? f(o.get()) : null` | `o.map(this::f)` and keep the Optional |
| `o.map(x -> x.getOther())` where `getOther` returns Optional | `o.flatMap(X::getOther)` |
| `o.isPresent() && o.get().isActive()` | `o.filter(X::isActive).isPresent()` |
| `Optional.ofNullable(x).orElse(y)` | `x != null ? x : y`, or `Objects.requireNonNullElse(x, y)` |
| `return null;` from a method returning `Optional` | `return Optional.empty();` |

```java
Optional<Integer> bed = Optional.of(12);

String before;
if (bed.isPresent() && bed.get() > 10) {
    before = "Bed " + bed.get();
} else {
    before = "No bed";
}
String after = bed.filter(b -> b > 10).map(b -> "Bed " + b).orElse("No bed");
System.out.println(before.equals(after) + " " + after);
```
**Output**:
```
true Bed 12
```

### 1.13 How Optional Works Inside

The real class is short, and "write a simple version of `Optional`" is a fair senior question. This version shows everything that matters:

```java
final class Maybe<T> {
    private static final Maybe<?> EMPTY = new Maybe<>(null);     // ONE shared empty instance
    private final T value;                                       // null means empty
    private Maybe(T value) { this.value = value; }

    @SuppressWarnings("unchecked")
    static <T> Maybe<T> empty() { return (Maybe<T>) EMPTY; }
    static <T> Maybe<T> of(T v) { return new Maybe<>(Objects.requireNonNull(v)); }
    static <T> Maybe<T> ofNullable(T v) { return v == null ? empty() : new Maybe<>(v); }

    <R> Maybe<R> map(Function<? super T, ? extends R> f) {
        return value == null ? empty() : ofNullable(f.apply(value));      // null result → empty
    }
    @SuppressWarnings("unchecked")
    <R> Maybe<R> flatMap(Function<? super T, Maybe<? extends R>> f) {
        return value == null ? empty() : (Maybe<R>) Objects.requireNonNull(f.apply(value));
    }
    T orElse(T other) { return value != null ? value : other; }
    T orElseGet(Supplier<? extends T> s) { return value != null ? value : s.get(); }
}
System.out.println(Maybe.of("icu").map(String::toUpperCase).orElse("-"));
System.out.println(Maybe.ofNullable((String) null).map(String::length).orElse(0));
System.out.println(Maybe.empty() == Maybe.empty());
```
**Output**:
```
ICU
0
true
```

What to point out:
- `orElse` takes a **value**, `orElseGet` a **Supplier**. The laziness difference is visible in the signatures alone.
- `map` calls `ofNullable`; `flatMap` returns the function's result unchanged. That is the whole difference between them.
- Generic wildcards follow PECS (Day 5): `? super T` for input, `? extends R` for output.
- There is one shared empty instance, but `==` must still not be used: the documentation makes no promise about identity.

---

## 2. The Date/Time API

### 2.1 What Was Wrong With Date and Calendar

| Problem with `java.util.Date` / `Calendar` | `java.time` (Java 8) |
|---|---|
| **Mutable**: `date.setTime()` changes a shared object | Immutable: every change returns a new object |
| **Not thread-safe**: `SimpleDateFormat` corrupts data when shared | `DateTimeFormatter` is thread-safe |
| Month starts at **0**: January is 0 | January is 1, or `Month.JANUARY` |
| Year counts from 1900 in `new Date(y, m, d)` | Real year numbers |
| `Date` is really a timestamp, not a date | Separate types for date, time, both, and instant |
| Date arithmetic by hand with milliseconds | `plusDays`, `Period`, `Duration` |
| `java.sql.Date` extends `java.util.Date` and breaks its contract | Clean, unrelated types |

```java
Calendar c = new GregorianCalendar(2024, 1, 15);          // looks like January... it is February
System.out.println(new java.text.SimpleDateFormat("dd MMM yyyy").format(c.getTime()));
System.out.println(LocalDate.of(2024, 1, 15));

Date admission = new Date(0);
Date copy = admission;
copy.setTime(86_400_000L);                                 // changes BOTH
System.out.println(admission.getTime());
```
**Output**:
```
15 Feb 2024
2024-01-15
86400000
```

> [!IMPORTANT]
> **The `SimpleDateFormat` bug is worth telling as a story.** A `static final SimpleDateFormat` shared between request threads keeps parsing state in a field, so two threads overwrite each other. The result is wrong dates or a `NumberFormatException`, only under load. The fix is `DateTimeFormatter`, which is immutable and safe as a `static final` constant.

### 2.2 The Map of Classes

```
Does it need a time zone?
│
├─ NO ──► LocalDate          2024-03-15              birthday, admission date
│         LocalTime          09:30                   shift start
│         LocalDateTime      2024-03-15T09:30        appointment in ONE known place
│
├─ YES ─► ZonedDateTime      2024-03-15T09:30+05:30[Asia/Kolkata]   meeting across countries
│         OffsetDateTime     2024-03-15T09:30+05:30                 API / database timestamp
│
└─ A point on the timeline ─► Instant   2024-03-15T04:00:00Z        created_at, logs, events

Amounts:  Period (years, months, days)      Duration (seconds, nanos)
```

| Class | Date | Time | Zone | Typical use |
|---|---|---|---|---|
| `LocalDate` | ✅ | ❌ | ❌ | Date of birth |
| `LocalTime` | ❌ | ✅ | ❌ | Ward visiting hours |
| `LocalDateTime` | ✅ | ✅ | ❌ | A local appointment |
| `OffsetDateTime` | ✅ | ✅ | Offset only | JSON, `datetimeoffset` columns |
| `ZonedDateTime` | ✅ | ✅ | Full zone rules | Scheduling across zones |
| `Instant` | — | — | Always UTC | Audit timestamps |
| `YearMonth`, `Year`, `MonthDay` | Part | ❌ | ❌ | Card expiry, birthday |

**The naming convention** is regular across all classes:

| Prefix | Meaning | Example |
|---|---|---|
| `of` | Create from parts | `LocalDate.of(2024, 3, 15)` |
| `now` | The current value | `LocalDate.now()` |
| `parse` | From text | `LocalDate.parse("2024-03-15")` |
| `from` | Convert from another type | `LocalDate.from(zonedDateTime)` |
| `get` | Read a part | `getDayOfWeek()` |
| `with` | A **copy** with one part changed | `withDayOfMonth(1)` |
| `plus` / `minus` | A copy moved | `plusWeeks(2)` |
| `to` | Convert to another type | `toLocalDate()` |
| `at` | Combine | `date.atTime(9, 30)` |

### 2.3 LocalDate

```java
LocalDate admitted = LocalDate.of(2024, 1, 31);
System.out.println(admitted.getDayOfWeek() + " " + admitted.getMonth() + " " + admitted.lengthOfMonth());
System.out.println(admitted.plusDays(1));
System.out.println(admitted.plusMonths(1));               // there is no 31 February
System.out.println(admitted.withDayOfMonth(1));
System.out.println(admitted.isLeapYear() + " " + admitted.isBefore(LocalDate.of(2024, 2, 1)));
System.out.println(admitted);                              // unchanged: immutable
```
**Output**:
```
WEDNESDAY JANUARY 31
2024-02-01
2024-02-29
2024-01-01
true true
2024-01-31
```

`plusMonths(1)` on 31 January gives **29 February**: the result is adjusted to the last valid day. That has a consequence worth knowing:

```java
LocalDate d = LocalDate.of(2024, 1, 31);
System.out.println(d.plusMonths(1).plusMonths(1));
System.out.println(d.plusMonths(2));
```
**Output**:
```
2024-03-29
2024-03-31
```

For recurring dates (a subscription billed on the 31st), always calculate from the **original** date, not from the previous result.

**Invalid dates are rejected immediately:**

```java
LocalDate.of(2023, 2, 29);
```
**Output**:
```
Exception: java.time.DateTimeException: Invalid date 'February 29' as '2023' is not a leap year
```

### 2.4 LocalTime and LocalDateTime

```java
LocalTime shift = LocalTime.of(22, 30);
System.out.println(shift.plusHours(3));                    // wraps past midnight, no date to change
LocalDateTime start = LocalDate.of(2024, 3, 15).atTime(shift);
System.out.println(start + " -> " + start.plusHours(3));
System.out.println(start.toLocalDate() + " / " + start.toLocalTime());
System.out.println(LocalDate.of(2024, 3, 15).atStartOfDay());
System.out.println(LocalDateTime.of(2024, 3, 15, 9, 5, 30).truncatedTo(ChronoUnit.HOURS));
```
**Output**:
```
01:30
2024-03-15T22:30 -> 2024-03-16T01:30
2024-03-15 / 22:30
2024-03-15T00:00
2024-03-15T09:00
```

> [!CAUTION]
> **`LocalDateTime` is not a moment in time.** "15 March, 09:30" happens at a different instant in Mumbai and in London. If you store `LocalDateTime.now()` on servers in two regions, you cannot order the events correctly. Use `Instant` for "when did it happen".

### 2.5 Period vs Duration vs ChronoUnit

| | `Period` | `Duration` | `ChronoUnit.X.between` |
|---|---|---|---|
| Measures | Years, months, days | Seconds and nanoseconds | One total in one unit |
| Works with | `LocalDate` | `LocalTime`, `LocalDateTime`, `Instant` | Any of them |
| Example | Age: 2 years 3 months 5 days | Surgery took 2h 15m | 47 days in total |
| Text form | `P2Y3M5D` | `PT2H15M` | A `long` |

```java
LocalDate in = LocalDate.of(2024, 1, 15), out = LocalDate.of(2024, 3, 2);

Period stay = Period.between(in, out);
System.out.println(stay + " -> months " + stay.getMonths() + ", days " + stay.getDays());
System.out.println("total days: " + ChronoUnit.DAYS.between(in, out));

Duration op = Duration.between(LocalTime.of(9, 15), LocalTime.of(11, 40));
System.out.println(op + " -> " + op.toMinutes() + " min, " + op.toHours() + "h " + op.toMinutesPart() + "m");
System.out.println(Duration.ofSeconds(90).compareTo(Duration.ofMinutes(1)) > 0);
```
**Output**:
```
P1M16D -> months 1, days 16
total days: 47
PT2H25M -> 145 min, 2h 25m
true
```

> [!CAUTION]
> **`period.getDays()` is not the total number of days.** For 15 January to 2 March it returns only the *days part* (after whole months are taken out). The length of a hospital stay is `ChronoUnit.DAYS.between(in, out)`. This is probably the most common `java.time` bug, and a favourite question.

Mixing the wrong types fails at runtime:

```java
Duration.between(LocalDate.of(2024, 1, 1), LocalDate.of(2024, 1, 2));
```
**Output**:
```
Exception: java.time.temporal.UnsupportedTemporalTypeException: Unsupported unit: Seconds
```

A `LocalDate` has no seconds. Use `Period`, `ChronoUnit.DAYS`, or `atStartOfDay()` on both sides.

### 2.6 TemporalAdjusters

Named answers to questions such as "the last day of this month" or "next Monday".

```java
LocalDate d = LocalDate.of(2024, 3, 15);                  // a Friday
System.out.println(d.with(TemporalAdjusters.firstDayOfMonth()));
System.out.println(d.with(TemporalAdjusters.lastDayOfMonth()));
System.out.println(d.with(TemporalAdjusters.firstDayOfNextMonth()));
System.out.println(d.with(TemporalAdjusters.next(DayOfWeek.MONDAY)));
System.out.println(d.with(TemporalAdjusters.next(DayOfWeek.FRIDAY)) + " vs " + d.with(TemporalAdjusters.nextOrSame(DayOfWeek.FRIDAY)));
System.out.println(d.with(TemporalAdjusters.firstInMonth(DayOfWeek.TUESDAY)));
```
**Output**:
```
2024-03-01
2024-03-31
2024-04-01
2024-03-18
2024-03-22 vs 2024-03-15
2024-03-05
```

`next` always moves forward; `nextOrSame` stays if today already matches.

**Writing your own** — `TemporalAdjuster` is a functional interface:

```java
TemporalAdjuster nextWorkingDay = t -> {
    LocalDate day = LocalDate.from(t).plusDays(1);
    while (day.getDayOfWeek() == DayOfWeek.SATURDAY || day.getDayOfWeek() == DayOfWeek.SUNDAY) {
        day = day.plusDays(1);
    }
    return day;
};
System.out.println(LocalDate.of(2024, 3, 15).with(nextWorkingDay));
System.out.println(LocalDate.of(2024, 3, 18).with(nextWorkingDay));
```
**Output**:
```
2024-03-18
2024-03-19
```

> [!TIP]
> **From Your Project**: In Timesheet & Attendance, the payroll period runs from `firstDayOfMonth()` to `lastDayOfMonth()`, and a "next working day" adjuster plus a holiday table gives you the correct due date. In PL/SQL the same helpers are `TRUNC(d, 'MM')` and `LAST_DAY(d)`; mentioning both shows you know the logic, not just one API.

### 2.7 Formatting and Parsing

```java
DateTimeFormatter f = DateTimeFormatter.ofPattern("dd-MMM-yyyy HH:mm", Locale.ENGLISH);
LocalDateTime t = LocalDateTime.of(2024, 3, 5, 14, 7);
System.out.println(t.format(f));
System.out.println(LocalDateTime.parse("09-Apr-2024 08:30", f));
System.out.println(LocalDate.parse("2024-03-05"));         // ISO format needs no formatter
System.out.println(t.format(DateTimeFormatter.ISO_LOCAL_DATE));
System.out.println(t.format(DateTimeFormatter.ofPattern("EEEE, d MMMM", Locale.ENGLISH)));
```
**Output**:
```
05-Mar-2024 14:07
2024-04-09T08:30
2024-03-05
2024-03-05
Tuesday, 5 March
```

| Letter | Meaning | Example |
|---|---|---|
| `yyyy` / `uuuu` | Year | 2024 |
| `MM`, `MMM`, `MMMM` | Month | 03, Mar, March |
| `dd` / `d` | Day | 05 / 5 |
| `EEE`, `EEEE` | Weekday | Tue, Tuesday |
| **`HH`** | Hour 0–23 | 14 |
| **`hh`** with `a` | Hour 1–12 with AM/PM | 02 PM |
| **`mm`** | **Minutes** | 07 |
| `ss`, `SSS` | Seconds, milliseconds | 30, 123 |
| `XXX` | Offset | +05:30 |
| `YYYY` | **Week-based** year ⚠️ | see below |

**Two classic pattern bugs:**

```java
LocalDateTime newYear = LocalDateTime.of(2024, 12, 30, 14, 7);
System.out.println(newYear.format(DateTimeFormatter.ofPattern("yyyy-MM-dd", Locale.US)));
System.out.println(newYear.format(DateTimeFormatter.ofPattern("YYYY-MM-dd", Locale.US)));   // ❌ week-based year!
System.out.println(newYear.format(DateTimeFormatter.ofPattern("hh:mm")));                   // ❌ 2 PM without AM/PM
System.out.println(newYear.format(DateTimeFormatter.ofPattern("HH:MM")));                   // ❌ MM is the month
```
**Output**:
```
2024-12-30
2025-12-30
02:07
14:12
```

`YYYY` works for 51 weeks of the year and then prints next year's number in the last days of December. It has caused real outages.

**Parsing bad input:**

```java
try {
    LocalDate.parse("15/03/2024");
} catch (DateTimeParseException e) {
    System.out.println(e.getMessage());
}
DateTimeFormatter lenient = DateTimeFormatter.ofPattern("dd/MM/yyyy");
DateTimeFormatter strict = DateTimeFormatter.ofPattern("dd/MM/uuuu").withResolverStyle(ResolverStyle.STRICT);
System.out.println(LocalDate.parse("31/02/2024", lenient));          // silently adjusted!
try {
    LocalDate.parse("31/02/2024", strict);
} catch (DateTimeParseException e) {
    System.out.println("strict: rejected");
}
```
**Output**:
```
Text '15/03/2024' could not be parsed at index 0
2024-02-29
strict: rejected
```

> [!CAUTION]
> **The default resolver style is SMART, not STRICT.** "31/02/2024" becomes 29 February without any error. For user input use `ResolverStyle.STRICT`, and then write the year as `uuuu`, because in strict mode `yyyy` (year-of-era) also needs an era.

### 2.8 Instant and Epoch Time

An `Instant` is a point on the timeline, counted from 1970-01-01T00:00:00Z (the **epoch**), independent of any zone.

```java
Instant i = Instant.ofEpochSecond(1_710_000_000L);
System.out.println(i);
System.out.println(i.toEpochMilli());
System.out.println(i.plus(1, ChronoUnit.DAYS));
System.out.println(i.atZone(ZoneId.of("Asia/Kolkata")).toLocalDateTime());
System.out.println(i.atZone(ZoneId.of("America/New_York")).toLocalDateTime());
System.out.println(Duration.between(i, i.plusSeconds(3661)));
```
**Output**:
```
2024-03-09T16:00:00Z
1710000000000
2024-03-10T16:00:00Z
2024-03-09T21:30
2024-03-09T11:00
PT1H1M1S
```

One instant, two different local times. `Instant` cannot do `plus(1, ChronoUnit.MONTHS)`, because a month has no fixed length without a calendar and a zone; it throws `UnsupportedTemporalTypeException`.

### 2.9 Time Zones — ZonedDateTime and OffsetDateTime

```java
ZonedDateTime mumbai = ZonedDateTime.of(LocalDateTime.of(2024, 3, 15, 18, 0), ZoneId.of("Asia/Kolkata"));
System.out.println(mumbai);
System.out.println(mumbai.withZoneSameInstant(ZoneId.of("Europe/London")));   // same moment, other clock
System.out.println(mumbai.withZoneSameLocal(ZoneId.of("Europe/London")));     // same clock, other moment
System.out.println(mumbai.toOffsetDateTime());
System.out.println(mumbai.toInstant());
```
**Output**:
```
2024-03-15T18:00+05:30[Asia/Kolkata]
2024-03-15T12:30Z[Europe/London]
2024-03-15T18:00Z[Europe/London]
2024-03-15T18:00+05:30
2024-03-15T12:30:00Z
```

| | `ZonedDateTime` | `OffsetDateTime` |
|---|---|---|
| Stores | Region, e.g. `Asia/Kolkata` | A fixed offset, e.g. `+05:30` |
| Knows DST rules | ✅ | ❌ |
| Best for | Scheduling in a place | Storing and sending timestamps |
| Database type | Usually not directly mappable | `datetimeoffset` (SQL Server), `TIMESTAMP WITH TIME ZONE` |

**The rule to follow in any system**:

```
User's local time ──► convert to UTC Instant ──► store / send / compare in UTC
                                                            │
        display ◄── convert to the viewer's zone ◄──────────┘
```

### 2.10 Daylight Saving Time Traps

India has no DST, so this surprises many Indian developers working for US or UK clients. In New York on 10 March 2024, clocks jumped from 02:00 to 03:00.

```java
ZoneId ny = ZoneId.of("America/New_York");
ZonedDateTime before = ZonedDateTime.of(2024, 3, 9, 12, 0, 0, 0, ny);

System.out.println(before.plusDays(1));                    // calendar day: still noon
System.out.println(before.plus(Duration.ofHours(24)));     // 24 real hours: one o'clock
System.out.println(ZonedDateTime.of(2024, 3, 10, 2, 30, 0, 0, ny));   // 02:30 does not exist that day
```
**Output**:
```
2024-03-10T12:00-04:00[America/New_York]
2024-03-10T13:00-04:00[America/New_York]
2024-03-10T03:30-04:00[America/New_York]
```

- `plusDays(1)` keeps the **clock time**; that day had only 23 hours
- `plus(Duration.ofHours(24))` moves by **elapsed time**
- A local time inside the gap is shifted forward

For "every day at 9 AM" use `plusDays`. For "24 hours after the last dose" use `Duration`. In a hospital system that difference is not academic.

### 2.11 Converting From and To Legacy Classes

`Instant` is the bridge.

```
java.util.Date  ◄──► Instant ◄──► ZonedDateTime ──► LocalDateTime ──► LocalDate
                     Date.from()      atZone()         toLocal…()
                     toInstant()
java.sql.Date      ◄──► LocalDate          valueOf() / toLocalDate()
java.sql.Timestamp ◄──► LocalDateTime      valueOf() / toLocalDateTime()
```

```java
Date legacy = new Date(1_710_000_000_000L);
ZoneId zone = ZoneId.of("Asia/Kolkata");

LocalDateTime ldt = legacy.toInstant().atZone(zone).toLocalDateTime();
LocalDate ld = legacy.toInstant().atZone(zone).toLocalDate();
Date back = Date.from(ldt.atZone(zone).toInstant());

System.out.println(ldt + " | " + ld + " | " + back.equals(legacy));
System.out.println(java.sql.Date.valueOf(LocalDate.of(2024, 3, 15)).toLocalDate());
```
**Output**:
```
2024-03-09T21:30 | 2024-03-09 | true
2024-03-15
```

You **must** choose a zone when going from `Date` to a local type, because `Date` is an instant. Relying on `ZoneId.systemDefault()` means the answer depends on the server's settings.

> [!CAUTION]
> `java.sql.Date.toInstant()` throws `UnsupportedOperationException`, because an SQL date has no time part. Use `toLocalDate()`.

### 2.12 Dates in Spring, JPA and JSON

```java
@Entity
public class Admission {
    private LocalDate dateOfBirth;            // DATE             — JPA 2.2+ maps these directly
    private LocalDateTime appointment;        // datetime2
    private Instant createdAt;                // store in UTC

    // Old style, no longer needed with java.time:
    // @Temporal(TemporalType.TIMESTAMP) private Date createdAt;
}

public class AdmissionRequest {
    @NotNull @PastOrPresent
    private LocalDate admissionDate;          // Bean Validation understands java.time

    @JsonFormat(pattern = "dd-MM-yyyy")
    private LocalDate dischargeDate;
}

@GetMapping("/admissions")
public List<AdmissionDto> find(
    @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate from) { ... }
```

| Symptom | Cause | Fix |
|---|---|---|
| JSON shows `[2024,3,15]` | Jackson writes dates as arrays | `spring.jackson.serialization.write-dates-as-timestamps=false` (already Spring Boot's default) |
| "Java 8 date/time type not supported" | The `jackson-datatype-jsr310` module is missing | Included in `spring-boot-starter-web`; otherwise register `JavaTimeModule` |
| Dates shift by one day | Zone conversion of a plain date | Use `LocalDate` all the way through |

> [!TIP]
> **From Your Project**: Admission and discharge dates in Healthcare are `LocalDate`; the audit log's "who changed this and when" is an `Instant` in UTC. If the interviewer asks why they differ: a date of birth must never move because of a time zone, and an audit event must always be comparable across servers.

### 2.13 Testable Time With Clock

`LocalDate.now()` inside business logic makes a test that passes today and fails tomorrow. Inject a `Clock`:

```java
class DischargeService {
    private final Clock clock;
    DischargeService(Clock clock) { this.clock = clock; }
    boolean isOverdue(LocalDate planned) { return planned.isBefore(LocalDate.now(clock)); }
}
Clock fixed = Clock.fixed(Instant.parse("2024-03-15T10:00:00Z"), ZoneId.of("Asia/Kolkata"));
DischargeService service = new DischargeService(fixed);
System.out.println(service.isOverdue(LocalDate.of(2024, 3, 14)) + " " + service.isOverdue(LocalDate.of(2024, 3, 15)));
```
**Output**:
```
true false
```

In Spring, declare `@Bean Clock clock() { return Clock.systemUTC(); }` and inject it. The test passes a fixed clock.

### 2.14 Workshop — A Monthly Attendance Report

This is close to real work on the Timesheet project: given punches, compute hours, overtime and late arrivals.

```java
record Punch(LocalDateTime in, LocalDateTime out) {}

List<Punch> punches = List.of(
    new Punch(LocalDateTime.of(2024, 3, 13, 9, 5),  LocalDateTime.of(2024, 3, 13, 18, 0)),
    new Punch(LocalDateTime.of(2024, 3, 14, 9, 40), LocalDateTime.of(2024, 3, 14, 17, 30)),
    new Punch(LocalDateTime.of(2024, 3, 15, 22, 0), LocalDateTime.of(2024, 3, 16, 7, 30)));

Duration standard = Duration.ofHours(8);
LocalTime shiftStart = LocalTime.of(9, 0);
Duration grace = Duration.ofMinutes(15);

Duration total = Duration.ZERO, overtime = Duration.ZERO;
int late = 0;
for (Punch p : punches) {
    Duration worked = Duration.between(p.in(), p.out());
    total = total.plus(worked);
    if (worked.compareTo(standard) > 0) overtime = overtime.plus(worked.minus(standard));
    boolean dayShift = p.in().toLocalTime().isBefore(LocalTime.NOON);
    if (dayShift && p.in().toLocalTime().isAfter(shiftStart.plus(grace))) late++;
}
System.out.println("total    " + total.toHours() + "h " + total.toMinutesPart() + "m");
System.out.println("overtime " + overtime.toHours() + "h " + overtime.toMinutesPart() + "m");
System.out.println("late     " + late);
```
**Output**:
```
total    26h 15m
overtime 2h 25m
late     1
```

**Design points to mention**:
1. `Duration` is immutable, so `total.plus(worked)` without assigning the result does nothing. This is the same trap as `String.concat`.
2. Compare durations with `compareTo`, or `isNegative()` after `minus`, not by comparing `toHours()`: 8h 30m and 8h 05m both give `8`.
3. Punch times carry a **date**, so the night shift needs no special case.
4. If the company has staff in several countries, store punches as `Instant` plus the employee's zone.

```java
// Splitting a night shift at midnight, when each calendar day is paid separately
LocalDateTime in = LocalDateTime.of(2024, 3, 15, 22, 0), out = LocalDateTime.of(2024, 3, 16, 7, 30);
LocalDateTime midnight = in.toLocalDate().plusDays(1).atStartOfDay();
System.out.println(Duration.between(in, midnight) + " on day 1, " + Duration.between(midnight, out) + " on day 2");
```
**Output**:
```
PT2H on day 1, PT7H30M on day 2
```

### 2.15 Which Class for Which Requirement?

Interviewers often phrase this as a quick scenario round.

| Requirement | Class | Reason |
|---|---|---|
| Patient's date of birth | `LocalDate` | No time, no zone |
| "Pharmacy opens at 08:00" | `LocalTime` | Repeats every day |
| Row `created_at` | `Instant` | A point on the timeline |
| Appointment at a clinic in Pune | `LocalDateTime` + the clinic's zone | Wall-clock time matters to people |
| Video call between Pune and Boston | `ZonedDateTime` | DST rules apply |
| Timestamp in a REST response | `OffsetDateTime` or `Instant` | ISO-8601 with an offset |
| Credit card expiry | `YearMonth` | There is no day |
| Birthday reminder | `MonthDay` | There is no year |
| Age of a patient | `Period` | Years, months, days |
| Length of a surgery | `Duration` | Hours and minutes |
| Days until discharge | `ChronoUnit.DAYS.between` | One total number |
| Measuring execution time | `System.nanoTime()` | The wall clock can jump |

```java
System.out.println(YearMonth.of(2024, 2).atEndOfMonth());
System.out.println(MonthDay.of(2, 29).isValidYear(2023));
System.out.println(YearMonth.parse("2026-08").isAfter(YearMonth.of(2024, 3)));
```
**Output**:
```
2024-02-29
false
true
```

### 2.16 Java Types and Database Types

| SQL Server | Oracle | MySQL | Java |
|---|---|---|---|
| `date` | — (`DATE` includes time!) | `DATE` | `LocalDate` |
| `time` | — | `TIME` | `LocalTime` |
| `datetime2` | `TIMESTAMP`, `DATE` | `DATETIME` | `LocalDateTime` |
| `datetimeoffset` | `TIMESTAMP WITH TIME ZONE` | — (use UTC in `DATETIME`) | `OffsetDateTime` |

> [!CAUTION]
> **Oracle's `DATE` contains a time.** `WHERE punch_date = DATE '2024-03-15'` therefore misses every row that has a time later than midnight. Compare a range instead: `punch_date >= DATE '2024-03-15' AND punch_date < DATE '2024-03-16'`. This applies directly to the Timesheet project, and the half-open range is also the index-friendly form (Day 12).

**Half-open ranges** (`start <= x < end`) are the safest way to express periods in Java as well:

```java
LocalDate day = LocalDate.of(2024, 3, 15);
LocalDateTime from = day.atStartOfDay(), to = day.plusDays(1).atStartOfDay();
LocalDateTime event = LocalDateTime.of(2024, 3, 15, 23, 59, 59, 999_999_999);
System.out.println(!event.isBefore(from) && event.isBefore(to));
```
**Output**:
```
true
```

Writing the end as `23:59:59` loses the last second of the day. With `< next midnight` nothing can fall into a gap.

### 2.17 Date Recipes You Will Be Asked For

```java
LocalDate d = LocalDate.of(2024, 5, 17);                       // a Friday

// Start and end of the week (Monday to Sunday)
System.out.println("week     " + d.with(TemporalAdjusters.previousOrSame(DayOfWeek.MONDAY)) + " .. " + d.with(TemporalAdjusters.nextOrSame(DayOfWeek.SUNDAY)));

// Quarter, and its first day
int quarter = d.get(IsoFields.QUARTER_OF_YEAR);
LocalDate qStart = d.with(d.getMonth().firstMonthOfQuarter()).withDayOfMonth(1);
System.out.println("quarter  Q" + quarter + " from " + qStart);

// Indian financial year (April to March)
int fy = d.getMonthValue() >= 4 ? d.getYear() : d.getYear() - 1;
System.out.println("fin.year " + fy + "-" + (fy + 1));

// Last working day of the month
LocalDate last = d.with(TemporalAdjusters.lastDayOfMonth());
while (last.getDayOfWeek().getValue() > 5) last = last.minusDays(1);
System.out.println("salary   " + last + " " + last.getDayOfWeek());

// ISO week number, day of year
System.out.println("iso week " + d.get(IsoFields.WEEK_OF_WEEK_BASED_YEAR) + ", day " + d.getDayOfYear());
```
**Output**:
```
week     2024-05-13 .. 2024-05-19
quarter  Q2 from 2024-04-01
fin.year 2024-2025
salary   2024-05-31 FRIDAY
iso week 20, day 138
```

**Accepting several input formats** (common when files come from different clients):

```java
List<DateTimeFormatter> accepted = List.of(
    DateTimeFormatter.ISO_LOCAL_DATE,
    DateTimeFormatter.ofPattern("dd/MM/uuuu").withResolverStyle(ResolverStyle.STRICT),
    DateTimeFormatter.ofPattern("d MMM uuuu", Locale.ENGLISH).withResolverStyle(ResolverStyle.STRICT));

Optional<LocalDate> parseAny(String text) {
    for (DateTimeFormatter f : accepted) {
        try { return Optional.of(LocalDate.parse(text, f)); }
        catch (DateTimeParseException ignored) { /* try the next format */ }
    }
    return Optional.empty();
}
for (String s : List.of("2024-03-15", "15/03/2024", "5 Mar 2024", "31/02/2024")) {
    System.out.println(s + " -> " + parseAny(s).map(LocalDate::toString).orElse("REJECTED"));
}
```
**Output**:
```
2024-03-15 -> 2024-03-15
15/03/2024 -> 2024-03-15
5 Mar 2024 -> 2024-03-05
31/02/2024 -> REJECTED
```

This is one of the few places where an ignored exception is acceptable: failing to match one format is an expected outcome, and the method reports the overall failure through an empty `Optional`.

> [!CAUTION]
> **Never accept both `dd/MM/yyyy` and `MM/dd/yyyy`.** "03/04/2024" is valid in both and means two different days. For a hospital this is a patient-safety issue. Agree on one format with the client, preferably ISO `yyyy-MM-dd`.

**Generating a schedule** — medication every 8 hours, six doses:

```java
LocalDateTime firstDose = LocalDateTime.of(2024, 3, 15, 6, 0);
DateTimeFormatter f = DateTimeFormatter.ofPattern("dd MMM HH:mm", Locale.ENGLISH);
System.out.println(Stream.iterate(firstDose, t -> t.plusHours(8)).limit(6).map(f::format).collect(Collectors.joining(", ")));
```
**Output**:
```
15 Mar 06:00, 15 Mar 14:00, 15 Mar 22:00, 16 Mar 06:00, 16 Mar 14:00, 16 Mar 22:00
```

**Countdown in readable form:**

```java
Duration left = Duration.ofSeconds(200_000);
System.out.printf("%d days %02d:%02d:%02d%n", left.toDays(), left.toHoursPart(), left.toMinutesPart(), left.toSecondsPart());
```
**Output**:
```
2 days 07:33:20
```

The `to…Part()` methods arrived in Java 9. On Java 8 you calculate the remainder: `left.toMinutes() % 60`.

---

## 3. Default & Static Methods in Interfaces

### 3.1 Why Default Methods Exist

> A **default method** is an interface method **with a body**. Classes that implement the interface inherit it and may override it.

Before Java 8, adding a method to an interface broke every class that implemented it. The JDK team wanted `Collection.stream()` and `Iterable.forEach()`, but thousands of third-party classes implement `Collection`. Default methods solved it: old classes keep compiling and simply inherit the new behaviour. The formal phrase is **backward-compatible interface evolution**.

```java
interface Notifier {
    void send(String message);                       // abstract: must be implemented

    default void sendAll(List<String> messages) {    // default: inherited for free
        messages.forEach(this::send);                // may call the abstract method
    }
}

class SmsNotifier implements Notifier {              // written before sendAll existed: still compiles
    public void send(String m) { System.out.println("SMS: " + m); }
}
class EmailNotifier implements Notifier {            // overrides it with something better
    public void send(String m) { System.out.println("Email: " + m); }
    @Override public void sendAll(List<String> ms) { send(String.join(" + ", ms)); }
}

new SmsNotifier().sendAll(List.of("Admitted", "Bed 12"));
new EmailNotifier().sendAll(List.of("Admitted", "Bed 12"));
```
**Output**:
```
SMS: Admitted
SMS: Bed 12
Email: Admitted + Bed 12
```

**Rules**:
- Written with the `default` keyword; always `public` (you may leave `public` out)
- Can call the interface's abstract methods, other defaults, and `static` methods
- Cannot access instance fields, because an interface has none
- Cannot override `equals`, `hashCode` or `toString`: that is a compile error

Why not `toString`? Because every class already inherits it from `Object`, and "class wins" (Rule 1 below) means a default version could never be used. The compiler refuses it instead of misleading you.

**Default methods you already use**:

| Interface | Default methods added in Java 8 |
|---|---|
| `Iterable` | `forEach` |
| `Collection` | `stream`, `parallelStream`, `removeIf` |
| `List` | `sort`, `replaceAll` |
| `Map` | `getOrDefault`, `putIfAbsent`, `compute…`, `merge`, `forEach`, `replaceAll` |
| `Comparator` | `reversed`, `thenComparing` |
| `Iterator` | `remove` (throws by default), `forEachRemaining` |

`Iterator.remove()` is a nice detail: before Java 8 every iterator had to implement it, usually just to throw `UnsupportedOperationException`. Now that is the default.

### 3.2 Static Methods in Interfaces

```java
interface Mrn {
    String value();

    static boolean isValid(String s) {
        return s != null && s.matches("P-\\d{4}");
    }
    static Mrn of(String s) {                        // factory method on the interface itself
        if (!isValid(s)) throw new IllegalArgumentException("Bad MRN: " + s);
        return () -> s;                              // Mrn is functional: a lambda implements it
    }
}
System.out.println(Mrn.isValid("P-1024") + " " + Mrn.isValid("1024"));
System.out.println(Mrn.of("P-0007").value());
```
**Output**:
```
true false
P-0007
```

**They are not inherited.** You must call them through the interface name:

```java
interface Greeter { static String hello() { return "hello"; } }
class Impl implements Greeter { }

System.out.println(Greeter.hello());    // ✅
// ❌ Impl.hello();                     // cannot find symbol
// ❌ new Impl().hello();               // cannot find symbol
```
**Output**:
```
hello
```

| | Static method in a **class** | Static method in an **interface** |
|---|---|---|
| Inherited by subclasses / implementers | ✅ Yes | ❌ No |
| Call through an instance | Allowed (bad style) | ❌ Compile error |
| Overriding | Hidden, not overridden | Not possible |

Before Java 8, helper methods needed a companion class: `Collection` had `Collections`, `Path` had `Paths`. Now the helpers can live in the interface: `List.of`, `Comparator.comparing`, `Path.of`.

**Private interface methods (Java 9)** let default methods share code without exposing it:

```java
interface AuditLog {
    default String info(String m)  { return format("INFO", m); }
    default String error(String m) { return format("ERROR", m); }
    private String format(String level, String m) { return "[" + level + "] " + m; }
}
System.out.println(new AuditLog() { }.error("disk full"));
```
**Output**:
```
[ERROR] disk full
```

### 3.3 The Diamond Problem and the Three Rules

A class can implement two interfaces that have a default method with the **same signature**. Which one wins?

```
        «interface» Printable              «interface» Exportable
        default describe()                 default describe()
                    ▲                          ▲
                    └────────────┬─────────────┘
                          class Report
                         describe() → ???
```

```java
interface Printable  { default String describe() { return "printable"; } }
interface Exportable { default String describe() { return "exportable"; } }

// ❌ class Report implements Printable, Exportable { }
//    "types Printable and Exportable are incompatible;
//     class Report inherits unrelated defaults for describe()"

class Report implements Printable, Exportable {
    @Override
    public String describe() {                       // ✅ you decide
        return Printable.super.describe() + " and " + Exportable.super.describe();
    }
}
System.out.println(new Report().describe());
```
**Output**:
```
printable and exportable
```

`Printable.super.describe()` is the syntax for choosing one interface's default. It works only for an interface the class **directly** implements.

**The three resolution rules, in order**:

| # | Rule | Example |
|---|---|---|
| 1 | **Classes win.** A method from a class or superclass beats any interface default | Below, `Base.id()` |
| 2 | **The most specific interface wins.** A sub-interface beats its parent | Below, `Child.id()` |
| 3 | **Otherwise you must override** and choose | `Report` above |

```java
// Rule 1: the superclass wins, even though the default looks "closer"
interface HasId { default String id() { return "interface"; } }
class Base { public String id() { return "class"; } }
class Entity extends Base implements HasId { }
System.out.println(new Entity().id());

// Rule 2: the more specific interface wins
interface Parent { default String id() { return "parent"; } }
interface Child extends Parent { default String id() { return "child"; } }
class Both implements Parent, Child { }
System.out.println(new Both().id());
```
**Output**:
```
class
child
```

**What if one of them is abstract?** Suppose one interface has a default and an unrelated one declares the same method as **abstract**. The class must still implement it: the default does not automatically fill in for the other interface.

> [!NOTE]
> **Is this multiple inheritance?** Java now has multiple inheritance of **behaviour** (through default methods), but still not of **state**: interfaces have no instance fields. The dangerous half of the C++ diamond, two copies of the same field, cannot happen.

> [!TIP]
> **From Your Project**: In Healthcare, documents implement `Signable` and `Printable`. If both had a default `getDocumentTitle()`, `ConsentForm` would not compile until it chose one. Using your own class names in the answer proves you understand it better than reciting "diamond problem".

### 3.4 Interface vs Abstract Class After Java 8

| Feature | Interface (Java 8+) | Abstract class |
|---|---|---|
| Methods with a body | `default`, `static`, `private` (9) | Any |
| Instance fields (state) | ❌ Only `public static final` constants | ✅ Yes |
| Constructor | ❌ No | ✅ Yes |
| Multiple inheritance | ✅ Implement many | ❌ Extend one |
| Method visibility | `public` (or `private` since 9) | Any |
| Usable with a lambda | ✅ If functional | ❌ Never |
| Models | A **capability**: "can be signed" | A **base type**: "is an assessment" |

"Interfaces can have method bodies now, so when do I still need an abstract class?" When you need **state, a constructor or protected members** shared by the subclasses. If you need neither, prefer the interface.

### 3.5 Workshop — Default Methods in Real Designs

**Design 1 — Evolving a published interface without breaking anyone**

```java
// Version 1, already implemented by five other teams
interface PatientExporter {
    String export(String patientId);
}

// Version 2: a batch method. As an abstract method it would break all five teams.
interface PatientExporterV2 {
    String export(String patientId);

    default List<String> exportAll(List<String> ids) {
        return ids.stream().map(this::export).collect(Collectors.toList());
    }
}
PatientExporterV2 csv = id -> id + ";csv";                  // still a functional interface
System.out.println(csv.exportAll(List.of("P1", "P2")));
```
**Output**:
```
[P1;csv, P2;csv]
```

**Design 2 — Template Method with an interface**

```java
interface AssessmentProcessor {
    int score(Map<String, Integer> answers);                 // the step that varies

    default String process(Map<String, Integer> answers) {   // the fixed algorithm
        if (answers.isEmpty()) return "REJECTED: no answers";
        int s = score(answers);
        return level(s) + " (" + s + ")";
    }
    default String level(int s) { return s >= 10 ? "HIGH" : "LOW"; }   // an optional hook
}

class PainAssessment implements AssessmentProcessor {
    public int score(Map<String, Integer> a) { return a.values().stream().mapToInt(Integer::intValue).sum(); }
}
class FallRisk implements AssessmentProcessor {
    public int score(Map<String, Integer> a) { return a.getOrDefault("mobility", 0) * 3; }
    @Override public String level(int s) { return s >= 6 ? "AT RISK" : "SAFE"; }
}
System.out.println(new PainAssessment().process(Map.of("back", 4, "leg", 7)));
System.out.println(new FallRisk().process(Map.of("mobility", 2)));
System.out.println(new FallRisk().process(Map.of()));
```
**Output**:
```
HIGH (11)
AT RISK (6)
REJECTED: no answers
```

With an abstract class, `process()` could be `final` so nobody changes the algorithm. An interface default cannot be `final`. If protecting the algorithm matters, that is a good reason to choose the abstract class.

**Design 3 — Composable rules (the way `Predicate` and `Comparator` are built)**

```java
@FunctionalInterface
interface Rule {
    Optional<String> check(Map<String, String> form);        // empty = valid, otherwise the error

    default Rule and(Rule next) {
        return form -> {
            Optional<String> first = check(form);
            return first.isPresent() ? first : next.check(form);
        };
    }
    static Rule required(String field) {
        return form -> form.getOrDefault(field, "").isEmpty() ? Optional.of(field + " is required") : Optional.empty();
    }
    static Rule matches(String field, String regex) {
        return form -> form.get(field).matches(regex) ? Optional.empty() : Optional.of(field + " is invalid");
    }
}
Rule admission = Rule.required("name").and(Rule.required("phone")).and(Rule.matches("phone", "\\d{10}"));
System.out.println(admission.check(Map.of("name", "Amit")));
System.out.println(admission.check(Map.of("name", "Amit", "phone", "123")));
System.out.println(admission.check(Map.of("name", "Amit", "phone", "9876543210")));
```
**Output**:
```
Optional[phone is required]
Optional[phone is invalid]
Optional.empty
```

One abstract method, one default for composition, static factories for the common cases: this is the pattern behind `Comparator.comparing(...).thenComparing(...)`. If you can write this on a whiteboard, no interface question will trouble you.

### 3.6 What Compiles and What Does Not

| Code in an interface | Compiles? | Reason |
|---|---|---|
| `void run();` | ✅ | Abstract, implicitly `public` |
| `default void run() { }` | ✅ | |
| `default void run();` | ❌ | A default method needs a body |
| `void run() { }` | ❌ | A body needs `default`, `static` or `private` |
| `static void run() { }` | ✅ | |
| `private void run() { }` | ✅ Java 9+ | A helper for other default methods |
| `protected void run();` | ❌ | Only `public` and `private` are allowed |
| `default final void run() { }` | ❌ | Defaults must stay overridable |
| `default synchronized void run() { }` | ❌ | Locking belongs to the implementing class |
| `default String toString() { … }` | ❌ | `Object` methods always win |
| `int LIMIT = 5;` | ✅ | Implicitly `public static final` |
| `int limit;` | ❌ | A constant must be initialised |

**Re-abstracting**: an interface or abstract class may turn a default method back into an abstract one, forcing implementers to write it.

```java
interface Exporter { default String format() { return "csv"; } }
interface StrictExporter extends Exporter { String format(); }        // abstract again

class PdfExporter implements StrictExporter {
    public String format() { return "pdf"; }                          // now mandatory
}
System.out.println(new PdfExporter().format());
```
**Output**:
```
pdf
```

**An abstract class method beats a default too.** This surprises people, because the default "has a body":

```java
interface Named { default String name() { return "default"; } }
abstract class Unit { public abstract String name(); }

// ❌ class Ward extends Unit implements Named { }
//    "Ward is not abstract and does not override abstract method name() in Unit"
class Ward extends Unit implements Named {
    public String name() { return "ward, but could reuse: " + Named.super.name(); }
}
System.out.println(new Ward().name());
```
**Output**:
```
ward, but could reuse: default
```

Rule 1, "classes win", does not ask whether the class method has a body.

---

## 4. Java 8 Collection, Comparator & Map Additions

### 4.1 Collection and List Additions

| Method | On | Replaces |
|---|---|---|
| `forEach(Consumer)` | `Iterable` | A simple for-each loop |
| `removeIf(Predicate)` | `Collection` | An `Iterator` with `it.remove()` |
| `replaceAll(UnaryOperator)` | `List` | A loop with `list.set(i, …)` |
| `sort(Comparator)` | `List` | `Collections.sort(list, c)` |

```java
List<String> wards = new ArrayList<>(List.of("icu", "opd", "er", "lab"));
boolean changed = wards.removeIf(w -> w.length() < 3);
wards.replaceAll(String::toUpperCase);
wards.sort(Comparator.reverseOrder());
wards.forEach(w -> System.out.print(w + " "));
System.out.println(changed);
```
**Output**:
```
OPD LAB ICU true
```

`removeIf` on an `ArrayList` is also **faster** than removing with an iterator. The iterator shifts the rest of the array on every removal, O(n²) in the worst case; `removeIf` marks the elements first and compacts once, O(n).

```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
for (Integer n : list) {
    if (n == 1) list.remove(n);        // ❌ ConcurrentModificationException
}
```
**Output**:
```
Exception: java.util.ConcurrentModificationException
```

### 4.2 Comparator Additions

```java
record Emp(String name, String dept, Integer salary) {}
List<Emp> emps = new ArrayList<>(List.of(
    new Emp("Bilal", "IT", 75), new Emp("asha", "IT", 90), new Emp("Chitra", "HR", 50), new Emp("Dev", "HR", null)));

// One field
emps.sort(Comparator.comparing(Emp::name));
System.out.println(emps.stream().map(Emp::name).toList());

// Case-insensitive
emps.sort(Comparator.comparing(Emp::name, String.CASE_INSENSITIVE_ORDER));
System.out.println(emps.stream().map(Emp::name).toList());

// Several fields, with nulls handled explicitly
emps.sort(Comparator.comparing(Emp::dept)
    .thenComparing(Emp::salary, Comparator.nullsLast(Comparator.reverseOrder())));
System.out.println(emps.stream().map(e -> e.dept() + ":" + e.name()).toList());
```
**Output**:
```
[Bilal, Chitra, Dev, asha]
[asha, Bilal, Chitra, Dev]
[HR:Chitra, HR:Dev, IT:asha, IT:Bilal]
```

| Method | Purpose |
|---|---|
| `comparing(keyExtractor)` | Compare by one key |
| `comparing(keyExtractor, comparator)` | …with your own order for that key |
| `comparingInt / Long / Double` | No boxing |
| `thenComparing(...)` | Tie-breaker |
| `reversed()` | Reverse the **whole** comparator so far |
| `naturalOrder()`, `reverseOrder()` | For `Comparable` types |
| `nullsFirst(c)`, `nullsLast(c)` | Null-safe wrappers |

**`reversed()` applies to everything before it:**

```java
record E(String dept, int pay) {}
List<E> es = List.of(new E("HR", 1), new E("IT", 2), new E("HR", 3));
System.out.println(es.stream().sorted(Comparator.comparing(E::dept).thenComparing(E::pay).reversed()).map(e -> e.dept() + e.pay()).toList());
System.out.println(es.stream().sorted(Comparator.comparing(E::dept).thenComparing(E::pay, Comparator.reverseOrder())).map(e -> e.dept() + e.pay()).toList());
```
**Output**:
```
[IT2, HR3, HR1]
[HR3, HR1, IT2]
```

For "department ascending, salary descending" you want the second form.

> [!CAUTION]
> **Never subtract to compare**: `(a, b) -> a.pay() - b.pay()` overflows for large values and then sorts wrongly. Use `Integer.compare(a, b)` or `comparingInt`.

### 4.3 Map Additions — The Full Set

| Method | Key absent | Key present | Returns |
|---|---|---|---|
| `getOrDefault(k, d)` | `d` (map unchanged) | Current value | Value |
| `putIfAbsent(k, v)` | Stores `v` | Unchanged | **Previous** value, or `null` |
| `computeIfAbsent(k, f)` | Stores `f(k)` | Unchanged; `f` not called | The value **now** in the map |
| `computeIfPresent(k, f)` | Unchanged | Stores `f(k, v)`; removes if `null` | New value or `null` |
| `compute(k, f)` | Stores `f(k, null)` | Stores `f(k, v)`; removes if `null` | New value or `null` |
| `merge(k, v, f)` | Stores `v` | Stores `f(old, v)`; removes if `null` | New value or `null` |
| `replaceAll(f)` | — | Replaces every value | `void` |
| `forEach(action)` | — | Visits every entry | `void` |
| `replace(k, v)`, `replace(k, old, new)`, `remove(k, v)` | No change | Conditional change | Old value / boolean |

A key mapped to `null` counts as **absent** for `putIfAbsent`, `computeIfAbsent` and `merge`.

```java
Map<String, Integer> m = new TreeMap<>();
System.out.println(m.getOrDefault("ICU", 0) + " " + m);
System.out.println(m.putIfAbsent("ICU", 5) + " " + m.putIfAbsent("ICU", 9) + " " + m);
System.out.println(m.computeIfAbsent("OPD", k -> k.length()) + " " + m);
System.out.println(m.computeIfPresent("OPD", (k, v) -> v + 10) + " " + m);
System.out.println(m.compute("ER", (k, v) -> v == null ? 1 : v + 1) + " " + m);
System.out.println(m.merge("ER", 7, Integer::sum) + " " + m);
System.out.println(m.computeIfPresent("ICU", (k, v) -> null) + " " + m);
m.replaceAll((k, v) -> v * 2);
m.forEach((k, v) -> System.out.print(k + "=" + v + "; "));
System.out.println();
```
**Output**:
```
0 {}
null 5 {ICU=5}
3 {ICU=5, OPD=3}
13 {ICU=5, OPD=13}
1 {ER=1, ICU=5, OPD=13}
8 {ER=8, ICU=5, OPD=13}
null {ER=8, OPD=13}
ER=16; OPD=26; 
```

**Counting** (`merge`):

```java
String[] visits = {"ICU", "OPD", "ICU", "ER", "ICU"};

// Java 7
Map<String, Integer> old = new TreeMap<>();
for (String v : visits) {
    if (old.containsKey(v)) old.put(v, old.get(v) + 1);
    else old.put(v, 1);
}
// Java 8
Map<String, Integer> now = new TreeMap<>();
for (String v : visits) now.merge(v, 1, Integer::sum);
System.out.println(old + " " + old.equals(now));
```
**Output**:
```
{ER=1, ICU=3, OPD=1} true
```

**Grouping / multimap** (`computeIfAbsent`):

```java
Map<String, List<String>> byWard = new TreeMap<>();
String[][] rows = {{"ICU", "Amit"}, {"OPD", "Bina"}, {"ICU", "Carl"}};
for (String[] r : rows) {
    byWard.computeIfAbsent(r[0], k -> new ArrayList<>()).add(r[1]);
}
System.out.println(byWard);
```
**Output**:
```
{ICU=[Amit, Carl], OPD=[Bina]}
```

This works because `computeIfAbsent` returns the value that is now in the map, so `.add()` can be chained. `putIfAbsent(r[0], new ArrayList<>()).add(...)` would throw a `NullPointerException` the first time, because `putIfAbsent` returns the **previous** value: `null`.

**Caching** (`computeIfAbsent`):

```java
Map<Integer, String> cache = new HashMap<>();
Function<Integer, String> slowLookup = id -> { System.out.println("  db call for " + id); return "Patient-" + id; };
System.out.println(cache.computeIfAbsent(1, slowLookup));
System.out.println(cache.computeIfAbsent(1, slowLookup));
```
**Output**:
```
  db call for 1
Patient-1
Patient-1
```

> [!CAUTION]
> **Do not change the map inside the function you pass to `computeIfAbsent`.** The recursive Fibonacci-with-memo example found online does exactly that. Since Java 9, `HashMap` detects it and throws `ConcurrentModificationException`; `ConcurrentHashMap` may throw "Recursive update".

```java
Map<Integer, Long> memo = new HashMap<>();
long fib(int n) {
    if (n < 2) return n;
    return memo.computeIfAbsent(n, k -> fib(k - 1) + fib(k - 2));
}
fib(10);
```
**Output**:
```
Exception: java.util.ConcurrentModificationException
```

### 4.4 Which Map Method When?

```
What do you want to do?
│
├─ Read, with a fallback, map unchanged ─────────► getOrDefault
├─ Store a ready-made value once ────────────────► putIfAbsent
├─ Store an EXPENSIVE value once / multimap ─────► computeIfAbsent
├─ Update only if it is already there ───────────► computeIfPresent
├─ Combine a new value with the old one (count) ─► merge
├─ Anything that needs both cases by hand ───────► compute
└─ Transform every value ────────────────────────► replaceAll
```

| Confusing pair | Difference |
|---|---|
| `getOrDefault` vs `computeIfAbsent` | The first does **not** store the default |
| `putIfAbsent` vs `computeIfAbsent` | The first always builds the value and returns the **old** one; the second builds it only if needed and returns the **current** one |
| `compute` vs `merge` | `merge` does not call the function for a new key; it just stores the value |

### 4.5 Atomicity in ConcurrentHashMap

```java
// ❌ Two steps: another thread can act between them
if (!map.containsKey(k)) map.put(k, load(k));

// ✅ One atomic operation in ConcurrentHashMap: load() runs at most once per key
map.computeIfAbsent(k, this::load);
```

On `ConcurrentHashMap` the `compute` and `merge` methods are **atomic per key**. On a plain `HashMap` they are only convenient, not thread-safe.

> [!TIP]
> **From Your Project**: The shared caches in Healthcare used `ConcurrentHashMap`. `cache.computeIfAbsent(patientId, repository::load)` guarantees that ten simultaneous requests for the same patient cause one database call and not ten. Keep the function short, because other updates to the same bucket wait while it runs.

### 4.6 Workshop — Java 7 Code, Rewritten

**Rewrite 1 — Index a list by key**

```java
record Item(String sku, String warehouse, int qty) {}
List<Item> items = List.of(new Item("A1", "Pune", 5), new Item("B2", "Delhi", 3), new Item("A1", "Delhi", 7));

// Java 7: total quantity per SKU
Map<String, Integer> t7 = new TreeMap<>();
for (Item i : items) {
    Integer q = t7.get(i.sku());
    if (q == null) q = 0;
    t7.put(i.sku(), q + i.qty());
}
// Java 8, with a loop
Map<String, Integer> t8 = new TreeMap<>();
items.forEach(i -> t8.merge(i.sku(), i.qty(), Integer::sum));
// Java 8, with a stream
Map<String, Integer> ts = items.stream()
    .collect(Collectors.groupingBy(Item::sku, TreeMap::new, Collectors.summingInt(Item::qty)));
System.out.println(t7 + " " + t8.equals(t7) + " " + ts.equals(t7));
```
**Output**:
```
{A1=12, B2=3} true true
```

**Rewrite 2 — A two-level map**

```java
Map<String, Map<String, Integer>> stock = new TreeMap<>();
String[][] moves = {{"Pune", "A1", "5"}, {"Pune", "B2", "3"}, {"Delhi", "A1", "7"}, {"Pune", "A1", "2"}};
for (String[] m : moves) {
    stock.computeIfAbsent(m[0], k -> new TreeMap<>())
         .merge(m[1], Integer.parseInt(m[2]), Integer::sum);
}
System.out.println(stock);
```
**Output**:
```
{Delhi={A1=7}, Pune={A1=7, B2=3}}
```

In Java 7 this needs two `containsKey` checks and four extra lines. Read it as one sentence: "get or create the warehouse map, then add the quantity to the SKU".

**Rewrite 3 — Remove entries while iterating a map**

```java
Map<String, Integer> beds = new TreeMap<>(Map.of("ICU", 0, "OPD", 12, "ER", 0));

// Java 7: explicit iterator with it.remove()
// Java 8: removeIf on any of the three views; changes write through to the map
beds.values().removeIf(v -> v == 0);
System.out.println(beds);
```
**Output**:
```
{OPD=12}
```

**Rewrite 4 — Top entries by value**

```java
Map<String, Integer> visits = Map.of("ICU", 30, "OPD", 120, "ER", 75);
visits.entrySet().stream()
    .sorted(Map.Entry.<String, Integer>comparingByValue(Comparator.reverseOrder()))
    .limit(2)
    .forEach(e -> System.out.println(e.getKey() + " " + e.getValue()));
```
**Output**:
```
OPD 120
ER 75
```

### 4.7 Other Java 8 Additions Worth Knowing

These are small, but "what else came in Java 8?" is a common follow-up.

```java
// StringJoiner, and String.join built on it
StringJoiner sj = new StringJoiner(", ", "[", "]");
sj.setEmptyValue("none");
System.out.println(sj);
sj.add("Amit").add("Bina");
System.out.println(sj + " " + String.join("-", "2024", "03", "15"));

// Base64 in the JDK (before: Apache Commons or sun.misc)
String enc = Base64.getEncoder().encodeToString("user:secret".getBytes(StandardCharsets.UTF_8));
System.out.println(enc + " " + new String(Base64.getDecoder().decode(enc), StandardCharsets.UTF_8));

// Exact arithmetic: throws instead of overflowing silently
System.out.println(Math.floorMod(-7, 3) + " vs " + (-7 % 3));
try { Math.addExact(Integer.MAX_VALUE, 1); } catch (ArithmeticException e) { System.out.println(e.getMessage()); }

// Array helpers
int[] a = {5, 3, 8, 1};
Arrays.parallelSort(a);
int[] squares = new int[5];
Arrays.setAll(squares, i -> i * i);
System.out.println(Arrays.toString(a) + " " + Arrays.toString(squares));

// Objects helpers for lambdas
System.out.println(Stream.of("a", null, "b").filter(Objects::nonNull).count());
```
**Output**:
```
none
[Amit, Bina] 2024-03-15
dXNlcjpzZWNyZXQ= user:secret
2 vs -1
integer overflow
[1, 3, 5, 8] [0, 1, 4, 9, 16]
2
```

| Addition | Note |
|---|---|
| `StringJoiner`, `String.join` | Separator, prefix, suffix |
| `Base64` | Encoding, **not** encryption |
| `Math.addExact`, `multiplyExact`, `toIntExact` | Overflow becomes an exception |
| `Math.floorMod` | Always non-negative for a positive divisor; useful for bucket indexes |
| `Arrays.parallelSort`, `setAll`, `Arrays.stream` | |
| `Objects.isNull`, `nonNull`, `requireNonNull(x, supplier)` | `Objects` itself is from Java 7 |
| `LongAdder`, `StampedLock`, `CompletableFuture` | Day 7 |
| Repeatable and type annotations | Day 10 |
| Parameter names at runtime (`javac -parameters`) | Spring uses it for `@PathVariable` without a name |
| Metaspace replaces PermGen | Day 1 |

### 4.8 Comparators for Business Order

Alphabetical order is often not what the business wants: `CRITICAL` must come before `HIGH`, although C and H happen to sort that way, and `LOW` should come last, not before `MEDIUM`.

```java
// Option 1: an enum. Its natural order is the declaration order
enum Severity { CRITICAL, HIGH, MEDIUM, LOW }
System.out.println(Stream.of("LOW", "CRITICAL", "MEDIUM", "HIGH")
    .map(Severity::valueOf).sorted().toList());
System.out.println(Stream.of("LOW", "CRITICAL", "MEDIUM", "HIGH").sorted().toList());   // plain strings: wrong

// Option 2: a fixed list, when you cannot use an enum
List<String> order = List.of("ICU", "ER", "OPD");
Comparator<String> byWard = Comparator.comparingInt(w -> order.indexOf(w) < 0 ? Integer.MAX_VALUE : order.indexOf(w));
System.out.println(Stream.of("LAB", "OPD", "ICU", "ER").sorted(byWard).toList());

// Option 3: "true first" — booleans sort false before true, so reverse them
System.out.println(Stream.of("n1", "URGENT-2", "n3", "URGENT-4")
    .sorted(Comparator.comparing((String s) -> s.startsWith("URGENT")).reversed()).toList());

// Option 4: numbers inside strings
List<String> beds = List.of("Bed-10", "Bed-9", "Bed-1");
System.out.println(beds.stream().sorted().toList() + " vs "
    + beds.stream().sorted(Comparator.comparingInt(b -> Integer.parseInt(b.substring(4)))).toList());
```
**Output**:
```
[CRITICAL, HIGH, MEDIUM, LOW]
[CRITICAL, HIGH, LOW, MEDIUM]
[ICU, ER, OPD, LAB]
[URGENT-2, URGENT-4, n1, n3]
[Bed-1, Bed-10, Bed-9] vs [Bed-1, Bed-9, Bed-10]
```

In Option 3 the elements within each group kept their original order: the sort is **stable**, so you can sort by a secondary key first and a primary key afterwards and get the combined order.

> [!TIP]
> **From Your Project**: Sorting patients "by severity, then admission date" in the Patient E-Chart needs Option 1. If severity is stored as text and sorted as text, `LOW` appears before `MEDIUM`. Map it with `@Enumerated(EnumType.STRING)` so the **column** stays readable while the **Java order** follows the enum declaration. Avoid `EnumType.ORDINAL`: inserting a new constant in the middle would change the meaning of old rows.

---

## 5. Practice Problems — Solved

**Problem 1 — Age from date of birth**

```java
int age(LocalDate dob, LocalDate today) { return Period.between(dob, today).getYears(); }
System.out.println(age(LocalDate.of(1990, 3, 16), LocalDate.of(2024, 3, 15)));
System.out.println(age(LocalDate.of(1990, 3, 15), LocalDate.of(2024, 3, 15)));
```
**Output**:
```
33
34
```

One day before the birthday the person is still 33. Subtracting years by hand gets this wrong. Passing `today` in makes the method testable.

**Problem 2 — Length of stay and bill**

```java
LocalDate admitted = LocalDate.of(2024, 2, 27), discharged = LocalDate.of(2024, 3, 2);
long nights = ChronoUnit.DAYS.between(admitted, discharged);
BigDecimal bill = BigDecimal.valueOf(2500).multiply(BigDecimal.valueOf(nights));
System.out.println(nights + " nights, bill " + bill);
```
**Output**:
```
4 nights, bill 10000
```

The leap day is counted correctly. Same-day discharge gives 0, so agree on the business rule (`Math.max(1, nights)` if a minimum of one day is charged).

**Problem 3 — Working days between two dates**

```java
long workingDays(LocalDate from, LocalDate to, Set<LocalDate> holidays) {
    return from.datesUntil(to.plusDays(1))                         // Java 9, end exclusive
        .filter(d -> d.getDayOfWeek().getValue() < 6)              // Monday=1 … Sunday=7
        .filter(d -> !holidays.contains(d))
        .count();
}
System.out.println(workingDays(LocalDate.of(2024, 3, 1), LocalDate.of(2024, 3, 31), Set.of(LocalDate.of(2024, 3, 25))));
```
**Output**:
```
20
```

**Problem 4 — Overtime from punch times across midnight**

```java
Duration worked(LocalDateTime in, LocalDateTime out) { return Duration.between(in, out); }
Duration shift = Duration.ofHours(8);
Duration w = worked(LocalDateTime.of(2024, 3, 15, 22, 0), LocalDateTime.of(2024, 3, 16, 7, 30));
Duration overtime = w.minus(shift);
System.out.println(w.toHours() + "h" + w.toMinutesPart() + "m, overtime " + (overtime.isNegative() ? "none" : overtime.toMinutes() + " min"));

// With LocalTime only, the date is lost and the answer is nonsense
System.out.println(Duration.between(LocalTime.of(22, 0), LocalTime.of(7, 30)));
```
**Output**:
```
9h30m, overtime 90 min
PT-14H-30M
```

This is the logic from the Timesheet project. The second line is the classic bug: night shifts must be stored with the date.

**Problem 5 — Every Monday in a month**

```java
YearMonth ym = YearMonth.of(2024, 3);
LocalDate firstMonday = ym.atDay(1).with(TemporalAdjusters.nextOrSame(DayOfWeek.MONDAY));
System.out.println(Stream.iterate(firstMonday, d -> d.plusWeeks(1))
    .takeWhile(d -> YearMonth.from(d).equals(ym))
    .map(LocalDate::getDayOfMonth).toList());
```
**Output**:
```
[4, 11, 18, 25]
```

**Problem 6 — Do two bookings overlap?**

```java
boolean overlaps(LocalDateTime s1, LocalDateTime e1, LocalDateTime s2, LocalDateTime e2) {
    return s1.isBefore(e2) && s2.isBefore(e1);
}
LocalDate d = LocalDate.of(2024, 3, 15);
System.out.println(overlaps(d.atTime(9, 0), d.atTime(10, 0), d.atTime(9, 30), d.atTime(11, 0)));
System.out.println(overlaps(d.atTime(9, 0), d.atTime(10, 0), d.atTime(10, 0), d.atTime(11, 0)));
```
**Output**:
```
true
false
```

Two conditions cover all cases. Back-to-back bookings do not overlap, because the end is exclusive. The same condition works in an SQL `WHERE` clause.

**Problem 7 — A meeting across time zones**

```java
ZonedDateTime india = LocalDateTime.of(2024, 3, 15, 19, 30).atZone(ZoneId.of("Asia/Kolkata"));
DateTimeFormatter hm = DateTimeFormatter.ofPattern("EEE HH:mm", Locale.ENGLISH);
for (String z : List.of("Asia/Kolkata", "Europe/London", "America/New_York", "Asia/Tokyo")) {
    System.out.println(z + " " + india.withZoneSameInstant(ZoneId.of(z)).format(hm));
}
```
**Output**:
```
Asia/Kolkata Fri 19:30
Europe/London Fri 14:00
America/New_York Fri 10:00
Asia/Tokyo Fri 23:00
```

**Problem 8 — Rewrite with Optional**

```java
record User(String email) {}
Map<Integer, User> db = new HashMap<>();
db.put(1, new User("asha@example.com"));
db.put(2, new User(null));

String domain(int id) {
    return Optional.ofNullable(db.get(id))
        .map(User::email)
        .filter(e -> e.contains("@"))
        .map(e -> e.substring(e.indexOf('@') + 1))
        .orElse("n/a");
}
System.out.println(domain(1) + " " + domain(2) + " " + domain(3));
```
**Output**:
```
example.com n/a n/a
```

Three different "missing" cases (no user, no email, bad email) are handled by one chain.

**Problem 9 — Resolve a diamond conflict**

```java
interface Signable  { default String status() { return "needs signature"; } }
interface Printable { default String status() { return "ready to print"; } }

class ConsentForm implements Signable, Printable {
    private boolean signed;
    void sign() { signed = true; }
    @Override public String status() {
        return signed ? Printable.super.status() : Signable.super.status();
    }
}
ConsentForm f = new ConsentForm();
System.out.println(f.status());
f.sign();
System.out.println(f.status());
```
**Output**:
```
needs signature
ready to print
```

**Problem 10 — Merge two maps, adding values for common keys**

```java
Map<String, Integer> jan = Map.of("ICU", 10, "OPD", 40), feb = Map.of("ICU", 5, "ER", 8);
Map<String, Integer> total = new TreeMap<>(jan);
feb.forEach((k, v) -> total.merge(k, v, Integer::sum));
System.out.println(total);
```
**Output**:
```
{ER=8, ICU=15, OPD=40}
```

**Problem 11 — Group anagrams**

```java
Map<String, List<String>> groups = new LinkedHashMap<>();
for (String w : List.of("eat", "tea", "tan", "ate", "nat")) {
    char[] c = w.toCharArray();
    Arrays.sort(c);
    groups.computeIfAbsent(new String(c), k -> new ArrayList<>()).add(w);
}
System.out.println(groups.values());
```
**Output**:
```
[[eat, tea, ate], [tan, nat]]
```

**Problem 12 — First available slot of 30 minutes**

```java
record Slot(LocalTime from, LocalTime to) {}
Optional<LocalTime> firstFree(List<Slot> booked, LocalTime open, LocalTime close, Duration need) {
    LocalTime cursor = open;
    for (Slot s : booked.stream().sorted(Comparator.comparing(Slot::from)).toList()) {
        if (Duration.between(cursor, s.from()).compareTo(need) >= 0) return Optional.of(cursor);
        if (s.to().isAfter(cursor)) cursor = s.to();
    }
    return Duration.between(cursor, close).compareTo(need) >= 0 ? Optional.of(cursor) : Optional.empty();
}
List<Slot> booked = List.of(new Slot(LocalTime.of(10, 0), LocalTime.of(11, 0)), new Slot(LocalTime.of(9, 0), LocalTime.of(9, 45)));
System.out.println(firstFree(booked, LocalTime.of(9, 0), LocalTime.of(12, 0), Duration.ofMinutes(30)));
System.out.println(firstFree(booked, LocalTime.of(9, 0), LocalTime.of(11, 15), Duration.ofMinutes(30)));
```
**Output**:
```
Optional[11:00]
Optional.empty
```

The gap from 9:45 to 10:00 is too short, so the first answer is 11:00. This problem combines all four topics of the day: sorting with `Comparator`, `Duration`, `LocalTime` and an `Optional` result.

**Problem 13 — Diff two maps (what changed?)**

```java
Map<String, String> before = Map.of("name", "Amit", "ward", "ICU", "bed", "12");
Map<String, String> after  = Map.of("name", "Amit", "ward", "OPD", "doctor", "Rao");

Map<String, String> audit = new TreeMap<>();
before.forEach((k, v) -> {
    String now = after.get(k);
    if (now == null) audit.put(k, v + " -> (removed)");
    else if (!now.equals(v)) audit.put(k, v + " -> " + now);
});
after.forEach((k, v) -> { if (!before.containsKey(k)) audit.put(k, "(new) -> " + v); });
audit.forEach((k, v) -> System.out.println(k + ": " + v));
```
**Output**:
```
bed: 12 -> (removed)
doctor: (new) -> Rao
ward: ICU -> OPD
```

An audit trail for patient records needs exactly this: which field changed, from what, to what.

**Problem 14 — Invert a map**

```java
Map<String, String> bedOf = new TreeMap<>(Map.of("Amit", "B1", "Bina", "B2", "Carl", "B1"));
Map<String, List<String>> inBed = new TreeMap<>();
bedOf.forEach((patient, bed) -> inBed.computeIfAbsent(bed, k -> new ArrayList<>()).add(patient));
System.out.println(inBed);
```
**Output**:
```
{B1=[Amit, Carl], B2=[Bina]}
```

Values need not be unique, so the inverted map must hold lists. Forgetting that silently loses Amit or Carl.

**Problem 15 — A counter that removes itself at zero**

```java
Map<String, Integer> activeUsers = new HashMap<>();
Consumer<String> login  = u -> activeUsers.merge(u, 1, Integer::sum);
Consumer<String> logout = u -> activeUsers.computeIfPresent(u, (k, n) -> n == 1 ? null : n - 1);

login.accept("asha"); login.accept("asha"); login.accept("ravi");
logout.accept("asha"); logout.accept("ravi"); logout.accept("nobody");
System.out.println(activeUsers);
```
**Output**:
```
{asha=1}
```

Returning `null` removes the entry, so the map does not grow forever with zero counters. That is a small memory leak avoided.

**Problem 16 — Sort employees: department, then newest first, unknown joining date last**

```java
record Staff(String name, String dept, LocalDate joined) {}
List<Staff> s = List.of(
    new Staff("Asha", "IT", LocalDate.of(2020, 5, 1)), new Staff("Dev", "IT", null),
    new Staff("Bilal", "HR", LocalDate.of(2023, 1, 9)), new Staff("Esha", "IT", LocalDate.of(2022, 7, 4)));
System.out.println(s.stream()
    .sorted(Comparator.comparing(Staff::dept)
        .thenComparing(Staff::joined, Comparator.nullsLast(Comparator.reverseOrder())))
    .map(Staff::name).toList());
```
**Output**:
```
[Bilal, Esha, Asha, Dev]
```

**Problem 17 — Print a month calendar**

```java
void calendar(YearMonth ym) {
    System.out.println(ym.format(DateTimeFormatter.ofPattern("MMMM yyyy", Locale.ENGLISH)));
    System.out.println("Mo Tu We Th Fr Sa Su");
    int offset = ym.atDay(1).getDayOfWeek().getValue() - 1;
    StringBuilder sb = new StringBuilder("   ".repeat(offset));
    for (int day = 1; day <= ym.lengthOfMonth(); day++) {
        sb.append(String.format("%2d", day));
        boolean endOfWeek = (offset + day) % 7 == 0;
        sb.append(endOfWeek ? "\n" : " ");
    }
    System.out.println(sb.toString().stripTrailing());
}
calendar(YearMonth.of(2024, 2));
```
**Output**:
```
February 2024
Mo Tu We Th Fr Sa Su
          1  2  3  4
 5  6  7  8  9 10 11
12 13 14 15 16 17 18
19 20 21 22 23 24 25
26 27 28 29
```

It uses `YearMonth`, `getDayOfWeek().getValue()` and `lengthOfMonth()`, which handles the leap year for you.

**Problem 18 — Next occurrence of a birthday**

```java
LocalDate nextBirthday(LocalDate dob, LocalDate today) {
    LocalDate thisYear = MonthDay.from(dob).atYear(today.getYear());
    return thisYear.isBefore(today) ? MonthDay.from(dob).atYear(today.getYear() + 1) : thisYear;
}
LocalDate today = LocalDate.of(2024, 3, 15);
System.out.println(nextBirthday(LocalDate.of(1990, 1, 10), today) + " " + nextBirthday(LocalDate.of(1990, 3, 15), today));
System.out.println(nextBirthday(LocalDate.of(2000, 2, 29), today));
```
**Output**:
```
2025-01-10 2024-03-15
2025-02-28
```

Someone born on 29 February gets 28 February in a normal year, because `atYear` adjusts to a valid date. Mentioning the leap-day case without being asked is what interviewers remember.

**Problem 19 — Modernise a legacy method**

```java
// BEFORE: Java 7 — mutable Calendar, magic numbers, null for "not found"
Date followUpOld(Date discharge, Map<String, Integer> daysByWard, String ward) {
    if (discharge == null) return null;
    Integer days = daysByWard.get(ward);
    if (days == null) days = 7;
    Calendar c = Calendar.getInstance();
    c.setTime(discharge);
    c.add(Calendar.DAY_OF_MONTH, days);
    if (c.get(Calendar.DAY_OF_WEEK) == Calendar.SUNDAY) c.add(Calendar.DAY_OF_MONTH, 1);
    return c.getTime();
}

// AFTER
Optional<LocalDate> followUp(LocalDate discharge, Map<String, Integer> daysByWard, String ward) {
    return Optional.ofNullable(discharge)
        .map(d -> d.plusDays(daysByWard.getOrDefault(ward, 7)))
        .map(d -> d.getDayOfWeek() == DayOfWeek.SUNDAY ? d.plusDays(1) : d);
}
System.out.println(followUp(LocalDate.of(2024, 3, 14), Map.of("ICU", 3), "ICU"));
System.out.println(followUp(LocalDate.of(2024, 3, 14), Map.of("ICU", 3), "OPD"));
System.out.println(followUp(null, Map.of(), "ICU"));
```
**Output**:
```
Optional[2024-03-18]
Optional[2024-03-21]
Optional.empty
```

The new version has no mutable state, no magic constants, and a return type that says the result may be missing. 17 March 2024 was a Sunday, so the first follow-up moves to Monday the 18th.

---

## 6. Common Mistakes & Anti-Patterns

### Mistake 1: `isPresent()` Followed by `get()`

```java
// ❌ BAD — an old-fashioned null check in disguise
Optional<Patient> p = repository.findByMrn(mrn);
if (p.isPresent()) {
    return p.get().getName();
}
return "Unknown";

// ✅ CORRECT — say what you want
return repository.findByMrn(mrn).map(Patient::getName).orElse("Unknown");
```

### Mistake 2: `orElse` With an Expensive or Side-Effecting Default

```java
// ❌ BAD — save() runs EVERY time, even when the patient exists: duplicate rows
Patient p = repository.findByMrn(mrn).orElse(repository.save(new Patient(mrn)));

// ✅ CORRECT — the supplier runs only when the Optional is empty
Patient p = repository.findByMrn(mrn).orElseGet(() -> repository.save(new Patient(mrn)));
```

### Mistake 3: Returning `null` From a Method That Returns Optional

```java
// ❌ BAD — the caller trusts the signature, and gets an NPE on .map()
Optional<Patient> find(String mrn) {
    if (mrn == null) return null;
    ...
}

// ✅ CORRECT
Optional<Patient> find(String mrn) {
    if (mrn == null) return Optional.empty();
    ...
}
```

### Mistake 4: Optional Fields and Parameters

```java
// ❌ BAD — not Serializable, an extra object per row, and JPA cannot map it
@Entity class Patient { private Optional<String> phone; }

// ✅ CORRECT — a plain nullable field, an Optional getter
@Entity class Patient {
    private String phone;
    public Optional<String> getPhone() { return Optional.ofNullable(phone); }
}
```

### Mistake 5: Ignoring the Return Value of an Immutable Date

```java
// ❌ BAD — plusDays returns a NEW date; 'due' does not change
LocalDate due = LocalDate.of(2024, 3, 15);
due.plusDays(7);

// ✅ CORRECT
due = due.plusDays(7);
```
Same trap as `String.concat()` on Day 2.

### Mistake 6: Using `Period.getDays()` for a Total

```java
// ❌ BAD — 15 Jan to 2 Mar gives 16, not 47
int stay = Period.between(admitted, discharged).getDays();

// ✅ CORRECT
long stay = ChronoUnit.DAYS.between(admitted, discharged);
```

### Mistake 7: Wrong Pattern Letters

```java
// ❌ BAD
DateTimeFormatter.ofPattern("YYYY-MM-dd");      // week-based year: wrong in late December
DateTimeFormatter.ofPattern("dd/mm/yyyy");      // mm = minutes; fails on a LocalDate
DateTimeFormatter.ofPattern("hh:mm");           // 14:07 prints as 02:07

// ✅ CORRECT
DateTimeFormatter.ofPattern("yyyy-MM-dd");
DateTimeFormatter.ofPattern("dd/MM/yyyy");
DateTimeFormatter.ofPattern("HH:mm");           // or "hh:mm a"
```

### Mistake 8: Storing Event Times as `LocalDateTime`

```java
// ❌ BAD — which "now"? Depends on the server's time zone
private LocalDateTime createdAt = LocalDateTime.now();

// ✅ CORRECT — a fixed point on the timeline; convert only for display
private Instant createdAt = Instant.now();
```

### Mistake 9: Sharing a `SimpleDateFormat`

```java
// ❌ BAD — not thread-safe: wrong dates under load
private static final SimpleDateFormat FMT = new SimpleDateFormat("yyyy-MM-dd");

// ✅ CORRECT — immutable and thread-safe
private static final DateTimeFormatter FMT = DateTimeFormatter.ofPattern("yyyy-MM-dd");
```

### Mistake 10: Chaining on `putIfAbsent`

```java
// ❌ BAD — returns the PREVIOUS value, which is null for a new key: NPE
map.putIfAbsent(ward, new ArrayList<>()).add(patient);

// ✅ CORRECT — returns the value now in the map
map.computeIfAbsent(ward, k -> new ArrayList<>()).add(patient);
```

---

## 7. Interview Questions & Answers

### Category A: Optional (13 Questions)

---

**Q1 🟢: What is `Optional` and why was it introduced?**

**Answer**: A container that holds one non-null value or nothing. It was introduced as a **return type** that makes "there may be no result" visible in the method signature, so the caller has to handle it. It also offers `map`, `filter` and `orElse`, which replace nested null checks.

---

**Q2 🟢: What is the difference between `Optional.of()`, `ofNullable()` and `empty()`?**

**Answer**: `of(value)` throws `NullPointerException` if the value is null; use it when null would be a bug. `ofNullable(value)` returns an empty Optional for null. `empty()` creates an empty one directly.

---

**Q3 🟡: What is the difference between `orElse()` and `orElseGet()`?**

**Answer**: `orElse(x)` takes a value, so its argument is evaluated **always**, even when the Optional is full. `orElseGet(supplier)` calls the supplier **only** when it is empty. For a constant there is no real difference. For a database call or anything with side effects, `orElse` is a bug: `orElse(repository.save(...))` would insert a row every time.

---

**Q4 🟡: What is the difference between `map()` and `flatMap()` in Optional?**

**Answer**: `map` wraps the function's result in an Optional. If the function itself returns an Optional, you get `Optional<Optional<T>>`. `flatMap` does not wrap again. Use `flatMap(Patient::getPrimaryDoctor)` when the getter returns an Optional and `map(Doctor::getName)` when it returns a plain value.

---

**Q5 🟡: What does `map()` return if the mapping function returns null?**

**Answer**: An empty Optional. It uses `ofNullable` internally, so `Optional[null]` can never exist.

---

**Q6 🟡: Why is calling `get()` discouraged?**

**Answer**: On an empty Optional it throws `NoSuchElementException`, so an unguarded `get()` only swaps one runtime exception for another. Guarded by `isPresent()`, it is just a null check. Prefer `orElse`, `orElseGet`, `ifPresent` or `orElseThrow`. Java 10 added `orElseThrow()` with no argument as a clearly named replacement.

---

**Q7 🟡: Should you use Optional for fields or method parameters?**

**Answer**: No. It was designed for return types. As a field it is not `Serializable`, costs an extra object and is not supported by JPA. As a parameter it forces callers to wrap values and still allows `null` to be passed. Use a nullable field with an Optional getter, and overloaded methods.

---

**Q8 🟢: Should a method return `Optional<List<T>>`?**

**Answer**: No. An empty list already means "no results". Returning `Optional<List<T>>` creates two ways to say the same thing and makes callers check both.

---

**Q9 🟡: How do you throw a custom exception when a value is missing?**

**Answer**: `repository.findById(id).orElseThrow(() -> new PatientNotFoundException(id))`. The exception object is created only if it is needed. In a Spring application a `@RestControllerAdvice` maps it to HTTP 404.

---

**Q10 🔴: Does Optional have a performance cost?**

**Answer**: Yes, a small one: an extra object per call. In service and repository code it does not matter next to a database call. In a tight loop over millions of elements it can, and then a null check or the primitive versions (`OptionalInt`) are better. The JIT compiler can remove some of the allocations through escape analysis.

---

**Q11 🟡: How do you turn a `List<Optional<T>>` into a `List<T>`?**

**Answer**: Java 9+: `list.stream().flatMap(Optional::stream).toList()`. Java 8: `.filter(Optional::isPresent).map(Optional::get)`. Then add that a list of Optionals is usually a design problem: the missing values should have been left out earlier.

---

**Q12 🟡: Is Optional serializable? Is it a value-based class? What does that mean?**

**Answer**: It is not `Serializable`, on purpose, to discourage use as a field. It is a **value-based class**: instances are immutable, equality depends on the content, and identity must not be relied on. So compare with `equals()`, never `==`, and never synchronize on one.

---

**Q13 🟡: What did Java 9, 10 and 11 add to Optional?**

**Answer**: Java 9: `ifPresentOrElse()`, `or()` and `stream()`. Java 10: `orElseThrow()` without an argument. Java 11: `isEmpty()`. The most useful is `or()`, which tries another **Optional** source lazily: `findInCache(id).or(() -> findInDb(id))`.

### Category B: Date/Time API (16 Questions)

---

**Q14 🟢: Why was a new Date/Time API needed?**

**Answer**: `Date` and `Calendar` are mutable and not thread-safe, months start at 0, `Date` is really a timestamp, time-zone handling is awkward, and `SimpleDateFormat` breaks when shared between threads. `java.time` is immutable, thread-safe, has separate classes for separate concepts, and is modelled on the Joda-Time library.

---

**Q15 🟢: What is the difference between `LocalDate`, `LocalTime` and `LocalDateTime`?**

**Answer**: A date only, a time only, and both. None of them has a time zone, so none of them identifies a unique moment. Use `ZonedDateTime` or `Instant` for that.

---

**Q16 🟢: What is the difference between `Period` and `Duration`?**

**Answer**: `Period` is date-based: years, months and days (`P2Y3M`). `Duration` is time-based: seconds and nanoseconds (`PT2H15M`). `Duration.between()` on two `LocalDate`s throws `UnsupportedTemporalTypeException`, because a date has no seconds.

---

**Q17 🟡: How do you find the number of days between two dates?**

**Answer**: `ChronoUnit.DAYS.between(start, end)`. The end date is not counted. Not `Period.between(start, end).getDays()`, which returns only the days left over after whole months.

---

**Q18 🟡: What is the difference between `Instant` and `LocalDateTime`?**

**Answer**: `Instant` is one exact point on the UTC timeline. `LocalDateTime` is a wall-clock reading with no zone, so the same value is a different moment in different places. Store events as `Instant`; use `LocalDateTime` for something like "the clinic opens on 1 April at 9:00".

---

**Q19 🟡: What is the difference between `ZonedDateTime` and `OffsetDateTime`?**

**Answer**: `OffsetDateTime` has a fixed offset such as `+05:30`. `ZonedDateTime` has a region such as `America/New_York` and therefore knows the daylight-saving rules. Use offset for storing and sending timestamps, zone for scheduling future events in a place.

---

**Q20 🟡: Are the `java.time` classes thread-safe? Why?**

**Answer**: Yes. They are immutable and final: methods such as `plusDays` return a new object. `DateTimeFormatter` is immutable too, so unlike `SimpleDateFormat` it can be a shared `static final` constant.

---

**Q21 🟡: How do you convert `java.util.Date` to `LocalDate` and back?**

**Answer**: `date.toInstant().atZone(zone).toLocalDate()` and `Date.from(localDate.atStartOfDay(zone).toInstant())`. A zone is required because `Date` is an instant. `java.sql.Date` has direct methods: `toLocalDate()` and `valueOf(localDate)`.

---

**Q22 🟡: How do you calculate a person's age?**

**Answer**: `Period.between(dob, LocalDate.now()).getYears()`, or `ChronoUnit.YEARS.between(dob, LocalDate.now())`. Subtracting the years is wrong before the birthday in the current year. For testable code, pass a `Clock`.

---

**Q23 🟡: What are `TemporalAdjusters`?**

**Answer**: Ready-made date adjustments: `firstDayOfMonth()`, `lastDayOfMonth()`, `next(DayOfWeek.MONDAY)`, `nextOrSame(...)`. Use them with `date.with(...)`. `TemporalAdjuster` is a functional interface, so your own rule, such as "next working day", can be a lambda.

---

**Q24 🔴: How do you handle daylight saving time?**

**Answer**: Use `ZonedDateTime` with a region ID and never add fixed hours for "tomorrow at the same time": `plusDays(1)` keeps the clock time, `plus(Duration.ofHours(24))` moves exactly 24 elapsed hours. They differ on the two days a year when the clocks change. Store everything in UTC and convert only for display.

---

**Q25 🟡: How should an application store and display dates for users in several countries?**

**Answer**: Store events as UTC (`Instant`, or `datetimeoffset` in SQL Server), send ISO-8601 with an offset in APIs, and convert to the user's zone only in the UI. Keep pure dates, such as a birth date, as `LocalDate` with no conversion at all.

---

**Q26 🔴: How do you unit-test code that uses the current date?**

**Answer**: Inject a `java.time.Clock` and call `LocalDate.now(clock)`. Production uses `Clock.systemUTC()`; the test uses `Clock.fixed(instant, zone)`. Otherwise a test may fail at midnight, at month end or in a leap year.

---

**Q27 🟡: What is wrong with the pattern `YYYY-MM-dd`?**

**Answer**: `YYYY` is the **week-based** year, not the calendar year. In the last days of December or first days of January it can print the neighbouring year: 30 December 2024 becomes `2025-12-30`. Use `yyyy` (or `uuuu`). The bug passes every test that does not run at the end of December.

---

**Q28 🟡: How do you check whether a date falls within a range?**

**Answer**: `!d.isBefore(start) && !d.isAfter(end)` for an inclusive range. For date-times prefer a **half-open** range, `!t.isBefore(start) && t.isBefore(end)`, with `end` as the next midnight, so nothing is lost in the last second of the day.

---

**Q29 🟡: What does `LocalDate.of(2024, 1, 31).plusMonths(1)` return?**

**Answer**: `2024-02-29`. When the resulting day does not exist, the API moves to the last valid day of that month. So `plusMonths(1)` twice is not always the same as `plusMonths(2)`: from 31 January the first gives 29 March, the second 31 March.

### Category C: Default & Static Interface Methods (9 Questions)

---

**Q30 🟢: What is a default method? Why was it introduced?**

**Answer**: An interface method with a body, marked `default`. It allows new methods to be added to existing interfaces without breaking the classes that implement them. The main motive was adding `stream()` and `forEach()` to the collections in Java 8.

---

**Q31 🟢: Can an interface have static methods? Are they inherited?**

**Answer**: Yes, since Java 8. They are **not** inherited: call them with the interface name, as in `Comparator.comparing(...)`. Calling one through an implementing class or an object is a compile error.

---

**Q32 🟡: What is the diamond problem, and how does Java solve it?**

**Answer**: A class inherits the same method from two interfaces with default implementations. Java's rules: (1) a method from a class or superclass wins, (2) otherwise the most specific sub-interface wins, (3) otherwise the class must override the method, and can call a chosen version with `InterfaceName.super.method()`.

---

**Q33 🟡: A superclass and an interface both provide `id()`. Which one is used?**

**Answer**: The superclass's. Classes always win over interface defaults, even if the superclass method is abstract. In that case the subclass must implement it.

---

**Q34 🟡: Can a default method override `toString()` or `equals()`?**

**Answer**: No, it is a compile error. Every class inherits those from `Object`, and classes win over defaults, so such a default could never be used.

---

**Q35 🟡: What is the difference between an interface with default methods and an abstract class?**

**Answer**: An abstract class can have instance fields, constructors and non-public methods, but a class can extend only one. An interface has no instance state and no constructor, but a class can implement many. Use an interface for a capability and an abstract class for shared state in a family of classes.

---

**Q36 🟡: Can a default method be `final`, `synchronized` or `private`?**

**Answer**: Not `final` (it is meant to be overridable) and not `synchronized` (locking is a decision for the implementing class). An interface method can be `private` since Java 9, but then it is a private helper, not a default method.

---

**Q37 🟡: Does Java support multiple inheritance after Java 8?**

**Answer**: Of **type**, always. Of **behaviour**, since Java 8 through default methods. Of **state**, no: interfaces cannot have instance fields. That last restriction is what avoids the serious problems seen in C++.

---

**Q38 🔴: Does adding a default method to an interface stop it from being functional?**

**Answer**: No. Only abstract methods count. `Comparator` has one abstract method and many default and static ones. That is how `reversed()` and `thenComparing()` can exist while a lambda still implements it.

### Category D: Collection & Map Additions (12 Questions)

---

**Q39 🟢: What methods did Java 8 add to `Map`?**

**Answer**: `getOrDefault`, `putIfAbsent`, `computeIfAbsent`, `computeIfPresent`, `compute`, `merge`, `forEach`, `replaceAll`, `replace` and two-argument `remove`. All are default methods. `Map.Entry` also gained `comparingByKey()` and `comparingByValue()`.

---

**Q40 🟡: What is the difference between `putIfAbsent()` and `computeIfAbsent()`?**

**Answer**:

| | `putIfAbsent(k, v)` | `computeIfAbsent(k, f)` |
|---|---|---|
| Value | Built before the call, always | Built by the function, only if needed |
| Returns | The **previous** value (`null` if new) | The **current** value |
| If the value is `null` | Stores `null` in a `HashMap` | Stores nothing |
| Chaining `.add(x)` | NPE for a new key | Works |

---

**Q41 🟡: What is the difference between `compute()` and `merge()`?**

**Answer**: `compute(k, (k, old) -> …)` always calls the function, with `old == null` for a new key. `merge(k, value, (old, new) -> …)` simply stores `value` for a new key and calls the function only to combine two values. Counting is shortest with `merge(word, 1, Integer::sum)`.

---

**Q42 🟡: How do you count word frequencies in one line?**

**Answer**: `for (String w : words) map.merge(w, 1, Integer::sum);` or with streams `groupingBy(Function.identity(), counting())`. The stream version returns `Long` values.

---

**Q43 🟡: What happens if the function in `compute`, `computeIfPresent` or `merge` returns null?**

**Answer**: The entry is **removed** from the map. This is useful, for example to delete a counter when it reaches zero: `map.computeIfPresent(k, (key, v) -> v == 1 ? null : v - 1)`.

---

**Q44 🟡: How is `removeIf()` better than removing with an iterator?**

**Answer**: It is one line, cannot cause `ConcurrentModificationException`, and on `ArrayList` it is O(n) instead of O(n²), because it compacts the array once instead of shifting on every removal.

---

**Q45 🟡: How do you sort a list with null values in it?**

**Answer**: Wrap the comparator: `list.sort(Comparator.nullsLast(Comparator.naturalOrder()))`. If a **field** may be null: `Comparator.comparing(Emp::salary, Comparator.nullsLast(Comparator.naturalOrder()))`. Without that, `comparing` throws a `NullPointerException`.

---

**Q46 🔴: Is `map.merge()` thread-safe?**

**Answer**: It depends on the map. On `ConcurrentHashMap` it is atomic for that key. On `HashMap` it is not thread-safe at all. The default implementation in the `ConcurrentMap` interface is also atomic but may call the function more than once, so the function should have no side effects.

---

**Q47 🟡: What is the difference between `Collections.sort(list)` and `list.sort(null)`?**

**Answer**: None in the result: `Collections.sort(list)` calls `list.sort(null)`, and `null` means natural order. `ArrayList` overrides `sort` to sort its internal array directly. Both use TimSort and are stable.

---

**Q48 🟡: In your project, where did these methods help?**

**Answer**: "In the Healthcare project we grouped E-Chart entries by category with `computeIfAbsent(category, k -> new ArrayList<>()).add(entry)`. Shared caches were `ConcurrentHashMap`s filled through `computeIfAbsent`, so concurrent requests for the same key caused only one database call."

---

**Q49 🟡: How would you build a `Map<String, List<Patient>>` without streams?**

**Answer**:
```java
Map<String, List<Patient>> byWard = new HashMap<>();
for (Patient p : patients) {
    byWard.computeIfAbsent(p.getWard(), k -> new ArrayList<>()).add(p);
}
```
With streams it is `groupingBy(Patient::getWard)`. The loop is better when the rows arrive one at a time, for example from a `ResultSet`.

---

**Q50 🟢: What else was added in Java 8 besides lambdas and streams?**

**Answer**: `Optional`, `java.time`, default and static interface methods, `CompletableFuture`, `StringJoiner` and `String.join`, `Base64`, `Math.addExact` and the other exact methods, `Arrays.parallelSort`, `LongAdder`, repeatable annotations, and Metaspace instead of PermGen.

### Category E: Predict the Output (10 Questions)

---

**Q51 🟡: Predict the output — `orElse` evaluation:**
```java
String fallback() { System.out.print("fallback "); return "X"; }
System.out.println(Optional.of("A").orElse(fallback()));
System.out.println(Optional.of("B").orElseGet(() -> fallback()));
System.out.println(Optional.<String>empty().orElseGet(() -> fallback()));
```
**Answer**:
```
fallback A
B
fallback X
```

The first line prints "fallback" although the value is present: method arguments are evaluated before the call.

---

**Q52 🟡: Predict the output — a chain with a null in the middle:**
```java
System.out.println(Optional.of("ward")
    .map(s -> s.length() > 10 ? s : null)
    .map(s -> { System.out.println("second map"); return s.length(); })
    .isPresent());
```
**Answer**:
```
false
```

The first `map` returns null, which becomes an empty Optional, so "second map" is never printed.

---

**Q53 🟡: Predict the output — immutability:**
```java
LocalDate d = LocalDate.of(2024, 2, 28);
d.plusDays(1);
System.out.println(d);
d = d.plusDays(1);
System.out.println(d + " " + d.plusYears(1));
```
**Answer**:
```
2024-02-28
2024-02-29 2025-02-28
```

The first `plusDays` is lost. 2024 is a leap year, so 29 February exists; one year later it is adjusted to the 28th.

---

**Q54 🔴: Predict the output — `Period` and `ChronoUnit`:**
```java
LocalDate a = LocalDate.of(2024, 1, 31), b = LocalDate.of(2024, 3, 1);
System.out.println(Period.between(a, b));
System.out.println(Period.between(a, b).getDays() + " vs " + ChronoUnit.DAYS.between(a, b));
```
**Answer**:
```
P1M1D
1 vs 30
```

`getDays()` is only the leftover part after one whole month. The real distance is 30 days.

---

**Q55 🟡: Predict the output — comparing instants and zones:**
```java
ZonedDateTime x = ZonedDateTime.of(2024, 3, 15, 18, 0, 0, 0, ZoneId.of("Asia/Kolkata"));
ZonedDateTime y = x.withZoneSameInstant(ZoneId.of("UTC"));
System.out.println(y.toLocalTime());
System.out.println(x.equals(y) + " " + x.isEqual(y) + " " + x.toInstant().equals(y.toInstant()));
```
**Answer**:
```
12:30
false true true
```

`equals()` also compares the zone, so it is `false`. `isEqual()` compares the moment in time. Use `isEqual` or compare instants.

---

**Q56 🔴: Predict the output — class vs interface default:**
```java
interface A { default String who() { return "A"; } }
interface B extends A { default String who() { return "B"; } }
class P { public String who() { return "P"; } }
class C1 implements A, B { }
class C2 extends P implements A, B { }
System.out.println(new C1().who() + new C2().who());
```
**Answer**:
```
BP
```

`C1`: the most specific interface wins (`B` extends `A`). `C2`: a class always beats a default.

---

**Q57 🟡: Predict the output — `putIfAbsent` and `computeIfAbsent` return values:**
```java
Map<String, Integer> m = new HashMap<>();
System.out.println(m.putIfAbsent("a", 1));
System.out.println(m.computeIfAbsent("b", k -> 2));
System.out.println(m.putIfAbsent("a", 9));
System.out.println(m.computeIfAbsent("b", k -> 9));
System.out.println(m);
```
**Answer**:
```
null
2
1
2
{a=1, b=2}
```

`putIfAbsent` returns the previous value, so `null` the first time. `computeIfAbsent` returns what is in the map after the call.

---

**Q58 🟡: Predict the output — `merge` that removes:**
```java
Map<String, Integer> stock = new TreeMap<>(Map.of("A1", 1, "B2", 3));
for (String sku : List.of("A1", "B2", "C3")) {
    stock.merge(sku, -1, (old, d) -> old + d == 0 ? null : old + d);
}
System.out.println(stock);
```
**Answer**:
```
{B2=2, C3=-1}
```

A1 reaches 0, the function returns null and the entry is removed. C3 was absent, so `merge` stores `-1` **without calling the function**. That is a real bug to watch for in stock code: use `computeIfPresent` instead.

---

**Q59 🟡: Predict the output — `reversed()` scope:**
```java
System.out.println(Stream.of("bb", "a", "cc", "d")
    .sorted(Comparator.comparing(String::length).thenComparing(Comparator.naturalOrder()).reversed())
    .toList());
```
**Answer**:
```
[cc, bb, d, a]
```

`reversed()` flips the whole comparator: longest first, and within the same length, reverse alphabetical.

---

**Q60 🔴: Predict the output — `removeIf` and a list view:**
```java
List<Integer> base = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
List<Integer> middle = base.subList(1, 5);
middle.removeIf(n -> n % 2 == 0);
System.out.println(middle + " " + base);
base.add(7);
System.out.println(middle.size());
```
**Answer**:
```
[3, 5] [1, 3, 5, 6]
Exception: java.util.ConcurrentModificationException
```

`subList` is a view, so removing through it changes the original (Day 4). After the original is changed directly, any use of the view fails.

---

> [!TIP]
> **Day 9 Completion Checklist** ✅
> - [ ] Can explain what Optional is for, and what it does **not** do
> - [ ] Know `of` vs `ofNullable` vs `empty`
> - [ ] Can demonstrate why `orElse` with a side effect is a bug
> - [ ] Know `map` vs `flatMap` on Optional
> - [ ] Can rewrite nested null checks as one chain
> - [ ] Know why Optional is not for fields, parameters or collections
> - [ ] Can name four problems with `Date`/`Calendar`/`SimpleDateFormat`
> - [ ] Can choose between `LocalDate`, `LocalDateTime`, `ZonedDateTime`, `OffsetDateTime` and `Instant`
> - [ ] Know `Period` vs `Duration` vs `ChronoUnit.DAYS.between`
> - [ ] Know the pattern-letter traps: `YYYY`, `mm`/`MM`, `hh`/`HH`
> - [ ] Can convert between `Date` and `java.time`
> - [ ] Know the store-in-UTC, convert-for-display rule
> - [ ] Can explain daylight-saving behaviour of `plusDays` vs `Duration`
> - [ ] Know why default methods were added, with a JDK example
> - [ ] Know the three diamond resolution rules and `X.super.method()`
> - [ ] Know that interface static methods are not inherited
> - [ ] Know all eight Map methods and what each returns
> - [ ] Can write a counter with `merge` and a multimap with `computeIfAbsent`
> - [ ] Can predict the output for every question in Category E

---

**Tomorrow (Day 10)**: Java 9–21 Features (modules, `var`, records, sealed classes, pattern matching, sequenced collections) + Serialization + I/O & NIO + Reflection & Annotations + Reference types 🚀
