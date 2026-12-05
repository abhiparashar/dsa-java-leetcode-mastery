# 00: Pattern Recognition for Topics 1–4
### *How to know which technique a problem needs, before you write a line of code*

> Most people who "know" sliding window still fail interviews because they can't tell, on a **new** problem, that it *is* a sliding window problem, or that it looks like one but isn't. Recognition is a separate skill from implementation, and it's trained differently: by **contrast** and by **untagged drills**.

**Use this file:**
- **once before** the four lessons, for the big picture;
- **again after each lesson**, re-doing the look-alike pairs and drills for that topic;
- **weekly** during the rest of Phase 2, as a 20-minute recognition workout.

---

## 1. Keywords are hints, properties are proof

Beginners recognise problems by **keywords**: "substring → sliding window". That works until a problem says "substring" but has a condition that isn't monotone, and the window silently gives wrong answers.

Strong engineers recognise by **properties**: *"this technique is correct because the problem has property P."* Every technique in topics 1–4 depends on one property:

| Technique | Required property | One-line check |
|---|---|---|
| **Hashing** | The inner loop searches the past for a *specific* value (or a value derivable from the current one) | "For each element, I'm looking for exactly one thing I may have seen." |
| **Prefix sum** | The quantity over a range is a *difference* of two prefixes (sum, XOR, count) | "Range answer = F(r) − F(l) for some running F." |
| **Two pointers** | Order (sorted or symmetric) lets one comparison *discard* a whole group of candidates | "If this comparison fails, every pair with this element fails too." |
| **Sliding window** | Validity is *monotone* in the window: shrink-safe (longest/count) or grow-safe (shortest) | "If a window is valid, any smaller (or larger) one with the same right end is valid." |

> **Rule:** never commit to a technique until you can say its property sentence about *this* problem. If you can't, you're pattern-matching on keywords.

---

## 2. The first 3 questions (ask them on every problem, in order)

### Q0. What do the constraints allow?
| n | Allowed | So… |
|---|---|---|
| ≤ 10³ | O(n²) | brute force over pairs may be fine, so look for a simple solution |
| ≤ 10⁵ – 10⁶ | O(n) or O(n log n) | pairs are forbidden: you need hashing, prefix sums, pointers, window or sorting |

And read the **value constraints**. They often decide the technique:
| Value clue | What it suggests |
|---|---|
| all values ≥ 0 or ≥ 1 | sums/products grow with the window → **window-friendly** |
| values can be negative | window on sums is **unsafe** → prefix sums |
| values in `[1, n]` | **index as hash** (O(1) space possible) |
| lowercase letters only | `int[26]` instead of a HashMap |
| "the array is sorted" | **two pointers** or binary search, almost certainly |

### Q1. Contiguous or not?
- **Contiguous** (subarray, substring, "consecutive positions") → prefix sum or sliding window.
- **Not contiguous** (pairs, triplets, subsets of values, any order) → hashing or sort + two pointers.
- ⚠️ "Consecutive **values**" (128) is *not* contiguous positions → hashing.

### Q2. What does the brute force's inner loop do?
Write the O(n²) brute force in your head, then name the waste:
| Inner loop is… | Technique that removes it |
|---|---|
| searching earlier elements for one specific value | **hashing** |
| re-adding a range sum from scratch | **prefix sum** |
| testing pairs, where order could rule many out at once | **two pointers** |
| re-evaluating overlapping windows from scratch | **sliding window** |

Then check the **property sentence** from section 1. If it holds, go.

---

## 3. Clue → technique cheat sheet

