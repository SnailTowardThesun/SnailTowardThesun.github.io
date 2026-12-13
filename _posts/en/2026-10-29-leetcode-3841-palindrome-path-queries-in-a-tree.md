---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3841: Palindromic Path Queries in a Tree"
categories: LeetCode
tags: [Hard, Tree, Lowest Common Ancestor, Fenwick Tree, Bit Manipulation, Binary Lifting]
---

> Path queries between two tree nodes can be stitched from "root-to-node prefixes + LCA": reversible prefix operations (XOR, addition/subtraction) cancel out the shared ancestor segment cleanly, assembling any path's answer in O(1) — the essence of tree difference arrays.

## Problem

LeetCode 3841. Palindromic Path Queries in a Tree

Difficulty: **Hard**

You are given an undirected tree with `n` nodes, numbered from `0` to `n - 1`. The tree is represented by a 2D array `edges` of length `n - 1`, where `edges[i] = [ui, vi]` indicates an undirected edge between nodes `ui` and `vi`.

You are also given a string `s` of length `n` consisting of lowercase English letters, where `s[i]` is the character assigned to node `i`.

You are also given a string array `queries`, where each `queries[i]` is of one of the following forms:

- `"update ui c"`: change the character at node `ui` to `c` (i.e. `s[ui] = c`);
- `"query ui vi"`: determine whether the characters on the **unique** path from `ui` to `vi` (inclusive of both endpoints) can be **rearranged** to form a **palindrome**.

Return a boolean array `answer` where `answer[i]` is `true` if the `i`-th `"query"` can be rearranged into a palindrome, and `false` otherwise.

Constraints:

- `1 <= n == s.length <= 5 * 10^4`
- `edges.length == n - 1`, and `edges` represents a valid tree
- `1 <= queries.length <= 5 * 10^4`
- `s` consists of lowercase English letters; `c` is a lowercase English letter

### Examples

```text
Input: n = 3, edges = [[0,1],[1,2]], s = "aac",
       queries = ["query 0 2","update 1 b","query 0 2"]
Output: [true,false]
Explanation: Path 0→1→2 is "aac", which can be rearranged into "aca"; after update 1 b the path becomes "abc", which cannot form a palindrome.
```

```text
Input: n = 4, edges = [[0,1],[0,2],[0,3]], s = "abca",
       queries = ["query 1 2","update 0 b","query 2 3","update 3 a","query 1 3"]
Output: [false,false,true]
Explanation: query 1 2 gives "bac" (false); after update 0 b, query 2 3 gives "cba" (false);
             after update 3 a, query 1 3 gives "bba", which rearranges to "bab" (true).
```

## Approach

Beneath the "tree path + palindrome" phrasing, this problem is a composition of three independent subproblems, each with a classic building block:

| Subproblem | Solution |
| ---- | ---- |
| ① Check if a string can form a palindrome | 26-bit parity mask + `popcount <= 1` |
| ② Compute the mask of any `u→v` path | Root-to-node prefix masks + **LCA** |
| ③ Maintain masks under point `update`s | Euler tour (subtree = contiguous interval) + Fenwick Tree |

Without `update`, ① + ② is a textbook exercise; `update` is what elevates this to Hard. Let's unpack each piece in dependency order, plugging in numbers from Example 1 (chain `0-1-2`, `s = "aac"`).

### Step 1: Palindrome Check ⇔ At Most One Odd-Count Character

A string can be rearranged into a palindrome if and only if **at most one character appears an odd number of times**: a palindrome is symmetric about its center, so every character except at most the center must come in pairs.

- `"aac"`: `'a'` appears 2 times (even), `'c'` appears 1 time (odd) → 1 odd → valid (`"aca"`)
- `"abc"`: `'a'`, `'b'`, `'c'` all odd → 3 odds → invalid

With 26 lowercase letters, 26 bits fit nicely: **bit `i` = 1 iff letter `i` appears an odd number of times**. Call this integer the "parity mask"; the check shrinks to `mask.bit_count() <= 1`.

Choosing **XOR** as the combining operation is crucial: concatenating two strings adds character parities modulo 2 — which is bitwise XOR. It is self-inverse and associative, powering every step that follows.

### Step 2: Prefix Masks — Store Only "Root to Me" at Each Node

Root the tree at node `0` and define `base[x]` as the parity mask of all characters along the path from root to `x` (inclusive):

```python
base[u] = base[parent[u]] ^ (1 << chars[u])   # my mask = parent's mask ^ my char
```

