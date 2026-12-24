# verl 调研报告

对 verl 社区（`verl-project/verl`，原 `volcengine/verl`）的调研，比较昇腾 NPU 与 GPU 在版本、依赖、发布、CI、测试覆盖、模型与功能、文档和社区维护等方面的差距。

- **主报告**：[verl 社区中昇腾 NPU 与 GPU 的差距调研报告](verl-npu-gpu-gap-report.md)：差距在哪里、影响多大、怎样补齐。
- **补充报告**：[GPU 与 NPU 的看护机制对比及近一个月的运行情况](verl-guardianship-and-failures.md)：两侧怎样看护代码、成功率如何、NPU 为什么失败、镜像构建失败时发生了什么。
- **证据笔记**：`notes/` 目录下按维度保存两份报告引用的证据。每份报告和每篇笔记开头都有目录，可以直接跳到小节。

> 只想要结论：看主报告 [1.1 总体判断](verl-npu-gpu-gap-report.md#11-总体判断) 和 [1.2 差距概览](verl-npu-gpu-gap-report.md#12-差距概览)。想看怎么补齐：看主报告 [6 补齐建议](verl-npu-gpu-gap-report.md#6-补齐建议)。想了解近一个月 CI 的实际运行情况：看补充报告 [1 结论摘要](verl-guardianship-and-failures.md#1-结论摘要)。

## 快速导航

### 总览与结论

| 想了解 | 看这里 |
| --- | --- |
| 总体判断：差距主要在哪里、什么最严重 | [主报告 1.1 总体判断](verl-npu-gpu-gap-report.md#11-总体判断) |
| 全部差距一览（✓ 做得好 / △ 未充分发挥作用 / ✗ 缺失） | [主报告 1.2 差距概览](verl-npu-gpu-gap-report.md#12-差距概览) |
| 仓库有没有用 AI 提升看护效率，NPU 与 GPU 在 AI 能力上的差距 | [主报告 3.12 AI 能力在看护中的使用](verl-npu-gpu-gap-report.md#312-ai-能力在看护中的使用)、[notes/ai-capabilities.md 1](notes/ai-capabilities.md#1-结论) |
| 各维度差距与关键数据汇总表 | [主报告 3.13 差距汇总](verl-npu-gpu-gap-report.md#313-差距汇总含关键数据) |
| NPU 做得更好的地方、机制上领先的地方 | [主报告 5](verl-npu-gpu-gap-report.md#5-npu-做得更好的地方以及机制上领先的地方) |
| 差距是在缩小还是扩大 | [主报告 1.3 趋势](verl-npu-gpu-gap-report.md#13-趋势)、[4 历史趋势](verl-npu-gpu-gap-report.md#4-历史趋势) |
| 两侧看护机制的分层对比 | [补充报告 1.1 看护机制概览](verl-guardianship-and-failures.md#11-看护机制概览) |
| 两侧看护对比的结论 | [补充报告 9 对比得出的结论](verl-guardianship-and-failures.md#9-对比得出的结论) |
| 口径、方法和证据标注 | [主报告 2 口径与方法](verl-npu-gpu-gap-report.md#2-口径与方法) |
| 没能核实的事项 | [主报告 7](verl-npu-gpu-gap-report.md#7-未能核实的事项)、[补充报告 10](verl-guardianship-and-failures.md#10-未能核实的事项) |

### 版本、依赖与镜像

| 想了解 | 看这里 |
| --- | --- |
| 各版本的版本支持与依赖兼容矩阵（vLLM、torch 落后几个版本） | [主报告 3.1](verl-npu-gpu-gap-report.md#31-版本支持与依赖兼容矩阵)；证据 [notes/release-trend.md](notes/release-trend.md) |
| 依赖管理：GPU 的锁文件与 NPU 的镜像 | [主报告 3.2 依赖管理](verl-npu-gpu-gap-report.md#32-依赖管理)；证据 [notes/deps.md](notes/deps.md) |
| 为什么 NPU 依赖放在镜像里，不能像 GPU 一样写进 requirements / pyproject | [主报告 3.2「能不能把 NPU 依赖写进 requirements / pyproject」](verl-npu-gpu-gap-report.md#32-依赖管理)、[notes/deps.md 2.6](notes/deps.md#26-为什么没有把-npu-依赖写进-requirements--pyproject) |
| SGLang 1.0.0 升级为什么跨了 8 天（时间线） | [notes/deps-examples.md 4.2 时间线](notes/deps-examples.md#42-时间线-已核实)；摘要见 [主报告 3.2](verl-npu-gpu-gap-report.md#32-依赖管理) |
| nightly 镜像怎样构建和更新、为什么 CI 会停在旧镜像 | [补充报告 6.5 镜像构建](verl-guardianship-and-failures.md#65-镜像构建)、[notes/deps-examples.md 4.2](notes/deps-examples.md#42-时间线-已核实)、[5.4](notes/deps-examples.md#54-这种更新机制的问题-已核实) |
| 镜像为什么制作失败、nightly 为什么缺少 `megatron.bridge` | [补充报告 6.5](verl-guardianship-and-failures.md#65-镜像构建)、[notes/failures-npu.md 6.1](notes/failures-npu.md#61-sglang-a3-镜像-09-29-至-12-01-的连续失败) |
| GPU 改动 pyproject / uv.lock 时 NPU 侧能否提前发现 | [补充报告 8](verl-guardianship-and-failures.md#8-gpu-侧改动依赖文件时npu-侧能否提前发现)、[notes/deps-examples.md 3.5](notes/deps-examples.md#35-gpu-侧改动依赖文件时npu-侧的反应-已核实) |
| 发布节奏、补丁发布、PyPI、wheelhouse、recipe 的版本管理 | [主报告 3.3 发布管理](verl-npu-gpu-gap-report.md#33-发布管理)；证据 [notes/release-trend.md](notes/release-trend.md) |

### CI、测试与失败

| 想了解 | 看这里 |
| --- | --- |
| PR 流水线：触发方式、成对工作流的逐项差异、路径规则 | [主报告 3.4 PR 流水线](verl-npu-gpu-gap-report.md#34-pr-流水线)；证据 [notes/pr-pipeline.md](notes/pr-pipeline.md) |
| PR 测试用例差别、执行效率与实际刷量对比 | [主报告 3.4](verl-npu-gpu-gap-report.md#34-pr-流水线)、[notes/pr-pipeline.md 9.4](notes/pr-pipeline.md#94-执行效率与刷量对比)、[notes/tests.md 2.5](notes/tests.md#25-典型-pr-上执行的任务) |
| PR 上每个工作流的作用和运行内容（共用的检查、13 对、单边独有） | [notes/pr-pipeline.md 4.3](notes/pr-pipeline.md#43-每个-pr-工作流的作用与运行内容) |
| PR 阶段的用例数量：逐对工作流的测试函数和端到端执行项 | [notes/pr-pipeline.md 4.4](notes/pr-pipeline.md#44-用例数量)；摘要见 [主报告 3.4](verl-npu-gpu-gap-report.md#34-pr-流水线) |
| 场景类型与基座模型的对应关系、基座模型系列覆盖 | [notes/pr-pipeline.md 4.5](notes/pr-pipeline.md#45-场景类型与基座模型的对应关系)、[4.6](notes/pr-pipeline.md#46-基座模型覆盖) |
| 按实际效果分维度对比两侧的测试看护（汇总表和展开表） | [notes/pr-pipeline.md 4.7](notes/pr-pipeline.md#47-按实际效果的分维度对比)；摘要见 [主报告 3.4](verl-npu-gpu-gap-report.md#34-pr-流水线) |
| 哪些工作流调用大模型，实际运行效果如何（文档质量评审、文档自动翻译） | [notes/ai-capabilities.md 3](notes/ai-capabilities.md#3-仓库里调用大模型的环节) |
| agent 目录和面向编码代理的配置里有没有 NPU 的内容 | [notes/ai-capabilities.md 4](notes/ai-capabilities.md#4-面向编码代理的配置) |
| PR 上有哪些 AI 评审机器人，对 NPU 相关 PR 的覆盖情况 | [notes/ai-capabilities.md 5](notes/ai-capabilities.md#5-仓库之外的评审机器人) |
| 不用大模型的规则类自动化对照（环境信息、诊断、测试选择） | [notes/ai-capabilities.md 7](notes/ai-capabilities.md#7-规则类自动化对照) |
| PR 上典型执行哪些测试任务 | [notes/tests.md 2.5](notes/tests.md#25-典型-pr-上执行的任务) |
| NPU 的 `precision-test-npu.yml` 怎么路由、覆盖率推荐怎么选工作流、与 `pr_paths.json` 是否重复 | [notes/pr-pipeline.md 2.5](notes/pr-pipeline.md#25-precision-test-npuyml-的执行细节与降级路径)、[2.6](notes/pr-pipeline.md#26-覆盖率推荐的实际效果与局限)、[补充报告 7](verl-guardianship-and-failures.md#7-每日覆盖率采集任务) |
| PR Checks 里的 “89/102” 是 workflow 还是 job 维度、`workflow_call` 怎么显示 | [notes/pr-pipeline.md 7.1](notes/pr-pipeline.md#71-pr-checks-的维度workflow-runjob-与-check-run) |
| GPU 的 PR 阶段测试和合入后测试有什么区别、为什么各触发一次 | [补充报告 2.3](verl-guardianship-and-failures.md#23-pr-阶段的执行情况)、[2.4](verl-guardianship-and-failures.md#24-为什么-pr-阶段和合入后各触发一次) |
| 合入后测试覆盖了什么、没验证什么、与 NPU 的对照 | [补充报告 4 看护范围](verl-guardianship-and-failures.md#4-看护范围)；证据 [notes/guardianship-gpu.md](notes/guardianship-gpu.md) |
| 测试覆盖全不全（测试文件级对照） | [主报告 3.6](verl-npu-gpu-gap-report.md#36-测试覆盖范围)、[补充报告 4.4](verl-guardianship-and-failures.md#44-测试覆盖是否齐全)；证据 [notes/tests.md](notes/tests.md) |
| nightly 流水线对比、运行历史、回归判定（基线检查） | [主报告 3.5](verl-npu-gpu-gap-report.md#35-nightly-流水线与稳定性)；证据 [notes/nightly.md](notes/nightly.md) |
| GPU 为什么没有 nightly | [补充报告 3](verl-guardianship-and-failures.md#3-gpu-为什么没有-nightly)；证据 [notes/guardianship-gpu.md 3](notes/guardianship-gpu.md#3-gpu-为什么没有-nightly) |
| GPU 的测试有没有性能和精度回归判定 | [主报告 3.5 的回归判定机制](verl-npu-gpu-gap-report.md#35-nightly-流水线与稳定性)、[notes/nightly.md 5](notes/nightly.md#5-回归判定机制) |
| 近一个月的成功率：GPU 合入后、NPU 定时任务、转绿时间、被取消的运行 | [补充报告 5](verl-guardianship-and-failures.md#5-近一个月的成功率) |
| NPU nightly 为什么失败、基线检查怎么判定 | [补充报告 6.1–6.4](verl-guardianship-and-failures.md#6-npu-侧近一个月的失败原因)；逐项证据 [notes/failures-npu.md](notes/failures-npu.md) |
| PR 阶段的 NPU 检查：多少没执行、为什么 | [补充报告 6.6](verl-guardianship-and-failures.md#66-pr-阶段的-npu-检查)、[notes/failures-npu.md 7](notes/failures-npu.md#7-pr-阶段的-npu-检查) |
| 12 月已合入 PR 上失败 NPU job 的分类（是否都是镜像/依赖滞后） | [补充报告 6.7](verl-guardianship-and-failures.md#67-已合入-pr-上失败-npu-job-的类型12-月)、[notes/merge-governance.md 8](notes/merge-governance.md#8-2026-年-12-月带失败-npu-job-合入的-pr-与失败原因)、[主报告 3.10](verl-npu-gpu-gap-report.md#310-pr-合入把关) |
| 每日覆盖率采集任务（为 PR 选择测试） | [补充报告 7](verl-guardianship-and-failures.md#7-每日覆盖率采集任务)、[notes/nightly.md 6](notes/nightly.md#6-每日覆盖率采集任务) |
| GPU 有、NPU 没有的测试内容，以及两侧对应工作流的范围和通过率 | [补充报告 4.4](verl-guardianship-and-failures.md#44-测试覆盖是否齐全)、[notes/nightly.md 7](notes/nightly.md#7-gpu-合入后测试与-npu-对应工作流的范围和通过率) |
| 测试脚本为什么用 `sed` 修改镜像里的 SGLang 源码 | [notes/deps-examples.md 4.5](notes/deps-examples.md#45-测试脚本为什么用-sed-修改-sglang-的源码-已核实) |

### 能力、生态与治理

| 想了解 | 看这里 |
| --- | --- |
| 模型、算法、训练后端、推理引擎和功能支持的逐项对照 | [主报告 3.7](verl-npu-gpu-gap-report.md#37-模型算法后端与功能支持)；证据 [notes/models.md](notes/models.md) |
| 能力上的硬缺口（低精度、RL 中的 LoRA、TRT-LLM、TorchTitan 等） | [主报告 1.2 表 1](verl-npu-gpu-gap-report.md#12-差距概览)、[3.7](verl-npu-gpu-gap-report.md#37-模型算法后端与功能支持) |
| recipe 对照，以及按实际内容的覆盖范围（GPU 有 NPU 无、NPU 有 GPU 无） | [主报告 3.8](verl-npu-gpu-gap-report.md#38-recipe)；证据 [notes/recipes-docs.md 1](notes/recipes-docs.md#1-recipe-对比)、[1.9 实际覆盖范围](notes/recipes-docs.md#19-实际覆盖范围) |
| verl-recipe 里的 39 个 recipe 各自做什么、怎样运行、哪些面向昇腾 | [notes/verl-recipe-catalog.md](notes/verl-recipe-catalog.md)；先看 [2 按用途归类](notes/verl-recipe-catalog.md#2-按用途归类) 和 [4 昇腾支持情况](notes/verl-recipe-catalog.md#4-昇腾支持情况) |
| 文档和 release notes 中只提 GPU、不提 NPU 的地方 | [主报告 3.9](verl-npu-gpu-gap-report.md#39-文档与-release-notes-中的提及差距)；逐项清单 [notes/recipes-docs.md 2](notes/recipes-docs.md#2-文档提及差距) |
| PR 合入把关：有没有强制评审、会不会带着失败检查合入 | [主报告 3.10](verl-npu-gpu-gap-report.md#310-pr-合入把关)；证据 [notes/merge-governance.md](notes/merge-governance.md) |
| 12 月带失败 NPU job 合入的 35 个 PR 逐项原因、归责与合入时间线 | [notes/merge-governance.md 8 和附录 B](notes/merge-governance.md#8-2026-年-12-月带失败-npu-job-合入的-pr-与失败原因) |
| 12 月带失败 GPU job 合入的 PR 分类，以及与 NPU 侧的对比 | [补充报告 6.8](verl-guardianship-and-failures.md#68-同期带失败-gpu-job-合入的-pr对照)、[notes/merge-governance.md 9](notes/merge-governance.md#9-2026-年-12-月带失败-gpu-job-合入的-pr-与失败原因) |
| 12 月带失败 GPU job 合入的 26 个 PR 逐项原因、归责与合入时间线 | [notes/merge-governance.md 9 和附录 C](notes/merge-governance.md#附录-c2026-年-12-月带失败-gpu-job-合入的-26-个-pr) |
| 社区维护活跃度、作者与评审分布、issue 处理 | [主报告 3.11](verl-npu-gpu-gap-report.md#311-社区维护活跃度)；证据 [notes/merge-governance.md 6](notes/merge-governance.md#6-社区维护活跃度)、[7 issue](notes/merge-governance.md#7-issue) |
| 补齐建议（三个优先级与治理问题） | [主报告 6 补齐建议](verl-npu-gpu-gap-report.md#6-补齐建议) |

## 报告与证据笔记

### 报告

| 报告 | 回答的问题 | 基线 |
| --- | --- | --- |
| [verl 社区中昇腾 NPU 与 GPU 的差距调研报告](verl-npu-gpu-gap-report.md) | 差距在哪里，影响多大，怎样补齐；含 12 月带失败 NPU job 和 GPU job 合入 PR 的补充分析 | main 分支提交 `45a81b6e`，v0.10.0；12 月合入 PR 的分析截至 2026-12-23 |
| [GPU 与 NPU 的看护机制对比及近一个月的运行情况](verl-guardianship-and-failures.md) | 两侧怎样看护代码，成功率如何，NPU 为什么失败，镜像构建失败时发生了什么，测试覆盖是否齐全，依赖升级时 NPU 能否提前发现，12 月带失败 NPU job 和 GPU job 合入 PR 的分类 | main 分支提交 `4323e8ec`，数据窗口 2026-11-23 至 2026-12-22；第 6.7、6.8 节补充至 2026-12-23 |

### 证据笔记

| 文件 | 内容 | 对应报告 |
| --- | --- | --- |
| [release-trend.md](notes/release-trend.md) | 发布节奏、release notes 逐版本统计、依赖版本表、镜像与发布流程 | 主报告 [3.1](verl-npu-gpu-gap-report.md#31-版本支持与依赖兼容矩阵)、[3.3](verl-npu-gpu-gap-report.md#33-发布管理)、[4](verl-npu-gpu-gap-report.md#4-历史趋势) |
| [deps.md](notes/deps.md) | 依赖管理对照、按月提交数、dependabot 情况、为什么 NPU 依赖没有写进 requirements / pyproject | 主报告 [3.2](verl-npu-gpu-gap-report.md#32-依赖管理) |
| [deps-examples.md](notes/deps-examples.md) | 依赖管理的具体实例、SGLang 升级的时间线、nightly 镜像的更新机制、镜像构建长期失败的原因、GPU 改动依赖文件时 NPU 侧的反应 | 主报告 [3.2](verl-npu-gpu-gap-report.md#32-依赖管理)；补充报告 [6.5](verl-guardianship-and-failures.md#65-镜像构建)、[8](verl-guardianship-and-failures.md#8-gpu-侧改动依赖文件时npu-侧能否提前发现) |
| [pr-pipeline.md](notes/pr-pipeline.md) | 62 个工作流的建档表、成对工作流的逐项差异、每个 PR 工作流的作用、用例数量、场景类型与基座模型的对应关系、按实际效果的分维度对比、PR 路由与覆盖率推荐的实际效果、PR Checks 维度、执行效率与刷量对比 | 主报告 [3.4](verl-npu-gpu-gap-report.md#34-pr-流水线) |
| [ai-capabilities.md](notes/ai-capabilities.md) | 仓库里调用大模型的环节及其运行情况、面向编码代理的配置、评审机器人的覆盖、规则类自动化对照、AI 能力上 NPU 与 GPU 的差距 | 主报告 [3.12](verl-npu-gpu-gap-report.md#312-ai-能力在看护中的使用) |
| [nightly.md](notes/nightly.md) | 定时工作流的运行历史、job 级失败位置、回归判定机制、每日覆盖率采集任务、GPU 合入后测试与 NPU 对应工作流的对照 | 主报告 [3.5](verl-npu-gpu-gap-report.md#35-nightly-流水线与稳定性)；补充报告 [5.2](verl-guardianship-and-failures.md#52-npu-定时任务)、[7](verl-guardianship-and-failures.md#7-每日覆盖率采集任务) |
| [tests.md](notes/tests.md) | 测试文件清单、各 CI 入口的测试集合、典型 PR 上执行的任务、NPU 分支统计 | 主报告 [3.6](verl-npu-gpu-gap-report.md#36-测试覆盖范围) |
| [models.md](notes/models.md) | 后端、引擎、算法、模型和功能的逐项对照，平台抽象层对比 | 主报告 [3.7](verl-npu-gpu-gap-report.md#37-模型算法后端与功能支持) |
| [recipes-docs.md](notes/recipes-docs.md) | 两个 recipe 仓库的对比、按实际内容的覆盖范围对照、文档提及差距的逐项清单 | 主报告 [3.8](verl-npu-gpu-gap-report.md#38-recipe)、[3.9](verl-npu-gpu-gap-report.md#39-文档与-release-notes-中的提及差距) |
| [verl-recipe-catalog.md](notes/verl-recipe-catalog.md) | verl-recipe 的 39 个目录按用途归类，逐个说明用途、运行方式、verl 版本要求和昇腾支持证据 | 主报告 [3.8](verl-npu-gpu-gap-report.md#38-recipe) |
| [merge-governance.md](notes/merge-governance.md) | PR 合入情况对比、被标记的 PR 清单、12 月带失败 NPU job 和 GPU job 合入的 PR 分类、社区活跃度 | 主报告 [3.10](verl-npu-gpu-gap-report.md#310-pr-合入把关)、[3.11](verl-npu-gpu-gap-report.md#311-社区维护活跃度) |
| [guardianship-gpu.md](notes/guardianship-gpu.md) | GPU 侧看护机制、覆盖范围和成功率的证据 | 补充报告 [2](verl-guardianship-and-failures.md#2-gpu-侧的看护机制)、[3](verl-guardianship-and-failures.md#3-gpu-为什么没有-nightly)、[4](verl-guardianship-and-failures.md#4-看护范围)、[5](verl-guardianship-and-failures.md#5-近一个月的成功率) |
| [failures-npu.md](notes/failures-npu.md) | NPU 侧近一个月每次失败的运行记录和原因归类、基线检查明细、镜像构建失败的根因 | 补充报告 [6](verl-guardianship-and-failures.md#6-npu-侧近一个月的失败原因) |

## 说明

- 结论来自对仓库、提交历史和 GitHub 运行记录的只读分析，没有在真实硬件上运行测试。数据截至 2026-12-22，PR 路由运行的统计和 12 月带失败 NPU job 和 GPU job 合入 PR 的分类到 2026-12-23 至 12-24；PR 阶段各工作流的作用、用例数量和模型覆盖统计到 2026-12-24；AI 能力的统计到 2026-12-24；镜像构建、recipe 实际覆盖、覆盖率推荐效果等部分在 2026-12-23 至 12-24 补充核实；verl-recipe 的逐个说明基于该仓库 2026-12-17 的提交 `fa64d1c`。
- 两份报告的快照不同：主报告基于 main 分支提交 `45a81b6e`（v0.10.0）；补充报告基于 main 分支提交 `4323e8ec`，统计窗口是 2026-11-23 至 2026-12-22。
- 证据标注：主报告用〔推断〕〔未能核实〕，含义见主报告第 2 章；补充报告和笔记用 ✓/△/✗ 以及 [已核实] / [推断] / [未能核实]。
- 笔记中的 `repos/`、`data/`、`scripts/` 指向调研时使用的本地目录（上游仓库的克隆、原始数据、统计脚本），这些内容没有收录。
