---
lang: en
author: SnailTowardThesun
title: "LeetCode No.836: Rectangle Overlap"
categories: LeetCode
tags: [Easy, Math]
---

> Rectangle overlap detection is at the heart of AABB (Axis-Aligned Bounding Box) collision detection in game engines, and is equally essential for GUI window hit-testing and marquee selection.

## Problem

LeetCode 836. Rectangle Overlap

Difficulty: **Easy**

An axis-aligned rectangle is represented as a list `[x1, y1, x2, y2]`, where `(x1, y1)` is the coordinate of its bottom-left corner, and `(x2, y2)` is the coordinate of its top-right corner. Its top and bottom edges are parallel to the x-axis, and its left and right edges are parallel to the y-axis.

Two rectangles overlap if the area of their intersection is **positive**. To be clear, two rectangles that only touch at the corner or edges do not overlap.

Given two axis-aligned rectangles `rec1` and `rec2`, return `true` if they overlap, otherwise return `false`.

### Examples

```
Example 1:
Input: rec1 = [0,0,2,2], rec2 = [1,1,3,3]
Output: true

Example 2:
Input: rec1 = [0,0,1,1], rec2 = [1,0,2,1]
Output: false
Explanation: The two rectangles only touch along an edge, so their intersection area is 0 (no overlap).

Example 3:
Input: rec1 = [0,0,1,1], rec2 = [2,2,3,3]
Output: false
```

## Approach

### Core Idea: Axis Projection

Overlap between two axis-aligned rectangles can be decomposed independently along the two coordinate axes:

- **Projection onto the x-axis**: each rectangle projects to an interval `[x1, x2]`, and their intersection interval is `[max(x1), min(x2)]`. This intersection has positive length if and only if:

```
max(rec1[0], rec2[0]) < min(rec1[2], rec2[2])
```

- **Projection onto the y-axis**: each projects to `[y1, y2]`, and similarly the intersection has positive length if and only if:

```
max(rec1[1], rec2[1]) < min(rec1[3], rec2[3])
```

Two 2D rectangles overlap with positive area if and only if **their projections on both the x- and y-axes strictly overlap**, so we just take the logical AND of the two conditions.

### Why Strictly Less Than (`<`)?

This is the only catch in the problem: the intersection **area must be positive**. When two rectangles merely touch along an edge (such as `rec1[2] == rec2[0] == 1` in Example 2), their projected intervals meet at a single endpoint, giving an overlap length of 0 and an area of 0—which does not count as overlapping. Thus `<` must be used instead of `<=`. The same applies to touching at a corner, where both projections degenerate to points of length 0.

### Equivalent Alternative: Exclusion

You can also enumerate the four cases where the rectangles do **not** overlap—`rec1` lies completely to the left, right, below, or above `rec2`:

```
rec1[2] <= rec2[0]  // rec1 is to the left of rec2
rec1[0] >= rec2[2]  // right
rec1[3] <= rec2[1]  // below
rec1[1] >= rec2[3]  // above
```

They overlap if none of these four holds. Mathematically this is completely equivalent to axis projection, while projection yields cleaner, more symmetric code.

### Complexity Analysis

- **Time Complexity**: O(1), only a constant number of `min`/`max` calls and comparisons.
- **Space Complexity**: O(1), using only a constant number of extra variables.

## Implementation

{% raw %}
```cpp
class Solution {
   public:
    bool isRectangleOverlap(vector<int>& rec1, vector<int>& rec2) {
        // Intersection interval on the x-axis [max_left, min_right]; strict '<' ensures positive width
        int max_left = max(rec1[0], rec2[0]);
        int min_right = min(rec1[2], rec2[2]);

        // Intersection interval on the y-axis [max_bottom, min_top]; strict '<' ensures positive height
        int max_bottom = max(rec1[1], rec2[1]);
        int min_top = min(rec1[3], rec2[3]);

        // Rectangles overlap with positive area iff both axes strictly intersect
        return max_left < min_right && max_bottom < min_top;
    }
};
```
{% endraw %}

### Code Walkthrough

- The four core lines compute the left/right and bottom/top endpoints of the intersection intervals along each axis.
- The final `return` combines the two boolean checks with `&&`: if either axis fails to intersect, the 2D rectangles cannot overlap.
- Using only `max`/`min` and comparisons avoids subtraction altogether, naturally preventing any integer overflow.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 836) {
    Solution s;

    // Basic case: partial overlap
    vector<int> rec1{0, 0, 2, 2};
    vector<int> rec2{1, 1, 3, 3};
    EXPECT_TRUE(s.isRectangleOverlap(rec1, rec2));

    // Edge case: touching only along an edge (area = 0, not overlapping)
    vector<int> rec3{0, 0, 1, 1};
    vector<int> rec4{1, 0, 2, 1};
    EXPECT_FALSE(s.isRectangleOverlap(rec3, rec4));

    // Edge case: completely separated
    vector<int> rec5{0, 0, 1, 1};
    vector<int> rec6{2, 2, 3, 3};
    EXPECT_FALSE(s.isRectangleOverlap(rec5, rec6));
}
```
{% endraw %}

## Summary

The takeaway from this Easy problem is **dimensionality reduction**: projecting two 2D rectangles onto the two coordinate axes reduces overlap testing to two independent 1D interval intersection checks, each verified with `max < min`. Keep the strict inequality in mind—"touching" is not "overlapping", because the intersection area must be strictly positive. This exact projection principle underpins AABB collision detection in game physics engines, where large numbers of objects are further accelerated with sweep-and-prune or spatial partitioning.
