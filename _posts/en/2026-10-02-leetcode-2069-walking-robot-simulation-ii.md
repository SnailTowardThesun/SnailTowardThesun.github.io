---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2069: Walking Robot Simulation II"
categories: LeetCode
tags: [Medium, Simulation, Math]
---

> A robot walking along a rectangular perimeter simply loops around a cycle of length `2*(w+h-2)`—take the total steps modulo the perimeter, then map the interval to position and direction.

## Problem

LeetCode 2069. Walking Robot Simulation II

Difficulty: **Medium**

You are given a `width × height` grid on the XY-plane with the bottom-left cell at `(0, 0)` and the top-right cell at `(width - 1, height - 1)`. The robot starts at `(0, 0)` facing East and always walks along the boundary of the grid (never entering the interior).

Implement the `Robot` class:
- `Robot(int width, int height)`: Initializes the grid
- `void step(int num)`: Moves the robot forward `num` steps
- `vector<int> getPos()`: Returns the current position `[x, y]`
- `string getDir()`: Returns the current direction (`"East"`, `"North"`, `"West"`, or `"South"`)

### Examples

```
Input:
["Robot", "step", "getPos", "getDir"]
[[6, 3], [2], [], []]
Output: [null, null, [4, 0], "East"]
Explanation: The robot walks 2 steps East from (0,0) to (2,0). (Note: example values are illustrative.)
```

## Approach

### Perimeter Cycle + Modulo Mapping

Because the robot always walks along the grid boundary, its path forms a closed loop with perimeter `perimeter = 2 * (width + height - 2)`.

Reduce the cumulative step count `_current_step` modulo the perimeter, then determine the position and direction by which interval it falls into:

| Interval | Direction | Position |
|----------|-----------|----------|
| `[0, width)` | East | `(step, 0)` |
| `[width, width+height-1)` | North | `(width-1, step-width+1)` |
| `[width+height-1, 2*width+height-2)` | West | `(2*w+h-step-3, height-1)` |
| `[2*width+height-2, perimeter)` | South | `(0, 2*(w+h)-step-4)` |

Updating `step` with `(_current_step + num - 1) % perimeter + 1` keeps the step count 1-indexed after movement.

### Complexity Analysis

- **Time Complexity**: O(1) for `step`, `getPos`, and `getDir`.
- **Space Complexity**: O(1).

## Implementation

```cpp
class Robot {
   private:
    int _width{0};
    int _height{0};
    int _current_step{0};

   public:
    Robot(int width, int height) : _width(width), _height(height) {}

    void step(int num) {
        _current_step = (_current_step + num - 1) % ((_width + _height - 2) * 2) + 1;
    }

    std::vector<int> getPos() {
        if (_current_step < _width) {  // East edge
            return std::vector<int>{_current_step, 0};
        } else if (_current_step < _width + _height - 1) {  // North edge
            return std::vector<int>{_width - 1, _current_step - _width + 1};
        } else if (_current_step < 2 * _width + _height - 2) {  // West edge
            return std::vector<int>{2 * _width + _height - _current_step - 3, _height - 1};
        } else {  // South edge
            return std::vector<int>{0, 2 * (_width + _height) - _current_step - 4};
        }
    }

    std::string getDir() {
        if (_current_step < _width) return "East";
        else if (_current_step < _width + _height - 1) return "North";
        else if (_current_step < 2 * _width + _height - 2) return "West";
        else return "South";
    }
};
```

### Code Walkthrough

- Perimeter `2*(width+height-2)`: sum of all four sides without double-counting the corners.
- `getPos` and `getDir` share the exact same interval boundaries so position and direction stay consistent.

## Test Cases

```cpp
TEST(Daily, 2069) {
    Robot robot(3, 4);
    robot.step(3);
    auto param_2 = robot.getPos();
    auto param_3 = robot.getDir();
    std::cout << param_2.size() << std::endl;
    std::cout << param_3 << std::endl;
}
```

## Summary

The key idea is turning perimeter walking into **modulo indexing on a closed loop**:

1. Perimeter = `2*(width+height-2)`;
2. Take total steps modulo the perimeter;
3. Compute coordinates and direction across the four intervals East → North → West → South.
