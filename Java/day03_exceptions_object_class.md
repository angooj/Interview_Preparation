# 📘 Day 3 — Exception Handling (Complete) + Object Class Deep Dive

**Duration**: ~4.5 hours
**Goal**: Master Exception Handling from basics to advanced (most asked topic after Strings) + Object class methods

---

## 📑 Table of Contents

1. [Exception Hierarchy — The Complete Picture](#1-exception-hierarchy--the-complete-picture)
   - 1.1 What is an Exception?
   - 1.2 Throwable Hierarchy
   - 1.3 Error vs Exception
   - 1.4 Checked vs Unchecked Exceptions
   - 1.5 Common Exceptions You Must Know
   - 1.6 Errors in Practice — The Three You Will Actually Meet
2. [Exception Handling Mechanisms](#2-exception-handling-mechanisms)
   - 2.1 try-catch-finally
   - 2.2 Execution Flow in All Scenarios
   - 2.3 throw vs throws
   - 2.4 Exception Propagation
   - 2.5 Multi-catch (Java 7)
   - 2.6 try-with-resources (Java 7)
   - 2.7 Exception Chaining
   - 2.8 Stack Traces — Reading Them, and What They Cost
   - 2.9 Exceptions in Method Overriding, Constructors & Interfaces
3. [Custom Exceptions & Best Practices](#3-custom-exceptions--best-practices)
   - 3.1 When to Create Custom Exceptions
   - 3.2 Creating Custom Checked Exception
   - 3.3 Creating Custom Unchecked Exception
   - 3.4 Building a Real Exception Hierarchy
   - 3.5 Best Practices (12 Rules)
   - 3.6 Exception Handling in a Spring Boot REST API
   - 3.7 Exception Handling Patterns for Unreliable Systems
4. [Object Class — The Root of Everything](#4-object-class--the-root-of-everything)
   - 4.1 All 11 Methods
   - 4.2 toString()
   - 4.3 equals() — Deep Dive
   - 4.4 hashCode() — Deep Dive
   - 4.5 The equals/hashCode Contract
   - 4.6 clone() — Shallow vs Deep Copy
   - 4.7 finalize(), getClass(), wait/notify
   - 4.8 The `java.util.Objects` Utility Class
   - 4.9 Records — equals, hashCode and toString for Free
5. [Common Mistakes & Anti-Patterns (10)](#5-common-mistakes--anti-patterns)
6. [Interview Questions & Answers (55+)](#6-interview-questions--answers)

---

## 1. Exception Hierarchy — The Complete Picture

### 1.1 What is an Exception?

> An **exception** is an abnormal event that disrupts the normal flow of a program at **runtime**. Java provides a robust mechanism to handle these events gracefully instead of crashing.

**Real-world analogy**: Think of driving a car 🚗. The normal flow is: start → drive → reach destination. Exceptions are like: flat tire, engine overheating, road blocked. You don't ignore them — you handle them (change tire, cool engine, take detour). If you don't handle them, the journey (program) stops.

### 1.2 Throwable Hierarchy — The Complete Tree

This diagram is asked in **every** interview. Know it cold.

```
                        java.lang.Object
                              │
                      java.lang.Throwable          ← Root of all errors/exceptions
                       ┌──────┴──────┐
                       │             │
                 java.lang.Error   java.lang.Exception
                       │             │
              ┌────────┴────┐    ┌───┴──────────────────┐
              │             │    │                       │
      StackOverflow   OutOfMemory  RuntimeException   IOException
      Error           Error        (UNCHECKED)        (CHECKED)
              │                    │                       │
      VirtualMachine     ┌────────┼────────┐         ┌────┼────┐
      Error              │        │        │         │         │
                   NullPointer  ClassCast  Index   FileNot   SQL
                   Exception   Exception  OutOf   Found     Exception
                                          Bounds  Exception
                         │
                   ┌─────┼──────┐
                   │     │      │
              Arithmetic Illegal  NumberFormat
              Exception  Argument  Exception
                         Exception
```

**Key Insight**: Everything extends `Throwable`. Only `Throwable` and its subclasses can be thrown with `throw` and caught with `catch`.

### 1.3 Error vs Exception

| Feature | Error | Exception |
|---------|-------|-----------|
| **Package** | `java.lang.Error` | `java.lang.Exception` |
| **Caused by** | **JVM/System** — out of your control | **Application/Programmer** — in your control |
| **Recovery** | ❌ Usually NOT recoverable | ✅ Usually recoverable |
| **Should you catch?** | ❌ No (almost never) | ✅ Yes |
| **Examples** | `StackOverflowError`, `OutOfMemoryError`, `VirtualMachineError` | `NullPointerException`, `IOException`, `SQLException` |
| **Checked?** | ❌ Unchecked (extends `Error`) | Both checked and unchecked |

```java
// Error — JVM problem, you can't fix this
public void infinite() {
    infinite();    // StackOverflowError — infinite recursion, stack space exhausted
}

// Exception — programmer problem, you CAN handle this
public void divide() {
    int result = 10 / 0;    // ArithmeticException — handle with try-catch
}
```

> [!CAUTION]
> **Never catch `Error`** in production code (except in very rare cases like monitoring/logging tools). If you get `OutOfMemoryError`, catching it won't help — the JVM is in an unstable state. Fix the root cause instead (memory leak, incorrect configuration).

### 1.4 Checked vs Unchecked Exceptions ⚠️

This distinction is **one of the most asked topics**. Understand it deeply.

```
                    Throwable
                   ┌────┴────┐
                   │         │
                 Error    Exception
              (UNCHECKED) ┌────┴────────┐
                          │             │
                   RuntimeException   ALL OTHER
                    (UNCHECKED)      EXCEPTIONS
                                     (CHECKED)
```

| Feature | Checked Exception | Unchecked Exception |
|---------|------------------|---------------------|
| **Inherits from** | `Exception` (but NOT `RuntimeException`) | `RuntimeException` or `Error` |
| **Compiler checks?** | ✅ Yes — MUST handle or declare | ❌ No — compiler doesn't force handling |
| **When?** | **Recoverable** situations (file not found, DB down) | **Programming errors** (null pointer, bad cast) |
| **Handle with** | `try-catch` OR `throws` declaration | Optional — can use try-catch if needed |
| **Examples** | `IOException`, `SQLException`, `ClassNotFoundException`, `InterruptedException` | `NullPointerException`, `ArrayIndexOutOfBoundsException`, `ClassCastException`, `ArithmeticException` |

```java
// CHECKED — compiler forces you to handle
public void readFile() {
    FileReader fr = new FileReader("test.txt");    // ❌ Won't compile!
    // FileNotFoundException is CHECKED — must handle or declare
}

// Option 1: Handle with try-catch
public void readFile() {
    try {
        FileReader fr = new FileReader("test.txt");
    } catch (FileNotFoundException e) {
        System.out.println("File not found: " + e.getMessage());
    }
}

// Option 2: Declare with throws (pass responsibility to caller)
public void readFile() throws FileNotFoundException {
    FileReader fr = new FileReader("test.txt");     // ✅ Compiles — caller must handle
}

// UNCHECKED — compiler doesn't complain
public void divide() {
    int result = 10 / 0;    // ✅ Compiles fine! Crashes at RUNTIME with ArithmeticException
}
```

> [!IMPORTANT]
> **Why does Java have both?**
> - **Checked**: For situations the programmer should anticipate and recover from (file missing → ask user for another path, network down → retry). The compiler FORCES you to think about it.
> - **Unchecked**: For programming bugs that should be FIXED, not caught (null access → fix the null check, bad array index → fix the loop). Forcing try-catch for these would clutter every line of code.

### 1.5 Common Exceptions You Must Know

**Unchecked (RuntimeException subclasses)**:

| Exception | When it Occurs | Example |
|-----------|---------------|---------|
| `NullPointerException` | Calling method/field on `null` | `String s = null; s.length();` |
| `ArrayIndexOutOfBoundsException` | Invalid array index | `int[] a = {1,2}; a[5];` |
| `StringIndexOutOfBoundsException` | Invalid string index | `"Hi".charAt(10);` |
| `ClassCastException` | Invalid type cast | `Object o = "Hi"; Integer i = (Integer) o;` |
| `ArithmeticException` | Math error (division by zero) | `10 / 0` |
| `IllegalArgumentException` | Invalid method argument | `Thread.sleep(-1)` |
| `NumberFormatException` | Invalid number parse (extends `IllegalArgumentException`) | `Integer.parseInt("abc")` |
| `IllegalStateException` | Method called at wrong time | Calling `next()` without `hasNext()` on Iterator |
| `ConcurrentModificationException` | Modifying collection during iteration | Removing from ArrayList inside for-each |
| `UnsupportedOperationException` | Unsupported operation | `Arrays.asList(1,2).add(3)` |
| `StackOverflowError` | Deep/infinite recursion | Recursive method without base case |

**Checked (Exception subclasses, not RuntimeException)**:

| Exception | When it Occurs | Example |
|-----------|---------------|---------|
| `IOException` | I/O operation fails | File read/write failure |
| `FileNotFoundException` | File doesn't exist (extends `IOException`) | `new FileReader("missing.txt")` |
| `SQLException` | Database operation fails | Bad SQL query, connection lost |
| `ClassNotFoundException` | Class not found at runtime | `Class.forName("com.Missing")` |
| `InterruptedException` | Thread is interrupted while sleeping/waiting | `Thread.sleep()` interrupted |
| `ParseException` | Parsing fails | `new SimpleDateFormat("dd/MM").parse("abc")` |
| `CloneNotSupportedException` | `clone()` on non-Cloneable class | Object doesn't implement `Cloneable` |

---

### 1.6 Errors in Practice — The Three You Will Actually Meet

You already know you should not catch `Error`. But you *will* see these in logs, and being able to diagnose them on the spot is a strong signal in an interview.

#### `StackOverflowError`

```java
public class StackDemo {
    static int depth = 0;
    static void recurse() { depth++; recurse(); }   // no base case

    public static void main(String[] args) {
        try {
            recurse();
        } catch (StackOverflowError e) {
            System.out.println("Blew up at depth: " + depth);   // ~10,000–20,000
        }
    }
}
```

```
Each thread gets its own stack (default ~512KB–1MB, tune with -Xss)

  ┌──────────────┐  ← stack limit
  │ recurse() #N │
  │ recurse() #3 │   Each frame holds: local variables, operand stack,
  │ recurse() #2 │   return address. Frames are never popped because
  │ recurse() #1 │   no call ever returns → the stack fills → Error.
  │   main()     │
  └──────────────┘
```

| Real cause | How it shows up |
|-----------|----------------|
| Missing or unreachable recursion base case | A repeating pattern of the same few frames |
| Mutually recursive `toString()` / `equals()` | Two class names alternating in the trace |
| **Bidirectional JPA relationship serialized to JSON** | `Patient → Admission → Patient → …` repeating forever |
| Cyclic Spring bean dependency resolved lazily | Proxy frames repeating |

> [!TIP]
> **From Your Project**: The JPA version is the one you are most likely to hit. `Patient` has `List<Admission>`, and `Admission` has a back-reference to `Patient`. Jackson serializes Patient → its admissions → each admission's patient → its admissions… until the stack dies. The fixes are `@JsonManagedReference`/`@JsonBackReference`, `@JsonIgnore` on the back-reference, or — best — returning a **DTO** that simply does not contain the cycle. "Return DTOs, not entities" is a strong answer here because it solves the lazy-loading problem at the same time.

#### `OutOfMemoryError` — Read the Suffix

The message after the colon tells you which region failed, and they have completely different causes:

| Message | Region | Typical Cause |
|---------|--------|---------------|
| `Java heap space` | Heap | A genuine leak, an unbounded cache, or loading too much data at once |
| `GC overhead limit exceeded` | Heap | The JVM spent >98% of time in GC and recovered <2% — a leak, caught earlier |
| `Metaspace` | Metaspace | Too many loaded classes — classloader leaks in app servers, heavy proxy/CGLIB generation |
| `Requested array size exceeds VM limit` | Heap | Allocating an array near `Integer.MAX_VALUE` |
| `unable to create new native thread` | OS | Thread leak — creating threads without a pool |

```java
// The classic production cause: loading an unbounded result set
List<Patient> all = repository.findAll();   // ❌ 4 million rows → heap death
// ✅ Page it
Page<Patient> page = repository.findAll(PageRequest.of(0, 500));
```

> [!CAUTION]
> **Do not "fix" an `OutOfMemoryError` by raising `-Xmx`.** That only buys time if the underlying problem is a leak — the heap fills more slowly and dies later, usually at a worse moment. Raising the heap is correct only when the working set is genuinely larger than the allocation. Diagnose first with a heap dump (`-XX:+HeapDumpOnOutOfMemoryError`).

#### `NoClassDefFoundError` vs `ClassNotFoundException`

This pair is asked constantly and is genuinely confusing.

| | `ClassNotFoundException` | `NoClassDefFoundError` |
|---|---|---|
| **Type** | Checked **Exception** | **Error** |
| **When** | Explicit dynamic loading: `Class.forName()`, `loader.loadClass()` | The class was present at **compile** time but missing/broken at **runtime** |
| **Common cause** | A JDBC driver string that is wrong or a missing JAR | Missing JAR at runtime, **or** a failed static initializer (see Day 1 §15.5.5) |
| **Catchable?** | Yes, you must catch or declare it | Technically yes, but you should not |

> [!IMPORTANT]
> **The non-obvious cause of `NoClassDefFoundError` is a class that failed to initialize.** If a static block threw, the first attempt reports `ExceptionInInitializerError` and every later attempt reports `NoClassDefFoundError` for a class that is sitting right there in the JAR. When you see it in a log, always scroll up for the first occurrence — the real cause is there.

---

## 2. Exception Handling Mechanisms

### 2.1 try-catch-finally — The Foundation

```java
try {
    // Code that MIGHT throw an exception
    // This is the "risky" code
    int result = 10 / 0;
    System.out.println("After division");    // SKIPPED if exception occurs
    
} catch (ArithmeticException e) {
    // Runs ONLY if the matching exception occurs in try block
    System.out.println("Error: " + e.getMessage());    // "/ by zero"
    
} finally {
    // ALWAYS runs — whether exception occurred or not
    // Use for cleanup: close files, connections, release resources
    System.out.println("Cleanup done");
}
```

**Valid Combinations**:
```java
// 1. try-catch (most common)
try { } catch (Exception e) { }

// 2. try-finally (no catch — exception propagates, but cleanup still happens)
try { } finally { }

// 3. try-catch-finally (complete)
try { } catch (Exception e) { } finally { }

// 4. try with multiple catches (order matters!)
try { }
catch (FileNotFoundException e) { }    // More specific FIRST
catch (IOException e) { }              // Less specific AFTER
catch (Exception e) { }               // Most general LAST

// ❌ INVALID — try alone
// try { }      // Compile error — need catch or finally
```

> [!CAUTION]
> **Catch order matters!** Specific exceptions must come **before** general ones. Otherwise, the specific catch is unreachable (compile error).
> ```java
> // ❌ COMPILE ERROR — IOException catches everything before FileNotFoundException can
> catch (IOException e) { }
> catch (FileNotFoundException e) { }    // Unreachable!
> 
> // ✅ CORRECT — specific first
> catch (FileNotFoundException e) { }    // Handles file-specific issues
> catch (IOException e) { }              // Handles other I/O issues
> ```

### 2.2 Execution Flow in ALL Scenarios ⚠️

This is tested with **output prediction questions** in every interview. Trace through each carefully.

**Scenario 1: No Exception**
```java
try {
    System.out.println("1. try");          // ✅ Executes
} catch (Exception e) {
    System.out.println("2. catch");        // ❌ Skipped — no exception
} finally {
    System.out.println("3. finally");      // ✅ Always executes
}
System.out.println("4. after");            // ✅ Executes
// Output: 1. try → 3. finally → 4. after
```

**Scenario 2: Exception IS Caught**
```java
try {
    System.out.println("1. try");          // ✅ Executes
    int x = 10 / 0;                        // 💥 Exception!
    System.out.println("2. after divide"); // ❌ Skipped — exception jumped out
} catch (ArithmeticException e) {
    System.out.println("3. catch");        // ✅ Executes — exception caught
} finally {
    System.out.println("4. finally");      // ✅ Always executes
}
System.out.println("5. after");            // ✅ Executes — exception was handled
// Output: 1. try → 3. catch → 4. finally → 5. after
```

**Scenario 3: Exception NOT Caught (wrong catch type)**
```java
try {
    System.out.println("1. try");          // ✅ Executes
    int x = 10 / 0;                        // 💥 ArithmeticException!
    System.out.println("2. after");        // ❌ Skipped
} catch (NullPointerException e) {         // Wrong type — doesn't match!
    System.out.println("3. catch");        // ❌ Skipped
} finally {
    System.out.println("4. finally");      // ✅ STILL executes!
}
System.out.println("5. after");            // ❌ Skipped — exception uncaught, propagates up
// Output: 1. try → 4. finally → [CRASH: ArithmeticException]
```

**Scenario 4: Exception in catch block**
```java
try {
    throw new ArithmeticException("oops");
} catch (ArithmeticException e) {
    System.out.println("1. catch");           // ✅ Executes
    throw new RuntimeException("in catch");   // 💥 New exception!
} finally {
    System.out.println("2. finally");         // ✅ STILL executes before propagation!
}
// Output: 1. catch → 2. finally → [CRASH: RuntimeException("in catch")]
```

**Scenario 5: Return in try, code in finally ⚠️ (Classic interview trap)**
```java
public static int getValue() {
    try {
        return 1;                              // Return value 1 is "saved"
    } finally {
        return 2;                              // ⚠️ OVERRIDES the try's return!
    }
}
System.out.println(getValue());               // Output: 2
```

> [!CAUTION]
> **Never return from finally!** It silently swallows the try/catch return value AND any exceptions. This is a severe anti-pattern that makes debugging impossible.

**Scenario 6: Return in try, modification in finally**
```java
public static int getValue() {
    int x = 10;
    try {
        return x;                    // Saves value 10 to return
    } finally {
        x = 20;                      // Modifies x, but return value already saved!
    }
}
System.out.println(getValue());     // Output: 10 (NOT 20!)
// The return value was already "captured" before finally modified x
```

### 2.3 throw vs throws

| Feature | `throw` | `throws` |
|---------|---------|----------|
| **What** | Statement that **throws** an exception object | Declaration that a method **might throw** exceptions |
| **Where** | Inside method body | In method signature |
| **Followed by** | Exception **object** (`new`) | Exception **class names** |
| **Count** | One exception at a time | Multiple, comma-separated |
| **Purpose** | Actually create and throw the exception | Inform the caller about possible exceptions |

```java
// throws — declaration (in method signature)
public void readFile(String path) throws FileNotFoundException, IOException {
    // tells caller: "I might throw these, YOU handle them"
    
    // throw — actually throwing an exception (inside method body)
    if (path == null) {
        throw new IllegalArgumentException("Path cannot be null");
    }
    
    FileReader fr = new FileReader(path);    // This might throw FileNotFoundException
}
```

```java
// throw with custom message
throw new NullPointerException("Patient name cannot be null");

// throw with cause (exception chaining)
try {
    // some code
} catch (SQLException e) {
    throw new ServiceException("Failed to save patient", e);  // 'e' is the cause
}

// Re-throwing an exception
try {
    riskyOperation();
} catch (Exception e) {
    logger.error("Operation failed", e);
    throw e;    // Re-throw the SAME exception after logging
}
```

### 2.4 Exception Propagation

When an exception occurs, it travels **up the call stack** until it finds a matching catch block. If none is found, the JVM prints the stack trace and terminates the thread.

```java
public void method3() {
    System.out.println(10 / 0);       // 💥 ArithmeticException created HERE
}

public void method2() {
    method3();                         // No catch → propagates UP to method1
}

public void method1() {
    try {
        method2();                     // Exception propagates here
    } catch (ArithmeticException e) {
        System.out.println("Caught!"); // ✅ Caught here — stops propagating
    }
}

public static void main(String[] args) {
    new Test().method1();              // Calls method1
}
```

**Propagation Flow**:
```
main() → method1() → method2() → method3()
                                    💥 ArithmeticException!
                              ← propagates (no catch in method2)
           ← propagates to method1's try-catch
           ✅ CAUGHT! Execution continues normally after catch
```

**For CHECKED exceptions**, the propagation must be **declared**:
```java
// Every method in the chain must either catch OR declare with throws
public void method3() throws IOException {
    throw new IOException("file error");       // Checked — must declare
}

public void method2() throws IOException {     // Must declare — doesn't catch
    method3();
}

public void method1() {
    try {
        method2();
    } catch (IOException e) {                  // Finally caught
        System.out.println("Handled: " + e.getMessage());
    }
}
```

### 2.5 Multi-catch (Java 7+)

Catch multiple unrelated exception types in a single catch block:

```java
// BEFORE Java 7 — repetitive code
try {
    // code
} catch (IOException e) {
    logger.error("Error: " + e.getMessage());
    throw new ServiceException(e);
} catch (SQLException e) {
    logger.error("Error: " + e.getMessage());    // Same handling — code duplication!
    throw new ServiceException(e);
}

// AFTER Java 7 — multi-catch with pipe (|)
try {
    // code
} catch (IOException | SQLException e) {
    // 'e' is effectively final — cannot reassign it
    logger.error("Error: " + e.getMessage());
    throw new ServiceException(e);
}
```

**Rules for multi-catch**:
1. Exception types must be **unrelated** (neither can be a subclass of the other)
2. The variable `e` is **implicitly final** — cannot be reassigned
3. Catches are checked left to right

```java
// ❌ COMPILE ERROR — FileNotFoundException is subclass of IOException
catch (FileNotFoundException | IOException e) { }    // Redundant!

// ✅ CORRECT — unrelated exceptions
catch (IOException | SQLException | ParseException e) { }
```

### 2.6 try-with-resources (Java 7+) — Essential!

**The Problem**: Resources like files, database connections, and streams must be **closed** after use. Forgetting to close causes resource leaks (file handles, DB connections exhaust).

```java
// ❌ OLD WAY — manual closing with finally (verbose, error-prone)
FileReader fr = null;
BufferedReader br = null;
try {
    fr = new FileReader("data.txt");
    br = new BufferedReader(fr);
    String line = br.readLine();
} catch (IOException e) {
    e.printStackTrace();
} finally {
    try {
        if (br != null) br.close();       // Must null-check and handle close exception!
        if (fr != null) fr.close();
    } catch (IOException e) {
        e.printStackTrace();               // Close itself can fail!
    }
}
```

```java
// ✅ NEW WAY — try-with-resources (Java 7+) — automatic closing!
try (FileReader fr = new FileReader("data.txt");
     BufferedReader br = new BufferedReader(fr)) {
     
    String line = br.readLine();
    System.out.println(line);
    
} catch (IOException e) {
    e.printStackTrace();
}
// Resources are AUTOMATICALLY closed when try block exits — even if exception occurs!
// Close order: REVERSE of declaration (br first, then fr)
```

**How it works**: The resource must implement `AutoCloseable` (or `Closeable`) interface:

```java
public interface AutoCloseable {
    void close() throws Exception;
}

// Many JDK classes implement it:
// FileReader, BufferedReader, InputStream, OutputStream,
// Connection, Statement, ResultSet, Scanner, etc.
```

**Creating your own AutoCloseable resource**:

```java
public class DatabaseConnection implements AutoCloseable {
    private Connection conn;
    
    public DatabaseConnection(String url) throws SQLException {
        this.conn = DriverManager.getConnection(url);
        System.out.println("Connection opened");
    }
    
    public void query(String sql) {
        // Execute query
    }
    
    @Override
    public void close() throws SQLException {
        if (conn != null && !conn.isClosed()) {
            conn.close();
            System.out.println("Connection closed automatically!");
        }
    }
}

// Usage:
try (DatabaseConnection db = new DatabaseConnection("jdbc:mysql://localhost/hospital")) {
    db.query("SELECT * FROM patients");
}   // close() called automatically!
```

> [!TIP]
> **From Your Project**: In your Healthcare project, every `Connection`, `PreparedStatement`, and `ResultSet` should use try-with-resources. This prevents the common production bug of database connection pool exhaustion caused by unclosed connections.

**Suppressed Exceptions** (Java 7+):

What if both the try block AND the close() method throw exceptions?

```java
try (MyResource res = new MyResource()) {
    throw new Exception("from try");       // Primary exception
}
// MyResource.close() throws: "from close"  — this becomes SUPPRESSED

// The primary exception ("from try") is thrown.
// The close exception is added as a SUPPRESSED exception.
// You can access it via: e.getSuppressed()
```

```java
catch (Exception e) {
    System.out.println(e.getMessage());                    // "from try"
    Throwable[] suppressed = e.getSuppressed();
    for (Throwable t : suppressed) {
        System.out.println("Suppressed: " + t.getMessage()); // "from close"
    }
}
```

**Java 9 Enhancement**: You can use effectively final variables in try-with-resources:
```java
// Java 7/8 — must declare in try()
FileReader fr = new FileReader("test.txt");
try (FileReader fr2 = fr) { }               // Needed a new variable

// Java 9+ — use existing effectively final variable
FileReader fr = new FileReader("test.txt");
try (fr) { }                                 // Direct use! Cleaner
```

### 2.7 Exception Chaining (Wrapping)

Wrapping a low-level exception inside a higher-level one preserves the original cause while giving the caller a more meaningful exception:

```java
// Without chaining — original cause is LOST
try {
    connection.execute(sql);
} catch (SQLException e) {
    throw new ServiceException("Failed to save patient");
    // ❌ Original SQLException details are lost!
}

// With chaining — original cause is PRESERVED
try {
    connection.execute(sql);
} catch (SQLException e) {
    throw new ServiceException("Failed to save patient", e);
    // ✅ 'e' is the CAUSE — accessible via getCause()
}
```

```java
// Accessing the chain
catch (ServiceException e) {
    System.out.println(e.getMessage());                    // "Failed to save patient"
    System.out.println(e.getCause().getMessage());         // Original SQL error message
    System.out.println(e.getCause().getClass().getName()); // java.sql.SQLException
}

// Alternative: initCause() method
RuntimeException re = new RuntimeException("wrapper");
re.initCause(originalException);
throw re;
```

> [!IMPORTANT]
> **Always chain exceptions** when wrapping. Losing the original cause makes debugging in production nearly impossible. When you see an error log with no root cause, it means someone swallowed or didn't chain the exception.

---

### 2.8 Stack Traces — Reading Them, and What They Cost

#### Anatomy of a Stack Trace

```
Exception in thread "main" java.lang.IllegalStateException: Admission already closed
    at com.health.service.AdmissionService.close(AdmissionService.java:88)      ← where THROWN
    at com.health.service.AdmissionService.discharge(AdmissionService.java:52)
    at com.health.web.AdmissionController.discharge(AdmissionController.java:34)
    at com.health.Application.main(Application.java:12)                          ← where it STARTED
Caused by: java.sql.SQLException: Connection reset by peer                       ← the ROOT CAUSE
    at com.mysql.cj.jdbc.ConnectionImpl.execSQL(ConnectionImpl.java:1204)
    ... 3 more                                                                   ← frames identical to above
    Suppressed: java.lang.IllegalStateException: Connection already closed        ← from try-with-resources
        at com.health.db.Connection.close(Connection.java:41)
```

| Part | What It Tells You |
|------|------------------|
| First line | Exception type + message |
| **Top** `at` frame | Where the exception was **created/thrown** — start debugging here |
| **Bottom** `at` frame | The entry point that began the call chain |
| `Caused by:` | The wrapped original exception — **read the LAST `Caused by`** for the real problem |
| `... N more` | N frames identical to the enclosing trace, elided for brevity |
| `Suppressed:` | An exception from a `close()` that was discarded so the primary could propagate |

> [!TIP]
> **Reading order for a production log**: jump to the **last** `Caused by` block first — that is the root cause. Then read its **top** frame — that is the line of code that failed. Everything above is wrapping. Candidates who say "I read the stack trace from the bottom up" are half right; the precise answer is "last `Caused by`, then its top frame."

#### Programmatic Access

```java
try {
    service.discharge(id);
} catch (ServiceException e) {
    StackTraceElement[] frames = e.getStackTrace();
    StackTraceElement origin = frames[0];

    origin.getClassName();    // "com.health.service.AdmissionService"
    origin.getMethodName();   // "close"
    origin.getFileName();     // "AdmissionService.java"
    origin.getLineNumber();   // 88

    Throwable root = e;
    while (root.getCause() != null) root = root.getCause();   // walk to root cause
    System.out.println("Root: " + root);
}
```

| Method | Returns |
|--------|---------|
| `getMessage()` | The message you passed to the constructor |
| `getLocalizedMessage()` | Same by default; overridable for i18n |
| `getCause()` | The wrapped exception, or `null` |
| `getStackTrace()` | `StackTraceElement[]`, index 0 = throw site |
| `setStackTrace(...)` | Replace the trace (framework/testing use) |
| `getSuppressed()` | Exceptions discarded by try-with-resources |
| `addSuppressed(t)` | Attach one manually |
| `printStackTrace()` | Print to **`System.err`** — see the warning below |
| `fillInStackTrace()` | Re-capture the trace at the current point |

> [!CAUTION]
> **`e.printStackTrace()` does not belong in production code.** It writes to `System.err`, bypassing your logging framework entirely — so it misses your log file, your log level, your correlation ID, your ELK pipeline, and your alerting. In a container it lands in stdout/stderr with no context at all. Always use `log.error("Failed to discharge patient {}", id, e)` — note the exception is passed as the **last argument with no `{}` placeholder**, which is the SLF4J idiom that prints the full trace.

#### Why Exceptions Are Expensive — and When They Are Not

The cost is almost entirely in **`fillInStackTrace()`**, which walks the entire call stack when the exception object is constructed.

```java
// ❌ Exceptions as flow control — the anti-pattern, quantified
for (String raw : millionInputs) {
    try {
        values.add(Integer.parseInt(raw));
    } catch (NumberFormatException e) {  // thrown thousands of times
        skipped++;                        // each throw walks the whole stack
    }
}

// ✅ Check first — orders of magnitude faster
for (String raw : millionInputs) {
    if (NUMERIC.matcher(raw).matches()) values.add(Integer.parseInt(raw));
    else skipped++;
}
```

```java
// A "stackless" exception — the trick frameworks use for control-flow signals
public class NotFoundException extends RuntimeException {
    public NotFoundException(String msg) {
        super(msg, null, /*enableSuppression*/ false, /*writableStackTrace*/ false);
    }                                    //                    ↑ skips fillInStackTrace()
}
```

> [!IMPORTANT]
> **The four-argument `Throwable` constructor is a genuinely advanced talking point.** Passing `writableStackTrace = false` skips stack capture, making the exception dramatically cheaper. Spring Security, Netty and Hibernate all use this for high-frequency signalling exceptions. The trade-off is real: you lose the trace, so use it only for exceptions whose *type and message* fully explain the situation.

> [!NOTE]
> **Catching an exception is cheap; creating and throwing one is not.** A `try` block that never throws costs essentially nothing at runtime — modern JVMs use exception tables, not runtime bookkeeping. So "wrap it in try-catch for safety" carries no performance penalty; it is throwing in a loop that hurts.

---

### 2.9 Exceptions in Method Overriding, Constructors & Interfaces

The rules here produce compile errors that confuse people, and they are a reliable interview question.

#### The Overriding Rule

```
An overriding method may throw:
  ✅ FEWER checked exceptions
  ✅ NARROWER checked exceptions (subclasses of the parent's)
  ✅ NO checked exceptions at all
  ✅ ANY unchecked exception — always, no declaration needed

It may NOT throw:
  ❌ BROADER checked exceptions
  ❌ NEW checked exceptions not covered by the parent's declaration
```

```java
class Parent {
    void process() throws IOException { }
}

class Child extends Parent {
    // ✅ Same exception
    void process() throws IOException { }
}
class Child2 extends Parent {
    // ✅ Narrower — FileNotFoundException extends IOException
    void process() throws FileNotFoundException { }
}
class Child3 extends Parent {
    // ✅ None at all
    void process() { }
}
class Child4 extends Parent {
    // ✅ Unchecked is always allowed
    void process() throws IllegalStateException { }
}
class Child5 extends Parent {
    // ❌ COMPILE ERROR — Exception is BROADER than IOException
    void process() throws Exception { }
}
class Child6 extends Parent {
    // ❌ COMPILE ERROR — SQLException is unrelated to IOException
    void process() throws SQLException { }
}
```

> [!IMPORTANT]
> **Why does this rule exist? Polymorphism.** Code written against `Parent` catches `IOException` and is complete:
> ```java
> Parent p = getImplementation();     // could be any subclass
> try { p.process(); } catch (IOException e) { /* handled */ }
> ```
> If `Child5` could throw `Exception`, that caller would be broken by a subclass it has never heard of — **the checked-exception contract would no longer be checkable**. The rule is Liskov substitution applied to exceptions: a subclass must be usable wherever the parent is.

#### Constructors Are Different

```java
class Parent {
    Parent() throws IOException { }
}

class Child extends Parent {
    // ❌ COMPILE ERROR: unreported exception IOException
    Child() { }

    // ✅ A constructor MUST declare the parent constructor's checked exceptions
    Child() throws IOException { super(); }

    // ✅ ...or a broader one — constructors are NOT overridden, so no narrowing rule
    Child(int x) throws Exception { super(); }
}
```

> [!NOTE]
> **Constructors are not inherited and not overridden**, so the narrowing rule does not apply to them. What *does* apply is that the implicit `super()` call can throw, and you must account for it — either by declaring it or by catching it (which you cannot do around `super()`, since `super()` must be the first statement; the workaround is a static factory method).

#### Interfaces and Multiple Inheritance of Exceptions

```java
interface Reader  { void read() throws IOException; }
interface Scanner { void read() throws SQLException; }

class Both implements Reader, Scanner {
    // ✅ Can throw only the INTERSECTION — which here is empty
    public void read() { }

    // ❌ COMPILE ERROR — IOException is not allowed by Scanner
    // public void read() throws IOException { }
}
```

> [!TIP]
> **The intersection rule** is the logical extension of the overriding rule: the implementation must be substitutable for *every* interface it implements, so it may only throw exceptions permitted by all of them. When the declared sets do not overlap, the method can throw no checked exceptions at all. This is a genuinely advanced question — knowing it marks you out.

#### `finally`, `return` and Lost Exceptions

```java
public static int trap() {
    try {
        throw new RuntimeException("original");
    } finally {
        return 42;              // ❌ swallows the exception COMPLETELY
    }
}
System.out.println(trap());     // prints 42 — the exception vanished without a trace
```

> [!CAUTION]
> **A `return` (or `break`, or `continue`) inside `finally` discards any in-flight exception**, with no log, no warning and no trace. It is the most destructive single line in Java exception handling. Static analysis tools (SonarQube rule `S1143`, SpotBugs) flag it, and most teams fail the build on it.

---

## 3. Custom Exceptions & Best Practices

### 3.1 When to Create Custom Exceptions

Create custom exceptions when:
1. **Domain-specific errors** need distinct handling — `PatientNotFoundException`, `DuplicateAdmissionException`
2. You need to **carry additional data** — error codes, field names, severity levels
3. **Existing Java exceptions** don't convey the business meaning
4. You want to **decouple layers** — service throws business exceptions, not SQL exceptions

### 3.2 Creating Custom Checked Exception

```java
// Checked — caller MUST handle or declare
public class PatientNotFoundException extends Exception {
    
    private final String patientId;
    
    // Constructor with message
    public PatientNotFoundException(String message) {
        super(message);
        this.patientId = null;
    }
    
    // Constructor with message and cause (for chaining)
    public PatientNotFoundException(String message, Throwable cause) {
        super(message, cause);
        this.patientId = null;
    }
    
    // Constructor with additional data
    public PatientNotFoundException(String patientId, String message) {
        super(message);
        this.patientId = patientId;
    }
    
    public String getPatientId() {
        return patientId;
    }
}
```

### 3.3 Creating Custom Unchecked Exception

```java
// Unchecked — caller MAY handle (optional)
public class InvalidAssessmentException extends RuntimeException {
    
    private final String fieldName;
    private final String errorCode;
    
    public InvalidAssessmentException(String message) {
        super(message);
        this.fieldName = null;
        this.errorCode = "VALIDATION_ERROR";
    }
    
    public InvalidAssessmentException(String fieldName, String message) {
        super(message);
        this.fieldName = fieldName;
        this.errorCode = "VALIDATION_ERROR";
    }
    
    public InvalidAssessmentException(String message, Throwable cause) {
        super(message, cause);
        this.fieldName = null;
        this.errorCode = "VALIDATION_ERROR";
    }
    
    public String getFieldName() { return fieldName; }
    public String getErrorCode() { return errorCode; }
}
```

### 3.4 Building a Real Exception Hierarchy — Healthcare Project

> [!TIP]
> **From Your Project**: Here's how a clean exception hierarchy looks for the Healthcare application:

```java
// Base exception for all healthcare business exceptions
public abstract class HealthcareException extends RuntimeException {
    private final String errorCode;
    private final LocalDateTime timestamp;
    
    protected HealthcareException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
        this.timestamp = LocalDateTime.now();
    }
    
    protected HealthcareException(String errorCode, String message, Throwable cause) {
        super(message, cause);
        this.errorCode = errorCode;
        this.timestamp = LocalDateTime.now();
    }
    
    public String getErrorCode() { return errorCode; }
    public LocalDateTime getTimestamp() { return timestamp; }
}

// Specific exceptions
public class PatientNotFoundException extends HealthcareException {
    public PatientNotFoundException(String patientId) {
        super("PATIENT_NOT_FOUND", "Patient not found with ID: " + patientId);
    }
}

public class DuplicateAdmissionException extends HealthcareException {
    public DuplicateAdmissionException(String patientId) {
        super("DUPLICATE_ADMISSION", "Patient " + patientId + " is already admitted");
    }
}

public class InvalidAssessmentException extends HealthcareException {
    public InvalidAssessmentException(String field, String reason) {
        super("INVALID_ASSESSMENT", "Assessment validation failed for '" + field + "': " + reason);
    }
}
```

```
Exception Hierarchy:
RuntimeException
  └── HealthcareException (abstract base)
        ├── PatientNotFoundException
        ├── DuplicateAdmissionException
        ├── InvalidAssessmentException
        └── DocuSignIntegrationException
```

**Using it with Spring's @ControllerAdvice**:
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(PatientNotFoundException.class)
    public ResponseEntity<ErrorResponse> handlePatientNotFound(PatientNotFoundException ex) {
        ErrorResponse error = new ErrorResponse(
            ex.getErrorCode(), ex.getMessage(), ex.getTimestamp()
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }
    
    @ExceptionHandler(HealthcareException.class)   // Catch-all for business exceptions
    public ResponseEntity<ErrorResponse> handleBusinessException(HealthcareException ex) {
        ErrorResponse error = new ErrorResponse(
            ex.getErrorCode(), ex.getMessage(), ex.getTimestamp()
        );
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(error);
    }
    
    @ExceptionHandler(Exception.class)   // Catch-all safety net
    public ResponseEntity<ErrorResponse> handleUnexpected(Exception ex) {
        ErrorResponse error = new ErrorResponse(
            "INTERNAL_ERROR", "An unexpected error occurred", LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
}
```

### 3.5 Best Practices — 12 Rules

| # | Rule | Bad Example | Good Example |
|---|------|------------|--------------|
| 1 | **Catch specific exceptions** | `catch (Exception e)` | `catch (IOException e)` |
| 2 | **Never swallow exceptions** | `catch (Exception e) { }` (empty catch) | `catch (Exception e) { logger.error("msg", e); }` |
| 3 | **Use try-with-resources** | Manual close in finally | `try (var conn = getConn())` |
| 4 | **Don't use exceptions for flow control** | Catch NPE to check if null | `if (obj != null)` |
| 5 | **Log OR throw, never both** | Log then throw (double logging) | Throw and let the caller decide |
| 6 | **Chain exceptions** | `throw new X("msg")` | `throw new X("msg", cause)` |
| 7 | **Declare specific in throws** | `throws Exception` | `throws IOException, SQLException` |
| 8 | **Prefer unchecked for bugs** | Checked for null args | `throw new IllegalArgumentException(...)` |
| 9 | **Prefer checked for recoverable** | Unchecked for external failures | Checked `IOException` for file operations |
| 10 | **Document with @throws** | No documentation | `@throws PatientNotFoundException if ID is invalid` |
| 11 | **Never return from finally** | `finally { return x; }` | Remove the return from finally |
| 12 | **Catch early, throw late** | Catch low-level errors at low level | Let exceptions bubble up to appropriate handler |

```java
// RULE 4 — Don't use exceptions for flow control
// ❌ BAD
try {
    int value = Integer.parseInt(input);
} catch (NumberFormatException e) {
    value = 0;    // Using exception as an if-check
}

// ✅ GOOD — check BEFORE calling
if (input != null && input.matches("\\d+")) {
    int value = Integer.parseInt(input);
} else {
    int value = 0;
}

// RULE 5 — Log OR throw, not both
// ❌ BAD — double logging when caller also logs
catch (SQLException e) {
    logger.error("DB error", e);
    throw new ServiceException("Failed", e);    // Caller will also log!
}

// ✅ GOOD — just throw, let the handler log
catch (SQLException e) {
    throw new ServiceException("Failed to save patient", e);
}
```

### Checked vs Unchecked — When to Create Which?

| Create **Checked** Exception When... | Create **Unchecked** Exception When... |
|--------------------------------------|---------------------------------------|
| Caller CAN recover from it | It's a programming bug |
| Caller SHOULD be forced to handle | Caller shouldn't be forced (99% catch doesn't help) |
| External system failure (file, DB, API) | Invalid argument, illegal state |
| Example: `InsufficientFundsException` | Example: `InvalidPatientIdException` |

> [!NOTE]
> **Modern trend**: Most Java frameworks (Spring, Hibernate) use **unchecked exceptions** by default. Spring wraps all checked exceptions (like `SQLException`) into unchecked ones (`DataAccessException`). This is because most checked exceptions in practice are logged and re-thrown — the `throws` declaration adds noise without value.

---

### 3.6 Exception Handling in a Spring Boot REST API

This is the section interviewers dig into hardest, because it is where theory meets your actual day job. Every point below maps to code you have written.

#### The Problem: Exceptions Must Become HTTP Responses

```
Repository throws          Service translates        Controller advice maps
EmptyResultDataAccess  →   PatientNotFound       →   HTTP 404 + JSON body
                           Exception
```

Without a central handler, a leaked exception produces Spring's default error page — a stack trace exposed to the client, a `500` for what should be a `404`, and no consistent error shape for the front-end to parse.

#### Step 1 — A Consistent Error Response Body

```java
public class ErrorResponse {
    private final String  timestamp;
    private final int     status;
    private final String  error;
    private final String  message;
    private final String  path;
    private final String  traceId;          // correlate with your logs
    private Map<String, String> fieldErrors; // populated for validation failures

    // constructor, getters …
}
```

```json
{
  "timestamp": "2026-08-20T10:15:30Z",
  "status": 404,
  "error": "Not Found",
  "message": "Patient with ID P-1024 not found",
  "path": "/api/v1/patients/P-1024",
  "traceId": "a3f9c1e2"
}
```

#### Step 2 — The Global Handler

```java
@RestControllerAdvice                       // = @ControllerAdvice + @ResponseBody
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(PatientNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(
            PatientNotFoundException ex, HttpServletRequest req) {
        log.warn("Not found: {}", ex.getMessage());          // WARN — expected condition
        return build(HttpStatus.NOT_FOUND, ex.getMessage(), req);
    }

    @ExceptionHandler(DuplicateAdmissionException.class)
    public ResponseEntity<ErrorResponse> handleDuplicate(
            DuplicateAdmissionException ex, HttpServletRequest req) {
        return build(HttpStatus.CONFLICT, ex.getMessage(), req);   // 409
    }

    // Bean Validation failures from @Valid @RequestBody
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(
            MethodArgumentNotValidException ex, HttpServletRequest req) {
        Map<String, String> fields = ex.getBindingResult().getFieldErrors().stream()
            .collect(Collectors.toMap(FieldError::getField,
                                      FieldError::getDefaultMessage,
                                      (a, b) -> a));
        ErrorResponse body = base(HttpStatus.BAD_REQUEST, "Validation failed", req);
        body.setFieldErrors(fields);
        return ResponseEntity.badRequest().body(body);
    }

    // The safety net — MUST be last and MUST be the broadest
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpected(
            Exception ex, HttpServletRequest req) {
        log.error("Unhandled exception on {}", req.getRequestURI(), ex);  // ERROR + full trace
        return build(HttpStatus.INTERNAL_SERVER_ERROR,
                     "An unexpected error occurred", req);   // ⚠️ generic message to the client
    }
}
```

> [!CAUTION]
> **Never return `ex.getMessage()` for an unexpected exception.** The message may contain SQL fragments, table names, file paths or internal IDs — a genuine information-disclosure vulnerability. Log the detail server-side, return a generic message plus a `traceId` the client can quote to support. This is a security point that impresses interviewers because most candidates only think about the happy path.

#### Step 3 — Which HTTP Status for Which Exception

| Exception | Status | Meaning |
|-----------|--------|---------|
| `PatientNotFoundException` | **404** Not Found | The resource does not exist |
| `MethodArgumentNotValidException`, `ConstraintViolationException` | **400** Bad Request | The request body/params are malformed |
| `HttpMessageNotReadableException` | **400** | Unparseable JSON |
| Authentication failure | **401** Unauthorized | Not logged in |
| `AccessDeniedException` | **403** Forbidden | Logged in, but not permitted |
| `HttpRequestMethodNotSupportedException` | **405** Method Not Allowed | Wrong HTTP verb |
| `DuplicateAdmissionException`, `OptimisticLockException` | **409** Conflict | State conflict |
| Business rule violated | **422** Unprocessable Entity | Syntactically valid, semantically rejected |
| Anything unexpected | **500** Internal Server Error | Our fault, not the client's |

> [!IMPORTANT]
> **The 400-vs-500 distinction is the one to get right**: `4xx` means *the client can fix this by changing the request*; `5xx` means *the client can retry unchanged and we need to fix something*. A `NullPointerException` caused by a missing required field is still a **400** once you validate properly — returning 500 for bad input is the most common REST error-handling mistake.

#### Step 4 — `@Transactional` Rollback Rules

```java
@Transactional                                    // ⚠️ default: rolls back on UNCHECKED only
public void admit(AdmissionRequest req) throws AuditException {
    admissionRepo.save(toEntity(req));
    auditService.record(req);                     // throws AuditException (CHECKED)
}   // ❗ The admission IS COMMITTED — a checked exception does NOT trigger rollback by default
```

```java
@Transactional(rollbackFor = Exception.class)     // ✅ roll back on EVERYTHING
public void admit(AdmissionRequest req) throws AuditException { … }
```

> [!IMPORTANT]
> **Spring's default is to roll back on `RuntimeException` and `Error`, but to COMMIT on checked exceptions.** This surprises nearly everyone, and it is the reason `rollbackFor = Exception.class` appears throughout production codebases. The historical rationale is that a checked exception is a "recoverable business outcome" the caller is expected to handle — but that assumption rarely matches reality.

| Annotation | Rolls back on |
|-----------|--------------|
| `@Transactional` | `RuntimeException`, `Error` |
| `@Transactional(rollbackFor = Exception.class)` | Everything |
| `@Transactional(noRollbackFor = ValidationException.class)` | Everything unchecked *except* that one |
| `@Transactional(propagation = REQUIRES_NEW)` | Independent transaction — commits/rolls back on its own |

> [!TIP]
> **From Your Project**: This is exactly why your Healthcare audit logging runs under `REQUIRES_NEW`. The audit entry must survive even when the main business transaction rolls back — otherwise the very failures you most want a record of are the ones that erase their own audit trail. Being able to explain *why* `REQUIRES_NEW` was chosen, rather than just that it was used, is what separates a good project answer from a recited one.

> [!CAUTION]
> **Catching an exception inside a `@Transactional` method does not undo a rollback.** Once Spring's proxy has marked the transaction rollback-only, a later commit throws `UnexpectedRollbackException`. If you intend to recover, the failing work must run in its own transaction (`REQUIRES_NEW`) — swallowing the exception in the same transaction leaves it poisoned.

#### Step 5 — Where to Catch, Where to Let It Fly

```
┌──────────────┐  Catch NOTHING. Let @RestControllerAdvice handle it.
│  Controller  │  Its job is HTTP mapping, not error recovery.
└──────┬───────┘
       │
┌──────▼───────┐  Catch to TRANSLATE: turn a persistence/integration exception into
│   Service    │  a meaningful domain exception. Add business context. Then rethrow.
└──────┬───────┘
       │
┌──────▼───────┐  Catch almost nothing. Let technical exceptions propagate —
│  Repository  │  Spring already translates them into DataAccessException.
└──────────────┘
```

```java
// ✅ Service layer: translate, enrich, rethrow — never swallow
@Service
public class PatientService {
    public Patient findById(String id) {
        return repository.findById(id)
            .orElseThrow(() -> new PatientNotFoundException(
                "Patient with ID " + id + " not found"));   // domain exception, good message
    }

    public void syncWithDocuSign(String envelopeId) {
        try {
            docuSignClient.fetch(envelopeId);
        } catch (RestClientException e) {
            // translate a technical exception into a domain one, PRESERVING the cause
            throw new SignatureSyncException(
                "Failed to sync envelope " + envelopeId, e);   // ⭐ pass e as cause
        }
    }
}
```

> [!TIP]
> **From Your Project**: Your `HealthcareException` base class with `PatientNotFoundException` and `DuplicateAdmissionException` beneath it is the textbook structure, and the reason it works is that `@ExceptionHandler(HealthcareException.class)` can act as a catch-all for the whole family while more specific handlers override it for individual types. Spring picks the **most specific** matching handler, exactly like a `catch` chain — that ordering behaviour is worth stating explicitly if you are asked how the advice resolves.

---

### 3.7 Exception Handling Patterns for Unreliable Systems

Any time your code calls something that can fail independently — a database, a payment gateway, a signature service — plain try-catch is not enough. These patterns come up whenever an interviewer asks about **integration** or **microservices**, and you have lived all of them.

#### Pattern 1 — Retry with Exponential Backoff

Transient failures (a dropped connection, a brief timeout, a `503`) succeed on a second attempt. Permanent failures (a `400`, a validation error) never will.

```java
public <T> T withRetry(Supplier<T> action, int maxAttempts) {
    RuntimeException last = null;
    for (int attempt = 1; attempt <= maxAttempts; attempt++) {
        try {
            return action.get();
        } catch (TransientException e) {         // ⭐ retry ONLY transient failures
            last = e;
            long delay = (long) (Math.pow(2, attempt) * 100);   // 200ms, 400ms, 800ms…
            long jitter = ThreadLocalRandom.current().nextLong(50);
            log.warn("Attempt {}/{} failed, retrying in {}ms", attempt, maxAttempts, delay);
            try {
                Thread.sleep(delay + jitter);
            } catch (InterruptedException ie) {
                Thread.currentThread().interrupt();   // ⚠️ ALWAYS restore the flag
                throw new IllegalStateException("Retry interrupted", ie);
            }
        } catch (PermanentException e) {
            throw e;                              // ⭐ fail fast — retrying cannot help
        }
    }
    throw new RetryExhaustedException("Failed after " + maxAttempts + " attempts", last);
}
```

| Element | Why It Matters |
|---------|---------------|
| **Classify first** | Retrying a `400 Bad Request` wastes time and hides the real bug |
| **Exponential backoff** | A fixed 100ms retry hammers a struggling service and keeps it down |
| **Jitter** | Without it, every client retries at the same instant — a *thundering herd* |
| **A cap** | Unbounded retries turn a brief outage into a permanent thread leak |
| **Preserve the last cause** | Otherwise the final error says nothing about what actually failed |

> [!CAUTION]
> **`catch (InterruptedException)` must restore the interrupt flag.** Catching it clears the thread's interrupted status; if you then swallow it, the code above you can never learn that a shutdown was requested. `Thread.currentThread().interrupt()` before rethrowing is mandatory. You will meet this rule again on Day 6 — it is the single most-broken convention in Java concurrency.

> [!TIP]
> **From Your Project**: This is exactly your DocuSign integration. Envelope-status calls fail intermittently under load, so a `4xx` short-circuits immediately while a `5xx` or timeout retries with backoff. In Spring you get this declaratively with `@Retryable(include = TransientException.class, backoff = @Backoff(delay = 200, multiplier = 2))` plus a `@Recover` method — worth naming, because it shows you know the framework support as well as the mechanics.

#### Pattern 2 — Idempotency

A retry is only safe if repeating the call is harmless.

```java
// ❌ NOT idempotent — a retry creates a second admission
public void admit(AdmissionRequest req) {
    admissionRepo.save(new Admission(req));
}

// ✅ Idempotent — keyed on a client-supplied token
public Admission admit(AdmissionRequest req, String idempotencyKey) {
    return admissionRepo.findByIdempotencyKey(idempotencyKey)
        .orElseGet(() -> admissionRepo.save(new Admission(req, idempotencyKey)));
}
```

> [!IMPORTANT]
> **Retry and idempotency are a package deal.** If an interviewer asks "how do you handle a failed payment/booking/submission call?", the complete answer is: *retry transient failures with backoff, and make the operation idempotent so a retry after an ambiguous timeout cannot double-charge.* The ambiguous case — the request succeeded but the response was lost — is exactly why idempotency keys exist.

#### Pattern 3 — Circuit Breaker

Retrying against a service that is fully down just burns your own threads. A circuit breaker stops calling it for a while.

```
        failures < threshold
   ┌──────────────────────────┐
   │                          │
   ▼                          │
┌────────┐  failures ≥ N  ┌───┴────┐  timeout elapsed  ┌───────────┐
│ CLOSED │───────────────►│  OPEN  │──────────────────►│ HALF-OPEN │
│ calls  │                │ fail   │                   │ let ONE   │
│ pass   │◄───────────────│ fast,  │                   │ call test │
│through │  test call OK  │ no call│◄──────────────────│ the water │
└────────┘                └────────┘   test call fails └───────────┘
```

| State | Behaviour |
|-------|-----------|
| **CLOSED** | Normal — calls pass through, failures are counted |
| **OPEN** | Every call fails immediately without touching the remote service |
| **HALF-OPEN** | One probe call is allowed; success closes the circuit, failure reopens it |

Resilience4j gives you this as `@CircuitBreaker(name = "docusign", fallbackMethod = "queueForLater")`. The key insight to state: **failing fast protects the caller**, preventing thread-pool exhaustion from cascading an downstream outage into your own.

#### Pattern 4 — `Optional` vs Exception

```java
// ❌ Exception for an ordinary, expected outcome
public Patient find(String id) {
    Patient p = repo.get(id);
    if (p == null) throw new PatientNotFoundException(id);   // callers must try-catch
    return p;
}

// ✅ Optional when "absent" is a normal result the caller decides about
public Optional<Patient> find(String id) {
    return Optional.ofNullable(repo.get(id));
}

// The caller chooses the policy
service.find(id).orElseThrow(() -> new PatientNotFoundException(id));   // API layer
service.find(id).orElse(Patient.ANONYMOUS);                            // batch job
```

| Situation | Use |
|-----------|-----|
| Absence is normal and the caller will handle it | `Optional` |
| Absence violates a precondition and must abort | Exception |
| Both callers exist | Return `Optional`; let each caller decide |

> [!NOTE]
> **Spring Data JPA takes exactly this position**: `findById` returns `Optional<T>`, because "no such row" is an ordinary outcome, while `getReferenceById` throws, because you have asserted the row exists. Citing that is a neat way to answer "when would you use `Optional`?" with evidence rather than opinion.

#### Pattern 5 — Fail Fast vs Fail Safe

| | Fail Fast | Fail Safe |
|---|---|---|
| **On error** | Stop immediately, propagate | Log, use a fallback, keep going |
| **Right for** | Invalid input, missing config, corrupt state | Optional enrichment, analytics, caching |
| **Risk if wrong** | An outage from a non-critical dependency | Silent data corruption |

```java
// Fail fast — a missing database URL must kill startup, not surface as a 500 per request
String url = Objects.requireNonNull(env.get("DB_URL"), "DB_URL is not configured");

// Fail safe — an unavailable photo service must not block the patient record
String photo;
try {
    photo = photoClient.fetch(patientId);
} catch (Exception e) {
    log.warn("Photo service unavailable for {}, using placeholder", patientId, e);
    photo = DEFAULT_AVATAR;              // degrade gracefully
}
```

> [!IMPORTANT]
> **Choosing between them is a design decision, not a coding habit**, and that is the answer interviewers want. The question to ask is: *"if this fails, is the result still correct?"* If yes, degrade. If no, fail loudly — a wrong answer delivered confidently is worse than an error.

---

## 4. Object Class — The Root of Everything

**Every class in Java** implicitly extends `java.lang.Object`. This means every object has access to Object's 11 methods.

```java
class Patient { }
// is equivalent to:
class Patient extends Object { }
```

### 4.1 All 11 Methods of Object Class

| Method | Returns | Purpose | Override? |
|--------|---------|---------|-----------|
| `toString()` | `String` | String representation of object | ✅ Always |
| `equals(Object)` | `boolean` | Logical equality comparison | ✅ When needed |
| `hashCode()` | `int` | Hash value for hash-based collections | ✅ Always with equals() |
| `getClass()` | `Class<?>` | Runtime class of the object | ❌ `final` — cannot |
| `clone()` | `Object` | Creates a copy | ✅ Rarely (use copy constructor) |
| `finalize()` | `void` | Called before GC (⚠️ **deprecated** Java 9) | ❌ Never |
| `wait()` | `void` | Thread waits for notification | ❌ Rarely directly |
| `wait(long)` | `void` | Thread waits with timeout | ❌ Rarely directly |
| `wait(long, int)` | `void` | Thread waits with precise timeout | ❌ Rarely directly |
| `notify()` | `void` | Wakes up one waiting thread | ❌ Rarely directly |
| `notifyAll()` | `void` | Wakes up all waiting threads | ❌ Rarely directly |

### 4.2 toString()

**Default**: Returns `ClassName@hexHashCode` — useless for debugging.

```java
Patient p = new Patient("Amit", 28);
System.out.println(p);          // Default: Patient@1b6d3586 ← meaningless!
```

**Override for meaningful output**:
```java
@Override
public String toString() {
    return "Patient{name='" + name + "', age=" + age + ", id='" + patientId + "'}";
}

System.out.println(p);          // Patient{name='Amit', age=28, id='P001'}
```

> [!TIP]
> `toString()` is called automatically by: `System.out.println(obj)`, `"" + obj`, `String.valueOf(obj)`, logger statements, debugger displays. Always override it for better debugging.
>
> In production, use **Lombok's `@ToString`** to auto-generate:
> ```java
> @ToString
> public class Patient {
>     private String name;
>     private int age;
> }
> // Auto-generates: Patient(name=Amit, age=28)
> ```

### 4.3 equals() — Deep Dive

**Default behavior**: Same as `==` — compares **references** (memory addresses).

```java
Patient p1 = new Patient("P001", "Amit");
Patient p2 = new Patient("P001", "Amit");

p1.equals(p2);     // false! ← Default equals() checks if p1 and p2 are the SAME object
p1 == p2;           // false  ← Same thing
```

**Overriding equals() — The Correct Way** (5-step recipe):

```java
public class Patient {
    private String patientId;
    private String name;
    private int age;
    
    @Override
    public boolean equals(Object o) {
        // Step 1: Same reference? → true (optimization)
        if (this == o) return true;
        
        // Step 2: Null check → false
        if (o == null) return false;
        
        // Step 3: Same class? (NOT instanceof — explained below)
        if (getClass() != o.getClass()) return false;
        
        // Step 4: Cast to our type
        Patient patient = (Patient) o;
        
        // Step 5: Compare significant fields
        return age == patient.age &&
               Objects.equals(patientId, patient.patientId) &&
               Objects.equals(name, patient.name);
    }
}
```

**`getClass()` vs `instanceof` in equals()**:

| | `getClass() != o.getClass()` | `!(o instanceof Patient)` |
|---|---|---|
| Behavior | Exact same class required | Allows subclasses to be equal |
| Symmetry | ✅ Always symmetric | ⚠️ Can break symmetry |
| When to use | Default — most cases | When subclass should be "equal" to parent |

```java
// Symmetry problem with instanceof:
class Patient { }
class VIPPatient extends Patient { }

Patient p = new Patient("P001");
VIPPatient vip = new VIPPatient("P001");

// With instanceof in Patient.equals():
p.equals(vip);    // true  — vip instanceof Patient
vip.equals(p);    // false — p NOT instanceof VIPPatient
// ❌ Breaks symmetry! a.equals(b) should equal b.equals(a)
```

**The 5 Contracts of equals()**:

| Contract | Meaning | Example |
|----------|---------|---------|
| **Reflexive** | `x.equals(x)` must be `true` | Every object equals itself |
| **Symmetric** | If `a.equals(b)` then `b.equals(a)` | Both directions must agree |
| **Transitive** | If `a.equals(b)` and `b.equals(c)`, then `a.equals(c)` | Equality chains |
| **Consistent** | Multiple calls return same result (if objects unchanged) | No randomness |
| **Null** | `x.equals(null)` must be `false` | Nothing equals null |

### 4.4 hashCode() — Deep Dive

**What is a hashCode?** An integer value computed from an object's data, used by hash-based collections (`HashMap`, `HashSet`, `Hashtable`) to quickly locate objects.

```java
// Default hashCode() — identity-based (almost always different per object; not literally the address)
Patient p1 = new Patient("P001", "Amit");
Patient p2 = new Patient("P001", "Amit");
p1.hashCode();    // e.g., 123456
p2.hashCode();    // e.g., 789012 ← Different! (different objects in memory)
```

**Override to match equals()**:
```java
@Override
public int hashCode() {
    return Objects.hash(patientId, name, age);
    // Uses same fields as equals() — this is THE RULE
}

// Now:
p1.hashCode();    // e.g., 54321
p2.hashCode();    // e.g., 54321 ← Same! (same data)
```

### 4.5 The equals/hashCode Contract ⚠️

This is **one of the most critical contracts** in Java and is asked in almost every interview.

**The Rules**:
1. If `a.equals(b)` is `true` → `a.hashCode() == b.hashCode()` **MUST** be true
2. If `a.hashCode() != b.hashCode()` → `a.equals(b)` **MUST** be false
3. If `a.hashCode() == b.hashCode()` → `a.equals(b)` **MAY** be true or false (hash collision is OK)

**Visual — What happens inside HashMap**:

```
HashMap with 16 buckets:

Bucket Index = hashCode(key) & (16 - 1)    ← determines which bucket

Bucket 0: ┌─────┐
           │     │ → null
           └─────┘
Bucket 1: ┌─────┐
           │     │ → null
           └─────┘
Bucket 3: ┌─────┐    ┌──────────┐    ┌──────────┐
           │     │ →  │ K1 → V1  │ →  │ K2 → V2  │ → null
           └─────┘    └──────────┘    └──────────┘
                      K1.hashCode() & 15 == 3
                      K2.hashCode() & 15 == 3    ← Collision! Same bucket

When searching for K2:
  1. Compute K2.hashCode() → get bucket index (3)
  2. Go to bucket 3
  3. Compare K2.equals(K1) → false → move to next node
  4. Compare K2.equals(K2) → true → FOUND! Return V2
```

**What BREAKS if you override equals() without hashCode()?**

```java
// Override only equals(), NOT hashCode()
Patient p1 = new Patient("P001", "Amit");
Patient p2 = new Patient("P001", "Amit");  // Same data

p1.equals(p2);    // true ✅

Set<Patient> set = new HashSet<>();
set.add(p1);
set.contains(p2); // false! ❌ WHY?
// p2.hashCode() differs from p1.hashCode() (default = identity-based)
// p2 goes to a DIFFERENT bucket → never compared with p1 using equals()
// The set "can't find" p2 even though an equal object exists!

Map<Patient, String> map = new HashMap<>();
map.put(p1, "Found");
map.get(p2);      // null! ❌ Same problem — different bucket
```

> [!IMPORTANT]
> **Golden Rule**: If you override `equals()`, you **MUST** override `hashCode()`. If you override `hashCode()`, you **SHOULD** override `equals()`. They always go together.
>
> Use the same fields in both methods. If `equals()` compares `patientId` and `name`, then `hashCode()` must use `patientId` and `name`.

### 4.6 clone() — Shallow vs Deep Copy

**Shallow Copy**: Copies the object's fields. For primitive fields, copies the value. For reference fields, copies the **reference** (both original and clone point to the SAME nested object).

**Deep Copy**: Creates new copies of all nested objects too. Completely independent objects.

```
SHALLOW COPY:
Original Patient          Cloned Patient
┌─────────────┐           ┌─────────────┐
│ name: ──────│──────┐    │ name: ──────│──────┐
│ age: 28     │      │    │ age: 28     │      │
│ address: ───│──┐   │    │ address: ───│──┐   │
└─────────────┘  │   │    └─────────────┘  │   │
                 │   │                      │   │
                 │   └──────►"Amit"◄──────┘   │
                 │                              │
                 └──────────►Address◄───────────┘
                          (SAME object!)

DEEP COPY:
Original Patient          Cloned Patient
┌─────────────┐           ┌─────────────┐
│ name: ──────│──► "Amit"  │ name: ──────│──► "Amit" (new)
│ age: 28     │           │ age: 28     │
│ address: ───│──► Addr1  │ address: ───│──► Addr2 (new copy!)
└─────────────┘           └─────────────┘
```

```java
// Implementing clone (shallow)
public class Patient implements Cloneable {
    private String name;
    private int age;
    private Address address;   // Reference type
    
    @Override
    public Patient clone() {
        try {
            return (Patient) super.clone();   // Shallow copy
            // name → shared (but String is immutable, so OK)
            // age → copied (primitive)
            // address → shared reference! (PROBLEM for mutable objects)
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);    // Should never happen
        }
    }
    
    // Deep copy version
    public Patient deepClone() {
        try {
            Patient cloned = (Patient) super.clone();
            cloned.address = new Address(this.address);   // Create new Address copy
            return cloned;
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }
}
```

> [!TIP]
> **Modern Java practice**: Avoid `clone()`. Use **copy constructors** or **static factory methods** instead — they're cleaner and don't require `Cloneable` interface:
> ```java
> // Copy constructor — preferred approach
> public Patient(Patient other) {
>     this.name = other.name;
>     this.age = other.age;
>     this.address = new Address(other.address);   // Deep copy
> }
> 
> // Usage
> Patient original = new Patient("Amit", 28);
> Patient copy = new Patient(original);   // Clean, no Cloneable needed
> ```

### 4.7 finalize(), getClass(), wait/notify

**finalize()** — ⚠️ **DEPRECATED since Java 9**:
```java
// Called by GC before destroying the object — DO NOT USE
@Override
protected void finalize() throws Throwable {
    // Cleanup resources
    super.finalize();
}
// Problems: no guarantee it runs, delays GC, performance hit
// Use try-with-resources or explicit close() instead
```

**getClass()** — Returns the runtime class:
```java
Patient p = new Patient();
Class<?> clazz = p.getClass();

clazz.getName();           // "com.hospital.Patient"
clazz.getSimpleName();     // "Patient"
clazz.getSuperclass();     // class java.lang.Object

// Useful for runtime type checking
if (obj.getClass() == Patient.class) { }   // Exact match (no subclasses)
if (obj instanceof Patient) { }            // Includes subclasses
```

**wait() / notify() / notifyAll()** — Thread communication:
```java
// These must be called from within a synchronized block
synchronized (lock) {
    while (conditionNotMet) {
        lock.wait();          // Release lock, thread sleeps until notified
    }
    // Condition is now met, proceed
}

// Another thread:
synchronized (lock) {
    // Change the condition
    lock.notify();            // Wake up ONE waiting thread
    // lock.notifyAll();      // Wake up ALL waiting threads
}
```

These are covered in detail on Day 6 (Multithreading).

---

### 4.8 The `java.util.Objects` Utility Class

Java 7 added `java.util.Objects` precisely to remove the null-check boilerplate that surrounds every `equals()`, `hashCode()` and `toString()` you write. Interviewers notice when you use it.

| Method | What It Does | Replaces |
|--------|-------------|----------|
| `Objects.equals(a, b)` | Null-safe equality — `true` if both null | `a == null ? b == null : a.equals(b)` |
| `Objects.hash(a, b, c…)` | Combined hash of several fields | Manual `31 * result + …` loop |
| `Objects.hashCode(o)` | `0` if null, else `o.hashCode()` | A null guard |
| `Objects.toString(o)` | `"null"` if null, else `o.toString()` | A null guard |
| `Objects.toString(o, "N/A")` | Custom default for null | Ternary |
| `Objects.isNull(o)` / `nonNull(o)` | Predicate forms, for streams | `o == null` |
| `Objects.requireNonNull(o)` | Throws `NullPointerException` **immediately** | Manual check + throw |
| `Objects.requireNonNull(o, "msg")` | Same, with a useful message | — |
| `Objects.requireNonNullElse(o, def)` | Java 9 — returns `def` if null | Ternary |
| `Objects.requireNonNullElseGet(o, sup)` | Java 9 — lazy default | Ternary with a supplier |
| `Objects.compare(a, b, cmp)` | Null-aware comparison | Manual branching |

#### Before and After

```java
// ❌ Hand-written equals/hashCode — verbose and easy to get wrong
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (o == null || getClass() != o.getClass()) return false;
    Patient p = (Patient) o;
    if (id == null ? p.id != null : !id.equals(p.id)) return false;
    if (name == null ? p.name != null : !name.equals(p.name)) return false;
    return age == p.age;
}
@Override
public int hashCode() {
    int result = id != null ? id.hashCode() : 0;
    result = 31 * result + (name != null ? name.hashCode() : 0);
    result = 31 * result + age;
    return result;
}

// ✅ With Objects — same semantics, a fraction of the surface area
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (o == null || getClass() != o.getClass()) return false;
    Patient p = (Patient) o;
    return age == p.age                          // primitive → ==
        && Objects.equals(id, p.id)              // object → null-safe equals
        && Objects.equals(name, p.name);
}
@Override
public int hashCode() {
    return Objects.hash(id, name, age);
}
```

> [!CAUTION]
> **`Objects.hash(...)` boxes every argument and allocates a varargs array.** For an object in a genuinely hot path — a HashMap key hashed millions of times — the hand-rolled `31 * result + field` version avoids that allocation. For everything else, prefer readability. The single-argument case is the one to actually avoid: use `Objects.hashCode(x)`, not `Objects.hash(x)`, because the latter builds an array just to hash one value (and produces a different number).

#### Fail Fast with `requireNonNull`

```java
public class AdmissionService {
    private final PatientRepository repository;
    private final AuditLogger auditLogger;

    public AdmissionService(PatientRepository repository, AuditLogger auditLogger) {
        // ⭐ Fail at CONSTRUCTION, with a clear message — not at some later NPE
        this.repository  = Objects.requireNonNull(repository, "repository must not be null");
        this.auditLogger = Objects.requireNonNull(auditLogger, "auditLogger must not be null");
    }
}
```

> [!IMPORTANT]
> **This is the fail-fast principle**, and it is the practical answer to "how do you avoid `NullPointerException`?" A bare NPE thrown deep inside a method three calls later tells you *what* broke but not *why*; `requireNonNull` at the boundary tells you exactly which dependency was missing, at the moment it was supplied. Java 14's **Helpful NullPointerExceptions** (`-XX:+ShowCodeDetailsInExceptionMessages`, on by default from Java 15) improve the diagnostics — messages like `Cannot invoke "Patient.getName()" because "patient" is null` — but they are a debugging aid, not a substitute for validating inputs.

#### `Objects.equals` and the Autoboxing Trap

```java
Integer a = 1000, b = 1000;
a == b                   // false ❌ (outside the Integer cache)
a.equals(b)              // true  ✅ but NPE if a is null
Objects.equals(a, b)     // true  ✅ and null-safe — the right default
```

---

### 4.9 Records — `equals`, `hashCode` and `toString` for Free (Java 16+)

Everything in §4.2–4.5 is boilerplate that a **record** generates for you. Even if your project is on Java 8, knowing this shows you are current.

```java
// The entire class:
public record PatientDto(String id, String name, int age) { }
```

The compiler generates:

| Generated | Behaviour |
|-----------|-----------|
| `private final` field per component | Immutable — no setters, ever |
| A canonical constructor | Parameters in declaration order |
| Accessors named `id()`, `name()`, `age()` | **Not** `getId()` — no JavaBean prefix |
| `equals()` | Component-by-component, honouring the full contract |
| `hashCode()` | Derived from all components, consistent with `equals()` |
| `toString()` | `PatientDto[id=P-1, name=Amit, age=28]` |

```java
PatientDto a = new PatientDto("P-1", "Amit", 28);
PatientDto b = new PatientDto("P-1", "Amit", 28);

a.equals(b);                       // true  — generated, correct
a.hashCode() == b.hashCode();      // true  — contract upheld automatically
System.out.println(a);             // PatientDto[id=P-1, name=Amit, age=28]
Set.of(a).contains(b);             // true  — works correctly in hash collections
```

#### Compact Constructors — Validation Without Boilerplate

```java
public record PatientDto(String id, String name, int age) {
    public PatientDto {                                  // note: NO parameter list
        Objects.requireNonNull(id, "id must not be null");
        if (age < 0) throw new IllegalArgumentException("age must not be negative");
        name = name == null ? "UNKNOWN" : name.trim();   // may normalise before assignment
    }                                                    // fields assigned implicitly after
}
```

| Restriction | Detail |
|-------------|--------|
| Implicitly `final` | A record cannot be extended |
| Always extends `Record` | So it cannot extend any other class |
| **May** implement interfaces | Yes, freely |
| No additional instance fields | All state lives in the components |
| May add static fields/methods | Yes — factory methods are common |
| May override generated members | Yes, but rarely wise |

> [!CAUTION]
> **Records are shallowly immutable.** A `record Team(String name, List<String> members)` still exposes the *same* mutable list to every caller — `team.members().add("x")` works. True immutability needs a defensive copy in the compact constructor plus one in the accessor, exactly as discussed for `clone()` in §4.6. Interviewers who ask "are records immutable?" are usually fishing for this nuance.

> [!TIP]
> **From Your Project**: Records are the natural fit for your Healthcare **DTOs** — they are read-only data carriers whose identity is their contents, which is precisely what a record models. Entities are the opposite case: JPA requires a no-arg constructor and mutable fields, and entity equality should be based on the business key, not on every field, so entities should stay as ordinary classes. "Records for DTOs, classes for entities" is a crisp, defensible answer.

> [!NOTE]
> **If you are on Java 8**, Lombok's `@Value` (immutable) and `@Data` (mutable) generate the same members at compile time. Be ready for the follow-up: Lombok's `@Data` generates `equals`/`hashCode` over **all** fields, which on a JPA entity with a bidirectional relationship causes infinite recursion — the `StackOverflowError` from §1.6 again. The fix is `@EqualsAndHashCode(onlyExplicitlyIncluded = true)` on the business key.

---

## 5. Common Mistakes & Anti-Patterns

### Mistake 1: Empty Catch Block (Swallowing Exceptions)

```java
// ❌ THE WORST — exception is silently lost, bugs become invisible
try {
    patient = patientRepository.findById(id);
} catch (Exception e) {
    // Nothing here! The error is swallowed.
    // Production bug: "Why is patient null? No error in logs!"
}

// ✅ At minimum, LOG the exception
try {
    patient = patientRepository.findById(id);
} catch (Exception e) {
    logger.error("Failed to find patient {}", id, e);
    throw new PatientNotFoundException(id);
}
```

### Mistake 2: Catching `Exception` or `Throwable` Broadly

```java
// ❌ TOO BROAD — catches everything including bugs you should fix
try {
    processPatient(patient);
} catch (Exception e) {
    System.out.println("Something went wrong");
    // This catches NullPointerException too — hiding a real bug!
}

// ✅ CATCH SPECIFIC — handle what you expect, let bugs crash loudly
try {
    processPatient(patient);
} catch (PatientNotFoundException e) {
    return ResponseEntity.notFound().build();
} catch (DuplicateAdmissionException e) {
    return ResponseEntity.status(CONFLICT).body(e.getMessage());
}
// NullPointerException will propagate — as it should (it's a bug to fix)
```

### Mistake 3: Using Exceptions for Flow Control

```java
// ❌ BAD — exceptions are expensive (stack trace capture)
public boolean isNumeric(String str) {
    try {
        Integer.parseInt(str);
        return true;
    } catch (NumberFormatException e) {
        return false;    // Using exception as if-else — 10x slower
    }
}

// ✅ GOOD — check before calling
public boolean isNumeric(String str) {
    if (str == null || str.isEmpty()) return false;
    return str.chars().allMatch(Character::isDigit);
}
```

### Mistake 4: Losing the Original Cause When Wrapping

```java
// ❌ CAUSE LOST — impossible to debug in production
catch (SQLException e) {
    throw new ServiceException("Database error");
    // WHERE was the SQL error? What query? What table? ALL LOST.
}

// ✅ CAUSE PRESERVED — full chain visible in stack trace
catch (SQLException e) {
    throw new ServiceException("Failed to save patient record", e);
    // Stack trace shows: ServiceException → caused by: SQLException → actual DB error
}
```

### Mistake 5: Log AND Throw (Double Logging)

```java
// ❌ DOUBLE LOGGING — same error appears twice in logs
catch (IOException e) {
    logger.error("File read failed", e);      // Logged here
    throw new ServiceException("Failed", e);  // Handler will ALSO log it!
}

// ✅ CHOOSE ONE — either log OR throw
// Option A: Handle here (log + recover)
catch (IOException e) {
    logger.warn("File read failed, using default config", e);
    return getDefaultConfig();    // Recovered!
}

// Option B: Propagate (throw — let caller decide)
catch (IOException e) {
    throw new ServiceException("Failed to read config", e);
}
```

### Mistake 6: Not Overriding hashCode() with equals()

```java
// ❌ BROKEN HashMap/HashSet behavior
public class Patient {
    private String id;
    
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Patient)) return false;
        return Objects.equals(id, ((Patient) o).id);
    }
    // Missing hashCode()!
}

Set<Patient> set = new HashSet<>();
set.add(new Patient("P001"));
set.contains(new Patient("P001"));   // false! ← WRONG, should be true

// ✅ ALWAYS override both together
@Override
public int hashCode() {
    return Objects.hash(id);
}
```

### Mistake 7: Returning from finally Block

```java
// ❌ SILENTLY SWALLOWS exceptions and overrides return values
public int calculate() {
    try {
        return 10 / 0;           // ArithmeticException thrown!
    } catch (ArithmeticException e) {
        throw e;                  // Exception re-thrown...
    } finally {
        return -1;                // ...but finally's return OVERRIDES everything!
    }
}
// Returns -1, exception is silently lost. NO crash, NO error log. A silent bug.

// ✅ Never put return in finally
```

### Mistake 8: Catching CloneNotSupportedException Wrong

```java
// ❌ Forgetting to implement Cloneable
public class Patient {
    @Override
    public Patient clone() {
        return (Patient) super.clone();   // CloneNotSupportedException at runtime!
    }
}

// ✅ Implement Cloneable OR use copy constructor instead
public class Patient implements Cloneable {
    @Override
    public Patient clone() { ... }
}
// Even better: just use a copy constructor (no Cloneable needed)
```

---

### Mistake 9: Swallowing `InterruptedException` Without Restoring the Flag

```java
// ❌ Destroys the shutdown signal — the thread can never learn it was interrupted
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    log.warn("interrupted");          // flag was CLEARED by the catch, and never restored
}

// ✅ Restore the flag so callers up the stack can react
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();      // ⭐ mandatory
    throw new IllegalStateException("Interrupted while waiting", e);
}
```
Catching `InterruptedException` **clears** the thread's interrupted status. If you swallow it, a graceful shutdown silently turns into a hang — `ExecutorService.shutdownNow()` interrupts its workers, and a worker that ignored the interrupt keeps running forever. Either restore the flag or propagate the exception; never just log it.

---

### Mistake 10: `printStackTrace()` Instead of a Logger

```java
// ❌ Writes to System.err — invisible to your log file, log level, and alerting
try {
    service.discharge(id);
} catch (ServiceException e) {
    e.printStackTrace();
}

// ✅ Goes through the logging framework with full context
try {
    service.discharge(id);
} catch (ServiceException e) {
    log.error("Failed to discharge patient {}", id, e);   // exception LAST, no {} for it
}
```
`printStackTrace()` bypasses SLF4J/Logback entirely: no timestamp format, no correlation ID, no log level filtering, no appender routing to your ELK stack. In a container it lands in raw stderr with nothing to tie it to the request that caused it. The SLF4J idiom is to pass the throwable as the **final argument with no matching placeholder** — the framework detects it and prints the full trace, including every `Caused by`.

---

## 6. Interview Questions & Answers

### Category A: Exception Basics (15 Questions)

---

**Q1 🟢: What is an exception in Java?**

**Answer**: An exception is an abnormal event that disrupts normal program flow at runtime. Java provides a mechanism (`try-catch-finally`) to handle these events gracefully. All exceptions extend `java.lang.Throwable`. Exceptions are objects — they carry information about what went wrong (message, stack trace, cause).

---

**Q2 🟢: What is the difference between Error and Exception?**

**Answer**:
- **Error**: Caused by the JVM/system — not recoverable. Examples: `StackOverflowError`, `OutOfMemoryError`. You should NOT catch errors.
- **Exception**: Caused by the application/programmer — usually recoverable. Examples: `NullPointerException`, `IOException`. You SHOULD handle exceptions.

Both extend `Throwable`, but Error indicates serious problems that a reasonable application should not try to handle.

---

**Q3 🟢: What is the difference between checked and unchecked exceptions?**

**Answer**:
- **Checked**: Compiler forces you to handle (try-catch or throws). Extends `Exception` but NOT `RuntimeException`. Represents recoverable situations. Examples: `IOException`, `SQLException`.
- **Unchecked**: Compiler doesn't force handling. Extends `RuntimeException` or `Error`. Represents programming bugs. Examples: `NullPointerException`, `ArrayIndexOutOfBoundsException`.

**Key rule**: Everything that extends `RuntimeException` or `Error` is unchecked. Everything else under `Exception` is checked.

---

**Q4 🟡: Can we catch `Error` in Java? Should we?**

**Answer**: **Can we?** Yes, technically — `Error` extends `Throwable`, so it can be caught. **Should we?** Almost never. Errors indicate severe JVM problems (out of memory, stack overflow). Catching them usually doesn't help because the JVM is in an unstable state. Exception: monitoring tools sometimes catch `OutOfMemoryError` to send an alert before dying.

---

**Q5 🟡: What is the difference between `throw` and `throws`?**

**Answer**:
| `throw` | `throws` |
|---------|----------|
| Used inside method body | Used in method signature |
| Followed by an exception **object** | Followed by exception **class names** |
| Throws one exception at a time | Can declare multiple exceptions |
| Actually creates and throws | Just declares the possibility |

```java
public void validate(String id) throws PatientNotFoundException {    // throws = declaration
    if (id == null) {
        throw new PatientNotFoundException("ID is null");             // throw = action
    }
}
```

---

**Q6 🟢: What is the `finally` block? When does it execute?**

**Answer**: `finally` is a block that **always executes** after try-catch, regardless of whether an exception occurred, was caught, or not. Used for cleanup (closing files, connections).

**When it does NOT execute** (rare):
1. `System.exit()` is called before finally
2. JVM crashes
3. The thread running the try-catch is killed
4. Infinite loop in try or catch

---

**Q7 🟡: Predict the output:**
```java
public static int test() {
    try {
        return 1;
    } catch (Exception e) {
        return 2;
    } finally {
        return 3;
    }
}
System.out.println(test());
```

**Answer**: **`3`**. The finally block's `return` overrides the try block's `return`. The value 1 is "saved" by the try's return, but finally's return replaces it with 3 before the method actually returns. **Never return from finally — it silently swallows exceptions and return values.**

---

**Q8 🟡: Predict the output:**
```java
try {
    System.out.println("A");
    throw new RuntimeException();
} catch (Exception e) {
    System.out.println("B");
} catch (RuntimeException e) {    // ← What happens?
    System.out.println("C");
} finally {
    System.out.println("D");
}
```

**Answer**: **Compile error!** `RuntimeException` extends `Exception`, so the `catch (Exception e)` already catches `RuntimeException`. The second catch is unreachable. Specific exceptions must come **before** general ones.

---

**Q9 🟡: What is exception propagation? How does it work?**

**Answer**: When an exception occurs in a method and is not caught there, it propagates (travels) up the **call stack** to the calling method. This continues until a matching catch block is found. If no catch block is found in the entire call stack, the JVM prints the stack trace and terminates the thread.

For unchecked exceptions, propagation is automatic. For checked exceptions, each method in the chain must either catch OR declare with `throws`.

---

**Q10 🟡: What is `try-with-resources`? Why was it introduced?**

**Answer**: A Java 7 feature that automatically closes resources when the try block exits. The resource must implement `AutoCloseable`. It was introduced to eliminate resource leak bugs caused by forgetting to close resources in finally blocks.

```java
try (BufferedReader br = new BufferedReader(new FileReader("file.txt"))) {
    String line = br.readLine();
}
// br.close() is called automatically — even if exception occurs!
```

Benefits: cleaner code, no resource leaks, handles close() exceptions via suppression mechanism.

---

**Q11 🟡: What are suppressed exceptions in try-with-resources?**

**Answer**: When both the try block AND the `close()` method throw exceptions, the try block's exception is the "primary" one, and the close() exception is "suppressed" (attached to the primary). This prevents the close exception from hiding the real error.

```java
catch (Exception e) {
    e.getMessage();                    // Primary exception
    e.getSuppressed();                 // Array of suppressed exceptions from close()
}
```

---

**Q12 🟡: What is multi-catch? What are its rules?**

**Answer**: Java 7 allows catching multiple unrelated exception types in one catch block using `|` (pipe):

```java
catch (IOException | SQLException e) { }
```

Rules: (1) Exception types must be unrelated (no parent-child). (2) The variable `e` is implicitly `final`. (3) Reduces code duplication when handling is identical.

---

**Q13 🟢: What is `NullPointerException`? How to avoid it?**

**Answer**: Thrown when you call a method or access a field on a `null` reference.

Prevention techniques:
1. Null checks: `if (obj != null)`
2. `Optional<T>` (Java 8): `Optional.ofNullable(obj).orElse(default)`
3. Objects.requireNonNull(): `Objects.requireNonNull(param, "must not be null")`
4. Use `"literal".equals(variable)` instead of `variable.equals("literal")`
5. Avoid returning `null` — return empty collections or Optional
6. `@NonNull` / `@Nullable` annotations

---

**Q14 🟡: What is exception chaining? Why is it important?**

**Answer**: Wrapping a low-level exception inside a higher-level one while preserving the original as the "cause":

```java
catch (SQLException e) {
    throw new ServiceException("Failed to save patient", e);   // e is the cause
}
```

Important because: (1) The caller gets a meaningful business exception. (2) The original technical error is preserved for debugging. (3) Stack trace shows the full chain. Without chaining, the root cause is lost and production debugging becomes impossible.

---

**Q15 🟡: What is `final` vs `finally` vs `finalize()`?**

**Answer**:
| | `final` | `finally` | `finalize()` |
|---|---------|-----------|-------------|
| Type | Keyword | Block | Method |
| Purpose | Prevent change/override/extend | Ensure cleanup always runs | GC callback before destruction |
| Usage | Variables, methods, classes | After try-catch | Override in Object subclass |
| Status | ✅ Active | ✅ Active | ⚠️ **Deprecated** (Java 9) |

`final int x = 10;` — constant. `finally { conn.close(); }` — cleanup. `finalize()` — don't use, use `try-with-resources` instead.

---

### Category B: Custom Exceptions & Best Practices (8 Questions)

---

**Q16 🟡: How do you create a custom exception?**

**Answer**: Extend `Exception` (for checked) or `RuntimeException` (for unchecked). Provide constructors for message and cause:

```java
public class PatientNotFoundException extends RuntimeException {
    public PatientNotFoundException(String message) {
        super(message);
    }
    public PatientNotFoundException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

**Q17 🟡: When should you create a checked vs unchecked custom exception?**

**Answer**: **Checked** when the caller can meaningfully recover (retry, use default, ask user). **Unchecked** when it's a programming error or the caller can't do anything useful (invalid argument, illegal state). Modern frameworks (Spring) prefer unchecked because most checked exceptions end up being logged-and-rethrown anyway.

---

**Q18 🔴: How do you implement a global exception handler in Spring Boot?**

**Answer**: Using `@RestControllerAdvice` with `@ExceptionHandler` methods:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(PatientNotFoundException.class)
    public ResponseEntity<ErrorResponse> handle(PatientNotFoundException ex) {
        return ResponseEntity.status(NOT_FOUND)
            .body(new ErrorResponse(ex.getMessage()));
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleAll(Exception ex) {
        return ResponseEntity.status(INTERNAL_SERVER_ERROR)
            .body(new ErrorResponse("Unexpected error"));
    }
}
```

This centralizes exception-to-HTTP-response mapping, keeping controllers clean.

---

**Q19 🟡: What happens if an exception is thrown in a `catch` block?**

**Answer**: The exception propagates normally. The `finally` block still executes before the new exception leaves the method. If there's no enclosing try-catch to handle it, it propagates up the call stack.

```java
try {
    throw new RuntimeException("first");
} catch (RuntimeException e) {
    throw new RuntimeException("second");   // New exception from catch
} finally {
    System.out.println("finally runs");     // Still executes!
}
// "finally runs" prints, then RuntimeException("second") propagates
```

---

**Q20 🟡: Can a `try` block exist without `catch`?**

**Answer**: Yes, `try` can exist with only `finally` (no `catch`):
```java
try {
    riskyOperation();
} finally {
    cleanup();    // Cleanup happens, but exception still propagates
}
```
The exception is NOT caught — it propagates to the caller. But finally ensures cleanup happens first. This is used in try-with-resources internally.

---

**Q21 🟡: What is `StackOverflowError` vs `OutOfMemoryError`?**

**Answer**:
| | StackOverflowError | OutOfMemoryError |
|---|---|---|
| Memory area | Stack (per thread) | Heap (shared) |
| Cause | Too-deep/infinite recursion | Too many objects, memory leak |
| Fix | Add base case, reduce recursion depth | Increase heap (`-Xmx`), fix leak |
| Example | `void f() { f(); }` | Creating millions of objects without GC |
| Type | Error (unchecked) | Error (unchecked) |

---

**Q22 🟡: Can we have a `return` statement in `finally`?**

**Answer**: **Yes, but NEVER do it.** A return in finally overrides the try/catch return value AND silently swallows any exception being thrown. It's a severe anti-pattern that creates silent bugs.

---

**Q23 🔴: What is the difference between `ClassNotFoundException` and `NoClassDefFoundError`?**

**Answer**:
| | ClassNotFoundException | NoClassDefFoundError |
|---|---|---|
| Type | Checked Exception | Error (unchecked) |
| When | Class not found at **runtime** via reflection | Class present at **compile time** but missing at runtime |
| Cause | `Class.forName("Missing")`, `ClassLoader.loadClass()` | Deleted jar, corrupt classpath after compilation |
| Fix | Check classpath, verify class name | Fix deployment, rebuild dependencies |

---

### Category C: Object Class (12 Questions)

---

**Q24 🟢: What is the `Object` class? Why is it important?**

**Answer**: `Object` is the root class of all Java classes. Every class implicitly extends Object. It provides 11 fundamental methods that every object inherits: `toString()`, `equals()`, `hashCode()`, `getClass()`, `clone()`, `finalize()`, `wait()` (3 overloads), `notify()`, `notifyAll()`. It establishes the common behavior contract for all Java objects.

---

**Q25 🟢: Why should you override `toString()`?**

**Answer**: Default `toString()` returns `ClassName@hexHashCode` which is meaningless. Override to provide human-readable representation for: debugging, logging, error messages, UI display. It's called automatically by `println()`, string concatenation, and loggers. In production, use Lombok's `@ToString` for auto-generation.

---

**Q26 🟢: What is the `equals()` and `hashCode()` contract?**

**Answer**: Three rules:
1. If `a.equals(b)` → `a.hashCode() == b.hashCode()` **MUST** be true
2. If `a.hashCode() != b.hashCode()` → `a.equals(b)` **MUST** be false
3. If `a.hashCode() == b.hashCode()` → `a.equals(b)` **MAY** be true or false

Breaking rule 1 causes `HashMap`/`HashSet` to malfunction — equal objects end up in different buckets and can't find each other.

---

**Q27 🟡: What happens if you override `equals()` without `hashCode()`?**

**Answer**: Hash-based collections (`HashMap`, `HashSet`) will malfunction. Two logically equal objects will have different hash codes, land in different buckets, and never be compared with `equals()`. Result: `set.contains(equalObject)` returns `false`, `map.get(equalKey)` returns `null`.

---

**Q28 🟡: What is the difference between `==` and `equals()`?**

**Answer**:
- `==`: Compares **references** (memory addresses) for objects; compares **values** for primitives
- `equals()`: Compares **content/logical equality** (if properly overridden)

Default `Object.equals()` uses `==` (reference comparison). Classes like `String`, `Integer`, `LocalDate` override it for content comparison. Your custom classes should override it if logical equality matters.

---

**Q29 🟡: How do you properly override `equals()`?**

**Answer**: 5-step recipe:
1. Check `this == obj` (same reference → true)
2. Check `obj == null` (null → false)
3. Check `getClass()` match (different class → false)
4. Cast to your type
5. Compare significant fields using `Objects.equals()` for objects, `==` for primitives

Follow contracts: reflexive, symmetric, transitive, consistent, null-returns-false.

---

**Q30 🟡: What is the difference between shallow copy and deep copy?**

**Answer**:
- **Shallow copy**: Copies field values. For references, copies the reference (not the object). Both copies share the same nested objects.
- **Deep copy**: Copies everything including nested objects. Completely independent copies.

```java
// Shallow: clone.address == original.address (same object)
// Deep: clone.address != original.address (different object, same data)
```

Use deep copy when the cloned object should be completely independent. Prefer copy constructors over `clone()`.

---

**Q31 🟡: Why is `clone()` considered broken? What to use instead?**

**Answer**: `clone()` problems:
1. Requires `Cloneable` marker interface (no method — confusing design)
2. Returns `Object` — needs casting
3. Performs shallow copy by default — must manually implement deep copy
4. Doesn't call constructors — can create objects in invalid state
5. `CloneNotSupportedException` is checked — annoying to handle

**Better alternatives**: Copy constructors, static factory methods (`Patient.copyOf(original)`), or serialization-based deep copy.

---

**Q32 🟡: What is `getClass()` and how is it different from `instanceof`?**

**Answer**:
- `getClass()`: Returns exact runtime class. `obj.getClass() == Patient.class` — only matches Patient, NOT subclasses.
- `instanceof`: Type check including subclasses. `obj instanceof Patient` — true for Patient AND all its subclasses.

Use `getClass()` in `equals()` for strict type matching. Use `instanceof` when you want to include subclass compatibility.

---

**Q33 🟡: Why is `finalize()` deprecated? What replaces it?**

**Answer**: Deprecated in Java 9 because:
1. No guarantee it will be called (GC may never run)
2. Delays garbage collection (objects must be finalized first)
3. Performance overhead
4. Can "resurrect" objects (making them reachable again) — confusing
5. Order of finalization is unpredictable

**Replacements**: `try-with-resources` for I/O resources, `Cleaner` (Java 9+) for native resources, explicit `close()` methods.

---

**Q34 🔴: What is the `wait()` and `notify()` mechanism?**

**Answer**: Methods for **inter-thread communication**. Must be called inside a `synchronized` block on the lock object.

- `wait()`: Thread releases the lock and sleeps until another thread calls `notify()`/`notifyAll()` on the same object
- `notify()`: Wakes up ONE waiting thread — which one is up to the JVM
- `notifyAll()`: Wakes up ALL waiting threads (preferred — avoids missed signals)

```java
// Producer-Consumer pattern
synchronized (buffer) {
    while (buffer.isFull()) {
        buffer.wait();              // Producer releases lock and waits
    }
    buffer.add(item);
    buffer.notifyAll();             // Wake up consumers
}
```

Modern alternative: `java.util.concurrent` classes (`BlockingQueue`, `Condition`, `Lock`).

---

**Q35 🔴: Why must `wait()` be called in a loop, not an `if`?**

**Answer**: Because of **spurious wakeups** — a thread can wake up without being notified (JVM specification allows this). Also, between getting notified and reacquiring the lock, another thread might have changed the condition.

```java
// ❌ WRONG — if
synchronized (lock) {
    if (conditionNotMet) {
        lock.wait();         // Wakes up, but condition might still not be met!
    }
    proceed();               // May proceed with invalid state
}

// ✅ CORRECT — while loop
synchronized (lock) {
    while (conditionNotMet) {
        lock.wait();         // Re-checks condition after each wakeup
    }
    proceed();               // Guaranteed condition is met
}
```

---

### Category D: Tricky Output Questions (10 Questions)

---

**Q36 🟢: Predict the output:**
```java
try {
    System.out.println("try");
    return;
} finally {
    System.out.println("finally");
}
```

**Answer**: `try` then `finally`. The finally block executes even when try has a `return` statement.

---

**Q37 🟡: Predict the output:**
```java
public static int test() {
    int x = 10;
    try {
        return x;
    } finally {
        x = 20;
    }
}
System.out.println(test());
```

**Answer**: **`10`**. The return value (10) is saved before the finally block runs. Finally changes `x` to 20, but the already-saved return value (10) is used. Primitives are returned by value.

---

**Q38 🟡: Predict the output:**
```java
try {
    System.out.println("A");
    int x = 10 / 0;
    System.out.println("B");
} catch (ArithmeticException e) {
    System.out.println("C");
} catch (Exception e) {
    System.out.println("D");
} finally {
    System.out.println("E");
}
System.out.println("F");
```

**Answer**: `A C E F`
- "A" prints, then division by zero occurs, "B" is skipped
- ArithmeticException caught by first catch → "C"
- Finally always runs → "E"
- Execution continues normally → "F"

---

**Q39 🟡: Predict the output:**
```java
try {
    try {
        throw new ArithmeticException("inner");
    } finally {
        System.out.println("inner finally");
    }
} catch (ArithmeticException e) {
    System.out.println("caught: " + e.getMessage());
} finally {
    System.out.println("outer finally");
}
```

**Answer**:
```
inner finally
caught: inner
outer finally
```
Inner try has no catch → inner finally runs → exception propagates to outer try → caught → outer finally runs.

---

**Q40 🟡: What is printed?**
```java
System.out.println(1);
try {
    System.out.println(2);
    System.exit(0);
    System.out.println(3);
} finally {
    System.out.println(4);
}
System.out.println(5);
```

**Answer**: `1 2`. `System.exit(0)` terminates the JVM immediately. The finally block does NOT execute (one of the rare cases). Lines 3, 4, 5 never print.

---

**Q41 🟡: Predict the output:**
```java
Object o = null;
try {
    o.toString();
} catch (NullPointerException e) {
    System.out.println("NPE");
} catch (Exception e) {
    System.out.println("Exception");
} finally {
    System.out.println("Finally");
}
```

**Answer**: `NPE Finally`. `NullPointerException` is caught by the first matching catch. Finally always executes.

---

**Q42 🟡: Can you throw `null` in Java?**

**Answer**: `throw null;` compiles but throws **`NullPointerException`** at runtime (because `throw` tries to use the null reference). This is a weird edge case — never do this.

```java
try {
    throw null;
} catch (NullPointerException e) {
    System.out.println("NPE caught");   // This executes!
}
```

---

**Q43 🔴: Predict the output:**
```java
public static String test() {
    try {
        throw new RuntimeException("error");
    } catch (RuntimeException e) {
        return "catch";
    } finally {
        return "finally";
    }
}
System.out.println(test());
```

**Answer**: **`"finally"`**. The catch block sets the return to "catch", but the finally block's return overrides it to "finally". The `RuntimeException` was already handled by the catch block, so nothing is lost here. The danger appears when the catch block **throws**: a `return` in finally would silently discard that exception too, which is why you should never return from finally.

---

**Q44 🟡: What happens here?**
```java
try {
    int[] arr = new int[5];
    arr[10] = 50;
} catch (ArrayIndexOutOfBoundsException | ArithmeticException e) {
    System.out.println("Multi-caught: " + e.getClass().getSimpleName());
    // e = new RuntimeException("test");    ← Would this compile?
}
```

**Answer**: Prints `Multi-caught: ArrayIndexOutOfBoundsException`. The commented line would **NOT compile** because in a multi-catch, the variable `e` is **implicitly final** and cannot be reassigned.

---

**Q45 🔴: Predict the output:**
```java
public class Test {
    public static void main(String[] args) {
        try {
            method1();
        } catch (Exception e) {
            System.out.println(e.getMessage());
            System.out.println("Suppressed: " + e.getSuppressed().length);
        }
    }
    
    static void method1() throws Exception {
        try (AutoCloseable c = () -> { throw new Exception("close"); }) {
            throw new Exception("try");
        }
    }
}
```

**Answer**:
```
try
Suppressed: 1
```
The exception from try block ("try") is the primary exception. The exception from close() ("close") is suppressed and attached to the primary. `getSuppressed()` returns an array with 1 element.

---

### Category E: Scenario-Based Questions (10 Questions)

---

**Q46 🟡: In your project, how did you handle exceptions?**

**Answer**: *(Use your Project Story Bank)*

"In the Healthcare project, I implemented a 3-layer exception handling strategy:

1. **Custom exception hierarchy**: `HealthcareException` (base) → `PatientNotFoundException`, `DuplicateAdmissionException`, `InvalidAssessmentException`. All unchecked (extending `RuntimeException`), carrying error codes and timestamps.

2. **`@RestControllerAdvice`**: A global handler that mapped business exceptions to HTTP responses — `PatientNotFoundException` → 404, `DuplicateAdmissionException` → 409 (Conflict), validation errors → 400. A catch-all for unexpected exceptions returned 500.

3. **Exception chaining**: When the repository layer threw `DataAccessException`, we wrapped it in a `ServiceException` with the original cause preserved for debugging."

---

**Q47 🟡: How would you handle a checked exception that you can't recover from?**

**Answer**: Wrap it in an unchecked exception and let it propagate:

```java
try {
    Class.forName("com.driver.Missing");
} catch (ClassNotFoundException e) {
    throw new RuntimeException("Required driver not found", e);
}
```

This is what Spring does — wraps all checked exceptions (like `SQLException`) into unchecked `DataAccessException`. The caller isn't forced to handle something they can't fix.

---

**Q48 🟡: What is the difference between `throw e` and `throw new Exception(e)`?**

**Answer**:
- `throw e`: Re-throws the **original** exception with its original stack trace intact
- `throw new Exception(e)`: Creates a **new** exception wrapping the original. New stack trace starting from this point, original is the cause

```java
// Option 1 — rethrow
catch (IOException e) {
    throw e;                          // Same object, same stack trace
}

// Option 2 — wrap
catch (IOException e) {
    throw new ServiceException(e);    // New object, original is getCause()
}
```

Use `throw e` when you just want to log and re-throw. Use wrapping when you want to translate exception types across layers.

---

**Q49 🟢: Can we throw checked exceptions from a method without declaring in throws?**

**Answer**: No. If a method throws a checked exception, it MUST declare it with `throws`. The compiler enforces this. Unchecked exceptions don't need `throws` declaration (but you can still add it for documentation).

---

**Q50 🟡: Can a child class throw a broader checked exception than the parent?**

**Answer**: **No**. When overriding a method, the child can throw:
- The **same** checked exception
- A **narrower** (subclass) checked exception
- **No** checked exception at all
- Any **unchecked** exception (regardless of parent)

But NEVER a **broader** checked exception. This is because the caller is handling based on the parent's declaration — a broader exception would slip through unhandled.

```java
class Parent {
    void read() throws FileNotFoundException { }   // Narrow
}
class Child extends Parent {
    // void read() throws IOException { }           // ❌ Broader — compile error!
    void read() throws FileNotFoundException { }    // ✅ Same — OK
    // void read() { }                              // ✅ None — OK
}
```

---

**Q51 🟡: What exception does `Integer.parseInt("abc")` throw?**

**Answer**: `NumberFormatException` — which extends `IllegalArgumentException` → `RuntimeException`. It's unchecked, so you don't need try-catch, but you should validate input before parsing in production code.

---

**Q52 🟡: How to make an object `AutoCloseable`?**

**Answer**: Implement the `AutoCloseable` interface and its single `close()` method:

```java
public class MyResource implements AutoCloseable {
    @Override
    public void close() throws Exception {
        // Release resources
    }
}

try (MyResource res = new MyResource()) {
    // Use resource
}   // close() called automatically
```

`Closeable` (extends `AutoCloseable`) is for I/O resources — its `close()` throws only `IOException` and is idempotent (safe to call multiple times).

---

**Q53 🔴: What is `ExceptionInInitializerError`? When does it occur?**

**Answer**: Thrown when a static initializer block or static variable initialization throws an exception:

```java
class Broken {
    static int x = 10 / 0;    // ArithmeticException during class loading
    // → Wrapped in ExceptionInInitializerError
}
```

It's an `Error` (not Exception) because it means the class cannot be loaded — the class is permanently unusable for the rest of the JVM's lifetime.

---

**Q54 🟡: What is a `StackTraceElement`? How to use it?**

**Answer**: Each element in a stack trace represents a single frame — a method call. You can programmatically access it:

```java
catch (Exception e) {
    StackTraceElement[] stack = e.getStackTrace();
    for (StackTraceElement elem : stack) {
        System.out.println(elem.getClassName() + "." + 
                          elem.getMethodName() + ":" + 
                          elem.getLineNumber());
    }
}
// Output: com.hospital.PatientService.save:42
//         com.hospital.PatientController.create:28
```

---

**Q55 🔴: How do custom exceptions help with microservices?**

**Answer**: In microservices, custom exceptions help standardize error responses across services:

1. Each microservice defines its own exception hierarchy
2. A `@ControllerAdvice` maps exceptions to standard error DTOs with error codes
3. When Service A calls Service B and gets an error response, Service A can create an appropriate exception from the error code
4. Error codes (like `PATIENT_NOT_FOUND`, `INVALID_ASSESSMENT`) are shared across services via a common library or documented API contract
5. This enables consistent error handling, logging, and monitoring across the entire system

---

> [!TIP]
> **Day 3 Completion Checklist** ✅
> - [ ] Can draw the Throwable hierarchy from memory
> - [ ] Know the difference between Error, checked Exception, and unchecked Exception
> - [ ] Can trace try-catch-finally execution flow in all 6 scenarios
> - [ ] Understand `throw` vs `throws` with examples
> - [ ] Can explain exception propagation up the call stack
> - [ ] Know multi-catch rules and try-with-resources with `AutoCloseable`
> - [ ] Can explain suppressed exceptions
> - [ ] Can create custom checked and unchecked exceptions with best practices
> - [ ] Know all 12 exception handling best practices
> - [ ] Can list all 11 Object class methods
> - [ ] Can override `equals()` correctly with the 5-step recipe
> - [ ] Understand the equals/hashCode contract and what breaks without it
> - [ ] Know shallow vs deep copy and why `clone()` is discouraged
> - [ ] Can explain `finalize()` deprecation and its replacement
> - [ ] Can predict output for all 10 tricky questions
> - [ ] Can diagnose `StackOverflowError` from a bidirectional JPA relationship
> - [ ] Know what each `OutOfMemoryError` suffix means
> - [ ] Can distinguish `ClassNotFoundException` from `NoClassDefFoundError`
> - [ ] Can read a stack trace: last `Caused by`, then its top frame
> - [ ] Know why exceptions are expensive (`fillInStackTrace`) and how to make them cheap
> - [ ] Know the overriding rule: narrower or fewer checked exceptions only
> - [ ] Can design a `@RestControllerAdvice` and map exceptions to HTTP status codes
> - [ ] Know that `@Transactional` does NOT roll back on checked exceptions by default
> - [ ] Can explain retry + backoff + jitter, idempotency, and circuit breaker
> - [ ] Know `Objects.requireNonNull` / `Objects.hash` and what records generate

---

**Tomorrow (Day 4)**: Collections Framework — Part 1 (List, Set, Map internals, HashMap deep dive — the second most asked topic after Strings) 🚀
