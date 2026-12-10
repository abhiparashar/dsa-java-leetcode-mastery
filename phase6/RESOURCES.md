# Phase 6 Resources: videos, reading and practice for DP

> **Rule:** a video is for *after* you've tried, not *instead* of trying. Order for each problem: read the lesson → try it yourself (20–40 min) → watch the video → close it and re-code it from scratch.

Watching someone solve DP feels like learning. Typing it yourself is the actual learning.

---

## Start here (your first week)

| Resource | Type | Why |
|---|---|---|
| [Striver: DP 1. Introduction to DP](https://www.youtube.com/watch?v=tyB0ztf0DNY&list=PLgUwDviBIf0qUlt5H_kiKYaNSqJ81PMMY) | video, 34 min | Same path as lesson 00: recursion → memoization → tabulation → space optimisation |
| [Errichto: DP lecture #1, Fibonacci, iteration vs recursion](https://www.youtube.com/watch?v=YBSt1jYwVfU) | video | A top competitive programmer explains the basics slowly and clearly |
| [VisuAlgo: Recursion Tree and DAG](https://visualgo.net/en/recursion) | interactive | Run Fibonacci and **watch** the repeated calls in the recursion tree, then see the same states drawn as a DAG with each state appearing once |
| [NeetCode: Top 5 DP Patterns for Beginners](https://www.youtube.com/watch?v=mBNrRy2_hVs) | video, 28 min | A map of the most common interview DP shapes |

---

## The 3 main video series (pick one as your spine)

| Series | Language | Length | Best for |
|---|---|---|---|
| **[Striver's DP Series](https://www.youtube.com/playlist?list=PLgUwDviBIf0qUlt5H_kiKYaNSqJ81PMMY)** (take U forward) | C++ + **Java** | 57 videos, ~24 h | **Recommended spine.** Every problem goes recursion → memo → table → space, same as these lessons |
| [Aditya Verma's DP Playlist](https://www.youtube.com/playlist?list=PL_z_8CaSLPWekqhdCPmFohncHwz8TY2Go) | C++ / pseudocode | 50 videos | **Identifying** the pattern: "this is knapsack in disguise". Great for knapsack, LCS and MCM families |
| [NeetCode DP Playlist](https://www.youtube.com/playlist?list=PLot-Xpze53lcvx_tjrr_m2lgD2NsRHlNO) | Python | ~50 short videos | One LeetCode problem per video, 10–20 min each. Good for a quick "how should I think about this one?" |

---

## Video for each lesson

Video numbers are Striver's titles ("DP 14", etc.) and Aditya Verma's video numbers.

| Lesson | Striver | Others |
|---|---|---|
| [00 DP From Zero](00-dp-from-zero.md) | DP 1 | Errichto lecture #1; [MIT 6.006 Lecture 19: DP I](https://www.youtube.com/watch?v=OQ5jsbhAv_M) (optional theory) |
| [01 1D DP](01-1d-dp.md) | DP 2–7 (stairs, frog jump, house robber, Ninja's Training = AtCoder Vacation), DP 20 (min coins), DP 22 (coin change 2) | NeetCode: 70, 746, 198, 213, 91, 139, 322, 518, 377, 152 |
| [02 Knapsack](02-knapsack.md) | DP 14–24 | Aditya Verma 2–17 (the best knapsack-identification videos anywhere); NeetCode 416, 494 |
| [03 LIS](03-lis.md) | DP 41–47 | NeetCode 300, 673 |
| [04 Grid](04-grid-dp.md) | DP 8–13, DP 56 | NeetCode 62, 64, 120, 221 |
| [05 Two strings](05-two-string-dp.md) | DP 25–34 | Aditya Verma 18–31; NeetCode 1143, 72, 97, 115, 10 |
| [06 Interval](06-interval-dp.md) | DP 48–54 ("Partition DP") | Aditya Verma 33–45 (Matrix Chain Multiplication family); NeetCode 312, 647 |
| [07 Trees](07-tree-dp.md) | (not covered) | [Kartik Arora: DP on Trees](https://www.youtube.com/playlist?list=PLb3g_Z8nEv1j_BC-fmZWHFe6jmU_zv-8s) (solves the same CSES problems); [Aditya Verma: DP on Trees](https://www.youtube.com/playlist?list=PL_z_8CaSLPWfxJPz2-YKqL9gXWdgrhvdn) |
| [08 DAGs](08-dag-graph-dp.md) | (not covered) | [MIT 6.006 (2020) Lecture 15: SRTBOT, Fib, DAGs](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-15-dynamic-programming-part-1-srtbot-fib-dags-bowling): "every DP is a DAG"; NeetCode 329 |
| [09 Bitmask](09-bitmask-dp.md) | (not covered) | [Kartik Arora: DP with Bitmasks](https://www.youtube.com/playlist?list=PLb3g_Z8nEv1icFNrtZqByO1CrWVHLlO5g) |
| [10 Digit](10-digit-dp.md) | (not covered) | [Kartik Arora: Digit DP](https://www.youtube.com/playlist?list=PLb3g_Z8nEv1hB69JL9K7KfEyK8iQNj9nX) |
| [11 State machine / games](11-state-machine-games-probability.md) | DP 35–40 (stocks) | NeetCode 309, 877, 1220 |
| [12 Optimisations](12-dp-optimisations.md) | (not covered) | [USACO Guide: Additional DP Optimizations](https://usaco.guide/adv/dp-more) |

---

## Reading (when you prefer text to video)

| Resource | Why |
|---|---|
| [USACO Guide: Introduction to DP](https://usaco.guide/gold/intro-dp) | Uses AtCoder Frog 1 as its first example (lesson 01); then a whole DP module with graded problems |
| [CP-Algorithms: Introduction to DP](https://cp-algorithms.com/dynamic_programming/intro-to-dp.html) | Short, precise, with classic problems |
| [Competitive Programmer's Handbook, ch. 7](https://cses.fi/book/book.pdf) | Free book by the CSES author; chapter 7 is DP and matches the CSES problem set |
| [Errichto's DP lecture notes](https://github.com/Errichto/youtube/wiki/DP-lecture) | Problem lists that go with his lectures |

---

## Practice sets

| Set | Level | Use it for |
|---|---|---|
| [LeetCode DP Study Plan](https://leetcode.com/studyplan/dynamic-programming/) | 🟢→🟡 | 50 problems, grouped by pattern. Best interview-style practice |
| [LeetCode DP Grandmaster](https://leetcode.com/studyplan/dynamic-programming-grandmaster/) | 🟡→🔴 | After the study plan; advanced patterns |
| [AtCoder Educational DP Contest](https://atcoder.jp/contests/dp) | 🟢→🔴 | 26 problems A–Z. Phase 6 exit target: A–P |
| [CSES Problem Set, DP section](https://cses.fi/problemset/) | 🟡→🔴 | Phase 6 exit target: ≥ 15 problems |
| [Errichto: AtCoder DP Contest stream](https://codeforces.com/blog/entry/65292) | 🟡→🔴 | Watch his solution **after** you solve (or give up on) each AtCoder problem |

---

## Longer courses (optional, if you like one long video)

- [freeCodeCamp: Dynamic Programming, Learn to Solve Algorithmic Problems](https://www.youtube.com/watch?v=oBt53YbR9Kk) by Alvin Zablan (JavaScript, ~5 h). Very beginner-friendly drawings of recursion trees.
- [NeetCode: Dynamic Programming 1D, Full Course](https://www.youtube.com/watch?v=_i4Yxeh5ceQ) (Python, ~3 h).
- [MIT 6.006 Spring 2020, lectures 15–18](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-15-dynamic-programming-part-1-srtbot-fib-dags-bowling): university-level theory, for when you want to know *why* DP is correct.

---

## How to combine them (weekly loop)

```mermaid
flowchart LR
    A["Read lesson section"] --> B["Try problem yourself<br/>20-40 min"]
    B --> C["Stuck or done?<br/>Watch the video"]
    C --> D["Close everything<br/>re-code from scratch"]
    D --> E["Journal: state, meaning,<br/>transition, base cases"]
    E --> A
```

Don't watch more than one series on the same topic. Two explanations of the same thing feel productive, but they take time away from solving.
