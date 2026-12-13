---
lang: en
author: SnailTowardThesun
title: "LeetCode No.228: Summary Ranges"
categories: LeetCode
tags: [Easy, Array, Two Pointers]
---

> Range summarization is a daily operation in log analysis systems—merging discrete timestamps into contiguous intervals greatly reduces storage overhead and improves readability.

## Problem

LeetCode 228. Summary Ranges

Difficulty: **Easy**

You are given a **sorted unique** integer array `nums`. Return the **smallest sorted** list of ranges that **cover all the numbers in the array exactly**. That is, each element of `nums` is covered by exactly one of the ranges, and there is no integer `x` such that `x` is in one of the ranges but not in `nums`.

Each range `[a,b]` in the list should be output as:

- `"a->b"` if `a != b`
- `"a"` if `a == b`

### Examples

{% raw %}
```
Input: nums = [0,1,2,4,5,7]
Output: ["0->2","4->5","7"]
Explanation: The ranges are:
[0,2] --> "0->2"
[4,5] --> "4->5"
[7,7] --> "7"

Input: nums = [0,2,3,4,6,8,9]
Output: ["0","2->4","6","8->9"]
```
{% endraw %}

## Approach

### Two-Pointer Scan for Contiguous Segments

Since the array is sorted and contains no duplicates, contiguous segments have a clear property: **adjacent elements differ by 1**. We can partition the array into contiguous segments using two pointers:

1. The outer pointer `left` marks the start of the current segment.
2. The inner pointer `right` advances from `left + 1` as long as `nums[right] == nums[right-1] + 1`; as soon as the sequence breaks (the difference is not 1), it stops immediately.
3. Formatting the segment:
   - If `right` stopped past `left + 1` -> the segment length is greater than 1, so output `"start->end"`.
   - Otherwise, the segment contains only a single element, so output `"start"` directly.
4. Set `left = right` to begin the next segment.

Tracing `[0,1,2,4,5,7]`: `right` walks from index 1 to 3, sees `4 != 2+1`, and stops, outputting `"0->2"`; similarly, the next segment `4,5` outputs `"4->5"`; the final `7` stands alone and outputs `"7"`.

### Complexity Analysis

- **Time Complexity**: O(n), as each element is visited only once.
- **Space Complexity**: O(1), excluding the output array.

## Implementation

```cpp
class Solution {
   public:
    vector<string> summaryRanges(vector<int> &nums) {
        vector<string> ret;

        int left = 0;
        while (left < nums.size()) {
            string tmp = to_string(nums[left]);
            int right = left + 1;
            while (right < nums.size()) {
                if (nums[right] != nums[right - 1] + 1) {
                    break;
                }
                right++;
            }

            if (right > left + 1) {
                tmp += "->";
                tmp += to_string(nums[right - 1]);
            }
            ret.push_back(tmp);
            left = right;
        }

        return ret;
    }
};
```

### Code Walkthrough

- **Where `right` stops matters**: When the inner loop exits, `nums[right]` is already non-contiguous, so the last element of the segment is `nums[right - 1]`—make sure to use `right - 1` as the endpoint.
- **Single-element check**: `right > left + 1` means the segment "extended at least once"; otherwise it is an isolated element. These two branches cover all cases.
- **Concatenation with `to_string`**: Convert numbers directly to strings and append them, avoiding more verbose formatting such as `sprintf`.

## Test Cases

{% raw %}
```cpp
TEST(top150, 228) {
    Solution s;
    // Mixed contiguous segments and isolated points
    vector<int> nums{0, 1, 2, 4, 5, 7};
    auto ret = s.summaryRanges(nums);
    EXPECT_EQ(ret.size(), 3);
    EXPECT_EQ(ret[0], "0->2");
    EXPECT_EQ(ret[1], "4->5");
    EXPECT_EQ(ret[2], "7");
}
```
{% endraw %}

## Summary

1. In a sorted unique array, a difference of 1 defines contiguity.
2. When `right` breaks, step back by one to get the segment end; segments of length 1 output a single element.
3. Single-pass O(n) scan where both pointers traverse the array once.

## Supplement: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source, synced to `cplusplus/questions/228.cpp`.

{% raw %}
```cpp
using namespace std;

class Solution {
   public:
    vector<string> summaryRanges(vector<int>& nums) {
        vector<string> ret;

        int left = 0;
        while (left < nums.size()) {
            string tmp = to_string(nums[left]);
            int right = left + 1;
            while (right < nums.size()) {
                if (nums[right] != nums[right - 1] + 1) {
                    break;
                }
                right++;
            }

            if (right > left + 1) {
                tmp += "->";
                tmp += to_string(nums[right - 1]);
            }
            ret.push_back(tmp);
            left = right;
        }

        return ret;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from earlier snippets above, treat this section as the canonical version.
- Key comments from the source (if any) are preserved to help cross-reference variable meanings and edge-case handling.
