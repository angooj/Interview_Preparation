# 📘 Day 20 — DSA Part 2: Queues, Trees, Sorting, Searching, Hashing, Graphs

**Duration**: ~6 hours
**Goal**: Write tree traversals, merge sort, quicksort and binary search from memory, explain what happens inside a hash table, and use BFS and DFS on trees and graphs. The stretch parts (more graph algorithms, heaps, tries) come at the end of their sections.

---

## 📑 Table of Contents

1. [The Overview Table](#1-the-overview-table)
2. [Queue and Deque](#2-queue-and-deque)
   - 2.1 A Circular Queue · 2.2 Deque and Priority Queue in Java · 2.3 Queue From Stacks, Stack From Queues · 2.4 Queue Problems
3. [Binary Trees](#3-binary-trees)
   - 3.1 Terms and Types · 3.2 Traversals, Recursive · 3.3 Traversals With a Stack · 3.4 Level Order (BFS) · 3.5 One Recipe for Many Problems · 3.6 Paths and Ancestors · 3.7 Views · 3.8 More Problems
4. [Binary Search Trees](#4-binary-search-trees)
   - 4.1 Search, Insert, Delete · 4.2 Validate · 4.3 More Problems · 4.4 Balanced Trees: AVL and Red-Black
5. [Sorting](#5-sorting)
   - 5.1 Bubble, Selection, Insertion · 5.2 Merge Sort · 5.3 Quicksort · 5.4 Heap Sort · 5.5 Counting and Radix Sort · 5.6 Comparison · 5.7 What Java Does
6. [Searching](#6-searching)
   - 6.1 Binary Search · 6.2 First, Last, Bounds · 6.3 Rotated Array, Peak, Root · 6.4 Matrix, and Searching for the Answer
7. [Hashing](#7-hashing)
   - 7.1 The Idea · 7.2 Chaining · 7.3 Open Addressing · 7.4 Load Factor · 7.5 `HashMap` Problems · 7.6 `HashSet` Problems
8. [Graphs](#8-graphs)
   - 8.1 Terms and Representation · 8.2 BFS · 8.3 DFS and Components · 8.4 Cycles · 8.5 Topological Sort · 8.6 Shortest Paths · 8.7 Minimum Spanning Tree
9. [Heaps (Stretch)](#9-heaps-stretch)
   - 9.1 How It Works · 9.2 Heap Problems
10. [Tries (Stretch)](#10-tries-stretch)
11. [Practice — Solved](#11-practice--solved)
12. [Common Mistakes & Anti-Patterns (10)](#12-common-mistakes--anti-patterns)
13. [Interview Questions & Answers (55+)](#13-interview-questions--answers)

> [!NOTE]
> Every output in this file comes from running the code on Java 21. This is a long day. If the time is short, do sections 3 to 7 first: they are asked most often in service-based companies.

---

## 1. The Overview Table

Write this table from memory, before and after this day:

| Structure | Access | Search | Insert | Delete | Remark |
|---|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) | Sorted: search O(log n) |
| Linked list | O(n) | O(n) | O(1) at a known node | O(1) at a known node | |
| Stack, queue | O(1) at the ends | O(n) | O(1) | O(1) | |
| Hash table | – | O(1) average | O(1) average | O(1) average | Worst case O(n), Java O(log n) |
| Binary search tree | – | O(h) | O(h) | O(h) | h = height, worst case n |
| Balanced tree (`TreeMap`) | – | O(log n) | O(log n) | O(log n) | Sorted |
| Heap (`PriorityQueue`) | O(1) for the smallest | O(n) | O(log n) | O(log n) for the smallest | |
| Trie | – | O(m) | O(m) | O(m) | m = length of the word |

| Algorithm | Time | Space |
|---|---|---|
| Binary search | O(log n) | O(1) |
| Merge sort | O(n log n) always | O(n) |
| Quicksort | O(n log n) average, O(n²) worst | O(log n) |
| Tree traversal | O(n) | O(h) |
| BFS, DFS on a graph | O(V + E) | O(V) |
| Dijkstra with a heap | O(E log V) | O(V) |

---

## 2. Queue and Deque

### 2.1 A Circular Queue

A queue is **FIFO**: first in, first out, like people at a counter. In a simple array, the front would move to the right and leave unused space behind it. In a circular queue, the positions start again at 0:

```
 capacity 4, after enqueue A B C D, dequeue, dequeue, enqueue E

 index    0   1   2   3
        [ E |   | C | D ]
          ▲       ▲
         rear   front              next position = (index + 1) % capacity
```

```java
class CircularQueue {
    private final int[] data; private int front, size;
    CircularQueue(int capacity) { data = new int[capacity]; }

    boolean enqueue(int v) {
        if (size == data.length) return false;              // full
        data[(front + size) % data.length] = v;             // the rear is calculated from front and size
        size++;
        return true;
    }
    Integer dequeue() {
        if (size == 0) return null;                         // empty
        int v = data[front];
        front = (front + 1) % data.length;
        size--;
        return v;
    }
    Integer peek() { return size == 0 ? null : data[front]; }
    @Override public String toString() {
        return "array " + Arrays.toString(data) + " front=" + front + " size=" + size;
    }
}
var q = new CircularQueue(4);
for (int v = 1; v <= 4; v++) q.enqueue(v);
System.out.println("enqueue 5: " + q.enqueue(5));
q.dequeue(); q.dequeue();
q.enqueue(5);
System.out.println(q);
System.out.println(q.dequeue() + " " + q.dequeue() + " " + q.dequeue() + " " + q.dequeue());
```
**Output**:
```
enqueue 5: false
array [5, 2, 3, 4] front=2 size=3
3 4 5 null
```

**Full or empty?** With only `front` and `rear`, both states look the same (`front == rear`). Either count the size, as here, or always leave one place free.

With a linked list: `enqueue` at the tail, `dequeue` at the head. Both are O(1) if you keep a reference to the tail.

### 2.2 Deque and Priority Queue in Java

```java
Queue<String> queue = new ArrayDeque<>();
queue.offer("Asha"); queue.offer("Ravi");
System.out.println("queue: " + queue.poll() + " " + queue.poll() + " " + queue.poll());

Deque<Integer> deque = new ArrayDeque<>();
deque.offerLast(2); deque.offerLast(3); deque.offerFirst(1);
System.out.println("deque: " + deque + " first=" + deque.peekFirst() + " last=" + deque.peekLast());

var min = new PriorityQueue<Integer>(List.of(5, 1, 4));
var max = new PriorityQueue<Integer>(Comparator.reverseOrder());
max.addAll(List.of(5, 1, 4));
System.out.println("priority queue: smallest " + min.peek() + ", largest " + max.peek());
```
**Output**:
```
queue: Asha Ravi null
deque: [1, 2, 3] first=1 last=3
priority queue: smallest 1, largest 5
```

| Does | Throws an exception | Returns `null` / `false` |
|---|---|---|
| Add | `add` | `offer` |
| Remove | `remove` | `poll` |
| Look | `element` | `peek` |

A `PriorityQueue` is **not** sorted inside. Only the first element is guaranteed to be the smallest (section 9).

### 2.3 Queue From Stacks, Stack From Queues

**A queue with two stacks.** Turning a stack over reverses the order, so LIFO becomes FIFO:

```java
class QueueFromStacks {
    private final Deque<Integer> in = new ArrayDeque<>(), out = new ArrayDeque<>();
    void enqueue(int v) { in.push(v); }
    int dequeue() {
        if (out.isEmpty()) while (!in.isEmpty()) out.push(in.pop());           // only if "out" is empty!
        return out.pop();
    }
}
class StackFromQueue {
    private final Queue<Integer> q = new ArrayDeque<>();
    void push(int v) {
        q.offer(v);
        for (int i = 1; i < q.size(); i++) q.offer(q.poll());  // turn until the new one is in front
    }
    int pop() { return q.poll(); }
}
var fifo = new QueueFromStacks(); var lifo = new StackFromQueue();
fifo.enqueue(1); fifo.enqueue(2);
System.out.print("queue: " + fifo.dequeue());
fifo.enqueue(3);
System.out.println(fifo.dequeue() + "" + fifo.dequeue());
for (int i = 1; i <= 3; i++) lifo.push(i);
System.out.println("stack: " + lifo.pop() + lifo.pop() + lifo.pop());
```
**Output**:
```
queue: 123
stack: 321
```

Each element is moved only once. So `dequeue` is **amortized O(1)**, although a single call can be O(n). In the stack version, `push` is O(n).

### 2.4 Queue Problems

**Largest value in each window of size k**, with a deque. It stores indexes, and the values are decreasing. A smaller value before a larger one can never become the maximum again, so it is thrown away:

```java
static int[] windowMax(int[] a, int k) {
    int[] result = new int[a.length - k + 1];
    var dq = new ArrayDeque<Integer>();
    for (int i = 0; i < a.length; i++) {
        if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();          // left the window
        while (!dq.isEmpty() && a[dq.peekLast()] <= a[i]) dq.pollLast();       // can never win again
        dq.offerLast(i);
        if (i >= k - 1) result[i - k + 1] = a[dq.peekFirst()];
    }
    return result;
}
System.out.println(Arrays.toString(windowMax(new int[]{1, 3, -1, -3, 5, 3, 6, 7}, 3)));
```
**Output**:
```
[3, 3, 5, 5, 6, 7]
```

O(n), because each index enters and leaves once.

**Binary numbers from 1 to n**, and the **first character that does not repeat in a stream**:

```java
static List<String> binary(int n) {
    var result = new ArrayList<String>();
    Queue<String> q = new ArrayDeque<>(List.of("1"));
    while (result.size() < n) {
        String s = q.poll();
        result.add(s);
        q.offer(s + "0");                                   // every number has two successors, like a tree
        q.offer(s + "1");
    }
    return result;
}
static String firstUnique(String stream) {
    int[] count = new int[128];
    Queue<Character> q = new ArrayDeque<>();
    var out = new StringBuilder();
    for (char c : stream.toCharArray()) {
        count[c]++;
        q.offer(c);
        while (!q.isEmpty() && count[q.peek()] > 1) q.poll();                  // repeated ones never come back
        out.append(q.isEmpty() ? '#' : q.peek());
    }
    return out.toString();
}
System.out.println(binary(7));
System.out.println(firstUnique("aabcbd"));
```
**Output**:
```
[1, 10, 11, 100, 101, 110, 111]
a#bbcc
```

**Rotten oranges** (awareness): an infection spreads to all neighbours every minute. How long until all are infected? This is a BFS that starts from **several** points at once:

```java
static int minutes(int[][] g) {
    int fresh = 0, time = 0;
    Queue<int[]> q = new ArrayDeque<>();
    for (int r = 0; r < g.length; r++)
        for (int c = 0; c < g[0].length; c++)
            if (g[r][c] == 2) q.offer(new int[]{r, c});     // all sources at the beginning
            else if (g[r][c] == 1) fresh++;
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    while (!q.isEmpty() && fresh > 0) {
        time++;
        for (int i = q.size(); i > 0; i--) {                // exactly one level = one minute
            int[] p = q.poll();
            for (int[] d : dirs) {
                int r = p[0] + d[0], c = p[1] + d[1];
                if (r < 0 || c < 0 || r == g.length || c == g[0].length || g[r][c] != 1) continue;
                g[r][c] = 2; fresh--;
                q.offer(new int[]{r, c});
            }
        }
    }
    return fresh == 0 ? time : -1;
}
System.out.println(minutes(new int[][]{{2, 1, 1}, {1, 1, 0}, {0, 1, 1}}) + " "
        + minutes(new int[][]{{2, 1, 1}, {0, 1, 1}, {1, 0, 1}}));
```
**Output**:
```
4 -1
```

> [!TIP]
> **From Your Project**: Queues are everywhere in a backend: the requests that wait for a Tomcat thread, the tasks of the `ThreadPoolTaskExecutor` behind `@Async`, and message brokers (Day 18). If someone asks "where did you use a queue?", the thread pool is an honest answer, because its queue size really is a decision in every project (Day 7).

---

## 3. Binary Trees

### 3.1 Terms and Types

```
              8            ← root, level 0
           /     \
          3       10       ← siblings; children of 8
        /   \        \
       1     6        14   ← 1 is a leaf (no children)
            / \      /
           4   7   13      ← level 3
```

| Term | Meaning |
|---|---|
| Edge | Connection between two nodes; n nodes have n − 1 edges |
| Depth of a node | Edges from the root to it |
| Height of the tree | Edges on the longest way from the root to a leaf (some books count nodes; say which one you mean) |
| Degree | Number of children |

| Type | Condition |
|---|---|
| **Full** | Every node has 0 or 2 children |
| **Complete** | All levels are full, the last one is filled from the left (a heap) |
| **Perfect** | All inner nodes have 2 children, all leaves are on one level: 2^(h+1) − 1 nodes |
| **Balanced** | The two subtrees of each node differ by at most 1 in height |
| **Degenerate** | Every node has only one child: it is really a linked list |

All examples use this class. `of` reads the values level by level, with `null` for a missing node:

```java
class TreeNode {
    int val; TreeNode left, right;
    TreeNode(int val) { this.val = val; }
    static TreeNode of(Integer... v) {
        if (v.length == 0 || v[0] == null) return null;
        TreeNode root = new TreeNode(v[0]);
        Queue<TreeNode> q = new ArrayDeque<>(List.of(root));
        for (int i = 1; i < v.length; ) {
            TreeNode n = q.poll();
            if (v[i] != null) q.offer(n.left = new TreeNode(v[i]));
            i++;
            if (i < v.length && v[i] != null) q.offer(n.right = new TreeNode(v[i]));
            i++;
        }
        return root;
    }
}
```

### 3.2 Traversals, Recursive

The name says **when the root is visited**:

| Traversal | Order | Used for |
|---|---|---|
| **Pre**order | **root**, left, right | Copying a tree, printing a directory |
| **In**order | left, **root**, right | A search tree in sorted order |
| **Post**order | left, right, **root** | Calculating from below: height, size of a directory, deleting |

```java
static void pre(TreeNode n, List<Integer> out)  {
    if (n == null) return;
    out.add(n.val);
    pre(n.left, out);
    pre(n.right, out);
}
static void in(TreeNode n, List<Integer> out)   {
    if (n == null) return;
    in(n.left, out);
    out.add(n.val);
    in(n.right, out);
}
static void post(TreeNode n, List<Integer> out) {
    if (n == null) return;
    post(n.left, out);
    post(n.right, out);
    out.add(n.val);
}

TreeNode root = TreeNode.of(8, 3, 10, 1, 6, null, 14, null, null, 4, 7, 13);
var a = new ArrayList<Integer>(); var b = new ArrayList<Integer>(); var c = new ArrayList<Integer>();
pre(root, a); in(root, b); post(root, c);
System.out.println("preorder:  " + a);
System.out.println("inorder:   " + b);
System.out.println("postorder: " + c);
```
**Output**:
```
preorder:  [8, 3, 1, 6, 4, 7, 10, 14, 13]
inorder:   [1, 3, 4, 6, 7, 8, 10, 13, 14]
postorder: [1, 4, 7, 6, 3, 13, 14, 10, 8]
```

Time O(n). Space O(h) for the call stack: O(log n) in a balanced tree, O(n) in a degenerate one.

### 3.3 Traversals With a Stack

"And now without recursion" is the standard follow-up question.

```java
static List<Integer> preorder(TreeNode root) {
    var out = new ArrayList<Integer>();
    var stack = new ArrayDeque<TreeNode>();
    if (root != null) stack.push(root);
    while (!stack.isEmpty()) {
        TreeNode n = stack.pop();
        out.add(n.val);
        if (n.right != null) stack.push(n.right);           // right first, so that left comes out first
        if (n.left != null) stack.push(n.left);
    }
    return out;
}
static List<Integer> inorder(TreeNode root) {
    var out = new ArrayList<Integer>();
    var stack = new ArrayDeque<TreeNode>();
    TreeNode n = root;
    while (n != null || !stack.isEmpty()) {
        while (n != null) { stack.push(n); n = n.left; }    // as far left as possible
        n = stack.pop();
        out.add(n.val);
        n = n.right;
    }
    return out;
}
static List<Integer> postorder(TreeNode root) {
    var out = new LinkedList<Integer>();
    var stack = new ArrayDeque<TreeNode>();
    if (root != null) stack.push(root);
    while (!stack.isEmpty()) {                              // root, right, left ... written from the back
        TreeNode n = stack.pop();
        out.addFirst(n.val);
        if (n.left != null) stack.push(n.left);
        if (n.right != null) stack.push(n.right);
    }
    return out;
}
TreeNode root = TreeNode.of(8, 3, 10, 1, 6, null, 14, null, null, 4, 7, 13);
System.out.println(preorder(root) + "\n" + inorder(root) + "\n" + postorder(root));
```
**Output**:
```
[8, 3, 1, 6, 4, 7, 10, 14, 13]
[1, 3, 4, 6, 7, 8, 10, 13, 14]
[1, 4, 7, 6, 3, 13, 14, 10, 8]
```

Learn **inorder** well. It is asked most often, and it solves "k-th smallest" and "validate a search tree" at the same time.

### 3.4 Level Order (BFS)

A queue instead of a stack. The trick is `size`: it says how many nodes belong to the current level.

```java
static List<List<Integer>> levels(TreeNode root) {
    var result = new ArrayList<List<Integer>>();
    Queue<TreeNode> q = new ArrayDeque<>();
    if (root != null) q.offer(root);
    while (!q.isEmpty()) {
        var level = new ArrayList<Integer>();
        for (int size = q.size(); size > 0; size--) {  // q.size() is read only once, at the start of the level
            TreeNode n = q.poll();
            level.add(n.val);
            if (n.left != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        result.add(level);
    }
    return result;
}
var lv = levels(TreeNode.of(8, 3, 10, 1, 6, null, 14, null, null, 4, 7, 13));
System.out.println(lv);

for (int i = 1; i < lv.size(); i += 2) Collections.reverse(lv.get(i));  // zigzag: every second level backwards
System.out.println("zigzag: " + lv);
```
**Output**:
```
[[8], [3, 10], [1, 6, 14], [4, 7, 13]]
zigzag: [[8], [10, 3], [1, 6, 14], [13, 7, 4]]
```

This template solves: zigzag order, the average per level, the right view (the last one of each level), and the minimum depth.

### 3.5 One Recipe for Many Problems

Most tree problems are solved in the same way:

1. What is the answer for an **empty** tree?
2. Assume I know the answers of the **left** and the **right** subtree.
3. How do I **combine** them with my own value?

```java
// counted in nodes
static int height(TreeNode n) { return n == null ? 0 : 1 + Math.max(height(n.left), height(n.right)); }
static int count(TreeNode n)  { return n == null ? 0 : 1 + count(n.left) + count(n.right); }
static int sum(TreeNode n)    { return n == null ? 0 : n.val + sum(n.left) + sum(n.right); }
static int leaves(TreeNode n) {
    return n == null ? 0 : n.left == null && n.right == null ? 1 : leaves(n.left) + leaves(n.right);
}
static boolean same(TreeNode a, TreeNode b) {
    if (a == null || b == null) return a == b;              // both empty
    return a.val == b.val && same(a.left, b.left) && same(a.right, b.right);
}
static boolean mirrored(TreeNode a, TreeNode b) {
    if (a == null || b == null) return a == b;
    return a.val == b.val && mirrored(a.left, b.right) && mirrored(a.right, b.left);
}
static TreeNode invert(TreeNode n) {
    if (n == null) return null;
    TreeNode l = invert(n.left);
    n.left = invert(n.right);
    n.right = l;
    return n;
}
TreeNode t = TreeNode.of(1, 2, 3, 4, 5);
System.out.println("height " + height(t) + ", nodes " + count(t) + ", sum " + sum(t) + ", leaves " + leaves(t));
System.out.println("same " + same(t, TreeNode.of(1, 2, 3, 4, 5)) + ", symmetric "
        + mirrored(TreeNode.of(2, 3, 4, 5, 6).left, TreeNode.of(2, 3, 4, 6, 5).left));
System.out.println("inverted equals 1 3 2 _ _ 5 4: " + same(invert(t), TreeNode.of(1, 3, 2, null, null, 5, 4)));
```
**Output**:
```
height 3, nodes 5, sum 15, leaves 3
same true, symmetric true
inverted equals 1 3 2 _ _ 5 4: true
```

**Balanced and diameter**: the naive way calls `height` for each node again, which is O(n²). Better: calculate the height once from below and check at the same time.

```java
class Best { int diameter; }
static int check(TreeNode n, Best best) {                   // returns the height, or -1 for "not balanced"
    if (n == null) return 0;
    int l = check(n.left, best), r = check(n.right, best);
    if (l == -1 || r == -1 || Math.abs(l - r) > 1) return -1;
    return 1 + Math.max(l, r);
}
static int diameter(TreeNode n, Best best) {
    if (n == null) return 0;
    int l = diameter(n.left, best), r = diameter(n.right, best);
    best.diameter = Math.max(best.diameter, l + r);         // the longest way THROUGH this node, in edges
    return 1 + Math.max(l, r);                              // but upwards only one side counts
}
TreeNode good = TreeNode.of(1, 2, 3, 4, 5), bad = TreeNode.of(1, 2, null, 3, null, 4);
var best = new Best(); diameter(good, best);
System.out.println("balanced: " + (check(good, best) != -1) + " " + (check(bad, best) != -1)
        + ", diameter " + best.diameter);
```
**Output**:
```
balanced: true false, diameter 3
```

"Return one thing, remember another" is an important technique. The *maximum path sum* works in the same way.

### 3.6 Paths and Ancestors

```java
static boolean hasPathSum(TreeNode n, int rest) {
    if (n == null) return false;
    if (n.left == null && n.right == null) return rest == n.val;               // only a LEAF ends a path
    return hasPathSum(n.left, rest - n.val) || hasPathSum(n.right, rest - n.val);
}
static void paths(TreeNode n, String way, List<String> out) {
    if (n == null) return;
    way += (way.isEmpty() ? "" : "→") + n.val;
    if (n.left == null && n.right == null) out.add(way);
    paths(n.left, way, out);
    paths(n.right, way, out);
}
TreeNode t = TreeNode.of(5, 4, 8, 11, null, 13, 4, 7, 2);
var all = new ArrayList<String>();
paths(t, "", all);
System.out.println(all + "\nsum 22: " + hasPathSum(t, 22) + ", sum 9: " + hasPathSum(t, 9));
```
**Output**:
```
[5→4→11→7, 5→4→11→2, 5→8→13, 5→8→4]
sum 22: true, sum 9: false
```

5 + 4 = 9, but node 4 is not a leaf, so the second answer is `false`.

**Lowest common ancestor (LCA)**: the deepest node that has both p and q below it (or is one of them).

```java
static TreeNode lca(TreeNode n, int p, int q) {
    if (n == null || n.val == p || n.val == q) return n;    // found one of them, or nothing
    TreeNode l = lca(n.left, p, q), r = lca(n.right, p, q);
    if (l != null && r != null) return n;                   // one on each side: it is me
    return l != null ? l : r;                               // pass on what was found
}
TreeNode t = TreeNode.of(3, 5, 1, 6, 2, 0, 8, null, null, 7, 4);
System.out.println(lca(t, 5, 1).val + " " + lca(t, 6, 4).val + " " + lca(t, 5, 4).val);
```
**Output**:
```
3 5 5
```

This assumes that both values exist in the tree. Say so.

### 3.7 Views

What do you see if you look at the tree from one side?

```
             1             left view:    1 2 4
           /   \           right view:   1 3 5
          2     3          top view:     2 1 3   (4 and 5 are hidden)
           \   /           bottom view:  2 4/5 3
            4 5
 column:  -1  0  1
```

```java
static String views(TreeNode root) {
    record At(TreeNode node, int column) {}
    var left = new ArrayList<Integer>(); var right = new ArrayList<Integer>();
    var top = new TreeMap<Integer, Integer>(); var bottom = new TreeMap<Integer, Integer>();  // sorted by column
    Queue<At> q = new ArrayDeque<>(List.of(new At(root, 0)));
    while (!q.isEmpty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            At x = q.poll(); TreeNode n = x.node();
            if (i == 0) left.add(n.val);                    // first of the level
            if (i == size - 1) right.add(n.val);            // last of the level
            top.putIfAbsent(x.column(), n.val);             // the first one in the column stays
            bottom.put(x.column(), n.val);                  // the last one wins
            if (n.left != null) q.offer(new At(n.left, x.column() - 1));
            if (n.right != null) q.offer(new At(n.right, x.column() + 1));
        }
    }
    return "left " + left + "  right " + right + "  top " + top.values() + "  bottom " + bottom.values();
}
System.out.println(views(TreeNode.of(1, 2, 3, null, 4, 5)));
System.out.println(views(TreeNode.of(8, 3, 10, 1, 6, null, 14, null, null, 4, 7, 13)));
```
**Output**:
```
left [1, 2, 4]  right [1, 3, 5]  top [2, 1, 3]  bottom [2, 5, 3]
left [8, 3, 1, 4]  right [8, 10, 14, 13]  top [1, 3, 8, 10, 14]  bottom [1, 4, 6, 13, 14]
```

For the vertical views, use BFS and not DFS. With DFS, a deeper node could be visited before a higher one in the same column.

### 3.8 More Problems

**Serialize and deserialize** (awareness): preorder with a sign for `null` describes a tree completely.

```java
static void write(TreeNode n, StringJoiner out) {
    if (n == null) { out.add("#"); return; }
    out.add("" + n.val); write(n.left, out); write(n.right, out);
}
static TreeNode read(Iterator<String> in) {
    String s = in.next();
    if (s.equals("#")) return null;
    TreeNode n = new TreeNode(Integer.parseInt(s));
    n.left = read(in);                                      // the same order as when writing
    n.right = read(in);
    return n;
}
var j = new StringJoiner(","); write(TreeNode.of(1, 2, 3, null, null, 4, 5), j);
System.out.println(j);
var again = new StringJoiner(","); write(read(List.of(j.toString().split(",")).iterator()), again);
System.out.println("equal after reading: " + again.toString().equals(j.toString()));
```
**Output**:
```
1,2,#,#,3,4,#,#,5,#,#
equal after reading: true
```

**Count the nodes of a complete tree** faster than O(n): if the leftmost and the rightmost way are equally long, the subtree is perfect, and the number is 2^h − 1.

```java
static int countComplete(TreeNode n) {
    if (n == null) return 0;
    int l = 0, r = 0;
    for (TreeNode x = n; x != null; x = x.left) l++;
    for (TreeNode x = n; x != null; x = x.right) r++;
    return l == r ? (1 << l) - 1 : 1 + countComplete(n.left) + countComplete(n.right);
}
System.out.println(countComplete(TreeNode.of(1, 2, 3, 4, 5, 6)) + " "
        + countComplete(TreeNode.of(1, 2, 3, 4, 5, 6, 7)));
```
**Output**:
```
6 7
```

At each level, at least one of the two subtrees is perfect. So it is O(log² n).

**Build a tree from preorder and inorder**: the first value in preorder is the root. In inorder, everything left of it is the left subtree.

```java
static TreeNode build(int[] pre, int[] in) {
    var position = new HashMap<Integer, Integer>();
    for (int i = 0; i < in.length; i++) position.put(in[i], i);
    return build(pre, new int[]{0}, 0, in.length - 1, position);
}
static TreeNode build(int[] pre, int[] next, int from, int to, Map<Integer, Integer> position) {
    if (from > to) return null;
    TreeNode root = new TreeNode(pre[next[0]++]);
    int i = position.get(root.val);
    root.left = build(pre, next, from, i - 1, position);    // left first, because preorder continues there
    root.right = build(pre, next, i + 1, to, position);
    return root;
}
static String post(TreeNode n) { return n == null ? "" : post(n.left) + post(n.right) + n.val + " "; }
System.out.println(post(build(new int[]{3, 9, 20, 15, 7}, new int[]{9, 3, 15, 20, 7})));
```
**Output**:
```
9 15 7 20 3 
```

---

## 4. Binary Search Trees

### 4.1 Search, Insert, Delete

**Rule**: everything in the left subtree is smaller than the node, everything in the right subtree is larger. So each comparison throws away one half (if the tree is balanced).

**Deleting** has three cases:

```
 1. leaf              2. one child              3. two children
    delete 4             delete 14                 delete 3: take the smallest value of the
      6                    10                      right subtree (the inorder successor),
     / \                     \                     and delete THAT node there
    ✗4   7                   ✗14                        3            4
                             /                         / \    →     / \
                           13  → 10-13                1   6        1   6
                                                         / \            \
                                                        4   7            7
```

```java
class Bst {
    TreeNode root;
    boolean contains(int v) {
        TreeNode n = root;
        while (n != null && n.val != v) n = v < n.val ? n.left : n.right;
        return n != null;
    }
    void insert(int v) { root = insert(root, v); }
    private TreeNode insert(TreeNode n, int v) {
        if (n == null) return new TreeNode(v);
        if (v < n.val) n.left = insert(n.left, v);
        else if (v > n.val) n.right = insert(n.right, v);
        return n;                                           // equal: do nothing
    }
    void delete(int v) { root = delete(root, v); }
    private TreeNode delete(TreeNode n, int v) {
        if (n == null) return null;
        if (v < n.val) n.left = delete(n.left, v);
        else if (v > n.val) n.right = delete(n.right, v);
        else {
            if (n.left == null) return n.right;             // cases 1 and 2
            if (n.right == null) return n.left;
            TreeNode s = n.right;                           // case 3
            while (s.left != null) s = s.left;
            n.val = s.val;
            n.right = delete(n.right, s.val);
        }
        return n;
    }
    @Override public String toString() { return in(root).trim(); }
    private String in(TreeNode n) { return n == null ? "" : in(n.left) + n.val + " " + in(n.right); }
}
var bst = new Bst();
for (int v : new int[]{8, 3, 10, 1, 6, 14, 4, 7, 13}) bst.insert(v);
System.out.println(bst + "   contains 6: " + bst.contains(6) + ", 5: " + bst.contains(5));
bst.delete(1);  System.out.println(bst + "   (leaf)");
bst.delete(14); System.out.println(bst + "   (one child)");
bst.delete(3);  System.out.println(bst + "   (3 now has one child, too)");
bst.delete(8);  System.out.println(bst + "   (two children, new root " + bst.root.val + ")");
```
**Output**:
```
1 3 4 6 7 8 10 13 14   contains 6: true, 5: false
3 4 6 7 8 10 13 14   (leaf)
3 4 6 7 8 10 13   (one child)
4 6 7 8 10 13   (3 now has one child, too)
4 6 7 10 13   (two children, new root 10)
```

All operations are O(h). In a balanced tree, h ≈ log n. If you insert **sorted** values, the tree becomes a list, and h = n.

### 4.2 Validate

The most famous trap: it is **not enough** to compare each node with its direct children.

```
        5
       / \
      1   7
         / \
        3   8       3 < 7 is fine, but 3 stands in the RIGHT subtree of 5 → not a search tree
```

```java
static boolean valid(TreeNode n, Integer min, Integer max) {
    if (n == null) return true;
    if (min != null && n.val <= min || max != null && n.val >= max) return false;
    return valid(n.left, min, n.val) && valid(n.right, n.val, max);            // the limits become narrower
}
static boolean wrong(TreeNode n) {
    if (n == null) return true;
    if (n.left != null && n.left.val >= n.val || n.right != null && n.right.val <= n.val) return false;
    return wrong(n.left) && wrong(n.right);
}
TreeNode t = TreeNode.of(5, 1, 7, null, null, 3, 8);
System.out.println("only children: " + wrong(t) + ", with limits: " + valid(t, null, null)
        + ", a correct tree: " + valid(TreeNode.of(5, 1, 7, null, null, 6, 8), null, null));
```
**Output**:
```
only children: true, with limits: false, a correct tree: true
```

`null` as the limit is better than `Integer.MIN_VALUE`, because this value could be in the tree. The second correct solution: walk inorder, and each value must be larger than the one before it.

### 4.3 More Problems

```java
static int kthSmallest(TreeNode root, int k) {              // inorder, stop at number k
    var stack = new ArrayDeque<TreeNode>();
    TreeNode n = root;
    while (n != null || !stack.isEmpty()) {
        while (n != null) { stack.push(n); n = n.left; }
        n = stack.pop();
        if (--k == 0) return n.val;
        n = n.right;
    }
    throw new IllegalArgumentException("fewer than k nodes");
}
static TreeNode lca(TreeNode n, int p, int q) {             // simpler than in a normal tree: follow the order
    while (p < n.val && q < n.val || p > n.val && q > n.val) n = p < n.val ? n.left : n.right;
    return n;                                               // here the ways separate
}
static Integer successor(TreeNode n, int v) {               // the next larger value
    Integer found = null;
    while (n != null)
        if (n.val > v) { found = n.val; n = n.left; }       // possible, but maybe there is a smaller one
        else n = n.right;
    return found;
}
static TreeNode fromSorted(int[] a, int l, int r) {         // always take the middle: balanced
    if (l > r) return null;
    int m = l + (r - l) / 2;
    TreeNode n = new TreeNode(a[m]);
    n.left = fromSorted(a, l, m - 1);
    n.right = fromSorted(a, m + 1, r);
    return n;
}
static int height(TreeNode n) { return n == null ? 0 : 1 + Math.max(height(n.left), height(n.right)); }

TreeNode t = TreeNode.of(8, 3, 10, 1, 6, null, 14, null, null, 4, 7, 13);
System.out.println("3rd smallest " + kthSmallest(t, 3) + ", LCA(4, 7) " + lca(t, 4, 7).val
        + ", LCA(1, 7) " + lca(t, 1, 7).val);
System.out.println("after 8 comes " + successor(t, 8) + ", after 14 " + successor(t, 14));
TreeNode b = fromSorted(new int[]{1, 2, 3, 4, 5, 6, 7}, 0, 6);
System.out.println("root " + b.val + ", height " + height(b));
```
**Output**:
```
3rd smallest 4, LCA(4, 7) 6, LCA(1, 7) 3
after 8 comes 10, after 14 null
root 4, height 3
```

**Search tree to a sorted doubly linked list** (awareness): walk inorder and connect each node with the previous one. `left` becomes "previous" and `right` becomes "next".

```java
static TreeNode toList(TreeNode n, TreeNode[] last) {
    if (n == null) return null;
    TreeNode head = toList(n.left, last);
    if (last[0] != null) { last[0].right = n; n.left = last[0]; }
    last[0] = n;
    toList(n.right, last);
    return head != null ? head : n;
}
var out = new StringJoiner(" ⇄ ");
for (TreeNode n = toList(TreeNode.of(4, 2, 5, 1, 3), new TreeNode[1]); n != null; n = n.right) out
        .add("" + n.val);
System.out.println(out);
```
**Output**:
```
1 ⇄ 2 ⇄ 3 ⇄ 4 ⇄ 5
```

### 4.4 Balanced Trees: AVL and Red-Black

```java
static TreeNode insert(TreeNode root, int v) {  // with a loop, because the recursion would be too deep here
    TreeNode fresh = new TreeNode(v);
    if (root == null) return fresh;
    for (TreeNode p = root; ; p = v < p.val ? p.left : p.right) {
        if (v < p.val && p.left == null)  { p.left = fresh;  return root; }
        if (v >= p.val && p.right == null) { p.right = fresh; return root; }
    }
}
static int height(TreeNode root) {                          // counts the levels
    int h = 0;
    Queue<TreeNode> q = new ArrayDeque<>(List.of(root));
    for (; !q.isEmpty(); h++)
        for (int s = q.size(); s > 0; s--) {
            TreeNode n = q.poll();
            if (n.left != null) q.add(n.left);
            if (n.right != null) q.add(n.right);
        }
    return h;
}
var random = new Random(3);
for (int n : new int[]{1_000, 10_000}) {
    var values = new ArrayList<>(IntStream.range(0, n).boxed().toList());
    TreeNode inOrder = null, mixed = null;
    for (int v : values) inOrder = insert(inOrder, v);
    Collections.shuffle(values, random);
    for (int v : values) mixed = insert(mixed, v);
    System.out.printf("%,6d values: height %5d if inserted in order, %d in random order, best possible %d%n",
            n, height(inOrder), height(mixed), (int) Math.ceil(Math.log(n + 1) / Math.log(2)));
}
```
**Output**:
```
 1,000 values: height  1000 if inserted in order, 24 in random order, best possible 10
10,000 values: height 10000 if inserted in order, 31 in random order, best possible 14
```

Self-balancing trees repair themselves after each change with **rotations**:

```
      3                    2
     /                    / \
    2      right         1   3          the order 1 < 2 < 3 stays the same,
   /       rotation                     but the height shrinks
  1
```

```java
static TreeNode rotateRight(TreeNode y) {
    TreeNode x = y.left;
    y.left = x.right;                                       // these values lie between x and y
    x.right = y;
    return x;                                               // the new root of this subtree
}
TreeNode n = rotateRight(TreeNode.of(3, 2, null, 1));
System.out.println(n.val + " with children " + n.left.val + " and " + n.right.val);
```
**Output**:
```
2 with children 1 and 3
```

| | AVL tree | Red-Black tree |
|---|---|---|
| Rule | The heights of the two sides differ by at most 1 | Colours: see below |
| Height | At most about 1.44 · log n | At most 2 · log(n + 1) |
| Search | A little faster | A little slower |
| Insert, delete | More rotations | At most 2 or 3 rotations |
| Used in | Databases in memory, read-heavy cases | **`TreeMap`, `TreeSet`, buckets of `HashMap`** |

**Rules of a Red-Black tree:**

1. Each node is red or black.
2. The root is black.
3. All empty ends (`null`) count as black.
4. A red node has no red child.
5. Every way from a node down to an empty end contains the same number of black nodes.

From rules 4 and 5 it follows that the longest way is at most twice as long as the shortest one. You do not have to write the code in an interview. The rules and the use in `TreeMap` are enough.

> [!TIP]
> **From Your Project**: A database index is also a balanced search tree, but a wide one: a **B+ tree** with hundreds of keys per node. So a table with 500,000 patients needs only about three steps to a row. This is the best bridge from this topic to your work: "The index on the patient name turned a scan into a search in a B+ tree."

---

## 5. Sorting

Two words first:

- **Stable**: equal elements keep their order. Sort patients by name and then, stable, by ward: inside each ward they are still sorted by name.
- **In place**: only a constant amount of additional memory (the stack of the recursion is usually tolerated).

### 5.1 Bubble, Selection, Insertion

```java
static void bubble(int[] a) {                               // large values rise like bubbles
    for (int end = a.length - 1; end > 0; end--) {
        boolean swapped = false;
        for (int i = 0; i < end; i++)
            if (a[i] > a[i + 1]) { swap(a, i, i + 1); swapped = true; }
        if (!swapped) return;                               // already sorted: best case O(n)
    }
}
static void selection(int[] a) {                            // look for the smallest, put it in front
    for (int i = 0; i < a.length - 1; i++) {
        int min = i;
        for (int j = i + 1; j < a.length; j++) if (a[j] < a[min]) min = j;
        swap(a, i, min);
    }
}
static void insertion(int[] a) {                            // like cards in your hand
    for (int i = 1; i < a.length; i++) {
        int x = a[i], j = i - 1;
        while (j >= 0 && a[j] > x) a[j + 1] = a[j--];       // larger ones move one place to the right
        a[j + 1] = x;
    }
}
static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }

for (Consumer<int[]> sort : List.<Consumer<int[]>>of(a -> bubble(a), a -> selection(a), a -> insertion(a))) {
    int[] a = {5, 2, 9, 1, 5, 6};
    sort.accept(a);
    System.out.println(Arrays.toString(a));
}
```
**Output**:
```
[1, 2, 5, 5, 6, 9]
[1, 2, 5, 5, 6, 9]
[1, 2, 5, 5, 6, 9]
```

```
 insertion sort of [5, 2, 9, 1]
 [5 | 2 9 1]      left of the line is sorted
 [2 5 | 9 1]      2 goes before 5
 [2 5 9 | 1]      9 stays
 [1 2 5 9 |]      1 goes to the front, three values move
```

| | Best | Average, worst | Stable | Good for |
|---|---|---|---|---|
| Bubble | O(n) with the flag | O(n²) | Yes | Explaining, nothing else |
| Selection | O(n²) | O(n²) | No | Very few swaps (at most n − 1) |
| Insertion | O(n) | O(n²) | Yes | **Small or nearly sorted** data |

Why is selection sort not stable? In `[5a, 5b, 1]`, the 1 changes places with `5a`, and now `5a` stands behind `5b`.

### 5.2 Merge Sort

**Divide and conquer**: cut into halves until only one element is left, then merge sorted halves.

```
        [5 2 9 1]
       /         \
    [5 2]       [9 1]         log n levels
    /   \       /   \
  [5]   [2]   [9]   [1]
    \   /       \   /
    [2 5]       [1 9]         each level: n steps to merge
       \         /
        [1 2 5 9]             → O(n log n)
```

```java
static void mergeSort(int[] a) { sort(a, new int[a.length], 0, a.length - 1); }

static void sort(int[] a, int[] tmp, int l, int r) {
    if (l >= r) return;                                     // 0 or 1 element
    int m = l + (r - l) / 2;
    sort(a, tmp, l, m);
    sort(a, tmp, m + 1, r);
    merge(a, tmp, l, m, r);
}
static void merge(int[] a, int[] tmp, int l, int m, int r) {
    for (int k = l; k <= r; k++) tmp[k] = a[k];
    int i = l, j = m + 1;
    for (int k = l; k <= r; k++) {
        if (i > m) a[k] = tmp[j++];                         // the left half is used up
        else if (j > r) a[k] = tmp[i++];                    // the right half is used up
        else if (tmp[i] <= tmp[j]) a[k] = tmp[i++];         // <= makes it STABLE
        else a[k] = tmp[j++];
    }
}
int[] a = {5, 2, 9, 1, 5, 6, -3};
mergeSort(a);
System.out.println(Arrays.toString(a));
```
**Output**:
```
[-3, 1, 2, 5, 5, 6, 9]
```

Always O(n log n), stable, but O(n) additional memory. It is the best choice for linked lists (no random access needed) and for data that does not fit into memory.

### 5.3 Quicksort

Choose a **pivot**. Bring everything smaller to its left and everything larger to its right. Now the pivot is at its final place. Then sort both sides.

**Lomuto partition**, the version that is easy to remember:

```
 [7 2 1 8 6 3 5 4]    pivot = 4 (last)
  i = place for the next smaller value
 [2 1 3 | 8 6 7 5 | 4]    all smaller values are in front
 [2 1 3 | 4 | 6 7 5 8]    swap the pivot to place i
```

```java
static void quickSort(int[] a, int l, int r) {
    if (l >= r) return;
    int p = partition(a, l, r);
    quickSort(a, l, p - 1);
    quickSort(a, p + 1, r);
}
static int partition(int[] a, int l, int r) {
    swap(a, r, l + (int) (Math.random() * (r - l + 1)));    // random pivot against the worst case
    int pivot = a[r], i = l;
    for (int j = l; j < r; j++)
        if (a[j] < pivot) swap(a, i++, j);
    swap(a, i, r);
    return i;
}
static void quickSortHoare(int[] a, int l, int r) {         // two pointers from both ends, fewer swaps
    if (l >= r) return;
    int pivot = a[l + (r - l) / 2], i = l - 1, j = r + 1;
    while (true) {
        do i++; while (a[i] < pivot);
        do j--; while (a[j] > pivot);
        if (i >= j) break;
        swap(a, i, j);
    }
    quickSortHoare(a, l, j);  // j, not j - 1: the pivot is not at its final place yet
    quickSortHoare(a, j + 1, r);
}
static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }

int[] a = {7, 2, 1, 8, 6, 3, 5, 4}, b = {3, 3, 1, 2, 3, 0, -5};
quickSort(a, 0, a.length - 1);
quickSortHoare(b, 0, b.length - 1);
System.out.println(Arrays.toString(a) + " " + Arrays.toString(b));
```
**Output**:
```
[1, 2, 3, 4, 5, 6, 7, 8] [-5, 0, 1, 2, 3, 3, 3]
```

**When does the worst case happen?** If the pivot is always the smallest or largest value, one side is empty, and there are n levels instead of log n. With the last element as the pivot, this happens for **sorted** input, of all things:

```java
class Cmp { static long n; }
static void qs(int[] a, int l, int r, boolean random) {
    while (l < r) {  // recursion only for the smaller side: the stack stays small
        if (random) { int k = l + (int) (Math.random() * (r - l + 1)); int t = a[k]; a[k] = a[r]; a[r] = t; }
        int pivot = a[r], i = l;
        for (int j = l; j < r; j++) { Cmp.n++; if (a[j] < pivot) { int t = a[i]; a[i++] = a[j]; a[j] = t; } }
        int t = a[i]; a[i] = a[r]; a[r] = t;
        if (i - l < r - i) { qs(a, l, i - 1, random); l = i + 1; } else { qs(a, i + 1, r, random); r = i - 1; }
    }
}
int n = 10_000;
Cmp.n = 0; qs(IntStream.range(0, n).toArray(), 0, n - 1, false);
System.out.printf("sorted input, last element as pivot: %,d comparisons%n", Cmp.n);
Cmp.n = 0; qs(IntStream.range(0, n).toArray(), 0, n - 1, true);
System.out.println("sorted input, random pivot: fewer than 300,000 → " + (Cmp.n < 300_000));
```
**Output**:
```
sorted input, last element as pivot: 49,995,000 comparisons
sorted input, random pivot: fewer than 300,000 → true
```

| Pivot | Danger |
|---|---|
| First or last | Sorted input is the worst case |
| Random | Practically no bad input |
| Median of three (first, middle, last) | Good, no random numbers |

### 5.4 Heap Sort

Build a max-heap (section 9), then swap the largest value to the end again and again:

```java
static void heapSort(int[] a) {
    int n = a.length;
    for (int i = n / 2 - 1; i >= 0; i--) siftDown(a, i, n);           // build the heap: O(n)
    for (int end = n - 1; end > 0; end--) {
        int t = a[0]; a[0] = a[end]; a[end] = t;                      // the largest goes to the back
        siftDown(a, 0, end);                                          // repair the smaller heap
    }
}
static void siftDown(int[] a, int i, int size) {
    while (2 * i + 1 < size) {
        int child = 2 * i + 1;
        if (child + 1 < size && a[child + 1] > a[child]) child++;     // the larger child
        if (a[i] >= a[child]) return;
        int t = a[i]; a[i] = a[child]; a[child] = t;
        i = child;
    }
}
int[] a = {4, 10, 3, 5, 1, 10};
heapSort(a);
System.out.println(Arrays.toString(a));
```
**Output**:
```
[1, 3, 4, 5, 10, 10]
```

Always O(n log n) **and** O(1) memory. In practice it is slower than quicksort, because it jumps around in memory.

### 5.5 Counting and Radix Sort

Sorting by comparison cannot be faster than O(n log n). These two do not compare:

```java
static int[] countingSort(int[] a, int max) {               // values 0..max
    int[] count = new int[max + 1];
    for (int x : a) count[x]++;
    for (int i = 1; i <= max; i++) count[i] += count[i - 1];           // count[x] = number of values <= x
    int[] out = new int[a.length];
    for (int i = a.length - 1; i >= 0; i--) out[--count[a[i]]] = a[i]; // from the back: stable
    return out;
}
static void radixSort(int[] a) {                            // digit by digit, from the last one to the first
    int max = Arrays.stream(a).max().orElse(0);
    for (int exp = 1; max / exp > 0; exp *= 10) {
        int[] count = new int[10], out = new int[a.length];
        for (int x : a) count[x / exp % 10]++;
        for (int d = 1; d < 10; d++) count[d] += count[d - 1];
        for (int i = a.length - 1; i >= 0; i--) out[--count[a[i] / exp % 10]] = a[i];
        System.arraycopy(out, 0, a, 0, a.length);
        System.out.println("after digit " + exp + ": " + Arrays.toString(a));
    }
}
System.out.println(Arrays.toString(countingSort(new int[]{4, 2, 2, 8, 3, 3, 1}, 8)));
radixSort(new int[]{170, 45, 75, 90, 802, 24, 2, 66});
```
**Output**:
```
[1, 2, 2, 3, 3, 4, 8]
after digit 1: [170, 90, 802, 2, 24, 45, 75, 66]
after digit 10: [802, 2, 24, 45, 66, 170, 75, 90]
after digit 100: [2, 24, 45, 66, 75, 90, 170, 802]
```

Radix sort only works because the sort per digit is **stable**. Both need whole numbers in a limited range. For ages from 0 to 120, counting sort is perfect. For salaries up to a billion, it would need a billion counters.

### 5.6 Comparison

| Algorithm | Best | Average | Worst | Space | Stable | In place | Adaptive |
|---|---|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | ✅ | ✅ | ✅ |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | ❌ | ✅ | ❌ |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | ✅ | ✅ | ✅ |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | ❌ | ❌ |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | ✅ | ❌ |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | ✅ | ❌ |
| Counting | O(n + k) | O(n + k) | O(n + k) | O(n + k) | ✅ | ❌ | ❌ |
| Radix | O(d(n + k)) | O(d(n + k)) | O(d(n + k)) | O(n + k) | ✅ | ❌ | ❌ |

*Adaptive* means: faster if the data is already partly sorted. k is the range of the values (for radix the base 10), d the number of digits.

Growth, measured by counting comparisons:

```java
class C { long n; boolean less(int a, int b) { n++; return a < b; } }
static long insertion(int[] a, C c) {
    for (int i = 1; i < a.length; i++) {
        int x = a[i], j = i - 1;
        while (j >= 0 && c.less(x, a[j])) a[j + 1] = a[j--];
        a[j + 1] = x;
    }
    return c.n;
}
static long merge(int[] a, C c) {
    if (a.length < 2) return c.n;
    int[] l = Arrays.copyOf(a, a.length / 2), r = Arrays.copyOfRange(a, a.length / 2, a.length);
    merge(l, c); merge(r, c);
    for (int i = 0, j = 0, k = 0; k < a.length; k++)
        a[k] = j == r.length || i < l.length && !c.less(r[j], l[i]) ? l[i++] : r[j++];
    return c.n;
}
for (int n : new int[]{100, 1_000, 10_000}) {
    int[] data = new Random(7).ints(n, 0, 1_000_000).toArray();
    System.out.printf("n = %,6d: insertion %,12d   merge %,9d%n", n, insertion(data.clone(), new C()),
            merge(data.clone(), new C()));
}
```
**Output**:
```
n =    100: insertion        2,600   merge       553
n =  1,000: insertion      253,992   merge     8,696
n = 10,000: insertion   25,034,346   merge   120,441
```

Ten times the data: a hundred times the work on the left, about fourteen times on the right.

### 5.7 What Java Does

| Call | Algorithm | Stable |
|---|---|---|
| `Arrays.sort(int[])` | Dual-pivot quicksort (with a change to heap sort if it becomes too deep) | Not relevant: equal numbers cannot be told apart |
| `Arrays.sort(Object[])`, `list.sort`, `Collections.sort`, `stream.sorted` | **TimSort**: merge sort plus insertion sort, uses parts that are already sorted | ✅ guaranteed |
| `Arrays.parallelSort` | Parallel merge sort for large arrays | Objects: ✅ |

```java
record P(String name, String ward) {}
var list = new ArrayList<>(List.of(new P("Dev", "ICU"), new P("Asha", "OPD"), new P("Ravi", "ICU"),
        new P("Bina", "OPD")));
list.sort(Comparator.comparing(P::name));
list.sort(Comparator.comparing(P::ward));                   // stable: the names stay sorted inside each ward
System.out.println(list.stream().map(p -> p.ward() + ":" + p.name()).toList());

Integer[] bad = {1, 2, 3};
Comparator<Integer> broken = (x, y) -> x - y;               // ❌ overflow
System.out.println(broken.compare(Integer.MIN_VALUE, 1) > 0
        ? "MIN_VALUE is \"larger\" than 1 → use Integer.compare" : "ok");
```
**Output**:
```
[ICU:Dev, ICU:Ravi, OPD:Asha, OPD:Bina]
MIN_VALUE is "larger" than 1 → use Integer.compare
```

> [!TIP]
> **From Your Project**: In most cases the database should sort, because `ORDER BY` can use an index, and paging needs it (Day 11). Sort in Java only if the data is already there or the order depends on something that the database does not know. This decision is a better interview answer than the code of quicksort alone.

---

## 6. Searching

### 6.1 Binary Search

Condition: the data is **sorted**.

```java
static int search(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l <= r) {                                        // <= : one element is still a range
        int m = l + (r - l) / 2;                            // no overflow
        if (a[m] == target) return m;
        if (a[m] < target) l = m + 1;                       // m itself is out
        else r = m - 1;
    }
    return -1;
}
static int searchRecursive(int[] a, int target, int l, int r) {
    if (l > r) return -1;
    int m = l + (r - l) / 2;
    return a[m] == target ? m : a[m] < target
            ? searchRecursive(a, target, m + 1, r) : searchRecursive(a, target, l, m - 1);
}
int[] a = {1, 3, 5, 7, 9, 11};
System.out.println(search(a, 7) + " " + search(a, 1) + " " + search(a, 11) + " " + search(a, 4) + " "
        + search(new int[0], 1) + " " + searchRecursive(a, 9, 0, 5));
System.out.println("library: found " + Arrays.binarySearch(a, 7) + ", missing " + Arrays.binarySearch(a, 4));
```
**Output**:
```
3 0 5 -1 -1 4
library: found 3, missing -3
```

The library returns `-(insertion point) - 1` for a missing value: −3 means "it would belong at index 2".

A billion elements need at most 30 steps. Linear search (O(n)) is right for unsorted data, or if you search only once: sorting first would cost O(n log n).

### 6.2 First, Last, Bounds

With duplicates, the simple version finds *any* of them. The solution is a second template that looks for a **border**: the first place where a condition becomes true.

```java
static int lowerBound(int[] a, int x) {                     // first index with a[i] >= x
    int l = 0, r = a.length;                                // r is exclusive: the answer can be a.length
    while (l < r) {
        int m = l + (r - l) / 2;
        if (a[m] >= x) r = m;                               // m could be the answer: keep it
        else l = m + 1;
    }
    return l;
}
static int upperBound(int[] a, int x) {                     // first index with a[i] > x
    int l = 0, r = a.length;
    while (l < r) {
        int m = l + (r - l) / 2;
        if (a[m] > x) r = m;
        else l = m + 1;
    }
    return l;
}
int[] a = {1, 2, 2, 2, 5, 7};
int lo = lowerBound(a, 2), hi = upperBound(a, 2);
System.out.println("2: first " + lo + ", last " + (hi - 1) + ", count " + (hi - lo));
System.out.println("4 would be inserted at " + lowerBound(a, 4) + ", 9 at " + lowerBound(a, 9));
```
**Output**:
```
2: first 1, last 3, count 3
4 would be inserted at 4, 9 at 6
```

| | Search for a value | Search for a border |
|---|---|---|
| Start | `r = length - 1` | `r = length` |
| Loop | `l <= r` | `l < r` |
| Right side | `r = m - 1` | `r = m` |
| Result | Inside the loop | `l` after the loop |

Do not mix the two. This is where endless loops come from.

### 6.3 Rotated Array, Peak, Root

**Rotated**: `[4, 5, 6, 7, 0, 1, 2]`. One of the two halves is always sorted. Check whether the target lies in the sorted one:

```java
static int searchRotated(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l <= r) {
        int m = l + (r - l) / 2;
        if (a[m] == target) return m;
        if (a[l] <= a[m]) {                                 // the left half is sorted
            if (a[l] <= target && target < a[m]) r = m - 1; else l = m + 1;
        } else {                                            // the right half is sorted
            if (a[m] < target && target <= a[r]) l = m + 1; else r = m - 1;
        }
    }
    return -1;
}
static int peak(int[] a) {                                  // a value larger than its neighbours
    int l = 0, r = a.length - 1;
    while (l < r) {
        int m = l + (r - l) / 2;
        if (a[m] < a[m + 1]) l = m + 1;                     // it goes up: there must be a peak on the right
        else r = m;
    }
    return l;
}
static int sqrt(int x) {                                    // largest m with m * m <= x
    long l = 0, r = x;
    while (l < r) {
        long m = l + (r - l + 1) / 2;                       // round up, otherwise l = m would never end
        if (m * m <= x) l = m; else r = m - 1;
    }
    return (int) l;
}
int[] rot = {4, 5, 6, 7, 0, 1, 2};
System.out.println(searchRotated(rot, 0) + " " + searchRotated(rot, 5) + " " + searchRotated(rot, 3));
System.out.println("peak at " + peak(new int[]{1, 3, 8, 12, 4, 2}) + ", root of 8 is " + sqrt(8)
        + ", of 2147395600 is " + sqrt(2147395600));
```
**Output**:
```
4 1 -1
peak at 3, root of 8 is 2, of 2147395600 is 46340
```

### 6.4 Matrix, and Searching for the Answer

**Matrix**, rows and columns sorted: start at the **top right**. Each step removes a row or a column, so O(m + n):

```java
static boolean find(int[][] m, int target) {
    int r = 0, c = m[0].length - 1;
    while (r < m.length && c >= 0) {
        if (m[r][c] == target) return true;
        if (m[r][c] > target) c--; else r++;
    }
    return false;
}
int[][] m = {{1, 4, 7, 11}, {2, 5, 8, 12}, {3, 6, 9, 16}, {10, 13, 14, 17}};
System.out.println(find(m, 9) + " " + find(m, 15));
```
**Output**:
```
true false
```

**Binary search on the answer** (awareness): sometimes you do not search in an array but in the **range of possible results**. Task: packages with given weights must be shipped in order within `days` days. How small can the truck be?

```java
static int daysNeeded(int[] w, int capacity) {
    int days = 1, load = 0;
    for (int x : w) { if (load + x > capacity) { days++; load = 0; } load += x; }
    return days;
}
static int smallestTruck(int[] w, int days) {
    int l = Arrays.stream(w).max().getAsInt(), r = Arrays.stream(w).sum();  // surely too small … surely enough
    while (l < r) {
        int m = l + (r - l) / 2;
        if (daysNeeded(w, m) <= days) r = m;                // enough: try a smaller one
        else l = m + 1;
    }
    return l;
}
System.out.println(smallestTruck(new int[]{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}, 5));
```
**Output**:
```
15
```

It works because the condition is **monotonic**: if a capacity of 15 is enough, 16 is enough as well.

---

## 7. Hashing

### 7.1 The Idea

A hash function turns a key into an index. So you do not search, you calculate the place, like a coat number in a theatre.

```
 "Asha"  ──hashCode()──►  2050251  ──mod 8──►  bucket 3
```

```java
System.out.println("Asha".hashCode() + " " + Math.floorMod("Asha".hashCode(), 8));
System.out.println("\"Aa\" and \"BB\" collide: " + "Aa".hashCode() + " " + "BB".hashCode());
```
**Output**:
```
2050251 3
"Aa" and "BB" collide: 2112 2112
```

A good hash function always gives the same result for the same key, is fast, and spreads the keys evenly. Different keys can still get the same index. This is a **collision**, and it is normal, not an error.

### 7.2 Chaining

Each bucket contains a list. `HashMap` works in this way (and turns long lists into trees, Day 4):

```java
class ChainMap<K, V> {
    private static class Node<K, V> {
        final K key;
        V value;
        Node<K, V> next;
        Node(K k, V v, Node<K, V> n) { key = k; value = v; next = n; }
    }
    private Node<K, V>[] table = newTable(4); private int size;

    @SuppressWarnings("unchecked") private static <K, V> Node<K, V>[] newTable(int n) {
        return (Node<K, V>[]) new Node[n];
    }
    // never negative
    private int index(Object key, int length) { return Math.floorMod(key.hashCode(), length); }

    V get(K key) {
        for (Node<K, V> n = table[index(key, table.length)]; n != null; n = n.next)
            if (n.key.equals(key)) return n.value;
        return null;
    }
    void put(K key, V value) {
        int i = index(key, table.length);
        for (Node<K, V> n = table[i]; n != null; n = n.next) if (n.key.equals(key)) { n.value = value; return; }
        table[i] = new Node<>(key, value, table[i]);
        if (++size > table.length * 0.75) resize();
    }
    private void resize() {
        Node<K, V>[] bigger = newTable(table.length * 2);
        for (Node<K, V> n : table)
            for (; n != null; n = n.next) {
                int i = index(n.key, bigger.length);
                bigger[i] = new Node<>(n.key, n.value, bigger[i]);
            }
        table = bigger;
    }
    String show() {
        var sb = new StringBuilder(table.length + " buckets:");
        for (Node<K, V> n : table) {
            sb.append(" [");
            for (; n != null; n = n.next) sb.append(n.key).append(n.next == null ? "" : " → ");
            sb.append("]");
        }
        return sb.toString();
    }
}
var map = new ChainMap<Integer, String>();
for (int k : new int[]{1, 5, 9}) map.put(k, "v" + k);
System.out.println(map.show());
map.put(2, "v2");
System.out.println(map.show() + "  get(9) = " + map.get(9) + ", get(3) = " + map.get(3));
```
**Output**:
```
4 buckets: [] [9 → 5 → 1] [] []
8 buckets: [] [1 → 9] [2] [] [] [5] [] []  get(9) = v9, get(3) = null
```

1, 5 and 9 all have the remainder 1 when divided by 4. After the resize to 8, they are divided over two buckets.

### 7.3 Open Addressing

All entries are in the array itself. If a place is taken, look for another one:

| Method | Next place | Problem |
|---|---|---|
| **Linear probing** | h + 1, h + 2, h + 3 … | Clusters: long occupied areas |
| **Quadratic probing** | h + 1, h + 4, h + 9 … | Smaller clusters; may not find a free place |
| **Double hashing** | h + i · h₂(key) | A second hash function |

```java
class ProbingSet {
    private static final Integer DELETED = Integer.MIN_VALUE;
    private final Integer[] t = new Integer[7];
    boolean add(int v) {
        for (int i = 0; i < t.length; i++) {
            int p = (v % 7 + i) % 7;
            if (t[p] == null || t[p].equals(DELETED)) { t[p] = v; return true; }
            if (t[p] == v) return false;
        }
        throw new IllegalStateException("full");
    }
    boolean contains(int v) {
        for (int i = 0; i < t.length; i++) {
            int p = (v % 7 + i) % 7;
            if (t[p] == null) return false;
            if (t[p] == v) return true;
        }
        return false;
    }
    // a mark, not null!
    void remove(int v) {
        for (int p = 0; p < t.length; p++) if (t[p] != null && t[p] == v) t[p] = DELETED;
    }
    @Override public String toString() {
        return Arrays.stream(t).map(x -> x == null ? "_" : x.equals(DELETED) ? "X" : "" + x)
                .collect(Collectors.joining(" "));
    }
}
var set = new ProbingSet();
for (int v : new int[]{10, 17, 24, 5}) set.add(v);          // 10, 17 and 24 all want place 3
System.out.println(set);
set.remove(17);
System.out.println(set + "   still finds 24: " + set.contains(24));
```
**Output**:
```
_ _ _ 10 17 24 5
_ _ _ 10 X 24 5   still finds 24: true
```

If `remove` simply wrote `null`, the search for 24 would stop at this gap and not find it. That is why there is a "deleted" mark.

### 7.4 Load Factor

**Load factor** = entries / buckets. The fuller the table, the more collisions. `HashMap` doubles its size at 0.75. This is a compromise between memory and speed. Rehashing costs O(n), but happens rarely, so `put` is O(1) amortized. If you know the number of entries, avoid the resizing: `HashMap.newHashMap(1000)` (since Java 19).

A bad `hashCode` destroys everything:

```java
record Bad(int id) {
    @Override public int hashCode() { return 1; }
    @Override public boolean equals(Object o) { Eq.calls++; return o instanceof Bad b && b.id == id; }
}
class Eq { static long calls; }
var map = new HashMap<Bad, Integer>();
for (int i = 0; i < 1_000; i++) map.put(new Bad(i), i);
System.out.println("equals calls for 1,000 entries in one bucket: more than 5,000 → " + (Eq.calls > 5_000));
System.out.println("still correct: " + map.get(new Bad(500)) + ", size " + map.size());
```
**Output**:
```
equals calls for 1,000 entries in one bucket: more than 5,000 → true
still correct: 500, size 1000
```

### 7.5 `HashMap` Problems

**Two sum**, the most famous coding question of all:

```java
static int[] twoSum(int[] a, int target) {
    var seen = new HashMap<Integer, Integer>();             // value → index
    for (int i = 0; i < a.length; i++) {
        Integer j = seen.get(target - a[i]);                // did the partner already come?
        if (j != null) return new int[]{j, i};
        seen.put(a[i], i);                                  // only now, so that no element is its own partner
    }
    return new int[0];
}
System.out.println(Arrays.toString(twoSum(new int[]{2, 7, 11, 15}, 9)) + " "
        + Arrays.toString(twoSum(new int[]{3, 3}, 6)) + " " + Arrays.toString(twoSum(new int[]{3, 2, 4}, 6)));
```
**Output**:
```
[0, 1] [0, 1] [1, 2]
```

O(n) time, O(n) space. The two loops need O(n²) time and O(1) space. "I trade memory for time" is the sentence to say.

**Top k frequent elements**: count, then use a heap of size k. Or buckets by frequency for O(n):

```java
static List<Integer> topK(int[] a, int k) {
    var count = new HashMap<Integer, Integer>();
    for (int x : a) count.merge(x, 1, Integer::sum);
    var heap = new PriorityQueue<Integer>(Comparator.comparing(count::get));   // the rarest one on top
    for (int x : count.keySet()) { heap.offer(x); if (heap.size() > k) heap.poll(); }
    var result = new ArrayList<>(heap);
    result.sort(Comparator.comparing(count::get).reversed());
    return result;
}
static List<Integer> topKBuckets(int[] a, int k) {
    var count = new HashMap<Integer, Integer>();
    for (int x : a) count.merge(x, 1, Integer::sum);
    var byFrequency = new ArrayList<List<Integer>>();
    for (int i = 0; i <= a.length; i++) byFrequency.add(new ArrayList<>());
    count.forEach((x, c) -> byFrequency.get(c).add(x));
    var result = new ArrayList<Integer>();
    for (int f = a.length; f > 0 && result.size() < k; f--) result.addAll(byFrequency.get(f));
    return result;
}
int[] a = {1, 1, 1, 2, 2, 3, 4, 4, 4, 4};
System.out.println(topK(a, 2) + " " + topKBuckets(a, 2));
```
**Output**:
```
[4, 1] [4, 1]
```

| Problem | Map contains | See |
|---|---|---|
| Two sum | Value → index | Above |
| Subarrays with sum k | Prefix sum → how often | Day 19, 2.4 |
| Group anagrams | Sorted letters → words | Day 19, 3.3 |
| First character that does not repeat | Character → count | Day 19, 3.1 |
| Longest unique substring | Character → last position | Day 19, 3.4 |

### 7.6 `HashSet` Problems

```java
static int longestConsecutive(int[] a) {                    // longest row like 1, 2, 3, 4 in any order
    var set = new HashSet<Integer>();
    for (int x : a) set.add(x);
    int best = 0;
    for (int x : set) {
        if (set.contains(x - 1)) continue;                  // only start at the BEGINNING of a row
        int len = 1;
        while (set.contains(x + len)) len++;
        best = Math.max(best, len);
    }
    return best;
}
static boolean hasDuplicate(int[] a) {
    var seen = new HashSet<Integer>();
    for (int x : a) if (!seen.add(x)) return true;          // add returns false if it is already there
    return false;
}
static Set<Integer> intersection(int[] a, int[] b) {
    var set = Arrays.stream(a).boxed().collect(Collectors.toSet());
    return Arrays.stream(b).filter(set::contains).boxed().collect(Collectors.toCollection(TreeSet::new));
}
static boolean isHappy(int n) {  // replace by the sum of the squared digits until 1, or a cycle
    var seen = new HashSet<Integer>();
    while (n != 1 && seen.add(n)) {
        int sum = 0;
        for (; n > 0; n /= 10) sum += (n % 10) * (n % 10);
        n = sum;
    }
    return n == 1;
}
System.out.println(longestConsecutive(new int[]{100, 4, 200, 1, 3, 2}) + " "
        + hasDuplicate(new int[]{1, 2, 1}) + " " + intersection(new int[]{1, 2, 2, 3}, new int[]{2, 3,
        4}) + " " + isHappy(19) + " " + isHappy(2));
```
**Output**:
```
4 true [2, 3] true false
```

`longestConsecutive` is O(n) although there is a `while` in the `for`: thanks to the `continue`, each number belongs to only one row.

---

## 8. Graphs

### 8.1 Terms and Representation

A graph consists of **vertices** (nodes) and **edges** (connections). A tree is a special graph: connected and without cycles.

| Term | Meaning | Example |
|---|---|---|
| Directed / undirected | The edge has a direction or not | "calls" between services / friendship |
| Weighted | The edge has a value | Kilometres |
| Degree | Number of edges; directed: in-degree and out-degree | |
| Path, cycle | A way over edges; a way back to the start | |
| Connected component | A group in which everybody can reach everybody | |
| DAG | Directed graph without cycles | Dependencies in Maven |

```
     0 ─── 1            matrix            list
     │     │          0 1 2 3 4        0: 1, 2
     2 ─── 3        0 . 1 1 . .        1: 0, 3
                    1 1 . . 1 .        2: 0, 3
     4              2 1 . . 1 .        3: 1, 2
                    3 . 1 1 . .        4:
                    4 . . . . .
```

| | Adjacency matrix | Adjacency list |
|---|---|---|
| Memory | O(V²) | O(V + E) |
| Is there an edge from a to b? | O(1) | O(degree) |
| All neighbours of a | O(V) | O(degree) |
| Good for | Dense graphs | **Nearly all real graphs** |

```java
class Graph {
    final List<List<Integer>> adj = new ArrayList<>();
    final boolean directed;
    Graph(int n, boolean directed, int[]... edges) {
        this.directed = directed;
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
        for (int[] e : edges) { adj.get(e[0]).add(e[1]); if (!directed) adj.get(e[1]).add(e[0]); }
    }
    int size() { return adj.size(); }
}
```

### 8.2 BFS

**Breadth-first search**: first all neighbours, then their neighbours. With a queue, like the level order of a tree. New: a graph can have cycles, so you must remember what was already **visited**.

```java
static List<Integer> bfs(Graph g, int start) {
    var order = new ArrayList<Integer>();
    boolean[] visited = new boolean[g.size()];
    Queue<Integer> q = new ArrayDeque<>(List.of(start));
    visited[start] = true;
    while (!q.isEmpty()) {
        int v = q.poll();
        order.add(v);
        for (int w : g.adj.get(v))
            if (!visited[w]) { visited[w] = true; q.offer(w); }  // mark when ADDING, not when removing
    }
    return order;
}
static List<Integer> shortestPath(Graph g, int from, int to) {
    int[] before = new int[g.size()];
    Arrays.fill(before, -1);
    before[from] = from;
    Queue<Integer> q = new ArrayDeque<>(List.of(from));
    while (!q.isEmpty() && before[to] == -1) {
        int v = q.poll();
        for (int w : g.adj.get(v)) if (before[w] == -1) { before[w] = v; q.offer(w); }
    }
    if (before[to] == -1) return List.of();
    var path = new LinkedList<Integer>();
    for (int v = to; v != from; v = before[v]) path.addFirst(v);
    path.addFirst(from);
    return path;
}
var g = new Graph(7, false, new int[]{0, 1}, new int[]{0, 2}, new int[]{1, 3}, new int[]{2, 3},
        new int[]{3, 4}, new int[]{5, 6});
System.out.println("BFS from 0: " + bfs(g, 0));
System.out.println("0 to 4: " + shortestPath(g, 0, 4) + ", 0 to 6: " + shortestPath(g, 0, 6));
```
**Output**:
```
BFS from 0: [0, 1, 2, 3, 4]
0 to 4: [0, 1, 3, 4], 0 to 6: []
```

BFS finds the **shortest path in a graph without weights**, because it visits nodes in the order of their distance. Time O(V + E).

### 8.3 DFS and Components

**Depth-first search**: follow one way to the end, then go back. With recursion or your own stack.

```java
static void dfs(Graph g, int v, boolean[] visited, List<Integer> order) {
    visited[v] = true;
    order.add(v);
    for (int w : g.adj.get(v)) if (!visited[w]) dfs(g, w, visited, order);
}
static List<Integer> dfsIterative(Graph g, int start) {
    var order = new ArrayList<Integer>();
    boolean[] visited = new boolean[g.size()];
    var stack = new ArrayDeque<Integer>(List.of(start));
    while (!stack.isEmpty()) {
        int v = stack.pop();
        if (visited[v]) continue;
        visited[v] = true;
        order.add(v);
        // backwards: same order as the recursion
        for (int i = g.adj.get(v).size() - 1; i >= 0; i--) stack.push(g.adj.get(v).get(i));
    }
    return order;
}
static List<List<Integer>> components(Graph g) {
    var result = new ArrayList<List<Integer>>();
    boolean[] visited = new boolean[g.size()];
    for (int v = 0; v < g.size(); v++)                      // start again for every node that nobody has reached
        if (!visited[v]) { var part = new ArrayList<Integer>(); dfs(g, v, visited, part); result.add(part); }
    return result;
}
var g = new Graph(7, false, new int[]{0, 1}, new int[]{0, 2}, new int[]{1, 3}, new int[]{2, 3},
        new int[]{3, 4}, new int[]{5, 6});
var order = new ArrayList<Integer>(); dfs(g, 0, new boolean[7], order);
System.out.println("DFS: " + order + " " + dfsIterative(g, 0));
System.out.println("components: " + components(g));
```
**Output**:
```
DFS: [0, 1, 3, 2, 4] [0, 1, 3, 2, 4]
components: [[0, 1, 3, 2, 4], [5, 6]]
```

**Number of islands**: the grid is a graph too. Each cell is a node, and its four neighbours are connected:

```java
static int islands(char[][] g) {
    int count = 0;
    for (int r = 0; r < g.length; r++)
        for (int c = 0; c < g[0].length; c++)
            if (g[r][c] == '1') { count++; sink(g, r, c); }
    return count;
}
static void sink(char[][] g, int r, int c) {                // removes the whole island
    if (r < 0 || c < 0 || r == g.length || c == g[0].length || g[r][c] != '1') return;
    g[r][c] = '0';
    sink(g, r + 1, c); sink(g, r - 1, c); sink(g, r, c + 1); sink(g, r, c - 1);
}
System.out.println(islands(new char[][]{"11000".toCharArray(), "11000".toCharArray(),
        "00100".toCharArray(), "00011".toCharArray()}));
```
**Output**:
```
3
```

| | BFS | DFS |
|---|---|---|
| Structure | Queue | Stack or recursion |
| Finds | Shortest path (without weights) | Any path |
| Typical use | "Fewest steps", levels | Cycles, components, topological order, all paths |
| Memory | Width of the graph | Depth of the graph |

### 8.4 Cycles

**Undirected**: a visited neighbour that is not the node I came from. **Directed**: a neighbour that is still **on the current way**. "Already visited" is not enough there:

```
 undirected: 0 ─ 1          directed:  0 → 1        0 → 1
             │ /                       │   │        ▲   │
             2   cycle                 ▼   ▼        │   ▼
                                       2 → 3        3 ← 2
                                    no cycle        cycle
```

```java
static boolean cycleUndirected(Graph g, int v, int parent, boolean[] visited) {
    visited[v] = true;
    for (int w : g.adj.get(v)) {
        if (!visited[w]) { if (cycleUndirected(g, w, v, visited)) return true; }
        else if (w != parent) return true;
    }
    return false;
}
static boolean cycleDirected(Graph g, int v, int[] state) {  // 0 = new, 1 = on the current way, 2 = finished
    state[v] = 1;
    for (int w : g.adj.get(v))
        if (state[w] == 1 || state[w] == 0 && cycleDirected(g, w, state)) return true;
    state[v] = 2;
    return false;
}
var triangle = new Graph(3, false, new int[]{0, 1}, new int[]{1, 2}, new int[]{2, 0});
var line = new Graph(3, false, new int[]{0, 1}, new int[]{1, 2});
var diamond = new Graph(4, true, new int[]{0, 1}, new int[]{0, 2}, new int[]{1, 3}, new int[]{2, 3});
var circle = new Graph(4, true, new int[]{0, 1}, new int[]{1, 2}, new int[]{2, 3}, new int[]{3, 0});
System.out.println("undirected: " + cycleUndirected(triangle, 0, -1, new boolean[3]) + " "
        + cycleUndirected(line, 0, -1, new boolean[3]));
System.out.println("directed:   " + cycleDirected(diamond, 0, new int[4]) + " "
        + cycleDirected(circle, 0, new int[4]));
```
**Output**:
```
undirected: true false
directed:   false true
```

(If the graph has several components, start from every unvisited node, as in 8.3.)

### 8.5 Topological Sort

An order in which every dependency comes first. Only possible in a DAG. Examples: build order of Maven modules, courses with conditions, the order in which Spring creates beans.

**Kahn's algorithm**: take a node without open dependencies, remove its edges, repeat.

```java
static List<Integer> kahn(Graph g) {
    int[] in = new int[g.size()];
    for (var list : g.adj) for (int w : list) in[w]++;
    Queue<Integer> free = new ArrayDeque<>();
    for (int v = 0; v < g.size(); v++) if (in[v] == 0) free.offer(v);
    var order = new ArrayList<Integer>();
    while (!free.isEmpty()) {
        int v = free.poll();
        order.add(v);
        for (int w : g.adj.get(v)) if (--in[w] == 0) free.offer(w);
    }
    return order.size() == g.size() ? order : List.of();    // some are left over: there is a cycle
}
static void dfsOrder(Graph g, int v, boolean[] visited, Deque<Integer> stack) {
    visited[v] = true;
    for (int w : g.adj.get(v)) if (!visited[w]) dfsOrder(g, w, visited, stack);
    stack.push(v);                                          // after all successors: reverse postorder
}
String[] module = {"common", "patient", "admission", "web", "tests"};
var g = new Graph(5, true, new int[]{0, 1}, new int[]{0, 2}, new int[]{1, 2}, new int[]{2, 3}, new int[]{3, 4});
System.out.println("Kahn: " + kahn(g).stream().map(i -> module[i]).toList());
var stack = new ArrayDeque<Integer>(); boolean[] visited = new boolean[5];
for (int v = 0; v < 5; v++) if (!visited[v]) dfsOrder(g, v, visited, stack);
System.out.println("DFS:  " + stack.stream().map(i -> module[i]).toList());
System.out.println("with a cycle: " + kahn(new Graph(2, true, new int[]{0, 1}, new int[]{1, 0})));
```
**Output**:
```
Kahn: [common, patient, admission, web, tests]
DFS:  [common, patient, admission, web, tests]
with a cycle: []
```

### 8.6 Shortest Paths

**Dijkstra (stretch)**: with weights, take the node with the smallest known distance again and again.

```java
record Edge(int to, int weight) {}
static int[] dijkstra(List<List<Edge>> g, int start) {
    int[] dist = new int[g.size()];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[start] = 0;
    var pq = new PriorityQueue<int[]>(Comparator.comparingInt(x -> x[1]));     // {node, distance}
    pq.offer(new int[]{start, 0});
    while (!pq.isEmpty()) {
        int[] x = pq.poll();
        if (x[1] > dist[x[0]]) continue;                    // an old entry, a better way is already known
        for (Edge e : g.get(x[0])) {
            int d = x[1] + e.weight();
            if (d < dist[e.to()]) { dist[e.to()] = d; pq.offer(new int[]{e.to(), d}); }
        }
    }
    return dist;
}
var g = List.of(List.of(new Edge(1, 4), new Edge(2, 1)), List.of(new Edge(3, 1)),
        List.of(new Edge(1, 2), new Edge(3, 5)), List.<Edge>of());
System.out.println(Arrays.toString(dijkstra(g, 0)));
```
**Output**:
```
[0, 3, 1, 4]
```

From 0 to 1, the direct way costs 4, but over node 2 only 3. Time O(E log V) with a heap, O(V²) with a simple array.

**Why no negative weights?** Dijkstra assumes that a finished node cannot become cheaper. A negative edge breaks this. **Bellman–Ford** simply checks all edges V − 1 times. It is slower, O(V · E), but it can handle negative weights and detects negative cycles:

```java
static String bellmanFord(int n, int[][] edges, int start) {
    long[] dist = new long[n];
    Arrays.fill(dist, Long.MAX_VALUE / 2);
    dist[start] = 0;
    for (int round = 1; round < n; round++)
        for (int[] e : edges) dist[e[1]] = Math.min(dist[e[1]], dist[e[0]] + e[2]);
    // still better in one more round
    for (int[] e : edges) if (dist[e[0]] + e[2] < dist[e[1]]) return "negative cycle";
    return Arrays.toString(dist);
}
System.out.println(bellmanFord(4, new int[][]{{0, 1, 4}, {0, 2, 5}, {2, 1, -3}, {1, 3, 2}}, 0));
System.out.println(bellmanFord(3, new int[][]{{0, 1, 1}, {1, 2, -3}, {2, 1, 1}}, 0));
```
**Output**:
```
[0, 2, 5, 4]
negative cycle
```

| Situation | Algorithm |
|---|---|
| No weights | BFS |
| Weights ≥ 0 | Dijkstra |
| Negative weights | Bellman–Ford |

### 8.7 Minimum Spanning Tree

**Stretch.** Connect all nodes at the lowest total cost, for example to lay cables between buildings.

- **Kruskal**: sort all edges, take the cheapest one that does **not** create a cycle. *Union-find* checks this.
- **Prim**: start with one node and always add the cheapest edge that leads out of the tree.

```java
class UnionFind {
    private final int[] parent;
    UnionFind(int n) { parent = IntStream.range(0, n).toArray(); }
    int find(int x) { return parent[x] == x ? x : (parent[x] = find(parent[x])); }  // shortens the way
    boolean union(int a, int b) {
        int p = find(a), q = find(b);
        if (p == q) return false;
        parent[p] = q;
        return true;
    }
}
static int kruskal(int n, int[][] edges) {
    Arrays.sort(edges, Comparator.comparingInt(e -> e[2]));
    var uf = new UnionFind(n);
    int cost = 0;
    for (int[] e : edges) if (uf.union(e[0], e[1])) cost += e[2];  // false = already connected = cycle
    return cost;
}
static int prim(int n, int[][] edges) {
    boolean[] in = new boolean[n];
    var pq = new PriorityQueue<int[]>(Comparator.comparingInt(x -> x[1]));
    pq.offer(new int[]{0, 0});
    int cost = 0;
    while (!pq.isEmpty()) {
        int[] x = pq.poll();
        if (in[x[0]]) continue;
        in[x[0]] = true; cost += x[1];
        for (int[] e : edges) {
            if (e[0] == x[0]) pq.offer(new int[]{e[1], e[2]});
            if (e[1] == x[0]) pq.offer(new int[]{e[0], e[2]});
        }
    }
    return cost;
}
int[][] edges = {{0, 1, 4}, {0, 2, 1}, {1, 2, 2}, {1, 3, 5}, {2, 3, 8}};
System.out.println("Kruskal " + kruskal(4, edges) + ", Prim " + prim(4, edges));
```
**Output**:
```
Kruskal 8, Prim 8
```

> [!TIP]
> **From Your Project**: Real graphs in a Spring project are the dependencies between beans (a cycle leads to the well-known start error, Day 13), Maven modules, and tables with foreign keys. A script that deletes test data in the right order needs a topological sort. If you did something like this by hand, you already know the idea.

---

## 9. Heaps (Stretch)

### 9.1 How It Works

A **min-heap** is a complete binary tree in which every parent is smaller than or equal to its children. Because it is complete, it fits into an array without references:

```
          1                index:   0  1  2  3  4  5
        /   \              array:  [1, 3, 2, 7, 4, 5]
       3     2
      / \   /              parent(i) = (i − 1) / 2
     7   4 5               children  = 2i + 1 and 2i + 2
```

```java
class MinHeap {
    private int[] a = new int[4]; private int size;
    void add(int v) {                                       // at the end, then up: O(log n)
        if (size == a.length) a = Arrays.copyOf(a, size * 2);
        a[size] = v;
        for (int i = size++; i > 0 && a[(i - 1) / 2] > a[i]; i = (i - 1) / 2) swap(i, (i - 1) / 2);
    }
    int poll() {  // the last one replaces the root, then down: O(log n)
        if (size == 0) throw new NoSuchElementException();
        int min = a[0];
        a[0] = a[--size];
        for (int i = 0, c; (c = 2 * i + 1) < size; i = c) {
            if (c + 1 < size && a[c + 1] < a[c]) c++;       // the smaller child
            if (a[i] <= a[c]) break;
            swap(i, c);
        }
        return min;
    }
    private void swap(int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
    @Override public String toString() { return Arrays.toString(Arrays.copyOf(a, size)); }
}
var heap = new MinHeap();
for (int v : new int[]{5, 3, 2, 7, 4, 1}) heap.add(v);
System.out.println(heap + " → " + heap.poll() + " " + heap.poll() + " " + heap.poll() + " → " + heap);
System.out.println("PriorityQueue looks unsorted, too: " + new PriorityQueue<>(List.of(5, 3, 2, 7, 4, 1)));
```
**Output**:
```
[1, 4, 2, 7, 5, 3] → 1 2 3 → [4, 7, 5]
PriorityQueue looks unsorted, too: [1, 3, 2, 7, 4, 5]
```

| Operation | Time |
|---|---|
| `peek` | O(1) |
| `add`, `poll` | O(log n) |
| Build from n elements (*heapify*) | **O(n)**, because most nodes are at the bottom and move only a little |
| Search, `remove(Object)` | O(n) |

### 9.2 Heap Problems

**k-th largest**: a **min**-heap with k elements. The smallest of the k largest is on top:

```java
static int kthLargest(int[] a, int k) {
    var heap = new PriorityQueue<Integer>();
    for (int x : a) { heap.offer(x); if (heap.size() > k) heap.poll(); }
    return heap.peek();
}
static List<Integer> mergeSorted(List<List<Integer>> lists) {                  // merge k sorted lists
    record Pos(int value, int list, int index) {}
    var heap = new PriorityQueue<Pos>(Comparator.comparingInt(Pos::value));
    for (int i = 0; i < lists.size(); i++)
        if (!lists.get(i).isEmpty()) heap.offer(new Pos(lists.get(i).get(0), i, 0));
    var out = new ArrayList<Integer>();
    while (!heap.isEmpty()) {
        Pos p = heap.poll();
        out.add(p.value());
        if (p.index() + 1 < lists.get(p.list()).size())
            heap.offer(new Pos(lists.get(p.list()).get(p.index() + 1), p.list(), p.index() + 1));
    }
    return out;
}
static void sortNearly(int[] a, int k) {                    // every element is at most k places away
    var heap = new PriorityQueue<Integer>();
    int write = 0;
    for (int x : a) { heap.offer(x); if (heap.size() > k) a[write++] = heap.poll(); }
    while (!heap.isEmpty()) a[write++] = heap.poll();
}
System.out.println(kthLargest(new int[]{3, 2, 1, 5, 6, 4}, 2) + " "
        + mergeSorted(List.of(List.of(1, 4, 9), List.of(2, 4), List.of(), List.of(0))));
int[] nearly = {2, 1, 4, 3, 6, 5}; sortNearly(nearly, 1);
System.out.println(Arrays.toString(nearly));
```
**Output**:
```
5 [0, 1, 2, 4, 4, 9]
[1, 2, 3, 4, 5, 6]
```

| Task | Time |
|---|---|
| k-th largest by sorting | O(n log n) |
| … with a heap of size k | O(n log k) |
| Merge k lists with n elements in total | O(n log k) |

For the k-th **smallest**, use a max-heap of size k.

**Median of a data stream**: a max-heap for the smaller half, a min-heap for the larger half. The median is at the top:

```java
class MedianFinder {
    private final PriorityQueue<Integer> low = new PriorityQueue<>(Comparator.reverseOrder()),
            high = new PriorityQueue<>();
    void add(int v) {
        low.offer(v);
        high.offer(low.poll());                             // the largest of the small half moves over
        if (high.size() > low.size()) low.offer(high.poll());
    }
    double median() { return low.size() > high.size() ? low.peek() : (low.peek() + high.peek()) / 2.0; }
}
var mf = new MedianFinder(); var out = new StringJoiner(" ");
for (int v : new int[]{5, 2, 8, 1, 9}) { mf.add(v); out.add("" + mf.median()); }
System.out.println(out);
```
**Output**:
```
5.0 3.5 5.0 3.5 5.0
```

---

## 10. Tries (Stretch)

A trie (*prefix tree*) stores words letter by letter. Words with the same beginning share the same way:

```
        root
       /    \
      c      d
      │      │
      a      o
     / \     │
    r*  t*   g*         * = end of a word
    │
    e*                  words: car, care, cat, dog
```

```java
class Trie {
    private static class Node { final Map<Character, Node> next = new TreeMap<>(); boolean end; }
    private final Node root = new Node();
    void insert(String w) {
        Node n = root;
        for (char c : w.toCharArray()) n = n.next.computeIfAbsent(c, k -> new Node());
        n.end = true;
    }
    private Node walk(String s) {
        Node n = root;
        for (char c : s.toCharArray()) if ((n = n.next.get(c)) == null) return null;
        return n;
    }
    // without "end", "ca" would be a word
    boolean contains(String w) { Node n = walk(w); return n != null && n.end; }
    boolean startsWith(String p) { return walk(p) != null; }
    List<String> suggest(String p) {
        var out = new ArrayList<String>();
        Node n = walk(p);
        if (n != null) collect(n, p, out);
        return out;
    }
    private void collect(Node n, String word, List<String> out) {
        if (n.end) out.add(word);
        n.next.forEach((c, child) -> collect(child, word + c, out));
    }
}
var trie = new Trie();
for (String w : List.of("car", "care", "cat", "dog", "cardiology")) trie.insert(w);
System.out.println(trie.contains("car") + " " + trie.contains("ca") + " " + trie.startsWith("ca") + " "
        + trie.suggest("car"));
```
**Output**:
```
true false true [car, cardiology, care]
```

`insert`, `contains` and `startsWith` need O(m) for a word of length m, no matter how many words are stored. With only lower-case letters, `Node[26]` instead of a map is faster but needs more memory. A *compressed trie* joins chains with only one child ("dog" would be one node).

Used for: autocomplete, spell checking, and routing tables. A `HashSet` finds whole words equally fast, but it cannot answer "which words begin with …?".

---

## 11. Practice — Solved

The tasks of the plan are solved above: merge sort (5.2), quicksort (5.3), level order (3.4), validate a search tree (4.2), LCA (3.6), two sum (7.5), group anagrams (Day 19, 3.3). **Write them again without looking.** The tasks here are variations.

### 11.1 Merge Sort for a Linked List

**Task**: sort a linked list in O(n log n). Merge sort fits perfectly, because merging lists needs no additional memory. It uses "find the middle" and "merge" from Day 19:

```java
class L { int v; L next; L(int v, L next) { this.v = v; this.next = next; } }
static L sort(L head) {
    if (head == null || head.next == null) return head;
    L slow = head, fast = head.next;  // fast starts one ahead: slow ends at the FIRST middle
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    L right = slow.next;
    slow.next = null;                                       // cut
    return merge(sort(head), sort(right));
}
static L merge(L a, L b) {
    L dummy = new L(0, null), t = dummy;
    for (; a != null && b != null; t = t.next)
        if (a.v <= b.v) { t.next = a; a = a.next; } else { t.next = b; b = b.next; }
    t.next = a != null ? a : b;
    return dummy.next;
}
var out = new StringJoiner(" → ");
for (L n = sort(new L(4, new L(2, new L(5, new L(1, new L(3, null)))))); n != null; n = n.next) out
        .add("" + n.v);
System.out.println(out);
```
**Output**:
```
1 → 2 → 3 → 4 → 5
```

If `fast` started at `head`, a list with two elements would be cut into 2 and 0 elements, and the recursion would never end.

### 11.2 Count Inversions

**Task**: how many pairs are in the wrong order (`i < j`, but `a[i] > a[j]`)? This measures how unsorted something is. Merge sort counts them while merging. If an element comes from the right half, all remaining ones on the left are larger:

```java
static long inversions(int[] a) {
    if (a.length < 2) return 0;
    int[] l = Arrays.copyOf(a, a.length / 2), r = Arrays.copyOfRange(a, a.length / 2, a.length);
    long count = inversions(l) + inversions(r);
    for (int i = 0, j = 0, k = 0; k < a.length; k++)
        if (j == r.length || i < l.length && l[i] <= r[j]) a[k] = l[i++];
        else { a[k] = r[j++]; count += l.length - i; }
    return count;
}
System.out.println(inversions(new int[]{2, 4, 1, 3, 5}) + " " + inversions(new int[]{5, 4, 3, 2, 1})
        + " " + inversions(new int[]{1, 2, 3}));
```
**Output**:
```
3 10 0
```

### 11.3 Quickselect: the k-th Largest in O(n)

**Task**: the k-th largest value, faster than with a heap. After a partition, the pivot is at its final place. So only **one** side is interesting:

```java
static int kthLargest(int[] a, int k) {
    int target = a.length - k, l = 0, r = a.length - 1;
    while (true) {
        int p = l + (int) (Math.random() * (r - l + 1)), pivot = a[p], i = l;
        a[p] = a[r]; a[r] = pivot;
        for (int j = l; j < r; j++) if (a[j] < pivot) { int t = a[i]; a[i++] = a[j]; a[j] = t; }
        a[r] = a[i]; a[i] = pivot;
        if (i == target) return pivot;
        if (i < target) l = i + 1; else r = i - 1;
    }
}
System.out.println(kthLargest(new int[]{3, 2, 1, 5, 6, 4}, 2) + " " + kthLargest(new int[]{7, 7, 7}, 3));
```
**Output**:
```
5 7
```

On average n + n/2 + n/4 + … = 2n steps, so O(n). Worst case O(n²).

### 11.4 Level Order: the Smallest Depth

**Task**: what is the shortest way from the root to a leaf? BFS can stop at the first leaf. DFS would have to look at the whole tree:

```java
static int minDepth(TreeNode root) {
    if (root == null) return 0;
    Queue<TreeNode> q = new ArrayDeque<>(List.of(root));
    for (int depth = 1; ; depth++)
        for (int s = q.size(); s > 0; s--) {
            TreeNode n = q.poll();
            if (n.left == null && n.right == null) return depth;
            if (n.left != null) q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
}
static int wrongDepth(TreeNode n) {
    return n == null ? 0 : 1 + Math.min(wrongDepth(n.left), wrongDepth(n.right));
}
TreeNode chain = TreeNode.of(1, null, 2, null, 3);
System.out.println(minDepth(chain) + ", the naive recursion says " + wrongDepth(chain));
```
**Output**:
```
3, the naive recursion says 1
```

The naive version counts the missing left child as a leaf. This is a popular trap.

### 11.5 Maximum Path Sum

**Task**: the largest sum of any path in a tree. It may start and end anywhere, and values can be negative. The pattern is the same as for the diameter:

```java
class Max { int value = Integer.MIN_VALUE; }
static int gain(TreeNode n, Max best) {
    if (n == null) return 0;
    // leave out negative branches
    int l = Math.max(0, gain(n.left, best)), r = Math.max(0, gain(n.right, best));
    best.value = Math.max(best.value, l + n.val + r);       // the path that turns here
    return n.val + Math.max(l, r);                          // upwards only one side
}
var best = new Max(); gain(TreeNode.of(-10, 9, 20, null, null, 15, 7), best);
var neg = new Max(); gain(TreeNode.of(-3), neg);
System.out.println(best.value + " " + neg.value);
```
**Output**:
```
42 -3
```

### 11.6 Repair a Search Tree

**Task**: two values in a search tree were swapped. Find them. Inorder must be sorted, so look for the places where it goes down:

```java
static List<Integer> swapped(TreeNode root) {
    var stack = new ArrayDeque<TreeNode>();
    TreeNode n = root, prev = null, first = null, second = null;
    while (n != null || !stack.isEmpty()) {
        while (n != null) { stack.push(n); n = n.left; }
        n = stack.pop();
        // the second one may change once more
        if (prev != null && prev.val > n.val) { if (first == null) first = prev; second = n; }
        prev = n;
        n = n.right;
    }
    return List.of(first.val, second.val);
}
System.out.println(swapped(TreeNode.of(4, 6, 2, 1, 3, 5, 7)));
```
**Output**:
```
[6, 2]
```

### 11.7 Courses: Is the Plan Possible?

**Task**: some courses have conditions: `[1, 0]` means "for 1 you need 0 first". Can all be done, and in which order? This is a topological sort:

```java
static List<Integer> plan(int n, int[][] conditions) {
    var next = new ArrayList<List<Integer>>(); int[] open = new int[n];
    for (int i = 0; i < n; i++) next.add(new ArrayList<>());
    for (int[] c : conditions) { next.get(c[1]).add(c[0]); open[c[0]]++; }     // watch the direction
    Queue<Integer> free = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (open[i] == 0) free.offer(i);
    var order = new ArrayList<Integer>();
    while (!free.isEmpty()) {
        int c = free.poll();
        order.add(c);
        for (int w : next.get(c)) if (--open[w] == 0) free.offer(w);
    }
    return order.size() == n ? order : List.of();
}
System.out.println(plan(4, new int[][]{{1, 0}, {2, 0}, {3, 1}, {3, 2}}) + " "
        + plan(2, new int[][]{{1, 0}, {0, 1}}));
```
**Output**:
```
[0, 1, 2, 3] []
```

### 11.8 Which Data Structure?

| Requirement | Choice | Reason |
|---|---|---|
| Find a patient by ID | `HashMap` | O(1) |
| All appointments between 9 and 12 o'clock, sorted | `TreeMap.subMap` | Sorted, ranges in O(log n) |
| Always treat the most urgent patient next | `PriorityQueue` | Smallest or largest first |
| Treat in the order of arrival | `ArrayDeque` | FIFO |
| Suggest names while typing | Trie, or `TreeMap.subMap` with the prefix | Prefix search |
| Was this message already processed? | `HashSet` (in production a unique key in the database) | O(1) |
| The last 100 opened charts | `LinkedHashMap` with access order | LRU |
| In which order may the tables be deleted? | Graph, topological sort | Dependencies |

```java
var plan = new TreeMap<>(Map.of("08:30", "Asha", "09:15", "Ravi", "10:40", "Bina", "12:05", "Dev"));
System.out.println(plan.subMap("09:00", "12:00") + " next after 11:00: " + plan.higherEntry("11:00"));

record Case(String name, int urgency, int arrival) {}
var er = new PriorityQueue<Case>(Comparator.comparingInt(Case::urgency).thenComparingInt(Case::arrival));
er.addAll(List.of(new Case("cold", 5, 1), new Case("heart", 1, 2), new Case("arm", 3, 3),
        new Case("stroke", 1, 4)));
var order = new StringJoiner(", ");
while (!er.isEmpty()) order.add(er.poll().name());
System.out.println(order);
```
**Output**:
```
{09:15=Ravi, 10:40=Bina} next after 11:00: 12:05=Dev
heart, stroke, arm, cold
```

A `PriorityQueue` is not stable. Without the second criterion `arrival`, the order of "heart" and "stroke" would not be guaranteed.

### 11.9 Word Ladder: BFS Without a Visible Graph

**Task**: change "hit" into "cog". In each step you may change one letter, and each word must be in the list. How many words does the shortest chain have?

"Shortest" and "steps of equal cost" mean BFS. The words are the nodes, and there is an edge if two words differ in one letter. You do not have to build this graph: the neighbours are calculated when they are needed.

```java
static int ladder(String from, String to, List<String> words) {
    var left = new HashSet<>(words);                        // not visited yet
    Queue<String> q = new ArrayDeque<>(List.of(from));
    for (int length = 1; !q.isEmpty(); length++)
        for (int s = q.size(); s > 0; s--) {
            String w = q.poll();
            if (w.equals(to)) return length;
            char[] c = w.toCharArray();
            for (int i = 0; i < c.length; i++) {
                char old = c[i];
                for (char x = 'a'; x <= 'z'; x++) {
                    c[i] = x;
                    String next = new String(c);
                    if (left.remove(next)) q.offer(next);    // remove = "mark as visited"
                }
                c[i] = old;
            }
        }
    return 0;
}
System.out.println(ladder("hit", "cog", List.of("hot", "dot", "dog", "lot", "log", "cog")) + " "
        + ladder("hit", "cog", List.of("hot", "dot")));
```
**Output**:
```
5 0
```

The chain is hit → hot → dot → dog → cog. Recognising a hidden graph is a skill of its own: grids, words, and states of a game are the usual cases.

---

## 12. Common Mistakes & Anti-Patterns

### Mistake 1: `(l + r) / 2`

It overflows for large indexes. ✅ `l + (r - l) / 2`. This error was in the JDK itself until Java 6.

### Mistake 2: Mixing the Two Binary Search Templates

`while (l < r)` together with `r = m - 1` misses elements. `while (l <= r)` with `r = m` never ends. ✅ Learn both as complete units (section 6.2).

### Mistake 3: Validating a Search Tree Only With the Children

✅ Pass limits downwards, or check that inorder is increasing.

### Mistake 4: Reading `q.size()` in the Loop Condition

```java
static List<Integer> firstLevel(boolean saved) {             // node x has the children 2x and 2x + 1
    Queue<Integer> q = new ArrayDeque<>(List.of(1));
    var level = new ArrayList<Integer>();
    int size = q.size();
    for (int i = 0; i < (saved ? size : q.size()); i++) {
        int x = q.poll();
        level.add(x);
        if (x < 4) { q.offer(2 * x); q.offer(2 * x + 1); }
    }
    return level;
}
System.out.println("size saved: " + firstLevel(true) + ", size read again: " + firstLevel(false));
```
**Output**:
```
size saved: [1], size read again: [1, 2, 3, 4]
```

The size changes during the loop, so the levels are mixed up. ✅ Save the size first.

### Mistake 5: Forgetting `visited` in a Graph

In a tree there are no cycles, in a graph there are. ✅ Mark a node when it **enters** the queue. Marking when it leaves puts the same node into the queue several times.

### Mistake 6: Dijkstra With Negative Weights

The result is simply wrong, without an error message. ✅ Bellman–Ford.

### Mistake 7: A `Comparator` With Subtraction

`(a, b) -> a - b` overflows. ✅ `Integer.compare` or `Comparator.comparingInt`.

### Mistake 8: Printing a `PriorityQueue` and Expecting Sorted Values

`toString` and the iterator show the internal array. ✅ `poll()` until it is empty.

### Mistake 9: Changing an Object That Is a Key

```java
var key = new ArrayList<>(List.of(1, 2));
var map = new HashMap<List<Integer>, String>(Map.of(key, "found"));
key.add(3);
System.out.println(map.get(key) + " " + map.get(List.of(1, 2)) + ", size " + map.size());
```
**Output**:
```
null null, size 1
```

The hash code has changed, and the entry is unreachable in both ways. ✅ Immutable keys.

### Mistake 10: Naming the Average as a Guarantee

"`HashMap` is O(1)" and "quicksort is O(n log n)" are averages. ✅ Say "on average", and be able to name the worst case.

---

## 13. Interview Questions & Answers

### Category A: Queues and Trees (10 Questions)

---

**Q1 🟢: What is the difference between a stack and a queue?**

**Answer**: A stack is LIFO, a queue is FIFO. DFS uses a stack, BFS a queue. In Java, `ArrayDeque` is a good implementation of both.

---

**Q2 🟡: How do you distinguish full and empty in a circular queue?**

**Answer**: If front and rear are equal, it could be both. So I either store the number of elements or leave one place free, and then "full" means `(rear + 1) % n == front`.

---

**Q3 🟡: How do you build a queue with two stacks?**

**Answer**: One for adding, one for removing. If the second one is empty, I move everything from the first one over, which reverses the order. Each element is moved once, so removing is O(1) amortized.

---

**Q4 🟢: Name the traversals of a binary tree.**

**Answer**: Preorder: root, left, right. Inorder: left, root, right. Postorder: left, right, root. Level order goes level by level with a queue. All of them are O(n).

---

**Q5 🟡: How do you write inorder without recursion?**

**Answer**: With a stack. I go left as far as possible and push every node. Then I pop one, visit it, and continue with its right child. The loop runs while there is a current node or the stack is not empty.

---

**Q6 🟢: How do you calculate the height of a tree?**

**Answer**: 0 for an empty tree, otherwise 1 plus the larger height of the two subtrees. O(n) time and O(h) space. I say whether I count nodes or edges.

---

**Q7 🟡: How do you check whether a tree is balanced in O(n)?**

**Answer**: One method returns the height from below, or −1 as soon as a subtree is not balanced. Calling the height for each node separately would be O(n²).

---

**Q8 🟡: How do you find the lowest common ancestor?**

**Answer**: Recursively: if the node is empty, p or q, I return it. If both subtrees return something, the current node is the answer, otherwise I pass on the one result. In a search tree it is simpler: I go down until p and q are on different sides.

---

**Q9 🟡: How do you get the right view of a tree?**

**Answer**: Level order, and from each level I take the last node. The left view takes the first one. For the top and bottom view, I also store the column of each node: left is minus one, right is plus one.

---

**Q10 🔴: What is the diameter of a tree?**

**Answer**: The longest path between any two nodes. For each node, it is the height on the left plus the height on the right. I calculate the height from below and remember the maximum on the way, so O(n).

### Category B: Search Trees (6 Questions)

---

**Q11 🟢: What is a binary search tree?**

**Answer**: A tree in which everything on the left is smaller and everything on the right is larger than the node, for every node. Inorder gives the values in sorted order. Search, insert and delete are O(h).

---

**Q12 🟡: How do you validate a search tree?**

**Answer**: With limits that become narrower on the way down, or with inorder, which must be strictly increasing. Comparing only with the direct children is wrong.

---

**Q13 🟡: How do you delete a node with two children?**

**Answer**: I replace its value with the inorder successor, the smallest value of the right subtree, and delete that one there. It has at most one child, so this is a simple case.

---

**Q14 🟡: What happens if you insert sorted values into a simple search tree?**

**Answer**: It degenerates into a list, and all operations become O(n). Self-balancing trees prevent this.

---

**Q15 🔴: Compare AVL and Red-Black trees.**

**Answer**: AVL is balanced more strictly, so searching is slightly faster, but changes need more rotations. Red-Black allows up to twice the best height and changes faster. Java uses Red-Black in `TreeMap`, `TreeSet` and for full buckets of `HashMap`.

---

**Q16 🔴: Why does a database use a B+ tree and not a binary tree?**

**Answer**: Reading a page from disk is expensive. A B+ tree has hundreds of keys per page, so it is only three or four levels deep. All data pointers are in the leaves, which are connected, so ranges can be read one after the other.

### Category C: Sorting (9 Questions)

---

**Q17 🟢: What does "stable" mean, and why is it important?**

**Answer**: Equal elements keep their order. This allows sorting by several criteria one after the other. Merge sort and insertion sort are stable, quicksort and heap sort are not.

---

**Q18 🟢: Explain merge sort.**

**Answer**: I divide the array into halves until one element is left, and then merge sorted halves. There are log n levels with n steps each, so O(n log n) in every case. It is stable but needs O(n) memory.

---

**Q19 🟢: Explain quicksort.**

**Answer**: I choose a pivot and move smaller values to its left and larger ones to its right. Then the pivot is at its final place, and I sort both sides. On average O(n log n), in place, not stable.

---

**Q20 🟡: When does quicksort become O(n²), and how do you prevent it?**

**Answer**: If the pivot is always the smallest or largest value, for example the last element of sorted input. A random pivot or the median of three prevents it. Java also changes to heap sort if the recursion gets too deep.

---

**Q21 🟡: Merge sort or quicksort?**

**Answer**: Quicksort for primitive values in memory: in place and fast because of the CPU cache. Merge sort if I need stability or a guaranteed time, for linked lists, and for data that does not fit into memory.

---

**Q22 🟡: Which algorithm does Java use?**

**Answer**: Dual-pivot quicksort for primitive values, TimSort for objects. TimSort is a stable mixture of merge sort and insertion sort, and it is nearly linear for partly sorted data.

---

**Q23 🟡: When is insertion sort a good choice?**

**Answer**: For small or nearly sorted arrays. It has little overhead and is O(n) in the best case. That is why library algorithms use it for small parts.

---

**Q24 🔴: Can sorting be faster than O(n log n)?**

**Answer**: Not by comparing. n! possible orders need at least log₂(n!) comparisons, which is about n log n. Counting sort and radix sort do not compare and are linear, but only for whole numbers in a limited range.

---

**Q25 🟡: How do you sort 10 GB of data with 1 GB of memory?**

**Answer**: External merge sort: read parts that fit into memory, sort them, write them to files. Then merge all files at the same time with a heap that always gives the smallest value.

### Category D: Searching and Hashing (10 Questions)

---

**Q26 🟢: What does binary search need, and how fast is it?**

**Answer**: Sorted data with access by index. Each comparison halves the range, so O(log n). A billion elements need about 30 steps.

---

**Q27 🟡: How do you find the first and last occurrence of a value?**

**Answer**: With two border searches: the first index with `a[i] >= x`, and the first index with `a[i] > x`, minus one. The difference of the two is the number of occurrences. O(log n).

---

**Q28 🟡: How do you search in a rotated sorted array?**

**Answer**: One of the two halves is always sorted. I check which one, and whether the target lies in its range. If yes, I go there, otherwise to the other side. O(log n) without duplicates.

---

**Q29 🔴: What is "binary search on the answer"?**

**Answer**: I do not search in the data but in the range of possible results, for example the capacity of a truck. A check says whether a value is enough. It works if the check is monotonic: once true, always true for larger values.

---

**Q30 🟡: Iterative or recursive binary search?**

**Answer**: Both are O(log n) in time. The iterative version needs O(1) memory, the recursive one O(log n) for the stack. I write the iterative one. The middle is `l + (r - l) / 2`, so that nothing overflows.

---

**Q31 🟢: What is a collision, and how is it handled?**

**Answer**: Two keys lead to the same bucket. With chaining, a bucket contains a list, as in `HashMap`. With open addressing, the entry goes to another free place in the array, by linear or quadratic probing or double hashing.

---

**Q32 🟡: What is the load factor?**

**Answer**: Entries divided by buckets. If it goes above the limit, 0.75 in `HashMap`, the table is doubled and all entries are divided again. Less would waste memory, more would increase the collisions.

---

**Q33 🟢: How do you solve "two sum"?**

**Answer**: One pass with a `HashMap` from the value to its index. For each element, I look for the partner `target − x` and only then store the element itself. O(n) time and O(n) space. For a sorted array, two pointers need only O(1) space.

---

**Q34 🟡: How do you find the k most frequent elements?**

**Answer**: Count with a `HashMap`, then a min-heap of size k: O(n log k). Alternatively, buckets by frequency in O(n), because no frequency can be larger than n.

---

**Q35 🔴: How do you find the longest consecutive sequence in O(n)?**

**Answer**: All numbers go into a `HashSet`. I start counting only at numbers without a predecessor. So each number is visited at most twice, although there is a loop in the loop.

### Category E: Graphs, Heaps, Tries (11 Questions)

---

**Q36 🟢: What is the difference between BFS and DFS?**

**Answer**: BFS goes level by level with a queue and finds the shortest path without weights. DFS goes deep first with a stack or recursion and fits cycles, components and topological sorting. Both are O(V + E).

---

**Q37 🟡: Matrix or list for a graph?**

**Answer**: The list needs O(V + E) memory and is right for most graphs, because they have few edges. The matrix needs O(V²) but answers "is there an edge?" in O(1), which is good for dense graphs.

---

**Q38 🟡: How do you count the islands in a grid?**

**Answer**: I go through all cells. For each land cell that has not been visited, I count one island and mark the whole island with DFS or BFS over the four neighbours. Each cell is visited a constant number of times, so O(rows × columns).

---

**Q39 🟡: How do you detect a cycle in a directed graph?**

**Answer**: DFS with three states: new, on the current way, finished. An edge to a node on the current way is a cycle. An edge to a finished node is not. Alternatively Kahn's algorithm: if some nodes are left over, there is a cycle.

---

**Q40 🟡: What is a topological sort?**

**Answer**: An order of a directed graph without cycles in which every node comes after its dependencies. Kahn's algorithm takes nodes with in-degree 0 again and again. Example: the build order of Maven modules.

---

**Q41 🔴: Explain Dijkstra.**

**Answer**: The start has the distance 0, all others infinity. I always take the node with the smallest distance from a priority queue and check whether the way over it is shorter for its neighbours. It needs weights that are not negative. O(E log V).

---

**Q42 🟡: How does a heap work?**

**Answer**: It is a complete binary tree in an array, and each parent is smaller than its children. Adding puts the value at the end and lets it rise, removing replaces the root with the last value and lets it sink. Both are O(log n), and looking at the smallest is O(1).

---

**Q43 🟡: How do you find the k-th largest element?**

**Answer**: With a min-heap of size k: O(n log k). The smallest of the k largest is on top. Quickselect is O(n) on average. Sorting is O(n log n) and the simplest.

---

**Q44 🔴: What is the difference between Prim and Kruskal?**

**Answer**: Both find a minimum spanning tree. Prim grows one tree and always adds the cheapest edge that leads out of it. Kruskal sorts all edges and takes the cheapest one that does not close a cycle, which it checks with union-find.

---

**Q45 🔴: How do you find the median of a stream?**

**Answer**: Two heaps: a max-heap with the smaller half and a min-heap with the larger half, equal in size or with a difference of one. The median is on top. Adding is O(log n), reading O(1).

---

**Q46 🟡: What is a trie good for?**

**Answer**: For searching by prefix, such as autocomplete. Inserting and searching need O(m) for a word with m letters, no matter how many words there are. A `HashMap` cannot search by prefix.

### Category F: Predict the Output (10 Questions)

---

**Q47 🟡: Predict the output — which traversal is this?**
```java
static void walk(TreeNode n) {
    if (n == null) return;
    walk(n.right);
    System.out.print(n.val + " ");
    walk(n.left);
}
walk(TreeNode.of(4, 2, 6, 1, 3, 5, 7));
```
**Answer**:
```
7 6 5 4 3 2 1 
```

Inorder with the sides exchanged gives a search tree in **descending** order. This is useful for "the k-th largest".

---

**Q48 🟡: Predict the output — a `PriorityQueue`:**
```java
var pq = new PriorityQueue<String>(Comparator.comparingInt(String::length).reversed());
Collections.addAll(pq, "a", "ccc", "bb");
System.out.println(pq.poll() + pq.poll() + pq.size());
```
**Answer**:
```
cccbb1
```

Reversed, so the longest string comes first. After two calls of `poll`, one element is left.

---

**Q49 🔴: Predict the output — `binarySearch` on unsorted data:**
```java
int[] a = {5, 1, 4, 2, 3};
System.out.println(Arrays.binarySearch(a, 5) + " " + Arrays.binarySearch(a, 4));
```
**Answer**:
```
-6 2
```

No exception, only a wrong answer for 5: the middle is 4, so the search goes to the right and never sees index 0. The result for unsorted data is undefined.

---

**Q50 🔴: Predict the output — the insertion point:**
```java
int[] a = {10, 20, 30};
System.out.println(Arrays.binarySearch(a, 5) + " " + Arrays.binarySearch(a, 25) + " "
        + Arrays.binarySearch(a, 99));
```
**Answer**:
```
-1 -3 -4
```

`-(insertion point) - 1`. The −1 is needed because "insert at 0" could not be distinguished from "found at 0".

---

**Q51 🟡: Predict the output — the views of a map:**
```java
var tree = new TreeMap<>(Map.of(5, "e", 1, "a", 3, "c"));
System.out.println(tree.firstKey() + " " + tree.floorKey(4) + " " + tree.ceilingKey(4) + " "
        + tree.headMap(3) + " " + tree.lowerKey(1));
```
**Answer**:
```
1 3 5 {1=a} null
```

`headMap(3)` does not include 3. There is no key below 1, so `lowerKey` returns `null`.

---

**Q52 🔴: Predict the output — how many partitions?**
```java
class Count { static int calls; }
static void qs(int[] a, int l, int r) {
    if (l >= r) return;
    Count.calls++;
    int pivot = a[r], i = l;
    for (int j = l; j < r; j++) if (a[j] < pivot) { int t = a[i]; a[i++] = a[j]; a[j] = t; }
    a[r] = a[i]; a[i] = pivot;
    qs(a, l, i - 1); qs(a, i + 1, r);
}
qs(new int[]{1, 2, 3, 4, 5, 6, 7, 8}, 0, 7);
System.out.println(Count.calls);
```
**Answer**:
```
7
```

The array is sorted, and the last element is the pivot. Each partition removes only one element. With a good pivot, 4 or 5 would be enough.

---

**Q53 🟡: Predict the output — an unstable selection sort:**
```java
String[] a = {"5a", "5b", "1"};
for (int i = 0; i < a.length - 1; i++) {
    int min = i;
    for (int j = i + 1; j < a.length; j++) if (a[j].charAt(0) < a[min].charAt(0)) min = j;
    String t = a[i]; a[i] = a[min]; a[min] = t;
}
System.out.println(Arrays.toString(a));
```
**Answer**:
```
[1, 5b, 5a]
```

The swap with "1" carries "5a" behind "5b".

---

**Q54 🔴: Predict the output — `hashCode` without `equals`:**
```java
class Id { final int v; Id(int v) { this.v = v; } @Override public int hashCode() { return v; } }
var set = new HashSet<>(List.of(new Id(1), new Id(2)));
System.out.println(set.contains(new Id(1)) + " " + set.add(new Id(1)) + " " + set.size());
```
**Answer**:
```
false true 3
```

The right bucket is found, but without `equals` the two objects are different. Both methods belong together (Day 3).

---

**Q55 🟡: Predict the output — BFS or DFS?**
```java
var next = Map.of(1, List.of(2, 3), 2, List.of(4), 3, List.of(5), 4, List.<Integer>of(), 5, List.<Integer>of());
for (boolean queue : new boolean[]{true, false}) {
    var d = new ArrayDeque<>(List.of(1)); var out = new StringBuilder();
    while (!d.isEmpty()) { int v = queue ? d.pollFirst() : d.pollLast(); out.append(v); d.addAll(next.get(v)); }
    System.out.print(out + " ");
}
```
**Answer**:
```
12345 13524 
```

The same loop: taking from the front gives BFS, taking from the back gives DFS. DFS starts with 3 here, because it was added last.

---

**Q56 🟡: Predict the output — the shape after deleting:**
```java
static TreeNode delete(TreeNode n, int v) {
    if (n == null) return null;
    if (v < n.val) n.left = delete(n.left, v);
    else if (v > n.val) n.right = delete(n.right, v);
    else if (n.left == null) return n.right;
    else if (n.right == null) return n.left;
    else {
        TreeNode s = n.right;
        while (s.left != null) s = s.left;
        n.val = s.val;
        n.right = delete(n.right, s.val);
    }
    return n;
}
TreeNode t = delete(TreeNode.of(5, 3, 8, 2, 4, 7, 9), 5);
System.out.println(t.val + " " + t.left.val + " " + t.right.val + " " + t.right.left);
```
**Answer**:
```
7 3 8 null
```

7 is the inorder successor of 5. It moves to the root and disappears from its old place.

---

> [!TIP]
> **Day 20 Completion Checklist** ✅
> - [ ] Can write the overview table from memory
> - [ ] Can explain a circular queue and a queue made of two stacks
> - [ ] Can write all three traversals with recursion, and inorder with a stack
> - [ ] Know the level order template with `size`
> - [ ] Use the recipe "empty – left and right – combine" for tree problems
> - [ ] Can find the lowest common ancestor in a tree and in a search tree
> - [ ] Can delete from a search tree and name the three cases
> - [ ] Can validate a search tree with limits
> - [ ] Can name the rules of a Red-Black tree and where Java uses it
> - [ ] Can write merge sort and quicksort without looking
> - [ ] Know the comparison table: time, space, stable
> - [ ] Know both templates of binary search
> - [ ] Can explain chaining, open addressing and the load factor
> - [ ] Can solve two sum and longest consecutive sequence
> - [ ] Can write BFS and DFS and know when to use which
> - [ ] Can explain cycle detection and topological sorting
> - [ ] Know which shortest path algorithm fits which weights
> - [ ] Can explain how a heap works and solve "k-th largest"
> - [ ] Can explain a trie and one use
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 21)**: Design Patterns — all 23 patterns of the "Gang of Four", with Java code, where Spring uses them, and when you should not use them 🚀
