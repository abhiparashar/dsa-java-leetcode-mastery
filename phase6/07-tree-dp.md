# Topic 7: DP on Trees
*Ask each child for a small report, then combine the reports at the parent.*

**Before you start:**
- [00 DP From Zero](00-dp-from-zero.md): memoization, tabulation, and the 8-step DP Recipe.
- Tree traversal from the earlier phases: recursion on `TreeNode`, pre-order / post-order, building an adjacency list from an edge list.

**Spot it first:** [Spotting DP → Tree card](pattern-recognition.md#spot-it-cards) (return what the parent needs, update the global answer).

**By the end of this lesson you will:**
- compute a DP value at a node from its children's values (post-order);
- use the `dp[v][0/1]` "take / don't take" pattern without hesitation;
- return several values from one DFS, with an `int[]` or with a tiny class, and know when to use which;
- solve "answer for every node as root" in O(n) with **rerooting** (two passes);
- know why recursion crashes at n = 2·10⁵ in Java, and write the iterative version;
- solve 8 core problems and answer the follow-ups a senior interviewer will ask.

---

## 1. The idea in everyday words

Picture a company. The CEO wants to know "how many people work under me in total?"

The CEO does not count everyone personally. She asks each direct report: "how many people are under you?" Each of them asks their own reports, and so on, down to the interns who have nobody below them. An intern answers "0". A team lead adds up the answers of her reports (plus the reports themselves) and passes one number up. The CEO gets her answer after one wave of questions going down and one wave of answers coming back up.

That is tree DP:

- The **state** lives at a node: "the answer for the subtree hanging below this node".
- The **transition** combines the children's answers.
- The **order** is forced: children before parents. That order has a name: **post-order**.

Quick reminder from [00 DP From Zero](00-dp-from-zero.md): DP means "solve each subproblem once and reuse it". In a tree the subproblems are subtrees, and each subtree is visited exactly once by a DFS. So a plain DFS that returns the right thing already *is* DP. There's no cache to manage, because no subtree is ever asked twice.

Sometimes one number is not enough. If the CEO asks "what is the best party guest list where nobody attends with their direct boss?", each manager must report **two** numbers: "best list if I come" and "best list if I stay home". The parent needs both to decide. That is the `dp[v][0/1]` pattern.

And sometimes every employee wants their *own* answer as if *they* were the root ("sum of distances from me to everyone"). Running the whole DFS once per node costs O(n²). **Rerooting** gets all n answers in two passes: one wave up, one wave down.

```mermaid
flowchart TD
    A[Root asks children] --> B[Each child asks its children]
    B --> C[Leaves answer with base case]
    C --> D[Parent combines child reports]
    D --> E[Root holds the final answer]
```

---

## 2. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| Subtree of v | — | v plus everything below it | In `1-2, 1-3, 3-4`, subtree of 3 is {3, 4} |
| Post-order | post-order traversal | visit children first, then the node | leaves are processed before the root |
| Pre-order | pre-order traversal | visit the node, then its children | root first; reversed pre-order is a valid "children first" order |
| Adjacency list | — | `List<List<Integer>>`: for each vertex, its neighbours | `adj.get(3) = [1, 4]` |
| Parent check | — | skip the neighbour you came from, so an undirected edge isn't walked back | `if (u == parent) continue;` |
| `dp[v][0/1]` | take / don't-take DP | two answers per node: v is excluded (0) or included (1) | House Robber III, Independent Set |
| Rerooting | re-rooting / "all roots" DP | turn the answer for root p into the answer for its child v in O(1) | Sum of Distances in Tree |
| Global best | — | a field updated at every node, for answers that "bend" at some node | Diameter, Max Path Sum |
| Recursion depth | — | how many calls are on the stack at once; equals tree height | a path of 2·10⁵ nodes → 2·10⁵ frames |
| `StackOverflowError` | — | Java's crash when the call stack runs out (default ~512 KB–1 MB) | recursive DFS on a 2·10⁵ path |

---

## 3. How to recognise a tree DP problem

**Strong signals**
- The input is a tree: "n nodes and n − 1 edges, connected", or a `TreeNode root`.
- The answer for a node depends only on answers inside its subtree ("for each node, count / max / min over its subtree").
- A choice per node with a rule between neighbours: "no two adjacent", "every node must be covered by a neighbour", "each node matched to at most one neighbour".
- A path that can "bend" at some node (diameter, max path sum).
- "For every node, compute X as if it were the root", or "for every node, the sum/max distance to all others". That's rerooting.
- Counting answers "modulo 10⁹ + 7" on a tree.

**Anti-signals**
- The graph has cycles. Then there's no parent/child order; think DAG DP (topological order) or shortest paths instead.
- Queries change the tree many times (online updates). That needs heavier tools: segment trees on Euler tours, link-cut trees.
- The question is about one path between two given nodes. That's LCA / binary lifting, not subtree DP.

---

## 4. Pattern / template table

| # | Pattern | State per node | Combine step | Example problems |
|---|---|---|---|---|
| T1 | Subtree aggregate | one number (size, sum, height) | add / max children | Subordinates, 2265 |
| T2 | Take / don't take | `[0]` v excluded, `[1]` v included | include → children excluded; exclude → children free | 337, AtCoder P, Tree Matching |
| T3 | Bend-at-node (global best) | best downward chain from v | update global with two best children; return one | 543, 124, 2246, CSES Tree Diameter |
| T4 | Multi-state cover | 3 states (uncovered / covered / has item) | case analysis per state | 968 Binary Tree Cameras |
| T5 | Rerooting | down[v] from pass 1, up/ans from pass 2 | ans[child] from ans[parent] in O(1) | 834, CSES Tree Distances I & II, AtCoder V |

**The general template** (adjacency list, rooted at vertex 1):

```java
// returns nothing; fills dp[v] for every v in v's subtree
private void dfs(int v, int parent, List<List<Integer>> adj) {
    // 1. start from the base value (what a leaf would hold)
    // 2. for each child: recurse first, then fold the child's value in
    for (int u : adj.get(v)) {
        // the parent is also in adj.get(v): skip it
        if (u == parent) {
            continue;
        }
        dfs(u, v, adj);
        // combine dp[u] into dp[v] here
    }
}
```

### 4.1 Returning several values from one DFS: `int[]` vs a tiny class

Many tree problems need two or three numbers per node. Two clean ways to return them:

```java
// Option A: a small array. Fast to type in an interview.
// index 0 = node skipped, index 1 = node taken
private int[] solve(TreeNode node) {
    return new int[]{0, 0};
}
```

```java
// Option B: a tiny class. Names instead of magic indexes.
static class Result {
    int skip;
    int take;
    Result(int skip, int take) {
        this.skip = skip;
        this.take = take;
    }
}
```

| | `int[]` | tiny class |
|---|---|---|
| Typing speed | fastest | 6 extra lines |
| Readability | `left[0]` means... what? You must remember | `left.skip` explains itself |
| Mixed types (`int` + `long` + `boolean`) | impossible | easy |
| When to choose | 2 values of the same type, interview pressure | 3+ values, or mixed types, or production code |

Say the indexes out loud in an interview: "index 0 is skip, index 1 is take". The interviewer then reads your code without guessing.

### 4.2 Recursion depth and `StackOverflowError`

A recursive DFS keeps one stack frame per node on the current path. A balanced tree is ~17 levels deep for 10⁵ nodes. But a tree can be a single long path ("a bamboo"). CSES and AtCoder do test that case, with n = 2·10⁵.

I ran the recursive Subordinates solution (below) on a 200 000-node path with Java's default stack. It crashed with `StackOverflowError`. The iterative version finished instantly.

Three fixes, best first:
1. **Iterative order.** Get a parent-before-child order with an explicit stack or a BFS queue, then loop over it **backwards**. Reversed, every child comes before its parent, which is exactly what post-order needs. No recursion at all.
2. **Big-stack thread** (competitive programming only): `new Thread(null, () -> solve(), "main", 1 << 27).start();` gives 128 MB of stack.
3. LeetCode binary trees are usually ≤ 10⁴ nodes, so recursion is fine there. Say so in the interview, and offer the iterative version as a follow-up.

```mermaid
flowchart LR
    A[Stack or BFS from root] --> B[order: parents before children]
    B --> C[loop i from n-1 down to 0]
    C --> D[children done before parent]
    D --> E[same result as post-order DFS]
```

---

## Worked problems

Every problem follows the DP Recipe from [00 DP From Zero](00-dp-from-zero.md). On trees, the "order" step (step 6) is almost always "post-order", and the "table" is indexed by node instead of by position.

All code below was compiled and run on JDK 25 and checked against a brute force on 2000 random small trees per problem.

LeetCode's binary tree class, used by problems 1, 2, 3, 7:

```java
public class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;
    TreeNode(int val) {
        this.val = val;
    }
}
```

---

### W1. House Robber III (LC 337) · Pattern T2 · 🟡

**Problem.** Houses form a binary tree. Each house holds `val` money. You can't rob two houses joined by an edge (parent and child). Return the most money you can rob.

Example: `[3,2,3,null,3,null,1]` → 7 (rob 3 + 3 + 1). `[3,4,5,1,3,null,1]` → 9 (rob 4 + 5).

```
      3              3
     / \            / \
    2   3          4   5
     \   \        / \   \
      3   1      1   3   1
```

**Think it through (DP Recipe).**
1. **Brute force.** At each house: rob it (then skip both children and continue from the grandchildren), or skip it (children are free). Take the better.
2. **State.** The node. The answer for a subtree doesn't depend on anything above it, except whether the parent was robbed. Hold that thought.
3. **Meaning sentence (first try).** **`best(node)` = the most money from the subtree rooted at `node`, with no rule from above.**
4. **Transition.** `best(node) = max(node.val + best(4 grandchildren), best(left) + best(right))`.
5. **Base case.** `best(null) = 0`.
6. **Order.** Memoize with a `HashMap<TreeNode, Integer>`.
7. **Answer.** `best(root)`.
8. **Complexity.** n states × O(1) = O(n), plus hashing overhead.

**Brute-force recursion.** The grandchildren are reached from both the node and its parent's skip branch, so they get solved again and again: exponential time.

```java
public int robBrute(TreeNode node) {
    // empty tree: nothing to steal
    if (node == null) {
        return 0;
    }
    // option A: rob this house, then skip both children, jump to grandchildren
    int robThis = node.val;
    if (node.left != null) {
        robThis += robBrute(node.left.left) + robBrute(node.left.right);
    }
    if (node.right != null) {
        robThis += robBrute(node.right.left) + robBrute(node.right.right);
    }
    // option B: skip this house, children are free to choose
    int skipThis = robBrute(node.left) + robBrute(node.right);
    return Math.max(robThis, skipThis);
}
```

**Top-down (memoization).** Same code, plus a cache keyed by the node object.

```java
private Map<TreeNode, Integer> memo = new HashMap<>();

public int robMemo(TreeNode node) {
    if (node == null) {
        return 0;
    }
    // already solved this subtree? reuse it
    if (memo.containsKey(node)) {
        return memo.get(node);
    }
    int robThis = node.val;
    if (node.left != null) {
        robThis += robMemo(node.left.left) + robMemo(node.left.right);
    }
    if (node.right != null) {
        robThis += robMemo(node.right.left) + robMemo(node.right.right);
    }
    int skipThis = robMemo(node.left) + robMemo(node.right);
    int best = Math.max(robThis, skipThis);
    // remember the answer for this node
    memo.put(node, best);
    return best;
}
```

**Bottom-up with two states (the real answer).** The grandchildren trick is awkward. Fix the *state* instead: let every node report two numbers.

**`dp[node][0]` = most money from node's subtree if node is NOT robbed. `dp[node][1]` = most money if node IS robbed.**

- Not robbed: each child picks its own better option: `max(L[0], L[1]) + max(R[0], R[1])`.
- Robbed: both children must be skipped: `val + L[0] + R[0]`.

Now each node only talks to its children, each node is visited once, and the map disappears. This is also the **space-optimised** version: instead of a map holding n entries, each call holds two ints, and only the O(height) frames on the current path are alive.

```java
public int rob(TreeNode root) {
    int[] pair = robPair(root);
    return Math.max(pair[0], pair[1]);
}

// returns {best if node is NOT robbed, best if node IS robbed}
private int[] robPair(TreeNode node) {
    // empty subtree: 0 either way
    if (node == null) {
        return new int[]{0, 0};
    }
    // post-order: children first
    int[] left = robPair(node.left);
    int[] right = robPair(node.right);
    // skip node: each child picks its own better option
    int skip = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
    // take node: both children must be skipped
    int take = node.val + left[0] + right[0];
    return new int[]{skip, take};
}
```

The same thing with a tiny class (section 4.1):

```java
static class RobResult {
    int skip;
    int take;
    RobResult(int skip, int take) {
        this.skip = skip;
        this.take = take;
    }
}

// call: RobResult r = robClass(root); answer = Math.max(r.skip, r.take)
private RobResult robClass(TreeNode node) {
    if (node == null) {
        return new RobResult(0, 0);
    }
    RobResult left = robClass(node.left);
    RobResult right = robClass(node.right);
    // skip node: children choose freely
    int skip = Math.max(left.skip, left.take) + Math.max(right.skip, right.take);
    // take node: children must be skipped
    int take = node.val + left.skip + right.skip;
    return new RobResult(skip, take);
}
```

**Iterative (no recursion).** Pre-order with a stack, then walk the list backwards (section 4.2).

```java
public int robIterative(TreeNode root) {
    if (root == null) {
        return 0;
    }
    // step 1: list nodes in pre-order (parent before children)
    List<TreeNode> order = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    stack.push(root);
    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();
        order.add(node);
        if (node.left != null) {
            stack.push(node.left);
        }
        if (node.right != null) {
            stack.push(node.right);
        }
    }
    // step 2: walk the list backwards, so children are done before parents
    Map<TreeNode, int[]> result = new HashMap<>();
    // a missing child (null) behaves like {0, 0}
    int[] empty = {0, 0};
    for (int i = order.size() - 1; i >= 0; i--) {
        TreeNode node = order.get(i);
        int[] left = result.getOrDefault(node.left, empty);
        int[] right = result.getOrDefault(node.right, empty);
        int skip = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
        int take = node.val + left[0] + right[0];
        result.put(node, new int[]{skip, take});
    }
    int[] top = result.get(root);
    return Math.max(top[0], top[1]);
}
```

**Dry run** on `[3,2,3,null,3,null,1]` (post-order):

| Node (value, position) | left pair | right pair | skip | take | returns |
|---|---|---|---|---|---|
| 3 (leaf under 2) | {0,0} | {0,0} | 0 | 3 | {0, 3} |
| 2 | {0,0} | {0,3} | 0 + 3 = 3 | 2 + 0 + 0 = 2 | {3, 2} |
| 1 (leaf under right 3) | {0,0} | {0,0} | 0 | 1 | {0, 1} |
| 3 (right child of root) | {0,0} | {0,1} | 1 | 3 | {1, 3} |
| 3 (root) | {3,2} | {1,3} | 3 + 3 = 6 | 3 + 3 + 1 = 7 | {6, 7} |

Answer `max(6, 7) = 7`. Program output: `7`, and `9` for the second example.

**Complexity.** Brute: exponential. Memo: O(n) time, O(n) map. Pair version: O(n) time, O(h) stack (h = height). Iterative: O(n) time, O(n) for the order list.

**The trap.** Writing "take = val + left[0] + right[0]" correctly, but then "skip = left[0] + right[0]" too. When the node is skipped, a child is *allowed* to be robbed, not *forced* to be skipped. Skip must use `max` of each child's two options. Second trap: thinking "skip" means "children must be robbed". It doesn't; robbing a grandchild directly may be better (try `[4,1,null,2,null,3]`: answer 7 = 4 + 3).

**Follow-ups a senior interviewer asks.**
- *"Why did the memo version need a HashMap and not an array?"* The nodes have no index. An array works once you number them (e.g. in the pre-order list).
- *"What if the tree has 10⁵ nodes in a line?"* Recursion depth 10⁵ may overflow; use the iterative version.
- *"Return which houses to rob, not just the amount."* Store the pairs, then walk down from the root: if `take > skip` at a free node, rob it and mark its children "must skip".
- *"Values can be negative?"* Still correct: you may always rob nothing, and `skip` covers that.

---

### W2. Diameter of Binary Tree (LC 543) · Pattern T3 · 🟢

**Problem.** Return the length (number of **edges**) of the longest path between any two nodes. The path may not pass through the root.

Example: `[1,2,3,4,5]` → 3 (path 4 → 2 → 1 → 3). `[1,2]` → 1.

**Think it through (DP Recipe).**
1. **Brute force.** Every path has one highest node, where it "bends". For each node, the longest path bending there = height(left) + height(right). Try all nodes.
2. **State.** The node.
3. **Meaning sentence.** **`h(node)` = number of nodes on the longest downward path starting at `node` (0 for null).** With heights counted in nodes, `h(left) + h(right)` is exactly the number of *edges* of the path bending at `node`.
4. **Transition.** `h(node) = 1 + max(h(left), h(right))`. And at every node, `best = max(best, h(left) + h(right))`.
5. **Base case.** `h(null) = 0`.
6. **Order.** Post-order.
7. **Answer.** Not `h(root)`! The answer is the **global best** over all nodes. This is the "bend-at-node" pattern: the value you return to the parent (one straight chain) is different from the value you record (a chain that bends).
8. **Complexity.** n states × O(1) = O(n).

**Brute force.** `height` is recomputed for every node, O(n²) on a path-shaped tree.

```java
private int height(TreeNode node) {
    if (node == null) {
        return 0;
    }
    return 1 + Math.max(height(node.left), height(node.right));
}

public int diameterBrute(TreeNode node) {
    if (node == null) {
        return 0;
    }
    // longest path that bends at this node, in edges
    int throughHere = height(node.left) + height(node.right);
    // or the best path lives entirely inside one child subtree
    int inLeft = diameterBrute(node.left);
    int inRight = diameterBrute(node.right);
    return Math.max(throughHere, Math.max(inLeft, inRight));
}
```

**Top-down (memoize the heights).** The overlapping subproblem is `height(node)`.

```java
private Map<TreeNode, Integer> heightMemo = new HashMap<>();

private int heightMemo(TreeNode node) {
    if (node == null) {
        return 0;
    }
    // each subtree's height is computed once
    if (heightMemo.containsKey(node)) {
        return heightMemo.get(node);
    }
    int h = 1 + Math.max(heightMemo(node.left), heightMemo(node.right));
    heightMemo.put(node, h);
    return h;
}

public int diameterMemo(TreeNode node) {
    if (node == null) {
        return 0;
    }
    int throughHere = heightMemo(node.left) + heightMemo(node.right);
    int inLeft = diameterMemo(node.left);
    int inRight = diameterMemo(node.right);
    return Math.max(throughHere, Math.max(inLeft, inRight));
}
```

**Bottom-up in one post-order pass (space-optimised).** Compute the height and update the global best in the same visit. No map.

```java
private int bestDiameter;

public int diameterOfBinaryTree(TreeNode root) {
    bestDiameter = 0;
    depth(root);
    return bestDiameter;
}

// returns height in nodes; updates bestDiameter on the way up
private int depth(TreeNode node) {
    if (node == null) {
        return 0;
    }
    int left = depth(node.left);
    int right = depth(node.right);
    // path bending at node uses left + right edges
    bestDiameter = Math.max(bestDiameter, left + right);
    // tell the parent how far down we reach
    return 1 + Math.max(left, right);
}
```

**Iterative.**

```java
public int diameterIterative(TreeNode root) {
    if (root == null) {
        return 0;
    }
    // pre-order list: parents before children
    List<TreeNode> order = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    stack.push(root);
    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();
        order.add(node);
        if (node.left != null) {
            stack.push(node.left);
        }
        if (node.right != null) {
            stack.push(node.right);
        }
    }
    // backwards: children before parents
    Map<TreeNode, Integer> h = new HashMap<>();
    int best = 0;
    for (int i = order.size() - 1; i >= 0; i--) {
        TreeNode node = order.get(i);
        // a null child has height 0
        int left = h.getOrDefault(node.left, 0);
        int right = h.getOrDefault(node.right, 0);
        best = Math.max(best, left + right);
        h.put(node, 1 + Math.max(left, right));
    }
    return best;
}
```

**Dry run** on `[1,2,3,4,5]`:

| Node | left h | right h | left + right | bestDiameter after | returns h |
|---|---|---|---|---|---|
| 4 | 0 | 0 | 0 | 0 | 1 |
| 5 | 0 | 0 | 0 | 0 | 1 |
| 2 | 1 | 1 | 2 | 2 | 2 |
| 3 | 0 | 0 | 0 | 2 | 1 |
| 1 | 2 | 1 | 3 | 3 | 3 |

Program output: `3` and `1`.

**Complexity.** O(n) time, O(h) stack.

**The trap.** Returning `h(root.left) + h(root.right)` only, which assumes the longest path goes through the root. Example: a root with one huge left subtree whose own left and right are both deep. Second trap: mixing up edges and nodes. Count heights in nodes and the sum is edges; count in edges (leaf = 0, null = −1) and you must add 2.

**Follow-ups a senior interviewer asks.**
- *"General tree with n = 2·10⁵ (CSES Tree Diameter)?"* Same idea with the **two largest** child heights. Or the classic trick: BFS from any node to the farthest node A, BFS from A to the farthest B; dist(A, B) is the diameter.
- *"Weighted edges?"* Replace `1 +` with `weight +`. Still O(n). (The double-BFS trick needs non-negative weights.)
- *"Return the path itself."* Remember which node gave the best and which child gave each height, then walk down.

---

### W3. Binary Tree Maximum Path Sum (LC 124) · Pattern T3 · 🔴

**Problem.** A path is any sequence of nodes joined by edges, each node used at most once, at least one node. Return the maximum sum of node values on a path. Values can be negative.

Example: `[1,2,3]` → 6. `[-10,9,20,null,null,15,7]` → 42 (15 → 20 → 7). `[-3]` → -3.

**Think it through (DP Recipe).**
1. **Brute force.** Try every pair of nodes (u, v), sum the path between them. O(n²) pairs × O(n) per path.
2. **State.** The node.
3. **Meaning sentence.** **`gain(node)` = the largest sum of a path that starts at `node` and goes straight down (possibly just `node` alone).**
4. **Transition.** `gain(node) = val + max(0, gain(left), gain(right))`. The `0` means "don't extend into a child that would only lower the sum".
5. **Base case.** `gain(null) = 0`.
6. **Order.** Post-order.
7. **Answer.** The global best of `val + max(0, gain(left)) + max(0, gain(right))` over all nodes (the path bending at that node).
8. **Complexity.** n × O(1) = O(n).

It's Diameter (W2) with weights, plus the "drop negative branches" rule.

```java
private int bestPath;

public int maxPathSum(TreeNode root) {
    // MIN_VALUE: all values may be negative, and the path must hold at least 1 node,
    // so 0 would be a wrong starting answer
    bestPath = Integer.MIN_VALUE;
    gain(root);
    return bestPath;
}

// best sum of a downward path that starts at node
private int gain(TreeNode node) {
    if (node == null) {
        return 0;
    }
    // a negative branch only hurts: drop it by taking 0
    int left = Math.max(0, gain(node.left));
    int right = Math.max(0, gain(node.right));
    // path that bends here: may use both sides
    bestPath = Math.max(bestPath, node.val + left + right);
    // to the parent we may only extend ONE side
    return node.val + Math.max(left, right);
}
```

Sum can't overflow `int` here: LeetCode limits are 3·10⁴ nodes × |1000|, so at most 3·10⁷.

**Dry run** on `[-10,9,20,null,null,15,7]`:

| Node | left (clamped) | right (clamped) | bending sum | bestPath after | returns gain |
|---|---|---|---|---|---|
| 9 | 0 | 0 | 9 | 9 | 9 |
| 15 | 0 | 0 | 15 | 15 | 15 |
| 7 | 0 | 0 | 7 | 15 | 7 |
| 20 | 15 | 7 | 42 | 42 | 35 |
| -10 | 9 | 35 | 34 | 42 | 25 |

Program output: `6`, `42`, `-3`. Random check: 2000 random trees with values in [-10, 10] against the all-pairs brute force, all equal.

**Complexity.** O(n) time, O(h) stack.

**The trap.** Three of them.
1. Starting `bestPath` at 0. On `[-3]` you'd return 0, but the path must contain a node.
2. Returning `val + left + right` to the parent. A path can't fork: the parent can extend only one side.
3. Clamping the *node itself* to 0. Only the branches are optional; the node is always on its own path.

**Follow-ups a senior interviewer asks.**
- *"Path must start at the root / end at a leaf?"* Then there's no global; the answer is the return value with different base cases (leaf = val, null = −∞).
- *"General tree?"* Keep the two largest positive child gains.
- *"Path with different adjacent characters (LC 2246)?"* Same pattern; skip a child if its letter equals yours.

---

### W4. Subordinates (CSES 1674) · Pattern T1 · 🟢

**Problem.** A company has n employees, numbered 1..n. Employee 1 is the general director. For each employee 2..n you're given their direct boss. For every employee, print how many subordinates (direct or indirect) they have. n ≤ 2·10⁵.

Example: n = 5, bosses of 2..5 are `1 1 2 3` → `4 1 1 0 0`.

**Think it through (DP Recipe).**
1. **Brute force.** For each employee, walk up the boss chain and add 1 to every boss on it. O(n²) on a long chain.
2. **State.** The employee v.
3. **Meaning sentence.** **`sub[v]` = number of people strictly below v.**
4. **Transition.** `sub[v] = sum over children c of (1 + sub[c])`: the child itself plus everyone under it.
5. **Base case.** A leaf (no reports): `sub = 0`, which is the array's default.
6. **Order.** Children before parents.
7. **Answer.** `sub[1..n]`.
8. **Complexity.** n states; each edge is used once overall → O(n).

Here the input already says who the parent is, so we build a **children** list (directed). In general trees given as plain edges, you build an undirected adjacency list and skip the parent (see W5).

**Recursive version** (clear, but crashes on a 2·10⁵ chain):

```java
public int[] subordinates(int n, int[] boss) {
    // boss[i] = direct boss of employee i (i from 2..n); boss[0], boss[1] unused
    List<List<Integer>> children = new ArrayList<>();
    for (int i = 0; i <= n; i++) {
        children.add(new ArrayList<>());
    }
    for (int i = 2; i <= n; i++) {
        children.get(boss[i]).add(i);
    }
    int[] sub = new int[n + 1];
    countRec(1, children, sub);
    return sub;
}

private void countRec(int v, List<List<Integer>> children, int[] sub) {
    for (int c : children.get(v)) {
        // finish the child's subtree first (post-order)
        countRec(c, children, sub);
        // the child itself plus everyone under it
        sub[v] += 1 + sub[c];
    }
}
```

**Iterative version** (BFS order, reversed). This is the one to submit on CSES.

```java
public int[] subordinatesIterative(int n, int[] boss) {
    List<List<Integer>> children = new ArrayList<>();
    for (int i = 0; i <= n; i++) {
        children.add(new ArrayList<>());
    }
    for (int i = 2; i <= n; i++) {
        children.get(boss[i]).add(i);
    }
    // BFS from the root: every parent appears before its children
    int[] order = new int[n];
    int head = 0;
    int tail = 0;
    order[tail++] = 1;
    while (head < tail) {
        int v = order[head++];
        for (int c : children.get(v)) {
            order[tail++] = c;
        }
    }
    // reverse BFS order: every child is finished before its parent
    int[] sub = new int[n + 1];
    // stop at i = 1: order[0] is the root, which has no boss
    for (int i = n - 1; i >= 1; i--) {
        int v = order[i];
        // push v's finished count up to its boss
        sub[boss[v]] += 1 + sub[v];
    }
    return sub;
}
```

Notice the shape: instead of a parent *pulling* from its children, each child *pushes* into its parent. Both give the same result. The push style is handy in iterative code.

**Dry run** on the example. BFS order = `[1, 2, 3, 4, 5]`.

| i | v = order[i] | boss[v] | sub[boss] += 1 + sub[v] | sub[1..5] after |
|---|---|---|---|---|
| 4 | 5 | 3 | sub[3] = 0 + 1 + 0 = 1 | 0 0 1 0 0 |
| 3 | 4 | 2 | sub[2] = 0 + 1 + 0 = 1 | 0 1 1 0 0 |
| 2 | 3 | 1 | sub[1] = 0 + 1 + 1 = 2 | 2 1 1 0 0 |
| 1 | 2 | 1 | sub[1] = 2 + 1 + 1 = 4 | 4 1 1 0 0 |

Program output: `[4, 1, 1, 0, 0]` for both versions. On a 200 000-node chain: recursive → `StackOverflowError`; iterative → `199999` for the director.

**Complexity.** O(n) time and memory.

**The trap.** Using recursion on CSES/AtCoder trees without a big stack. Also: CSES I/O. Reading 2·10⁵ numbers with `Scanner` is slow; use `BufferedReader` + `StringTokenizer`, and print with one `StringBuilder`.

**Follow-ups a senior interviewer asks.**
- *"Subtree sum of salaries instead of counts?"* Same code, add `salary[v]` instead of 1.
- *"Answer queries 'is u under v?'"* Record entry/exit times in a DFS (Euler tour); u is under v iff `tin[v] ≤ tin[u] < tout[v]`.

---

### W5. Independent Set (AtCoder DP P) · Pattern T2 · 🟡

**Problem.** A tree has N vertices (N ≤ 10⁵), given as N − 1 edges. Paint each vertex white or black so that no two adjacent vertices are both black. Count the colourings modulo 10⁹ + 7.

Examples: path `1-2-3` → 5. Star with centre 1 and 3 leaves → 9. A single vertex → 2.

**Think it through (DP Recipe).**
1. **Brute force.** Try all 2ᴺ colourings, check every edge.
2. **State.** (vertex v, colour of v). The colour is the only thing the parent needs to know.
3. **Meaning sentence.** **`white[v]` = number of valid colourings of v's subtree where v is white; `black[v]` = the same with v black.**
4. **Transition.** Children's subtrees are independent of each other, so counts **multiply**.
   - v white: each child may be either colour → `white[v] = product of (white[u] + black[u])`.
   - v black: each child must be white → `black[v] = product of white[u]`.
5. **Base case.** A leaf: `white = 1`, `black = 1`. (In code: start both at 1, the empty product.)
6. **Order.** Children before parents.
7. **Answer.** `white[root] + black[root]`, mod 10⁹ + 7.
8. **Complexity.** n states × (number of children) → O(n) total.

This is the counting cousin of House Robber III: "max" becomes "×" and "+" becomes "+". Same states.

Why `long`: a value is below 10⁹ + 7 ≈ 2³⁰. Multiplying two of them gives up to ~2⁶⁰, which overflows `int` but fits in `long` (max ~9.2·10¹⁸). Take `% MOD` after **every** multiplication.

The input is an undirected edge list, so this is the full general-tree template: adjacency list, parent array, iterative DFS order.

```java
static final long MOD = 1_000_000_007L;

public long independentSet(int n, int[][] edges) {
    // vertices are 1..n
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i <= n; i++) {
        adj.add(new ArrayList<>());
    }
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
        adj.get(e[1]).add(e[0]);
    }
    // iterative DFS from vertex 1 to get an order and parents
    int[] parent = new int[n + 1];
    int[] order = new int[n];
    int size = 0;
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(1);
    // 0 is not a vertex, so it is a safe "no parent" marker
    parent[1] = 0;
    while (!stack.isEmpty()) {
        int v = stack.pop();
        order[size++] = v;
        for (int u : adj.get(v)) {
            // skip the edge back to the parent
            if (u != parent[v]) {
                parent[u] = v;
                stack.push(u);
            }
        }
    }
    // white[v] = ways to colour v's subtree with v white; black[v] likewise
    long[] white = new long[n + 1];
    long[] black = new long[n + 1];
    for (int i = n - 1; i >= 0; i--) {
        int v = order[i];
        // empty product = 1 (a leaf has exactly one way for each colour)
        long w = 1;
        long b = 1;
        for (int u : adj.get(v)) {
            if (u == parent[v]) {
                continue;
            }
            // v white: child may be either colour
            w = w * ((white[u] + black[u]) % MOD) % MOD;
            // v black: child must be white
            b = b * white[u] % MOD;
        }
        white[v] = w;
        black[v] = b;
    }
    return (white[1] + black[1]) % MOD;
}
```

**Dry run** on the path `1-2-3`. DFS order = `[1, 2, 3]`; processed backwards.

| v | children | white[v] | black[v] |
|---|---|---|---|
| 3 | — | 1 | 1 |
| 2 | 3 | (1 + 1) = 2 | 1 |
| 1 | 2 | (2 + 1) = 3 | 2 |

Answer `3 + 2 = 5`. Program output: `5`, `9`, `2`. A 10-vertex star gives `513` (= 2⁹ + 1). Random check: 2000 trees with 1..14 vertices against the 2ᴺ brute force, all equal.

**Complexity.** O(n) time and memory.

**The trap.** `w * (white[u] + black[u]) % MOD` without reducing the sum first is fine here (sum < 2·MOD), but writing `(int)` anywhere, or doing `% MOD` only at the end, overflows silently. Second trap: forgetting `u == parent[v]` in the second loop; the parent's (still zero) value would turn your product into 0.

**Follow-ups a senior interviewer asks.**
- *"Maximum-weight independent set?"* Replace × with + and + with max: that's House Robber III on a general tree.
- *"k colours, adjacent vertices must differ?"* The answer is k·(k−1)ᴺ⁻¹; no DP needed. Good sanity check of your intuition.

---

### W6. Tree Matching (CSES 1130) · Pattern T2 · 🟡

**Problem.** A tree has n vertices (n ≤ 2·10⁵). A matching is a set of edges where no two edges share a vertex. Find the maximum number of edges in a matching.

Example: edges `1-2, 1-3, 3-4, 3-5` → 2 (for example {1-2, 3-4}).

**Think it through (DP Recipe).**
1. **Brute force.** Try every subset of edges; keep those where no vertex repeats. 2ⁿ⁻¹ subsets.
2. **State.** (vertex v, is v already matched to one of its children?).
3. **Meaning sentence.** **`free[v]` = max matching in v's subtree where v is NOT matched to a child (so it can still match its parent). `used[v]` = max matching in v's subtree where v IS matched to one child.**
4. **Transition.** Let `sumBest = sum over children u of max(free[u], used[u])`.
   - `free[v] = sumBest`: every child does its best on its own.
   - `used[v] = max over children u of (sumBest − max(free[u], used[u]) + free[u] + 1)`: pick one child u to pair with v. u must be free, the others stay at their best, and the edge v-u adds 1.
5. **Base case.** A leaf: `free = 0`, `used = 0`.
6. **Order.** Post-order.
7. **Answer.** `max(free[root], used[root])`.
8. **Complexity.** Each vertex scans its children twice → O(n).

The "swap one child" trick in step 4 is the key idea. Trying every child and recomputing the full sum would be O(children²) per vertex, O(n²) on a star. Instead, subtract that child's best and add its `free` value: O(1) per child.

**Sentinel for a leaf's `used`.** A leaf *can't* be matched downward, so strictly `used[leaf]` should be "impossible" (−∞). We store 0. That's safe here: the only place `used[u]` is read is inside `max(free[u], used[u])`, and `free[leaf] = 0` too, so the fake 0 never wins anything. If you ever read `used[u]` on its own, use a real sentinel like `Integer.MIN_VALUE / 2` (halved so that adding 1 can't overflow).

