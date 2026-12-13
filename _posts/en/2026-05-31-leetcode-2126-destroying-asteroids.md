---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2126: Destroying Asteroids"
categories: LeetCode
tags: [Medium, Array, Sorting, Greedy]
---

> Greedy algorithms are a common problem-solving paradigm in interviews, aiming for a global optimum by making the locally optimal choice at each step. Understanding when to apply a greedy strategy and how to prove its correctness is key to mastering it.

## Problem

LeetCode 2126. Destroying Asteroids

Difficulty: **Medium**

You are given an integer `mass`, which represents the original mass of a planet. You are further given an integer array `asteroids`, where `asteroids[i]` is the mass of the `i`-th asteroid.

You can arrange for the planet to collide with the asteroids in any arbitrary order. If the mass of the planet is greater than or equal to the mass of the asteroid (`mass >= asteroids[i]`), the asteroid is destroyed and the planet gains the mass of the asteroid. Otherwise, the planet is destroyed.

Return `true` if all asteroids can be destroyed. Otherwise, return `false`.

### Examples

```
Example 1:
Input: mass = 10, asteroids = [3,9,15]
Output: true
Explanation:
The asteroids can be destroyed in the following order:
- Destroy the asteroid of mass 3; mass becomes 13.
- Destroy the asteroid of mass 9; mass becomes 22.
- Destroy the asteroid of mass 15; mass becomes 37.

Example 2:
Input: mass = 5, asteroids = [4,9,23,4]
Output: false
Explanation:
The planet can reach a maximum mass of 5 + 4 + 4 + 9 = 22, which is not enough to destroy the asteroid of mass 23.
```

## Approach

### Greedy Algorithm

The key to this problem is understanding why the greedy strategy works.

### Core Idea

1. **Why destroy the smallest asteroid first?**
   - We want the planet's mass to grow as quickly as possible.
   - Destroying smaller asteroids first gives us the mass needed to take on larger asteroids later.

2. **Sorting + Sequential Processing**:
   - Sort the asteroids in ascending order of mass.
   - Try to destroy each asteroid from smallest to largest.
   - If the current mass is at least the asteroid's mass, destroy it and absorb its mass; otherwise, return `false`.

### Step-by-Step Walkthrough

Taking `mass = 10, asteroids = [3, 9, 15]`:

```
After sorting: [3, 9, 15]

Step 1: mass = 10 >= 3 ✓, destroy it, mass = 13
Step 2: mass = 13 >= 9 ✓, destroy it, mass = 22
Step 3: mass = 22 >= 15 ✓, destroy it, mass = 37

Return true
```

### Proof of Greedy Correctness

Suppose there is an optimal destruction order. If it is not sorted in non-decreasing order, there must exist two adjacent asteroids `x` and `y` such that `x > y` while `x` is destroyed before `y`.

Consider swapping `x` and `y`:
- Destroy `y` first: since current mass suffices for `x` and `x > y`, it also suffices for `y`.
- Destroy `x` next: the accumulated mass before `x` is now larger by `y`, and after both are destroyed, the final mass is identical.

Thus, swapping `x` and `y` never makes the sequence worse. By repeating this exchange argument, we see there is always an optimal order sorted from smallest to largest.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    bool asteroidsDestroyed(int mass, const vector<int>& asteroids) {
        int64_t currentMass = mass;
        vector<int> sortedAsteroids = asteroids;
        sort(sortedAsteroids.begin(), sortedAsteroids.end());
        
        for (int asteroid : sortedAsteroids) {
            if (currentMass < asteroid) {
                return false;
            }
            currentMass += asteroid;
        }
        
        return true;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Sorting**: Sort the asteroids in ascending order of mass.
2. **Initialization**: Use `int64_t` for `currentMass` to prevent integer overflow.
3. **Sequential traversal**: Check each asteroid from smallest to largest.
4. **Termination check**: If `currentMass < asteroid`, return `false`.
5. **Success**: If all asteroids are destroyed, return `true`.

### Complexity Analysis

- **Time Complexity**: O(n log n), where sorting takes O(n log n) and the linear scan takes O(n).
- **Space Complexity**: O(n), for copying the array before sorting.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2126) {
    Solution s;

    EXPECT_TRUE(s.asteroidsDestroyed(10, vector<int>{3, 9, 15}));
    EXPECT_TRUE(s.asteroidsDestroyed(10, vector<int>{4, 9, 23}));
    EXPECT_TRUE(s.asteroidsDestroyed(5, vector<int>{4, 9, 23, 5}));
    
    EXPECT_TRUE(s.asteroidsDestroyed(1, vector<int>{1}));
    EXPECT_TRUE(s.asteroidsDestroyed(100, vector<int>{1, 2, 3, 4, 5}));
}
```
{% endraw %}

## Summary

This problem centers on a classic greedy strategy:

1. **Greedy choice**: Always destroy the smallest remaining asteroid first to grow the planet's mass as fast as possible.
2. **Proof of optimality**: An exchange argument guarantees that sorting in ascending order is always optimal.
3. **Simple implementation**: Sort once and scan sequentially.

It serves as a great textbook example for learning greedy algorithms and exchange proofs.
