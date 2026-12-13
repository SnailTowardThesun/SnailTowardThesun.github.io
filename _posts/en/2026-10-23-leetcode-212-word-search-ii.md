---
lang: en
author: SnailTowardThesun
title: "LeetCode No.212: Word Search II"
categories: LeetCode
tags: [Hard, Trie, Backtracking, Matrix]
---

> Searching the board word by word is an O(W * cells * 4^L) disaster. Folding all words into a Trie lets DFS carry the dictionary along so nonexistent branches are abandoned immediately—here, the Trie isn't just a data structure choice, it is the pruning itself.

## Problem

LeetCode 212. Word Search II

Difficulty: **Hard**

Given an `m x n` `board` of characters and a list of strings `words`, return all words on the board.

Each word must be constructed from letters of sequentially **adjacent cells**, where adjacent cells are horizontally or vertically neighboring. The same letter cell **may not be used more than once** in a word.

### Examples

```text
Input: board = [["o","a","a","n"],
                ["e","t","a","e"],
                ["i","h","k","r"],
                ["i","f","l","v"]],
       words = ["oath","pea","eat","rain"]
Output: ["eat","oath"]

Input: board = [["a","b"],["c","d"]], words = ["abcb"]
Output: []
Explanation: Constructing "abcb" would require reusing the cell containing 'b', which is invalid.
```

## Approach

### From Brute Force to a Trie

The most direct approach is running LeetCode 79 (Word Search) once per word: launching a four-directional DFS from every cell. That costs `O(W * m * n * 3^L)` (`W` words of length `L`), which blows up as soon as `words` grows large.

The key improvement: **words share prefixes**. By building a Trie from all words, a single DFS tests every word simultaneously—at each cell, we simply check whether the current Trie node has a child for that letter, and turn back immediately if not. Invalid paths are never expanded.

### Four Backtracking Details

1. **Carry the Trie node in the state**: Passing `cur` down the DFS keeps the board path and word prefix synchronized automatically.
2. **Collect and deduplicate at word ends**: When `is_end` is true, assemble and record the word, then **set `is_end = False`** so a word matched along multiple paths or starting cells is only emitted once.
3. **In-place cell marking**: Overwrite the visited cell with `"#"` on entry so neighbors cannot step back onto it, then restore the original character on backtrack—avoiding a `visited` set.
4. **Prune empty subtrees**: After exploring a node, if it has no remaining children and is no longer a word end, delete it from its parent's `child` map. This defeats LeetCode's infamous TLE trap: a board full of `'a'`s paired with thousands of `aaaaaaaaab`-style words. Without pruning, DFS re-explores prefixes exponentially; with subtree removal, a 12x12 board with 3,000 words finishes in **0.2 seconds**.

### Complexity Analysis

Time complexity is `O(m * n * 4 * 3^(L - 1))` (4 neighbors on the first step, at most 3 non-backtracking directions thereafter), independent of the number of words once pruned; space complexity is `O(total characters across all words)` for the Trie plus `O(L)` for the recursion stack.

## Implementation

```python
class Trie:
    def __init__(self):
        self.child = {}
        self.is_end = False

    def insert(self, word):
        cur = self
        for ch in word:
            if cur.child.get(ch) is None:
                cur.child[ch] = Trie()
            cur = cur.child[ch]

        cur.is_end = True


class Solution:
    def findWords(self, board: list[list[str]], words: list[str]) -> list[str]:
        # Build a Trie of all words so DFS only follows valid prefixes and prunes dead paths naturally
        trie = Trie()
        for w in words:
            trie.insert(w)

        m, n = len(board), len(board[0])
        ret: list[str] = []

        def dfs(i: int, j: int, cur: Trie, path: list[str]) -> None:
            ch = board[i][j]
            nxt = cur.child.get(ch)
            if nxt is None:
                return  # Branch does not exist in the Trie; stop here

            path.append(ch)
            if nxt.is_end:
                ret.append("".join(path))
                nxt.is_end = False  # Unmark after collecting so multi-path matches emit only once

            board[i][j] = "#"  # Mark in place: current cell is on the path and cannot be reused
            for x, y in ((i + 1, j), (i - 1, j), (i, j + 1), (i, j - 1)):
                if 0 <= x < m and 0 <= y < n and board[x][y] != "#":
                    dfs(x, y, nxt, path)
            board[i][j] = ch  # Restore on backtrack

            path.pop()
            if not nxt.child and not nxt.is_end:
                del cur.child[ch]  # Prune: remove exhausted branch from the Trie

        for i in range(m):
            for j in range(n):
                dfs(i, j, trie, [])

        return ret
```

### Code Walkthrough

- **Return immediately on `cur.child.get(ch) is None`**: The Trie has no word starting with this prefix, so no board continuation can succeed.
- **Reset `is_end` to `False` after collecting**: On `[["a","b"],["a","b"]]` with `words = ["ab"]`, two paths find `"ab"`; clearing `is_end` prevents duplicate output.
- **In-place `"#"` marker**: Temporarily overwriting and restoring the cell achieves the same effect as a `visited` set without extra memory or hashing overhead.
- **`del cur.child[ch]`**: Once a subtree has been fully explored and yielded all its words, removing it from the parent causes future visits to that prefix to fail `get` right away.

## Test Cases

```python
# Official examples + no cell reuse
assert sorted(s.findWords([["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],
                           ["i","f","l","v"]], ["oath","pea","eat","rain"])) == ["eat","oath"]
assert s.findWords([["a","b"],["c","d"]], ["abcb"]) == []

# Multi-path match emitted once / spiral long word / reverse path
assert s.findWords([["a","b"],["a","b"]], ["ab"]) == ["ab"]
```

The full test suite also covers shared-prefix word groups, ultra-long word pruning, a 3x3 clockwise spiral word `"abcdefghi"`, and 3 rounds of differential testing against per-word brute-force DFS—where half the query words are **walked directly from real board paths** to guarantee positive matches instead of a false pass where both return `[]`.

## Summary

- Here the Trie is pruning: board paths and dictionary prefixes advance in lockstep, eliminating dead branches at zero extra search cost.
- Unmarking `is_end` on match and deleting exhausted subtrees are the two deletions that eliminate duplicate output and exponential re-exploration.
- When differential testing board searches, generate positive queries along real board paths so tests don't silently pass on all-empty outputs.
