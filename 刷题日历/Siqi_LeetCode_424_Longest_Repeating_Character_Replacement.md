# 424. Longest Repeating Character Replacement（替换后的最长重复字符）— Medium

- 日期：2026-12-23（第 7 批第 5 题）
- 档位：**引导档**——专题识别是她自己的（一眼认出"和 1004 一样，毛毛虫技法"，模板复用的实证）。v1 的误解有一半是 Muse 的措辞含糊造成的（"出现最多的那个字符"没说清是**每个窗口现选**，她理解成全程钦定一个）。最终代码由 Muse 按她 22:33 的要求给出，她的骨架（for right + 频次账本 + while 缩窗）没动。
- 结果：本地全套验证通过（官方例 4 + 边角 + 300 组随机对拍），待她在 LeetCode 提交确认。
- GitHub 推送：她自己推。

## 定稿代码

```python
class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        left = 0
        count = {}
        max_count = 0
        max_len = 0
        for right in range(len(s)):
            count[s[right]] = count.get(s[right], 0) + 1
            max_count = max(max_count, count[s[right]])
            while (right - left + 1) - max_count > k:
                count[s[left]] -= 1
                left += 1
            max_len = max(max_len, right - left + 1)
        return max_len
```

## 关键点

- 合法条件：**窗口长度 − 窗口内最高频次 ≤ k**（要改的 = 除了冠军之外的所有字符）。
- "最高频次"是**每个窗口现算**的：冠军随窗口滑动换人，绝不能开局在全串里钦定一个目标字母（她 v1 就钦定了 `sorted(Counter(s))[0]`，还是按字母序选的，`"ABBB"` 该统一成 B 却得 2）。
- 账本是流水账：进窗 +1、出窗 −1，**绝不每轮重数**（重数 = O(n²)，毛毛虫白养）。`max_count` 只在进窗时更新，缩窗时不下调（标准写法）。
- v1 的另一处错：`if left != changeItem` 拿下标（int）和字符比，恒为真——比对象要用 `s[left]`（角色/对象混淆，977 同科）。
- dict 计数写法：`count[ch] = count.get(ch, 0) + 1`；先判 `not in` 再对缺失 key 做 `+= 1` 会 KeyError。

- 复杂度：时间 O(n)，空间 O（字符集，≤26）。
