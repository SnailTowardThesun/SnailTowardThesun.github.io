---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2573: Find the String with LCP"
categories: LeetCode
tags: [Hard, Greedy, String]
---

> The LCP matrix recurrence: `lcp[i][j] = lcp[i+1][j+1] + 1` when characters match, and `0` otherwise. Greedily assign the smallest characters, then validate the matrix in reverse.

## Problem

LeetCode 2573. Find the String with LCP

Difficulty: **Hard**

For a string `word` of `n` lowercase English letters, define an `n × n` matrix `lcp` where `lcp[i][j]` is the length of the longest common prefix of substrings `word[i..n-1]` and `word[j..n-1]`. Given the matrix `lcp`, return the lexicographically smallest string that corresponds to it, or an empty string if no such string exists.

### Examples

```
Example 1:
Input: lcp = [[4,0,2,0],[0,3,0,1],[2,0,2,0],[0,1,0,1]]
Output: "abab"

Example 2:
Input: lcp = [[4,3,2,1],[3,3,2,1],[2,2,2,1],[1,1,1,1]]
Output: "aaaa"

Example 3:
Input: lcp = [[4,3,2,1],[3,3,2,1],[2,2,2,1],[1,1,1,3]]
Output: ""
```

## Approach

### Greedy Assignment + Reverse Validation

Key properties:
- `word[i] == word[j]`: `lcp[i][j] = lcp[i+1][j+1] + 1` (`1` at the boundary)
- `word[i] != word[j]`: `lcp[i][j] = 0`

Construction steps:
1. **Greedy assignment**: Scan from left to right. When encountering an unassigned position `i`, assign it the smallest available character `c`, and assign `c` to every position `j` with `lcp[i][j] > 0` (a positive LCP implies matching characters). If we run past `'z'`, no valid string exists.
2. **Reverse validation**: Check every `lcp[i][j]` from bottom-right to top-left using the recurrence; return `""` if any entry contradicts the constructed string.

The source solution includes both a Union-Find implementation (merging equivalent positions first before assigning characters) and a greedy one—both follow the same idea.

### Complexity Analysis

- **Time Complexity**: O(n²), traversing the matrix once for construction and once for validation.
- **Space Complexity**: O(n).

## Implementation

```cpp
class SolutionUnionFind {
   public:
    string findTheString(vector<vector<int>>& lcp) {
        int n = lcp.size();
        string ret(n, '1');
        vector<int> container(n, -1);
        iota(container.begin(), container.end(), 0);

        auto find = [&](auto self, int i) -> int {
            if (container[i] == i) return i;
            container[i] = self(self, container[i]);
            return container[i];
        };

        // lcp[i][j] > 0 means characters at i and j are the same; union their sets
        for (int i = 0; i < n; i++) {
            for (int j = i; j < n; j++) {
                if (lcp[i][j] > 0) {
                    int rootI = find(find, i), rootJ = find(find, j);
                    if (rootI != rootJ) container[rootI] = rootJ;
                }
            }
        }

        // Assign the smallest available character in order of first appearance
        char ch = 'a';
        vector<char> char_map(n, '1');
        for (int i = 0; i < n; i++) {
            int root = find(find, i);
            if (char_map[root] == '1') {
                if (ch > 'z') return "";
                char_map[root] = ch++;
            }
            ret[i] = char_map[root];
        }

        // Validate the matrix in reverse
        for (int i = n - 1; i >= 0; i--) {
            for (int j = n - 1; j >= 0; j--) {
                int correct_number = 0;
                if (ret[i] == ret[j]) {
                    if (i == n - 1 || j == n - 1) correct_number = 1;
                    else correct_number = lcp[i + 1][j + 1] + 1;
                }
                if (lcp[i][j] != correct_number) return "";
            }
        }
        return ret;
    }
};
```

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2573) {
    SolutionUnionFind s;
    vector<vector<int>> lcp1 = {{4, 0, 2, 0}, {0, 3, 0, 1}, {2, 0, 2, 0}, {0, 1, 0, 1}};
    EXPECT_EQ(s.findTheString(lcp1), "abab");

    vector<vector<int>> lcp2 = {{4, 3, 2, 1}, {3, 3, 2, 1}, {2, 2, 2, 1}, {1, 1, 1, 1}};
    EXPECT_EQ(s.findTheString(lcp2), "aaaa");

    vector<vector<int>> lcp3 = {{4, 3, 2, 1}, {3, 3, 2, 1}, {2, 2, 2, 1}, {1, 1, 1, 3}};
    EXPECT_EQ(s.findTheString(lcp3), "");
}
```
{% endraw %}

## Summary

1. A positive `lcp[i][j]` means the two characters must match; assigning characters greedily guarantees the lexicographically smallest result.
2. Always validate the constructed string against the recurrence in reverse to catch self-contradictory matrices.
3. Union-Find and direct greedy assignment arrive at the same solution.
