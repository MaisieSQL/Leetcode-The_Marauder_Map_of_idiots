# 42. Trapping Rain Water（接雨水）— Hard

- 日期：2026-12-22 开题（公式），2026-12-23 上午完赛
- 档位：**半引导档**——核心公式她自己推出（"找左右最高、水位线减当下高度、累加"，她称"微积分思路"）；双指针走法由 Muse 逐步摆局、她逐步手推完官方例全程；代码她独立写成；唯一的 bug（相遇点漏结算）经 Muse 指出"少了 1、少结算一根"后，她自己定位并改对，还自发加 print 追踪。
- GitHub 推送：她自己推（文件夹 `刷题日历/`）。

## 核心公式（她自己的话整理）

位置 i 的水位 = min(左边最高, 右边最高)（木桶短板）；存水 = 水位 − height[i]；逐位累加（离散积分）。

## 定稿代码（她的原稿，仅去掉调试 print）

```python
class Solution:
    def trap(self, height: list[int]) -> int:
        left, right = 0, len(height) - 1
        left_max, right_max = height[0], height[len(height) - 1]
        water = 0
        while left <= right:
            if left_max < right_max:
                left_max = max(left_max, height[left])
                water += left_max - height[left]
                left += 1
            else:
                right_max = max(right_max, height[right])
                water += right_max - height[right]
                right -= 1
        return water
```

验证：官方两例（6 / 9）+ 2000 组随机对拍暴力解，全过。

## 双指针为什么成立

哪边的 max 小，先结算哪边当前这根：短板侧的水位已被本侧 max 钉死，对侧再高也抬不动它，所以不用等对侧看完。指针相向而行，每根只结算一次。

## 本题的坑（她亲历）

初稿 `while left < right` 返回 5（应为 6）：左右指针在下标 6 相遇时循环提前结束，**相遇点那根从未结算**（它头上有 1 的水）。改 `left <= right` 后相遇点被结算一次且只一次，全过。教训：先结算后移动的写法，相遇点要靠 `<=` 收尾。

## 复杂度

- 时间 O(n)（每根结算一次），空间 O(1)。
- 对照：逐位往两边扫找最高是 O(n²)；预计算左右最高数组是 O(n) 时间 O(n) 空间。
