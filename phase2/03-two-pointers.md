# Topic 3: Two Pointers
### *Every move eliminates candidates*

**By the end of this lesson you will:**
- understand the **elimination argument** that makes two pointers correct, so you can *prove* each move instead of guessing;
- know the 4 families (converging, read/write, two sequences, partition) and their templates;
- solve 3Sum / 4Sum without duplicate bugs, Dutch National Flag with exact invariants, and Trapping Rain Water with a real proof.

---

## 1. First principles: why two pointers works

### 1.1 Picture every pair as a grid
Take sorted Two Sum: find `i < j` with `a[i] + a[j] = target` in a sorted array. All candidate pairs form a grid:

```
            j →   0    1    2    3    4
        a[j] =    1    3    4    6    9
 i  a[i]
 0   1          ·   4    5    7   10
 1   3              ·    7    9   12
 2   4                   ·   10   13
 3   6                        ·   15
```
Brute force inspects every cell: O(n²).

### 1.2 One comparison can eliminate a whole row or column
Start at the corner `(i = 0, j = n−1)`, target = 10:
- `a[0] + a[4] = 1 + 9 = 10`. Found.

Suppose target = 8 instead:
- `a[0] + a[4] = 10 > 8`. Because the array is sorted, `a[4]` paired with **any** `a[i]` with `i ≥ 0` is ≥ 10 > 8. **Column 4 is dead.** `j--`.
- `a[0] + a[3] = 7 < 8`. `a[0]` paired with **any** `a[j]` with `j ≤ 3` is ≤ 7 < 8. **Row 0 is dead.** `i++`.
- `a[1] + a[3] = 9 > 8`. Column 3 dead. `j--`.
- `a[1] + a[2] = 7 < 8`. Row 1 dead. `i++` → `i == j`, stop. No pair.

Each step deletes a full row or column, and there are only n of each → **O(n)**.

> **This is the proof technique for every two-pointer problem.** Before moving a pointer, say *what set of candidates the move discards and why none of them can be the answer.* If you can't say it, the move is probably wrong.

### 1.3 The 4 families

| Family | Pointers | Typical problems | What makes it work |
|---|---|---|---|
| **A. Converging** | `l = 0`, `r = n−1`, move inward | pair sums, 3Sum, container, palindrome, trapping water | sorted order or symmetry → elimination |
| **B. Read / write** (same direction) | `read` scans, `write` marks the end of the kept part | remove duplicates, move zeroes, compaction | invariant: `a[0..write)` is the answer so far |
| **C. Two sequences** | one pointer per array/string | merge sorted arrays, is-subsequence, intersections | both inputs are ordered |
| **D. Partition** (3 pointers) | `low`, `mid`, `high` | Sort Colors, quicksort partition | region invariants |

Fast/slow pointers on linked lists (cycle detection, middle node) are family B's cousin and are covered in topic 9.

---

## 2. Recognising a two-pointer problem

**Signals:**
- the array is **sorted**, or the answer doesn't depend on the original order (so you may sort)
- "pair / triplet / quadruplet with sum …", "closest sum"
- "in place", "O(1) extra space", "remove / move / partition elements"
- palindromes or symmetric checks
- merging or comparing two sorted sequences

**Anti-signals:**
- you need **original indices** and sorting would lose them. (Fix: sort an array of indices, or use hashing.)
- the condition is on a contiguous range with a running state → usually **sliding window** (which is two pointers specialised to windows; Topic 4)

**Hashing vs two pointers for pair problems** (a classic follow-up):
| | Hashing | Sort + two pointers |
|---|---|---|
| Time | O(n) | O(n log n) (O(n) if already sorted) |
| Extra space | O(n) | O(1) (sorting in place) |
| Keeps original indices | yes | no, unless you sort indices |
| Easy to dedupe results | awkward | natural (skip equal neighbours) |

---

## 3. Templates

