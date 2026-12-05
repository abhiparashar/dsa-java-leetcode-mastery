# Topic 4: Sliding Window
### *Reuse the previous window's work*

**By the end of this lesson you will:**
- know the **exact condition** under which a sliding window is correct (most candidates only have a vague feeling);
- use 4 templates: fixed size, longest valid, shortest valid, and counting (with the `exactly(K) = atMost(K) − atMost(K−1)` trick);
- design window **state** so every add and remove is O(1);
- solve Minimum Window Substring cleanly, and explain why 424's "stale max" is still correct.

---

## 1. First principles: when does a window work?

### 1.1 The brute force and the waste
A contiguous subarray is a pair `(l, r)`. There are O(n²) of them. Brute force re-checks each from scratch.

A window reuses work: going from `[l, r]` to `[l, r+1]` only **adds** `a[r+1]`; going from `[l, r]` to `[l+1, r]` only **removes** `a[l]`. If adding and removing are O(1), and **l never moves backwards**, the total work is O(n): each element enters once and leaves once.

### 1.2 The property that makes "l never moves backwards" correct
Call a window *valid* if it satisfies the problem's condition. The window technique is correct when validity is **monotone** in one of two dual ways:

> **Shrink-safe** (used for *longest* and *counting*): if `[l, r]` is valid, every sub-window `[l', r]` with `l ≤ l' ≤ r` is valid too.
> *Examples:* no repeats, at most K distinct, sum ≤ K with non-negative numbers.
>
> **Grow-safe** (used for *shortest*): if `[l, r]` is valid, every bigger window `[l', r]` with `l' ≤ l` is valid too.
> *Examples:* sum ≥ K with non-negative numbers, "covers all characters of t".

**Why this gives O(n) (shrink-safe case):** for each r, the valid left ends form a contiguous range `[L(r), r]`, and `L(r)` never decreases as r grows: if `[l, r+1]` is valid then `[l, r]` is valid too, so L can't jump back. One pointer `l` that only moves forward can track L(r) exactly. The grow-safe case is the mirror image: the valid left ends are `[0, L(r)]`, the shortest valid window ending at r starts at L(r), and L(r) again never decreases.

```
r →        0   1   2   3   4   5   6
L(r):      0   0   0   2   2   3   5      ← never decreases, so l only moves right
```

### 1.3 Check monotonicity before you use a window
| Condition | Monotone? | Window works? |
|---|---|---|
| no repeated characters | ✅ removing chars can't create a repeat | ✅ |
| at most K distinct values | ✅ | ✅ |
| sum ≤ K with **non-negative** numbers | ✅ removing never increases the sum | ✅ |
| sum ≥ K with non-negative numbers | grow-safe ✅ (adding never decreases the sum) | ✅ for "shortest" |
| sum **= K** with negatives | ❌ | ❌ → prefix sum + hashmap (Topic 2) |
| sum ≤ K **with negatives** | ❌ removing a negative *increases* the sum | ❌ → prefix sums + monotonic deque / sorted structure |
| exactly K distinct | ❌ (shrinking can drop to K−1) | use `atMost(K) − atMost(K−1)` |

> **Before you write a window, say one sentence out loud:** *"If a window is valid, any smaller (or, for shortest-window problems, any larger) window with the same right end is also valid, because ___."* If you can't fill in the blank, don't use a window.

---

## 2. The 4 templates

### Template 1: Fixed size k
```java
public long maxSumOfSizeK(int[] a, int k) {
    long sum = 0, best = Long.MIN_VALUE;
    for (int r = 0; r < a.length; r++) {
        sum += a[r];                          // add the new right element
        if (r >= k) sum -= a[r - k];          // drop the element that fell out
        if (r >= k - 1) best = Math.max(best, sum);
    }
    return best;
}
```

