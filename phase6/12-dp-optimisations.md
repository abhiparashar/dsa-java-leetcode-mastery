# Topic 12: DP Optimisations (preview)
*Your DP is correct but too slow. Make the transition cheaper.*

**Before you start:** [00 DP From Zero](00-dp-from-zero.md) (the DP Recipe, memoization, tabulation, space optimisation) and at least the linear, knapsack and LIS lessons ([01](01-1d-dp.md), [02](02-knapsack.md), [03](03-lis.md)). This is a preview. The deep dive comes in Phase 9.

**Spot it first:** you already know the family; the signal here is "states × transition is too slow for the constraints".

**By the end of this lesson you will:**
- Use the formula *time = number of states × cost per transition* to see exactly why a DP is too slow.
- Make a sum over a range of old states O(1) with a **prefix sum**.
- Make a max over a sliding window of old states amortised O(1) with a **monotonic deque**.
- Make a max over "all old states with a smaller key" O(log n) with a **Fenwick tree**.
- Jump a linear recurrence forward by 10^18 steps with **matrix exponentiation**.
- Read the **Convex Hull Trick** picture (lines and their lower envelope) and code it for Frog 3.

Two-line reminder from lesson 00: **top-down = memoization** (recursion + cache), **bottom-up = tabulation** (loops filling a table). Every DP costs *states × cost per transition*. This lesson attacks the second factor.

---

## 1. The idea in everyday words

You run a shop and every evening you need "total sales of the last 7 days". On day one you add 7 numbers by hand. That works. After a year you notice you do the same additions again and again. So you keep a running total since opening day. Now "last 7 days" is one subtraction: total today minus total a week ago.

That is the whole lesson. The DP you wrote is correct. Each state looks back at many older states and does the same kind of work (sum, max, min) over a **range** of them. Neighbouring states look at almost the same range. So you keep a small helper structure that already knows the answer for a range, and each state asks it one quick question instead of scanning.

The helper depends on the question:

| Question each state asks | Helper | Cost per question |
|---|---|---|
| Sum of old values in a range | prefix sum array | O(1) |
| Max/min of the last k values | monotonic deque | O(1) amortised |
| Max of old values whose key is smaller than mine | Fenwick tree / segment tree | O(log n) |
| "Apply the same linear step K times" | matrix power | O(log K) matrix products |
| Min of (a line evaluated at my x) over old lines | convex hull trick | O(1) amortised |

```mermaid
flowchart TD
    A[Write the correct slow DP] --> B[Count states x transition cost]
    B --> C{Fits in about 10^8 ops?}
    C -->|yes| D[Done. Do not optimise.]
    C -->|no| E{What does the transition compute?}
    E -->|sum over a range| F[Prefix sums]
    E -->|max over sliding window| G[Monotonic deque]
    E -->|max over smaller keys| H[Fenwick or segment tree]
    E -->|same linear step K times, K huge| I[Matrix exponentiation]
    E -->|min over lines at x| J[Convex hull trick]
```

The golden rule: **always write the slow DP first.** It is your test oracle. The optimised version must give the same answers on random small inputs. Every optimisation in this lesson was checked that way.

## 2. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| Transition cost | cost per transition | Work done to compute one state from older ones | `dp[i] = max(dp[i-k..i-1])` costs O(k) |
| Prefix sum | prefix sum array | `pre[j+1] = v[0] + ... + v[j]`; range sum is one subtraction | sum v[2..4] = pre[5] - pre[2] |
| Monotonic deque | monotonic double-ended queue | Keeps indices whose values are decreasing; front is the window max | values 5,3,1 in deque; front 5 is max |
| Amortised O(1) | amortised constant time | Each element enters and leaves once, so total work is O(n) even if one step is slow | n pushes, n pops at most |
| Fenwick tree | Fenwick tree / Binary Indexed Tree (BIT) | Array where cell `i` covers a block of length `i & -i`; prefix query and update in O(log n) | prefix max of heights 1..h |
| Segment tree | segment tree | Tree over ranges; any range query in O(log n) | max over heights [l, r] |
| Linear recurrence | linear recurrence | Next values are fixed sums of previous values | F(n) = F(n-1) + F(n-2) |
| Matrix exponentiation | fast matrix power | Computes M^K with O(log K) multiplications by squaring | M^8 = ((M^2)^2)^2 |
| CHT | Convex Hull Trick | Keeps only lines that can be the minimum somewhere; answers "min line at x" fast | lines y = m·x + b |
| Lower envelope | lower envelope of lines | The bottom-most outline of a set of lines | the "valley floor" in the sketch in 6.7 |

## 3. How to recognise it

**Strong signals**
- Your DP is correct, but states × transition is around 10^10 when the limit is around 10^8.
- The transition is `sum`, `max` or `min` over a **contiguous** range of earlier states (prefix sum, deque).
- The range slides forward as `i` grows (deque).
- The transition is "best over all earlier j where key[j] < key[i]" (Fenwick or segment tree, indexed by key).
- K (number of steps) is huge, like 10^18, but the state per step is tiny, like ≤ 50 numbers (matrix power).
- The cost looks like `dp[j] + (h[i] - h[j])^2`. Expand it: a term that multiplies something of `i` with something of `j` means lines (CHT).

**Anti-signals**
- The slow DP already fits. Do not optimise; you add bugs for nothing.
- The DP itself is wrong or has too many states. A faster transition will not fix a state blow-up. Re-think the state first.
- The range is not contiguous and has no ordering key. None of these helpers fit directly.

## 4. Pattern table

| # | Slow transition | Optimised | Helper | Example |
|---|---|---|---|---|
| O1 | `dp[i][j] = sum dp[i-1][j-x], 0 ≤ x ≤ a` | `pre[j+1] - pre[j-a]` | prefix sum of previous row | AtCoder DP M Candies |
| O2 | `dp[i] = v[i] + max dp[i-k..i-1]` | `v[i] + dp[deque.front]` | monotonic deque | LC 1696, LC 1425 |
| O3 | `dp[i] = a[i] + max{dp[j] : j<i, h[j]<h[i]}` | `a[i] + query(h[i]-1)` | Fenwick tree for max, indexed by h | AtCoder DP Q Flowers |
| O4 | Apply the same linear step K times, K up to 10^18 | `M^K` by repeated squaring | matrix power | LC 509, AtCoder DP R Walk |
| O5 | `dp[i] = min_j dp[j] + (h[i]-h[j])^2 + C` | min over lines at x = h[i] | convex hull trick | AtCoder DP Z Frog 3 |

