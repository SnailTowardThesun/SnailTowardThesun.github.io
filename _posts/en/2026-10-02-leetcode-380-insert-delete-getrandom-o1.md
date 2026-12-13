---
lang: en
author: SnailTowardThesun
title: "LeetCode No.380: Insert Delete GetRandom O(1)"
categories: LeetCode
tags: [Medium, Hash Table, Array]
---

> Uniformly sampling a random element requires a contiguous array, while deleting from the middle of an array takes O(n)—the trick is to swap the target element with the last element and pop the back, using a hash table for O(1) index lookup.

## Problem

LeetCode 380. Insert Delete GetRandom O(1)

Difficulty: **Medium**

Implement the `RandomizedSet` class so that `insert`, `remove`, and `getRandom` each work in average O(1) time complexity, with `getRandom` returning each element with equal probability.

### Examples

```
insert(1) -> true
remove(2) -> false
insert(2) -> true
getRandom() -> 1 or 2 (equal probability)
remove(1) -> true
insert(2) -> false
getRandom() -> 2
```

## Approach

### Hash Table + Dynamic Array (Standard Approach)

- `vector`: stores elements and supports O(1) random access by index, allowing `getRandom` to sample uniformly.
- `unordered_map`: maps value → array index for O(1) lookup in `insert` and `remove`.
- Key to deletion: overwrite the element to be removed with the last element in the array (and update the last element's index in the hash table), then call `pop_back` to avoid shifting middle elements.

The current source file uses an `unordered_set` and copies the entire set into a `vector` during `getRandom`, which is actually O(n); strictly meeting the time requirement requires the structure above.

### Complexity Analysis

- Standard approach: average O(1) time for all three operations, O(n) space.
- Current implementation: O(n) time for `getRandom`.

## Implementation

```cpp
class RandomizedSet {
    vector<int> values;
    unordered_map<int, int> index;  // value -> index in values

public:
    bool insert(int val) {
        if (index.count(val)) return false;
        index[val] = values.size();
        values.push_back(val);
        return true;
    }

    bool remove(int val) {
        auto it = index.find(val);
        if (it == index.end()) return false;

        int pos = it->second;
        int last_val = values.back();
        values[pos] = last_val;       // Overwrite the element to remove with the last element
        index[last_val] = pos;        // Update the last element's index
        values.pop_back();
        index.erase(it);
        return true;
    }

    int getRandom() {
        return values[rand() % values.size()];
    }
};
```

### Code Walkthrough

- When deleting the sole element (or when the target happens to be the last element), the "overwrite + update index" logic remains self-consistent since `pos` is already the last index.

## Test Cases

```cpp
TEST(TOP150, No380_RandomizedSet) {
    RandomizedSet set;
    EXPECT_TRUE(set.insert(1));
    EXPECT_FALSE(set.remove(2));
    EXPECT_TRUE(set.insert(2));
    int r = set.getRandom();
    EXPECT_TRUE(r == 1 || r == 2);
    EXPECT_TRUE(set.remove(1));
    EXPECT_FALSE(set.insert(2));
    EXPECT_EQ(2, set.getRandom());
}
```

## Summary

1. An array provides random access, and a hash table provides O(1) lookup;
2. Swapping with the back before popping is the core trick for O(1) deletion;
3. Keep both data structures synchronized—don't forget to update the moved element's index.

## Supplement: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source code, synced to `cplusplus/questions/380.cpp`.

{% raw %}
```cpp
#include <unordered_set>

using namespace std;

class RandomizedSet {
    unordered_set<int> container;

public:
    RandomizedSet() {
    }

    bool insert(int val) {
        if (container.find(val) != container.end()) {
            return false;
        }

        container.insert(val);
        return true;
    }

    bool remove(int val) {
        if (container.find(val) == container.end()) {
            return false;
        }

        container.erase(val);
        return true;
    }

    int getRandom() {
        int seed = rand() % container.size();
        vector<int> t{container.begin(), container.end()};
        return t[seed];
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from the earlier solution above, this version reflects the current source file.
- Key comments from the source code (if any) are preserved to help track variable meanings and edge-case handling.
