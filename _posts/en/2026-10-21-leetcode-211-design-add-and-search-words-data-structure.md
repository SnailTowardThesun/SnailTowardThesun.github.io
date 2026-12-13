---
lang: en
author: SnailTowardThesun
title: "LeetCode No.211: Design Add and Search Words Data Structure"
categories: LeetCode
tags: [Medium, Trie, DFS, Design]
---

> When a wildcard leaves you unsure which branch to take, the clean answer is to advance all possible states in parallel: on encountering `.` in a Trie, collect every child into the next-level frontier. This is the exact same idea behind NFA simulation in regex engines and level-by-level BFS expansion—when uncertain, carry every valid branch forward.

## Problem

LeetCode 211. Design Add and Search Words Data Structure

Difficulty: **Medium**

Design a data structure that supports adding new words and finding if a string matches any previously added string.

Implement the `WordDictionary` class:

- `WordDictionary()` Initializes the object.
- `void addWord(word)` Adds `word` to the data structure, it can be matched later.
- `bool search(word)` Returns `true` if there is any string in the data structure that matches `word` or `false` otherwise. `word` may contain dots `'.'` where dots can be matched with **any letter**.

### Examples

```
Input:
["WordDictionary", "addWord", "addWord", "addWord", "search", "search", "search", "search"]
[[], ["bad"], ["dad"], ["mad"], ["pad"], ["bad"], [".ad"], ["b.."]]
Output:
[null, null, null, null, false, true, true, true]
```

## Approach

### Reusing the Trie Structure from No.208

Each node still needs just two fields: `child` (mapping characters to child nodes) and `is_end` (end-of-word marker), with `WordDictionary` itself acting as the root node. `addWord` is identical to LeetCode 208: walk down character by character, create missing nodes on demand, and mark `is_end = True` at the end.

### `search`: Level-by-Level Candidate Set

Since `.` cannot select a single branch, advance **level by level** using a frontier list `curs` of active candidate nodes, consuming one character per level:

1. If the character is `.`: add **all children of every current candidate** to the next level.
2. If the character is a concrete letter: add **each candidate's child matching that letter** (if present) to the next level.
3. If the frontier becomes empty at any level, matching naturally fails (handling both length mismatches and dead ends).
4. After all characters are consumed, return `True` if **any** remaining candidate has `is_end == True`.

### Three Pitfalls Caught During Development

My own test suite caught three classic bugs while building this solution:

1. **Advancing from the wrong node**: Indexing `self.child[ch]` instead of `cur.child[ch]` from the second character onward caused an immediate `KeyError` on the official example—multi-level traversal must use each candidate `cur`'s own `child` map.
2. **Not failing when no candidate matches a character**: If `curs` wasn't reset to `[]` at each level, a failed character match would leave stale candidates behind, causing later checks on `is_end` to evaluate the wrong depth (e.g., `search("abcd")` returning `True` when only `"abc"` was stored).
3. **Breaking after the first match**: After `.` fans out into multiple branches, stopping on the first branch matching a subsequent concrete letter drops valid endings in sibling branches (e.g., searching `"....."` against `{'aaaa', 'aabab'}` would wrongly return `False`). Every matching branch must be **appended**, never replaced or short-circuited.

### Complexity Analysis

| Operation | Time | Notes |
|-----------|------|-------|
| `addWord` | `O(L)` | `L` is word length |
| `search` (no `.`) | `O(L)` | Deterministic single-path traversal |
| `search` (worst case) | `O(26^(L-1))` | All-dots pattern, independent of dictionary size |

## Implementation

```python
class WordDictionary:
    def __init__(self):
        self.child = {}
        self.is_end = False

    def addWord(self, word: str) -> None:
        cur = self
        for ch in word:
            if cur.child.get(ch) is None:
                cur.child[ch] = WordDictionary()
            cur = cur.child[ch]

        cur.is_end = True

    def search(self, word: str) -> bool:
        curs = [self]
        for ch in word:
            pre = curs
            curs = []
            for cur in pre:
                if ch == ".":
                    curs.extend(cur.child.values())
                elif cur.child.get(ch) is not None:
                    curs.append(cur.child[ch])

        for cur in curs:
            if cur.is_end:
                return True
        return False
```

### Code Walkthrough

- **Reset `curs = []` before each level**: Collecting into a fresh list guarantees that when no path matches the current character, `curs` naturally drains to empty and handles length mismatches cleanly.
- **Check `.` first**: Since `.` is never stored as a key in `child`, branching on `ch == "."` first makes the intent crystal clear.
- **Aggregate without `break`**: Both `.` and concrete characters scan every candidate in `pre` before moving to the next level, ensuring no valid branch's word ending is pruned prematurely.
- **Check `is_end` only at the end**: Evaluating `is_end` strictly after consuming all characters prevents prefix nodes from falsely matching longer queries.

## Test Cases

```python
def test_word_dictionary():
    wd = WordDictionary()
    wd.addWord("bad")
    wd.addWord("dad")
    wd.addWord("mad")
    assert not wd.search("pad") and wd.search("bad")
    assert wd.search(".ad") and wd.search("b..")

    # '.' matches exactly one character: neither zero nor multiple
    wd = WordDictionary()
    wd.addWord("a")
    assert wd.search(".")
    wd = WordDictionary()
    wd.addWord("ab")
    assert not wd.search(".") and wd.search("..") and not wd.search("...")
```

The full test suite also covers leading/middle/trailing dots, words that are prefixes of one another, duplicate insertions, querying an empty dictionary, and 3 rounds × 600 randomized insertions/queries cross-checked against a naive set-based matcher—all three bugs above were caught by that stress test.

## Summary

- Wildcard `.` turns deterministic descent into nondeterministic branching, shifting the search from following a single path to maintaining a per-level candidate frontier.
- **Appending** all matching branches without breaking and letting unmatched levels **drain to empty** are the two key invariants of this BFS-style expansion.
- Test-first development paired with randomized differential testing pays huge dividends on data-structure design problems: official samples only exercise shallow paths, while long random streams expose deep branch-dropping bugs.