The rough speed budget: Java does about 10^8 simple operations per second on a judge. If your count is 10^10, you are 100 times too slow.

---

## Worked problems

### 6.1 Candies (AtCoder DP M) · Pattern O1 · prefix sums

**Problem.** N children (N ≤ 100). Child i can get 0 to a_i candies (a_i ≤ K). Count the ways to hand out exactly K candies in total (K ≤ 10^5), modulo 10^9+7. Example: a = [1, 2, 3], K = 4 → 5.

**Think it through (DP Recipe)**
1. **Brute force.** Give child 0 some x candies (0..a_0), then solve the rest with K − x left.
2. **State.** (which child we are on, how many candies are still left).
3. **Meaning sentence.** **dp[i][j] = number of ways to give exactly j candies to the first i children.**
4. **Transition.** Last decision: how many candies x did child i−1 get? `dp[i][j] = sum of dp[i-1][j-x] for x = 0..min(a[i-1], j)`.
5. **Base cases.** dp[0][0] = 1 (zero children, zero candies: one way, give nothing). dp[0][j>0] = 0.
6. **Order.** Row by row, i from 1 to N.
7. **Answer.** dp[N][K].
8. **Complexity.** States = N × K = 10^7. Cost per transition = up to a_i ≈ K = 10^5. Total ≈ 10^12. **Far too slow.**

Look at the transition: it is the sum of a **contiguous block** of the previous row, `dp[i-1][j-a .. j]`. A range sum. Prefix sums make it one subtraction.

**Brute recursion** (exponential; only for tiny tests):

```java
static final long MOD = 1_000_000_007L;

static long candiesBrute(int[] a, int child, int left) {
    // All children handled: valid only if no candy is left over
    if (child == a.length) {
        if (left == 0) {
            return 1;
        }
        return 0;
    }
    long ways = 0;
    // Try every amount x this child can take
    for (int x = 0; x <= a[child] && x <= left; x++) {
        ways = (ways + candiesBrute(a, child + 1, left - x)) % MOD;
    }
    return ways;
}
```

**Memoized** (top-down; still O(N·K²) because of the inner loop):

```java
// memo[child][left] = -1 means "not computed yet"; real answers are never negative
static long[][] memo;

static long candiesMemo(int[] a, int child, int left) {
    if (child == a.length) {
        if (left == 0) {
            return 1;
        }
        return 0;
    }
    // Already solved this (child, left) pair: reuse it
    if (memo[child][left] != -1) {
        return memo[child][left];
    }
    long ways = 0;
    for (int x = 0; x <= a[child] && x <= left; x++) {
        ways = (ways + candiesMemo(a, child + 1, left - x)) % MOD;
    }
    memo[child][left] = ways;
    return ways;
}
// Call: memo = new long[n][k + 1]; fill each row with -1; candiesMemo(a, 0, k)
```

**Bottom-up, slow** (this is the oracle you test against):

```java
static long candiesSlow(int[] a, int k) {
    int n = a.length;
    long[][] dp = new long[n + 1][k + 1];
    // Zero children, zero candies: exactly one way
    dp[0][0] = 1;
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= k; j++) {
            long ways = 0;
            // Child i-1 takes x candies; the first i-1 children took j-x
            for (int x = 0; x <= a[i - 1] && x <= j; x++) {
                ways = (ways + dp[i - 1][j - x]) % MOD;
            }
            dp[i][j] = ways;
        }
    }
    return dp[n][k];
}
```

**Optimised: prefix sums + space optimisation** (O(N·K) time, O(K) memory):

```java
static long candiesFast(int[] a, int k) {
    int n = a.length;
    // prev = the previous row dp[i-1][*]; we only ever need one old row
    long[] prev = new long[k + 1];
    prev[0] = 1;
    for (int i = 1; i <= n; i++) {
        // prefix[j+1] = prev[0] + ... + prev[j]; prefix[0] = 0
        long[] prefix = new long[k + 2];
        for (int j = 0; j <= k; j++) {
            prefix[j + 1] = (prefix[j] + prev[j]) % MOD;
        }
        long[] cur = new long[k + 1];
        int limit = a[i - 1];
        for (int j = 0; j <= k; j++) {
            // We need prev[left] + ... + prev[j] where left = j - limit (not below 0)
            int left = j - limit;
            if (left < 0) {
                left = 0;
            }
            // Range sum = prefix[j+1] - prefix[left]; add MOD because the
            // subtraction of two reduced values can go negative
            cur[j] = (prefix[j + 1] - prefix[left] + MOD) % MOD;
        }
        prev = cur;
    }
    return prev[k];
}
```

**Dry run** a = [1, 2, 3], K = 4 (real program output):

| after child | prefix of previous row | new row dp[i][0..4] |
|---|---|---|
| start | – | [1, 0, 0, 0, 0] |
| 1 (a=1) | [0, 1, 1, 1, 1, 1] | [1, 1, 0, 0, 0] |
| 2 (a=2) | [0, 1, 2, 2, 2, 2] | [1, 2, 2, 1, 0] |
| 3 (a=3) | [0, 1, 3, 5, 6, 6] | [1, 3, 5, 6, **5**] |

Check one cell: dp[3][4] = prev[1] + prev[2] + prev[3] + prev[4] = prefix[5] − prefix[1] = 6 − 1 = 5. ✓

**Complexity.** Slow: O(N·K²) ≈ 10^12. Fast: O(N·K) = 10^7 time, O(K) memory.

**The trap.** Forgetting `+ MOD` before `% MOD` after the subtraction. Both prefix values are already reduced, so `prefix[j+1]` can be smaller than `prefix[left]`. Java's `%` keeps the sign, so you get a negative answer.

