# 📘 Day 7 — Java Concurrency API (java.util.concurrent)

**Duration**: ~5 hours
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
   - 1.7 Sizing a Pool and Choosing a Rejection Policy
   - 1.8 ScheduledExecutorService — Recurring and Delayed Tasks
   - 1.9 Shutting Down Cleanly — The Full Protocol
2. [Callable, Future & CompletableFuture](#2-callable-future--completablefuture)
   - 2.1 Callable vs Runnable
   - 2.2 Future Interface
   - 2.3 CompletableFuture Deep Dive (CRITICAL)
   - 2.4 Chaining — thenApply, thenCompose, thenCombine
   - 2.5 Combining Multiple Futures — allOf, anyOf
   - 2.6 Exception Handling — exceptionally, handle
   - 2.7 Real Project Pipeline Example
   - 2.8 CompletableFuture — Which Thread Runs What
   - 2.9 Timeouts, Retries and Real Pipelines
   - 2.10 Asynchronous Processing in Spring Boot
3. [Locks (java.util.concurrent.locks)](#3-locks-javautilconcurrentlocks)
   - 3.1 ReentrantLock vs synchronized
   - 3.2 tryLock() — Non-blocking & Timed
   - 3.3 ReadWriteLock (ReentrantReadWriteLock)
   - 3.4 StampedLock (Java 8)
   - 3.5 AQS — The Engine Behind Every Lock and Synchronizer
   - 3.6 Distributed Locking — When One JVM Is Not the Whole System
4. [Synchronizers](#4-synchronizers)
   - 4.1 CountDownLatch
   - 4.2 CyclicBarrier
   - 4.3 CountDownLatch vs CyclicBarrier
   - 4.4 Semaphore
   - 4.5 Phaser
   - 4.6 Exchanger and Choosing the Right Synchronizer
5. [BlockingQueue](#5-blockingqueue)
   - 5.1 What is BlockingQueue?
   - 5.2 Implementations
   - 5.3 Producer-Consumer with BlockingQueue
   - 5.4 Batch Draining and Sizing a BlockingQueue
   - 5.5 SynchronousQueue, TransferQueue and Direct Handoff
6. [Atomic Classes](#6-atomic-classes)
   - 6.1 CAS (Compare-And-Swap)
   - 6.2 AtomicInteger, AtomicLong, AtomicBoolean
   - 6.3 AtomicReference
   - 6.4 LongAdder & LongAccumulator
   - 6.5 The ABA Problem and Atomic Field Updaters
   - 6.6 Virtual Threads — Where This Is All Heading (Java 21)
   - 6.7 invokeAll and invokeAny — Bulk Task Submission
7. [ThreadLocal](#7-threadlocal)
   - 7.2 ThreadLocal Internals, InheritableThreadLocal & MDC
8. [ForkJoinPool](#8-forkjoinpool)
   - 8.2 Work Stealing, ForkJoinPool and Parallel Streams
   - 8.3 Choosing a Concurrency Model — The Decision Guide
9. [Common Mistakes & Anti-Patterns (10)](#9-common-mistakes--anti-patterns)
   - 9.5 Concurrency Scenario Workshop
10. [Interview Questions & Answers (65+)](#10-interview-questions--answers)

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

### 1.7 Sizing a Pool and Choosing a Rejection Policy

#### The Task Submission Flow

`ThreadPoolExecutor` follows a fixed decision sequence for every submitted task. Knowing it explains behaviour that otherwise looks arbitrary.

```
submit(task)
    │
    ▼
Is poolSize < corePoolSize?
    ├─ YES → create a NEW thread and run the task        ⭐ even if threads are idle!
    └─ NO  ↓
Can the task be queued?
    ├─ YES → add to the work queue, wait for a free thread
    └─ NO (queue full) ↓
Is poolSize < maximumPoolSize?
    ├─ YES → create a new thread (above core, subject to keepAliveTime)
    └─ NO  ↓
REJECT — invoke the RejectedExecutionHandler
```

> [!IMPORTANT]
> **The counter-intuitive step is the second one: the queue fills *before* the pool grows past core size.** With `core=2, max=10` and an unbounded queue, the pool **never exceeds 2 threads** — the queue never fills, so the "grow beyond core" branch is unreachable. This is the single most misunderstood aspect of `ThreadPoolExecutor`, and it is why `Executors.newFixedThreadPool(n)` (core = max = n, unbounded queue) behaves the way it does.

#### The Four Rejection Policies

```java
new ThreadPoolExecutor(2, 4, 60L, TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(10),
        new ThreadPoolExecutor.CallerRunsPolicy());     // ⭐ the useful default
```

| Policy | Behaviour | When to use |
|--------|-----------|-------------|
| `AbortPolicy` (default) | Throws `RejectedExecutionException` | You want to fail loudly and the caller can handle it |
| **`CallerRunsPolicy`** | The **submitting thread** runs the task itself | ⭐ Natural backpressure — the producer is slowed down |
| `DiscardPolicy` | Silently drops the task | Only when losing work is genuinely acceptable |
| `DiscardOldestPolicy` | Drops the oldest queued task, retries | Real-time feeds where fresh data supersedes stale |

> [!TIP]
> **`CallerRunsPolicy` is the one to name in an interview.** When the pool and queue are both full, the submitting thread executes the task synchronously — which means it cannot submit anything else while doing so. That is elegant, self-regulating backpressure: the producer automatically throttles itself to the consumer's rate, with no coordination code. `DiscardPolicy` silently losing work is almost never what you want in a business system.

```java
// A custom policy — log and apply your own strategy
RejectedExecutionHandler handler = (task, executor) -> {
    log.warn("Pool saturated (queue={}, active={}), retrying with timeout",
             executor.getQueue().size(), executor.getActiveCount());
    try {
        if (!executor.getQueue().offer(task, 5, TimeUnit.SECONDS))
            throw new RejectedExecutionException("Queue full after 5s");
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new RejectedExecutionException(e);
    }
};
```

#### Why the `Executors` Factory Methods Are Dangerous

```java
// ❌ Unbounded QUEUE — a slow consumer means the queue grows until OutOfMemoryError
Executors.newFixedThreadPool(10);        // LinkedBlockingQueue with Integer.MAX_VALUE capacity
Executors.newSingleThreadExecutor();     // same problem, one thread

// ❌ Unbounded THREADS — a burst of load creates a thread per task
Executors.newCachedThreadPool();         // SynchronousQueue: max = Integer.MAX_VALUE
                                          // → OutOfMemoryError: unable to create new native thread

// ✅ Build it explicitly — bounded on BOTH axes
ExecutorService pool = new ThreadPoolExecutor(
        8,                                 // core
        16,                                // max      — bounded threads
        60L, TimeUnit.SECONDS,             // keepAlive for threads above core
        new ArrayBlockingQueue<>(1000),    // bounded queue
        namedThreadFactory("healthcare-worker"),
        new ThreadPoolExecutor.CallerRunsPolicy());   // bounded backlog behaviour
```

> [!CAUTION]
> **Google's Java style guide and Alibaba's coding standard both ban the `Executors` factory methods outright**, for exactly these reasons. `newFixedThreadPool` bounds threads but not the queue; `newCachedThreadPool` bounds the queue (to zero) but not the threads. Either way, one dimension is unbounded and becomes your failure mode under load. Being able to explain *which* dimension is unbounded for each factory method is a strong, specific answer.

#### Sizing the Pool

```java
int cores = Runtime.getRuntime().availableProcessors();

// CPU-bound: one thread per core (+1 to cover the occasional page fault)
int cpuBound = cores + 1;

// I/O-bound: Little's Law
//   threads = cores × targetUtilisation × (1 + waitTime / computeTime)
int ioBound = (int) (cores * 1.0 * (1 + 90.0 / 10.0));   // 90ms wait, 10ms compute
```

| Workload | Formula | 8-core example |
|----------|---------|----------------|
| CPU-bound | `cores + 1` | 9 |
| I/O-bound, 50% waiting | `cores × 2` | 16 |
| I/O-bound, 90% waiting | `cores × 10` | 80 |
| Mixed | Measure, then tune | — |

> [!IMPORTANT]
> **Separate your pools by workload type.** One shared pool serving both a 200ms database call and a CPU-intensive report generation is sized wrong for both. The standard production pattern is a dedicated, individually-sized pool per concern — which also means a saturated report pool cannot starve the request-handling pool. **Bulkheading**, in resilience terminology.

> [!TIP]
> **From Your Project**: Your Healthcare `@Async` methods run on a `ThreadPoolTaskExecutor` configured in a `@Configuration` class — `setCorePoolSize`, `setMaxPoolSize`, `setQueueCapacity`, `setThreadNamePrefix`, `setRejectedExecutionHandler`. Know the defaults too: **Spring Boot** auto-configures a `ThreadPoolTaskExecutor` with 8 core threads and an **unbounded** queue, so a backlog grows silently in memory. **Plain Spring** without Boot falls back to `SimpleAsyncTaskExecutor`, which creates a **new thread per task** with no pooling at all. Neither is what you want in production, which is why you configure your own.

---

### 1.8 `ScheduledExecutorService` — Recurring and Delayed Tasks

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

// Run once, after a delay
scheduler.schedule(() -> log.info("fired"), 5, TimeUnit.SECONDS);

// Repeat — the two variants differ in a way that matters
scheduler.scheduleAtFixedRate(task, 0, 10, TimeUnit.SECONDS);
scheduler.scheduleWithFixedDelay(task, 0, 10, TimeUnit.SECONDS);
```

#### The Difference, Drawn

```
Task takes 4 seconds, period/delay = 10 seconds:

scheduleAtFixedRate — the period is measured START to START
  0s      10s     20s     30s
  ├──4s──┤├──4s──┤├──4s──┤        fires at 0, 10, 20, 30 — a fixed cadence

scheduleWithFixedDelay — the delay is measured END to START
  0s          14s         28s
  ├──4s──┤←10s→├──4s──┤←10s→      fires at 0, 14, 28 — drifts with duration


Task takes 15 seconds (LONGER than the 10s period):

scheduleAtFixedRate — executions do NOT overlap; they queue up back-to-back
  0s              15s             30s
  ├─────15s──────┤├─────15s──────┤        no gap at all, runs continuously

scheduleWithFixedDelay — always a 10s gap, regardless of duration
  0s              15s      25s
  ├─────15s──────┤←──10s──→├────
```

| | `scheduleAtFixedRate` | `scheduleWithFixedDelay` |
|---|---|---|
| Interval measured | Start to start | End to start |
| If a run overruns the period | Next run starts immediately after | Always waits the full delay |
| Overlapping executions | ❌ Never (serialized on the same task) | ❌ Never |
| Use for | Metrics, heartbeats — a steady cadence | Polling, cleanup — guarantee a rest gap |

> [!CAUTION]
> **A recurring task that throws is silently cancelled — permanently.** If the `Runnable` lets an exception escape, `ScheduledExecutorService` stops rescheduling it. No log, no exception, no further executions; the scheduler keeps running other tasks as if nothing happened. This is one of the most damaging traps in the whole API, because the symptom is "the job just stopped working three weeks ago".
> ```java
> // ✅ ALWAYS wrap the body — nothing may escape
> scheduler.scheduleWithFixedDelay(() -> {
>     try {
>         pollDocuSign();
>     } catch (Exception e) {                 // catch Exception, not just the expected ones
>         log.error("Poll failed, will retry next cycle", e);
>     }
> }, 0, 30, TimeUnit.SECONDS);
> ```

> [!NOTE]
> **`ScheduledThreadPoolExecutor` has a fixed core size and an unbounded queue** — `maximumPoolSize` is effectively ignored, because the delay queue never rejects. So a pool of 2 running three long tasks means the third waits, however late that makes it. Size the scheduler for the number of tasks that can genuinely overlap.

> [!TIP]
> **In Spring, `@Scheduled(fixedDelay = 30000)` and `@Scheduled(fixedRate = 30000)` map directly onto these two methods** — and carry the same exception trap, though Spring at least logs the failure. The default `TaskScheduler` is **single-threaded**, so one slow `@Scheduled` job delays every other one. Configuring a `ThreadPoolTaskScheduler` with a real pool size is a standard production fix worth mentioning.

---

### 1.9 Shutting Down Cleanly — The Full Protocol

An `ExecutorService` holds **non-daemon threads by default**, so a pool you never shut down keeps the JVM alive forever (Day 1 §6.5.5, step 7). This is Mistake 1 of this day, and here is the complete, correct handling.

```java
public void shutdownGracefully(ExecutorService pool) {
    pool.shutdown();                         // 1. stop accepting new tasks; finish queued ones
    try {
        if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {   // 2. wait for in-flight work
            List<Runnable> abandoned = pool.shutdownNow();    // 3. interrupt the stragglers
            log.warn("Forced shutdown, {} tasks never started", abandoned.size());
            if (!pool.awaitTermination(10, TimeUnit.SECONDS)) // 4. wait again
                log.error("Pool did not terminate");
        }
    } catch (InterruptedException e) {
        pool.shutdownNow();
        Thread.currentThread().interrupt();   // ⭐ restore the flag (Day 6 §4.9)
    }
}
```

| Method | Effect |
|--------|--------|
| `shutdown()` | Rejects new tasks; **queued tasks still run**; returns immediately |
| `shutdownNow()` | Rejects new tasks; **interrupts running threads**; returns the un-started queue |
| `awaitTermination(t, u)` | **Blocks** until terminated or the timeout expires; returns whether it terminated |
| `isShutdown()` | True once shutdown has been requested |
| `isTerminated()` | True only once every task has actually finished |

> [!IMPORTANT]
> **Neither `shutdown()` nor `shutdownNow()` waits.** Both return immediately — only `awaitTermination` blocks. And `shutdownNow()` merely *interrupts*; a task that ignores interruption (Day 6 §4.9) keeps running regardless. The two-phase pattern above — polite shutdown, bounded wait, forceful shutdown, bounded wait — is the standard production idiom and the answer interviewers expect.

```java
// ✅ In Spring, let the container manage it
@Bean(destroyMethod = "shutdown")
public ExecutorService taskExecutor() { … }

// Or on ThreadPoolTaskExecutor:
executor.setWaitForTasksToCompleteOnShutdown(true);
executor.setAwaitTerminationSeconds(30);
```

> [!TIP]
> **Java 19+ adds `close()`, making `ExecutorService` `AutoCloseable`** — so `try (var pool = Executors.newFixedThreadPool(4)) { … }` shuts down and awaits termination automatically. Worth knowing as the modern form, but on Java 8/11/17 the explicit protocol above is what you write.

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

String name = nameFuture.get();   // "AMIT"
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

### 2.8 `CompletableFuture` — Which Thread Runs What

Every `CompletableFuture` method has an `Async` twin, and a third form taking an explicit `Executor`. Knowing which thread executes your callback is the difference between a fast pipeline and a mysterious stall.

```java
CompletableFuture.supplyAsync(this::loadPatient)      // runs on the common ForkJoinPool
    .thenApply(this::toDto)                            // ⚠️ runs on... it depends
    .thenApplyAsync(this::enrich)                      // common pool, definitely async
    .thenApplyAsync(this::audit, customExecutor);      // customExecutor, definitely
```

| Variant | Which thread runs the callback |
|---------|-------------------------------|
| `thenApply(fn)` | **Whichever thread completed the previous stage** — or the *calling* thread, if the stage was already complete |
| `thenApplyAsync(fn)` | A thread from `ForkJoinPool.commonPool()` |
| `thenApplyAsync(fn, executor)` | A thread from the executor you supply |

> [!IMPORTANT]
> **The non-`Async` form has genuinely unpredictable threading.** If the previous stage has already completed by the time you attach the callback, it runs **on your calling thread, synchronously**. If not, it runs on whichever thread completes it. That non-determinism is fine for cheap transformations (a map, a field extraction) and dangerous for anything slow — a blocking call there can end up executing on an HTTP request thread you never intended to block.

```java
// ❌ A blocking call in a non-async stage may run on the caller's thread
cf.thenApply(dto -> restTemplate.getForObject(url, X.class));   // where does this run?

// ✅ Be explicit about the pool for any blocking work
cf.thenApplyAsync(dto -> restTemplate.getForObject(url, X.class), ioExecutor);
```

#### Always Supply Your Own Executor

```java
// ❌ The default — ForkJoinPool.commonPool()
CompletableFuture.supplyAsync(() -> jdbcTemplate.query(...));

// ✅ A dedicated pool for blocking work
private final Executor ioExecutor = new ThreadPoolExecutor(
        20, 50, 60L, TimeUnit.SECONDS, new ArrayBlockingQueue<>(500),
        namedThreadFactory("io"), new ThreadPoolExecutor.CallerRunsPolicy());

CompletableFuture.supplyAsync(() -> jdbcTemplate.query(...), ioExecutor);
```

> [!CAUTION]
> **`ForkJoinPool.commonPool()` has `availableProcessors() - 1` threads and is shared JVM-wide** — with parallel streams, with every other library that uses it, and with all your other `CompletableFuture`s. On a 4-core container that is **3 threads total**. Three concurrent blocking database calls saturate it completely, and every parallel stream in the application stalls behind them. The pool is designed for short CPU-bound work; blocking it is the most common `CompletableFuture` mistake in production code.

> [!NOTE]
> **On a single-core container, `commonPool()` has a parallelism of zero** and falls back to running tasks on the calling thread — so your "async" pipeline becomes fully synchronous with no warning. Containerised JVMs are exactly where this bites, which makes "always pass your own executor" a practical rule rather than a stylistic preference.

#### The Complete Method Map

```java
// ── Transform the result ──────────────────────────────────────
cf.thenApply(x -> x * 2);                   // T → U           (like map)
cf.thenCompose(x -> anotherFuture(x));      // T → CF<U>       (like flatMap) ⭐
cf.thenAccept(x -> log.info("{}", x));      // T → void        (consume)
cf.thenRun(() -> log.info("done"));         // ignores result  (run something)

// ── Combine two futures ───────────────────────────────────────
cf1.thenCombine(cf2, (a, b) -> a + b);      // BOTH complete → combine results
cf1.thenAcceptBoth(cf2, (a, b) -> log(a,b));// BOTH complete → consume, no result
cf1.runAfterBoth(cf2, () -> log("both"));   // BOTH complete → just run
cf1.applyToEither(cf2, x -> x);             // FIRST to complete wins
cf1.acceptEither(cf2, x -> log(x));
cf1.runAfterEither(cf2, () -> log("one"));

// ── Combine many ──────────────────────────────────────────────
CompletableFuture.allOf(cf1, cf2, cf3);     // CF<Void> — ⚠️ does NOT collect results
CompletableFuture.anyOf(cf1, cf2, cf3);     // CF<Object> — first to complete

// ── Handle failure ────────────────────────────────────────────
cf.exceptionally(ex -> fallbackValue);      // only on failure
cf.handle((result, ex) -> ex != null ? fallback : result);   // always, both paths
cf.whenComplete((result, ex) -> log(...));  // side-effect only, passes through
```

> [!IMPORTANT]
> **`thenApply` vs `thenCompose` is the most-asked `CompletableFuture` question.** If your function returns a plain value, use `thenApply`. If it returns *another* `CompletableFuture`, use `thenCompose` — otherwise you get `CompletableFuture<CompletableFuture<T>>`, a nested future that never unwraps. It is precisely `map` versus `flatMap` from the Stream API (Day 8), and saying that out loud makes the distinction memorable.

```java
// ❌ Nested — almost certainly not what you want
CompletableFuture<CompletableFuture<Patient>> nested =
        cf.thenApply(id -> loadPatientAsync(id));

// ✅ Flattened
CompletableFuture<Patient> flat =
        cf.thenCompose(id -> loadPatientAsync(id));
```

#### Collecting Results from `allOf`

```java
// allOf returns CompletableFuture<Void> — the results are NOT in it
List<CompletableFuture<Patient>> futures = ids.stream()
        .map(id -> CompletableFuture.supplyAsync(() -> load(id), ioExecutor))
        .collect(Collectors.toList());

// ⭐ The standard idiom for gathering them
CompletableFuture<List<Patient>> all =
    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
        .thenApply(v -> futures.stream()
                               .map(CompletableFuture::join)   // ⭐ all complete, join won't block
                               .collect(Collectors.toList()));
```

> [!TIP]
> **`join()` versus `get()`**: both block for the result, but `get()` throws checked `InterruptedException` and `ExecutionException`, while `join()` throws the unchecked `CompletionException`. Inside a lambda — where checked exceptions are painful — `join()` is the idiomatic choice. That is why the collection idiom above uses `join`, and it is a neat detail to explain rather than just copy.

---

### 2.9 Timeouts, Retries and Real Pipelines

#### Timeouts

```java
// Java 9+
cf.orTimeout(3, TimeUnit.SECONDS);                    // fails with TimeoutException
cf.completeOnTimeout(fallback, 3, TimeUnit.SECONDS);  // completes with a fallback value

// Java 8 — blocking get with a timeout
try {
    Patient p = cf.get(3, TimeUnit.SECONDS);
} catch (TimeoutException e) {
    cf.cancel(true);                                   // ⚠️ see the caution below
}
```

> [!CAUTION]
> **`CompletableFuture.cancel()` does not interrupt the running task.** Unlike `FutureTask`, a `CompletableFuture` has no reference to the thread executing its supplier — `cancel(true)` merely completes the future exceptionally, and the underlying work **keeps running to completion**, still consuming a pool thread. Timeouts bound how long *you* wait, not how long the work takes. Genuine cancellation requires a timeout in the underlying client (HTTP connect/read timeouts, JDBC query timeout), which is the real answer when an interviewer pushes on this.

#### A Complete Pipeline

```java
public CompletableFuture<PatientChart> buildChart(String patientId) {
    CompletableFuture<Patient> patient =
        CompletableFuture.supplyAsync(() -> patientRepo.find(patientId), ioExecutor)
                         .orTimeout(2, TimeUnit.SECONDS);

    CompletableFuture<List<Admission>> admissions =
        CompletableFuture.supplyAsync(() -> admissionRepo.byPatient(patientId), ioExecutor)
                         .completeOnTimeout(List.of(), 2, TimeUnit.SECONDS);  // degrade

    CompletableFuture<List<Medication>> meds =
        CompletableFuture.supplyAsync(() -> pharmacyClient.meds(patientId), ioExecutor)
                         .exceptionally(ex -> {                 // ⭐ non-critical → degrade
                             log.warn("Pharmacy unavailable for {}", patientId, ex);
                             return List.of();
                         });

    return patient.thenCombine(admissions, PatientChart::new)
                  .thenCombine(meds, PatientChart::withMedications)
                  .whenComplete((chart, ex) -> {
                      if (ex != null) log.error("Chart build failed for {}", patientId, ex);
                  });
}
```

| Design decision | Rationale |
|-----------------|-----------|
| Three `supplyAsync` calls | The three queries run **in parallel**, so total latency ≈ the slowest, not the sum |
| Explicit `ioExecutor` | Keeps blocking JDBC/HTTP work off the common pool |
| `orTimeout` on the patient | The patient is **essential** — without it there is no chart, so fail |
| `completeOnTimeout`/`exceptionally` elsewhere | Admissions and medications are **enrichment** — degrade rather than fail |
| `whenComplete` for logging | Observes both outcomes without altering the result |

> [!TIP]
> **From Your Project**: This is the Healthcare E-Chart load. Sequentially the three queries took roughly the sum of their latencies; in parallel it became the max. The part worth emphasising in an interview is not the speed-up but the **failure policy** — deciding per-dependency whether a failure is fatal or degradable is a design decision, and articulating it (as in §3.7 of Day 3, fail fast vs fail safe) is what makes the answer senior-level rather than a syntax demonstration.

> [!CAUTION]
> **Never call `get()` or `join()` in the middle of a pipeline.** It blocks the calling thread and throws away every benefit of the async composition — and if it happens on a pool thread, it can deadlock a bounded pool whose other threads are waiting on it. Block exactly once, at the outermost boundary (the controller returning the response), or better, return the `CompletableFuture` itself and let Spring MVC handle the async dispatch.

---

### 2.10 Asynchronous Processing in Spring Boot

This is where the whole day's material meets your actual codebase, and it is the angle service-based interviewers press hardest.

#### `@Async` — The Basics and the Traps

```java
@Configuration
@EnableAsync                                        // ⭐ without this, @Async does NOTHING
public class AsyncConfig implements AsyncConfigurer {

    @Bean(name = "taskExecutor")
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(8);
        ex.setMaxPoolSize(16);
        ex.setQueueCapacity(500);                    // ⭐ bounded
        ex.setThreadNamePrefix("healthcare-async-"); // ⭐ for thread dumps
        ex.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        ex.setWaitForTasksToCompleteOnShutdown(true);
        ex.setAwaitTerminationSeconds(30);
        ex.initialize();
        return ex;
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) ->               // ⭐ void @Async methods swallow otherwise
            log.error("Async error in {}", method.getName(), ex);
    }
}
```

```java
@Service
public class NotificationService {
    @Async("taskExecutor")
    public void sendAdmissionAlert(String patientId) { … }          // fire and forget

    @Async("taskExecutor")
    public CompletableFuture<Report> generate(String id) {          // with a result
        return CompletableFuture.completedFuture(buildReport(id));
    }
}
```

| Trap | Detail |
|------|--------|
| **Missing `@EnableAsync`** | The annotation is silently ignored; everything runs synchronously |
| **Self-invocation** | Calling `this.asyncMethod()` from within the same bean bypasses the proxy — it runs synchronously |
| **`private` / `final` methods** | Proxy-based AOP cannot intercept them; no async, no error |
| **Default executor** | Without a configured bean, Spring Boot uses a `ThreadPoolTaskExecutor` with 8 core threads and an **unbounded queue**; plain Spring falls back to `SimpleAsyncTaskExecutor` — **a new thread per call, no pooling** |
| **`void` return type** | Exceptions vanish unless you register an `AsyncUncaughtExceptionHandler` |
| **Lost context** | `SecurityContext`, MDC and `RequestContextHolder` do not propagate without a `TaskDecorator` (§7.2) |

> [!CAUTION]
> **Self-invocation is the most common `@Async` bug, and the same applies to `@Transactional` and `@Cacheable`.** Spring implements them with a proxy that wraps your bean; an internal `this.method()` call goes straight to the target object and never touches the proxy. The fixes are to move the async method into a separate bean, or to inject the proxy into itself (`@Lazy @Autowired private NotificationService self;`). Naming this once covers three annotations at once, which is an efficient thing to say in an interview.

#### Async at the Controller Layer

```java
// 1️⃣ Return CompletableFuture — Spring MVC releases the servlet thread while it completes
@GetMapping("/{id}/chart")
public CompletableFuture<PatientChart> chart(@PathVariable String id) {
    return chartService.buildChart(id);            // the §2.9 pipeline
}

// 2️⃣ Return Callable — Spring runs it on its own task executor
@GetMapping("/report")
public Callable<Report> report() {
    return () -> reportService.generate();
}

// 3️⃣ DeferredResult — completed by ANOTHER thread, e.g. a webhook or a message listener
@GetMapping("/signature/{envelopeId}")
public DeferredResult<SignatureStatus> await(@PathVariable String envelopeId) {
    DeferredResult<SignatureStatus> result = new DeferredResult<>(30_000L, TIMEOUT_RESPONSE);
    pendingRequests.put(envelopeId, result);        // the DocuSign webhook completes it later
    return result;
}
```

> [!IMPORTANT]
> **The point of returning an async type from a controller is to release the servlet container thread.** Tomcat has ~200 threads; if each blocks for 2 seconds on a downstream call, throughput caps at 100 requests/second regardless of how much work the CPU could do. Returning a `CompletableFuture` hands the thread back to the pool immediately and re-dispatches when the result arrives. That is the concrete, quantified reason async matters in a web application — and it is a much better answer than "it makes things faster".

> [!CAUTION]
> **Async does not make a slow downstream call faster.** It frees the *waiting thread*, improving concurrency and resource usage; the individual request still takes 2 seconds. Candidates who claim async reduces latency are corrected; candidates who say it improves throughput and thread utilisation are right.

#### `@Async` vs `@Transactional` — An Important Interaction

```java
@Transactional
public void admit(AdmissionRequest req) {
    repo.save(entity);
    notificationService.sendAlert(req);      // @Async — runs on a DIFFERENT thread
}                                             // ⚠️ that thread has NO transaction,
                                              //    and may run BEFORE this one commits
```

> [!CAUTION]
> **An `@Async` method runs outside the caller's transaction, on a thread with no transaction context.** Worse, it can execute *before* the caller commits — so an async job that reads the row just written may find nothing there. The fix is to publish a Spring application event and listen with `@TransactionalEventListener(phase = AFTER_COMMIT)`, which guarantees the async work starts only once the data is durably committed. This is a genuinely valuable pattern to name, because it shows you have hit the problem in real code.

```java
// ✅ The correct pattern
@Transactional
public void admit(AdmissionRequest req) {
    repo.save(entity);
    events.publishEvent(new AdmissionCreatedEvent(entity.getId()));
}

@Async
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onAdmissionCreated(AdmissionCreatedEvent e) {
    notificationService.sendAlert(e.getAdmissionId());   // the row is definitely committed
}
```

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

### 3.5 AQS — The Engine Behind Every Lock and Synchronizer

`ReentrantLock`, `Semaphore`, `CountDownLatch`, `ReentrantReadWriteLock` and `CyclicBarrier` are not independent implementations. They are all thin layers over one class: **`AbstractQueuedSynchronizer`**.

```
                    AbstractQueuedSynchronizer (AQS)
                                │
     ┌──────────────┬───────────┼───────────┬──────────────────┐
ReentrantLock   Semaphore   CountDownLatch  ReentrantReadWriteLock
     │              │            │                  │
  state =        state =      state =           state = 16 bits read
  hold count     permits      remaining count            16 bits write
```

#### The Two Ingredients

```
1. An int `state` field, mutated only via CAS.
   Each synchronizer decides what the number MEANS.

2. A FIFO queue of waiting threads (a CLH queue of Node objects).

     head ──► [Node: thread A, waiting] ──► [Node: thread B] ──► tail
                       ▲
              parked via LockSupport.park() — no spinning, no CPU burn
```

| Synchronizer | What `state` means | Acquire succeeds when |
|--------------|-------------------|----------------------|
| `ReentrantLock` | Lock hold count (0 = free) | CAS 0 → 1, or the current thread already owns it |
| `Semaphore` | Available permits | `state - n >= 0` |
| `CountDownLatch` | Remaining count | `state == 0` |
| `ReentrantReadWriteLock` | High 16 bits = readers, low 16 = write holds | Depends on which lock |

> [!IMPORTANT]
> **"How does `ReentrantLock` work internally?" — it delegates to an AQS subclass.** `lock()` tries a CAS on `state` from 0 to 1; on failure the thread is enqueued and parked with `LockSupport.park()`. `unlock()` sets `state` back to 0 and unparks the queue head. Reentrancy is simply incrementing `state` when the current owner re-acquires. Being able to say "it is an AQS with `state` as the hold count" answers the whole family of lock-internals questions at once.

> [!NOTE]
> **AQS is why `ReentrantReadWriteLock` is limited to 65,535 readers** — it packs the reader count into the high 16 bits of a single `int`. That kind of concrete detail is memorable and easy to verify, which makes it a good one to keep.

#### Complete Lock Comparison

| | `synchronized` | `ReentrantLock` | `ReadWriteLock` | `StampedLock` |
|---|---|---|---|---|
| **Acquire with timeout** | ❌ | ✅ `tryLock(t, u)` | ✅ | ✅ |
| **Interruptible** | ❌ | ✅ `lockInterruptibly()` | ✅ | ⚠️ partially |
| **Fairness option** | ❌ | ✅ `new ReentrantLock(true)` | ✅ | ❌ |
| **Multiple conditions** | ❌ one wait set | ✅ `newCondition()` | ✅ write lock only | ❌ none |
| **Reentrant** | ✅ | ✅ | ✅ | ❌ **No** |
| **Concurrent readers** | ❌ | ❌ | ✅ | ✅ + optimistic |
| **Lock upgrade** (read → write) | — | — | ❌ deadlocks | ✅ `tryConvertToWriteLock` |
| **Release** | Automatic | **Manual — `finally`** | Manual | Manual |
| **Best for** | Simple, short critical sections | Everything `synchronized` can't do | Read-heavy shared state | Read-dominated, no reentrancy needed |

```java
// ReadWriteLock — many readers OR one writer
private final ReentrantReadWriteLock rw = new ReentrantReadWriteLock();
private final Lock read  = rw.readLock();
private final Lock write = rw.writeLock();

public Patient get(String id) {
    read.lock();
    try { return cache.get(id); } finally { read.unlock(); }
}
public void put(String id, Patient p) {
    write.lock();
    try { cache.put(id, p); } finally { write.unlock(); }
}
```

> [!CAUTION]
> **A read lock cannot be upgraded to a write lock — attempting it deadlocks.** The thread holds the read lock, requests the write lock, and the write lock waits for all readers (including itself) to release. `ReentrantReadWriteLock` supports *downgrading* (write → read) but never upgrading. `StampedLock.tryConvertToWriteLock()` exists precisely to offer a safe upgrade path.

```java
// StampedLock optimistic read — no lock at all in the happy path
private final StampedLock sl = new StampedLock();

public Patient get(String id) {
    long stamp = sl.tryOptimisticRead();      // ⭐ acquires NOTHING — just a version stamp
    Patient p = cache.get(id);                 // read without any lock
    if (!sl.validate(stamp)) {                 // was there a write in between?
        stamp = sl.readLock();                 // fall back to a real read lock
        try { p = cache.get(id); } finally { sl.unlockRead(stamp); }
    }
    return p;
}
```

> [!CAUTION]
> **`StampedLock` is NOT reentrant.** Calling `writeLock()` twice from the same thread deadlocks it against itself — a trap that does not exist with `synchronized` or `ReentrantLock`. It also does not support `Condition`. Use it only for tightly-scoped, read-dominated hot paths, and never where the critical section calls out to code that might re-enter.

---


### 3.6 Distributed Locking — When One JVM Is Not the Whole System

Every lock in this chapter is **JVM-local**. The moment your Healthcare service runs as three pods behind a load balancer, `synchronized` and `ReentrantLock` protect nothing across instances — and interviewers at service-based companies ask about this precisely because it is where in-process knowledge stops being enough.

```
Single instance                    Three instances
  ┌──────────┐                      ┌────────┐ ┌────────┐ ┌────────┐
  │  JVM     │                      │ Pod A  │ │ Pod B  │ │ Pod C  │
  │ [lock]   │ ✅ works              │ [lock] │ │ [lock] │ │ [lock] │
  └──────────┘                      └───┬────┘ └───┬────┘ └───┬────┘
                                        └──────────┴──────────┘
                                     Three SEPARATE locks. All three pods
                                     enter the "critical section" at once.
```

#### Option 1 — Database Row Lock (Pessimistic)

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT a FROM Admission a WHERE a.id = :id")
Optional<Admission> findByIdForUpdate(@Param("id") Long id);
// Issues SELECT ... FOR UPDATE — other transactions block until this one commits
```

#### Option 2 — Optimistic Locking (Usually Better)

```java
@Entity
public class Admission {
    @Version
    private Long version;          // ⭐ JPA increments this on every update
}
// UPDATE admission SET status=?, version=version+1 WHERE id=? AND version=?
// Zero rows updated → someone else changed it → OptimisticLockException
```

| | Pessimistic | Optimistic |
|---|---|---|
| Mechanism | Database row lock held for the transaction | A version column checked at write time |
| Blocks other readers/writers | ✅ Yes | ❌ No |
| Throughput | Lower | Higher |
| Failure mode | Lock waits, potential DB deadlocks | `OptimisticLockException` → retry |
| Best when | Conflicts are **frequent** | Conflicts are **rare** ⭐ usually true |

> [!IMPORTANT]
> **Optimistic locking is the default choice, and the reasoning is the same as CAS versus `synchronized` (Day 6 §6.5).** Assume conflicts are rare, detect them at write time, and retry. Pessimistic locking is right only when conflicts are common enough that retry storms would be worse than waiting. Drawing that parallel — in-memory CAS and database optimistic locking are the same idea at different scales — is a genuinely good thing to say.

#### Option 3 — A Distributed Lock (Redis / ZooKeeper)

```java
// Redis: SET key value NX PX 30000  → atomic "set if not exists, with expiry"
String token = UUID.randomUUID().toString();
boolean acquired = redis.set(lockKey, token, SetParams.setParams().nx().px(30_000));
if (acquired) {
    try {
        doExclusiveWork();
    } finally {
        // ⭐ release ONLY if we still own it — compare token, then delete, ATOMICALLY (Lua)
        redis.eval(RELEASE_SCRIPT, List.of(lockKey), List.of(token));
    }
}
```

| Requirement | Why it matters |
|-------------|---------------|
| **An expiry (TTL)** | If the holder crashes, the lock must release itself — otherwise the system deadlocks permanently |
| **A unique token** | So you only delete *your* lock, not one another pod acquired after your TTL expired |
| **Atomic release** | A `GET`-then-`DEL` pair can delete someone else's lock in the gap — use a Lua script |
| **TTL > worst-case work time** | Otherwise the lock expires mid-work and two pods run concurrently |

> [!CAUTION]
> **A distributed lock is never fully safe, and saying so is the mature answer.** If a pod stalls (a long GC pause, a network partition) past the TTL, another pod acquires the lock while the first still believes it holds one — and no amount of cleverness fully closes that window, because you cannot distinguish a dead node from a slow one. The robust design is to make the protected operation **idempotent** (Day 3 §3.7) so that a rare double-execution is harmless, and treat the lock as an optimisation rather than a guarantee. Spring's `ShedLock` and Redisson implement the mechanics; the idempotency is your job.

> [!TIP]
> **From Your Project**: A scheduled job that runs on every pod is the canonical case — three instances of the Healthcare service each firing the same nightly reconciliation at midnight. The options are a distributed lock (`ShedLock` around `@Scheduled`), a leader-election mechanism, or moving the job out to a dedicated scheduler entirely. Being able to say "the in-JVM locks from this chapter do not help here, and here are the three real options" is exactly the kind of scope awareness that separates mid-level from senior answers.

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
> **From Your Project**: In the Healthcare project, if the external DocuSign API allows at most 10 concurrent requests, use `Semaphore(10)` to throttle outgoing calls. Even if 100 threads try to call DocuSign simultaneously, only 10 proceed — the rest wait.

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

### 4.6 `Exchanger` and Choosing the Right Synchronizer

#### `Exchanger` — A Two-Party Swap

```java
Exchanger<List<Record>> exchanger = new Exchanger<>();

// Producer thread
List<Record> buffer = new ArrayList<>();
while (hasMore()) {
    buffer.add(read());
    if (buffer.size() == BATCH) {
        buffer = exchanger.exchange(buffer);   // ⭐ hands over a full buffer,
    }                                           //    receives an empty one back
}

// Consumer thread
List<Record> buffer = new ArrayList<>();
while (true) {
    buffer = exchanger.exchange(buffer);       // blocks until the producer arrives
    process(buffer);
    buffer.clear();
}
```

> [!NOTE]
> **`Exchanger` is a rendezvous for exactly two threads** — both block until both arrive, then swap objects. Its classic use is double-buffering: while one thread fills buffer A, the other drains buffer B, and they trade. It is rare in application code (a `BlockingQueue` covers most cases with less coupling), but it appears in interview checklists, so recognising it is worth the two minutes.

#### The Complete Synchronizer Selection Matrix

| Synchronizer | Purpose | Reusable? | Who waits |
|--------------|---------|-----------|-----------|
| **`CountDownLatch`** | Wait until N **events** have happened | ❌ One-shot | One or more waiters wait for the counters |
| **`CyclicBarrier`** | N **threads** wait for each other | ✅ Resets automatically | All participants wait for each other |
| **`Semaphore`** | Limit concurrent access to N permits | ✅ | Acquirers wait for a free permit |
| **`Phaser`** | Like a barrier, but parties can join/leave dynamically | ✅ Multi-phase | Registered parties |
| **`Exchanger`** | Two threads swap objects | ✅ | Both parties |
| **`BlockingQueue`** | Producer-consumer handoff with backpressure | ✅ | Producers on full, consumers on empty |

```
CountDownLatch — a ONE-WAY gate, counts DOWN to zero, never resets

   main ──await()──────────────────────────► continues when count hits 0
                  ▲       ▲       ▲
              countDown countDown countDown
               (task1)   (task2)   (task3)


CyclicBarrier — a MEETING POINT, resets after every trip

   T1 ──work──►│ await
   T2 ──work──►│ await   ← all three released together, barrier RESETS
   T3 ──work──►│ await
               └─ optional barrierAction runs here, on the LAST arriving thread
```

| | `CountDownLatch` | `CyclicBarrier` |
|---|---|---|
| Counts | Down, to zero | Up, to the party count |
| Reusable | ❌ Never — create a new one | ✅ Automatically |
| Who waits | Threads that call `await()` — often a different set from those counting down | The participating threads themselves |
| Action on release | None | Optional `Runnable` barrier action |
| A party dies | The others wait forever (use timed `await`) | `BrokenBarrierException` for everyone ⭐ |
| Typical use | "Wait until startup finishes" | "Run N rounds, sync between each" |

> [!IMPORTANT]
> **`CyclicBarrier` fails fast; `CountDownLatch` hangs.** If one participant is interrupted or times out, the barrier breaks and every other waiter gets a `BrokenBarrierException` — nobody is left stranded. A `CountDownLatch` whose counter never reaches zero simply blocks forever, which is why the timed `await(t, unit)` and a `finally { latch.countDown(); }` are both mandatory in production. That contrast is the sharpest way to answer "what is the difference between them?"

> [!CAUTION]
> **A `CountDownLatch` cannot be reset — this is Mistake 8 of this day.** `countDown()` below zero is a no-op, and there is no `reset()`. If you need a reusable gate, use `CyclicBarrier` or `Phaser`. Attempting to reuse a latch is one of the most common misuses, and it fails silently: `await()` returns instantly forever after.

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

### 5.4 Batch Draining and Sizing a `BlockingQueue`

#### `drainTo` — Consume in Batches

```java
// ❌ One take() per item — one lock acquisition and one context switch each
while (running) {
    Task t = queue.take();
    process(t);
}

// ✅ Drain a batch — one lock acquisition for up to 100 items
List<Task> batch = new ArrayList<>(100);
while (running) {
    Task first = queue.take();                 // block for at least one item
    batch.add(first);
    queue.drainTo(batch, 99);                  // ⭐ grab whatever else is waiting, no blocking
    processBatch(batch);                       // amortise the per-item overhead
    batch.clear();
}
```

| Method | Behaviour |
|--------|-----------|
| `drainTo(collection)` | Moves **all** available elements; does not block; returns the count |
| `drainTo(collection, max)` | Moves at most `max`; does not block |
| `take()` then `drainTo` | ⭐ Blocks for the first, then grabs the rest — the standard batching idiom |

> [!TIP]
> **Batching matters most when the *downstream* work has a fixed per-call cost.** A JDBC batch insert of 100 rows is dramatically cheaper than 100 single inserts, and a bulk REST call beats 100 round-trips. The queue-side saving (fewer lock acquisitions) is real but secondary — the big win is amortising the I/O. This is exactly the shape of your Timesheet batch processing, and it is a good concrete example to offer.

#### Sizing the Queue

```
Queue capacity is a LATENCY vs LOSS trade-off:

  Too small  → producers block often; under a burst, tasks are rejected
  Too large  → a long backlog means stale work and high tail latency;
               memory grows; a queued task may be irrelevant by the time it runs
  Unbounded  → OutOfMemoryError, eventually

  A reasonable starting point:
      capacity ≈ peakArrivalRate × acceptableQueueDelay

  e.g. 500 tasks/sec arriving, 2 seconds of queueing is acceptable → ~1,000
```

> [!IMPORTANT]
> **A queue is a shock absorber, not a storage system.** It should absorb short bursts, not a sustained imbalance. If the queue is *persistently* non-empty, your consumers are too slow — adding capacity only increases latency and delays the failure. The metric to watch is queue **depth over time**: spiky is healthy, monotonically rising is a capacity problem that a bigger queue will not fix.

```java
// Expose queue depth so you can actually see this
ThreadPoolExecutor pool = (ThreadPoolExecutor) executor;
Metrics.gauge("pool.queue.size",  pool, p -> p.getQueue().size());
Metrics.gauge("pool.active",      pool, ThreadPoolExecutor::getActiveCount);
Metrics.gauge("pool.completed",   pool, ThreadPoolExecutor::getCompletedTaskCount);
```

> [!TIP]
> **Naming the three metrics you would monitor — queue depth, active threads, completed count — is a strong answer to "how would you know the pool is unhealthy?"** Queue depth rising with active threads pinned at maximum means saturation; active threads low with a full queue means the tasks are blocked on something downstream.

---

### 5.5 `SynchronousQueue`, `TransferQueue` and Direct Handoff

Two `BlockingQueue` implementations hold nothing at all, and understanding them explains the behaviour of `newCachedThreadPool`.

```java
// SynchronousQueue — capacity ZERO. Every put waits for a take.
SynchronousQueue<Task> q = new SynchronousQueue<>();
q.size();            // always 0
q.isEmpty();         // always true
q.peek();            // always null — there is nothing to peek at
q.offer(task);       // returns FALSE unless a consumer is ALREADY waiting
q.put(task);         // blocks until a consumer takes it
```

```
A normal queue                      SynchronousQueue
  Producer ──► [ ][ ][ ] ──► Consumer   Producer ──►││◄── Consumer
               a buffer                              ↑
                                            a rendezvous — both must be present
```

> [!IMPORTANT]
> **`SynchronousQueue` is why `Executors.newCachedThreadPool()` grows without bound.** The queue can never hold a task, so the "can it be queued?" step in §1.7 always fails — which sends every submission straight to "create a new thread", up to `Integer.MAX_VALUE`. Under a burst of 10,000 submissions you get 10,000 threads. Tracing that behaviour back to the queue choice is a complete, mechanical answer to "why is `newCachedThreadPool` dangerous?"

```java
// LinkedTransferQueue — a superset: the producer CAN wait for a consumer, or not
LinkedTransferQueue<Task> q = new LinkedTransferQueue<>();

q.put(task);                   // never blocks — behaves like an unbounded queue
q.transfer(task);              // ⭐ BLOCKS until a consumer receives it
q.tryTransfer(task);           // hands off only if a consumer is already waiting
q.tryTransfer(task, 1, SECONDS);
q.hasWaitingConsumer();        // is anyone ready to take right now?
```

| | `SynchronousQueue` | `LinkedTransferQueue` | `LinkedBlockingQueue` |
|---|---|---|---|
| Capacity | Zero | Unbounded | Optionally bounded |
| Producer can buffer | ❌ Never | ✅ via `put` | ✅ |
| Producer can wait for handoff | ✅ Always | ✅ via `transfer` | ❌ |
| Used by | `newCachedThreadPool` | High-performance messaging | `newFixedThreadPool` |

> [!TIP]
> **`LinkedTransferQueue` lets the producer choose per message** whether to buffer or to wait for delivery — useful when some messages are fire-and-forget and others need confirmation that a consumer has actually picked them up. It is the most capable of the three, and naming it is an easy way to show you have read beyond the two queues everyone mentions.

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

### 6.5 The ABA Problem and Atomic Field Updaters

#### ABA — When CAS Is Not Enough

```
Thread 1: reads value A, is descheduled before its CAS
Thread 2: changes A → B
Thread 2: changes B → A
Thread 1: resumes, CAS(A → C) SUCCEEDS — the value matches!

The value is unchanged, but the world is not. For a plain counter this
is harmless; for a reference (a stack head, a node pointer), the object
at A may have been freed, recycled, or moved in the meantime.
```

```java
// ✅ AtomicStampedReference adds a version number to the reference
AtomicStampedReference<Node> head = new AtomicStampedReference<>(node, 0);

int[] stampHolder = new int[1];
Node current = head.get(stampHolder);
int stamp = stampHolder[0];
head.compareAndSet(current, newNode, stamp, stamp + 1);   // ⭐ value AND stamp must match

// AtomicMarkableReference — a single boolean flag instead of a counter
AtomicMarkableReference<Node> marked = new AtomicMarkableReference<>(node, false);
```

> [!IMPORTANT]
> **ABA is only a problem when the *identity* or *history* of the value matters, not merely its current value.** An `AtomicInteger` counter is unaffected — you want the current number, and how it got there is irrelevant. Lock-free stacks, queues and memory-reclamation schemes are where ABA bites, because reusing a node address makes stale pointers look valid. Knowing when ABA does *not* matter is as valuable as knowing when it does.

#### The Full Atomic Family

```java
AtomicInteger / AtomicLong / AtomicBoolean         // single primitives
AtomicReference<T>                                 // a single object reference
AtomicIntegerArray / AtomicLongArray / AtomicReferenceArray   // per-element atomicity
AtomicStampedReference<T> / AtomicMarkableReference<T>        // ABA-resistant
LongAdder / DoubleAdder                            // high-contention counters
LongAccumulator / DoubleAccumulator                // high-contention custom reductions
AtomicIntegerFieldUpdater / AtomicReferenceFieldUpdater       // atomic ops on volatile fields
```

```java
// Field updaters — atomicity WITHOUT an AtomicInteger object per instance
public class Connection {
    private volatile int status;                   // ⭐ must be volatile and non-private-final
    private static final AtomicIntegerFieldUpdater<Connection> STATUS =
            AtomicIntegerFieldUpdater.newUpdater(Connection.class, "status");

    public boolean open() { return STATUS.compareAndSet(this, CLOSED, OPEN); }
}
```

> [!NOTE]
> **Field updaters exist to save memory when you have millions of instances.** An `AtomicInteger` field costs an extra object (16 bytes) plus a reference per instance; a field updater is one static object for the whole class, operating directly on a `volatile int`. The JDK uses this pattern internally in `ConcurrentHashMap` and `CompletableFuture`. It is a niche optimisation, but naming it demonstrates that you have read the source.

#### `LongAdder` vs `AtomicLong`

```
AtomicLong under heavy contention:          LongAdder:
  all threads CAS the SAME cell               threads CAS DIFFERENT cells
                                              
    T1 ─┐                                     T1 ──► [cell 0]
    T2 ─┼─► [value]  ← constant CAS           T2 ──► [cell 1]   ← no contention
    T3 ─┤     failures and retries            T3 ──► [cell 2]
    T4 ─┘                                     T4 ──► [cell 3]
                                              
  sum() = value  (always current)             sum() = base + Σ cells  (a snapshot)
```

| | `AtomicLong` | `LongAdder` |
|---|---|---|
| Low contention | ✅ Slightly faster | Comparable |
| High contention | ❌ CAS retry storm | ✅ **Dramatically faster** |
| Exact value during concurrent updates | ✅ | ⚠️ `sum()` is a weak snapshot |
| Memory | One long | One cell per contending thread (padded to avoid false sharing) |
| Supports `compareAndSet` | ✅ | ❌ |

> [!TIP]
> **Use `LongAdder` for write-heavy counters you read rarely** — request counts, metrics, hit/miss tallies. Use `AtomicLong` when you need the exact current value on every read, or when you need CAS semantics (such as generating unique sequence numbers). The cells are padded with `@Contended` to avoid **false sharing**, where two variables on the same 64-byte cache line cause cores to invalidate each other's caches — a good term to drop if the conversation goes deeper.

---
### 6.6 Virtual Threads — Where This Is All Heading (Java 21)

Service-based interviews are overwhelmingly on Java 8, 11 and 17, so this will not be the core of any question. But being able to say *what changes and why* marks you as someone who follows the platform.

```java
// Platform thread — a 1:1 wrapper over an OS thread, ~1MB stack
Thread platform = new Thread(task);

// Virtual thread — scheduled by the JVM onto a small pool of carrier threads
Thread virtual = Thread.ofVirtual().start(task);

// An executor that creates one virtual thread PER TASK — and that is fine
try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) ex.submit(task);    // a million threads. Really.
}
```

```
Platform threads                    Virtual threads
  Thread ──► OS thread (1:1)          many Threads ──► few carrier threads (M:N)
  ~1MB stack, kernel-scheduled        ~a few hundred bytes, JVM-scheduled
  ~10,000 is a lot                    millions are routine
  Blocking WASTES an OS thread        Blocking UNMOUNTS from the carrier,
                                      freeing it for other virtual threads
```

| | Platform threads | Virtual threads |
|---|---|---|
| Cost to create | ~1MB, ~100µs | Bytes, ~1µs |
| Practical maximum | Thousands | Millions |
| On blocking I/O | The OS thread is idle and wasted | Unmounts; the carrier runs other work |
| Pooling | **Essential** | **Unnecessary — an anti-pattern** |
| Best for | CPU-bound work | I/O-bound work |

> [!IMPORTANT]
> **Virtual threads make thread-per-request viable again.** The entire reason for `CompletableFuture` chains and reactive programming was that blocking wasted a scarce OS thread; when blocking is nearly free, you can write straightforward sequential code and still handle a million concurrent requests. The key consequence to state: **do not pool virtual threads** — they are cheap enough to create per task, and pooling them reintroduces the very limit they remove.

> [!CAUTION]
> **`synchronized` blocks *pinned* a virtual thread to its carrier in Java 21** — a virtual thread blocking inside a `synchronized` block could not unmount, so it held an OS thread hostage and could starve the carrier pool. The guidance for Java 21 was to prefer `ReentrantLock` in code that runs on virtual threads. JDK 24 removed most pinning, but on Java 21 it is a real consideration, and knowing this specific limitation is far more impressive than a generic "virtual threads are lightweight".

> [!TIP]
> **The one-sentence version for an interview**: *"Virtual threads are JVM-scheduled threads that unmount from their OS carrier when they block, so blocking I/O no longer consumes a scarce resource — which means thread-per-request scales again, and thread pools become unnecessary for I/O-bound work."* Then add that most production systems are still on 8, 11 or 17, so the pool-based techniques in this chapter remain what you actually write today.

---

### 6.7 `invokeAll` and `invokeAny` — Bulk Task Submission

Two `ExecutorService` methods that rarely appear in tutorials but answer real problems cleanly.

```java
List<Callable<Patient>> tasks = ids.stream()
        .map(id -> (Callable<Patient>) () -> repo.find(id))
        .collect(Collectors.toList());

// invokeAll — submits everything, BLOCKS until ALL complete
List<Future<Patient>> results = pool.invokeAll(tasks);
for (Future<Patient> f : results) {
    Patient p = f.get();            // ⭐ guaranteed complete — get() will not block
}

// With a timeout — unfinished tasks are CANCELLED
List<Future<Patient>> bounded = pool.invokeAll(tasks, 5, TimeUnit.SECONDS);

// invokeAny — returns the FIRST successful result, cancels the rest
Patient fastest = pool.invokeAny(tasks);
```

| Method | Returns | Blocks until |
|--------|---------|-------------|
| `invokeAll(tasks)` | A `Future` per task, all complete | **Every** task finishes |
| `invokeAll(tasks, t, u)` | Same; unfinished ones are cancelled | All finish, or the timeout |
| `invokeAny(tasks)` | One result | The **first** success |
| `invokeAny(tasks, t, u)` | One result | First success, or `TimeoutException` |

> [!IMPORTANT]
> **`invokeAll` returns only once every task is done**, so the `Future.get()` calls that follow never block — a much simpler pattern than submitting in a loop and collecting futures yourself. Note the subtlety: if a task throws, `invokeAll` still returns normally; the exception surfaces from that task's `get()` as an `ExecutionException`. It does not fail fast.

> [!TIP]
> **`invokeAny` is the "hedged request" pattern** — query three replicas, take whichever answers first, cancel the others. It is also the answer to "how would you query several data sources and use the fastest?" Be aware that the cancellation caveat from Mistake 10 applies: the losing tasks are *interrupted*, not killed, so they may keep running unless they cooperate.

```java
// ⚠️ invokeAll on an unbounded task list submits ALL of them at once
List<Future<X>> all = pool.invokeAll(millionTasks);   // a million queued tasks → memory
// ✅ Chunk it
for (List<Callable<X>> chunk : Lists.partition(millionTasks, 1000)) {
    process(pool.invokeAll(chunk));
}
```

> [!NOTE]
> **`invokeAll` submits every task before waiting**, so a very large list floods the queue in one go — the bounded-queue rejection policy from §1.7 will start firing. Chunking keeps the backlog bounded and gives you natural progress checkpoints.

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

### 7.2 `ThreadLocal` Internals, `InheritableThreadLocal` and MDC

#### Where the Value Actually Lives

The common mental model — "the `ThreadLocal` object holds a map from thread to value" — is backwards, and the real structure explains the leak.

```
                 ┌──────────────────────────────────────────┐
   Thread A ─────► ThreadLocalMap                            │
                 │   key: WeakReference<ThreadLocal>  ⭐ WEAK │
                 │   value: your object               ⭐ STRONG│
                 └──────────────────────────────────────────┘

   Each THREAD owns a map. The ThreadLocal object is only the KEY.
   The key is a weak reference; the VALUE is a strong one.
```

> [!CAUTION]
> **This asymmetry is the leak.** When the `ThreadLocal` variable itself becomes unreachable, the weak key is cleared — but the **value remains strongly referenced** by the thread's map. In a thread pool the thread never dies, so the value never becomes collectable. You get an entry whose key is `null` and whose value is retained forever. `ThreadLocal` does clean stale entries opportunistically on `get`/`set`, but only for the slots it happens to touch, so the cleanup is not guaranteed.

```java
// ❌ Leaks in any pooled thread — and leaks DATA ACROSS USERS
private static final ThreadLocal<UserContext> CONTEXT = new ThreadLocal<>();

public void handle(Request r) {
    CONTEXT.set(new UserContext(r.getUserId()));
    process();
    // no remove() → the next request on this pooled thread sees the PREVIOUS user
}

// ✅ Always remove in finally
public void handle(Request r) {
    CONTEXT.set(new UserContext(r.getUserId()));
    try {
        process();
    } finally {
        CONTEXT.remove();                       // ⭐ non-negotiable in a pool
    }
}
```

> [!IMPORTANT]
> **In a healthcare system, a `ThreadLocal` leak is a data-leak, not just a memory leak.** Request A sets the patient context, finishes without removing it, and request B — a different clinician, a different patient — reuses that pooled thread and inherits the stale context. This is exactly the class of bug that makes `ThreadLocal` cleanup a security requirement rather than a tidiness concern. Frameworks handle it with a filter: Spring Security's `SecurityContextHolderFilter` (`SecurityContextPersistenceFilter` before Spring Security 6) clears the context in a `finally` block for precisely this reason.

#### `InheritableThreadLocal`

```java
InheritableThreadLocal<String> traceId = new InheritableThreadLocal<>();
traceId.set("req-123");

new Thread(() -> System.out.println(traceId.get())).start();   // "req-123" ✅ inherited
```

> [!CAUTION]
> **Inheritance happens at thread *creation*, not at task *submission*.** In a thread pool the workers were created once, at pool startup — long before your request existed — so an `InheritableThreadLocal` set during a request is **not** visible to pool threads. Values are copied when `new Thread()` runs, and never again. This is why naive context propagation into an `@Async` method silently loses the value, and why the fix is an explicit `TaskDecorator` that copies the context at submission time.

```java
// ✅ Propagating context into a Spring @Async pool
executor.setTaskDecorator(runnable -> {
    Map<String, String> contextMap = MDC.getCopyOfContextMap();   // capture on the CALLER
    RequestAttributes attrs = RequestContextHolder.getRequestAttributes();
    return () -> {
        try {
            if (contextMap != null) MDC.setContextMap(contextMap); // restore on the WORKER
            RequestContextHolder.setRequestAttributes(attrs);
            runnable.run();
        } finally {
            MDC.clear();                                          // ⭐ and clean up
            RequestContextHolder.resetRequestAttributes();
        }
    };
});
```

#### MDC — The Practical Use of `ThreadLocal`

```java
// In a servlet filter
MDC.put("traceId", UUID.randomUUID().toString());
MDC.put("userId", currentUser.getId());
try {
    chain.doFilter(req, res);
} finally {
    MDC.clear();                                // ⭐ ThreadLocal cleanup again
}
```
```
# logback pattern — every log line now carries the trace id automatically
%d{ISO8601} [%thread] %-5level [traceId=%X{traceId}] %logger{36} - %msg%n
```

> [!TIP]
> **MDC (Mapped Diagnostic Context) is `ThreadLocal` put to its best use** — it lets every log line from a request carry the same trace id without threading a parameter through every method. When asked "where have you used `ThreadLocal`?", MDC-based request tracing is a far better answer than a contrived example, and it leads naturally into distributed tracing (Sleuth/Zipkin) on Day 18.

| Legitimate `ThreadLocal` uses | Why |
|------------------------------|-----|
| Logging context (MDC) | Per-request metadata, cleared by a filter |
| Security context | The current principal, cleared by a filter |
| Transaction/connection binding | Spring's `TransactionSynchronizationManager` |
| Confining a non-thread-safe object | `SimpleDateFormat`, `Random` (pre-`ThreadLocalRandom`) |

> [!NOTE]
> **`ThreadLocalRandom.current()` is the modern replacement for a shared `Random`.** A shared `Random` has a single atomic seed, so concurrent `nextInt()` calls contend on CAS; `ThreadLocalRandom` gives each thread its own seed with no contention at all. Never pass a `ThreadLocalRandom` reference between threads — always call `.current()` where you use it.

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

### 8.2 Work Stealing, `ForkJoinPool` and Parallel Streams

#### How Work Stealing Differs From a Normal Pool

```
ThreadPoolExecutor — ONE shared queue, every thread contends on it:

        ┌──────── shared queue ────────┐
        │ T1 T2 T3 T4 T5 T6 T7 T8 ...  │
        └───┬────┬────┬────┬───────────┘
          W1   W2   W3   W4          ← all four contend for the head

ForkJoinPool — one deque PER worker, plus stealing:

  W1: [A1][A2][A3] ← pushes/pops its OWN tail (LIFO — cache-warm)
  W2: [B1][B2]
  W3: []  ← idle! Steals from the HEAD of another worker's deque (FIFO)
           ▲
           └── takes B1 from W2. Head-vs-tail access means the owner and
               the thief rarely touch the same slot — minimal contention.
```

| | `ThreadPoolExecutor` | `ForkJoinPool` |
|---|---|---|
| Queues | One shared | One deque per worker |
| Idle workers | Wait | **Steal** from busy workers |
| Own tasks taken | — | LIFO (recently pushed = cache-hot) |
| Stolen tasks taken | — | FIFO (oldest = likely the biggest subtree) |
| Best for | Independent, blocking tasks | Recursive divide-and-conquer |

> [!IMPORTANT]
> **LIFO for yourself, FIFO for thieves — and both choices are deliberate.** A worker takes its own most recent task because that data is still in cache. A thief takes the *oldest* task from another deque because, in a divide-and-conquer tree, older tasks sit higher up and represent larger chunks of work — so one steal buys a lot of work and the theft cost is amortised.

```java
// The RecursiveTask shape
class SumTask extends RecursiveTask<Long> {
    private static final int THRESHOLD = 10_000;      // ⭐ tuning this is the whole game
    private final long[] array; private final int lo, hi;

    protected Long compute() {
        if (hi - lo <= THRESHOLD) {                   // small enough → do it directly
            long sum = 0;
            for (int i = lo; i < hi; i++) sum += array[i];
            return sum;
        }
        int mid = (lo + hi) >>> 1;
        SumTask left  = new SumTask(array, lo, mid);
        SumTask right = new SumTask(array, mid, hi);
        left.fork();                                  // ⭐ push left onto MY deque
        long rightResult = right.compute();           // ⭐ compute right on THIS thread
        return left.join() + rightResult;             // then join
    }
}
```

> [!CAUTION]
> **`left.fork(); right.fork(); return left.join() + right.join();` is the inefficient form.** Forking both halves and then joining both leaves the current thread idle while it waits. The idiom above — fork one, compute the other yourself, then join — keeps the current thread busy and halves the queue traffic. This is a specific, checkable detail that interviewers who know fork/join will listen for.

#### Parallel Streams — When They Help and When They Hurt

```java
list.parallelStream().filter(...).map(...).collect(toList());
```

| Use a parallel stream when | Avoid it when |
|---------------------------|---------------|
| The data set is large (roughly 10,000+ elements) | The collection is small — splitting costs more than it saves |
| Each element's work is CPU-bound and independent | The work **blocks** on I/O |
| The source splits cheaply (`ArrayList`, arrays, `IntStream.range`) | The source splits poorly (`LinkedList`, `Iterator`-based streams) |
| The operations are stateless and side-effect-free | You need encounter order, or the lambda mutates shared state |
| You are not already inside a parallel context | Inside a web request thread that is already one of many |

> [!CAUTION]
> **`parallelStream()` uses `ForkJoinPool.commonPool()` — the same shared, tiny pool as `CompletableFuture`'s defaults.** One blocking parallel stream can stall every other parallel operation in the JVM. In a web application this is doubly wrong: the container already runs your request on one of 200 threads, so parallelising *within* a request steals cores from other requests rather than adding throughput. The honest answer to "do you use parallel streams?" is usually *"rarely, and never for I/O — the server is already parallel at the request level."*

```java
// The workaround for running a parallel stream on your OWN pool
ForkJoinPool custom = new ForkJoinPool(4);
List<Result> results = custom.submit(() ->
        data.parallelStream().map(this::compute).collect(toList())).get();
custom.shutdown();
```

> [!NOTE]
> **That workaround relies on an implementation detail**: a parallel stream started *inside* a `ForkJoinPool` task uses that pool rather than the common one. It works and is widely used, but it is not specified in the API contract. Mentioning both the technique and the caveat is exactly the kind of nuance that reads as real experience.

---

### 8.3 Choosing a Concurrency Model — The Decision Guide

By now you have five ways to do concurrent work. This section is the map that tells an interviewer you can choose between them rather than just use them.

```
Do you need a RESULT back from the task?
│
├─ NO ──► Is it fire-and-forget?
│         ├─ In Spring ──────────────────────► @Async void method
│         └─ Plain Java ─────────────────────► executor.execute(runnable)
│
└─ YES ─► Is it ONE independent task?
          ├─ YES ──► Do you need to compose or chain it?
          │          ├─ NO ─────────────────► Future via executor.submit()
          │          └─ YES ────────────────► CompletableFuture   ⭐
          │
          └─ NO (many tasks) ──► Are they INDEPENDENT of each other?
                     ├─ YES ──► Is the work CPU-bound?
                     │          ├─ YES ─────► parallelStream()  (small data, no I/O)
                     │          └─ NO ──────► CompletableFuture.allOf + a dedicated pool ⭐
                     └─ NO (recursive split) ► ForkJoinPool / RecursiveTask
```

| Model | Use it for | Avoid it for |
|-------|-----------|--------------|
| `executor.execute` | Fire-and-forget background work | Anything whose result or failure you need |
| `Future` | A single result you will block on soon | Chaining, combining, callbacks |
| **`CompletableFuture`** | Composing async steps, parallel fan-out, timeouts, fallbacks | Simple fire-and-forget (over-engineered) |
| `parallelStream` | Large, CPU-bound, side-effect-free collection processing | **Any I/O**, small collections, inside a request thread |
| `ForkJoinPool` | Recursive divide-and-conquer over in-memory data | Blocking tasks of any kind |
| `@Async` | Spring-managed background work | Anything needing the caller's transaction |

> [!IMPORTANT]
> **The question that decides most of these is "does this task block?"** Blocking work needs a pool sized by the I/O formula (§1.7) and must be kept off `ForkJoinPool.commonPool()`. Non-blocking CPU work belongs on a pool sized to core count, where fork/join and parallel streams shine. Getting that one distinction right avoids the majority of real-world concurrency mistakes — and it is the through-line of this entire day.

#### What About Reactive?

```java
// Spring WebFlux — an entirely different model, worth one paragraph
Mono<Patient> patient = patientRepo.findById(id);          // nothing runs yet
Flux<Admission> admissions = admissionRepo.findByPatient(id);

return patient.zipWith(admissions.collectList(), PatientChart::new)
              .timeout(Duration.ofSeconds(3))
              .onErrorResume(ex -> Mono.just(PatientChart.EMPTY));
```

| | `CompletableFuture` | Reactive (`Mono`/`Flux`) |
|---|---|---|
| Values | Exactly one | Zero, one, or **many** (a stream) |
| Execution | **Eager** — starts immediately | **Lazy** — nothing runs until subscription |
| Backpressure | ❌ None | ✅ Built in — the consumer signals demand |
| Cancellation | ⚠️ Weak (§ Mistake 10) | ✅ Propagates through the chain |
| Learning curve | Moderate | Steep — and it infects the whole stack |
| Requires | Nothing special | A fully non-blocking stack (R2DBC, WebClient) |

> [!CAUTION]
> **Reactive is all-or-nothing.** A single blocking JDBC call inside a WebFlux handler blocks an event-loop thread — of which there are only a handful — and collapses throughput far below what plain Spring MVC would deliver. You cannot adopt it partially. Unless your entire data access layer is non-blocking (R2DBC rather than JDBC), the honest engineering answer is to stay on Spring MVC with `CompletableFuture` for fan-out, which is what the overwhelming majority of service-based-company projects do.

> [!TIP]
> **The answer to "have you used reactive programming?" if you haven't**: *"Not in production — our data access is JDBC/JPA, and reactive only pays off with a fully non-blocking stack. We used `CompletableFuture` for parallel fan-out within a request instead, which gave us the concurrency benefit without rewriting the persistence layer."* That is honest, shows you understand the trade-off, and is a far better answer than either bluffing or a flat "no".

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
    context.set(new UserContext("Amit"));
    processRequest();
    // Missing context.remove()! → Next task on this thread sees "Amit"
});

// ✅ CORRECT — always remove in finally
pool.submit(() -> {
    context.set(new UserContext("Amit"));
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

### Mistake 9: Blocking Inside a `ForkJoinPool` or the Common Pool

```java
// ❌ Blocking I/O on the common pool — starves every parallel stream in the JVM
CompletableFuture.supplyAsync(() -> jdbcTemplate.queryForObject(sql, Long.class))
                 .thenAccept(this::handle);

// ❌ Same problem via a parallel stream
ids.parallelStream().map(id -> restTemplate.getForObject(url + id, Dto.class))
                    .collect(toList());

// ✅ Use a dedicated pool sized for blocking work
CompletableFuture.supplyAsync(() -> jdbcTemplate.queryForObject(sql, Long.class), ioPool);
```
`ForkJoinPool.commonPool()` is sized at `availableProcessors() - 1` and is shared by every parallel stream and every default-executor `CompletableFuture` in the JVM. On a 4-core container that is three threads. Three concurrent blocking calls consume all of them, and every other parallel operation in the application stalls behind work that is doing nothing but waiting. Fork/join is designed for short, CPU-bound, non-blocking tasks; blocking work belongs in a pool sized by the I/O formula in §1.7.

---

### Mistake 10: Assuming `Future.cancel(true)` Stops the Work

```java
Future<Report> f = pool.submit(() -> generateReport());
if (!done) f.cancel(true);          // ⚠️ only INTERRUPTS — it does not kill anything
```
`cancel(true)` sets the interrupt flag on the executing thread. If the task never checks `isInterrupted()` and never calls an interruptible blocking method, **it runs to completion regardless** — still consuming a pool thread, still hitting the database, still writing its output. `CompletableFuture.cancel()` is weaker still: it has no reference to the executing thread at all, so it simply completes the future exceptionally while the underlying work continues untouched. Real cancellation requires cooperation: check `Thread.currentThread().isInterrupted()` in your loops, and set timeouts on the underlying client (HTTP read timeout, JDBC `setQueryTimeout`) so the blocking call itself gives up.

---

### 9.5 Concurrency Scenario Workshop

The scenario questions that come up most often, with the reasoning that earns the marks.

#### Scenario 1 — "Call three services and combine the results"

```java
CompletableFuture<A> a = CompletableFuture.supplyAsync(() -> svcA.get(), ioPool);
CompletableFuture<B> b = CompletableFuture.supplyAsync(() -> svcB.get(), ioPool);
CompletableFuture<C> c = CompletableFuture.supplyAsync(() -> svcC.get(), ioPool);

Combined result = a.thenCombine(b, Pair::new)
                   .thenCombine(c, (pair, cv) -> new Combined(pair.a, pair.b, cv))
                   .orTimeout(3, TimeUnit.SECONDS)
                   .join();
```
**The points to make**: total latency becomes the **max** of the three, not the sum; a dedicated I/O pool keeps the common pool free; and a timeout bounds the worst case.

#### Scenario 2 — "Limit concurrent calls to a rate-limited third-party API"

```java
private final Semaphore permits = new Semaphore(5);      // at most 5 concurrent calls

public Response call(Request r) throws InterruptedException {
    if (!permits.tryAcquire(2, TimeUnit.SECONDS))        // ⭐ bounded wait, not forever
        throw new ServiceBusyException("Rate limit queue full");
    try {
        return client.send(r);
    } finally {
        permits.release();                                // ⭐ finally is mandatory
    }
}
```
**The points to make**: `Semaphore` is the right tool for *resource limiting* (as opposed to mutual exclusion); `tryAcquire` with a timeout prevents unbounded queueing; and `release()` in `finally` prevents permanently leaking permits on an exception.

#### Scenario 3 — "Wait for N parallel initialisations before serving traffic"

```java
CountDownLatch ready = new CountDownLatch(3);

pool.submit(() -> { loadCache();     ready.countDown(); });
pool.submit(() -> { warmConnections(); ready.countDown(); });
pool.submit(() -> { loadConfig();    ready.countDown(); });

if (!ready.await(30, TimeUnit.SECONDS))
    throw new IllegalStateException("Startup did not complete in 30s");
```

> [!CAUTION]
> **Put `countDown()` in a `finally` block.** If an initialisation task throws, the latch never reaches zero and `await()` blocks for the full timeout — or forever, if you used the no-argument `await()`. Always `try { work(); } finally { latch.countDown(); }`, and always use the timed `await`.

#### Scenario 4 — "Process a large file without loading it into memory"

```java
BlockingQueue<String> lines = new ArrayBlockingQueue<>(1000);   // ⭐ BOUNDED = backpressure
ExecutorService consumers = Executors.newFixedThreadPool(4);

// Consumers
for (int i = 0; i < 4; i++) consumers.submit(() -> {
    while (true) {
        String line = lines.take();
        if (line == POISON) break;                  // Day 6 §8.6
        process(line);
    }
    return null;
});

// Producer — blocks when the queue is full, so reading is paced by processing
try (BufferedReader r = Files.newBufferedReader(path)) {
    String line;
    while ((line = r.readLine()) != null) lines.put(line);
    for (int i = 0; i < 4; i++) lines.put(POISON);
}
```
**The point to make**: the **bounded** queue is what makes this work — the producer blocks on `put()` when consumers fall behind, so memory stays constant regardless of file size.

#### Scenario 5 — "Retry a flaky call without blocking a thread"

```java
public CompletableFuture<Response> callWithRetry(Request r, int attemptsLeft) {
    return CompletableFuture
        .supplyAsync(() -> client.send(r), ioPool)
        .handle((resp, ex) -> {
            if (ex == null) return CompletableFuture.completedFuture(resp);
            if (attemptsLeft <= 1) return CompletableFuture.<Response>failedFuture(ex);
            // ⭐ schedule the retry — no thread sleeps
            CompletableFuture<Response> next = new CompletableFuture<>();
            scheduler.schedule(() -> callWithRetry(r, attemptsLeft - 1)
                                        .whenComplete((v, e2) ->
                                            { if (e2 != null) next.completeExceptionally(e2);
                                              else next.complete(v); }),
                               backoffMillis(attemptsLeft), TimeUnit.MILLISECONDS);
            return next;
        })
        .thenCompose(Function.identity());          // ⭐ flatten CF<CF<T>>
}
```
**The point to make**: the naive retry (`Thread.sleep()` in a loop) **occupies a pool thread for the entire backoff**, so ten retrying tasks with a 2-second backoff block ten threads doing nothing. Scheduling the retry keeps the pool free. Contrast this with the blocking version from Day 3 §3.7 — same policy, very different resource cost.

> [!TIP]
> **The template for every one of these**: name the requirement (parallel fan-out / resource limiting / coordination / backpressure / non-blocking retry), name the tool, then state the failure mode you are guarding against. Interviewers score the third part most highly, because it is the part that cannot be memorised from an API listing.

---
## 10. Interview Questions & Answers

### Category A: ExecutorService & Thread Pools (10 Questions)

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

**Answer**: "In the Healthcare project, Spring Boot's Tomcat uses a thread pool of 200 threads for HTTP requests. For async operations, I configured a `ThreadPoolTaskExecutor` with core=10, max=20, queue=100 for `@Async` methods. For calling the DocuSign API, I guarded the call with a `Semaphore(10)`, so even when all 20 async threads are busy, at most 10 calls are in flight at once."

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

### Category B: CompletableFuture (10 Questions)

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

### Category C: Locks & Synchronizers (10 Questions)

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

**Answer**: `LongAdder` distributes the count across multiple cells (one of the "striped" counters built on `Striped64`). Under high contention, threads update different cells (less CAS failures). `sum()` aggregates all cells. `AtomicLong` has all threads CAS on a single value — high contention. `LongAdder` has much higher throughput under heavy contention, at the cost of more memory and a `sum()` that is not an atomic snapshot. `ConcurrentHashMap` uses the same technique for its size counter.

---

**Q35 🟡: What is `ThreadLocal`?**

**Answer**: Provides thread-local variables — each thread gets its own independent copy. No synchronization needed. Use for per-thread context (user session, SimpleDateFormat, transaction context). **Must call `remove()` in thread pools** to prevent memory leaks and stale data.

---

**Q36 🟡: What is `ForkJoinPool`?**

**Answer**: A thread pool designed for divide-and-conquer parallelism. Tasks are split into subtasks recursively (`fork()`), computed, and merged (`join()`). Uses **work-stealing** — idle threads steal tasks from busy threads' deques. Used by parallel streams, CompletableFuture, and `Arrays.parallelSort()`.

---

**Q37 🟡: What is work-stealing?**

**Answer**: In ForkJoinPool, each thread has its own double-ended queue (deque) of tasks. When a thread finishes its tasks, it **steals** the *oldest* task from the opposite end of another thread's deque (owners work LIFO, thieves take FIFO). This ensures all threads stay busy even when task sizes are uneven — better CPU utilization.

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

**Answer**: First clarify which limit is meant, because they are different problems:

**1. Concurrency limit** ("at most 10 calls *at the same time*") — use `Semaphore`:
```java
Semaphore permits = new Semaphore(10);
permits.acquire();   // Blocks if 10 calls are already in progress
try { callExternalAPI(); }
finally { permits.release(); }
```

**2. Rate limit** ("at most 10 calls *per second*") — a semaphore alone is not enough: if each call takes 50ms, 10 permits still allow 200 calls per second. Use a **token bucket**: calls take a permit and never return it, and a `ScheduledExecutorService` refills the permits every second. In production, use Resilience4j's `RateLimiter` or Bucket4j instead of writing your own.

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

### Category E: Scenario Questions (20 Questions)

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

**Answer**: **Thread starvation** — the program hangs. (It is not a deadlock: no thread is waiting for a lock in a cycle.) The pool has 2 threads. `f1` and `f2` each take one thread and sleep forever. `f3` is in the queue — but no thread will ever pick it up. `f3.get()` blocks forever.

---

**Q49 🟡: Predict the output — cancelling a CompletableFuture:**
```java
CompletableFuture<Integer> cf = CompletableFuture.supplyAsync(() -> {
    try { Thread.sleep(300); }
    catch (InterruptedException e) { System.out.println("interrupted"); }
    System.out.println("task finished");
    return 1;
});
Thread.sleep(100);
System.out.println(cf.cancel(true));
try { cf.join(); }
catch (CancellationException e) { System.out.println("cancelled"); }
Thread.sleep(500);
```

**Answer**: `true`, `cancelled`, `task finished`. "interrupted" is never printed.

`cancel(true)` only marks the **future** as cancelled. Unlike `FutureTask`, it does NOT interrupt the running thread; the boolean argument has no effect. The task runs to the end and its result is thrown away. Dependent stages complete with a `CompletionException` whose cause is the `CancellationException`. To really stop the work, use timeouts in the underlying client.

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

**Answer**: (1) Tomcat thread pool for HTTP requests (default 200). (2) `@Async` uses a `TaskExecutor` bean (Boot auto-configures a `ThreadPoolTaskExecutor` with 8 core threads and an unbounded queue; plain Spring falls back to `SimpleAsyncTaskExecutor`, which creates a new thread per task). (3) `@Scheduled` uses `TaskScheduler`. In the Healthcare project, I configured `ThreadPoolTaskExecutor` with core=10, max=20 for async operations like DocuSign integration.

---

**Q55 🟡: What is `RecursiveTask` vs `RecursiveAction`?**

**Answer**: Both are `ForkJoinTask` subclasses. `RecursiveTask<V>` returns a result (override `compute()` returning V). `RecursiveAction` has no return (override `compute()` returning void). Use `RecursiveTask` for computing values (sum, max), `RecursiveAction` for side effects (sorting in-place).

---

**Q56 🟡: What happens to exceptions in `allOf()`?**

**Answer**: `allOf()` completes when all futures complete — successfully or exceptionally. If any future fails, `allOf().join()` throws `CompletionException` wrapping **one** of the exceptions — not necessarily the one that happened first. To get all exceptions, check each future individually after `allOf` completes.

---

**Q57 🔴: Why does `ConcurrentHashMap` not use `ReentrantLock` in Java 8?**

**Answer**: Java 8 ConcurrentHashMap uses `synchronized` on the first node of each bucket instead of ReentrantLock. Reasons: (1) `synchronized` was heavily optimized in Java 6+ (thin locks, adaptive spinning, lock coarsening) — now as fast as ReentrantLock for uncontended cases. (2) Each ReentrantLock object costs ~32 bytes — with millions of buckets, that's significant memory overhead. (3) `synchronized` is simpler — no explicit unlock needed.

---

**Q58 🟡: Predict the output — `completedFuture()` and immutability of stages:**
```java
CompletableFuture<Integer> f1 = CompletableFuture.completedFuture(10);
CompletableFuture<Integer> f2 = f1.thenApply(x -> x * 2);
CompletableFuture<Integer> f3 = f2.thenCombine(
    CompletableFuture.completedFuture(5), Integer::sum);

System.out.println(f1.join() + " " + f2.join() + " " + f3.join());
```

**Answer**: `10 20 25`. Every stage returns a **new** future; `thenApply` does not modify `f1`.

`completedFuture(value)` creates a future that is already done. It is useful when a method must return a `CompletableFuture` but already has the result (a cache hit, for example), and it avoids an unnecessary async call.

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

**Q61 🔴: Predict the output — exceptions in a CompletableFuture chain:**
```java
String r = CompletableFuture.<String>supplyAsync(() -> {
        throw new IllegalStateException("boom");
    })
    .thenApply(v -> { System.out.println("apply"); return v.toUpperCase(); })
    .exceptionally(e -> e.getClass().getSimpleName()
                        + " / " + e.getCause().getClass().getSimpleName())
    .thenApply(v -> "[" + v + "]")
    .join();
System.out.println(r);
```

**Answer**: `[CompletionException / IllegalStateException]`. "apply" is never printed.

A failed stage makes every following `thenApply` **skip** until something handles the error. `exceptionally` turns the failure back into a normal value, so the last `thenApply` runs. The original exception arrives **wrapped** in a `CompletionException`, so use `e.getCause()` to inspect it.

---

**Q62 🟡: Predict the output — where did the exception go?**
```java
ExecutorService pool = Executors.newSingleThreadExecutor();
Future<?> future = pool.submit(() -> { throw new IllegalStateException("boom"); });
Thread.sleep(100);
System.out.println("still running, done=" + future.isDone());
try {
    future.get();
} catch (ExecutionException e) {
    System.out.println(e.getCause().getMessage());
}
pool.shutdown();
```

**Answer**: `still running, done=true`, then `boom`. No stack trace appears before `get()`.

`submit()` catches the exception and stores it in the `Future`. It surfaces only when `get()` is called, wrapped in an `ExecutionException`. If nobody calls `get()`, the failure is completely silent. `execute()` would have printed the stack trace straight away. Note that `isDone()` is `true` for failed tasks too.

---

**Q63 🔴: Predict the output — core, queue, max, reject:**
```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    1, 2, 60, TimeUnit.SECONDS, new ArrayBlockingQueue<>(1));
CountDownLatch gate = new CountDownLatch(1);

for (int i = 1; i <= 4; i++) {
    try {
        pool.execute(() -> {
            try { gate.await(); } catch (InterruptedException e) { }
        });
        System.out.println("accepted " + i);
    } catch (RejectedExecutionException e) {
        System.out.println("rejected " + i);
    }
}
System.out.println(pool.getPoolSize() + " " + pool.getQueue().size());
gate.countDown();
pool.shutdown();
```

**Answer**: `accepted 1`, `accepted 2`, `accepted 3`, `rejected 4`, then `2 1`.
- Task 1 → starts the core thread
- Task 2 → core is busy, so it goes into the **queue**
- Task 3 → the queue is full, so a second (max) thread starts
- Task 4 → queue full and max reached, so it is **rejected** (`AbortPolicy` is the default)

Remember the order: **core → queue → max → reject**. Task 3 actually runs *before* task 2.

---

**Q64 🟡: Predict the output — releasing a Semaphore too often:**
```java
Semaphore s = new Semaphore(2);
s.acquire();
s.release();
s.release();
System.out.println(s.availablePermits());
System.out.println(s.tryAcquire(3));
System.out.println(s.tryAcquire());
```

**Answer**: `3`, `true`, `false`.

The number in the constructor is only the **initial** count, not a maximum. A semaphore does not track who acquired what, so an extra `release()` silently creates a third permit and weakens your limit. The usual cause is calling `release()` in a `finally` block when `acquire()` never succeeded — so call `acquire()` **before** the `try`.

---

**Q65 🟡: Predict the output — AtomicInteger return values:**
```java
AtomicInteger n = new AtomicInteger(5);
System.out.println(n.getAndIncrement());
System.out.println(n.incrementAndGet());
System.out.println(n.compareAndSet(6, 10));
System.out.println(n.compareAndSet(7, 10));
System.out.println(n.getAndAdd(5) + " " + n.get());
```

**Answer**: `5`, `7`, `false`, `true`, `10 15`.

The method name tells you what is returned: `getAnd…` returns the **old** value (like `n++`), `…AndGet` returns the **new** one (like `++n`). The value is `7` when the first `compareAndSet(6, 10)` runs, so it fails and changes nothing; the second one matches and sets `10`.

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
> - [ ] Can trace the `ThreadPoolExecutor` submission flow and explain `CallerRunsPolicy`
> - [ ] Know why every `Executors` factory method is unbounded on one axis
> - [ ] Know `scheduleAtFixedRate` vs `scheduleWithFixedDelay`, and that a throw kills the schedule
> - [ ] Know which thread runs `thenApply` vs `thenApplyAsync`
> - [ ] Know why `commonPool()` must never be used for blocking work
> - [ ] Can explain `thenApply` vs `thenCompose` as map vs flatMap
> - [ ] Know the full shutdown protocol and that `cancel(true)` only interrupts
> - [ ] Can say that every lock is an AQS with a differently-interpreted `state`
> - [ ] Know the ABA problem and when `LongAdder` beats `AtomicLong`
> - [ ] Know the `ThreadLocal` leak, and that `@Async` runs outside the caller's transaction
> - [ ] Can choose between Future, CompletableFuture, parallelStream and ForkJoin

---

**Tomorrow (Day 8)**: Java 8 Features Part 1 — Lambda Expressions, Functional Interfaces (Predicate, Function, Consumer, Supplier), @FunctionalInterface, Method References (4 types), Stream API deep dive (intermediate + terminal operations, collectors, groupingBy, partitioningBy) 🚀
