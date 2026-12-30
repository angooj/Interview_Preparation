# 📘 Day 4 — Collections Framework (Complete — Part 1: List, Set, Map & HashMap Deep Dive)

**Duration**: ~5 hours
**Goal**: Master the Collections Framework — the backbone of Java development and the #2 most asked topic after Strings. Today covers List, Set, Map interfaces and the legendary HashMap internals.

---

## 📑 Table of Contents

1. [Collections Framework Overview](#1-collections-framework-overview)
   - 1.1 What is the Collections Framework?
   - 1.2 Collection Hierarchy — The Complete Tree
   - 1.3 Map Hierarchy — Separate Tree
   - 1.4 Collection vs Collections
   - 1.5 Iterable & Iterator — The Foundation
   - 1.6 Time Complexity Cheat Sheet — Every Collection at a Glance
   - 1.7 Generics in Collections — Raw Types, the Diamond & Type Safety
2. [List Interface & Implementations](#2-list-interface--implementations)
   - 2.1 What is a List?
   - 2.2 ArrayList Deep Dive (Internal Working)
   - 2.3 LinkedList Deep Dive (Internal Working)
   - 2.4 ArrayList vs LinkedList — Complete Comparison
   - 2.5 Vector & Stack (Legacy)
   - 2.6 CopyOnWriteArrayList (Concurrent)
   - 2.7 List Utility Methods
   - 2.8 Iterator vs ListIterator vs Enumeration — and Safe Removal
   - 2.9 Collection Views — subList, toArray and keySet Traps
3. [Set Interface & Implementations](#3-set-interface--implementations)
   - 3.1 What is a Set?
   - 3.2 HashSet (Backed by HashMap!)
   - 3.3 LinkedHashSet
   - 3.4 TreeSet & NavigableSet
   - 3.5 EnumSet
   - 3.6 HashSet vs LinkedHashSet vs TreeSet
   - 3.7 Why Sets and Map Keys Need equals() and hashCode()
4. [Map Interface & HashMap Deep Dive (CRITICAL)](#4-map-interface--hashmap-deep-dive-critical)
   - 4.1 What is a Map?
   - 4.2 HashMap Internal Structure — Buckets, Nodes, Trees
   - 4.3 The Hash Function — Why `hash ^ (hash >>> 16)`?
   - 4.4 The `put()` Flow — Step by Step
   - 4.5 Hash Collision Handling
   - 4.6 Treeification (Java 8) — Linked List → Red-Black Tree
   - 4.7 The `get()` Flow — Step by Step
   - 4.8 Capacity, Load Factor & Rehashing
   - 4.9 Null Key Handling
   - 4.10 HashMap vs Hashtable
   - 4.11 HashMap Java 7 vs Java 8 — and the Resize Infinite Loop
   - 4.12 The Java 8 Map Default Methods
   - 4.13 Red-Black Trees — Why Treeified Bins and TreeMap Use Them
   - 4.14 Sizing a HashMap Correctly
5. [Fail-Fast vs Fail-Safe Iterators](#5-fail-fast-vs-fail-safe-iterators)
   - 5.5 Immutable, Unmodifiable & Synchronized Collections
6. [Comparable vs Comparator](#6-comparable-vs-comparator)
   - 6.5 Sorting Deep Dive — Algorithms, Chaining & the Contract Error
   - 6.6 The Collections and Arrays Utility Classes
   - 6.7 Scenario Workshop — Picking the Right Collection Under Pressure
7. [Common Mistakes & Anti-Patterns (10)](#7-common-mistakes--anti-patterns)
8. [Interview Questions & Answers (65+)](#8-interview-questions--answers)

---

## 1. Collections Framework Overview

### 1.1 What is the Collections Framework?

The **Java Collections Framework (JCF)** is a unified architecture (interfaces, implementations, and algorithms) for representing and manipulating groups of objects.

**Why was it created?**
- Before JCF (Java 1.0-1.1), Java had `Vector`, `Hashtable`, `Enumeration`, and arrays — inconsistent APIs, no standard interfaces
- JCF (introduced in Java 1.2) gave a common structure: standard interfaces (`List`, `Set`, `Map`), interchangeable implementations, and utility algorithms

**Three pillars of JCF**:
1. **Interfaces**: `Collection`, `List`, `Set`, `Queue`, `Deque`, `Map`
2. **Implementations**: `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, `HashMap`, `TreeMap`, etc.
3. **Algorithms**: `Collections.sort()`, `Collections.binarySearch()`, `Collections.reverse()`, etc.

### 1.2 Collection Hierarchy — The Complete Tree

```
                          java.lang.Iterable
                                 │
                        java.util.Collection
                                 │
            ┌────────────────────┼────────────────────┐
            │                    │                    │
          List                  Set                 Queue
            │                    │                    │
   ┌────────┼────────┐    ┌─────┼──────┐      ┌─────┴──────┐
   │        │        │    │     │      │      │            │
ArrayList LinkedList Vector HashSet LinkedHash TreeSet  PriorityQueue  Deque
                      │              Set                          │
                    Stack                                   ArrayDeque
                                                           LinkedList
```

> [!IMPORTANT]
> **Key observations**:
> - `Map` does NOT extend `Collection` — it's a completely separate hierarchy
> - `LinkedList` implements BOTH `List` AND `Deque`
> - `Vector` and `Stack` are legacy classes — avoid using them
> - All Collections implement `Iterable` → can use for-each loop

### 1.3 Map Hierarchy — Separate Tree

```
                        java.util.Map
                              │
        ┌─────────────────────┼──────────────────────┐
        │                     │                      │
     HashMap            SortedMap              Hashtable (Legacy)
        │                     │                      │
   LinkedHashMap          NavigableMap          Properties
                              │
                          TreeMap
                          
 (java.util.concurrent)
 ConcurrentMap
        │
 ConcurrentHashMap
```

### 1.4 Collection vs Collections

| | `Collection` | `Collections` |
|---|---|---|
| **What** | **Interface** — root of List/Set/Queue hierarchy | **Utility class** — has only static methods |
| **Purpose** | Defines contract: `add()`, `remove()`, `size()`, `iterator()` | Provides algorithms: `sort()`, `reverse()`, `synchronizedList()`, `unmodifiableList()` |
| **Example** | `Collection<String> c = new ArrayList<>();` | `Collections.sort(list);` |

### 1.5 Iterable & Iterator — The Foundation

Every collection implements `Iterable<T>`, which provides the `iterator()` method, enabling the for-each loop.

```java
// Behind the scenes, for-each loop:
for (String s : list) { System.out.println(s); }

// is compiled to:
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    System.out.println(s);
}
```

**Iterator interface**:
```java
public interface Iterator<E> {
    boolean hasNext();   // Is there a next element?
    E next();            // Return next element
    void remove();       // Remove the last element returned by next()
}
```

**ListIterator** — enhanced iterator for Lists:
```java
ListIterator<String> lit = list.listIterator();
// Additional capabilities:
lit.hasPrevious();    // Can go BACKWARD
lit.previous();       // Move backward
lit.add("new");       // Add at current position
lit.set("replace");   // Replace last returned element
lit.nextIndex();      // Get index
```

> [!CAUTION]
> **Never modify a collection directly during iteration** (except via `Iterator.remove()` or `ListIterator.add()/set()`). Doing so throws `ConcurrentModificationException`. This is the **fail-fast** behavior.

---

### 1.6 Time Complexity Cheat Sheet — Every Collection at a Glance

This single table answers a large share of collections interview questions. Learn it cold.

| Collection | `add`/`put` | `get`/`contains` | `remove` | Ordering | `null` allowed | Thread-safe |
|-----------|------------|-----------------|---------|----------|----------------|-------------|
| **ArrayList** | O(1) amortized | O(1) by index, O(n) by value | O(n) | Insertion | ✅ many | ❌ |
| **LinkedList** | O(1) at ends | O(n) | O(1) with iterator, O(n) by value | Insertion | ✅ many | ❌ |
| **Vector** | O(1) amortized | O(1) by index | O(n) | Insertion | ✅ many | ✅ (method-level) |
| **CopyOnWriteArrayList** | **O(n)** — copies the array | O(1) by index | O(n) | Insertion | ✅ many | ✅ |
| **HashSet** | O(1) | O(1) | O(1) | None | ✅ one | ❌ |
| **LinkedHashSet** | O(1) | O(1) | O(1) | Insertion | ✅ one | ❌ |
| **TreeSet** | O(log n) | O(log n) | O(log n) | Sorted | ❌ | ❌ |
| **EnumSet** | O(1) | O(1) | O(1) | Ordinal | ❌ | ❌ |
| **HashMap** | O(1) avg, O(log n) worst | O(1) avg | O(1) avg | None | ✅ 1 key, many values | ❌ |
| **LinkedHashMap** | O(1) | O(1) | O(1) | Insertion or access | ✅ | ❌ |
| **TreeMap** | O(log n) | O(log n) | O(log n) | Sorted by key | ❌ key | ❌ |
| **Hashtable** | O(1) | O(1) | O(1) | None | ❌ | ✅ (method-level) |
| **ConcurrentHashMap** | O(1) | O(1) | O(1) | None | ❌ | ✅ (fine-grained) |
| **ArrayDeque** | O(1) at both ends | O(n) | O(1) at ends | Insertion | ❌ | ❌ |
| **PriorityQueue** | O(log n) | O(1) peek, O(n) contains | O(log n) poll | Heap order | ❌ | ❌ |

> [!IMPORTANT]
> **Three rows in that table are the ones interviewers probe:**
> 1. **`CopyOnWriteArrayList.add()` is O(n)**, not O(1) — every write copies the whole backing array. It is for read-heavy, write-rare data (listener lists, cached config), never for a busy write path.
> 2. **`HashMap` worst case is O(log n)**, not O(n), since Java 8 — a bucket with ≥8 entries and a table of ≥64 becomes a red-black tree. Pre-Java-8 the worst case really was O(n).
> 3. **`LinkedList.add()` is O(1) only at the ends.** `add(index, e)` is O(n) because it must walk to the index. This is why "LinkedList is faster for insertion" is usually wrong in practice — see Mistake 5.

#### Choosing the Right Collection — A Decision Tree

```
Do you need key → value pairs?
│
├─ YES ──► Do you need the keys SORTED?
│          ├─ YES ──────────────────────────► TreeMap
│          └─ NO ──► Need insertion/access order?
│                    ├─ YES ─────────────────► LinkedHashMap  (LRU: accessOrder=true)
│                    └─ NO ──► Concurrent access?
│                              ├─ YES ───────► ConcurrentHashMap
│                              └─ NO ────────► HashMap          ⭐ the default
│
└─ NO ───► Must elements be UNIQUE?
           │
           ├─ YES ──► Need them SORTED?
           │          ├─ YES ────────────────► TreeSet
           │          └─ NO ──► Keys are enum constants?
           │                    ├─ YES ──────► EnumSet          (bit vector, very fast)
           │                    └─ NO ──► Need insertion order?
           │                              ├─ YES ─────────────► LinkedHashSet
           │                              └─ NO ──────────────► HashSet   ⭐ the default
           │
           └─ NO ───► Access pattern?
                      ├─ By index, mostly reads ───────────────► ArrayList  ⭐ the default
                      ├─ Queue / Stack (add & remove at ends) ─► ArrayDeque
                      ├─ Always take the smallest/largest ─────► PriorityQueue
                      └─ Many readers, almost no writers ──────► CopyOnWriteArrayList
```

> [!TIP]
> **The 90% answer**: `ArrayList`, `HashMap` and `HashSet` cover the overwhelming majority of real code. When an interviewer asks "which collection would you use?", start with the default, then justify deviating from it. Reaching straight for `LinkedList` or `Vector` signals that you are pattern-matching on folklore rather than reasoning.

> [!TIP]
> **From Your Project**: In the Healthcare E-Chart module, the patient's visit list is an `ArrayList` (ordered, index-accessed, read-heavy); the set of allergy codes used for duplicate checking is a `HashSet` (uniqueness + O(1) `contains`); and the in-request lookup of department-by-id is a `HashMap`. Being able to name a concrete collection *and* the property that made you pick it turns a generic question into a project answer.

---

### 1.7 Generics in Collections — Raw Types, the Diamond & Type Safety

Full generics (wildcards, PECS, type erasure) is Day 5. What you need *today* is why every collection declaration carries angle brackets.

#### Life Before Generics

```java
// ❌ Raw type — compiles, then explodes at runtime
List list = new ArrayList();        // no type parameter
list.add("hello");
list.add(42);                       // ✅ compiler is fine with this
String s = (String) list.get(1);    // ❌ ClassCastException at RUNTIME

// ✅ Generic — the error moves to COMPILE time, where it belongs
List<String> list = new ArrayList<>();
list.add("hello");
list.add(42);                       // ❌ compile error — caught immediately
String s = list.get(0);             // no cast needed
```

| Benefit | Detail |
|---------|--------|
| **Compile-time type safety** | Errors surface at build time, not in production |
| **No explicit casts** | `list.get(0)` already has the right type |
| **Self-documenting** | `Map<String, List<Patient>>` states the contract |
| **Better collection APIs** | `removeIf(Predicate<Patient>)` knows the element type |

> [!CAUTION]
> **Using a raw type disables generic checking for the *entire* expression**, not just the missing parameter. Assigning `List<String>` to a raw `List` and then calling `add` is unchecked; the compiler emits a warning, not an error, for backward compatibility with pre-Java-5 code. Treat every "unchecked" warning as a bug waiting to happen — do not silence it with `@SuppressWarnings` unless you can articulate why it is safe.

#### The Diamond Operator

```java
// Java 5-6 — the type had to be repeated
Map<String, List<Patient>> byWard = new HashMap<String, List<Patient>>();

// Java 7+ — the diamond infers it from the left-hand side
Map<String, List<Patient>> byWard = new HashMap<>();

// ⚠️ NOT the same as a raw type
List<String> a = new ArrayList<>();     // ✅ generic, inferred as String
List<String> b = new ArrayList();       // ⚠️ raw on the right — unchecked warning
```

> [!NOTE]
> **`new ArrayList<>()` and `new ArrayList()` are different.** The diamond means "infer the type argument"; empty parentheses with no diamond means "raw type". The first is type-safe, the second produces an unchecked-conversion warning. They look almost identical in a code review, which is why the warning matters.

#### Common Generic Collection Declarations

```java
List<String>                       names;
Set<Integer>                       ids;
Map<String, Patient>               byId;
Map<String, List<Patient>>         byWard;         // nested generics
Map<Department, Set<String>>       codesByDept;
List<Map<String, Object>>          rows;           // JDBC-style result rows
Optional<Patient>                  maybePatient;   // Day 9
```

> [!TIP]
> **Declare the variable as the *interface*, instantiate the implementation.**
> ```java
> List<String> names = new ArrayList<>();      // ✅ program to the interface
> ArrayList<String> names = new ArrayList<>(); // ❌ locks callers to ArrayList
> ```
> This lets you swap `ArrayList` for `LinkedList` or `CopyOnWriteArrayList` without touching a single call site, and it is a design principle interviewers specifically listen for. The same applies to `Map`/`HashMap` and `Set`/`HashSet`.

---

## 2. List Interface & Implementations

### 2.1 What is a List?

A `List` is an **ordered** (insertion order preserved) collection that allows **duplicate** elements. Elements can be accessed by their integer **index** (0-based).

**Key methods**:
```java
list.add(element);          // Append to end
list.add(index, element);   // Insert at index (shifts others right)
list.get(index);            // Get by index
list.set(index, element);   // Replace at index
list.remove(index);         // Remove by index
list.remove(object);        // Remove first occurrence
list.indexOf(object);       // Find first index (-1 if not found)
list.subList(from, to);     // Returns a view [from, to)
list.contains(object);      // true/false
list.size();                // Number of elements
list.isEmpty();             // true if size == 0
```

### 2.2 ArrayList Deep Dive (Internal Working)

`ArrayList` is a **resizable-array** implementation of the `List` interface. It is the **most used** collection class.

**Internal structure**:
```java
// Inside ArrayList (simplified):
public class ArrayList<E> {
    private Object[] elementData;    // The actual array storing elements
    private int size;                // Number of elements (NOT array length!)
}
```

**Memory Visualization**:
```
ArrayList (size=5, capacity=10)
elementData array:
┌─────┬─────┬─────┬─────┬─────┬──────┬──────┬──────┬──────┬──────┐
│ "A" │ "B" │ "C" │ "D" │ "E" │ null │ null │ null │ null │ null │
└──┬──┴──┬──┴──┬──┴──┬──┴──┬──┴──────┴──────┴──────┴──────┴──────┘
   0     1     2     3     4     5      6      7      8      9
   ◄─── size = 5 ────►    ◄───── unused capacity ──────────────►
```

**Default Initial Capacity**: 10 (but allocated lazily — empty array until first `add()`)

```java
// Java 8+ source (simplified):
private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};

public ArrayList() {
    this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA;  // Empty! No memory until add()
}

public ArrayList(int initialCapacity) {
    this.elementData = new Object[initialCapacity];  // Pre-allocated
}
```

**How ArrayList grows — The grow() mechanism**:

When `size == capacity` and you call `add()`:
1. New capacity = `oldCapacity + (oldCapacity >> 1)` → **50% growth** (1.5x)
2. A new array of the new capacity is created
3. All existing elements are **copied** to the new array (`Arrays.copyOf()`)
4. The old array is eligible for GC

```
Growth sequence:
0 → 10 → 15 → 22 → 33 → 49 → 73 → 109 → ...
    (first add allocates 10, then 50% growth each time)
```

> [!TIP]
> **From Your Project**: If you know the approximate size, use `new ArrayList<>(expectedSize)`. In your Healthcare project, when loading 500 patient records from the database, `new ArrayList<>(500)` prevents ~6 resize-and-copy operations that would otherwise happen.

**Time Complexity of ArrayList Operations**:

| Operation | Time | Why |
|-----------|------|-----|
| `get(index)` | **O(1)** | Direct array access: `elementData[index]` |
| `add(element)` at end | **Amortized O(1)** | Usually just sets `elementData[size++]`. O(n) when resize happens |
| `add(index, element)` | **O(n)** | Must shift all elements from `index` to `size-1` right by one position |
| `remove(index)` | **O(n)** | Must shift all elements from `index+1` to `size-1` left by one position |
| `contains(object)` | **O(n)** | Linear scan — compares with every element using `equals()` |
| `indexOf(object)` | **O(n)** | Linear scan from start |
| `set(index, element)` | **O(1)** | Direct array replacement |

**Visualizing add(2, "X") — Insert at middle**:
```
BEFORE: ["A", "B", "C", "D", "E"]
                      ↓ insert "X" at index 2
Step 1: Shift right from index 2:
        ["A", "B",  ___, "C", "D", "E"]
                      ↑
Step 2: Insert:
        ["A", "B", "X", "C", "D", "E"]
```

**Visualizing remove(1) — Remove from middle**:
```
BEFORE: ["A", "B", "C", "D", "E"]
              ↓ remove index 1
Step 1: Shift left from index 2:
        ["A", "C", "D", "E",  ___]
Step 2: Set last to null:
        ["A", "C", "D", "E", null]
```

### 2.3 LinkedList Deep Dive (Internal Working)

`LinkedList` is a **doubly-linked list** implementation. It implements both `List` and `Deque` interfaces.

**Internal structure**:
```java
// Inside LinkedList (simplified):
public class LinkedList<E> {
    private Node<E> first;    // Pointer to first node (head)
    private Node<E> last;     // Pointer to last node (tail)
    private int size;
    
    private static class Node<E> {
        E item;               // The actual data
        Node<E> next;         // Pointer to next node
        Node<E> prev;         // Pointer to previous node
    }
}
```

**Memory Visualization**:
```
first                                                          last
  │                                                              │
  ▼                                                              ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ prev: null   │◄───│ prev: ●      │◄───│ prev: ●      │◄───│ prev: ●      │
│ item: "A"    │    │ item: "B"    │    │ item: "C"    │    │ item: "D"    │
│ next: ● ─────│───►│ next: ● ─────│───►│ next: ● ─────│───►│ next: null   │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
     Node 0              Node 1              Node 2              Node 3
```

**Time Complexity**:

| Operation | Time | Why |
|-----------|------|-----|
| `get(index)` | **O(n)** | Must traverse from head or tail — no random access |
| `add(element)` at end | **O(1)** | Just update `last.next` pointer and `last` reference |
| `addFirst(element)` | **O(1)** | Just update `first.prev` pointer and `first` reference |
| `remove(index)` | **O(n)** | O(n) to find + O(1) to unlink |
| `removeFirst()` / `removeLast()` | **O(1)** | Just update head/tail pointers |
| `contains(object)` | **O(n)** | Must traverse entire list |

> [!NOTE]
> **Optimization**: When calling `get(index)`, LinkedList checks if `index < size/2`. If so, it traverses from the **head**. Otherwise, it traverses from the **tail**. This halves the traversal time, but it's still O(n).

### 2.4 ArrayList vs LinkedList — Complete Comparison

| Feature | ArrayList | LinkedList |
|---------|-----------|------------|
| **Internal Structure** | Dynamic Array | Doubly Linked List |
| **Random Access `get(i)`** | ✅ **O(1)** — direct index | ❌ **O(n)** — traverse nodes |
| **Add at end** | **O(1) amortized** (O(n) on resize) | **O(1)** always |
| **Add/Remove at middle** | ❌ **O(n)** — shift elements | **O(n)** to find + O(1) to insert |
| **Add/Remove at beginning** | ❌ **O(n)** — shift ALL elements | ✅ **O(1)** — just re-link |
| **Memory per element** | ~4-8 bytes (just the reference in array) | ~36-40 bytes (Node object + 2 pointers + reference) |
| **CPU Cache** | ✅ Cache-friendly (contiguous memory) | ❌ Cache-unfriendly (scattered in heap) |
| **Thread-safe?** | ❌ No | ❌ No |
| **Implements Deque?** | ❌ No | ✅ Yes |

> [!IMPORTANT]
> **When to use which?**
> - **ArrayList**: 99% of the time. Random access, iteration, add-at-end — all faster due to CPU cache locality
> - **LinkedList**: ONLY when you frequently add/remove at **both ends** (use as Queue/Deque) AND never access by index
> - **Real-world truth**: Even for frequent insertions, ArrayList is often faster because modern CPUs handle array shifts incredibly fast with memory pre-fetching, while LinkedList suffers from cache misses on every node traversal

### 2.5 Vector & Stack (Legacy)

**Vector** (Java 1.0 — Legacy):
- Same as ArrayList BUT **every method is `synchronized`**
- Grows by **100%** (doubles capacity) vs ArrayList's 50%
- Thread-safe but extremely slow (acquires lock on every operation)
- **Don't use** — use `ArrayList` + `Collections.synchronizedList()` or `CopyOnWriteArrayList`

**Stack** (extends Vector — Legacy):
```java
Stack<Integer> stack = new Stack<>();
stack.push(10);       // Push to top
stack.peek();         // Look at top (don't remove) → 10
stack.pop();          // Remove and return top → 10
stack.isEmpty();      // Check if empty
```

**Why Stack is broken**:
1. Extends `Vector` — inherits all Vector methods (you can `add(index)` which breaks LIFO)
2. All operations are synchronized (unnecessary overhead)
3. **Use `Deque` instead**:

```java
// ✅ Modern stack using ArrayDeque
Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);
stack.peek();
stack.pop();
```

### 2.6 CopyOnWriteArrayList (Concurrent)

A thread-safe variant of ArrayList from `java.util.concurrent`.

**How it works**:
- Every mutative operation (`add`, `set`, `remove`) creates a **fresh copy** of the entire underlying array
- Reads (`get`, `iterator`) operate on the **old snapshot** — no locking needed
- Iterators NEVER throw `ConcurrentModificationException`

```
Thread 1 (reading):    [A, B, C] ← reads from this snapshot
                                  
Thread 2 (writing):    [A, B, C] → copies → [A, B, C, D] ← new array created
                                              
After write:
Thread 1 (still reading old): [A, B, C]      ← still safe, old array
Thread 3 (new read):           [A, B, C, D]   ← sees new array
```

**When to use**: Read-heavy, write-rare scenarios — event listener lists, configuration lists, observer patterns.

> [!TIP]
> **From Your Project**: In the Healthcare project, if you had a list of active event listeners for patient status changes (rarely modified, frequently iterated to notify), `CopyOnWriteArrayList` would be ideal.

### 2.7 List Utility Methods

```java
// Creating lists
List<String> list1 = List.of("A", "B", "C");           // Java 9+ — immutable
List<String> list2 = List.copyOf(existingList);          // Java 10+ — immutable copy
List<String> list3 = Arrays.asList("A", "B", "C");      // Fixed-size (can set, can't add/remove)
List<String> list4 = new ArrayList<>(Arrays.asList("A")); // Mutable

// Sorting
Collections.sort(list);                                  // Natural order
list.sort(Comparator.reverseOrder());                     // Custom order
list.sort(Comparator.comparing(Patient::getName));        // By property

// Searching
int index = Collections.binarySearch(sortedList, key);    // List MUST be sorted first

// Other utilities
Collections.reverse(list);
Collections.shuffle(list);
Collections.frequency(list, element);                     // Count occurrences
Collections.disjoint(list1, list2);                       // true if no common elements
Collections.unmodifiableList(list);                       // Read-only wrapper
Collections.synchronizedList(list);                       // Thread-safe wrapper
```

---

### 2.8 Iterator vs ListIterator vs Enumeration — and Safe Removal

#### The Three Traversal Interfaces

| Feature | `Enumeration` (legacy) | `Iterator` | `ListIterator` |
|---------|----------------------|-----------|----------------|
| **Introduced** | Java 1.0 | Java 1.2 | Java 1.2 |
| **Applies to** | `Vector`, `Hashtable` | Every `Collection` | `List` only |
| **Direction** | Forward | Forward | **Both directions** |
| **Can remove?** | ❌ No | ✅ `remove()` | ✅ `remove()` |
| **Can add?** | ❌ No | ❌ No | ✅ `add()` |
| **Can replace?** | ❌ No | ❌ No | ✅ `set()` |
| **Index access** | ❌ | ❌ | ✅ `nextIndex()`, `previousIndex()` |
| **Fail-fast** | ❌ No | ✅ Yes | ✅ Yes |
| **Methods** | `hasMoreElements()`, `nextElement()` | `hasNext()`, `next()`, `remove()` | + `hasPrevious()`, `previous()`, `add()`, `set()` |

```java
List<String> codes = new ArrayList<>(List.of("ADM", "DIS", "TRN"));

// Iterator — forward only, can remove
Iterator<String> it = codes.iterator();
while (it.hasNext()) {
    if (it.next().equals("DIS")) it.remove();      // ✅ the ONLY safe removal
}

// ListIterator — bidirectional, can add/set
ListIterator<String> lit = codes.listIterator();
while (lit.hasNext()) {
    String code = lit.next();
    if (code.equals("ADM")) lit.set("ADMITTED");   // replace in place
    if (code.equals("TRN")) lit.add("TRANSFER_OUT"); // insert AFTER the current element
}

// Backwards traversal — start at the end
ListIterator<String> back = codes.listIterator(codes.size());
while (back.hasPrevious()) System.out.println(back.previous());
```

> [!CAUTION]
> **`lit.add(e)` inserts *before* the implicit cursor, i.e. after the element just returned by `next()`** — and the newly added element is **not** visited by the following `next()`. Getting that wrong produces an infinite loop, which is exactly why interviewers ask about it.

#### The Four Ways to Remove While Iterating

```java
List<Patient> patients = new ArrayList<>(...);

// 1️⃣ ❌ for-each + collection.remove()  →  ConcurrentModificationException
for (Patient p : patients) {
    if (p.isDischarged()) patients.remove(p);      // modCount changes behind the iterator
}

// 2️⃣ ✅ Iterator.remove() — works on every collection, Java 1.2+
Iterator<Patient> it = patients.iterator();
while (it.hasNext()) {
    if (it.next().isDischarged()) it.remove();     // iterator updates expectedModCount
}

// 3️⃣ ✅ removeIf() — Java 8, clearest and usually fastest
patients.removeIf(Patient::isDischarged);

// 4️⃣ ✅ Iterate backwards by index — safe because later indices are untouched
for (int i = patients.size() - 1; i >= 0; i--) {
    if (patients.get(i).isDischarged()) patients.remove(i);
}
```

> [!IMPORTANT]
> **Why does `it.remove()` work when `list.remove()` does not?** The iterator keeps an `expectedModCount` field. Every structural change to the list increments the list's `modCount`. On each `next()` the iterator compares the two and throws `ConcurrentModificationException` if they differ. `it.remove()` performs the removal **and then re-syncs** `expectedModCount = modCount`, so the check passes. Removing through the list directly bumps `modCount` without the iterator's knowledge. This is the mechanism behind §5, and stating it in these terms is the difference between "I know it throws" and "I know why".

> [!CAUTION]
> **The forward index loop is the trap version of option 4.** Removing at index `i` shifts everything left, so `i++` skips the next element:
> ```java
> List<String> l = new ArrayList<>(List.of("a", "a", "b"));
> for (int i = 0; i < l.size(); i++) if (l.get(i).equals("a")) l.remove(i);
> System.out.println(l);      // [a, b]  ❌ one "a" survived
> ```
> Iterating backwards avoids it entirely — which is why option 4 specifies backwards.

#### Iterating a Map — Three Ways, One Correct Default

```java
Map<String, Patient> byId = new HashMap<>();

// ✅ BEST — entrySet(): one pass, key and value together
for (Map.Entry<String, Patient> e : byId.entrySet()) {
    System.out.println(e.getKey() + " → " + e.getValue().getName());
    e.setValue(updated);                 // ⭐ entrySet allows in-place value replacement
}

// ⚠️ WORST — keySet() + get(): a second hash lookup for every entry
for (String id : byId.keySet()) {
    Patient p = byId.get(id);            // O(1), but doubles the work for no reason
}

// ✅ Java 8 — forEach with a BiConsumer, read-only
byId.forEach((id, patient) -> System.out.println(id + " → " + patient.getName()));
```

> [!TIP]
> **"How do you iterate a Map?" — say `entrySet()` and say why.** `keySet()` followed by `get()` performs roughly twice the work because each `get()` recomputes the hash and re-walks the bucket. Use `keySet()` only when you genuinely need just the keys, and `values()` only when you need just the values.

> [!NOTE]
> **`Map.Entry.setValue()` is the one mutation that is safe mid-iteration**, because replacing a value is not a *structural* modification — no bucket is added or removed, so `modCount` does not change. Adding or removing a key during iteration still throws.

---

### 2.9 Collection Views — The Traps Behind `subList`, `toArray` and `keySet`

A **view** is a lightweight object that reads and writes *through* to a backing collection rather than copying it. Views are everywhere in the Collections Framework, they are fast, and they surprise people constantly.

#### `subList()` — A Live Window, Not a Copy

```java
List<String> full = new ArrayList<>(List.of("a", "b", "c", "d", "e"));
List<String> mid  = full.subList(1, 4);       // [b, c, d] — a VIEW, not a copy

mid.set(0, "B");
System.out.println(full);      // [a, B, c, d, e]   ← the original changed!

mid.clear();                   // clears elements 1..3 OF THE ORIGINAL
System.out.println(full);      // [a, e]            ← idiomatic "remove a range"
```

```java
// ❗ Structural modification of the BACKING list invalidates the view
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
List<String> view = list.subList(0, 2);
list.add("d");                              // structural change to the parent
System.out.println(view);                   // ❌ ConcurrentModificationException
```

> [!CAUTION]
> **`subList` is the classic memory-leak view.** `return bigList.subList(0, 10)` keeps the *entire* backing list — possibly a million elements — reachable, because the view holds a reference to it. To return an independent slice, copy it: `new ArrayList<>(bigList.subList(0, 10))` or `List.copyOf(...)`.

> [!TIP]
> **`list.subList(from, to).clear()` is the idiomatic way to remove a range** — there is no `removeRange` on the `List` interface (it is `protected` on `AbstractList`). This is a neat trick to have ready.

#### `toArray()` — Two Overloads, One Trap

```java
List<String> names = List.of("a", "b");

// ❌ Returns Object[] — you cannot cast it to String[]
Object[] o = names.toArray();
String[] bad = (String[]) names.toArray();     // ClassCastException at runtime

// ✅ The typed overload — the array's runtime type comes from the argument
String[] good = names.toArray(new String[0]);  // ⭐ the idiomatic form
String[] alt  = names.toArray(String[]::new);  // Java 11 — same thing, clearer
```

> [!NOTE]
> **Why `new String[0]` rather than `new String[names.size()]`?** It looks wasteful, but since JDK 6 the zero-length version is actually **faster**: the JVM can allocate the correctly-sized array directly inside `toArray` with a type-check the JIT eliminates, while the pre-sized version requires a zero-fill that is then immediately overwritten. `new String[0]` is also race-free — if the list shrinks between `size()` and the copy, the pre-sized version leaves trailing nulls. This is a small, well-documented detail that reliably impresses.

```java
// ❗ Arrays.asList on a PRIMITIVE array does not do what you expect
int[] nums = {1, 2, 3};
List<int[]> wrong = Arrays.asList(nums);       // ❌ a List with ONE element (the array)
System.out.println(wrong.size());              // 1

Integer[] boxed = {1, 2, 3};
List<Integer> right = Arrays.asList(boxed);    // ✅ 3 elements
System.out.println(right.size());              // 3
```

> [!CAUTION]
> **`Arrays.asList(int[])` yields a one-element `List<int[]>`.** Generics cannot bind to primitives, so the varargs parameter captures the whole array as a single object. Use `Arrays.stream(nums).boxed().collect(toList())` (Day 8) or `IntStream.of(nums)` to get a real list of values.

#### Map Views — `keySet()`, `values()`, `entrySet()`

All three are **views**, and removal writes through to the map:

```java
Map<String, Integer> m = new HashMap<>(Map.of("a", 1, "b", 2, "c", 3));

m.keySet().remove("a");           // ✅ removes the ENTRY from the map
System.out.println(m);            // {b=2, c=3}

m.values().remove(2);             // ✅ removes the first entry with value 2
System.out.println(m);            // {c=3}

m.keySet().add("d");              // ❌ UnsupportedOperationException — cannot add through a view
```

| View | Removal writes through? | Addition allowed? | Backed by |
|------|------------------------|-------------------|-----------|
| `keySet()` | ✅ Yes — removes the entry | ❌ No | The map |
| `values()` | ✅ Yes — removes the first match | ❌ No | The map |
| `entrySet()` | ✅ Yes | ❌ No | The map |
| `Entry.setValue()` | ✅ Updates the map | — | The entry |

> [!IMPORTANT]
> **Views cannot support `add`** because there is nothing sensible to add. Adding a key to `keySet()` would require inventing a value; adding to `values()` would require inventing a key. Removal is unambiguous, so it is supported. Stating that reasoning — rather than just "it throws" — is what a strong answer looks like.

```java
// ✅ A common real use: keep only the keys present in another set
m.keySet().retainAll(allowedKeys);      // filters the MAP, in one line
```

> [!TIP]
> **From Your Project**: In the E-Chart response builder, `responseMap.keySet().retainAll(requestedFields)` trims the payload to exactly the fields the client asked for — one line instead of an iterator loop with `remove()`. Recognising that map views are mutable write-through windows turns several loops into single calls.

---

## 3. Set Interface & Implementations

### 3.1 What is a Set?

A `Set` is a collection that contains **no duplicate elements**. It models the mathematical set abstraction.

**Key characteristics**:
- **No duplicates** — relies on `equals()` (and `hashCode()` for hash-based sets)
- **No index access** — can't do `set.get(0)`, must iterate
- At most **one `null`** element (HashSet/LinkedHashSet), or **no nulls** (TreeSet)

### 3.2 HashSet (Backed by HashMap!)

This is the **most important** thing to know about HashSet:

**HashSet is just a HashMap where elements are keys and values are a dummy constant.**

```java
// Inside HashSet (actual JDK source — simplified):
public class HashSet<E> {
    private transient HashMap<E, Object> map;
    private static final Object PRESENT = new Object();   // Dummy value
    
    public HashSet() {
        map = new HashMap<>();
    }
    
    public boolean add(E e) {
        return map.put(e, PRESENT) == null;   // Element → Key, PRESENT → Value
    }
    
    public boolean contains(Object o) {
        return map.containsKey(o);
    }
    
    public boolean remove(Object o) {
        return map.remove(o) == PRESENT;
    }
}
```

> [!CAUTION]
> **Interview classic**: "How does HashSet ensure uniqueness?" → Answer: "HashSet uses HashMap internally. The element is stored as the KEY in the HashMap. Since HashMap keys must be unique (checked via `hashCode()` first, then `equals()`), duplicates are automatically rejected."

**Properties**:
- No ordering guaranteed
- O(1) for `add()`, `remove()`, `contains()`
- Allows one `null` (because HashMap allows one null key)
- Not thread-safe

### 3.3 LinkedHashSet

- Extends `HashSet`, internally uses `LinkedHashMap`
- Maintains **insertion order** via a doubly-linked list through entries
- Slightly slower than `HashSet` (overhead of maintaining links)
- O(1) operations
- Allows one `null`

```java
Set<String> set = new LinkedHashSet<>();
set.add("Banana");
set.add("Apple");
set.add("Cherry");
System.out.println(set);   // [Banana, Apple, Cherry] — insertion order preserved!
```

### 3.4 TreeSet & NavigableSet

- Backed by **TreeMap** (Red-Black Tree internally)
- Elements are **sorted** — natural ordering (via `Comparable`) or custom (via `Comparator`)
- O(log n) for `add()`, `remove()`, `contains()`
- **Does NOT allow `null`** — because it needs to compare elements, and `null.compareTo()` → NPE

```java
Set<Integer> set = new TreeSet<>();
set.add(30);
set.add(10);
set.add(20);
System.out.println(set);   // [10, 20, 30] — sorted automatically!

// For custom objects — must provide compareTo or Comparator
Set<Patient> patients = new TreeSet<>(Comparator.comparing(Patient::getName));
```

**NavigableSet methods** (additional navigation):
```java
TreeSet<Integer> set = new TreeSet<>(Arrays.asList(10, 20, 30, 40, 50));

set.lower(30);       // 20 — greatest element STRICTLY less than 30
set.floor(30);       // 30 — greatest element less than OR equal to 30
set.ceiling(30);     // 30 — smallest element greater than OR equal to 30
set.higher(30);      // 40 — smallest element STRICTLY greater than 30

set.headSet(30);     // [10, 20] — elements < 30
set.tailSet(30);     // [30, 40, 50] — elements >= 30
set.subSet(20, 40);  // [20, 30] — elements >= 20 and < 40

set.descendingSet(); // [50, 40, 30, 20, 10] — reverse order view
set.first();         // 10 — smallest
set.last();          // 50 — largest
set.pollFirst();     // 10 — removes and returns smallest
```

### 3.5 EnumSet

Specialized `Set` for `enum` types — extremely efficient.

**Internal structure**: Backed by a **bit vector** (a `long` for enums ≤ 64 values, `long[]` for larger enums). Each enum constant is represented by a single bit.

```
enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }

EnumSet.of(MON, WED, FRI) internally:
Bit:   0   1   0   0   1   0   1
       MON TUE WED THU FRI SAT SUN  → value = 0b0100101 = 37

add(SAT):
Bit:   0   1   0   0   1   1   1   → just flip one bit! Instant O(1)
```

```java
EnumSet<Day> workdays = EnumSet.of(Day.MON, Day.TUE, Day.WED, Day.THU, Day.FRI);
EnumSet<Day> weekend = EnumSet.complementOf(workdays);  // [SAT, SUN]
EnumSet<Day> allDays = EnumSet.allOf(Day.class);
EnumSet<Day> none = EnumSet.noneOf(Day.class);
EnumSet<Day> range = EnumSet.range(Day.MON, Day.WED);   // [MON, TUE, WED]
```

> [!TIP]
> **From Your Project**: In the Healthcare project, if patient admission status was an enum (`PENDING`, `ADMITTED`, `DISCHARGED`, `TRANSFERRED`), using `EnumSet` for filtering would be significantly faster and more memory-efficient than `HashSet<AdmissionStatus>`.

### 3.6 HashSet vs LinkedHashSet vs TreeSet

| Feature | HashSet | LinkedHashSet | TreeSet |
|---------|---------|---------------|---------|
| **Backed by** | HashMap | LinkedHashMap | TreeMap (Red-Black Tree) |
| **Ordering** | ❌ No order | ✅ Insertion order | ✅ Sorted order |
| **Performance** | O(1) | O(1) (slightly slower) | O(log n) |
| **Null allowed?** | ✅ One null | ✅ One null | ❌ No null |
| **Requires** | `equals()` + `hashCode()` | `equals()` + `hashCode()` | `Comparable` or `Comparator` |
| **When to use** | Default — fastest | When insertion order matters | When sorted order needed |

---

### 3.7 Why Sets and Map Keys Need `equals()` **and** `hashCode()`

This is the single most-asked collections question after "how does HashMap work". Here is the complete mechanical answer.

#### What Breaks — A Worked Example

```java
class Patient {
    private final String id;
    Patient(String id) { this.id = id; }

    @Override
    public boolean equals(Object o) {                 // ✅ equals overridden
        if (this == o) return true;
        if (!(o instanceof Patient)) return false;
        return id.equals(((Patient) o).id);
    }
    // ❌ hashCode() NOT overridden — inherits Object's identity hash
}

Set<Patient> set = new HashSet<>();
set.add(new Patient("P-1"));
set.add(new Patient("P-1"));            // logically a duplicate

System.out.println(set.size());         // 2   ❌ duplicate accepted!
System.out.println(set.contains(new Patient("P-1")));   // false ❌ cannot find it!
```

**Why**, step by step:

```
add(new Patient("P-1"))          add(new Patient("P-1"))
        │                                │
   hashCode() = 366712642            hashCode() = 1829164700   ← DIFFERENT (identity hash)
        │                                │
   bucket = 642 % 16 = 2             bucket = 700 % 16 = 12
        │                                │
        ▼                                ▼
   ┌────────────────── HashSet buckets ──────────────────┐
   │  0  1  [2]=P-1  3  …  11  [12]=P-1  13  14  15      │
   └─────────────────────────────────────────────────────┘
         equals() is NEVER called — the two objects never meet
         in the same bucket, so the duplicate check never happens.
```

> [!IMPORTANT]
> **`equals()` is only consulted *within* a bucket.** `hashCode()` decides *which* bucket; `equals()` decides *which entry inside it*. If `hashCode()` disagrees, the objects land in different buckets and `equals()` never runs. That is the whole explanation, and it is worth delivering in exactly that order.

#### The Contract, Precisely

```
1. CONSISTENT     Called repeatedly on an unchanged object, hashCode() must return the same value.

2. equals ⟹ hash  If a.equals(b) is true, then a.hashCode() == b.hashCode() MUST be true.
                  ← Violating this breaks HashSet/HashMap. This is the fatal one.

3. hash ⇏ equals  If a.hashCode() == b.hashCode(), a.equals(b) MAY be false.
                  ← This is just a collision. Legal, and unavoidable.
```

```java
// A legal but useless implementation
@Override public int hashCode() { return 42; }   // ✅ contract-compliant
```
Every object lands in one bucket, so the map degenerates into a linked list (or a tree since Java 8) and `get()` becomes O(n) — or O(log n) after treeification. Correct, but it throws away the entire point of hashing.

#### The Correct Recipe

```java
class Patient {
    private final String id;
    private final String name;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                    // 1. same reference → fast path
        if (o == null || getClass() != o.getClass()) return false;  // 2. type check
        Patient other = (Patient) o;                   // 3. cast
        return Objects.equals(id, other.id)            // 4. compare significant fields
            && Objects.equals(name, other.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, name);                 // 5. SAME fields, same order
    }
}
```

> [!CAUTION]
> **`equals()` and `hashCode()` must use the same fields.** If `equals` compares `id` and `name` but `hashCode` uses only `id`, the contract still holds (equal objects do hash equally) and things work. Reverse it — `hashCode` uses `id` and `name` while `equals` uses only `id` — and you break rule 2: two objects equal by `id` alone can hash differently. Always derive both from the same field set.

#### `instanceof` vs `getClass()` — The Subclass Question

```java
// Option A: getClass() — strict, symmetric, breaks with proxies
if (o == null || getClass() != o.getClass()) return false;

// Option B: instanceof — permissive, but can break SYMMETRY
if (!(o instanceof Patient)) return false;
```

```java
class Patient { String id; }
class InPatient extends Patient { String ward; }   // adds a field, equals compares it

Patient  p  = new Patient("P-1");
InPatient ip = new InPatient("P-1", "ICU");

p.equals(ip);    // true  with instanceof — Patient only checks id
ip.equals(p);    // false — InPatient also checks ward
// ❌ SYMMETRY VIOLATED: a.equals(b) != b.equals(a)
```

| | `getClass()` | `instanceof` |
|---|---|---|
| Symmetric with subclasses | ✅ Always | ❌ Can break |
| Works with Hibernate proxies | ❌ **No** — the proxy is a subclass | ✅ Yes |
| Allows a subclass to be equal to a parent | ❌ No | ✅ Yes |
| Recommended for | Value types, records | JPA entities |

> [!TIP]
> **From Your Project**: For JPA entities, use `instanceof` (or better, Hibernate's `Hibernate.getClass(o)`), because a lazily-loaded `Patient` is actually a runtime-generated `Patient$HibernateProxy$xyz` subclass. With `getClass()`, comparing a proxy to a real entity always returns `false` — a bug that only appears when the association happens to be lazy, which makes it maddening to reproduce. Naming this trade-off is a strong, concrete answer to "have you hit any Hibernate gotchas?"

#### The Mutable-Key Problem

```java
class MutablePatient { String id; /* equals & hashCode on id */ }

Map<MutablePatient, String> map = new HashMap<>();
MutablePatient key = new MutablePatient("P-1");
map.put(key, "Admitted");                  // hashed into bucket for "P-1"

key.id = "P-2";                            // ❗ mutate the key AFTER insertion

map.get(key);        // null  ❌ — looks in the bucket for "P-2", entry is in "P-1"'s bucket
map.containsKey(key);// false ❌
map.size();          // 1     — the entry exists but is UNREACHABLE. A memory leak.
```

> [!CAUTION]
> **Map keys must be immutable, or at least never mutated while in the map.** `String`, `Integer`, `LocalDate`, enums and records make good keys precisely because they cannot change. If you must use a mutable object, key on an immutable field instead (`map.put(patient.getId(), patient)`) rather than on the object itself — which is what production code does almost universally, and is worth saying out loud.

---

## 4. Map Interface & HashMap Deep Dive (CRITICAL)

> [!CAUTION]
> **HashMap internals are asked in EVERY single Java interview** — from freshers to 10+ years. You MUST be able to explain the `put()` flow, `get()` flow, collision handling, and Java 8 treeification without hesitation.

### 4.1 What is a Map?

A `Map` stores **key-value pairs**. Each key maps to exactly one value. Keys must be unique; values can be duplicated.

**Key methods**:
```java
map.put(key, value);           // Insert or update
map.get(key);                  // Get value for key (null if not found)
map.getOrDefault(key, fallback); // Get value or default if absent
map.remove(key);               // Remove entry
map.containsKey(key);          // true if key exists
map.containsValue(value);     // true if value exists (O(n) — scans all values)
map.size();                    // Number of entries
map.keySet();                  // Set<K> of all keys
map.values();                  // Collection<V> of all values
map.entrySet();                // Set<Map.Entry<K,V>> of all entries

// Java 8 additions:
map.putIfAbsent(key, value);         // Only puts if key doesn't exist
map.computeIfAbsent(key, k -> val);  // Compute value if absent
map.computeIfPresent(key, (k,v) -> newVal);
map.merge(key, value, (old, new_) -> merged);
map.forEach((k, v) -> System.out.println(k + "=" + v));
map.replaceAll((k, v) -> v.toUpperCase());
```

### 4.2 HashMap Internal Structure — Buckets, Nodes, Trees

**HashMap = Array of Buckets. Each Bucket = Linked List (or Red-Black Tree in Java 8+).**

```java
// Inside HashMap (simplified JDK source):
public class HashMap<K, V> {
    static final int DEFAULT_INITIAL_CAPACITY = 16;        // Must be power of 2
    static final float DEFAULT_LOAD_FACTOR = 0.75f;
    static final int TREEIFY_THRESHOLD = 8;                // List → Tree at 8 nodes
    static final int UNTREEIFY_THRESHOLD = 6;              // Tree → List at 6 nodes
    static final int MIN_TREEIFY_CAPACITY = 64;            // Min capacity for treeification
    
    transient Node<K,V>[] table;         // The bucket array
    transient int size;                   // Total number of entries
    int threshold;                        // size at which to resize (capacity * loadFactor)
    final float loadFactor;
    
    // Each bucket entry is a Node:
    static class Node<K,V> {
        final int hash;       // Cached hash value
        final K key;
        V value;
        Node<K,V> next;       // Next node in the linked list (null if last)
    }
}
```

**Visual — HashMap with capacity 16**:
```
Node[] table (length = 16)
Index  Bucket
[ 0 ] → null
[ 1 ] → [hash=17 | key="cat" | val=1 | next=null]
[ 2 ] → null
[ 3 ] → [hash=35 | key="dog" | val=2 | next ──]──→ [hash=51 | key="rat" | val=3 | next=null]
                                                    ↑ COLLISION — same bucket, linked list
[ 4 ] → null
[ 5 ] → [hash=69 | key="bat" | val=4 | next=null]
 ...
[15 ] → null

Total entries (size) = 4
Capacity = 16
Threshold = 16 * 0.75 = 12
```

### 4.3 The Hash Function — Why `hash ^ (hash >>> 16)`?

HashMap doesn't use `hashCode()` directly. It applies an additional **hash spreading** function:

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

**Why?** Because the bucket index is calculated using `index = hash & (capacity - 1)`. For capacity=16, this uses only the **last 4 bits** of the hash. If a bad `hashCode()` has patterns only in the upper bits, everything collides!

```
Example: capacity = 16, mask = 15 = 0b00001111

key.hashCode()           = 0b 1010_1111_0000_0000_0000_0000_0000_1010
key.hashCode() >>> 16    = 0b 0000_0000_0000_0000_1010_1111_0000_0000

hash = hashCode ^ (hashCode >>> 16)
     = 0b 1010_1111_0000_0000_1010_1111_0000_1010
       ← Upper bits are now mixed into lower bits!

index = hash & (16 - 1)  → uses last 4 bits which now contain upper bit information
```

> [!TIP]
> **In interviews, say**: "The hash spreading function XORs the upper 16 bits with the lower 16 bits. This ensures that even if a poorly-written hashCode() only varies in the upper bits, the lower bits — which determine the bucket index — still get variation. This reduces collisions."

### 4.4 The `put()` Flow — Step by Step

When you call `map.put("patient001", patientObject)`:

```
Step 1: HASH
   hash = key.hashCode() ^ (key.hashCode() >>> 16)
   hash = "patient001".hashCode() ^ ("patient001".hashCode() >>> 16)

Step 2: INDEX
   index = hash & (capacity - 1)
   index = hash & 15     (if capacity is 16)
   Suppose index = 5

Step 3: CHECK BUCKET AT INDEX 5
   ┌─ Is table[5] empty (null)?
   │   YES → Create new Node(hash, "patient001", patientObj, null)
   │          Place it at table[5]. Done!
   │
   └─ Is table[5] NOT empty (collision)?
       │
       ├── Traverse the linked list (or tree) at this bucket:
       │   For each node, check:
       │   if (node.hash == hash && 
       │       (node.key == key || key.equals(node.key)))
       │       → KEY ALREADY EXISTS! Replace old value with new value.
       │          Return old value.
       │
       └── No matching key found in entire chain:
           → Append new Node at the END of the linked list.
           
Step 4: POST-INSERT CHECKS
   a) If bucket chain length >= TREEIFY_THRESHOLD (8):
      → Convert linked list to Red-Black Tree (treeify)
      
   b) If total size > threshold (capacity * loadFactor):
      → RESIZE: double the capacity, rehash all entries
```

**The complete `put()` decision tree**:
```
map.put(key, value)
        │
        ▼
  Calculate hash
        │
        ▼
  Calculate index
        │
        ▼
  Is bucket empty? ──Yes──► Create Node, place in bucket
        │
       No
        │
        ▼
  Is first node's key same? ──Yes──► Replace value, return old
        │
       No
        │
        ▼
  Is bucket a TreeNode? ──Yes──► Insert into Red-Black Tree
        │
       No (it's a linked list)
        │
        ▼
  Traverse list:
  ┌─ Key found? ──Yes──► Replace value, return old
  │
  └─ End of list reached?
        │
        ▼
     Append new Node
        │
        ▼
     Chain length >= 8? ──Yes──► Treeify this bucket
        │
        ▼
     Total size > threshold? ──Yes──► Resize (double capacity)
```

### 4.5 Hash Collision Handling

A **collision** happens when two different keys produce the same bucket index.

**Before Java 8**: Collisions were handled by a **singly linked list** with **head insertion** (new node added at the beginning — this caused issues in multithreaded resizing, creating infinite loops).

**Java 8+**: Collisions are handled by a **singly linked list** with **tail insertion** (new node added at the end). When the list grows to 8 nodes, it's converted to a **Red-Black Tree**.

```
Java 7 (Head Insertion — Dangerous for threads):
BEFORE: [A] → [B] → [C]
ADD D:  [D] → [A] → [B] → [C]     ← D added at HEAD

Java 8+ (Tail Insertion — Safer):
BEFORE: [A] → [B] → [C]
ADD D:  [A] → [B] → [C] → [D]     ← D added at TAIL
```

> [!CAUTION]
> **Interview gold**: In Java 7, using `HashMap` in a multithreaded environment could cause an **infinite loop** during resize. Head insertion reversed the order of nodes, and if two threads resized simultaneously, the pointers could form a cycle. Java 8's tail insertion fixed this, but **HashMap is still NOT thread-safe** — use `ConcurrentHashMap`.

### 4.6 Treeification (Java 8) — Linked List → Red-Black Tree

When a single bucket's linked list grows to **8 nodes** (AND total map capacity ≥ 64), it's converted to a **Red-Black Tree**.

```
BEFORE (Linked List in one bucket — worst case O(n) search):
Bucket 5: [A] → [B] → [C] → [D] → [E] → [F] → [G] → [H]
                                                          ↑
                                               8 nodes — TREEIFY!

AFTER (Red-Black Tree — worst case O(log n) search):
Bucket 5:       [D]
              /      \
           [B]        [F]
          /   \      /   \
        [A]   [C]  [E]   [G]
                            \
                            [H]
```

**Key constants**:
| Constant | Value | Purpose |
|----------|-------|---------|
| `TREEIFY_THRESHOLD` | 8 | List → Tree when bucket has 8+ nodes |
| `UNTREEIFY_THRESHOLD` | 6 | Tree → List when bucket drops to 6 nodes |
| `MIN_TREEIFY_CAPACITY` | 64 | Won't treeify if total capacity < 64 (resizes instead) |

**Why not treeify at smaller sizes?** Red-Black TreeNodes use about **2x memory** of regular Nodes. For small lists (< 8), linear search on a linked list is fast enough that the overhead of maintaining a tree isn't worth it.

**Why is the threshold 8?** Under random hashCodes, the probability of 8+ items in one bucket follows a Poisson distribution and is approximately 0.00000006 (6 in 100 million). So treeification should essentially never happen with good hashCode implementations. It's a safety net for pathological cases.

### 4.7 The `get()` Flow — Step by Step

When you call `map.get("patient001")`:

```
Step 1: Calculate hash = hash("patient001")
Step 2: Calculate index = hash & (capacity - 1)
Step 3: Go to table[index]
   ┌── Bucket is null → return null (key not found)
   │
   └── Bucket has nodes:
       ├── Check first node:
       │   if (first.hash == hash && 
       │       (first.key == key || key.equals(first.key)))
       │       → FOUND! Return first.value
       │
       ├── Is it a TreeNode?
       │   → Search Red-Black Tree: O(log n)
       │
       └── Is it a linked list?
           → Traverse list, check each node with equals(): O(n)
           → Found? Return value. Not found? Return null.
```

### 4.8 Capacity, Load Factor & Rehashing

**Default values**:
- Initial Capacity = **16** (always power of 2)
- Load Factor = **0.75** (75%)
- Threshold = Capacity × Load Factor = 16 × 0.75 = **12**

**What happens when size > threshold** (rehashing):
1. Create a **new array** with **double** the capacity (16 → 32)
2. **Rehash** all existing entries into the new array
3. Since capacity changed, `index = hash & (newCapacity - 1)` gives new positions

**Java 8 Rehashing Optimization**:
```
Old capacity = 16 (binary: 10000)
New capacity = 32 (binary: 100000)

For each node, check: hash & oldCapacity
  If == 0 → stays at same index
  If != 0 → moves to index + oldCapacity

This avoids recalculating the full hash! Just check one extra bit.
```

**Choosing the right load factor**:

| Load Factor | Effect |
|-------------|--------|
| **0.75** (default) | Good balance of time and space |
| **Lower (e.g., 0.5)** | More empty buckets → fewer collisions → faster, BUT wastes memory |
| **Higher (e.g., 1.0)** | More entries before resize → saves memory, BUT more collisions → slower |

> [!TIP]
> **From Your Project**: If you know the map will hold ~1000 entries, pre-size it:
> ```java
> // capacity = expectedEntries / loadFactor + 1
> Map<String, Patient> map = new HashMap<>((int)(1000 / 0.75f) + 1);
> ```
> In your Healthcare project, pre-sizing the patient cache map prevents multiple expensive rehash operations during batch data loading.

### 4.9 Null Key Handling

HashMap allows **exactly one null key**. It is always stored in **Bucket 0** because `hash(null)` returns `0`.

```java
Map<String, String> map = new HashMap<>();
map.put(null, "No Key");       // ✅ Allowed — goes to bucket 0
map.put(null, "Updated");      // ✅ Updates the null key's value
map.get(null);                 // "Updated"
map.put("key1", null);         // ✅ Null VALUE is also allowed
map.put("key2", null);         // ✅ Multiple null values
```

### 4.10 HashMap vs Hashtable

| Feature | HashMap | Hashtable |
|---------|---------|-----------|
| **Thread-safe?** | ❌ No | ✅ Yes (every method `synchronized`) |
| **Null keys** | ✅ One null key allowed | ❌ NullPointerException |
| **Null values** | ✅ Multiple null values | ❌ NullPointerException |
| **Performance** | ✅ Fast (no locking) | ❌ Slow (locks on every operation) |
| **Iteration** | Fail-fast `Iterator` | Fail-fast `Iterator`, also has legacy `Enumeration` |
| **Introduced** | Java 1.2 (Collections Framework) | Java 1.0 (Legacy) |
| **Use instead** | `HashMap` + `ConcurrentHashMap` | Never use `Hashtable` |

---

### 4.11 HashMap in Java 7 vs Java 8 — and the Infamous Resize Infinite Loop

The Java 7 → 8 rewrite is a favourite "do you really understand HashMap?" question, because the *reason* for the change is a genuine concurrency bug.

| Aspect | Java 7 | Java 8 |
|--------|--------|--------|
| Bucket structure | Linked list only | Linked list → **red-black tree** at ≥8 entries |
| Worst-case `get()` | **O(n)** | **O(log n)** |
| Insertion into a bucket | **Head insertion** | **Tail insertion** |
| Hash function | Four shifts and XORs | One XOR: `h ^ (h >>> 16)` |
| Resize behaviour | Rehashes and **reverses** each chain | Splits each chain into lo/hi, **preserving order** |
| Node class | `Entry<K,V>` | `Node<K,V>` (+ `TreeNode<K,V>`) |

#### The Java 7 Infinite Loop

Java 7 inserted new entries at the **head** of each bucket's list. During a concurrent resize, two threads transferring the same chain could reverse it into a **cycle**:

```
Thread A and Thread B both trigger resize() on the same HashMap.

Before:   bucket[1] →  A → B → null

Thread A gets suspended mid-transfer, having moved A.
Thread B completes the whole transfer. Head insertion REVERSES the chain:
          newBucket[1] →  B → A → null

Thread A resumes with its stale local pointers (e = A, next = B)
and re-links using its old view:
          A.next = B      (from its saved local state)
          B.next = A      (B was already moved and pointed at A)

Result:   A ⇄ B      ← a CYCLE

Any later get() that lands in this bucket spins forever:
          while (e != null) { e = e.next; }   ← never terminates
          CPU pegged at 100%, thread never returns.
```

> [!CAUTION]
> **This is a real production outage pattern, not a textbook curiosity.** It manifests as a thread stuck at 100% CPU inside `HashMap.get()`, with no exception and no log line — the classic symptom of an unsynchronized `HashMap` shared across threads. Java 8's tail insertion plus lo/hi chain splitting removes the cycle, **but a `HashMap` is still not thread-safe**: you can still lose updates and see a corrupted `size`. The fix has always been `ConcurrentHashMap`, never "upgrade to Java 8".

#### Java 8's Resize Trick — Why It Is Elegant

Because capacity is always a power of two and doubles on resize, an entry's new index is either the same or `oldIndex + oldCapacity`, decided by **one bit**:

```
oldCapacity = 16 (binary 10000),  newCapacity = 32

index = hash & (capacity - 1)

  hash = ...0 1010    &  01111  =  1010 = 10
  hash = ...1 1010    &  01111  =  1010 = 10     ← same old index

After resize (mask 11111), the bit that used to be masked off now matters:

  hash = ...0 1010    &  11111  =  01010 = 10          → stays at index 10   (lo list)
  hash = ...1 1010    &  11111  =  11010 = 26 = 10+16  → moves to index 26   (hi list)

So:  (hash & oldCapacity) == 0  →  stays        }  No rehashing needed —
     (hash & oldCapacity) != 0  →  moves by 16  }  just one bit test per entry.
