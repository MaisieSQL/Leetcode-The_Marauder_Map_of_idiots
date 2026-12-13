# LeetCode 217. Contains Duplicate

## 题目

Given an integer array `nums`, return `true` if any value appears at least twice in the array, and return `false` if every element is distinct.

中文：给一个整数数组，如果任何数字出现至少两次返回 true，全部不重复返回 false。

例：[1,2,3,1] → true；[1,2,3,4] → false；[1,1,1,3,3,4,3,2,4,2] → true。

## 题意理解

- 输入：整数数组
- 输出：布尔值，有重复 true，无重复 false

## 思路：set 去重比长度

`set(nums)` 自动去掉重复。如果去重后长度和原来一样，说明没有重复；变短了，说明有重复。

触发句：**“有没有重复，set 去重后比长度。”**

## 答案代码

```python
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        if len(nums) == len(set(nums)):
            return False
        else:
            return True
```

一行版：`return len(nums) != len(set(nums))`。

## 复杂度

- **时间 O(n)**：建 set 一遍。
- **空间 O(n)**：set 存所有不同数字。

## 其他解法（面试追问）

- **排序 + 相邻比较**：O(n log n) 时间，O(1) 额外空间（原地排序）。空间换时间。
- **一遍扫 + set 提前退出**：边扫边查，见到重复立刻 return True，不用扫完。平均更快。

## 一句话总结

set 去重，长度变短就是有重复。