```java
private int[] free;
private int[] used;

public int treeMatching(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i <= n; i++) {
        adj.add(new ArrayList<>());
    }
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
        adj.get(e[1]).add(e[0]);
    }
    free = new int[n + 1];
    used = new int[n + 1];
    // vertex 0 does not exist, so it is a safe "no parent" value
    matchDfs(1, 0, adj);
    return Math.max(free[1], used[1]);
}

private void matchDfs(int v, int parent, List<List<Integer>> adj) {
    // sumBest = total of each child's best answer
    int sumBest = 0;
    for (int u : adj.get(v)) {
        if (u == parent) {
            continue;
        }
        matchDfs(u, v, adj);
        sumBest += Math.max(free[u], used[u]);
    }
    // v stays unmatched: children choose freely
    free[v] = sumBest;
    // v matched with one child u: start at 0 (see the sentinel note above)
    used[v] = 0;
    for (int u : adj.get(v)) {
        if (u == parent) {
            continue;
        }
        // swap child u from "its best" to "free", and add edge v-u
        int withU = sumBest - Math.max(free[u], used[u]) + free[u] + 1;
        used[v] = Math.max(used[v], withU);
    }
}
```

This is the recursive form, for clarity. For CSES (n = 2·10⁵, possibly a chain), use the iterative order from W5: build `order` and `parent`, then run the body of `matchDfs` for `v = order[n-1] ... order[0]`, without the recursive call.