**Follow-ups a senior interviewer asks**
- *Can you avoid the separate prefix array?* Yes: keep a running window sum, add `prev[j]`, subtract `prev[j - limit - 1]` once it leaves the window.
- *What if each child also has a minimum b_i?* Shift: give b_i to everyone first, K' = K − Σb_i, upper bounds become a_i − b_i.
- *Is there a closed form?* Inclusion–exclusion over the children who exceed their cap; exponential in N in general. The DP is the practical answer.

---

### 6.2 Jump Game VI (LC 1696) · Pattern O2 · monotonic deque

**Problem.** Start at index 0 of `nums` (n ≤ 10^5). From i you may jump to any of i+1 .. i+k (k ≤ 10^5). Your score is the sum of the values you land on, including both ends. Maximise the score at index n−1. Example: nums = [1,−1,−2,4,−7,3], k = 2 → 7.

**Think it through**
1. **Brute force.** To reach i, you came from one of i−k .. i−1. Try all of them.
2. **State.** The index i you stand on.
3. **Meaning sentence.** **dp[i] = the best score of any path that starts at 0 and ends exactly on i.**
4. **Transition.** Last decision: the index j you jumped from. `dp[i] = nums[i] + max(dp[j])` for j in [i−k, i−1].
5. **Base case.** dp[0] = nums[0].
6. **Order.** i from left to right.
7. **Answer.** dp[n−1].
8. **Complexity.** n states × k per state = 10^10. **Too slow.**

The window [i−k, i−1] slides right by one each step. That is the sliding-window-maximum problem. A **monotonic deque** stores indices whose dp values are strictly decreasing from front to back. The front is always the window max.

Why can we throw indices away? If j1 < j2 and dp[j1] ≤ dp[j2], then j1 leaves the window first and is never better. It is useless forever.

**Brute recursion:**

```java
static int jumpBrute(int[] nums, int k, int i) {
    // Standing on the start: the score is just nums[0]
    if (i == 0) {
        return nums[0];
    }
    // MIN_VALUE is safe: the window always has at least one index, so it is replaced
    int best = Integer.MIN_VALUE;
    for (int j = Math.max(0, i - k); j < i; j++) {
        best = Math.max(best, jumpBrute(nums, k, j));
    }
    return nums[i] + best;
}
```

**Memoized:**

```java
// Integer (not int) so that null means "not computed"; any int is a valid score
static Integer[] jmemo;

static int jumpMemo(int[] nums, int k, int i) {
    if (i == 0) {
        return nums[0];
    }
    if (jmemo[i] != null) {
        return jmemo[i];
    }
    int best = Integer.MIN_VALUE;
    for (int j = Math.max(0, i - k); j < i; j++) {
        best = Math.max(best, jumpMemo(nums, k, j));
    }
    jmemo[i] = nums[i] + best;
    return jmemo[i];
}
// Call: jmemo = new Integer[n]; jumpMemo(nums, k, n - 1)
// Warning: deep recursion (n = 10^5) can overflow the Java stack. Use bottom-up.
```

**Bottom-up, slow (oracle):**

```java
static int jumpSlow(int[] nums, int k) {
    int n = nums.length;
    int[] dp = new int[n];
    dp[0] = nums[0];
    for (int i = 1; i < n; i++) {
        int best = Integer.MIN_VALUE;
        // Scan the whole window: this is the O(k) part
        for (int j = Math.max(0, i - k); j < i; j++) {
            best = Math.max(best, dp[j]);
        }
        dp[i] = nums[i] + best;
    }
    return dp[n - 1];
}
```

**Optimised: monotonic deque** (O(n)). The "space optimisation" here is the deque itself: it holds at most k+1 indices.

```java
public int maxResult(int[] nums, int k) {
    int n = nums.length;
    int[] dp = new int[n];
    dp[0] = nums[0];
    // Indices with strictly decreasing dp values, front = best in window
    ArrayDeque<Integer> deque = new ArrayDeque<>();
    deque.addLast(0);
    for (int i = 1; i < n; i++) {
        // The front fell out of the window [i-k, i-1]; only one can fall out per step
        if (deque.peekFirst() < i - k) {
            deque.pollFirst();
        }
        // The front holds the max dp in the window
        dp[i] = nums[i] + dp[deque.peekFirst()];
        // Older indices that are not better than i can never win again
        while (!deque.isEmpty() && dp[deque.peekLast()] <= dp[i]) {
            deque.pollLast();
        }
        deque.addLast(i);
    }
    return dp[n - 1];
}
```

Scores fit in `int`: at most 10^5 × 10^4 = 10^9 < 2.1 × 10^9.

**Dry run** nums = [1,−1,−2,4,−7,3], k = 2 (real output; deque shows indices after step i):

| i | nums[i] | window front used | dp[i] | deque after |
|---|---|---|---|---|
| 0 | 1 | – | 1 | [0] |
| 1 | −1 | 0 (dp=1) | 0 | [0, 1] |
| 2 | −2 | 0 (dp=1) | −1 | [0, 1, 2] |
| 3 | 4 | 0 expired → 1 (dp=0) | 4 | [3] |
| 4 | −7 | 3 (dp=4) | −3 | [3, 4] |
| 5 | 3 | 3 (dp=4) | **7** | [5] |

**Complexity.** Every index is pushed once and popped at most once: O(n) total, O(k) extra memory.

**The trap.** Storing **values** in the deque instead of **indices**. You then cannot tell when the front left the window.

**Follow-ups**
- *Why `<=` and not `<` when popping the back?* Either is correct; `<=` keeps the deque smaller and prefers the newer index, which stays in the window longer.
- *Could you use a priority queue?* Yes, O(n log n): pop the top while its index is out of the window (lazy deletion). Fine in an interview; mention the deque as the O(n) upgrade.
- *What if you may also jump backwards?* Then there is a cycle, the order breaks, and it becomes a shortest/longest path problem, not this DP.

---

### 6.3 Constrained Subsequence Sum (LC 1425) · Pattern O2 · deque with "or start fresh"

**Problem.** Pick a non-empty subsequence of `nums` (n ≤ 10^5) such that every two consecutive chosen indices are at most k apart. Maximise the sum. Example: [10,2,−10,5,20], k = 2 → 37 (10+2+5+20).

