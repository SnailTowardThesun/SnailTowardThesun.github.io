---
lang: en
author: SnailTowardThesun
title: "LeetCode No.23: Merge k Sorted Lists"
categories: LeetCode
tags: [Hard, Linked List, Heap, Divide and Conquer]
---

> A min-heap continuously tracks the smallest current node across all k lists; popping one and pushing its successor gives the canonical k-way merge.

## Problem

LeetCode 23. Merge k Sorted Lists

Difficulty: **Hard**

You are given an array of `k` linked-lists `lists`, each linked-list is sorted in ascending order. Merge all the linked-lists into one sorted linked-list and return it.

### Examples

```
Input: lists = [[1,4,5],[1,3,4],[2,6]]
Output: [1,1,2,3,4,4,5,6]
```

## Approach

### Approach 1: K-Way Merge with a Min-Heap

1. Push the head node of every non-empty list into a min-heap (ordered by node value).
2. Repeatedly pop the top node, append it to the result list, and push its successor if one exists.
3. The heap never holds more than `k` nodes at once; when the heap is empty, the merge is complete.

Using a sentinel node `node` eliminates special-case handling for the head.

### Approach 2: Sequential Pairwise Merge

An alternative approach from revisiting this problem in Top 150: instead of maintaining a heap, start with the first list and merge each subsequent list one by one using a dummy node and two pointers—merging two sorted lists is the primitive from LeetCode 21, and merging `k` lists simply applies this primitive sequentially `k - 1` times.

Two implementation details to watch out for: a dummy node avoids special-casing the head; after attaching a node via `ph.next = ...`, `ph` must advance **immediately**, otherwise `ph` remains stuck on the dummy node, overwriting the same `next` pointer on every assignment and losing all previously linked nodes.

### Complexity Analysis

- **Approach 1 (Min-Heap)**: Time O(k + N log(k + 1)), where N is the total number of nodes; we scan all k heads first, then process each node. Space O(k). This also handles edge cases where k is 0 or 1, or all lists are empty.
- **Approach 2 (Sequential Pairwise Merge)**: Time O(k + kN), Space O(1). Earlier nodes may be traversed repeatedly; even with N ≤ 10⁴, this can degrade when there are many short lists. For large inputs, prefer a min-heap or divide-and-conquer pairwise merging.

## Implementation

The two tabs show **two different approaches**: C++ implements the k-way min-heap merge, while Python implements sequential pairwise merging. Click a tab to switch:

<div class="lang-tabs">
  <input type="radio" id="lt23-cpp" name="lt23" checked>
  <input type="radio" id="lt23-py" name="lt23">
  <div class="lang-tab-nav">
    <label for="lt23-cpp">C++</label>
    <label for="lt23-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        if (lists.empty()) return nullptr;

        ListNode node(0), *res = &node;
        auto cmp = [](const ListNode* a, const ListNode* b) { return a->val > b->val; };
        priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> que(cmp);

        for (auto head : lists) {
            if (head) que.push(head);
        }

        while (!que.empty()) {
            ListNode* p = que.top();
            que.pop();
            res->next = p;
            res = p;
            if (p->next) que.push(p->next);
        }
        return node.next;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
from leetcode_common import ListNode


class Solution:
    def mergeKLists(self, lists: list[ListNode | None]) -> ListNode | None:
        def mergeLists(l1, l2):
            head = ListNode()
            ph = head
            p1 = l1
            p2 = l2
            while p1 is not None and p2 is not None:
                if p1.val < p2.val:
                    ph.next = p1
                    p1 = p1.next
                else:
                    ph.next = p2
                    p2 = p2.next

                ph = ph.next
            while p1 is not None:
                ph.next = p1
                p1 = p1.next
                ph = ph.next
            while p2 is not None:
                ph.next = p2
                p2 = p2.next
                ph = ph.next

            return head.next

        if len(lists) == 0:
            return None

        ret = lists[0]
        for i in range(1, len(lists)):
            ret = mergeLists(ret, lists[i])
        return ret
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **C++ (Approach 1)**: Uses `a->val > b->val` in the comparator because `priority_queue` is a max-heap by default, so reversing the comparison yields a min-heap.
- **Python (Approach 2)**: Dummy node + two-pointer merge is the LeetCode 21 primitive; remember to advance `ph` right after `ph.next = ...`, or each assignment overwrites the dummy node's `next` pointer.

## Test Cases

```cpp
TEST(Daily, 23) {
    Solution s;
    ListNode* l1 = buildList({1, 4, 5});
    ListNode* l2 = buildList({1, 3, 4});
    ListNode* l3 = buildList({2, 6});
    vector<ListNode*> lists = {l1, l2, l3};
    ListNode* result = s.mergeKLists(lists);
    EXPECT_EQ(result->next->next->val, 2);
}
```

```python
from leetcode_common import build_list, to_list


def test_solution() -> None:
    solution = Solution()
    for rows in ([], [[]], [[1, 4, 5], [1, 3, 4], [2, 6]], [[-2, 0], [], [-3, 5]], [[1], [1]]):
        lists = [build_list(row) for row in rows]
        assert to_list(solution.mergeKLists(lists)) == sorted(value for row in rows for value in row)
```

## Summary

1. Approach 1 (Min-Heap): maintains the smallest node from each list in a min-heap, popping and pushing successors until empty in O(k + N log(k + 1)) time and O(k) space;
2. Approach 2 (Sequential Pairwise Merge): merges lists one by one in O(k + kN) time and O(1) space, useful as a baseline when k is small;
3. For large k, use a heap or divide-and-conquer pairwise merging to avoid repeatedly scanning long merged prefixes.
