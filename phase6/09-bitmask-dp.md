# Topic 9: Bitmask DP
### *When the state is "which items have I used?", store the answer in one int*

**Before you start:** read [00 DP From Zero](00-dp-from-zero.md) first. Quick reminder: **top-down = memoization** means recursion plus a cache. **Bottom-up = tabulation** means loops that fill a table. Every problem here is solved with the same **DP Recipe** from that lesson. Knapsack-style thinking (Topic 2) helps for the hats problem, and BFS from the graph phase helps for LC 847.

**Spot it first:** [Spotting DP → Bitmask, digit, DAG, games card](pattern-recognition.md#spot-it-cards) (n ≤ 20 is the signal).

**By the end of this lesson you will:**
- read, write and loop over bitmasks in Java without looking anything up;
- know the signal for bitmask DP (n ≤ 20) and the reason behind that number;
- solve the three classic shapes: `dp[mask]`, `dp[mask][last]` (the TSP shape) and "loop over the *other* thing, mask over the small thing" (the hats trick);
- rebuild the actual answer (not just its cost) from a parent table;
- know what broken-profile DP is and why it solves the tiling problem.

---

## 1. The idea in everyday words

You are packing for a trip and you have 4 things: passport, charger, jacket, snacks. At any moment, someone could ask you "what have you packed so far?". You could answer with a list. Or you could answer with four yes/no switches:

```
snacks  jacket  charger  passport
  0       1       0        1        → "passport and jacket are packed"
```

Four switches in a row is just a binary number: `0101` = 5. So the whole "what have I packed?" question fits in **one small integer**.

Now think about why this matters for DP. Many problems are "choose an order" or "split into groups" problems. Trying every order of 15 items is 15! ≈ 1.3 trillion. But often the future does **not** care about the *order* you used things in. It only cares about *which* things are already used (and maybe where you are standing now). There are only 2^15 = 32,768 different "which things are used" sets. That drop from n! to 2^n is the whole reason bitmask DP exists.

> **The one sentence:** if the future only depends on *which* items are used (not the order you used them), make that set the DP state and store it as an int.

```mermaid
flowchart LR
    A["Try every order: n! paths"] --> B["Notice: future only needs the SET of used items"]
    B --> C["State = mask (an int with n bits)"]
    C --> D["Only 2^n states"]
    D --> E["Cost = 2^n x work per state"]
```

---

## 2. Bitmask primer (read slowly, this is the only new skill)

### 2.1 A set as an int

Number the items `0, 1, 2, ..., n-1`. Item `i` is "in the set" when **bit i** of the int is 1. Bit 0 is the rightmost bit.

| Set | Binary (bits 3 2 1 0) | Int value |
|---|---|---|
| { } (empty) | `0000` | 0 |
| {0} | `0001` | 1 |
| {1} | `0010` | 2 |
| {0, 1} | `0011` | 3 |
| {2} | `0100` | 4 |
| {0, 2, 3} | `1101` | 13 |
| {0, 1, 2, 3} (everything) | `1111` | 15 = 2^4 − 1 |

So "all n items" is `(1 << n) - 1`, and every possible set is one of the ints `0, 1, ..., (1 << n) - 1`.

### 2.2 The operators you need

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| `1 << i` | left shift | an int with only bit i on | `1 << 2` = `0100` = 4 |
| `a \| b` | bitwise OR | bit on if on in either | `0101 \| 0010` = `0111` |
| `a & b` | bitwise AND | bit on only if on in both | `0101 & 0100` = `0100` |
| `~a` | bitwise NOT | flips every bit | `~0100` = `...1011` |
| `a ^ b` | bitwise XOR | bit on if on in exactly one | `0101 ^ 0001` = `0100` |
| `Integer.bitCount(m)` | population count ("popcount") | how many bits are on = set size | `bitCount(0b1101)` = 3 |
| `m & -m` | lowest set bit | keeps only the rightmost 1 | `0110 & -0110` = `0010` |
| `m & (m - 1)` | drop lowest bit | removes the rightmost 1 | `0110` → `0100` |
| `Integer.numberOfTrailingZeros(m)` | index of lowest set bit | which item that lowest 1 is | `ntz(0b0100)` = 2 |

The four moves on a set:

| Move | Code | Why it works |
|---|---|---|
| Add item i | `mask \| (1 << i)` | OR turns bit i on, leaves the rest alone |
| Is item i in? | `(mask & (1 << i)) != 0` | AND keeps only bit i; non-zero means it was on |
| Remove item i | `mask & ~(1 << i)` | `~(1 << i)` is "all ones except bit i" |
| Flip item i | `mask ^ (1 << i)` | XOR with 1 flips a bit |

> **Java precedence trap:** `mask & 1 << i != 0` does NOT mean what you think. `!=` binds tighter than `&`. Always write the full brackets: `(mask & (1 << i)) != 0`.

### 2.3 Primer code (run it once and look at the output)

```java
public void bitPrimer() {
    // The set {0, 2, 3} as a mask: bits 0, 2 and 3 are on -> binary 1101 = 13
    int mask = 0;
    // Add item 0: OR with a 1 shifted to position 0
    mask = mask | (1 << 0);
    // Add items 2 and 3 the same way
    mask = mask | (1 << 2);
    mask = mask | (1 << 3);
    System.out.println("mask = " + mask + " = " + Integer.toBinaryString(mask));
    // Check item 2: AND with its bit; a non-zero result means "present"
    boolean hasTwo = (mask & (1 << 2)) != 0;
    System.out.println("has 2? " + hasTwo);
    // Remove item 3: AND with everything except bit 3
    mask = mask & ~(1 << 3);
    System.out.println("after removing 3: " + Integer.toBinaryString(mask));
    // Toggle item 1: XOR flips one bit
    mask = mask ^ (1 << 1);
    System.out.println("after toggling 1: " + Integer.toBinaryString(mask));
    // Size of the set = number of 1 bits
    System.out.println("size = " + Integer.bitCount(mask));
    // Lowest set bit: x & -x keeps only the rightmost 1
    System.out.println("lowest bit = " + Integer.toBinaryString(mask & -mask));
    // Loop over every subset of a 3-item universe: masks 0 .. 2^3 - 1
    int n = 3;
    for (int s = 0; s < (1 << n); s++) {
        System.out.print(Integer.toBinaryString(s) + " ");
    }
    System.out.println();
    // Loop over every non-empty sub-mask of 1011 (largest first)
    int m = 0b1011;
    for (int sub = m; sub > 0; sub = (sub - 1) & m) {
        System.out.print(Integer.toBinaryString(sub) + " ");
    }
    System.out.println();
}
```

Real output:

```
mask = 13 = 1101
has 2? true
after removing 3: 101
after toggling 1: 111
size = 3
lowest bit = 1
0 1 10 11 100 101 110 111
1011 1010 1001 1000 11 10 1
```

### 2.4 Looping over sub-masks

The line `for (int sub = m; sub > 0; sub = (sub - 1) & m)` visits every non-empty subset of `m`, from largest to smallest. Why: `sub - 1` turns the lowest 1 into 0 and all bits below it into 1. Then `& m` throws away bits that are not in `m`. The result is "the next smaller number made only of `m`'s bits".

If you loop over every mask and, inside, over every sub-mask of that mask, the total work is **3^n**, not 4^n. (Each item is in one of three states: not in mask, in mask but not in sub, in both.) 3^15 ≈ 14 million is fine. 3^20 ≈ 3.5 billion is not.

### 2.5 Why "n ≤ 20" is the signal

| n | 2^n | 2^n · n | n! |
|---|---|---|---|
| 10 | 1,024 | ~10^4 | 3.6 million |
| 15 | 32,768 | ~5 × 10^5 | 1.3 × 10^12 |
| 20 | ~10^6 | ~2 × 10^7 | 2.4 × 10^18 |
| 25 | ~3.4 × 10^7 | ~8 × 10^8 | way too big |

A judge does roughly 10^8 simple steps per second. With n = 20, `2^n · n` ≈ 2 × 10^7 fits easily, and even `2^n · n^2` ≈ 4 × 10^8 squeaks by in Java with tight loops. At n = 25 it stops fitting. So when a constraint says **n ≤ 12, 15, 16, 18 or 20**, while other inputs are large, the problem setter is almost shouting "bitmask".

Memory check: `int[1 << 20]` is 4 MB, fine. `int[1 << 20][20]` is 80 MB, often too much. `int[1 << 16][16]` is 4 MB, fine.

---

## 3. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| mask | bitmask | an int whose bits say which items are in a set | `0b101` = items {0, 2} |
| full mask | all-items mask | the set of everything | `(1 << n) - 1` |
| popcount | population count | number of 1 bits = set size | `Integer.bitCount(7)` = 3 |
| sub-mask | subset of a mask | a mask whose bits are all inside another | `0b001` is a sub-mask of `0b101` |
| `dp[mask]` | set-only state | answer depends only on which items are used | partition into buckets |
| `dp[mask][last]` | TSP-style state | which items are used + where we are now | shortest route through cities |
| TSP | Travelling Salesman Problem | cheapest route visiting every city once | 4 cities, 80 total |
| push DP | forward transition | from a known state, update the states it leads to | `dp[mask \| bit] += dp[mask]` |
| pull DP | backward transition | a state reads the states it comes from | `dp[mask] = min over i of dp[mask without i]` |
| broken profile | cell-by-cell profile DP | mask = which cells on the "frontier" are already filled | domino tilings |
| parent table | reconstruction table | remembers the choice that gave each best value | rebuild the superstring |

---

## 4. How to recognise a bitmask DP problem

**Strong signals**
- One dimension is tiny: n ≤ 20 (often ≤ 16) while other numbers can be big.
- "Visit every node/city exactly once", "use each item exactly once", "assign each person a different X".
- "Split into k groups" with small n, where greedy fails.
- Brute force is "try all orders" (n!) but the future only cares *which* items are used.
- A game where players take items from a shared pool of ≤ 20 items.
- Grid tiling with one side ≤ 10 (broken profile).

**Anti-signals**
- n up to 1000 or more on the thing you would put in a mask. Bitmask is dead, look for another state.
- Order matters in a way that can't be summed up by "last item" (then you may need more state, or a different idea).
- Items are identical. Then a count (`int`) is enough, no need for a set.
- The two "small" things are swapped: 40 hats and 10 people. Put the **smaller** one in the mask (Problem 6).

---

## 5. The patterns

| # | Pattern | State | Transition | Cost | Example |
|---|---|---|---|---|---|
| B1 | Set only | `dp[mask]` | add one unused item | 2^n · n | 698 Partition, 464 Can I Win |
| B2 | Assign in order | `dp[mask]`, row = `bitCount(mask)` | person `bitCount(mask)` picks an unused item | 2^n · n | AtCoder O Matching, 526 Beautiful Arrangement |
| B3 | Path / TSP | `dp[mask][last]` | go from `last` to an unused `next` | 2^n · n^2 | TSP, 943 Superstring |
| B4 | BFS over (node, mask) | `seen[node][mask]` | walk one edge, add node to mask | 2^n · edges | 847 Shortest Path Visiting All Nodes |
| B5 | Iterate the big thing, mask the small | `dp[mask]` over items | item h goes to one person or nobody | items · 2^n · n | 1434 Hats |
| B6 | Pair state | `dp[mask] = (groups, open group weight)` | item joins open group or opens a new one | 2^n · n | CSES Elevator Rides, 1986 Work Sessions |
| B7 | Sub-mask enumeration | `dp[mask] = best over sub ⊆ mask` | split off one sub-mask | 3^n | 2305 Fair Distribution of Cookies |
| B8 | Broken profile | `dp[mask]` per cell | place a piece at the current cell | n · m · 2^n | CSES Counting Tilings |

**The standard loop order for push DP:** `for mask = 0 .. full` works because adding a bit always makes the int bigger. So every state is finished before we push from it.

---

## Worked problems

> Read **Problem** and **Think it through**, then stop and try it yourself. Only then read the code.

### W1. Partition to K Equal Sum Subsets (LC 698) · Pattern B1

**Problem.** Given `nums` (up to 16 positive ints) and `k`, can you split all numbers into `k` groups with equal sums? Example: `[4,3,2,3,5,2,1]`, `k = 4` → `true` (`{5}, {1,4}, {2,3}, {2,3}`). `[1,2,3,4]`, `k = 3` → `false`.

**Think it through (DP Recipe).**
1. **Brute force:** each bucket must reach `target = total / k`. Take numbers one by one and try every bucket. That's k^n.
2. **State:** fill buckets *one at a time*. Then the only thing that matters is *which numbers are used*. Why? Every closed bucket holds exactly `target`. So the open bucket holds `sum(used) % target`. The mask decides everything.
3. **Meaning sentence:** **`fill[mask]` = how full the open bucket is after using exactly the numbers in `mask`, or −1 if no valid way to use those numbers exists.**
4. **Transition:** last decision = "which unused number goes into the open bucket next?". It must not overflow: `fill + nums[i] <= target`. If it hits `target` exactly, the bucket closes and the next one starts at 0. That's `(fill + nums[i]) % target`.
5. **Base case:** `fill[0] = 0`.
6. **Order:** a mask plus one bit is a bigger int, so `mask = 0, 1, 2, ...` works.
7. **Answer:** `fill[full] == 0`.
8. **Complexity:** 2^n states × n per state = O(2^n · n).

**Step 1: brute force.**

```java
public boolean canPartitionBrute(int[] nums, int k) {
    // Add up all numbers
    int total = 0;
    for (int x : nums) {
        total += x;
    }
    // If the total does not split evenly, no answer exists
    if (total % k != 0) {
        return false;
    }
    // Each bucket must end at exactly this sum
    int target = total / k;
    // buckets[b] = how full bucket b is right now
    int[] buckets = new int[k];
    return place(nums, 0, buckets, target);
}

private boolean place(int[] nums, int i, int[] buckets, int target) {
    // Every number placed, no bucket overflowed, total = k * target -> all buckets are full
    if (i == nums.length) {
        return true;
    }
    // Last decision: which bucket gets nums[i]?
    for (int b = 0; b < buckets.length; b++) {
        if (buckets[b] + nums[i] <= target) {
            buckets[b] += nums[i];
            if (place(nums, i + 1, buckets, target)) {
                return true;
            }
            // Undo and try the next bucket
            buckets[b] -= nums[i];
        }
    }
    return false;
}
```

**Step 2: top-down (memo).** The memo is a `Boolean[]` so `null` can mean "not computed yet". `fill` is passed along, but it is not part of the key, since the mask already decides it.

```java
public boolean canPartitionKSubsets(int[] nums, int k) {
    int total = 0;
    for (int x : nums) {
        total += x;
    }
    if (total % k != 0) {
        return false;
    }
    int target = total / k;
    int n = nums.length;
    // memo[mask]: null = not computed yet, TRUE/FALSE = known answer
    Boolean[] memo = new Boolean[1 << n];
    return canFinish(0, 0, nums, target, memo);
}

// mask = numbers already used; fill = sum inside the bucket we are filling now
private boolean canFinish(int mask, int fill, int[] nums, int target, Boolean[] memo) {
    int n = nums.length;
    // All numbers used: every closed bucket hit target exactly
    if (mask == (1 << n) - 1) {
        return true;
    }
    if (memo[mask] != null) {
        return memo[mask];
    }
    for (int i = 0; i < n; i++) {
        // Skip numbers already in the mask
        if ((mask & (1 << i)) != 0) {
            continue;
        }
        // Never overflow the current bucket
        if (fill + nums[i] > target) {
            continue;
        }
        // When the bucket hits target exactly, % turns fill back to 0 = start a new bucket
        int nextFill = (fill + nums[i]) % target;
        if (canFinish(mask | (1 << i), nextFill, nums, target, memo)) {
            memo[mask] = true;
            return true;
        }
    }
    memo[mask] = false;
    return false;
}
```

**Step 3: bottom-up.** `-1` is a safe sentinel because a real fill is always between `0` and `target - 1`.

```java
public boolean canPartitionBottomUp(int[] nums, int k) {
    int total = 0;
    for (int x : nums) {
        total += x;
    }
    if (total % k != 0) {
        return false;
    }
    int target = total / k;
    int n = nums.length;
    int full = (1 << n) - 1;
    // fill[mask] = sum in the open bucket after using mask; -1 = this mask is not reachable
    int[] fill = new int[1 << n];
    Arrays.fill(fill, -1);
    // Nothing used, empty bucket
    fill[0] = 0;
    // A superset is always a bigger number, so increasing order is a valid order
    for (int mask = 0; mask <= full; mask++) {
        if (fill[mask] == -1) {
            continue;
        }
        for (int i = 0; i < n; i++) {
            if ((mask & (1 << i)) != 0) {
                continue;
            }
            if (fill[mask] + nums[i] > target) {
                continue;
            }
            fill[mask | (1 << i)] = (fill[mask] + nums[i]) % target;
        }
    }
    // Reachable full mask always has fill 0, so this checks reachability
    return fill[full] == 0;
}
```

**Step 4: space optimisation.** There is nothing to drop here. A mask can be reached from any smaller mask, not just from "the previous row", so all 2^n entries must stay. This is normal for bitmask DP: the `2^n` array *is* the minimum. The real speed-ups are pruning: sort `nums` descending, and return `false` early if any number is bigger than `target`.

**Dry run.** `nums = [1, 2, 3, 4]`, `k = 2`, `target = 5`. Mask bits are written `b3 b2 b1 b0` (bit i = `nums[i]`). Real program output:

| mask | numbers used | fill |
|---|---|---|
| 0000 | — | 0 |
| 0001 | 1 | 1 |
| 0011 | 1, 2 | 3 |
| 0101 | 1, 3 | 4 |
| 0110 | 2, 3 | 0 (bucket closed at 5) |
| 1001 | 1, 4 | 0 (closed) |
| 1010 | 2, 4 | −1 (6 > 5, never reachable) |
| 1100 | 3, 4 | −1 (7 > 5) |
| 1101 | 1, 3, 4 | 3 |
| 1110 | 2, 3, 4 | 4 |
| 1111 | all | **0 → true** ({1,4} and {2,3}) |

**Complexity.** O(2^n · n) time, O(2^n) space. With n = 16: about 10^6 steps.

**The trap.** Putting `fill` in the state as a second dimension (`dp[mask][fill]`). It works, but it's wasted memory: fill is a function of mask. Ask "is this extra variable already decided by the others?" before adding it.

**Follow-ups a senior interviewer asks.**
- *Why not greedy (biggest number into the emptiest bucket)?* `[6,6,5,5,2]`, `k = 2`, target 12: greedy puts 6 and 5 in each bucket (11 and 11), and the 2 fits nowhere. The real answer is `{6,6}` and `{5,5,2}`. Greedy has no proof; the DP does.
- *n = 30?* Bitmask is out (10^9 states). Use backtracking over buckets with pruning (sort descending, skip a bucket with the same fill as one you already tried).
- *Return the groups, not just true/false?* Store which number was added last for each reachable mask and walk back.

---

### W2. Can I Win (LC 464) · Pattern B1 (game)

**Problem.** Two players take turns picking a number from `1..maxChoosableInteger` (≤ 20) without reuse. The running total starts at 0. Whoever makes the total reach `desiredTotal` or more wins. Both play perfectly. Does the first player win? Example: `(10, 11)` → `false`. `(10, 0)` → `true`. `(10, 1)` → `true`.

**Think it through (DP Recipe).**
1. **Brute force:** try every number; I win if some move leaves my opponent in a losing position. That's n! orders.
2. **State:** the set of numbers used. The remaining target is `desiredTotal − sum(used)`, so the mask decides it. Whose turn it is doesn't matter either: we always ask "does *the player about to move* win?".
3. **Meaning sentence:** **`win[mask]` = true if the player about to move, when the numbers in `mask` are gone, can force a win.**
4. **Transition:** I win if there is an unused `x` with `x >= remaining` (I win now), or with `win[mask | bit(x)] == false` (my opponent is stuck in a losing spot).
5. **Base case:** no move available → the mover loses (false). That falls out of the loop naturally.
6. **Order:** `win[mask]` reads bigger masks, so loop `mask` from big to small (or memoize).
7. **Answer:** `win[0]`.
8. **Complexity:** 2^20 states × 20 = 2 × 10^7.

Two quick checks before any DP: `desiredTotal <= 0` → first player already won. `1 + 2 + ... + n < desiredTotal` → nobody can ever reach it → `false` (the DP would wrongly say "the mover loses when moves run out", which is a different game).

**Step 1: brute force.**

```java
public boolean canIWinBrute(int maxChoosableInteger, int desiredTotal) {
    // Nothing to reach: the first player has already won
    if (desiredTotal <= 0) {
        return true;
    }
    // Even all numbers together do not reach the total: nobody can win
    int sumAll = maxChoosableInteger * (maxChoosableInteger + 1) / 2;
    if (sumAll < desiredTotal) {
        return false;
    }
    boolean[] used = new boolean[maxChoosableInteger + 1];
    return moverWins(used, desiredTotal);
}

// Does the player about to move win, with `remaining` still needed?
private boolean moverWins(boolean[] used, int remaining) {
    for (int x = 1; x < used.length; x++) {
        if (used[x]) {
            continue;
        }
        // Taking x reaches the total right now
        if (x >= remaining) {
            return true;
        }
        used[x] = true;
        boolean opponentWins = moverWins(used, remaining - x);
        used[x] = false;
        // A move that leaves the opponent in a losing spot wins for us
        if (!opponentWins) {
            return true;
        }
    }
    return false;
}
```

**Step 2: top-down (memo).**

```java
public boolean canIWin(int maxChoosableInteger, int desiredTotal) {
    if (desiredTotal <= 0) {
        return true;
    }
    int sumAll = maxChoosableInteger * (maxChoosableInteger + 1) / 2;
    if (sumAll < desiredTotal) {
        return false;
    }
    // Bit (x - 1) is on when number x has been taken
    Boolean[] memo = new Boolean[1 << maxChoosableInteger];
    return moverWinsMemo(0, desiredTotal, maxChoosableInteger, memo);
}

// remaining is fully decided by mask, so mask alone is the memo key
private boolean moverWinsMemo(int mask, int remaining, int maxNum, Boolean[] memo) {
    if (memo[mask] != null) {
        return memo[mask];
    }
    for (int x = 1; x <= maxNum; x++) {
        int bit = 1 << (x - 1);
        if ((mask & bit) != 0) {
            continue;
        }
        if (x >= remaining) {
            memo[mask] = true;
            return true;
        }
        if (!moverWinsMemo(mask | bit, remaining - x, maxNum, memo)) {
            memo[mask] = true;
            return true;
        }
    }
    memo[mask] = false;
    return false;
}
```

**Step 3: bottom-up.** We precompute `taken[mask]` (sum of the mask) with the "drop the lowest bit" trick, then fill `win` from the full mask down.

```java
public boolean canIWinBottomUp(int maxChoosableInteger, int desiredTotal) {
    if (desiredTotal <= 0) {
        return true;
    }
    int n = maxChoosableInteger;
    if (n * (n + 1) / 2 < desiredTotal) {
        return false;
    }
    int size = 1 << n;
    // taken[mask] = sum of the numbers in mask
    int[] taken = new int[size];
    for (int mask = 1; mask < size; mask++) {
        // Index of the lowest set bit; that bit stands for number low + 1
        int low = Integer.numberOfTrailingZeros(mask);
        // mask without its lowest bit is smaller, so it is already filled
        taken[mask] = taken[mask & (mask - 1)] + low + 1;
    }
    // win[mask] = true if the player to move from mask wins
    boolean[] win = new boolean[size];
    // win[mask] needs win[bigger mask], so go from big masks down to 0
    for (int mask = size - 1; mask >= 0; mask--) {
        int remaining = desiredTotal - taken[mask];
        for (int x = 1; x <= n; x++) {
            int bit = 1 << (x - 1);
            if ((mask & bit) != 0) {
                continue;
            }
            if (x >= remaining || !win[mask | bit]) {
                win[mask] = true;
                break;
            }
        }
    }
    return win[0];
}
```

**Step 4: space optimisation.** Same as W1: the whole `2^n` table is needed. One real saving: the `taken` array can be dropped by passing `remaining` in the recursion (the memo version already does).

**Dry run.** `maxChoosableInteger = 3`, `desiredTotal = 4`. Bit `x−1` = number x. Real program output (computed from big masks down):

| mask | numbers gone | remaining | win? | why |
|---|---|---|---|---|
| 111 | 1,2,3 | −2 | false | no moves (never reached in real play) |
| 110 | 2,3 | −1 | true | take 1 ≥ −1 |
| 101 | 1,3 | 0 | true | take 2 |
| 100 | 3 | 1 | true | take 1 ≥ 1 |
| 011 | 1,2 | 1 | true | take 3 |
| 010 | 2 | 2 | true | take 3 |
| 001 | 1 | 3 | true | take 3 |
| 000 | — | 4 | **false** | every move (→001, 010, 100) gives the opponent a winning spot |

**Complexity.** O(2^n · n) time, O(2^n) space.

**The trap.** Forgetting the `sumAll < desiredTotal` check. Without it, `(5, 50)` returns "the second player wins", but really nobody wins, and LC expects `false` for the first player. Second trap: memo keyed on `(mask, remaining)` as a `String` in a `HashMap`. It's correct but very slow; `remaining` is decided by the mask.

**Follow-ups a senior interviewer asks.**
- *Why can we ignore whose turn it is?* The game is symmetric. Both players have the same moves and the same goal, so "player to move" is the only view we need.
- *What if numbers can be reused?* Then the state is just `remaining`, a 1D DP, no mask at all.
- *This is the general recipe for "take from a shared pool of ≤ 20" games.* Topic 11 (games) uses the same win/lose rule.

---

### W3. Matching (AtCoder DP Contest O) · Pattern B2

**Problem.** `n ≤ 21` men and `n` women. `a[i][j] = 1` if man `i` and woman `j` are compatible. Count the ways to make `n` pairs, every pair compatible, modulo 10^9+7. Example: `[[0,1,1],[1,0,1],[1,1,1]]` → 3.

**Think it through (DP Recipe).**
1. **Brute force:** man 0 tries every free compatible woman, then man 1, ... That's n! = 5 × 10^19 for n = 21.
2. **State:** match men **in order** 0, 1, 2, .... If the set of taken women has size `k`, then men `0..k-1` are done and man `k` picks next. So the mask alone is enough; the man is `bitCount(mask)`.
3. **Meaning sentence:** **`dp[mask]` = number of ways to pair men `0 .. bitCount(mask)−1` with exactly the women in `mask`.**
4. **Transition (push):** from `mask`, man `bitCount(mask)` picks a free compatible woman `w`: `dp[mask | bit(w)] += dp[mask]`.
5. **Base case:** `dp[0] = 1` (one way to pair nobody).
6. **Order:** increasing mask.
7. **Answer:** `dp[full]`.
8. **Complexity:** 2^21 × 21 ≈ 4.4 × 10^7. Fine.

**Top-down.** The memo sentinel is `-1`, safe because real answers are 0..MOD−1. Note `0` is a real answer here, so `0` can't be the "not computed" marker.

```java
static final int MOD = 1_000_000_007;

// compatible[i][j] == 1 when man i and woman j may pair
public int countMatchingsMemo(int[][] compatible) {
    int n = compatible.length;
    // memo[mask] = -1 means "not computed"; real answers are 0..MOD-1
    int[] memo = new int[1 << n];
    Arrays.fill(memo, -1);
    return ways(0, compatible, memo);
}

// mask = women already taken; the next man is popcount(mask)
private int ways(int mask, int[][] compatible, int[] memo) {
    int n = compatible.length;
    // man = how many women are taken = which man picks next
    int man = Integer.bitCount(mask);
    if (man == n) {
        return 1;
    }
    if (memo[mask] != -1) {
        return memo[mask];
    }
    long total = 0;
    for (int woman = 0; woman < n; woman++) {
        if (compatible[man][woman] == 1 && (mask & (1 << woman)) == 0) {
            total += ways(mask | (1 << woman), compatible, memo);
        }
    }
    memo[mask] = (int) (total % MOD);
    return memo[mask];
}
```

**Bottom-up.**

```java
public int countMatchings(int[][] compatible) {
    int n = compatible.length;
    // dp[mask] = ways to pair men 0..popcount(mask)-1 with exactly the women in mask
    int[] dp = new int[1 << n];
    dp[0] = 1;
    for (int mask = 0; mask < (1 << n); mask++) {
        if (dp[mask] == 0) {
            continue;
        }
        int man = Integer.bitCount(mask);
        if (man == n) {
            continue;
        }
        for (int woman = 0; woman < n; woman++) {
            if (compatible[man][woman] == 1 && (mask & (1 << woman)) == 0) {
                int next = mask | (1 << woman);
                dp[next] = (dp[next] + dp[mask]) % MOD;
            }
        }
    }
    return dp[(1 << n) - 1];
}
```

On AtCoder you read `n` and the matrix with a `Scanner`/`BufferedReader` in `main` and print `countMatchings(a)`.

**Dry run.** The example above. Real output:

| mask (women) | man who picks next | dp |
|---|---|---|
| 000 | 0 | 1 |
| 001 | 1 | 0 (man 0 can't take woman 0) |
| 010 | 1 | 1 |
| 100 | 1 | 1 |
| 011 | 2 | 1 |
| 101 | 2 | 1 |
| 110 | 2 | 1 |
| 111 | — | **3** |

**Complexity.** O(2^n · n) time, O(2^n) space.

**The trap.** Using `dp[i][mask]` with an explicit man index `i`. It's 21× more memory (2^21 × 22 ints ≈ 180 MB) and the extra index is already `bitCount(mask)`. Second trap: forgetting `% MOD` inside the loop.

**Follow-ups a senior interviewer asks.**
- *Why does fixing the order of men not lose any matchings?* Every perfect matching gives exactly one woman to each man. Listing it "man 0's woman, man 1's woman, ..." is one unique path through the DP. No double counting, nothing missed.
- *Maximum-weight matching instead of count?* Same state, replace `+=` with `max`. (For big n, the Hungarian algorithm.)
- *Same shape on LC:* 526 Beautiful Arrangement (position `bitCount(mask)+1` takes number i if divisible either way).

---

### W4. Shortest Path Visiting All Nodes (LC 847) · Pattern B4

**Problem.** An undirected connected graph with `n ≤ 12` nodes. Return the length of the shortest walk that visits every node. You may start and end anywhere, revisit nodes and reuse edges. Example: `[[1,2,3],[0],[0],[0]]` → 4 (walk 1-0-2-0-3).

**Think it through (DP Recipe).**
1. **Brute force:** try all walks. Walks can repeat nodes, so there's no natural limit. Hopeless.
2. **State:** where am I, and which nodes have I seen? `(node, mask)`. Two walks that end in the same `(node, mask)` have identical futures.
3. **Meaning sentence:** **`dist(node, mask)` = fewest edges in a walk that ends at `node` and has visited exactly the nodes in `mask`.**
4. **Transition:** walk one edge `node → next`; the new state is `(next, mask | bit(next))`, one step longer.
5. **Base cases:** `(i, {i})` at distance 0 for every `i` (we may start anywhere).
6. **Order:** every edge costs 1, so **BFS** handles the order for us. BFS visits states in distance order. Revisits mean the state graph has cycles, which is why plain DP loops don't work here and BFS does.
7. **Answer:** the first time BFS pops any state with `mask == full`.
8. **Complexity:** n · 2^n states, each scans its edges: O(2^n · n^2) worst case. For n = 12: ~600,000.

```java
public int shortestPathLength(int[][] graph) {
    int n = graph.length;
    int full = (1 << n) - 1;
    // seen[node][mask]: did we already queue the state "standing at node, having visited mask"?
    boolean[][] seen = new boolean[n][1 << n];
    // Each queue entry is {node, mask}
    ArrayDeque<int[]> queue = new ArrayDeque<>();
    // Multi-source start: we may begin at any node, at distance 0
    for (int i = 0; i < n; i++) {
        queue.add(new int[]{i, 1 << i});
        seen[i][1 << i] = true;
    }
    int steps = 0;
    while (!queue.isEmpty()) {
        // Process one BFS layer = all states at distance `steps`
        int layer = queue.size();
        for (int t = 0; t < layer; t++) {
            int[] state = queue.poll();
            int node = state[0];
            int mask = state[1];
            // BFS reaches states in distance order, so the first full mask is the shortest
            if (mask == full) {
                return steps;
            }
            for (int next : graph[node]) {
                int nextMask = mask | (1 << next);
                if (!seen[next][nextMask]) {
                    seen[next][nextMask] = true;
                    queue.add(new int[]{next, nextMask});
                }
            }
        }
        steps++;
    }
    // Graph is connected per constraints, so we never get here
    return -1;
}
```

**Dry run.** The example. Each line is one BFS layer: `(node, mask)`. Real program output:

| steps | states in this layer |
|---|---|
| 0 | (0,0001) (1,0010) (2,0100) (3,1000) |
| 1 | (1,0011) (2,0101) (3,1001) (0,0011) (0,0101) (0,1001) |
| 2 | (2,0111) (3,1011) (1,0111) (3,1101) (1,1011) (2,1101) |
| 3 | (0,0111) (0,1011) (0,1101) |
| 4 | (3,**1111**) ... → answer **4** |

**Complexity.** O(2^n · n^2) time, O(2^n · n) space.

**The trap.** A `seen` array indexed by `node` only. That forbids revisiting node 0, but the answer *needs* to pass through node 0 three times. The visited marker must be the full state `(node, mask)`.

**Follow-ups a senior interviewer asks.**
- *Weighted edges?* BFS is no longer right. Either run Dijkstra on `(node, mask)`, or compute all-pairs shortest paths (Floyd–Warshall) and then run the TSP DP below on that distance matrix. (Our tests check exactly this: BFS result = TSP-DP over BFS distances, 1500 random graphs.)
- *Why multi-source BFS?* "Start anywhere" = all start states at distance 0. Putting all of them in the queue at once is the same as adding a fake super-source.

---

### W5. Classic TSP: cheapest round trip (Held–Karp) · Pattern B3

**Problem.** `n` cities (n ≤ 16), `cost[i][j]` to travel from i to j. Start at city 0, visit every city exactly once, return to 0. Minimum total cost. Example: `cost = [[0,10,15,20],[10,0,35,25],[15,35,0,30],[20,25,30,0]]` → 80 (0→1→3→2→0 = 10+25+30+15).

This is the shape from the Java guide. It's the template for every "order a set of items, cost depends on neighbours" problem.

**Think it through (DP Recipe).**
1. **Brute force:** try all (n−1)! orders.
2. **State:** the future depends on which cities are visited **and where I stand now**. Mask alone is not enough: the cost of the next hop depends on the current city.
3. **Meaning sentence:** **`dp[mask][last]` = cheapest path that starts at 0, visits exactly the cities in `mask`, and ends at `last`.**
4. **Transition (push):** from `(mask, last)`, go to an unvisited `next`: `dp[mask | bit(next)][next] = min(itself, dp[mask][last] + cost[last][next])`.
5. **Base case:** `dp[{0}][0] = 0`. Everything else is `INF`.
6. **Order:** increasing mask.
7. **Answer:** `min over last of dp[full][last] + cost[last][0]`.
8. **Complexity:** 2^n · n states × n transitions = O(2^n · n^2). For n = 16: ~1.7 × 10^7.

**Sentinel choice.** `INF = Integer.MAX_VALUE / 2`. We never add to an `INF` state (we `continue` past it), but if you forget that check, `MAX_VALUE + cost` would overflow to a negative number and become the "best". Half of MAX_VALUE leaves room for one addition without overflow.

**Top-down.** Here the recursion is "cost to *finish* from here", so it reads naturally as "standing at last, having visited mask, what's the cheapest way home?".

```java
// Big enough to mean "impossible", small enough that INF + INF still fits in an int
static final int INF = Integer.MAX_VALUE / 2;

// Cheapest round trip that starts at city 0, visits every city once, and returns to 0
public int tspMemo(int[][] cost) {
    int n = cost.length;
    int[][] memo = new int[1 << n][n];
    for (int[] row : memo) {
        Arrays.fill(row, -1);
    }
    // Start: only city 0 visited, standing at 0
    return bestFinish(1, 0, cost, memo);
}

// Cheapest way to visit the cities missing from mask and then go home, standing at last
private int bestFinish(int mask, int last, int[][] cost, int[][] memo) {
    int n = cost.length;
    if (mask == (1 << n) - 1) {
        // All visited: just go home
        return cost[last][0];
    }
    if (memo[mask][last] != -1) {
        return memo[mask][last];
    }
    int best = INF;
    for (int next = 0; next < n; next++) {
        if ((mask & (1 << next)) != 0) {
            continue;
        }
        int candidate = cost[last][next] + bestFinish(mask | (1 << next), next, cost, memo);
        best = Math.min(best, candidate);
    }
    memo[mask][last] = best;
    return best;
}
```

**Bottom-up.**

```java
public int tsp(int[][] cost) {
    int n = cost.length;
    int full = (1 << n) - 1;
    // dp[mask][last] = cheapest path from 0 that visits exactly mask and ends at last
    int[][] dp = new int[1 << n][n];
    for (int[] row : dp) {
        Arrays.fill(row, INF);
    }
    // Base: at city 0, only city 0 visited, cost 0
    dp[1][0] = 0;
    for (int mask = 1; mask <= full; mask++) {
        // Every valid path contains city 0
        if ((mask & 1) == 0) {
            continue;
        }
        for (int last = 0; last < n; last++) {
            if (dp[mask][last] == INF) {
                continue;
            }
            // Push forward: extend the path by one unvisited city
            for (int next = 0; next < n; next++) {
                if ((mask & (1 << next)) != 0) {
                    continue;
                }
                int nextMask = mask | (1 << next);
                int candidate = dp[mask][last] + cost[last][next];
                if (candidate < dp[nextMask][next]) {
                    dp[nextMask][next] = candidate;
                }
            }
        }
    }
    // Close the loop: from every possible last city, return to 0
    int best = INF;
    for (int last = 0; last < n; last++) {
        if (dp[full][last] < INF) {
            best = Math.min(best, dp[full][last] + cost[last][0]);
        }
    }
    return best;
}
```

**Dry run.** The example. After the loops, the row `dp[1111]` (all cities, real output) and the closing step:

| last | dp[1111][last] | + cost[last][0] | total |
|---|---|---|---|
| 0 | INF | — | — |
| 1 | 70 (0→2→3→1 = 15+30+25) | 10 | 80 |
| 2 | 65 (0→1→3→2 = 10+25+30) | 15 | **80** |
| 3 | 75 (0→1→2→3 or 0→2→1→3 = 75) | 20 | 95 |

Answer **80**.

**Complexity.** O(2^n · n^2) time, O(2^n · n) space.

**The trap.** Two bugs show up all the time. (1) `dp[mask][last]` for a `last` not in `mask`. Never valid; skip it. (2) Starting with `dp[1 << i][i] = 0` for every i *and* adding `cost[last][0]` at the end. That's mixing "start anywhere" (path) with "start at 0" (cycle). Decide which problem you're solving.

**Follow-ups a senior interviewer asks.**
- *Path that can start and end anywhere?* Base `dp[1 << i][i] = 0` for all i; answer `min over last of dp[full][last]`, no closing edge.
- *Print the route?* Keep `parent[mask][last]`, exactly as in W7.
- *n = 40?* Held–Karp is out. Meet-in-the-middle sometimes, otherwise approximations / branch-and-bound. TSP is NP-hard: 2^n · n^2 is the best known exact shape.

---

### W6. Number of Ways to Wear Different Hats to Each Other (LC 1434) · Pattern B5

**Problem.** `n ≤ 10` people, hats numbered 1..40. `hats[i]` lists the hats person i likes. Count the ways to give every person a different hat they like, mod 10^9+7. Examples: `[[3,4],[4,5],[5]]` → 1. `[[3,5,1],[3,5]]` → 4. Four people who all like `[1,2,3,4]` → 24.

**Think it through (DP Recipe).**
1. **Brute force:** each person picks a hat not yet taken. Up to 40^10.
2. **State:** the obvious mask is "which hats are taken". That's 2^40. Way too big. **Flip it:** go through the hats one by one, and keep a mask of *which people already have a hat*. 2^10 = 1024 masks.
3. **Meaning sentence:** **`dp[mask]` (after looking at hats 1..h) = number of ways to give some of hats 1..h to exactly the people in `mask`, each a hat they like, no hat twice.**
4. **Transition:** for hat h there are two kinds of choice: nobody takes it (dp stays), or one person `p` who likes it and has no hat yet takes it: `dp[mask | bit(p)] += dp[mask]`.
5. **Base case:** `dp[0] = 1` before any hat.
6. **Order:** hats 1..40 outside. Inside, masks **from big to small**, so the new value written to `mask | bit(p)` (a bigger mask) is not read again for the same hat. That's the same trick as 0/1 knapsack's backward loop in Topic 2.
7. **Answer:** `dp[full]` after hat 40.
8. **Complexity:** 40 hats × 2^10 masks × 10 people ≈ 4 × 10^5.

**Top-down** (`MOD` is the `1_000_000_007` constant declared in W3). State is `(hat, mask)`.

```java
public int numberWaysMemo(List<List<Integer>> hats) {
    int people = hats.size();
    // likes[h][p] = true when person p likes hat h
    boolean[][] likes = new boolean[41][people];
    for (int p = 0; p < people; p++) {
        for (int h : hats.get(p)) {
            likes[h][p] = true;
        }
    }
    // memo[h][mask] = -1 means not computed
    int[][] memo = new int[42][1 << people];
    for (int[] row : memo) {
        Arrays.fill(row, -1);
    }
    return assign(1, 0, likes, memo);
}

// Decide hats h..40, given the people in mask already wear a hat
private int assign(int h, int mask, boolean[][] likes, int[][] memo) {
    int people = likes[0].length;
    if (mask == (1 << people) - 1) {
        // Everyone has a hat; the remaining hats stay unused (one way)
        return 1;
    }
    if (h > 40) {
        // Out of hats but someone is bare-headed
        return 0;
    }
    if (memo[h][mask] != -1) {
        return memo[h][mask];
    }
    // Choice 1: nobody wears hat h
    long total = assign(h + 1, mask, likes, memo);
    // Choice 2: give hat h to one bare-headed person who likes it
    for (int p = 0; p < people; p++) {
        if (likes[h][p] && (mask & (1 << p)) == 0) {
            total += assign(h + 1, mask | (1 << p), likes, memo);
        }
    }
    memo[h][mask] = (int) (total % MOD);
    return memo[h][mask];
}
```

**Bottom-up with space optimisation.** The 2D table `dp[h][mask]` only ever reads row `h − 1`, so we keep one row and loop masks backwards.

```java
public int numberWays(List<List<Integer>> hats) {
    final int MOD = 1_000_000_007;
    int people = hats.size();
    // whoLikes[h] = list of people who like hat h (hats are numbered 1..40)
    List<List<Integer>> whoLikes = new ArrayList<>();
    for (int h = 0; h <= 40; h++) {
        whoLikes.add(new ArrayList<>());
    }
    for (int p = 0; p < people; p++) {
        for (int h : hats.get(p)) {
            whoLikes.get(h).add(p);
        }
    }
    int full = (1 << people) - 1;
    // dp[mask] = ways to give hats (from those seen so far) to exactly the people in mask
    long[] dp = new long[1 << people];
    dp[0] = 1;
    for (int h = 1; h <= 40; h++) {
        // Go from big masks to small so hat h is used at most once (same idea as 0/1 knapsack)
        for (int mask = full; mask >= 0; mask--) {
            if (dp[mask] == 0) {
                continue;
            }
            for (int p : whoLikes.get(h)) {
                if ((mask & (1 << p)) != 0) {
                    continue;
                }
                int next = mask | (1 << p);
                dp[next] = (dp[next] + dp[mask]) % MOD;
            }
        }
    }
    return (int) dp[full];
}
```

**Dry run.** `[[3,5,1],[3,5]]`. Mask bits `b1 b0` = person 1, person 0. Hats 2 and 4 are liked by nobody, so they change nothing. Real output:

| after hat | dp[00] | dp[01] | dp[10] | dp[11] |
|---|---|---|---|---|
| (start) | 1 | 0 | 0 | 0 |
| 1 (person 0) | 1 | 1 | 0 | 0 |
| 3 (both) | 1 | 2 | 1 | 1 |
| 5 (both) | 1 | 3 | 2 | **4** |

The 4 ways: (1,3), (1,5), (3,5), (5,3).

**Complexity.** O(40 · 2^n · n) time, O(2^n) space.

**The trap.** Masking the hats. Always put the **smaller** dimension in the mask. Second trap: looping masks upward in the 1D version. Then one hat can be given to two people in the same round, and the count is too big.

**Follow-ups a senior interviewer asks.**
- *Why can't one way be counted twice?* Each way is described by "for each hat, who (if anyone) wears it". We decide hats in a fixed order, so each description is one path through the DP.
- *What if people may share hats?* Then people are independent: multiply the list sizes. No DP needed.
- *Same trick elsewhere:* 1879 Minimum XOR Sum of Two Arrays, 2172 Maximum AND Sum of Array.

---

### W7. Find the Shortest Superstring (LC 943) · Pattern B3 + reconstruction

**Problem.** Up to 12 words, none a substring of another. Return the shortest string that contains every word. Example: `["alex","loves","leetcode"]` → `"alexlovesleetcode"` (any order with length 17 is accepted). `["catg","ctaagt","gcta","ttca","atgcatc"]` → `"gctaagttcatgcatc"` (length 16).

**Think it through (DP Recipe).**
1. **Brute force:** try every order of words. For a fixed order, glue each word onto the previous one using the longest overlap. 12! ≈ 4.8 × 10^8 orders, each O(total length). Too slow.
2. **State:** "shortest" = "save the most characters". The saving from adding word `next` depends only on the word just before it: `overlap[last][next]`. So: which words used + which word is last.
3. **Meaning sentence:** **`dp[mask][last]` = the most characters we can save by ordering the words in `mask` so that `last` comes last.**
4. **Transition:** `dp[mask | bit(next)][next] = max(itself, dp[mask][last] + overlap[last][next])`. Record `parent[...][next] = last` when it improves.
5. **Base case:** `dp[{i}][i] = 0`. Everything else `-1` = unreachable (a real saving is ≥ 0, so −1 is safe).
6. **Order:** increasing mask.
7. **Answer:** the best `last` in `dp[full][*]`, then walk `parent` backwards to get the order, then glue.
8. **Complexity:** overlaps O(n^2 · L^2); DP O(2^n · n^2) ≈ 6 × 10^5.

```java
public String shortestSuperstring(String[] words) {
    int n = words.length;
    // overlap[i][j] = longest suffix of words[i] that is a prefix of words[j]
    int[][] overlap = new int[n][n];
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (i == j) {
                continue;
            }
            int maxLen = Math.min(words[i].length(), words[j].length());
            for (int len = maxLen; len > 0; len--) {
                if (words[i].endsWith(words[j].substring(0, len))) {
                    overlap[i][j] = len;
                    break;
                }
            }
        }
    }
    int full = (1 << n) - 1;
    // dp[mask][last] = most characters saved by ordering the words in mask, ending with last
    int[][] dp = new int[1 << n][n];
    // parent[mask][last] = the word placed just before last (-1 = last is the first word)
    int[][] parent = new int[1 << n][n];
    for (int[] row : dp) {
        Arrays.fill(row, -1);
    }
    for (int[] row : parent) {
        Arrays.fill(row, -1);
    }
    // Base: a single word saves nothing
    for (int i = 0; i < n; i++) {
        dp[1 << i][i] = 0;
    }
    for (int mask = 1; mask <= full; mask++) {
        for (int last = 0; last < n; last++) {
            // -1 means "no ordering reaches this state"
            if (dp[mask][last] == -1) {
                continue;
            }
            for (int next = 0; next < n; next++) {
                if ((mask & (1 << next)) != 0) {
                    continue;
                }
                int nextMask = mask | (1 << next);
                int saved = dp[mask][last] + overlap[last][next];
                if (saved > dp[nextMask][next]) {
                    dp[nextMask][next] = saved;
                    parent[nextMask][next] = last;
                }
            }
        }
    }
    // Pick the best word to end with
    int last = 0;
    for (int i = 1; i < n; i++) {
        if (dp[full][i] > dp[full][last]) {
            last = i;
        }
    }
    // Walk the parent links backwards to recover the order
    int[] order = new int[n];
    int mask = full;
    for (int pos = n - 1; pos >= 0; pos--) {
        order[pos] = last;
        int before = parent[mask][last];
        mask = mask & ~(1 << last);
        last = before;
    }
    // Glue the words: first word whole, then each next word minus its overlap
    StringBuilder sb = new StringBuilder(words[order[0]]);
    for (int pos = 1; pos < n; pos++) {
        int prev = order[pos - 1];
        int cur = order[pos];
        sb.append(words[cur].substring(overlap[prev][cur]));
    }
    return sb.toString();
}
```

**Dry run.** The first example has no overlaps at all (every pair overlaps by 0), so any order gives length 17. The second example is more interesting. Real `overlap[i][j]` (rows = from, columns = to; 0 catg, 1 ctaagt, 2 gcta, 3 ttca, 4 atgcatc):

| from \ to | catg | ctaagt | gcta | ttca | atgcatc |
|---|---|---|---|---|---|
| catg | 0 | 0 | 1 | 0 | 3 |
| ctaagt | 0 | 0 | 0 | 1 | 0 |
| gcta | 0 | 3 | 0 | 0 | 1 |
| ttca | 2 | 0 | 0 | 0 | 1 |
| atgcatc | 1 | 1 | 0 | 0 | 0 |

The DP picks the order `gcta → ctaagt → ttca → catg → atgcatc`, saving 3 + 1 + 2 + 3 = 9 characters. Total length 4 + 6 + 4 + 4 + 7 = 25, so the result has 25 − 9 = **16** characters: `gcta` + `agt` + `tca` + `tg` + `catc` = `gctaagttcatgcatc` (real output).

**Complexity.** O(2^n · n^2 + n^2 · L^2) time, O(2^n · n) space.

**The trap.** Reconstruction order. When you walk back, clear `last` from the mask **after** reading `parent[mask][last]`, not before. Doing it in the wrong order reads the parent of a different state and gives a garbage order (which still often *looks* like a word soup, so the bug hides).

**Follow-ups a senior interviewer asks.**
- *What if a word can be a substring of another?* Remove contained words first. Otherwise the "overlap only with the previous word" model is wrong.
- *Why is this TSP?* Words = cities, `−overlap` = edge cost. Shortest superstring is NP-hard, like TSP.
- *Large inputs?* The greedy "merge the pair with the biggest overlap" is a known approximation (proven within a factor of about 3.5; conjectured 2). Good enough for genome assembly heuristics.

---

### W8. Elevator Rides (CSES 1653) · Pattern B6 (pair state)

**Problem.** `n ≤ 20` people with weights, elevator limit `x`. Minimum number of rides to carry everyone. Example: weights `[4, 8, 6, 1]`, `x = 10` → 2 (`{4,6}` and `{8,1}`).

**Think it through (DP Recipe).**
1. **Brute force:** try every split into groups. Bell number, astronomic.
2. **State:** fill rides one at a time, like W1. After choosing *which* people have ridden, the best plan is: fewest rides, and among those, the **lightest open ride** (more room for the next person). A lighter open ride is never worse.
3. **Meaning sentence:** **`best[mask]` = the pair (rides, lastWeight): the fewest rides (counting the open one) to move exactly the people in `mask`, and the smallest open-ride weight among plans with that many rides.**
4. **Transition:** add person `p`. If `lastWeight + w[p] <= x`, he joins: `(rides, lastWeight + w[p])`. Otherwise he opens a new ride: `(rides + 1, w[p])`. Keep the smaller pair (rides first, then weight).
5. **Base case:** `best[0] = (1, 0)`: one empty ride open.
6. **Order:** increasing mask.
7. **Answer:** `rides` of `best[full]`.
8. **Complexity:** 2^20 × 20 ≈ 2 × 10^7.

Why comparing pairs is safe: if plan A has fewer rides than B, A's worst case (open a new ride for everyone left) is never worse than B's best. If rides tie, the lighter open ride can do everything the heavier one can.

```java
// Minimum number of rides to carry everyone; each ride holds total weight <= maxWeight
public int elevatorRides(int[] weight, int maxWeight) {
    int n = weight.length;
    int size = 1 << n;
    // rides[mask] = fewest rides used for the people in mask (the open ride counts as one)
    int[] rides = new int[size];
    // last[mask] = weight already in the open ride, for that fewest-rides plan (smaller is better)
    int[] last = new int[size];
    // Unreached states start worse than anything real
    Arrays.fill(rides, Integer.MAX_VALUE);
    // Base: nobody moved yet, one empty ride open
    rides[0] = 1;
    last[0] = 0;
    for (int mask = 0; mask < size; mask++) {
        if (rides[mask] == Integer.MAX_VALUE) {
            continue;
        }
        for (int p = 0; p < n; p++) {
            if ((mask & (1 << p)) != 0) {
                continue;
            }
            int nextRides;
            int nextLast;
            if (last[mask] + weight[p] <= maxWeight) {
                // p fits in the open ride
                nextRides = rides[mask];
                nextLast = last[mask] + weight[p];
            } else {
                // p starts a new ride alone
                nextRides = rides[mask] + 1;
                nextLast = weight[p];
            }
            int next = mask | (1 << p);
            // Compare pairs: fewer rides first, then lighter open ride
            boolean better = nextRides < rides[next];
            if (nextRides == rides[next] && nextLast < last[next]) {
                better = true;
            }
            if (better) {
                rides[next] = nextRides;
                last[next] = nextLast;
            }
        }
    }
    return rides[size - 1];
}
```

**Dry run.** Weights `[4, 8, 6, 1]` (bit i = person i), `x = 10`. Selected states, real output:

| mask | people | (rides, last) |
|---|---|---|
| 0000 | — | (1, 0) |
| 0001 | 4 | (1, 4) |
| 0101 | 4, 6 | (1, 10) |
| 1101 | 4, 6, 1 | (2, 1) |
| 0011 | 4, 8 | (2, 4): ride {8}, then 4 opens a new ride (beats (2, 8) from the other order) |
| 1011 | 4, 8, 1 | (2, 4) |
| 0111 | 4, 8, 6 | (2, 8) |
| 1111 | everyone | **(2, 9)** → answer **2** |

`(2, 9)` = rides `{4, 6}` then `{1, 8}` (open ride weighs 9).

**Complexity.** O(2^n · n) time, O(2^n) space.

**The trap.** Storing only the ride count. Then two plans with the same count but different open weights look equal, and you keep the wrong one. The second number is what makes the greedy-looking state correct. Second trap: CSES has n = 20 and a tight limit. Two `int[1 << 20]` arrays are fine; an array of objects or `long` pairs in a `HashMap` is too slow.

**Follow-ups a senior interviewer asks.**
- *Same problem on LC?* 1986 Minimum Number of Work Sessions to Finish the Tasks is exactly this. 1723 Find Minimum Time to Finish All Jobs is the min-max cousin (use sub-mask enumeration or binary search + this check).
- *Why not first-fit-decreasing bin packing?* It's a heuristic with no exact guarantee. This DP is exact.

---

### W9. Counting Tilings (CSES 2181) · Pattern B8, a first look at broken profile

**Problem.** Count the ways to fill an `n × m` grid (`n ≤ 10`, `m ≤ 1000`) with 1×2 and 2×1 dominoes, mod 10^9+7. Example: `n = 4, m = 7` → 781. Small checks: 2×3 → 3, 3×4 → 11.

**Think it through (DP Recipe).**
1. **Brute force:** walk the cells in order; at the first empty cell, place a domino right or down. Exponential in n·m.
2. **State:** walk the grid **column by column, top to bottom**. At any moment, the only thing the future needs is the "frontier": for each row, is the next cell already covered (by a domino that poked out from an earlier cell)? That's n bits. The frontier is "broken": rows above the current cell describe the *next* column; the current row and below describe the *current* column. That staircase shape is where the name "broken profile" comes from.
3. **Meaning sentence:** **`dp[mask]` (at cell (row, col)) = number of ways to cover every cell before this one, where bit r of `mask` says the frontier cell in row r is already covered.**
4. **Transition at cell (row, col):**
   - bit `row` is on → this cell is already covered; turn the bit off (the cell to its right is free) and move on.
   - otherwise place a **horizontal** domino: it covers this cell and (row, col+1). Set bit `row`. Only allowed if `col + 1 < m`.
   - or a **vertical** domino: it covers this cell and (row+1, col). Needs `row + 1 < n` and bit `row+1` off. Set bit `row+1`.
5. **Base case:** `dp[0] = 1` before the first cell.
6. **Order:** cells in column-major order; each cell builds a fresh `next` array from `dp`.
7. **Answer:** `dp[0]` after the last cell (nothing sticks out).
8. **Complexity:** n · m cells × 2^n masks ≈ 10 × 1000 × 1024 ≈ 10^7.

```mermaid
flowchart LR
    A["dp at cell (row, col)"] --> B{"bit row on?"}
    B -->|yes| C["clear bit: cell already covered"]
    B -->|no| D["horizontal: set bit row"]
    B -->|no| E["vertical: set bit row+1"]
    C --> F["dp at next cell"]
    D --> F
    E --> F
```

```java
// Ways to tile an n x m grid with 1x2 and 2x1 dominoes (CSES: n <= 10, m <= 1000)
public int countTilings(int n, int m) {
    final int MOD = 1_000_000_007;
    // dp[mask]: bit r says "cell in row r of the frontier is already covered"
    // Frontier = for rows above the current cell: next column; for the current row and below: current column
    long[] dp = new long[1 << n];
    dp[0] = 1;
    for (int col = 0; col < m; col++) {
        for (int row = 0; row < n; row++) {
            long[] next = new long[1 << n];
            int bit = 1 << row;
            for (int mask = 0; mask < (1 << n); mask++) {
                long ways = dp[mask];
                if (ways == 0) {
                    continue;
                }
                if ((mask & bit) != 0) {
                    // Cell already covered by a horizontal domino from the left: just move on
                    int nm = mask & ~bit;
                    next[nm] = (next[nm] + ways) % MOD;
                    continue;
                }
                // Option A: horizontal domino, it pokes into the same row of the next column
                if (col + 1 < m) {
                    int nm = mask | bit;
                    next[nm] = (next[nm] + ways) % MOD;
                }
                // Option B: vertical domino, it also covers the cell just below
                int below = 1 << (row + 1);
                if (row + 1 < n && (mask & below) == 0) {
                    int nm = mask | below;
                    next[nm] = (next[nm] + ways) % MOD;
                }
            }
            dp = next;
        }
    }
    // Every cell covered and nothing pokes out past the last column
    return (int) dp[0];
}
```

**Dry run.** 2 × 3 grid, mask bits `b1 b0` = rows 1, 0. Array shows `[dp[00], dp[01], dp[10], dp[11]]` after each cell. Real output:

| after cell (col, row) | dp |
|---|---|
| (0, 0) | [0, 1, 1, 0] |
| (0, 1) | [1, 0, 0, 1] |
| (1, 0) | [0, 1, 2, 0] |
| (1, 1) | [2, 0, 0, 1] |
| (2, 0) | [0, 0, 3, 0] |
| (2, 1) | [**3**, 0, 0, 0] |

Three tilings: three verticals; vertical + two horizontals; two horizontals + vertical.

**Complexity.** O(n · m · 2^n) time, O(2^n) space (two rows of size 2^n).

**The trap.** Making `m` the mask dimension. Put the **short side** (n ≤ 10) in the mask and walk the long side. Second trap: reusing one array in place. The new value for one mask could be read again in the same cell step, so build a fresh `next` array each cell.

**Follow-ups a senior interviewer asks.**
- *The column-at-a-time version?* For each column, try every mask→nextMask pair that is a legal "column fill". It's O(m · 4^n) without care. The cell-by-cell version is the faster, cleaner way.
- *Is there a closed form?* Yes (Kasteleyn's formula, with cosines), but it's not usable mod p in a contest. The DP is what you write.
- *Other pieces (L-trominoes, obstacles)?* Same frontier idea. Obstacles = treat blocked cells as "already covered".

---

## Practice ladder (do in order)

| # | Problem | Level | What it teaches |
|---|---|---|---|
| 1 | LC 78 Subsets (bitmask loop version) | 🟢 | Enumerate all 2^n masks |
| 2 | LC 1863 Sum of All Subset XOR Totals | 🟢 | Masks as subsets, popcount practice |
| 3 | LC 526 Beautiful Arrangement | 🟡 | B2: position = `bitCount(mask) + 1` |
| 4 | LC 698 Partition to K Equal Sum Subsets | 🟡 | B1, W1 |
| 5 | LC 464 Can I Win | 🟡 | B1 game, W2 |
| 6 | AtCoder DP O Matching (https://atcoder.jp/contests/dp/tasks/dp_o) | 🟡 | B2, W3 |
| 7 | LC 847 Shortest Path Visiting All Nodes | 🟡 | B4 BFS over (node, mask), W4 |
| 8 | LC 1986 Minimum Number of Work Sessions to Finish the Tasks | 🟡 | B6 pair state |
| 9 | LC 2305 Fair Distribution of Cookies | 🟡 | B7 sub-mask enumeration |
| 10 | LC 1879 Minimum XOR Sum of Two Arrays | 🟡 | B2 with min |
| 11 | LC 1434 Number of Ways to Wear Different Hats to Each Other | 🔴 | B5 flip the mask, W6 |
| 12 | LC 943 Find the Shortest Superstring | 🔴 | B3 + reconstruction, W7 |
| 13 | LC 1723 Find Minimum Time to Finish All Jobs | 🔴 | Sub-mask DP or binary search + B6 |
| 14 | CSES Hamiltonian Flights (https://cses.fi/problemset/task/1690) | 🔴 | B3 counting paths, tight memory |
| 15 | CSES Elevator Rides (https://cses.fi/problemset/task/1653) | 🔴 | B6, W8 |
| 16 | CSES Counting Tilings (https://cses.fi/problemset/task/2181) | 🔴 | B8 broken profile, W9 |
| 17 | AtCoder DP U Grouping (https://atcoder.jp/contests/dp/tasks/dp_u) | 🔴 | B7, 3^n sub-mask DP |

---

## Self-test

<details><summary>1. What int represents the set {1, 3, 4}? Write it in binary and decimal.</summary>

Bits 1, 3, 4 on: `11010` = 2 + 8 + 16 = 26.
</details>

<details><summary>2. Why is <code>if (mask & 1 << i != 0)</code> a bug in Java?</summary>

`!=` binds tighter than `&`, so it parses as `mask & ((1 << i) != 0)`, which doesn't even compile with an int (and in C it would silently be wrong). Always write `(mask & (1 << i)) != 0`.
</details>

<details><summary>3. A problem has n ≤ 18 items and an O(2^n · n^2) idea. Is it fast enough?</summary>

2^18 · 18^2 ≈ 2.6 × 10^5 · 324 ≈ 8.5 × 10^7. Yes, about a second or less in Java with plain arrays.
</details>

<details><summary>4. In Partition to K Equal Sum Subsets, why doesn't the state need "how full is the current bucket"?</summary>

Buckets are filled one at a time, and each closed bucket holds exactly `target`. So the open bucket holds `sum(mask) % target`. The mask already decides it.
</details>

<details><summary>5. In TSP, why is <code>dp[mask]</code> alone not enough?</summary>

The cost of the next step depends on where you are standing. Two paths with the same visited set but different end cities have different futures, so `last` must be in the state.
</details>

<details><summary>6. LC 847 allows revisiting nodes. Why does that force BFS instead of a "for mask in increasing order" loop?</summary>

Walking to an already-visited node keeps the mask the same, so states with the same mask depend on each other in a cycle. Increasing-mask order can't settle that. BFS works because every edge costs 1, so states come out in distance order.
</details>

<details><summary>7. Hats: 40 hats, 10 people. Which one goes into the mask and why?</summary>

People. 2^10 = 1024 masks versus 2^40 ≈ 10^12. Always mask the smaller set and iterate over the bigger one.
</details>

<details><summary>8. In the 1D hats DP, what goes wrong if masks are looped from small to large?</summary>

After `dp[mask | bit(p)]` is updated for hat h, the loop reaches that bigger mask later in the same round and gives hat h to another person too. Hat h is counted twice. Looping from big to small reads only values from before hat h.
</details>

<details><summary>9. Elevator Rides: why keep the pair (rides, lastWeight) and compare rides first?</summary>

Fewer rides is never worse, even with a heavier open ride: the worst case is opening one extra ride, which only ties. With equal rides, a lighter open ride accepts everything a heavier one does. So the lexicographically smallest pair is the best plan for that mask.
</details>

<details><summary>10. How many total steps does "for every mask, for every sub-mask" take, and why?</summary>

3^n. Each item is in one of three situations: outside the mask, inside the mask but not the sub-mask, or inside both. Every (mask, sub) pair is one such choice per item.
</details>

---

## Interview playbook

- **Name the signal out loud:** "n is at most 16, so 2^16 subsets is about 65 thousand. I'll make the set of used items the state."
- **Say why order doesn't matter:** "The future only depends on which items are used (plus where I'm standing), not the order I used them in." That sentence is the proof the interviewer wants.
- **Give the meaning sentence before code:** "`dp[mask][last]` is the cheapest path visiting exactly `mask` and ending at `last`."
- **Check for derived state:** point out that the current bucket fill / current man index / remaining total is a function of the mask, so it's not a separate dimension.
- **State complexity with numbers:** "2^n · n^2 = 2^16 · 256 ≈ 1.7 × 10^7, fine." Also check memory: `int[1 << 20][20]` is 80 MB.
- **Pick the sentinel deliberately:** `-1` when real answers are ≥ 0, `Integer.MAX_VALUE / 2` for min-cost so one addition can't overflow.
- **Offer reconstruction:** "If you need the order, I keep a `parent[mask][last]` table and walk it back."
- **Know the limit:** "If n were 40, I'd switch to meet-in-the-middle or backtracking with pruning; bitmask DP stops at about 20–22."

---

## The one trap to remember

Bracket every bit test as `(mask & (1 << i)) != 0`, and before you add a second dimension, ask whether the mask already decides it. Most bitmask DP bugs come from Java operator precedence or from a state that is too big. Bucket fill, man index and remaining total all come from the mask, so they don't need their own dimension. Then check which side goes in the mask: always the side with ≤ 20 items, never the other one.
