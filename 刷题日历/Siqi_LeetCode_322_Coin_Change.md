# 322. Coin Change（零钱兑换）

> 状态：2026-12-20 复现专场第 2 题。从「完全不知道怎么写」起步，经四轮修改完成自顶向下 DP（回溯 + 备忘）。概念脚手架由 Claude 逐步给（状态定义、inf 标记、+1 的含义、memo 键只记 rem），每一版代码均为她本人写出并修正。

## 题目

给硬币面额 coins 和总金额 amount，求凑出 amount 的最少硬币数；凑不出返回 -1。每种面额无限次（放回抽取求和）。

## 解法（自顶向下 DP：递归 + 备忘）

状态只看还差多少：`backtracking(rem)` = 凑出 rem 的最少硬币数。

- 查表：rem 在 memo 里直接返回；
- 地基：rem == 0 → 0；rem < 0 → inf（死路；**不能用 -1 当内部标记**，因为上一层会无差别 +1，-1+1=0 会被 min 误选）；
- 转移：对每个面额 c，候选 = backtracking(rem − c) + 1（+1 是刚用掉的这一枚），取最小；
- 记账：算完存 memo[rem] 再返回；凑不出的真状态也存（值 inf），避免重复白搜；
- 交卷：最外层把 inf 翻译成题目要的 -1。

```python
class Solution:
    def coinChange(self, coins: list[int], amount: int) -> int:
        memo = {}
        def backtracking(rem):
            if rem == 0:
                return 0
            if rem < 0:
                return float("inf")
            if rem in memo:
                return memo[rem]
            best = float('inf')
            for i in coins:
                best = min(best, backtracking(rem - i) + 1)
            memo[rem] = best
            return best
        coinchange = backtracking(amount)
        return -1 if coinchange == float('inf') else coinchange
```

验证：官方三例 + 贪心反例 [1,3,4]/6=2 + 大用例 [186,419,83,408]/6249=20 + 300 组随机对拍自底向上 DP，全过。

## 复杂度

时间 O(amount × len(coins))，空间 O(amount)。

推导（2026-12-20 晚补，考场上就这么算）：

1. **数状态**：rem 只能取 0..amount，共 amount + 1 个状态；
2. **每个状态只真算一次**：算完存 memo，之后再问直接查表返回；
3. **每个状态的工作量**：一个 for 循环试 len(coins) 种面额，每次是查表/+1/比大小的 O(1) 零活；
4. 相乘 = (amount + 1) × len(coins)。例：amount=11、3 种面额 → 36 步量级；amount=6249、4 种面额 → 25000 步。

对比：没有 memo 时，递归树每层分 len(coins) 个叉、深可达 amount 层，节点数指数级。DP 估复杂度的通用口诀：**状态数 × 每状态工作量**。

> 注意：复杂度里的 amount 不是「某个具体数字」，而是规模变量——输入变大时工作量怎么涨，写的是规律不是某一次的用时。

## 本题卡点（复考时自查）

1. memo 的键只记影响未来的状态（rem），不记路径——路径键永远查不中。
2. 死路标记用 inf 不用 -1：+1 是无差别加的。
3. 循环里维护的 best 必须在循环外初始化，否则每轮被重置。
4. 记账（memo[rem] = best）和 return 缺一不可；最外层别忘了调用 + 翻译 + return。
5. rem 是传值数字，返回自动恢复，不需要手动「撤销选择」。

## 附：回溯模板与复杂度的理解（2026-12-20，Gemini 讲解 + Claude 核对）

322 是带备忘的搜索（自顶向下 DP），不是经典回溯——经典回溯是把所有路径列出来（如 78 子集、46 全排列），做完 322 觉得回溯模板陌生是正常的。

回溯四零件（以 78 子集为例）：

- 状态：位置 start（只能往后挑，防重复）+ 当前路径 path；
- 选择：nums[i]（i 从 start 起）；
- 做选择 / 撤销：path.append → 递归 dfs(i+1) → path.pop()，撤销保证兄弟分支干净；
- 终止：子集题每个节点都是合法解，循环走完自然结束。收结果必须 path.copy()，否则 path 被 pop 空后 res 里全变空列表。

回溯复杂度估法：**时间 ≈ 搜索树节点总数 × 每节点工作**。子集每元素选/不选 → 2^n 个结果（n=20 约一百万，n=40 约 10^12 超时），每节点 copy 一次 path 是 O(n)，总时间 O(n·2^n)；全排列 O(n·n!)。空间看递归深度 + 当前 path 长度 = O(n)，退回时栈帧与 path 都 pop、内存复用。

何时加 memo 变 DP：子问题重叠 + 只问最优值/计数/可行性、不问路径，且状态能压成几个数。自检口诀：要「列出所有解」→ 回溯；只问「最少/多少/能不能」→ 加 memo。

> 核对标注：Gemini 举 [1,3,4] 凑 6 时误写「再走 2」（面额无 2），该例作废，以 [1,2,5] 例为准；它把子集的 8、全排列的 120 说成节点数，实为结果/叶子数，真实节点更多，但 O(n·2^n)、O(n·n!) 的结论不受影响。
