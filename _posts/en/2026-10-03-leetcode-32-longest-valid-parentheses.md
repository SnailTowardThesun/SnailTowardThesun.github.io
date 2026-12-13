---
lang: en
author: SnailTowardThesun
title: "LeetCode No.32: Longest Valid Parentheses"
categories: LeetCode
tags: [Hard, String, Stack, Dynamic Programming]
---

> Parenthesis matching is a classic stack application: compiler parsing, bracket highlighting, and auto-completion in editors all share the same underlying idea.

## Problem

LeetCode 32. Longest Valid Parentheses

Difficulty: **Hard**

Given a string containing just the characters `'('` and `')'`, return the length of the longest valid (well-formed) parentheses substring.

### Examples

```
Input: s = "(()"
Output: 2
Explanation: The longest valid parentheses substring is "()".

Input: s = ")()())"
Output: 4
Explanation: The longest valid parentheses substring is "()()".

Input: s = ""
Output: 0
```

## Approach

### Single Pass with an Index Stack

Enumerating every substring and validating each one takes O(n³) time and will TLE. Instead, notice that **every valid parentheses substring must end with a closing parenthesis `')'`**. So during a left-to-right scan, whenever we meet a `')'`, we just compute the longest valid substring ending at that index.

We store **indices** rather than characters on the stack and maintain a key invariant: **the bottom of the stack is always the index of the "last unmatched `')'`"**, acting as a barrier that no valid substring can cross; above it lie the indices of unmatched `'('` characters.

1. Push `-1` initially as a "virtual barrier before index 0" to unify length calculations.
2. On `'('`: push its index onto the stack to wait for a match.
3. On `')'`: pop the top index to attempt a match:
   - If the stack becomes empty: this `')'` has no `'('` to pair with, so it becomes the new barrier—push its index onto the stack;
   - If the stack remains non-empty: the match succeeds, and the span between the current index and the new stack top is a complete valid substring of length `i - stk.top()`, so update the answer.

Take `")()())"` as an example: at `i = 2`, after popping, the stack top is `0`, giving length `2 - 0 = 2`; at `i = 4`, the stack top is still `0`, giving length `4 - 0 = 4`; the final `)` empties the stack and becomes the new barrier. The final answer is 4.

### Complexity Analysis

- **Time Complexity**: O(n), as each index is pushed and popped at most once.
- **Space Complexity**: O(n), since in the worst case (all `'('`) the stack stores all indices.

## Implementation

```cpp
class Solution {
public:
    int longestValidParentheses(string s) {
        int ret = 0;

        stack<int> stk;
        stk.emplace(-1);
        for (auto i = 0; i < s.size(); ++i) {
            if (s.at(i) == '(') {
                stk.emplace(i);
            } else {
                stk.pop();
                if (stk.empty()) {
                    stk.emplace(i);
                } else {
                    ret = max(ret, i - stk.top());
                }
            }
        }

        return ret;
    }
};
```

### Code Walkthrough

- **Why the initial `-1` matters**: When a valid substring starts right at index 0 (such as `"()"`), `1 - (-1) = 2` yields the exact length.
- **Pushing the current index when empty**: Ensures the stack bottom always holds the most recent unmatched `')'`, preventing any valid substring from crossing over it.
- This problem also has a DP solution (`dp[i]` = length of the longest valid substring ending at `i`) and a two-way counter approach (O(1) space), both also running in O(n) time.

## Test Cases

```cpp
TEST(Daily, 32) {
    Solution s;
    // Basic case: a single pair of parentheses
    EXPECT_EQ(s.longestValidParentheses("()"), 2);
    // Nested: partial match
    EXPECT_EQ(s.longestValidParentheses("(()"), 2);
    // Starts with ')', valid substring in the middle
    EXPECT_EQ(s.longestValidParentheses(")()())"), 4);
    // Edge case: empty string
    EXPECT_EQ(s.longestValidParentheses(""), 0);
    // Edge case: none can be matched
    EXPECT_EQ(s.longestValidParentheses("((("), 0);
}
```

## Summary

1. Keep the "last unmatched `')'`" at the bottom of an index stack as a barrier, initialized with `-1`.
2. On `')'`, pop the stack: if empty, push the current index as the new barrier; otherwise compute length `i - stk.top()`.
3. Completes in a single O(n)-time, O(n)-space pass instead of an O(n³) brute-force search.