**Think it through**
1. **Brute force.** For each chosen index, try every previous chosen index within k, or none.
2. **State.** The index i of the last chosen element.
3. **Meaning sentence.** **dp[i] = the best sum of a valid subsequence whose last chosen element is nums[i].**
4. **Transition.** Last decision: the previous chosen index j in [i−k, i−1], or nothing before i. `dp[i] = nums[i] + max(0, max dp[j])`. The `0` means "start a new subsequence at i"; we never want to extend a negative sum.
5. **Base case.** With no earlier index, dp[i] = nums[i].
6. **Order.** Left to right.
7. **Answer.** max over all dp[i] (the subsequence can end anywhere). Not dp[n−1].
8. **Complexity.** Slow: n × k = 10^10. Deque: O(n).

**Slow (oracle):**

```java
static int cssSlow(int[] nums, int k) {
    int n = nums.length;
    int[] dp = new int[n];
    // Every dp[i] is a real candidate, so MIN_VALUE is replaced on i = 0
    int answer = Integer.MIN_VALUE;
    for (int i = 0; i < n; i++) {
        // 0 = "start fresh at i"
        int best = 0;
        for (int j = Math.max(0, i - k); j < i; j++) {
            best = Math.max(best, dp[j]);
        }
        dp[i] = nums[i] + best;
        answer = Math.max(answer, dp[i]);
    }
    return answer;
}
```

**Optimised:**

```java
public int constrainedSubsetSum(int[] nums, int k) {
    int n = nums.length;
    int[] dp = new int[n];
    ArrayDeque<Integer> deque = new ArrayDeque<>();
    int answer = Integer.MIN_VALUE;
    for (int i = 0; i < n; i++) {
        // Drop the front if it is older than i - k
        if (!deque.isEmpty() && deque.peekFirst() < i - k) {
            deque.pollFirst();
        }
        // Best previous sum in the window, but never below 0 (start fresh)
        int best = 0;
        if (!deque.isEmpty()) {
            best = Math.max(0, dp[deque.peekFirst()]);
        }
        dp[i] = nums[i] + best;
        answer = Math.max(answer, dp[i]);
        // Keep dp values strictly decreasing from front to back
        while (!deque.isEmpty() && dp[deque.peekLast()] <= dp[i]) {
            deque.pollLast();
        }
        deque.addLast(i);
    }
    return answer;
}
```

**Dry run** [10,2,−10,5,20], k = 2 (real output):

| i | nums[i] | best from window | dp[i] | deque after | answer |
|---|---|---|---|---|---|
| 0 | 10 | 0 (empty) | 10 | [0] | 10 |
| 1 | 2 | 10 | 12 | [1] | 12 |
| 2 | −10 | 12 | 2 | [1, 2] | 12 |
| 3 | 5 | 12 | 17 | [3] | 17 |
| 4 | 20 | 17 | 37 | [4] | **37** |

Other examples: [−1,−2,−3], k = 1 → −1; [10,−2,−10,−5,20], k = 2 → 23. Both match.

**Complexity.** O(n) time, O(k) memory.

**The trap.** Returning dp[n−1]. The best subsequence can end anywhere. Second trap: forgetting the `max(0, …)`, which forces you to extend a negative prefix.

**Follow-ups**
- *All numbers negative?* The answer is the largest single element; the `0` option handles it.
- *Relation to Kadane?* With k = 1 this is exactly Kadane's max subarray.
- *Why push i even if dp[i] is negative?* A later index might have nothing better in its window; the max(0, …) protects it anyway.

---

### 6.4 Flowers (AtCoder DP Q) · Pattern O3 · Fenwick tree for max

**Problem.** N flowers in a row (N ≤ 2·10^5). Flower i has a **distinct** height h_i in 1..N and beauty a_i (≤ 10^9). Keep some flowers so that heights strictly increase left to right. Maximise total beauty. Example: h = [3,1,4,2], a = [10,20,30,40] → 60.

**Think it through**
1. **Brute force.** This is "LIS with weights" (see [03 LIS](03-lis.md)).
2. **State.** The index i of the last kept flower.
3. **Meaning sentence.** **dp[i] = the best total beauty of a kept sequence that ends with flower i.**
4. **Transition.** Last decision: the previous kept flower j, with j < i and h_j < h_i. `dp[i] = a_i + max(0, max dp[j])`.
5. **Base case.** If no such j, dp[i] = a_i.
6. **Order.** Left to right (this handles j < i automatically).
7. **Answer.** max over all dp[i].
8. **Complexity.** n states × n per state = 4·10^10. **Too slow.**

The condition h_j < h_i is not a contiguous range of **indices**. But it is a contiguous range of **heights**: 1 .. h_i − 1. So store each dp value at position h_j in a helper array `best[height]`, and ask "max of best[1 .. h_i − 1]". That is a **prefix max**, and a Fenwick tree answers it in O(log n).

**How a Fenwick tree for max works (plain words)**
- It is an array `tree[1..n]`. Cell `p` remembers the max over a block of positions that **ends at p** and has length `p & (-p)`.
- `p & (-p)` is the lowest set bit of p. For p = 6 (binary 110) it is 2, so tree[6] covers positions 5..6. For p = 4 (100) it is 4, so tree[4] covers 1..4.
- **Query prefix 1..p:** take tree[p], then jump to p − (p & −p), and repeat until 0. Each jump clears one bit, so at most log n steps. For p = 7: tree[7] (7..7), tree[6] (5..6), tree[4] (1..4). Those three blocks tile 1..7.
- **Update position p:** every block that contains p must learn the new value. Those are p, p + (p & −p), and so on until past n. Again at most log n steps.
- This max version only works when values never decrease at a position. Here each height is used once, so that holds.

```mermaid
flowchart LR
    Q7[query 7] --> T7[tree 7 covers 7]
    T7 --> T6[tree 6 covers 5..6]
    T6 --> T4[tree 4 covers 1..4]
    T4 --> Z[stop at 0]
```

**Slow (oracle):**

