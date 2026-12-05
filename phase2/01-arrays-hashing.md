# Topic 1: Arrays & Hashing
### *Turn a search into a lookup*

**By the end of this lesson you will:**
- know what a Java `HashMap` does internally, and therefore when it's fast, when it's slow, and when an `int[]` beats it;
- recognise the **7 hashing patterns** that cover nearly every interview problem in this area;
- solve 10 core problems with full reasoning, and answer the follow-ups a senior interviewer will ask.

---

## 1. First principles: where hashing comes from

Take the most famous interview question, **Two Sum**: find `i < j` with `nums[i] + nums[j] == target`.

The brute force checks every pair:

```
for j in 0..n-1:
    for i in 0..j-1:            ← "is there an earlier i that works with j?"
        if nums[i] + nums[j] == target: ...
```

Look at what the inner loop is really asking: ***"Have I already seen the value `target − nums[j]`?"*** That's a **membership question**, and we're answering it with a linear **search**.

Hashing's whole idea is to replace that search with a **lookup**. Store every value you pass in a structure that answers "have I seen X?" in O(1), and the inner loop disappears: O(n²) → O(n).

> **The reframe you'll use for the rest of your career:** whenever an inner loop is *searching the past* for something specific, ask "can I store the past so this becomes a lookup?"

That reframe is the bridge to Topic 2 as well: "subarray sum equals k" turns into the same question, asked about prefix sums.

---

## 2. How Java's `HashMap` actually works (the part most candidates skip)

You can't reason about performance, or avoid the nastiest bugs, without this model.

### 2.1 The structure
```
table (array of buckets, length is always a power of 2: 16, 32, 64, ...)
 ┌────┬────┬────┬────┬────┬────┬────┬────┐
 │ 0  │ 1  │ 2  │ 3  │ 4  │ 5  │ 6  │ 7  │
 └────┴─┬──┴────┴────┴─┬──┴────┴────┴────┘
        │              │
      (k1,v1)        (k3,v3) → (k4,v4)   ← collision: same bucket, chained
```
1. `key.hashCode()` produces an `int`.
2. Java **spreads** it: `h ^ (h >>> 16)`, so the high bits influence the bucket too.
3. Bucket index = `hash & (table.length − 1)` (a cheap modulo, which works because the length is a power of 2).
4. Inside the bucket, keys are compared with **`equals()`**.

### 2.2 Consequences you must know
| Fact | Why it matters |
|---|---|
| **Load factor 0.75:** when `size > 0.75 × capacity`, the table doubles and every entry is rehashed | One `put` can cost O(n), but *amortised* it's O(1). If you know the size up front, pre-size: `new HashMap<>(2 * n)`. |
| **Collisions chain** in a bucket; since Java 8 a bucket with ≥ 8 entries (in a table of ≥ 64) becomes a red-black tree | Worst case per operation is O(log n) instead of O(n), *if the keys are `Comparable`*. Average case is still O(1). |
| **Keys are boxed** (`Integer`, not `int`) | Each entry is roughly 40–50 bytes plus an `Integer` object. A `HashMap<Integer,Integer>` of 10⁶ entries is tens of MB and much slower than an array. |
| **Iteration order is not insertion order** | Never rely on it. Use `LinkedHashMap` (insertion order) or `TreeMap` (sorted order) when order matters. |
| **`hashCode` and `equals` must agree** | Equal objects must have equal hash codes, or lookups silently fail. |

### 2.3 When an array beats a HashMap
If the key space is **small and dense**, use an array as the hash table. It's faster and the hash function is the identity.

| Keys | Use |
|---|---|
| lowercase letters | `int[26]`, index `c - 'a'` |
| ASCII characters | `int[128]` |
| values in `[0, n]` or `[−m, m]` | `int[n + 1]` / `int[2m + 1]` with an offset |
| remainders mod k | `int[k]` |

As an interviewer, I notice when a candidate reaches for `int[26]` without being told. It signals they think about constant factors.

