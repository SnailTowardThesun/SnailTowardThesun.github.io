---
lang: en
author: SnailTowardThesun
title: "Algorithms Series: Union-Find — Compressing Connectivity into a Shallow Tree"
categories: Algorithms
permalink: /%E7%AE%97%E6%B3%95%E7%B3%BB%E5%88%97/2026/10/25/algorithm-union-find.html
tags: [Data Structures, Union Find, Python]
---

> Union-Find maintains an equivalence relation: once two elements are merged, they share the same representative. Path compression and union by rank keep this relation tree nearly flat at all times.

# Algorithms Series: Union-Find — Compressing Connectivity into a Shallow Tree

## Why Union-Find Is Needed

Suppose there are 6 isolated vertices at the start:

```text
0  1  2  3  4  5
```

Then edges are added one by one:

```text
0-1, 1-2, 3-4
```

What we care about is not the full structure of the graph, but a few small dynamic queries:

- Are `0` and `2` connected?
- Does a newly added edge connect two previously independent components, or is it a redundant edge within the same component?

Running a fresh DFS/BFS for every new edge is too expensive. Union-Find turns these queries into two nearly constant-time operations:

- **`find`**: locate the representative of the set containing an element;
- **`union`**: merge two sets into a single tree.

It excels in scenarios where edges arrive incrementally and connectivity is queried on the fly—such as dynamic connectivity, Kruskal's minimum spanning tree algorithm, merging accounts, or merging connected regions in images.

## Core Idea

Union-Find represents a collection of disjoint sets as a forest:

- Each set is a tree;
- The root of the tree is the set's representative;
- `parent[x]` denotes the parent of `x`;
- If `find(x) == find(y)`, the two elements belong to the same set.

Initially, every element's parent points to itself, meaning each element forms its own singleton set:

```text
parent = [0, 1, 2, 3, 4, 5]
```

After merging `0` and `1`, we can set `parent[1] = 0` (arrows point from child to parent):

```text
1 -> 0
2
3
4
5
```

Now `find(1)` follows the parent pointer up to `0`, so `0` and `1` share the same representative—they are connected.

### Optimization 1: Path Compression

If every lookup has to climb all the way from a leaf to the root, a tree can degenerate into a linked list. Path compression solves this by attaching every node along the lookup path directly beneath the root once the root is found.

For example, if the original path is:

```text
0 -> 1 -> 2 -> 3
```

After running `find(0)`, it becomes:

```text
0 -> 3
1 -> 3
2 -> 3
```

The tree height is flattened dramatically, making subsequent queries faster and faster. The implementation below does this recursively: `find` walks up parent pointers to the root, and on the way back attaches each visited node directly to the root—completing both lookup and compression in a single recursive pass.

### Optimization 2: Union by Rank

When merging two trees, instead of attaching them arbitrarily, we store a "rank" at each root—essentially an upper bound on the tree's height—and always attach the shallower tree under the taller one:

```text
shorter root  ──>  taller root
```

- Different ranks: attach the shorter tree under the taller one; the overall height stays unchanged.
- Equal ranks: attach either side to the other; the resulting height increases by 1, so the new root's rank increases by 1.

Ranks only ever increase and are only meaningful at current roots. This slows tree growth considerably. Either path compression or union by rank alone already helps significantly; combined, the amortized time per operation approaches the inverse Ackermann function `α(n)`, which is effectively constant for all practical input sizes.

## Python Implementation

Below is the `UnionFind` implementation from the repository. It exposes only the two core methods `find` and `union`, with elements fixed to `0 .. size-1`—ideal for contiguous integer IDs such as vertex indices or array positions. Connectivity is checked simply by comparing the results of two `find` calls.

```python
"""Generic Disjoint Set Union (Union-Find) implementation."""

from __future__ import annotations


class UnionFind:
    """Union-Find with path compression and union by rank."""

    def __init__(self, size: int) -> None:
        self._parent = list(range(size))
        self._rank = [0] * size

    def find(self, x: int) -> int:
        if self._parent[x] != x:
            self._parent[x] = self.find(self._parent[x])
        return self._parent[x]

    def union(self, x: int, y: int) -> None:
        root_x, root_y = self.find(x), self.find(y)
        if root_x == root_y:
            return

        # Union by rank: compare the ranks of both roots; _rank[y] is meaningless if y is not a root.
        if self._rank[root_x] > self._rank[root_y]:
            self._parent[root_y] = root_x
        elif self._rank[root_x] < self._rank[root_y]:
            self._parent[root_x] = root_y
        else:
            self._parent[root_y] = root_x
            self._rank[root_x] += 1
```

## Walkthrough of Key Details

### `find` as a Single Recursive Backtrack

```python
if self._parent[x] != x:
    self._parent[x] = self.find(self._parent[x])
return self._parent[x]
```

- The base case is `parent[x] == x`: `x` itself is the root;
- The recursive call returns the root of the set, and as recursion unwinds it updates `parent[x]` to point straight to that root, achieving lookup and path compression in one pass;
- Union by rank guarantees tree height never exceeds `O(log n)`, so recursion depth remains completely safe and nowhere near Python's default recursion limit.