Example 1 (`'a'` = bit 0, `'c'` = bit 2):

| Node | Root→node path | Calculation | `base` value |
| ---- | ------ | ------ | ------ |
| 0 | `"a"` | `0 ^ 0b001` | `0b001` |
| 1 | `"aa"` | `0b001 ^ 0b001` | `0` (two `'a'`s cancel) |
| 2 | `"aac"` | `0 ^ 0b100` | `0b100` |

Computed in DFS preorder so `base[parent[x]]` is always ready when processing `x`.

### Step 3: One-Line LCA Formula for Any Path

We never compute `u→v` directly; we XOR two root-to-node prefixes together:

```text
mask(u→v) = pref[u] ^ pref[v] ^ bit(s[lca])
```

The intuition fits in one sentence: **any node appearing in both `pref[u]` and `pref[v]` cancels out under XOR**. The overlap between `root→u` and `root→v` is precisely `root→lca` (**including `lca` itself**, since `lca` lies on both root paths) — that whole prefix cancels out, leaving the two branches below `lca`. Since `lca` itself belongs to path `u→v`, we XOR its character bit back in once.

Numeric check (`query 0 2`, `lca = 0`):

```text
m = 0b001 ^ 0b100 ^ 0b001 = 0b100   → one 1-bit → true ("aac" → "aca")
```

And `query 1 2` (`lca = 1`): `0 ^ 0b100 ^ 0b001 = 0b101`, two 1-bits → `false` (`"ac"` indeed fails). The formula works seamlessly even when one endpoint is an ancestor of the other, with no special cases.

### Binary Lifting LCA: Finding the LCA in `O(log n)`

Climbing one step at a time degrades to `O(n)` on a chain. Binary lifting relies on the fact that **any jump distance decomposes into powers of 2** (its binary representation), so precomputing "where `2^k` steps up lands" lets us jump in large strides:

- `up[0][x]` = parent of `x` (1 step up);
- `up[k][x] = up[k-1][ up[k-1][x] ]`: two `2^(k-1)` jumps equal one `2^k` jump.

Querying `find(a, b)` has two phases:

1. **Equalize depths**: Assuming `a` is deeper, decompose `depth[a] - depth[b]` in binary and apply `up[k]` for each set bit until `a` and `b` are at the same depth;
2. **Lift together**: If `a == b`, `b` was already an ancestor, so return `a`; otherwise **try `k` from largest down to 0** — jump only when `up[k][a] != up[k][b]` (different ancestors mean the LCA is still strictly higher, so the jump is safe), and skip when equal (it might overshoot). Afterwards, `a` and `b` sit directly below the LCA, so one more step `up[0][a]` returns the answer.

### Step 4: `update` Is Where the Hard Difficulty Lives

Because `pref[x]` covers every node on `root→x`, changing `s[u]` alters the prefix mask of **every node whose ancestor chain contains `u`** — which is exactly **the entire subtree of `u`** (`u`, its children, grandchildren, ...). Every node in that subtree gets XORed by the exact same delta: flipping the old character bit and the new character bit, `delta = bit(old) ^ bit(new)`.

Patching the whole subtree per `update` takes `O(n)` worst case; `5×10^4` updates × `5×10^4` nodes = 2.5 billion ops, timing out immediately.

### Euler Tour: Subtree = Contiguous Interval in Preorder

In a DFS preorder traversal (visit node, then all its children), once DFS enters `u`, it visits every descendant of `u` before ever leaving `u`'s subtree. Hence **subtree `u` always forms a contiguous interval** `[tin[u], tout[u]]` in preorder (`tin` = entry timestamp, `tout = tin + subtree_size - 1`).

In Example 1, preorder is `[0, 1, 2]`: node 1's subtree has 2 nodes, spanning `[tin[1], tout[1]] = [1, 2]`.

So "XOR `delta` onto an entire subtree" becomes "XOR `delta` onto a contiguous array range" — a classic data-structure operation.

### Fenwick Tree: Range XOR / Point Query

Notice we never recompute `pref` from scratch; instead we track the cumulative delta of all updates: `actual_prefix = base[x] ^ (XOR of all deltas covering x)`. `base` is an immutable initial snapshot.

The difference-array trick on a Fenwick Tree works identically for XOR:

- **Update range `[lo, hi]`**: just two point updates — `flip(lo + 1, delta)` and `flip(hi + 2, delta)`;
- **Query point `i`**: take the prefix XOR `tree[1] ^ ... ^ tree[i + 1]`.

