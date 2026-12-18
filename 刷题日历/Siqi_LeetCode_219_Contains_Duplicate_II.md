# 219. Contains Duplicate II（存在重复元素 II）

> 状态：2026-12-18 完成。解法自己推出（dict 记上一次位置），两版各缺一半，第三版合对。

## 题目

`nums` 中是否存在两个不同下标 i、j，使 `nums[i] == nums[j]` 且 `abs(i - j) <= k`。

例：`[1,2,3,1]` k=3 → True；`[1,0,1,1]` k=1 → True；`[1,2,3,1,2,3]` k=2 → False。

## 思路（自己的）

- 第一反应是逐个 i 扫 ±k 窗口，O(n·k)，太贵。
- 化简：站在 i，只需知道这个数**上一次出现在哪**。上一次是最近的一次——连它都超出 k，更早的只会更远，所以 dict 里只存最后位置，旧值直接覆盖。

## 最终代码（自己写的）

```python
class Solution:
    def containsNearbyDuplicate(self, nums: list[int], k: int) -> bool:
        mymap = {}
        for i in range(len(nums)):
            if nums[i] in mymap and abs(mymap[nums[i]] - i) <= k:
                return True
            mymap[nums[i]] = i
        return False
```

验证：官方三例 + 反例 `[1,2,3,1,1]` k=1 → True + 500 组随机对暴力，全过。（`abs` 可省：从左往右扫，存的位置恒小于 i。）

## 两版 bug 复盘

1. **v1 有门卫没更新**：检查失败时不刷新位置，dict 里存的变成"第一次"而不是"上一次"——`[1,2,3,1,1]` k=1 漏报。教训：**"上一次"要靠每轮无条件更新来维护**。
2. **v2 有更新没门卫**：删掉了 `in` 判断，第一个元素就 KeyError。教训：**取值之前先问在不在**；`and` 短路正好把两件事串成一行——不在，右边不执行。

## 复杂度

时间 O(n)，空间 O(n)。

> 另有滑动窗口 set 版：只保留最近 k 个元素的集合，空间 O(min(n,k))，是这道题的空间最优形态；dict 版胜在代码更短。