```

> [!IMPORTANT]
> **This is why HashMap's capacity is always a power of two.** It lets the JVM replace an expensive modulo (`hash % capacity`) with a single bitwise AND (`hash & (capacity - 1)`), and it makes resizing a one-bit decision per entry rather than a full rehash. If you pass `new HashMap<>(20)`, the constructor silently rounds up to 32 via `tableSizeFor()`. Explaining *both* consequences of the power-of-two rule is what makes this answer stand out.

---

### 4.12 The Java 8 `Map` Default Methods — Write Less, Get It Right

These eight methods replace the null-checking boilerplate that dominates pre-Java-8 map code. They come up constantly in code reviews and in interviews.

| Method | Purpose | Returns |
|--------|---------|---------|
| `getOrDefault(k, def)` | Value, or a default if absent | The value or `def` |
| `putIfAbsent(k, v)` | Insert only if the key is absent or maps to null | The **previous** value, or `null` |
| `computeIfAbsent(k, fn)` | Compute and insert only if absent | The current (possibly new) value |
| `computeIfPresent(k, fn)` | Recompute only if present | The new value, or `null` if removed |
| `compute(k, fn)` | Recompute unconditionally | The new value |
| `merge(k, v, fn)` | Insert `v`, or combine with the existing value | The new value |
| `forEach(BiConsumer)` | Iterate key and value | `void` |
| `replaceAll(BiFunction)` | Transform every value in place | `void` |

#### The Two That Matter Most

```java
// ── computeIfAbsent: the multimap idiom ──────────────────────────────────
Map<String, List<Patient>> byWard = new HashMap<>();