Why does this work? Consider the three cases for position `i` relative to `[lo, hi]`:

| Position | Included in prefix | Net effect |
| ---- | ------ | ------ |
| Inside (`lo ≤ i ≤ hi`) | Only `lo` delta | `delta` |
| Left (`i < lo`) | Neither | `0` |
| Right (`i > hi`) | Both `lo` and `hi` deltas | `delta ^ delta = 0` |

Since XOR is self-inverse, marking both endpoints + taking prefix XOR naturally tells whether the range covers `i` an odd number of times.

**Pitfall encountered**: The right endpoint of the difference update is `tout[u] + 2`, not `tout[u] + 1`. The 0-indexed subtree interval `[tin, tout]` shifts to `[tin + 1, tout + 1]` in the 1-indexed Fenwick Tree, and the `+1` for the difference-array right boundary adds another 1, making `tout + 2`. Writing `tout + 1` drops the last node of the subtree — our very first local assertion caught it immediately. Encapsulating all 0-to-1 index shifts inside `_RangeXorBit` exposes only clean 0-based coordinates outside.

### Walkthrough: Full Trace of Example 1

Initially: `base = [0b001, 0, 0b100]`, `tin = [0, 1, 2]`, Fenwick Tree is all zeros.

1. **`query 0 2`**: no deltas yet, `pref = base`. `lca(0, 2) = 0`,
   `m = 0b001 ^ 0b100 ^ 0b001 = 0b100` → one 1-bit → **`true`**
2. **`update 1 b`**: node 1 changes from `'a'` (bit 0) to `'b'` (bit 1), `delta = 0b001 ^ 0b010 = 0b011`, applied to subtree range `[1, 2]`. Logically, prefixes of nodes 1 and 2 now XOR with `0b011`.
3. **`query 0 2`**: node 0 is outside the subtree, so `pref[0]` remains `0b001`; node 2 is inside, so `pref[2] = 0b100 ^ 0b011 = 0b111` (representing `"abc"`: one `'a'`, `'b'`, `'c'` each).
   `m = 0b001 ^ 0b111 ^ 0b001 = 0b111` → three 1-bits → **`false`**

Output `[true, false]`, matching the official example.

### Complexity Analysis

- Time Complexity: `O((n + q) log n)` — `O(n)` for DFS & base prefixes, `O(n log n)` for binary lifting table; each `update` does two `O(log n)` Fenwick point updates, and each `query` does one `O(log n)` LCA plus two `O(log n)` point queries
- Space Complexity: `O(n log n)` (dominated by the binary lifting table); runs in ~0.1s at `n = q = 5×10^4`

## Implementation

Split cleanly into four small classes along "tree geometry → LCA → range structure → mask state", leaving only query parsing and dispatch in `Solution`:

