# Topic 2: Prefix Sum
### *A range is the difference of two prefixes*

**By the end of this lesson you will:**
- build prefix arrays without off-by-one bugs, using one convention every time;
- see **every "subarray sum" problem as Two Sum over prefix sums** (the big insight of this lesson);
- know what to store in the hashmap (counts, first index or last index) and why;
- use difference arrays, 2D prefix sums and prefix XOR, and know where prefix sums **don't** work.

---

## 1. First principles

### 1.1 The idea
Brute force for "sum of `nums[l..r]`" adds r−l+1 numbers: O(n) per query, O(n·q) for q queries.

Precompute running totals once:
```
nums   =     [ 3,  1,  4,  1,  5 ]
prefix = [ 0,  3,  4,  8,  9, 14 ]        prefix[i] = sum of the FIRST i elements
           ↑ empty prefix
```
Then any range is a **difference of two prefixes**:
```
sum(nums[l..r]) = prefix[r + 1] − prefix[l]

sum(nums[1..3]) = prefix[4] − prefix[1] = 9 − 3 = 6   (1 + 4 + 1 ✓)
```
If you've seen calculus: this is the discrete version of `∫ₐᵇ f = F(b) − F(a)`. Precompute F once, answer every range in O(1).

### 1.2 The one convention to always use
> **`prefix` has length `n + 1`, `prefix[0] = 0`, and `prefix[i]` = sum of the first `i` elements.**
> Then `sum(l..r inclusive) = prefix[r + 1] − prefix[l]`.

The extra 0 at the front means a range starting at index 0 needs no special case. Most prefix-sum bugs come from mixing conventions. Pick this one and never deviate.

### 1.3 Which operations work? (a question senior interviewers ask)
Prefix "differences" need an **inverse** operation:
| Operation | Inverse | Prefix trick works? |
|---|---|---|
| sum | subtraction | ✅ |
| XOR | XOR itself (`a ^ a = 0`) | ✅ (prefix XOR) |
| count of property | subtraction | ✅ (prefix counts) |
| product | division | ⚠️ only without zeros; handle zeros separately |
| **max / min** | **none** | ❌ for arbitrary ranges → sparse table / segment tree (Phase 7) |

**Exception:** if every query is a prefix (always starts at 0) or a suffix, *any* operation works: prefix max, suffix min, and so on. That's exactly what 42 Trapping Rain Water and 238 Product Except Self use.

---

## 2. The big insight: subarray problems are pair problems

A subarray `nums[i..j−1]` corresponds to a **pair of prefixes** `(prefix[i], prefix[j])` with `i < j`:

```
sum(nums[i..j−1]) = prefix[j] − prefix[i]
```

So: *"find subarrays whose sum is k"* ⟺ *"find pairs i < j with `prefix[j] − prefix[i] = k`"* ⟺ for each j, *"how many earlier prefixes equal `prefix[j] − k`?"*

**That's Two Sum (Topic 1), run over the prefix array.** Scan j left to right, keep a hashmap of the prefixes you've seen, and look up the complement.

### What to store depends on what you're asked

| Question | Map stores | Rule |
|---|---|---|
| **Count** subarrays with property | `prefixValue → how many times seen` | add `count[need]` to the answer |
| **Longest** subarray with property | `prefixValue → FIRST index seen` | never overwrite (`putIfAbsent`) |
| **Shortest** subarray with property | `prefixValue → LAST index seen` | always overwrite |
| **Exists** with length ≥ L | `prefixValue → FIRST index` | check `j − first ≥ L` |

And transform the property into an equality on prefixes:
| Property of the subarray | Prefix relation | Look up |
|---|---|---|
| sum = k | `P[j] − P[i] = k` | `P[j] − k` |
| sum divisible by k | `P[j] ≡ P[i] (mod k)` | same remainder |
| equal number of 0s and 1s | map 0 → −1, sum = 0 | same prefix value |
| XOR = k | `X[j] ^ X[i] = k` | `X[j] ^ k` |
| #odd numbers = k | prefix count of odds | `C[j] − k` |

**Always seed the map with the empty prefix:** `count.put(0, 1)` or `firstIndex.put(0, −1)`. Without it you miss every subarray that starts at index 0.

---

## 3. Recognising a prefix-sum problem

