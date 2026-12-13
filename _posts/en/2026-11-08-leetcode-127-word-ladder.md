---
lang: en
author: SnailTowardThesun
title: "LeetCode No.127: Word Ladder"
categories: LeetCode
tags: [Hard, BFS, Hash Table, String]
---

> Treating each word as a node and connecting words that differ by a single letter turns Word Ladder into an unweighted shortest-path problem. BFS counts edges (transformations), so the required word count is that distance plus one.

## Problem

LeetCode 127. Word Ladder

Difficulty: **Hard**

A **transformation sequence** from word `beginWord` to word `endWord` using a dictionary `wordList` is a sequence of words `beginWord -> s1 -> s2 -> ... -> sk` such that:

- Every adjacent pair of words **differs by a single letter**;
- Every `si` for `1 <= i <= k` is in `wordList` — note that `beginWord` does not need to be in `wordList`;
- `sk == endWord`.

Given two words, `beginWord` and `endWord`, and a dictionary `wordList`, return the **number of words in the shortest transformation sequence** from `beginWord` to `endWord`, or `0` if no such sequence exists.

Constraints:

- `1 <= beginWord.length <= 10`, `endWord.length == beginWord.length`
- `1 <= wordList.length <= 5000`, `wordList[i].length == beginWord.length`
- All words consist of lowercase English letters, `beginWord != endWord`, and all words in `wordList` are unique

### Examples

```text
Input: beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log","cog"]
Output: 5
Explanation: One shortest transformation sequence is "hit" -> "hot" -> "dot" -> "dog" -> "cog", which is 5 words long.
```

```text
Input: beginWord = "hit", endWord = "cog", wordList = ["hot","dot","dog","lot","log"]
Output: 0
Explanation: The endWord "cog" is not in wordList, therefore there is no valid transformation sequence.
```

## Approach

### Same Family as 433, With Two Key Differences

Modeling words as vertices and single-letter differences as edges yields the same implicit-graph shortest-path structure as Minimum Genetic Mutation (LeetCode 433), where BFS guarantees optimality on first reach. However, two differences matter here:

1. **The return value is the number of words in the sequence** (= edges + 1), not the number of steps — `"hit" -> "hot" -> "dot" -> "dog" -> "cog"` returns `5` instead of `4`, so the word count starts at `1`;
2. **Scale rules out brute-force neighbor checks**: comparing all pairs among `N = 5000` words takes `O(N^2 × L) ≈ 2.5 × 10^8` character comparisons, which is far too expensive and requires optimized neighbor lookup.

### Wildcard Buckets: Build Once, Query Anywhere

Instead of asking "which words are neighbors of this word?", ask "which neighbor groups does this word belong to?". Each word of length `L` produces `L` **patterns** by replacing the `i`-th character with `*`:

```text
"hot" -> *ot / h*t / ho*
```

Any two words falling into the same pattern bucket are mutual neighbors (the `*ot` bucket holds `hot`, `dot`, and `lot`, all differing only at index 0). When BFS dequeues a word, it expands the `L` buckets matching that word to obtain all neighbors.

The key to amortized efficiency is **clearing each bucket immediately after expanding it**: once a bucket is expanded, every word in it has been enqueued (with `visited` preventing duplicates). Clearing the bucket ensures later words hitting the same pattern see an empty list — so each bucket is scanned at most once across the entire search, keeping total transitions at `O(N × L)` amortized.

### BFS Details

- `beginWord` does not need to be in `wordList` — start BFS from it directly; `endWord` **must** be in `wordList`, so check membership upfront and return `0` early if absent;
- Queue entries store `(word, word_count)`, starting with `(beginWord, 1)`;
- Mark words in `visited` upon enqueueing to avoid cycles between same-layer neighbors.

### Complexity Analysis

- Time Complexity: `O(N × L^2)` (slicing and hashing patterns to build buckets, plus amortized BFS expansion).
- Space Complexity: `O(N × L^2)` (storing pattern strings and word lists in buckets, `visited`, and the queue).

## Implementation