```python
class _EulerTree:
    """Rooted tree at node 0: iterative DFS for parent / depth / preorder Euler tour.

    Uses an explicit stack instead of recursion — a 5e4-node chain would hit Python's recursion limit.
    Preorder guarantees parents precede children and subtree u forms a contiguous range; see subtree_range().
    """

    def __init__(self, n: int, edges: list[list[int]]) -> None:
        adj = [[] for _ in range(n)]
        for u, v in edges:
            adj[u].append(v)
            adj[v].append(u)

        self.parent = [0] * n  # parent[0] = 0: root points to itself so binary lifting stops safely at root
        self.depth = [0] * n
        self.tin = [0] * n  # Preorder entry timestamp
        order: list[int] = []
        visited = [False] * n
        visited[0] = True
        stack = [0]
        while stack:
            u = stack.pop()
            order.append(u)
            for w in adj[u]:
                if not visited[w]:
                    visited[w] = True
                    self.parent[w] = u
                    self.depth[w] = self.depth[u] + 1
                    stack.append(w)

        self._order = order
        for i, u in enumerate(order):
            self.tin[u] = i
        size = [1] * n
        for u in reversed(order):  # Reverse preorder accumulates subtree sizes bottom-up
            if u:  # Root 0 points to itself; skip to avoid adding root's size to itself
                size[self.parent[u]] += size[u]
        self._tout = [self.tin[u] + size[u] - 1 for u in range(n)]

    def subtree_range(self, u: int) -> tuple[int, int]:
        """Contiguous preorder interval of subtree u (0-indexed, inclusive)."""
        return self.tin[u], self._tout[u]

    def prefix_masks(self, chars: list[int]) -> list[int]:
        """base[x] = parity bitmask of root→x (inclusive); bit i = 1 iff char i occurs oddly."""
        base = [0] * len(chars)
        for u in self._order:  # Preorder ensures base[parent[u]] is ready; root's parent is itself (starts from 0)
            base[u] = base[self.parent[u]] ^ (1 << chars[u])
        return base


class _BinaryLiftingLCA:
    """Binary lifting LCA: up[k][x] = 2^k-th ancestor of x; O(n log n) build, O(log n) query."""

    def __init__(self, parent: list[int], depth: list[int]) -> None:
        n = len(parent)
        self._depth = depth
        self._log = max(1, n.bit_length())  # Max depth diff <= n - 1 < 2^log, sufficient for any jump
        self._up = [parent[:]] + [[0] * n for _ in range(self._log - 1)]
        for k in range(1, self._log):
            prev, cur = self._up[k - 1], self._up[k]
            for v in range(n):
                cur[v] = prev[prev[v]]

    def find(self, a: int, b: int) -> int:
        depth, up, log = self._depth, self._up, self._log
        if depth[a] < depth[b]:
            a, b = b, a
        for k in range(log):  # Lift a up to the same depth as b
            if (depth[a] - depth[b]) >> k & 1:
                a = up[k][a]
        if a == b:  # b was already an ancestor of a
            return a
        for k in range(log - 1, -1, -1):  # Descend from largest stride until both sit directly below LCA
            if up[k][a] != up[k][b]:
                a, b = up[k][a], up[k][b]
        return up[0][a]


class _RangeXorBit:
    """Fenwick Tree exposing 0-indexed range-XOR / point-query; point value = XOR of covering deltas."""

    def __init__(self, n: int) -> None:
        self._n = n
        self._tree = [0] * (n + 1)  # 1-indexed internally

    def range_xor(self, lo: int, hi: int, v: int) -> None:
        """XOR v onto [lo, hi] (0-indexed, inclusive) via two difference point updates."""
        self._flip(lo + 1, v)
        self._flip(hi + 2, v)  # Difference right end; _flip naturally no-ops if hi + 2 > n

    def point_xor(self, i: int) -> int:
        """Cumulative XOR delta at 0-indexed position i."""
        tree, r = self._tree, 0
        i += 1
        while i:
            r ^= tree[i]
            i -= i & -i
        return r

    def _flip(self, i: int, v: int) -> None:
        tree, n = self._tree, self._n
        while i <= n:
            tree[i] ^= v
            i += i & -i


class _RootPathMasks:
    """Maintains root→node character parity bitmasks with point character updates.

    Changing s[u] flips two bits across u's entire subtree; since subtrees are contiguous
    intervals in preorder, current values are base (initial snapshot) ^ _RangeXorBit (cumulative deltas),
    avoiding per-node subtree rebuilds.
    """

    def __init__(self, tree: _EulerTree, chars: list[int]) -> None:
        self._tree = tree
        self._chars = chars  # Current char (0-25) per node, mutated in place on update
        self._base = tree.prefix_masks(chars)
        self._bit = _RangeXorBit(len(chars))

    def update(self, u: int, c: int) -> None:
        """Set s[u] to char c (0-25): XOR subtree interval by (old_bit ^ new_bit)."""
        if self._chars[u] != c:
            delta = (1 << self._chars[u]) ^ (1 << c)
            self._bit.range_xor(*self._tree.subtree_range(u), delta)
            self._chars[u] = c

    def path_mask(self, u: int, v: int, w: int) -> int:
        """Parity bitmask on path u→v (inclusive), where w = lca(u, v).

        pref[u] ^ pref[v] cancels the shared root→w prefix (including w), so add w's bit back once.
        """
        return self.prefix(u) ^ self.prefix(v) ^ (1 << self._chars[w])

    def prefix(self, x: int) -> int:
        """Current root→x bitmask including all updates."""
        return self._base[x] ^ self._bit.point_xor(self._tree.tin[x])


class Solution:
    def palindromePath(self, n: int, edges: list[list[int]], s: str, queries: list[str]) -> list[bool]:
        tree = _EulerTree(n, edges)
        lca = _BinaryLiftingLCA(tree.parent, tree.depth)
        masks = _RootPathMasks(tree, [ord(c) - 97 for c in s])

        ans = []
        for ops in queries:
            op, a, b = ops.split()
            if op == "update":  # "update u c": point character update
                masks.update(int(a), ord(b) - 97)
            else:  # "query u v": popcount <= 1 iff path characters can form a palindrome
                u, v = int(a), int(b)
                ans.append(masks.path_mask(u, v, lca.find(u, v)).bit_count() <= 1)
        return ans
```

