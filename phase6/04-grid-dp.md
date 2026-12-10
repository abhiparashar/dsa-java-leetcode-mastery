# Topic 4: Grid DP
### *Every cell asks its neighbours one question*

**Before you start:** read [00 DP From Zero](00-dp-from-zero.md). You need memoization, tabulation and the 8-step DP Recipe from there. Topic 1 (linear DP) helps too: grid DP is linear DP with one more index.

**Spot it first:** [Spotting DP → Grid card](pattern-recognition.md#spot-it-cards).

**By the end of this lesson you will:**
- turn any "move through a grid" problem into `dp[r][c]` with a one-line meaning sentence;
- choose the fill direction (forwards or backwards) on purpose, and know when the wrong one silently gives wrong answers;
- compress a 2D table into one row (row-by-row 1D space compression) without breaking the dependencies;
- solve the two famous hard ones, Dungeon Game and Cherry Pickup, and explain *why* their tricks are required.

---

## 1. The idea in everyday words

Picture a city laid out as a perfect grid of streets. You stand at the top-left corner and want to reach the top-right... no, the **bottom-right** corner. You may only walk **right** or **down**.

Someone asks: "How many different routes are there?"

You could list every route. That gets out of hand fast: a 20 × 20 grid has about 35 billion routes.

Now think about one single corner in the middle of the city. Every route that reaches it arrived from **one of two places**: the corner directly above it, or the corner directly to its left. There is no third way in.

So:

> routes to this corner = routes to the corner above + routes to the corner on the left

If you write that number on every corner, starting from the top-left and sweeping row by row, every corner can be filled by looking at two numbers that are already written down. The last corner holds the answer. No route is ever listed.

That is all of grid DP. Each cell asks its neighbours one question ("what's your best / your count?"), combines the answers, and writes its own number down.

A reminder from [00 DP From Zero](00-dp-from-zero.md): **memoization** (top-down) = recursion plus a cache, **tabulation** (bottom-up) = loops that fill a table in dependency order. Both work here. Grid problems are where tabulation feels most natural, because the table *is* the grid.

---

## 2. The picture: who depends on whom

```mermaid
flowchart LR
    A["dp[r-1][c-1] (diagonal)"] --> D["dp[r][c]"]
    B["dp[r-1][c] (above)"] --> D
    C["dp[r][c-1] (left)"] --> D
```

Most grid DP cells depend on **above** and **left** (and sometimes the **diagonal**). That one fact decides everything else:

- **Order:** fill rows top to bottom, and inside a row, left to right. Then "above" and "left" are always ready.
- **Space:** row `r` only ever reads row `r - 1`. So you never need more than one row of memory (section 5).

When the arrows point the *other* way (a cell depends on below and right), you fill bottom-right to top-left instead. Dungeon Game is the famous example.

---

## 3. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| `dp[r][c]` | DP table cell at row r, column c | Stores the answer for the subproblem that ends (or starts) at that cell | `dp[1][2] = 3` paths reach row 1, col 2 |
| Forward fill | Top-left to bottom-right order | Answer means "from the start to here" | Unique Paths |
| Backward fill | Bottom-right to top-left order | Answer means "from here to the end" | Dungeon Game |
| Rolling array | Row-by-row 1D space compression | Keeps one row; overwrites it in place | `dp[c] = dp[c] + dp[c-1]` |
| Padding | Extra row/column of zeros (or infinity) | Removes "is this the first row?" checks | `new int[m+1][n+1]` |
| Sentinel | A special value meaning "impossible" or "not computed" | Keeps bad cells out of `min`/`max` | `-1` in a memo, `Integer.MAX_VALUE` for "no path" |
| Anti-diagonal | All cells with the same `r + c` | Cells reached after the same number of steps | step 2 = (0,2), (1,1), (2,0) |
| MOD | Modulo 1 000 000 007 | Keeps huge counts inside `long` | AtCoder Grid 1 |

---

## 4. How to recognise a grid DP problem

**Strong signals**
- A 2D grid (or a triangle) and movement in **only some directions**, almost always right/down (or down/down-right).
- "Count the paths", "minimum cost path", "maximum collected", "largest square".
- Because moves only go right/down, **you can never come back to a cell**. No cycles. That is what makes a DP order exist.

**Anti-signals (use something else)**
- Moves in **all four directions** with "shortest path" → that's a graph, use BFS or Dijkstra (Phase 5). There are cycles, so no fill order exists.
- "Is there *any* path" with 4-way moves → DFS/BFS/Union-Find.
- 4-way moves but values must **strictly increase** (LC 329) → still DP, but by memoized DFS: the strict increase removes cycles even though there is no simple row order.

---

## 5. Pattern / template table

| Pattern | Meaning sentence | Transition | Order | Example |
|---|---|---|---|---|
| Count paths | `dp[r][c]` = number of ways to reach (r,c) | `up + left` | top-left → bottom-right | 62, 63, AtCoder H |
| Min/max cost path | `dp[r][c]` = cheapest cost to reach (r,c) | `min(up, left) + cost` | top-left → bottom-right | 64, 931 |
| Suffix path | `dp[r][c]` = best from (r,c) to the end | uses below/right | bottom-right → top-left | 120, 174 |
| Square ending here | `dp[r][c]` = side of the biggest all-1 square whose bottom-right corner is (r,c) | `min(up, left, diag) + 1` | top-left → bottom-right | 221, 1277 |
| Two walkers | `dp[step][r1][r2]` = best for both walkers after `step` moves | 4 combos of moves | by step | 741, 1463 |

**Row-by-row 1D space compression template** (for "above + left" dependencies):

```
int[] dp = new int[cols];       // dp holds ONE row
for each row r:
    for each column c, left to right:
        // before this line: dp[c] is still row r-1 (= "above")
        //                   dp[c-1] is already row r (= "left")
        dp[c] = combine(dp[c], dp[c-1], grid[r][c]);
```

Left-to-right order is the whole trick: `dp[c]` has not been overwritten yet, `dp[c-1]` has.

---

## Worked problems

### Problem 1: LC 62 Unique Paths 🟢

**Problem.** A robot starts at the top-left of an `m × n` grid and moves only right or down. How many different paths reach the bottom-right? Example: `m = 3, n = 7` → `28`. `m = 3, n = 2` → `3`.

**Think it through (DP Recipe)**
1. **Brute-force recursion.** From cell (r,c), try "go down" and "go right", add the counts.
2. **State.** Just the position `(r, c)`. Nothing else about the past matters: how you got here does not change how many ways you have to finish.
3. **Meaning sentence.** **`dp[r][c]` = number of different paths from (0,0) to (r,c).**
4. **Transition.** Last decision: did I arrive from above or from the left? `dp[r][c] = dp[r-1][c] + dp[r][c-1]`.
5. **Base cases.** Every cell in row 0 or column 0 has exactly 1 path (a straight line).
6. **Order.** Row by row, left to right.
7. **Answer.** `dp[m-1][n-1]`.
8. **Complexity.** `m·n` states × O(1) each = O(m·n).

**Step 1: brute-force recursion** (this version counts paths from (r,c) *to the goal*; same numbers, mirrored).

```java
public int uniquePathsBrute(int m, int n) {
    // start the walk at the top-left corner
    return walkPaths(0, 0, m, n);
}

private int walkPaths(int r, int c, int m, int n) {
    // stepped outside the grid: this is not a path
    if (r >= m || c >= n) {
        return 0;
    }
    // standing on the goal: exactly one path (stop here)
    if (r == m - 1 && c == n - 1) {
        return 1;
    }
    // try both moves and add up the paths each one leads to
    return walkPaths(r + 1, c, m, n) + walkPaths(r, c + 1, m, n);
}
```

This is O(2^(m+n)). Cell (1,1) is reached by "down, right" and by "right, down", and its whole subtree is recomputed each time. Those are the **overlapping subproblems**.

**Step 2: memoization (top-down).**

```java
public int uniquePathsMemo(int m, int n) {
    // memo[r][c] = paths from (r,c) to the goal; -1 means "not computed yet"
    // -1 is safe as a sentinel because a path count is never negative
    int[][] memo = new int[m][n];
    for (int r = 0; r < m; r++) {
        Arrays.fill(memo[r], -1);
    }
    return countPaths(0, 0, m, n, memo);
}

private int countPaths(int r, int c, int m, int n, int[][] memo) {
    // outside the grid: no path
    if (r >= m || c >= n) {
        return 0;
    }
    // on the goal: one path
    if (r == m - 1 && c == n - 1) {
        return 1;
    }
    // solved this cell before: reuse the stored answer
    if (memo[r][c] != -1) {
        return memo[r][c];
    }
    // paths going down plus paths going right
    int ways = countPaths(r + 1, c, m, n, memo) + countPaths(r, c + 1, m, n, memo);
    // store before returning so nobody recomputes it
    memo[r][c] = ways;
    return ways;
}
```

**Step 3: tabulation (bottom-up).**

```java
public int uniquePathsTab(int m, int n) {
    // dp[r][c] = number of paths from (0,0) to (r,c)
    int[][] dp = new int[m][n];
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (r == 0 || c == 0) {
                // first row or first column: only the straight-line path
                dp[r][c] = 1;
            } else {
                // arrived from above, or arrived from the left
                dp[r][c] = dp[r - 1][c] + dp[r][c - 1];
            }
        }
    }
    // bottom-right cell holds the answer
    return dp[m - 1][n - 1];
}
```

**Step 4: row-by-row 1D space compression.**

```java
public int uniquePaths1D(int m, int n) {
    // dp holds one row; row 0 is all 1s
    int[] dp = new int[n];
    Arrays.fill(dp, 1);
    for (int r = 1; r < m; r++) {
        // dp[0] stays 1: the first column always has one path
        for (int c = 1; c < n; c++) {
            // old dp[c] is "above" (row r-1), dp[c-1] is "left" (already row r)
            dp[c] = dp[c] + dp[c - 1];
        }
    }
    return dp[n - 1];
}
```

**Dry run** (`m = 3, n = 3`, the 1D array after each row):

| after row | dp[0] | dp[1] | dp[2] |
|---|---|---|---|
| 0 | 1 | 1 | 1 |
| 1 | 1 | 2 | 3 |
| 2 | 1 | 3 | 6 |

Answer `6`. (And `m = 3, n = 7` gives `28`.)

**Complexity.** Time O(m·n). Space O(m·n) for the table, O(n) for the 1D version.

**The trap.** In the 1D version, looping `c` **right to left** reads `dp[c-1]` before it is updated, so "left" would be from the old row. You'd silently compute something else. For above + left, always go left to right.

**Follow-ups a senior interviewer asks**
- *Can you do it in O(1) space?* Yes, with maths: a path is `m-1` downs and `n-1` rights in some order, so the answer is C(m+n-2, m-1). Compute it with a `long` running product, multiplying then dividing at each step so it stays an integer.
- *Make the 1D array the shorter side.* Swap `m` and `n` if `n > m`; the count is symmetric.
- *What if counts get huge?* Use `long` and a modulus (see AtCoder Grid 1).

---

### Problem 2: LC 64 Minimum Path Sum 🟢

**Problem.** A grid of non-negative numbers. Move right or down from top-left to bottom-right. Minimise the sum of numbers on the path. Example: `[[1,3,1],[1,5,1],[4,2,1]]` → `7` (path 1→3→1→1→1). `[[1,2,3],[4,5,6]]` → `12`.

**Think it through**
1. **Brute force.** From each cell try down and right, keep the smaller total.
2. **State.** `(r, c)`. Once you stand at a cell, the cheapest way to get there is all that matters for the future.
3. **Meaning sentence.** **`dp[r][c]` = smallest possible sum of a path from (0,0) to (r,c), including `grid[r][c]`.**
4. **Transition.** Last move came from above or from the left; take the cheaper: `dp[r][c] = min(dp[r-1][c], dp[r][c-1]) + grid[r][c]`.
5. **Base cases.** `dp[0][0] = grid[0][0]`. Row 0 can only come from the left; column 0 only from above.
6. **Order.** Row by row, left to right.
7. **Answer.** `dp[m-1][n-1]`.
8. **Complexity.** O(m·n) states × O(1).

**Brute-force recursion** (cost from (r,c) to the goal):

```java
public int minPathSumBrute(int[][] grid) {
    return cheapest(grid, 0, 0);
}

private int cheapest(int[][] grid, int r, int c) {
    int m = grid.length;
    int n = grid[0].length;
    // outside the grid: "impossible", so make it lose every min()
    // MAX_VALUE is safe because we never add to it, we only compare it
    if (r >= m || c >= n) {
        return Integer.MAX_VALUE;
    }
    // on the goal: the path is just this cell
    if (r == m - 1 && c == n - 1) {
        return grid[r][c];
    }
    // cheaper of the two ways to continue
    int best = Math.min(cheapest(grid, r + 1, c), cheapest(grid, r, c + 1));
    // pay for this cell, then follow the cheaper continuation
    return grid[r][c] + best;
}
```

Note the sentinel care: `best` is never `MAX_VALUE` here, because at least one of the two moves is inside the grid whenever we're not on the goal. If both could be outside, `grid[r][c] + MAX_VALUE` would overflow to a negative number.

**Memoization.**

```java
public int minPathSumMemo(int[][] grid) {
    int m = grid.length;
    int n = grid[0].length;
    // -1 = not computed; safe because all sums are >= 0
    int[][] memo = new int[m][n];
    for (int r = 0; r < m; r++) {
        Arrays.fill(memo[r], -1);
    }
    return cheapestMemo(grid, 0, 0, memo);
}

private int cheapestMemo(int[][] grid, int r, int c, int[][] memo) {
    int m = grid.length;
    int n = grid[0].length;
    if (r >= m || c >= n) {
        return Integer.MAX_VALUE;
    }
    if (r == m - 1 && c == n - 1) {
        return grid[r][c];
    }
    if (memo[r][c] != -1) {
        return memo[r][c];
    }
    int best = Math.min(cheapestMemo(grid, r + 1, c, memo), cheapestMemo(grid, r, c + 1, memo));
    memo[r][c] = grid[r][c] + best;
    return memo[r][c];
}
```

**Tabulation.**

```java
public int minPathSumTab(int[][] grid) {
    int m = grid.length;
    int n = grid[0].length;
    // dp[r][c] = cheapest sum from (0,0) to (r,c)
    int[][] dp = new int[m][n];
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (r == 0 && c == 0) {
                // start cell: just its own cost
                dp[r][c] = grid[0][0];
            } else if (r == 0) {
                // top row: can only come from the left
                dp[r][c] = dp[r][c - 1] + grid[r][c];
            } else if (c == 0) {
                // left column: can only come from above
                dp[r][c] = dp[r - 1][c] + grid[r][c];
            } else {
                // pick the cheaper neighbour, then pay for this cell
                dp[r][c] = Math.min(dp[r - 1][c], dp[r][c - 1]) + grid[r][c];
            }
        }
    }
    return dp[m - 1][n - 1];
}
```

**Row-by-row 1D space compression.**

```java
public int minPathSum1D(int[][] grid) {
    int m = grid.length;
    int n = grid[0].length;
    // dp holds the current row
    int[] dp = new int[n];
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (r == 0 && c == 0) {
                dp[c] = grid[0][0];
            } else if (r == 0) {
                // top row: only the left neighbour exists
                dp[c] = dp[c - 1] + grid[r][c];
            } else if (c == 0) {
                // left column: dp[c] still holds the cell above
                dp[c] = dp[c] + grid[r][c];
            } else {
                // dp[c] = above (old row), dp[c-1] = left (new row)
                dp[c] = Math.min(dp[c], dp[c - 1]) + grid[r][c];
            }
        }
    }
    return dp[n - 1];
}
```

**Dry run** (`[[1,3,1],[1,5,1],[4,2,1]]`, 1D array after each row; the 2D table has the same rows):

| after row | dp[0] | dp[1] | dp[2] | why the last cell |
|---|---|---|---|---|
| 0 | 1 | 4 | 5 | 1+3+1 |
| 1 | 2 | 7 | 6 | min(5 above, 7 left) + 1 |
| 2 | 6 | 8 | 7 | min(6 above, 8 left) + 1 |

Answer `7`.

**Complexity.** O(m·n) time; O(n) space for 1D. You can even write into `grid` itself for O(1) extra space, if the interviewer allows changing the input.

**The trap.** Initialising the whole first row/column with a plain `dp[i] = grid[i]` (forgetting to *accumulate*). The first row is a running sum, not a copy.

**Follow-ups a senior interviewer asks**
- *Print the path, not just the sum.* Keep the full 2D table, then walk back from the goal: at each cell go to whichever of above/left gives `dp[r][c] - grid[r][c]`.
- *Negative numbers allowed?* Still fine: moves only go right/down, so no cycles. (With 4-way moves and negatives you'd need Bellman-Ford.)
- *Moves in 4 directions?* No longer DP. Use Dijkstra (non-negative weights).

---

### Problem 3: LC 63 Unique Paths II 🟡

**Problem.** Same as 62, but `obstacleGrid[r][c] == 1` is a wall. Count paths. Example: `[[0,0,0],[0,1,0],[0,0,0]]` → `2`. `[[0,1],[0,0]]` → `1`.

**Think it through**
1. **Brute force.** Same walk as 62, but a wall returns 0.
2. **State.** `(r, c)`.
3. **Meaning sentence.** **`dp[r][c]` = number of paths from (0,0) to (r,c) that avoid every wall; 0 if (r,c) is a wall.**
4. **Transition.** Wall → 0. Otherwise `above + left` (missing neighbours count as 0).
5. **Base cases.** `dp[0][0] = 1` if it's open, else 0. Careful: the first row is **not** all 1s anymore. Everything after a wall in row 0 is 0.
6. **Order.** Row by row, left to right.
7. **Answer.** `dp[m-1][n-1]`.
8. **Complexity.** O(m·n).

**Memoization.**

```java
public int uniquePathsWithObstaclesMemo(int[][] obstacleGrid) {
    int m = obstacleGrid.length;
    int n = obstacleGrid[0].length;
    // -1 = not computed (counts are never negative)
    int[][] memo = new int[m][n];
    for (int r = 0; r < m; r++) {
        Arrays.fill(memo[r], -1);
    }
    return pathsAvoidingWalls(obstacleGrid, 0, 0, memo);
}

private int pathsAvoidingWalls(int[][] g, int r, int c, int[][] memo) {
    int m = g.length;
    int n = g[0].length;
    // outside the grid: no path
    if (r >= m || c >= n) {
        return 0;
    }
    // a wall kills every path through it (checked BEFORE the goal test,
    // because the goal itself may be a wall)
    if (g[r][c] == 1) {
        return 0;
    }
    if (r == m - 1 && c == n - 1) {
        return 1;
    }
    if (memo[r][c] != -1) {
        return memo[r][c];
    }
    memo[r][c] = pathsAvoidingWalls(g, r + 1, c, memo) + pathsAvoidingWalls(g, r, c + 1, memo);
    return memo[r][c];
}
```

**Tabulation.**

```java
public int uniquePathsWithObstaclesTab(int[][] obstacleGrid) {
    int m = obstacleGrid.length;
    int n = obstacleGrid[0].length;
    // dp[r][c] = wall-free paths from (0,0) to (r,c)
    int[][] dp = new int[m][n];
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (obstacleGrid[r][c] == 1) {
                // nothing can stand on a wall
                dp[r][c] = 0;
                continue;
            }
            if (r == 0 && c == 0) {
                // open start cell: one way to "be here"
                dp[r][c] = 1;
                continue;
            }
            // a missing neighbour contributes 0 paths
            int fromAbove = 0;
            if (r > 0) {
                fromAbove = dp[r - 1][c];
            }
            int fromLeft = 0;
            if (c > 0) {
                fromLeft = dp[r][c - 1];
            }
            dp[r][c] = fromAbove + fromLeft;
        }
    }
    return dp[m - 1][n - 1];
}
```

**Row-by-row 1D space compression** (this is the snippet from the Java guide, written out in full):

```java
public int uniquePathsWithObstacles1D(int[][] obstacleGrid) {
    int m = obstacleGrid.length;
    int n = obstacleGrid[0].length;
    // dp holds the current row
    int[] dp = new int[n];
    // one way to stand on the start, unless it is a wall
    if (obstacleGrid[0][0] == 0) {
        dp[0] = 1;
    }
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (obstacleGrid[r][c] == 1) {
                // wall: wipe whatever came from above
                dp[c] = 0;
            } else if (c > 0) {
                // above (old dp[c]) + left (new dp[c-1])
                dp[c] = dp[c] + dp[c - 1];
            }
            // c == 0 and open: dp[0] keeps the value from above, nothing to add
        }
    }
    return dp[n - 1];
}
```

**Dry run** (`[[0,0,0],[0,1,0],[0,0,0]]`, 1D array):

| after row | dp[0] | dp[1] | dp[2] |
|---|---|---|---|
| 0 | 1 | 1 | 1 |
| 1 | 1 | 0 (wall) | 1 |
| 2 | 1 | 1 | 2 |

Answer `2`.

**Complexity.** O(m·n) time, O(n) space.

**The trap.** Copying the 62 base case "first row and column are all 1". A wall at `(0,2)` makes `(0,3)`, `(0,4)`, … unreachable. The 1D version above avoids special cases entirely: it starts with `dp[0] = 1` and lets the normal rule do the rest.

**Follow-ups a senior interviewer asks**
- *What if start or goal is a wall?* Both versions return 0 already. Say so out loud; interviewers check.
- *Can the count overflow `int`?* LeetCode promises ≤ 2·10⁹. In general, use `long` or a modulus.
- *Walls appear and disappear (queries)?* Recomputing is O(m·n) per query; mention that's the honest baseline before talking about anything fancier.

---

### Problem 4: LC 120 Triangle 🟡 (choosing the direction)

**Problem.** A triangle of numbers. From the top, each step moves to the same index `i` or `i + 1` in the next row. Minimise the path sum. Example: `[[2],[3,4],[6,5,7],[4,1,8,3]]` → `11` (2+3+5+1).

**Think it through**
1. **Brute force.** From (r,i), try (r+1,i) and (r+1,i+1), keep the smaller.
2. **State.** `(r, i)`.
3. **Meaning sentence.** **`dp[r][i]` = smallest sum of a path that starts at (r,i) and goes down to the bottom row.**
4. **Transition.** `dp[r][i] = triangle[r][i] + min(dp[r+1][i], dp[r+1][i+1])`.
5. **Base cases.** Bottom row: `dp[n-1][i] = triangle[n-1][i]`.
6. **Order.** Bottom row up to the top.
7. **Answer.** `dp[0][0]`.
8. **Complexity.** About n²/2 states × O(1).

**Why go bottom-up (from the last row) here?** Compare the two directions:

| | Top → down ("best path *to* (r,i)") | Bottom → up ("best path *from* (r,i)") |
|---|---|---|
| Edge cells | `i == 0` has no upper-left parent, `i == r` has no upper parent: 2 special cases | every cell has both children: 0 special cases |
| Final answer | `min` over the whole last row (extra loop) | just `dp[0]` |
| 1D space | needs right-to-left loop to avoid overwriting | left-to-right just works |

Both are correct. Bottom-up is shorter and has fewer places to make an off-by-one error. **Rule of thumb: fill from the side where the answer is a single cell.**

**Memoization** (top-down recursion, but the *meaning* is "from here to the bottom"):

```java
public int minimumTotalMemo(List<List<Integer>> triangle) {
    int n = triangle.size();
    // Integer (not int) so that null can mean "not computed":
    // values can be negative, so -1 is NOT a safe sentinel here
    Integer[][] memo = new Integer[n][n];
    return bestFrom(triangle, 0, 0, memo);
}

private int bestFrom(List<List<Integer>> triangle, int r, int i, Integer[][] memo) {
    // bottom row: the path is just this number
    if (r == triangle.size() - 1) {
        return triangle.get(r).get(i);
    }
    if (memo[r][i] != null) {
        return memo[r][i];
    }
    // the two children below
    int down = bestFrom(triangle, r + 1, i, memo);
    int downRight = bestFrom(triangle, r + 1, i + 1, memo);
    memo[r][i] = triangle.get(r).get(i) + Math.min(down, downRight);
    return memo[r][i];
}
```

**Bottom-up, already in 1D.**

```java
public int minimumTotal(List<List<Integer>> triangle) {
    int n = triangle.size();
    // dp starts as a copy of the bottom row
    int[] dp = new int[n];
    for (int i = 0; i < n; i++) {
        dp[i] = triangle.get(n - 1).get(i);
    }
    // climb one row at a time
    for (int r = n - 2; r >= 0; r--) {
        // row r has r + 1 numbers
        for (int i = 0; i <= r; i++) {
            // dp[i] and dp[i+1] still hold row r+1 (dp[i+1] is not overwritten yet)
            dp[i] = triangle.get(r).get(i) + Math.min(dp[i], dp[i + 1]);
        }
    }
    // the top cell
    return dp[0];
}
```

**Dry run** (`[[2],[3,4],[6,5,7],[4,1,8,3]]`):

| after row | dp (only the first r+1 values matter) | example |
|---|---|---|
| 3 (start) | [4, 1, 8, 3] | bottom row |
| 2 | [7, 6, 10] | 6+min(4,1)=7, 5+min(1,8)=6, 7+min(8,3)=10 |
| 1 | [9, 10] | 3+min(7,6)=9, 4+min(6,10)=10 |
| 0 | [11] | 2+min(9,10)=11 |

Answer `11`.

**Complexity.** O(n²) time, O(n) extra space.

**The trap.** Using `-1` (or `0`) as a "not computed" marker in the memo. Triangle values can be negative, so a real answer can be `-1`, and the memo would think it's empty (or worse, return a fake 0). Pick a sentinel the real answers can never equal, or use `Integer`/`null`.

**Follow-ups a senior interviewer asks**
- *O(n) extra space?* That's the version above. In-place in the triangle uses O(1) extra, if mutation is allowed.
- *Do it top-down in 1D.* Loop `i` from `r` down to `0` so `dp[i-1]` is still the old row when you read it.
- *Return the path.* Keep a 2D table (or a parent pointer per cell) and walk from the top, always stepping to the child with the smaller `dp`.

---

### Problem 5: LC 221 Maximal Square 🟡

**Problem.** A binary matrix of `'0'`/`'1'` chars. Find the area of the largest square made only of `'1'`s. Example:

```
1 0 1 0 0
1 0 1 1 1
1 1 1 1 1
1 0 0 1 0
```
→ `4` (a 2×2 square).

**Think it through**
1. **Brute force.** For each top-left corner and each size `k`, check all `k²` cells. O(m·n·min(m,n)³). Too slow, but a fine checker.
2. **State.** A square is fixed by its **bottom-right corner** and its side. So the state is the corner `(r, c)`, and we store the best side.
3. **Meaning sentence.** **`dp[r][c]` = side length of the largest all-1 square whose bottom-right corner is exactly (r,c).** (0 if the cell is `'0'`.)
4. **Transition.** If the cell is `'1'`: `dp[r][c] = min(dp[r-1][c], dp[r][c-1], dp[r-1][c-1]) + 1`.
5. **Base cases.** Pad with a row and column of zeros (`dp` is `(m+1) × (n+1)`), so the first real row/column needs no special case.
6. **Order.** Row by row, left to right.
7. **Answer.** **Not** `dp[m][n]`. The biggest square can end anywhere, so track the max over all cells, then square it.
8. **Complexity.** O(m·n).

**Why "min of three neighbours + 1"?** Say you want a 3×3 square ending at X. Look at the three squares that end at X's neighbours:

```
 D D D .        U = square ending ABOVE X  (needs side >= 2)
 D D D U        L = square ending LEFT  of X (needs side >= 2)
 . . L X        D = square ending on the DIAGONAL (needs side >= 2)
                together they cover every cell of the 3x3 square except X itself
```

A side-`k` square at X is exactly: X is `'1'`, **and** the up, left and diagonal neighbours each have a side-`(k-1)` square. Those three `(k-1)` squares overlap and together cover the whole `k × k` block except X.

- If all three are at least `k-1`, the block is all 1s, so `dp ≥ k`.
- If even **one** of them is smaller, there is a `'0'` somewhere in the block, so `dp < k`.

So the weakest neighbour limits you: `min(three) + 1`. Taking the `max` instead would claim squares that contain a `'0'`.

```mermaid
flowchart LR
    U["up: side a"] --> M["min(a, b, d)"]
    L["left: side b"] --> M
    D["diag: side d"] --> M
    M --> X["dp at X = min + 1"]
```

**Tabulation (padded 2D).**

```java
public int maximalSquare(char[][] matrix) {
    int m = matrix.length;
    int n = matrix[0].length;
    // one extra row and column of zeros: dp[r][c] talks about matrix[r-1][c-1]
    int[][] dp = new int[m + 1][n + 1];
    int bestSide = 0;
    for (int r = 1; r <= m; r++) {
        for (int c = 1; c <= n; c++) {
            if (matrix[r - 1][c - 1] == '1') {
                int up = dp[r - 1][c];
                int left = dp[r][c - 1];
                int diag = dp[r - 1][c - 1];
                // the weakest neighbour limits how big the square can be
                dp[r][c] = Math.min(up, Math.min(left, diag)) + 1;
                // a square can end anywhere, so keep the running best
                bestSide = Math.max(bestSide, dp[r][c]);
            }
            // a '0' cell keeps dp = 0 (Java already zeroed the array)
        }
    }
    // the question asks for the AREA
    return bestSide * bestSide;
}
```

**Row-by-row 1D space compression.** Now we need three neighbours. "Above" is old `dp[c]`, "left" is new `dp[c-1]`, but the **diagonal** is old `dp[c-1]`, which we just overwrote. So save it in a variable before overwriting.

```java
public int maximalSquare1D(char[][] matrix) {
    int m = matrix.length;
    int n = matrix[0].length;
    // dp[c] = side of the best square ending at column c-1 of the current row
    int[] dp = new int[n + 1];
    int bestSide = 0;
    for (int r = 1; r <= m; r++) {
        // diagonal for c = 1 is the padding column: 0
        int diag = 0;
        for (int c = 1; c <= n; c++) {
            // remember the old value: it becomes the diagonal for column c+1
            int saved = dp[c];
            if (matrix[r - 1][c - 1] == '1') {
                // dp[c] = above, dp[c-1] = left, diag = old dp[c-1]
                dp[c] = Math.min(dp[c], Math.min(dp[c - 1], diag)) + 1;
                bestSide = Math.max(bestSide, dp[c]);
            } else {
                // must reset: dp[c] still holds the row above
                dp[c] = 0;
            }
            diag = saved;
        }
    }
    return bestSide * bestSide;
}
```

**Dry run** (the example above, padded 2D table, real cells only):

| row \ col | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 1 | 1 | 0 | 1 | 0 | 0 |
| 2 | 1 | 0 | 1 | 1 | 1 |
| 3 | 1 | 1 | 1 | **2** | **2** |
| 4 | 1 | 0 | 0 | 1 | 0 |

Cell (3,4): `min(up 1, left 1, diag 1) + 1 = 2`. Best side 2, area `4`.

**Complexity.** O(m·n) time, O(n) space for 1D.

**The trap.** Two of them. (1) Returning the side instead of the area. (2) In the 1D version, forgetting `dp[c] = 0` on a `'0'` cell. The 2D table is born zeroed, but the 1D row still holds the previous row's value.

**Follow-ups a senior interviewer asks**
- *Count all square submatrices of 1s* (LC 1277). Same table; the answer is the **sum** of all `dp` values, because a cell with `dp = 3` is the corner of a 1×1, a 2×2 and a 3×3.
- *Largest rectangle, not square* (LC 85). The min trick breaks; use "largest rectangle in histogram" row by row with a monotonic stack.
- *Why pad?* It removes the `r == 0 || c == 0` branch and the bugs that come with it.

---

### Problem 6: AtCoder DP H — Grid 1 🟡

**Problem.** An `H × W` grid of `'.'` (open) and `'#'` (wall), `H, W ≤ 1000`. Count right/down paths from top-left to bottom-right, modulo 10⁹+7. Start and goal are open. Samples: `["...#", ".#..", "...."]` → `3`. A 20×20 all-open grid → `345263555`.

**Think it through**
This is LC 63 with two changes: the answer is huge, and it's a full program.

1. **Brute force.** Same as 63.
2. **State.** `(r, c)`.
3. **Meaning sentence.** **`dp[c]` (while processing row r) = number of paths from (0,0) to (r,c), modulo 10⁹+7.**
4. **Transition.** Wall → 0; else `(above + left) % MOD`.
5. **Base case.** `dp[0] = 1` before row 0.
6. **Order.** Row by row, left to right.
7. **Answer.** `dp[W-1]`.
8. **Complexity.** 10⁶ states × O(1). Recursion depth would be up to 2000 and 10⁶ memo calls, so **use tabulation**; deep recursion in Java risks `StackOverflowError`.

**Why `long` and `% MOD` at every step?** Each value is below 10⁹+7 after the mod. Adding two of them gives at most about 2·10⁹, which overflows `int` (max ≈ 2.147·10⁹ — close, and with other problems you'll multiply). `long` removes the worry. Take the mod after **every** addition; waiting until the end is too late because the true count has ~600 digits.

```java
import java.util.*;
import java.io.*;

public class Main {
    static final long MOD = 1_000_000_007L;

    public static void main(String[] args) throws IOException {
        BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(in.readLine());
        int h = Integer.parseInt(st.nextToken());
        int w = Integer.parseInt(st.nextToken());
        String[] grid = new String[h];
        for (int r = 0; r < h; r++) {
            grid[r] = in.readLine();
        }
        System.out.println(countGridPaths(grid, h, w));
    }

    static long countGridPaths(String[] grid, int h, int w) {
        // dp holds one row of path counts, already reduced mod MOD
        long[] dp = new long[w];
        // one way to stand on the start
        dp[0] = 1;
        for (int r = 0; r < h; r++) {
            for (int c = 0; c < w; c++) {
                if (grid[r].charAt(c) == '#') {
                    // wall: no path ends here
                    dp[c] = 0;
                } else if (c > 0) {
                    // above + left, reduced right away
                    dp[c] = (dp[c] + dp[c - 1]) % MOD;
                }
            }
        }
        return dp[w - 1];
    }
}
```

**Dry run** (sample 1, 1D array after each row):

| after row | grid row | dp |
|---|---|---|
| 0 | `...#` | [1, 1, 1, 0] |
| 1 | `.#..` | [1, 0, 1, 1] |
| 2 | `....` | [1, 1, 2, 3] |

Answer `3`. ✓

**Complexity.** O(H·W) time, O(W) memory.

**The trap.** Reading input with `Scanner` on a 1000×1000 grid is slow; `BufferedReader` is the habit to build for AtCoder and CSES.

**Follow-ups a senior interviewer asks**
- *Grid is 10⁵ × 10⁵ with only N ≤ 3000 walls* (AtCoder DP Y, Grid 2). Too many cells. Sort the walls, use combinations C(a+b, a) for wall-free counts, and inclusion-exclusion: `f[i]` = paths to wall i that touch no earlier wall. O(N²).
- *CSES Grid Paths (DP version, "Grid Paths I")* is this exact problem with `*` for walls, and the start may be a wall (answer 0). Check that case.

---

### Problem 7: LC 174 Dungeon Game 🔴 (why you MUST go backwards)

**Problem.** A knight starts top-left, the princess is bottom-right. Moves are right or down. Each cell adds its value to the knight's health (negative = demon, positive = potion). If health ever drops to 0 or below, he dies. Find the **minimum starting health** so he can reach the princess. Example: `[[-2,-3,3],[-5,-10,1],[10,30,-5]]` → `7`.

**First attempt: go forwards, and watch it fail.**

The natural idea: for each cell, keep the path that needs the least starting health so far, like Minimum Path Sum. But reaching a cell is described by **two** numbers: (a) the starting health that path needed, and (b) how much health you have *left* when you arrive. A path with a small (a) can have a terrible (b). Keeping only one path per cell throws away information the future needs.

Concrete grid:

```
  1  -3   3
  0  -2   0
 -3  -3  -3
```

Two ways into cell (1,2):
- via (0,2): `1, -3, 3, 0` → running sums 1, -2, 1, 1 → needed **3** to start, health left = start + 1.
- via (1,1): `1, 0, -2, 0` → running sums 1, 1, -1, -1 → needed only **2**, but health left = start − 1.

Forward DP keeps the second one (needs 2 < 3). Then the last cell `-3` drops the running sum to −4, so it needs **5**. But the first path's running sum after the last cell is 1 − 3 = −2, so it only needs **3**. The real answer is `3`; forward DP says `5`. (Our program's forward version returns 5 on this grid; it also failed on 24 of 2000 random grids.)

**Why backwards works.** Turn the question around: "If I stand on (r,c), how much health must I *have right now* to survive to the end?" That number depends only on the cells **ahead** of you, never on the path behind. One number per cell is now enough. So the state is a suffix, and suffix states are filled from the end.

**Think it through**
1. **Brute force.** Try every path, compute the health it needs, take the minimum.
2. **State.** `(r, c)`, looking **forward** to the princess.
3. **Meaning sentence.** **`dp[r][c]` = the minimum health the knight must have when he steps onto (r,c), so he survives all the way to the princess.**
4. **Transition.** After this cell he needs `need = min(dp[r+1][c], dp[r][c+1])` (pick the easier next step). Before the cell he needs `need - dungeon[r][c]`. But health must always be at least 1: `dp[r][c] = max(1, need - dungeon[r][c])`.
5. **Base cases.** After the princess cell, he needs just 1 health ("alive"). Pad: `dp[m][n-1] = dp[m-1][n] = 1`, every other padding cell `= Integer.MAX_VALUE` ("can't go this way").
6. **Order.** Bottom-right to top-left.
7. **Answer.** `dp[0][0]`.
8. **Complexity.** O(m·n).

Why `max(1, …)`? A huge potion (say +30) makes `need - 30` negative. That would mean "you may arrive with negative health", which is nonsense: you'd be dead on arrival. Clamp to 1.

**Memoization.**

```java
public int calculateMinimumHPMemo(int[][] dungeon) {
    int m = dungeon.length;
    int n = dungeon[0].length;
    // 0 = not computed; safe because every real answer is >= 1
    int[][] memo = new int[m][n];
    return healthNeeded(dungeon, 0, 0, memo);
}

private int healthNeeded(int[][] d, int r, int c, int[][] memo) {
    int m = d.length;
    int n = d[0].length;
    // off the grid: impossible route, so it must lose every min()
    if (r >= m || c >= n) {
        return Integer.MAX_VALUE;
    }
    if (memo[r][c] != 0) {
        return memo[r][c];
    }
    // health needed right AFTER this cell
    int after;
    if (r == m - 1 && c == n - 1) {
        // past the princess you just need to be alive
        after = 1;
    } else {
        // choose the easier way forward; at least one way is on the grid,
        // so "after" is never MAX_VALUE here
        after = Math.min(healthNeeded(d, r + 1, c, memo), healthNeeded(d, r, c + 1, memo));
    }
    // undo this cell's effect, but never require less than 1 health
    memo[r][c] = Math.max(1, after - d[r][c]);
    return memo[r][c];
}
```

**Tabulation (backwards, padded).**

```java
public int calculateMinimumHP(int[][] dungeon) {
    int m = dungeon.length;
    int n = dungeon[0].length;
    // padded table; MAX_VALUE means "you cannot go this way"
    int[][] dp = new int[m + 1][n + 1];
    for (int r = 0; r <= m; r++) {
        Arrays.fill(dp[r], Integer.MAX_VALUE);
    }
    // the two padding cells next to the princess: "just be alive" = 1
    dp[m][n - 1] = 1;
    dp[m - 1][n] = 1;
    // fill from the princess back to the start
    for (int r = m - 1; r >= 0; r--) {
        for (int c = n - 1; c >= 0; c--) {
            // easier of the two next cells (never both MAX_VALUE)
            int after = Math.min(dp[r + 1][c], dp[r][c + 1]);
            // health on entry = health after minus this cell's change, at least 1
            dp[r][c] = Math.max(1, after - dungeon[r][c]);
        }
    }
    return dp[0][0];
}
```

The sentinel is safe: `after` is always a real number (≤ a few hundred thousand), so `after - dungeon[r][c]` cannot overflow. If both neighbours were `MAX_VALUE`, subtracting a negative cell value *would* overflow, which is why we seed the two cells beside the princess.

**Row-by-row 1D space compression** (backwards this time: `dp[c]` = below, `dp[c+1]` = right):

```java
public int calculateMinimumHP1D(int[][] dungeon) {
    int m = dungeon.length;
    int n = dungeon[0].length;
    // one row plus a padding slot on the right
    int[] dp = new int[n + 1];
    Arrays.fill(dp, Integer.MAX_VALUE);
    // "below the princess" = just be alive
    dp[n - 1] = 1;
    for (int r = m - 1; r >= 0; r--) {
        // right to left: dp[c+1] is already this row (= right), dp[c] is still the row below
        for (int c = n - 1; c >= 0; c--) {
            int after = Math.min(dp[c], dp[c + 1]);
            dp[c] = Math.max(1, after - dungeon[r][c]);
        }
    }
    return dp[0];
}
```

**Dry run** (`[[-2,-3,3],[-5,-10,1],[10,30,-5]]`, the 2D table):

| r \ c | 0 | 1 | 2 |
|---|---|---|---|
| 0 | **7** = max(1, min(6,5)+2) | 5 = max(1, min(11,2)+3) | 2 = max(1, 5−3) |
| 1 | 6 = max(1, min(1,11)+5) | 11 = max(1, min(1,5)+10) | 5 = max(1, 6−1) |
| 2 | 1 = max(1, 1−10) | 1 = max(1, 6−30) | 6 = max(1, 1+5) |

Answer `7`. Notice the 30 potion at (2,1): `6 − 30 = −24`, clamped to 1.

**Complexity.** O(m·n) time, O(n) space for 1D.

**The trap.** Forgetting the `max(1, …)` clamp. Without it a big potion "pays back" damage you took *before* drinking it, and you get answers that are too small.

**Follow-ups a senior interviewer asks**
- *Prove forward fails* — give the grid above. Two numbers (need, remaining) per path; one can't dominate the other.
- *Could you binary search instead?* Yes: binary search the starting health and check feasibility with a forward "max remaining health" DP. O(m·n·log(range)). Works, but slower and less elegant; mentioning it shows range.
- *Moves in 4 directions?* No longer a DAG; it becomes a much harder search problem.

---

### Problem 8: LC 741 Cherry Pickup 🔴

**Problem.** `n × n` grid: `1` = cherry, `0` = empty, `-1` = thorn (blocked). Walk from (0,0) to (n-1,n-1) moving right/down, then back moving left/up. Picking up a cherry empties the cell. Maximise cherries; if no valid round trip exists, return 0. Example: `[[0,1,-1],[1,0,-1],[1,1,1]]` → `5`. `[[1,1,-1],[1,-1,1],[-1,1,1]]` → `0`.

**Why "best path, then best path again" (greedy) fails.** Grid:

```
 0  1  0  0
 1  0  0  0
 1  1  1  0
 1  0  0  0
```

The best single path is down to (1,0), (2,0), then right along row 2: it collects **4** cherries. After clearing them, only (0,1) and (3,0) are left, and no single right/down path can pick both: the second trip gets 1. Total **5**. (We checked every best first path; all give 5.)

The optimal plan splits the work: trip A goes `(0,0)→(0,1)→(1,1)→(2,1)→(2,2)→(2,3)→(3,3)` and collects (0,1), (2,1), (2,2): 3 cherries. Trip B goes straight down column 0 and then along row 3, collecting (1,0), (2,0), (3,0): 3 cherries. Total **6**. Greedy's first trip grabbed (1,0) and (2,0), cutting off the column that only the other trip could use well. The two trips must be planned **together**.

**The reframe: two walkers at the same time.** A trip back (left/up) is just a forward trip (right/down) read backwards. So the problem is: **two people both walk from (0,0) to (n-1,n-1)**, right/down, and we count each cherry once.

Move them **in lockstep**: after `step` moves each, both satisfy `r + c = step`. So walker 1 is at `(r1, step - r1)` and walker 2 at `(r2, step - r2)`. Three numbers describe both. And because they always share a step, if they're on the same cell, they got there at the same time: easy to avoid double counting (`r1 == r2` means the same cell).

```mermaid
flowchart TD
    S["state (step, r1, r2)"] --> A["both move down"]
    S --> B["walker 1 down, walker 2 right"]
    S --> C["walker 1 right, walker 2 down"]
    S --> D["both move right"]
    A --> N["state (step+1, ...)"]
    B --> N
    C --> N
    D --> N
```

**Think it through**
1. **Brute force.** Enumerate all pairs of paths, count the union of cherries. Exponential, but it's our test checker.
2. **State.** `(step, r1, r2)`; columns follow from `c = step - r`.
3. **Meaning sentence.** **`dp[step][r1][r2]` = the most cherries the two walkers can have collected after `step` moves each, when walker 1 is in row r1 and walker 2 in row r2.**
4. **Transition.** Each walker came from up or left, so 4 previous states. Take the best, add the cherries here (once if same cell).
5. **Base case.** `dp[0][0][0] = grid[0][0]`. Unreachable states = `NEG`.
6. **Order.** By `step` from 0 to `2n-2`.
7. **Answer.** `dp[2n-2][n-1][n-1]`, or 0 if it's still `NEG`.
8. **Complexity.** (2n−1) · n · n states × 4 = O(n³). n ≤ 50 → about 500 000 states.

**Sentinel choice.** We use `NEG = -1_000_000` for "unreachable", not `Integer.MIN_VALUE`. Adding cherries to `MIN_VALUE` is fine, but subtracting or adding negatives later can wrap around; a big-but-safe negative cannot. It's far below any real answer (at most 2·50·50 = 5000) so it never wins a `max`.

**Memoization.**

```java
private static final int NEG = -1_000_000;

public int cherryPickupMemo(int[][] grid) {
    int n = grid.length;
    int steps = 2 * n - 1;
    // memo[step][r1][r2]; MIN_VALUE = not computed (NEG is a real "unreachable" result)
    int[][][] memo = new int[steps][n][n];
    for (int s = 0; s < steps; s++) {
        for (int r = 0; r < n; r++) {
            Arrays.fill(memo[s][r], Integer.MIN_VALUE);
        }
    }
    int best = collect(grid, 0, 0, 0, memo);
    // no valid round trip: the problem says return 0
    return Math.max(0, best);
}

// best cherries from (step, r1, r2) to the end, counting the current cells
private int collect(int[][] grid, int step, int r1, int r2, int[][][] memo) {
    int n = grid.length;
    // each walker's column follows from r + c = step
    int c1 = step - r1;
    int c2 = step - r2;
    // a walker left the grid
    if (r1 >= n || c1 >= n || r2 >= n || c2 >= n) {
        return NEG;
    }
    // a walker hit a thorn
    if (grid[r1][c1] == -1 || grid[r2][c2] == -1) {
        return NEG;
    }
    if (memo[step][r1][r2] != Integer.MIN_VALUE) {
        return memo[step][r1][r2];
    }
    // cherries on the current cells; same row + same step = same cell, count once
    int here = grid[r1][c1];
    if (r1 != r2) {
        here = here + grid[r2][c2];
    }
    int result;
    if (step == 2 * n - 2) {
        // both are on the goal
        result = here;
    } else {
        // try all 4 combinations of (walker 1 move, walker 2 move)
        int best = NEG;
        best = Math.max(best, collect(grid, step + 1, r1 + 1, r2 + 1, memo));
        best = Math.max(best, collect(grid, step + 1, r1 + 1, r2, memo));
        best = Math.max(best, collect(grid, step + 1, r1, r2 + 1, memo));
        best = Math.max(best, collect(grid, step + 1, r1, r2, memo));
        if (best == NEG) {
            // no way to finish from here
            result = NEG;
        } else {
            result = here + best;
        }
    }
    memo[step][r1][r2] = result;
    return result;
}
```

**Tabulation.**

```java
public int cherryPickup(int[][] grid) {
    int n = grid.length;
    int steps = 2 * n - 1;
    // dp[s][r1][r2] = best cherries after s moves each; NEG = unreachable
    int[][][] dp = new int[steps][n][n];
    for (int s = 0; s < steps; s++) {
        for (int r = 0; r < n; r++) {
            Arrays.fill(dp[s][r], NEG);
        }
    }
    dp[0][0][0] = grid[0][0];
    for (int s = 1; s < steps; s++) {
        // a row r is valid at step s only if its column s - r is inside the grid
        int lowRow = Math.max(0, s - (n - 1));
        int highRow = Math.min(n - 1, s);
        for (int r1 = lowRow; r1 <= highRow; r1++) {
            for (int r2 = lowRow; r2 <= highRow; r2++) {
                int c1 = s - r1;
                int c2 = s - r2;
                // a thorn: this state stays unreachable
                if (grid[r1][c1] == -1 || grid[r2][c2] == -1) {
                    continue;
                }
                // both came from the left (rows unchanged)
                int best = dp[s - 1][r1][r2];
                // walker 1 came from above
                if (r1 > 0) {
                    best = Math.max(best, dp[s - 1][r1 - 1][r2]);
                }
                // walker 2 came from above
                if (r2 > 0) {
                    best = Math.max(best, dp[s - 1][r1][r2 - 1]);
                }
                // both came from above
                if (r1 > 0 && r2 > 0) {
                    best = Math.max(best, dp[s - 1][r1 - 1][r2 - 1]);
                }
                // no reachable previous state
                if (best == NEG) {
                    continue;
                }
                int here = grid[r1][c1];
                if (r1 != r2) {
                    here = here + grid[r2][c2];
                }
                dp[s][r1][r2] = best + here;
            }
        }
    }
    return Math.max(0, dp[steps - 1][n - 1][n - 1]);
}
```

Space note: step `s` only reads step `s-1`, so you can keep two `n × n` layers (O(n²) memory), the 3D version of the rolling row.

**Dry run** (`[[0,1,-1],[1,0,-1],[1,1,1]]`, reachable states with `r1 ≤ r2`; the table is symmetric):

| step | r1 | r2 | cells | value |
|---|---|---|---|---|
| 0 | 0 | 0 | (0,0),(0,0) | 0 |
| 1 | 0 | 1 | (0,1),(1,0) | 2 |
| 1 | 0 | 0 | (0,1),(0,1) | 1 |
| 2 | 1 | 2 | (1,1),(2,0) | 3 |
| 2 | 1 | 1 | (1,1),(1,1) | 2 |
| 3 | 2 | 2 | (2,1),(2,1) | 4 |
| 4 | 2 | 2 | (2,2),(2,2) | 5 |

Row 0 at step 2 is (0,2), a thorn, so it never appears. Answer `5`.

**Complexity.** O(n³) time, O(n³) space (O(n²) with two layers).

**The trap.** Using separate `step`s for the two walkers (state `r1, c1, r2, c2`, O(n⁴)) **and** checking "same cell" by coordinates only. If walkers can be at different times, "same cell" doesn't mean "cherry already taken" in a simple way. The lockstep idea makes both the state smaller and the double-count rule trivial.

**Follow-ups a senior interviewer asks**
- *Cherry Pickup II* (LC 1463): two robots start at the top corners and both move down one row per step. Same idea: state `(row, c1, c2)`, 9 move combos.
- *Why not `dp[r1][c1][r2][c2]`?* Same answers, an extra dimension that's always implied by `r1 + c1 = r2 + c2`.
- *Three walkers?* `(step, r1, r2, r3)`, O(n⁴). Mention it and the 27 move combos; the double-count rule generalises (count each distinct row once).

---

## Practice ladder (do in order)

🟢 **Warm-up**
- LC 62 Unique Paths
- LC 64 Minimum Path Sum
- CSES [Grid Paths I](https://cses.fi/problemset/task/1638) (the DP version: count paths with `*` traps, mod 10⁹+7)

🟡 **Core**
- LC 63 Unique Paths II
- LC 120 Triangle
- LC 221 Maximal Square
- LC 931 Minimum Falling Path Sum
- LC 1277 Count Square Submatrices with All Ones
- AtCoder DP [H — Grid 1](https://atcoder.jp/contests/dp/tasks/dp_h)

🔴 **Hard**
- LC 174 Dungeon Game (go backwards)
- LC 741 Cherry Pickup (two walkers = one state)
- LC 1463 Cherry Pickup II
- LC 329 Longest Increasing Path in a Matrix (memo DFS, 4 directions)
- LC 2328 Number of Increasing Paths in a Grid
- AtCoder DP [Y — Grid 2](https://atcoder.jp/contests/dp/tasks/dp_y) (stretch: combinatorics + inclusion-exclusion, revisit after Phase 6)

Full contest: https://atcoder.jp/contests/dp · CSES problem set: https://cses.fi/problemset/

---

## Self-test

1. In Unique Paths, why is the state only `(r, c)` and not "the path so far"?
<details><summary>Answer</summary>
How many ways you have to finish from a cell doesn't depend on how you got there. Information about the past that doesn't change the future isn't part of the state.
</details>

2. In the 1D version of Unique Paths, why must `c` go left to right?
<details><summary>Answer</summary>
We need "left" from the current row and "above" from the previous row. Left to right, `dp[c-1]` is already updated (current row) and `dp[c]` isn't yet (previous row). Right to left would give "left" from the old row.
</details>

3. Unique Paths II: why can't you set the whole first row to 1?
<details><summary>Answer</summary>
A wall in row 0 blocks every cell to its right. Those cells have 0 paths. Starting from `dp[0] = 1` and applying the normal rule handles it automatically.
</details>

4. Triangle: why is filling from the bottom row up the nicer choice?
<details><summary>Answer</summary>
Every cell has both children, so there are no edge cases, and the answer is a single cell `dp[0]` instead of a min over the last row.
</details>

5. Maximal Square: why `min` of the three neighbours and not `max`?
<details><summary>Answer</summary>
A side-k square at (r,c) needs side-(k−1) squares at up, left and diagonal all at once; together they cover the block. The smallest of the three is the limit. `max` would accept a block that contains a '0'.
</details>

6. In the 1D Maximal Square, what extra variable do you need and why?
<details><summary>Answer</summary>
`diag`, the old value of `dp[c-1]`. When you reach column c, `dp[c-1]` has already been overwritten with the current row, but the diagonal neighbour belongs to the previous row. Save `dp[c]` before overwriting it; it becomes the diagonal for the next column.
</details>

7. Dungeon Game: in one sentence, why does forward DP fail?
<details><summary>Answer</summary>
Reaching a cell is described by two numbers (health needed so far, health left now), and neither path dominates, so one value per cell isn't enough; going backwards, "health needed from here" is a single number that depends only on the cells ahead.
</details>

8. Dungeon Game: what does `max(1, …)` protect against?
<details><summary>Answer</summary>
A large potion making the required entry health zero or negative. You must be alive (≥ 1) on entering any cell; a later potion can't undo earlier damage.
</details>

9. Cherry Pickup: why does a state with `step` let you avoid double counting so easily?
<details><summary>Answer</summary>
Both walkers have taken the same number of moves, so `r + c = step` for both. Same row then means same column, so `r1 == r2` means "same cell, same moment": count its cherry once.
</details>

10. AtCoder Grid 1: why tabulation rather than memoized recursion?
<details><summary>Answer</summary>
10⁶ cells and a recursion depth up to 2000 calls risks Java's stack limit and is slower due to call overhead. A double loop with a `long[]` row is simple and fast.
</details>

---

## Interview playbook

- Say the movement rule first: "Only right/down, so there are no cycles, so a fill order exists." That one sentence justifies DP over BFS.
- State the meaning sentence before coding: "`dp[r][c]` is the cheapest cost from the start *to* (r,c)", or "*from* (r,c) to the end". To / from decides the fill direction.
- Name the base cases and boundary handling out loud (first row/column, or a padding row with 0 / infinity).
- Code the 2D version, run it on the example by hand (3×3 is enough), then offer the rolling 1D row and explain which slot is "above" and which is "left".
- Explain each sentinel: why `-1`, `null`, `MAX_VALUE`, or a big negative is safe here and can't overflow.
- For Dungeon Game, volunteer the forward counterexample; for Cherry Pickup, volunteer the greedy counterexample and the lockstep state. These show you understand *why*, not just *what*.
- Finish with complexity as states × transition cost, then the follow-ups (path reconstruction, O(1) space by mutating input, what changes with 4-way moves).

---

## The one trap to remember

The meaning sentence decides the direction. If `dp[r][c]` means "best way to get **here**", fill from the start; if it means "what I need **from here** to the end", fill from the goal backwards. When a path is described by two competing numbers (Dungeon Game's "needed so far" vs "left now"), the forward version can't keep both, and quietly gives wrong answers. Flip to the suffix meaning, where one number per cell is enough.
