---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2784: Check if Array is Good"
categories: LeetCode
tags: [Easy, Array]
---

> The concept of a "well-ordered" array has wide applications in computer science, such as verifying data integrity and checking password strength.

## Problem

LeetCode 2784. Check if Array is Good

Difficulty: **Easy**

You are given an integer array `nums`. We consider an array **good** if it is a permutation of an array `base[n]`.

`base[n]` is defined as `[1, 2, ..., n - 1, n, n]` (in other words, it is an array of length `n + 1` which contains `1` to `n - 1` exactly once, plus two occurrences of `n`). For example, `base[1] = [1, 1]` and `base[3] = [1, 2, 3, 3]`.

Return `true` if the given array is good, otherwise return `false`.

### Examples

```text
Example 1:
Input: nums = [1, 3, 3, 2]
Output: true
Explanation: Since the maximum element of the array is 3, the only candidate n for which this array could be a permutation of base[n], is n = 3. It can be seen that nums is a permutation of base[3] = [1, 2, 3, 3]. So the answer is true.

Example 2:
Input: nums = [2, 1, 3]
Output: false
Explanation: Since the maximum element of the array is 3, the only candidate n for which this array could be a permutation of base[n], is n = 3. However, nums has length 3, while base[3] has length 4, so it cannot be a permutation.

Example 3:
Input: nums = [1, 1]
Output: true
Explanation: Since the maximum element of the array is 1, n = 1. The array is a permutation of base[1] = [1, 1].

Example 4:
Input: nums = [3, 4, 4, 1, 2, 1]
Output: false
Explanation: Since the maximum element of the array is 4, n = 4. However, nums has length 6, while base[4] has length 5, so it cannot be a permutation.
```

## Approach

We can use a frequency counting approach to determine whether the array is good.

### Core Idea

1. **Count Frequencies**: Count the occurrences of each element in the array.
2. **Verify Conditions**:
   - The largest element (`n`) must appear exactly 2 times.
   - For every `i` (`1 <= i < n`), each element must appear exactly 1 time.
3. **Return Result**: If all conditions above are satisfied, return `true`; otherwise, return `false`.

### Algorithm Walkthrough

Taking `nums = [1, 3, 3, 2]` from Example 1:

```text
Step 1: Determine n
n = nums.size() - 1 = 4 - 1 = 3

Step 2: Count frequencies
cnt[1] = 1
cnt[2] = 1
cnt[3] = 2

Step 3: Verify conditions
Check cnt[3] == 2? Yes, cnt[3] = 2 ✓
Check cnt[1] == 1? Yes, cnt[1] = 1 ✓
Check cnt[2] == 1? Yes, cnt[2] = 1 ✓

Final result: true
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    bool isGood(vector<int>& nums) {
        int n = nums.size() - 1;
        vector<int> cnt(201);

        for (int x : nums) {
            ++cnt[x];
        }

        if (cnt[n] != 2) {
            return false;
        }

        for (int i = 1; i < n; ++i) {
            if (cnt[i] != 1) {
                return false;
            }
        }

        return true;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Determine `n`**: `n = nums.size() - 1`, because a good array has length `n + 1`.
2. **Initialize the count array**: Create a vector of size 201 (given `nums[i] <= 200` in the problem constraints).
3. **Count occurrences**: Traverse the array and tally the frequency of each element.
4. **Verify the maximum element**: Check whether `cnt[n]` equals 2.
5. **Verify the remaining elements**: Check whether every `i` (`1 <= i < n`) appears exactly once.

### Complexity Analysis

- **Time Complexity**: O(n), as we only need a single pass through the array.
- **Space Complexity**: O(n) (or O(1) bounded by the fixed value range), requiring an auxiliary array of size 201 to store counts.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2784) {
    Solution s;

    EXPECT_TRUE(s.isGood({1, 3, 3, 2}));
    EXPECT_FALSE(s.isGood({2, 1, 3}));
    EXPECT_TRUE(s.isGood({1, 1}));
    EXPECT_FALSE(s.isGood({3, 4, 4, 1, 2, 1}));
}
```
{% endraw %}

## Summary

The key to this problem is understanding the definition of a "good" array. Using frequency counting, we can verify whether the array meets all criteria in O(n) time. While straightforward, this problem exercises fundamental array-validation techniques that are widely useful in practice.