### `union` Deduplicates First, Then Attaches by Rank

If both elements already share the same root, they are already in the same set—`return` immediately without touching any state.

When attaching, we compare **the ranks of the two roots**. This is the most common place to slip up: you must read `_rank[root_y]`, not `_rank[y]`—`y` may be an ordinary non-root member whose stored rank is stale. Getting this wrong won't break connectivity (both roots still get linked), but it breaks the height balance guarantee and degrades amortized complexity.

- A smaller-rank root attaches under a larger-rank root without changing tree height;
- When ranks tie, either side can be attached, and the new root's rank is incremented by 1.

Note that `_rank` is only valid on root nodes. Once a root is attached beneath another tree, its old rank becomes stale history and will never be read again, so there is no need to clear it.

### Connectivity Query Means Comparing Representatives

There is no separate `connected` method: `uf.find(x) == uf.find(y)` directly answers connectivity. Derived information such as component count or group partitioning can also be computed externally using `find` whenever needed, without cluttering the Union-Find structure itself.

## Usage Example

```python
from top150.graph.union_find import UnionFind


uf = UnionFind(6)

uf.union(0, 1)
uf.union(1, 2)
uf.union(3, 4)

print(uf.find(0) == uf.find(2))  # True
print(uf.find(1) == uf.find(4))  # False

# To group elements, aggregate externally using find:
groups: dict[int, list[int]] = {}
for x in range(6):
    groups.setdefault(uf.find(x), []).append(x)
print(sorted(groups.values()))  # [[0, 1, 2], [3, 4], [5]]
```

Three edges partition the 6 elements into 3 components: `{0, 1, 2}`, `{3, 4}`, and `{5}`. If we then execute:

```python
uf.union(2, 0)
```

`2` and `0` are already connected with the same root, so `union` returns immediately and the structure remains unchanged.

## Test Design

Tests focus on the public `find` / `union` interface, targeting common edge cases and pitfalls:

```python
from top150.graph.union_find import UnionFind


def test_union_and_connectivity() -> None:
    uf = UnionFind(6)

    uf.union(0, 1)
    uf.union(1, 2)
    uf.union(3, 4)

    # Connectivity = both elements share the same representative.
    assert uf.find(0) == uf.find(2)
    assert uf.find(1) != uf.find(4)
    assert uf.find(5) != uf.find(0)


def test_repeated_union_is_noop() -> None:
    uf = UnionFind(6)

    uf.union(0, 1)
    uf.union(1, 2)
    root = uf.find(0)

    uf.union(2, 0)  # Already connected: union is a no-op
    uf.union(1, 1)  # Self-union: also a no-op

    assert uf.find(2) == root
    assert uf.find(0) == uf.find(1) == uf.find(2)


def test_groups_by_pattern() -> None:
    size = 200
    uf = UnionFind(size)

    # Merge every 4 consecutive elements into one group, yielding 50 components of size 4.
    for i in range(0, size, 4):
        uf.union(i, i + 1)
        uf.union(i + 1, i + 2)
        uf.union(i + 2, i + 3)

    groups: dict[int, list[int]] = {}
    for x in range(size):
        groups.setdefault(uf.find(x), []).append(x)

    assert len(groups) == 50
    assert all(len(members) == 4 for members in groups.values())
```

These assertions verify:

- Connectivity is defined by sharing the same representative, independent of which node becomes root;
- Redundant unions and self-unions are no-ops and never corrupt existing structure;
- Merging two existing components unifies their representatives;
- Larger-scale grouping verifies every `union` takes effect properly and matches the expected partition.

## Complexity & Scope Boundaries

Let `n` be the number of elements and `m` be the number of operations:

- Initialization: `O(n)` time, `O(n)` space;
- `find`, `union`: amortized `O(α(n))`;
- Processing `m` unions or queries: `O(m α(n))`.

This implementation intentionally keeps three design boundaries:

1. Elements must be contiguous non-negative integers `0 .. size-1`. There is no built-in hash map or bounds checking—out-of-range indices raise `IndexError` or produce wrong results—keeping memory usage lower and lookups faster for vertex IDs and array indices.
2. Only connectivity itself is maintained. Derived metrics such as component count, set size, or groupings are computed externally via `find` when needed rather than added to the hot path.
3. `find` is recursive. Union by rank bounds tree height to `O(log n)`, keeping depth safe; for extreme scales or an iterative alternative, a two-pass iterative loop can be swapped in.

If your elements are strings, objects, or arbitrary discrete labels, maintain an external `label -> index` mapping and pass the integer indices to this contiguous-integer Union-Find.

## Summary

- Union-Find models "belonging to the same set" as "sharing the same tree root," maintaining dynamic equivalence relations at minimal cost;
- Path compression flattens lookup paths while union by rank prevents skewed growth—together making each operation nearly constant time;
- Keeping only `find` and `union` keeps the core minimal: connectivity is comparing `find` results, while component counts and groupings stay outside on demand.