// ❌ Before Java 8 — four lines, and easy to get wrong
List<Patient> list = byWard.get(ward);
if (list == null) {
    list = new ArrayList<>();
    byWard.put(ward, list);
}
list.add(patient);

// ✅ Java 8 — one line, atomic in ConcurrentHashMap
byWard.computeIfAbsent(ward, k -> new ArrayList<>()).add(patient);
```

```java
// ── merge: the counter idiom ─────────────────────────────────────────────
Map<String, Integer> visitCount = new HashMap<>();

// ❌ Before
Integer c = visitCount.get(dept);
visitCount.put(dept, c == null ? 1 : c + 1);

// ✅ After — "put 1, or if present, apply the function to (old, 1)"
visitCount.merge(dept, 1, Integer::sum);
```

```java
// ── getOrDefault: no more null checks on read ────────────────────────────
int count = visitCount.getOrDefault(dept, 0);       // never null, never an NPE on unboxing
```

#### Full Behaviour Reference

```java
Map<String, Integer> m = new HashMap<>();
m.put("a", 1);

m.putIfAbsent("a", 99);        // no change — returns 1  (the EXISTING value)
m.putIfAbsent("b", 2);         // inserts    — returns null

m.computeIfAbsent("c", k -> 3);       // inserts 3, returns 3
m.computeIfAbsent("a", k -> 99);      // "a" present → function NOT called, returns 1

