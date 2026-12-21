# 11. Container With Most Water

## 题目要点

height[i] 是第 i 块竖板的高度，选两块板与 x 轴围成容器，装水量 = 较矮板高度 × 两板距离（下标之差）。求最大值。例：[1,8,6,2,5,4,8,3,7] → 49。

## 思路（她一遍说全的版本）

双指针从两端起步，另设 maxhold 记录一路出现的最大水量。每轮先算当前这对的面积、更新 maxhold，再移动指针，直到 left < right 被破坏。

**移动规则：永远推进矮的那块**。因为面积被矮板卡住：宽度往里收必然减 1，动高板则高度纹丝不动、面积只减不增；动矮板才有机会换到更高的板、把上限抬起来。这也正是「每次只能淘汰一个候选」的对撞指针逻辑——矮板配当前对面的高板已是它能达到的最好结果（再往里宽度更小、高度仍被它自己卡住），可以安全淘汰。

## 代码（她的最终版）

```python
class Solution:
    def maxArea(self, height: list[int]) -> int:
        maxhold = float('-inf')
        left = 0
        right = len(height) - 1
        while left < right:
            maxhold = max(maxhold, (right - left) * min(height[left], height[right]))
            if height[left] < height[right]:
                left += 1
            else:
                right -= 1
        return maxhold
```

验证：官方例 + 5 组 + 300 组随机与暴力枚举对拍，全过。

## 卡点（三版）

v1 三处叠错：① 先移动再算面积——最宽的一对永远没被算到；② 宽度写成 right-left+1（距离就是下标之差，不 +1）；③ maxhold 用赋值覆盖而非取 max，最后返回的是最后一对的面积。v2 修好顺序与宽度，漏了第 ③ 条；v3 一行补上 max()，全过。「设计时说了要记最大值、代码里却写成覆盖」——意图和落实之间要回头对一遍。

## 复杂度

时间 O(n)（两指针各走一遍），空间 O(1)。
