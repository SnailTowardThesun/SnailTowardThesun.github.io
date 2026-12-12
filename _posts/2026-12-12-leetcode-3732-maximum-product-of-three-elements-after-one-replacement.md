---
author: SnailTowardThesun
title: "LeetCode刷题的日子--No.3732: 一次替换后的三元素最大乘积"
categories: LeetCode
tags: [中等, 数组, 贪心, 排序]
---

> 乘积的正负只由负因数的奇偶决定，大小则取决于绝对值。允许自由指定一个带符号的极大数时，符号总能被配平为正，问题便退化为挑选绝对值最大的两个数。

## 题目

给定一个整数数组 `nums`，你必须将其中恰好一个元素替换为范围 `[-10^5, 10^5]` 内的任意整数。完成替换后，从修改后的数组中任选三个互不相同下标对应的元素，返回所能得到的最大乘积。其中 `3 <= nums.length <= 10^5`，`-10^5 <= nums[i] <= 10^5`。[LeetCode 3732. Maximum Product of Three Elements After One Replacement（中等）](https://leetcode.cn/problems/maximum-product-of-three-elements-after-one-replacement/description/)

### 示例

```text
nums = [-5, 7, 0]       → 3500000。将 0 替换为 -10^5，(-5) * 7 * (-10^5) = 3500000。
nums = [-4, -2, -1, -3] → 1200000。将 -1 或 -2 替换为 10^5，(-4) * (-3) * 10^5 = 1200000。
nums = [0, 10, 0]       → 0。      无论替换哪个位置，数组里都至少剩一个 0，乘积恒为 0。
```

## 解题思路

设原数组中绝对值最大的两个数为 `a` 和 `b`（位于不同下标）。因为数组长度至少为 3，总能找到第三个不同的位置，将它替换为一个新值：

- 若 `a` 和 `b` 同号（或其中有 0），把第三个位置替换为 `+10^5`；
- 若 `a` 和 `b` 异号，把第三个位置替换为 `-10^5`。

这样选出的三个元素乘积一定非负，且恰好等于 `|a| * |b| * 10^5`。

另一方面，替换后数组中每个数的绝对值都不超过 `10^5`，所以无论选出的三元组是否包含被替换的元素，其乘积的绝对值都不可能超过 `|a| * |b| * 10^5`。因此这个值既是可达解，也是全局上界。像 `[0, 10, 0]` 这类最多只有一个非零元素的数组，第二大绝对值是 0，公式同样给出 0。

实现上，只需把所有元素取绝对值并升序排序，取末尾两个元素与 `100000` 相乘即可。需要注意的是，结果最大可达 `10^5 * 10^5 * 10^5 = 10^15`，超出了 32 位有符号整数上限，C++ 中必须使用 64 位整数计算。

### 复杂度分析

对长度为 `n` 的数组复制取绝对值并排序，时间复杂度为 `O(n log n)`；额外保存绝对值数组，空间复杂度为 `O(n)`。

## 代码实现

C++ 先将元素拷贝到 `vector<int64_t>` 中取绝对值并排序，Python 用列表推导取绝对值后调用 `sorted` 排序。

<div class="lang-tabs">
  <input type="radio" id="lt3732-cpp" name="lt3732-lang" checked>
  <input type="radio" id="lt3732-py" name="lt3732-lang">
  <div class="lang-tab-nav">
    <label for="lt3732-cpp">C++</label>
    <label for="lt3732-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
#include <algorithm>
#include <cstdint>
#include <vector>

using namespace std;

class Solution {
   public:
    long long maxProduct(vector<int>& nums) {
        vector<int64_t> container(nums.begin(), nums.end());
        for (auto i = 0; i < container.size(); i++) {
            if (container[i] < 0) {
                container[i] = 0 - container[i];
            }
        }
        sort(container.begin(), container.end());

        return 100000 * container[container.size() - 1] * container[container.size() - 2];
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def maxProduct(self, nums: list[int]) -> int:
        abs_nums = [abs(i) for i in nums]
        abs_nums = sorted(abs_nums)
        return 10**5 * abs_nums[-1] * abs_nums[-2]
{% endhighlight %}
    </div>
  </div>
</div>

### 代码解析

C++ 版本把输入转存为 `int64_t` 后再做取反和乘法，`100000 * container[...]` 会在 64 位整型下运算，不会在相乘过程中溢出；排好序后 `container.size() - 1` 和 `container.size() - 2` 分别对应最大与次大绝对值。

Python 版本用 `[abs(i) for i in nums]` 得到绝对值列表，升序排序后直接取 `abs_nums[-1]` 和 `abs_nums[-2]` 与 `10**5` 相乘，整数自动任意精度，无需担心溢出。

## 测试用例

除了官方示例和边界极值，也可以对小数组枚举所有替换位置和极值替换数（`-10^5`、`0`、`10^5`），与直接取最大两绝对值的公式核对。

```python
from itertools import combinations, product

solution = Solution()

# 官方示例
assert solution.maxProduct([-5, 7, 0]) == 3500000
assert solution.maxProduct([-4, -2, -1, -3]) == 1200000
assert solution.maxProduct([0, 10, 0]) == 0

# 边界：全零与极值防溢出
assert solution.maxProduct([0, 0, 0]) == 0
assert solution.maxProduct([-100000, 100000, 0]) == 10**15

# 小数组暴力对照
for nums in product((-3, -1, 0, 2, 4), repeat=4):
    expected = max(
        a * b * c
        for idx in range(len(nums))
        for repl in (-100000, 0, 100000)
        for a, b, c in combinations(nums[:idx] + (repl,) + nums[idx + 1 :], 3)
    )
    assert solution.maxProduct(list(nums)) == expected, nums
```

## 总结

因为替换值可以在 `±10^5` 中自由选择正负号，原数组里两个元素的符号不再构成限制。将所有数取绝对值排序，取最大的两个乘以 `10^5` 就是最终答案。
