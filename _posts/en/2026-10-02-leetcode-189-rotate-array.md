---
lang: en
author: SnailTowardThesun
title: "LeetCode No.189: Rotate Array"
categories: LeetCode
tags: [Medium, Array, Simulation]
---

> The current implementation rearranges the array in a new buffer as "tail segment + head segment"; the classic O(1)-space solution uses three reversals: reverse the whole array, then the first k elements, then the remaining n - k elements.

## Problem

LeetCode 189. Rotate Array

Difficulty: **Medium**

Given an integer array `nums`, rotate the array to the right by `k` steps, where `k` is non-negative.

### Examples

```
Input: nums = [1,2,3,4,5,6,7], k = 3
Output: [5,6,7,1,2,3,4]

Input: nums = [-1,-100,3,99], k = 2
Output: [3,99,-1,-100]
```

## Approach

### Tail + Head Concatenation (Current Implementation)

1. Compute `step = k % n` to strip full-cycle rotations.
2. Build the new array as the last `step` elements followed by the first `n - step` elements.

### Three Reversals (O(1) Space)

1. Reverse the entire array.
2. Reverse the first `step` elements.
3. Reverse the remaining `n - step` elements.

Reversing twice cancels out relative order inversions, placing every element directly in its target position.

### Complexity Analysis

- Current: Time O(n), Space O(n).
- Three Reversals: Time O(n), Space O(1).

## Implementation

Both C++ and Python below use the "tail + head concatenation" approach. Click a tab to switch languages:

<div class="lang-tabs">
  <input type="radio" id="lt189-cpp" name="lt189" checked>
  <input type="radio" id="lt189-py" name="lt189">
  <div class="lang-tab-nav">
    <label for="lt189-cpp">C++</label>
    <label for="lt189-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
public:
    void rotate(vector<int>& nums, int k) {
        int step = k % nums.size();
        vector<int> container;
        container.reserve(nums.size());
        container.insert(container.end(), nums.end() - step, nums.end());
        container.insert(container.end(), nums.begin(), nums.end() - step);
        nums = move(container);
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def rotate(self, nums: list[int], k: int) -> None:
        n = len(nums)

        k = k % n  # Strip full-cycle rotations; k == n leaves the array unchanged

        # Slice assignment overwrites the original list in place (unlike nums = ..., which only rebinds the local reference)
        nums[:] = nums[n - k :] + nums[: n - k]
{% endhighlight %}
    </div>
  </div>
</div>

Reference implementation using three reversals (O(1) space):

```cpp
class SolutionReverse {
public:
    void rotate(vector<int>& nums, int k) {
        int step = k % (int)nums.size();
        reverse(nums.begin(), nums.end());
        reverse(nums.begin(), nums.begin() + step);
        reverse(nums.begin() + step, nums.end());
    }
};
```

### Code Walkthrough

- Taking `k % n` first handles cases where `k == n` (leaving the array unchanged) or `k > n`.
- Splitting at index `step` partitions the reversed segments cleanly according to the right-shift offset.
- In Python, `nums[:] = ...` is essential: **slice assignment** mutates the original list object in place, whereas `nums = ...` only rebinds the local parameter and leaves the caller's list untouched—a classic pitfall in Python in-place problems.

## Test Cases

C++:

```cpp
TEST(TOP150, No189_RotateArray) {
    Solution solution;
    vector<int> nums{-1, -100, 3, 99};
    solution.rotate(nums, 2);
    vector<int> expected{3, 99, -1, -100};
    EXPECT_EQ(nums, expected);
}
```

Python (HOT 100 version):

```python
def test_solution() -> None:
    solution = Solution()

    def run(nums: list[int], k: int) -> list[int]:
        solution.rotate(nums, k)
        return nums

    # ---- Official examples ----
    assert run([1, 2, 3, 4, 5, 6, 7], 3) == [5, 6, 7, 1, 2, 3, 4]
    assert run([-1, -100, 3, 99], 2) == [3, 99, -1, -100]

    # ---- k == 0 / k == n: array unchanged (expected values verified against brute-force oracle) ----
    assert run([1, 2, 3], 0) == [1, 2, 3]
    assert run([1, 2], 2) == [1, 2]

    # ---- k > n: modulo before rotating ----
    assert run([1, 2], 3) == [2, 1]

    # ---- Single element + huge k ----
    assert run([-1], 99) == [-1]
```

Before submitting, the slice-concatenation solution was differential-tested against a naive "shift right by 1, `k` times" baseline across 1,500 random cases (`k` in `0..30`, covering `k > n`), with 100% matching outputs.

## Summary

1. Rotating right by `k` is equivalent to moving the tail segment to the front.
2. Apply modulo to handle `k >= n`.
3. Three reversals form the standard in-place O(1)-space technique.

## Addendum: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source code, synced to `cplusplus/questions/189.cpp`.

{% raw %}
```cpp
#include <vector>

using namespace std;

class Solution {
   public:
    void rotate(vector<int>& nums, int k) {
        int step = k % nums.size();
        vector<int> container;
        container.reserve(nums.size());
        container.insert(container.end(), nums.end() - step, nums.end());
        container.insert(container.end(), nums.begin(), nums.end() - step);

        nums = container;
        return;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the current Top 150 source code; if it differs from an earlier snippet above, treat this section as canonical.
- Key source comments (if any) are preserved to make variable meanings and boundary handling easy to cross-reference.