### Code Walkthrough

- `_EulerTree`: one iterative DFS computes `parent`, `depth`, and `tin`; subtree sizes are accumulated in reverse preorder (children finish first and add their sizes to their parents). An explicit stack prevents hitting CPython's 1000-frame recursion limit on a 5×10^4 chain;
- `_BinaryLiftingLCA`: setting `parent[0] = 0` makes the root its own ancestor so binary lifting stops cleanly at the root with no out-of-bounds checks; `log = n.bit_length()` ensures `n - 1 < 2^log`, covering any depth difference;
- `_RangeXorBit`: 0-indexed externally, 1-indexed internally — index shifts like `tout + 2` are isolated inside `range_xor` so callers can never get them off by one;
- `_RootPathMasks`: the core state manager. `update` checks whether the character actually changed (no-op updates are valid inputs and skipped); `prefix = base ^ delta` reads and writes using the same `tin` coordinate space;
- `Solution`: parses and dispatches via `op, a, b = ops.split()` — both operations have three whitespace-separated fields, allowing uniform unpacking.

## Test Cases

Covers official examples, single-node trees, self-queries (`u == v`), no-op updates, updates that flip results, and bidirectional query equivalence; expected values on the mixed tree were verified against an independent brute-force BFS reference:

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.palindromePath(3, [[0, 1], [1, 2]], "aac", ["query 0 2", "update 1 b", "query 0 2"]) == [
        True,
        False,
    ]  # Example 1: updating node 1 turns "aac" -> "abc", flipping True to False
    assert solution.palindromePath(
        4, [[0, 1], [0, 2], [0, 3]], "abca", ["query 1 2", "update 0 b", "query 2 3", "update 3 a", "query 1 3"]
    ) == [False, False, True]  # Example 2: includes a no-op update to the same character
    # Edge cases: single-node tree (empty edges) and self-query
    assert solution.palindromePath(1, [], "a", ["query 0 0", "update 0 b", "query 0 0"]) == [
        True,
        True,
    ]  # When u == v, path has 1 character, always palindromic
    # Chain tree: paths of varying lengths and post-update changes
    assert solution.palindromePath(
        5, [[0, 1], [1, 2], [2, 3], [3, 4]], "abcba", ["query 0 4", "query 0 3", "query 1 2", "update 4 c", "query 0 4"]
    ) == [True, False, False, True]
    # Edge case: no-op update leaves result intact; real update flips True to False
    assert solution.palindromePath(
        2, [[0, 1]], "aa", ["query 0 1", "update 0 a", "query 0 1", "update 1 b", "query 0 1"]
    ) == [True, True, False]
    # Star tree + all identical chars: any pair is valid
    assert solution.palindromePath(4, [[0, 1], [0, 2], [0, 3]], "aaaa", ["query 1 2", "query 0 3", "query 3 1"]) == [
        True,
        True,
        True,
    ]
    # Mixed 12-node tree: updates flipping False->True & True->False, symmetric queries ("2 5" vs "5 2")
    # Expected values verified by an independent BFS brute-force reference
    assert solution.palindromePath(
        12,
        [[0, 1], [0, 2], [1, 3], [1, 4], [2, 5], [2, 6], [3, 7], [4, 8], [6, 9], [9, 10], [9, 11]],
        "qcdbbefaaghi",
        [
            "query 7 8",
            "query 0 4",
            "query 10 11",
            "update 1 q",
            "query 0 4",
            "query 2 5",
            "query 5 2",
            "update 8 b",
            "query 7 8",
            "query 0 11",
        ],
    ) == [True, False, False, True, False, False, False, False]
```

## Summary

- "Can rearrange into a palindrome" is equivalent to "at most 1 odd-frequency character", reducing the check to a 26-bit XOR mask and `bit_count()`; any path mask stitches together in one line via "prefix XOR + LCA patch" — LCA bridges arbitrary tree paths to precomputed root prefixes;
- The essence of `update` is "point change → subtree range flip": Euler tour turns every subtree into a contiguous interval, and a Fenwick Tree executes each range flip with two `O(log n)` point updates without recomputing any prefixes;
- Difference-array indexing (`+1` for right endpoint plus 0-to-1 shift) is the easiest off-by-one trap in these problems; encapsulating index conversion inside the data structure keeps callers bug-free.
