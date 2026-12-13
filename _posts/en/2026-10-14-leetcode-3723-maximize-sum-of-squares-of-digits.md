---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3723: Maximize Sum of Squares of Digits"
categories: LeetCode
tags: [Medium, Greedy, Math]
---

> For the same sum of 10, `9 + 1` gives a sum of squares of 82 while `5 + 5` gives only 50—the convexity of the square function means "concentration" always beats "even distribution", which is the mathematical root of this greedy strategy.

## Problem

LeetCode 3723. Maximize Sum of Squares of Digits

Difficulty: **Medium**

You are given two **positive integers** `num` and `sum`. A positive integer `n` is **good** if it satisfies both of the following conditions:

1. The number of digits in `n` is **exactly** `num`.
2. The sum of digits in `n` is **exactly** `sum`.

The **score** of a **good** integer `n` is the **sum of squares** of its digits.

Return a string representing the **good** integer `n` that achieves the **maximum** score. If there are multiple possible answers, return the **largest** one among them. If no such good integer exists, return an empty string `""`.

### Examples

```
Input: num = 2, sum = 3
Output: "30"
Explanation: The good integers are 12, 21, and 30, with scores (sums of squared digits) of 5, 5, and 9, respectively.
             30 achieves the maximum score, so return "30".

Input: num = 2, sum = 17
Output: "98"
Explanation: The good integers are 89 and 98, both with score 8*8 + 9*9 = 145.
             Return the larger one, "98".

Input: num = 1, sum = 10
Output: ""
Explanation: No single-digit integer has a digit sum of 10, so return "".
```

## Approach

This is a constructive greedy problem whose key insight is that **the square function is convex**: when `a + b <= 9`, `a*a + b*b <= (a+b)*(a+b)`, meaning merging two digits into one larger digit never decreases—and strictly increases when both are positive—the sum of squares. Thus, for a fixed sum, the more "concentrated" the digits are, the larger the sum of squares.

1. **Infeasibility check**: The maximum possible digit sum of a `num`-digit integer is `9 * num`. If `9 * num < sum`, no good integer exists, so return `""`.
2. **Maximize the score**: By convexity, digits should be concentrated into `9`s as much as possible. The optimal multiset of digits consists of `sum / 9` nines, one remainder digit `sum % 9` (if non-zero), and `0`s for all remaining positions.
3. **Break ties by largest integer**: Arranging the same multiset of digits in descending order yields the largest number—`9`s first, then the remainder digit, then trailing `0`s.

Tracing `num = 2, sum = 17`:

```
sum / 9 = 1 -> place one '9'
sum % 9 = 8 -> place one '8'
Pad digits -> already 2 digits, no '0's needed
Result = "98"
```

Tracing `num = 2, sum = 3`:

```
sum / 9 = 0 -> no '9's
sum % 9 = 3 -> place one '3'
Pad with '0's to length 2 -> "30"
```

### Complexity Analysis

- **Time Complexity**: O(num), to construct the answer string of length `num`.
- **Space Complexity**: O(num), for the output string itself.

## Implementation

```cpp
class Solution {
public:
    string maxSumOfSquares(int num, int sum) {
        string ret = "";
        if (9 * num < sum) {
            return ret;
        }

        // Concentrate digits by convexity: place sum/9 copies of '9' first
        ret += string(sum / 9, '9');
        // Append the remainder digit if non-zero
        if (sum % 9 != 0) {
            ret += '0' + sum % 9;
        }
        // Pad remaining positions with '0' to reach exactly num digits
        ret += string(num - ret.size(), '0');

        return ret;
    }
};
```

### Code Walkthrough

- **Infeasibility guard**: `9 * num < sum` returns `""` early. Since `num` is at most 2 * 10^5, `9 * num` fits comfortably in `int`.
- **Three-part construction**: `sum / 9` nines + remainder digit + trailing zeros naturally produces descending order, satisfying the "largest among ties" requirement automatically.
- **Using `ret.size()`**: Computing the zero-padding count as `num - ret.size()` avoids an extra counter and seamlessly handles cases where the remainder is `0` or where `9`s already fill all `num` digits.

## Test Cases

```cpp
TEST(Daily, 3723) {
    Solution s;

    // Official Example 1: among 12, 21, and 30, 30 has the maximum sum of squares
    EXPECT_EQ("30", s.maxSumOfSquares(2, 3));

    // Official Example 2: 89 and 98 tie in score; return the larger 98
    EXPECT_EQ("98", s.maxSumOfSquares(2, 17));

    // Official Example 3: no 1-digit number can have a digit sum of 10
    EXPECT_EQ("", s.maxSumOfSquares(1, 10));

    // Edge case: sum = 9, no remainder digit, one '9' + one '0'
    EXPECT_EQ("90", s.maxSumOfSquares(2, 9));

    // Edge case: sum fills all digits with '9's
    EXPECT_EQ("999", s.maxSumOfSquares(3, 27));

    // Edge case: large num with small sum, '1' followed by trailing zeros
    EXPECT_EQ("10000", s.maxSumOfSquares(5, 1));
}
```

## Summary

1. The convexity of `x^2` is the core insight: for a fixed sum, concentrating values into `9`s maximizes the sum of squares.
2. The optimal answer is always `sum / 9` nines + remainder digit + trailing zeros, whose descending order simultaneously guarantees the largest value among ties.
3. Remember to check `9 * num < sum` for impossibility and skip the remainder digit when `sum` is an exact multiple of 9.
