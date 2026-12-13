---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2161: Partition Array According to Given Pivot"
categories: LeetCode
tags: [Medium, Array, Two Pointers]
---

> The two-pointer technique is a common approach for array partitioning problems, allowing multiple operations to be completed in a single pass.

## Problem

LeetCode 2161. Partition Array According to Given Pivot

Difficulty: **Medium**

You are given a 0-indexed integer array `nums` and an integer `pivot`. Rearrange `nums` such that the following conditions are satisfied:

1. Every element less than `pivot` appears before every element greater than `pivot`.
2. Every element equal to `pivot` appears in between the elements less than and greater than `pivot`.
3. The relative order of the elements less than `pivot` and the elements greater than `pivot` is maintained.

Return `nums` after the rearrangement.

### Examples

```
Example 1:
Input: nums = [9,12,5,10,14,3,10], pivot = 10
Output: [9,5,3,10,10,12,14]
Explanation:
The elements less than 10 are [9, 5, 3], which appear at the beginning of the array in their original order.
The elements equal to 10 are [10, 10], which appear in the middle.
The elements greater than 10 are [12, 14], which appear at the end of the array in their original order.

Example 2:
Input: nums = [-3,4,3,2], pivot = 2
Output: [-3,2,4,3]
```

## Approach

This problem can be solved using the two-pointer technique, which is both efficient and intuitive.

### Core Idea

1. Create a result array initialized entirely with `pivot`.
2. Use two pointers: `pre` fills elements less than `pivot` from front to back, while `last` fills elements greater than `pivot` from back to front.
3. Finally, reverse the portion containing elements greater than `pivot` to preserve their relative order.

### Step-by-Step Walkthrough

Taking Example 1 as an illustration:

```
Input: nums = [9,12,5,10,14,3,10], pivot = 10

Step 1: Initialize the result array
ret = [10,10,10,10,10,10,10]
pre = 0, last = 6

Step 2: Traverse the original array
Process 9:  < pivot, place at ret[0], pre = 1
Process 12: > pivot, place at ret[6], last = 5
Process 5:  < pivot, place at ret[1], pre = 2
Process 10: == pivot, skip
Process 14: > pivot, place at ret[5], last = 4
Process 3:  < pivot, place at ret[2], pre = 3
Process 10: == pivot, skip

At this point, ret = [9,5,3,10,14,12,10]

Step 3: Reverse the portion greater than pivot
Reverse from last + 1 = 5 to the end: [12,10] → [10,12]

Final result: [9,5,3,10,10,12,14]
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    vector<int> pivotArray(vector<int> &nums, int pivot) {
        int pre = 0;
        int last = nums.size() - 1;
        vector<int> ret(nums.size(), pivot);
        for (int i = 0; i < nums.size(); i++) {
            if (nums[i] > pivot) {
                ret[last--]=nums[i];
            } else if (nums[i] < pivot) {
                ret[pre++]=nums[i];
            }
        }

        // reverse last
        std::reverse(ret.begin() + last+1, ret.end());

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Initialize the result array**: Same size as `nums`, filled with `pivot`.
2. **Two-pointer traversal**:
   - `pre` starts at `0`, and `last` starts at `nums.size() - 1`.
   - Elements less than `pivot` are placed at `pre`, then `pre` advances forward.
   - Elements greater than `pivot` are placed at `last`, then `last` moves backward.
3. **Reverse the elements greater than `pivot`**: Restores their original relative order.

### Complexity Analysis

- **Time Complexity**: O(n), requiring two passes over the array (one to populate, one to reverse).
- **Space Complexity**: O(n), for the extra array storing the result.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2161) {
    Solution s;
    vector<int> nums{9, 12, 5, 10, 14, 3, 10};
    int pivot = 10;
    auto ret = s.pivotArray(nums, pivot);
    EXPECT_EQ(ret[0], 9);
}
```
{% endraw %}

## Summary

This is a classic array partitioning problem. By using two pointers, we can rearrange the array cleanly and efficiently. The key takeaways are:
1. Initializing the result array with `pivot` eliminates the need to handle elements equal to `pivot` separately.
2. Using two pointers from both ends separates elements smaller and larger than `pivot` in one pass.
3. Reversing the trailing segment restores the relative order of elements greater than `pivot`.

This approach is clear, easy to understand, and runs in O(n) time, making it well-suited for array partitioning problems of this kind.
