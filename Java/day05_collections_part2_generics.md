# 📘 Day 5 — Collections Framework (Part 2) + Generics Deep Dive

**Date**: Aug 22, 2026 | **Duration**: ~5 hours
**Goal**: Complete the Collections picture with remaining Map implementations (ConcurrentHashMap is CRITICAL), Queue/Deque, and master Generics — the type-safety backbone of Java.

---

## 📑 Table of Contents

1. [Remaining Map Implementations](#1-remaining-map-implementations)
   - 1.1 LinkedHashMap (Insertion Order + LRU Cache)
   - 1.2 TreeMap & NavigableMap
   - 1.3 ConcurrentHashMap Deep Dive (CRITICAL)
   - 1.4 Hashtable vs HashMap vs ConcurrentHashMap
   - 1.5 WeakHashMap
   - 1.6 IdentityHashMap
   - 1.7 EnumMap
2. [Queue & Deque Implementations](#2-queue--deque-implementations)
   - 2.1 Queue Interface
   - 2.2 PriorityQueue (Min-Heap Internals)
   - 2.3 Deque Interface
   - 2.4 ArrayDeque (Circular Array Internals)
   - 2.5 BlockingQueue (Preview)
   - 2.6 Which Queue When?
3. [Generics Deep Dive](#3-generics-deep-dive)
   - 3.1 Why Generics Exist
   - 3.2 Generic Classes & Interfaces
   - 3.3 Generic Methods
   - 3.4 Bounded Type Parameters
   - 3.5 Wildcards — `?`, `? extends T`, `? super T`
   - 3.6 PECS Principle (Producer Extends, Consumer Super)
   - 3.7 Type Erasure — What Happens at Compile Time
   - 3.8 Generics Restrictions
4. [Common Mistakes & Anti-Patterns](#4-common-mistakes--anti-patterns)
5. [Interview Questions & Answers (60+)](#5-interview-questions--answers)

---

## 1. Remaining Map Implementations

### 1.1 LinkedHashMap (Insertion Order + LRU Cache)

`LinkedHashMap` extends `HashMap` and maintains a **doubly-linked list** running through all entries — preserving order.

**Two ordering modes**:

| Mode | Constructor | Behavior |
|------|-----------|----------|
| **Insertion order** (default) | `new LinkedHashMap<>()` | Entries stay in the order they were `put()` |
| **Access order** | `new LinkedHashMap<>(capacity, lf, true)` | Most recently accessed entry moves to the END |

```java
// Insertion order (default)
Map<String, Integer> map = new LinkedHashMap<>();
map.put("Banana", 2);
map.put("Apple", 1);
map.put("Cherry", 3);
System.out.println(map); // {Banana=2, Apple=1, Cherry=3} — insertion order!

// Access order
Map<String, Integer> map = new LinkedHashMap<>(16, 0.75f, true);
map.put("A", 1);
map.put("B", 2);
map.put("C", 3);
map.get("A");            // Access "A" — moves it to the end
System.out.println(map); // {B=2, C=3, A=1} — "A" moved to last
```

**Internal structure — How ordering works**:
```
HashMap buckets (normal hash structure):
Bucket 0: → null
Bucket 1: → [A|1]
Bucket 3: → [B|2] → [C|3]
...

PLUS a doubly-linked list through ALL entries (the ordering layer):
head ←→ [B|2] ←→ [C|3] ←→ [A|1] ←→ tail
         (oldest)                  (newest / most recently accessed)
```

**Building an LRU Cache with LinkedHashMap** ⚠️ (Classic interview question):

An LRU (Least Recently Used) cache evicts the entry that hasn't been accessed for the longest time when the cache is full.

```java
public class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int maxSize;
    
    public LRUCache(int maxSize) {
        super(maxSize, 0.75f, true);    // true = access order
        this.maxSize = maxSize;
    }
    
    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > maxSize;    // Auto-remove oldest when full
    }
}

// Usage:
LRUCache<String, Patient> cache = new LRUCache<>(100);
cache.put("P001", patient1);   // Cache stores up to 100
cache.put("P002", patient2);
cache.get("P001");              // "P001" moves to end (most recent)
// When 101st entry is added, the least recently accessed entry is auto-evicted
```

> [!TIP]
> **From Your Project**: In your Healthcare project, you could use an LRU cache for recently accessed patient records. The most frequently viewed patients stay in cache, while rarely accessed ones are evicted automatically. This avoids the common mistake of using a plain `HashMap` that grows unbounded and eventually causes `OutOfMemoryError`.

### 1.2 TreeMap & NavigableMap

`TreeMap` implements `SortedMap` and `NavigableMap`. Backed by a **Red-Black Tree** (self-balancing BST).

**Properties**:
- Keys are **sorted** — natural order (`Comparable`) or custom (`Comparator`)
- All operations: **O(log n)**
- **No null keys** (NPE during comparison)
- Not synchronized

```java
TreeMap<String, Integer> map = new TreeMap<>();
map.put("Banana", 2);
map.put("Apple", 1);
map.put("Cherry", 3);
System.out.println(map);   // {Apple=1, Banana=2, Cherry=3} — sorted by key!

// NavigableMap methods:
map.firstKey();              // "Apple"
map.lastKey();               // "Cherry"
map.lowerKey("Banana");      // "Apple" (strictly less than)
map.floorKey("Banana");      // "Banana" (less than or equal)
map.ceilingKey("Banana");    // "Banana" (greater than or equal)
map.higherKey("Banana");     // "Cherry" (strictly greater than)

map.headMap("Cherry");       // {Apple=1, Banana=2} — keys < "Cherry"
map.tailMap("Banana");       // {Banana=2, Cherry=3} — keys >= "Banana"
map.subMap("Apple", "Cherry"); // {Apple=1, Banana=2} — [Apple, Cherry)

map.descendingMap();         // {Cherry=3, Banana=2, Apple=1}
map.pollFirstEntry();        // Removes and returns Apple=1
```

**Red-Black Tree — How TreeMap sorts**:
```
            [Banana, 2]          ← root
           /            \
     [Apple, 1]      [Cherry, 3]
     
After put("Date", 4):
            [Banana, 2]
           /            \
     [Apple, 1]      [Cherry, 3]
                          \
                      [Date, 4]
     
Tree rebalances itself to maintain O(log n) height.
```

### 1.3 ConcurrentHashMap Deep Dive (CRITICAL)

> [!CAUTION]
> ConcurrentHashMap is asked in **every** interview at the intermediate/senior level. You must understand how it differs between Java 7 and Java 8, and why it's better than `Hashtable` and `Collections.synchronizedMap()`.

**The Problem ConcurrentHashMap Solves**:
- `HashMap`: Not thread-safe → data corruption, infinite loops (Java 7)
- `Hashtable`: Thread-safe BUT locks the **entire map** on every operation → terrible performance
- `Collections.synchronizedMap()`: Same — wraps with a single global lock
- **ConcurrentHashMap**: Thread-safe WITH high concurrency — allows multiple threads to read/write simultaneously

---

**Java 7 — Segment-Based Locking**:

```
ConcurrentHashMap (Java 7)
┌─────────────────────────────────────────────┐
│  Segment 0   Segment 1   Segment 2   ...   │
│  ┌───────┐   ┌───────┐   ┌───────┐         │
│  │ Lock  │   │ Lock  │   │ Lock  │         │
│  │ ┌───┐ │   │ ┌───┐ │   │ ┌───┐ │         │
│  │ │B0 │ │   │ │B4 │ │   │ │B8 │ │         │
│  │ │B1 │ │   │ │B5 │ │   │ │B9 │ │         │
│  │ │B2 │ │   │ │B6 │ │   │ │B10│ │         │
│  │ │B3 │ │   │ │B7 │ │   │ │B11│ │         │
│  │ └───┘ │   │ └───┘ │   │ └───┘ │         │
│  └───────┘   └───────┘   └───────┘         │
│                                             │
│  Default: 16 Segments (concurrency level)   │
│  Each Segment is a mini-HashMap with its    │
│  own lock (ReentrantLock)                   │
│                                             │
│  Thread A writes to Segment 0               │
│  Thread B writes to Segment 1  ← PARALLEL!  │
│  Thread C reads from Segment 0 ← WAIT       │
└─────────────────────────────────────────────┘
```

- Map divided into **16 Segments** (default `concurrencyLevel = 16`)
- Each Segment has its own **ReentrantLock**
- Writers lock only their Segment — other Segments remain accessible
- Readers DON'T acquire locks (uses `volatile` reads)
- **Concurrency**: Up to 16 threads can write simultaneously (one per segment)

---

**Java 8 — CAS + Per-Node Synchronization (Current)**:

```
ConcurrentHashMap (Java 8+)
┌───────────────────────────────────────────────┐
│  Node[] table (just like HashMap!)            │
│                                               │
│  [ 0 ] → null                                │
│  [ 1 ] → [K1|V1] → [K2|V2]                  │
│  [ 2 ] → null                                │
│  [ 3 ] → [K3|V3]     ← synchronized(node)   │
│  ...                                          │
│  [15 ] → null                                │
│                                               │
│  No Segments! Each BUCKET has its own lock.   │
│                                               │
│  • Empty bucket: use CAS to insert (no lock!) │
│  • Non-empty bucket: synchronized on the      │
│    FIRST node of that bucket only              │
│  • Reads: NEVER lock (volatile + Unsafe)       │
│  • Size: distributed counter (LongAdder-like)  │
│                                               │
│  Thread A writes to bucket 1  ← CAS/sync(B1) │
│  Thread B writes to bucket 3  ← sync(B3)     │
│  Thread C reads from bucket 1 ← NO LOCK!     │
│  All three run in PARALLEL!                   │
└───────────────────────────────────────────────┘
```

**Key improvements in Java 8**:
1. **No more Segments** — simpler structure, same as HashMap internally
2. **CAS (Compare-And-Swap)** for inserting into empty buckets — lock-free!
3. **synchronized on first node** of non-empty bucket — much finer granularity than Segments
4. **Reads are always lock-free** — uses `volatile` fields
5. **Lazy initialization** — table created on first `put()`, not in constructor
6. **Treeification** — same as HashMap (list → tree at 8 nodes)
7. **Distributed size counting** — uses `CounterCell[]` array (like `LongAdder`) instead of a single `size` variable for better multi-threaded counting

**CAS (Compare-And-Swap) explained**:
```java
// Pseudocode for CAS-based insertion into empty bucket:
// "If bucket is still null, set it to my new Node. If someone else already filled it, retry."

do {
    Node current = table[index];           // Read current value
    if (current == null) {
        // CAS: atomically set table[index] = newNode ONLY IF it's still null
        if (CAS(table, index, null, newNode)) {
            break;    // Success — inserted without any lock!
        }
        // CAS failed — another thread beat us. Loop and retry.
    } else {
        // Bucket not empty — use synchronized on the first node
        synchronized (current) {
            // Insert into linked list / tree
        }
    }
} while (true);
```

**What ConcurrentHashMap does NOT allow**:
```java
ConcurrentHashMap<String, String> map = new ConcurrentHashMap<>();
map.put(null, "value");    // ❌ NullPointerException — null KEY not allowed
map.put("key", null);      // ❌ NullPointerException — null VALUE not allowed
// Why? Because get() returning null is ambiguous — is the key missing, or is the value null?
// In a concurrent context, you can't safely distinguish these.
```

**Atomic operations** (no external synchronization needed):
```java
map.putIfAbsent("patient001", "Admitted");
map.compute("visits", (key, val) -> val == null ? 1 : val + 1);
map.computeIfAbsent("patient001", k -> loadFromDB(k));
map.merge("visits", 1, Integer::sum);    // Atomic increment
map.replace("patient001", "Admitted", "Discharged");  // Atomic conditional replace
```

> [!TIP]
> **From Your Project**: In the Healthcare project, for a shared patient record cache accessed by multiple request threads, ConcurrentHashMap is the right choice:
> ```java
> private final ConcurrentHashMap<String, Patient> patientCache = new ConcurrentHashMap<>();
> 
> public Patient getPatient(String id) {
>     return patientCache.computeIfAbsent(id, this::loadFromDatabase);
>     // Thread-safe: if two threads request the same patient simultaneously,
>     // only ONE will call loadFromDatabase, the other waits and gets the cached result
> }
> ```

### 1.4 Hashtable vs HashMap vs ConcurrentHashMap

| Feature | HashMap | Hashtable | ConcurrentHashMap |
|---------|---------|-----------|-------------------|
| **Thread-safe?** | ❌ No | ✅ Yes (global lock) | ✅ Yes (fine-grained) |
| **Locking** | None | Entire map locked per op | Per-bucket (Java 8) / Per-segment (Java 7) |
| **Null key** | ✅ One null | ❌ No | ❌ No |
| **Null value** | ✅ Multiple | ❌ No | ❌ No |
| **Performance** | ✅ Fastest (single-thread) | ❌ Slowest (coarse lock) | ✅ Fast (concurrent) |
| **Iterator** | Fail-fast | Fail-fast + Enumeration | **Weakly consistent** (no CME) |
| **Introduced** | Java 1.2 | Java 1.0 (legacy) | Java 1.5 |
| **Use when** | Single-threaded | ❌ Never | Multi-threaded |

> [!IMPORTANT]
> **Weakly consistent iterators**: ConcurrentHashMap iterators reflect the state of the map at some point during or after the iterator's creation. They NEVER throw `ConcurrentModificationException` but may not reflect the most recent updates.

### 1.5 WeakHashMap

Holds **weak references** to keys. When a key has no strong references elsewhere, the GC can collect it, and the entry is automatically removed.

```java
WeakHashMap<Object, String> map = new WeakHashMap<>();
Object key = new Object();
map.put(key, "value");
System.out.println(map.size());   // 1

key = null;                        // Remove the only strong reference to the key
System.gc();                       // Request GC (no guarantee, but usually runs here)
Thread.sleep(100);

System.out.println(map.size());   // 0 — entry was auto-removed!
```

**Use case**: Caching metadata about objects you don't "own" — when the object is GC'd, the cache entry should be cleaned up automatically to prevent memory leaks.

> [!NOTE]
> `String` literals are NOT garbage collected (they live in the String Pool forever). Using `"literal"` as a WeakHashMap key means the entry will **never** be removed. Use `new String("value")` for testing.

### 1.6 IdentityHashMap

Uses **reference equality (`==`)** instead of **logical equality (`equals()`)** for key comparison.

```java
Map<String, Integer> identity = new IdentityHashMap<>();
String s1 = new String("Java");
String s2 = new String("Java");

identity.put(s1, 1);
identity.put(s2, 2);
System.out.println(identity.size());   // 2! — s1 != s2 (different objects)

// Compare with HashMap:
Map<String, Integer> hash = new HashMap<>();
hash.put(s1, 1);
hash.put(s2, 2);
System.out.println(hash.size());       // 1 — s1.equals(s2) is true
```

**Use cases**: Serialization frameworks (tracking which objects have been serialized), object graph traversal (detecting cycles), and proxy-based logic where identity matters.

### 1.7 EnumMap

Specialized `Map` for enum keys. Backed by a simple **array** (one slot per enum constant).

```java
enum Department { CARDIOLOGY, NEUROLOGY, ORTHOPEDICS }

EnumMap<Department, List<Patient>> deptMap = new EnumMap<>(Department.class);
deptMap.put(Department.CARDIOLOGY, cardiologyPatients);
deptMap.put(Department.NEUROLOGY, neurologyPatients);
```

**Why it's fast**: Enum ordinals are used directly as array indices — no hashing, no collision, O(1) guaranteed. Uses less memory than `HashMap`.

**Properties**: Maintains natural enum order. Does NOT allow null keys. Allows null values.

---

## 2. Queue & Deque Implementations

### 2.1 Queue Interface

A `Queue` is a collection designed for holding elements prior to processing. Typically FIFO (First-In-First-Out).

**Two sets of methods** — one throws exceptions, the other returns special values:

| Operation | Throws Exception | Returns Special Value |
|-----------|-----------------|----------------------|
| **Insert** | `add(e)` — throws `IllegalStateException` if full | `offer(e)` — returns `false` if full |
| **Remove** | `remove()` — throws `NoSuchElementException` if empty | `poll()` — returns `null` if empty |
| **Examine** | `element()` — throws `NoSuchElementException` if empty | `peek()` — returns `null` if empty |

> [!TIP]
> **Use `offer/poll/peek`** in production — they don't throw exceptions on empty/full, making code safer. Use `add/remove/element` only when empty/full is a genuine bug.

### 2.2 PriorityQueue (Min-Heap Internals)

A `PriorityQueue` is a queue where elements are ordered by priority (not FIFO). Backed by a **binary min-heap** (an array representation of a complete binary tree).

**Properties**:
- **Default**: Min-heap — smallest element is dequeued first
- **Internal**: Array-backed complete binary tree
- **Time**: `offer()` and `poll()` are **O(log n)**, `peek()` is **O(1)**
- **Not thread-safe** — use `PriorityBlockingQueue` for concurrency
- **Does NOT allow null**
- **Iteration order is NOT sorted** — only `poll()` returns elements in priority order

```java
// Default — min-heap (natural ordering)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(30);
minHeap.offer(10);
minHeap.offer(20);

minHeap.poll();   // 10 (smallest first)
minHeap.poll();   // 20
minHeap.poll();   // 30

// Max-heap — reverse order
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
maxHeap.offer(30);
maxHeap.offer(10);
maxHeap.offer(20);

maxHeap.poll();   // 30 (largest first)
```

**Internal min-heap structure**:
```
After offer(30), offer(10), offer(20):

Tree view:          Array view (0-indexed):
     10             [ 10, 30, 20 ]
    /  \              0   1   2
  30    20

Parent of index i:     (i - 1) / 2
Left child of i:       2 * i + 1
Right child of i:      2 * i + 2

offer(5):
Step 1: Add at end:  [ 10, 30, 20, 5 ]     index 3, parent = (3-1)/2 = 1
Step 2: 5 < 30?      YES → swap:  [ 10, 5, 20, 30 ]
Step 3: 5 < 10?      YES → swap:  [ 5, 10, 20, 30 ]
Step 4: Root reached → done

         5
        / \
      10   20
      /
    30
```

**Custom priority with objects**:
```java
// Sort patients by severity (highest first)
PriorityQueue<Patient> urgentQueue = new PriorityQueue<>(
    Comparator.comparingInt(Patient::getSeverity).reversed()
);

urgentQueue.offer(new Patient("John", 3));    // severity 3
urgentQueue.offer(new Patient("Jane", 8));    // severity 8
urgentQueue.offer(new Patient("Bob", 1));     // severity 1

urgentQueue.poll().getName();   // "Jane" (severity 8 — highest)
urgentQueue.poll().getName();   // "John" (severity 3)
urgentQueue.poll().getName();   // "Bob"  (severity 1)
```

> [!TIP]
> **From Your Project**: In the Healthcare project, a `PriorityQueue` could be used for an ER triage system — patients with higher severity scores are processed first regardless of arrival order.

### 2.3 Deque Interface

A `Deque` (Double-Ended Queue) supports element insertion and removal at **both ends**.

**Methods for both ends**:

| Operation | First Element | Last Element |
|-----------|--------------|-------------|
| **Insert** | `addFirst(e)` / `offerFirst(e)` | `addLast(e)` / `offerLast(e)` |
| **Remove** | `removeFirst()` / `pollFirst()` | `removeLast()` / `pollLast()` |
| **Examine** | `getFirst()` / `peekFirst()` | `getLast()` / `peekLast()` |

**Stack operations** (Deque replaces Stack class):

| Stack | Deque Equivalent |
|-------|-----------------|
| `push(e)` | `addFirst(e)` |
| `pop()` | `removeFirst()` |
| `peek()` | `peekFirst()` |

```java
// Use Deque as a Stack (LIFO)
Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);
stack.push(20);
stack.push(30);
stack.pop();     // 30 (LIFO)
stack.peek();    // 20

// Use Deque as a Queue (FIFO)
Deque<Integer> queue = new ArrayDeque<>();
queue.offerLast(10);     // enqueue
queue.offerLast(20);
queue.offerLast(30);
queue.pollFirst();       // 10 (FIFO)
```

### 2.4 ArrayDeque (Circular Array Internals)

`ArrayDeque` is the **recommended** implementation for both Stack and Queue operations. Backed by a **circular (ring) array**.

**Properties**:
- **Faster than `Stack`** (not synchronized), faster than `LinkedList` as a queue (better cache locality)
- No capacity limit — grows automatically (doubles capacity)
- **Does NOT allow null**
- Not thread-safe

**Circular array — How it works**:
```
Initial: capacity = 8, head = 0, tail = 0

After offerLast(A), offerLast(B), offerLast(C):
Array:  [ A, B, C, _, _, _, _, _ ]
         ↑        ↑
        head     tail

After offerFirst(X), offerFirst(Y):
Array:  [ A, B, C, _, _, _, Y, X ]
                              ↑  ↑
                            head (wraps around!)
                                 tail is at index 3

Circular view:
   ... → Y → X → A → B → C → ...
         ↑                  ↑
        head               tail

pollFirst() → returns Y, head moves to X
pollLast()  → returns C, tail moves to B
```

**Why circular?** Without wrapping, `offerFirst()` would need to shift all elements right — O(n). With the circular approach, both `offerFirst()` and `offerLast()` are **O(1)** — just update the head/tail pointer.

### 2.5 BlockingQueue (Preview — Covered in Day 7)

Queues that **block** when:
- **Taking from empty queue** — thread waits until an element is available
- **Putting into full queue** — thread waits until space is available

Used in **Producer-Consumer** patterns. Key implementations: `ArrayBlockingQueue`, `LinkedBlockingQueue`, `SynchronousQueue`.

### 2.6 Which Queue When?

| Need | Use This | Why |
|------|---------|-----|
| FIFO Queue | `ArrayDeque` | Fastest, cache-friendly |
| LIFO Stack | `ArrayDeque` | Faster than `Stack` class |
| Priority ordering | `PriorityQueue` | Min/Max heap |
| Thread-safe queue | `ConcurrentLinkedQueue` | Lock-free |
| Producer-Consumer | `ArrayBlockingQueue` / `LinkedBlockingQueue` | Blocking operations |
| Never use | `Stack`, `Vector` | Legacy, synchronized overhead |

---

## 3. Generics Deep Dive

### 3.1 Why Generics Exist

**Before Generics (Java 1.4)**:
```java
// ❌ NO TYPE SAFETY — everything is Object
List list = new ArrayList();
list.add("Hello");
list.add(42);                              // No compile error — anything goes!

String s = (String) list.get(1);           // 💥 ClassCastException at RUNTIME!
// You put an Integer at index 1, but cast to String — disaster!
```

**After Generics (Java 5+)**:
```java
// ✅ TYPE-SAFE — compiler catches mistakes
List<String> list = new ArrayList<>();
list.add("Hello");
// list.add(42);                           // ❌ Compile error! Can only add String

String s = list.get(0);                    // No cast needed — compiler knows it's String
```

**Benefits**:
1. **Compile-time type checking** — errors caught early
2. **No explicit casting** — compiler knows the type
3. **Code reusability** — write once, use with any type

### 3.2 Generic Classes & Interfaces

```java
// Generic class — T is a "type parameter" (placeholder)
public class Box<T> {
    private T content;
    
    public void put(T item) { this.content = item; }
    public T get() { return content; }
}

// Usage:
Box<String> stringBox = new Box<>();
stringBox.put("Hello");
String s = stringBox.get();              // No cast!

Box<Patient> patientBox = new Box<>();
patientBox.put(new Patient("Angooj"));
Patient p = patientBox.get();            // No cast!
```

**Common type parameter naming conventions**:
| Letter | Meaning | Example |
|--------|---------|---------|
| `T` | Type | `Box<T>`, `List<T>` |
| `E` | Element | `Collection<E>`, `List<E>` |
| `K` | Key | `Map<K, V>` |
| `V` | Value | `Map<K, V>` |
| `N` | Number | `Calculator<N extends Number>` |
| `S, U` | Second, Third type | `Pair<S, U>` |

**Generic interface**:
```java
public interface Repository<T, ID> {
    T findById(ID id);
    List<T> findAll();
    void save(T entity);
    void deleteById(ID id);
}

// Implementation specifies the types:
public class PatientRepository implements Repository<Patient, String> {
    @Override
    public Patient findById(String id) { ... }
    // Patient replaces T, String replaces ID
}
```

### 3.3 Generic Methods

A method can have its own type parameter independent of the class:

```java
// Generic method — <T> declared before return type
public static <T> T getFirst(List<T> list) {
    return list.isEmpty() ? null : list.get(0);
}

// Usage — compiler infers T from the argument:
String first = getFirst(List.of("A", "B"));     // T = String
Integer first = getFirst(List.of(1, 2, 3));     // T = Integer

// Multiple type parameters:
public static <K, V> Map<K, V> singletonMap(K key, V value) {
    Map<K, V> map = new HashMap<>();
    map.put(key, value);
    return map;
}
```

### 3.4 Bounded Type Parameters

Restrict the types that can be used as type arguments:

**Upper bound** — `T extends Something` (T must be Something or its subclass):
```java
// T must be a Number or subclass (Integer, Double, Long, etc.)
public class Calculator<T extends Number> {
    private T value;
    
    public double doubleValue() {
        return value.doubleValue();    // Safe — Number has doubleValue()
    }
}

Calculator<Integer> intCalc = new Calculator<>();    // ✅ Integer extends Number
Calculator<Double> dblCalc = new Calculator<>();     // ✅ Double extends Number
// Calculator<String> strCalc = new Calculator<>();  // ❌ String doesn't extend Number

// Multiple bounds — T must satisfy ALL (class first, then interfaces)
public <T extends Comparable<T> & Serializable> T findMax(List<T> list) {
    // T must be both Comparable AND Serializable
}
```

### 3.5 Wildcards — `?`, `? extends T`, `? super T`

Wildcards allow flexibility when working with generic types as method parameters.

**Unbounded wildcard `?`** — accepts any type:
```java
public void printList(List<?> list) {
    for (Object item : list) {
        System.out.println(item);
    }
}
printList(List.of("A", "B"));       // ✅
printList(List.of(1, 2, 3));        // ✅
printList(List.of(new Patient()));  // ✅
```

**Upper bounded wildcard `? extends T`** — accepts T or any subclass of T:
```java
// "? extends Number" means: Integer, Double, Long, Float, etc.
public double sum(List<? extends Number> numbers) {
    double total = 0;
    for (Number n : numbers) {
        total += n.doubleValue();     // Safe — everything is at least a Number
    }
    return total;
}

sum(List.of(1, 2, 3));             // ✅ List<Integer>
sum(List.of(1.5, 2.5));           // ✅ List<Double>
// numbers.add(10);                 // ❌ Can't add! Don't know exact type
```

**Lower bounded wildcard `? super T`** — accepts T or any superclass of T:
```java
// "? super Integer" means: Integer, Number, Object
public void addNumbers(List<? super Integer> list) {
    list.add(10);                   // ✅ Safe — list definitely accepts Integer
    list.add(20);
    // Integer i = list.get(0);     // ❌ Can't read as Integer — might be Object
}

addNumbers(new ArrayList<Integer>());   // ✅
addNumbers(new ArrayList<Number>());    // ✅
addNumbers(new ArrayList<Object>());    // ✅
// addNumbers(new ArrayList<Double>()); // ❌ Double is not a superclass of Integer
```

### 3.6 PECS Principle (Producer Extends, Consumer Super)

> **PECS = Producer Extends, Consumer Super**

This is the golden rule for deciding between `? extends` and `? super`:

```
If the generic collection is a PRODUCER (you READ from it)  → use ? extends T
If the generic collection is a CONSUMER (you WRITE to it)   → use ? super T
If you both read AND write                                  → use exact type T (no wildcard)
```

**Visual**:
```
                      ? extends T
                    (PRODUCER — READ)
                    ┌──────────┐
                    │  ──────► │  You take items OUT
                    │ List     │  get(), iterate, stream
                    └──────────┘
                    Can read as T
                    Can NOT add (except null)


                       ? super T
                    (CONSUMER — WRITE)
                    ┌──────────┐
                    │ ◄──────  │  You put items IN
                    │ List     │  add(), addAll()
                    └──────────┘
                    Can add T (or subclasses of T)
                    Can NOT read as T (only as Object)
```

**Real example — Collections.copy()**:
```java
// JDK source:
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    //                       ↑ CONSUMER (writes)      ↑ PRODUCER (reads)
    for (int i = 0; i < src.size(); i++) {
        dest.set(i, src.get(i));   // Read from src (extends), Write to dest (super)
    }
}

// Usage:
List<Number> numbers = new ArrayList<>(Arrays.asList(0, 0, 0));
List<Integer> integers = List.of(1, 2, 3);
Collections.copy(numbers, integers);  // ✅ Copy integers into numbers
```

> [!TIP]
> **Memory trick for PECS**: 
> - **PE** = Producer Extends = "**P**ull out, **E**xtends" = You PULL items out
> - **CS** = Consumer Super = "**C**ram in, **S**uper" = You CRAM items in

### 3.7 Type Erasure — What Happens at Compile Time

**Generics exist only at compile time.** At runtime, all generic type information is **erased** and replaced with raw types.

```java
// What you write:
List<String> list = new ArrayList<>();
list.add("Hello");
String s = list.get(0);

// What the compiler produces (after type erasure):
List list = new ArrayList();         // Raw type — no <String>
list.add("Hello");
String s = (String) list.get(0);     // Compiler inserts cast automatically
```

**Consequences of type erasure**:
```java
// ❌ Cannot check generic type at runtime
if (list instanceof List<String>) { }    // Compile error!
// At runtime, it's just "List" — no String information exists

// ❌ Cannot create generic arrays
T[] array = new T[10];                    // Compile error!
// At runtime, T is erased — JVM doesn't know what type to create

// ❌ Cannot use instanceof with type parameter
if (obj instanceof T) { }                // Compile error!

// ❌ Cannot create instance of type parameter
T obj = new T();                          // Compile error!
```

**Type erasure rules**:
| Generic Type | Erased To |
|-------------|-----------|
| `T` (unbounded) | `Object` |
| `T extends Number` | `Number` |
| `T extends Comparable & Serializable` | `Comparable` (first bound) |
| `List<String>` | `List` |
| `Map<String, Integer>` | `Map` |

### 3.8 Generics Restrictions

| Restriction | Example | Why |
|-------------|---------|-----|
| No primitives | `List<int>` ❌ → `List<Integer>` ✅ | Type erasure replaces with Object — Object can't hold primitives |
| No `new T()` | `T obj = new T();` ❌ | Erased to Object — compiler doesn't know which constructor |
| No `new T[]` | `T[] arr = new T[10];` ❌ | Arrays need runtime type; erased T has no type info |
| No `instanceof T` | `obj instanceof T` ❌ | No type info at runtime |
| No static fields of type T | `static T field;` ❌ | Static is shared across all instances — which T? |
| No `catch(T)` | `catch (T e)` ❌ | JVM needs concrete type for catch |

**Workaround for creating arrays**:
```java
// Use Array.newInstance with Class<T>
@SuppressWarnings("unchecked")
public T[] createArray(Class<T> clazz, int size) {
    return (T[]) Array.newInstance(clazz, size);
}
```

---

## 4. Common Mistakes & Anti-Patterns

### Mistake 1: Using HashMap in Multi-threaded Code

```java
// ❌ DATA CORRUPTION — HashMap is not thread-safe
Map<String, Integer> map = new HashMap<>();

// Two threads incrementing the same key simultaneously:
// Thread 1: reads count=5, calculates 5+1=6, writes 6
// Thread 2: reads count=5 (before Thread 1 writes), calculates 5+1=6, writes 6
// Result: count=6 instead of 7 — lost update!

// ✅ USE ConcurrentHashMap with atomic operations
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
map.merge("visits", 1, Integer::sum);   // Atomic!
```

### Mistake 2: Not Understanding PriorityQueue Iteration Order

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(30); pq.offer(10); pq.offer(20);

// ❌ WRONG ASSUMPTION — iteration is NOT sorted!
for (int n : pq) {
    System.out.print(n + " ");   // Might print: 10 30 20 (heap order, NOT sorted!)
}

// ✅ CORRECT — use poll() to get sorted order
while (!pq.isEmpty()) {
    System.out.print(pq.poll() + " ");   // 10 20 30 (guaranteed sorted)
}
```

### Mistake 3: Raw Types Instead of Generics

```java
// ❌ RAW TYPE — loses all type safety (pre-Java 5 style)
List list = new ArrayList();
list.add("Hello");
list.add(42);                            // No compile error!
String s = (String) list.get(1);         // 💥 ClassCastException at runtime!

// ✅ PARAMETERIZED TYPE
List<String> list = new ArrayList<>();
// list.add(42);                          // ❌ Compile error — caught immediately!
```

### Mistake 4: `List<Object>` is NOT the Same as `List<?>`

```java
// ❌ WRONG — can't pass List<String> to List<Object>
public void process(List<Object> list) { ... }
process(new ArrayList<String>());   // ❌ Compile error!
// List<String> is NOT a subtype of List<Object> — generics are INVARIANT

// ✅ CORRECT — use wildcard
public void process(List<?> list) { ... }
process(new ArrayList<String>());   // ✅ Works
process(new ArrayList<Integer>());  // ✅ Works
```

### Mistake 5: Adding to `List<? extends T>`

```java
// ❌ CAN'T ADD to an upper-bounded wildcard list
List<? extends Number> numbers = new ArrayList<Integer>();
// numbers.add(10);     // ❌ Compile error!
// numbers.add(10.5);   // ❌ Compile error!
// Why? The list could be List<Integer>, List<Double>, or List<Float>
// The compiler can't guarantee 10 is safe (what if it's List<Double>?)

// ✅ CAN READ from it
Number n = numbers.get(0);   // ✅ Safe — everything is at least Number

// Remember: ? extends = PRODUCER = READ ONLY
```

### Mistake 6: Using Hashtable Instead of ConcurrentHashMap

```java
// ❌ LEGACY — Hashtable locks ENTIRE map on every operation
Hashtable<String, String> ht = new Hashtable<>();
// 100 threads all wait for a single lock — terrible throughput

// ✅ MODERN — ConcurrentHashMap allows concurrent access
ConcurrentHashMap<String, String> chm = new ConcurrentHashMap<>();
// 100 threads can read/write to different buckets simultaneously
```

### Mistake 7: Unchecked Cast Warning with Generics

```java
// ❌ UNSAFE CAST — "unchecked" warning, possible ClassCastException
Object obj = getFromDatabase();
List<Patient> patients = (List<Patient>) obj;   // ⚠️ Unchecked cast!
// At runtime, this is just (List) obj — no way to verify the generic type

// ✅ SAFER — verify element types
@SuppressWarnings("unchecked")  // Suppress only when you're 100% sure
List<Patient> patients = (List<Patient>) obj;
// Document WHY you're sure this is safe
```

### Mistake 8: Storing null in ConcurrentHashMap or TreeMap

```java
// ❌ UNEXPECTED NPE
ConcurrentHashMap<String, String> map = new ConcurrentHashMap<>();
map.put("key", null);     // 💥 NullPointerException!
map.put(null, "value");   // 💥 NullPointerException!

TreeMap<String, String> tree = new TreeMap<>();
tree.put(null, "value");  // 💥 NullPointerException! (needs to compare keys)

// ✅ KNOW YOUR MAP — check null support before using
// HashMap: one null key, multiple null values ✅
// LinkedHashMap: one null key, multiple null values ✅
// TreeMap: NO null key ❌, null values ✅
// ConcurrentHashMap: NO null key ❌, NO null value ❌
// Hashtable: NO null key ❌, NO null value ❌
```

---

## 5. Interview Questions & Answers

### Category A: Map Implementations (15 Questions)

---

**Q1 🟡: What is LinkedHashMap? How does it maintain order?**

**Answer**: LinkedHashMap extends HashMap and adds a doubly-linked list running through all entries. By default, it maintains **insertion order**. With `accessOrder=true` constructor parameter, it maintains **access order** — the most recently accessed entry moves to the tail. This makes it perfect for LRU cache implementation by overriding `removeEldestEntry()`.

---

**Q2 🟡: How would you implement an LRU Cache in Java?**

**Answer**: Use `LinkedHashMap` with `accessOrder = true` and override `removeEldestEntry()`:
```java
class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int maxSize;
    LRUCache(int maxSize) { super(16, 0.75f, true); this.maxSize = maxSize; }
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > maxSize;
    }
}
```
When size exceeds `maxSize`, the least recently used entry is auto-evicted.

---

**Q3 🟡: What is TreeMap? When would you use it over HashMap?**

**Answer**: TreeMap is a SortedMap backed by a Red-Black tree. Keys are automatically sorted. O(log n) operations. Use it when you need sorted keys, range queries (`subMap`, `headMap`, `tailMap`), or finding closest matches (`floor`, `ceiling`). If you only need key-value lookup, HashMap is faster (O(1)).

---

**Q4 🟢: How does ConcurrentHashMap achieve thread-safety?**

**Answer**: In Java 8+, ConcurrentHashMap uses **CAS (Compare-And-Swap)** for inserting into empty buckets (lock-free) and **synchronized on the first node** of each non-empty bucket. This allows multiple threads to read and write to different buckets simultaneously. Reads NEVER acquire locks. In Java 7, it used **Segment-based locking** with 16 segments, each with its own ReentrantLock.

---

**Q5 🟡: What is the difference between ConcurrentHashMap in Java 7 vs Java 8?**

**Answer**:
| Java 7 | Java 8 |
|--------|--------|
| Segment-based (16 segments, each with lock) | No segments — per-bucket locking |
| ReentrantLock per segment | CAS + synchronized per bucket node |
| Max 16 concurrent writers | Unlimited concurrent writers (one per bucket) |
| No treeification | Linked list → Red-Black tree at 8 nodes |
| Segment array cannot grow | Table grows dynamically (like HashMap) |

---

**Q6 🟡: Why does ConcurrentHashMap not allow null keys or values?**

**Answer**: Ambiguity. In a concurrent context, if `map.get(key)` returns `null`, you can't tell if the key doesn't exist or if the value IS null. In a single-threaded HashMap, you can call `containsKey()` to disambiguate, but in a concurrent map, the state might change between `get()` and `containsKey()` calls. Disallowing null eliminates this ambiguity.

---

**Q7 🟡: What is the difference between Hashtable, HashMap, and ConcurrentHashMap?**

**Answer**: Hashtable locks the entire map on every operation (legacy, slow). HashMap has no locking (fast, not thread-safe). ConcurrentHashMap uses fine-grained locking (fast AND thread-safe). Hashtable and ConcurrentHashMap reject null keys/values; HashMap allows them. Always use HashMap (single-threaded) or ConcurrentHashMap (multi-threaded). Never use Hashtable.

---

**Q8 🔴: What is a "weakly consistent" iterator?**

**Answer**: ConcurrentHashMap iterators are weakly consistent — they reflect the state of the map at some point during or since the iterator was created. They MAY reflect concurrent modifications but are NOT guaranteed to. They NEVER throw ConcurrentModificationException. This is a deliberate design trade-off: correctness over strict consistency, since locking the entire map for iteration would defeat the purpose.

---

**Q9 🟡: What is WeakHashMap? Give a use case.**

**Answer**: A Map that holds weak references to keys. When a key has no strong references elsewhere, GC can collect it and the entry is auto-removed. Use case: caching metadata about objects — when the object is GC'd, the cached metadata is automatically cleaned up, preventing memory leaks.

---

**Q10 🟡: What is IdentityHashMap? How is it different from HashMap?**

**Answer**: IdentityHashMap uses `==` (reference equality) for key comparison instead of `equals()`. Two objects with the same content but different references are treated as different keys. HashMap uses `equals()`. Use IdentityHashMap in serialization (tracking visited objects), proxy logic, or object identity tracking.

---

**Q11 🟡: What is EnumMap? Why prefer it for enum keys?**

**Answer**: A specialized Map for enum keys, backed by a simple array (one slot per enum constant). Enum ordinals serve as array indices — no hashing, no collisions, O(1) guaranteed, minimal memory. Much faster and more compact than HashMap with enum keys.

---

**Q12 🟡: Predict the output:**
```java
Map<String, String> map = new LinkedHashMap<>();
map.put("C", "3"); map.put("A", "1"); map.put("B", "2");
System.out.println(map.keySet());
```

**Answer**: `[C, A, B]` — LinkedHashMap preserves insertion order, not sorted order. If you wanted `[A, B, C]`, use TreeMap.

---

**Q13 🔴: How does ConcurrentHashMap.size() work in Java 8?**

**Answer**: It does NOT lock the entire map. Instead, it uses a **distributed counter** (an array of `CounterCell` objects, similar to `LongAdder`). Each thread increments its own cell, avoiding contention. `size()` sums all cells. This means `size()` returns an approximation during concurrent modifications — it's eventually consistent, not a point-in-time snapshot.

---

**Q14 🟡: Can you iterate ConcurrentHashMap while another thread modifies it?**

**Answer**: Yes. ConcurrentHashMap iterators are weakly consistent — they never throw ConcurrentModificationException. The iterator may or may not reflect concurrent modifications. This is safe and intentional for concurrent environments.

---

**Q15 🔴: What is `Collections.synchronizedMap()` vs ConcurrentHashMap?**

**Answer**: `synchronizedMap()` wraps every method with a single mutex — only ONE thread can do ANY operation at a time. ConcurrentHashMap uses per-bucket locking and CAS — multiple threads can operate on different buckets simultaneously. ConcurrentHashMap has significantly higher throughput under contention. Also, `synchronizedMap().keySet()` iteration still requires manual synchronization.

---

### Category B: Queue Questions (10 Questions)

---

**Q16 🟢: What is the difference between Queue and Stack?**

**Answer**: Queue is FIFO (First-In-First-Out) — first element added is first removed. Stack is LIFO (Last-In-First-Out) — last element added is first removed. In Java, use `ArrayDeque` for both: as Queue (`offerLast`/`pollFirst`) and as Stack (`push`/`pop`).

---

**Q17 🟡: What is PriorityQueue? Is it sorted?**

**Answer**: PriorityQueue is a heap-based queue where elements are dequeued in priority order (smallest first by default). **It is NOT sorted internally** — the underlying array maintains heap property, not sorted order. Only `poll()` guarantees order. Iteration order is undefined.

---

**Q18 🟡: What is the internal data structure of PriorityQueue?**

**Answer**: A binary min-heap represented as an array. For element at index `i`: parent is `(i-1)/2`, left child is `2*i+1`, right child is `2*i+2`. `offer()` adds at the end and "sifts up" (O(log n)). `poll()` removes root, moves last element to root, and "sifts down" (O(log n)). `peek()` returns root (O(1)).

---

**Q19 🟡: How to create a max-heap PriorityQueue?**

**Answer**: Pass `Comparator.reverseOrder()` to the constructor:
```java
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());
```
Or for custom objects: `new PriorityQueue<>(Comparator.comparingInt(Patient::getSeverity).reversed())`.

---

**Q20 🟡: What is the difference between `ArrayDeque` and `LinkedList` for Queue?**

**Answer**: Both implement `Deque`. `ArrayDeque` is faster — it uses a contiguous circular array (cache-friendly, no node allocation). `LinkedList` creates a Node object per element (scattered in heap, GC pressure). `ArrayDeque` doesn't allow null; `LinkedList` does. Use `ArrayDeque` by default.

---

**Q21 🟡: What is `ArrayDeque`? How does it work internally?**

**Answer**: A resizable circular array. It maintains `head` and `tail` pointers that wrap around the array. Both `offerFirst()`/`offerLast()` and `pollFirst()`/`pollLast()` are O(1). When full, it doubles the capacity. Does not allow null. Preferred over Stack and LinkedList for stack/queue operations.

---

**Q22 🟡: Why can't PriorityQueue contain null?**

**Answer**: PriorityQueue needs to compare elements for heap ordering. Comparing with null would throw NullPointerException in `compareTo()` or `Comparator.compare()`. Same reason TreeSet/TreeMap reject null.

---

**Q23 🟡: What is the difference between `offer()` and `add()` in Queue?**

**Answer**: Both insert an element. `add()` throws `IllegalStateException` if the queue is capacity-restricted and full. `offer()` returns `false` if full. Similarly: `remove()` throws exception on empty, `poll()` returns null. Use `offer`/`poll`/`peek` in production for safer handling.

---

**Q24 🟡: Predict the output:**
```java
PriorityQueue<String> pq = new PriorityQueue<>();
pq.offer("Banana");
pq.offer("Apple");
pq.offer("Cherry");
System.out.println(pq.peek());
System.out.println(pq);
```

**Answer**: `peek()` = `"Apple"` (smallest string lexicographically). `println(pq)` might show `[Apple, Banana, Cherry]` but the exact iteration order is NOT guaranteed to be sorted — only `poll()` guarantees order. `peek()` always returns the minimum.

---

**Q25 🔴: What is BlockingQueue? Name its implementations.**

**Answer**: A Queue that blocks threads on `take()` when empty (consumer waits for producer) and on `put()` when full (producer waits for consumer). Used in Producer-Consumer pattern. Implementations: `ArrayBlockingQueue` (bounded, array-backed), `LinkedBlockingQueue` (optionally bounded, linked-node), `PriorityBlockingQueue` (unbounded, priority-ordered), `SynchronousQueue` (zero-capacity, handoff), `DelayQueue` (elements available after delay).

---

### Category C: Generics (20 Questions)

---

**Q26 🟢: What are Generics in Java? Why were they introduced?**

**Answer**: Generics provide compile-time type safety for collections and classes. Introduced in Java 5 to: (1) catch type errors at compile time instead of runtime, (2) eliminate explicit casting, (3) enable writing reusable type-safe code. Before generics, everything was `Object` and required unsafe casts.

---

**Q27 🟢: What is type erasure?**

**Answer**: Generics exist only at compile time. The compiler removes (erases) all generic type information and replaces type parameters with their bounds (or `Object` if unbounded). `List<String>` becomes `List` at runtime. The compiler inserts casts automatically. This was done for backward compatibility with pre-Java 5 code.

---

**Q28 🟡: What is the difference between `List<Object>` and `List<?>`?**

**Answer**: `List<Object>` is a list that specifically holds `Object` type. You can `add(anything)` to it. `List<?>` is a list of unknown type — you can only read from it (as `Object`) but can NOT add anything (except null). `List<String>` can be passed to a `List<?>` parameter, but NOT to a `List<Object>` parameter. Generics are invariant.

---

**Q29 🟡: What is the difference between `? extends T` and `? super T`?**

**Answer**: 
- `? extends T` (upper bound): Accepts T or any subclass. READ-only (producer). Can read as T, can't add.
- `? super T` (lower bound): Accepts T or any superclass. WRITE-friendly (consumer). Can add T, can read only as Object.
- Remember **PECS**: Producer Extends, Consumer Super.

---

**Q30 🟡: What is the PECS principle? Give an example.**

**Answer**: **P**roducer **E**xtends, **C**onsumer **S**uper.
- If you READ from a collection (it produces values), use `? extends T`
- If you WRITE to a collection (it consumes values), use `? super T`

Example: `Collections.copy(List<? super T> dest, List<? extends T> src)` — reads from `src` (extends), writes to `dest` (super).

---

**Q31 🟡: Why can't you add elements to `List<? extends Number>`?**

**Answer**: Because the compiler doesn't know the actual type. The list could be `List<Integer>`, `List<Double>`, or `List<Float>`. If you try to add an `Integer`, but the actual list is `List<Double>`, you'd corrupt the list. The compiler prevents this by making upper-bounded wildcard lists read-only.

---

**Q32 🟡: Can you create an instance of a generic type? `new T()`?**

**Answer**: No. Due to type erasure, `T` is replaced with `Object` at runtime — the JVM doesn't know which constructor to call. Workaround: pass `Class<T>` and use reflection:
```java
public <T> T create(Class<T> clazz) throws Exception {
    return clazz.getDeclaredConstructor().newInstance();
}
```

---

**Q33 🟡: Can you create a generic array? `new T[10]`?**

**Answer**: No. Arrays need to know their component type at runtime for type checking (`ArrayStoreException`), but generics are erased. `new T[10]` would become `new Object[10]`, potentially hiding type errors. Workaround: use `Array.newInstance(Class<T>, size)` or use `ArrayList<T>` instead.

---

**Q34 🟡: What is a bounded type parameter?**

**Answer**: Restricting what types can be used as type arguments. `<T extends Number>` means T must be Number or a subclass. Multiple bounds: `<T extends Comparable<T> & Serializable>` — T must implement all listed interfaces. The class bound (if any) must come first.

---

**Q35 🟡: What is the difference between `<T extends Comparable<T>>` and `<T extends Comparable<? super T>>`?**

**Answer**: `<T extends Comparable<T>>` means T can compare with itself. `<T extends Comparable<? super T>>` is more flexible — T can compare with itself OR any of its supertypes. The second form is preferred because it works with inheritance. Example: `Integer` implements `Comparable<Integer>`, so both work. But if `SortedPatient extends Patient` and `Patient implements Comparable<Patient>`, only the second form allows `SortedPatient`.

---

**Q36 🟡: What is a generic method? How is it different from a generic class?**

**Answer**: A generic method has its own type parameter `<T>` independent of the class. The type is inferred from the arguments at the call site. A generic class defines `T` for the entire class. You can have a generic method in a non-generic class:
```java
public static <T> List<T> singletonList(T item) { return List.of(item); }
```

---

**Q37 🔴: What is type inference? How does the diamond operator work?**

**Answer**: Type inference lets the compiler deduce type arguments from context. The diamond operator `<>` (Java 7) lets you omit the type on the right side:
```java
// Before Java 7:
Map<String, List<Patient>> map = new HashMap<String, List<Patient>>();
// Java 7+:
Map<String, List<Patient>> map = new HashMap<>();   // Diamond operator infers types
```

---

**Q38 🟡: Can you use primitives with Generics?**

**Answer**: No. `List<int>` is illegal. Use wrapper classes: `List<Integer>`. This is because generics use type erasure — `T` is replaced with `Object`, and `Object` cannot hold primitives. Autoboxing/unboxing bridges the gap: `list.add(5)` autoboxes `int` 5 to `Integer.valueOf(5)`.

---

**Q39 🟡: What is the difference between `<T>` and `<?>`?**

**Answer**: `<T>` is a type parameter — you're declaring a type variable that can be referenced throughout the method/class. `<?>` is a wildcard — you don't know or care about the specific type. Use `<T>` when you need to reference the type (e.g., return type matches parameter type). Use `<?>` when you just want to accept any type without using it.

---

**Q40 🔴: Are Generics covariant? What about arrays?**

**Answer**: Generics are **invariant**: `List<Dog>` is NOT a subtype of `List<Animal>` even though `Dog` is a subtype of `Animal`. Arrays are **covariant**: `Dog[]` IS a subtype of `Animal[]` — but this leads to runtime `ArrayStoreException` if you put a `Cat` into a `Dog[]` through an `Animal[]` reference. Generics avoid this by catching the error at compile time.

```java
Object[] arr = new String[3];
arr[0] = 42;                    // Compiles ✅, crashes at runtime ❌ ArrayStoreException

// List<Object> list = new ArrayList<String>();   // ❌ Compile error! Caught early.
```

---

**Q41 🟡: What is a raw type? Why should you avoid it?**

**Answer**: A raw type is a generic class used without type parameters: `List list = new ArrayList()`. It disables type checking — you can add anything and get `ClassCastException` at runtime. Raw types exist for backward compatibility with pre-Java 5 code. Always use parameterized types: `List<String> list = new ArrayList<>()`.

---

**Q42 🟡: Can a static method access the class's type parameter?**

**Answer**: No. `static` members belong to the class, not instances. Type parameters are per-instance. A static method CAN have its OWN type parameter:
```java
class Box<T> {
    // static T value;                    // ❌ Can't use class T in static
    static <E> E wrap(E item) { return item; }  // ✅ Own type parameter E
}
```

---

**Q43 🔴: What is a recursive type bound?**

**Answer**: A type parameter that references itself: `<T extends Comparable<T>>`. This says "T must be comparable to itself." Used for natural ordering. Example: `Integer implements Comparable<Integer>`. Enables writing methods like:
```java
public static <T extends Comparable<T>> T max(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}
```

---

**Q44 🟡: Predict — does this compile?**
```java
List<Integer> ints = new ArrayList<>();
List<Number> nums = ints;
```

**Answer**: ❌ **Does NOT compile.** Generics are invariant. `List<Integer>` is NOT a subtype of `List<Number>`, even though `Integer extends Number`. This prevents type-unsafe operations like `nums.add(3.14)` which would corrupt the Integer list. Use `List<? extends Number>` if you need to accept both.

---

**Q45 🟡: What is `@SuppressWarnings("unchecked")`?**

**Answer**: An annotation to suppress compiler warnings about unchecked type casts involving generics. Use it ONLY when you're certain the cast is safe (e.g., framework code that you know produces the correct type). Always add a comment explaining WHY it's safe. Don't use it to hide legitimate type safety issues.

---

### Category D: Tricky Output & Scenario Questions (15 Questions)

---

**Q46 🟡: Predict the output:**
```java
Map<String, String> map = new LinkedHashMap<>(16, 0.75f, true); // access order
map.put("A", "1"); map.put("B", "2"); map.put("C", "3");
map.get("A");
System.out.println(map.keySet());
```

**Answer**: `[B, C, A]`. Access order mode: `get("A")` moves "A" to the end. Original order was A→B→C. After accessing A: B→C→A.

---

**Q47 🟡: Predict the output:**
```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(5); pq.offer(1); pq.offer(3);
pq.offer(2); pq.offer(4);
System.out.println(pq.poll() + " " + pq.poll() + " " + pq.poll());
```

**Answer**: `1 2 3`. PriorityQueue is a min-heap. `poll()` always removes and returns the smallest element.

---

**Q48 🟡: Can you do this?**
```java
List<String>[] array = new ArrayList<String>[10];
```

**Answer**: ❌ **Cannot create generic array.** Due to type erasure and array covariance, this would be unsafe. Use `List<List<String>>` or `@SuppressWarnings("unchecked") List<String>[] array = new ArrayList[10];` (unsafe cast).

---

**Q49 🟡: In your project, how did you use ConcurrentHashMap?**

**Answer**: "In the Healthcare project, we used ConcurrentHashMap for a shared patient record cache. Multiple request threads (from Tomcat's thread pool) could read and write to the cache simultaneously. We used `computeIfAbsent()` to load patient data from the database only once — if two threads requested the same patient simultaneously, only one would call the database, and the other would get the cached result. This avoided both data corruption (no raw HashMap) and performance bottleneck (no global lock like Hashtable)."

---

**Q50 🟡: What happens if you use a mutable key in a TreeMap?**

**Answer**: If you modify a key after inserting it, the tree's ordering is violated. The tree won't know the key has changed — it might not find the key on `get()`, and the sorted iteration could be incorrect. Always use immutable keys in TreeMap (and all Maps).

---

**Q51 🟡: How to synchronize iteration over a `Collections.synchronizedMap()`?**

**Answer**: You MUST manually synchronize on the map during iteration:
```java
Map<String, String> syncMap = Collections.synchronizedMap(new HashMap<>());
synchronized (syncMap) {    // Manual sync required!
    for (Map.Entry<String, String> e : syncMap.entrySet()) { ... }
}
```
This is one reason ConcurrentHashMap is preferred — its iterator is safe without external sync.

---

**Q52 🟡: What collection would you use for each scenario?**

**Answer**:
| Scenario | Collection | Why |
|----------|-----------|-----|
| Sorted unique patients by name | `TreeSet<Patient>` + `Comparator.comparing(Patient::getName)` | Auto-sorted, no duplicates |
| Cache with expiry on unused keys | `WeakHashMap` | Auto-removes when key is GC'd |
| Map with enum keys | `EnumMap` | Array-backed, extremely fast |
| Thread-safe patient cache | `ConcurrentHashMap` | Fine-grained locking |
| LRU cache | `LinkedHashMap(accessOrder=true)` | Auto-eviction of oldest |
| ER triage queue | `PriorityQueue` | Highest severity first |
| Recent history (undo) | `ArrayDeque` as stack | Push/pop O(1) |

---

**Q53 🟡: Can an abstract class be a generic type?**

**Answer**: Yes. Abstract classes can have type parameters:
```java
public abstract class BaseRepository<T, ID> {
    public abstract T findById(ID id);
    public abstract void save(T entity);
}
public class PatientRepository extends BaseRepository<Patient, String> { ... }
```

---

**Q54 🔴: What is the difference between `Comparable<T>` and `Comparable<? super T>` in generic bounds?**

**Answer**: `Comparable<T>` requires T to compare with exactly T. `Comparable<? super T>` allows T to compare with T or any supertype. The latter is more flexible. Example: if `Patient implements Comparable<Patient>` and `VIPPatient extends Patient`, then VIPPatient can be sorted via `<T extends Comparable<? super T>>` (compares as Patient) but NOT via `<T extends Comparable<T>>` (VIPPatient doesn't implement Comparable<VIPPatient>).

---

**Q55 🟡: How does `Collections.sort()` use generics?**

**Answer**: Its signature is: `<T extends Comparable<? super T>> void sort(List<T> list)`. This says: T must implement Comparable with T or a supertype of T. This allows sorting a `List<VIPPatient>` even if only the parent `Patient` class implements `Comparable<Patient>`.

---

**Q56 🔴: What is a bridge method in generics?**

**Answer**: A synthetic method generated by the compiler to preserve polymorphism after type erasure.

```java
class Box<T> { void set(T item) { } }
class StringBox extends Box<String> { void set(String item) { } }

// After erasure, Box has: void set(Object item)
// StringBox has: void set(String item) — different signature! Not an override!
// Compiler generates a bridge method:
// void set(Object item) { set((String) item); }  ← bridges the erased signature
```

---

**Q57 🟡: Can you overload methods that differ only in generic type?**

**Answer**: No, due to type erasure:
```java
void process(List<String> list) { }
void process(List<Integer> list) { }   // ❌ Compile error!
// Both erase to: void process(List list) — same signature after erasure
```

---

**Q58 🟡: What is `Deque` and why is it preferred over `Stack`?**

**Answer**: `Deque` (Double-Ended Queue) supports insertion/removal at both ends. `ArrayDeque` implements it. Preferred over `Stack` because: (1) Stack extends Vector — inherits synchronized overhead and Vector's full API (breaking LIFO), (2) ArrayDeque is much faster, (3) Deque provides a clean stack API (`push`, `pop`, `peek`).

---

**Q59 🟡: Can we override methods of a generic class with concrete types?**

**Answer**: Yes, when a concrete class extends a generic class:
```java
class Repository<T> { T findById(String id) { return null; } }
class PatientRepo extends Repository<Patient> {
    @Override
    Patient findById(String id) { ... }   // ✅ T becomes Patient
}
```

---

**Q60 🔴: What is the diamond problem with generics?**

**Answer**: When a class implements two generic interfaces with the same erased type:
```java
interface Processor<T> { void process(T item); }
class MyProcessor implements Processor<String>, Processor<Integer> { }
// ❌ Compile error! Both erase to process(Object) — ambiguous
```

---

> [!TIP]
> **Day 5 Completion Checklist** ✅
> - [ ] Know LinkedHashMap ordering modes (insertion vs access) and LRU cache implementation
> - [ ] Know TreeMap is Red-Black tree with O(log n) and NavigableMap methods
> - [ ] **ConcurrentHashMap**: Can explain Java 7 (segments) vs Java 8 (CAS + per-node sync)
> - [ ] Know why ConcurrentHashMap doesn't allow null
> - [ ] Understand WeakHashMap (weak references), IdentityHashMap (== vs equals), EnumMap (array-backed)
> - [ ] Know PriorityQueue is a min-heap (array-backed), iteration is NOT sorted
> - [ ] Know ArrayDeque is a circular array, preferred for both Stack and Queue
> - [ ] Understand why generics exist (type safety, no casting)
> - [ ] Know bounded types (`T extends Number`), wildcards (`? extends`, `? super`)
> - [ ] **PECS**: Producer Extends, Consumer Super
> - [ ] Understand type erasure — generics erased at compile time, replaced with Object/bound
> - [ ] Know generics restrictions (no primitives, no new T(), no new T[], no instanceof T)
> - [ ] Can predict output for all tricky questions

---

**Tomorrow (Day 6)**: Multithreading — Thread creation (Thread vs Runnable), thread lifecycle (6 states diagram), start() vs run(), sleep/join/yield, daemon threads, synchronized (method/block), volatile, deadlock, wait/notify/notifyAll, producer-consumer pattern 🚀
