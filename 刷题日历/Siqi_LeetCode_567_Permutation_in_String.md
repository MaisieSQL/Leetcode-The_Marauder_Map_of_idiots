# 567. Permutation in String（字符串的排列）

## 状态

- 2026-12-27 晚首做：结构独立推出（定长窗口 + 计数账本 + 退款），代码 v1 三处病因，最终代码由 Muse 在她骨架上修复。她本人判定「完全没做出来，抄答案的」，记未完成。
- 2026-12-28 晨闭卷重做：**通过（半引导）**。结构独立复现（每次新账本、ok 旗、外层范围全对），写法四错经点名后一轮全改对，全套测试 + 300 随机对暴力全过。计入累计第 36 道。
- 复考：2027-04-07 周三闭卷，毕业标准 = 默写做法二（毛毛虫 O(n) 版）。

## 题目

s1 的某个 permutation（同一批字母、每个字母个数相同、顺序任意）是 s2 的子串 → 返回 True，否则 False。

关键转化（她自己推出的）：排列怎么变，**元素和各自的次数永远不变**，所以不用列排列（长度 10 就是 3628800 个，阶乘爆炸），只比**计数字账本**。

---

## 做法一：她的逐段试凑版（重做通过的版本）

思路：每个起点 i 开一本新账（Counter(s1)），从 i 往右逐个字母往账上减；减满一整段（长度 = len(s1)）就成功；中途碰到账上没有（或已减完）的字母，这段作废，换下一个起点重来。

from collections import Counter

class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        l1, l2 = len(s1), len(s2)
        for i in range(l2 - l1 + 1):
            Themap = Counter(s1)
            if s2[i] not in Themap:
                continue
            Themap[s2[i]] -= 1
            ok = True
            for right in range(i + 1, i + l1):
                if Themap.get(s2[right], 0) > 0:
                    Themap[s2[right]] -= 1
                else:
                    ok = False
                    break
            if ok == True:
                return True
        return False

要点：
- Themap 每次尝试**新建**——上一段失败不污染下一段。
- ok 是旗：内层走满 = 成功，中途 break = 失败，靠它区分（v1 的主犯就是没旗、直接 return True）。
- 判断用 Themap.get(ch, 0) > 0，不能用 in——计数减到 0，键还在，会假凑齐。

**复杂度：时间 O(l2 × l1)，空间 O(l1)。**
慢的原因：每个起点都要重建账本（O(l1)）+ 重扫窗口（O(l1)），一共 l2−l1+1 个起点。空间只有一本账，存 s1 的不同字母数（本题小写字母封顶 26）。

评价：逻辑完全是她自己的，面试讲得出来；输在重复劳动，不输在占地方。

---

## 做法二：毛毛虫双账本版（最优解）

思路：两本账——need 记 s1 要什么（只建一次，永不动）；window 记当前窗口里实际有什么。right 只往前爬：进一个加一；窗口超长（超过 len(s1)）就把最左边踢出去减一（退款）；每一步比一次 window == need，全等就是凑到了一个排列。

from collections import Counter

class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        need = Counter(s1)
        window = Counter()
        k = len(s1)
        for right in range(len(s2)):
            window[s2[right]] += 1
            if right >= k:
                out = s2[right - k]
                window[out] -= 1
                if window[out] == 0:
                    del window[out]
            if window == need:
                return True
        return False

要点：
- 账只建一次，永不重建；窗口永不解散，只是往前滚。
- 踢出最左 = 退款，和 1004 里 left 滑出窗口退回一个名额是同一招。
- window 计数减到 0 必须删键，否则和 need 比账时对不上。

**复杂度：时间 O(l1 + l2)，空间 O(l1)。**
s2 的每个字母只进窗口一次、出窗口一次，没有任何重扫，所以是线性。

---

## 为什么做法一不是毛毛虫（2026-12-28 晨的解释）

两版都有「窗口往右挪」，形似。差在一个可数的事实上：**每个字母被看几眼。**

拿 s1 = "aa"，s2 = "aaaa" 数：

做法一（每个起点重开一段）：
- 起点 0：看第 0、1 个 a
- 起点 1：看第 1、2 个 a —— 第 1 个 a 被第二次看
- 起点 2：看第 2、3 个 a —— 第 2 个 a 又被看第二遍

中间的字母每个都被看 2 遍（s1 再长就是 k 遍）。做法一的 right 每到一个新起点就**重新出生**，把刚走过的路再走一遍；账也跟着每次重建。

毛毛虫（做法二）：
- right 从 0 爬到 3，一生只往前；每个 a 进窗口一次、出窗口一次，全程只被看 2 眼（进、出）。
- left 从不自己挑起点，它是被 right 顶着走的，永不回头。

**判据（以后自己能验）：right 会不会回头重走、账会不会重建。会，就是逐段试凑；不会，才是毛毛虫。**

补注：毛毛虫有两种步速——1004 是变长版（超预算才收 left）；567 是定长版（窗口满了之后 right 进一、left 必跟一，节拍是死的）。同一只虫。

她对毛毛虫的理解本身没错（意象是她 1004 自己发明的：「只在乎 right 的进程，k 花光了就把 left 向后挪」）；今早的问题是调用——第一反应掏的是逐段试凑的老框架，没把毛毛虫叫出来。练到毛毛虫先出手为止，就是复考存在的理由。

---

## v1 的三处病因 + debug 方法（2026-12-27 晚）

她的 v1：单账本直接减、找到起始字符开内层凑、凑完无条件 return True。

1. **return True 不看账**：内层一结束就 return True，没检查账空没空（"eidboaoo" 一个 b 就判 True）。
2. **账减了不退**：账本减下去回不来，第一次尝试失败就污染后面全部。
3. **内层右界多走一位**：range(i+1, i+Thelen+1) 多探一格，"aa"、"ba" 直接 IndexError。

debug 方法：拿最小失败例（如 "acb"），在三处放 print 看账——① 外层减完第一笔后 ② 内层每减一笔后 ③ return 之前。账没空却 return True，主犯当场现形。

重做时复发/新犯的写法错（已当场改对）：range 冒号误写、s1 字符串当长度相加、ok 用字符串 "True" 且判断写单等号、内层从 i 开始导致 s2[i] 重复减、in 判断老毛病。