| If the problem says… | Think | Why | Watch out |
|---|---|---|---|
| "two numbers sum to target", unsorted, return indices | **hashing** (complement) | search → lookup | check before insert |
| same, but **sorted** or O(1) space | **two pointers** | sorted order eliminates | 1-based indices? |
| "**subarray** sum **equals** k", negatives allowed | **prefix + hashmap (counts)** | sum = P[j] − P[i]; exact value | seed `{0: 1}` |
| "subarray sum **≥ / ≤** k", **all positive** | **sliding window** | monotone sum | shortest vs longest template |
| "subarray sum ≥ k", **negatives** | **prefix + monotonic deque** | window breaks | topic 8 |
| "**divisible by** k" (subarray) | **prefix remainders** | P[j] ≡ P[i] (mod k) | Java negative `%` |
| "equal number of 0s and 1s / balanced" | **prefix with ±1, first index** | equal count ⇔ sum 0 | seed `{0: −1}` |
| "longest substring with **at most** K / no repeats" | **sliding window (longest)** | shrink-safe | `while` invalid, then record |
| "**exactly** K distinct / exactly K odd" | **atMost(K) − atMost(K−1)**, or prefix counts | "exactly" isn't monotone | k−1 = 0 edge case |
| "number of subarrays where [monotone condition]" | **window counting** `+= r − l + 1` | all starts in [l, r] valid | |
| "window of **fixed size k**" | **fixed window** | add right, drop left | first window setup |
| "smallest window containing all of t" | **window (shortest) + missing counter** | covering is grow-safe | substring once at the end |
| "find all anagrams/permutations of p **in** s" | **fixed window + counts** | contiguous, length = |p| | matches counter |
| "group / bucket items that are equivalent" | **canonical key → HashMap** | equal key ⇔ equivalent | unambiguous key encoding |
| "top k most frequent" | **count + bucket sort** (or heap) | frequency ≤ n | heap if streaming |
| "longest run of consecutive **values**" | **HashSet, start-of-run** | O(1) membership | iterate the set |
| "values in [1, n], O(1) space, missing / duplicate" | **index as hash / cyclic sort** | array is its own table | duplicates → loop guard |
| "majority / appears more than n/k times", O(1) space | **Boyer–Moore / Misra–Gries** | cancellation | verify candidates |
| "answer at i depends on left side and right side" | **two passes (prefix + suffix)** | precompute both | O(1) space trick |
| "many range-sum queries, static array" | **prefix sum** | O(1) per query | n+1 convention |
| "many range **updates**, then read everything" | **difference array** | inverse of prefix | `r + 1` slot |
| "sub-rectangle sums / count submatrices" | **2D prefix**, or fix 2 rows → 1D | inclusion–exclusion | transpose if needed |
| "triplets / quadruplets with sum …", unique | **sort + two pointers** | reduce to sorted Two Sum | dedupe, `long` sums |
| "in place", "O(1) extra space", "remove / move / compact" | **read/write pointers** | invariant on `[0, write)` | stable order? |
| "palindrome" (check) | **converging pointers** | symmetry | skip rules |
| "sort 0/1/2 in one pass", "partition around pivot" | **3-way partition** | region invariants | don't advance mid on swap with high |
| "merge two sorted …", "is subsequence" | **two sequences** | both ordered | merge from the back if in place |
| "take from **both ends**, minimise/maximise" | **invert → middle window** | ends removed ⇔ middle kept | positivity needed |
| "insert/delete/getRandom in O(1)" | **array + hashmap** | swap-with-last delete | update order on delete |

---

## 4. Look-alike pairs: train by contrast

Each pair *looks* the same. One detail changes the technique. **Cover the right column, decide yourself, then check.**

| Pair | Looks like | The deciding detail | Technique A | Technique B |
|---|---|---|---|---|
| **1** Two Sum vs **167** Two Sum II | pair with sum target | **sorted** input, O(1) space asked | hashing | two pointers |
| **209** Min Size Subarray Sum vs **862** Shortest Subarray with Sum ≥ K | shortest subarray with sum ≥ k | **negatives allowed** in 862 | sliding window | prefix + monotonic deque |
| **560** Subarray Sum = K vs **713** Product < K | count subarrays | **equality + negatives** vs **inequality + positives** | prefix + hashmap | window counting |
| **3** Longest No-Repeat vs **992** Exactly K Distinct | substring/subarray + distinct values | **"at most"** (monotone) vs **"exactly"** (not) | window (longest) | atMost(K) − atMost(K−1) |
| **525** Contiguous Array vs **1004** Max Consecutive Ones III | binary array, longest subarray | **"equal counts"** (exact balance) vs **"at most k zeros"** (monotone) | prefix ±1, first index | sliding window |
| **523** Continuous Subarray Sum vs **974** Sums Divisible by K | sums divisible by k | **"exists, length ≥ 2"** vs **"count all"** | remainder → **first index** | remainder → **frequency** |
| **438** Find All Anagrams vs **49** Group Anagrams | anagrams | **substring of one string** vs **separate words** | fixed window + counts | canonical key |
| **128** Longest Consecutive Sequence vs **674** Longest Continuous Increasing Subsequence | longest "consecutive" | **values** vs **positions** | HashSet start-of-run | single linear scan |
| **15** 3Sum vs **1** Two Sum | k numbers summing to target | **unique value tuples** (no indices needed) vs **indices** | sort + two pointers | hashing |
| **11** Container With Most Water vs **42** Trapping Rain Water | bars and water | **choose one pair** vs **sum over every position** | converging pointers, discard shorter | per-position min(leftMax, rightMax) |
| **643** Max Average Subarray vs **239** Sliding Window Maximum | fixed window, best value | **sum** (invertible) vs **max** (not invertible) | running sum | monotonic deque |
| **209** Min Size Subarray Sum vs **1658** Reduce X to Zero | sums of positive numbers | contiguous **middle** vs elements from **both ends** | window directly | invert: longest middle = total − x |
| **930** Binary Subarrays With Sum vs **560** Subarray Sum = K | count subarrays with sum = goal | values are **0/1** (non-negative) | prefix *or* atMost window | prefix only |
| **283** Move Zeroes vs **75** Sort Colors | rearrange in place | **2 groups** vs **3 groups** | read/write pointers | 3-way partition |
| **303** Range Sum Query vs **1109** Flight Bookings | ranges on an array | **range queries** vs **range updates** | prefix sum | difference array |

