---
lang: en
author: SnailTowardThesun
title: "LeetCode No.234: Palindrome Linked List"
categories: LeetCode
tags: [Easy, Linked List, Array, HOT 100]
---

> Checking a palindrome means comparing symmetric positions. A singly linked list only traverses forward, so copying node values into an array gives direct index-based mirror comparisons without mutating the list.

## Problem

[LeetCode 234. Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/description/)

Difficulty: **Easy**

Given the head of a singly linked list `head`, return `True` if its sequence of values reads the same forward and backward, and `False` otherwise.

Constraints:

- The number of nodes is in `[1, 10^5]`.
- `0 <= Node.val <= 9`.
- Follow-up: solve in `O(n)` time and `O(1)` extra space. This post keeps the clean array-comparison approach using `O(n)` extra space.

### Examples

```text
Input:  head = [1,2,2,1]
Output: True

Input:  head = [1,2]
Output: False
```

## Approach

### Collect Values, Then Compare Symmetric Indices

1. Traverse the list from `head`, appending each node's value to an array `container`.
2. Let `n = len(container)`. For each index `i` in the first half, compare `container[i]` against `container[n - 1 - i]`.
3. Return `False` on the first mismatch; if all pairs match, return `True`.

For `[1, 2, 2, 1]`, checking pairs `(0, 3)` and `(1, 2)` both match, so it is a palindrome. For `[1, 2, 3, 1]`, the outer pair matches, but `(1, 2)` mismatches (`2 != 3`), returning `False`.

### Why Check Only the First Half

Every index `i` pairs with its mirror `n - 1 - i`, so checking past the midpoint only repeats comparisons. For even lengths, `range(n // 2)` covers every element; for odd lengths, the single center element trivially equals itself. This condition is both necessary and sufficient for a palindrome.

### Complexity Analysis

Let `n` be the number of nodes.

- **Time Complexity**: `O(n)` — one linear pass to collect values plus at most `n // 2` comparisons.
- **Extra Space Complexity**: `O(n)` to store all node values in the array.

To satisfy the `O(1)` extra-space follow-up, find the midpoint with fast/slow pointers, reverse the second half in place, compare both halves, and restore the second half before returning (including on early mismatch) if preserving the input list is required.

## Implementation

The repository reuses `ListNode` from `leetcode_common`; on LeetCode, use the platform-provided `ListNode`.

```python
from leetcode_common import ListNode


class Solution:
    def isPalindrome(self, head: ListNode | None) -> bool:
        container = []
        cur = head
        while cur is not None:
            container.append(cur.val)
            cur = cur.next

        n = len(container)
        for i in range(n // 2):
            if container[i] != container[n - 1 - i]:
                return False
        return True
```

### Code Walkthrough

- Palindromicity depends on node values, so we store and compare `cur.val` rather than node identity.
- `n - 1 - i` computes the mirror index of `i` for 0-based indexing.
- Even when an early mismatch returns immediately, building `container` already takes `O(n)` time.
- The implementation only reads `val` and `next`, leaving the original linked list completely untouched. For an empty list (outside problem constraints), the loop does not run and returns `True`.

## Test Cases

12 test cases cover the official examples, single node, two equal nodes, odd/even lengths, inner vs. outer mismatches, boundary values `0` and `9`, all-equal values, and an empty-list edge case, verifying both values and `next` pointers remain intact.

```python
from leetcode_common import build_list


def test_solution() -> None:
    solution = Solution()
    cases = [
        ([1, 2, 2, 1], True),  # Official example 1
        ([1, 2], False),  # Official example 2
        ([7], True),  # Single node
        ([1, 1], True),  # Two equal values
        ([1, 2, 1], True),  # Odd-length palindrome
        ([1, 2, 3], False),  # Odd-length non-palindrome
        ([1, 2, 3, 1], False),  # Outer matches, inner mismatches
        ([1, 2, 2, 3], False),  # Inner matches, outer mismatches
        ([0, 9, 9, 0], True),  # Min/max node values
        ([0, 0, 0, 0], True),  # All identical
        ([1, 2, 3, 2, 1], True),  # Multiple symmetric pairs
        ([], True),  # Extended edge case: empty sequence is a palindrome
    ]

    for values, expected in cases:
        head = build_list(values)
        before = []
        cur = head
        while cur is not None:
            before.append((cur, cur.val, cur.next))
            cur = cur.next

        assert solution.isPalindrome(head) is expected
        for node, value, next_node in before:
            assert node.val == value
            assert node.next is next_node
```

## Summary

- An array adds random access, reducing linked-list palindrome detection to mirror-index comparisons.
- Checking only `range(n // 2)` covers all pairs while naturally skipping the middle element of odd-length lists.
- This approach preserves the input list completely in `O(n)` time and `O(n)` extra space.
