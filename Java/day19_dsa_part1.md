# 📘 Day 19 — DSA Part 1: Complexity, Arrays, Strings, Linked Lists, Stacks

**Duration**: ~5 hours
**Goal**: Recognise the pattern behind a problem, write the solution without help, and say its time and space complexity. The stretch parts (recursion, backtracking, bits) come at the end.

---

## 📑 Table of Contents

1. [Time and Space Complexity](#1-time-and-space-complexity)
   - 1.1 What Big O Says · 1.2 The Important Classes · 1.3 Reading Loops · 1.4 Reading Recursion
   - 1.5 Best, Average, Worst · 1.6 Amortized Cost · 1.7 Space
2. [Arrays](#2-arrays)
   - 2.1 Basics: Reverse, Rotate, Move Zeros · 2.2 Two Pointers · 2.3 Sliding Window · 2.4 Prefix Sums · 2.5 Kadane's Algorithm · 2.6 More Classics
3. [Strings](#3-strings)
   - 3.1 Basics · 3.2 Palindromes · 3.3 Anagrams · 3.4 Longest Substring Without Repeating Characters · 3.5 Prefix and Compression · 3.6 Conversions · 3.7 Searching for a Text: the Simple Way and KMP
4. [Linked Lists](#4-linked-lists)
   - 4.1 The Structure · 4.2 Insert, Delete, Search · 4.3 Reverse · 4.4 Slow and Fast Pointer · 4.5 Merge, Remove, Compare · 4.6 More Problems · 4.7 Doubly and Circular Lists
5. [Stacks](#5-stacks)
   - 5.1 Two Implementations · 5.2 Balanced Parentheses · 5.3 The Monotonic Stack · 5.4 Min Stack · 5.5 Expressions · 5.6 More Problems
6. [Recursion and Backtracking (Stretch)](#6-recursion-and-backtracking-stretch)
   - 6.1 How Recursion Works · 6.2 Classic Exercises · 6.3 Backtracking: Try, Check, Undo · 6.4 Backtracking on a Grid
7. [Bit Manipulation (Stretch)](#7-bit-manipulation-stretch)
   - 7.1 Operators · 7.2 Tricks · 7.3 Problems With XOR
8. [How to Behave in a Coding Round](#8-how-to-behave-in-a-coding-round)
   - 8.1 Six Steps · 8.2 Which Pattern Fits? · 8.3 A Complete Example
9. [Practice — Solved](#9-practice--solved)
10. [Common Mistakes & Anti-Patterns (10)](#10-common-mistakes--anti-patterns)
11. [Interview Questions & Answers (55+)](#11-interview-questions--answers)

> [!NOTE]
> Every output in this file comes from running the code on Java 21. Snippets show methods and calls without the surrounding class. For practice: read the problem, **stop**, write your own solution on paper, and only then compare.

---

## 1. Time and Space Complexity

### 1.1 What Big O Says

Big O describes **how the work grows** when the input grows. It does not say how many seconds a program needs.

Think of looking for a name in a phone book with *n* pages. Reading page by page is O(n): twice the pages, twice the work. Opening it in the middle and throwing away the wrong half is O(log n): twice the pages, only **one** more step.

Two rules make it simple:

| Rule | Example | Result |
|---|---|---|
| Drop constant factors | 3n steps | O(n) |
| Keep only the fastest growing part | n² + 100n + 5000 | O(n²) |

But different inputs stay separate: a loop over patients and then a loop over wards is O(p + w), not O(n).

### 1.2 The Important Classes

```java
System.out.printf("%8s %8s %10s %12s %14s%n", "n", "log n", "n log n", "n²", "2ⁿ");
for (int n : new int[]{8, 16, 32, 1024, 1_000_000}) {
    double log = Math.log(n) / Math.log(2);
    String exp = n <= 32 ? String.valueOf(1L << n) : "far too many";
    System.out.printf("%8d %8.0f %10.0f %12d %14s%n", n, log, n * log, (long) n * n, exp);
}
```
**Output**:
```
       n    log n    n log n           n²             2ⁿ
       8        3         24           64            256
      16        4         64          256          65536
      32        5        160         1024     4294967296
    1024       10      10240      1048576   far too many
 1000000       20   19931569 1000000000000   far too many
```

| Class | Name | Typical example |
|---|---|---|
| O(1) | constant | `array[i]`, `HashMap.get` (average), `push`, `pop` |
| O(log n) | logarithmic | Binary search, `TreeMap.get` |
| O(n) | linear | One loop, sliding window |
| O(n log n) | "n log n" | Good sorting algorithms |
| O(n²) | quadratic | Two nested loops over all pairs |
| O(2ⁿ) | exponential | All subsets, naive Fibonacci |
| O(n!) | factorial | All permutations |

**From the limits to the solution.** Coding tests state how large *n* can be. A computer does roughly 10⁸ simple steps per second, so the limit tells you which class is expected:

| n up to | Good enough |
|---|---|
| 10–12 | O(n!) |
| 20–25 | O(2ⁿ) |
| 500 | O(n³) |
| 5,000 | O(n²) |
| 100,000–1,000,000 | O(n log n) or O(n) |
| 10⁹ and more | O(log n) or O(1) |

### 1.3 Reading Loops

Counting the steps is better than guessing:

```java
static int single(int n)     { int c = 0; for (int i = 0; i < n; i++) c++; return c; }
static int nested(int n)     {
    int c = 0;
    for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) c++;
    return c;
}
static int triangle(int n)   {
    int c = 0;
    for (int i = 0; i < n; i++) for (int j = i + 1; j < n; j++) c++;
    return c;
}
static int halving(int n)    { int c = 0; for (int i = n; i > 1; i /= 2) c++; return c; }
static int mixed(int n)      {
    int c = 0;
    for (int i = 0; i < n; i++) for (int j = 1; j < n; j *= 2) c++;
    return c;
}
static int harmless(int n)   {
    int c = 0;
    for (int i = 0; i < n; i++) for (int j = 0; j < 5; j++) c++;
    return c;
}

System.out.printf("%-10s %8s %8s  %s%n", "", "n=100", "n=200", "class");
System.out.printf("%-10s %8d %8d  O(n)%n",       "single",   single(100),   single(200));
System.out.printf("%-10s %8d %8d  O(n²)%n",      "nested",   nested(100),   nested(200));
System.out.printf("%-10s %8d %8d  O(n²)%n",      "triangle", triangle(100), triangle(200));
System.out.printf("%-10s %8d %8d  O(log n)%n",   "halving",  halving(100),  halving(200));
System.out.printf("%-10s %8d %8d  O(n log n)%n", "mixed",    mixed(100),    mixed(200));
System.out.printf("%-10s %8d %8d  O(n)%n",       "harmless", harmless(100), harmless(200));
```
**Output**:
```
              n=100    n=200  class
single          100      200  O(n)
nested        10000    40000  O(n²)
triangle       4950    19900  O(n²)
halving           6        7  O(log n)
mixed           700     1600  O(n log n)
harmless        500     1000  O(n)
```

When *n* doubles: O(n) doubles, O(n²) becomes four times as much, O(log n) grows by one.

> [!CAUTION]
> Two nested loops are **not always** O(n²). In a sliding window (section 2.3), the inner `while` loop runs at most *n* times **in total**, not per round. So the whole thing is O(n). Always ask: "How often does the inner line run altogether?"

Hidden loops count too. `list.contains(x)`, `string.substring(…)`, `s1 + s2` and `list.remove(0)` are each O(n). Inside a loop they make O(n²).

### 1.4 Reading Recursion

Draw the tree of calls and count its nodes.

```
 fib(5)                                       binary search(16)
 ├── fib(4)                                   └── (8)
 │   ├── fib(3) …                                 └── (4)
 │   └── fib(2) …                                     └── (2)
 └── fib(3)                                               └── (1)
     ├── fib(2) …
     └── fib(1)                               one call per level → O(log n)
 two calls per level → about 2ⁿ nodes
```

| Pattern | Example | Time |
|---|---|---|
| One call with n − 1 | Factorial | O(n) |
| One call with n / 2 | Binary search | O(log n) |
| Two calls with n / 2, plus O(n) work | Merge sort | O(n log n) |
| Two calls with n − 1 | Subsets, Tower of Hanoi | O(2ⁿ) |

```java
class Counter { static long calls; }
static long fib(int n) {
    Counter.calls++;
    return n < 2 ? n : fib(n - 1) + fib(n - 2);
}
static long fibMemo(int n, long[] memo) {
    Counter.calls++;
    if (n < 2) return n;
    if (memo[n] != 0) return memo[n];                       // already known
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}
for (int n : new int[]{10, 20, 30}) {
    Counter.calls = 0; long result = fib(n); long slow = Counter.calls;
    Counter.calls = 0; fibMemo(n, new long[n + 1]);
    System.out.printf("fib(%d) = %d: %,d calls, with memory %d calls%n", n, result, slow, Counter.calls);
}
```
**Output**:
```
fib(10) = 55: 177 calls, with memory 19 calls
fib(20) = 6765: 21,891 calls, with memory 39 calls
fib(30) = 832040: 2,692,537 calls, with memory 59 calls
```

Remembering the results turns exponential into linear. This idea is called *memoization* and leads to dynamic programming (Day 22).

### 1.5 Best, Average, Worst

Linear search for a value:

| Case | When | Cost |
|---|---|---|
| Best | It is the first element | O(1) |
| Average | Somewhere in the middle | n/2 → O(n) |
| Worst | The last one, or missing | O(n) |

In an interview, give the **worst case**, unless the average is the usual answer. The two well-known exceptions are `HashMap` (average O(1), worst O(log n) since Java 8 through tree bins) and quicksort (average O(n log n), worst O(n²)).

### 1.6 Amortized Cost

`ArrayList.add` is usually O(1). But when the array is full, all elements are copied, and this one call is O(n). Is `add` slow? Let us count all copies:

```java
int capacity = 10, copies = 0, resizes = 0;
for (int size = 0; size < 1_000_000; size++) {
    if (size == capacity) {
        copies += size;                                     // copy everything into a larger array
        capacity += capacity / 2;                           // ArrayList grows by 50 %
        resizes++;
    }
}
System.out.printf("1,000,000 adds: %d resizes, %,d copies, %.2f copies per add%n", resizes, copies,
        copies / 1_000_000.0);

long fixed = 0;
for (int size = 10; size < 1_000_000; size += 10) fixed += size;      // growing by 10 each time
System.out.printf("growing by a fixed 10 instead: %,d copies%n", fixed);
```
**Output**:
```
1,000,000 adds: 29 resizes, 2,430,972 copies, 2.43 copies per add
growing by a fixed 10 instead: 49,999,500,000 copies
```

Spread over all calls, each `add` costs a small constant. This is **amortized O(1)**. It works only because the array grows by a **factor**. With a fixed step it would be O(n) per call.

It is like a monthly bus ticket: expensive on one day, but cheap per trip.

### 1.7 Space

**Auxiliary space** is the additional memory an algorithm needs. **Total space** also includes the input. Interviewers usually mean the auxiliary space.

| Code | Auxiliary space |
|---|---|
| A few variables | O(1) |
| A copy of the array, a `HashSet` of all elements | O(n) |
| A `StringBuilder` for the result | O(n) (say whether you count the result) |
| **Recursion with depth d** | O(d), because each call needs a frame on the stack |

The last line is forgotten most often. Reversing a list recursively looks like O(1), but it needs O(n) stack.

> [!TIP]
> **From Your Project**: Complexity also explains database problems. A correlated subquery that reads a table once per row is a nested loop, O(n²). The rewrite with a CTE and a JOIN (your Supply Chain procedure, 45 s → 2 s) reads each table about once. And an index turns O(n) reading into an O(log n) search. Say it this way, and the interviewer sees that you connect theory and practice.

---

## 2. Arrays

### 2.1 Basics: Reverse, Rotate, Move Zeros

**Reverse**: two pointers from both ends, swap, move inwards.

```java
static void reverse(int[] a, int left, int right) {
    while (left < right) {
        int t = a[left];
        a[left++] = a[right];
        a[right--] = t;
    }
}
int[] a = {1, 2, 3, 4, 5};
reverse(a, 0, a.length - 1);
System.out.println(Arrays.toString(a));
```
**Output**:
```
[5, 4, 3, 2, 1]
```

Time O(n), space O(1).

**Rotate right by k**: `[1,2,3,4,5]` with k = 2 becomes `[4,5,1,2,3]`. The elegant solution uses three reversals:

```
 1 2 3 4 5      start, k = 2
 5 4 3 2 1      reverse everything
 4 5 3 2 1      reverse the first k
 4 5 1 2 3      reverse the rest
```

```java
static void rotateRight(int[] a, int k) {
    int n = a.length;
    if (n == 0) return;
    k = ((k % n) + n) % n;                                  // k can be larger than n, or negative (= left)
    reverse(a, 0, n - 1);
    reverse(a, 0, k - 1);
    reverse(a, k, n - 1);
}
for (int k : new int[]{2, 7, -1}) {
    int[] x = {1, 2, 3, 4, 5};
    rotateRight(x, k);
    System.out.println("k = " + k + " → " + Arrays.toString(x));
}
```
**Output**:
```
k = 2 → [4, 5, 1, 2, 3]
k = 7 → [4, 5, 1, 2, 3]
k = -1 → [2, 3, 4, 5, 1]
```

Time O(n), space O(1). The simple version with a second array, `b[(i + k) % n] = a[i]`, also needs O(n) time, but O(n) space. Mention it first, then improve it.

**Move zeros to the end** and keep the order of the others. One pointer reads, one pointer writes:

```java
static void moveZeros(int[] a) {
    int write = 0;
    for (int read = 0; read < a.length; read++) {
        if (a[read] != 0) {
            int t = a[write];
            a[write++] = a[read];
            a[read] = t;
        }
    }
}
int[] z = {0, 1, 0, 3, 12, 0, 5};
moveZeros(z);
System.out.println(Arrays.toString(z));
```
**Output**:
```
[1, 3, 12, 5, 0, 0, 0]
```

Everything before `write` is finished. This *read/write pointer* idea returns in many problems.

**Largest and second largest** in one pass, a favourite in service-based companies:

```java
static Integer secondLargest(int[] a) {
    Integer first = null, second = null;
    for (int x : a) {
        if (first == null || x > first) { second = first; first = x; }
        else if (x < first && (second == null || x > second)) second = x;      // x < first ignores duplicates
    }
    return second;
}
System.out.println(secondLargest(new int[]{12, 35, 1, 10, 34, 35}));
System.out.println(secondLargest(new int[]{7, 7, 7}));
System.out.println(secondLargest(new int[]{-5, -2, -9}));
```
**Output**:
```
34
null
-5
```

Many solutions start with `0` or `Integer.MIN_VALUE` and fail with negative numbers or equal values. `null` says honestly: "there is none".

### 2.2 Two Pointers

**When?** The array is sorted, or you compare both ends, or you change an array in place. Two nested loops (O(n²)) often become one loop (O(n)).

**Two sum in a sorted array**: find two numbers with a given sum.

```
 [1, 3, 4, 6, 9, 11]   target 13
  L                R    1 + 11 = 12  too small → L moves right
     L             R    3 + 11 = 14  too large → R moves left
     L         R        3 + 9  = 12  too small → L
        L      R        4 + 9  = 13  found
```

```java
static int[] twoSumSorted(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l < r) {
        int sum = a[l] + a[r];
        if (sum == target) return new int[]{l, r};
        if (sum < target) l++;                              // only a larger left value can help
        else r--;                                           // only a smaller right value can help
    }
    return new int[]{-1, -1};
}
System.out.println(Arrays.toString(twoSumSorted(new int[]{1, 3, 4, 6, 9, 11}, 13)));
System.out.println(Arrays.toString(twoSumSorted(new int[]{1, 3, 4}, 100)));
```
**Output**:
```
[2, 4]
[-1, -1]
```

**Why is it safe to throw away a value?** If the smallest remaining value plus the largest one is too small, the smallest one can never be part of a solution. Interviewers like to hear this reason.

For an **unsorted** array, use a `HashMap` (Day 20): O(n) time, O(n) space.

**Three numbers with sum 0**: sort, fix one number, use two pointers for the rest. The difficult part is to skip duplicates:

```java
static List<List<Integer>> threeSum(int[] a) {
    Arrays.sort(a);
    var result = new ArrayList<List<Integer>>();
    for (int i = 0; i < a.length - 2; i++) {
        if (i > 0 && a[i] == a[i - 1]) continue;            // same first number: same results
        int l = i + 1, r = a.length - 1;
        while (l < r) {
            int sum = a[i] + a[l] + a[r];
            if (sum < 0) l++;
            else if (sum > 0) r--;
            else {
                result.add(List.of(a[i], a[l], a[r]));
                while (l < r && a[l] == a[l + 1]) l++;      // skip equal second numbers
                l++;
                r--;
            }
        }
    }
    return result;
}
System.out.println(threeSum(new int[]{-1, 0, 1, 2, -1, -4}));
System.out.println(threeSum(new int[]{0, 0, 0, 0}));
```
**Output**:
```
[[-1, -1, 2], [-1, 0, 1]]
[[0, 0, 0]]
```

Time O(n²), which is the expected answer. The naive version is O(n³).

**Container with most water**: the values are heights of walls. Which two walls hold the most water?

```java
static int maxWater(int[] h) {
    int l = 0, r = h.length - 1, best = 0;
    while (l < r) {
        best = Math.max(best, (r - l) * Math.min(h[l], h[r]));
        if (h[l] < h[r]) l++;  // the lower wall is the limit: only replacing it can help
        else r--;
    }
    return best;
}
System.out.println(maxWater(new int[]{1, 8, 6, 2, 5, 4, 8, 3, 7}));
```
**Output**:
```
49
```

If we moved the higher wall, the width would shrink and the lower wall would still be the limit. So the result could never improve.

**Remove duplicates from a sorted array** in place, and return the new length:

```java
static int removeDuplicates(int[] a) {
    if (a.length == 0) return 0;
    int write = 1;
    for (int read = 1; read < a.length; read++)
        if (a[read] != a[write - 1]) a[write++] = a[read];
    return write;
}
int[] d = {1, 1, 2, 2, 2, 3, 5, 5};
int len = removeDuplicates(d);
System.out.println(len + " " + Arrays.toString(Arrays.copyOf(d, len)));
```
**Output**:
```
4 [1, 2, 3, 5]
```

**Sort colors (Dutch National Flag)**: the array contains only 0, 1 and 2. Sort it in one pass:

```
 [ 0 0 0 | 1 1 1 | ? ? ? ? | 2 2 2 ]
          low     mid     high
 everything before low is 0, between low and mid is 1, after high is 2
```

```java
static void sortColors(int[] a) {
    int low = 0, mid = 0, high = a.length - 1;
    while (mid <= high) {
        if (a[mid] == 0) swap(a, low++, mid++);
        else if (a[mid] == 1) mid++;
        else swap(a, mid, high--);                          // do NOT move mid: the new value is still unknown
    }
}
static void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
int[] c = {2, 0, 2, 1, 1, 0};
sortColors(c);
System.out.println(Arrays.toString(c));
```
**Output**:
```
[0, 0, 1, 1, 2, 2]
```

Time O(n), space O(1). The same idea is the partition step of quicksort (Day 20).

### 2.3 Sliding Window

**When?** You look for the best **continuous** part: "subarray", "substring", "of length k", "longest", "shortest". The window moves over the data, and instead of calculating everything again, you only add the new element and remove the old one.

**Fixed size: largest sum of k neighbours**

```
 [2, 1, 5, 1, 3, 2]   k = 3
 [2  1  5] 1  3  2     8
  2 [1  5  1] 3  2     8 − 2 + 1 = 7
  2  1 [5  1  3] 2     7 − 1 + 3 = 9   ← best
  2  1  5 [1  3  2]    9 − 5 + 2 = 6
```

```java
static int maxSumOfK(int[] a, int k) {
    if (k <= 0 || k > a.length) throw new IllegalArgumentException("k must be between 1 and " + a.length);
    int sum = 0;
    for (int i = 0; i < k; i++) sum += a[i];                // the first window
    int best = sum;
    for (int i = k; i < a.length; i++) {
        sum += a[i] - a[i - k];                             // one comes in, one goes out
        best = Math.max(best, sum);
    }
    return best;
}
System.out.println(maxSumOfK(new int[]{2, 1, 5, 1, 3, 2}, 3));
System.out.println(maxSumOfK(new int[]{-3, -1, -2}, 2));
```
**Output**:
```
9
-3
```

The naive version is O(n · k), this one O(n).

**Variable size: the template.** Nearly all of these problems have the same form:

```
 left = 0
 for right from 0 to n-1:
     take element[right] into the window
     while the window breaks the rule:
         remove element[left];  left++
     update the result
```

**Longest substring with at most k different characters:**

```java
static int longestWithK(String s, int k) {
    var count = new HashMap<Character, Integer>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        count.merge(s.charAt(right), 1, Integer::sum);
        while (count.size() > k) {                          // too many different characters
            char out = s.charAt(left++);
            if (count.merge(out, -1, Integer::sum) == 0) count.remove(out);
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
System.out.println(longestWithK("eceba", 2) + " (ece)");
System.out.println(longestWithK("aabacbebebe", 3) + " (cbebebe)");
```
**Output**:
```
3 (ece)
7 (cbebebe)
```

`left` only moves forward, at most n times in total. So this is O(n), although there is a loop in a loop.

**Shortest subarray with a sum of at least the target** (only positive numbers): here the window shrinks **while it is valid**.

```java
static int minLength(int[] a, int target) {
    int left = 0, sum = 0, best = Integer.MAX_VALUE;
    for (int right = 0; right < a.length; right++) {
        sum += a[right];
        while (sum >= target) {
            best = Math.min(best, right - left + 1);
            sum -= a[left++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
System.out.println(minLength(new int[]{2, 3, 1, 2, 4, 3}, 7));
System.out.println(minLength(new int[]{1, 1, 1}, 10));
```
**Output**:
```
2
0
```

| Looking for | When to shrink | When to update the result |
|---|---|---|
| The **longest** valid window | While it is **invalid** | After shrinking |
| The **shortest** valid window | While it is **valid** | Before each shrink |

**Minimum window substring**: the shortest part of `s` that contains all characters of `t`. It is the hardest problem of this family:

```java
static String minWindow(String s, String t) {
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    int missing = t.length(), left = 0, bestStart = 0, bestLen = Integer.MAX_VALUE;
    for (int right = 0; right < s.length(); right++) {
        if (need[s.charAt(right)]-- > 0) missing--;         // this one was really needed
        while (missing == 0) {                              // valid: try to make it shorter
            if (right - left + 1 < bestLen) { bestLen = right - left + 1; bestStart = left; }
            if (++need[s.charAt(left++)] > 0) missing++;    // now a needed one is gone
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + bestLen);
}
System.out.println(minWindow("ADOBECODEBANC", "ABC"));
System.out.println("'" + minWindow("a", "aa") + "'");
```
**Output**:
```
BANC
''
```

`need[c]` is positive if the character is still missing, and negative if there are too many of it.

> [!CAUTION]
> A sliding window for **sums** only works if all numbers are positive (or zero). With negative numbers, adding an element can make the sum smaller, and shrinking no longer has a predictable effect. Then you need prefix sums.

### 2.4 Prefix Sums

**When?** Many questions about sums of ranges, or "how many subarrays have the sum k", also with negative numbers.

`prefix[i]` is the sum of the first *i* elements. Then the sum from `l` to `r` is `prefix[r + 1] − prefix[l]`:

```
 a       =    [3, 1, 4, 1, 5]
 prefix  = [0, 3, 4, 8, 9, 14]
 sum of a[1..3] = prefix[4] − prefix[1] = 9 − 3 = 6    (1 + 4 + 1)
```

```java
class RangeSum {
    private final long[] prefix;
    RangeSum(int[] a) {
        prefix = new long[a.length + 1];  // one more place: prefix[0] = 0 avoids a special case
        for (int i = 0; i < a.length; i++) prefix[i + 1] = prefix[i] + a[i];
    }
    long sum(int l, int r) { return prefix[r + 1] - prefix[l]; }
}
var rs = new RangeSum(new int[]{3, 1, 4, 1, 5});
System.out.println(rs.sum(1, 3) + " " + rs.sum(0, 4) + " " + rs.sum(2, 2));
```
**Output**:
```
6 14 4
```

Preparation O(n), each question O(1).

**How many subarrays have the sum k?** If the sum up to here is `s`, we need earlier places where the sum was `s − k`. A map counts them:

```java
static int countSubarrays(int[] a, int k) {
    var seen = new HashMap<Integer, Integer>();
    seen.put(0, 1);                                         // the empty beginning
    int sum = 0, count = 0;
    for (int x : a) {
        sum += x;
        count += seen.getOrDefault(sum - k, 0);
        seen.merge(sum, 1, Integer::sum);
    }
    return count;
}
System.out.println(countSubarrays(new int[]{1, 1, 1}, 2));
System.out.println(countSubarrays(new int[]{3, 4, 7, 2, -3, 1, 4, 2}, 7));
```
**Output**:
```
2
4
```

Time O(n), space O(n). `seen.put(0, 1)` is the most forgotten line: without it, subarrays that start at index 0 are missing.

**Product of the array except self**, without division: the product of everything on the left times the product of everything on the right.

```java
static int[] productExceptSelf(int[] a) {
    int n = a.length;
    int[] result = new int[n];
    int left = 1;
    for (int i = 0; i < n; i++) { result[i] = left; left *= a[i]; }
    int right = 1;
    for (int i = n - 1; i >= 0; i--) { result[i] *= right; right *= a[i]; }
    return result;
}
System.out.println(Arrays.toString(productExceptSelf(new int[]{1, 2, 3, 4})));
System.out.println(Arrays.toString(productExceptSelf(new int[]{2, 0, 5})));
```
**Output**:
```
[24, 12, 8, 6]
[0, 10, 0]
```

Why no division? One zero in the array would lead to a division by zero.

### 2.5 Kadane's Algorithm

**Problem**: the largest sum of a continuous part, with negative numbers.

**Idea**: at each element there are only two possibilities. Either it continues the part before it, or it starts a new one. Starting anew is better if the sum before it is negative.

```java
static int maxSubarray(int[] a) {
    int current = a[0], best = a[0];
    for (int i = 1; i < a.length; i++) {
        current = Math.max(a[i], current + a[i]);           // start here, or continue
        best = Math.max(best, current);
    }
    return best;
}
System.out.println(maxSubarray(new int[]{-2, 1, -3, 4, -1, 2, 1, -5, 4}));
System.out.println(maxSubarray(new int[]{-8, -3, -6}));
```
**Output**:
```
6
-3
```

```
 a        -2   1  -3   4  -1   2   1  -5   4
 current  -2   1  -2   4   3   5   6   1   5
 best     -2   1   1   4   4   5   6   6   6
```

Start with `a[0]` and not with `0`. Otherwise an array with only negative numbers gives 0, which is wrong.

**With the position**, a common follow-up question:

```java
static String maxSubarrayRange(int[] a) {
    int current = a[0], best = a[0], start = 0, from = 0, to = 0;
    for (int i = 1; i < a.length; i++) {
        if (current < 0) { current = a[i]; start = i; }     // what we had only makes it worse
        else current += a[i];
        if (current > best) { best = current; from = start; to = i; }
    }
    return best + " from index " + from + " to " + to;
}
System.out.println(maxSubarrayRange(new int[]{-2, 1, -3, 4, -1, 2, 1, -5, 4}));
```
**Output**:
```
6 from index 3 to 6
```

Time O(n), space O(1).

### 2.6 More Classics

**Merge two sorted arrays** into the first one, which has enough space at the end. The trick is to fill it **from the back**:

```java
static void merge(int[] a, int m, int[] b, int n) {
    int i = m - 1, j = n - 1, write = m + n - 1;
    while (j >= 0)                                          // if b is empty, the rest of a is already in place
        a[write--] = (i >= 0 && a[i] > b[j]) ? a[i--] : b[j--];
}
int[] big = {1, 3, 7, 0, 0, 0};
merge(big, 3, new int[]{2, 5, 9}, 3);
System.out.println(Arrays.toString(big));
```
**Output**:
```
[1, 2, 3, 5, 7, 9]
```

From the front, we would overwrite values that we still need.

**Missing number**: the numbers 0 to n, one is missing.

```java
static int missing(int[] a) {
    int n = a.length;
    long expected = (long) n * (n + 1) / 2;                 // long: n * n overflows an int from about 46,000
    long sum = 0;
    for (int x : a) sum += x;
    return (int) (expected - sum);
}
System.out.println(missing(new int[]{3, 0, 1, 4}));
```
**Output**:
```
2
```

The XOR version (section 7.3) cannot overflow at all.

**Majority element (Boyer–Moore)**: one value appears more than n/2 times. Find it with O(1) space.

Imagine an election in which every vote for A cancels a vote for someone else. Who has more than half of the votes is still standing at the end:

```java
static int majority(int[] a) {
    int candidate = a[0], votes = 0;
    for (int x : a) {
        if (votes == 0) candidate = x;
        votes += (x == candidate) ? 1 : -1;
    }
    return candidate;
}
System.out.println(majority(new int[]{2, 2, 1, 1, 1, 2, 2}));
```
**Output**:
```
2
```

If it is **not** guaranteed that a majority exists, count the candidate in a second pass. Interviewers ask exactly this.

**Best time to buy and sell a stock**: buy once, sell once later.

```java
static int maxProfit(int[] prices) {
    int cheapest = Integer.MAX_VALUE, best = 0;
    for (int p : prices) {
        cheapest = Math.min(cheapest, p);                   // the best day to buy until now
        best = Math.max(best, p - cheapest);                // if we sold today
    }
    return best;
}
static int maxProfitMany(int[] prices) {                    // as many trades as you like: take every rise
    int sum = 0;
    for (int i = 1; i < prices.length; i++) sum += Math.max(0, prices[i] - prices[i - 1]);
    return sum;
}
System.out.println(maxProfit(new int[]{7, 1, 5, 3, 6, 4}) + " " + maxProfit(new int[]{7, 6, 4, 1}));
System.out.println(maxProfitMany(new int[]{7, 1, 5, 3, 6, 4}));
```
**Output**:
```
5 0
7
```

**Trap rain water** (awareness): how much water stays between the walls? Above each place, the water stands as high as the **lower** of the highest walls on the left and on the right:

```java
static int trap(int[] h) {
    int l = 0, r = h.length - 1, maxL = 0, maxR = 0, water = 0;
    while (l < r) {
        if (h[l] < h[r]) {  // on the right there is something higher: maxL is the limit
            maxL = Math.max(maxL, h[l]);
            water += maxL - h[l++];
        } else {
            maxR = Math.max(maxR, h[r]);
            water += maxR - h[r--];
        }
    }
    return water;
}
System.out.println(trap(new int[]{0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1}));
```
**Output**:
```
6
```

**Matrix problems** also belong to arrays. Rotating by 90 degrees and reading in a spiral are asked very often:

```java
static void rotate90(int[][] m) {
    int n = m.length;
    for (int i = 0; i < n; i++)                             // 1. transpose: swap along the diagonal
        for (int j = i + 1; j < n; j++) { int t = m[i][j]; m[i][j] = m[j][i]; m[j][i] = t; }
    for (int[] row : m)                                     // 2. reverse each row
        for (int l = 0, r = n - 1; l < r; l++, r--) { int t = row[l]; row[l] = row[r]; row[r] = t; }
}
static List<Integer> spiral(int[][] m) {
    var out = new ArrayList<Integer>();
    int top = 0, bottom = m.length - 1, left = 0, right = m[0].length - 1;
    while (top <= bottom && left <= right) {
        for (int j = left; j <= right; j++) out.add(m[top][j]);
        top++;
        for (int i = top; i <= bottom; i++) out.add(m[i][right]);
        right--;
        if (top <= bottom) { for (int j = right; j >= left; j--) out.add(m[bottom][j]); bottom--; }
        if (left <= right) { for (int i = bottom; i >= top; i--) out.add(m[i][left]); left++; }
    }
    return out;
}
int[][] m = {{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
System.out.println(spiral(m));
rotate90(m);
System.out.println(Arrays.deepToString(m));
System.out.println(spiral(new int[][]{{1, 2, 3, 4}, {5, 6, 7, 8}}));
```
**Output**:
```
[1, 2, 3, 6, 9, 8, 7, 4, 5]
[[7, 4, 1], [8, 5, 2], [9, 6, 3]]
[1, 2, 3, 4, 8, 7, 6, 5]
```

The two `if`s in the spiral are needed for matrices that are not square. Otherwise a row or column is read twice.

> [!TIP]
> **From Your Project**: These patterns exist in everyday code. "The longest time without a missing attendance entry" is a sliding window. "The balance after each stock movement" is a prefix sum, and in SQL it is `SUM(…) OVER (ORDER BY …)` (Day 12). "Combine two sorted exports" is the merge step. One sentence like this after a solved problem leaves a good impression.

---

## 3. Strings

### 3.1 Basics

Strings are immutable (Day 2). So "in place" does not exist: you work on a `char[]` or a `StringBuilder`.

**Reverse**, without `StringBuilder.reverse()`:

```java
static String reverse(String s) {
    char[] c = s.toCharArray();
    for (int l = 0, r = c.length - 1; l < r; l++, r--) {
        char t = c[l]; c[l] = c[r]; c[r] = t;
    }
    return new String(c);
}
static String reverseWords(String s) {
    String[] words = s.trim().split("\\s+");
    var sb = new StringBuilder();
    for (int i = words.length - 1; i >= 0; i--) sb.append(words[i]).append(i > 0 ? " " : "");
    return sb.toString();
}
System.out.println(reverse("ward"));
System.out.println(reverseWords("  the patient   is stable "));
```
**Output**:
```
draw
stable is patient the
```

**Count characters and words, and find the first one that does not repeat:**

```java
String text = "programming";
var count = new LinkedHashMap<Character, Integer>();        // keeps the order of the first appearance
for (char ch : text.toCharArray()) count.merge(ch, 1, Integer::sum);
System.out.println(count);

count.entrySet().stream().filter(e -> e.getValue() == 1).findFirst()
        .ifPresent(e -> System.out.println("first unique: " + e.getKey()));
System.out.println("duplicates: " + count.entrySet().stream().filter(e -> e.getValue() > 1)
        .map(Map.Entry::getKey).toList());
System.out.println("words: " + "the patient  is stable".trim().split("\\s+").length);
```
**Output**:
```
{p=1, r=2, o=1, g=2, a=1, m=2, i=1, n=1}
first unique: p
duplicates: [r, g, m]
words: 4
```

If only lower-case letters are possible, `int[26]` with the index `ch - 'a'` is faster and needs O(1) space. Say this in an interview.

### 3.2 Palindromes

A palindrome reads the same in both directions. The realistic version ignores spaces, punctuation and case:

```java
static boolean isPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        char a = s.charAt(l), b = s.charAt(r);
        if (!Character.isLetterOrDigit(a)) l++;
        else if (!Character.isLetterOrDigit(b)) r--;
        else if (Character.toLowerCase(a) != Character.toLowerCase(b)) return false;
        else { l++; r--; }
    }
    return true;
}
System.out.println(isPalindrome("A man, a plan, a canal: Panama") + " " + isPalindrome("ward") + " "
        + isPalindrome(""));
```
**Output**:
```
true false true
```

**Longest palindromic substring**: every palindrome has a centre. Try all centres and expand. There are 2n − 1 of them, because the centre can also be **between** two characters ("abba"):

```java
static String longestPalindrome(String s) {
    int start = 0, best = 0;
    for (int i = 0; i < s.length(); i++) {
        int len = Math.max(expand(s, i, i), expand(s, i, i + 1));       // odd and even length
        if (len > best) { best = len; start = i - (len - 1) / 2; }
    }
    return s.substring(start, start + best);
}
static int expand(String s, int l, int r) {
    while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) { l--; r++; }
    return r - l - 1;                                       // the loop went one step too far on both sides
}
System.out.println(longestPalindrome("babad") + " " + longestPalindrome("cabbad") + " "
        + longestPalindrome("x"));
```
**Output**:
```
bab abba x
```

Time O(n²), space O(1). Checking all substrings would be O(n³). There is a linear algorithm (Manacher), but nobody expects it.

### 3.3 Anagrams

Two words are anagrams if they have the same letters in the same quantity.

```java
static boolean isAnagram(String a, String b) {
    if (a.length() != b.length()) return false;
    int[] count = new int[26];
    for (int i = 0; i < a.length(); i++) {
        count[a.charAt(i) - 'a']++;
        count[b.charAt(i) - 'a']--;
    }
    for (int c : count) if (c != 0) return false;
    return true;
}
System.out.println(isAnagram("listen", "silent") + " " + isAnagram("aab", "abb"));
```
**Output**:
```
true false
```

| Solution | Time | Space |
|---|---|---|
| Sort both and compare | O(n log n) | O(n) |
| Count letters | O(n) | O(1), only 26 counters |

**Group anagrams**: words with the same sorted letters belong together. The sorted form is the key:

```java
static Collection<List<String>> groupAnagrams(List<String> words) {
    var groups = new LinkedHashMap<String, List<String>>();
    for (String w : words) {
        char[] c = w.toCharArray();
        Arrays.sort(c);
        groups.computeIfAbsent(new String(c), k -> new ArrayList<>()).add(w);
    }
    return groups.values();
}
System.out.println(groupAnagrams(List.of("eat", "tea", "tan", "ate", "nat", "bat")));
```
**Output**:
```
[[eat, tea, ate], [tan, nat], [bat]]
```

Time O(n · k log k) for n words of length k. **Trap**: `c.toString()` instead of `new String(c)` gives something like `[C@1b2c3d4`, which is different for each array, so every word ends in its own group.

### 3.4 Longest Substring Without Repeating Characters

Probably the string problem that is asked most often. It is a sliding window with a map that stores the **last position** of each character:

```java
static int longestUnique(String s) {
    var last = new HashMap<Character, Integer>();
    int left = 0, best = 0;
    for (int right = 0; right < s.length(); right++) {
        Integer before = last.put(s.charAt(right), right);
        if (before != null && before >= left) left = before + 1;        // jump behind the earlier one
        best = Math.max(best, right - left + 1);
    }
    return best;
}
for (String s : List.of("abcabcbb", "bbbbb", "pwwkew", "abba", ""))
    System.out.println("\"" + s + "\" → " + longestUnique(s));
```
**Output**:
```
"abcabcbb" → 3
"bbbbb" → 1
"pwwkew" → 3
"abba" → 2
"" → 0
```

The condition `before >= left` is the difficult part. With "abba", the last `a` was seen at index 0, but the window already starts at 2. Without the check, `left` would jump **back**, and the result would be 3 instead of 2.

### 3.5 Prefix and Compression

**Longest common prefix:**

```java
static String commonPrefix(String... words) {
    if (words.length == 0) return "";
    String prefix = words[0];
    for (String w : words)
        while (!w.startsWith(prefix)) prefix = prefix.substring(0, prefix.length() - 1);
    return prefix;
}
System.out.println(commonPrefix("flower", "flow", "flight") + " | " + commonPrefix("dog", "car") + " |");
```
**Output**:
```
fl |  |
```

**Compression**: "aabccc" → "a2b1c3".

```java
static String compress(String s) {
    var sb = new StringBuilder();
    for (int i = 0; i < s.length(); ) {
        int j = i;
        while (j < s.length() && s.charAt(j) == s.charAt(i)) j++;       // end of this group
        sb.append(s.charAt(i)).append(j - i);
        i = j;
    }
    return sb.toString();
}
static String decompress(String s) {
    var sb = new StringBuilder();
    for (int i = 0; i < s.length(); ) {
        char c = s.charAt(i++);
        int n = 0;
        while (i < s.length() && Character.isDigit(s.charAt(i))) n = n * 10 + s.charAt(i++) - '0';
        sb.append(String.valueOf(c).repeat(n));
    }
    return sb.toString();
}
System.out.println(compress("aabccc") + " " + compress("aaaaaaaaaaaab") + " " + decompress("a12b1"));
```
**Output**:
```
a2b1c3 a12b1 aaaaaaaaaaaab
```

The pattern "outer loop jumps from group to group" avoids the classic error of forgetting the last group.

### 3.6 Conversions

**String to integer (`atoi`)**: the problem is not the calculation but the details. Spaces, sign, other characters, and values that are too large:

```java
static int atoi(String s) {
    int i = 0, n = s.length(), sign = 1;
    while (i < n && s.charAt(i) == ' ') i++;
    if (i < n && (s.charAt(i) == '+' || s.charAt(i) == '-')) sign = s.charAt(i++) == '-' ? -1 : 1;
    int result = 0;
    while (i < n && s.charAt(i) >= '0' && s.charAt(i) <= '9') {
        int digit = s.charAt(i++) - '0';
        if (result > (Integer.MAX_VALUE - digit) / 10)      // check BEFORE it overflows
            return sign == 1 ? Integer.MAX_VALUE : Integer.MIN_VALUE;
        result = result * 10 + digit;
    }
    return sign * result;
}
for (String s : List.of("42", "   -17 beds", "words 9", "99999999999", "-99999999999", "+"))
    System.out.println("\"" + s + "\" → " + atoi(s));
```
**Output**:
```
"42" → 42
"   -17 beds" → -17
"words 9" → 0
"99999999999" → 2147483647
"-99999999999" → -2147483648
"+" → 0
```

**Integer to string**, without `String.valueOf`. The digits come from the back, and `Integer.MIN_VALUE` is the trap, because its positive value does not fit into an `int`:

```java
static String itoa(int x) {
    if (x == 0) return "0";
    long v = Math.abs((long) x);                            // long, because of MIN_VALUE
    var sb = new StringBuilder();
    while (v > 0) { sb.append((char) ('0' + v % 10)); v /= 10; }
    return (x < 0 ? sb.append('-') : sb).reverse().toString();
}
System.out.println(itoa(1207) + " " + itoa(-45) + " " + itoa(Integer.MIN_VALUE) + " "
        + Math.abs(Integer.MIN_VALUE));
```
**Output**:
```
1207 -45 -2147483648 -2147483648
```

The last number is what `Math.abs` really returns for `MIN_VALUE`: it is still negative.

**Roman numbers**: if a smaller value stands before a larger one, it is subtracted:

```java
static int roman(String s) {
    var value = Map.of('I', 1, 'V', 5, 'X', 10, 'L', 50, 'C', 100, 'D', 500, 'M', 1000);
    int sum = 0;
    for (int i = 0; i < s.length(); i++) {
        int now = value.get(s.charAt(i));
        int next = i + 1 < s.length() ? value.get(s.charAt(i + 1)) : 0;
        sum += now < next ? -now : now;
    }
    return sum;
}
static String toRoman(int n) {
    int[] v = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
    String[] r = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};
    var sb = new StringBuilder();
    for (int i = 0; i < v.length; i++) while (n >= v[i]) { sb.append(r[i]); n -= v[i]; }
    return sb.toString();
}
System.out.println(roman("XIV") + " " + roman("MCMXCIV") + " " + toRoman(1994) + " " + toRoman(58));
```
**Output**:
```
14 1994 MCMXCIV LVIII
```

> [!TIP]
> **From Your Project**: You would not write your own `atoi` in a project. But the thinking is the same as for every input from outside, for example a patient number in an imported file: spaces, empty values, wrong characters, values that are too large. If the interviewer asks "how would you test this?", list exactly these cases.

### 3.7 Searching for a Text: the Simple Way and KMP

*"Write `indexOf` yourself."* The simple solution compares at every position. That is enough for almost every interview:

```java
static int simple(String text, String word) {
    for (int i = 0; i + word.length() <= text.length(); i++) {
        int j = 0;
        while (j < word.length() && text.charAt(i + j) == word.charAt(j)) j++;
        if (j == word.length()) return i;
    }
    return -1;
}
System.out.println(simple("admission", "miss") + " " + simple("ward", "x") + " " + simple("abc", "")
        + " " + simple("ab", "abc"));
```
**Output**:
```
2 -1 0 -1
```

**Cost**: O(n · m) in the worst case, for example when searching for `aaaab` in `aaaa…a`. After each miss, the simple version forgets everything that it has already read.

**KMP** (Knuth, Morris, Pratt) does not forget. A table says for each position in the word: *how long is the longest beginning of the word that is also an end here?* After a miss, you continue there and **never go back in the text**.

```
 word     a  b  a  b  c
 table    0  0  1  2  0        "abab": the beginning "ab" is also the end → 2

 text     a b a b a b c
 word     a b a b c            miss at c. The last two characters "ab" already fit,
              a b a b c        so continue with the third character of the word
```

```java
class Kmp {
    static int comparisons;
    static int[] table(String w) {
        int[] t = new int[w.length()];
        for (int i = 1, k = 0; i < w.length(); i++) {
            while (k > 0 && w.charAt(i) != w.charAt(k)) k = t[k - 1];
            if (w.charAt(i) == w.charAt(k)) k++;
            t[i] = k;
        }
        return t;
    }
    static int find(String text, String w) {
        if (w.isEmpty()) return 0;
        int[] t = table(w);
        for (int i = 0, k = 0; i < text.length(); i++) {
            while (k > 0 && differ(text, i, w, k)) k = t[k - 1];
            if (k > 0 || !differ(text, i, w, 0)) k++;
            if (k == w.length()) return i - k + 1;
        }
        return -1;
    }
    static boolean differ(String a, int i, String b, int k) { comparisons++; return a.charAt(i) != b.charAt(k); }
}
class Simple {
    static int comparisons;
    static int find(String text, String w) {
        for (int i = 0; i + w.length() <= text.length(); i++) {
            int j = 0;
            while (j < w.length()) { comparisons++; if (text.charAt(i + j) != w.charAt(j)) break; j++; }
            if (j == w.length()) return i;
        }
        return -1;
    }
}
System.out.println(Arrays.toString(Kmp.table("ababc")) + " found at " + Kmp.find("abababc", "ababc"));
var r = new Random(3); boolean same = true;
for (int n = 0; n < 5000; n++) {
    var text = new StringBuilder(); for (int i = 0; i < 20; i++) text.append((char) ('a' + r.nextInt(2)));
    var word = new StringBuilder();
    for (int i = 0; i < 1 + r.nextInt(4); i++) word.append((char) ('a' + r.nextInt(2)));
    same &= Kmp.find(text.toString(), word.toString()) == text.indexOf(word.toString());
}
System.out.println("5000 random cases like indexOf: " + same);
Kmp.comparisons = 0;
String text = "a".repeat(10_000), word = "a".repeat(100) + "b";
Simple.find(text, word); Kmp.find(text, word);
System.out.println("comparisons: simple " + Simple.comparisons + ", KMP " + Kmp.comparisons);
```
**Output**:
```
[0, 0, 1, 2, 0] found at 2
5000 random cases like indexOf: true
comparisons: simple 999900, KMP 19900
```

| | Simple | KMP |
|---|---|---|
| Time | O(n · m) worst case, usually close to O(n) | O(n + m) always |
| Memory | O(1) | O(m) for the table |
| In an interview | Write this | Explain the idea of the table; the code is rarely demanded |

**Say**: "I write the simple version first. If the text contained many repetitions, I would use KMP, because it never goes back in the text. In a project, I use `indexOf`."

---

## 4. Linked Lists

### 4.1 The Structure

Each node knows its value and the next node. There is no index: to reach element 5, you must pass elements 0 to 4.

```
 head
  │
  ▼
 [10|•]──►[20|•]──►[30|•]──►null
```

| Operation | Array | Linked list |
|---|---|---|
| Read element i | O(1) | O(n) |
| Insert at the beginning | O(n), everything moves | O(1) |
| Insert after a **known** node | O(n) | O(1) |
| Search | O(n) | O(n) |
| Memory | Compact | One more reference per element |

All problems in this section use this class. The two helper methods make testing easy:

```java
class ListNode {
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }

    static ListNode of(int... values) {
        ListNode dummy = new ListNode(0), tail = dummy;
        for (int v : values) { tail.next = new ListNode(v); tail = tail.next; }
        return dummy.next;
    }
    @Override public String toString() {
        var sb = new StringBuilder();
        for (ListNode n = this; n != null; n = n.next) sb.append(n.val).append(n.next == null ? "" : " → ");
        return sb.toString();
    }
}
```

> [!TIP]
> **The dummy node** is the most important trick for lists. It is an artificial node before the head. With it, "insert or delete at the beginning" is no longer a special case. At the end you return `dummy.next`.

### 4.2 Insert, Delete, Search

```java
class MyList {
    private ListNode head;
    private int size;

    void addFirst(int v) { ListNode n = new ListNode(v); n.next = head; head = n; size++; }  // O(1)

    void addLast(int v) { insert(size, v); }  // O(n) without a tail pointer

    void insert(int index, int v) {
        if (index < 0 || index > size) throw new IndexOutOfBoundsException(index);
        ListNode dummy = new ListNode(0); dummy.next = head;
        ListNode before = dummy;
        for (int i = 0; i < index; i++) before = before.next;
        ListNode n = new ListNode(v);
        n.next = before.next;                               // 1. first connect the new node ...
        before.next = n;                                    // 2. ... then change the old connection
        head = dummy.next;
        size++;
    }
    boolean remove(int v) {
        ListNode dummy = new ListNode(0); dummy.next = head;
        for (ListNode before = dummy; before.next != null; before = before.next)
            if (before.next.val == v) {
                before.next = before.next.next;             // jump over it; the garbage collector does the rest
                head = dummy.next;
                size--;
                return true;
            }
        return false;
    }
    int indexOf(int v) {
        int i = 0;
        for (ListNode n = head; n != null; n = n.next, i++) if (n.val == v) return i;
        return -1;
    }
    @Override public String toString() { return "size " + size + ": " + head; }
}
var list = new MyList();
list.addLast(20); list.addLast(40); list.addFirst(10); list.insert(2, 30);
System.out.println(list);
System.out.println("index of 30: " + list.indexOf(30) + ", of 99: " + list.indexOf(99));
list.remove(10); list.remove(40);
System.out.println(list + ", remove(99): " + list.remove(99));
```
**Output**:
```
size 4: 10 → 20 → 30 → 40
index of 30: 2, of 99: -1
size 2: 20 → 30, remove(99): false
```

The order of steps 1 and 2 matters. If you change the old connection first, the rest of the list is lost.

### 4.3 Reverse

The number one list question. **Iterative**, with three references:

```
 prev   cur    next
 null   1  →  2  →  3 → null
 null ← 1     2  →  3
        1  ←  2     3
        1  ←  2  ←  3          prev is the new head
```

```java
static ListNode reverse(ListNode head) {
    ListNode prev = null, cur = head;
    while (cur != null) {
        ListNode next = cur.next;                           // 1. remember the rest
        cur.next = prev;                                    // 2. turn the arrow around
        prev = cur;                                         // 3. move on
        cur = next;
    }
    return prev;
}
static ListNode reverseRecursive(ListNode head) {
    if (head == null || head.next == null) return head;
    ListNode newHead = reverseRecursive(head.next);         // the rest is already reversed
    head.next.next = head;                                  // my successor points to me
    head.next = null;
    return newHead;
}
System.out.println(reverse(ListNode.of(1, 2, 3, 4)));
System.out.println(reverseRecursive(ListNode.of(1, 2, 3, 4)));
System.out.println(reverse(ListNode.of(1)) + " " + reverse(null));
```
**Output**:
```
4 → 3 → 2 → 1
4 → 3 → 2 → 1
1 null
```

| | Time | Space |
|---|---|---|
| Iterative | O(n) | O(1) |
| Recursive | O(n) | O(n) on the stack; a very long list ends with a `StackOverflowError` |

Practise the iterative version until you can write it in two minutes. It is a part of many other solutions.

### 4.4 Slow and Fast Pointer

Two pointers start together. One makes one step, the other makes two.

**The middle**: when the fast one is at the end, the slow one is in the middle.

```java
static ListNode middle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;
}
System.out.println(middle(ListNode.of(1, 2, 3, 4, 5)).val + " " + middle(ListNode.of(1, 2, 3, 4)).val);
```
**Output**:
```
3 3
```

With an even number, this gives the second of the two middle nodes. If you need the first (for example to cut the list into halves), start with `fast = head.next`.

**Detect a cycle (Floyd)**: on a circular track, the faster runner overtakes the slower one at some point. Without a cycle, the fast one simply reaches the end.

```java
static boolean hasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;                      // == : the same node, not only the same value
    }
    return false;
}
static ListNode cycleStart(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {
            ListNode p = head;
            while (p != slow) { p = p.next; slow = slow.next; }         // both one step at a time
            return p;
        }
    }
    return null;
}
ListNode head = ListNode.of(1, 2, 3, 4, 5);
System.out.println("before: " + hasCycle(head) + " " + cycleStart(head));
head.next.next.next.next.next = head.next.next;             // 5 → 3
System.out.println("after:  " + hasCycle(head) + ", the cycle starts at " + cycleStart(head).val);
```
**Output**:
```
before: false null
after:  true, the cycle starts at 3
```

**Why do they meet at the start of the cycle?**

```
 head ──── a ────► start ──── b ────► meeting point
                     ▲                      │
                     └────────── c ─────────┘

 slow walked  a + b
 fast walked  a + b + k·(b + c)       = twice as far
 so           a + b = k·(b + c)       →  a = (k − 1)·(b + c) + c
```

So the distance from the head to the start equals the distance from the meeting point to the start (plus full rounds). Two pointers with the same speed must meet exactly there.

The alternative with a `HashSet` of visited nodes is also O(n), but it needs O(n) space. Name it first, then improve it.

### 4.5 Merge, Remove, Compare

**Merge two sorted lists:**

```java
static ListNode merge(ListNode a, ListNode b) {
    ListNode dummy = new ListNode(0), tail = dummy;
    while (a != null && b != null) {
        if (a.val <= b.val) { tail.next = a; a = a.next; }
        else                { tail.next = b; b = b.next; }
        tail = tail.next;
    }
    tail.next = a != null ? a : b;                          // attach the rest in one step
    return dummy.next;
}
System.out.println(merge(ListNode.of(1, 3, 5), ListNode.of(2, 3, 9, 10)));
System.out.println(merge(null, ListNode.of(7)));
```
**Output**:
```
1 → 2 → 3 → 3 → 5 → 9 → 10
7
```

**Remove the n-th node from the end** in one pass: one pointer gets a lead of n steps. When it arrives, the other one is exactly before the node:

```java
static ListNode removeFromEnd(ListNode head, int n) {
    ListNode dummy = new ListNode(0);
    dummy.next = head;
    ListNode first = dummy, second = dummy;
    for (int i = 0; i < n; i++) first = first.next;
    while (first.next != null) { first = first.next; second = second.next; }
    second.next = second.next.next;
    return dummy.next;
}
System.out.println(removeFromEnd(ListNode.of(1, 2, 3, 4, 5), 2));
System.out.println(removeFromEnd(ListNode.of(1, 2), 2));                       // the head itself
```
**Output**:
```
1 → 2 → 3 → 5
2
```

**Palindrome**: find the middle, reverse the second half, compare.

```java
static boolean isPalindrome(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }
    ListNode prev = null;
    while (slow != null) { ListNode next = slow.next; slow.next = prev; prev = slow; slow = next; }
    for (ListNode l = head, r = prev; r != null; l = l.next, r = r.next)
        if (l.val != r.val) return false;
    return true;
}
System.out.println(isPalindrome(ListNode.of(1, 2, 3, 2, 1)) + " " + isPalindrome(ListNode.of(1, 2, 2, 1))
        + " " + isPalindrome(ListNode.of(1, 2)));
```
**Output**:
```
true true false
```

Time O(n), space O(1). Mention that this **changes the list**. In real code you would reverse the second half back.

**Intersection of two lists**: from some node on, both lists share the same nodes. Each pointer walks through its own list and then through the other one. So both walk the same distance and meet at the intersection:

```java
static ListNode intersection(ListNode a, ListNode b) {
    ListNode p = a, q = b;
    while (p != q) {
        p = p == null ? b : p.next;
        q = q == null ? a : q.next;
    }
    return p;                                               // the common node, or null if there is none
}
ListNode shared = ListNode.of(8, 9);
ListNode x = ListNode.of(1, 2, 3), y = ListNode.of(5);
x.next.next.next = shared;
y.next = shared;
System.out.println(x + "   and   " + y);
System.out.println("meet at " + intersection(x, y).val + ", without a common part: "
        + intersection(ListNode.of(1), ListNode.of(1)));
```
**Output**:
```
1 → 2 → 3 → 8 → 9   and   5 → 8 → 9
meet at 8, without a common part: null
```

### 4.6 More Problems

**Add two numbers**, stored with the last digit first: 342 + 465 is `2→4→3` plus `5→6→4`.

```java
static ListNode add(ListNode a, ListNode b) {
    ListNode dummy = new ListNode(0), tail = dummy;
    int carry = 0;
    while (a != null || b != null || carry > 0) {           // the carry may need one more digit
        int sum = carry;
        if (a != null) { sum += a.val; a = a.next; }
        if (b != null) { sum += b.val; b = b.next; }
        tail = tail.next = new ListNode(sum % 10);
        carry = sum / 10;
    }
    return dummy.next;
}
System.out.println(add(ListNode.of(2, 4, 3), ListNode.of(5, 6, 4)));
System.out.println(add(ListNode.of(9, 9), ListNode.of(1)));
```
**Output**:
```
7 → 0 → 8
0 → 0 → 1
```

**Remove duplicates**, sorted and unsorted:

```java
static ListNode dedupeSorted(ListNode head) {
    for (ListNode n = head; n != null && n.next != null; )
        if (n.val == n.next.val) n.next = n.next.next;      // stay here: there may be a third one
        else n = n.next;
    return head;
}
static ListNode dedupeUnsorted(ListNode head) {
    var seen = new HashSet<Integer>();
    ListNode dummy = new ListNode(0); dummy.next = head;
    for (ListNode before = dummy; before.next != null; )
        if (!seen.add(before.next.val)) before.next = before.next.next;
        else before = before.next;
    return dummy.next;
}
System.out.println(dedupeSorted(ListNode.of(1, 1, 1, 2, 3, 3)));
System.out.println(dedupeUnsorted(ListNode.of(3, 1, 3, 2, 1)));
```
**Output**:
```
1 → 2 → 3
3 → 1 → 2
```

**Reverse in groups of k**: the hardest one in this section. Check that k nodes exist, reverse them, let recursion or a loop do the rest.

```java
static ListNode reverseGroups(ListNode head, int k) {
    ListNode end = head;
    for (int i = 0; i < k; i++) {
        if (end == null) return head;                       // fewer than k left: do not change them
        end = end.next;
    }
    ListNode prev = reverseGroups(end, k);                  // first solve the rest
    while (head != end) {                                   // then turn this group in front of it
        ListNode next = head.next;
        head.next = prev;
        prev = head;
        head = next;
    }
    return prev;
}
System.out.println(reverseGroups(ListNode.of(1, 2, 3, 4, 5, 6, 7, 8), 3));
System.out.println(reverseGroups(ListNode.of(1, 2, 3, 4), 2));
```
**Output**:
```
3 → 2 → 1 → 6 → 5 → 4 → 7 → 8
2 → 1 → 4 → 3
```

### 4.7 Doubly and Circular Lists

In a **doubly linked list**, each node also knows its predecessor. If you have the node, you can delete it in O(1) without searching. `LinkedList` and `LinkedHashMap` in Java work this way.

```java
class DNode { int val; DNode prev, next; DNode(int v) { val = v; } }

class DoublyList {
    private final DNode head = new DNode(0), tail = new DNode(0);  // two guards: there are never null checks
    DoublyList() { head.next = tail; tail.prev = head; }

    DNode addLast(int v) { return insertBefore(tail, v); }
    DNode addFirst(int v) { return insertBefore(head.next, v); }
    private DNode insertBefore(DNode x, int v) {
        DNode n = new DNode(v);
        n.prev = x.prev; n.next = x;
        x.prev.next = n; x.prev = n;                        // four connections in total
        return n;
    }
    void remove(DNode n) { n.prev.next = n.next; n.next.prev = n.prev; }              // O(1)
    void reverse() {
        for (DNode n = head.next; n != tail; ) {
            DNode next = n.next;
            n.next = n.prev; n.prev = next;                 // swap both directions
            n = next;
        }
        DNode first = tail.prev, last = head.next;
        head.next = first; first.prev = head;
        tail.prev = last; last.next = tail;
    }
    @Override public String toString() {
        var j = new StringJoiner(" ⇄ ");
        for (DNode n = head.next; n != tail; n = n.next) j.add("" + n.val);
        return j.toString();
    }
}
var dl = new DoublyList();
dl.addLast(2); DNode three = dl.addLast(3); dl.addLast(4); dl.addFirst(1);
System.out.println(dl);
dl.remove(three);
System.out.println(dl);
dl.reverse();
System.out.println(dl);
```
**Output**:
```
1 ⇄ 2 ⇄ 3 ⇄ 4
1 ⇄ 2 ⇄ 4
4 ⇄ 2 ⇄ 1
```

In a **circular list**, the last node points to the first one. It fits everything that goes round and round, such as shifts or round-robin load balancing. With a reference to the **last** node, both ends are reachable in O(1):

```java
class Circular {
    private ListNode last;
    void add(int v) {
        ListNode n = new ListNode(v);
        if (last == null) n.next = n;
        else { n.next = last.next; last.next = n; }
        last = n;
    }
    void remove(int v) {
        if (last == null) return;
        ListNode before = last;
        do {
            if (before.next.val == v) {
                if (before.next == before) { last = null; return; }          // the only node
                if (before.next == last) last = before;
                before.next = before.next.next;
                return;
            }
            before = before.next;
        } while (before != last);                            // not "!= null": that would never end
    }
    String take(int steps) {
        var j = new StringJoiner(" ");
        ListNode n = last.next;
        for (int i = 0; i < steps; i++, n = n.next) j.add("" + n.val);
        return j.toString();
    }
}
var circle = new Circular();
for (int v : new int[]{1, 2, 3, 4}) circle.add(v);
System.out.println(circle.take(9));
circle.remove(4); circle.remove(1);
System.out.println(circle.take(5));
```
**Output**:
```
1 2 3 4 1 2 3 4 1
2 3 2 3 2
```

> [!TIP]
> **From Your Project**: You will hardly ever write a linked list in a project, and you can say so. What matters is the knowledge behind it: `LinkedHashMap` combines a hash table with a doubly linked list, and with it you can build an LRU cache in a few lines (section 9.9). `ArrayList` is nearly always better than `LinkedList` in practice, because its elements lie next to each other in memory (Day 4).

---

## 5. Stacks

### 5.1 Two Implementations

A stack is **LIFO**: last in, first out, like a pile of plates. `push`, `pop`, `peek`, `isEmpty` and `size` are all O(1).

```java
class ArrayStack {
    private int[] data = new int[2];
    private int size;
    void push(int v) {
        if (size == data.length) data = Arrays.copyOf(data, size * 2);       // amortized O(1)
        data[size++] = v;
    }
    int pop() {
        if (size == 0) throw new NoSuchElementException("stack is empty");
        return data[--size];
    }
    int peek() {
        if (size == 0) throw new NoSuchElementException("stack is empty");
        return data[size - 1];
    }
    boolean isEmpty() { return size == 0; }
    int size() { return size; }
}
class LinkedStack {
    private ListNode top; private int size;
    void push(int v) { ListNode n = new ListNode(v); n.next = top; top = n; size++; }  // always at the beginning
    int pop() {
        if (top == null) throw new NoSuchElementException("stack is empty");
        int v = top.val; top = top.next; size--;
        return v;
    }
    boolean isEmpty() { return top == null; }
}
var s1 = new ArrayStack(); var s2 = new LinkedStack();
for (int i = 1; i <= 3; i++) { s1.push(i); s2.push(i); }
System.out.println("peek " + s1.peek() + ", size " + s1.size() + ", pop " + s1.pop() + s1.pop()
        + s1.pop() + ", empty " + s1.isEmpty());
System.out.println("linked: " + s2.pop() + s2.pop() + s2.pop());
try { s1.pop(); } catch (NoSuchElementException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
peek 3, size 3, pop 321, empty true
linked: 321
stack is empty
```

**In Java, use `ArrayDeque` and not `Stack`:**

```java
Stack<Integer> old = new Stack<>();
Deque<Integer> stack = new ArrayDeque<>();
for (int i = 1; i <= 3; i++) { old.push(i); stack.push(i); }
System.out.println("Stack:      " + old + ", get(0) = " + old.get(0));
System.out.println("ArrayDeque: " + stack + ", poll on empty = " + new ArrayDeque<Integer>().poll());
```
**Output**:
```
Stack:      [1, 2, 3], get(0) = 1
ArrayDeque: [3, 2, 1], poll on empty = null
```

| | `Stack` | `ArrayDeque` |
|---|---|---|
| Since | Java 1.0, extends `Vector` | Java 6 |
| Every method synchronized | Yes, which costs time | No |
| Access by index (breaks the idea of a stack) | Yes | No |
| Iteration | From the bottom to the top | From the top to the bottom |
| `null` | Allowed | `NullPointerException` |

### 5.2 Balanced Parentheses

Open brackets go on the stack. A closing bracket must match the top one.

```java
static boolean isValid(String s) {
    var stack = new ArrayDeque<Character>();
    for (char c : s.toCharArray()) {
        switch (c) {
            case '(' -> stack.push(')');                    // push what we EXPECT later
            case '[' -> stack.push(']');
            case '{' -> stack.push('}');
            case ')', ']', '}' -> { if (stack.isEmpty() || stack.pop() != c) return false; }
            default -> { }                                  // other characters do not matter
        }
    }
    return stack.isEmpty();                                 // nothing may be left open
}
for (String s : List.of("{[()]}", "(]", "([)]", "((", "))", "f(a[0]) { }"))
    System.out.println(s + " → " + isValid(s));
```
**Output**:
```
{[()]} → true
(] → false
([)] → false
(( → false
)) → false
f(a[0]) { } → true
```

Three cases must fail: the wrong type `(]`, a closing one without an opening one `))`, and one that stays open `((`. Many solutions forget the second or the third.

### 5.3 The Monotonic Stack

**When?** "The next larger", "the previous smaller", "how many days until". The stack keeps the elements that are still **waiting for their answer**, in sorted order.

**Next greater element:**

```
 [4, 5, 2, 10]
 4            stack: 4
 5 > 4        answer for 4 is 5      stack: 5
 2            stack: 5 2
 10 > 2       answer for 2 is 10;  10 > 5: answer for 5 is 10      stack: 10
 end          10 has no answer: -1
```

```java
static int[] nextGreater(int[] a) {
    int[] result = new int[a.length];
    Arrays.fill(result, -1);
    var waiting = new ArrayDeque<Integer>();                // indexes, not values
    for (int i = 0; i < a.length; i++) {
        while (!waiting.isEmpty() && a[waiting.peek()] < a[i]) result[waiting.pop()] = a[i];
        waiting.push(i);
    }
    return result;
}
static int[] nextSmaller(int[] a) {
    int[] result = new int[a.length];
    Arrays.fill(result, -1);
    var waiting = new ArrayDeque<Integer>();
    for (int i = 0; i < a.length; i++) {
        // only > instead of <
        while (!waiting.isEmpty() && a[waiting.peek()] > a[i]) result[waiting.pop()] = a[i];
        waiting.push(i);
    }
    return result;
}
System.out.println(Arrays.toString(nextGreater(new int[]{4, 5, 2, 10, 8})));
System.out.println(Arrays.toString(nextSmaller(new int[]{4, 5, 2, 10, 8})));
```
**Output**:
```
[5, 10, 10, -1, -1]
[2, 2, -1, 8, -1]
```

Each element is pushed once and popped at most once. So it is O(n) and not O(n²). The interviewer will ask why.

**Stock span**: for how many days in a row (including today) was the price not higher than today?

```java
static int[] span(int[] price) {
    int[] result = new int[price.length];
    var higher = new ArrayDeque<Integer>();
    for (int i = 0; i < price.length; i++) {
        while (!higher.isEmpty() && price[higher.peek()] <= price[i]) higher.pop();
        result[i] = higher.isEmpty() ? i + 1 : i - higher.peek();
        higher.push(i);
    }
    return result;
}
System.out.println(Arrays.toString(span(new int[]{100, 80, 60, 70, 60, 75, 85})));
```
**Output**:
```
[1, 1, 1, 2, 1, 4, 6]
```

**Largest rectangle in a histogram** (awareness): when a lower bar arrives, all higher bars before it are finished. Their left border is the bar below them on the stack:

```java
static int largestRectangle(int[] h) {
    var stack = new ArrayDeque<Integer>();
    int best = 0;
    for (int i = 0; i <= h.length; i++) {
        int current = i == h.length ? 0 : h[i];             // a last bar of height 0 finishes all others
        while (!stack.isEmpty() && h[stack.peek()] >= current) {
            int height = h[stack.pop()];
            int left = stack.isEmpty() ? -1 : stack.peek();
            best = Math.max(best, height * (i - left - 1));
        }
        stack.push(i);
    }
    return best;
}
System.out.println(largestRectangle(new int[]{2, 1, 5, 6, 2, 3}));
```
**Output**:
```
10
```

### 5.4 Min Stack

`push`, `pop`, `top` **and** `getMin` in O(1). Each entry remembers the minimum at its time:

```java
class MinStack {
    private record Entry(int value, int min) {}
    private final Deque<Entry> stack = new ArrayDeque<>();
    void push(int v) { stack.push(new Entry(v, stack.isEmpty() ? v : Math.min(v, stack.peek().min()))); }
    int pop() { return stack.pop().value(); }
    int getMin() { return stack.peek().min(); }
}
var ms = new MinStack();
for (int v : new int[]{5, 3, 7, 3}) ms.push(v);
System.out.print("min " + ms.getMin());
ms.pop(); System.out.print(", after pop: " + ms.getMin());
ms.pop(); ms.pop(); System.out.println(", after two more: " + ms.getMin());
```
**Output**:
```
min 3, after pop: 3, after two more: 5
```

A single variable `min` is not enough: after removing the minimum, you do not know the next one.

### 5.5 Expressions

| Notation | Example | Used by |
|---|---|---|
| Infix | `3 + 4 * 2` | People; needs priorities and brackets |
| Postfix | `3 4 2 * +` | Machines; no brackets necessary |

**Evaluate postfix**: numbers go on the stack, an operator takes the top two.

```java
static int evaluate(String postfix) {
    var stack = new ArrayDeque<Integer>();
    for (String t : postfix.split(" ")) {
        if (t.matches("-?\\d+")) { stack.push(Integer.parseInt(t)); continue; }
        int right = stack.pop(), left = stack.pop();        // the RIGHT operand comes first!
        stack.push(switch (t) {
            case "+" -> left + right;
            case "-" -> left - right;
            case "*" -> left * right;
            case "/" -> left / right;
            default -> throw new IllegalArgumentException("unknown operator " + t);
        });
    }
    return stack.pop();
}
System.out.println(evaluate("3 4 2 * +") + " " + evaluate("10 2 8 * + 3 -") + " " + evaluate("8 2 /"));
```
**Output**:
```
11 23 4
```

**Infix to postfix** (*shunting-yard algorithm*): operators wait on the stack until one with a lower or equal priority arrives.

```java
static int priority(char op) {
    return op == '^' ? 3 : op == '*' || op == '/' ? 2 : op == '+' || op == '-' ? 1 : 0;
}

static String toPostfix(String infix) {
    var out = new StringBuilder();
    var ops = new ArrayDeque<Character>();
    for (char c : infix.replace(" ", "").toCharArray()) {
        if (Character.isLetterOrDigit(c)) out.append(c);
        else if (c == '(') ops.push(c);
        else if (c == ')') {
            while (ops.peek() != '(') out.append(ops.pop());
            ops.pop();                                      // throw the bracket away
        } else {
            while (!ops.isEmpty() && (priority(ops.peek()) > priority(c)
                    || priority(ops.peek()) == priority(c) && c != '^')) out.append(ops.pop());
            ops.push(c);
        }
    }
    while (!ops.isEmpty()) out.append(ops.pop());
    return out.toString();
}
System.out.println(toPostfix("a+b*c") + "  " + toPostfix("(a+b)*c") + "  " + toPostfix("a-b-c") + "  "
        + toPostfix("a^b^c"));
```
**Output**:
```
abc*+  ab+c*  ab-c-  abc^^
```

`a-b-c` means `(a-b)-c`, but `a^b^c` means `a^(b^c)`. Hence the special case for `^`.

**Infix to prefix** (operator **before** the operands, `+ a b`): there is no need for a new algorithm. Reverse the text and swap the brackets, convert to postfix, and reverse the result. One detail changes: with equal priority, the operator on the stack stays there (except for `^`).

```java
class Notation {
    static int priority(char op) {
        return op == '^' ? 3 : op == '*' || op == '/' ? 2 : op == '+' || op == '-' ? 1 : 0;
    }
    static String toPrefix(String infix) {
        var turned = new StringBuilder(infix.replace(" ", "")).reverse();
        var out = new StringBuilder(); var ops = new ArrayDeque<Character>();
        for (char c : turned.toString().toCharArray()) {
            if (Character.isLetterOrDigit(c)) out.append(c);
            else if (c == ')') ops.push(c);  // the brackets have changed roles
            else if (c == '(') { while (ops.peek() != ')') out.append(ops.pop()); ops.pop(); }
            else {
                while (!ops.isEmpty() && (priority(ops.peek()) > priority(c) || c == '^'
                        && ops.peek() == '^')) out.append(ops.pop());
                ops.push(c);
            }
        }
        while (!ops.isEmpty()) out.append(ops.pop());
        return out.reverse().toString();
    }
    static String toInfix(String prefix) {  // the check: back again, with all brackets
        var s = new ArrayDeque<String>();
        for (int i = prefix.length() - 1; i >= 0; i--) {
            char c = prefix.charAt(i);
            s.push(Character.isLetterOrDigit(c) ? "" + c : "(" + s.pop() + c + s.pop() + ")");
        }
        return s.pop();
    }
}
for (String e : List.of("a+b*c", "(a+b)*c", "a-b-c", "a^b^c"))
    System.out.println(e + "  →  " + Notation.toPrefix(e) + "  →  " + Notation.toInfix(Notation.toPrefix(e)));
```
**Output**:
```
a+b*c  →  +a*bc  →  (a+(b*c))
(a+b)*c  →  *+abc  →  ((a+b)*c)
a-b-c  →  --abc  →  ((a-b)-c)
a^b^c  →  ^a^bc  →  (a^(b^c))
```

Prefix is **read from right to left** when evaluating: numbers go on the stack, and an operator takes the top two. Here, the first one taken is the **left** operand, the opposite of postfix.

### 5.6 More Problems

**Sort a stack with recursion**, without loops and other structures:

```java
static void sort(Deque<Integer> s) {
    if (s.isEmpty()) return;
    int top = s.pop();
    sort(s);                                                // sort the rest
    insertSorted(s, top);
}
static void insertSorted(Deque<Integer> s, int v) {
    if (s.isEmpty() || s.peek() <= v) { s.push(v); return; }
    int top = s.pop();
    insertSorted(s, v);
    s.push(top);
}
var st = new ArrayDeque<Integer>();
for (int v : new int[]{3, 1, 4, 2}) st.push(v);
sort(st);
System.out.println("from the top: " + st);
```
**Output**:
```
from the top: [4, 3, 2, 1]
```

Time O(n²), space O(n) for the calls.

**Two stacks in one array**: one grows from the left, the other from the right. The array is only full when they meet:

```java
class TwoStacks {
    private final int[] data; private int top1 = -1, top2;
    TwoStacks(int n) { data = new int[n]; top2 = n; }
    void push1(int v) { check(); data[++top1] = v; }
    void push2(int v) { check(); data[--top2] = v; }
    int pop1() { return data[top1--]; }
    int pop2() { return data[top2++]; }
    private void check() { if (top1 + 1 == top2) throw new IllegalStateException("full"); }
}
var two = new TwoStacks(4);
two.push1(1); two.push1(2); two.push1(3); two.push2(9);
try { two.push2(8); } catch (IllegalStateException e) { System.out.println(e.getMessage()); }
System.out.println(two.pop1() + " " + two.pop2() + " " + two.pop1());
```
**Output**:
```
full
3 9 2
```

Two halves of fixed size would be simpler, but then one stack could be full while the other half is empty.

> [!TIP]
> **From Your Project**: You use stacks every day without writing one. Each stack trace in a log is the call stack, read from the top. `@Transactional` with `REQUIRES_NEW` puts the outer transaction aside and takes it back afterwards. And the filters of Spring Security run in and out in stack order.

---

## 6. Recursion and Backtracking (Stretch)

### 6.1 How Recursion Works

A recursive method needs two things:

1. a **base case** that ends without a further call,
2. a **step** that makes the problem smaller.

```
 factorial(4)
 = 4 * factorial(3)
       = 3 * factorial(2)
             = 2 * factorial(1)
                   = 1              ← base case, now the way back
             = 2
       = 6
 = 24
```

```java
class Depth { static int d; }
static void endless() { Depth.d++; endless(); }
static long factorial(int n) {
    if (n < 0) throw new IllegalArgumentException("negative");
    return n <= 1 ? 1 : n * factorial(n - 1);
}
System.out.println(factorial(5) + " " + factorial(20) + " " + factorial(21));
try { endless(); } catch (StackOverflowError e) {
    System.out.println("StackOverflowError after more than 1,000 calls: " + (Depth.d > 1000));
}
```
**Output**:
```
120 2432902008176640000 -4249290049419214848
StackOverflowError after more than 1,000 calls: true
```

`factorial(21)` is wrong: the `long` has overflowed silently. For larger values use `BigInteger`.

**How to think**: do not follow all calls in your head. Assume that the call for the smaller problem already works, and ask only: "How do I get from there to my result?"

### 6.2 Classic Exercises

```java
static long power(long base, int exp) {                     // O(log n): halve the exponent
    if (exp == 0) return 1;
    long half = power(base, exp / 2);
    return exp % 2 == 0 ? half * half : half * half * base;
}
static int digitSum(int n) { return n == 0 ? 0 : n % 10 + digitSum(n / 10); }
static String reverse(String s) { return s.isEmpty() ? "" : reverse(s.substring(1)) + s.charAt(0); }
static boolean palindrome(String s, int l, int r) {
    return l >= r || s.charAt(l) == s.charAt(r) && palindrome(s, l + 1, r - 1);
}
static int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }

System.out.println(power(2, 30) + " " + digitSum(1994) + " " + reverse("ward") + " "
        + palindrome("level", 0, 4) + " " + gcd(48, 18));
```
**Output**:
```
1073741824 23 draw true 6
```

**Tower of Hanoi**: move n discs from A to C, never a larger one on a smaller one. Trust the recursion: move n − 1 discs away, move the largest one, move the n − 1 discs on top of it.

```java
static int hanoi(int n, char from, char to, char via, List<String> moves) {
    if (n == 0) return 0;
    int count = hanoi(n - 1, from, via, to, moves);
    moves.add(from + "→" + to);
    return count + 1 + hanoi(n - 1, via, to, from, moves);
}
var moves = new ArrayList<String>();
System.out.println(hanoi(3, 'A', 'C', 'B', moves) + " moves: " + moves);
System.out.println("20 discs: " + hanoi(20, 'A', 'C', 'B', new ArrayList<>()) + " moves");
```
**Output**:
```
7 moves: [A→C, A→B, C→B, A→C, B→A, B→C, A→C]
20 discs: 1048575 moves
```

It always needs 2ⁿ − 1 moves.

### 6.3 Backtracking: Try, Check, Undo

Backtracking is a systematic search. Imagine a maze: walk until you cannot continue, go back to the last fork, and take the next way.

```
 void search(state):
     if state is a solution:  save a COPY;  return
     for each choice:
         if the choice is allowed:
             make the choice          ← try
             search(new state)
             undo the choice          ← undo
```

**All subsets** (power set), for each element: with or without it.

```java
static void subsets(int[] a, int start, List<Integer> current, List<List<Integer>> result) {
    result.add(new ArrayList<>(current));                   // a COPY, because current will still change
    for (int i = start; i < a.length; i++) {
        current.add(a[i]);
        subsets(a, i + 1, current, result);
        current.remove(current.size() - 1);                 // undo
    }
}
var all = new ArrayList<List<Integer>>();
subsets(new int[]{1, 2, 3}, 0, new ArrayList<>(), all);
System.out.println(all.size() + ": " + all);
```
**Output**:
```
8: [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
```

"Print all subsequences" of a string is the same problem with characters.

**All permutations:**

```java
static void permute(List<Integer> rest, List<Integer> current, List<List<Integer>> result) {
    if (rest.isEmpty()) { result.add(new ArrayList<>(current)); return; }
    for (int i = 0; i < rest.size(); i++) {
        Integer x = rest.remove(i);
        current.add(x);
        permute(rest, current, result);
        current.remove(current.size() - 1);
        rest.add(i, x);                                     // back to the same place
    }
}
var perms = new ArrayList<List<Integer>>();
permute(new ArrayList<>(List.of(1, 2, 3)), new ArrayList<>(), perms);
System.out.println(perms.size() + ": " + perms);
```
**Output**:
```
6: [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

**Combination sum**: which combinations have the sum `target`, if each number may be used several times?

```java
static void combine(int[] a, int start, int target, Deque<Integer> current, List<List<Integer>> result) {
    if (target == 0) { result.add(new ArrayList<>(current)); return; }
    // sorted: everything after it is too large as well
    for (int i = start; i < a.length && a[i] <= target; i++) {
        current.addLast(a[i]);
        combine(a, i, target - a[i], current, result);      // i, not i + 1: the same number again
        current.removeLast();
    }
}
var sums = new ArrayList<List<Integer>>();
combine(new int[]{2, 3, 6, 7}, 0, 7, new ArrayDeque<>(), sums);
System.out.println(sums);
```
**Output**:
```
[[2, 2, 3], [7]]
```

**Letter combinations of a phone number:**

```java
class Phone { static final String[] KEYS = {"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"}; }
static void letters(String digits, String current, List<String> result) {
    if (current.length() == digits.length()) { result.add(current); return; }
    for (char c : Phone.KEYS[digits.charAt(current.length()) - '0'].toCharArray())
        letters(digits, current + c, result);  // a new string each time, so there is nothing to undo
}
var words = new ArrayList<String>();
letters("23", "", words);
System.out.println(words);
```
**Output**:
```
[ad, ae, af, bd, be, bf, cd, ce, cf]
```

| Problem | Next start | Results |
|---|---|---|
| Subsets, each element once | `i + 1` | 2ⁿ |
| Combinations with repetition | `i` | depends |
| Permutations | all that are not used | n! |

### 6.4 Backtracking on a Grid

**Rat in a maze**: find all ways from the top left to the bottom right (1 = free).

```java
static void walk(int[][] m, int r, int c, String way, List<String> ways) {
    if (r < 0 || c < 0 || r == m.length || c == m[0].length || m[r][c] == 0) return;  // outside, wall or visited
    if (r == m.length - 1 && c == m[0].length - 1) { ways.add(way); return; }
    m[r][c] = 0;                                            // mark as visited
    walk(m, r + 1, c, way + "D", ways);
    walk(m, r, c + 1, way + "R", ways);
    walk(m, r - 1, c, way + "U", ways);
    walk(m, r, c - 1, way + "L", ways);
    m[r][c] = 1;                                            // undo, so that other ways can use it
}
int[][] maze = {{1, 0, 0, 0}, {1, 1, 0, 1}, {1, 1, 0, 0}, {0, 1, 1, 1}};
var ways = new ArrayList<String>();
walk(maze, 0, 0, "", ways);
System.out.println(ways);
```
**Output**:
```
[DDRDRR, DRDDRR]
```

**Word search**: does the word exist in the grid as a connected path?

```java
static boolean exists(char[][] g, String word) {
    for (int r = 0; r < g.length; r++)
        for (int c = 0; c < g[0].length; c++)
            if (find(g, word, 0, r, c)) return true;
    return false;
}
static boolean find(char[][] g, String w, int i, int r, int c) {
    if (i == w.length()) return true;
    if (r < 0 || c < 0 || r == g.length || c == g[0].length || g[r][c] != w.charAt(i)) return false;
    char saved = g[r][c];
    g[r][c] = '#';                                          // each cell only once
    boolean ok = find(g, w, i + 1, r + 1, c) || find(g, w, i + 1, r - 1, c)
            || find(g, w, i + 1, r, c + 1) || find(g, w, i + 1, r, c - 1);
    g[r][c] = saved;
    return ok;
}
char[][] grid = {"ABCE".toCharArray(), "SFCS".toCharArray(), "ADEE".toCharArray()};
System.out.println(exists(grid, "ABCCED") + " " + exists(grid, "SEE") + " " + exists(grid, "ABCB"));
```
**Output**:
```
true true false
```

**N-Queens** (awareness): one queen per row. The column and the two diagonals must be free. On one diagonal `row − col` is constant, on the other `row + col`:

```java
static int queens(int n, int row, Set<Integer> cols, Set<Integer> d1, Set<Integer> d2) {
    if (row == n) return 1;
    int solutions = 0;
    for (int c = 0; c < n; c++) {
        if (cols.contains(c) || d1.contains(row - c) || d2.contains(row + c)) continue;             // check
        cols.add(c); d1.add(row - c); d2.add(row + c);                                              // try
        solutions += queens(n, row + 1, cols, d1, d2);
        cols.remove(c); d1.remove(row - c); d2.remove(row + c);                                     // undo
    }
    return solutions;
}
for (int n : new int[]{4, 6, 8})
    System.out.println(n + " queens: " + queens(n, 0, new HashSet<>(), new HashSet<>(), new HashSet<>())
            + " solutions");
```
**Output**:
```
4 queens: 2 solutions
6 queens: 4 solutions
8 queens: 92 solutions
```

A **Sudoku solver** works in the same way: find an empty cell, try 1 to 9, check row, column and box, continue, and undo if it leads nowhere.

---

## 7. Bit Manipulation (Stretch)

### 7.1 Operators

```java
static String bits(int x) { return String.format("%8s", Integer.toBinaryString(x & 0xFF)).replace(' ', '0'); }
int a = 12, b = 10;
System.out.println("a       " + bits(a) + "  12");
System.out.println("b       " + bits(b) + "  10");
System.out.println("a & b   " + bits(a & b) + "  " + (a & b) + "   both");
System.out.println("a | b   " + bits(a | b) + "  " + (a | b) + "  at least one");
System.out.println("a ^ b   " + bits(a ^ b) + "  " + (a ^ b) + "   exactly one");
System.out.println("~a      " + bits(~a) + "  " + (~a) + " = -a - 1");
System.out.println("a << 2  " + bits(a << 2) + "  " + (a << 2) + "  times 4");
System.out.println("a >> 2  " + bits(a >> 2) + "  " + (a >> 2) + "   divided by 4");
System.out.println("-16 >> 2 = " + (-16 >> 2) + ", -16 >>> 2 = " + (-16 >>> 2));
```
**Output**:
```
a       00001100  12
b       00001010  10
a & b   00001000  8   both
a | b   00001110  14  at least one
a ^ b   00000110  6   exactly one
~a      11110011  -13 = -a - 1
a << 2  00110000  48  times 4
a >> 2  00000011  3   divided by 4
-16 >> 2 = -4, -16 >>> 2 = 1073741820
```

`>>` keeps the sign, `>>>` fills with zeros. `HashMap` uses `h ^ (h >>> 16)` to mix the upper bits into the lower ones (Day 4).

### 7.2 Tricks

```java
static boolean powerOfTwo(int n) { return n > 0 && (n & (n - 1)) == 0; }     // 8 = 1000, 7 = 0111
static int countBits(int n) {                                                 // Brian Kernighan
    int count = 0;
    while (n != 0) { n &= n - 1; count++; }                                   // removes the lowest 1
    return count;
}
System.out.println(powerOfTwo(64) + " " + powerOfTwo(96) + " " + powerOfTwo(0));
System.out.println(countBits(13) + " " + Integer.bitCount(13) + " " + countBits(-1));

int x = 0b1010, i = 2;
System.out.println("is bit 2 set? " + ((x >> i & 1) == 1));
System.out.println("set:    " + Integer.toBinaryString(x | 1 << i));
System.out.println("clear:  " + Integer.toBinaryString(x & ~(1 << 3)) + " (bit 3)");
System.out.println("toggle: " + Integer.toBinaryString(x ^ 1 << 1) + " (bit 1)");
System.out.println("odd?    " + ((-7 & 1) == 1) + ", but -7 % 2 == 1 is " + (-7 % 2 == 1));
```
**Output**:
```
true false false
3 3 32
is bit 2 set? false
set:    1110
clear:  10 (bit 3)
toggle: 1000 (bit 1)
odd?    true, but -7 % 2 == 1 is false
```

The last line is a real bug in many programs: `-7 % 2` is −1. Check for odd numbers with `!= 0`, or with the bit.

**Reverse the bits** of an `int`:

```java
static int reverseBits(int n) {
    int result = 0;
    for (int k = 0; k < 32; k++) {
        result = result << 1 | n & 1;                       // take the last bit ...
        n >>>= 1;                                           // ... and move on
    }
    return result;
}
System.out.println(Integer.toBinaryString(reverseBits(0b1011)) + " "
        + (reverseBits(43261596) == Integer.reverse(43261596)));
```
**Output**:
```
11010000000000000000000000000000 true
```

### 7.3 Problems With XOR

Three rules are enough: `x ^ x = 0`, `x ^ 0 = x`, and the order does not matter. So **pairs cancel each other out**.

```java
static int single(int[] a) { int r = 0; for (int x : a) r ^= x; return r; }  // all others appear twice

static int missing(int[] a) {                                                            // 0..n, one is missing
    int r = a.length;
    for (int i = 0; i < a.length; i++) r ^= i ^ a[i];
    return r;
}
static int[] twoSingles(int[] a) {  // two values appear once
    int xor = single(a);                                    // = p ^ q
    int bit = xor & -xor;                                   // the lowest bit in which p and q are different
    int p = 0;
    for (int x : a) if ((x & bit) != 0) p ^= x;             // one group contains p, the other one q
    return new int[]{p, xor ^ p};
}
System.out.println(single(new int[]{4, 1, 2, 1, 2}) + " " + missing(new int[]{3, 0, 1, 4}) + " "
        + Arrays.toString(twoSingles(new int[]{1, 2, 1, 3, 2, 5})));

int p = 7, q = 9;
p ^= q; q ^= p; p ^= q;                                     // swap without a third variable
System.out.println(p + " " + q);
```
**Output**:
```
4 2 [3, 5]
9 7
```

> [!CAUTION]
> The XOR swap is a trick question and not good style. If both places are the same (`a[i]` and `a[i]`), the result is 0. In real code, use a third variable.

---

## 8. How to Behave in a Coding Round

### 8.1 Six Steps

| # | Step | What you say or do | Time |
|---|---|---|---|
| 1 | **Repeat the problem** | "So I get an array of integers and return …" | 1 min |
| 2 | **Ask** | Empty input? Negative numbers? Duplicates? Sorted? How large? | 1–2 min |
| 3 | **Example** | Write one by hand, including a special case | 1 min |
| 4 | **Simple solution first** | "The direct way is two loops, O(n²)." Do not write it yet | 1 min |
| 5 | **Improve and write** | Name the pattern, explain the idea, then write | 10–15 min |
| 6 | **Test** | Go through your code with the example, line by line, then with an empty input | 3 min |

Think aloud. A silent candidate with a correct solution often leaves a worse impression than one who explains the way and makes a small mistake.

**If you are stuck**: say what you know, try a small example, ask yourself "Which work do I repeat?" and "What would I like to look up immediately?" The answer to the second question is often a `HashMap`.

### 8.2 Which Pattern Fits?

| The text says | Think of |
|---|---|
| "sorted array", "pair with sum" | Two pointers or binary search |
| "subarray / substring", "longest", "shortest", "of size k" | Sliding window |
| "sum of a range", "subarrays with sum k" | Prefix sum, plus `HashMap` |
| "largest sum of a continuous part" | Kadane |
| "seen before", "count", "duplicate", "anagram" | `HashMap`, `HashSet`, `int[26]` |
| "next larger", "previous smaller" | Monotonic stack |
| "brackets", "nested", "undo" | Stack |
| "middle", "cycle", "n-th from the end" of a list | Two pointers with different speed or a lead |
| "all combinations", "all ways" | Backtracking |
| "the k largest" | Heap (Day 20) |
| "shortest path", "level by level" | BFS (Day 20) |
| "number of ways", "minimum cost" | Dynamic programming (Day 22) |
| "appears once, all others twice" | XOR |

### 8.3 A Complete Example

**Interviewer**: "Given an array of numbers, does it contain a duplicate within a distance of at most k?"

> **You**: "So for `[1, 2, 3, 1]` and k = 3 the answer is yes, because both ones are three positions apart. Can k be larger than the array? Can the array be empty?"
>
> **Interviewer**: "Both are possible."
>
> **You**: "The direct solution compares each element with the k elements after it. That is O(n · k). The repeated work is the search in the last k elements. If I keep them in a `HashSet`, each look-up is O(1). So it is a sliding window of size k with a set: O(n) time and O(k) space."

```java
static boolean nearbyDuplicate(int[] a, int k) {
    var window = new HashSet<Integer>();
    for (int i = 0; i < a.length; i++) {
        if (!window.add(a[i])) return true;                 // already among the last k
        if (window.size() > k) window.remove(a[i - k]);     // the oldest one leaves
    }
    return false;
}
System.out.println(nearbyDuplicate(new int[]{1, 2, 3, 1}, 3) + " "
        + nearbyDuplicate(new int[]{1, 2, 3, 1}, 2) + " " + nearbyDuplicate(new int[]{}, 5) + " "
        + nearbyDuplicate(new int[]{4, 4}, 0));
```
**Output**:
```
true false false false
```

> **You**: "Test with k = 2: the set contains 1, 2, 3, then it is larger than 2, so 1 leaves. The next 1 is new. Result false, correct. An empty array never enters the loop, so false."

---

## 9. Practice — Solved

The eight problems of the plan are solved above: largest sum of size k (2.3), Kadane (2.5), anagram (3.3), longest substring (3.4), reverse a list (4.3), detect a cycle (4.4), balanced parentheses (5.2), next greater element (5.3). **Write them again without looking.** The tasks here are variations, as interviewers like to ask them.

### 9.1 Window: Longest Row of Ones, With One Repair

**Task**: an attendance list contains 1 (present) and 0 (missing). What is the longest period if you may correct at most k entries?

```java
static int longestOnes(int[] a, int k) {
    int left = 0, zeros = 0, best = 0;
    for (int right = 0; right < a.length; right++) {
        if (a[right] == 0) zeros++;
        while (zeros > k) if (a[left++] == 0) zeros--;
        best = Math.max(best, right - left + 1);
    }
    return best;
}
System.out.println(longestOnes(new int[]{1, 1, 0, 1, 1, 1, 0, 1}, 1) + " " + longestOnes(new int[]{0, 0}, 0));
```
**Output**:
```
6 0
```

"You may change k entries" really means "a window with at most k zeros".

### 9.2 Kadane in a Circle

**Task**: the largest sum if the array is a circle, so the part may run over the end.

Either the best part does not cross the end (normal Kadane), or it does. In the second case, the part that is **left out** is a normal part with the smallest sum:

```java
static int maxCircular(int[] a) {
    int total = 0, curMax = 0, max = Integer.MIN_VALUE, curMin = 0, min = Integer.MAX_VALUE;
    for (int x : a) {
        curMax = Math.max(x, curMax + x); max = Math.max(max, curMax);
        curMin = Math.min(x, curMin + x); min = Math.min(min, curMin);
        total += x;
    }
    return max < 0 ? max : Math.max(max, total - min);      // all negative: total − min would be the empty part
}
System.out.println(maxCircular(new int[]{5, -3, 5}) + " " + maxCircular(new int[]{1, -2, 3, -2}) + " "
        + maxCircular(new int[]{-3, -2, -5}));
```
**Output**:
```
10 3 -2
```

### 9.3 Anagram: Find All Positions

**Task**: at which positions of `s` does an anagram of `p` begin? A fixed window plus letter counters:

```java
static List<Integer> findAnagrams(String s, String p) {
    var result = new ArrayList<Integer>();
    int[] diff = new int[26];
    for (char c : p.toCharArray()) diff[c - 'a']--;
    for (int i = 0; i < s.length(); i++) {
        diff[s.charAt(i) - 'a']++;
        if (i >= p.length()) diff[s.charAt(i - p.length()) - 'a']--;
        if (Arrays.stream(diff).allMatch(x -> x == 0)) result.add(i - p.length() + 1);
    }
    return result;
}
System.out.println(findAnagrams("cbaebabacd", "abc") + " " + findAnagrams("abab", "ab"));
```
**Output**:
```
[0, 6] [0, 1, 2]
```

The comparison costs 26 steps per position, a constant. So it stays O(n).

### 9.4 Strings: Is One a Rotation of the Other?

**Task**: is "erbottlewat" a rotation of "waterbottle"? Every rotation of `s` is contained in `s + s`:

```java
static boolean isRotation(String a, String b) { return a.length() == b.length() && (a + a).contains(b); }
System.out.println(isRotation("waterbottle", "erbottlewat") + " " + isRotation("ward", "draw"));
```
**Output**:
```
true false
```

### 9.5 List: Reorder

**Task**: change `1→2→3→4→5` to `1→5→2→4→3`. This combines three building blocks: find the middle, reverse the second half, merge.

```java
static void reorder(ListNode head) {
    if (head == null) return;
    ListNode slow = head, fast = head;
    while (fast.next != null && fast.next.next != null) { slow = slow.next; fast = fast.next.next; }
    ListNode second = null, cur = slow.next;
    slow.next = null;                                       // cut the list; forgetting this creates a cycle
    while (cur != null) { ListNode next = cur.next; cur.next = second; second = cur; cur = next; }
    for (ListNode first = head; second != null; ) {
        ListNode n1 = first.next, n2 = second.next;
        first.next = second; second.next = n1;
        first = n1; second = n2;
    }
}
ListNode l1 = ListNode.of(1, 2, 3, 4, 5), l2 = ListNode.of(1, 2, 3, 4);
reorder(l1); reorder(l2);
System.out.println(l1 + "   " + l2);
```
**Output**:
```
1 → 5 → 2 → 4 → 3   1 → 4 → 2 → 3
```

### 9.6 Cycle Without a List: the Duplicate Number

**Task**: n + 1 numbers from 1 to n, one value appears more than once. Find it **without changing the array and with O(1) space**. Read each value as "next index". The duplicate is the place where two arrows meet, so it is the start of a cycle:

```java
static int findDuplicate(int[] a) {
    int slow = a[0], fast = a[a[0]];
    while (slow != fast) { slow = a[slow]; fast = a[a[fast]]; }
    int p = 0;
    while (p != slow) { p = a[p]; slow = a[slow]; }
    return p;
}
System.out.println(findDuplicate(new int[]{1, 3, 4, 2, 2}) + " " + findDuplicate(new int[]{3, 1, 3, 4, 2}));
```
**Output**:
```
2 3
```

### 9.7 Stack: Remove Neighbouring Duplicates

**Task**: remove two equal neighbours again and again: "abbaca" → "aaca" → "ca". A `StringBuilder` can be a stack:

```java
static String removePairs(String s) {
    var stack = new StringBuilder();
    for (char c : s.toCharArray()) {
        int last = stack.length() - 1;
        if (last >= 0 && stack.charAt(last) == c) stack.deleteCharAt(last);
        else stack.append(c);
    }
    return stack.toString();
}
System.out.println(removePairs("abbaca") + " '" + removePairs("abccba") + "'");
```
**Output**:
```
ca ''
```

### 9.8 Monotonic Stack: Warmer Days

**Task**: for each day, how many days must you wait for a warmer one?

```java
static int[] waitDays(int[] t) {
    int[] result = new int[t.length];
    var waiting = new ArrayDeque<Integer>();
    for (int i = 0; i < t.length; i++) {
        while (!waiting.isEmpty() && t[waiting.peek()] < t[i]) {
            int day = waiting.pop();
            result[day] = i - day;
        }
        waiting.push(i);
    }
    return result;
}
System.out.println(Arrays.toString(waitDays(new int[]{73, 74, 75, 71, 69, 72, 76, 73})));
```
**Output**:
```
[1, 1, 4, 2, 1, 1, 0, 0]
```

It is "next greater element" with the distance instead of the value. Because the stack stores **indexes**, this is only one changed line.

### 9.9 LRU Cache

**Task**: a cache with a fixed size. When it is full, the entry that has not been used for the longest time leaves. `get` and `put` in O(1). It combines this day (doubly linked list) with Day 4 (`HashMap`):

```
 HashMap:  key → node                         finds the node in O(1)
 List:     [oldest] ⇄ … ⇄ [newest]            moves and removes in O(1)
```

```java
class LruCache<K, V> {
    private class Node { K key; V value; Node prev, next; }
    private final Map<K, Node> map = new HashMap<>();
    private final Node head = new Node(), tail = new Node();  // head.next = oldest, tail.prev = newest
    private final int capacity;
    LruCache(int capacity) { this.capacity = capacity; head.next = tail; tail.prev = head; }

    V get(K key) {
        Node n = map.get(key);
        if (n == null) return null;
        unlink(n); append(n);                               // it is now the newest
        return n.value;
    }
    void put(K key, V value) {
        Node n = map.get(key);
        if (n != null) unlink(n);
        else {
            // this is why the node knows its key
            if (map.size() == capacity) { map.remove(head.next.key); unlink(head.next); }
            n = new Node(); n.key = key; map.put(key, n);
        }
        n.value = value;
        append(n);
    }
    private void unlink(Node n) { n.prev.next = n.next; n.next.prev = n.prev; }
    private void append(Node n) { n.prev = tail.prev; n.next = tail; tail.prev.next = n; tail.prev = n; }
    @Override public String toString() {
        var j = new StringJoiner(" ");
        for (Node n = head.next; n != tail; n = n.next) j.add(n.key + "=" + n.value);
        return j.toString();
    }
}
var cache = new LruCache<String, Integer>(2);
cache.put("A", 1); cache.put("B", 2);
cache.get("A");
cache.put("C", 3);                                          // B was not used for the longest time
System.out.println(cache + ", B = " + cache.get("B"));

var shortVersion = new LinkedHashMap<String, Integer>(16, 0.75f, true) {  // true = order of access
    @Override protected boolean removeEldestEntry(Map.Entry<String, Integer> e) { return size() > 2; }
};
shortVersion.put("A", 1); shortVersion.put("B", 2); shortVersion.get("A"); shortVersion.put("C", 3);
System.out.println(shortVersion);
```
**Output**:
```
A=1 C=3, B = null
{A=1, C=3}
```

Show the short version first. Then offer: "I can also write it with a map and a list."

---

## 10. Common Mistakes & Anti-Patterns

### Mistake 1: Writing Code Before Understanding the Problem

You solve the wrong problem perfectly. ✅ Repeat it, ask about special cases, write an example.

### Mistake 2: Off by One

`i <= a.length` reads one element too many. ✅ Test every loop with 0, 1 and 2 elements. `while (left < right)` is right if both point to the same element at the end and nothing is left to do; `<=` if this last element must still be checked.

### Mistake 3: Forgetting `null` and Empty Input

```java
static int firstLength(String... s) { return s[0].length(); }
try { firstLength(); } catch (ArrayIndexOutOfBoundsException e) { System.out.println(e.getMessage()); }
```
**Output**:
```
Index 0 out of bounds for length 0
```

✅ The first line of the method handles it, or you state the assumption clearly.

### Mistake 4: Integer Overflow

```java
int low = 1_500_000_000, high = 2_000_000_000;
System.out.println((low + high) / 2 + " instead of " + (low + (high - low) / 2));
```
**Output**:
```
-397483648 instead of 1750000000
```

✅ `low + (high - low) / 2`, and `long` for sums and products.

### Mistake 5: Losing the Rest of the List

`cur.next = prev;` before `next` was saved, and the remaining nodes are unreachable. ✅ First save, then change.

### Mistake 6: `==` for Strings and Boxed Numbers

```java
Integer a = 1000, b = 1000;
var stack = new ArrayDeque<>(List.of(1000, 1000));
System.out.println((a == b) + " " + a.equals(b) + " " + (stack.pop() == stack.pop()));
```
**Output**:
```
false true false
```

Two values from a `Deque<Integer>` are **objects**. With small test values up to 127 it works by accident (Day 2). ✅ `equals`, or store them in an `int` first.

### Mistake 7: Adding the Same List to the Result

`result.add(current)` instead of `result.add(new ArrayList<>(current))` in backtracking. In the end, all results are the same empty list. ✅ Always save a copy.

### Mistake 8: Hidden Quadratic Code

`s += c` in a loop, `list.contains` in a loop, `list.remove(0)` as a queue. ✅ `StringBuilder`, `HashSet`, `ArrayDeque`.

### Mistake 9: Forgetting the Stack of the Recursion

"My recursive solution needs O(1) space" is wrong. ✅ It is O(depth).

### Mistake 10: Learning Solutions by Heart

The interviewer changes one detail, and everything is lost. ✅ Learn the **pattern** and the reason why it works. Then solve variations, as in section 9.

---

## 11. Interview Questions & Answers

### Category A: Complexity (7 Questions)

---

**Q1 🟢: What does O(n) mean?**

**Answer**: The number of steps grows in proportion to the size of the input. If the input doubles, the work doubles. Constant factors are ignored, so it does not tell the time in seconds.

---

**Q2 🟢: Name the usual classes from fast to slow.**

**Answer**: O(1), O(log n), O(n), O(n log n), O(n²), O(2ⁿ), O(n!). With one example each: array access, binary search, one loop, merge sort, all pairs, all subsets, all permutations.

---

**Q3 🟡: What is amortized complexity?**

**Answer**: The average cost of an operation over a long sequence. `ArrayList.add` sometimes copies the whole array, but because the array grows by a factor of 1.5, this happens so rarely that each call costs O(1) on average.

---

**Q4 🟡: Is a nested loop always O(n²)?**

**Answer**: No. It depends on how often the inner line runs in total. In a sliding window, the inner loop moves the left border at most n times altogether, so it is O(n). If the inner loop always has five rounds, it is O(n) too.

---

**Q5 🟡: What is the difference between auxiliary space and total space?**

**Answer**: Auxiliary space is only the additional memory of the algorithm, total space includes the input. The call stack counts as auxiliary space, so recursion with depth n needs O(n).

---

**Q6 🔴: What is the complexity of the naive Fibonacci, and how do you improve it?**

**Answer**: About O(2ⁿ), because each call makes two more and the same values are calculated again and again. With memoization it is O(n) time and space, and with two variables in a loop O(n) time and O(1) space.

---

**Q7 🔴: The input has 100,000 elements. Is an O(n²) solution fast enough?**

**Answer**: That is 10¹⁰ steps, so roughly minutes and not one second. I need O(n log n) or O(n): sorting, a `HashMap`, two pointers or a sliding window.

### Category B: Arrays (12 Questions)

---

**Q8 🟢: How do you find the second largest element?**

**Answer**: In one pass with two variables. A new maximum moves the old one to second place. A value between the two replaces the second. I ignore equal values and start with "nothing found" instead of 0, because of negative numbers. O(n) time, O(1) space.

---

**Q9 🟢: How do you move all zeros to the end?**

**Answer**: With a write pointer. I go through the array, and each value that is not zero is swapped to the write position, which then moves on. The order is kept, O(n) time and O(1) space.

---

**Q10 🟡: How do you rotate an array by k without a second array?**

**Answer**: Three reversals: everything, the first k, the rest. Before that, `k %= n`. O(n) time and O(1) space.

---

**Q11 🟡: When do you use two pointers?**

**Answer**: If the array is sorted and I look for a pair, if I compare from both ends, or if I change an array in place with a read and a write position. It replaces an O(n²) search over all pairs with O(n).

---

**Q12 🟡: Why does two pointers work for "pair with sum" in a sorted array?**

**Answer**: If the smallest plus the largest remaining value is too small, the smallest cannot reach the sum with any partner, so I may drop it. If the sum is too large, the same is true for the largest one. Each step removes one element safely.

---

**Q13 🟡: When do you use a sliding window?**

**Answer**: For the best continuous part of an array or string. The right border takes an element in, the left border moves while a condition is broken. Each element enters and leaves once, so it is O(n).

---

**Q14 🟡: Explain Kadane's algorithm.**

**Answer**: For each element I decide whether to continue the previous part or to start anew: `current = max(x, current + x)`. The largest `current` is the result. I start with the first element, so that it also works for only negative numbers. O(n) time, O(1) space.

---

**Q15 🔴: How do you count the subarrays with sum k?**

**Answer**: With prefix sums in a `HashMap`. At each position with the sum s, I look up how often the sum s − k has occurred before. The map starts with the sum 0 counted once. O(n) time and space. A sliding window does not work, because negative numbers are possible.

---

**Q16 🔴: How do you find the product of all other elements without division?**

**Answer**: Two passes. From left to right I store the product of everything before the element, from right to left I multiply by the product of everything after it. O(n) time and no additional array except the result.

---

**Q17 🟢: How do you find the best day to buy and sell a stock?**

**Answer**: I go through the prices once and remember the lowest one until now. For each day, I compare the profit of selling today with the best profit. O(n) time, O(1) space. If many trades are allowed, I add up all rises.

---

**Q18 🔴: Explain the Dutch National Flag algorithm.**

**Answer**: Three pointers divide the array into 0, 1, unknown and 2. A 0 is swapped to the front, a 2 to the back, a 1 stays. After a swap with the back, `mid` does not move, because the new value has not been checked yet. One pass, O(1) space.

---

**Q19 🟡: How does the Boyer–Moore vote work?**

**Answer**: I keep a candidate and a counter. The same value increases it, another one decreases it, and at 0 the next value becomes the candidate. An element with more than half of all places survives. If a majority is not guaranteed, I count it in a second pass.

### Category C: Strings (7 Questions)

---

**Q20 🟢: How do you check whether two strings are anagrams?**

**Answer**: Equal length, then count the letters of the first one up and of the second one down in an `int[26]`. All counters must be 0. O(n) time and constant space. For Unicode I would use a `HashMap`.

---

**Q21 🟢: How do you find the first character that does not repeat?**

**Answer**: Count all characters in a first pass, and in a second pass return the first one with the count 1. A `LinkedHashMap` keeps the order. O(n).

---

**Q22 🟡: How do you find the longest substring without repeating characters?**

**Answer**: Sliding window with a map from the character to its last position. If the character is already inside the window, the left border jumps behind it. It must never move back, which is why I check `before >= left`. O(n).

---

**Q23 🟡: How do you find the longest palindromic substring?**

**Answer**: I take each of the 2n − 1 centres and expand to both sides as long as the characters are equal. The centres between two characters cover even lengths. O(n²) time, O(1) space.

---

**Q24 🟡: How do you group anagrams?**

**Answer**: In a `HashMap` whose key is the word with sorted letters. All anagrams have the same key. Instead of sorting, I can also use the letter counts as the key, which is faster for long words.

---

**Q25 🟡: Which special cases does `atoi` have?**

**Answer**: Leading spaces, a sign, characters after the number, no digits at all, and values outside the `int` range. I check the overflow before the multiplication, not after it.

---

**Q26 🟡: Why is `s += c` in a loop bad?**

**Answer**: Strings are immutable, so each step copies everything until now. That is O(n²) in total. `StringBuilder` appends in amortized O(1).

### Category D: Linked Lists (10 Questions)

---

**Q27 🟢: How do you reverse a linked list?**

**Answer**: With three references: save `next`, turn the arrow of the current node to `prev`, move both on. At the end `prev` is the new head. O(n) time, O(1) space. The recursive version needs O(n) stack.

---

**Q28 🟢: How do you find the middle in one pass?**

**Answer**: A slow pointer makes one step, a fast one two. When the fast one reaches the end, the slow one is in the middle. With an even length I say which of the two middle nodes I return.

---

**Q29 🟡: How do you detect a cycle, and where does it start?**

**Answer**: With Floyd's algorithm: if the slow and the fast pointer meet, there is a cycle. Then one pointer starts again at the head, and both go one step at a time. They meet at the start of the cycle. O(n) time, O(1) space.

---

**Q30 🔴: Why does the fast pointer not jump over the slow one?**

**Answer**: Inside the cycle, the distance between them shrinks by exactly one per round. So it reaches zero and cannot skip it.

---

**Q31 🟡: How do you remove the n-th node from the end in one pass?**

**Answer**: Two pointers with a distance of n. When the first one is at the last node, the second one is directly before the node to be removed. A dummy node covers the case that the head is removed.

---

**Q32 🟡: What is a dummy node good for?**

**Answer**: It stands before the head, so that every real node has a predecessor. Inserting, deleting and merging then need no special case for the first element. The result is `dummy.next`.

---

**Q33 🟡: How do you find the intersection of two lists?**

**Answer**: Two pointers walk through their own list and then through the other one. Both walk the same total distance and meet at the common node, or at `null`. O(n + m) time, O(1) space.

---

**Q34 🟢: What is the difference between a singly and a doubly linked list?**

**Answer**: In a doubly linked list, each node also knows its predecessor. So I can go backwards and delete a known node in O(1). It costs one more reference per node.

---

**Q35 🟡: When is a linked list better than an array?**

**Answer**: If I insert or remove at a position that I already have as a node, as in an LRU cache. For access by index and for simply going through all elements, the array is much better, also because of the CPU cache.

---

**Q36 🔴: Design an LRU cache.**

**Answer**: A `HashMap` from the key to the node, and a doubly linked list in the order of use. `get` moves the node to the end, `put` removes the first node if the cache is full. Both are O(1). In Java, a `LinkedHashMap` with access order and `removeEldestEntry` does it in three lines.

### Category E: Stacks, Recursion, Bits (11 Questions)

---

**Q37 🟢: What is a stack, and where is it used?**

**Answer**: A structure with LIFO order. Examples are the call stack, undo, checking brackets, evaluating expressions, and depth-first search. `push`, `pop` and `peek` are O(1).

---

**Q38 🟢: Why `ArrayDeque` instead of `Stack`?**

**Answer**: `Stack` extends `Vector`: all methods are synchronized, and it allows access by index. `ArrayDeque` is faster and has a clean interface. The Java documentation itself recommends it.

---

**Q39 🟢: How do you check balanced parentheses?**

**Answer**: I push the expected closing bracket for every opening one. A closing bracket must be equal to the top of the stack, and at the end the stack must be empty. O(n) time and space.

---

**Q40 🟡: How do you find the next greater element in O(n)?**

**Answer**: With a stack of indexes that still wait for an answer. A new element is the answer for all smaller ones on top of the stack. Each index is pushed once and popped at most once, so it is linear.

---

**Q41 🟡: How do you build a stack with `getMin` in O(1)?**

**Answer**: Each entry stores the value and the minimum up to this point. After `pop`, the entry below knows the correct minimum. It costs O(n) additional memory.

---

**Q42 🟡: What is the difference between recursion and iteration?**

**Answer**: Recursion is often clearer for trees and backtracking, but each call needs a stack frame, and Java does not optimise tail recursion. For simple linear work I use a loop.

---

**Q43 🟡: Explain backtracking.**

**Answer**: I build a solution step by step. If a choice is allowed, I make it, search on, and then undo it to try the next one. Examples are permutations, subsets, N-Queens and Sudoku. The time is usually exponential, so checking early is important.

---

**Q44 🟡: How do you evaluate a postfix expression?**

**Answer**: Numbers go on a stack. For an operator, I take the top two values, the first one is the right operand, and push the result. At the end, one value is left. Brackets and priorities are not needed.

---

**Q45 🔴: How many subsets and permutations does a set with n elements have, and what does that mean for the time?**

**Answer**: 2ⁿ subsets and n! permutations. An algorithm that lists all of them cannot be faster than that. So it only works for small n, around 20 for subsets and 10 for permutations.

---

**Q46 🟡: How do you check whether a number is a power of two?**

**Answer**: `n > 0 && (n & (n - 1)) == 0`. A power of two has exactly one bit set, and `n & (n - 1)` removes the lowest one.

---

**Q47 🟡: All numbers appear twice, only one appears once. Find it with O(1) space.**

**Answer**: XOR over all numbers. Equal values cancel each other, because `x ^ x = 0`, and the single one is left.

### Category F: Predict the Output (10 Questions)

---

**Q48 🟡: Predict the output — how often does the inner line run?**
```java
int count = 0;
for (int i = 1; i <= 16; i *= 2)
    for (int j = 0; j < i; j++) count++;
System.out.println(count);
```
**Answer**:
```
31
```

1 + 2 + 4 + 8 + 16. The sum is less than 2n, so this nested loop is O(n), not O(n log n).

---

**Q49 🔴: Predict the output — `remove` in a list:**
```java
var list = new ArrayList<>(List.of(5, 2, 1));
list.remove(1);
list.remove(Integer.valueOf(5));
System.out.println(list);
```
**Answer**:
```
[1]
```

`remove(int)` removes by **index**, `remove(Object)` by value. In backtracking code, this mistake is hard to find.

---

**Q50 🟡: Predict the output — stack order:**
```java
Deque<Integer> d = new ArrayDeque<>();
d.push(1); d.push(2); d.add(3); d.offerFirst(4);
System.out.println(d + " " + d.pop() + " " + d.pollLast());
```
**Answer**:
```
[4, 2, 1, 3] 4 3
```

`push` and `offerFirst` work at the front, `add` at the back. Do not mix stack and queue methods.

---

**Q51 🟡: Predict the output — a character calculation:**
```java
char c = 'a';
System.out.println(c + 1);
System.out.println((char) (c + 1));
System.out.println('7' - '0' + "" + '7' + '0');
```
**Answer**:
```
98
b
770
```

`char + int` is an `int`. In the last line, `'7' - '0'` is 7, and after the empty string everything is text.

---

**Q52 🔴: Predict the output — the result list of backtracking:**
```java
var result = new ArrayList<List<Integer>>();
var current = new ArrayList<Integer>();
for (int i = 1; i <= 3; i++) { current.add(i); result.add(current); current.remove(0); }
System.out.println(result);
```
**Answer**:
```
[[], [], []]
```

Three references to the same list, and this list is empty at the end. A copy was necessary.

---

**Q53 🟡: Predict the output — what does this method do?**
```java
static int mystery(int n) { return n == 0 ? 0 : (n & 1) + mystery(n >>> 1); }
System.out.println(mystery(7) + " " + mystery(8) + " " + mystery(-1));
```
**Answer**:
```
3 1 32
```

It counts the bits with the value 1. −1 consists of 32 ones, and because of `>>>` the recursion ends.

---

**Q54 🔴: Predict the output — a list without saving `next`:**
```java
ListNode head = ListNode.of(1, 2, 3);
ListNode prev = null, cur = head;
while (cur != null) { cur.next = prev; prev = cur; cur = cur.next; }
System.out.println(prev);
```
**Answer**:
```
1
```

After `cur.next = prev`, `cur.next` is `null`. The loop ends after one round, and 2 and 3 are lost.

---

**Q55 🟡: Predict the output — the middle:**
```java
ListNode slow = ListNode.of(1, 2, 3, 4, 5, 6), fast = slow;
while (fast.next != null && fast.next.next != null) { slow = slow.next; fast = fast.next.next; }
System.out.println(slow.val);
```
**Answer**:
```
3
```

This condition stops earlier, so it is the **first** of the two middle nodes. With `fast != null && fast.next != null` it would be 4.

---

**Q56 🔴: Predict the output — shifts:**
```java
System.out.println((1 << 31) + " " + (1 << 32) + " " + (1L << 32) + " " + (5 & 3 | 8));
```
**Answer**:
```
-2147483648 1 4294967296 9
```

`1 << 31` is the sign bit. For an `int`, only the last 5 bits of the distance count, so `<< 32` is `<< 0`. `&` binds more strongly than `|`.

---

**Q57 🟡: Predict the output — two calls in one method:**
```java
static void print(int n) {
    if (n == 0) return;
    System.out.print(n + " ");
    print(n - 1);
    System.out.print(n + " ");
}
print(3);
```
**Answer**:
```
3 2 1 1 2 3 
```

The first line runs on the way down, the last line on the way back. This is the difference between preorder and postorder in trees (Day 20).

---

> [!TIP]
> **Day 19 Completion Checklist** ✅
> - [ ] Can name the complexity of a piece of code and give the reason
> - [ ] Can explain amortized O(1) with `ArrayList`
> - [ ] Can reverse and rotate an array in place
> - [ ] Can solve "pair with sum" and "container with most water" with two pointers
> - [ ] Know the template of the sliding window, for longest and shortest
> - [ ] Can explain prefix sums with a `HashMap`
> - [ ] Can write Kadane in one minute, also for negative numbers
> - [ ] Can solve anagram, palindrome and longest unique substring
> - [ ] Know the special cases of `atoi`
> - [ ] Can reverse a linked list without looking
> - [ ] Can explain Floyd's cycle detection and why it works
> - [ ] Use a dummy node for lists
> - [ ] Can write balanced parentheses, min stack and next greater element
> - [ ] Know why `ArrayDeque` is better than `Stack`
> - [ ] Can write subsets and permutations with try, check, undo
> - [ ] Know the three XOR rules
> - [ ] Go through the six steps in every practice problem
> - [ ] Can build an LRU cache with a map and a list
> - [ ] Can predict the output for every question in Category F

---

**Tomorrow (Day 20)**: DSA Part 2 — queues, trees, all sorting algorithms, binary search, hashing, graphs, heaps and tries 🚀