m.computeIfPresent("a", (k, v) -> v * 10);   // a → 10
m.computeIfPresent("z", (k, v) -> v * 10);   // absent → no-op, returns null

m.compute("a", (k, v) -> v == null ? 1 : v + 1);   // works whether present or not

m.merge("a", 5, Integer::sum);        // a = 11 + 5 = 16
m.merge("new", 5, Integer::sum);      // absent → just puts 5 (function NOT called)

m.replaceAll((k, v) -> v * 2);        // double every value in place
```

> [!CAUTION]
> **Returning `null` from a compute/merge function REMOVES the entry.**
> ```java
> m.merge("a", 1, (old, val) -> old + val > 10 ? null : old + val);   // may DELETE "a"
> m.compute("b", (k, v) -> null);                                     // removes "b"
> ```
> This is deliberate and documented, but it surprises people. It is also genuinely useful — a decrement-and-remove counter is one line.

> [!CAUTION]
> **Never mutate the map inside a `computeIfAbsent` function.** The map is in an inconsistent state during the call; recursive modification can throw `ConcurrentModificationException` or, on `ConcurrentHashMap`, **deadlock permanently** because the bin lock is already held. Compute the value from the key alone.

> [!TIP]
> **From Your Project**: In the Healthcare batch that groups admissions by department, `computeIfAbsent(deptId, k -> new ArrayList<>()).add(admission)` replaced a null-check block and removed a real bug — the original code had the `put` inside an `if` that a later edit made unreachable for one branch. When the interviewer asks "what Java 8 features do you use daily?", the map default methods are a better answer than streams, because far fewer candidates mention them.

> [!IMPORTANT]
> **On `ConcurrentHashMap`, these methods are atomic.** `chm.computeIfAbsent(k, fn)` performs the check-and-insert under the bin lock, so two threads cannot both create the value. The plain `get()`-check-`put()` sequence is **not** atomic even on a `ConcurrentHashMap` — each call is individually safe, the combination is not. That distinction is a Day 5 and Day 7 topic, and it is one of the most valuable things to be precise about.

---

### 4.13 Red-Black Trees — Why Treeified Bins and `TreeMap` Use Them

You have now met red-black trees twice: as the treeified HashMap bin, and as `TreeMap`/`TreeSet`'s backbone. You do not need to implement one, but you should be able to say what they guarantee and why.

#### The Problem They Solve

```
A plain Binary Search Tree degrades when input arrives in order:

  insert 10, 20, 30, 40, 50  (already sorted)

        10
          \
           20
             \
              30            ← this is just a LINKED LIST
                \             search = O(n), not O(log n)
                 40
                   \
                    50
