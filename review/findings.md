# 问题记录

状态说明：`已改`（已改进 nt.tex，在 diff 里）/ `待定`（需作者判断，没改正文）/ `撤回`（复核后不成立）
类型：数学错误 / 证明缺口 / 引用错误 / 数值 / 笔误 / 英文 / LaTeX

| # | 行号（基线） | 小节 | 类型 | 状态 | 一句话说明 |
|---|---|---|---|---|---|
| F1 | 94 | Notation | 表述（可选） | 已改 | 点明第二句说的是鸽巢原理的无穷形式，原文两句之间的关系要读者自己补 |
| F2 | 109 | Notation | 表述（可选） | 已改 | 原文 "multiplicativity" 没有说明是谁的乘性；改为明确指行列式 |
| F3 | 1121 | 3.2 | 表述（可选） | 已改 | Definition 3.2.4 中几句话是在逐条验证群公理，但原文没说明目的；加上"构成乘法群"的总起句，并把四个零散短句并成一句 |
| F4 | 2291 | 4.2 | 表述（可选） | 已改 | Theorem 4.2.5 陈述里 7 的检验插在 n=2 与 n=3 之间，读者看不出它从哪来；按 n 排好顺序，并点明 7 的检验来自 7\|21（证明里本来就是这样推的） |
| F5 | 2521 | 4.3 | 表述（可选） | 已改 | Theorem 4.3.4 证明末尾关于 m=1 的说明与定理陈述最后一句完全重复，删去证明里的这一句 |
| F6 | 2532 | 4.4 | 表述（可选） | 已改 | Definition 4.4.1 里 "Throughout this subsection" 连用两次，第二处改为 "We always use" |
| F7 | 6537 | 6.11 | 表述（可选） | 已改 | Theorem 6.11.3 中 "Any factor with exponent 0" 指代不明（容易误读成上面乘积公式里的因子）；实际意思是求 Φ_n(a,b) 时 0^0=1，改写成明确的说法 |
| F8 | 9016 | 7.10 | 表述（可选） | 保留（作者决定） | Theorem 7.10.3 证明中 "Both facts are elementary..." 一段（约 12 行）重新证明了迹的相似不变性和行列式乘性，而约定部分已把这些列为假定的背景知识。若想精简，可删去这段或改成一句"by the conventions on linear algebra"。作者 2026-12-23 决定保留，正文不改 |
| F9 | 8499 | 7.8 | 表述（可选） | 已改 | Theorem 7.8.2(b) 中 δ_sgn=gcd(k,2) 分别在 α=2 和 α≥3 两处各定义一次；改为只定义一次 |
| F10 | 12247 | 10.1 | 表述（可选） | 已改 | Theorem 10.1.1 证明里"化成既约分数后仍在 S 中"的论证前后写了两遍；第二处改为引用前一句，并直接给出所需的 <1/N |
| F11 | 238 | 1.2 | 表述（可选） | 已改 | Theorem 1.2.1 唯一性部分原文先分 r−r'=0 / ≠0 两种情形，再倒过来解释 \|r−r'\|<b 为何成立，读起来绕；改为先给出 −b<r−r'<b 再一步得出矛盾（与紧随其后的另证写法一致） |
| F12 | 325 | 2.1 | 表述（可选） | 已改 | Theorem 2.1.3 证明中归纳假设给出的是 q 的素因子，原文直接说成"N 的素因子"，补上 q\|N 这一步 |
| F13 | 348 | 2.2 | 表述（可选） | 已改 | Definition 2.2.1 说明 lcm 存在时写了"so the set has a least element"，而说明 gcd 存在的前一句没有收尾；补上"so a greatest one exists"，两句平行 |
| F14 | 430 | 2.2 | 表述（可选） | 已改 | Theorem 2.2.4 证明中 "one of a,b is zero" 的情形原文只说"follows directly"，补一句理由（此时 gcd=\|a\|，线性组合恰为 a 的倍数） |
| F15 | 3061 | 4.7 | 表述（可选） | 已改 | Kummer 定理证明的最后一段重新证明了二项式系数是整数，但原文没说明这段的用意，读者会以为它是证明的必要部分；加一句说明这是附带结论，并指向 Theorem 3.5.1 |
| F16 | 3406 | 5.1 | 表述（可选） | 已改 | Theorem 5.1.2(b) 证明只说明了每个因子 d 唯一对应一对 (d₁,d₂)，没说明每一对都给出 mn 的一个因子，而 τ、σ 的乘性要用双射；补上这一句（Theorem 5.1.3 的证明里就明确写了"is a bijection"） |
| F17 | 6062 | 6.8 | 表述（可选） | 已改 | von Staudt–Clausen 定理证明开头 "Thus this terminology uses the same ring and congruence as before." 与第一句（已说明 p-integer 就是 Definition 3.5.1 的环）重复，且 "Thus" 无所承接；删去 |
| F18 | 7105 | 7.2 | 表述（可选） | 已改 | Theorem 7.2.3 另证中"a⁻¹ 也属于 Q"的说明对论证没有用处（乘以 a 是单位群上的双射与 a⁻¹ 是否为剩余无关），删去以免读者以为它是必要步骤 |
| F19 | 2177 | 4.2 | 表述（可选） | 已改 | Definition 4.2.1 最后一句以 "In particular" 开头，但它并不是从前文推出的特例，而是说明素数底时常用的无穷和写法；改为直接陈述 |
| F20 | 2157 | 4.1 | 表述（可选） | 已改 | Theorem 4.1.3 证明中构造出第二种展开后直接以 "First," 开始唯一性论证，读者不清楚接下来要证什么；加一句"只剩证明恰有这两种展开"作提示 |
| F21 | 3948 | 5.3 | 表述（可选） | 已改 | Theorem 5.3.4 证明中 "each class of words identified by rotation has exactly d elements" 读起来像是说每个旋转类都有 d 个元素；实际只针对最小周期为 d 的词所在的类，改为 "the rotation class of such a word" |
| F22 | 9527 | 8.1 | 表述（可选） | 已改 | Theorem 8.1.5 充分性部分直接写 n=k²m 且 m 的素因子只有 2 和 ≡1 (mod 4) 的素数，没点明这正是用了假设（≡3 (mod 4) 的素数指数为偶数）；补上这半句 |
| F23 | 10073 | 8.5 | 表述（可选） | 已改 | Theorem 8.5.1 证明连说两遍“(x²,y²,z) 是本原勾股数组”（“…is a primitive Pythagorean triple. In the primitive triple (x²,y²,z), …”），合成一句 |
| F24 | 10172 | 8.6 | 表述（可选） | 已改 | Theorem 8.6.1(a) 证明里逆矩阵在几行内写了两遍，末尾“so primitivity is preserved in both directions”又重复了“bijectively onto itself”；删去重复 |
| F25 | 10282 | 8.6 | 表述（可选） | 已改 | Theorem 8.6.3 唯一性证明中“The matrix is (1 n; 0 1)”未引入 n，也没说为什么右下角是 1；补“由行列式为 1……for some n∈ℤ” |
| F26 | 10342 | 8.6 | 表述（可选） | 已改 | Theorem 8.6.4 证明“nonzero x,y satisfying 0<\|x\|<√p, 0<\|y\|<√p”中 nonzero 与 0<\|x\|,0<\|y\| 重复，删去 |
| F27 | 10513 | 8.6 | 表述（可选） | 已改 | Theorem 8.6.8 证明中“Proper equivalence preserves the represented integers by …”一句没说用来干什么；改为“由此得 (a)”，点明这一步完成了 (a) |
| F28 | 10554 | 8.7 | 表述（可选） | 已改 | Definition 8.7.1 “A unit has an inverse in A_d”读起来像性质而非定义；改成与 Definition 8.2.1 一致的定义句式“A unit is an element with an inverse in A_d” |
| F29 | 10922 | 8.8 | 表述（可选） | 已改 | Definition 8.8.1 同 F28：“A unit has an inverse in E”改为定义句式“A unit is an element with an inverse in E” |
| F30 | 11736 | 9.5 | 表述（可选） | 已改 | Theorem 9.5.1 证明为得到 a+b<n+1 引入函数 f(x)=x+n/x 并讨论差的符号；直接用 (a−1)(b−1)>0 一行即得，更简洁 |
| F31 | 12076 | 9.6 | 表述（可选） | 已改 | Theorem 9.6.8（Schur）证明末句把“f(cQt)=c·g(t)≠0”这一前提放在“a contradiction”之后补述；调整语序，先说明这是 f 的非零值，再导出矛盾 |
| F32 | 13464 | 11.3 | 表述（可选） | 已改 | Theorem 11.3.1（Eisenstein）证明：“最低次项之积是乘积的最低次项”真正用到的是 F_p 中两个非零元之积非零（系数层面），原文写成“非零多项式之积非零”，推理对不上；改为系数层面的说法 |

