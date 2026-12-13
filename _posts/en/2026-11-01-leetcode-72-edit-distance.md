---
lang: en
author: SnailTowardThesun
title: "LeetCode No.72: Edit Distance"
categories: LeetCode
tags: [Medium, Dynamic Programming, Two Sequences, String, Top 150]
---

> Edit distance is the single number behind spell checkers, DNA sequence alignment, and `diff` tools—when Levenshtein introduced it in 1965, he used the exact same three atomic operations (insert, delete, replace), unchanged sixty years later.

## Problem

LeetCode 72. Edit Distance

Difficulty: **Medium**

Given two strings `word1` and `word2`, return the minimum number of operations required to convert `word1` to `word2`. You have the following three operations permitted on a word:

- Insert a character
- Delete a character
- Replace a character

Constraints:

- `0 <= word1.length, word2.length <= 500`
- `word1` and `word2` consist of lowercase English letters.

### Examples

```text
Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation: horse -> rorse (replace 'h' with 'r') -> rose (remove 'r') -> ros (remove 'e')
```

```text
Input: word1 = "intention", word2 = "execution"
Output: 5
```

## Approach

### State: Breaking "Whole-String Transformation" into "Prefix Transformation"

Let `dp[i][j]` be the minimum number of operations to convert the first `i` characters of `word1` into the first `j` characters of `word2`. The answer is `dp[n1][n2]`.

Base cases: `dp[i][0] = i` (delete all `i` characters) and `dp[0][j] = j` (insert `j` characters from an empty string)—whenever one string is empty, the answer is simply the length of the other.

### Transition: Three Operations, Each Looking at One Neighbor

The core question is "how does the `i`-th character of `word1` align with the `j`-th character of `word2`?" Each of the three operations corresponds to one neighbor in the `dp` table:

| Operation | Meaning | Transition |
| --------- | ------- | ---------- |
| Insert | Append `word2[j-1]` to `word1`, consuming one char of `word2` | `dp[i][j-1] + 1` |
| Delete | Delete `word1[i-1]`, consuming one char of `word1` | `dp[i-1][j] + 1` |
| Replace / Keep | Align both last chars, consuming one char from each | `dp[i-1][j-1] + (word1[i-1] != word2[j-1])` |

Take the minimum of the three. Notice that the third row's cost is **conditional**: `0` if the last characters match (keep, taking the diagonal for free), or `1` if they differ (replace)—it is precisely this "free diagonal" that lets edit distance stay far smaller than string length (`"same"` -> `"same"` travels the diagonal for free, yielding `0`).

### Tracing the Table for `"horse" -> "ros"`

Filling row by row (rows = prefixes of `word1`, columns = prefixes of `word2`), key cells are:

```text
        ""  r   o   s
    ""   0  1   2   3
    h    1  1   2   3      h!=r: min(replace 1, left 2, up 2)=1
    o    2  2   1   2      o=o free diagonal: dp[h][r]=1 + 0
    r    3  2   2   2      r=r free: diagonal 1+0=2
    s    4  3   3   2      s=s free: diagonal 2+0=2
    e    5  4   4   3      e!=s: diagonal 2+1=3 <- answer
```

Three "free diagonals" (matching `o`, `r`, and `s`) compress the answer from `5` down to `3`.

### Complexity Analysis

- Time Complexity: `O(n1 * n2)` — one 3-way minimum per cell
- Space Complexity: `O(n1 * n2)`; keeping only two rolling rows reduces this to `O(n2)`

## Implementation

```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        n1, n2 = len(word1), len(word2)
        if n1 == 0 or n2 == 0:
            return n1 + n2  # One string is empty: answer is the other string's length (insert or delete all)

        # dp[i][j]: min operations to convert first i chars of word1 to first j chars of word2
        dp = [[0] * (n2 + 1) for _ in range(n1 + 1)]
        for i in range(n1 + 1):
            dp[i][0] = i  # Delete i times
        for j in range(n2 + 1):
            dp[0][j] = j  # Insert j times

        for i in range(1, n1 + 1):
            for j in range(1, n2 + 1):
                ins = dp[i][j - 1] + 1  # Insert word2[j-1]
                dele = dp[i - 1][j] + 1  # Delete word1[i-1]
                rep = dp[i - 1][j - 1] + (word1[i - 1] != word2[j - 1])  # Align last chars (free if equal)
                dp[i][j] = min(ins, dele, rep)

        return dp[n1][n2]
```

### Code Walkthrough

- Splitting the three operation costs into named variables `ins`, `dele`, and `rep` maps 1-to-1 to the transition table and reads much more cleanly than a nested `min`;
- `(word1[i-1] != word2[j-1])` treats the boolean as `0`/`1`, expressing "keep for free, replace for 1" in one expression;
- The upfront empty-string shortcut `n1 + n2` matches the boundary row/column semantics (redundant once boundaries are filled, yet saves setting up the table);
- In a rolling-array version with two rows, `dp[i][j-1]` is the current row's newly updated value and `dp[i-1][j]` is the previous row's value—scanning left-to-right within each row makes both available right on time.

## Test Cases

Covers official examples, empty strings in all three combinations, zero-cost identical strings, full replacement, single operations (one each of replace/insert/delete), character swap (requires two steps), and a classic long example verified by brute force:

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.minDistance("horse", "ros") == 3
    assert solution.minDistance("intention", "execution") == 5
    # Boundary: empty strings (base operations in all three combinations)
    assert solution.minDistance("", "") == 0
    assert solution.minDistance("", "abc") == 3  # Pure insertions
    assert solution.minDistance("abc", "") == 3  # Pure deletions
    # Identical strings cost 0; completely different strings replace everything
    assert solution.minDistance("same", "same") == 0
    assert solution.minDistance("abc", "xyz") == 3
    # Single operation: replace / insert / delete
    assert solution.minDistance("a", "b") == 1  # Replace
    assert solution.minDistance("b", "ab") == 1  # Insert
    assert solution.minDistance("ab", "b") == 1  # Delete
    # Swapping two characters = 2 (cannot be done in one operation)
    assert solution.minDistance("ab", "ba") == 2
    # Classic long example (verified via top-down recursive reference)
    assert solution.minDistance("dinitrophenylhydrazine", "benzalphenylhydrazone") == 7
```

## Summary

- Each of the three atomic operations maps to one neighbor in the DP table: insert looks left, delete looks up, replace/keep looks diagonally, with costs `1` / `1` / conditional—a transition table you can derive from scratch anytime;
- "Free diagonal on matching end characters" is the soul of edit distance: a character match is not an operation, and free alignment is why the distance can stay well below the string length;
- Keep at least one test for each single operation plus one long test: single-operation cases pin each `+1` transition, while a long example (`7` here) catches subtle boundary or off-by-one indexing bugs.
