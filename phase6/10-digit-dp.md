# Topic 10: Digit DP
*Count numbers by building them one digit at a time, never by listing them.*

**Before you start:** read [00 DP From Zero](00-dp-from-zero.md) (memoization, tabulation, the DP Recipe). Bitmasks from the bitmask DP lesson help for problems 6.2 and 6.7, but this lesson explains the bits it uses.

**Spot it first:** [Spotting DP → Bitmask, digit, DAG, games card](pattern-recognition.md#spot-it-cards) ("count numbers in [L, R]" is the signal).

**By the end of this lesson you will:**
- turn any "how many numbers in [L, R] have property P?" question into `f(R) − f(L − 1)`;
- understand the `tight` flag well enough to explain it with a concrete number on a whiteboard;
- know when you need the `started` (leading-zero) flag and when you can drop it;
- know exactly why the memo skips tight states, and what breaks if you get it wrong;
- own one reusable template and use it on 7 problems, from LeetCode Medium to a 10,000-digit AtCoder bound.

Quick reminder from Topic 0: **top-down = memoization** (recursion plus a cache). **Bottom-up = tabulation** (loops that fill a table). Digit DP is usually written top-down, because the recursion reads exactly like "pick the next digit".

---

## 1. The idea in everyday words

Imagine a car odometer that shows 4 digits. You want to know how many readings from `0000` to `4271` contain no digit 7.

You could roll the odometer forward 4,272 times and check each reading. That works for 4,272. It does not work for `10^18`, and it is hopeless for a number with 10,000 digits.

Instead, think like someone **setting a combination lock** one wheel at a time, left to right. You pick the first wheel. Then the second. At each wheel you only need to remember a few facts:

1. **Which wheel am I on?** (the position)
2. **Am I still exactly copying the limit 4271?** If my first wheel shows 3, then whatever I do next, the number is below 4271. Every wheel after that is free (0–9). If my first wheel shows 4, I am still "pressed against the ceiling", and the next wheel can only go up to 2. This is the **tight** flag.
3. **Have I placed a real digit yet?** `0042` is really the number 42. The two zeros in front are not digits of the number. This is the **started** flag.
4. **Whatever the property needs**, like "have I seen a 7?", or "what is the digit sum so far?".

Here is the key insight. Once you are free (not tight), the number of ways to finish depends only on **how many wheels are left** and **those few facts**. It does not depend on which exact digits you picked earlier. Two different prefixes such as `12__` and `30__` (both free, neither has a 7) finish in exactly the same number of ways. That repeat is the **overlapping subproblem**, and a memo removes it.

So digit DP counts up to `10^18` with roughly `18 positions × (a few states) × 10 digit choices` steps.

### The range trick

Almost every problem asks about a range `[L, R]`. You never handle both ends at once. You write one function:

> **f(N) = how many numbers in [0, N] have the property.**

Then the count in `[L, R]` is `f(R) − f(L − 1)`. It's the same idea as prefix sums: "everything up to R" minus "everything below L".

```mermaid
flowchart LR
    Q["count in L..R"] --> A["f(R): count in 0..R"]
    Q --> B["f(L-1): count in 0..L-1"]
    A --> S["answer = f(R) - f(L-1)"]
    B --> S
```

Watch the edge case: if `L = 0`, then `L − 1 = −1` and `f(−1) = 0`.

---

## 2. The tight flag, walked through on 4271

Let's count **all** numbers from 0 to 4271, writing each one with exactly 4 digits (pad with zeros: 42 becomes `0042`). The answer must be 4,272. Watch how tight splits the work.

**Position 0 (thousands).** We are tight (nothing chosen yet, we sit right under the ceiling). The ceiling digit is `4`, so we may choose 0–4.
- Choose 0, 1, 2 or 3: the number is already smaller than 4271 no matter what follows. We become **free**. Three free positions remain, so each choice gives `10 × 10 × 10 = 1000` numbers. Total: `4 × 1000 = 4000`.
- Choose 4: we copied the ceiling digit exactly. We stay **tight**.

**Position 1 (hundreds), still tight.** Ceiling digit `2`, so choose 0–2.
- 0 or 1: free, two positions left, `2 × 100 = 200`.
- 2: stay tight.

**Position 2 (tens), still tight.** Ceiling digit `7`, so choose 0–7.
- 0 to 6: free, one position left, `7 × 10 = 70`.
- 7: stay tight.

**Position 3 (ones), still tight.** Ceiling digit `1`, so choose 0–1.
- 0: free, nothing left, 1 number (`4270`).
- 1: tight to the very end, 1 number (`4271` itself).

Total: `4000 + 200 + 70 + 1 + 1 = 4272`. ✓

```mermaid
flowchart TD
    R["pos 0, tight, limit 4"] --> F0["digit 0..3: free, 4 x 1000"]
    R --> T1["digit 4: pos 1, tight, limit 2"]
    T1 --> F1["digit 0..1: free, 2 x 100"]
    T1 --> T2["digit 2: pos 2, tight, limit 7"]
    T2 --> F2["digit 0..6: free, 7 x 10"]
    T2 --> T3["digit 7: pos 3, tight, limit 1"]
    T3 --> F3["digit 0: free, 1"]
    T3 --> E["digit 1: 4271 itself, 1"]
```

Three rules come out of this walk. Every digit DP uses them:

1. **The limit:** if tight, the current digit can go up to `N[pos]`; if free, up to 9.
2. **Staying tight:** `nextTight = tight && (digit == limit)`. Once you go below the ceiling, you are free forever.
3. **There is only ONE tight path.** It is the path that copies N exactly. At each position at most one call is tight. Every other call is free.

### Why the memo skips tight states

Rule 3 is the reason. Free states repeat a lot: in the walk above, "position 2, free" is reached from 42 different prefixes (`00`…`41`). Tight states are reached **once** each. Caching something you only compute once saves nothing.

So the standard code caches only when `!tight`. You could also add tight as a memo dimension (`memo[pos][tight][...]`). That is correct too, just slightly bigger. What you must **never** do is cache a tight result in a slot that has no tight dimension. A tight state has a smaller limit and therefore a smaller answer. If you store it under the same key as the free state, every later free lookup gets the wrong, smaller number. That is the number one digit DP bug.

### The started flag (leading zeros)

When N has 4 digits, the DP also builds 3-digit numbers as `0xyz`. Usually that is fine. But some properties care about leading zeros:

- "All digits distinct": `0012` would wrongly say "0 is repeated". But 12 has distinct digits.
- "No two adjacent digits equal": `0005` would fail on the two zeros, but 5 is fine.
- "Contains a 0": `0012` would count, but 12 has no zero.

The fix is a boolean `started`: false while we only placed leading zeros. While not started, a zero is **not** a real digit. It doesn't go into the mask, doesn't count as "previous digit", doesn't count as a zero.

When can you drop `started`? When a leading zero cannot change the property. Counting digit ones (problem 6.3) and digit sums (problem 6.5) don't need it, because a 0 adds no ones and adds nothing to the sum.

---

## 3. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| `f(N)` | prefix count | How many numbers in [0, N] have the property | `f(R) − f(L−1)` gives the range |
| `pos` | position | Index of the digit we are choosing, left to right | In 4271, pos 0 is the `4` |
| `tight` | tight / bounded flag | True while the prefix equals N's prefix, so this digit is capped at `N[pos]` | After choosing `4`, `2` for 4271, the next digit is at most 7 |
| free | not tight | The prefix is already below N, so every later digit may be 0–9 | After choosing `3` for 4271: `3___` is free |
| `limit` | digit cap | `N[pos]` if tight, else 9 (or 1 in binary) | — |
| `started` | leading-zero flag | False while only leading zeros were placed | `0042`: started becomes true at the `4` |
| extra state | property state | The small summary the property needs | digit sum mod D, last digit, used-digit mask |
| mask | bitmask | An int whose bit `d` is 1 if digit `d` was used | digits {1, 3} → `0b1010` = 10 |
| complement counting | — | Count the opposite property, subtract from the total | "has a repeat" = total − "all distinct" |

---

## 4. How to recognise a digit DP problem

**Strong signals:**
- "How many integers in [L, R] (or ≤ N) such that …", where the condition is about the **digits** (sum, which digits appear, adjacent digits, count of some digit).
- N is huge: `10^9`, `10^18`, or given as a **string** with hundreds or thousands of digits. Looping over the numbers is impossible.
- The property can be checked **left to right** with a small memory: a remainder, the last digit, a 10-bit mask, a counter.
- Binary versions: "no two consecutive 1 bits", "how many numbers ≤ N have k set bits".

**Anti-signals (use something else):**
- The range is small (≤ 10^6 or so): just loop and check each number.
- The property is about the number's value as a whole, not its digits, and has no digit-by-digit form. For example "is prime" needs a sieve, not digit DP. (But "divisible by D" works: track the value mod D.)
- You need to **list** the numbers, not count them, and there are many: no DP can make the output smaller.
- The question asks for a single best number, such as "largest number ≤ N with a property". That is often a greedy walk from the left, sometimes with a DP to check feasibility.

---

## 5. Templates

| Pattern | State | Needs `started`? | Example |
|---|---|---|---|
| Allowed digit set | `(pos, tight, started)` | Yes (shorter numbers are skipped positions) | 902 |
| Count of a digit | `(pos, count, tight)` | No | 233 |
| Digit sum mod D | `(pos, sum mod D, tight)` | No | AtCoder S |
| Adjacent-digit rule | `(pos, prevDigit, tight, started)` | Yes | CSES Counting Numbers, 2801 |
| Binary bits | `(pos, prevBit, tight)` on `Integer.toBinaryString(n)` | No | 600 |
| All digits distinct | `(pos, mask, tight, started)` | Yes | 357, 2376 |
| "At least one" property | count the complement, subtract | — | 1012 |

### The reusable template

Read it slowly once. Every worked problem below is this code with a different `nextState` and `isGood`. The example plugged in counts numbers whose digit sum is divisible by 3.

**State:** `(pos, state, tight, started)`. **Meaning sentence:** **`count(pos, state, tight, started)` = how many ways to fill positions `pos..len−1` so that the finished number is good, given what we already chose.**

```java
// Digits of the upper bound N, most significant first.
char[] digits;
// Number of digit positions.
int len;
// memo[pos][started][state]; -1 means "not computed yet".
long[][][] memo;
// How many different values "state" can take.
int stateCount = 3;

// ----- Problem-specific part (here: digit sum divisible by 3) -----
// State after appending real digit d.
int nextState(int state, int d) {
    return (state + d) % 3;
}

// Does a finished number with this state count?
boolean isGood(int state, boolean started) {
    return started && state == 0;
}
// ------------------------------------------------------------------

// f(N): how many x in [0, N] are good.
long countUpTo(long n) {
    if (n < 0) {
        return 0;
    }
    digits = Long.toString(n).toCharArray();
    len = digits.length;
    memo = new long[len][2][stateCount];
    for (long[][] a : memo) {
        for (long[] b : a) {
            Arrays.fill(b, -1);
        }
    }
    return count(0, 0, true, false);
}

long count(int pos, int state, boolean tight, boolean started) {
    // All positions filled: judge the finished number.
    if (pos == len) {
        if (isGood(state, started)) {
            return 1;
        }
        return 0;
    }
    // Booleans become array indexes.
    int s = 0;
    if (started) {
        s = 1;
    }
    // Reuse a free (non-tight) answer if we have one.
    if (!tight && memo[pos][s][state] != -1) {
        return memo[pos][s][state];
    }
    // Tight: we may not exceed N's digit here. Free: anything up to 9.
    int limit = 9;
    if (tight) {
        limit = digits[pos] - '0';
    }
    long total = 0;
    for (int d = 0; d <= limit; d++) {
        // Stay tight only if we copied N's digit exactly.
        boolean nextTight = tight && d == limit;
        // A zero before any real digit is a leading zero: state unchanged.
        if (!started && d == 0) {
            total += count(pos + 1, state, nextTight, false);
            continue;
        }
        // A real digit: update the state.
        total += count(pos + 1, nextState(state, d), nextTight, true);
    }
    // Cache only free states.
    if (!tight) {
        memo[pos][s][state] = total;
    }
    return total;
}

// Answer for [L, R].
long countInRange(long left, long right) {
    return countUpTo(right) - countUpTo(left - 1);
}
```

Three habits to copy from this template:

- **`-1` as the "not computed" sentinel.** A count is never negative, so `-1` can never be a real answer. If a count could legitimately be 0, using 0 as "not computed" would recompute it again and again.
- **`long` counts.** Counts up to `10^18` don't fit in `int`.
- **Fresh memo for every bound.** A free state at `pos` means "`len − pos` digits remain", and `len` differs between `R` and `L − 1`. Reusing the memo across bounds of different lengths gives wrong answers. (An alternative is to index the memo by "digits remaining" instead of `pos`; then it can be shared.)

**Complexity of the template:** `len × 2 × stateCount` free states, each tries up to 10 digits, so `O(len × stateCount × 10)` time and `O(len × stateCount)` memory.

---

## 6. Worked problems

Each problem follows the **DP Recipe**: brute-force recursion, state, meaning sentence, transition, base cases, order, answer, complexity.

### 6.1 Numbers At Most N Given Digit Set (LC 902) · Hard

**Problem.** You get a sorted set of digits from `'1'` to `'9'`, for example `["1","3","5","7"]`. You may use each digit as many times as you like. How many positive integers `≤ n` can you write? `1 ≤ n ≤ 10^9`.

**Think it through.**
1. **Brute force:** loop 1..n and check each number. That is up to 10^9 checks, too slow. A better brute force is the digit recursion without a memo: pick each digit left to right.
2. **State:** the position, tight, and started. There is no extra state: the property is "every real digit is in the set", and we enforce it by only trying allowed digits.
3. **Meaning sentence:** **`count(pos, tight, started)` = how many ways to fill positions `pos..len−1` with allowed digits (or leading zeros, if not started yet) so the number stays ≤ n and is positive.**
4. **Transition:** what is the digit at `pos`? If not started, we may place a leading zero (this produces a shorter number). Or we place an allowed digit `d ≤ limit`.
5. **Base case:** at `pos == len`, return 1 if started (we built a real positive number), else 0 (we built "0", which is not positive).
6. **Order:** memo recursion, or fill the table from the last position backwards.
7. **Answer:** `count(0, true, false)`.
8. **Complexity:** `len × 2 × 2` states × 10 digits = about 400 steps for n = 10^9.

Why do we need `started` here even though the set has no zero? Because shorter numbers exist. With n = 100, the number 7 is written `007`. Those two zeros are not digits from the set, they are "nothing there yet".

**Version 1: brute recursion (exponential).**
```java
boolean[] allowed;
char[] digits;
int len;

public int atMostNBrute(String[] digitSet, int n) {
    allowed = new boolean[10];
    for (String s : digitSet) {
        allowed[s.charAt(0) - '0'] = true;
    }
    digits = String.valueOf(n).toCharArray();
    len = digits.length;
    return brute(0, true, false);
}

int brute(int pos, boolean tight, boolean started) {
    // Every position is filled. Count it only if we placed a real digit.
    if (pos == len) {
        if (started) {
            return 1;
        }
        return 0;
    }
    // The largest digit allowed here.
    int limit = 9;
    if (tight) {
        limit = digits[pos] - '0';
    }
    int total = 0;
    // Option A: still no real digit, so this position is a leading zero.
    if (!started) {
        total += brute(pos + 1, tight && limit == 0, false);
    }
    // Option B: place a real digit from the set.
    for (int d = 1; d <= limit; d++) {
        if (!allowed[d]) {
            continue;
        }
        total += brute(pos + 1, tight && d == limit, true);
    }
    return total;
}
```

**Version 2: memoization.** Same recursion and the same three fields, plus a cache for free states.
```java
boolean[] allowed;
char[] digits;
int len;
int[][] memo;

public int atMostNMemo(String[] digitSet, int n) {
    allowed = new boolean[10];
    for (String s : digitSet) {
        allowed[s.charAt(0) - '0'] = true;
    }
    digits = String.valueOf(n).toCharArray();
    len = digits.length;
    // memo[pos][started]; -1 means "not computed yet" (a real count is never negative)
    memo = new int[len][2];
    for (int[] row : memo) {
        Arrays.fill(row, -1);
    }
    return count(0, true, false);
}

int count(int pos, boolean tight, boolean started) {
    if (pos == len) {
        if (started) {
            return 1;
        }
        return 0;
    }
    // Turn the boolean into an array index.
    int s = 0;
    if (started) {
        s = 1;
    }
    // Only free (non-tight) states are cached.
    if (!tight && memo[pos][s] != -1) {
        return memo[pos][s];
    }
    int limit = 9;
    if (tight) {
        limit = digits[pos] - '0';
    }
    int total = 0;
    if (!started) {
        total += count(pos + 1, tight && limit == 0, false);
    }
    for (int d = 1; d <= limit; d++) {
        if (!allowed[d]) {
            continue;
        }
        total += count(pos + 1, tight && d == limit, true);
    }
    if (!tight) {
        memo[pos][s] = total;
    }
    return total;
}
```

**Version 3: bottom-up table.** Tight becomes a table index (0 or 1). We fill positions from right to left because `pos` depends on `pos + 1`.
```java
public int atMostNTable(String[] digitSet, int n) {
    boolean[] ok = new boolean[10];
    for (String s : digitSet) {
        ok[s.charAt(0) - '0'] = true;
    }
    char[] ds = String.valueOf(n).toCharArray();
    int m = ds.length;
    // dp[pos][tight][started] = ways to finish positions pos..m-1
    int[][][] dp = new int[m + 1][2][2];
    // Base case: past the last digit, count 1 if started.
    dp[m][0][1] = 1;
    dp[m][1][1] = 1;
    for (int pos = m - 1; pos >= 0; pos--) {
        for (int t = 0; t <= 1; t++) {
            int limit = 9;
            if (t == 1) {
                limit = ds[pos] - '0';
            }
            for (int s = 0; s <= 1; s++) {
                int total = 0;
                if (s == 0) {
                    int nt = 0;
                    if (t == 1 && limit == 0) {
                        nt = 1;
                    }
                    total += dp[pos + 1][nt][0];
                }
                for (int d = 1; d <= limit; d++) {
                    if (!ok[d]) {
                        continue;
                    }
                    int nt = 0;
                    if (t == 1 && d == limit) {
                        nt = 1;
                    }
                    total += dp[pos + 1][nt][1];
                }
                dp[pos][t][s] = total;
            }
        }
    }
    // Start: first position, tight, nothing placed.
    return dp[0][1][0];
}
```

**Version 4: space optimised.** Each layer only reads the layer to its right, so keep one 2×2 layer.
```java
public int atMostNGivenDigitSet(String[] digitSet, int n) {
    boolean[] ok = new boolean[10];
    for (String s : digitSet) {
        ok[s.charAt(0) - '0'] = true;
    }
    char[] ds = String.valueOf(n).toCharArray();
    int m = ds.length;
    // next[tight][started] is the layer for pos + 1
    int[][] next = new int[2][2];
    next[0][1] = 1;
    next[1][1] = 1;
    for (int pos = m - 1; pos >= 0; pos--) {
        int[][] cur = new int[2][2];
        for (int t = 0; t <= 1; t++) {
            int limit = 9;
            if (t == 1) {
                limit = ds[pos] - '0';
            }
            for (int s = 0; s <= 1; s++) {
                int total = 0;
                if (s == 0) {
                    int nt = 0;
                    if (t == 1 && limit == 0) {
                        nt = 1;
                    }
                    total += next[nt][0];
                }
                for (int d = 1; d <= limit; d++) {
                    if (!ok[d]) {
                        continue;
                    }
                    int nt = 0;
                    if (t == 1 && d == limit) {
                        nt = 1;
                    }
                    total += next[nt][1];
                }
                cur[t][s] = total;
            }
        }
        next = cur;
    }
    return next[1][0];
}
```

**Dry run:** digits `{1, 2, 4}`, `n = 271`. These are the real layer values printed by the space-optimised loop (`F` = free, `T` = tight, `ns` = not started, `s` = started).

| pos (digit of n) | F, ns | F, s | T, ns | T, s | Why |
|---|---|---|---|---|---|
| 3 (end) | 0 | 1 | 0 | 1 | base case: count if started |
| 2 (`1`) | 3 | 3 | 1 | 1 | free & started: 3 digit choices. Tight: only `1 ≤ 1` |
| 1 (`7`) | 12 | 9 | 12 | 9 | free & started: 3 × 3. Not started adds the 3 one-digit numbers |
| 0 (`2`) | 39 | 27 | **30** | 18 | answer = T, ns |

Check by hand: 3 one-digit numbers + 9 two-digit + 9 three-digit starting with 1 + 9 three-digit starting with 2 (second digit 1, 2 or 4, all below 7) = **30**.

**Complexity:** O(len × 10) time, which is O(log n). O(1) extra space for version 4.

**The trap:** forgetting the leading-zero branch. Without it you only count numbers with exactly `len` digits, and `n = 100` with `{1,3,5,7}` returns 0 instead of 20.

**Follow-ups a senior interviewer asks:**
- *"Do it without DP."* Count shorter numbers as `k + k² + … + k^(len−1)` (k = set size). Then walk n's digits: at each position add `(allowed digits < n[pos]) × k^(remaining)`, and stop if `n[pos]` itself is not allowed. That is the same tight walk, written as math.
- *"What if the set contains 0?"* Then a zero after the start is a real digit, so `started` must decide whether a 0 is a leading zero or a real one, exactly like the template.
- *"Count in [L, R]?"* `f(R) − f(L − 1)`.

---

### 6.2 Count Numbers with Unique Digits (LC 357) · Medium

**Problem.** Given `0 ≤ n ≤ 8`, count `x` with `0 ≤ x < 10^n` whose digits are all different.

**Think it through.**
1. **Brute force:** loop 0..10^n − 1 and check. 10^8 checks is too slow. The digit recursion is the smarter brute force.
2. **State:** position, the **mask** of digits used so far, and started. The upper bound is `10^n − 1 = 99…9`. Every ceiling digit is 9, so tight never limits anything: we can drop it. That is a nice simplification to say out loud.
3. **Meaning sentence:** **`go(pos, mask, started)` = how many ways to fill positions `pos..n−1` without reusing any digit in `mask`.**
4. **Transition:** choose digit `d`. A leading zero keeps the mask unchanged. A real digit is allowed only if bit `d` of `mask` is 0, then we set it: `mask | (1 << d)`.
5. **Base case:** `pos == n` returns 1. Note: we count the all-zeros number too, because `x = 0` is valid here. That's why the base case doesn't check `started`.
6. **Order:** memo, or right-to-left table.
7. **Answer:** `go(0, 0, false)`.
8. **Complexity:** `n × 2 × 1024` states × 10 digits ≈ 160,000 steps.

How the mask works: digit `d` is bit `d`. `(mask & (1 << d)) != 0` asks "is d used?". `mask | (1 << d)` marks d as used.

**Version 1: brute recursion.**
```java
int len;

public int countBrute(int n) {
    len = n;
    return brute(0, 0, false);
}

int brute(int pos, int mask, boolean started) {
    // A full number was built (all-zeros = the number 0, which is valid).
    if (pos == len) {
        return 1;
    }
    int total = 0;
    for (int d = 0; d <= 9; d++) {
        // Still a leading zero: the mask stays empty.
        if (!started && d == 0) {
            total += brute(pos + 1, mask, false);
            continue;
        }
        // Digit d already used: skip it.
        if ((mask & (1 << d)) != 0) {
            continue;
        }
        total += brute(pos + 1, mask | (1 << d), true);
    }
    return total;
}
```

**Version 2: memoization.**
```java
int len;
int[][][] memo;

public int countMemo(int n) {
    len = n;
    // memo[pos][started][mask]; -1 = not computed
    memo = new int[n + 1][2][1 << 10];
    for (int[][] a : memo) {
        for (int[] b : a) {
            Arrays.fill(b, -1);
        }
    }
    return go(0, 0, false);
}

int go(int pos, int mask, boolean started) {
    if (pos == len) {
        return 1;
    }
    int s = 0;
    if (started) {
        s = 1;
    }
    if (memo[pos][s][mask] != -1) {
        return memo[pos][s][mask];
    }
    int total = 0;
    for (int d = 0; d <= 9; d++) {
        if (!started && d == 0) {
            total += go(pos + 1, mask, false);
            continue;
        }
        if ((mask & (1 << d)) != 0) {
            continue;
        }
        total += go(pos + 1, mask | (1 << d), true);
    }
    memo[pos][s][mask] = total;
    return total;
}
```

**Version 3: bottom-up table.**
```java
public int countTable(int n) {
    // dp[pos][started][mask] = ways to finish positions pos..n-1
    int[][][] dp = new int[n + 1][2][1 << 10];
    // Base case: every finished number counts once.
    for (int s = 0; s <= 1; s++) {
        Arrays.fill(dp[n][s], 1);
    }
    for (int pos = n - 1; pos >= 0; pos--) {
        for (int s = 0; s <= 1; s++) {
            for (int mask = 0; mask < (1 << 10); mask++) {
                int total = 0;
                for (int d = 0; d <= 9; d++) {
                    if (s == 0 && d == 0) {
                        total += dp[pos + 1][0][mask];
                        continue;
                    }
                    if ((mask & (1 << d)) != 0) {
                        continue;
                    }
                    total += dp[pos + 1][1][mask | (1 << d)];
                }
                dp[pos][s][mask] = total;
            }
        }
    }
    return dp[0][0][0];
}
```

**Version 4: space optimised (two layers).**
```java
public int countNumbersWithUniqueDigits(int n) {
    // next[started][mask] is the layer for pos + 1
    int[][] next = new int[2][1 << 10];
    Arrays.fill(next[0], 1);
    Arrays.fill(next[1], 1);
    for (int pos = n - 1; pos >= 0; pos--) {
        int[][] cur = new int[2][1 << 10];
        for (int s = 0; s <= 1; s++) {
            for (int mask = 0; mask < (1 << 10); mask++) {
                int total = 0;
                for (int d = 0; d <= 9; d++) {
                    if (s == 0 && d == 0) {
                        total += next[0][mask];
                        continue;
                    }
                    if ((mask & (1 << d)) != 0) {
                        continue;
                    }
                    total += next[1][mask | (1 << d)];
                }
                cur[s][mask] = total;
            }
        }
        next = cur;
    }
    return next[0][0];
}
```

**Bonus: the closed form.** For this one problem, the count of exactly-`k`-digit numbers is `9 × 9 × 8 × …` (the first digit can't be 0, and each next digit has one fewer choice). Interviewers often expect this, but the problem tag says "practise digit DP on it", because the DP version generalises (e.g. to LC 2376, where the bound is an arbitrary n).
```java
public int countMath(int n) {
    if (n == 0) {
        return 1;
    }
    int total = 10;
    int product = 9;
    int choices = 9;
    for (int len = 2; len <= n; len++) {
        product = product * choices;
        choices--;
        total += product;
    }
    return total;
}
```

**Dry run (n = 0..3), real output of all versions** (the "brute loop" column checks every x directly):

| n | brute loop | brute rec | memo | table | space-opt | formula |
|---|---|---|---|---|---|---|
| 0 | 1 | 1 | 1 | 1 | 1 | 1 |
| 1 | 10 | 10 | 10 | 10 | 10 | 10 |
| 2 | 91 | 91 | 91 | 91 | 91 | 91 |
| 3 | 739 | 739 | 739 | 739 | 739 | 739 |

For n = 2: 10 one-digit-or-zero numbers + `9 × 9 = 81` two-digit ones = 91. The 9 missing two-digit numbers are 11, 22, …, 99.

**Complexity:** O(n × 1024 × 10) time; O(1024) space for version 4.

**The trap:** putting leading zeros into the mask. With n = 3 the number 10 is built as `010`. If the leading 0 goes into the mask, the real 0 at the end looks like a repeat, and 10 is rejected. The buggy code counts only 3-character strings with distinct characters: `10 × 9 × 8 = 720` instead of 739.

**Follow-ups a senior interviewer asks:**
- *"Now count unique-digit numbers in [1, N] for any N ≤ 2·10^9."* That's LC 2376. Bring `tight` back; the rest is identical.
- *"Why is the mask 10 bits, not 9?"* Digits 0–9 are 10 values, and a real 0 (as in 102) must be tracked.
- *"What is the answer for n ≥ 11?"* The same as n = 10, since 11 digits can't all differ.

---

### 6.3 Number of Digit One (LC 233) · Hard

**Problem.** Count the total number of digit `1`s appearing in all integers from 0 to n. `0 ≤ n ≤ 10^9`. For n = 13: 1, 10, 11, 12, 13 → 1 + 1 + 2 + 1 + 1 = 6.

**Think it through.**
1. **Brute force:** loop 0..n and count ones in each. 10^9 numbers × 10 digits: too slow.
2. **State:** position, tight, and **how many ones the prefix already has**. No `started`: a leading zero adds no ones, so `0013` and `13` give the same count.
3. **Meaning sentence:** **`count(pos, onesSoFar, tight)` = the total number of 1s, summed over every number we can finish from here, counting the `onesSoFar` already in the prefix.**
4. **Transition:** try each digit `d ≤ limit`. If `d == 1`, the prefix gets one more 1.
5. **Base case:** at `pos == len`, the finished number contains `onesSoFar` ones. Return that, not 1. This is the twist: we sum a value, not a count.
6. **Order:** memo or right-to-left table.
7. **Answer:** `count(0, 0, true)`.
8. **Complexity:** `10 positions × 11 counts` × 10 digits ≈ 1,100 steps.

**Memoization:**
```java
char[] digits;
int len;
int[][] memo;

public int countDigitOne(int n) {
    digits = String.valueOf(n).toCharArray();
    len = digits.length;
    // memo[pos][onesSoFar]; onesSoFar <= len. -1 = not computed.
    memo = new int[len][len + 1];
    for (int[] row : memo) {
        Arrays.fill(row, -1);
    }
    return count(0, 0, true);
}

int count(int pos, int onesSoFar, boolean tight) {
    // A full number is built: it contributes the ones it contains.
    if (pos == len) {
        return onesSoFar;
    }
    if (!tight && memo[pos][onesSoFar] != -1) {
        return memo[pos][onesSoFar];
    }
    int limit = 9;
    if (tight) {
        limit = digits[pos] - '0';
    }
    int total = 0;
    for (int d = 0; d <= limit; d++) {
        int nextOnes = onesSoFar;
        if (d == 1) {
            nextOnes++;
        }
        total += count(pos + 1, nextOnes, tight && d == limit);
    }
    if (!tight) {
        memo[pos][onesSoFar] = total;
    }
    return total;
}
```

**Bottom-up table (tight as an index):**
```java
public int countDigitOneTable(int n) {
    char[] ds = String.valueOf(n).toCharArray();
    int m = ds.length;
    // dp[pos][ones][tight] = total ones over all ways to finish pos..m-1
    int[][][] dp = new int[m + 1][m + 1][2];
    for (int ones = 0; ones <= m; ones++) {
        dp[m][ones][0] = ones;
        dp[m][ones][1] = ones;
    }
    for (int pos = m - 1; pos >= 0; pos--) {
        // ones placed before pos can be at most pos
        for (int ones = 0; ones <= pos; ones++) {
            for (int t = 0; t <= 1; t++) {
                int limit = 9;
                if (t == 1) {
                    limit = ds[pos] - '0';
                }
                int total = 0;
                for (int d = 0; d <= limit; d++) {
                    int nextOnes = ones;
                    if (d == 1) {
                        nextOnes++;
                    }
                    int nt = 0;
                    if (t == 1 && d == limit) {
                        nt = 1;
                    }
                    total += dp[pos + 1][nextOnes][nt];
                }
                dp[pos][ones][t] = total;
            }
        }
    }
    return dp[0][0][1];
}
```

**Dry run (n = 13), real table values.** `dp[pos][ones][tight]`:

| state | value | meaning |
|---|---|---|
| `dp[2][o][*]` | `o` | finished number has o ones |
| `dp[1][0][free]` | 1 | last digit 0–9 after a free prefix with no 1: only `d=1` adds one |
| `dp[1][0][tight]` | 1 | last digit ≤ 3, no ones yet: only `d=1` adds one (unreachable for 13, since a first digit of 0 is below 1) |
| `dp[1][1][free]` | 11 | prefix has a 1: 10 numbers × 1 + one extra from `d=1` |
| `dp[1][1][tight]` | 5 | prefix `1`, last digit ≤ 3: `10,11,12,13` → 1+2+1+1 = 5 |
| `dp[0][0][tight]` | **6** | first digit 0 (free, 1 one: the number 1) + first digit 1 (tight, 5) |

**Complexity:** O(len² × 10) time and space. Tiny.

**The trap:** returning `1` at the base case out of habit. That counts numbers (14 numbers in 0..13), not ones. Decide first: does a finished number contribute 1, or a value?

**Follow-ups a senior interviewer asks:**
- *"Count digit d instead of 1, for any d."* Same code with `d == target`. For `d = 0` you now **need** `started`, or leading zeros will be counted as zeros (LC 1067, Digit Count in Range).
- *"Do it in O(log n) with no table."* The per-position formula: for each place value `p = 1, 10, 100…`, ones at that place = `(n / (p*10)) * p + min(max(n % (p*10) − p + 1, 0), p)`. It's the tight walk done by hand.
- *"Why is `int` safe?"* For n ≤ 10^9 the answer is at most about 9·10^8 (we print 900,000,001 for n = 10^9), below `2^31 − 1`. For n up to 10^18, switch to `long`.

---

### 6.4 Non-negative Integers without Consecutive Ones (LC 600) · Hard

**Problem.** Count `x` in `[0, n]` whose binary form has no two adjacent 1 bits. `1 ≤ n ≤ 10^9`. For n = 5: 0, 1, 2, 4, 5 → 5 (3 = `11` is out).

**Think it through.** This is digit DP in **base 2**. Same template, but the digits are bits and the free limit is 1 instead of 9.
1. **Brute force:** loop 0..n and test `(x & (x >> 1)) == 0`. Too slow for 10^9.
2. **State:** position in the binary string, the **previous bit**, and tight. No `started`: a leading 0 has a previous bit of 0, which never blocks anything.
3. **Meaning sentence:** **`count(pos, prevBit, tight)` = how many ways to fill bits `pos..len−1` with no `11` anywhere, given the bit before is `prevBit`.**
4. **Transition:** try bit `b ≤ limit`; skip `b = 1` when `prevBit = 1`.
5. **Base case:** `pos == len` → 1 (0 counts too).
6. **Order:** memo or right-to-left table.
7. **Answer:** `count(0, 0, true)`.
8. **Complexity:** 30 bits × 2 × 2 states × 2 choices.

**Memoization:**
```java
char[] bits;
int len;
int[][] memo;

public int findIntegers(int n) {
    // Binary digits of n, most significant first, e.g. 5 -> "101".
    bits = Integer.toBinaryString(n).toCharArray();
    len = bits.length;
    // memo[pos][prevBit]; -1 = not computed
    memo = new int[len][2];
    for (int[] row : memo) {
        Arrays.fill(row, -1);
    }
    return count(0, 0, true);
}

int count(int pos, int prevBit, boolean tight) {
    if (pos == len) {
        return 1;
    }
    if (!tight && memo[pos][prevBit] != -1) {
        return memo[pos][prevBit];
    }
    int limit = 1;
    if (tight) {
        limit = bits[pos] - '0';
    }
    int total = 0;
    for (int b = 0; b <= limit; b++) {
        // Two 1s in a row are forbidden.
        if (b == 1 && prevBit == 1) {
            continue;
        }
        total += count(pos + 1, b, tight && b == limit);
    }
    if (!tight) {
        memo[pos][prevBit] = total;
    }
    return total;
}
```

**Bottom-up table:**
```java
public int findIntegersTable(int n) {
    char[] bs = Integer.toBinaryString(n).toCharArray();
    int m = bs.length;
    // dp[pos][prevBit][tight]
    int[][][] dp = new int[m + 1][2][2];
    for (int p = 0; p <= 1; p++) {
        dp[m][p][0] = 1;
        dp[m][p][1] = 1;
    }
    for (int pos = m - 1; pos >= 0; pos--) {
        for (int prev = 0; prev <= 1; prev++) {
            for (int t = 0; t <= 1; t++) {
                int limit = 1;
                if (t == 1) {
                    limit = bs[pos] - '0';
                }
                int total = 0;
                for (int b = 0; b <= limit; b++) {
                    if (b == 1 && prev == 1) {
                        continue;
                    }
                    int nt = 0;
                    if (t == 1 && b == limit) {
                        nt = 1;
                    }
                    total += dp[pos + 1][b][nt];
                }
                dp[pos][prev][t] = total;
            }
        }
    }
    return dp[0][0][1];
}
```

**Dry run (n = 5 = `101`), real table values** `dp[pos][prev][tight]`:

| pos | prev 0, free | prev 0, tight | prev 1, free | prev 1, tight |
|---|---|---|---|---|
| 3 (end) | 1 | 1 | 1 | 1 |
| 2 (bit `1`) | 2 | 2 | 1 | 1 |
| 1 (bit `0`) | 3 | 2 | 2 | 2 |
| 0 (bit `1`) | 5 | **5** | 3 | 3 |

Free counts are Fibonacci numbers (1, 2, 3, 5…). That's the famous fact: free `k`-bit strings with no `11` number `Fib(k+2)`.

**Complexity:** O(log n) time and space.

**The trap:** using `Integer.toString(n)` (base 10) instead of `Integer.toBinaryString(n)`, or keeping the free limit at 9. In binary the free limit is 1.

**Follow-ups a senior interviewer asks:**
- *"Do it without memo."* Precompute `fib[k]` = free `k`-bit strings. Walk the bits of n from the top. On each 1 bit at height `k`, add `fib[k]` (put a 0 here, rest free). If you see two 1 bits in a row, stop (n itself is invalid); otherwise add 1 at the end for n.
- *"Count numbers ≤ n with exactly k set bits."* State `(pos, bitsUsed, tight)`, return 1 only if `bitsUsed == k`.

---

### 6.5 AtCoder DP S: Digit Sum · 🔴

**Problem.** Count integers `x` in `[1, K]` whose digit sum is a multiple of `D`. Print it mod `10^9 + 7`. `1 ≤ K < 10^10000` (K has up to 10,000 digits, so it is a **string**), `1 ≤ D ≤ 100`. Link: https://atcoder.jp/contests/dp/tasks/dp_s

**Think it through.**
1. **Brute force:** loop to K. K has 10,000 digits. Not happening.
2. **State:** position, digit sum **mod D** (we only care whether it's a multiple of D, so the remainder is enough), tight. No `started`: zeros don't change the sum.
3. **Meaning sentence:** **`count(pos, sumMod, tight)` = how many ways to fill positions `pos..len−1` so the total digit sum is ≡ 0 (mod D), given the prefix sum is `sumMod`.**
4. **Transition:** `nextSum = (sumMod + digit) % D` for `digit ≤ limit`.
5. **Base case:** `pos == len` → 1 if `sumMod == 0`.
6. **Order:** memo or forward table.
7. **Answer:** `count(0, 0, true) − 1`. We subtract 1 because `x = 0` (digit sum 0) was counted, and the problem starts at 1.
8. **Complexity:** `10^4 positions × 100 remainders × 10 digits = 10^7` steps.

**Memoization:** correct, but the recursion goes 10,000 calls deep. Java's default stack usually survives that on a modern JVM, but some judges run with smaller stacks, and a `StackOverflowError` is a silent loss. The bottom-up version has no depth at all.
```java
static final long MOD = 1_000_000_007L;
static String kDigits;
static int dd;
static long[][] memo;

static long solveMemo(String k, int d) {
    kDigits = k;
    dd = d;
    memo = new long[k.length()][d];
    for (long[] row : memo) {
        Arrays.fill(row, -1);
    }
    long total = count(0, 0, true);
    return (total - 1 + MOD) % MOD;
}

static long count(int pos, int sumMod, boolean tight) {
    if (pos == kDigits.length()) {
        if (sumMod == 0) {
            return 1;
        }
        return 0;
    }
    if (!tight && memo[pos][sumMod] != -1) {
        return memo[pos][sumMod];
    }
    int limit = 9;
    if (tight) {
        limit = kDigits.charAt(pos) - '0';
    }
    long total = 0;
    for (int digit = 0; digit <= limit; digit++) {
        int nextSum = (sumMod + digit) % dd;
        total += count(pos + 1, nextSum, tight && digit == limit);
        total %= MOD;
    }
    if (!tight) {
        memo[pos][sumMod] = total;
    }
    return total;
}
```

**Bottom-up, the version to submit.** This is a **forward** table: instead of "ways to finish", we keep "how many prefixes so far end in each remainder". The trick: there is only one tight prefix (rule 3), so we track it as a single number `tightSum`, and keep an array `free[r]` for all the free prefixes.

Full program (AtCoder reads `K` then `D` from standard input):
```java
import java.util.*;
import java.io.*;
public class DigitSum {
    static final long MOD = 1_000_000_007L;

    // Count x in [1, K] whose digit sum is a multiple of D.
    static long solve(String k, int d) {
        int len = k.length();
        // free[r] = numbers of prefixes already smaller than K's prefix, digit sum mod D = r
        long[] free = new long[d];
        // Digit sum (mod D) of K's own prefix: the single tight path.
        int tightSum = 0;
        for (int pos = 0; pos < len; pos++) {
            int limit = k.charAt(pos) - '0';
            long[] nextFree = new long[d];
            // Free prefixes may take any digit 0..9 and stay free.
            for (int r = 0; r < d; r++) {
                if (free[r] == 0) {
                    continue;
                }
                for (int digit = 0; digit <= 9; digit++) {
                    int nr = (r + digit) % d;
                    nextFree[nr] = (nextFree[nr] + free[r]) % MOD;
                }
            }
            // The tight prefix: a digit below the limit makes it free.
            for (int digit = 0; digit < limit; digit++) {
                int nr = (tightSum + digit) % d;
                nextFree[nr] = (nextFree[nr] + 1) % MOD;
            }
            // Taking exactly the limit keeps it tight.
            tightSum = (tightSum + limit) % d;
            free = nextFree;
        }
        // Numbers in [0, K] with sum % D == 0: free ones plus K itself.
        long total = free[0];
        if (tightSum == 0) {
            total = (total + 1) % MOD;
        }
        // Remove x = 0 (its digit sum is 0, so it was counted).
        total = (total - 1 + MOD) % MOD;
        return total;
    }

    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        String k = br.readLine().trim();
        int d = Integer.parseInt(br.readLine().trim());
        System.out.println(solve(k, d));
    }
}
```

**Dry run (K = 30, D = 4), real output:**

| after pos | digit of K | `free[0..3]` | `tightSum` |
|---|---|---|---|
| 0 | 3 | `[1, 1, 1, 0]` (prefixes 0, 1, 2) | 3 |
| 1 | 0 | `[7, 8, 8, 7]` | 3 |

End: `free[0] = 7` (the numbers 0, 4, 8, 13, 17, 22, 26), `tightSum = 3` so 30 itself is not counted, minus 1 for zero: **6**. Matches the sample.

**Complexity:** O(len × D × 10) time = 10^7. O(D) memory.

**The trap:** forgetting to remove `x = 0`. Its digit sum is 0, which is a multiple of every D, so it is always counted. The second trap: `(total - 1) % MOD` can be negative in Java when `total` is 0 after the mod. Write `(total - 1 + MOD) % MOD`.

**Follow-ups a senior interviewer asks:**
- *"Count numbers in [L, R] where L is also a huge string."* You can't compute `L − 1` with a `long`. Either do string subtraction, or compute `f(R) − f(L)` and add 1 if L itself is good.
- *"Digit sum exactly S instead of mod D?"* Track the sum itself, capped at S (anything above S can be dropped).
- *"Number divisible by D (value, not digit sum)?"* Track `value mod D`: `nextMod = (mod * 10 + digit) % D`.

---

### 6.6 CSES: Counting Numbers · 🔴

**Problem.** Count integers in `[a, b]` with no two adjacent digits equal. `0 ≤ a ≤ b ≤ 10^18`. Link: https://cses.fi/problemset/task/2220. Example: `123 321` → 171.

**Think it through.**
1. **Brute force:** loop a..b. Up to 10^18 numbers: impossible.
2. **State:** position, **previous real digit** (use 10 to mean "none yet"), tight, started. Here `started` is required: in `0005`, the zeros are not real digits, so they must not block the 5, and they must not count as "two adjacent zeros".
3. **Meaning sentence:** **`count(pos, prev, tight, started)` = how many ways to fill positions `pos..len−1` with no digit equal to the one before it.**
4. **Transition:** a leading zero keeps `prev = 10`. A real digit `d` is allowed only if `d != prev`, and becomes the new `prev`.
5. **Base case:** `pos == len` → 1. The all-zeros path is the number 0, which is valid.
6. **Order:** memo.
7. **Answer:** `f(b) − f(a − 1)`, with `f(−1) = 0`.
8. **Complexity:** `19 positions × 11 prev × 2` states × 10 digits ≈ 4,000 steps per call.

Why `prev = 10` for "none"? Digits are 0–9, so 10 can never equal a real digit, and `d == prev` is automatically false. No extra `if` needed.

Full program:
```java
import java.util.*;
import java.io.*;
public class CsesCounting {
    static char[] digits;
    static int len;
    // memo[pos][prev][started]; prev = 10 means "no previous digit"
    static long[][][] memo;

    // How many numbers in [0, x] have no two adjacent equal digits.
    static long countUpTo(long x) {
        // f(-1) = 0: there are no numbers in [0, -1].
        if (x < 0) {
            return 0;
        }
        digits = Long.toString(x).toCharArray();
        len = digits.length;
        // A fresh memo per bound: "pos" means different things for different lengths.
        memo = new long[len][11][2];
        for (long[][] a : memo) {
            for (long[] b : a) {
                Arrays.fill(b, -1);
            }
        }
        return count(0, 10, true, false);
    }

    static long count(int pos, int prev, boolean tight, boolean started) {
        // Built a full number (all zeros = the number 0, which is fine).
        if (pos == len) {
            return 1;
        }
        int s = 0;
        if (started) {
            s = 1;
        }
        if (!tight && memo[pos][prev][s] != -1) {
            return memo[pos][prev][s];
        }
        int limit = 9;
        if (tight) {
            limit = digits[pos] - '0';
        }
        long total = 0;
        for (int d = 0; d <= limit; d++) {
            boolean nextTight = tight && d == limit;
            // Leading zero: no real digit yet, so there is still no "previous".
            if (!started && d == 0) {
                total += count(pos + 1, 10, nextTight, false);
                continue;
            }
            // Same as the previous real digit: forbidden.
            if (d == prev) {
                continue;
            }
            total += count(pos + 1, d, nextTight, true);
        }
        if (!tight) {
            memo[pos][prev][s] = total;
        }
        return total;
    }

    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());
        long a = Long.parseLong(st.nextToken());
        long b = Long.parseLong(st.nextToken());
        // Answer for [a, b] = f(b) - f(a - 1).
        System.out.println(countUpTo(b) - countUpTo(a - 1));
    }
}
```

**Dry run (a = 123, b = 321), real output:**

| call | value |
|---|---|
| `f(321)` | 273 |
| `f(a − 1) = f(122)` | 102 |
| answer | **171** |

Sanity check of `f(122)`: 0–9 give 10. Two-digit numbers: 90, minus the 9 doubles (11…99) = 81. From 100 to 122: 101–109 are fine (9 numbers; 100 has `00`), 110–119 all start with `11`, then 120 and 121 are fine, 122 is not: 11 numbers. Total 10 + 81 + 11 = 102. ✓

**Complexity:** O(19 × 11 × 2 × 10) per bound.

**The traps:**
- **Reusing the memo between `f(b)` and `f(a − 1)`.** The two bounds can have different lengths, and `memo[pos]` means "`len − pos` digits left", which changes with `len`. That's why `countUpTo` allocates a fresh memo.
- **`a = 0`.** Then `a − 1 = −1`; `Long.toString(-1)` would produce `"-1"` and crash on the `'-'`. The guard `if (x < 0) return 0;` handles it.
- Counting 0 twice or not at all: here the all-zero path is the number 0, counted exactly once.

**Follow-ups a senior interviewer asks:**
- *"Stepping numbers: adjacent digits differ by exactly 1"* (LC 2801). Change the condition to `Math.abs(d − prev) == 1`, and the bounds are strings, so use the "`f(R) − f(L)` + check L" trick.
- *"Why is `prev` part of the memo key, but not `tight`?"* `prev` changes the answer of a free state (after a 5, digit 5 is banned). Tight states are single-use.

---

### 6.7 Numbers With Repeated Digits (LC 1012) · Hard

**Problem.** Count integers in `[1, n]` that have **at least one** repeated digit. `1 ≤ n ≤ 10^9`. For n = 100: 11, 22, …, 99, 100 → 10.

**Think it through.**
1. **Brute force:** loop 1..n, check with a `boolean[10]`. 10^9: too slow.
2. **Complement first.** "At least one repeat" is awkward to track (once it happens, you'd need a flag, and the mask is still needed before that). The opposite, "all digits distinct", is a clean mask DP. So: **repeated = n − (distinct numbers in [1, n])**. This is **complement counting**.
3. **State:** position, mask of used digits, tight, started.
4. **Meaning sentence:** **`count(pos, mask, tight, started)` = how many ways to fill positions `pos..len−1` with no digit already in `mask`.**
5. **Transition:** as in 6.2, but the limit comes from n.
6. **Base case:** `pos == len` → 1 (this includes the number 0).
7. **Answer:** `n − (count(0, 0, true, false) − 1)`. The `− 1` removes 0, which isn't in [1, n].
8. **Complexity:** `10 × 2 × 1024` states × 10 digits ≈ 200,000 steps.

```java
char[] digits;
int len;
int[][][] memo;

public int numDupDigitsAtMostN(int n) {
    digits = String.valueOf(n).toCharArray();
    len = digits.length;
    // memo[pos][started][mask]; -1 = not computed
    memo = new int[len][2][1 << 10];
    for (int[][] a : memo) {
        for (int[] b : a) {
            Arrays.fill(b, -1);
        }
    }
    // count(...) counts 0..n with all-distinct digits, including 0.
    int uniqueFromZero = count(0, 0, true, false);
    // Remove the number 0, which is not in [1, n].
    int uniqueFromOne = uniqueFromZero - 1;
    // Complement: repeated = all - unique.
    return n - uniqueFromOne;
}

int count(int pos, int mask, boolean tight, boolean started) {
    if (pos == len) {
        return 1;
    }
    int s = 0;
    if (started) {
        s = 1;
    }
    if (!tight && memo[pos][s][mask] != -1) {
        return memo[pos][s][mask];
    }
    int limit = 9;
    if (tight) {
        limit = digits[pos] - '0';
    }
    int total = 0;
    for (int d = 0; d <= limit; d++) {
        boolean nextTight = tight && d == limit;
        // Leading zero: not a real digit, so it does not go in the mask.
        if (!started && d == 0) {
            total += count(pos + 1, mask, nextTight, false);
            continue;
        }
        if ((mask & (1 << d)) != 0) {
            continue;
        }
        total += count(pos + 1, mask | (1 << d), nextTight, true);
    }
    if (!tight) {
        memo[pos][s][mask] = total;
    }
    return total;
}
```

**Dry run (n = 20), real output:**

| quantity | value | check |
|---|---|---|
| `uniqueFromZero` | 20 | 0–9 (10) + 10, 12–19 (9) + 20 (1) = 20 |
| `uniqueFromOne` | 19 | remove 0 |
| answer `20 − 19` | **1** | only 11 |

**Complexity:** O(len × 2 × 1024 × 10). O(len × 2048) memory.

**The trap:** forgetting the `− 1` for zero gives an answer one too large. The second trap is the leading-zero mask bug from 6.2: with n = 1000 (4 digits), the number 102 is built as `0102`. Without `started`, the leading 0 enters the mask, the real 0 looks like a repeat, and 102 is wrongly counted as "repeated". The `started` flag keeps leading zeros out of the mask.

**Follow-ups a senior interviewer asks:**
- *"Why not track 'has a repeat' directly?"* You can: add a boolean `repeated` to the state. It doubles the states and is easier to get wrong. Complement counting is the standard senior move whenever the property is "at least one …".
- *"Count numbers with exactly one repeated digit pair?"* Now the complement trick fails; track a small counter in the state.
- *"The count of distinct-digit numbers for n ≥ 9,876,543,210 stops growing. Why?"* There are only 10 digits; no number with 11+ digits can have them all distinct.

---

## 7. Practice ladder (do in order)

Solve each with the template first. Write the meaning sentence before any code.

- 🟢 **357** Count Numbers with Unique Digits (with the template, not the formula) · **788** Rotated Digits (state: "has a digit that changes", "has an invalid digit")
- 🟡 **902** Numbers At Most N Given Digit Set · **600** Non-negative Integers without Consecutive Ones · **2376** Count Special Integers · **233** Number of Digit One
- 🔴 **1012** Numbers With Repeated Digits · **2719** Count of Integers (digit sum in a range, bounds as strings) · **2801** Count Stepping Numbers in Range · **2827** Number of Beautiful Integers in the Range (even/odd counts plus mod k) · **1397** Find All Good Strings (digit DP over letters plus KMP)
- **AtCoder DP Contest:** [S: Digit Sum](https://atcoder.jp/contests/dp/tasks/dp_s)
- **CSES:** [Counting Numbers](https://cses.fi/problemset/task/2220)

---

## 8. Self-test (answer before opening)

1. Why is the answer for `[L, R]` equal to `f(R) − f(L − 1)` and not `f(R) − f(L)`?
<details><summary>Answer</summary>

`f(L)` counts L itself. Subtracting it would remove L from the range. `f(L − 1)` counts exactly the numbers below L.
</details>

2. You are counting up to 4271 and chose `4`, `1`. What is the limit for the next digit, and are you tight?
<details><summary>Answer</summary>

You are free: 1 is below n's second digit 2. The limit is 9 for every remaining position.
</details>

3. Write the line that computes the next tight flag.
<details><summary>Answer</summary>

`boolean nextTight = tight && d == limit;`. You stay tight only if you were tight and copied the ceiling digit exactly.
</details>

4. Why does the memo skip tight states? What's the bug if you cache them without a tight dimension?
<details><summary>Answer</summary>

There is only one tight path (the one copying N), so each tight state is computed once; caching gains nothing. If you cache a tight result under a key without tight, a later free call with the same key reads the smaller, capped answer and the total comes out too low.
</details>

5. Name a property where leading zeros change the answer, and one where they don't.
<details><summary>Answer</summary>

Changes it: all digits distinct, no two adjacent equal digits, counting the digit 0. Doesn't: digit sum, counting ones, divisibility by D. Leading zeros add 0 to a sum and are never a 1.
</details>

6. Why must you use a fresh memo for `f(R)` and `f(L − 1)` in the template?
<details><summary>Answer</summary>

A free state at `pos` stands for "`len − pos` digits remain". If R has 19 digits and L − 1 has 5, `memo[3]` means 16 digits left in one and 2 in the other. Either reset the memo per call or index it by digits remaining.
</details>

7. In AtCoder S, why do we subtract 1 at the end?
<details><summary>Answer</summary>

The DP counts the all-zeros path, which is the number 0. Its digit sum is 0, a multiple of every D. The problem counts from 1, so 0 must be removed.
</details>

8. LC 1012 asks for "at least one repeated digit". Why count the opposite?
<details><summary>Answer</summary>

"All digits distinct" is a simple mask DP: a digit is allowed if its bit is 0. "At least one" would need an extra flag. Then answer = n − (distinct count in [1, n]).
</details>

9. What is the complexity of digit DP in general?
<details><summary>Answer</summary>

Positions × extra states × 2 (started) × digit choices. For example 19 × 11 × 2 × 10 for CSES Counting Numbers. Tight adds at most one state per position.
</details>

10. The bound K has 10,000 digits. What changes in your code?
<details><summary>Answer</summary>

Read K as a `String` (no `long`), take counts mod `10^9 + 7`, prefer a bottom-up loop to avoid 10,000-deep recursion, and handle `L − 1` by string subtraction or by `f(R) − f(L) + [L is good]`.
</details>

---

## 9. Interview playbook: what "excellent" sounds like

- "The range is up to 10^18 and the condition is about digits, so I'll use digit DP. I'll write `f(N)` = count in [0, N] and answer `f(R) − f(L − 1)`."
- "I build the number left to right. My state is position, a tight flag, a started flag, and `<extra>` because the property only needs `<extra>` to continue."
- "**Meaning sentence:** `count(pos, …)` is the number of ways to fill the remaining positions so the number is good."
- "Tight means my prefix equals N's prefix, so this digit is capped at `N[pos]`. I stay tight only if I pick exactly that digit."
- "I need `started` because leading zeros would wrongly `<enter the mask / count as a previous digit>`." (Or: "I can drop it because a leading zero adds nothing to the sum.")
- "I memoize only free states. There is one tight path, so caching it is pointless, and caching it without a tight key would be wrong."
- "Complexity: positions × states × 10. For 10^18 with a 1024 mask that's about 400k steps."
- Edge cases out loud: `L = 0` so `f(−1) = 0`; does 0 count; overflow (`long`, or mod); fresh memo per bound.

---

## 10. The one trap to remember

The memo key must describe everything that changes the answer. `tight` changes the answer (the cap is smaller), so either key on it or never cache tight states. `started` changes the answer whenever leading zeros would touch your property, so key on it. And `pos` only means "digits left" for one fixed length, so reset the memo for each bound. Almost every wrong digit DP answer is one of these three.
