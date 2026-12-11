# LeetCode 1. Two Sum

## 题目

Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`. You may assume that each input would have exactly one solution, and you may not use the same element twice. You can return the answer in any order.

中文：给一个数组 `nums` 和一个整数 `target`，找出两个下标 `i`、`j`（`i ≠ j`），使 `nums[i] + nums[j] = target`。题目保证有唯一解，返回顺序不限。

## 题意理解

- 输入：数组 + 目标和
- 输出：两个下标
- 关键：同一个元素不能用两次；题目保证有解

## 暴力解法

两个数一个一个试，共 `n(n-1)/2` 对，量级 **O(n²)**。

每走到一个数 `x`，要在剩下的数里搜 `target - x` 是否存在，搜一次 O(n)，所以总共 O(n²)。

## 瓶颈

走到 `x` 时，只需要知道一件事：**`target - x` 以前出现过没有**。

需要一个能瞬间查“以前出现过没有”的结构 → **哈希表**。

触发句：**“我需要记住看过的数，用哈希表查配对。”**

## 思路：边走边记

- 查：当前 `x` 在不在 map 里
- 存：把 `target - x → 下标 i` 存进 map
- 找到就返回 `[map[x], i]`

注意：**查和存必须配对**。存的是 `target - x`，查的就是 `x` 本人；如果存 `num`，就要查 `target - x`。混用会漏解。

## 走查：nums = [2, 7, 11, 15]，target = 9

| i | x | 查 x 在 map 里？ | map 变化 | 结果 |
|---|---|---|---|---|
| 0 | 2 | 2 不在 `{}` | 存 `7 → 0` | 继续 |
| 1 | 7 | 7 在 `{7: 0}` | — | 返回 `[0, 1]` |

易错复盘：最初版本查的是 `target - x`（走到 7 时查 2），而 map 里只有 7，错过答案；改查 `x` 本人后通过。

## 答案代码

```python
class Solution(object):
    def twoSum(self, nums, target):
        """
        :type nums: List[int]
        :type target: int
        :rtype: List[int]
        """
        TheMap = {}

        for i in range(len(nums)):
            if nums[i] in TheMap:
                return [i, TheMap[nums[i]]]
            TheMap[target - nums[i]] = i
        return []
```

注：返回顺序判题不限，`[1, 0]` 也能过；习惯写法是先出现的下标在前，即 `[TheMap[nums[i]], i]`。

## 易错点

1. **查存不配对**：存 `target - x` 却查 `target - x` → 漏解。查和存要成对。
2. **`dict[key].append(i)`**：key 不存在时，先报 `KeyError`；字典放值用 `d[k] = v`，有则覆盖、无则创建。`.append` 是列表的方法。
3. **无解返回**：题目保证唯一解；兜底 `return []`（返回类型是 `List[int]`，不能 `return -1`）。

## 复杂度

- **时间 O(n)**：每个数一次哈希查 + 一次哈希存，都是 O(1) 均摊；只扫一遍。
- **空间 O(n)**：map 最多存 n 个键值对。

## 一句话总结

边走边记：每到一个数，先问 `target - x` 见过没有（哈希表 O(1) 查），没见过就把 `target - x` 存下来。
