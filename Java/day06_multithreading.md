# 📘 Day 6 — Multithreading (Thread Fundamentals, Synchronization & Inter-Thread Communication)

**Date**: Aug 23, 2026 | **Duration**: ~5 hours
**Goal**: Master Java multithreading from the ground up — thread creation, lifecycle, synchronization, and the classic problems (deadlock, producer-consumer). This is one of the MOST asked topics in experienced-level interviews.

---

## 📑 Table of Contents

1. [What is Multithreading?](#1-what-is-multithreading)
   - 1.1 Process vs Thread
   - 1.2 Why Multithreading?
   - 1.3 Multitasking vs Multithreading
2. [Creating Threads](#2-creating-threads)
   - 2.1 Extending Thread Class
   - 2.2 Implementing Runnable Interface
   - 2.3 Thread vs Runnable — Which to Use?
   - 2.4 Lambda with Runnable (Java 8)
3. [Thread Lifecycle (6 States)](#3-thread-lifecycle-6-states)
   - 3.1 State Diagram
   - 3.2 Each State Explained
   - 3.3 Thread.State Enum
4. [Thread Methods Deep Dive](#4-thread-methods-deep-dive)
   - 4.1 start() vs run()
   - 4.2 sleep()
   - 4.3 join()
   - 4.4 yield()
   - 4.5 Thread Priority
   - 4.6 Daemon Threads
   - 4.7 Thread Name & ID
   - 4.8 interrupt()
5. [Synchronization](#5-synchronization)
   - 5.1 Race Condition — The Problem
   - 5.2 synchronized Method
   - 5.3 synchronized Block
   - 5.4 What is a Monitor (Intrinsic Lock)?
   - 5.5 Static Synchronization
   - 5.6 Reentrant Locking
6. [volatile Keyword](#6-volatile-keyword)
   - 6.1 The Visibility Problem
   - 6.2 How volatile Solves It
   - 6.3 volatile vs synchronized
7. [Deadlock, Livelock & Starvation](#7-deadlock-livelock--starvation)
   - 7.1 Deadlock (with Code + Diagram)
   - 7.2 How to Detect and Prevent Deadlock
   - 7.3 Livelock
   - 7.4 Starvation
8. [Inter-Thread Communication: wait/notify/notifyAll](#8-inter-thread-communication-waitnotifynotifyall)
   - 8.1 Why wait/notify?
   - 8.2 How wait/notify Works (Monitor Model)
   - 8.3 Producer-Consumer Pattern
   - 8.4 Spurious Wakeups
9. [Common Mistakes & Anti-Patterns](#9-common-mistakes--anti-patterns)
10. [Interview Questions & Answers (60+)](#10-interview-questions--answers)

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
Never use deprecated `Thread.stop()` or `Thread.suspend()` — they can corrupt shared data by releasing locks unexpectedly.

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

**Answer**: `volatile` ensures **visibility** of a variable across threads. Every write goes directly to main memory; every read comes from main memory (bypasses CPU cache). It does NOT provide atomicity — `volatile int count; count++` is still not thread-safe.

---

**Q32 🟡: What is the difference between volatile and synchronized?**

**Answer**: `volatile` provides visibility only — no mutual exclusion, no atomicity for compound operations, no blocking. `synchronized` provides visibility + atomicity + mutual exclusion, but threads may block waiting for the lock. Use `volatile` for simple flags; `synchronized` for read-modify-write operations.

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

**Answer**: `B` then `A`. Thread 1 calls `wait()` — releases lock and waits. Thread 2 acquires lock, prints "B", calls `notify()`, then releases lock (exits synchronized). Thread 1 then re-acquires lock and prints "A".

---

**Q44 🔴: What is a spurious wakeup?**

**Answer**: A thread waking up from `wait()` without `notify()`/`notifyAll()` being called. This is an OS-level behavior allowed by the POSIX specification for performance reasons. The fix is always using `while(!condition) { wait(); }` instead of `if(!condition) { wait(); }`.

---

**Q45 🔴: What is the Java Memory Model (JMM)?**

**Answer**: The JMM defines how threads interact through memory. It specifies when one thread's writes are visible to other threads. Key concepts: (1) Threads may cache variables in CPU caches. (2) `volatile` ensures immediate visibility. (3) `synchronized` ensures visibility + atomicity. (4) The `happens-before` relationship defines ordering guarantees. Without proper synchronization, the JMM allows reordering and caching that can produce surprising results.

---

### Category D: Tricky & Scenario Questions (15 Questions)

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

**Q51 🟡: What happens if we don't call `start()` and directly pass a Runnable to a thread pool?**

**Answer**: When using `ExecutorService.submit(runnable)`, you should NOT call `start()`. The thread pool manages thread creation and execution. Calling `start()` on a manually created thread AND submitting to a pool would create confusion. With pools, just submit the Runnable/Callable.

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

**Answer**: **Unpredictable.** Since `t` is a daemon thread, when the main thread finishes (prints "Main done" and exits), the JVM may terminate before the child thread prints all 5 lines. You might see "Main done" followed by 0-5 "Child:" lines, or even just "Main done".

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

---

**Tomorrow (Day 7)**: Concurrency API — ExecutorService, ThreadPoolExecutor, Callable & Future, CompletableFuture (supplyAsync, thenApply, thenCombine, allOf), CountDownLatch, CyclicBarrier, Semaphore, ReentrantLock, ReadWriteLock, Atomic classes 🚀
