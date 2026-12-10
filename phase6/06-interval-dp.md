# Topic 6: Interval DP
### *Solve every segment, shortest first, and ask what happens LAST*

**Before you start:** finish [00 DP From Zero](00-dp-from-zero.md). You need the DP Recipe, memoization and tabulation. Quick reminder: **top-down = memoization** means "recursion plus a cache". **Bottom-up = tabulation** means "loops that fill a table in an order where every answer you read is already there".

**Spot it first:** [Spotting DP → Interval / partition card](pattern-recognition.md#spot-it-cards) (Striver's three partition rules).

**By the end of this lesson you will:**
- know what `dp[l][r]` means and why we fill it **by length**, shortest segments first;
- ask the one question that cracks every interval problem: **"which element or split is processed LAST?"**;
- solve 9 classic problems (516, 647, CSES Removal Game / AtCoder L, AtCoder N, 1130, 312, 1547, 132, 664) with brute force, memo and bottom-up code;
- explain to an interviewer why "burst last" works in Burst Balloons and "burst first" does not.

---

## 1. The idea in everyday words

Picture a row of chocolate pieces on a table. A question about the whole row is hard. But a question about **one** piece is trivial. A question about **two neighbouring** pieces is easy if you already know the answers for each single piece. A question about **three** pieces is easy if you know every answer for two pieces. Keep going and you reach the whole row.

That is interval DP. The "subproblem" is always a **contiguous segment** `l..r` of the input (a substring, a sub-array, a piece of a stick). We solve all short segments first, then use them to solve longer ones.

The hard part is the **split**. To solve segment `l..r` you break it into smaller segments. The trick that makes the pieces independent is almost always to think about **the last thing that happens** in that segment:

- the last merge of slimes,
- the last balloon to burst,
- the root of a tree (the last node joined),
- the first cut on a stick (which is the same as "the last moment the stick is still whole").

If you pick the right "last" event, the left part and the right part stop influencing each other. Then `dp[l][r]` is just "best over every choice of k of (left answer + right answer + cost of the last event)".

---

## 2. The shape of an interval DP

### 2.1 The meaning of dp[l][r]

**`dp[l][r]` = the answer to the original question, asked only about the segment from index `l` to index `r` (both included).**

The final answer is usually `dp[0][n-1]`, the segment that covers everything.

### 2.2 Why we fill by LENGTH

Look at what a typical transition reads:

- `dp[l+1][r]` and `dp[l][r-1]` (drop one end), or
- `dp[l][k]` and `dp[k+1][r]` for some split `k`.

Every one of those is a **shorter** segment than `l..r`. So if we fill all segments of length 1, then all of length 2, then 3, ..., every value we read is already computed. That is the whole reason for the `len` loop.

The usual beginner bug is filling row by row with `l` going up from 0:

```
for l = 0..n-1:
    for r = l..n-1:
        dp[l][r] needs dp[l+1][r]   ← row l+1 is NOT filled yet. Wrong answer.
```

Two orders are correct:
1. **By length** (outer `len`, inner `l`). Works for every interval DP. Use this by default.
2. **`l` from right to left, `r` from left to right.** Also correct, because `dp[l+1][...]` (a later row) is ready and `dp[l][r-1]` (to the left in the same row) is ready. Handy for space optimisation.

### 2.3 The fill-order picture

For `n = 4`, the table is the upper triangle. Length 1 is the main diagonal. Each longer length is the next diagonal up and to the right. The answer `dp[0][3]` is the top-right corner, filled last.

```
            r=0     r=1     r=2     r=3
   l=0    [ len1 ] [ len2 ] [ len3 ] [ len4 ]  ← answer
   l=1       .     [ len1 ] [ len2 ] [ len3 ]
   l=2       .        .     [ len1 ] [ len2 ]
   l=3       .        .        .     [ len1 ]
```

```mermaid
flowchart BT
    A["len 1: dp[0][0] dp[1][1] dp[2][2] dp[3][3]"]
    B["len 2: dp[0][1] dp[1][2] dp[2][3]"]
    C["len 3: dp[0][2] dp[1][3]"]
    D["len 4: dp[0][3] = answer"]
    A --> B
    B --> C
    C --> D
```

And what one cell depends on (for a split-style problem):

```mermaid
flowchart TD
    X["dp[0][3]"]
    X --> S0["k=0: dp[0][0] + dp[1][3]"]
    X --> S1["k=1: dp[0][1] + dp[2][3]"]
    X --> S2["k=2: dp[0][2] + dp[3][3]"]
```

Every arrow points to a shorter segment. No cycles, so the order is valid.

### 2.4 The standard loop skeleton

```java
// dp[i][i] (length 1) is the base case, filled first
for (int len = 2; len <= n; len++) {
    // l is the left end; the right end is fixed by l and len
    for (int l = 0; l + len - 1 < n; l++) {
        int r = l + len - 1;
        // try every split / every choice for the "last" event
        for (int k = l; k < r; k++) {
            // dp[l][r] = best of dp[l][k] + dp[k+1][r] + cost(l, k, r)
        }
    }
}
```

Three nested loops over at most `n` values each: **O(n³) time, O(n²) memory**. In practice `n` is up to about 500 for these problems. When you see that limit, think interval DP.

---

## 3. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| Interval / segment | Contiguous range `l..r` | The subproblem: a piece of the input with no gaps | `"bba"` is the segment `1..3` of `"abbab"` |
| `len` loop | Fill by length | Guarantees shorter segments are solved first | `len = 1, 2, ..., n` |
| Split point `k` | Partition index | Where the segment is cut into `l..k` and `k+1..r` | `[10,20 | 30,40]` has `k = 1` |
| Last event | "Which is processed last?" | The choice that makes left and right independent | Last balloon burst, last slime merge |
| Padding / sentinels | Fake end elements | Add walls so the formula works at the edges | Balloons `[1, 3,1,5,8, 1]` |
| Prefix sum | Running total | Sum of any segment in O(1): `pre[r+1] - pre[l]` | `pre = [0,10,30,60,100]` |
| Minimax / score difference | Game DP | Store "my score minus opponent's" so one number covers both players | `dp[l][r] = max(a[l] - dp[l+1][r], a[r] - dp[l][r-1])` |
| Optimal substructure | — | Best answer for `l..r` is built from best answers of smaller segments | Best merge of 4 slimes uses best merges of its 2 halves |

---

## 4. How to recognise an interval DP problem

**Strong signals**
- The input is a **sequence** (string, array, stick) and operations act on **neighbours**: merge two adjacent items, remove from an end, burst and the neighbours close up.
- The answer for a part depends on that part's **two ends** (palindromes!).
- "Minimum cost to merge / cut / combine everything into one".
- Two players taking from **the left or right end**.
- `n ≤ 500` (or ≤ 3000 for O(n²) versions). O(n³) fits.

**Anti-signals**
- You only ever extend at one end: that is a prefix DP (`dp[i]`), see [01 1-D DP](01-1d-dp.md). (Palindrome Partitioning II mixes both, see 5.8.)
- Items can be picked in any order with no neighbour effect: knapsack or bitmask DP.
- Two different strings compared to each other: that is a two-string DP (LCS / edit distance, see [05 Two-String DP](05-two-string-dp.md)), which also uses `dp[i][j]` but `i` and `j` live in different strings.
- `n` up to 10⁵: O(n³) is impossible. Look for greedy or a monotonic stack (see 1130's follow-up).

---

## 5. Pattern / template table

| Pattern | Transition shape | Last-event question | Problems |
|---|---|---|---|
| P1. Shrink from the ends | `dp[l][r]` from `dp[l+1][r-1]`, `dp[l+1][r]`, `dp[l][r-1]` | "Do the two ends pair up?" | 516, 647, 5 |
| P2. Game on an interval | `max(a[l] - dp[l+1][r], a[r] - dp[l][r-1])` | "Which end do I take?" | CSES Removal Game, AtCoder L, LC 486, 877 |
| P3. Split / merge | `min over k of dp[l][k] + dp[k+1][r] + cost(l,r)` | "Where is the LAST merge?" | AtCoder N, 1130, 1000 |
| P4. Pick the last element (shared walls) | `max over k of dp[l][k] + cost(l,k,r) + dp[k][r]` | "Which item goes LAST?" | 312, 1547 |
| P5. Interval table + prefix DP | `pal[l][r]` then `cuts[i]` | "Where does the LAST piece start?" | 132 |
| P6. Merge equal characters | `dp[l][r-1] + 1` or `dp[l][k] + dp[k+1][r-1]` when `s[k]==s[r]` | "Who else is painted with `s[r]`?" | 664, 546 |

Note the difference between P3 and P4. In P3 the halves are `l..k` and `k+1..r` (no overlap). In P4 the halves are `l..k` and `k..r`: they **share** `k`, because `l`, `k` and `r` are walls that stay in place.

---

## Worked problems

### 5.1 Longest Palindromic Subsequence (LC 516) · Pattern P1

**Problem.** Given a string `s`, return the length of its longest palindromic subsequence. A subsequence keeps order but may skip characters. `"bbbab"` → `4` (`"bbbb"`). `"cbbd"` → `2` (`"bb"`).

**Think it through (DP Recipe).**
1. **Brute force.** Look at the two ends. If they are equal, they can both be in the palindrome: take them and solve the inside. If not, at least one of them is not used: try dropping the left, try dropping the right.
2. **State.** The segment `l..r` that is still left. Two numbers.
3. **Meaning sentence.** **`dp[l][r]` = length of the longest palindromic subsequence inside `s[l..r]`.**
4. **Transition (what is the last decision?).** The decision is about the outer pair.
   - `s[l] == s[r]`: `dp[l][r] = 2 + dp[l+1][r-1]`
   - otherwise: `dp[l][r] = max(dp[l+1][r], dp[l][r-1])`
5. **Base cases.** `dp[i][i] = 1`. An empty segment (`l > r`) is 0.
6. **Order.** Both cases read shorter segments, so fill by length.
7. **Answer.** `dp[0][n-1]`.
8. **Complexity.** n² states × O(1) = **O(n²)**.

Why is taking matching ends always safe? Suppose the best palindrome inside `l..r` does not use both. You can swap its outer letters for `s[l]` and `s[r]` (same letter, further out) and it stays a palindrome of at least the same length. So taking them never hurts.

**Step 1: brute recursion (exponential).**

```java
public int lpsBrute(String s) {
    return lpsRec(s, 0, s.length() - 1);
}

private int lpsRec(String s, int l, int r) {
    // empty segment: no characters, length 0
    if (l > r) return 0;
    // one character is a palindrome of length 1
    if (l == r) return 1;
    // ends match: keep both, solve the inside
    if (s.charAt(l) == s.charAt(r)) return 2 + lpsRec(s, l + 1, r - 1);
    // ends differ: drop one end, take the better result
    return Math.max(lpsRec(s, l + 1, r), lpsRec(s, l, r - 1));
}
```

`lpsRec(1, 3)` gets called from both `lpsRec(0, 3)` and `lpsRec(1, 4)`: overlapping subproblems. Exponential.

**Step 2: memoization.**

```java
private int[][] memo;

public int lpsMemo(String s) {
    int n = s.length();
    memo = new int[n][n];
    // -1 means "not computed yet"; real answers are always >= 0
    for (int[] row : memo) Arrays.fill(row, -1);
    return lpsTop(s, 0, n - 1);
}

private int lpsTop(String s, int l, int r) {
    if (l > r) return 0;
    if (l == r) return 1;
    // already solved this segment: reuse it
    if (memo[l][r] != -1) return memo[l][r];
    int best;
    if (s.charAt(l) == s.charAt(r)) {
        best = 2 + lpsTop(s, l + 1, r - 1);
    } else {
        best = Math.max(lpsTop(s, l + 1, r), lpsTop(s, l, r - 1));
    }
    // store before returning so no one computes it again
    memo[l][r] = best;
    return best;
}
```

**Step 3: bottom-up by length.**

```java
public int longestPalindromeSubseq(String s) {
    int n = s.length();
    // dp[l][r] = longest palindromic subsequence inside s[l..r]
    int[][] dp = new int[n][n];
    // length 1: every single character
    for (int i = 0; i < n; i++) {
        dp[i][i] = 1;
    }
    // grow the segment length from 2 up to n
    for (int len = 2; len <= n; len++) {
        // l is the left end; r is fixed by l and len
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            if (s.charAt(l) == s.charAt(r)) {
                // for len == 2 the inside is empty, dp[l+1][r-1] is the 0 below the diagonal
                dp[l][r] = 2 + dp[l + 1][r - 1];
            } else {
                dp[l][r] = Math.max(dp[l + 1][r], dp[l][r - 1]);
            }
        }
    }
    return dp[0][n - 1];
}
```

The cell below the diagonal (`dp[l+1][l]`, where `l+1 > l`) is never written, so it stays 0. That is exactly "empty segment = 0". It is a happy accident you should notice, not rely on blindly.

**Step 4: space optimised (O(n) memory).** Row `l` only reads row `l+1` and itself. Fill `l` from right to left and keep two rows.

```java
public int lpsSpace(String s) {
    int n = s.length();
    // prev holds row l+1 of the table, cur is row l being built
    int[] prev = new int[n];
    int[] cur = new int[n];
    // walk l from right to left so row l+1 is ready before row l
    for (int l = n - 1; l >= 0; l--) {
        cur[l] = 1;
        for (int r = l + 1; r < n; r++) {
            if (s.charAt(l) == s.charAt(r)) {
                // prev[r-1] is dp[l+1][r-1]; it is 0 when the inside is empty
                cur[r] = 2 + prev[r - 1];
            } else {
                // prev[r] is dp[l+1][r]; cur[r-1] is dp[l][r-1]
                cur[r] = Math.max(prev[r], cur[r - 1]);
            }
        }
        // swap the two rows so cur becomes prev for the next l
        int[] tmp = prev;
        prev = cur;
        cur = tmp;
        // clear the reused row so stale values never leak in
        Arrays.fill(cur, 0);
    }
    return prev[n - 1];
}
```

**Dry run.** `s = "bbbab"` (indices 0..4). Table printed by the program (`.` = unused):

| l \ r | 0 (b) | 1 (b) | 2 (b) | 3 (a) | 4 (b) |
|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 3 | **4** |
| 1 | . | 1 | 2 | 2 | 3 |
| 2 | . | . | 1 | 1 | 3 |
| 3 | . | . | . | 1 | 1 |
| 4 | . | . | . | . | 1 |

`dp[0][4]`: `s[0]='b' == s[4]='b'`, so `2 + dp[1][3] = 2 + 2 = 4`. ✓

**Complexity.** O(n²) time. O(n²) memory, or O(n) with two rows.

**The trap.** Looping `l` upward with `r` inside (row by row from the top). `dp[l+1][r]` is then still 0 and you get a wrong answer with no crash.

**Follow-ups a senior interviewer asks.**
- *Can you return the palindrome itself?* Walk the table from `(0, n-1)`: if ends match, take both and go to `(l+1, r-1)`; else move to whichever neighbour holds the larger value.
- *Another way to see it?* LPS(s) = LCS(s, reverse(s)). Same O(n²).
- *Min insertions to make s a palindrome (LC 1312)?* `n - LPS(s)`.

---

### 5.2 Palindromic Substrings, DP version (LC 647) · Pattern P1

**Problem.** Count substrings of `s` that are palindromes. Different positions count separately. `"abc"` → `3`. `"aaa"` → `6`.

**Think it through.**
1. **Brute force.** For every pair `(l, r)` check if `s[l..r]` is a palindrome. A recursive check: ends equal and the inside is a palindrome.
2. **State.** `(l, r)`.
3. **Meaning sentence.** **`pal[l][r]` = true when `s[l..r]` reads the same both ways.**
4. **Transition.** `pal[l][r] = (s[l] == s[r]) && pal[l+1][r-1]`. A substring (unlike a subsequence) cannot skip, so there is no "drop one end" branch.
5. **Base cases.** Length 1 is always true. Length 2 is true when the two letters match (the inside is empty).
6. **Order.** Reads `l+1..r-1`, which is shorter: fill by length.
7. **Answer.** Count of `true` cells.
8. **Complexity.** n² states × O(1) = O(n²).

**Step 1: brute recursion.** O(n³) in the worst case: n² substrings, each checked in O(n).

```java
public int countBrute(String s) {
    int n = s.length();
    int count = 0;
    for (int l = 0; l < n; l++) {
        for (int r = l; r < n; r++) {
            if (isPalRec(s, l, r)) count++;
        }
    }
    return count;
}

private boolean isPalRec(String s, int l, int r) {
    // zero or one character left: palindrome
    if (l >= r) return true;
    // ends must match and the inside must be a palindrome
    return s.charAt(l) == s.charAt(r) && isPalRec(s, l + 1, r - 1);
}
```

**Step 2: memoization.** `isPal(1,3)` is re-checked inside `isPal(0,4)`. Cache it. We use `Boolean` (the object) because `null` gives a free "not computed yet" marker that cannot be confused with `true` or `false`.

```java
private Boolean[][] palMemo;

public int countMemo(String s) {
    int n = s.length();
    // null means "not computed yet"
    palMemo = new Boolean[n][n];
    int count = 0;
    for (int l = 0; l < n; l++) {
        for (int r = l; r < n; r++) {
            if (isPalTop(s, l, r)) count++;
        }
    }
    return count;
}

private boolean isPalTop(String s, int l, int r) {
    if (l >= r) return true;
    if (palMemo[l][r] != null) return palMemo[l][r];
    boolean ans = s.charAt(l) == s.charAt(r) && isPalTop(s, l + 1, r - 1);
    palMemo[l][r] = ans;
    return ans;
}
```

**Step 3: bottom-up by length.**

```java
public int countSubstrings(String s) {
    int n = s.length();
    // pal[l][r] = true when s[l..r] is a palindrome
    boolean[][] pal = new boolean[n][n];
    int count = 0;
    for (int len = 1; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            // the two ends must be equal
            boolean endsMatch = s.charAt(l) == s.charAt(r);
            // len 1 and 2 have an empty or 1-char inside, always fine
            boolean insideOk = len <= 2 || pal[l + 1][r - 1];
            pal[l][r] = endsMatch && insideOk;
            if (pal[l][r]) count++;
        }
    }
    return count;
}
```

**Step 4: space optimised = expand around centres (O(1) memory).** Every palindrome has a centre: a character (odd length) or a gap (even length). From each of the `2n - 1` centres, grow outwards while the ends match. Each successful step is one more palindrome. This is the same recurrence read from the inside out.

```java
public int countCenters(String s) {
    int n = s.length();
    int count = 0;
    // 2n-1 centres: even c is a character, odd c is a gap between two characters
    for (int c = 0; c < 2 * n - 1; c++) {
        int l = c / 2;
        int r = l + c % 2;
        // grow outwards while the ends match
        while (l >= 0 && r < n && s.charAt(l) == s.charAt(r)) {
            count++;
            l--;
            r++;
        }
    }
    return count;
}
```

**Dry run.** `s = "aaa"`:

| len | segments | pal? | running count |
|---|---|---|---|
| 1 | (0,0) (1,1) (2,2) | T T T | 3 |
| 2 | (0,1) (1,2) | T T | 5 |
| 3 | (0,2) | ends `a==a`, inside (1,1) T → T | **6** |

Program output: `countSubstrings("abc") = 3`, `countSubstrings("aaa") = 6`. ✓

**Complexity.** O(n²) time for both DP and centres. O(n²) memory for the table, O(1) for centres.

**The trap.** Writing `pal[l+1][r-1]` for `len == 2`. Then `l+1 > r-1` and you read a cell below the diagonal that was never set: `false`. `"aa"` would wrongly fail. The `len <= 2 ||` guard fixes it.

**Follow-ups a senior interviewer asks.**
- *Longest palindromic substring (LC 5)?* Same table, track the longest `true`.
- *Can you do O(n)?* Manacher's algorithm. Name it, don't code it unless asked.
- *Why keep the table if centres use O(1)?* Because other problems (132 below) need to ask "is `s[j..i]` a palindrome?" in O(1) many times.

---

### 5.3 Removal Game (CSES) and Deque (AtCoder DP L) · Pattern P2

**Problem (CSES Removal Game).** A list of `n` numbers. Two players take turns removing the first or the last number and adding it to their score. Both play perfectly. What is the first player's score? `[4, 5, 1, 3]` → `8`.

**AtCoder DP L (Deque)** is the same game, but asks for `X - Y` (first player's total minus second player's). Same DP, you print the difference directly.

**Think it through.**
1. **Brute force.** On my turn, try taking left, try taking right. For each, the opponent then plays best on what remains.
2. **State.** Only the remaining segment `l..r` matters. Whose turn it is? We avoid storing it with a trick: always store the answer **from the view of the player about to move**.
3. **Meaning sentence.** **`dp[l][r]` = (score of the player to move) − (score of the other player), playing perfectly on `a[l..r]`.**
4. **Transition.** If I take `a[l]`, the opponent becomes "the player to move" on `l+1..r` and gets a lead of `dp[l+1][r]` over me. So my lead is `a[l] - dp[l+1][r]`. Same for the right end.
   `dp[l][r] = max(a[l] - dp[l+1][r], a[r] - dp[l][r-1])`
5. **Base cases.** `dp[i][i] = a[i]`. Empty segment = 0.
6. **Order.** By length.
7. **Answer.** `diff = dp[0][n-1]`. Since `me + opp = total` and `me - opp = diff`, **`me = (total + diff) / 2`**.
8. **Complexity.** n² × O(1) = O(n²). `n ≤ 5000` on CSES, so 25 million cells.

Why the difference trick? A "max my score" DP would need to know the opponent's best answer, which is a different number. The difference is **zero-sum**: what is good for them is exactly bad for me, so one number serves both players. This is called minimax.

Overflow: `n = 5000` values up to `10⁹` → totals up to `5·10¹²`. Use `long`.

**Step 1: brute recursion (returns the difference).**

```java
public long removalBrute(int[] a, int l, int r) {
    // no numbers left: difference 0
    if (l > r) return 0;
    // take left: I gain a[l], then opponent plays best on the rest
    long takeLeft = a[l] - removalBrute(a, l + 1, r);
    long takeRight = a[r] - removalBrute(a, l, r - 1);
    return Math.max(takeLeft, takeRight);
}
```

**Step 2: memoization.** The difference can be any number, even negative, so no value is safe as a "not computed" sentinel. Use a separate `boolean` table.

```java
private long[][] gameMemo;
private boolean[][] gameDone;

public long removalMemo(int[] a) {
    int n = a.length;
    gameMemo = new long[n][n];
    // separate "done" flags: a difference can be any value, even negative, so no sentinel is safe
    gameDone = new boolean[n][n];
    long diff = gameTop(a, 0, n - 1);
    long total = 0;
    for (int x : a) total += x;
    return (total + diff) / 2;
}

private long gameTop(int[] a, int l, int r) {
    if (l > r) return 0;
    if (gameDone[l][r]) return gameMemo[l][r];
    long takeLeft = a[l] - gameTop(a, l + 1, r);
    long takeRight = a[r] - gameTop(a, l, r - 1);
    gameMemo[l][r] = Math.max(takeLeft, takeRight);
    gameDone[l][r] = true;
    return gameMemo[l][r];
}
```

On CSES with `n = 5000`, the recursion is 5000 deep. That may overflow Java's default stack. Prefer bottom-up there.

**Step 3: bottom-up by length.**

```java
public long removalGame(int[] a) {
    int n = a.length;
    // dp[l][r] = (my score - opponent score) when I move first on a[l..r]
    long[][] dp = new long[n][n];
    for (int i = 0; i < n; i++) {
        // one number left: I take it
        dp[i][i] = a[i];
    }
    for (int len = 2; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            // after my move, the opponent is "first player" on the rest
            long takeLeft = a[l] - dp[l + 1][r];
            long takeRight = a[r] - dp[l][r - 1];
            dp[l][r] = Math.max(takeLeft, takeRight);
        }
    }
    long total = 0;
    for (int x : a) total += x;
    // me + opp = total and me - opp = diff, so me = (total + diff) / 2
    return (total + dp[0][n - 1]) / 2;
}
```

**Step 4: space optimised (one array).** For a fixed length, keep `d[l] = dp[l][l+len-1]`. When we compute the new `d[l]`, we need the old `d[l]` (`= dp[l][r-1]`) and the old `d[l+1]` (`= dp[l+1][r]`). Going left to right, `d[l+1]` has not been overwritten yet. A 5000 × 5000 `long` table is 200 MB; this version is 40 KB.

```java
public long removalSpace(int[] a) {
    int n = a.length;
    // d[l] = dp[l][l+len-1] for the current length
    long[] d = new long[n];
    for (int i = 0; i < n; i++) d[i] = a[i];
    for (int len = 2; len <= n; len++) {
        // l goes left to right; d[l+1] is still the old (len-1) value when we read it
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            // old d[l+1] = dp[l+1][r], old d[l] = dp[l][r-1]
            long takeLeft = a[l] - d[l + 1];
            long takeRight = a[r] - d[l];
            d[l] = Math.max(takeLeft, takeRight);
        }
    }
    long total = 0;
    for (int x : a) total += x;
    return (total + d[0]) / 2;
}
```

**Dry run.** `a = [4, 5, 1, 3]`, total 13. Program's difference table:

| l \ r | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | 4 | 1 | 0 | **3** |
| 1 | . | 5 | 4 | 3 |
| 2 | . | . | 1 | 2 |
| 3 | . | . | . | 3 |

`dp[0][3] = max(4 - dp[1][3], 3 - dp[0][2]) = max(4 - 3, 3 - 0) = 3`. Score = `(13 + 3) / 2 = 8`. ✓

**Complexity.** O(n²) time, O(n²) or O(n) memory.

**The trap.** Storing "my best score" and writing `a[l] + dp[l+1][r]`. That pretends I also move next. You must subtract the opponent's best, not add.

**Follow-ups a senior interviewer asks.**
- *LC 486 Predict the Winner / LC 877 Stone Game?* Same DP; answer `dp[0][n-1] >= 0`. For 877 (even count, odd total) the first player always wins: take all even-index or all odd-index piles.
- *What if a player may take up to k from either end?* The transition loops over the choices; state stays `(l, r)`.
- *Recover the moves?* At each state, pick the branch that achieved the max.

---

### 5.4 Slimes (AtCoder DP N) · Pattern P3

**Problem.** `n` slimes in a row with sizes `a[i]`. Repeatedly merge two **adjacent** slimes; merging sizes `x` and `y` costs `x + y` and makes one slime of size `x + y`. Minimum total cost to end with one slime? `[10, 20, 30, 40]` → `190`. `[10,10,10,10,10,10]` → `160`. `n ≤ 400`.

**Think it through.**
1. **Brute force.** Try every adjacent pair to merge first, recurse on the shorter row. That is about `(n-1)!` orders.
2. **State.** Thinking forward ("which pair first?") gives messy states (a row with some merged blobs). Instead think about the **last merge**. Every final slime of `l..r` was made by joining one slime built from `l..k` with one built from `k+1..r`. Those two sides never touched each other before that last merge, so they are independent subproblems.
3. **Meaning sentence.** **`dp[l][r]` = minimum cost to merge slimes `l..r` into one slime.**
4. **Transition.** The last merge costs the sum of the whole segment, whatever `k` is:
   `dp[l][r] = min over k in [l, r-1] of (dp[l][k] + dp[k+1][r]) + sum(l..r)`
5. **Base cases.** `dp[i][i] = 0` (already one slime).
6. **Order.** By length. Use prefix sums for `sum(l..r)`.
7. **Answer.** `dp[0][n-1]`.
8. **Complexity.** n² states × O(n) splits = **O(n³)** = 64 million for `n = 400`. Fine.

Overflow: sizes up to `10⁹`, 400 of them, and each element is paid up to `n` times: use `long`. `Long.MAX_VALUE` is our "no split tried yet" sentinel; it is always replaced because every segment of length ≥ 2 has at least one split.

**Memoization.**

```java
private long[][] slimeMemo;
private long[] pre;

public long slimesMemo(int[] a) {
    int n = a.length;
    pre = new long[n + 1];
    for (int i = 0; i < n; i++) pre[i + 1] = pre[i] + a[i];
    slimeMemo = new long[n][n];
    // -1 means "not computed"; real costs are always >= 0
    for (long[] row : slimeMemo) Arrays.fill(row, -1);
    return slimeTop(0, n - 1);
}

private long slimeTop(int l, int r) {
    // a single slime needs no merging
    if (l == r) return 0;
    if (slimeMemo[l][r] != -1) return slimeMemo[l][r];
    long best = Long.MAX_VALUE;
    // k = where the LAST merge splits the segment: [l..k] + [k+1..r]
    for (int k = l; k < r; k++) {
        long cost = slimeTop(l, k) + slimeTop(k + 1, r);
        if (cost < best) best = cost;
    }
    // the last merge always costs the whole segment's sum
    best += pre[r + 1] - pre[l];
    slimeMemo[l][r] = best;
    return best;
}
```

**Bottom-up.**

```java
public long slimes(int[] a) {
    int n = a.length;
    // prefix sums: sum of a[l..r] = pre[r+1] - pre[l]
    long[] pre = new long[n + 1];
    for (int i = 0; i < n; i++) {
        pre[i + 1] = pre[i] + a[i];
    }
    // dp[l][r] = min cost to merge a[l..r] into one slime; dp[i][i] = 0 by default
    long[][] dp = new long[n][n];
    for (int len = 2; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            long best = Long.MAX_VALUE;
            for (int k = l; k < r; k++) {
                long cost = dp[l][k] + dp[k + 1][r];
                if (cost < best) best = cost;
            }
            dp[l][r] = best + (pre[r + 1] - pre[l]);
        }
    }
    return dp[0][n - 1];
}
```

**Dry run.** `a = [10, 20, 30, 40]`:

| l \ r | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | 0 | 30 | 90 | **190** |
| 1 | . | 0 | 50 | 140 |
| 2 | . | . | 0 | 70 |
| 3 | . | . | . | 0 |

`dp[0][3]`: splits give `0+140=140`, `30+70=100`, `90+0=90`. Min 90, plus sum 100 → 190. ✓ (Merge 10+20, then 30+30, then 60+40: 30+60+100.)

**Complexity.** O(n³) time, O(n²) memory.

**The trap.** Thinking "the cost of a merge depends on the order, so I must track order". It does not: the last merge always costs `sum(l..r)`. Once you see that, the order of everything else is hidden inside the two halves.

**Follow-ups a senior interviewer asks.**
- *Why can't greedy (always merge the cheapest adjacent pair) work?* Counterexample `[4, 3, 2, 4]`: greedy pays 27, the DP finds 26. Greedy works only when any two slimes may be merged (Huffman coding).
- *n = 5000?* Knuth's optimisation: the best `k` for `[l][r]` lies between best `k` for `[l][r-1]` and for `[l+1][r]`. Drops to O(n²). See [12 DP Optimisations](12-dp-optimisations.md).
- *LC 1000 Merge Stones (merge K at a time)?* Add a third state: number of piles the segment is currently in.

---

### 5.5 Minimum Cost Tree From Leaf Values (LC 1130) · Pattern P3

**Problem.** Array `arr` gives the leaves of a binary tree, in order (in-order traversal). Every non-leaf node has exactly 2 children and its value is `(max leaf in left subtree) × (max leaf in right subtree)`. Return the minimum possible sum of the non-leaf values. `[6, 2, 4]` → `32`. `[4, 11]` → `44`.

**Think it through.**
1. **Brute force.** Try every tree shape.
2. **State.** The root splits the leaves into a left block `l..k` and a right block `k+1..r`. Each block is itself a tree over a contiguous range. "The root" is the **last** node built.
3. **Meaning sentence.** **`dp[l][r]` = minimum sum of non-leaf nodes for a tree whose leaves are `arr[l..r]`.**
4. **Transition.** `dp[l][r] = min over k of dp[l][k] + dp[k+1][r] + max(l..k) * max(k+1..r)`
5. **Base cases.** `dp[i][i] = 0` (a lone leaf has no non-leaf nodes).
6. **Order.** By length. Precompute `mx[l][r]` so each split is O(1).
7. **Answer.** `dp[0][n-1]`.
8. **Complexity.** O(n³), `n ≤ 40`. The answer fits in 32-bit (`< 2³¹` is guaranteed), so `int` is fine.

**Memoization.**

```java
private int[][] mctMemo;
private int[][] mxTable;

public int mctMemoSolve(int[] arr) {
    int n = arr.length;
    mxTable = new int[n][n];
    for (int l = 0; l < n; l++) {
        mxTable[l][l] = arr[l];
        for (int r = l + 1; r < n; r++) mxTable[l][r] = Math.max(mxTable[l][r - 1], arr[r]);
    }
    mctMemo = new int[n][n];
    for (int[] row : mctMemo) Arrays.fill(row, -1);
    return mctTop(0, n - 1);
}

private int mctTop(int l, int r) {
    // a single leaf has no non-leaf nodes
    if (l == r) return 0;
    if (mctMemo[l][r] != -1) return mctMemo[l][r];
    int best = Integer.MAX_VALUE;
    // k splits leaves into left subtree [l..k] and right subtree [k+1..r]
    for (int k = l; k < r; k++) {
        int root = mxTable[l][k] * mxTable[k + 1][r];
        int cost = mctTop(l, k) + mctTop(k + 1, r) + root;
        if (cost < best) best = cost;
    }
    mctMemo[l][r] = best;
    return best;
}
```

**Bottom-up.**

```java
public int mctFromLeafValues(int[] arr) {
    int n = arr.length;
    // mx[l][r] = largest leaf in arr[l..r]
    int[][] mx = new int[n][n];
    for (int l = 0; l < n; l++) {
        mx[l][l] = arr[l];
        for (int r = l + 1; r < n; r++) {
            mx[l][r] = Math.max(mx[l][r - 1], arr[r]);
        }
    }
    // dp[l][r] = min sum of non-leaf nodes for a tree over leaves arr[l..r]
    int[][] dp = new int[n][n];
    for (int len = 2; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            int best = Integer.MAX_VALUE;
            for (int k = l; k < r; k++) {
                // the root of this subtree is the product of the two sides' max leaves
                int root = mx[l][k] * mx[k + 1][r];
                int cost = dp[l][k] + dp[k + 1][r] + root;
                if (cost < best) best = cost;
            }
            dp[l][r] = best;
        }
    }
    return dp[0][n - 1];
}
```

**Dry run.** `arr = [6, 2, 4]`:

| l \ r | 0 | 1 | 2 |
|---|---|---|---|
| 0 | 0 | 12 | **32** |
| 1 | . | 0 | 8 |
| 2 | . | . | 0 |

`dp[0][2]`: `k=0`: `0 + 8 + 6·4 = 32`. `k=1`: `12 + 0 + 6·4 = 36`. Min 32. ✓

**Complexity.** O(n³) time, O(n²) memory.

**The trap.** Recomputing `max(l..k)` with a loop inside the `k` loop. Still correct, but O(n⁴). Precompute `mx`.

**Follow-ups a senior interviewer asks.**
- *Can you beat O(n³)?* Yes, O(n) with a monotonic stack. Building the tree is the same as repeatedly removing the smallest leaf `m` at cost `m × (smaller of its two neighbours)`. A small leaf should be used as early as possible with its cheapest neighbour:

```java
public int mctStack(int[] arr) {
    Deque<Integer> st = new ArrayDeque<>();
    // a huge sentinel at the bottom so the stack is never empty when we peek
    st.push(Integer.MAX_VALUE);
    int total = 0;
    for (int x : arr) {
        // the top is smaller than x: it is a local minimum, remove it now
        while (st.peek() <= x) {
            int mid = st.pop();
            // pair it with the cheaper of its two neighbours
            total += mid * Math.min(st.peek(), x);
        }
        st.push(x);
    }
    // the stack is now decreasing: merge from the top down
    while (st.size() > 2) {
        int top = st.pop();
        total += top * st.peek();
    }
    return total;
}
```

  In an interview, give the DP first (it is provably correct), then offer the stack as the optimisation.
- *How is this like Slimes?* Same "last merge" split; only the cost of the last merge differs.

---

### 5.6 Burst Balloons (LC 312) · Pattern P4 · the most important problem here

**Problem.** `n` balloons with numbers `nums[i]`. Bursting balloon `i` earns `left × nums[i] × right`, where `left` and `right` are its **current** neighbours (treat outside as 1). After the burst, the neighbours become adjacent. Maximise total coins. `[3, 1, 5, 8]` → `167`. `[1, 5]` → `10`.

**Why "burst FIRST" fails.** The natural idea: pick the first balloon `k` to burst, earn `nums[k-1] × nums[k] × nums[k+1]`, then solve left part and right part. But after `k` is gone, `k-1` and `k+1` are **neighbours**. Bursting `k-1` later gives coins that depend on `k+1`, which lives in the "right part". The two halves talk to each other. They are not independent, so "left answer + right answer" is wrong. The only exact state is "which subset of balloons is still alive", which is 2ⁿ states.

```mermaid
flowchart TD
    A["burst k FIRST"] --> B["k-1 and k+1 become neighbours"]
    B --> C["left part needs to know right part"]
    C --> D["not independent: no interval DP"]
    E["burst k LAST in (left, right)"] --> F["while others burst, k stays as a wall"]
    F --> G["left side only sees walls left and k"]
    F --> H["right side only sees walls k and right"]
    G --> I["independent subproblems"]
    H --> I
```

**Why "burst LAST" works.** Fix a segment with two **walls** `left` and `right` that are still alive (they are outside the segment). Ask: which balloon `k` between them bursts **last**? While all the others burst, `k` is still standing. So `k` acts as a wall. Everything in `(left, k)` only ever sees `left` and `k` as the outermost neighbours. Everything in `(k, right)` only sees `k` and `right`. The two sides cannot see each other, because `k` is in the way. Finally `k` bursts with neighbours exactly `left` and `right`, earning `b[left] × b[k] × b[right]`.

**Think it through.**
1. **Brute force.** Try every burst order: `n!`.
2. **State.** Pad the array: `b = [1, nums..., 1]`. State = the two walls `(left, right)`; the balloons strictly between them are the ones still to burst.
3. **Meaning sentence.** **`dp[left][right]` = max coins from bursting every balloon strictly between `left` and `right`, while `left` and `right` are still alive.**
4. **Transition.** `dp[left][right] = max over k in (left, right) of dp[left][k] + b[left]·b[k]·b[right] + dp[k][right]`. Note: the subproblems share `k` (open intervals).
5. **Base cases.** `dp[left][left+1] = 0` (nothing between).
6. **Order.** By gap `right - left` from 2 up to `n + 1`.
7. **Answer.** `dp[0][n+1]`.
8. **Complexity.** (n+2)² states × O(n) = O(n³). `n ≤ 300` → 27 million.

Values are ≤ 100, so one burst ≤ 10⁶ and the total stays well under 2³¹ for `n ≤ 300`: `int` is fine. `best` starts at 0 (coins are never negative).

**Memoization.**

```java
private int[][] burstMemo;
private int[] b;

public int burstMemoSolve(int[] nums) {
    int n = nums.length;
    b = new int[n + 2];
    b[0] = 1;
    b[n + 1] = 1;
    for (int i = 0; i < n; i++) b[i + 1] = nums[i];
    burstMemo = new int[n + 2][n + 2];
    for (int[] row : burstMemo) Arrays.fill(row, -1);
    return burstTop(0, n + 1);
}

private int burstTop(int left, int right) {
    // no balloon strictly between the two walls
    if (left + 1 == right) return 0;
    if (burstMemo[left][right] != -1) return burstMemo[left][right];
    int best = 0;
    // k = the balloon burst LAST between the walls left and right
    for (int k = left + 1; k < right; k++) {
        int gain = burstTop(left, k) + b[left] * b[k] * b[right] + burstTop(k, right);
        if (gain > best) best = gain;
    }
    burstMemo[left][right] = best;
    return best;
}
```

**Bottom-up.**

```java
public int maxCoins(int[] nums) {
    int n = nums.length;
    // pad with a 1 on each side: b[0] and b[n+1] are walls that never burst
    int[] b = new int[n + 2];
    b[0] = 1;
    b[n + 1] = 1;
    for (int i = 0; i < n; i++) {
        b[i + 1] = nums[i];
    }
    // dp[left][right] = best coins from bursting everything strictly between left and right
    int[][] dp = new int[n + 2][n + 2];
    // gap = right - left; gap 1 means nothing inside, value 0
    for (int gap = 2; gap <= n + 1; gap++) {
        for (int left = 0; left + gap <= n + 1; left++) {
            int right = left + gap;
            int best = 0;
            for (int k = left + 1; k < right; k++) {
                // k bursts last, so its neighbours at that moment are the walls left and right
                int gain = dp[left][k] + b[left] * b[k] * b[right] + dp[k][right];
                if (gain > best) best = gain;
            }
            dp[left][right] = best;
        }
    }
    return dp[0][n + 1];
}
```

**Dry run.** `nums = [3, 1, 5, 8]`, `b = [1, 3, 1, 5, 8, 1]`:

| left \ right | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 3 | 30 | 159 | **167** |
| 1 | . | 0 | 0 | 15 | 135 | 159 |
| 2 | . | . | 0 | 0 | 40 | 48 |
| 3 | . | . | . | 0 | 0 | 40 |
| 4 | . | . | . | . | 0 | 0 |
| 5 | . | . | . | . | . | 0 |

`dp[0][5]` with `k = 4` (the 8 bursts last): `dp[0][4] + 1·8·1 + dp[4][5] = 159 + 8 + 0 = 167`. ✓

**Complexity.** O(n³) time, O(n²) memory.

**The trap.** Using `nums[k-1]` and `nums[k+1]` as the neighbours in the formula. Those are the neighbours at the **start**, not when `k` bursts. With "burst last", the neighbours are the walls `b[left]` and `b[right]`.

**Follow-ups a senior interviewer asks.**
- *Why is the split `(left, k)` and `(k, right)` and not `(left, k-1)`?* Because `k` is still alive while both sides burst. It is a wall for both.
- *Reconstruct the order?* Store the best `k` per cell; recursively output left part, right part, then `k`.
- *Where else does "last" save you?* LC 1547 (next), LC 1039 Minimum Score Triangulation of Polygon (the triangle on edge `(l, r)` is the "last" one).

---

### 5.7 Minimum Cost to Cut a Stick (LC 1547) · Pattern P4

**Problem.** A stick of length `n` with marked positions `cuts`. Each cut costs the length of the piece being cut. You choose the order. Minimise the total. `n = 7, cuts = [1,3,4,5]` → `16`. `n = 9, cuts = [5,6,1,4,2]` → `22`.

**Think it through.**
1. **Brute force.** Try every order of cuts: `m!`.
2. **State.** Sort the cuts and add the stick ends: `p = [0, sorted cuts..., n]`. A piece is always `p[i]..p[j]` and the cuts left to make are those strictly between. This is the same "walls" picture as Burst Balloons.
3. **Meaning sentence.** **`dp[i][j]` = minimum cost to make every cut strictly between `p[i]` and `p[j]`, starting from that one piece.**
4. **Transition.** Choose the **first** cut `k` on this piece. It costs `p[j] - p[i]` (the whole piece). After it, the two pieces never interact again.
   `dp[i][j] = (p[j] - p[i]) + min over k in (i, j) of dp[i][k] + dp[k][j]`
   (In time-reversed form, cutting is "gluing", and the first cut is the **last** glue. Same idea as balloons.)
5. **Base cases.** `dp[i][i+1] = 0` (no cut inside).
6. **Order.** By gap `j - i`.
7. **Answer.** `dp[0][m+1]`.
8. **Complexity.** O(m³) with `m ≤ 100`. Note: it depends on the number of cuts, not on `n` (up to 10⁶). That is why we index by cut positions, not by stick coordinates.

**Memoization.**

```java
private int[][] cutMemo;
private int[] pos;

public int cutMemoSolve(int n, int[] cuts) {
    int m = cuts.length;
    pos = new int[m + 2];
    pos[0] = 0;
    pos[m + 1] = n;
    int[] sorted = cuts.clone();
    Arrays.sort(sorted);
    for (int i = 0; i < m; i++) pos[i + 1] = sorted[i];
    cutMemo = new int[m + 2][m + 2];
    for (int[] row : cutMemo) Arrays.fill(row, -1);
    return cutTop(0, m + 1);
}

private int cutTop(int i, int j) {
    // no cut position strictly between: nothing to pay
    if (i + 1 == j) return 0;
    if (cutMemo[i][j] != -1) return cutMemo[i][j];
    int best = Integer.MAX_VALUE;
    // k = the cut made FIRST on this piece
    for (int k = i + 1; k < j; k++) {
        int cost = cutTop(i, k) + cutTop(k, j);
        if (cost < best) best = cost;
    }
    // the first cut pays the full length of this piece
    cutMemo[i][j] = best + pos[j] - pos[i];
    return cutMemo[i][j];
}
```

**Bottom-up.**

```java
public int minCost(int n, int[] cuts) {
    int m = cuts.length;
    // p = 0, sorted cuts, n: every piece is p[i]..p[j]
    int[] p = new int[m + 2];
    int[] sorted = cuts.clone();
    Arrays.sort(sorted);
    p[0] = 0;
    for (int i = 0; i < m; i++) {
        p[i + 1] = sorted[i];
    }
    p[m + 1] = n;
    // dp[i][j] = min cost to make every cut strictly between p[i] and p[j]
    int[][] dp = new int[m + 2][m + 2];
    for (int gap = 2; gap <= m + 1; gap++) {
        for (int i = 0; i + gap <= m + 1; i++) {
            int j = i + gap;
            int best = Integer.MAX_VALUE;
            for (int k = i + 1; k < j; k++) {
                int cost = dp[i][k] + dp[k][j];
                if (cost < best) best = cost;
            }
            // whichever cut goes first, it costs the piece length p[j] - p[i]
            dp[i][j] = best + (p[j] - p[i]);
        }
    }
    return dp[0][m + 1];
}
```

`Integer.MAX_VALUE` is safe as the start of `best`: for `gap ≥ 2` the loop runs at least once and replaces it before we add anything. Max total is about `100 × 10⁶ = 10⁸`, which fits in `int`.

**Dry run.** `n = 7`, `p = [0, 1, 3, 4, 5, 7]`:

| i \ j | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 3 | 7 | 10 | **16** |
| 1 | . | 0 | 0 | 3 | 6 | 12 |
| 2 | . | . | 0 | 0 | 2 | 6 |
| 3 | . | . | . | 0 | 0 | 3 |
| 4 | . | . | . | . | 0 | 0 |
| 5 | . | . | . | . | . | 0 |

`dp[0][5]`: best split is `k = 2` (cut at 3 first): `dp[0][2] + dp[2][5] = 3 + 6 = 9`, plus 7 → 16. ✓

**Complexity.** O(m³) time, O(m²) memory.

**The trap.** Forgetting to sort `cuts`. The DP assumes `p[i] < p[k] < p[j]`; unsorted input gives garbage. Second trap: a table indexed by stick length (`10⁶ × 10⁶`).

**Follow-ups a senior interviewer asks.**
- *Same as which problem?* Slimes, in reverse: gluing the final pieces back, each glue costs the glued length. With pieces `p[k+1] - p[k]` it is literally Slimes.
- *Faster?* Knuth's optimisation gives O(m²).
- *2-D version?* CSES Rectangle Cutting (in the ladder): `dp[w][h]` over all horizontal and vertical cuts.

---

### 5.8 Palindrome Partitioning II (LC 132) · Pattern P5

**Problem.** Cut `s` into pieces that are all palindromes. Return the minimum number of cuts. `"aab"` → `1` (`"aa" | "b"`). `"a"` → `0`. `"ab"` → `1`.

**Think it through.**
1. **Brute force.** Choose the first palindrome piece `s[0..e]`, recurse on the rest. Exponential.
2. **State.** A full `cut[l][r]` interval DP would be O(n³). But pieces are always taken from left to right, so a **prefix** is enough. We still need an O(1) "is `s[j..i]` a palindrome?", which is the interval table from 5.2.
3. **Meaning sentence.** **`cuts[i]` = minimum cuts so that `s[0..i]` is split into palindromes.**
4. **Transition (last decision).** Where does the **last** piece start? If `s[j..i]` is a palindrome, then `cuts[i] = cuts[j-1] + 1`, or `0` if `j == 0`.
5. **Base cases.** `cuts[i]` starts at `i` (cut between every letter; single letters are palindromes).
6. **Order.** `pal` by length first, then `cuts` left to right.
7. **Answer.** `cuts[n-1]`.
8. **Complexity.** O(n²) for `pal` + O(n²) for `cuts` = **O(n²)**. `n ≤ 2000` → 4 million.

**Brute recursion** (pieces counted, so cuts = pieces − 1; we return −1 for the empty rest so the count works out):

```java
public int ppBrute(String s, int start) {
    if (start == s.length()) return -1;
    int best = Integer.MAX_VALUE;
    for (int end = start; end < s.length(); end++) {
        if (isPalRec(s, start, end)) best = Math.min(best, 1 + ppBrute(s, end + 1));
    }
    return best;
}
```

**Bottom-up (interval table + prefix DP).**

```java
public int minCut(String s) {
    int n = s.length();
    // pal[l][r] = true when s[l..r] is a palindrome (the interval-DP part)
    boolean[][] pal = new boolean[n][n];
    for (int len = 1; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            boolean endsMatch = s.charAt(l) == s.charAt(r);
            pal[l][r] = endsMatch && (len <= 2 || pal[l + 1][r - 1]);
        }
    }
    // cuts[i] = min cuts for the prefix s[0..i] (the linear-DP part)
    int[] cuts = new int[n];
    for (int i = 0; i < n; i++) {
        // worst case: cut between every character, i cuts
        int best = i;
        // j = start of the LAST palindrome piece s[j..i]
        for (int j = 0; j <= i; j++) {
            if (pal[j][i]) {
                if (j == 0) {
                    // the whole prefix is one palindrome: no cut needed
                    best = 0;
                } else if (cuts[j - 1] + 1 < best) {
                    best = cuts[j - 1] + 1;
                }
            }
        }
        cuts[i] = best;
    }
    return cuts[n - 1];
}
```

**Dry run.** `s = "aabba"`:

| i | prefix | palindromic last pieces `s[j..i]` | cuts[i] |
|---|---|---|---|
| 0 | a | `a` (j=0) | 0 |
| 1 | aa | `aa` (j=0) | 0 |
| 2 | aab | `b` (j=2) → cuts[1]+1 | 1 |
| 3 | aabb | `bb` (j=2) → cuts[1]+1 | 1 |
| 4 | aabba | `abba` (j=1) → cuts[0]+1 | **1** |

Answer `1`: `"a" | "abba"`. ✓

**Complexity.** O(n²) time and memory.

**The trap.** Using a full `dp[l][r]` with a split loop (O(n³), times out at `n = 2000`). The partition only grows at the right end, so 1-D is enough for the cut count.

**Follow-ups a senior interviewer asks.**
- *Return all partitions (LC 131)?* Backtracking with the same `pal` table.
- *O(n) memory for `pal`?* Expand around each centre and update `cuts[r]` from `cuts[l-1] + 1` during the expansion.

---

### 5.9 Strange Printer (LC 664) · Pattern P6

**Problem.** A printer prints one stroke per turn: a run of the **same** character over any range, covering what was there. Minimum turns to print `s`? `"aaabbb"` → `2`. `"aba"` → `2` (print `aaa`, then `b` in the middle).

**Think it through.**
1. **Brute force.** Search over all strokes (BFS over partial prints). Huge.
2. **State.** Segment `l..r`.
3. **Meaning sentence.** **`dp[l][r]` = minimum turns to print exactly `s[l..r]` on a blank segment.**
4. **Transition (who else is painted together with `s[r]`?).** Look at the last character `s[r]`.
   - It gets its own stroke: `dp[l][r-1] + 1`.
   - Or it shares a stroke with an earlier equal letter `s[k]` (`l ≤ k < r`). Then that stroke can simply be stretched to cover `r` for free, and the part between, `k+1..r-1`, is printed on top of it independently: `dp[l][k] + dp[k+1][r-1]`.
   
   Take the minimum. Why independent? The stroke that covers `k..r` is painted before anything inside `k+1..r-1` (anything painted later inside does not reach outside). So the inside is a fresh sub-problem, and `l..k` already pays for the stroke.
5. **Base cases.** `dp[i][i] = 1`. Empty inside (`k + 1 > r - 1`) costs 0.
6. **Order.** By length.
7. **Answer.** `dp[0][n-1]`.
8. **Complexity.** n² states × O(n) = O(n³), `n ≤ 100`.

**Memoization.**

```java
private int[][] prMemo;

public int printerMemo(String s) {
    int n = s.length();
    prMemo = new int[n][n];
    for (int[] row : prMemo) Arrays.fill(row, -1);
    return prTop(s, 0, n - 1);
}

private int prTop(String s, int l, int r) {
    // empty segment costs nothing
    if (l > r) return 0;
    if (prMemo[l][r] != -1) return prMemo[l][r];
    // option 1: s[r] gets its own turn
    int best = prTop(s, l, r - 1) + 1;
    // option 2: s[r] rides along with an earlier equal letter s[k]
    for (int k = l; k < r; k++) {
        if (s.charAt(k) == s.charAt(r)) {
            int cost = prTop(s, l, k) + prTop(s, k + 1, r - 1);
            if (cost < best) best = cost;
        }
    }
    prMemo[l][r] = best;
    return best;
}
```

**Bottom-up.**

```java
public int strangePrinter(String s) {
    int n = s.length();
    // dp[l][r] = min turns to print s[l..r]; row n is extra so dp[k+1][r-1] is safe to read
    int[][] dp = new int[n + 1][n];
    for (int i = 0; i < n; i++) {
        dp[i][i] = 1;
    }
    for (int len = 2; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            // s[r] printed by its own turn
            int best = dp[l][r - 1] + 1;
            for (int k = l; k < r; k++) {
                if (s.charAt(k) == s.charAt(r)) {
                    // the stroke that printed s[k] is stretched to cover r too
                    int inside = 0;
                    if (k + 1 <= r - 1) {
                        inside = dp[k + 1][r - 1];
                    }
                    int cost = dp[l][k] + inside;
                    if (cost < best) best = cost;
                }
            }
            dp[l][r] = best;
        }
    }
    return dp[0][n - 1];
}
```

**Dry run.** `s = "abab"`:

| l \ r | 0 (a) | 1 (b) | 2 (a) | 3 (b) |
|---|---|---|---|---|
| 0 | 1 | 2 | 2 | **3** |
| 1 | . | 1 | 2 | 2 |
| 2 | . | . | 1 | 2 |
| 3 | . | . | . | 1 |

`dp[0][3]`: own stroke `dp[0][2] + 1 = 3`; share with `k = 1` (`b`): `dp[0][1] + dp[2][2] = 2 + 1 = 3`. Min 3 (e.g. `aaaa`, then `b` at 1, then `b` at 3). ✓

**Complexity.** O(n³) time, O(n²) memory.

**The trap.** Writing `dp[l][k-1] + dp[k][r-1]` or forgetting the empty-inside case. Also: thinking "merge equal neighbours first" fixes everything. It helps speed (compress `"aaabbb"` to `"ab"`) but the DP is still needed.

**Follow-ups a senior interviewer asks.**
- *Why only look at `s[r]`'s partners, not every split?* Any optimal plan has `s[r]` either alone or in a stroke with some leftmost-touching equal letter; that `k` gives the split. Considering all `k` with `s[k] == s[r]` covers every case.
- *Related?* LC 546 Remove Boxes (needs a 3rd state: how many equal boxes are attached to the right), LC 1000 Merge Stones.

---

## Practice ladder (do in order)

🟢 **Warm-up (P1)**
- LC 5 Longest Palindromic Substring
- LC 647 Palindromic Substrings
- LC 516 Longest Palindromic Subsequence
- LC 1312 Minimum Insertion Steps to Make a String Palindrome

🟡 **Core**
- LC 486 Predict the Winner, LC 877 Stone Game
- CSES [Removal Game](https://cses.fi/problemset/task/1097)
- AtCoder DP [L - Deque](https://atcoder.jp/contests/dp/tasks/dp_l)
- AtCoder DP [N - Slimes](https://atcoder.jp/contests/dp/tasks/dp_n)
- LC 1130 Minimum Cost Tree From Leaf Values
- LC 1039 Minimum Score Triangulation of Polygon
- LC 375 Guess Number Higher or Lower II

🔴 **Hard**
- LC 312 Burst Balloons (think: which balloon bursts *last*)
- LC 1547 Minimum Cost to Cut a Stick
- LC 132 Palindrome Partitioning II
- LC 664 Strange Printer
- CSES [Rectangle Cutting](https://cses.fi/problemset/task/1744) (2-D cuts: `dp[w][h] = min over all vertical and horizontal cuts`)
- LC 1000 Minimum Cost to Merge Stones (stretch)
- LC 546 Remove Boxes (stretch: interval + extra count state)

Full problem sets: [AtCoder DP Contest](https://atcoder.jp/contests/dp), [CSES Problem Set](https://cses.fi/problemset/).

---

## Self-test

1. Why do we loop over `len` on the outside instead of `l` from 0 upwards?
<details><summary>Answer</summary>Every transition reads shorter segments (`dp[l+1][r]`, `dp[l][k]`, ...). Looping by length guarantees they are done. Looping `l` upward reads row `l+1` before it is filled.</details>

2. Name another fill order that is also correct.
<details><summary>Answer</summary>`l` from `n-1` down to 0, and inside it `r` from `l` up to `n-1`. Row `l+1` is finished, and `dp[l][r-1]` is to the left in the current row.</details>

3. In LC 516, why is it safe to always take both ends when they match?
<details><summary>Answer</summary>Any palindrome inside `l..r` can swap its outer pair for `s[l]`, `s[r]` and stay a palindrome of at least the same length. So matching ends never make things worse.</details>

4. In the Removal Game, why store the difference and not the first player's score?
<details><summary>Answer</summary>The difference is zero-sum, so the same number describes both players' view; the opponent's best is just `dp` of the rest, which we subtract. A score-only DP would need two tables (mine and theirs). At the end, `me = (total + diff) / 2`.</details>

5. Why does "burst first" fail in LC 312?
<details><summary>Answer</summary>After bursting `k`, its two neighbours become adjacent, so the left and right parts interact. Their answers cannot simply be added.</details>

6. Why are the subproblems in LC 312 `(left, k)` and `(k, right)`, sharing `k`?
<details><summary>Answer</summary>`k` bursts last, so it is alive while both sides burst. It is the right wall of the left side and the left wall of the right side.</details>

7. In Slimes, why does the last merge always cost `sum(l..r)`?
<details><summary>Answer</summary>The last merge joins the slime of `l..k` (size `sum(l..k)`) and the slime of `k+1..r` (size `sum(k+1..r)`). Total `sum(l..r)`, whatever `k` is.</details>

8. LC 1547 has `n` up to 10⁶. Why is the DP still fast?
<details><summary>Answer</summary>The state is indexed by cut positions (`m + 2 ≤ 102`), not stick coordinates. Complexity is O(m³).</details>

9. Why is LC 132 O(n²) and not O(n³)?
<details><summary>Answer</summary>Pieces are taken left to right, so a 1-D `cuts[i]` over prefixes is enough. The 2-D `pal` table is O(n²) and gives O(1) palindrome checks.</details>

10. In Strange Printer, what does `dp[l][k] + dp[k+1][r-1]` mean when `s[k] == s[r]`?
<details><summary>Answer</summary>The stroke that prints `s[k]` is extended to also cover `r` at no extra cost. The part strictly between (`k+1..r-1`) is printed on top of it, independently.</details>

---

## Interview playbook

- Say the state out loud: "`dp[l][r]` is the answer for the segment `l` to `r`; the final answer is `dp[0][n-1]`."
- Name the split question before writing code: "Which element is processed last?" Then explain why that choice makes the left and right parts independent.
- Explain the fill order: "Every transition uses shorter segments, so I loop by length." Interviewers often ask; have the diagonal picture ready.
- Handle the edges on purpose: padding with sentinel walls (balloons, stick ends), the empty-inside case, prefix sums for O(1) segment sums.
- State complexity as states × transition: "n² states, O(n) splits, O(n³) total; n is 300, so 27 million operations."
- Pick types consciously: `long` for sums of large values (Slimes, Removal Game), and say why your sentinel (`-1`, `MAX_VALUE`, a `done` table) cannot collide with a real answer.
- Offer the next level: Knuth's optimisation for merge-type problems, the monotonic stack for 1130, Manacher for palindromes. Name it, then let the interviewer decide.

---

## The one trap to remember

Splitting on the **first** action is the instinct, and it usually creates halves that still affect each other (the balloon neighbours that close up). Always ask **"what happens LAST in this segment?"** The last element or merge stays in place while everything else happens, so it walls off the left side from the right side. When the halves are truly independent, `dp[l][r] = best over k of (left + right + cost of the last step)` is correct. Then fill it by length.
