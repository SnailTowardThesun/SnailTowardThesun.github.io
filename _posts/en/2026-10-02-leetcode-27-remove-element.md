---
lang: en
author: SnailTowardThesun
title: "LeetCode No.27: Remove Element"
categories: LeetCode
tags: [Easy, Array, Two Pointers]
---

> Since element order may change, there is no need to shift elements with fast/slow pointers—swap elements equal to `val` with the back of the array, essentially tossing unwanted elements to the end.

## Problem

LeetCode 27. Remove Element

Difficulty: **Easy**

Given an integer array `nums` and an integer `val`, remove all occurrences of `val` in `nums` in-place and return the new length. Use O(1) extra space; the order of the elements may be changed.

### Examples

```
Input: nums = [3,2,2,3], val = 3
Output: 2, with the first two elements being 2,2

Input: nums = [0,1,2,2,3,0,4,2], val = 2
Output: 5, with the first five elements containing 0,1,3,0,4 (in any order)
```

## Approach

### Swap-with-Back

1. `target` tracks how many occurrences of `val` have been found (the count of elements moved to the back).
2. Scan the valid range `[0, size - target)`: when the current element equals `val`, increment `target`, swap it with the element at `size - target` (the end of the valid range), and do not advance `i` (the newly swapped-in value must also be checked).
3. Otherwise, advance `i`.
4. Finally, `size - target` is the new length.

### Complexity Analysis

- **Time Complexity**: O(n), as every step either advances `i` or shrinks the valid range.
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int target = 0;
        for (int i = 0; i < (int)nums.size() - target; ) {
            if (nums[i] == val) {
                target += 1;
                swap(nums[i], nums[nums.size() - target]);
            } else {
                i++;
            }
        }
        return nums.size() - target;
    }
};
```

### Code Walkthrough

- Do not increment `i` after swapping: the element swapped in from the back might also equal `val` and must be checked again.
- The loop bound `size - target` shrinks as more occurrences of `val` are moved to the back.

## Test Cases

```cpp
TEST(TOP150, No27_RemoveElement) {
    Solution solution;
    vector<int> nums{3, 2, 2, 3};
    int k = solution.removeElement(nums, 3);
    EXPECT_EQ(k, 2);
}
```

## Summary

1. When element order is allowed to change, swapping with the back is more direct than overwriting via shifts;
2. Keep `i` unchanged after a swap so no `val` swapped from the back is missed;
3. O(n) time and O(1) space.

## Supplement: Top 150 C++ Implementation

Below is the implementation from the current Top 150 source code, synced to `cplusplus/questions/27.cpp`.

{% raw %}
```cpp
#include <vector>

using namespace std;

class Solution {
   public:
    int remove_element(vector<int>& nums, int val) {
        int target = 0;

        for (auto i = 0; i < nums.size() - target;) {
            if (nums[i] == val) {
                target += 1;
                std::swap(nums[i], nums[nums.size() - target]);
            } else {
                i++;
            }
        }

        return nums.size() - target;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from the earlier version above, this section reflects the current version.
- Key comments from the source code (if any) are preserved to make it easy to cross-reference variable meanings and boundary handling.