**Signals:**
- "subarray sum equals / divisible by / at most…", especially **with negative numbers**
- "number of subarrays such that…"
- many **range queries** on a static array
- "balance", "equal number of X and Y" (treat as +1/−1)
- many **range updates** applied before reading (→ difference array)
- 2D: "sum of a sub-rectangle", "count submatrices"

**When to choose prefix sum over sliding window:** if numbers can be **negative**, or the condition is an **exact** value ("sum = k", "divisible by k"), the window's monotonicity breaks (Topic 4 explains why). Prefix sums don't care about monotonicity.

---

## 4. Worked problems

---

### 4.1 Range Sum Query - Immutable (LC 303)

**Problem.** Many `sumRange(left, right)` queries on a fixed array.

```java
class NumArray {
    private final int[] prefix;                 // prefix[i] = nums[0] + ... + nums[i-1]

    public NumArray(int[] nums) {
        prefix = new int[nums.length + 1];
        for (int i = 0; i < nums.length; i++) prefix[i + 1] = prefix[i] + nums[i];
    }

    public int sumRange(int left, int right) {
        return prefix[right + 1] - prefix[left];
    }
}
```
**Complexity:** O(n) build, O(1) per query.
**Overflow note:** LeetCode's constraints fit `int` here. In general, n × max|value| can exceed 2³¹, so use `long[]` by default and justify `int` when you use it.

---

### 4.2 Find Pivot Index (LC 724)

**Problem.** Index where the sum of the left side equals the sum of the right side.

**Think it through.** `right = total − left − nums[i]`. One pass with a running `left` means you don't even need the array.

```java
public int pivotIndex(int[] nums) {
    int total = 0;
    for (int x : nums) total += x;
    int left = 0;
    for (int i = 0; i < nums.length; i++) {
        if (left == total - left - nums[i]) return i;
        left += nums[i];
    }
    return -1;
}
```

---

### 4.3 Subarray Sum Equals K (LC 560) ⭐ The most important problem in this lesson

**Problem.** Count subarrays whose sum is exactly k. Values can be **negative**.

**Think it through.**
1. Brute force: all (i, j), O(n²) with running sums.
2. Sliding window? **No.** With negatives, extending a window can *decrease* its sum, so "shrink when too big" stops being safe.
3. Subarray ↔ pair of prefixes. For each j: count earlier prefixes equal to `prefix[j] − k`. That's Two Sum with counts.

```java
public int subarraySum(int[] nums, int k) {
    Map<Integer, Integer> seen = new HashMap<>();
    seen.put(0, 1);                                    // empty prefix: subarrays starting at index 0
    int prefix = 0, count = 0;
    for (int x : nums) {
        prefix += x;
        count += seen.getOrDefault(prefix - k, 0);     // earlier prefixes P[i] with P[j] − P[i] = k
        seen.merge(prefix, 1, Integer::sum);           // insert AFTER querying
    }
    return count;
}
```

**Dry run:** `nums = [1, 2, 1, -1, 1]`, `k = 2`
| x | prefix | need = prefix − 2 | seen (before update) | +count | subarray found |
|---|---|---|---|---|---|
| 1 | 1 | −1 | {0:1} | 0 | |
| 2 | 3 | 1 | {0:1, 1:1} | 1 | `[2]` |
| 1 | 4 | 2 | {0:1, 1:1, 3:1} | 0 | |
| −1 | 3 | 1 | {…, 4:1} | 1 | `[2, 1, −1]` |
| 1 | 4 | 2 | {…, 3:2} | 0 | |
**Answer: 2.** Note how the −1 made `[2, 1, −1]` valid again, which a sliding window would have missed.

**Why insert after querying?** With `k = 0`, inserting first means `prefix − 0` always finds the current prefix itself, which counts an *empty* subarray every time.

**Why `seen.put(0, 1)`?** For `nums = [2], k = 2`: prefix = 2, need = 0. Without the empty prefix, the whole-array subarray `[2]` is never counted.

**Complexity:** O(n) time, O(n) space.

---

### 4.4 Subarray Sums Divisible by K (LC 974)

**Problem.** Count subarrays whose sum is divisible by k. Values can be negative.

**Think it through.** `(P[j] − P[i]) % k == 0` ⟺ `P[j] % k == P[i] % k`. So count earlier prefixes with the **same remainder**. Remainders are in `[0, k)`, so use an array instead of a map.

