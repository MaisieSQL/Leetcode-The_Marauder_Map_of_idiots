# LeetCode 2239. Find Closest Number to Zero

## 题目

Given an integer array `nums` of size `n`, return the number with the value closest to `0` in `nums`. If there are multiple answers, return the number with the largest value.

中文：给一个数组 `nums`，找到离 0 最近的那个数。如果有多个（比如 -2 和 2 离 0 一样近），返回其中最大的那个。

## 题意理解

- 输入：整数数组
- 输出：一个数（数组里的元素本身，不是下标）
- 判断规则：**谁的 abs 更小谁赢；abs 一样大，取数值更大的那个**

## 版本一：defaultdict 分组

思路：按 abs 值分组，key 是距离，value 是这个距离下所有数的列表。建完后，最小 key 就是最近距离，取那组里最大的数。

```python
from collections import defaultdict

class Solution:
    def findClosestNumber(self, nums: list[int]) -> int:
        d = defaultdict(list)
        for i in range(len(nums)):
            d[abs(nums[i])].append(nums[i])
        return max(d[min(d)])
```

- `min(d)`：min 作用在 dict 上，默认比的是 key，拿到最小的 key（最近距离）
- `max(d[min(d)])`：最近距离那组里取最大的数（平局规则）

复杂度：时间 **O(n)**，空间 **O(n)**（整个 map 都建出来了）。

## 版本二：一遍扫，最优解

思路：不用建 map。一遍扫过去，只记住当前最好的 `best`，新数 `i` 满足任一条件就换掉 best：

1. 更近：`abs(i) < abs(best)`
2. 一样近且更大：`abs(i) == abs(best) and i > best`

```python
class Solution:
    def findClosestNumber(self, nums: list[int]) -> int:
        best = nums[0]
        for i in nums:
            if abs(i) < abs(best) or (abs(i) == abs(best) and i > best):
                best = i
        return best
```

复杂度：时间 **O(n)**，空间 **O(1)**。

## 走查：nums = [-4, -2, 1, 4, 8]

| i | abs(i) | best（比较前） | 换吗 | best（比较后） |
|---|---|---|---|---|
| -4 | 4 | -4 | abs 一样，i 不大于 best，不换 | -4 |
| -2 | 2 | -4 | 2 < 4，更近，换 | -2 |
| 1 | 1 | -2 | 1 < 2，更近，换 | 1 |
| 4 | 4 | 1 | 4 > 1，不换 | 1 |
| 8 | 8 | 1 | 8 > 1，不换 | 1 |

返回 1。平局验证：`[2, -2]` 返回 2，`[-2, 2]` 也返回 2；`[-10000, -10000]` 返回 -10000。

## 调试记录（两个坑，都是跑反例看出来的）

**坑 1：距离和数值混着比。** 第一版最优解写成 `best = 1000000`，比较 `abs(i) < best`，换的时候 `best = min(best, i)`。跑 `nums = [-4, 1]`：best 先变成 -4，然后 i = 1 时 `abs(1) = 1 < -4` 不成立，更近的 1 被挡掉，返回 -4。问题：best 存的是**数本身**，不能拿它跟 abs(i) 这个**距离**直接比。改法：best 初始化为 `nums[0]`，比较时两边都取 abs，换的时候直接 `best = i`。

**坑 2：平局无条件换。** 第二版写成 `if abs(i) <= abs(best)`。跑 `nums = [2, -2]`：i = -2 时 abs 一样大，条件成立，best 被换成 -2，返回 -2。`<=` 让“最后一个赢”，而不是“大的赢”。改法：把条件拆成两个情况——更近就换；一样近、且 i 更大才换。

## 易错点

1. **`abs[nums[i]]`**：abs 是函数，调用用圆括号 `abs(nums[i])`。方括号是取下标，`abs[...]` 直接报错。
2. **变量名别叫 `map`**：会盖掉 Python 内置的 map 函数。
3. **best 存数值，比较比距离**：两边都取 abs 再比，不要一边距离一边数值。
4. **平局条件要拆开写**：`<=` 会把平局规则吃掉。

## 这题问清的字典语法

- `d[k] = v`：key 不存在就创建，存在就覆盖。两种情况都用它，不用先判断。
- `.append` 是**列表**的方法，不是字典的。只有值本身是列表时才能 `d[k].append(v)`，且 key 必须已存在。
- 不确定 key 在不在：
  - 写：直接 `d[k] = v`
  - 读：`d.get(k, 默认值)`，没有就返回默认值，不报错
  - 往列表里攒：`d.setdefault(k, []).append(v)`
  - 数值累加：`d[k] = d.get(k, 0) + 1`
- `defaultdict`：key 不存在时自动建默认值。`defaultdict(list)` 攒列表（图论邻接表就靠它），`defaultdict(int)` 计数。坑：读 `d[k]` 会自动创建 key，查“在不在”要用 `k in d`。
- 排序：dict 只记插入顺序，不自动排序。按 key 从小到大遍历用 `for k in sorted(d)`；`sorted(d.items())` 得到排好的键值对列表。
- `min(d)` / `max(d)`：作用在 dict 上默认比 key。

## 一句话总结

离 0 最近 = abs 最小，平局取大。一遍扫记住当前最好，两个换人条件：更近，或者一样近且更大。
