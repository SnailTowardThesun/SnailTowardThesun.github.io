---
lang: en
author: SnailTowardThesun
title: "LeetCode No.206: Reverse Linked List"
categories: LeetCode
tags: [Easy, Linked List, Array, HOT 100]
---

> A singly linked list only stores forward `next` references, so it cannot be traversed backward by index like an array. Staging node values in an array makes reversing straightforward at the cost of linear extra space.

## Problem

[LeetCode 206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/description/)

Difficulty: **Easy**

Given the head of a singly linked list `head`, reverse the list and return the reversed list.

Constraints:

- The number of nodes is in `[0, 5000]`.
- `-5000 <= Node.val <= 5000`.
- Follow-up: reverse the list both iteratively and recursively.

This post uses the **collect values and rebuild in reverse** approach. The returned list consists of newly allocated nodes while the original list remains untouched, taking `O(n)` time and `O(n)` extra space.

### Examples

```text
Input:  head = [1,2,3,4,5]
Output: [5,4,3,2,1]

Input:  head = [1,2]
Output: [2,1]

Input:  head = []
Output: []
```

## Approach

### Stage Traversal Values in an Array

Walk from `head` along `next`, appending each node's value into `container`. Once traversal finishes, `container` holds the values in the original list order.

Call `container.reverse()` to reverse the array in place. This reorders only the array, leaving all original list links unchanged.

### Rebuild Using a Dummy Node

Allocate a dummy node `ret` and point `cur` at the current tail of the new list. For each value in the reversed array:

1. Create a new `ListNode` with the value and attach it to `cur.next`.
2. Advance `cur` to the newly created node.

Finally return `ret.next`, skipping the sentinel dummy node.

Tracing `[1, 2, 3]`:

```text
Collect values: container = [1, 2, 3]
Reverse array:  container = [3, 2, 1]
Build result:   dummy -> 3 -> 2 -> 1 -> None
Return:         node 3
```

After reversing, the `k`-th entry in `container` is the `k`-th value from the end of the original list, so chaining them in order yields the exact reversed value sequence. For an empty input list, `container` is empty, the loop does not execute, and `ret.next` naturally stays `None`.

### Complexity Analysis

Let `n` be the number of nodes.

- **Time Complexity**: `O(n)` — collecting, reversing the array, and rebuilding are each linear.
- **Extra Space Complexity**: `O(n)` — even excluding the output list, the temporary array holds `n` values (`list.reverse()` itself is in-place `O(1)`).
- Including the newly allocated output list still keeps total space at `O(n)`.

If reusing original nodes is desired, an in-place iterative reversal with `prev`, `cur`, and a temporary `next` pointer reduces extra space to `O(1)` while mutating the original nodes' links.

## Implementation

The repository imports `leetcode_common.ListNode`; on LeetCode, use the platform-provided `ListNode` definition.

```python
from leetcode_common import ListNode


class Solution:
    def reverseList(self, head: ListNode | None) -> ListNode | None:
        container = []
        cur = head
        while cur is not None:
            container.append(cur.val)
            cur = cur.next

        container.reverse()

        ret = ListNode(0)  # Dummy node to unify empty-list and head handling
        cur = ret
        for i in container:
            cur.next = ListNode(i)
            cur = cur.next

        return ret.next
```

### Code Walkthrough

- `container` stores values only, and `ListNode(i)` allocates fresh nodes, so the output shares no nodes with the input.
- `list.reverse()` mutates the list in place and returns `None` — never assign its return value back to `container`.
- The dummy node's `0` value is skipped on return, so legitimate `0` values in the input are preserved normally.
- Duplicates, negatives, and zeros require no special cases because only value order changes.

## Test Cases

The 9 test cases below cover the official examples, empty list, single node, duplicates, signed values, zero, min/max bounds, and palindromes, verifying both reversed values and that the returned nodes are fresh while the original list stays intact.

```python
from leetcode_common import ListNode, build_list


def test_solution() -> None:
    solution = Solution()
    cases = [
        ([1, 2, 3, 4, 5], [5, 4, 3, 2, 1]),
        ([1, 2], [2, 1]),
        ([], []),
        ([7], [7]),
        ([2, 2, 2], [2, 2, 2]),
        ([-2, 0, 3], [3, 0, -2]),
        ([-5000, 5000], [5000, -5000]),
        ([1, 2, 1, 2], [2, 1, 2, 1]),
        ([1, 2, 3, 2, 1], [1, 2, 3, 2, 1]),
    ]

    for values, expected in cases:
        head = build_list(values)
        before = []
        cur = head
        while cur is not None:
            before.append((cur, cur.val, cur.next))
            cur = cur.next
        original_nodes = {node for node, _, _ in before}

        result = solution.reverseList(head)
        cur = result
        for value in expected:
            assert cur is not None
            assert cur.val == value
            assert cur not in original_nodes
            cur = cur.next
        assert cur is None

        for node, value, next_node in before:
            assert node.val == value
            assert node.next is next_node
```

Checking `cur is None` after consuming all expected values simultaneously verifies length, tail termination, and absence of accidental cycles.

## Summary

- Collecting values into an array, reversing it, and rebuilding gives a clear, non-destructive reversal.
- A dummy node unifies empty-list and first-node insertion.
- The trade-off is `O(n)` extra space to keep the input list unmodified; in-place pointer reversal achieves `O(1)` extra space.