### 2.4 Bugs that hashing causes (I've seen every one of these in interviews)
```java
// BUG 1: arrays use IDENTITY hashCode/equals, so two equal arrays are different keys
public void arrayKeyBugDemo() {
    Map<int[], Integer> broken = new HashMap<>();
    broken.put(new int[]{1, 2}, 1);
    boolean found = broken.containsKey(new int[]{1, 2});   // false!
    // FIX: use a String (Arrays.toString), a List<Integer>, or encode into a long
    Map<List<Integer>, Integer> fixed = new HashMap<>();
    fixed.put(Arrays.asList(1, 2), 1);
    boolean ok = fixed.containsKey(Arrays.asList(1, 2));   // true
}

// BUG 2: comparing boxed values with == (works for -128..127, silently fails above)
public boolean boxedCompareDemo(Map<String, Integer> a, Map<String, Integer> b, String k) {
    // return a.get(k) == b.get(k);          // WRONG for values > 127
    return Objects.equals(a.get(k), b.get(k)); // RIGHT (also null-safe)
}
```
- **BUG 3, mutable keys:** if you put a `List` into a map and then modify the list, its hash changes and the entry becomes unreachable.
- **BUG 4, modifying a map while iterating it** → `ConcurrentModificationException`. Collect keys first, or use `iterator.remove()`.

### 2.5 The API you should use fluently
```java
public void hashMapIdioms(int[] nums, String[] words) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int x : nums) freq.merge(x, 1, Integer::sum);         // count

    Map<Integer, List<String>> byLength = new HashMap<>();
    for (String w : words)
        byLength.computeIfAbsent(w.length(), k -> new ArrayList<>()).add(w);   // group

    Map<Integer, Integer> firstIndex = new HashMap<>();
    for (int i = 0; i < nums.length; i++) firstIndex.putIfAbsent(nums[i], i); // keep earliest

    Set<Integer> seen = new HashSet<>();
    for (int x : nums) if (!seen.add(x)) { /* x is a duplicate: add() returned false */ }
}
```

---

## 3. Recognising a hashing problem

**Strong signals:**
- "find a pair / complement / partner"
- "duplicate", "unique", "first non-repeating", "appears more than…"
- "group by", "anagram", "isomorphic", "same pattern"
- "count occurrences / frequency"
- need O(1) membership while scanning once
- "O(n) time" required when sorting would be O(n log n)

**Anti-signals (hashing is the wrong tool):**
- you need **order** (closest value, k-th smallest, range queries) → sorting, `TreeMap`, heaps
- the property is about **contiguous** ranges with monotone validity → sliding window
- O(1) extra space required → sorting / two pointers / *index-as-hash* (Pattern 5)

---

## 4. The 7 patterns

| # | Pattern | Core move | Canonical problem |
|---|---|---|---|
| P1 | **Complement lookup** | For each x, look up `need(x)` among previous elements | 1 Two Sum |
| P2 | **Frequency counting** | Count, then compare or query counts | 242 Valid Anagram, 347 Top K |
| P3 | **Canonical key** | Map each item to a key that's equal for "equivalent" items | 49 Group Anagrams |
| P4 | **Set as a structure oracle** | Use O(1) membership to discover structure (starts of runs…) | 128 Longest Consecutive |
| P5 | **Index as hash** | When values fit in `[1, n]`, use the array itself as the table | 41 First Missing Positive |
| P6 | **Left/right precomputation** | Answer at i = f(everything left, everything right) | 238 Product Except Self |
| P7 | **Hash + array design** | Combine structures so every operation is O(1) | 380 RandomizedSet |
| ★ | **Counting without memory** | Cancellation instead of storage | 169 Boyer–Moore |

---

## 5. Worked problems

> Read **Problem** and **Think it through**, then stop and try it yourself. Only then read the code.

---

### 5.1 Two Sum (LC 1) · Pattern P1

**Problem.** Return indices `i ≠ j` with `nums[i] + nums[j] == target`. Exactly one answer exists.

**Think it through.**
- Brute force: all pairs, O(n²).
- For index j, the partner must equal `target − nums[j]`. The question "is it among indices before j?" is a lookup.
- Store `value → index` as you go. Check **before** inserting, so an element can't pair with itself.

