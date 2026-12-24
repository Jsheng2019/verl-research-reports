# verl 社区中昇腾 NPU 与 GPU 的差距调研报告

| 项目 | 内容 |
| --- | --- |
| 调研日期 | 2026-12-22 |
| GPU 侧基线 | `verl-project/verl`（原 `volcengine/verl`）main 分支提交 `45a81b6e`，最新 release 为 v0.10.0（2026-12-03） |
| NPU 侧基线 | 同一主仓内的昇腾 NPU 支持，加配套仓库 `verl-project/verl-ascend-recipe`（提交 `609a471`） |
| 对照用仓库 | GPU 的 recipe 仓库 `verl-project/verl-recipe`（主仓以子模块固定在 `e7f8895`） |
| 补充报告 | 《GPU 与 NPU 的看护机制对比及近一个月的运行情况》（`verl-guardianship-and-failures.md`），基于 main 分支提交 `4323e8ec`，统计窗口是 2026-11-23 至 2026-12-22 |
| 调研方式 | 只读分析仓库、提交历史和 GitHub 运行记录，没有在真实硬件上运行测试 |

## 目录

- [1. 结论摘要](#1-结论摘要)
  - [1.1 总体判断](#11-总体判断)
  - [1.2 差距概览](#12-差距概览)
  - [1.3 趋势](#13-趋势)
- [2. 口径与方法](#2-口径与方法)
- [3. 分维度对比](#3-分维度对比)
  - [3.1 版本支持与依赖兼容矩阵](#31-版本支持与依赖兼容矩阵)
  - [3.2 依赖管理](#32-依赖管理)
  - [3.3 发布管理](#33-发布管理)
  - [3.4 PR 流水线](#34-pr-流水线)
  - [3.5 nightly 流水线与稳定性](#35-nightly-流水线与稳定性)
  - [3.6 测试覆盖范围](#36-测试覆盖范围)
  - [3.7 模型、算法、后端与功能支持](#37-模型算法后端与功能支持)
  - [3.8 recipe](#38-recipe)
    - [按实际内容看的覆盖范围](#按实际内容看的覆盖范围)
  - [3.9 文档与 release notes 中的提及差距](#39-文档与-release-notes-中的提及差距)
    - [Release notes](#release-notes)
    - [主线文档](#主线文档)
  - [3.10 PR 合入把关](#310-pr-合入把关)
  - [3.11 社区维护活跃度](#311-社区维护活跃度)
  - [3.12 AI 能力在看护中的使用](#312-ai-能力在看护中的使用)
  - [3.13 差距汇总（含关键数据）](#313-差距汇总含关键数据)
- [4. 历史趋势](#4-历史趋势)
- [5. NPU 做得更好的地方，以及机制上领先的地方](#5-npu-做得更好的地方以及机制上领先的地方)
- [6. 补齐建议](#6-补齐建议)
  - [第一优先级：让 NPU 侧的验证真正起作用](#第一优先级让-npu-侧的验证真正起作用)
  - [第二优先级：依赖与版本](#第二优先级依赖与版本)
  - [第三优先级：测试、功能与文档](#第三优先级测试功能与文档)
  - [AI 辅助](#ai-辅助)
  - [需要与上游讨论的治理问题](#需要与上游讨论的治理问题)
- [7. 未能核实的事项](#7-未能核实的事项)
- [附录：调研笔记与数据](#附录调研笔记与数据)

## 1. 结论摘要

### 1.1 总体判断

1. **NPU 支持在主仓内，随主仓一同发布，发布节奏与 GPU 相同。** FSDP、Megatron、VeOmni 等训练后端和 vLLM、SGLang 两个推理引擎都有 NPU 的端到端 CI，这部分与 GPU 对等。从 v0.4.0 到 v0.10.0，文档、CI、镜像和 release notes 中的差距在持续缩小。
2. **当前差距最大的地方是 NPU 侧验证的有效性，而不是功能的数量。** 具体表现是：测试 CI 只覆盖 A3；代码合入后 NPU 测试不重跑；PR 触发的 NPU 检查多数没有实际执行；nightly 的成功率只有两成。NPU 侧的定时任务和回归门禁在数量上多于 GPU，但多数没有起到应有的作用，见表 2。
3. **其次是依赖与版本。** 每个 release 上 NPU 的 vLLM 都落后 GPU 1 到 4 个次版本。NPU 没有锁文件。NPU 的依赖变更不在提交它的 PR 中验证。
4. **能力上的硬缺口集中在四处。** 低精度（FP8 rollout、NVFP4，以及带回归说明的 MXFP8）、RL 中的 LoRA、TRT-LLM、TorchTitan。
5. **关于强制合入，以 NPU 为主的 PR 并不比其他 PR 更常绕过评审或检查。** 零批准合入的比例是 1.5%，其余 PR 是 7.5%。带失败检查合入的比例是 39.3%，其余 PR 是 73.1%。不过，带失败检查合入的 NPU 为主 PR 仍有 136 个，其中 108 个在合入时失败已经可见，PR 页面上基本没有说明。补充核对 2026-12-01 至 12-23 合入的 129 个 PR：35 个（27.1%）在最终提交上带有失败 NPU job，共 86 个失败 job；逐条看日志后，44.2% 属镜像/依赖/工具链适配，其余是主线回归、测试框架和基础设施问题，只有 2 个 PR 由自身改动直接引入。同一批 PR 中，带失败 GPU job 合入的有 26 个（20.2%）；GPU 侧的失败主要来自 CI 基础设施和测试自身的不稳定，只有 1 个 PR 由自身改动直接引入。

### 1.2 差距概览

标记含义：✓ 做得好，机制有效；△ 有机制，但没有充分发挥作用；✗ 缺失或基本无效。本节只概括问题，各维度的数据和证据在第 3 章展开，汇总表见 3.13 节。

**表 1：NPU 做得不好、GPU 做得好的地方**

| 序号 | 维度 | GPU 做得好的地方 | 昇腾 NPU 做得不好的地方 | 影响 |
| --- | --- | --- | --- | --- |
| 1 | 合入后的验证 | ✓ 代码合入后自动重跑相关的测试，失败后多数在一天内转绿 | ✗ 合入后不重跑，问题要等到次日的定时任务才可能暴露 | 高 |
| 2 | PR 阶段的检查 | ✓ 路径规则覆盖面广，依赖文件的变更会触发全部相关的工作流 | △ 多数 PR 触发的 NPU 检查没有实际执行，PR 常常在没有 NPU 检查结果的情况下合入 | 高 |
| 3 | 测试所在的硬件 | ✓ 测试用的硬件与用户使用的硬件一致 | ✗ 测试只在 A3 上运行。文档声明支持的 A2 和已发布镜像的 950 系列没有任何测试 | 高 |
| 4 | 发布时的依赖版本 | ✓ 与当时的最新主线版本一致 | ✗ 每个 release 都落后，要到下一个 release 才补齐 | 高 |
| 5 | 依赖管理 | ✓ 用锁文件固定环境，依赖的变更在 PR 中验证 | ✗ 没有锁文件，依赖的变更不在 PR 中验证，各入口的版本不一致 | 高 |
| 6 | 功能验证 | ✓ 核心功能都有端到端测试，包括 RL 中的 LoRA、多模态 SFT 和低精度 | ✗ RL 中的 LoRA、多模态 SFT 等没有端到端测试，部分低精度能力缺失 | 高 |
| 7 | PR 阶段的工作流 | ✓ TorchTitan、多模态 SFT、多教师 OPD 等功能都有 PR 阶段的测试 | ✗ 有 4 个 GPU 的测试工作流没有 NPU 版本。成对的工作流里，NPU 一侧缺少一批测试步骤 | 中 |
| 8 | 测试覆盖 | ✓ 通用测试都会在 GPU CI 上运行 | △ 有 16 个通用测试文件只在 GPU CI 上运行，另有 2 个 NPU 测试长期被跳过，SFT 跨引擎对照不比对结果 | 中 |
| 9 | 文档入口 | ✓ README、安装页和快速上手页都有完整的内容，算法基线表公开了分数 | ✗ 入口页面缺少昇腾的内容，没有公开 NPU 上的分数 | 中 |
| 10 | release notes | ✓ 新特性都写明在 GPU 上的效果和性能数据 | ✗ 跨平台的特性常常不提 NPU，没有任何 NPU 的性能数据 | 中 |
| 11 | recipe | ✓ 集中在一个仓库，主仓固定了它的版本 | ✗ 分散在两个仓库并且已经分叉，没有版本，无法按 release 复现 | 中 |
| 12 | 镜像构建 | GPU 镜像的构建过程不在仓库内，本次未能核实 | ✗ SGLang 镜像的构建成功率很低，基础镜像曾连续一周构建失败 | 中 |
| 13 | AI 辅助 | ✓ 面向编码代理的依赖升级技能覆盖 uv 流程，环境诊断脚本能收集 GPU 的信息 | △ 代理配置里没有 NPU 的内容：依赖升级只覆盖 uv 流程，诊断脚本不收集 NPU 的信息；比对测试用例的技能需要手动运行 | 低到中 |

另有一项影响较小的差距：NPU 支持表已经过期，平台抽象层有 3 个空操作，见 3.7 节。

**表 2：数量上 NPU 不少，但效果上落后的地方**

数量多不等于做得好。下面几项 NPU 在数量或机制上多于 GPU，但实际效果不如 GPU。

| 项目 | 数量上的对比 | 实际效果 |
| --- | --- | --- |
| 定时任务 | NPU 有 12 个，GPU 没有 | NPU 的定时任务近一个月成功率是 43%，主 nightly 是 21%，GLM-5.2 多机任务的 9 次运行全部失败。GPU 靠每次合入后的测试，不含取消的成功率是 89% |
| 回归门禁 | NPU 有指标阈值，GPU 没有 | NPU 的门禁多数时间因为基线与当前的运行条件不匹配而失败，没能起到判断回归的作用 |
| 测试规模 | NPU 用 16 卡和更大的模型，GPU 用 8 卡和小模型 | NPU 的测试只在 A3 上运行，PR 阶段的检查多数没有执行 |
| 成对的工作流 | GPU 与 NPU 成对的工作流有 13 对 | NPU 一侧缺少一批 GPU 的测试步骤，另有 4 个 GPU 的工作流没有 NPU 版本 |
| 大模型应用 | NPU 有文档质量评审和文档自动翻译，GPU 没有 | 文档质量评审 12-03 以来的 16 次运行全部启动失败；文档翻译在 10 月到 12 月初的 11 次运行全部失败，修复后的 3 次成功 |

**表 3：NPU 做得更好的地方**

| 方面 | 说明 |
| --- | --- |
| 按版本发布镜像 | ✓ 每个 release 都有带版本号、覆盖三种设备的镜像，由仓库内的工作流构建。GPU 镜像从 v0.7 起没有与 release 对应的标签 |
| PR 合入把关 | ✓ 没有批准就合入、带着失败检查合入的比例都低于其他 PR |
| recipe 仓库的工程实践 | ✓ 有回归基线目录，每个 PR 都运行单元测试，合入速度更快 |
| issue 的处理 | ✓ 关闭得更快，也更常被标记为已完成 |
| 文档语言 | ✓ 昇腾教程的中英文版本是对等的 |
| 文档翻译 | ✓ 昇腾教程有基于大模型的中译英，每周自动运行，修复后已合入一个翻译 PR。GPU 的文档没有 |

**表 4：两侧都没有做好的地方**

| 方面 | 现状 |
| --- | --- |
| 合入门禁 | ✗ main 没有要求评审批准或状态检查的规则，带着失败检查合入在各组 PR 中都很常见 |
| 发布分支的测试 | ✗ 合入发布分支的修复没有任何测试 |
| PR 检查的执行 | ✗ 多数 PR 触发的测试停在“等待批准”的状态，没有执行 |
| GPU 的回归判定 | ✗ GPU 的测试只看进程是否正常退出，没有指标断言 |
| 补丁发布 | ✗ 发布分支上回合的修复都没有产生补丁版本 |
| 依赖的自动更新 | ✗ dependabot 提交的 PR 几乎都没有合入 |
| recipe 的版本管理 | ✗ 两个 recipe 仓库都没有 tag 和 release |
| 测试接入 | ✗ 有 22 个测试文件没有被任何 CI 引用 |
| 测试失败的自动分析 | ✗ 两侧都没有用大模型辅助失败后的定位、归因和已知问题匹配，issue 分流没有自动化 |
| 配套仓库的 AI 评审 | ✗ 两个配套仓库目前都没有评审机器人，主仓库有 |

### 1.3 趋势

NPU 相关 PR 占 main 合入量的比例从 2025 年 3 月的 2.2% 升到 2026 年 12 月的 50.8%。与 GPU 成对的 Ascend 工作流从 0 对增加到 13 对。发布时的依赖版本差距没有缩小。详见第 4 节。


## 2. 口径与方法

**对比口径**

- GPU 侧指上游主仓在 NVIDIA GPU 上的支持，包括 CI、镜像、文档和依赖。
- NPU 侧指同一主仓内的昇腾支持，加上配套仓库 `verl-ascend-recipe`。这是双方确认过的口径。
- `verl-hardware-plugin` 仓库的说明把 Huawei NPU 标为 “Built-in (verl core)”，与 AMD ROCm 同类，所以 NPU 支持不在这个插件仓库里。
- 独立的 `Ascend/verl-Ascend` 仓库在 GitHub 上已经不存在。上游主仓的提交历史里也检索不到对它的引用，NPU 支持从 2025 年 3 月起一直在主仓内逐步补齐。

**版本范围**

以 v0.10.0 和 main 分支的最新状态为主，趋势部分回溯到 v0.4.0（2025-06-06）。

**证据标注**

- 没有标注的内容都已对照过仓库文件、提交历史或 GitHub 接口返回的数据。
- 〔推断〕表示有线索但没有直接证据。〔未能核实〕表示本次没有查清。
- `路径:行号` 指上游主仓提交 `45a81b6e` 下的文件。PR 号对应 `https://github.com/verl-project/verl/pull/<号>`，release 对应 `https://github.com/verl-project/verl/releases/tag/<版本号>`。

**局限**

- 只做了静态分析和运行记录统计，测试在真实硬件上的实际结果和跳过数量没有统计。
- Actions 运行历史的统计窗口是 2026-11-07 至 2026-12-22，数据在 12-22 之前提取。补充报告的统计窗口是 2026-11-23 至 2026-12-22，两份报告中的运行次数略有出入。
- v0.9.1 之前各版本 GPU 侧的部分依赖版本没有逐一提取。

## 3. 分维度对比

### 3.1 版本支持与依赖兼容矩阵

NPU 支持随主仓一起发布，发布节奏与 GPU 相同。差距体现在同一个发布版本上，两侧依赖的版本不同。

| 版本 | 发布日期 | vLLM：GPU 对 NPU | vLLM 差距 | torch：GPU 对 NPU | transformers：GPU 对 NPU | CANN |
| --- | --- | --- | --- | --- | --- | --- |
| v0.4.0 | 2025-06-06 | 0.8.5.post1 对 0.7.3 | 1 个次版本 | 2.6.0 对 2.5.1 | 未提取 | 8.1.RC1 |
| v0.5.0 | 2025-07-23 | 0.8.5.post1 对 0.7.3 | 1 个次版本 | 2.6.0 对 2.5.1 | 未提取 | 8.1.RC1 |
| v0.6.0 | 2025-10-15 | 0.10.0 到 0.11 对 0.7.3 | 约 3 个次版本 | 2.8.0 对 2.5.1 | 未提取 | 8.1.RC1 |
| v0.6.1 | 2025-11-14 | 0.11.0 对 0.9.1 | 2 个次版本 | 未提取 | 未提取 | 8.2.RC1 |
| v0.7.0 | 2026-01-05 | 0.12.0 对 0.11.0 | 1 个次版本 | 2.9.0 对 2.7.1 | 未提取 | 8.3.RC1 |
| v0.7.1 | 2026-03-16 | 0.17.0 对 0.13.0 | 4 个次版本 | 2.10.0 对 2.8.0 | 未提取 | 8.5.0 |
| v0.8.0 | 2026-06-01 | 0.20.2 对 0.18.0 | 2 个次版本 | 2.11.0 对 2.9.0 | 5.3.0 对 5.3.0 | 9.0.0 |
| v0.9.0 | 2026-08-14 | 0.24.0 对 0.23.0 | 1 个次版本 | 2.11.0 对 2.10.0 | 未提取 | 9.1.0 |
| v0.9.1 | 2026-09-20 | 0.24.0 对 0.23.0 | 1 个次版本 | 2.11.0 对 2.10.0 | 5.9.0 对 5.10.4 | 9.1.0 |
| v0.10.0 | 2026-12-03 | 0.34.0 对 0.30.0 | 4 个次版本 | 2.13.0 对 2.10.0 | 5.18.0 对 5.14.1 | 9.2.1 |
| main | 2026-12-22 | 0.35.0 对 0.34.0 | 1 个次版本 | 2.14 对 2.13.0 | 5.24.1 对 5.19.0 | 9.3.0 |

NPU 侧的 vLLM 版本即 vllm-ascend 的版本，两个版本号相同。v0.10.0 和 main 两行经过复核，其余各行取自各 tag 上的 Dockerfile 和安装文档。

要点：

- **发布时 vLLM 落后 1 到 4 个次版本**。每个发布版本都如此，v0.7.1 和 v0.10.0 差距最大，没有随版本缩小。v0.10.0 时 Megatron 也落后（GPU 为 0.19.2，NPU 为 0.18.2）。
- **torch 落后 1 到 3 个次版本**，v0.10.0 差距最大。transformers 多数版本持平或略落后，v0.9.1 时 NPU 反而更新。
- **差距会在 main 上补齐，但要等下一个 release**。GPU 在 2026-11-26 切到 vLLM 0.34.0（#8780），Ascend 在 2026-12-22 跟进（#9436），间隔 26 天。使用 release 版本的用户在此期间拿不到依赖新版 vLLM 的特性，例如 #8780 引入的原生权重重载流程。
- **硬件代际**：CANN 从 8.1.RC1 升到 9.3.0，Python 从 3.10 升到 3.12。950 系列（A5）的镜像从 v0.9.1 开始提供。

### 3.2 依赖管理

两侧管理依赖的方式不同。GPU 侧以锁文件为中心，NPU 侧以镜像为中心。

| 方面 | GPU | 昇腾 NPU |
| --- | --- | --- |
| 依赖声明 | `pyproject.toml` 的 13 个 extras，加 `requirements.txt` | `requirements-npu.txt`（24 个包，多数不固定版本），加 2 个安装脚本和 `docker/ascend/` 下 34 个 Dockerfile |
| 锁文件 | `uv.lock`，384 个包，带哈希 | 没有，依赖在构建镜像或安装时现场解析 |
| CI 的被测环境 | `uv run --frozen` 从 `uv.lock` 同步，锁文件就是被测环境 | 预构建镜像加 `pip install --no-deps`，镜像标签是 `latest-vllm-a3-ubuntu` 这类浮动标签 |
| 会漂移的输入 | 重型包来自按版本发布的 `verl-wheelhouse` | 9 个 Dockerfile 使用 nightly 软件源；25 个 Dockerfile 按发布分支克隆 vllm-ascend，没有固定到提交；3 个 MindSpeed 系组件在 8 个 Dockerfile 中按默认分支克隆 |
| 依赖变更是否在 PR 中验证 | 是。修改 `pyproject.toml` 或 `uv.lock` 会触发带这条路径规则的工作流 | 否。没有任何工作流安装 `requirements-npu.txt` 或执行两个 NPU 安装脚本 |
| 自动更新 | dependabot 每周检查，159 个 PR 中只合入了 1 个 | dependabot 会扫描 `requirements-npu.txt`，提过 3 个 PR，都没有合入 |
| 近 12 个月依赖声明文件的提交数 | 52 次 | 35 次 |
| 安装方式 | 安装 uv 后直接 `uv run --frozen --extra ...` | 先装驱动和 CANN，再建 conda 环境并执行安装脚本；脚本内部有 18 到 20 条 pip 安装和 8 到 9 次源码克隆 |
| 源码编译 | uv 不编译，重型包用预编译 wheel | 34 个 Dockerfile 中有 26 个包含源码编译，没有 NPU 的 wheelhouse |
| `pip install verl` | 可用 | `pyproject.toml` 没有 NPU 的 extra，包的元数据里也没有 torch_npu。〔推断〕在 NPU 机器上直接安装会得到 CUDA 版本的 torch |

要点：

- **NPU 的依赖变更不在提交它的 PR 中验证**。依赖升级 PR 的代码是在旧镜像上测试的，新依赖要等镜像重建后才被后续的 CI 使用。
- **只修改 `requirements-npu.txt` 时，按路径规则只会触发 3 个 NPU 工作流**，而这 3 个工作流也不安装这个文件。GPU 侧修改 `uv.lock` 会触发所有带这条规则的工作流。
- **各入口的版本不一致**。Ascend 工作流里补装的 transformers 有 5.16.1、5.19.0、5.21.0 三个版本。安装指南写的 SGLang 版本是 0.5.10，CI 镜像用的是 1.0.0。vLLM 和 SGLang 两条安装路线共用同一个 `requirements-npu.txt`，但两条路线要求的 triton-ascend 版本互斥。
- **numpy 约束不同**。GPU 侧是 `numpy>=2.0.0`，NPU 侧是 `numpy<2.0.0`。#6900 的提交说明写道，triton-ascend 3.2.1 依赖 numpy 1.26.4。
- **NPU 不走 uv 是上游有意的设计**。`docs/start/install.rst:60` 写明 Ascend NPU 不在 uv 工作流内。`tests/special_sanity/check_uv_gpu_only.py` 要求 NPU 专用脚本不得调用 uv，理由是锁文件只解析 CUDA 后端。
- **release 镜像每天重建**。v0.10.0 的版本固定镜像也在每日定时任务中重建（`docker-build-ascend-a3.yml:134-139`），而其中的 vllm-ascend 仍按分支克隆，所以同一个标签的镜像内容可能随重建而变化。〔推断〕

**实例**

- **GPU 侧的依赖升级在 PR 里得到完整测试。** 18 个 GPU 及通用测试工作流的路径规则包含 `uv.lock` 和 `pyproject.toml`（`vllm.yml:66-68`）。抽查 2026-09-30 GPU CI 迁移到 uv 之后的 9 个改动依赖的 PR，每个都在 PR 上触发了 24 到 25 个 GPU 及通用工作流。例如 #9078（2026-12-07）把 SGLang 升到 1.0.0、torch 升到 2.14，PR 上 25 个这样的工作流中有 24 个通过。唯一失败的 `e2e_sft_llm` 停在申请运行器的步骤，与依赖无关。
- **GPU 侧的依赖问题会在 PR 上报错，但报错不阻止合入。** #9229（2026-12-17）把 vLLM 从 0.34.0 升到 0.35.0、transformers 从 5.18.0 升到 5.24.1。PR 上有 5 个 GPU 测试工作流失败，报的是同一个错误：多模态提示词中 `<|image_pad|>` 占位符的数量与传入的图片数量不一致。PR 仍然被合入，main 上同样的 5 个工作流随即失败。约 5 小时后，#9326 修复了这个错误。`vllm` 工作流到 12-21 才在 main 上再次通过。
- **GPU 侧也有锁文件管不到的地方。** `setup.py:59-60` 的 sglang 附加依赖仍写着 `sglang==0.5.8` 和 `torch==2.9.1`，没有随锁文件更新。锁文件里是 1.0.0 和 2.14.0。
- **NPU 侧的依赖文件改动不在 PR 中验证。** 没有任何工作流安装 `requirements-npu.txt` 或执行两个安装脚本。`docker/ascend/` 下的 Dockerfile 只在合入后或每日定时构建镜像时才被用到，冲突到那时才暴露。近期的三个例子：
  - SGLang 镜像的构建在 09-29 至 12-01 每天失败，报 `Package 'megatron-core' requires a different Python: 3.11.14 not in '>=3.12'`（11-23、11-28 的样例运行 45211980394、46163033885）。#8051 把 SGLang 8.5 Dockerfile 里的 Megatron-LM 换成要求 Python 3.12 的 `core_v0.18.0`，基础镜像仍是 Python 3.11；镜像标签停在 09-28 的旧镜像（只有 legacy mbridge），nightly 从 10-09 起报缺少 `megatron.bridge`，12-07 #8955 把标签切换到 CANN 9.1.0 镜像后消失。
  - A5 镜像在 12-20 的构建报 `No matching distribution found for memfabric-hybrid==1.3.2.dev20261216`，出在安装 vLLM-Ascend 自带的依赖清单时。
  - #6820 在 2026-06-25 把 numpy 放宽到 2.0.0 以上，#6900 在 6 天后改回。PR 说明写的原因是 triton-ascend 3.2.1 依赖 numpy 1.26.4。

**NPU 侧同一个包在不同文件里的版本互相矛盾**

不同 CANN 版本或不同 verl 版本的 Dockerfile 之间版本不同，属于正常情况。下表列出的是描述同一套环境时出现的矛盾。

| 包 | 一处的写法 | 另一处的写法 |
| --- | --- | --- |
| triton-ascend | `requirements-npu.txt:23` 固定 3.2.2 | `install_vllm_mcore_npu.sh:79` 在装完这个文件后改回 3.6.0.post3，`Dockerfile.ascend.sglang_9.1.0_a3:113` 改成 3.6.0.post2 |
| transformers | `install_vllm_mcore_npu.sh:20` 固定 5.19.0 | `install_sglang_mcore_npu.sh:58` 固定 5.10.4，`Dockerfile.ascend.sglang_9.1.0_a3:52` 改成 5.12.1，NPU 工作流又分别补装 5.16.1、5.19.0 和 5.21.0 |
| torch | `install_vllm_mcore_npu.sh:18` 固定 2.13.0 | `install_sglang_mcore_npu.sh:16` 固定 2.8.0，`Dockerfile.ascend.sglang_9.1.0_a3:47` 是 2.10.0 |
| sglang | `install_sglang_mcore_npu.sh:7` 用 v0.5.10，安装文档写的也是这个版本 | `Dockerfile.ascend.sglang_9.1.0_a3:29` 是 v1.0.0 |
| numpy | `requirements-npu.txt:9` 要求低于 2.0.0 | 12-07 的 CI 日志显示，SGLang 作业的环境里装的是 2.4.6 |

**案例：SGLang 升级到 1.0.0**

GPU 侧的依赖版本随代码在同一个 PR 里修改，NPU 侧的依赖版本在镜像里，由另外的工作流构建和发布。下图是 2026 年 12 月 SGLang 升级到 1.0.0 的过程，红色表示失败或报错，绿色表示通过。

```mermaid
flowchart LR
    subgraph G["GPU 侧：依赖版本和代码在同一个 PR 里修改"]
        direction TB
        g1["12-07 #9078<br/>把 SGLang 升到 1.0.0"]
        g2["PR 上的 GPU 测试<br/>按锁文件安装 1.0.0<br/>24 个工作流通过"]
        g3["合入 main<br/>GPU 侧当天用上 1.0.0"]
        g1 --> g2 --> g3
    end
    subgraph N["NPU 侧：依赖版本在镜像里，和代码分开更新"]
        direction TB
        n1["同一个 PR 的 NPU 检查<br/>在旧镜像上运行新代码<br/>报错，PR 带着失败合入"]
        n2["12-07 的 nightly<br/>镜像已更新，但还不是 1.0.0<br/>报同一个错"]
        n3["12-09 #9134<br/>只修改 Dockerfile<br/>PR 中不构建镜像"]
        n4["合入后镜像构建并发布<br/>SGLang 1.0.0"]
        n5["12-09 至 12-14 的 nightly<br/>代码和测试脚本没有适配新镜像<br/>继续失败"]
        n6["12-13 #9153 和 12-15 #9189<br/>修改代码和测试脚本<br/>nightly 通过"]
        n1 --> n2 --> n3 --> n4 --> n5 --> n6
    end
    classDef ok fill:#067647,stroke:#067647,color:#FFFFFF
    classDef bad fill:#B42318,stroke:#B42318,color:#FFFFFF
    class g2,g3,n4,n6 ok
    class n1,n2,n5 bad
```

各阶段的报错如下，时间是 UTC。

| 时间 | GPU 侧 | NPU 侧 |
| --- | --- | --- |
| 12-07 | #9078 把 SGLang 升到 1.0.0。PR 上 25 个 GPU 及通用工作流中 24 个通过，合入后当天生效 | 同一个 PR 的 NPU 检查在旧镜像上运行，报 `ImportError: cannot import name 'admin_auth_headers'`，PR 带着这个失败合入。当晚 nightly 的两个 0.6B SGLang 作业报同一个错 |
| 12-07、12-08 | 不涉及 | nightly 的 30B SGLang 作业报 `SyntaxError`。测试脚本为了绕过 SGLang 的一个缺陷，用 `sed` 按行号注释镜像里 SGLang 的源码，原因见 `notes/deps-examples.md` 的 4.5 节。行号与镜像里 SGLang 0.5.20 的源码对不上，文件被改坏 |
| 12-09 | 不涉及 | #9134 把 Dockerfile 改到 v1.0.0，PR 中不构建镜像。合入触发的构建发布了新镜像，当晚 nightly 的环境里已经是 SGLang 1.0.0。导入错误消失，但作业仍然失败，原因见下表 |
| 12-13、12-15 | 不涉及 | #9153 修改了 verl 的代码，#9189 修改了测试脚本。12-15 起 nightly 的 SGLang 作业通过 |

镜像里已经是 SGLang 1.0.0 之后，nightly 仍然失败，有下面三个原因。nightly 和 PR 检查使用同一个镜像标签，不是 nightly 没有用上新镜像。

| 作业 | 时间 | 报错 | 原因 | 修复 |
| --- | --- | --- | --- | --- |
| 0.6B 的两个 SGLang 作业 | 12-09 至 12-12 | `SGLang only supports sm75 and above` | SGLang 服务启动时没有指定 NPU，选成了 CUDA 设备。torch_npu 的兼容层会让 SGLang 检测到 CUDA | #9153 修改 verl 的代码，在 NPU 上默认使用 NPU 设备和昇腾的注意力后端，12-13 合入 |
| 30B SGLang 作业 | 12-09 至 12-14 | `Unexpected keyword argument 'enable_dp_attention'` | 测试脚本把这个参数传给 SGLang，SGLang 1.0.0 不接受 | #9189 从测试脚本里删掉这个参数，12-15 合入 |
| 0.6B 的两个 SGLang 作业 | 12-13、12-14 | `'DriverConfig' object has no attribute '_active'` | verl 的融合交叉熵算子用了镜像里的 Triton 版本没有的接口。12-12 之前，这个问题被第一行的报错掩盖 | #9189 在 nightly 测试里关闭融合算子，12-15 合入 |

GPU 侧一次 PR 就完成了升级。NPU 侧分了三步：12-07 代码开始要求 1.0.0，12-09 镜像里才有 1.0.0，12-13 和 12-15 才完成代码和测试脚本对新镜像的适配。每一步之间，nightly 的 SGLang 作业都是失败的。12-07 到 12-09 之间，PR 上的 NPU 检查只能报出导入错误，不能验证 SGLang 1.0.0 在 NPU 上是否可用。

**nightly 使用的镜像与更新机制**

| 项目 | 内容 |
| --- | --- |
| 使用的镜像 | 12 个作业中 9 个使用 `latest-vllm-a3-ubuntu`，3 个使用 `latest-sglang-a3-ubuntu`，都从华为云的镜像仓库拉取（`nightly_ascend.yml:57, 290, 530, 578`）。作业启动后在镜像上执行 `pip install --no-deps -e .` 安装被测提交的代码（`:80`），部分作业再补装指定版本的 transformers（`:413, :648`） |
| 怎样构建 | 仓库内的 `docker-build-ascend-a3.yml` 和 `docker-build-ascend-sglang-a3.yml` 用 `docker/ascend/` 下的 Dockerfile 构建，推送到 `quay.io/ascend/verl`，标签与 CI 使用的相同 |
| 什么时候构建 | main 上的改动涉及对应的 Dockerfile 或工作流文件时；每日定时，SGLang 镜像是 16:00（UTC），vLLM 镜像是 19:00（UTC）；手动触发 |
| CI 镜像怎样更新 | 仓库里没有向 CI 镜像仓库推送的步骤，同步方式〔未能核实〕。〔推断〕CI 镜像仓库按同名标签同步 quay.io 上的镜像。依据是 12-07 构建发布后，当晚 nightly 作业使用的镜像内容变了；12-09 构建发布后，当晚的导入错误消失 |

这种更新机制有四个问题：

- **被测环境不随被测提交固定。** 标签的内容会变，同一个提交在不同的日子运行，使用的依赖版本可能不同。
- **更新链路有一部分不在仓库里。** 构建是否成功能在运行记录里看到，CI 是否用上了新镜像只能从作业日志里推断。
- **发布标签写错会让更新停住。** 11-30 到 12-07，新的 SGLang 镜像被发布到了另一个标签，nightly 的 SGLang 作业一直使用旧镜像。#8955 在 12-07 把标签改回。
- **每日构建经常失败。** 近一个月 SGLang 镜像的 30 次构建中成功 7 次。

逐项的证据和运行记录链接见 `notes/deps-examples.md`。

**能不能把 NPU 依赖写进 requirements / pyproject**

不能只靠把版本写进文件，原因有三点：

- **PR 作业不读取仓库里的依赖文件。** NPU 工作流直接使用预构建镜像（如 `e2e_ppo_trainer_megatron_sglang_ascend.yml:66-67` 的 `latest-sglang-a3-ubuntu`），容器里只执行 `pip install --no-deps --no-build-isolation -e .` 安装被测代码（`:103, 200`）；没有任何 PR 工作流安装 `requirements-npu.txt`。镜像只在 push 到 main、每日定时或手动触发时构建（`docker-build-ascend-sglang-a3.yml:4-13`），`docker/ascend/**` 的改动不触发 PR 检查。现在改 `requirements-npu.txt` 不会改变 PR 作业的环境。
- **大部分依赖不是 pip requirements 能表达的。** CANN 基础镜像按 CANN 版本和 A2/A3/A5 分开（`Dockerfile.ascend.sglang_9.1.0_a3:2`）；SGLang 在 NPU 上要克隆 v1.0.0 源码、把 `python/pyproject.toml` 换成 `python/pyproject_npu.toml`，再配 `torch-npu==2.10.0.post7` 安装（`:29,50,53`）；`sgl-kernel-npu` 是按 torch / Python / CANN / 硬件组合发布的预编译 zip（`:66`），另有 `mfcli kernel install --soc-version A3`（`:55`）；`requirements-npu.txt:23` 固定的 `triton-ascend==3.2.2` 装完还要被覆盖为 3.6.0.post2（`:112-113`）；34 个 Dockerfile 中有 26 个包含源码编译；vLLM 和 SGLang 两条路线的 torch、transformers 版本不同，却共用一个 `requirements-npu.txt`。
- **上游有意把 uv 锁文件限定为 GPU。** `docs/start/install.rst:60-61` 写明 Ascend NPU 不在 uv 工作流内；`tests/special_sanity/check_uv_gpu_only.py:17-19` 的理由是 `uv.lock` 只解析 CUDA 后端，`vllm-ascend`、`sglang-ascend`、`mindspeed` 无法从锁文件获得；`pyproject.toml` 的 13 个 extras 没有 NPU，Ascend 工作流设置 `VERL_USE_UV: 0`。

SGLang 1.0.0 的案例说明，问题不在“用镜像”本身，而在镜像版本和代码版本不在同一个 PR 里对齐。可行的方向：把每条路线的 Python 包精确版本从 Dockerfile 抽成仓库里的清单（按 vLLM / SGLang 分开）；把清单和 `docker/ascend/**` 加入 PR 路径过滤，在 PR 上构建受影响镜像或在现有镜像上补装变化的包，并校验镜像里的实际版本与清单一致；长期为 NPU 包建 wheel 索引和锁文件，锁的是 GPU 到 NPU 映射后的版本，而不是直接共用 GPU 的锁。详细分析见 `notes/deps.md` 第 2.6 节。

### 3.3 发布管理

**Docker 镜像（NPU 领先）**

- NPU 镜像由仓库内的 6 个工作流构建，同时提供 amd64 和 arm64 两种架构，发布到 `quay.io/ascend/verl`。v0.8.0、v0.9.1、v0.10.0 都有带版本号的镜像标签，覆盖 910b、A3 和 950 三种设备，例如 `v0.10.0-cann9.2.1-torch_npu2.10.0.post7-a3-ubuntu22.04-py3.12-vllm`。
- 不足之处有两条。版本固定的 Dockerfile 在 release 之后才提交：v0.7.1 晚 24 天，v0.8.0 晚 24 天，v0.9.1 晚 9 天，v0.10.0 晚 4 天，滞后在缩短。镜像命名规则改过三次，`docker/ascend/` 下累计已有 36 个 Dockerfile。
- GPU 镜像不在仓库内构建。Docker Hub 的 `verlai/verl` 共 154 个标签，按推理引擎和框架版本命名（如 `uv.cu130.dev5`）。只有 verl 0.4 到 0.6 时期的旧标签带有 verl 的版本号，v0.7 之后的 release 没有对应的镜像标签。

**PyPI 包与 wheel（对等）**

两侧使用同一个 PyPI 包，包本身不区分硬件。`verl-wheelhouse` 只提供 CUDA 的预编译包，按 torch 版本组织，没有 NPU 的对应物。

**发布分支与补丁流程**

- 远端有 7 个发布分支：`release/v0.6.1`、`release/v0.7.0`、`release/v0.7.1`、`release/v0.8.0`、`release/v0.9.0`、`release/v0.9.1` 和 `release/v0.10.0`，另有更早的 `v0.2.x` 到 `v0.6.x` 分支。
- 打完 tag 之后，发布分支上又回合了 80 个提交，其中 48 个与 NPU 有关，占 60%。这些修复都没有产生新的补丁版本。例如 v0.8.0 分支有 44 个后续提交，但没有 v0.8.1。
- v0.10.0 之后，main 分支又新增 104 个提交，其中 44 个与 NPU 有关；发布分支上新增 6 个，其中 5 个与 NPU 有关。

**Release notes 的结构**

- release notes 里没有固定的 NPU 小节，小节名称每个版本都不同。
- v0.9.0 起，NPU 与 TPU、AMD ROCm 并列出现在同一个硬件小节里。v0.10.0 有单独的 Huawei Ascend NPU 段落。

**Recipe 的版本管理**

两个 recipe 仓库都没有 tag 和 release。GPU 的 recipe 仓库是主仓的子模块，但固定点从 2026-04-20 起没有更新，之后的 53 个提交没有进入任何 release。NPU 的 recipe 仓库只通过 URL 引用，见 3.8 节。

### 3.4 PR 流水线

**触发方式不同**

| 项目 | GPU | 昇腾 NPU |
| --- | --- | --- |
| PR 触发 | 每个测试工作流自带 `pull_request` 和 `push` 触发，目标分支是 `main` 和 `v0.*`，路径过滤写在各自文件里 | main 上 14 个测试工作流只声明 `workflow_call`，由 `precision-test-npu.yml` 在 PR 上统一路由（#8947，2026-12-04 起） |
| 合入后 | `push` 触发，测试重跑 | 没有 `push` 触发，测试不重跑 |
| 最新 release 中的状态 | 同上 | v0.10.0 里 22 个 Ascend 工作流中有 14 个由 PR 直接触发，测试类工作流同样没有 `push` 触发 |
| 运行器 | 火山引擎的弹性 GPU 机，默认 8 卡 L20 | 自托管 A3 机器，有 2、4、8、16 卡几种规格 |
| 运行器覆盖的硬件代际 | NVIDIA GPU | 只有 A3。A2 和 950 没有任何测试运行器 |
| 被测环境 | `uv.lock` | 浮动标签的镜像，加各工作流自己固定的版本 |

代码合入之后，GPU 的测试会重跑，NPU 的测试不会。NPU 的问题要等到每日 nightly 才能发现，而 nightly 目前大部分时间处于失败状态（见 3.5 节）。

**成对工作流的内容差异**

main 上有 13 对 GPU 与 Ascend 成对的工作流。NPU 侧的测试内容多数是 GPU 侧的子集：

| GPU 工作流 | GPU 有而 NPU 没有的测试内容 |
| --- | --- |
| `gpu_unit_tests.yml` | `tests/checkpoint_engine` 下的通用测试、`test_ray_collectives.py`、`test_rvdz.py` 等 |
| `model.yml` | flash-attn 2.5.8 与最新版的版本对照 |
| `vllm.yml` | vLLM 的 CPU 单测，Continuous Token 的 agent loop，prefix cache 版本化测试，rank-local 张量并行切片测试 |
| `sgl.yml` | SGLang 的 score-centering 测试，ServerAdapter 加 checkpoint engine 的测试 |
| `reward_model_vllm.yml` | V1 colocate_async 加 disRM 的端到端训练 |
| `e2e_ppo_trainer_megatron_vllm.yml` | Megatron-Bridge 的预加载、保存、恢复和 LoRA，学习率调度器，FP8 rollout，Megatron 与 FSDP 混合 |
| `e2e_ppo_trainer_megatron_vllm_2.yml` | MoE 专家并行加融合算子，FP8 rollout，Megatron-Bridge LoRA，FSDP 断点恢复，GRPO LoRA 的三个变体与合并，VLM LoRA |
| `e2e_ppo_trainer_megatron_sglang.yml` | FP8 rollout |
| `e2e_ppo_trainer_megatron_sglang_2.yml` | torch 融合算子和 Triton 融合算子两个变体 |
| `e2e_sft_llm.yml` | Liger Kernel，TileLang 覆盖 |

其中 GRPO LoRA、LoRA 合并和 VLM LoRA 的步骤在 NPU 侧是被注释掉的（`e2e_ppo_trainer_megatron_vllm_2_ascend.yml:140-155`、`:243-252`）。VeOmni、V1 separate async 和 SGLang 奖励模型这三对的步骤数一致。

有 4 个 GPU 的 PR 测试工作流没有 NPU 对应版本：

- `e2e_ppo_trainer_torchtitan_vllm.yml`：TorchTitan 训练后端。
- `e2e_sft_vlm.yml`：多模态 SFT 的跨引擎测试。
- `e2e_v1_separate_async_opd.yml`：多教师 OPD 的异步训练。
- `e2e_ppo_grpo_trainer_trtllm.yml`：TRT-LLM。这是 NVIDIA 的专属引擎，没有 NPU 版本属于合理情况。

**用例数量与看护效果**

按静态计数，PR 阶段 GPU 运行 1,189 个 pytest 测试函数和 65 个端到端执行项，NPU 运行 894 个和 34 个。13 对成对工作流中，3 对内容一致，1 对测试文件相同但配置不同，1 对没有相同的场景，其余 8 对 NPU 侧是 GPU 的子集。数量受测试写法影响，也不扣除运行时跳过，不能单独用来判断看护的好坏。按实际效果分维度对比如下：

| 维度 | GPU | 昇腾 NPU | 对比结果 |
| --- | --- | --- | --- |
| 测试规模 | 1,189 个测试函数，65 个端到端执行项 | 894 个测试函数，34 个端到端执行项 | NPU 约为 GPU 的 75% 和 52% |
| 场景类型 | 20 类 | 15 类 | GPU 多 7 类，NPU 多 2 类 |
| 模型系列 | 8 个 | 8 个 | 持平 |
| 真实权重模型规模 | 最大 8B | 最大 35B-A3B | NPU 领先 |
| 检查严格程度 | SFT 跨引擎对照比对结果 | 只验证不报错 | GPU 更严格 |
| 合入后回归 | 每次 push 到 main 都重跑 | 每天 3 次定时 nightly | GPU 针对每次提交，NPU 只针对当天的 main |
| 回归通过率（2026-11-07 至 12-22） | 端到端工作流 76%，不含取消为 89% | 主 nightly 19% | GPU 更高，两侧口径不同 |
| 测试硬件 | L20，每个作业 8 卡 | A3，每个作业 16、8、4 或 2 卡 | NPU 声明支持的 A2、A5 没有测试 |

- **基座模型系列覆盖持平。** PR 阶段的端到端用例在两侧各覆盖 8 个模型系列。GPU 独有 Qwen2.5-VL，NPU 独有 Qwen3.5-MoE。DeepSeek-V3/V4、gpt-oss、GLM、Kimi 等系列两侧都没有覆盖。昇腾支持表列了 25 个模型，PR 测试只运行了其中 4 个。
- **场景类型 NPU 较少。** GPU 覆盖 20 类，NPU 覆盖 15 类。NPU 缺 FP8 rollout、两类 Megatron-Bridge、融合算子变体、TorchTitan、TRT-LLM 和多教师蒸馏；多出 MindSpeed 和 FSDP-Turbo 两类训练后端。
- **两侧的矩阵都很稀疏。** 功能类场景基本只在一个 0.5B 或 0.6B 的小模型上验证，大模型只各有基础训练场景。

逐个工作流的作用、逐对用例数和场景类型与模型的对应关系见 `notes/pr-pipeline.md` 4.3 至 4.7 节。

**路径规则**

- 规则写在 `scripts/ci/coverage/pr_paths.json`。多数规则与 GPU 相同。
- NPU 的 14 个工作流里，只有 3 个的路径规则包含 `requirements-npu.txt`。
- `e2e_ppo_trainer_megatron_vllm_ascend.yml` 和 `e2e_v1_separate_async_ascend.yml` 的规则不包含通用的 `**/*.py`，范围比 GPU 对应工作流窄。

**PR 运行需要批准**

抽样最近 100 到 300 条 PR 事件运行，两侧处于“等待批准”状态的都在七成以上。这是仓库对 PR 运行的统一设置，与硬件无关。

**执行效率与实际执行量**

两侧 PR 的失败运行都混杂大量 fork PR 未获批产生的 0-job `failure`，下表“实际执行”和“执行成功率”按有 job 的抽样比例推算，是〔推断〕值，不是精确统计。

| 指标 | GPU（L20） | 昇腾 NPU（A3） |
| --- | --- | --- |
| 成功运行墙钟中位数 | 约 51 分钟 | 约 33 分钟 |
| 单作业运行时长中位数（抽样） | 约 11 分钟 | 约 20 分钟 |
| 作业超时 | 20 至 60 分钟 | 普通 60 至 160 分钟，覆盖率模式更长 |
| 排队抽样 | 弹性机；成功样本测试 job 创建到开始中位约 25 分钟、p90 约 148 分钟 | 自托管 A3；成功样本中位约 11 分钟、p90 约 126 分钟；失败样本中位 67 分钟、p90 1,082 分钟 |
| 已执行运行成功率 | 约 66% | 约 54% |
| 每天实际执行的 PR 运行 | 约 144 次 | 约 139 次 |
| 每天成功运行的 PR 运行 | 约 94 次（16 个测试工作流，不含 TRT-LLM） | 约 74 次（14 个测试工作流） |

GPU 覆盖的测试文件更多（110 对 85）、单作业更快；NPU 单次成功墙钟更短主要是因为每个工作流里运行的步骤更少，它的单作业更慢、超时更长、排队尾部更严重。两侧 PR 阶段每天实际执行的运行次数接近，GPU 的成功运行数明显更多。详细口径见 `notes/pr-pipeline.md` 9.4 节。

**NPU 领先的方面**

- **基于覆盖率的测试选择**。`coverage-collection-npu.yml` 每天带覆盖率运行 14 个工作流，PR 路由会参考这份覆盖率数据。这个机制在 #8947 引入，目前只在 main 上，还没有进入 release。GPU 侧没有对应机制。不过实际效果目前有限：用 #9467 当时的完整基线 map 核对，12 个宽路径规则工作流的覆盖文件只有 0 至 3 个不在自身路径规则内，只有 `e2e_ppo_trainer_megatron_vllm_ascend.yml`（102/131）和 `e2e_v1_separate_async_ascend.yml`（75/126）两个窄规则工作流有大量补漏空间；而且最终选择是路径规则与覆盖率推荐的并集，覆盖率只能增加不能取消路径规则命中的工作流。抽查的 14 条路由记录中，没有出现覆盖率新增可路由工作流的情况。详见 `notes/pr-pipeline.md` 2.6 节。
- **更大的规模**。NPU 用例使用 16 卡节点，覆盖 Qwen3.5-35B 的 Megatron GRPO。GPU 的 PR 测试都是 8 卡 L20。
- **更多并行配置**。`model_ascend.yml` 覆盖 1、2、4、8 卡四种配置。

### 3.5 nightly 流水线与稳定性

**GPU 侧没有定时测试任务**

main 上 16 个带定时触发的工作流里，12 个是 NPU 的，1 个是 TPU 的，3 个与硬件无关。GPU 的端到端测试只在 PR 和合入 main 时触发。按工作流首次加入的版本核对，历史上也没有 GPU 的定时测试工作流。

**运行历史（2026-11-07 至 2026-12-22）**

| 工作流 | 运行次数 | 成功 | 失败 | 取消 | 成功率 |
| --- | --- | --- | --- | --- | --- |
| `nightly_ascend.yml`（NPU 主 nightly） | 135 | 26 | 106 | 3 | 19% |
| `nightly_ascend_multinode.yml`（已被替换） | 37 | 0 | 32 | 5 | 0% |
| `nightly_ascend_glm52_top16_experts_multinode.yml` | 8 | 0 | 8 | 0 | 0% |
| `docker-build-ascend-sglang-a2.yml` | 45 | 6 | 39 | 0 | 13% |
| `docker-build-ascend-sglang-a3.yml` | 45 | 6 | 39 | 0 | 13% |
| `docker-build-ascend-a2.yml` | 45 | 37 | 8 | 0 | 82% |
| `coverage-collection-npu.yml` | 18 | 11 | 7 | 0 | 61% |
| GPU 合入 main 后的 10 个端到端工作流合计 | 1376 | 1042 | 124 | 203 | 76%（不含取消为 89%） |

要点：

- **NPU 主 nightly 长期失败**。按 UTC 时段拆分，17 点时段 45 次运行零成功。2026-12-01 到 12-14 连续 14 天三个时段全部失败。
- **两个多机 nightly 从未成功**，合计 45 次运行全部失败。Kimi-K3 多机 nightly 的定时触发是 2026-12-22 才加入的，还没有运行记录。
- **SGLang 镜像的每日构建成功率只有 13%**。A2 和 A3 两个构建工作流各 45 次中失败 39 次。

最近一个月（2026-11-23 至 2026-12-22）的定时任务成功率、GPU 合入 main 之后的运行情况，以及 NPU 失败原因的逐项分类，见补充报告 `verl-guardianship-and-failures.md`。近一个月 NPU 主 nightly 的成功率是 21%。定时任务的 162 个失败或取消的作业中，基线检查不达标占 38%，运行环境缺少组件或版本不兼容占 33%，代码或依赖的缺陷占 7%。

**失败停在哪里**

抽样 63 次 NPU 主 nightly 的运行，96 次 job 失败中有 60 次停在基线检查步骤，36 次停在训练步骤。查看的 5 份基线检查失败日志中，有 3 份的吞吐和耗时其实优于基线，是因为精度指标偏离基线而被判失败。

**回归判定机制**

| 项目 | GPU | 昇腾 NPU |
| --- | --- | --- |
| 通过标准 | 进程退出码为 0 | 7 个 job 只看退出码；另外 5 个 job 和 1 个多机任务要做基线检查 |
| 指标断言 | main 上没有 | 内存超出基线 1 GB 以上失败；吞吐下降超过 5% 失败；单步耗时上升超过 5% 失败；两个精度指标超出阈值失败 |
| 基线来源 | 不适用 | `verl-ascend-recipe` 仓库的 `baseline/a3/nightly_log/` 目录 |
| 基线是否锁定版本 | 不适用 | 否。运行时从该仓库 `main` 分支的最新内容下载（`nightly_ascend.yml:48`） |

NPU 的 nightly 有量化的回归门禁，这一点领先于 GPU。但门禁依赖手工维护且没有锁定版本的基线，基线一旦过期，性能正常的运行也会被判失败。目前的低成功率使这个门禁多数时间给不出有效信号。

**其他问题**

- nightly 的镜像使用 `latest-*` 浮动标签，运行环境没有完全锁定。镜像的更新机制和一次镜像滞后引起的问题，见 3.2 节的案例。
- `nightly_ascend.yml` 没有 `concurrency` 配置，相邻两个时段的任务在时间上会重叠。抽样中排队时间的中位数为 0 分钟，没有看到实际排队。
- nightly 失败没有通知，也不归档日志。

### 3.6 测试覆盖范围

`tests/` 下共有 300 个测试文件，其中 176 个是只在 CPU 类 CI 上运行的 `_on_cpu.py` 文件。

| 指标 | GPU | 昇腾 NPU |
| --- | --- | --- |
| 单元测试工作流扫描到的测试文件 | 59 | 46（16 卡任务 38 个，2 卡任务 8 个） |
| 合并所有 CI 入口后会运行的测试文件 | 110 | 85 |
| 两侧都运行的测试文件 | 81 | 81 |
| 只在一侧运行的测试文件 | 29 | 4 |
| 不被任何 CI 入口引用的测试文件 | 22 | 22 |

只在 GPU CI 上运行的 29 个文件分两类：

- **13 个是硬件或引擎专属，NPU 不运行是合理的**。TRT-LLM 测试 5 个。量化测试 7 个，它们的跳过条件写明需要 NVIDIA GPU 或 950 系列的 NPU，而 NPU CI 只有 A3。NVTX 测试 1 个。
- **16 个是通用逻辑，但 NPU CI 没有运行**。包括 `tests/checkpoint_engine` 下的 4 个文件、`test_ray_collectives.py`、`test_rvdz.py`、`test_optimizer_offload_and_load.py`、SGLang 的 score-centering 测试和 2 个 vLLM 回归测试。其中 `test_correctness_on_gpu.py` 和 `test_sharded_p2p_on_gpu.py` 的代码已经考虑了 NPU，只是没有被安排运行。

其他发现：

- **两个 NPU 测试长期被跳过**。`tests/checkpoint_engine/test_correctness_on_npu.py` 的 3 个测试中，有 2 个带着 “temporary skip since our ci environment is not ready” 的标记，从 2026 年 2、3 月起一直没有恢复。
- **为 950 编写的测试没有运行器**。量化相关的 7 个测试声明支持 950 系列，但 main 上没有 A5 的测试运行器。
- **A2 的测试在 2026-09-18 被移除**。#7743 把 Ascend CI 的运行器标签从 `linux-aarch64-a2b3-8` 全部换成了 A3。
- **最近的一个缺口**。2026-12-08 的 #8899 只把 `test_sglang_score_centering.py` 加进了 GPU 工作流。
- **NPU 的 SFT 跨引擎对照不比对结果**。GPU 的 `tests/special_e2e/sft/test_sft_engine_all.sh` 在 8 组引擎配置上训练后调用 `compare_sft_engine_results.py` 比对结果。NPU 的 `e2e_sft_llm_ascend.yml:157-180` 运行 6 组配置，没有调用比对脚本，使用的模型也不同（Qwen2.5-0.5B 对 Qwen3-0.6B）。
- **通用文档没有覆盖 NPU 单元测试**。`tests/README.md:27-28` 只列出了 CPU 和 GPU 的单元测试工作流。`docs/ascend_tutorial/*/contribution_guide/ascend_ci_guide.rst:94` 把 A2 的运行器标签写成本项目的自托管运行器标签，而 main 上的 NPU 运行器都是 A3。
- **历史**。`npu_unit_tests.yml` 在 2026-01-05 加入（#4626），比 GPU 的单元测试工作流晚约 7 个月。NPU 扫描的文件数从 v0.7.1 的 33 个增加到 main 的 46 个，同期 GPU 从 39 个增加到 59 个。

### 3.7 模型、算法、后端与功能支持

**对等的部分**

- FSDP、FSDP2、Megatron、VeOmni 四个训练后端都有 NPU 的端到端 CI。
- vLLM 和 SGLang 两个推理引擎都有 NPU 的 CI，包括多模态、agent loop、奖励模型和 V1 separate async 的测试。
- 多轮对话、工具调用和 SFT LoRA 在两侧都有 CI。
- 线性交叉熵算子，以及 FP8 和 FP4 的 QAT 算子，都有 NPU 实现。

**NPU 支持表**

`docs/ascend_tutorial/zh/model_support/model_and_algorithm_support.md` 共 47 行，硬件列的分布如下：

| 硬件 | 行数 |
| --- | --- |
| A2 和 A3 都支持 | 29 |
| 仅 A3 | 9 |
| 仅 A2 | 5 |
| 仅 950 系列 | 2 |
| 未标明 | 2 |

34 行标称支持 A2，但仓库内的 NPU CI 全部运行在 A3 上，A2 的支持只有文档声明。这张表最后更新于 2026-09-21，缺少 17 和 24 两个编号，镜像链接一列全部为空。CI 实际验证过的 Moonlight-16B、Kimi-K3 和 GLM-5.2 没有收录。

**功能层面的差距**

| 功能 | GPU CI | 昇腾 NPU | 证据 |
| --- | --- | --- | --- |
| RL 中的 LoRA | GRPO LoRA、LoRA 合并、Megatron LoRA、VLM LoRA 都有端到端测试 | 对应步骤被注释掉，只有单元级的 LoRA 合并测试 | `e2e_ppo_trainer_megatron_vllm_2_ascend.yml:140-155` |
| FP8 rollout | 有 | 没有 | `e2e_ppo_trainer_megatron_vllm.yml:208` |
| NVFP4 QAT | 有 | 算子只接受 CUDA 张量 | `verl/workers/qat/kernel/nvfp4.py:212` |
| MXFP8 | 没有 CI | 只有示例，没有 CI。示例开头写明 PR #8287 之后主分支的权重同步失败，需要回退到指定提交 | `examples/ascend_extras/low_precision/run_qwen3_30b_mxfp8_megatron.sh:4-13` |
| TorchTitan 后端 | 有端到端 CI | 代码声明支持 NPU，但没有 CI、示例和文档 | `verl/workers/engine/torchtitan/transformer_impl.py:764` |
| 多模态 SFT | 有（`e2e_sft_vlm.yml`） | 没有对应工作流 | `.github/workflows/e2e_sft_vlm.yml` |
| TRT-LLM | 有 | 不可用，这是 NVIDIA 的专属引擎 | `.github/workflows/e2e_ppo_grpo_trainer_trtllm.yml` |
| vLLM sleep level 2 | 默认使用 | 固定为 level 1，注释写明 vllm-ascend 暂不支持 level 2 | `verl/workers/rollout/vllm/vllm_rollout.py:44-45` |
| PD 分离 | 两侧都没有端到端 CI | vLLM 的 PD 只支持 mooncake 传输后端；SGLang 的 PD 有断言，写明未在 NPU 上验证 | `verl/workers/rollout/vllm/vllm_pd_replica.py:114-119`；`verl/workers/rollout/sglang/sglang_pd_replica.py:99` |
| 异步 rollout 的专项测试 | Continuous Token、salted KV cache、score centering | 没有 NPU 的 PR 级测试 | `vllm.yml:143-156`；`sgl.yml:142` |
| Liger Kernel | SFT 中有一步 | 没有。开启 `use_liger` 时会跳过 FSDP 的 NPU 补丁 | `verl/workers/engine/fsdp/utils/fsdp_utils.py:1249-1251` |
| NUMA 绑核 | 有 | 跳过，注释说明 CI 镜像缺少 `libnuma` | `verl/utils/distributed/distributed.py:36-39` |

关于 MXFP8：示例中的说明在 main 上仍然存在。之后有 #9109 等与 Ascend MXFP8 相关的提交，但是否已经修复这处回归〔未能核实〕。

**NPU 专用的算子补丁**

- FSDP 后端的 `verl/workers/engine/fsdp/models/npu_patch.py` 为 9 个模型家族替换了 Hugging Face 的 forward 实现。其中 Qwen3-Next 的一处变通办法要求 Transformers 版本精确等于 5.10.4，并对 Hugging Face 源码做哈希校验（第 405 到 431 行）。
- vLLM rollout 的 `verl/workers/rollout/vllm/patch/npu_patch.py` 在导入时自动应用，内容包括 DeepSeek-V4 权重名转换、vLLM 0.30 的调度和 RoPE 补丁。
- 这些补丁依赖 Transformers 和 vLLM 的内部实现，上游版本变化时需要同步维护。〔推断〕

**平台抽象层**

`PlatformNPU` 的 `nvtx_range`、`profiler_start`、`profiler_stop` 是空操作，`cudart()` 返回 `None`（`verl/plugin/platform/platform_npu.py:239-256`）。没有发现抛出 `NotImplementedError` 的方法。NPU 上的 IPC 权重共享需要满足驱动、CANN 版本或 A5 硬件的条件（`platform_npu.py:175-189`），GPU 上固定可用。

**NPU 领先的方面**

- **模型规模**。NPU CI 用真实权重验证了 Qwen3-8B、Qwen3-30B-A3B、Qwen3.5-35B-A3B、Qwen3-VL-8B 和 Moonlight-16B-A3B。GPU 公开 CI 使用的真实权重模型不超过 2B。
- **多机验证**。NPU 有 GLM-5.2 和 Kimi-K3 的多机 nightly。仓库内没有 GPU 的多机工作流。
- **独有后端**。MindSpeed 引擎和 FSDPTurbo 只有 NPU 的 CI。
- **独有工具和文档**。覆盖率采集、精度测试入口、精度对齐指南、性能调优指南和模型迁移指南。

### 3.8 recipe

GPU 的 recipe 在 `verl-project/verl-recipe`，NPU 的 recipe 在 `verl-project/verl-ascend-recipe`。

| 项目 | GPU：`verl-recipe` | NPU：`verl-ascend-recipe` |
| --- | --- | --- |
| 创建时间 | 2025-11-25 | 2026-05-11 |
| 提交数 | 101 | 422 |
| recipe 目录数 | 39 | 28，另有 `baseline` 和 `tests` 两个目录 |
| tag 与 release | 没有 | 没有 |
| 与主仓的关系 | 子模块，固定到具体提交 | 只通过 URL 引用，指向 `main` 分支 |
| 独立作者数 | 57 | 62 |
| PR 合入耗时中位数 | 47 小时 | 13 小时 |
| PR 级单元测试 | 只在 `verl_tinker` 目录变更时运行 | 每个 PR 都运行 `tests/` 等目录下的测试 |

**对应关系**

- 两边同名的目录只有 3 个：`dapo`、`retool`、`low_precision`。GPU 的 `r1` 对应 NPU 的 `r1_ascend`。
- GPU 仓库有 35 个目录在 NPU 仓库里没有对应，多数是研究型算法的 recipe，例如 `prime`、`spin`、`spo`、`gkd`。这只说明没有 NPU 的 recipe 或验证记录，不等于这些算法在 NPU 上不能运行。
- NPU 仓库有 24 个独有的目录，例如 `Kimi-K3`、`GLM5`、`opd`、`pd_disaggregation`、`sft`。
- 同名的 `low_precision` 目录在两边内容完全不同。GPU 侧是 FP8 rollout，NPU 侧是 MXFP8 低精度训练。

**NPU 的 recipe 分散在两个仓库**

- GPU 仓库里仍有 22 个文件名带 `npu` 或 `ascend` 的文件，其中 14 个在 `dapo/` 目录下。
- 两份 DAPO recipe 已经分叉。两边有 43 个同名文件，其中 16 个内容不同。12 个 NPU 脚本在 GPU 仓库的最后修改时间是 2026-09-14，在 NPU 仓库停在 2026-05-20。NPU 仓库里 `dapo_ray_trainer.py` 的修改则比 GPU 仓库新。
- 昇腾模型支持表的前 22 行链接的是 GPU 仓库里的 NPU 脚本。读者需要跨两个仓库查找。

**版本固定**

- NPU 仓库的 28 个 recipe 目录中，只有 16 个带 `REQUIRED_VERL.txt`。README 写的是每个目录都有。
- 主仓对 NPU 仓库的引用是浮动的。nightly 的基线和 Kimi-K3 的补丁都取该仓库 `main` 分支的最新内容，所以某个 verl release 对应的 NPU recipe 无法从 release tag 复现。

**NPU 领先的方面**

- NPU 仓库有 nightly 回归基线目录，GPU 仓库没有。
- NPU 仓库的 PR 合入更快，积压的 PR 更新。
- NPU 仓库的 PR 级单元测试覆盖面更大。

#### 按实际内容看的覆盖范围

上面的对照按目录和仓库归属统计。按每个 recipe 的 README 和启动脚本里实际指定的算法、训练后端、推理引擎、模型和规模重新归类后，有两点与按目录看的结论不同：

- **recipe 放在哪个仓库与硬件不一致。** `verl-recipe` 里的 `async_flow`、`dance_grpo`、`tpr` 三个 recipe 实际面向昇腾（脚本设 `trainer.device=npu`、依赖 HCCL/CANN，`tpr` 的说明要求 Ascend NPU 栈）；`fully_async_policy` 的 5 个昇腾启动脚本（GLM5.2 32 节点、Qwen3-235B-A22B、Qwen3-30B-A3B、Qwen3-VL 8B/30B）和 `one_step_off_policy` 的昇腾脚本也在 `verl-recipe`。反过来 `verl-ascend-recipe` 的 `dapo`、`retool` 是 2026-05 从通用仓库拷来的旧快照，`retool` 只有 SFT 脚本设了 `device=npu`，RL 脚本没有做昇腾适配。
- **核心算法的 NPU 覆盖主要在主仓 `examples/`。** 主仓的算法示例大多用同一个脚本、通过 `DEVICE=gpu|npu` 切换硬件（`grpo_trainer` 的 48 个脚本中 42 个带这个开关，ppo、gspo、cispo、dppo、gdpo、gmpo、gpg、remax、rloo、reinforce++、sapo、mtp 的示例都带），两边共用；`examples/ascend_extras/` 另有 11 个昇腾专用脚本。

按能力对齐后的覆盖情况：

| 能力 | GPU 侧实际覆盖 | NPU 侧实际覆盖 |
| --- | --- | --- |
| 基础 RL 与算法变体 | 主仓 examples（`DEVICE` 开关）；`verl-recipe` 另有 DAPO、PRIME、SPIN、SPPO、SPO、GVPO、FlowRL、FAPO、ECHO、Entropy、GKD、TMax、R1、partial_rollout | 主仓 examples；`verl-ascend-recipe` 另有 DAPO（含 DeepSeek-V3 671B）、R1、DPPO、True On-Policy、GPG、Muon、SAPO、GMPO、GDPO、CISPO、ReMax、OPD、MOPD、Reinforce++、Router Replay、LoRA-RL、MTP |
| 大模型 / MoE | DAPO 671B（64 节点×8）、Qwen3-235B、Qwen3.5-397B（TPU）、Qwen3-30B-A3B | DeepSeek-V3-Base 671B（16×16 NPU）、DeepSeek-V4-Flash、GLM5/GLM5.1（32 节点×16）、Kimi-K3、Qwen3.5-397B、Qwen3-235B-A22B、Qwen3.8-Flash-Next、Qwen3.5-35B-A3B |
| 训练后端 | FSDP/FSDP2、Megatron（+Megatron-Bridge）、VeOmni、TorchTitan（TPU） | Megatron+MindSpeed、FSDP/FSDP2、FSDPTurbo、VeOmni、MindSpeed-MM |
| 推理引擎 | vLLM、SGLang、TRT-LLM、Dynamo | vLLM-Ascend、SGLang-Ascend；没有 TRT-LLM、Dynamo |
| 异步 / off-policy | fully_async_policy、one_step_off_policy、async_flow、partial_rollout、reward_queue | 同一批目录里的昇腾启动脚本（在 `verl-recipe`），以及 `verl-ascend-recipe` 的 rollout_elastic、fault_recover |
| 投机解码 / MTP | specRL（HistoSpec、MTP/DFlash drafter，Qwen3.5-9B/35B-A3B） | adaptive_spec（Qwen3.5-9B）、MiMo-7B-RL MTP |
| 低精度 | FP8（端到端 / 仅 rollout；Megatron+vLLM/TRT-LLM）、NVFP4 W4A16 QAT | MXFP8 GRPO（Megatron+MindSpeed、FSDPTurbo）、INT8 W8A8 在线量化（Flash-RL） |
| Agent / 多轮 / 工具 | ReTool、CollabLLM、DeepEyes（视觉工具）、InfiGUI-G1（GUI）、LangGraph、NeMo Gym、Atropos、DeepSWE、TMax、Dynamo 接入 | Uni-Agent（Claude Code SWE-Rebench、KASandbox、AgentENV VPN）、DR.Kernel（Triton 核生成 RL）、Triton 核生成 SFT、dapo_predictor |
| 视觉 / 多模态 / 生成模型 | DeepEyes、InfiGUI-G1、MiniCPM-o、Qwen3-VL GEO3K；dance_grpo（面向昇腾） | Kimi-K3、MindSpeed-MM、OPD（Qwen3-VL-2B）、Qwen3-VL-30B、Qwen3.8-Flash-Next GEO3K、Ascend 950 的 MiniMax H3 图像 DiffusionNFT LoRA 与 Qwen3-30B-A3B |
| 奖励模型 | genrm_remote、FAPO（GenRM）、rep_exp（学到的 RM） | 没有使用 reward_model 服务或学习型 RM 的 recipe，都是规则奖励 |
| 容错 / 稳定性 | 没有专门的故障恢复 recipe | rollout_elastic、fault_recover、True On-Policy、router replay |
| 生态集成 | verl_tinker（Tinker 兼容 API）、Dynamo、Atropos、NeMo Gym、LangGraph | Uni-Agent/Claude Code、KASandbox、AgentENV VPN |

GPU 有、NPU 没有的：TRT-LLM 与 Dynamo 集成、Tinker 兼容接口、Atropos/NeMo Gym/LangGraph 等环境框架、GUI grounding、视觉工具、终端 agent、生成式奖励模型、TorchTitan、NVFP4 QAT，以及 SPIN、SPPO、SPO、GVPO、FlowRL、FAPO、ECHO、Entropy、GKD、PRIME 等论文复现 recipe。NPU 有、GPU 没有的：FSDPTurbo 与 MindSpeed-MM 后端、MXFP8 与 INT8 低精度、True On-Policy、Router Replay、DPPO、OPD/MOPD、adaptive_spec、dapo_predictor、rollout_elastic、fault_recover，以及 DeepSeek-V4-Flash、GLM5.1、Kimi-K3、Qwen3.8-Flash-Next、Ascend 950 这些模型示例。两边都有但方式不同：异步训练的 NPU 启动脚本在 `verl-recipe`；低精度 GPU 是 FP8/NVFP4、NPU 是 MXFP8/INT8；Agent 侧 GPU 的生态接入更广，NPU 集中在 SWE 编码与 Triton 核生成。另外并非每个目录都是可运行的训练配方：`pd_disaggregation` 只有安装脚本和 patch，`small_for_large` 只有裁剪与评估脚本，`Kimi-K3` 是 patch、Ray 启动脚本与说明。

依据是各 recipe 的 README 与启动脚本（`adv_estimator`、`strategy`、`rollout.name`、模型路径、数据、节点数），没有运行任何 recipe。明细见 `notes/recipes-docs.md` 第 1.9 节。verl-recipe 中每个 recipe 的用途、运行方式和昇腾支持证据见 `notes/verl-recipe-catalog.md`。

### 3.9 文档与 release notes 中的提及差距

#### Release notes

**NPU 的可见度在上升**

| 版本 | 发布日期 | 非空行数 | 提到 NPU 的行数 | 占比 |
| --- | --- | --- | --- | --- |
| v0.4.0 | 2025-06-06 | 60 | 0 | 0% |
| v0.4.1 | 2025-06-27 | 128 | 3 | 2.3% |
| v0.5.0 | 2025-07-23 | 167 | 3 | 1.8% |
| v0.6.0 | 2025-10-15 | 996 | 62 | 6.2% |
| v0.6.1 | 2025-11-14 | 183 | 13 | 7.1% |
| v0.7.0 | 2026-01-05 | 360 | 40 | 11.1% |
| v0.7.1 | 2026-03-16 | 442 | 51 | 11.5% |
| v0.8.0 | 2026-06-01 | 509 | 82 | 16.1% |
| v0.9.0 | 2026-08-14 | 431 | 70 | 16.2% |
| v0.9.1 | 2026-09-20 | 245 | 41 | 16.7% |
| v0.10.0 | 2026-12-03 | 383 | 93 | 24.3% |

统计方法是匹配含 npu、Ascend 或 昇腾 的行，不含空行。

**点名 GPU 或 GPU 专属组件、没有提 NPU，而 NPU 在该版本上支持的条目（已核实）**

| 版本 | 条目 | NPU 支持的证据 |
| --- | --- | --- |
| v0.4.0 | 整篇 release notes，包括 “Deployment and hardware” 一节。其中只有一句 “Enhancements to non-nvidia GPUs” | 该 tag 内已有 `e2e_ascend.yml`（#465，2025-03-04 加入）、`requirements-npu.txt`、Ascend 快速上手文档和 4 个带 npu 的测试文件。同一版本的 README 里没有 NPU 字样 |
| v0.6.0 | Highlights 的 Recipe、Newly Supported Models、Algorithm 小节只列了 GPU 侧的内容 | 同一版本的 What's Changed 里有 62 行 NPU 条目，例如 #3000、#3189、#2836、#2924 |
| v0.7.0 | Highlights 提到 Megatron-Bridge、LoRA、多模态等，没有 NPU | 同一版本的 What's Changed 里有 40 行 NPU 条目，例如 #3427、#4186、#4686 |
| v0.8.0 | “Up to 2x speedup in multimodal training with 128 GPUs” | 该 tag 的 `requirements-npu.txt` 已包含 TransferQueue，多模态的 NPU 测试脚本也已存在 |
| v0.9.0 | VeOmni 的 `pad_to_length` 分桶优化（#7272），文中只提 torch.compile、Triton、DeepGEMM | #7272 改动的是 VeOmni 的通用配置。该 tag 内有 `e2e_ppo_trainer_veomni_vllm_ascend.yml` |

v0.4.0 到 v0.7.0 的人工 Highlights 部分没有一行提到 NPU。NPU 第一次进入 Highlights 是 v0.7.1。

**疑似属于同一类、但没有拿到直接证据的条目**

- v0.6.0 的内存快照与可视化（#3099）。
- v0.7.1 的 “Separate model runner from training process and refit weights by cuda ipc”（#4280）。
- v0.9.0 的全异步动态资源调度（#6556）。
- v0.9.1 的 separate_async 把空闲训练 GPU 借给生成（#7373）。
- v0.9.1 的 Liger Kernel v0.8.2。NPU 对 Liger 的支持在 v0.8.0 已合入（#6244），但 v0.9.1 和 v0.10.0 的 Ascend Dockerfile 都没有安装 liger。
- v0.10.0 的 On-Policy Distillation 多项增强。NPU 仓库有 `opd` 目录，但它固定的 verl 版本是 `release/v0.8.0`。

**没有 NPU 性能数据**

全部 release notes 的 NPU 相关行里没有出现任何 NPU 上的性能数字。性能数据一律标注 H100、GB200、B300 等 NVIDIA 硬件。

**只适用于 NVIDIA、不提 NPU 属于合理情况的条目**

TRT-LLM、NVFP4、MXFP4、DeepEP、GB200 镜像、依赖 NVLink 的 `multi_sender` 等。这些是真实的能力差距，见 3.7 节。

#### 主线文档

| 位置 | 现状 | 说明 |
| --- | --- | --- |
| `README.md:116` | 全文只有这一行提到昇腾，在硬件支持列表里，而且只链接中文教程 | 影响：高 |
| `README.md:199-201` | 有 “AMD Support (ROCm Kernel)” 专节，没有昇腾的专节 | 影响：高 |
| `docs/start/install.rst` | 环境要求只写 CUDA。有 86 行的 AMD 安装节，没有昇腾安装节。昇腾只在 5 处顺带出现，指向 `docker/ascend/` | 影响：高。完整的昇腾安装文档在 `docs/ascend_tutorial/*/get_start/install_guidance.rst`，有 362 行 |
| `docs/start/quickstart.rst:20` | 硬件要求写的是 “至少 24 GB HBM 的 GPU”，全文没有昇腾字样 | 影响：中 |
| `docs/algo/baseline.md:17-67` | 算法基线表的硬件列只有 NVIDIA GPU（28 行）和 AMD MI300（2 行） | 影响：中。PPO、GRPO、DAPO、GSPO 在 NPU 上都有脚本或 nightly，但 NPU 上的分数没有公开 |
| `docs/start/multinode.rst:528-533` | 有 AMD 集群的小节，没有昇腾集群的小节 | 影响：中 |
| `docs/perf/device_tuning.rst:51-256` | 调优配置只列 H100 和 H800 | 影响：中 |
| `docs/index.rst:105-118` | 性能调优目录不含昇腾的性能文档 | 影响：中 |

主线文档共 104 个文件，其中提到昇腾的有 16 个，提到 AMD 的有 12 个，提到 NVIDIA 型号或厂商名的有 41 个。

**对等的部分**

- `docs/index.rst` 的 “Hardware Support” 一节同时列出了 AMD 和昇腾的教程。
- 昇腾教程的中英文版本是对等的。中文 25 个文件在英文侧全部存在，英文另有 1 个文件，各文件的更新日期一致。
- 昇腾教程的内容比较充足，中文和英文各 25 个文件左右。AMD 教程只有 3 个文件。

问题在于安装页和快速上手页没有把读者引导到昇腾教程。

**昇腾教程自身的问题**

- 中英文各有 3 个失效链接。`dockerfile_build_guidance.rst:115-116` 指向的两个 Dockerfile 实际文件名带 `_v0.9.1` 后缀。`model_and_algorithm_support.md:49` 指向 NPU 仓库里不存在的脚本。
- NPU recipe 仓库的 README 写“可以作为 verl 的子模块使用”，但给出的步骤是手工复制目录。README 列出的 `deepeyes` 在该仓库里不存在。

### 3.10 PR 合入把关

本节只统计上游主仓中目标分支为 main 的 3,360 个已合并 PR。另有 83 个 PR 直接合入发布分支，没有统计。

**合入规则**

- 仓库只有一个规则集 `protect-main`。它对 main 生效的规则只有“禁止删除”和“禁止非快进”两条，没有要求评审批准或状态检查的规则，也没有绕过名单。
- 经典分支保护的设置需要管理员权限才能读取。〔未能核实〕
- 其余 PR 中有 7.5% 在没有任何批准的情况下合入，说明评审批准至少不是对所有合入者强制生效的。

因此，“强制合入”在这里按现象统计：合入时没有任何有效的批准评审，或最后一个提交上存在结论为失败或超时的检查。

**分组**

| 组 | 数量 | 判定条件 |
| --- | --- | --- |
| NPU 为主 | 534 | 标题含 NPU、Ascend、CANN、MindSpeed 等词，或改动文件全部位于名称含 npu 或 ascend 的路径 |
| 顺带触及 NPU | 153 | 标题不含上述词，但部分改动文件位于 NPU 相关路径 |
| GPU 专属 | 82 | 标题含 CUDA、NVIDIA、H100、TRT-LLM、NCCL 等词 |
| 其余 | 2,591 | 以上都不满足 |

分组只看标题和文件路径。“其余”组中有 71 个 PR 的正文提到了 NPU 或 Ascend，所以 NPU 相关的数量是偏保守的估计。

**对比结果**

| 指标 | NPU 为主 | GPU 专属 | 其余 |
| --- | --- | --- | --- |
| 零批准合入 | 1.5%（8 个） | 13.4% | 7.5% |
| 本人合入自己提交的 PR | 3.0% | 13.4% | 16.3% |
| 从创建到合入的中位数 | 16.3 小时 | 19.4 小时 | 15.4 小时 |
| 带失败或超时检查合入 | 39.3%（136 个） | 62.2%（28 个） | 73.1%（433 个） |
| 零批准且带失败检查 | 1.7%（6 个） | 11.1% | 12.0% |

前三行统计全部历史。后两行只统计 2026-01-28 之后合入的 1,068 个 PR，其中 NPU 为主 346 个，GPU 专属 45 个，其余 592 个。GitHub 上只能查到这段时间的检查结果。

以 NPU 为主的 PR 在各项指标上都低于其他两组。去掉 7 位最活跃的合入者本人提交的 PR 之后，NPU 为主组的零批准合入比例是 0.4%，其余组是 3.5%。

**带失败检查合入的 136 个 NPU 为主 PR**

- **失败在合入时大多已经可见。** 108 个（79.4%）是在全部失败检查结束之后才合入的。最后一次失败到合入的中位间隔是 0.7 小时。
- **批准和合入通常由同一人完成。** 127 个 PR 的执行合入者本人就是批准人。执行合入者共 4 人，其中一人合入了 95 个。
- **多数失败不能用“当时这项检查大家都失败”来解释。** 91 个（66.9%）至少有一项失败检查，在合入前后 7 天内的其他 PR 上失败率低于 20%。
- **出现最多的失败检查**是标题格式检查（40 次）、VLM 的 Ascend 端到端测试（24 次）、`npu_unit_tests`（23 次）和 `vllm_ascend`（23 次）。
- **几乎没有人留下说明。** 136 个 PR 中只有 16 个有真人的评论。明确说明失败与改动无关的只有 #6777。
- **没有集中在版本发布前合入。** 被标记的 PR 中，合入后 7 天内有新版本的占 14.0%。全部 NPU 为主 PR 的这一比例是 13.3%。
- **纯文档的 PR 也带着失败的端到端检查合入**，共 13 个，失败的都是与文档无关的检查。

为什么在失败可见的情况下仍然合入，PR 页面上没有留下书面说明。〔未能核实〕

**2026 年 12 月带失败 NPU job 合入的 35 个 PR**

补充核对 2026-12-01 至 12-23 合入 main 的 129 个 PR：最终 head commit 上存在失败 NPU job 的有 35 个（27.1%），共 86 个失败 job 实例，另有 19 个被取消的 NPU job。逐条下载 71 个 workflow run 的完整日志核对根因：

同一批 PR 中，最终提交上带有失败 GPU job 的有 26 个（20.2%），共 53 个失败 job。GPU 侧没有镜像和依赖适配这一类失败：45.3% 的失败 job 是 CI 基础设施问题，例如 runner 管理网关连接超时、训练通过后收尾命令崩溃；34.0% 是测试或代码自身的不稳定；只有 1 个 PR（`#9229`）的失败由自身改动引入。26 个 PR 中有 13 个在合入时还没有任何失败的 GPU job 出结果，`#9229` 也是在它的测试出结果之前合入的。分类明细见 `notes/merge-governance.md` 第 9 节和附录 C。

| 大类 | 失败 job | 占比 | 涉及 PR | 主要内容 |
| --- | ---: | ---: | ---: | --- |
| NPU 镜像 / 依赖 / 工具链适配 | 38 | 44.2% | 22 | SGLang 1.0.0 的 `admin_auth_headers`（14）和 `flashinfer_python`（5）；旧镜像 `NoneType`（7）；12-23 新镜像的 softcap UB 溢出（6）、vLLM 0.34 507035（4）、pydantic 校验（2） |
| 主线回归 / 主线已有用例 / 测试 mock 缺陷 | 22 | 25.6% | 6 | `#9106` 的 LCE UB 溢出回归（自身 6，被 `#8899/#9110` 继承 13）；`#8867` 的 TileLang 用例（1）；`#8203` 的 `KVBatchMeta` mock 缺陷（自身 1，被 `#8963` 继承 1） |
| CI 基础设施 / 测试环境 / 资源 | 26 | 30.2% | 21 | 2-NPU runner 的 `npu-smi` 215（9）；`EADDRINUSE`（10）；`execCpToPod`（3）；host OOM（2）；gloo 超时（1）；vLLM fork 初始化 NPU（1） |

- 严格属于“主线依赖升级、NPU 镜像未及时适配”的是 19 个 job、12 个 PR；放宽到镜像/依赖/工具链适配是 31 个 job、15 个 PR；再算上旧镜像自身的 `NoneType` 兼容问题是 38 个 job、22 个 PR。
- 只有 2 个 PR（`#8203`、`#9106`）的失败由自身改动直接引入，3 个 PR 继承其他 PR 的主线回归，30 个 PR 为纯外部原因。
- 35 个 PR 中 22 个在合入时已有至少一个失败 NPU job 可见；13 个在合入时失败 job 尚未结束，其中 8 个的全部失败 job 在合入后才开始。
- 12-23 的 12 个失败 job 来自 12-22 的 Ascend 镜像升级（`#9436` 升级到 vLLM 0.34 / torch_npu 2.13 / triton-ascend 3.6.0.post3），`#9338`、`#9419`、`#9467` 三个互不相关的 PR 出现相同失败；`#9467` 的提交说明明确把 softcap 失败归因于新 `triton-ascend`。

逐 PR 明细、时间线证据和合入治理数据见 `notes/merge-governance.md` 第 8 节和附录 B。

**零批准合入的 8 个 NPU 为主 PR**

| PR | 日期 | 提交与合入 | 从创建到合入 | 内容 |
| --- | --- | --- | --- | --- |
| [#5942](https://github.com/verl-project/verl/pull/5942) | 2026-04-09 | 作者本人合入 | 16 分钟 | 回滚一处 Megatron 在 NPU 上的改动 |
| [#6562](https://github.com/verl-project/verl/pull/6562) | 2026-06-04 | 外部贡献者提交，维护者合入。原有的批准在合入前被撤销 | 约 66 小时 | Ascend 上的 MXFP8 训练 |
| [#6889](https://github.com/verl-project/verl/pull/6889) | 2026-06-29 | 一位维护者提交，另一位维护者合入 | 约 2 小时 | CI 镜像改动 |
| [#8888](https://github.com/verl-project/verl/pull/8888) | 2026-11-30 | 作者本人合入 | 约 61 小时 | CUDA 与 Ascend 的融合算子 |
| [#9110](https://github.com/verl-project/verl/pull/9110) | 2026-12-08 | 作者本人合入 | 8 分钟 | Ascend 的 TileLang 后端 |
| [#9146](https://github.com/verl-project/verl/pull/9146) | 2026-12-09 | 作者本人合入 | 约 1 小时 | Ascend 910 的一处溢出修复 |
| [#9185](https://github.com/verl-project/verl/pull/9185) | 2026-12-14 | 外部贡献者提交，维护者合入 | 约 70 小时 | 通过 CANN ACL 解析设备编号 |
| [#9403](https://github.com/verl-project/verl/pull/9403) | 2026-12-21 | 作者本人合入 | 约 1 小时 | CUDA 与 Ascend 的多标签交叉熵算子 |

8 个中有 6 个是两位核心维护者本人提交并合入的。#5942、#9110 和 #9146 都是在创建后 1 小时内合入的，失败的检查在合入之后才结束。例如 #9110 的最后一个提交上最终有 10 项检查失败。

**NPU 专属检查的实际覆盖**

“NPU 专属检查”指名称含 Ascend 或 npu 的检查。

| 合入时的状态 | NPU 为主（346 个） | 其余（592 个） |
| --- | --- | --- |
| 没有出现 NPU 专属检查 | 157（45.4%） | 140（23.6%） |
| 出现且全部通过 | 72（20.8%） | 45（7.6%） |
| 出现且有失败 | 96（27.7%） | 379（64.0%） |

- 以 NPU 为主的 PR 中，有 45.4% 在最后一个提交上没有出现任何 NPU 专属检查。
- NPU 专属检查实际运行过的 189 个 NPU 为主 PR 中，合入时通过的有 72 个（38.1%），有失败的有 96 个（50.8%）。
- 对其他 PR，NPU 专属检查实际上没有起到合入门禁的作用。“其余”组中 NPU 专属检查出现过的 452 个 PR 里，有 379 个（83.8%）是在这些检查失败的状态下合入的。这些失败来自 PR 自身的改动还是 CI 环境，〔未能核实〕。

**结论**

- NPU 为主的 PR 在评审批准方面比其他 PR 更规范，带失败检查合入的比例也更低。
- 带失败检查合入是整个仓库的普遍做法，根源在于 main 没有要求状态检查的规则。NPU 为主的 PR 中有 136 个属于这种情况，合入决定集中在少数几位维护者手里。
- 普通 PR 上的 NPU 检查失败基本不会阻止合入。面向 GPU 的改动即使使 NPU 检查失败，也可以直接进入 main，问题要靠之后的 nightly 发现，而 nightly 目前多数时间失败。

### 3.11 社区维护活跃度

**合入量**

NPU 相关 PR 占 main 上已合并 PR 的比例持续上升。“NPU 相关”包括“NPU 为主”和“顺带触及 NPU”两组。

| 时间 | 合入 main 的 PR | 其中 NPU 相关 | 占比 |
| --- | --- | --- | --- |
| 2025-03 | 135 | 3 | 2.2% |
| 2025-09 | 136 | 21 | 15.4% |
| 2026-03 | 141 | 46 | 32.6% |
| 2026-09 | 103 | 43 | 41.7% |
| 2026-12（到 22 日） | 120 | 61 | 50.8% |

**参与人员**

| 项目 | NPU 为主 | 其余 |
| --- | --- | --- |
| PR 数量 | 534 | 2,591 |
| 作者数 | 101 | 未统计 |
| 前 5 位作者的占比 | 39.7% | 未统计 |
| 执行合入者的人数 | 11 | 26 |
| 前 3 位合入者的占比 | 89.1% | 79.1% |
| 批准人的人数 | 13 | 54 |
| 前 3 位批准人的占比 | 85.9% | 72.0% |
| 从创建到首次批准的中位数 | 15.5 小时 | 12.1 小时 |
| 24 小时内获得首次批准 | 61.4% | 61.8% |

- 同一位维护者批准了 318 个、合入了 310 个 NPU 为主的 PR。此人也是主仓 `CODEOWNERS` 中 `/docs/ascend_tutorial` 的负责人。
- 批准到合入的时间中位数在所有组里都是 0 小时，批准人通常在批准后立即合入。
- 主仓的 `CODEOWNERS` 只为昇腾文档指定了负责人。`.github/workflows/` 下的 Ascend 工作流、`docker/ascend/`、`requirements-npu.txt` 和 `verl/plugin/platform/platform_npu.py` 都没有指定负责人。两个 recipe 仓库的 `CODEOWNERS` 都是空文件。

**提交邮箱的域名**

邮箱由作者自行配置，无法据此判断机构归属，这组数字仅供参考。NPU 为主的 534 个 PR 中，21.5% 使用匿名邮箱，19.1% 使用 huawei.com 或 h-partners.com 的邮箱，其余是个人或其他机构的邮箱。“其余”组中，bytedance.com 的邮箱占 15.0%。

**配套仓库**

- NPU recipe 仓库有 422 个提交、62 位作者，PR 合入耗时的中位数是 13 小时。GPU recipe 仓库的对应数字是 101 个提交、57 位作者、47 小时。
- 近 12 个月，NPU 依赖声明文件的 35 次提交中有 13 次来自 huawei.com 的邮箱。GPU 依赖声明文件的 52 次提交中有 19 次来自 bytedance.com 的邮箱。

**issue**

| 口径 | 数量 | 关闭率 | 关闭用时中位数 | 已关闭中标记为已完成 | 没有任何评论 |
| --- | --- | --- | --- | --- | --- |
| 全部 issue | 2,941 | 75.2% | 183 天 | 53.2% | 11.5% |
| NPU 相关 | 301 | 64.8% | 15 天 | 75.4% | 14.0% |
| 非 NPU 相关 | 2,640 | 76.4% | 217 天 | 51.1% | 未统计 |

NPU 相关 issue 的关闭率略低，但关闭得更快，也更常被标记为已完成。带 `Ascend` 标签的 48 个 issue 中有 44 个已关闭，全部标记为已完成。

### 3.12 AI 能力在看护中的使用

这一节看的 AI 能力有两类：调用大模型的环节，以及给编码代理使用的配置（`AGENTS.md`、`.agent/` 目录）。不调用大模型的规则类自动化只作为参照。基线是 main 分支提交 `57e365a0`，运行记录和 PR 的统计截至 2026-12-24。详细的证据见 `notes/ai-capabilities.md`。

**仓库里的大模型应用只用于昇腾的文档，测试链路上没有。** 〔已核实〕主仓库的 61 个工作流文件里，只有 2 个调用大模型。`doc-review.yml` 评审 PR 中昇腾教程文档的质量，`schedule_doc_translate_ascend.yaml` 每周把昇腾教程翻译成英文。PR 检查、合入后的测试和 nightly 都不调用大模型，GPU 的文档也没有对应的应用。

**两个工作流的实际效果不一。**

| 工作流 | 引入时间 | 运行情况 | 产出 |
| --- | --- | --- | --- |
| 文档质量评审 | 2026-12-02 | 由 PR 触发的 20 次运行中，3 次成功（都在 12-02），16 次启动失败（12-03 至 12-24），1 次取消 | 成功的运行在 PR 上发汇总评论和逐行意见，不影响合入 |
| 文档自动翻译 | 首次运行于 2026-10-11 | 14 次运行中，前 11 次失败（缺少配置、git 身份信息、仓库设置不允许创建 PR），修复后的 3 次成功 | PR #9224 更新了 24 个文件的英文译文，12-14 合入 |

**测试失败之后的分析靠人工，issue 的分流也靠人工。** 〔已核实〕两侧都没有用大模型辅助失败后的定位、归因和已知问题匹配。主仓库没有由 issue 事件触发的工作流，最近 40 个 issue 中只有 3 个带有标签，打标签的操作全部由人工完成。

**PR 的评审机器人覆盖主仓库，两个配套仓库都没有。** 〔已核实〕CodeRabbit 评审主仓库的 PR，有记录的最早的 PR 创建于 2026-06-29。最近 100 个 PR 中，90 个带有它的检查，52 个有它的评审。NPU 相关的 40 个 PR 中有评审的是 20 个（50%），其余 60 个中是 32 个（53%）。`verl-ascend-recipe` 和 `verl-recipe` 目前都没有评审机器人。

**面向编码代理的配置里没有 NPU 的内容。** 〔已核实〕`AGENTS.md` 和 3 个技能从 2026-04-01 起生效，最近 100 个 PR 中有 51 个声明使用了 AI 辅助。这些配置没有提到昇腾或 NPU。`upgrade-deps` 技能只覆盖 uv 流程，`scripts/diagnose.py` 只收集 CUDA 的信息。配套仓库里有一个比对 GPU 与 NPU 测试用例的技能 `ascend-ci-case-diff-scan`，核心是规则脚本，需要手动运行，最后更新于 2026-06-07。

按下表的实际效果看，AI 能力上的差距集中在两类：两侧都缺的能力，NPU 受影响更大；NPU 专属的配置缺失。

| 环节 | GPU | 昇腾 NPU | 判断 |
| --- | --- | --- | --- |
| PR 的 AI 评审（主仓库） | ✓ CodeRabbit 覆盖大多数 PR | ✓ 覆盖相近，评审内容能理解昇腾的上下文 | 对等 |
| 测试失败后的定位、归因和已知问题匹配 | ✗ 靠人工，需要分析的失败少 | ✗ 靠人工，需要分析的失败多得多 | 两侧都缺失，NPU 受影响更大 |
| issue 分流 | ✗ 靠人工 | ✗ 靠人工。issue 模板没有硬件字段，诊断脚本不收集 NPU 信息 | 两侧都缺失 |
| 面向编码代理的配置 | ✓ 覆盖 uv 依赖升级，能收集 CUDA 的信息 | △ 使用同一套配置，没有 NPU 的内容 | NPU 的专属内容缺失 |
| 文档质量评审 | 没有 | △ 只覆盖昇腾教程，12-03 以来全部启动失败 | NPU 独有，目前没有生效 |
| 文档翻译 | 没有 | ✓ 每周一次，最近 3 次运行成功 | NPU 独有，有效 |
| GPU 与 NPU 测试用例的对齐检查 | 不适用 | △ 有代理技能，需要手动运行 | NPU 独有，没有常态化 |

两侧都缺的能力对 NPU 的影响更大。GPU 的测试成功率高，失败多数能靠后续的推送自行恢复。NPU 的主 nightly 成功率是 19%，12 月失败的 NPU job 中有 44.2% 是镜像、依赖和工具链的适配问题，这些都要人工逐条归类。

### 3.13 差距汇总（含关键数据）

下表汇总各维度的差距和关键数据，运行历史的统计窗口是 2026-11-07 至 2026-12-22。表中的序号与第 6 节建议里的“对应差距”一致。近一个月的更新数据见补充报告 `verl-guardianship-and-failures.md`。

| 序号 | 维度 | 差距 | 影响 | 详见 |
| --- | --- | --- | --- | --- |
| 1 | nightly 流水线 | NPU 主 nightly 近 45 天的成功率是 19%，两个多机 nightly 共 45 次运行零成功。失败多数停在基线检查，而基线没有锁定版本 | 高 | 3.5 节 |
| 2 | 硬件覆盖 | 所有 NPU 测试 CI 都在 A3 上运行。支持表有 34 行标称支持 A2，950 系列也没有测试运行器 | 高 | 3.4、3.7 节 |
| 3 | 合入后的验证 | NPU 测试没有 `push` 触发，合入后不重跑。45.4% 的 NPU 为主 PR 在合入时没有出现 NPU 专属检查 | 高 | 3.4、3.10 节 |
| 4 | 版本支持 | 每个 release 上 NPU 的 vLLM 落后 1 到 4 个次版本，v0.10.0 时 torch 落后 3 个次版本 | 高 | 3.1 节 |
| 5 | 依赖管理 | 没有锁文件；部分 Dockerfile 使用 nightly 源或按分支克隆；依赖变更不在 PR 中验证；各入口的版本不一致 | 高 | 3.2 节 |
| 6 | 功能支持 | RL 中的 LoRA 没有端到端 CI；FP8 rollout 和 NVFP4 QAT 没有 NPU 支持；MXFP8 的示例带有回归说明 | 高 | 3.7 节 |
| 7 | PR 流水线 | 4 个 GPU 的 PR 测试工作流没有 NPU 对应版本；13 对成对工作流中，NPU 侧缺少一批 GPU 的测试步骤 | 中 | 3.4 节 |
| 8 | 测试覆盖 | 16 个通用测试文件只在 GPU CI 上运行；2 个 NPU 测试长期被跳过；NPU 的 SFT 跨引擎对照不比对结果 | 中 | 3.6 节 |
| 9 | 文档入口 | README 和安装页有 AMD 专节而没有昇腾专节；快速上手页没有昇腾内容；算法基线表只有 NVIDIA 和 AMD | 中 | 3.9 节 |
| 10 | release notes | 有 5 处已核实为“只提 GPU 而 NPU 支持”；没有任何 NPU 的性能数据 | 中 | 3.9 节 |
| 11 | recipe | NPU 的 recipe 分散在两个仓库，DAPO recipe 已经分叉；配套仓库没有 tag，主仓对它的引用不固定版本 | 中 | 3.8 节 |
| 12 | 镜像构建 | SGLang 镜像每日构建的成功率只有 13% | 中 | 3.5 节 |
| 13 | 合入把关 | main 没有要求评审批准或状态检查的规则，带失败检查合入在各组都很常见。NPU 为主的 PR 比例最低 | 中 | 3.10 节 |
| 14 | 补丁发布 | 发布分支上回合的 80 个提交中有 48 个与 NPU 有关，都没有产生补丁版本 | 低到中 | 3.3 节 |
| 15 | 支持表与小问题 | NPU 支持表过期、缺号、镜像链接为空；平台抽象层有 3 个空操作 | 低 | 3.7 节 |
| 16 | AI 能力 | 测试失败后的定位和归因没有大模型辅助，NPU 需要人工分析的失败多得多；面向编码代理的配置里没有 NPU 的内容；文档质量评审 12-03 以来全部启动失败 | 低到中 | 3.12 节 |

## 4. 历史趋势

| 维度 | v0.4.0 | v0.7.0 | v0.10.0 | main | 趋势 |
| --- | --- | --- | --- | --- | --- |
| 相邻版本之间 NPU 相关提交的占比 | 2.2% | 16.6% | 31.7% | v0.10.0 之后为 42.3% | 差距缩小 |
| 与 GPU 成对的 Ascend 工作流 | 0 | 0 | 12 | 13 | 差距缩小，v0.8.0 之后基本持平 |
| Ascend 或 NPU 工作流总数 | 1 | 3 | 22 | 14 个测试工作流加 nightly 和镜像构建 | 增加 |
| `docker/ascend/` 下的 Dockerfile 数 | 0 | 4 | 27 | 36 | 持续增加 |
| 文件名含 npu 的测试文件数 | 4 | 8 | 29 | 46 个单元测试 | 持续增加 |
| Ascend 文档页数 | 1 | 6 | 53 | 53 | 差距缩小 |
| release notes 中提到 NPU 的行占比 | 0% | 11% | 24% | 不适用 | 差距缩小 |
| 发布时 vLLM 的版本差距 | 1 个次版本 | 1 个次版本 | 4 个次版本 | 1 个次版本 | 没有缩小，随版本波动 |
| NPU 相关 PR 占 main 合入量的比例（按月） | 2025-03 为 2.2% | 2026-01 为 19.5% | 2026-11 为 47.1% | 2026-12 为 50.8% | 差距缩小 |

v0.4.0 一列的 PR 占比取自 NPU 相关 PR 首次出现的月份。

NPU 支持的各部分进入主仓的时间：

| 时间 | 进入主仓的内容 |
| --- | --- |
| 2025-03-04 | 第一个 Ascend 端到端 CI 工作流（#465） |
| 2025-05 | `requirements-npu.txt`、昇腾文档目录 |
| 2025-10 和 2025-11 | Ascend 的 Dockerfile 和镜像构建流水线 |
| 2025-11-14 | v0.6.1，第一个提供 NPU 镜像的 release |
| 2026-01-05 | `npu_unit_tests.yml`（#4626） |
| 2026-03-09 | `nightly_ascend.yml`（#5225） |
| 2026-05-11 | 配套仓库 `verl-ascend-recipe` 创建 |
| 2026-06-04 | 平台抽象层，`PlatformNPU` 与 `PlatformCUDA` 同时加入（#6086） |
| 2026-09-17 | 950 系列的 Dockerfile 和构建流水线 |
| 2026-12-04 | 基于覆盖率的 PR 测试选择（#8947） |

总体上，文档、CI、镜像、release notes 的可见度和 NPU 相关 PR 的占比，这些方面的差距在持续缩小。依赖版本在发布时的差距没有缩小。nightly 的成功率只统计了最近 45 天，更早的运行记录没有统计。

## 5. NPU 做得更好的地方，以及机制上领先的地方

判断的标准是实际效果，而不是机制或数量。NPU 侧在数量上多于 GPU、但效果不如 GPU 的地方，见表 2。

**实际效果上 NPU 更好**

- **按版本发布镜像**。v0.8.0、v0.9.1、v0.10.0 都有带版本号、覆盖三种设备的镜像，由仓库内的工作流构建。GPU 镜像从 v0.7 起没有与 release 对应的标签。
- **PR 合入把关的指标**。NPU 为主的 PR 零批准合入的比例是 1.5%，其余 PR 是 7.5%。带失败检查合入的比例是 39.3%，其余 PR 是 73.1%。
- **配套 recipe 仓库的工程实践**。有回归基线目录，每个 PR 都运行单元测试，PR 合入更快。
- **issue 的处理**。NPU 相关 issue 关闭得更快，也更常被标记为已完成。
- **文档语言**。昇腾教程的中英文版本是对等的。
- **文档翻译**。昇腾教程有基于大模型的中译英，每周自动运行。修复之后的 3 次运行都成功，已经合入一个翻译 PR。

**机制上 NPU 有而 GPU 没有，但目前多数没有充分发挥作用**

- **定时回归**。NPU 有每日 nightly 和每日覆盖率采集，GPU 没有。近一个月主 nightly 的成功率是 21%。
- **量化的回归门禁**。NPU 的 nightly 对吞吐、单步耗时、内存和精度指标设了阈值。多数失败来自基线与当前的运行条件不匹配。
- **更大规模和多机的测试用例**。NPU 的 CI 覆盖 8B 到 35B 的真实权重模型和多机任务。这些测试只在 A3 上运行，PR 阶段的检查多数没有执行。
- **基于覆盖率的测试选择**。这个机制在 2026-12-04 引入，还没有进入 release。当前路径规则较宽且取并集，覆盖率推荐主要对两个窄规则工作流有补漏价值，对另外 12 个工作流几乎冗余，也没有减少 PR 实际执行的测试量，见 3.4 节。
- **独有的后端和工具**。MindSpeed、FSDPTurbo、精度对齐指南。
- **大模型的文档评审**。昇腾教程的文档有基于大模型的质量评审，12-03 以来的 16 次运行全部启动失败。

**对等**

- 发布节奏相同。NPU 支持随主仓的 release 一起发布。
- PR 阶段的端到端用例覆盖的基座模型系列数相同，两侧各 8 个，见 3.4 节。
- PyPI 包不区分硬件。
- FSDP、FSDP2、Megatron、VeOmni 四个后端，vLLM 和 SGLang 两个推理引擎，都有 NPU 的端到端 CI。
- 多轮对话、工具调用、agent loop、V1 separate async、SFT LoRA 在两侧都有 CI。
- 权重同步在 NPU 上有 HCCL、Mooncake、HIXL 等多种实现。
- 对所有 PR 生效的检查对 NPU 相关改动一视同仁，包括标题检查、密钥扫描、pre-commit 和文档构建。
- PR 上的 AI 评审机器人对 NPU 相关改动和其他改动的覆盖相近。测试失败后的定位和归因，两侧都没有大模型辅助，见 3.12 节。
- 两侧的测试作业都要求仓库属主为 `verl-project`，PR 运行的批准比例相近。
- 依赖文件的更新频率相近，dependabot 在两侧都没有实际发挥作用。

近一个月两侧看护机制的详细对比和 NPU 失败原因的逐项分析，见补充报告《GPU 与 NPU 的看护机制对比及近一个月的运行情况》（`verl-guardianship-and-failures.md`）。


## 6. 补齐建议

建议按优先级分三组，另有一组 AI 辅助，每条都对应前文的差距。前三组和 AI 辅助是 NPU 侧可以主导的改动。最后一组属于仓库整体的治理，需要与上游维护者讨论。

上游的 `CLAUDE.md` 对贡献方式有明确规定，提 PR 时需要遵守：纯由 AI 代理提交的 PR 不被接受，提交者必须理解改动并能为之负责；使用 AI 辅助必须在 PR 描述中声明；零碎的低价值 PR 不被接受，相关的多个小修复合并在一个 PR 里。

### 第一优先级：让 NPU 侧的验证真正起作用

1. **恢复 nightly 的有效性**（对应差距 1）。
   - 给基线锁定版本。`verl-ascend-recipe` 按 verl 版本打 tag，或者像 Kimi-K3 的 nightly 那样把基线固定到具体提交。
   - 基线过期时走显式的“更新基线”流程，不要让正常的运行被判失败。
   - 把“基线检查失败”和“训练失败”分成两个结果，避免回归信号被基线问题淹没。
   - 先让两个多机 nightly 跑通。短期做不到的话，改为手动触发，避免长期处于失败状态。
   - 重新校准与当前运行条件不匹配的基线，例如 `ppo-qwen3-8b-fsdp-vllm` 的 rewards 基线和 GLM-5.2 多机任务的基线。
2. **补上 A2 的 CI，或者修正文档中的声明**（对应差距 2）。支持表有 34 行标称支持 A2，而 #7743 之后仓库里没有 A2 的测试。可以为核心工作流增加 A2 运行器，例如单元测试、`model_ascend.yml`、`vllm_ascend.yml` 和 nightly。暂时做不到的话，把支持表中的 A2 标注改为“未经 CI 验证”。
3. **让 NPU 测试在 PR 阶段和合入后都真正执行**（对应差距 3）。
   - PR 阶段的批准。近一个月 PR 触发的 NPU 检查运行有 55.6% 停在“等待批准”，〔推算〕约有四分之三没有实际执行。PR 常常在没有 NPU 检查结果的情况下合入。这需要与上游维护者商量处理办法，例如对 NPU 相关改动设一个批准的时限，批准过期时在 PR 上提示。
   - 排队时间。PR 阶段的 NPU 作业从触发到开始运行，中位数是 67 分钟，九成分位是 1,082 分钟。需要先核实自托管运行器的数量和并发上限，再按排队情况增加。
   - 合入之后。为 14 个 NPU 测试工作流增加 main 分支上的 `push` 触发，沿用 #8947 的路由脚本按改动路径选择要运行的工作流。这样问题能在合入后几小时内暴露，不必等到 nightly。
4. **明确 RL 中 LoRA 在 NPU 上的状态**（对应差距 6）。`e2e_ppo_trainer_megatron_vllm_2_ascend.yml` 中被注释掉的 GRPO LoRA、LoRA 合并和 VLM LoRA 步骤，需要确认是“不支持”还是“尚未启用”。支持就启用，不支持就在支持表和 FAQ 中写明。

### 第二优先级：依赖与版本

5. **在发布时对齐依赖版本**（对应差距 4）。在 release 分支冻结之前，把 vLLM-Ascend 和 torch_npu 升级到与 GPU 侧相同或相邻的次版本。v0.10.0 时两侧相差 4 个次版本。可以把这项检查加入 release 的准备清单。
6. **为 NPU 提供带版本的约束文件**（对应差距 5）。在不引入 uv 的前提下，为 vLLM 和 SGLang 两条安装路线各提供一份约束文件，由镜像构建和安装脚本共用。这样可以消除 transformers 三个版本并存、triton-ascend 版本互斥的问题。
7. **让 NPU 的依赖变更在 PR 中可验证**（对应差距 5）。增加一个轻量的 PR 检查，只验证 `requirements-npu.txt` 能否解析和安装。同时让 `requirements-npu.txt` 和 `docker/ascend/` 的改动触发它。
   - 升级推理引擎或训练后端时，在同一个 PR 里一并修改 NPU 的 Dockerfile 和测试脚本，避免代码和镜像分步更新。
   - nightly 和 PR 检查在日志里记录所用镜像的摘要，使被测环境可以追溯。需要时把镜像固定到具体的摘要，不再使用会变的标签。
8. **去掉版本固定镜像中会漂移的输入**（对应差距 5）。把 vllm-ascend 固定到具体提交，不使用 nightly 软件源。版本固定的 release 镜像不参与每日重建。
9. **修复 SGLang 镜像的每日构建**（对应差距 12）。A2 和 A3 两个构建工作流的成功率只有 13%。

### 第三优先级：测试、功能与文档

10. **为 950 系列的测试提供运行器**（对应差距 2）。7 个量化测试声明支持 950 系列，但仓库里没有 A5 的测试运行器。
11. **恢复两个长期被跳过的 NPU 测试**（对应差距 8）。`tests/checkpoint_engine/test_correctness_on_npu.py` 中有两个测试从 2026 年 2、3 月起带着“临时跳过”的标记。当前的运行器有 16 卡，〔推断〕卡数已经够用。
12. **把只在 GPU 上运行的 16 个通用测试接入 NPU CI**（对应差距 8）。优先处理 `tests/checkpoint_engine` 下已经有 NPU 分支的两个文件。
    - SFT 的跨引擎对照也在其列。GPU 的脚本在多组引擎配置训练后比对结果，NPU 的工作流只运行 6 组配置。建议在 NPU 工作流里调用同一个比对脚本，并与 GPU 使用同一个模型。
13. **更新 MXFP8 的状态说明**（对应差距 6）。#9109 之后，`run_qwen3_30b_mxfp8_megatron.sh` 开头的回退说明是否仍然需要，需要确认并更新。
14. **为 TorchTitan 补上 NPU 的 CI，或者收回对 NPU 的支持声明**（对应差距 7）。
15. **在文档入口增加昇腾的内容**（对应差距 9）。在 README、`docs/start/install.rst` 和 `docs/start/quickstart.rst` 中增加与 AMD 小节对等的昇腾内容，链接到中英文的昇腾教程。在 `docs/algo/baseline.md` 中增加 NPU 的行。
16. **在 release notes 中标注 NPU**（对应差距 10）。跨平台的特性注明 NPU 是否支持，并给出 NPU 上的性能数据。可以考虑设置固定的硬件小节。
17. **整理 recipe**（对应差距 11）。
    - 把 GPU recipe 仓库中剩余的 22 个 NPU 文件迁到 `verl-ascend-recipe`，其中 14 个在 `dapo/` 目录下。
    - 为 `verl-ascend-recipe` 按 verl 的 release 打 tag，主仓的 nightly 和文档改为引用固定的版本。
    - 给缺少 `REQUIRED_VERL.txt` 的 12 个 recipe 目录补上这个文件。
18. **更新 NPU 支持表**（对应差距 15）。更新日期，补齐缺失的编号和镜像链接，收录 CI 已经验证的 Moonlight-16B、Kimi-K3 和 GLM-5.2。
19. **为 NPU 相关的路径指定负责人**。在主仓的 `CODEOWNERS` 中，为 Ascend 工作流、`docker/ascend/`、`requirements-npu.txt` 和 `platform_npu.py` 指定负责人。两个 recipe 仓库的 `CODEOWNERS` 目前是空文件。

### AI 辅助

24. **用大模型辅助 NPU 测试失败的初步归因**（对应差距 16）。先在 nightly 上试运行，不作为门禁。失败后把日志的尾部、镜像的标签和 `pip list` 交给模型，按“镜像或依赖问题、基线不匹配、代码缺陷、运行器问题”给出初步的分类和依据，写进运行的摘要。12 月失败的 NPU job 里，镜像、依赖和工具链的适配问题占 44.2%，这部分适合先交给模型做初筛。
25. **修复文档质量评审的启动失败**（对应差距 16）。12-03 以来的 16 次运行全部启动失败，需要仓库管理员查看运行页面上的原因。同时考虑减少由 PR 评论触发的空运行，最近 4 天里至少有 300 次。
26. **在面向编码代理的配置里补充 NPU 的内容**（对应差距 16）。增加一份 NPU 的领域指南，说明怎样添加 NPU 的测试、NPU 的工作流怎样被触发、依赖在镜像里怎样升级。给 `upgrade-deps` 技能增加 NPU 的分支。让 `scripts/diagnose.py` 收集 CANN、torch_npu 和 HCCL 的版本，并在 issue 模板里增加硬件字段。
27. **把 GPU 与 NPU 测试用例的比对接入 CI**（对应差距 16）。把 `verl-ascend-recipe` 中 `ascend-ci-case-diff-scan` 的脚本放到主仓库的 `scripts/ci/` 下，在改动工作流文件的 PR 上运行，并更新它的忽略清单。

### 需要与上游讨论的治理问题

20. **合入门禁**（对应差距 13）。main 目前没有要求评审批准或状态检查的规则。窗口内其余 PR 有 73.1% 是带着失败检查合入的，NPU 专属检查在普通 PR 上有 83.8% 是在失败状态下合入的。可以提出两点：把 `npu_unit_tests` 等核心的 NPU 检查设为 NPU 相关改动的必需检查；普通 PR 上的 NPU 检查失败时，合入前至少留下处理记录。
21. **评审的集中度**。NPU 为主的 PR 只有 13 位批准人，前 3 位占全部批准的 85.9%，其中一人合入了 58.1%。扩大评审人的范围可以降低对少数人的依赖。
22. **补丁发布**（对应差距 14）。发布分支上回合的修复没有产生补丁版本，其中 60% 与 NPU 有关。可以讨论对影响面大的回合发布补丁版本。
23. **清理过期的内容**。`docker/ascend/supported_tags.md` 中 v0.7.0 的两行镜像链接互相写反。`ascend_ci_guide.rst:94` 仍把 A2 的运行器标签写成本项目的运行器标签。`tests/README.md` 只列出了 CPU 和 GPU 的单元测试工作流。

## 7. 未能核实的事项

- 测试在真实 GPU 和 NPU 上的实际运行结果和跳过数量。统计粒度是文件级别。
- A2 和 950 是否在仓库之外有测试渠道。
- 基线检查失败中，真实的性能或精度回归与基线不匹配各占多少。最近一个月的失败原因按类别做了统计（见补充报告 6.2 节），但没有逐一判定每一次基线失败属于哪一种。
- SGLang 镜像每日构建失败的具体报错，只抽看了最近一个月的部分失败记录，见补充报告 6.5 节。
- Kimi-K3 多机 nightly 的实际表现。它的定时触发是 2026-12-22 才加入的，到当天只有 1 次运行。
- GPU 运行被取消的机制。时序已经核实，〔推断〕是合入密集时排队中的运行被新触发的运行替换，见补充报告 5.4 节。
- MXFP8 在当前主分支上是否可用，即 #9109 是否已修复 #8287 引入的问题。
- FSDP 后端在 NPU 上实际使用的注意力实现路径。
- 投机解码和部分 rollout 功能在 NPU 上的 CI 验证情况。
- NPU 仓库中停留在 2026-05-20 的 DAPO 脚本能否在当前 verl 上运行。
- 在 NPU 机器上执行 `pip install verl` 的实际结果，目前只有 PyPI 元数据可以作推断。
- CI 使用的华为云 SWR 镜像与 `quay.io/ascend/verl` 之间如何同步。从作业日志看，12-07 和 12-09 两次构建发布之后，CI 使用的镜像内容都跟着变了，见 3.2 节的案例。
- #9229 合入后，`vllm` 工作流在 main 上另外两个测试的失败是否与依赖升级有关。
- GPU 镜像的构建流程不在仓库内，无法从仓库核实。
- 各版本 GPU 侧部分依赖版本没有逐一提取，见表中的“未提取”。
- 经典分支保护的设置需要管理员权限才能读取。
- 带失败检查合入的 PR 中，为什么在失败已经可见的情况下仍然合入。PR 页面上没有留下书面说明。
- 12 月带失败 NPU job 合入的 35 个 PR 已逐条按日志归类，归因没有向作者核实；其他时间段普通 PR 上的 NPU 检查失败来自自身改动还是 CI 环境，没有逐条核对。
- 12 月带失败 GPU job 合入的 26 个 PR 中，2 个 ROCm job 卡住的原因和 logprob 数值比较超出容差的条件没有定位；归因同样没有向作者核实。
- 覆盖率推荐在全量 PR 上实际新增或减少的工作流数量。只核对了 14 条路由记录和一个完整基线 map。
- 2026-01-28 之前合入的 PR 的检查状态，GitHub 上查不到。
- PR 作者的机构归属，只能看到提交邮箱的域名。
- 文档质量评审在 2026-12-03 之后启动失败的原因，以及评审机器人在仓库之外的配置和它是否分析 CI 失败的日志，见 `notes/ai-capabilities.md` 第 10 章。

## 附录：调研笔记与数据

各维度的详细证据（逐行对照、运行记录、被标记的 PR 清单等）保存在调研目录下，本报告只摘录了结论和关键证据。

`data/`、`scripts/`、`repos/` 三个目录只在本地保存，没有上传到报告仓库。

| 文件 | 内容 |
| --- | --- |
| `verl-npu-gpu-gap-report.md` | 本报告 |
| `notes/release-trend.md` | 发布节奏、release notes 逐版本统计、依赖版本表、镜像与发布流程 |
| `notes/deps.md` | 依赖管理对照、按月提交数、dependabot 情况 |
| `notes/deps-examples.md` | 依赖管理的具体实例：GPU 锁文件机制的 PR 记录、NPU 各文件的版本冲突、SGLang 升级的时间线、nightly 镜像的更新机制、镜像构建长期失败的原因、GPU 改动依赖文件时 NPU 侧的反应 |
| `notes/pr-pipeline.md` | 62 个工作流的建档表、成对工作流的逐项差异、PR 路由与覆盖率推荐的实际效果、PR Checks 维度、执行效率对比 |
| `notes/ai-capabilities.md` | 调用大模型的工作流及其运行情况、面向编码代理的配置、评审机器人的覆盖、规则类自动化对照、AI 能力上 NPU 与 GPU 的差距 |
| `notes/nightly.md` | 定时工作流的运行历史、job 级失败位置、回归判定机制、每日覆盖率采集任务、GPU 合入后测试与 NPU 对应工作流的对照 |
| `notes/tests.md` | 测试文件清单、各 CI 入口的测试集合、典型 PR 上执行的测试任务、NPU 分支统计 |
| `notes/models.md` | 后端、引擎、算法、模型和功能的逐项对照，平台抽象层对比 |
| `notes/recipes-docs.md` | 两个 recipe 仓库的对比、按实际内容的覆盖范围对照、文档提及差距的逐项清单 |
| `notes/merge-governance.md` | PR 合入情况对比、被标记的 PR 清单、12 月带失败 NPU job 和 GPU job 合入的 PR 分类、社区活跃度 |
| `verl-guardianship-and-failures.md` | 补充报告：两侧看护机制的对比、近一个月的成功率、NPU 失败原因 |
| `notes/guardianship-gpu.md` | GPU 侧看护机制、覆盖范围和成功率的证据 |
| `notes/failures-npu.md` | NPU 侧近一个月每次失败的运行记录和原因归类、基线检查明细、镜像构建失败的根因 |