### Template 2: Longest valid window
Expand r; **while invalid, shrink**; then the window is valid, so record it.
```java
// Example: longest subarray with at most k distinct values
public int longestAtMostKDistinct(int[] a, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    int l = 0, best = 0;
    for (int r = 0; r < a.length; r++) {
        count.merge(a[r], 1, Integer::sum);                   // 1. add a[r]
        while (count.size() > k) {                            // 2. shrink until valid
            if (count.merge(a[l], -1, Integer::sum) == 0) count.remove(a[l]);
            l++;
        }
        best = Math.max(best, r - l + 1);                     // 3. [l, r] is valid: record
    }
    return best;
}
```

### Template 3: Shortest valid window
Expand r; **while valid, record and shrink** (try to make it smaller).
```java
// Example: shortest subarray with sum ≥ target (non-negative numbers)
public int shortestSumAtLeast(int[] a, int target) {
    int l = 0, best = Integer.MAX_VALUE;
    long sum = 0;
    for (int r = 0; r < a.length; r++) {
        sum += a[r];
        while (l <= r && sum >= target) {                     // valid: record, then shrink
            best = Math.min(best, r - l + 1);
            sum -= a[l++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```
The `l <= r` guard matters when `target ≤ 0`: then even an empty window is "valid", and without the guard `l` runs past `r` and off the end of the array. (LC 209 guarantees `target ≥ 1`, so its solution below can drop the guard. Always check what the constraints let you skip.)

Note the asymmetry: **longest** records *after* the while loop (once valid again); **shortest** records *inside* it (while still valid).

### Template 4: Counting valid windows
If validity is shrink-safe, then once `[l, r]` is valid, **all** windows `[l..r, r]` are valid: that's `r − l + 1` windows ending at r.
```java
// Example: number of subarrays with at most k distinct values
public long countAtMostKDistinct(int[] a, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    int l = 0;
    long total = 0;
    for (int r = 0; r < a.length; r++) {
        count.merge(a[r], 1, Integer::sum);
        while (count.size() > k) {
            if (count.merge(a[l], -1, Integer::sum) == 0) count.remove(a[l]);
            l++;
        }
        total += r - l + 1;                                   // every start in [l, r] works
    }
    return total;
}
```
**"Exactly K" isn't shrink-safe, but it's a difference of two "at most" counts:**
`exactly(K) = atMost(K) − atMost(K − 1)`. Memorise the *reason*: windows with ≤ K distinct, minus windows with ≤ K−1 distinct, leaves exactly those with K.

---

## 3. Designing window state

The window is only O(n) if **add** and **remove** are O(1). Choose the state accordingly:

