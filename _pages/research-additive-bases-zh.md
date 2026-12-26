---
permalink: /zh/research/additive-bases/
title: "文献综述：有限阿贝尔群中的广义加法基与差基"
author_profile: true
---

> 主线论文：Shuxing Li & Chi Hoi Yip, *Generalized additive bases and difference bases for Cartesian product of finite abelian groups*，[arXiv:2509.24034](https://arxiv.org/abs/2509.24034)（math.CO / math.NT）。本文按该文 v2 版本编号，术语保留英文对照，所有常数与定理表述均标注出处。

## 0. 一页速览 {#tldr}

**一个对象，两个方向。** 给定有限群 $G$ 与子集 $A$，看两两和 $A+A$ 与两两差 $A-A$ 能否覆盖整个群：

- 「重复得尽量少」→ **Sidon 集**（$r_{A+A}(x)\le 2$，每个和尽量少重复）；
- 「覆盖得尽量全面」→ **基 / 差基**（$r_{A+A}(x)\ge 1$ 或 $r_{B-B}(x)\ge 1$）；
- 介于两者之间、也最晚被系统研究的是 **$g$-加法基 / $g$-差基**：每个元素至少被表示 $g$ 次。

**三条研究主线。**（i）群上的经典基问题（Rohrbach 1937 起）；（ii）整数区间 $\lbrace1,\dots,N\rbrace$ 上的 postage-stamp 型问题（Rédei–Rényi 1949 起）；（iii）2010 年后把极值问题写成**自卷积 / 自相关不等式**的连续化路线（Cilleruelo–Ruzsa–Vinuesa 2010；Kravitz 2021）。

**Li–Yip 做了什么。** 固定 $g$ 与固定有限阿贝尔群 $G$，研究 $n\to\infty$ 时 $\nu_g(G^n)$、$\eta_g(G^n)$ 的渐近阶；证明上界为 $\bigl(\sqrt{g}+O_G(1)\bigr)(1+o_n(1))\lvert G\rvert^{n/2}$，与计数下界相撞，因此**渐近锐利**；对一大类群还证明了 $\lim_n \eta_g(G^n)/(\sqrt{g}\lvert G\rvert^{n/2})$ 存在。

## 1. 问题背景 {#background}

设 $G$ 是群、$A\subseteq G$。定义**表示函数**

$$
r_{A+B}(x)=\lvert\lbrace(a,b)\in A\times B: a+b=x\rbrace\rvert,\qquad
r_{A-B}(x)=\lvert\lbrace(a,b)\in A\times B: a-b=x\rbrace\rvert .
$$

这套语言一端通向**加法组合**（Sidon 集、$g$-Sidon 集），另一端通向**组合设计**（差集、相对差集）。Sidon 集的研究文献数以百计，O'Bryant 的注释书目是最常用的入口。

之所以值得关心「至少 $g$ 次」而不是「恰好一次」，有两个现实动机：

1. **工程/算法动机**：多次覆盖意味着容错。若某个表示失效（例如某个加法「元件」坏掉），仍有其他表示可用。这与差错校正码、pin 数最小化等问题同源。
2. **分析动机**：$g$ 变大时，极值问题的「局部不规则性」被抹平，极限常数开始由连续不等式刻画——这是第 4 节的主线。

## 2. 定义与记号 {#definitions}

| 概念 | 定义 | 备注 |
| --- | --- | --- |
| 表示函数 | $r_{A+B}(x)$、$r_{A-B}(x)$ | 统计有序对，$a=b$ 也算 |
| Sidon 集 | $r_{A+A}(x)\le 2$ 对所有 $x$ | 等价于 $a_1+a_2=a_3+a_4\Rightarrow\lbrace a_1,a_2\rbrace=\lbrace a_3,a_4\rbrace$ |
| $g$-Sidon 集 | $r_{A+A}(x)\le g$ | Sidon 是 $g=2$ 的特例 |
| 差集（difference set） | 存在 $g$，使每个非单位元满足 $r_{B-B}(x)=g$ | 组合设计的核心对象 |
| $g$-加法基 | $r_{A+A}(x)\ge g$ 对所有 $x\in G$ | $g=1$ 时简称基 |
| $g$-差基 | $r_{B-B}(x)\ge g$ 对所有 $x\in G$ | 文献 [17,19] 中称 $g$-difference set |
| $\nu_g(G)$ | $G$ 的 $g$-加法基最小基数 | 极值方向：**最小化** |
| $\eta_g(G)$ | $G$ 的 $g$-差基最小基数 | 极值方向：**最小化** |

两点容易混淆的对照：

- **$g$-加法基 vs $g$-Sidon 集**：一个是「至少 $g$ 次」，一个是「至多 $g$ 次」，方向相反；$g=2$ 时两者正好互为镜像。
- **差集 vs $g$-差基**：差集要求每个非单位元**恰好** $g$ 次，$g$-差基只要求**至少** $g$ 次。前者是刚性结构（存在性稀少），后者是柔性覆盖（几乎总存在）。

## 3. 第一代：群上的 $1$-基 {#classical}

**起点。** 循环群上的 $\nu_1$ 由 Schur 提出；1937 年 Rohrbach 开始在任意群上研究 $\nu_1(G)$，并提出一般的「$h$ 阶基」问题：是否存在常数 $c(h)$，使每个有限群 $G$ 都有大小不超过 $c(h)\lvert G\rvert^{1/h}$ 的 $h$-阶基；他证明了循环群情形答案是肯定的。

**下界是初等的。** 计数给出（Li–Yip, Lemma 1.3；这些界在文献中早已熟知）：

$$
\nu_1(G)\ge \sqrt{2\lvert G\rvert+\tfrac14}-\tfrac12,\qquad
\nu_g(G)\ge \sqrt{g\lvert G\rvert}\ (g\ge 2),\qquad
\eta_g(G)\ge \sqrt{g(\lvert G\rvert-1)+\tfrac14}+\tfrac12 .
$$

注意 $\nu_1$ 与 $\nu_2$ 的下界几乎相同——因为阿贝尔群中 $a+b$ 与 $b+a$ 是同一元素，加法方向的「有序对计数」有一半是浪费的。**差基没有这个损失**，这是加法定理普遍比差基定理难的结构性原因之一。

**上界依赖群分类。** 对一般有限群（不要求交换）：

- **Kozma–Lev (1992)**：$\nu_1(G)\le \frac{4}{\sqrt{3}}\sqrt{\lvert G\rvert}\approx 2.309\sqrt{\lvert G\rvert}$；
- **Finkelstein–Kleitman–Leighton (1988)**：$\eta_1(G)\le 3\sqrt{\lvert G\rvert}$。

两者的证明都用到有限单群分类，因此「常数能不能降」长期是个硬问题。

**限定到阿贝尔群后更精细。** **Bertram–Herzog (1991)** 证明：若 $\lvert G\rvert$ 是完全平方或 $G$ 循环，则 $\nu_1(G)<2\sqrt{\lvert G\rvert}$。**Banakh–Gavrylkiv (2019)** 系统研究差基：记 $\Delta[G]=\eta_1(G)$（即最小的 $B$ 使 $G\subseteq B\cdot B^{-1}$）、$\eth[G]=\Delta[G]/\sqrt{\lvert G\rvert}$，他们得到

- 计数型下界 $\Delta[A]\ge (1+\sqrt{4\lvert A_{\gt 2}\rvert+8\lvert A_2\rvert+1})/2$（按 2-元素、$\gt 2$-元素的个数细化）；
- 子乘性 $\eth[G]\le \eth[H]\cdot\eth[G/H]$（这正是 Li–Yip 商构造的思想来源之一）；
- 对 $p\ge 11$ 的有限阿贝尔 $p$-群，$\eth[G]\lt \frac{\sqrt{p}-1}{\sqrt{p}-3}\sup_k\eth[C_{p^k}]\lt \sqrt{2}\,\frac{\sqrt{p}-1}{\sqrt{p}-3}$。

## 4. 第二代：整数区间与连续化 {#continuous}

### 4.1 Rédei–Rényi 与 postage-stamp 传统

1949 年 Rédei–Rényi 研究

$$
D(n)=\min\lbrace\lvert A\rvert: A\subseteq\mathbb{Z},\ \lbrace1,\dots,n\rbrace\subseteq A-A\rbrace ,
$$

并证明极限 $d^{\ast}=\lim_n D(n)/\sqrt{n}$ 存在。已知的双边估计约为 $2.4244\le d^{\ast}\le 2.6667$——**常数至今没有确定**，这是「离散极值问题收敛到连续常数」最早的实例之一。同一传统下的经典综述是 Stöhr (1955) 关于自然数基的「已解与未解问题」。

### 4.2 Cilleruelo–Ruzsa–Vinuesa：把 $g$-Sidon 集写成自卷积不等式

记 $\beta_g(n)$ 为 $\lbrace1,\dots,n\rbrace$ 中最大 $g$-Sidon 集的大小。CRV (2010) 的关键想法是：**$g$ 变大时，最优集合越来越像某个连续函数的离散采样**。他们定义

$$
\sigma=\sup\Bigl\lbrace\int_0^1 f:\ f\ge 0,\ \mathrm{supp}\,f\subseteq[0,1],\ \int_0^1 f(t)f(x-t)\,dt\le 1\ \ \forall x\Bigr\rbrace ,
$$

并证明 $\lim_{g\to\infty}\liminf_n \beta_g(n)/\sqrt{gn}=\lim_{g\to\infty}\limsup_n \beta_g(n)/\sqrt{gn}=\sigma$。技术上，他们先在 $\mathbb{Z}\_p^2$ 中借 Weil 特征和构造出接近最优的 $g$-Sidon 集，再「粘贴」回 $\mathbb{Z}\_m$ 与整数区间；副产品是 $\alpha_g=\sqrt{g}+O(g^{3/10})$（$\alpha_g$ 指 $g$-Sidon 集在循环群中的渐近常数）。当前的数值范围是 $1.1509\le\sigma\le 1.2525$，精确值未知。

### 4.3 Barnard–Steinerberger：一个对偶问题

BS (2020) 在实数轴上研究卷积/自相关不等式，得到形如

$$
\min_{0\le t\le 1}\int_{\mathbb{R}} f(x)f(x+t)\,dx\le c\,\lVert f\rVert_1^2,\qquad c=0.4107\ldots
$$

的最优常数（其中 $0.37$ 不能替代 $c$），并明确提出**对偶问题**：如果把 $g$-Sidon 集换成 $g$-差基，把自卷积不等式换成自相关不等式，是否仍有「$g\to\infty$ 后趋于一个连续常数」的现象？

### 4.4 Kravitz：差基版本成立

Kravitz (2021) 正面回答了上述问题。令

$$
\tau=\inf\Bigl\lbrace\int_{\mathbb{R}} f:\ f\ge 0,\ \int_{\mathbb{R}} f(t)f(x+t)\,dt\ge 1\ \ \forall x\in[0,1]\Bigr\rbrace ,
$$

则 $\lim_{g\to\infty}\liminf_{N\to\infty}\eta_g(N)/\sqrt{gN}=\lim_{g\to\infty}\limsup_{N\to\infty}\eta_g(N)/\sqrt{gN}=\tau$。他还给出：

- 对**每个** $g,N$ 都有 $\tau\le \eta_g(N)/\sqrt{gN}$（定理 3.1）——$\tau$ 是全局下界常数；
- $\liminf_{N}\eta_g(\mathbb{Z}/N\mathbb{Z})/\sqrt{N}=\sqrt{g}+O(g^{3/10})$（定理 2.4），与 CRV 的 $\alpha_g$ 公式同构；
- 概率方法（§6）：几乎所有的随机子集都是「好的」$g$-差基，从而在 $g$ 随 $\lvert G\rvert$ 增长时 $\eta_{g(\lvert G\rvert)}(G)=(1+o(1))\sqrt{g(\lvert G\rvert)\lvert G\rvert}$；
- 现状 $1.560\ldots\lt \tau\le 1.643\ldots$。

他还提出（Question 7.4）：$\lim_N \eta_g(N)/\sqrt{N}$ 是否存在？若存在，主定理可加强为逐 $g$ 的结论。

### 4.5 Schmutz–Tait：极限确实存在

Schmutz–Tait (2025) 解决了 Question 7.4：对每个固定 $g$，$\lim_{n}\eta_g(n)/\sqrt{n}$ 存在且为正。方法上把 Rédei–Rényi 的构造（经 Mirsky 书评流传的证明）、Singer 差集、素数分布结果（Baker–Harman–Pintz）与「平移 $g$ 份」的技巧组合起来，奇偶维分别处理。他们还证明了有限域版本：$p$ 为奇素数时，

$$
L_e=\lim_k\frac{\eta_g(\mathbb{F}_p^{2k})}{\sqrt{p^{2k}}},\qquad
L_o=\lim_k\frac{\eta_g(\mathbb{F}_p^{2k+1})}{\sqrt{p^{2k+1}}}
$$

均存在且为正，并猜想 $L_e\ne L_o$（Conjecture 1）。此外，对「至多 $g$ 次」的 $g$-差集（即 $r_{A-A}\le g$，与差基方向相反），他们给出最大基数 $(1+o_g(1))\sqrt{gn}$。

## 5. 第三代：从 $\mathbb{F}\_q^n$ 到 $G^n$ {#finite-field-model}

加法组合有一条成熟的方法论：把 $\lbrace1,\dots,n\rbrace$ 上的问题搬到**有限域模型** $\mathbb{F}\_q^n$，在保持组合结构的同时获得线性代数工具。Roth 定理的三项等差数列版本在 $\mathbb{Z}\_4^n$、$\mathbb{F}\_q^n$ 上的指数级突破（Croot–Lev–Pach 2017；Ellenberg–Gijswijt 2017）是这一路线的标志性成果，综述见 Green (2005)、Peluse (2024)。

$g$-差基方向的最近进展正是沿着这条线：Schmutz–Tait 处理 $\eta_g(\mathbb{F}\_p^n)$（奇素数 $p$，偶数/奇数维分开）；Li–Yip 则把底群从「域上的向量空间」放宽为**任意固定有限阿贝尔群** $G$ 的笛卡尔幂 $G^n$。这一步的代价是失去域结构，收益是结论对任意 $G$ 成立。

## 6. Li–Yip 的主要结果 {#main-results}

由计数下界（第 3 节），$\sqrt{g}\lvert G\rvert^{n/2}$ 是 $\eta_g(G^n)$（以及 $g\ge 2$ 时的 $\nu_g(G^n)$）的天然标尺。Li–Yip 证明这条标尺在合适极限下**几乎可达**。

**定理 1.6。** 设 $g\ge 1$、$G$ 有限阿贝尔且 $\lvert G\rvert\gt 1$，则

$$
\limsup_{n\to\infty}\frac{\eta_g(G^n)}{\sqrt{g}\,\lvert G\rvert^{n/2}}=1+O_G\Bigl(\frac{1}{\sqrt{g}}\Bigr),
$$

因而 $\lim_{g\to\infty}\limsup_n=\lim_{g\to\infty}\liminf_n=1$；对 $\nu_g(G^n)$ 同样成立。与 Kravitz 的结果相比，这里 $g$ 是固定常数（不再要求 $g$ 随群阶增长），代价是只得到 $\limsup$ 与「先 $n$ 后 $g$」的双重极限。

**定理 1.8。** 若 $G=G_2\times H\times H$，其中 $G_2$ 是**可容许（admissible）**的平方阶有限阿贝尔 2-群、$H$ 为奇数阶，则

$$
\eta_1(G^n)=(1+o_n(1))\lvert G\rvert^{n/2},
$$

且对每个固定 $g$，$\lim_n \eta_g(G^n)/(\sqrt{g}\lvert G\rvert^{n/2})$ 存在。特取 $G_2$ 平凡即得 $\eta_1(G^{2n})=(1+o_n(1))\lvert G\rvert^{n}$，推广了 Schmutz–Tait 关于 $\mathbb{F}\_p^n$ 的定理（并统一了奇偶维）。

**可容许性（定义 1.7）。** 把 $G=\prod_i\mathbb{Z}\_{2^{a_i}}$ 中每个 $a_i$ 对应局部量

$$
\varphi(a)=
\begin{cases}
\lfloor a/3\rfloor-1, & a\equiv 1 \pmod 3,\\
\lfloor a/3\rfloor, & a\equiv 0,2 \pmod 3,
\end{cases}
\qquad \Phi(G)=\sum_i\varphi(a_i),
$$

要求 $\Phi(G)\ge 0$。直觉是：$\mathbb{Z}\_2$ 因子（$\varphi=-1$）消耗预算，$\mathbb{Z}\_8,\mathbb{Z}\_{64},\dots$ 这样的高指数因子可以补偿。作者用分拆理论（Hardy–Ramanujan 公式）估计「坏」2-群的数量，证明**几乎所有有限阿贝尔 2-群都是可容许的**。

**条件不能随便去掉。** $G_2=\mathbb{Z}\_2$ 时 $\eta_1(\mathbb{Z}\_2^{2n})=\eta_2(\mathbb{Z}\_2^{2n})\ge \sqrt{2}\cdot 2^n$：基准是 $2^n$，真实值却约为基准的 $1.414$ 倍，两个子列的极限不相等——这正是「可容许」要排除的情形。

**附录的显式界。** 对 $p$ 素、$2\le k\le\min\lbrace p^n,p^{sn/2}\rbrace$，

$$
\nu_{k^2-k}(\mathbb{Z}_{p^s}^{2n})\le k(p^{sn}-1),\qquad
\eta_{k^2-k}(\mathbb{Z}_{p^s}^{2n})\le k(p^{sn}-1),
$$

且由 $S=\bigcup_{i=1}^{k}\lbrace(x,\alpha_i x):x\in R^{\ast}\rbrace$ 满足 $-S=S$，**同一个集合同时是加法基与差基**——这是全文最漂亮的「一石二鸟」。

## 7. 方法拆解 {#methods}

**（1）商构造与直积构造（递归骨架）。** 若 $H\le G$，取 $H$ 的 $g_1$-基与 $G/H$ 的 $g_2$-基逐项相加，得到 $G$ 的 $g_1g_2$-基，于是

$$
\nu_{g_1g_2}(G)\le\nu_{g_1}(H)\,\nu_{g_2}(G/H),\qquad
\eta_{g_1g_2}(G_1\times G_2)\le\eta_{g_1}(G_1)\,\eta_{g_2}(G_2).
$$

这把 $G^n$ 的问题拆成「低维块 + 精确已知块」，也让 Banakh–Gavrylkiv 的子乘性 $\eth[G]\le\eth[H]\eth[G/H]$ 成为同一思想的特例。

**（2）Galois 环 $\mathrm{GR}(p^s,n)$ 与 Teichmüller 系。** 奇素数情形，在 $R=\mathrm{GR}(p^s,n)$ 上取

$$
S=\lbrace(x,x^2):x\in R\rbrace\subset R\times R\cong\mathbb{Z}_{p^s}^{2n},
$$

利用「$a-b\in U(R)$ 时方程有唯一解」的性质获得覆盖，再用 $pR\times R$ 上的 $1$-差基补齐边界，得到

$$
\eta_1(\mathbb{Z}_{p^s}^{2n})\le p^{sn}+9p^{(s-1/2)n},
$$

故 $\eta_1=(1+o_n(1))p^{sn}$，进而奇阶 $G$ 满足 $\eta_1(G^{2n})=(1+o_n(1))\lvert G\rvert^{n}$。

**（3）相对差集（RDS）作为初始块。** 一个 $(m,n,k,\lambda)$-RDS 本身就是一个 $\lambda$-差基（在 $G\setminus N$ 上）。两个典型来源：$\lbrace(x,x^2):x\in\mathbb{F}\_{p^n}\rbrace$，以及 $\mathrm{GR}(4,n)$ 的 Teichmüller 系（给出 $(2^n,2^n,2^n,1)$-RDS）。

**（4）$p=2$ 的障碍与绕行。** $\mathbb{Z}\_2^{2n}$ 上不存在上述 RDS，于是 Li–Yip 改走中间层次：先证 $\eta_1(\mathbb{Z}\_4^n)\le 2^n+\frac{3}{\sqrt{2}}2^{n/2}$；再借 $\mathrm{GR}(4,n)$ 上的乘法 $(x_1,y_1)(x_2,y_2)=(x_1+x_2,\,y_1+y_2+x_1x_2)$ 使 $R^{\ast}R\cong\mathbb{Z}\_8^n\times\mathbb{Z}\_2^n$，得 $\eta_1(\mathbb{Z}\_8^n\times\mathbb{Z}\_2^n)=(1+o_n(1))4^n$；最后沿商群 $\mathbb{Z}\_{2^{2s}}^n/\mathbb{Z}\_{2^{2(s-1)}}^n\cong\mathbb{Z}\_4^n$ 归纳，逐步把可容许 2-群约化到平凡群。

**（5）为什么是「渐近锐利」。** 上界形如 $(\sqrt{g}+O_G(1))(1+o_n(1))\lvert G\rvert^{n}$，下界是 $\sqrt{g}\lvert G\rvert^{n}$（$g\ge 2$），两者的比值随 $g\to\infty$ 趋于 1、随 $n\to\infty$ 趋于 1——没有留下常数间隙，这就是「asymptotically sharp」的含义。

## 8. 三条主线对照 {#comparison}

| 主线 | 极值对象 | 覆盖方向 | 关键常数 | 状态 |
| --- | --- | --- | --- | --- |
| 群上的基（Rohrbach 传统） | $\nu_1(G),\eta_1(G)$ | 至少 1 次 | $2.309$（Kozma–Lev）、$\eth[G]$ 的 $p$-群界 | 常数仍有间隙 |
| 区间 + 连续化 | $\beta_g(n),\eta_g(n)$ | 至多 $g$ / 至少 $g$ | $\sigma\in[1.1509,1.2525]$，$\tau\in(1.560,1.643]$ | $g\to\infty$ 时由连续不等式刻画 |
| $G^n$ 上的渐近 | $\nu_g(G^n),\eta_g(G^n)$ | 至少 $g$ 次 | 常数 1（乘 $\sqrt{g}\lvert G\rvert^{n/2}$） | $\limsup$ 已定；$\lim$ 存在性部分解决 |

## 9. 几个可以动手算的小例子 {#examples}

1. **$\mathbb{Z}\_2^{2n}$ 的反例。** 取 $G_2=\mathbb{Z}\_2$，则 $\eta_1(\mathbb{Z}\_2^{2n})\ge\sqrt{2}\cdot2^n$。原因是 $\mathbb{Z}\_2^{2n}$ 上不存在 $(2^n,2^n,2^n,1)$-型 RDS，覆盖效率被卡在 $1.414$ 倍基准上；这也是「可容许条件不可去」的最简证据。
2. **$\mathbb{Z}\_{p^s}^{2n}$ 的双重身份。** 取 $k=2$：$S=\lbrace(x,x),(x,\alpha x):x\in R^{\ast}\rbrace$，$-S=S$，故它同时是 $2$-加法基与 $2$-差基，大小约 $2p^{sn}$，而上界公式给的是 $k(p^{sn}-1)=2p^{sn}-2$——几乎不多花一分钱。
3. **两个常数的区别。** 区间 $\lbrace1,\dots,n\rbrace$ 上最优的 $1$-差基约为 $2.42\sqrt{n}$（Rédei–Rényi 型构造），而在 $\mathbb{Z}\_N$ 上计数下界 $\sqrt{N}$ 与构造同阶——「模板 + 平移」的区间构造比群上的构造贵得多，这也是 Li–Yip 必须重做构造、不能直接搬用整数结果的原因。

## 10. 开放问题 {#open}

**论文明确提出的三条：**

1. 定理 1.8 只证了极限存在、定理 1.6 只给出 $g\to\infty$ 的行为，**极限的精确值**是什么？
2. **加法基版本**：能否对每个固定 $g$ 证明 $\lim_n\nu_g(G^n)/(\sqrt{g}\lvert G\rvert^{n/2})$ 存在？作者指出加法基更难，因为 $\nu_1(G^n)=(1+o_n(1))\lvert G\rvert^{n/2}$ 本身就不成立。
3. 能否减弱定理 1.8 中 $\Phi(G_2)\ge 0$ 这一可容许性条件？

**文献中尚未解决的相关问题：**

4. $\lim_n\beta_g(n)/\sqrt{n}$ 在 $g\ge 4$ 时是否存在（CRV 时代遗留）。
5. $\sigma$、$\tau$、$d^{\ast}$ 的精确值（目前只有数值区间）。
6. 是否存在 $\varepsilon\gt 0$ 与有限阿贝尔群列，使 $\eta_1(G)\gt \varepsilon\sqrt{\lvert G\rvert}$ 且间隙不可消除（Schmutz–Tait 转述的公开问题）。

## 11. 阅读路线 {#reading-route}

1. **入门（半天）：** Li–Yip 的 §1（定义 + 动机 + 定理陈述）→ 本文第 2、3 节。目标：能自己复述计数下界，并解释为什么加法方向比差方向多损失一个 $\sqrt{2}$。
2. **进阶（2–3 天）：** CRV (2010) 的 $\sigma$ 与粘贴构造 → Kravitz (2021) 的 $\tau$ 与概率方法 → Schmutz–Tait (2025) 的存在性证明。目标：说清「离散极值 → 连续不等式」这条桥的三段结构。
3. **构造（1 周）：** Wan 的 Galois 环章节、Pott 的 RDS 综述 → Li–Yip 第 3–4 节。目标：独立验证 $S=\lbrace(x,x^2)\rbrace$ 的覆盖计算，并说清 $p=2$ 处为何必须绕行。

## 12. 参考文献 {#references}

1. H. Rohrbach, Anwendung eines Satzes der additiven Zahlentheorie auf eine gruppentheoretische Frage, *Math. Z.* 42 (1937) 538–542.
2. P. Erdős, P. Turán, On a problem of Sidon in additive number theory, and on some related problems, *J. London Math. Soc.* 16 (1941) 212–215.
3. L. Rédei, A. Rényi, On the representation of the numbers $1,2,\dots,N$ by means of differences, *Mat. Sbornik N.S.* 24(66) (1949) 385–389.
4. A. Stöhr, Gelöste und ungelöste Fragen über Basen der natürlichen Zahlenreihe I, II, *J. Reine Angew. Math.* 194 (1955) 40–65, 111–140.
5. R. L. Graham, N. J. A. Sloane, On additive bases and harmonious graphs, *SIAM J. Algebraic Discrete Methods* 1 (1980) 382–404.
6. L. Finkelstein, D. Kleitman, T. Leighton, Applying the classification theorem for finite simple groups to minimize pin count in uniform permutation architectures, LNCS 319 (1988) 247–256.
7. E. A. Bertram, M. Herzog, On medium-size subgroups and bases of finite groups, *J. Combin. Theory Ser. A* 57 (1991) 1–14.
8. G. Kozma, A. Lev, Bases and decomposition numbers of finite groups, *Arch. Math. (Basel)* 58 (1992) 417–424.
9. K. O'Bryant, A complete annotated bibliography of work related to Sidon sequences, *Electron. J. Combin.* DS11 (2004).
10. B. Green, Finite field models in additive combinatorics, *Surveys in Combinatorics 2005*, LMS Lecture Note Ser. 327, 1–27.
11. J. Cilleruelo, I. Ruzsa, C. Vinuesa, Generalized Sidon sets, *Adv. Math.* 225 (2010) 2786–2807；[arXiv:0909.5024](https://arxiv.org/abs/0909.5024).
12. E. Croot, V. F. Lev, P. P. Pach, Progression-free sets in $\mathbb{Z}\_4^n$ are exponentially small, *Ann. of Math.* 185 (2017) 331–337.
13. J. S. Ellenberg, D. Gijswijt, On large subsets of $\mathbb{F}\_q^n$ with no three-term arithmetic progression, *Ann. of Math.* 185 (2017) 339–343.
14. T. Banakh, V. Gavrylkiv, Difference bases in finite Abelian groups, *Acta Sci. Math. (Szeged)* 85 (2019) 119–137；[arXiv:1704.02471](https://arxiv.org/abs/1704.02471).
15. T. Banakh, V. Gavrylkiv, Difference bases in cyclic groups, *J. Algebra Appl.* 18 (2019) 1950081.
16. R. C. Barnard, S. Steinerberger, Three convolution inequalities on the real line with connections to additive combinatorics, *J. Number Theory* 207 (2020) 42–55；[arXiv:1903.08731](https://arxiv.org/abs/1903.08731).
17. N. Kravitz, Generalized difference sets and autocorrelation integrals, *Acta Arith.* 199 (2021) 199–219；[arXiv:2004.06611](https://arxiv.org/abs/2004.06611).
18. S. Peluse, Finite field models in arithmetic combinatorics—twenty years on, *Surveys in Combinatorics 2024*, LMS Lecture Note Ser. 493, 159–199.
19. E. Schmutz, M. Tait, Cardinalities of $g$-difference sets, *Integers* 25 (2025), Paper No. A77；[arXiv:2501.11736](https://arxiv.org/abs/2501.11736).
20. A. Pott, A survey on relative difference sets, *Ohio State Univ. Math. Res. Inst. Publ.* 4 (1996) 195–232.
21. A. Pott, K.-U. Schmidt, Y. Zhou, Semifields, relative difference sets, and bent functions, *Radon Ser. Comput. Appl. Math.* 16 (2014) 161–178.
22. Z.-X. Wan, *Finite Fields and Galois Rings*, World Scientific, 2012.
23. B. R. McDonald, *Finite Rings with Identity*, Marcel Dekker, 1974.
24. S. Li, A. Pott, R. Schüler, Formal duality in finite abelian groups, *J. Combin. Theory Ser. A* 162 (2019) 354–405.
25. G. H. Hardy, S. Ramanujan, Asymptotic formulae in combinatory analysis, *Proc. London Math. Soc.* (2) 17 (1918) 75–115.
26. G. E. Andrews, *The Theory of Partitions*, Cambridge Univ. Press, 1998.
27. S. Li, C. H. Yip, Generalized additive bases and difference bases for Cartesian product of finite abelian groups, [arXiv:2509.24034](https://arxiv.org/abs/2509.24034) (2025).