```java
static long flowersSlow(int[] h, long[] a) {
    int n = h.length;
    long[] dp = new long[n];
    long answer = 0;
    for (int i = 0; i < n; i++) {
        // 0 = keep only flower i (beauty is positive, so 0 is a safe "nothing" value)
        long best = 0;
        for (int j = 0; j < i; j++) {
            if (h[j] < h[i]) {
                best = Math.max(best, dp[j]);
            }
        }
        dp[i] = a[i] + best;
        answer = Math.max(answer, dp[i]);
    }
    return answer;
}
```

**Fenwick for max + optimised DP:**

```java
// tree[p] = max dp value stored over the block (p - lowbit(p), p]; index 0 unused
static long[] tree;

static void update(int pos, long value) {
    // Visit every block that contains pos
    while (pos < tree.length) {
        if (value > tree[pos]) {
            tree[pos] = value;
        }
        // Move to the next block that also covers pos
        pos = pos + (pos & (-pos));
    }
}

static long query(int pos) {
    // 0 is the "empty" answer: all beauties are positive
    long best = 0;
    // Walk down through blocks that tile 1..pos
    while (pos > 0) {
        if (tree[pos] > best) {
            best = tree[pos];
        }
        // Drop the lowest set bit
        pos = pos - (pos & (-pos));
    }
    return best;
}

static long flowersFast(int[] h, long[] a) {
    int n = h.length;
    // Heights are 1..n, so size n + 1
    tree = new long[n + 1];
    long answer = 0;
    for (int i = 0; i < n; i++) {
        // Best dp among earlier flowers with height 1 .. h[i]-1
        long best = query(h[i] - 1);
        long dpI = a[i] + best;
        // Store dp[i] at its height so later, taller flowers can see it
        update(h[i], dpI);
        if (dpI > answer) {
            answer = dpI;
        }
    }
    return answer;
}
```

Use `long`: up to 2·10^5 flowers × 10^9 beauty = 2·10^14, which overflows `int`.

**Dry run** h = [3,1,4,2], a = [10,20,30,40] (real output; tree shown as tree[0..4]):

| i | h | query(h−1) | dp[i] | tree after update |
|---|---|---|---|---|
| 0 | 3 | query(2) = 0 | 10 | [0, 0, 0, 10, 10] |
| 1 | 1 | query(0) = 0 | 20 | [0, 20, 20, 10, 20] |
| 2 | 4 | query(3) = 20 | 50 | [0, 20, 20, 10, 50] |
| 3 | 2 | query(1) = 20 | 60 | [0, 20, 60, 10, 60] |

Answer = max dp = **60** (flowers 1 then 3: heights 1 < 2, beauty 20 + 40).

**Complexity.** O(n log n) time, O(n) memory. 2·10^5 × 18 ≈ 4·10^6 operations.

**The trap.** Querying `h[i]` instead of `h[i] - 1`. Heights must **strictly** increase, so equal heights are not allowed (here they are distinct anyway, but the off-by-one breaks LIS variants with ties). Second trap: the order. You must query **before** you update, and you must process flowers left to right so only j < i are in the tree.

**Follow-ups**
- *Heights up to 10^9, not distinct?* Coordinate-compress them to 1..n first (sort unique values, map each to its rank).
- *You need max over a middle range [l, r], not a prefix?* A max-Fenwick cannot subtract. Use a segment tree.
- *Return the chosen flowers?* Store, along with each tree value, the index it came from, and keep a parent array.

---

### 6.5 Fibonacci Number (LC 509) · Pattern O4 · matrix exponentiation

**Problem.** Return F(n), with F(0) = 0, F(1) = 1. LeetCode has n ≤ 30, so a loop is enough. We use it to learn the tool that handles n = 10^18 (modulo a prime).

**Think it through**
- **Meaning sentence.** **F(n) = the n-th Fibonacci number.** Transition F(n) = F(n−1) + F(n−2). The loop is O(n). For n = 10^18 that is hopeless.
- The step "(F(n), F(n−1)) → (F(n+1), F(n))" is **linear**: each new value is a fixed sum of old values. Any linear step can be written as a matrix:

```
| F(n+1) |   | 1 1 |   | F(n)   |
| F(n)   | = | 1 0 | × | F(n-1) |
```

- Applying it n times means multiplying by Q = [[1,1],[1,0]] n times, so Q^n = [[F(n+1), F(n)], [F(n), F(n−1)]].
- **Fast power by squaring**: Q^13 = Q^8 · Q^4 · Q^1 (13 = 1101 in binary). Square the base each round; multiply it into the result when the current bit is 1. That is O(log n) matrix products.

```java
static long[][] multiply(long[][] x, long[][] y, long mod) {
    int size = x.length;
    long[][] result = new long[size][size];
    for (int i = 0; i < size; i++) {
        for (int t = 0; t < size; t++) {
            // Skip zero entries: they add nothing (a cheap speed-up for sparse matrices)
            if (x[i][t] == 0) {
                continue;
            }
            for (int j = 0; j < size; j++) {
                // Both factors are < mod ≤ about 10^9, so the product fits in long
                result[i][j] = (result[i][j] + x[i][t] * y[t][j]) % mod;
            }
        }
    }
    return result;
}

static long[][] power(long[][] base, long exp, long mod) {
    int size = base.length;
    // Start from the identity matrix (the matrix version of the number 1)
    long[][] result = new long[size][size];
    for (int i = 0; i < size; i++) {
        result[i][i] = 1;
    }
    while (exp > 0) {
        // Lowest bit set: this power of the base is part of the answer
        if ((exp & 1) == 1) {
            result = multiply(result, base, mod);
        }
        // base becomes base^2, base^4, base^8, ...
        base = multiply(base, base, mod);
        exp = exp >> 1;
    }
    return result;
}

public int fib(int n) {
    if (n == 0) {
        return 0;
    }
    long[][] q = { {1, 1}, {1, 0} };
    // No real modulus needed for n ≤ 30, so pass Long.MAX_VALUE (values stay tiny)
    long[][] qn = power(q, n, Long.MAX_VALUE);
    // Q^n = [[F(n+1), F(n)], [F(n), F(n-1)]]
    return (int) qn[0][1];
}
```

**Dry run** (real output of `power(q, p, …)`):

