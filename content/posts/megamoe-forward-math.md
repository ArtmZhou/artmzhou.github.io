---
title: "MegaMoE 前向算子计算部分的数学推导"
date: 2026-12-08T11:00:00+08:00
draft: false
tags: ["Ascend C", "MegaMoE", "MoE", "矩阵计算"]
categories: ["Ascend C 算子开发"]
summary: "从 Dispatch 的取行矩阵，到 GMM1、SwiGLU、GMM2，再到 Combine 回填与 Unpermute 聚合，推导 MegaMoE 前向数据流并说明两种权重模式的差异。"
showtoc: true
tocopen: true
---

MegaMoE 接收已经选好的专家 ID、路由权重和预量化的 token。对一张源卡上的 \(M\) 个 token，Dispatch 按专家收集输入，专家计算各自的矩阵，Combine 把结果写回源卡的 `[M, 6, H]` 缓冲区，Unpermute 再沿长度为 6 的槽位轴聚合成 `[M, H]`。

本文按本地 MegaMoE DSL 实现的前向路径推导，假设每张卡有相同的 \(M\) 个 token、所有路由有效且没有容量截断。公式先描述逻辑矩阵运算，再说明量化与舍入边界；它们不代表无误差的浮点计算。

原始手绘概览如下。图中的共享专家连线仅表示整体汇合关系：共享专家不参与 Top-6 选择，也不占用 Combine 的六个槽位，而是在本卡计算后直接送入 Unpermute。

![MegaMoE 原始手绘概览：路由专家与共享专家最终汇合](/images/ascend-c/megamoe-forward-overview.png)

准确的数据路径为：

```text
路由分支：X → Dispatch → GMM1 → SwiGLU → GMM2 → Combine ─┐
共享分支：X → 本卡共享专家 FFN ──────────────────────────┤
                                                       ↓
                                                   Unpermute → Y
```

## 输入矩阵与流程示意图

对源 rank \(r\)，用 \(X_r\in\mathbb R^{M\times H}\) 表示该卡 token 的逻辑数值。测试中一个 rank 对应一个绑定 NPU 的进程。用 \(E_r\) 和 \(W_r\) 分别表示形状为 `[M, K]` 的专家 ID 和路由权重，\(K\) 是 Top-K。\(E_r[t,k]\) 表示 token \(t\) 的第 \(k\) 个槽位选中的专家，\(W_r[t,k]\) 是该槽位的标量权重。槽位下标取 \(0\) 到 \(K-1\)，只统计路由专家。共享专家独立处理本卡全部 token，不占用这 \(K\) 个槽位，最后单独相加。本文例子取 \(K=6\)。

| 参数 | 含义 |
| --- | :---: |
| \(P\) | EP 通信域中的 rank 数 |
| \(M\) | 每张源卡的输入 token 数 |
| \(H\) | token 的隐藏维度 |
| \(I\) | 专家中间维度 |
| \(K\) | 每个 token 的路由槽位数 |
| \(M_e\) | 专家 \(e\) 收到的有效路由行数 |

[![跨 rank 的 token 分发、专家计算与结果回传手绘图](/images/ascend-c/megamoe-forward-dataflow.png)](/images/ascend-c/megamoe-forward-dataflow.png)

这张原始手绘图用 Top-3 展示数据流，与正文的 Top-6 算例分别独立。中间三个计算框应依次读作 **GMM1 → SwiGLU → GMM2**，第二个框误写成了 GMM1；图中省略了共享专家分支。点击可查看大图。


## Dispatch 按专家收集输入行

把各源卡的 \(X_r\) 按 rank 顺序在数学上堆成矩阵 \(X\in\mathbb R^{PM\times H}\)，其中 \(X[rM+t,:]=X_r[t,:]\)。这只是全局行号与本卡行号的映射，不要求设备实际构造完整的全局矩阵。

例如，两张卡各有三个 token，rank 0 对应全局行 0、1、2，rank 1 对应全局行 3、4、5；两张卡的本地行号都从 0 开始。若各卡 token 数不同，则把 \(rM\) 换成此前各卡 token 数的前缀和。

这里只讨论路由专家。对专家 \(e\)，收集所有满足 \(E_r[t,k]=e\) 的路由。记专家输入第 \(j\) 行的来源为 \(\rho_e(j)=(r_j,t_j,k_j)\)，按来源索引取行就得到 \(X_e\)。

$$
X_e =
\begin{bmatrix}
X_{r_0}[t_0,:]\\
X_{r_1}[t_1,:]\\
\vdots\\
X_{r_{M_e-1}}[t_{M_e-1},:]
\end{bmatrix}
\in\mathbb R^{M_e\times H}.
$$

