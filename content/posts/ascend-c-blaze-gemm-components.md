---
title: "读懂 Blaze：从组件组装到 Matmul 执行流程"
date: 2026-10-13T00:00:00+08:00
draft: false
tags: ["Ascend C", "Blaze", "Matmul", "算子开发"]
categories: ["Ascend C 算子开发"]
summary: "从一个 GEMM 核函数的组装方式出发，梳理 ProblemShape、Policy、BlockMmad、Epilogue 与 Scheduler 的职责，再沿 mat_mul_basic 示例追踪 Host 分发、块调度和分层计算。"
showtoc: true
tocopen: true
---

阅读 Blaze 的矩阵乘代码时，最先看到的往往是一串 `using`：选择 Policy，确定 BlockMmad、Epilogue 和 Scheduler，再把它们交给 `GemmUniversal`。核入口很短，但它背后组织了任务切分、数据搬运、矩阵乘和结果写回。

Blaze（Basic Linear Algebra optimized Engine）是面向昇腾 NPU 的矩阵乘组件库。它通过分层抽象和模板特化复用不同计算路径，让算子开发者能够围绕已有组件组织实现。[Blaze 接口文档][overview]

本文整理自 BLAZE 学习笔记，保留原稿两张配图，并以官方 `ops-tensor` 仓库的固定提交 [`e830b319`][revision] 核对组件和示例。文中的清单覆盖原笔记关注的实现，不代表全部组件；示意代码用于理解结构，未在 NPU 上编译运行。

## 1. 从核入口看：一个 GEMM 怎样组装

先把组件之间的关系放在一起看。下面假设数据类型 `AT / BT / CT / BiasT`、布局 `LA / LB / LC / LBias` 已由模板参数确定，省略头文件、核函数签名和具体参数赋值：

```cpp
using ProblemShape = asc::te::shape<int64_t, int64_t, int64_t, int64_t>;
using Policy = Blaze::Gemm::MatmulMultiBlockBasic<>;

using BlockMmad = Blaze::Gemm::Block::BlockMmad<
    Policy, AT, LA, BT, LB, CT, LC, BiasT, LBias>;
using BlockEpilogue = Blaze::Gemm::Block::BlockEpilogueEmpty;
using BlockScheduler =
    Blaze::Gemm::Block::BlockSchedulerMatmulBasic<ProblemShape>;
using Kernel = Blaze::Gemm::Kernel::GemmUniversal<
    ProblemShape, BlockMmad, BlockEpilogue, BlockScheduler>;

typename Kernel::Params params{};
params.problemShape = ProblemShape{m, n, k, batch};
// 必须继续按当前特化的定义填写：
// params.mmadParams、params.epilogueParams、params.schParams。
// 这些参数包含地址、分块尺寸、缓冲配置和调度信息。

Kernel kernel;
kernel(params);
```

这段代码展示了**类型选择与组件组合**，还不是完整的算子工程。实际接入仍需准备 Tiling、Device 内存、输入布局、执行参数及 Kernel 启动流程。[Basic Matmul 示例源码][example]

模板在编译期实例化。Host 可以根据运行时的 dtype、转置与格式选项，分发到预先编译好的 Kernel 变体；Host 的运行时分发本身不会生成新的 C++ 模板实例。

| 组件 | 它回答的问题 |
| --- | --- |
| `ProblemShape` | 这次计算的 M、N、K 和 batch 是多少？ |
| `Policy` | 选择哪一类实现和编译期配置？ |
| `BlockMmad` | 一个输出块内部怎样搬运数据、沿 K 累加并输出？ |
| `BlockEpilogue` | 是否需要额外的缩放、反量化、激活或归约？ |
| `BlockScheduler` | 当前任务编号对应哪个块，块的实际尺寸是什么？ |
| `GemmUniversal` | 怎样把上述组件组织成完整的 Kernel 执行流程？ |

## 2. ProblemShape 与 Policy：描述问题，选择实现

### ProblemShape 表示逻辑计算规模

在本文的 Basic 示例中，四维 `ProblemShape` 按 `(M, N, K, Batch)` 组织，单个矩阵乘对应 `{m, n, k, 1}`。它可以按 tuple 风格访问各维度，但不必把它等同于 `std::tuple`。

问题规模与数据布局需要分开理解。相同的 M、N、K，可以配合不同的转置、ND／NZ 存储方式；`ProblemShape` 本身并没有表达所有物理排布信息。相关背景可参考 [aclTensor 的 Shape、Stride 与 ND / NZ](/posts/ascend-c-acltensor-shape-layout/)。