| p | Q^p | F(p) = Q^p[0][1] |
|---|---|---|
| 1 | [[1,1],[1,0]] | 1 |
| 2 | [[2,1],[1,1]] | 1 |
| 3 | [[3,2],[2,1]] | 2 |
| 4 | [[5,3],[3,2]] | 3 |
| 5 | [[8,5],[5,3]] | 5 |

fib(30) = 832040 ✓.

**Complexity.** O(s³ · log n) for an s × s matrix. Here s = 2, so O(log n).

**The trap.** Passing `Long.MAX_VALUE` as the modulus when values are large. Without a real modulus (about 10^9), `x * y` overflows. Use `Long.MAX_VALUE` only when you know values stay small, as here.

**Follow-ups**
- *Tribonacci (LC 1137)?* Same idea with a 3×3 matrix.
- *Recurrence with a constant, like F(n) = F(n−1) + F(n−2) + 1?* Add a state that is always 1 and grow the matrix to 3×3.
- *Why not Binet's formula?* Floating-point error after about n = 70.

---

### 6.6 Walk (AtCoder DP R) · Pattern O4 · matrix power on a graph

**Problem.** A directed graph with N ≤ 50 vertices, given as an adjacency matrix A (A[i][j] = 1 if there is an edge i → j). Count directed paths of length exactly K (K ≤ 10^18), counting each sequence of edges; vertices may repeat. Answer modulo 10^9+7. Example: the 4-vertex sample with K = 2 → 6.

**Think it through**
1. **Brute force.** From each start, try every edge K times.
2. **State.** (steps taken, current vertex).
3. **Meaning sentence.** **ways[s][v] = number of paths of exactly s edges that end at v (any start).**
4. **Transition.** Last decision: the edge u → v used last. `ways[s][v] = sum over u of ways[s-1][u] · A[u][v]`.
5. **Base case.** ways[0][v] = 1 (the empty path at every vertex).
6. **Order.** s from 1 to K.
7. **Answer.** sum over v of ways[K][v].
8. **Complexity.** K × N² = 10^18 × 2500. Impossible.

The step from row s−1 to row s is the **same linear map every time**: multiply by A. So after K steps, the counts are given by A^K. In fact `(A^K)[i][j]` = number of length-K paths from i to j. The answer is the sum of all entries of A^K.

**Slow (oracle; fine for small K):**

```java
static long walkSlow(long[][] adj, int k) {
    int n = adj.length;
    // ways[v] = number of paths of the current length that end at v
    long[] ways = new long[n];
    Arrays.fill(ways, 1);
    for (int step = 0; step < k; step++) {
        long[] next = new long[n];
        for (int u = 0; u < n; u++) {
            for (int v = 0; v < n; v++) {
                // Extend every path ending at u by the edge u -> v
                if (adj[u][v] == 1) {
                    next[v] = (next[v] + ways[u]) % MOD;
                }
            }
        }
        ways = next;
    }
    long total = 0;
    for (int v = 0; v < n; v++) {
        total = (total + ways[v]) % MOD;
    }
    return total;
}
```

**Optimised** (reuses `multiply` and `power` from 6.5, with `MOD = 1_000_000_007L`):

```java
static long walkFast(long[][] adj, long k) {
    // ak[i][j] = number of length-k paths from i to j, modulo MOD
    long[][] ak = power(adj, k, MOD);
    long total = 0;
    for (int i = 0; i < ak.length; i++) {
        for (int j = 0; j < ak.length; j++) {
            total = (total + ak[i][j]) % MOD;
        }
    }
    return total;
}
```

**Dry run** on a tiny graph 0 → 1, 1 → 0, 1 → 2, K = 3 (real output = 3). The slow DP:

| step | ways[0] | ways[1] | ways[2] | total |
|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 3 |
| 1 | 1 | 1 | 1 | 3 |
| 2 | 1 | 1 | 1 | 3 |
| 3 | 1 | 1 | 1 | **3** |

(Each vertex has exactly one incoming edge, so counts never grow. The three paths are 0→1→0→1, 1→0→1→0, 1→0→1→2.) The AtCoder samples give 6, 3, 1, 0 for the four examples; our `walkFast` matches all four.

**Complexity.** O(N³ log K) = 125 000 × 60 ≈ 7.5·10^6 multiply-adds. Measured: well under 100 ms in Java for N = 50, K = 10^18.

**The trap.** Reading K into an `int`. K is up to 10^18; use `long` everywhere for the exponent. Second trap: `x[i][t] * y[t][j]` with both below 10^9+7 is below 1.0·10^18 and fits in `long`, but adding it to an unreduced sum would not. Reduce after every add.

**Follow-ups**
- *Paths of length at most K?* Add one extra "absorbing" vertex that accumulates counts, or power the block matrix [[A, I], [0, I]].
- *Shortest path using exactly K edges?* Same structure with (min, +) instead of (+, ×).
- *Why is the cost N³ and not N²?* Each matrix product is N³; there are log K of them.

---

### 6.7 Frog 3 (AtCoder DP Z) · Pattern O5 · Convex Hull Trick · ⭐ stretch

**Problem.** N stones (N ≤ 2·10^5) with **strictly increasing** heights h_1 < h_2 < … (≤ 10^6). The frog starts on stone 1 and may jump from i to any j > i at cost (h_j − h_i)² + C (C ≤ 10^12). Minimise the total cost to reach stone N. Example: h = [1,2,3,4,5], C = 6 → 20.

**Think it through**
1. **Brute force / meaning sentence.** **dp[i] = the minimum cost to reach stone i.**
2. **Transition.** Last decision: the stone j we jumped from. `dp[i] = min over j < i of dp[j] + (h_i − h_j)² + C`.
3. **Base case.** dp[0] = 0. **Answer:** dp[n−1].
4. **Complexity.** n² = 4·10^10. Too slow. And no range trick applies: every j is a candidate and the cost depends on both i and j.

**The algebra that unlocks it.** Expand the square:

dp[j] + h_i² − 2·h_i·h_j + h_j² + C

Group by what depends on j only:

= ( **−2·h_j** · x + **dp[j] + h_j²** ) + h_i² + C, where x = h_i.

