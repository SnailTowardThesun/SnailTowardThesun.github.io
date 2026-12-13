---
lang: en
author: SnailTowardThesun
title: "LeetCode No.148: Sort List"
categories: LeetCode
tags: [Medium, Linked List, Merge Sort, Divide and Conquer]
---

> For arrays, quicksort often beats merge sort thanks to in-place partitioning; on linked lists, the tables turn—without random access, partitioning loses its pivot advantage, whereas merge sort advances sequentially and merges in place just by rewiring pointers, needing no auxiliary array at all.

## Problem

LeetCode 148. Sort List

Difficulty: **Medium**

Given the `head` of a linked list, return the list after sorting it in **ascending order**.

**Follow up:** Can you sort the linked list in `O(n log n)` time and `O(1)` memory (i.e. constant space)?

Constraints: The number of nodes in the list is in the range `[0, 5 * 10^4]`; `-10^5 <= Node.val <= 10^5`.

### Examples

```text
Input: head = [4,2,1,3]
Output: [1,2,3,4]

Input: head = [-1,5,3,4,0]
Output: [-1,0,3,4,5]

Input: head = []
Output: []
```

## Approach

### Why Merge Sort

Merge sort is the natural algorithm for sorting a linked list: since linked lists do not support random access, quicksort's core operation—picking a pivot by index and partitioning from both ends—doesn't apply. Merge sort, by contrast, only moves forward via `next`. Better yet, while array merge sort requires an `O(n)` auxiliary array, merging linked lists simply rewires pointers, taking `O(1)` extra space—leaving only the recursion stack.

### Three-Step Process

1. **Split**: Use fast and slow pointers to find the midpoint. `slow` advances one step every two iterations so that when `fast` reaches the end, `slow` stops right at the last node of the first half. Setting `slow.next = None` splits the list in two.
2. **Recurse**: Sort the left and right halves independently with `doSort` until each sublist has length <= 1 (already sorted).
3. **Merge**: Use a dummy node and two pointers, attaching the smaller node at each step, and appending whichever sublist remains once the other is exhausted.

### The n = 2 Pitfall in Fast/Slow Splitting

The easiest place to go wrong is splitting. If `fast` and `slow` start at the same node and `slow` advances every two steps, then for `n = 2`, `slow` stops at the **second** node. Cutting after it leaves the entire list on the left and `None` on the right, causing `doSort` to recurse infinitely on the exact same input. The fix is one line: **give `fast` a one-step head start** (`fast = head.next`). That keeps `slow` one step behind, producing clean splits for every size: `n = 2 -> 1 + 1`, `n = 3 -> 2 + 1`, `n = 4 -> 2 + 2`, `n = 5 -> 3 + 2`.

### Complexity Analysis

Time complexity is `O(n log n)`: each level of merging traverses `n` nodes across `log n` levels. Space complexity is `O(log n)` due to the recursion call stack. To meet the `O(1)` space follow-up, switch to **bottom-up** iterative merge sort—merging sublists of length 1, then 2, 4, and so on—to eliminate recursion.

## Implementation

```python
from leetcode_common import ListNode


class Solution:
    def sortList(self, head: ListNode | None) -> ListNode | None:

        def doSort(head):
            if head is None or head.next is None:
                return head

            # Find midpoint with fast/slow pointers: fast starts one step ahead, slow advances once every two steps
            slow = head
            fast = head.next
            step = 0
            while fast is not None:
                fast = fast.next
                if step > 0:
                    step = 0
                    slow = slow.next
                else:
                    step += 1
            pre_slow = slow.next  # Head of the right half
            slow.next = None      # Cut the list to terminate the left half

            sort_pre = doSort(head)
            sort_last = doSort(pre_slow)

            # Merge two sorted sublists using a dummy node and two pointers
            pp = sort_pre
            lp = sort_last

            ret = ListNode()
            pr = ret

            while pp is not None and lp is not None:
                if pp.val < lp.val:
                    pr.next = pp
                    pp = pp.next
                else:
                    pr.next = lp
                    lp = lp.next

                pr = pr.next
            while pp is not None:
                pr.next = pp
                pp = pp.next
                pr = pr.next
            while lp is not None:
                pr.next = lp
                lp = lp.next
                pr = pr.next

            return ret.next

        return doSort(head)
```

### Code Walkthrough

- **`fast = head.next` ensures correctness**: Guarantees that when `n = 2`, `slow` stops at the first node and splits cleanly in the middle; starting both at `head` leaves the entire list in the left half and triggers a `RecursionError`.
- **`step` toggle counter**: Alternating `step` between `0` and `1` advances `slow` once for every two moves of `fast`—equivalent to the classic `fast = fast.next.next` stride, while stepping one node per loop iteration.
- **`pr = pr.next` must follow every `pr.next = ...`**: Otherwise `pr` remains stuck on the dummy node and overwrites `ret.next` on every iteration, losing previously attached nodes.
- **Dummy node `ret`**: Since the merged head isn't known upfront, a sentinel node unifies attaching the first node with all subsequent nodes, and we simply return `ret.next`.

## Test Cases

```python
# Official examples + empty list
assert to_list(solution.sortList(build_list([4, 2, 1, 3]))) == [1, 2, 3, 4]
assert to_list(solution.sortList(build_list([-1, 5, 3, 4, 0]))) == [-1, 0, 3, 4, 5]
assert solution.sortList(build_list([])) is None

# Single element, sorted, reversed, two elements, and duplicates
assert to_list(solution.sortList(build_list([1]))) == [1]
assert to_list(solution.sortList(build_list([5, 4, 3, 2, 1]))) == [1, 2, 3, 4, 5]
assert to_list(solution.sortList(build_list([2, 1]))) == [1, 2]  # n=2: split pitfall
assert to_list(solution.sortList(build_list([3, 1, 2, 3, 1]))) == [1, 1, 2, 3, 3]
```

The full test suite also stress-tests near-constraint inputs: 5,000 fixed-seed random values cross-checked against Python's built-in `sorted`, plus 1,000 identical nodes (duplicate stress)—precisely the scales that reliably expose infinite-split loops and dropped nodes.

## Summary

- Merge sort is ideal for linked lists: lacking random access rules out quicksort, while pointer rewiring makes merging use zero auxiliary array space.
- Always give `fast` a one-step head start when splitting with fast/slow pointers, or `n = 2` will split into the full list and recurse infinitely.
- Advancing `pr` immediately after attaching a node and using a dummy node to unify head handling is the standard pattern for linked-list merging.