```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> indexOf = new HashMap<>();
    for (int j = 0; j < nums.length; j++) {
        Integer i = indexOf.get(target - nums[j]);   // partner seen earlier?
        if (i != null) return new int[]{i, j};
        indexOf.put(nums[j], j);                      // insert AFTER checking
    }
    return new int[0];
}
```
**Complexity:** O(n) time, O(n) space.

**Dry run:** `nums = [3, 2, 4], target = 6`
| j | nums[j] | need | map before | result |
|---|---|---|---|---|
| 0 | 3 | 3 | {} | not found → put 3→0 |
| 1 | 2 | 4 | {3:0} | not found → put 2→1 |
| 2 | 4 | 2 | {3:0, 2:1} | found 2 at 1 → **[1, 2]** |

Note j=0: if we had inserted first, `need = 3` would find index 0 itself → wrong answer `[0,0]`.

**Follow-ups a senior interviewer asks:**
1. *"The array is sorted."* → two pointers, O(1) space (Topic 3, LC 167).
2. *"Return all pairs / count pairs."* → store counts instead of one index (`count += freq[need]`).
3. *"Design a class with `add(x)` and `find(target)`"* (LC 170). → **Ask which operation is hot.** Add-heavy: store counts, find is O(n). Find-heavy: precompute all pair sums on add, O(n) add and O(1) find. Naming that trade-off is a senior signal.
4. *"The data doesn't fit in memory."* → external sort + two pointers, or hash-partition values so that `x` and `target − x` land in the same partition.

---

### 5.2 Contains Duplicate (LC 217) · Pattern P2

**Problem.** Return true if any value appears at least twice.

**Think it through.** Three valid answers, and the senior move is to **name the trade-off**:
| Approach | Time | Extra space | Note |
|---|---|---|---|
| All pairs | O(n²) | O(1) | baseline |
| Sort, compare neighbours | O(n log n) | O(1)* | **mutates the input**, so ask if that's allowed |
| HashSet | O(n) | O(n) | default answer |

