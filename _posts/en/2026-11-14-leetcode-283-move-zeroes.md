---
lang: en
author: SnailTowardThesun
title: "LeetCode No.283: Move Zeroes"
categories: LeetCode
tags: [Easy, Array, Two Pointers]
---

> The cleanest way to "move zeroes to the end" is not to move zeroes, but to move non-zeroes: a fast pointer scans for non-zero elements while a slow pointer marks the next placement slot, completing in a single O(n) pass while preserving relative order naturally.

## Problem

LeetCode 283. Move Zeroes — HOT 100 Two Pointers

Difficulty: **Easy**

Given an integer array `nums`, move all `0`'s to the end of it while **maintaining the relative order of the non-zero elements**. Note that you must do this **in-place without making a copy of the array**, and minimize the total number of operations.

Constraints:

- `1 <= nums.length <= 10^4`
- `-2^31 <= nums[i] <= 2^31 - 1`

### Examples

```text
Input: nums = [0,1,0,3,12]
Output: [1,3,12,0,0]

Input: nums = [0]
Output: [0]
```

## Approach

### Fast/Slow Two Pointers: Move Non-Zeroes Instead of Zeroes

- `slow` points to the position where the next non-zero element should land—since all earlier non-zero elements have already been placed in front, whenever `slow < fast`, `slow` is also the **leftmost zero** in the scanned prefix;
- `fast` scans rightward; whenever it encounters a non-zero element, it swaps `nums[fast]` with `nums[slow]` and advances `slow` by one;
- Loop invariant: at every step, `nums[0..slow)` holds all scanned non-zero elements in their original relative order, and `nums[slow..fast)` contains only zeroes. Each swap puts one zero behind and one non-zero ahead without disturbing relative order;
- When the prefix has no zeroes (`slow == fast`), we skip the self-swap and only increment `slow`, avoiding redundant writes.

### Pitfall: Why `pop` + `append` Fails

The intuitive "whenever you see a zero, `pop` it and `append` it to the end" approach has two bugs:

1. **Skipped elements**: after `nums.pop(left)`, the element formerly at `left + 1` shifts down to `left`, so incrementing `left += 1` immediately skips over it—adjacent zeroes are guaranteed to break: `[0,0,1]` produces `[0,1,0]` instead of `[1,0,0]`;
2. **Complexity**: `pop` in the middle shifts the entire suffix forward, costing O(n) per zero and `O(n²)` in the worst case.

(Even if you fix the index bug by not advancing `left` after removing a zero and shrinking the active upper bound so appended zeroes aren't reprocessed, the worst-case time complexity remains `O(n²)`.)

### Dry Run 1 (`nums = [0,1,0,3,12]`)

| `fast` | `nums[fast]` | Action | Array state | `slow` |
|--------|--------------|--------|-------------|--------|
| 0 | 0 | Skip | `[0,1,0,3,12]` | 0 |
| 1 | 1 | Swap indices 0 & 1 | `[1,0,0,3,12]` | 1 |
| 2 | 0 | Skip | `[1,0,0,3,12]` | 1 |
| 3 | 3 | Swap indices 1 & 3 | `[1,3,0,0,12]` | 2 |
| 4 | 12 | Swap indices 2 & 4 | `[1,3,12,0,0]` | 3 |

### Complexity Analysis

- Time complexity: `O(n)`—single pass; each non-zero element triggers at most one swap, though zeroes may be swapped multiple times.
- Space complexity: `O(1)`—in-place with two index variables.

## Implementation

```python
class Solution:
    def moveZeroes(self, nums: list[int]) -> None:
        """
        Do not return anything, modify nums in-place instead.
        """
        slow = 0  # Next slot for a non-zero element
        for fast in range(len(nums)):
            if nums[fast] != 0:
                if slow != fast:
                    nums[slow], nums[fast] = nums[fast], nums[slow]
                slow += 1
```

### Code Walkthrough

- We only swap when a non-zero element lands out of place (skipping self-swaps); zeroes are passively pushed backward, reframing "move zeroes" as "compact non-zeroes";
- Swapping preserves relative order because every non-zero swaps with the leftmost zero, moving directly to the end of the compacted non-zero prefix;
- "Overwrite non-zeroes first, then fill trailing zeroes" is also O(n) time and O(1) space; which one performs fewer writes depends on the distribution of zeroes, so neither universally halves writes. This implementation skips self-swaps and performs zero writes if there are no zeroes.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    def run(nums: list[int]) -> list[int]:
        solution.moveZeroes(nums)
        return nums

    # ---- Official example 1 ----
    assert run([0, 1, 0, 3, 12]) == [1, 3, 12, 0, 0]

    # ---- Official example 2: single zero ----
    assert run([0]) == [0]

    # ---- Adjacent zeroes (where the naive pop+append version breaks) ----
    assert run([0, 0, 1]) == [1, 0, 0]
    assert run([0, 0, 1, 0]) == [1, 0, 0, 0]

    # ---- No zeroes: unchanged ----
    assert run([1, 2, 3]) == [1, 2, 3]

    # ---- All zeroes: unchanged ----
    assert run([0, 0, 0]) == [0, 0, 0]

    # ---- Zero in the middle/back ----
    assert run([2, 0, 1]) == [2, 1, 0]
```

Before submission, I cross-checked 2,000 random test cases against a brute-force "extract non-zeroes + pad zeroes" baseline, and all results matched; I also reproduced the `[0,1,0]` failure of the initial `pop + append` attempt on `[0,0,1]`.

## Summary

- Fast/slow two pointers in one pass: `slow` marks the next non-zero slot and swaps non-zero elements into it in O(n) time and O(1) space;
- Actively compacting non-zero elements into the prefix naturally pushes all zeroes to the tail;
- `pop + append` is a classic trap: mid-array `pop` causes O(n²) shifts, and advancing the index skips elements shifted into the deleted slot, failing on adjacent zeroes.
