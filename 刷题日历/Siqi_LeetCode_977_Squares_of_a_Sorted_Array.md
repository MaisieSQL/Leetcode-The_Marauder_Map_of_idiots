# 977. Squares of a Sorted Array（有序数组的平方）— Easy

- 日期：2026-12-22（第 6 批第 3 题）
- 档位：**半引导档**——"平方后最大必在两头"这个关键观察由 Muse 提问后给出；双指针从大往小填的结构是她写的。v1 把 right 一人两用（指针+写入位），v2 拆出 pos 但先减后写且漏最后一个，v3 全对。
- GitHub 推送：她自己推（文件夹 `刷题日历/`）。

## 题目

非递减数组 `nums`（含负数），每个元素平方后返回从小到大的新数组，要求 O(n)。

例：`[-4,-1,0,3,10]` → `[0,1,9,16,100]`；`[-7,-3,2,3,11]` → `[4,9,9,49,121]`

注：她先问"为什么不能直接平方再 sort"——能过，但 O(n log n)，不合 follow-up 的 O(n) 要求，面试会被追问。

## 她的解法（定稿，原样）

```python
class Solution:
    def sortedSquares(self, nums: list[int]) -> list[int]:
        res = [0]*len(nums)
        left, right = 0, len(nums)-1
        pos = len(nums)-1
        while left <= right:
            if nums[left]**2 < nums[right]**2:
                res[pos] = nums[right]**2
                right -= 1
            else:
                res[pos] = nums[left]**2
                left += 1
            pos -= 1
        return res
```

## 过程记录（两个坑都值得记）

- **v1：一变量两职**。`right` 既当 nums 右指针又当 res 写入位——右头连赢时两职恰好重合，第一步对；左头一赢就错位：else 里写的还是右头的平方，left 永不前进，跑出 `[0,1,0,9,100]`。教训：**指针和写入位是两个角色，必须两个变量**。
- **v2：顺序 + 边界**。拆出 pos 后把 `pos -= 1` 放在写入之前 → 整体左移一格、末位留 0；`while left < right` 在碰头时漏掉最后一个元素（`[-5]` 返回 `[0]`）。v3 改为先写后减 + `left <= right`，全过。

## 验证（Muse 跑测，2026-12-22）

官方 2 例 + 单元素 + 全正 + 全负 + `[0]` + 空数组 + 300 组随机对照 `sorted(x*x)`，全过。

## 复杂度

- 时间 O(n)，空间 O(n)（结果数组本身；额外空间 O(1)）。