**Java trap:** `-1 % 5 == -1` in Java, not 4. Two equivalent prefixes could get remainders −1 and 4 and never match. Normalise: `((x % k) + k) % k`.

```java
public int subarraysDivByK(int[] nums, int k) {
    int[] countOfRem = new int[k];               // remainders are 0..k-1, so an array beats a HashMap
    countOfRem[0] = 1;                           // empty prefix
    int rem = 0, count = 0;
    for (int x : nums) {
        rem = ((rem + x) % k + k) % k;           // normalise into [0, k)
        count += countOfRem[rem];
        countOfRem[rem]++;
    }
    return count;
}
```

---

### 4.5 Continuous Subarray Sum (LC 523)

**Problem.** Is there a subarray of **length ≥ 2** whose sum is a multiple of k?

**Think it through.** Same remainder trick, but now length matters → store the **first index** of each remainder (earliest gives the longest possible subarray). Seed with remainder 0 at index −1.

```java
public boolean checkSubarraySum(int[] nums, int k) {
    Map<Integer, Integer> firstIndex = new HashMap<>();
    firstIndex.put(0, -1);                           // empty prefix sits just before index 0
    int rem = 0;
    for (int i = 0; i < nums.length; i++) {
        rem = (rem + nums[i]) % k;                   // nums[i] ≥ 0 in this problem, so rem ≥ 0
        Integer j = firstIndex.get(rem);
        if (j == null) firstIndex.put(rem, i);       // keep only the EARLIEST index
        else if (i - j >= 2) return true;
    }
    return false;
}
```
**Classic bug:** updating the index every time (`put` instead of keeping the first one). For `[5, 0, 0, 0], k = 3`, overwriting keeps shrinking the distance, and you never see length ≥ 2.

---

### 4.6 Contiguous Array (LC 525)

**Problem.** Longest subarray with equal numbers of 0s and 1s.

**Think it through.** Turn 0 into −1. "Equal counts" ⟺ "sum = 0" ⟺ two prefixes with the **same value**. Longest → first index.

```java
public int findMaxLength(int[] nums) {
    Map<Integer, Integer> firstIndex = new HashMap<>();
    firstIndex.put(0, -1);
    int balance = 0, best = 0;
    for (int i = 0; i < nums.length; i++) {
        balance += (nums[i] == 1) ? 1 : -1;
        Integer j = firstIndex.putIfAbsent(balance, i);   // returns the existing index, or null if new
        if (j != null) best = Math.max(best, i - j);
    }
    return best;
}
```
**Optimisation worth mentioning:** balance is always in `[−n, n]`, so an `int[2n + 1]` (offset by n) replaces the HashMap. Same idea, 5–10× faster.

---

### 4.7 Range Sum Query 2D - Immutable (LC 304)

**Problem.** Many sub-rectangle sum queries on a fixed matrix.

**Think it through.** `P[r][c]` = sum of the rectangle from (0,0) to (r−1, c−1), again with a padding row and column of zeros. **Inclusion–exclusion:**
```
 ┌───────────┬──────┐
 │     A     │  B   │      sum(D) = P(all) − P(A+B) − P(A+C) + P(A)
 ├───────────┼──────┤               (A was subtracted twice, so add it back)
 │     C     │  D   │
 └───────────┴──────┘
```
```java
class NumMatrix {
    private final int[][] P;                         // P[r][c] = sum of matrix[0..r-1][0..c-1]

    public NumMatrix(int[][] matrix) {
        int R = matrix.length, C = matrix[0].length;
        P = new int[R + 1][C + 1];
        for (int r = 0; r < R; r++)
            for (int c = 0; c < C; c++)
                P[r + 1][c + 1] = matrix[r][c] + P[r][c + 1] + P[r + 1][c] - P[r][c];
    }

    public int sumRegion(int r1, int c1, int r2, int c2) {
        return P[r2 + 1][c2 + 1] - P[r1][c2 + 1] - P[r2 + 1][c1] + P[r1][c1];
    }
}
```

---

### 4.8 Difference Array: Corporate Flight Bookings (LC 1109)

**Problem.** `bookings[i] = [first, last, seats]` adds seats to every flight in `first..last` (1-indexed). Return the totals.

