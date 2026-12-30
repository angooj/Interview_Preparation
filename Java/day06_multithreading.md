# 📘 Day 6 — Multithreading (Thread Fundamentals, Synchronization & Inter-Thread Communication)

**Duration**: ~5 hours
**Goal**: Master Java multithreading from the ground up — thread creation, lifecycle, synchronization, and the classic problems (deadlock, producer-consumer). This is one of the MOST asked topics in experienced-level interviews.

---

## 📑 Table of Contents

1. [What is Multithreading?](#1-what-is-multithreading)
   - 1.1 Process vs Thread
   - 1.2 Why Multithreading?
   - 1.3 Multitasking vs Multithreading
   - 1.4 Concurrency vs Parallelism — and When Threads Do Not Help
   - 1.5 The Cost of a Context Switch
2. [Creating Threads](#2-creating-threads)
   - 2.1 Extending Thread Class
   - 2.2 Implementing Runnable Interface
   - 2.3 Thread vs Runnable — Which to Use?
   - 2.4 Lambda with Runnable (Java 8)
   - 2.5 Thread Naming, Uncaught Exceptions & ThreadGroup
3. [Thread Lifecycle (6 States)](#3-thread-lifecycle-6-states)
   - 3.1 State Diagram
   - 3.2 Each State Explained
   - 3.3 Thread.State Enum
   - 3.4 State Transitions — What Actually Triggers Each Move
4. [Thread Methods Deep Dive](#4-thread-methods-deep-dive)
   - 4.1 start() vs run()
   - 4.2 sleep()
   - 4.3 join()
   - 4.4 yield()
   - 4.5 Thread Priority
   - 4.6 Daemon Threads
   - 4.7 Thread Name & ID
   - 4.8 interrupt()
   - 4.9 Stopping a Thread Safely — The Interruption Protocol
5. [Synchronization](#5-synchronization)
   - 5.1 Race Condition — The Problem
   - 5.2 synchronized Method
   - 5.3 synchronized Block
   - 5.4 What is a Monitor (Intrinsic Lock)?
   - 5.5 Static Synchronization
   - 5.6 Reentrant Locking
   - 5.7 synchronized Internals — The Object Header and Lock Inflation
6. [volatile Keyword](#6-volatile-keyword)
   - 6.1 The Visibility Problem
   - 6.2 How volatile Solves It
   - 6.3 volatile vs synchronized
   - 6.4 The Java Memory Model — Happens-Before and Reordering
   - 6.5 Alternatives to Locking — Confinement, Immutability & Atomics
   - 6.6 Lock Granularity — and What Never to Synchronize On
   - 6.7 When volatile Alone Is Enough
7. [Deadlock, Livelock & Starvation](#7-deadlock-livelock--starvation)
   - 7.1 Deadlock (with Code + Diagram)
   - 7.2 How to Detect and Prevent Deadlock
   - 7.3 Livelock
   - 7.4 Starvation
   - 7.5 Reading a Thread Dump — Diagnosing a Hung Application
   - 7.6 Deadlock Prevention in Practice
8. [Inter-Thread Communication: wait/notify/notifyAll](#8-inter-thread-communication-waitnotifynotifyall)
   - 8.1 Why wait/notify?
   - 8.2 How wait/notify Works (Monitor Model)
   - 8.3 Producer-Consumer Pattern
   - 8.4 Spurious Wakeups
   - 8.5 Beyond wait/notify — Why It Is Legacy, and What Replaced It
   - 8.6 Producer-Consumer — Three Implementations Compared
   - 8.7 Thread-Safety Scenario Workshop
9. [Common Mistakes & Anti-Patterns (10)](#9-common-mistakes--anti-patterns)
10. [Interview Questions & Answers (65+)](#10-interview-questions--answers)

---

## 1. What is Multithreading?

### 1.1 Process vs Thread

| Feature | Process | Thread |
|---------|---------|--------|
| **Definition** | An independent program in execution | A lightweight sub-process within a process |
| **Memory** | Has its **own** memory space (heap, stack) | **Shares** the process's heap memory; has **own** stack |
| **Communication** | Inter-process communication (IPC) — sockets, pipes | Direct access to shared variables |
| **Creation cost** | Heavy (OS allocates separate memory) | Light (shares parent's memory) |
| **Crash impact** | One process crash doesn't affect others | One thread crash can take down the entire process |
| **Example** | Chrome browser (each tab is a process) | A web server handling multiple requests |

```
┌─────────────── Process (JVM) ──────────────┐
│                                             │
│   ┌──────────────── Heap ───────────────┐   │
│   │ Objects, class instances, arrays     │   │
│   │ SHARED by all threads               │   │
│   └─────────────────────────────────────┘   │
│                                             │
│   ┌─────────┐  ┌─────────┐  ┌─────────┐   │
│   │Thread 1 │  │Thread 2 │  │Thread 3 │   │
│   │┌───────┐│  │┌───────┐│  │┌───────┐│   │
│   ││ Stack ││  ││ Stack ││  ││ Stack ││   │
│   ││(own)  ││  ││(own)  ││  ││(own)  ││   │
│   │└───────┘│  │└───────┘│  │└───────┘│   │
│   │  PC     │  │  PC     │  │  PC     │   │
│   └─────────┘  └─────────┘  └─────────┘   │
│                                             │
│   Method Area (shared) | String Pool        │
└─────────────────────────────────────────────┘
```

> [!IMPORTANT]
> **Key insight**: Each thread has its **own Stack** (local variables, method calls) and **Program Counter (PC)**, but ALL threads share the **Heap** (objects). This shared access is what causes thread-safety issues.

### 1.2 Why Multithreading?

1. **Better CPU utilization** — while one thread waits for I/O (DB query, API call), another thread can use the CPU
2. **Responsiveness** — UI thread stays responsive while background threads do heavy work
3. **Throughput** — web servers handle thousands of requests simultaneously using thread pools

> [!TIP]
> **From Your Project**: In the Healthcare project, when a patient request comes in, the Spring Boot embedded Tomcat server uses a **thread pool** (default 200 threads). Each HTTP request is handled by a separate thread from this pool. If your API calls the database AND an external DocuSign API, multithreading (or `@Async`) lets these calls happen in parallel instead of sequentially.

### 1.3 Multitasking vs Multithreading

| Multitasking | Multithreading |
|-------------|----------------|
| Multiple **processes** running simultaneously | Multiple **threads** within a single process |
| OS-level | Application-level |
| Each process has its own memory | Threads share process memory |
| Example: Running Chrome + IntelliJ + Spotify | Example: Chrome rendering page + playing audio + downloading file |

---

### 1.4 Concurrency vs Parallelism — and When Threads Do Not Help

These two words are used interchangeably in casual conversation and are distinct in interviews.

```
CONCURRENCY — dealing with many things at once (a structure property)

  Core 1: [A][B][A][C][B][A][C]     One core, rapid switching.
          └─ interleaved ─┘          Tasks make progress in overlapping time
                                     periods, but never literally simultaneously.

PARALLELISM — doing many things at once (an execution property)

  Core 1: [AAAAAAAAAAAAAAA]         Multiple cores, genuinely simultaneous.
  Core 2: [BBBBBBBBBBBBBBB]
  Core 3: [CCCCCCCCCCCCCCC]
```

| | Concurrency | Parallelism |
|---|---|---|
| **Definition** | Managing multiple tasks that overlap in time | Executing multiple tasks at the same instant |
| **Needs multiple cores?** | ❌ No | ✅ Yes |
| **Goal** | Responsiveness, structure | Throughput, speed |
| **Java example** | A web server handling 1,000 connections | `parallelStream()` across 8 cores |

> [!IMPORTANT]
> **Rob Pike's formulation is the one to quote: "Concurrency is about *dealing* with lots of things at once. Parallelism is about *doing* lots of things at once."** Concurrency is a way of structuring a program; parallelism is a way of executing it. A single-core machine can be concurrent but never parallel.

#### CPU-Bound vs I/O-Bound — The Question Behind "How Many Threads?"

```java
// CPU-BOUND — the thread is computing. Extra threads beyond core count just add
// context-switching overhead.
optimalThreads ≈ numberOfCores          // Runtime.getRuntime().availableProcessors()

// I/O-BOUND — the thread spends most of its life BLOCKED on network or disk.
// Many more threads than cores is correct, because most are waiting.
optimalThreads ≈ numberOfCores × (1 + waitTime / computeTime)
```

| Workload | Example | Thread count |
|----------|---------|-------------|
| **CPU-bound** | Image processing, encryption, large sorts | ≈ core count |
| **I/O-bound** | Database calls, REST calls, file reads | Much higher — often 50–200 |
| **Mixed** | A typical Spring Boot service | Measure; start with the formula above |

```java
// Worked example: a service thread spends 90ms waiting on the DB, 10ms computing,
// on an 8-core machine.
threads = 8 × (1 + 90/10) = 8 × 10 = 80
```

> [!TIP]
> **From Your Project**: Your Healthcare service is overwhelmingly I/O-bound — each request is a short burst of mapping logic wrapped around a database round-trip and, sometimes, a DocuSign call. That is exactly why Tomcat's default `server.tomcat.threads.max=200` works: 200 threads on 4 cores would be absurd for computation, and is entirely reasonable when 95% of each thread's life is spent blocked on I/O. Being able to justify a thread-pool size with this reasoning — rather than "I set it to 10" — is a strong, practical answer.

#### Amdahl's Law — Why More Threads Stop Helping

```
             1
Speedup = ─────────────        P = the parallelizable fraction of the work
          (1-P) + P/N          N = number of processors

If 95% of a job parallelizes (P = 0.95):
   N = 2    → 1.9×
   N = 8    → 5.9×
   N = 100  → 16.8×
   N = ∞    → 20×      ← a hard ceiling, set entirely by the 5% serial part
```

> [!IMPORTANT]
> **The serial portion sets an absolute ceiling on speedup, no matter how many cores you add.** A job that is 5% sequential can never exceed 20× — and that ignores the cost of coordination, which grows with thread count. This is the principled answer to "why didn't adding threads make it faster?", and it is why profiling to find the serial bottleneck beats adding parallelism.

> [!CAUTION]
> **Threads are not free.** Each one costs roughly 1MB of stack (`-Xss` default), a kernel scheduling entity, and 1–10 microseconds per context switch. Creating a thread per task is the classic beginner mistake — 10,000 tasks become 10,000 threads and roughly 10GB of stack reservations. Thread pools (Day 7) exist precisely to decouple *task count* from *thread count*.

---

### 1.5 The Cost of a Context Switch

Understanding what a thread switch actually costs turns vague advice ("don't create too many threads") into a number you can reason about.

```
When the OS switches Core 1 from Thread A to Thread B:

  1. Save A's registers, program counter and stack pointer   ~ hundreds of ns
  2. Update the kernel's scheduling structures
  3. Load B's saved context
  4. ❗ A's data is still in L1/L2 cache — B's is not.
     Every early memory access by B is a CACHE MISS.        ← the real cost

  Direct cost:   ~1–10 microseconds
  Indirect cost: cache pollution, often several times the direct cost
```

| Operation | Rough cost |
|-----------|-----------|
| L1 cache read | ~1 ns |
| Main memory read | ~100 ns |
| Uncontended `synchronized` (biased, Java 8/11 only) | ~1 ns |
| Uncontended `synchronized` (thin, one CAS) | ~20 ns |
| **Context switch** | **~1,000–10,000 ns** |
| Thread creation | ~50,000–100,000 ns |
| Disk read (SSD) | ~150,000 ns |
| Network round-trip (same datacentre) | ~500,000 ns |

> [!IMPORTANT]
> **A context switch costs roughly a thousand cache hits, and creating a thread costs ten context switches.** That ratio is the entire justification for thread pools: reusing a thread avoids the creation cost, and bounding the pool avoids excessive switching. It also explains why spin-then-park (§5.7) is a good strategy — if the lock is likely to be released within a microsecond, spinning is cheaper than parking.

> [!TIP]
> **This table also answers "why not just use more threads?"** With 1,000 runnable threads on 8 cores, the scheduler switches constantly and the CPU spends more time saving and restoring context than executing your code. The symptom is high CPU with low throughput — a classic profile that, once you can name it, makes a strong impression in a performance discussion.

---

## 2. Creating Threads

### 2.1 Extending Thread Class

```java
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Thread running: " + Thread.currentThread().getName());
    }
}

// Usage:
MyThread t = new MyThread();
t.start();    // Creates new thread, then calls run() in that new thread
```

### 2.2 Implementing Runnable Interface

```java
class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Task running: " + Thread.currentThread().getName());
    }
}

// Usage:
Thread t = new Thread(new MyTask());
t.start();
```

### 2.3 Thread vs Runnable — Which to Use?

| Feature | `extends Thread` | `implements Runnable` |
|---------|------------------|----------------------|
| Inheritance | ❌ Can't extend another class (Java is single inheritance) | ✅ Can extend another class |
| Reusability | ❌ Task and thread tightly coupled | ✅ Task is separate from thread |
| Thread pool | ❌ Can't submit to ExecutorService easily | ✅ Can submit to ExecutorService |
| Object sharing | ❌ Each Thread instance is separate | ✅ Same Runnable instance can be shared |

> [!IMPORTANT]
> **Always prefer Runnable (or Callable).** It separates the task (what to do) from the thread (how to execute). This is the Strategy pattern — your task logic is independent of the threading mechanism.

### 2.4 Lambda with Runnable (Java 8)

```java
// Runnable is a @FunctionalInterface — one abstract method run()
Thread t = new Thread(() -> {
    System.out.println("Lambda thread: " + Thread.currentThread().getName());
});
t.start();

// Even shorter for simple tasks:
new Thread(() -> System.out.println("Quick task")).start();
```

---

### 2.5 Thread Naming, Uncaught Exceptions & `ThreadGroup`

The parts of the `Thread` API that only matter when something goes wrong — which is exactly when they matter most.

#### Name Your Threads

```java
// ❌ Default names tell you nothing in a stack trace or thread dump
new Thread(task).start();                 // "Thread-0", "Thread-1", …

// ✅ Named threads make production diagnosis possible
new Thread(task, "docusign-poller-1").start();
Thread.currentThread().setName("admission-batch");

// ✅ With a pool, use a ThreadFactory (Day 7)
ThreadFactory factory = r -> {
    Thread t = new Thread(r, "healthcare-worker-" + counter.incrementAndGet());
    t.setDaemon(false);
    t.setUncaughtExceptionHandler((thread, ex) ->
        log.error("Uncaught in {}", thread.getName(), ex));
    return t;
};
```

> [!TIP]
> **Thread naming is the cheapest observability win available.** A thread dump full of `pool-1-thread-7` tells you nothing; one full of `docusign-poller-3` and `admission-batch-1` tells you which subsystem is stuck. Every production thread pool should be created with a naming `ThreadFactory` — Spring's `ThreadPoolTaskExecutor` has `setThreadNamePrefix()` for exactly this.

#### What Happens to an Exception in a Thread?

```java
Thread t = new Thread(() -> {
    throw new RuntimeException("boom");
});
t.start();
// The MAIN thread continues normally — it never sees this exception.
// The stack trace goes to System.err via the default handler, and the thread dies.
```

> [!CAUTION]
> **An exception in one thread does not propagate to any other thread.** There is no caller to receive it — `start()` returned long ago. The thread simply terminates, and by default the JVM's handler prints the trace to `System.err`. In a container with no stderr collection, the failure is **completely silent**: a background poller stops working and nothing is logged. This is one of the most important practical facts about threads.

```java
// ✅ Per-thread handler
t.setUncaughtExceptionHandler((thread, ex) ->
        log.error("Thread {} died", thread.getName(), ex));

// ✅ JVM-wide fallback for any thread without its own handler
Thread.setDefaultUncaughtExceptionHandler((thread, ex) ->
        log.error("Uncaught exception in {}", thread.getName(), ex));
```

```
Handler resolution order when a thread dies from an exception:
  1. The thread's own uncaughtExceptionHandler, if set
  2. The thread's ThreadGroup's uncaughtException(), if overridden
  3. Thread.getDefaultUncaughtExceptionHandler(), if set
  4. The built-in default: print the stack trace to System.err
```

#### The `ExecutorService` Twist

```java
ExecutorService pool = Executors.newFixedThreadPool(2);

// ⚠️ submit() SWALLOWS the exception — it is captured in the Future
Future<?> f = pool.submit(() -> { throw new RuntimeException("boom"); });
// Nothing is printed. Nothing is logged. The UncaughtExceptionHandler never fires.
// The exception only surfaces if you call f.get():
try { f.get(); } catch (ExecutionException e) { e.getCause(); }   // ← "boom" is here

// ✅ execute() does NOT swallow — the handler fires normally
pool.execute(() -> { throw new RuntimeException("boom"); });
```

> [!IMPORTANT]
> **`submit()` swallows exceptions; `execute()` does not.** This is one of the highest-value facts on Day 7's material and the cause of countless "my scheduled task silently stopped" incidents. `submit()` wraps the task in a `FutureTask`, which catches every `Throwable` and stores it for `get()`. If you never call `get()`, the failure is invisible. Either always inspect the `Future`, or use `execute()` when you have no result to collect.

#### `ThreadGroup` — Legacy, Know It Exists

```java
ThreadGroup group = new ThreadGroup("workers");
Thread t = new Thread(group, task, "worker-1");
group.activeCount();        // approximate live thread count
group.interrupt();          // interrupt every thread in the group
```

> [!NOTE]
> **`ThreadGroup` is effectively deprecated in practice.** Most of its methods are either unsafe (`stop`, `suspend`, `resume`) or approximate (`activeCount`). Its only surviving use is as the default uncaught-exception handler hook. Modern code uses `ExecutorService` for lifecycle management and a `ThreadFactory` for naming and handlers. If asked, say: *"`ThreadGroup` is a legacy grouping mechanism; `ExecutorService` replaced it for all practical purposes."*

---

## 3. Thread Lifecycle (6 States)

### 3.1 State Diagram

```
                     ┌─────────┐
          new Thread()│   NEW   │
                     └────┬────┘
                          │ start()
                          ▼
                     ┌─────────┐        ┌──────────────┐
             ┌──────►│RUNNABLE │◄───────│   BLOCKED    │
             │       │         │        │(waiting for  │
             │       │ Running │───────►│ monitor lock)│
             │       │ /Ready  │        └──────────────┘
             │       └────┬────┘
             │            │
             │            │ wait() / join() / park()
             │            ▼
             │       ┌──────────────┐
             │       │   WAITING    │
             │       │(indefinitely)│
             │       └──────┬───────┘
             │              │ notify() / interrupt()
             │              │
             │       ┌──────┴───────┐
             └───────│TIMED_WAITING │
                     │(sleep, wait  │
                     │ with timeout)│
                     └──────────────┘
                     
                     ┌──────────────┐
              run()  │ TERMINATED   │
              ends → │  (DEAD)      │
                     └──────────────┘
```

### 3.2 Each State Explained

| State | Enum Value | When? |
|-------|-----------|-------|
| **NEW** | `Thread.State.NEW` | Thread object created but `start()` not called yet |
| **RUNNABLE** | `Thread.State.RUNNABLE` | Thread is ready to run or currently running. The OS thread scheduler decides which runnable thread actually gets CPU |
| **BLOCKED** | `Thread.State.BLOCKED` | Thread is waiting to acquire a **monitor lock** (another thread holds the `synchronized` lock) |
| **WAITING** | `Thread.State.WAITING` | Thread is waiting **indefinitely** for another thread — via `wait()`, `join()`, or `LockSupport.park()` |
| **TIMED_WAITING** | `Thread.State.TIMED_WAITING` | Thread is waiting for a **specified time** — via `sleep(ms)`, `wait(ms)`, `join(ms)` |
| **TERMINATED** | `Thread.State.TERMINATED` | Thread's `run()` method has completed (normally or via exception) |

### 3.3 Thread.State Enum

```java
Thread t = new Thread(() -> {
    try { Thread.sleep(1000); } catch (InterruptedException e) {}
});

System.out.println(t.getState());    // NEW
t.start();
System.out.println(t.getState());    // RUNNABLE
Thread.sleep(100);
System.out.println(t.getState());    // TIMED_WAITING (sleeping)
t.join();
System.out.println(t.getState());    // TERMINATED
```

> [!NOTE]
> **RUNNABLE = Ready + Running.** Java doesn't distinguish between "ready to run" and "actually running on CPU." The OS thread scheduler handles this. A thread in RUNNABLE state might be waiting for CPU time.

---

### 3.4 State Transitions — What Actually Triggers Each Move

The six-state diagram is easy to memorise and easy to get wrong under questioning. This table pins down the exact trigger for every transition.

| From | To | Trigger |
|------|-----|---------|
| NEW | RUNNABLE | `t.start()` |
| RUNNABLE | BLOCKED | Trying to enter a `synchronized` block another thread holds |
| RUNNABLE | WAITING | `wait()`, `join()` (no timeout), `LockSupport.park()` |
| RUNNABLE | TIMED_WAITING | `sleep(n)`, `wait(n)`, `join(n)`, `poll(timeout)`, `parkNanos()` |
| RUNNABLE | TERMINATED | `run()` returns, or throws an uncaught exception |
| BLOCKED | RUNNABLE | The monitor becomes available and this thread wins it |
| WAITING | BLOCKED | `notify()`/`notifyAll()` received — but it must **re-acquire the monitor** first |
| TIMED_WAITING | RUNNABLE / BLOCKED | Timeout expires, or `notify`, or `interrupt()` |
| TERMINATED | — | ❌ **Terminal** — a thread can never be restarted |

> [!IMPORTANT]
> **A notified thread goes to BLOCKED, not straight to RUNNABLE.** `wait()` released the monitor; to continue, the thread must re-acquire it, and another thread may currently hold it. This is why the `while` loop around `wait()` is mandatory — by the time you get the monitor back, the condition you were waiting for may already have been consumed by someone else. Explaining this transition is the crispest justification for `while` over `if`.

> [!CAUTION]
> **`t.start()` on a terminated thread throws `IllegalThreadStateException`.** Threads are single-use objects. To "restart" work, create a new `Thread` — or better, submit the task to an `ExecutorService`, which reuses pooled threads for you. Attempting to reuse a `Thread` object is a common beginner error and a frequent output-prediction question.

#### RUNNABLE Is Two States in One

```
Java's RUNNABLE state actually covers two OS-level situations:

   ┌─────────────────── Java: RUNNABLE ───────────────────┐
   │                                                       │
   │   OS: RUNNING              OS: READY                  │
   │   (on a CPU core now)      (queued, waiting for a     │
   │                             core to become free)      │
   │                                                       │
   │   ALSO: blocked on I/O — a socket read or disk read   │
   │   shows as RUNNABLE because the JVM cannot see into   │
   │   the OS call.                                        │
   └───────────────────────────────────────────────────────┘
```

> [!NOTE]
> **A thread blocked on network I/O appears as RUNNABLE in a thread dump.** The JVM has handed control to a native call and has no visibility into whether it is progressing. This matters for diagnosis (§7.5): a pool of threads all RUNNABLE inside the same JDBC or HTTP-client frame across three consecutive dumps is a *blocked* pool, not a busy one. Getting this right is what lets you tell "the database is slow" apart from "we have an infinite loop".

#### Priorities and Fairness — Manage Expectations

```java
t.setPriority(Thread.MIN_PRIORITY);    // 1
t.setPriority(Thread.NORM_PRIORITY);   // 5 — the default
t.setPriority(Thread.MAX_PRIORITY);    // 10
```

> [!CAUTION]
> **Thread priorities are a hint the OS is free to ignore, and they are not portable.** Linux largely disregards Java priorities without elevated privileges; Windows maps 10 Java levels onto 7 native ones. Never build correctness on priority — a `MAX_PRIORITY` thread is not guaranteed to run before a `MIN_PRIORITY` one. If ordering matters, use a `PriorityBlockingQueue` and control the *work* order rather than the *thread* order. Relying on priorities is also how you create **priority inversion**, where a low-priority thread holding a lock blocks a high-priority one indefinitely.

| Problem | Definition | Fix |
|---------|-----------|-----|
| **Deadlock** | Threads wait on each other in a cycle; nobody moves | Lock ordering, `tryLock` with timeout |
| **Livelock** | Threads keep responding to each other but make no progress | Add randomised backoff |
| **Starvation** | A thread never gets the resource it needs | Fair locks, avoid priority manipulation |
| **Priority inversion** | A low-priority thread blocks a high-priority one | Priority inheritance — not available in plain Java |

```java
// Fair lock — grants access in FIFO arrival order, preventing starvation
ReentrantLock fair = new ReentrantLock(true);
```

> [!NOTE]
> **Fairness costs throughput, often substantially.** A fair lock must maintain a queue and hand off precisely, preventing the "barging" that lets an already-running thread reacquire a just-released lock without a context switch. Unfair locks are the default for exactly this reason. Choose fairness only when you have measured actual starvation — which is the kind of trade-off answer interviewers are listening for.

---

## 4. Thread Methods Deep Dive

### 4.1 start() vs run()

```java
Thread t = new Thread(() -> System.out.println("Thread: " + Thread.currentThread().getName()));

// ✅ start() — creates a NEW OS thread, then calls run() on it
t.start();   // Output: Thread: Thread-0  (runs in new thread)

// ❌ run() — executes in the CURRENT thread (no new thread created!)
t.run();     // Output: Thread: main  (runs in main thread — defeats the purpose!)
```

> [!CAUTION]
> **Calling `run()` directly is the #1 multithreading mistake.** It does NOT create a new thread — it simply executes the method in the calling thread like any normal method call. Always call `start()`.

**Can we call `start()` twice?**
```java
Thread t = new Thread(() -> System.out.println("Running"));
t.start();
t.start();   // 💥 IllegalThreadStateException — a thread can only be started ONCE
```

### 4.2 sleep()

Pauses the **current thread** for the specified time. Does NOT release any locks.

```java
try {
    Thread.sleep(2000);   // Pauses for 2 seconds
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();   // Restore interrupt flag — best practice
}
```

**Key facts about sleep()**:
- It's a **static** method — always affects the CURRENT thread
- `Thread.sleep(0)` is a hint to the scheduler to yield CPU
- Thread goes to **TIMED_WAITING** state
- **Does NOT release locks** — if thread holds a `synchronized` lock, it keeps it during sleep
- Throws `InterruptedException` if another thread calls `t.interrupt()`

### 4.3 join()

Makes the **calling thread wait** until the target thread finishes.

```java
Thread t = new Thread(() -> {
    System.out.println("Worker starting");
    try { Thread.sleep(2000); } catch (InterruptedException e) {}
    System.out.println("Worker done");
});

t.start();
System.out.println("Main waiting for worker...");
t.join();     // Main thread BLOCKS here until t finishes
System.out.println("Main continues after worker");

// Output (guaranteed order):
// Main waiting for worker...
// Worker starting
// Worker done
// Main continues after worker
```

```java
// join() with timeout:
t.join(5000);   // Wait at most 5 seconds. If t isn't done, main continues anyway.
```

> [!TIP]
> **From Your Project**: In the Healthcare project, if you needed to load patient data from 3 different sources in parallel and then combine the results:
> ```java
> Thread t1 = new Thread(() -> data1 = loadDemographics(patientId));
> Thread t2 = new Thread(() -> data2 = loadDiagnoses(patientId));
> Thread t3 = new Thread(() -> data3 = loadMedications(patientId));
> t1.start(); t2.start(); t3.start();
> t1.join(); t2.join(); t3.join();   // Wait for ALL to complete
> PatientChart chart = merge(data1, data2, data3);  // All data ready
> ```
> (In practice, you'd use `CompletableFuture` — covered in Day 7)

### 4.4 yield()

A **hint** to the thread scheduler that the current thread is willing to give up its CPU time. The scheduler may or may not honor it.

```java
Thread.yield();   // "I'm done for now, let other threads of same priority run"
```

- **Static method** — affects current thread only
- **No guarantee** — scheduler might ignore it completely
- Thread stays in **RUNNABLE** state (doesn't go to WAITING)
- Rarely used in production — included for completeness

### 4.5 Thread Priority

Java threads have a priority from **1 (MIN) to 10 (MAX)**, default is **5 (NORM)**.

```java
Thread t = new Thread(() -> { ... });
t.setPriority(Thread.MAX_PRIORITY);     // 10
t.setPriority(Thread.NORM_PRIORITY);    // 5 (default)
t.setPriority(Thread.MIN_PRIORITY);     // 1
```

> [!NOTE]
> **Priority is just a HINT to the OS scheduler.** It does NOT guarantee execution order. A low-priority thread can still run before a high-priority thread. Never rely on thread priority for correctness — use synchronization instead.

### 4.6 Daemon Threads

A **daemon thread** is a background service thread that does NOT prevent the JVM from exiting. When all non-daemon (user) threads finish, the JVM terminates — even if daemon threads are still running.

```java
Thread daemon = new Thread(() -> {
    while (true) {
        System.out.println("Daemon running...");
        try { Thread.sleep(1000); } catch (InterruptedException e) {}
    }
});
daemon.setDaemon(true);   // Must be set BEFORE start()
daemon.start();

// If main thread (non-daemon) finishes, JVM exits and daemon is killed
```

**Examples of daemon threads**: Garbage Collector, `Finalizer` thread, Signal Dispatcher, Timer threads.

> [!CAUTION]
> `setDaemon()` must be called **BEFORE** `start()`. Calling it on a running thread throws `IllegalThreadStateException`. Also, daemon threads should NOT perform I/O or hold resources that need cleanup — the JVM will kill them abruptly without running `finally` blocks or shutdown hooks.

### 4.7 Thread Name & ID

```java
Thread t = new Thread(() -> {
    System.out.println("Name: " + Thread.currentThread().getName());
    System.out.println("ID:   " + Thread.currentThread().getId());
});
t.setName("PatientLoader");
t.start();   // Output: Name: PatientLoader, ID: 14 (varies)

// The main thread:
System.out.println(Thread.currentThread().getName());   // "main"
```

### 4.8 interrupt()

Used to signal a thread that it should stop what it's doing.

```java
Thread worker = new Thread(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        System.out.println("Working...");
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            System.out.println("Interrupted during sleep!");
            Thread.currentThread().interrupt();   // Restore the flag
            break;
        }
    }
    System.out.println("Worker stopped gracefully");
});

worker.start();
Thread.sleep(3000);
worker.interrupt();   // Signal the worker to stop
```

**How interrupt() works**:
- If thread is sleeping/waiting → throws `InterruptedException` and clears the interrupt flag
- If thread is running → sets the `interrupted` flag to `true` (thread must check it)
- Does NOT forcibly stop the thread — it's a cooperative signal

> [!IMPORTANT]
> **Never use `Thread.stop()` or `Thread.suspend()`** — they are deprecated and unsafe (can leave objects in inconsistent state). Always use `interrupt()` + cooperative checking for graceful shutdown.

---

### 4.9 Stopping a Thread Safely — The Interruption Protocol

`Thread.stop()` was deprecated in Java 1.2 and **removed** in Java 20. Interruption is the only correct mechanism, and it is cooperative — you must write code that responds to it.

#### Why `stop()` Was Removed

```java
thread.stop();     // ❌ Throws ThreadDeath at an ARBITRARY point in the thread
```

```
synchronized (lock) {
    balance -= amount;        ← stop() fires HERE
    // the lock is released, but the object is in an INCONSISTENT state
    other.balance += amount;  ← never runs. Money has vanished.
}
```

> [!CAUTION]
> **`stop()` releases all held monitors while leaving the guarded data half-modified.** Every other thread then sees corrupt state with no indication anything went wrong. It is unsafe by design and unfixable — which is why it was deprecated for over twenty years before finally being removed.

#### The Two-Part Protocol

```java
public class Poller implements Runnable {
    @Override
    public void run() {
        // PART 1 — check the flag in your own loop
        while (!Thread.currentThread().isInterrupted()) {
            try {
                doWork();
                Thread.sleep(1000);          // PART 2 — blocking calls throw
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();   // ⭐ restore the flag
                break;                                 // ⭐ and exit the loop
            }
        }
        cleanup();                            // runs on the way out
    }
}

// Caller
Thread t = new Thread(new Poller(), "docusign-poller");
t.start();
t.interrupt();                                // request, do not command
t.join(5000);                                 // wait, with a bound
```

| Method | Effect on the flag | Static? |
|--------|-------------------|---------|
| `t.interrupt()` | **Sets** the flag (or throws `InterruptedException` if `t` is blocked) | No |
| `t.isInterrupted()` | **Reads** the flag, leaves it set | No |
| `Thread.interrupted()` | **Reads and CLEARS** the flag | ✅ **Yes** — static |

> [!CAUTION]
> **`Thread.interrupted()` clears the flag as a side effect.** Calling it twice in a row returns `true` then `false`. It is static and applies to the *current* thread, unlike the instance method `isInterrupted()`. Confusing the two is a classic output-prediction question — and in real code, an accidental `Thread.interrupted()` silently swallows a shutdown request.

#### What Throws `InterruptedException`

```
These blocking operations respond to interruption:
  Thread.sleep()            Object.wait()            Thread.join()
  BlockingQueue.take/put    Future.get()             Lock.lockInterruptibly()
  CountDownLatch.await()    Semaphore.acquire()      CompletableFuture.get()

These do NOT — interruption cannot break them:
  synchronized block entry       ← no timeout, no interruption (§7.6)
  InputStream.read()             ← blocked on I/O; close the stream instead
  Socket.accept()                ← close the socket instead
  A tight computational loop     ← you must check isInterrupted() yourself
```

> [!IMPORTANT]
> **Interruption only works where the code cooperates.** A thread stuck in a CPU-bound loop with no interrupt check, or blocked on a socket read, cannot be interrupted at all — the flag is set and nothing happens. For blocked I/O the standard technique is to **close the underlying resource**, which makes the blocking call throw `IOException`. Being able to name that workaround is the difference between reciting the API and understanding it.

#### The Three Correct Responses to `InterruptedException`

```java
// ✅ 1. PROPAGATE — the cleanest option when your method may declare it
public void process() throws InterruptedException {
    queue.take();                    // just let it propagate
}

// ✅ 2. RESTORE AND EXIT — when you cannot change the signature (e.g. Runnable.run)
public void run() {
    try {
        queue.take();
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();   // ⭐ preserve the signal for callers
        return;
    }
}

// ❌ 3. SWALLOW — never do this
catch (InterruptedException e) {
    log.warn("interrupted");         // the flag is now CLEARED; shutdown is broken
}
```

> [!IMPORTANT]
> **Catching `InterruptedException` clears the interrupt flag.** If you swallow it, every layer above you loses the shutdown signal — `ExecutorService.shutdownNow()` interrupts its workers, and a worker that swallowed the exception keeps running forever, so the JVM never exits. Restoring the flag is not optional politeness; it is what makes graceful shutdown work at all. This is Mistake 7 in this day's list, and it is the most frequently violated convention in Java concurrency.

#### The Volatile-Flag Alternative

```java
public class Worker implements Runnable {
    private volatile boolean running = true;      // ⭐ volatile is essential (§6.4)

    public void stop() { running = false; }

    public void run() {
        while (running) { doWork(); }
        cleanup();
    }
}
```

| | Volatile flag | Interruption |
|---|---|---|
| Works in a computational loop | ✅ | ✅ (with an explicit check) |
| Breaks a thread out of `sleep`/`wait`/`take` | ❌ **No** — it will finish sleeping first | ✅ Immediately |
| Standard library support | ❌ Your own convention | ✅ Understood by every JDK blocking call |
| Recommended | For simple compute loops | **Generally** — it composes with the JDK |

> [!TIP]
> **Use both together for a responsive shutdown**: the volatile flag ends the loop promptly, and the interrupt breaks any blocking wait. Checking `while (running && !Thread.currentThread().isInterrupted())` covers both paths — a polished answer to "how do you stop a thread?"

---

## 5. Synchronization

### 5.1 Race Condition — The Problem

When multiple threads access shared data concurrently and at least one modifies it, the result depends on thread scheduling — this is a **race condition**.

```java
class Counter {
    private int count = 0;
    
    public void increment() {
        count++;   // NOT atomic! This is actually 3 operations:
                   // 1. READ count from memory
                   // 2. ADD 1 to the value
                   // 3. WRITE new value back to memory
    }
    
    public int getCount() { return count; }
}

Counter counter = new Counter();

// Two threads each increment 10,000 times:
Thread t1 = new Thread(() -> { for (int i = 0; i < 10000; i++) counter.increment(); });
Thread t2 = new Thread(() -> { for (int i = 0; i < 10000; i++) counter.increment(); });
t1.start(); t2.start();
t1.join(); t2.join();

System.out.println(counter.getCount());   // Expected: 20000, Actual: ~15000-19000 (WRONG!)
```

**Why the count is wrong** — Race condition visualization:
```
Time    Thread 1            Memory (count)      Thread 2
─────   ────────            ──────────────      ────────
T1      READ count          count = 5
T2                          count = 5           READ count
T3      ADD 1 → 6                              
T4                                              ADD 1 → 6
T5      WRITE 6             count = 6
T6                          count = 6           WRITE 6
                                                ↑ LOST UPDATE!
                                                count should be 7, but it's 6
```

### 5.2 synchronized Method

The `synchronized` keyword ensures that only **one thread at a time** can execute the method on a given object.

```java
class Counter {
    private int count = 0;
    
    // ✅ synchronized — only one thread can execute this at a time
    public synchronized void increment() {
        count++;   // Now safe — thread holds the lock
    }
    
    public synchronized int getCount() { return count; }
}
```

**How it works**:
- Every Java object has an **intrinsic lock** (monitor lock)
- When a thread enters a `synchronized` method, it **acquires** the object's lock
- Other threads trying to enter ANY synchronized method on the SAME object must **wait**
- When the thread exits the method, it **releases** the lock

```
Thread 1 → calls counter.increment()
           → acquires lock on 'counter' object ✅
           → executes count++
           → releases lock

Thread 2 → calls counter.increment()
           → tries to acquire lock on 'counter'
           → BLOCKED ⏳ (Thread 1 holds the lock)
           → Thread 1 releases → Thread 2 acquires ✅
           → executes count++
           → releases lock
```

### 5.3 synchronized Block

Synchronize only the critical section — more granular than synchronized methods.

```java
class PatientService {
    private final Object lock = new Object();   // Dedicated lock object
    private List<Patient> patients = new ArrayList<>();
    
    public void addPatient(Patient p) {
        // Non-critical code (validation, logging) — runs without lock
        validatePatient(p);
        log("Adding patient");
        
        // ✅ Only the critical section is synchronized
        synchronized (lock) {
            patients.add(p);   // Only this part needs thread-safety
        }
        
        // More non-critical code — runs without lock
        notifyListeners(p);
    }
}
```

> [!TIP]
> **synchronized block is preferred** because it minimizes the time the lock is held. A synchronized method locks the entire method execution, even parts that don't need it. Less lock time = better concurrency = better performance.

### 5.4 What is a Monitor (Intrinsic Lock)?

Every Java object has an associated **monitor** (also called intrinsic lock or mutex). The `synchronized` keyword uses this monitor.

```
┌─────────────────────────────────────────────┐
│              Object's Monitor               │
│                                             │
│  ┌──────────┐    ┌─────────────────────┐   │
│  │  Owner   │    │   Entry Set          │   │
│  │(Thread A)│    │  (Blocked threads)   │   │
│  │ executing│    │  Thread B ⏳          │   │
│  │ critical │    │  Thread C ⏳          │   │
│  │ section  │    │  Thread D ⏳          │   │
│  └──────────┘    └─────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │   Wait Set                          │   │
│  │  (Threads that called wait())       │   │
│  │  Thread E 💤                        │   │
│  │  Thread F 💤                        │   │
│  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘

Entry Set: Threads competing for the lock (BLOCKED state)
Wait Set:  Threads that called wait() (WAITING state)
```

**Rules**:
1. Only ONE thread can own the monitor at a time
2. Other threads go to the **Entry Set** (BLOCKED)
3. Threads that call `wait()` go to the **Wait Set** (WAITING)
4. `notify()` moves ONE thread from Wait Set → Entry Set
5. `notifyAll()` moves ALL threads from Wait Set → Entry Set

### 5.5 Static Synchronization

A `static synchronized` method locks on the **Class object** (not the instance).

```java
class PatientCounter {
    private static int totalPatients = 0;
    
    // Locks on PatientCounter.class (the Class object)
    public static synchronized void increment() {
        totalPatients++;
    }
    
    // Equivalent:
    public static void incrementV2() {
        synchronized (PatientCounter.class) {
            totalPatients++;
        }
    }
}
```

| Synchronized On | Lock Object | Scope |
|-----------------|-------------|-------|
| Instance method | `this` (the object instance) | Per-instance — different objects have different locks |
| Static method | `ClassName.class` | Per-class — one lock shared by ALL instances |
| Block | Any specified object | Whatever object you choose |

### 5.6 Reentrant Locking

Java's intrinsic locks are **reentrant** — if a thread already holds a lock, it can re-enter another synchronized block that uses the same lock without deadlocking itself.

```java
class SafeClass {
    public synchronized void methodA() {
        System.out.println("In methodA");
        methodB();   // ✅ Same thread already holds the lock — reentrant!
    }
    
    public synchronized void methodB() {
        System.out.println("In methodB");
    }
}
// Without reentrant locks, methodA calling methodB would deadlock!
// The thread would wait for the lock that it already holds.
```

---

### 5.7 `synchronized` Internals — The Object Header and Lock Inflation

"How does `synchronized` actually work?" has a real, mechanical answer that very few candidates can give.

#### Every Object Has a Header

```
A Java object in memory (64-bit HotSpot, compressed oops):

┌──────────────────────────────────────────────────────────┐
│  MARK WORD            (8 bytes)  ← lock state lives HERE  │
├──────────────────────────────────────────────────────────┤
│  KLASS POINTER        (4 bytes)  ← which class am I       │
├──────────────────────────────────────────────────────────┤
│  [array length]       (4 bytes, arrays only)             │
├──────────────────────────────────────────────────────────┤
│  INSTANCE FIELDS      (your actual data)                  │
├──────────────────────────────────────────────────────────┤
│  PADDING              (align to 8 bytes)                  │
└──────────────────────────────────────────────────────────┘
```

The **mark word** is reused for several purposes depending on the last two bits:

| Lock state | Mark word contents | Cost |
|-----------|-------------------|------|
| **Unlocked** | identity hash, GC age | — |
| **Biased** | the owning thread's id | ~0 — no atomic operation at all |
| **Thin / lightweight** | pointer to a lock record on the owner's stack | one CAS |
| **Fat / heavyweight** | pointer to an OS-level monitor | CAS + kernel call + possible context switch |
| **GC marked** | forwarding pointer | — |

#### Lock Inflation

```
       No contention ever                         ┌────────────┐
   ┌──────────────────────────────────────────────│  UNLOCKED  │
   │                                              └─────┬──────┘
   ▼                                                    │ first lock
┌──────────┐  same thread re-locks, no contention       ▼
│  BIASED  │◄───────────────────────────────────  (bias toward that thread)
└────┬─────┘
     │ ANOTHER thread tries to lock → revoke the bias
     ▼
┌──────────────┐  brief contention: the waiter SPINS, hoping the owner
│ THIN (spin)  │  releases within a few nanoseconds — no OS involvement
└────┬─────────┘
     │ spinning fails / many waiters
     ▼
┌──────────────┐  the waiter is PARKED by the OS. A context switch costs
│ FAT (monitor)│  1–10 microseconds — thousands of times a spin.
└──────────────┘
     A fat lock stays fat while it is in use. HotSpot deflates idle
     monitors later, in the background, not at unlock time.
```

> [!IMPORTANT]
> **This is why "`synchronized` is slow" is outdated advice.** An uncontended `synchronized` block in modern HotSpot costs close to nothing — thin locking costs a single CAS (and on Java 8/11, biased locking removed even that). The expense appears only under genuine contention, when the lock inflates and threads start parking. The practical lesson is the one from §6.6: keep critical sections short so locks never inflate.

> [!NOTE]
> **Biased locking was disabled by default in Java 15 and removed in Java 18** (JEP 374). The rationale: it complicated the VM significantly, and the workloads it helped — heavily single-threaded use of synchronized legacy collections like `Vector` and `Hashtable` — are far less common now. On Java 8 and 11, which is where most service-based-company codebases live, it is still active. Being able to say *which* Java version you are talking about is itself a mark of depth.

#### What the Bytecode Shows

```java
public synchronized void method() { }      // no explicit instructions —
                                           // the ACC_SYNCHRONIZED flag on the method

public void method() {
    synchronized (this) { … }              // explicit monitorenter / monitorexit
}
```

```
javap -c output for the block form:

   monitorenter                ← acquire
   ... body ...
   monitorexit                 ← normal-path release
   goto end
   astore_2                    ← exception path
   monitorexit                 ← ⭐ a SECOND monitorexit, so the lock is released
   aload_2                       even if the body throws
   athrow
```

> [!TIP]
> **The two `monitorexit` instructions are why `synchronized` never leaks a lock on exception** — the compiler generates an implicit exception handler that releases it. `ReentrantLock` has no such guarantee, which is exactly why `lock()` must always be paired with `unlock()` in a `finally` block. That contrast is a compact way to explain the real trade-off between the two.

---

## 6. volatile Keyword

### 6.1 The Visibility Problem

Each thread may cache shared variables in its **CPU cache** (or CPU registers) for performance. Changes made by one thread may NOT be visible to other threads immediately.

```
Thread 1                CPU Cache 1        Main Memory        CPU Cache 2              Thread 2
─────────               ───────────        ───────────        ───────────              ─────────
reads flag              flag = true        flag = true        flag = true              reads flag
sets flag = false       flag = false       flag = true ← NOT updated!                 flag = true
                                           ↑ STALE!                                    ↑ Still sees true!
```

```java
class StopFlag {
    private boolean running = true;   // NOT volatile — visibility issue!
    
    public void stop() { running = false; }
    
    public void run() {
        while (running) {   // Thread may NEVER see running = false!
            // This loop might run forever because Thread 2 reads from CPU cache
        }
    }
}
```

### 6.2 How volatile Solves It

The `volatile` keyword guarantees **visibility** — every read of a volatile variable comes from **main memory**, and every write goes directly to **main memory**.

```java
class StopFlag {
    private volatile boolean running = true;   // ✅ volatile — visible across threads
    
    public void stop() { running = false; }   // Write goes to main memory
    
    public void run() {
        while (running) {   // Read comes from main memory — sees the change
            // Will stop correctly when stop() is called
        }
    }
}
```

```
Thread 1                          Main Memory              Thread 2
─────────                         ───────────              ─────────
sets running = false ─────────►  running = false  ◄─────── reads running
(bypasses CPU cache)              (single source            (bypasses CPU cache)
                                   of truth)
```

> [!NOTE]
> **"Goes to main memory" is a teaching model, not literally what the CPU does.** Real CPUs keep their caches coherent in hardware. What `volatile` really guarantees is defined by the Java Memory Model: a write *happens-before* every later read of the same variable, and neither the JIT nor the CPU may reorder around it or keep the value in a register. In an interview, give the simple picture first, then say "formally, it is a happens-before guarantee".

### 6.3 volatile vs synchronized

| Feature | volatile | synchronized |
|---------|----------|-------------|
| **Visibility** | ✅ Yes | ✅ Yes |
| **Atomicity** | ❌ No (only for reads/writes of the variable itself) | ✅ Yes (entire block is atomic) |
| **Mutual exclusion** | ❌ No (multiple threads can access simultaneously) | ✅ Yes (only one thread at a time) |
| **Blocking** | ❌ No (lock-free) | ✅ Yes (threads block waiting for lock) |
| **Use case** | Simple flags, status variables | Compound operations (read-modify-write) |

```java
// volatile is ENOUGH for:
private volatile boolean stopped = false;    // Simple flag — single read/write

// volatile is NOT enough for:
private volatile int count = 0;
count++;   // NOT atomic! Read + Add + Write. Two threads can still lose updates.
// Use synchronized or AtomicInteger for count++
```

> [!CAUTION]
> **`volatile` does NOT make `count++` thread-safe.** `count++` is three operations (read, increment, write). `volatile` only ensures each individual read/write goes to main memory — but two threads can still read the same value, increment, and overwrite each other's result.

---

### 6.4 The Java Memory Model — Happens-Before and Reordering

This is the deep end of the topic, and the section that separates candidates who have memorised `volatile` from those who understand it.

#### The Problem: Three Layers Reorder Your Code

```java
// You wrote:                    Any of these may execute:
int a = 1;                       a = 1;  b = 2;      (as written)
int b = 2;                       b = 2;  a = 1;      (compiler reordered)
                                 b = 2;  a = 1;      (CPU reordered)
```

```
Three independent sources of reordering:

1. COMPILER      javac / JIT may reorder independent statements for efficiency
2. CPU           out-of-order execution keeps pipelines full
3. CACHE         each core has its own L1/L2 cache; a write may sit there
                 for a while before other cores can see it

  ┌─────────┐   ┌─────────┐         Thread A writes flag = true.
  │ Core 1  │   │ Core 2  │         It lands in Core 1's store buffer.
  │ L1 cache│   │ L1 cache│         Core 2 keeps reading its OWN cached copy.
  │ flag=T  │   │ flag=F  │  ← stale — possibly FOREVER
  └────┬────┘   └────┬────┘
       └─────┬───────┘
        Main memory
```

> [!IMPORTANT]
> **Reordering is legal as long as single-threaded behaviour is preserved.** The JMM guarantees that a program's result *when run by one thread* is as if statements executed in order. It makes **no such promise across threads** unless you establish a happens-before relationship. That is the entire purpose of `volatile`, `synchronized` and the concurrency utilities.

#### The Happens-Before Rules

If action A *happens-before* action B, then A's effects are guaranteed visible to B.

| Rule | Statement |
|------|-----------|
| **Program order** | Within one thread, each statement happens-before every later statement |
| **Monitor lock** | Releasing a lock happens-before any later acquisition of that same lock |
| **Volatile** | A write to a volatile field happens-before every later read of it |
| **Thread start** | `t.start()` happens-before any action in thread `t` |
| **Thread join** | Every action in `t` happens-before `t.join()` returns |
| **Interruption** | `t.interrupt()` happens-before the interrupt is detected |
| **Finalizer** | A constructor finishing happens-before that object's `finalize()` |
| **Transitivity** | If A hb B and B hb C, then A hb C |

```java
// ❌ NO happens-before — this loop may never terminate
class Broken {
    private boolean running = true;              // plain field
    void stop()  { running = false; }            // thread A
    void loop()  { while (running) { } }         // thread B — may spin FOREVER
}
```
The JIT is permitted to hoist the read out of the loop entirely — `if (running) while(true){}` — because nothing in thread B establishes visibility of thread A's write.

```java
// ✅ volatile creates the happens-before edge
class Fixed {
    private volatile boolean running = true;     // ⭐
    void stop()  { running = false; }
    void loop()  { while (running) { } }         // now guaranteed to see the write
}
```

#### What `volatile` Actually Guarantees

```
A volatile WRITE:
   1. Flushes the writing thread's cached values to main memory
   2. Inserts a StoreStore barrier BEFORE and a StoreLoad barrier AFTER
      → nothing written before it can be reordered after it

A volatile READ:
   1. Invalidates the reading thread's cached copy — forces a read from main memory
   2. Inserts a LoadLoad / LoadStore barrier
      → nothing read after it can be reordered before it
```

| `volatile` gives you | `volatile` does NOT give you |
|---------------------|------------------------------|
| ✅ **Visibility** — writes are seen by other threads | ❌ **Atomicity** of compound operations |
| ✅ **Ordering** — no reordering across the access | ❌ **Mutual exclusion** |
| ✅ Safe publication of the reference | ❌ Safety for `count++` (read-modify-write) |

```java
volatile int count = 0;
count++;        // ❌ STILL a race — this is three operations:
                //    1. read count   2. add 1   3. write count
                //    Another thread can interleave between any two.
                // ✅ Use AtomicInteger.incrementAndGet() (Day 7)
```

#### Safe Publication — The Double-Checked Locking Story

```java
// ❌ BROKEN before Java 5, and still broken today WITHOUT volatile
class BrokenSingleton {
    private static Instance instance;                  // not volatile
    static Instance get() {
        if (instance == null) {                        // 1st check — no lock
            synchronized (BrokenSingleton.class) {
                if (instance == null)                  // 2nd check — with lock
                    instance = new Instance();         // ❗ NOT ATOMIC
            }
        }
        return instance;                               // may return a HALF-BUILT object
    }
}
```

```
`instance = new Instance()` is really three steps:

  1. allocate memory for the object
  2. run the constructor
  3. assign the reference to `instance`

The JIT is allowed to reorder 2 and 3:

  1. allocate
  3. assign the reference      ← instance is now NON-NULL...
  2. run the constructor       ← ...but the object is not initialized yet!

Another thread hits the FIRST check, sees a non-null reference,
skips the lock entirely, and uses a partially-constructed object.
```

```java
// ✅ FIXED — volatile forbids the 2/3 reordering and publishes safely
class Singleton {
    private static volatile Singleton instance;        // ⭐ volatile is MANDATORY
    static Singleton get() {
        Singleton local = instance;                    // read the volatile ONCE
        if (local == null) {
            synchronized (Singleton.class) {
                local = instance;
                if (local == null) instance = local = new Singleton();
            }
        }
        return local;
    }
}

// ✅✅ BETTER — no locking at all, thanks to the class-initialization guarantee
class Singleton {
    private Singleton() {}
    private static class Holder { static final Singleton INSTANCE = new Singleton(); }
    public static Singleton get() { return Holder.INSTANCE; }   // ⭐ lazy AND thread-safe
}
```

> [!IMPORTANT]
> **The initialization-on-demand holder idiom is the answer interviewers want for lazy singletons.** `Holder` is not loaded until `get()` is first called, and the JVM guarantees class initialization is thread-safe (Day 1 §15.5) — so you get laziness and safety with no `volatile`, no lock, and no double-check. The only implementation that beats it is `enum`, which additionally survives serialization and reflection (Day 2 §3.8).

#### `final` Fields Get a Free Guarantee

```java
class ImmutablePatient {
    private final String id;                       // ⭐ final
    ImmutablePatient(String id) { this.id = id; }
    String getId() { return id; }
}
```

> [!NOTE]
> **The JMM gives `final` fields a special initialization-safety guarantee**: once a constructor completes without letting `this` escape, every thread sees the correctly-initialized final fields — **with no synchronization at all**. This is the formal reason immutable objects are inherently thread-safe, and it is why `String`, `Integer` and `LocalDate` can be shared freely. The escape clause matters: publishing `this` from inside the constructor (registering a listener, starting a thread) breaks the guarantee.

---

### 6.5 Alternatives to Locking — Confinement, Immutability & Atomics

Locking is the *last* tool you should reach for, not the first. Interviewers are impressed by candidates who know the alternatives, because locks are where deadlocks and contention come from.

```
The thread-safety strategies, from cheapest to most expensive:

1. STATELESS          No shared state at all           → nothing to protect
2. IMMUTABLE          State that never changes         → safe by construction
3. THREAD-CONFINED    State visible to one thread only → no sharing to coordinate
4. ATOMIC             Single-variable CAS operations   → lock-free
5. LOCK-BASED         synchronized / ReentrantLock     → correct but contended
```

#### 1. Stateless Objects Are Automatically Thread-Safe

```java
// ✅ Completely thread-safe — no fields, so no shared state
@Service
public class PatientMapper {
    public PatientDto toDto(Patient p) {              // only local variables
        return new PatientDto(p.getId(), p.getName());
    }
}
```

> [!IMPORTANT]
> **This is why Spring's singleton-scoped `@Service` and `@RestController` beans are safe by default.** One instance serves every request thread simultaneously, which is only safe because they hold no mutable state — just final references to other beans. The moment you add a mutable instance field to a controller, you have introduced a race shared across every concurrent user. That is the concrete, project-grounded answer to "are Spring beans thread-safe?"

#### 2. Immutability

```java
// ✅ Immutable — no synchronization needed, ever
public final class Money {                     // final: cannot be subclassed
    private final BigDecimal amount;           // final fields
    private final Currency currency;

    public Money(BigDecimal amount, Currency currency) {
        this.amount = amount;                  // BigDecimal is itself immutable
        this.currency = currency;
    }
    public Money plus(Money other) {           // returns a NEW object
        return new Money(amount.add(other.amount), currency);
    }
}
```

| Immutability checklist | |
|---|---|
| Class is `final` (or all constructors private) | prevents a subclass adding mutable state |
| All fields are `private final` | cannot be reassigned |
| No setters, no mutating methods | state never changes |
| Mutable fields are defensively copied in **and** out | no aliasing leaks |
| `this` never escapes the constructor | preserves the final-field guarantee |

#### 3. Thread Confinement

```java
// ⚠️ SimpleDateFormat is NOT thread-safe — a notorious production bug
private static final SimpleDateFormat FMT = new SimpleDateFormat("yyyy-MM-dd");
// Two threads calling FMT.format() concurrently produce garbled or wrong dates.

// ✅ Option A — confine one instance per thread
private static final ThreadLocal<SimpleDateFormat> FMT =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));
String s = FMT.get().format(date);

// ✅ Option B — use an immutable replacement (always prefer this)
private static final DateTimeFormatter FMT = DateTimeFormatter.ISO_DATE;   // thread-safe
```

> [!CAUTION]
> **`ThreadLocal` in a thread pool leaks.** Pooled threads live for the life of the application, so a value set on one request is still attached when an unrelated request later reuses that thread — both a memory leak and a **data-leak across users**, which in a healthcare system is a serious problem. Always `remove()` in a `finally` block, or use a filter/interceptor that clears it. Day 7 covers this in full.

> [!TIP]
> **The best answer to "how do you make `SimpleDateFormat` thread-safe?" is "I don't — I use `DateTimeFormatter`."** The java.time API (Day 9) was designed to be immutable precisely because the old `Date`/`Calendar`/`SimpleDateFormat` trio was not. Naming `ThreadLocal` as the legacy workaround *and* the modern replacement is the complete answer.

#### 4. Atomic Variables — Lock-Free with CAS

```java
// ❌ Lock-based counter — correct, but every increment serializes
private int count = 0;
public synchronized void increment() { count++; }

// ✅ Lock-free — same correctness, far better under contention
private final AtomicInteger count = new AtomicInteger();
public void increment() { count.incrementAndGet(); }
```

```
Compare-And-Swap (CAS) — the hardware instruction behind every Atomic class:

   do {
       oldValue = read(address);           // 1. read the current value
       newValue = oldValue + 1;            // 2. compute the new value
   } while (!CAS(address, oldValue, newValue));   // 3. write ONLY IF unchanged
                                                   //    else loop and retry

   A single CPU instruction (LOCK CMPXCHG on x86) — no OS involvement,
   no thread parking, no context switch.
```

| | `synchronized` | `AtomicInteger` (CAS) |
|---|---|---|
| Blocking | ✅ Threads park | ❌ Threads spin and retry |
| Context switches | Yes, under contention | None |
| Best under | High contention, long critical sections | Low-to-moderate contention, single variable |
| Risk | Deadlock | **Livelock** under extreme contention |
| Scope | Any block of code | One variable at a time |

> [!NOTE]
> **CAS is optimistic locking; `synchronized` is pessimistic.** CAS assumes the conflict is unlikely and retries when it is wrong; `synchronized` assumes conflict and excludes everyone upfront. Under very high contention CAS retries can dominate, which is why Java 8 added `LongAdder` — it spreads the count across multiple cells and sums them on read. That progression (synchronized → Atomic → LongAdder) is a satisfying arc to walk an interviewer through.

---

### 6.6 Lock Granularity — and What Never to Synchronize On

#### Choose the Narrowest Lock That Is Still Correct

```java
// ❌ Coarse — the whole method is serialized, including the slow I/O
public synchronized void process(Order order) {
    validate(order);                   // 1ms  — needs no lock
    String data = callRemoteApi();     // 500ms — needs no lock, and BLOCKS EVERYONE
    sharedCache.put(order.getId(), data);   // 0.01ms — the ONLY part needing the lock
}

// ✅ Fine-grained — the lock is held for microseconds
public void process(Order order) {
    validate(order);
    String data = callRemoteApi();
    synchronized (cacheLock) {         // lock ONLY the shared mutation
        sharedCache.put(order.getId(), data);
    }
}
```

> [!IMPORTANT]
> **Never hold a lock across I/O.** A 500ms remote call inside a `synchronized` method means every other thread queues behind it, turning a concurrent service into a serial one — and if the remote call hangs, every thread hangs with it. "Do the slow work outside the lock, mutate inside it" is one of the most practically useful rules in concurrent programming.

#### Lock Striping

```java
// One lock for the whole map → all threads contend
private final Map<String, Patient> cache = new HashMap<>();
private final Object lock = new Object();

// ✅ N locks, each guarding a slice → N× the concurrency
private final Object[] locks = new Object[16];
private Object lockFor(String key) {
    return locks[(key.hashCode() & 0x7FFFFFFF) % locks.length];   // ⭐ mask, not Math.abs
}
```

> [!NOTE]
> **This is exactly what `ConcurrentHashMap` does internally** — Java 7 with 16 explicit segments, Java 8 with a lock on each bin's head node. You will almost never hand-roll striping, but recognising it as the idea behind `ConcurrentHashMap` shows you understand *why* it outperforms `Collections.synchronizedMap`. Note the `& 0x7FFFFFFF` rather than `Math.abs()` — Day 2 §2.6 explains why.

#### Four Things You Must Never Lock On

```java
// ❌ 1. A String literal — interned and shared JVM-wide.
//        Unrelated library code locking on the same literal deadlocks with you.
synchronized ("lock") { … }

// ❌ 2. A boxed primitive — the Integer cache means unrelated code shares the object.
private Integer lock = 1;
synchronized (lock) { … }

// ❌ 3. A reassignable field — different threads may lock on DIFFERENT objects.
private Object lock = new Object();
void bad() { synchronized (lock) { lock = new Object(); } }   // mutual exclusion GONE

// ❌ 4. A publicly accessible object — any external code can lock it and block you.
public final List<String> items = new ArrayList<>();
synchronized (items) { … }        // a caller can do the same and deadlock you

// ✅ The correct idiom: a private, final, dedicated lock object
private final Object lock = new Object();
synchronized (lock) { … }
```

> [!CAUTION]
> **`private final Object lock = new Object()` is the answer to "what should you synchronize on?"** — `private` so no external code can acquire it, `final` so it can never be reassigned, and a dedicated object so it is not shared through interning or caching. Synchronizing on `this` is the common alternative, and its weakness is precisely point 4: `this` is public, so any caller holding a reference to your object can lock it.

---

### 6.7 When `volatile` Alone Is Enough

`volatile` is correct in exactly three situations. Outside them you need a lock or an atomic class — and being able to state the boundary precisely is the mark of someone who has actually used it.

```java
// ✅ 1. A STATUS FLAG written by one thread, read by others
private volatile boolean shutdownRequested = false;
public void shutdown() { shutdownRequested = true; }        // single write, no read-modify-write
public void run() { while (!shutdownRequested) { work(); } }

// ✅ 2. SAFE PUBLICATION of an immutable object
private volatile Config config;                              // whole-object swap
public void reload() { config = loadConfig(); }              // readers see a complete Config
public Config get() { return config; }

// ✅ 3. The DOUBLE-CHECKED LOCKING guard (§6.4)
private static volatile Singleton instance;
```

```java
// ❌ NOT enough — every one of these is read-modify-write
private volatile int count;
count++;                              // read, add, write — three operations
count = count + 1;                    // identical problem
if (count < MAX) count++;             // check-then-act on top of it

// ✅ Use an atomic class instead
private final AtomicInteger count = new AtomicInteger();
count.incrementAndGet();
count.updateAndGet(c -> c < MAX ? c + 1 : c);
```

| Test | If yes → |
|------|----------|
| Does the new value depend on the old one? | ❌ `volatile` is **not** enough |
| Are two or more variables updated together? | ❌ Not enough — you need a lock |
| Is it a single write of an independent value? | ✅ `volatile` is sufficient |
| Do you only need visibility, not exclusion? | ✅ `volatile` is sufficient |

> [!IMPORTANT]
> **The one-line rule: `volatile` guarantees visibility, never atomicity.** If the write depends on the current value, or spans more than one field, you need `synchronized`, a `Lock`, or an `Atomic` class. Every misuse of `volatile` in production reduces to someone assuming it made a compound operation safe.

---

## 7. Deadlock, Livelock & Starvation

### 7.1 Deadlock (with Code + Diagram)

**Deadlock** occurs when two or more threads are **forever waiting for each other** to release locks.

```java
// ❌ CLASSIC DEADLOCK
Object lockA = new Object();
Object lockB = new Object();

Thread t1 = new Thread(() -> {
    synchronized (lockA) {           // T1 acquires lockA ✅
        System.out.println("T1: holding lockA, waiting for lockB");
        try { Thread.sleep(100); } catch (InterruptedException e) {}
        synchronized (lockB) {       // T1 WAITING for lockB ⏳ (T2 has it!)
            System.out.println("T1: got both locks");
        }
    }
});

Thread t2 = new Thread(() -> {
    synchronized (lockB) {           // T2 acquires lockB ✅
        System.out.println("T2: holding lockB, waiting for lockA");
        try { Thread.sleep(100); } catch (InterruptedException e) {}
        synchronized (lockA) {       // T2 WAITING for lockA ⏳ (T1 has it!)
            System.out.println("T2: got both locks");
        }
    }
});

t1.start(); t2.start();
// DEADLOCK! Both threads wait forever.
```

**Deadlock visualization**:
```
      Thread 1                      Thread 2
    ┌──────────┐                  ┌──────────┐
    │ Holds: A │──── wants B ────►│ Holds: B │
    │ Wants: B │◄─── wants A ────│ Wants: A │
    └──────────┘                  └──────────┘
         ↑                              ↑
         └──── CIRCULAR WAIT ──────────┘
                  DEADLOCK! 💀
```

**Four conditions for deadlock** (ALL must be true):
1. **Mutual Exclusion** — at least one resource is held in non-sharable mode
2. **Hold and Wait** — a thread holds one resource and waits for another
3. **No Preemption** — resources can't be forcibly taken away
4. **Circular Wait** — a circular chain of threads, each waiting for the next

### 7.2 How to Detect and Prevent Deadlock

**Detection**:
- `jstack <pid>` — JVM tool that dumps all thread states and detects deadlocks
- `ThreadMXBean.findDeadlockedThreads()` — programmatic detection
- Thread dump analysis (look for "BLOCKED" threads in circular dependency)

**Prevention**:
```java
// ✅ FIX: Always acquire locks in the SAME ORDER
// Both threads acquire lockA first, then lockB — no circular wait possible

Thread t1 = new Thread(() -> {
    synchronized (lockA) {
        synchronized (lockB) {
            System.out.println("T1: got both");
        }
    }
});

Thread t2 = new Thread(() -> {
    synchronized (lockA) {       // Same order as T1: A first, then B
        synchronized (lockB) {
            System.out.println("T2: got both");
        }
    }
});
```

**Prevention strategies**:
1. **Lock ordering** — always acquire locks in a consistent global order
2. **Lock timeout** — use `tryLock(timeout)` with `ReentrantLock` (covered Day 7)
3. **Avoid nested locks** — minimize scenarios where one synchronized block contains another
4. **Use higher-level concurrency** — `ConcurrentHashMap`, `AtomicInteger`, `ExecutorService`

### 7.3 Livelock

Threads are **not blocked** but **can't make progress** because they keep responding to each other in a loop.

**Analogy**: Two people in a hallway. Both step left to let the other pass. Then both step right. Then both step left again. They keep moving but never get past each other.

```java
// Livelock example (simplified)
while (otherThread.isWaiting()) {
    // Release my lock and retry
    releaseLock();
    Thread.sleep(random);   // Wait and try again
    // But the other thread does the same! Infinite retry loop.
}
```

### 7.4 Starvation

A thread **never gets CPU time** because higher-priority threads always run first, or other threads always hold the locks it needs.

**Causes**: Thread priority abuse, long-held synchronized blocks, unfair lock policies.

**Fix**: Use fair locks (`new ReentrantLock(true)`) which guarantee FIFO ordering.

---

### 7.5 Reading a Thread Dump — Diagnosing a Hung Application

Interviewers at experienced level ask *"production is hung, what do you do?"* This section is the answer.

#### Taking the Dump

```bash
jps -l                          # find the PID of your Java process
jstack <pid> > dump.txt         # capture a thread dump
jstack -l <pid>                 # -l adds lock ownership info — use this one
kill -3 <pid>                   # alternative: sends SIGQUIT, dump goes to stdout
```

Take **three dumps about ten seconds apart**. One dump shows a snapshot; three show whether a thread is *stuck* or merely *busy*.

#### Anatomy of a Dump Entry

```
"http-nio-8080-exec-5" #42 daemon prio=5 tid=0x00007f8 nid=0x1a03 BLOCKED [0x00007000]
   java.lang.Thread.State: BLOCKED (on object monitor)
        at com.health.service.AdmissionService.admit(AdmissionService.java:88)
        - waiting to lock <0x000000076b2f5c18> (a java.lang.Object)     ← WANTS this
        - locked <0x000000076b2f5c30> (a java.lang.Object)              ← HOLDS this
        at com.health.web.AdmissionController.post(AdmissionController.java:34)
```

| Field | Meaning |
|-------|---------|
| `"name"` | The thread name — this is why naming threads matters |
| `daemon` | Whether it blocks JVM shutdown |
| `Thread.State` | The state at the moment of the dump |
| `waiting to lock <id>` | The monitor this thread wants |
| `locked <id>` | Monitors this thread already holds |

#### Mapping States to Causes

| State in the dump | What it means | Usually caused by |
|-------------------|---------------|-------------------|
| `RUNNABLE` | Executing, or blocked on I/O (the JVM cannot tell) | Real work, or a socket read |
| `BLOCKED (on object monitor)` | Waiting to enter a `synchronized` block | Lock contention or deadlock |
| `WAITING (on object monitor)` | Inside `wait()`, `join()`, `park()` | Waiting for a `notify()` |
| `TIMED_WAITING` | `sleep(n)`, `wait(n)`, `poll(timeout)` | Polling, or a timed wait |

> [!IMPORTANT]
> **`BLOCKED` and `WAITING` mean genuinely different things, and the distinction is a common interview question.** `BLOCKED` means the thread is trying to acquire a monitor another thread holds — it is *competing*. `WAITING` means the thread voluntarily released the monitor and is *cooperating*, waiting for a signal. A dozen threads `BLOCKED` on one monitor is a contention problem; a dozen `WAITING` is usually normal (an idle thread pool).

#### The JVM Finds Deadlocks For You

```
Found one Java-level deadlock:
=============================
"Thread-1":
  waiting to lock monitor 0x00007f8 (object 0x76b2f5c18, a java.lang.Object),
  which is held by "Thread-0"
"Thread-0":
  waiting to lock monitor 0x00007f9 (object 0x76b2f5c30, a java.lang.Object),
  which is held by "Thread-1"

Java stack information for the threads listed above:
...
Found 1 deadlock.
```

> [!TIP]
> **`jstack` detects and prints monitor deadlocks automatically** — you do not have to trace the cycle by hand. It finds `synchronized` and `ReentrantLock` cycles. It **cannot** detect deadlocks caused by database row locks, distributed locks, or a thread pool exhausted by tasks waiting on other tasks in the same pool — those look like a lot of harmless-seeming `WAITING` threads. Knowing what the tool *cannot* see is the senior-level half of this answer.

#### The Diagnostic Playbook

```
Symptom: the application is hung / requests time out
  ├─ Take 3 thread dumps 10s apart
  ├─ Search for "Found one Java-level deadlock"        → deadlock: fix lock ordering
  ├─ Many threads BLOCKED on the SAME monitor id       → contention: narrow the lock
  ├─ All pool threads in the same app method, RUNNABLE → a slow downstream call
  │                                                      → add a timeout + circuit breaker
  ├─ Same stack in all 3 dumps, state RUNNABLE         → an infinite loop
  └─ Thread count growing between dumps                → a thread leak: no pool, or no shutdown

Symptom: one core pegged at 100%
  ├─ top -H -p <pid>  → find the hot native thread id
  ├─ printf '%x\n' <tid>  → convert to hex
  └─ Match `nid=0x...` in the dump  → that is the offending thread
```

> [!TIP]
> **From Your Project**: The `top -H` → hex → `nid` technique is the one to describe if you are asked how you would find a CPU-spinning thread. It is also exactly how you would identify the Java 7 `HashMap` resize infinite loop from Day 4 §4.11 — a thread `RUNNABLE` inside `HashMap.get()` across all three dumps, burning one core and never returning. Connecting a diagnostic technique to a specific bug you can name makes the answer land.

---

### 7.6 Deadlock Prevention in Practice

The four Coffman conditions are theory. These are the four techniques you would actually apply.

#### 1. Lock Ordering — The Most Practical Fix

```java
// ❌ Deadlock: transfer(A,B) and transfer(B,A) run concurrently
void transfer(Account from, Account to, BigDecimal amount) {
    synchronized (from) {
        synchronized (to) { … }          // opposite order in the other call
    }
}

// ✅ Always acquire in a GLOBAL, CONSISTENT order
void transfer(Account from, Account to, BigDecimal amount) {
    Account first  = from.getId() < to.getId() ? from : to;      // deterministic
    Account second = from.getId() < to.getId() ? to   : from;
    synchronized (first) {
        synchronized (second) { … }      // ⭐ every thread uses the SAME order
    }
}
```

> [!IMPORTANT]
> **A global lock ordering eliminates the circular-wait condition, and circular wait is the one of the four Coffman conditions you can actually remove.** Mutual exclusion is inherent to locks, hold-and-wait is hard to avoid, and preemption is unavailable for intrinsic locks. Ordering is the practical answer, and it is what real systems do.

#### 2. Timeout — Fail Instead of Hanging

```java
// ReentrantLock offers what synchronized cannot: a bounded wait (Day 7)
if (lock.tryLock(500, TimeUnit.MILLISECONDS)) {
    try { … } finally { lock.unlock(); }
} else {
    throw new ResourceBusyException("Could not acquire lock in time");
}
```

> [!NOTE]
> **`synchronized` has no timeout and cannot be interrupted.** Once a thread starts waiting for an intrinsic lock, it waits forever — nothing can rescue it. This is the single strongest argument for `ReentrantLock`, and it is the point to make when asked "why would you use `ReentrantLock` over `synchronized`?"

#### 3. Avoid Nested Locks Entirely

```java
// ✅ No nesting → no cycle possible → deadlock is structurally impossible
void transfer(Account from, Account to, BigDecimal amount) {
    synchronized (from) { from.debit(amount); }        // acquire, release
    synchronized (to)   { to.credit(amount); }         // acquire, release
    // ⚠️ but now the transfer is not atomic — a reader may see money in neither account.
}
```

The honest trade-off is worth stating: removing nesting removes deadlock but also removes atomicity. Real systems solve this at the transaction layer (the database holds both row locks) rather than with in-memory locks — which is exactly what `@Transactional` does in your Healthcare service.

#### 4. Open Calls — Never Call Out While Holding a Lock

```java
// ❌ Calls unknown code while holding a lock — that code may lock something else
synchronized (this) {
    listener.onEvent(event);       // what does this listener lock? You cannot know.
}

// ✅ Snapshot inside the lock, call outside it
List<Listener> snapshot;
synchronized (this) { snapshot = new ArrayList<>(listeners); }
for (Listener l : snapshot) l.onEvent(event);        // ⭐ an "open call"
```

> [!TIP]
> **An "open call" is a method invocation made while holding no locks.** Structuring code so that all calls to external or overridable code are open calls is the most reliable structural defence against deadlock, because it makes lock cycles impossible to construct accidentally. This is Goetz's terminology in *Java Concurrency in Practice*, and using it precisely signals that you have read the standard reference.

---

## 8. Inter-Thread Communication: wait/notify/notifyAll

### 8.1 Why wait/notify?

Sometimes threads need to **coordinate**: "Thread A, pause until Thread B prepares the data, then resume."

Without wait/notify, you'd do **busy waiting** (polling), which wastes CPU:
```java
// ❌ BUSY WAITING — wastes CPU cycles
while (!dataReady) {
    // Continuously checks — burns CPU doing nothing useful!
}
```

### 8.2 How wait/notify Works (Monitor Model)

`wait()`, `notify()`, and `notifyAll()` are methods of the **Object** class. They MUST be called inside a `synchronized` block on the same object.

```java
synchronized (sharedObject) {
    while (!condition) {
        sharedObject.wait();      // Release lock and go to WAITING state
    }
    // Condition met — proceed
}

// Another thread:
synchronized (sharedObject) {
    // Change the condition
    condition = true;
    sharedObject.notify();        // Wake up ONE waiting thread
    // or: sharedObject.notifyAll();  // Wake up ALL waiting threads
}
```

**Flow**:
```
Thread A (Consumer):
  1. Acquires lock on sharedObject
  2. Checks condition — false
  3. Calls wait() → RELEASES lock, enters WAITING state
  
Thread B (Producer):
  4. Acquires lock on sharedObject (available because A released it)
  5. Produces data, sets condition = true
  6. Calls notify() → moves Thread A from Wait Set to Entry Set
  7. Releases lock (exits synchronized block)
  
Thread A:
  8. Reacquires lock (was moved to Entry Set by notify)
  9. Rechecks condition — true ✅
  10. Proceeds to consume data
```

> [!CAUTION]
> **Three rules of wait/notify**:
> 1. Must be called inside `synchronized` block — otherwise `IllegalMonitorStateException`
> 2. Always call `wait()` in a **while loop** (not `if`) — because of spurious wakeups
> 3. Prefer `notifyAll()` over `notify()` — `notify()` wakes only ONE thread, which might not be the one that needs to wake up

### 8.3 Producer-Consumer Pattern

The classic multithreading problem — one thread produces data, another consumes it, coordinated via a shared buffer.

```java
class SharedBuffer {
    private final Queue<Integer> buffer = new LinkedList<>();
    private final int capacity;
    
    public SharedBuffer(int capacity) {
        this.capacity = capacity;
    }
    
    // Producer adds items
    public synchronized void produce(int item) throws InterruptedException {
        while (buffer.size() == capacity) {
            System.out.println("Buffer FULL — Producer waiting...");
            wait();   // Release lock, wait for consumer to consume
        }
        
        buffer.add(item);
        System.out.println("Produced: " + item + " | Buffer size: " + buffer.size());
        notifyAll();   // Wake up consumers (and other producers)
    }
    
    // Consumer removes items
    public synchronized int consume() throws InterruptedException {
        while (buffer.isEmpty()) {
            System.out.println("Buffer EMPTY — Consumer waiting...");
            wait();   // Release lock, wait for producer to produce
        }
        
        int item = buffer.poll();
        System.out.println("Consumed: " + item + " | Buffer size: " + buffer.size());
        notifyAll();   // Wake up producers (and other consumers)
        return item;
    }
}

// Usage:
SharedBuffer buffer = new SharedBuffer(5);

Thread producer = new Thread(() -> {
    for (int i = 1; i <= 10; i++) {
        try { buffer.produce(i); } catch (InterruptedException e) {}
    }
});

Thread consumer = new Thread(() -> {
    for (int i = 1; i <= 10; i++) {
        try { buffer.consume(); } catch (InterruptedException e) {}
    }
});

producer.start();
consumer.start();
```

> [!TIP]
> **From Your Project**: In the Healthcare project, a producer-consumer pattern could model incoming patient admission requests (producer — from the frontend) and a background processing thread (consumer — performs validation, creates E-Chart, triggers DocuSign). A `BlockingQueue` (Day 7) is the modern way to implement this.

### 8.4 Spurious Wakeups

A thread can wake up from `wait()` **without being notified** — this is called a **spurious wakeup**. It's a known behavior of most OS implementations.

```java
// ❌ WRONG — using if (might miss spurious wakeup)
synchronized (obj) {
    if (!condition) {
        obj.wait();    // May wake up spuriously — condition might still be false!
    }
    // Might proceed with false condition!
}

// ✅ CORRECT — always use while loop
synchronized (obj) {
    while (!condition) {   // Re-check after every wakeup
        obj.wait();
    }
    // Condition is guaranteed true here
}
```

---

### 8.5 Beyond `wait`/`notify` — Why It Is Legacy, and What Replaced It

`wait`/`notify` is still asked about constantly, but you should never write it in new code. Knowing both facts — and being able to say why — is the complete answer.

#### The Four Problems

```java
// The canonical, correct wait/notify — note how much ceremony correctness requires
synchronized (lock) {
    while (!condition) {        // ⭐ while, never if (spurious wakeups)
        lock.wait();            // ⭐ must hold the monitor, or IllegalMonitorStateException
    }
    doWork();
}
synchronized (lock) {
    condition = true;
    lock.notifyAll();           // ⭐ notifyAll, not notify (lost-wakeup risk)
}
```

| Problem | Consequence |
|---------|-------------|
| **One wait set per monitor** | Producers and consumers wait in the *same* set, so `notifyAll()` wakes everybody, including threads that cannot proceed |
| **`notify()` is a lost-wakeup hazard** | It wakes one *arbitrary* thread — possibly one whose condition is still false, while the right thread sleeps on |
| **No timeout on lock acquisition** | Entering the `synchronized` block itself cannot time out |
| **Easy to misuse** | Forget `while`, forget the monitor, use `notify` instead of `notifyAll` — all compile fine and fail intermittently |

> [!IMPORTANT]
> **`notify()` vs `notifyAll()` is the classic question.** `notify()` wakes one arbitrary waiting thread; `notifyAll()` wakes all of them, and they re-contend for the lock. `notify()` is only safe when *every* waiting thread is waiting for the identical condition and any one of them can proceed — a precondition that is easy to state and hard to guarantee as code evolves. **Default to `notifyAll()`**; the cost is a thundering herd, the cost of being wrong with `notify()` is a permanent hang.

#### The Modern Replacements

```java
// ── 1. BlockingQueue — replaces producer-consumer entirely ────────────
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(100);

// Producer — blocks when full
queue.put(task);

// Consumer — blocks when empty
Task t = queue.take();

// That is the ENTIRE producer-consumer implementation. No locks, no wait,
// no notify, no while loop, no spurious-wakeup handling.
```

```java
// ── 2. Lock + Condition — multiple wait sets per lock ─────────────────
private final ReentrantLock lock = new ReentrantLock();
private final Condition notFull  = lock.newCondition();    // ⭐ separate wait sets
private final Condition notEmpty = lock.newCondition();

public void put(Task t) throws InterruptedException {
    lock.lock();
    try {
        while (isFull()) notFull.await();       // waits in the notFull set only
        enqueue(t);
        notEmpty.signal();                      // ⭐ wakes ONLY a consumer
    } finally {
        lock.unlock();                          // ⭐ ALWAYS in finally
    }
}
```

| | `synchronized` + `wait`/`notify` | `ReentrantLock` + `Condition` |
|---|---|---|
| Wait sets per lock | Exactly one | **As many as you create** |
| Wake a specific group | ❌ Impossible | ✅ `notFull.signal()` |
| Timeout on acquisition | ❌ | ✅ `tryLock(timeout)` |
| Interruptible acquisition | ❌ | ✅ `lockInterruptibly()` |
| Fairness option | ❌ | ✅ `new ReentrantLock(true)` |
| Lock release | Automatic on block exit | **Manual — `finally` is mandatory** |

> [!CAUTION]
> **`Condition.await()` still needs a `while` loop.** Multiple wait sets remove the "woke the wrong group" problem, but spurious wakeups remain possible and another thread may consume the condition between the signal and your reacquisition of the lock. The `while (condition) await();` idiom is non-negotiable in both APIs.

```java
// ── 3. Higher-level synchronizers (Day 7) ─────────────────────────────
CountDownLatch  latch   = new CountDownLatch(3);   // wait for N events, one-shot
CyclicBarrier   barrier = new CyclicBarrier(3);    // N threads meet, reusable
Semaphore       permits = new Semaphore(10);       // limit concurrent access
CompletableFuture.supplyAsync(...).thenApply(...); // async composition
```

> [!TIP]
> **The interview answer in one sentence**: *"`wait`/`notify` is the low-level primitive. In production I use `BlockingQueue` for producer-consumer, `Lock` with named `Condition`s when I need multiple wait sets, and the `java.util.concurrent` synchronizers for coordination — because they are harder to get wrong and support timeouts and interruption."* Then be ready to write the `wait`/`notify` version correctly anyway, because that is what they will ask you to code.

#### `wait()` vs `sleep()` — The Perennial Question

| | `wait()` | `sleep()` |
|---|---|---|
| **Defined on** | `Object` | `Thread` |
| **Releases the monitor?** | ✅ **Yes** | ❌ **No** — keeps holding it |
| **Requires a lock?** | ✅ Must hold the monitor | ❌ Callable anywhere |
| **Wakes on** | `notify`/`notifyAll`, timeout, interrupt | Timeout, interrupt |
| **Purpose** | Inter-thread coordination | Pausing execution |
| **Thread state** | `WAITING` / `TIMED_WAITING` | `TIMED_WAITING` |

> [!CAUTION]
> **`sleep()` inside a `synchronized` block holds the lock the entire time** — every other thread stays blocked while you sleep. This is why `Thread.sleep()` in a retry loop inside a synchronized method is such a damaging pattern: you have serialized the application *and* added latency. If you must wait while holding state, use `wait(timeout)`, which releases the monitor.

---

### 8.6 Producer-Consumer — Three Implementations Compared

This is the most commonly requested concurrency coding exercise. Be able to write all three and explain the progression.

#### Version 1 — `wait`/`notify` (what interviewers ask you to write)

```java
public class BoundedBuffer<T> {
    private final Queue<T> queue = new LinkedList<>();
    private final int capacity;
    private final Object lock = new Object();      // private final — §6.6

    public BoundedBuffer(int capacity) { this.capacity = capacity; }

    public void put(T item) throws InterruptedException {
        synchronized (lock) {
            while (queue.size() == capacity) {     // ⭐ while, not if
                lock.wait();                        // releases the monitor
            }
            queue.offer(item);
            lock.notifyAll();                       // ⭐ notifyAll, not notify
        }
    }

    public T take() throws InterruptedException {
        synchronized (lock) {
            while (queue.isEmpty()) {
                lock.wait();
            }
            T item = queue.poll();
            lock.notifyAll();
            return item;
        }
    }
}
```

| Line | Why it must be that way |
|------|------------------------|
| `while`, not `if` | Spurious wakeups exist, and another thread may consume the item between the notify and your reacquisition |
| `notifyAll`, not `notify` | Producers and consumers share one wait set — `notify` might wake a producer when only a consumer can proceed, and everyone sleeps forever |
| Inside `synchronized` | `wait`/`notify` throw `IllegalMonitorStateException` without the monitor |
| `lock.wait()`, not `Thread.sleep()` | `wait` releases the monitor; `sleep` holds it and deadlocks the buffer |

#### Version 2 — `ReentrantLock` + Two `Condition`s

```java
public class BoundedBuffer<T> {
    private final Queue<T> queue = new LinkedList<>();
    private final int capacity;
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull  = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();

    public void put(T item) throws InterruptedException {
        lock.lock();
        try {
            while (queue.size() == capacity) notFull.await();
            queue.offer(item);
            notEmpty.signal();              // ⭐ wakes exactly one CONSUMER
        } finally {
            lock.unlock();                  // ⭐ finally is mandatory
        }
    }

    public T take() throws InterruptedException {
        lock.lock();
        try {
            while (queue.isEmpty()) notEmpty.await();
            T item = queue.poll();
            notFull.signal();               // ⭐ wakes exactly one PRODUCER
            return item;
        } finally {
            lock.unlock();
        }
    }
}
```

**What improved**: separate wait sets mean `signal()` (waking one thread) is now safe and precise — a producer signals a consumer, never another producer. No thundering herd.

#### Version 3 — `BlockingQueue` (what you actually ship)

```java
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(100);

// Producer
queue.put(task);        // blocks while full

// Consumer
Task t = queue.take();  // blocks while empty
```

> [!IMPORTANT]
> **The progression is the point.** Version 1 shows you understand the primitives; version 2 shows you know their limitations and the modern `Lock` API; version 3 shows engineering judgement — you know the JDK already solved this and you do not hand-roll concurrency in production. Presenting all three, in that order, is a far stronger answer than any one of them alone.

#### `BlockingQueue`'s Four Method Families

| Operation | Throws | Returns special | **Blocks** | Times out |
|-----------|--------|----------------|-----------|-----------|
| Insert | `add(e)` | `offer(e)` → `false` | **`put(e)`** | `offer(e, t, unit)` |
| Remove | `remove()` | `poll()` → `null` | **`take()`** | `poll(t, unit)` |
| Examine | `element()` | `peek()` → `null` | — | — |

> [!CAUTION]
> **`add`/`offer` do not block — only `put` does.** Using `offer()` on a full bounded queue silently drops the task and returns `false`, which is a data-loss bug if you ignore the return value. `put()` is what gives you backpressure. This overload trio mirrors the `Queue` families from Day 5 §2.7, and getting them confused is one of the most common concurrency mistakes.

#### Graceful Shutdown — The Poison Pill

```java
private static final Task POISON = new Task("STOP");

// Producer, when finished
for (int i = 0; i < consumerCount; i++) queue.put(POISON);   // one per consumer

// Consumer loop
while (true) {
    Task t = queue.take();
    if (t == POISON) break;          // ⭐ terminate cleanly
    process(t);
}
```

> [!TIP]
> **The poison-pill pattern is the standard answer to "how do you stop consumer threads cleanly?"** The alternative — interrupting them — risks losing an in-flight task. The pill flows through the queue in order, so every task queued before it is processed first. Send exactly one pill per consumer, since each consumer takes one and exits.

---

### 8.7 Thread-Safety Scenario Workshop

Interviewers love *"is this code thread-safe?"* Here are the cases that come up, with the reasoning that earns the marks.

#### Scenario 1 — Is This Spring Service Thread-Safe?

```java
@Service
public class AdmissionService {
    private final PatientRepository repo;        // ✅ final, injected once
    private int processedCount = 0;              // ❌ MUTABLE SHARED STATE

    public void admit(AdmissionRequest req) {
        repo.save(toEntity(req));
        processedCount++;                        // ❌ race across every request thread
    }
}
```

**Answer**: No. The bean is a singleton, so one instance serves every concurrent request. `processedCount++` is a read-modify-write across threads — increments are lost. The fix depends on what the counter is for:

```java
private final AtomicInteger processedCount = new AtomicInteger();   // ✅ if you need it
processedCount.incrementAndGet();
// ✅ Better still: use Micrometer's Counter — metrics belong in the metrics system
```

> [!IMPORTANT]
> **"Spring beans are singletons, so instance fields are shared across all request threads"** is the single most useful sentence for this genre of question. Injected dependencies are fine because they are `final` and themselves stateless. Any *mutable* instance field in a `@Service`, `@Component` or `@RestController` is a bug.

#### Scenario 2 — Is This Lazy Initialization Safe?

```java
private Map<String, String> cache;
public Map<String, String> getCache() {
    if (cache == null) {                          // ❌ check-then-act
        cache = loadFromDatabase();               // two threads → two loads
    }
    return cache;                                  // ❌ and possible partial publication
}
```

**Answer**: No, on two counts — duplicated work, and the visibility problem from §6.4 (another thread may see a non-null but incompletely-published map). Fixes, in increasing order of quality:

```java
public synchronized Map<String,String> getCache() { … }    // ✅ correct, serializes every read
private static class Holder { static final Map<String,String> C = load(); }   // ✅✅ best
```

#### Scenario 3 — Is `SimpleDateFormat` as a Static Field Safe?

```java
private static final SimpleDateFormat FMT = new SimpleDateFormat("yyyy-MM-dd");
public String format(Date d) { return FMT.format(d); }    // ❌ NOT thread-safe
```

**Answer**: No. `SimpleDateFormat` holds mutable parsing state (`Calendar`) in an instance field, so concurrent calls corrupt each other — producing wrong dates rather than an exception, which makes it far more dangerous than a crash. Use `DateTimeFormatter` (immutable, Java 8+), or confine one instance per thread with `ThreadLocal`.

#### Scenario 4 — Is This Double-Check Safe?

```java
private volatile boolean initialized = false;
private Config config;

public Config get() {
    if (!initialized) {
        synchronized (this) {
            if (!initialized) {
                config = new Config();      // ❌ config is NOT volatile
                initialized = true;         // the volatile write happens AFTER
            }
        }
    }
    return config;                          // ⚠️ may read a stale config
}
```

**Answer**: This one is actually **safe**, and explaining why demonstrates real understanding. The `volatile` write to `initialized` happens-after the `config` assignment in program order, and a volatile write flushes *everything* written before it. A reader that sees `initialized == true` is therefore guaranteed to see the fully-constructed `config`. Reverse the two assignment lines, however, and it breaks immediately.

> [!TIP]
> **This is the "volatile piggybacking" pattern**: a single volatile variable can safely publish other non-volatile data written before it. It is subtle and easy to break during a refactor, so prefer making the reference itself `volatile` — but recognising *why* the original works is exactly the kind of memory-model reasoning that distinguishes a senior answer.

#### Scenario 5 — Which of These Need Synchronization?

```java
private final List<String> log = new ArrayList<>();          // ❌ needs it
private final List<String> log = new CopyOnWriteArrayList<>(); // ✅ safe
private final int maxRetries = 3;                            // ✅ final primitive
private final String name = "service";                       // ✅ immutable
private final Map<String,String> cache = new ConcurrentHashMap<>(); // ✅ safe individually
private final Patient defaultPatient = new Patient("P-0");   // ⚠️ safe only if Patient is immutable
private static int counter;                                  // ❌ needs it
```

> [!CAUTION]
> **`private final Map<String,String> cache = new ConcurrentHashMap<>()` is safe for individual operations, not for compound ones.** The `final` reference guarantees safe publication of the map; `ConcurrentHashMap` guarantees each method is atomic. Neither makes `if (!cache.containsKey(k)) cache.put(k, v)` atomic — §1.10 of Day 5 and Mistake 9 of Day 5 cover exactly this.

#### The Checklist to Run in Your Head

```
1. Is there mutable state?              No  → thread-safe, done.
2. Is it shared between threads?        No  → confined, thread-safe.
3. Is it immutable (final + no setters)? Yes → thread-safe.
4. Is every access a SINGLE atomic op?   Yes → an Atomic class or concurrent collection is enough.
5. Otherwise                                 → you need a lock, and the narrowest one that is correct.
```

> [!TIP]
> **From Your Project**: Walking through the Healthcare service with this checklist is a strong project answer — the controllers and services are stateless (step 1 ends it), the DTOs are effectively immutable (step 3), the shared patient cache is a `ConcurrentHashMap` accessed only via `computeIfAbsent` (step 4), and nothing needed an explicit lock. "We designed so that no explicit locking was required" is a much better answer than describing a clever synchronization scheme.

---

## 9. Common Mistakes & Anti-Patterns

### Mistake 1: Calling run() Instead of start()

```java
// ❌ NO NEW THREAD — runs in the current thread
Thread t = new Thread(() -> System.out.println(Thread.currentThread().getName()));
t.run();     // Prints "main" — no new thread created!

// ✅ Creates a new OS thread
t.start();   // Prints "Thread-0" — new thread!
```

### Mistake 2: Not Synchronizing Compound Operations

```java
// ❌ RACE CONDITION — "check-then-act" is not atomic
if (!map.containsKey(key)) {       // Thread 1 checks — key absent
    map.put(key, computeValue());  // Thread 2 might put between check and put!
}

// ✅ CORRECT — use atomic operations
map.putIfAbsent(key, computeValue());
// Or use ConcurrentHashMap.computeIfAbsent():
map.computeIfAbsent(key, k -> computeValue());
```

### Mistake 3: Using wait() Inside if Instead of while

```java
// ❌ BROKEN — spurious wakeup can bypass the condition
synchronized (buffer) {
    if (buffer.isEmpty()) {
        buffer.wait();     // Spurious wakeup → proceeds with empty buffer!
    }
    buffer.remove();        // 💥 NoSuchElementException!
}

// ✅ CORRECT — while loop re-checks after every wakeup
synchronized (buffer) {
    while (buffer.isEmpty()) {
        buffer.wait();
    }
    buffer.remove();        // ✅ Guaranteed non-empty
}
```

### Mistake 4: Calling wait/notify Without Holding the Lock

```java
// ❌ CRASH — wait() must be called inside synchronized block
Object lock = new Object();
lock.wait();    // 💥 IllegalMonitorStateException!

// ✅ CORRECT
synchronized (lock) {
    lock.wait();
}
```

### Mistake 5: Assuming volatile Makes count++ Thread-Safe

```java
// ❌ NOT THREAD-SAFE — volatile only ensures visibility, not atomicity
private volatile int count = 0;
count++;   // Still three operations: read, add, write!

// ✅ CORRECT — use AtomicInteger
private AtomicInteger count = new AtomicInteger(0);
count.incrementAndGet();   // Atomic!

// Or use synchronized:
private int count = 0;
public synchronized void increment() { count++; }
```

### Mistake 6: Synchronizing on Wrong Object or Changing Lock Object

```java
// ❌ BROKEN — synchronizing on a mutable reference
private String lock = "initial";

synchronized (lock) {
    lock = "changed";    // Lock object CHANGES — other threads sync on different object!
}

// ✅ CORRECT — use a final lock object
private final Object lock = new Object();

synchronized (lock) {
    // lock reference can never change — all threads use the same lock
}
```

### Mistake 7: Not Restoring Interrupt Flag

```java
// ❌ SWALLOWS the interrupt — calling code never knows
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    // Silently swallowed! 😱
}

// ✅ CORRECT — restore the interrupt flag
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();   // Re-set the flag
    // Now calling code can check isInterrupted() and respond
}
```

### Mistake 8: Using Thread.stop() for Termination

```java
// ❌ DEPRECATED & DANGEROUS — can leave objects in corrupt state
thread.stop();    // Abruptly stops thread, releases all locks instantly
// Objects guarded by those locks may be in incomplete/inconsistent state!

// ✅ CORRECT — cooperative interruption
thread.interrupt();
// In the thread:
while (!Thread.currentThread().isInterrupted()) {
    // do work
}
```

---

### Mistake 9: Creating a Thread Per Task

```java
// ❌ 10,000 requests → 10,000 threads → ~10GB of stack reservations → OOM
for (Request r : requests) {
    new Thread(() -> process(r)).start();
}

// ✅ Decouple task count from thread count
ExecutorService pool = Executors.newFixedThreadPool(
        Runtime.getRuntime().availableProcessors() * 2);
for (Request r : requests) pool.submit(() -> process(r));
pool.shutdown();
```
Each thread costs roughly 1MB of stack plus a kernel scheduling entity, and context-switching between thousands of threads consumes more CPU than the work itself. Worse, there is no backpressure: the loop never slows down, so a burst of load becomes `OutOfMemoryError: unable to create new native thread`. A pool bounds the thread count and queues the excess — which is why Day 7 is entirely about `ExecutorService`. (Virtual threads in Java 21 change this calculus, but service-based interviews are overwhelmingly on Java 8–17, so the pool answer is the expected one.)

---

### Mistake 10: Double-Checked Locking Without `volatile`

```java
// ❌ BROKEN — another thread can see a non-null, partially-constructed object
private static Config instance;
public static Config get() {
    if (instance == null) {
        synchronized (Config.class) {
            if (instance == null) instance = new Config();   // reorderable!
        }
    }
    return instance;
}

// ✅ volatile forbids the reordering
private static volatile Config instance;

// ✅✅ Better — no lock at all
private static class Holder { static final Config INSTANCE = new Config(); }
public static Config get() { return Holder.INSTANCE; }
```
`instance = new Config()` compiles to allocate → construct → assign, and the JIT may reorder the last two. A second thread hitting the outer `if` can then see a non-null reference to an object whose constructor has not run, and use uninitialized fields. `volatile` inserts the memory barrier that forbids the reordering. The initialization-on-demand holder idiom avoids the whole problem — the JVM already guarantees class initialization is lazy, thread-safe, and performed exactly once. See §6.4 for the full memory-model explanation.

---

## 10. Interview Questions & Answers

### Category A: Thread Basics (15 Questions)

---

**Q1 🟢: What is the difference between Process and Thread?**

**Answer**: A process is an independent program with its own memory space. A thread is a lightweight sub-unit within a process — threads share the process's heap memory but have their own stack. Thread creation is cheaper, and inter-thread communication is faster (shared memory) compared to inter-process communication (sockets, pipes).

---

**Q2 🟢: What are the two ways to create a thread in Java?**

**Answer**: (1) Extend `Thread` class and override `run()`. (2) Implement `Runnable` interface and pass it to `Thread` constructor. Implementing `Runnable` is preferred because Java is single-inheritance — implementing an interface doesn't prevent extending another class.

---

**Q3 🟢: What is the difference between start() and run()?**

**Answer**: `start()` creates a **new OS thread** and calls `run()` in that new thread. `run()` executes in the **current thread** like any normal method — no new thread is created. Always call `start()` for multithreading.

---

**Q4 🟡: Can we start a thread twice?**

**Answer**: No. Calling `start()` on an already-started thread throws `IllegalThreadStateException`. A thread can only go through its lifecycle once — from NEW to TERMINATED. To re-run the task, create a new `Thread` object.

---

**Q5 🟡: What are the different thread states in Java?**

**Answer**: Six states defined in `Thread.State` enum:
1. **NEW** — created but not started
2. **RUNNABLE** — running or ready to run
3. **BLOCKED** — waiting for monitor lock
4. **WAITING** — waiting indefinitely (`wait()`, `join()`)
5. **TIMED_WAITING** — waiting with timeout (`sleep(ms)`, `wait(ms)`)
6. **TERMINATED** — `run()` completed

---

**Q6 🟡: What is a daemon thread?**

**Answer**: A background service thread that doesn't prevent JVM from exiting. When all non-daemon threads finish, the JVM terminates — killing all daemon threads abruptly. Examples: Garbage Collector, Finalizer thread. Set via `thread.setDaemon(true)` BEFORE calling `start()`.

---

**Q7 🟡: What does join() do?**

**Answer**: `t.join()` makes the **calling thread** wait until thread `t` finishes execution. It's used to ensure one thread completes before another continues. `t.join(5000)` waits at most 5 seconds.

---

**Q8 🟡: What is the difference between sleep() and wait()?**

**Answer**:
| `sleep()` | `wait()` |
|-----------|----------|
| `Thread` class static method | `Object` class instance method |
| Does NOT release lock | **Releases the lock** |
| Wakes up after timeout | Wakes up by `notify()`/`notifyAll()` (or timeout) |
| Called anywhere | Must be inside `synchronized` block |
| For pausing execution | For inter-thread communication |

---

**Q9 🟡: What does yield() do?**

**Answer**: A hint to the thread scheduler that the current thread is willing to give up its CPU time. The scheduler may ignore it. Thread stays in RUNNABLE state. Rarely used in practice — not reliable for thread coordination.

---

**Q10 🟡: What is thread priority? Does it guarantee execution order?**

**Answer**: Threads have priority from 1 (MIN) to 10 (MAX), default 5 (NORM). It's a **hint** to the OS scheduler — NOT a guarantee. A low-priority thread may still run before high-priority ones. Never rely on priority for correctness; use synchronization.

---

**Q11 🟡: How to stop a thread gracefully?**

**Answer**: Use `thread.interrupt()` + cooperative checking:
```java
while (!Thread.currentThread().isInterrupted()) {
    // do work
}
```
Never use the deprecated `Thread.stop()` or `Thread.suspend()`. `stop()` releases all locks at an arbitrary point, leaving shared data half-updated. `suspend()` does the opposite: it keeps holding its locks while suspended, which easily causes deadlock. Since JDK 20 both just throw `UnsupportedOperationException`, and `suspend()` was removed entirely in JDK 23.

---

**Q12 🟡: What is the difference between `Runnable` and `Callable`?**

**Answer**:
| Runnable | Callable |
|----------|----------|
| `run()` returns `void` | `call()` returns a result (`V`) |
| Cannot throw checked exceptions | Can throw checked exceptions |
| `@FunctionalInterface` | `@FunctionalInterface` |
| Used with `Thread`, `ExecutorService` | Used with `ExecutorService` (returns `Future`) |

---

**Q13 🟡: What is `Thread.currentThread()`?**

**Answer**: A static method that returns a reference to the currently executing thread object. Used to get the name, ID, state, or interrupt status of the thread that is running this code.

---

**Q14 🟡: Predict the output:**
```java
Thread t = new Thread(() -> System.out.println("Hello"));
t.run();
t.run();
t.start();
```

**Answer**: Prints "Hello" **three times**. First two `run()` calls execute in the main thread (no new thread). Third `start()` creates a new thread and calls run(). Calling `run()` multiple times is allowed (it's just a method). But you can't call `start()` twice.

---

**Q15 🟡: What happens if an exception is thrown in a thread's run() method?**

**Answer**: The thread terminates. The exception is NOT propagated to the calling thread. If uncaught, the JVM calls the thread's `UncaughtExceptionHandler` (if set), then the default handler (which prints the stack trace to stderr). Other threads continue running unaffected.

---

### Category B: Synchronization (15 Questions)

---

**Q16 🟢: What is synchronization? Why is it needed?**

**Answer**: Synchronization controls access to shared resources by multiple threads. Without it, concurrent access causes **race conditions** — unpredictable, incorrect results because threads interleave their read-modify-write operations. `synchronized` ensures only one thread executes the critical section at a time.

---

**Q17 🟢: What is a race condition?**

**Answer**: When two or more threads access shared data concurrently, and the outcome depends on the unpredictable order of thread execution. Example: two threads doing `count++` — both read the same value, both add 1, both write back — one increment is lost.

---

**Q18 🟡: What is the difference between synchronized method and synchronized block?**

**Answer**: Synchronized method locks the **entire method** on `this` object (or `Class` for static). Synchronized block locks only the **specified section** on a specified object. Block is preferred because it minimizes lock hold time, improving concurrency. Block also allows locking on objects other than `this`.

---

**Q19 🟡: What is a monitor (intrinsic lock)?**

**Answer**: Every Java object has an associated monitor. When a thread enters a `synchronized` method/block, it acquires the object's monitor. Only one thread can hold the monitor at a time. Other threads trying to acquire it are BLOCKED. The monitor is released when the thread exits the synchronized section.

---

**Q20 🟡: Can two threads execute two different synchronized methods on the same object simultaneously?**

**Answer**: **No.** Both methods lock on the same object (`this`). When Thread 1 is in synchronized method A, Thread 2 trying to enter synchronized method B on the SAME object will be BLOCKED. They would need different lock objects to run in parallel.

---

**Q21 🟡: What is static synchronization?**

**Answer**: A `static synchronized` method locks on the **Class object** (`ClassName.class`), not on an instance. This means only one thread across ALL instances can execute any static synchronized method of that class at a time. Instance synchronized methods lock on `this` — a different lock.

---

**Q22 🟡: What is a reentrant lock?**

**Answer**: Java's intrinsic locks are reentrant — if a thread already holds a lock, it can enter another synchronized block that requires the same lock without deadlocking itself. The lock maintains an entry count; each `synchronized` entry increments it, each exit decrements it. The lock is released when the count reaches 0.

---

**Q23 🟡: Can a synchronized method and a non-synchronized method run at the same time on the same object?**

**Answer**: **Yes.** Non-synchronized methods do NOT acquire any lock, so they can execute freely regardless of who holds the monitor. This is a common source of bugs — if the non-synchronized method reads/writes shared data, it's not thread-safe.

---

**Q24 🔴: What is the difference between object-level and class-level locking?**

**Answer**: Object-level: `synchronized(this)` or instance `synchronized` method — each object has its own lock. Two threads can simultaneously execute on different objects. Class-level: `synchronized(MyClass.class)` or `static synchronized` method — one lock for the entire class. Only one thread across all instances can hold it. Use class-level for static shared resources.

---

**Q25 🟡: What happens if a synchronized method throws an exception?**

**Answer**: The lock is automatically released. The JVM ensures the monitor is released when the thread exits the synchronized method/block, whether normally or via exception. This is guaranteed — no manual cleanup needed.

---

**Q26 🟡: Does `sleep()` release the lock?**

**Answer**: **No.** `Thread.sleep()` pauses the thread but keeps holding any acquired locks. Other threads waiting for that lock remain BLOCKED. In contrast, `wait()` releases the lock.

---

**Q27 🟡: In your project, how did you handle thread safety?**

**Answer**: "In the Healthcare project, the Spring Boot application ran on Tomcat's thread pool (200 threads). Each request was handled by a separate thread. For shared caches, I used `ConcurrentHashMap`. For database operations, Spring's `@Transactional` handled isolation. For the DocuSign callback handler, I used `synchronized` on the document ID to prevent duplicate processing of the same webhook. For async operations, I used `@Async` with a configured `ThreadPoolTaskExecutor`."

---

**Q28 🔴: Why is `String` a bad choice for synchronization?**

**Answer**: String literals are interned — `"lock"` in one class and `"lock"` in another class reference the SAME object in the String Pool. Synchronizing on a String can accidentally cause unrelated code to share locks, creating unexpected blocking or deadlocks. Always use `private final Object lock = new Object()`.

---

**Q29 🟡: What is `ThreadLocal`?**

**Answer**: A class that provides thread-local variables — each thread gets its own independent copy. No synchronization needed because each thread accesses only its own copy.
```java
ThreadLocal<SimpleDateFormat> dateFormat = ThreadLocal.withInitial(
    () -> new SimpleDateFormat("yyyy-MM-dd")
);
// Each thread gets its own SimpleDateFormat instance — thread-safe!
```

---

**Q30 🔴: What is the `happens-before` relationship?**

**Answer**: A guarantee in the Java Memory Model (JMM) that if action A "happens-before" action B, then A's effects are visible to B. Key rules: (1) Within a single thread, each statement happens-before the next. (2) Unlock of a monitor happens-before subsequent lock of the same monitor. (3) Write to a `volatile` field happens-before subsequent read. (4) `Thread.start()` happens-before any action in the started thread. (5) `Thread.join()` — all actions in the joined thread happen-before `join()` returns.

---

### Category C: volatile, Deadlock & Communication (15 Questions)

---

**Q31 🟡: What is the volatile keyword?**

**Answer**: `volatile` ensures **visibility** of a variable across threads. A write by one thread is guaranteed to be seen by every later read in other threads (the usual picture: reads and writes go to main memory). It also prevents **reordering** around the access, which is why double-checked locking needs it. It does NOT provide atomicity — `volatile int count; count++` is still not thread-safe.

---

**Q32 🟡: What is the difference between volatile and synchronized?**

**Answer**: `volatile` provides visibility and ordering — no mutual exclusion, no atomicity for compound operations, no blocking. `synchronized` provides visibility + atomicity + mutual exclusion, but threads may block waiting for the lock. Use `volatile` for simple flags; `synchronized` for read-modify-write operations.

---

**Q33 🟢: What is a deadlock?**

**Answer**: When two or more threads are permanently blocked, each waiting for the other to release a lock. Four conditions must ALL be true: mutual exclusion, hold and wait, no preemption, circular wait. Prevention: acquire locks in a consistent order, use `tryLock()` with timeout, minimize nested locking.

---

**Q34 🟡: How to detect deadlock?**

**Answer**: (1) `jstack <pid>` — CLI tool that dumps thread states and auto-detects deadlocks. (2) `ThreadMXBean.findDeadlockedThreads()` — programmatic detection in Java. (3) Thread dump analysis — look for threads in BLOCKED state forming a circular dependency. (4) VisualVM or JConsole — GUI tools.

---

**Q35 🟡: How to prevent deadlock?**

**Answer**: (1) **Lock ordering** — always acquire locks in the same global order. (2) **Lock timeout** — use `ReentrantLock.tryLock(timeout)` instead of indefinite blocking. (3) **Avoid nested locks** — minimize holding multiple locks simultaneously. (4) **Use higher-level constructs** — `ConcurrentHashMap`, `AtomicInteger` instead of manual synchronization.

---

**Q36 🟡: What is livelock?**

**Answer**: Threads are not blocked but cannot make progress because they keep reacting to each other in a loop. Like two people in a corridor who keep stepping aside for each other but never pass. Fix: introduce randomized delays or back-off strategies.

---

**Q37 🟡: What is thread starvation?**

**Answer**: A thread never gets CPU time because other threads (with higher priority or holding required locks for long periods) always run first. Fix: use fair locks (`new ReentrantLock(true)`), avoid excessively long synchronized blocks, don't abuse thread priorities.

---

**Q38 🟡: What are wait(), notify(), and notifyAll()?**

**Answer**: Methods of `Object` class for inter-thread communication. `wait()` releases the lock and puts the thread in WAITING state. `notify()` wakes up ONE waiting thread. `notifyAll()` wakes up ALL waiting threads. Must be called inside `synchronized` block on the same object, otherwise `IllegalMonitorStateException`.

---

**Q39 🟡: Why must wait/notify be called inside synchronized?**

**Answer**: Because they operate on the object's monitor. `wait()` needs to release the monitor, and `notify()` needs to signal threads in the monitor's wait set. Without holding the monitor, these operations are meaningless and throw `IllegalMonitorStateException`. This also prevents the "lost notification" race condition.

---

**Q40 🟡: What is the difference between notify() and notifyAll()?**

**Answer**: `notify()` wakes up exactly ONE thread from the wait set (which one is unpredictable). `notifyAll()` wakes up ALL threads in the wait set — they then compete for the lock. **Prefer `notifyAll()`** because `notify()` can cause "missed notification" bugs if the wrong thread is woken up.

---

**Q41 🟡: Why should wait() always be called in a while loop?**

**Answer**: Two reasons: (1) **Spurious wakeups** — the OS may wake a thread from `wait()` without `notify()` being called. (2) **Condition may have changed** — another thread might have consumed the data between `notify()` and the waiting thread re-acquiring the lock. The `while` loop re-checks the condition after every wakeup.

---

**Q42 🟡: What is the Producer-Consumer problem?**

**Answer**: A classic synchronization problem where a Producer thread generates data and puts it in a shared buffer, and a Consumer thread takes data from the buffer. The producer must wait if the buffer is full, and the consumer must wait if it's empty. Solved using `wait()/notifyAll()` or `BlockingQueue` (modern approach).

---

**Q43 🟡: Predict the output:**
```java
Object lock = new Object();
new Thread(() -> {
    synchronized (lock) {
        try { lock.wait(); } catch (InterruptedException e) {}
        System.out.println("A");
    }
}).start();

Thread.sleep(100);

new Thread(() -> {
    synchronized (lock) {
        lock.notify();
        System.out.println("B");
    }
}).start();
```

**Answer**: `B` then `A`. Thread 1 calls `wait()` — releases lock and waits. Thread 2 acquires the lock and calls `notify()`, which wakes Thread 1 but does **not** release the lock. Thread 2 therefore still prints "B" first and releases the lock only when it exits the `synchronized` block. Thread 1 then re-acquires the lock and prints "A".

---

**Q44 🔴: What is a spurious wakeup?**

**Answer**: A thread waking up from `wait()` without `notify()`/`notifyAll()` being called. This is an OS-level behavior allowed by the POSIX specification for performance reasons. The fix is always using `while(!condition) { wait(); }` instead of `if(!condition) { wait(); }`.

---

**Q45 🔴: What is the Java Memory Model (JMM)?**

**Answer**: The JMM defines how threads interact through memory. It specifies when one thread's writes are visible to other threads. Key concepts: (1) Threads may cache variables in CPU caches. (2) `volatile` ensures immediate visibility. (3) `synchronized` ensures visibility + atomicity. (4) The `happens-before` relationship defines ordering guarantees. Without proper synchronization, the JMM allows reordering and caching that can produce surprising results.

---

### Category D: Tricky & Scenario Questions (20 Questions)

---

**Q46 🟡: Can a constructor be synchronized?**

**Answer**: **No.** Constructors cannot have the `synchronized` keyword. Only the creating thread has access to the object being constructed — no other thread can reference it yet (unless the `this` reference leaks). If you need thread-safe initialization, use `synchronized` blocks inside the constructor or factory patterns.

---

**Q47 🟡: What is the difference between `Thread.interrupted()` and `thread.isInterrupted()`?**

**Answer**: `Thread.interrupted()` is **static** — checks AND CLEARS the interrupt flag of the current thread. `thread.isInterrupted()` is an **instance method** — checks the flag WITHOUT clearing it. Use `isInterrupted()` to check status; `interrupted()` is typically used in interrupt-handling code.

---

**Q48 🟡: What is a thread-safe class? Give examples.**

**Answer**: A class whose methods can be safely called from multiple threads without external synchronization. Examples: `ConcurrentHashMap`, `AtomicInteger`, `StringBuffer`, `Vector` (legacy), `CopyOnWriteArrayList`. Immutable classes (`String`, `Integer`) are inherently thread-safe because they can't be modified.

---

**Q49 🟡: Is `String` thread-safe? Why?**

**Answer**: Yes. `String` is **immutable** — once created, its content never changes. Multiple threads can read the same String safely without synchronization. No race condition is possible because there's nothing to "race" on — no thread can modify it.

---

**Q50 🟡: What is the difference between `StringBuffer` and `StringBuilder` regarding threads?**

**Answer**: `StringBuffer` is thread-safe — all methods are `synchronized`. `StringBuilder` is NOT thread-safe — no synchronization. In single-threaded code, `StringBuilder` is faster. For multithreaded string building, use `StringBuffer` — but in practice, each thread usually has its own builder, so `StringBuilder` is almost always the right choice.

---

**Q51 🟡: Predict the output — run(), start() and the final state:**
```java
Thread t = new Thread(() ->
    System.out.println(Thread.currentThread().getName()), "worker");
t.run();
t.start();
t.join();
System.out.println(t.getState());
```

**Answer**: `main`, `worker`, `TERMINATED`.

`t.run()` is an ordinary method call, so it executes on the **main** thread even though the `Thread` object is named "worker". It also does not change the thread's state, which is why `start()` is still legal afterwards. Only `start()` creates the new thread, and after `join()` returns it is `TERMINATED`.

---

**Q52 🟡: Can we make the main thread a daemon thread?**

**Answer**: **No.** The main thread is always a non-daemon (user) thread. `Thread.currentThread().setDaemon(true)` on the main thread throws `IllegalThreadStateException` because it's already running.

---

**Q53 🟡: Predict the output:**
```java
Thread t = new Thread(() -> {
    for (int i = 0; i < 5; i++) {
        System.out.println("Child: " + i);
    }
});
t.setDaemon(true);
t.start();
System.out.println("Main done");
```

**Answer**: **Unpredictable.** Since `t` is a daemon thread, when the main thread finishes (prints "Main done" and exits), the JVM may terminate before the child thread prints all 5 lines. You might see anywhere from 0 to 5 "Child:" lines, and they can appear before or after "Main done". Add `t.join()` before the last line if you need all five.

---

**Q54 🟡: What is double-checked locking? Is it safe?**

**Answer**: A pattern for lazy initialization in multithreaded code:
```java
private static volatile Singleton instance;   // Must be volatile!
public static Singleton getInstance() {
    if (instance == null) {                   // First check (no lock)
        synchronized (Singleton.class) {
            if (instance == null) {           // Second check (with lock)
                instance = new Singleton();
            }
        }
    }
    return instance;
}
```
It's safe ONLY if the field is `volatile`. Without `volatile`, due to instruction reordering, another thread might see a partially constructed object.

---

**Q55 🔴: Why is double-checked locking broken without volatile?**

**Answer**: `instance = new Singleton()` is not atomic — it involves: (1) allocate memory, (2) call constructor, (3) assign reference. The JVM may reorder steps 2 and 3 — assigning the reference BEFORE the constructor finishes. Another thread checking `instance == null` sees a non-null reference to an **incomplete** object. `volatile` prevents this reordering by adding a memory barrier.

---

**Q56 🟡: What is `ThreadGroup`?**

**Answer**: A way to group threads together for bulk operations (set priority, interrupt all, etc.). Introduced in Java 1.0 but largely superseded by `ExecutorService`. Not commonly used in modern Java. Threads are assigned to a group at creation time.

---

**Q57 🟡: What is `UncaughtExceptionHandler`?**

**Answer**: An interface to handle exceptions that terminate a thread. If a thread's `run()` throws an uncaught exception, the JVM calls the thread's `UncaughtExceptionHandler` (if set):
```java
thread.setUncaughtExceptionHandler((t, e) -> {
    System.err.println("Thread " + t.getName() + " crashed: " + e.getMessage());
    // Log, alert, or recover
});
```

---

**Q58 🟡: Can we synchronize on a null reference?**

**Answer**: **No.** `synchronized(null)` throws `NullPointerException`. The lock object must be a valid non-null object. This is why it's best practice to use `private final Object lock = new Object()` — `final` ensures it's never null and never reassigned.

---

**Q59 🟡: How many locks does an object have?**

**Answer**: Every Java object has exactly **one** intrinsic lock (monitor). When a thread enters a `synchronized` method or block on that object, it acquires this single lock. Other threads trying to acquire the same lock are blocked. Static synchronized methods use the Class object's lock — a separate lock.

---

**Q60 🔴: What is false sharing? How does it affect performance?**

**Answer**: When two threads modify different variables that reside on the **same CPU cache line** (typically 64 bytes), the CPU invalidates the entire cache line for both threads — even though they're not sharing data. This causes unnecessary cache misses and severely degrades performance. Fix: add padding (`@Contended` annotation in Java 8+) or space out variables. This is why `LongAdder` (used by ConcurrentHashMap's size counter) distributes counters across different cache lines.

---

**Q61 🔴: Predict the output — the interrupt flag:**
```java
Thread.currentThread().interrupt();
System.out.println(Thread.currentThread().isInterrupted());
System.out.println(Thread.interrupted());
System.out.println(Thread.interrupted());

Thread.currentThread().interrupt();
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    System.out.println("caught " + Thread.currentThread().isInterrupted());
}
```

**Answer**: `true`, `true`, `false`, `caught false`.
- `isInterrupted()` only **reads** the flag
- The static `Thread.interrupted()` reads **and clears** it, so the second call returns `false`
- `sleep()` with the flag already set throws immediately, without sleeping, and throwing `InterruptedException` **clears** the flag. That is why you must call `Thread.currentThread().interrupt()` in the catch block if callers still need to know

---

**Q62 🟡: Predict the output — which state is the thread in?**
```java
Object lock = new Object();
Thread t = new Thread(() -> {
    synchronized (lock) { System.out.println("in"); }
});

synchronized (lock) {
    t.start();
    Thread.sleep(100);
    System.out.println(t.getState());
}
t.join();
System.out.println(t.getState());
```

**Answer**: `BLOCKED`, `in`, `TERMINATED`.

The main thread holds the lock while it sleeps (`sleep()` does **not** release locks), so `t` is stuck trying to *enter* the `synchronized` block. That is `BLOCKED`. It would be `WAITING` only if it had called `wait()`, `join()` or `park()`.

---

**Q63 🟡: Predict — does this deadlock?**
```java
class Task {
    synchronized void outer() { System.out.println("outer"); inner(); }
    synchronized void inner() { System.out.println("inner"); }
}
new Task().outer();
```

**Answer**: No. It prints `outer`, then `inner`.

Intrinsic locks are **reentrant**: a thread that already owns the monitor can enter again, and the JVM just increments a hold count. The lock is released when the count returns to zero. Without reentrancy, any synchronized method calling another on the same object would deadlock with itself.

---

**Q64 🟡: Predict the output — catching an exception from another thread:**
```java
Thread t = new Thread(() -> { throw new RuntimeException("boom"); });
t.setUncaughtExceptionHandler((th, e) ->
    System.out.println("handler: " + e.getMessage()));
try {
    t.start();
    t.join();
} catch (RuntimeException e) {
    System.out.println("caught");
}
System.out.println("main done");
```

**Answer**: `handler: boom`, then `main done`. "caught" is never printed.

An exception belongs to the thread that threw it and unwinds only **that** thread's stack. The `try-catch` in main surrounds `start()`, not the code inside `run()`, and `join()` does not rethrow anything. To get an exception back in the caller, use `Future.get()` (Day 7).

---

**Q65 🟡: Predict the output — ThreadLocal isolation:**
```java
ThreadLocal<String> user = ThreadLocal.withInitial(() -> "none");
user.set("main-user");

Thread t = new Thread(() -> {
    System.out.println(user.get());
    user.set("worker-user");
});
t.start();
t.join();

System.out.println(user.get());
user.remove();
System.out.println(user.get());
```

**Answer**: `none`, `main-user`, `none`.

Each thread has its **own** copy. The worker never sees "main-user"; it gets the initial value, and its `set()` does not affect main. After `remove()`, the next `get()` runs the initializer again.

---

> [!TIP]
> **Day 6 Completion Checklist** ✅
> - [ ] Can explain Process vs Thread with memory diagram
> - [ ] Know Thread vs Runnable (prefer Runnable)
> - [ ] Can draw the 6-state thread lifecycle diagram from memory
> - [ ] **start() vs run()**: start() creates new thread, run() doesn't
> - [ ] Know sleep() (doesn't release lock) vs wait() (releases lock)
> - [ ] Know join() blocks calling thread until target completes
> - [ ] Understand daemon threads (JVM exits when only daemons left)
> - [ ] Can explain race condition with count++ example
> - [ ] Know synchronized method vs block (block is more granular)
> - [ ] Understand monitor = intrinsic lock (Entry Set + Wait Set diagram)
> - [ ] Know volatile = visibility, NOT atomicity
> - [ ] **Deadlock**: four conditions, code example, prevention (lock ordering)
> - [ ] **wait/notify**: must be in synchronized, wait releases lock, always use while loop
> - [ ] Can implement Producer-Consumer with wait/notifyAll
> - [ ] Know spurious wakeups → while loop, not if
> - [ ] Can distinguish concurrency from parallelism and size a pool for I/O vs CPU
> - [ ] Know that a context switch costs ~1,000 cache hits
> - [ ] Know that `submit()` swallows exceptions while `execute()` does not
> - [ ] Can state the happens-before rules and explain why `volatile` fixes the spin loop
> - [ ] Can explain the double-checked locking reordering and the holder idiom
> - [ ] Know the 5 thread-safety strategies, cheapest first
> - [ ] Know what never to synchronize on, and why `private final Object` is the answer
> - [ ] Can read a thread dump and tell `BLOCKED` from `WAITING`
> - [ ] Know the interruption protocol and the 3 correct responses
> - [ ] Can write producer-consumer three ways and explain the progression

---

**Tomorrow (Day 7)**: Concurrency API — ExecutorService, ThreadPoolExecutor, Callable & Future, CompletableFuture (supplyAsync, thenApply, thenCombine, allOf), CountDownLatch, CyclicBarrier, Semaphore, ReentrantLock, ReadWriteLock, Atomic classes 🚀
