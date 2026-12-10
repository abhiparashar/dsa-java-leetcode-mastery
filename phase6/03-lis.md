# Topic 3: Subsequence DP (the LIS family)
*Pick some items, keep their order, make them climb.*

**Before you start:** read [00 DP From Zero](00-dp-from-zero.md). Quick reminder: memoization (top-down) is recursion plus a cache; tabulation (bottom-up) is loops filling a table. Both answer the same question: "what is the best answer for this smaller piece?" You should also be comfortable with plain binary search (Phase 1/2).

**Spot it first:** [Spotting DP → LIS card](pattern-recognition.md#spot-it-cards).

**By the end of this lesson you will:**
- Know the difference between a subsequence and a subarray, without hesitation.
- Solve Longest Increasing Subsequence (LIS) in O(n²) with `dp[i] = LIS ending at i`.
- Solve LIS in O(n log n) with the `tails` array, and explain what `tails` *means*, why it stays sorted, and why it is not itself an LIS.
- Rebuild an actual LIS, not just its length.
- Switch between strictly increasing and non-decreasing by changing one `<` to `<=`.
- Recognise LIS hiding inside counting, divisibility, 2D nesting, and mountain problems.

---

## 1. The idea in everyday words

**Subarray vs subsequence.** Take the word `CHOCOLATE`.
- A **subarray** (also called a substring for text) is a *contiguous* block: `COLA` is a subarray. No gaps allowed.
- A **subsequence** is what is left after you *cross out* some letters, without reordering the rest: `CHOLE` (cross out C, O, A, T... keep C,H,O,L,E in order) is a subsequence. Gaps are allowed. Order is not negotiable.

Every subarray is a subsequence. Most subsequences are not subarrays.

An array of `n` items has about n²/2 subarrays but **2ⁿ** subsequences (each item: keep or cross out). That "2ⁿ" is why brute force dies fast, and why we need DP.

**The analogy: a staircase of books.** You walk along a shelf of books of different heights. You may pick up books as you pass (you cannot walk back). You want to build the tallest staircase where every new book is strictly taller than the last one you took. How many steps can your staircase have?

That is the **Longest Increasing Subsequence (LIS)**.

The key thought: when you stand at a book and decide to make it the *top step*, all you need to know is "what is the best staircase I could have built that ends with a shorter book somewhere behind me?" That is a smaller version of the same question. That is DP.

```mermaid
flowchart LR
    A[10] --> B[9]
    B --> C[2]
    C --> D[5]
    D --> E[3]
    E --> F[7]
    F --> G[101]
    G --> H[18]
    C -.keep.-> E
    E -.keep.-> F
    F -.keep.-> H
```

In `[10, 9, 2, 5, 3, 7, 101, 18]` one LIS is `2, 3, 7, 18` (length 4). Another is `2, 5, 7, 101`.

---

## 2. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| Subarray | Contiguous subarray | A block with no gaps | `[5,3,7]` in `[2,5,3,7]` |
| Subsequence | Subsequence | Keep some items, same order, gaps allowed | `[2,3,7]` in `[2,5,3,7]` |
| LIS | Longest Increasing Subsequence | Longest subsequence where each item is bigger than the previous | `[2,3,7,18]` |
| Strictly increasing | — | Each next item `>` previous | `1,2,5` yes, `1,2,2` no |
| Non-decreasing | — | Each next item `>=` previous | `1,2,2` yes |
| `tails` | Patience-sorting tails array | `tails[k]` = smallest tail of any increasing subsequence of length `k+1` seen so far | `[2,3,7,18]` |
| Lower bound | First index with value `>= x` | Used for strictly increasing LIS | lower bound of 5 in `[2,5,9]` is 1 |
| Upper bound | First index with value `> x` | Used for non-decreasing LIS | upper bound of 5 in `[2,5,9]` is 2 |
| Parent pointer | Back-link array | `parent[i]` = index of the item before `i` in the best chain | used to rebuild the answer |
| Patience sorting | A card game sorting method | Deal cards onto piles; number of piles = LIS length | the O(n log n) algorithm |

---

## 3. How to recognise an LIS-family problem

**Strong signals**
- "Subsequence" + "increasing" / "longest chain" / "nested" / "each one fits inside the next".
- You may **skip** items but **must keep order** (or you are allowed to sort first, then the order becomes fixed).
- A pairwise rule "`a` can come before `b` if ..." that is transitive (if a→b and b→c then a→c): divides, smaller in both dimensions, ends before the next starts.
- "Minimum number to remove so the rest is sorted / a mountain" = `n - longest thing you can keep`.
- n up to 2500: O(n²) LIS is fine. n up to 10⁵ or 2·10⁵: you need O(n log n).

**Anti-signals**
- "Subarray" or "contiguous": that is Kadane / sliding window (Topic 1 / Phase 2), not LIS.
- Two sequences compared against each other (LCS, edit distance): that is [Topic 5: Two-Sequence DP], different state.
- You may reorder freely and the rule is not about order: often just sorting + greedy.

---

## 4. Pattern / template table

| Pattern | State | Transition | Time | Used in |
|---|---|---|---|---|
| L1. LIS ending here | `dp[i]` = LIS ending at `i` | `dp[i] = 1 + max(dp[j])` over `j < i`, `a[j] < a[i]` | O(n²) | 300, 1671 |
| L2. Patience / tails | `tails[k]` = smallest tail of length `k+1` | lower bound, replace or append | O(n log n) | 300, 354, CSES |
| L3. LIS + count | `len[i]`, `cnt[i]` | longer → reset count; equal → add count | O(n²) | 673 |
| L4. Sort, then LIS on a chain rule | sort so the rule only looks backward | L1 with any rule | O(n²) | 368 |
| L5. 2D nesting | sort by one key, LIS on the other | sort trick + L2 | O(n log n) | 354 |
| L6. Both directions | LIS from left, LIS from right | combine at each peak | O(n²) or O(n log n) | 1671 |
| L7. Rebuild the sequence | `parent[i]` | follow links from the best end | +O(n) | 300 reconstruction, 368 |

---

## Worked problems

### W1. Longest Increasing Subsequence (LC 300), the O(n²) way · Pattern L1

**Problem.** Given `nums`, return the length of the longest strictly increasing subsequence.
`[10,9,2,5,3,7,101,18]` → 4. `[0,1,0,3,2,3]` → 4. `[7,7,7,7,7,7,7]` → 1.

**Think it through (the DP Recipe).**

1. **Brute-force recursion.** Walk left to right. At each index, either skip it or take it (only if it is bigger than the last one taken). We must remember the last taken index: state `(i, prevIndex)`.
2. **State.** The brute force has two numbers in its state. We can do better: if I know *which index the subsequence ends at*, I know everything I need to extend it. So the state is just `i`.
3. **Meaning sentence.** **`dp[i]` = the length of the longest strictly increasing subsequence that ends exactly at index `i` (it must use `nums[i]` as its last item).**
4. **Transition.** "What is the last decision?" The item just before `nums[i]` is some `nums[j]` with `j < i` and `nums[j] < nums[i]`. Try them all: `dp[i] = 1 + max(dp[j])`. If no such `j` exists, `dp[i] = 1` (just `nums[i]` alone).
5. **Base cases.** Every `dp[i]` starts at 1.
6. **Order.** `dp[i]` needs only smaller `j`, so fill left to right.
7. **Answer.** The LIS can end anywhere, so the answer is `max(dp[i])` over all `i`, **not** `dp[n-1]`.
8. **Complexity.** n states × O(n) per transition = O(n²) time, O(n) space.

Why does "ends exactly at `i`" matter? Because to extend a subsequence with `nums[i]`, you must know its *last value*. "Best LIS in the prefix `0..i`" does not tell you the last value, so it cannot be extended safely.

**Step 1: brute-force recursion (exponential).**

```java
public int lengthOfLISBrute(int[] nums) {
    // start at index 0 with nothing taken yet (-1 means "no previous item")
    return tryFrom(nums, 0, -1);
}

private int tryFrom(int[] nums, int i, int prevIndex) {
    // walked past the end: nothing more to add
    if (i == nums.length) {
        return 0;
    }
    // option 1: cross out nums[i]
    int skip = tryFrom(nums, i + 1, prevIndex);
    int take = 0;
    // option 2: keep nums[i], allowed only if it is bigger than the last kept item
    if (prevIndex == -1 || nums[i] > nums[prevIndex]) {
        take = 1 + tryFrom(nums, i + 1, i);
    }
    // the better of the two choices
    return Math.max(skip, take);
}
```

We use `-1` as the "nothing taken yet" sentinel because it can never be a real index. Using a value sentinel like `Integer.MIN_VALUE` would break if the array contained `Integer.MIN_VALUE`.

**Step 2: memoization (top-down) with the better state.**

```java
private int[] memo;

public int lengthOfLISMemo(int[] nums) {
    int n = nums.length;
    // memo[i] = LIS ending at i, or -1 if not computed yet
    memo = new int[n];
    // -1 is safe as "unknown" because every real answer is at least 1
    Arrays.fill(memo, -1);
    int best = 0;
    // the LIS may end at any index, so try them all
    for (int i = 0; i < n; i++) {
        best = Math.max(best, endingAt(nums, i));
    }
    return best;
}

private int endingAt(int[] nums, int i) {
    // already solved: reuse it
    if (memo[i] != -1) {
        return memo[i];
    }
    // nums[i] alone is a subsequence of length 1
    int best = 1;
    // try every earlier item that could sit right before nums[i]
    for (int j = 0; j < i; j++) {
        if (nums[j] < nums[i]) {
            best = Math.max(best, endingAt(nums, j) + 1);
        }
    }
    memo[i] = best;
    return best;
}
```

**Step 3: tabulation (bottom-up).**

```java
public int lengthOfLISTable(int[] nums) {
    int n = nums.length;
    // dp[i] = length of the longest increasing subsequence ending exactly at i
    int[] dp = new int[n];
    int answer = 0;
    for (int i = 0; i < n; i++) {
        // base case: nums[i] by itself
        dp[i] = 1;
        // look at every earlier index j
        for (int j = 0; j < i; j++) {
            // nums[i] can extend the chain ending at j only if it is strictly bigger
            if (nums[j] < nums[i]) {
                dp[i] = Math.max(dp[i], dp[j] + 1);
            }
        }
        // the answer is the best ending anywhere, not just at the last index
        answer = Math.max(answer, dp[i]);
    }
    return answer;
}
```

**Step 4: space optimisation?** Not here. `dp[i]` may look at *any* earlier `dp[j]`, so all of them stay alive. The real speed-up is a different idea: the `tails` array in W2.

**Dry run** on `[10, 9, 2, 5, 3, 7, 101, 18]` (output of the program):

| i | nums[i] | earlier j with nums[j] < nums[i] | dp[i] |
|---|---|---|---|
| 0 | 10 | none | 1 |
| 1 | 9 | none | 1 |
| 2 | 2 | none | 1 |
| 3 | 5 | j=2 (2) | 2 |
| 4 | 3 | j=2 (2) | 2 |
| 5 | 7 | j=2,3,4 | 3 |
| 6 | 101 | j=0..5 | 4 |
| 7 | 18 | j=0..5 | 4 |

Answer = max = **4**.

**Complexity.** O(n²) time, O(n) space. The brute force is O(2ⁿ).

**The trap.** Returning `dp[n-1]`. For `[1, 2, 3, 0]`, `dp[3] = 1` but the answer is 3. Always take the max over all `i`.

**Follow-ups a senior interviewer asks.**
- "n is 10⁵, does this pass?" No, 10¹⁰ operations. Go to W2.
- "Non-decreasing instead?" Change `nums[j] < nums[i]` to `nums[j] <= nums[i]`.
- "Return the actual subsequence." Add `parent[i] = j` whenever `dp[i]` improves (see W3).

---

### W2. Longest Increasing Subsequence (LC 300), the O(n log n) way · Pattern L2

**Problem.** Same as W1, but n can be large.

**Think it through.** In W1 we asked, for each `i`, "which earlier chains can I extend?" and scanned all of them. That scan is the slow part. Patience sorting asks a different, smarter question:

> For each possible length, what is the *best* place to be?

A chain of length 3 ending in 7 is **better** than a chain of length 3 ending in 101: anything that can extend the 101-chain can also extend the 7-chain, but not the other way round. So for each length we only need to remember **the smallest tail**.

**Meaning sentence.** **`tails[k]` = the smallest possible last value of a strictly increasing subsequence of length `k+1`, among all items seen so far.** (`k+1` because Java arrays start at 0: `tails[0]` is about length 1.)

**Why `tails` is always sorted (strictly increasing).** Take a best chain of length `k+2` ending at `tails[k+1]`. Drop its last item: you get a chain of length `k+1` whose last value is *smaller* than `tails[k+1]`. So the smallest tail for length `k+1` is smaller still: `tails[k] < tails[k+1]`. Sorted, always. That is what lets us binary search.

**What to do with a new item `x`.**
- Find the first position `k` where `tails[k] >= x` (the **lower bound** of `x`).
- If no such position exists, `x` is bigger than every tail: it extends the longest chain. **Append**, length grows by 1.
- Otherwise, `x` can end a chain of length `k+1` (put it after the chain of length `k`, whose tail `tails[k-1] < x`). And `x <= tails[k]`, so `x` is an equal-or-better tail. **Replace** `tails[k] = x`.

The answer is the number of entries in `tails`.

```mermaid
flowchart TD
    A[read x] --> B[lower bound: first k with tails k >= x]
    B --> C{k == size?}
    C -->|yes| D[append x, size++]
    C -->|no| E[tails k = x, a smaller tail for length k+1]
    D --> F[next x]
    E --> F
```

**Binary search by hand, with invariants.** We search the range `[lo, hi)` (hi is *exclusive*).
- Invariant 1: every index `< lo` has `tails[index] < x` (definitely not the answer).
- Invariant 2: every index `>= hi` has `tails[index] >= x` (the answer is at or before `hi`).
- Start: `lo = 0`, `hi = size`. Both invariants hold trivially (nothing below 0, nothing checked at or above `size`; we treat "past the end" as `>= x`).
- Each step looks at `mid`. If `tails[mid] < x`, everything up to `mid` is too small: `lo = mid + 1`. Else `mid` might be the answer: `hi = mid` (not `mid - 1`, we must not throw it away).
- The loop ends when `lo == hi`. By the invariants, that index is the first one with `tails[index] >= x`. If it equals `size`, nothing qualified.

`mid = lo + (hi - lo) / 2` instead of `(lo + hi) / 2` avoids `int` overflow when indices are huge. Here it never overflows, but it is a good habit.

```java
public int lengthOfLIS(int[] nums) {
    // tails[k] = smallest tail of an increasing subsequence of length k+1
    int[] tails = new int[nums.length];
    // how many entries of tails are in use (= current LIS length)
    int size = 0;
    for (int x : nums) {
        // search the half-open range [lo, hi) for the first tails[k] >= x
        int lo = 0;
        int hi = size;
        while (lo < hi) {
            // middle index, written to avoid overflow
            int mid = lo + (hi - lo) / 2;
            if (tails[mid] < x) {
                // tails[mid] is too small, the answer is to the right of mid
                lo = mid + 1;
            } else {
                // tails[mid] >= x, mid could be the answer, keep it in range
                hi = mid;
            }
        }
        // lo is the first position with tails[lo] >= x (or size if none)
        // either replace a bigger tail with x, or write x just past the end
        tails[lo] = x;
        // writing past the end means we found a longer subsequence
        if (lo == size) {
            size++;
        }
    }
    return size;
}
```

**Dry run** on `[10, 9, 2, 5, 3, 7, 101, 18]` (traced output):

| x | lower bound k | action | tails after |
|---|---|---|---|
| 10 | 0 | append | [10] |
| 9 | 0 | replace 10 | [9] |
| 2 | 0 | replace 9 | [2] |
| 5 | 1 | append | [2, 5] |
| 3 | 1 | replace 5 | [2, 3] |
| 7 | 2 | append | [2, 3, 7] |
| 101 | 3 | append | [2, 3, 7, 101] |
| 18 | 3 | replace 101 | [2, 3, 7, 18] |

Size = **4**.

**`tails` is NOT an LIS.** Here it happens to be one, which fools people. Try `[3, 4, 5, 1]`:

| x | tails after |
|---|---|
| 3 | [3] |
| 4 | [3, 4] |
| 5 | [3, 4, 5] |
| 1 | [1, 4, 5] |

`tails = [1, 4, 5]`, but `1` comes *after* `5` in the input, so `1, 4, 5` is not a subsequence at all. The *length* (3) is right; the *contents* are a mix of different chains. Each slot answers its own question ("best tail for this length"), and the slots do not have to belong to the same chain. To get a real LIS, see W3.

**Strictly increasing vs non-decreasing.** One character changes.

| Want | Search for | Condition to move right | Example `[7,7,7,7]` |
|---|---|---|---|
| Strictly increasing (`<`) | lower bound: first `tails[k] >= x` | `tails[mid] < x` | 1 |
| Non-decreasing (`<=`) | upper bound: first `tails[k] > x` | `tails[mid] <= x` | 4 |

Why? With strict, an equal value cannot extend a chain, so it must *replace* the equal tail (lower bound lands on it). With non-decreasing, an equal value *can* extend, so we search past all equal tails (upper bound).

```java
public int lengthOfNonDecreasing(int[] nums) {
    // tails[k] = smallest tail of a non-decreasing subsequence of length k+1
    int[] tails = new int[nums.length];
    int size = 0;
    for (int x : nums) {
        int lo = 0;
        int hi = size;
        // find the first tails[k] > x (upper bound)
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            // the only change from the strict version: <= instead of <
            if (tails[mid] <= x) {
                lo = mid + 1;
            } else {
                hi = mid;
            }
        }
        tails[lo] = x;
        if (lo == size) {
            size++;
        }
    }
    return size;
}
```

Verified: `[7,7,7,7]` → 4, `[1,3,3,2,3]` → 4 (`1,3,3,3`).

**Complexity.** n items × O(log n) binary search = O(n log n) time, O(n) space.

**The trap.** Using `<=` in the strict version (or `<` in the non-decreasing one). On `[7,7,7]` the wrong strict version returns 3. Second trap: thinking `tails` holds the answer sequence.

**Follow-ups a senior interviewer asks.**
- "Prove `tails` stays sorted." The drop-the-last-item argument above.
- "Why replace instead of skipping?" A smaller tail for the same length can only help future items.
- "Why is this called patience sorting?" Deal cards left to right onto piles; put each card on the leftmost pile whose top is `>=` it, or start a new pile. Pile tops are exactly `tails`. Number of piles = LIS length.

---

### W3. Rebuilding an actual LIS · Pattern L7

**Problem.** Return one longest strictly increasing subsequence (not just its length), in O(n log n).

**Think it through.** `tails` stores values, which lose the "who came before me" link. Fix: store **indices** in `tailIndex`, and when item `i` lands at position `k`, remember its predecessor: the item currently ending the chain of length `k`, which is `tailIndex[k-1]`. At the end, start from `tailIndex[size-1]` and walk the `parent` links backward.

Why is the parent link safe even though `tailIndex[k-1]` may change later? Because `parent[i]` is copied *at the moment* `i` arrived, and that item really did come earlier with a smaller value. Later replacements do not rewrite old links.

**Meaning sentence.** **`parent[i]` = the index of the item right before `nums[i]` in the best chain that ends at `i` (or `-1` if `nums[i]` starts the chain).**

```java
public List<Integer> findLIS(int[] nums) {
    int n = nums.length;
    // tailIndex[k] = index in nums of the smallest tail of a chain of length k+1
    int[] tailIndex = new int[n];
    // parent[i] = index of the item before nums[i] in its chain, -1 if none
    int[] parent = new int[n];
    int size = 0;
    for (int i = 0; i < n; i++) {
        int lo = 0;
        int hi = size;
        // lower bound, but comparing the values the stored indices point to
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (nums[tailIndex[mid]] < nums[i]) {
                lo = mid + 1;
            } else {
                hi = mid;
            }
        }
        // nums[i] extends the chain of length lo, whose last item is tailIndex[lo - 1]
        if (lo > 0) {
            parent[i] = tailIndex[lo - 1];
        } else {
            // it starts a new chain of length 1
            parent[i] = -1;
        }
        tailIndex[lo] = i;
        if (lo == size) {
            size++;
        }
    }
    // LinkedList so we can add to the front cheaply while walking backward
    LinkedList<Integer> result = new LinkedList<>();
    if (size == 0) {
        return result;
    }
    // the last item of a longest chain
    int cur = tailIndex[size - 1];
    // follow the parent links back to the start
    while (cur != -1) {
        result.addFirst(nums[cur]);
        cur = parent[cur];
    }
    return result;
}
```

(Needs `import java.util.*;`.)

**Dry run** (program output): `[10,9,2,5,3,7,101,18]` → `[2, 3, 7, 18]`. `[0,1,0,3,2,3]` → `[0, 1, 2, 3]`. `[3,4,5,1]` → `[3, 4, 5]` (a real subsequence, unlike `tails`).

**Complexity.** O(n log n) time, O(n) space.

**The trap.** Rebuilding from `tails` values directly, or storing `parent` as values instead of indices (breaks with duplicates).

**Follow-ups.** "Lexicographically smallest LIS?" Harder: needs extra tie-breaking; a common approach builds from the right with LIS-starting-at-`i`. "Rebuild with the O(n²) DP?" Store `parent[i] = j` when `dp[j] + 1` beats `dp[i]`; start from the `i` with the max `dp[i]`.

---

### W4. Number of Longest Increasing Subsequence (LC 673) · Pattern L3

**Problem.** Return how many longest strictly increasing subsequences exist (different index sets count separately).
`[1,3,5,4,7]` → 2 (`1,3,5,7` and `1,3,4,7`). `[2,2,2,2,2]` → 5.

**Think it through.**
1. **Brute force.** List every subsequence, keep the increasing ones, count those of max length. O(2ⁿ · n).
2. **State.** Same as W1 (index where the chain ends), but now we need *two* facts per index.
3. **Meaning sentences.** **`len[i]` = length of the LIS ending exactly at `i`. `cnt[i]` = how many increasing subsequences of length `len[i]` end exactly at `i`.**
4. **Transition.** For each `j < i` with `nums[j] < nums[i]`:
   - `len[j] + 1 > len[i]`: found a strictly longer way. Take the new length, **reset** `cnt[i] = cnt[j]`.
   - `len[j] + 1 == len[i]`: another way of the same best length. **Add** `cnt[i] += cnt[j]`.
5. **Base.** `len[i] = 1`, `cnt[i] = 1` (just `nums[i]`).
6. **Order.** Left to right.
7. **Answer.** Sum `cnt[i]` over all `i` with `len[i]` equal to the global max length.
8. **Complexity.** n states × O(n) = O(n²).

**Memoization (top-down).**

```java
private int[] lenMemo;
private int[] cntMemo;

public int findNumberOfLISMemo(int[] nums) {
    int n = nums.length;
    // lenMemo[i] == 0 means "not computed": real lengths are at least 1
    lenMemo = new int[n];
    cntMemo = new int[n];
    int bestLen = 0;
    int total = 0;
    for (int i = 0; i < n; i++) {
        solveEnding(nums, i);
        // a new longer best: forget old counts
        if (lenMemo[i] > bestLen) {
            bestLen = lenMemo[i];
            total = cntMemo[i];
        } else if (lenMemo[i] == bestLen) {
            // another ending point with the same best length
            total += cntMemo[i];
        }
    }
    return total;
}

private void solveEnding(int[] nums, int i) {
    if (lenMemo[i] != 0) {
        return;
    }
    int bestLen = 1;
    int ways = 1;
    for (int j = 0; j < i; j++) {
        if (nums[j] < nums[i]) {
            solveEnding(nums, j);
            if (lenMemo[j] + 1 > bestLen) {
                // strictly longer: the old ways no longer count
                bestLen = lenMemo[j] + 1;
                ways = cntMemo[j];
            } else if (lenMemo[j] + 1 == bestLen) {
                // same length: these are extra ways
                ways += cntMemo[j];
            }
        }
    }
    lenMemo[i] = bestLen;
    cntMemo[i] = ways;
}
```

**Tabulation (bottom-up).**

```java
public int findNumberOfLIS(int[] nums) {
    int n = nums.length;
    // len[i] = LIS length ending exactly at i
    int[] len = new int[n];
    // cnt[i] = number of LIS of length len[i] ending exactly at i
    int[] cnt = new int[n];
    int bestLen = 0;
    int total = 0;
    for (int i = 0; i < n; i++) {
        len[i] = 1;
        cnt[i] = 1;
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                if (len[j] + 1 > len[i]) {
                    // longer chain found through j: reset the count
                    len[i] = len[j] + 1;
                    cnt[i] = cnt[j];
                } else if (len[j] + 1 == len[i]) {
                    // tie: every chain ending at j gives one more chain ending at i
                    cnt[i] += cnt[j];
                }
            }
        }
        // keep a running total of counts at the best length
        if (len[i] > bestLen) {
            bestLen = len[i];
            total = cnt[i];
        } else if (len[i] == bestLen) {
            total += cnt[i];
        }
    }
    return total;
}
```

LeetCode guarantees the answer fits in a 32-bit `int`, so `int` is fine here. In a variant without that promise, switch `cnt` to `long` (counts can double at each step).

**Dry run** on `[1, 3, 5, 4, 7]` (program output):

| i | nums[i] | len[i] | cnt[i] | why |
|---|---|---|---|---|
| 0 | 1 | 1 | 1 | alone |
| 1 | 3 | 2 | 1 | after 1 |
| 2 | 5 | 3 | 1 | after 3 |
| 3 | 4 | 3 | 1 | after 3 (5 is bigger, skip) |
| 4 | 7 | 4 | 2 | j=2 gives 4 (reset to 1), j=3 ties (add 1) |

Best length 4, total = **2**.

**Complexity.** O(n²) time, O(n) space. (An O(n log n) version exists using a Fenwick tree / segment tree over values storing (length, count) pairs. Mention it; do not code it unless asked.)

**The trap.** Adding counts when you found a *longer* chain instead of resetting. Second trap: summing `cnt[i]` for all `i` instead of only those at the max length.

**Follow-ups.** "Can the tails trick count?" Not directly: replacing a tail throws away how many chains it ended. "n = 10⁵?" Fenwick tree over compressed values, each node storing the best (len, count).

---

### W5. Largest Divisible Subset (LC 368) · Pattern L4 + L7

**Problem.** Distinct positive integers. Return the largest subset where every pair `(a, b)` has `a % b == 0` or `b % a == 0`. `[1,2,3]` → `[1,2]` (or `[1,3]`). `[1,2,4,8]` → `[1,2,4,8]`.

**Think it through.** A "subset" has no order, which looks un-LIS-like. Trick: **sort** first. In a sorted valid subset, each item divides the next: `a | b | c`. And divisibility is **transitive**: if `a | b` and `b | c` then `a | c`. So we only need to check **neighbours** in the chain, exactly like LIS checks `nums[j] < nums[i]`.

1. **Brute force.** Try all 2ⁿ subsets, check all pairs.
2. **State.** Index of the largest (last) element of the chain, after sorting.
3. **Meaning sentence.** **`dp[i]` = size of the largest divisible chain whose largest element is `nums[i]` (after sorting).**
4. **Transition.** `dp[i] = 1 + max(dp[j])` over `j < i` with `nums[i] % nums[j] == 0`. Save `parent[i] = j` for the best `j`.
5. **Base.** `dp[i] = 1`, `parent[i] = -1`.
6. **Order.** Left to right over the sorted array.
7. **Answer.** Index `bestEnd` with max `dp`; rebuild via `parent`.
8. **Complexity.** O(n²) + O(n log n) sort.

```java
public List<Integer> largestDivisibleSubset(int[] nums) {
    int n = nums.length;
    // after sorting, a valid subset is a chain where each item divides the next
    Arrays.sort(nums);
    // dp[i] = size of the largest divisible chain ending with nums[i]
    int[] dp = new int[n];
    // parent[i] = index of the previous item in that chain, -1 if none
    int[] parent = new int[n];
    int bestEnd = 0;
    for (int i = 0; i < n; i++) {
        dp[i] = 1;
        parent[i] = -1;
        for (int j = 0; j < i; j++) {
            // nums[j] <= nums[i] (sorted), so only nums[i] % nums[j] matters
            if (nums[i] % nums[j] == 0 && dp[j] + 1 > dp[i]) {
                dp[i] = dp[j] + 1;
                parent[i] = j;
            }
        }
        if (dp[i] > dp[bestEnd]) {
            bestEnd = i;
        }
    }
    // walk back from the best end and put items at the front
    LinkedList<Integer> result = new LinkedList<>();
    int cur = bestEnd;
    while (cur != -1) {
        result.addFirst(nums[cur]);
        cur = parent[cur];
    }
    return result;
}
```

**Dry run** on `[1, 2, 4, 8]`:

| i | nums[i] | dp[i] | parent[i] |
|---|---|---|---|
| 0 | 1 | 1 | -1 |
| 1 | 2 | 2 | 0 |
| 2 | 4 | 3 | 1 |
| 3 | 8 | 4 | 2 |

bestEnd = 3 → 8 → 4 → 2 → 1 → result `[1, 2, 4, 8]`. On `[1,2,3]`: dp = `[1,2,2]`, bestEnd = 1 → `[1, 2]`.

**Complexity.** O(n²) time, O(n) space.

**The trap.** Forgetting to sort (then you would need to check every pair, not just neighbours). Also: this trick only works because divisibility is transitive. "Every pair sums to an even number" is a different story.

**Follow-ups.** "Why can't you use the tails trick?" Divisibility is not a total order: there is no single "smallest tail" that dominates. 4 and 6 are both length-3 tails (`1,2,4` and `1,2,6`) and neither is better than the other.

---

### W6. Russian Doll Envelopes (LC 354, Hard) · Pattern L5

**Problem.** `envelopes[i] = [w, h]`. One envelope fits inside another if **both** width and height are strictly smaller. Max number you can nest? `[[5,4],[6,4],[6,7],[2,3]]` → 3 (`[2,3] → [5,4] → [6,7]`). `[[1,1],[1,1],[1,1]]` → 1. n up to 10⁵, so O(n²) is too slow.

**Think it through.** Two dimensions. Remove one by sorting: sort by width ascending. Now any nesting chain goes left to right, and we just need an LIS on heights.

**But equal widths break it.** `[6,4]` and `[6,7]` have the same width, so neither fits in the other. If we sorted heights ascending within the same width, heights `4, 7` would look like an increasing pair and LIS would wrongly chain them.

**The fix: for equal widths, sort height descending.** Then same-width envelopes appear as `7, 4` (going down). A strictly increasing subsequence can never pick two items from a descending run, so **at most one envelope per width** gets used. Problem solved, and we can use the O(n log n) `tails` LIS on heights.

```mermaid
flowchart LR
    A[sort width asc] --> B[ties: height desc]
    B --> C[strict LIS on heights]
    C --> D[answer]
```

**Meaning sentence.** **`tails[k]` = the smallest height that ends a nest of `k+1` envelopes, using envelopes seen so far in the sorted order.**

```java
public int maxEnvelopes(int[][] envelopes) {
    // sort by width ascending; for equal widths, height descending
    Arrays.sort(envelopes, new Comparator<int[]>() {
        public int compare(int[] a, int[] b) {
            if (a[0] != b[0]) {
                // smaller width first
                return Integer.compare(a[0], b[0]);
            }
            // same width: taller first, so two of them can never both be picked
            return Integer.compare(b[1], a[1]);
        }
    });
    // now a strictly increasing LIS on heights
    int[] tails = new int[envelopes.length];
    int size = 0;
    for (int[] env : envelopes) {
        int h = env[1];
        int lo = 0;
        int hi = size;
        // lower bound: first tails[k] >= h
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (tails[mid] < h) {
                lo = mid + 1;
            } else {
                hi = mid;
            }
        }
        tails[lo] = h;
        if (lo == size) {
            size++;
        }
    }
    return size;
}
```

`Integer.compare` instead of `a[0] - b[0]`: subtraction can overflow for large values. An anonymous `Comparator` class is used instead of a lambda to keep every step visible.

**Dry run** on `[[5,4],[6,4],[6,7],[2,3]]`. Sorted: `[2,3], [5,4], [6,7], [6,4]`. Heights: `3, 4, 7, 4`.

| h | lower bound | tails after |
|---|---|---|
| 3 | 0 | [3] |
| 4 | 1 | [3, 4] |
| 7 | 2 | [3, 4, 7] |
| 4 | 1 | [3, 4, 7] (replace 4 with 4) |

Answer **3**. With ascending ties, heights would be `3, 4, 4, 7`: still 3 here by luck, but `[[1,1],[1,2]]` would give 2 instead of 1.

**Complexity.** O(n log n) time, O(n) space.

**The trap.** Height ascending for ties. Second trap: using non-decreasing LIS (`<=`); equal heights cannot nest.

**Follow-ups.** "3D boxes?" Sorting removes one dimension; two remain, so plain LIS no longer works. O(n²) DP, or CDQ divide-and-conquer / 2D BIT for big n. "Box stacking where you can rotate?" Add all rotations, sort by base, O(n²) DP with heights as weights.

---

### W7. Minimum Number of Removals to Make Mountain Array (LC 1671, Hard) · Pattern L6

**Problem.** A mountain strictly increases to a peak, then strictly decreases, with at least one item on each side of the peak. Return the minimum removals. `[1,3,1]` → 0. `[2,1,1,5,6,2,3,1]` → 3 (keep `1,5,6,3,1`). The input is guaranteed to have a valid answer.

**Think it through.** "Minimum removed" = `n - maximum kept`. The kept items form a mountain: an increasing part ending at the peak, glued to a decreasing part starting at the peak.

1. **Brute force.** Try all 2ⁿ subsets, check if each is a mountain.
2. **State.** The peak index `i`.
3. **Meaning sentences.** **`left[i]` = LIS ending exactly at `i` (from the left). `right[i]` = longest strictly decreasing subsequence starting exactly at `i` (= LIS ending at `i` when you read the array from the right).**
4. **Transition.** Mountain with peak `i` has length `left[i] + right[i] - 1` (the peak is counted in both).
5. **Base.** Both start at 1.
6. **Order.** `left` left-to-right, `right` right-to-left.
7. **Answer.** `n - max` over peaks with `left[i] >= 2` **and** `right[i] >= 2`.
8. **Complexity.** O(n²) (or O(n log n) with tails from both sides; n ≤ 1000 here, so O(n²) is fine).

```java
public int minimumMountainRemovals(int[] nums) {
    int n = nums.length;
    // left[i] = longest strictly increasing subsequence ending at i
    int[] left = new int[n];
    // right[i] = longest strictly decreasing subsequence starting at i
    int[] right = new int[n];
    for (int i = 0; i < n; i++) {
        left[i] = 1;
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                left[i] = Math.max(left[i], left[j] + 1);
            }
        }
    }
    // same LIS idea, mirrored: walk from the right end
    for (int i = n - 1; i >= 0; i--) {
        right[i] = 1;
        for (int j = n - 1; j > i; j--) {
            if (nums[j] < nums[i]) {
                right[i] = Math.max(right[i], right[j] + 1);
            }
        }
    }
    int bestMountain = 0;
    for (int i = 1; i < n - 1; i++) {
        // a real peak needs at least one smaller item on each side
        if (left[i] >= 2 && right[i] >= 2) {
            // the peak is counted in both halves, so subtract 1
            bestMountain = Math.max(bestMountain, left[i] + right[i] - 1);
        }
    }
    return n - bestMountain;
}
```

**Dry run** on `[2, 1, 1, 5, 6, 2, 3, 1]` (program output):

| i | nums[i] | left | right | valid peak? | mountain |
|---|---|---|---|---|---|
| 0 | 2 | 1 | 2 | no | - |
| 1 | 1 | 1 | 1 | no | - |
| 2 | 1 | 1 | 1 | no | - |
| 3 | 5 | 2 | 3 | yes | 4 |
| 4 | 6 | 3 | 3 | yes | **5** |
| 5 | 2 | 2 | 2 | yes | 3 |
| 6 | 3 | 3 | 2 | yes | 4 |
| 7 | 1 | 1 | 1 | no | - |

8 - 5 = **3**.

**Complexity.** O(n²) time, O(n) space.

**The trap.** Allowing `left[i] == 1` or `right[i] == 1`. That is a "mountain" with no uphill or no downhill (just a sorted run), which is not allowed. Without the check, `[1,2,3]` would count as a "mountain" of length 3.

**Follow-ups.** "n = 10⁵?" Compute `left` and `right` with the tails method: after placing `nums[i]` at position `lo`, `left[i] = lo + 1`. "Bitonic subsequence (peak may be at an end)?" Drop the `>= 2` checks.

---

### W8. CSES Increasing Subsequence · Pattern L2

**Problem.** [CSES 1145](https://cses.fi/problemset/task/1145). Read `n` (up to 2·10⁵) and an array. Print the LIS length (strictly increasing). Sample: `8` / `7 3 5 3 6 2 9 8` → `4`.

**Think it through.** Same as W2. n = 2·10⁵ means O(n²) = 4·10¹⁰: too slow. The only new things are fast input and a full program.

**Meaning sentence.** **`tails[k]` = smallest tail of a strictly increasing subsequence of length `k+1` among the numbers read so far.**

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws IOException {
        // BufferedReader is much faster than Scanner for 2*10^5 numbers
        BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(reader.readLine().trim());
        StringTokenizer tokens = new StringTokenizer(reader.readLine());
        int[] tails = new int[n];
        int size = 0;
        for (int i = 0; i < n; i++) {
            int x = Integer.parseInt(tokens.nextToken());
            // lower bound: first tails[k] >= x in [0, size)
            int lo = 0;
            int hi = size;
            while (lo < hi) {
                int mid = lo + (hi - lo) / 2;
                if (tails[mid] < x) {
                    lo = mid + 1;
                } else {
                    hi = mid;
                }
            }
            tails[lo] = x;
            if (lo == size) {
                size++;
            }
        }
        System.out.println(size);
    }
}
```

**Dry run** on `7 3 5 3 6 2 9 8`:

| x | tails after |
|---|---|
| 7 | [7] |
| 3 | [3] |
| 5 | [3, 5] |
| 3 | [3, 5] |
| 6 | [3, 5, 6] |
| 2 | [2, 5, 6] |
| 9 | [2, 5, 6, 9] |
| 8 | [2, 5, 6, 8] |

Output **4**. (Note `[2,5,6,8]` is again not a real subsequence: 2 comes after 5 and 6.)

**Complexity.** O(n log n) time, O(n) space.

**The trap.** Using `Scanner` (can be too slow) or the O(n²) DP.

**Follow-ups.** "Values up to 10⁹, does that matter?" No, tails stores values; no array indexed by value. "Use a Fenwick tree instead?" Compress values, `best[v]` = longest chain ending with value `v`, query prefix max over values `< x`. Same O(n log n), and it generalises to counting (W4).

---

## Practice ladder (do in order)

🟢 Warm-up
- LC 300 Longest Increasing Subsequence (do both versions, then reconstruct)
- LC 674 Longest Continuous Increasing Subsequence (the *subarray* version: feel the difference)
- LC 1218 Longest Arithmetic Subsequence of Given Difference

🟡 Core
- LC 673 Number of Longest Increasing Subsequence
- LC 368 Largest Divisible Subset
- LC 646 Maximum Length of Pair Chain
- LC 1027 Longest Arithmetic Subsequence
- LC 334 Increasing Triplet Subsequence (tails with size 2)
- CSES [1145 Increasing Subsequence](https://cses.fi/problemset/task/1145)

🔴 Stretch
- LC 354 Russian Doll Envelopes
- LC 1671 Minimum Number of Removals to Make Mountain Array
- LC 1964 Find the Longest Valid Obstacle Course at Each Position (non-decreasing tails, answer per index)
- LC 1691 Maximum Height by Stacking Cuboids
- LC 960 Delete Columns to Make Sorted III
- AtCoder DP Contest [Q – Flowers](https://atcoder.jp/contests/dp/tasks/dp_q) (weighted LIS: needs a Fenwick/segment tree for prefix max)

---

## Self-test

1. Is `[2, 7]` a subarray of `[2, 5, 7]`? A subsequence?
<details><summary>Answer</summary>Not a subarray (there is a gap where 5 was). It is a subsequence (cross out 5, order kept).</details>

2. Why is the O(n²) state "LIS ending **at** i" and not "LIS in the prefix up to i"?
<details><summary>Answer</summary>To extend a chain with nums[i] you need to know the chain's last value. "Ending at i" fixes the last value to nums[i]. The prefix version loses it.</details>

3. In O(n²) LIS, why is the answer `max(dp)` rather than `dp[n-1]`?
<details><summary>Answer</summary>The LIS may end anywhere. Example `[1,2,3,0]`: dp[3] = 1 but the answer is 3.</details>

4. State exactly what `tails[k]` means.
<details><summary>Answer</summary>The smallest possible last value of a strictly increasing subsequence of length k+1 among the items processed so far.</details>

5. Why is `tails` always strictly increasing?
<details><summary>Answer</summary>Take the best chain of length k+2. Remove its last item: you get a chain of length k+1 with a smaller last value. So the smallest tail for length k+1 is smaller than tails[k+1].</details>

6. Give an input where `tails` at the end is not a subsequence of the input.
<details><summary>Answer</summary>`[3,4,5,1]` gives tails `[1,4,5]`; 1 comes after 5 in the input. The length 3 is still correct.</details>

7. Strict LIS uses lower bound, non-decreasing uses upper bound. What single comparison changes in the loop?
<details><summary>Answer</summary>`if (tails[mid] < x)` becomes `if (tails[mid] <= x)`.</details>

8. In the hand-written binary search with `[lo, hi)`, why is it `hi = mid` and not `hi = mid - 1`?
<details><summary>Answer</summary>When tails[mid] >= x, mid itself may be the first such index. Invariant: everything at index >= hi is >= x. Setting hi = mid - 1 could throw the answer away.</details>

9. In Russian Doll Envelopes, why sort heights descending when widths tie?
<details><summary>Answer</summary>Equal widths cannot nest. Descending heights within a width group mean a strictly increasing subsequence can pick at most one from that group.</details>

10. In LC 673, what goes wrong if you `+=` the count when you find a longer chain?
<details><summary>Answer</summary>You keep counts of the old, shorter length mixed in. On finding a longer chain you must reset: cnt[i] = cnt[j].</details>

---

## Interview playbook

- Start by saying: "Subsequence, so order matters but gaps are allowed. I'll define `dp[i]` as the LIS ending exactly at `i`, because to extend a chain I need its last value."
- Give the O(n²) transition and point out the answer is `max(dp)`, then state the complexity before the interviewer asks.
- Volunteer the O(n log n) version and say what `tails[k]` means in one sentence. Prove sortedness in two lines.
- Say, unprompted, "`tails` is not itself an LIS," give `[3,4,5,1]`, and offer parent pointers if they want the sequence.
- Write the binary search with `[lo, hi)` and say the invariant out loud. Say whether you need lower or upper bound based on strict vs non-strict.
- For 2D problems, say "sort to kill one dimension," and explain the tie-break before you code it.
- For "minimum removals" say "n minus the longest thing I can keep."
- Test on `[]`-like tiny inputs, all-equal input, and a strictly decreasing input.

---

## The one trap to remember

`tails` gives the right **length** but the wrong **contents**. Each slot answers its own question ("smallest tail for this length"), and slots can come from different chains, as `[3,4,5,1]` → `[1,4,5]` shows. If you need the actual subsequence, store indices and parent pointers. And pick lower bound (`<`) for strictly increasing, upper bound (`<=`) for non-decreasing: one wrong character silently changes every answer on inputs with duplicates.
