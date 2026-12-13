---
lang: en
author: SnailTowardThesun
title: "LeetCode No.169: Majority Element"
categories: LeetCode
tags: [Easy, Array, Hash Table]
---

> The current implementation counts frequencies with a hash table; the most elegant solution is the Boyer-Moore Voting Algorithm—canceling out pairs of distinct elements leaves the majority element standing in O(1) space.

## Problem

LeetCode 169. Majority Element

Difficulty: **Easy**

Given an array `nums` of size `n`, return the majority element—the element that appears more than `n / 2` times. You may assume that the array is non-empty and the majority element always exists.

### Examples

```
Input: [3,2,3]             Output: 3
Input: [2,2,1,1,1,2,2]     Output: 2
```

## Approach

### Hash Table Counting (Current Implementation)

Count occurrences of each element and return immediately once any count exceeds `n / 2`.

### Boyer-Moore Voting Algorithm (Optimal)

1. Maintain a `candidate` and its net vote `count`.
2. Whenever `count == 0`, pick the current element as the new `candidate`.
3. If the current element equals `candidate`, increment `count`; otherwise decrement `count`.
4. Because the majority element has more votes than all other elements combined, it is guaranteed to survive as `candidate` after all cancellations.

Since a majority element is guaranteed to exist here, no second verification pass is needed (otherwise, a second scan would be required to confirm its count exceeds `n / 2`).

### Complexity Analysis

- Hash Table (current): Time O(n), Space O(n).
- Boyer-Moore Voting: Time O(n), Space O(1).

## Implementation

```cpp
// Current implementation
class Solution {
public:
    int majorityElement(vector<int>& nums) {
        unordered_map<int, int> candidate;
        for (int i : nums) {
            candidate[i]++;
            if (candidate[i] > (int)nums.size() / 2) return i;
        }
        return -1;
    }
};
```

Boyer-Moore Voting reference implementation:

```cpp
class SolutionVoting {
public:
    int majorityElement(vector<int>& nums) {
        int candidate = nums[0], count = 1;
        for (int i = 1; i < (int)nums.size(); i++) {
            if (count == 0) {
                candidate = nums[i];
                count = 1;
            } else if (nums[i] == candidate) {
                count++;
            } else {
                count--;
            }
        }
        return candidate;
    }
};
```

## Test Cases

```cpp
TEST(TOP150, No169_MajorityElement) {
    Solution solution;
    vector<int> nums{3, 2, 3};
    EXPECT_EQ(3, solution.majorityElement(nums));
}
```

## Summary

1. Hash table counting is straightforward and supports early return.
2. Boyer-Moore Voting exploits the majority cancellation property to achieve optimal O(1) space.
3. Add a verification pass if a majority element is not guaranteed.

## Addendum: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source code, synced to `cplusplus/questions/169.cpp`.

{% raw %}
```cpp
#include <vector>

using namespace std;

class Solution {
   public:
    int majorityElement(vector<int>& nums) {
        unordered_map<int, int> candidate;
        for (auto i : nums) {
            candidate[i]++;
            if (candidate[i] > nums.size() / 2) {
                return i;
            }
        }

        return -1;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the current Top 150 source code; if it differs from an earlier snippet above, treat this section as canonical.
- Key source comments (if any) are preserved to make variable meanings and boundary handling easy to cross-reference.
