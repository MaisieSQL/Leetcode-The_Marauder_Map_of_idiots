# LeetCode 121. Best Time to Buy and Sell Stock

## 题目

You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day. You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock. Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return `0`.

中文：给一个股价数组 `prices`，只能买卖一次（先买后卖），返回最大收益。如果没有任何收益（比如一路下降），返回 0。

## 题意理解

- 输入：每天的股价数组
- 输出：一次买卖的最大利润
- 限制：只交易一次；买必须在卖之前
- 无收益返回 **0**，不是 -1（不买不卖，利润就是 0）

## 暴力解法

每对买卖日都试：买入日 i 从左到右，卖出日 j 在 i 之后，记录最大差值。**O(n²)**，n 最大 10⁵，提交直接 Time Limit Exceeded（实测）。

瓶颈：内层循环对每个卖出日反复找“它之前最低的买入价”，同一个最低价被重算无数次。

## 坑：先找全局最小，再找它之后最大

第一直觉是贪心：找最小数字，再找这个数字之后最大的数字，差值就是答案。反例：

prices = [3, 5, 1, 2]：全局最小是 1，它之后最大是 2，差 = 1。但正确答案是 2（3 买、5 卖）。

问题出在：**看的是 maxdiff，不是最小数字。** 最小价只是工具，目标是差值最大。全局最小出现得太晚时，它之前的利润机会就被漏掉了。

## 思路：一遍扫，记最低价

从左往右扫一遍，记两个变量：

- `minval`：到目前为止见过的最低价
- `maxdiff`：到目前为止的最大利润

每到一天，先更新最低价，再算“今天卖掉”的利润 `prices[i] - minval`，更新 maxdiff。因为 minval 只来自今天或之前，买入日自动在卖出日之前，顺序天然合法。

触发句：**“记住到目前为止的最低价，每天算今天卖的利润，取最大。”**

## 走查：prices = [7, 1, 5, 3, 6, 4]

| i | prices[i] | minval | 今天卖的利润 | maxdiff |
|---|---|---|---|---|
| 0 | 7 | 7 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 |
| 2 | 5 | 1 | 4 | 4 |
| 3 | 3 | 1 | 2 | 4 |
| 4 | 6 | 1 | 5 | 5 |
| 5 | 4 | 1 | 3 | 5 |

返回 5（1 买、6 卖）。一路下降 [7,6,4,3,1]：minval 天天刷新，今天卖的利润天天是 0，返回 0。

## 答案代码

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        minval = prices[0]
        maxdiff = 0
        for i in range(len(prices)):
            minval = min(minval, prices[i])
            maxdiff = max(maxdiff, prices[i] - minval)
        return maxdiff
        # 暴力版 O(n²)，TLE：
        # maxdiff = 0
        # for i in range(len(prices)):
        #     for j in range(i, len(prices)):
        #         if prices[j] > prices[i]:
        #             maxdiff = max(maxdiff, prices[j] - prices[i])
        # return maxdiff
```

注：先更新 minval 再算利润没问题——如果今天就是最低价，今天卖的利润是 0，不会误报。

## 复杂度

- **时间 O(n)**：一遍扫。
- **空间 O(1)**：两个变量。

## 易错点

1. **无收益返回 0**，不是 -1。
2. **全局最小陷阱**：先找全局最小再找之后最大，会漏掉最小值出现之前的利润（[3,5,1,2]）。目标是 maxdiff，最低价要“到目前为止”地记。
3. **暴力 O(n²) 必 TLE**：n 到 10⁵ 时双重循环过不了。

## 一句话总结

一遍扫记住到目前为止的最低价，每天算今天卖的利润，maxdiff 取最大。看的是差值，不是最小数字。
