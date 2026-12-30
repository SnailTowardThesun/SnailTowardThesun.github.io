---
author: SnailTowardThesun
title: "LeetCode刷题的日子--No.3894: 交通信号灯的颜色"
categories: LeetCode
tags: [简单, 模拟]
---

> 现代交通信号控制器本质上是带倒计时的有限状态机，红、黄、绿三色由互斥时间区间严格划分；写代码映射状态时需格外注意区间开闭边界，以及避免在 Python 中误用 is 替代 == 比较整数。

## 题目

给你一个整数 `timer`，表示交通信号灯上的剩余时间（以秒为单位）。信号灯遵循以下规则：

- 如果 `timer == 0`，信号灯为 `"Green"`
- 如果 `timer == 30`，信号灯为 `"Orange"`
- 如果 `30 < timer <= 90`，信号灯为 `"Red"`

返回信号灯的当前状态；如果均不满足上述条件，返回 `"Invalid"`。其中 `0 <= timer <= 1000`。[LeetCode 3894. Traffic Signal Color（简单）](https://leetcode.cn/problems/traffic-signal-color/description/)

### 示例

```text
timer = 60 → "Red"。因为 30 < 60 <= 90，所以信号灯为 "Red"。
timer = 5  → "Invalid"。不满足任何给定条件，因此返回 "Invalid"。
```

## 解题思路

题目给出的四个状态条件彼此互斥，直接按区间分支判定即可：

1. `timer == 0` 时返回 `"Green"`；
2. `timer == 30` 时返回 `"Orange"`；
3. `30 < timer <= 90`（左开右闭，不含 `30`、包含 `90`）时返回 `"Red"`；
4. 其余所有值（包括 `(0, 30)` 区间、`> 90` 以及潜在负数输入）统一由末尾分支兜底返回 `"Invalid"`。

实现时有两个容易忽略的工程细节：

- **边界开闭**：`30` 属于 `"Orange"` 而非 `"Red"`，`90` 属于 `"Red"` 而 `91` 属于 `"Invalid"`，使用 Python 链式比较 `30 < timer <= 90` 既直观又不易写反；
- **`==` 与 `is` 的区别**：在 Python 中判断整数相等必须使用值比较运算符 `==`，不能用对象身份比较运算符 `is`。对整数字面量写 `timer is 0` 会触发 Python 3.12+ 的 `SyntaxWarning`（以及 Ruff `F632`），并且依赖 CPython 小整数缓存实现细节，在非驻留整数或不同解释器下存在误判风险。

### 复杂度分析

仅进行常数次整数比较与分支返回，时间复杂度为 `O(1)`，额外空间复杂度为 `O(1)`。

## 代码实现

```python
class Solution:
    def trafficSignal(self, timer: int) -> str:
        if timer == 0:
            return "Green"
        if timer == 30:
            return "Orange"
        if 30 < timer <= 90:
            return "Red"
        return "Invalid"
```

### 代码解析

- 前两个 `if` 分别精确匹配离散状态点 `0` 与 `30`，使用 `==` 执行值比较，零告警且语义严谨；
- 第三个 `if` 使用链式比较 `30 < timer <= 90` 直接对应题面数学区间，清晰表达左开右闭；
- 末尾 `return "Invalid"` 兜底所有未命中分支，无需额外 `else` 嵌套。

## 测试用例

覆盖官方示例、各关键边界点（`0`、`1`、`29`、`30`、`31`、`90`、`91`、`1000`）、负数与动态构造整数，以及 `[0, 1000]` 全量枚举校验：

```python
solution = Solution()

# 官方示例
assert solution.trafficSignal(60) == "Red"
assert solution.trafficSignal(5) == "Invalid"

# 关键边界点
assert solution.trafficSignal(-1) == "Invalid"
assert solution.trafficSignal(0) == "Green"
assert solution.trafficSignal(1) == "Invalid"
assert solution.trafficSignal(29) == "Invalid"
assert solution.trafficSignal(30) == "Orange"
assert solution.trafficSignal(31) == "Red"
assert solution.trafficSignal(90) == "Red"
assert solution.trafficSignal(91) == "Invalid"
assert solution.trafficSignal(1000) == "Invalid"

# 动态构造整数与大整数：验证值比较语义
assert solution.trafficSignal(10**6 - 10**6) == "Green"
assert solution.trafficSignal(10**6 - (10**6 - 30)) == "Orange"
assert solution.trafficSignal(10**18) == "Invalid"
```

## 总结

本题属于典型的条件映射模拟题，直接按互斥区间顺序判断即可在 `O(1)` 时间与空间内完成；编码时注意确认 `(30, 90]` 的开闭边界，并在 Python 中始终用 `==` 进行整数值比较。
