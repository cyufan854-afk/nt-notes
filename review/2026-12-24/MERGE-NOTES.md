# 合并说明（2026-12-24）

- `nt.tex`：合并后的新稿。
- `nt-merged.diff`：从你上传的 `nt.tex`（与 `../2026-12-23/nt.tex` 逐字节相同）到新稿的补丁，内容与新稿完全对应，二选一使用即可。

`nt.diff` 和 `nt_1.diff` 都已包含在内，不用再单独打。行号都指合并后的 `nt.tex`。

## 一、合并方式

两份补丁是从同一版 `nt.tex` 各自改出来的：`nt.diff` 改了 125 处，`nt_1.diff` 改了 221 处。

- 只有一份改过的地方，照收。
- 两份改法相同的，收一次。
- 同一句话改法不同的有 13 处，取舍见第二节。
- 另外改了定理 8.6.5 的一句，见第三节。

除第二、三节列出的以外，两份补丁的每一处改动都原样进了新稿。

## 二、13 处冲突的取舍

| # | 位置 | 行号 | `nt.diff` | `nt_1.diff` | 定稿 |
|---|---|---|---|---|---|
| 1 | 定理 3.5.10 | 1840 | “…, or $\mathbb{C}$” | “…, and $\mathbb{C}$” | 取 `nt_1.diff`：“one of the rings” 后面列举全部，用 and |
| 2 | 定理 6.7.3 证明 | 5954 | 最后的乘积改用 $u$ 作变量，因为 $a$ 已另有所指 | 重排括号里的理由，拆成两句 | 合用两边：`nt_1.diff` 的句子，乘积变量用 $u$ |
| 3 | 定理 7.2.5 证明 | 7252 | 下标 $l$ 改为 $\ell$，补逗号 | 只补逗号 | 取 `nt.diff`：全文的 $l$ 都已改为 $\ell$ |
| 4 | 定理 7.5.1 另证 | 7754 | “exactly one of … or …”，第二处补 “satisfies” | 两个不等式并成 $v\notin\{-\tfrac p2,\tfrac q2\}$，用 “and” 连接 | 合用两边：`nt_1.diff` 的句子，补上 “satisfies” |
| 5 | 定理 7.6.3 证明 | 8067 | 两处 “If …” 后补逗号 | 同左，另在 “and the second formula follows” 前补逗号 | 取 `nt_1.diff` |
| 6 | 定理 7.6.4 证明 | 8133 | “multiplicativity” 后补 “in the lower argument” | “$+1$” 后补逗号 | 合用两边 |
| 7 | 定理 7.10.3 证明 | 9031 | “From $F^4=I$, every eigenvalue …” | “Since $F^4=I$, every eigenvalue …” | 取 `nt_1.diff`：“From …” 接不上后面的主语 |
| 8 | 定理 8.1.7 另证 | 9608 | 补 $\pmod p$ | 补 $\pmod p$，另补两个逗号 | 取 `nt_1.diff` |
| 9 | 定理 8.1.7 另证 | 9611 | 补 $\pmod p$ | 补 $\pmod p$，另补一个逗号 | 取 `nt_1.diff` |
| 10 | 定理 8.2.2 | 9890 | “Any two Gaussian integers have a greatest common divisor, which divides both and …” | “Any two Gaussian integers $\alpha$ and $\beta$, now allowing $\beta=0$, have …, that is, a common divisor that …” | 合用两边，见表下 |
| 11 | 定理 8.7.5 证明 | 10829 | 写明 $p^{\min\{a,b\}}$ 先整除 $\gamma$ 和 $\delta$ 的坐标，所以整除 $\gamma+\delta$ 的坐标 | “Otherwise” 后补逗号 | 合用两边 |
| 12 | 定理 9.4.2 | 11694 | “Moreover, if $n\equiv3\pmod 4$, …” | “If, moreover, …”，后面补 “the number $n$ fails …” | 合用两边：“Moreover, if …”，并补 “the number” |
| 13 | 定理 10.11.1 | 13359 | “If $K$ is also compact” | “If, in addition, $K$ is compact” | 取 `nt_1.diff` |

第 10 处的定稿是：

> Any two Gaussian integers have a greatest common divisor, that is, a common divisor that is divisible by every common divisor; it is unique up to multiplication by a unit.

“Any two” 已经包括其中有 0 的情形，证明里也写了，所以没有再写 “now allowing $\beta=0$”。“that is, …” 要留着：`nt_1.diff` 把定理 8.8.2 的陈述改成了 “gcds defined as in Theorem 8.2.2”，引用的就是这个说法。

## 三、定理 8.6.5（第 10372 行）

- `nt.diff` 的写法：“In particular, $h(-7)=h(-4)=h(-8)=1$, and for an odd prime $p$ we obtain the following criteria.”
- 定稿：“We have $h(-7)=h(-4)=h(-8)=1$, so for an odd prime $p$ we obtain the following criteria.”

前一句以 $h(D)=1$ 为前提，推不出这三个类数等于 1，所以不能用 “In particular”。这三个类数由证明后半部分单独验证，那里用的是 `nt_1.diff` 的 “To verify that $h(-7)=h(-4)=h(-8)=1$, let …”，与定稿的陈述对得上。

## 检查

- 环境：theorem 378、definition 125、proof 379、altproof 53，各种环境的数量都与你上传的 `nt.tex` 相同，导言区逐字相同。
- Notation and Conventions 之后，四种环境以外的文字 0 行。
- Notation and Conventions 之外指向后文的 `\ref` 0 处，也没有合并后变成先用后定义的术语或记号。
- pdflatex 编译：0 错误、0 未定义引用、0 重复标签、0 overfull/underfull，204 页。标签与印出的编号全部一致；167 处带分项的引用都指向存在的分项。
- `nt-merged.diff` 用 `git apply` 和 `patch -p1` 都能得到与 `nt.tex` 逐字节相同的文件。
- 两份补丁的改动逐处读过；两份都改到的段落，合并后又读了一遍。没有发现数学错误。11 条新写的数学说法用程序验证，全部通过。
