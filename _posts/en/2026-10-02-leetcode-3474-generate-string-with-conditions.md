---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3474: Lexicographically Smallest Generated String"
categories: LeetCode
tags: [Medium, Greedy, String]
---

> Two keys to greedy string construction: satisfy hard constraints (`T`) first, then resolve soft constraints (`F`) by modifying as far right as possible to preserve lexicographical minimality.

## Problem

LeetCode 3474. Lexicographically Smallest Generated String

Difficulty: **Medium**

Given two strings `str1` and `str2`, construct a string satisfying the following conditions:
1. For every `'T'` in `str1`: the substring of length `str2.length()` starting at that index must equal `str2`.
2. For every `'F'`: the corresponding substring must not equal `str2`.
3. The resulting string has length `str1.length() + str2.length() - 1`.
4. Return an empty string if no valid string exists.
5. The returned string must be lexicographically smallest.

### Examples

```
Input: str1 = "TFF", str2 = "ab"
Output: the lexicographically smallest valid string of length 4
Constraints: substring at index 0 == "ab", substrings at indices 1 and 2 != "ab"
```

## Approach

### Greedy Construction + Constraint Propagation

1. **Initialization**: Allocate a result buffer of length `str1.length() + str2.length() - 1`, filled entirely with `'a'` (the lexicographically smallest character), along with a marker array tracking whether each position is locked.
2. **Process `'T'` (hard constraints)**: For each `'T'`, force the corresponding substring to equal `str2` and mark those positions as locked. If a position is already locked with a different character, return `""`.
3. **Process `'F'` (soft constraints)**: For each `'F'`, if the current substring accidentally equals `str2`, one character must be changed. To keep the result lexicographically smallest, pick the **rightmost** unlocked position in that substring and advance it cyclically (`a -> b`, `z -> a`). If every position in the substring is already locked, return `""`.
4. Return the constructed string.

Why modify the rightmost position? Lexicographical comparison prioritizes earlier (leftmost) characters, so changing only the rightmost necessary slot keeps the prefix as small as possible.

### Complexity Analysis

- **Time Complexity**: O(m × n), where m is the length of `str1` and n is the length of `str2`.
- **Space Complexity**: O(m + n).

## Implementation

```cpp
class Solution {
   public:
    string generateString(string str1, string str2) {
        int str1_m = str1.length();
        int str2_n = str2.length();

        vector<int> position_container(str1_m + str2_n - 1, 0);  // 0: unlocked, 1: locked
        vector<char> container(str1_m + str2_n - 1, 'a');

        // Process 'T' constraints
        for (auto i = 0; i < str1.length(); i++) {
            if (str1.at(i) == 'T') {
                if (i + str2_n > position_container.size()) return "";
                for (int j = i; j < i + str2_n; j++) {
                    if (position_container[j] == 1 && container[j] != str2.at(j - i)) return "";
                    container[j] = str2.at(j - i);
                    position_container[j] = 1;
                }
            }
        }

        // Process 'F' constraints
        for (auto i = 0; i < str1.length(); i++) {
            if (str1.at(i) == 'F') {
                if (i + str2_n > position_container.size()) continue;
                bool is_equal = true;
                for (int j = i; j < i + str2_n; j++) {
                    if (container[j] != str2.at(j - i)) { is_equal = false; break; }
                }
                if (!is_equal) continue;

                // Find the rightmost modifiable position
                int modify_pos = -1;
                for (int j = i + str2_n - 1; j >= i; j--) {
                    if (position_container[j] == 0) { modify_pos = j; break; }
                }
                if (modify_pos == -1) return "";
                container[modify_pos] = (container[modify_pos] - 'a' + 1) % 26 + 'a';
                position_container[modify_pos] = 1;
            }
        }

        return string(container.begin(), container.end());
    }
};
```

### Code Walkthrough

- `'T'` constraints must be handled first because they rigidly lock characters in place; `'F'` constraints only forbid equality and are weaker.
- The modification target is the first unlocked index found when scanning `j` from right to left.

## Test Cases

```cpp
TEST(Daily, 3474) {
    Solution s;
    string str1_long = "TFFF...FFFT";
    string str2_long = "baaa...ab";
    auto ret = s.generateString(str1_long, str2_long);
    // Expect the constructed long string (see source file for the full test case)
    EXPECT_FALSE(ret.empty());
}
```

## Summary

1. Handle `'T'` before `'F'` so hard constraints lock positions first.
2. When `'F'` requires breaking an accidental match, change the rightmost unlocked character to preserve lexicographical minimality.
3. Return `""` if all positions in a matching `'F'` window are already locked.