**Think it through.** Doing every update naively is O(n) each. A **difference array** is the *inverse* of a prefix sum: record only where a change **starts** and where it **stops**, then one prefix-sum pass materialises everything.
```
add 10 to [1..2] (0-indexed):   diff = [0, +10, 0, −10, 0]
prefix sum of diff:                    [0,  10, 10,  0, 0]   ✓
```
```java
public int[] corpFlightBookings(int[][] bookings, int n) {
    int[] diff = new int[n + 1];                 // extra slot absorbs the "last + 1" update
    for (int[] b : bookings) {
        diff[b[0] - 1] += b[2];                  // convert 1-indexed first to 0-indexed
        diff[b[1]] -= b[2];                      // (b[1] − 1) + 1
    }
    int[] seats = new int[n];
    int running = 0;
    for (int i = 0; i < n; i++) {
        running += diff[i];
        seats[i] = running;
    }
    return seats;
}
```
**Complexity:** O(n + q) instead of O(n·q). Same idea: 1094 Car Pooling, 370 Range Addition 🔒, 2381 Shifting Letters II.

---

### 4.9 Prefix XOR: XOR Queries of a Subarray (LC 1310)

**Think it through.** XOR is its own inverse: `X[r+1] ^ X[l]` cancels everything before l.
```java
public int[] xorQueries(int[] arr, int[][] queries) {
    int[] px = new int[arr.length + 1];
    for (int i = 0; i < arr.length; i++) px[i + 1] = px[i] ^ arr[i];
    int[] answer = new int[queries.length];
    for (int q = 0; q < queries.length; q++)
        answer[q] = px[queries[q][1] + 1] ^ px[queries[q][0]];
    return answer;
}
```

---

### 4.10 Number of Submatrices That Sum to Target (LC 1074, Hard)

**Problem.** Count sub-rectangles whose sum equals target.

**Think it through: reduce to a problem you've solved.**
- Fix a **top** row and a **bottom** row. Squash the rows between them into one array of column sums.
- Now a sub-rectangle between those rows is just a **subarray** of that 1D array → **LC 560**.
- R²/2 row pairs × O(C) each = O(R²·C).

```java
public int numSubmatrixSumTarget(int[][] matrix, int target) {
    int R = matrix.length, C = matrix[0].length, count = 0;
    for (int top = 0; top < R; top++) {
        int[] colSum = new int[C];                        // column sums over rows top..bottom
        for (int bottom = top; bottom < R; bottom++) {
            for (int c = 0; c < C; c++) colSum[c] += matrix[bottom][c];
            count += subarraySum(colSum, target);         // reuse 4.3 on the compressed rows
        }
    }
    return count;
}
```
**Senior touch:** the cost is O(R²·C). If R > C, transpose first so the squared dimension is the smaller one. Mentioning that unprompted is the kind of thing that separates good from great.

**This "reduce 2D to 1D by fixing two rows" move** reappears in 363 Max Sum of Rectangle No Larger Than K and 85 Maximal Rectangle.

---

## 5. The staff-engineer lens: prefix sums in real systems

- **Monitoring counters.** Prometheus counters are cumulative, i.e. prefix sums. `rate()` over a window is `(counter[t2] − counter[t1]) / (t2 − t1)`: a range query on a prefix array.
- **Summed-area tables** (2D prefix sums) are used in image processing, for example to compute box blurs and the Viola–Jones face detector's features in O(1) per window.
- **Difference arrays** show up as "events" in booking and calendar systems: +1 at check-in, −1 at check-out, sweep to find peak occupancy (Topic 22, sweep line).
- **Analytics** queries like "revenue between day a and day b" are fast because of cumulative columns.

---

## 6. Practice ladder

