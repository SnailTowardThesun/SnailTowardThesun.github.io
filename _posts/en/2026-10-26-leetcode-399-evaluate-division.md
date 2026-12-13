---
lang: en
author: SnailTowardThesun
title: "LeetCode No.399: Evaluate Division"
categories: LeetCode
tags: [Medium, Union Find, Graph, Hash Table]
---

> In foreign-exchange markets, quoting only USD/EUR and EUR/JPY lets you compute USD/JPY by multiplying along the chain—known as a cross rate. This problem is that exact abstraction: equations are exchange quotes, and queries convert between any two currencies.

## Problem

LeetCode 399. Evaluate Division

Difficulty: **Medium**

You are given an array of variable pairs `equations` and an array of real numbers `values`, where `equations[i] = [Ai, Bi]` and `values[i]` represent the equation `Ai / Bi = values[i]`. Each `Ai` or `Bi` is a string that represents a single variable.

You are also given some `queries`, where `queries[j] = [Cj, Dj]` represents the `j`-th query where you must find the answer for `Cj / Dj = ?`.

Return **the answers to all queries**. If a single answer cannot be determined, return `-1.0`. If a string appears in a query that did not appear in the given equations, return `-1.0` for that query as well.

**Note**: The input is always valid. You may assume that evaluating the queries will not result in division by zero and that there is no contradiction. Variables not in the list of equations are undefined, so their answers cannot be determined.

Constraints:

- `1 <= equations.length <= 20`
- `equations[i].length == 2`, `1 <= Ai.length, Bi.length <= 5`
- `values.length == equations.length`, `0.0 < values[i] <= 20.0`
- `1 <= queries.length <= 20`
- `queries[i].length == 2`, `1 <= Cj.length, Dj.length <= 5`
- `Ai, Bi, Cj, Dj` consist of lowercase English letters and digits

### Examples

```
Input: equations = [["a","b"],["b","c"]], values = [2.0,3.0],
       queries = [["a","c"],["b","a"],["a","e"],["a","a"],["x","x"]]
Output: [6.00000,0.50000,-1.00000,1.00000,-1.00000]
Explanation: Given: a / b = 2.0, b / c = 3.0
             Queries: a / c = ?, b / a = ?, a / e = ?, a / a = ?, x / x = ?
             Results: [6.0, 0.5, -1.0, 1.0, -1.0]; x is undefined => -1.0

Input: equations = [["a","b"],["b","c"],["bc","cd"]], values = [1.5,2.5,5.0],
       queries = [["a","c"],["c","b"],["bc","cd"],["cd","bc"]]
Output: [3.75000,0.40000,5.00000,0.20000]

Input: equations = [["a","b"]], values = [0.5],
       queries = [["a","b"],["b","a"],["a","c"],["x","x"]]
Output: [0.50000,2.00000,-1.00000,-1.00000]
```

## Approach

Treat each equation `a / b = v` as a weighted directed edge: `a -> b` with weight `v`, and `b -> a` with weight `1 / v`. Querying `c / d` amounts to taking the product of weights along a path from `c` to `d`; if they are disconnected or either variable never appeared, the answer is `-1`.

Either of two routes works: build a weighted adjacency list and run BFS/DFS per query to multiply edge weights, or continue along the Union Find line from No.200 -> No.1254 -> No.130. Here there is a key hurdle—**standard Union Find only answers "are they connected?", whereas this problem also asks "what is the ratio?"**. Connectivity alone only tells you whether to output `-1`, while the `parent` array has nowhere to store the actual ratio `c / d`. Thus, the Union Find needs **weights**.

### String Variables -> Integer Indices

Union Find operates on integer indices, while variables are strings like `"a"` and `"bc"`. Scan `equations` once to assign an incrementing ID to each newly seen variable in a dictionary; only after scanning do we know the total node count (at most 40) to construct the Union Find. During queries, if either variable is absent from the dictionary, return `-1` immediately—handling undefined cases like `a / e` and `x / x`.

### The Weighted Union Find Invariant

Attach a weight to each node with a rock-solid definition from which all three formulas follow:

> `weight[x] = value of x / value of parent[x]`, and `weight` of a root is always `1`.

Half of all bugs come from accidentally flipping this to `parent / x` midway through—write this comment at the top of the class before coding.

### `find`: Multiplying Weights Along Path Compression

Suppose `x`'s parent is `p`. Recursively call `find(p)` first; upon return, `p` is already attached directly under the root `r` with `weight[p] = p / r`. Therefore `x / r = (x / p) · (p / r)`, meaning `weight[x] *= weight[p]`, and only then update `parent[x]` to `r`. The key pattern is **save old parent -> recurse -> update weight and parent pointer**: you must cache the old parent `p` first and multiply weights only after `find(p)` returns; after that, updating `weight[x]` and `parent[x]` can happen in either order.