### Policy 是编译期配置，不是执行循环

Policy 通常把 `ScheduleType` 和若干静态配置打包到一个类型里。例如，`MatmulMultiBlockBasic<>` 默认选择 `KernelMmadMultiBlockBasic`，并携带全载模式、融合类型、非连续场景及输出模式等配置。[dispatch_policy.h][policy]

`ScheduleType` 是选择实现的标签；它与负责计算块坐标的 `BlockScheduler` 有不同职责。多个 Policy 可以共享一个标签，再由具体 Policy 类型或静态参数区分 BlockMmad 特化与执行分支。

下面保留原笔记的策略分类，压缩掉容易随版本变化的完整模板参数列表。选型时仍需同时检查配套 Kernel、BlockMmad、布局和目标硬件支持。

### 非量化基本策略

| Policy | 主要关注点 |
| --- | --- |
| `MatmulMultiBlockBasic` | 基础多块矩阵乘；具体配置可区分全载、非连续和输出模式。 |
| `MatmulMultiBlockBasicSplitK` | 带单核 K 切分配置的 Basic 路径，不能仅凭名称推断跨核归约方式。 |
| `MatmulMultiBlockAFullLoad` | A 全载相关实现。 |
| `MatmulMultiBlockBFullLoad` | B 全载相关实现及输出路径配置。 |
| `MatmulMultiBlockFixpipeOpti` | Fixpipe 优化的输出路径；默认 `ON_THE_FLY` 可直接写 GM，并非所有配置都经 UB。 |
| `MatmulMultiBlockWithStreamK` | Stream-K 调度，与块映射、部分结果存储及归约配套使用。 |
| `MatmulMultiBlockWithStreamKSplitK` | Stream-K 路径中进一步携带单核 K 切分配置。 |

“全载”需要结合该实现的数据复用范围和容量约束理解，不能直接理解成任何尺寸的整张矩阵都能放入 L1。

### 广播与特殊计算策略

| Policy | 主要关注点 |
| --- | --- |
| `MatmulIterBatchBroadcast` | 迭代批量矩阵乘，处理 A／B 的 batch 广播。 |
| `MatmulEmuSplitWeightPolicy` | 使用拆分权重与多次 BF16 计算组织 FP32 模拟路径；不能据此承诺与原生 FP32 逐位一致。 |

### 带 Scale 的量化策略

| Policy | 主要关注点 |
| --- | --- |
| `MatmulWithScaleFixpipeQuant` | 通过 Fixpipe 处理带 Scale 的量化输出路径；可配合不同 ScheduleType。 |
| `MatmulWithScaleMix` | 带 Scale 的 AIC／AIV 混合计算路径，需查看相应布局与后处理约束。 |

这里没有把输入精度统一写成“INT8／FP8 全支持”：真正支持的类型组合取决于具体特化、接口和硬件，Policy 名称本身不足以给出完整能力矩阵。

### MX 与权重量化策略

| Policy | 主要关注点 |
| --- | --- |
| `MatmulWithScaleMx` | 带 MX Scale 的矩阵乘，以及输出与布局相关配置。 |
| `MatmulWithScaleMxL0CPingpong` | MX 矩阵乘中的 L0C 乒乓实现；默认标签可与上一项相同，但 Policy 类型不同。 |
| `MatmulWithWeightQuantMx` | 包含权重预处理的 MX 矩阵乘路径。 |
| `GroupedMatmulWithWeightQuantMx` | 分组 MX 权重量化矩阵乘。 |
| `GroupedMatmulWithScaleMx` | 带 MX Scale 的分组矩阵乘。 |

这些名字首先是定位源码的入口。选中一个 Policy 后，还要继续确认 Scale 的粒度、存储类型、权重预处理方式和输出格式，而不是只看“量化”二字就组合组件。

## 3. BlockMmad：找到真正执行计算的特化

`BlockMmad` 的主模板声明了 Policy、输入输出类型、布局及 Bias 类型等参数，但主模板本身没有默认计算实现。未匹配到支持的特化时，会通过依赖模板参数的 `static_assert` 报错。[block_mmad.h][mmad-base]

因此，阅读矩阵乘代码时要继续进入 `block_mmad_matmul_basic.h`、Stream-K 或量化等对应实现。只看到主模板，并不代表框架缺少计算代码；它是在要求调用方使用受支持的组合。

以 Basic 路径为例，BlockMmad 管理一个输出块内部的分层计算：

