# Topic 0: DP From Zero
### *Dynamic programming is recursion that remembers.*

**Before you start:** you only need to know Java methods, arrays, and `for` loops. If you've solved Two Sum with a HashMap, you already know the core move of DP: you just haven't called it that yet.

**By the end of this lesson you will:**
- understand *why* plain recursion can be painfully slow, with real numbers;
- fix it two ways: **memoization** (top-down) and **tabulation** (bottom-up);
- shrink the memory with **space optimisation**;
- know the **8-step DP Recipe** that every later lesson uses;
- solve Climbing Stairs (LC 70) four different ways, and know why each one works.

---

## 1. Why DP feels scary (and why it shouldn't)

DP has a reputation because people see the final 5-line answer, like `dp[i] = dp[i-1] + dp[i-2]`, and think they were supposed to *guess* it. Nobody guesses it. Everyone does the same three boring steps:

1. Write a slow recursive solution (you can always do this).
2. Notice it solves the same small problem again and again.
3. Save each answer the first time, and look it up after that.

That's it. Step 3 is exactly what you did in Two Sum: **"turn a search into a lookup."** DP is **"turn a recomputation into a lookup."**

> **The promise of this phase:** you will never have to "see" a DP formula out of thin air. You will *derive* it from a brute-force recursion, every single time.

---

## 2. The idea in everyday words

Write `1 + 1 + 1 + 1 + 1 + 1 + 1 + 1` on paper and ask a friend "what's that?". They count: **8**.

Now write one more `+ 1` at the end and ask again. They answer **9** instantly. They didn't recount. They **remembered** 8 and added 1.

That is dynamic programming: **remember answers to smaller problems so you never redo them.**

A second picture: a staircase. To know how many ways there are to reach step 10, you only need the answers for steps 9 and 8. If you wrote those down earlier, step 10 takes one addition.

---

## 3. Recursion in 5 minutes

**Recursion** means a method calls itself on a smaller version of the same problem. Every recursive method has two parts:

| Part | What it does | Example in `fib` |
|---|---|---|
| **Base case** | The tiny input you can answer directly, without calling yourself | `fib(0) = 0`, `fib(1) = 1` |
| **Recursive case** | Breaks the problem into smaller ones and combines their answers | `fib(n) = fib(n-1) + fib(n-2)` |

The **Fibonacci numbers** are: 0, 1, 1, 2, 3, 5, 8, 13, ... Each one is the sum of the two before it.

```java
public long fib(int n) {
    // base case: fib(0) = 0 and fib(1) = 1, no more calls needed
    if (n <= 1) {
        return n;
    }
    // recursive case: ask for the two smaller answers and add them
    return fib(n - 1) + fib(n - 2);
}
```

This is correct, and it's the brute force. Now let's see why it's slow.

---

## 4. The problem: the same work, again and again

Here is every call `fib(5)` makes. Each box is one method call. The red boxes are calls that redo work some other box already did.

```mermaid
flowchart TD
    A["fib(5)"] --> B["fib(4)"]
    A --> C["fib(3)"]
    B --> D["fib(3)"]
    B --> E["fib(2)"]
    D --> F["fib(2)"]
    D --> G["fib(1)"]
    F --> H["fib(1)"]
    F --> I["fib(0)"]
    E --> J["fib(1)"]
    E --> K["fib(0)"]
    C --> L["fib(2)"]
    C --> M["fib(1)"]
    L --> N["fib(1)"]
    L --> O["fib(0)"]
    classDef repeat fill:#f8d7da,stroke:#c0392b
    class C,E,L repeat
```

`fib(3)` is computed **twice**. `fib(2)` is computed **three** times. As `n` grows, the repeats explode, because every call splits into two more calls.

**Real measurements** (I ran plain recursion on a laptop and counted calls):

