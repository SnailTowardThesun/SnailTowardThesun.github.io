---
lang: en
author: SnailTowardThesun
title: "LeetCode No.160: Intersection of Two Linked Lists"
categories: LeetCode
tags: [Easy, Linked List, Hash Table, HOT 100]
---

> Once two acyclic singly linked lists share a node, they share every subsequent node as well, because a node has only one `next` reference. Intersection is about object identity—identical values alone do not mean two lists intersect.

## Problem

[LeetCode 160. Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/description/)

Difficulty: **Easy**

Given the heads of two singly linked lists `headA` and `headB` with no cycles, return the first node at which the two lists intersect. If the two linked lists have no intersection at all, return `None`. Both linked lists must retain their original structure after the function returns.

Here, intersection requires two references to point to the **same node object**. Even if both lists contain the exact same sequence of values, they do not intersect if they are built from distinct nodes.

Constraints:

- The number of nodes of `listA` is `m` and `listB` is `n`, where `1 <= m, n <= 3 * 10^4`.
- `1 <= Node.val <= 10^5`, and there are no cycles anywhere in the entire linked structure.
- The judge constructs the lists using `intersectVal`, `listA`, `listB`, `skipA`, and `skipB`, where `skipA` and `skipB` are the counts of nodes before the intersection, though the function itself only receives the two head nodes.
- Follow-up: Could you write a solution that runs in `O(m+n)` time and uses only `O(1)` extra memory? This post keeps the hash-set solution using `O(m)` extra space.

### Examples

```text
Example 1:
A = [4,1,8,4,5], B = [5,6,1,8,4,5]
After skipping 2 nodes in A and 3 nodes in B, they share the tail [8,4,5].
Output: Reference to the shared node with value 8.

Example 2:
A = [1,9,1,2,4], B = [3,2,4]
After skipping 3 nodes in A and 1 node in B, they share the tail [2,4].
Output: Reference to the shared node with value 2.

Example 3:
A = [2,6,4], B = [1,5], with completely separate nodes.
Output: None.
```

## Approach

### Record List A First, Then Scan List B

1. Traverse from `headA` and add each node object to a set `set_a`.
2. Traverse from `headB` and check whether the current node is already in `set_a`.
3. Return the current node on the first match; if the traversal reaches the end without a match, return `None`.

In Example 1, node `1` in B's prefix and node `1` in A are two separate objects, so there is no match. When the scan reaches the shared node `8`, that exact object is in `set_a`, so it is returned.

### Why the First Match Is the Intersection

`set_a` contains every node in A, so a node in B hits the set if and only if it also belongs to A. Because B is scanned from its head, the first hit must be the start of the shared tail. Two acyclic singly linked lists cannot diverge after intersecting, so this is indeed the first common node required by the problem.

The algorithm only reads `next` references and never mutates either list.

### Complexity Analysis

Let `m` and `n` be the lengths of A and B respectively.

- Time complexity: `O(m+n)`, assuming `O(1)` average time for hash-set insertions and lookups.
- Extra space complexity: `O(m)`, as the set stores references to A's nodes without copying them.

To meet the follow-up space constraint, two pointers can start at `headA` and `headB` and switch to the other list's head upon reaching the end. Swapping paths cancels out the difference in unique prefix lengths, so both pointers meet at the intersection node or `None` using `O(1)` extra space.

## Implementation

The repository reuses `ListNode` from `leetcode_common`; when submitting on LeetCode, use the platform-provided `ListNode`.

```python
from leetcode_common import ListNode


class Solution:
    def getIntersectionNode(self, headA: ListNode | None, headB: ListNode | None) -> ListNode | None:
        set_a = set()
        cur = headA
        while cur is not None:
            set_a.add(cur)  # Store node objects, not cur.val
            cur = cur.next
        cur = headB
        while cur is not None:
            if cur in set_a:
                return cur
            cur = cur.next
        return None
```

### Code Walkthrough

- **Store node references**: Storing `cur.val` instead would falsely treat two separate nodes with the same value as an intersection.
- **Object identity**: `ListNode` in this repository does not override `__eq__` or `__hash__`, so the set distinguishes nodes by object identity. The tests also use `is` to verify the exact returned object.
- **Return immediately**: The first hit is the intersection; continuing the loop would advance into later nodes of the shared tail.
- **Empty lists**: Although the constraints guarantee length at least 1, this implementation handles `None` naturally, which the tests cover as an extra edge case.

## Test Cases

When building test cases, the shared tail is created once and both independent prefixes are linked to that same tail object. Calling `build_list` twice to build two full lists would produce two disjoint sets of nodes and would not model an intersection.

The 12 test cases below cover the three problem examples, separate lists with identical values, identical heads, one head inside the other list, intersection at the tail node only, and empty lists. Each case also verifies that all node values and `next` pointers remain intact before and after the call.

```python
from leetcode_common import ListNode, build_list


def test_solution() -> None:
    solution = Solution()
    # (unique prefix of A, unique prefix of B, shared tail)
    cases = [
        ([4, 1], [5, 6, 1], [8, 4, 5]),
        ([1, 9, 1], [3], [2, 4]),
        ([2, 6, 4], [1, 5], []),
        ([1, 2, 3], [1, 2, 3], []),
        ([], [], [7]),
        ([], [1, 2], [3, 4]),
        ([1, 2], [], [3, 4]),
        ([1, 2], [3], [9]),
        ([1], [1], []),
        ([], [1], []),
        ([1], [], []),
        ([], [], []),
    ]

    def prepend(values: list[int], tail: ListNode | None) -> ListNode | None:
        for value in reversed(values):
            tail = ListNode(value, tail)
        return tail

    for prefix_a, prefix_b, common in cases:
        shared = build_list(common)
        head_a = prepend(prefix_a, shared)
        head_b = prepend(prefix_b, shared)

        before = []
        for head in (head_a, head_b):
            cur = head
            while cur is not None:
                before.append((cur, cur.val, cur.next))
                cur = cur.next

        assert solution.getIntersectionNode(head_a, head_b) is shared
        for node, value, next_node in before:
            assert node.val == value
            assert node.next is next_node
```

## Summary

- Linked list intersection is determined by node object identity, not by node values or value sequences.
- Recording A in a set and scanning B returns the start of the shared tail on the first match.
- Tests must construct truly shared node objects and verify that the original lists are left unmodified.