```text
沿 K 按 kL1 分段
  → A / B 从 GM 搬到 L1
  → 在 L1 段内按 baseK 继续迭代
  → 从 L1 搬到 L0A / L0B，进行 Mmad
  → 在 L0C 中累加
  → 完成该输出块的 K 方向计算后写回 GM
```

缓冲数量、Bias 初始化和事件同步属于具体实现的职责。开发者可以复用这些实现，但仍需要给出满足容量、对齐和尾块约束的参数。[Basic BlockMmad 源码][mmad-basic]

## 4. BlockEpilogue：后处理与输出路径配套

Epilogue 用于组织矩阵乘之后的处理，但“之后”不代表它在所有 Kernel 中都有完全相同的调用形式。Empty、Fixpipe、量化与 Stream-K 的执行位置和数据来源都有差别。[Epilogue 源码目录][epilogue]

| 组件 | 功能与阅读重点 |
| --- | --- |
| `BlockEpilogueEmpty` | 空后处理。本例的输出由 BlockMmad 写回，Empty 不等于“结果没有写出”。 |
| `BlockEpilogueFixpipe` | 消费上游 Fixpipe 写入 UB 的结果，按策略处理后写回 GM；实现包含特定条件下的 ReLU 路径。 |
| `BlockEpilogueDequant` | 按具体量化模式处理 Scale、Bias 等反量化步骤。 |
| `BlockEpilogueMulsAdd` | 合并高、低两路结果：`out = high + scale × low`，默认 scale 为 `1/256`。 |
| `BlockEpilogueFmmWithScaleAdd` | 组织 `α × acc + β × x3` 形式的融合输出。 |
| `BlockEpiloguePerTokenScale` | 对 Fixpipe 结果应用 per-token scale，并可加入非对称量化的 row-sum／offset 修正。 |
| `BlockEpilogueMatmulStreamK` | 汇总 Stream-K 的 workspace 部分结果，再完成输出处理。 |
| `BlockEpilogueQbmmPertensorStreamK` | Per-tensor 量化场景中的 Stream-K 后处理。 |
| `BlockEpilogueGeluMxQuant` | GELU 与 MX 量化融合，具体算法及 dtype 由配置决定。 |
| `BlockEpilogueGeluTanhMxQuant` | 基于 GELU Tanh 路径的 MX 量化输出。 |
| `BlockEpilogueSwigluMxQuant` | SwiGLU 激活与逐组 MXFP8 量化；具体激活模式由配置决定。 |
| `BlockEpilogueFlatQuant` | 将 BF16 中间结果按每组 32 个元素做 MX FP4 量化，输出 packed FP4 E2M1 与 E8M0 scale。 |
| `BlockEpilogueBlockAttnResPrepare` | V 的平方和归约、RMS 归一化及 Softmax 准备；完整的 Attention 输出还依赖配套 Kernel。 |

对反量化而言，Scale 是 per-tensor、per-token、per-channel 还是分组 Scale，会影响广播与计算过程。因此不能用一个未注明条件的公式覆盖所有 `BlockEpilogueDequant` 分支。

组件存在，并不意味着它能直接替换当前 Kernel 的 Epilogue。更换后处理时，应一起检查 Kernel 是否会调用它、BlockMmad 输出到哪里、workspace 和 AIC／AIV 同步是否配套。

## 5. BlockScheduler：把任务编号映射到实际数据块

调度器要回答两个直接的问题：**当前任务从哪里开始，实际处理多大的一块数据。** Kernel 据此切出 A、B、Bias 与 C 的子张量，再交给 BlockMmad。

[![原笔记中的 Blaze 调度器文件列表](/images/ascend-c/blaze-scheduler-files.png)](/images/ascend-c/blaze-scheduler-files.png)

上图保留原笔记中的文件列表，下面使用便于阅读的简称归纳这些实现。该目录还会继续增加其他调度器，不能将截图视为完整 API 清单。[Block 源码目录][block-directory]

| Scheduler 简称 | 任务组织与尾部处理 |
| --- | --- |
| `MatmulBasic` | 按 M、N、batch 定位输出块，结合滑窗重排；在相应配置下进一步切分尾块，Kernel 以跨核步进遍历任务。 |
| `MatmulStreamK` | 区分常规块和需要拆分 K 的工作，配合 workspace 部分结果与后处理归约。 |
| `MatmulSwatWithTailSplit` | 围绕 M、N 输出块进行滑窗映射和尾块切分，约束来自其具体对齐逻辑。 |
| `GmmSwatWithTailSplit` | 处理 group 内的块映射、尾块和跨组任务区间，并解析相应组偏移。 |
| `GmmNoQuant` | 为非量化分组矩阵乘组织跨组区间和 M／N 尾切分；singleX／Weight／Y 区分单 Tensor 连续存储与多 Tensor 索引。 |
| `IterBatchBroadcast` | 按广播边界组织 batch 分组，尾组使用剩余 batch 数；不保证各组天然均衡。 |
| `QuantBatchMatmulV3` | 在每个 batch 内调度 M×N 输出块，结合滑窗、尾块更新及跨 batch 的轮次衔接。 |

