---
lang: en
author: SnailTowardThesun
title: "LeetCode No.141: Linked List Cycle"
categories: LeetCode
tags: [Easy, Linked List, Two Pointers, HOT 100]
---

> On a circular track, two runners moving in the same direction at different speeds will eventually meet again. Applying this chase with fast and slow pointers to a linked list detects a cycle using only two node references.

## Problem

[LeetCode 141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/description/)

Difficulty: **Easy**

Given `head`, the head of a linked list, determine if the linked list has a cycle in it—that is, whether following `next` pointers can reach the same node again. Return `True` if there is a cycle, or `False` otherwise.

Internally, the judge uses `pos` to denote the `0`-indexed node that the tail's `next` pointer is connected to (`-1` if there is no cycle). Note that `pos` is only used to construct the test list and is not passed as a parameter.

Constraints:

- The number of the nodes in the list is in the range `[0, 10^4]`.
- `-10^5 <= Node.val <= 10^5`.
- `pos` is `-1` or a valid index in the linked list.
- Follow-up: Can you solve it using `O(1)` (constant) extra memory?

### Examples

```text
Input: head = [3,2,0,-4], pos = 1
Output: True
Explanation: There is a cycle in the linked list, where the tail connects to the 1st node (0-indexed).

Input: head = [1,2], pos = 0
Output: True
Explanation: There is a cycle in the linked list, where the tail connects to the 0th node.

Input: head = [1], pos = -1
Output: False
```

## Approach

### One Step at a Time vs. Two Steps at a Time

Initialize both `slow` and `fast` at `head`. In each iteration:

1. Advance `slow` by one step along `next`.
2. If `fast.next` exists, advance `fast` by two steps; otherwise set `fast = None` to indicate reaching the end.
3. If both pointers now reference the same non-null node, return `True`.

As soon as either pointer reaches `None`, the loop terminates and returns `False`. The meeting check must happen after moving the pointers; otherwise, because both start at `head`, an acyclic list would be falsely flagged as cyclic.

Tracing Example 1 by node index:

| Step | slow | fast |
|---|---|---|
| Initial | 0 | 0 |
| 1 | 1 | 2 |
| 2 | 2 | 1 |
| 3 | 3 | 3 |

They meet at index `3` on step 3, confirming a cycle. Note that the meeting point is not necessarily the cycle entry; this problem only asks whether a cycle exists.

### Why They Are Guaranteed to Meet

If there is no cycle, the chain of `next` pointers ends at `None`, so `fast` reaches the end and the algorithm terminates with `False`.

If there is a cycle, both pointers eventually enter it. Suppose the cycle length is `L`. In each round, `fast` moves one step more than `slow`, so their relative distance inside the cycle changes by `1` per step. Modulo `L`, their relative offset reaches `0` in at most `L` iterations, meaning both pointers land on the exact same node.

### Complexity Analysis

Let `n` be the number of distinct nodes reachable from `head`.

- Time complexity: `O(n)`. If a cycle exists, entering the cycle and catching up inside it both take linear steps; if not, the traversal ends in linear time.
- Extra space complexity: `O(1)`, using only two pointer variables.

## Implementation

The repository imports a shared `ListNode`; when submitting on LeetCode, use the platform-provided node definition.

```python
from leetcode_common import ListNode


class Solution:
    def hasCycle(self, head: ListNode | None) -> bool:
        slow, fast = head, head

        while slow is not None and fast is not None:
            slow = slow.next

            if fast.next is not None:
                fast = fast.next.next
            else:
                fast = None

            if slow == fast and slow is not None and fast is not None:
                return True
        return False
```

### Code Walkthrough

- Checking `fast.next` ensures `fast.next.next` never dereferences `None`; the loop condition already guarantees `fast` itself is non-null.
- Requiring both pointers to be non-null when comparing prevents treating two `None` references as a meeting inside a cycle.
- Since `ListNode` does not override `__eq__`, `==` checks object identity; two nodes with the same value are not the same node.
- Only local pointer variables are updated, leaving the original list's values and links untouched.

## Test Cases

The 12 test cases cover the official examples, an empty list, a single-node self-loop, a cycle at the head, a cycle entry in the middle, a tail self-loop, even- and odd-length acyclic lists, and duplicate-value scenarios.

The tests store references in a node array and connect the tail according to `pos`. For cyclic lists, never call `to_list` (which walks until `None`) or print a representation that depends on it, as that would never terminate.

```python
from leetcode_common import ListNode


def test_solution() -> None:
    solution = Solution()
    # (node values, index tail connects to, expected cycle result)
    cases = [
        ([3, 2, 0, -4], 1, True),  # Official example 1
        ([1, 2], 0, True),  # Official example 2
        ([1], -1, False),  # Official example 3
        ([], -1, False),  # Empty list
        ([1], 0, True),  # Single-node self-loop
        ([1, 2], -1, False),  # Even-length acyclic list
        ([7, 7, 7], -1, False),  # Separate nodes with duplicate values must not be treated as a cycle
        ([1, 2, 3, 4], 0, True),  # Cycle starts at head
        ([1, 2, 3, 4], 2, True),  # Acyclic prefix followed by a short cycle
        ([1, 2, 3, 4], 3, True),  # Tail self-loop
        ([1, 2, 3, 4, 5], -1, False),  # Odd-length acyclic list
        ([7, 7, 7], 1, True),  # Duplicate values with an actual cycle
    ]

    for values, pos, expected in cases:
        nodes = [ListNode(value) for value in values]
        for i in range(len(nodes) - 1):
            nodes[i].next = nodes[i + 1]
        if pos >= 0:
            nodes[-1].next = nodes[pos]
        head = nodes[0] if nodes else None

        # Save structure via the finite node array; never call to_list on cyclic lists.
        before = [(node, node.val, node.next) for node in nodes]
        assert solution.hasCycle(head) is expected
        for node, value, next_node in before:
            assert node.val == value
            assert node.next is next_node
```

## Summary

- Fast and slow pointers detect cycles via their speed difference in `O(n)` time and `O(1)` extra space.
- Comparison is based on non-null object identity; duplicate values do not indicate a cycle.
- Use a finite node collection when building and verifying cyclic tests to avoid infinite list traversals.
