---
lang: en
author: SnailTowardThesun
title: "LeetCode No.202: Happy Number"
categories: LeetCode
tags: [Easy, Hash Table, Two Pointers]
---

> Fast and slow pointer cycle detection originates from Floyd's cycle-finding algorithm, which is equally useful for detecting cycles in linked lists and repeating sequences.

## Problem

LeetCode 202. Happy Number

Difficulty: **Easy**

Write an algorithm to determine if a number `n` is a **happy number**.

A **happy number** is a number defined by the following process:

- Starting with any positive integer, replace the number by the sum of the squares of its digits.
- Repeat the process until the number equals 1 (where it will stay), or it **loops endlessly in a cycle** which does not include 1.
- Those numbers for which this process ends in 1 are happy.

Return `true` if `n` is a happy number, and `false` if not.

### Examples

```
Input: n = 19
Output: true
Explanation:
1² + 9² = 82
8² + 2² = 68
6² + 8² = 100
1² + 0² + 0² = 1

Input: n = 2
Output: false
Explanation: The sum of squares loops endlessly through 4, 16, 37, 58, 89, 145, 42, 20.
```

## Approach

### Fast and Slow Pointers (Floyd's Cycle Detection)

The challenge lies in "looping endlessly": for unhappy numbers, the sequence of digit-square sums enters a cycle, so naive simulation never terminates.

Key insight: **the structure of the digit-square sum sequence is isomorphic to a linked list**—`helper(n)` acts as the `next` pointer. The sequence either terminates at 1 (a list ending at 1) or enters a cycle (a cyclic list). The classic algorithm for cycle detection in a linked list is fast and slow pointers:

1. `slow` advances one step at a time (calling `helper` once), while `fast` advances two steps at a time (calling `helper` twice).
2. If the sequence converges to 1: the digit-square sum of 1 is still 1, so `fast` and `slow` meet at 1.
3. If the sequence has a cycle: `fast` will catch up to `slow` inside the cycle.
4. When they meet, checking `slow == 1` distinguishes the two cases.

Tracing `n = 2`: the sequence `2 -> 4 -> 16 -> 37 -> 58 -> 89 -> 145 -> 42 -> 20 -> 4` forms a cycle; the fast and slow pointers meet inside the cycle at a value other than 1, returning `false`.

### Complexity Analysis

- **Time Complexity**: O(log n), as the digit-square sum drops rapidly (any large number drops below three digits within a step or two), and cycle detection takes a bounded number of steps.
- **Space Complexity**: O(1), using only two pointer variables (compared to O(log n) storage for the hash set approach).

## Implementation

```cpp
class Solution {
   public:
    bool isHappy(int n) {
        int fast = n;
        int slow = n;

        auto helper = [](int n) {
            int sum = 0;

            while (n > 0) {
                int d = n % 10;
                sum = sum + d * d;
                n = n / 10;
            }

            return sum;
        };

        do {
            slow = helper(slow);
            fast = helper(fast);
            fast = helper(fast);
        } while (fast != slow);

        return slow == 1;
    }
};
```

### Code Walkthrough

- **`do-while` instead of `while`**: Initially `fast == slow`, so a `while` loop would execute zero times; `do-while` ensures both pointers advance before comparing.
- **Lambda as `next`**: `helper` has an empty capture list and purely computes the sum of squared digits, semantically acting as a linked list's `next` pointer.
- **No hash set needed**: Compared to tracking seen numbers in a `set`, fast and slow pointers reduce space complexity from O(log n) to O(1).

## Test Cases

```cpp
TEST(top150, 202) {
    Solution s;
    auto n = 19;
    auto ret = s.isHappy(n);
    EXPECT_EQ(ret, true);
}
```

## Summary

1. Digit-square sum sequence = implicit linked list; endless loop = cycle -> apply Floyd's cycle detection directly.
2. Use `do-while` to handle the equal initial values of `fast` and `slow`.
3. O(log n) time and O(1) space, outperforming the hash set approach.