这里要区分**末端尺寸不足的矩阵块**与**最后一轮没有填满全部核的任务**。二者都可能涉及尾部处理，但来源不同。`GetBlockShape()` 与 `GetBlockCoord()` 的具体映射，需要结合 Tiling 参数一起读。

## 6. GemmUniversal：选择特化，串起各组件

`GemmUniversal` 接收 `ProblemShape`、`BlockMmad`、`BlockEpilogue` 和 `BlockScheduler`。与 BlockMmad 一样，它的主模板也没有默认计算流程；真正的行为由符合条件的特化提供。[kernel_universal.h][kernel-base]

例如，Basic Kernel 特化根据 `BlockMmad::DispatchPolicy::ScheduleType` 匹配 `KernelMmadMultiBlockBasic`，再组织初始化、调度器构造、GM Tensor 创建和输出块循环。[kernel_matmul_basic.h][kernel-basic]

这也是排查模板错误的一条实用顺序：先看 Policy 的标签与静态配置，再看 BlockMmad 是否匹配，最后检查 Kernel 特化及其配套 Epilogue、Scheduler。主模板报错通常意味着组合没有实现，或所需特化没有正确引入。

## 7. 沿 mat_mul_basic 追踪一次完整执行

原笔记用下图串起了 Host 和 Device 的调用关系。图中展示的是 Basic 示例的一组具体配置，包括 L1 双缓冲和 `L0C_DB = 1`；这些参数不代表所有 Blaze 实现。

[![mat_mul_basic 的 Host 分发、Device 块调度与 BlockMmad 内部执行流程原图](/images/ascend-c/blaze-matmul-basic-flow.png)](/images/ascend-c/blaze-matmul-basic-flow.png)

[打开完整流程图](/images/ascend-c/blaze-matmul-basic-flow.png)

### Host：准备参数、布局与待启动的变体

示例先解析 M、K、N、dtype、转置、Bias 等参数，再读取核数并初始化设备与 stream。`GetTilingConfig()` 选择基础配置，`ComputeTiling()` 进一步设置分块与尾块参数。

随后，Host 读取输入，在 Weight NZ 场景下进行必要的存储重排，分配 Device buffer 并拷贝数据。`DISPATCH` 和 `LaunchKernel` 根据 dtype、转置与 NZ 选项，选择匹配的类型和布局组合，最后异步启动 Kernel。[mat_mul_basic.cpp][example]

这里有两种选择：**dtype／Layout 选择编译好的模板变体，M／N／K 与 Tiling 字段则作为运行时参数传入。** Layout 类型描述必须与内存中的实际排布一致，换一个 Layout 名称不会自动替 Host 重排数据。

### Kernel：初始化后遍历输出块

本例的核入口指定 AIC-only 任务类型并初始化 SoC 状态，然后填充 `Kernel::Params`。这些参数分别携带问题规模、BlockMmad 参数、空 Epilogue 参数和 Scheduler 参数。

进入 `GemmUniversal::operator()` 后，Basic 实现初始化状态、构造调度器，让不参与本次任务的核退出，然后创建并初始化 BlockMmad，进入 `MatmulProcess()`。

输出块循环以当前核编号为起点，每轮按启动核数步进。每个任务先获取块的坐标和形状，再从全局 Tensor 切出相应子张量，调用 BlockMmad 完成这一块计算。块映射和数据计算由此衔接起来。

### BlockMmad：完成单个输出块的 K 方向累加

一个输出块不一定由一次 Mmad 完成。外层按 `kL1` 遍历 K，完成 GM→L1；内层按 `baseK` 继续迭代，完成 L1→L0A／L0B 和矩阵乘，并将部分结果累加到 L0C。

本例在起始阶段处理可选 Bias，避免每个 K 分段都重复叠加。完成输出块的 K 方向计算后，BlockMmad 通过输出路径将结果写回 GM；所以搭配 `BlockEpilogueEmpty` 仍然可以得到完整输出。

这些分层块的含义，可以接着对照 [Matmul 分层计算：GM、L1 与 L0 搬运](/posts/ascend-c-matmul-memory-hierarchy/)。

### Host：等待完成，再读取结果