**After each pair, write in your journal:** *"The detail that decides it is ___."* That sentence is what you'll recall in an interview.

---

## 5. Recognition drills (30 untagged statements)

**Rules:** for each statement, write **(a) the technique** and **(b) the property sentence** that justifies it. Don't solve, just recognise. **Target: under 60 seconds each.** Check answers only after finishing a block of 10.

### Block A
1. Count contiguous subarrays whose sum is exactly k. Values range from −1000 to 1000.
2. Given a string, find the length of the longest substring with at most two distinct characters.
3. A sorted array; find two numbers that add up to target using O(1) extra space.
4. An unsorted array; return the indices of two numbers that add up to target.
5. An array of positive integers; find the smallest length of a contiguous subarray whose sum is ≥ target.
6. An array of integers that may be negative; find the smallest length of a contiguous subarray whose sum is ≥ k.
7. A binary array; find the longest contiguous subarray with an equal number of 0s and 1s.
8. A binary array; find the longest run of 1s if you may flip at most k zeros.
9. Count contiguous subarrays whose sum is divisible by k (values may be negative).
10. Count contiguous subarrays containing exactly k odd numbers.

<details><summary>Block A answers</summary>

1. **Prefix sum + hashmap (counts)**: exact sum with negatives; sum(i..j) = P[j] − P[i]. *(LC 560)*
2. **Sliding window (longest)**: "at most 2 distinct" is shrink-safe. *(LC 159 🔒 / same as 904)*
3. **Two pointers**: sorted, so a too-small sum discards the left element entirely. *(LC 167)*
4. **Hashing**: the inner loop searches the past for target − x. *(LC 1)*
5. **Sliding window (shortest)**: positive numbers, so "sum ≥ target" is grow-safe. *(LC 209)*
6. **Prefix sum + monotonic deque**: negatives break the window's monotonicity. *(LC 862)*
7. **Prefix sum with ±1, first index**: equal counts ⇔ balance 0 ⇔ two equal prefixes. *(LC 525)*
8. **Sliding window (longest)**: "at most k zeros" is shrink-safe. *(LC 1004)*
9. **Prefix remainders + counts**: P[j] ≡ P[i] (mod k); normalise negative `%`. *(LC 974)*
10. **Prefix counts of odds + hashmap**, or **atMost(k) − atMost(k−1)** windows: "exactly" isn't monotone. *(LC 1248)*
</details>

### Block B
11. In a sorted array, remove duplicates in place so each value appears at most twice.
12. Find all unique triplets that sum to zero.
13. Group a list of words so that anagrams are together.
14. Return all start indices in s where a permutation of p begins.
15. An unsorted array; return the length of the longest run of consecutive integers, in O(n).
16. Answer many queries "sum of elements from index i to j" on an array that never changes.
17. Apply many operations "add v to every element from l to r", then output the final array.
18. Pick two vertical lines that hold the most water.
19. Find the smallest missing positive integer in O(n) time and O(1) extra space.
20. Sort an array containing only 0s, 1s and 2s in a single pass.

<details><summary>Block B answers</summary>

11. **Read/write pointers**: `[0, write)` is the result; the incoming x is a 3rd copy iff `a[write−2] == x`. *(LC 80)*
12. **Sort + two pointers**: fix one, sorted Two Sum for the rest; sorting makes dedupe easy. *(LC 15)*
13. **Canonical key → HashMap**: anagrams share a sorted-letters or count signature. *(LC 49)*
14. **Fixed sliding window + counts**: contiguous, window length = |p|. *(LC 438)*
15. **HashSet, start-of-run**: consecutive *values*, not positions; O(1) membership. *(LC 128)*
16. **Prefix sum**: range = P[j+1] − P[i]. *(LC 303)*
17. **Difference array**: range updates become two point updates, then one prefix pass. *(LC 1109 / 370 🔒)*
18. **Converging two pointers**: moving the shorter line discards all its remaining pairs. *(LC 11)*
19. **Index as hash (cyclic sort)**: answer ∈ [1, n+1]; values fit the array's own slots. *(LC 41)*
20. **3-way partition (Dutch flag)**: region invariants for 0s / 1s / unknown / 2s. *(LC 75)*
</details>