```

A **self-balancing** tree restructures after each insert/delete so the height stays O(log n) regardless of input order.

#### The Five Rules

```
1. Every node is either RED or BLACK.
2. The root is BLACK.
3. Every leaf (the NIL sentinel) is BLACK.
4. A RED node's children are both BLACK.      ← no two reds in a row
5. Every path from a node to its descendant leaves
   contains the SAME number of BLACK nodes.   ← the "black height" invariant

Consequence: the longest path is at most TWICE the shortest.
             ⟹ height ≤ 2·log₂(n+1)  ⟹  O(log n) guaranteed.
```

```
        20 (B)
       /      \
   10 (R)     30 (R)
   /   \      /    \
 5(B) 15(B) 25(B) 40(B)

Rule 4 holds: no red node has a red child.
Rule 5 holds: every root-to-leaf path passes through exactly 2 black nodes.
```

Balance is restored by **rotations** (a local restructuring of three nodes) and **recolouring**:

```
   Left rotation about X:

      X                 Y
     / \               / \
    a   Y     ──►     X   c
       / \           / \
      b   c         a   b

   O(1) work; the in-order traversal is unchanged, so the BST property survives.
```

#### Red-Black vs AVL — The Comparison Interviewers Want

| | Red-Black Tree | AVL Tree |
|---|---|---|
| **Balance strictness** | Loose — height ≤ 2·log n | Strict — height ≤ 1.44·log n |
| **Lookup** | O(log n), slightly slower | O(log n), slightly faster |
| **Insert/delete** | Fewer rotations — faster | More rotations — slower |
| **Best for** | Write-heavy workloads | Read-heavy workloads |
| **Used by Java in** | `TreeMap`, `TreeSet`, treeified `HashMap` bins | Not used in the JDK |

> [!IMPORTANT]
> **Why did the JDK choose red-black over AVL?** Because maps are typically written as much as they are read, and red-black trees need at most **3 rotations** to rebalance after an insert or delete, while AVL may need O(log n). The JDK trades a slightly taller tree for markedly cheaper mutation. That trade-off, stated in one sentence, is the complete answer.

#### Back to HashMap

```java
static final int TREEIFY_THRESHOLD   = 8;    // bin length at which we convert to a tree
static final int UNTREEIFY_THRESHOLD = 6;    // bin length at which we convert back
static final int MIN_TREEIFY_CAPACITY = 64;  // below this, RESIZE instead of treeifying
```

> [!IMPORTANT]
> **Three details that separate a good answer from a complete one:**
> 1. **Why 8?** Under a well-distributed hash, the probability of a bin reaching 8 entries is about 1 in 10 million (Poisson distribution, λ = 0.5 — the figure is in the HashMap source comments). Treeification is therefore a defence against hostile or broken hash functions, not a normal-path optimisation.
> 2. **Why does untreeify use 6, not 8?** The gap prevents *thrashing* — a bin oscillating around a single threshold would convert back and forth on every insert and removal.
> 3. **Why `MIN_TREEIFY_CAPACITY = 64`?** In a small table, a long bin usually means the table is too small, not that the hashes are bad. Resizing is cheaper and fixes the real cause. So a bin of 8 in a 16-slot table triggers a **resize**, not a treeification.

> [!NOTE]
> **Treeified bins need an ordering.** If the keys implement `Comparable`, HashMap uses `compareTo`. If not, it falls back to comparing class names and then identity hash codes — a deterministic but arbitrary tiebreak. This is why a class with a terrible `hashCode()` *and* no `Comparable` implementation still works, just without the full benefit of the tree.

---

### 4.14 Sizing a `HashMap` Correctly — The Off-By-Load-Factor Trap

```java
// ❌ Looks right, still resizes
Map<String, Patient> m = new HashMap<>(100);   // capacity rounds to 128
// threshold = 128 × 0.75 = 96  →  the 97th put triggers a resize to 256
```

The initial-capacity argument is the **table size**, not the number of entries you can hold. Resizing kicks in at `capacity × loadFactor`.

```
Required capacity = expectedEntries / loadFactor + 1
                  = 100 / 0.75 + 1
                  = 134.33  →  tableSizeFor() rounds up to 256
```

```java
// ✅ Explicit and correct
Map<String, Patient> m = new HashMap<>((int) (100 / 0.75f) + 1);

// ✅ Java 19+ — does the arithmetic for you
Map<String, Patient> m = HashMap.newHashMap(100);
```

| Expected entries | Naive `new HashMap<>(n)` | Resizes? | Correct argument |
|-----------------|-------------------------|----------|------------------|
| 10 | 16 | ✅ at 13 | 16 (`10/0.75+1 = 14` → 16) |
| 100 | 128 | ✅ at 97 | 256 (`134` → 256) |
| 1,000 | 1,024 | ✅ at 769 | 2,048 (`1,334` → 2,048) |

> [!IMPORTANT]
> **Each resize rehashes every entry and reallocates the table** — O(n) work plus garbage. A map that grows from 16 to 2,048 resizes seven times, touching every entry each time. For a map you build once and read many times (a lookup table loaded at startup, a grouping over a known result set), sizing it upfront is free performance. For small maps it genuinely does not matter — do not clutter code with capacity arguments for a five-entry map.

> [!TIP]
> **From Your Project**: In the Supply Chain report builder, the department lookup map is populated from a query whose row count you already know. `new HashMap<>((int)(rows.size() / 0.75f) + 1)` eliminated every resize on a map of about 40,000 entries. It is the map equivalent of `new ArrayList<>(expectedSize)` — Mistake 4, applied to the other side of the framework.

---

## 5. Fail-Fast vs Fail-Safe Iterators

| Feature | Fail-Fast | Fail-Safe |
|---------|-----------|-----------|
| **Behavior** | Throws `ConcurrentModificationException` if collection is modified during iteration | Does NOT throw — iterates a snapshot (`CopyOnWriteArrayList`) or tolerates changes on the live data (`ConcurrentHashMap`) |
| **How detected** | Uses `modCount` — checked on every `next()` call | No `modCount` check |
| **Collections** | `ArrayList`, `HashSet`, `HashMap`, `LinkedList` | `CopyOnWriteArrayList`, `ConcurrentHashMap` |
| **Performance** | No extra memory | `CopyOnWriteArrayList` copies the array on every write; `ConcurrentHashMap` makes no copy |

```java
// Fail-Fast example:
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
for (String s : list) {
    if (s.equals("B")) {
        list.remove(s);    // 💥 ConcurrentModificationException!
    }
}

// Fail-Safe example:
List<String> list = new CopyOnWriteArrayList<>(Arrays.asList("A", "B", "C"));
for (String s : list) {
    if (s.equals("B")) {
        list.remove(s);    // ✅ No exception — iterates over snapshot
    }
}
```

**How fail-fast works internally**:
```java
// ArrayList maintains a modCount field
transient int modCount;    // Incremented on every structural modification (add/remove)

// Iterator stores expectedModCount at creation:
int expectedModCount = modCount;

// On every next() call:
if (modCount != expectedModCount)
    throw new ConcurrentModificationException();
```

---

## 5.5 Immutable, Unmodifiable & Synchronized Collections

"Unmodifiable" and "immutable" are not the same thing, and the difference is a reliable interview question.

### 5.5.1 The Three Kinds of "Read-Only"

| Creation | Modifiable through this reference? | Can the underlying data change? | Allows `null`? |
|----------|-----------------------------------|--------------------------------|----------------|
| `Arrays.asList(a, b)` | ⚠️ `set()` yes, `add`/`remove` **no** | ✅ writes through to the array | ✅ |
| `Collections.unmodifiableList(list)` | ❌ No | ✅ **Yes** — it is a live view | ✅ |
| `List.of(a, b)` (Java 9) | ❌ No | ❌ No — truly immutable | ❌ **NPE** |
| `List.copyOf(list)` (Java 10) | ❌ No | ❌ No — copies first | ❌ |

```java
// 1️⃣ Arrays.asList — a FIXED-SIZE VIEW over the array
String[] arr = {"A", "B", "C"};
List<String> view = Arrays.asList(arr);
view.set(0, "Z");            // ✅ allowed — and arr[0] is now "Z" too!
view.add("D");               // ❌ UnsupportedOperationException — size is fixed
System.out.println(arr[0]);  // Z    ← the array was modified through the list

// 2️⃣ Collections.unmodifiableList — a READ-ONLY WRAPPER, not a copy
List<String> mutable = new ArrayList<>(List.of("A", "B"));
List<String> ro = Collections.unmodifiableList(mutable);
ro.add("C");                 // ❌ UnsupportedOperationException
mutable.add("C");            // ✅ allowed — and ro now shows [A, B, C]!
System.out.println(ro);      // [A, B, C]   ⚠️ the "unmodifiable" list changed

// 3️⃣ List.of — genuinely immutable, defensive copy taken
List<String> immutable = List.of("A", "B");
immutable.add("C");          // ❌ UnsupportedOperationException
// nothing can change it, ever
```

> [!CAUTION]
> **`Collections.unmodifiableList()` gives you an unmodifiable *view*, not an immutable *collection*.** Anyone holding the original reference can still change what your "read-only" list shows. To return a genuinely safe copy from a getter, use `List.copyOf(internal)` (Java 10+) or `Collections.unmodifiableList(new ArrayList<>(internal))` on Java 8.

> [!CAUTION]
> **`List.of()` rejects `null` — including in `contains()`.**
> ```java
> List.of("a", null);            // ❌ NullPointerException at creation
> List.of("a").contains(null);   // ❌ NullPointerException — not just false!
> Map.of("k", null);             // ❌ NullPointerException
> ```
> `Arrays.asList("a", null)` and `new ArrayList<>()` both accept nulls happily. Swapping one for the other during a refactor is a real source of surprise NPEs.

### 5.5.2 The Java 9 Factory Methods

```java
List<String>          l = List.of("A", "B", "C");
Set<String>           s = Set.of("A", "B");                  // duplicates → IllegalArgumentException
Map<String, Integer>  m = Map.of("a", 1, "b", 2);            // up to 10 pairs
Map<String, Integer>  big = Map.ofEntries(                   // unlimited
        Map.entry("a", 1),
        Map.entry("b", 2));

List<String>  copy  = List.copyOf(existingList);             // Java 10 — immutable copy
Set<String>   scopy = Set.copyOf(existingSet);
Map<String,Integer> mcopy = Map.copyOf(existingMap);
```

| Gotcha | Detail |
|--------|--------|
| `Set.of("a", "a")` | ❌ `IllegalArgumentException: duplicate element` — unlike `new HashSet<>()`, which silently dedupes |
| `Map.of` iteration order | **Randomized per JVM run** on purpose, so you cannot depend on it |
| No nulls anywhere | Keys, values and elements must all be non-null |
| `List.copyOf(x)` when `x` is already immutable | Returns `x` itself — no wasted copy |

### 5.5.3 Defensive Copies — The Practical Application

```java
// ❌ Leaks internal state — the caller can mutate your object's innards
public class Ward {
    private final List<Patient> patients = new ArrayList<>();
    public List<Patient> getPatients() { return patients; }   // caller can .clear() it!
}

// ✅ Return an immutable copy
public List<Patient> getPatients() { return List.copyOf(patients); }

// ✅ And copy on the way IN as well
public Ward(List<Patient> initial) {
    this.patients = new ArrayList<>(initial);   // caller's later edits don't affect us
}
```

> [!IMPORTANT]
> **A `final` collection field is not an immutable collection.** `private final List<Patient> patients` means the *reference* cannot be reassigned; the list's contents remain fully mutable. This is the collections version of the `final` reference trap from Day 1, and it is the reason "make the class immutable" requires defensive copies on both the constructor and the getters.

### 5.5.4 Synchronized Wrappers — and Why They Are Not Enough

```java
List<String> syncList = Collections.synchronizedList(new ArrayList<>());
Map<String, String> syncMap = Collections.synchronizedMap(new HashMap<>());
Set<String> syncSet = Collections.synchronizedSet(new HashSet<>());
```

Each method is wrapped in `synchronized`, so individual calls are atomic. **Compound operations are not:**

```java
// ❌ STILL A RACE — two atomic calls do not make an atomic sequence
if (!syncList.contains(item)) {     // thread A checks…
    syncList.add(item);             // …thread B adds between the two calls
}

// ❌ Iteration is NOT synchronized — throws ConcurrentModificationException
for (String s : syncList) { … }

// ✅ You must lock manually for compound operations and iteration
synchronized (syncList) {
    if (!syncList.contains(item)) syncList.add(item);
}
synchronized (syncList) {
    for (String s : syncList) { … }
}
```

| | `Collections.synchronizedMap` | `ConcurrentHashMap` |
|---|---|---|
| **Locking granularity** | One lock for the **whole map** | Per-bin (Java 8: CAS + `synchronized` on the head node) |
| **Concurrent reads** | Blocked by any write | ✅ Never block |
| **Iteration** | Must be manually synchronized | Weakly consistent — safe, no `CME` |
| **Compound atomicity** | ❌ Manual | ✅ `putIfAbsent`, `computeIfAbsent`, `merge` |
| **Throughput under contention** | Poor | Excellent |

> [!TIP]
> **The synchronized wrappers are legacy.** They exist for Java 1.2 compatibility. For new code, reach for `ConcurrentHashMap` or `CopyOnWriteArrayList` — you get finer-grained locking *and* atomic compound operations. The only honest reason to name `Collections.synchronizedList` in an interview is to explain why you would **not** use it. Day 5 and Day 7 go into `ConcurrentHashMap`'s internals.

---

## 6. Comparable vs Comparator

| Feature | Comparable | Comparator |
|---------|-----------|------------|
| **Package** | `java.lang` | `java.util` |
| **Method** | `compareTo(T o)` — single method | `compare(T o1, T o2)` — single method |
| **Sorting** | Defines **natural ordering** (ONE way) | Defines **custom ordering** (MULTIPLE ways) |
| **Modifies class?** | ✅ Yes — class must implement it | ❌ No — external, separate class/lambda |
| **Usage** | `Collections.sort(list)` — no comparator needed | `Collections.sort(list, comparator)` |
| **Multiple orderings?** | ❌ Only one natural order | ✅ Multiple comparators for different orderings |

```java
// Comparable — built into the class (natural order)
public class Patient implements Comparable<Patient> {
    private String name;
    private int age;
    
    @Override
    public int compareTo(Patient other) {
        return this.name.compareTo(other.name);   // Natural order: by name
    }
}
// Usage:
Collections.sort(patients);   // Sorts by name automatically

// Comparator — external, multiple strategies
Comparator<Patient> byAge = Comparator.comparingInt(Patient::getAge);
Comparator<Patient> byNameDesc = Comparator.comparing(Patient::getName).reversed();
Comparator<Patient> byAgeThenName = Comparator.comparingInt(Patient::getAge)
                                              .thenComparing(Patient::getName);

patients.sort(byAge);            // Sort by age
patients.sort(byNameDesc);       // Sort by name descending
patients.sort(byAgeThenName);    // Sort by age, then by name within same age
```

**compareTo() return value**:
```
negative → this < other   (this comes BEFORE other)
zero     → this == other  (same position)
positive → this > other   (this comes AFTER other)

