# 268. Missing Number（丢失的数字）

> 状态：2026-12-17 完成。set 版是自己的代码（改了三处）；求和版（最优解）代码由 Muse 给出、原理已讲明，待她日后自己复写一遍才算完全过关。

## 题目

数组 `nums` 含 n 个互不相同的数，每个都在 `[0, n]` 范围内。范围共 n+1 个数，数组只有 n 个，正好缺一个，返回缺的那个。

例：`[3,0,1]` → 2；`[0,1]` → 2；`[9,6,4,2,3,5,7,0,1]` → 8。

## 解法一：set 差集（我的第一版）

完整集合 `{0, 1, ..., n}` 减去 `set(nums)`，剩下的唯一元素就是答案。

```python
class Solution:
    def missingNumber(self, nums: list[int]) -> int:
        fullset = set()
        for i in range(len(nums) + 1):
            fullset.add(i)
        return (fullset - set(nums)).pop()
```

时间 O(n)，空间 O(n)。

**这版踩过的三个坑（重点）：**

1. `range(max(nums))`：range 不含右端点，集合先天少一个。
2. 边界用 `max(nums)` 而不是 `len(nums)`：max 取决于缺的是谁——缺的正好是 n 时，max 缩水成 n−1，"完整集合"跟着缩水，差集为空，`.pop()` 直接 KeyError。**凡是"完整范围"必须由题目给定的 n 定义，不能由数据本身的最大值定义。**
3. 差集是 set 不是 int：要用 `.pop()` 把元素取出来再返回。

## 解法二：排序对号（我的主意，未写完）

排序后第 i 个位置就该坐着 i 本人，第一个 `nums[i] != i` 的 i 就是答案；全对得上则缺的是 n，返回 `len(nums)`。

- 时间 O(n log n)（排序的成本，和 169 排序版同一笔账），空间 O(1)。
- 注意边界：循环只能查到下标 n−1，走到 `nums[n]` 会越界。

## 解法三：求和公式（最优解）

不变量思路：0 到 n 一个不缺时，总和被公式钉死为 `n(n+1)/2`；实际总和少了多少，缺的就是谁。

```python
class Solution:
    def missingNumber(self, nums: list[int]) -> int:
        n = len(nums)
        return n * (n + 1) // 2 - sum(nums)
```

时间 O(n)，空间 O(1)。验证：官方三例 + `[0]` → 1、`[1]` → 0，全过。

（补充：还有异或解法——把 0..n 和数组元素全部异或，成对的数互相抵消，剩下的是缺的那个。和 169 投票、735 对撞同属"消除"家族。）
