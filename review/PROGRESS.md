# nt.tex 自动审阅：进度与约定

用户 2026-12-06 起在中国放圣诞假，2027-01-17 回来。要求：每 5 小时自动审阅一轮，每轮一直做到 5 小时额度或周额度用完为止；用户回来时交付"找到的问题"的 .diff。
2026-12-06 用户补充：问题标准放宽，除错误外，也要收录可选的表达优化（只要确实是改进）。
每一轮都只依赖本目录下的文件，不依赖对话记忆。

## 文件
- `nt.base.tex`：基线，即 2026-12-06 交付给用户的新版 nt.tex（已包含第 908 行 Frobenius、第 13783 行 Cauchy–Davenport 两处修改）。**永远不要改它。**
- `nt.tex`：工作副本，所有修改只改这里。
- `nt-review.diff`：交付物，生成方式：
  `diff -u --label a/nt.tex --label b/nt.tex review/nt.base.tex review/nt.tex > review/nt-review.diff`
  （用户在新版 nt.tex 所在目录执行 `git apply nt-review.diff` 或 `patch -p1 < nt-review.diff`）
- `findings.md`：问题记录（含不改正文、留给作者判断的条目）。
- `SUMMARY.md`：收尾时写的中文总结。

## 规则
- 收录两类问题：（1）错误：数学错误、错误或缺失的假设、证明漏洞、边界情形、引用了不存在或不支撑该步的定理、与前文定义/记号矛盾、数值或公式错误、笔误、英文语病、LaTeX 问题；（2）可选的表达优化：只要确实是改进就收（更清楚、更准确、更简洁、消除歧义或指代不明、统一术语与记号、修正别扭或冗长的句子、补全推理中跳过的一小步、改善排版）。
- 第（2）类只收自己确信是改进的；仅仅是"换个说法"、没有实际改进的不改（例如证明里的 "for coprime $a,b$" 是标准写法，不必改）。改动尽量局部，保持作者的风格和记号。
- 拿不准、或需要作者取舍的问题只记进 findings.md，不改正文。
- 通读和引用行号一律以 nt.base.tex 为准（行号稳定）；修改用精确字符串替换写进 nt.tex。
- 能用程序验证的就验证（数值例子、小规模穷举检验定理陈述、公式），脚本放在 scratchpad 里，不要提交。
- 每完成一块（约 300–600 行或一个小节）就：更新 findings.md，重新生成 diff；若 nt.tex 有改动，用 pdflatex 编译两遍，确认 0 错误、0 未定义引用（缺 TeX 时先 `apt-get update`，再装 texlive-latex-base texlive-latex-recommended texlive-latex-extra texlive-fonts-recommended lmodern）；更新本文件的进度；commit（带会话规定的署名行）并 push 到 origin claude/adoring-carson-y5b40c。这样一轮随时被额度打断也不会丢进度。

## 停止条件
- 第 3 遍全部完成：收尾，然后停用定时任务。
- 或日期到 2027-01-16（UTC）及之后：用当前结果收尾（SUMMARY 里注明完成到哪里），然后停用定时任务。
- 收尾：写 SUMMARY.md（中文：总体结论，包括 Qwen "几乎无懈可击"的说法是否成立；diff 中每处修改的说明，错误与可选优化分开列；需作者判断的条目），用 `git apply --check` 确认 diff 能应用到 nt.base.tex，commit 并 push，用 SendUserFile（status: proactive）把 nt-review.diff 和 SUMMARY.md 发给用户，本文件标记"已完成"。

## 定时任务
- ID：trig_01FQQzFUS6pNsfTVEP33GbBb（名称：nt.tex 自动审阅（每 5 小时）；cron `47 */5 * * *`，UTC 0/5/10/15/20 点 47 分触发，发回本会话）

## 状态
- 当前阶段：第 2 遍（复核与验证）
- 下一步：第 2 遍 2b（计算验证）和 2d 的剩余部分，然后第 3 遍从 Notation 开始
- 更正：2026-12-06 在对话里说"读完了第 1–4 节"不准确；实际读完的是到 4.3 末（L2524），4.4 只读了开头。