```java
// Family A: converging pointers (sorted pair search)
public int[] pairWithSum(int[] sorted, int target) {
    int l = 0, r = sorted.length - 1;
    while (l < r) {
        int sum = sorted[l] + sorted[r];
        if (sum == target) return new int[]{l, r};
        if (sum < target) l++;        // sorted[l] is too small even with the largest partner
        else r--;                     // sorted[r] is too big even with the smallest partner
    }
    return new int[]{-1, -1};
}

// Family B: read/write compaction (keep elements satisfying a predicate, in order)
public int keepEven(int[] a) {
    int write = 0;                    // invariant: a[0..write) holds the kept elements, in order
    for (int read = 0; read < a.length; read++)
        if (a[read] % 2 == 0) a[write++] = a[read];
    return write;                     // new logical length
}

// Family C: two sequences (merge two sorted arrays into a new one)
public int[] mergeSorted(int[] a, int[] b) {
    int[] out = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length) out[k++] = (a[i] <= b[j]) ? a[i++] : b[j++];
    while (i < a.length) out[k++] = a[i++];
    while (j < b.length) out[k++] = b[j++];
    return out;
}
```

---

## 4. Worked problems

---

### 4.1 Valid Palindrome (LC 125) · Family A

**Problem.** Is the string a palindrome, considering only letters and digits, ignoring case?

**Think it through.** Symmetry means comparing `s[l]` with `s[r]` from both ends. Skip characters that don't count, one pointer at a time.

```java
public boolean isPalindrome(String s) {
    int l = 0, r = s.length() - 1;
    while (l < r) {
        char a = s.charAt(l), b = s.charAt(r);
        if (!Character.isLetterOrDigit(a)) { l++; continue; }
        if (!Character.isLetterOrDigit(b)) { r--; continue; }
        if (Character.toLowerCase(a) != Character.toLowerCase(b)) return false;
        l++;
        r--;
    }
    return true;
}
```
**Senior note:** building a cleaned copy (`replaceAll`, then reverse) is O(n) extra space and slower; the two-pointer version is O(1) extra. Follow-up 680 Valid Palindrome II: on the first mismatch, try skipping either side once.

---

### 4.2 Two Sum II: Input Array Is Sorted (LC 167) · Family A

```java
public int[] twoSumSorted(int[] numbers, int target) {
    int l = 0, r = numbers.length - 1;
    while (l < r) {
        int sum = numbers[l] + numbers[r];
        if (sum == target) return new int[]{l + 1, r + 1};   // the problem uses 1-based indices
        if (sum < target) l++;
        else r--;
    }
    return new int[0];
}
```
**Prove it (out loud, in an interview):** "If the sum is too small, `numbers[l]` can't reach the target with any partner, since `numbers[r]` is the largest one left. So no pair using l can work, and discarding l is safe. Symmetric for r. Each step discards one index, so it's O(n)."

---

### 4.3 3Sum (LC 15) ⭐ · Sort + Family A

**Problem.** All **unique** triplets summing to 0.

**Think it through.**
1. Brute force O(n³). Hash-based O(n²) works but deduplicating triplets is messy.
2. **Reduce to a solved problem:** fix the first element `nums[i]`, then find pairs summing to `−nums[i]` in the rest → sorted Two Sum. n × O(n) = **O(n²)**.
3. Sorting also makes **deduplication** easy: equal values are adjacent, so skip them.

```java
public List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> result = new ArrayList<>();
    int n = nums.length;
    for (int i = 0; i < n - 2; i++) {
        if (nums[i] > 0) break;                              // the smallest value is positive → no zero sum
        if (i > 0 && nums[i] == nums[i - 1]) continue;       // same first value → same triplets
        int l = i + 1, r = n - 1;
        while (l < r) {
            int sum = nums[i] + nums[l] + nums[r];
            if (sum < 0) l++;
            else if (sum > 0) r--;
            else {
                result.add(Arrays.asList(nums[i], nums[l], nums[r]));
                l++;
                r--;
                while (l < r && nums[l] == nums[l - 1]) l++; // skip duplicate second values
            }
        }
    }
    return result;
}
```
**Why skipping duplicates only on `l` is enough:** after a match, l moves to a strictly larger value. If r still pointed to a duplicate of the old `nums[r]`, the new sum would be > 0, so r moves down on its own. No duplicate triplet can be produced.

**Can we beat O(n²)?** Almost certainly not in general. It's the famous "3SUM problem", and it's conjectured that no algorithm is meaningfully faster than O(n²). Saying "O(n²) is believed optimal for 3Sum" is a great senior-level remark.

---

### 4.4 4Sum (LC 18) · Same idea, one more loop, and an overflow trap

