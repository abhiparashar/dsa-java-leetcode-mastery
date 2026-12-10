# Phase 6: Dynamic Programming
### Weeks 21–27 · From "never done DP" to designing states on your own

> **Goal:** stop *recognising* DP problems and start *designing states*. This is the single most important phase for both MAANG interviews and competitive programming.

If DP scares you, good: that means you're taking it seriously. This phase never asks you to "see" a formula. Every lesson derives the DP from a slow recursion you can already write, using the same 8 steps. Start with lesson 00 even if you think you know recursion.

**Videos, reading and practice sets for every lesson:** see [RESOURCES.md](RESOURCES.md). **How to tell whether a problem is DP, and which kind** (the spotting advice from Aditya Verma, Striver and NeetCode, plus 20 drills): see [pattern-recognition.md](pattern-recognition.md).

---

## The one idea behind all 13 lessons

```mermaid
flowchart LR
    A["Slow recursion<br/>(always possible)"] --> B["Spot repeated<br/>subproblems"]
    B --> C["Cache them<br/>(memoization)"]
    C --> D["Fill a table with loops<br/>(tabulation)"]
    D --> E["Keep only what's needed<br/>(space optimisation)"]
```

Every DP problem in this phase follows that path. What changes from lesson to lesson is only **the shape of the state**: what goes inside `dp[...]`.

---

## The family map: what does the state look like?

| Lesson | Family | State shape | Signal in the problem |
|---|---|---|---|
| [00](00-dp-from-zero.md) | **DP From Zero** | `dp[i]` | (foundations: start here) |
| [01](01-1d-dp.md) | 1D / Linear | `dp[i]` = answer for the first i items / ending at i | a line of items, one decision per item |
| [02](02-knapsack.md) | Knapsack | `dp[i][capacity]` | pick items under a budget / reach a target sum |
| [03](03-lis.md) | Subsequence (LIS) | `dp[i]` = best subsequence ending at i | "longest increasing/chain", order kept, gaps allowed |
| [04](04-grid-dp.md) | Grid | `dp[r][c]` | moving right/down through a grid |
| [05](05-two-string-dp.md) | Two strings | `dp[i][j]` over prefixes of s and t | compare / transform / match two strings |
| [06](06-interval-dp.md) | Interval | `dp[l][r]` | merge / burst / remove pieces of a range; palindromes |
| [07](07-tree-dp.md) | Trees | `dp[node][0/1]` | answer at a node built from its children |
| [08](08-dag-graph-dp.md) | DAGs & graphs | `dp[node]` in topological order | longest path / count paths in a graph with no cycles |
| [09](09-bitmask-dp.md) | Bitmask | `dp[mask]` or `dp[mask][last]` | n ≤ 20, "visit all", "assign each" |
| [10](10-digit-dp.md) | Digit | `dp[pos][tight][...]` | count numbers in [L, R] with a digit property |
| [11](11-state-machine-games-probability.md) | State machine, games, probability | `dp[i][state]`, win/lose, expected value | holding/sold/cooldown; two players play optimally; "probability"/"expected" |
| [12](12-dp-optimisations.md) | Optimisations (preview) | same states, faster transitions | DP is correct but too slow for the constraints |

---

## Study plan (7 weeks at 2–3 hrs/day)

| Week | Lessons | Goal |
|---|---|---|
| 21 | [00](00-dp-from-zero.md) + skim [Spotting DP](pattern-recognition.md) + [01](01-1d-dp.md) | The 8-step Recipe becomes automatic; brute → memo → table → O(1) on every problem |
| 22 | [02](02-knapsack.md) + [03](03-lis.md) | Know *why* 0/1 knapsack loops capacity backwards; what `tails` means in LIS |
| 23 | [04](04-grid-dp.md) + [05](05-two-string-dp.md) | 2D tables, fill order, row compression |
| 24 | [06](06-interval-dp.md) + [Spotting DP drills](pattern-recognition.md#5-drills-name-the-family-before-you-solve) + [07](07-tree-dp.md) | "Which piece is processed last?"; name the family of an unseen DP; DP returned from a DFS |
| 25 | [08](08-dag-graph-dp.md) + [09](09-bitmask-dp.md) | Every DP is a path in a DAG of states; subsets as integers |
| 26 | [10](10-digit-dp.md) + [11](11-state-machine-games-probability.md) | The `tight` flag; states as a machine; win/lose and expected value |
| 27 | [12](12-dp-optimisations.md) + AtCoder DP A–P catch-up + exit test | Speed up transitions; prove mastery on unseen problems |

**Don't rush week 21.** Lessons 00 and 01 are the foundation for everything else. If the Recipe isn't automatic by the end of week 21, spend another week there. It pays back in every later week.

---

## How to study each lesson

1. **Read one section, then close the file** and explain it out loud as if teaching someone. If you stall, re-read.
2. For every worked problem, read only the **Problem** and **Think it through** first, and write the **meaning sentence** yourself before looking. Then try to code it.
3. For the first 2 problems of each lesson, write **all four versions**: brute recursion → memo → table → space-optimised.
4. After reading a solution, **close it and rewrite it from scratch** on LeetCode / AtCoder / CSES. Submit.
5. Do the **practice ladder** in order.
6. Answer the **self-test** before opening any answer.
7. **Journal** every DP you solve with: the state in words, the transition, and the base cases. This is the Phase 6 exit criterion, so start on day 1.
8. Re-solve every problem you needed help on at days +3, +10 and +30.

**When a DP gives a wrong answer:** print the table for a tiny input and check each cell by hand against your meaning sentence. The first wrong cell tells you whether the bug is in the base case or the transition.

---

## The AtCoder Educational DP Contest (A–Z)

[atcoder.jp/contests/dp](https://atcoder.jp/contests/dp) is the best structured DP curriculum there is. The lessons cover these problems:

| Problems | Lesson |
|---|---|
| A Frog 1, B Frog 2, C Vacation | 01 |
| D Knapsack 1, E Knapsack 2 | 02 |
| F LCS | 05 |
| G Longest Path | 08 |
| H Grid 1 | 04 |
| I Coins, J Sushi, K Stones | 11 |
| L Deque, N Slimes | 06 |
| M Candies, Q Flowers, R Walk, Z Frog 3 | 12 |
| O Matching | 09 |
| P Independent Set, V Subtree | 07 |
| S Digit Sum | 10 |

Finish **A–P** in this phase. Come back for **Q–Z** after Phase 7.

---

## ✅ Exit criteria (from the roadmap)

- [ ] For every DP you solve, your journal has the **state in words + transition**.
- [ ] You can convert top-down ↔ bottom-up and do space optimisation.
- [ ] AtCoder DP A–P solved, mostly without the editorial.
- [ ] ≥ 15 CSES DP problems ([cses.fi/problemset](https://cses.fi/problemset/), "Dynamic Programming" section).
- [ ] **Blind test:** 5 unseen DP Mediums in ≤ 40 min each (≥ 4 solved), and 2 of 3 unseen DP Hards in ≤ 60 min.

> **Every Java solution in these lessons has been compiled and checked**, against the LeetCode examples and, where a brute force exists, against it on at least 1,000 random inputs. If your code disagrees with them, the bug is very likely yours. Find it: that's where the learning is.