For each old stone j, the bracket is a **line** y = m·x + b with slope m_j = −2·h_j and intercept b_j = dp[j] + h_j². So:

**dp[i] = (minimum over all old lines, evaluated at x = h_i) + h_i² + C.**

**The picture: lines and the lower envelope.** Draw every old line. For a given x, we want the lowest one. The lowest line changes as x moves, and the bottom outline is the **lower envelope**. Any line that never touches the envelope is useless and can be deleted forever.

```
  y
  |  \ L1                           L1: steep down (big h_j), high start
  |   \        _/ L3                L2: medium
  |    \     _/                     L3: rises (slope from a small h_j)
  |     \  _/
  |  ----\/------------ L2  <- L2 is lowest only in the middle... unless
  |      /\                         L1 and L3 cross BELOW it, then L2 is
  |    _/  \                        useless and gets deleted
  |  _/     \
  +---------------------------------> x
     envelope = lowest piece at each x:  L3 on the left, L2 in middle, L1 on the right
```

Two facts make it easy for Frog 3:
- **Slopes arrive in decreasing order** (h_j increases, so −2·h_j decreases). New lines are always the steepest-downward, so they belong at the right end of the envelope. We keep lines in a deque-like array.
- **Queries x = h_i arrive in increasing order.** Once the front line stops being the best, it never becomes best again for larger x. So we pop from the front.

**When is the middle line useless?** Take three lines in slope order L1, L2, L3 (L3 newest). Let x12 be where L1 meets L2, and x13 where L1 meets L3. If x13 ≤ x12, then L3 takes over from L1 before L2 ever gets the chance: L2 is never the lowest. Intersection of lines (m1, b1) and (m2, b2): x = (b2 − b1) / (m1 − m2). Cross-multiply to stay in integers (m1 − m2 > 0 and m1 − m3 > 0 because slopes decrease):

(b3 − b1)·(m1 − m2) ≤ (b2 − b1)·(m1 − m3) → remove L2.

**Overflow check (do this every time you cross-multiply).** dp[j] is at most the cost of jumping straight from stone 0 to stone j: (h_j − h_0)² + C ≤ 10^12 + 10^12 = 2·10^12. So every intercept b = dp[j] + h_j² is between 0 and 3·10^12, and any difference of two intercepts is at most 3·10^12. Slope gaps are at most 2·10^6. The products are at most 3·10^12 × 2·10^6 = 6·10^18, which is below the `long` limit of about 9.2·10^18. It fits, but only just. With larger limits you would compare intersections as `double` or with `BigInteger`.

**Slow (oracle):**

```java
static long frog3Slow(long[] h, long c) {
    int n = h.length;
    long[] dp = new long[n];
    for (int i = 1; i < n; i++) {
        // MAX_VALUE as "no option yet"; every i ≥ 1 has at least j = 0, so it is replaced
        long best = Long.MAX_VALUE;
        for (int j = 0; j < i; j++) {
            long diff = h[i] - h[j];
            best = Math.min(best, dp[j] + diff * diff + c);
        }
        dp[i] = best;
    }
    return dp[n - 1];
}
```

**Optimised: monotone CHT:**

```java
// Lines in slope order L1, L2, L3. L2 is useless if L1 and L3 cross
// at or before L1 and L2 cross. Cross-multiplied; both slope gaps are positive.
static boolean middleIsUseless(long m1, long b1, long m2, long b2, long m3, long b3) {
    return (b3 - b1) * (m1 - m2) <= (b2 - b1) * (m1 - m3);
}

static long frog3Fast(long[] h, long c) {
    int n = h.length;
    long[] dp = new long[n];
    // The envelope: lines stored in arrays, live part is [head, tail)
    long[] slope = new long[n];
    long[] intercept = new long[n];
    int head = 0;
    int tail = 0;
    // Line for stone 0: slope -2*h0, intercept dp[0] + h0^2
    slope[tail] = -2 * h[0];
    intercept[tail] = dp[0] + h[0] * h[0];
    tail++;
    for (int i = 1; i < n; i++) {
        long x = h[i];
        // Queries grow, so a front line beaten by the next one is never needed again
        while (tail - head >= 2
                && slope[head + 1] * x + intercept[head + 1] <= slope[head] * x + intercept[head]) {
            head++;
        }
        long best = slope[head] * x + intercept[head];
        dp[i] = best + x * x + c;
        // Build the line for stone i
        long newSlope = -2 * h[i];
        long newIntercept = dp[i] + h[i] * h[i];
        // Remove lines from the back that the new line makes useless
        while (tail - head >= 2
                && middleIsUseless(slope[tail - 2], intercept[tail - 2],
                                   slope[tail - 1], intercept[tail - 1],
                                   newSlope, newIntercept)) {
            tail--;
        }
        slope[tail] = newSlope;
        intercept[tail] = newIntercept;
        tail++;
    }
    return dp[n - 1];
}
```

**Dry run** h = [1,2,3,4,5], C = 6 (real output of the slow DP; the fast one agrees):

| i | h_i | best previous j | dp[i] |
|---|---|---|---|
| 0 | 1 | – | 0 |
| 1 | 2 | 0 | 0 + 1 + 6 = 7 |
| 2 | 3 | 0 | 0 + 4 + 6 = 10 |
| 3 | 4 | 0 | 0 + 9 + 6 = 15 |
| 4 | 5 | 2 | 10 + 4 + 6 = **20** |

Other samples: [1, 1000000], C = 10^12 → 1999998000001; [1..8], C = 5 → 32. All match.

**Complexity.** Each line is added once and removed at most once: O(n). Measured: n = 2·10^5 runs in a few milliseconds.

**The trap.** Using `<` vs `<=` inconsistently or getting the cross-multiplication direction wrong. Sign errors here give answers that are only slightly wrong, so only random testing against the O(n²) oracle catches them.

**Follow-ups**
- *Heights not sorted?* Slopes arrive in any order: use a **Li Chao tree** (a segment tree over x that stores one line per node), O(log X) per operation.
- *Queries not sorted but slopes are?* Keep the hull, binary-search the query on it: O(log n).
- *Name another DP of this shape?* Any `dp[i] = min_j (dp[j] + f(i)·g(j) + …)`: e.g. splitting an array into groups with a squared-cost penalty.