```java
public List<List<Integer>> fourSum(int[] nums, int target) {
    Arrays.sort(nums);
    List<List<Integer>> result = new ArrayList<>();
    int n = nums.length;
    for (int a = 0; a < n - 3; a++) {
        if (a > 0 && nums[a] == nums[a - 1]) continue;
        for (int b = a + 1; b < n - 2; b++) {
            if (b > a + 1 && nums[b] == nums[b - 1]) continue;
            int l = b + 1, r = n - 1;
            while (l < r) {
                long sum = (long) nums[a] + nums[b] + nums[l] + nums[r];   // 4 × 10⁹ overflows int
                if (sum < target) l++;
                else if (sum > target) r--;
                else {
                    result.add(Arrays.asList(nums[a], nums[b], nums[l], nums[r]));
                    l++;
                    r--;
                    while (l < r && nums[l] == nums[l - 1]) l++;
                }
            }
        }
    }
    return result;
}
```
**The trap:** LeetCode includes tests like `[1000000000, 1000000000, 1000000000, 1000000000]` with target −294967296, where an `int` sum overflows to exactly that value and gives a false match. Use `long`.

**Generalisation:** k-Sum is k−2 nested loops + two pointers = O(n^(k−1)).

---

### 4.5 Container With Most Water (LC 11) ⭐ · Family A with a proof

**Problem.** Pick two lines `i < j` maximising `min(h[i], h[j]) × (j − i)`.

**Think it through.** Start widest (`l = 0, r = n−1`). Which pointer should move?

**Claim:** if `h[l] < h[r]`, then line l can never be part of a better answer with any `r' < r`. So discard l.
**Proof:** for any `r' < r`, the width `r' − l` is smaller, and the height `min(h[l], h[r'])` is at most `h[l]`. So the area is ≤ `h[l] × (r' − l)` < `h[l] × (r − l)`, which we've already counted. Every pair using l is no better than the one we've seen. ∎

```java
public int maxArea(int[] height) {
    int l = 0, r = height.length - 1, best = 0;
    while (l < r) {
        best = Math.max(best, Math.min(height[l], height[r]) * (r - l));
        if (height[l] < height[r]) l++;       // the shorter line is "used up": discard it
        else r--;
    }
    return best;
}
```
**Common wrong idea:** "move the pointer whose *neighbour* is taller". It's a heuristic with no proof, and it fails. Always derive moves from an elimination argument.

---

### 4.6 Remove Duplicates from Sorted Array I & II (LC 26, 80) · Family B, generalised

**Problem.** In place, keep each value at most once (26) or at most twice (80). Return the new length.

**Think it through.** Invariant: `nums[0..write)` is the valid result so far. Since the array is sorted, the incoming value x would be a **(k+1)-th copy** exactly when `nums[write − k] == x` (the element k positions back in the kept part equals it).

```java
public int removeDuplicates(int[] nums)   { return keepAtMostK(nums, 1); }   // LC 26
public int removeDuplicatesII(int[] nums) { return keepAtMostK(nums, 2); }   // LC 80

// Keep each value at most k times in a sorted array, in place. Returns the new length.
private int keepAtMostK(int[] nums, int k) {
    int write = 0;
    for (int x : nums)
        if (write < k || nums[write - k] != x) nums[write++] = x;
    return write;
}
```
**Lesson:** solving the *general* version (any k) is often simpler and cleaner than special-casing. Interviewers notice when you generalise.

---

### 4.7 Move Zeroes (LC 283) · Family B

```java
public void moveZeroes(int[] nums) {
    int write = 0;                                    // invariant: nums[0..write) = non-zeros, in original order
    for (int read = 0; read < nums.length; read++) {
        if (nums[read] != 0) {
            int t = nums[write]; nums[write] = nums[read]; nums[read] = t;   // swap keeps zeros behind
            write++;
        }
    }
}
```
**Senior detail:** the swap version writes each non-zero once and needs no second "fill with zeros" pass. If writes are expensive (e.g. flash memory), you'd also skip the swap when `read == write`.

---

### 4.8 Sort Colors: Dutch National Flag (LC 75) ⭐ · Family D

**Problem.** Sort an array of 0s, 1s and 2s in one pass, in place.

