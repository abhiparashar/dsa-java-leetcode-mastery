# Spotting DP: is it DP, and which kind?
### *Recognise the problem first. Then the lesson's recipe does the rest.*

**When to read:** skim it after [00 DP From Zero](00-dp-from-zero.md). Re-read the matching card after every lesson, and do the drills at the end once you've finished lessons 01–06.

This page collects the "how do I spot it?" advice from the three YouTube teachers in [RESOURCES.md](RESOURCES.md): **Aditya Verma**, **Striver** (take U forward) and **NeetCode**. It's written in my own words, with a link to the video for each idea, and tied to the lessons in this folder.

---

## 1. Step one: is it DP at all?

### Aditya Verma's two-question test
From [Dynamic Programming | Introduction](https://www.youtube.com/watch?v=nqowUJzG-iM) and [2 Types of knapsack](https://www.youtube.com/watch?v=l02UxPYRmCQ):

| Question | What to look for | Example |
|---|---|---|
| **1. Is there a choice?** | At each step you decide something: take this item or skip it, go right or down, cut here or there | knapsack: put this item in the bag, or not |
| **2. Is something optimal (or counted) asked?** | "**minimum**", "**maximum**", "**largest**", "**longest**". Striver adds "**count the number of ways**" ([DP 2](https://www.youtube.com/watch?v=mLfjzJsN8us)), and "**is it possible?**" is the true/false version | "maximum profit", "number of ways to climb" |

A **choice** means recursion. Recursion plus an optimal/count question means **consider DP**.

### The overlap check (also from Aditya Verma)
- If your recursion makes **only one** recursive call each time, nothing can repeat. **No overlap, no DP.** It's a plain loop.
- If it makes **two or more** calls, the same smaller question *can* be reached by different paths. **Check for overlap.** If states repeat, DP applies.

### The greedy check (from the roadmap)
Before you commit to DP, try the simple greedy ("always pick the best-looking option") on a small example. If you find a counterexample, it's DP. If greedy is provably right, use greedy: it's simpler.

> **Example of the line between greedy and DP** (Aditya Verma, [2 Types of knapsack](https://www.youtube.com/watch?v=l02UxPYRmCQ)): if you're allowed to take *part* of an item (**fractional knapsack**), greedy by value-per-kg is correct, so **not DP**. If each item must be taken whole or not at all (**0/1 knapsack**), greedy fails, so **DP**.

### Not DP, even though it looks like it
| Signal | Use instead |
|---|---|
| "**list / print all** combinations / permutations" | backtracking (the output itself is exponential) |
| a greedy choice is provably correct | greedy |
| the state would need the whole history (exact set of visited cells in a big grid) | too many states; look for a different idea |
| contiguous window with a monotone condition | sliding window (Phase 2) |

---

## 2. Step two: write the recurrence without guessing

### Striver's 3-step shortcut
From [DP 2. Climbing Stairs](https://www.youtube.com/watch?v=mLfjzJsN8us), and he uses it in every later video:

| Step | What you do | Climbing Stairs |
|---|---|---|
| **1. Express the problem in terms of an index** | find the variable(s) that describe "where am I?". Array → index `i`. Grid → `(i, j)`. Subsets with a target → `(i, target)`. Two strings → `(i, j)` | `f(i)` = ways to reach step `i` |
| **2. Do all possible stuff on that index** | list every move allowed from here, according to the problem | last move was 1 step or 2 steps |
| **3. Combine** | **count** → sum all the moves · **minimum** → take the min · **maximum** → take the max | `f(i) = f(i-1) + f(i-2)` |

This is the same thing as steps 1–4 of our 8-step DP Recipe, said in a way that's easy to remember under pressure.

### Aditya Verma's choice diagram and base case rule
From [3 01 Knapsack Recursive](https://www.youtube.com/watch?v=kvyShbFVaY8):

- **Draw the choice diagram first.** For each item: *if it fits*, you have two branches (take it / skip it); *if it doesn't fit*, only one (skip it). The code is just this diagram written as `if / else`.
- **Base case = the smallest *valid* input.** Ask: what's the smallest input that still makes sense? For knapsack that's "no items left" or "capacity 0". Then ask what the answer is there (profit 0). Don't guess base cases by calling `f(n-1)`, `f(n-2)`, ... and hoping.
- **Every recursive call must be on a smaller input**, or the recursion never ends.

### Order of work (both teachers say this)
**Recursion → memoization → tabulation → space optimisation.** Never start by drawing the table. Aditya Verma's point: the table is easy once the recursion exists, and nearly impossible to invent directly.

---

## 3. Step three: which family is it?

### What each teacher calls the families

| Our lesson | Aditya Verma's "parent problem" | Striver's pattern | NeetCode's category |
|---|---|---|---|
| [01 1D](01-1d-dp.md) | Fibonacci (≈7 variations), Kadane's (≈6) | 1D DP | 1. Fibonacci numbers |
| [02 Knapsack](02-knapsack.md) | 0/1 knapsack (≈6), unbounded knapsack (≈5) | DP on subsequences | 2. 0/1 knapsack · 3. unbounded knapsack |
| [03 LIS](03-lis.md) | LIS (≈10) | LIS | (part of 4) |
| [04 Grid](04-grid-dp.md) | DP on grid | DP on grids | — |
| [05 Two strings](05-two-string-dp.md) | LCS (≈15) | DP on strings | 4. longest common subsequence |
| [06 Interval](06-interval-dp.md) | Matrix chain multiplication (MCM) | Partition DP | 5. palindromes (partly) |
| [07 Trees](07-tree-dp.md) | DP on trees | — | — |
| [11 State machine](11-state-machine-games-probability.md) | — | DP on stocks | — |

Aditya Verma's claim ([Introduction](https://www.youtube.com/watch?v=nqowUJzG-iM)): DP interview problems are mostly variations of about **10 parent problems**. Master the parent, and the variations are small edits. NeetCode's caveat ([Top 5 DP Patterns](https://www.youtube.com/watch?v=mBNrRy2_hVs)): the categories **overlap**. Longest Palindromic Subsequence is both "palindromes" and "LCS", for example. Families are a starting guess, not a box.

### Spot-it cards

Each card: **clue words → state → move at each state → lesson**.

```mermaid
flowchart TD
    Q["Choice + (min / max / count / possible)?"] -->|no| N["Not DP: greedy, backtracking, window..."]
    Q -->|yes| A{"What does the input look like?"}
    A -->|"one array / one number n"| B{"Pick a subset under a budget or target?"}
    B -->|yes| K["Knapsack (02)"]
    B -->|"no: keep order, compare with previous pick"| L["LIS (03)"]
    B -->|"no: one decision per position"| D1["1D (01)"]
    A -->|"grid, move right/down"| G["Grid (04)"]
    A -->|"two strings / two arrays"| S["Two strings (05)"]
    A -->|"split / merge / burst a range"| I["Interval (06)"]
    A -->|"tree"| T["Tree DP (07)"]
    A -->|"graph with no cycles"| DAG["DAG DP (08)"]
    A -->|"n ≤ 20, 'visit all' / 'assign each'"| BM["Bitmask (09)"]
    A -->|"count numbers in [L, R], R up to 10^18"| DG["Digit DP (10)"]
    A -->|"buy/sell, two players, probability"| SM["State machine / games (11)"]
```

**1D / Fibonacci family** → [01](01-1d-dp.md)
- Clues: "climb", "rob", "decode", "jump", one decision per position, answer for `n` depends on a few earlier answers.
- State: `f(i)`. Move: the last step (1 or 2 back, rob or skip, one or two digits).
- Kadane variant: "**best subarray**" → state is "best ending **at** `i`".

**Knapsack family** (Striver: "DP on subsequences") → [02](02-knapsack.md)
- Clues: items with a **weight/cost** and a **capacity/target/sum**. "Subset sum", "partition into two equal halves", "assign + or − to reach target", "minimum difference of two subsets".
- State: `f(i, target)`, Striver's "index **and target**" ([DP 14](https://www.youtube.com/watch?v=fWX9xDmIzRI)). Move: **take** item `i` (if it fits) or **skip** it.
- **0/1 or unbounded?** Each item once → 0/1 (after taking, go to `i-1`). Unlimited supply ("coins", "you may reuse") → unbounded (after taking, **stay at `i`**).

**LIS family** → [03](03-lis.md)
- Clues: "longest **increasing** / chain / divisible / nested" subsequence; order is kept; gaps allowed.
- State: `f(i, prevIndex)` in recursion, then `dp[i]` = best ending at `i`. Move: take `i` only if it's compatible with the previous pick.

**Grid family** → [04](04-grid-dp.md)
- Clues: matrix, "move only right/down", "number of paths", "minimum path sum", obstacles, triangle.
- State: `f(i, j)` (Striver: "express everything in terms of row and column", [DP 8](https://www.youtube.com/watch?v=sdE0A2Oxofw)). Move: come from up or left (or the allowed directions).
- Two walkers at once (cherry pickup) → put **both** positions in the state.

**Two strings family** (Aditya Verma: LCS parent) → [05](05-two-string-dp.md)
- Clues: two strings or arrays; "common", "convert A to B", "minimum insert/delete/replace", "is A a subsequence/interleaving of B", wildcard/regex.
- State: `f(i, j)` = the answer for the first `i` chars of A and first `j` of B. Move: **compare character by character** (Striver, [DP 25](https://www.youtube.com/watch?v=NPZn9jBrX8U)): if they **match**, move both; if **not**, try moving one or the other.
- One string vs **its reverse** is the trick for palindrome problems (LPS = LCS(s, reverse(s))).

**Interval / partition family** (Aditya Verma: MCM, Striver: partition DP) → [06](06-interval-dp.md)
- Clues: "**in what order** should I merge / burst / cut / parenthesise", "minimum cost to cut a stick", "partition a string into palindromes", "burst balloons".
- Striver's three rules ([DP 48](https://www.youtube.com/watch?v=vRVfmbCFW7Y)):
  1. **Start with the entire block**, described by `f(i, j)` (start and end).
  2. **Try every partition point `k`** with a loop.
  3. **Return the best** of those splits.
- The deepest question for this family (from lesson 06): **"which piece is processed *last*?"** That's what makes the two sides independent.

**Tree family** → [07](07-tree-dp.md)
- Clues: a tree; the answer at a node is built from its children ("diameter", "max path sum", "rob houses in a tree", "cameras").
- Pattern: the function **returns what the parent needs** (e.g. one-sided height), while **updating the global answer** at each node (e.g. the path through this node). Aditya Verma's tree DP videos (46–49: diameter and max path sum) are built around exactly this split.

**Stocks / state machine** (Striver: DP on stocks) → [11](11-state-machine-games-probability.md)
- Clues: buy/sell with limits, cooldown, fee; "you can be in mode A or mode B".
- State: `f(day, holding, transactionsLeft)`. Move: what you may do on this day in this mode.

**Bitmask, digit, DAG, games, probability** → [09](09-bitmask-dp.md), [10](10-digit-dp.md), [08](08-dag-graph-dp.md), [11](11-state-machine-games-probability.md)
- **n ≤ 20** and "visit every", "assign each person a task" → bitmask.
- "**count numbers in [L, R]** with a digit property", R up to 10¹⁸ → digit DP.
- "longest / count paths" in a directed graph **with no cycles** → DAG DP.
- "two players play **optimally**" → game DP (win/lose or score difference).
- "**probability**" / "**expected** number of steps" → probability / expected-value DP.

---

## 4. The 60-second routine (say it out loud in interviews)

1. "There's a **choice** at each step: ..., and they ask for the **min/max/count**: ..." → DP candidate.
2. "Greedy fails here because ..." (give a tiny counterexample), or "greedy is enough because ...".
3. "The state is ... because that's all I need to know about the past." (Striver step 1.)
4. "From each state I can ..." (Striver step 2 / Aditya's choice diagram.)
5. "Since they ask for the [count/min/max], I [sum/min/max] the options." (Striver step 3.)
6. "The smallest valid input is ..., and its answer is ..." (Aditya's base-case rule.)
7. "States × transition = ... time."

---

## 5. Drills: name the family before you solve

No tags. For each one: write the **family**, the **state** and the **move** in under 2 minutes. *Then* open the answer.

| # | Problem |
|---|---|
| 1 | 740 Delete and Earn |
| 2 | 279 Perfect Squares |
| 3 | 1155 Number of Dice Rolls With Target Sum |
| 4 | 1048 Longest String Chain |
| 5 | 931 Minimum Falling Path Sum |
| 6 | 1035 Uncrossed Lines |
| 7 | 1312 Minimum Insertion Steps to Make a String Palindrome |
| 8 | 1043 Partition Array for Maximum Sum |
| 9 | 2140 Solving Questions With Brainpower |
| 10 | 712 Minimum ASCII Delete Sum for Two Strings |
| 11 | 1000 Minimum Cost to Merge Stones (Hard) |
| 12 | 1027 Longest Arithmetic Subsequence |
| 13 | 1269 Number of Ways to Stay in the Same Place After Some Steps |
| 14 | 1986 Minimum Number of Work Sessions to Finish the Tasks |
| 15 | 2376 Count Special Integers |
| 16 | 1406 Stone Game III |
| 17 | 1235 Maximum Profit in Job Scheduling |
| 18 | 46 Permutations |
| 19 | 55 Jump Game |
| 20 | 1458 Max Dot Product of Two Subsequences |

<details>
<summary>Answers (open only after you've written all 20)</summary>

1. **1D (House Robber in disguise).** Add up the points for each value into `points[v]`; taking `v` forbids `v-1` and `v+1`, so `dp[v] = max(dp[v-1], dp[v-2] + points[v])`.
2. **Unbounded knapsack / coin change (min).** The squares 1, 4, 9, ... are coins with unlimited supply; `dp[n] = 1 + min(dp[n - s*s])`.
3. **Knapsack-style counting.** State `(dice used, sum)`; move: this die shows 1..k. `dp[i][s] = Σ dp[i-1][s - face]`.
4. **LIS.** Sort by length; word `b` can follow `a` if deleting one char of `b` gives `a`. `dp[word] = 1 + max dp[predecessor]`.
5. **Grid.** `dp[r][c] = matrix[r][c] + min(dp[r-1][c-1], dp[r-1][c], dp[r-1][c+1])`.
6. **Two strings: it's exactly LCS** on two arrays (an "uncrossed line" is a matched pair in order).
7. **Two strings / interval.** Answer = `n − LPS(s)`, and LPS = LCS(s, reverse(s)).
8. **1D with a "last block" move** (Striver calls it front partition). `dp[i]` = best for the first `i` elements; try the last block's length 1..k.
9. **1D, take/skip from the right.** `dp[i] = max(dp[i+1], points[i] + dp[i + brainpower[i] + 1])`.
10. **Two strings.** Like LCS, but keep the **maximum ASCII sum** of the common subsequence, or directly minimise the deleted ASCII sum.
11. **Interval (partition DP)** with an extra "number of piles" dimension. A good test of "start with the whole block, try every split".
12. **LIS-like with an extra key.** `dp[i][diff]` = longest arithmetic subsequence ending at `i` with difference `diff` (use a map per `i`).
13. **1D over time.** State `(steps left, position)`; move: left, right or stay. Positions beyond `steps` can never come back, so cap them.
14. **Bitmask** (n ≤ 14). State `mask` of finished tasks; store (sessions used, time used in the current session).
15. **Digit DP.** Count numbers ≤ n with all distinct digits; state `(pos, usedDigitsMask, tight, started)`.
16. **Game DP.** `dp[i]` = best score difference for the player to move from index `i`; they take 1, 2 or 3 stones.
17. **1D + sorting + binary search.** Sort by end time; `dp[i] = max(dp[i-1], profit[i] + dp[last job ending ≤ start[i]])`.
18. **Not DP: backtracking.** You must **list every** permutation; nothing repeats to cache.
19. **Greedy beats DP.** DP works (`reach[i]`), but tracking the furthest reachable index is O(n) with O(1) space.
20. **Two strings / sequences.** `dp[i][j]` = best dot product using prefixes; careful: the subsequence must be **non-empty**, so the base case is −∞, not 0.

Score **16+/20** on the family → you can spot DP. Below that, re-read the cards for the families you missed.
</details>

---

## The one trap to remember

**Spotting a family is a guess, not a proof.** Once you've named the family, write the state and the choice diagram and check them on a tiny example. If the state can't answer "what do I need to know about the past?", you've picked the wrong family. Go back to the two questions.
