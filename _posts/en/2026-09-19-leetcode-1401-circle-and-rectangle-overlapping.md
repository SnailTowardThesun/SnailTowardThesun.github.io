---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1401: Circle and Rectangle Overlapping"
categories: LeetCode
tags: [Medium, Math]
---

> Finding the closest point from a point to a rectangle is a cornerstone of geometric collision detection: particle collisions, UI hover hit-testing, and game pickup checks all rely on a single line of `clamp` plus the Pythagorean theorem.

## Problem

LeetCode 1401. Circle and Rectangle Overlapping

Difficulty: **Medium**

You are given a circle represented as `(radius, xCenter, yCenter)` and an axis-aligned rectangle represented as `(x1, y1, x2, y2)`, where `(x1, y1)` are the coordinates of the bottom-left corner, and `(x2, y2)` are the coordinates of the top-right corner.

Return `true` if the circle and rectangle are overlapped (i.e., **there exists a point belonging to both the circle and the rectangle**), otherwise return `false`.

Note: Points on the circumference belong to the circle, so **tangency counts as overlapping**.

### Examples

```
Example 1:
Input: radius = 1, xCenter = 0, yCenter = 0, x1 = 1, y1 = -1, x2 = 3, y2 = 1
Output: true
Explanation: Circle and rectangle share the point (1, 0) where they are tangent along x = 1, so they overlap.

Example 2:
Input: radius = 1, xCenter = 1, yCenter = 1, x1 = 1, y1 = -3, x2 = 2, y2 = -1
Output: false

Example 3:
Input: radius = 1, xCenter = 0, yCenter = 0, x1 = -1, y1 = -1, x2 = 3, y2 = 3
Output: true
Explanation: The circle's center lies inside the rectangle, so they overlap.
```

## Approach

### Core Idea: Closest-Point Method

A circle and a rectangle share at least one point if and only if **the shortest distance from the circle's center to the rectangle is ≤ `radius`**.

Because the rectangle is axis-aligned, finding the closest point on the rectangle to the circle's center is straightforward—simply clamp the center's coordinates along each axis to the rectangle's bounds:

```
x = clamp(xCenter, x1, x2)   // clamp to [x1, x2]
y = clamp(yCenter, y1, y2)   // clamp to [y1, y2]
```

The point `(x, y)` is the closest point on the rectangle to `(xCenter, yCenter)`:

- When the circle's center is **inside** the rectangle, clamping yields `(x, y) = (xCenter, yCenter)`, giving a distance of 0, so they necessarily overlap (Example 3).
- When the circle's center is **outside** the rectangle, the clamped point lands on the rectangle's boundary and is indeed the closest point.

Then use the Pythagorean theorem to check whether the squared distance does not exceed the squared radius:

```
(x - xCenter)² + (y - yCenter)² <= radius²
```

### Three Key Details

1. **Use `<=`, not `<`**: The problem defines overlap as sharing at least one common point, including points on the boundary. Thus, tangency (distance equal to `radius`) counts as overlapping. This is the exact opposite of Problem 836, which requires positive intersection area—easy to miss if you skim the statement.
2. **Compare squared distances**: Staying entirely in integer arithmetic avoids `sqrt` calls and floating-point precision issues.
3. **Overflow check**: With `radius ≤ 10⁴`, we have `radius² ≤ 10⁸`, which fits comfortably in `int` without needing `long long`.

### Complexity Analysis

- **Time Complexity**: O(1), a constant number of comparisons and multiplications.
- **Space Complexity**: O(1).

## Implementation

{% raw %}
```cpp
class Solution {
public:
    bool checkOverlap(int radius, int xCenter, int yCenter, int x1, int y1, int x2, int y2) {
        // Clamp the circle center to the rectangle bounds to get the closest point on the rectangle
        int x = clamp(xCenter, x1, x2);
        int y = clamp(yCenter, y1, y2);

        // Squared distance <= radius^2 means a shared point exists; tangency (equality) counts as overlap
        return ((x - xCenter)*(x-xCenter) + (y - yCenter) * (y - yCenter)) <= radius * radius;
    }
};
```
{% endraw %}

### Code Walkthrough

- Two `clamp` calls locate the closest point: `clamp(v, lo, hi)` is equivalent to `min(max(v, lo), hi)` and is provided in C++17's `<algorithm>`.
- The final `return` statement handles all three geometric cases at once—center inside the rectangle (distance 0), proper intersection (distance < r), and tangency (distance = r)—in a single compact expression.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 1401) {
    Solution s;

    // Example 1: circle and rectangle are tangent -> overlap
    EXPECT_TRUE(s.checkOverlap(1, 0, 0, 1, -1, 3, 1));

    // Example 2: circle and rectangle are completely separated
    EXPECT_FALSE(s.checkOverlap(1, 1, 1, 1, -3, 2, -1));

    // Circle center lies inside the rectangle -> guaranteed overlap
    EXPECT_TRUE(s.checkOverlap(1, 0, 0, -1, -1, 3, 3));

    // Circle is far away from the rectangle -> no overlap
    EXPECT_FALSE(s.checkOverlap(1, 10, 0, 1, -1, 3, 1));
}
```
{% endraw %}

## Summary

This problem is a classic minimal model in geometric simulation: one `clamp` per axis plus a Pythagorean check unifies all three geometric cases (center inside, intersecting, and tangent) into a single inequality. Two takeaways are worth remembering: first, the closest-point method generalizes easily—replacing `clamp` with projection onto other convex shapes handles circle-vs-rounded-rectangle or capsule collisions; second, watch out for the subtle semantic difference with Problem 836—836 requires a **positive intersection area** (tangency excluded), whereas 1401 only requires **a shared point** (tangency included). Always read boundary definitions carefully.
