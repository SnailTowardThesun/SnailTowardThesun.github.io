---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1111: Maximum Nesting Depth of Two Valid Parentheses Strings"
categories: LeetCode
tags: [Medium, Stack, Greedy]
---

> Assigning parentheses to two groups alternately by depth parity ensures neither group exceeds half the original depth, minimizing the maximum depth.

## Problem

LeetCode 1111. Maximum Nesting Depth of Two Valid Parentheses Strings

Difficulty: **Medium**

A valid parentheses string consists only of `'('` and `')'`. Given a valid parentheses string `seq`, split it into two disjoint valid parentheses subsequences `A` and `B` such that the **maximum nesting depth of `A` and `B`** is minimized.

Return an answer array of length `seq.length()`, where `answer[i] = 0` means `seq[i]` belongs to `A`, and `answer[i] = 1` means it belongs to `B`.

### Examples

```
Example 1:
Input: seq = "(()())"
Output: [0,1,1,1,1,0]

Example 2:
Input: seq = "()(())()"
Output: [0,0,0,1,1,0,0,0]
```

## Approach

### Parity-Based Splitting

Key observation: to minimize the maximum depth across both groups, their depths should be balanced as evenly as possible. The simplest way to balance them is to **assign parentheses alternately based on depth parity**.

1. Maintain the current nesting depth `depth`.
2. When encountering `'('`: assign it to group `depth % 2`, then `depth++` (entering a deeper level).
3. When encountering `')'`: first `depth--` (returning to the previous level), then assign it to group `depth % 2` so it stays in the same group as its matching `'('`.

This distributes parentheses at consecutive depths evenly between groups A and B, capping each group's depth at half the original depth and minimizing the maximum.

### Dry Run for Example 1

`seq = "(()())"`:

| i | seq[i] | depth (before) | Assigned Group | depth (after) |
|---|--------|----------------|----------------|---------------|
| 0 | `(` | 0 | 0 | 1 |
| 1 | `(` | 1 | 1 | 2 |
| 2 | `)` | 2 | 1 | 1 |
| 3 | `(` | 1 | 1 | 2 |
| 4 | `)` | 2 | 1 | 1 |
| 5 | `)` | 1 | 0 | 0 |

Result: `[0,1,1,1,1,0]`.

### Complexity Analysis

- **Time Complexity**: O(n), single pass.
- **Space Complexity**: O(1), excluding the returned array.

## Implementation

```cpp
class Solution {
public:
    vector<int> maxDepthAfterSplit(string seq) {
        vector<int> ret(seq.size(), 0);

        int depth = 0;
        for (auto i = 0; i < seq.size(); ++i) {
            if (seq.at(i) == '(') {
                ret[i] = depth % 2;
                depth++;
            } else if (seq.at(i) == ')') {
                depth--;
                ret[i] = depth % 2;
            }
        }

        return ret;
    }
};
```

### Code Walkthrough

- `'('` is assigned before `depth++`: the opening parenthesis belongs to the depth level before entering.
- `')'` is assigned after `depth--`: the closing parenthesis is at the same depth level as its matching opening parenthesis, yielding the same group assignment.

## Test Cases

```cpp
TEST(Daily, 1111) {
    Solution s;
    auto seq = "(()())";
    auto ret = s.maxDepthAfterSplit(seq);
    EXPECT_EQ(vector<int>({0,1,1,1,1,0}), ret);
}
```

## Summary

The core idea is **alternating assignment by depth parity**:

1. Opening parenthesis: `ret[i] = depth % 2; depth++;`
2. Closing parenthesis: `depth--; ret[i] = depth % 2;`
3. Guarantees matching parentheses belong to the same group while keeping both groups' depths balanced.
