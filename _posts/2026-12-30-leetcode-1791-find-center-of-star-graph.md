---
author: SnailTowardThesun
title: "LeetCode刷题的日子--No.1791: 找出星型图的中心节点"
categories: LeetCode
tags: [简单, 图]
---

> 星型拓扑是局域网交换机与中心化 RPC 路由最常见的网络结构：所有边缘节点直连中心，任意两点通信只需两跳，布线简单，但中心节点也天然成为单点瓶颈。

## 题目

有一个无向的**星型**图，由 `n` 个编号从 `1` 到 `n` 的节点组成。星型图有一个**中心**节点，并且恰有 `n - 1` 条边将中心节点与其他每个节点连接起来。给你一个二维整数数组 `edges`，其中 `edges[i] = [u_i, v_i]` 表示在节点 `u_i` 和 `v_i` 之间存在一条边。请你找出并返回 `edges` 所表示星型图的中心节点。

约束条件：

- `3 <= n <= 10^5`
- `edges.length == n - 1`
- `edges[i].length == 2`
- `1 <= u_i, v_i <= n`
- `u_i != v_i`
- 题目数据给出的 `edges` 表示一个有效的星型图

题链：[LeetCode 1791. 找出星型图的中心节点（简单）](https://leetcode.cn/problems/find-center-of-star-graph/description/)

### 示例

```text
输入：edges = [[1,2],[2,3],[4,2]]
输出：2
解释：节点 2 与其他每个节点都相连，所以节点 2 是中心节点。
```

```text
输入：edges = [[1,2],[5,1],[1,3],[1,4]]
输出：1
解释：节点 1 出现在每一条边中，所以节点 1 是中心节点。
```

## 解题思路

### 方法一：前两条边公共顶点 O(1) 法（C++ / Python）

看到“图”和“中心节点”，第一反应往往是统计所有节点的度数并找出度数为 `n - 1` 的节点。但结合星型图的定义，其实根本无需遍历整张图：

1. 在由 `n`（`n >= 3`）个节点组成的星型图中，中心节点连接其余所有 `n - 1` 个节点，因此中心节点**必然出现在每一条边中**（度数为 `n - 1`）；
2. 其余每个叶子节点只与中心节点相连，在整个 `edges` 数组中**只会各出现一次**（度数为 `1`）；
3. 由于 `n >= 3`，图中至少有 `n - 1 >= 2` 条边。只需取前两条边 `edges[0]` 和 `edges[1]`，它们的唯一公共顶点就一定是中心节点：
   - 若 `edges[0][0]` 等于 `edges[1][0]` 或 `edges[1][1]`，答案就是 `edges[0][0]`；
   - 否则答案必定是 `edges[0][1]`。

### 方法二：哈希表查重法（Rust）

也可以换一个更直观通用的视角：按顺序遍历每条边的两个端点，并用 `HashMap` 记录已经见过的节点编号，**第一个重复出现的顶点**就是中心节点。

在合法星型图上，因为中心节点必然同时出现在前两条边中，算法最迟在读到第 2 条边时就会命中并返回（最多访问 4 个端点、插入至多 3 个键），并不会扫描整个数组。

### 复杂度分析与方法对比

- **方法一（前两条边直接比较，C++ / Python）**：只访问 `edges[0]` 和 `edges[1]` 的固定下标，时间复杂度 `O(1)`，空间复杂度 `O(1)`。
- **方法二（哈希表查重，Rust）**：在合法星型图约束下，最迟在第 2 条边即命中返回，实际运行时间与额外空间均为常数级 `O(1)`；若从一般图的最坏情况视角评估（假设可能遍历全部边），时间复杂度与空间复杂度为 `O(n)`。
- **权衡对比**：方法一充分利用了星型图的结构不变量，做到**零额外哈希开销**、常数最优；方法二则胜在**通用查重直觉**，语义直白且无需手写端点下标组合判断，更容易迁移到流式边输入或一般性的“找首个重复顶点”问题。

## 代码实现

C++ 与 Python 采用方法一直接比较前两条边的公共端点，Rust 采用方法二通过 `HashMap` 捕获首个重复节点，点击标签切换查看：

<div class="lang-tabs">
  <input type="radio" id="lt1791-cpp" name="lt1791" checked>
  <input type="radio" id="lt1791-py" name="lt1791">
  <input type="radio" id="lt1791-rust" name="lt1791">
  <div class="lang-tab-nav">
    <label for="lt1791-cpp">C++</label>
    <label for="lt1791-py">Python</label>
    <label for="lt1791-rust">Rust</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    int findCenter(vector<vector<int>>& edges) {
        // 若 edges[0][0] 同时出现在第二条边 edges[1] 中，则其为中心节点
        if (edges[0][0] == edges[1][0] || edges[0][0] == edges[1][1]) {
            return edges[0][0];
        }

        // 否则前两条边的唯一公共顶点必为 edges[0][1]
        return edges[0][1];
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def findCenter(self, edges: list[list[int]]) -> int:
        # 若第一条边的首端点也出现在第二条边中，则它就是中心节点
        if edges[0][0] == edges[1][0] or edges[0][0] == edges[1][1]:
            return edges[0][0]
        else:
            # 否则中心节点必然是第一条边的另一端点
            return edges[0][1]
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight rust %}
use std::collections::HashMap;

fn find_center(edges: Vec<Vec<i32>>) -> i32 {
    // 记录遍历过程中已经出现过的顶点
    let mut container = HashMap::new();

    for i in edges {
        for j in i {
            // 第一个重复出现的顶点即中心节点（合法星型图最迟在第 2 条边命中）
            if container.contains_key(&j) {
                return j;
            }

            container.insert(j, true);
        }
    }

    return 0;
}
{% endhighlight %}
    </div>
  </div>
</div>

### 代码解析

- **C++ / Python 版（方法一）**：只需检查 `edges[0][0]` 是否在 `edges[1]` 中出现。由于题目保证输入为有效星型图且每条边不含自环（`u_i != v_i`），前两条边有且仅有一个公共顶点；若不是 `edges[0][0]`，则必为 `edges[0][1]`，一条 `if` 语句即可覆盖全部 4 种位置组合。
- **Rust 版（方法二）**：用 `HashMap` 记录已访问的节点编号，一旦 `contains_key(&j)` 为真立即 `return j`。虽然外层写成了遍历 `edges`，但在合法星型图上最迟处理到 `edges[1][1]` 就会提前返回，不会真正遍历完整数组。

## 测试用例

覆盖官方示例、最小规模 `n = 3` 下中心节点在前两条边中的全部 4 种位置组合 `(0,0)` / `(0,1)` / `(1,0)` / `(1,1)`，以及最大规模 `n = 100000` 的星型图。

C++ 侧（Google Test）：

{% raw %}
```cpp
TEST(Daily, 1791) {
    Solution solution;

    // 官方示例
    vector<vector<int>> edges1 = {{1, 2}, {2, 3}, {4, 2}};
    EXPECT_EQ(solution.findCenter(edges1), 2);

    vector<vector<int>> edges2 = {{1, 2}, {5, 1}, {1, 3}, {1, 4}};
    EXPECT_EQ(solution.findCenter(edges2), 1);

    // 最小规模 n = 3（2 条边），覆盖中心节点在前两条边中的全部 4 种位置组合
    vector<vector<int>> pos_00 = {{1, 2}, {1, 3}};  // (0, 0)
    EXPECT_EQ(solution.findCenter(pos_00), 1);

    vector<vector<int>> pos_01 = {{2, 1}, {3, 2}};  // (0, 1)
    EXPECT_EQ(solution.findCenter(pos_01), 2);

    vector<vector<int>> pos_10 = {{1, 3}, {3, 2}};  // (1, 0)
    EXPECT_EQ(solution.findCenter(pos_10), 3);

    vector<vector<int>> pos_11 = {{1, 2}, {3, 2}};  // (1, 1)
    EXPECT_EQ(solution.findCenter(pos_11), 2);

    // 较大规模星型图（n = 100000，中心节点为 100000）
    constexpr int kN = 100000;
    constexpr int kCenter = 100000;
    vector<vector<int>> large_edges;
    large_edges.reserve(kN - 1);
    for (int node = 1; node < kN; ++node) {
        if (node % 2 == 0) {
            large_edges.push_back({kCenter, node});
        } else {
            large_edges.push_back({node, kCenter});
        }
    }
    EXPECT_EQ(solution.findCenter(large_edges), kCenter);
}
```
{% endraw %}

Python 侧：

```python
def test_solution() -> None:
    solution = Solution()

    # 官方示例
    assert solution.findCenter([[1, 2], [2, 3], [4, 2]]) == 2
    assert solution.findCenter([[1, 2], [5, 1], [1, 3], [1, 4]]) == 1

    # 最小规模 n = 3（2 条边），覆盖中心节点在前两条边中的全部 4 种位置组合
    assert solution.findCenter([[1, 2], [1, 3]]) == 1  # (0, 0)
    assert solution.findCenter([[2, 1], [3, 2]]) == 2  # (0, 1)
    assert solution.findCenter([[1, 3], [3, 2]]) == 3  # (1, 0)
    assert solution.findCenter([[1, 2], [3, 2]]) == 2  # (1, 1)

    # 较大规模星型图（n = 100000，中心节点为 100000）
    n = 100000
    center = 100000
    large_edges = [[center, node] if node % 2 == 0 else [node, center] for node in range(1, n)]
    assert solution.findCenter(large_edges) == center
```

Rust 侧在 `#[test] fn test_find_center()` 中对 `find_center` 进行了单元测试验证。

## 总结

- 星型图中中心节点度数为 `n - 1`、其余叶子节点度数全为 `1`，因此中心节点是任意两条边的唯一公共顶点；
- 只需比较前两条边 `edges[0]` 与 `edges[1]` 即可在严格 `O(1)` 时间和 `O(1)` 空间内零额外哈希开销地定位中心；
- 哈希表查重法在合法星型图上同样在读完第 2 条边前即提前返回，以极小的常数哈希开销换取更通用的查重直觉；
- 测试时覆盖前两条边公共顶点的全部 4 种下标位置组合，即可完整验证核心判断分支。
