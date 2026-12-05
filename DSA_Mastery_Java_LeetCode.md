# DSA Mastery: Java + LeetCode Edition
### Goal: crack MAANG → top 1% problem solver → competitive programming in parallel

> Every topic in this guide has: **core idea → invariant (why it works) → when to recognise it → Java template → Easy / Medium / Hard problems → mastery check.**
>
> Templates are here so you understand the *shape* of each technique. **Don't memorise them.** Read one, understand every line, close it, and rewrite it from scratch. When you can rebuild a template from its invariant, you own the topic.

---

## Table of Contents

- [How to Use This Guide](#how-to-use-this-guide)
- [Part A — The Learning Method](#part-a--the-learning-method)
- [Part B — Java for DSA](#part-b--java-for-dsa)
- [Phase 1 — Foundations](#phase-1--foundations-week-1)
- [Phase 2 — Core Linear Techniques](#phase-2--core-linear-techniques-weeks-27)
  - 1 Arrays & Hashing · 2 Prefix Sum · 3 Two Pointers · 4 Sliding Window · 5 Binary Search · 6 Sorting & Quickselect · 7 Stack & Monotonic Stack · 8 Deque & Monotonic Deque · 9 Linked List · 10 Matrix
- [Phase 3 — Recursion, Trees, Heaps, Tries](#phase-3--recursion-trees-heaps-tries-weeks-812)
  - 11 Backtracking · 12 Binary Trees · 13 BST · 14 Heaps · 15 Trie
- [Phase 4 — Graphs](#phase-4--graphs-weeks-1317)
  - 16 BFS/DFS · 17 Topo Sort, Cycles, Bipartite · 18 Shortest Paths · 19 DSU & MST · 20 Bridges, Euler Path
- [Phase 5 — Greedy & Intervals](#phase-5--greedy--intervals-weeks-1819)
  - 21 Greedy · 22 Intervals & Sweep Line
- [Phase 6 — Dynamic Programming](#phase-6--dynamic-programming-weeks-2026)
  - 23 Framework & 1D · 24 Knapsack · 25 LIS · 26 Grid · 27 Two Strings · 28 Interval · 29 Tree DP · 30 Bitmask · 31 Digit DP · 32 State Machine & Games
- [Phase 7 — Advanced Topics](#phase-7--advanced-topics-weeks-2731)
  - 33 Bits · 34 Math & Combinatorics · 35 Fenwick Tree · 36 Segment Tree · 37 String Algorithms · 38 Binary Lifting · 39 Design Problems
- [Part D — Interview Mastery](#part-d--interview-mastery)
- [Part E — Competitive Programming in Parallel (Java)](#part-e--competitive-programming-in-parallel-java)
- [Part F — Schedule, Milestones, Final Checklist](#part-f--schedule-milestones-final-checklist)

---

## How to Use This Guide

### Legend
- Problem numbers are **LeetCode** numbers (search "LeetCode 875" to find one).
- ⭐ = **core problem**: do these first. If you're short on time, the ⭐ problems alone cover each topic.
- 🔒 = LeetCode Premium.
- 🟢 Easy · 🟡 Medium · 🔴 Hard

### Workflow for every topic (do not skip steps)
1. **Learn:** read the core idea and invariant. Work one example by hand on paper.
2. **Template:** type out the template while understanding each line, then **close it and rewrite it from memory of the logic**.
3. **🟢 Easy:** do all of them. Fast confidence, and they check that you understood the template.
4. **🟡 Medium:** all ⭐ problems, then as many others as you need until new ones feel routine.
5. **🔴 Hard:** at least 2–3. This is where real understanding gets tested.
6. **Mastery check:** answer the questions at the end of the topic *out loud* without notes.

### Timeline (≈ 15–20 hrs/week)

| Month | LeetCode focus | CP in parallel |
|---|---|---|
| 1 | Phase 1 + Phase 2 (topics 1–6) | None yet: focus on Java fluency |
| 2 | Phase 2 (topics 7–10) + Phase 3 starts | 1 contest/week: Codeforces Div. 4/Div. 3 or AtCoder ABC |
| 3 | Phase 3 complete | 1 contest/week + upsolve |
| 4 | Phase 4 (graphs) + Phase 5 | 1 contest/week + 5 CF problems/week |
| 5–6 | Phase 6 (DP) | 1–2 contests/week |
| 7 | Phase 7 + interview mocks | 2 contests/week |
| 8 | Interview mastery, company tags, **apply** | 2 contests/week |
| 9+ | Maintain (contests + Hards) | CP becomes main training → Expert → CM → Master |

**LeetCode contests:** start weekly + biweekly contests from **month 2**, every week, no exceptions. Always upsolve the problem you missed.

---

## Part A — The Learning Method

### A1. The Solving Protocol (every problem, every time)
1. **Restate** the problem in one line. Note the constraints because **they tell you the target complexity** (see Phase 1).
2. **Work 2–3 examples by hand**, including an edge case (empty, size 1, duplicates, negatives, max values).
3. **State the brute force** and its complexity, even if it's obviously too slow.
4. **Find the waste:** what does brute force recompute? What's monotonic? Would sorting help? What structure does the answer have?
5. **Pick a technique *because of that observation*,** not because the problem "looks like" one you've seen. Sketch why it's correct.
6. **Plan, then code** cleanly.
7. **Dry-run** your code on the example, then on the edge cases.
8. **Reflect:** write down the one-sentence key insight (A3).

### A2. When You're Stuck (the hint ladder)
Think *actively* before asking for help: draw it, try small cases, write out the brute force.

| Level | Think time before first hint |
|---|---|
| Easy | 15 min |
| Medium | 30–40 min |
| Hard | 60 min |

Then take the **smallest** hint that unblocks you:
1. Topic tag only → retry 10 min
2. First line of the editorial / hint → retry 15 min
3. Full approach (no code) → code it yourself
4. Look at code **only** to debug after your own attempt

**After using any hint:** close everything, code it from scratch, and mark it for re-solving.

### A3. Journal + Spaced Re-solving (this is what turns practice into mastery)
For every non-trivial problem, write:
```
#875 Koko Eating Bananas | Binary Search on Answer | Solved: with hint L2
Key insight: hours(speed) is decreasing in speed → binary search the smallest speed with hours ≤ h.
Signal I missed: "minimum X such that condition holds" + checking a given X is easy.
Mistake: overflow summing hours → use long.
Re-solve: [ ] +3d  [ ] +10d  [ ] +30d
```
Anything not solved independently gets **re-solved from a blank editor** on days +3, +10 and +30. You're re-deriving the idea, not recalling code.

### A4. What "mastered" means
You've mastered a topic when you can:
- explain **why** the technique is correct (the invariant),
- give a case where it **fails** and say what to use instead,
- solve an **unseen Medium in ≤ 25 min**,
- handle follow-ups ("what if input is a stream?", "what if values are negative?").

---

## Part B — Java for DSA

### B1. Collections Cheat Sheet

| Need | Use | Key methods | Complexity |
|---|---|---|---|
| Dynamic array | `ArrayList<Integer>` | `add, get, set, remove(int idx)` | O(1) amortised add, O(n) remove middle |
| Hash map | `HashMap<K,V>` | `getOrDefault, merge, computeIfAbsent, containsKey` | O(1) avg |
| Hash set | `HashSet<T>` | `add` (returns false if present), `contains, remove` | O(1) avg |
| Sorted map | `TreeMap<K,V>` | `floorKey, ceilingKey, lowerKey, higherKey, firstKey, lastKey, pollFirstEntry, headMap, tailMap` | O(log n) |
| Sorted set | `TreeSet<T>` | `floor, ceiling, lower, higher, first, last, pollFirst` | O(log n) |
| Stack | `ArrayDeque<Integer>` | `push, pop, peek` | O(1) |
| Queue | `ArrayDeque<Integer>` | `offer, poll, peek` | O(1) |
| Deque | `ArrayDeque<Integer>` | `offerFirst/Last, pollFirst/Last, peekFirst/Last` | O(1) |
| Min-heap | `PriorityQueue<Integer>` | `offer, poll, peek, size` | O(log n) offer/poll |
| Max-heap | `new PriorityQueue<>(Collections.reverseOrder())` | same | O(log n) |
| Multiset | `TreeMap<Integer,Integer>` (value → count) | `merge(x, 1, Integer::sum)`, remove when count hits 0 | O(log n) |
| Insertion-ordered map | `LinkedHashMap` | can act as an LRU cache with `accessOrder=true` | O(1) |

### B2. Idioms You'll Use Daily
```java
// Frequency counting
Map<Integer, Integer> freq = new HashMap<>();
for (int x : nums) freq.merge(x, 1, Integer::sum);       // or freq.put(x, freq.getOrDefault(x, 0) + 1)

int[] cnt = new int[26];                                  // faster for lowercase letters
for (char c : s.toCharArray()) cnt[c - 'a']++;

// Grouping
Map<String, List<String>> groups = new HashMap<>();
groups.computeIfAbsent(key, k -> new ArrayList<>()).add(word);

// Sorting
Arrays.sort(arr);                                         // int[] ascending
Integer[] boxed = ...; Arrays.sort(boxed, Collections.reverseOrder());
Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));   // int[][] by first column
list.sort((a, b) -> a.end != b.end ? Integer.compare(a.end, b.end) : Integer.compare(a.start, b.start));

// Heaps with arrays
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));

// Strings
StringBuilder sb = new StringBuilder();  sb.append(c);  sb.reverse();  sb.toString();
char[] cs = s.toCharArray();  Arrays.sort(cs);  String key = new String(cs);
String.valueOf(cs);  s.substring(l, r);  // [l, r)

// 2D array fill
int[][] dp = new int[n][m];
for (int[] row : dp) Arrays.fill(row, -1);

// Converting
int[] arr = list.stream().mapToInt(Integer::intValue).toArray();
List<Integer> list = Arrays.stream(arr).boxed().collect(Collectors.toList());
```

### B3. Java Pitfalls That Cost People Interviews
1. **`Integer == Integer`** compares references. It works for −128..127 (cached) and silently fails above. Use `.equals()` or unbox: `map.get(a).intValue() == map.get(b).intValue()`.
2. **Comparator overflow:** `(a, b) -> a - b` breaks for large or negative values. Use `Integer.compare(a, b)`.
3. **`list.remove(i)` on `List<Integer>`:** `remove(int)` removes by **index**; `remove(Integer.valueOf(x))` removes by **value**.
4. **Integer overflow:** `int` max ≈ 2.1·10⁹. Use `long` for sums and products: `(long) a * b`. Midpoint: `lo + (hi - lo) / 2`.
5. **`Math.abs(Integer.MIN_VALUE)` is still negative.**
6. **String concatenation in loops** is O(n²). Use `StringBuilder`.
7. **Use `ArrayDeque`, not `Stack` or `LinkedList`** (Stack is legacy/synchronised; ArrayDeque is faster). ArrayDeque **cannot store `null`**.
8. **PriorityQueue iteration isn't sorted.** Only `poll()` gives order.
9. **Recursion depth:** Java's default stack handles roughly 10⁴ (sometimes less) deep frames. For a 10⁵-node linked list or degenerate tree, use iteration. (In CP, run your solution in a `Thread` with a big stack; see Part E.)
10. **`int[][]` copy:** `clone()` is shallow for 2D arrays.
11. **`char` math:** `c - 'a'` gives an int; `(char) ('a' + i)` gives a char.
12. **`HashMap` in a loop with `containsKey` + `get`** does two lookups. Prefer `getOrDefault` / `merge`.

---

## Phase 1 — Foundations (Week 1)

### Complexity & constraints
- Big-O, amortised analysis (why a monotonic stack is O(n) despite nested loops), recursion trees, harmonic sum (Σ n/i = O(n log n)).
- **Constraints → target complexity** (≈ 10⁸ simple ops/sec):

| n | Target | Typical technique |
|---|---|---|
| ≤ 12 | O(n!) | Permutations / backtracking |
| ≤ 20 | O(2ⁿ·n) | Subsets, bitmask DP |
| ≤ 500 | O(n³) | Floyd-Warshall, interval DP |
| ≤ 5,000 | O(n²) | 2D DP |
| ≤ 10⁵–10⁶ | O(n log n) / O(n) | Sorting, heap, binary search, two pointers, sliding window, segment tree |
| ≤ 10⁹+ | O(log n) / O(√n) | Binary search, math |

### Proof toolkit (used in every later phase)
- **Invariant:** something true before and after every step.
- **Induction:** why recursion and DP are correct.
- **Exchange argument:** why greedy is correct.
- **Monotonicity:** why binary search on answer works.
- **Contradiction:** "suppose a better answer existed…"

**Practice (Java warm-up):** 🟢 1929 Concatenation of Array, 1480 Running Sum of 1d Array, 1672 Richest Customer Wealth, 9 Palindrome Number, 13 Roman to Integer, 1295 Find Numbers with Even Number of Digits, 485 Max Consecutive Ones, 1351 Count Negative Numbers in a Sorted Matrix.

**Mastery check:** state the complexity of every loop you write before running it; know your Java collections' complexities without looking.

---

## Phase 2 — Core Linear Techniques (Weeks 2–7)

### 1. Arrays & Hashing
**Core idea:** Trade memory for time. Store what you've seen so "have I seen X / how many times?" is O(1).
**Recognise it:** "find pair/complement", "duplicates", "group by property", "count occurrences".
**Key trick:** design a **canonical key** (sorted string, count signature) so equivalent items collide in a map.

```java
// Two Sum: one pass. Store value → index; look up the complement.
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        Integer j = seen.get(target - nums[i]);
        if (j != null) return new int[]{j, i};
        seen.put(nums[i], i);
    }
    return new int[0];
}

// Grouping with a canonical key (Group Anagrams)
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    for (String s : strs) {
        int[] cnt = new int[26];
        for (char c : s.toCharArray()) cnt[c - 'a']++;
        String key = Arrays.toString(cnt);                   // O(26) signature instead of sorting
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(map.values());
}
```
- 🟢 1 Two Sum ⭐, 217 Contains Duplicate ⭐, 242 Valid Anagram ⭐, 169 Majority Element (learn Boyer–Moore voting), 448 Find All Numbers Disappeared in an Array, 1512 Number of Good Pairs
- 🟡 49 Group Anagrams ⭐, 347 Top K Frequent Elements ⭐ (bucket sort O(n)), 238 Product of Array Except Self ⭐, 128 Longest Consecutive Sequence ⭐, 36 Valid Sudoku, 380 Insert Delete GetRandom O(1) ⭐, 229 Majority Element II, 271 Encode and Decode Strings 🔒
- 🔴 41 First Missing Positive ⭐ (index as hash, O(1) space), 149 Max Points on a Line

**Mastery check:** Why is 128 O(n) even though there's a while loop inside a for loop? Why does 41 work in O(1) extra space?

---

### 2. Prefix Sum & Difference Array
**Core idea:** `P[i]` = sum of first i elements → any range sum in O(1): `sum(l..r) = P[r+1] - P[l]`.
**The big pattern:** *prefix sum + hash map*. "Subarray with sum k" ⇔ two prefix sums differ by k. Works with **negatives** (sliding window doesn't).
**Difference array:** O(1) range update `diff[l] += v; diff[r+1] -= v`, then prefix-sum once.

```java
// Build prefix sums (size n+1 avoids edge cases)
long[] P = new long[n + 1];
for (int i = 0; i < n; i++) P[i + 1] = P[i] + nums[i];
// sum of nums[l..r] inclusive = P[r + 1] - P[l]

// Count subarrays with sum == k (prefix sum + hashmap)
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    count.put(0, 1);                         // empty prefix
    int sum = 0, res = 0;
    for (int x : nums) {
        sum += x;
        res += count.getOrDefault(sum - k, 0);  // earlier prefixes that make a sum-k subarray ending here
        count.merge(sum, 1, Integer::sum);
    }
    return res;
}

// 2D prefix sum: P[i+1][j+1] = sum of rectangle (0,0)..(i,j)
P[i + 1][j + 1] = grid[i][j] + P[i][j + 1] + P[i + 1][j] - P[i][j];
// rect (r1,c1)..(r2,c2) = P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]

// Difference array: add v to [l..r] for many updates, then materialise
int[] diff = new int[n + 1];
diff[l] += v; diff[r + 1] -= v;
for (int i = 1; i < n; i++) diff[i] += diff[i - 1];   // diff[i] is now the final value at i
```
- 🟢 1480 Running Sum of 1d Array, 303 Range Sum Query - Immutable ⭐, 724 Find Pivot Index ⭐, 1732 Find the Highest Altitude
- 🟡 560 Subarray Sum Equals K ⭐, 523 Continuous Subarray Sum ⭐, 974 Subarray Sums Divisible by K ⭐, 525 Contiguous Array ⭐, 304 Range Sum Query 2D - Immutable ⭐, 1109 Corporate Flight Bookings (difference array), 1094 Car Pooling, 238 Product of Array Except Self (prefix *products*)
- 🔴 1074 Number of Submatrices That Sum to Target ⭐, 327 Count of Range Sum (revisit after Fenwick/merge sort)

**Mastery check:** Why does `count.put(0, 1)` exist? Why does 974 need `((sum % k) + k) % k` in Java?

---

### 3. Two Pointers
**Core idea:** With sorted or structured input, one comparison lets you **discard a whole group of candidates**.
**Invariant (sorted Two Sum):** if `a[l] + a[r] > target`, then `a[r]` can't pair with any index ≥ l, so `r--` safely discards all of them.
**Variants:** opposite ends (pair search), same direction (read/write pointer for in-place compaction), fast/slow (linked lists).

```java
// Opposite ends: pair with sum target in sorted array
int l = 0, r = a.length - 1;
while (l < r) {
    int s = a[l] + a[r];
    if (s == target) return new int[]{l, r};
    if (s < target) l++; else r--;
}

// Same direction: in-place compaction (remove duplicates from sorted array)
int write = 0;
for (int read = 0; read < a.length; read++)
    if (read == 0 || a[read] != a[read - 1]) a[write++] = a[read];
return write;

// 3Sum: fix i, two-pointer the rest, skip duplicates at every level
Arrays.sort(nums);
for (int i = 0; i < n - 2; i++) {
    if (i > 0 && nums[i] == nums[i - 1]) continue;
    int l = i + 1, r = n - 1;
    while (l < r) {
        int s = nums[i] + nums[l] + nums[r];
        if (s == 0) {
            res.add(Arrays.asList(nums[i], nums[l], nums[r]));
            while (l < r && nums[l] == nums[l + 1]) l++;
            while (l < r && nums[r] == nums[r - 1]) r--;
            l++; r--;
        } else if (s < 0) l++; else r--;
    }
}
```
- 🟢 125 Valid Palindrome ⭐, 344 Reverse String, 26 Remove Duplicates from Sorted Array ⭐, 283 Move Zeroes ⭐, 977 Squares of a Sorted Array ⭐, 88 Merge Sorted Array (fill from the back)
- 🟡 167 Two Sum II ⭐, 15 3Sum ⭐, 11 Container With Most Water ⭐, 75 Sort Colors ⭐ (Dutch flag: know each region's invariant), 16 3Sum Closest, 18 4Sum, 881 Boats to Save People, 80 Remove Duplicates from Sorted Array II
- 🔴 42 Trapping Rain Water ⭐ (solve 3 ways: prefix max arrays, two pointers, monotonic stack)

**Mastery check:** Prove that moving the shorter line in 11 never loses the optimum.

---

### 4. Sliding Window
**Core idea:** For **contiguous** subarrays/substrings where validity is **monotone** (if [l, r] is invalid, every larger window containing it is invalid too), each element enters and leaves the window once → O(n).
**Recognise it:** "longest/shortest/count subarray or substring such that…", positive numbers, character counts.
**Fails when:** negatives break monotonicity (e.g. "sum = k" with negatives → prefix sum + hashmap).

```java
// Variable window: LONGEST valid window
// (example: longest substring with at most k distinct characters)
int[] cnt = new int[128];
int l = 0, distinct = 0, best = 0;
for (int r = 0; r < s.length(); r++) {
    if (cnt[s.charAt(r)]++ == 0) distinct++;          // add right element
    while (distinct > k) {                            // shrink until valid again
        if (--cnt[s.charAt(l)] == 0) distinct--;
        l++;
    }
    best = Math.max(best, r - l + 1);                 // window [l..r] is valid here
}

// Variable window: SHORTEST valid window (shrink WHILE valid, record inside the loop)
// (example: min length subarray with sum >= target, all positive)
int l = 0, sum = 0, best = Integer.MAX_VALUE;
for (int r = 0; r < n; r++) {
    sum += a[r];
    while (sum >= target) {
        best = Math.min(best, r - l + 1);
        sum -= a[l++];
    }
}

// COUNT subarrays: every valid window ending at r contributes (r - l + 1)
// exactly(K) = atMost(K) - atMost(K - 1)
int atMost(int[] a, int k) {
    Map<Integer, Integer> cnt = new HashMap<>();
    int l = 0, res = 0;
    for (int r = 0; r < a.length; r++) {
        cnt.merge(a[r], 1, Integer::sum);
        while (cnt.size() > k) {
            if (cnt.merge(a[l], -1, Integer::sum) == 0) cnt.remove(a[l]);
            l++;
        }
        res += r - l + 1;
    }
    return res;
}

// Fixed window of size k
for (int r = 0; r < n; r++) {
    add(a[r]);
    if (r >= k) remove(a[r - k]);
    if (r >= k - 1) record();
}
```
- 🟢 121 Best Time to Buy and Sell Stock ⭐, 643 Maximum Average Subarray I, 219 Contains Duplicate II
- 🟡 3 Longest Substring Without Repeating Characters ⭐, 424 Longest Repeating Character Replacement ⭐, 567 Permutation in String ⭐, 438 Find All Anagrams in a String, 209 Minimum Size Subarray Sum ⭐, 904 Fruit Into Baskets, 1004 Max Consecutive Ones III ⭐, 1658 Minimum Operations to Reduce X to Zero (reframe as longest window)
- 🔴 76 Minimum Window Substring ⭐, 992 Subarrays with K Different Integers ⭐, 239 Sliding Window Maximum (see topic 8), 30 Substring with Concatenation of All Words

**Mastery check:** Why does 424 not need to *decrease* `maxFreq` when shrinking? Why does 209 fail with negative numbers?

---

### 5. Binary Search
**Core idea:** Works on **any monotonic predicate**, not just sorted arrays. Find where `P(x)` flips from false to true.
**Invariant (template below):** the answer is always inside `[lo, hi]`. Each step shrinks the range while keeping the answer inside. When `lo == hi`, that's the answer.
**Binary search on answer:** "minimum X such that feasible(X)" where feasible is monotone: if X works, X+1 works too.

```java
// lowerBound: first index i with a[i] >= target (returns n if none)
int lowerBound(int[] a, int target) {
    int lo = 0, hi = a.length;                 // answer in [0, n]
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] >= target) hi = mid;        // mid could be the answer, keep it
        else lo = mid + 1;                     // mid is too small, discard it
    }
    return lo;
}
// upperBound (first a[i] > target): change condition to a[mid] > target
// first/last position of target: lowerBound(target), lowerBound(target + 1) - 1

// Binary search on answer: MINIMUM x with feasible(x) == true
long lo = minPossible, hi = maxPossible;       // hi must be feasible
while (lo < hi) {
    long mid = lo + (hi - lo) / 2;
    if (feasible(mid)) hi = mid; else lo = mid + 1;
}
return lo;

// MAXIMUM x with feasible(x) == true (round mid UP or it loops forever)
while (lo < hi) {
    long mid = lo + (hi - lo + 1) / 2;
    if (feasible(mid)) lo = mid; else hi = mid - 1;
}
return lo;

// Example feasible() for 875 Koko: can she finish within h hours at speed k?
boolean feasible(int[] piles, int h, long k) {
    long hours = 0;
    for (int p : piles) hours += (p + k - 1) / k;   // ceil(p / k)
    return hours <= h;
}
```
**Rotated array insight:** at any mid, at least one half (`[lo..mid]` or `[mid..hi]`) is sorted. Check whether the target lies in the sorted half.

- 🟢 704 Binary Search ⭐, 35 Search Insert Position ⭐, 278 First Bad Version, 69 Sqrt(x) ⭐, 374 Guess Number Higher or Lower
- 🟡 34 Find First and Last Position ⭐, 74 Search a 2D Matrix ⭐, 875 Koko Eating Bananas ⭐, 1011 Capacity To Ship Packages Within D Days ⭐, 153 Find Minimum in Rotated Sorted Array ⭐, 33 Search in Rotated Sorted Array ⭐, 162 Find Peak Element ⭐, 540 Single Element in a Sorted Array, 981 Time Based Key-Value Store, 1482 Minimum Number of Days to Make m Bouquets, 2187 Minimum Time to Complete Trips
- 🔴 4 Median of Two Sorted Arrays ⭐, 410 Split Array Largest Sum ⭐, 719 Find K-th Smallest Pair Distance, 154 Find Minimum in Rotated Sorted Array II, 1095 Find in Mountain Array

**Mastery check:** For 410, state the predicate and prove it's monotone. Why does the "maximum" template need `+1` in mid?

---

### 6. Sorting, Custom Comparators & Quickselect
**Core idea:** Sorting creates structure that enables greedy, two pointers and binary search. Know merge sort (its merge step solves "count pairs i<j with a[i] > a[j]") and quickselect (k-th element in O(n) average).

```java
// Merge sort, which also counts inversions. Pattern for 315 / 493.
long mergeSort(int[] a, int[] tmp, int l, int r) {          // sorts a[l..r]
    if (l >= r) return 0;
    int m = (l + r) >>> 1;
    long inv = mergeSort(a, tmp, l, m) + mergeSort(a, tmp, m + 1, r);
    int i = l, j = m + 1, k = l;
    while (i <= m && j <= r) {
        if (a[i] <= a[j]) tmp[k++] = a[i++];
        else { inv += m - i + 1; tmp[k++] = a[j++]; }      // a[i..m] are all > a[j]
    }
    while (i <= m) tmp[k++] = a[i++];
    while (j <= r) tmp[k++] = a[j++];
    System.arraycopy(tmp, l, a, l, r - l + 1);
    return inv;
}

// Quickselect: k-th smallest (0-indexed), average O(n). Random pivot avoids worst case.
int quickselect(int[] a, int k) {
    Random rnd = new Random();
    int lo = 0, hi = a.length - 1;
    while (true) {
        int p = lo + rnd.nextInt(hi - lo + 1);
        swap(a, p, hi);
        int store = lo;                                     // Lomuto partition
        for (int i = lo; i < hi; i++) if (a[i] < a[hi]) swap(a, i, store++);
        swap(a, store, hi);
        if (store == k) return a[store];
        if (store < k) lo = store + 1; else hi = store - 1;
    }
}
void swap(int[] a, int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }
```
- 🟢 1365 How Many Numbers Are Smaller Than the Current Number, 1636 Sort Array by Increasing Frequency, 905 Sort Array By Parity
- 🟡 912 Sort an Array ⭐ (implement merge sort yourself), 215 Kth Largest Element in an Array ⭐ (heap **and** quickselect), 179 Largest Number ⭐ (prove the comparator), 973 K Closest Points to Origin, 451 Sort Characters By Frequency, 524 Longest Word in Dictionary through Deleting
- 🔴 315 Count of Smaller Numbers After Self ⭐, 493 Reverse Pairs ⭐

**Mastery check:** Why is quickselect O(n) on average but O(n²) worst case? What does the merge step "know" that lets it count inversions in bulk?

---

### 7. Stack & Monotonic Stack
**Core idea:** A stack holds **unresolved** items. A **monotonic stack** keeps only elements that could still be the answer for future elements; anything that can never be the answer gets popped.
**Invariant:** when `a[i]` pops `a[j]`, then `a[i]` **is** `a[j]`'s next greater element. Each index is pushed and popped once → O(n).
**Recognise it:** "next/previous greater/smaller", "span", "how far can this element extend as the min/max", histogram rectangles, "remove digits to make smallest".

```java
// Next greater element (index), -1 if none
int[] nextGreater(int[] a) {
    int n = a.length;
    int[] res = new int[n];
    Arrays.fill(res, -1);
    Deque<Integer> st = new ArrayDeque<>();            // holds indices; values decreasing
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && a[st.peek()] < a[i]) res[st.pop()] = i;
        st.push(i);
    }
    return res;
}
// Circular array: loop i from 0 to 2n-1, use a[i % n], push only when i < n

// Previous smaller & next smaller: the basis of "contribution" problems
// (Largest Rectangle, Sum of Subarray Minimums). Each bar extends from prevSmaller+1 to nextSmaller-1.
int[] left = new int[n], right = new int[n];
Deque<Integer> st = new ArrayDeque<>();
for (int i = 0; i < n; i++) {
    while (!st.isEmpty() && a[st.peek()] >= a[i]) st.pop();
    left[i] = st.isEmpty() ? -1 : st.peek();
    st.push(i);
}
st.clear();
for (int i = n - 1; i >= 0; i--) {
    while (!st.isEmpty() && a[st.peek()] > a[i]) st.pop();   // note: > vs >= handles duplicates
    right[i] = st.isEmpty() ? n : st.peek();
    st.push(i);
}
// a[i] is the minimum of (i - left[i]) * (right[i] - i) subarrays
```
- 🟢 20 Valid Parentheses ⭐, 232 Implement Queue using Stacks ⭐ (amortised O(1)), 496 Next Greater Element I ⭐, 1047 Remove All Adjacent Duplicates In String, 682 Baseball Game
- 🟡 155 Min Stack ⭐, 150 Evaluate Reverse Polish Notation ⭐, 739 Daily Temperatures ⭐, 503 Next Greater Element II ⭐, 901 Online Stock Span, 853 Car Fleet ⭐, 735 Asteroid Collision, 394 Decode String ⭐, 402 Remove K Digits ⭐, 907 Sum of Subarray Minimums ⭐, 316 Remove Duplicate Letters
- 🔴 84 Largest Rectangle in Histogram ⭐, 85 Maximal Rectangle ⭐, 42 Trapping Rain Water (stack approach), 224 Basic Calculator ⭐, 32 Longest Valid Parentheses

**Mastery check:** In 907, why is one side `>=` and the other `>`? (Hint: each subarray's minimum must be counted exactly once.)

---

### 8. Queue, Deque & Monotonic Deque
**Core idea:** A monotonic deque is a monotonic stack that also **expires** elements from the front when they leave the window → sliding-window max/min in O(n).

```java
// Sliding window maximum
int[] maxSlidingWindow(int[] a, int k) {
    int n = a.length;
    int[] res = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();            // indices, values decreasing front → back
    for (int i = 0; i < n; i++) {
        if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();              // expired
        while (!dq.isEmpty() && a[dq.peekLast()] <= a[i]) dq.pollLast();           // can never be max again
        dq.offerLast(i);
        if (i >= k - 1) res[i - k + 1] = a[dq.peekFirst()];
    }
    return res;
}
```
- 🟢 933 Number of Recent Calls, 225 Implement Stack using Queues
- 🟡 622 Design Circular Queue, 641 Design Circular Deque, 1696 Jump Game VI ⭐ (DP + deque), 1438 Longest Continuous Subarray With Absolute Diff ≤ Limit ⭐ (two deques)
- 🔴 239 Sliding Window Maximum ⭐, 862 Shortest Subarray with Sum at Least K ⭐ (prefix sums + deque; works with negatives), 1425 Constrained Subsequence Sum

**Mastery check:** Why does 862 need a deque while 209 only needs a window?

---

### 9. Linked List
**Core idea:** Pointer discipline. Draw boxes and arrows **every time**. Use a **dummy head** whenever the head might change.
**Fast/slow pointers:** middle of list; cycle detection (Floyd). Know the proof of why resetting one pointer to head finds the cycle start: if the meeting point is k steps into the cycle, then head→start distance ≡ meeting→start distance (mod cycle length).

```java
// Reverse (iterative); memorise the 4-line dance by understanding it
ListNode reverse(ListNode head) {
    ListNode prev = null, cur = head;
    while (cur != null) {
        ListNode next = cur.next;
        cur.next = prev;
        prev = cur;
        cur = next;
    }
    return prev;
}

// Middle (second middle for even length)
ListNode slow = head, fast = head;
while (fast != null && fast.next != null) { slow = slow.next; fast = fast.next.next; }

// Cycle start (Floyd)
ListNode detectCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next; fast = fast.next.next;
        if (slow == fast) {
            ListNode p = head;
            while (p != slow) { p = p.next; slow = slow.next; }
            return p;
        }
    }
    return null;
}

// Dummy node pattern (merge two sorted lists)
ListNode dummy = new ListNode(0), tail = dummy;
while (l1 != null && l2 != null) {
    if (l1.val <= l2.val) { tail.next = l1; l1 = l1.next; }
    else { tail.next = l2; l2 = l2.next; }
    tail = tail.next;
}
tail.next = (l1 != null) ? l1 : l2;
return dummy.next;
```
- 🟢 206 Reverse Linked List ⭐ (iterative **and** recursive), 21 Merge Two Sorted Lists ⭐, 141 Linked List Cycle ⭐, 876 Middle of the Linked List ⭐, 234 Palindrome Linked List ⭐, 160 Intersection of Two Linked Lists, 83 Remove Duplicates from Sorted List
- 🟡 19 Remove Nth Node From End ⭐, 143 Reorder List ⭐ (middle + reverse + merge), 142 Linked List Cycle II ⭐, 2 Add Two Numbers ⭐, 138 Copy List with Random Pointer ⭐, 92 Reverse Linked List II ⭐, 148 Sort List (merge sort), 328 Odd Even Linked List, 287 Find the Duplicate Number ⭐ (Floyd on an array!), 146 LRU Cache ⭐ (see topic 39)
- 🔴 23 Merge k Sorted Lists ⭐ (heap or divide & conquer), 25 Reverse Nodes in k-Group ⭐, 460 LFU Cache

**Mastery check:** Do 25 on paper first. Explain why 287 is a cycle-detection problem.

---

### 10. Matrix & Simulation
**Core idea:** Careful index management. Use boundary variables (`top, bottom, left, right`) and direction arrays.

```java
int[][] DIRS = {{0, 1}, {1, 0}, {0, -1}, {-1, 0}};   // right, down, left, up
boolean inBounds(int r, int c, int R, int C) { return r >= 0 && r < R && c >= 0 && c < C; }
// Rotate 90° clockwise in place = transpose + reverse each row
```
- 🟢 867 Transpose Matrix, 1572 Matrix Diagonal Sum, 566 Reshape the Matrix
- 🟡 54 Spiral Matrix ⭐, 48 Rotate Image ⭐, 73 Set Matrix Zeroes ⭐ (O(1) space), 289 Game of Life ⭐ (in-place with state encoding), 59 Spiral Matrix II, 240 Search a 2D Matrix II ⭐ (staircase from top-right)
- 🔴 296 Best Meeting Point 🔒, 37 Sudoku Solver (in topic 11)

### ✅ Phase 2 Exit Test
Pick **6 unseen Mediums** from topics 1–10 (use LeetCode's random-problem button with tag filters). Solve **≥ 5** in **≤ 30 min each**, explaining your approach out loud before coding.

---

## Phase 3 — Recursion, Trees, Heaps, Tries (Weeks 8–12)

### 11. Recursion & Backtracking
**Core idea (recursion):** Define exactly what `f(args)` returns, handle the base case, and **trust** that `f(smaller)` is correct. That's induction.
**Core idea (backtracking):** DFS over a decision tree: **choose → explore → un-choose**. Prune branches that can't succeed.
**Two shapes to know:**
- *Pick-from-index* (`for i in start..n`): subsets, combinations. Order doesn't matter.
- *Used-array* (`for i in 0..n if !used[i]`): permutations. Order matters.
**Duplicates:** sort first, then `if (i > start && a[i] == a[i-1]) continue;`. This skips the same value **at the same depth** only.

```java
// SUBSETS / COMBINATIONS (pick-from-index); handles duplicates if nums is sorted
void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> res) {
    res.add(new ArrayList<>(path));                          // copy! path keeps changing
    for (int i = start; i < nums.length; i++) {
        if (i > start && nums[i] == nums[i - 1]) continue;   // skip duplicate at same depth
        path.add(nums[i]);                                   // choose
        backtrack(nums, i + 1, path, res);                   // explore (i, not i+1, if reuse allowed)
        path.remove(path.size() - 1);                        // un-choose (remove by INDEX)
    }
}

// PERMUTATIONS (used-array); handles duplicates if nums is sorted
void permute(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> res) {
    if (path.size() == nums.length) { res.add(new ArrayList<>(path)); return; }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;   // dedupe
        used[i] = true; path.add(nums[i]);
        permute(nums, used, path, res);
        used[i] = false; path.remove(path.size() - 1);
    }
}

// GRID backtracking (Word Search): mark visited in-place, restore after
boolean dfs(char[][] b, String w, int r, int c, int k) {
    if (k == w.length()) return true;
    if (r < 0 || c < 0 || r >= b.length || c >= b[0].length || b[r][c] != w.charAt(k)) return false;
    char saved = b[r][c];
    b[r][c] = '#';
    boolean found = dfs(b, w, r + 1, c, k + 1) || dfs(b, w, r - 1, c, k + 1)
                 || dfs(b, w, r, c + 1, k + 1) || dfs(b, w, r, c - 1, k + 1);
    b[r][c] = saved;
    return found;
}
```
- 🟢 509 Fibonacci Number, 1863 Sum of All Subset XOR Totals, 257 Binary Tree Paths, 401 Binary Watch
- 🟡 78 Subsets ⭐, 90 Subsets II ⭐, 46 Permutations ⭐, 47 Permutations II ⭐, 77 Combinations, 39 Combination Sum ⭐, 40 Combination Sum II ⭐, 216 Combination Sum III, 17 Letter Combinations of a Phone Number ⭐, 22 Generate Parentheses ⭐, 79 Word Search ⭐, 131 Palindrome Partitioning ⭐, 93 Restore IP Addresses, 50 Pow(x, n) ⭐ (fast exponentiation), 698 Partition to K Equal Sum Subsets
- 🔴 51 N-Queens ⭐, 52 N-Queens II, 37 Sudoku Solver ⭐, 212 Word Search II ⭐ (after Trie), 282 Expression Add Operators, 301 Remove Invalid Parentheses

**Mastery check:** Draw the recursion tree of Subsets for [1,2,2]. Show exactly which branch the duplicate check cuts and why it doesn't lose answers.

---

### 12. Binary Trees
**Core idea:** Almost every tree problem is answered by one question: ***"What does each subtree need to return to its parent?"***
- **Bottom-up (postorder):** children return info, parent combines (height, balanced, max path).
- **Top-down (preorder):** pass state downward (path sum so far, min/max bounds, depth).
- **"Through the node" pattern:** compute the best answer *through* the current node (update a global), but **return** only the best single branch to the parent (diameter, max path sum).

```java
// Bottom-up with global answer: Diameter / Max Path Sum pattern
int best = 0;
int height(TreeNode node) {                    // returns height; updates best diameter
    if (node == null) return 0;
    int L = height(node.left), R = height(node.right);
    best = Math.max(best, L + R);              // path THROUGH node
    return 1 + Math.max(L, R);                 // only ONE branch goes up to the parent
}

// Level order BFS (process level by level using the queue size)
List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Deque<TreeNode> q = new ArrayDeque<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int size = q.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = q.poll();
            level.add(node.val);
            if (node.left != null) q.offer(node.left);
            if (node.right != null) q.offer(node.right);
        }
        res.add(level);
    }
    return res;
}

// Iterative inorder (interviewers love asking this)
List<Integer> inorder(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Deque<TreeNode> st = new ArrayDeque<>();
    TreeNode cur = root;
    while (cur != null || !st.isEmpty()) {
        while (cur != null) { st.push(cur); cur = cur.left; }   // go left as far as possible
        cur = st.pop();
        res.add(cur.val);
        cur = cur.right;
    }
    return res;
}

// LCA of a binary tree
TreeNode lca(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode L = lca(root.left, p, q), R = lca(root.right, p, q);
    if (L != null && R != null) return root;      // p and q split here
    return L != null ? L : R;
}

// Build from preorder + inorder (index map makes it O(n))
int preIdx = 0; Map<Integer, Integer> inPos = new HashMap<>();
TreeNode build(int[] pre, int lo, int hi) {       // build subtree from inorder[lo..hi]
    if (lo > hi) return null;
    TreeNode root = new TreeNode(pre[preIdx++]);
    int mid = inPos.get(root.val);
    root.left = build(pre, lo, mid - 1);
    root.right = build(pre, mid + 1, hi);
    return root;
}
```
- 🟢 104 Maximum Depth ⭐, 226 Invert Binary Tree ⭐, 100 Same Tree ⭐, 101 Symmetric Tree ⭐, 543 Diameter of Binary Tree ⭐, 110 Balanced Binary Tree ⭐, 572 Subtree of Another Tree ⭐, 112 Path Sum, 94/144/145 Inorder/Preorder/Postorder (recursive + iterative)
- 🟡 102 Level Order Traversal ⭐, 199 Right Side View ⭐, 103 Zigzag Level Order, 1448 Count Good Nodes ⭐, 236 Lowest Common Ancestor ⭐, 105 Construct from Preorder and Inorder ⭐, 113 Path Sum II, 437 Path Sum III ⭐ (prefix sum on a tree!), 114 Flatten Binary Tree to Linked List, 662 Maximum Width of Binary Tree, 863 All Nodes Distance K ⭐ (tree → graph), 116 Populating Next Right Pointers, 1110 Delete Nodes And Return Forest
- 🔴 124 Binary Tree Maximum Path Sum ⭐, 297 Serialize and Deserialize Binary Tree ⭐, 987 Vertical Order Traversal ⭐, 968 Binary Tree Cameras ⭐ (greedy/tree DP), 2096 Step-By-Step Directions From a Binary Tree Node to Another (Medium, LCA practice)

**Mastery check:** In 124, why do you clamp negative branches to 0, and why is the returned value different from the value you update the answer with?

---

### 13. Binary Search Tree
**Core idea:** Inorder of a BST is **sorted**. Every BST operation follows from the invariant `left subtree < node < right subtree`, which applies to **whole subtrees**, not just children.

```java
// Validate BST with bounds (long avoids Integer.MIN/MAX edge cases)
boolean valid(TreeNode node, long lo, long hi) {
    if (node == null) return true;
    if (node.val <= lo || node.val >= hi) return false;
    return valid(node.left, lo, node.val) && valid(node.right, node.val, hi);
}
// call: valid(root, Long.MIN_VALUE, Long.MAX_VALUE)

// Delete node: replace with inorder successor when it has two children
TreeNode delete(TreeNode root, int key) {
    if (root == null) return null;
    if (key < root.val) root.left = delete(root.left, key);
    else if (key > root.val) root.right = delete(root.right, key);
    else {
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;
        TreeNode succ = root.right;
        while (succ.left != null) succ = succ.left;
        root.val = succ.val;
        root.right = delete(root.right, succ.val);
    }
    return root;
}
```
- 🟢 700 Search in a BST ⭐, 108 Convert Sorted Array to BST ⭐, 530 Minimum Absolute Difference in BST, 653 Two Sum IV - Input is a BST
- 🟡 98 Validate BST ⭐, 230 Kth Smallest Element in a BST ⭐, 235 LCA of a BST ⭐, 701 Insert into a BST, 450 Delete Node in a BST ⭐, 173 BST Iterator ⭐ (controlled iterative inorder), 538 Convert BST to Greater Tree, 99 Recover Binary Search Tree
- 🔴 1373 Maximum Sum BST in Binary Tree ⭐ (bottom-up returning a tuple)

**Also know:** Java's `TreeMap`/`TreeSet` are red-black trees (balanced BSTs). Use them whenever you need "closest value ≤ x" in O(log n).

---

### 14. Heaps / Priority Queue
**Core idea:** Repeatedly get the current min/max in O(log n). Use when you only care about the **current best** among changing candidates.
**Patterns:**
- **Top-K:** keep a heap of size K (min-heap for K largest). O(n log k).
- **K-way merge:** heap holds one "frontier" element from each list.
- **Two heaps:** max-heap (lower half) + min-heap (upper half) → running median.
- **Greedy with regret:** take greedily, use the heap to undo the worst past choice when needed (871, 630, 1642).

```java
// Top K largest: min-heap of size k (the root is the k-th largest)
PriorityQueue<Integer> pq = new PriorityQueue<>();
for (int x : nums) {
    pq.offer(x);
    if (pq.size() > k) pq.poll();
}
// pq.peek() = k-th largest

// K-way merge (Merge k sorted lists)
PriorityQueue<ListNode> heap = new PriorityQueue<>((a, b) -> Integer.compare(a.val, b.val));
for (ListNode l : lists) if (l != null) heap.offer(l);
ListNode dummy = new ListNode(0), tail = dummy;
while (!heap.isEmpty()) {
    ListNode node = heap.poll();
    tail.next = node; tail = node;
    if (node.next != null) heap.offer(node.next);
}

// Two heaps: running median
class MedianFinder {
    PriorityQueue<Integer> low = new PriorityQueue<>(Collections.reverseOrder()); // max-heap
    PriorityQueue<Integer> high = new PriorityQueue<>();                          // min-heap
    public void addNum(int num) {
        low.offer(num);
        high.offer(low.poll());                    // keep every low ≤ every high
        if (high.size() > low.size()) low.offer(high.poll());   // low has equal or one more
    }
    public double findMedian() {
        return low.size() > high.size() ? low.peek() : (low.peek() + (double) high.peek()) / 2;
    }
}
```
- 🟢 703 Kth Largest Element in a Stream ⭐, 1046 Last Stone Weight ⭐, 506 Relative Ranks
- 🟡 215 Kth Largest Element in an Array ⭐, 347 Top K Frequent Elements, 973 K Closest Points to Origin ⭐, 621 Task Scheduler ⭐, 767 Reorganize String ⭐, 355 Design Twitter ⭐, 378 Kth Smallest Element in a Sorted Matrix, 1642 Furthest Building You Can Reach ⭐ (regret), 2462 Total Cost to Hire K Workers
- 🔴 295 Find Median from Data Stream ⭐, 23 Merge k Sorted Lists ⭐, 502 IPO ⭐, 632 Smallest Range Covering Elements from K Lists, 480 Sliding Window Median, 871 Minimum Number of Refueling Stops ⭐, 857 Minimum Cost to Hire K Workers

**Mastery check:** Why is heapify O(n) but n inserts O(n log n)? For 1642, explain the "regret" idea in one sentence.

---

### 15. Trie
**Core idea:** A tree keyed by characters. Shared prefixes are stored once → prefix queries in O(length of word). **Binary trie** (bits from high to low) answers "maximum XOR with x" greedily.

```java
class Trie {
    private static class Node {
        Node[] next = new Node[26];
        boolean end;
    }
    private final Node root = new Node();

    public void insert(String w) {
        Node cur = root;
        for (char c : w.toCharArray()) {
            int i = c - 'a';
            if (cur.next[i] == null) cur.next[i] = new Node();
            cur = cur.next[i];
        }
        cur.end = true;
    }
    private Node walk(String s) {
        Node cur = root;
        for (char c : s.toCharArray()) {
            cur = cur.next[c - 'a'];
            if (cur == null) return null;
        }
        return cur;
    }
    public boolean search(String w)       { Node n = walk(w); return n != null && n.end; }
    public boolean startsWith(String p)   { return walk(p) != null; }
}

// Binary trie: max XOR of x with any inserted number (31 bits for non-negative ints)
class XorTrie {
    int[][] ch = new int[32 * 100_001][2];   // size = bits * maxInserts + 1
    int cnt = 1;                             // node 0 = root
    void insert(int x) {
        int cur = 0;
        for (int b = 30; b >= 0; b--) {
            int bit = (x >> b) & 1;
            if (ch[cur][bit] == 0) ch[cur][bit] = cnt++;
            cur = ch[cur][bit];
        }
    }
    int maxXor(int x) {                      // call after at least one insert
        int cur = 0, res = 0;
        for (int b = 30; b >= 0; b--) {
            int want = ((x >> b) & 1) ^ 1;   // greedily prefer the opposite bit
            if (ch[cur][want] != 0) { res |= 1 << b; cur = ch[cur][want]; }
            else cur = ch[cur][want ^ 1];
        }
        return res;
    }
}
```
- 🟢 14 Longest Common Prefix ⭐ (solve with a trie too)
- 🟡 208 Implement Trie ⭐, 211 Design Add and Search Words Data Structure ⭐, 648 Replace Words, 1268 Search Suggestions System ⭐, 421 Maximum XOR of Two Numbers in an Array ⭐, 677 Map Sum Pairs
- 🔴 212 Word Search II ⭐ (trie + backtracking; prune found words), 336 Palindrome Pairs, 1707 Maximum XOR With an Element From Array (offline sort + binary trie), 745 Prefix and Suffix Search

### ✅ Phase 3 Exit Test
6 unseen Mediums (trees, backtracking, heaps): **≥ 5 in ≤ 30 min each.** Plus: write iterative inorder, a Trie, and MedianFinder from scratch in under 10 minutes total.

---

## Phase 4 — Graphs (Weeks 13–17)

> **The real skill is modelling:** before picking an algorithm, say out loud *"nodes are ___, edges are ___, weights are ___"*. Grids, word transformations, lock combinations and game states are all graphs.

### 16. Graph Traversal: BFS & DFS
**BFS:** shortest path in **unweighted** graphs. Why it works: nodes leave the queue in nondecreasing distance order.
**DFS:** connectivity, components, flood fill, path existence, cycle detection.
**Multi-source BFS:** push all sources at distance 0 (rotting oranges, distance to nearest 0).
**State BFS:** node = (position, extra state), e.g. `(r, c, keysMask)` or `(r, c, obstaclesLeft)`.

```java
// Build adjacency list from an edge list
List<List<Integer>> g = new ArrayList<>();
for (int i = 0; i < n; i++) g.add(new ArrayList<>());
for (int[] e : edges) { g.get(e[0]).add(e[1]); g.get(e[1]).add(e[0]); }   // undirected

// BFS shortest distances from src (unweighted)
int[] bfs(List<List<Integer>> g, int src) {
    int[] dist = new int[g.size()];
    Arrays.fill(dist, -1);
    dist[src] = 0;
    Deque<Integer> q = new ArrayDeque<>();
    q.offer(src);
    while (!q.isEmpty()) {
        int u = q.poll();
        for (int v : g.get(u)) if (dist[v] == -1) {     // mark when ENQUEUED, not when polled
            dist[v] = dist[u] + 1;
            q.offer(v);
        }
    }
    return dist;
}

// Grid BFS (multi-source: enqueue all starting cells first)
int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
Deque<int[]> q = new ArrayDeque<>();
int[][] dist = new int[R][C];
for (int[] row : dist) Arrays.fill(row, -1);
for (int r = 0; r < R; r++) for (int c = 0; c < C; c++)
    if (isSource(r, c)) { dist[r][c] = 0; q.offer(new int[]{r, c}); }
while (!q.isEmpty()) {
    int[] cur = q.poll();
    for (int[] d : DIRS) {
        int nr = cur[0] + d[0], nc = cur[1] + d[1];
        if (nr < 0 || nc < 0 || nr >= R || nc >= C || dist[nr][nc] != -1 || blocked(nr, nc)) continue;
        dist[nr][nc] = dist[cur[0]][cur[1]] + 1;
        q.offer(new int[]{nr, nc});
    }
}

// DFS: count connected components (iterative avoids stack overflow)
int components(List<List<Integer>> g) {
    int n = g.size(), count = 0;
    boolean[] seen = new boolean[n];
    Deque<Integer> st = new ArrayDeque<>();
    for (int s = 0; s < n; s++) {
        if (seen[s]) continue;
        count++;
        seen[s] = true; st.push(s);
        while (!st.isEmpty()) {
            int u = st.pop();
            for (int v : g.get(u)) if (!seen[v]) { seen[v] = true; st.push(v); }
        }
    }
    return count;
}
```
- 🟢 733 Flood Fill ⭐, 1971 Find if Path Exists in Graph ⭐, 463 Island Perimeter, 997 Find the Town Judge, 1791 Find Center of Star Graph
- 🟡 200 Number of Islands ⭐, 695 Max Area of Island ⭐, 133 Clone Graph ⭐, 994 Rotting Oranges ⭐, 542 01 Matrix ⭐, 417 Pacific Atlantic Water Flow ⭐ (reverse thinking: flow from the ocean), 130 Surrounded Regions ⭐, 547 Number of Provinces, 1091 Shortest Path in Binary Matrix ⭐, 841 Keys and Rooms, 752 Open the Lock ⭐ (state graph), 1020 Number of Enclaves, 286 Walls and Gates 🔒
- 🔴 127 Word Ladder ⭐, 1293 Shortest Path in a Grid with Obstacles Elimination ⭐, 864 Shortest Path to Get All Keys ⭐ (BFS over (cell, mask)), 815 Bus Routes ⭐ (BFS over routes, not stops)

---

### 17. Topological Sort, Cycle Detection, Bipartite
- **Directed cycle:** DFS with 3 colours: 0 = unvisited, 1 = on the current path, 2 = done. Reaching a colour-1 node means a cycle.
- **Undirected cycle:** visited + parent check, or DSU.
- **Topological order exists ⇔ graph is a DAG.** Kahn's algorithm (BFS on in-degree 0) gives the order *and* detects cycles (if fewer than n nodes are output).
- **DAG ⇒ DP is possible** (process in topo order). This is the bridge between graphs and DP.
- **Bipartite ⇔ 2-colourable ⇔ no odd cycle.**

```java
// Kahn's topological sort; returns empty array if there's a cycle
int[] topoSort(int n, int[][] edges) {               // edge u -> v
    List<List<Integer>> g = new ArrayList<>();
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    int[] indeg = new int[n];
    for (int[] e : edges) { g.get(e[0]).add(e[1]); indeg[e[1]]++; }
    Deque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);
    int[] order = new int[n];
    int idx = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        order[idx++] = u;
        for (int v : g.get(u)) if (--indeg[v] == 0) q.offer(v);
    }
    return idx == n ? order : new int[0];
}

// Directed cycle detection with colours
boolean hasCycle(int u, List<List<Integer>> g, int[] color) {
    color[u] = 1;                                      // on current DFS path
    for (int v : g.get(u)) {
        if (color[v] == 1) return true;                // back edge → cycle
        if (color[v] == 0 && hasCycle(v, g, color)) return true;
    }
    color[u] = 2;                                      // fully explored
    return false;
}

// Bipartite check (BFS colouring, handles disconnected graphs)
boolean isBipartite(int[][] graph) {
    int n = graph.length;
    int[] color = new int[n];                          // 0 = uncoloured, 1 / -1 = sides
    for (int s = 0; s < n; s++) {
        if (color[s] != 0) continue;
        color[s] = 1;
        Deque<Integer> q = new ArrayDeque<>();
        q.offer(s);
        while (!q.isEmpty()) {
            int u = q.poll();
            for (int v : graph[u]) {
                if (color[v] == color[u]) return false;
                if (color[v] == 0) { color[v] = -color[u]; q.offer(v); }
            }
        }
    }
    return true;
}
```
- 🟡 207 Course Schedule ⭐, 210 Course Schedule II ⭐, 785 Is Graph Bipartite? ⭐, 886 Possible Bipartition, 802 Find Eventual Safe States ⭐, 1462 Course Schedule IV, 310 Minimum Height Trees ⭐ (peel leaves layer by layer), 261 Graph Valid Tree 🔒
- 🔴 269 Alien Dictionary 🔒⭐, 329 Longest Increasing Path in a Matrix ⭐ (DAG + memo), 2050 Parallel Courses III ⭐ (longest path in DAG), 1203 Sort Items by Groups Respecting Dependencies, 2392 Build a Matrix With Conditions

---

### 18. Shortest Paths

| Algorithm | Use when | Complexity |
|---|---|---|
| BFS | Unweighted | O(V + E) |
| 0-1 BFS | Edge weights are 0 or 1 | O(V + E) |
| Dijkstra | Non-negative weights | O((V + E) log V) |
| Bellman-Ford | Negative weights / "at most K edges" | O(V·E) |
| Floyd-Warshall | All pairs, V ≤ ~400 | O(V³) |

**Dijkstra's invariant:** the first time a node is polled, its distance is final. That's true only because weights are non-negative: any other path to it goes through a node with distance ≥ the current one.
**Stale entries:** Java's PriorityQueue has no decrease-key, so push duplicates and skip outdated ones with `if (d > dist[u]) continue;`.

```java
// Dijkstra (adjacency list of {to, weight})
long[] dijkstra(List<List<int[]>> g, int src) {
    int n = g.size();
    long[] dist = new long[n];
    Arrays.fill(dist, Long.MAX_VALUE);
    dist[src] = 0;
    PriorityQueue<long[]> pq = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));
    pq.offer(new long[]{0, src});
    while (!pq.isEmpty()) {
        long[] top = pq.poll();
        long d = top[0];
        int u = (int) top[1];
        if (d > dist[u]) continue;                          // stale entry
        for (int[] e : g.get(u)) {
            int v = e[0], w = e[1];
            if (d + w < dist[v]) {
                dist[v] = d + w;
                pq.offer(new long[]{dist[v], v});
            }
        }
    }
    return dist;
}

// 0-1 BFS: weight-0 edges go to the FRONT, weight-1 edges to the BACK
Deque<Integer> dq = new ArrayDeque<>();
dist[src] = 0; dq.offerFirst(src);
while (!dq.isEmpty()) {
    int u = dq.pollFirst();
    for (int[] e : g.get(u)) {
        int v = e[0], w = e[1];
        if (dist[u] + w < dist[v]) {
            dist[v] = dist[u] + w;
            if (w == 0) dq.offerFirst(v); else dq.offerLast(v);
        }
    }
}

// Bellman-Ford limited to K+1 edges (787 Cheapest Flights Within K Stops)
int cheapest(int n, int[][] flights, int src, int dst, int k) {
    final int INF = Integer.MAX_VALUE;
    int[] dist = new int[n];
    Arrays.fill(dist, INF);
    dist[src] = 0;
    for (int i = 0; i <= k; i++) {                       // k stops = k+1 edges
        int[] next = dist.clone();                       // use ONLY last round's values
        for (int[] f : flights) {
            int u = f[0], v = f[1], w = f[2];
            if (dist[u] != INF && dist[u] + w < next[v]) next[v] = dist[u] + w;
        }
        dist = next;
    }
    return dist[dst] == INF ? -1 : dist[dst];
}

// Floyd-Warshall: d[i][j] = shortest path using intermediates from {0..k}
for (int k = 0; k < n; k++)
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (d[i][k] != INF && d[k][j] != INF && d[i][k] + d[k][j] < d[i][j])
                d[i][j] = d[i][k] + d[k][j];
```
- 🟡 743 Network Delay Time ⭐, 1631 Path With Minimum Effort ⭐ (Dijkstra on max-edge cost), 787 Cheapest Flights Within K Stops ⭐, 1514 Path with Maximum Probability, 1334 Find the City With the Smallest Number of Neighbors ⭐ (Floyd), 1976 Number of Ways to Arrive at Destination ⭐ (Dijkstra + counting), 1129 Shortest Path with Alternating Colors
- 🔴 778 Swim in Rising Water ⭐, 1368 Minimum Cost to Make at Least One Valid Path in a Grid ⭐ (0-1 BFS), 2290 Minimum Obstacle Removal to Reach Corner (0-1 BFS), 882 Reachable Nodes In Subdivided Graph, 1928 Minimum Cost to Reach Destination in Time (Dijkstra over (node, time))

**Mastery check:** Build a 3-node graph with a negative edge where Dijkstra gives the wrong answer. Why does 787 need `dist.clone()`?

---

### 19. Disjoint Set Union (Union-Find) & MST
**Core idea:** Maintain connected components under **merges** in near-O(1) per operation (path compression + union by size).
**Limits:** DSU can't split components. Trick: process deletions **offline in reverse** as additions.
**MST cut property:** the lightest edge crossing any cut belongs to some MST → **Kruskal** = sort edges + DSU.

```java
class DSU {
    int[] parent, size;
    int components;
    DSU(int n) {
        parent = new int[n]; size = new int[n]; components = n;
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }
    }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];          // path halving (iterative, no stack overflow)
            x = parent[x];
        }
        return x;
    }
    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;                  // already connected → this edge closes a cycle
        if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        size[ra] += size[rb];
        components--;
        return true;
    }
}

// Kruskal's MST, edges = {u, v, w}
long kruskal(int n, int[][] edges) {
    Arrays.sort(edges, (a, b) -> Integer.compare(a[2], b[2]));
    DSU dsu = new DSU(n);
    long total = 0;
    int used = 0;
    for (int[] e : edges) {
        if (dsu.union(e[0], e[1])) { total += e[2]; if (++used == n - 1) break; }
    }
    return used == n - 1 ? total : -1;               // -1 if graph is disconnected
}
```
- 🟢 1971 Find if Path Exists (redo with DSU)
- 🟡 547 Number of Provinces ⭐ (redo with DSU), 684 Redundant Connection ⭐, 721 Accounts Merge ⭐, 990 Satisfiability of Equality Equations ⭐, 1319 Number of Operations to Make Network Connected, 947 Most Stones Removed with Same Row or Column ⭐, 1584 Min Cost to Connect All Points ⭐ (Kruskal & Prim), 323 Number of Connected Components 🔒, 1202 Smallest String With Swaps
- 🔴 685 Redundant Connection II, 1697 Checking Existence of Edge Length Limited Paths ⭐ (offline: sort queries & edges), 952 Largest Component Size by Common Factor, 803 Bricks Falling When Hit (reverse time), 1489 Find Critical and Pseudo-Critical Edges in MST, 778 Swim in Rising Water (redo with DSU)

---

### 20. Advanced Graphs: Bridges, Articulation Points, Euler Path
- **Bridges (Tarjan low-link):** `low[v]` = earliest discovery time reachable from v's subtree using one back edge. Edge (u, v) is a bridge iff `low[v] > tin[u]`.
- **Eulerian path (Hierholzer):** use every edge exactly once. Post-order DFS, then reverse.

```java
// Bridges (assumes no parallel edges, as in LC 1192)
int timer = 0;
int[] tin, low;
List<List<Integer>> bridges = new ArrayList<>();
void dfs(int u, int parent, List<List<Integer>> g) {
    tin[u] = low[u] = ++timer;
    for (int v : g.get(u)) {
        if (v == parent) continue;
        if (tin[v] != 0) low[u] = Math.min(low[u], tin[v]);        // back edge
        else {
            dfs(v, u, g);
            low[u] = Math.min(low[u], low[v]);
            if (low[v] > tin[u]) bridges.add(Arrays.asList(u, v));  // v's subtree can't reach above u
        }
    }
}
```
- 🔴 1192 Critical Connections in a Network ⭐, 332 Reconstruct Itinerary ⭐ (Hierholzer), 2097 Valid Arrangement of Pairs, 1568 Minimum Number of Days to Disconnect Island

### ✅ Phase 4 Exit Test
- Write BFS, DFS, Kahn, Dijkstra and DSU from scratch in **≤ 5 min each**.
- 6 unseen graph Mediums, **≥ 5 in ≤ 30 min**, each time stating "nodes / edges / weights" before coding.

---

## Phase 5 — Greedy & Intervals (Weeks 18–19)

### 21. Greedy
**Core idea:** Make the locally best choice, but **only if you can prove** it never hurts the global optimum.
**Proof tools:**
- **Exchange argument:** take any optimal solution that differs from greedy at the first step; swap its choice for greedy's choice and show it doesn't get worse.
- **Stays ahead:** after every step, greedy is at least as good as any other solution.
**Golden rule:** before trusting a greedy, try to **break it** with small examples. If you can't prove it and find a counterexample, it's usually **DP**.

```java
// Jump Game II: BFS by layers in O(n). Each "layer" = indices reachable with j jumps.
int jump(int[] nums) {
    int jumps = 0, curEnd = 0, farthest = 0;
    for (int i = 0; i < nums.length - 1; i++) {
        farthest = Math.max(farthest, i + nums[i]);
        if (i == curEnd) { jumps++; curEnd = farthest; }   // must jump to enter the next layer
    }
    return jumps;
}

// Gas Station: if the total ≥ 0 a solution exists; restart after any point where the tank goes negative
int canCompleteCircuit(int[] gas, int[] cost) {
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < gas.length; i++) {
        int diff = gas[i] - cost[i];
        total += diff; tank += diff;
        if (tank < 0) { start = i + 1; tank = 0; }       // no index in [start..i] can work
    }
    return total >= 0 ? start : -1;
}
```
- 🟢 455 Assign Cookies ⭐, 860 Lemonade Change, 1005 Maximize Sum Of Array After K Negations, 2160 Minimum Sum of Four Digit Number After Splitting Digits
- 🟡 55 Jump Game ⭐, 45 Jump Game II ⭐, 134 Gas Station ⭐, 846 Hand of Straights ⭐, 763 Partition Labels ⭐, 678 Valid Parenthesis String ⭐, 1899 Merge Triplets to Form Target Triplet, 53 Maximum Subarray ⭐ (Kadane: greedy or DP), 881 Boats to Save People, 1029 Two City Scheduling ⭐ (sort by difference), 948 Bag of Tokens
- 🔴 135 Candy ⭐ (two passes), 630 Course Schedule III ⭐ (greedy + heap regret), 330 Patching Array ⭐, 871 Minimum Number of Refueling Stops, 1665 Minimum Initial Energy to Finish Tasks (exchange-argument sort)

**Mastery check:** Write an exchange-argument proof for 1029. Find a counterexample to "always take the coin with the largest value" for Coin Change (322).

---

### 22. Intervals & Sweep Line
**Core idea:** Sort, then process in order.
- **Merge / insert:** sort by start.
- **Max non-overlapping (activity selection):** sort by **end**, take whenever compatible. (Exchange argument: the earliest-ending interval leaves the most room.)
- **Max overlap at any point (rooms needed):** sweep over +1 / −1 events, or use a min-heap of end times.

```java
// Merge intervals
int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
    List<int[]> res = new ArrayList<>();
    for (int[] cur : intervals) {
        if (res.isEmpty() || res.get(res.size() - 1)[1] < cur[0]) res.add(cur);
        else res.get(res.size() - 1)[1] = Math.max(res.get(res.size() - 1)[1], cur[1]);
    }
    return res.toArray(new int[0][]);
}

// Max non-overlapping intervals (sort by end)
Arrays.sort(iv, (a, b) -> Integer.compare(a[1], b[1]));
int count = 0; long lastEnd = Long.MIN_VALUE;
for (int[] x : iv) if (x[0] >= lastEnd) { count++; lastEnd = x[1]; }

// Sweep line: max simultaneous overlap (meeting rooms)
TreeMap<Integer, Integer> events = new TreeMap<>();
for (int[] x : iv) { events.merge(x[0], 1, Integer::sum); events.merge(x[1], -1, Integer::sum); }
int cur = 0, best = 0;
for (int delta : events.values()) { cur += delta; best = Math.max(best, cur); }
// half-open [start, end): an end and a start at the same time net out, so they don't overlap
```
- 🟢 228 Summary Ranges, 252 Meeting Rooms 🔒
- 🟡 56 Merge Intervals ⭐, 57 Insert Interval ⭐, 435 Non-overlapping Intervals ⭐, 452 Minimum Number of Arrows to Burst Balloons ⭐, 986 Interval List Intersections ⭐, 253 Meeting Rooms II 🔒⭐ (free alternative: 1094 Car Pooling + 2406 Divide Intervals Into Minimum Number of Groups), 729 My Calendar I, 731 My Calendar II
- 🔴 218 The Skyline Problem ⭐, 1851 Minimum Interval to Include Each Query ⭐ (offline + heap), 759 Employee Free Time 🔒, 732 My Calendar III, 2251 Number of Flowers in Full Bloom

### ✅ Phase 5 Exit Test
For 5 greedy problems you've solved, write the exchange-argument proof in your journal. Use a brute-force checker to find one "obvious" greedy that's wrong.

---

## Phase 6 — Dynamic Programming (Weeks 20–26)

> **The goal:** stop *recognising* DP problems and start *designing states*. This is the biggest separator between average candidates and top ones.

### 23. The DP Framework + 1D DP

**The 7 steps (do them on paper for every DP problem):**
1. **Write the brute-force recursion** first. What choice do you make at each step?
2. **State:** the *minimum* information that determines the rest of the problem.
3. **Meaning in words:** "dp[i] = max money robbing houses 0..i". **If you can't write this sentence, stop and think more.**
4. **Transition:** usually "what's the last (or first) decision?"
5. **Base cases.**
6. **Order:** compute dependencies first (or memoise).
7. **Answer** location + **complexity** = #states × cost per transition.

**Top-down → bottom-up → space-optimised:** be able to convert in both directions. Top-down is easier to *derive*; bottom-up is faster and enables rolling arrays.

```java
// TOP-DOWN template (memoised recursion)
int[] memo;                        // fill with -1 (or use Integer[] with null for "not computed")
int solve(int i, int[] nums) {
    if (i < 0) return 0;                                   // base case
    if (memo[i] != -1) return memo[i];
    int take = nums[i] + solve(i - 2, nums);               // rob house i
    int skip = solve(i - 1, nums);                         // skip house i
    return memo[i] = Math.max(take, skip);
}

// BOTTOM-UP equivalent
int rob(int[] nums) {
    int n = nums.length;
    int[] dp = new int[n + 1];          // dp[i] = best using first i houses
    dp[0] = 0;
    dp[1] = nums[0];
    for (int i = 2; i <= n; i++) dp[i] = Math.max(dp[i - 1], dp[i - 2] + nums[i - 1]);
    return dp[n];
}

// SPACE-OPTIMISED (only last two states needed)
int prev2 = 0, prev1 = 0;
for (int x : nums) { int cur = Math.max(prev1, prev2 + x); prev2 = prev1; prev1 = cur; }
return prev1;

// Kadane (max subarray): dp[i] = best subarray ENDING at i
int best = nums[0], cur = nums[0];
for (int i = 1; i < nums.length; i++) { cur = Math.max(nums[i], cur + nums[i]); best = Math.max(best, cur); }
```
- 🟢 70 Climbing Stairs ⭐, 746 Min Cost Climbing Stairs ⭐, 1137 N-th Tribonacci Number, 509 Fibonacci Number
- 🟡 198 House Robber ⭐, 213 House Robber II ⭐, 53 Maximum Subarray ⭐, 152 Maximum Product Subarray ⭐ (track min & max), 91 Decode Ways ⭐, 139 Word Break ⭐, 322 Coin Change ⭐, 279 Perfect Squares, 740 Delete and Earn ⭐ (reduces to House Robber), 377 Combination Sum IV, 918 Maximum Sum Circular Subarray
- 🔴 140 Word Break II, 1335 Minimum Difficulty of a Job Schedule ⭐, 1449 Form Largest Integer With Digits That Add up to Target

---

### 24. Knapsack Family
- **0/1 knapsack:** each item once. 1D array → iterate capacity **backwards** (so `dp[c - w]` still holds the *previous* item's row).
- **Unbounded:** items reusable → iterate capacity **forwards**.
- **Counting combinations vs permutations:** items in the outer loop → combinations (518); capacity in the outer loop → permutations (377). Understand *why*: it's about whether order is fixed.
- **Subset sum / partition:** knapsack with boolean or count values. "Target sum with ±" → reduce to subset sum: `P = (total + target) / 2`.

```java
// 0/1 knapsack: max value with capacity W
int[] dp = new int[W + 1];
for (int i = 0; i < n; i++)
    for (int c = W; c >= wt[i]; c--)                 // BACKWARDS
        dp[c] = Math.max(dp[c], dp[c - wt[i]] + val[i]);

// Unbounded knapsack / Coin Change (min coins)
int[] dp = new int[amount + 1];
Arrays.fill(dp, Integer.MAX_VALUE);
dp[0] = 0;
for (int coin : coins)
    for (int c = coin; c <= amount; c++)             // FORWARDS (coin reusable)
        if (dp[c - coin] != Integer.MAX_VALUE) dp[c] = Math.min(dp[c], dp[c - coin] + 1);

// Count combinations (Coin Change II): coins outer → each multiset counted once
int[] ways = new int[amount + 1];
ways[0] = 1;
for (int coin : coins)
    for (int c = coin; c <= amount; c++) ways[c] += ways[c - coin];

// Subset sum feasibility (Partition Equal Subset Sum)
boolean[] can = new boolean[target + 1];
can[0] = true;
for (int x : nums)
    for (int c = target; c >= x; c--) can[c] |= can[c - x];
```
- 🟡 416 Partition Equal Subset Sum ⭐, 494 Target Sum ⭐, 322 Coin Change ⭐, 518 Coin Change II ⭐, 1049 Last Stone Weight II ⭐, 474 Ones and Zeroes ⭐ (2D capacity), 2915 Length of the Longest Subsequence That Sums to Target
- 🔴 879 Profitable Schemes ⭐, 956 Tallest Billboard (state = difference), 1155 Number of Dice Rolls With Target Sum (Medium, bounded counting), 2585 Number of Ways to Earn Points

**Mastery check:** Explain with a 2-coin example why swapping loop order in 518 counts permutations instead.

---

### 25. Longest Increasing Subsequence (LIS) Family
- O(n²): `dp[i]` = LIS ending at i.
- **O(n log n) patience sorting:** `tails[k]` = smallest possible tail of an increasing subsequence of length k+1. `tails` stays sorted, so binary search where each element goes. (`tails` is *not* an actual LIS.)

```java
int lengthOfLIS(int[] nums) {
    int[] tails = new int[nums.length];
    int len = 0;
    for (int x : nums) {
        int lo = 0, hi = len;                         // first tail >= x
        while (lo < hi) {
            int mid = (lo + hi) >>> 1;
            if (tails[mid] < x) lo = mid + 1; else hi = mid;
        }
        tails[lo] = x;                                // extend (lo == len) or improve a tail
        if (lo == len) len++;
    }
    return len;
}
// Non-decreasing LIS: use (tails[mid] <= x) to find the first tail > x
```
- 🟡 300 Longest Increasing Subsequence ⭐ (both O(n²) and O(n log n)), 673 Number of Longest Increasing Subsequence ⭐, 368 Largest Divisible Subset ⭐ (with reconstruction), 1048 Longest String Chain ⭐, 646 Maximum Length of Pair Chain, 334 Increasing Triplet Subsequence
- 🔴 354 Russian Doll Envelopes ⭐ (sort width asc, height **desc**: why?), 1671 Minimum Number of Removals to Make Mountain Array, 1964 Find the Longest Valid Obstacle Course at Each Position

---

### 26. Grid DP
`dp[r][c]` depends on neighbours already computed (usually top and left). Sometimes you must go **backwards** (174), or move two walkers at once (741).

```java
// Unique paths with obstacles, rolling 1D array
int[] dp = new int[C];
dp[0] = grid[0][0] == 0 ? 1 : 0;
for (int r = 0; r < R; r++)
    for (int c = 0; c < C; c++) {
        if (grid[r][c] == 1) dp[c] = 0;
        else if (c > 0) dp[c] += dp[c - 1];          // dp[c] (from above) + dp[c-1] (from left)
    }
return dp[C - 1];
```
- 🟡 62 Unique Paths ⭐, 63 Unique Paths II ⭐, 64 Minimum Path Sum ⭐, 120 Triangle ⭐ (bottom-up from the last row), 221 Maximal Square ⭐, 931 Minimum Falling Path Sum, 1277 Count Square Submatrices with All Ones
- 🔴 174 Dungeon Game ⭐ (why forward DP fails), 741 Cherry Pickup ⭐, 1463 Cherry Pickup II ⭐, 329 Longest Increasing Path in a Matrix (memo DFS), 2328 Number of Increasing Paths in a Grid

---

### 27. Two-String DP
`dp[i][j]` = answer for prefixes `s[0..i)` and `t[0..j)`. Use **size (n+1)×(m+1)** so the empty prefix is the base case.

```java
// LCS
int lcs(String s, String t) {
    int n = s.length(), m = t.length();
    int[][] dp = new int[n + 1][m + 1];
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            dp[i][j] = s.charAt(i - 1) == t.charAt(j - 1)
                     ? dp[i - 1][j - 1] + 1
                     : Math.max(dp[i - 1][j], dp[i][j - 1]);
    return dp[n][m];
}

// Edit distance: last operation is insert / delete / replace
for (int i = 0; i <= n; i++) dp[i][0] = i;
for (int j = 0; j <= m; j++) dp[0][j] = j;
for (int i = 1; i <= n; i++)
    for (int j = 1; j <= m; j++)
        dp[i][j] = s.charAt(i - 1) == t.charAt(j - 1)
                 ? dp[i - 1][j - 1]
                 : 1 + Math.min(dp[i - 1][j - 1], Math.min(dp[i - 1][j], dp[i][j - 1]));
```
- 🟢 392 Is Subsequence ⭐
- 🟡 1143 Longest Common Subsequence ⭐, 72 Edit Distance ⭐, 583 Delete Operation for Two Strings, 712 Minimum ASCII Delete Sum, 97 Interleaving String ⭐, 516 Longest Palindromic Subsequence ⭐ (= LCS(s, reverse(s))), 5 Longest Palindromic Substring ⭐, 647 Palindromic Substrings ⭐
- 🔴 115 Distinct Subsequences ⭐, 10 Regular Expression Matching ⭐, 44 Wildcard Matching ⭐, 1092 Shortest Common Supersequence ⭐ (reconstruct from the table), 1312 Minimum Insertion Steps to Make a String Palindrome

---

### 28. Interval DP
`dp[l][r]` = answer for the segment `l..r`. Iterate by **length**. The key question: ***which element is chosen / split / processed LAST?*** Thinking "last" (not "first") is what makes Burst Balloons solvable.

```java
// Generic interval DP (min cost to merge/split segment l..r)
for (int len = 2; len <= n; len++)
    for (int l = 0; l + len - 1 < n; l++) {
        int r = l + len - 1;
        dp[l][r] = Integer.MAX_VALUE;
        for (int k = l; k < r; k++)                   // split point
            dp[l][r] = Math.min(dp[l][r], dp[l][k] + dp[k + 1][r] + cost(l, r));
    }

// Burst Balloons: k = LAST balloon burst in (l, r) exclusive; pad with 1s at both ends
for (int len = 2; len < m; len++)                     // m = n + 2 after padding
    for (int l = 0; l + len < m; l++) {
        int r = l + len;
        for (int k = l + 1; k < r; k++)
            dp[l][r] = Math.max(dp[l][r], dp[l][k] + dp[k][r] + a[l] * a[k] * a[r]);
    }
```
- 🟡 516 Longest Palindromic Subsequence (interval view), 877 Stone Game ⭐, 486 Predict the Winner ⭐, 1039 Minimum Score Triangulation of Polygon ⭐, 1130 Minimum Cost Tree From Leaf Values, 375 Guess Number Higher or Lower II
- 🔴 312 Burst Balloons ⭐, 1547 Minimum Cost to Cut a Stick ⭐, 132 Palindrome Partitioning II ⭐, 664 Strange Printer, 1000 Minimum Cost to Merge Stones, 546 Remove Boxes (3D state)

---

### 29. DP on Trees
Each node returns a small DP array from its children. Common shape: `[take, notTake]`.
**Rerooting:** compute the answer for root 0 with one DFS, then a second DFS moves the root to each child in O(1). You get answers for all n roots in O(n).

```java
// House Robber III: returns {robThis, skipThis}
int[] dfs(TreeNode node) {
    if (node == null) return new int[]{0, 0};
    int[] L = dfs(node.left), R = dfs(node.right);
    int rob  = node.val + L[1] + R[1];                       // children must be skipped
    int skip = Math.max(L[0], L[1]) + Math.max(R[0], R[1]);  // children free
    return new int[]{rob, skip};
}

// Rerooting (834 Sum of Distances in Tree)
// pass 1 (post-order): size[u], and ans[0] = sum of depths
// pass 2 (pre-order):  ans[child] = ans[parent] - size[child] + (n - size[child])
//   moving root to child: size[child] nodes get 1 closer, (n - size[child]) get 1 farther
```
- 🟡 337 House Robber III ⭐, 1372 Longest ZigZag Path in a Binary Tree, 979 Distribute Coins in Binary Tree ⭐, 2265 Count Nodes Equal to Average of Subtree, 1026 Maximum Difference Between Node and Ancestor
- 🔴 968 Binary Tree Cameras ⭐, 834 Sum of Distances in Tree ⭐ (rerooting), 2246 Longest Path With Different Adjacent Characters ⭐, 124 Binary Tree Maximum Path Sum, 2538 Difference Between Maximum and Minimum Price Sum

---

### 30. Bitmask DP
When n ≤ ~20, a subset fits in an `int` mask. Typical state: `dp[mask][last]` (TSP-like), or `dp[mask]` (assign items to positions in order).

```java
// TSP-style: min cost to visit all nodes, ending anywhere
int FULL = (1 << n) - 1;
int[][] dp = new int[1 << n][n];
for (int[] row : dp) Arrays.fill(row, Integer.MAX_VALUE / 2);
for (int i = 0; i < n; i++) dp[1 << i][i] = 0;
for (int mask = 1; mask <= FULL; mask++)
    for (int last = 0; last < n; last++) {
        if ((mask & (1 << last)) == 0 || dp[mask][last] >= Integer.MAX_VALUE / 2) continue;
        for (int nxt = 0; nxt < n; nxt++) {
            if ((mask & (1 << nxt)) != 0) continue;
            int nm = mask | (1 << nxt);
            dp[nm][nxt] = Math.min(dp[nm][nxt], dp[mask][last] + cost[last][nxt]);
        }
    }
// answer = min over last of dp[FULL][last]
```
- 🟡 698 Partition to K Equal Sum Subsets ⭐ (bitmask version), 464 Can I Win ⭐, 526 Beautiful Arrangement, 1986 Minimum Number of Work Sessions to Finish the Tasks ⭐, 2305 Fair Distribution of Cookies
- 🔴 847 Shortest Path Visiting All Nodes ⭐ (BFS over (node, mask)), 943 Find the Shortest Superstring ⭐, 1434 Number of Ways to Wear Different Hats to Each Other, 1125 Smallest Sufficient Team, 1681 Minimum Incompatibility

---

### 31. Digit DP
Count numbers in `[0, N]` with some digit property. State: `(position, tight, started, extra)`. `tight` = still equal to N's prefix (limits the next digit). `started` = past any leading zeros. Count in `[L, R]` = `f(R) − f(L − 1)`.

```java
char[] digits;          // digits of N
Integer[][] memo;       // memo[pos][state]; reuse only when !tight && started

int count(int pos, int state, boolean tight, boolean started) {
    if (pos == digits.length) return (started && isGood(state)) ? 1 : 0;
    if (!tight && started && memo[pos][state] != null) return memo[pos][state];
    int limit = tight ? digits[pos] - '0' : 9;
    int res = 0;
    for (int d = 0; d <= limit; d++) {
        boolean nowStarted = started || d != 0;
        int nextState = nowStarted ? transition(state, d) : state;
        res += count(pos + 1, nextState, tight && d == limit, nowStarted);
    }
    if (!tight && started) memo[pos][state] = res;
    return res;
}
// Example: "digits are all distinct" → state = bitmask of used digits
```
- 🟡 357 Count Numbers with Unique Digits ⭐ (do it with the digit-DP template, even though math works)
- 🔴 902 Numbers At Most N Given Digit Set ⭐, 233 Number of Digit One ⭐, 1012 Numbers With Repeated Digits ⭐, 2376 Count Special Integers ⭐, 600 Non-negative Integers without Consecutive Ones, 2801 Count Stepping Numbers in Range, 2719 Count of Integers

---

### 32. State-Machine DP & Game DP
**State machine:** at each step you're in a state (holding / not holding / cooldown); transitions are actions. The stock problems are one family; solve them as one framework, not six tricks.
**Game DP (minimax):** `dp[state]` = best **score difference** for the player to move. Your move maximises `gain − dp[nextState]`.

```java
// Stock with cooldown (state machine)
int hold = Integer.MIN_VALUE / 2, sold = 0, rest = 0;
for (int p : prices) {
    int prevSold = sold;
    sold = hold + p;                     // sell today
    hold = Math.max(hold, rest - p);     // keep holding, or buy (only from rest)
    rest = Math.max(rest, prevSold);     // cooldown ends
}
return Math.max(sold, rest);

// General k transactions: dp[t][0/1] = best profit with t transactions, not holding / holding
// buy[t] = max(buy[t], sell[t-1] - p);  sell[t] = max(sell[t], buy[t] + p)

// Game: score difference for the player to move on a[l..r] (Predict the Winner)
// diff(l, r) = max(a[l] - diff(l + 1, r), a[r] - diff(l, r - 1))
```
- 🟢 121 Best Time to Buy and Sell Stock ⭐
- 🟡 122 Stock II ⭐, 309 Stock with Cooldown ⭐, 714 Stock with Transaction Fee ⭐, 486 Predict the Winner ⭐, 877 Stone Game, 1140 Stone Game II, 688 Knight Probability in Chessboard (probability DP), 935 Knight Dialer
- 🔴 123 Stock III ⭐, 188 Stock IV ⭐, 1406 Stone Game III ⭐, 1510 Stone Game IV, 837 New 21 Game (Medium; probability + sliding window)

### ✅ Phase 6 Exit Test
- For **every** DP you solved, your journal has the state written as a sentence.
- 6 unseen DP Mediums: **≥ 5 in ≤ 35 min**. 3 unseen DP Hards: **≥ 2 in ≤ 60 min**.
- Convert any of your top-down solutions to bottom-up + space-optimised on request.

---

## Phase 7 — Advanced Topics (Weeks 27–31)

> Interviews ask these less often, but **LeetCode Hards, contest Q3/Q4, and CP** need them. This is where "good" becomes "top 1%".

### 33. Bit Manipulation
**Core facts:** `a ^ a = 0`, `a ^ 0 = a` (XOR cancels pairs). `x & (x - 1)` clears the lowest set bit. `x & -x` isolates it. Many problems decompose **independently per bit**: think one bit at a time.

```java
boolean isSet      = ((x >> i) & 1) == 1;
int setBit         = x | (1 << i);
int clearBit       = x & ~(1 << i);
int toggleBit      = x ^ (1 << i);
int lowestBit      = x & -x;
int popcount       = Integer.bitCount(x);            // Long.bitCount for long
boolean powerOf2   = x > 0 && (x & (x - 1)) == 0;
int highestBitIdx  = 31 - Integer.numberOfLeadingZeros(x);   // x > 0

// Iterate all submasks of mask (total over all masks is O(3^n))
for (int sub = mask; sub > 0; sub = (sub - 1) & mask) { /* use sub */ }

// Single Number II idea: count each bit mod 3
int res = 0;
for (int b = 0; b < 32; b++) {
    int cnt = 0;
    for (int x : nums) cnt += (x >> b) & 1;
    if (cnt % 3 != 0) res |= 1 << b;
}
```
- 🟢 136 Single Number ⭐, 191 Number of 1 Bits ⭐, 338 Counting Bits ⭐ (DP: `bits[i] = bits[i >> 1] + (i & 1)`), 268 Missing Number ⭐, 190 Reverse Bits, 231 Power of Two, 461 Hamming Distance
- 🟡 371 Sum of Two Integers ⭐, 137 Single Number II ⭐, 260 Single Number III ⭐, 201 Bitwise AND of Numbers Range, 421 Maximum XOR of Two Numbers ⭐, 1318 Minimum Flips to Make a OR b Equal to c, 2425 Bitwise XOR of All Pairings, 1442 Count Triplets That Can Form Two Arrays of Equal XOR (prefix XOR)
- 🔴 1611 Minimum One Bit Operations to Make Integers Zero, 1707 Maximum XOR With an Element From Array, 2935 Maximum Strong Pair XOR II

---

### 34. Math, Number Theory & Combinatorics
**Must know:** Euclid's GCD (and why it works), fast modular exponentiation, the Sieve of Eratosthenes, modular inverse via Fermat (`a^(p-2) mod p` for prime p), nCr with precomputed factorials, and inclusion–exclusion.
**Java mod rule:** `%` can return negatives. Normalise with `((x % MOD) + MOD) % MOD`. Multiply in `long`.

```java
static final int MOD = 1_000_000_007;

long gcd(long a, long b) { return b == 0 ? a : gcd(b, a % b); }
long lcm(long a, long b) { return a / gcd(a, b) * b; }       // divide first to avoid overflow

long modPow(long base, long exp, long mod) {
    long result = 1;
    base %= mod; if (base < 0) base += mod;
    while (exp > 0) {
        if ((exp & 1) == 1) result = result * base % mod;
        base = base * base % mod;
        exp >>= 1;
    }
    return result;
}

// Sieve: isComposite[i] == false  ⇔  i is prime (for i ≥ 2). O(n log log n)
boolean[] sieve(int n) {
    boolean[] composite = new boolean[n + 1];
    for (int i = 2; (long) i * i <= n; i++)
        if (!composite[i])
            for (int j = i * i; j <= n; j += i) composite[j] = true;
    return composite;
}

// Smallest prime factor sieve → factorise any x ≤ n in O(log x)
int[] spf = new int[n + 1];
for (int i = 2; i <= n; i++)
    if (spf[i] == 0)
        for (int j = i; j <= n; j += i) if (spf[j] == 0) spf[j] = i;
// while (x > 1) { int p = spf[x]; while (x % p == 0) x /= p; ... }

// nCr mod p in O(1) after O(n) precomputation
long[] fact, invFact;
void initFactorials(int n) {
    fact = new long[n + 1]; invFact = new long[n + 1];
    fact[0] = 1;
    for (int i = 1; i <= n; i++) fact[i] = fact[i - 1] * i % MOD;
    invFact[n] = modPow(fact[n], MOD - 2, MOD);
    for (int i = n; i > 0; i--) invFact[i - 1] = invFact[i] * i % MOD;
}
long nCr(int n, int r) {
    if (r < 0 || r > n) return 0;
    return fact[n] * invFact[r] % MOD * invFact[n - r] % MOD;
}
```
- 🟢 202 Happy Number, 1979 Find Greatest Common Divisor of Array, 1822 Sign of the Product of an Array, 326 Power of Three
- 🟡 50 Pow(x, n) ⭐, 204 Count Primes ⭐, 7 Reverse Integer (overflow handling), 172 Factorial Trailing Zeroes, 372 Super Pow, 62 Unique Paths (solve with nCr), 1641 Count Sorted Vowel Strings (stars and bars), 1492 The kth Factor of n, 1922 Count Good Numbers ⭐
- 🔴 1359 Count All Valid Pickup and Delivery Options ⭐, 920 Number of Music Playlists, 1569 Number of Ways to Reorder Array to Get Same BST ⭐ (nCr on trees), 2584 Split the Array to Make Coprime Products (SPF sieve), 1735 Count Ways to Make Array With Product

---

### 35. Fenwick Tree (Binary Indexed Tree)
**Core idea:** Prefix sums **with point updates**, both O(log n). Index `i` (1-based) is responsible for `(i & -i)` elements ending at i.
**Classic use:** "count elements smaller than x seen so far" → coordinate-compress values, then BIT over ranks.

```java
class Fenwick {
    private final long[] tree;           // 1-indexed internally
    Fenwick(int n) { tree = new long[n + 1]; }
    void add(int i, long delta) {        // i is 0-indexed
        for (i++; i < tree.length; i += i & -i) tree[i] += delta;
    }
    long prefix(int i) {                 // sum of [0..i], 0-indexed; prefix(-1) = 0
        long s = 0;
        for (i++; i > 0; i -= i & -i) s += tree[i];
        return s;
    }
    long range(int l, int r) { return prefix(r) - prefix(l - 1); }
}

// Coordinate compression: map values to ranks 0..m-1
int[] sorted = Arrays.stream(nums).distinct().sorted().toArray();
// rank(x) = Arrays.binarySearch(sorted, x)

// Count of smaller numbers after self (315): scan right to left
for (int i = n - 1; i >= 0; i--) {
    int r = Arrays.binarySearch(sorted, nums[i]);
    ans[i] = (int) bit.prefix(r - 1);    // strictly smaller values already seen
    bit.add(r, 1);
}
```
- 🟡 307 Range Sum Query - Mutable ⭐, 1395 Count Number of Teams ⭐ (do it in O(n²), then with a BIT over values), 1409 Queries on a Permutation With Key
- 🔴 315 Count of Smaller Numbers After Self ⭐, 493 Reverse Pairs ⭐, 327 Count of Range Sum ⭐, 1649 Create Sorted Array through Instructions ⭐, 2179 Count Good Triplets in an Array, 308 Range Sum Query 2D - Mutable 🔒

---

### 36. Segment Tree
**Core idea:** A binary tree over ranges. Any **associative** merge (sum, min, max, gcd, or a custom struct). Point update + range query in O(log n). **Lazy propagation** adds range updates.
**The real skill:** designing the node. Example: for "max subarray sum in a range", each node stores `(sum, bestPrefix, bestSuffix, best)` and you write how two children merge.

```java
// 1) Iterative segment tree: point update, range sum on [l, r). Short and fast.
class SegTree {
    private final int n;
    private final long[] t;
    SegTree(int n) { this.n = n; t = new long[2 * n]; }
    void set(int i, long v) {
        for (t[i += n] = v; i > 1; i >>= 1) t[i >> 1] = t[i] + t[i ^ 1];
    }
    long query(int l, int r) {                     // half-open [l, r)
        long res = 0;
        for (l += n, r += n; l < r; l >>= 1, r >>= 1) {
            if ((l & 1) == 1) res += t[l++];
            if ((r & 1) == 1) res += t[--r];
        }
        return res;
    }
}

// 2) Recursive segment tree with LAZY propagation: range add, range sum
class LazySegTree {
    private final int n;
    private final long[] sum, lazy;
    LazySegTree(int n) { this.n = n; sum = new long[4 * n]; lazy = new long[4 * n]; }

    private void apply(int node, int l, int r, long v) {
        sum[node] += v * (r - l + 1);
        lazy[node] += v;
    }
    private void push(int node, int l, int r) {    // hand pending update to children
        if (lazy[node] != 0) {
            int m = (l + r) >>> 1;
            apply(2 * node, l, m, lazy[node]);
            apply(2 * node + 1, m + 1, r, lazy[node]);
            lazy[node] = 0;
        }
    }
    private void update(int node, int l, int r, int ql, int qr, long v) {
        if (qr < l || r < ql) return;                       // no overlap
        if (ql <= l && r <= qr) { apply(node, l, r, v); return; }   // full overlap
        push(node, l, r);
        int m = (l + r) >>> 1;
        update(2 * node, l, m, ql, qr, v);
        update(2 * node + 1, m + 1, r, ql, qr, v);
        sum[node] = sum[2 * node] + sum[2 * node + 1];
    }
    private long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;
        if (ql <= l && r <= qr) return sum[node];
        push(node, l, r);
        int m = (l + r) >>> 1;
        return query(2 * node, l, m, ql, qr) + query(2 * node + 1, m + 1, r, ql, qr);
    }
    void rangeAdd(int l, int r, long v) { update(1, 0, n - 1, l, r, v); }   // inclusive
    long rangeSum(int l, int r)         { return query(1, 0, n - 1, l, r); }
}
// To change the operation (min/max/assign), change: identity value, merge, apply, push.
```
- 🟡 307 Range Sum Query - Mutable ⭐ (segment tree version), 729 My Calendar I, 731 My Calendar II, 1395 Count Number of Teams (segment tree version)
- 🔴 699 Falling Squares ⭐, 715 Range Module ⭐, 732 My Calendar III ⭐, 218 The Skyline Problem (segment tree version), 2407 Longest Increasing Subsequence II ⭐ (DP + segment tree max), 2569 Handling Sum Queries After Update (lazy flip), 850 Rectangle Area II (sweep + segment tree)

**Mastery check:** Change `LazySegTree` to support "range assign, range min". What changes in `apply` and `push`?

---

### 37. String Algorithms
- **KMP prefix function:** `pi[i]` = length of the longest proper prefix of `s[0..i]` that is also its suffix. Pattern matching in O(n + m).
- **Z-function:** `z[i]` = length of the longest common prefix of `s` and `s[i..]`.
- **Rolling hash:** compare substrings in O(1). Use a random base, or two mods, to avoid collisions.

```java
int[] prefixFunction(String s) {
    int n = s.length();
    int[] pi = new int[n];
    for (int i = 1; i < n; i++) {
        int j = pi[i - 1];
        while (j > 0 && s.charAt(i) != s.charAt(j)) j = pi[j - 1];   // fall back
        if (s.charAt(i) == s.charAt(j)) j++;
        pi[i] = j;
    }
    return pi;
}
// Find pattern p in text t: compute pi of (p + '#' + t), using a separator in neither string.
// Every i with pi[i] == p.length() marks a match that STARTS at index i - 2*p.length() in t.

int[] zFunction(String s) {
    int n = s.length();
    int[] z = new int[n];
    for (int i = 1, l = 0, r = 0; i < n; i++) {               // [l, r) = rightmost match window
        if (i < r) z[i] = Math.min(r - i, z[i - l]);
        while (i + z[i] < n && s.charAt(z[i]) == s.charAt(i + z[i])) z[i]++;
        if (i + z[i] > r) { l = i; r = i + z[i]; }
    }
    return z;
}

class RollingHash {
    static final long MOD = 1_000_000_007L;
    final long[] h, pw;
    RollingHash(String s, long base) {                        // pick base randomly in [256, MOD)
        int n = s.length();
        h = new long[n + 1]; pw = new long[n + 1];
        pw[0] = 1;
        for (int i = 0; i < n; i++) {
            h[i + 1] = (h[i] * base + s.charAt(i)) % MOD;
            pw[i + 1] = pw[i] * base % MOD;
        }
    }
    long get(int l, int r) {                                  // hash of s[l..r)
        return ((h[r] - h[l] * pw[r - l]) % MOD + MOD) % MOD;
    }
}
```
- 🟢 28 Find the Index of the First Occurrence in a String ⭐ (implement KMP), 459 Repeated Substring Pattern ⭐ (prefix function: period = n − pi[n−1])
- 🟡 686 Repeated String Match, 1910 Remove All Occurrences of a Substring (solve with KMP for O(n + m))
- 🔴 214 Shortest Palindrome ⭐ (KMP on s + '#' + reverse(s)), 1392 Longest Happy Prefix ⭐, 1044 Longest Duplicate Substring ⭐ (binary search + rolling hash), 1316 Distinct Echo Substrings (hashing), 2223 Sum of Scores of Built Strings (pure Z-function), 3008 Find Beautiful Indices in the Given Array II

---

### 38. Binary Lifting & LCA
**Core idea:** `up[k][v]` = the 2ᵏ-th ancestor of v. Any jump of k steps = jumps over the set bits of k → O(log n). LCA: lift the deeper node to the same depth, then lift both while their ancestors differ.

```java
class LCA {
    final int LOG;
    final int[][] up;
    final int[] depth;
    LCA(List<List<Integer>> g, int root) {
        int n = g.size(), log = 1;
        while ((1 << log) < n) log++;
        LOG = log;
        up = new int[LOG][n];
        depth = new int[n];
        boolean[] seen = new boolean[n];               // BFS: no recursion depth issues
        Deque<Integer> q = new ArrayDeque<>();
        q.offer(root); seen[root] = true; up[0][root] = root;
        while (!q.isEmpty()) {
            int u = q.poll();
            for (int v : g.get(u)) if (!seen[v]) {
                seen[v] = true; up[0][v] = u; depth[v] = depth[u] + 1; q.offer(v);
            }
        }
        for (int k = 1; k < LOG; k++)
            for (int v = 0; v < n; v++) up[k][v] = up[k - 1][up[k - 1][v]];
    }
    int kthAncestor(int v, int k) {                    // k must be ≤ depth[v]
        for (int b = 0; b < LOG; b++) if (((k >> b) & 1) == 1) v = up[b][v];
        return v;
    }
    int lca(int a, int b) {
        if (depth[a] < depth[b]) { int t = a; a = b; b = t; }
        a = kthAncestor(a, depth[a] - depth[b]);
        if (a == b) return a;
        for (int k = LOG - 1; k >= 0; k--)
            if (up[k][a] != up[k][b]) { a = up[k][a]; b = up[k][b]; }
        return up[0][a];
    }
    int dist(int a, int b) { return depth[a] + depth[b] - 2 * depth[lca(a, b)]; }
}
```
- 🟡 236 / 235 LCA (redo knowing the general method), 1123 Lowest Common Ancestor of Deepest Leaves
- 🔴 1483 Kth Ancestor of a Tree Node ⭐, 2846 Minimum Edge Weight Equilibrium Queries in a Tree ⭐, 2836 Maximize Value of Function in a Ball Passing Game (binary lifting on a functional graph)

---

### 39. Design Problems (very common at MAANG)
**Core idea:** Combine data structures so every operation hits its required complexity. State each operation's target complexity first, then choose structures.

```java
// LRU Cache: HashMap (key → node) + doubly linked list (recency order). All ops O(1).
class LRUCache {
    private static class Node { int key, val; Node prev, next; Node(int k, int v) { key = k; val = v; } }
    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(0, 0), tail = new Node(0, 0);   // sentinels

    public LRUCache(int capacity) { this.capacity = capacity; head.next = tail; tail.prev = head; }

    private void remove(Node x) { x.prev.next = x.next; x.next.prev = x.prev; }
    private void addFront(Node x) { x.next = head.next; x.prev = head; head.next.prev = x; head.next = x; }

    public int get(int key) {
        Node x = map.get(key);
        if (x == null) return -1;
        remove(x); addFront(x);                       // mark as most recent
        return x.val;
    }
    public void put(int key, int value) {
        Node x = map.get(key);
        if (x != null) { x.val = value; remove(x); addFront(x); return; }
        if (map.size() == capacity) {                 // evict least recent
            Node lru = tail.prev;
            remove(lru); map.remove(lru.key);
        }
        x = new Node(key, value);
        map.put(key, x); addFront(x);
    }
}
// Know the shortcut too (but write the version above in interviews):
// new LinkedHashMap<>(cap, 0.75f, true) { protected boolean removeEldestEntry(Map.Entry e) { return size() > cap; } }
```
- 🟢 705 Design HashSet, 706 Design HashMap ⭐ (chaining), 1603 Design Parking System
- 🟡 146 LRU Cache ⭐, 155 Min Stack ⭐, 380 Insert Delete GetRandom O(1) ⭐, 981 Time Based Key-Value Store ⭐, 355 Design Twitter ⭐, 1396 Design Underground System, 707 Design Linked List, 2034 Stock Price Fluctuation ⭐ (map + heap with lazy deletion), 362 Design Hit Counter 🔒, 1845 Seat Reservation Manager
- 🔴 460 LFU Cache ⭐, 432 All O`one Data Structure ⭐, 895 Maximum Frequency Stack ⭐, 381 Insert Delete GetRandom O(1) - Duplicates allowed, 352 Data Stream as Disjoint Intervals

### ✅ Phase 7 Exit Test
- Write Fenwick, segment tree (iterative + lazy), KMP and LRU Cache from scratch.
- Solve **4 of 6** unseen Hards (mixed topics) in **≤ 60 min** each.

---

## Part D — Interview Mastery

### D1. The 45-minute interview structure

| Minutes | What you do |
|---|---|
| 0–5 | Restate the problem. Ask about input size, duplicates, negatives, empty input, output format, and whether the input can be modified. |
| 5–10 | Walk through an example. State the brute force + complexity. |
| 10–15 | Explain the optimised idea and **why it works**. Get the interviewer's buy-in **before coding**. |
| 15–35 | Code cleanly. Narrate key decisions ("I'm using a deque here because…"). |
| 35–42 | Dry-run on the example and edge cases. Find and fix your own bugs. |
| 42–45 | Time/space complexity, trade-offs, follow-ups. |

### D2. What interviewers grade
1. **Problem solving:** do you *reason* to the solution? Memorised answers fall apart at the first follow-up.
2. **Communication:** can they follow your thinking? Do you use hints well?
3. **Code quality:** clean, correct, idiomatic Java, good names, helper methods.
4. **Testing:** do you verify and catch your own bugs?

### D3. Practice plan (from month 2 onward)
- **LeetCode weekly + biweekly contests, every week.** Upsolve whatever you miss.
  - Target progression: 2/4 → 3/4 → 4/4 consistently.
  - Contest badges: **Knight** ≈ top 25% of contest participants, **Guardian** ≈ top 5%. Aim for Guardian on your way to top 1%.
- **Gap check lists:** use these *after* finishing the matching phases, not as your primary curriculum. Anything you can't solve in 30 min points to a topic to revisit.
  - NeetCode 150 · Blind 75 · LeetCode **Top Interview 150**
- **Mock interviews:** at least **10–15** with real people (friends, peers, mock-interview platforms). Interviewing others is just as valuable as being interviewed.
- **Speed drills:** 2 Mediums in 45 min, talking out loud, timer running.
- **Company-tagged problems** (LeetCode Premium) in the final 3–4 weeks before a specific company's interviews.
- **Behavioral:** prepare 6–8 STAR stories (conflict, failure, ownership, ambiguity, impact). Amazon weighs its Leadership Principles heavily.
- **System design:** a separate track. Plan for it if you're interviewing for SDE-2 or above.

### ✅ You're MAANG-ready when
- [ ] Unseen Mediums in **≤ 25 min**, most Hards in **≤ 45 min**, talking throughout.
- [ ] LeetCode contests: **3/4 consistently**, sometimes 4/4.
- [ ] 10+ mock interviews with good communication feedback.
- [ ] You can explain *why* your solution works and handle "what if…?" follow-ups.

---

## Part E — Competitive Programming in Parallel (Java)

### E1. Why do CP alongside LeetCode
LeetCode trains **pattern breadth**. CP trains **observation and creativity under time pressure**, which is what lets you solve problems you've never seen. A solid Codeforces **Expert (1600+)** usually finds MAANG rounds comfortable. **Master (2100+)** is roughly the top 1–2% of active rated users.

### E2. Java CP template
```java
import java.io.*;
import java.util.*;

public class Main {
    static FastReader in;
    static PrintWriter out;

    public static void main(String[] args) {
        // Big stack (256 MB) so deep recursive DFS doesn't overflow
        Thread t = new Thread(null, () -> {
            try { run(); } catch (IOException e) { throw new UncheckedIOException(e); }
        }, "main", 1 << 28);
        t.start();
        try { t.join(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }

    static void run() throws IOException {
        in = new FastReader(System.in);
        out = new PrintWriter(new BufferedWriter(new OutputStreamWriter(System.out)));
        int tests = in.nextInt();
        while (tests-- > 0) solve();
        out.flush();
    }

    static void solve() throws IOException {
        int n = in.nextInt();
        long[] a = new long[n];
        for (int i = 0; i < n; i++) a[i] = in.nextLong();
        // ... your logic ...
        out.println(n);
    }

    // Shuffle before sorting primitives: Arrays.sort(int[]) is quicksort and can be
    // forced into O(n^2) by anti-quicksort tests (a real thing on Codeforces).
    static void safeSort(int[] a) {
        Random r = new Random();
        for (int i = a.length - 1; i > 0; i--) { int j = r.nextInt(i + 1); int x = a[i]; a[i] = a[j]; a[j] = x; }
        Arrays.sort(a);
    }

    static class FastReader {
        private final DataInputStream din;
        private final byte[] buf = new byte[1 << 16];
        private int ptr = 0, len = 0;
        FastReader(InputStream is) { din = new DataInputStream(is); }
        private int read() throws IOException {
            if (ptr == len) { len = din.read(buf, 0, buf.length); ptr = 0; if (len <= 0) return -1; }
            return buf[ptr++];
        }
        long nextLong() throws IOException {
            int c = read();
            while (c != -1 && c <= ' ') c = read();
            boolean neg = c == '-';
            if (neg) c = read();
            long res = 0;
            while (c >= '0' && c <= '9') { res = res * 10 + (c - '0'); c = read(); }
            return neg ? -res : res;
        }
        int nextInt() throws IOException { return (int) nextLong(); }
        String next() throws IOException {
            int c = read();
            while (c != -1 && c <= ' ') c = read();
            StringBuilder sb = new StringBuilder();
            while (c > ' ') { sb.append((char) c); c = read(); }
            return sb.toString();
        }
    }
}
```
**Java CP pitfalls:** never `System.out.println` in a loop (use `PrintWriter` + one `flush`); never `Scanner` for big input; shuffle before `Arrays.sort` on primitives; avoid boxed `Integer` in hot loops; use `long` freely.

### E3. Codeforces rating ladder

| Band | Rating | Learn / strengthen | Practice problems rated |
|---|---|---|---|
| Newbie → Pupil | < 1200 | Implementation, simulation, basic math, sorting, brute force | 800–1300 |
| Pupil → Specialist | 1200–1400 | Binary search, two pointers, prefix sums, basic DP, BFS/DFS, bitmasks, GCD/primes | 1200–1500 |
| Specialist → Expert | 1400–1600 | DSU, Dijkstra, more DP, combinatorics, constructive problems, greedy proofs | 1400–1800 |
| Expert → Candidate Master | 1600–1900 | Segment tree, Fenwick, tree/bitmask/digit DP, LCA, hashing, games | 1700–2100 |
| CM → Master | 1900–2100 | Lazy segment tree, DP optimisations, expected value, Euler tour, small-to-large merging | 1900–2300 |
| Master+ | 2100+ | HLD, centroid decomposition, flows, FFT, sqrt decomposition/Mo's, convex hull trick | 2100–2600 |

### E4. CP plan synced with this guide

| After LeetCode phase | Do on CSES (cses.fi/problemset) | Contests |
|---|---|---|
| Phase 2 | Introductory Problems + Sorting and Searching | CF Div. 4 / Div. 3, AtCoder ABC (A–C) |
| Phase 4 | Graph Algorithms (first ~20) | CF Div. 3, ABC |
| Phase 6 | Dynamic Programming + **AtCoder Educational DP Contest (A–Z)** | CF Div. 2, ABC (A–E) |
| Phase 7 | Range Queries, Tree Algorithms, Mathematics, String Algorithms | CF Div. 2 + upsolve D/E |

**CP training rules:**
- Practise at **your rating + 100 to + 300**. Too easy teaches nothing; too hard teaches nothing.
- **Hide tags** in Codeforces settings once you're past Pupil. In contests you won't know the topic.
- **Upsolve after every contest:** at least the first problem you couldn't solve.
- Use **virtual contests** on weeks without a live one.
- After solving, **read the top solutions**: you'll learn cleaner code and alternative ideas.

**Best references:** cp-algorithms.com (every algorithm), USACO Guide (structured progression), the Competitive Programmer's Handbook by Antti Laaksonen (free), and the Codeforces EDU section (segment tree, DSU, binary search courses).

---

## Part F — Schedule, Milestones, Final Checklist

### F1. Weekly schedule (~18 hrs)

| Day | Session |
|---|---|
| Mon | **Learn** the topic: idea, invariant, write the template from scratch, all 🟢 Easy |
| Tue | 🟡 Medium ⭐ problems |
| Wed | 🟡 Medium (rest) + journal |
| Thu | 🔴 Hard (1–2) + **due re-solves** |
| Fri | **Mixed review:** 3 random problems from *earlier* topics (no tags) |
| Sat | **LeetCode weekly contest** + upsolve · CF/AtCoder contest (from month 2) |
| Sun | **LeetCode biweekly** (when scheduled) + weekly review of journal · lighter day |

### F2. Milestones

| End of | You should have |
|---|---|
| Month 1 | Phase 2 topics 1–6 done; journal habit locked in |
| Month 2 | Phase 2 done; LC contests 2/4; first CF contests |
| Month 3 | Phase 3 done; Mediums in ≤ 30 min feel normal |
| Month 4 | Graphs + greedy done; CF Pupil |
| Month 6 | DP done; LC contests 3/4; NeetCode 150 gap-check ≥ 85% |
| Month 7 | Phase 7 done; 10+ mocks; LC **Knight** |
| Month 8 | **Apply to MAANG**; LC moving toward **Guardian**; CF Specialist → Expert |
| Month 12+ | CF Expert → Candidate Master; LC Guardian; Hards routine |

**Expected count by month 8:** ~450–550 LeetCode problems + ~150 CSES/CF. But the number that matters is how many you could **re-solve from scratch today**.

### F3. Template checklist (write each from understanding, test it on a LeetCode problem, tick it off)
- [ ] Prefix sum + hashmap count · 2D prefix · difference array
- [ ] Two pointers (opposite / same direction) · 3Sum dedupe
- [ ] Sliding window: longest / shortest / count / at-most-K
- [ ] Binary search: lower bound · min feasible · max feasible
- [ ] Merge sort with inversion count · Quickselect
- [ ] Monotonic stack (next greater, prev/next smaller) · Monotonic deque
- [ ] Linked list reverse · Floyd cycle start · dummy-node merge
- [ ] Backtracking: subsets / permutations (with duplicates) / grid
- [ ] Tree: DFS returning info · level-order BFS · iterative inorder · LCA · build from traversals
- [ ] BST validate / delete · Heap top-K · K-way merge · Two-heap median
- [ ] Trie · Binary XOR trie
- [ ] BFS (graph + grid + multi-source) · iterative DFS · Kahn topo sort · 3-colour cycle · bipartite
- [ ] Dijkstra · 0-1 BFS · Bellman-Ford (K edges) · Floyd-Warshall
- [ ] DSU · Kruskal · Tarjan bridges
- [ ] Merge intervals · sweep line
- [ ] DP: memo → tabulation → space-optimised · 0/1 & unbounded knapsack · LIS O(n log n) · LCS / edit distance · interval DP · tree DP · rerooting · bitmask DP · digit DP · stock state machine
- [ ] Bit tricks · GCD · modPow · sieve / SPF · nCr mod p
- [ ] Fenwick + coordinate compression · iterative segment tree · lazy segment tree
- [ ] KMP · Z-function · rolling hash
- [ ] Binary lifting LCA
- [ ] LRU Cache · LFU Cache

---

## Final Word

Mastery isn't the number of problems you've *seen*. It's the number you can **solve that you've never seen**. Every part of this guide trains that:

> **Brute force → find the waste → choose a tool *because of an observation* → prove it → code it → reflect → re-solve later.**

Follow the phases in order. Write templates from understanding, not memory. Keep the journal. Re-solve what you failed. Do the contests every week and upsolve them. Do that for a year, and top 1% becomes a side effect of how you practise.

Start with Phase 1 today. 🚀