| n | fib(n) | calls made | time |
|---|---|---|---|
| 5 | 5 | 15 | 0 ms |
| 10 | 55 | 177 | 0 ms |
| 20 | 6,765 | 21,891 | 0 ms |
| 30 | 832,040 | 2,692,537 | 2 ms |
| 40 | 102,334,155 | 331,160,281 | 321 ms |
| 45 | 1,134,903,170 | 3,672,623,805 | 3,569 ms |

Going from 40 to 45 made it **11× slower**. Each +1 to `n` multiplies the work by about 1.6. That's **exponential time**, roughly O(1.6ⁿ). At `n = 60`, the computer would need hours.

But how many *different* questions are there? Only `fib(0)`, `fib(1)`, ..., `fib(n)`: **n + 1 questions**. We're asking 46 different questions 3.6 billion times.

---

## 5. The two ingredients of every DP problem

| Term | Full name | What it means | Example |
|---|---|---|---|
| **Subproblem** | smaller problem | The same question asked about a smaller input | `fib(3)` is a subproblem of `fib(5)` |
| **Overlapping subproblems** | the same subproblems repeat | Different branches of the recursion ask the same question | `fib(2)` asked 3 times inside `fib(5)` |
| **Optimal substructure** | the best answer is built from best smaller answers | You can build the full answer from answers to subproblems | `fib(5)` = `fib(4)` + `fib(3)` |
| **State** | the inputs that define a subproblem | What you would use as the key in a cache | `n` in `fib(n)` |
| **DP** | dynamic programming | Solve each state once, store it, reuse it | the whole idea of this phase |

If a problem has **both** ingredients, DP turns exponential time into polynomial time (n, n², ...).

