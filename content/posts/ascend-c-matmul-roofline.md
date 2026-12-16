---
title: "Matmul 算子性能建模与 Bound 判断"
date: 2026-12-15T08:00:00+08:00
draft: false
tags: ["Ascend C", "Matmul", "Roofline", "性能建模"]
categories: ["Ascend C 算子开发"]
summary: "基于 Roofline 模型，推导普通矩阵乘中 MMAD、MTE2、MTE1 和 FIXPIPE 的理论耗时，以及各搬运流水满足 Cube 连续计算所需的带宽。"
showtoc: true
tocopen: true
---

## 1. 性能瓶颈分析

考虑普通矩阵乘 $C=A B$，其中 $A$ 的形状为 $M\times K$，$B$ 的形状为 $K\times N$，输出 $C$ 的形状为 $M\times N$。每个输出元素都是 A 的一行与 B 的一列做内积的结果。

$$
C_{ij}=\sum_{k=0}^{K-1} A_{ik}B_{kj}
$$

在昇腾 Cube 上，完成一次矩阵乘需要一条计算流水和三条搬运流水。

| 流水 | 工作内容 | 数据通路 |
| --- | --- | --- |
| MMAD | 矩阵乘加与累加 | L0A、L0B → L0C |
| MTE2 | 搬入 A、B 的矩阵块 | GM → L1 |
| MTE1 | 将 A、B 的矩阵块送入 Cube 的输入缓冲区 | L1 → L0A、L0B |
| FIXPIPE | 搬出累加完成的结果 C | L0C → GM |

当 MMAD 计算限制吞吐量时，称为 **Cube Bound**。当搬运限制吞吐量时，称为 **Memory Bound**，可进一步按瓶颈所在的流水分为 MTE2 Bound、MTE1 Bound 和 FIXPIPE Bound。

## 2. 性能建模公式

### 2.1 基本原理

根据 Roofline 模型，设计算量为 $F$（MAC），峰值算力为 $P$（MAC/s），数据搬运量为 $Q$，带宽为 $B$。算术强度 $I=F/Q$ 表示每搬运一个字节所完成的计算量。算子的理论吞吐上限和对应的耗时下界为

$$
P_{\max}=\min(P, I B)
$$

$$
T_{\min}=\frac{F}{P_{\max}}
=\max\left(\frac{F}{P},\frac{Q}{B}\right)
$$

将搬运过程按硬件流水展开。在各流水充分重叠、各核负载均衡的条件下，取完成同一份工作所需的最长流水时间，得到算子的理论稳态耗时。

$$
T_{\mathrm{op}}=\max\left(
T_{\mathrm{cube}},\,T_{\mathrm{mte2}},\,
T_{\mathrm{mte1}},\,T_{\mathrm{fixp}}
\right)
$$

### 2.2 参数说明

| 符号 | 含义 |
| --- | --- |
| $M,N,K$ | 输出矩阵的行数、列数和矩阵乘的归约长度 |
| $M_b,N_b,K_b$ | L0 基础块大小，分别对应 `baseM`、`baseN`、`baseK` |
| $p,f$ | 参与计算的 Cube 核数、工作频率（Hz） |
| $u$ | 单个 Cube 核每个时钟周期的峰值乘加次数（MAC/cycle） |
| $s_A,s_B,s_C$ | A、B、C 各自每个元素占用的字节数 |
| $B_{\mathrm{mte2}},B_{\mathrm{fixp}}$ | 所有参与核合计的 MTE2 有效读带宽、FIXPIPE 有效写带宽 |
| $B_{\mathrm{L0A}},B_{\mathrm{L0B}}$ | 单核内 A、B 两侧的搬运带宽 |

以下假设矩阵尺寸可被基础块整除，不计尾块补齐、指令发射和同步开销。带宽单位为 B/s，耗时单位为秒。小写 $t$ 表示单核完成一次基础块计算或搬运所需的时间，大写 $T$ 表示完成整个矩阵乘时对应流水的耗时。

## 3. 流水理论耗时评估

### 3.1 MMAD 计算时间

由矩阵乘的定义，每个输出元素沿 K 方向做 $K$ 次乘法和 $K-1$ 次加法。按 Cube 的乘加吞吐量建模时，从零开始累加，每个输出元素计 $K$ 次乘加。输出矩阵共有 $MN$ 个元素，因此总计算量为

$$
F=MNK\quad\mathrm{MAC}
$$