**Think it through: write the invariant first, then the code writes itself.**
```
 [ 0 0 0 | 1 1 1 | ? ? ? ? ? | 2 2 2 ]
   0..low-1  low..mid-1  mid..high   high+1..n-1
     zeros      ones      unknown      twos
```
Look at `nums[mid]` (the first unknown):
- **0:** swap it with `nums[low]` (which is a 1, or is mid itself). Both regions grow: `low++`, `mid++`.
- **1:** already in the right region: `mid++`.
- **2:** swap with `nums[high]` and `high--`. **Don't advance mid:** the value swapped in came from the unknown region, so it hasn't been examined yet.

```java
public void sortColors(int[] nums) {
    int low = 0, mid = 0, high = nums.length - 1;
    while (mid <= high) {
        if (nums[mid] == 0) swap(nums, low++, mid++);
        else if (nums[mid] == 1) mid++;
        else swap(nums, mid, high--);                // mid stays: the swapped-in value is unexamined
    }
}

private void swap(int[] a, int i, int j) {
    int t = a[i]; a[i] = a[j]; a[j] = t;
}
```
**Where this matters beyond the puzzle:** this is exactly the **3-way partition** used by quicksort implementations to handle many duplicates efficiently.

---

### 4.9 Squares of a Sorted Array (LC 977) · Family A, filling from the back

**Think it through.** The array has negatives, so squares aren't sorted. But the **largest square is always at one of the two ends**. Fill the output from the back.

```java
public int[] sortedSquares(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    int l = 0, r = n - 1;
    for (int w = n - 1; w >= 0; w--) {
        if (Math.abs(nums[l]) > Math.abs(nums[r])) { result[w] = nums[l] * nums[l]; l++; }
        else                                        { result[w] = nums[r] * nums[r]; r--; }
    }
    return result;
}
```

---

### 4.10 Merge Sorted Array (LC 88) · Family C, backwards

**Problem.** Merge `nums2` into `nums1`, which has free space at the end.

**Think it through.** Merging from the front would overwrite unread values in `nums1`. From the **back**, the write position is always at or after the read position, so nothing unread gets clobbered.

```java
public void merge(int[] nums1, int m, int[] nums2, int n) {
    int i = m - 1, j = n - 1, w = m + n - 1;
    while (j >= 0) {                                       // once nums2 is used up, nums1's rest is in place
        if (i >= 0 && nums1[i] > nums2[j]) nums1[w--] = nums1[i--];
        else nums1[w--] = nums2[j--];
    }
}
```

---

### 4.11 Is Subsequence (LC 392) · Family C, plus a senior follow-up

```java
public boolean isSubsequence(String s, String t) {
    int i = 0;
    for (int j = 0; j < t.length() && i < s.length(); j++)
        if (s.charAt(i) == t.charAt(j)) i++;               // greedy: matching as early as possible is never worse
    return i == s.length();
}
```
**The follow-up the problem itself asks:** *"There are billions of strings s, one fixed t."* Re-scanning t each time is O(|t|) per query. Precompute, for each letter, the sorted list of its positions in t. Then each character of s is a **binary search** for the next position after the current one: O(|s| log |t|) per query.

```java
class SubsequenceChecker {
    private final List<List<Integer>> positions = new ArrayList<>();

    SubsequenceChecker(String t) {
        for (int c = 0; c < 26; c++) positions.add(new ArrayList<>());
        for (int i = 0; i < t.length(); i++) positions.get(t.charAt(i) - 'a').add(i);
    }

    boolean isSubsequence(String s) {
        int cur = -1;                                       // index in t of the last matched character
        for (int k = 0; k < s.length(); k++) {
            List<Integer> pos = positions.get(s.charAt(k) - 'a');
            int idx = Collections.binarySearch(pos, cur + 1);
            if (idx < 0) idx = -idx - 1;                    // insertion point = first position ≥ cur + 1
            if (idx == pos.size()) return false;
            cur = pos.get(idx);
        }
        return true;
    }
}
```
That's a typical senior pattern: **when queries repeat, preprocess the static side.**

---

### 4.12 Boats to Save People (LC 881) · Sort + Family A + greedy proof

**Problem.** Each boat carries at most 2 people with total weight ≤ limit. Minimum boats?

