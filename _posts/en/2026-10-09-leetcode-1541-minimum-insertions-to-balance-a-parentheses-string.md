---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1541: Minimum Insertions to Balance a Parentheses String"
categories: LeetCode
tags: [Medium, Stack, Greedy]
---

> Parentheses balancing appears everywhere from compiler syntax checking to editor highlighting and XML validation, and greedy counting is a sharp tool for handling it.

## Problem

LeetCode 1541. Minimum Insertions to Balance a Parentheses String

Difficulty: **Medium**

Given a parentheses string `s` containing only the characters `'('` and `')'`. A parentheses string is balanced if:

- Any left parenthesis `'('` must have a corresponding **two consecutive** right parentheses `"))"`;
- Left parenthesis `'('` must go before the corresponding two consecutive right parentheses `"))"`.

An empty string is also considered balanced. You can insert the characters `'('` and `')'` at any position of the string, and return the minimum number of insertions needed to make `s` balanced.

### Examples

```
Input: s = "(()))"
Output: 1
Explanation: Insert one '(' after the second ')' to make it balanced.

Input: s = "()))"
Output: 3

Input: s = "()()"
Output: 0
```

## Approach

### Single Pass + Greedy Counting

The core rule of this problem is that **each `'('` must pair with two consecutive `')'` characters**. We can solve it in a single pass using a greedy strategy to count the missing parentheses.

Maintain two variables:

- `l`: the number of currently unmatched `'('`;
- `ret`: the total number of insertions needed.

Process each character one by one:

1. **`'('`**: increment the unmatched count (`l++`).
2. **`')'`**: first handle pairing with a left parenthesis—if `l > 0`, consume one `'('` (`l--`); otherwise a `'('` is missing, so insert one (`ret++`). Next, handle the requirement for two consecutive right parentheses—check the next character: if it is also `')'`, consume the pair together (skip the next character); otherwise this `')'` lacks a partner, so insert another `')'` (`ret++`).

After the loop finishes, each remaining unmatched `'('` still requires two `')'`, so `ret += l * 2`.

Take `"()())))()"` as an example: indices 3 and 4 form `))` and match cleanly; the `)` at index 5 is followed by `(`, so it misses one `')'` (`ret++`); the trailing `()` is valid; finally, 1 unmatched `'('` remains, adding `ret += 2` for a total of 3.

### Complexity Analysis

- **Time Complexity**: O(n), as each character is visited at most once.
- **Space Complexity**: O(1), using only constant extra space.

## Implementation

```cpp
class Solution {
   public:
    int minInsertions(string s) {
        int ret = 0;
        int l = 0;

        for (auto i = 0; i < s.size(); ++i) {
            if (s.at(i) == '(') {
                l++;
                continue;
            }

            if (l > 0) {
                l--;
            } else {
                ret++;
            }

            if (i < s.size() - 1 && s.at(i + 1) == ')') {
                i++;
            } else {
                ret++;
            }
        }

        ret += l * 2;

        return ret;
    }
};
```

### Code Walkthrough

- **Why greedy works**: When encountering `')'`, we prefer matching an existing `'('` rather than inserting an extra `'('`, and we pair consecutive right parentheses whenever available to avoid inserting extra `')'`. Every locally optimal decision leads to the global minimum.
- **Skipping paired `))`**: When `s[i] == ')'` and `s[i + 1] == ')'`, incrementing `i++` skips the next character so the "two consecutive right parentheses" constraint is handled accurately.
- **Trailing cleanup**: Every `'('` left unmatched after the scan needs two `')'`, settled in one step with `ret += l * 2`.

## Test Cases

```cpp
TEST(Daily, 1541) {
    Solution s;
    // Normal pairs with insertions needed
    EXPECT_EQ(s.minInsertions("()())))()"), 3);
    // Missing an opening parenthesis
    EXPECT_EQ(s.minInsertions("(()))"), 1);
    // Consecutive closing parentheses
    EXPECT_EQ(s.minInsertions("()))"), 3);
    // Already balanced
    EXPECT_EQ(s.minInsertions("()()"), 0);
}
```

## Summary

1. Each `'('` requires two **consecutive** `')'`; track available `'('` with `l` in a single pass.
2. Pair `')'` characters greedily in twos and insert when one stands alone, recording insertions in `ret`.
3. Add two `')'` for each remaining `'('` at the end—O(n) time and O(1) space.
