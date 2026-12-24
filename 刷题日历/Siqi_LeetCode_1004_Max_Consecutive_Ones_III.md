# 1004. Max Consecutive Ones III（最大连续 1 的个数 III）— Medium

- 日期：2026-12-23（第 7 批第 3 题）
- 档位：**引导档**——题意转换是她的（"窗口里 0 最多 k 个"由她答出；"花 k、退款、maxlen"机制也是她先说出来的；"毛毛虫"的比喻是她自己总结的）。但代码组装两版都塌了（结构洞见下），最后由 Muse 给骨架、她填空，第一次还把两个空都填错位，经讲解后改对。
- 结果：本地全套验证通过（官方例 6 + 边角 + 300 组随机对拍），待她在 LeetCode 提交确认。
- GitHub 推送：她自己推。

## 定稿代码

```python
class Solution:
    def longestOnes(self, nums: list[int], k: int) -> int:
        left = 0
        zeros = 0
        max_len = 0
        for right in range(len(nums)):
            if nums[right] == 0:
                zeros += 1
            while zeros > k:
                if nums[left] == 0:
                    zeros -= 1
                left += 1
            max_len = max(max_len, right - left + 1)
        return max_len
```

## 她的两版为什么塌（结构课）

- v1（for 固定 left + while 手动走 right）：else 分支什么都不动 → 死循环；right 无边界 → IndexError；**k 只花不退**——她想出来的退款口没写进代码。
- v2（双层 for）：**for 循环里手动 `right += 1` / `left += 1` 是白加的**——for 每轮按 range 重新赋值，手动加减被覆盖；max_len 只在 else 更新，顺到底的窗口没被量过（`[0,1]` k=1 返回 0）；k 全程共用、花光不退。
- 填空版两错：退款看的是 `nums[right]`（应看离开窗口的 `nums[left]`——退款盯出门的人）；长度写 `right - left`（应 +1，下标距离 ≠ 元素个数，11 的宽度坑复发）。

## 原理（她自己的话）

毛毛虫：头（right）往前拱，账本记窗口里 0 的个数；超 k 了身子（left）往前收，收走 0 就退款。left 永不回头——最优窗口的左端不可能回到当前 left 的左边（只会装进更多 0）。每个元素进一次、出一次，O(n)。

- 复杂度：时间 O(n)，空间 O(1)。
