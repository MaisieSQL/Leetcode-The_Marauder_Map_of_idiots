# LeetCode 238. Product of Array Except Self

## 题目

Given an integer array `nums`, return an array `answer` such that `answer[i]` is equal to the product of all the elements of `nums` except `nums[i]`. The product of any prefix or suffix of `nums` is guaranteed to fit in a 32-bit integer. You must write an algorithm that runs in `O(n)` time and without using the division operation.

中文：给一个数组 `nums`，返回数组 `answer`，其中 `answer[i]` 是除了 `nums[i]` 之外其他所有元素的乘积。必须 O(n) 时间，且不能用除法。

## 题意理解

- 输入：整数数组
- 输出：同样长度的数组，每个位置是“除自己外所有数的乘积”
- 限制：不能用除法；O(n) 时间
- 除法为什么不行：题目明令禁止；而且数组里有 0 时总乘积是 0，除以谁都救不回来

## 暴力解法

每个位置 i，把其他所有数挨个乘一遍。n 个位置 × 每个乘 n-1 个数，**O(n²)**。

瓶颈：重复劳动。算 answer[i] 和 answer[i+1] 时，几乎把同样的数又乘了一遍。每个位置左边那一坨乘积、右边那一坨乘积，被反复重算。

## 思路：左右乘积

把 answer[i] 拆成两半：

- `left[i]` = i 左边所有数的乘积（不含 nums[i]）
- `right[i]` = i 右边所有数的乘积（不含 nums[i]）
- `answer[i] = left[i] * right[i]`

left 从左往右扫一遍就能算：一个变量记着“到目前为止的乘积”，边走边乘边记。right 反过来从右往左扫。两边缺的那一侧（i = 0 没有左边，i = 最后一个没有右边）按 1 算。

触发句：**“除自己外的乘积 = 左边乘积 × 右边乘积，先各扫一遍存好。”**

## 走查：nums = [1, 2, 3, 4]

| i | nums[i] | left[i]（左边乘积） | right[i]（右边乘积） | answer[i] |
|---|---|---|---|---|
| 0 | 1 | 1（左边没有） | 24（2×3×4） | 24 |
| 1 | 2 | 1（1） | 12（3×4） | 12 |
| 2 | 3 | 2（1×2） | 4（4） | 8 |
| 3 | 4 | 6（1×2×3） | 1（右边没有） | 6 |

answer = [24, 12, 8, 6]。带 0 验证：[-1,1,0,-3,3] → [0,0,9,0,0]，0 只影响别人不影响自己那格。

## 答案代码

```python
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        # [1,2,3,4]
        # left  = [1,1,2,6]
        # right = [24,12,4,1]
        left = [1] * len(nums)
        right = [1] * len(nums)
        p = 1
        for i in range(1, len(nums)):
            p *= nums[i-1]
            left[i] = p
        q = 1
        for j in range(len(nums)-2, -1, -1):
            q *= nums[j+1]
            right[j] = q
        res = [1] * len(nums)
        for k in range(len(nums)):
            res[k] = left[k] * right[k]
        return res
```

## 调试记录：IndexError 三处

第一版报错 `IndexError: list assignment index out of range`，出在 `left[i] = p`。逻辑是对的（left/right 两个数组手算都对），错在列表用法：

1. **`left = [1]` 然后 `left[1] = p`**：列表只有下标 0，下标 1 还不存在。**列表赋值不会创建新位置**——这是和字典最大的区别：字典 `d[k] = v` 时 key 不存在就创建，列表 `lst[i] = v` 时下标不存在直接报错。改法：先开好空间 `left = [1] * len(nums)` 再赋值，或者用 append 一个个长大。
2. **right 循环从最后一个下标开始**：j = len(nums)-1 时 `nums[j+1]` 越界。right 最后一个位置本来就是 1（右边什么都没有），循环从倒数第二个开始：`range(len(nums)-2, -1, -1)`。
3. **`res = []` 然后 `res[k] = ...`**：空列表没有下标 0，同样的错。改成 `res = [1] * len(nums)`。

## 复杂度

- **时间 O(n)**：扫三遍（left、right、合并），常数倍不算。
- **空间 O(n)**：left 和 right 两个额外数组（res 是输出，不算额外）。

## 面试追问：O(1) 额外空间

不用单独开 left/right，只用 res 一个数组：第一遍从左往右，把 left 乘积填进 res；第二遍从右往左，用一个变量记着 right 乘积，边走边乘到 res 上。

```python
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        n = len(nums)
        res = [1] * n

        left_prod = 1
        for i in range(n):
            res[i] = left_prod
            left_prod *= nums[i]

        right_prod = 1
        for j in range(n-1, -1, -1):
            res[j] *= right_prod
            right_prod *= nums[j]

        return res
```

（这一版是考试时贴在分隔线下面的参考版，还没自己默写过，下次复习时自己写一遍。）

## 易错点

1. **列表赋值不创建**：`lst[i] = v` 要求下标 i 已存在；要么预开 `[1] * n`，要么 append。字典正好相反。
2. **right 循环起点**：最后一个位置的 right 是 1，从倒数第二个开始算，别碰 `nums[j+1]` 越界。
3. **除法捷径**：被禁，且有 0 时直接崩。

## 一句话总结

除自己外的乘积 = 左边乘积 × 右边乘积。左右各扫一遍存好，再逐位相乘，O(n) 时间不用除法。
