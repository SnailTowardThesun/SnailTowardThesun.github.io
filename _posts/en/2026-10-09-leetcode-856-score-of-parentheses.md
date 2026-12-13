---
lang: en
author: SnailTowardThesun
title: "LeetCode No.856: Score of Parentheses"
categories: LeetCode
tags: [Medium, Stack]
---

> The idea that "depth equals weight" also appears in filesystem tree statistics—powers of 2 make quantifying nested structures remarkably clean.

## Problem

LeetCode 856. Score of Parentheses

Difficulty: **Medium**

Given a balanced parentheses string `s`, return the score of the string based on the following rules:

- `()` has score `1`.
- `AB` has score `A + B`, where `A` and `B` are balanced parentheses strings.
- `(A)` has score `2 * A`, where `A` is a balanced parentheses string.

### Examples

```
Input: s = "()"
Output: 1

Input: s = "(())"
Output: 2

Input: s = "()()"
Output: 2

Input: s = "(()(()))"
Output: 6
```

## Approach

### Depth Counting

Expanding `(A)` gives `(A) = 2 * A`, `((A)) = 4 * A`, and so on—a `()` nested at depth `d` ultimately contributes `2^d` to the total score. In other words, the score of the entire string is simply **the weighted sum of all innermost `()` pairs**, where each pair's weight is determined by its enclosing nesting depth.

This allows a single linear pass:

1. Maintain `depth` as the current nesting depth.
2. Increment `depth` whenever encountering `'('`.
3. Decrement `depth` whenever encountering `')'`; if the **previous character was `'('`** (meaning we just closed an innermost `()` pair), add `1 << depth` to the result.

Tracing `"(()(()))"`:

```
( ( ) ( ( ) ) )
  ↑         ↑
() at d=2  () at d=2
2^2 = 4    2^2 = 2 ...
Actual: 4 + 2 = 6 ✓
```

The second `()` pair before `))` sits at depth 2, contributing `2^2 = 4`; the inner `()` in `(()(()))` sits at depth 1 (after decrementing) and contributes `2^1 = 2` (or summed with the outer wrapping: one inner `()` contributes `2`, the doubly-nested `()` contributes `4`, giving `4 + 2 = 6`).

### Complexity Analysis

- **Time Complexity**: O(n), each character is processed once.
- **Space Complexity**: O(1), using only constant extra space.

## Implementation

```cpp
class Solution {
   public:
    int scoreOfParentheses(string s) {
        int ret = 0;

        if (s.empty() || s.size() % 2 != 0) {
            return ret;
        }

        int depth = 0;
        for (auto i = 0; i < s.size(); ++i) {
            if (s[i] == '(') {
                depth++;
            } else {
                depth--;
                if (s.at(i - 1) == '(') {
                    ret += 1 << depth;
                }
            }
        }

        return ret;
    }
};
```

### Code Walkthrough

- **Detecting innermost `()`**: Checking `s[i] == ')'` and `s[i-1] == '('` identifies an empty pair of parentheses with nothing nested inside it.
- **Decrement before shifting**: Calling `depth--` first upon seeing `')'` leaves `depth` equal to the number of enclosing pairs around that `()`, so `1 << depth` equals its exact contribution.
- **Defensive check**: Returning early on an empty or odd-length string adds extra safety even though the input is guaranteed to be balanced.

## Test Cases

```cpp
TEST(Daily, 856) {
    Solution s;
    // Simplest case
    EXPECT_EQ(s.scoreOfParentheses("()"), 1);
    // Single level of nesting doubles the score
    EXPECT_EQ(s.scoreOfParentheses("(())"), 2);
    // Adjacent pairs add up
    EXPECT_EQ(s.scoreOfParentheses("()()"), 2);
    // Combined nesting and adjacency
    EXPECT_EQ(s.scoreOfParentheses("(()(()))"), 6);
}
```

## Summary

1. The score of a balanced parentheses string equals the sum of `2^depth` over all innermost `()` pairs.
2. Track `depth` and check whether the previous character is `'('` to locate innermost pairs.
3. Decrementing `depth` before adding `1 << depth` is the key ordering, giving O(n) time and O(1) space.
