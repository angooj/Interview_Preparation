# 📘 Day 5 — Collections Framework (Part 2) + Generics Deep Dive

**Duration**: ~5 hours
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
   - 1.8 NavigableMap in Anger — Range Queries That Replace Loops
   - 1.9 Choosing a Map — The Complete Decision Matrix
   - 1.10 ConcurrentHashMap — Atomicity Boundaries & the Java 8 Bulk API
   - 1.11 ConcurrentSkipListMap — Sorted and Concurrent
   - 1.12 Building an LRU Cache — The Full Walkthrough
2. [Queue & Deque Implementations](#2-queue--deque-implementations)
   - 2.1 Queue Interface
   - 2.2 PriorityQueue (Min-Heap Internals)
   - 2.3 Deque Interface
   - 2.4 ArrayDeque (Circular Array Internals)
   - 2.5 BlockingQueue (Preview)
   - 2.6 Which Queue When?
   - 2.7 Stack vs ArrayDeque vs LinkedList — Pick ArrayDeque
   - 2.8 PriorityQueue — Tracing the Heap, and the Three Traps
   - 2.9 Every Queue Implementation, Compared
   - 2.10 Converting Between Collections, Arrays and Maps
3. [Generics Deep Dive](#3-generics-deep-dive)
   - 3.1 Why Generics Exist
   - 3.2 Generic Classes & Interfaces
   - 3.3 Generic Methods
   - 3.4 Bounded Type Parameters
   - 3.5 Wildcards — `?`, `? extends T`, `? super T`
   - 3.6 PECS Principle (Producer Extends, Consumer Super)
   - 3.7 Type Erasure — What Happens at Compile Time
   - 3.8 Generics Restrictions
   - 3.9 Type Inference — How the Compiler Fills in the Blanks
   - 3.10 Bridge Methods — The Synthetic Methods Erasure Creates
   - 3.11 Generic Arrays, Varargs & Heap Pollution
   - 3.12 Recursive Generic Bounds — `<T extends Comparable<T>>`
   - 3.13 Reading Real Generic Signatures
   - 3.14 Generics Scenario Workshop
   - 3.15 Wildcard Capture & the Helper-Method Idiom
   - 3.16 Generic Type Bounds With Multiple Constraints
   - 3.17 What Type Erasure Removes — and What It Keeps
4. [Common Mistakes & Anti-Patterns (10)](#4-common-mistakes--anti-patterns)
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

### 1.8 `NavigableMap` in Anger — Range Queries That Replace Loops

The navigation API looks like trivia until you see what it replaces. Every method below turns an O(n) scan into an O(log n) tree descent.

#### Range Views Are Live Views

```java
TreeMap<LocalDate, Integer> admissionsByDate = new TreeMap<>();
admissionsByDate.put(LocalDate.of(2026, 8, 1), 12);
admissionsByDate.put(LocalDate.of(2026, 8, 5), 8);
admissionsByDate.put(LocalDate.of(2026, 8, 9), 15);
admissionsByDate.put(LocalDate.of(2026, 8, 14), 4);

// All admissions in the first fortnight — O(log n) to locate, then iterate the range
SortedMap<LocalDate, Integer> firstHalf =
    admissionsByDate.subMap(LocalDate.of(2026, 8, 1), LocalDate.of(2026, 8, 15));

// Inclusive/exclusive control on BOTH ends (NavigableMap overload)
NavigableMap<LocalDate, Integer> inclusive =
    admissionsByDate.subMap(LocalDate.of(2026, 8, 1), true,
                            LocalDate.of(2026, 8, 14), true);   // both ends included
```

> [!CAUTION]
> **`subMap`, `headMap` and `tailMap` return live views, not copies** — exactly like `List.subList` (Day 4 §2.9). Writing to the view writes to the `TreeMap`, and writing a key *outside* the range throws `IllegalArgumentException: key out of range`. Iterating a view while structurally modifying the parent throws `ConcurrentModificationException`.

| Method | Default bound behaviour |
|--------|------------------------|
| `headMap(k)` | keys **<** k (exclusive) |
| `headMap(k, true)` | keys **≤** k |
| `tailMap(k)` | keys **≥** k (inclusive) |
| `tailMap(k, false)` | keys **>** k |
| `subMap(a, b)` | `[a, b)` — low inclusive, high exclusive |
| `subMap(a, ia, b, ib)` | fully controlled |

> [!IMPORTANT]
> **Remember the asymmetry: `headMap` is exclusive by default, `tailMap` is inclusive.** It mirrors `subMap(a, b)` being `[a, b)`, which in turn mirrors `String.substring` and `List.subList`. Java is consistent about half-open ranges — but candidates still guess wrong roughly half the time.

#### The Four Navigation Methods, Side by Side

```java
TreeMap<Integer, String> tiers = new TreeMap<>();
tiers.put(0, "Standard"); tiers.put(50, "Silver");
tiers.put(100, "Gold");   tiers.put(500, "Platinum");
```

| Call | Meaning | Result for key = 100 | Result for key = 75 |
|------|---------|---------------------|---------------------|
| `lowerKey(k)` | greatest key **strictly <** k | `50` | `50` |
| `floorKey(k)` | greatest key **≤** k | `100` | `50` |
| `ceilingKey(k)` | smallest key **≥** k | `100` | `100` |
| `higherKey(k)` | smallest key **strictly >** k | `500` | `100` |

```java
// ⭐ The "which tier does this score fall into?" pattern — one call, O(log n)
public String tierFor(int score) {
    Map.Entry<Integer, String> e = tiers.floorEntry(score);
    return e == null ? "Unranked" : e.getValue();
}
tierFor(0);    // "Standard"
tierFor(87);   // "Silver"    ← floor of 87 is 50
tierFor(1000); // "Platinum"
```

> [!TIP]
> **This is the canonical `TreeMap` interview answer.** "When would you use a `TreeMap` over a `HashMap`?" — *"When I need range queries or nearest-key lookups. A rate table, a tier table, or a time-series where I need 'the most recent reading at or before time T'. With a `HashMap` that is an O(n) scan; with a `TreeMap`'s `floorEntry` it is O(log n)."*

#### Entry-Returning and Polling Variants

```java
tiers.firstEntry();        // 0=Standard    — smallest, without removing
tiers.lastEntry();         // 500=Platinum
tiers.pollFirstEntry();    // 0=Standard    — smallest, AND removes it
tiers.pollLastEntry();     // 500=Platinum  — largest,  AND removes it
tiers.descendingMap();     // a reverse-ordered VIEW
tiers.navigableKeySet();   // NavigableSet view of the keys
tiers.descendingKeySet();  // keys, largest first
```

> [!NOTE]
> **Prefer the `*Entry` forms over the `*Key` forms when you need the value too.** `floorEntry(k)` is one tree descent; `floorKey(k)` followed by `get(key)` is two. And the `Entry` form distinguishes "no such key" (`null` entry) from "key maps to null" — which `TreeMap` permits for values, though not for keys.

---

### 1.9 Choosing a `Map` — The Complete Decision Matrix

| | `HashMap` | `LinkedHashMap` | `TreeMap` | `Hashtable` | `ConcurrentHashMap` | `EnumMap` | `WeakHashMap` | `IdentityHashMap` |
|---|---|---|---|---|---|---|---|---|
| **Ordering** | None | Insertion or access | Sorted by key | None | None | Ordinal | None | None |
| **get/put** | O(1) | O(1) | O(log n) | O(1) | O(1) | O(1) | O(1) | O(1) |
| **null key** | ✅ one | ✅ one | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| **null value** | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Thread-safe** | ❌ | ❌ | ❌ | ✅ coarse | ✅ fine-grained | ❌ | ❌ | ❌ |
| **Key comparison** | `equals` | `equals` | `compareTo` | `equals` | `equals` | ordinal | `equals` | **`==`** |
| **Backing structure** | Bucket array | Buckets + linked list | Red-black tree | Bucket array | Buckets + CAS | Plain array | Buckets + `WeakReference` | Two-slot open addressing |
| **Extra memory per entry** | Baseline | +2 references | Highest (tree nodes) | Baseline | Baseline | **Lowest** | + reference queue | Low |

#### Memory Footprint — Roughly, Per Entry (64-bit JVM, compressed oops)

```
HashMap.Node          ≈ 32 bytes  (header 12 + hash 4 + key ref 4 + value ref 4 + next 4, padded)
LinkedHashMap.Entry   ≈ 40 bytes  (Node + before/after references)
TreeMap.Entry         ≈ 40 bytes  (key, value, left, right, parent, colour)
EnumMap               ≈  4 bytes  (one array slot — no per-entry object at all)

Plus the bucket array itself: capacity × 4 bytes, at ~75% occupancy.
```

> [!IMPORTANT]
> **`EnumMap` is dramatically cheaper because it has no entry objects at all** — it is a plain `Object[]` indexed by `ordinal()`, with a parallel array of keys. No hashing, no collisions, no `Node` allocation. Whenever the key type is an enum, `EnumMap` is strictly better than `HashMap` on every axis: faster, smaller, and iterating in declaration order.

#### The Selection Rules, Compressed

```
Keys are enum constants?              → EnumMap
Need sorted keys or range queries?    → TreeMap
Need insertion order for output?      → LinkedHashMap
Need an LRU cache?                    → LinkedHashMap(accessOrder = true)
Shared across threads?                → ConcurrentHashMap
Keys must not prevent GC (a cache)?   → WeakHashMap
Comparing by reference identity?      → IdentityHashMap
Legacy code only?                     → Hashtable   (otherwise never)
Everything else                       → HashMap      ⭐
```

> [!CAUTION]
> **`WeakHashMap` is not a general-purpose cache.** Entries vanish whenever the *key* becomes unreachable, which is unpredictable and GC-timing-dependent. It works for canonicalising maps and metadata keyed on objects you do not own (its actual JDK use). For a real cache you want a bounded, eviction-policy cache — `LinkedHashMap` with `removeEldestEntry`, or Caffeine/Ehcache. Saying this shows you understand *why* `WeakHashMap` exists rather than just what it does.

> [!TIP]
> **From Your Project**: The Healthcare in-request lookup map is a plain `HashMap` (single-threaded, thrown away at the end of the request); the shared patient cache is a `ConcurrentHashMap` (multiple request threads); and the `AdmissionStatus → handler` dispatch table is an `EnumMap`. Three maps, three different implementations, each justified by one property — that is exactly the structure of a strong answer to "which Map do you use?"

---

### 1.10 `ConcurrentHashMap` — Atomicity Boundaries and the Java 8 Bulk API

You know the internals. The part interviewers push on is **what is atomic and what is not**, because that is where real bugs live.

#### The Atomicity Boundary

```java
ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();

// ❌ NOT atomic — three separate atomic calls, with gaps in between
if (!counts.containsKey(key)) {        // thread A checks: absent
    counts.put(key, 1);                //   thread B does the same → one increment LOST
}

// ❌ NOT atomic — read, compute, write
Integer current = counts.get(key);
counts.put(key, current == null ? 1 : current + 1);   // classic lost-update race

// ✅ ATOMIC — a single call, performed under the bin lock
counts.merge(key, 1, Integer::sum);
counts.computeIfAbsent(key, k -> 1);
counts.putIfAbsent(key, 1);
counts.replace(key, expectedOld, newValue);           // compare-and-set semantics
```

> [!IMPORTANT]
> **"Thread-safe" means each individual method is atomic — it does not make sequences of methods atomic.** This is the single most valuable sentence you can say about `ConcurrentHashMap`. Every check-then-act pattern (`containsKey` then `put`, `get` then `put`) is a race no matter how thread-safe the individual calls are. The atomic compound methods exist precisely to close that gap.

| Operation | Atomic? | Use instead |
|-----------|---------|-------------|
| `get` / `put` / `remove` individually | ✅ | — |
| `containsKey` + `put` | ❌ | `putIfAbsent` |
| `get` + compute + `put` | ❌ | `compute` / `merge` |
| `get` + `remove` | ❌ | `remove(key, expectedValue)` |
| `size()` | ⚠️ approximate | `mappingCount()` for a `long` estimate |
| Iteration | ✅ weakly consistent | — |

> [!CAUTION]
> **`size()` on a `ConcurrentHashMap` is an estimate**, not a snapshot — it may be stale the moment it returns, and on a busy map it can even be briefly negative in older JDKs. Java 8 added `mappingCount()`, which returns a `long` and is documented as an estimate, making the contract explicit. Never write `if (map.size() == 0)` as a concurrency guard; use `isEmpty()` for the check, and accept that even that is a point-in-time observation.

#### Weakly Consistent Iteration

```java
ConcurrentHashMap<String, Patient> cache = new ConcurrentHashMap<>();

for (Map.Entry<String, Patient> e : cache.entrySet()) {
    // ✅ NEVER throws ConcurrentModificationException
    // ⚠️ MAY or MAY NOT see entries added by other threads during iteration
    // ✅ Will never see an entry twice, and never a half-written entry
}
```

| | Fail-fast (`HashMap`) | Weakly consistent (`ConcurrentHashMap`) |
|---|---|---|
| Concurrent modification | ❌ `ConcurrentModificationException` | ✅ No exception |
| Sees concurrent updates | — | Maybe — no guarantee either way |
| Iterates a snapshot? | No | No — it is a live traversal |
| Memory cost | None | None (unlike `CopyOnWriteArrayList`, which copies) |

> [!NOTE]
> **Weakly consistent is not the same as fail-safe.** `CopyOnWriteArrayList` really does iterate an immutable snapshot, so it is genuinely fail-safe. `ConcurrentHashMap` traverses the live table and simply tolerates concurrent change. Both avoid the exception; only one gives you a consistent view. Using the terms precisely is a small thing that reads as expertise.

#### The Java 8 Bulk Operations

Java 8 added parallel-capable bulk methods. Each takes a **parallelism threshold**: the map size above which it splits the work across the common ForkJoinPool.

```java
ConcurrentHashMap<String, Patient> map = new ConcurrentHashMap<>();

// forEach — threshold 1 means "parallelise aggressively"
map.forEach(1, (k, v) -> System.out.println(k + " → " + v.getName()));

// forEach with a transformer — only non-null results are consumed
map.forEach(1, (k, v) -> v.isCritical() ? v.getName() : null,
               name -> alertService.notify(name));

// search — returns the FIRST non-null result found, then short-circuits
String found = map.search(1, (k, v) -> v.getWard().equals("ICU") ? k : null);

// reduce — combine all entries
int totalStay = map.reduceValues(1, Patient::getStayDays, Integer::sum);
long criticalCount = map.reduceValuesToLong(1, p -> p.isCritical() ? 1L : 0L, 0L, Long::sum);
```

| Family | Variants |
|--------|----------|
| `forEach` | `forEachKey`, `forEachValue`, `forEachEntry` |
| `search` | `searchKeys`, `searchValues`, `searchEntries` |
| `reduce` | `reduceKeys`, `reduceValues`, `reduceEntries` (+ `ToInt`/`ToLong`/`ToDouble` forms) |

> [!CAUTION]
> **The threshold argument is `Long.MAX_VALUE` for sequential execution, not `0`.** Passing `1` means "always parallelise"; passing `Long.MAX_VALUE` means "never". Getting this backwards silently runs everything on one thread (or floods the common pool). And these bulk methods do **not** lock the whole map — they see a weakly consistent view, so they are for aggregation and monitoring, not for operations that need a consistent snapshot.

#### `KeySetView` — `ConcurrentHashMap` as a Concurrent Set

There is no `ConcurrentHashSet` in the JDK. This is the idiom:

```java
Set<String> activeIds = ConcurrentHashMap.newKeySet();          // Java 8+
activeIds.add("P-1024");
activeIds.remove("P-1024");
activeIds.contains("P-1024");

// Pre-Java 8 equivalent
Set<String> old = Collections.newSetFromMap(new ConcurrentHashMap<>());
```

> [!TIP]
> **"How do you make a thread-safe Set?" — `ConcurrentHashMap.newKeySet()`.** The alternatives are `Collections.synchronizedSet` (coarse lock, manual iteration locking) and `CopyOnWriteArraySet` (O(n) writes, good only for tiny read-heavy sets). Naming all three and explaining the trade-off is a complete answer.

> [!TIP]
> **From Your Project**: The Healthcare patient cache uses `computeIfAbsent(id, this::loadFromDatabase)`, which guarantees the database is hit **once** even when ten request threads ask for the same patient simultaneously — the others block on the bin lock and receive the cached result. Be ready for the follow-up though: because the mapping function runs while holding that bin lock, a slow database call blocks other threads touching the same bin. For expensive loads, the production answer is a real cache with an async loader (Caffeine's `AsyncLoadingCache`), and knowing that boundary is what makes the answer credible.

---

### 1.11 `ConcurrentSkipListMap` — Sorted *and* Concurrent

`TreeMap` is sorted but not thread-safe. `ConcurrentHashMap` is thread-safe but unsorted. When you need both, the answer is `ConcurrentSkipListMap` — and almost no candidate can name it.

#### What a Skip List Is

```
A skip list is a layered linked list. Higher levels act as express lanes.

Level 3:  HEAD ─────────────────────────────────► 50 ──────────────► NIL
Level 2:  HEAD ──────────► 20 ──────────────────► 50 ──────► 80 ───► NIL
Level 1:  HEAD ─► 10 ────► 20 ────► 30 ────────► 50 ─► 70 ─► 80 ───► NIL
Level 0:  HEAD ─► 10 ─► 15 ─► 20 ─► 30 ─► 40 ─► 50 ─► 70 ─► 80 ─► 90 ─► NIL
          (the complete, sorted linked list)

Searching for 70:
  Start at the TOP-LEFT. Move right while next ≤ target, else drop a level.
  L3: HEAD → 50 (50 < 70, stay) → next is NIL, drop
  L2: 50 → 80 (80 > 70, don't move), drop
  L1: 50 → 70  ✅ found

  Each node is promoted to the next level with probability ½,
  so the expected height is O(log n) and search is O(log n).
```

| | `TreeMap` | `ConcurrentSkipListMap` |
|---|---|---|
| **Structure** | Red-black tree | Skip list (layered linked lists) |
| **Sorted** | ✅ | ✅ |
| **Thread-safe** | ❌ | ✅ **lock-free** (CAS on node links) |
| **get/put/remove** | O(log n) guaranteed | O(log n) **expected** |
| **`size()`** | O(1) | **O(n)** — it must traverse! |
| **Iteration** | Fail-fast | Weakly consistent |
| **null keys** | ❌ | ❌ |

```java
ConcurrentNavigableMap<LocalDateTime, Reading> readings = new ConcurrentSkipListMap<>();

readings.put(LocalDateTime.now(), reading);              // thread-safe, keeps sort order
readings.floorEntry(someTime);                           // nearest reading at or before
readings.subMap(startTime, endTime);                     // concurrent range query
readings.pollFirstEntry();                               // atomic remove-smallest
```

> [!CAUTION]
> **`ConcurrentSkipListMap.size()` is O(n).** There is no maintained count — a concurrent counter would be a contention bottleneck and would be stale anyway, so the implementation traverses the bottom level instead. Calling `size()` in a loop over a large skip list is an accidental O(n²). Use `isEmpty()` (which is O(1)) for emptiness checks.

> [!IMPORTANT]
> **Why a skip list rather than a concurrent red-black tree?** Because tree rebalancing requires rotations that touch multiple nodes at once — very hard to do lock-free. A skip list's insert only splices a node into a few linked lists, each splice being a single CAS. The structure trades a guaranteed bound for a probabilistic one in exchange for lock-free concurrency. That trade-off is the entire answer, and it is a genuinely senior-level one.

#### The Concurrent Collections Roundup

| Need | Use | Notes |
|------|-----|-------|
| Concurrent `Map` | `ConcurrentHashMap` | The default choice |
| Concurrent **sorted** `Map` | `ConcurrentSkipListMap` | Range queries under concurrency |
| Concurrent `Set` | `ConcurrentHashMap.newKeySet()` | No `ConcurrentHashSet` exists |
| Concurrent **sorted** `Set` | `ConcurrentSkipListSet` | Backed by a skip list map |
| Read-heavy `List` | `CopyOnWriteArrayList` | Writes are O(n) — listeners, config |
| Read-heavy `Set` | `CopyOnWriteArraySet` | Backed by `CopyOnWriteArrayList`, so `contains` is O(n) |
| Producer-consumer handoff | `ArrayBlockingQueue` / `LinkedBlockingQueue` | Day 7 |
| Non-blocking queue | `ConcurrentLinkedQueue` | Lock-free, unbounded |
| Non-blocking deque | `ConcurrentLinkedDeque` | Lock-free, both ends |

> [!CAUTION]
> **`CopyOnWriteArraySet` is backed by an array, so `contains` is O(n), not O(1).** It is a `Set` by behaviour, not by implementation — duplicate checking is a linear scan on every add, making `add` O(n) *before* the array copy. Use it only for genuinely tiny, read-dominated sets (event listeners). For anything larger, `ConcurrentHashMap.newKeySet()` gives O(1) membership.

> [!TIP]
> **From Your Project**: A time-series of vital-sign readings written by a background poller and read by API threads for "the latest reading before time T" is the textbook `ConcurrentSkipListMap` case — sorted, concurrent, and range-queried. Naming it when an interviewer asks "what if you need a sorted map across threads?" is memorable precisely because most candidates answer "synchronize a TreeMap".

---

### 1.12 Building an LRU Cache — The Full Walkthrough

"Implement an LRU cache" is one of the most frequently asked design-and-code questions. Java hands you the answer in six lines, but you must be able to explain *why* it works and what it costs.

#### The Six-Line Version

```java
public class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public LruCache(int capacity) {
        super(16, 0.75f, true);           // ⭐ accessOrder = true — the whole trick
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;          // ⭐ called after every put; true → evict head
    }
}
```

#### Tracing It

```java
LruCache<String, Integer> cache = new LruCache<>(3);

cache.put("A", 1);        // [A]
cache.put("B", 2);        // [A, B]
cache.put("C", 3);        // [A, B, C]              ← at capacity
cache.get("A");           // [B, C, A]              ← access moves A to the tail
cache.put("D", 4);        // [C, A, D]              ← B (the head) is evicted
System.out.println(cache); // {C=3, A=1, D=4}
System.out.println(cache.containsKey("B"));  // false — evicted
```

```
The doubly-linked list is the ordering layer over HashMap's buckets:

  head (LEAST recently used)                    tail (MOST recently used)
    │                                                       │
    ▼                                                       ▼
  [B] ←──────► [C] ←──────► [A]                        after get("A")
   ↑                                                    A was unlinked from
   └── evicted first when removeEldestEntry returns true  the middle and
                                                          re-appended at the tail
```

| Mechanism | What it does |
|-----------|-------------|
| `accessOrder = true` | `get()` and `getOrDefault()` call `afterNodeAccess()`, moving the entry to the tail |
| `removeEldestEntry(eldest)` | Called by `HashMap.putVal` via `afterNodeInsertion`; returning `true` removes the **head** |
| Doubly-linked list | Makes the move-to-tail operation O(1) — no scanning |

> [!IMPORTANT]
> **Why is this O(1) for every operation?** Lookup is `HashMap`'s O(1) hash. Reordering is an O(1) relink of three nodes in the doubly-linked list — there is no shifting and no search. If you were asked to build an LRU cache *from scratch*, the expected answer is precisely this combination: **a HashMap for lookup plus a doubly-linked list for recency ordering**. Stating that pairing explicitly is what the question is testing; the `LinkedHashMap` shortcut is the follow-up.

#### The Four Caveats

```java
// ⚠️ 1. NOT thread-safe — LinkedHashMap inherits no synchronization
Map<String, V> safe = Collections.synchronizedMap(new LruCache<>(100));
// …and you must still lock manually around iteration (Day 4 §5.5.4)

// ⚠️ 2. get() is a STRUCTURAL modification when accessOrder = true
for (String k : cache.keySet()) {
    cache.get(k);                  // ❌ ConcurrentModificationException — get() reorders!
}

// ⚠️ 3. Extending a concrete collection is fragile (Effective Java Item 18)
//     Prefer composition when the cache needs its own API:
public class LruCache<K, V> {
    private final LinkedHashMap<K, V> map;      // ✅ delegate, don't inherit
    public V get(K k) { return map.get(k); }
}

// ⚠️ 4. No TTL, no statistics, no weak values, no async loading
```

> [!CAUTION]
> **Caveat 2 is the one that catches people.** With `accessOrder = true`, `get()` mutates the linked list, so it bumps `modCount` and invalidates any live iterator. A read-only-looking loop throws `ConcurrentModificationException`. Iterate over a copy — `new ArrayList<>(cache.keySet())` — if you must read every entry.

#### When to Use a Real Cache Library

| Requirement | `LinkedHashMap` LRU | Caffeine / Ehcache |
|-------------|--------------------|--------------------|
| Size-bounded eviction | ✅ | ✅ |
| Thread-safe | ❌ manual | ✅ |
| Time-based expiry (TTL) | ❌ | ✅ |
| Async / refresh-ahead loading | ❌ | ✅ |
| Hit/miss statistics | ❌ | ✅ |
| Weak/soft value references | ❌ | ✅ |
| Zero dependencies | ✅ | ❌ |

> [!TIP]
> **From Your Project**: For the Healthcare reference-data cache (department lists, diagnosis code tables) a `LinkedHashMap`-based LRU behind a `ConcurrentHashMap` front was adequate because the data is small and rarely changes. The moment a TTL was needed — so a code-table update propagates without a restart — the honest answer is to stop hand-rolling and use Spring's `@Cacheable` with a Caffeine backend. Knowing *when to stop building your own* is a maturity signal interviewers actively look for.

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

### 2.7 `Stack` vs `ArrayDeque` vs `LinkedList` — Pick `ArrayDeque`

Java gives you three ways to implement a LIFO stack. Only one is the right default, and knowing why is a reliable interview question.

| | `Stack` (legacy) | `ArrayDeque` | `LinkedList` |
|---|---|---|---|
| **Introduced** | Java 1.0 | Java 6 | Java 1.2 |
| **Backing structure** | `Vector` (array) | Circular array | Doubly-linked nodes |
| **Synchronized** | ✅ Every method | ❌ | ❌ |
| **Push/pop** | O(1), but locked | **O(1), no lock** | O(1), but allocates a node |
| **Memory per element** | 1 array slot | 1 array slot | Node: ~40 bytes (prev, next, item, header) |
| **Cache locality** | ✅ Good (contiguous) | ✅ **Good** | ❌ Poor (scattered nodes) |
| **`null` allowed** | ✅ | ❌ | ✅ |
| **Iteration order** | ⚠️ **Bottom-to-top** — not stack order! | Top-to-bottom (correct LIFO) | Head-to-tail |
| **Recommended?** | ❌ Never for new code | ✅ **Yes** | ⚠️ Only if you need `List` too |

```java
// ❌ Legacy — synchronized overhead you don't need, and a surprising iteration order
Stack<String> stack = new Stack<>();
stack.push("a"); stack.push("b"); stack.push("c");
System.out.println(stack);           // [a, b, c]  ← BOTTOM first! Not LIFO order.
for (String s : stack) System.out.print(s);   // abc — iterates bottom-to-top

// ✅ Modern — faster, and iterates in the order you pop
Deque<String> stack = new ArrayDeque<>();
stack.push("a"); stack.push("b"); stack.push("c");
System.out.println(stack);           // [c, b, a]  ← TOP first, matches pop order
stack.pop();                         // "c"
stack.peek();                        // "b"
```

> [!CAUTION]
> **`Stack` extends `Vector`, which is the real problem.** Because it is a `List`, it exposes `get(i)`, `add(i, e)` and `remove(i)` — you can reach into the middle of a "stack", which defeats the abstraction entirely. `stack.get(0)` returns the *bottom* element. Java's own documentation now recommends `Deque` for stack operations. This is the textbook example of inheritance used where composition belonged (Day 1 §13).

#### `Deque` — One Interface, Two Data Structures

```java
Deque<String> d = new ArrayDeque<>();

// ── As a STACK (LIFO) — use the push/pop/peek family ──
d.push("a");     // addFirst
d.pop();         // removeFirst — throws NoSuchElementException if empty
d.peek();        // peekFirst   — returns null if empty

// ── As a QUEUE (FIFO) — use the offer/poll family ──
d.offer("a");    // addLast
d.poll();        // removeFirst — returns null if empty
d.peek();        // peekFirst
```

| Operation | Throws on failure | Returns special value |
|-----------|------------------|----------------------|
| Insert at head | `addFirst(e)` | `offerFirst(e)` → `false` |
| Insert at tail | `addLast(e)` | `offerLast(e)` → `false` |
| Remove head | `removeFirst()` → exception | `pollFirst()` → `null` |
| Remove tail | `removeLast()` → exception | `pollLast()` → `null` |
| Examine head | `getFirst()` → exception | `peekFirst()` → `null` |
| Examine tail | `getLast()` → exception | `peekLast()` → `null` |

> [!IMPORTANT]
> **Every `Queue`/`Deque` operation comes in two flavours: throwing and returning.** `add`/`remove`/`element` throw; `offer`/`poll`/`peek` return `false`/`null`. Use the throwing forms when an empty queue is a bug, and the returning forms when it is a normal condition. Mixing them up is how you get either a swallowed error or an unexpected `NoSuchElementException` — and "what is the difference between `add` and `offer`?" is asked constantly.

#### Why `ArrayDeque` Beats `LinkedList` as a Queue

```
LinkedList as a queue — every offer() allocates a Node:

  [head] → Node{item,prev,next} → Node{...} → Node{...} → [tail]
            ↑ 40 bytes           ↑ scattered across the heap
            ↑ a GC candidate     ↑ every traversal is a cache miss

ArrayDeque — a circular array, no per-element object:

  head=5                         tail=2
    ↓                              ↓
  [ d ][ e ][   ][   ][   ][ a ][ b ][ c ]
    0    1    2    3    4    5    6    7
              ← wraps around →

  Contiguous memory, prefetch-friendly, zero allocation per element
  (until the array doubles, which is amortized O(1)).
```

> [!TIP]
> **"Which is faster, `LinkedList` or `ArrayDeque`?" — `ArrayDeque`, essentially always.** `LinkedList` allocates a node object per element, scatters them across the heap (destroying cache locality), and adds GC pressure. `ArrayDeque` uses one contiguous array. The only reasons to choose `LinkedList` are: you need the `List` interface as well, or you need `null` elements, which `ArrayDeque` forbids. This mirrors the `ArrayList`-vs-`LinkedList` conclusion from Day 4 — in modern Java, the array-backed structure usually wins even where the linked one has the better big-O on paper.

#### Draining a Queue Safely

```java
Deque<Task> queue = new ArrayDeque<>();

// ❌ Race-prone even single-threaded if the body enqueues more work
for (Task t : queue) process(t);          // ConcurrentModificationException if we add

// ✅ Drain by polling — terminates cleanly, tolerates re-enqueueing
Task t;
while ((t = queue.poll()) != null) {
    process(t);                            // may safely queue.offer(...) more work
}

// ✅ Bounded drain — avoid an infinite loop if processing re-enqueues forever
int processed = 0;
while ((t = queue.poll()) != null && processed++ < MAX_BATCH) process(t);
```

> [!NOTE]
> **The `while ((x = queue.poll()) != null)` idiom is the standard drain loop** and it is worth recognising on sight. It works because `poll()` returns `null` on empty rather than throwing, and it naturally tolerates work being added during the drain — which a for-each loop does not. `BlockingQueue` adds `drainTo(collection)` for the bulk case, which you will meet on Day 7.

---

### 2.8 `PriorityQueue` — Tracing the Heap, and the Three Traps

#### The Array-Backed Binary Heap

A `PriorityQueue` is not a sorted list. It is a **complete binary tree flattened into an array**, maintaining only the *heap invariant*: every parent is ≤ both of its children (for a min-heap).

```
Logical tree:                    Backing array:

        [10]                     index:  0    1    2    3    4    5
       /     \                   value: [10] [15] [20] [30] [25] [40]
    [15]     [20]
    /   \      \                 For index i:
 [30]  [25]   [40]                 parent      = (i - 1) / 2
                                   left child  = 2i + 1
                                   right child = 2i + 2

No pointers, no node objects — pure index arithmetic on one array.
```

#### `offer()` — Sift Up

```
offer(5) into [10, 15, 20, 30, 25, 40]

1. Place at the end:        [10, 15, 20, 30, 25, 40, 5]    index 6
2. Compare with parent (index (6-1)/2 = 2, value 20):  5 < 20 → swap
                            [10, 15,  5, 30, 25, 40, 20]
3. Compare with parent (index (2-1)/2 = 0, value 10):  5 < 10 → swap
                            [ 5, 15, 10, 30, 25, 40, 20]
4. At the root — stop.                          O(log n): one swap per level.
```

#### `poll()` — Sift Down

```
poll() from [5, 15, 10, 30, 25, 40, 20]

1. Save the root (5) — this is the return value.
2. Move the LAST element to the root:   [20, 15, 10, 30, 25, 40]
3. Compare with the smaller child (10 at index 2): 20 > 10 → swap
                                        [10, 15, 20, 30, 25, 40]
4. Children of index 2 are indices 5 and 6; only 40 exists: 20 < 40 → stop.
                                                O(log n), returns 5.
```

#### The Three Traps

```java
PriorityQueue<Integer> pq = new PriorityQueue<>(List.of(30, 10, 20, 5));

// ❌ TRAP 1 — printing or iterating does NOT give sorted order
System.out.println(pq);                 // [5, 10, 20, 30]  ← looks sorted by luck
for (int x : pq) System.out.print(x);   // HEAP order, not sorted order

// ✅ Only poll() order is guaranteed sorted
while (!pq.isEmpty()) System.out.print(pq.poll() + " ");   // 5 10 20 30 ✅
```

> [!CAUTION]
> **`PriorityQueue`'s `toString()` and iterator show array (heap) order.** Only the *head* is guaranteed to be the minimum. Small queues often print in sorted order by coincidence, which makes this bug pass tests and fail in production. The guarantee is exclusively about `peek()`/`poll()`.

```java
// ❌ TRAP 2 — contains() and remove(Object) are O(n), not O(log n)
pq.contains(20);        // linear scan of the array
pq.remove(20);          // linear scan, then sift to restore the invariant
```

> [!NOTE]
> **Only `poll()`/`peek()` benefit from the heap structure.** Arbitrary search has no index to exploit, so it degrades to a scan. If you need both "take the smallest" *and* fast arbitrary removal, the standard answer is a `TreeSet` (O(log n) for both) or a heap paired with a `HashMap` of positions.

```java
// ❌ TRAP 3 — a null or inconsistent comparator
PriorityQueue<Patient> pq = new PriorityQueue<>();
pq.offer(patient);      // ❌ ClassCastException — Patient is not Comparable
                        //    …thrown on the very FIRST offer in current JDKs
```

> [!CAUTION]
> **The code compiles, and the `ClassCastException` appears only at runtime.** In current JDKs the first `offer` already casts the element to `Comparable`, so it fails immediately. On **Java 8** the first `offer` skipped sift-up and succeeded, and the exception came on the **second** — so if an interviewer says "second", they are thinking of Java 8. Either implement `Comparable` or pass a `Comparator` to the constructor.

#### Min-Heap, Max-Heap and Bounded "Top K"

```java
// Min-heap — the default
PriorityQueue<Integer> min = new PriorityQueue<>();

// Max-heap — reverse the comparator
PriorityQueue<Integer> max = new PriorityQueue<>(Comparator.reverseOrder());

// Custom priority — most critical patient first
PriorityQueue<Patient> triage = new PriorityQueue<>(
        Comparator.comparingInt(Patient::getSeverity).reversed()
                  .thenComparing(Patient::getArrivalTime));     // tie-break by arrival
```

| Task | Heap to use | Why |
|------|------------|-----|
| k **largest** elements | **Min**-heap of size k | The root is the weakest of your current best — evict it |
| k **smallest** elements | **Max**-heap of size k | The root is the strongest of your current best — evict it |
| Merge k sorted lists | Min-heap of list heads | Always pull the global minimum |
| Dijkstra / A* | Min-heap by distance | Always expand the nearest node |

> [!IMPORTANT]
> **"Use a min-heap to find the maximums" is the counter-intuitive rule worth memorising.** You keep exactly k elements; the root is the worst of them; each new candidate is compared against the root and replaces it if better. That gives O(n log k) time and O(k) space instead of O(n log n) and O(n) for a full sort — the difference between feasible and impossible on a large stream.

> [!TIP]
> **From Your Project**: The Supply Chain report that surfaces the 20 slowest-moving SKUs from a multi-million-row result is exactly this pattern. Pulling everything into memory and sorting was the original implementation; a bounded min-heap of size 20 made it a single streaming pass. That is a performance story with a concrete algorithmic reason behind it, which is far stronger than "I added an index".

---

### 2.9 Every `Queue` Implementation, Compared

`Queue` has more implementations than any other collection interface, and knowing which is which separates a rehearsed answer from a real one.

| Implementation | Bounded? | Blocking? | Thread-safe | Ordering | Typical use |
|----------------|----------|-----------|-------------|----------|-------------|
| `LinkedList` | No | No | ❌ | FIFO | Legacy — prefer `ArrayDeque` |
| `ArrayDeque` | No (grows) | No | ❌ | FIFO or LIFO | **The single-threaded default** |
| `PriorityQueue` | No | No | ❌ | By comparator | Top-k, scheduling, Dijkstra |
| `ConcurrentLinkedQueue` | No | No | ✅ lock-free | FIFO | High-throughput handoff, no blocking wanted |
| `ArrayBlockingQueue` | ✅ fixed | ✅ | ✅ | FIFO | Bounded producer-consumer — **backpressure** |
| `LinkedBlockingQueue` | Optional | ✅ | ✅ | FIFO | Thread-pool work queues |
| `PriorityBlockingQueue` | No | ✅ on take | ✅ | By comparator | Prioritised task queues |
| `SynchronousQueue` | Zero capacity | ✅ | ✅ | Direct handoff | `newCachedThreadPool`'s queue |
| `DelayQueue` | No | ✅ | ✅ | By delay expiry | Scheduled retries, TTL eviction |
| `LinkedTransferQueue` | No | ✅ | ✅ | FIFO | Producer can wait for a consumer |
| `ConcurrentLinkedDeque` | No | No | ✅ lock-free | Both ends | Work-stealing structures |

#### The Distinctions That Matter

```java
// Bounded + blocking = BACKPRESSURE. The producer is forced to slow down.
BlockingQueue<Task> bounded = new ArrayBlockingQueue<>(1000);
bounded.put(task);       // ⭐ BLOCKS when full — the queue cannot grow without limit

// Unbounded = the producer never waits… until the heap runs out.
Queue<Task> unbounded = new ConcurrentLinkedQueue<>();
unbounded.offer(task);   // always succeeds — a slow consumer means OutOfMemoryError
```

> [!IMPORTANT]
> **An unbounded queue does not remove the limit; it moves it to your heap.** If producers outpace consumers, a `LinkedBlockingQueue` with no capacity argument grows until the JVM dies. Bounding the queue converts "silent memory exhaustion" into "visible backpressure", which is always the better failure mode. This is exactly why `Executors.newFixedThreadPool` is dangerous under load — it uses an unbounded `LinkedBlockingQueue`, so the queue absorbs unlimited work. Day 7 covers building a `ThreadPoolExecutor` by hand to avoid it.

```java
// SynchronousQueue holds NOTHING — every put waits for a matching take
SynchronousQueue<Task> handoff = new SynchronousQueue<>();
handoff.put(task);       // blocks until another thread calls take()
handoff.size();          // always 0 — there is no capacity at all
```

> [!NOTE]
> **`SynchronousQueue` is a rendezvous point, not a container.** It is the queue behind `Executors.newCachedThreadPool()`: because the queue can never hold a task, every submission either hands off to an idle thread immediately or forces a new thread to be created. That single fact explains why a cached pool grows without bound under load — a good, concrete answer for Day 7.

```java
// DelayQueue — elements become available only when their delay expires
class RetryTask implements Delayed {
    private final long executeAt;
    public long getDelay(TimeUnit unit) {
        return unit.convert(executeAt - System.currentTimeMillis(), TimeUnit.MILLISECONDS);
    }
    public int compareTo(Delayed o) { return Long.compare(getDelay(MILLISECONDS),
                                                          o.getDelay(MILLISECONDS)); }
}
DelayQueue<RetryTask> retries = new DelayQueue<>();
retries.put(new RetryTask(System.currentTimeMillis() + 5000));
retries.take();          // blocks for ~5 seconds, then returns the task
```

> [!TIP]
> **From Your Project**: The DocuSign retry logic is a `DelayQueue` in spirit — a failed webhook is re-queued with an exponential backoff delay and only becomes takeable once that delay expires. In the Spring version this is a `ScheduledExecutorService` or a message broker's delayed-delivery feature, but being able to name `DelayQueue` as the plain-Java equivalent shows you understand the mechanism rather than just the annotation.

#### The Selection Rule

```
Single-threaded?                        → ArrayDeque
Need priority ordering?                 → PriorityQueue  (PriorityBlockingQueue if shared)
Multi-threaded, never want to block?    → ConcurrentLinkedQueue
Multi-threaded producer-consumer?       → ArrayBlockingQueue   ⭐ bounded = backpressure
Elements should appear after a delay?   → DelayQueue
Direct thread-to-thread handoff?        → SynchronousQueue
```

---

### 2.10 Converting Between Collections, Arrays and Maps

Every real codebase does these conversions constantly, and interviewers use them as quick practical checks.

#### Array ↔ List

```java
String[] arr = {"a", "b", "c"};

// Array → List
List<String> fixed    = Arrays.asList(arr);              // ⚠️ fixed-size VIEW, writes through
List<String> mutable  = new ArrayList<>(Arrays.asList(arr));   // ✅ independent, mutable
List<String> immutable = List.of(arr);                   // ✅ Java 9, truly immutable
List<String> viaStream = Arrays.stream(arr).collect(Collectors.toList());   // Java 8

// List → Array
String[] back = mutable.toArray(new String[0]);          // ⭐ the idiom (Day 4 §2.9)
String[] alt  = mutable.toArray(String[]::new);          // Java 11
Object[] raw  = mutable.toArray();                       // ⚠️ Object[], not String[]
```

```java
// ❗ Primitives need boxing — generics cannot hold int
int[] nums = {1, 2, 3};
List<Integer> boxed = Arrays.stream(nums).boxed().collect(Collectors.toList());  // ✅
int[] unboxed = boxed.stream().mapToInt(Integer::intValue).toArray();            // ✅ back
```

#### List ↔ Set

```java
List<String> withDupes = List.of("a", "b", "a", "c");

Set<String> unordered = new HashSet<>(withDupes);        // dedupes, order lost
Set<String> ordered   = new LinkedHashSet<>(withDupes);  // ⭐ dedupes, order kept
Set<String> sorted    = new TreeSet<>(withDupes);        // dedupes, sorted
Set<String> immutable = Set.copyOf(withDupes);           // ✅ Java 10, dedupes, immutable (no nulls)

List<String> backToList = new ArrayList<>(ordered);
```

> [!CAUTION]
> **`Set.of("a", "a")` throws `IllegalArgumentException`, but `Set.copyOf(listWithDuplicates)` does not.** `Set.of` treats a repeated literal as a programming mistake and rejects it. `Set.copyOf` takes an existing collection and silently dedupes it, like `new HashSet<>(list)`. Both reject `null` with a `NullPointerException`, and neither keeps the order.

#### List/Set ↔ Map

```java
List<Patient> patients = service.findAll();

// List → Map, keyed by a field
Map<String, Patient> byId = patients.stream()
        .collect(Collectors.toMap(Patient::getId, Function.identity()));

// ⚠️ Throws IllegalStateException: Duplicate key — if two patients share an ID
Map<String, Patient> safe = patients.stream()
        .collect(Collectors.toMap(Patient::getId,
                                  Function.identity(),
                                  (existing, replacement) -> existing));   // ⭐ merge function

// Grouping instead of overwriting
Map<String, List<Patient>> byWard = patients.stream()
        .collect(Collectors.groupingBy(Patient::getWard));

// Map → List / Set
List<Patient> values = new ArrayList<>(byId.values());
Set<String>   keys   = new HashSet<>(byId.keySet());
List<String>  pairs  = byId.entrySet().stream()
        .map(e -> e.getKey() + "=" + e.getValue().getName())
        .collect(Collectors.toList());
```

> [!CAUTION]
> **`Collectors.toMap` throws on duplicate keys**, while `Map.put` silently overwrites. The two-argument form has no merge strategy, so it calls `Map.merge`, which throws `IllegalStateException`. Always supply the three-argument form unless you are certain the keys are unique — and even then, the merge function documents your intent. A second trap: `toMap` also throws `NullPointerException` if the *value* mapper returns `null`, because the underlying `merge` rejects null values.

#### The Conversion Matrix

| From → To | Idiom |
|-----------|-------|
| `T[]` → `List<T>` | `new ArrayList<>(Arrays.asList(arr))` |
| `List<T>` → `T[]` | `list.toArray(new T[0])` |
| `int[]` → `List<Integer>` | `Arrays.stream(a).boxed().collect(toList())` |
| `List<T>` → `Set<T>` | `new LinkedHashSet<>(list)` (keeps order) |
| `Set<T>` → `List<T>` | `new ArrayList<>(set)` |
| `List<T>` → `Map<K,T>` | `stream().collect(toMap(keyFn, identity(), (a,b) -> a))` |
| `Map<K,V>` → `List<V>` | `new ArrayList<>(map.values())` |
| `Map<K,V>` → `Map<V,K>` (invert) | `stream().collect(toMap(Entry::getValue, Entry::getKey))` |
| Any → immutable | `List.copyOf` / `Set.copyOf` / `Map.copyOf` |

> [!TIP]
> **The `new ArrayList<>(otherCollection)` constructor is the workhorse.** Every collection implementation has a copy constructor taking a `Collection<? extends E>` — a PECS signature you can now read at a glance. It copies, so the result is independent of the source, which is exactly what you want when converting.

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
patientBox.put(new Patient("Amit"));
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

### 3.9 Type Inference — How the Compiler Fills in the Blanks

Generics would be unbearable without inference. Knowing where it works, and where it gives up, explains most "why won't this compile?" moments.

#### The Three Places Inference Happens

```java
// 1️⃣ The diamond — infers from the TARGET TYPE on the left
Map<String, List<Patient>> byWard = new HashMap<>();      // infers <String, List<Patient>>

// 2️⃣ Generic method calls — infers from the ARGUMENTS
public static <T> List<T> listOf(T a, T b) { … }
List<String> s = listOf("a", "b");                         // T inferred as String
var mixed     = listOf("a", 1);                            // T inferred as Object & Serializable & Comparable…

// 3️⃣ Lambda parameters — infers from the FUNCTIONAL INTERFACE
list.removeIf(p -> p.isDischarged());                      // p inferred as Patient
```

#### Target Typing — Inference Flows From the Left

```java
// The same method call infers differently depending on the assignment target
public static <T> List<T> empty() { return new ArrayList<>(); }

List<String>  a = empty();       // T = String
List<Integer> b = empty();       // T = Integer
Object        c = empty();       // T = Object  ← no better information available

// ❗ In an argument position, the target is the PARAMETER type
process(empty());                // if process(List<Patient>), then T = Patient
```

> [!IMPORTANT]
> **Inference flows from the target type, which is why `Collections.emptyList()` just works** in `List<Patient> x = Collections.emptyList();` but fails in `someMethod(Collections.emptyList())` when the parameter is ambiguous. The explicit form for those cases is `Collections.<Patient>emptyList()` — the rarely-seen syntax for pinning a type argument on a method call. Being able to write that on demand is a small but real differentiator.

```java
// Explicit type witness — when inference cannot decide
List<String> l = Collections.<String>emptyList();
Util.<Patient>process(input);              // pin T explicitly
this.<String>genericMethod(arg);           // needed inside an instance context
```

#### Where Inference Gives Up

```java
// ❌ The diamond cannot infer from a method's return type in a chained call (pre-Java 8)
foo(new ArrayList<>());          // ambiguous if foo is overloaded for List<String>/List<Integer>

// ❌ Anonymous classes could not use the diamond until Java 9
Comparator<String> c = new Comparator<>() { … };   // ✅ Java 9+, ❌ Java 8

// ❌ var + diamond has nothing to infer FROM
var list = new ArrayList<>();    // ⚠️ infers ArrayList<Object> — almost never what you want
var list = new ArrayList<String>();   // ✅ be explicit on one side or the other
```

> [!CAUTION]
> **`var list = new ArrayList<>();` compiles and gives you `ArrayList<Object>`.** `var` takes its type from the right-hand side, and the diamond takes its type from the left — together they have no information at all, so the compiler falls back to `Object`. You then discover the problem several lines later when `list.get(0)` will not assign to a `String`. Always give the type on exactly one side.

#### Inference with Bounded Types

```java
public static <T extends Comparable<T>> T max(List<T> list) {
    T best = list.get(0);
    for (T item : list) if (item.compareTo(best) > 0) best = item;
    return best;
}

max(List.of(3, 1, 2));                  // T = Integer   ✅ Integer implements Comparable<Integer>
max(List.of("b", "a"));                 // T = String    ✅
max(List.of(new Patient("P-1")));       // ❌ compile error unless Patient implements Comparable<Patient>
```

> [!NOTE]
> **The bound is checked after inference, not during it.** The compiler first works out what `T` must be from the arguments, then verifies the bound. That is why the error message says "inference variable T has incompatible bounds" rather than "cannot find method" — a distinction that helps enormously when reading generic compile errors.

---

### 3.10 Bridge Methods — The Synthetic Methods Erasure Creates

This is a genuinely advanced topic and a strong differentiator, because it explains something that otherwise looks impossible.

#### The Problem Erasure Creates

```java
public class Box<T> {
    private T value;
    public void set(T value) { this.value = value; }     // erases to set(Object)
    public T get() { return value; }                     // erases to get() returning Object
}

public class StringBox extends Box<String> {
    @Override
    public void set(String value) { … }                  // this is set(String)
}
```

After erasure, `Box.set` has the signature `set(Object)` and `StringBox.set` has `set(String)`. **Those are different signatures** — by the ordinary rules of Java, `StringBox.set(String)` *overloads* rather than *overrides*. So polymorphism should break:

```java
Box<String> box = new StringBox();
box.set("hello");        // the compiler emits a call to Box.set(Object)
                         // ...so how does StringBox.set(String) ever run?
```

#### The Compiler's Answer

The compiler generates a **bridge method** in `StringBox`:

```java
// Synthetic, generated — you never write this, but it is in the .class file
public class StringBox extends Box<String> {
    public void set(String value) { … }              // your method

    public /* bridge, synthetic */ void set(Object value) {   // ⭐ generated
        set((String) value);                          // casts and delegates
    }
}
```

```
Call site:  box.set("hello")   where box is declared Box<String>
                │
                ▼
     invokevirtual Box.set(Object)
                │
                ▼  dynamic dispatch finds StringBox's override of set(Object)
     StringBox.set(Object)   ← the BRIDGE method
                │
                ▼  casts Object → String, then calls
     StringBox.set(String)   ← your actual code
```

> [!IMPORTANT]
> **Bridge methods are how erasure and polymorphism coexist.** Without them, overriding a generic method with a concrete type would silently become an overload and dynamic dispatch would call the wrong body. If asked "how do generics work if types are erased at runtime?", the complete answer is: *the compiler erases the signatures and then inserts synthetic bridge methods plus casts to preserve the polymorphic behaviour the source code implies.*

#### Where You Can Observe Them

```java
for (Method m : StringBox.class.getDeclaredMethods()) {
    System.out.println(m + "  bridge=" + m.isBridge() + " synthetic=" + m.isSynthetic());
}
// public void StringBox.set(java.lang.String)   bridge=false synthetic=false
// public void StringBox.set(java.lang.Object)   bridge=true  synthetic=true
```

> [!CAUTION]
> **Bridge methods bite when you use reflection.** `getDeclaredMethods()` returns *both* the real method and the bridge, so naive reflection code (a framework scanning for annotated methods, a mapper, a test-fixture builder) can process the same logical method twice or pick the erased `Object` version and lose annotations — bridges do not inherit them. Spring's `BridgeMethodResolver` exists solely to map a bridge back to its real method. Filtering with `!m.isBridge()` is the fix, and knowing *why* that filter exists is a strong senior-level answer.

#### The Same Mechanism Powers Covariant Returns

```java
class Parent { Object get() { return null; } }
class Child extends Parent {
    @Override String get() { return "x"; }      // covariant return — legal since Java 5
}
// The compiler generates:  Object get() { return (Object) this.get(); }  ← a bridge again
```

> [!NOTE]
> **Covariant return types (Day 1 §10) and generic overriding use the exact same bridge mechanism.** The JVM itself has never supported either — it requires an exact signature match for overriding. Both features are compiler illusions maintained by synthetic bridges. Connecting these two topics is the kind of link that makes an answer memorable.

---

### 3.11 Generic Arrays, Varargs & Heap Pollution

"Why can't I create `new T[10]`?" is asked in most generics interviews, and the full answer connects erasure to array covariance.

#### Arrays Are Covariant; Generics Are Not

```java
// Arrays are COVARIANT — this compiles
Object[] objects = new String[3];       // ✅ String[] IS-A Object[]
objects[0] = 42;                        // ❌ ArrayStoreException at RUNTIME

// Generics are INVARIANT — this does not compile
List<Object> list = new ArrayList<String>();   // ❌ compile error
```

| | Arrays | Generics |
|---|---|---|
| **Variance** | Covariant (`String[]` is an `Object[]`) | Invariant (`List<String>` is **not** a `List<Object>`) |
| **Type info at runtime** | **Reified** — the array knows its element type | **Erased** — the list does not |
| **Error timing** | Runtime (`ArrayStoreException`) | **Compile time** ✅ |

> [!IMPORTANT]
> **This mismatch is the whole reason generic array creation is banned.** Arrays check their element type at runtime; generics have no runtime type to check. Allowing `new T[]` would create an array that cannot police its own stores, so an unsafe write would slip through and surface as a `ClassCastException` somewhere unrelated. Java chose to forbid the creation rather than allow the hole.

```java
// ❌ Why new T[] is illegal — the unsound scenario it prevents
public static <T> T[] broken(int size) {
    return new T[size];                 // ❌ compile error: generic array creation
    // If allowed, T erases to Object, so this really creates an Object[].
    // Assigning it to a String[] variable would then throw ClassCastException
    // at a completely unrelated line — the very bug arrays are meant to prevent.
}

// ✅ Workaround 1 — create Object[] and cast, with a documented @SuppressWarnings
@SuppressWarnings("unchecked")
public static <T> T[] make(int size) {
    return (T[]) new Object[size];      // safe ONLY if the array never escapes as T[]
}

// ✅ Workaround 2 — the correct approach: pass the runtime type
public static <T> T[] make(Class<T> type, int size) {
    return (T[]) Array.newInstance(type, size);   // reflection supplies the real type
}

// ✅ Workaround 3 — the usual answer: just use a List
List<T> list = new ArrayList<>();
```

> [!TIP]
> **`toArray(new String[0])` from Day 4 is workaround 2 in disguise** — you pass an array whose *runtime* type the method uses to allocate the result. That is why the typed overload exists at all, and why the no-arg version can only return `Object[]`. Connecting these makes both facts stick.

#### Heap Pollution

**Heap pollution** occurs when a variable of a parameterized type refers to an object that is not of that type. Erasure allows it; the compiler warns about it.

```java
@SuppressWarnings("unchecked")
static void pollute() {
    List<String> strings = new ArrayList<>();
    List rawList = strings;              // raw type — checking disabled
    rawList.add(42);                     // ❗ an Integer is now inside a List<String>

    String s = strings.get(0);           // ❌ ClassCastException — thrown HERE,
}                                        //    far from where the bug was introduced
```

> [!CAUTION]
> **The damage surfaces at the read, not the write.** The compiler inserts the cast at `get()`, so the `ClassCastException` points at innocent code. This is why "unchecked" warnings must be taken seriously — every one of them is a place where heap pollution could occur.

#### Generic Varargs and `@SafeVarargs`

```java
// ⚠️ Warning: Possible heap pollution from parameterized vararg type T
public static <T> List<T> listOf(T... items) {      // T... is really T[] — a generic array!
    return Arrays.asList(items);
}
```

The compiler must create an array to hold the varargs, and a generic array is exactly what it cannot safely create — hence the warning on every generic varargs method.

```java
// ❗ The unsafe pattern the warning protects against
@SafeVarargs                                   // ← a LIE in this case
static <T> T[] leak(T... args) { return args; }  // exposes the array to the caller

static void boom() {
    String[] strings = leak("a", "b");         // ❌ ClassCastException at runtime
}                                              //    the array is really an Object[]
```

```java
// ✅ @SafeVarargs applied honestly — we only READ from the array
@SafeVarargs
public static <T> List<T> listOf(T... items) {
    return new ArrayList<>(Arrays.asList(items));   // never stores into or returns items
}
```

| Rule | Detail |
|------|--------|
| When is `@SafeVarargs` honest? | The method only **reads** the varargs array and never lets it escape |
| What makes it unsafe? | Storing into the array, or returning/publishing it |
| Where can it be applied? | `static` methods, `final` instance methods, constructors, and `private` methods (Java 9+) |
| Why not on non-final methods? | An override could violate the guarantee the annotation promises |

> [!IMPORTANT]
> **`@SafeVarargs` suppresses the warning; it does not make anything safe.** You are asserting to the compiler that you have checked. `List.of`, `Arrays.asList` and `EnumSet.of` all carry it legitimately. If an interviewer asks about it, the answer is: *"It documents that a generic varargs method does not leak or pollute its implicitly-created array — the compiler cannot verify that, so the author takes responsibility."*

---

### 3.12 Recursive Generic Bounds — `<T extends Comparable<T>>`

This signature appears throughout the JDK and confuses nearly everyone the first time.

```java
public static <T extends Comparable<T>> T max(List<T> list) { … }
//              └──────────┬─────────┘
//              "T must be comparable TO ITSELF"
```

#### Why the Self-Reference Is Necessary

```java
// ❌ Too loose — T could be comparable to something unrelated
public static <T extends Comparable> T max(List<T> list) { … }    // raw — unchecked warnings

// ❌ Still too loose
public static <T extends Comparable<Object>> T max(List<T> list) { … }
// String implements Comparable<String>, NOT Comparable<Object> — so String wouldn't qualify

// ✅ Exactly right
public static <T extends Comparable<T>> T max(List<T> list) {
    T best = list.get(0);
    for (T item : list) if (item.compareTo(best) > 0) best = item;   // compareTo(T) — type-safe
    return best;
}
```

#### The Production-Grade Version

```java
// What Collections.max actually declares:
public static <T extends Object & Comparable<? super T>> T max(Collection<? extends T> coll)
```

| Piece | Why |
|-------|-----|
| `Comparable<? super T>` | Lets `T` inherit `compareTo` from a **superclass** — e.g. `InPatient` comparable via `Patient` |
| `Collection<? extends T>` | PECS: the collection is a **producer**, so `extends` |
| `& Object` | Historical — forces erasure to `Object` for binary compatibility with pre-generics code |

> [!IMPORTANT]
> **`Comparable<? super T>` rather than `Comparable<T>` is the practical upgrade.** If `Patient implements Comparable<Patient>` and `InPatient extends Patient` adds no comparison of its own, then `InPatient` is **not** `Comparable<InPatient>` — it is `Comparable<Patient>`. With the strict bound, `max(List<InPatient>)` fails to compile. With `? super T`, it works. This is PECS applied to a type bound rather than a parameter, and it is a genuinely senior-level observation.

#### Self-Referential Generics for Fluent Builders

The same pattern solves a real design problem: making a fluent API inheritable.

```java
// ❌ Without self-referential generics, the chain breaks on inheritance
class Builder {
    Builder name(String n) { … ; return this; }     // returns Builder
}
class PatientBuilder extends Builder {
    PatientBuilder ward(String w) { … ; return this; }
}
new PatientBuilder().name("A").ward("ICU");   // ❌ name() returned Builder — no ward()!

// ✅ The "curiously recurring generic pattern"
abstract class Builder<SELF extends Builder<SELF>> {
    @SuppressWarnings("unchecked")
    protected SELF self() { return (SELF) this; }

    SELF name(String n) { … ; return self(); }       // returns the SUBCLASS type
}
class PatientBuilder extends Builder<PatientBuilder> {
    PatientBuilder ward(String w) { … ; return self(); }
}
new PatientBuilder().name("A").ward("ICU");   // ✅ chains in any order
```

> [!NOTE]
> **This is called the Curiously Recurring Template Pattern (CRTP)**, borrowed from C++. You have used it without noticing: Spring Security's `HttpSecurity`, JPA's `CriteriaBuilder` chains, AssertJ's `AbstractAssert<SELF, ACTUAL>` and Lombok's `@SuperBuilder` all rely on it. Naming the pattern and giving one JDK/framework example is a compact way to demonstrate depth on Day 21's design-patterns material too.

> [!TIP]
> **From Your Project**: Your Healthcare DTO builders are single-level, so they never needed this. It becomes necessary the moment you have a `BaseDto.Builder` with shared fields (`createdBy`, `timestamp`) and subclass builders that add their own — without the self type, calling a base method mid-chain drops you back to the base builder and the subclass methods disappear. That is a concrete, honest answer to "have you used advanced generics?"

---

### 3.13 Reading Real Generic Signatures

The practical test of generics knowledge is not writing them — it is reading a JDK or Spring signature and knowing immediately what it accepts. Work through these and the rest become easy.

#### `Collections.copy`

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src)
//                               └── CONSUMER ──┘       └── PRODUCER ──┘
```
`dest` receives elements → `super`. `src` supplies elements → `extends`. PECS in a single signature, and the classic example to quote.

#### `Collectors.toMap`

```java
public static <T, K, U> Collector<T, ?, Map<K, U>> toMap(
        Function<? super T, ? extends K> keyMapper,
        Function<? super T, ? extends U> valueMapper)
```

| Piece | Reading |
|-------|---------|
| `T` | the stream element type |
| `K`, `U` | the resulting key and value types |
| `Function<? super T, ...>` | the function **consumes** `T`, so a `Function<Object, K>` is also acceptable |
| `... ? extends K>` | the function **produces** `K`, so returning a subtype of `K` is fine |
| `Collector<T, ?, Map<K,U>>` | the `?` is the mutable accumulator type — deliberately hidden, because callers must not depend on it |

> [!IMPORTANT]
> **`? super T` on a `Function` parameter and `? extends R` on its return is the universal shape for callbacks.** Once you see that `Function<? super T, ? extends R>` simply means "anything that can accept a T and gives back something assignable to R", every functional signature in the JDK becomes readable. `Comparator<? super T>`, `Predicate<? super T>` and `Consumer<? super T>` follow the identical rule.

#### `Optional.flatMap`

```java
public <U> Optional<U> flatMap(Function<? super T, ? extends Optional<? extends U>> mapper)
```
Three wildcards deep, but each is mechanical: consume a `T` (or supertype), produce an `Optional` (or subtype) of a `U` (or subtype).

#### Spring Data's Repository

```java
public interface JpaRepository<T, ID> extends PagingAndSortingRepository<T, ID> { … }
public interface PatientRepository extends JpaRepository<Patient, Long> { … }
//                                                       └ entity  └ primary-key type
```
This is why `findById` returns `Optional<Patient>` and takes a `Long` without you writing a single generic — the interface hierarchy resolves `T` and `ID` once, at the declaration.

#### `ResponseEntity<T>`

```java
public ResponseEntity<PatientDto> getPatient(@PathVariable String id) {
    return ResponseEntity.ok(service.findById(id));       // T = PatientDto
}
public ResponseEntity<List<PatientDto>> getAll() {
    return ResponseEntity.ok(service.findAll());          // T = List<PatientDto>
}
public ResponseEntity<Void> delete(@PathVariable String id) {
    service.delete(id);
    return ResponseEntity.noContent().build();            // T = Void for an empty body
}
```

> [!TIP]
> **`ResponseEntity<Void>` is the idiomatic return for a `204 No Content`.** `Void` (capital V) is the uninstantiable placeholder class used exactly for "this generic slot is deliberately empty" — distinct from the `void` keyword. Knowing why it exists is a neat detail for the REST discussion on Day 16.

#### A Signature-Reading Checklist

```
1. What are the type parameters?        <T, K, U>       — declared before the return type
2. Which parameters PRODUCE values?     → ? extends
3. Which parameters CONSUME values?     → ? super
4. Is any ? unbounded?                  → the caller must not depend on that type
5. What does the return type bind to?   → usually determines inference at the call site
```

---

### 3.14 Generics Scenario Workshop

> *"Write a method that copies every element from one list into another."*

```java
// ❌ Too rigid — only works when the types are identical
public static <T> void copy(List<T> dest, List<T> src) { … }

// ✅ Flexible — copy List<Integer> into List<Number>
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    for (T item : src) dest.add(item);
}
copy(new ArrayList<Number>(), List.of(1, 2, 3));    // ✅ now legal
```

> *"Write a method that sums any collection of numbers."*

```java
// ❌ List<Integer> is NOT a List<Number> — generics are invariant
public static double sum(List<Number> nums) { … }
sum(List.of(1, 2, 3));                        // ❌ compile error

// ✅ Producer → extends
public static double sum(List<? extends Number> nums) {
    double total = 0;
    for (Number n : nums) total += n.doubleValue();
    return total;
}
sum(List.of(1, 2, 3));          // ✅ List<Integer>
sum(List.of(1.5, 2.5));         // ✅ List<Double>
```

> [!CAUTION]
> **You cannot `add` to a `List<? extends Number>`** (except `null`). The compiler knows the list holds *some* subtype of `Number` but not which one, so no value is provably safe to insert. This "read-only-ness" is the practical meaning of `extends`, and it is the most common generics follow-up question.

> *"Write a generic method with two type parameters that returns the one that compares larger."*

```java
public static <T extends Comparable<? super T>> T larger(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}
```

> *"Design a type-safe heterogeneous container."*

```java
// A map where each key's TYPE determines its value's type — Effective Java Item 33
public class TypeSafeContext {
    private final Map<Class<?>, Object> store = new HashMap<>();

    public <T> void put(Class<T> type, T instance) {
        store.put(Objects.requireNonNull(type), type.cast(instance));   // ⭐ runtime check
    }

    public <T> T get(Class<T> type) {
        return type.cast(store.get(type));      // cast() is the type-safe alternative to (T)
    }
}

TypeSafeContext ctx = new TypeSafeContext();
ctx.put(String.class, "hello");
ctx.put(Patient.class, patient);
String s  = ctx.get(String.class);      // ✅ no cast needed at the call site
Patient p = ctx.get(Patient.class);     // ✅ and no ClassCastException possible
```

> [!IMPORTANT]
> **`Class<T>` is a *type token* — it carries the runtime type that erasure removed.** This is the standard workaround for every "I need the type at runtime" problem: pass the `Class` object explicitly. It powers `Array.newInstance`, Jackson's `readValue(json, Patient.class)`, Spring's `getBean(PatientService.class)`, and JDBC's `getObject(1, Long.class)`. Recognising the pattern across all of those is a strong answer to "how do you work around type erasure?"

> [!TIP]
> **From Your Project**: Your `RestTemplate` calls use exactly this. `restTemplate.getForObject(url, PatientDto.class)` passes a type token so Jackson knows what to deserialize into. For a generic type the token is not enough — `List<PatientDto>.class` does not exist — so you need `ParameterizedTypeReference<List<PatientDto>>`, an anonymous subclass that captures the full generic type in its **class signature**, which erasure does preserve. That contrast — erased at the instance level, retained in the class signature — is the sharpest illustration of what type erasure actually does and does not remove.

---

### 3.15 Wildcard Capture & the Helper-Method Idiom

You will eventually hit an error message containing `capture of ?`. It looks cryptic; the cause and the fix are both mechanical.

#### The Problem

```java
// ❌ Will not compile
public static void swapFirstTwo(List<?> list) {
    Object tmp = list.get(0);
    list.set(0, list.get(1));       // ❌ error: no suitable method found for set(int, Object)
    list.set(1, tmp);               //    required: int, CAP#1   found: int, Object
}
```

The compiler knows the list holds *some specific* type — it just does not know which. It names that unknown type `CAP#1` (a **capture**). `list.get(0)` produces a `CAP#1`, but by the time you store it in an `Object` variable, that identity is lost, so `set` refuses it.

#### The Fix — A Private Generic Helper

```java
// ✅ The wildcard is "captured" into a real type parameter T
public static void swapFirstTwo(List<?> list) {
    swapHelper(list);                        // the compiler binds ? to a concrete T here
}

private static <T> void swapHelper(List<T> list) {
    T tmp = list.get(0);                     // now the type has a NAME
    list.set(0, list.get(1));                // ✅ compiles — both sides are T
    list.set(1, tmp);
}
```

> [!IMPORTANT]
> **This is the "wildcard capture helper" idiom, and it is in the JDK itself** — `Collections.swap`, `Collections.reverse` and `Collections.shuffle` all delegate to private generic helpers for exactly this reason. The public method keeps the flexible wildcard signature; the private one gives the type a name so the body can manipulate it. If you are shown a `capture of ?` error in an interview, this is the answer.

#### When You Need a Wildcard vs a Type Parameter

```java
// Use a WILDCARD when the type appears exactly once and the body doesn't need its name
public static void printAll(List<?> list) {
    for (Object o : list) System.out.println(o);      // never needs to know the type
}

// Use a TYPE PARAMETER when the type appears more than once, or the body manipulates it
public static <T> void copy(List<T> dest, List<T> src) { … }
public static <T> T firstOf(List<T> list) { return list.get(0); }   // return type needs T
```

| Situation | Choose |
|-----------|--------|
| The type is mentioned once, read-only | `List<?>` |
| Two parameters must have the *same* type | `<T>` |
| The return type depends on the parameter type | `<T>` |
| You need to insert into the collection | `<T>` or `? super T` |
| Maximum caller flexibility on an input | `? extends T` / `? super T` |

#### `List<?>` vs `List<Object>` vs Raw `List`

```java
List<?>       anything  = new ArrayList<String>();   // ✅ any parameterization
List<Object>  objects   = new ArrayList<String>();   // ❌ compile error — invariant!
List          raw       = new ArrayList<String>();   // ⚠️ legal, but unchecked

anything.add("x");       // ❌ cannot add anything but null — the type is unknown
objects.add("x");        // ✅ but only a List<Object> can be assigned to it
raw.add("x");            // ⚠️ compiles with an unchecked warning; type safety is gone
```

| | `List<?>` | `List<Object>` | raw `List` |
|---|---|---|---|
| Accepts a `List<String>`? | ✅ | ❌ | ✅ |
| Can you `add("x")`? | ❌ (only `null`) | ✅ | ⚠️ unchecked |
| Type-safe? | ✅ | ✅ | ❌ |
| Use it? | For read-only parameters | When you genuinely hold `Object`s | **Never** in new code |

> [!IMPORTANT]
> **`List<?>` is the type-safe replacement for the raw type.** Both accept any parameterization, but `List<?>` forbids the unsafe write that makes raw types dangerous. If you find yourself reaching for a raw `List` to accept "any list", the correct declaration is `List<?>`. That substitution is the single most useful practical takeaway from wildcards.

#### Nested Wildcards

```java
List<List<?>>           a;    // a list of lists, each holding some unknown type
List<? extends List<?>> b;    // a list of "something that is a list of unknown"
Map<String, List<? extends Patient>> c;   // values are lists of some Patient subtype

// ❗ The common mistake — wildcards do NOT nest implicitly
List<List<String>> nested = new ArrayList<>();
List<List<?>> wild = nested;              // ❌ compile error — invariance applies at EVERY level
List<? extends List<?>> ok = nested;      // ✅ this is the correct widening
```

> [!CAUTION]
> **Invariance applies at every level of nesting.** `List<List<String>>` is not a `List<List<?>>`, for the same reason `List<String>` is not a `List<Object>`: if it were, you could add a `List<Integer>` to it. Each level needs its own `? extends` to widen. This is the most common source of confusion once wildcards go two levels deep.

---

### 3.16 Generic Type Bounds With Multiple Constraints

A type parameter can carry more than one bound, separated by `&`.

```java
// T must be BOTH Comparable AND Serializable
public static <T extends Comparable<T> & Serializable> T maxSerializable(List<T> list) { … }

// A bound may name one class and any number of interfaces
public static <T extends Patient & Auditable & Serializable> void process(T item) {
    item.getId();          // from Patient
    item.getAuditTrail();  // from Auditable
}
```

| Rule | Detail |
|------|--------|
| Order matters | The **class** bound, if any, must come **first** |
| How many classes? | At most one — Java has single inheritance |
| How many interfaces? | Unlimited |
| Erasure target | The **leftmost** bound — `T` erases to `Patient` above, `Comparable` in the first example |

> [!IMPORTANT]
> **The leftmost bound determines erasure, which affects binary compatibility.** `<T extends Serializable & Comparable<T>>` erases `T` to `Serializable`; reordering to `<T extends Comparable<T> & Serializable>` erases it to `Comparable`. The two are source-compatible but produce different bytecode signatures, so reordering bounds in a published library is a **binary-incompatible change**. This is why `Collections.max` is declared `<T extends Object & Comparable<? super T>>` — the redundant-looking `Object` pins erasure to `Object` for compatibility with pre-generics callers.

---

### 3.17 What Type Erasure Removes — and What It Keeps

The nuance most candidates miss: erasure does **not** delete every trace of generics. It removes the type from *instances*, while keeping it in *declarations*.

```java
// ❌ ERASED — not available at runtime
List<String> list = new ArrayList<>();
list.getClass();                          // class java.util.ArrayList — no <String>
list instanceof List<String>;             // ❌ compile error — illegal generic type for instanceof

// ✅ RETAINED — recoverable via reflection
class PatientRepo implements Repository<Patient, Long> { }   // in the class signature
class Holder { List<String> names; }                          // in the field signature
void method(Map<String, Patient> m) { }                       // in the method signature
```

```java
// Reading a retained generic type from a field declaration
Field f = Holder.class.getDeclaredField("names");
ParameterizedType t = (ParameterizedType) f.getGenericType();
System.out.println(t.getActualTypeArguments()[0]);   // class java.lang.String ✅
```

| Location | Erased at runtime? | How frameworks exploit it |
|----------|-------------------|--------------------------|
| Instance of `ArrayList<String>` | ✅ Erased | — |
| Field declaration | ❌ **Kept** | Jackson deserializes `List<Patient>` fields correctly |
| Method parameter/return declaration | ❌ **Kept** | Spring resolves `List<Handler>` injection points |
| `class X implements Y<Patient>` | ❌ **Kept** | Spring Data derives the entity type from `JpaRepository<Patient, Long>` |
| Local variable | ✅ Erased | — |

> [!IMPORTANT]
> **"Generics are erased" is only half true, and the other half is what makes Spring and Jackson work.** Generic types survive in class, field and method *signatures* (the `Signature` attribute in the class file), which is why `ParameterizedTypeReference` and Jackson's `TypeReference` are built as anonymous subclasses — creating a subclass puts the full generic type into a class signature, where erasure cannot reach it. Being able to explain that mechanism is one of the strongest generics answers available.

```java
// The anonymous-subclass trick, made explicit
ParameterizedTypeReference<List<PatientDto>> ref =
        new ParameterizedTypeReference<List<PatientDto>>() {};   // ⭐ note the braces
//                                                          └── creates a SUBCLASS,
//      whose class signature records "extends ParameterizedTypeReference<List<PatientDto>>"

ResponseEntity<List<PatientDto>> resp = restTemplate.exchange(
        url, HttpMethod.GET, null, ref);        // Spring can now build the right type
```

> [!CAUTION]
> **Forgetting the trailing `{}` breaks it silently.** Without the braces you create an instance, not a subclass, and there is no class signature to read — so the generic type really is gone. The same applies to Jackson's `new TypeReference<List<Patient>>() {}` and Guava's `TypeToken`. The two characters are the entire mechanism.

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

### Mistake 9: Assuming `ConcurrentHashMap` Makes Your Logic Atomic

```java
// ❌ Thread-safe map, still a lost-update race
ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
Integer c = counts.get(key);                 // thread A reads 5
counts.put(key, c == null ? 1 : c + 1);      // thread B also read 5 → both write 6

// ✅ One atomic call
counts.merge(key, 1, Integer::sum);
```
A thread-safe collection guarantees that each individual method is atomic. It says nothing about a *sequence* of methods — the gap between `get` and `put` is exactly where another thread interleaves. Every check-then-act and read-modify-write pattern needs one of the atomic compound methods (`merge`, `compute`, `computeIfAbsent`, `putIfAbsent`, `replace(k, old, new)`), or an explicit lock. This is the single most common concurrency bug in otherwise careful code.

---

### Mistake 10: Using a Wildcard in a Return Type

```java
// ❌ Forces every caller to deal with the wildcard
public List<? extends Patient> getPatients() { … }

List<? extends Patient> list = service.getPatients();
list.add(newPatient);        // ❌ compile error — caller can't add anything
```

```java
// ✅ Return a concrete parameterized type; use wildcards on PARAMETERS
public List<Patient> getPatients() { … }
public void addAll(Collection<? extends Patient> source) { … }   // flexible where it helps
```
Wildcards exist to make **inputs** flexible. In a return type they make outputs awkward: the caller cannot add to the result, often cannot assign it cleanly, and the wildcard propagates through their code like a virus. Effective Java Item 31 states the rule directly — *do not use wildcard types as return types*. Accept wildcards, return concrete types.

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

**Answer**: ConcurrentHashMap iterators are weakly consistent — they reflect the state of the map at some point during or since the iterator was created. They MAY reflect concurrent modifications but are NOT guaranteed to. They NEVER throw ConcurrentModificationException. This is a deliberate trade-off: concurrency and throughput over a strictly consistent view, since locking the entire map for iteration would defeat the purpose.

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

### Category D: Tricky Output & Scenario Questions (19 Questions)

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

**Answer**: It is when a class tries to implement the **same** generic interface twice with different type arguments:
```java
interface Processor<T> { void process(T item); }
class MyProcessor implements Processor<String>, Processor<Integer> { }
// ❌ Compile error! Processor cannot be implemented twice with different type arguments
```
After erasure both are the same interface, `Processor`, so the JVM could not tell them apart. The compiler would also need two bridge methods with the identical signature `process(Object)`. **Fix**: use composition — two fields or two small classes, each implementing one `Processor`.

---

**Q61 🟡: Predict the output — ConcurrentHashMap return values:**
```java
ConcurrentMap<String, Integer> map = new ConcurrentHashMap<>();
System.out.println(map.putIfAbsent("A", 1));
System.out.println(map.putIfAbsent("A", 2));
System.out.println(map.merge("A", 5, Integer::sum));
System.out.println(map.computeIfPresent("A", (k, v) -> null));
System.out.println(map);
```

**Answer**: `null`, `1`, `6`, `null`, `{}`.
- `putIfAbsent` returns the **previous** value: `null` the first time, then the existing `1` (the `2` is ignored)
- `merge` returns the **new** value: `1 + 5 = 6`
- Returning `null` from `computeIfPresent` **removes** the entry, so the map ends up empty

---

**Q62 🟡: Predict the output — mixing queue and stack methods on ArrayDeque:**
```java
Deque<Integer> d = new ArrayDeque<>();
d.offer(1);
d.push(2);
d.offer(3);
d.push(4);
System.out.println(d);
System.out.println(d.pop() + " " + d.pollLast() + " " + d.peek());
System.out.println(d);
```

**Answer**:
```
[4, 2, 1, 3]
4 3 2
[2, 1]
```
`offer()` adds at the **tail**, `push()` adds at the **head**. `pop()` and `peek()` work on the head, `pollLast()` on the tail, and `peek()` does not remove anything.

---

**Q63 🔴: Predict the output — type erasure and heap pollution:**
```java
List<String> strings = new ArrayList<>();
List<Integer> numbers = new ArrayList<>();
System.out.println(strings.getClass() == numbers.getClass());

List raw = strings;
raw.add(42);
System.out.println(strings.size());
System.out.println(raw.get(0));
String s = strings.get(0);
```

**Answer**: `true`, `1`, `42`, then `ClassCastException` on the last line.

Generics are erased, so both lists have the same runtime class, `ArrayList`. The raw reference lets an `Integer` into a `List<String>` with only a compiler **warning**. The failure appears later, at the line that *reads* the value, because that is where the compiler inserted the hidden cast to `String`.

---

**Q64 🟡: Predict the output — TreeMap navigation and live views:**
```java
TreeMap<Integer, String> map = new TreeMap<>(Map.of(10, "A", 20, "B", 30, "C"));
System.out.println(map.floorKey(25) + " " + map.higherKey(30));
System.out.println(map.headMap(20) + " " + map.headMap(20, true));

SortedMap<Integer, String> tail = map.tailMap(20);
map.put(40, "D");
System.out.println(tail);
```

**Answer**:
```
20 null
{10=A} {10=A, 20=B}
{20=B, 30=C, 40=D}
```
`floorKey` means "≤", `higherKey` means strictly ">" and returns `null` when nothing qualifies. `headMap(20)` **excludes** 20 unless you pass `true`, while `tailMap(20)` **includes** it. The result of `tailMap` is a live **view**, so the later `put(40, "D")` shows up in it.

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
> - [ ] Can use `floorEntry`/`ceilingEntry` for tier and time-series lookups
> - [ ] Know that `ConcurrentHashMap` atomicity is per-method, not per-sequence
> - [ ] Know `ConcurrentSkipListMap` for sorted + concurrent, and that `size()` is O(n)
> - [ ] Can implement an LRU cache with `LinkedHashMap` and explain the O(1) claim
> - [ ] Know why `ArrayDeque` beats both `Stack` and `LinkedList`
> - [ ] Can trace `PriorityQueue` sift-up/sift-down and name its three traps
> - [ ] Can explain bridge methods and why covariant returns need them
> - [ ] Know why `new T[]` is illegal and what `@SafeVarargs` actually promises
> - [ ] Can read `Function<? super T, ? extends R>` at a glance
> - [ ] Know the wildcard-capture helper idiom and what erasure KEEPS

---

**Tomorrow (Day 6)**: Multithreading — Thread creation (Thread vs Runnable), thread lifecycle (6 states diagram), start() vs run(), sleep/join/yield, daemon threads, synchronized (method/block), volatile, deadlock, wait/notify/notifyAll, producer-consumer pattern 🚀