// Memory trick: Think of it as (this - other):
// 5.compareTo(10) → 5 - 10 = -5 (negative) → 5 comes BEFORE 10
```

> [!TIP]
> **From Your Project**: In the Healthcare project, `Patient` could implement `Comparable<Patient>` with natural ordering by `patientId`. For different views, you'd use separate `Comparator` objects:
> ```java
> patients.sort(Comparator.comparing(Patient::getAdmissionDate).reversed()); // Latest first
> patients.sort(Comparator.comparing(Patient::getSeverity).reversed()
>     .thenComparing(Patient::getName)); // Highest severity first, then alphabetical
> ```

---

## 6.5 Sorting Deep Dive — Algorithms, Chaining & the Contract Error

### 6.5.1 Which Algorithm Does Java Actually Use?

| Call | Algorithm | Stable? | Complexity | Why |
|------|-----------|---------|-----------|-----|
| `Arrays.sort(int[])` — **primitives** | Dual-Pivot Quicksort | ❌ No | O(n log n) avg | Primitives have no identity, so stability is meaningless; quicksort is cache-friendly and allocation-free |
| `Arrays.sort(Object[])` — **objects** | **TimSort** (merge sort variant) | ✅ **Yes** | O(n log n) worst | Objects have identity — reordering equal elements is observable, so stability matters |
| `Collections.sort(list)` | Delegates to `list.sort()` → TimSort | ✅ Yes | O(n log n) | Same as above |
| `list.sort(cmp)` (Java 8) | TimSort | ✅ Yes | O(n log n) | The modern entry point |
| `stream.sorted()` | TimSort | ✅ Yes | O(n log n) | Day 8 |

> [!IMPORTANT]
> **"Why two different algorithms?" is the follow-up.** Stability means equal elements keep their original relative order. For `int[]` that is unobservable — one `5` is indistinguishable from another. For objects it is critical: sorting patients by ward and *then* by admission date only works if the second sort preserves the first's ordering among ties. TimSort is stable and adaptive (it detects already-sorted runs and approaches O(n) on nearly-sorted data), at the cost of O(n) extra memory. Quicksort is in-place but unstable.

### 6.5.2 Comparator Chaining — The Java 8 Toolkit

```java
List<Patient> patients = new ArrayList<>(...);

// Single field, ascending
patients.sort(Comparator.comparing(Patient::getName));

// Descending
patients.sort(Comparator.comparing(Patient::getName).reversed());

// Multi-level: ward, then admission date descending, then name
patients.sort(Comparator.comparing(Patient::getWard)
                        .thenComparing(Patient::getAdmissionDate,
                                       Comparator.reverseOrder())
                        .thenComparing(Patient::getName));

// Primitive-specialised — avoids boxing on every comparison
patients.sort(Comparator.comparingInt(Patient::getAge));

// Null-safe: nulls first, non-nulls compared by name
patients.sort(Comparator.nullsFirst(Comparator.comparing(Patient::getName)));

// Null-safe on the FIELD rather than the element
patients.sort(Comparator.comparing(Patient::getDischargeDate,
                                   Comparator.nullsLast(Comparator.naturalOrder())));
```

| Factory / Method | Purpose |
|-----------------|---------|
| `Comparator.comparing(fn)` | Sort by an extracted key |
| `comparingInt` / `comparingLong` / `comparingDouble` | Same, without boxing |
| `thenComparing(...)` | Tie-breaker — chainable indefinitely |
| `reversed()` | Invert the **whole** chain built so far |
| `Comparator.naturalOrder()` / `reverseOrder()` | For elements that are already `Comparable` |
| `nullsFirst(cmp)` / `nullsLast(cmp)` | Handle null elements or null keys |

> [!CAUTION]
> **`reversed()` inverts everything before it, not just the last clause.**
> ```java
> // Reverses BOTH ward and name:
> comparing(Patient::getWard).thenComparing(Patient::getName).reversed()
>
> // Reverses ONLY the name:
> comparing(Patient::getWard).thenComparing(Patient::getName, reverseOrder())
> ```
> Getting this wrong produces a sort order that looks almost right, which is the worst kind of bug.

### 6.5.3 `Comparable` vs `Comparator` — The Comparison Table

| | `Comparable<T>` | `Comparator<T>` |
|---|---|---|
| **Package** | `java.lang` | `java.util` |
| **Method** | `int compareTo(T o)` — 1 argument | `int compare(T a, T b)` — 2 arguments |
| **Implemented by** | The class being sorted | A separate class/lambda |
| **How many orderings** | One — the *natural* order | Unlimited |
| **Modifies the class?** | ✅ Yes, you must edit it | ❌ No — works on classes you don't own |
| **Used by** | `Collections.sort(list)`, `TreeSet`, `TreeMap` | `Collections.sort(list, cmp)`, `TreeSet(cmp)` |
| **Typical use** | The one obvious order (e.g. `String` alphabetical) | Per-screen / per-report orderings |

```java
// Comparable — baked into the class, one natural order
public class Patient implements Comparable<Patient> {
    @Override
    public int compareTo(Patient other) {
        return this.id.compareTo(other.id);       // natural order = by ID
    }
}

// Comparator — as many orderings as you need, none touching Patient
Comparator<Patient> BY_AGE  = Comparator.comparingInt(Patient::getAge);
Comparator<Patient> BY_WARD = Comparator.comparing(Patient::getWard);
```

> [!CAUTION]
> **Never implement `compareTo` as `return this.age - other.age`.** It overflows: if `age` is `Integer.MIN_VALUE` and `other.age` is positive, the subtraction wraps to a positive number and the ordering inverts. Use `Integer.compare(this.age, other.age)`. The subtraction idiom is safe only when both values are known-small and non-negative — and "known" rarely survives a refactor.

### 6.5.4 "Comparison method violates its general contract!"

```java
// ❌ Inconsistent comparator — TimSort will detect this and throw
Comparator<Patient> broken = (a, b) -> {
    if (a.getAge() > b.getAge()) return 1;
    if (a.getAge() < b.getAge()) return -1;
    return 1;                       // ❗ equal elements return 1, not 0
};
list.sort(broken);   // IllegalArgumentException: Comparison method violates its general contract!
```

A valid comparator must satisfy three properties:

```
1. ANTISYMMETRY   sgn(compare(a,b)) == -sgn(compare(b,a))       for all a, b
2. TRANSITIVITY   compare(a,b) > 0 && compare(b,c) > 0
                     ⟹ compare(a,c) > 0
3. CONSISTENCY    compare(a,b) == 0  ⟹  sgn(compare(a,x)) == sgn(compare(b,x))  for all x
```

| Common cause | Fix |
|--------------|-----|
| Returning `1` (or `-1`) for equal elements | Return `0` |
| Subtraction that overflows | `Integer.compare(a, b)` |
| Comparing on a **mutable** field that changes mid-sort | Sort on a stable snapshot |
| `Double` comparison with `NaN` | `Double.compare(a, b)` |
| A comparator that consults external state | Make it pure |

> [!NOTE]
> **TimSort is the reason you see this exception at all.** The older merge sort tolerated a broken comparator and silently produced a wrong order. TimSort's run-merging logic depends on the contract, detects the violation, and fails loudly. A confusing error message is strictly better than silently wrong data — worth saying, because it reframes the exception as a feature.

> [!TIP]
> **From Your Project**: The Healthcare patient list supports sorting by name, admission date and ward from the UI. Holding those as three `static final Comparator<Patient>` constants and selecting one by the request's `sortBy` parameter is cleaner than three `if` branches, and it maps directly onto Spring Data's `Sort` object — `PageRequest.of(page, size, Sort.by("admissionDate").descending())` pushes the same ordering down into SQL, which is faster still because the database can use an index.

---

## 6.6 The `Collections` and `Arrays` Utility Classes

### 6.6.1 `java.util.Collections` — The Methods Worth Knowing

```java
List<Integer> nums = new ArrayList<>(List.of(5, 3, 9, 1, 3));

// ── Ordering ──────────────────────────────────────────────
Collections.sort(nums);                      // [1, 3, 3, 5, 9] — natural order
Collections.sort(nums, Comparator.reverseOrder());
Collections.reverse(nums);                   // reverses in place
Collections.shuffle(nums);                   // random permutation
Collections.shuffle(nums, new Random(42));   // reproducible — good for tests
Collections.swap(nums, 0, 4);
Collections.rotate(nums, 2);                 // shift right by 2, wrapping

// ── Searching & aggregating ───────────────────────────────
Collections.max(nums);                       // 9
Collections.min(nums);                       // 1
Collections.max(nums, comparator);           // with a custom order
Collections.frequency(nums, 3);              // 2  — how many times 3 appears
Collections.binarySearch(nums, 5);           // ⚠️ list MUST already be sorted
Collections.disjoint(listA, listB);          // true if they share no elements
Collections.indexOfSubList(list, sub);

// ── Creating ──────────────────────────────────────────────
Collections.emptyList();                     // immutable empty list (no allocation)
Collections.singletonList("only");           // immutable 1-element list
Collections.singletonMap("k", "v");
Collections.nCopies(3, "x");                 // [x, x, x] — immutable
Collections.fill(nums, 0);                   // overwrite every element in place
Collections.addAll(list, "a", "b", "c");     // varargs bulk add

// ── Wrapping ──────────────────────────────────────────────
Collections.unmodifiableList(list);          // read-only VIEW (see §5.5)
Collections.synchronizedList(list);          // thread-safe wrapper
Collections.checkedList(list, String.class); // runtime type checking — catches raw-type abuse
```

> [!CAUTION]
> **`Collections.binarySearch()` on an unsorted list returns garbage, not an error.** It gives an arbitrary negative or wrong index with no warning. Also note the return convention: a non-negative result is the index; a negative result is `-(insertionPoint) - 1`, so `-5` means "not found, and it would belong at index 4". That encoding is a classic interview question.

> [!NOTE]
> **`Collections.emptyList()` vs `new ArrayList<>()`**: the former returns a shared immutable singleton — zero allocation, ideal for returning "no results" from a method. The latter allocates. Return `Collections.emptyList()` (or `List.of()`) rather than `null` from any method returning a collection: **never return null for a collection** is a rule worth stating explicitly, because it eliminates an entire class of NPE at the call site.

### 6.6.2 `java.util.Arrays` — The Methods Worth Knowing

```java
int[] a = {5, 3, 9, 1};

