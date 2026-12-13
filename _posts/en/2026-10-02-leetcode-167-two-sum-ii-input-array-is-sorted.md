---
lang: en
author: SnailTowardThesun
title: "LeetCode No.167: Two Sum II - Input Array Is Sorted"
categories: LeetCode
tags: [Medium, Array, Two Pointers]
---

> Unsorted arrays rely on a hash table, while sorted arrays rely on two pointers—the sorted order reduces space from O(n) to O(1), and the solution is guaranteed to be unique.

## Problem

LeetCode 167. Two Sum II - Input Array Is Sorted

Difficulty: **Medium**

Given a 1-indexed array of integers `numbers` sorted in non-decreasing order and a target value `target`, find two numbers such that they add up to `target` and return their 1-indexed indices. The answer is guaranteed to be unique.

### Examples

```
Input: numbers = [2,7,11,15], target = 9
Output: [1,2]
```

## Approach

### Opposite-Direction Two Pointers

- Sum equals `target`: return the current two pointers (note the problem requires 1-indexed positions).
- Sum less than `target`: move the left pointer right to increase the sum.
- Sum greater than `target`: move the right pointer left to decrease the sum.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        int pre = 0, last = numbers.size() - 1;
        while (pre < last) {
            int sum = numbers[pre] + numbers[last];
            if (sum == target) {
                return vector<int>{pre + 1, last + 1};  // 1-indexed as required by the problem
            }
            if (sum < target) pre++;
            else last--;
        }
        return {};
    }
};
```

### Code Walkthrough

- The source file's test uses 0-indexed return values; when submitting to LeetCode, use the `+1` 1-indexed version.

## Test Cases

```cpp
TEST(top150, 167) {
    Solution s;
    auto numbers = vector<int>{2, 7, 11, 15};
    auto ret = s.twoSum(numbers, 9);
    EXPECT_EQ(ret[0], 1);
    EXPECT_EQ(ret[1], 2);
}
```

## Summary

1. Use two pointers on the sorted array to converge linearly toward the target.
2. Saves space compared to the hash table approach.
3. Remember the 1-indexed requirement when submitting.

## Supplement: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source code, synced to `cplusplus/questions/167.cpp`.

{% raw %}
```cpp
#include <vector>

using namespace std;

class Solution {
   public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        vector<int> result;
        int pre = 0, last = numbers.size() - 1;
        while (pre < last) {
            if (numbers[pre] + numbers[last] == target) {
                return vector<int>{pre, last};
            }

            if (numbers[pre] + numbers[last] < target) {
                pre++;
            } else {
                last--;
            }
        }

        return result;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source file; if it differs from the earlier snippet above, treat this section as the canonical version.
- Key comments from the source code (if any) are preserved to clarify variable meanings and boundary handling.
