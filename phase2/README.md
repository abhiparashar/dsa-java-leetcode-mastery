# Phase 2, Part 1: The Linear Scan Toolkit
### Topics 1–4: Arrays & Hashing · Prefix Sum · Two Pointers · Sliding Window

> These four lessons are written the way I'd teach a junior engineer I wanted to promote: not "here's the trick for problem X", but **why each technique exists, how you'd invent it yourself, and how to tell in 60 seconds which one a new problem needs.**

---

## Why these four come first

A huge share of array and string interview questions can be answered by one of these four ideas. They all attack the same enemy: the **O(n²) nested loop** that checks every pair `(i, j)`.

| Technique | How it kills the nested loop | One-line mental model |
|---|---|---|
| **Hashing** | Remembers the past so "does a partner exist?" is an O(1) lookup | *Turn a search into a lookup* |
| **Prefix Sum** | Precomputes running totals so any range is one subtraction | *A range is the difference of two prefixes* |
| **Two Pointers** | Uses order to discard a whole row or column of pairs per step | *Every move eliminates candidates* |
| **Sliding Window** | Uses monotonicity so the left edge only ever moves forward | *Reuse the previous window's work* |

Once you see them as four answers to one question, *"how do I avoid checking every pair?"*, you stop memorising and start choosing.

---

## The 60-second decision guide

Run this on every array/string problem **before** you write code:

```
Is the answer about a CONTIGUOUS subarray / substring?
│
├── YES ─► If I extend a valid window, can it become invalid (or vice versa) in a predictable way?
│          (all numbers positive, "at most K distinct", "no repeats", counts)
│          │
│          ├── YES (monotone) ─► SLIDING WINDOW                         (Topic 4)
│          └── NO  (negatives, "sum exactly K", "divisible by K")
│                              ─► PREFIX SUM + HASHMAP                  (Topic 2)
│
└── NO (pairs, triplets, any order, membership, grouping)
           │
           ├── Is the input sorted, or can I sort it without losing what I need?
           │          ─► TWO POINTERS                                   (Topic 3)
           │
           └── Do I need "have I seen X?", counts, or grouping?
                      ─► HASHING                                         (Topic 1)
```

For the full recognition toolkit (clue cheat sheet, look-alike pairs and 30 untagged drills), see **[00 Pattern Recognition](00-pattern-recognition.md)**.

Many hard problems **combine** these (e.g. 1074 = 2D prefix sum + hashing; 15 = sort + two pointers; 76 = sliding window + counting). The lessons point these out.

---

## Study plan (≈ 3 weeks at 2–3 hrs/day)

| Days | Lesson | Goal |
|---|---|---|
| 0 | [00 Pattern Recognition](00-pattern-recognition.md) | Big picture: the property each technique needs (skim now, drill after each lesson) |
| 1–5 | [01 Arrays & Hashing](01-arrays-hashing.md) | Know how `HashMap` really works; master the 7 hashing patterns |
| 6–9 | [02 Prefix Sum](02-prefix-sum.md) | See subarray problems as Two Sum over prefixes |
| 10–14 | [03 Two Pointers](03-two-pointers.md) | Prove every pointer move with an elimination argument |
| 15–19 | [04 Sliding Window](04-sliding-window.md) | Know exactly when a window is valid to use, and the 4 templates |
| 20–21 | **Mixed exam** (bottom of this page) | Pick the technique cold, without topic tags |

### How to study each lesson
1. **Read one section, then close the file** and explain it out loud as if teaching someone. If you stall, re-read.
2. For every worked problem: read only the **problem + "Think it through"** first. **Try to code it yourself** before reading the solution.
3. After reading the solution, **close it and rewrite it from scratch** in LeetCode. Submit.
4. Do the **practice ladder** in order. Use the hint ladder from the main guide when stuck.
5. Re-do that topic's **look-alike pairs and drills** in [00 Pattern Recognition](00-pattern-recognition.md).
6. Answer the **self-test** at the end. The answers are hidden in collapsible blocks; don't peek until you've committed to an answer.
7. Journal the key insight of every problem you didn't solve alone, and re-solve it on days +3, +10 and +30.

> **Every Java solution in these lessons has been compiled and checked against a brute-force solution on thousands of random inputs.** If your code disagrees with them, the bug is very likely yours. Find it; that's where the learning is.

---

## Mixed exam (Days 20–21)

No tags this time. For each problem: identify the technique in **under 2 minutes**, write the reason in one sentence, *then* solve it.

| # | Problem | Time limit |
|---|---|---|
| 1 | 2958 Length of Longest Subarray With at Most K Frequency | 25 min |
| 2 | 1248 Count Number of Nice Subarrays | 25 min |
| 3 | 2461 Maximum Sum of Distinct Subarrays With Length K | 25 min |
| 4 | 1679 Max Number of K-Sum Pairs | 20 min |
| 5 | 930 Binary Subarrays With Sum | 25 min |
| 6 | 1423 Maximum Points You Can Obtain from Cards | 25 min |
| 7 | 2215 Find the Difference of Two Arrays | 10 min |
| 8 | 1695 Maximum Erasure Value | 20 min |
| 9 | 2364 Count Number of Bad Pairs | 25 min |
| 10 | 1793 Maximum Score of a Good Subarray (Hard) | 45 min |

<details>
<summary>Answer key: techniques (open only after you've attempted all 10)</summary>

1. Sliding window (longest, constraint "every count ≤ k" is monotone).
2. Prefix sum + hashmap on count of odd numbers (or atMost(k) − atMost(k−1) window).
3. Fixed-size sliding window + hash counts.
4. Hashing (complement counts) or sort + two pointers.
5. Prefix sum + hashmap, or atMost trick (sliding window).
6. Reframe: take k from the ends = leave a middle block of n−k → fixed sliding window (minimum sum of the middle).
7. Hashing (sets).
8. Sliding window (no repeats) + running sum.
9. Hashing with a transformed key: `j − i ≠ nums[j] − nums[i]` ⇔ `nums[i] − i ≠ nums[j] − j`. Count good pairs by key, subtract from total.
10. Two pointers expanding outward from k (greedy: always extend toward the larger neighbour).

</details>

Score **8+/10** with correct technique choice → move on to topic 5 (Binary Search) in the main guide.
