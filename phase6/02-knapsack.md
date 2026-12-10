# Topic 2: The Knapsack Family
*Every item asks one question: "take me or leave me?"*

**Before you start:** finish [00 DP From Zero](00-dp-from-zero.md) (memoization, tabulation, the 8-step DP Recipe). [01 1D DP](01-1d-dp.md) helps but is not required.

**Spot it first:** [Spotting DP → Knapsack card](pattern-recognition.md#spot-it-cards) (0/1 vs unbounded vs fractional).

**By the end of this lesson you will:**
- Build the 0/1 knapsack 2D table by hand and compress it to one array.
- Explain, with a table, why the 1D 0/1 loop runs capacity **backwards**, and why running it **forwards** gives the unbounded knapsack.
- Solve bounded knapsack (each item has a count) with binary splitting.
- Turn "partition", "target sum" and "stone smashing" problems into subset sum.
- Handle two capacities at once (LC 474).
- Swap the value and weight dimensions when weights are huge (AtCoder DP E).

Quick reminder from lesson 00: **top-down = memoization** (recursion plus a cache), **bottom-up = tabulation** (loops fill a table in dependency order). We use both below.

---

## 1. The idea in everyday words

You are packing a backpack for a hike. The bag holds at most 8 kg. On the floor lie a tent, a stove, a camera, some food. Each thing has a weight and a "how happy it makes me" score. You want the happiest bag that still closes.

Greedy ideas fail. "Take the most valuable thing first" can fill the bag with one heavy item. "Take the best value per kg first" can leave awkward gaps.

So go through the items one by one. For each item you make one decision: take it or leave it. If you take it, the bag has less room left for the rest. The only thing that matters for the rest of the trip is **how much room is left**. Not which items you took, not in which order. Just the room left.

That is the whole insight. "Which item am I looking at" and "how much room is left" together are the **state**. There are only `n × (W+1)` such states, even though there are `2^n` ways to choose items.

The family has four members:

| Member | Rule about each item | Real-life picture |
|---|---|---|
| **0/1 knapsack** | take it once or not at all | packing unique gear |
| **Unbounded knapsack** | take as many copies as you like | buying from a shop with endless stock |
| **Bounded knapsack** | take up to `count[i]` copies | a shop with 3 tents left |
| **Subset sum** | no values; can you hit an exact total? | can these coins make exactly 11? |

```mermaid
graph TD
    A["state (i=0, room=8)"] --> B["skip tent: (i=1, room=8)"]
    A --> C["take tent: (i=1, room=5)"]
    B --> D["skip stove: (i=2, room=8)"]
    B --> E["take stove: (i=2, room=4)"]
    C --> F["skip stove: (i=2, room=5)"]
    C --> G["take stove: (i=2, room=1)"]
```

Each node only remembers `(item index, room left)`. Two different paths that reach the same node share all future work. That is the **overlapping subproblems** property, and it is why DP helps here.

---

## 2. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| `W` | capacity | the most total weight allowed | bag holds 8 |
| `w[i]`, `v[i]` | weight, value of item `i` | cost and gain of taking item `i` | tent: w=3, v=30 |
| 0/1 | zero-or-one knapsack | each item used at most once | 1 tent, 1 stove |
| unbounded | unlimited copies knapsack | each item used any number of times | coins in Coin Change |
| bounded | limited copies knapsack | item `i` used at most `count[i]` times | 3 identical tents |
| subset sum | — | can some subset add to exactly `T`? | {1,5,11,5} → 11? yes |
| capacity dimension | — | the table axis that tracks "room used" | columns `0..W` |
| pseudo-polynomial | — | runtime grows with the *number* `W`, not its digit count | O(n·W) is fine for W=10^5, not for W=10^9 |
| dimension swap | — | index by value, store min weight, when W is huge | AtCoder DP E |
| binary splitting | — | turn `count` copies into bundles 1, 2, 4, … | 13 = 1+2+4+6 |
| rolling array | space optimisation | keep only the row you still need | 2D `dp[i][c]` → 1D `dp[c]` |

---

## 3. How to recognise a knapsack problem

**Strong signals**
- A list of items, and for each one you **choose to include it or not** (or how many copies).
- A **budget** that the chosen items use up: weight, money, number of 0s, total sum.
- The budget is a **small integer** (up to about 10^5, sometimes 10^6 for boolean tables).
- Words like "subset", "partition into two groups", "assign + or −", "at most / exactly K".

**Anti-signals**
- Order of items matters, or items must be contiguous → that is a subarray / linear DP or a sliding window problem.
- You can take *fractions* of items → greedy by value per weight (fractional knapsack), no DP.
- Budget up to 10^9 and values also huge → knapsack DP is too big; look for meet-in-the-middle (n ≤ 40) or a greedy.
- n ≤ 20 → plain bitmask brute force may be simpler.

---

## 4. Templates

| Variant | State meaning | 1D loop over capacity | Transition |
|---|---|---|---|
| 0/1 max value | `dp[c]` = best value with total weight ≤ c | **backwards** `c = W .. w` | `dp[c] = max(dp[c], dp[c-w] + v)` |
| Unbounded max value | same | **forwards** `c = w .. W` | same line |
| Bounded (count k) | same | split into bundles, each bundle 0/1 backwards | same line, bundle weight/value |
| Subset sum (can?) | `ok[s]` = some subset sums to exactly s | backwards | `ok[s] = ok[s] || ok[s-x]` |
| Subset count | `ways[s]` = number of subsets summing to s | backwards | `ways[s] += ways[s-x]` |
| Two budgets | `dp[a][b]` | both backwards | `dp[a][b] = max(dp[a][b], dp[a-x][b-y] + 1)` |
| Huge weight | `minW[val]` = least weight for exactly val | backwards over value | `minW[val] = min(minW[val], minW[val-v] + w)` |

Two decisions decide everything:
1. **Inner loop direction.** Backwards = each item once. Forwards = unlimited.
2. **Initial values.** "At most c" → all zeros. "Exactly c" → `dp[0]` is the base and every other cell starts as "impossible" (`false`, `0 ways`, or a huge sentinel for min).

---

## 5. Worked problems

### 5.1 Knapsack 1 (AtCoder DP D) · 0/1 knapsack, the full journey

**Problem.** `N ≤ 100` items, item `i` has weight `w_i ≤ W` and value `v_i ≤ 10^9`. Capacity `W ≤ 10^5`. Maximise total value with total weight ≤ W. Each item at most once.

Example: items (w, v) = (3, 30), (4, 50), (5, 60), W = 8 → answer **90** (take items 1 and 3: weight 8, value 90).

**Think it through (the DP Recipe).**
1. **Brute force.** For item `i`, try skip and try take. 2^N leaves.
2. **State.** `(i, cap)`: which item we are deciding, and how much room remains. The items already chosen do not matter beyond the room they used.
3. **Meaning sentence.** **`best(i, cap)` = the maximum value I can still collect from items `i..N-1` with `cap` room left.**
4. **Transition.** Last decision for item `i`: skip → `best(i+1, cap)`; take (only if `w[i] ≤ cap`) → `v[i] + best(i+1, cap − w[i])`. Take the max.
5. **Base case.** `i == N`: no items left, value 0.
6. **Order.** `best(i, …)` needs `best(i+1, …)`. Memoize, or fill items in order.
7. **Answer.** `best(0, W)`.
8. **Complexity.** `N × (W+1)` states × O(1) = O(N·W) = 10^7. Fine.

Values reach `100 × 10^9 = 10^11`, so we use `long`.

**Step 1: brute-force recursion.**
```java
// Returns the best value from items i..n-1 when 'cap' room is left.
long bruteKnap(int[] w, int[] v, int i, int cap) {
    // No items left to decide: nothing more to gain.
    if (i == w.length) return 0;
    // Option A: leave item i behind.
    long skip = bruteKnap(w, v, i + 1, cap);
    // Option B: take item i, only if it fits.
    long take = 0;
    if (w[i] <= cap) take = v[i] + bruteKnap(w, v, i + 1, cap - w[i]);
    // Keep the better option.
    return Math.max(skip, take);
}
```

**Step 2: memoization (top-down).** Same recursion, plus a cache. The sentinel is `-1`: every real answer is ≥ 0, so `-1` can never be a real answer and safely means "not computed yet".
```java
// memo[i][cap] caches best(i, cap). -1 means "not computed".
long[][] memo;

long knapsackMemo(int[] w, int[] v, int W) {
    memo = new long[w.length][W + 1];
    // Fill every row with the "not computed" sentinel.
    for (long[] row : memo) Arrays.fill(row, -1);
    return knapMemo(w, v, 0, W);
}

long knapMemo(int[] w, int[] v, int i, int cap) {
    // Base case: no items left.
    if (i == w.length) return 0;
    // Already solved this exact state? Reuse it.
    if (memo[i][cap] != -1) return memo[i][cap];
    // Skip item i.
    long skip = knapMemo(w, v, i + 1, cap);
    // Take item i if it fits.
    long take = 0;
    if (w[i] <= cap) take = v[i] + knapMemo(w, v, i + 1, cap - w[i]);
    // Store before returning so we never recompute it.
    memo[i][cap] = Math.max(skip, take);
    return memo[i][cap];
}
```

**Step 3: bottom-up 2D table.** Flip the direction: `dp[i][c]` = best value using only the **first i items** with weight limit `c`. Row 0 (no items) is all zeros.
```java
long knapsack2D(int[] w, int[] v, int W) {
    int n = w.length;
    // dp[i][c] = best value using the first i items with weight limit c.
    long[][] dp = new long[n + 1][W + 1];
    for (int i = 1; i <= n; i++) {
        // Row i decides item i-1 (arrays are 0-based).
        int wt = w[i - 1];
        int val = v[i - 1];
        for (int c = 0; c <= W; c++) {
            // Skip the item: copy the answer from the row above.
            dp[i][c] = dp[i - 1][c];
            // Take the item: room for it, plus best of the earlier items in the rest.
            if (wt <= c) {
                long take = dp[i - 1][c - wt] + val;
                if (take > dp[i][c]) dp[i][c] = take;
            }
        }
    }
    // All n items considered, full capacity.
    return dp[n][W];
}
```

**Dry run (2D table)** on (3,30), (4,50), (5,60), W = 8. Real program output:

| row (items used) | c=0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| 0: none | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1: +(3,30) | 0 | 0 | 0 | 30 | 30 | 30 | 30 | 30 | 30 |
| 2: +(4,50) | 0 | 0 | 0 | 30 | 50 | 50 | 50 | 80 | 80 |
| 3: +(5,60) | 0 | 0 | 0 | 30 | 50 | 60 | 60 | 80 | **90** |

Read one cell: `dp[3][8] = max(dp[2][8], dp[2][3] + 60) = max(80, 30 + 60) = 90`.

Look at what each cell reads: only the **row above**, at the same column or a column to the **left**. Never the current row. That observation is what lets us shrink the table.

**Step 4: space optimisation to 1D, and why we go BACKWARDS.**

Keep one array `dp[c]`. Before processing item `i`, it holds row `i-1`. We overwrite it in place to become row `i`. The rule `dp[c] = max(dp[c], dp[c - w] + v)` needs `dp[c - w]` **from the old row** (item not yet used).

- If we go **backwards** (c from W down to w), when we update `dp[c]` the cell `dp[c - w]` is to the left, and we have not touched it yet in this pass. It still holds the old row. Correct.
- If we go **forwards** (c from w up to W), `dp[c - w]` was already updated in this pass. It may already include this item. Then we add the item again. The item gets reused.

See it on one item (w = 2, v = 3) with W = 6. The correct 0/1 answer is 3 (one copy). Real program output, one line per step:

| step | forwards (c = 2 → 6) | backwards (c = 6 → 2) |
|---|---|---|
| start | `[0,0,0,0,0,0,0]` | `[0,0,0,0,0,0,0]` |
| 1st | c=2: `[0,0,3,0,0,0,0]` | c=6: `[0,0,0,0,0,0,3]` |
| 2nd | c=3: `[0,0,3,3,0,0,0]` | c=5: `[0,0,0,0,0,3,3]` |
| 3rd | c=4: `[0,0,3,3,6,0,0]` ← read dp[2]=3, already has the item | c=4: `[0,0,0,0,3,3,3]` |
| 4th | c=5: `[0,0,3,3,6,6,0]` | c=3: `[0,0,0,3,3,3,3]` |
| 5th | c=6: `[0,0,3,3,6,6,9]` ← item used 3 times | c=2: `[0,0,3,3,3,3,3]` |
| answer `dp[6]` | **9 (wrong for 0/1)** | **3 (correct)** |

At c=4 going forwards, `dp[4] = dp[2] + 3`, but `dp[2]` was written a moment ago **using this same item**. That chain repeats: 3 → 6 → 9.

```mermaid
graph LR
    A["dp[2] updated with item"] --> B["dp[4] reads dp[2]"]
    B --> C["dp[4] now has item twice"]
    C --> D["dp[6] reads dp[4]"]
    D --> E["item three times"]
```

And here is the twist: that "bug" is **exactly the unbounded knapsack**. In unbounded, `dp[c]` *should* be allowed to read the current row, because after taking one copy you can still take another. The 2D unbounded rule is `dp[i][c] = max(dp[i-1][c], dp[i][c-w] + v)` (note `dp[i]`, same row). Forwards in 1D reads the same row. So:

> **Backwards = each item at most once (0/1). Forwards = each item any number of times (unbounded).** Same line of code, only the loop direction changes.

```java
long knapsack1D(int[] w, int[] v, int W) {
    // dp[c] = best value with weight limit c, using the items seen so far.
    long[] dp = new long[W + 1];
    for (int i = 0; i < w.length; i++) {
        int wt = w[i];
        int val = v[i];
        // BACKWARDS: dp[c - wt] still holds the value WITHOUT item i.
        for (int c = W; c >= wt; c--) {
            long take = dp[c - wt] + val;
            if (take > dp[c]) dp[c] = take;
        }
    }
    return dp[W];
}
```

**Complexity.** O(N·W) time in every version. Space: memo and 2D are O(N·W) (10^7 longs = 80 MB, risky); 1D is O(W).

**The trap.** Writing the 1D loop forwards "because loops go forwards". Your sample tests may still pass if no item fits twice. Also: using `int` for the answer. 100 × 10^9 overflows.

**Follow-ups a senior interviewer asks.**
1. *"Recover which items you took."* Keep the 2D table. Walk from `(n, W)`: if `dp[i][c] != dp[i-1][c]`, item `i-1` was taken, so `c -= w[i-1]`. The 1D array lost that history.
2. *"Weight must be exactly W."* Start `dp[0] = 0`, every other cell `Long.MIN_VALUE / 2` (impossible). Use `/ 2` so that adding a value cannot overflow and wrap to a large positive.
3. *"W is 10^9."* See 5.6: swap the dimension.
4. *"Why is O(N·W) not polynomial?"* W is a number in the input, written in log W bits. The runtime is exponential in the input *size*. Knapsack is NP-hard; this is pseudo-polynomial.

---

### 5.2 Partition Equal Subset Sum (LC 416) · Subset sum (boolean)

**Problem.** Given positive integers `nums` (length ≤ 200, each ≤ 100), can you split them into two groups with equal sums?

Examples: `[1,5,11,5]` → true (`[1,5,5]` and `[11]`). `[1,2,3,5]` → false.

**Think it through.**
- If the total is odd, impossible. Otherwise we need **one** group summing to `target = total / 2`; the rest automatically sums to the other half. So this is subset sum.
1. **Brute force.** Each number: put it in the group or not. 2^n.
2. **State.** `(i, remaining)`.
3. **Meaning sentence.** **`can(i, t)` = true if some subset of `nums[i..]` sums to exactly `t`.**
4. **Transition.** Take `nums[i]` → `can(i+1, t − nums[i])`; skip → `can(i+1, t)`.
5. **Base.** `t == 0` → true (empty subset). `i == n` or `t < 0` → false.
6. **Order.** Memoize, or loop items, capacity backwards.
7. **Answer.** `can(0, target)`.
8. **Complexity.** `n × target` = 200 × 10^4 = 2·10^6 states, O(1) each.

**Step 1: brute force.**
```java
boolean bruteCan(int[] nums, int i, int t) {
    // Hit the target exactly: the empty rest works.
    if (t == 0) return true;
    // Ran out of numbers, or overshot.
    if (i == nums.length || t < 0) return false;
    // Take nums[i], or skip it.
    return bruteCan(nums, i + 1, t - nums[i]) || bruteCan(nums, i + 1, t);
}
```

**Step 2: memoization.** A `Boolean` (capital B) array gives us three values: `null` = not computed, `true`, `false`. That avoids inventing a sentinel.
```java
// null = not computed yet.
Boolean[][] memoB;

boolean canPartitionMemo(int[] nums) {
    int total = 0;
    for (int x : nums) total += x;
    // An odd total cannot split into two equal integer halves.
    if (total % 2 != 0) return false;
    memoB = new Boolean[nums.length][total / 2 + 1];
    return canMemo(nums, 0, total / 2);
}

boolean canMemo(int[] nums, int i, int t) {
    if (t == 0) return true;
    if (i == nums.length || t < 0) return false;
    // Cached answer for this (i, t)?
    if (memoB[i][t] != null) return memoB[i][t];
    boolean ok = canMemo(nums, i + 1, t - nums[i]) || canMemo(nums, i + 1, t);
    memoB[i][t] = ok;
    return ok;
}
```

**Step 3: 2D table.** `dp[i][s]` = can the first `i` numbers make exactly `s`?
```java
boolean canPartition2D(int[] nums) {
    int total = 0;
    for (int x : nums) total += x;
    if (total % 2 != 0) return false;
    int target = total / 2;
    int n = nums.length;
    boolean[][] dp = new boolean[n + 1][target + 1];
    // With zero numbers, only the sum 0 is reachable.
    dp[0][0] = true;
    for (int i = 1; i <= n; i++) {
        int x = nums[i - 1];
        for (int s = 0; s <= target; s++) {
            // Skip x: whatever was reachable stays reachable.
            dp[i][s] = dp[i - 1][s];
            // Take x: reachable if s - x was reachable before x.
            if (x <= s && dp[i - 1][s - x]) dp[i][s] = true;
        }
    }
    return dp[n][target];
}
```

**Step 4: 1D, backwards.**
```java
boolean canPartition(int[] nums) {
    int total = 0;
    for (int x : nums) total += x;
    if (total % 2 != 0) return false;
    int target = total / 2;
    // dp[s] = some subset of the numbers seen so far sums to exactly s.
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int x : nums) {
        // Backwards so x is used at most once.
        for (int s = target; s >= x; s--) {
            if (dp[s - x]) dp[s] = true;
        }
    }
    return dp[target];
}
```

**Dry run** on `[1,5,11,5]`, target 11. Reachable sums after each number (real output):

| after number | reachable sums |
|---|---|
| start | 0 |
| 1 | 0 1 |
| 5 | 0 1 5 6 |
| 11 | 0 1 5 6 11 ← target already reachable |
| 5 | 0 1 5 6 10 11 |

Note after the second 5 we get 10 (5+5), but **not** 15 or 16: going backwards stops the second 5 from stacking on itself.

**Complexity.** O(n · total/2) time, O(total/2) space.

**The trap.** Forgetting the odd-total check, then dividing and getting a wrong target. Second trap: forwards loop, which lets one 5 count twice.

**Follow-ups a senior interviewer asks.**
1. *"Speed it up."* Use `java.util.BitSet` or a `long[]` bitset: `reach |= reach << x`. That is 64 sums per machine word, about 64× faster.
2. *"Split into k equal groups"* (LC 698) → knapsack no longer works; bitmask DP / backtracking (Topic 9).
3. *"Minimise the difference instead"* → 5.4.
4. *"Numbers can be negative."* Shift sums by the most negative total, or use a `HashSet` of reachable sums.

---

### 5.3 Target Sum (LC 494) · Subset count

**Problem.** Put `+` or `-` in front of each number in `nums` (length ≤ 20, `0 ≤ nums[i] ≤ 1000`, sum ≤ 1000). Count the ways the expression equals `target`.

Example: `[1,1,1,1,1]`, target 3 → **5**.

**Think it through.**
- Brute force: 2^n sign choices. Fine for n = 20, but the point is the reduction.
- Let `P` = sum of numbers with `+`, `N` = sum with `-`. Then `P − N = target` and `P + N = total`. Add them: `2P = total + target`, so **`P = (total + target) / 2`**.
- So: count the subsets that sum to exactly `P`. If `total + target` is odd, or `|target| > total`, the answer is 0.
1. **State.** `(i, s)`.
2. **Meaning sentence.** **`ways[s]` = the number of subsets of the numbers seen so far that sum to exactly `s`.**
3. **Transition.** For number `x`: subsets without `x` (already counted) plus subsets with `x` → `ways[s] += ways[s − x]`.
4. **Base.** `ways[0] = 1`: the empty subset.
5. **Order.** Numbers in any order; capacity backwards.
6. **Answer.** `ways[P]`.
7. **Complexity.** O(n · P).

**Memoized version** (counting by `(i, s)`). We key a `HashMap` by a string here only to keep it short; an `int[n+1][P+1]` with `-1` as "not computed" is faster.
```java
Map<String, Integer> memoT;

int targetMemo(int[] nums, int i, int s) {
    // Overshot: this branch is dead.
    if (s < 0) return 0;
    // Used up every number: one valid way if we hit exactly 0.
    if (i == nums.length) {
        if (s == 0) return 1;
        return 0;
    }
    String key = i + "," + s;
    Integer cached = memoT.get(key);
    if (cached != null) return cached;
    // Ways without nums[i] plus ways with nums[i].
    int result = targetMemo(nums, i + 1, s) + targetMemo(nums, i + 1, s - nums[i]);
    memoT.put(key, result);
    return result;
}
```
Call it as `memoT = new HashMap<>(); targetMemo(nums, 0, P)` after the parity and range checks.

**Bottom-up 1D.**
```java
int findTargetSumWays(int[] nums, int target) {
    int total = 0;
    for (int x : nums) total += x;
    // Even all-plus or all-minus cannot reach it.
    if (Math.abs(target) > total) return 0;
    // 2P = total + target must be even.
    if ((total + target) % 2 != 0) return 0;
    int p = (total + target) / 2;
    // ways[s] = number of subsets that sum to exactly s.
    int[] ways = new int[p + 1];
    // The empty subset sums to 0.
    ways[0] = 1;
    for (int x : nums) {
        // Backwards: each number joins a subset at most once.
        for (int s = p; s >= x; s--) {
            ways[s] += ways[s - x];
        }
    }
    return ways[p];
}
```

**Dry run** on `[1,1,1,1,1]`, target 3: total 5, P = 4. Real output:

| after number # | ways[0..4] |
|---|---|
| start | [1, 0, 0, 0, 0] |
| 1 | [1, 1, 0, 0, 0] |
| 2 | [1, 2, 1, 0, 0] |
| 3 | [1, 3, 3, 1, 0] |
| 4 | [1, 4, 6, 4, 1] |
| 5 | [1, 5, 10, 10, **5**] |

Pascal's triangle appears because all numbers are 1: `ways[4]` = "choose 4 of 5" = 5.

**Complexity.** O(n · P) time, O(P) space.

**The trap.** Zeros. A `0` can be `+0` or `-0`: two ways. The loop `s >= x` with `x = 0` runs for every `s` and does `ways[s] += ways[s]`, which doubles the count. That is correct, but only because the loop is backwards *and* reads its own cell. Starting the loop at `s >= 1`, or skipping zeros, gives wrong answers. Also: forgetting `Math.abs(target) > total` makes `p` negative and crashes the array allocation.

**Follow-ups a senior interviewer asks.**
1. *"Why not DP over the running sum −total..+total directly?"* You can (offset by `total`), it is O(n · 2·total). The subset trick halves the range and is a cleaner idea to explain.
2. *"Counts could be huge."* Use `long` or take `mod 1e9+7` (CSES Two Sets II does exactly this).
3. *"Return one valid assignment."* Keep the 2D table and walk back.

---

### 5.4 Last Stone Weight II (LC 1049) · Subset sum closest to half

**Problem.** Stones with weights (≤ 30 stones, each ≤ 100). Smash two: if `x ≤ y`, the result is `y − x` (or nothing if equal). Return the smallest possible final weight.

Examples: `[2,7,4,1,8,1]` → **1**. `[31,26,33,21,40]` → **5**.

**Think it through.**
- The hard part is seeing it is knapsack. Each smash subtracts one stone from another. Follow any stone through all the smashes: it ends up with a `+` or `−` sign in the final number. So the final weight is `|sum of group A − sum of group B|` for some split into two groups, and every split is achievable.
- Minimise `|A − B|` where `A + B = total`. That is `total − 2·A` with `A ≤ total/2` as large as possible.
1. **State.** Reachable subset sums up to `half = total / 2`.
2. **Meaning sentence.** **`reach[c]` = true if some subset of the stones seen so far weighs exactly `c`.**
3. **Transition.** `reach[c] = reach[c] || reach[c − stone]`.
4. **Base.** `reach[0] = true`.
5. **Order.** Stones in any order; capacity backwards.
6. **Answer.** Largest `c ≤ half` with `reach[c]`; return `total − 2c`.
7. **Complexity.** O(n · total/2) = 30 × 1500.

**Memo.** Same shape as 416's `canMemo`; we skip it and go straight to the table.
```java
int lastStoneWeightII(int[] stones) {
    int total = 0;
    for (int s : stones) total += s;
    // The smaller group never needs more than half.
    int half = total / 2;
    // reach[c] = some subset of stones weighs exactly c.
    boolean[] reach = new boolean[half + 1];
    reach[0] = true;
    for (int s : stones) {
        // Backwards: each stone in at most one group-A slot.
        for (int c = half; c >= s; c--) {
            if (reach[c - s]) reach[c] = true;
        }
    }
    // Find the heaviest group A not above half.
    int best = 0;
    for (int c = half; c >= 0; c--) {
        if (reach[c]) {
            best = c;
            break;
        }
    }
    // B = total - A, answer = B - A.
    return total - 2 * best;
}
```

**Dry run** on `[2,7,4,1,8,1]`: total 23, half 11. Real output:

| after stone | reachable sums ≤ 11 |
|---|---|
| 2 | 0 2 |
| 7 | 0 2 7 9 |
| 4 | 0 2 4 6 7 9 11 |
| 1 | 0 1 2 … 11 (all) |
| 8 | all |
| 1 | all |

Best `A = 11`, answer `23 − 22 = 1`.

**Complexity.** O(n · total) time, O(total) space.

**The trap.** Simulating the smashes greedily (always smash the two heaviest). That is LC 1046, a different problem; here greedy gives wrong answers.

**Follow-ups a senior interviewer asks.**
1. *"Prove every split is achievable."* Induction: repeatedly smash the heaviest of group A with the heaviest of group B; the difference of sums is preserved, and the leftover joins the heavier side.
2. *"Same as which classic?"* Minimum subset-sum difference / LC 2035 (which needs meet-in-the-middle because values are huge).

---

### 5.5 Ones and Zeroes (LC 474) · Two capacities

**Problem.** Binary strings `strs` (≤ 600), and limits `m` zeros and `n` ones (≤ 100 each). Pick the largest number of strings whose total zeros ≤ m and total ones ≤ n.

Examples: `["10","0001","111001","1","0"], m=5, n=3` → **4**. `["10","0","1"], m=1, n=1` → **2**.

**Think it through.**
- Each string is an item. Its "weight" has **two parts**: its zeros and its ones. Its value is 1.
1. **Brute force.** Take or skip each string.
2. **State.** `(i, zerosLeft, onesLeft)`. Three numbers, but the item index disappears in the 1D-style compression.
3. **Meaning sentence.** **`dp[z][o]` = the most strings I can pick from those seen so far using at most `z` zeros and `o` ones.**
4. **Transition.** For a string with `zeros` and `ones`: `dp[z][o] = max(dp[z][o], dp[z − zeros][o − ones] + 1)`.
5. **Base.** All zeros: with no strings, you pick 0.
6. **Order.** Strings outer. **Both** capacity loops backwards: each string used once.
7. **Answer.** `dp[m][n]`.
8. **Complexity.** `len · m · n` = 600 × 100 × 100 = 6·10^6.

```java
int findMaxForm(String[] strs, int m, int n) {
    // dp[z][o] = most strings using at most z zeros and o ones.
    int[][] dp = new int[m + 1][n + 1];
    for (String s : strs) {
        // Count this string's "weight" in each dimension.
        int zeros = 0;
        int ones = 0;
        for (int k = 0; k < s.length(); k++) {
            if (s.charAt(k) == '0') zeros++;
            else ones++;
        }
        // Both loops backwards: the string is used at most once.
        for (int z = m; z >= zeros; z--) {
            for (int o = n; o >= ones; o--) {
                int take = dp[z - zeros][o - ones] + 1;
                if (take > dp[z][o]) dp[z][o] = take;
            }
        }
    }
    return dp[m][n];
}
```

**Dry run** on `["10","0","1"], m=1, n=1` (rows = z, columns = o). Real output:

| after string | dp[0][0] | dp[0][1] | dp[1][0] | dp[1][1] |
|---|---|---|---|---|
| start | 0 | 0 | 0 | 0 |
| "10" (1 zero, 1 one) | 0 | 0 | 0 | 1 |
| "0" (1 zero) | 0 | 0 | 1 | 1 |
| "1" (1 one) | 0 | 1 | 1 | **2** |

**Complexity.** O(L·m·n) time (plus counting characters), O(m·n) space.

**The trap.** Making only one dimension backwards. Both must be, because the cell we read, `dp[z − zeros][o − ones]`, must come from before this string.

**Follow-ups a senior interviewer asks.**
1. *"Why do both loops need to go backwards, if the read cell is up-left?"* Any cell `(z', o')` with `z' ≤ z` and `o' ≤ o` must not be updated before `(z, o)` in this pass. Going backwards in both guarantees that.
2. *"Three budgets?"* Same idea, 3D table. Watch memory: product of capacities.

---

### 5.6 Knapsack 2 (AtCoder DP E) · Swap value and weight

**Problem.** Same as Knapsack 1, but `W ≤ 10^9`, `w_i ≤ 10^9`, and `v_i ≤ 1000`, `N ≤ 100`.

**Think it through.**
- O(N·W) is 10^11. Too slow, and an array of size 10^9 does not fit in memory.
- But values are tiny: total value ≤ 100 × 1000 = 10^5. So index the table by **value** and store the **smallest weight** that achieves it. That is the dimension swap.
1. **State.** `(i, value)`.
2. **Meaning sentence.** **`minWeight[val]` = the smallest total weight of a subset (of items seen so far) whose value is exactly `val`.**
3. **Transition.** `minWeight[val] = min(minWeight[val], minWeight[val − v_i] + w_i)`.
4. **Base.** `minWeight[0] = 0`. Everything else starts at `INF` (not reachable).
5. **Order.** Items outer, value backwards (0/1).
6. **Answer.** The largest `val` with `minWeight[val] ≤ W`.
7. **Complexity.** `N × sumV` = 10^7.

**Sentinel choice.** `INF = Long.MAX_VALUE / 2`. Using `Long.MAX_VALUE` itself would overflow when we add `w_i` (it wraps to a negative number, which then looks like the *best* weight). Half of max leaves room for one addition and is still bigger than any real weight (≤ 10^11).

```java
long knapsackByValue(int[] w, int[] v, long W) {
    // Largest value any subset could reach.
    int totalValue = 0;
    for (int x : v) totalValue += x;
    // "Unreachable" marker; /2 so INF + w does not overflow.
    final long INF = Long.MAX_VALUE / 2;
    // minWeight[val] = least weight to get exactly val.
    long[] minWeight = new long[totalValue + 1];
    Arrays.fill(minWeight, INF);
    // Value 0 costs nothing (take no items).
    minWeight[0] = 0;
    for (int i = 0; i < w.length; i++) {
        // Backwards over value: item i at most once.
        for (int val = totalValue; val >= v[i]; val--) {
            long cand = minWeight[val - v[i]] + w[i];
            if (cand < minWeight[val]) minWeight[val] = cand;
        }
    }
    // Scan from the top: first value that fits is the answer.
    for (int val = totalValue; val >= 0; val--) {
        if (minWeight[val] <= W) return val;
    }
    return 0;
}
```

**Dry run** on (3,30), (4,50), (5,60), W = 8. Values that are multiples of 10 (real output; other values stay INF):

| val | 0 | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 | 110 | 120 | 130 | 140 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| minWeight | 0 | INF | INF | 3 | INF | 4 | 5 | INF | 7 | 8 | INF | 9 | INF | INF | 12 |

Scan down from 140: 140 needs 12 > 8, 110 needs 9 > 8, **90 needs 8 ≤ 8** → answer 90. Same as Knapsack 1, from the other side.

**Complexity.** O(N · sumV) time, O(sumV) space.

**The trap.** Using "at most value" semantics with `INF` everywhere: this table means *exactly* `val`, so the answer needs the final scan. And overflow from `INF + w`.

**Follow-ups a senior interviewer asks.**
1. *"How do you choose which dimension to index?"* Whichever of `sum of weights` / `sum of values` is small. Look at the constraints first.
2. *"Both are huge, but N ≤ 40."* Meet in the middle: split items in half, enumerate 2^20 subsets on each side, sort one side by weight with prefix-max value, binary search.

---

### 5.7 Book Shop (CSES 1158) · 0/1 knapsack at scale

**Problem.** `n ≤ 1000` books, budget `x ≤ 10^5`. Book `i` costs `h_i` and has `s_i` pages. Maximise pages, each book at most once.

Example: prices `4 8 5 3`, pages `5 12 8 1`, x = 10 → **13** (books 1 and 3: price 9, pages 13).

**Think it through.**
- It is Knapsack 1 with new names: price = weight, pages = value.
- `n · x = 10^8` cell updates. A 2D table would be 10^8 ints = 400 MB → memory limit exceeded. **The 1D backwards array is required here**, not just nice.
- Pages ≤ 1000 each, so total ≤ 10^6. `int` is fine.
- **Meaning sentence.** **`dp[c]` = the most pages I can buy from the books seen so far, spending at most `c`.**

```java
int bookShop(int[] price, int[] pages, int x) {
    // dp[c] = most pages with budget c, using books seen so far.
    int[] dp = new int[x + 1];
    for (int i = 0; i < price.length; i++) {
        int cost = price[i];
        int gain = pages[i];
        // Backwards: each book bought at most once.
        for (int c = x; c >= cost; c--) {
            int take = dp[c - cost] + gain;
            if (take > dp[c]) dp[c] = take;
        }
    }
    return dp[x];
}
```
For CSES, read input with a fast reader (`BufferedReader` + `StreamTokenizer`); `Scanner` is too slow for 2000 numbers plus a 10^8 loop under 1 s.

**Dry run** (budget 10), values of `dp[0..10]` after each book (real output):

| after book (cost, pages) | dp[0..10] |
|---|---|
| (4, 5) | 0 0 0 0 5 5 5 5 5 5 5 |
| (8, 12) | 0 0 0 0 5 5 5 5 12 12 12 |
| (5, 8) | 0 0 0 0 5 8 8 8 12 13 13 |
| (3, 1) | 0 0 0 1 5 8 8 8 12 13 **13** |

**Complexity.** O(n·x) time, O(x) space.

**The trap.** Writing the 2D version (MLE), or iterating books inside the capacity loop (that changes the meaning and allows reuse).

**Follow-ups a senior interviewer asks.**
1. *"Loop order: items outside or capacity outside?"* For 0/1 1D, items must be outside. Capacity outside with items inside does not track "used once" at all.
2. *"Make it faster."* The loop body is branch-light and cache-friendly already; 10^8 simple ops runs in well under a second in Java.

---

### 5.8 Bonus: unbounded and bounded knapsack in code

**Unbounded** (each item unlimited). Same line as 0/1, loop forwards. Reading `dp[c - w]` from the current pass is now what we want: it may already contain copies of this item.
```java
long unboundedKnapsack(int[] w, int[] v, int W) {
    long[] dp = new long[W + 1];
    for (int i = 0; i < w.length; i++) {
        // FORWARDS: dp[c - w[i]] may already include item i, which is allowed.
        for (int c = w[i]; c <= W; c++) {
            long take = dp[c - w[i]] + v[i];
            if (take > dp[c]) dp[c] = take;
        }
    }
    return dp[W];
}
```
On one item (2, 3) with W = 6 this returns 9: three copies. See the forwards column of the table in 5.1.

**Bounded** (item `i` at most `count[i]` times). Naive: treat each copy as its own 0/1 item, O(W · Σcount). Better: **binary splitting**. Split `count` copies into bundles of size 1, 2, 4, …, and a remainder. For count 13: bundles 1, 2, 4, 6. Every number 0..13 is a sum of some of those bundles, so 0/1 knapsack over bundles covers every choice. Cost: O(W · Σ log count).
```java
long boundedKnapsack(int[] w, int[] v, int[] count, int W) {
    long[] dp = new long[W + 1];
    for (int i = 0; i < w.length; i++) {
        // Copies of item i not yet put into a bundle.
        int left = count[i];
        // Bundle sizes go 1, 2, 4, 8, ...
        int chunk = 1;
        while (left > 0) {
            // Last bundle is whatever remains.
            int take = Math.min(chunk, left);
            left -= take;
            chunk *= 2;
            // The bundle acts like one 0/1 item.
            int bw = w[i] * take;
            long bv = (long) v[i] * take;
            // Backwards: each bundle used at most once.
            for (int c = W; c >= bw; c--) {
                if (dp[c - bw] + bv > dp[c]) dp[c] = dp[c - bw] + bv;
            }
        }
    }
    return dp[W];
}
```
(For very large constraints there is an O(N·W) monotonic-queue version; that belongs in [12 DP Optimisations](12-dp-optimisations.md).)

**The trap.** `w[i] * take` can overflow `int` if weights are large. Here bundle weight > W just skips the inner loop, but guard it with `long` if `w · count` can exceed 2·10^9.

**Follow-ups a senior interviewer asks.**
1. *"Coin Change (LC 322) and Coin Change II (LC 518) are which kind?"* Unbounded: forwards. In 518 (counting), coins must be the **outer** loop, else you count orderings (1+2 and 2+1) separately; amount outer = LC 377 Combination Sum IV, which counts orderings on purpose.

---

## 6. Practice ladder (do in order)

| # | Problem | Level | What it teaches |
|---|---|---|---|
| 1 | AtCoder DP D [Knapsack 1](https://atcoder.jp/contests/dp/tasks/dp_d) ⭐ | 🟢 | 2D table → 1D backwards |
| 2 | 416 Partition Equal Subset Sum ⭐ | 🟢 | Boolean subset sum |
| 3 | 322 Coin Change | 🟢 | Unbounded, min count, INF sentinel |
| 4 | 518 Coin Change II | 🟡 | Unbounded counting, loop order = combinations |
| 5 | 494 Target Sum ⭐ | 🟡 | Algebra → subset count, zeros |
| 6 | 1049 Last Stone Weight II ⭐ | 🟡 | Disguised partition |
| 7 | 474 Ones and Zeroes ⭐ | 🟡 | Two capacities |
| 8 | CSES [Book Shop](https://cses.fi/problemset/task/1158) ⭐ | 🟡 | 1D forced by memory |
| 9 | CSES [Money Sums](https://cses.fi/problemset/task/1745) | 🟡 | List all reachable subset sums |
| 10 | AtCoder DP E [Knapsack 2](https://atcoder.jp/contests/dp/tasks/dp_e) ⭐ | 🟡 | Swap value and weight |
| 11 | CSES [Two Sets II](https://cses.fi/problemset/task/1093) | 🔴 | Subset count mod 1e9+7, halve to avoid double count |
| 12 | 879 Profitable Schemes | 🔴 | Two dimensions, "at least P profit" capped at P |

---

## 7. Self-test

1. In 1D 0/1 knapsack, why must capacity go from W down to w?
<details><summary>Answer</summary>`dp[c]` must read `dp[c - w]` from before this item was considered. Going backwards, `dp[c - w]` (a smaller index) has not been touched yet in this pass. Going forwards, it was already updated and may include this item, so the item gets used again.</details>

2. What do you get if you run that same loop forwards?
<details><summary>Answer</summary>The unbounded knapsack: each item can be used any number of times. Forwards reads the current row, which matches the unbounded rule `dp[i][c] = max(dp[i-1][c], dp[i][c-w] + v)`.</details>

3. Does the 2D table need a backwards loop?
<details><summary>Answer</summary>No. Row `i` only reads row `i-1`, which is never overwritten. Direction only matters when old and new rows share one array.</details>

4. Reduce Target Sum to subset sum.
<details><summary>Answer</summary>`P − N = target`, `P + N = total` → `P = (total + target) / 2`. Count subsets summing to P. Return 0 if `total + target` is odd or `|target| > total`.</details>

5. Why is `dp[0] = 1` in subset counting?
<details><summary>Answer</summary>The empty subset is one way to make sum 0. Every other count is built by adding numbers to it.</details>

6. Weights up to 10^9, values up to 1000, n = 100. What table?
<details><summary>Answer</summary>`minWeight[val]` for `val` up to Σv = 10^5. Answer = largest val with `minWeight[val] ≤ W`. O(n · Σv).</details>

7. Why `Long.MAX_VALUE / 2` and not `Long.MAX_VALUE` as INF?
<details><summary>Answer</summary>`Long.MAX_VALUE + w` overflows to a negative number, which then wins every `min`. Half of max still dominates real weights but survives one addition.</details>

8. "At most c" vs "exactly c": what changes?
<details><summary>Answer</summary>Only initialisation. "At most": all cells start at 0 (empty set fits any c). "Exactly": only `dp[0]` is valid; other cells start as impossible (`false`, 0 ways, −INF for max, +INF for min).</details>

9. Count 13 copies with binary splitting. Which bundles, and why does it work?
<details><summary>Answer</summary>1, 2, 4, 6. Any k from 0 to 13 is a sum of a subset of these (0–7 from 1,2,4; 6 + 0..7 covers 6–13). So 0/1 over bundles explores every count.</details>

10. Is O(n·W) polynomial?
<details><summary>Answer</summary>No, it is pseudo-polynomial: polynomial in the value W, exponential in the number of bits needed to write W. 0/1 knapsack is NP-hard.</details>

---

## 8. Interview playbook

- Say the reduction out loud first: "Each item is take-or-skip, and the only thing the future cares about is the remaining budget. That's a knapsack."
- Check the constraints to pick the dimension: "W is 10^5, so index by capacity. If W were 10^9 with small values, I'd index by value and store min weight."
- Give the meaning sentence before code: "`dp[c]` is the best value using items so far with budget c."
- State the loop direction and *why*: "Backwards, so `dp[c-w]` is from before this item; forwards would reuse it, which is the unbounded version."
- Name the initialisation: zeros for "at most", a single base cell plus sentinels for "exactly", and why the sentinel cannot overflow.
- Give complexity as states × transition, and call it pseudo-polynomial.
- Offer the follow-up unprompted: "If you need the chosen items, I'd keep the 2D table and walk back from `dp[n][W]`."

---

## The one trap to remember

The 1D knapsack loop direction is the whole difference between "use each item once" and "use each item forever". Backwards reads the old row, so 0/1. Forwards reads the new row, so unbounded. If you can't say which one you need and why, draw the one-item table from 5.1 (w = 2, W = 6) and look: forwards gives 9, backwards gives 3.

**Next:** [Topic 3: LIS Family →](03-lis.md)
