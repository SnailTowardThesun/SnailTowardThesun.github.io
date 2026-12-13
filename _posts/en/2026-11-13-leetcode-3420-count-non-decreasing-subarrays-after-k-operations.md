---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3420: Count Non-Decreasing Subarrays After K Operations"
categories: LeetCode
tags: [Hard, Monotonic Stack, Sliding Window, Queue]
---

> Adding a new element from right to left can only raise smaller values to its right; tracking equal-height segments in a deque lets us handle both left-side merges and right-side shrinking to count valid subarrays in linear time.

## Problem

LeetCode 3420. Count Non-Decreasing Subarrays After K Operations

Difficulty: **Hard**

You are given an array `nums` of `n` integers and an integer `k`. For each subarray of `nums`, you can apply **at most** `k` operations, where each operation increments any element in the subarray by 1 (each subarray is independent; modifications are not persisted). Return the number of subarrays that can be made **non-decreasing** after at most `k` operations.

Constraints:

- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`
- `1 <= k <= 10^9`

### Examples

```text
Input: nums = [6,3,1,2,4,4], k = 7
Output: 17
Explanation: Out of all 21 subarrays, only [6,3,1], [6,3,1,2], [6,3,1,2,4], and [6,3,1,2,4,4]
(with costs 8, 12, 14, and 16 exceeding 7) cannot be made non-decreasing, so 21 - 4 = 17.
```

```text
Input: nums = [6,3,1,3,6], k = 4
Output: 12
```

## Approach

### Transformation 1: Minimum Cost for a Single Subarray

Each operation performs `+1` on an element. The optimal way to make a subarray non-decreasing is to **raise every element from left to right up to the prefix maximum to its left**. Letting `mx(i) = max(nums[l..i])`, the cost is `Σ (mx(i) - nums[i])` (the left endpoint itself costs 0).

Why is this optimal? Any valid final sequence must be pointwise `≥` the prefix maxima (by induction), so this cost is both a lower bound and achievable. For example, `[6,3,1,2]` is raised to `[6,6,6,6]` at cost `3 + 5 + 4 = 12`.

### Transformation 2: Reverse the Sliding Window Direction

Updating the cost forward (fixing the right end and moving the left end rightward) is awkward—removing a prefix maximum on the left alters the heights of an entire suffix of elements behind it. The trick is to **scan in reverse**:

- As the left endpoint `i` moves from right to left, the right endpoint `j` only moves monotonically to the left;
- When a new element `num` enters from the left, it forces all adjusted elements to its right that are smaller than `num` to rise up to `num`—so **the cost never decreases as the window expands leftward**, making two pointers valid.

### Transformation 3: Monotonic Deque for the Adjusted Window Shape

Store `(value, count)` segments in a deque where the **back is the left end of the window (insertion side)** and the **front is the right end (shrinking side)**, with values non-decreasing from back to front (matching the adjusted array left to right):

- **Push** (`num` enters on the left): any back segments with `value < num` must be raised to `num`—pop them one by one, add `(num - value) * count` to `cost`, and push the merged `(num, total_count)` segment onto the back;
- **Pop** (shrink from the right while `cost > k`): the rightmost element was raised to the `front` segment's value, so refund `front_val - nums[j]`, decrement that segment's count (popping if it hits 0), and do `j -= 1`.

After shrinking for each left endpoint `i`, add `j - i + 1` (the number of valid right endpoints).

### Dry Run 1 (`nums = [6,3,1,2,4,4], k = 7`)

| `i` | Window after push (adjusted) | `cost` | `j` after shrink | Count added |
|-----|------------------------------|--------|------------------|-------------|
| 5 | `[4]` | 0 | 5 | 1 |
| 4 | `[4,4]` | 0 | 5 | 2 |
| 3 | `[2,4,4]` | 0 | 5 | 3 |
| 2 | `[1,2,4,4]` | 0 | 5 | 4 |
| 1 | `[3,3,3,4,4]` (`1,2` raised to `3`) | 3 | 5 | 5 |
| 0 | `[6,6,6,6,6,6]` (`+9+2+2`) | 16 → shrink 4 times down to 3 | 1 | 2 |

Total: `1 + 2 + 3 + 4 + 5 + 2 = 17` ✓.

### Complexity Analysis

- Time complexity: `O(n)`—each outer iteration pushes one segment and each segment is merged/popped from the back at most once; `j` moves left at most `n` times in total.
- Space complexity: `O(n)`.
- Overflow safety: `cost` can reach roughly `10^5 × 10^9 = 10^14`, and the answer up to `n(n+1)/2 ≈ 5×10^9`—safe with Python arbitrary-precision integers, but requires `long long` in C++.

## Implementation

```python
from collections import deque


