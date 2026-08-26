# 📘 Day 7 — Java Concurrency API (java.util.concurrent)

**Date**: Aug 24, 2026 | **Duration**: ~5 hours
**Goal**: Master the modern concurrency toolkit — ExecutorService, CompletableFuture, Locks, Synchronizers, and Atomic classes. This is what you use in real projects instead of raw `Thread` and `synchronized`.

---

## 📑 Table of Contents

1. [ExecutorService & Thread Pools](#1-executorservice--thread-pools)
   - 1.1 Why Thread Pools?
   - 1.2 ExecutorService Interface
   - 1.3 ThreadPoolExecutor Deep Dive
   - 1.4 Types of Thread Pools (Executors Factory)
   - 1.5 Submitting Tasks — execute() vs submit()
   - 1.6 Shutting Down a Pool
2. [Callable, Future & CompletableFuture](#2-callable-future--completablefuture)
   - 2.1 Callable vs Runnable
   - 2.2 Future Interface
   - 2.3 CompletableFuture Deep Dive (CRITICAL)
   - 2.4 Chaining — thenApply, thenCompose, thenCombine
   - 2.5 Combining Multiple Futures — allOf, anyOf
   - 2.6 Exception Handling — exceptionally, handle
   - 2.7 Real Project Pipeline Example
3. [Locks (java.util.concurrent.locks)](#3-locks-javautilconcurrentlocks)
   - 3.1 ReentrantLock vs synchronized
   - 3.2 tryLock() — Non-blocking & Timed
   - 3.3 ReadWriteLock (ReentrantReadWriteLock)
   - 3.4 StampedLock (Java 8)
4. [Synchronizers](#4-synchronizers)
   - 4.1 CountDownLatch
   - 4.2 CyclicBarrier
   - 4.3 CountDownLatch vs CyclicBarrier
   - 4.4 Semaphore
   - 4.5 Phaser
5. [BlockingQueue](#5-blockingqueue)
   - 5.1 What is BlockingQueue?
   - 5.2 Implementations
   - 5.3 Producer-Consumer with BlockingQueue
6. [Atomic Classes](#6-atomic-classes)
   - 6.1 CAS (Compare-And-Swap)
   - 6.2 AtomicInteger, AtomicLong, AtomicBoolean
   - 6.3 AtomicReference
   - 6.4 LongAdder & LongAccumulator
7. [ThreadLocal](#7-threadlocal)
8. [ForkJoinPool](#8-forkjoinpool)
9. [Common Mistakes & Anti-Patterns](#9-common-mistakes--anti-patterns)
10. [Interview Questions & Answers (60+)](#10-interview-questions--answers)

---

## 1. ExecutorService & Thread Pools

### 1.1 Why Thread Pools?

Creating a new `Thread` for every task is expensive:
- **Thread creation cost**: OS allocates stack memory (~512KB-1MB per thread), registers, context
- **Unbounded threads**: 10,000 simultaneous requests = 10,000 threads = OOM crash
- **No reuse**: Thread dies after task completion — waste of resources

**Thread Pool**: A fixed set of reusable threads. Tasks are submitted to a queue; idle threads pick tasks from the queue.

```
┌────────────────── Thread Pool ──────────────────┐
│                                                  │
│  Task Queue (BlockingQueue)                      │
│  ┌──────┬──────┬──────┬──────┬──────┐           │
│  │Task 5│Task 4│Task 3│Task 2│Task 1│ ──►       │
│  └──────┴──────┴──────┴──────┴──────┘           │
│           ↓           ↓           ↓              │
│    ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│    │ Thread 1 │ │ Thread 2 │ │ Thread 3 │       │
│    │(running  │ │(running  │ │(idle,    │       │
│    │ Task 1)  │ │ Task 2)  │ │ waiting) │       │
│    └──────────┘ └──────────┘ └──────────┘       │
│    Core Pool Size = 3                            │
└──────────────────────────────────────────────────┘
```

### 1.2 ExecutorService Interface

`ExecutorService` manages a pool of threads and provides methods to submit tasks and control the pool lifecycle.

```java
// Creating a pool
ExecutorService pool = Executors.newFixedThreadPool(4);

// Submitting tasks
pool.execute(runnable);               // Fire-and-forget (no result)
Future<String> future = pool.submit(callable);  // Returns a Future with result

// Getting the result
String result = future.get();         // Blocks until task completes
String result = future.get(5, TimeUnit.SECONDS);  // Blocks with timeout

// Shutdown
pool.shutdown();                      // Graceful — finishes running tasks, rejects new
pool.shutdownNow();                   // Forceful — interrupts running tasks
pool.awaitTermination(10, TimeUnit.SECONDS);  // Block until all tasks finish
```

### 1.3 ThreadPoolExecutor Deep Dive

`ThreadPoolExecutor` is the actual implementation behind `Executors` factory methods.

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    corePoolSize,     // Minimum threads always alive (even if idle)
    maximumPoolSize,  // Maximum threads when queue is full
    keepAliveTime,    // Idle time before non-core threads are terminated
    TimeUnit.SECONDS,
    workQueue,        // BlockingQueue for holding waiting tasks
    threadFactory,    // (Optional) Custom thread creation
    rejectionHandler  // (Optional) What to do when queue AND pool are full
);
```

**How the pool decides what to do with a new task**:

```
New task submitted
        │
        ▼
  Running threads < corePoolSize?
        │
      Yes ──► Create new core thread to run the task
        │
       No
        │
        ▼
  Is the work queue full?
        │
       No ──► Add task to queue (existing threads will pick it up)
        │
      Yes
        │
        ▼
  Running threads < maximumPoolSize?
        │
      Yes ──► Create new non-core thread to run the task
        │
       No
        │
        ▼
  REJECT the task! (RejectedExecutionHandler called)
```

**Rejection Handlers**:
| Handler | Behavior |
|---------|----------|
| `AbortPolicy` (default) | Throws `RejectedExecutionException` |
| `CallerRunsPolicy` | The submitting thread runs the task itself (backpressure) |
| `DiscardPolicy` | Silently drops the task |
| `DiscardOldestPolicy` | Drops the oldest task in the queue, retries the new one |

> [!TIP]
> **From Your Project**: Spring Boot's embedded Tomcat uses a thread pool (default 200 threads) to handle HTTP requests. In your Healthcare project, when 300 simultaneous patient queries hit the server, 200 are processed by threads, and the rest wait in the request queue. Understanding thread pool parameters (`server.tomcat.threads.max`, `server.tomcat.accept-count`) is critical for production tuning.

### 1.4 Types of Thread Pools (Executors Factory)

| Method | Core | Max | Queue | Use Case |
|--------|------|-----|-------|----------|
| `newFixedThreadPool(n)` | n | n | `LinkedBlockingQueue` (unbounded) | Known number of CPU-intensive tasks |
| `newCachedThreadPool()` | 0 | Integer.MAX_VALUE | `SynchronousQueue` | Many short-lived tasks (I/O bound) |
| `newSingleThreadExecutor()` | 1 | 1 | `LinkedBlockingQueue` (unbounded) | Sequential task execution (ordering) |
| `newScheduledThreadPool(n)` | n | Integer.MAX_VALUE | `DelayedWorkQueue` | Periodic/delayed tasks (timers) |
| `newWorkStealingPool()` (Java 8) | CPUs | CPUs | Per-thread deques | Parallel computation (ForkJoin) |

> [!CAUTION]
> **Avoid `Executors.newFixedThreadPool()` and `newCachedThreadPool()` in production!** 
> - `FixedThreadPool` uses an **unbounded** queue → OOM if tasks pile up faster than threads process
> - `CachedThreadPool` creates **unlimited** threads → OOM if too many tasks arrive simultaneously
> 
> **Best practice**: Create `ThreadPoolExecutor` directly with bounded queue and explicit limits.

### 1.5 Submitting Tasks — execute() vs submit()

| Method | Return | Exception Handling |
|--------|--------|-------------------|
| `execute(Runnable)` | `void` | Exception thrown in task is uncaught (handled by UncaughtExceptionHandler) |
| `submit(Runnable)` | `Future<?>` | Exception stored in Future — thrown when you call `future.get()` |
| `submit(Callable<T>)` | `Future<T>` | Same — exception wrapped in `ExecutionException` |

```java
// execute — fire and forget
pool.execute(() -> {
    throw new RuntimeException("Boom!");   // Exception goes to UncaughtExceptionHandler
});

// submit — exception captured in Future
Future<?> future = pool.submit(() -> {
    throw new RuntimeException("Boom!");   // Exception stored silently
});
future.get();   // 💥 Throws ExecutionException wrapping RuntimeException
```

### 1.6 Shutting Down a Pool

```java
pool.shutdown();           // Stop accepting new tasks, finish existing ones
pool.shutdownNow();        // Interrupt running tasks, drain queue, return unfinished tasks

// Best practice — graceful shutdown with timeout:
pool.shutdown();
try {
    if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
        pool.shutdownNow();    // Force if not done in 30 seconds
        if (!pool.awaitTermination(10, TimeUnit.SECONDS)) {
            System.err.println("Pool did not terminate");
        }
    }
} catch (InterruptedException e) {
    pool.shutdownNow();
    Thread.currentThread().interrupt();
}
```

---

## 2. Callable, Future & CompletableFuture

### 2.1 Callable vs Runnable

| Feature | Runnable | Callable<V> |
|---------|----------|-------------|
| Method | `void run()` | `V call() throws Exception` |
| Return value | ❌ None | ✅ Returns a value |
| Exceptions | Can't throw checked exceptions | ✅ Can throw checked exceptions |
| Used with | `Thread`, `ExecutorService` | `ExecutorService` only |

```java
// Runnable — no return, no checked exception
Runnable task = () -> System.out.println("Running");

// Callable — returns result, can throw
Callable<Patient> task = () -> {
    return patientRepository.findById("P001");   // Returns Patient
};
```

### 2.2 Future Interface

`Future<V>` represents the result of an asynchronous computation.

```java
ExecutorService pool = Executors.newFixedThreadPool(2);

Future<Patient> future = pool.submit(() -> patientRepository.findById("P001"));

// Check status
future.isDone();      // true if task completed
future.isCancelled(); // true if task was cancelled

// Get result (BLOCKING)
Patient p = future.get();                          // Blocks indefinitely
Patient p = future.get(5, TimeUnit.SECONDS);       // Blocks with timeout → TimeoutException

// Cancel
future.cancel(true);     // Attempt to cancel (may interrupt running task)
```

**Limitations of Future**:
- `get()` is **blocking** — defeats the purpose of async
- No way to **chain** futures (do X after Y completes)
- No way to **combine** futures (merge results of X and Y)
- No built-in **exception handling** callback

→ These limitations are why `CompletableFuture` was created in Java 8.

### 2.3 CompletableFuture Deep Dive (CRITICAL)

> [!CAUTION]
> **CompletableFuture is asked in almost every Java 8+ interview.** You must know how to create async pipelines, chain stages, combine futures, and handle exceptions.

`CompletableFuture` implements both `Future` and `CompletionStage`. It provides a **non-blocking**, **callback-based** API for asynchronous programming.

**Creating CompletableFutures**:
```java
// Run async task with no return value
CompletableFuture<Void> cf1 = CompletableFuture.runAsync(() -> {
    System.out.println("Running in: " + Thread.currentThread().getName());
});
// Uses ForkJoinPool.commonPool() by default

// Run async task with return value
CompletableFuture<Patient> cf2 = CompletableFuture.supplyAsync(() -> {
    return patientRepository.findById("P001");
});

// With custom executor (recommended for I/O tasks)
ExecutorService ioPool = Executors.newFixedThreadPool(10);
CompletableFuture<Patient> cf3 = CompletableFuture.supplyAsync(
    () -> patientRepository.findById("P001"),
    ioPool    // Use dedicated I/O pool, not the shared common pool
);
```

### 2.4 Chaining — thenApply, thenCompose, thenCombine

**`thenApply`** — transform the result (like `map` in Stream):
```java
CompletableFuture<String> nameFuture = CompletableFuture
    .supplyAsync(() -> patientRepository.findById("P001"))
    .thenApply(patient -> patient.getName())         // Transform Patient → String
    .thenApply(name -> name.toUpperCase());           // Transform String → String

String name = nameFuture.get();   // "ANGOOJ"
```

**`thenCompose`** — chain dependent async operations (like `flatMap` in Stream):
```java
// Each step returns a CompletableFuture — use thenCompose to flatten
CompletableFuture<List<Diagnosis>> diagnoses = CompletableFuture
    .supplyAsync(() -> patientRepository.findById("P001"))
    .thenCompose(patient -> 
        CompletableFuture.supplyAsync(() -> diagnosisService.findByPatient(patient))
    );
// thenApply would give CompletableFuture<CompletableFuture<List>> — nested!
// thenCompose flattens to CompletableFuture<List>
```

**`thenCombine`** — combine results of two independent futures:
```java
CompletableFuture<Patient> patientFuture = CompletableFuture
    .supplyAsync(() -> patientRepository.findById("P001"));

CompletableFuture<List<Medication>> medsFuture = CompletableFuture
    .supplyAsync(() -> medicationService.findByPatientId("P001"));

// Run BOTH in parallel, then combine when BOTH complete:
CompletableFuture<PatientChart> chartFuture = patientFuture
    .thenCombine(medsFuture, (patient, meds) -> new PatientChart(patient, meds));
```

**thenApply vs thenCompose vs thenCombine**:

| Method | Input | Output | Use When |
|--------|-------|--------|----------|
| `thenApply(fn)` | `T → U` | `CompletableFuture<U>` | Transform result synchronously |
| `thenCompose(fn)` | `T → CompletableFuture<U>` | `CompletableFuture<U>` | Chain async operations (avoids nesting) |
| `thenCombine(other, fn)` | Two futures → `(T, U) → V` | `CompletableFuture<V>` | Combine two independent futures |

**Async variants**: Each method has an `Async` version (`thenApplyAsync`, `thenComposeAsync`, `thenCombineAsync`) that runs the callback in a different thread instead of the completing thread.

### 2.5 Combining Multiple Futures — allOf, anyOf

```java
CompletableFuture<Patient> f1 = CompletableFuture.supplyAsync(() -> loadDemographics());
CompletableFuture<List<Diagnosis>> f2 = CompletableFuture.supplyAsync(() -> loadDiagnoses());
CompletableFuture<List<Medication>> f3 = CompletableFuture.supplyAsync(() -> loadMedications());

// Wait for ALL to complete:
CompletableFuture<Void> allDone = CompletableFuture.allOf(f1, f2, f3);
allDone.join();    // Block until all 3 complete (join = get without checked exception)

// Now safely access each result:
Patient patient = f1.join();
List<Diagnosis> diagnoses = f2.join();
List<Medication> meds = f3.join();

// anyOf — returns when FIRST one completes:
CompletableFuture<Object> fastest = CompletableFuture.anyOf(f1, f2, f3);
Object firstResult = fastest.join();    // Whichever finished first
```

### 2.6 Exception Handling — exceptionally, handle

```java
// exceptionally — recover from exception
CompletableFuture<Patient> safeFuture = CompletableFuture
    .supplyAsync(() -> {
        if (patientNotFound) throw new RuntimeException("Not found");
        return patient;
    })
    .exceptionally(ex -> {
        System.err.println("Error: " + ex.getMessage());
        return Patient.DEFAULT;    // Fallback value
    });

// handle — process both success AND failure (like a finally)
CompletableFuture<String> result = CompletableFuture
    .supplyAsync(() -> riskyOperation())
    .handle((value, exception) -> {
        if (exception != null) {
            return "Error: " + exception.getMessage();
        }
        return "Success: " + value;
    });

// whenComplete — observe result/exception without transforming
CompletableFuture<Patient> logged = CompletableFuture
    .supplyAsync(() -> loadPatient())
    .whenComplete((patient, ex) -> {
        if (ex != null) log.error("Failed", ex);
        else log.info("Loaded: {}", patient.getName());
    });
    // Returns original result/exception — does not transform
```

### 2.7 Real Project Pipeline Example

> [!TIP]
> **From Your Project**: Healthcare patient chart loading pipeline:
> ```java
> public CompletableFuture<PatientChart> loadPatientChart(String patientId) {
>     ExecutorService ioPool = getIoThreadPool();
>     
>     // Step 1: Three parallel async calls
>     CompletableFuture<Patient> patientFuture = CompletableFuture
>         .supplyAsync(() -> patientRepo.findById(patientId), ioPool);
>     
>     CompletableFuture<List<Diagnosis>> diagFuture = CompletableFuture
>         .supplyAsync(() -> diagnosisService.findByPatient(patientId), ioPool);
>     
>     CompletableFuture<List<Medication>> medsFuture = CompletableFuture
>         .supplyAsync(() -> medicationService.findByPatient(patientId), ioPool);
>     
>     // Step 2: Wait for ALL, then combine
>     return CompletableFuture.allOf(patientFuture, diagFuture, medsFuture)
>         .thenApply(v -> new PatientChart(
>             patientFuture.join(),
>             diagFuture.join(),
>             medsFuture.join()
>         ))
>         .exceptionally(ex -> {
>             log.error("Failed to load chart for {}", patientId, ex);
>             throw new ChartLoadException("Chart load failed", ex);
>         });
> }
> // Total time ≈ max(patient, diagnosis, medication) instead of sum!
> ```

---

## 3. Locks (java.util.concurrent.locks)

### 3.1 ReentrantLock vs synchronized

`ReentrantLock` provides the same mutual exclusion as `synchronized` but with more features.

```java
ReentrantLock lock = new ReentrantLock();

lock.lock();           // Acquire (blocks if held by another thread)
try {
    // Critical section
} finally {
    lock.unlock();     // MUST be in finally — otherwise lock is never released on exception!
}
```

| Feature | synchronized | ReentrantLock |
|---------|-------------|---------------|
| **Lock/Unlock** | Automatic (enter/exit block) | Manual (`lock()`/`unlock()` in try-finally) |
| **tryLock()** | ❌ No | ✅ `tryLock()` — non-blocking attempt |
| **Timed lock** | ❌ No | ✅ `tryLock(5, SECONDS)` |
| **Fairness** | ❌ No (JVM decides) | ✅ `new ReentrantLock(true)` — FIFO order |
| **Condition** | One wait set per monitor | Multiple `Condition` objects per lock |
| **Interruptible** | ❌ No | ✅ `lockInterruptibly()` |
| **Performance** | Same (Java 6+ optimized) | Same |
| **Ease of use** | ✅ Simpler (auto-release) | ❌ Must manually unlock in finally |

### 3.2 tryLock() — Non-blocking & Timed

```java
ReentrantLock lock = new ReentrantLock();

// Non-blocking — don't wait at all
if (lock.tryLock()) {
    try {
        // Got the lock — proceed
    } finally {
        lock.unlock();
    }
} else {
    // Lock is held by another thread — do something else
    System.out.println("Lock busy, skipping...");
}

// Timed — wait up to 2 seconds
if (lock.tryLock(2, TimeUnit.SECONDS)) {
    try {
        // Got the lock within 2 seconds
    } finally {
        lock.unlock();
    }
} else {
    // Couldn't acquire within 2 seconds — avoid deadlock!
    System.out.println("Timed out waiting for lock");
}
```

> [!TIP]
> `tryLock()` with timeout is the key to **deadlock prevention** — instead of waiting forever for a lock, the thread gives up after a timeout and can retry or take alternative action.

### 3.3 ReadWriteLock (ReentrantReadWriteLock)

Allows **multiple concurrent readers** OR **one exclusive writer**.

```java
ReadWriteLock rwLock = new ReentrantReadWriteLock();
Lock readLock = rwLock.readLock();
Lock writeLock = rwLock.writeLock();

// Multiple threads can read simultaneously:
readLock.lock();
try {
    return patientCache.get(patientId);    // Shared read — no blocking between readers
} finally {
    readLock.unlock();
}

// Only one thread can write (blocks all readers and other writers):
writeLock.lock();
try {
    patientCache.put(patientId, patient);  // Exclusive write
} finally {
    writeLock.unlock();
}
```

```
ReadWriteLock behavior:
┌───────────────────┬───────────────┬───────────────┐
│                   │ Reader wants  │ Writer wants  │
│                   │ read lock     │ write lock    │
├───────────────────┼───────────────┼───────────────┤
│ No locks held     │ ✅ Granted    │ ✅ Granted    │
│ Read lock held    │ ✅ Granted    │ ❌ Blocked    │
│ Write lock held   │ ❌ Blocked    │ ❌ Blocked    │
└───────────────────┴───────────────┴───────────────┘
```

> [!TIP]
> **From Your Project**: In the Healthcare project, a patient record cache that is read 95% of the time and updated 5% of the time is perfect for `ReadWriteLock`. Multiple request threads can read the cache simultaneously without blocking each other, but an update locks out all readers temporarily.

### 3.4 StampedLock (Java 8)

A more performant alternative to `ReadWriteLock` with an **optimistic read** mode.

```java
StampedLock lock = new StampedLock();

// Optimistic read — doesn't actually acquire a lock!
long stamp = lock.tryOptimisticRead();    // Non-blocking, returns a "stamp"
Patient p = cache.get(patientId);          // Read without locking
if (!lock.validate(stamp)) {              // Check if a write happened during read
    // Write occurred — fall back to pessimistic read
    stamp = lock.readLock();
    try {
        p = cache.get(patientId);
    } finally {
        lock.unlockRead(stamp);
    }
}

// Write lock (exclusive)
long stamp = lock.writeLock();
try {
    cache.put(patientId, patient);
} finally {
    lock.unlockWrite(stamp);
}
```

**StampedLock vs ReadWriteLock**: Optimistic reads avoid actually acquiring a lock — in read-heavy scenarios, this eliminates lock contention entirely. But it's more complex to use correctly.

---

## 4. Synchronizers

### 4.1 CountDownLatch

A synchronization aid that allows one or more threads to **wait until a set of operations in other threads completes**. Initialized with a count — each `countDown()` decrements it; `await()` blocks until count reaches zero.

**One-shot** — cannot be reset after count reaches zero.

```java
CountDownLatch latch = new CountDownLatch(3);    // Wait for 3 tasks

// Three worker threads:
for (int i = 0; i < 3; i++) {
    int taskId = i;
    new Thread(() -> {
        System.out.println("Task " + taskId + " done");
        latch.countDown();    // Decrement count
    }).start();
}

// Main thread waits:
latch.await();    // Blocks until count = 0 (all 3 tasks done)
System.out.println("All tasks completed!");
```

```
CountDownLatch(3):

Time ──────────────────────────────────────────►

Thread 1:  ████ countDown()         count: 3→2
Thread 2:  ██████████ countDown()   count: 2→1
Thread 3:  ████████ countDown()     count: 1→0
                                         │
Main:      ████████████ await() ─────────┘ unblocked!
                                     All tasks done
```

> [!TIP]
> **From Your Project**: In the Healthcare project, startup initialization might require loading reference data from 3 different sources. Use a `CountDownLatch(3)` — the application waits until all 3 data sources are loaded before accepting requests.

### 4.2 CyclicBarrier

A synchronization aid where a set of threads **all wait for each other** to reach a common barrier point. Unlike CountDownLatch, it's **reusable** (cyclic).

```java
CyclicBarrier barrier = new CyclicBarrier(3, () -> {
    System.out.println("All threads reached barrier — merging results!");
});

for (int i = 0; i < 3; i++) {
    int taskId = i;
    new Thread(() -> {
        System.out.println("Thread " + taskId + " computing...");
        // Do computation
        try {
            barrier.await();    // Wait for all 3 threads
        } catch (Exception e) {}
        System.out.println("Thread " + taskId + " continuing after barrier");
    }).start();
}
```

```
CyclicBarrier(3):

Thread 1:  ████ await()──────── wait ──────┐
Thread 2:  ████████ await()──── wait ──┐    │
Thread 3:  ██████████████ await()──┐   │    │
                                   │   │    │
                              BARRIER TRIP! │
                            (all 3 arrived) │
                                   │   │    │
Thread 3:  continues ◄─────────────┘   │    │
Thread 2:  continues ◄─────────────────┘    │
Thread 1:  continues ◄─────────────────────┘
```

### 4.3 CountDownLatch vs CyclicBarrier

| Feature | CountDownLatch | CyclicBarrier |
|---------|---------------|---------------|
| **Purpose** | Wait for N events to happen | Wait for N threads to arrive at same point |
| **Who waits?** | One or more threads call `await()` | ALL participating threads call `await()` |
| **Who counts?** | Any thread can call `countDown()` | Only the waiting threads trigger barrier |
| **Reusable?** | ❌ **One-shot** — can't reset | ✅ **Reusable** — resets after each trip |
| **Barrier action?** | ❌ No callback | ✅ Optional Runnable on barrier trip |
| **Use case** | Main waits for workers | Workers synchronize with each other |

### 4.4 Semaphore

Controls access to a shared resource by allowing a **limited number of concurrent threads**.

```java
// Allow max 3 concurrent database connections
Semaphore semaphore = new Semaphore(3);

// Each thread:
semaphore.acquire();    // Get a permit (blocks if none available)
try {
    // Access shared resource (only 3 threads here at a time)
    queryDatabase();
} finally {
    semaphore.release();    // Return the permit
}
```

```
Semaphore(3) — 3 permits:

Thread 1: acquire() ✅ (permits: 3→2)  │  using resource  │ release() (permits: 2→3)
Thread 2: acquire() ✅ (permits: 2→1)  │  using resource  │ release() (permits: 1→2)
Thread 3: acquire() ✅ (permits: 1→0)  │  using resource  │ release() (permits: 0→1)
Thread 4: acquire() ⏳ BLOCKED (permits: 0)  │ waiting...│ acquire() ✅ (permit freed by T1)
```

**Binary Semaphore (permits = 1)**: Behaves like a mutex lock — but unlike `ReentrantLock`, it can be released by a **different thread** than the one that acquired it.

> [!TIP]
> **From Your Project**: In the Healthcare project, if the external DocuSign API has a rate limit of 10 concurrent requests, use `Semaphore(10)` to throttle outgoing calls. Even if 100 threads try to call DocuSign simultaneously, only 10 proceed — the rest wait.

### 4.5 Phaser

A more flexible replacement for both `CountDownLatch` and `CyclicBarrier`. Supports dynamic registration/deregistration of parties and multiple phases.

```java
Phaser phaser = new Phaser(3);    // 3 parties

// Each thread:
// Phase 0: load data
loadData();
phaser.arriveAndAwaitAdvance();   // Wait for all → advance to Phase 1

// Phase 1: process data
processData();
phaser.arriveAndAwaitAdvance();   // Wait for all → advance to Phase 2

// Phase 2: save results
saveResults();
phaser.arriveAndDeregister();     // Done — leave the phaser
```

---

## 5. BlockingQueue

### 5.1 What is BlockingQueue?

A `Queue` that **blocks** on:
- **`put()`**: Blocks if queue is full (waits for space)
- **`take()`**: Blocks if queue is empty (waits for data)

This is the modern way to implement **Producer-Consumer** — no manual `wait()/notify()` needed!

### 5.2 Implementations

| Implementation | Bounded? | Ordering | Backing |
|----------------|----------|----------|---------|
| `ArrayBlockingQueue` | ✅ Bounded (fixed capacity) | FIFO | Array |
| `LinkedBlockingQueue` | Optionally bounded | FIFO | Linked nodes |
| `PriorityBlockingQueue` | ❌ Unbounded | Priority order | Heap |
| `SynchronousQueue` | Zero capacity — handoff | Direct | None |
| `DelayQueue` | ❌ Unbounded | Delay expiry | Heap |

### 5.3 Producer-Consumer with BlockingQueue

```java
BlockingQueue<Patient> queue = new ArrayBlockingQueue<>(10);  // Capacity 10

// Producer thread — puts patients into queue
Thread producer = new Thread(() -> {
    try {
        for (int i = 0; i < 20; i++) {
            Patient p = new Patient("Patient-" + i);
            queue.put(p);    // Blocks if queue is full (10 items max)
            System.out.println("Produced: " + p.getName());
        }
    } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
});

// Consumer thread — takes patients from queue
Thread consumer = new Thread(() -> {
    try {
        for (int i = 0; i < 20; i++) {
            Patient p = queue.take();    // Blocks if queue is empty
            System.out.println("Consumed: " + p.getName());
            Thread.sleep(100);            // Simulate processing time
        }
    } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
});

producer.start();
consumer.start();
// No synchronized, no wait/notify — BlockingQueue handles everything!
```

> [!IMPORTANT]
> **Compare this with Day 6's Producer-Consumer**: The `wait()/notifyAll()` version required manual synchronization, while loops for spurious wakeups, and was error-prone. `BlockingQueue` does it all internally — cleaner, safer, preferred.

---

## 6. Atomic Classes

### 6.1 CAS (Compare-And-Swap)

Atomic classes use **CAS** — a CPU-level instruction that atomically compares a value and updates it if unchanged.

```
CAS(memory_location, expected_value, new_value):
    if (memory_location == expected_value) {
        memory_location = new_value;
        return true;     // Success
    } else {
        return false;    // Someone else changed it — retry
    }
```

**No locking needed** — CAS is a single atomic CPU instruction. Much faster than `synchronized` for simple operations.

### 6.2 AtomicInteger, AtomicLong, AtomicBoolean

```java
AtomicInteger count = new AtomicInteger(0);

count.incrementAndGet();      // ++count (atomic!)
count.getAndIncrement();      // count++ (atomic!)
count.addAndGet(5);           // count += 5 (atomic!)
count.compareAndSet(5, 10);   // If count == 5, set to 10 (CAS)
count.get();                  // Read current value

// vs the broken volatile approach:
// volatile int count = 0;
// count++;   // NOT atomic! CAS-based AtomicInteger IS.
```

```
Thread 1: count.incrementAndGet()
  CAS(count, 0, 1) → success ✅ → count = 1

Thread 2: count.incrementAndGet()  (simultaneously)
  CAS(count, 0, 1) → FAIL ❌ (count is now 1, not 0)
  RETRY: CAS(count, 1, 2) → success ✅ → count = 2

No lost updates! No locks needed!
```

### 6.3 AtomicReference

For atomic operations on object references:

```java
AtomicReference<Patient> currentPatient = new AtomicReference<>(patient1);

// Atomic swap
currentPatient.compareAndSet(patient1, patient2);

// Atomic update
currentPatient.updateAndGet(p -> p.withStatus("DISCHARGED"));
```

### 6.4 LongAdder & LongAccumulator

For **high-contention counters** — much faster than `AtomicLong` under heavy write load.

```java
// AtomicLong: all threads CAS on a SINGLE variable → contention
AtomicLong counter = new AtomicLong();
counter.incrementAndGet();    // All threads compete on one value

// LongAdder: distributes the count across multiple cells → less contention
LongAdder adder = new LongAdder();
adder.increment();            // Each thread updates its own cell
long total = adder.sum();     // Sum all cells (eventually consistent)
```

> [!NOTE]
> `ConcurrentHashMap.size()` in Java 8 uses the same distributed counting approach as `LongAdder` — this is why it can count without locking the entire map.

---

## 7. ThreadLocal

Provides **thread-local variables** — each thread gets its own independent copy. No synchronization needed.

```java
// Each thread gets its own SimpleDateFormat (which is NOT thread-safe)
ThreadLocal<SimpleDateFormat> dateFormat = ThreadLocal.withInitial(
    () -> new SimpleDateFormat("yyyy-MM-dd")
);

// In any thread:
String formatted = dateFormat.get().format(new Date());
// Each thread uses its own SimpleDateFormat instance — no sharing, no race condition

// IMPORTANT: Clean up in thread pools to prevent memory leaks!
dateFormat.remove();    // Must call when done, especially with thread pools
```

> [!CAUTION]
> **Memory leak risk**: In thread pools, threads are reused. ThreadLocal values persist across task executions. If you don't call `remove()`, stale data leaks between tasks, and the ThreadLocal map holds references preventing GC. Always call `threadLocal.remove()` in a `finally` block.

> [!TIP]
> **From Your Project**: In Spring Boot, the `SecurityContextHolder` uses `ThreadLocal` to store the authenticated user's information. Each request thread has its own security context — no synchronization needed. When using `@Async`, you need to propagate the security context manually because it's bound to the original request thread's ThreadLocal.

---

## 8. ForkJoinPool

A specialized thread pool for **divide-and-conquer** parallel tasks. Uses **work-stealing**: idle threads steal tasks from busy threads' queues.

```java
// RecursiveTask<V> — returns a result
class SumTask extends RecursiveTask<Long> {
    private final int[] array;
    private final int start, end;
    private static final int THRESHOLD = 1000;
    
    SumTask(int[] array, int start, int end) {
        this.array = array; this.start = start; this.end = end;
    }
    
    @Override
    protected Long compute() {
        if (end - start <= THRESHOLD) {
            // Small enough — compute directly
            long sum = 0;
            for (int i = start; i < end; i++) sum += array[i];
            return sum;
        }
        // Split into two subtasks
        int mid = (start + end) / 2;
        SumTask left = new SumTask(array, start, mid);
        SumTask right = new SumTask(array, mid, end);
        left.fork();           // Run left asynchronously
        long rightResult = right.compute();  // Compute right in current thread
        long leftResult = left.join();       // Wait for left's result
        return leftResult + rightResult;
    }
}

// Usage:
ForkJoinPool pool = new ForkJoinPool();    // Default: # of CPU cores
Long sum = pool.invoke(new SumTask(largeArray, 0, largeArray.length));
```

> [!NOTE]
> `ForkJoinPool.commonPool()` is used by default by `CompletableFuture`, parallel streams, and `Arrays.parallelSort()`. Its thread count = `Runtime.getRuntime().availableProcessors() - 1`.

---

## 9. Common Mistakes & Anti-Patterns

### Mistake 1: Not Shutting Down ExecutorService

```java
// ❌ MEMORY LEAK — pool threads keep running, JVM never exits
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(task);
// Program ends but JVM stays alive — non-daemon pool threads are running!

// ✅ ALWAYS shutdown
ExecutorService pool = Executors.newFixedThreadPool(4);
try {
    pool.submit(task);
} finally {
    pool.shutdown();
}
```

### Mistake 2: Forgetting unlock() in finally

```java
// ❌ LOCK LEAK — if exception occurs, lock is never released → deadlock!
lock.lock();
doWork();        // Throws exception
lock.unlock();   // Never reached!

// ✅ ALWAYS unlock in finally
lock.lock();
try {
    doWork();
} finally {
    lock.unlock();    // Guaranteed to run even on exception
}
```

### Mistake 3: Using Unbounded Thread Pools in Production

```java
// ❌ OOM — creates unlimited threads
ExecutorService pool = Executors.newCachedThreadPool();
// If 10,000 tasks arrive, 10,000 threads are created → OutOfMemoryError

// ❌ OOM — unbounded queue
ExecutorService pool = Executors.newFixedThreadPool(10);
// Queue is LinkedBlockingQueue (unbounded) — 1 million tasks pile up → OOM

// ✅ BOUNDED pool with bounded queue
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    10, 20,                                     // core=10, max=20
    60, TimeUnit.SECONDS,                       // idle threads die after 60s
    new ArrayBlockingQueue<>(1000),              // Bounded queue — max 1000 waiting
    new ThreadPoolExecutor.CallerRunsPolicy()    // Backpressure — caller runs if full
);
```

### Mistake 4: Swallowing Exceptions in submit()

```java
// ❌ SILENT FAILURE — exception is swallowed!
pool.submit(() -> {
    throw new RuntimeException("Database error!");
});
// No output, no crash, no log. Exception is stored in Future but never read.

// ✅ CORRECT — either check the Future or use execute()
Future<?> future = pool.submit(task);
try {
    future.get();   // Exception thrown here
} catch (ExecutionException e) {
    log.error("Task failed", e.getCause());
}
```

### Mistake 5: Blocking on CompletableFuture.get() in Async Code

```java
// ❌ DEFEATS async — blocks the calling thread
CompletableFuture<Patient> future = CompletableFuture.supplyAsync(() -> loadPatient());
Patient p = future.get();    // Blocks! Same as synchronous call.

// ✅ CORRECT — use callbacks
CompletableFuture.supplyAsync(() -> loadPatient())
    .thenApply(p -> transform(p))
    .thenAccept(result -> sendResponse(result))
    .exceptionally(ex -> { log.error("Failed", ex); return null; });
```

### Mistake 6: Not Cleaning Up ThreadLocal in Thread Pools

```java
// ❌ MEMORY LEAK — ThreadLocal value sticks to pooled thread across tasks
ThreadLocal<UserContext> context = new ThreadLocal<>();
pool.submit(() -> {
    context.set(new UserContext("Angooj"));
    processRequest();
    // Missing context.remove()! → Next task on this thread sees "Angooj"
});

// ✅ CORRECT — always remove in finally
pool.submit(() -> {
    context.set(new UserContext("Angooj"));
    try {
        processRequest();
    } finally {
        context.remove();    // Clean up!
    }
});
```

### Mistake 7: Using ForkJoinPool.commonPool for I/O Tasks

```java
// ❌ STARVES the common pool — blocking I/O ties up CPU-bound pool threads
CompletableFuture.supplyAsync(() -> {
    return httpClient.callExternalAPI();   // Blocks for 5 seconds
});
// Common pool has ~7 threads (on 8-core CPU). 7 slow I/O calls = pool exhausted!

// ✅ CORRECT — use a dedicated I/O pool
ExecutorService ioPool = Executors.newFixedThreadPool(20);
CompletableFuture.supplyAsync(() -> httpClient.callExternalAPI(), ioPool);
```

### Mistake 8: Reusing CountDownLatch

```java
// ❌ BROKEN — CountDownLatch cannot be reset
CountDownLatch latch = new CountDownLatch(3);
// ... first batch completes, count reaches 0
// latch.await() now returns immediately — latch is spent!
// There's no latch.reset()!

// ✅ CORRECT — use CyclicBarrier for reusable synchronization
CyclicBarrier barrier = new CyclicBarrier(3);
// After all 3 arrive, barrier resets automatically for next round
```

---

## 10. Interview Questions & Answers

### Category A: ExecutorService & Thread Pools (15 Questions)

---

**Q1 🟢: What is a Thread Pool? Why use it?**

**Answer**: A thread pool is a collection of pre-created, reusable worker threads. Tasks are submitted to a queue; idle threads pick tasks from the queue. Benefits: (1) Avoids the overhead of creating/destroying threads per task, (2) Controls resource usage (bounded number of threads), (3) Improves throughput via thread reuse. Created using `ExecutorService`.

---

**Q2 🟡: What is the difference between `execute()` and `submit()`?**

**Answer**: `execute(Runnable)` returns void and exceptions are handled by UncaughtExceptionHandler. `submit(Callable/Runnable)` returns a `Future` — exceptions are captured and rethrown when `future.get()` is called. Use `submit()` when you need the result or want to check for exceptions.

---

**Q3 🟡: What are the different types of thread pools?**

**Answer**: `FixedThreadPool` (fixed n threads, unbounded queue), `CachedThreadPool` (0 core, unlimited max, creates threads on demand), `SingleThreadExecutor` (1 thread, sequential), `ScheduledThreadPool` (for periodic tasks), `WorkStealingPool` (ForkJoin-based, parallel computation).

---

**Q4 🔴: Why should you avoid `Executors.newFixedThreadPool()` in production?**

**Answer**: It uses an **unbounded** `LinkedBlockingQueue`. If tasks arrive faster than threads process them, the queue grows indefinitely → `OutOfMemoryError`. Create `ThreadPoolExecutor` directly with a bounded `ArrayBlockingQueue` and an explicit rejection handler.

---

**Q5 🟡: What are the parameters of `ThreadPoolExecutor`?**

**Answer**: (1) `corePoolSize` — minimum threads kept alive, (2) `maximumPoolSize` — max threads when queue is full, (3) `keepAliveTime` — idle time before non-core threads die, (4) `workQueue` — BlockingQueue for pending tasks, (5) `threadFactory` — custom thread creation, (6) `rejectionHandler` — policy when queue and pool are full.

---

**Q6 🟡: What happens when a new task is submitted to ThreadPoolExecutor?**

**Answer**: (1) If threads < corePoolSize → create new thread. (2) If threads >= corePoolSize → add to queue. (3) If queue is full AND threads < maxPoolSize → create new thread. (4) If queue is full AND threads == maxPoolSize → reject (RejectedExecutionHandler).

---

**Q7 🟡: What is the difference between `shutdown()` and `shutdownNow()`?**

**Answer**: `shutdown()` stops accepting new tasks but finishes all submitted tasks. `shutdownNow()` interrupts running tasks, removes queued tasks, and returns the list of unexecuted tasks. Use `shutdown()` + `awaitTermination()` for graceful shutdown.

---

**Q8 🟡: What rejection policies are available?**

**Answer**: `AbortPolicy` (default — throws RejectedExecutionException), `CallerRunsPolicy` (submitting thread runs the task — backpressure), `DiscardPolicy` (silently drops task), `DiscardOldestPolicy` (drops oldest queued task, retries new one).

---

**Q9 🟡: In your project, how did you use thread pools?**

**Answer**: "In the Healthcare project, Spring Boot's Tomcat uses a thread pool of 200 threads for HTTP requests. For async operations, I configured a `ThreadPoolTaskExecutor` with core=10, max=20, queue=100 for `@Async` methods. For calling the DocuSign API, I used a dedicated `FixedThreadPool(5)` with a `Semaphore(10)` to respect API rate limits."

---

**Q10 🟡: What is `ScheduledExecutorService`?**

**Answer**: An ExecutorService that can schedule tasks to run after a delay or periodically:
```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);
scheduler.schedule(task, 5, TimeUnit.SECONDS);        // One-shot after 5s
scheduler.scheduleAtFixedRate(task, 0, 10, TimeUnit.SECONDS);  // Every 10s
scheduler.scheduleWithFixedDelay(task, 0, 10, TimeUnit.SECONDS); // 10s after each completion
```

---

### Category B: CompletableFuture (15 Questions)

---

**Q11 🟡: What is `CompletableFuture`? How is it different from `Future`?**

**Answer**: `CompletableFuture` (Java 8) extends `Future` with non-blocking callbacks, chaining, combining, and exception handling. `Future.get()` is blocking — defeats async. `CompletableFuture` provides `thenApply`, `thenCompose`, `thenCombine`, `exceptionally` for building reactive async pipelines without blocking.

---

**Q12 🟡: What is the difference between `runAsync()` and `supplyAsync()`?**

**Answer**: `runAsync(Runnable)` runs a task with no return value → `CompletableFuture<Void>`. `supplyAsync(Supplier<T>)` runs a task that returns a value → `CompletableFuture<T>`. Both use `ForkJoinPool.commonPool()` by default but accept a custom Executor.

---

**Q13 🟡: What is the difference between `thenApply()` and `thenCompose()`?**

**Answer**: `thenApply(T → U)` transforms the result synchronously — like `map()`. `thenCompose(T → CompletableFuture<U>)` chains to another async operation — like `flatMap()`. Use `thenCompose` when the transformation itself is async (returns a CompletableFuture), otherwise you get nested futures.

---

**Q14 🟡: How does `thenCombine()` work?**

**Answer**: Combines two **independent** CompletableFutures when both complete:
```java
future1.thenCombine(future2, (result1, result2) -> combine(result1, result2))
```
Both futures run in parallel. The combining function runs only after both are done.

---

**Q15 🟡: What is `allOf()` and `anyOf()`?**

**Answer**: `CompletableFuture.allOf(cf1, cf2, cf3)` returns a `CompletableFuture<Void>` that completes when ALL futures complete. `anyOf(cf1, cf2, cf3)` returns `CompletableFuture<Object>` that completes when the FIRST future completes. Use `allOf` for "wait for all"; `anyOf` for "first response wins".

---

**Q16 🟡: How to handle exceptions in CompletableFuture?**

**Answer**: `exceptionally(ex → fallback)` catches exceptions and returns a fallback. `handle((result, ex) → ...)` processes both success and failure. `whenComplete((result, ex) → ...)` observes without transforming. Chain `exceptionally` after the failing stage.

---

**Q17 🟡: What thread pool does CompletableFuture use by default?**

**Answer**: `ForkJoinPool.commonPool()` — shared across the JVM, with `availableProcessors() - 1` threads. For I/O-bound tasks, pass a custom Executor (e.g., `Executors.newFixedThreadPool(20)`) to avoid starving the common pool.

---

**Q18 🟡: What is the difference between `join()` and `get()` on CompletableFuture?**

**Answer**: Both block until completion. `get()` throws checked `InterruptedException` and `ExecutionException` — must be caught. `join()` throws unchecked `CompletionException` — no try-catch required. `join()` is more convenient for non-interruptible scenarios.

---

**Q19 🔴: What is `thenApply()` vs `thenApplyAsync()`?**

**Answer**: `thenApply(fn)` runs the function in the **same thread** that completed the previous stage (or the calling thread if already complete). `thenApplyAsync(fn)` runs the function in a **different thread** from the pool. Use `Async` variants when the transformation is CPU-intensive and you don't want to block the completing thread.

---

**Q20 🟡: Write code to call 3 APIs in parallel and combine results.**

**Answer**:
```java
CompletableFuture<A> f1 = CompletableFuture.supplyAsync(() -> callAPI1());
CompletableFuture<B> f2 = CompletableFuture.supplyAsync(() -> callAPI2());
CompletableFuture<C> f3 = CompletableFuture.supplyAsync(() -> callAPI3());

CompletableFuture<Result> combined = CompletableFuture.allOf(f1, f2, f3)
    .thenApply(v -> new Result(f1.join(), f2.join(), f3.join()));
```

---

### Category C: Locks & Synchronizers (15 Questions)

---

**Q21 🟡: What is `ReentrantLock`? How is it different from `synchronized`?**

**Answer**: ReentrantLock provides the same mutual exclusion as synchronized but adds: (1) `tryLock()` for non-blocking attempts, (2) timed `tryLock(timeout)`, (3) `lockInterruptibly()`, (4) fairness option (FIFO), (5) multiple Condition objects. Downside: must manually unlock in finally. Use ReentrantLock when you need these features; otherwise `synchronized` is simpler.

---

**Q22 🟡: What is `tryLock()`? Why is it useful?**

**Answer**: `tryLock()` attempts to acquire the lock without blocking — returns `true` if acquired, `false` if not. `tryLock(timeout, unit)` waits up to a specified time. Useful for: (1) deadlock prevention — give up after timeout, (2) fallback logic — do something else if lock is busy, (3) non-blocking algorithms.

---

**Q23 🟡: What is `ReadWriteLock`?**

**Answer**: An interface that provides two locks: a read lock (shared — multiple threads can hold simultaneously) and a write lock (exclusive — only one thread). Use when reads vastly outnumber writes — readers don't block each other. `ReentrantReadWriteLock` is the standard implementation.

---

**Q24 🔴: What is `StampedLock`?**

**Answer**: A Java 8 lock with three modes: (1) Write lock (exclusive), (2) Read lock (shared), (3) **Optimistic read** (non-blocking, doesn't acquire a lock, validates with `validate(stamp)`). Optimistic reads are much faster than read locks under read-heavy workloads because they avoid lock acquisition entirely. More complex to use than ReadWriteLock.

---

**Q25 🟡: What is `CountDownLatch`?**

**Answer**: A synchronizer initialized with a count. Threads call `countDown()` to decrement. Threads call `await()` to block until count reaches zero. One-shot — cannot be reused. Use case: main thread waits for N worker threads to complete.

---

**Q26 🟡: What is `CyclicBarrier`?**

**Answer**: A synchronizer where N threads all call `await()` and block until all N arrive. Then all proceed simultaneously. Reusable — after all threads pass, the barrier resets for the next phase. Optional barrier action (Runnable) runs when all threads arrive.

---

**Q27 🟡: What is the difference between CountDownLatch and CyclicBarrier?**

**Answer**: CountDownLatch: one-shot, any thread can countDown(), waiting threads don't count down. CyclicBarrier: reusable, all participating threads must await(), no separate countDown(). Use CountDownLatch when main waits for workers; CyclicBarrier when workers synchronize with each other.

---

**Q28 🟡: What is `Semaphore`?**

**Answer**: Controls access by maintaining a set of permits. `acquire()` takes a permit (blocks if none available). `release()` returns a permit. Use to limit concurrent access to a resource — e.g., max 10 database connections, max 5 API calls. Unlike locks, a different thread can release the permit than the one that acquired it.

---

**Q29 🔴: What is `Phaser`?**

**Answer**: A flexible synchronizer supporting dynamic parties and multiple phases. Combines features of CountDownLatch and CyclicBarrier. Parties can register/deregister dynamically. Supports `arriveAndAwaitAdvance()` (like barrier), `arrive()` (don't wait), and `arriveAndDeregister()` (leave). Useful for multi-phase fork-join algorithms.

---

**Q30 🟡: What is `BlockingQueue`? Name its implementations.**

**Answer**: A queue with blocking `put()` (blocks when full) and `take()` (blocks when empty). Perfect for Producer-Consumer without manual wait/notify. Implementations: `ArrayBlockingQueue` (bounded array), `LinkedBlockingQueue` (optionally bounded linked), `PriorityBlockingQueue` (unbounded priority), `SynchronousQueue` (zero-capacity handoff), `DelayQueue` (delay-based).

---

### Category D: Atomic Classes & Others (15 Questions)

---

**Q31 🟡: What are Atomic classes?**

**Answer**: Classes in `java.util.concurrent.atomic` that provide lock-free, thread-safe operations on single variables using CAS (Compare-And-Swap). `AtomicInteger`, `AtomicLong`, `AtomicBoolean`, `AtomicReference`. Example: `atomicInt.incrementAndGet()` is atomic and thread-safe without `synchronized`.

---

**Q32 🟡: What is CAS (Compare-And-Swap)?**

**Answer**: A CPU-level atomic instruction: "if current value equals expected value, set it to new value." Used by Atomic classes. Lock-free — no thread blocks. If CAS fails (another thread changed the value), it retries in a spin loop. Much faster than locking for simple operations.

---

**Q33 🟡: What is the difference between `AtomicInteger` and `volatile int`?**

**Answer**: `volatile int` ensures visibility but NOT atomicity — `count++` is still not thread-safe. `AtomicInteger` ensures both visibility AND atomicity — `incrementAndGet()` is a single atomic operation (using CAS). Use `AtomicInteger` for counters; `volatile` for simple flags.

---

**Q34 🔴: What is `LongAdder`? How is it better than `AtomicLong`?**

**Answer**: `LongAdder` distributes the count across multiple cells (similar to `LongAdder`). Under high contention, threads update different cells (less CAS failures). `sum()` aggregates all cells. `AtomicLong` has all threads CAS on a single value — high contention. `LongAdder` has ~2-4x higher throughput under heavy contention. Used by `ConcurrentHashMap` for size counting.

---

**Q35 🟡: What is `ThreadLocal`?**

**Answer**: Provides thread-local variables — each thread gets its own independent copy. No synchronization needed. Use for per-thread context (user session, SimpleDateFormat, transaction context). **Must call `remove()` in thread pools** to prevent memory leaks and stale data.

---

**Q36 🟡: What is `ForkJoinPool`?**

**Answer**: A thread pool designed for divide-and-conquer parallelism. Tasks are split into subtasks recursively (`fork()`), computed, and merged (`join()`). Uses **work-stealing** — idle threads steal tasks from busy threads' deques. Used by parallel streams, CompletableFuture, and `Arrays.parallelSort()`.

---

**Q37 🟡: What is work-stealing?**

**Answer**: In ForkJoinPool, each thread has its own double-ended queue (deque) of tasks. When a thread finishes its tasks, it **steals** tasks from the tail of another thread's deque. This ensures all threads stay busy even when task sizes are uneven — better CPU utilization.

---

**Q38 🔴: What is a `SynchronousQueue`?**

**Answer**: A `BlockingQueue` with **zero capacity** — it doesn't actually hold any elements. Every `put()` blocks until a `take()` is ready, and vice versa. It's a direct handoff between producer and consumer. Used by `CachedThreadPool` — when a task is submitted, it goes directly to a thread (or a new one is created).

---

**Q39 🟡: What is a `Condition` in ReentrantLock?**

**Answer**: A replacement for `wait()/notify()` when using `ReentrantLock`. Multiple `Condition` objects per lock allow targeted waking:
```java
Condition notFull = lock.newCondition();
Condition notEmpty = lock.newCondition();
notFull.await();      // Like wait()
notEmpty.signal();    // Like notify()
```
More precise than Object's single wait set.

---

**Q40 🟡: What is the difference between `sleep()` and `await()` on Condition?**

**Answer**: `sleep()` pauses the thread for a duration — does NOT release any lock. `condition.await()` releases the associated ReentrantLock AND pauses the thread until signaled — similar to `Object.wait()` but with `ReentrantLock` instead of `synchronized`.

---

**Q41 🟡: What is `Exchanger`?**

**Answer**: A synchronizer where two threads exchange data at a rendezvous point. `exchange(data)` blocks until the other thread also calls `exchange()`, then they swap their data objects. Use case: producer fills a buffer, swaps it with consumer's empty buffer.

---

**Q42 🟡: What is the difference between `lock()` and `lockInterruptibly()`?**

**Answer**: `lock()` acquires the lock, blocking indefinitely — cannot be interrupted while waiting. `lockInterruptibly()` acquires the lock but throws `InterruptedException` if the thread is interrupted while waiting. Use `lockInterruptibly()` for tasks that need to respond to interruption (graceful shutdown).

---

**Q43 🟡: How to implement a simple rate limiter?**

**Answer**: Use `Semaphore`:
```java
Semaphore rateLimiter = new Semaphore(10);  // 10 permits
rateLimiter.acquire();   // Blocks if 10 requests already in progress
try { callExternalAPI(); }
finally { rateLimiter.release(); }
```
For time-based rate limiting, use `ScheduledExecutorService` to refill permits.

---

**Q44 🟡: How to create a thread-safe singleton using concurrency utilities?**

**Answer**: Best approaches:
```java
// 1. Enum singleton (simplest, thread-safe by JLS)
public enum Singleton { INSTANCE; }

// 2. Static holder (lazy, thread-safe by classloader)
public class Singleton {
    private static class Holder {
        static final Singleton INSTANCE = new Singleton();
    }
    public static Singleton getInstance() { return Holder.INSTANCE; }
}
```

---

**Q45 🔴: What happens if you use `CompletableFuture.supplyAsync()` without a custom executor and the common pool is exhausted?**

**Answer**: Tasks queue up and wait for a common pool thread to become available. Since the common pool has `availableProcessors() - 1` threads (e.g., 7 on 8-core), if all 7 threads are blocked on I/O, ALL CompletableFutures, parallel streams, and other ForkJoinPool.commonPool() users in the entire JVM are starved. This is why I/O-bound tasks should always use a custom executor.

---

### Category E: Scenario Questions (15 Questions)

---

**Q46 🟡: Which concurrency utility would you use for each scenario?**

**Answer**:
| Scenario | Utility |
|----------|---------|
| Simple counter | `AtomicInteger` |
| Async pipeline | `CompletableFuture` |
| HTTP request handling | `ThreadPoolExecutor` (bounded) |
| Rate limiting external API | `Semaphore` |
| Wait for 5 services to start | `CountDownLatch(5)` |
| Multi-phase parallel computation | `CyclicBarrier` or `Phaser` |
| Per-thread user context | `ThreadLocal` |
| Read-heavy cache | `ReadWriteLock` or `StampedLock` |
| Producer-Consumer | `BlockingQueue` |
| High-contention counter | `LongAdder` |

---

**Q47 🟡: How to handle timeout when calling an external API asynchronously?**

**Answer**:
```java
CompletableFuture<Response> future = CompletableFuture.supplyAsync(() -> callAPI());

// Java 9+:
future.orTimeout(5, TimeUnit.SECONDS);              // Throws TimeoutException
future.completeOnTimeout(defaultResponse, 5, TimeUnit.SECONDS);  // Returns default

// Java 8:
future.get(5, TimeUnit.SECONDS);    // Blocking with timeout
```

---

**Q48 🟡: Predict — what's the issue?**
```java
ExecutorService pool = Executors.newFixedThreadPool(2);
Future<?> f1 = pool.submit(() -> { Thread.sleep(Long.MAX_VALUE); return 1; });
Future<?> f2 = pool.submit(() -> { Thread.sleep(Long.MAX_VALUE); return 2; });
Future<?> f3 = pool.submit(() -> { return 3; });
System.out.println(f3.get());
```

**Answer**: **Deadlock (starvation).** The pool has 2 threads. `f1` and `f2` each take one thread and sleep forever. `f3` is in the queue — but no thread will ever pick it up. `f3.get()` blocks forever.

---

**Q49 🟡: Can you cancel a CompletableFuture?**

**Answer**: `cancel(boolean)` marks it as cancelled but does NOT interrupt the running task (unlike Future). The task continues to execute — but any dependent stages receive a `CancellationException`. CompletableFuture cancellation is cooperative, not forceful.

---

**Q50 🟡: What is the producer-consumer pattern using BlockingQueue?**

**Answer**: Producer calls `queue.put(item)` (blocks if full). Consumer calls `queue.take()` (blocks if empty). No `synchronized`, no `wait()/notify()` — `BlockingQueue` handles all coordination internally. Modern and preferred approach.

---

**Q51 🟡: What is a fair lock?**

**Answer**: A lock that grants access in FIFO order — the thread that has been waiting the longest gets the lock first. Created with `new ReentrantLock(true)`. Default (unfair) locks allow barging — a newly arriving thread can acquire the lock before older waiting threads. Fair locks prevent starvation but have lower throughput.

---

**Q52 🔴: What is the ABA problem in CAS?**

**Answer**: CAS checks "is the value still A?" and if so, sets it to B. But the value might have changed from A→B→A between checks. CAS sees A and succeeds — missing the intermediate change. In most cases this is harmless, but in pointer-based algorithms it can cause corruption. Fix: use `AtomicStampedReference` which tracks a version stamp alongside the value.

---

**Q53 🟡: What is `invokeAll()` and `invokeAny()` in ExecutorService?**

**Answer**: `invokeAll(tasks)` submits all tasks, blocks until ALL complete, returns a list of Futures. `invokeAny(tasks)` submits all tasks, blocks until the FIRST one completes successfully, returns its result, cancels the rest. Use `invokeAny` for "first result wins" (e.g., querying multiple replicas).

---

**Q54 🟡: How does Spring Boot use thread pools?**

**Answer**: (1) Tomcat thread pool for HTTP requests (default 200). (2) `@Async` uses a `TaskExecutor` bean (must configure or get SimpleAsyncTaskExecutor which creates unlimited threads). (3) `@Scheduled` uses `TaskScheduler`. In the Healthcare project, I configured `ThreadPoolTaskExecutor` with core=10, max=20 for async operations like DocuSign integration.

---

**Q55 🟡: What is `RecursiveTask` vs `RecursiveAction`?**

**Answer**: Both are `ForkJoinTask` subclasses. `RecursiveTask<V>` returns a result (override `compute()` returning V). `RecursiveAction` has no return (override `compute()` returning void). Use `RecursiveTask` for computing values (sum, max), `RecursiveAction` for side effects (sorting in-place).

---

**Q56 🟡: What happens to exceptions in `allOf()`?**

**Answer**: `allOf()` completes when all futures complete — successfully or exceptionally. If any future fails, `allOf().join()` throws `CompletionException` wrapping the first exception. To get all exceptions, check each future individually after `allOf` completes.

---

**Q57 🔴: Why does `ConcurrentHashMap` not use `ReentrantLock` in Java 8?**

**Answer**: Java 8 ConcurrentHashMap uses `synchronized` on the first node of each bucket instead of ReentrantLock. Reasons: (1) `synchronized` was heavily optimized in Java 6+ (biased locking, adaptive spinning) — now as fast as ReentrantLock for uncontended cases. (2) Each ReentrantLock object costs ~32 bytes — with millions of buckets, that's significant memory overhead. (3) `synchronized` is simpler — no explicit unlock needed.

---

**Q58 🟡: What is `CompletableFuture.completedFuture()`?**

**Answer**: Creates an already-completed CompletableFuture with a given value:
```java
CompletableFuture<String> cf = CompletableFuture.completedFuture("cached");
```
Useful in methods that return CompletableFuture but already have the result (e.g., cache hit). Avoids unnecessary async execution.

---

**Q59 🟡: How to create a bounded thread pool with proper configuration?**

**Answer**:
```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    10,                                    // corePoolSize
    20,                                    // maximumPoolSize
    60L, TimeUnit.SECONDS,                 // keepAliveTime for non-core threads
    new ArrayBlockingQueue<>(500),          // Bounded work queue
    new CustomThreadFactory("worker-"),     // Named threads for debugging
    new ThreadPoolExecutor.CallerRunsPolicy()  // Backpressure on overload
);
pool.allowCoreThreadTimeOut(true);          // Even core threads die if idle
```

---

**Q60 🔴: What is virtual thread (Project Loom)? How does it differ from platform threads?**

**Answer**: Virtual threads (Java 21, preview in 19) are lightweight threads managed by the JVM, not the OS. You can create millions of virtual threads (each uses ~1KB) vs thousands of platform threads (each uses ~1MB stack). They simplify async programming — write blocking code that actually doesn't block the OS thread. The JVM automatically suspends/resumes virtual threads on I/O operations. Created with `Thread.ofVirtual().start(task)` or `Executors.newVirtualThreadPerTaskExecutor()`.

---

> [!TIP]
> **Day 7 Completion Checklist** ✅
> - [ ] Understand thread pool parameters (core, max, queue, keepAlive, rejection handler)
> - [ ] Know task submission flow: core → queue → max → reject
> - [ ] Know why unbounded pools/queues are dangerous in production
> - [ ] Know Callable vs Runnable (return value, checked exceptions)
> - [ ] **CompletableFuture**: supplyAsync, thenApply (map), thenCompose (flatMap), thenCombine
> - [ ] Can build async pipelines with allOf + exception handling
> - [ ] Know ReentrantLock vs synchronized (tryLock, fairness, Conditions)
> - [ ] Know ReadWriteLock (multiple readers OR one writer)
> - [ ] **CountDownLatch** (one-shot, N events) vs **CyclicBarrier** (reusable, N threads meet)
> - [ ] Know Semaphore (permits for rate limiting/resource pooling)
> - [ ] Know BlockingQueue for modern Producer-Consumer
> - [ ] Know AtomicInteger uses CAS (not locks)
> - [ ] Know LongAdder for high-contention counters
> - [ ] Know ThreadLocal + memory leak risk in thread pools
> - [ ] Know ForkJoinPool + work-stealing for parallel computation

---

**Tomorrow (Day 8)**: Java 8 Features Part 1 — Lambda Expressions, Functional Interfaces (Predicate, Function, Consumer, Supplier), @FunctionalInterface, Method References (4 types), Stream API deep dive (intermediate + terminal operations, collectors, groupingBy, partitioningBy) 🚀