如果把收集行写成矩阵乘，可以定义取行矩阵 \(P_e\in\{0,1\}^{M_e\times PM}\)。它的第 \(j\) 行在第 \(r_jM+t_j\) 列取 1，其余列取 0，于是 \(X_e=P_eX\)。设备端按索引搬运这些行，并为每条路由保存 \(\rho_e(j)\)，供 Combine 按源卡、token 和槽位回填结果。

\(M_e\) 统计的是路由记录数；同一 token 可以出现在不同专家的输入中。在无丢弃条件下，所有路由专家满足 \(\sum_e M_e=PMK\)。

## 专家计算 GMM1 SwiGLU 和 GMM2

以下使用无偏置、无有效截断的标准 SwiGLU。\(W_{1,e}\) 和 \(W_{2,e}\) 表示解码并乘上 scale 后的逻辑权重，不是低比特存储字节；\(X_r\) 同样表示预量化输入解码后的逻辑值。

对专家 \(e\) 的整批 \(M_e\) 行，记 \(W_{g,e}\) 和 \(W_{u,e}\) 为形状 `[H, I]` 的投影权重。GMM1 使用拼接后的 \(W_{1,e}=[W_{g,e}\mid W_{u,e}]\in\mathbb R^{H\times 2I}\)，一次算出两组投影。

$$
\begin{aligned}
[G_e\mid U_e] &= X_e W_{1,e} &&\in\mathbb R^{M_e\times 2I},\\
A_e &= \operatorname{SiLU}(G_e)\odot U_e
    = \frac{G_e}{1+\exp(-G_e)}\odot U_e &&\in\mathbb R^{M_e\times I},\\
Z_e &= A_e W_{2,e},\qquad W_{2,e}\in\mathbb R^{I\times H} &&\Longrightarrow Z_e\in\mathbb R^{M_e\times H}.
\end{aligned}
$$

SwiGLU 里的指数、除法和乘法逐元素执行。\(G_e\) 的每一行有 \(I\) 个 gate 值，路由权重 \(W_r[t,k]\) 则是整条路由共用的一个标量。矩阵乘沿特征维做归约，各 token 行独立。Case 13 的形状从 `[M_e,5120]` 变成 `[M_e,4608]`，随后得到 `[M_e,2304]` 的激活，再投影回 `[M_e,5120]`。设备端按 tile 执行这些矩阵乘。

上述 \(Z_e\) 是忽略中间舍入的数学输出，后文用 \(\widetilde Z_e\) 表示实际写出的 BF16 结果。

真实计算中，GMM1 的输出以 BF16 进入 SwiGLU。激活结果先转 BF16，再按每 32 个元素共享一个 scale 的方式做 MX FP8 量化。若 \(Q_e\) 是 E4M3FN 编码，\(s_{j,g}\) 是把 E8M0 字节解码后的组 scale，则 GMM2 使用的激活逻辑值是 \(\widehat A_e[j,i]=\operatorname{decode}(Q_e[j,i])\,s_{j,\lfloor i/32\rfloor}\)。本文核对的算例中，路由专家用 A8W4（FP8 激活、FP4 权重），共享专家用 A8W8（FP8 激活、FP8 权重），两者都带组 scale。GMM2 的输出以 BF16 写出。

## Combine 把专家输出写回源卡

对源卡 \(r\)，回传缓冲区 \(C_r\) 的逻辑形状是 `[M, K, H]`。Combine 对实际专家输出矩阵 \(\widetilde Z_e\) 的每一行执行以下写入。

$$
\boxed{C_r[t,k,:]\ \leftarrow\ \widetilde Z_e[j,:]\qquad\text{当 }\rho_e(j)=(r,t,k).}
$$

这次写入有三个坐标。\(r\) 选择源卡的 `combined` 缓冲区，\(t\) 选择缓冲区中该 token 的 \(K\) 行，\(k\) 选择其中一行。实际缓冲区按 `[MK, H]` 寻址，目标行是 \(tK+k\)。GMM2 把输出 tile 和对应的路由记录传给 Combine，Combine 按相同的目标行写入该 tile 的列范围。

例如：rank 0 上的 token 2 在槽位 4 选了专家 7，源卡的展平路由下标是 \(2\times6+4=16\)。Dispatch 用 `16 // 6` 和 `16 % 6` 还原 token 和槽位，并保存 `(0, 2, 4)`。假设这条路由在专家 7 的输入中下标为 5，GMM2 就会产出 \(\widetilde Z_7[5,:]\)。Combine 使用该记录，把这一行复制到 rank 0 的 `combined[16,:]`。下表列的是 rank 0 的 `combined` 行号，均从 0 开始。

| 源 token | 槽位 0 | 槽位 1 | 槽位 2 | 槽位 3 | 槽位 4 | 槽位 5 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 1 | 2 | 3 | 4 | 5 |
| 1 | 6 | 7 | 8 | 9 | 10 | 11 |
| 2 | 12 | 13 | 14 | 15 | **16** | 17 |

