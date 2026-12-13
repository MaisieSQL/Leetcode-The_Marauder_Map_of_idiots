# LeetCode 228. Summary Ranges

## 题目

You are given a sorted unique integer array `nums`. A range `[a,b]` is the set of all integers from `a` to `b` (inclusive). Return the smallest sorted list of ranges that cover all the numbers in the array exactly. Each range `[a,b]` in the list should be output as `"a->b"` if `a != b`, or `"a"` if `a == b`.

中文：给一个从小到大排列、无重复的数组，把连续的数字总结成区间列表。连续一段写成 "a->b"，单个数字只写 "a"。

例：[0,1,2,4,5,7] → ["0->2", "4->5", "7"]。

## 题意理解

- 输入：升序、无重复的整数数组
- 输出：字符串列表，每段连续数字一个字符串
- 格式：段长 > 1 写 "a->b"，单个写 "a"；空数组返回 []

## 思路：扫一遍，断了就存

记 `start` 为当前段的头，从第二个元素往后扫：

- `nums[i] - nums[i-1] != 1` 说明断层，上一段在 nums[i-1] 结束，存起来，start 重置为 nums[i]。
- 存的时候判断：start == end 说明段里只有一个数，只写这个数；否则写 "start->end"。
- 循环结束后补存最后一段：它后面没有断层触发，不补存就会丢。

触发句：**“差不是 1 就断了，存上一段，重置段头；最后一段循环后补存。”**

## 走查：nums = [0, 1, 2, 4, 5, 7]

| i | nums[i] | 与前一个的差 | 动作 |
|---|---|---|---|
| 1 | 1 | 1 | 连续，继续 |
| 2 | 2 | 1 | 连续，继续 |
| 3 | 4 | 2 | 断了，存 "0->2"，start = 4 |
| 4 | 5 | 1 | 连续，继续 |
| 5 | 7 | 2 | 断了，存 "4->5"，start = 7 |
| 循环后 | — | — | 补存：start == end == 7，存 "7" |

结果 ["0->2", "4->5", "7"]。

## 答案代码

```python
class Solution:
    def summaryRanges(self, nums: list[int]) -> list[str]:
        if not nums:
            return []
        res = []
        start = nums[0]
        for i in range(1, len(nums)):
            if nums[i] - nums[i-1] != 1:   # 断了，上一段结束
                end = nums[i-1]
                if start == end:
                    res.append(str(start))
                else:
                    res.append(str(start) + "->" + str(end))
                start = nums[i]            # 新段从这里开始
        # 循环后补最后一段
        end = nums[-1]
        if start == end:
            res.append(str(start))
        else:
            res.append(str(start) + "->" + str(end))
        return res
```

## 调试记录

逻辑第一版就对了（差不是 1 就是断裂），卡的全是格式细节，三轮修改后由 Muse 给出完整版，Siqi 讲通全过程：

1. **负下标**：循环从 i = 0 开始时，`nums[i-1]` 是 `nums[-1]`（最后一个元素），第一步就误触发。循环要从 i = 1 开始。
2. **str() 不是 string()**；`"end"` 是写死的文字，要用变量 `str(end)`。
3. **append 直接存字符串**，套 `[]` 会变成列表套列表。
4. **单个判断的时机**：`if start == nums[i]` 每轮都跑，start 一更新就误存一个单数（多出 "4"）。单个还是段，要在存的那一刻看 start 和 end 是否相同。
5. **最后一段补存**：存只发生在断层时，全程不断（如 [0,1,2]）或最后一段（如 7）永远等不到断层，循环后必须补存一次。

## 复杂度

- **时间 O(n)**：一遍扫。
- **空间 O(1)** 额外（res 是输出）。

## 一句话总结

差不是 1 就断了，存上一段、重置段头；单个写单数，成段写 "a->b"；最后一段循环后补存。