**Dry run** on `1-2, 1-3, 3-4, 3-5`, rooted at 1:

| v | children (best) | sumBest | free[v] | candidates for used[v] | used[v] |
|---|---|---|---|---|---|
| 2 | — | 0 | 0 | — | 0 |
| 4 | — | 0 | 0 | — | 0 |
| 5 | — | 0 | 0 | — | 0 |
| 3 | 4 (0), 5 (0) | 0 | 0 | via 4: 0−0+0+1 = 1; via 5: 1 | 1 |
| 1 | 2 (0), 3 (1) | 1 | 1 | via 2: 1−0+0+1 = 2; via 3: 1−1+0+1 = 1 | 2 |

Answer `max(1, 2) = 2`. Program output: `2`. Random check: 2000 trees with 1..14 vertices against the edge-subset brute force, all equal.

**Complexity.** O(n) time and memory.

**The trap.** In `used[v]`, adding `used[u] + 1` instead of `free[u] + 1`. If u is already matched to its own child, it can't also match v.

**Follow-ups a senior interviewer asks.**
- *"Is there a greedy?"* Yes: process vertices leaves-first; if a vertex and its parent are both unmatched, match them. Proving it (an exchange argument: a leaf's edge can always be in some maximum matching) is a good interview moment.
- *"Weighted edges?"* Same DP: replace `+ 1` with `+ w(v,u)`. The greedy no longer works.

---

### W7. Binary Tree Cameras (LC 968) · Pattern T4 · 🔴

**Problem.** Put cameras on nodes of a binary tree. A camera watches its node, its parent, and its children. Return the minimum number of cameras to watch every node.

Examples: `[0,0,null,0,0]` → 1. `[0,0,null,0,null,0,null,null,0]` → 2.

**Think it through (DP Recipe).**
1. **Brute force.** Try every subset of nodes as camera positions; check coverage. 2ⁿ.
2. **State.** Two states (take / don't take) are not enough. A node without a camera can be covered *by a child* or *by its parent*, and the parent needs to know which. So three states:
   - **0 = not covered yet**: no camera here, no child camera. The parent *must* hold a camera.
   - **1 = covered, no camera here**: a child has a camera.
   - **2 = camera here.**
3. **Meaning sentence.** **`dp[node][s]` = the fewest cameras in node's subtree such that every node below `node` is watched, and `node` itself is in state s.**
4. **Transition** (let `L`, `R` be the children's arrays):
   - `s0 = L[1] + R[1]`: children covered by their own children; no camera next to me.
   - `s1 = min(L[2] + min(R[1], R[2]), min(L[1], L[2]) + R[2])`: at least one child has a camera.
   - `s2 = 1 + min(L[0], L[1], L[2]) + min(R[0], R[1], R[2])`: my camera covers both children, whatever state they're in.
5. **Base case.** `null`: it can't hold a camera (`INF`), counts as watched (`state 1 = 0`), and is never "uncovered" (`INF`).
6. **Order.** Post-order.
7. **Answer.** `min(root[1], root[2])`. The root has no parent, so state 0 is not allowed.
8. **Complexity.** n × O(1).

**Sentinel choice.** `INF = 1_000_000`, not `Integer.MAX_VALUE`. We add two INF values together (`L[1] + R[1]` could be INF + INF). With `MAX_VALUE` that overflows to a negative number and becomes the "best" answer. 10⁶ is larger than any real camera count (n ≤ 1000) and 10⁶ + 10⁶ + 1 still fits in `int`. We clamp results back to INF so impossibility can't grow.

```java
static final int INF = 1_000_000;

public int minCameraDp(TreeNode root) {
    int[] s = camDp(root);
    // the root has no parent to cover it: state 0 is not allowed
    return Math.min(s[1], s[2]);
}

// {0: node uncovered (children covered, no camera on node),
//  1: node covered by a child, no camera on node,
//  2: camera on node}  each value = cameras in subtree
private int[] camDp(TreeNode node) {
    // null: never uncovered (INF), counts as covered (0), can't hold a camera (INF)
    if (node == null) {
        return new int[]{INF, 0, INF};
    }
    int[] l = camDp(node.left);
    int[] r = camDp(node.right);
    // child is watched without help from me
    int lCovered = Math.min(l[1], l[2]);
    int rCovered = Math.min(r[1], r[2]);
    // child in any state (my camera will cover it)
    int lAny = Math.min(l[0], lCovered);
    int rAny = Math.min(r[0], rCovered);
    // state 0: no camera here, children covered by their own children
    int s0 = l[1] + r[1];
    // state 1: no camera here, at least one child has a camera
    int s1 = Math.min(l[2] + rCovered, lCovered + r[2]);
    // state 2: camera here covers both children, whatever their state
    int s2 = 1 + lAny + rAny;
    // keep "impossible" from growing past INF
    s0 = Math.min(s0, INF);
    s1 = Math.min(s1, INF);
    return new int[]{s0, s1, s2};
}
```

**The greedy that the DP proves.** Look at the DP: putting a camera on a leaf is never better than putting it on the leaf's parent (the parent covers more). Pushing that idea all the way up gives a well-known one-pass greedy: a node gets a camera only if some child is uncovered. Each node returns its state; a counter tracks cameras.

```java
// states: 0 = not covered (parent must cover me)
//         1 = covered, no camera here
//         2 = has a camera
private int cameras;

public int minCameraCover(TreeNode root) {
    cameras = 0;
    int rootState = cover(root);
    // nobody above the root can cover it: add one camera
    if (rootState == 0) {
        cameras++;
    }
    return cameras;
}

private int cover(TreeNode node) {
    // null counts as covered: never forces a camera
    if (node == null) {
        return 1;
    }
    int left = cover(node.left);
    int right = cover(node.right);
    // a child is uncovered: I must hold a camera
    if (left == 0 || right == 0) {
        cameras++;
        return 2;
    }
    // a child has a camera: it covers me
    if (left == 2 || right == 2) {
        return 1;
    }
    // both children covered, no camera nearby: ask my parent
    return 0;
}
```

**Dry run** (greedy) on `[0,0,null,0,0]` (root A, left child B, B's children C and D):

| Node | left state | right state | rule fired | returns | cameras |
|---|---|---|---|---|---|
| C (leaf) | 1 (null) | 1 (null) | both covered, no camera | 0 | 0 |
| D (leaf) | 1 | 1 | both covered, no camera | 0 | 0 |
| B | 0 | 0 | a child uncovered → camera | 2 | 1 |
| A (root) | 2 | 1 (null) | a child has a camera | 1 | 1 |

Root state is 1, no extra camera. Answer 1. Program output: `1` and `2` (greedy), `1` from the DP. Random check: 2000 random trees with up to 10 nodes, greedy and DP both equal the 2ⁿ brute force.

**Complexity.** O(n) time, O(h) stack, for both.

**The trap.** Forgetting the root. If the root returns state 0, nobody above will cover it; you must add a camera. Second trap: treating `null` as "uncovered". Then every leaf sees an uncovered child and gets a camera, which is far from optimal. `null` must count as "covered".

**Follow-ups a senior interviewer asks.**
- *"Prove the greedy."* Exchange argument: in any optimal answer, a camera on a leaf can move to the leaf's parent without uncovering anything.
- *"Cameras have different costs per node?"* The greedy breaks; the 3-state DP still works (replace `1 +` with `cost[node] +`).
- *"General tree?"* Same 3 states; state 1 needs "at least one child in state 2", handled by summing `min(covered)` and adding the smallest extra cost to force one child to state 2.

---

### W8. Sum of Distances in Tree (LC 834) / Tree Distances II (CSES 1133) · Pattern T5 Rerooting · 🔴

**Problem.** A tree has n nodes `0..n−1` (n ≤ 3·10⁴ on LeetCode, 2·10⁵ on CSES with nodes `1..n`). For every node i, return the sum of distances from i to all other nodes.

Example: n = 6, edges `[[0,1],[0,2],[2,3],[2,4],[2,5]]` → `[8,12,6,10,10,10]`.

**Think it through (DP Recipe).**
1. **Brute force.** BFS from every node and add up the distances. O(n²): 4·10¹⁰ for CSES. Too slow.
2. **State.** Two kinds of state, one per pass.
   - Pass 1 (rooted at 0): `count[v]` = number of nodes in v's subtree; `down[v]` = sum of distances from v to the nodes in its subtree.
   - Pass 2: `ans[v]` = sum of distances from v to **all** nodes.
3. **Meaning sentences.** **`down[v]` = total distance from v to every node in v's own subtree. `ans[v]` = total distance from v to every node in the whole tree.**
4. **Transitions.**
   - Pass 1 (children → parent): `down[p] += down[v] + count[v]`. Every node in v's subtree is one edge further from p than from v, so add `count[v]` once.
   - Pass 2 (parent → child), the rerooting step: move the root from p to its child v. The `count[v]` nodes in v's subtree each get **1 closer**. The other `n − count[v]` nodes each get **1 further**. So `ans[v] = ans[p] − count[v] + (n − count[v])`.
5. **Base cases.** A leaf: `count = 1`, `down = 0`. The root: `ans[0] = down[0]` (its subtree is everything).
6. **Order.** Pass 1 in post-order (children first). Pass 2 in pre-order (parent first), because `ans[v]` needs `ans[p]`.
7. **Answer.** `ans[0..n−1]`.
8. **Complexity.** Two passes × n nodes × O(1) = O(n).

**Rerooting on a 5-node tree.** Edges `0-1, 0-2, 1-3, 1-4`, rooted at 0.

```mermaid
flowchart TD
    N0["0: count 5, down 6"] --> N1["1: count 3, down 2"]
    N0 --> N2["2: count 1, down 0"]
    N1 --> N3["3: count 1, down 0"]
    N1 --> N4["4: count 1, down 0"]
```

Pass 1 goes **up** (leaves first): `down[1] = (0+1) + (0+1) = 2`, `down[0] = (2+3) + (0+1) = 6`. So `ans[0] = 6`.

Pass 2 goes **down** (root first). Move the root across each edge:

```mermaid
flowchart TD
    A0["ans 0 = 6"] -->|"6 - 3 + 2"| A1["ans 1 = 5"]
    A0 -->|"6 - 1 + 4"| A2["ans 2 = 9"]
    A1 -->|"5 - 1 + 4"| A3["ans 3 = 8"]
    A1 -->|"5 - 1 + 4"| A4["ans 4 = 8"]
```

Check `ans[1]` by hand: distances from 1 are 0→1, 2→2, 3→1, 4→1, total 5. ✓ Program output for this tree: `[6, 5, 9, 8, 8]`.

The picture in words: moving from 0 to 1, the 3 nodes on 1's side (1, 3, 4) step 1 closer, and the 2 nodes on 0's side (0, 2) step 1 further: 6 − 3 + 2 = 5.

```java
public int[] sumOfDistancesInTree(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        adj.add(new ArrayList<>());
    }
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
        adj.get(e[1]).add(e[0]);
    }
    // iterative DFS order from root 0
    int[] parent = new int[n];
    int[] order = new int[n];
    int size = 0;
    // nodes are 0..n-1 here, so the "no parent" marker must be -1
    Arrays.fill(parent, -1);
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(0);
    while (!stack.isEmpty()) {
        int v = stack.pop();
        order[size++] = v;
        for (int u : adj.get(v)) {
            if (u != parent[v]) {
                parent[u] = v;
                stack.push(u);
            }
        }
    }
    // pass 1 (children -> parent): subtree sizes and distance sums inside subtree
    int[] count = new int[n];
    long[] down = new long[n];
    for (int i = n - 1; i >= 0; i--) {
        int v = order[i];
        // count v itself
        count[v] += 1;
        if (parent[v] != -1) {
            int p = parent[v];
            count[p] += count[v];
            // every node in v's subtree is one step further from p
            down[p] += down[v] + count[v];
        }
    }
    // pass 2 (parent -> children): move the root across each edge
    long[] ans = new long[n];
    ans[0] = down[0];
    // order[0] is the root; every later node's parent appears earlier
    for (int i = 1; i < n; i++) {
        int v = order[i];
        int p = parent[v];
        // count[v] nodes get 1 closer, (n - count[v]) nodes get 1 further
        ans[v] = ans[p] - count[v] + (n - count[v]);
    }
    int[] result = new int[n];
    for (int i = 0; i < n; i++) {
        result[i] = (int) ans[i];
    }
    return result;
}
```

**Why `long`.** On a path of n nodes the end node's sum is n(n−1)/2. For LeetCode (3·10⁴) that's 4.5·10⁸, fits in `int`, so the final cast is safe. For CSES (2·10⁵) it's 2·10¹⁰: overflows `int`. Print the `long` values directly there.

**CSES Tree Distances II** is the same code with nodes `1..n`: root at 1, use 0 as the "no parent" marker, print `ans[1..n]` as `long`. Fast I/O required.

**Dry run** on the LeetCode example (`0-1, 0-2, 2-3, 2-4, 2-5`):

| v | parent | count[v] | down[v] | ans[v] |
|---|---|---|---|---|
| 0 | — | 6 | 8 | 8 |
| 1 | 0 | 1 | 0 | 8 − 1 + 5 = 12 |
| 2 | 0 | 4 | 3 | 8 − 4 + 2 = 6 |
| 3 | 2 | 1 | 0 | 6 − 1 + 5 = 10 |
| 4 | 2 | 1 | 0 | 10 |
| 5 | 2 | 1 | 0 | 10 |

Program output: `count = [6,1,4,1,1,1]`, `down = [8,0,3,0,0,0]`, answer `[8, 12, 6, 10, 10, 10]`. Also `n = 1` → `[0]`, `n = 2` → `[1, 1]`. Random check: 2000 trees with 1..14 nodes against BFS-from-every-node, all equal.

**Complexity.** O(n) time and memory.

**The trap.** Doing pass 2 in the wrong order. `ans[v]` reads `ans[p]`, so the parent must be finished first. Looping `order` forwards (parents first) guarantees that; looping backwards gives garbage. Second trap: `n − count[v]` uses the **total** n, not `count[p]`.

**Follow-ups a senior interviewer asks.**
- *"Max distance from every node instead (CSES Tree Distances I)?"* Rerooting with max: each node needs its **top two** downward heights (from different children), so that when moving the root to child v, the parent's "up" value uses the best height that did *not* come through v. Shortcut: the farthest node from anyone is an end of a diameter, so 3 BFS runs also work.
- *"What makes a problem rerootable?"* You must be able to (1) combine children's values, and (2) "remove" one child's contribution from the parent's value in O(1). Sums remove by subtraction. Max/min can't be subtracted, so keep the top two, or prefix/suffix combinations of the children (AtCoder DP V Subtree uses prefix/suffix products, because its modulus M isn't prime and division is not allowed).
- *"Edge weights?"* Replace `count[v]` by `w(p,v) · count[v]` in both passes.

---

## Practice ladder (do in order)

**🟢 Warm-up (subtree aggregates)**
- LC 104 Maximum Depth of Binary Tree
- LC 543 Diameter of Binary Tree (W2)
- LC 2265 Count Nodes Equal to Average of Subtree
- CSES [Subordinates](https://cses.fi/problemset/task/1674) (W4)

**🟡 Core (take / don't take, returning several values)**
- LC 337 House Robber III ⭐ (W1)
- LC 1372 Longest ZigZag Path in a Binary Tree
- LC 979 Distribute Coins in Binary Tree ⭐
- LC 1026 Maximum Difference Between Node and Ancestor
- AtCoder DP [P - Independent Set](https://atcoder.jp/contests/dp/tasks/dp_p) (W5)
- CSES [Tree Matching](https://cses.fi/problemset/task/1130) (W6)
- CSES [Tree Diameter](https://cses.fi/problemset/task/1131)

**🔴 Hard (multi-state and rerooting)**
- LC 124 Binary Tree Maximum Path Sum (W3)
- LC 968 Binary Tree Cameras ⭐ (W7)
- LC 2246 Longest Path With Different Adjacent Characters ⭐
- LC 834 Sum of Distances in Tree ⭐ (W8)
- LC 2538 Difference Between Maximum and Minimum Price Sum (rerooting with max)
- CSES [Tree Distances I](https://cses.fi/problemset/task/1132) (rerooting with top-two heights)
- CSES [Tree Distances II](https://cses.fi/problemset/task/1133) (W8)
- AtCoder DP [V - Subtree](https://atcoder.jp/contests/dp/tasks/dp_v) (rerooting with prefix/suffix products, modulus M not prime)

All CSES and AtCoder problems: iterative order or a big-stack thread, plus `BufferedReader` input.

---

## Self-test

1. Why does a plain DFS count as DP on a tree, with no memo table?
<details><summary>Answer</summary>Each subtree is a subproblem, and a DFS visits each subtree exactly once, computing its answer from the children's answers. No subproblem is asked twice, so there's nothing to cache. The "table" is the return values (or an array indexed by node).</details>

2. In House Robber III, why is `skip = max(L[0], L[1]) + max(R[0], R[1])` and not `L[1] + R[1]`?
<details><summary>Answer</summary>Skipping a node *allows* its children to be robbed; it doesn't force it. Each child independently picks whatever is better for it.</details>

3. In Diameter and Max Path Sum, why is the value you return different from the value you record in the global best?
<details><summary>Answer</summary>The parent can only extend a path that goes straight down one side. The path that bends at a node (using both children) is a complete candidate answer, but it can't be extended upward, so it's recorded, not returned.</details>

4. In LC 124, why must `bestPath` start at `Integer.MIN_VALUE` and not 0?
<details><summary>Answer</summary>The path must contain at least one node. If every value is negative (e.g. `[-3]`), the answer is negative; starting at 0 would wrongly return 0.</details>

5. In Independent Set, why do the counts multiply across children?
<details><summary>Answer</summary>Once v's colour is fixed, the children's subtrees don't touch each other, so their colourings are independent. The number of ways to choose independent things is the product of the ways for each.</details>

6. Your recursive DFS passes on LeetCode but crashes on CSES. Why, and what are two fixes?
<details><summary>Answer</summary>CSES trees can be a path of 2·10⁵ nodes, so recursion depth is 2·10⁵ and Java's default stack overflows (`StackOverflowError`). Fix 1: build a parent-before-child order (stack or BFS), then process it backwards. Fix 2: run the solution in a `new Thread(null, runnable, "main", 1 << 27)` with a big stack.</details>

7. Why does Binary Tree Cameras need 3 states, not 2?
<details><summary>Answer</summary>A node without a camera may already be covered by a child, or may still need its parent's camera. The parent must know the difference: if the child is uncovered, the parent is forced to hold a camera. "Camera / no camera" can't express that.</details>

8. In Tree Matching, how do you compute "v matched with one child" in O(children) instead of O(children²)?
<details><summary>Answer</summary>Compute `sumBest` = sum of every child's best once. For each candidate child u, the total is `sumBest − best(u) + free[u] + 1`: swap only u's contribution.</details>

9. In rerooting (LC 834), derive `ans[v]` from `ans[p]` for a child v.
<details><summary>Answer</summary>Moving the root from p to v: the `count[v]` nodes in v's subtree get 1 closer, the other `n − count[v]` nodes get 1 further. So `ans[v] = ans[p] − count[v] + (n − count[v])`.</details>

10. Why does pass 2 of rerooting loop the DFS order forwards, while pass 1 loops it backwards?
<details><summary>Answer</summary>Pass 1 needs children before parents (backwards over a pre-order list). Pass 2 computes `ans[v]` from `ans[parent]`, so parents must come first (forwards).</details>

---

## Interview playbook

- **Name the shape first:** "It's a tree, and the answer for a node depends only on its subtree, so I'll do a post-order DFS and return a small DP value per node."
- **Say the meaning sentence out loud,** including what you return: "My helper returns `{best if this node is skipped, best if taken}`; index 0 is skip, index 1 is take."
- **Separate 'returned' from 'recorded'** for paths that bend: "I return the best single chain to my parent, and I update a global with the path bending here."
- **State the base case for `null`/leaf precisely,** including sentinels: "null is covered with 0 cameras and can't hold one, so INF there. I use 10⁶ instead of `MAX_VALUE` because I add two of them."
- **Give complexity as states × transition:** "n nodes, constant work per child edge, so O(n) time and O(h) stack."
- **Raise recursion depth yourself:** "For 10⁵ nodes in a line this recursion could overflow; I'd switch to an iterative order: stack pre-order, then process backwards."
- **For 'every node as root', jump to rerooting:** "Naively O(n²). Pass 1 computes subtree values, pass 2 moves the root across each edge in O(1): `ans[child] = ans[parent] − count + (n − count)`."
- **Verify on a tiny tree** (a path of 3 or a 5-node tree) before saying you're done.

---

## The one trap to remember

The value a node **returns** to its parent and the value that **answers** the question are often different things. The parent can only use what fits *its* view (one straight chain, "is my child covered?", "is my child free?"), while the real answer may bend at the node, or may need a state the parent never sees. Before writing code, write two sentences: "my helper returns ___" and "the final answer is ___". If they're the same sentence, double-check. If you can't write the first one in plain words, add a state.
