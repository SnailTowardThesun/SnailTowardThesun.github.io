---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1352: Product of the Last K Numbers"
categories: LeetCode
tags: [Medium, Design, Prefix Product, Data Stream]
---

> The product of an empty sequence is defined as `1`. Placing that sentinel `1` at the front of a prefix-product array allows querying an entire segment with the exact same division formula.

## Problem

[LeetCode 1352. Product of the Last K Numbers](https://leetcode.com/problems/product-of-the-last-k-numbers/description/) (Medium)

Design a class `ProductOfNumbers` that starts with an empty stream of integers:
- `add(num)` appends `num` to the stream;
- `getProduct(k)` returns the product of the last `k` numbers in the stream (guaranteed that at least `k` numbers exist when called).

Constraints: `0 <= num <= 100`, `1 <= k <= 4 * 10^4`, at most `4 * 10^4` total calls, and any contiguous product fits in a 32-bit signed integer.

### Examples

After adding `3, 0, 2, 5, 4` in order, subsequent queries and additions yield:

| Operation | Query Window | Return Value |
| --- | --- | --- |
| `getProduct(2)` | `5, 4` | `20` |
| `getProduct(3)` | `2, 5, 4` | `40` |
| `getProduct(4)` | `0, 2, 5, 4` | `0` |
| `add(8)` then `getProduct(2)` | `4, 8` | `32` |

## Approach

Maintain prefix products **only for the contiguous non-zero suffix after the most recent zero**. Suppose this suffix has `m` numbers; let `P[0] = 1` and `P[i]` be the product of the first `i` numbers in the suffix. When adding a positive integer, append `P.back() * num`. When adding `0`, reset the array to `[1]`.

In the example, adding `2, 5, 4` after `0` produces `P = [1, 2, 10, 40]`. Querying the last `2` numbers divides out the unwanted prefix factor `2`: `P[3] / P[1] = 20`. In general, whenever `k <= m`, `P[m] / P[m - k]` cancels every factor before the query window.

When `k == m`, the denominator is `P[0] = 1`, returning the entire suffix product `40`. When `k == m + 1`, the window includes the most recent zero and must return `0`. Because `len(P) == m + 1`, the zero-check condition is simply `k >= len(P)`, which also covers querying `k = 1` immediately after adding `0`.

### Complexity Analysis

`getProduct` performs one bounds check and at most one integer division in `O(1)` time. `add` runs in amortized `O(1)` time (each prefix product is pushed once and discarded at most once on a zero reset). In the worst case of `n` consecutive non-zero additions, space complexity is `O(n)`.

## Implementation

C++ stores prefix products in `std::vector<int>`, and Python uses a list; both initialize with the empty-prefix sentinel `1`.

<div class="lang-tabs">
  <input type="radio" id="lt1352-cpp" name="lt1352-lang" checked>
  <input type="radio" id="lt1352-py" name="lt1352-lang">
  <div class="lang-tab-nav">
    <label for="lt1352-cpp">C++</label>
    <label for="lt1352-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
#include <utility>
#include <vector>

class ProductOfNumbers {
   public:
    std::vector<int> container{1};

    void add(int num) {
        if (num == 0) {
            container = std::vector<int>{1};
        } else {
            container.emplace_back(container.back() * num);
        }
    }

    int getProduct(int k) {
        if (std::cmp_greater_equal(k, container.size())) {
            return 0;
        }
        return container.back() / container[container.size() - 1 - k];
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class ProductOfNumbers:
    def __init__(self) -> None:
        self._container = [1]

    def add(self, num: int) -> None:
        if num == 0:
            self._container = [1]
        else:
            self._container.append(self._container[-1] * num)

    def getProduct(self, k: int) -> int:
        if k >= len(self._container):
            return 0
        return self._container[-1] // self._container[-1 - k]
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

`back()` in C++ and `[-1]` in Python fetch the latest prefix product, while moving `k` positions backward gives the denominator. Since the array only tracks non-zero values, the denominator is always positive and divides the numerator evenly.

## Test Cases

The test below checks queries across the full non-zero suffix and one step past the sentinel boundary into the preceding zero.

```python
stream = ProductOfNumbers()
stream.add(0)
assert stream.getProduct(1) == 0
for num in (2, 5, 4):
    stream.add(num)
assert stream.getProduct(2) == 20
assert stream.getProduct(3) == 40
assert stream.getProduct(4) == 0
```

## Summary

Partition the stream at the most recent zero. Any query spanning past the start of the active non-zero suffix returns `0`, while every other query is answered in `O(1)` time by dividing two prefix products.