## 详细说明

（基线 nt.base.tex 已包含 2026-12-06 交付的两处修改，不在本 diff 中：第 908 行 Frobenius 定理加 "integers"；第 13783 行 Cauchy–Davenport 证明中单点集情形改写为 "say $A=\{a\}$, then $A+B=\{a+b\mid b\in B\}$ is a translate of $B$, so $|A+B|=|B|=|A|+|B|-1$"。）

第 1 遍（逐行通读 §1–§12，全部 14264 行）已完成：未发现需要修改的问题。

第 2 遍（复核与验证）已完成，未发现问题：
- 引用：全部 166 处带分项的引用（如 Theorem X(c)）都指向存在的分项；主证明里没有引用后文结果；无未定义引用；标签名与实际编号一致。
- 拼写与机械检查：aspell 只报出数学记号和专业术语；无重复词、无冠词误用；pdflatex 编译 0 错误、0 未定义引用、0 溢出行。
- 计算验证（约 120 万个用例，全部通过），覆盖：Fermat/Fibonacci 数、Frobenius 硬币定理、指数约化（3.4.5）、Wolstenholme（3.5.6–3.5.8）、3.5.9 两个同余、3.5.11、Lucas 定理、数字和（4.2.4）、整除检验（4.2.5）、取整和（4.3.3–4.3.4）、b 进制小数周期（4.4、6.1.3–6.1.5）、Legendre/Kummer、各版 LTE、4.9 节指数方程；τ 上界、Thābit 规则、Lambert 级数、项链计数、Ramanujan 和与 Hölder 公式、γ 的误差界；阶的性质、原根存在性、6.2.4、Carmichael 函数、Korselt 判别法、Gauss 的 Wilson 推广、Bernoulli 数/Faulhaber/von Staudt–Clausen、Bauer 恒等式、6.9.2、Lerch 公式、6.11.8 的分圆值赋值、Zsigmondy 例外；二次互反与补充律、7.5.2 各条、最小非剩余界、Gauss 引理取整形式、Wilson 配对与 Morley 同余、Jacobi 算法及 t≤log₂n、Kronecker 符号乘性及例外、Tonelli–Shanks/Atkin/Cipolla 等开方算法、7.8.2 计数公式、Gauss 和的符号、Jacobi 和与 7.11.5 的点数公式；r₂ 公式与两平方和判别、a²−ab+b²、Gauss 二项式同余、若干类数与 −20 判别式的表示、x²+xy+2y² 的表示判别、ψ_d 公式；各素性检验（9.1.1、9.1.5、Proth、9.1.10、9.1.11、Lucas–Lehmer）、Mersenne 因子、π(x) 各界、∏p<4^x、Bonse、Bertrand 素数链；√d 连分数与 Pell 基本解；五边形数递推、p(n) 上界、Euler 分拆定理、Cauchy–Davenport、Erdős–Heilbronn、EGZ 及其最优性、三平方和。