```python
from collections import deque


class Solution:
    def ladderLength(self, beginWord: str, endWord: str, wordList: list[str]) -> int:
        word_set = set(wordList)
        if endWord not in word_set:
            return 0  # endWord is not in the word list; prune early

        n = len(beginWord)
        # Wildcard buckets: pattern -> words sharing that pattern (neighbors differ by 1 char)
        buckets: dict[str, list[str]] = {}
        for word in wordList:
            for i in range(n):
                buckets.setdefault(word[:i] + "*" + word[i + 1 :], []).append(word)

        visited = {beginWord}
        queue = deque([(beginWord, 1)])  # (word, number of words in the transformation sequence)
        while queue:
            curr, count = queue.popleft()
            if curr == endWord:
                return count
            for i in range(n):
                bucket = buckets.get(curr[:i] + "*" + curr[i + 1 :])
                if not bucket:
                    continue
                for word in bucket:
                    if word not in visited:
                        visited.add(word)
                        queue.append((word, count + 1))
                bucket.clear()  # All words in this bucket have been enqueued; clear it to avoid redundant expansions
        return 0
```

### Code Walkthrough

- `setdefault(word[:i] + "*" + word[i+1:], []).append(word)` creates, looks up, and populates each pattern bucket in one line, with the wildcard pattern acting as both key and adjacency grouping;
- `bucket.clear()` is what locks in the amortized complexity: because the dictionary holds the list reference, clearing it in place makes subsequent lookups of the same pattern hit `if not bucket: continue`;
- Checking `curr == endWord` upon **dequeue** returns `count` — BFS level-order traversal guarantees this is the shortest sequence length;
- Looping up to `n = len(beginWord)` works cleanly because all words are guaranteed to share the same length;
- Returning `0` at the start vs. the end means two distinct failures: early return means `endWord` is missing from `wordList`, while the final return means the graph is disconnected.

## Test Cases

Covers both official examples and five boundary scenarios (single edge pinning down the "word count" semantics, missing intermediate neighbor, valid `endWord` with no bridge, `beginWord` also present in `wordList`, and shared intermediate buckets):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: hit->hot->dot->dog->cog, 5 words ----
    assert solution.ladderLength("hit", "cog", ["hot", "dot", "dog", "lot", "log", "cog"]) == 5

    # ---- Official Example 2: endWord not in wordList -> 0 ----
    assert solution.ladderLength("hit", "cog", ["hot", "dot", "dog", "lot", "log"]) == 0

    # ---- Single edge: returns 2 words (not 1 transformation) ----
    assert solution.ladderLength("hit", "hot", ["hot"]) == 2

    # ---- Missing neighbor: hit and dot differ by 2 letters -> 0 ----
    assert solution.ladderLength("hit", "dot", ["dot"]) == 0

    # ---- endWord in wordList but differs by 3 letters with no bridge -> 0 ----
    assert solution.ladderLength("hit", "cog", ["cog"]) == 0

    # ---- beginWord also in wordList (allowed, though not required) ----
    assert solution.ladderLength("a", "c", ["a", "b", "c"]) == 2

    # ---- Shared intermediate bucket: hot bridges hit and dot ----
    assert solution.ladderLength("hit", "cog", ["hot", "dot", "dog", "cog"]) == 5
```

All tests pass with `uv run pytest top150/graph_bfs/top150_127.py`.

## Summary

- Word Ladder is fundamentally unweighted BFS shortest path, with the Hard difficulty coming from neighbor construction: `O(N^2 × L)` pairwise comparison is too slow, whereas wildcard buckets bring total time down to `O(N × L^2)` (scanning buckets takes `O(N × L)` amortized, while constructing and hashing patterns adds an `O(L)` factor);
- Clearing each bucket upon expansion ensures no bucket is scanned more than once — that single `bucket.clear()` call prevents the approach from degrading;
- Unlike LeetCode 433, the answer counts words (`edges + 1`) starting from `1` — locking down that convention with a single-edge test (`-> 2`) is much safer than guessing after writing the code.
