# Topic 5: Two-String DP
*Two strings, two pointers, one table: `dp[i][j]` answers the question for the first `i` characters of one and the first `j` of the other.*

**Before you start:** finish [00 DP From Zero](00-dp-from-zero.md) (memoization, tabulation, the DP Recipe). Grid DP (Topic 4) helps a lot: a two-string table is a grid where each cell looks up, left, and diagonally up-left.

**Spot it first:** [Spotting DP → Two strings card](pattern-recognition.md#spot-it-cards) (match → move both; no match → try each side).

**By the end of this lesson you will:**
- define states over **prefixes** and explain why the table is `(n+1) × (m+1)`;
- read every transition as an **arrow** into a cell: diagonal, up, or left;
- solve 8 classic problems (LCS, Delete Operation, Edit Distance, Interleaving String, Distinct Subsequences, Wildcard Matching, Regex Matching, Shortest Common Supersequence);
- rebuild the actual answer string by walking the table backwards;
- shrink the table to 2 rows, then to 1 row with the **diagonal variable** trick.

Quick reminder from Topic 0: **top-down = memoization** (recursion + cache), **bottom-up = tabulation** (loops filling a table). Both compute the same states. We use the 8-step **DP Recipe** on every problem.

---

## 1. The idea in everyday words

You have two shopping lists from two friends, written in the order they walk through the shop. You want the longest list of items that both of them will buy *in the same order*.

You don't compare the whole lists at once. You look at **the last item on each list**:
- If both lists end with "milk", great: milk is in the shared list, and you cross it off both.
- If they end differently, one of those two last items is not in the shared list. Try crossing off the last item of list A, or the last item of list B, and keep whichever leaves a better answer.

Every time you cross something off, you are left with **a shorter beginning of each list** (a *prefix*). The question for "the first 7 items of A and the first 4 items of B" is the same kind of question as the original, just smaller. That's the whole topic: every two-string problem asks, *"What happens to the last character of each prefix?"*

---

## 2. Prefixes and the `+1` table

### 2.1 The state
For strings `s` (length `n`) and `t` (length `m`):

> **`dp[i][j]` = the answer for `s[0..i)` and `t[0..j)`**, that is, the first `i` characters of `s` and the first `j` characters of `t`.

`i` runs from `0` to `n`, and `j` from `0` to `m`. So the table has **`n + 1` rows and `m + 1` columns**. Row `0` means "`s` is empty". Column `0` means "`t` is empty".

### 2.2 Why the extra row and column make life easy
Without them, the base case is "the first character of `s` against all of `t`", which needs special-case loops and is easy to get wrong. With them, the base case is "an empty string against something", and that is almost always obvious:

| Problem | Empty row/column value | Why |
|---|---|---|
| LCS | `0` | nothing in common with an empty string |
| Edit Distance | `dp[i][0] = i`, `dp[0][j] = j` | delete all `i` chars, or insert all `j` chars |
| Distinct Subsequences | `dp[i][0] = 1` | there is exactly one way to form the empty string: pick nothing |
| Matching (regex/wildcard) | `dp[0][0] = true` | empty matches empty |

The cost: character `i` of the *table* is `s.charAt(i - 1)` in Java. That `- 1` is the price of the extra row, and forgetting it is the #1 bug of this topic.

### 2.3 The three arrows
Every transition reads cells that are already filled:

```mermaid
flowchart LR
    D["dp[i-1][j-1] diagonal: use both last chars"] --> C["dp[i][j]"]
    U["dp[i-1][j] up: drop last char of s"] --> C
    L["dp[i][j-1] left: drop last char of t"] --> C
```

Because every arrow comes from a smaller `i` or a smaller `j`, filling the table **row by row, left to right** always computes dependencies first.

---

## 3. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| Prefix | prefix of length `i` | The first `i` characters | prefixes of `"cat"`: `""`, `"c"`, `"ca"`, `"cat"` |
| Subsequence | subsequence | Characters kept in order, gaps allowed | `"ace"` is a subsequence of `"abcde"` |
| Substring | substring | Characters kept in order, **no** gaps | `"bcd"` is a substring of `"abcde"`; `"ace"` is not |
| LCS | Longest Common Subsequence | Longest string that is a subsequence of both | LCS(`"abcde"`, `"ace"`) = `"ace"` |
| Edit distance | Levenshtein distance | Fewest insert/delete/replace steps to turn `s` into `t` | `"horse"` → `"ros"` takes 3 |
| Supersequence | supersequence | A string that contains both inputs as subsequences | `"cabac"` contains `"abac"` and `"cab"` |
| Reconstruction | answer reconstruction | Walk the filled table backwards to rebuild the actual string | LCS string, not just its length |
| Rolling rows | 2-row space optimisation | Keep only the previous and the current row | `int[] prev, cur` |
| Diagonal variable | 1-row trick | Save `dp[i-1][j-1]` in a variable before it gets overwritten | `int diag` in the inner loop |

---

## 4. How to recognise a two-string DP problem

**Strong signals**
- Two strings (or two arrays) and the answer depends on **order** in both.
- Words like *subsequence*, *transform*, *edit*, *delete to make equal*, *interleave*, *match a pattern*.
- Constraints around `n, m ≤ 1000` to `5000`: an `O(n·m)` table fits.
- A pattern with `?`, `*`, or `.`.

**Anti-signals (use something else)**
- **Substring** search for an exact pattern: KMP or Z-function (Phase 8), not DP.
- Order doesn't matter (anagram, same multiset of letters): counting with `int[26]`.
- One string only, ranges inside it (`"longest palindromic substring"`, `"burst balloons"`): Interval DP, Topic 6. (Exception: Longest Palindromic Subsequence = LCS(`s`, reverse(`s`)).)
- `n, m` around `10^5` each: `n·m = 10^10` is too slow; look for a greedy or two-pointer solution (for example, LC 392 Is Subsequence is just two pointers).

---

## 5. Pattern table

| Pattern | Meaning of `dp[i][j]` | Transition when last chars match | When they differ | Base |
|---|---|---|---|---|
| Longest common (LCS) | best length | `dp[i-1][j-1] + 1` | `max(up, left)` | 0 row/col |
| Min deletions (583, 712) | min cost to make prefixes equal | `dp[i-1][j-1]` | `min(up + cost, left + cost)` | `i`, `j` |
| Edit distance (72) | min ops | `dp[i-1][j-1]` | `1 + min(diag, up, left)` | `i`, `j` |
| Counting (115) | number of ways | `up + diag` | `up` | `dp[i][0] = 1` |
| Boolean match (10, 44, 97) | can this prefix pair work? | depends on the pattern char | | `dp[0][0] = true` |
| Reconstruct (1143, 1092) | as LCS | walk back from `dp[n][m]` following the arrow used | | |

---

## Worked problems

> Read **Problem** and **Think it through**, then stop and try it yourself before reading the code.

---

### W1. Longest Common Subsequence (LC 1143, AtCoder DP F)

**Problem.** Given `text1` and `text2`, return the length of their longest common subsequence. AtCoder DP F asks for the **string itself**. Example: `"abcde"`, `"ace"` → `3` (`"ace"`). `"abc"`, `"def"` → `0`.

**Think it through (DP Recipe).**
1. **Brute force.** Look at the last characters. If equal, they can both be used. If not, drop one of them and try both options.
2. **State.** How many characters of each string are still in play: `(i, j)`.
3. **Meaning.** **`dp[i][j]` = length of the LCS of the first `i` chars of `s` and the first `j` chars of `t`.**
4. **Transition (last decision).** If `s[i-1] == t[j-1]`: `dp[i][j] = dp[i-1][j-1] + 1` (diagonal arrow). Otherwise: `dp[i][j] = max(dp[i-1][j], dp[i][j-1])` (up or left arrow).
   Why is taking a matching pair always safe? If an optimal LCS didn't use both last chars, you could swap its last matched character for this pair and lose nothing.
5. **Base.** `dp[0][j] = dp[i][0] = 0`. Java's `new int[..]` already fills zeros.
6. **Order.** `i` from 1 to `n`, `j` from 1 to `m`.
7. **Answer.** `dp[n][m]`.
8. **Complexity.** `(n+1)(m+1)` states × O(1) = O(n·m).

**Step 1: brute-force recursion.** Exponential: every mismatch branches in two.
```java
public int lcsBrute(String s, String t) {
    // Start with both full strings
    return lcsBruteHelper(s, t, s.length(), t.length());
}

private int lcsBruteHelper(String s, String t, int i, int j) {
    // An empty prefix has nothing in common with anything
    if (i == 0 || j == 0) {
        return 0;
    }
    // Last characters match: use them both, shrink both prefixes
    if (s.charAt(i - 1) == t.charAt(j - 1)) {
        return lcsBruteHelper(s, t, i - 1, j - 1) + 1;
    }
    // Drop the last char of s
    int dropS = lcsBruteHelper(s, t, i - 1, j);
    // Drop the last char of t
    int dropT = lcsBruteHelper(s, t, i, j - 1);
    return Math.max(dropS, dropT);
}
```

**Step 2: memoization.** Same recursion, plus a cache. `-1` means "not computed yet"; it is a safe sentinel because a real LCS length is never negative.
```java
public int lcsMemo(String s, String t) {
    int n = s.length();
    int m = t.length();
    int[][] memo = new int[n + 1][m + 1];
    // Mark every cell as "not computed yet"
    for (int i = 0; i <= n; i++) {
        Arrays.fill(memo[i], -1);
    }
    return lcsMemoHelper(s, t, n, m, memo);
}

private int lcsMemoHelper(String s, String t, int i, int j, int[][] memo) {
    if (i == 0 || j == 0) {
        return 0;
    }
    // Already solved this pair of prefixes
    if (memo[i][j] != -1) {
        return memo[i][j];
    }
    int best;
    if (s.charAt(i - 1) == t.charAt(j - 1)) {
        best = lcsMemoHelper(s, t, i - 1, j - 1, memo) + 1;
    } else {
        int dropS = lcsMemoHelper(s, t, i - 1, j, memo);
        int dropT = lcsMemoHelper(s, t, i, j - 1, memo);
        best = Math.max(dropS, dropT);
    }
    // Save before returning
    memo[i][j] = best;
    return best;
}
```
Recursion depth is up to `n + m`. For strings of 1000+ chars this can overflow Java's stack, which is one more reason to prefer bottom-up here.

**Step 3: bottom-up table.**
```java
public int longestCommonSubsequence(String text1, String text2) {
    int n = text1.length();
    int m = text2.length();
    // Row 0 and column 0 stay 0: empty prefix
    int[][] dp = new int[n + 1][m + 1];
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            // Table index i is string index i - 1
            if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                // Diagonal arrow: use both chars
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                // Up or left arrow: drop one char
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    return dp[n][m];
}
```

**Dry run:** `s = "abcde"`, `t = "ace"` (rows = prefixes of `s`, columns = prefixes of `t`).

| | `""` | a | c | e |
|---|---|---|---|---|
| `""` | 0 | 0 | 0 | 0 |
| a | 0 | **1** | 1 | 1 |
| b | 0 | 1 | 1 | 1 |
| c | 0 | 1 | **2** | 2 |
| d | 0 | 1 | 2 | 2 |
| e | 0 | 1 | 2 | **3** |

Bold cells are diagonal (+1) moves. Answer `dp[5][3] = 3`.

**Step 4a: two rows.** Row `i` only reads row `i - 1` and itself. Keep two arrays and swap them.
```java
public int lcsTwoRows(String s, String t) {
    int n = s.length();
    int m = t.length();
    // prev = row i-1, cur = row i
    int[] prev = new int[m + 1];
    int[] cur = new int[m + 1];
    for (int i = 1; i <= n; i++) {
        // Column 0 is the empty prefix of t
        cur[0] = 0;
        for (int j = 1; j <= m; j++) {
            if (s.charAt(i - 1) == t.charAt(j - 1)) {
                cur[j] = prev[j - 1] + 1;
            } else {
                cur[j] = Math.max(prev[j], cur[j - 1]);
            }
        }
        // The current row becomes the previous row for the next i
        int[] temp = prev;
        prev = cur;
        cur = temp;
    }
    // After the last swap, the final row lives in prev
    return prev[m];
}
```

**Step 4b: one row + the diagonal variable.** With a single array `dp`, at the moment we compute `dp[j]`:
- `dp[j]` still holds the **old** value = `dp[i-1][j]` (up),
- `dp[j-1]` already holds the **new** value = `dp[i][j-1]` (left),
- the diagonal `dp[i-1][j-1]` was the old `dp[j-1]`, which we just overwrote. So we save it in `diag` before overwriting.

```java
public int lcsOneRow(String s, String t) {
    int n = s.length();
    int m = t.length();
    int[] dp = new int[m + 1];
    for (int i = 1; i <= n; i++) {
        // dp[i-1][0] is 0, so the first diagonal is 0
        int diag = 0;
        for (int j = 1; j <= m; j++) {
            // Old value of dp[j] is dp[i-1][j]; save it, it is the next diagonal
            int above = dp[j];
            if (s.charAt(i - 1) == t.charAt(j - 1)) {
                dp[j] = diag + 1;
            } else {
                dp[j] = Math.max(above, dp[j - 1]);
            }
            // Moving right: today's "above" is tomorrow's diagonal
            diag = above;
        }
    }
    return dp[m];
}
```

**Reconstruction (AtCoder DP F).** Fill the full table, then start at `(n, m)` and ask which arrow produced this cell:
- chars match → this char is in the LCS, go diagonal;
- else go to whichever neighbour (up or left) holds the larger value.

You collect characters backwards, so reverse at the end. You need the **full** table for this, not the rolled one.
```java
public String lcsString(String s, String t) {
    int n = s.length();
    int m = t.length();
    int[][] dp = new int[n + 1][m + 1];
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (s.charAt(i - 1) == t.charAt(j - 1)) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    StringBuilder sb = new StringBuilder();
    int i = n;
    int j = m;
    // Walk back until one prefix is empty
    while (i > 0 && j > 0) {
        if (s.charAt(i - 1) == t.charAt(j - 1)) {
            // Diagonal arrow: this char is part of the LCS
            sb.append(s.charAt(i - 1));
            i--;
            j--;
        } else if (dp[i - 1][j] >= dp[i][j - 1]) {
            // The value came from above
            i--;
        } else {
            // The value came from the left
            j--;
        }
    }
    // We collected from the end, so flip it
    return sb.reverse().toString();
}
```
Reconstruction on `"abcde"`, `"ace"`: (5,3) e=e → take `e` → (4,2) d≠c, up=2 ≥ left=1 → (3,2) c=c → take `c` → (2,1) b≠a, up=1 ≥ left=0 → (1,1) a=a → take `a` → stop. Reversed: `"ace"`. AtCoder samples checked: `axyb/abyxb → "axb"`, `abracadabra/avadakedavra → "aaadara"`.

**Complexity.** O(n·m) time. Space: O(n·m) for the table (needed for reconstruction), O(m) for 2-row or 1-row.

**The trap.** Using `s.charAt(i)` instead of `s.charAt(i - 1)`. With the `+1` table, table row `i` is the prefix of length `i`, whose last char is at string index `i - 1`.

**Follow-ups a senior interviewer asks.**
1. *"Only the length, minimum memory?"* → 1 row of size `min(n, m) + 1` (swap the strings so the shorter is `t`).
2. *"The string, with O(m) memory?"* → Hirschberg's algorithm: divide and conquer, O(n·m) time and O(n + m) space. Naming it is enough in most interviews.
3. *"Longest common **substring** instead?"* (LC 718) → on a match `dp[i][j] = dp[i-1][j-1] + 1`, on a mismatch `dp[i][j] = 0`, answer is the max over all cells.
4. *"Longest palindromic subsequence?"* (LC 516) → LCS of `s` and `reverse(s)`.
5. *"Three strings?"* → `dp[i][j][k]`, O(n·m·k).

---

### W2. Delete Operation for Two Strings (LC 583)

**Problem.** In one step you may delete one character from either string. Return the minimum steps to make them equal. `"sea"`, `"eat"` → `2` (delete `s`, delete `t`). `"leetcode"`, `"etco"` → `4`.

**Think it through.**
- **Shortcut via W1.** What survives must be a common subsequence. Keep the longest one; delete everything else: `n + m - 2 · LCS`.
- **Direct DP (works even when deletions have different costs, LC 712).**
  2. State `(i, j)`. 3. **`dp[i][j]` = min deletions to make the first `i` chars of `s` equal to the first `j` chars of `t`.**
  4. Match → `dp[i-1][j-1]` (keep both, free). Mismatch → `1 + min(dp[i-1][j], dp[i][j-1])` (delete from `s` = up arrow, delete from `t` = left arrow).
  5. `dp[i][0] = i` (delete all of `s`'s prefix), `dp[0][j] = j`.
  6. Row by row. 7. `dp[n][m]`. 8. O(n·m).

**Step 1: brute force.**
```java
public int deleteBrute(String s, String t) {
    return deleteBruteHelper(s, t, s.length(), t.length());
}

private int deleteBruteHelper(String s, String t, int i, int j) {
    // One side empty: delete everything left on the other side
    if (i == 0) {
        return j;
    }
    if (j == 0) {
        return i;
    }
    // Same last char: keep both, costs nothing
    if (s.charAt(i - 1) == t.charAt(j - 1)) {
        return deleteBruteHelper(s, t, i - 1, j - 1);
    }
    // Delete the last char of s, or the last char of t
    int deleteFromS = deleteBruteHelper(s, t, i - 1, j);
    int deleteFromT = deleteBruteHelper(s, t, i, j - 1);
    return 1 + Math.min(deleteFromS, deleteFromT);
}
```

**Step 2: memoization.** `-1` = not computed (real answers are ≥ 0).
```java
public int deleteMemo(String s, String t) {
    int n = s.length();
    int m = t.length();
    int[][] memo = new int[n + 1][m + 1];
    for (int i = 0; i <= n; i++) {
        Arrays.fill(memo[i], -1);
    }
    return deleteMemoHelper(s, t, n, m, memo);
}

private int deleteMemoHelper(String s, String t, int i, int j, int[][] memo) {
    if (i == 0) {
        return j;
    }
    if (j == 0) {
        return i;
    }
    if (memo[i][j] != -1) {
        return memo[i][j];
    }
    int result;
    if (s.charAt(i - 1) == t.charAt(j - 1)) {
        result = deleteMemoHelper(s, t, i - 1, j - 1, memo);
    } else {
        int deleteFromS = deleteMemoHelper(s, t, i - 1, j, memo);
        int deleteFromT = deleteMemoHelper(s, t, i, j - 1, memo);
        result = 1 + Math.min(deleteFromS, deleteFromT);
    }
    memo[i][j] = result;
    return result;
}
```

**Step 3: bottom-up.**
```java
public int minDistance583(String word1, String word2) {
    int n = word1.length();
    int m = word2.length();
    int[][] dp = new int[n + 1][m + 1];
    // Empty t: delete all i chars of s
    for (int i = 0; i <= n; i++) {
        dp[i][0] = i;
    }
    // Empty s: delete all j chars of t
    for (int j = 0; j <= m; j++) {
        dp[0][j] = j;
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                dp[i][j] = 1 + Math.min(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    return dp[n][m];
}
```

**Step 4: space-optimised (via LCS, one row).**
```java
public int minDistance583OneRow(String word1, String word2) {
    // Reuse the 1-row LCS from W1
    int common = lcsOneRow(word1, word2);
    // Everything not in the LCS gets deleted, from both strings
    return word1.length() + word2.length() - 2 * common;
}
```

**Dry run:** `"sea"`, `"eat"`.

| | `""` | e | a | t |
|---|---|---|---|---|
| `""` | 0 | 1 | 2 | 3 |
| s | 1 | 2 | 3 | 4 |
| e | 2 | **1** | 2 | 3 |
| a | 3 | 2 | **1** | 2 |

Answer `2`. Check: LCS = `"ea"` (2), and `3 + 3 - 4 = 2`.

**Complexity.** O(n·m) time, O(m) space for the 1-row version.

**The trap.** Forgetting to initialise row 0 and column 0 to `j` and `i`. Leaving them at 0 says "an empty string equals `"abc"` for free".

**Follow-ups.**
1. *"Each deletion costs the char's ASCII value"* (LC 712) → same table; base `dp[i][0] = dp[i-1][0] + s[i-1]`; mismatch `min(up + s[i-1], left + t[j-1])`. The LCS shortcut no longer works. That's why you learn the direct DP.
2. *"Why does `n + m - 2·LCS` hold?"* → the kept characters on both sides must form the same string, which is a common subsequence; maximising what you keep minimises what you delete.

---

### W3. Edit Distance (LC 72, CSES Edit Distance)

**Problem.** Minimum number of insert / delete / replace operations to turn `word1` into `word2`. `"horse"` → `"ros"` = `3`. `"intention"` → `"execution"` = `5`.

**Think it through.**
1. **Brute force.** Look at the last chars. Equal: nothing to do for them. Different: try each of the 3 operations on the end.
2. **State** `(i, j)`.
3. **`dp[i][j]` = minimum operations to turn the first `i` chars of `word1` into the first `j` chars of `word2`.**
4. **Transition: each operation is one arrow.**

| Operation | What happens to the last chars | Arrow | Formula |
|---|---|---|---|
| Match (free) | `s[i-1] == t[j-1]`, both done | diagonal | `dp[i-1][j-1]` |
| Replace | turn `s[i-1]` into `t[j-1]`, both done | diagonal | `dp[i-1][j-1] + 1` |
| Delete | remove `s[i-1]`; still need to build all `j` | up | `dp[i-1][j] + 1` |
| Insert | append `t[j-1]` at the end; it is now matched | left | `dp[i][j-1] + 1` |

```mermaid
flowchart LR
    D["dp[i-1][j-1]"] -->|"match +0 or replace +1"| C["dp[i][j]"]
    U["dp[i-1][j]"] -->|"delete s char +1"| C
    L["dp[i][j-1]"] -->|"insert t char +1"| C
```

5. **Base.** `dp[i][0] = i` (delete all), `dp[0][j] = j` (insert all).
6. Row by row. 7. `dp[n][m]`. 8. O(n·m).

Why take the free diagonal on a match without checking the others? Matching is never worse: any plan that touches a matching last pair can be rewritten to leave it alone at no extra cost.

**Step 1: brute force.**
```java
public int editBrute(String s, String t) {
    return editBruteHelper(s, t, s.length(), t.length());
}

private int editBruteHelper(String s, String t, int i, int j) {
    // s prefix empty: insert all j chars
    if (i == 0) {
        return j;
    }
    // t prefix empty: delete all i chars
    if (j == 0) {
        return i;
    }
    // Last chars equal: nothing to do for them
    if (s.charAt(i - 1) == t.charAt(j - 1)) {
        return editBruteHelper(s, t, i - 1, j - 1);
    }
    int replace = editBruteHelper(s, t, i - 1, j - 1);
    int delete = editBruteHelper(s, t, i - 1, j);
    int insert = editBruteHelper(s, t, i, j - 1);
    return 1 + Math.min(replace, Math.min(delete, insert));
}
```

**Step 2: memoization.** `-1` sentinel (distances are ≥ 0).
```java
public int editMemo(String s, String t) {
    int n = s.length();
    int m = t.length();
    int[][] memo = new int[n + 1][m + 1];
    for (int i = 0; i <= n; i++) {
        Arrays.fill(memo[i], -1);
    }
    return editMemoHelper(s, t, n, m, memo);
}

private int editMemoHelper(String s, String t, int i, int j, int[][] memo) {
    if (i == 0) {
        return j;
    }
    if (j == 0) {
        return i;
    }
    if (memo[i][j] != -1) {
        return memo[i][j];
    }
    int result;
    if (s.charAt(i - 1) == t.charAt(j - 1)) {
        result = editMemoHelper(s, t, i - 1, j - 1, memo);
    } else {
        int replace = editMemoHelper(s, t, i - 1, j - 1, memo);
        int delete = editMemoHelper(s, t, i - 1, j, memo);
        int insert = editMemoHelper(s, t, i, j - 1, memo);
        result = 1 + Math.min(replace, Math.min(delete, insert));
    }
    memo[i][j] = result;
    return result;
}
```

**Step 3: bottom-up.**
```java
public int minDistance(String word1, String word2) {
    int n = word1.length();
    int m = word2.length();
    int[][] dp = new int[n + 1][m + 1];
    // Turn a prefix of length i into "": i deletions
    for (int i = 0; i <= n; i++) {
        dp[i][0] = i;
    }
    // Turn "" into a prefix of length j: j insertions
    for (int j = 0; j <= m; j++) {
        dp[0][j] = j;
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
                // Match: free diagonal
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                // Diagonal arrow
                int replace = dp[i - 1][j - 1];
                // Up arrow
                int delete = dp[i - 1][j];
                // Left arrow
                int insert = dp[i][j - 1];
                dp[i][j] = 1 + Math.min(replace, Math.min(delete, insert));
            }
        }
    }
    return dp[n][m];
}
```

**Dry run:** `"horse"` → `"ros"`.

| | `""` | r | o | s |
|---|---|---|---|---|
| `""` | 0 | 1 | 2 | 3 |
| h | 1 | 1 | 2 | 3 |
| o | 2 | 2 | **1** | 2 |
| r | 3 | 2 | 2 | 2 |
| s | 4 | 3 | 3 | **2** |
| e | 5 | 4 | 4 | 3 |

Read the path: `h→r` replace (1), `o=o` free (1), delete `r` (2), `s=s` free (2), delete `e` (3). Answer `3`.

**Step 4a: two rows.** Note `cur[0] = i`: column 0 is not zero here, so it must be set every row.
```java
public int editTwoRows(String s, String t) {
    int n = s.length();
    int m = t.length();
    int[] prev = new int[m + 1];
    int[] cur = new int[m + 1];
    // Row 0: "" into the first j chars of t
    for (int j = 0; j <= m; j++) {
        prev[j] = j;
    }
    for (int i = 1; i <= n; i++) {
        // Column 0 of row i: delete i chars
        cur[0] = i;
        for (int j = 1; j <= m; j++) {
            if (s.charAt(i - 1) == t.charAt(j - 1)) {
                cur[j] = prev[j - 1];
            } else {
                cur[j] = 1 + Math.min(prev[j - 1], Math.min(prev[j], cur[j - 1]));
            }
        }
        int[] temp = prev;
        prev = cur;
        cur = temp;
    }
    return prev[m];
}
```

**Step 4b: one row + diagonal variable.** Careful: the first diagonal of row `i` is `dp[i-1][0] = i - 1`, which is the old `dp[0]`. So read it **before** setting `dp[0] = i`.
```java
public int editOneRow(String s, String t) {
    int n = s.length();
    int m = t.length();
    int[] dp = new int[m + 1];
    for (int j = 0; j <= m; j++) {
        dp[j] = j;
    }
    for (int i = 1; i <= n; i++) {
        // Old dp[0] is dp[i-1][0]: the diagonal for j = 1
        int diag = dp[0];
        // New dp[0] is dp[i][0]
        dp[0] = i;
        for (int j = 1; j <= m; j++) {
            // Old dp[j] is dp[i-1][j]
            int above = dp[j];
            if (s.charAt(i - 1) == t.charAt(j - 1)) {
                dp[j] = diag;
            } else {
                // dp[j - 1] is already the new value dp[i][j-1]
                dp[j] = 1 + Math.min(diag, Math.min(above, dp[j - 1]));
            }
            diag = above;
        }
    }
    return dp[m];
}
```

**Complexity.** O(n·m) time; O(m) space with rolling. CSES Edit Distance has `n, m ≤ 5000`: 25 million cells, fine in Java with `int[]` rows; a full `int[5001][5001]` is ~100 MB and may fail the memory limit, so roll it.

**The trap.** In the 1-row version, setting `dp[0] = i` before saving the diagonal. You lose `dp[i-1][0]` and every first column comes out off by one.

**Follow-ups.**
1. *"Print the operations."* → keep the full table and walk back from `(n, m)`, choosing the arrow whose value + cost equals the current cell.
2. *"Different costs for insert, delete, replace?"* → same table, plug in the costs.
3. *"Is it within distance k?"* (spell checker) → only cells with `|i - j| ≤ k` can be ≤ k: a band of width `2k+1`, O(n·k).
4. *"Allow swapping adjacent chars?"* → Damerau–Levenshtein: one more arrow from `dp[i-2][j-2]` when `s[i-1]==t[j-2]` and `s[i-2]==t[j-1]`.

---

### W4. Interleaving String (LC 97)

**Problem.** Is `s3` formed by merging `s1` and `s2`, keeping each one's internal order? `s1 = "aabcc"`, `s2 = "dbbca"`, `s3 = "aadbbcbcac"` → `true`; with `s3 = "aadbbbaccc"` → `false`.

**Think it through.**
1. **Brute force.** The last char of `s3` came from the end of `s1` or the end of `s2`. Try both.
2. **State** `(i, j)`. We don't need a third index: if we used `i` chars of `s1` and `j` of `s2`, we've built exactly the first `i + j` chars of `s3`.
3. **`dp[i][j]` = true if the first `i` chars of `s1` and the first `j` chars of `s2` can interleave into the first `i + j` chars of `s3`.**
4. **Transition.** `dp[i][j]` is true if (up) `dp[i-1][j]` and `s1[i-1] == s3[i+j-1]`, or (left) `dp[i][j-1]` and `s2[j-1] == s3[i+j-1]`.
5. **Base.** `dp[0][0] = true`. The rest of row 0 and column 0 fall out of the same rule (only one arrow is available).
6. Row by row, starting at `i = 0, j = 0`. 7. `dp[n][m]`. 8. O(n·m).

Check the lengths first: if `n + m != s3.length()`, the answer is `false`, and `s3.charAt(i + j - 1)` could otherwise go out of bounds.

**Memoization.** A `Boolean[][]` (the object type) gives us a free "not computed" sentinel: `null`.
```java
public boolean isInterleaveMemo(String s1, String s2, String s3) {
    if (s1.length() + s2.length() != s3.length()) {
        return false;
    }
    Boolean[][] memo = new Boolean[s1.length() + 1][s2.length() + 1];
    return interleaveHelper(s1, s2, s3, s1.length(), s2.length(), memo);
}

private boolean interleaveHelper(String s1, String s2, String s3, int i, int j, Boolean[][] memo) {
    // Used up everything: empty + empty = empty
    if (i == 0 && j == 0) {
        return true;
    }
    if (memo[i][j] != null) {
        return memo[i][j];
    }
    // The char of s3 we must explain now
    char last = s3.charAt(i + j - 1);
    boolean ok = false;
    // Did it come from s1?
    if (i > 0 && s1.charAt(i - 1) == last && interleaveHelper(s1, s2, s3, i - 1, j, memo)) {
        ok = true;
    }
    // Or from s2?
    if (!ok && j > 0 && s2.charAt(j - 1) == last && interleaveHelper(s1, s2, s3, i, j - 1, memo)) {
        ok = true;
    }
    memo[i][j] = ok;
    return ok;
}
```

**Bottom-up.**
```java
public boolean isInterleave(String s1, String s2, String s3) {
    int n = s1.length();
    int m = s2.length();
    if (n + m != s3.length()) {
        return false;
    }
    boolean[][] dp = new boolean[n + 1][m + 1];
    dp[0][0] = true;
    for (int i = 0; i <= n; i++) {
        for (int j = 0; j <= m; j++) {
            // Up arrow: last char taken from s1
            if (i > 0 && dp[i - 1][j] && s1.charAt(i - 1) == s3.charAt(i + j - 1)) {
                dp[i][j] = true;
            }
            // Left arrow: last char taken from s2
            if (j > 0 && dp[i][j - 1] && s2.charAt(j - 1) == s3.charAt(i + j - 1)) {
                dp[i][j] = true;
            }
        }
    }
    return dp[n][m];
}
```

**Space-optimised (1 row).** No diagonal arrow here, so one row works without any extra variable: `dp[j]` still holds "up", `dp[j-1]` already holds "left".
```java
public boolean isInterleaveOneRow(String s1, String s2, String s3) {
    int n = s1.length();
    int m = s2.length();
    if (n + m != s3.length()) {
        return false;
    }
    boolean[] dp = new boolean[m + 1];
    for (int i = 0; i <= n; i++) {
        for (int j = 0; j <= m; j++) {
            if (i == 0 && j == 0) {
                dp[0] = true;
                continue;
            }
            // dp[j] still holds row i-1
            boolean fromS1 = i > 0 && dp[j] && s1.charAt(i - 1) == s3.charAt(i + j - 1);
            // dp[j-1] already holds row i
            boolean fromS2 = j > 0 && dp[j - 1] && s2.charAt(j - 1) == s3.charAt(i + j - 1);
            dp[j] = fromS1 || fromS2;
        }
    }
    return dp[m];
}
```

**Dry run:** `s1 = "ab"`, `s2 = "c"`, `s3 = "acb"` (T = true, F = false).

| | `""` | c |
|---|---|---|
| `""` | T | F (`c`≠`a`) |
| a | T (`a`=`a`) | T (left: `c`=`c`) |
| b | F (`b`≠`c`) | T (up: `b`=`b`) |

Answer `T`. (The program also returns `true` on the LC example 1 and `false` on example 2.)

**Complexity.** O(n·m) time, O(m) space.

**The trap.** Greedy: "if the next `s3` char matches `s1`, take it from `s1`". When both strings offer the same char you must try both. That's exactly why this needs DP.

**Follow-ups.**
1. *"Why not a third index for `s3`?"* → it is always `i + j`, so it adds no information. Recognising **redundant state** is a key DP skill.
2. *"Return one valid split."* → walk back from `(n, m)` choosing a true predecessor.

---

### W5. Distinct Subsequences (LC 115)

**Problem.** Count how many distinct subsequences of `s` equal `t`. `"rabbbit"`, `"rabbit"` → `3`. `"babgbag"`, `"bag"` → `5`.

**Think it through.**
1. **Brute force.** Look at the last char of `s`. Either skip it, or (if it equals the last char of `t`) use it to match `t`'s last char. The two choices lead to different index sets, so their counts **add**.
2. **State** `(i, j)`.
3. **`dp[i][j]` = number of ways to pick the first `j` chars of `t` as a subsequence of the first `i` chars of `s`.**
4. **Transition.** `dp[i][j] = dp[i-1][j]` (skip `s[i-1]`, up) `+ dp[i-1][j-1]` if `s[i-1] == t[j-1]` (use it, diagonal).
5. **Base.** `dp[i][0] = 1` (one way to make empty: pick nothing). `dp[0][j] = 0` for `j > 0`.
6. Row by row. 7. `dp[n][m]`. 8. O(n·m).

**Overflow.** LeetCode promises the final answer fits in 32 bits, but **intermediate** cells can be much bigger. We use `long`. (A long can also overflow on adversarial input; LeetCode's tests are fine with `long`. Some people use `double` or cap at `Integer.MAX_VALUE`, which is safe since a cell that big can only feed cells that are also too big.)

**Memoization.** `-1` sentinel: counts are ≥ 0.
```java
public int numDistinctMemo(String s, String t) {
    long[][] memo = new long[s.length() + 1][t.length() + 1];
    for (int i = 0; i <= s.length(); i++) {
        Arrays.fill(memo[i], -1);
    }
    return (int) distinctHelper(s, t, s.length(), t.length(), memo);
}

private long distinctHelper(String s, String t, int i, int j, long[][] memo) {
    // Nothing left to match: exactly one way (pick nothing more)
    if (j == 0) {
        return 1;
    }
    // t still has chars but s is empty: impossible
    if (i == 0) {
        return 0;
    }
    if (memo[i][j] != -1) {
        return memo[i][j];
    }
    // Skip the last char of s
    long ways = distinctHelper(s, t, i - 1, j, memo);
    // Or use it, if it matches the last char of t
    if (s.charAt(i - 1) == t.charAt(j - 1)) {
        ways += distinctHelper(s, t, i - 1, j - 1, memo);
    }
    memo[i][j] = ways;
    return ways;
}
```
The order of the two base cases matters: `j == 0` must be checked first, because `dp[0][0] = 1`.

**Bottom-up.**
```java
public int numDistinct(String s, String t) {
    int n = s.length();
    int m = t.length();
    long[][] dp = new long[n + 1][m + 1];
    // Empty t can be formed exactly once from any prefix of s
    for (int i = 0; i <= n; i++) {
        dp[i][0] = 1;
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            // Skip s[i-1]
            dp[i][j] = dp[i - 1][j];
            // Use s[i-1] to match t[j-1]
            if (s.charAt(i - 1) == t.charAt(j - 1)) {
                dp[i][j] += dp[i - 1][j - 1];
            }
        }
    }
    return (int) dp[n][m];
}
```

**1 row, right to left.** Both arrows come from row `i - 1` (up and diagonal; no "left"). If we loop `j` from **right to left**, `dp[j-1]` is still the old row when we read it. No diagonal variable needed. Same trick as 0/1 knapsack (Topic 2).
```java
public int numDistinctOneRow(String s, String t) {
    int n = s.length();
    int m = t.length();
    long[] dp = new long[m + 1];
    dp[0] = 1;
    for (int i = 1; i <= n; i++) {
        // Right to left so dp[j - 1] is still the previous row
        for (int j = m; j >= 1; j--) {
            if (s.charAt(i - 1) == t.charAt(j - 1)) {
                dp[j] += dp[j - 1];
            }
        }
    }
    return (int) dp[m];
}
```

**Dry run:** `s = "babgbag"`, `t = "bag"` (real program output).

| | `""` | b | a | g |
|---|---|---|---|---|
| `""` | 1 | 0 | 0 | 0 |
| b | 1 | 1 | 0 | 0 |
| a | 1 | 1 | 1 | 0 |
| b | 1 | 2 | 1 | 0 |
| g | 1 | 2 | 1 | 1 |
| b | 1 | 3 | 1 | 1 |
| a | 1 | 3 | 4 | 1 |
| g | 1 | 3 | 4 | **5** |

**Complexity.** O(n·m) time, O(m) space.

**The trap.** Setting `dp[0][0] = 0`, or only `dp[0][0] = 1` and forgetting the rest of column 0. Then nothing ever gets counted and every answer is 0.

**Follow-ups.**
1. *"Answer modulo 1e9+7?"* → take `% MOD` after each addition; then `int` is enough if you add in `long`.
2. *"Count subsequences of `s` equal to `t` where `t` is short, `s` is 10^6?"* → the 1-row version is O(n·m) time and O(m) memory, which is exactly what you want.

---

### W6. Wildcard Matching (LC 44)

**Problem.** Pattern `p` has letters, `?` (any one char) and `*` (any sequence, including empty). Does `p` match **all** of `s`? `("aa","a")` → false, `("aa","*")` → true, `("cb","?a")` → false, `("adceb","*a*b")` → true.

**Think it through.**
1. **Brute force.** Look at the last pattern char `pc`.
2. **State** `(i, j)`: first `i` chars of `s`, first `j` chars of `p`.
3. **`dp[i][j]` = true if the first `j` pattern chars match exactly the first `i` chars of `s`.**
4. **Transition.**
   - `pc` is a letter or `?`: it must eat exactly one char. True if it matches `s[i-1]` and `dp[i-1][j-1]` (diagonal).
   - `pc` is `*`: either it eats **nothing** → `dp[i][j-1]` (left), or it eats `s[i-1]` **and stays available for more** → `dp[i-1][j]` (up). The "stays available" part is what makes `*` match any length without a loop.
5. **Base.** `dp[0][0] = true`. `dp[i][0] = false` for `i > 0` (empty pattern can't eat chars). `dp[0][j] = true` only while `p` so far is all `*`.
6. Row by row. 7. `dp[n][m]`. 8. O(n·m).

**Memoization** (`Boolean` with `null` as "not computed").
```java
public boolean isMatchWildcardMemo(String s, String p) {
    Boolean[][] memo = new Boolean[s.length() + 1][p.length() + 1];
    return wildcardHelper(s, p, s.length(), p.length(), memo);
}

private boolean wildcardHelper(String s, String p, int i, int j, Boolean[][] memo) {
    // Empty pattern matches only empty text
    if (j == 0) {
        return i == 0;
    }
    if (memo[i][j] != null) {
        return memo[i][j];
    }
    char pc = p.charAt(j - 1);
    boolean ok;
    if (pc == '*') {
        // Star matches nothing: drop it
        boolean matchEmpty = wildcardHelper(s, p, i, j - 1, memo);
        // Star eats one char of s and stays
        boolean eatOne = i > 0 && wildcardHelper(s, p, i - 1, j, memo);
        ok = matchEmpty || eatOne;
    } else {
        // Letter or '?': must consume exactly one matching char
        boolean charOk = i > 0 && (pc == '?' || pc == s.charAt(i - 1));
        ok = charOk && wildcardHelper(s, p, i - 1, j - 1, memo);
    }
    memo[i][j] = ok;
    return ok;
}
```

**Bottom-up.**
```java
public boolean isMatchWildcard(String s, String p) {
    int n = s.length();
    int m = p.length();
    boolean[][] dp = new boolean[n + 1][m + 1];
    dp[0][0] = true;
    // Empty text: a pattern prefix matches only if it is all stars
    for (int j = 1; j <= m; j++) {
        if (p.charAt(j - 1) == '*') {
            dp[0][j] = dp[0][j - 1];
        }
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            char pc = p.charAt(j - 1);
            if (pc == '*') {
                // Left: star is empty. Up: star eats s[i-1] and stays.
                dp[i][j] = dp[i][j - 1] || dp[i - 1][j];
            } else if (pc == '?' || pc == s.charAt(i - 1)) {
                // Diagonal: one char for one char
                dp[i][j] = dp[i - 1][j - 1];
            }
        }
    }
    return dp[n][m];
}
```

**Dry run:** `s = "adceb"`, `p = "*a*b"` (real program output).

| | `""` | * | a | * | b |
|---|---|---|---|---|---|
| `""` | T | T | F | F | F |
| a | F | T | T | T | F |
| d | F | T | F | T | F |
| c | F | T | F | T | F |
| e | F | T | F | T | F |
| b | F | T | F | T | **T** |

The second `*` column stays true once `a` is matched: that `*` keeps eating `d`, `c`, `e`.

**Complexity.** O(n·m) time and space (roll to 1 row with a diagonal variable if needed).

**The trap.** Writing the `*` case as a loop over "how many chars does it eat" (O(n) per cell, O(n²·m) total). The up arrow `dp[i-1][j]` already covers "one more, and maybe more after that".

**Follow-ups.**
1. *"Can you do better than O(n·m)?"* → yes, a greedy with backtracking to the last `*` runs in O(n·m) worst case but usually linear; mention it, don't lead with it.
2. *"Collapse repeated stars first?"* → `**` = `*`; reduces work, doesn't change the answer.

---

### W7. Regular Expression Matching (LC 10)

**Problem.** Pattern has letters, `.` (any one char), and `x*` (**zero or more of the char before it**). Match the whole string. `("aa","a")` → false, `("aa","a*")` → true, `("ab",".*")` → true, `("aab","c*a*b")` → true.

**How `*` differs from Wildcard.** Here `*` is never alone: it always belongs to the char before it. The pair `x*` is one unit. LeetCode guarantees a `*` always has a valid char before it.

**Think it through.**
2. **State** `(i, j)`.
3. **`dp[i][j]` = true if the first `j` pattern chars match exactly the first `i` chars of `s`.**
4. **Transition** on `pc = p[j-1]`:
   - `pc` is a letter or `.`: diagonal, as before.
   - `pc == '*'`, with `x = p[j-2]`:
     - **zero copies**: skip the whole pair `x*` → `dp[i][j-2]` (two columns left);
     - **one more copy**: if `x` matches `s[i-1]`, eat `s[i-1]` and keep `x*` → `dp[i-1][j]` (up).
5. **Base.** `dp[0][0] = true`. `dp[0][j]` is true when `p[j-1] == '*'` and `dp[0][j-2]` (patterns like `a*b*c*` match empty).
6. Row by row; `j - 2` is always an earlier column. 7. `dp[n][m]`. 8. O(n·m).

```mermaid
flowchart LR
    Z["dp[i][j-2] zero copies of x"] --> C["dp[i][j] where p[j-1] is star"]
    O["dp[i-1][j] one more x, if x matches s[i-1]"] --> C
```

**Memoization.**
```java
public boolean isMatchRegexMemo(String s, String p) {
    Boolean[][] memo = new Boolean[s.length() + 1][p.length() + 1];
    return regexHelper(s, p, s.length(), p.length(), memo);
}

// Does one pattern char (letter or '.') match one text char?
private boolean charMatches(char sc, char pc) {
    return pc == '.' || pc == sc;
}

private boolean regexHelper(String s, String p, int i, int j, Boolean[][] memo) {
    if (j == 0) {
        return i == 0;
    }
    if (memo[i][j] != null) {
        return memo[i][j];
    }
    char pc = p.charAt(j - 1);
    boolean ok;
    if (pc == '*') {
        // The char this star repeats
        char repeated = p.charAt(j - 2);
        // Zero copies: drop "x*" entirely
        ok = regexHelper(s, p, i, j - 2, memo);
        // One more copy: eat s[i-1] if it matches x, keep "x*"
        if (!ok && i > 0 && charMatches(s.charAt(i - 1), repeated)) {
            ok = regexHelper(s, p, i - 1, j, memo);
        }
    } else {
        ok = i > 0 && charMatches(s.charAt(i - 1), pc) && regexHelper(s, p, i - 1, j - 1, memo);
    }
    memo[i][j] = ok;
    return ok;
}
```

**Bottom-up.**
```java
public boolean isMatch(String s, String p) {
    int n = s.length();
    int m = p.length();
    boolean[][] dp = new boolean[n + 1][m + 1];
    dp[0][0] = true;
    // Empty text: "a*", "a*b*", ... can all vanish
    for (int j = 2; j <= m; j++) {
        if (p.charAt(j - 1) == '*') {
            dp[0][j] = dp[0][j - 2];
        }
    }
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            char pc = p.charAt(j - 1);
            if (pc == '*') {
                // Zero copies of the starred char
                dp[i][j] = dp[i][j - 2];
                // One more copy, if the starred char matches s[i-1]
                if (charMatches(s.charAt(i - 1), p.charAt(j - 2))) {
                    dp[i][j] = dp[i][j] || dp[i - 1][j];
                }
            } else if (charMatches(s.charAt(i - 1), pc)) {
                dp[i][j] = dp[i - 1][j - 1];
            }
        }
    }
    return dp[n][m];
}
```

**Dry run:** `s = "aab"`, `p = "c*a*b"` (real program output).

| | `""` | c | * | a | * | b |
|---|---|---|---|---|---|---|
| `""` | T | F | T | F | T | F |
| a | F | F | F | T | T | F |
| aa | F | F | F | F | T | F |
| aab | F | F | F | F | F | **T** |

Row `""`: `c*` vanishes (col 2 = T), `c*a*` vanishes (col 4 = T). Row `aa`, col 4: `a*` eats the second `a` (up from row `a`).

**Complexity.** O(n·m) time and space.

**The trap.** Treating `*` like Wildcard (`dp[i][j-1]`). In regex, `*` and the char before it are one unit: "zero copies" jumps **two** columns back (`j - 2`), not one. The second trap: forgetting the "one more copy" branch must check that the starred char matches `s[i-1]`.

**Follow-ups.**
1. *"Add `+` (one or more)?"* → `x+` = `xx*`; rewrite the pattern or add a transition.
2. *"Why does `.*` match everything?"* → `.` matches any char, so the up arrow is always allowed.
3. *"Real regex engines?"* → backtracking engines (Java's `java.util.regex`) can blow up exponentially; Thompson NFA / DFA engines (RE2) guarantee linear time. This DP is essentially simulating the NFA.

---

### W8. Shortest Common Supersequence (LC 1092)

**Problem.** Return the shortest string that has both `str1` and `str2` as subsequences. `"abac"`, `"cab"` → `"cabac"` (any valid answer of the shortest length is accepted).

**Think it through.**
- A supersequence must contain all chars of both strings. Chars in their LCS can be **shared**, everything else appears once. So the length is `n + m - LCS`.
- **Build it** by walking the LCS table backwards (W1's reconstruction), but **emit every char you step over**:
  - diagonal (match): emit the shared char once;
  - up (drop `s[i-1]`): emit `s[i-1]`;
  - left (drop `t[j-1]`): emit `t[j-1]`;
  - when one side runs out, emit the rest of the other side.
- **Meaning sentence** (reused from W1): **`dp[i][j]` = LCS length of the first `i` chars of `str1` and the first `j` chars of `str2`.** The **answer** is not a cell; it's the path from `(n, m)` back to `(0, 0)`.

```java
public String shortestCommonSupersequence(String str1, String str2) {
    int n = str1.length();
    int m = str2.length();
    // Step 1: standard LCS table
    int[][] dp = new int[n + 1][m + 1];
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            if (str1.charAt(i - 1) == str2.charAt(j - 1)) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    // Step 2: walk back, emitting every char we pass
    StringBuilder sb = new StringBuilder();
    int i = n;
    int j = m;
    while (i > 0 && j > 0) {
        if (str1.charAt(i - 1) == str2.charAt(j - 1)) {
            // Shared char: write it once
            sb.append(str1.charAt(i - 1));
            i--;
            j--;
        } else if (dp[i - 1][j] >= dp[i][j - 1]) {
            // str1's char is not shared here: write it
            sb.append(str1.charAt(i - 1));
            i--;
        } else {
            // str2's char is not shared here: write it
            sb.append(str2.charAt(j - 1));
            j--;
        }
    }
    // Leftovers of whichever string is not finished
    while (i > 0) {
        sb.append(str1.charAt(i - 1));
        i--;
    }
    while (j > 0) {
        sb.append(str2.charAt(j - 1));
        j--;
    }
    return sb.reverse().toString();
}
```

**Dry run:** `str1 = "abac"`, `str2 = "cab"`. LCS table:

| | `""` | c | a | b |
|---|---|---|---|---|
| `""` | 0 | 0 | 0 | 0 |
| a | 0 | 0 | 1 | 1 |
| b | 0 | 0 | 1 | 2 |
| a | 0 | 0 | 1 | 2 |
| c | 0 | 1 | 1 | 2 |

Walk: (4,3) c≠b, up=2 ≥ left=1 → emit `c` → (3,3) a≠b, up=2 ≥ left=1 → emit `a` → (2,3) b=b → emit `b` → (1,2) a=a → emit `a` → (0,1) leftover → emit `c`. Collected `"cabac"`, reversed `"cabac"`. Length `4 + 3 - 2 = 5`.

**Complexity.** O(n·m) time and space (the full table is needed for the walk).

**The trap.** Forgetting the two leftover loops. When `i` hits 0 there may still be chars of `str2` left (here, the leading `c`).

**Follow-ups.**
1. *"Only the length?"* → `n + m - LCS`, O(m) space.
2. *"Why is this the shortest?"* → each shared char saves exactly one; you can't share more than the LCS.
3. *"Minimum insertions to make `s` a palindrome"* (LC 1312) → `n - LCS(s, reverse(s))`.

---

## Practice ladder (do in order)

| # | Problem | Level | What it teaches |
|---|---|---|---|
| 1 | LC 392 Is Subsequence | 🟢 | Two pointers first; the DP view helps for the follow-up with many queries |
| 2 | LC 1143 Longest Common Subsequence ⭐ | 🟡 | The base pattern; do all 4 versions + 1 row |
| 3 | AtCoder DP **F - LCS** (https://atcoder.jp/contests/dp/tasks/dp_f) | 🟡 | Reconstruction |
| 4 | LC 583 Delete Operation for Two Strings | 🟡 | LCS shortcut vs direct DP |
| 5 | LC 712 Minimum ASCII Delete Sum | 🟡 | Weighted deletions; the shortcut breaks |
| 6 | LC 718 Maximum Length of Repeated Subarray | 🟡 | Substring variant: mismatch resets to 0 |
| 7 | LC 72 Edit Distance ⭐ | 🟡 | Three arrows, nonzero base row/column |
| 8 | CSES **Edit Distance** (https://cses.fi/problemset/task/1639) | 🟡 | `n, m ≤ 5000`: roll the rows |
| 9 | LC 97 Interleaving String ⭐ | 🟡 | Redundant third index |
| 10 | LC 516 Longest Palindromic Subsequence ⭐ | 🟡 | LCS with its own reverse |
| 11 | LC 1035 Uncrossed Lines | 🟡 | LCS in disguise |
| 12 | LC 115 Distinct Subsequences ⭐ | 🔴 | Counting, right-to-left 1 row, overflow |
| 13 | LC 44 Wildcard Matching ⭐ | 🔴 | `*` as up + left arrows |
| 14 | LC 10 Regular Expression Matching ⭐ | 🔴 | `x*` as a unit: `j - 2` |
| 15 | LC 1092 Shortest Common Supersequence ⭐ | 🔴 | Walk the table, emit everything |
| 16 | LC 1312 Minimum Insertion Steps to Make a String Palindrome | 🔴 | `n - LPS` |
| 17 | LC 1458 Max Dot Product of Two Subsequences | 🔴 | Non-empty constraint, negative sentinel |

---

## Self-test

**1. Why is the table `(n+1) × (m+1)` and not `n × m`?**
<details><summary>Answer</summary>Row 0 and column 0 stand for the empty prefix. Then every base case is "empty vs something", which is obvious (0, i, j, 1, or true/false), and the main loop needs no special case for the first character. The price is reading <code>s.charAt(i - 1)</code>.</details>

**2. In LCS, which arrow is used when the last chars match, and why don't we also check up/left?**
<details><summary>Answer</summary>The diagonal, +1. Taking a matching last pair is never worse: an optimal solution that doesn't use it can be changed to use it without losing length. Checking up/left too gives the same answer, just slower to explain.</details>

**3. In the 1-row LCS, what do <code>dp[j]</code>, <code>dp[j-1]</code> and <code>diag</code> hold just before we update <code>dp[j]</code>?**
<details><summary>Answer</summary><code>dp[j]</code> = old row = <code>dp[i-1][j]</code> (up). <code>dp[j-1]</code> = already updated = <code>dp[i][j-1]</code> (left). <code>diag</code> = <code>dp[i-1][j-1]</code>, saved before <code>dp[j-1]</code> was overwritten.</details>

**4. In Edit Distance, which arrow is "insert" and why?**
<details><summary>Answer</summary>Left, <code>dp[i][j-1] + 1</code>. Inserting <code>t[j-1]</code> at the end of <code>s</code>'s prefix matches <code>t</code>'s last char, so <code>t</code> shrinks by one while all <code>i</code> chars of <code>s</code> still need handling.</details>

**5. In 1-row Edit Distance, what goes wrong if you write <code>dp[0] = i</code> before <code>diag = dp[0]</code>?**
<details><summary>Answer</summary><code>diag</code> becomes <code>i</code> instead of <code>i - 1</code>. The diagonal for column 1 is off by one, so any match or replace at <code>j = 1</code> costs one too much.</details>

**6. Why does Interleaving String need only two indices?**
<details><summary>Answer</summary>After using <code>i</code> chars of <code>s1</code> and <code>j</code> of <code>s2</code>, exactly <code>i + j</code> chars of <code>s3</code> are built. The third index is determined by the other two, so it is redundant state.</details>

**7. Why does 1-row Distinct Subsequences loop <code>j</code> from right to left?**
<details><summary>Answer</summary>Both arrows come from the previous row (up and diagonal). Going right to left, <code>dp[j-1]</code> hasn't been updated yet in this row, so it still holds <code>dp[i-1][j-1]</code>. Left to right would use a character twice.</details>

**8. Wildcard <code>*</code> vs regex <code>*</code>: what is the "zero" transition in each?**
<details><summary>Answer</summary>Wildcard: <code>dp[i][j-1]</code> (drop the star alone). Regex: <code>dp[i][j-2]</code> (drop the pair <code>x*</code>). In both, "one more" is <code>dp[i-1][j]</code>; in regex it also requires <code>x</code> to match <code>s[i-1]</code>.</details>

**9. What is the length of the shortest common supersequence, and why?**
<details><summary>Answer</summary><code>n + m - LCS</code>. Every char of both strings must appear; only chars of a common subsequence can be shared, each saving one; the LCS shares the most.</details>

**10. Why can't you get the LCS string from the 2-row version?**
<details><summary>Answer</summary>The walk back from <code>(n, m)</code> needs to know which arrow made each cell, and those rows have been thrown away. Keep the full table, or use Hirschberg's divide and conquer for O(n + m) space.</details>

---

## Interview playbook

- **Say the state out loud with "prefix"**: "Let `dp[i][j]` be the answer for the first `i` characters of `s` and the first `j` of `t`."
- **Explain the `+1`**: "I add an empty row and column so the base cases are trivial; that's why I index with `i - 1`."
- **Ask "what happens to the last characters?"** and list the arrows: diagonal (use both), up (drop from `s`), left (drop from `t`). For Edit Distance, name which arrow is insert, delete, replace.
- **Do one small dry run** on 3–4 cells of the table before coding. It catches base-case bugs.
- **State complexity as states × transition cost**: `(n+1)(m+1)` states, O(1) each.
- **Offer space optimisation unprompted**: "Each row only reads the previous one, so 2 rows, or 1 row with a diagonal variable." Mention that reconstruction needs the full table.
- **Name the variant**: substring vs subsequence (reset to 0), weighted costs (LC 712), counting needs `long` or modulo.
- **For pattern matching, define `*` precisely** before writing code: wildcard star alone vs regex `x*` as a unit.

---

## The one trap to remember

The table has one more row and column than the strings have characters. Row `i` is the prefix of length `i`, and its last character is `s.charAt(i - 1)`. Almost every bug in this topic, from wrong base cases to the 1-row diagonal being off by one, comes from mixing up "table index" and "string index". Say it every time you write `charAt`.
