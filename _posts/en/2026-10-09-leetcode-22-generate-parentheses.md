---
lang: en
author: SnailTowardThesun
title: "LeetCode No.22: Generate Parentheses"
categories: LeetCode
tags: [Medium, String, Backtracking]
---

> The number of valid parenthesis combinations is given by the Catalan numbers, which recur in problems like convex polygon triangulation and counting binary tree shapes.

## Problem

LeetCode 22. Generate Parentheses

Difficulty: **Medium**

Given `n` pairs of parentheses, write a function to generate all combinations of **well-formed** parentheses.

### Examples

```
Input: n = 3
Output: ["((()))","(()())","(())()","()(())","()()()"]

Input: n = 1
Output: ["()"]
```

## Approach

### DFS Backtracking + Pruning

The brute-force approach generates all 2^(2n) parenthesis sequences and validates each one, wasting huge effort on invalid branches. A smarter approach is to **prune while generating**, only exploring valid branches:

Maintain three states: current path `path`, number of left parentheses used `left`, and number of right parentheses used `right`. At each recursion level there are two choices, each guarded by a pruning condition:

1. **Add `'('`**: Requires `left < n` (still have left-parenthesis quota).
2. **Add `')'`**: Requires `right < left` (the count of right parentheses must not exceed left parentheses, otherwise an invalid prefix is guaranteed earlier).

When `path` reaches length `2n`, both `n` left and `n` right parentheses have been used without ever violating the rules, so the string is inherently valid and can be collected directly.

Tracing `n = 2`: starting from `"("`, taking the `"(("` branch produces `"(()"` then `")"` to yield `"(())"`; taking the `"()"` branch produces `"()("` then `")"` to yield `"()()"`. Both paths are valid, and pruning ensures invalid prefixes like `")("` never occur.

### Complexity Analysis

- **Time Complexity**: O(4^n / √n), since the number of valid combinations is the n-th Catalan number and copying each string takes O(n).
- **Space Complexity**: O(n), for the recursion stack depth and `path` length (excluding output).

## Implementation

```cpp
class Solution {
   public:
    void dfs(string path, vector<string> &container, int n, int left,
             int right) {
        if (left > n) {
            return;
        }
        if (right > left) {
            return;
        }

        if (path.length() == n * 2) {
            container.push_back(path);
            return;
        }

        dfs(path + "(", container, n, left + 1, right);
        dfs(path + ")", container, n, left, right + 1);
    }

    vector<string> generateParenthesis(int n) {
        vector<string> ret;
        dfs("", ret, n, 0, 0);
        return ret;
    }
};
```

### Code Walkthrough

- **Double pruning at entry**: `left > n` and `right > left` intercept invalid states at the start of the function, ensuring every state entering further recursion is extendable.
- **Pass-by-value `path`**: Each recursive call receives a copy of the string, eliminating manual undo during backtracking and keeping the code concise (at the cost of an extra copy).
- **Base case is guaranteed valid**: When `path.length() == n * 2`, both left and right counts are exhausted, requiring no post-validation—pruning already enforced validity during generation.

## Test Cases

```cpp
TEST(Daily, 22) {
    Solution s;
    // When n = 3, Catalan number C_3 = 5
    auto ret = s.generateParenthesis(3);
    EXPECT_EQ(ret.size(), 5);
}
```

## Summary

1. Backtracking has two pruned choices: add `'('` only when `left < n`, add `')'` only when `right < left`.
2. Any path reaching length 2n is valid by construction and needs no post-check.
3. The count of combinations is the n-th Catalan number, giving O(4^n / √n) time.