class Solution:
    def countNonDecreasingSubarrays(self, nums: list[int], k: int) -> int:
        ans = 0
        cost = 0
        # (adjusted_value, count_of_elements): back is window left (new elements enter),
        # front is window right (evicted when over budget); non-decreasing from back to front
        dq: deque[tuple[int, int]] = deque()

        j = len(nums) - 1
        for i in range(len(nums) - 1, -1, -1):
            num = nums[i]
            count = 1
            # New element enters from the left: raise all smaller back segments up to num
            while dq and dq[-1][0] < num:
                next_num, next_count = dq.pop()
                count += next_count
                cost += (num - next_num) * next_count
            dq.append((num, count))

            # Over budget: shrink the window from the right
            while cost > k:
                right_num, right_count = dq.popleft()
                cost -= right_num - nums[j]
                j -= 1
                if right_count > 1:
                    dq.appendleft((right_num, right_count - 1))

            ans += j - i + 1

        return ans
```

### Code Walkthrough

- The deque stores the **adjusted shape** of the window rather than raw values: equal-height runs created by merges are stored as `(value, count)`. Using `< num` allows adjacent equal-value segments to coexist; insertions merge by segment, while shrinking removes one element at a time;
- Pushing pops smaller segments from the back (as they are forced upward), while shrinking refunds from the front (`front_val - original_val`)—both ends have distinct roles, which is why a **deque** is required;
- Merging via `count`: the new element and all segments it raises share the same final value, so they collapse into one segment for future rounds;
- Integer overflow is a hidden pitfall in C++: both `cost` and `ans` exceed 32-bit integers and need `long long`.

## Test Cases

Covers both official examples, single element, already non-decreasing with `k=0`, strictly decreasing with `k=0`, all equal, and huge budget:

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official example 1: 4 of 21 subarrays exceed budget, 21 - 4 = 17 ----
    assert solution.countNonDecreasingSubarrays([6, 3, 1, 2, 4, 4], 7) == 17

    # ---- Official example 2 ----
    assert solution.countNonDecreasingSubarrays([6, 3, 1, 3, 6], 4) == 12

    # ---- Minimal size: single element costs 0 ----
    assert solution.countNonDecreasingSubarrays([5], 1) == 1

    # ---- Already non-decreasing: all subarrays are free ----
    assert solution.countNonDecreasingSubarrays([1, 2, 3, 4], 0) == 10

    # ---- Strictly decreasing + k=0: only single-element subarrays ----
    assert solution.countNonDecreasingSubarrays([4, 3, 2, 1], 0) == 4

    # ---- All equal: all subarrays valid with k=0 ----
    assert solution.countNonDecreasingSubarrays([2, 2, 2], 0) == 6

    # ---- Huge budget: every subarray is valid ----
    assert solution.countNonDecreasingSubarrays([6, 3, 1, 2, 4, 4], 10**9) == 21
```

Before submission, I cross-checked 2,000 random test cases against a naive O(n²) baseline (computing each subarray's prefix-max cost individually), and all results matched the monotonic deque solution.

## Summary

- Three layered transformations: minimum cost = raise to prefix maxima → reverse window is monotonic → monotonic deque maintains the adjusted segments;
- Pushing from the back (popping and raising smaller segments) and shrinking from the front (refunding individual elements) gives O(1) amortized work per element and O(n) total time;
- The Hard difficulty lies in the formulation rather than code length: spotting that optimal increments match prefix maxima is gate one, and reversing the sliding window is gate two.
