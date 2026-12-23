# verl 发布管理、版本支持与历史趋势：GPU 与昇腾 NPU 对比

> 对应报告：主报告 [3.1 版本支持与依赖兼容矩阵](../verl-npu-gpu-gap-report.md#31-版本支持与依赖兼容矩阵)、[3.3 发布管理](../verl-npu-gpu-gap-report.md#33-发布管理)、[4 历史趋势](../verl-npu-gpu-gap-report.md#4-历史趋势)

调研日期：2026-12-22。主仓：`verl-project/verl`（原 `volcengine/verl`），本地克隆 `repos/verl-upstream`，main HEAD `45a81b6e`。

标注约定：**[已核实]** 表示有仓库文件、tag 或公开 API 结果直接支持；**[推断]** 表示由间接证据得出；**[未核实]** 表示本次没有拿到证据。

## 目录

- [0. 口径与方法](#0-口径与方法)
- [1. 发布节奏与 release notes 统计](#1-发布节奏与-release-notes-统计)
- [2. Release notes 中"只提 GPU、未提 NPU"的条目](#2-release-notes-中只提-gpu未提-npu的条目)
  - [2.1 已核实：NPU 在该 tag 上支持，但 release notes 没有提到](#21-已核实npu-在该-tag-上支持但-release-notes-没有提到)
  - [2.2 疑似：NPU 很可能支持或部分支持，但没有拿到直接证据](#22-疑似npu-很可能支持或部分支持但没有拿到直接证据)
  - [2.3 NPU 不支持或没有证据：属于能力差距，不只是表述问题](#23-npu-不支持或没有证据属于能力差距不只是表述问题)
- [3. 各 tag 的结构指标](#3-各-tag-的结构指标)
- [4. 各版本依赖版本表](#4-各版本依赖版本表)
- [5. 发布管理对比](#5-发布管理对比)
  - [5.1 Docker 镜像随版本的发布](#51-docker-镜像随版本的发布)
  - [5.2 PyPI 包](#52-pypi-包)
  - [5.3 verl-wheelhouse](#53-verl-wheelhouse)
  - [5.4 版本分支与补丁流程](#54-版本分支与补丁流程)
  - [5.5 Recipe 仓库的版本管理](#55-recipe-仓库的版本管理)
- [6. 演进过程](#6-演进过程)
- [7. 趋势判断](#7-趋势判断)
- [8. 差距清单（按影响程度排序）](#8-差距清单按影响程度排序)
- [9. 未能核实的点](#9-未能核实的点)

## 0. 口径与方法

- Release 数据来自 GitHub REST `repos/verl-project/verl/releases`，共 17 个 release，本次分析 v0.4.0 到 v0.10.0 的 11 个。
- Release notes 按行统计，去重规则是同一 PR 链接只算一次（v0.6.0 的正文里 "What's Changed" 整段重复了一遍，不去重会翻倍）。类别用正则匹配，一行可以同时属于多个类别。
- "What's Changed" 是 GitHub 按 PR 标题自动生成的，NPU 占比反映的是 PR 标题写法；人工撰写的 Highlights 部分单独统计为"编辑部分"。
- "NPU 相关提交"指提交标题匹配 `npu|ascend|910[a-c]|cann|hccl|mindspeed|torch[-_ ]npu|vllm[-_]ascend|昇腾|a2|a3` 的提交，属于标题层面的近似统计。
- 镜像标签来自 quay.io 与 Docker Hub 的公开 API，抓取时间为 2026-12-22。
- 本次共用 14 次 REST 调用，没有使用 GraphQL。

## 1. 发布节奏与 release notes 统计

11 个 release 跨度约 18 个月，其中 7 个小版本、4 个补丁版本（v0.4.1、v0.6.1、v0.7.1、v0.9.1）。所有 release 都没有附带任何二进制资产（`assets=0`）。

| 版本 | 发布日期 | 距上一版天数 | 条目总数 | 提到 NPU 的行 | NPU 占比 | 编辑部分行数（其中 NPU） | 点名 NVIDIA 型号 | NVIDIA 专属组件 | NCCL/CUDA | FP8 类 | 其他加速器 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| v0.4.0 | 2025-06-06 | - | 47 | 0 | 0% | 47（0） | 1 | 0 | 0 | 0 | 0 |
| v0.4.1 | 2025-06-27 | 21 | 108 | 3 | 2.8% | 28（0） | 1 | 2 | 2 | 0 | 1 |
| v0.5.0 | 2025-07-23 | 26 | 139 | 3 | 2.2% | 该版正文不分段（3） | 0 | 2 | 1 | 0 | 1 |
| v0.6.0 | 2025-10-15 | 84 | 409 | 33 | 8.1% | 26（0） | 2 | 2 | 2 | 0 | 2 |
| v0.6.1 | 2025-11-14 | 30 | 139 | 13 | 9.4% | 13（0） | 0 | 0 | 1 | 0 | 2 |
| v0.7.0 | 2026-01-05 | 52 | 295 | 42 | 14.2% | 30（0） | 0 | 2 | 0 | 6 | 0 |
| v0.7.1 | 2026-03-16 | 70 | 345 | 53 | 15.4% | 18（2） | 0 | 21 | 4 | 8 | 0 |
| v0.8.0 | 2026-06-01 | 77 | 406 | 86 | 21.2% | 39（2） | 1 | 23 | 6 | 9 | 4 |
| v0.9.0 | 2026-08-14 | 74 | 350 | 74 | 21.1% | 52（2） | 2 | 7 | 10 | 9 | 12 |
| v0.9.1 | 2026-09-20 | 37 | 196 | 46 | 23.5% | 51（8） | 2 | 5 | 8 | 4 | 6 |
| v0.10.0 | 2026-12-03 | 74 | 325 | 96 | 29.5% | 47（6） | 13 | 16 | 7 | 21 | 32 |

类别说明："点名 NVIDIA 型号"匹配 H100、H200、B200、GB200、B300、GB300、A800、A100、L20、L40S、Blackwell 等；"NVIDIA 专属组件"匹配 TRT-LLM、NVFP4、NVLink、DeepEP、Nsight、ModelOpt、torchao、flash-attn、DeepGEMM 等；"其他加速器"匹配 TPU、ROCm、AMD、XPU、Cambricon 等。

要点：

- NPU 在 release notes 中的可见度持续上升：从 v0.4.0 的 0 行，到 v0.10.0 的 96 行（占比 29.5%）。[已核实]
- v0.4.0 到 v0.7.0 的人工 Highlights 部分没有一行提到 NPU，尽管这几个版本合入了大量 NPU 功能（见第 2 节）。NPU 首次进入 Highlights 是 v0.7.1，此后 v0.9.1 有 8 行、v0.10.0 有 6 行。[已核实]
- release notes 中没有固定的 NPU 小节，小节名称每个版本都变：v0.8.0 是 `Hardware / NPU`，v0.9.0 归入 `Hardware support`，v0.9.1 归入 `Environment & Hardware`，v0.10.0 归入 `Multi-Accelerator Support & Observability`。[已核实]
- v0.9.0 起，NPU 与 TPU、AMD ROCm 并列出现在同一个硬件小节；v0.10.0 增加了 Intel XPU，NPU 有单独的 `Huawei Ascend NPU` 段落。[已核实]
- 在全部 NPU 相关行中，没有看到任何 NPU 上的性能数字；性能数据一律标注 H100、GB200、B300、A800 等 NVIDIA 硬件。[已核实，基于逐行浏览]

## 2. Release notes 中"只提 GPU、未提 NPU"的条目

### 2.1 已核实：NPU 在该 tag 上支持，但 release notes 没有提到

| 版本 | 条目 | NPU 支持证据（该 tag） |
|---|---|---|
| v0.4.0 | 整篇 release notes，包括 `Deployment and hardware` 一节只有一句 "Enhancements to non-nvidia GPUs" | tag 内已有 `.github/workflows/e2e_ascend.yml`（2025-03-04 由 #465 加入）、`requirements-npu.txt`（#332，2025-05-23）、`docs/ascend_tutorial/ascend_quick_start.rst`（#1685，2025-05-26）和 4 个带 npu 的测试文件；README 中 Ascend/NPU 出现 0 次 |
| v0.6.0 | Highlights 的 `Recipe`、`Newly Supported Models`、`Algorithm` 小节只列 GPU 侧内容 | 同一版本的 What's Changed 有 33 行 NPU 条目，例如 #3000（NPU 上的 retool sft）、#3189（Qwen3 30B MoE NPU recipe）、#2836（Qwen3-8B/14B DAPO on ASCEND NPU）、#2924（one step off async RL on Ascend NPU） |
| v0.7.0 | Highlights 提到 Megatron-Bridge、LoRA/PEFT、多模态等，没有 NPU | 同版本 What's Changed 有 42 行 NPU 条目，例如 #3427（DeepSeek-R1-Zero on Ascend NPU）、#4186（Qwen3-VL NPU patch）、#4686（one_step_off_policy on Ascend NPU）、#4610（Ascend 上的 FSDP 与 Megatron profiling 教程） |
| v0.8.0 | "Up to 2x speedup in multimodal training with 128 GPUs"（TransferQueue 博客） | v0.8.0 的 `requirements-npu.txt` 含 `TransferQueue==0.1.7`；`tests/special_npu/run_qwen2_5_vl_3b_npu.sh` 等多模态 NPU 脚本已在 tag 内 |
| v0.9.0 | VeOmni 的 `pad_to_length` 分桶优化（#7272），文中只提 torch.compile、Triton、DeepGEMM | #7272 改动的是 VeOmni 通用配置与代码（`verl/trainer/config/engine/veomni.yaml` 等），tag 内有 `.github/workflows/e2e_ppo_trainer_veomni_vllm_ascend.yml` 和 VeOmni 的 Ascend 文档（#6657） |

### 2.2 疑似：NPU 很可能支持或部分支持，但没有拿到直接证据

| 版本 | 条目 | 说明 |
|---|---|---|
| v0.6.0 | 内存快照与可视化，用于调试 GPU 内存泄漏（#3099） | v0.8.0 才有"NPU 上打开历史记录不兼容"的修复（#6216），v0.9.1 才有"自动 CUDA/NPU OOM 快照"（#7770），推测 v0.6.0 时只适用于 CUDA |
| v0.7.1 | "Separate model runner from training process and refit weights by cuda ipc"（#4280） | 同版本 #4783 修复了"verl serve mode + vllm-ascend + dp + ep + tp"的精度问题，说明 serve 模式可在 NPU 运行；但权重传输机制不是 CUDA IPC，NPU 上 IPC 传输到 v0.9.1 才在 A5 上默认启用（#7728） |
| v0.9.0 | 全异步动态资源调度（#6556） | tag 内有 `e2e_fully_async_policy_ascend.yml`，但该调度策略在 NPU 上是否生效未核实 |
| v0.9.1 | separate_async 把空闲训练 GPU 借给生成（#7373） | 改动在通用 trainer 代码中，同版本新增了 NPU 的 v1 separate async 指南（#7872）；未核实该特性在 NPU 的运行情况 |
| v0.9.1 | Liger Kernel v0.8.2 替代实验性融合输出头，性能数据来自"four H100 seeds" | NPU 对 Liger-Kernel 的支持在 v0.8.0 已合入（#6244），但 v0.9.1 和 v0.10.0 的 Ascend Dockerfile 中没有任何一个安装 liger，默认镜像不具备该路径 |
| v0.10.0 | On-Policy Distillation 的多项增强（#7855、#8458 等） | `verl-ascend-recipe/opd` 有昇腾 OPD 配方，但其 `REQUIRED_VERL.txt` 固定在 `release/v0.8.0` 加兼容补丁；v0.10.0 新增的特性在 NPU 上是否可用未核实，Ascend 文档中也没有检索到 distillation 或 OPD |

### 2.3 NPU 不支持或没有证据：属于能力差距，不只是表述问题

- **v0.7.0**：Megatron 实验性 FP8 训练、vLLM 和 SGLang 的 blockwise FP8 rollout、torchao 在线量化。NPU 侧到 v0.8.0 才有 Ascend 950 上的 MXFP8 rollout（#5756）。
- **v0.7.1**：TRT-LLM rollout 后端、NVFP4 QAT、`NCCL_CUMEM_ENABLE` 相关修复。
- **v0.8.0**：ModelOpt 的 NVFP4（W4A16）QAT、GB200 镜像、ARM 镜像中的 DeepEP。
- **v0.9.0**：`delta_sharded` 检查点引擎（NPU 的 delta 权重同步到 v0.10.0 才合入，#8718）；DeepSeek-V4 的 FP8/MXFP4 权重传输。
- **v0.9.1**：TorchTitan 引擎的 `delta_sharded`、NCCL 引擎的 `multi_sender`（依赖 NVLink）。
- **v0.10.0**：Blackwell 上的原生 NVFP4 与 MXFP4、DeepSeek-V4-Pro（约 1.6T）的 H100 与 GB200 配置、`sharded_nixl` 检查点引擎；vLLM 0.34.0 的原生 reload 流程（#8780）在发布时 NPU 还停留在 vLLM-Ascend 0.30.0。

这一节的"不支持"判断依据是 release notes 中没有 NPU 条目，以及这些组件本身是 NVIDIA 专属（TRT-LLM、NVFP4、DeepEP）。除 OPD 和 Liger 外，没有逐项阅读代码确认，属 [推断]。

## 3. 各 tag 的结构指标

| tag | 工作流总数 | Ascend/NPU 工作流 | 其中与 GPU 工作流成对 | `docker/ascend` 的 Dockerfile | 文件名含 npu 的测试 | Ascend 文档页 | 相邻 tag 间提交数（NPU 相关，占比） |
|---|---|---|---|---|---|---|---|
| v0.4.0 | 26 | 1 | 0 | 0 | 4 | 1 | 445（10，2.2%） |
| v0.4.1 | 23 | 1 | 0 | 0 | 3 | 1 | 132（5，3.8%） |
| v0.5.0 | 26 | 1 | 0 | 0 | 4 | 3 | 179（7，3.9%） |
| v0.6.0 | 30 | 1 | 0 | 0 | 6 | 4 | 393（37，9.4%） |
| v0.6.1 | 35 | 4 | 0 | 2 | 6 | 5 | 129（14，10.9%） |
| v0.7.0 | 35 | 3 | 0 | 4 | 8 | 6 | 265（44，16.6%） |
| v0.7.1 | 36 | 10 | 5 | 8 | 13 | 14 | 337（56，16.6%） |
| v0.8.0 | 49 | 21 | 12 | 16 | 16 | 22 | 367（85，23.2%） |
| v0.9.0 | 50 | 20 | 12 | 18 | 24 | 27 | 298（74，24.8%） |
| v0.9.1 | 48 | 20 | 11 | 19 | 25 | 29（中文 25，英文 3） | 146（39，26.7%） |
| v0.10.0 | 51 | 22 | 12 | 27 | 29 | 53（中文 25，英文 26） | 284（90，31.7%） |
| main（2026-12-22） | 62 | - | - | 36 | - | 53 | v0.10.0 之后 104（44，42.3%） |

要点：

- "成对"指形如 `model.yml` 与 `model_ascend.yml` 的工作流。成对数量从 v0.4.0 到 v0.6.1 的 0，增长到 v0.8.0 起的 11 到 12 个。
- Ascend 文档的英文版在 v0.10.0 才补齐（#8282），v0.9.1 时英文只有 3 页。
- 各版本都有只存在于 Ascend 侧的工作流（镜像构建、`e2e_ascend.yml`、`nightly_ascend.yml`、`npu_unit_tests.yml`）。GPU 与 Ascend 工作流的逐对比较由 PR 流水线调研负责。

## 4. 各版本依赖版本表

GPU 侧取自各 tag 的 Dockerfile 与 `uv.lock`（v0.9.1 起才有）；NPU 侧取自该 tag 上 CANN 版本最新的 Ascend Dockerfile，没有镜像的早期版本取自 Ascend 安装文档。"差"按次版本号相减。

| 版本 | GPU：vLLM / torch / transformers / Megatron / SGLang | NPU：vLLM（等于 vllm-ascend）/ torch / transformers / Megatron / CANN / Python | vLLM 差 | torch 差 |
|---|---|---|---|---|
| v0.4.0 | 0.8.5.post1 / 2.6.0 / 未提取 / core_v0.12.1 / 0.4.6.post5 | 无镜像；文档为 vLLM 0.7.3 / 2.5.1 / >=4.52.0 / 无 / 8.1.RC1 / 3.10 | 1 | 0（2.6 对 2.5） |
| v0.5.0 | 0.8.5.post1 / 2.6.0 / 未提取 / core_v0.12.2 / 0.4.6.post5 | 无镜像；文档为 0.7.3 + vllm-ascend v0.7.3.post1 / 2.5.1 / 4.52.4 / 无 / 8.1.RC1 / 3.10 | 1 | 0（2.6 对 2.5） |
| v0.6.0 | 0.10.0 到 0.11 / 2.8.0 / 4.55.4 / core_v0.13.0 / 0.5.2 | 无镜像；文档为 0.7.3 + vllm-ascend v0.7.3.post1，CI 另有 vllm-ascend v0.9.1 / 2.5.1 / 4.52.4 / MindSpeed 0.12.1 / 8.1.RC1 / 3.10 | 约 3 | 3 |
| v0.6.1 | 0.11.0 / 未提取 / 未提取 / core_v0.14.0 / 0.5.5 | CANN 8.2.RC1：vllm-ascend v0.9.1 / 2.5.1 / 未提取 / core_v0.12.1 / 8.2.RC1 / 3.11 | 2 | 未计算 |
| v0.7.0 | 0.12.0 / 2.9.0 / 未提取 / 未提取 / 0.5.6.post2 | CANN 8.3.RC1：0.11.0 / 2.7.1 / 未提取 / core_v0.12.1 / 8.3.RC1 / 3.11 | 1 | 2 |
| v0.7.1 | 0.17.0 / 2.10.0 / 未提取 / 未提取 / 0.5.9 | CANN 8.5.0：0.13.0 / 2.8.0 / 4.57.6 / core_v0.12.1 / 8.5.0 / 3.11 | 4 | 2 |
| v0.8.0 | 0.20.2 / 2.11.0 / 5.3.0 / core_v0.16.1 / 0.5.12 | CANN 9.0.0：0.18.0 / 2.9.0 / 5.3.0 / core_v0.12.1（Qwen3.5 镜像为 core_r0.16.0）/ 9.0.0 / 3.11 | 2 | 2 |
| v0.9.0 | 0.24.0 / 2.11.0 / 5.3.0 / core_v0.18.0 / 0.5.12 | CANN 9.1.0：0.23.0 / 2.10.0 / 未提取 / core_r0.16.0 / 9.1.0 / 3.12 | 1 | 1 |
| v0.9.1 | 0.24.0 / 2.11.0 / 5.9.0 / megatron-core 0.18.0 / 0.5.12 | CANN 9.1.0：0.23.0 / 2.10.0 / 5.10.4 / core_v0.18.0 / 9.1.0 / 3.12；新增 950（A5）镜像 | 1 | 1 |
| v0.10.0 | 0.34.0 / 2.13.0 / 5.18.0 / megatron-core 0.19.2 / 0.5.20 | CANN 9.2.1：0.30.0 / 2.10.0（torch_npu 2.10.0.post7）/ 5.14.1 / core_v0.18.2 / 9.2.1 / 3.12 | 4 | 3 |
| main（2026-12-22） | 0.35.0 / 2.14.x / 5.24.1 / megatron-core 0.19.2 / 1.0.0 | CANN 9.3.0：0.34.0 / 2.13.0（torch_npu 2.13.0.post1）/ 5.19.0 / core_v0.18.2 / 9.3.0 / 3.12 | 1 | 1 |

证据位置：

- GPU：v0.4.0 到 v0.5.0 的 `docker/Dockerfile.vllm.sglang.megatron.deepseek`；v0.6.0 的 `docker/verl0.6-cu128-torch2.8.0-fa2.7.4/Dockerfile.base`；v0.6.1 起的 `docker/Dockerfile.stable.vllm`、`docker/Dockerfile.stable.sglang`；v0.9.1 起的 `uv.lock`。
- NPU：各 tag 的 `docker/ascend/Dockerfile.ascend_*`；v0.4.0 到 v0.6.0 的 `docs/ascend_tutorial/ascend_quick_start.rst`。

要点：

- 每个发布版本上 NPU 的 vLLM 都落后 GPU 1 到 4 个次版本，在 v0.7.1 和 v0.10.0 两个版本差距最大（4 个）。[已核实]
- torch 落后 1 到 3 个次版本，v0.10.0 差距最大（3 个）。[已核实]
- transformers 在 v0.9.1 时 NPU 反而更新（5.10.4 对 5.9.0），v0.10.0 时落后（5.14.1 对 5.18.0）。[已核实]
- NPU 的 CANN 从 8.1.RC1 升到 9.3.0，Python 从 3.10 升到 3.12；A5（950）镜像从 v0.9.1 开始提供。[已核实]
- 差距在发布后会在 main 上补上：GPU 在 2026-11-26 切到 vLLM 0.34.0（#8780），Ascend 在 2026-12-22 跟进（#9436），间隔 26 天；SGLang 1.0.0 的 Ascend 支持在 2026-12-09 合入（#9134）。但补上的版本要到下一个 release 才随版本发布。[已核实]

## 5. 发布管理对比

### 5.1 Docker 镜像随版本的发布

**NPU 镜像** [已核实]

- 由仓库内的 GitHub Actions 构建：`.github/workflows/docker-build-ascend-{a2,a3,a5}.yml` 与三个 `-sglang-` 变体，共 6 个工作流。
- 触发方式（以 `docker-build-ascend-a2.yml` 为例）：手动触发、main 分支上相关 Dockerfile 变更、每天 16:00 UTC 定时构建。
- 同时构建 amd64 和 arm64 两种架构，发布到 `quay.io/ascend/verl`。
- quay.io 当前有 40 个有效标签，其中带 verl 版本号的有：v0.10.0 的 3 个（910b、A3、950），v0.9.1 的 3 个，v0.8.0 的 2 个；另有旧命名的 v0.6.1、v0.7.0、v0.7.1、v0.8.0、v0.9.1（SGLang）标签。
- 版本固定镜像的 Dockerfile 以 `_v0.x.y` 结尾，例如 `Dockerfile.ascend_9.2.1_a2_v0.10.0`。
- `docker/ascend/supported_tags.md` 提供了"设备、CANN 版本、推理后端、verl 版本、镜像标签"的对照表。

**GPU 镜像** [已核实]

- 仓库内没有 GPU 镜像的构建工作流，`.github/workflows` 下只有 Ascend 和 TPU 的镜像构建。
- 镜像发布在 Docker Hub 的 `verlai/verl`，共 154 个标签，标签按推理引擎版本或开发迭代命名，例如 `vllm024.dev2`、`sgl0512.dev4`、`uv.cu130.dev5`。
- 154 个标签中带 verl 版本号的只有早期的 `v0.0.1` 到 `v0.0.4` 和 `app-verl0.4-*`、`app-verl0.5-*`；v0.6.0 之后的标签都不含 verl 版本号。
- `docker/README.md` 的 Release History 停留在 2026-07-21（vLLM 0.24.0），而 main 的 `uv.lock` 已是 vLLM 0.35.0。
- v0.8.0 和 v0.9.0 的 `docker/Dockerfile.stable.vllm` 中仍写着 `ARG VERL_VERSION=v0.7.1`。

对比结论：按 verl 版本选择镜像这件事，NPU 侧做得比 GPU 侧更明确。NPU 侧的不足是版本固定镜像的 Dockerfile 在发布之后才提交：v0.7.1 晚 24 天（2026-04-09，#5930），v0.8.0 晚 24 天（2026-06-25，#6820），v0.9.1 晚 9 天（2026-09-29，#8037），v0.10.0 晚 4 天（2026-12-07，#9029），滞后在缩短。另外镜像命名规则改过三次，`docker/ascend` 下累计 36 个 Dockerfile。

### 5.2 PyPI 包

`setup.py` 和 `pyproject.toml` 中没有任何 NPU 相关内容，也没有 NPU 的 extra。GPU 与 NPU 用的是同一个包，NPU 依赖通过 `requirements-npu.txt` 和镜像提供。这一点两侧对等。[已核实]

### 5.3 verl-wheelhouse

- 该仓库的 release 从 2026-10-18 开始，标签按"包名、版本、Python、torch、CUDA"命名，例如 `transformer-engine-v2.20.2-py3.12-torch2.14.1-cu130`。
- 收录的包是 transformer-engine、megatron-bridge、flash-attention、deep-gemm、deep-ep、apex、flash-mla、fast-hadamard-transform，全部是 CUDA 轮子，对应 torch 2.11 到 2.14。
- release 按 torch 版本组织，没有与 verl 的 release tag 对应关系。
- 仓库里没有 NPU 的对应物。Ascend 镜像每次都从源码安装 vLLM、vllm-ascend、Megatron-LM、MindSpeed 等（见 `docker/ascend/Dockerfile.ascend_9.3.0_a2` 第 22 到 30 行与第 60 到 75 行）。[已核实]

### 5.4 版本分支与补丁流程

- 远端分支有 `release/v0.6.1` 到 `release/v0.10.0` 共 7 个，以及更早的 `v0.2.x` 到 `v0.6.x` 分支。[已核实]
- 打了 tag 之后，发布分支上继续合入的提交数与其中 NPU 相关的数量：v0.7.1 为 18（9），v0.8.0 为 44（29），v0.9.0 为 5（1），v0.9.1 为 7（4），v0.10.0 为 6（5）。合计 80 个提交中 48 个与 NPU 相关，占 60%。[已核实]
- 这些回合的修复没有产生新的补丁 tag，例如 v0.8.0 分支有 44 个后续提交，但没有 v0.8.1。
- NPU 的 CI 会在发布分支上触发（#7125、#7126）。GPU 的 CI 是否同样在发布分支上触发，本次没有核实。

### 5.5 Recipe 仓库的版本管理

| 项目 | GPU：`verl-project/verl-recipe` | NPU：`verl-project/verl-ascend-recipe` |
|---|---|---|
| 创建时间 | 早于 2026-01（主仓在 2026-01-08 已有子模块记录） | 2026-05-11 |
| 提交数 | 101 | 422 |
| tag 与 release | 0 个 | 0 个 |
| 与主仓的关系 | 主仓的 git 子模块 `recipe` | 不在主仓内，主仓通过 URL 引用 |
| 版本固定方式 | 主仓固定子模块 commit，v0.8.0 到 v0.10.0 都是 `e7f8895`（2026-04-20） | 没有固定 commit；文档和 nightly 工作流引用 `main` 分支 |
| 兼容性说明 | 各 recipe 自行标注 verl 版本（verl-recipe #86） | 各目录带 `REQUIRED_VERL.txt`，例如 `opd` 固定在 `release/v0.8.0` |

要点：

- 两个 recipe 仓库都没有 tag 和 release，这一点两侧相同。[已核实]
- GPU 的 recipe 在每个 verl release tag 上有确定的 commit；但主仓自 2026-04-20 起没有再更新过这个固定点，verl-recipe 之后新增的 53 个提交没有进入任何 verl release。[已核实]
- NPU 的 recipe 只以 URL 的 `main` 分支被引用（`nightly_ascend.yml` 的 `ASCEND_RECIPE_BASELINE_URL`、`nightly_kimi_k3_multinode.yml` 的 patch 目录），所以某个 verl release 对应的 NPU recipe 无法从 release tag 复现。[已核实]
- Ascend 模型支持表的"shell location"列有一部分行链接到的是 GPU recipe 仓库 `verl-recipe`，不是 `verl-ascend-recipe`。这一点的准确性由 recipe 调研负责核实。

## 6. 演进过程

上游主仓的历史中，`git log -S` 对 `Ascend/verl-Ascend` 和 `verl-Ascend` 的命中数都是 0，说明主仓从未引用过独立的 NPU 插件仓库。NPU 支持从最初起就在主仓内，是逐步补齐的。[已核实]

| 日期 | 进入主仓的内容 | 提交 |
|---|---|---|
| 2025-03-04 | 第一个 Ascend 端到端 CI 工作流 `e2e_ascend.yml` | #465 |
| 2025-05-23 | 代码中的 NPU 支持：`requirements-npu.txt`、`torch_npu` 与 `vllm-ascend` 适配 | #332 |
| 2025-05-26 | Ascend 文档目录 `docs/ascend_tutorial` | #1685 |
| 2025-06-12 | `tests/special_npu` | #1958 |
| 2025-09-19 | CODEOWNERS 中为 Ascend 文档指定负责人 | #3528 |
| 2025-10-28 与 2025-11-05 | Ascend Dockerfile 和镜像构建流水线 | #3485、#3970 |
| 2025-11-14 | v0.6.1：第一个提供 NPU 镜像的 release | - |
| 2026-01-05 | `npu_unit_tests.yml` | #4626 |
| 2026-01 | recipe 改为指向 `verl-recipe` 的子模块 | #4843 |
| 2026-03-09 | `nightly_ascend.yml` | #5225 |
| 2026-05-11 | 配套仓库 `verl-ascend-recipe` 创建；`examples/ascend_extras` 目录出现 | #6285 |
| 2026-06-04 | 平台抽象层，`PlatformNPU` 与 `PlatformCUDA` 同时加入 | #6086 |
| 2026-09-17 | 950（A5）的 Dockerfile 与构建流水线 | #7897 |
| 2026-10-18 | GPU 轮子仓库 `verl-wheelhouse` 发布第一批 release | - |
| v0.10.0 | Ascend 文档英文版补齐 | #8282 |

`verl-hardware-plugin` 的 README 把 Huawei NPU 标为 "Built-in (verl core)"，与 AMD ROCm 同类；XPU、TPU、Cambricon 等其他硬件则放在该插件仓库里。这意味着 NPU 支持随 verl 主仓的 release 一起发布，与 GPU 的发布节奏相同。[已核实]

## 7. 趋势判断

| 维度 | v0.4.0 到 v0.6.1 | v0.7.0 到 v0.9.1 | v0.10.0 | 趋势 |
|---|---|---|---|---|
| NPU 相关提交占比 | 2.2% 到 10.9% | 16.6% 到 26.7% | 31.7% | 差距缩小 |
| Release notes 中的 NPU 条目 | 0 到 13 行，Highlights 不提 | 42 到 86 行，Highlights 2 到 8 行 | 96 行，Highlights 6 行 | 差距缩小 |
| 与 GPU 成对的 Ascend 工作流 | 0 个 | 5 到 12 个 | 12 个 | 差距缩小，v0.8.0 后基本持平 |
| Ascend 文档页数 | 1 到 5 | 6 到 29 | 53（中英文各半） | 差距缩小 |
| Ascend Dockerfile 数 | 0 到 2 | 4 到 19 | 27 | 持续增加 |
| 发布时 vLLM 版本差距 | 1 到约 3 个次版本 | 1 到 4 个次版本 | 4 个次版本 | 没有缩小，随版本波动 |
| 发布时 torch 版本差距 | 0 到 3 个次版本 | 1 到 2 个次版本 | 3 个次版本 | 没有缩小，随版本波动 |
| Release notes 中的 NPU 性能数据 | 无 | 无 | 无 | 持平 |

## 8. 差距清单（按影响程度排序）

1. **发布时依赖版本落后（影响：高）**。v0.10.0 发布时，NPU 的 vLLM、torch、transformers 分别是 0.30.0、2.10.0、5.14.1，GPU 是 0.34.0、2.13.0、5.18.0。依赖新 vLLM 的特性（如 #8780 的原生 reload 流程）在 NPU 上要等 main 跟进（#9436，晚 26 天）并在下一个 release 才随版本发布。证据：`uv.lock` 与 `docker/ascend/Dockerfile.ascend_9.2.1_a2`（v0.10.0）。
2. **GPU 独有能力（影响：高）**。v0.10.0 的 release notes 中有 16 行涉及 NVIDIA 专属组件、13 行点名 NVIDIA 型号，对应 TRT-LLM、NVFP4、MXFP4、DeepSeek-V4-Pro 规模配置等，NPU 没有对应项。这一项是能力差距而非表述差距，详细核实由模型支持调研负责。
3. **跨平台特性只给 GPU 性能数据（影响：中）**。Liger Kernel、VeOmni 分桶优化、TransferQueue 多模态加速、`delta_sharded` 等条目在 NPU 可用或部分可用，但 release notes 只给 H100、GB200 等硬件的数字。证据：第 2.1 与 2.2 节。
4. **Highlights 滞后（影响：中，已在改善）**。v0.4.0 到 v0.7.0 的 Highlights 完全不提 NPU，v0.4.0 整篇 release notes 和 README 都没有 NPU 字样，而当时 Ascend 的 CI、文档、依赖文件都已存在。v0.7.1 起有所改善。
5. **NPU recipe 无法按版本复现（影响：中）**。`verl-ascend-recipe` 没有 tag，也不被主仓固定 commit；GPU 的 recipe 是主仓的子模块。不过 GPU 侧的固定点自 2026-04-20 起没有更新，两个 recipe 仓库都没有 release。证据：`.gitmodules`、`git ls-tree HEAD recipe`、nightly 工作流中的 URL。
6. **发布分支的修复不发布补丁版本（影响：低到中）**。发布分支上 60% 的后续提交与 NPU 有关，但只在分支上，使用 release tag 的用户拿不到这些修复。证据：第 5.4 节。
7. **版本固定镜像滞后与命名不统一（影响：低）**。版本固定的 NPU 镜像比 release 晚 4 到 24 天才提供；镜像命名规则改过三次。证据：第 5.1 节。
8. **NPU 镜像文档的小错误（影响：低）**。`docker/ascend/supported_tags.md` 中 v0.7.0 的两行，910b 与 A3 的 Dockerfile 链接互相写反了。

对等或 NPU 领先的项：

- **按版本发布镜像（NPU 领先）**。NPU 镜像带 verl 版本号，覆盖 910b、A3、950 三种设备，由仓库内的工作流构建并同时提供 amd64 与 arm64 架构；GPU 镜像自 v0.6.0 起标签不含 verl 版本号，构建过程不在仓库内。
- **Release notes 的硬件并列（对等）**。v0.9.0 起 NPU 与 TPU、AMD ROCm 并列；v0.10.0 有单独的 Huawei Ascend NPU 段落。
- **发布节奏与 PyPI 包（对等）**。NPU 支持随主仓发布，节奏与 GPU 相同；PyPI 包不区分硬件。
- **文档语言（v0.10.0 起对等）**。Ascend 文档中英文页数分别为 25 和 26。

## 9. 未能核实的点

- 独立的 `Ascend/verl-Ascend` 仓库的历史和现状：GitHub 上已不存在，本次无法查证。
- GPU 的 CI 是否也在发布分支上触发。
- v0.6.1 到 v0.9.0 各版本 GPU 镜像的 transformers 与 Megatron 版本没有逐一提取，表中标注为"未提取"。
- 第 2.3 节中除 OPD 与 Liger 外的条目，没有逐项阅读代码确认 NPU 是否支持。
- `verl-wheelhouse` 的 release 与 verl 各版本的对应关系，只能确认它按 torch 版本组织。
- GPU 镜像的构建过程不在仓库内，其发布流程无法从仓库核实。