**Think it through.** The heaviest person H must go on *some* boat, and the best partner for H is the lightest person L: if anyone fits with H, L does.

**Exchange argument (why pairing H with L is safe):**
- If `H + L > limit`, nobody fits with H, so H rides alone in *every* solution. Do the same.
- If `H + L ≤ limit`, take any optimal solution where H is **not** with L. Say H rides with X (or alone) and L rides with Y (or alone). Re-pair them as **{H, L}** and **{X, Y}**. That's valid: `H + L ≤ limit` by assumption, and `X + Y ≤ X + H ≤ limit` because Y ≤ H (H is the heaviest) and H + X fitted before. The number of boats doesn't increase. So some optimal solution pairs H with L, and greedy is safe.

```java
public int numRescueBoats(int[] people, int limit) {
    Arrays.sort(people);
    int l = 0, r = people.length - 1, boats = 0;
    while (l <= r) {
        if (people[l] + people[r] <= limit) l++;     // lightest joins the heaviest if they fit
        r--;                                          // the heaviest always leaves on this boat
        boats++;
    }
    return boats;
}
```
(Greedy proofs get their own lesson in Phase 5. The habit to build now: **every greedy move needs a reason.**)

---

### 4.13 Trapping Rain Water (LC 42, Hard) ⭐ · Family A with a subtle proof

**Problem.** Total water trapped between bars.

**Think it through.**
1. Water above bar i = `min(maxLeft(i), maxRight(i)) − h[i]`.
2. Prefix max + suffix max arrays (Topic 2) → O(n) time, O(n) space. A good first answer.
3. **O(1) space:** keep `leftMax` (max of the bars passed on the left) and `rightMax` (max of the bars passed on the right). Always move the pointer at the **shorter** bar.
4. **Invariant:** at the top of each loop, `leftMax` and `rightMax` are both ≤ `max(h[l], h[r])`.
   - It holds at the start (both are 0).
   - If `h[l] < h[r]`: the new `leftMax = max(leftMax, h[l]) ≤ h[r]`. After `l++`, the taller current bar is still ≥ `h[r]`, so the invariant survives. The other case is symmetric.
5. **Why that's enough:** when we process l, `leftMax ≤ h[r]`, and `h[r]` is a real wall to the right of l. So the water level at l is `min(leftMax, true right max) = leftMax`, exactly, even though we never computed the true right max.

```java
public int trap(int[] height) {
    int l = 0, r = height.length - 1, leftMax = 0, rightMax = 0, water = 0;
    while (l < r) {
        if (height[l] < height[r]) {
            leftMax = Math.max(leftMax, height[l]);
            water += leftMax - height[l];        // right side has a wall ≥ leftMax, so leftMax decides
            l++;
        } else {
            rightMax = Math.max(rightMax, height[r]);
            water += rightMax - height[r];       // symmetric
            r--;
        }
    }
    return water;
}
```
**What to say in the interview:** "I always move the shorter side. That keeps an invariant: the running max on the side I'm processing is never taller than the bar on the other side. So that side's running max decides the water level." If you can explain that invariant, you've *understood* the problem rather than memorised it.

Solve it a third way with a **monotonic stack** in topic 7. Solving one problem three ways is a fantastic exercise.

---

## 5. The staff-engineer lens: two pointers in real systems

- **Merge join** in databases: sort both tables on the join key, then walk them with two pointers. Family C.
- **LSM-tree compaction** (RocksDB, Cassandra, LevelDB) merges sorted runs: k-way merge, the bigger cousin of LC 88.
- **Quicksort's partition** is family B/D; 3-way partitioning (4.8) is what makes it robust to duplicates.
- **Diffing sorted ID lists** (which users were added or removed between two snapshots) is a two-sequence walk, O(n + m), with no hash set needed.

---

## 6. Practice ladder

