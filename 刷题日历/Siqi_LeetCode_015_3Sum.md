# 15. 3Sum（三数之和）— Medium

- 日期：2026-12-23（第 7 批第 1 题）
- 档位：**半引导档**——解法骨架全是她自己的：排序 + for 固定 i + 内层双指针（她从"三数和为零必含负数"推出排序有用），去重用 set 存 tuple 也是她的方案。Muse 只给了三处修正指路：命中后指针不动会死循环、append 的是下标不是值、tuple↔set↔list 的转换语法。
- 结果：LeetCode **Accepted**，1642 ms，beats 9.54%（她自己指出"不是最优解"）。
- GitHub 推送：她自己推（文件夹 `刷题日历/`）。

## 定稿代码（她的 Accepted 版）

```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        nums = sorted(nums)
        res = set()
        for i in range(len(nums)):
            left, right = i + 1, len(nums) - 1
            while left < right:
                if nums[left] + nums[right] + nums[i] > 0:
                    right -= 1
                elif nums[left] + nums[right] + nums[i] < 0:
                    left += 1
                else:
                    res.add((nums[i], nums[left], nums[right]))
                    left += 1
                    right -= 1
        return [list(t) for t in res]
```

验证：官方两例 + `[0,0,0]`/空/两元素边角 + 300 组随机对拍暴力解，全过。

## 她的三个初稿 bug（都已亲手修掉）

1. 命中后 left/right 不动 → 无限循环（和仍为 0，永远 append 同一组）。
2. `res.append([i, left, right])` 存的是下标不是值。
3. `return set(res)`：list 不可哈希，`TypeError: unhashable type: 'list'`——改存 tuple 进 set 解决。

## 标准版（跳重复）— 2026-12-23 晚补

她先自己试了三轮（`or`/`and` 写反、跳重复放 while 开头导致 `nums[right+1]` 越界、命中后丢指针移动），最后按她要求由 Muse 给出改法——**这一段记引导**，基础解仍是她的。她已看懂的原理（用 `[-2,0,0,2,2]` 手走过）：命中之后指针先各走一步，再回头比"新位置 vs 刚离开的位置"，相同就继续跳。

```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        nums = sorted(nums)
        res = []
        for i in range(len(nums)):
            if i > 0 and nums[i] == nums[i-1]:
                continue
            left, right = i + 1, len(nums) - 1
            while left < right:
                s = nums[i] + nums[left] + nums[right]
                if s > 0:
                    right -= 1
                elif s < 0:
                    left += 1
                else:
                    res.append([nums[i], nums[left], nums[right]])
                    left += 1
                    right -= 1
                    while left < right and nums[left] == nums[left-1]:
                        left += 1
                    while left < right and nums[right] == nums[right+1]:
                        right -= 1
        return res
```

验证：官方两例 + `[-2,0,0,2,2]` 等边角 + 300 组随机对拍全过。本地计时（重复值密集、n=3000）：标准版 0.001s vs set 版 0.527s，约 500 倍——慢的根源就是没跳重复时指针把所有重复组合都走了一遍。

## 复杂度

时间 O(n²)（排序 O(n log n) + 外层 n × 内层双指针 O(n)）；空间 O(1)（不计排序与结果）。
