# Topic 11: State-Machine DP, Game DP, Probability & Expected Value DP
*When "where am I in the array" is not enough, add "what mode am I in", "whose turn is it", or "how likely is this".*

**Before you start:** [00 DP From Zero](00-dp-from-zero.md) (memoization, tabulation, the DP Recipe), Topic 1 (linear DP) and Topic 6 (interval DP, for `dp[l][r]`). You should be able to write `dp[i]` for House Robber without looking.

**Spot it first:** [Spotting DP → Stocks / state machine card](pattern-recognition.md#spot-it-cards) and the games / probability lines of the last card.

**By the end of this lesson you will:**
- turn a problem with "modes" (holding a stock, cooling down, last letter used) into a small **state diagram**, then read the DP straight off the arrows;
- solve two-player games with **win/lose states** and with the **score-difference** trick `dp[l][r]`;
- understand **probability** and **expected value** from zero, and write probability DP and expected-value DP, including the "self-loop" algebra from AtCoder Sushi;
- solve 12 worked problems with full reasoning and know what a senior interviewer asks next.

Quick reminder from Lesson 00: a DP is a recursion whose repeated calls you cache (**top-down = memoization**) or whose answers you fill in a table in dependency order (**bottom-up = tabulation**). Every problem below walks the same 8-step **DP Recipe**.

---

## 1. The idea in everyday words

This lesson has three parts. They look different, but they share one move: **the index alone is not enough to describe where you are, so you add one more piece of information to the state.**

**Part A: state machines.** Think of a traffic light. At any moment it is in one *mode*: red, green, or yellow. From each mode only some next modes are allowed (green never jumps straight to red without yellow). Stock problems work the same way. On any day you are in a mode: "I hold a share", "I just sold", "I am resting". The rules of the problem are just the arrows between modes. Once you draw the arrows, the DP writes itself: one variable per mode, one `max` per arrow coming in.

**Part B: games.** Two friends play a game where nobody hides anything (no cards face down, no dice). Both play perfectly. Who wins? Think backwards. If it's my turn and I can make a move that puts my friend in a hopeless spot, I am in a winning spot. If *every* move I have hands my friend a winning spot, I am the one who is stuck. That single sentence is all of game DP.

**Part C: probability and expected value.** You roll a die. "Probability" is how often something happens if you repeat the experiment many times (a 6 shows up about 1 time in 6). "Expected value" is the long-run *average* result (the average die face is 3.5). Probability DP asks "what fraction of all random futures end in this state?" Expected-value DP asks "on average, how many more steps until I finish, from this state?" Both are ordinary DP; the only change is that the transition multiplies by probabilities instead of taking `max` or adding counts.

```mermaid
flowchart TD
    A[Plain DP: state = index i] --> B{Is i enough to decide the future?}
    B -->|Yes| C[Topic 1 style linear DP]
    B -->|No: there is a mode| D[Part A: add mode to state]
    B -->|No: two players alternate| E[Part B: state = position, value = for player to move]
    B -->|No: outcome is random| F[Part C: value = probability or average]
```

---

## 2. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| State machine | Finite state machine | A fixed set of modes plus allowed moves between them | Stock: `hold`, `sold`, `rest` |
| Transition | State transition | One arrow: "from mode X, doing Y, you land in mode Z" | `rest --buy--> hold` |
| Rolling variables | Space-optimised DP | Keep only today's value for each mode, not the whole table | `hold`, `sold`, `rest` as three `int`s |
| Impartial game | (same) | Both players have the same moves; only the position matters | Stones: anyone may take 2 or 3 |
| Winning / losing position | W / L position | W: the player to move can force a win. L: whatever they do, they lose | 0 stones left, your turn: L |
| Minimax | Minimise the maximum | I maximise my result assuming you then do your best against me | Take left or right end, whichever is better *after* your reply |
| Score difference | (my total − your total) | One number that captures a two-player score game from the mover's view | `dp[l][r] = max(a[l] − dp[l+1][r], a[r] − dp[l][r−1])` |
| Probability | P(event) | Fraction of equally weighted futures where the event happens, between 0 and 1 | P(die shows 6) = 1/6 |
| Independent events | (same) | One doesn't change the chances of the other; multiply their probabilities | P(two heads with a fair coin) = 1/2 × 1/2 |
| Expected value | E[X], the mean | Long-run average of a random number: Σ value × probability | E[die] = (1+2+…+6)/6 = 3.5 |
| Linearity of expectation | (same) | E[X + Y] = E[X] + E[Y], always, even when X and Y depend on each other | E[sum of two dice] = 3.5 + 3.5 = 7 |
| Self-loop | (same) | A random step that can leave you in the *same* state | Sushi: you pick an empty plate, nothing changes |
| Monte Carlo | Random simulation | Estimate a probability by simulating many random runs and averaging | Roll a virtual die 1,000,000 times |

---

## 3. How to recognise these problems

| Strong signal | Which part |
|---|---|
| "You may buy/sell…", "cooldown", "at most k transactions", "fee per transaction" | A: state machine |
| "Strings where letter X may only be followed by Y/Z", "a robot that can be in mode M" | A: state machine (counting) |
| "Two players, alternating turns, both play optimally" | B: games |
| "Return true if player 1 can win" / "maximum score player 1 can get" | B: games |
| "Probability that…", "each with probability p", "uniformly at random" | C: probability DP |
| "Expected number of steps / operations / rolls" | C: expected-value DP |

**Anti-signals:**
- A game with hidden information or luck (poker) is not game DP; that is a different field.
- A game where you can return to an earlier position forever (cycles) needs graph search on states (retrograde BFS), not plain DP. Every game in this lesson strictly shrinks (fewer stones, shorter array), so there are no cycles.
- "Probability" over a huge continuous space (geometry) is math, not DP.
- If `dp[i]` alone already decides the future, don't add a mode. Extra dimensions cost time.

---

## 4. Templates

| Pattern | State | Transition shape | Answer |
|---|---|---|---|
| A1 Mode machine (max) | `mode[i]` for each mode | `newMode = max over incoming arrows (oldMode + gain)` | best "not holding" mode at the end |
| A2 Mode machine with a counter | `buy[j]`, `sell[j]` for j = transactions used | same, `j` grows by 1 on one arrow | `sell[k]` |
| A3 Mode machine (count) | `count[letter]` | `newCount[x] = Σ count[y]` over arrows `y → x` | Σ over modes, mod 1e9+7 |
| B1 Win/lose | `win[x]` = player to move wins with x left | `win[x] = OR over moves (!win[x − move])` | `win[start]` |
| B2 Score difference | `dp[l][r]` = mover's best (mine − theirs) | `max(a[l] − dp[l+1][r], a[r] − dp[l][r−1])` | `dp[0][n−1] >= 0` |
| B3 Score with extra rule | `dp[i][M]` = mover's best total from suffix i | `max over x (suffix[i] − dp[i+x][newM])` | `dp[0][1]` |
| C1 Probability forward | `dp[step][state]` = P(being here) | `next[s'] += dp[s] × P(s → s')` | sum over goal states |
| C2 Expected value backward | `E[state]` = expected steps to finish | `E[s] = 1 + Σ P(s → s') × E[s']`, solve for self-loop | `E[start]` |

Two directions to keep straight:
- **Probability** usually flows **forward** from the start ("where can I be after t steps?").
- **Expected value** usually flows **backward** from the end ("how far am I from finishing?"), because the end state has the easy base case `E = 0`.

---

# Part A: State-machine DP

## 5. Drawing the machine

Here is the machine for "buy and sell stock, after selling you must rest one day" (LC 309). Each box is a mode at the **end of a day**. Each arrow is what you do **on the next day**.

```mermaid
stateDiagram-v2
    [*] --> rest
    rest --> rest: do nothing
    rest --> hold: buy (pay price)
    hold --> hold: do nothing
    hold --> sold: sell (gain price)
    sold --> rest: forced cooldown
```

How to read the DP from the picture:
- One variable per box: `hold`, `sold`, `rest` = best profit if I end today in that box.
- For each box, look at the arrows *coming in*. Take the `max` over them.
  - `hold` has arrows from `hold` (do nothing) and from `rest` (buy): `hold = max(hold, rest − price)`.
  - `sold` has one arrow from `hold`: `sold = hold + price`.
  - `rest` has arrows from `rest` and from `sold`: `rest = max(rest, sold)`.

That is the entire method. Every stock problem is "draw boxes, read arrows".

---

## Worked problems

### 5.1 Best Time to Buy and Sell Stock with Cooldown (LC 309) · Pattern A1

**Problem.** `prices[i]` is the price on day `i`. Make as many transactions as you like, but hold at most one share, and after you sell you can't buy on the next day. Return the max profit. Example: `[1,2,3,0,2] → 3` (buy at 1, sell at 2, cooldown on day 2, buy at 0, sell at 2: 1 + 2 = 3). Note the greedy-looking "sell at 3, buy at 0" is illegal: day 3 would be the cooldown.

**Think it through (DP Recipe).**
1. **Brute force:** on each day, either do nothing or act (buy if empty-handed, sell if holding). After selling, skip a day.
2. **State:** `(i, holding)`: the day we are deciding, and whether we hold a share. Nothing else about the past matters.
3. **Meaning sentence:** **`best(i, holding)` = the most profit I can still make from day `i` to the end, given whether I hold a share right now.**
4. **Transition (last decision = what I do on day i):**
   - do nothing: `best(i+1, holding)`
   - if holding, sell: `price[i] + best(i+2, 0)` (the `+2` is the cooldown)
   - if not holding, buy: `−price[i] + best(i+1, 1)`
5. **Base case:** `i >= n` → 0 (no more days; a share still held is worth nothing, so the recursion never chooses to end holding when it would lose).
6. **Order:** depends on larger `i` → memoize, or loop `i` from the end. The bottom-up version below goes forward with the three boxes instead.
7. **Answer:** `best(0, 0)`.
8. **Complexity:** `2n` states × O(1) = O(n).

**Step 1: brute recursion** (exponential, about 2ⁿ calls; only for tiny inputs).

```java
int bruteCool(int[] p, int i, int holding) {
    // No days left: nothing more to earn
    if (i >= p.length) return 0;
    // Option 1: do nothing today, keep the same holding status
    int doNothing = bruteCool(p, i + 1, holding);
    int act;
    if (holding == 1) {
        // Option 2a: sell today, then day i+1 is a forced cooldown
        act = p[i] + bruteCool(p, i + 2, 0);
    } else {
        // Option 2b: buy today (we pay the price)
        act = -p[i] + bruteCool(p, i + 1, 1);
    }
    return Math.max(doNothing, act);
}
```

**Step 2: memoization.** Sentinel `-1` means "not computed". It is safe because profit from any state is at least 0 (you can always just do nothing), so `-1` can never be a real answer.

```java
int[][] memo309;

int maxProfitCooldownMemo(int[] p) {
    // memo309[i][holding], 2 columns: 0 = empty-handed, 1 = holding
    memo309 = new int[p.length][2];
    for (int[] row : memo309) {
        // -1 = "not computed yet" (real answers are always >= 0)
        Arrays.fill(row, -1);
    }
    return memoCool(p, 0, 0);
}

int memoCool(int[] p, int i, int holding) {
    if (i >= p.length) return 0;
    // Already solved this exact state: reuse it
    if (memo309[i][holding] != -1) return memo309[i][holding];
    int doNothing = memoCool(p, i + 1, holding);
    int act;
    if (holding == 1) {
        act = p[i] + memoCool(p, i + 2, 0);
    } else {
        act = -p[i] + memoCool(p, i + 1, 1);
    }
    memo309[i][holding] = Math.max(doNothing, act);
    return memo309[i][holding];
}
```

**Step 3: bottom-up from the state diagram.** Now the meaning changes direction (forward): **`hold[i]` / `sold[i]` / `rest[i]` = the best profit so far if at the end of day `i` I am in that box.**

Sentinel for `sold[0]`: you can't have sold on day 0, so it must be "impossible". We use `Integer.MIN_VALUE / 2`, not `Integer.MIN_VALUE`, because later we add a price to it, and `MIN_VALUE + price` would still be fine, but `MIN_VALUE - price` would wrap around to a huge positive number. Halving leaves room for any arithmetic in this problem.

```java
int maxProfitCooldownTable(int[] prices) {
    int n = prices.length;
    int[] hold = new int[n];
    int[] sold = new int[n];
    int[] rest = new int[n];
    // Day 0: holding means we bought today
    hold[0] = -prices[0];
    // Day 0: "just sold" is impossible; a very negative value that cannot overflow
    sold[0] = Integer.MIN_VALUE / 2;
    // Day 0: resting with no share, no profit
    rest[0] = 0;
    for (int i = 1; i < n; i++) {
        // Arrows into hold: keep holding, or buy from rest
        hold[i] = Math.max(hold[i - 1], rest[i - 1] - prices[i]);
        // Arrow into sold: sell what we held yesterday
        sold[i] = hold[i - 1] + prices[i];
        // Arrows into rest: keep resting, or cooldown after selling
        rest[i] = Math.max(rest[i - 1], sold[i - 1]);
    }
    // Ending while holding is never best, so compare the two empty-handed boxes
    return Math.max(sold[n - 1], rest[n - 1]);
}
```

**Step 4: space-optimised.** Each day only reads yesterday, so three variables are enough. Compute all three new values *before* overwriting, otherwise `sold` would read today's `hold` instead of yesterday's.

```java
int maxProfitCooldown(int[] prices) {
    int hold = -prices[0];
    int sold = Integer.MIN_VALUE / 2;
    int rest = 0;
    for (int i = 1; i < prices.length; i++) {
        // All three read yesterday's values
        int newHold = Math.max(hold, rest - prices[i]);
        int newSold = hold + prices[i];
        int newRest = Math.max(rest, sold);
        // Now move to today
        hold = newHold;
        sold = newSold;
        rest = newRest;
    }
    return Math.max(sold, rest);
}
```

**Dry run** on `[1,2,3,0,2]` (day 0: hold = −1, sold = −∞, rest = 0):

| i | price | hold | sold | rest |
|---|---|---|---|---|
| 1 | 2 | −1 | 1 | 0 |
| 2 | 3 | −1 | 2 | 1 |
| 3 | 0 | 1 | −1 | 2 |
| 4 | 2 | 1 | 3 | 2 |

Answer `max(3, 2) = 3`. Day 3: `hold = rest[2] − 0 = 1` (we buy at 0 after the cooldown that followed selling at 2 on day 1).

**Complexity.** O(n) time; O(n) for the table, O(1) space-optimised.

**The trap.** Updating `hold` first and then computing `sold = hold + price` with the *new* `hold`. That lets you buy and sell on the same day through the back door. Use temporaries.

**Follow-ups a senior interviewer asks.**
- *Cooldown of `c` days?* The memo version becomes `best(i + 1 + c, 0)` after a sell; the forward version needs `rest[i − c]`, so keep a small window of past values.
- *Return the actual trades?* Keep the table, then walk backwards checking which arrow produced each value.
- *Why is `-1` a safe memo sentinel here but not in general?* Because every answer is ≥ 0. If answers can be negative, use a separate `boolean[][] seen` or `Integer[][]` with `null`.

---

### 5.2 Best Time to Buy and Sell Stock with Transaction Fee (LC 714) · Pattern A1

**Problem.** Unlimited transactions, no cooldown, but each completed transaction costs `fee`. `[1,3,2,8,4,9], fee = 2 → 8`.

**Think it through.**
1. **Brute force:** each day do nothing or act; pay the fee when you sell.
2. **State:** `(i, holding)`.
3. **Meaning sentence:** **`best(i, holding)` = max profit from day `i` on, given whether I hold a share.** Bottom-up: **`cash[i]` = best profit at end of day `i` holding nothing; `hold[i]` = best profit holding one share.**
4. **Transition:** two boxes, four arrows.
   ```mermaid
   stateDiagram-v2
       [*] --> cash
       cash --> cash: wait
       cash --> hold: buy
       hold --> hold: wait
       hold --> cash: sell and pay fee
   ```
5. **Base:** `cash[0] = 0`, `hold[0] = −prices[0]`.
6. **Order:** day by day.
7. **Answer:** `cash[n−1]`.
8. **Complexity:** O(n).

**Brute recursion:**

```java
int bruteFee(int[] p, int fee, int i, int holding) {
    if (i == p.length) return 0;
    int doNothing = bruteFee(p, fee, i + 1, holding);
    int act;
    if (holding == 1) {
        // Sell today and pay the fee once per completed transaction
        act = p[i] - fee + bruteFee(p, fee, i + 1, 0);
    } else {
        act = -p[i] + bruteFee(p, fee, i + 1, 1);
    }
    return Math.max(doNothing, act);
}
```

**Memoization.** Here the sentinel is `Integer.MIN_VALUE`, which no real answer can equal (answers are ≥ 0). Either sentinel works; this shows the other common choice.

```java
int[][] memo714;

int maxProfitFeeMemo(int[] p, int fee) {
    memo714 = new int[p.length][2];
    for (int[] row : memo714) {
        // MIN_VALUE = "not computed"; we only compare it, never add to it
        Arrays.fill(row, Integer.MIN_VALUE);
    }
    return memoFee(p, fee, 0, 0);
}

int memoFee(int[] p, int fee, int i, int holding) {
    if (i == p.length) return 0;
    if (memo714[i][holding] != Integer.MIN_VALUE) return memo714[i][holding];
    int doNothing = memoFee(p, fee, i + 1, holding);
    int act;
    if (holding == 1) {
        act = p[i] - fee + memoFee(p, fee, i + 1, 0);
    } else {
        act = -p[i] + memoFee(p, fee, i + 1, 1);
    }
    memo714[i][holding] = Math.max(doNothing, act);
    return memo714[i][holding];
}
```

**Bottom-up:**

```java
int maxProfitFeeTable(int[] prices, int fee) {
    int n = prices.length;
    int[] cash = new int[n];
    int[] hold = new int[n];
    cash[0] = 0;
    hold[0] = -prices[0];
    for (int i = 1; i < n; i++) {
        // Arrows into cash: wait, or sell (minus fee)
        cash[i] = Math.max(cash[i - 1], hold[i - 1] + prices[i] - fee);
        // Arrows into hold: wait, or buy
        hold[i] = Math.max(hold[i - 1], cash[i - 1] - prices[i]);
    }
    return cash[n - 1];
}
```

**Space-optimised:**

```java
int maxProfitFee(int[] prices, int fee) {
    int cash = 0;
    int hold = -prices[0];
    for (int i = 1; i < prices.length; i++) {
        int newCash = Math.max(cash, hold + prices[i] - fee);
        int newHold = Math.max(hold, cash - prices[i]);
        cash = newCash;
        hold = newHold;
    }
    return cash;
}
```

**Dry run** `[1,3,2,8,4,9]`, fee 2 (day 0: cash 0, hold −1):

| i | price | cash | hold |
|---|---|---|---|
| 1 | 3 | 0 | −1 |
| 2 | 2 | 0 | −1 |
| 3 | 8 | 5 | −1 |
| 4 | 4 | 5 | 1 |
| 5 | 9 | 8 | 1 |

Answer 8 (buy 1, sell 8 → 5; buy 4, sell 9 → 3).

**Complexity.** O(n) time, O(1) space.

**The trap.** Paying the fee on both buy and sell. Pay it once, on one side only.

**Follow-ups.** *Fee is a percentage?* Then profits are multiplicative; use `double` and track "cash" vs "number of shares". *Why can you actually update `cash` then `hold` in place here?* Because using today's `cash` in `hold` means "sell and rebuy the same day", which only loses a fee, so it never beats the right answer. It's correct but fragile; the temporaries are clearer.

---

### 5.3 Best Time to Buy and Sell Stock III (LC 123) · Pattern A2

**Problem.** At most **two** transactions. `[3,3,5,0,0,3,1,4] → 6`.

**Think it through.**
1. **Brute force:** same as before, but a sell uses up one of the remaining transactions.
2. **State:** `(i, k, holding)` where `k` = transactions still allowed.
3. **Meaning sentence:** **`best(i, k, holding)` = max profit from day `i` on, with `k` sells still allowed, given whether I hold.**
4. **Transition:** wait; or if holding, sell → `k − 1`; or if not holding and `k > 0`, buy.
5. **Base:** `i == n` → 0.
6. **Order:** memoize.
7. **Answer:** `best(0, 2, 0)`.
8. **Complexity:** `n × 3 × 2` states × O(1).

The machine has five boxes in a line: *start → bought once → sold once → bought twice → sold twice*. Each box only receives from itself and from the box on its left.

```mermaid
stateDiagram-v2
    [*] --> start
    start --> buy1: buy
    buy1 --> sell1: sell
    sell1 --> buy2: buy
    buy2 --> sell2: sell
```

**Memoization** (written for general `k`, so it also solves LC 188). We use `Integer[][][]` with `null` meaning "not computed", the cleanest sentinel when you don't want to argue about value ranges.

```java
Integer[][][] memoK;

int maxProfitKMemo(int k, int[] p) {
    memoK = new Integer[p.length][k + 1][2];
    return memoK(p, 0, k, 0);
}

int memoK(int[] p, int i, int k, int holding) {
    if (i == p.length) return 0;
    if (memoK[i][k][holding] != null) return memoK[i][k][holding];
    // Option 1: do nothing today
    int best = memoK(p, i + 1, k, holding);
    if (holding == 1) {
        // Selling completes a transaction: one fewer left
        best = Math.max(best, p[i] + memoK(p, i + 1, k - 1, 0));
    } else if (k > 0) {
        // Only buy if a transaction is still available
        best = Math.max(best, -p[i] + memoK(p, i + 1, k, 1));
    }
    memoK[i][k][holding] = best;
    return best;
}
```

**Bottom-up, space-optimised: four variables, one per box.** **`buy1` = best profit after the first buy; `sell1` after the first sell; `buy2`, `sell2` likewise.** Updating them in this order *in place* is safe: using today's `buy1` inside `sell1` means "buy and sell on the same day" = profit 0, which never beats the true answer.

```java
int maxProfitIII(int[] prices) {
    // Not bought yet: impossible, so very negative (halved to avoid overflow)
    int buy1 = Integer.MIN_VALUE / 2;
    int sell1 = 0;
    int buy2 = Integer.MIN_VALUE / 2;
    int sell2 = 0;
    for (int price : prices) {
        // First buy: from start (profit 0) pay price
        buy1 = Math.max(buy1, -price);
        // First sell: from buy1 gain price
        sell1 = Math.max(sell1, buy1 + price);
        // Second buy: spend profit of first transaction on a new share
        buy2 = Math.max(buy2, sell1 - price);
        // Second sell
        sell2 = Math.max(sell2, buy2 + price);
    }
    // sell2 >= sell1 always, since a zero-profit second trade is allowed
    return sell2;
}
```

**Dry run** `[3,3,5,0,0,3,1,4]`:

| price | buy1 | sell1 | buy2 | sell2 |
|---|---|---|---|---|
| 3 | −3 | 0 | −3 | 0 |
| 3 | −3 | 0 | −3 | 0 |
| 5 | −3 | 2 | −3 | 2 |
| 0 | 0 | 2 | 2 | 2 |
| 0 | 0 | 2 | 2 | 2 |
| 3 | 0 | 3 | 2 | 5 |
| 1 | 0 | 3 | 2 | 5 |
| 4 | 0 | 4 | 2 | 6 |

Answer 6: buy at 3, sell at 5 (`sell1 = 2`); buy at 0 (`buy2 = 2 − 0 = 2`); sell at 4 (`sell2 = 6`).

**Complexity.** O(n) time, O(1) space.

**The trap.** Starting `buy1 = 0`. That claims you own a share for free. "Not bought yet" must be impossible (very negative).

**Follow-ups.** *Why does `sell2` equal the answer for "at most 2" and not "exactly 2"?* Because a buy and sell on the same day is a legal zero-profit transaction, so "exactly 2" can always be padded. *Prefix/suffix alternative?* Best single trade in `[0..i]` plus best single trade in `[i..n−1]`; also O(n), good to mention.

---

### 5.4 Best Time to Buy and Sell Stock IV (LC 188) · Pattern A2

**Problem.** At most `k` transactions. `k = 2, [3,2,6,5,0,3] → 7`.

**Think it through.** Same recipe as 5.3 with `k` pairs of boxes. **`buy[j]` = best profit after the j-th buy; `sell[j]` = best profit after the j-th sell.** Transition: `buy[j] = max(buy[j], sell[j−1] − price)`, `sell[j] = max(sell[j], buy[j] + price)`. Base `sell[0] = 0` (zero transactions), `buy[j] = −∞`. Answer `sell[k]`. The memo version is exactly `maxProfitKMemo` from 5.3.

One extra idea: a transaction needs at least 2 days, so you can never do more than `n/2` useful ones. If `k >= n/2`, the limit doesn't bind and you simply take every upward step (LC 122). This also protects against `k = 10⁹` creating a giant array.

```java
int maxProfitIV(int k, int[] prices) {
    int n = prices.length;
    // Limit can't bind: grab every rising day
    if (k >= n / 2) {
        int total = 0;
        for (int i = 1; i < n; i++) {
            if (prices[i] > prices[i - 1]) {
                total += prices[i] - prices[i - 1];
            }
        }
        return total;
    }
    int[] buy = new int[k + 1];
    // sell[j] starts at 0: doing fewer trades is allowed
    int[] sell = new int[k + 1];
    // buy[j] starts impossible
    Arrays.fill(buy, Integer.MIN_VALUE / 2);
    for (int price : prices) {
        for (int j = 1; j <= k; j++) {
            // j-th buy uses profit after (j-1) completed trades
            buy[j] = Math.max(buy[j], sell[j - 1] - price);
            // j-th sell
            sell[j] = Math.max(sell[j], buy[j] + price);
        }
    }
    return sell[k];
}
```

**Dry run** `k = 2`, `[3,2,6,5,0,3]` (values after each day):

| price | buy[1] | sell[1] | buy[2] | sell[2] |
|---|---|---|---|---|
| 3 | −3 | 0 | −3 | 0 |
| 2 | −2 | 0 | −2 | 0 |
| 6 | −2 | 4 | −2 | 4 |
| 5 | −2 | 4 | −1 | 4 |
| 0 | 0 | 4 | 4 | 4 |
| 3 | 0 | 4 | 4 | 7 |

Answer 7.

**Complexity.** O(n·k) time, O(k) space; O(n) when `k >= n/2`.

**The trap.** Forgetting the `k >= n/2` shortcut: with `k = 10⁹` you allocate a billion-int array and crash.

**Follow-ups.** *Faster than O(nk)?* Yes: "Aliens trick" (Lagrangian relaxation: add a penalty λ per trade, binary search λ) gives O(n log C); or the valley/peak stack + heap method in O(n log n). Knowing these exist is enough for most interviews.

---

### 5.5 Count Vowels Permutation (LC 1220) · Pattern A3

**Problem.** Count strings of length `n` using vowels where: `a` → only `e`; `e` → `a` or `i`; `i` → anything but `i`; `o` → `i` or `u`; `u` → only `a`. Mod 1e9+7. `n=1 → 5`, `n=2 → 10`, `n=5 → 68`.

**Think it through.**
1. **Brute force:** build strings letter by letter, checking the rule against the last letter.
2. **State:** `(length, last letter)`. Only the last letter limits the next one.
3. **Meaning sentence:** **`count[len][x]` = number of valid strings of length `len` that end in letter `x`.**
4. **Transition:** reverse the arrows. Which letters may be *followed by* `a`? `e`, `i`, `u`. So `a' = e + i + u`. Likewise `e' = a + i`, `i' = e + o`, `o' = i`, `u' = i + o`.
5. **Base:** length 1: each count is 1.
6. **Order:** by length.
7. **Answer:** sum of the five counts.
8. **Complexity:** `5n` states × O(1).

```mermaid
stateDiagram-v2
    a --> e
    e --> a
    e --> i
    i --> a
    i --> e
    i --> o
    i --> u
    o --> i
    o --> u
    u --> a
```

**Memoization.** **`ways(left, last)` = number of ways to append `left` more letters after letter `last`.** Letters are indexed `a=0, e=1, i=2, o=3, u=4`. `long` because we add before taking mod.

```java
int[][] NEXT = {
    // a can be followed by e
    {1},
    // e by a, i
    {0, 2},
    // i by a, e, o, u
    {0, 1, 3, 4},
    // o by i, u
    {2, 4},
    // u by a
    {0}
};
long[][] memoVowel;

int countVowelMemo(int n) {
    long MOD = 1_000_000_007L;
    // -1 = not computed (counts are never negative)
    memoVowel = new long[n][5];
    for (long[] row : memoVowel) {
        Arrays.fill(row, -1);
    }
    long total = 0;
    for (int first = 0; first < 5; first++) {
        total = (total + ways(n - 1, first)) % MOD;
    }
    return (int) total;
}

long ways(int left, int last) {
    long MOD = 1_000_000_007L;
    // Nothing more to add: exactly one way (stop here)
    if (left == 0) return 1;
    if (memoVowel[left][last] != -1) return memoVowel[left][last];
    long total = 0;
    for (int next : NEXT[last]) {
        total = (total + ways(left - 1, next)) % MOD;
    }
    memoVowel[left][last] = total;
    return total;
}
```

Recursion depth is `n` (up to 2·10⁴ on LeetCode), which is fine in Java for this small frame, but the loop version below is the one to submit.

**Bottom-up, space-optimised** (five rolling counts):

```java
int countVowelPermutation(int n) {
    long MOD = 1_000_000_007L;
    // Length 1: one string ending in each vowel
    long a = 1;
    long e = 1;
    long i = 1;
    long o = 1;
    long u = 1;
    for (int len = 2; len <= n; len++) {
        // a can come after e, i, u
        long na = (e + i + u) % MOD;
        // e after a, i
        long ne = (a + i) % MOD;
        // i after e, o
        long ni = (e + o) % MOD;
        // o after i
        long no = i % MOD;
        // u after i, o
        long nu = (i + o) % MOD;
        a = na;
        e = ne;
        i = ni;
        o = no;
        u = nu;
    }
    return (int) ((a + e + i + o + u) % MOD);
}
```

**Dry run:**

| len | a | e | i | o | u | total |
|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 1 | 5 |
| 2 | 3 | 2 | 2 | 1 | 2 | 10 |
| 3 | 6 | 5 | 3 | 2 | 3 | 19 |
| 4 | 11 | 9 | 7 | 3 | 5 | 35 |
| 5 | 21 | 18 | 12 | 7 | 10 | 68 |

**Complexity.** O(n) time, O(1) space. (Matrix exponentiation of the 5×5 transition matrix gives O(125 log n) for huge `n`.)

**The trap.** Using the arrows forward when writing "pull" formulas: `a' = e` is wrong (that is "a is followed by e"). Pulling into `a` needs every letter whose arrow points *to* `a`.

**Follow-ups.** *`n = 10¹⁸`?* Matrix exponentiation. *Count strings avoiding a forbidden substring?* The state becomes "how much of the forbidden word I've matched", built with KMP: the same state-machine idea with a bigger machine.

---

# Part B: Game DP

## 6. Win/lose states and minimax

Two rules, both from "think backwards":

> **A position is winning if ANY move leads to a losing position (for the opponent). A position is losing if EVERY move leads to a winning position (or there are no moves).**

```mermaid
flowchart TD
    P[Position x, my turn] --> M1[Move to x-2]
    P --> M2[Move to x-3]
    M1 --> Q1{Is x-2 losing for the mover?}
    M2 --> Q2{Is x-3 losing for the mover?}
    Q1 -->|Yes| W[x is WINNING]
    Q2 -->|Yes| W
    Q1 -->|No and Q2 No| L[x is LOSING]
```

For **score** games (each player wants the larger total), the trick is to store **one number from the mover's point of view**: "my total minus your total from here, if we both play perfectly". When I move, I gain something now, and then *you* become the mover, so your best difference counts against me:

`myDiff = gainNow − opponentsBestDiff(next position)`

That minus sign is minimax packed into one line. You never need a separate "player 1 / player 2" dimension.

---

### 6.1 AtCoder DP K: Stones · Pattern B1

**Problem.** A set `A` of move sizes, a pile of `K` stones. Players alternate removing exactly `a ∈ A` stones. The player who can't move loses. Print `First` or `Second`. `A = {2,3}`: `K=4 → First`, `K=5 → Second`, `K=7 → First`.

**Think it through.**
1. **Brute force:** try every move; recursively ask whether the opponent wins from what's left.
2. **State:** stones left, `x`. Whose turn it is doesn't matter: the rules are the same for both (an *impartial* game), so we always describe it from "the player to move".
3. **Meaning sentence:** **`win[x]` = true if the player about to move, facing `x` stones, can force a win.**
4. **Transition:** `win[x] = true` if some `a ≤ x` has `win[x − a] == false`.
5. **Base:** `win[0] = false` (no move possible). In fact every `x` smaller than the smallest `a` is losing, and the loop handles that automatically.
6. **Order:** `x` increasing.
7. **Answer:** `win[K]`.
8. **Complexity:** `K` states × `|A|` moves = O(K·N).

**Memoization** (`Boolean[]`, `null` = not computed):

```java
Boolean[] memoStones;

boolean stonesMemoStart(int[] a, int k) {
    memoStones = new Boolean[k + 1];
    return stonesMemo(a, k);
}

boolean stonesMemo(int[] a, int x) {
    if (memoStones[x] != null) return memoStones[x];
    boolean canWin = false;
    for (int take : a) {
        // A legal move that leaves the opponent in a losing spot
        if (take <= x && !stonesMemo(a, x - take)) {
            canWin = true;
            break;
        }
    }
    memoStones[x] = canWin;
    return canWin;
}
```

With `K = 10⁵` and `a = {1}` the recursion goes 10⁵ deep and can overflow Java's default stack. That is why the bottom-up version is the one to submit:

```java
boolean firstPlayerWins(int[] a, int k) {
    // win[0] = false by default: no move means you lose
    boolean[] win = new boolean[k + 1];
    for (int x = 1; x <= k; x++) {
        for (int take : a) {
            // One move to a losing position is enough
            if (take <= x && !win[x - take]) {
                win[x] = true;
                break;
            }
        }
    }
    return win[k];
}
```

**Dry run** `A = {2,3}`:

| x | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| win | L | L | W | W | W | L | L | W |

`x=4`: take 3 → 1 (L), so W. `x=5`: take 2 → 3 (W), take 3 → 2 (W), so L. `x=7`: take 2 → 5 (L), so W. Matches `First, Second, First`.

**Complexity.** O(K·N) time, O(K) space.

**The trap.** Writing "winning if ALL moves lead to losing". It's ANY. One good move is all you need.

**Follow-ups.** *The pattern repeats (L L W W W L L ...) — why?* `win[x]` depends only on the last `max(A)` values, so the sequence is eventually periodic; for huge `K` find the period. *Several piles at once?* Sprague–Grundy numbers: XOR of each pile's Grundy value.

---

### 6.2 Stone Game (LC 877) · Pattern B2 + a proof

**Problem.** Even number of piles in a row, odd total. Alice and Bob alternately take a whole pile from either end. Alice moves first. Does Alice win? `[5,3,4,5] → true`.

**The proof (why the answer is always `true`).** Colour the piles by index: even positions 0, 2, 4, … and odd positions 1, 3, 5, …. With an even number of piles, the two ends at the start have *different* colours (index 0 is even, index n−1 is odd).
- Start: ends are index 0 (even) and n−1 (odd). Alice can choose either colour.
- Say Alice takes an even pile. Now both ends are odd-indexed. Bob *must* take an odd pile.
- After Bob, the ends are again one even and one odd. Alice can take even again.
- So Alice can take **all** even-indexed piles, or **all** odd-indexed piles; she picks whichever colour has the larger sum. The totals can't tie because the total is odd. So she always wins.

```java
boolean stoneGame(int[] piles) {
    // Proven above: the first player can always take the richer colour
    return true;
}
```

In an interview, say the proof, then show you also know the general score-difference DP (`dp[l][r]`, next problem), because the interviewer will remove the "even count" rule next. Running that DP on `[5,3,4,5]` gives a difference of 1, and on `[3,7,2,3]` a difference of 5 (both positive, as the proof says).

**The trap.** Thinking the parity strategy is also *optimal*. It only guarantees a win; the DP gives the best margin.

**Follow-ups.** *Odd number of piles?* The proof breaks; use the DP. *What's Alice's maximum margin?* `dp[0][n−1]`.

---

### 6.3 Predict the Winner (LC 486) · Pattern B2

**Problem.** Same take-from-either-end game, any length, any total. Return true if player 1 wins or ties. `[1,5,2] → false`, `[1,5,233,7] → true`.

**Think it through.**
1. **Brute force:** try left and right; recurse.
2. **State:** the remaining segment `[l, r]`. Whose turn it is doesn't need storing: we use the mover's view.
3. **Meaning sentence:** **`dp[l][r]` = (mover's total − other player's total) from here, when the remaining piles are `nums[l..r]` and both play perfectly.**
4. **Transition:** take left: `nums[l] − dp[l+1][r]`; take right: `nums[r] − dp[l][r−1]`. Take the max.
5. **Base:** `dp[i][i] = nums[i]` (one pile: take it).
6. **Order:** shorter segments first (by length), like interval DP.
7. **Answer:** `dp[0][n−1] >= 0` (a tie counts as a win).
8. **Complexity:** n² states × O(1).

**Brute recursion:**

```java
int bruteDiff(int[] nums, int l, int r) {
    // One pile left: the mover takes it
    if (l == r) return nums[l];
    // Take the left end, then the opponent's best difference counts against us
    int takeLeft = nums[l] - bruteDiff(nums, l + 1, r);
    int takeRight = nums[r] - bruteDiff(nums, l, r - 1);
    return Math.max(takeLeft, takeRight);
}
```

**Memoization.** Differences can be negative, so no value is a safe sentinel. We use a separate `seen` array.

```java
int[][] memo486;
boolean[][] seen486;

boolean predictTheWinnerMemo(int[] nums) {
    int n = nums.length;
    memo486 = new int[n][n];
    // seen486[l][r] = true once memo486[l][r] holds a real value
    seen486 = new boolean[n][n];
    return memoDiff(nums, 0, n - 1) >= 0;
}

int memoDiff(int[] nums, int l, int r) {
    if (l == r) return nums[l];
    if (seen486[l][r]) return memo486[l][r];
    int takeLeft = nums[l] - memoDiff(nums, l + 1, r);
    int takeRight = nums[r] - memoDiff(nums, l, r - 1);
    memo486[l][r] = Math.max(takeLeft, takeRight);
    seen486[l][r] = true;
    return memo486[l][r];
}
```

**Bottom-up:**

```java
boolean predictTheWinner(int[] nums) {
    int n = nums.length;
    int[][] dp = new int[n][n];
    // Length 1 segments
    for (int i = 0; i < n; i++) {
        dp[i][i] = nums[i];
    }
    // Then length 2, 3, ..., n: every segment needs only shorter ones
    for (int len = 2; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            int takeLeft = nums[l] - dp[l + 1][r];
            int takeRight = nums[r] - dp[l][r - 1];
            dp[l][r] = Math.max(takeLeft, takeRight);
        }
    }
    return dp[0][n - 1] >= 0;
}
```

**Space-optimised (one row).** Loop `l` from right to left; `dp[r]` holds the row for the current `l`. Before we overwrite `dp[r]`, it still holds `dp[l+1][r]` (previous row), and `dp[r−1]` already holds the new `dp[l][r−1]`.

```java
boolean predictTheWinner1D(int[] nums) {
    int n = nums.length;
    int[] dp = new int[n];
    for (int l = n - 1; l >= 0; l--) {
        // dp[l][l]
        dp[l] = nums[l];
        for (int r = l + 1; r < n; r++) {
            // old dp[r] = dp[l+1][r]; dp[r-1] = dp[l][r-1]
            dp[r] = Math.max(nums[l] - dp[r], nums[r] - dp[r - 1]);
        }
    }
    return dp[n - 1] >= 0;
}
```

**Dry run** `[1,5,2]`:

| segment | calculation | dp |
|---|---|---|
| [0,0] | | 1 |
| [1,1] | | 5 |
| [2,2] | | 2 |
| [0,1] | max(1 − 5, 5 − 1) | 4 |
| [1,2] | max(5 − 2, 2 − 5) | 3 |
| [0,2] | max(1 − 3, 2 − 4) | −2 |

`−2 < 0` → false. Player 1 loses by 2 whatever they do.

**Complexity.** O(n²) time; O(n²) or O(n) space.

**The trap.** Writing `nums[l] + dp[l+1][r]`. The next value is the *opponent's* advantage; it must be subtracted.

**Follow-ups.** *Return player 1's actual score?* `(total + dp[0][n−1]) / 2`. *What if you can take 1 or 2 from the left only?* Same idea with a 1D state (LC 1406 Stone Game III).

---

### 6.4 Stone Game II (LC 1140) · Pattern B3

**Problem.** Piles in a row. `M` starts at 1. On your turn take all stones in the first `X` remaining piles, `1 ≤ X ≤ 2M`, then `M = max(M, X)`. Return the max stones Alice can get. `[2,7,9,4,4] → 10`, `[1,2,3,4,5,100] → 104`.

**Think it through.**
1. **Brute force:** try every `X`; recurse.
2. **State:** `(i, M)`: the first remaining pile, and the current `M`.
3. **Meaning sentence:** **`dp[i][M]` = the most stones the player to move can collect from piles `i..n−1` with the current `M`.**
4. **Transition:** whatever the opponent gets from the rest, I get everything else: `dp[i][M] = max over X of (suffix[i] − dp[i+X][max(M,X)])`, where `suffix[i]` = sum of piles `i..n−1`. Same minimax move as before, written with totals instead of differences.
5. **Base:** if `i + 2M >= n`, take everything: `dp[i][M] = suffix[i]`.
6. **Order:** `i` from right to left.
7. **Answer:** `dp[0][1]`.
8. **Complexity:** n² states × O(n) choices = O(n³), n ≤ 100.

**Memoization.** Sentinel `0` means "not computed": safe because piles are ≥ 1, so any reachable state with stones left has a positive answer.

```java
int[][] memo1140;
int[] suf1140;

int stoneGameIIMemo(int[] piles) {
    int n = piles.length;
    suf1140 = new int[n + 1];
    for (int i = n - 1; i >= 0; i--) {
        suf1140[i] = suf1140[i + 1] + piles[i];
    }
    memo1140 = new int[n][n + 1];
    return memoSG(piles, 0, 1);
}

int memoSG(int[] piles, int i, int m) {
    int n = piles.length;
    if (i >= n) return 0;
    // Can reach the end this turn: take it all
    if (i + 2 * m >= n) return suf1140[i];
    if (memo1140[i][m] != 0) return memo1140[i][m];
    int best = 0;
    for (int x = 1; x <= 2 * m; x++) {
        // I get everything the opponent does not
        int mine = suf1140[i] - memoSG(piles, i + x, Math.max(m, x));
        best = Math.max(best, mine);
    }
    memo1140[i][m] = best;
    return best;
}
```

**Bottom-up:**

```java
int stoneGameII(int[] piles) {
    int n = piles.length;
    int[] suffix = new int[n + 1];
    for (int i = n - 1; i >= 0; i--) {
        suffix[i] = suffix[i + 1] + piles[i];
    }
    // M never needs to exceed n
    int[][] dp = new int[n + 1][n + 1];
    for (int i = n - 1; i >= 0; i--) {
        for (int m = 1; m <= n; m++) {
            if (i + 2 * m >= n) {
                dp[i][m] = suffix[i];
                continue;
            }
            int best = 0;
            for (int x = 1; x <= 2 * m; x++) {
                // max(m, x) <= 2m <= n here, so it stays inside the table
                int nextM = Math.max(m, x);
                int mine = suffix[i] - dp[i + x][nextM];
                best = Math.max(best, mine);
            }
            dp[i][m] = best;
        }
    }
    return dp[0][1];
}
```

**Dry run** `[2,7,9,4,4]` (suffix = 26, 24, 17, 8, 4). Key cells:
- `i ≥ 3` with any `M`: `3 + 2 ≥ 5`, so `dp[3][*] = 8`, `dp[4][*] = 4`.
- `dp[2][1]`: `2 + 2 < 5`. X=1: `17 − dp[3][1] = 9`. X=2: `17 − dp[4][2] = 13`. → 13.
- `dp[1][1]`: X=1: `24 − dp[2][1] = 11`. X=2: `24 − dp[3][2] = 16`. → 16.
- `dp[0][1]`: X=1: `26 − dp[1][1] = 10`. X=2: `26 − dp[2][2]`; `dp[2][2] = 17` (2 + 4 ≥ 5), so 9. → **10**.

**Complexity.** O(n³) time, O(n²) space.

**The trap.** Letting `M` index past the table: `max(M, X)` can be up to `2M`. Size the table by `n` and stop early with the "take everything" base case, which kicks in before `M` grows past `n/2`.

**Follow-ups.** *Why is the base case also an optimisation?* It makes the inner loop only run when `2M < n − i`, so `M < n/2`. *Return Bob's total?* `suffix[0] − dp[0][1]`.

---

# Part C: Probability and expected value

## 7. Probability and expected value from zero

**Probability.** Roll one fair die. Six faces, all equally likely. The probability of an event = (number of faces where it happens) / 6.
- P(roll a 6) = 1/6.
- P(roll an even number) = 3/6 = 1/2.
- Probabilities of all outcomes add to 1.

**Two rules you need:**
- **AND for independent events → multiply.** P(first die is 6 AND second die is 6) = 1/6 × 1/6 = 1/36.
- **OR for events that can't both happen → add.** P(sum of two dice is 2 OR sum is 12) = 1/36 + 1/36.

A probability DP is just these two rules applied many times: to reach a state you multiply along the path, and if several paths reach it you add.

**Expected value.** "If I repeat this forever, what's the average?" Multiply each outcome by its probability and add:

E[one die] = 1·(1/6) + 2·(1/6) + … + 6·(1/6) = 21/6 = **3.5**.

You never roll 3.5; it's an average.

**Linearity of expectation.** The average of a sum is the sum of the averages: E[X + Y] = E[X] + E[Y]. This is true **even when X and Y depend on each other.** E[sum of two dice] = 3.5 + 3.5 = 7, no 36-case table needed.

**Expected steps with retries (the key idea for Sushi).** How many rolls, on average, until you see a 6? Call the answer `E`. Each roll costs 1. With probability 1/6 you are done; with probability 5/6 you are back where you started:

E = 1 + (5/6)·E

`E` appears on both sides. That's a **self-loop**. Don't panic; it's one linear equation:

E − (5/6)E = 1 → (1/6)E = 1 → **E = 6**.

Rule of thumb: if each try succeeds with probability `p`, the expected number of tries is `1/p`.

```mermaid
flowchart LR
    S[Waiting for a 6] -->|prob 5/6, cost 1| S
    S -->|prob 1/6, cost 1| D[Done, E = 0]
```

**How expected-value DP works.** Define `E[state]` = expected steps from `state` until done. Then:

`E[state] = 1 + Σ over next states s' of P(state → s') × E[s']`

The `1` is the step you are about to take. Done states have `E = 0`. If one of the `s'` is `state` itself, move that term to the left side and divide, just like the die example.

---

### 7.1 AtCoder DP I: Coins · Pattern C1

**Problem.** `N` coins (N odd, ≤ 2999). Coin `i` shows heads with probability `p[i]`. Toss all. Probability that heads outnumber tails? `[0.30, 0.60, 0.80] → 0.612`. Print with ~10 decimals.

**Think it through.**
1. **Brute force:** all 2ᴺ head/tail patterns, multiply the probabilities, add up those with more heads. O(2ᴺ·N).
2. **State:** after looking at the first `i` coins, only the **number of heads so far** matters, not which ones.
3. **Meaning sentence:** **`dp[i][j]` = probability that exactly `j` of the first `i` coins are heads.**
4. **Transition (last decision = what coin i did):** `dp[i][j] = dp[i−1][j] × (1 − p) + dp[i−1][j−1] × p`. Tails keeps `j`; heads came from `j−1`. Add because the two cases can't both happen; multiply because the coins are independent.
5. **Base:** `dp[0][0] = 1` (zero coins, zero heads, certain).
6. **Order:** `i` increasing.
7. **Answer:** Σ `dp[N][j]` for `j > N − j`.
8. **Complexity:** N² states × O(1) ≈ 9·10⁶. Fine.

**Memoization.** **`prob(i, j)` = probability that coins `i..N−1` produce exactly `j` more heads.** `Double[][]` with `null` = not computed, since 0.0 is a real probability.

```java
Double[][] memoCoins;

double coinsMemo(double[] p) {
    int n = p.length;
    memoCoins = new Double[n + 1][n + 1];
    double answer = 0.0;
    for (int heads = 0; heads <= n; heads++) {
        // More heads than tails
        if (heads > n - heads) {
            answer += coinsRec(p, 0, heads);
        }
    }
    return answer;
}

double coinsRec(double[] p, int i, int need) {
    // Asked for negative heads, or more heads than coins left: impossible
    if (need < 0 || need > p.length - i) return 0.0;
    // No coins left and nothing needed: certain
    if (i == p.length) return 1.0;
    if (memoCoins[i][need] != null) return memoCoins[i][need];
    // Coin i heads (uses one of the needed heads) or tails
    double heads = p[i] * coinsRec(p, i + 1, need - 1);
    double tails = (1 - p[i]) * coinsRec(p, i + 1, need);
    memoCoins[i][need] = heads + tails;
    return memoCoins[i][need];
}
```

For N = 2999 this recursion is ~3000 deep and usually fine, but on AtCoder submit the loop.

**Bottom-up:**

```java
double coinsProbability(double[] p) {
    int n = p.length;
    double[][] dp = new double[n + 1][n + 1];
    // Before any coin: 0 heads with probability 1
    dp[0][0] = 1.0;
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j <= i; j++) {
            // Coin i-1 (0-based) lands tails: heads count unchanged
            double tailsHere = dp[i - 1][j] * (1 - p[i - 1]);
            double headsHere = 0.0;
            if (j > 0) {
                // Coin lands heads: we had j-1 before
                headsHere = dp[i - 1][j - 1] * p[i - 1];
            }
            dp[i][j] = tailsHere + headsHere;
        }
    }
    double answer = 0.0;
    for (int j = 0; j <= n; j++) {
        if (j > n - j) {
            answer += dp[n][j];
        }
    }
    return answer;
}
```

**Space-optimised (one row, `j` going down** so `dp[j−1]` is still last row's value, the same reason as 0/1 knapsack):

```java
double coins1D(double[] p) {
    int n = p.length;
    double[] dp = new double[n + 1];
    dp[0] = 1.0;
    for (int i = 0; i < n; i++) {
        // Right to left: dp[j-1] still belongs to the previous coin
        for (int j = i + 1; j >= 0; j--) {
            double heads = 0.0;
            if (j > 0) {
                heads = dp[j - 1] * p[i];
            }
            dp[j] = dp[j] * (1 - p[i]) + heads;
        }
    }
    double answer = 0.0;
    for (int j = 0; j <= n; j++) {
        if (2 * j > n) {
            answer += dp[j];
        }
    }
    return answer;
}
```

Print with `System.out.printf("%.10f%n", answer);`. Plain `println` of a double is usually fine too, but an explicit format avoids scientific notation like `1.0E-5`.

**Dry run** `[0.3, 0.6, 0.8]`:

| i | j=0 | j=1 | j=2 | j=3 |
|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 0 |
| 1 | 0.700 | 0.300 | 0 | 0 |
| 2 | 0.280 | 0.540 | 0.180 | 0 |
| 3 | 0.056 | 0.332 | 0.468 | 0.144 |

Answer = 0.468 + 0.144 = **0.612**. Each row sums to 1, a free sanity check.

**Complexity.** O(N²) time; O(N²) or O(N) space.

**The trap.** Storing "probability of more heads than tails so far" as the state. That's not enough to continue; you need the exact count `j`.

**Follow-ups.** *N = 10⁶?* The distribution is a sum of independent coins, so it's a polynomial product; use FFT/divide-and-conquer, or a normal approximation if exactness isn't needed. *Precision?* Values stay in [0,1] and we only multiply by numbers ≤ 1 and add, so `double` is accurate to ~1e-15 here.

---

### 7.2 Knight Probability in Chessboard (LC 688) · Pattern C1

**Problem.** `n × n` board, knight at `(row, column)`, makes exactly `k` random moves (each of the 8 directions with probability 1/8), even if that jumps off the board. Once off, it stays off. Probability it is still on the board after `k` moves? `n=3, k=2, (0,0) → 0.0625`.

**Think it through.**
1. **Brute force:** all 8ᵏ move sequences; count those that stay on; divide by 8ᵏ.
2. **State:** `(moves left, r, c)`.
3. **Meaning sentence (top-down):** **`stay(k, r, c)` = probability that a knight on `(r, c)` with `k` moves left is still on the board at the end.** (Bottom-up flips it: **`cur[r][c]` = probability that after `step` moves the knight is on `(r, c)`.**)
4. **Transition:** `stay(k, r, c) = Σ over 8 directions of stay(k−1, r', c') / 8`.
5. **Base:** off-board → 0; `k = 0` on-board → 1.
6. **Order:** `k` increasing (bottom-up: steps forward).
7. **Answer:** `stay(k, row, column)` = Σ `cur[r][c]` after `k` steps.
8. **Complexity:** k·n² states × 8.

**Memoization:**

```java
int[] DR = {1, 1, -1, -1, 2, 2, -2, -2};
int[] DC = {2, -2, 2, -2, 1, -1, 1, -1};
Double[][][] memo688;

double knightProbMemo(int n, int k, int row, int column) {
    // null = not computed (0.0 is a real probability)
    memo688 = new Double[k + 1][n][n];
    return knightMemo(n, k, row, column);
}

double knightMemo(int n, int k, int r, int c) {
    // Fell off: probability of being on the board is 0
    if (r < 0 || r >= n || c < 0 || c >= n) return 0.0;
    // No moves left and still on: certain
    if (k == 0) return 1.0;
    if (memo688[k][r][c] != null) return memo688[k][r][c];
    double stay = 0.0;
    for (int d = 0; d < 8; d++) {
        // Each direction happens with probability 1/8
        stay += knightMemo(n, k - 1, r + DR[d], c + DC[d]) / 8.0;
    }
    memo688[k][r][c] = stay;
    return stay;
}
```

**Bottom-up, forward, two layers** (already space-optimised: only the current and next boards):

```java
double knightProbability(int n, int k, int row, int column) {
    int[] dr = {1, 1, -1, -1, 2, 2, -2, -2};
    int[] dc = {2, -2, 2, -2, 1, -1, 1, -1};
    // cur[r][c] = probability of being on (r, c) after `step` moves
    double[][] cur = new double[n][n];
    cur[row][column] = 1.0;
    for (int step = 0; step < k; step++) {
        double[][] next = new double[n][n];
        for (int r = 0; r < n; r++) {
            for (int c = 0; c < n; c++) {
                // Nothing here to spread
                if (cur[r][c] == 0.0) continue;
                for (int d = 0; d < 8; d++) {
                    int nr = r + dr[d];
                    int nc = c + dc[d];
                    // Mass that falls off the board is simply lost
                    if (nr < 0 || nr >= n || nc < 0 || nc >= n) continue;
                    next[nr][nc] += cur[r][c] / 8.0;
                }
            }
        }
        cur = next;
    }
    double total = 0.0;
    for (int r = 0; r < n; r++) {
        for (int c = 0; c < n; c++) {
            total += cur[r][c];
        }
    }
    return total;
}
```

**Dry run** `n=3, k=2, (0,0)`:
- Step 0: `cur[0][0] = 1`.
- Step 1: from (0,0) only (1,2) and (2,1) are on the board → each gets 1/8 = 0.125. Total 0.25.
- Step 2: from (1,2) only (0,0) and (2,0) are on → each +0.125/8. From (2,1): (0,0) and (0,2) → each +0.125/8. So (0,0) = 0.03125, (2,0) = 0.015625, (0,2) = 0.015625. Total **0.0625**.

**Complexity.** O(k·n²·8) time, O(n²) space.

**The trap.** Dividing by the number of *valid* moves instead of 8. The knight picks among all 8; the ones off the board are lost probability, not re-rolled.

**Follow-ups.** *Expected number of moves before falling off (infinite k)?* That's a system of linear equations (self-loops everywhere): Gaussian elimination on n² unknowns. *Why is forward and backward the same here?* The moves are symmetric (if A can jump to B, B can jump to A with the same probability), so "probability to stay from start" equals "mass still on board".

---

### 7.3 AtCoder DP J: Sushi · Pattern C2 (self-loop)

**Problem.** `N` plates (N ≤ 300), plate `i` has `a[i]` ∈ {1, 2, 3} sushi. Repeat: roll a fair N-sided die; if that plate has sushi, eat one; otherwise do nothing. Expected number of rolls until all sushi is gone? `[1,1,1] → 5.5`, `[3] → 3`, `[1,2] → 4.5`.

**Think it through.**
1. **Brute force:** state = the whole array of counts; up to 4³⁰⁰ states. Hopeless.
2. **State.** Key observation: plates are picked uniformly, so **which** plate has 2 sushi doesn't matter, only **how many** plates have 1, 2, 3 sushi. Let `a` = #plates with 1, `b` = #plates with 2, `c` = #plates with 3. Empty plates: `z = N − a − b − c`.
3. **Meaning sentence:** **`E[a][b][c]` = expected number of rolls still needed when `a` plates have 1 sushi, `b` have 2, and `c` have 3.**
4. **Transition.** One roll (cost 1), then:
   - prob `z/N`: empty plate, **nothing changes** → `E[a][b][c]` (the self-loop)
   - prob `a/N`: a 1-plate becomes empty → `E[a−1][b][c]`
   - prob `b/N`: a 2-plate becomes a 1-plate → `E[a+1][b−1][c]`
   - prob `c/N`: a 3-plate becomes a 2-plate → `E[a][b+1][c−1]`

   Write it out, with `E = E[a][b][c]`:

   E = 1 + (z/N)·E + (a/N)·E[a−1][b][c] + (b/N)·E[a+1][b−1][c] + (c/N)·E[a][b+1][c−1]

   **Solve for E, one step at a time:**
   - Multiply both sides by N:
     N·E = N + z·E + a·E[a−1][b][c] + b·E[a+1][b−1][c] + c·E[a][b+1][c−1]
   - Move `z·E` to the left:
     (N − z)·E = N + a·E[a−1][b][c] + b·E[a+1][b−1][c] + c·E[a][b+1][c−1]
   - `N − z = a + b + c` (the non-empty plates). Divide:

   **E[a][b][c] = ( N + a·E[a−1][b][c] + b·E[a+1][b−1][c] + c·E[a][b+1][c−1] ) / (a + b + c)**

   Sanity check with one plate holding 1 sushi and N = 1: `E[1][0][0] = (1 + 1·0) / 1 = 1`. One roll. With N = 3 plates, one sushi left: `E = 3/1 = 3`, the "wait for a 1-in-3 event" answer from section 7.
5. **Base:** `E[0][0][0] = 0`.
6. **Order.** `E[a][b][c]` needs: smaller `a` (same b, c), smaller `b` (but *bigger* `a`), smaller `c` (but *bigger* `b`). So loop **`c` outermost, then `b`, then `a`**, all increasing. Then every dependency has either a smaller `c`, or the same `c` and smaller `b`, or the same `c`, `b` and smaller `a`, so it is already done.
7. **Answer:** `E[count of 1s][count of 2s][count of 3s]`.
8. **Complexity:** at most (N+1)³ ≈ 2.7·10⁷ cells × O(1); cells with `a + b + c > N` are skipped. Memory: 301³ doubles ≈ 218 MB, which fits AtCoder's 1 GB limit. See the follow-up for a version that needs only two planes.

```mermaid
flowchart TD
    S["E[a][b][c]"] -->|z/N: empty plate| S
    S -->|a/N| A["E[a-1][b][c]"]
    S -->|b/N| B["E[a+1][b-1][c]"]
    S -->|c/N| C["E[a][b+1][c-1]"]
```

**Memoization.** `-1` is a safe sentinel because an expected count of rolls is never negative.

```java
double[][][] memoSushi;
int sushiN;

double sushiMemo(int[] plates) {
    sushiN = plates.length;
    int ones = 0;
    int twos = 0;
    int threes = 0;
    for (int x : plates) {
        if (x == 1) ones++;
        if (x == 2) twos++;
        if (x == 3) threes++;
    }
    int n = sushiN;
    memoSushi = new double[n + 1][n + 1][n + 1];
    for (double[][] plane : memoSushi) {
        for (double[] row : plane) {
            // -1 = not computed (expected rolls are >= 0)
            Arrays.fill(row, -1.0);
        }
    }
    return sushiRec(ones, twos, threes);
}

double sushiRec(int a, int b, int c) {
    // All eaten: no more rolls
    if (a == 0 && b == 0 && c == 0) return 0.0;
    if (memoSushi[a][b][c] >= 0) return memoSushi[a][b][c];
    // Start with N, the "multiply by N" term from the algebra
    double value = sushiN;
    if (a > 0) value += a * sushiRec(a - 1, b, c);
    if (b > 0) value += b * sushiRec(a + 1, b - 1, c);
    if (c > 0) value += c * sushiRec(a, b + 1, c - 1);
    // Divide by the number of non-empty plates (the self-loop solved)
    memoSushi[a][b][c] = value / (a + b + c);
    return memoSushi[a][b][c];
}
```

**Bottom-up:**

```java
double sushiExpected(int[] plates) {
    int n = plates.length;
    int ones = 0;
    int twos = 0;
    int threes = 0;
    for (int x : plates) {
        if (x == 1) ones++;
        if (x == 2) twos++;
        if (x == 3) threes++;
    }
    // dp[a][b][c] = expected rolls left; dp[0][0][0] = 0 by default
    double[][][] dp = new double[n + 1][n + 1][n + 1];
    // Order: c, then b, then a, all increasing (see step 6)
    for (int c = 0; c <= n; c++) {
        for (int b = 0; b <= n; b++) {
            for (int a = 0; a <= n; a++) {
                int nonEmpty = a + b + c;
                // Base case, or more plates than exist
                if (nonEmpty == 0 || nonEmpty > n) continue;
                double value = n;
                if (a > 0) value += a * dp[a - 1][b][c];
                if (b > 0) value += b * dp[a + 1][b - 1][c];
                if (c > 0) value += c * dp[a][b + 1][c - 1];
                dp[a][b][c] = value / nonEmpty;
            }
        }
    }
    return dp[ones][twos][threes];
}
```

`dp[a + 1][b − 1][c]` never goes past index `n`: `a + 1 + (b − 1) + c = a + b + c ≤ n`.

**Dry run** `[1,2]` (N = 2, so `a = 1, b = 1, c = 0`):

| state (a,b,c) | formula | E |
|---|---|---|
| (1,0,0) | (2 + 1·E(0,0,0)) / 1 | 2 |
| (2,0,0) | (2 + 2·E(1,0,0)) / 2 | 3 |
| (0,1,0) | (2 + 1·E(1,0,0)) / 1 | 4 |
| (1,1,0) | (2 + 1·E(0,1,0) + 1·E(2,0,0)) / 2 = (2 + 4 + 3) / 2 | **4.5** |

Other examples: `[1,1,1] → 5.5`, `[3] → 3`, the 10-plate sample → 54.4806445749 (matches AtCoder's expected `54.48064457488221`).

**Complexity.** O(N³) time and memory.

**The trap.** Writing `E = 1 + (z/N)·E + …` straight into code, so `dp[a][b][c]` reads itself before it's computed (it's 0 at that moment, giving a too-small answer). Always solve the self-loop algebraically first.

**Follow-ups.**
- *Memory tighter?* Index only cells with `a + b + c ≤ N`, or note `c` never increases: keep only layers `c` and `c − 1` (two N² planes, ~1.4 MB).
- *Plates hold up to K sushi?* State becomes a count vector of length K; feasible for small K.
- *Why not linearity of expectation directly?* Rolls are shared across plates (one roll eats from at most one), so per-plate waiting times aren't independent sums. The state DP handles that coupling.

---

## Practice ladder (do in order)

**🟢 Warm-up**
- LC 121 Best Time to Buy and Sell Stock (one transaction, 2-box machine)
- LC 122 Best Time to Buy and Sell Stock II (unlimited)
- LC 292 Nim Game (win/lose, then spot the pattern)
- LC 1025 Divisor Game

**🟡 Core**
- LC 309 Best Time to Buy and Sell Stock with Cooldown
- LC 714 Best Time to Buy and Sell Stock with Transaction Fee
- LC 1220 Count Vowels Permutation
- LC 877 Stone Game
- LC 486 Predict the Winner
- LC 1140 Stone Game II
- LC 1406 Stone Game III
- LC 688 Knight Probability in Chessboard
- LC 837 New 21 Game (probability + sliding window sum)
- [AtCoder DP I: Coins](https://atcoder.jp/contests/dp/tasks/dp_i)
- [AtCoder DP K: Stones](https://atcoder.jp/contests/dp/tasks/dp_k)
- [AtCoder DP L: Deque](https://atcoder.jp/contests/dp/tasks/dp_l) (the score-difference game again)
- [CSES Removal Game](https://cses.fi/problemset/task/1097)

**🔴 Hard**
- LC 123 Best Time to Buy and Sell Stock III
- LC 188 Best Time to Buy and Sell Stock IV
- LC 464 Can I Win (win/lose over a bitmask state)
- LC 1872 Stone Game VIII
- LC 808 Soup Servings (probability with a large-n shortcut)
- LC 1227 Airplane Seat Assignment Probability (DP, then the proof that it's 1/2)
- [AtCoder DP J: Sushi](https://atcoder.jp/contests/dp/tasks/dp_j)
- [CSES Dice Probability](https://cses.fi/problemset/task/1725)
- [CSES Game Routes](https://cses.fi/problemset/task/1681) (DAG counting, links to Topic 8)

---

## Self-test

1. In the 309 machine, which boxes have arrows *into* `rest`, and what's the resulting formula?
<details><summary>Answer</summary>From `rest` (keep resting) and from `sold` (forced cooldown). `rest = max(rest, sold)`.</details>

2. Why `Integer.MIN_VALUE / 2` and not `Integer.MIN_VALUE` for an impossible state?
<details><summary>Answer</summary>We later add or subtract prices. `Integer.MIN_VALUE − price` overflows and wraps to a large positive number, which `max` would then pick. Halving leaves room for any price arithmetic.</details>

3. In Stock IV, why is `k >= n/2` the same as unlimited transactions?
<details><summary>Answer</summary>Each useful transaction needs a buy day and a later sell day, so at most `n/2` non-overlapping profitable trades exist. A limit at or above that never binds.</details>

4. State the win/lose rule in one sentence.
<details><summary>Answer</summary>A position is winning if ANY move leads to a losing position; losing if every move leads to a winning position or there is no move.</details>

5. In `dp[l][r] = max(nums[l] − dp[l+1][r], nums[r] − dp[l][r−1])`, why minus?
<details><summary>Answer</summary>`dp` is from the *mover's* view. After my move, the opponent is the mover, and their advantage is my disadvantage.</details>

6. Why does the first player always win LC 877?
<details><summary>Answer</summary>With an even number of piles, the first player can take all even-indexed piles or all odd-indexed piles (after each of their moves the opponent faces two ends of the same parity). The total is odd, so one parity class is strictly larger; take that one.</details>

7. Expected number of rolls of a fair die until you see a 6? Show the equation.
<details><summary>Answer</summary>`E = 1 + (5/6)E`, so `E/6 = 1`, `E = 6`.</details>

8. In Sushi, why is the state three counts instead of the whole array?
<details><summary>Answer</summary>Every plate is equally likely, so plates with the same number of sushi are interchangeable. Only how many plates have 1, 2, 3 sushi affects the future.</details>

9. In Sushi, why loop `c` outermost, then `b`, then `a`?
<details><summary>Answer</summary>`E[a][b][c]` reads `E[a−1][b][c]` (smaller a), `E[a+1][b−1][c]` (smaller b, larger a), `E[a][b+1][c−1]` (smaller c, larger b). Outer `c`, middle `b`, inner `a` guarantees every one is already computed.</details>

10. Knight Probability: why divide by 8 even near the edge?
<details><summary>Answer</summary>The knight chooses among all 8 directions uniformly; moves off the board still happen, they just remove that probability mass. Dividing by the number of valid moves would answer a different problem.</details>

---

## Interview playbook

- **Name the extra state out loud:** "The index alone isn't enough; I also need whether I'm holding a share" / "whose view the score is from" / "how many plates have 1, 2, 3 sushi".
- **For state machines, draw the boxes first** and write one `max` per box from its incoming arrows. Say why you use temporaries (or why in-place is safe).
- **Choose sentinels deliberately:** `MIN_VALUE / 2` for impossible states you add to; `null`/`seen[]` when answers can be negative or zero.
- **For games, store the mover's view** and say "my gain minus the opponent's best from the next position". Mention that ties and the "≥ 0" check come from the problem statement.
- **Know the special cases:** LC 877 always true (parity proof), Stock IV `k >= n/2` shortcut, Stones recursion depth on `K = 10⁵`.
- **For probability, say which direction:** forward for "probability of being somewhere", backward for "expected steps until done".
- **Solve self-loops on paper first:** write `E = 1 + p·E + …`, move the `E` term, divide. Then code the solved formula.
- **Sanity checks you mention:** probability rows sum to 1; the expected value for a single remaining item is `N`; compare to brute force or Monte Carlo on tiny inputs.

---

## The one trap to remember

Every bug in this lesson is the same bug: **reading a value that isn't the one your meaning sentence says.** In stocks it's reading today's `hold` when you meant yesterday's. In games it's adding the opponent's best instead of subtracting it. In Sushi it's reading `dp[a][b][c]` before it exists because you didn't solve the self-loop. Before you write a transition, say the meaning sentence for every value on the right-hand side, and make sure that's the value actually sitting in that variable.