### Block C
21. You may remove elements from either end of an array of positive integers; minimise removals so the removed sum is exactly x.
22. Count contiguous subarrays whose product is less than k (all values are positive integers).
23. Find the shortest substring of s that contains every character of t (with multiplicity).
24. Return the k most frequent elements, faster than O(n log n).
25. Replace every element with the product of all other elements, without using division.
26. Design a set supporting insert, delete and getRandom, all in average O(1).
27. Count the number of sub-rectangles of a matrix whose sum equals target.
28. Check whether s is a subsequence of t, for a billion different strings s against the same t.
29. Count contiguous subarrays that contain exactly k distinct integers.
30. Find the maximum sum of any contiguous subarray of length exactly k.

<details><summary>Block C answers</summary>

21. **Invert → longest middle window** with sum total − x: positives make the window monotone. *(LC 1658)*
22. **Sliding window counting**: product grows with the window; add `r − l + 1`. *(LC 713)*
23. **Sliding window (shortest) + missing counter**: covering t is grow-safe. *(LC 76)*
24. **Hash counts + bucket sort** (frequency ≤ n), or a size-k heap if streaming. *(LC 347)*
25. **Two passes (left products, right products)**: answer at i = left(i) × right(i). *(LC 238)*
26. **ArrayList + HashMap value→index**: delete by swapping with the last element. *(LC 380)*
27. **Fix two rows → column sums → 1D "subarray sum = target"** (prefix + hashmap). *(LC 1074)*
28. **Preprocess t: positions per letter + binary search**: queries repeat, so preprocess the static side. *(LC 392 follow-up)*
29. **atMost(k) − atMost(k−1)** windows: "exactly" isn't monotone, "at most" is. *(LC 992)*
30. **Fixed sliding window**: add the new right, drop the old left. *(LC 643 style)*
</details>

**Scoring:** 27+/30 → your recognition is solid. Below 24 → redo section 4 and re-take the drills in 3 days (shuffle the order).

---

## 6. When two techniques both work: choosing well

Sometimes more than one technique is correct. Choosing *deliberately*, and saying why, is a senior signal.

| Problem | Options | How to choose |
|---|---|---|
| 1 Two Sum | hashing O(n)/O(n) vs sort + pointers O(n log n)/O(1) | need indices → hashing; memory-bound or already sorted → pointers |
| 930 Binary Subarrays With Sum | prefix + hashmap vs atMost windows | both O(n); window is O(1) space |
| 1679 Max Number of K-Sum Pairs | hash counts vs sort + pointers | same trade-off as Two Sum |
| 42 Trapping Rain Water | prefix/suffix max arrays vs two pointers vs monotonic stack | arrays are easiest to explain; pointers are O(1) space; the stack generalises to "water by layers" |
| 347 Top K Frequent | bucket vs heap vs quickselect | batch → bucket; stream → heap; memory-tight → quickselect |

**Interview move:** state the simpler correct option first, mention the alternative and its trade-off in one sentence, and let the interviewer pick. That shows judgement, not just knowledge.

---

## 7. How to keep training recognition

1. **Property sentence, every time.** Before coding any problem, write its one-line property sentence (section 1) in a comment.
2. **Trigger journal.** After every problem, add one line: *"Clue in the statement → technique, because …"*. Review it weekly; it becomes your personal cheat sheet.
3. **Untagged practice.** In LeetCode settings, hide tags. In the problem list, filter by topic only when *learning* a topic; for review, use random problems.
4. **Contrast hunting.** When you solve a problem, ask: *"What one change to this problem would break my technique?"* (e.g. "add negative numbers", "change 'at most' to 'exactly'", "unsort the input"). Then work out what you'd use instead.
5. **Weekly 20-minute drill.** Take 10 random Mediums from topics 1–4; spend 1 minute each naming technique + property. Solve only the ones you got wrong.

**Back to:** [Phase 2 overview](README.md) · **Start:** [Topic 1: Arrays & Hashing →](01-arrays-hashing.md)
