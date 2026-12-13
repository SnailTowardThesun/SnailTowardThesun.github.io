---
lang: en
author: SnailTowardThesun
title: "LeetCode No.50: Pow(x, n)"
categories: LeetCode
tags: [Medium, Math, Recursion]
---

> Fast exponentiation halves the exponent and squares the base at every step, computing the n-th power in O(log n) time; for negative exponents, compute with the positive exponent first and take the reciprocal.

## Problem

LeetCode 50. Pow(x, n)

Difficulty: **Medium**

Implement `x` raised to the power `n`, where `n` is an integer (possibly negative).

### Examples

```
Input: x = 2.0, n = 10    Output: 1024.0
Input: x = 2.1, n = 3     Output: 9.261
Input: x = 2.0, n = -2    Output: 0.25
```

## Approach

### Recursive Fast Exponentiation

1. Always square the base: `x → x * x`, and halve the exponent: `n → n / 2`.
2. When the exponent is odd, multiply by an extra `x`: `x^n = (x²)^(n/2) × x`.
3. For negative exponents, compute using `|n|` first and take the reciprocal at the end.
4. Base case: `n = 0` returns `1`.

### Complexity Analysis

- **Time Complexity**: O(log n).
- **Space Complexity**: O(log n) for the recursion stack; O(1) for an iterative version.

## Implementation

```cpp
class Solution {
public:
    double myPow(double x, int n) {
        if (n == 0) return 1;
        if (n == 1) return x;
        int exp = n < 0 ? -n : n;
        double result = exp % 2 == 0
                            ? myPow(x * x, exp / 2)
                            : myPow(x * x, exp / 2) * x;
        return n < 0 ? 1 / result : result;
    }
};
```

### Code Walkthrough

- Note that negating `INT_MIN` overflows `int`; a strict implementation can use `long long` or an iterative approach.

## Test Cases

```cpp
TEST(Daily, 50) {
    Solution s;
    EXPECT_NEAR(s.myPow(2.0, 10), 1024.0, 0.0001);
    EXPECT_NEAR(s.myPow(2.0, -2), 0.25, 0.0001);
}
```

## Summary

1. Halving and squaring reduces the number of multiplications to O(log n).
2. Odd exponents multiply by an extra `x`.
3. Take the reciprocal at the end for negative exponents, watching out for boundary overflow.