(The name "dynamic programming" is historical. It has nothing to do with "dynamic" or "programming" in the coding sense. Richard Bellman picked it in the 1950s partly because it sounded impressive. Don't read meaning into it.)

---

## 6. Fix 1: Memoization (top-down)

**Memoization** (from "memo", a note to yourself) = keep the recursion, but before computing a state, check whether you already wrote its answer down.

**Top-down** means you start from the big question, `fib(n)`, and recurse *down* to the small ones.

```java
// memo[i] holds fib(i) once computed, or -1 meaning "not computed yet"
private long[] memo;

public long fib(int n) {
    // one slot for every state 0..n
    memo = new long[n + 1];
    // -1 is safe as "empty" because Fibonacci numbers are never negative
    Arrays.fill(memo, -1);
    return solve(n);
}

private long solve(int n) {
    // base case, same as before
    if (n <= 1) {
        return n;
    }
    // already solved this state? just look it up
    if (memo[n] != -1) {
        return memo[n];
    }
    // first time: compute it the slow way, exactly like brute force
    long answer = solve(n - 1) + solve(n - 2);
    // write it down before returning, so nobody computes it again
    memo[n] = answer;
    return answer;
}
```

Compare this to the brute force: it's the **same recursion** plus 2 lines (look up, write down). That's the whole trick.

**Measured calls with memo:**

| n | plain calls | memo calls |
|---|---|---|
| 30 | 2,692,537 | 59 |
| 40 | 331,160,281 | 79 |
| 45 | 3,672,623,805 | 89 |

Time drops from O(1.6ⁿ) to **O(n)**: each state is computed once, and each computation does O(1) work.

**Why `-1` as the "empty" marker?** An empty slot needs a value that can never be a real answer. Fibonacci numbers are ≥ 0, so `-1` can't be confused with a real result. If answers could be negative, you'd use a `Long` (`null` = empty) or a separate `boolean[] done`.

---

## 7. Fix 2: Tabulation (bottom-up)

**Tabulation** (from "table") = forget recursion. Fill an array from the smallest state up to the biggest, with a loop.

**Bottom-up** means you start from the base cases at the *bottom* and build *up* to `n`.

```java
public long fib(int n) {
    // fib(0) and fib(1) are answered directly
    if (n <= 1) {
        return n;
    }
    // dp[i] = the i-th Fibonacci number
    long[] dp = new long[n + 1];
    // base cases go in first
    dp[0] = 0;
    dp[1] = 1;
    // fill left to right: when we compute dp[i], dp[i-1] and dp[i-2] are already filled
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    // the last slot is the answer
    return dp[n];
}
```

**Dry run**, `n = 6`:

| i | dp[i-2] | dp[i-1] | dp[i] | table after |
|---|---|---|---|---|
| start | | | | `[0, 1, _, _, _, _, _]` |
| 2 | 0 | 1 | 1 | `[0, 1, 1, _, _, _, _]` |
| 3 | 1 | 1 | 2 | `[0, 1, 1, 2, _, _, _]` |
| 4 | 1 | 2 | 3 | `[0, 1, 1, 2, 3, _, _]` |
| 5 | 2 | 3 | 5 | `[0, 1, 1, 2, 3, 5, _]` |
| 6 | 3 | 5 | 8 | `[0, 1, 1, 2, 3, 5, 8]` |

The key question in bottom-up is **order**: when you compute `dp[i]`, everything it needs must already be in the table. Here `dp[i]` needs smaller indices, so we loop from small to big.

---

## 8. Fix 3: Space optimisation

Look at the loop: `dp[i]` only ever reads `dp[i-1]` and `dp[i-2]`. Everything older is never read again. So keep just two variables.

```java
public long fib(int n) {
    // fib(0) and fib(1) are answered directly
    if (n <= 1) {
        return n;
    }
    // prev2 = fib(i-2), starts as fib(0)
    long prev2 = 0;
    // prev1 = fib(i-1), starts as fib(1)
    long prev1 = 1;
    for (int i = 2; i <= n; i++) {
        // the new value from the two before it
        long current = prev1 + prev2;
        // slide the window forward: the old prev1 becomes prev2
        prev2 = prev1;
        // and the new value becomes prev1
        prev1 = current;
    }
    // after the loop, prev1 holds fib(n)
    return prev1;
}
```

Memory: O(n) → **O(1)**. Time stays O(n).

**Order of the two assignments matters.** If you wrote `prev1 = current;` first, you'd lose the old `prev1` before copying it into `prev2`. Trace it by hand once to see it break.

**Overflow check:** `fib(92)` = 7,540,113,804,746,346,429 is the largest that fits in a `long`. `fib(93)` overflows and prints `-6246583658587674878`. A negative Fibonacci number is the classic sign of overflow. Interview problems usually say "return it modulo 10⁹+7" for this reason.

---

## 9. The four versions side by side

```mermaid
flowchart LR
    A["1. Brute-force recursion<br/>correct, exponential"] --> B["2. Memoization<br/>+ cache, O(n) time"]
    B --> C["3. Tabulation<br/>loop fills table, O(n)"]
    C --> D["4. Space optimised<br/>keep only what's needed, O(1) memory"]
```

| | Top-down (memo) | Bottom-up (table) |
|---|---|---|
| How it runs | recursion + cache | loops over a table |
| Easy to write from brute force? | **Yes**: add 2 lines | needs you to work out the fill order |
| Solves only needed states? | yes, only what the recursion reaches | no, fills every cell |
| Risk | **stack overflow** on deep recursion (n ≈ 10⁴–10⁵ in Java) | none from depth |
| Space optimisation | hard | natural |
| Speed in practice | slower (method call overhead) | faster |

**Rule for this phase:** derive with top-down, then convert to bottom-up. Interviewers love asking "can you do it without recursion?" and "can you reduce the memory?".

---

## 10. The 8-step DP Recipe

Every worked problem in lessons 01–12 follows these steps. Learn them now.

| Step | Question you ask | Fibonacci answer |
|---|---|---|
| 1. **Brute force** | Can I write a slow recursion? | `fib(n) = fib(n-1) + fib(n-2)` |
| 2. **State** | What's the smallest info that pins down a subproblem? | just `n` |
| 3. **Meaning sentence** | What does `dp[i]` mean, in plain words? | **dp[i] = the i-th Fibonacci number** |
| 4. **Transition** | How is a state built from smaller states? ("What's the last step?") | `dp[i] = dp[i-1] + dp[i-2]` |
| 5. **Base cases** | Which states can I answer directly? | `dp[0] = 0`, `dp[1] = 1` |
| 6. **Order** | Which states must be computed first? | small `i` before big `i` |
| 7. **Answer** | Which state holds the final answer? | `dp[n]` |
| 8. **Complexity** | number of states × work per state | (n+1) × O(1) = O(n) |

> **Step 3 is the most important step in all of DP.** If you can't write the meaning sentence, you don't have a DP yet: stop and think. Most wrong DP solutions come from a meaning sentence that was never written down.

---

## 11. Worked problem: Climbing Stairs (LC 70)

**Problem.** A staircase has `n` steps. Each move, you climb either **1 or 2** steps. How many different ways can you reach the top?

`n = 3` → **3** ways: `1+1+1`, `1+2`, `2+1`.

### Think it through, using the Recipe

**1. Brute force.** Stand at step `n` and ask: *"what was my last move?"* Either a 1-step from step `n-1` or a 2-step from step `n-2`. These two groups of ways never overlap (their last moves differ), so:

`ways(n) = ways(n-1) + ways(n-2)`

**2. State.** Just the step number `i`.

**3. Meaning sentence.** **dp[i] = the number of different ways to reach step i from the ground.**

**4. Transition.** `dp[i] = dp[i-1] + dp[i-2]` (last move was 1 or 2).

**5. Base cases.** `dp[0] = 1`: there's exactly one way to be on the ground, which is doing nothing. `dp[1] = 1`: one single step.

> Why is `dp[0] = 1` and not 0? "Doing nothing" is one valid way to stand where you already are. Check it: `dp[2] = dp[1] + dp[0] = 1 + 1 = 2` (`1+1` and `2`). ✓ If `dp[0]` were 0, you'd get 1, which is wrong.

**6. Order.** Small `i` first.

**7. Answer.** `dp[n]`.

**8. Complexity.** n states × O(1) = **O(n) time**.

Notice that this is the Fibonacci recurrence wearing a costume. Recognising that two problems share the same recurrence is a big part of DP skill.

### Version 1: brute-force recursion

```java
public int climbStairs(int n) {
    // step 0 (ground) or step 1: exactly one way
    if (n <= 1) {
        return 1;
    }
    // last move was 1 step (from n-1) or 2 steps (from n-2)
    return climbStairs(n - 1) + climbStairs(n - 2);
}
```
Correct, but exponential. LeetCode times out on large `n`.

### Version 2: memoization

```java
// memo[i] = number of ways to reach step i, or -1 if not computed yet
private int[] memo;

public int climbStairs(int n) {
    // one slot per step 0..n
    memo = new int[n + 1];
    // -1 is safe as "empty": the number of ways is never negative
    Arrays.fill(memo, -1);
    return ways(n);
}

private int ways(int i) {
    // ground or first step: one way
    if (i <= 1) {
        return 1;
    }
    // already solved? look it up
    if (memo[i] != -1) {
        return memo[i];
    }
    // last move was 1 step or 2 steps
    int total = ways(i - 1) + ways(i - 2);
    // remember it
    memo[i] = total;
    return total;
}
```

### Version 3: tabulation

```java
public int climbStairs(int n) {
    // dp[i] = number of ways to reach step i
    int[] dp = new int[n + 1];
    // one way to stay on the ground: do nothing
    dp[0] = 1;
    // one way to reach step 1: a single 1-step (LeetCode guarantees n >= 1, so dp[1] exists)
    dp[1] = 1;
    // each step = ways ending with a 1-step + ways ending with a 2-step
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    return dp[n];
}
```

### Version 4: space optimised

```java
public int climbStairs(int n) {
    // ways to reach step i-2, starting at step 0
    int prev2 = 1;
    // ways to reach step i-1, starting at step 1
    int prev1 = 1;
    for (int i = 2; i <= n; i++) {
        // ways to reach step i
        int current = prev1 + prev2;
        // move the window up one step
        prev2 = prev1;
        prev1 = current;
    }
    // if n is 0 or 1 the loop never runs and prev1 = 1, which is correct
    return prev1;
}
```

**Dry run** (version 4), `n = 5`:

| i | prev2 (before) | prev1 (before) | current | meaning |
|---|---|---|---|---|
| 2 | 1 | 1 | 2 | 2 ways to reach step 2 |
| 3 | 1 | 2 | 3 | 3 ways to reach step 3 |
| 4 | 2 | 3 | 5 | 5 ways to reach step 4 |
| 5 | 3 | 5 | **8** | 8 ways to reach step 5 |

Real output for `n = 1..6`: `1 2 3 5 8 13`. All four versions agree for every `n` from 1 to 30 (I checked). `n = 45` (LeetCode's max) gives 1,836,311,903, which still fits in an `int` (max ≈ 2.1 × 10⁹).

**The trap.** Using `dp[0] = 0`. It feels natural ("zero steps, zero ways"), but it makes `dp[2] = 1` instead of 2. Base cases must make the transition give correct answers for small inputs. **Always check your base cases by hand on `n = 2` and `n = 3`.**

**Follow-ups a senior interviewer asks:**
1. *"Now you can climb 1, 2, or 3 steps."* → `dp[i] = dp[i-1] + dp[i-2] + dp[i-3]`. Same recipe.
2. *"You can climb any step size in a given array `steps`."* → `dp[i] = sum of dp[i - s] for each s in steps where i - s ≥ 0`. This is Coin Change II's cousin; lesson 01 explains the difference.
3. *"Some steps are broken."* → `dp[broken] = 0`. The transition stays the same.
4. *"n is 10¹⁸."* → O(n) is too slow. Matrix exponentiation gives O(log n) (lesson 12).

---

## 12. How to recognise a DP problem

**Strong signals:**
- "**number of ways** to ...", "count the ..."
- "**minimum / maximum** cost / length / profit"
- "**is it possible** to reach / make / partition ..."
- at each step you make a **choice** (take it or skip it, go left or right, 1 step or 2)
- you tried greedy ("always pick the best-looking option") and found a counterexample
- your brute-force recursion has parameters that **repeat** across branches

**Anti-signals:**
- you need to **list every** solution (all permutations, all subsets) → backtracking; the output itself is exponential
- a simple greedy choice is provably correct → greedy is simpler
- the state would need to remember the **whole history** (e.g. the exact set of visited cells in a big grid) → too many states for DP

**Next level:** [Spotting DP](pattern-recognition.md) turns these signals into Aditya Verma's two-question test (choice + optimal), Striver's 3-step recurrence shortcut, and one "spot-it card" per DP family.

---

## 13. The fear list

| What you might think | What's actually true |
|---|---|
| "I can't see the formula." | Nobody can at first. Write the brute-force recursion, then add a cache. The formula is just the recursion's return line. |
| "There are too many DP patterns." | There are ~10 families (lessons 01–11), and they all use the same 8 steps. |
| "My DP gives wrong answers and I can't tell why." | 90% of the time it's the meaning sentence or a base case. Print the table for a tiny input and check each cell by hand. |
| "Bottom-up order is confusing." | Draw arrows: which cells does `dp[i]` read? Make the loop visit those first. |
| "Hard DP problems look impossible." | They're usually two simple ideas stacked together. Every lesson ends with those. |

---

## 14. Practice ladder (do in order)

Solve each with **all four versions** (brute → memo → table → O(1) space). Yes, all four. This builds the muscle you'll use for 6 weeks.

| # | Problem | Why |
|---|---|---|
| 🟢 | 509 Fibonacci Number | the lesson's example, write it from memory |
| 🟢 | 70 Climbing Stairs | Recipe on a "count the ways" problem |
| 🟢 | 1137 N-th Tribonacci Number | 3 previous values instead of 2; check: `T(4) = 4`, `T(25) = 1389537` |
| 🟢 | 746 Min Cost Climbing Stairs | first **min** DP: same shape, `min` instead of `+` |

Then go to [01 1D / Linear DP](01-1d-dp.md).

---

## 15. Self-test

**1.** What two properties must a problem have for DP to help?
<details><summary>Answer</summary>

**Overlapping subproblems** (the same smaller question is asked many times) and **optimal substructure** (the full answer can be built from answers to smaller questions). Without overlap, memoization saves nothing; without substructure, there's no transition.
</details>

**2.** Why is plain recursive `fib(n)` exponential but memoized `fib(n)` linear?
<details><summary>Answer</summary>

Plain recursion makes two calls per call, so the call tree roughly doubles each level (about 1.6ⁿ calls). With memo, each of the n+1 states is computed once; every other call returns from the cache in O(1). Total O(n).
</details>

**3.** In the memo version, what goes wrong if you forget the line `memo[n] = answer;`?
<details><summary>Answer</summary>

Nothing is ever stored, so the cache check always misses. You get the correct answer but with the original exponential running time. It's a silent performance bug: tests pass on small inputs and time out on large ones.
</details>

**4.** In space-optimised Fibonacci, what happens if you write `prev1 = current;` before `prev2 = prev1;`?
<details><summary>Answer</summary>

`prev2` gets the *new* value instead of the old `prev1`, so both variables hold the same number. From then on the sequence is wrong: you'd get doubling (1, 2, 4, 8, ...) instead of Fibonacci.
</details>

**5.** Why is `dp[0] = 1` in Climbing Stairs?
<details><summary>Answer</summary>

There's exactly one way to be at the ground: take no moves. It's also the value that makes `dp[2] = dp[1] + dp[0] = 2` correct. A good base case is one that makes the transition correct for the smallest real inputs.
</details>

**6.** Name one advantage of top-down and one of bottom-up.
<details><summary>Answer</summary>

Top-down: easy to write from brute force, and it only visits reachable states. Bottom-up: no recursion depth limit (no stack overflow), usually faster, and easy to space-optimise.
</details>

**7.** What's the time complexity formula for any DP?
<details><summary>Answer</summary>

**Number of states × work per transition.** Fibonacci: n states × O(1) = O(n). In later lessons you'll see e.g. n² states × O(n) transition = O(n³).
</details>

**8.** `fib(93)` printed a negative number. Why, and what do interview problems do about it?
<details><summary>Answer</summary>

It overflowed `long` (max ≈ 9.2 × 10¹⁸); the value wrapped around to negative. Problems ask for the answer modulo 10⁹+7, and you take `% MOD` after every addition so numbers stay small.
</details>

---

## 16. Interview playbook

- Say the brute-force recursion first, out loud, with its complexity. It shows you understand the problem before optimising.
- Point at the **repeated subproblem** explicitly: "`ways(3)` is computed from both `ways(4)` and `ways(5)`."
- State the **meaning sentence** before writing any table code.
- Justify every **base case** with a tiny example.
- Give the complexity as "states × transition".
- Offer the space optimisation unprompted: "each state only reads the previous two, so I can keep two variables."
- Mention overflow and recursion depth as risks, and how you'd handle them.

---

## The one trap to remember

**Wrong base cases.** The transition is usually the easy part; the base case is where DP solutions quietly break. Before you trust any DP, compute the answer for the smallest 2–3 inputs **by hand** and check that your table gives the same numbers.