一拍就是一个时钟周期。若一个 Cube 核每拍最多完成 $u$ 次乘加，工作频率为 $f$ Hz，则单核每秒最多完成 $uf$ 次乘加。使用 $p$ 个核时，

$$
P_{\mathrm{core}}=uf,\qquad P_{\mathrm{cube}}=puf
$$

下面沿用 [CANN 矩阵乘性能建模示例](https://gitcode.com/cann/cann-samples/blob/master/Samples/2_Performance/matmul_story/docs/quant_matmul_mx_performance.md#算子性能建模)的写法。假设目标芯片在当前精度下，单核每拍的计算量等效于完成一次 $16\times C_0$ 与 $C_0\times16$ 的矩阵乘，即 $u=16\times C_0\times16$。MMAD 的理论计算时间为

$$
T_{\mathrm{cube}}=\frac{MNK}{puf}
=\frac{M\times K\times N}{16\times C_0\times16\times\text{核数}\times\text{频率}}
$$

这里的 $C_0$ 表示这个等效计算块在 K 方向的长度。它和存储对齐容易混淆。以 [32 B 的分形内轴](https://asc.gitcode.com/guide/technical_appendix/concepts_and_terms/neural_networks_and_operators/data_layout.html)为例，32 B 能容纳 8 个 FP32 元素或 16 个 FP16 元素。仅凭这个对齐要求无法推算每拍的乘加次数，实际建模时要根据芯片、数据类型和计算模式确定 $u$。

一条 MMAD 指令处理的基础块可以更大。按峰值吞吐量估算，完成一个基础块需要 $M_bN_bK_b/u$ 个时钟周期。下文各式中的 $16\times C_0\times16$ 均可按目标硬件的 $u$ 代入。

若使用浮点算力（FLOP/s），一次乘加计作两次浮点运算。总计算量和峰值算力同时乘 2，得到相同的计算时间。

$$
T_{\mathrm{cube}}=\frac{2MNK}{2puf}
$$

### 3.2 MTE2 搬运时间

按 $M_b\times N_b$ 切分输出矩阵。假设各输出块独立从 GM 搬入所需的 A、B 数据，则同一份输入会被多次读取。

- 沿 N 方向共有 $N/N_b$ 个输出块，A 的同一个行块需要搬入 $N/N_b$ 次。
- 沿 M 方向共有 $M/M_b$ 个输出块，B 的同一个列块需要搬入 $M/M_b$ 次。

两侧的搬运量分别为

$$
Q_A=MKs_A\frac{N}{N_b},
\qquad
Q_B=NKs_B\frac{M}{M_b}
$$

下文假设 A、B 使用相同的输入类型，记 $s_A=s_B=s=\mathrm{sizeof}(\mathrm{dtype})$。将总搬运量 $Q_A+Q_B$ 除以 MTE2 综合带宽，得到

$$
\begin{aligned}
T_{\mathrm{mte2}}&=\frac{\left(M\cdot\frac{N}{\mathrm{baseN}}+N\cdot\frac{M}{\mathrm{baseM}}\right)\cdot K}{\mathrm{BandWidth}_{\mathrm{mte2}}} \\
&\quad{}\times \mathrm{sizeof}(\mathrm{dtype})
\end{aligned}
$$

MTE2 读取的是 GM 地址。启用 [L2 缓存](https://asc.gitcode.com/api/SIMD-API/c_api/cache_ctrl/overview.html)时，命中后由 L2 提供数据，未命中时需要访问外存。下式沿用示例中的 DDR 下标来表示外存，在采用 HBM 的设备上按 HBM 估算。若首次读取来自外存，重复读取全部命中 L2，则可将搬运量拆为两部分。

$$
\mathrm{Size}_{\mathrm{DDR}}=(M+N)\cdot K\cdot \mathrm{sizeof}(\mathrm{dtype})
$$

$$
\begin{aligned}
\mathrm{Size}_{\mathrm{L2}}&=\left(M\cdot\frac{N}{\mathrm{baseN}}+N\cdot\frac{M}{\mathrm{baseM}}\right)\cdot K \\
&\quad{}\times \mathrm{sizeof}(\mathrm{dtype}) \\
&\quad{}- \mathrm{Size}_{\mathrm{DDR}}
\end{aligned}
$$

相应的 MTE2 搬运时间可近似写为

$$
T_{\mathrm{mte2}}\approx\frac{\mathrm{Size}_{\mathrm{DDR}}}{\mathrm{BandWidth}_{\mathrm{DDR}}}+\frac{\mathrm{Size}_{\mathrm{L2}}}{\mathrm{BandWidth}_{\mathrm{L2}}}
$$

其中 $\mathrm{BandWidth}_{\mathrm{DDR}}$ 和 $\mathrm{BandWidth}_{\mathrm{L2}}$ 分别表示从外存和 L2 向各核 L1 搬入数据的有效带宽。上式按数据来源分摊时间，与使用综合带宽的公式是同一条流水的两种估算方法。

#### 以 3 × 3 输出分块为例

下面用一个例子说明 MTE2 的综合带宽怎么算。将 A 沿 M 方向分成 3 个行块，将 B 沿 N 方向分成 3 个列块，得到 9 个输出块。图中以 N 为内层循环，先算完第一行的 `block00`、`block01`、`block02`，再换到下一行。

![A 的三个行块和 B 的三个列块相乘，输出矩阵 C 按行从左向右遍历](/images/ascend-c/matmul-roofline-blocks.png)

先假设 L2 初始为空、容量足够，读入的数据在后续访问前不会被替换。各输出块独立搬入 A、B，不跨块复用 L1。按图中的顺序逐块访问，表里的 `A[i,:]` 和 `B[:,j]` 分别代表第 i 个行块和第 j 个列块。

| 输出块 | A 行块 | A 数据来源 | B 列块 | B 数据来源 |
| --- | --- | --- | --- | --- |
| `block00` | `A[0,:]` | 外存 | `B[:,0]` | 外存 |
| `block01` | `A[0,:]` | L2 | `B[:,1]` | 外存 |
| `block02` | `A[0,:]` | L2 | `B[:,2]` | 外存 |
| `block10` | `A[1,:]` | 外存 | `B[:,0]` | L2 |
| `block11` | `A[1,:]` | L2 | `B[:,1]` | L2 |
| `block12` | `A[1,:]` | L2 | `B[:,2]` | L2 |
| `block20` | `A[2,:]` | 外存 | `B[:,0]` | L2 |
| `block21` | `A[2,:]` | L2 | `B[:,1]` | L2 |
| `block22` | `A[2,:]` | L2 | `B[:,2]` | L2 |

看 `block01` 和 `block10` 就能理解两种复用。计算 `block01` 时，刚用过的 `A[0,:]` 命中 L2，`B[:,1]` 需要首次读取。换到 `block10` 时，新的 `A[1,:]` 需要首次读取，`B[:,0]` 已经在计算 `block00` 时读过。

每个行块和列块都使用了 3 次，其中 1 次来自外存，2 次命中 L2。也就是说，MTE2 一共搬入了 3 份 A 和 3 份 B，外存只需提供 1 份 A 和 1 份 B。令 $S=(M+N)Ks$ 表示完整读一遍 A、B 的字节数，代入上面的公式就能得到

$$
T_{\mathrm{mte2}}\approx
\frac{S}{\mathrm{BandWidth}_{\mathrm{DDR}}}
+\frac{2S}{\mathrm{BandWidth}_{\mathrm{L2}}}
$$

这里统计的是按顺序访问时的理想流量。多核同时读同一地址时，还可能发生[同地址访问冲突](https://asc.gitcode.com/guide/operator_practice/simd_operator_optimization/memory_access/avoid_same_address_access.html)，不能用这张表直接推断每个核的命中情况。

#### 遍历顺序怎样影响 L2 命中

在上述假设下，交换 M、N 的遍历顺序不会改变外存读取量。当 L2 容量有限时，以 N 为内层循环可以连续复用 A 的行块，以 M 为内层循环可以连续复用 B 的列块。哪种顺序更合适，取决于块大小、缓存容量和多核调度。

下图展示了滑窗调度中可以采用的蛇形遍历。第一行从左向右，第二行从右向左。这样从 `block02` 切换到 `block12` 时，两个输出块紧接着使用同一个 `B[:,2]`，缩短了这份数据两次访问之间的间隔。

![蛇形遍历在右端从 block02 转到 block12，在左端从 block10 转到 block20](/images/ascend-c/matmul-roofline-snake.png)

如果输入已驻留在 L1 并跨输出块复用，连相应的 MTE2 请求也可以省去。此时应按实际搬入次数重新计算 $Q_A$ 和 $Q_B$。

### 3.3 MTE1 搬运时间

MTE1 是核内流水。对一次基础块计算，A 侧需要搬运 $M_bK_b$ 个 A 元素，B 侧需要搬运 $N_bK_b$ 个 B 元素。按两侧搬运时间相加，单核单次基础块的耗时为

$$
\begin{aligned}
t_{\mathrm{mte1}}&=\frac{\mathrm{baseM}\cdot\mathrm{baseK}\cdot \mathrm{sizeof}(\mathrm{dtype})}{\mathrm{BandWidth}_{\mathrm{L0A}}} \\
&\quad{}+\frac{\mathrm{baseN}\cdot\mathrm{baseK}\cdot \mathrm{sizeof}(\mathrm{dtype})}{\mathrm{BandWidth}_{\mathrm{L0B}}}
\end{aligned}
$$

对应的单核 MMAD 计算时间为

$$
t_{\mathrm{cube}}=\frac{M_bK_bN_b}{P_{\mathrm{core}}}
$$

判断 MTE1 能否跟上 MMAD 时，可直接比较这两个单块时间。若与整算子的其他流水一起取最大值，则需乘以每核执行的基础块次数。在均匀分核且每轮都从 L1 加载输入的条件下，

$$
T_{\mathrm{mte1}}
=\frac{1}{p}\frac{M}{M_b}\frac{N}{N_b}\frac{K}{K_b}
\,t_{\mathrm{mte1}}
$$

### 3.4 FIXPIPE 搬出时间

假设所有 K 分块的部分积均在 L0C 中累加，完成归约后，每个输出元素只写回 GM 一次。输出矩阵有 $MN$ 个元素，搬出时间为

$$
T_{\mathrm{fixp}}=\frac{M\times N\times s_C}{\mathrm{BandWidth}_{\mathrm{fixp}}}
$$

这里的 $s_C$ 按写入 GM 的输出类型计算，L0C 内部的累加精度不影响最终写回的字节数。增加 K 会增加乘加次数，但不改变最终输出的元素个数。

## 4. 流水理论耗时对比

要使 MMAD 连续计算，每条搬运流水都应在对应的计算时间内完成。以下令 $T_{\mathrm{cube}}\geq T_i$，分别推导三条搬运流水所需的最低带宽。

### 4.1 MTE2 与 MMAD

将整算子的 MTE2 搬运时间与 MMAD 计算时间对比。

$$
\begin{aligned}
&\frac{M\times K\times N}{16\times C_0\times16\times\text{核数}\times\text{频率}} \\
&\geq \frac{\left(M\cdot\frac{N}{\mathrm{baseN}}+N\cdot\frac{M}{\mathrm{baseM}}\right)\cdot K}{\mathrm{BandWidth}_{\mathrm{mte2}}} \\
&\quad{}\times \mathrm{sizeof}(\mathrm{dtype})
\end{aligned}
$$

约去 $MNK$，得到 MTE2 搬运可被计算覆盖的条件。

$$
\begin{aligned}
\mathrm{BandWidth}_{\mathrm{mte2}}&\geq \left(\frac{1}{\mathrm{baseN}}+\frac{1}{\mathrm{baseM}}\right) \\
&\quad{}\times \mathrm{sizeof}(\mathrm{dtype}) \\
&\quad{}\times 16\times C_0\times16\times \text{核数}\times\text{频率}
\end{aligned}
$$

所需带宽与核数、频率成正比。增大 `baseN` 可以减少 A 的重复搬入，增大 `baseM` 可以减少 B 的重复搬入。两个维度的取值同时受 L0C 累加块容量限制。

### 4.2 MTE1 与 MMAD

两条流水均位于 Cube 核内，按单核单次基础块比较。

$$
\begin{aligned}
&\frac{\mathrm{baseM}\cdot\mathrm{baseK}\cdot\mathrm{baseN}}{16\times C_0\times16\times\text{频率}} \\
&\geq \left(\frac{\mathrm{baseM}\cdot\mathrm{baseK}}{\mathrm{BandWidth}_{\mathrm{L0A}}}+\frac{\mathrm{baseN}\cdot\mathrm{baseK}}{\mathrm{BandWidth}_{\mathrm{L0B}}}\right) \\
&\quad{}\times \mathrm{sizeof}(\mathrm{dtype})
\end{aligned}
$$

两边约去 $K_b$，得到

$$
\begin{aligned}
&\frac{\mathrm{baseM}\cdot\mathrm{baseN}}{16\times C_0\times16\times\text{频率}} \\
&\geq \left(\frac{\mathrm{baseM}}{\mathrm{BandWidth}_{\mathrm{L0A}}}+\frac{\mathrm{baseN}}{\mathrm{BandWidth}_{\mathrm{L0B}}}\right) \\
&\quad{}\times \mathrm{sizeof}(\mathrm{dtype})
\end{aligned}
$$

当 $B_{\mathrm{L0A}}=B_{\mathrm{L0B}}=B_{\mathrm{mte1}}$ 时，可进一步化简为

$$
\begin{aligned}
\mathrm{BandWidth}_{\mathrm{mte1}}&\geq \left(\frac{1}{\mathrm{baseN}}+\frac{1}{\mathrm{baseM}}\right) \\
&\quad{}\times \mathrm{sizeof}(\mathrm{dtype}) \\
&\quad{}\times 16\times C_0\times16\times \text{频率}
\end{aligned}
$$

用前面定义的单核每拍乘加次数 $u$ 和输入元素字节数 $s$，将 MTE1 和 MTE2 的带宽条件并列写为

$$
\begin{aligned}
B_{\mathrm{mte1}}&\geq uf\,s\left(\frac{1}{N_b}+\frac{1}{M_b}\right) \\
B_{\mathrm{mte2}}&\geq puf\,s\left(\frac{1}{N_b}+\frac{1}{M_b}\right)
\end{aligned}
$$

两式相差一个核数 $p$，因为 MTE1 按单核带宽计算，MTE2 按所有参与核的合计带宽计算。若 A 或 B 在 L1 跨输出块复用，MTE2 的带宽要求会下降，MTE1 仍需按实际加载到 L0 的次数计算。

MTE1 的带宽要求由单核算力和 `baseM`、`baseN` 决定。增大 `baseK` 时，单次计算量和搬运量同比增加，两者的理论耗时比保持不变。

### 4.3 FIXPIPE 与 MMAD

将整算子的结果搬出时间与 MMAD 计算时间对比。

$$
\begin{aligned}
&\frac{M\times K\times N}{16\times C_0\times16\times\text{核数}\times\text{频率}} \\
&\geq \frac{M\times N\times s_C}{\mathrm{BandWidth}_{\mathrm{fixp}}}
\end{aligned}
$$

约去 $MN$，得到 FIXPIPE 搬出可被计算覆盖的条件。

$$
\mathrm{BandWidth}_{\mathrm{fixp}}\geq\frac{16\times C_0\times16\times\text{核数}\times\text{频率}}{K}\cdot s_C
$$

所需的写回带宽与完整归约长度 $K$ 成反比。给定算力和写回带宽，两条流水耗时相等时的临界值为

$$
K_{\mathrm{crit}}=\frac{P_{\mathrm{cube}}s_C}{B_{\mathrm{fixp}}}
$$

当 $K<K_{\mathrm{crit}}$ 时，FIXPIPE 搬出时间超过 MMAD 计算时间。因此小 K 场景更容易出现 FIXPIPE Bound。

## 5. Bound 判定与优化目标

将各条搬运流水的时间除以 MMAD 计算时间，得到无量纲的耗时比。

$$
R_i=\frac{T_i}{T_{\mathrm{cube}}},\qquad
i\in\{\mathrm{mte2},\mathrm{mte1},\mathrm{fixp}\}
$$

若三个比值都小于 1，计算最慢，算子为 **Cube Bound**。若最大比值大于 1，对应的搬运流水就是瓶颈。若多条流水并列最长，则这些流水共同限制吞吐量。

| 最长流水 | Bound 类型 | 主要限制因素 |
| --- | --- | --- |
| MMAD | Cube Bound | Cube 算力及多核负载均衡 |
| MTE2 | MTE2 Bound | 输入重复搬运量、DDR 与 L2 的有效带宽 |
| MTE1 | MTE1 Bound | 基础块的 M、N 尺寸及单核 L1 到 L0 的带宽 |
| FIXPIPE | FIXPIPE Bound | 完整 K 长度、输出元素字节数及写回带宽 |

优化目标是缩短最长流水的耗时。若三条搬运流水都能被计算覆盖，理论耗时由 MMAD 决定。若仍有搬运流水更慢，应优先减少该流水的搬运量或提高有效带宽。