## 第 1 遍：逐小节通读
- [x] Notation Notation and Conventions (L73–144)
- [x] 1.1 Basic Divisibility Properties (L147–200)
- [x] 1.2 The Division Algorithm (L201–265)
- [x] 2.1 Primes and Their Infinitude (L268–339)
- [x] 2.2 Greatest Common Divisors, Least Common Multiples, and the Euclidean Algorithm (L340–614)
- [x] 2.3 The Fundamental Theorem of Arithmetic (L615–753)
- [x] 2.4 Fermat Numbers (L754–797)
- [x] 2.5 Fibonacci Numbers and Greatest Common Divisors (L798–885)
- [x] 2.6 Linear Diophantine Equations and Nonnegative Integer Representations (L886–962)
- [x] 3.1 Congruences and Basic Properties (L965–1026)
- [x] 3.2 Inverses, Linear Congruences, and Residue Systems (L1027–1243)
- [x] 3.3 The Fermat--Euler and Wilson Theorems (L1244–1360)
- [x] 3.4 The Chinese Remainder Theorem, Euler's Totient Function, and Exponent Reduction (L1361–1520)
- [x] 3.5 Binomial Congruences and Wolstenholme's Theorem (L1521–1943)
- [x] 3.6 Polynomial Congruences and Lagrange's Theorem (L1944–2035)
- [x] 4.1 Base Representations and Lucas's Theorem (L2038–2169)
- [x] 4.2 Digit Sums and Divisibility (L2170–2377)
- [x] 4.3 The Floor Function and Distance to the Nearest Integer (L2378–2524)
- [x] 4.4 Base-$m$ Expansions of Fractions: Digits, Remainders, and Periodicity (L2525–2670)
- [x] 4.5 The $p$-adic Valuation (L2671–2826)
- [x] 4.6 Prime-Power Formulas for gcd and lcm: A Valuation-Theoretic Review (L2827–2934)
- [x] 4.7 Legendre's Formula and Kummer's Theorem (L2935–3095)
- [x] 4.8 The Lifting-the-Exponent Lemma (L3096–3278)
- [x] 4.9 Applications of Valuations to Elementary Exponential Diophantine Equations (L3279–3357)
- [x] 5.1 Divisor Functions and Basic Divisor-Sum Identities (L3360–3569)
- [x] 5.2 Perfect and Amicable Numbers (L3570–3695)
- [x] 5.3 Dirichlet Convolution and M{\"o}bius Inversion (L3696–4044)
- [x] 5.4 Incidence Algebras and M{\"o}bius Inversion (L4045–4190)
- [x] 5.5 The von Mangoldt Function (L4191–4221)
- [x] 5.6 Ramanujan Sums (L4222–4307)
- [x] 5.7 Average Orders of Arithmetic Functions (L4308–4725)
- [x] 6.1 The Order of an Element; Period Lengths of Base-$m$ Expansions}\label{subsec:6.1 (L4728–4943)
- [x] 6.2 Primitive Roots (L4944–5352)
- [x] 6.3 The Index (Discrete Logarithm)}\label{subsec:6.3 (L5353–5421)
- [x] 6.4 The Carmichael Function (L5422–5542)
- [x] 6.5 Carmichael Numbers (L5543–5600)
- [x] 6.6 The Group-Theoretic Viewpoint}\label{subsec:6.6 (L5601–5803)
- [x] 6.7 Group-Theoretic Results and a Generalization of Wilson's Theorem (L5804–5943)
- [x] 6.8 Power Sums, Bernoulli Numbers, and the von Staudt--Clausen Theorem (L5944–6113)
- [x] 6.9 Symmetric-Function Congruences and Fermat Quotients (L6114–6380)
- [x] 6.10 A Polynomial Application of Primitive Roots: The Chevalley--Warning Theorem (L6381–6487)
- [x] 6.11 Orders and Primitive Prime Factors: Zsigmondy's Theorem and Cyclotomic Polynomials (L6488–6903)
- [x] 7.1 Quadratic Residues and Euler's Criterion (L6906–6997)
- [x] 7.2 The Legendre Symbol and the Supplementary Laws (L6998–7287)
- [x] 7.3 Gauss's Lemma and Half-Systems (L7288–7431)
- [x] 7.4 Wilson Pairing and Square Roots of $-1$ (L7432–7573)
- [x] 7.5 The Law of Quadratic Reciprocity and Its Applications (L7574–7888)
- [x] 7.6 Jacobi and Kronecker Symbols; Taking Square Roots (L7889–8233)
- [x] 7.7 Higher Power Residues, Roots of Unity, and the Power-Residue Symbol (L8234–8458)
- [x] 7.8 Power Congruences Modulo Prime Powers and Composite Numbers (L8459–8734)
- [x] 7.9 Quadratic Algebras over \texorpdfstring{$\mathbb{F}_p$}{F\_p} and Cipolla's Algorithm (L8735–8917)
- [x] 7.10 The Quadratic Gauss Sum and Reciprocity (L8918–9149)
- [x] 7.11 Multiplicative Characters, Gauss Sums, and Jacobi Sums}\label{subsec:7.11 (L9150–9390)
- [x] 8.1 Sums of Squares and Gauss's Binomial Congruence (L9393–9831)
- [x] 8.2 Gaussian Integers (L9832–9958)
- [x] 8.3 Jacobi's Two-Square Formula (L9959–10036)
- [x] 8.4 Pythagorean Triples (L10037–10062)
- [x] 8.5 Fermat's Method of Infinite Descent (L10063–10094)
- [x] 8.6 Binary Quadratic Forms and the Class Number (L10095–10526)
- [x] 8.7 The Quadratic Rings \texorpdfstring{$\mathbb{Z}[\sqrt{d}]$}{Z[sqrt d]}, Residue Units, and Lifting the Exponent}\label{subsec:8.7 (L10527–10907)
- [x] 8.8 Eisenstein Integers and Residue Counts (L10908–11220)
- [x] 9.1 Quadratic-Residue and Order-Based Primality Criteria (L11223–11503)
- [x] 9.2 The Quadratic Character of Factors of Mersenne Numbers (L11504–11569)
- [x] 9.3 The Lucas--Lehmer Test (L11570–11633)
- [x] 9.4 The Strong Probable-Prime Test (Miller--Rabin) (L11634–11702)
- [x] 9.5 Factorization Methods: Fermat, Pollard $p-1$, and Congruent Squares (L11703–11782)
- [x] 9.6 Elementary Estimates (L11783–12155)
- [x] 9.7 Sieve Methods (L12156–12225)
- [x] 10.1 Rational Approximation (L12228–12393)
- [x] 10.2 Beatty Sequences (L12394–12511)
- [x] 10.3 Continued Fractions (L12512–12849)
- [x] 10.4 Farey Fractions (L12850–12888)
- [x] 10.5 Hurwitz's Theorem (L12889–12939)
- [x] 10.6 Kronecker's Theorem (One Dimension) (L12940–12986)
- [x] 10.7 Pell's Equation (L12987–13106)
- [x] 10.8 Pick's Theorem}\label{subsec:10.8 (L13107–13243)
- [x] 10.9 The Gauss Circle Problem (L13244–13276)
- [x] 10.10 Regular Lattice Polygons (L13277–13316)
- [x] 10.11 Minkowski's Convex-Body Theorem}\label{subsec:10.11 (L13317–13363)
- [x] 11.1 Integer and Rational Roots (L13366–13402)
- [x] 11.2 Gauss's Lemma on Primitive Polynomials (L13403–13435)
- [x] 11.3 Irreducibility Criteria (L13436–13609)
- [x] 11.4 Hensel's Lemma (L13610–13689)
- [x] 12.1 Polynomial Tools for Additive Problems (L13692–13763)
- [x] 12.2 Sumsets and the Cauchy--Davenport Theorem (L13764–13850)
- [x] 12.3 The Erd{\H{o}}s--Ginzburg--Ziv Theorem (L13851–13946)
- [x] 12.4 Schnirelmann Density and Finite Additive Bases (L13947–13996)
- [x] 12.5 The Partition Function (L13997–14234)
- [x] 12.6 Waring's Problem: The Case $k=2$ (L14235–14264)

## 第 2 遍：复核与验证
- [x] 2a 逐条复核 findings.md：每条都尝试反驳，标记"确认"或"撤回"；撤回的要从 nt.tex 还原（第 1 遍没有新发现，无需复核）
- [ ] 2b 计算验证：用小程序核对各节的数值例子、表格、公式和定理陈述（§2–§12 逐节进行，在下方记录完成到哪一节）
- [x] 2c 引用核对：脚本核对了全部 166 处带分项的引用（如 Theorem X(c)），分项都存在；主证明里没有引用后文结果（唯一的前向引用在"约定"一节，属正常）；无未定义引用
- [ ] 2d 全局一致性：记号与约定、编号、编译日志中的警告（拼写检查已做：aspell 只报出数学记号和专业术语，没有拼写错误；编译 0 错误 0 警告）

## 第 3 遍：表述优化（按放宽后的标准逐小节重读）
- [ ] Notation Notation and Conventions (L73–144)
- [ ] 1.1 Basic Divisibility Properties (L147–200)
- [ ] 1.2 The Division Algorithm (L201–265)
- [ ] 2.1 Primes and Their Infinitude (L268–339)
- [ ] 2.2 Greatest Common Divisors, Least Common Multiples, and the Euclidean Algorithm (L340–614)
- [ ] 2.3 The Fundamental Theorem of Arithmetic (L615–753)
- [ ] 2.4 Fermat Numbers (L754–797)
- [ ] 2.5 Fibonacci Numbers and Greatest Common Divisors (L798–885)
- [ ] 2.6 Linear Diophantine Equations and Nonnegative Integer Representations (L886–962)
- [ ] 3.1 Congruences and Basic Properties (L965–1026)
- [ ] 3.2 Inverses, Linear Congruences, and Residue Systems (L1027–1243)
- [ ] 3.3 The Fermat--Euler and Wilson Theorems (L1244–1360)
- [ ] 3.4 The Chinese Remainder Theorem, Euler's Totient Function, and Exponent Reduction (L1361–1520)
- [ ] 3.5 Binomial Congruences and Wolstenholme's Theorem (L1521–1943)
- [ ] 3.6 Polynomial Congruences and Lagrange's Theorem (L1944–2035)
- [ ] 4.1 Base Representations and Lucas's Theorem (L2038–2169)
- [ ] 4.2 Digit Sums and Divisibility (L2170–2377)
- [ ] 4.3 The Floor Function and Distance to the Nearest Integer (L2378–2524)
- [ ] 4.4 Base-$m$ Expansions of Fractions: Digits, Remainders, and Periodicity (L2525–2670)
- [ ] 4.5 The $p$-adic Valuation (L2671–2826)
- [ ] 4.6 Prime-Power Formulas for gcd and lcm: A Valuation-Theoretic Review (L2827–2934)
- [ ] 4.7 Legendre's Formula and Kummer's Theorem (L2935–3095)
- [ ] 4.8 The Lifting-the-Exponent Lemma (L3096–3278)
- [ ] 4.9 Applications of Valuations to Elementary Exponential Diophantine Equations (L3279–3357)
- [ ] 5.1 Divisor Functions and Basic Divisor-Sum Identities (L3360–3569)
- [ ] 5.2 Perfect and Amicable Numbers (L3570–3695)
- [ ] 5.3 Dirichlet Convolution and M{\"o}bius Inversion (L3696–4044)
- [ ] 5.4 Incidence Algebras and M{\"o}bius Inversion (L4045–4190)
- [ ] 5.5 The von Mangoldt Function (L4191–4221)
- [ ] 5.6 Ramanujan Sums (L4222–4307)
- [ ] 5.7 Average Orders of Arithmetic Functions (L4308–4725)
- [ ] 6.1 The Order of an Element; Period Lengths of Base-$m$ Expansions}\label{subsec:6.1 (L4728–4943)
- [ ] 6.2 Primitive Roots (L4944–5352)
- [ ] 6.3 The Index (Discrete Logarithm)}\label{subsec:6.3 (L5353–5421)
- [ ] 6.4 The Carmichael Function (L5422–5542)
- [ ] 6.5 Carmichael Numbers (L5543–5600)
- [ ] 6.6 The Group-Theoretic Viewpoint}\label{subsec:6.6 (L5601–5803)
- [ ] 6.7 Group-Theoretic Results and a Generalization of Wilson's Theorem (L5804–5943)
- [ ] 6.8 Power Sums, Bernoulli Numbers, and the von Staudt--Clausen Theorem (L5944–6113)
- [ ] 6.9 Symmetric-Function Congruences and Fermat Quotients (L6114–6380)
- [ ] 6.10 A Polynomial Application of Primitive Roots: The Chevalley--Warning Theorem (L6381–6487)
- [ ] 6.11 Orders and Primitive Prime Factors: Zsigmondy's Theorem and Cyclotomic Polynomials (L6488–6903)
- [ ] 7.1 Quadratic Residues and Euler's Criterion (L6906–6997)
- [ ] 7.2 The Legendre Symbol and the Supplementary Laws (L6998–7287)
- [ ] 7.3 Gauss's Lemma and Half-Systems (L7288–7431)
- [ ] 7.4 Wilson Pairing and Square Roots of $-1$ (L7432–7573)
- [ ] 7.5 The Law of Quadratic Reciprocity and Its Applications (L7574–7888)
- [ ] 7.6 Jacobi and Kronecker Symbols; Taking Square Roots (L7889–8233)
- [ ] 7.7 Higher Power Residues, Roots of Unity, and the Power-Residue Symbol (L8234–8458)
- [ ] 7.8 Power Congruences Modulo Prime Powers and Composite Numbers (L8459–8734)
- [ ] 7.9 Quadratic Algebras over \texorpdfstring{$\mathbb{F}_p$}{F\_p} and Cipolla's Algorithm (L8735–8917)
- [ ] 7.10 The Quadratic Gauss Sum and Reciprocity (L8918–9149)
- [ ] 7.11 Multiplicative Characters, Gauss Sums, and Jacobi Sums}\label{subsec:7.11 (L9150–9390)
- [ ] 8.1 Sums of Squares and Gauss's Binomial Congruence (L9393–9831)
- [ ] 8.2 Gaussian Integers (L9832–9958)
- [ ] 8.3 Jacobi's Two-Square Formula (L9959–10036)
- [ ] 8.4 Pythagorean Triples (L10037–10062)
- [ ] 8.5 Fermat's Method of Infinite Descent (L10063–10094)
- [ ] 8.6 Binary Quadratic Forms and the Class Number (L10095–10526)
- [ ] 8.7 The Quadratic Rings \texorpdfstring{$\mathbb{Z}[\sqrt{d}]$}{Z[sqrt d]}, Residue Units, and Lifting the Exponent}\label{subsec:8.7 (L10527–10907)
- [ ] 8.8 Eisenstein Integers and Residue Counts (L10908–11220)
- [ ] 9.1 Quadratic-Residue and Order-Based Primality Criteria (L11223–11503)
- [ ] 9.2 The Quadratic Character of Factors of Mersenne Numbers (L11504–11569)
- [ ] 9.3 The Lucas--Lehmer Test (L11570–11633)
- [ ] 9.4 The Strong Probable-Prime Test (Miller--Rabin) (L11634–11702)
- [ ] 9.5 Factorization Methods: Fermat, Pollard $p-1$, and Congruent Squares (L11703–11782)
- [ ] 9.6 Elementary Estimates (L11783–12155)
- [ ] 9.7 Sieve Methods (L12156–12225)
- [ ] 10.1 Rational Approximation (L12228–12393)
- [ ] 10.2 Beatty Sequences (L12394–12511)
- [ ] 10.3 Continued Fractions (L12512–12849)
- [ ] 10.4 Farey Fractions (L12850–12888)
- [ ] 10.5 Hurwitz's Theorem (L12889–12939)
- [ ] 10.6 Kronecker's Theorem (One Dimension) (L12940–12986)
- [ ] 10.7 Pell's Equation (L12987–13106)
- [ ] 10.8 Pick's Theorem}\label{subsec:10.8 (L13107–13243)
- [ ] 10.9 The Gauss Circle Problem (L13244–13276)
- [ ] 10.10 Regular Lattice Polygons (L13277–13316)
- [ ] 10.11 Minkowski's Convex-Body Theorem}\label{subsec:10.11 (L13317–13363)
- [ ] 11.1 Integer and Rational Roots (L13366–13402)
- [ ] 11.2 Gauss's Lemma on Primitive Polynomials (L13403–13435)
- [ ] 11.3 Irreducibility Criteria (L13436–13609)
- [ ] 11.4 Hensel's Lemma (L13610–13689)
- [ ] 12.1 Polynomial Tools for Additive Problems (L13692–13763)
- [ ] 12.2 Sumsets and the Cauchy--Davenport Theorem (L13764–13850)
- [ ] 12.3 The Erd{\H{o}}s--Ginzburg--Ziv Theorem (L13851–13946)
- [ ] 12.4 Schnirelmann Density and Finite Additive Bases (L13947–13996)
- [ ] 12.5 The Partition Function (L13997–14234)
- [ ] 12.6 Waring's Problem: The Case $k=2$ (L14235–14264)

## 收尾
- [ ] 收尾（见"停止条件"）
