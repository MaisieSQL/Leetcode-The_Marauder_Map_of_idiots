# 3. Longest Substring Without Repeating Characters（无重复字符的最长子串）— Medium

- 日期：2026-12-23（第 7 批第 4 题）
- 档位：**半引导档**——最优解法是她自己提出来的：不用 Muse 给的 set+逐格缩窗版，她直接说"应该用 map + 毛毛虫，map 记录每个元素上一次出现的位置"，left 跳跃版 O(n)。结构三问首次执行（驱动/账本/答案更新先过再写）。唯一被点的一处：left 只进不退的 `max` 护栏（开写前已提醒，v1 仍漏装，`"abba"` 反例后她自己补上，还顺手把两分支合并成无条件更新 map 的干净版）。
- 结果：本地全套验证通过（官方三例 + `"abba"`/`"dvdf"`/`"tmmzuxt"` + 500 组随机对拍），待她在 LeetCode 提交确认（提交前删 print）。
- GitHub 推送：她自己推。

## 定稿代码（她的）

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        Mymap = {}
        left = 0
        max_len = 0
        for right in range(len(s)):
            if s[right] in Mymap:
                left = max(left, Mymap[s[right]] + 1)
            Mymap[s[right]] = right
            max_len = max(max_len, right - left + 1)
        return max_len
```

## 关键点

- 约束翻译：窗口里每个字符最多出现 1 次（变长窗口）。
- map 记**最后出现位置**：字符重复时 left 直接跳到 `上次位置 + 1`，省掉逐格缩窗的 while。
- **护栏**：`left = max(left, ...)`——上次位置可能已经在窗口外（如 `"abba"` 第二个 a，上次在 0、left 已在 2），left 绝不能回退；漏了它 `"abba"` 会误报 3（实为 2）。
- map 每轮无条件更新为当前位置；max_len 每轮在合法状态下更新。

- 复杂度：时间 O(n)，空间 O（字符集大小）。