---

## Practice ladder (do in order)

🟢 **Warm-up (one helper, clear signal)**
- LC 1696 Jump Game VI (deque)
- LC 509 Fibonacci Number (matrix power version)
- LC 1137 N-th Tribonacci Number (3×3 matrix)
- LC 239 Sliding Window Maximum (the deque on its own, no DP)

🟡 **Core**
- LC 1425 Constrained Subsequence Sum (deque + "start fresh")
- LC 1871 Jump Game VII (prefix sum of reachable flags)
- LC 837 New 21 Game (running window sum of probabilities)
- LC 673 Number of Longest Increasing Subsequence (Fenwick version is a good stretch)
- LC 70 Climbing Stairs, then redo it with a matrix
- AtCoder DP M Candies: https://atcoder.jp/contests/dp/tasks/dp_m
- AtCoder DP Q Flowers: https://atcoder.jp/contests/dp/tasks/dp_q
- CSES Increasing Subsequence (Fenwick or binary search): https://cses.fi/problemset/task/1145
- CSES Throwing Dice (n up to 10^18, 6×6 matrix): https://cses.fi/problemset/task/1096
- CSES Fibonacci Numbers: https://cses.fi/problemset/task/1722

🔴 **Stretch**
- AtCoder DP R Walk: https://atcoder.jp/contests/dp/tasks/dp_r
- AtCoder DP Z Frog 3 (CHT): https://atcoder.jp/contests/dp/tasks/dp_z
- LC 1937 Maximum Number of Points with Cost (prefix/suffix max sweep)
- LC 2945 Find Maximum Non-decreasing Array Length (monotonic queue on prefix sums)
- LC 1235 Maximum Profit in Job Scheduling (binary search transition)
- CSES Graph Paths I (matrix power on a graph): https://cses.fi/problemset/task/1723

## Self-test

1. Your DP has 10^5 states and each transition scans 10^5 older states. Is it fast enough? What do you look for?
<details><summary>Answer</summary>10^10 operations: about 100 times too slow. Look at what the transition computes over those old states. A sum over a contiguous range → prefix sums. A max/min over a sliding window → deque. A max over a key-range → Fenwick/segment tree.</details>

2. In Candies, why `(prefix[j + 1] - prefix[left] + MOD) % MOD` and not just `% MOD`?
<details><summary>Answer</summary>Both prefixes are already reduced mod p, so the difference can be negative. Java's `%` keeps the sign of the left operand, so you would get a negative result. Adding MOD first makes it non-negative.</details>

3. Why does the monotonic deque store indices, not values?
<details><summary>Answer</summary>We must know when the front leaves the window (index < i − k). Values alone cannot tell us that. We read the value as dp[index].</details>

4. Why is the deque O(n) total even though there is a `while` loop inside the `for` loop?
<details><summary>Answer</summary>Each index is pushed once and popped at most once (from the front or the back). So all the `while` iterations together are at most n. That is amortised O(1) per step.</details>

5. In Constrained Subsequence Sum, what does the `max(0, …)` represent, and what is returned?
<details><summary>Answer</summary>The 0 is the choice "start a new subsequence at i", so we never extend a negative sum. We return the max over all dp[i], because the subsequence may end anywhere.</details>

6. In Flowers, why is the Fenwick tree indexed by height and not by position?
<details><summary>Answer</summary>The condition "j < i" is handled by processing left to right (only earlier flowers are in the tree). The remaining condition "h_j < h_i" is a prefix of heights, 1..h_i − 1, which a Fenwick prefix query answers in O(log n).</details>

7. What does `p & (-p)` compute and why does the Fenwick tree need it?
<details><summary>Answer</summary>The lowest set bit of p. Cell p covers a block of that length ending at p. Subtracting it walks the blocks that tile 1..p (query); adding it walks the blocks that contain p (update).</details>

8. Can a Fenwick tree for max answer "max over heights [l, r]"? Why or why not?
<details><summary>Answer</summary>No. Prefix sums allow "prefix(r) − prefix(l−1)", but max has no inverse operation. Use a segment tree for arbitrary ranges.</details>

9. How many matrix multiplications does `power(M, K)` do for K = 10^18, and what is the total cost for a 50×50 matrix?
<details><summary>Answer</summary>About 2·log₂K ≈ 120 multiplications (one squaring per bit, plus one per set bit). Each costs 50³ = 125 000 multiply-adds, so about 1.5·10^7 in the worst case.</details>

10. In Frog 3, which part of the cost becomes the slope, which the intercept, and why can lines be removed from the front?
<details><summary>Answer</summary>Slope −2·h_j, intercept dp[j] + h_j²; the leftover h_i² + C is added after the min. Queries x = h_i increase, so once the next line is at least as low as the front line at x, it stays lower for all larger x and the front line is never needed again.</details>

## Interview playbook

- Start with the correct slow DP and say its meaning sentence out loud. Then state its complexity against the constraints: "n·k = 10^10, too slow."
- Name exactly what the transition computes: "it is a max over a sliding window of dp values." That sentence picks the tool.
- Justify the tool's invariant in one line: "if an older index has a smaller-or-equal value, it can never be the answer again, so I drop it."
- Explain the amortised argument for deques and CHT (each element enters and leaves once).
- For Fenwick, say why the problem became a prefix query (process in index order, index the tree by key), and mention coordinate compression if keys are large.
- For matrix power, show the 2×2 or N×N matrix and say the cost O(s³ log K).
- Say how you would test: "I keep the O(n·k) version as an oracle and compare on random small inputs."
- Mention the next level when relevant: segment tree for arbitrary ranges, Li Chao tree for unsorted slopes.

## The one trap to remember

Optimising before the slow DP is correct. Every trick in this lesson changes only *how* the transition is computed, never *what* it computes. So write the slow DP, make it pass, keep it as your oracle, then swap in the faster transition and compare the two on a thousand random small inputs. Off-by-one windows, negative modulo results and flipped inequalities in CHT all look right on the sample and fail on hidden tests; the oracle catches them in seconds.