```java
public boolean containsDuplicate(int[] nums) {
    Set<Integer> seen = new HashSet<>(2 * nums.length);   // pre-sized: no rehashing
    for (int x : nums)
        if (!seen.add(x)) return true;                    // add() returns false if already present
    return false;
}
```
**Follow-up:** *"duplicates within distance k"* (LC 219). Store the **last index** of each value:
```java
public boolean containsNearbyDuplicate(int[] nums, int k) {
    Map<Integer, Integer> lastIndex = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        Integer prev = lastIndex.put(nums[i], i);         // put() returns the previous value
        if (prev != null && i - prev <= k) return true;
    }
    return false;
}
```
(Bonus: a `HashSet` holding only the last k elements is a *sliding window*; you'll see that in Topic 4.)

---

### 5.3 Valid Anagram (LC 242) · Pattern P2

**Problem.** Are `s` and `t` anagrams (same letters, same counts)? Lowercase English letters.

**Think it through.** Sorting both is O(n log n). Counting is O(n). The key space is 26 letters → `int[26]`, not a HashMap. Increment for `s`, decrement for `t`; all zeros ⇔ anagram.

```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] count = new int[26];
    for (int i = 0; i < s.length(); i++) {
        count[s.charAt(i) - 'a']++;
        count[t.charAt(i) - 'a']--;
    }
    for (int c : count) if (c != 0) return false;
    return true;
}
```
**Follow-up:** *"inputs contain Unicode."* `char` is a UTF-16 unit, and emoji take **two** chars. Count **code points**:
```java
public boolean isAnagramUnicode(String s, String t) {
    Map<Integer, Integer> count = new HashMap<>();
    s.codePoints().forEach(cp -> count.merge(cp, 1, Integer::sum));
    t.codePoints().forEach(cp -> count.merge(cp, -1, Integer::sum));
    for (int c : count.values()) if (c != 0) return false;
    return true;
}
```

---

### 5.4 Group Anagrams (LC 49) · Pattern P3

**Problem.** Group strings that are anagrams of each other.

**Think it through.** "Equivalent items must land in the same bucket" → design a **canonical key**: a value that's identical for all anagrams and different otherwise.

| Key | Cost per word (length k) | Notes |
|---|---|---|
| sorted characters | O(k log k) | simple, fine for short words |
| 26 counts | O(k + 26) | better asymptotically |

**Key-encoding trap:** joining counts as digits without separators is ambiguous. Counts `[1, 11]` and `[11, 1]` both become `"111"`. Either add separators (`"1#11"`), or use **fixed width**. Here each count becomes one `char`, which is unambiguous because every position is exactly one character:

```java
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> groups = new HashMap<>();
    for (String s : strs) {
        char[] count = new char[26];                    // a word of length ≤ 100 has counts ≤ 100, so each fits in a char
        for (int i = 0; i < s.length(); i++) count[s.charAt(i) - 'a']++;
        String key = new String(count);                 // fixed width: 26 chars, unambiguous
        groups.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(groups.values());
}
```
**Complexity:** O(N·k) time for N words of max length k.

**Pattern transfer:** canonical keys solve isomorphic strings (205), word pattern (290), and grouping shifted strings (249 🔒): "normalise, then hash".

---

### 5.5 Top K Frequent Elements (LC 347) · Pattern P2

**Problem.** Return the k most frequent values. Must beat O(n log n).

**Think it through.**
- Count frequencies: O(n).
- Selecting the top k: sorting all distinct values is O(d log d), so we need better.
- **Key observation:** a frequency is an integer in `[1, n]`. Values with bounded integer keys → **bucket sort**: `bucket[f]` = values with frequency f. Walk from high f down.

```java
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int x : nums) freq.merge(x, 1, Integer::sum);

    List<List<Integer>> buckets = new ArrayList<>();          // buckets.get(f) = values seen f times
    for (int f = 0; f <= nums.length; f++) buckets.add(new ArrayList<>());
    for (Map.Entry<Integer, Integer> e : freq.entrySet()) buckets.get(e.getValue()).add(e.getKey());

    int[] result = new int[k];
    int filled = 0;
    for (int f = nums.length; f >= 1 && filled < k; f--)
        for (int x : buckets.get(f)) {
            if (filled == k) break;
            result[filled++] = x;
        }
    return result;
}
```
**Compare the options (say this in an interview):**
| Approach | Time | When I'd pick it |
|---|---|---|
| Bucket sort | O(n) | Batch input, frequencies bounded by n |
| Min-heap of size k | O(n log k) | **Streaming** input, or k ≪ n |
| Quickselect on distinct values | O(n) average | Batch, memory-tight |

**Staff-level follow-up:** *"Top-K over a stream of billions of events, approximately."* → Count-Min Sketch + a size-k heap, or the **Misra–Gries** algorithm, which is exactly Boyer–Moore (5.8) generalised to k counters. Knowing these names is a nice signal for senior roles.

---

### 5.6 Product of Array Except Self (LC 238) · Pattern P6

**Problem.** `answer[i]` = product of all elements except `nums[i]`. O(n), **no division**.

**Think it through.**
- Why not divide total by `nums[i]`? Zeros break it, and it's forbidden.
- `answer[i] = (product of everything LEFT of i) × (product of everything RIGHT of i)`.
- Left products: one forward pass. Right products: one backward pass. Store left in the answer array and fold in right with a running variable → O(1) extra space.

```java
public int[] productExceptSelf(int[] nums) {
    int n = nums.length;
    int[] answer = new int[n];
    answer[0] = 1;
    for (int i = 1; i < n; i++) answer[i] = answer[i - 1] * nums[i - 1];   // product of nums[0..i-1]
    int right = 1;                                                         // product of nums[i+1..n-1]
    for (int i = n - 1; i >= 0; i--) {
        answer[i] *= right;
        right *= nums[i];
    }
    return answer;
}
```
**Dry run:** `[1, 2, 3, 4]` → left pass `[1, 1, 2, 6]` → right pass multiplies by `[24, 12, 4, 1]` → **`[24, 12, 8, 6]`**.

**Pattern P6 generalises:** whenever the answer at i depends on "everything to the left" and "everything to the right", do two passes. You'll see it again in 42 Trapping Rain Water (left max / right max) and 135 Candy.

---

### 5.7 Longest Consecutive Sequence (LC 128) · Pattern P4

**Problem.** Length of the longest run of consecutive integers (in value, not position). O(n).

**Think it through.**
- Sorting gives O(n log n). We need O(n), so use a set for O(1) "does x+1 exist?".
- Naively walking up from every x is O(n²) for a long run (every element re-walks it).
- **Key insight:** only start walking from a number that **begins** a run, i.e. `x − 1` is not in the set.

```java
public int longestConsecutive(int[] nums) {
    Set<Integer> set = new HashSet<>(2 * nums.length);
    for (int x : nums) set.add(x);
    int best = 0;
    for (int x : set) {                          // iterate the SET, not nums (see trap below)
        if (set.contains(x - 1)) continue;       // x isn't the start of a run
        int end = x;
        while (set.contains(end + 1)) end++;
        best = Math.max(best, end - x + 1);
    }
    return best;
}
```
**Why O(n) despite the nested loop (amortised argument):** every number belongs to exactly one run, and a run is walked only once, from its start. Total inner-loop steps ≤ number of distinct values.

**Trap that causes TLE on LeetCode:** iterating `nums` instead of `set`. With input `[0, 0, 0, …, 0, 1, 2, …, 50000]` every duplicate `0` is a "start" and walks the whole run: O(n²). Iterating the set visits each start once.

---

### 5.8 Majority Element (LC 169) · Counting without memory

**Problem.** Return the element appearing more than ⌊n/2⌋ times (guaranteed to exist). Follow-up: O(1) space.

**Think it through.** A HashMap of counts is O(n) space. For O(1) space: **cancellation**. Pair each majority element with a different element and delete both pairs. Since the majority has more than half, it can't be fully cancelled.

**Boyer–Moore voting:** keep a candidate and a counter. Same value → +1, different → −1, counter at 0 → adopt the current value.

```java
public int majorityElement(int[] nums) {
    int candidate = 0, count = 0;
    for (int x : nums) {
        if (count == 0) candidate = x;
        count += (x == candidate) ? 1 : -1;
    }
    return candidate;      // valid because a majority is guaranteed; otherwise verify with a 2nd pass
}
```
**Generalisation (LC 229, > n/3):** at most 2 values can exceed n/3, so keep **2 candidates**, and always verify, because candidates aren't guaranteed to be answers.
```java
public List<Integer> majorityElementII(int[] nums) {
    int c1 = 0, c2 = 1, n1 = 0, n2 = 0;                   // start with two different candidates
    for (int x : nums) {
        if (x == c1) n1++;
        else if (x == c2) n2++;
        else if (n1 == 0) { c1 = x; n1 = 1; }
        else if (n2 == 0) { c2 = x; n2 = 1; }
        else { n1--; n2--; }                              // x cancels one of each candidate
    }
    n1 = 0; n2 = 0;                                       // verification pass
    for (int x : nums) {
        if (x == c1) n1++;
        else if (x == c2) n2++;
    }
    List<Integer> result = new ArrayList<>();
    if (n1 > nums.length / 3) result.add(c1);
    if (n2 > nums.length / 3) result.add(c2);
    return result;
}
```
With k−1 counters you find every element appearing more than n/k times. That's Misra–Gries, used in real stream processing for heavy hitters.

---

### 5.9 First Missing Positive (LC 41, Hard) · Pattern P5

**Problem.** Smallest missing positive integer. O(n) time, **O(1) extra space**.

**Think it through.**
- **Bound the answer first:** with n numbers, at best they're exactly `1..n`, so the answer is n+1. Otherwise some value in `1..n` is missing. **The answer is in `[1, n+1]`** (pigeonhole). Values ≤ 0 or > n are irrelevant.
- We need a "seen" table for `1..n`, but no extra space. **The array has exactly n slots: use it as the table.** Put value v at index v−1 ("cyclic sort").
- Then the first index i with `nums[i] ≠ i+1` reveals the answer.

```java
public int firstMissingPositive(int[] nums) {
    int n = nums.length;
    for (int i = 0; i < n; i++) {
        // keep sending nums[i] to its home slot while it's in range and the slot isn't already correct
        while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
            int v = nums[i];
            nums[i] = nums[v - 1];
            nums[v - 1] = v;
        }
    }
    for (int i = 0; i < n; i++)
        if (nums[i] != i + 1) return i + 1;
    return n + 1;
}
```
**Why it's O(n):** every swap puts at least one value into its final home, where it never moves again. So there are at most n swaps in total across all iterations of the `while`.

**Why the condition is `nums[nums[i]-1] != nums[i]` and not `nums[i] != i+1`:** with duplicates (`[1, 1]`), the second 1 wants slot 0, which already holds a 1. The swap changes nothing, so the loop spins forever. Checking "is the destination already correct?" stops it.

**Same pattern (cyclic sort / index-as-hash):** 448, 442, 268, 287, 645.

---

### 5.10 Insert Delete GetRandom O(1) (LC 380) · Pattern P7 (design)

**Problem.** Support `insert`, `remove` and `getRandom` (uniform), each in average O(1).

**Think it through.** Write each operation's requirement, then choose structures:
| Operation | HashSet alone | ArrayList alone |
|---|---|---|
| insert | O(1) ✓ | O(1) ✓ (append) |
| remove | O(1) ✓ | O(n) ✗ (shift) |
| getRandom | ✗ (no index access) | O(1) ✓ |

Combine: **ArrayList for values + HashMap value → index**. Removing from the middle of a list is O(n), **unless you don't care about order**: overwrite the hole with the last element, then pop the last. O(1).

```java
class RandomizedSet {
    private final List<Integer> values = new ArrayList<>();
    private final Map<Integer, Integer> indexOf = new HashMap<>();
    private final Random rng = new Random();

    public boolean insert(int val) {
        if (indexOf.containsKey(val)) return false;
        indexOf.put(val, values.size());
        values.add(val);
        return true;
    }

    public boolean remove(int val) {
        Integer idx = indexOf.get(val);
        if (idx == null) return false;
        int last = values.get(values.size() - 1);
        values.set(idx, last);                  // move the last value into the hole
        indexOf.put(last, idx);
        values.remove(values.size() - 1);       // remove by INDEX (O(1) at the end)
        indexOf.remove(val);                    // must come AFTER put(last, idx): handles val == last
        return true;
    }

    public int getRandom() {
        return values.get(rng.nextInt(values.size()));
    }
}
```
**The subtle bug:** if you `indexOf.remove(val)` *before* `indexOf.put(last, idx)` and `val` happens to be the last element, you re-insert the value you just deleted. Interviewers love this edge case.

---

## 6. The staff-engineer lens: hashing in real systems

Interviewers at senior levels like candidates who connect algorithms to systems:
- **Hash joins** in databases build a hash table on the smaller table, then probe it with the larger one. That's Two Sum at scale.
- **Deduplication / idempotency keys** in payment systems use a set of seen request IDs. Contains Duplicate, with a TTL.
- **Caches** (Redis, Memcached, the HashMap inside an LRU cache) are hashing plus an eviction policy.
- **Heavy-hitter detection** (top error codes, hottest keys) uses Misra–Gries / Count-Min Sketch, the streaming versions of 5.5 and 5.8.
- **HashDoS:** attackers craft keys that collide to make hash tables O(n) per operation. That's why Java 8 treeifies buckets, and why the CP guide warns about hacked hash maps on Codeforces.

---

## 7. Practice ladder (do in order)

| # | Problem | Level | What it teaches |
|---|---|---|---|
| 1 | 1 Two Sum | 🟢 | Complement lookup, check-before-insert |
| 2 | 217 Contains Duplicate | 🟢 | `Set.add` return value; trade-off discussion |
| 3 | 242 Valid Anagram | 🟢 | `int[26]` beats HashMap |
| 4 | 1512 Number of Good Pairs | 🟢 | Counting pairs incrementally: `res += count[x]++` |
| 5 | 205 Isomorphic Strings | 🟢 | Two-way mapping (why one map isn't enough) |
| 6 | 219 Contains Duplicate II | 🟢 | Last-index map |
| 7 | 448 Find All Numbers Disappeared | 🟢 | Index as hash (mark by negating) |
| 8 | 169 Majority Element | 🟢 | Boyer–Moore cancellation |
| 9 | 49 Group Anagrams ⭐ | 🟡 | Canonical key design |
| 10 | 347 Top K Frequent ⭐ | 🟡 | Bucket sort on frequency |
| 11 | 238 Product Except Self ⭐ | 🟡 | Left/right passes |
| 12 | 128 Longest Consecutive ⭐ | 🟡 | Start-of-run trick + amortised proof |
| 13 | 36 Valid Sudoku | 🟡 | Composite keys (row, col, box) |
| 14 | 380 Insert Delete GetRandom ⭐ | 🟡 | Swap-with-last design |
| 15 | 229 Majority Element II | 🟡 | Generalised voting + verification |
| 16 | 525 Contiguous Array | 🟡 | Bridge to Topic 2 (prefix + first-index map) |
| 17 | 2364 Count Number of Bad Pairs | 🟡 | Transform the key: `nums[i] − i` |
| 18 | 1010 Pairs of Songs With Total Durations Divisible by 60 | 🟡 | Complement in modular arithmetic |
| 19 | 41 First Missing Positive ⭐ | 🔴 | Cyclic sort, bounding the answer |
| 20 | 149 Max Points on a Line | 🔴 | Canonical slope key: reduce by gcd, normalise the sign |

---

## 8. Self-test (answer before opening)

<details><summary>1. In Two Sum, why must you check the map before inserting the current element?</summary>

Otherwise an element can pair with itself: with `target = 6` and `nums[j] = 3`, inserting first makes the lookup of 3 find index j. Checking first only ever matches strictly earlier indices.
</details>

<details><summary>2. A teammate wrote <code>Map&lt;int[], Integer&gt;</code> to count coordinate pairs. Every count is 1. Why?</summary>

Arrays inherit `hashCode`/`equals` from `Object` (identity). Two arrays with the same contents are different keys. Use `List<Integer>`, `Arrays.toString`, or encode `(x, y)` into one `long`: `((long) x << 32) | (y & 0xffffffffL)`.
</details>

<details><summary>3. What's HashMap's worst-case time per operation in Java 8+, and why isn't it O(n)?</summary>

O(log n) when keys are `Comparable`: a bucket holding ≥ 8 entries (table size ≥ 64) is converted to a red-black tree. For non-comparable keys with identical hashes, it can still degrade towards O(n).
</details>

<details><summary>4. Why is bucket sort legal in Top K Frequent but not for sorting arbitrary integers?</summary>

Frequencies are integers bounded by n, so there are at most n+1 buckets. Arbitrary integers have an unbounded (or huge) range, so you'd need too many buckets.
</details>

<details><summary>5. Construct an input where iterating <code>nums</code> (instead of the set) makes Longest Consecutive O(n²).</summary>

n/2 copies of 0 followed by 1, 2, …, n/2. Every copy of 0 is a run start and walks n/2 steps: (n/2)·(n/2) = O(n²).
</details>

<details><summary>6. In First Missing Positive, what does the answer's upper bound let you ignore?</summary>

The answer is in [1, n+1], so values ≤ 0 or > n can never affect it. That's what makes it possible to use the n slots of the array itself as the "seen" table.
</details>

<details><summary>7. Boyer–Moore returns a candidate even when no majority exists. How do you make it safe?</summary>

Run a second pass counting the candidate and check that its count > n/2. Candidates are necessary, not sufficient.
</details>

<details><summary>8. When would you choose sorting over hashing for Contains Duplicate in production?</summary>

When memory is tight (O(1) extra vs O(n)), when the data is already sorted or nearly so, or when you'll need sorted order anyway. The trade-off: sorting mutates the input (or needs a copy), and costs O(n log n).
</details>

---

## 9. Interview playbook: what "excellent" sounds like

> *"Brute force checks all pairs, O(n²). The inner loop is searching earlier elements for one specific value, `target − nums[j]`. That's a membership query, so I'll keep a hash map of value → index as I scan. Each lookup is O(1) on average, so it's O(n) time and O(n) space. I'll check before inserting so an element can't match itself. If the input were sorted I'd use two pointers for O(1) space instead. Want me to code the hash map version?"*

That's 30 seconds, and it shows: the brute force, the **observation**, the technique *chosen because of it*, complexity, an edge case, and an alternative with its trade-off. That's the bar.

**Next:** [Topic 2: Prefix Sum →](02-prefix-sum.md)