| # | Problem | Level | What it teaches |
|---|---|---|---|
| 1 | 1480 Running Sum of 1d Array | 🟢 | Build the prefix array |
| 2 | 303 Range Sum Query - Immutable ⭐ | 🟢 | The n+1 convention |
| 3 | 724 Find Pivot Index ⭐ | 🟢 | Left = running, right = total − left − self |
| 4 | 1732 Find the Highest Altitude | 🟢 | Prefix max |
| 5 | 1991 Find the Middle Index in Array | 🟢 | Same as 724 (consolidation) |
| 6 | 560 Subarray Sum Equals K ⭐ | 🟡 | **Two Sum over prefixes** |
| 7 | 930 Binary Subarrays With Sum | 🟡 | Same as 560, also solvable with a window |
| 8 | 1248 Count Number of Nice Subarrays | 🟡 | Prefix of a *property* (odd count) |
| 9 | 974 Subarray Sums Divisible by K ⭐ | 🟡 | Remainder matching + Java negative mod |
| 10 | 523 Continuous Subarray Sum ⭐ | 🟡 | First index + length constraint |
| 11 | 525 Contiguous Array ⭐ | 🟡 | ±1 transform + first index |
| 12 | 304 Range Sum Query 2D ⭐ | 🟡 | Inclusion–exclusion |
| 13 | 1109 Corporate Flight Bookings | 🟡 | Difference array |
| 14 | 1094 Car Pooling | 🟡 | Difference array on time |
| 15 | 1310 XOR Queries of a Subarray | 🟡 | Prefix XOR |
| 16 | 1442 Count Triplets That Can Form Two Arrays of Equal XOR | 🟡 | Prefix XOR + counting indices |
| 17 | 2391 Minimum Amount of Time to Collect Garbage | 🟡 | Prefix sums of travel cost |
| 18 | 1590 Make Sum Divisible by P | 🟡 | Remainder + last index (shortest) |
| 19 | 1074 Number of Submatrices That Sum to Target ⭐ | 🔴 | 2D → 1D reduction |
| 20 | 2302 Count Subarrays With Score Less Than K | 🔴 | Prefix + sliding window combined |

---

## 7. Self-test

<details><summary>1. Why does sliding window fail for "count subarrays with sum = k" when values can be negative?</summary>

A window relies on monotonicity: growing it only increases the sum, shrinking only decreases it. With negatives, adding an element can lower the sum, so a window that was "too big" can become exactly k later. The window would already have discarded starts it needed.
</details>

<details><summary>2. What exactly goes wrong if you forget <code>seen.put(0, 1)</code> in LC 560?</summary>

You never count subarrays that start at index 0, because their "earlier prefix" is the empty prefix (value 0). Example: `[3], k = 3` returns 0 instead of 1.
</details>

<details><summary>3. For "longest subarray with sum = k", do you store the first or last index of each prefix? Why?</summary>

First. The subarray is (i, j]; for a fixed j, the earliest i with the needed prefix maximises j − i. Overwriting would shrink lengths.
</details>

<details><summary>4. In Java, <code>-7 % 3</code> is? How do you fix remainder matching?</summary>

−1. Normalise with `((x % k) + k) % k`, which gives 2, so equivalent prefixes always share a remainder in [0, k).
</details>

<details><summary>5. Can you answer "max of nums[l..r]" with a prefix max array? When can you?</summary>

Not for arbitrary ranges: max has no inverse, so you can't "subtract" the part before l. You can when every query starts at index 0 (a prefix) or ends at n−1 (a suffix). That's why 42 Trapping Rain Water uses prefix-max and suffix-max arrays.
</details>

<details><summary>6. LC 1074 is O(R²·C). How would you improve it for a 10 × 100,000 matrix vs a 100,000 × 10 matrix?</summary>

Make the squared dimension the smaller one. A 10 × 100,000 matrix is already fine: 10² × 100,000 = 10⁷. For 100,000 × 10, transpose first so you iterate row pairs over the dimension of size 10: 10⁷ operations instead of 100,000² × 10 = 10¹¹.
</details>

<details><summary>7. What's the relationship between a prefix sum and a difference array?</summary>

They're inverses. The prefix sum of a difference array gives back the original array; the difference array of a prefix array gives back the original values. Difference arrays turn range *updates* into O(1) point updates; prefix sums turn range *queries* into O(1).
</details>

---

## 8. Interview playbook

> *"Subarray sums with possible negatives, so a sliding window isn't safe: extending can lower the sum. A subarray (i, j] has sum prefix[j] − prefix[i], so I need, for each j, how many earlier prefixes equal prefix[j] − k. That's Two Sum over prefix sums: one pass with a hashmap of prefix counts, seeded with {0: 1} for subarrays that start at index 0. O(n) time and space. I'll query before inserting so k = 0 doesn't count empty subarrays."*

**Next:** [Topic 3: Two Pointers →](03-two-pointers.md)
