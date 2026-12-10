# Topic 8: DP on DAGs & Graphs
### *Every DP is a path through a graph that never loops back*

**Before you start:** [00 DP From Zero](00-dp-from-zero.md) (memoization, tabulation, the DP Recipe), [01 1D DP](01-1d-dp.md) (climbing stairs, house robber). From the graphs phase you need BFS, adjacency lists and Dijkstra. If "in-degree" sounds new, it is explained below.

**Spot it first:** [Spotting DP → Bitmask, digit, DAG, games card](pattern-recognition.md#spot-it-cards).

**By the end of this lesson you will:**
- see that *every* DP you have written so far is a longest/shortest/counting path on a hidden graph of states;
- know exactly why DP needs that graph to have **no cycles**, and what to use when it does have them (Dijkstra, Bellman-Ford);
- run DP on a graph in **topological order** with Kahn's algorithm, or with **memoized DFS**, and know when each is safer;
- explain why "longest path" is easy on a DAG but NP-hard on a general graph;
- solve 6 problems from AtCoder, CSES and LeetCode, including path reconstruction, counting mod 10⁹+7, an implicit grid graph, cycle detection and DP on top of Dijkstra.

---

## 1. The idea in everyday words

Think of a recipe for a cake. You must melt butter before mixing the batter. You must mix before baking. You must bake before icing. Some steps don't depend on each other (whip the cream, preheat the oven), but no step ever depends on a step that depends on it. If "bake" needed "ice", and "ice" needed "bake", you could never start.

A **DP** works the same way. Each **state** (like "the best answer for the first 5 houses") is a step. A state can only be computed after the states it depends on. Draw an arrow from each state to the states built from it, and you get a picture of arrows between boxes. That picture is a **graph**. Because no answer may depend on itself, the graph has no loops. A graph with arrows and no loops is a **DAG**.

So the big insight of this lesson is:

> **Every DP is a path problem on a DAG of states.** "Best answer" = longest or shortest path. "Number of ways" = number of paths. A DP is possible *only* when this state graph has no cycles.

Until now the DAG was hidden: the order was simply "i from 0 to n". In this lesson the DAG is given to you directly (a list of edges), or hidden in a grid, or created by Dijkstra. The tool is the same: process the boxes in an order where every arrow points forward, and fill in the answers.

A two-line reminder from Lesson 00: **top-down = memoization** (recursion plus a cache), **bottom-up = tabulation** (loops filling a table). Both work here. On graphs the "loop order" is a topological order.

---

## 2. Your old DPs, drawn as DAGs

Climbing Stairs: `ways(i) = ways(i-1) + ways(i-2)`, with `ways(0) = ways(1) = 1`. Draw one box per state and an arrow from each state to the states that use it:

```mermaid
graph LR
    S0[ways 0] --> S1[ways 1]
    S0 --> S2[ways 2]
    S1 --> S2
    S1 --> S3[ways 3]
    S2 --> S3
    S2 --> S4[ways 4]
    S3 --> S4
    S3 --> S5[ways 5]
    S4 --> S5
```

Read it out loud:

- Every arrow goes left to right. There is no way to walk back. That is the **no cycles** property.
- `ways(5)` is the **number of paths** from `ways 0` to `ways 5` in this picture (each path is one way to climb). Count them and you get 8, the same as the formula.
- The Fibonacci recursion tree from Lesson 00 is this DAG "unrolled". The tree repeats boxes because many paths reach the same box. That repetition is exactly the **overlapping subproblems**. Memoization collapses the tree back into the DAG: each box is computed once.
- "Loop i from 0 to n" works because 0, 1, 2, ... is a **topological order** of this DAG: every arrow points from an earlier number to a later one.

The same is true of every DP you will meet:

| DP | State graph | What the DP computes on it |
|---|---|---|
| Climbing stairs | box per stair, arrows +1 and +2 | number of paths |
| Min cost climbing stairs | same, edges carry a cost | shortest path |
| House robber | box per house | longest (max-weight) path |
| Unique paths in a grid | box per cell, arrows right and down | number of paths |
| LCS | box per `(i, j)`, arrows from `(i-1, j)`, `(i, j-1)`, `(i-1, j-1)` | longest path |
| 0/1 knapsack | box per `(item, capacity)` | longest path |

**Optimal substructure** (the best answer is built from best answers of smaller states) is just the statement "a longest path to X ends with an edge `Y → X` plus a longest path to Y".

---

## 3. Why cycles break DP

Suppose state A needs B and B needs A. To fill A you must already know B. To fill B you must already know A. There is no first box to compute. Memoization would recurse A → B → A → B → ... forever (a stack overflow). Tabulation has no valid loop order.

What do you do then?

| Your graph | Goal | Tool | Why |
|---|---|---|---|
| DAG | longest / shortest / count paths | **DP in topological order**, O(V + E) | every box has all inputs before it is computed |
| Cycles, all edge weights ≥ 0 | shortest path | **Dijkstra**, O(E log V) | it *discovers* an order (by distance) that behaves like a topological order |
| Cycles, negative weights allowed | shortest path | **Bellman-Ford**, O(V · E) | it relaxes every edge V − 1 times; "a shortest path uses at most V − 1 edges" is the DAG hidden inside |
| Cycles | longest simple path | **NP-hard**, no known fast algorithm | see below |
| Cycles | count paths | infinite if a cycle is reachable on the way | report -1 / "infinite" |

### Why longest path is easy on a DAG but NP-hard in general

On a DAG, any path you walk is automatically **simple** (it never repeats a node), because you can't come back to a node without a cycle. So "the longest path ending at v" only depends on "the longest path ending at each u with an edge u → v". Small answers combine into big ones. That's optimal substructure.

On a graph with cycles, the longest path must still be simple (otherwise you would loop forever and the length would be infinite). Now the best path to v *depends on which nodes you already used*. The state would have to include "the set of visited nodes", which has 2ⁿ possibilities. That's the bitmask DP of [Topic 9](09-bitmask-dp.md), and it's exponential. In fact longest simple path contains the Hamiltonian path problem (is there a path of length n − 1?), which is **NP-hard**: nobody knows a polynomial algorithm.

Shortest path on a graph with non-negative weights doesn't have this problem: a shortest path never wants to repeat a node anyway (a loop can only add cost). That's why Dijkstra works on cyclic graphs but no "Dijkstra for longest path" exists.

> **Interview one-liner:** "Longest path is NP-hard in general, but on a DAG it's O(V + E) DP in topological order, because every path in a DAG is simple, so the answer for a node depends only on its predecessors."

---

## 4. Two ways to get a valid order

### 4.1 Topological order with Kahn's algorithm (bottom-up)

A **topological order** lists the nodes so that every edge `u → v` has u before v. It exists if and only if the graph is a DAG.

**Kahn's algorithm** builds it like peeling an onion:

1. Count each node's **in-degree** (number of arrows coming in).
2. Put every node with in-degree 0 in a queue. Nothing must happen before them.
3. Pop a node u. Output it. For each arrow `u → v`, "remove" the arrow: lower v's in-degree by 1. If v's in-degree becomes 0, all its inputs are done, so push v.
4. If fewer than n nodes were output, the leftover nodes sit on a cycle.

```mermaid
flowchart TD
    A[Count in-degree of every node] --> B[Queue every node with in-degree 0]
    B --> C{Queue empty?}
    C -- no --> D[Pop u and finalise dp of u]
    D --> E[For each edge u to v: update dp of v, then in-degree of v minus 1]
    E --> F[If in-degree of v is 0, push v]
    F --> C
    C -- yes --> G{Popped all n nodes?}
    G -- yes --> H[DAG: answers are ready]
    G -- no --> I[Cycle found]
```

The DP rides along for free: when u is popped, all its predecessors were popped earlier, so `dp[u]` is final. We then "push" its value forward along each outgoing edge.

### 4.2 Memoized DFS (top-down)

Write the recursion "answer for v = best over the neighbours of v" and cache it. The recursion itself finds a valid order: a node returns only after all the nodes it needs have returned. Usually shorter to write.

### 4.3 Which one to use

| | Kahn's (bottom-up) | Memoized DFS (top-down) |
|---|---|---|
| Recursion depth | none: a loop and a queue | up to the longest path, can be 10⁵ |
| Java stack risk | none | `StackOverflowError` at around 10⁴ frames with the default stack |
| Detects a cycle | yes, free: `processed < n` | needs a third "in progress" colour |
| Visits | every node | only nodes reachable from where you start |
| Best for | big inputs (AtCoder/CSES, n up to 10⁵), cycle checks | implicit graphs (grids), small depth, "from this start only" |

Rule in this lesson: **if the longest chain can exceed about 5,000 nodes, use Kahn's**. Java's default thread stack is small, and a chain of 10⁵ nodes will crash a recursive DFS.

---

## 5. Jargon table

| Term | Full name | What it does | Tiny example |
|---|---|---|---|
| DAG | Directed Acyclic Graph | arrows with a direction, and no way to come back to where you started | 1 → 2 → 3, 1 → 3 |
| State graph | graph of DP states | one node per DP state, edge from a state to the states that use it | Climbing stairs picture above |
| In-degree | number of incoming edges | tells Kahn's when a node is ready | in 1 → 3, 2 → 3, node 3 has in-degree 2 |
| Topological order | — | node order where every edge points forward | 1, 2, 3 for the example above |
| Kahn's algorithm | BFS topological sort | repeatedly removes in-degree-0 nodes | see section 4.1 |
| Relax an edge | — | try to improve `dp[v]` using `dp[u]` and the edge `u → v` | `dp[v] = max(dp[v], dp[u] + 1)` |
| Push DP | forward DP | the finished node sends its value to its successors | Kahn's style |
| Pull DP | backward DP | a node reads the values of its predecessors / successors | memoized DFS style |
| Implicit graph | — | graph not given as edges, defined by a rule | grid cell → bigger neighbour |
| Shortest-path DAG | — | only the edges that lie on some shortest path; always acyclic if weights > 0 | CSES Investigation |
| NP-hard | — | no known polynomial-time algorithm; believed impossible | longest simple path on a general graph |

---

## 6. How to recognise this kind of problem

**Strong signals**
- "Directed graph, **no cycles**" / "it is guaranteed there are no directed cycles" / "flights only go forward".
- "Longest path", "maximum number of cities", "number of routes from 1 to n" on a directed graph.
- "Tasks with prerequisites, find the earliest finish time" (Parallel Courses III).
- A grid or array where you may only move to a **strictly larger** (or smaller) value. Strictly increasing values can't loop, so the graph is a DAG without being told so.
- "Return -1 if there is a cycle" (the problem wants Kahn's cycle check plus a DP).
- "Count shortest paths", "minimum/maximum number of edges among shortest paths" (Dijkstra plus DP).

**Anti-signals**
- Undirected graph, or directed with cycles, and you need a *longest* path: that's NP-hard unless n ≤ 20 (bitmask DP).
- Weights can be negative and there may be cycles: Bellman-Ford, not a topological DP.
- Moves allowed to an **equal or smaller** value as well as larger: cycles are possible, the "implicit DAG" trick breaks.
- The graph is a tree: use tree DP ([Topic 7](07-tree-dp.md)); it's a special DAG with a simpler order.

---

## 7. Pattern and template table

| Pattern | dp meaning | Transition on edge u → v | Initial values | Answer |
|---|---|---|---|---|
| P1 Longest path anywhere | `dp[v]` = most edges on a path ending at v | `dp[v] = max(dp[v], dp[u] + 1)` | all 0 | max over all v |
| P2 Longest path from s to t | `dp[v]` = most nodes on a path s → v, -1 if unreachable | only if `dp[u] != -1` | `dp[s] = 1`, rest -1 | `dp[t]`, walk `parent[]` back |
| P3 Count paths s to t | `ways[v]` = number of paths s → v | `ways[v] += ways[u]` (mod) | `ways[s] = 1` | `ways[t]` |
| P4 Implicit DAG (grid) | `dp[cell]` = longest path starting at cell | `1 + dp[bigger neighbour]` | 1 | max over cells |
| P5 Vector state per node | `count[v][c]` = max nodes of colour c on a path ending at v | element-wise max | own colour +1 when popped | max, or -1 on cycle |
| P6 DP on shortest-path DAG | dist, ways, minEdges, maxEdges | strict improvement resets, tie merges | `dist[s] = 0`, `ways[s] = 1` | values at t |

The Kahn's skeleton used by P1, P2, P3 and P5. Learn it once:

```java
// Builds an adjacency list for nodes 1..n from edges {from, to}.
List<List<Integer>> buildGraph(int n, int[][] edges) {
    // One list per node; index 0 is unused so node numbers match indices.
    List<List<Integer>> graph = new ArrayList<>();
    for (int i = 0; i <= n; i++) {
        graph.add(new ArrayList<>());
    }
    // Add a directed edge from e[0] to e[1].
    for (int[] e : edges) {
        graph.get(e[0]).add(e[1]);
    }
    return graph;
}
```

---

## Worked problems

| # | Problem | Pattern | Level |
|---|---|---|---|
| 8.1 | AtCoder DP G: Longest Path | P1 | 🟡 |
| 8.2 | CSES Longest Flight Route | P2 + path reconstruction | 🟡 |
| 8.3 | CSES Game Routes | P3 count mod 10⁹+7 | 🟡 |
| 8.4 | LC 329 Longest Increasing Path in a Matrix | P4 implicit DAG | 🔴 |
| 8.5 | LC 1857 Largest Color Value in a Directed Graph | P5 + cycle detection | 🔴 |
| 8.6 | CSES Investigation | P6 Dijkstra + DP | 🔴 |

---

### 8.1 AtCoder DP G: Longest Path · Pattern P1

**Problem.** A directed graph has n nodes (1..n) and m edges, and no directed cycles. Find the length (number of edges) of the longest directed path. n, m ≤ 10⁵.
Examples: n = 4, edges `1→2, 1→3, 3→2, 2→4, 3→4` → **3** (1 → 3 → 2 → 4). n = 6, edges `2→3, 4→5, 5→6` → **2**. n = 5, edges `5→3, 2→3, 2→4, 5→2, 5→1, 1→4, 4→3, 1→3` → **3**.

**Think it through (the DP Recipe).**
1. **Brute force:** from every start node, try every outgoing edge recursively, return the longest. Exponential: the number of paths in a DAG can be 2ⁿ.
2. **State:** the node where the path is. Once you stand at node v, what happens next doesn't depend on how you got there.
3. **Meaning sentence:** **`dp[v]` = the number of edges on the longest path that starts at v** (memo version) or **ends at v** (Kahn's version). Both are fine; they are mirror images.
4. **Transition:** last decision = the last edge used. Ends-at version: `dp[v] = max over edges u → v of dp[u] + 1`.
5. **Base cases:** a node with no incoming edge: `dp = 0` (a path of one node has zero edges).
6. **Order:** topological order (Kahn's), or memoize.
7. **Answer:** max of `dp[v]` over all v. The longest path can end anywhere.
8. **Complexity:** n states, and each edge is used once in total: O(n + m).

**Step 1: brute force recursion.**

```java
// Longest path anywhere, by trying every path. Exponential, for testing only.
int longestPathBrute(int n, int[][] edges) {
    List<List<Integer>> graph = buildGraph(n, edges);
    int best = 0;
    // The path may start at any node.
    for (int start = 1; start <= n; start++) {
        best = Math.max(best, bruteFrom(start, graph));
    }
    return best;
}

// Number of edges on the longest path that starts at node.
int bruteFrom(int node, List<List<Integer>> graph) {
    // A node with no outgoing edge gives a path of 0 edges.
    int best = 0;
    for (int next : graph.get(node)) {
        // Use the edge node -> next (1 edge), then continue from next.
        best = Math.max(best, 1 + bruteFrom(next, graph));
    }
    return best;
}
```

The same node is solved again and again (overlapping subproblems), so cache it.

**Step 2: memoization (top-down).**

```java
// Longest path anywhere, top-down. Fine when the longest chain is short.
int longestPathMemo(int n, int[][] edges) {
    List<List<Integer>> graph = buildGraph(n, edges);
    // memo[v] = -1 means "not computed yet". Real answers are >= 0, so -1 is safe.
    int[] memo = new int[n + 1];
    Arrays.fill(memo, -1);
    int best = 0;
    for (int start = 1; start <= n; start++) {
        best = Math.max(best, memoFrom(start, graph, memo));
    }
    return best;
}

// memo[node] = number of edges on the longest path starting at node.
int memoFrom(int node, List<List<Integer>> graph, int[] memo) {
    // Already solved: reuse it. This is what turns 2^n into n + m.
    if (memo[node] != -1) {
        return memo[node];
    }
    int best = 0;
    for (int next : graph.get(node)) {
        best = Math.max(best, 1 + memoFrom(next, graph, memo));
    }
    memo[node] = best;
    return best;
}
```

Correct, O(n + m), but a chain `1 → 2 → ... → 100000` means 10⁵ nested calls. Java throws `StackOverflowError` long before that. So on AtCoder we go bottom-up.

**Step 3: bottom-up with Kahn's algorithm.**

```java
// Longest path anywhere, bottom-up in topological order. No recursion.
int longestPathKahn(int n, int[][] edges) {
    List<List<Integer>> graph = buildGraph(n, edges);
    // indegree[v] = number of edges into v that are not processed yet.
    int[] indegree = new int[n + 1];
    for (int[] e : edges) {
        indegree[e[1]]++;
    }
    // Start with every node that has nothing before it.
    ArrayDeque<Integer> queue = new ArrayDeque<>();
    for (int v = 1; v <= n; v++) {
        if (indegree[v] == 0) {
            queue.add(v);
        }
    }
    // dp[v] = edges on the longest path ending at v. Starts at 0 (path of just v).
    int[] dp = new int[n + 1];
    int best = 0;
    while (!queue.isEmpty()) {
        // All predecessors of u were popped earlier, so dp[u] is final now.
        int u = queue.poll();
        best = Math.max(best, dp[u]);
        for (int v : graph.get(u)) {
            // Extend the best path ending at u by the edge u -> v.
            dp[v] = Math.max(dp[v], dp[u] + 1);
            // One fewer unfinished input for v.
            indegree[v]--;
            // All inputs of v are done: v is ready.
            if (indegree[v] == 0) {
                queue.add(v);
            }
        }
    }
    return best;
}
```

**Step 4: space optimisation?** Not here, and it's worth knowing why. In climbing stairs we kept only the last 2 values because the DAG has a fixed "width": state i only needs i-1 and i-2. A general graph has no such shape. Any node may be needed by a node far later in the order, so we must keep all n values. O(n) memory for an O(n + m) input is already optimal.

**Dry run** (example 1: edges `1→2, 1→3, 3→2, 2→4, 3→4`; dp shown for nodes 1..4, from real program output):

| Step | Pop | dp[1..4] after its edges | Queue after |
|---|---|---|---|
| start | — | 0, 0, 0, 0 | [1] |
| 1 | 1 | 0, 1, 1, 0 | [3] (node 2 still waits for 3) |
| 2 | 3 | 0, 2, 1, 2 | [2] |
| 3 | 2 | 0, 2, 1, 3 | [4] |
| 4 | 4 | 0, 2, 1, 3 | [] |

Answer: max = **3**.

**Complexity.** O(n + m) time, O(n + m) space (graph plus arrays).

**The trap.** Using plain BFS order (a `visited` array, push a node the first time you see it) instead of in-degree order. In the example, BFS from 1 would finish node 2 with `dp = 1` before it learns that `1 → 3 → 2` gives 2. A node is only ready when **all** its incoming edges are done. The second trap: the recursive version passing the samples and then crashing on a long chain.

**Follow-ups a senior interviewer asks.**
- *Edges have weights. Longest weighted path?* Same code, `dp[u] + w`. Use `long` if weights × n can exceed 2³¹.
- *Shortest path on a DAG?* Same code with `min`, and it works even with **negative** weights, which Dijkstra can't do. O(n + m), faster than Dijkstra.
- *What if the graph might have a cycle?* Kahn's pops fewer than n nodes. Detect it and report; a longest path is then NP-hard (or infinite if walks may repeat).
- *Print the path.* Keep `parent[v]` = the u that gave the best `dp[v]`. See 8.2.
- *Could you avoid recursion in the memo version?* Yes: an explicit stack DFS that pushes a node twice (enter / exit), and computes it on exit. Kahn's is simpler.

---

### 8.2 CSES Longest Flight Route · Pattern P2 + path reconstruction

**Problem.** n cities, m one-way flights, no directed cycles. Find a route from city 1 to city n that visits as many cities as possible. Print the number of cities and the route, or `IMPOSSIBLE`. n ≤ 10⁵, m ≤ 2·10⁵.
Example: n = 5, flights `1→2, 2→5, 1→3, 3→4, 4→5` → **4 cities: 1 3 4 5**.

Our method returns the route as an `int[]`, empty if impossible.

**Think it through.**
1. **Brute force:** recursion over every route from 1, keep the longest that ends at n.
2. **State:** the current city.
3. **Meaning sentence:** **`dp[v]` = the most cities on any route from city 1 to city v, or -1 if v can't be reached from 1.**
4. **Transition:** last decision = last flight `u → v`: `dp[v] = max(dp[u] + 1)` over **reachable** u.
5. **Base case:** `dp[1] = 1` (the route "just city 1" has one city). Every other city starts at -1.
6. **Order:** topological order of the **whole** graph.
7. **Answer:** `dp[n]`; rebuild the route with `parent[]`.
8. **Complexity:** O(n + m).

Why the sentinel -1 and not 0? 0 would look like a real (tiny) route and `0 + 1` would make an unreachable city look reachable. Why not `Integer.MIN_VALUE`? `MIN_VALUE + 1` is fine, but other code (like `dp + 1` on many hops) gets close to overflow traps; an explicit `-1` and an explicit check is clearer.

**Brute force recursion** (used for testing):

```java
// Most cities on a route node -> n, or -1 if n can't be reached. Exponential.
int flightBrute(int node, int n, List<List<Integer>> graph) {
    // Reached the target: the route "n" has 1 city.
    if (node == n) {
        return 1;
    }
    int best = -1;
    for (int next : graph.get(node)) {
        int rest = flightBrute(next, n, graph);
        // Only extend routes that actually reach n.
        if (rest != -1) {
            best = Math.max(best, rest + 1);
        }
    }
    return best;
}
```

**Memoized version:** add `int[] memo` filled with -2 (because -1 is already a real answer meaning "unreachable") and return `memo[node]` if it isn't -2. Same depth problem as 8.1, so here is the version you submit:

**Bottom-up with Kahn's and a parent array:**

```java
// Longest route 1 -> n in a DAG. Returns the cities in order, or an empty array.
int[] longestFlightRoute(int n, int[][] edges) {
    List<List<Integer>> graph = buildGraph(n, edges);
    int[] indegree = new int[n + 1];
    for (int[] e : edges) {
        indegree[e[1]]++;
    }
    // Seed with EVERY in-degree-0 city, not just city 1.
    // Otherwise cities fed by unreachable cities never reach in-degree 0.
    ArrayDeque<Integer> queue = new ArrayDeque<>();
    for (int v = 1; v <= n; v++) {
        if (indegree[v] == 0) {
            queue.add(v);
        }
    }
    // dp[v] = most cities on a route 1 -> v; -1 means unreachable.
    int[] dp = new int[n + 1];
    Arrays.fill(dp, -1);
    dp[1] = 1;
    // parent[v] = the city just before v on the best route.
    int[] parent = new int[n + 1];
    while (!queue.isEmpty()) {
        int u = queue.poll();
        for (int v : graph.get(u)) {
            // Only a reachable u can extend a route; keep strictly better ones.
            if (dp[u] != -1 && dp[u] + 1 > dp[v]) {
                dp[v] = dp[u] + 1;
                parent[v] = u;
            }
            // Still lower the in-degree, even if u was unreachable.
            indegree[v]--;
            if (indegree[v] == 0) {
                queue.add(v);
            }
        }
    }
    if (dp[n] == -1) {
        return new int[0];
    }
    // Walk parents back from n, filling the route from the end.
    int[] path = new int[dp[n]];
    int city = n;
    for (int i = dp[n] - 1; i >= 0; i--) {
        path[i] = city;
        city = parent[city];
    }
    return path;
}
```

**Space optimisation:** not possible for the same reason as 8.1, and `parent[]` is needed anyway to print the route.

**Dry run** (the example; dp and parent for cities 1..5, from real program output):

| Pop | dp[1..5] | parent[1..5] | Queue after |
|---|---|---|---|
| start | 1, -1, -1, -1, -1 | 0, 0, 0, 0, 0 | [1] |
| 1 | 1, 2, 2, -1, -1 | 0, 1, 1, 0, 0 | [2, 3] |
| 2 | 1, 2, 2, -1, 3 | 0, 1, 1, 0, 2 | [3] |
| 3 | 1, 2, 2, 3, 3 | 0, 1, 1, 3, 2 | [4] |
| 4 | 1, 2, 2, 3, **4** | 0, 1, 1, 3, **4** | [5] |
| 5 | unchanged | unchanged | [] |

`dp[5] = 4`. Walk back: 5 ← 4 ← 3 ← 1. Route **1 3 4 5**. Note that city 5 first got `dp = 3` through city 2, and was improved later. That's why it must wait for its in-degree to reach 0.

**Complexity.** O(n + m) time and space.

**The trap.** Seeding the queue with only city 1. If some city x with in-degree 0 (unreachable from 1) has an edge into y, then y's in-degree never reaches 0 and y is never processed, even if it lies on the best route from 1. Seed with every in-degree-0 node and let `dp = -1` block the unreachable ones. A second trap: forgetting `dp[u] != -1`, so `-1 + 1 = 0` makes an unreachable city look like a route.

**Follow-ups.**
- *Fewest cities instead?* That's plain BFS from 1, no DAG needed.
- *Lexicographically smallest among the longest routes?* Compute "longest from v to n" backwards (reverse topological order), then walk forward from 1 always choosing the smallest next city with `best[next] = best[v] - 1`.
- *Cycles allowed?* NP-hard in general; check `processed < n` and reject.

---

### 8.3 CSES Game Routes · Pattern P3 (count paths mod 10⁹+7)

**Problem.** A game has n levels and m one-way teleporters, and no directed cycles. How many different routes go from level 1 to level n? Print the answer mod 10⁹+7. n ≤ 10⁵, m ≤ 2·10⁵.
Example: n = 4, teleporters `1→2, 2→4, 1→3, 3→4, 1→4` → **3**.

**Think it through.**
1. **Brute force:** `count(v) = 1 if v == n, else the sum of count(next)`. Exponential.
2. **State:** the current level.
3. **Meaning sentence:** **`ways[v]` = the number of different routes from level 1 to level v, mod 10⁹+7.**
4. **Transition:** last decision = the last teleporter `u → v`. Different last teleporters give different routes, so **add**: `ways[v] += ways[u]`.
5. **Base case:** `ways[1] = 1` (the empty route). Others 0. Here 0 is a correct starting value, not a sentinel: unreachable means zero routes.
6. **Order:** topological.
7. **Answer:** `ways[n]`.
8. **Complexity:** O(n + m).

This is climbing stairs on an arbitrary DAG: "number of ways to reach a state = sum of ways to reach its predecessors".

**Brute force recursion:**

```java
// Number of routes node -> n. Exponential; for testing only.
long countBrute(int node, int n, List<List<Integer>> graph) {
    // Reached the target: exactly one way (stop here).
    if (node == n) {
        return 1;
    }
    long total = 0;
    for (int next : graph.get(node)) {
        total += countBrute(next, n, graph);
    }
    return total;
}
```

**Bottom-up with Kahn's:**

```java
// Number of routes 1 -> n in a DAG, mod 1e9+7.
int countRoutes(int n, int[][] edges) {
    final int MOD = 1_000_000_007;
    List<List<Integer>> graph = buildGraph(n, edges);
    int[] indegree = new int[n + 1];
    for (int[] e : edges) {
        indegree[e[1]]++;
    }
    ArrayDeque<Integer> queue = new ArrayDeque<>();
    for (int v = 1; v <= n; v++) {
        if (indegree[v] == 0) {
            queue.add(v);
        }
    }
    // ways[v] = routes 1 -> v. long, so adding two values below MOD can't overflow.
    long[] ways = new long[n + 1];
    ways[1] = 1;
    while (!queue.isEmpty()) {
        int u = queue.poll();
        for (int v : graph.get(u)) {
            // Every route to u, followed by u -> v, is a new route to v.
            ways[v] = (ways[v] + ways[u]) % MOD;
            indegree[v]--;
            if (indegree[v] == 0) {
                queue.add(v);
            }
        }
    }
    return (int) ways[n];
}
```

No `dp[u] != -1` check is needed: an unreachable u has `ways[u] = 0` and adds nothing.

**Dry run** (the example; ways for levels 1..4, real output):

| Pop | ways[1..4] | Queue after |
|---|---|---|
| start | 1, 0, 0, 0 | [1] |
| 1 | 1, 1, 1, 1 | [2, 3] |
| 2 | 1, 1, 1, 2 | [3] |
| 3 | 1, 1, 1, 3 | [4] |
| 4 | 1, 1, 1, 3 | [] |

Answer **3**: 1→4, 1→2→4, 1→3→4.

**Complexity.** O(n + m) time and space.

**The trap.** Forgetting the mod, or doing it in `int`: two values just under 10⁹+7 add to about 2·10⁹, which overflows `int` (max ≈ 2.147·10⁹). Use `long` for the sum. Also: if the graph *could* have a cycle reachable from 1 that reaches n, the count is infinite; this problem promises it can't.

**Follow-ups.**
- *Count routes of exactly k edges?* Add k to the state: `ways[v][j]`, O(k(n + m)); or matrix power for huge k on small n.
- *Count longest routes only?* Carry a pair (best length, count) like 8.6.
- *Mod a prime vs any number?* Only additions here, so any mod works. Division would need a prime and modular inverses.

---

### 8.4 LC 329 Longest Increasing Path in a Matrix · Pattern P4 (implicit DAG)

**Problem.** Given an m × n integer matrix, return the length of the longest strictly increasing path. From a cell you may move up, down, left or right. m, n ≤ 200, values in [0, 2³¹ − 1].
Examples: `[[9,9,4],[6,6,8],[2,1,1]]` → **4** (1, 2, 6, 9). `[[3,4,5],[3,2,6],[2,2,1]]` → **4** (3, 4, 5, 6). `[[1]]` → **1**.

**Think it through.**
1. **Brute force:** DFS from every cell into every strictly larger neighbour. Exponential in the worst case.
2. **State:** the cell `(r, c)`. Where you go from here doesn't depend on how you got here, because you can never revisit an earlier cell: values strictly increase.
3. **Meaning sentence:** **`dp[r][c]` = the number of cells on the longest strictly increasing path that starts at `(r, c)`.**
4. **Transition:** first move goes to a strictly larger neighbour: `dp[r][c] = 1 + max dp[neighbour]`, or 1 if there is none.
5. **Base case:** a cell with no larger neighbour (a "peak"): 1.
6. **Order:** larger values before smaller ones (or memoize).
7. **Answer:** max over all cells.
8. **Complexity:** m·n states, 4 neighbours each: O(m·n) for memo, O(m·n log(m·n)) for the sorted version.

**Why it's a DAG.** Draw an edge from each cell to every strictly larger neighbour. Following edges, the value strictly grows, so you can never come back. No cycles, even though the problem never mentions graphs. With "≥" instead of ">" two equal neighbours would form a cycle and this would break.

**Brute force** is the memo code below without the cache. On a 3 × 3 grid it's instant, so we use it for testing.

**Memoization (top-down).** Max depth is the longest path, up to 40,000 on a 200 × 200 snake. LeetCode runs Java with a big enough stack and this is the standard accepted answer, but read the bottom-up version too.

```java
// The 4 moves: down, up, right, left.
static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

public int longestIncreasingPath(int[][] matrix) {
    return lipMemo(matrix);
}

int lipMemo(int[][] matrix) {
    int rows = matrix.length;
    int cols = matrix[0].length;
    // memo[r][c] = 0 means "not computed". Real answers are >= 1, so 0 is a safe sentinel.
    int[][] memo = new int[rows][cols];
    int best = 0;
    // The path may start anywhere.
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            best = Math.max(best, lipFrom(matrix, r, c, memo));
        }
    }
    return best;
}

// Cells on the longest increasing path starting at (r, c).
int lipFrom(int[][] matrix, int r, int c, int[][] memo) {
    if (memo[r][c] != 0) {
        return memo[r][c];
    }
    // The cell itself is a path of length 1.
    int best = 1;
    for (int[] d : DIRS) {
        int nr = r + d[0];
        int nc = c + d[1];
        boolean inside = nr >= 0 && nr < matrix.length && nc >= 0 && nc < matrix[0].length;
        // Only strictly larger neighbours are edges of the DAG.
        if (inside && matrix[nr][nc] > matrix[r][c]) {
            best = Math.max(best, 1 + lipFrom(matrix, nr, nc, memo));
        }
    }
    memo[r][c] = best;
    return best;
}
```

Note: no `visited` array is needed. Strictly increasing values already stop you from walking in a circle.

**Bottom-up (iterative).** What's a topological order of this DAG? **Sorted by value!** Every edge goes from a smaller value to a larger one. So process cells from the largest value down to the smallest; when we reach a cell, all its larger neighbours are already finished.

To sort cells without a comparator, pack each cell into one `long`: `value × cells + index`. Sorting the longs sorts by value (ties by index, which doesn't matter). It fits: value < 2³¹ and cells ≤ 40,000 < 2¹⁶, so the key < 2⁴⁷.

```java
// Bottom-up: process cells from the largest value to the smallest.
int lipSorted(int[][] matrix) {
    int rows = matrix.length;
    int cols = matrix[0].length;
    int cells = rows * cols;
    // Pack (value, cell index) into one long so a plain sort orders by value.
    long[] keys = new long[cells];
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            int index = r * cols + c;
            keys[index] = (long) matrix[r][c] * cells + index;
        }
    }
    Arrays.sort(keys);
    // dp[r][c] = cells on the longest increasing path starting at (r, c).
    int[][] dp = new int[rows][cols];
    int best = 0;
    // From the end of the sorted array = largest values first.
    for (int k = cells - 1; k >= 0; k--) {
        // Unpack the cell index, then its row and column.
        int index = (int) (keys[k] % cells);
        int r = index / cols;
        int c = index % cols;
        dp[r][c] = 1;
        for (int[] d : DIRS) {
            int nr = r + d[0];
            int nc = c + d[1];
            boolean inside = nr >= 0 && nr < rows && nc >= 0 && nc < cols;
            // A larger neighbour was processed earlier, so its dp is final.
            if (inside && matrix[nr][nc] > matrix[r][c]) {
                dp[r][c] = Math.max(dp[r][c], 1 + dp[nr][nc]);
            }
        }
        best = Math.max(best, dp[r][c]);
    }
    return best;
}
```

(The other well-known iterative answer is Kahn's on the grid: out-degree = number of larger neighbours, start from the peaks, peel layer by layer; the number of layers is the answer. Same idea, O(m·n).)

**Dry run** (example 1, final `dp` from real program output):

```
matrix          dp (longest path starting here)
9 9 4           1 1 2
6 6 8           2 2 1
2 1 1           3 4 2
```

The 1 at the bottom middle: its larger neighbours are 6 (dp 2) and 2 (dp 3), so `dp = 1 + 3 = 4`: path 1 → 2 → 6 → 9. Answer **4**.

**Complexity.** Memo: O(m·n) time and space. Sorted: O(m·n log(m·n)) time, O(m·n) space.

**The trap.** Adding a `visited` array as in a normal grid DFS, and clearing it on the way back. That turns the memo into exponential backtracking, and mixing `visited` with `memo` gives wrong answers. The DAG property *is* the visited check. Second trap: using `>=`, which creates cycles between equal cells.

**Follow-ups.**
- *Count all increasing paths (LC 2328)?* Same DAG, change max to sum: `dp = 1 + sum dp[larger neighbour]`, mod 10⁹+7.
- *Why no stack overflow on LeetCode?* Depth ≤ 40,000 frames of a small method fits the judge's stack. In production code or CSES-size inputs, use the sorted or Kahn's version.
- *Diagonal moves allowed?* Add 4 more directions; still a DAG.
- *Non-strict (≥) allowed?* Equal-valued regions form cycles; compress each equal-valued connected region into one node first, then it's a DAG again (SCC condensation idea).

---

### 8.5 LC 1857 Largest Color Value in a Directed Graph · Pattern P5 (+ cycle detection)

**Problem.** n nodes (0..n-1), each with a colour `colors[i]` (a lowercase letter), and m directed edges. The colour value of a path is the count of the most frequent colour on it. Return the largest colour value of any path, or **-1 if the graph has a cycle**. n, m ≤ 10⁵.
Examples: `colors = "abaca"`, edges `[[0,1],[0,2],[2,3],[3,4]]` → **3** (0 → 2 → 3 → 4 has three `a`). `colors = "a"`, edges `[[0,0]]` → **-1**.

**Think it through.**
1. **Brute force:** check for a cycle with DFS; then walk every path from every node, counting colours.
2. **State:** the node alone isn't enough to say "most frequent colour", because the best path for colour `a` and for colour `b` may differ. So the state is **(node, colour)**: 26 numbers per node.
3. **Meaning sentence:** **`count[v][c]` = the largest number of nodes coloured c on any path that ends at v.**
4. **Transition:** last edge `u → v`: `count[v][c] = max(count[v][c], count[u][c])` for every c, and when v is finalised, add 1 for v's own colour.
5. **Base case:** all zeros; a node adds its own colour when it's popped.
6. **Order:** topological (Kahn's). If Kahn's can't pop all n nodes, there's a cycle: return -1.
7. **Answer:** the max of `count[v][colour of v]` over all v. (The best path for colour c can be assumed to end at a node of colour c, so checking the own colour is enough.)
8. **Complexity:** 26·n states, 26 work per edge: O(26·(n + m)).

Why take the max per colour separately? Because we want, *for each colour on its own*, the best path. Different colours may use different paths, and that's fine: the answer asks for one colour on one path, and we take the best over colours at the end.

**Memoization** (DFS with 3 colours: unvisited / in progress / done) works and detects cycles when it reaches an "in progress" node, but the depth can be 10⁵. Kahn's gives both the order and the cycle check with no recursion:

```java
public int largestPathValue(String colors, int[][] edges) {
    int n = colors.length();
    // Nodes are 0..n-1 here.
    List<List<Integer>> graph = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        graph.add(new ArrayList<>());
    }
    int[] indegree = new int[n];
    for (int[] e : edges) {
        graph.get(e[0]).add(e[1]);
        indegree[e[1]]++;
    }
    ArrayDeque<Integer> queue = new ArrayDeque<>();
    for (int v = 0; v < n; v++) {
        if (indegree[v] == 0) {
            queue.add(v);
        }
    }
    // count[v][c] = most nodes of colour c on a path ending at v.
    int[][] count = new int[n][26];
    // How many nodes Kahn's managed to pop. Less than n means a cycle.
    int processed = 0;
    int best = 0;
    while (!queue.isEmpty()) {
        int u = queue.poll();
        processed++;
        // All paths into u are merged; now count u itself.
        int myColor = colors.charAt(u) - 'a';
        count[u][myColor]++;
        best = Math.max(best, count[u][myColor]);
        for (int v : graph.get(u)) {
            // Each colour independently keeps its best path into v.
            for (int c = 0; c < 26; c++) {
                count[v][c] = Math.max(count[v][c], count[u][c]);
            }
            indegree[v]--;
            if (indegree[v] == 0) {
                queue.add(v);
            }
        }
    }
    // Nodes on a cycle never reach in-degree 0.
    if (processed < n) {
        return -1;
    }
    return best;
}
```

**Dry run** (example 1, real program logic; only non-zero counts shown):

| Pop | Its colour | count of popped node after +1 | best |
|---|---|---|---|
| 0 | a | a:1 | 1 |
| 1 | b | a:1, b:1 | 1 |
| 2 | a | a:2 | 2 |
| 3 | c | a:2, c:1 | 2 |
| 4 | a | a:3, c:1 | **3** |

5 nodes processed = n, so no cycle. Answer **3** (program prints 3; the self-loop example prints -1).

**Complexity.** O(26·(n + m)) time, O(26·n + m) space.

**The trap.** Adding the node's own colour when pushing to v instead of when popping u (you'd count v's colour once per incoming edge). And returning `best` before checking `processed < n`: a cycle somewhere unrelated to the best path must still give -1.

**Follow-ups.**
- *Why can't you just DFS with a visited set?* A node reached by two paths must merge both; "visited" would keep only the first.
- *Memory if colours were 10⁵ distinct values?* 26·n becomes n·k. Instead, solve once per colour (k passes) only for colours that appear, or note that answer counts for colour c only matter on nodes reachable from c-coloured nodes.
- *Find the actual path?* Store a parent per (node, colour) for the winning colour, or rerun for that one colour with a parent array.

---

### 8.6 CSES Investigation · Pattern P6 (Dijkstra + DP on the shortest-path DAG)

**Problem.** n cities, m one-way flights with prices (≥ 1). Find, for routes from city 1 to city n: (1) the minimum price, (2) how many minimum-price routes there are (mod 10⁹+7), (3) the fewest flights on a minimum-price route, (4) the most flights on a minimum-price route. n ≤ 10⁵, m ≤ 2·10⁵, price ≤ 10⁹. A route from 1 to n always exists.
Example: n = 4, flights `1→4 (5), 1→2 (4), 2→4 (5), 1→3 (2), 3→4 (3)` → **5 2 1 2**.

**Think it through.** The graph **may have cycles**, so no topological DP on the raw graph. But look only at edges `u → v` that lie on some shortest path, i.e. `dist[u] + w = dist[v]`. Since every price is ≥ 1, `dist` strictly grows along these edges, so they form a DAG: the **shortest-path DAG**. And Dijkstra pops nodes in increasing `dist`, which is a topological order of that DAG. So we run the DP *inside* Dijkstra.

1. **Brute force:** enumerate every simple route 1 → n, keep stats of the cheapest ones.
2. **State:** the city, but only once its distance is final.
3. **Meaning sentences:** **`dist[v]` = cheapest price 1 → v. `ways[v]` = number of cheapest routes to v. `minFlights[v]` / `maxFlights[v]` = fewest / most flights on a cheapest route to v.**
4. **Transition** on edge `u → v`, new price `d = dist[u] + w`:
   - `d < dist[v]`: a strictly better price. Old routes to v are no longer cheapest, so **reset**: `ways[v] = ways[u]`, `min = max = flights[u] + 1`.
   - `d == dist[v]`: another cheapest route. **Merge**: add ways, take min / max.
   - `d > dist[v]`: ignore.
5. **Base case:** `dist[1] = 0`, `ways[1] = 1`, flights 0. Others `dist = Long.MAX_VALUE` ("not reached").
6. **Order:** Dijkstra pop order. When u is popped with its final distance, every edge into u from the shortest-path DAG came from a node with *smaller* dist (prices ≥ 1), which was popped and relaxed earlier. So u's four values are final before u pushes them forward.
7. **Answer:** the four values at city n.
8. **Complexity:** O((n + m) log n), Dijkstra's cost; the DP adds O(1) per edge.

`dist` is `long`: up to 10⁵ flights × 10⁹ = 10¹⁴ > 2³¹. The sentinel `Long.MAX_VALUE` is never added to (we only add to `dist[u]` of a popped, reached node), so it can't overflow.

The heap entry is a small `record` that compares by distance. This avoids a lambda comparator:

```java
// One heap entry: a tentative distance and the city it belongs to.
record Entry(long dist, int node) implements Comparable<Entry> {
    // The heap pops the smallest distance first.
    public int compareTo(Entry other) {
        return Long.compare(dist, other.dist);
    }
}

// flights[i] = {from, to, price}. Returns {minPrice, routes mod 1e9+7, minFlights, maxFlights}.
long[] investigation(int n, int[][] flights) {
    final long MOD = 1_000_000_007L;
    // graph.get(u) holds {to, price} pairs.
    List<List<int[]>> graph = new ArrayList<>();
    for (int i = 0; i <= n; i++) {
        graph.add(new ArrayList<>());
    }
    for (int[] f : flights) {
        graph.get(f[0]).add(new int[]{f[1], f[2]});
    }
    // Long.MAX_VALUE = "not reached yet". It is only compared, never added to.
    long[] dist = new long[n + 1];
    Arrays.fill(dist, Long.MAX_VALUE);
    long[] ways = new long[n + 1];
    int[] minFlights = new int[n + 1];
    int[] maxFlights = new int[n + 1];
    dist[1] = 0;
    ways[1] = 1;
    PriorityQueue<Entry> heap = new PriorityQueue<>();
    heap.add(new Entry(0, 1));
    while (!heap.isEmpty()) {
        Entry top = heap.poll();
        int u = top.node();
        // Stale entry: u was already finalised with a smaller distance.
        if (top.dist() > dist[u]) {
            continue;
        }
        for (int[] edge : graph.get(u)) {
            int v = edge[0];
            long newDist = dist[u] + edge[1];
            if (newDist < dist[v]) {
                // Strictly cheaper: forget everything known about v and copy from u.
                dist[v] = newDist;
                ways[v] = ways[u];
                minFlights[v] = minFlights[u] + 1;
                maxFlights[v] = maxFlights[u] + 1;
                heap.add(new Entry(newDist, v));
            } else if (newDist == dist[v]) {
                // Equally cheap: u -> v is another edge of the shortest-path DAG. Merge.
                ways[v] = (ways[v] + ways[u]) % MOD;
                minFlights[v] = Math.min(minFlights[v], minFlights[u] + 1);
                maxFlights[v] = Math.max(maxFlights[v], maxFlights[u] + 1);
            }
        }
    }
    return new long[]{dist[n], ways[n], minFlights[n], maxFlights[n]};
}
```

**Dry run** (the example, real program output `[5, 2, 1, 2]`):

| Pop (dist) | Relaxations | State after (dist / ways / min / max) |
|---|---|---|
| 1 (0) | 4 ← 5 new; 2 ← 4 new; 3 ← 2 new | 2: 4/1/1/1, 3: 2/1/1/1, 4: 5/1/1/1 |
| 3 (2) | 3→4: 2+3 = 5 == 5, merge | 4: 5/**2**/1/**2** |
| 2 (4) | 2→4: 4+5 = 9 > 5, ignore | unchanged |
| 4 (5) | no edges | answer **5 2 1 2** |

Two cheapest routes: 1→4 (1 flight) and 1→3→4 (2 flights).

**Complexity.** O((n + m) log n) time, O(n + m) space.

**The trap.** Merging when a node is *pushed* rather than respecting the strict-vs-equal split: on a strict improvement you must **reset** ways, min and max, not add to them. The second, subtler trap: this only works because prices are ≥ 1. With zero-price flights, two nodes can share a distance and have an edge between them; then pop order among equal distances isn't a topological order of the shortest-path DAG, and ways can be pushed forward before they are complete. Fix for zero weights: run Dijkstra for `dist` first, then build the shortest-path DAG explicitly and run Kahn's DP on it (and cycles of zero edges make counts infinite).

**Follow-ups.**
- *Number of shortest paths in an unweighted graph?* Same DP inside BFS.
- *Second-shortest path?* Keep two distances per node (best and second best), not a DP on the DAG.
- *Which edges lie on at least one shortest path?* Run Dijkstra from 1 and from n on the reversed graph; edge `u → v` qualifies if `d1[u] + w + dn[v] == d1[n]`.
- *Negative edges, no negative cycles?* Bellman-Ford for dist, then DP on the shortest-path DAG with Kahn's.

---

## Practice ladder (do in order)

🟢 **Warm-up (graph view of old DPs)**
- LC 70 Climbing Stairs: redo it, and draw the state DAG on paper.
- LC 62 Unique Paths: count paths in the grid DAG.
- LC 207 Course Schedule: Kahn's cycle detection alone.
- LC 210 Course Schedule II: output the topological order.

🟡 **Core**
- [AtCoder DP G: Longest Path](https://atcoder.jp/contests/dp/tasks/dp_g)
- [CSES Longest Flight Route](https://cses.fi/problemset/task/1680)
- [CSES Game Routes](https://cses.fi/problemset/task/1681)
- LC 1136 Parallel Courses 🔒 (longest path in edges + 1)
- LC 2050 Parallel Courses III (longest weighted path on a DAG)
- LC 1976 Number of Ways to Arrive at Destination (count shortest paths: 8.6 in LeetCode form)
- LC 797 All Paths From Source to Target (enumeration on a DAG)

🔴 **Hard**
- LC 329 Longest Increasing Path in a Matrix
- LC 2328 Number of Increasing Paths in a Grid
- LC 1857 Largest Color Value in a Directed Graph
- [CSES Investigation](https://cses.fi/problemset/task/1202)
- LC 1786 Number of Restricted Paths From First to Last Node (Dijkstra from n, then DP on the DAG of decreasing distance)
- LC 787 Cheapest Flights Within K Stops (add "stops used" to the state so the state graph becomes a DAG)

---

## Self-test

<details><summary>1. Why is every DP a path problem on a DAG?</summary>

Make one node per state and an edge from each state to the states computed from it. A state can't depend on itself, so there are no cycles. "Best value" is a longest/shortest path in this graph, "number of ways" is a number of paths.
</details>

<details><summary>2. Why does DP fail when the state graph has a cycle?</summary>

Some state would need its own answer before it can be computed. No loop order works, and memoization recurses forever. You need a different algorithm (Dijkstra, Bellman-Ford) or a bigger state that breaks the cycle.
</details>

<details><summary>3. Why is longest path O(V + E) on a DAG but NP-hard on a general graph?</summary>

In a DAG every path is simple, so the best path to v depends only on the best paths to its predecessors. In a general graph the longest *simple* path must remember which nodes are used, which needs exponentially many states; it includes the Hamiltonian path problem.
</details>

<details><summary>4. Why can Dijkstra handle cycles for shortest paths?</summary>

With non-negative weights, a shortest path never wants to repeat a node, and Dijkstra finalises nodes in increasing distance. That order is a topological order of the shortest-path DAG, so it is "DP with an order discovered on the fly".
</details>

<details><summary>5. In Kahn's algorithm, how do you know a graph has a cycle?</summary>

Count popped nodes. If fewer than n were popped, the remaining nodes never reached in-degree 0, which only happens when they sit on or behind a cycle.
</details>

<details><summary>6. When do you prefer Kahn's over memoized DFS in Java?</summary>

When the longest chain can be long (thousands of nodes or more), because recursion depth equals the chain length and Java's default stack overflows. Also when you need cycle detection for free.
</details>

<details><summary>7. In Longest Flight Route, why seed the queue with all in-degree-0 nodes instead of only city 1?</summary>

A city reachable from 1 may also have an incoming edge from a city not reachable from 1. That edge must still be "removed", or the city's in-degree never reaches 0 and it is never processed. The -1 sentinel stops unreachable cities from contributing a route.
</details>

<details><summary>8. What is a topological order for LC 329, and why?</summary>

The cells sorted by value. Every edge goes from a smaller value to a strictly larger one, so processing from largest to smallest means every neighbour you read is already final.
</details>

<details><summary>9. In CSES Investigation, what goes wrong with zero-weight edges?</summary>

Two nodes with the same distance can be joined by an edge, and Dijkstra may pop the later one first. Its ways/min/max would be pushed forward before being complete. Fix: compute distances first, then run Kahn's DP on the explicit shortest-path DAG.
</details>

<details><summary>10. Shortest path on a DAG with negative weights: which algorithm?</summary>

Topological order DP with `min`, O(V + E). It doesn't care about signs because it never relies on "distances only grow". Dijkstra would be wrong, and Bellman-Ford would be correct but O(V·E).
</details>

---

## Interview playbook

- **Name the graph.** "The states are nodes, the transitions are edges. Is it acyclic?" Say *why* it's acyclic (given, strictly increasing values, distances strictly growing).
- **State the meaning sentence** before writing code: "`dp[v]` is the longest path ending at v."
- **Pick the order out loud:** "I'll use Kahn's, because the chain can be 10⁵ long and recursion would overflow the Java stack. It also detects cycles for free."
- **Handle reachability explicitly:** a -1 sentinel for max problems, 0 for counting problems, and say why.
- **Mention the impossible version:** "On a graph with cycles, longest simple path is NP-hard, so the DAG guarantee is what makes this O(V + E)."
- **When the graph has cycles but you need counts or tie-breaks among shortest paths,** run the DP inside Dijkstra with a strict-improvement reset and an equal-distance merge, and mention the positive-weight assumption.
- **Finish with complexity and overflow:** O(V + E), `long` for weighted sums, mod for counts.

---

## The one trap to remember

A node is ready only when **all** of its incoming edges have been processed. Plain BFS order (first time seen) or a `visited` set computes a node too early and misses better paths that arrive later. Use in-degrees (Kahn's), memoization over a true DAG, or Dijkstra's increasing-distance order, and seed Kahn's with every in-degree-0 node, not just the start.

**Next:** [Topic 9: Bitmask DP →](09-bitmask-dp.md)