## Unpermute 沿槽位轴加权求和

固定源卡 \(r\)。从 \(C_r\) 取出槽位 \(k\) 上所有 token 的结果，得到矩阵 \(C_r^{(k)}=C_r[:,k,:]\in\mathbb R^{M\times H}\)。令 \(D_r^{(k)}=\operatorname{diag}(W_r[:,k])\in\mathbb R^{M\times M}\)。左乘 \(D_r^{(k)}C_r^{(k)}\) 会把第 \(t\) 行的 \(H\) 个元素统一乘上标量 \(W_r[t,k]\)。

源卡的共享专家对 \(X_r\) 单独执行自己的 SwiGLU FFN，得到与输入行顺序一致的 \(S_r\in\mathbb R^{M\times H}\)。这里 \(S_r\) 表示共享分支实际写出的 BF16 结果。在 `mode 0` 下，所有槽位的加权矩阵与 \(S_r\) 相加，得到整卡输出 \(Y_r\)。

$$
\boxed{
Y_r=\operatorname{BF16}\!\left(\sum_{k=0}^{K-1}D_r^{(k)}C_r^{(k)}+S_r\right)
\in\mathbb R^{M\times H}.
}
$$

设备端用广播乘法完成逐行缩放。它按槽位顺序用 FP32 累加，最后加共享专家的结果并转 BF16。这个过程对 \(M\) 个 token 各保留一行，将 `[M, 6, H]` 聚合成 `[M, H]`。

只取刚才的 token 2 来手算，用 \(H=2\) 的小向量代替实际的隐藏维度。下面使用非负且总和为 1 的路由权重，仅演示加权求和，不模拟量化过程。例子里槽位 4 的专家输出 \(\widetilde Z_7[5,:]\) 取 \([4,8]\)，权重取 \(0.25\)。

$$
\underbrace{\begin{bmatrix}0.125 & 0.25 & 0.125 & 0 & 0.25 & 0.25\end{bmatrix}}_{[1,6]}
\underbrace{\begin{bmatrix}2&4\\8&0\\2&2\\0&6\\4&8\\0&2\end{bmatrix}}_{[6,2]}
+\underbrace{\begin{bmatrix}1&1\end{bmatrix}}_{\text{共享专家}}
=\begin{bmatrix}4.5&4.25\end{bmatrix}.
$$

## mode 1：路由权重移到 SwiGLU 之后

这里的 `mode` 对应实现中的 `topk_weights_type`。对专家 \(e\)，令 \(w_e[j]=W_{r_j}[t_j,k_j]\)，并定义 \(D_e=\operatorname{diag}(w_e)\)。`mode 1` 在 SwiGLU 得到激活后、转 BF16 和 MX FP8 量化之前，对每行乘路由权重。

$$
A'_e=D_e A_e,\qquad Z'_e=A'_e W_{2,e}.
$$

Combine 回填实际量化计算得到的 \(\widetilde Z'_e\)，记对应缓冲区为 \(C'_r\)。此时 Unpermute 只沿槽位求和，不再乘一次路由权重；共享专家仍单独相加。

$$
Y_r=\operatorname{BF16}\!\left(\sum_{k=0}^{K-1}C'_r[:,k,:]+S_r\right).
$$

忽略舍入与量化、且 GMM2 无偏置时，由矩阵乘法结合律可知：

$$
(D_e A_e)W_{2,e}=D_e(A_eW_{2,e}).
$$

因此两种模式在这个理想模型下等价。但实际 `mode 1` 会对加权后的激活重新量化，舍入点也不同，不能要求两种模式的结果逐位相等。权重也不能继续前移到 SwiGLU 之前，因为 SiLU 是非线性函数。

## 核对依据与适用范围

本文于 2026 年 12 月 8 日对照本地 `mega-moe-train-dsl-backword` 仓库（HEAD：`3e34825`）核对，主要依据如下。它描述该版本的前向计算路径，不代表所有同名算子或训练路径都使用相同的数据类型与参数。

| 依据 | 核对内容 |
| --- | --- |
| `cases/cases30.csv` 第 13 号用例 | \(H=5120\)、\(2I=4608\)、\(K=6\)，每 rank 一个共享专家 |
| `mega_moe_dsl/dispatch.py`、`combine.py` | 路由元数据与 \(tK+k\) 回写地址 |
| `mega_moe_dsl/activation.py`、`dev/reference.py` | 标准 SwiGLU、mode 1 权重位置、BF16 与 MX 量化 |
| `mega_moe_dsl/gmm.py`、`unpermute.py` | GMM 输出类型、六槽位顺序累加、共享分支最后相加 |

以上完成的是公式、维度、手算与源码静态核对，没有重新运行 NPU 数值验证。若启用容量截断、其他激活变体或不同的共享专家配置，需要相应调整公式与有效路由集合。