Arrays.sort(a);                          // in place → [1, 3, 5, 9]
Arrays.sort(a, 1, 3);                    // sort only the range [1, 3)
Arrays.binarySearch(a, 5);               // 2 — array must be sorted
Arrays.fill(a, 0);                       // [0, 0, 0, 0]
Arrays.copyOf(a, 6);                     // longer copy, padded with 0
Arrays.copyOfRange(a, 1, 3);             // elements 1..2
Arrays.equals(a, b);                     // element-wise, ONE level deep
Arrays.deepEquals(nested1, nested2);     // recursive — for arrays of arrays
Arrays.toString(a);                      // "[0, 0, 0, 0]"
Arrays.deepToString(matrix);             // "[[1, 2], [3, 4]]"
Arrays.asList("a", "b");                 // fixed-size List VIEW (see Mistake 3)
Arrays.stream(a);                        // IntStream — Day 8
Arrays.hashCode(a);                      // content-based hash
Arrays.setAll(a, i -> i * i);            // generate: [0, 1, 4, 9]
```

> [!CAUTION]
> **`array.toString()` prints `[I@1b6d3586`, not the contents.** Arrays do not override `toString()` — they inherit `Object`'s. Always use `Arrays.toString(a)` for a 1-D array and `Arrays.deepToString(a)` for nested ones. The same applies to `equals`: `a.equals(b)` on two arrays is reference comparison, so use `Arrays.equals(a, b)`.

| Comparison | 1-D array | Nested array |
|-----------|-----------|--------------|
| Printing | `Arrays.toString(a)` | `Arrays.deepToString(a)` |
| Equality | `Arrays.equals(a, b)` | `Arrays.deepEquals(a, b)` |
| Hash | `Arrays.hashCode(a)` | `Arrays.deepHashCode(a)` |

> [!TIP]
> **`Arrays.equals` on a nested array compares the inner arrays by reference**, so it returns `false` for two structurally identical 2-D arrays. That is precisely why the `deep*` family exists — a small but satisfying detail to have ready.

---

## 6.7 Scenario Workshop — Picking the Right Collection Under Pressure

Service-based interviews love the phrasing *"you have to store X and do Y — which collection and why?"* Here are six worked answers. The pattern in every one is the same: **name the access pattern, then name the collection, then justify with complexity.**

### Scenario 1 — Remove Duplicates While Keeping Order

> *"You receive a list of patient IDs that may contain duplicates. Return them de-duplicated, in the original order."*

```java
public List<String> dedupe(List<String> ids) {
    return new ArrayList<>(new LinkedHashSet<>(ids));    // O(n), order preserved
}
```
**Why**: `HashSet` would dedupe but scramble the order; `TreeSet` would sort it. `LinkedHashSet` gives O(1) `add`/`contains` *and* an insertion-ordered iterator — the only structure that satisfies both constraints in one pass.

### Scenario 2 — Find the Top 10 of a Million Records

> *"Return the 10 longest-staying patients from a million admissions."*

```java
public List<Patient> top10(List<Patient> all) {
    PriorityQueue<Patient> heap =
        new PriorityQueue<>(Comparator.comparingInt(Patient::getStayDays));  // MIN-heap
    for (Patient p : all) {
        heap.offer(p);
        if (heap.size() > 10) heap.poll();       // evict the smallest
    }
    return new ArrayList<>(heap);
}
```
**Why**: sorting the whole list is O(n log n) and needs all million in memory. A bounded **min-heap of size k** is O(n log k) — with k=10 that is effectively O(n) — and holds only 10 elements. The counter-intuitive part worth explaining: you use a **min**-heap to find the **maximums**, because the smallest of your current best 10 is the one to evict.

### Scenario 3 — First Non-Repeating Character

> *"Find the first character in a string that appears exactly once."*

```java
public Character firstUnique(String s) {
    Map<Character, Integer> counts = new LinkedHashMap<>();   // ⭐ insertion order
    for (char c : s.toCharArray()) counts.merge(c, 1, Integer::sum);
    return counts.entrySet().stream()
                 .filter(e -> e.getValue() == 1)
                 .map(Map.Entry::getKey)
                 .findFirst().orElse(null);
}
```
**Why**: `LinkedHashMap` is the whole trick. Two passes over an `O(1)` map beat the naive `O(n²)` nested loop, and insertion order means "first" is simply the first matching entry. With a plain `HashMap` you would have to re-scan the string.

### Scenario 4 — An LRU Cache

> *"Cache the 100 most recently used patient records, evicting the least recently used."*

```java
Map<String, Patient> cache = new LinkedHashMap<>(16, 0.75f, true) {  // ⭐ accessOrder = true
    @Override
    protected boolean removeEldestEntry(Map.Entry<String, Patient> eldest) {
        return size() > 100;
    }
};
```
**Why**: `LinkedHashMap`'s three-argument constructor switches from insertion order to **access order**, so every `get()` moves the entry to the end. Overriding `removeEldestEntry` gives eviction for free. This is a genuinely famous interview answer — Day 5 covers the mechanics in full.

### Scenario 5 — Check Membership Against a Large Fixed List

> *"Validate an incoming diagnosis code against 50,000 valid codes, on every request."*

```java
// ❌ O(n) per request — 50,000 String comparisons
private static final List<String> VALID = loadCodes();
boolean ok = VALID.contains(code);

// ✅ O(1) per request
private static final Set<String> VALID = Set.copyOf(loadCodes());
boolean ok = VALID.contains(code);
```
**Why**: `List.contains` is a linear scan; `Set.contains` is a single hash lookup. Loading once into a `static final` immutable `Set` pays the build cost at startup and makes every request constant-time. This is Mistake 6 stated as a design decision.

### Scenario 6 — Group Records by a Key

> *"Group a day's admissions by ward."*

```java
// Pre-Java 8
Map<String, List<Admission>> byWard = new HashMap<>();
for (Admission a : admissions) {
    byWard.computeIfAbsent(a.getWard(), k -> new ArrayList<>()).add(a);
}

// Java 8 streams — same result, declarative (Day 8)
Map<String, List<Admission>> byWard = admissions.stream()
        .collect(Collectors.groupingBy(Admission::getWard));

// Need the groups sorted by ward name?
Map<String, List<Admission>> sorted = admissions.stream()
        .collect(Collectors.groupingBy(Admission::getWard, TreeMap::new, Collectors.toList()));
```
**Why**: the multimap idiom. `computeIfAbsent` handles the "first element for this key" case in one line. The three-argument `groupingBy` is the answer to the inevitable follow-up "what if I need them sorted?" — you supply the map factory.

> [!TIP]
> **The answer template that works for all six**: *"The access pattern is <lookup by key / ordered iteration / always-take-the-minimum>. That makes <collection> the right choice because <operation> is <complexity> there, versus <complexity> with <the obvious wrong choice>."* Interviewers are grading the reasoning, not the name — a candidate who says "HashMap, because lookups are O(1) and I never need order" scores higher than one who just says "HashMap".

---

## 7. Common Mistakes & Anti-Patterns

### Mistake 1: Modifying Collection During Iteration (ConcurrentModificationException)

```java
// ❌ CRASH — modifying list inside for-each loop
List<String> names = new ArrayList<>(Arrays.asList("Alice", "Bob", "Charlie"));
for (String name : names) {
    if (name.startsWith("B")) {
        names.remove(name);    // 💥 ConcurrentModificationException!
    }
}

// ✅ CORRECT — Use Iterator.remove()
Iterator<String> it = names.iterator();
while (it.hasNext()) {
    if (it.next().startsWith("B")) {
        it.remove();    // Safe — Iterator knows about this removal
    }
}

// ✅ EVEN BETTER — Java 8
names.removeIf(name -> name.startsWith("B"));
```

### Mistake 2: Using Mutable Object as HashMap Key

```java
// ❌ DANGEROUS — Key's hash changes after insertion, key is "lost"
class Patient {
    String name;
    // hashCode() uses 'name' field
}

Patient p = new Patient("John");
Map<Patient, String> map = new HashMap<>();
map.put(p, "Admitted");

p.name = "Jonathan";      // 🔥 hashCode changes! key is now in wrong bucket
map.get(p);                // null! Can't find it — looks in wrong bucket
map.containsKey(p);        // false! The object is stuck in the old bucket forever

// ✅ CORRECT — Always use immutable objects as Map keys (String, Integer, Long)
```

### Mistake 3: The Arrays.asList() Trap

```java
// ❌ TRAP 1 — Fixed-size list, can't add/remove
List<String> list = Arrays.asList("A", "B", "C");
list.add("D");      // 💥 UnsupportedOperationException!
list.remove(0);     // 💥 UnsupportedOperationException!
list.set(0, "Z");   // ✅ This works! (Modifies original array too)

// ❌ TRAP 2 — Autoboxing confusion with primitives
int[] arr = {1, 2, 3};
List<int[]> list = Arrays.asList(arr);   // Creates List of ONE element (the array)!
System.out.println(list.size());          // 1, not 3!

// ✅ CORRECT — wrap in a mutable list
List<String> mutable = new ArrayList<>(Arrays.asList("A", "B", "C"));
mutable.add("D");   // ✅ Works!

// ✅ CORRECT — use Integer[] for autoboxing
Integer[] arr = {1, 2, 3};
List<Integer> list = Arrays.asList(arr);  // Size is 3 ✅
```

### Mistake 4: Not Pre-sizing Collections When Size is Known

```java
// ❌ WASTEFUL — ArrayList resizes ~17 times to hold 100,000 elements
List<Patient> patients = new ArrayList<>();
// 10 → 15 → 22 → 33 → 49 → 73 → 109 → ... → 100,000+ (many copies!)

// ✅ OPTIMIZED — one allocation, zero resizes
List<Patient> patients = new ArrayList<>(100000);

// ❌ WASTEFUL — HashMap rehashes multiple times
Map<String, Patient> cache = new HashMap<>();

// ✅ OPTIMIZED — pre-calculate capacity
Map<String, Patient> cache = new HashMap<>((int)(100000 / 0.75f) + 1);
```

### Mistake 5: Using LinkedList for "Better Insertion Performance"

```java
// ❌ MYTH — "LinkedList is faster for insertions"
List<String> list = new LinkedList<>();
// Reality:
// 1. Finding the insertion point is O(n) (must traverse nodes)
// 2. Node creation causes garbage collection pressure
// 3. Poor CPU cache locality (nodes scattered in heap)
// 4. Each node uses ~40 bytes (prev + next + item + overhead) vs ~8 bytes in ArrayList

// ✅ REALITY — ArrayList is faster in nearly every scenario
// The ONLY case for LinkedList: used purely as a Queue/Deque (addFirst/removeLast)
Deque<String> queue = new ArrayDeque<>();   // Even then, ArrayDeque is usually faster
```

### Mistake 6: Searching in a List When You Should Use a Set

```java
// ❌ O(n) per lookup × m lookups = O(n*m) total!
List<String> validIds = loadValidIds();   // 10,000 IDs
for (Patient patient : patients) {
    if (validIds.contains(patient.getId())) {   // O(n) linear scan each time!
        process(patient);
    }
}

// ✅ O(1) per lookup × m lookups = O(m) total!
Set<String> validIdSet = new HashSet<>(validIds);   // One-time O(n) conversion
for (Patient patient : patients) {
    if (validIdSet.contains(patient.getId())) {   // O(1) hash lookup!
        process(patient);
    }
}
```

### Mistake 7: Unsafe HashMap in Multi-threaded Environment

```java
// ❌ RACE CONDITION — HashMap is NOT thread-safe
// In Java 7: can cause infinite loop during concurrent resize (head insertion reversal)
// In Java 8: can cause lost updates, corrupt data
Map<String, Integer> counter = new HashMap<>();

// Thread 1: counter.put("visits", counter.get("visits") + 1);
// Thread 2: counter.put("visits", counter.get("visits") + 1);
// Both read same value → one update is lost!

// ✅ CORRECT — Use ConcurrentHashMap
ConcurrentHashMap<String, Integer> counter = new ConcurrentHashMap<>();
counter.merge("visits", 1, Integer::sum);   // Atomic operation
```

### Mistake 8: The Short/Integer Remove Trap

```java
// ❌ CONFUSING — remove(int index) vs remove(Object obj)
List<Integer> list = new ArrayList<>(Arrays.asList(10, 20, 30));
list.remove(1);         // Removes element at INDEX 1 → removes 20
                        // NOT the element with VALUE 1!

// To remove by VALUE:
list.remove(Integer.valueOf(1));   // Removes the Integer object with value 1

// ❌ THE SHORT TRAP in Sets:
Set<Short> set = new HashSet<>();
for (short i = 0; i < 100; i++) {
    set.add(i);          // Autoboxed to Short
    set.remove(i - 1);   // i-1 is promoted to int, autoboxed to Integer!
                          // Short.equals(Integer) → false! Nothing is removed!
}
System.out.println(set.size());   // 100, not 1!
```

---

### Mistake 9: Assuming `HashMap` Preserves Insertion Order

```java
// ❌ Relying on an order HashMap never promised
Map<String, Integer> scores = new HashMap<>();
scores.put("charlie", 3);
scores.put("alice", 1);
scores.put("bob", 2);
System.out.println(scores);     // {bob=2, alice=1, charlie=3} — NOT insertion order

// ✅ State the ordering you need in the type
Map<String, Integer> insertionOrder = new LinkedHashMap<>();   // insertion order
Map<String, Integer> sortedByKey    = new TreeMap<>();         // sorted by key
```
`HashMap` iterates in **bucket order**, which depends on hash values and current capacity. Worse, the order is *stable enough to pass your tests* on a small map and then change when the map resizes or you move to a different JDK — a bug that appears only in production. If order matters, encode it in the type: `LinkedHashMap` for insertion/access order, `TreeMap` for sorted. The same applies to `HashSet` versus `LinkedHashSet`/`TreeSet`.

---

### Mistake 10: Autoboxing in a Hot Collection Path

```java
// ❌ Three million Integer objects created and immediately discarded
Map<Integer, Integer> counts = new HashMap<>();
for (int i = 0; i < 1_000_000; i++) {
    counts.put(i, counts.getOrDefault(i, 0) + 1);   // box key, box value, unbox, re-box
}

// ✅ Keep primitives primitive where the API allows
int[] counts = new int[1_000_000];
for (int i = 0; i < 1_000_000; i++) counts[i]++;
```
Every `int` placed into a collection is boxed into an `Integer` — a heap object with roughly 16 bytes of overhead plus an 8-byte reference, versus 4 bytes for the primitive. Beyond the `Integer` cache (−128 to 127) each boxing allocates. In a tight loop this dominates both runtime and GC pressure. Collections cannot hold primitives (generics do not bind to them), so the options are a primitive array, a primitive-specialised stream (`IntStream`, Day 8), or a primitive-collection library such as Eclipse Collections or fastutil. Mentioning *why* — generics erase to `Object`, which cannot hold an `int` — turns this from a performance tip into a language-design answer.

---

## 8. Interview Questions & Answers

### Category A: General Collections (12 Questions)

---

**Q1 🟢: What is the Java Collections Framework?**

**Answer**: It is a unified architecture in `java.util` for representing and manipulating collections. It consists of three parts: (1) **Interfaces** — abstract data types like `List`, `Set`, `Queue`, `Map`; (2) **Implementations** — concrete classes like `ArrayList`, `HashSet`, `HashMap`; (3) **Algorithms** — static methods in `Collections` class like `sort()`, `binarySearch()`, `reverse()`. It was introduced in Java 1.2 to replace the inconsistent legacy classes (`Vector`, `Hashtable`).

---

**Q2 🟢: What is the difference between `Collection` and `Collections`?**

**Answer**:
- `Collection` (singular) is an **interface** — the root of the List/Set/Queue hierarchy. It declares methods like `add()`, `remove()`, `size()`, `iterator()`.
- `Collections` (plural) is a **utility class** — contains only static methods to operate on collections: `Collections.sort()`, `Collections.reverse()`, `Collections.synchronizedList()`, `Collections.unmodifiableList()`.

---

**Q3 🟢: What is the difference between Array and ArrayList?**

**Answer**:
| Array | ArrayList |
|-------|-----------|
| Fixed size — cannot grow/shrink | Dynamic size — grows automatically |
| Can hold primitives AND objects | Only Objects (primitives are autoboxed) |
| No generics (`int[]` or `Object[]`) | Full generics support (`ArrayList<String>`) |
| No utility methods | Rich API (`add`, `remove`, `contains`, `sort`) |
| Faster for primitives | Slower for primitives (autoboxing overhead) |
| `length` property | `size()` method |

---

**Q4 🟡: Can we store `null` in different collections?**

**Answer**:
| Collection | Null Support |
|-----------|-------------|
| ArrayList | ✅ Multiple nulls |
| LinkedList | ✅ Multiple nulls |
| HashSet | ✅ One null |
| LinkedHashSet | ✅ One null |
| TreeSet | ❌ No null (NPE in compareTo) |
| HashMap | ✅ One null key, multiple null values |
| TreeMap | ❌ No null key (NPE in compareTo) |
| Hashtable | ❌ No null key or value |
| ConcurrentHashMap | ❌ No null key or value |

---

**Q5 🟡: What is the difference between Iterator and ListIterator?**

**Answer**:
- `Iterator`: Works on ANY Collection. Can only traverse **forward** (`hasNext`, `next`). Can `remove()` elements.
- `ListIterator`: Works only on **Lists**. Can traverse both **forward and backward** (`hasPrevious`, `previous`). Can `add()`, `set()`, and get `nextIndex()`/`previousIndex()`. More powerful but restricted to Lists.

---

**Q6 🟡: What is the difference between Iterator and Enumeration?**

**Answer**: `Enumeration` is a legacy interface (Java 1.0) with methods `hasMoreElements()` and `nextElement()`. It has NO `remove()` method. `Iterator` (Java 1.2) replaced it with shorter method names (`hasNext`, `next`) and added `remove()`. Always use `Iterator`.

---

**Q7 🟡: How to make a collection thread-safe?**

**Answer**: Three approaches:
1. `Collections.synchronizedList/Set/Map(collection)` — wraps in synchronized wrapper (locks entire collection on every operation)
2. `ConcurrentHashMap`, `CopyOnWriteArrayList`, `ConcurrentLinkedQueue` — purpose-built concurrent collections (better performance)
3. `Vector`, `Hashtable` — legacy synchronized classes (avoid)

Prefer option 2 for production code.

---

**Q8 🟡: What is the difference between `Comparable` and `Comparator`?**

**Answer**:
- `Comparable<T>`: Implemented BY the class itself. Defines **one** natural ordering via `compareTo()`. The class "knows" how to sort itself.
- `Comparator<T>`: External class/lambda. Defines **multiple** custom orderings via `compare()`. Doesn't modify the original class.

Use `Comparable` for the default sorting. Use `Comparator` when you need different sort criteria.

---

**Q9 🟢: What is a fail-fast iterator?**

**Answer**: An iterator that immediately throws `ConcurrentModificationException` if the collection is structurally modified (add/remove) during iteration, EXCEPT through the iterator's own `remove()` method. Achieved by checking `modCount`. Examples: iterators of `ArrayList`, `HashMap`, `HashSet`. Purpose: detect bugs early rather than producing unpredictable behavior.

---

**Q10 🟡: What is a fail-safe iterator?**

**Answer**: An iterator that does NOT throw `ConcurrentModificationException`. There are two kinds:
- **Snapshot** — `CopyOnWriteArrayList` iterates over the array as it was when the iterator was created. Later changes are never seen, and every write copies the whole array.
- **Weakly consistent** — `ConcurrentHashMap` walks the **live** table without copying. It may or may not show changes made during iteration.

"Fail-safe" is an informal interview term; the Javadoc only uses "snapshot" and "weakly consistent". Trade-off for both: you may not see the most recent data.

---

**Q11 🟡: How to sort a HashMap by its values?**

**Answer**: HashMap itself cannot be sorted. Convert entries to a List and sort:
```java
Map<String, Integer> map = Map.of("A", 3, "B", 1, "C", 2);

List<Map.Entry<String, Integer>> entries = new ArrayList<>(map.entrySet());
entries.sort(Map.Entry.comparingByValue());

// Java 8 Stream way:
LinkedHashMap<String, Integer> sorted = map.entrySet().stream()
   .sorted(Map.Entry.comparingByValue())
   .collect(Collectors.toMap(
       Map.Entry::getKey, Map.Entry::getValue,
       (e1, e2) -> e1, LinkedHashMap::new));
```

---

**Q12 🟡: How to convert a List to Set and vice versa?**

**Answer**:
```java
List<String> list = Arrays.asList("A", "B", "A", "C");

// List → Set (removes duplicates)
Set<String> set = new HashSet<>(list);         // [A, B, C] — unordered
Set<String> set = new LinkedHashSet<>(list);   // [A, B, C] — insertion order

// Set → List
List<String> newList = new ArrayList<>(set);
```

---

### Category B: List Questions (10 Questions)

---

**Q13 🟡: How does `ArrayList` grow internally?**

**Answer**: When the internal array is full and a new element is added, ArrayList creates a new array with capacity `newCapacity = oldCapacity + (oldCapacity >> 1)` — i.e., **50% growth** (1.5x). Then it copies all existing elements to the new array using `Arrays.copyOf()`. The old array is garbage collected.

Growth sequence: 0 → 10 → 15 → 22 → 33 → 49 → ...

---

**Q14 🟡: What is the difference between `ArrayList` and `Vector`?**

**Answer**:
| ArrayList | Vector |
|-----------|--------|
| Not synchronized | Every method is synchronized |
| Fast (no locking) | Slow (acquires lock per call) |
| Grows by 50% | Grows by 100% (doubles) |
| Java 1.2 | Java 1.0 (legacy) |
| Preferred | Avoid — use Collections.synchronizedList() or CopyOnWriteArrayList |

---

**Q15 🟡: Why is the `Stack` class considered legacy? What to use instead?**

**Answer**: `Stack` is not formally `@Deprecated`, but its own Javadoc recommends `Deque`. It extends `Vector`, inheriting all of Vector's synchronized overhead and its full List API. You can call `add(index, element)` on a Stack — breaking the LIFO contract. Use `Deque<T> stack = new ArrayDeque<>()` instead. `ArrayDeque` is faster (no synchronization), correctly limits the API to `push`/`pop`/`peek`, and uses a resizable array.

---

**Q16 🟡: What is `CopyOnWriteArrayList`? When would you use it?**

**Answer**: A thread-safe List where every write operation creates a **new copy** of the underlying array. Reads don't lock. Iterators work on a snapshot and never throw `ConcurrentModificationException`. Use when: Many threads read, very few threads write. Examples: event listener lists, shared configuration.

---

**Q17 🟡: Predict the output:**
```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
for (int i = 0; i < list.size(); i++) {
    list.remove(i);
}
System.out.println(list);
```

**Answer**: `[B]`.
- i=0: remove "A" → list = ["B", "C"], size=2
- i=1: remove index 1 ("C") → list = ["B"], size=1
- i=2: 2 < 1 is false → loop ends

---

**Q18 🟡: How to safely remove elements while iterating?**

**Answer**: Three approaches:
1. `Iterator.remove()` — safe, standard
2. `list.removeIf(predicate)` — Java 8, cleanest
3. Backward for-loop — `for (int i = list.size()-1; i >= 0; i--)`

---

**Q19 🔴: What is `RandomAccess` marker interface?**

**Answer**: A marker interface (no methods) that indicates a List supports fast O(1) random access. `ArrayList` and `Vector` implement it; `LinkedList` does not. Algorithms like `Collections.binarySearch()` check this to decide between indexed loop or iterator.

---

**Q20 🟡: Predict the output — `unmodifiableList()` vs `copyOf()`:**
```java
List<String> original = new ArrayList<>(List.of("A", "B"));
List<String> view = Collections.unmodifiableList(original);
List<String> copy = List.copyOf(original);

original.add("C");
System.out.println(view + " " + copy);
view.add("D");
```

**Answer**: Prints `[A, B, C] [A, B]`, then throws `UnsupportedOperationException`.

`Collections.unmodifiableList()` wraps the original list in a read-only **view**. `add()`, `remove()` and `set()` on it throw, but it is NOT a copy — changes to the original ARE visible through it. For true immutability, use `List.copyOf()` (Java 10+).

---

**Q21 🟡: Difference between `List.of()` and `Arrays.asList()`?**

**Answer**:
| `List.of()` (Java 9+) | `Arrays.asList()` |
|---|---|
| Truly immutable — no add, remove, OR set | Fixed-size — no add/remove, but `set()` works |
| No null elements | Allows null |
| Returns new list | Returns list backed by the original array |

---

**Q22 🟡: What is `subList()` and what's the catch?**

**Answer**: `list.subList(from, to)` returns a **view** (not a copy). Modifying the subList modifies the original. If the original is structurally modified directly, further operations on the subList throw `ConcurrentModificationException`.

---

### Category C: Set Questions (8 Questions)

---

**Q23 🟢: How does `HashSet` ensure uniqueness?**

**Answer**: HashSet uses HashMap internally. The element is stored as the KEY in the HashMap. Since HashMap keys are unique (checked via `hashCode()` then `equals()`), adding a duplicate returns `false`.

---

**Q24 🟡: Difference between HashSet, LinkedHashSet, and TreeSet?**

**Answer**:
- **HashSet**: No order. O(1). One null.
- **LinkedHashSet**: Insertion order. O(1). One null.
- **TreeSet**: Sorted. O(log n). No nulls. Needs Comparable/Comparator.

---

**Q25 🟡: Can we add a custom object to TreeSet without Comparable?**

**Answer**: The code compiles, but the very **first** `add()` throws `ClassCastException`. Since Java 7, `TreeMap.put()` (which backs `TreeSet`) compares the first key with itself as a type check. In Java 6 the first `add()` slipped through and the second one failed, which is why older material says "second". Fix: implement `Comparable` or pass a `Comparator` to the constructor.

---

**Q26 🔴: Predict the output:**
```java
Set<Short> set = new HashSet<>();
for (short i = 0; i < 100; i++) {
    set.add(i);
    set.remove(i - 1);
}
System.out.println(set.size());
```

**Answer**: **100**. `i - 1` promotes to `int`, autoboxes to `Integer`. Set contains `Short`. `Short.equals(Integer)` → false. Nothing is removed.

---

**Q27 🟡: What is EnumSet? Why use it over HashSet for enums?**

**Answer**: Backed by bit vector (`long`). All operations are bitwise — extremely fast, minimal memory. `HashSet` creates Node objects and does hash calculations — far more overhead.

---

**Q28 🟡: What happens if you modify an object after adding to HashSet?**

**Answer**: If the modification changes `hashCode()`, the object is "lost" — `contains()` returns false, `remove()` can't find it. The object is stuck in the wrong bucket. Set elements should be immutable.

---

**Q29 🟡: How to find union, intersection, difference of two Sets?**

**Answer**:
```java
Set<String> union = new HashSet<>(a); union.addAll(b);
Set<String> intersection = new HashSet<>(a); intersection.retainAll(b);
Set<String> difference = new HashSet<>(a); difference.removeAll(b);
```

---

**Q30 🟡: What is NavigableSet?**

**Answer**: Interface extending `SortedSet` with navigation methods. `TreeSet` implements it. Methods: `lower(e)`, `floor(e)`, `ceiling(e)`, `higher(e)`, `headSet()`, `tailSet()`, `subSet()`, `descendingSet()`, `pollFirst()`, `pollLast()`.

---

### Category D: Map & HashMap Deep Dive (25 Questions)

---

**Q31 🟢: How does HashMap work internally?**

**Answer**: HashMap stores key-value pairs in an array of buckets (default 16). For `put(key, value)`: it computes hash via `hashCode() ^ (hashCode() >>> 16)`, finds bucket index via `hash & (capacity - 1)`, stores a Node. On collision, nodes form a linked list. Java 8: list → Red-Black tree at 8 nodes, provided the table has at least 64 buckets (otherwise it resizes instead). Resizes at 75% full (doubles capacity, rehashes).

---

**Q32 🟢: What is the default capacity and load factor of HashMap?**

**Answer**: Capacity = **16** (power of 2). Load factor = **0.75**. Threshold = 16 × 0.75 = **12**. After 12 entries, capacity doubles to 32.

---

**Q33 🟡: What happens when two keys have the same hashCode?**

**Answer**: Collision — both go to the same bucket. Stored in a linked list (or tree). `get()` traverses the chain using `equals()` to find the exact match.

---

**Q34 🟡: What is the significance of hashCode() and equals() in HashMap?**

**Answer**: `hashCode()` determines the bucket. `equals()` identifies the exact entry within the bucket. Without overriding `hashCode()`, equal keys end up in different buckets, breaking the map.

---

**Q35 🟡: Difference between HashMap and LinkedHashMap?**

**Answer**: `LinkedHashMap` maintains insertion order (or access order for LRU) via a doubly-linked list. Same O(1) performance, slightly more memory. Access-order mode is perfect for LRU caches.

---

**Q36 🟡: What is TreeMap?**

**Answer**: Implements `SortedMap`. Backed by Red-Black tree. Keys auto-sorted. O(log n). No null keys.

---

**Q37 🟡: Predict the output — nulls in a HashMap:**
```java
Map<String, Integer> map = new HashMap<>();
map.put(null, 1);
map.put(null, 2);
map.put("A", null);

System.out.println(map.size() + " " + map.get(null));
System.out.println(map.containsKey("A") + " " + map.get("A") + " " + map.get("Z"));
```

**Answer**:
```
2 2
true null null
```
HashMap allows **one** null key (bucket 0, since `hash(null) = 0`) and any number of null values. The second `put(null, 2)` overwrites the first.

**The trap**: `get("A")` and `get("Z")` both return `null`, but only `"A"` is in the map. Use `containsKey()` to tell "stored as null" from "absent". `Hashtable` and `ConcurrentHashMap` do NOT allow nulls, precisely to avoid this ambiguity.

---

**Q38 🟡: Difference between HashMap and Hashtable?**

**Answer**: (1) HashMap not synchronized, Hashtable fully synchronized; (2) HashMap allows null key/values, Hashtable doesn't; (3) HashMap is preferred; Hashtable is legacy.

---

**Q39 🟡: Why is HashMap capacity always power of 2?**

**Answer**: To use bitwise AND (`hash & (capacity-1)`) for index — much faster than modulo (`hash % capacity`). This only works with powers of 2.

---

**Q40 🔴: What changed in HashMap collision handling in Java 8?**

**Answer**: (1) Tail insertion replaced head insertion — fixes infinite loop bug from concurrent resizing. (2) Treeification — list converts to Red-Black tree at 8 nodes, improving worst case from O(n) to O(log n). Tree reverts to list at 6 nodes.

---

**Q41 🔴: Why did HashMap in Java 7 cause infinite loops?**

**Answer**: Head insertion reversed node order during rehashing. If two threads resized simultaneously, reversed pointers could form a cycle: A→B→A. Any `get()` on that bucket loops forever.

---

**Q42 🟡: What is computeIfAbsent()?**

**Answer**: Computes and inserts a value ONLY if the key is absent/null:
```java
map.computeIfAbsent("Cardiology", k -> new ArrayList<>()).add("Patient001");
```
Cleaner than check-then-put. Atomic for ConcurrentHashMap.

---

**Q43 🟡: Difference between put() and putIfAbsent()?**

**Answer**: `put()` always inserts/overwrites. `putIfAbsent()` only inserts if key is absent or mapped to null. Returns existing value if present.

---

**Q44 🟡: What is the merge() method?**

**Answer**: Combines new value with existing using a function:
```java
map.merge(word, 1, Integer::sum);  // Increment count or set to 1
```

---

**Q45 🟡: How to iterate a HashMap efficiently?**

**Answer**: `entrySet()` — most efficient (avoids extra `get()` lookup):
```java
for (Map.Entry<String, Integer> e : map.entrySet()) { ... }
map.forEach((k, v) -> System.out.println(k + "=" + v));
```

---

**Q46 🟡: Predict the output:**
```java
Map<String, String> map = new HashMap<>();
map.put("A", "Apple");
map.put("A", "Avocado");
System.out.println(map.size() + " " + map.get("A"));
```

**Answer**: `1 Avocado`. Key `"A"` already exists, so the second `put()` replaces the value instead of adding an entry. (`put()` also returns the old value, `"Apple"`.)

---

**Q47 🔴: Predict the output:**
```java
class Key {
    int id;
    Key(int id) { this.id = id; }
    // NO equals() or hashCode() override!
}
Map<Key, String> map = new HashMap<>();
map.put(new Key(1), "One");
System.out.println(map.get(new Key(1)));
```

**Answer**: `null`. Without overriding `hashCode()` and `equals()`, the default identity-based `Object` implementations are used. The two `Key(1)` objects are different references → different hash codes → different buckets.

---

**Q48 🔴: What happens if hashCode() always returns the same value?**

**Answer**: Map still works correctly (no data loss), but ALL entries go to one bucket. Performance collapses from O(1) to O(n) pre-Java 8, or O(log n) from Java 8 on (treeification). The O(log n) bound needs the keys to be `Comparable`; otherwise the tree cannot order keys with equal hashes, and a lookup may have to search the whole bin.

---

**Q49 🟡: What are entrySet(), keySet(), values()?**

**Answer**: Three views of a Map. `keySet()` → `Set<K>`. `values()` → `Collection<V>`. `entrySet()` → `Set<Map.Entry<K,V>>`. They are views — modifying them modifies the map.

---

**Q50 🟡: In your project, where did you use Collections?**

**Answer**: "In the Healthcare project: ArrayList for patient record lists, HashMap for caching patients by ID, LinkedHashMap for ordered assessment questionnaires, HashSet for unique department tracking, TreeMap for date-sorted reports, ConcurrentHashMap for thread-safe shared caches."

---

**Q51 🔴: What is WeakHashMap?**

**Answer**: Holds weak references to keys. When a key has no strong references elsewhere, GC reclaims it and the entry is auto-removed. Used for caches where entries should expire when the key is no longer in use.

---

**Q52 🔴: What is IdentityHashMap?**

**Answer**: Uses `==` (reference equality) instead of `equals()` for keys. Two objects with same content but different references are treated as different keys. Used in serialization and object graph traversal.

---

**Q53 🟡: If initial capacity is 10, what is actual capacity?**

**Answer**: **16**. Capacity must be power of 2. `tableSizeFor(10)` rounds up to 16.

---

**Q54 🔴: Why was MIN_TREEIFY_CAPACITY (64) introduced?**

**Answer**: To prevent premature treeification. If capacity is small and one bucket has 8 nodes, it's better to resize (redistributes entries) than treeify. TreeNodes use 2x memory. Only when capacity ≥ 64 and a bucket still has 8+ nodes does treeification happen.

---

**Q55 🟡: Predict the output — a case-insensitive TreeMap:**
```java
Map<String, Integer> map = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);
map.put("Java", 1);
map.put("JAVA", 2);
map.put("go", 3);
System.out.println(map + " " + map.size());
System.out.println(map.containsKey("jAvA"));
```

**Answer**:
```
{go=3, Java=2} 2
true
```
`TreeMap` decides key equality with the **comparator**, never with `equals()`. `"Java"` and `"JAVA"` compare as `0`, so they are the same key.

**The subtle part**: the second `put()` replaces the *value* but keeps the *original key*, so you see `Java=2`, not `JAVA=2`. A `HashMap` would hold three entries here.

---

### Category E: Scenario & Tricky Questions (10 Questions)

---

**Q56 🟡: How to make a collection immutable?**

**Answer**:
```java
List.of("A", "B");                          // Java 9+ — truly immutable
Set.of("A", "B");                           // Java 9+
Map.of("A", 1, "B", 2);                    // Java 9+
Collections.unmodifiableList(original);     // Read-only view (original can still change)
List.copyOf(original);                       // Java 10+ — immutable copy
```

---

**Q57 🟡: Collections.synchronizedMap() vs ConcurrentHashMap?**

**Answer**: `synchronizedMap` locks entire map on every operation — one thread at a time. `ConcurrentHashMap` uses CAS + per-node locks — multiple threads can access different buckets simultaneously. Much higher throughput.

---

**Q58 🟡: What collection for an LRU Cache?**

**Answer**: `LinkedHashMap` with `accessOrder = true`:
```java
Map<String, Patient> lru = new LinkedHashMap<>(16, 0.75f, true) {
    protected boolean removeEldestEntry(Map.Entry eldest) {
        return size() > MAX_SIZE;
    }
};
```

---

**Q59 🟡: Predict the output:**
```java
Map<Integer, String> map = new HashMap<>();
map.put(1, "A"); map.put(2, "B"); map.put(null, "D"); map.put(null, "E");
System.out.println(map.size() + " " + map.get(null));
```

**Answer**: `3 E`. Keys: 1, 2, null = 3 entries. Second `put(null, "E")` overwrites first null's value.

---

**Q60 🟡: How to find duplicates in a List?**

**Answer**:
```java
Set<String> seen = new HashSet<>();
Set<String> duplicates = new HashSet<>();
for (String item : list) {
    if (!seen.add(item)) duplicates.add(item);
}
```

---

**Q61 🟡: What is Map.Entry?**

**Answer**: Nested interface in `Map` representing a key-value pair. Methods: `getKey()`, `getValue()`, `setValue()`. Java 8 added `comparingByKey()` and `comparingByValue()`.

---

**Q62 🔴: Does keySet().remove(key) affect the Map?**

**Answer**: Yes! `keySet()` is a **view** — removing from it removes the corresponding entry from the map. Same for `values()` and `entrySet()`.

---

**Q63 🟡: Can we use a List as a HashMap key?**

**Answer**: Technically yes — List overrides `hashCode()` and `equals()`. But dangerous because Lists are mutable. If modified after insertion, hashCode changes and the entry is permanently lost.

---

**Q64 🟡: What is Collections.emptyList()?**

**Answer**: Returns an immutable empty List. All calls return the same singleton instance — more efficient than `new ArrayList<>()`. Use as a return value instead of `null`.

---

**Q65 🟡: What collection for each scenario?**

**Answer**:
| Scenario | Collection |
|----------|-----------|
| Ordered patient records | `ArrayList` |
| Cache by ID | `HashMap` |
| Remove duplicates | `HashSet` |
| Sorted by name | `TreeMap` |
| Thread-safe cache | `ConcurrentHashMap` |
| LRU cache | `LinkedHashMap(accessOrder=true)` |
| Stack (LIFO) | `ArrayDeque` |
| Queue (FIFO) | `ArrayDeque` |
| Enum flags | `EnumSet` |

---

> [!TIP]
> **Day 4 Completion Checklist** ✅
> - [ ] Can draw the Collection and Map hierarchies from memory
> - [ ] Understand ArrayList internal array, 50% growth, shifting for add/remove
> - [ ] Understand LinkedList doubly-linked structure and when (rarely) to use it
> - [ ] Know Vector/Stack are legacy — use ArrayList/ArrayDeque instead
> - [ ] Know HashSet is backed by HashMap (elements = keys, value = dummy)
> - [ ] Know the differences: HashSet vs LinkedHashSet vs TreeSet
> - [ ] **HashMap**: can explain buckets, hash function (`^ >>> 16`), index calculation (`& n-1`)
> - [ ] **HashMap put() flow**: hash → index → empty/collision → replace/append → treeify → resize
> - [ ] **HashMap get() flow**: hash → index → traverse list/tree → equals() match
> - [ ] Understand Java 8 treeification (threshold 8/6, Red-Black tree, O(log n))
> - [ ] Know load factor (0.75), capacity (power of 2), and rehashing
> - [ ] Understand fail-fast vs fail-safe iterators and modCount
> - [ ] Know Comparable (compareTo, natural order) vs Comparator (compare, custom order)
> - [ ] Can predict output for all tricky questions
> - [ ] Can recall the Big-O table for every collection from memory
> - [ ] Know the 4 safe ways to remove while iterating, and why `it.remove()` works
> - [ ] Can explain why `equals` is only consulted within a bucket
> - [ ] Know `instanceof` vs `getClass()` in `equals` and the Hibernate proxy issue
> - [ ] Can explain the Java 7 resize infinite loop and Java 8's one-bit split
> - [ ] Know `computeIfAbsent` and `merge` cold
> - [ ] Know unmodifiable *view* vs immutable copy, and that `List.of` rejects nulls
> - [ ] Know TimSort vs dual-pivot quicksort, and what breaks the comparator contract
> - [ ] Can size a `HashMap` correctly (`n / 0.75 + 1`)

---

**Tomorrow (Day 5)**: Collections Framework Part 2 + Generics — ConcurrentHashMap internals (Java 7 segments vs Java 8 CAS), Queue implementations (PriorityQueue, ArrayDeque), and Generics deep dive (wildcards `? extends` vs `? super`, type erasure, bounded types) 🚀