Host 提交 Kernel 后，通过 `aclrtSynchronizeStream(stream)` 等待执行完成，再进行 Device→Host 拷贝、结果保存和资源释放。异步启动返回，只表示提交步骤完成，不能直接作为计算完成的判断。

### 示例的支持范围

所核对版本的 `mat_mul_basic` README 标明支持 `dav-3510 / Ascend950`，输入类型为 FP16、BF16、FP32；Weight NZ 场景仅支持 FP16／BF16。HF32 是该示例为 FP32 路径提供的计算选项，不是独立的输入存储类型。[示例说明][example-readme]

示例把 batch 固定为 1，可选 Bias 的长度为 N。它用于展示一条具体的 Basic 计算路径，不能直接据此判断整个库的 batch、融合或硬件支持范围。

本文走读的是 Kernel 直接启动示例，没有经过 ACLNN 的两阶段入口。若要接入 ACLNN，还需要所属工程提供对应的 Host 注册、打包与调用接口，可参考 [Ascend C 算子开发与 ACLNN 分层接入](/posts/ascend-c-aclnn-call/)。

## 8. 把组件组合变成可运行算子

阅读或修改一个 Blaze 实现时，可以沿以下顺序检查：

1. 明确计算语义：普通矩阵乘、批量广播、分组计算，还是带量化与融合后处理。
2. 确定 dtype、实际存储布局和目标硬件，再寻找已有的成套组件。
3. 核对 Policy、BlockMmad、Kernel 和 Epilogue 的匹配条件。
4. 准备 Tiling 与 Params，检查分块容量、尾部尺寸、地址及 workspace。
5. 接通 Host 启动或工程接口，并验证结果、边界形状和异步资源生命周期。

Blaze 把许多重复的搬运、计算与调度逻辑沉淀在组件中。理解这些组件怎样共享参数、怎样交接数据，才能知道哪些实现可以直接复用，哪些需求需要扩展新的特化。

## 源码入口

以下链接固定到本文核对的提交，便于对照文中的类型、字段和执行流程：

- [Blaze 总览][overview]与 [Policy 定义][policy]。
- [BlockMmad 主模板][mmad-base]与 [Basic BlockMmad][mmad-basic]。
- [Block / Scheduler 目录][block-directory]与 [Epilogue 目录][epilogue]。
- [GemmUniversal 主模板][kernel-base]与 [Basic Kernel 特化][kernel-basic]。
- [mat_mul_basic 源码][example]与[示例说明][example-readme]。

[revision]: https://gitcode.com/cann/ops-tensor/commit/e830b319b34f8d739241b189fb2c3fa075c4b1c9
[overview]: https://gitcode.com/cann/ops-tensor/blob/e830b319b34f8d739241b189fb2c3fa075c4b1c9/docs/API/README.md
[policy]: https://gitcode.com/cann/ops-tensor/blob/e830b319b34f8d739241b189fb2c3fa075c4b1c9/include/blaze/gemm/policy/dispatch_policy.h
[mmad-base]: https://gitcode.com/cann/ops-tensor/blob/e830b319b34f8d739241b189fb2c3fa075c4b1c9/include/blaze/gemm/block/block_mmad.h
[mmad-basic]: https://gitcode.com/cann/ops-tensor/blob/e830b319b34f8d739241b189fb2c3fa075c4b1c9/include/blaze/gemm/block/block_mmad_matmul_basic.h
[epilogue]: https://gitcode.com/cann/ops-tensor/tree/e830b319b34f8d739241b189fb2c3fa075c4b1c9/include/blaze/epilogue/block
[block-directory]: https://gitcode.com/cann/ops-tensor/tree/e830b319b34f8d739241b189fb2c3fa075c4b1c9/include/blaze/gemm/block
[kernel-base]: https://gitcode.com/cann/ops-tensor/blob/e830b319b34f8d739241b189fb2c3fa075c4b1c9/include/blaze/gemm/kernel/kernel_universal.h
[kernel-basic]: https://gitcode.com/cann/ops-tensor/blob/e830b319b34f8d739241b189fb2c3fa075c4b1c9/include/blaze/gemm/kernel/kernel_matmul_basic.h
[example]: https://gitcode.com/cann/ops-tensor/blob/e830b319b34f8d739241b189fb2c3fa075c4b1c9/examples/mat_mul/mat_mul_basic/mat_mul_basic.cpp
[example-readme]: https://gitcode.com/cann/ops-tensor/blob/e830b319b34f8d739241b189fb2c3fa075c4b1c9/examples/mat_mul/mat_mul_basic/README.md