| Problem needs | State | O(1) add/remove? |
|---|---|---|
| sum | `long sum` | ✅ |
| distinct count | `count[]` / map + `distinct` counter | ✅ (update `distinct` when a count goes 0↔1) |
| "is window an anagram of p" | counts + a **matches** counter | ✅ (don't compare 26 counts every step) |
| "covers all chars of t" | `need[]` + a **missing** counter | ✅ |
| max/min of window | monotonic deque (topic 8) | ✅ amortised |
| median of window | two heaps / TreeMap (topic 14) | O(log k) |

> **The "counter" trick:** instead of re-checking a whole frequency array each step (O(26) or O(alphabet)), keep one integer that tracks *how many letters are currently satisfied*, and update it only when a count crosses its target. That's what makes 567 and 76 truly O(n).

---

## 4. Recognising a sliding-window problem

**Signals:** contiguous **subarray/substring** + "longest / shortest / count / max sum" + a condition that's monotone (no repeats, at most K, non-negative sums, frequency limits). Also any "**fixed length k**" scan.

**Anti-signals:** negatives with sum conditions (→ prefix sum), "exactly" conditions (→ atMost difference or prefix sum), non-contiguous selections (→ two pointers / DP / hashing).

---

## 5. Worked problems

---

### 5.1 Best Time to Buy and Sell Stock (LC 121) · The degenerate window

**Think it through.** For each sell day r, the best buy day is the minimum price in `[0, r]`, a window whose left edge never needs to move. Track the running minimum.
```java
public int maxProfit(int[] prices) {
    int minSoFar = Integer.MAX_VALUE, best = 0;
    for (int p : prices) {
        minSoFar = Math.min(minSoFar, p);     // best buy day so far
        best = Math.max(best, p - minSoFar);  // sell today
    }
    return best;
}
```

---

### 5.2 Maximum Average Subarray I (LC 643) · Template 1
```java
public double findMaxAverage(int[] nums, int k) {
    long sum = 0;
    for (int i = 0; i < k; i++) sum += nums[i];
    long best = sum;
    for (int r = k; r < nums.length; r++) {
        sum += nums[r] - nums[r - k];          // slide: add the new right, drop the old left
        best = Math.max(best, sum);
    }
    return (double) best / k;                  // divide once at the end: no floating error build-up
}
```

---

### 5.3 Longest Substring Without Repeating Characters (LC 3) ⭐ · Template 2

**Monotonicity:** a substring with no repeats stays repeat-free when you remove characters. ✅

**Version A: shrink with counts** (the general template):
```java
public int lengthOfLongestSubstring(String s) {
    int[] count = new int[128];
    int l = 0, best = 0;
    for (int r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        count[c]++;
        while (count[c] > 1) count[s.charAt(l++)]--;    // shrink until c is unique again
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```
**Version B: jump the left edge** (an optimisation: l moves directly to its new spot):
```java
public int lengthOfLongestSubstringJump(String s) {
    int[] lastSeen = new int[128];
    Arrays.fill(lastSeen, -1);
    int l = 0, best = 0;
    for (int r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        if (lastSeen[c] >= l) l = lastSeen[c] + 1;      // previous copy is INSIDE the window: jump past it
        lastSeen[c] = r;
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```
**The classic bug in Version B:** writing `l = lastSeen[c] + 1` without the `>= l` check. On `"abba"`, at the final `a` the last `a` is at index 0, *outside* the window `[2, 3]`, so l would jump **backwards** to 1. The window then contains `"bba"` and the answer comes out 3 instead of 2. **The left pointer must never move backwards.**

---

### 5.4 Longest Repeating Character Replacement (LC 424) ⭐ · Template 2 with a twist

**Problem.** Replace at most k characters to get the longest block of one repeated letter.

**Think it through.**
- A window can be made uniform iff `windowSize − (count of its most frequent letter) ≤ k`.
- Track `maxFreq`. When the window becomes invalid, slide it right by one (shrink by one *after* growing by one), so its size never decreases.

```java
public int characterReplacement(String s, int k) {
    int[] count = new int[26];
    int l = 0, maxFreq = 0, best = 0;
    for (int r = 0; r < s.length(); r++) {
        maxFreq = Math.max(maxFreq, ++count[s.charAt(r) - 'A']);
        if (r - l + 1 - maxFreq > k) {                // too many replacements needed
            count[s.charAt(l) - 'A']--;
            l++;                                      // window slides; its size stays the same
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```
**The part most people can't explain: `maxFreq` is never decreased, even when the letter that achieved it leaves the window. Why is that OK?**
- The answer only gets **bigger** when we find a window of size `best + 1` that's valid, which requires `maxFreq + k ≥ best + 1`, i.e. a **larger maxFreq than ever before**.
- A stale (too high) maxFreq can only keep the window at its *current* size; it never makes `best` grow incorrectly, because `best` only grows when a real count exceeds the old maximum.
- So we only need the *historical* maximum. This is why the window never shrinks and uses `if` instead of `while`.

If that argument feels slippery, use the honest version: recompute `maxFreq` as the max of the 26 counts when shrinking. That's O(26·n), still linear, and perfectly fine in an interview. Explain the optimisation afterwards.

---

### 5.5 Permutation in String (LC 567) ⭐ · Template 1 + matches counter

**Problem.** Does `s2` contain a permutation of `s1` as a substring?

**Think it through.** A permutation of s1 is a window of length `|s1|` with the same letter counts. Fixed window, and instead of comparing 26 counts each step, maintain `matches` = number of letters whose window count equals the needed count.

```java
public boolean checkInclusion(String s1, String s2) {
    int k = s1.length(), n = s2.length();
    if (k > n) return false;
    int[] need = new int[26], window = new int[26];
    for (int i = 0; i < k; i++) need[s1.charAt(i) - 'a']++;
    int matches = 0;                                       // letters with window[c] == need[c]
    for (int c = 0; c < 26; c++) if (need[c] == 0) matches++;

    for (int r = 0; r < n; r++) {
        int in = s2.charAt(r) - 'a';
        window[in]++;
        if (window[in] == need[in]) matches++;             // just became satisfied
        else if (window[in] == need[in] + 1) matches--;    // was satisfied, now has one too many

        if (r >= k) {
            int out = s2.charAt(r - k) - 'a';
            window[out]--;
            if (window[out] == need[out]) matches++;
            else if (window[out] == need[out] - 1) matches--;
        }
        if (matches == 26) return true;
    }
    return false;
}
```
**Same idea, different state (LC 438 Find All Anagrams):** keep a single `diff = window − need` array and count non-zero entries. When none are non-zero, the window is an anagram.
```java
public List<Integer> findAnagrams(String s, String p) {
    List<Integer> result = new ArrayList<>();
    int k = p.length();
    if (k > s.length()) return result;
    int[] diff = new int[26];                              // window count − needed count
    for (int i = 0; i < k; i++) {
        diff[p.charAt(i) - 'a']--;
        diff[s.charAt(i) - 'a']++;
    }
    int nonZero = 0;
    for (int d : diff) if (d != 0) nonZero++;
    if (nonZero == 0) result.add(0);
    for (int r = k; r < s.length(); r++) {
        nonZero += applyDelta(diff, s.charAt(r) - 'a', +1);
        nonZero += applyDelta(diff, s.charAt(r - k) - 'a', -1);
        if (nonZero == 0) result.add(r - k + 1);
    }
    return result;
}

// Apply delta to diff[c]; return how the number of non-zero entries changed (−1, 0 or +1).
private int applyDelta(int[] diff, int c, int delta) {
    int before = (diff[c] != 0) ? 1 : 0;
    diff[c] += delta;
    int after = (diff[c] != 0) ? 1 : 0;
    return after - before;
}
```

---

### 5.6 Minimum Size Subarray Sum (LC 209) ⭐ · Template 3
**Monotonicity:** all numbers are positive, so growing the window only increases the sum. "Sum ≥ target" stays true when you extend, and the shortest valid window is found by shrinking while valid.
```java
public int minSubArrayLen(int target, int[] nums) {
    int l = 0, sum = 0, best = Integer.MAX_VALUE;
    for (int r = 0; r < nums.length; r++) {
        sum += nums[r];
        while (sum >= target) {
            best = Math.min(best, r - l + 1);
            sum -= nums[l++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```
**Follow-up:** *"What if numbers can be negative?"* → The window breaks. Use prefix sums + a **monotonic deque** (LC 862, Hard, topic 8). Knowing *why* it breaks is the senior answer.

---

### 5.7 Max Consecutive Ones III (LC 1004) ⭐ · Template 2
**Reframe:** "flip at most k zeros" = "longest window containing at most k zeros".
```java
public int longestOnes(int[] nums, int k) {
    int l = 0, zeros = 0, best = 0;
    for (int r = 0; r < nums.length; r++) {
        if (nums[r] == 0) zeros++;
        while (zeros > k) {
            if (nums[l] == 0) zeros--;
            l++;
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```
**Reframing is the real skill.** "Fruit Into Baskets" (904) = longest window with ≤ 2 distinct. "Longest subarray of 1s after deleting one element" (1493) = ≤ 1 zero, minus 1.

---

### 5.8 Fruit Into Baskets (LC 904) · Template 2 with a map
```java
public int totalFruit(int[] fruits) {
    Map<Integer, Integer> count = new HashMap<>();
    int l = 0, best = 0;
    for (int r = 0; r < fruits.length; r++) {
        count.merge(fruits[r], 1, Integer::sum);
        while (count.size() > 2) {
            if (count.merge(fruits[l], -1, Integer::sum) == 0) count.remove(fruits[l]);
            l++;
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```
**Detail:** `merge` returning 0 then `remove` is what keeps `count.size()` equal to the number of distinct values in the window. Forget the `remove` and `size()` never decreases.

---

### 5.9 Subarray Product Less Than K (LC 713) · Template 4 (counting)
**Monotonicity:** all numbers are ≥ 1, so the product only grows with the window.
```java
public int numSubarrayProductLessThanK(int[] nums, int k) {
    if (k <= 1) return 0;                          // every product is ≥ 1, so nothing is < k
    long product = 1;
    int l = 0, count = 0;
    for (int r = 0; r < nums.length; r++) {
        product *= nums[r];
        while (product >= k) product /= nums[l++];
        count += r - l + 1;                        // all windows ending at r that start in [l, r]
    }
    return count;
}
```
**Why the `k <= 1` guard matters:** with k = 1, the loop would shrink past r (dividing by elements not in the window). Edge cases like this are what interviewers test.

---

### 5.10 Subarrays with K Different Integers (LC 992, Hard) ⭐ · exactly = atMost − atMost
```java
public int subarraysWithKDistinct(int[] nums, int k) {
    return atMostKDistinct(nums, k) - atMostKDistinct(nums, k - 1);
}

private int atMostKDistinct(int[] nums, int k) {
    int[] count = new int[nums.length + 1];        // values are in [1, n]: array instead of a map
    int l = 0, distinct = 0, total = 0;
    for (int r = 0; r < nums.length; r++) {
        if (count[nums[r]]++ == 0) distinct++;
        while (distinct > k) {
            if (--count[nums[l]] == 0) distinct--;
            l++;
        }
        total += r - l + 1;
    }
    return total;
}
```
**Same trick, other problems:** 930 Binary Subarrays With Sum, 1248 Count Number of Nice Subarrays, 2062 Count Vowel Substrings.

---

### 5.11 Minimum Window Substring (LC 76, Hard) ⭐ · Template 3 + missing counter

**Problem.** Smallest window of `s` containing every character of `t` (with multiplicity).

**Think it through.**
- Valid = window covers t. Covering is **grow-safe**: a bigger window still covers it. So use Template 3 (shortest): expand r until valid, then shrink while still valid.
- State: `need[c]` = how many more of c the window still needs (it may go **negative**, meaning surplus). `missing` = total characters still needed. The window is valid iff `missing == 0`.

```java
public String minWindow(String s, String t) {
    if (t.length() > s.length()) return "";
    int[] need = new int[128];
    for (int i = 0; i < t.length(); i++) need[t.charAt(i)]++;
    int missing = t.length();                          // characters of t not yet covered
    int l = 0, bestLen = Integer.MAX_VALUE, bestStart = 0;
    for (int r = 0; r < s.length(); r++) {
        if (need[s.charAt(r)]-- > 0) missing--;        // it was still needed → one fewer missing
        while (missing == 0) {                         // window covers t
            if (r - l + 1 < bestLen) { bestLen = r - l + 1; bestStart = l; }
            if (++need[s.charAt(l)] > 0) missing++;    // dropping s[l] uncovers a needed char
            l++;
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + bestLen);
}
```
**Why `need` can go negative and that's fine:** a negative value means the window has extra copies. When such a char leaves, `++need` stays ≤ 0, so `missing` doesn't change. Only when it climbs above 0 did we lose something essential. One array does the work of two maps.

**Complexity:** O(|s| + |t|). Record `bestStart`/`bestLen` and call `substring` once at the end. Calling it on every improvement is a hidden O(n²) in the worst case.

---

### 5.12 Minimum Operations to Reduce X to Zero (LC 1658) · Reframe to a window

**Problem.** Remove elements from either end so the removed sum is exactly x. Minimise removals.

**Think it through: invert the question.** Removing from both ends leaves a **contiguous middle**. Minimising removals = **maximising the middle**, whose sum must be `total − x`. All values are positive → longest window with sum exactly `target` is a clean window problem (sum only grows with size).

```java
public int minOperations(int[] nums, int x) {
    int total = 0;
    for (int v : nums) total += v;
    int target = total - x;                          // the middle block we keep
    if (target < 0) return -1;
    int l = 0, sum = 0, longest = -1;
    for (int r = 0; r < nums.length; r++) {
        sum += nums[r];
        while (sum > target) sum -= nums[l++];
        if (sum == target) longest = Math.max(longest, r - l + 1);
    }
    return longest == -1 ? -1 : nums.length - longest;
}
```
**Transferable move:** "take from both ends" ⟺ "keep a middle window". Also 1423 Maximum Points You Can Obtain from Cards.

---

## 6. The staff-engineer lens: windows in real systems

- **Rate limiting** (API gateways): "at most N requests per user per 60 s". A *sliding-window log* stores timestamps and evicts old ones (Template 1 on time). A *sliding-window counter* approximates it with two fixed buckets to save memory. Designing a rate limiter is a classic system-design question, and it *is* this lesson.
- **TCP flow control** uses a sliding window of unacknowledged bytes.
- **Stream processing** (Kafka Streams, Flink): tumbling windows (fixed, non-overlapping) vs sliding/hopping windows, the same templates over event time.
- **Monitoring:** "p99 latency over the last 5 minutes", "error rate over a rolling window". Moving aggregates need O(1) add/remove state, exactly section 3. (Max/percentile need deques, heaps or sketches.)

**Follow-up interviewers love:** *"Now the input is an infinite stream and you can't store it."* For a fixed window of size k you need O(k) memory (the elements must be evicted later). For unbounded windows, only aggregates that can be updated incrementally (sum, count, min-so-far) work. That's the dividing line between exact and approximate streaming algorithms.

---

## 7. Practice ladder

| # | Problem | Level | What it teaches |
|---|---|---|---|
| 1 | 121 Best Time to Buy and Sell Stock ⭐ | 🟢 | Running minimum as a degenerate window |
| 2 | 643 Maximum Average Subarray I | 🟢 | Fixed window |
| 3 | 1456 Maximum Number of Vowels in a Substring of Given Length | 🟡 | Fixed window with a count |
| 4 | 219 Contains Duplicate II | 🟢 | Window as a set of the last k |
| 5 | 3 Longest Substring Without Repeating ⭐ | 🟡 | Template 2 + jump version |
| 6 | 1004 Max Consecutive Ones III ⭐ | 🟡 | Reframe to "at most k zeros" |
| 7 | 1493 Longest Subarray of 1's After Deleting One Element | 🟡 | Same reframe, off-by-one |
| 8 | 904 Fruit Into Baskets | 🟡 | At most 2 distinct |
| 9 | 424 Longest Repeating Character Replacement ⭐ | 🟡 | maxFreq argument |
| 10 | 567 Permutation in String ⭐ | 🟡 | Matches counter |
| 11 | 438 Find All Anagrams in a String | 🟡 | Diff array |
| 12 | 209 Minimum Size Subarray Sum ⭐ | 🟡 | Template 3 |
| 13 | 713 Subarray Product Less Than K | 🟡 | Template 4 + edge case |
| 14 | 1658 Minimum Operations to Reduce X to Zero ⭐ | 🟡 | Invert the question |
| 15 | 1423 Maximum Points You Can Obtain from Cards | 🟡 | Same inversion |
| 16 | 2958 Length of Longest Subarray With at Most K Frequency | 🟡 | Frequency constraint |
| 17 | 1838 Frequency of the Most Frequent Element | 🟡 | Sort + window + cost formula |
| 18 | 76 Minimum Window Substring ⭐ | 🔴 | Template 3 + missing counter |
| 19 | 992 Subarrays with K Different Integers ⭐ | 🔴 | exactly = atMost − atMost |
| 20 | 239 Sliding Window Maximum | 🔴 | Window + monotonic deque (preview of topic 8) |

---

## 8. Self-test

<details><summary>1. State the exact property that makes a sliding window correct, and why it implies O(n).</summary>

Validity must be monotone: shrink-safe (if [l, r] is valid then [l', r] is valid for all l ≤ l' ≤ r) for longest/counting problems, or grow-safe (valid stays valid when the window extends left) for shortest problems. Either way the boundary L(r) between valid and invalid left ends never decreases as r grows, so l only moves forward. Each element is added once and removed once: O(n).
</details>

<details><summary>2. Why does "longest" record after the while loop, but "shortest" records inside it?</summary>

Longest: shrink while *invalid*; after the loop the window is valid and as long as possible for this r. Shortest: shrink while *valid*; every window seen inside the loop is valid, and each shrink tries a shorter one, so record before shrinking.
</details>

<details><summary>3. On "abba", what goes wrong with <code>l = lastSeen[c] + 1</code> without the <code>>= l</code> check?</summary>

At r = 3 ('a'), lastSeen['a'] = 0 is outside the window [2, 3]. Setting l = 1 moves l backwards, so the window [1, 3] = "bba" contains a repeat and the answer becomes 3 instead of 2.
</details>

<details><summary>4. Why can't you count "exactly K distinct" subarrays directly with one window?</summary>

"Exactly K" isn't shrink-safe: removing an element can drop the count to K−1, so the valid left ends for a fixed r aren't a suffix range. "At most K" is shrink-safe, so compute atMost(K) − atMost(K−1).
</details>

<details><summary>5. In LC 424, maxFreq is never decreased. Why does the algorithm still return the right answer?</summary>

The answer only increases when a window of size best+1 is valid, which needs a letter count of at least best+1−k, i.e. larger than any maxFreq seen before. A stale maxFreq can keep the window from shrinking, but it can never make best grow incorrectly.
</details>

<details><summary>6. Minimum Size Subarray Sum with negative numbers: why does the window fail, and what replaces it?</summary>

Removing a negative from the left increases the sum, so "shrink while sum ≥ target" can skip valid windows, and growing doesn't monotonically increase the sum. Replace with prefix sums + a monotonic deque of candidate starts (LC 862).
</details>

<details><summary>7. In Minimum Window Substring, why is it fine that need[c] goes negative?</summary>

Negative means surplus copies are in the window. Removing a surplus copy brings need[c] back towards 0 without making it positive, so coverage is unaffected and missing doesn't change. missing increases only when need[c] becomes > 0, i.e. a required copy is lost.
</details>

<details><summary>8. "Take k cards from either end to maximise the sum." What's the window?</summary>

Taking k from the ends leaves a contiguous middle of length n−k. Maximising the taken sum = minimising the middle's sum. That's a fixed-size window of n−k (LC 1423).
</details>

---

## 9. Interview playbook

> *"Contiguous substring, longest, with a 'no repeats' condition. That condition is shrink-safe: if a window has no repeats, any smaller window ending at the same place has none either. So a sliding window works and the left edge never moves back, giving O(n). State: last-seen index per character. When the current character's last occurrence is inside the window, I jump l past it. I need the 'inside the window' check, otherwise l could move backwards on input like 'abba'."*

Notice the pattern across all four lessons: **brute force → the waste → the property that removes it → technique chosen *because of that property* → the edge case that proves you understand it.** That's the whole game.

**Back to:** [Phase 2 overview](README.md) · **Next in the main guide:** Topic 5, Binary Search