### `union`: Deriving the Ratio Between Two Roots from `a / b = v`

First compute `ra = find(a)` and `rb = find(b)`, so `weight[a] = a / ra` and `weight[b] = b / rb`. Always attach `ra` under `rb`, which requires setting `weight[ra] = ra / rb`:

```
ra = a / weight[a],  rb = b / weight[b]
ra / rb = (a / b) · weight[b] / weight[a] = v · weight[b] / weight[a]
```

With at most 40 nodes, path compression alone is plenty—we skip union by rank, which also avoids needing a reciprocal branch when attaching in the reverse direction.

### Queries

Proceed only if both variables exist in the dictionary. Call `find` on both; if their roots differ, return `-1`. Otherwise they share root `r`, and `c / d = (c / r) / (d / r) = weight[c] / weight[d]`. Queries like `a / a` naturally evaluate to `1.0` with no special case needed.

Tracing Example 1 by hand: `a/b = 2`, `b/c = 3`. After two `union` calls, the chain is `a -> b -> c` with `weight` values `2, 3, 1`. Querying `a/c`: `find(a)` compresses the path, setting `weight[a] = 2 × 3 = 6` and attaching `a` directly to `c`; same root, answer `6 / 1 = 6`. Querying `b/a`: `weight[b] = 3`, `weight[a] = 6`, answer `0.5`. For `a/e` and `x/x`, `e` and `x` are missing from the dictionary -> `-1`; `a/a` gives `6 / 6 = 1`. All five outputs match.

### Complexity Analysis

Let `V` be the number of variables (`<= 40`), `E` the number of equations, and `Q` the number of queries. Because this implementation uses path compression without union by rank or size, the inverse Ackermann bound for both combined does not directly apply. Taking worst-case `O(V)` per `find`, a conservative total time bound is `O((E + Q) · V)`, though path compression amortizes repeated queries in practice. Arrays, the ID dictionary, and the recursion stack use `O(V)` space.

## Implementation

The Python and C++ weighted Union Find implementations correspond line for line (`union` is a reserved keyword in C++, so the merge method is named `unit`). Switch tabs to view either:

