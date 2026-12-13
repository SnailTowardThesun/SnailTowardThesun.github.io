---
lang: en
author: SnailTowardThesun
title: "LeetCode No.208: Implement Trie (Prefix Tree)"
categories: LeetCode
tags: [Medium, Trie, Design, String]
---

> A trie folds common prefixes into shared paths, powering autocomplete, spell checking, and longest-prefix IP routing. Lookup cost depends only on the string length rather than the dictionary size—its key advantage over hash tables.

## Problem

LeetCode 208. Implement Trie (Prefix Tree)

Difficulty: **Medium**

A **trie** (pronounced as "try") or **prefix tree** is a tree data structure used to efficiently store and retrieve keys in a dataset of strings. There are various applications of this data structure, such as autocomplete and spellchecker.

Implement the `Trie` class:

- `Trie()` Initializes the trie object.
- `void insert(String word)` Inserts the string `word` into the trie.
- `boolean search(String word)` Returns `true` if the string `word` is in the trie (i.e., was inserted before), and `false` otherwise.
- `boolean startsWith(String prefix)` Returns `true` if there is a previously inserted string `word` that has the prefix `prefix`, and `false` otherwise.

### Examples

```
Input:
["Trie", "insert", "search", "search", "startsWith", "insert", "search"]
[[], ["apple"], ["apple"], ["app"], ["app"], ["app"], ["app"]]
Output:
[null, null, true, false, true, null, true]
```

## Approach

### Node as the Tree Itself

Each node only needs two fields: `child` (a map from characters to child nodes) and `is_end` (whether a word ends at this position). A neat trick is to **let the `Trie` class itself serve as a node**—the instance created by the caller is the root, and every child is also a `Trie` instance, eliminating the need for a separate `TrieNode` class.

### Three Operations

1. **insert**: Walk down from the root character by character, creating missing child nodes on the fly; mark `is_end` as `true` at the final node.
2. **find (shared traversal helper)**: Walk down character by character, returning `0` if the path breaks; once at the end, return `2` (a complete word ends here) or `1` (only a prefix of some word).
3. **search / startsWith**: Both reuse `find`—`search` requires a return value of `2`, while `startsWith` only requires a value **not equal to `0`**.

### Common Pitfall

`startsWith` must not be written as `find(prefix) == 1`. If `prefix` also happens to be a complete word (for instance, calling `startsWith("app")` after inserting both `"app"` and `"apple"`), `find` returns `2`, and `== 1` would wrongly return `false`. Whether a prefix exists depends solely on whether the path exists, regardless of whether a word ends there.

### Complexity Analysis

| Operation | Time | Notes |
|-----------|------|-------|
| insert / search / startsWith | `O(L)` | `L` is the string length, independent of dictionary size |
| Space | `O(total characters)` | Shared prefixes reuse nodes, typically well below the worst-case bound |

## Implementation

```python
class Trie:
    def __init__(self):
        self.is_end = False
        self.child = {}

    def insert(self, word: str) -> None:
        cur = self
        for ch in word:
            if cur.child.get(ch) is None:
                cur.child[ch] = Trie()
            cur = cur.child[ch]

        cur.is_end = True

    def find(self, word: str) -> int:
        cur = self
        for ch in word:
            if cur.child.get(ch) is None:
                return 0
            cur = cur.child[ch]

        return 2 if cur.is_end else 1

    def search(self, word: str) -> bool:
        return self.find(word) == 2

    def startsWith(self, prefix: str) -> bool:
        return self.find(prefix) != 0
```

### Code Walkthrough

- **Self-referential design**: `cur.child[ch] = Trie()` makes every child a `Trie` instance, avoiding a separate node class and keeping the root and internal nodes uniform.
- **Three-state `find`**: Encodes "missing path / prefix only / complete word" as `0 / 1 / 2`, so both query methods simply apply different thresholds.
- **`!= 0` instead of `== 1`**: Prefix matching checks only that the path exists; whether the node also terminates a word does not matter.

## Test Cases

```python
def test_trie():
    t = Trie()
    t.insert("apple")
    assert t.search("apple")
    assert not t.search("app")  # Only a prefix, not a complete word
    assert t.startsWith("app")
    t.insert("app")
    assert t.search("app")

    # Overlapping prefixes: startsWith must return true even when the prefix is also a word
    t = Trie()
    t.insert("app")
    t.insert("apple")
    assert t.startsWith("app") and t.startsWith("apple")
    assert not t.search("ap") and not t.search("appl")
```

The full test suite also covers duplicate insertions, multiple words sharing branches, and 3 rounds of 500 random insertions/queries cross-checked against a naive `set + startswith` reference—which caught the `startsWith` `== 1` edge-case bug during development.

## Summary

- A trie trades shared prefix paths for `O(L)` lookups independent of dictionary size.
- Having `Trie` act as its own node removes boilerplate `TrieNode` code and unifies traversal across `insert`, `search`, and `startsWith`.
- Prefix matching only checks whether a path exists; never couple it with `is_end`—that is the most common pitfall in this problem.
