---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3498: Reverse Degree of a String"
categories: LeetCode
tags: [Easy, String, Simulation]
---

> Weighted sums of "character value × position" are a recurring pattern in string statistics—Excel column numbers, substring contribution counts, and TF-IDF weighting are all variations of this idea.

## Problem

LeetCode 3498. Reverse Degree of a String

Difficulty: **Easy**

Given a string `s` consisting only of lowercase English letters, define the **reversed alphabet value** of a character `ch` as:

```
reverseValue(ch) = 'z' - ch + 1, i.e. a=26, b=25, ..., z=1
```

In other words, it is the mirror image of the standard alphabet value (`a=1..z=26`) around 27.

The **reverse degree** of `s` is defined as the sum over each **1-indexed** position `i` of `s[i]`'s reversed alphabet value multiplied by `i`. Return the reverse degree of `s`.

### Examples

```
Example 1:
Input: s = "abc"
Output: 148
Explanation: a(26)*1 + b(25)*2 + c(24)*3 = 26 + 50 + 72 = 148.

Example 2:
Input: s = "zaza"
Output: 160
Explanation: z(1)*1 + a(26)*2 + z(1)*3 + a(26)*4 = 1 + 52 + 3 + 104 = 160.
```

## Approach

### Direct Simulation

The problem statement is already a weighted-sum formula, computable in a single pass:

- Reversed alphabet value of the character at 0-based index `i`: `26 - (ch - 'a')`;
- Position multiplier (1-based index): `i + 1`;
- Multiply the two and accumulate into the sum.

### Two Common Pitfalls

1. **The reversed value formula is `26 - (ch - 'a')`, not `27 - (ch - 'a')`**. Sanity-check the boundary: `a` should yield 26, and the `26 - ...` formula gives 26 ✓; using 27 shifts everything by one (`a` becomes 27 and `z` becomes 2).
2. **Positions are 1-indexed**. When iterating with a 0-based index `i`, remember to multiply by `i + 1`; forgetting `+ 1` shifts every term and zeros out the first character.

### Complexity Analysis

- **Time Complexity**: O(n), where `n` is the length of `s`.
- **Space Complexity**: O(1), using only constant extra space.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int reverseDegree(string s) {
        int ret = 0;
        for (int i = 0; i < s.length(); i++) {
            // Reversed alphabet value: a=26..z=1; position multiplier is 1-based index i+1
            ret += (26 - (s.at(i) - 'a')) * (i + 1);
        }

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

- `s.at(i) - 'a'` maps each character to `0..25`, and `26 - ...` flips it to `a=26..z=1`.
- Pure integer arithmetic throughout, with an upper bound around `26 * n * (n + 1) / 2`, which fits comfortably within 32-bit `int` under the problem constraints.
- You could also use a range-based `for` loop with a separate position counter, though an explicit index makes the 1-based multiplier harder to get wrong.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3498) {
    string s = "abc";
    auto ret = Solution().reverseDegree(s);
    EXPECT_EQ(ret, 148);

    // Alternating characters: z(1)*1 + a(26)*2 + z(1)*3 + a(26)*4 = 160
    EXPECT_EQ(Solution().reverseDegree("zaza"), 160);

    // Edge case: single character 'z', reversed value 1, times position 1
    EXPECT_EQ(Solution().reverseDegree("z"), 1);

    // Edge case: single character 'a', reversed value 26, times position 1
    EXPECT_EQ(Solution().reverseDegree("a"), 26);
}
```
{% endraw %}

## Summary

As a weekly contest Q1, this problem has no algorithmic barrier and tests **careful translation of the specification**: getting both the reversed alphabet value and the 1-based index right. A reliable safeguard for pure simulation problems is verifying the formula against boundary cases—check `a` and `z` by hand (26 and 1), then verify the position multiplier on a minimal single-character example before submitting. The weighted-sum mental model also carries over to Excel column numbers and substring contribution problems.
