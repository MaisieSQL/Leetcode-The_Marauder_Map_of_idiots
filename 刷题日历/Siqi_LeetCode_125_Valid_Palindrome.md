# 125. Valid Palindrome（验证回文串）— Easy

- 日期：2026-12-22（第 6 批第 2 题）
- 档位：**半引导档**——结构全是她自己的（双指针边走边跳过非字母数字，比她口头计划的"先清洗再判"还省空间，是 O(1) 版）；Muse 只给了 `isalnum()` 这个 API；唯一一处错是计划里说过、代码里漏掉的大小写，一轮改对。
- GitHub 推送：她自己推（文件夹 `刷题日历/`）。

## 题目

字符串 `s` 只看字母和数字、忽略大小写，判断是否回文。

例：`"A man, a plan, a canal: Panama"` → true；`"race a car"` → false；`" "` → true；`"0P"` → false（数字也算，0≠p）。

## 她的解法（定稿，原样）

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        left, right = 0, len(s)-1
        while left < right:
            if not s[left].isalnum():
                left += 1
            elif not s[right].isalnum():
                right -= 1
            else:
                if s[left].lower() == s[right].lower():
                    left += 1
                    right -= 1
                else:
                    return False
        return True
```

## 过程记录

- v1 唯一错：比较时没转小写，`"A man..."` 首尾 'A' vs 'a' 判 False。她的口头计划里本来有"全小写"这步，写代码时漏了——计划对、执行漏，一轮补回。
- 结构亮点：没建清洗串，双指针在原串上跳过无效字符——空间 O(1)，优于"先清洗"版的 O(n)。

## 验证（Muse 跑测，2026-12-22）

官方 3 例 + `"0P"` + `"ab_a"` + `"No 'x' in Nixon"` + 空串 + 300 组随机对照暴力清洗法，全过。

## 复杂度

- 时间 O(n)，空间 O(1)。