<div class="lang-tabs">
  <input type="radio" id="lt399-cpp" name="lt399" checked>
  <input type="radio" id="lt399-py" name="lt399">
  <div class="lang-tab-nav">
    <label for="lt399-cpp">C++</label>
    <label for="lt399-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class UnionFind {
   public:
    vector<int> parent;
    vector<double> weight;

    UnionFind(int n) {
        for (int i = 0; i < n; i++) {
            parent.emplace_back(i);
            weight.emplace_back(1.0);
        }
    }

    int find(int x) {
        if (parent[x] != x) {
            int p = parent[x];
            int root = find(p);

            parent[x] = root;
            weight[x] = weight[x] * weight[p];
        }
        return parent[x];
    }

    void unit(int x, int y, double v) {
        int root_x = find(x);
        int root_y = find(y);
        if (root_x == root_y) {
            return;
        }

        parent[root_x] = root_y;
        weight[root_x] = v * weight[y] / weight[x];
    }
};
class Solution {
   public:
    vector<double> calcEquation(vector<vector<string>>& equations, vector<double>& values,
                                vector<vector<string>>& queries) {
        vector<double> ret;

        map<string, int> container;
        for (auto i : equations) {
            for (auto j : i) {
                if (container.count(j) == 0) {
                    container[j] = container.size();
                }
            }
        }

        UnionFind uf(container.size());
        for (auto i = 0; i < equations.size(); i++) {
            auto x = equations[i][0];
            auto y = equations[i][1];
            auto v = values[i];
            uf.unit(container[x], container[y], v);
        }

        for (auto i = 0; i < queries.size(); i++) {
            auto c = queries[i][0];
            auto d = queries[i][1];
            if (container.count(c) == 0 || container.count(d) == 0) {
                ret.emplace_back(-1.0);
            } else if (uf.find(container[c]) != uf.find(container[d])) {
                ret.emplace_back(-1.0);
            } else {
                ret.emplace_back(uf.weight[container[c]] / uf.weight[container[d]]);
            }
        }

        return ret;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.weight = [1.0] * n

    def find(self, x):
        if self.parent[x] != x:
            p = self.parent[x]
            root = self.find(p)
            self.weight[x] *= self.weight[p]
            self.parent[x] = root
        return self.parent[x]

    def union(self, x, y, v):
        root_x, root_y = self.find(x), self.find(y)
        if root_x == root_y:
            return

        self.parent[root_x] = root_y
        self.weight[root_x] = v * self.weight[y] / self.weight[x]


class Solution:
    def calcEquation(self, equations: list[list[str]], values: list[float], queries: list[list[str]]) -> list[float]:
        ids = {}
        for a, b in equations:
            for s in (a, b):
                if s not in ids:
                    ids[s] = len(ids)

        uf = UnionFind(len(ids))
        for (a, b), v in zip(equations, values, strict=True):
            uf.union(ids[a], ids[b], v)

        res = []
        for c, d in queries:
            if c not in ids or d not in ids:
                res.append(-1.0)
            elif uf.find(ids[c]) != uf.find(ids[d]):
                res.append(-1.0)
            else:
                res.append(uf.weight[ids[c]] / uf.weight[ids[d]])

        return res
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **The four-step ordering in `find` is the easiest place to make a subtle mistake**. During implementation, `self.weight[x] *= self.weight[p]` was once placed **before** the recursive `find(p)`: at that moment `weight[p]` is still the ratio of `p` relative to its own parent rather than relative to the root, so `weight[x]` only accumulates up to its grandparent even though `parent[x]` gets pointed straight to the root. The sneaky part is that Example 1 still passes—the chain `a -> b -> c` is only two hops long, so `p`'s parent happens to already be the root and `weight[p]` happens to be final. Only on a longer chain test like `a/b = 2, b/c = 3, c/d = 4` querying `a/d` (producing `6` instead of `24`) does the bug surface. **A wrong ordering passes at depth 2 by coincidence and fails only at depth 3**, so tests must include chains of at least three hops;
- **`union` uses the nodes' own weights**: the formula is `v * weight[y] / weight[x]`, not `weight[root_x]` or `weight[root_y]`—roots always have weight `1`, which would wipe out the derivation. The preceding two `find` calls have the exact side effect of updating `weight[x]` and `weight[y]` relative to their respective roots so the formula holds;
- **Translate strings to indices consistently everywhere**: another real bug hit during development was writing `uf.find(c)` in the query `elif` branch—passing a string straight into `find` caused `self.parent["a"]` to raise `TypeError`—while the very next `else` branch used `ids[c]`. Adjacent lines where one translates and the other forgets are a classic pitfall in "external string + internal index" code;
- **During queries, `find` must run before reading `weight`**: the two `find` calls in `elif` compress both `c` and `d` onto the shared root and refresh their weights, ensuring the `else` branch reads weights relative to the **same** root. Skipping `find` would divide ratios relative to stale parents, yielding nonsense;
- **Dropping union by rank**: with only a few dozen nodes, path compression alone suffices; keeping `rank` would require a second reciprocal formula for reverse attachment—adding a branch and another place for bugs with zero practical gain;
- **Two C++-specific details**: naming the merge method `unit` because `union` is a C++ keyword, and updating `parent[x] = root` before `weight[x] = weight[x] * weight[p]` in `find`, which is equivalent to Python's multiply-then-reparent order—changing `parent` does not touch `weight`, and `weight[p]` is already final once the recursion returns. That is the payoff of caching the old parent `p` first: once `p` is saved, the remaining two updates can happen in either order.

## Test Cases

```python
import math


def assert_close(actual: list[float], expected: list[float]) -> None:
    """Element-wise float comparison (LeetCode judge allows 1e-5 tolerance)."""
    assert len(actual) == len(expected), f"Length mismatch: {actual} vs {expected}"
    for i, (a, e) in enumerate(zip(actual, expected, strict=True)):
        assert math.isclose(a, e, rel_tol=1e-9, abs_tol=1e-5), f"Index {i}: {a} != {e}"


def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert_close(
        solution.calcEquation(
            [["a", "b"], ["b", "c"]],
            [2.0, 3.0],
            [["a", "c"], ["b", "a"], ["a", "e"], ["a", "a"], ["x", "x"]],
        ),
        [6.0, 0.5, -1.0, 1.0, -1.0],
    )
    assert_close(
        solution.calcEquation(
            [["a", "b"], ["b", "c"], ["bc", "cd"]],
            [1.5, 2.5, 5.0],
            [["a", "c"], ["c", "b"], ["bc", "cd"], ["cd", "bc"]],
        ),
        [3.75, 0.4, 5.0, 0.2],
    )
    assert_close(
        solution.calcEquation(
            [["a", "b"]],
            [0.5],
            [["a", "b"], ["b", "a"], ["a", "c"], ["x", "x"]],
        ),
        [0.5, 2.0, -1.0, -1.0],
    )

    # ---- Query matches a given equation directly or its reciprocal ----
    assert_close(solution.calcEquation([["a", "b"]], [4.0], [["a", "b"], ["b", "a"]]), [4.0, 0.25])

    # ---- Self-division: 1.0 for known variables, -1.0 for unknown variables ----
    assert_close(solution.calcEquation([["a", "b"]], [2.0], [["a", "a"], ["b", "b"], ["z", "z"]]), [1.0, 1.0, -1.0])

    # ---- One known variable, one unknown variable -> -1 ----
    assert_close(solution.calcEquation([["a", "b"]], [2.0], [["a", "q"], ["q", "b"]]), [-1.0, -1.0])

    # ---- Long-chain propagation: a/b=2, b/c=3, c/d=4 ----
    eq = [["a", "b"], ["b", "c"], ["c", "d"]]
    vals = [2.0, 3.0, 4.0]
    assert_close(
        solution.calcEquation(eq, vals, [["a", "d"], ["d", "a"], ["b", "d"], ["a", "c"]]),
        [24.0, 1 / 24, 12.0, 6.0],
    )

    # ---- Two disconnected components: solvable within each, -1 across them ----
    eq = [["a", "b"], ["x", "y"]]
    vals = [2.0, 4.0]
    assert_close(
        solution.calcEquation(eq, vals, [["a", "b"], ["x", "y"], ["y", "x"], ["a", "x"], ["b", "y"]]),
        [2.0, 4.0, 0.25, -1.0, -1.0],
    )

    # ---- Two components bridged by a later equation (order must not affect results) ----
    eq = [["a", "b"], ["c", "d"], ["b", "c"]]
    vals = [2.0, 5.0, 3.0]
    assert_close(solution.calcEquation(eq, vals, [["a", "d"], ["d", "a"]]), [30.0, 1 / 30])

    # ---- Equations forming a consistent cycle: a/b=2, b/c=3, c/a=1/6 ----
    eq = [["a", "b"], ["b", "c"], ["c", "a"]]
    vals = [2.0, 3.0, 1 / 6]
    assert_close(solution.calcEquation(eq, vals, [["a", "c"], ["c", "a"], ["b", "a"]]), [6.0, 1 / 6, 0.5])

    # ---- Star topology: multiple variables share numerator a; leaves must convert via root ----
    eq = [["a", "b"], ["a", "c"], ["a", "d"]]
    vals = [2.0, 4.0, 8.0]
    assert_close(solution.calcEquation(eq, vals, [["b", "c"], ["c", "d"], ["d", "b"]]), [2.0, 2.0, 0.25])

    # ---- Fractional and boundary values: 0.5 and 20.0 ----
    eq = [["p", "q"], ["q", "r"]]
    vals = [0.5, 20.0]
    assert_close(solution.calcEquation(eq, vals, [["p", "r"], ["r", "p"]]), [10.0, 0.1])

    # ---- Multi-character alphanumeric variable names ----
    eq = [["x1", "x2"], ["x2", "x3"]]
    vals = [3.0, 3.0]
    assert_close(solution.calcEquation(eq, vals, [["x1", "x3"], ["x3", "x1"], ["x1", "y1"]]), [9.0, 1 / 9, -1.0])
```

Floating-point outputs are compared with `math.isclose` at `1e-5` tolerance, matching the judge. "Long-chain propagation" specifically catches `find` ordering bugs that only trigger at three or more hops; "two disconnected components" verifies returning `-1` when roots differ; "bridged components" checks that merging two existing trees via a later equation uses refreshed weights rather than initial `1`s; "cycle" confirms redundant consistent equations are safely ignored by the same-root check; and "star topology" verifies converting between two leaves through their common root.

On the C++ side (`cplusplus/top150/graph/top150_399.cpp`), Google Test (`TEST(TOP150, 399)`) reproduces all three official examples using `EXPECT_NEAR` with `1e-5` tolerance, mirroring `assert_close` above.

## Summary

- The entire secret of weighted Union Find is a single invariant: `weight[x] = x / parent[x]` with root weight fixed at `1`—all three formulas (`find` multiplication, `union`'s `v · weight[b] / weight[a]`, and query's `weight[c] / weight[d]`) derive directly from it without memorization;
- `find` must cache the old parent and recurse on it before multiplying weights; multiplying early can produce wrong ratios on chains of depth `>= 3`, so passing short examples is not enough—always test a chain of three or more hops;
- Related to No.200 / No.1254 / No.130: those problems use Union Find purely as a boolean connectivity check, whereas this problem adds a numeric weight dimension to compute ratios—the canonical pattern for upgrading Union Find from boolean to weighted.
