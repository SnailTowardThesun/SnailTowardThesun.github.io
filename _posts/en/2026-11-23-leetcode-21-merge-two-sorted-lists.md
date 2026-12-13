---
lang: en
author: SnailTowardThesun
title: "LeetCode No.21: Merge Two Sorted Lists"
categories: LeetCode
tags: [Easy, Linked List, Two Pointers, HOT 100]
---

> Merging two sorted linked lists is also the combine step of linked-list merge sort. Rewiring each node's `next` reference stitches the two sorted chains together in constant extra space.

## Problem

Given the heads of two singly linked lists sorted in non-decreasing order, splice their existing nodes into a single sorted linked list and return its head. Either list may be empty; each list has at most 50 nodes with values in `[-100, 100]`. [LeetCode 21. Merge Two Sorted Lists (Easy)](https://leetcode.com/problems/merge-two-sorted-lists/description/)

### Examples

```text
list1 = [1, 2, 4], list2 = [1, 3, 4]  →  [1, 1, 2, 3, 4, 4]
list1 = [],        list2 = []         →  []
list1 = [],        list2 = [0]        →  [0]
```

## Approach

At any step, each list's current head holds the smallest remaining node in that list. Comparing the two heads and appending the smaller one to the result fixes the next node in sorted order. Only the chosen list's pointer advances, while the other list's candidate remains for the next comparison.

Tracing the first example with labels `A` and `B` for the two lists: initially both heads have value `1`, and our tie-breaking rule picks `1(A)`. Next, `A`'s candidate is `2` while `B`'s is still `1`, so `1(B)` is chosen. Continuing this way produces:

```text
1(A) → 1(B) → 2(A) → 3(B) → 4(A) → 4(B)
```

Once one list is exhausted, all remaining nodes in the other list are already sorted and greater than or equal to the last appended node, so we simply attach them in order. If either input list is empty upfront, return the other list's head directly.

### Complexity Analysis

Let `m` and `n` be the lengths of the two lists. Each node is visited once for `O(m + n)` time, and merging uses only one dummy node plus a constant number of pointers for `O(1)` extra space.

## Implementation

```python
from leetcode_common import ListNode


class Solution:
    def mergeTwoLists(self, list1: ListNode | None, list2: ListNode | None) -> ListNode | None:
        if list1 is None:
            return list2
        if list2 is None:
            return list1

        root = ListNode(0)
        cur_r, cur_1, cur_2 = root, list1, list2
        while cur_1 is not None and cur_2 is not None:
            if cur_1.val > cur_2.val:
                cur_r.next = cur_2
                cur_2 = cur_2.next
            else:
                cur_r.next = cur_1
                cur_1 = cur_1.next
            cur_r = cur_r.next

        while cur_1 is not None:
            cur_r.next = cur_1
            cur_1 = cur_1.next
            cur_r = cur_r.next

        while cur_2 is not None:
            cur_r.next = cur_2
            cur_2 = cur_2.next
            cur_r = cur_r.next

        return root.next
```

### Code Walkthrough

`root` is a dummy node preceding the merged head, and `cur_r` tracks the current tail of the merged list. Assigning `cur_r.next = cur_2` attaches the second list's candidate node directly; we then advance `cur_2` and move `cur_r` forward. Choosing from the first list works identically. Returning `root.next` guarantees every node in the output comes directly from the input lists.

## Test Cases

The test below checks interleaved merging using object identity (`is`): both `1`-valued nodes are preserved in order, and the `3`-valued node remains the tail.

```python
tail = ListNode(3)
left = ListNode(1, tail)
right = ListNode(1)
head = Solution().mergeTwoLists(left, right)

assert head is left
assert left.next is right
assert right.next is tail
assert tail.next is None
```

## Summary

Two input pointers track the smallest unmerged node of each list. Selecting one node per step splices all original nodes into a single non-decreasing list in linear time and constant extra space.