| # | Problem | Level | What it teaches |
|---|---|---|---|
| 1 | 344 Reverse String | 🟢 | Converging swap |
| 2 | 125 Valid Palindrome ⭐ | 🟢 | Skip-and-compare |
| 3 | 977 Squares of a Sorted Array ⭐ | 🟢 | Fill from the back |
| 4 | 26 Remove Duplicates ⭐ | 🟢 | Read/write invariant |
| 5 | 283 Move Zeroes ⭐ | 🟢 | Stable compaction |
| 6 | 88 Merge Sorted Array | 🟢 | Merge backwards |
| 7 | 392 Is Subsequence | 🟢 | Two sequences + follow-up |
| 8 | 2367 Number of Arithmetic Triplets | 🟢 | Pointers on sorted values |
| 9 | 167 Two Sum II ⭐ | 🟡 | Elimination proof |
| 10 | 15 3Sum ⭐ | 🟡 | Reduction + dedupe |
| 11 | 16 3Sum Closest | 🟡 | Track best difference |
| 12 | 11 Container With Most Water ⭐ | 🟡 | Proof-driven pointer moves |
| 13 | 75 Sort Colors ⭐ | 🟡 | Region invariants |
| 14 | 80 Remove Duplicates II | 🟡 | Generalise to k |
| 15 | 881 Boats to Save People | 🟡 | Sort + greedy pairing |
| 16 | 18 4Sum | 🟡 | k-Sum, overflow |
| 17 | 1679 Max Number of K-Sum Pairs | 🟡 | Pair counting (hash vs pointers) |
| 18 | 680 Valid Palindrome II | 🟢 | Branch once on mismatch |
| 19 | 611 Valid Triangle Number | 🟡 | **Counting** pairs: when a pair works, all `r − l` pairs between them work too |
| 20 | 42 Trapping Rain Water ⭐ | 🔴 | Invariant-based proof |

---

## 7. Self-test

<details><summary>1. In sorted Two Sum, the sum is too large. Which candidates does <code>r--</code> eliminate, and why is that safe?</summary>

All pairs (i, r) with i ≥ l. `a[l]` is the smallest remaining value, so `a[i] + a[r] ≥ a[l] + a[r] > target` for every remaining i. None of them can be the answer.
</details>

<details><summary>2. In 3Sum, why don't you also need a duplicate-skip loop for <code>r</code> after a match?</summary>

After the match, l is advanced past equal values, so `nums[l]` is strictly larger. If `nums[r]` were still the old value, the sum would be > 0 and r decreases naturally. A duplicate triplet can't form.
</details>

<details><summary>3. In Sort Colors, why do we advance <code>mid</code> after swapping with <code>low</code> but not after swapping with <code>high</code>?</summary>

The element coming from `low` is already examined: it's a 1 (or `low == mid`). The element coming from `high` is from the unknown region and must be examined next.
</details>

<details><summary>4. Give a test case that breaks <code>int</code> arithmetic in 4Sum.</summary>

`[1000000000, 1000000000, 1000000000, 1000000000]`, target = −294967296. 4 × 10⁹ overflows to −294967296 as an int, producing a false match. Use a `long` sum.
</details>

<details><summary>5. You need pairs summing to target AND their original indices. Two pointers or hashing?</summary>

Hashing (O(n) and keeps indices). If you must use two pointers (e.g. for O(1) extra space beyond the result), sort an array of indices by value, which costs O(n) space for the index array anyway.
</details>

<details><summary>6. In Trapping Rain Water (two-pointer version), why is it valid to compute the water at l using only leftMax?</summary>

We only process l when `h[l] < h[r]`, and the invariant "both running maxes ≤ the taller current bar" gives `leftMax ≤ h[r]`. Since `h[r]` is a wall to the right of l, `min(leftMax, trueRightMax) = leftMax`, so the water at l is `leftMax − h[l]` without knowing the exact right max.
</details>

<details><summary>7. What's the complexity of k-Sum with this approach, and is 3Sum's O(n²) improvable?</summary>

O(n^(k−1)) (k−2 nested loops × O(n) two pointers, plus sorting). For 3Sum, O(n²) is conjectured to be essentially optimal: the "3SUM conjecture" in complexity theory.
</details>

---

## 8. Interview playbook

> *"I'll sort first, which is O(n log n) and doesn't hurt because the answer doesn't depend on positions. Then for each first element I need a pair summing to its negation, which is sorted Two Sum. I'll use two pointers: if the sum is too small, the left value can't work with any remaining partner, so I discard it; if too big, I discard the right. That's O(n) per first element, O(n²) total, which is believed optimal for 3Sum. For duplicates, I skip equal first values and, after each match, equal second values."*

**Next:** [Topic 4: Sliding Window →](04-sliding-window.md)
