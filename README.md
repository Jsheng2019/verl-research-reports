# verl 调研报告

对 verl 社区（`verl-project/verl`，原 `volcengine/verl`）的调研，比较昇腾 NPU 与 GPU 在版本、依赖、CI、测试覆盖、文档和社区维护等方面的差距。

## 报告

| 报告 | 回答的问题 | 基线 |
| --- | --- | --- |
| [verl 社区中昇腾 NPU 与 GPU 的差距调研报告](verl-npu-gpu-gap-report.md) | 差距在哪里，影响多大，怎样补齐 | main 分支提交 `45a81b6e`，v0.10.0 |
| [GPU 与 NPU 的看护机制对比及近一个月的运行情况](verl-guardianship-and-failures.md) | 两侧怎样看护代码，成功率如何，NPU 为什么失败，镜像构建失败时发生了什么，测试覆盖是否齐全，依赖升级时 NPU 能否提前发现 | main 分支提交 `4323e8ec`，数据窗口 2026-11-23 至 2026-12-22 |

## 证据笔记

`notes/` 目录按维度保存两份报告引用的证据。

| 文件 | 内容 |
| --- | --- |
| `notes/release-trend.md` | 发布节奏、release notes 逐版本统计、依赖版本表、镜像与发布流程 |
| `notes/deps.md` | 依赖管理对照、按月提交数、dependabot 情况 |
| `notes/deps-examples.md` | 依赖管理的具体实例、SGLang 升级的时间线、nightly 镜像的更新机制、镜像构建长期失败的原因、GPU 改动依赖文件时 NPU 侧的反应 |
| `notes/pr-pipeline.md` | 62 个工作流的建档表、成对工作流的逐项差异、PR 路由机制 |
| `notes/nightly.md` | 定时工作流的运行历史、job 级失败位置、回归判定机制、每日覆盖率采集任务、GPU 合入后测试与 NPU 对应工作流的比较 |
| `notes/tests.md` | 测试文件清单、各 CI 入口的测试集合、NPU 分支统计 |
| `notes/models.md` | 后端、引擎、算法、模型和功能的逐项对照，平台抽象层对比 |
| `notes/recipes-docs.md` | 两个 recipe 仓库的对比、按实际内容的覆盖范围对照、文档提及差距的逐项清单 |
| `notes/merge-governance.md` | PR 合入情况对比、被标记的 PR 清单、社区活跃度 |
| `notes/guardianship-gpu.md` | GPU 侧看护机制、覆盖范围和成功率的证据 |
| `notes/failures-npu.md` | NPU 侧近一个月每次失败的运行记录和原因归类、基线检查明细、镜像构建失败的根因 |

## 说明

- 结论来自对仓库、提交历史和 GitHub 运行记录的只读分析，没有在真实硬件上运行测试。数据截至 2026-12-22，PR 路由运行的统计到 2026-12-23。
- 笔记中的 `repos/`、`data/`、`scripts/` 指向调研时使用的本地目录，分别是上游仓库的克隆、原始数据和统计脚本。这些内容没有收录。
- 〔推断〕和〔未能核实〕的含义见主报告第 2 章。
