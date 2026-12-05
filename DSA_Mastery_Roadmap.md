# DSA Mastery Roadmap
### From fundamentals → MAANG-ready → competitive programming (top 1%)

> **What this guide is:** a phase-by-phase curriculum. Every topic has its *why*, the invariant you must understand, self-check questions, a graded problem ladder, and **exit criteria** you must pass before moving on.
>
> **What this guide is not:** a list of 500 random questions to grind. Volume without reflection makes you good at remembering solutions, not at *finding* them.

---

## Table of Contents

0. [How to Use This Guide](#0-how-to-use-this-guide)
1. [The Philosophy: Understand, Don't Memorize](#1-the-philosophy-understand-dont-memorize)
2. [The Solving Protocol (use on every problem)](#2-the-solving-protocol-use-on-every-problem)
3. [The Struggle Protocol (when you're stuck)](#3-the-struggle-protocol-when-youre-stuck)
4. [Your Learning System (journal, re-solves, templates)](#4-your-learning-system)
5. [Setup: Language, Tools, Environment](#5-setup-language-tools-environment)
6. [Phase 1 — Foundations](#phase-1--foundations-weeks-13)
7. [Phase 2 — Core Linear Techniques](#phase-2--core-linear-techniques-weeks-48)
8. [Phase 3 — Recursion, Backtracking, Trees, Heaps, Tries](#phase-3--recursion-backtracking-trees-heaps-tries-weeks-913)
9. [Phase 4 — Graphs](#phase-4--graphs-weeks-1418)
10. [Phase 5 — Greedy & Intervals](#phase-5--greedy--intervals-weeks-1920)
11. [Phase 6 — Dynamic Programming](#phase-6--dynamic-programming-weeks-2127)
12. [Phase 7 — Advanced Data Structures, Strings & Math](#phase-7--advanced-data-structures-strings--math-weeks-2833)
13. [Phase 8 — Interview Mastery (MAANG)](#phase-8--interview-mastery-maang)
14. [Phase 9 — Competitive Programming Track](#phase-9--competitive-programming-track)
15. [Weekly Schedule Template](#weekly-schedule-template)
16. [Milestone Checkpoints](#milestone-checkpoints)
17. [Resources (curated, minimal)](#resources-curated-minimal)
18. [Mistakes That Keep People Average](#mistakes-that-keep-people-average)
19. [Appendix: Templates & Scripts](#appendix-templates--scripts)

---

## 0. How to Use This Guide

### Time assumptions
- Designed for **~15–20 hours/week** (2–3 hrs on weekdays, more on weekends).
- Full roadmap ≈ **9–12 months**. You'll be **interview-ready around month 7–8**, and the CP track continues indefinitely (that's how ratings grow).
- If you have less time, stretch the weeks. **Never compress by skipping exit criteria.**

### Phase overview

| Phase | Weeks | Focus | Outcome |
|---|---|---|---|
| 1 | 1–3 | Complexity, math, proof thinking, language fluency | Can analyse any code's complexity, write clean code fast |
| 2 | 4–8 | Arrays, hashing, prefix sums, two pointers, sliding window, binary search, stacks, queues, linked lists | Solve most LeetCode Mediums in these topics |
| 3 | 9–13 | Recursion, backtracking, trees, BST, heaps, tries | Think recursively; tree problems become routine |
| 4 | 14–18 | Graphs: BFS/DFS, topo sort, shortest paths, DSU, MST, SCC, bridges | Model problems as graphs instinctively |
| 5 | 19–20 | Greedy + proofs, intervals | Know *when* greedy works and can prove it |
| 6 | 21–27 | Dynamic Programming (all major families) | Define states yourself instead of recognising problems |
| 7 | 28–33 | Fenwick, segment trees, sparse tables, string algorithms, number theory, combinatorics, bits, LCA | Handle Hard-level & CF 1700–1900 problems |
| 8 | Parallel from week 20, intensive 30–36 | Mock interviews, communication, speed | MAANG-ready |
| 9 | Starts week 6 (lightly), becomes main focus after phase 7 | Codeforces / AtCoder ladder | Expert → Candidate Master → Master |

### Each topic section contains
- **Core idea** — the *why*, in one or two lines.
- **Understand deeply** — invariants and proof ideas. If you can't explain these out loud, you don't own the topic yet.
- **Self-check** — questions to answer *without looking anything up*.
- **Problem ladder** — 🟢 Warm-up → 🟡 Core → 🔴 Stretch. Do them in order.
- **Exit criteria** — your gate to the next topic.

**Platforms used in ladders:**
- **LC** = LeetCode
- **CSES** = cses.fi/problemset
- **CF** = Codeforces
- **AC** = AtCoder (Educational DP Contest)

---

## 1. The Philosophy: Understand, Don't Memorize

### 1.1 Patterns are compressed understanding — derive them, don't collect them
"Sliding window" isn't a trick. It's what you get when you notice: *"If window [l, r] is invalid, every window [l, r'] with r' > r is also invalid, so l only ever needs to move forward."* If you understand that sentence, you can rebuild sliding window from nothing and, more importantly, recognise when it **doesn't** apply.

### 1.2 The Four Questions — ask them about every technique you learn
1. **What problem does it solve?** What does the brute force look like, and what does this technique eliminate?
2. **What is the invariant?** What stays true at every step?
3. **Why is it correct?** Sketch a proof: induction, exchange argument, contradiction, or monotonicity.
4. **When does it fail?** Construct a case where it breaks (e.g. sliding window with negative numbers).

### 1.3 Brute force first, always
Every optimal solution is a brute force with redundant work removed. Top solvers don't magically "see" the answer; they write the brute force (in their head) and ask: **"What am I recomputing? What am I checking that can't possibly be the answer?"**

| Redundancy you notice | Tool that removes it |
|---|---|
| Recomputing range sums | Prefix sums |
| Searching for a complement repeatedly | Hash map |
| Checking every window from scratch | Sliding window |
| Answer is monotonic (feasible / infeasible) | Binary search on answer |
| Overlapping subproblems | DP / memoization |
| "Next greater / smaller" scans | Monotonic stack |
| Repeated min/max/sum over changing ranges | Segment tree / Fenwick |
| Re-merging connectivity | DSU |

### 1.4 Constraints tell you the intended complexity
Read constraints **before** thinking. ~10⁸ simple operations ≈ 1 second.

| n | Target complexity | Likely technique |
|---|---|---|
| ≤ 10–12 | O(n!) | Permutations, backtracking |
| ≤ 20–25 | O(2ⁿ), O(2ⁿ·n) | Subsets, bitmask DP, meet-in-the-middle (≤ 40) |
| ≤ 100–500 | O(n³) | Floyd-Warshall, interval DP |
| ≤ 5000 | O(n²) | 2D DP, all pairs |
| ≤ 10⁵ – 10⁶ | O(n log n) or O(n) | Sorting, binary search, segment tree, two pointers, greedy |
| ≤ 10⁹ – 10¹⁸ | O(log n) or O(√n) | Math, binary search, matrix exponentiation |

---

## 2. The Solving Protocol (use on every problem)

Follow this until it's automatic. In interviews, saying these steps out loud **is** the communication interviewers want.

1. **Read & restate.** Rewrite the problem in one sentence in your own words. Identify input, output, constraints.
2. **Examples by hand.** Work 2–3 examples manually, including an edge case (empty, single element, all same, negative, max values). *Most insight comes from this step.*
3. **Brute force.** State it and its complexity. Don't skip this even if it's obviously too slow.
4. **Find the bottleneck.** What's being recomputed? What's monotonic? What can be sorted? What structure does the answer have?
5. **Optimise & justify.** Pick a technique *because of an observation*, not because the problem "looks like" one you've seen. Sketch why it's correct.
6. **Plan before coding.** Write pseudocode or bullet steps. Decide data structures and edge handling.
7. **Code cleanly.** Meaningful names, small helper functions.
8. **Test like an adversary.** Dry run your example; then edge cases; then think about overflow, off-by-one, empty input.
9. **Reflect (after AC).** Write the **one-sentence key insight** in your journal. This is the step that makes you improve.

---

## 3. The Struggle Protocol (when you're stuck)

Struggling productively is where learning happens. Giving up too early *or* too late both waste time.

### 3.1 Timeboxes before taking help

| Difficulty | Think time before first hint |
|---|---|
| LC Easy | 15–20 min |
| LC Medium | 30–45 min |
| LC Hard | 60–90 min |
| CF problem at (your rating + 200) | 45–60 min |

"Thinking" means actively trying things: drawing, small cases, brute force, writing observations. Staring doesn't count.

### 3.2 The Hint Ladder — take the smallest step that unblocks you
1. Look at the **topic tags** only.
2. Read **only the first paragraph/key observation** of the editorial.
3. Re-try for 15 more minutes.
4. Read the full editorial approach (not code).
5. Code it yourself. Look at reference code **only** to debug after you've tried.

### 3.3 After using help — this is mandatory
- Close the editorial. Implement **from scratch**.
- Write in your journal: *"What observation did I miss, and what in the problem should have pointed me to it?"*
- Tag it **🔁 Re-solve** (see §4.2).

### 3.4 Upsolving (for contests)
After every contest, solve **at least one problem you couldn't solve during it**. This is the single biggest lever for rating growth.

---

## 4. Your Learning System

### 4.1 Problem Journal (keep it in one file / Notion / Obsidian)
Copy this for every problem that taught you something (not trivial ones):

```markdown
### [Problem name] — [link]
- Date: 
- Topic(s): 
- Solved independently? Yes / With hint (level _) / Editorial
- Key insight (1 sentence): 
- Why this technique? (what in the problem pointed to it): 
- Mistakes I made (bugs, wrong approaches): 
- Complexity: Time O(_) Space O(_)
- Re-solve dates: [ ] +3d  [ ] +10d  [ ] +30d
```

### 4.2 Spaced re-solving
Any problem you didn't solve independently gets re-solved **from a blank editor** on day **+3, +10, +30**. If you can't solve it on a re-solve, the clock resets. This is how understanding becomes permanent without memorising: you're re-deriving, not recalling code.

### 4.3 Pattern Notebook (one page per technique)
For each technique, maintain:
- The core idea in your own words
- The invariant / proof sketch
- **Trigger signals** ("contiguous subarray + condition that's monotone when window grows → sliding window")
- **Anti-signals** (when it fails)
- 3 representative problems and what was different about each

### 4.4 Personal Template Library
Write your own implementations of standard algorithms (DSU, Dijkstra, segment tree, etc.), test them against a problem, and keep them. Rules:
- **You write them.** Copying someone's template teaches nothing.
- Every template must have passed at least one judge problem.
- In interviews you'll write from scratch anyway, so practice writing DSU / BFS / binary search from memory-by-understanding.

### 4.5 Weekly review (Sunday, 45 min)
- Re-read this week's journal entries.
- Update pattern notebook pages.
- Do the scheduled re-solves.
- Ask: *"What kind of problem am I still avoiding?"* Next week, do more of those.

---

## 5. Setup: Language, Tools, Environment

### 5.1 Language choice
- **Competitive programming:** **C++** (speed, STL, every editorial uses it). Strongly recommended.
- **Interviews:** any mainstream language you're fluent in. C++, Java, Python all fine. If you're doing CP anyway, use C++ for both.

### 5.2 C++ STL you must know cold
`vector`, `array`, `string`, `pair`, `tuple`, `set`/`multiset`, `map`, `unordered_map` (and why it can be hacked on CF), `priority_queue` (min-heap via `greater<>`), `deque`, `stack`, `queue`, `bitset`, `sort` with custom comparator, `lower_bound`/`upper_bound`, `next_permutation`, `accumulate`, `iota`, `__builtin_popcount`, `__gcd`/`std::gcd`.

For each container know: complexity of insert/erase/find, iterator invalidation rules, and how `multiset::erase(value)` differs from `erase(iterator)`.

### 5.3 Environment
- Compile with warnings and sanitizers while practising:
  `g++ -std=c++17 -O2 -Wall -Wextra -fsanitize=address,undefined -o a a.cpp`
- Fast I/O: `ios::sync_with_stdio(false); cin.tie(nullptr);`
- Use `long long` by default when values can exceed ~2·10⁹.
- Set up a **stress-testing** script (Appendix C). It will save you hundreds of hours of "WA on test 37".

---

## Phase 1 — Foundations (Weeks 1–3)

**Goal:** Fluency in your language, rock-solid complexity analysis, and the basic mathematical/proof toolkit that every later topic leans on.

### 1.1 Complexity Analysis
- **Core idea:** Count how work grows with input size; ignore constants for big-O, but not in practice.
- **Understand deeply:**
  - Big-O vs Θ vs Ω; best/average/worst case.
  - Amortised analysis (why `vector::push_back` is O(1) amortised; why a monotonic stack is O(n) total despite a nested loop).
  - Harmonic series: Σ n/i = O(n log n) (appears in sieve and "for each divisor" loops).
  - Recursion complexity: recursion tree method and the Master Theorem.
  - Space complexity including the recursion stack.
- **Self-check:** What's the complexity of `for i in 1..n: for j = i; j <= n; j += i`? Why is the two-pointer "nested loop" O(n)?

### 1.2 Math Essentials
- Modular arithmetic: (a+b) mod m, (a·b) mod m, why subtraction needs `+m`, why division needs a modular inverse.
- Sums: arithmetic series, geometric series, Σi², basic counting (nCr, permutations).
- Logs & powers of 2; integer overflow limits (2³¹ ≈ 2.1·10⁹, 2⁶³ ≈ 9.2·10¹⁸).
- GCD/LCM via Euclid — and *why* Euclid works.
- Primes: trial division O(√n).

### 1.3 Proof Techniques (this is what separates top solvers)
- **Invariants:** a property preserved by every step.
- **Induction:** the backbone of recursion and DP correctness.
- **Contradiction:** "assume a better answer exists…"
- **Exchange argument:** the standard greedy proof (swap two adjacent choices, show it doesn't get worse).
- **Monotonicity:** if P(x) is true then P(x+1) is true → binary search.
- **Pigeonhole principle.**

### 1.4 Problem Ladder
- 🟢 CSES Introductory: Weird Algorithm, Missing Number, Repetitions, Increasing Array, Permutations
- 🟡 CSES Introductory: Number Spiral, Two Knights, Two Sets, Bit Strings, Trailing Zeros, Coin Piles, Palindrome Reorder
- 🔴 CSES Introductory: Gray Code, Tower of Hanoi, Creating Strings, Apple Division, Chessboard and Queens, Grid Paths (the pruning one)

### ✅ Phase 1 Exit Criteria
- [ ] Can state the complexity of any loop/recursion you write, including amortised cases.
- [ ] Solved all 🟢 and 🟡 CSES Introductory problems above **without hints**.
- [ ] Can explain (out loud) why Euclid's algorithm terminates and is correct.
- [ ] Stress-testing script is set up and you've used it at least once.

---

## Phase 2 — Core Linear Techniques (Weeks 4–8)

**Goal:** These techniques power ~50% of interview questions. Master the reasoning behind each, not the code shape.

### 2.1 Arrays & Hashing
- **Core idea:** Trade memory for time: store what you've seen so you can answer "have I seen X?" in O(1).
- **Understand deeply:** Hash map vs sorted map trade-offs; frequency counting; using a *key transformation* (sorted string, tuple of counts) to group equivalent items.
- **Self-check:** Why does "Two Sum" with a hash map need only one pass? When would you prefer sorting + two pointers instead?
- 🟢 LC: Two Sum, Contains Duplicate, Valid Anagram
- 🟡 LC: Group Anagrams, Top K Frequent Elements, Product of Array Except Self, Longest Consecutive Sequence, Encode and Decode Strings (Premium; or do the CSES alternative: Distinct Numbers)
- 🔴 LC: First Missing Positive (O(1) extra space: understand *index as hash*)

### 2.2 Prefix Sums & Difference Arrays
- **Core idea:** Precompute cumulative sums so any range sum is O(1). Difference arrays are the reverse: O(1) range updates, then one pass to materialise.
- **Understand deeply:** `sum(l..r) = P[r+1] - P[l]`. The **prefix sum + hash map** pattern: "number of subarrays with sum k" ⇔ count pairs with `P[j] - P[i] = k`. 2D prefix sums (inclusion–exclusion).
- **Self-check:** Why does sliding window fail for "subarray sum = k" with negative numbers, while prefix-sum + hashmap works?
- 🟢 LC: Range Sum Query - Immutable, Find Pivot Index
- 🟡 LC: Subarray Sum Equals K, Continuous Subarray Sum, Range Sum Query 2D - Immutable, Corporate Flight Bookings (difference array); CSES: Static Range Sum Queries, Forest Queries
- 🔴 CSES: Subarray Sums II, Subarray Divisibility; LC: Count of Range Sum (revisit after Phase 7)

### 2.3 Two Pointers
- **Core idea:** When the input is sorted (or has monotonic structure), moving one pointer lets you discard a whole set of candidates at once.
- **Understand deeply:** In sorted Two Sum, if `a[l] + a[r] > target`, then `a[r]` can't pair with *anything* left of it at l or beyond, so `r--` discards all those pairs at once. That "discarding" argument is the proof.
- **Self-check:** Prove "Container With Most Water" — why is moving the shorter line always safe?
- 🟢 LC: Valid Palindrome, Two Sum II, Remove Duplicates from Sorted Array
- 🟡 LC: 3Sum, Container With Most Water, Sort Colors (Dutch flag — know the invariant of each region); CSES: Sum of Two Values, Ferris Wheel, Apartments
- 🔴 LC: Trapping Rain Water (solve it 3 ways: prefix max arrays, two pointers, monotonic stack); CSES: Sum of Three Values, Sum of Four Values

### 2.4 Sliding Window
- **Core idea:** For contiguous subarrays where validity is **monotone** (shrinking a valid window keeps it valid, or growing an invalid one keeps it invalid), each element enters and leaves once → O(n).
- **Understand deeply:** Fixed-size vs variable-size windows. "Longest valid" (expand r, shrink l while invalid) vs "count of valid subarrays" (add `r - l + 1` per r). The *"at most K" − "at most K−1" = "exactly K"* trick.
- **Self-check:** Why must all numbers be positive for "minimum size subarray with sum ≥ target" to work with a window?
- 🟢 LC: Best Time to Buy and Sell Stock, Maximum Average Subarray I
- 🟡 LC: Longest Substring Without Repeating Characters, Longest Repeating Character Replacement, Permutation in String, Minimum Size Subarray Sum, Fruit Into Baskets; CSES: Playlist
- 🔴 LC: Minimum Window Substring, Subarrays with K Different Integers, Sliding Window Maximum (needs §2.8)

### 2.5 Binary Search (the most under-understood topic)
- **Core idea:** Binary search works on **any monotonic predicate**, not just sorted arrays. Find the boundary where `P(x)` flips from false to true.
- **Understand deeply:**
  - Use one consistent template: invariant "`lo` is always false, `hi` is always true" (or the reverse); loop while `hi - lo > 1`. Once you own the invariant, off-by-one bugs disappear.
  - **Binary search on the answer:** "minimum capacity such that we can finish in D days": feasibility is monotone in capacity.
  - Search in rotated arrays: one half is always sorted; reason about which.
  - Binary search on real numbers (fixed iterations).
- **Self-check:** Write `lower_bound` from scratch and prove it terminates. For "Koko Eating Bananas", state the predicate and why it's monotone.
- 🟢 LC: Binary Search, Search Insert Position, First Bad Version
- 🟡 LC: Search a 2D Matrix, Koko Eating Bananas, Find Minimum in Rotated Sorted Array, Search in Rotated Sorted Array, Capacity To Ship Packages Within D Days, Time Based Key-Value Store; CSES: Factory Machines, Array Division
- 🔴 LC: Median of Two Sorted Arrays, Split Array Largest Sum, Find K-th Smallest Pair Distance

### 2.6 Sorting & Custom Ordering
- **Core idea:** Sorting imposes structure that enables greedy, two pointers and binary search.
- **Understand deeply:** Implement merge sort and quicksort yourself once (merge sort's merge step reappears in "count inversions"). Stability. Custom comparators must be **strict weak orderings** (never return true for equal elements). Counting sort when values are small.
- 🟡 LC: Sort an Array (implement merge sort), Largest Number (comparator proof), Merge Intervals; CSES: Distinct Numbers, Stick Lengths, Restaurant Customers (sweep line), Movie Festival
- 🔴 Count inversions via merge sort (CSES or any judge), LC: Reverse Pairs

### 2.7 Stack & Monotonic Stack
- **Core idea:** A stack remembers "unresolved" items. A **monotonic stack** keeps candidates that could still be the answer for future elements; anything that can never be an answer is popped.
- **Understand deeply:** When `a[i]` pops `a[j]`, `a[i]` *is* `a[j]`'s next greater element. Each element pushed/popped once → O(n). Use it for "previous/next smaller/greater" and "how far does this element extend as min/max" (contribution technique).
- **Self-check:** In "Largest Rectangle in Histogram", what does each pop compute and why is it the best rectangle using that bar as the minimum?
- 🟢 LC: Valid Parentheses, Min Stack
- 🟡 LC: Evaluate Reverse Polish Notation, Daily Temperatures, Next Greater Element II, Online Stock Span, Car Fleet, Asteroid Collision; CSES: Nearest Smaller Values
- 🔴 LC: Largest Rectangle in Histogram, Maximal Rectangle, Sum of Subarray Minimums, Basic Calculator

### 2.8 Queue, Deque & Monotonic Deque
- **Core idea:** Monotonic deque = monotonic stack that also expires items from the front → sliding window min/max in O(n).
- 🟡 LC: Implement Queue using Stacks (amortised proof), Design Circular Queue
- 🔴 LC: Sliding Window Maximum, Shortest Subarray with Sum at Least K, Constrained Subsequence Sum (preview of DP + deque)

### 2.9 Linked Lists
- **Core idea:** Pointer manipulation discipline. Mostly interview-relevant; rare in CP.
- **Understand deeply:** Dummy head nodes; reversing in place (draw it!); fast/slow pointers and **why** Floyd's cycle detection finds the cycle start (do the distance proof).
- 🟢 LC: Reverse Linked List, Merge Two Sorted Lists, Linked List Cycle
- 🟡 LC: Reorder List, Remove Nth Node From End of List, Copy List with Random Pointer, Add Two Numbers, Find the Duplicate Number (Floyd on an array), LRU Cache
- 🔴 LC: Merge k Sorted Lists, Reverse Nodes in k-Group, LFU Cache

### 2.10 String Basics
- Character counting, palindromes (expand around center), string building cost (why `s = s + c` in a loop is O(n²) in many languages).
- 🟡 LC: Longest Palindromic Substring (expand-around-center), Palindromic Substrings, String Compression, Longest Common Prefix

### ✅ Phase 2 Exit Criteria
- [ ] Can write binary search (index & on answer) bug-free from your invariant, without memorised code.
- [ ] For sliding window / two pointers, can state the monotonicity argument for each problem you solved.
- [ ] Solved ≥ 80% of 🟡 problems without hints; ≥ 3 🔴 problems.
- [ ] **Blind test:** pick 5 random LC Mediums tagged with Phase 2 topics you haven't seen. Solve ≥ 4 within 35 min each.

---

## Phase 3 — Recursion, Backtracking, Trees, Heaps, Tries (Weeks 9–13)

### 3.1 Recursion (the mental model everything else needs)
- **Core idea:** Trust the recursive call. Define precisely what `f(x)` returns, handle the base case, and assume `f(smaller)` is correct (that's induction).
- **Understand deeply:** Recursion tree; call stack depth; converting recursion to iteration with an explicit stack. Returning values vs passing state down vs global state.
- 🟢 LC: Fibonacci Number, Pow(x, n) (fast exponentiation, the first divide-and-conquer)
- 🟡 Implement merge sort recursively; LC: Different Ways to Add Parentheses; CSES: Tower of Hanoi

### 3.2 Backtracking
- **Core idea:** DFS over the decision tree: choose → explore → un-choose. Prune branches that can't lead to a valid answer.
- **Understand deeply:** Two templates: "include/exclude each element" vs "pick next element from index i onward". Handling duplicates (sort + skip same value at the same depth). Pruning is where performance comes from.
- **Self-check:** Draw the decision tree for Subsets of [1,2,3] in both templates. Why does sorting + `if (i > start && a[i] == a[i-1]) continue` remove duplicates?
- 🟢 LC: Subsets, Permutations, Combinations
- 🟡 LC: Subsets II, Permutations II, Combination Sum, Combination Sum II, Word Search, Palindrome Partitioning, Letter Combinations of a Phone Number, Generate Parentheses
- 🔴 LC: N-Queens, Sudoku Solver, Word Search II (after tries); CSES: Grid Paths (heavy pruning)

### 3.3 Binary Trees
- **Core idea:** Almost every tree problem is: *"what information does each subtree need to return to its parent?"*
- **Understand deeply:**
  - Traversals: pre/in/post-order (recursive **and** iterative), level-order (BFS).
  - Bottom-up info passing: return a tuple (height, isBalanced, maxPath…).
  - Top-down state passing: carry path sums / bounds downward.
  - "Answer passes through a node" pattern (diameter, max path sum): compute the best *through* the node, return the best *single branch* to the parent.
- **Self-check:** In "Binary Tree Maximum Path Sum", why is the value you *return* different from the value you *update the answer with*?
- 🟢 LC: Maximum Depth of Binary Tree, Invert Binary Tree, Same Tree, Symmetric Tree
- 🟡 LC: Diameter of Binary Tree, Balanced Binary Tree, Binary Tree Level Order Traversal, Binary Tree Right Side View, Count Good Nodes in Binary Tree, Lowest Common Ancestor of a Binary Tree, Path Sum III (prefix sum on tree!), Construct Binary Tree from Preorder and Inorder Traversal, Binary Tree Inorder Traversal (iterative)
- 🔴 LC: Binary Tree Maximum Path Sum, Serialize and Deserialize Binary Tree, Vertical Order Traversal of a Binary Tree, Binary Tree Cameras (preview of tree DP)

### 3.4 Binary Search Trees
- **Core idea:** Inorder traversal of a BST is sorted. Every BST operation follows from the ordering invariant.
- 🟡 LC: Validate Binary Search Tree (bounds, not just parent comparison), Kth Smallest Element in a BST, Lowest Common Ancestor of a BST, Delete Node in a BST, Insert into a BST
- 🔴 LC: Recover Binary Search Tree; know conceptually why balanced BSTs (AVL / Red-Black) guarantee O(log n), and that `std::set` is one.

### 3.5 Heaps / Priority Queues
- **Core idea:** Get the min/max repeatedly in O(log n). Use when you only care about the "current best" among changing candidates.
- **Understand deeply:** Implement a binary heap yourself once (sift-up/sift-down); heapify is O(n) (know why). Top-K with a size-K heap. **Two heaps** for running median. Lazy deletion.
- 🟢 LC: Kth Largest Element in a Stream, Last Stone Weight
- 🟡 LC: Kth Largest Element in an Array (also learn Quickselect), K Closest Points to Origin, Task Scheduler, Design Twitter, Reorganize String; CSES: Concert Tickets (multiset), Towers
- 🔴 LC: Find Median from Data Stream, IPO, Smallest Range Covering Elements from K Lists; CSES: Sliding Median

### 3.6 Tries
- **Core idea:** Tree keyed by characters/bits; shared prefixes stored once. Prefix queries in O(length).
- 🟡 LC: Implement Trie, Design Add and Search Words Data Structure, Replace Words
- 🔴 LC: Word Search II, Maximum XOR of Two Numbers in an Array (binary trie: greedy on bits)

### ✅ Phase 3 Exit Criteria
- [ ] Can write iterative inorder traversal and a heap from scratch.
- [ ] For any tree problem, you instinctively ask "what does each node return?"
- [ ] Solved ≥ 80% of 🟡 here without hints; ≥ 4 🔴.
- [ ] **Blind test:** 5 unseen Mediums (trees/backtracking/heaps), ≥ 4 solved in ≤ 35 min each.

---

## Phase 4 — Graphs (Weeks 14–18)

**Goal:** Learn to *model* problems as graphs. The hardest part is rarely the algorithm; it's seeing that states are nodes and transitions are edges.

### 4.1 Representation & Traversal
- Adjacency list vs matrix vs implicit graphs (grids, word transformations, states).
- **DFS:** recursion/stack, connected components, flood fill, path existence.
- **BFS:** shortest path in **unweighted** graphs. Know *why*: nodes are processed in nondecreasing distance order.
- **Multi-source BFS:** push all sources at distance 0.
- **State-space BFS:** node = (position, extra state) e.g. (cell, keys collected) or (cell, obstacles removed).
- 🟢 LC: Number of Islands, Flood Fill, Find if Path Exists in Graph; CSES: Counting Rooms
- 🟡 LC: Clone Graph, Max Area of Island, Rotting Oranges, Pacific Atlantic Water Flow, Surrounded Regions, Walls and Gates (Premium), 01 Matrix, Word Ladder; CSES: Labyrinth, Building Roads, Message Route, Monsters
- 🔴 LC: Shortest Path in a Grid with Obstacles Elimination, Shortest Path to Get All Keys, Bus Routes

### 4.2 Cycle Detection, Bipartiteness, Topological Sort
- **Understand deeply:**
  - Directed cycle detection via 3 colours (white/grey/black). *Why* grey = on current path.
  - Undirected cycle: visited + parent check, or DSU.
  - Bipartite = 2-colourable = no odd cycle.
  - Topological sort: Kahn's (in-degree BFS) and DFS post-order reversed. Topo order exists ⇔ DAG.
  - **DAG ⇒ DP is possible** (process in topological order). This connects graphs and DP.
- 🟡 LC: Course Schedule, Course Schedule II, Is Graph Bipartite?, Possible Bipartition, Find Eventual Safe States; CSES: Building Teams, Round Trip, Round Trip II, Course Schedule
- 🔴 LC: Alien Dictionary (Premium), Parallel Courses III, Longest Increasing Path in a Matrix; CSES: Longest Flight Route, Game Routes

### 4.3 Shortest Paths
| Algorithm | Use when | Complexity |
|---|---|---|
| BFS | Unweighted | O(V+E) |
| 0-1 BFS (deque) | Weights are 0 or 1 | O(V+E) |
| Dijkstra | Non-negative weights | O((V+E) log V) |
| Bellman-Ford | Negative weights, detect negative cycles | O(VE) |
| Floyd-Warshall | All-pairs, small V (≤ ~500) | O(V³) |

- **Understand deeply:** Dijkstra's greedy proof (why the popped node's distance is final) and *why it breaks with negative edges*. The "skip stale entries" check. Bellman-Ford: after k rounds, shortest paths using ≤ k edges are correct. Floyd's DP meaning: `d[k][i][j]` = shortest path using only intermediates 1..k.
- **Graph-state trick:** "shortest path using at most one coupon" → double the nodes: (node, used∈{0,1}).
- 🟡 LC: Network Delay Time, Path With Minimum Effort, Cheapest Flights Within K Stops (why plain Dijkstra is subtle here), Find the City With the Smallest Number of Neighbors at a Threshold Distance; CSES: Shortest Routes I, Shortest Routes II
- 🔴 LC: Swim in Rising Water, Minimum Cost to Make at Least One Valid Path in a Grid (0-1 BFS); CSES: Flight Discount, High Score, Cycle Finding, Flight Routes (k shortest)

### 4.4 Disjoint Set Union (Union-Find)
- **Core idea:** Maintain components under merges in near-O(1) per operation.
- **Understand deeply:** Path compression + union by size/rank. Inverse Ackermann intuition. DSU works **offline/incrementally**: it can't "un-merge" (know the offline-reverse trick: process deletions backwards as additions).
- 🟡 LC: Number of Provinces, Redundant Connection, Accounts Merge, Number of Connected Components in an Undirected Graph (Premium), Satisfiability of Equality Equations; CSES: Road Construction
- 🔴 LC: Swim in Rising Water (DSU version), Number of Islands II (Premium), Checking Existence of Edge Length Limited Paths (offline queries sorted by threshold)

### 4.5 Minimum Spanning Tree
- **Understand deeply:** Cut property (the lightest edge crossing any cut is in some MST). Kruskal = sort + DSU. Prim = Dijkstra-like.
- 🟡 LC: Min Cost to Connect All Points; CSES: Road Reparation
- 🔴 LC: Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree

### 4.6 Advanced Graph Structure
- **Bridges & articulation points** (Tarjan low-link): LC Critical Connections in a Network.
- **Strongly Connected Components** (Kosaraju or Tarjan): CSES Flight Routes Check, Planets and Kingdoms, Coin Collector (SCC condensation → DAG DP).
- **2-SAT** (SCC application): CSES Giant Pizza. *(CP-oriented; optional for interviews.)*
- **Eulerian path** (Hierholzer): LC Reconstruct Itinerary.
- **Functional graphs** (each node has one out-edge): CSES Planets Queries I (binary lifting preview).

### ✅ Phase 4 Exit Criteria
- [ ] Can write BFS, DFS, Dijkstra, DSU, topo sort from scratch in < 5 min each, and explain correctness.
- [ ] Given a problem, can state "nodes are ___, edges are ___, weights are ___" before choosing an algorithm.
- [ ] Solved ≥ 15 CSES Graph problems.
- [ ] **Blind test:** 5 unseen graph Mediums, ≥ 4 in ≤ 35 min each.

---

## Phase 5 — Greedy & Intervals (Weeks 19–20)

**Goal:** Greedy is easy to code and easy to get *wrong*. Learn to prove or disprove it.

### 5.1 Greedy
- **Core idea:** Make the locally best choice, provided you can prove it never hurts the global optimum.
- **Understand deeply:**
  - **Exchange argument:** take an optimal solution that differs from greedy; swap to make it agree with greedy without making it worse.
  - **Stays-ahead argument:** greedy is at least as good as any solution after every step.
  - Always try to **break your greedy with a counterexample** (small brute force + stress test). If you find one, it's probably DP.
  - Classic: sort by end time for activity selection; sort by deadline / ratio; "regret" greedy with a heap.
- **Self-check:** Why does "sort by end time" work for maximum non-overlapping intervals but "sort by start time" doesn't? Prove it.
- 🟢 LC: Assign Cookies, Lemonade Change
- 🟡 LC: Jump Game, Jump Game II, Gas Station, Hand of Straights, Partition Labels, Valid Parenthesis String, Boats to Save People; CSES: Movie Festival, Tasks and Deadlines, Stick Lengths
- 🔴 LC: Candy, Minimum Number of Refueling Stops (heap regret greedy), Course Schedule III, Minimum Cost to Hire K Workers; CSES: Movie Festival II

### 5.2 Intervals & Sweep Line
- **Core idea:** Sort events by coordinate; process starts and ends in order while maintaining active state.
- 🟡 LC: Merge Intervals, Insert Interval, Non-overlapping Intervals, Meeting Rooms II (Premium; alt: Minimum Number of Arrows to Burst Balloons), Car Pooling, My Calendar I
- 🔴 LC: Employee Free Time (Premium), The Skyline Problem, Minimum Interval to Include Each Query

### ✅ Phase 5 Exit Criteria
- [ ] For 5 greedy problems you've solved, you've written an exchange-argument proof in your journal.
- [ ] You've found at least one "obvious greedy" that's wrong (via stress test) and fixed it.

---

## Phase 6 — Dynamic Programming (Weeks 21–27)

**Goal:** Stop "recognising DP problems" and start **designing states**. This is the single most important phase for both MAANG and CP.

### 6.0 The DP Design Framework (use on every DP problem)
1. **Brute force recursion first.** Write the exponential recursive solution.
2. **State:** What *minimum* information determines the rest of the problem? (`dp[i]`, `dp[i][j]`, `dp[i][mask]`…). Fewer dimensions = faster.
3. **Meaning:** Write it in words: *"dp[i][j] = minimum cost to … using the first i items with j …"*. If you can't write this sentence, stop and think.
4. **Transition:** How does a state depend on smaller states? (Usually "what's the last/first decision?")
5. **Base cases.**
6. **Order:** Ensure dependencies are computed first (or memoize).
7. **Answer:** Which state(s) hold the final answer?
8. **Complexity:** #states × transition cost. Optimise if needed.

**Top-down vs bottom-up:** Learn both. Top-down (memoization) is easier to derive; bottom-up enables space optimisation and is faster. Always be able to convert one to the other.

### 6.1 1D / Linear DP
- 🟢 LC: Climbing Stairs, Min Cost Climbing Stairs, House Robber; AC DP: A (Frog 1), B (Frog 2)
- 🟡 LC: House Robber II, Decode Ways, Maximum Product Subarray, Word Break, Coin Change, Coin Change II (understand *why loop order* changes combinations vs permutations); AC DP: C (Vacation); CSES: Dice Combinations, Minimizing Coins, Coin Combinations I, Coin Combinations II, Removing Digits
- 🔴 LC: Best Time to Buy and Sell Stock III & IV, Best Time to Buy and Sell Stock with Cooldown (state machine DP)

### 6.2 Knapsack Family
- 0/1 knapsack, unbounded knapsack, bounded; subset sum; "swap value and weight dimension" when weights are huge (AC DP E).
- **Understand deeply:** Why iterating capacity *backwards* in 1D 0/1 knapsack prevents reusing an item.
- 🟡 AC DP: D (Knapsack 1), E (Knapsack 2); LC: Partition Equal Subset Sum, Target Sum, Last Stone Weight II, Ones and Zeroes; CSES: Book Shop, Money Sums
- 🔴 LC: Profitable Schemes; CSES: Two Sets II

### 6.3 Subsequence DP (LIS family)
- LIS O(n²) DP → O(n log n) with patience sorting (understand what the `tails` array *means*).
- 🟡 LC: Longest Increasing Subsequence, Number of Longest Increasing Subsequence, Largest Divisible Subset; CSES: Increasing Subsequence
- 🔴 LC: Russian Doll Envelopes, Minimum Number of Removals to Make Mountain Array

### 6.4 Grid DP
- 🟢 LC: Unique Paths, Minimum Path Sum
- 🟡 LC: Unique Paths II, Maximal Square, Triangle; AC DP: H (Grid 1); CSES: Grid Paths (DP version)
- 🔴 LC: Dungeon Game (why you must go *backwards*), Cherry Pickup (two walkers simultaneously = one state)

### 6.5 Two-String DP
- `dp[i][j]` over prefixes of two strings. LCS, Edit Distance, matching.
- 🟡 LC: Longest Common Subsequence, Edit Distance, Interleaving String, Delete Operation for Two Strings; AC DP: F (LCS, including reconstruction); CSES: Edit Distance
- 🔴 LC: Distinct Subsequences, Regular Expression Matching, Wildcard Matching, Shortest Common Supersequence

### 6.6 Interval DP
- `dp[l][r]` = answer for segment l..r; iterate by length. "Which element/split is processed last?"
- 🟡 LC: Longest Palindromic Subsequence, Palindromic Substrings (DP version), Minimum Cost Tree From Leaf Values; AC DP: L (Deque), N (Slimes); CSES: Removal Game
- 🔴 LC: Burst Balloons (think: which balloon bursts *last*), Strange Printer, Minimum Cost to Cut a Stick, Palindrome Partitioning II; CSES: Rectangle Cutting

### 6.7 DP on Trees
- Compute dp at node from children; often `dp[v][0/1]` (take / don't take). **Rerooting** for "answer for every node as root".
- 🟡 LC: House Robber III, Binary Tree Cameras; AC DP: P (Independent Set); CSES: Subordinates, Tree Matching, Tree Diameter
- 🔴 CSES: Tree Distances I, Tree Distances II (rerooting); AC DP: V (Subtree); LC: Sum of Distances in Tree

### 6.8 DP on DAGs & Graphs
- 🟡 AC DP: G (Longest Path); CSES: Longest Flight Route, Game Routes
- 🔴 CSES: Investigation (Dijkstra + DP on shortest-path DAG)

### 6.9 Bitmask DP
- State includes a subset as a bitmask. n ≤ 20. TSP-style `dp[mask][last]`.
- 🟡 LC: Partition to K Equal Sum Subsets, Can I Win, Shortest Path Visiting All Nodes; AC DP: O (Matching)
- 🔴 LC: Find the Shortest Superstring, Number of Ways to Wear Different Hats to Each Other; CSES: Elevator Rides, Counting Tilings (broken profile)

### 6.10 Digit DP
- Count numbers in [L, R] with a property: state = (position, tight, extra state…).
- 🔴 AC DP: S (Digit Sum); CSES: Counting Numbers; LC: Numbers At Most N Given Digit Set, Count Numbers with Unique Digits, Number of Digit One

### 6.11 Probability & Expected Value DP; Games
- 🔴 AC DP: I (Coins), J (Sushi: expected value with self-loop algebra), K (Stones: win/lose states); LC: Stone Game, Predict the Winner, Knight Probability in Chessboard

### 6.12 DP Optimisations (preview; deep dive in Phase 9)
- Prefix-sum optimisation of transitions: AC DP M (Candies)
- Monotonic deque optimisation: LC Constrained Subsequence Sum, Jump Game VI
- Segment-tree/Fenwick-optimised DP: AC DP Q (Flowers)
- Matrix exponentiation for linear recurrences: AC DP R (Walk)
- Convex Hull Trick: AC DP Z (Frog 3) *(stretch)*

### 🎯 The AtCoder Educational DP Contest (A–Z)
This 26-problem set is the best structured DP curriculum available. Aim to finish **A–P** in this phase and return for **Q–Z** after Phase 7.

### ✅ Phase 6 Exit Criteria
- [ ] For every DP you solve, your journal has the state written in words + transition.
- [ ] Can convert top-down ↔ bottom-up and do space optimisation.
- [ ] AC DP A–P solved, mostly without editorial.
- [ ] ≥ 15 CSES DP problems.
- [ ] **Blind test:** 5 unseen DP Mediums in ≤ 40 min each (≥ 4 solved), and 2 of 3 unseen DP Hards in ≤ 60 min.

---

## Phase 7 — Advanced Data Structures, Strings & Math (Weeks 28–33)

**Goal:** Tools for LC Hards and CF 1600–2000. Interviews occasionally ask these; CP requires them.

### 7.1 Bit Manipulation
- AND/OR/XOR properties; `x & (x-1)` clears lowest set bit; `x & -x` isolates it; iterating submasks `for (s = m; s; s = (s-1) & m)` (and why total over all masks is O(3ⁿ)).
- XOR tricks: a⊕a = 0; prefix XOR.
- **Think bit by bit:** many problems decompose independently per bit.
- 🟢 LC: Single Number, Number of 1 Bits, Counting Bits, Missing Number, Reverse Bits
- 🟡 LC: Sum of Two Integers, Single Number II, Subsets (bitmask version), Bitwise AND of Numbers Range; CSES: Range Xor Queries
- 🔴 LC: Maximum XOR of Two Numbers in an Array, Minimum One Bit Operations to Make Integers Zero

### 7.2 Number Theory
- Sieve of Eratosthenes (and *why* it's O(n log log n)); smallest-prime-factor sieve for fast factorisation.
- Fast modular exponentiation; modular inverse via Fermat (prime mod) or extended Euclid.
- Divisor counting/sum from factorisation.
- 🟡 LC: Count Primes, Pow(x, n); CSES: Exponentiation, Exponentiation II (Fermat's little theorem), Counting Divisors, Common Divisors
- 🔴 CSES: Sum of Divisors, Prime Multiples (inclusion–exclusion)

### 7.3 Combinatorics
- nCr mod p with precomputed factorials + inverse factorials; Pascal's triangle; stars and bars; inclusion–exclusion; derangements; Catalan numbers.
- 🟡 CSES: Binomial Coefficients, Creating Strings II, Distributing Apples, Christmas Party; LC: Unique Paths (combinatorial solution), Count Sorted Vowel Strings
- 🔴 LC: Count All Valid Pickup and Delivery Options, Number of Music Playlists; CSES: Bracket Sequences I

### 7.4 Fenwick Tree (Binary Indexed Tree)
- **Core idea:** Prefix sums with point updates in O(log n). Know *why* `i & -i` gives the responsibility range.
- Uses: dynamic prefix sums, counting inversions, "count of smaller elements" after coordinate compression.
- 🟡 LC: Range Sum Query - Mutable; CSES: Dynamic Range Sum Queries, Range Update Queries
- 🔴 LC: Count of Smaller Numbers After Self, Reverse Pairs, Create Sorted Array through Instructions; CSES: Salary Queries (offline + compression)

### 7.5 Segment Tree
- **Core idea:** Binary tree over ranges; any **associative** combine (sum, min, max, gcd, custom struct). Point update + range query O(log n). **Lazy propagation** for range updates.
- **Understand deeply:** What node state to store and how two children combine, e.g. for "max subarray sum in range" you store (sum, best prefix, best suffix, best). Designing that merge *is* the skill.
- 🟡 CSES: Dynamic Range Minimum Queries, Hotel Queries (descend the tree), List Removals; LC: Range Sum Query - Mutable (segment tree version)
- 🔴 CSES: Prefix Sum Queries, Pizzeria Queries, Range Updates and Sums (lazy), Polynomial Queries; LC: Falling Squares, Range Module, My Calendar III; CF EDU → *Segment Tree* course (Parts 1 & 2: excellent)

### 7.6 Sparse Table
- O(1) range min/max on static arrays after O(n log n) preprocessing (idempotent operations only, know why).
- 🟡 CSES: Static Range Minimum Queries

### 7.7 String Algorithms
- **Rolling hash** (polynomial hashing, double mod or random base to resist collisions/hacks).
- **KMP prefix function**: understand `π[i]` = longest proper prefix that's also a suffix of s[0..i].
- **Z-function**.
- **Manacher** (longest palindrome in O(n)): CP-oriented.
- 🟡 LC: Find the Index of the First Occurrence in a String (implement KMP), Repeated Substring Pattern, Shortest Palindrome; CSES: String Matching, Finding Borders, Finding Periods
- 🔴 LC: Longest Duplicate Substring (binary search + rolling hash), Longest Happy Prefix; CSES: Minimal Rotation, Longest Palindrome, Word Combinations (trie + DP)

### 7.8 Trees: LCA, Binary Lifting, Euler Tour
- **Binary lifting:** `up[v][k]` = 2ᵏ-th ancestor. LCA in O(log n). Distance = depth[u] + depth[v] − 2·depth[lca].
- **Euler tour / flattening:** a subtree becomes a contiguous range, so subtree queries become range queries (combine with Fenwick/segment tree).
- 🟡 LC: Kth Ancestor of a Tree Node; CSES: Company Queries I, Company Queries II, Distance Queries
- 🔴 CSES: Subtree Queries, Path Queries, Counting Paths, Distinct Colors (small-to-large merging)

### 7.9 Other Must-Knows
- **Coordinate compression.**
- **Meet in the middle** (n ≤ 40): CSES Meet in the Middle; LC Closest Subsequence Sum.
- **Matrix exponentiation** (linear recurrences in O(k³ log n)): CSES Fibonacci Numbers, Throwing Dice, Graph Paths I.
- **Game theory** (Sprague-Grundy, Nim): CSES Nim Game I, Stick Game; LC Stone Game series.
- **Ordered set / policy-based data structures** (`__gnu_pbds`) in C++: order statistics.

### ✅ Phase 7 Exit Criteria
- [ ] Can write Fenwick, segment tree (with lazy), sparse table, KMP, binary lifting from understanding.
- [ ] Can design a custom segment-tree node for a new problem.
- [ ] AC DP contest fully done (A–Z, stretch: Z) or ≥ 22/26.
- [ ] ≥ 120 CSES problems solved total.

---

## Phase 8 — Interview Mastery (MAANG)

Start **light mock interviews from week ~20**; go intensive in weeks 30–36. Knowing DSA isn't enough. You must *perform* it under time pressure while talking.

### 8.1 The 45-Minute Interview Structure
| Time | What you do |
|---|---|
| 0–5 min | Restate problem, ask clarifying questions (input size, duplicates, negatives, empty input, output format) |
| 5–8 min | Walk through an example; state brute force + complexity |
| 8–15 min | Discuss optimised approach; get interviewer buy-in **before** coding |
| 15–35 min | Code cleanly, narrating key decisions |
| 35–42 min | Dry-run on example + edge cases; fix bugs yourself |
| 42–45 min | Complexity analysis; mention trade-offs/follow-ups |

### 8.2 What interviewers actually grade
1. **Problem solving:** Did you reason towards the solution, or jump to a memorised one?
2. **Communication:** Could they follow your thinking? Did you take hints well?
3. **Coding:** Clean, correct, idiomatic; good names; no giant monolith.
4. **Verification:** Did you test and catch your own bugs?

Memorised solutions often *fail* signal #1: interviewers notice when you can't explain why your approach works, and follow-ups ("what if the array is a stream?", "what if values can be negative?") expose it immediately. This is why this guide insists on understanding.

### 8.3 Interview Practice Plan
- **Curated lists for gap-checking (not as primary curriculum):** NeetCode 150, Blind 75, LeetCode Top Interview 150. After Phases 2–6, run through these; anything you can't solve in 30 min points back to a phase to revisit.
- **LeetCode weekly + biweekly contests:** every week from Phase 3 onward. Target: consistently solving 3/4, then 4/4.
- **Mock interviews:** at least **10–15** with humans (peers, friends, or mock-interview platforms). Rotate interviewer/interviewee; interviewing others teaches you what clarity looks like.
- **Speed drills:** 2 Mediums in 45 min, talking out loud, timer on.
- **Company-tagged problems:** in the last 3–4 weeks before a specific company's interviews (LeetCode Premium's company tags are useful here).

### 8.4 Don't neglect
- **Behavioral rounds:** prepare 6–8 STAR stories (conflict, failure, leadership, ambiguity, impact). Amazon in particular weighs its Leadership Principles heavily.
- **System design / LLD** (for SDE-2+ roles): a separate track, outside this guide's scope, but plan for it if you have 2+ years of experience.

### ✅ Phase 8 Exit Criteria (you are MAANG-ready when…)
- [ ] Solve unseen LC Mediums in ≤ 25 min and most Hards in ≤ 45 min, talking out loud.
- [ ] LeetCode contest: consistently 3+/4 problems.
- [ ] ≥ 10 mock interviews done with passing feedback on communication.
- [ ] Can answer "why does this work?" and "what if…?" follow-ups for any problem you solve.

---

## Phase 9 — Competitive Programming Track

Begin **lightly in week ~6** (one Div. 3 / Div. 4 or AtCoder Beginner Contest per week). After Phase 7, CP becomes your main training.

### 9.1 Why CP makes you top 1%
Interviews test pattern breadth; CP trains **observation and creativity**: finding the insight in problems you've never seen. A solid Codeforces Expert (1600+) typically finds MAANG interview problems comfortable. **Master (2100+)** is roughly top 1–2% of active rated users.

### 9.2 Codeforces rating bands & what to learn in each

| Band | Rating | Focus topics | Training rating range |
|---|---|---|---|
| Newbie → Pupil | < 1200 → 1200 | Implementation, simulation, basic math, sorting, brute force, simple greedy, simple constructive | 800–1300 |
| Pupil → Specialist | 1200 → 1400 | Binary search, two pointers, prefix sums, basic DP, BFS/DFS, bitmasks, number theory basics (gcd, primes, mod) | 1200–1500 |
| Specialist → Expert | 1400 → 1600 | DSU, Dijkstra, more DP, combinatorics, constructive algorithms, greedy proofs, interactive problems | 1400–1800 |
| Expert → Candidate Master | 1600 → 1900 | Segment trees, Fenwick, DP variety (bitmask, tree, digit), LCA/binary lifting, hashing, game theory, harder constructives | 1700–2100 |
| CM → Master | 1900 → 2100 | Lazy segment tree, DP optimisations (prefix/deque/CHT), probability & expected value, MST/DSU tricks, small-to-large, Euler tour, harder math | 1900–2300 |
| Master → Grandmaster | 2100 → 2400+ | HLD, centroid decomposition, flows/matching, FFT/NTT, persistent DS, sqrt decomposition & Mo's, divide-and-conquer DP, Knuth, convex hull, advanced constructives | 2100–2600 |

> Ratings move in steps, not smoothly. Plateaus of 1–3 months are **normal**. Keep upsolving.

### 9.3 Training method (the "rating + 200" rule)
- **Main practice:** problems rated **your rating + 100 to + 300**. Too easy = no growth; too hard = no progress. Use the CF problemset filter by rating.
- **Ratio:** ~70% at the "struggle" level, ~30% slightly easier for speed.
- **Don't filter by tag** after the basics, because in contests you won't know the tag. Hide tags in CF settings.
- **Upsolve every contest:** at least the first problem you couldn't solve.
- **Virtual contests:** if no live contest this week, do an old one under timed conditions.
- **Read top solutions** after solving: learn cleaner implementations and alternative ideas.

### 9.4 Weekly CP routine (once in CP-focus mode)
- 2 live contests (CF Div. 2 / Div. 3, AtCoder ABC/ARC)
- Upsolve 2–3 problems from those contests
- 10–15 problems at rating + 200 (hidden tags)
- 1 new topic studied deeply (from the band table) with 5–8 problems on it

### 9.5 Contest strategy
- Read **A, B, C** quickly first; solve in order unless one is clearly easier.
- Before coding: test your idea on the samples **by hand**.
- On WA: don't resubmit blindly. Re-read the statement (most WAs are misreads), check overflow, edge cases (n = 1), then stress test.
- If stuck > 20–25 min, read the next problem; it may be easier for you.
- Never let one contest's result affect you; rating is a long-run average.

### 9.6 Advanced topic resources (for 1900+)
- **cp-algorithms.com:** reference for nearly every algorithm.
- **USACO Guide (Gold, Platinum, Advanced sections):** best structured progression with curated problems.
- **Codeforces EDU section:** Segment Tree, DSU, Two Pointers, Binary Search, Suffix Array courses.
- **CSES "Advanced Techniques" and "Additional Problems" sections.**

### ✅ CP Milestones
- [ ] Pupil (1200): fluent implementation, Div. 2 A+B reliably
- [ ] Specialist (1400): Div. 2 A+B+C often
- [ ] Expert (1600): Div. 2 C reliably, D sometimes ← **MAANG becomes comfortable here**
- [ ] Candidate Master (1900): Div. 2 D reliably, E sometimes
- [ ] Master (2100): Div. 2 E/F, Div. 1 B/C ← **top ~1–2%**

---

## Weekly Schedule Template

Assuming ~18 hrs/week. Adjust proportionally.

| Day | Session (2–3 hrs weekdays, 4–5 hrs weekends) |
|---|---|
| Mon | **Learn**: study current topic deeply (theory, invariants, proofs, implement once from scratch) |
| Tue | **Practice**: 🟢 + 🟡 problems on current topic |
| Wed | **Practice**: 🟡 problems + 1 🔴; journal entries |
| Thu | **Practice**: 🔴 problems; **re-solves** due today |
| Fri | **Mixed review**: 3–4 problems from *previous* phases (random) |
| Sat | **Contest**: LeetCode weekly / CF / AtCoder ABC + **upsolve** |
| Sun | **Weekly review** (§4.5) + LeetCode biweekly / virtual contest; light day |

**Daily rule:** every session ends with journal entries. A problem without a written key insight is half-learned.

---

## Milestone Checkpoints

| When | Checkpoint |
|---|---|
| End of Month 1 | Phase 1 done; Phase 2 halfway; first CF/AC contest attempted |
| End of Month 2 | Phase 2 done; ~100 meaningful problems solved; LC Mediums in core topics feel approachable |
| End of Month 3 | Phase 3 done; LC contests: 2/4 consistently |
| End of Month 4 | Phase 4–5 done; CF Pupil+ |
| End of Month 6 | Phase 6 done; LC contests 3/4; CF Specialist range; NeetCode 150 gap-check ≥ 80% solvable |
| End of Month 8 | Phase 7 done; mocks complete; **apply to MAANG**; CF ~Expert |
| Month 9–12+ | CP-focus mode; CF Expert → Candidate Master |
| Year 2 | Master (2100+) with consistent practice |

**Total problem count you'll end up with by month 8:** ~400–500. But what matters is the **journal**, not the count. 400 understood problems beat 1500 skimmed ones.

---

## Resources (curated, minimal)

Too many resources is a form of procrastination. Use these:

### Primary learning
- **Competitive Programmer's Handbook** (Antti Laaksonen): free PDF; concise and pairs perfectly with CSES.
- **cp-algorithms.com:** reference for every algorithm in Phases 4–9.
- **USACO Guide** (usaco.guide): structured topic-by-topic progression with explanations and problems.
- **Introduction to Algorithms (CLRS):** for deep proofs when you want rigour (use as reference, not cover to cover).

### Practice platforms
- **CSES Problem Set:** the backbone of this guide; classic problems per topic.
- **LeetCode:** interview patterns and weekly contests.
- **AtCoder:** Educational DP Contest; ABC contests have excellent, clean problems for learning.
- **Codeforces:** CP rating, EDU section, problemset filtered by rating.

### Video (for intuition when text isn't clicking)
- **Errichto** (YouTube): CP thinking and techniques.
- **William Fiset** (YouTube): graph algorithms and data structures.
- **NeetCode** (YouTube): interview problem walk-throughs. Watch *after* attempting, never before.

---

## Mistakes That Keep People Average

1. **Reading solutions after 5 minutes.** You train recognition, not problem solving.
2. **Never revisiting problems.** Without re-solves, 70% fades within weeks.
3. **Counting problems instead of insights.** "500 solved" means nothing; "can derive 30 techniques from first principles" means everything.
4. **Only doing problems you can solve.** Comfort is the enemy. Stay at the edge.
5. **Tag-filtered practice forever.** In interviews and contests, recognising *which* technique applies is half the problem.
6. **Skipping proofs for greedy/DP.** You'll write wrong greedy solutions with full confidence.
7. **Copying templates.** You'll be lost when a problem needs a modified version.
8. **Not upsolving contests.** The problems just beyond your reach are exactly the ones you need.
9. **Switching resources constantly.** Pick this guide's set and finish it.
10. **Ignoring speed & communication** until the week before interviews.
11. **Burnout.** Consistency over intensity. 2 focused hours daily beats 10-hour weekend binges. Take one lighter day per week.

---

## Appendix: Templates & Scripts

### A. Binary search template (invariant-based)
```cpp
// Find the smallest x in [lo, hi] such that good(x) is true.
// Invariant: good(lo-1) is false (conceptually), good(hi) is true.
long long lo = LOW - 1, hi = HIGH;   // lo: always "bad", hi: always "good"
while (hi - lo > 1) {
    long long mid = lo + (hi - lo) / 2;
    if (good(mid)) hi = mid;
    else lo = mid;
}
// answer = hi
```
Understand *why* this terminates and why `hi` is the answer. Then never memorise another variant.

### B. Problem-journal template
See §4.1.

### C. Stress-testing script (Linux/macOS bash)
Write three programs: `sol.cpp` (your solution), `brute.cpp` (slow but obviously correct), `gen.cpp` (random small test generator using the seed passed as an argument).

```bash
#!/bin/bash
# stress.sh — finds a failing test case automatically
g++ -O2 -std=c++17 sol.cpp   -o sol
g++ -O2 -std=c++17 brute.cpp -o brute
g++ -O2 -std=c++17 gen.cpp   -o gen

for ((i = 1; i <= 1000; i++)); do
    ./gen $i > input.txt
    ./sol   < input.txt > out1.txt
    ./brute < input.txt > out2.txt
    if ! cmp -s out1.txt out2.txt; then
        echo "Mismatch on test $i"
        echo "--- input ---";  cat input.txt
        echo "--- sol ---";    cat out1.txt
        echo "--- brute ---";  cat out2.txt
        exit 1
    fi
done
echo "All tests passed"
```

Example `gen.cpp`:
```cpp
#include <bits/stdc++.h>
using namespace std;
int main(int argc, char* argv[]) {
    mt19937 rng(atoi(argv[1]));
    auto rnd = [&](int a, int b) { return uniform_int_distribution<int>(a, b)(rng); };
    int n = rnd(1, 8);                 // keep tests SMALL so failures are readable
    cout << n << "\n";
    for (int i = 0; i < n; i++) cout << rnd(-10, 10) << " \n"[i == n - 1];
}
```

### D. C++ contest starter
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;

void solve() {
    // read input, compute, print
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t = 1;
    // cin >> t;   // uncomment for multi-test problems
    while (t--) solve();
}
```

### E. Templates to write yourself (check off when written + tested on a judge)
- [ ] Binary search (index & on answer)
- [ ] Merge sort + inversion count
- [ ] BFS / multi-source BFS / 0-1 BFS
- [ ] DFS (recursive + iterative), cycle detection (directed & undirected)
- [ ] Topological sort (Kahn + DFS)
- [ ] Dijkstra
- [ ] Bellman-Ford, Floyd-Warshall
- [ ] DSU (path compression + union by size)
- [ ] Kruskal
- [ ] Tarjan bridges / articulation points, SCC (Kosaraju or Tarjan)
- [ ] Binary heap (once, for understanding)
- [ ] Trie (string + binary)
- [ ] Fenwick tree
- [ ] Segment tree (point update) + lazy segment tree
- [ ] Sparse table
- [ ] Sieve + SPF factorisation
- [ ] Modular exponentiation, modular inverse, nCr with factorials
- [ ] KMP prefix function, Z-function, rolling hash
- [ ] Binary lifting LCA
- [ ] Matrix exponentiation

---

## Final Word

Mastery isn't about how many problems you've *seen*. It's how many you can **solve that you've never seen**. Every phase here is built to grow that one ability:

> **Brute force → spot the redundancy → choose a tool *because of an observation* → prove it → code it → reflect.**

Follow the phases in order, respect the exit criteria, keep the journal, re-solve what you failed, and upsolve every contest. Do that consistently for a year and top 1% stops being a goal and becomes a side effect.

Good luck. Start with Phase 1, today. 🚀
