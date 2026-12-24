# 上游主仓 NPU 相关 PR 的合入情况与社区维护活跃度

> 对应报告：主报告 [3.10 PR 合入把关](../verl-npu-gpu-gap-report.md#310-pr-合入把关)、[3.11 社区维护活跃度](../verl-npu-gpu-gap-report.md#311-社区维护活跃度)

调研日期：2026-12-22（第 8、9 节与附录 B、C 的数据截至 2026-12-23）。范围：只看 `verl-project/verl`。第 1 至 7 节的数字可以用 `scripts/merge-governance/` 下的脚本从 `data/merge-governance/` 中的数据重新算出；第 8、9 节的 12 月失败 job 明细来自 GitHub Actions 的 PR 检查结果和工作流日志。

## 目录

- [1. 口径与方法](#1-口径与方法)
- [2. 合入规则](#2-合入规则)
- [3. 对比结果](#3-对比结果)
  - [3.1 全部历史（落在 main 上的已合并 PR）](#31-全部历史落在-main-上的已合并-pr)
  - [3.2 有检查数据的 1,068 个 PR（2026-01-28 至 2026-12-22）](#32-有检查数据的-1068-个-pr2026-01-28-至-2026-12-22)
  - [3.3 合入时 NPU 专属检查的实际状态](#33-合入时-npu-专属检查的实际状态)
  - [3.4 失败检查与合入时间的先后](#34-失败检查与合入时间的先后)
  - [3.5 各项检查的失败占比](#35-各项检查的失败占比)
- [4. 被标记的 NPU 相关 PR](#4-被标记的-npu-相关-pr)
  - [4.1 同时零批准且带失败检查的 PR](#41-同时零批准且带失败检查的-pr)
  - [4.2 NPU 为主组全部零批准合入的 PR（8 个）](#42-npu-为主组全部零批准合入的-pr8-个)
  - [4.3 被标记的 136 个 NPU 为主 PR 的构成](#43-被标记的-136-个-npu-为主-pr-的构成)
  - [4.4 合入时的情形](#44-合入时的情形)
- [5. 相邻发现：非 NPU 专属 PR 带着失败的 NPU 检查合入](#5-相邻发现非-npu-专属-pr-带着失败的-npu-检查合入)
- [6. 社区维护活跃度](#6-社区维护活跃度)
  - [6.1 按月合入数量（落在 main 上的已合并 PR）](#61-按月合入数量落在-main-上的已合并-pr)
  - [6.2 作者与合入者](#62-作者与合入者)
  - [6.3 提交邮箱域名](#63-提交邮箱域名)
  - [6.4 评审参与](#64-评审参与)
- [7. issue](#7-issue)
- [8. 2026 年 12 月带失败 NPU job 合入的 PR 与失败原因](#8-2026-年-12-月带失败-npu-job-合入的-pr-与失败原因)
  - [8.1 口径与范围](#81-口径与范围)
  - [8.2 失败原因分类（86 个 job）](#82-失败原因分类86-个-job)
  - [8.3 按 PR 归责](#83-按-pr-归责)
  - [8.4 合入治理数据](#84-合入治理数据)
  - [8.5 时间线索](#85-时间线索)
  - [8.6 回答：是否都是依赖或镜像适配问题](#86-回答是否都是依赖或镜像适配问题)
- [9. 2026 年 12 月带失败 GPU job 合入的 PR 与失败原因](#9-2026-年-12-月带失败-gpu-job-合入的-pr-与失败原因)
  - [9.1 口径与范围](#91-口径与范围)
  - [9.2 失败原因分类（53 个 job）](#92-失败原因分类53-个-job)
  - [9.3 按 PR 归责](#93-按-pr-归责)
  - [9.4 合入治理数据](#94-合入治理数据)
  - [9.5 时间线索](#95-时间线索)
  - [9.6 与 NPU 侧的对比](#96-与-npu-侧的对比)
- [10. 结论](#10-结论)
  - [已核实](#已核实)
  - [推断](#推断)
  - [未能核实](#未能核实)
- [附录 A：合入时带失败或超时检查的 NPU 相关 PR（206 个）](#附录-a合入时带失败或超时检查的-npu-相关-pr206-个)
- [附录 B：2026 年 12 月带失败 NPU job 合入的 35 个 PR](#附录-b2026-年-12-月带失败-npu-job-合入的-35-个-pr)
- [附录 C：2026 年 12 月带失败 GPU job 合入的 26 个 PR](#附录-c2026-年-12-月带失败-gpu-job-合入的-26-个-pr)

## 1. 口径与方法

- **数据来源**：本地克隆的 main 分支（提交 `45a81b6e`）、GitHub GraphQL 接口返回的 3,465 个已合并 PR、搜索接口返回的 issue。
- **统计对象**：目标分支为 main 的已合并 PR 共 3,363 个，其中 3,360 个落在 main 的线性历史上，纳入统计。另有 83 个 PR 直接合入 release 分支（`release/v0.8.0` 44 个、`release/v0.7.1` 19 个、`release/v0.9.1` 8 个、`release/v0.9.0` 6 个、`release/v0.10.0` 6 个），不在本次统计内。
- **main 的历史形态**：3,408 个提交全部是 squash 合入或直接推送，没有合并提交；其中 3,370 个提交的标题带 PR 编号。
- **分组**：四组互斥，按“NPU 为主”“顺带触及 NPU”“GPU 专属”“其余”的顺序判定。
  - NPU 为主（534 个）：标题含 NPU、Ascend、torch_npu、vllm-ascend、CANN、910x、MindSpeed、HCCL、Huawei、Atlas、昇腾之一，或改动文件全部位于名称含 npu 或 ascend 的路径。其中 489 个靠标题命中，45 个靠路径判定。
  - 顺带触及 NPU（153 个）：标题不含上述词，但部分改动文件位于名称含 npu 或 ascend 的路径。这一组的作者和合入者以通用维护者为主，行为更接近“其余”组。
  - GPU 专属（82 个）：不含 NPU 条件，标题含 CUDA、NVIDIA、H100、H200、H800、H20、B200、GB200、A100、L20、L40、TRT-LLM、TensorRT、NCCL、NVFP4、NVLink、Blackwell、Hopper、DeepGEMM、cuDNN、CUTLASS、NVSHMEM 之一。
  - 其余（2,591 个）：以上都不满足。
- **分类的局限**：分组只看标题和文件路径。归入“其余”的 PR 中有 71 个的正文提到了 NPU 或 Ascend，所以 NPU 相关的数量是偏保守的估计。
- **强制合入的定义**：合入时没有任何有效的批准评审，或最后一个提交上存在结论为失败、错误或超时的检查。
- **检查数据只覆盖一段时间**：GitHub 只能查到 2026-01-28 之后合入的 1,068 个 PR 的检查结果，之前合入的 2,317 个 PR 没有检查数据。所有涉及检查的指标都只在这 1,068 个 PR 上计算，其中 24 个 PR 的检查数量达到单次查询的上限 100 项，可能存在遗漏。
- **检查状态的含义**：取的是 PR 最后一个提交上每项检查的当前结论。把每项检查的结束时间与合入时间对比，可以区分“合入时失败已经出现”和“合入之后检查才结束”两种情况。

## 2. 合入规则

- 已核实：仓库只有一个规则集 `protect-main`（状态为 active），对 main 生效的规则只有“禁止删除”和“禁止非快进”两条，没有要求评审批准或状态检查的规则，也没有绕过名单。来源：`GET /repos/verl-project/verl/rulesets/2879196`。
- 未能核实：经典分支保护（branch protection）的设置需要管理员权限才能读取。
- 推断：窗口内有 15.0% 的普通 PR 在零批准的情况下合入，说明评审批准至少不是对所有合入者强制生效的。

## 3. 对比结果

### 3.1 全部历史（落在 main 上的已合并 PR）

| 组 | 数量 | 零批准合入 | 本人合入 | 创建到合入中位数（小时） | 24 小时内合入 |
|---|---|---|---|---|---|
| NPU 为主 | 534 | 1.5% | 3.0% | 16.3 | 59.4% |
| 顺带触及 NPU | 153 | 11.1% | 24.8% | 28.6 | 45.1% |
| GPU 专属 | 82 | 13.4% | 13.4% | 19.4 | 53.7% |
| 其余 | 2,591 | 7.5% | 16.3% | 15.4 | 59.5% |

NPU 为主组的批准数分布是：0 个批准 8 个，1 个批准 504 个，2 个及以上 22 个。

去掉 7 位最活跃的合入者本人提交的 PR 后（wucong25、wuxibin89、vermouth1992、eric-haibin-lin、PeterSH6、ETOgaosion、tongyx361）：

| 组 | 其他人提交的 PR | 其中零批准 | 其中本人合入 |
|---|---|---|---|
| NPU 为主 | 501 / 534 | 0.4% | 0.4% |
| 顺带触及 NPU | 97 / 153 | 1.0% | 2.1% |
| GPU 专属 | 67 / 82 | 6.0% | 0.0% |
| 其余 | 1,930 / 2,591 | 3.5% | 2.6% |

按年份看零批准合入的比例：NPU 为主组 2025 年（110 个）为 0.0%，2026 年（424 个）为 1.9%；其余组 2025 年（1,621 个）为 3.6%，2026 年（932 个）为 11.2%。

### 3.2 有检查数据的 1,068 个 PR（2026-01-28 至 2026-12-22）

| 组 | 数量 | 零批准合入 | 带失败或超时检查合入 | 两者兼有 | 本人合入 | 检查汇总为成功 | 仍有未结束的检查 |
|---|---|---|---|---|---|---|---|
| NPU 为主 | 346 | 2.3% | 39.3% | 1.7% | 1.7% | 54.3% | 6.4% |
| 顺带触及 NPU | 85 | 17.6% | 82.4% | 15.3% | 21.2% | 11.8% | 7.1% |
| GPU 专属 | 45 | 17.8% | 62.2% | 11.1% | 15.6% | 33.3% | 8.9% |
| 其余 | 592 | 15.0% | 73.1% | 12.0% | 12.5% | 20.8% | 9.8% |

带失败检查合入的 PR 按月统计（带失败检查合入 / 有检查数据）：

| 月份 | NPU 为主 | 顺带触及 NPU | GPU 专属 | 其余 |
|---|---|---|---|---|
| 2026-04 | 20/32（62.5%） | 10/10 | 8/10 | 62/68（91.2%） |
| 2026-05 | 19/36（52.8%） | 11/12 | 3/7 | 67/79（84.8%） |
| 2026-06 | 16/36（44.4%） | 10/11 | 2/3 | 55/69（79.7%） |
| 2026-07 | 15/37（40.5%） | 5/7 | 2/2 | 62/69（89.9%） |
| 2026-08 | 10/34（29.4%） | 7/9 | 3/3 | 63/72（87.5%） |
| 2026-09 | 12/36（33.3%） | 7/7 | 1/1 | 46/53（86.8%） |
| 2026-10 | 14/31（45.2%） | 5/5 | 5/6 | 37/53（69.8%） |
| 2026-11 | 15/45（33.3%） | 8/11（72.7%） | 2/6 | 26/57（45.6%） |
| 2026-12 | 15/51（29.4%） | 7/10（70.0%） | 2/3 | 15/56（26.8%） |

2026 年 1 月到 3 月有检查数据的 PR 只有 31 个，且都带失败检查合入的比例为 0，样本太少，没有列入。

### 3.3 合入时 NPU 专属检查的实际状态

“NPU 专属检查”指名称含 Ascend 或 npu 的检查。

| 组 | 未出现 NPU 专属检查 | 出现且通过 | 出现且有失败 | 全部被跳过 | 有被取消 |
|---|---|---|---|---|---|
| NPU 为主（346） | 157（45.4%） | 72（20.8%） | 96（27.7%） | 15（4.3%） | 6（1.7%） |
| 顺带触及 NPU（85） | 8 | 9 | 61 | 0 | 7 |
| GPU 专属（45） | 18 | 2 | 25 | 0 | 0 |
| 其余（592） | 140 | 45 | 379 | 3 | 25 |

在 NPU 专属检查实际运行过的 189 个 NPU 为主 PR 中，合入时这些检查通过的有 72 个（38.1%），有失败的有 96 个（50.8%）。

### 3.4 失败检查与合入时间的先后

| 组 | 带失败检查合入 | 失败在合入前已全部结束 | 部分在合入后结束 | 全部在合入后结束 |
|---|---|---|---|---|
| NPU 为主 | 136 | 108（79.4%） | 12 | 16 |
| 顺带触及 NPU | 70 | 45（64.3%） | 15 | 10 |
| GPU 专属 | 28 | 18（64.3%） | 5 | 5 |
| 其余 | 433 | 218（50.3%） | 107 | 108 |

NPU 为主组中，最后一项失败检查结束到合入的时间中位数是 0.7 小时。

### 3.5 各项检查的失败占比

- 没有任何一项检查在 NPU 为主组的失败占比比其余组高出 3 个百分点以上。唯一略高的是标题格式检查 `check-title`，NPU 为主组为 11.6%，其余组为 8.6%。
- 多项检查在 NPU 为主组的失败占比明显更低，例如 `e2e_ppo_trainer_megatron-qwen3`（6.4% 对 23.0%）、`vllm_ascend`（6.6% 对 21.3%）、`npu_unit_tests`（6.6% 对 19.1%）、`E2E Ascend testing for RL training scenarios of VLM models`（6.9% 对 18.6%）。

## 4. 被标记的 NPU 相关 PR

完整清单见附录 A，共 206 个：NPU 为主 136 个，顺带触及 NPU 70 个。

### 4.1 同时零批准且带失败检查的 PR

- NPU 为主组有 6 个：[#5942](https://github.com/verl-project/verl/pull/5942)、[#6562](https://github.com/verl-project/verl/pull/6562)、[#8888](https://github.com/verl-project/verl/pull/8888)、[#9110](https://github.com/verl-project/verl/pull/9110)、[#9146](https://github.com/verl-project/verl/pull/9146)、[#9403](https://github.com/verl-project/verl/pull/9403)。
- 顺带触及 NPU 组有 13 个，例如 [#5870](https://github.com/verl-project/verl/pull/5870)、[#8287](https://github.com/verl-project/verl/pull/8287)、[#8500](https://github.com/verl-project/verl/pull/8500)、[#8978](https://github.com/verl-project/verl/pull/8978)。

### 4.2 NPU 为主组全部零批准合入的 PR（8 个）

| PR | 日期 | 作者与执行合入者 | 创建到合入 | 失败检查数 | 说明 |
|---|---|---|---|---|---|
| [#5942](https://github.com/verl-project/verl/pull/5942) | 2026-04-09 | wuxibin89 合入自己的 PR | 0 小时 | 9 | 回滚一个 Megatron 在 NPU 上的改动；合入前已有 3 项检查失败 |
| [#6562](https://github.com/verl-project/verl/pull/6562) | 2026-06-04 | quancs 提交，wuxibin89 合入 | 66 小时 | 7 | Ascend 上的 mxfp8 训练支持；wuxibin89 的批准在合入前被撤销，大部分检查在合入前 2 分钟被取消，7 项失败检查都在合入后才结束 |
| [#6889](https://github.com/verl-project/verl/pull/6889) | 2026-06-29 | wucong25 提交，wuxibin89 合入 | 2 小时 | 0 | CI 镜像改动 |
| [#8888](https://github.com/verl-project/verl/pull/8888) | 2026-11-30 | wuxibin89 合入自己的 PR | 61 小时 | 1 | CUDA 与 Ascend 的融合算子优化 |
| [#9110](https://github.com/verl-project/verl/pull/9110) | 2026-12-08 | wuxibin89 合入自己的 PR | 0 小时 | 10 | Ascend 的 TileLang 后端；创建 7 分钟后合入，失败检查全部在合入后才结束 |
| [#9146](https://github.com/verl-project/verl/pull/9146) | 2026-12-09 | wuxibin89 合入自己的 PR | 1 小时 | 2 | Ascend 910 的 UB 溢出修复；失败检查在合入后约 12 分钟才结束 |
| [#9185](https://github.com/verl-project/verl/pull/9185) | 2026-12-14 | jianjunzhong 提交，wuxibin89 合入 | 70 小时 | 0 | 通过 CANN ACL 和 NVML 解析设备编号 |
| [#9403](https://github.com/verl-project/verl/pull/9403) | 2026-12-21 | wuxibin89 合入自己的 PR | 1 小时 | 1 | CUDA 与 Ascend 的多标签交叉熵算子 |

8 个中有 6 个是 wuxibin89 或 wucong25 提交并自行安排合入的 PR；由外部贡献者提交的只有 #6562 和 #9185 两个。

### 4.3 被标记的 136 个 NPU 为主 PR 的构成

- **失败的检查属于哪类**：只涉及 NPU 专属检查 48 个，既涉及 NPU 专属检查也涉及其他检查 48 个，只涉及非 NPU 检查 40 个。合计 96 个（70.6%）带有 NPU 专属检查失败。
- **改动类型**：含代码或测试 103 个，只改 CI、镜像或脚本 20 个，纯文档 13 个。在窗口内全部 NPU 为主 PR 中，含代码或测试的 PR 带失败检查合入的比例是 103/188（54.8%），纯文档是 13/65（20.0%），只改 CI 或镜像是 20/91（22.0%）。
- **评审与合入**：批准数为 0 的 6 个，为 1 的 125 个，为 2 及以上的 5 个。执行合入的人同时是批准人的有 127 个，作者本人合入的有 5 个。
- **执行合入者**：wucong25 合入 95 个，wuxibin89 合入 32 个，beirong8kmiles 合入 8 个，tardis-key 合入 1 个。
- **出现最多的失败检查**：`check-title` 40 次，`E2E Ascend testing for RL training scenarios of VLM models` 24 次，`npu_unit_tests` 23 次，`vllm_ascend` 23 次，`e2e_ppo_trainer_megatron-qwen3` 22 次。

### 4.4 合入时的情形

以下都是从数据中直接读出的事实，括号里是对含义的推断。

1. **合入时失败大多已经可见。** 136 个中有 108 个（79.4%）是在全部失败检查结束之后才合入的，最后一次失败到合入的中位间隔是 0.7 小时。（执行合入的人合入时能看到这些失败。）
2. **批准和合入通常由同一人完成。** 136 个中有 127 个的执行合入者本人就是批准人，wucong25 一人合入 95 个。
3. **这些失败大多不能用“当时这项检查大家都失败”来解释。** 91 个（66.9%）PR 至少有一项失败检查，在合入前后 7 天内的其他 PR 上失败率低于 20%。所有失败检查在当时其他 PR 上的失败率都不低于 50% 的只有 21 个（15.4%）。
4. **几乎没有书面说明。** 136 个 PR 中只有 16 个有真人的评论文字，其余的批准都没有留言。明确说明失败与改动无关的只有 [#6777](https://github.com/verl-project/verl/pull/6777)，作者写道“the three ci breaks are unrelated to this pr”。
5. **纯文档 PR 也带着失败的端到端检查合入。** 13 个纯文档 PR 带失败检查合入，失败的都是非 NPU 检查，例如 [#5913](https://github.com/verl-project/verl/pull/5913)、[#6399](https://github.com/verl-project/verl/pull/6399)、[#6534](https://github.com/verl-project/verl/pull/6534)。（文档改动不会导致端到端测试失败。）
6. **标题格式检查经常处于失败状态。** 136 个中有 40 个的 `check-title` 处于失败状态。
7. **没有集中在版本发布前合入。** 被标记的 NPU 为主 PR 中，合入后 7 天内就有新版本的占 14.0%，窗口内全部 NPU 为主 PR 的这一比例是 13.3%。
8. **少数是在检查结束前合入的。** #9110、#9146、#5942 都是创建后 1 小时内由作者本人合入，失败检查在合入后才出现。

为什么在失败可见的情况下仍然合入，PR 页面上没有留下说明，这一点未能核实。

## 5. 相邻发现：非 NPU 专属 PR 带着失败的 NPU 检查合入

- 在“其余”组中，NPU 专属检查出现过的 452 个 PR 里有 379 个（83.8%）在这些检查有失败的状态下合入，通过的只有 45 个（10.0%）。
- “GPU 专属”组中 NPU 专属检查出现过的 27 个 PR 里有 25 个带失败合入。
- 按月看，出现 NPU 专属检查的非 NPU 专属 PR 中带失败合入的比例：2026 年 4 月 71.0%（49/69），5 月 94.2%（65/69），6 月 82.5%（52/63），7 月 81.8%（54/66），8 月 85.5%（59/69），9 月 86.5%（45/52），10 月 100%（42/42），11 月 79.3%（23/29），12 月 76.2%（16/21）。
- 窗口内所有 PR 上，通过率最低的几项 NPU 专属检查是 `e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend`（45.8%，出现 179 次）、`e2e_ppo_trainer_megatron-deepseek_ascend`（47.1%，444 次）、`vllm_ascend`（56.7%，550 次）、`e2e_ppo_trainer_fsdp_vllm_ascend`（56.1%，465 次）、`npu_unit_tests`（61.4%，596 次）。完整数据在 `data/merge-governance/baseline_summary.txt`。
- 推断：对非 NPU 专属的 PR，NPU 专属检查实际上没有起到合入门禁的作用。这些失败来自 PR 自身的改动还是 CI 环境，未能核实。

## 6. 社区维护活跃度

### 6.1 按月合入数量（落在 main 上的已合并 PR）

| 月份 | 全部 | NPU 为主 | 顺带触及 NPU | NPU 相关占比 |
|---|---|---|---|---|
| 2025-03 | 135 | 1 | 2 | 2.2% |
| 2025-06 | 210 | 7 | 6 | 6.2% |
| 2025-09 | 136 | 18 | 3 | 15.4% |
| 2025-11 | 132 | 31 | 2 | 25.0% |
| 2025-12 | 162 | 21 | 2 | 14.2% |
| 2026-01 | 164 | 22 | 10 | 19.5% |
| 2026-02 | 125 | 26 | 9 | 28.0% |
| 2026-03 | 141 | 36 | 10 | 32.6% |
| 2026-04 | 141 | 34 | 11 | 31.9% |
| 2026-05 | 143 | 36 | 12 | 33.6% |
| 2026-06 | 125 | 36 | 11 | 37.6% |
| 2026-07 | 127 | 37 | 7 | 34.6% |
| 2026-08 | 131 | 34 | 10 | 33.6% |
| 2026-09 | 103 | 36 | 7 | 41.7% |
| 2026-10 | 99 | 31 | 5 | 36.4% |
| 2026-11 | 119 | 45 | 11 | 47.1% |
| 2026-12（截至 22 日） | 120 | 51 | 10 | 50.8% |

2025 年 3 月之前没有归入 NPU 相关的 PR。2025 年 4、5、7、8、10 月的 NPU 相关占比分别是 3.2%、4.5%、9.7%、8.6%、7.3%。NPU 为主组每月的作者数在 2026 年 3 月达到 21 人，11 月和 12 月是 11 人和 12 人。

### 6.2 作者与合入者

- NPU 为主组共 534 个 PR，作者 101 人，前 5 位作者占 39.7%。提交最多的是 lxb007981（82 个）、yyyy2000（47 个）、FightingZhen（40 个）、wucong25（23 个）、ji-huazhong（20 个）。
- NPU 为主组的执行合入者共 11 人：wucong25 合入 310 个（58.1%），wuxibin89 合入 108 个，vermouth1992 合入 58 个，前 3 位合计占 89.1%。其余组的执行合入者有 26 人，前 3 位合计占 79.1%。
- wucong25 同时是主仓 `.github/CODEOWNERS` 中 `/docs/ascend_tutorial` 的负责人。
- 几乎所有 PR 都是从 fork 提交的：NPU 为主组 99.1%，其余组 91.4%。

### 6.3 提交邮箱域名

按 main 上 squash 提交的作者邮箱统计。邮箱是作者在 git 中自行配置的，使用匿名邮箱或个人邮箱的作者无法判断归属，所以这张表只能作为参考。

| 组 | 匿名邮箱 | huawei.com 与 h-partners.com | bytedance.com | nvidia.com | 其他个人或机构邮箱 |
|---|---|---|---|---|---|
| NPU 为主（534） | 115（21.5%） | 102（19.1%） | 未进入前 8 位 | 未进入前 8 位 | 317 |
| 顺带触及 NPU（153） | 50 | 4 | 30 | 未进入前 8 位 | 69 |
| GPU 专属（82） | 43 | 未进入前 8 位 | 15 | 9 | 15 |
| 其余（2,591） | 807 | 未进入前 8 位 | 388 | 66 | 1,330 |

NPU 为主组的个人邮箱以 qq.com（109 个）、hotmail.com（86 个）、gmail.com（66 个）、163.com（27 个）为主。

### 6.4 评审参与

“核心评审人”指在“其余”组 PR 上批准次数最多的前 15 位真人。

| 组 | 有批准的 PR | 其中至少 1 位核心评审人批准 | 批准人全部不是核心评审人 | 不同批准人数 | 前 3 位批准人占全部批准 | 创建到首次批准中位数（小时） | 24 小时内获得首次批准 |
|---|---|---|---|---|---|---|---|
| NPU 为主 | 98.5% | 93.3% | 6.7% | 13 | 85.9% | 15.5 | 61.4% |
| 顺带触及 NPU | 88.9% | 97.1% | 2.9% | 16 | 78.9% | 40.0 | 42.6% |
| GPU 专属 | 86.6% | 97.2% | 2.8% | 12 | 75.9% | 17.9 | 58.9% |
| 其余 | 92.5% | 97.1% | 2.9% | 54 | 72.0% | 12.1 | 61.8% |

- NPU 为主组的批准人是 wucong25（318 次）、wuxibin89（98 次）、vermouth1992（55 次）、FightingZhen（27 次）、ji-huazhong（22 次）、beirong8kmiles（16 次）等。
- 批准到合入的时间中位数在四组里都是 0 小时，即批准人通常在批准后立即合入。
- 带 `Ascend` 标签的 PR 共 130 个，其中 101 个属于 NPU 为主组，占该组的 18.9%。
- NPU 为主组中有 349 个（65.4%）的改动文件全部位于名称含 npu 或 ascend 的路径。

## 7. issue

“NPU 相关 issue”指标题、正文或评论中提到 npu 或 ascend 的 issue，来自搜索接口。

| 口径 | 数量 | 未关闭 | 已关闭 | 已关闭中标记为已完成 | 关闭用时中位数（天数） | 7 天内关闭 | 30 天内关闭 | 未关闭 issue 的存在时间中位数（天数） |
|---|---|---|---|---|---|---|---|---|
| 全部 issue | 2,941 | 728（24.8%） | 75.2% | 53.2% | 183 | 33.1% | 42.7% | 281 |
| NPU 相关 | 301 | 106（35.2%） | 64.8% | 75.4% | 15 | 45.1% | 60.0% | 233 |
| 非 NPU 相关 | 2,640 | 622（23.6%） | 76.4% | 51.1% | 217 | 32.0% | 41.0% | 289 |

- “已关闭中标记为已完成”的比例以已关闭的 issue 为分母。NPU 相关 issue 中被标记为“未计划”而关闭的占已关闭的 24.6%，非 NPU 相关 issue 为 48.6%。
- 只按标题判断，NPU 相关 issue 有 98 个，其中 21 个未关闭。带 `Ascend` 标签的 issue 有 48 个，44 个已关闭且全部标记为已完成，关闭用时中位数为 0 天。
- 评论情况：NPU 相关 issue 的评论数中位数是 2，14.0% 没有任何评论，未关闭的里面这一比例是 17.9%；全部 issue 的对应数字是 11.5% 和 17.7%。
- NPU 相关 issue 的创建数量在 2026 年 6 月最多（38 个），2026 年 12 月截至 22 日有 13 个。


## 8. 2026 年 12 月带失败 NPU job 合入的 PR 与失败原因

### 8.1 口径与范围

- **时间范围**：2026-12-01 至 2026-12-23 合入 `main` 的 PR，共 **129 个**。数据抓取于 2026-12-24，12-24 当天没有新的合入。
- **入选条件**：PR 最终 head commit 的 check rollup 中存在结论为 `FAILURE`、`ERROR` 或 `TIMED_OUT` 的 NPU job。既包括 12-04 之后 `Precision tests (Ascend)` 工作流下的子 job，也包括此前独立 NPU 工作流的 job。
- **结果**：**35 个 PR** 带有失败的 NPU job，共 **86 个失败 job 实例**。另有 **19 个被取消的 NPU job**，分布在 `#8721、#9009、#9338、#9419、#9467` 五个 PR 上，没有计入失败；`#8965` 只有被取消的 NPU job、没有失败的 NPU job，因此不在 35 个 PR 内。
- **“强制合入”的说明**：第 2 节已经核实，`main` 没有要求状态检查通过的规则，所以这里统计的是“最终提交上存在失败 NPU job 的已合入 PR”，不代表每次合入都是维护者主动绕过了门禁。35 个 PR 中有 13 个在合入时失败的 NPU job 还没有结束，其中 8 个的全部失败 job 在合入后才开始。
- **核对方式**：对 86 个失败 job 对应的 71 个不同 workflow run 下载了完整日志压缩包，按测试失败摘要、traceback、失败步骤和启动时打印的包版本逐条核对。

### 8.2 失败原因分类（86 个 job）

按根因分为三组，互不重叠。子类的 job 数为失败 job 实例数，一个 PR 可以在多个子类中出现。

| 大类 | 子类 | 失败 job | 涉及 PR | 根因与日志证据 |
| --- | --- | ---: | ---: | --- |
| A. NPU 镜像 / 依赖 / 工具链适配 | SGLang 1.0.0 API 未同步：`admin_auth_headers` | 14 | 7 | 7 个 PR 各 2 个 job（`e2e_ppo_trainer_fsdp_sglang_ascend`、`reward_model_sglang_ascend`）：`ImportError: cannot import name 'admin_auth_headers' from 'sglang.srt.utils.auth'`。`#8899、#9078、#9084、#9089、#9106、#9110、#9146`。示例：[#9078 job 146378828762](https://github.com/verl-project/verl/actions/runs/47743159166/job/146378828762) |
| A. NPU 镜像 / 依赖 / 工具链适配 | SGLang 1.0.0 镜像缺 `flashinfer_python>=0.7.4` 元数据 | 5 | 5 | 每个 PR 1 个 `e2e_ppo_trainer_fsdp_sglang_ascend`：`PackageNotFoundError: No package metadata was found for flashinfer_python` / `flashinfer_python with minimum required version 0.7.4 is not installed`。`#8940、#9042、#9122、#9195、#9197`。示例：[#8940 job 149301676461](https://github.com/verl-project/verl/actions/runs/48588263763/job/149301676461) |
| A. NPU 镜像 / 依赖 / 工具链适配 | 旧 SGLang 0.5.10 镜像的 `get_device_capability` 返回 None | 7 | 7 | 每个 PR 1 个 `e2e_ppo_trainer_fsdp_sglang_ascend`：`model_runner.py:1082` 的 `if torch.cuda.get_device_capability()[0] < 8:` 触发 `TypeError: 'NoneType' object is not subscriptable`，同时 `torch.npu.get_device_capability isn't implemented!`。`#8203、#8947、#8963、#8978、#9009、#9036、#9077`。示例：[#8203 job 144235103037](https://github.com/verl-project/verl/actions/runs/47101190334/job/144235103037) |
| A. NPU 镜像 / 依赖 / 工具链适配 | 12-23 新镜像：`triton-ascend 3.6.0.post3` 下 softcap LCE UB 溢出 | 6 | 2 | `#9338`×3、`#9419`×3：`ub overflow, requires 1847296 bits while 1572864 bits available!`，失败用例为 `test_fsdp2_fused_lm_head_bias_scale_and_softcap_vs_eager[triton]`、`test_fused_linear_cross_entropy_pre_and_post_scale_with_softcap[triton]`、`test_linear_cross_entropy_bias_and_softcap_matches_pytorch[1-True-False-10.0-triton]`。示例：[#9338 job 158581180585](https://github.com/verl-project/verl/actions/runs/51331437462/job/158581180585) |
| A. NPU 镜像 / 依赖 / 工具链适配 | 12-23 新镜像：vLLM 0.34 算子异常 507035 / `_topk_log_softmax_kernel` | 4 | 3 | `#9338` 的 v1 async×1、`#9419` 的 v1 async×1 + `reward_model_vllm_ascend`×1、`#9467` 的 v1 async×1：`npuSynchronizeDevice ... error code is 507035`、`current working operator name is _topk_log_softmax_kernel`、`The UB address accessed by the VEC instruction is not aligned`，随后报 `ValueError: Received an empty list as keys`。示例：[#9338 job 158581179641](https://github.com/verl-project/verl/actions/runs/51331437462/job/158581179641) |
| A. NPU 镜像 / 依赖 / 工具链适配 | 12-23 新镜像：vLLM 0.34 配置校验 + pydantic 不可序列化 | 2 | 2 | `#9338`、`#9419` 的 `megatron_vllm_ascend` 35B job：`pydantic ValidationError: AuxOutput Connector requires prefix caching`，Ray 序列化异常时再报 `TypeError: cannot pickle 'pydantic_core._pydantic_core.ArgsKwargs' object`。示例：[#9338 job 158581180191](https://github.com/verl-project/verl/actions/runs/51331437462/job/158581180191) |
| B. 主线回归 / 主线已有用例 / 测试 mock 缺陷 | `#9106` 引入的 Triton LCE Ascend 910 UB 溢出回归（自身） | 6 | 1 | `#9106` 在 Ascend 950（256KB UB）验证，但 12-08 的 CI 在 Ascend 910（192KB UB）上 6 个 job 全部因 `MLIRCompilationError` / `bishengir-compile` / `ub overflow, requires 2129920 bits while 1572864 bits available` 失败；`#9146` 的提交说明明确写 “regressed on Ascend 910 after #9106”。示例：[#9106 job 147217572324](https://github.com/verl-project/verl/actions/runs/47989363069/job/147217572324) |
| B. 主线回归 / 主线已有用例 / 测试 mock 缺陷 | 上述回归被其他 PR 继承 | 13 | 2 | `#8899`×7、`#9110`×6，两者都合入在 `#9106` 之后、`#9146` 修复之前；同一批 LCE 测试和端到端测试因融合内核编译失败。示例：[#8899 job 148005476578](https://github.com/verl-project/verl/actions/runs/48216427779/job/148005476578) |
| B. 主线回归 / 主线已有用例 / 测试 mock 缺陷 | `#8867` LCE TileLang 用例主线失败 | 1 | 1 | 纯文档/CI PR，但 `npu_unit_tests` 在 `test_local_reduce_matches_pytorch[1-tilelang]` 报 `aclnnIsFinite` / 507035 vector core exception。示例：[#8867 job 143202263233](https://github.com/verl-project/verl/actions/runs/46804880733/job/143202263233) |
| B. 主线回归 / 主线已有用例 / 测试 mock 缺陷 | `#8203` 新增 `KVBatchMeta` 导入破坏既有测试 mock（自身） | 1 | 1 | `rollout_skip.py` 新增 `from transfer_queue import KVBatchMeta`；已有测试 `tests/utils/test_utils_skip.py` 把 `sys.modules["transfer_queue"]` 替换成只有 `kv_batch_get`/`kv_batch_put` 的 `SimpleNamespace`，于是 `ImportError: cannot import name 'KVBatchMeta'`。`#8203` 的 `gpu_unit_tests` 同样失败，说明不是 NPU 镜像缺包。示例：[#8203 job 144235103177](https://github.com/verl-project/verl/actions/runs/47101190356/job/144235103177) |
| B. 主线回归 / 主线已有用例 / 测试 mock 缺陷 | 上述 `KVBatchMeta` 问题被 `#8963` 继承 | 1 | 1 | `#8963` 合入较晚，合并基线已带上 `#8203` 的改动 |
| C. CI 基础设施 / 测试环境 / 资源 | 2-NPU runner 的 `npu-smi` 退出码 215 | 9 | 9 | `#8940、#9042、#9140、#9172、#9195、#9196、#9197、#9229、#9237`：pytest collection 时执行 `is_support_ipc()` → `get_npu_versions()` → `npu-smi info -t board -i 1`，但 K8s 给 2-NPU runner 分配的是非 0 board（例如 job 151448036184 只有 board 7），命令返回 215。由 `#9156` 拆分 2-NPU 测试后暴露，`#9254`（12-17，“discover a visible Ascend board for IPC version checks”）修复。示例：[#8940 job 149301687000](https://github.com/verl-project/verl/actions/runs/48588263553/job/149301687000) |
| C. CI 基础设施 / 测试环境 / 资源 | 分布式端口冲突 `EADDRINUSE` | 10 | 8 | `#8201`×1、`#9009`×2、`#9078`×1、`#9082`×1、`#9326`×2、`#9338`×1、`#9390`×1、`#9403`×1：报错为 `DistNetworkError ... EADDRINUSE` 或 `OSError: [Errno 98] Address already in use`，端口各不相同。GPU 侧也有同类报错，端口选取机制见 9.2 节。示例：[#8201 job 158253666495](https://github.com/verl-project/verl/actions/runs/51130201742/job/158253666495) |
| C. CI 基础设施 / 测试环境 / 资源 | K8s runner `execCpToPod` 拷贝失败 | 3 | 3 | `#8963`、`#9196`、`#9391`：`execCpToPod: listing verification did not converge for /__w/_temp after 15 attempts; the pod-side copy is incomplete or torn`。示例：[#8963 job 144363539127](https://github.com/verl-project/verl/actions/runs/47120917683/job/144363539127) |
| C. CI 基础设施 / 测试环境 / 资源 | host OOM 207001 | 2 | 1 | `#9419`：`e2e_ppo_trainer_fsdp_sglang_ascend` 在 `compute_ref_log_prob` 报 `aclrtMallocHostWithCfg, error code is 207001`；`e2e_ppo_trainer_megatron-deepseek_ascend` 在 SGLang prefill 分配 host 内存报同类错误（同时有 HCCL 65536 端口占用；后续 `CIMultiDictProxy` 不可 pickle 是 Ray 上报 aiohttp 异常时的次生错误）。示例：[#9419 job 158322478853](https://github.com/verl-project/verl/actions/runs/50973593227/job/158322478853) |
| C. CI 基础设施 / 测试环境 / 资源 | gloo 通信超时 | 1 | 1 | `#9082` 的 `reward_model_vllm_ascend`：`Timed out waiting 1800000ms for send operation to complete`。示例：[#9082 job 147145329886](https://github.com/verl-project/verl/actions/runs/47965688762/job/147145329886) |
| C. CI 基础设施 / 测试环境 / 资源 | vLLM EngineCore fork 后重复初始化 NPU | 1 | 1 | `#8721` 的 `vllm_ascend` job（实际 run 在 11-26）：`Cannot re-initialize NPU in forked subprocess. To use NPU with multiprocessing, you must use the 'spawn' start method`；与 `#8721` 的改动无关。示例：[#8721 job 139977212511](https://github.com/verl-project/verl/actions/runs/45768268892/job/139977212511) |

三大类汇总：

| 大类 | 失败 job | 占比 | 涉及 PR |
| --- | ---: | ---: | ---: |
| A. NPU 镜像 / 依赖 / 工具链适配 | 38 | 44.2% | 22 |
| B. 主线回归 / 主线已有用例 / 测试 mock 缺陷 | 22 | 25.6% | 6 |
| C. CI 基础设施 / 测试环境 / 资源 | 26 | 30.2% | 21 |
| 合计 | 86 | 100% | 35（去重） |

对用户提出的“主线依赖变更、NPU 镜像未及时适配”这一假说，可以按口径宽窄分成三档：

- **严格符合**：只算 SGLang 1.0.0 升级导致的 `admin_auth_headers`（14 个 job、7 个 PR）和 `flashinfer_python`（5 个 job、5 个 PR），共 **19 个 job、12 个 PR**。两段本质上是同一轮 SGLang 依赖升级的 NPU 侧适配滞后。
- **放宽到“NPU 镜像 / 依赖 / 工具链适配问题”**：再加上 12-23 新镜像带来的 softcap UB 溢出、vLLM 0.34 507035、pydantic 校验三类，共 12 个 job、3 个 PR，合计 **31 个 job、15 个 PR**。
- **再放宽到“旧镜像自身的兼容问题”**：再加上旧 SGLang 0.5.10 镜像的 `NoneType`（7 个 job、7 个 PR），合计 **38 个 job、22 个 PR，占全部失败 job 的 44.2%**。

其余 **48 个 job（55.8%）** 不是镜像依赖问题。

### 8.3 按 PR 归责

- **自身代码或测试引入失败：2 个 PR**
  - `#8203`：1 个 `KVBatchMeta` 失败 job（另 1 个 SGLang `NoneType` 是外部镜像问题）。
  - `#9106`：6 个 Triton LCE UB 溢出失败 job（另 2 个 `admin_auth_headers` 是外部镜像问题）。
- **继承其他 PR 合入的主线回归：3 个 PR**
  - `#8963`：继承 `#8203` 的 `KVBatchMeta`（另 2 个失败为旧 SGLang `NoneType` + `execCpToPod`）。
  - `#8899`：7 个 LCE 失败继承 `#9106`（另 2 个为 `admin_auth_headers`）。
  - `#9110`：6 个 LCE 失败继承 `#9106`（另 2 个为 `admin_auth_headers`）。
- **纯外部原因（镜像/依赖、CI 环境、主线已有用例）：30 个 PR。**

因此 **33/35** 的失败不是当前 PR 自身代码的问题；“非自身问题”并不等于“都是依赖或镜像滞后”，其中还有主线回归、测试框架和基础设施等多类原因。

### 8.4 合入治理数据

- 35 个 PR / 12 月已合入 main 的 129 个 PR = **27.1%**。
- 86 个失败 NPU job；每个 PR 的失败 job 数分布：1 个 job 的 PR 16 个，2 个 job 的 11 个，3 个 job 的 3 个，6 个 job 的 1 个（`#9338`），8 个 job 的 3 个（`#9106、#9110、#9419`），9 个 job 的 1 个（`#8899`）。
- 分组：其余 16 个、NPU 为主 12 个、顺带触及 NPU 5 个、GPU 专属 2 个。
- 批准数：0 个批准的 PR 16 个，1 个批准 18 个，2 个批准 1 个（`#9082`）；作者本人合入 11 个。
- 合入者：`wuxibin89` 28 个、`wucong25` 6 个、`beirong8kmiles` 1 个。
- 失败与合入的先后：
  - 21 个 PR 的全部失败 NPU job 在合入前已完成；
  - 1 个 PR（`#8963`）有部分失败在合入前完成；
  - 13 个 PR 在任一失败 NPU job 完成前就已合入，其中 8 个 PR 的全部失败 NPU job 在合入后才开始（`#8201、#9009、#9110、#9140、#9146、#9196、#9390、#9467`）。
  - 即“合入时已能看到至少一个失败 NPU job”的是 **22/35**，其余 13 个是合入时 NPU job 仍在运行、合入后才失败。
- 仓库 `protect-main` 规则没有 required status checks；这 35 个 PR 都是在 NPU job 最终失败的情况下合入的。

### 8.5 时间线索

1. **12-03 至 12-07：旧 SGLang 0.5.10 镜像的 `NoneType` 波次。** 日志显示 `Python 3.11.14 / sglang 0.5.10 / torch_npu 2.8.0.post2`，SGLang `model_runner.py:1082` 直接访问 `torch.cuda.get_device_capability()[0]`，该 torch_npu 告警未实现并返回 None。12-07 合入 `#8955` 后 `latest-sglang-a3-ubuntu` 切到 CANN 9.1.0 / `sglang 0.5.20`，这一类错误结束。
2. **12-07 至 12-09：SGLang 1.0.0 升级后的 `admin_auth_headers` 波次。** 主线 `#9078`（12-07 13:45 +0800 合入）在 `verl/workers/rollout/sglang/http_server_engine.py` 新增 `from sglang.srt.utils.auth import admin_auth_headers, bearer_auth_headers`；当时 NPU 镜像仍没有该符号，12-08 至 12-09 的 14 个 job 因此失败。NPU 侧 `#9134`（12-09 21:13 +0800 合入）升级 Ascend A2/A3 的 SGLang 路径，12-10 起日志变为 `sglang 1.0.0`，错误消失。
3. **12-10 至 12-18：SGLang 1.0.0 镜像的 `flashinfer_python` 阶段。** SGLang 1.0.0 启动时执行 `assert_pkg_version("flashinfer_python", "0.7.4")`，但 NPU 镜像中找不到其分发包元数据；5 个 PR 反复失败。
4. **12-08 至 12-09：`#9106` 的 LCE UB 溢出回归。** `#9106` 在 `lce_asc.py` 上的改动在 Ascend 910（192KB UB）上触发 `MLIRCompilationError` / `bishengir-compile` UB 溢出；`#9106` 自身 6 个 job 失败，`#8899`、`#9110` 继承 13 个 job。`#9146`（12-09 18:52 +0800 合入，“fix Ascend 910 UB overflow and sync lock in Triton LCE”）修复后错误消失；`#9133` 另修复了 `pytest-of-unknown` 临时目录问题。
5. **12-03：`#8203` 的 `KVBatchMeta` 测试 mock 问题。** `#8203` 新增 `from transfer_queue import KVBatchMeta`，破坏已有 `tests/utils/test_utils_skip.py` 的 `SimpleNamespace` mock；`#8203` 自身 `npu_unit_tests` 失败，`#8963` 继承同一失败，且 `#8203` 的 `gpu_unit_tests` 也失败，排除“NPU 镜像缺包”。
6. **12-10 至 12-17：2-NPU runner 的 `npu-smi` board 发现缺陷。** `#9156` 把 Ascend 单测拆到 2-NPU runner 后，pytest collection 调用 `npu-smi info -t board -i 1` 返回 215（K8s 只暴露非 0 board，如 board 7），9 个 PR 受影响；`#9254`（12-17 16:12 +0800， “discover a visible Ascend board for IPC version checks”）修复。
7. **12-22 至 12-23：Ascend 镜像升级到 vLLM 0.34 后的新波次。** 12-21 失败 job 日志仍是 `vllm 0.30.0+empty / torch_npu 2.10.0.post7 / triton-ascend 3.6.0.post2`；12-23 失败 job 日志变为 `vllm 0.34.0+empty / torch_npu 2.13.0.post1+dev20261216 / triton-ascend 3.6.0.post3`。主线 `#9436`（12-22 22:05 +0800 合入，“upgrade Ascend vLLM builds to 0.34.0”）升级了 Ascend 镜像；12-23 的 `#9338`、`#9419`、`#9467` 三个互不相关的 PR 出现相同的 softcap UB 溢出、507035 和 pydantic 校验失败。`#9467` 的提交说明明确说明 softcap UB 溢出是在 `#9338` 上观察到、由 `triton-ascend>=3.6.0.post3` 引起，并给出修复；`#9467` 自身只改了 `lce_asc.py`，却在 `v1_separate_async` 落入同一个 `_topk_log_softmax_kernel` 507035。

### 8.6 回答：是否都是依赖或镜像适配问题

不是。12 月带失败 NPU job 合入的 35 个 PR 中：

- **严格符合“主线依赖升级、NPU 镜像未及时适配”的只有 19 个 job、12 个 PR**（SGLang 1.0.0 的 `admin_auth_headers` + `flashinfer_python`）。
- **放宽到“NPU 镜像 / 依赖 / 工具链升级适配问题”是 31 个 job、15 个 PR**；再算上旧 SGLang 0.5.10 镜像自身的 `NoneType` 兼容缺陷，是 **38 个 job、22 个 PR（44.2%）**。
- **其余 48 个 job（55.8%）不是镜像依赖问题**：包括主线融合内核回归（20）、测试 mock 缺陷（2）、2-NPU runner 的 `npu-smi` 测试框架问题（9）、端口冲突（10）、K8s runner 拷贝失败（3）、host OOM（2）、gloo 超时（1）、vLLM fork NPU 初始化错误（1）。
- 从开发者视角看，**33/35 的失败不是当前 PR 自身代码问题**；但其中只有约 15 个 PR（严格 12 个）能明确归到“依赖/镜像适配”，其余要么是 NPU 镜像自身兼容/打包缺陷，要么是主线回归、测试框架或基础设施问题。

## 9. 2026 年 12 月带失败 GPU job 合入的 PR 与失败原因

本节与第 8 节使用同一批 PR 和同一种“强制合入”的口径，对象换成 GPU job，用来与 NPU 侧对照。

### 9.1 口径与范围

- **时间范围**：与第 8 节相同，2026-12-01 至 2026-12-23 合入 `main` 的 129 个 PR。
- **GPU job 的范围**：19 个 GPU 工作流下的全部 job，包括各工作流的 `setup` 和 `cleanup`。其中 18 个在 NVIDIA GPU 上运行，1 个是 AMD MI300 上的 ROCm 工作流 `e2e_ppo_trainer_megatron_vllm_rocm`。TPU 工作流、`cpu_unit_tests` 和 sanity、pre-commit、PR 标题、类型覆盖等通用检查不计入。
- **结果**：**26 个 PR** 带有失败的 GPU job，共 **53 个失败 job 实例**。另有 **6 个被取消的 GPU job**，分布在 `#8617、#9122、#9237、#9326、#9419`，没有计入失败。
- **总量**：129 个 PR 的最终提交上共有 2,353 个 GPU job。其中测试类 job 1,145 个，失败 39 个（3.4%）；`setup`、`cleanup` 类 job 1,208 个，失败 14 个（1.2%）。
- **运行环境**：GPU 测试 job 运行在标签为 `uv_cu130_dev5` 的自托管 runner 上，日志里的镜像是 `verl-ci-cn-beijing.cr.volces.com/verlai/verl:uv.cu130.dev5`；`setup`、`cleanup` 运行在 GitHub 托管的 `ubuntu-latest` 上；ROCm job 运行在标签为 `rocm-mi300` 的 runner 上。
- **核对方式**：53 个失败 job 中有 51 个下载了工作流日志并逐条查看；另外 2 个没有步骤记录和日志，按检查结果的标注归类。归因只依据日志和提交记录，没有向 PR 作者核实。本节的时间均为 UTC。

### 9.2 失败原因分类（53 个 job）

每个 job 按直接导致失败的原因归入一个子类，子类互不重叠。

| 大类 | 子类 | 失败 job | 涉及 PR | 根因与日志证据 |
| --- | --- | ---: | ---: | --- |
| A. CI 基础设施 | runner 管理网关连接超时 | 14 | 12 | `setup`、`cleanup` job 在 `volcengine/vemlp-github-runner@v1` 中请求火山引擎的网关创建或删除 runner，报 `curl: (28) Failed to connect to ...apigateway-cn-beijing.volceapi.com port 443 after 133272 ms: Could not connect to server`，退出码 28。5 个是 `setup`，后面的测试没有执行；9 个是 `cleanup`，测试 job 已经结束。分布在 9 天里，最多的一天有 3 个。`#8201、#8867、#8899`×2、`#8940`×2、`#8944、#8947、#9078、#9106、#9153、#9254、#9419、#9467`。示例：[#8201 job 158271284627](https://github.com/verl-project/verl/actions/runs/51130201470/job/158271284627) |
| A. CI 基础设施 | 训练通过后收尾命令 `ray stop --force` 崩溃 | 8 | 8 | 日志中的训练进度已经到 100%，步骤末尾的 `$UV_RUN ray stop --force`（例如 `e2e_ppo_trainer_megatron_sglang.yml` 第 148 行）没有 `\|\| true` 保护。Ray 自带的 psutil 在等待进程退出时调用 `os.pidfd_open`，报 `OSError: [Errno 22] Invalid argument`，步骤以退出码 1 结束。6 个在 `e2e_ppo_trainer_megatron-deepseek`，2 个在 `e2e_ppo_trainer_megatron-moe-expert-parallel`；从 11-26 的运行到 12-23 都出现过。`#8721、#8940、#8978、#9089、#9110、#9338、#9390、#9419`。示例：[#9419 job 158322143049](https://github.com/verl-project/verl/actions/runs/50973593074/job/158322143049) |
| A. CI 基础设施 | runner 与 GitHub 失去连接 | 2 | 2 | `#9110` 的 `e2e_ppo_trainer_megatron-qwen3`、`#9153` 的 `gpu_unit_tests`：没有步骤记录和日志，检查结果只有一条标注 “The self-hosted runner lost communication with the server.” |
| B. verl 自身测试与代码的不稳定 | 取到的空闲端口被占用 | 8 | 6 | `torch.distributed.DistNetworkError: The server socket has failed to listen ... EADDRINUSE`，端口是运行时取得的随机端口（33255 到 53709）。`verl/utils/distributed/net_utils.py` 的 `get_free_port` 取到端口后先关闭 socket，再把端口号交给 NCCL 或 TCPStore 去绑定，两步之间端口可能被其他连接占用。该函数在 `#8978`（12-03）增加了保留 socket 的参数，但 16 处调用里只有 5 处使用。8 个失败 job 中有 6 个发生在 checkpoint engine worker 初始化时。`#8203`×2、`#9036、#9237、#9254`×2、`#9419、#9467`。示例：[#9419 job 158322151499](https://github.com/verl-project/verl/actions/runs/50973593083/job/158322151499) |
| B. verl 自身测试与代码的不稳定 | 多模态工具调用测试的轮数不符 | 5 | 5 | `tests/experimental/agent_loop/test_multi_modal.py::test_multimodal_tool_agent` 报 `AssertionError: Expected 4 turns but got 2`。`#9390`（12-21）的提交说明给出两个原因：该测试在默认的采样温度 1.0 下运行，却要求每个样本都恰好 4 轮；测试模型换成 `Qwen3.5-2B` 后，测试仍使用旧版 Qwen2.5-VL 的工具模板。`#9390` 修正后，样本中 12-21 之后的 `sgl`、`vllm` 主测试 job 没有再出现这一失败。`#8203、#8867、#9197、#9243、#9254`。示例：[#9197 job 150310299207](https://github.com/verl-project/verl/actions/runs/48877514111/job/150310299207) |
| B. verl 自身测试与代码的不稳定 | vLLM logprob 数值比较超出容差 | 2 | 2 | `tests/workers/rollout/rollout_vllm/test_vllm_topk_support.py::test_sampled_and_prompt_logprobs_from_flat_rows_match_dict_rows` 把两次独立生成的 logprob 逐元素比较（容差 0.01），32 个元素中有 1 个不一致，最大相差 0.056。它出现在互不相关的 `#9326`、`#9467` 上，两次的数值完全相同；同一时段其他 PR 的 `vllm` job 通过。示例：[#9467 job 158616709829](https://github.com/verl-project/verl/actions/runs/51342328697/job/158616709829) |
| B. verl 自身测试与代码的不稳定 | 基础工具调用测试的轮数不符 | 2 | 2 | `tests/experimental/agent_loop/test_basic_agent_loop.py::test_tool_agent` 期望 4 轮，`#8944`（`vllm`）得到 6 轮，`#8947`（`sgl`）得到 2 轮。问题与上一类多模态测试相同；`#9390` 没有修改这个测试。示例：[#8944 job 142476683635](https://github.com/verl-project/verl/actions/runs/46599421359/job/142476683635) |
| B. verl 自身测试与代码的不稳定 | checkpoint engine 测试的时序断言 | 1 | 1 | `#9326` 的 `sgl_checkpoint_engine`：`tests/checkpoint_engine/test_special_server_adapter.py::test_server_adapter` 断言 `max_global_steps > 3`，即生成过程中至少发生过一次权重更新。该测试先发起 16 个生成请求，等待 2 秒后才更新权重；生成在第一次更新之前就结束时，`max_global_steps` 仍为 3。示例：[#9326 job 154235064116](https://github.com/verl-project/verl/actions/runs/50010543213/job/154235064116) |
| C. PR 自身改动 | `#9229` 升级 vLLM 和 Transformers 后图片占位符丢失 | 5 | 1 | `sgl`、`vllm`、`e2e_ppo_trainer_veomni_vllm` 和两个 `e2e_ppo_trainer_fsdp-qwen3_5-2b`（SGLang、vLLM 各 1 个）共 5 个 job 报 `ValueError: The total number of <\|image_pad\|> tokens in the prompts should be the same as the number of images passed. Found total 0 <\|image_pad\|> tokens and 1 images.`。`#9326` 的提交说明写明它修复的是 `#9229` 之后上游 CI 的这个报错：agent loop 解码时设置了 `skip_special_tokens=True`，把图片占位符一并去掉了。示例：[#9229 job 154099058938](https://github.com/verl-project/verl/actions/runs/49988231171/job/154099058938) |
| D. 主线其他 PR 的回归 | `#8203` 的 `KVBatchMeta` 问题被 `#8963` 继承 | 1 | 1 | 与 8.2 节中的 `KVBatchMeta` 问题是同一个。`#8963` 的 `gpu_unit_tests` 在 `#8203` 合入 34 分钟后启动，`tests/utils/test_utils_skip.py::test_cached_trajectories_remapped_and_injected[1]` 报 `ImportError: cannot import name 'KVBatchMeta'`。示例：[#8963 job 144313785683](https://github.com/verl-project/verl/actions/runs/47120917609/job/144313785683) |
| D. 主线其他 PR 的回归 | `#8721` 合入前没有重跑的旧结果 | 3 | 1 | 这 3 个 job 运行于 11-26，`#8721` 在 12-01 合入时，最终提交上仍是这次的结果。`model_rmpad`：`trl` 导入 `BucketNotFoundError` 失败，是 `trl` 与 `huggingface_hub` 版本不匹配。`e2e_ppo_trainer_fsdp-qwen3_5-2b`：Triton 报 `Unsupported function referenced: <function next_power_of_2 ...>`。`gpu_unit_tests`：`test_triton_topk_on_gpu.py::test_topk_backward_methods[_Total_Fuse_MN]` 报共享内存超出硬件上限。后两项涉及的代码和测试由当天合入的 `#8851` 引入。11-30 起其他 PR 的这 3 个 job 通过。示例：[#8721 job 139977152230](https://github.com/verl-project/verl/actions/runs/45768268460/job/139977152230) |
| E. 原因未定位 | ROCm 训练卡住后集合通信超时 | 2 | 2 | `#8203`、`#9419` 的 `e2e_ppo_trainer_megatron-moe-expert-parallel_rocm`（8 张 MI300，Qwen3-30B-A3B）：训练进度停在 0%，`compute_log_prob` 阶段之后不再有输出，30 分钟后报 `ProcessGroupNCCL ... collective operation timeout`，进程中止。日志中同时有 vLLM 的报错 `Failed to import Triton kernels ... cannot import name 'is_hip_gfx1250' from 'triton.language.target_info'`，它是否为根因没有确认。同一个 job 在其他 37 个 PR 上通过。示例：[#9419 job 158322021588](https://github.com/verl-project/verl/actions/runs/50973593239/job/158322021588) |

大类汇总：

| 大类 | 失败 job | 占比 | 涉及 PR |
| --- | ---: | ---: | ---: |
| A. CI 基础设施 | 24 | 45.3% | 18 |
| B. verl 自身测试与代码的不稳定 | 18 | 34.0% | 12 |
| C. PR 自身改动 | 5 | 9.4% | 1 |
| D. 主线其他 PR 的回归 | 4 | 7.5% | 2 |
| E. 原因未定位 | 2 | 3.8% | 2 |
| 合计 | 53 | 100% | 26（去重） |

按 job 名称看，失败最多的是 `sgl`（40 次运行中失败 6 次）、`vllm`（38 次中失败 6 次）、`gpu_unit_tests`（49 次中失败 5 次）和 `e2e_ppo_trainer_megatron-deepseek`（40 次中失败 5 次，全部是收尾命令出错）。

### 9.3 按 PR 归责

每个 PR 只计入最严重的一类。

- **自身改动引入失败：1 个 PR。** `#9229` 升级 vLLM 和 Transformers，5 个 GPU job 因图片占位符丢失而失败。
- **继承其他 PR 合入的主线回归：2 个 PR。** `#8963` 继承 `#8203` 的 `KVBatchMeta` 问题；`#8721` 的 3 个失败来自 11-26 当天主线的回归，合入前没有重跑。
- **含原因未定位的 ROCm 卡死：2 个 PR。** `#8203`、`#9419`，它们同时还有端口、轮数或收尾命令方面的失败。
- **只有测试不稳定类失败：10 个 PR。** `#8867、#8944、#8947、#9036、#9197、#9237、#9243、#9254、#9326、#9467`。
- **只有 CI 基础设施类失败：11 个 PR。** `#8201、#8899、#8940、#8978、#9078、#9089、#9106、#9110、#9153、#9338、#9390`。这些 PR 的 GPU 测试步骤没有失败，出问题的是 runner 的创建、回收或连接，或者训练通过之后的收尾命令。

因此 26 个 PR 中有 **25 个**的失败不是 PR 自身改动造成的。

### 9.4 合入治理数据

- 26 个 PR / 12 月已合入 main 的 129 个 PR = **20.2%**。
- 53 个失败 GPU job；每个 PR 的失败 job 数：1 个的 12 个 PR，2 个的 7 个，3 个的 2 个，4 个的 4 个，5 个的 1 个（`#9229`）。
- 分组：其余 12 个、NPU 为主 8 个、顺带触及 NPU 5 个、GPU 专属 1 个（`#9078`）。
- 批准数：0 个批准的 PR 11 个，1 个批准的 15 个；作者本人合入 8 个。作为对照，全部 129 个 PR 中 0 个批准的 27 个、1 个批准的 100 个、2 个批准的 2 个，作者本人合入 19 个。
- 合入者：`wuxibin89` 21 个、`wucong25` 5 个。
- 失败与合入的先后：
  - 12 个 PR 的全部失败 GPU job 在合入前已完成；
  - 1 个 PR（`#9254`）有部分失败在合入前完成；
  - 13 个 PR 在任一失败 GPU job 完成前就已合入，其中 9 个 PR 的全部失败 GPU job 在合入后才开始（`#8201、#8978、#9036、#9089、#9106、#9237、#9390、#9419、#9467`）。
  - 即合入时已能看到至少一个失败 GPU job 的是 **13/26**。
- 53 个失败 job 中，27 个在合入前完成，26 个在合入后完成，其中 20 个在合入后才启动。
- 放大到全部 129 个 PR：2,353 个 GPU job 中有 669 个（28.4%）在合入后才启动；有 26 个 PR 至少含一个在合入后才启动的 GPU job。

### 9.5 时间线索

1. **11-26：`#8721` 的检查停留在当天的失败结果上。** `#8851` 在 11-26 合入，它在 `verl/utils/kernel/kernels.py` 中加入 `triton.next_power_of_2(TOPK)`，并新增测试文件 `tests/utils/kernel/test_triton_topk_on_gpu.py`。`#8721` 当天的运行因此出现 `next_power_of_2` 不被支持和共享内存超限两个失败，另一个 job 因 `trl` 与 `huggingface_hub` 版本不匹配而失败。11-30 起其他 PR 的这 3 个 job 都通过，`#8721` 在 12-01 合入时没有重跑。
2. **12-01 至 12-17：agent loop 测试的轮数断言不稳定。** `test_basic_agent_loop.py::test_tool_agent` 在 12-01 和 12-04 各失败 1 次，`test_multi_modal.py::test_multimodal_tool_agent` 在 12-02、12-03、12-14、12-15、12-17 各失败 1 次。`#9390` 在 12-21 修正了后一个测试；此后到 12-23，样本中的 `sgl` 和 `vllm` 主测试 job 没有再因轮数断言失败。
3. **12-03：`#8203` 的 `KVBatchMeta` 问题持续约半天。** `#8203` 在 13:44 合入，`#8963` 的 `gpu_unit_tests` 在 14:18 启动并失败。12-03 11:23 启动的 `#8991` 和 12-04 04:28 启动的 `#9009` 的同一 job 都通过。
4. **12-17：`#9229` 引入的回归在合入后才显现。** `#9229` 在 06:31 合入，它的 5 个 GPU job 在 06:55 至 07:43 之间先后失败。`#9326` 在 11:16 合入，提交说明写明修复的是 `#9229` 之后上游 CI 的图片占位符报错。
5. **整月都有：runner 管理网关连接超时和收尾命令崩溃。** 前者出现在 9 天里，共 14 个 job；后者从 11-26 的运行到 12-23 都有，共 8 个 job，工作流文件在 12-23 的主线上仍然没有给 `ray stop --force` 加保护。

### 9.6 与 NPU 侧的对比

| 项目 | NPU（第 8 节） | GPU（本节） |
| --- | --- | --- |
| 带失败 job 合入的 PR | 35 / 129（27.1%） | 26 / 129（20.2%） |
| 失败 job | 86 | 53 |
| 失败由 PR 自身改动引入 | 2 个 PR | 1 个 PR |
| 继承其他 PR 的主线回归 | 3 个 PR | 2 个 PR |
| 合入时已有至少一个失败 job 出结果 | 22 / 35 | 13 / 26 |
| 失败 job 全部在合入后才开始的 PR | 8 | 9 |
| 失败的主要成分 | 镜像、依赖、工具链适配 44.2%；CI 基础设施 30.2% | CI 基础设施 45.3%；测试与代码自身的不稳定 34.0% |

- 两侧一共涉及 39 个 PR，其中 22 个同时带有失败的 NPU job 和 GPU job。只在 GPU 侧失败的是 `#8944、#9153、#9243、#9254`。
- NPU 侧的失败以依赖和镜像适配为主，GPU 侧没有这一类。GPU 侧近一半的失败发生在 runner 的创建、回收和收尾命令上，另有三分之一来自测试自身的端口竞争、轮数断言和数值容差。
- 两侧的检查都不是合入的必要条件。GPU 侧有 13 个 PR 在失败出结果前合入，其中 9 个的失败 job 在合入后才开始；唯一由 PR 自身改动引入的回归（`#9229`）也是在测试出结果之前合入的。
- `EADDRINUSE` 在两侧都出现，NPU 侧 10 个 job，GPU 侧 8 个 job。

## 10. 结论

### 已核实

1. 仓库对 main 没有设置要求评审批准或状态检查的规则集规则。
2. NPU 为主的 PR 比其他 PR 更少出现绕过评审的合入。零批准合入的比例是 1.5%，其余组是 7.5%，GPU 专属组是 13.4%；去掉最活跃的 7 位合入者本人提交的 PR 后，NPU 为主组的这一比例是 0.4%。
3. 在有检查数据的 1,068 个 PR 中，NPU 为主的 PR 带失败检查合入的比例是 39.3%，低于 GPU 专属组的 62.2% 和其余组的 73.1%；同时零批准且带失败检查的比例是 1.7%，低于 11.1% 和 12.0%。
4. 被标记的 NPU 为主 PR 仍有 136 个，其中 96 个带有 NPU 专属检查失败，108 个是在失败已经出现之后合入的。这些 PR 的页面上基本没有留下说明。
5. 窗口内 45.4% 的 NPU 为主 PR 在最后一个提交上没有出现任何 NPU 专属检查，NPU 专属检查运行过并合入时通过的只占 20.8%。
6. NPU 为主 PR 的批准高度集中：只有 13 位批准人，前 3 位占全部批准的 85.9%，wucong25 一人批准了 318 个、合入了 310 个。
7. NPU 相关 PR 占 main 上合入 PR 的比例从 2025 年 3 月的 2.2% 上升到 2026 年 12 月的 50.8%。
8. NPU 相关 issue 的关闭率是 64.8%，低于非 NPU 相关 issue 的 76.4%；但关闭得更快（15 天对 217 天），并且更常被标记为已完成（75.4% 对 51.1%）。
9. 2026-12-01 至 12-23 合入 main 的 129 个 PR 中，35 个（27.1%）在最终提交上带有失败的 NPU job，共 86 个失败 job 实例；其中 22 个 PR 合入时至少已有一个失败 NPU job 可见。86 个失败 job 中，NPU 镜像/依赖/工具链适配 38 个（44.2%）、主线回归/已有用例/测试 mock 缺陷 22 个（25.6%）、CI 基础设施/环境 26 个（30.2%）；只有 2 个 PR（`#8203`、`#9106`）的失败由自身改动直接引入，3 个 PR 继承其他 PR 的主线回归，30 个 PR 为纯外部原因。
10. 同期 129 个 PR 中，26 个（20.2%）在最终提交上带有失败的 GPU job，共 53 个失败 job 实例，其中 13 个 PR 合入时至少已有一个失败 GPU job 可见。53 个失败 job 中，CI 基础设施 24 个（45.3%）、verl 自身测试与代码的不稳定 18 个（34.0%）、PR 自身改动 5 个（9.4%）、主线其他 PR 的回归 4 个（7.5%）、原因未定位 2 个（3.8%）。26 个 PR 中只有 1 个（`#9229`）的失败由自身改动引入，2 个继承其他 PR 的主线回归，2 个含未定位的 ROCm 卡死，其余 21 个的失败只来自 CI 基础设施或测试自身的不稳定。

### 推断

1. 对非 NPU 专属的 PR，NPU 专属检查没有起到合入门禁的作用，因为这些 PR 中带 NPU 检查失败合入的比例在 2026 年各月都在 71% 到 100% 之间。
2. 被标记的 NPU 为主 PR 的合入决定是由少数几位既批准又执行合入的维护者做出的，多数情况下他们合入时能看到失败。
3. GPU 检查的结果通常晚于合入：129 个 PR 的 2,353 个 GPU job 中有 669 个（28.4%）在合入后才启动，合入一般不等 GPU job 出结果。

### 未能核实

1. 经典分支保护的设置。
2. 在失败可见的情况下仍然合入的原因，PR 页面上没有书面说明。
3. 非 NPU 专属 PR 上的 NPU 检查失败，来自 PR 自身的改动还是 CI 环境。
4. 2026-01-28 之前合入的 PR 的检查状态。
5. 作者的机构归属，只能看到提交邮箱的域名。
6. 12 月 2 个 ROCm job 卡住的原因，以及 vLLM logprob 比较在什么条件下会超出容差。
7. 12 月 GPU 失败的归因只依据日志和提交记录，没有向 PR 作者核实。

## 附录 A：合入时带失败或超时检查的 NPU 相关 PR（206 个）

只在有检查数据的范围内统计。“失败或超时的检查”列出的是 PR 最后一个提交上结论为失败、错误或超时的检查名。

| PR | 组 | 合入日期 | 作者 | 执行合入 | 批准数 | 创建到合入(小时) | 失败或超时的检查 |
|---|---|---|---|---|---|---|---|
| [#5186](https://github.com/verl-project/verl/pull/5186) [tool] feat: verl integrate msprobe data collection | 顺带触及 NPU | 2026-04-03 | Tjh-UKN | tardis-key | 1 | 1415 | e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_sft_llm<br>e2e_sft_llm_ascend<br>e2e_sft_vlm |
| [#5870](https://github.com/verl-project/verl/pull/5870) [megatron] fix: support critic model | 顺带触及 NPU | 2026-04-03 | wuxibin89 | wuxibin89 | 0 | 22 | e2e_grpo_trainer_fsdp-qwen2<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>reward_model_vllm<br>reward_model_vllm_ascend |
| [#5680](https://github.com/verl-project/verl/pull/5680) [trainer] feat: add mindspeedllm backend engine support on NPU. | NPU 为主 | 2026-04-07 | pengnuoheng | wuxibin89 | 1 | 438 | e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_megatron-qwen3 |
| [#5908](https://github.com/verl-project/verl/pull/5908) [doc] chore: Bug fixes for the qwen3-235b model in 256k scenarios | 顺带触及 NPU | 2026-04-08 | autbuster | wucong25 | 1 | 3 | E2E Ascend testing for RL training scenarios of LLM models |
| [#5913](https://github.com/verl-project/verl/pull/5913) [doc] fix: fix non‑compliant sections | NPU 为主 | 2026-04-08 | fh188 | wucong25 | 1 | 1 | check-title |
| [#5904](https://github.com/verl-project/verl/pull/5904) [megatron] fix: Adjust the attention mask shape for VLM with Megatron  | NPU 为主 | 2026-04-08 | ZLiao097 | wuxibin89 | 1 | 22 | e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_sft_vlm<br>reward_model_vllm<br>reward_model_vllm_ascend<br>vllm_checkpoint_engine<br>vllm_omni |
| [#5942](https://github.com/verl-project/verl/pull/5942) Revert "[megatron] fix: Adjust the attention mask shape for VLM with M | NPU 为主 | 2026-04-09 | wuxibin89 | wuxibin89 | 0 | 0 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>E2E Ascend testing for RL training scenarios of VLM models<br>check-title<br>cpu_unit_tests<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>e2e_ppo_trainer_megatron-qwen3<br>reward_model_vllm |
| [#5945](https://github.com/verl-project/verl/pull/5945) [megatron] fix: Adjust the attention mask shape for VLM with Megatron  | NPU 为主 | 2026-04-10 | ZLiao097 | wuxibin89 | 1 | 16 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_fully_async_policy_megatron<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>e2e_ppo_trainer_megatron-qwen3<br>gpu_unit_tests<br>reward_model_vllm |
| [#5982](https://github.com/verl-project/verl/pull/5982) [ci] chore: Update ascend related files code owner | NPU 为主 | 2026-04-13 | FightingZhen | wuxibin89 | 1 | 12 | check-title |
| [#5950](https://github.com/verl-project/verl/pull/5950) [doc] chore: add rloo advantage estimator example script for npu | NPU 为主 | 2026-04-13 | zjchenn | wucong25 | 1 | 78 | check-title |
| [#5961](https://github.com/verl-project/verl/pull/5961) [rollout, vllm] fix: auto-convert disable_mm_preprocessor_cache to mm_ | 顺带触及 NPU | 2026-04-14 | Silas-11 | wuxibin89 | 1 | 90 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine |
| [#5991](https://github.com/verl-project/verl/pull/5991) [fsdp] feat: qwen3.5 add npu docker file | NPU 为主 | 2026-04-14 | ruanhao566 | wucong25 | 1 | 18 | check-title |
| [#5986](https://github.com/verl-project/verl/pull/5986) [perf] feat: simplify precision_debugger config behavior and docs | 顺带触及 NPU | 2026-04-14 | Tjh-UKN | tardis-key | 1 | 30 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_fully_async_policy_fsdp2<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>e2e_ppo_trainer_megatron-qwen3<br>reward_model_vllm |
| [#6004](https://github.com/verl-project/verl/pull/6004) [doc] feat: move msprobe to ascend_tutorial | NPU 为主 | 2026-04-14 | tardis-key | wuxibin89 | 1 | 0 | check-title |
| [#6006](https://github.com/verl-project/verl/pull/6006) [misc, fully_async] feat: add Qwen3-VL-8B fully async GRPO training sc | NPU 为主 | 2026-04-15 | Silas-11 | wuxibin89 | 2 | 14 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>check-title |
| [#5900](https://github.com/verl-project/verl/pull/5900) [veomni] feat: bump veomni to v0.1.8 | 顺带触及 NPU | 2026-04-15 | deerlu | wuxibin89 | 1 | 189 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_one_step_off_policy_megatron_ascend |
| [#6012](https://github.com/verl-project/verl/pull/6012) [fully_async] fix: add fully async grpo qwen3-235b npu script in main  | NPU 为主 | 2026-04-16 | wangshuyang31 | wucong25 | 1 | 27 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine |
| [#6031](https://github.com/verl-project/verl/pull/6031) [ci] chore: qwen3.5 add docker file add x86 CANN8.5.2 | NPU 为主 | 2026-04-16 | ruanhao566 | wucong25 | 1 | 0 | check-title |
| [#6053](https://github.com/verl-project/verl/pull/6053) [misc] fix: project name refactor - volcengine -> verl | 顺带触及 NPU | 2026-04-19 | ETOgaosion | wuxibin89 | 1 | 26 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_one_step_off_policy_megatron<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b<br>e2e_ppo_trainer_megatron-deepseek |
| [#6061](https://github.com/verl-project/verl/pull/6061) [veomni] feat: support Qwen3.5 SP and add GRPO trainer demo using VeOm | 顺带触及 NPU | 2026-04-20 | deerlu | wuxibin89 | 1 | 1 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel |
| [#5967](https://github.com/verl-project/verl/pull/5967) [fully_async] fix: Add Mindspeed Patch for Async Training on Ascend NP | NPU 为主 | 2026-04-20 | HwCARI | wuxibin89 | 1 | 221 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_one_step_off_policy_fsdp2<br>e2e_one_step_off_policy_megatron_ascend |
| [#6066](https://github.com/verl-project/verl/pull/6066) [recipe, cfg] fix: update NPU script parameters for Qwen3 GSPO and DAP | NPU 为主 | 2026-04-20 | zjchenn | wucong25 | 1 | 1 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine |
| [#6067](https://github.com/verl-project/verl/pull/6067) [BREAKING] [misc] refactor: deprecate workers, migrate to engines | 顺带触及 NPU | 2026-04-20 | ETOgaosion | wuxibin89 | 1 | 4 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>e2e_ppo_trainer_megatron-qwen3<br>reward_model_vllm |
| [#6043](https://github.com/verl-project/verl/pull/6043) [ci] chore: change some npu ci test yml machine | NPU 为主 | 2026-04-21 | yyyy2000 | wucong25 | 1 | 99 | cpu_unit_tests<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>e2e_ppo_trainer_megatron-qwen3<br>reward_model_vllm |
| [#6098](https://github.com/verl-project/verl/pull/6098) [fsdp] feat: Qwen3.5 Adds Docker Files Based on CANN8.5.2 A2 | NPU 为主 | 2026-04-21 | ruanhao566 | wucong25 | 1 | 1 | check-title |
| [#6102](https://github.com/verl-project/verl/pull/6102) [ci] chore: update npu docker build pipeline | NPU 为主 | 2026-04-21 | yyyy2000 | wucong25 | 1 | 0 | check-title |
| [#6106](https://github.com/verl-project/verl/pull/6106) [docker] chore: update npu v0.7.1 docker pipeline | NPU 为主 | 2026-04-22 | yyyy2000 | wucong25 | 1 | 5 | check-title |
| [#6170](https://github.com/verl-project/verl/pull/6170) [vllm] chore: fix sleep_level in Ascend | NPU 为主 | 2026-04-27 | wucong25 | wuxibin89 | 1 | 1 | check-title<br>e2e_one_step_off_policy_megatron_ascend<br>reward_model_vllm |
| [#6169](https://github.com/verl-project/verl/pull/6169) [doc] fix: update dapo multi model optimization practice | NPU 为主 | 2026-04-27 | ChibiQuest | wucong25 | 1 | 2 | check-title |
| [#6126](https://github.com/verl-project/verl/pull/6126) [misc] refactor: re-format examples and deprecate old examples | 顺带触及 NPU | 2026-04-30 | ETOgaosion | wuxibin89 | 1 | 159 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_grpo_trainer_fsdp-qwen2<br>e2e_grpo_trainer_megatron-qwen2<br>e2e_grpo_trainer_megatron-vlm<br>trtllm_unit_tests |
| [#6184](https://github.com/verl-project/verl/pull/6184) [veomni] feat: use VeOmni's native return_log_probs path to compute lo | 顺带触及 NPU | 2026-05-06 | Luosuu | wuxibin89 | 1 | 187 | e2e_grpo_trainer_fsdp-qwen2<br>e2e_grpo_trainer_megatron-qwen2<br>e2e_grpo_trainer_megatron-vlm<br>e2e_one_step_off_policy_megatron_ascend<br>sgl_checkpoint_engine<br>trtllm_unit_tests |
| [#6216](https://github.com/verl-project/verl/pull/6216) [tool] fix: In the memory snapshot collection logic, opening history r | NPU 为主 | 2026-05-06 | shaanjiangcun | wuxibin89 | 1 | 145 | check-title<br>e2e_grpo_trainer_fsdp-qwen2<br>e2e_grpo_trainer_megatron-qwen2<br>e2e_grpo_trainer_megatron-vlm<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_fsdp_vllm<br>model_rmpad_ascend<br>npu_unit_tests<br>sgl<br>sglang_ascend<br>trtllm_unit_tests |
| [#6253](https://github.com/verl-project/verl/pull/6253) [ci] fix: remove the rebundant config | NPU 为主 | 2026-05-07 | yyyy2000 | wucong25 | 1 | 22 | check-title |
| [#6264](https://github.com/verl-project/verl/pull/6264) [veomni] feat: add Qwen3.5-122b-a10b GRPO trainer demo with EP enabled | 顺带触及 NPU | 2026-05-07 | deerlu | wuxibin89 | 1 | 4 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine |
| [#6273](https://github.com/verl-project/verl/pull/6273) [ci] feat: add gspo qwen3-30b in nightly npu ci | NPU 为主 | 2026-05-09 | yyyy2000 | wucong25 | 1 | 25 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine |
| [#6291](https://github.com/verl-project/verl/pull/6291) [doc] chore: update vllm and vllm ascend from 0.13.0 to 0.18.0 in docs | NPU 为主 | 2026-05-11 | wangshuyang31 | wucong25 | 1 | 48 | check-title |
| [#6135](https://github.com/verl-project/verl/pull/6135) [megatron] fix: the NPU error that occurs after migrating from megatro | NPU 为主 | 2026-05-11 | xiazhahe | wuxibin89 | 2 | 388 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_one_step_off_policy_megatron_ascend |
| [#6307](https://github.com/verl-project/verl/pull/6307) [vllm] refactor: MXFP8 support for ascend NPU | NPU 为主 | 2026-05-11 | quancs | wuxibin89 | 1 | 20 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>cpu_unit_tests<br>e2e_one_step_off_policy_fsdp2_ascend |
| [#6015](https://github.com/verl-project/verl/pull/6015) [ci] chore: add sglang ci for NPU | NPU 为主 | 2026-05-12 | xiazhahe | wucong25 | 1 | 642 | e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend |
| [#6298](https://github.com/verl-project/verl/pull/6298) [doc] refactor: ascend doc refactor of precision guide and dockerfile  | NPU 为主 | 2026-05-12 | yyyy2000 | wucong25 | 1 | 72 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine |
| [#5901](https://github.com/verl-project/verl/pull/5901) [model, fsdp] fix: Fix modeling_qwen2_5_vl missing attribute 'Qwen2RMS | NPU 为主 | 2026-05-13 | ZhuYajun-AI | wucong25 | 1 | 861 | check-title<br>cleanup<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>e2e_ppo_trainer_megatron-qwen3 |
| [#6131](https://github.com/verl-project/verl/pull/6131) [fsdp, fully_async] feat: add Qwen3-VL-30B-A3B fully async GRPO traini | 顺带触及 NPU | 2026-05-13 | zhihaofang1017 | wucong25 | 1 | 459 | E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>E2E Ascend testing for RL training scenarios of VLM models<br>e2e_grpo_trainer_megatron-vlm<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_veomni_vllm_ascend<br>e2e_sft_llm_ascend<br>e2e_sft_vlm<br>sgl_checkpoint_engine<br>vllm_ascend |
| [#6337](https://github.com/verl-project/verl/pull/6337) [doc] chore: split install guidance and quickstart | 顺带触及 NPU | 2026-05-14 | Mengyuyang | wucong25 | 1 | 2 | check-title |
| [#6354](https://github.com/verl-project/verl/pull/6354) [trainer,data] fix: Support merging `extra_info` for `main_ppo_sync` & | 顺带触及 NPU | 2026-05-18 | 0oshowero0 | wuxibin89 | 1 | 82 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_fully_async_policy_fsdp2<br>e2e_fully_async_policy_fsdp2_ascend<br>e2e_fully_async_policy_opd_megatron<br>e2e_grpo_trainer_megatron-vlm<br>trtllm_unit_tests |
| [#6346](https://github.com/verl-project/verl/pull/6346) [trainer] feat: add set_expandable_segments support for npu | NPU 为主 | 2026-05-18 | ji-huazhong | wuxibin89 | 1 | 91 | E2E Ascend testing for RL training scenarios of VLM models<br>cpu_unit_tests<br>e2e_grpo_trainer_megatron-vlm<br>trtllm_unit_tests |
| [#6399](https://github.com/verl-project/verl/pull/6399) [doc] chore: Update Ascend Docker build guidance | NPU 为主 | 2026-05-19 | anzhsoft | wucong25 | 1 | 4 | check-title |
| [#6318](https://github.com/verl-project/verl/pull/6318) [megatron, cfg] feat: add Qwen3.5-35B Megatron-Bridge  launch script o | NPU 为主 | 2026-05-19 | Zhang1Sheng | wuxibin89 | 1 | 173 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_grpo_trainer_megatron-vlm<br>e2e_sft_llm_ascend<br>npu_unit_tests<br>reward_model_vllm_ascend<br>trtllm_unit_tests |
| [#6244](https://github.com/verl-project/verl/pull/6244) [perf, hardware] feat: NPU supports Liger-Kernel | NPU 为主 | 2026-05-20 | zheliuyu | wuxibin89 | 1 | 355 | E2E Ascend testing for RL training scenarios of VLM models<br>cpu_unit_tests<br>e2e_sft_llm_ascend<br>type-coverage-check<br>vllm_ascend |
| [#6335](https://github.com/verl-project/verl/pull/6335) [megatron] chore: refactor to use Megatron-Bridge new APIs | 顺带触及 NPU | 2026-05-21 | HollowMan6 | wuxibin89 | 1 | 172 | E2E Ascend testing for RL training scenarios of VLM models |
| [#6398](https://github.com/verl-project/verl/pull/6398) [ci] fix: the qwen3 model replaces the qwen25 model | 顺带触及 NPU | 2026-05-22 | daikang6 | wucong25 | 1 | 80 | E2E Ascend testing for RL training scenarios of VLM models |
| [#6316](https://github.com/verl-project/verl/pull/6316) [ci, trainer] fix: fix code, scripts and st for mindspeedllm backend | NPU 为主 | 2026-05-25 | pengnuoheng | wucong25 | 1 | 315 | E2E Ascend testing for RL training scenarios of VLM models<br>cleanup<br>e2e_fully_async_policy_fsdp2<br>vllm_ascend |
| [#6466](https://github.com/verl-project/verl/pull/6466) [ci] chore: update npu docker to cann 9.0.0 | NPU 为主 | 2026-05-26 | yyyy2000 | wucong25 | 1 | 11 | E2E Ascend testing for RL training scenarios of VLM models |
| [#6461](https://github.com/verl-project/verl/pull/6461) [fully_async] feat: fully async profiling | 顺带触及 NPU | 2026-05-26 | tardis-key | wuxibin89 | 1 | 25 | E2E Ascend testing for RL training scenarios of VLM models<br>cpu_unit_tests<br>e2e_fully_async_policy_opd_megatron<br>npu_unit_tests<br>vllm_ascend |
| [#6325](https://github.com/verl-project/verl/pull/6325) [veomni] feat: add MoE router replay (R2/R3) support | 顺带触及 NPU | 2026-05-27 | hjshi84 | wuxibin89 | 1 | 348 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_fully_async_policy_fsdp2<br>e2e_fully_async_policy_opd_megatron<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>reward_model_sglang_ascend<br>reward_model_vllm_ascend<br>sgl |
| [#6493](https://github.com/verl-project/verl/pull/6493) [ci] chore: requirements-npu add triton-ascend | NPU 为主 | 2026-05-27 | wucong25 | wuxibin89 | 1 | 1 | E2E Ascend testing for RL training scenarios of VLM models |
| [#6435](https://github.com/verl-project/verl/pull/6435) [docker] chore: upgrade sglang to 0.5.12 | 顺带触及 NPU | 2026-05-27 | ETOgaosion | wuxibin89 | 1 | 146 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>reward_model_sglang_ascend |
| [#6374](https://github.com/verl-project/verl/pull/6374) [megatron] feat: ascend bump into megatron 016  | NPU 为主 | 2026-05-28 | wangshuyang31 | wucong25 | 1 | 273 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_veomni_vllm_ascend |
| [#6521](https://github.com/verl-project/verl/pull/6521) [ci] chore: add npu sglang nightly ci | NPU 为主 | 2026-05-29 | hustmf | wucong25 | 1 | 15 | E2E Ascend testing for RL training scenarios of VLM models |
| [#6511](https://github.com/verl-project/verl/pull/6511) [veomni, fsdp] feat: enable fused top-K distillation kernel for OPD | 顺带触及 NPU | 2026-05-29 | Luosuu | wuxibin89 | 1 | 31 | E2E Ascend testing for RL training scenarios of VLM models<br>cpu_unit_tests<br>npu_unit_tests |
| [#6534](https://github.com/verl-project/verl/pull/6534) [doc] chore: fix verl ascend readme | NPU 为主 | 2026-05-29 | wucong25 | tardis-key | 1 | 0 | check-title |
| [#6520](https://github.com/verl-project/verl/pull/6520) [ci] chore: npu ci use cann9.0.0 | NPU 为主 | 2026-06-01 | daikang6 | wuxibin89 | 1 | 86 | cleanup<br>cpu_unit_tests<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>setup |
| [#6014](https://github.com/verl-project/verl/pull/6014) [megatron, ckpt] refactor: optimize mcore ckpt manager impl, checkpoin | 顺带触及 NPU | 2026-06-02 | ETOgaosion | wuxibin89 | 1 | 1148 | e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>reward_model_sglang_ascend |
| [#6535](https://github.com/verl-project/verl/pull/6535) [ci] chore: migrate pip→uv in all Ascend CI workflows | NPU 为主 | 2026-06-02 | KadenZhang3321 | wucong25 | 1 | 96 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>reward_model_sglang_ascend |
| [#6582](https://github.com/verl-project/verl/pull/6582) [model] feat: add Qwen3.5-122B Ascend support | NPU 为主 | 2026-06-03 | zjchenn | wucong25 | 1 | 5 | E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of VLM models |
| [#6097](https://github.com/verl-project/verl/pull/6097) [tool, rollout] feat: Use SkipManager to uniformly manage the skipping | 顺带触及 NPU | 2026-06-04 | tardis-key | wuxibin89 | 1 | 1052 | e2e_fully_async_policy_fsdp2_ascend<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>reward_model_sglang_ascend |
| [#6562](https://github.com/verl-project/verl/pull/6562) [vllm, megatron] fix: mxfp8 trainning support on Ascend NPU | NPU 为主 | 2026-06-04 | quancs | wuxibin89 | 0 | 66 | e2e_fully_async_policy_fsdp2_ascend<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>reward_model_sglang_ascend<br>vllm<br>vllm_ascend |
| [#6086](https://github.com/verl-project/verl/pull/6086) [hardware] feat: add platform abstraction layer and plugin-based engin | 顺带触及 NPU | 2026-06-04 | physics31415926 | wuxibin89 | 1 | 1062 | e2e_fully_async_policy_fsdp2_ascend<br>e2e_fully_async_policy_megatron_ascend<br>e2e_one_step_off_policy_fsdp2_ascend<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend |
| [#5760](https://github.com/verl-project/verl/pull/5760) [perf] feat: support partial-token window profiling for rollout in ver | 顺带触及 NPU | 2026-06-05 | mengchengTang | tardis-key | 2 | 1698 | e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>reward_model_sglang_ascend |
| [#6601](https://github.com/verl-project/verl/pull/6601) [misc] fix: revert run_qwen3_8b_fsdp_npu.sh | NPU 为主 | 2026-06-05 | hustmf | wucong25 | 1 | 28 | E2E Ascend testing for RL training scenarios of VLM models |
| [#6652](https://github.com/verl-project/verl/pull/6652) [data] chore: Update TransferQueue version to 0.1.8 | 顺带触及 NPU | 2026-06-08 | 0oshowero0 | wuxibin89 | 1 | 0 | e2e_fully_async_policy_fsdp2<br>e2e_fully_async_policy_megatron_ascend<br>e2e_fully_async_policy_opd_megatron<br>e2e_grpo_trainer_megatron-qwen2<br>e2e_one_step_off_policy_megatron<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_ppo_trainer_veomni_vllm<br>e2e_sft_llm<br>e2e_sft_vlm<br>gpu_unit_tests<br>model_rmpad<br>npu_unit_tests<br>reward_model_sglang<br>reward_model_vllm<br>sgl_checkpoint_engine<br>vllm |
| [#6657](https://github.com/verl-project/verl/pull/6657) [veomni] fix: add veomni backend docs for ascend | NPU 为主 | 2026-06-08 | phdddd | wucong25 | 1 | 2 | check-title |
| [#6667](https://github.com/verl-project/verl/pull/6667) [doc] feat: update Qwen3.5 NPU guide | NPU 为主 | 2026-06-09 | zjchenn | wucong25 | 1 | 0 | check-title |
| [#6674](https://github.com/verl-project/verl/pull/6674) [trainer, megatron] fix: fix MindSpeed repatch config bug | NPU 为主 | 2026-06-10 | chengminhua | wucong25 | 1 | 7 | check-title<br>e2e_fully_async_policy_fsdp2<br>e2e_fully_async_policy_fsdp2_ascend<br>npu_unit_tests |
| [#6724](https://github.com/verl-project/verl/pull/6724) [BREAKING][ckpt] refactor: rename misleading `trainer` arg to `actor_w | 顺带触及 NPU | 2026-06-15 | PeterSH6 | PeterSH6 | 1 | 45 | e2e_fully_async_policy_fsdp2<br>e2e_fully_async_policy_fsdp2_ascend |
| [#6708](https://github.com/verl-project/verl/pull/6708) [model] fix: NPU patches for the Qwen3-MoE compatible with different t | NPU 为主 | 2026-06-16 | mikequan0425 | wucong25 | 1 | 96 | e2e_fully_async_policy_fsdp2<br>e2e_fully_async_policy_fsdp2_ascend |
| [#6446](https://github.com/verl-project/verl/pull/6446) [megatron] feat: Support Megatron chunk entropy | 顺带触及 NPU | 2026-06-18 | ZLiao097 | ETOgaosion | 1 | 640 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_fully_async_policy_fsdp2<br>e2e_fully_async_policy_fsdp2_ascend<br>vllm |
| [#6551](https://github.com/verl-project/verl/pull/6551) [docker, misc] chore: upgrade vllm, nccl and numpy > 2.0.0, to resolve | 顺带触及 NPU | 2026-06-18 | ETOgaosion | ETOgaosion | 1 | 405 | E2E Ascend RayJob multinode PPO<br>E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of VLM models<br>e2e_fully_async_policy_fsdp2_ascend<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend |
| [#6816](https://github.com/verl-project/verl/pull/6816) [ci] fix: fix Megatron-Bridge version in e2e_ppo_trainer_megatron_sgla | NPU 为主 | 2026-06-23 | yyyy2000 | wucong25 | 1 | 4 | e2e_ppo_trainer_megatron-deepseek_ascend |
| [#6777](https://github.com/verl-project/verl/pull/6777) [hardware] refactor: per-model NPU patches with fault isolation | NPU 为主 | 2026-06-23 | tardis-key | wucong25 | 1 | 164 | e2e_fully_async_policy_fsdp2_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend |
| [#6826](https://github.com/verl-project/verl/pull/6826) [doc] chore: modify the profiling documentation of ascend | NPU 为主 | 2026-06-24 | zhouhengan1211 | wucong25 | 1 | 16 | check-title |
| [#6823](https://github.com/verl-project/verl/pull/6823) [BREAKING][trainer, cfg] chore: enable V1 trainer by default | 顺带触及 NPU | 2026-06-24 | Begunner | wuxibin89 | 1 | 23 | E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of VLM models<br>e2e_fully_async_policy_fsdp2<br>e2e_fully_async_policy_fsdp2_ascend<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>reward_model_vllm_ascend<br>vllm_ascend |
| [#6838](https://github.com/verl-project/verl/pull/6838) [ci] fix: fix ascend ci bug  | NPU 为主 | 2026-06-24 | yyyy2000 | wucong25 | 1 | 2 | check-title |
| [#6820](https://github.com/verl-project/verl/pull/6820) [env] chore: add verl release 0.8.0  docker for ascend | NPU 为主 | 2026-06-25 | yyyy2000 | wucong25 | 1 | 44 | check-title |
| [#6853](https://github.com/verl-project/verl/pull/6853) [trainer, rollout] feat: log rollout moe load-balance metrics | 顺带触及 NPU | 2026-06-29 | Luosuu | wuxibin89 | 1 | 74 | E2E Ascend RayJob multinode PPO<br>e2e_fully_async_policy_fsdp2_ascend<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend<br>npu_unit_tests<br>trtllm_unit_tests<br>vllm<br>vllm_ascend |
| [#6892](https://github.com/verl-project/verl/pull/6892) [hardware] fix: add flops estimation for ascend a2g3 device | NPU 为主 | 2026-06-30 | Mengyuyang | wucong25 | 1 | 13 | check-title<br>e2e_fully_async_policy_fsdp2_ascend<br>e2e_fully_async_policy_megatron<br>e2e_grpo_trainer_megatron-vlm<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>reward_model_vllm<br>vllm_ascend |
| [#6877](https://github.com/verl-project/verl/pull/6877) [ci] fix: Add more test cases in e2e_ppo_trainer_megatron_sglang_ascen | NPU 为主 | 2026-06-30 | xiazhahe | wucong25 | 1 | 23 | e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-qwen3 |
| [#6900](https://github.com/verl-project/verl/pull/6900) [doc] refactor: update ascend quick_start, add quickstart scripts for  | NPU 为主 | 2026-07-01 | yyyy2000 | wucong25 | 1 | 19 | E2E Ascend testing for RL training scenarios of VLM models |
| [#6886](https://github.com/verl-project/verl/pull/6886) [fully_async] feat: Adapt vLLM 0.19+ for Ascend NPU | NPU 为主 | 2026-07-01 | fh188 | wucong25 | 1 | 48 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_fully_async_policy_fsdp2<br>e2e_fully_async_policy_fsdp2_ascend<br>e2e_grpo_trainer_megatron-vlm<br>vllm_ascend |
| [#6926](https://github.com/verl-project/verl/pull/6926) [doc] fix: update docs for deepseekv3 support | NPU 为主 | 2026-07-03 | xiazhahe | wucong25 | 1 | 2 | check-title |
| [#6929](https://github.com/verl-project/verl/pull/6929) [fully_async] feat: Adapt vLLM >=0.18 and vLLM < 0.19 for Ascend NPU | NPU 为主 | 2026-07-06 | zhouhengan1211 | wuxibin89 | 1 | 48 | check-title<br>e2e_fully_async_policy_fsdp2_ascend<br>e2e_fully_async_policy_megatron<br>e2e_grpo_trainer_megatron-vlm<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b<br>e2e_ppo_trainer_megatron-deepseek<br>model_rmpad_ascend |
| [#6938](https://github.com/verl-project/verl/pull/6938) [cfg] chore: enable FULL_DECODE_ONLY cudagraph mode in Ascend PPO exam | NPU 为主 | 2026-07-06 | chengminhua | wucong25 | 1 | 1 | check-title |
| [#6972](https://github.com/verl-project/verl/pull/6972) [trainer] fix: stabilize Qwen3 Next 80B FSDP rollout on NPU | NPU 为主 | 2026-07-07 | zjchenn | wucong25 | 1 | 0 | pre-commit (3.12) |
| [#6955](https://github.com/verl-project/verl/pull/6955) [env] chore: Adapt qwen3.5 to Docker containers for Verl release 0.8.0 | 顺带触及 NPU | 2026-07-08 | ruanhao566 | wucong25 | 1 | 29 | e2e_fully_async_policy_fsdp2<br>e2e_fully_async_policy_fsdp2_ascend<br>e2e_fully_async_policy_megatron<br>e2e_fully_async_policy_trtllm_megatron_multi_replica<br>e2e_grpo_trainer_megatron-qwen2<br>e2e_grpo_trainer_megatron-vlm<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_sft_vlm<br>setup<br>sgl<br>vllm |
| [#6951](https://github.com/verl-project/verl/pull/6951) [BREAKING][megatron] chore: deprecate vanilla mBridge and make Megatro | 顺带触及 NPU | 2026-07-09 | HollowMan6 | wuxibin89 | 1 | 57 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_fully_async_policy_fsdp2_ascend<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b |
| [#6982](https://github.com/verl-project/verl/pull/6982) [trainer,doc] fix: workaround vLLM multimodal cache in verl 0.8.0, add | 顺带触及 NPU | 2026-07-09 | ruanhao566 | wucong25 | 1 | 10 | check-title |
| [#6998](https://github.com/verl-project/verl/pull/6998) [doc] fix: correct vllm-ascend commit id in A5 install doc | NPU 为主 | 2026-07-10 | zjchenn | beirong8kmiles | 1 | 14 | check-title |
| [#7028](https://github.com/verl-project/verl/pull/7028) [env] fix: Sync Qwen3.5 Dockerfile from 0.8.0 Branch to Main and Pin P | NPU 为主 | 2026-07-13 | ruanhao566 | wucong25 | 1 | 5 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine |
| [#7035](https://github.com/verl-project/verl/pull/7035) [ci] test: update ascend ci docker tag | NPU 为主 | 2026-07-15 | yyyy2000 | wucong25 | 1 | 23 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_fully_async_policy_fsdp2_ascend<br>npu_unit_tests<br>reward_model_vllm_ascend |
| [#6973](https://github.com/verl-project/verl/pull/6973) [ci] feat: add GRPO Qwen3.5-35B Megatron vLLM nightly test for Ascend | NPU 为主 | 2026-07-15 | chengminhua | wucong25 | 1 | 167 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine |
| [#7042](https://github.com/verl-project/verl/pull/7042) [ci] chore: remove vllm_ascend patch and fix ci | NPU 为主 | 2026-07-15 | wucong25 | beirong8kmiles | 1 | 25 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_one_step_off_policy_fsdp2<br>e2e_one_step_off_policy_fsdp2_ascend<br>e2e_one_step_off_policy_megatron<br>e2e_one_step_off_policy_megatron_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>model_rmpad_fsdp2_unstable_ascend<br>npu_unit_tests<br>reward_model_vllm_ascend |
| [#7055](https://github.com/verl-project/verl/pull/7055) [hardware] fix: fix build_npu_attn_mask oom | NPU 为主 | 2026-07-16 | RichardFido | wucong25 | 1 | 4 | E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>check-title<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b<br>npu_unit_tests |
| [#7081](https://github.com/verl-project/verl/pull/7081) [ci] chore: fix nightly ci of npu | NPU 为主 | 2026-07-17 | zhouhengan1211 | wucong25 | 1 | 18 | E2E Ascend testing for RL training scenarios of LLM models |
| [#7074](https://github.com/verl-project/verl/pull/7074) [doc] fix: repair broken Ascend tutorial links and shell filename | NPU 为主 | 2026-07-20 | chengminhua | wucong25 | 1 | 90 | E2E Ascend testing for RL training scenarios of LLM models |
| [#7147](https://github.com/verl-project/verl/pull/7147) [vllm] fix: guard legacy FusedMoE loader patch | NPU 为主 | 2026-07-25 | Mengyuyang | wucong25 | 1 | 2 | cpu_unit_tests<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b<br>e2e_ppo_trainer_fsdp_vllm<br>vllm_ascend |
| [#7161](https://github.com/verl-project/verl/pull/7161) [fsdp] refactor: move unfuse_moe_params to FSDP backend | 顺带触及 NPU | 2026-07-27 | wuxibin89 | wuxibin89 | 0 | 4 | e2e_ppo_trainer_megatron-qwen3<br>model_rmpad_ascend<br>model_rmpad_fsdp2_unstable_ascend |
| [#7190](https://github.com/verl-project/verl/pull/7190) [vllm] refactor: drop support for vLLM older than 0.18.0 | 顺带触及 NPU | 2026-07-30 | aoshen02 | aoshen02 | 1 | 11 | cleanup<br>e2e_fully_async_policy_fsdp2<br>e2e_one_step_off_policy_fsdp2<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>vllm_ascend |
| [#7338](https://github.com/verl-project/verl/pull/7338) [ci] chore: Update npu docker image cann version | NPU 为主 | 2026-08-10 | LeoYao123 | wucong25 | 1 | 1 | check-title |
| [#7354](https://github.com/verl-project/verl/pull/7354) [ci] chore: fix npu ci | NPU 为主 | 2026-08-11 | wucong25 | wuxibin89 | 1 | 6 | e2e_fully_async_policy_fsdp2<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>vllm_ascend |
| [#7345](https://github.com/verl-project/verl/pull/7345) [ci] chore: Fix npu nightly ci | NPU 为主 | 2026-08-12 | LeoYao123 | wucong25 | 1 | 24 | e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-qwen3 |
| [#7372](https://github.com/verl-project/verl/pull/7372) [megatron] fix: Modify the VLM attention mask shape in TND format for  | NPU 为主 | 2026-08-13 | zhouhengan1211 | wucong25 | 1 | 22 | e2e_fully_async_policy_fsdp2<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_sft_llm_ascend<br>e2e_sft_vlm<br>sgl_checkpoint_engine |
| [#7293](https://github.com/verl-project/verl/pull/7293) [ci] chore: Update ci image | NPU 为主 | 2026-08-13 | LeoYao123 | wucong25 | 2 | 165 | E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of LLM models using MindSpeed_LLM engine<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>reward_model_sglang_ascend<br>vllm_ascend |
| [#7374](https://github.com/verl-project/verl/pull/7374) [ci, trainer] feat: remove mindspeedllm backend engine support. | NPU 为主 | 2026-08-14 | pengnuoheng | wuxibin89 | 1 | 45 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>reward_model_sglang_ascend |
| [#7404](https://github.com/verl-project/verl/pull/7404) [ci] chore: Add npu ci env  | NPU 为主 | 2026-08-14 | LeoYao123 | wucong25 | 1 | 4 | E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_ppo_trainer_veomni_vllm_ascend<br>e2e_sft_llm_ascend<br>model_rmpad_ascend<br>model_rmpad_fsdp2_unstable_ascend<br>reward_model_vllm_ascend<br>vllm_ascend |
| [#7127](https://github.com/verl-project/verl/pull/7127) [BREAKING][misc] feat: uv integration | 顺带触及 NPU | 2026-08-17 | ETOgaosion | ETOgaosion | 1 | 603 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_ppo_trainer_veomni_vllm_ascend<br>npu_unit_tests<br>reward_model_sglang_ascend |
| [#7362](https://github.com/verl-project/verl/pull/7362) [ci, trainer] feat: add fsdpturbo backend engine support. | 顺带触及 NPU | 2026-08-17 | pengnuoheng | wuxibin89 | 1 | 144 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_ppo_trainer_fsdp_vllm<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_ppo_trainer_veomni_vllm_ascend<br>reward_model_vllm_ascend<br>vllm_ascend |
| [#7408](https://github.com/verl-project/verl/pull/7408) [perf] feat: add profiler post hook, fix behaviors and allow comprehen | 顺带触及 NPU | 2026-08-19 | ETOgaosion | wuxibin89 | 1 | 119 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-moe-expert-parallel_rocm<br>e2e_ppo_trainer_megatron-qwen3 |
| [#7488](https://github.com/verl-project/verl/pull/7488) [ckpt] fix: hccl error when update weights for npu | NPU 为主 | 2026-08-20 | RichardFido | wucong25 | 1 | 9 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-moe-expert-parallel_rocm<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_ppo_trainer_veomni_vllm_ascend<br>e2e_sft_llm_ascend<br>model_rmpad_ascend<br>model_rmpad_fsdp2_unstable_ascend<br>npu_unit_tests<br>reward_model_vllm_ascend<br>vllm_ascend |
| [#7456](https://github.com/verl-project/verl/pull/7456) [ci] chore: Update ascend ci image | NPU 为主 | 2026-08-20 | lxb007981 | wucong25 | 1 | 54 | E2E Ascend testing for RL training scenarios of LLM models |
| [#7466](https://github.com/verl-project/verl/pull/7466) [cfg, megatron, doc] fix: drop unused actor.router_replay in favor of  | 顺带触及 NPU | 2026-08-24 | YeonwooSung | wuxibin89 | 1 | 121 | E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend<br>e2e_ppo_trainer_fsdp_turbo_vllm<br>e2e_ppo_trainer_fsdp_vllm<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_fsdp_vllm_rocm<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>e2e_ppo_trainer_megatron-moe-expert-parallel_rocm<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_ppo_trainer_veomni_vllm<br>e2e_ppo_trainer_veomni_vllm_ascend<br>sgl |
| [#7518](https://github.com/verl-project/verl/pull/7518) [rollout, ci] fix: make agent-loop tests fully deterministic | 顺带触及 NPU | 2026-08-24 | lxb007981 | wuxibin89 | 1 | 51 | e2e_ppo_trainer_fsdp_vllm_rocm |
| [#7538](https://github.com/verl-project/verl/pull/7538) [vllm, hardware] fix: support modular FusedMoE on NPU | NPU 为主 | 2026-08-25 | ZihaoW123 | wuxibin89 | 1 | 20 | npu_unit_tests |
| [#7544](https://github.com/verl-project/verl/pull/7544) [BREAKING][megatron, cfg] fix: remove unused grad_offload | 顺带触及 NPU | 2026-08-25 | ji-huazhong | wuxibin89 | 1 | 5 | E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b<br>e2e_ppo_trainer_fsdp-qwen2_5vl-3b_ascend<br>e2e_ppo_trainer_fsdp_turbo_vllm<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_ppo_trainer_veomni_vllm<br>e2e_ppo_trainer_veomni_vllm_ascend<br>reward_model_vllm |
| [#7632](https://github.com/verl-project/verl/pull/7632) [vllm] fix: raise max_num_batched_tokens to max_model_len when chunked | 顺带触及 NPU | 2026-08-31 | ETOgaosion | wuxibin89 | 1 | 3 | e2e_ppo_trainer_fsdp_turbo_vllm<br>e2e_ppo_trainer_fsdp_vllm_rocm<br>e2e_ppo_trainer_megatron-deepseek |
| [#7654](https://github.com/verl-project/verl/pull/7654) [ci] chore: fix ci failure with transformers==5.9.0 | 顺带触及 NPU | 2026-09-01 | wuxibin89 | wuxibin89 | 0 | 3 | e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>vllm |
| [#7724](https://github.com/verl-project/verl/pull/7724) [veomni] feat: add async_activation_offload config | 顺带触及 NPU | 2026-09-03 | wuxibin89 | wuxibin89 | 0 | 2 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>model_rmpad_fsdp2_unstable_ascend<br>reward_model_vllm<br>vllm_ascend |
| [#7604](https://github.com/verl-project/verl/pull/7604) [megatron, ci] chore: upgrade Ascend stack to Megatron 0.18.0 | NPU 为主 | 2026-09-04 | lxb007981 | wucong25 | 1 | 140 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_sft_llm_ascend<br>e2e_v1_separate_async_megatron_ascend<br>model_rmpad_fsdp2_unstable_ascend |
| [#7728](https://github.com/verl-project/verl/pull/7728) [rollout] fix: default IPC weight transfer on Ascend A5 hardware | NPU 为主 | 2026-09-07 | kyle-zhangchi | wucong25 | 1 | 90 | e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_sft_llm_ascend<br>model_rmpad_ascend<br>model_rmpad_fsdp2_unstable_ascend<br>npu_unit_tests<br>reward_model_vllm_ascend<br>setup<br>vllm_ascend |
| [#7779](https://github.com/verl-project/verl/pull/7779) [vllm, hardware] fix: patch vllm-ascend for GLM-5.2 RL training on Asc | NPU 为主 | 2026-09-07 | lxb007981 | wucong25 | 1 | 5 | e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>e2e_sft_llm_ascend<br>model_rmpad_ascend<br>model_rmpad_fsdp2_unstable_ascend<br>npu_unit_tests<br>vllm_ascend |
| [#7770](https://github.com/verl-project/verl/pull/7770) [training_utils] feat: Add automatic CUDA/NPU OOM snapshots and multi- | NPU 为主 | 2026-09-08 | ji-huazhong | wuxibin89 | 1 | 42 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-deepseek_ascend<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>e2e_ppo_trainer_megatron-moe-expert-parallel_rocm<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_sft_llm<br>e2e_sft_llm_ascend<br>e2e_sft_vlm<br>e2e_v1_separate_async_megatron<br>e2e_v1_separate_async_megatron_ascend<br>e2e_v1_separate_async_opd_megatron<br>model_rmpad_ascend<br>model_rmpad_fsdp2_unstable_ascend<br>npu_unit_tests<br>sgl<br>vllm_ascend |
| [#7722](https://github.com/verl-project/verl/pull/7722) [perf, tool] fix: Avoid overlapping rollout and training profilers in  | 顺带触及 NPU | 2026-09-08 | mengchengTang | wuxibin89 | 2 | 118 | e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>e2e_sft_llm_ascend<br>model_rmpad_ascend<br>model_rmpad_fsdp2_unstable_ascend<br>npu_unit_tests<br>sgl<br>vllm_ascend |
| [#7837](https://github.com/verl-project/verl/pull/7837) [vllm, hardware] fix: patch vllm-ascend on Ascend NPUs | NPU 为主 | 2026-09-15 | lxb007981 | wucong25 | 1 | 92 | check-title<br>cleanup<br>e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>e2e_ppo_trainer_veomni_vllm_ascend<br>gpu_unit_tests<br>model_rmpad_ascend<br>npu_unit_tests<br>reward_model_sglang_ascend<br>reward_model_vllm_ascend |
| [#7871](https://github.com/verl-project/verl/pull/7871) [hardware] fix: add device_available check for devices other than GPU/ | NPU 为主 | 2026-09-17 | uqyxx | wuxibin89 | 1 | 42 | e2e_ppo_trainer_megatron-moe-expert-parallel<br>model_rmpad_ascend<br>reward_model_vllm_ascend |
| [#7743](https://github.com/verl-project/verl/pull/7743) [ci] refactor: change ascend ci runner label | NPU 为主 | 2026-09-18 | yyyy2000 | wucong25 | 1 | 331 | e2e_sft_llm_ascend<br>vllm_ascend |
| [#7868](https://github.com/verl-project/verl/pull/7868) [vllm, rollout] feat: support W4A8 MXFP rollout refit on Ascend | NPU 为主 | 2026-09-18 | zaney9880 | beirong8kmiles | 1 | 78 | e2e_ppo_trainer_megatron-qwen3<br>e2e_v1_separate_async_megatron_ascend<br>model_rmpad_ascend<br>reward_model_vllm_ascend<br>sgl |
| [#7717](https://github.com/verl-project/verl/pull/7717) [model] chore: add Qwen3.8-27B Megatron GRPO script | 顺带触及 NPU | 2026-09-20 | Feng0w0 | wucong25 | 1 | 408 | E2E Ascend testing for RL training scenarios of VLM models<br>check-title |
| [#7951](https://github.com/verl-project/verl/pull/7951) [misc] chore: upgrade dependency TransferQueue>=0.1.10 | 顺带触及 NPU | 2026-09-20 | wuxibin89 | wuxibin89 | 0 | 2 | E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_sft_llm_ascend<br>e2e_v1_separate_async_fsdp2_ascend<br>reward_model_vllm<br>sgl<br>vllm_ascend |
| [#7980](https://github.com/verl-project/verl/pull/7980) [perf] chore: qwen3.5 122B performance optimization solution for NPU | NPU 为主 | 2026-09-23 | zhouhengan1211 | wucong25 | 1 | 23 | E2E Ascend testing for RL training scenarios of VLM models |
| [#8040](https://github.com/verl-project/verl/pull/8040) [model] fix: Enable use_remove_padding & use_triton_gdn on qwen3.5-122 | NPU 为主 | 2026-09-28 | LeoYao123 | wucong25 | 1 | 2 | check-title |
| [#8033](https://github.com/verl-project/verl/pull/8033) [model, hardware] fix: add opt-in Qwen3-Next NPU state allocation work | NPU 为主 | 2026-09-29 | lxb007981 | wucong25 | 1 | 25 | e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_sft_llm_ascend<br>reward_model_vllm_ascend<br>vllm_ascend<br>vllm_checkpoint_engine |
| [#8051](https://github.com/verl-project/verl/pull/8051) [1/N][BREAKING][megatron] refactor: remove legacy mbridge support | 顺带触及 NPU | 2026-09-29 | ji-huazhong | wuxibin89 | 1 | 3 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_sft_llm_ascend<br>npu_unit_tests<br>vllm<br>vllm_ascend |
| [#7949](https://github.com/verl-project/verl/pull/7949) [ci] feat: add two-node GLM-5.2 top-16 nightly test | NPU 为主 | 2026-09-29 | lxb007981 | beirong8kmiles | 1 | 218 | E2E Ascend RayJob multinode GRPO GLM5.2 Top16 Megatron<br>E2E Ascend testing for RL training scenarios of VLM models |
| [#8065](https://github.com/verl-project/verl/pull/8065) [veomni, ci] fix: upgrade VeOmni APIs and migrate GPU CI to uv | 顺带触及 NPU | 2026-09-30 | Luosuu | wuxibin89 | 1 | 7 | e2e_ppo_trainer_veomni_vllm_ascend<br>e2e_sft_llm_ascend<br>e2e_v1_separate_async_megatron_ascend<br>reward_model_vllm_ascend<br>vllm_ascend |
| [#8144](https://github.com/verl-project/verl/pull/8144) [vllm, hardware] fix: vLLM-Ascend 0.23 sched_yield on ARM hosts and FI | NPU 为主 | 2026-10-08 | fangweii1 | wucong25 | 1 | 3 | E2E Ascend testing for RL training scenarios of VLM models<br>cleanup<br>e2e_ppo_trainer_fsdp-qwen3_5-2b<br>e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>e2e_sft_llm_ascend<br>vllm<br>vllm_ascend |
| [#8149](https://github.com/verl-project/verl/pull/8149) [ci] chore: use cluster PyPI cache for Ascend SFT and VeOmni PPO | NPU 为主 | 2026-10-08 | lxb007981 | wucong25 | 1 | 1 | e2e_sft_llm_ascend |
| [#8142](https://github.com/verl-project/verl/pull/8142) [ci] chore: reduce redundant Ascend workflow runs | NPU 为主 | 2026-10-09 | lxb007981 | wucong25 | 1 | 17 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_sft_llm_ascend<br>e2e_v1_separate_async_fsdp2_ascend<br>vllm_ascend |
| [#8157](https://github.com/verl-project/verl/pull/8157) [ci] fix: set explicit model path for Ascend nightly jobs | NPU 为主 | 2026-10-09 | lxb007981 | wucong25 | 1 | 6 | check-title<br>pre-commit (3.12) |
| [#8172](https://github.com/verl-project/verl/pull/8172) [4/N][BREAKING][megatron] refactor: remove deprecated mcore APIs | 顺带触及 NPU | 2026-10-10 | ji-huazhong | wuxibin89 | 1 | 11 | E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of VLM models<br>cleanup<br>e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_veomni_vllm_ascend<br>e2e_sft_llm_ascend<br>npu_unit_tests<br>vllm_ascend |
| [#8162](https://github.com/verl-project/verl/pull/8162) [ci] fix: fix ascend ci | NPU 为主 | 2026-10-10 | wucong25 | wuxibin89 | 1 | 22 | E2E Ascend testing for RL training scenarios of VLM models |
| [#8181](https://github.com/verl-project/verl/pull/8181) [data] fix: Update TQ version and align config yaml | 顺带触及 NPU | 2026-10-10 | 0oshowero0 | wuxibin89 | 1 | 2 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>npu_unit_tests<br>vllm |
| [#8143](https://github.com/verl-project/verl/pull/8143) [hardware, model, cfg, tests] feat: Ascend CANN fused linear cross-ent | NPU 为主 | 2026-10-15 | RitianD | wuxibin89 | 1 | 164 | E2E Ascend testing for RL training scenarios of LLM models<br>E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_sft_llm<br>e2e_sft_llm_ascend<br>npu_unit_tests<br>vllm_ascend |
| [#8187](https://github.com/verl-project/verl/pull/8187) [fsdp] fix: prevent parameter corruption during FSDP2 CPU offload | 顺带触及 NPU | 2026-10-16 | SelfDLer | wuxibin89 | 1 | 137 | npu_unit_tests<br>reward_model_vllm_ascend<br>sgl<br>vllm<br>vllm_ascend |
| [#8260](https://github.com/verl-project/verl/pull/8260) [rollout, vllm] fix: reject engine_kwargs that override verl-managed v | 顺带触及 NPU | 2026-10-16 | aoshen02 | wuxibin89 | 1 | 2 | E2E Ascend testing for RL training scenarios of LLM models<br>cpu_unit_tests<br>e2e_ppo_trainer_veomni_vllm<br>npu_unit_tests |
| [#8222](https://github.com/verl-project/verl/pull/8222) [ci] chore: use Ascend cluster-local PyPI cache | NPU 为主 | 2026-10-18 | lxb007981 | wucong25 | 1 | 126 | E2E Ascend testing for RL training scenarios of LLM models |
| [#8287](https://github.com/verl-project/verl/pull/8287) [BREAKING][megatron, vllm, sglang, rollout, doc] refactor: unify QAT a | 顺带触及 NPU | 2026-10-19 | wuxibin89 | wuxibin89 | 0 | 1 | e2e_ppo_trainer_fsdp-qwen3_5-2b<br>e2e_ppo_trainer_megatron-moe-expert-parallel<br>npu_unit_tests<br>sgl<br>vllm |
| [#8066](https://github.com/verl-project/verl/pull/8066) [ci, hardware] fix: fix Ascend multinode GLM5.2 top-16-expert training | NPU 为主 | 2026-10-21 | lxb007981 | wucong25 | 1 | 514 | check-title |
| [#8333](https://github.com/verl-project/verl/pull/8333) [ci] fix: support read-only dataset and model mounts in Ascend tests | NPU 为主 | 2026-10-22 | lxb007981 | wucong25 | 1 | 4 | e2e_ppo_trainer_fsdp_vllm_ascend<br>vllm_ascend |
| [#8337](https://github.com/verl-project/verl/pull/8337) [ci] fix: clean up orphaned vLLM processes after Ascend E2E tests | NPU 为主 | 2026-10-23 | lxb007981 | wucong25 | 1 | 16 | e2e_ppo_trainer_veomni_vllm_ascend |
| [#8336](https://github.com/verl-project/verl/pull/8336) [ci] fix: unblock NPU unit tests | NPU 为主 | 2026-10-23 | dodatboii | wucong25 | 1 | 18 | npu_unit_tests |
| [#8343](https://github.com/verl-project/verl/pull/8343) [ci, tests] fix: avoid writes to read-only Ascend model cache | NPU 为主 | 2026-10-26 | lxb007981 | wucong25 | 1 | 83 | npu_unit_tests |
| [#8394](https://github.com/verl-project/verl/pull/8394) [ci] fix: migrate remaining Ascend nightly jobs to 800i runners | NPU 为主 | 2026-10-27 | lxb007981 | wucong25 | 1 | 12 | check-title |
| [#8251](https://github.com/verl-project/verl/pull/8251) [fsdp, vllm] fix: stabilize FSDP-Turbo training and fix the transposit | NPU 为主 | 2026-10-29 | zhouhengan1211 | wucong25 | 1 | 342 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_megatron-qwen3<br>model_rmpad_fsdp2_unstable_ascend |
| [#8500](https://github.com/verl-project/verl/pull/8500) [megatron, rollout, perf] feat: add grouped TileLang quantization for  | 顺带触及 NPU | 2026-11-03 | wuxibin89 | wuxibin89 | 0 | 11 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-moe-expert-parallel_rocm<br>e2e_ppo_trainer_megatron-qwen3<br>npu_unit_tests<br>setup<br>vllm_ascend |
| [#8512](https://github.com/verl-project/verl/pull/8512) [ci] fix: print system memory in Ascend CI workflows | NPU 为主 | 2026-11-03 | lxb007981 | wucong25 | 1 | 3 | npu_unit_tests |
| [#8508](https://github.com/verl-project/verl/pull/8508) [fsdp, ci] fix: optimize Qwen3.5 fsdp-turbo training with fused kernel | 顺带触及 NPU | 2026-11-03 | pengnuoheng | wucong25 | 1 | 9 | vllm_ascend |
| [#8585](https://github.com/verl-project/verl/pull/8585) [vllm, hardware] fix: enable vLLM-Ascend RL mode by default | NPU 为主 | 2026-11-09 | lxb007981 | beirong8kmiles | 1 | 59 | e2e_ppo_trainer_fsdp-qwen3_5-2b_ascend<br>e2e_ppo_trainer_megatron-moe-expert-parallel_rocm<br>npu_unit_tests<br>reward_model_vllm_ascend |
| [#8507](https://github.com/verl-project/verl/pull/8507) [vllm, hardware] refactor: drop obsolete vLLM-Ascend NPU patch shims f | NPU 为主 | 2026-11-09 | floatlibai | wucong25 | 1 | 147 | cleanup<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-qwen3<br>vllm_ascend |
| [#8572](https://github.com/verl-project/verl/pull/8572) [ci, doc] chore: use base_image for all Ascend CI images | NPU 为主 | 2026-11-09 | likaizheng666-sketch | wucong25 | 1 | 76 | npu_unit_tests<br>reward_model_vllm_ascend |
| [#8561](https://github.com/verl-project/verl/pull/8561) [ci] fix: use all 16 NPUs in ci tests | NPU 为主 | 2026-11-09 | lxb007981 | wucong25 | 1 | 97 | vllm_ascend |
| [#8521](https://github.com/verl-project/verl/pull/8521) [ci] fix: apply deterministic rollout settings to multimodal agent tes | 顺带触及 NPU | 2026-11-09 | lxb007981 | wucong25 | 1 | 140 | setup |
| [#8581](https://github.com/verl-project/verl/pull/8581) [env, doc] chore: align Ascend CANN and Megatron dependencies | NPU 为主 | 2026-11-09 | renjunying2 | wucong25 | 1 | 74 | npu_unit_tests<br>reward_model_sglang_ascend<br>setup<br>vllm_ascend |
| [#8608](https://github.com/verl-project/verl/pull/8608) [vllm, hardware] feat: allow sleep level 2 with vllm-ascend >= 0.30.0 | NPU 为主 | 2026-11-09 | lxb007981 | wucong25 | 1 | 3 | cleanup<br>reward_model_vllm_ascend |
| [#8619](https://github.com/verl-project/verl/pull/8619) [ci, hardware] feat: Expand NPU regression coverage and fix HCCL clean | NPU 为主 | 2026-11-12 | lxb007981 | wucong25 | 1 | 48 | check-title<br>cleanup<br>e2e_ppo_trainer_megatron-moe-expert-parallel_rocm |
| [#8654](https://github.com/verl-project/verl/pull/8654) [perf, fsdp, megatron, veomni] feat: add TileLang fused linear cross e | 顺带触及 NPU | 2026-11-13 | wuxibin89 | wuxibin89 | 0 | 37 | e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-qwen3<br>model_rmpad_fsdp2_unstable_ascend |
| [#8665](https://github.com/verl-project/verl/pull/8665) [doc] fix: add Ascend recipe repository links | NPU 为主 | 2026-11-15 | renjunying2 | beirong8kmiles | 1 | 71 | check-title |
| [#8625](https://github.com/verl-project/verl/pull/8625) [BREAKING][trainer, recipe, ci, doc] refactor: remove V0 trainer and m | 顺带触及 NPU | 2026-11-16 | Begunner | wuxibin89 | 1 | 136 | e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-qwen3 |
| [#8698](https://github.com/verl-project/verl/pull/8698) [fsdp, perf] chore: deepseek v4 flash performance optimization solutio | NPU 为主 | 2026-11-17 | zhouhengan1211 | wucong25 | 1 | 30 | model_rmpad_fsdp2_unstable_ascend<br>npu_unit_tests |
| [#8687](https://github.com/verl-project/verl/pull/8687) [perf] feat: mstx profiler support schedule to actor update mini batch | 顺带触及 NPU | 2026-11-17 | SoraAzzz | wucong25 | 2 | 76 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_ppo_trainer_fsdp_vllm_ascend<br>e2e_ppo_trainer_megatron-moe-expert-parallel_rocm<br>e2e_ppo_trainer_veomni_vllm_ascend<br>model_rmpad_fsdp2_unstable_ascend<br>reward_model_vllm_ascend<br>vllm_ascend |
| [#8734](https://github.com/verl-project/verl/pull/8734) [ci] chore: enable Python fault handling to diagnose intermittent NPU  | NPU 为主 | 2026-11-18 | lxb007981 | wucong25 | 1 | 4 | pre-commit (3.12) |
| [#8762](https://github.com/verl-project/verl/pull/8762) [ci, docker, deps] chore: bump TransferQueue to 0.1.12 | 顺带触及 NPU | 2026-11-20 | OutstanderWang | wuxibin89 | 0 | 14 | check-title<br>cpu_unit_tests<br>pre-commit (3.12)<br>sgl |
| [#8835](https://github.com/verl-project/verl/pull/8835) [veomni, ci] fix: align checkpoint API usage and score centering tests | 顺带触及 NPU | 2026-11-25 | ji-huazhong | wuxibin89 | 1 | 15 | cleanup<br>sgl<br>vllm<br>vllm_ascend |
| [#8804](https://github.com/verl-project/verl/pull/8804) [ci] fix: remove retired in-cluster pypi mirror from Ascend workflows | NPU 为主 | 2026-11-28 | ccijunk | wucong25 | 1 | 116 | vllm_ascend |
| [#8888](https://github.com/verl-project/verl/pull/8888) [perf, hardware, training_utils] feat: optimize CUDA/Ascend fused line | NPU 为主 | 2026-11-30 | wuxibin89 | wuxibin89 | 0 | 61 | vllm |
| [#8788](https://github.com/verl-project/verl/pull/8788) [ci, hardware] fix: avoid the torch_npu 2.10 logger teardown race in A | NPU 为主 | 2026-11-30 | lxb007981 | wucong25 | 1 | 199 | cpu_unit_tests<br>e2e_ppo_trainer_fsdp-qwen3_5-2b<br>e2e_ppo_trainer_veomni_vllm_ascend<br>sgl |
| [#8927](https://github.com/verl-project/verl/pull/8927) [vllm, hardware] fix: restore the bucketed MTP guard and Ascend MoE we | NPU 为主 | 2026-11-30 | lxb007981 | wuxibin89 | 1 | 4 | e2e_ppo_trainer_megatron-qwen3 |
| [#8944](https://github.com/verl-project/verl/pull/8944) [BREAKING][cfg, worker, trainer, doc] feat: enable use_remove_padding  | 顺带触及 NPU | 2026-12-01 | wuxibin89 | wuxibin89 | 0 | 1 | cleanup<br>vllm |
| [#8867](https://github.com/verl-project/verl/pull/8867) [doc, ci] feat: add doc quality review workflow | 顺带触及 NPU | 2026-12-02 | zery00568 | wucong25 | 1 | 142 | cleanup<br>npu_unit_tests<br>sgl |
| [#8978](https://github.com/verl-project/verl/pull/8978) [BREAKING][worker, rollout, trainer, training_utils, tool, reward] ref | 顺带触及 NPU | 2026-12-03 | wuxibin89 | wuxibin89 | 0 | 14 | e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek |
| [#8963](https://github.com/verl-project/verl/pull/8963) [fsdp, vllm] feat: Support deepseek v4 context parallel function with  | NPU 为主 | 2026-12-03 | zhouhengan1211 | wuxibin89 | 1 | 32 | E2E Ascend testing for RL training scenarios of VLM models<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>gpu_unit_tests<br>npu_unit_tests |
| [#9036](https://github.com/verl-project/verl/pull/9036) [trainer, data, misc] feat: upgrade tensordict to 0.14.3 and batch res | 顺带触及 NPU | 2026-12-04 | wuxibin89 | wuxibin89 | 0 | 0 | e2e_ppo_trainer_fsdp_sglang_ascend<br>sgl |
| [#8947](https://github.com/verl-project/verl/pull/8947) [ci] feat: recommend Ascend PR workflows from nightly coverage | NPU 为主 | 2026-12-04 | lxb007981 | wucong25 | 1 | 78 | e2e_ppo_trainer_fsdp_sglang_ascend<br>setup<br>sgl |
| [#9077](https://github.com/verl-project/verl/pull/9077) [BREAKING][fsdp, megatron, veomni, worker, ci] refactor: remove non-us | 顺带触及 NPU | 2026-12-07 | wuxibin89 | wuxibin89 | 0 | 3 | e2e_ppo_trainer_fsdp_sglang_ascend |
| [#9110](https://github.com/verl-project/verl/pull/9110) [worker, hardware] feat: add Ascend NPU TileLang backends for FP4/FP8  | NPU 为主 | 2026-12-08 | wuxibin89 | wuxibin89 | 0 | 0 | E2E Ascend testing for RL training scenarios of LLM models<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>e2e_ppo_trainer_megatron-qwen3<br>e2e_ppo_trainer_veomni_vllm_ascend<br>e2e_v1_separate_async_fsdp2_ascend<br>model_rmpad_ascend<br>model_rmpad_fsdp2_unstable_ascend<br>npu_unit_tests<br>reward_model_sglang_ascend |
| [#9082](https://github.com/verl-project/verl/pull/9082) [ci] chore: use generic Ascend A3 runner labels for mixed clusters | NPU 为主 | 2026-12-08 | lxb007981 | beirong8kmiles | 2 | 26 | npu_unit_tests<br>reward_model_vllm_ascend / reward_model_vllm_ascend |
| [#9099](https://github.com/verl-project/verl/pull/9099) [doc] fix: pin the Qwen3.5 Ascend environment and update tutorial exam | NPU 为主 | 2026-12-08 | renjunying2 | beirong8kmiles | 2 | 8 | check-title |
| [#9084](https://github.com/verl-project/verl/pull/9084) [vllm, hardware] fix: preserve causal masks on Ascend FIA graph replay | NPU 为主 | 2026-12-09 | Mengyuyang | wucong25 | 1 | 43 | e2e_ppo_trainer_fsdp_sglang_ascend<br>reward_model_sglang_ascend |
| [#9146](https://github.com/verl-project/verl/pull/9146) [training_utils, hardware] fix: avoid Ascend 910 UB overflow and sync  | NPU 为主 | 2026-12-09 | wuxibin89 | wuxibin89 | 0 | 1 | e2e_ppo_trainer_fsdp_sglang_ascend<br>reward_model_sglang_ascend |
| [#9122](https://github.com/verl-project/verl/pull/9122) [ckpt, hardware] fix: register Mooncake buffers on Ascend huge pages | NPU 为主 | 2026-12-10 | lxb007981 | wucong25 | 1 | 48 | e2e_ppo_trainer_fsdp_sglang_ascend |
| [#8940](https://github.com/verl-project/verl/pull/8940) [hardware] feat: one-sided RDMA P2P capability with NIXL, HIXL, and lo | 顺带触及 NPU | 2026-12-11 | jianjunzhong | wuxibin89 | 1 | 239 | cleanup<br>e2e_ppo_trainer_fsdp_sglang_ascend<br>e2e_ppo_trainer_megatron-deepseek<br>npu_unit_tests_2_npu |
| [#9153](https://github.com/verl-project/verl/pull/9153) [sglang, ci] fix: select Ascend defaults and restore Megatron NPU test | NPU 为主 | 2026-12-13 | fangweii1 | wucong25 | 1 | 78 | gpu_unit_tests<br>setup |
| [#9224](https://github.com/verl-project/verl/pull/9224) [doc] feat: Auto-translate Chinese docs to English 2026-12-13 (24 file | NPU 为主 | 2026-12-14 | zery00568 | wucong25 | 1 | 1 | pre-commit (3.12) |
| [#9172](https://github.com/verl-project/verl/pull/9172) [ci] refactor: extract Ascend multinode nightly helpers | NPU 为主 | 2026-12-14 | lxb007981 | wucong25 | 1 | 91 | npu_unit_tests_2_npu |
| [#9243](https://github.com/verl-project/verl/pull/9243) [ci] feat: expand Ascend precision test recommendations to all non-SGL | NPU 为主 | 2026-12-15 | lxb007981 | wucong25 | 1 | 24 | vllm |
| [#9254](https://github.com/verl-project/verl/pull/9254) [hardware] fix: discover a visible Ascend board for IPC version checks | NPU 为主 | 2026-12-17 | Rain6ow | wucong25 | 1 | 53 | cleanup<br>e2e_ppo_trainer_megatron-qwen3<br>reward_model_vllm<br>sgl |
| [#9403](https://github.com/verl-project/verl/pull/9403) [perf, worker, hardware, tests] refactor: optimize multi-label linear  | NPU 为主 | 2026-12-21 | wuxibin89 | wuxibin89 | 0 | 1 | vllm_ascend / vllm_ascend |
| [#9155](https://github.com/verl-project/verl/pull/9155) [ci] test: add Kimi-K3 4-node nightly CI using the recipe patches | 顺带触及 NPU | 2026-12-22 | renjunying2 | wucong25 | 1 | 293 | type-coverage-check |
| [#9391](https://github.com/verl-project/verl/pull/9391) [ci, hardware] fix: clean up vLLM workers and handle Ascend weight tra | NPU 为主 | 2026-12-22 | renjunying2 | wucong25 | 1 | 33 | e2e_ascend / E2E Ascend testing for RL training scenarios of LLM models |

## 附录 B：2026 年 12 月带失败 NPU job 合入的 35 个 PR

> 简写：`API`=`admin_auth_headers`；`FI`=`flashinfer_python`；`None`=旧镜像 `get_device_capability`；`LCE自身/继承`=#9106 UB 溢出；`新镜像`=12-23 vLLM 0.34 / triton-ascend post3；`KV`=`KVBatchMeta`；`端口`=EADDRINUSE；`exec`=execCpToPod；`gloo`=gloo 超时；`fork`=EngineCore fork；`OOM`=host OOM 207001。

| PR | 合入日 | 分组 / 批准 / 合入人 | 失败 job | 根因构成 | 责任 |
| --- | --- | --- | ---: | --- | --- |
| [#8201](https://github.com/verl-project/verl/pull/8201) | 12-23 | 其余 / 1 / wuxibin89 | 1 | 端口×1（`reward_model_vllm_ascend`） | 外部 |
| [#8203](https://github.com/verl-project/verl/pull/8203) | 12-03 | 其余 / 0 / wuxibin89 | 2 | KV×1（`npu_unit_tests`，自身）；None×1（`fsdp_sglang`） | **自身** + 镜像 |
| [#8721](https://github.com/verl-project/verl/pull/8721) | 12-01 | 其余 / 1 / wuxibin89 | 1 | fork×1（`vllm_ascend`，run 为 11-26） | 外部 |
| [#8867](https://github.com/verl-project/verl/pull/8867) | 12-02 | 顺带触及 NPU / 1 / wucong25 | 1 | LCE 用例×1（`npu_unit_tests`） | 外部（主线用例） |
| [#8899](https://github.com/verl-project/verl/pull/8899) | 12-09 | 其余 / 0 / wuxibin89 | 9 | LCE 继承×7；API×2 | 继承 #9106 + 镜像 |
| [#8940](https://github.com/verl-project/verl/pull/8940) | 12-11 | 顺带触及 NPU / 1 / wuxibin89 | 2 | FI×1；npu-smi×1 | 外部 |
| [#8947](https://github.com/verl-project/verl/pull/8947) | 12-04 | NPU 为主 / 1 / wucong25 | 1 | None×1 | 外部（镜像） |
| [#8963](https://github.com/verl-project/verl/pull/8963) | 12-03 | NPU 为主 / 1 / wuxibin89 | 3 | KV×1（继承 #8203）；None×1；exec×1 | 继承 + 外部 |
| [#8978](https://github.com/verl-project/verl/pull/8978) | 12-03 | 顺带触及 NPU / 0（本人）/ wuxibin89 | 1 | None×1 | 外部（镜像） |
| [#9009](https://github.com/verl-project/verl/pull/9009) | 12-04 | 其余 / 0（本人）/ wuxibin89 | 3 | 端口×2；None×1 | 外部 |
| [#9036](https://github.com/verl-project/verl/pull/9036) | 12-04 | 顺带触及 NPU / 0（本人）/ wuxibin89 | 1 | None×1 | 外部（镜像） |
| [#9042](https://github.com/verl-project/verl/pull/9042) | 12-14 | 其余 / 0 / wuxibin89 | 2 | FI×1；npu-smi×1 | 外部 |
| [#9077](https://github.com/verl-project/verl/pull/9077) | 12-07 | 顺带触及 NPU / 0（本人）/ wuxibin89 | 1 | None×1 | 外部（镜像） |
| [#9078](https://github.com/verl-project/verl/pull/9078) | 12-07 | GPU 专属 / 0（本人）/ wuxibin89 | 3 | API×2；端口×1 | 依赖升级 PR；失败因 NPU 镜像滞后 |
| [#9082](https://github.com/verl-project/verl/pull/9082) | 12-08 | NPU 为主 / 2 / beirong8kmiles | 2 | 端口×1；gloo×1 | 外部 |
| [#9084](https://github.com/verl-project/verl/pull/9084) | 12-09 | NPU 为主 / 1 / wucong25 | 2 | API×2 | 外部（镜像） |
| [#9089](https://github.com/verl-project/verl/pull/9089) | 12-08 | 其余 / 1 / wuxibin89 | 2 | API×2 | 外部（镜像） |
| [#9106](https://github.com/verl-project/verl/pull/9106) | 12-08 | 其余 / 0（本人）/ wuxibin89 | 8 | LCE 自身×6；API×2 | **自身** + 镜像 |
| [#9110](https://github.com/verl-project/verl/pull/9110) | 12-08 | NPU 为主 / 0（本人）/ wuxibin89 | 8 | LCE 继承×6；API×2 | 继承 #9106 + 镜像 |
| [#9122](https://github.com/verl-project/verl/pull/9122) | 12-10 | NPU 为主 / 1 / wucong25 | 1 | FI×1 | 外部（镜像） |
| [#9140](https://github.com/verl-project/verl/pull/9140) | 12-18 | 其余 / 1 / wuxibin89 | 1 | npu-smi×1 | 外部（测试框架） |
| [#9146](https://github.com/verl-project/verl/pull/9146) | 12-09 | NPU 为主 / 0（本人）/ wuxibin89 | 2 | API×2 | 外部（镜像） |
| [#9172](https://github.com/verl-project/verl/pull/9172) | 12-14 | NPU 为主 / 1 / wucong25 | 1 | npu-smi×1 | 外部（测试框架） |
| [#9195](https://github.com/verl-project/verl/pull/9195) | 12-14 | GPU 专属 / 1 / wuxibin89 | 2 | FI×1；npu-smi×1 | 外部 |
| [#9196](https://github.com/verl-project/verl/pull/9196) | 12-14 | 其余 / 0 / wuxibin89 | 2 | exec×1；npu-smi×1 | 外部 |
| [#9197](https://github.com/verl-project/verl/pull/9197) | 12-14 | 其余 / 1 / wuxibin89 | 2 | FI×1；npu-smi×1 | 外部 |
| [#9229](https://github.com/verl-project/verl/pull/9229) | 12-17 | 其余 / 1 / wuxibin89 | 1 | npu-smi×1 | 外部（测试框架） |
| [#9237](https://github.com/verl-project/verl/pull/9237) | 12-15 | 其余 / 1 / wuxibin89 | 1 | npu-smi×1 | 外部（测试框架） |
| [#9326](https://github.com/verl-project/verl/pull/9326) | 12-17 | 其余 / 0 / wuxibin89 | 2 | 端口×2（`reward_model_sglang_ascend`、`npu_unit_tests`） | 外部 |
| [#9338](https://github.com/verl-project/verl/pull/9338) | 12-23 | NPU 为主 / 1 / wuxibin89 | 6 | 新镜像：softcap×3、507035×1、pydantic×1；端口×1 | 外部（新镜像） |
| [#9390](https://github.com/verl-project/verl/pull/9390) | 12-21 | 其余 / 0（本人）/ wuxibin89 | 1 | 端口×1（`megatron-deepseek`） | 外部 |
| [#9391](https://github.com/verl-project/verl/pull/9391) | 12-22 | NPU 为主 / 1 / wucong25 | 1 | exec×1 | 外部 |
| [#9403](https://github.com/verl-project/verl/pull/9403) | 12-21 | NPU 为主 / 0（本人）/ wuxibin89 | 1 | 端口×1（`vllm_ascend`） | 外部 |
| [#9419](https://github.com/verl-project/verl/pull/9419) | 12-23 | 其余 / 1 / wuxibin89 | 8 | 新镜像：softcap×3、507035×2、pydantic×1；OOM×2 | 外部（新镜像 + 资源） |
| [#9467](https://github.com/verl-project/verl/pull/9467) | 12-23 | NPU 为主 / 0（本人）/ wuxibin89 | 1 | 507035×1（`v1_separate_async`） | 外部（新镜像） |

## 附录 C：2026 年 12 月带失败 GPU job 合入的 26 个 PR

> 简写：`控制面`=runner 管理网关连接超时（`setup`、`cleanup` job）；`ray stop`=训练通过后收尾命令崩溃；`失联`=runner 与 GitHub 失去连接；`端口`=EADDRINUSE；`多模态轮数`=`test_multimodal_tool_agent`；`工具轮数`=`test_tool_agent`；`logprob`=`test_vllm_topk_support.py`；`时序`=`test_server_adapter`；`过期检查`=#8721 在 11-26 的旧结果。最后一列是合入前已经出结果的失败 job 数。

| PR | 合入日（UTC） | 分组 / 批准 / 合入人 | 失败 job | 根因构成 | 责任 | 合入前已完成 |
| --- | --- | --- | ---: | --- | --- | ---: |
| [#8721](https://github.com/verl-project/verl/pull/8721) | 12-01 | 其余 / 1 / wuxibin89 | 4 | 过期检查×3：`model_rmpad`（`BucketNotFoundError`）、`fsdp-qwen3_5-2b`（`next_power_of_2`）、`gpu_unit_tests`（共享内存）；ray stop×1（`megatron-deepseek`） | 继承 + 基础设施 | 4 |
| [#8944](https://github.com/verl-project/verl/pull/8944) | 12-01 | 顺带触及 NPU / 0（本人） / wuxibin89 | 2 | 控制面×1（`vllm/cleanup`）；工具轮数×1（`vllm`） | 不稳定 | 2 |
| [#8867](https://github.com/verl-project/verl/pull/8867) | 12-02 | 顺带触及 NPU / 1 / wucong25 | 2 | 多模态轮数×1（`sgl`）；控制面×1（`gpu_unit_tests/cleanup`） | 不稳定 | 2 |
| [#8978](https://github.com/verl-project/verl/pull/8978) | 12-03 | 顺带触及 NPU / 0（本人） / wuxibin89 | 1 | ray stop×1（`e2e_ppo_trainer_megatron-deepseek`） | 基础设施 | 0 |
| [#8203](https://github.com/verl-project/verl/pull/8203) | 12-03 | 其余 / 0 / wuxibin89 | 4 | 端口×2（`gpu_unit_tests`、`sgl_checkpoint_engine`）；多模态轮数×1（`sgl`）；ROCm×1（`e2e_ppo_trainer_megatron-moe-expert-parallel_rocm`） | 不稳定 + 未定位 | 4 |
| [#8963](https://github.com/verl-project/verl/pull/8963) | 12-03 | NPU 为主 / 1 / wuxibin89 | 1 | KVBatchMeta×1（`gpu_unit_tests`） | 继承（`#8203`） | 1 |
| [#9036](https://github.com/verl-project/verl/pull/9036) | 12-04 | 顺带触及 NPU / 0（本人） / wuxibin89 | 1 | 端口×1（`sgl`） | 不稳定 | 0 |
| [#8947](https://github.com/verl-project/verl/pull/8947) | 12-04 | NPU 为主 / 1 / wucong25 | 2 | 控制面×1（`vllm/setup`）；工具轮数×1（`sgl`） | 不稳定 | 2 |
| [#9078](https://github.com/verl-project/verl/pull/9078) | 12-07 | GPU 专属 / 0（本人） / wuxibin89 | 1 | 控制面×1（`e2e_sft_llm/setup`） | 基础设施 | 1 |
| [#9089](https://github.com/verl-project/verl/pull/9089) | 12-08 | 其余 / 1 / wuxibin89 | 1 | ray stop×1（`e2e_ppo_trainer_megatron-moe-expert-parallel`） | 基础设施 | 0 |
| [#9106](https://github.com/verl-project/verl/pull/9106) | 12-08 | 其余 / 0（本人） / wuxibin89 | 1 | 控制面×1（`gpu_unit_tests/cleanup`） | 基础设施 | 0 |
| [#9110](https://github.com/verl-project/verl/pull/9110) | 12-08 | NPU 为主 / 0（本人） / wuxibin89 | 2 | ray stop×1（`e2e_ppo_trainer_megatron-deepseek`）；失联×1（`e2e_ppo_trainer_megatron-qwen3`） | 基础设施 | 0 |
| [#8899](https://github.com/verl-project/verl/pull/8899) | 12-09 | 其余 / 0 / wuxibin89 | 2 | 控制面×2（`gpu_unit_tests/setup`、`megatron_sglang/setup`） | 基础设施 | 0 |
| [#8940](https://github.com/verl-project/verl/pull/8940) | 12-11 | 顺带触及 NPU / 1 / wuxibin89 | 3 | ray stop×1（`e2e_ppo_trainer_megatron-deepseek`）；控制面×2（`gpu_unit_tests/cleanup`、`vllm/cleanup`） | 基础设施 | 3 |
| [#9153](https://github.com/verl-project/verl/pull/9153) | 12-13 | NPU 为主 / 1 / wucong25 | 2 | 控制面×1（`e2e_sft_vlm/setup`）；失联×1（`gpu_unit_tests`） | 基础设施 | 2 |
| [#9197](https://github.com/verl-project/verl/pull/9197) | 12-14 | 其余 / 1 / wuxibin89 | 1 | 多模态轮数×1（`vllm`） | 不稳定 | 1 |
| [#9237](https://github.com/verl-project/verl/pull/9237) | 12-15 | 其余 / 1 / wuxibin89 | 1 | 端口×1（`e2e_ppo_trainer_megatron-qwen3`） | 不稳定 | 0 |
| [#9243](https://github.com/verl-project/verl/pull/9243) | 12-15 | NPU 为主 / 1 / wucong25 | 1 | 多模态轮数×1（`vllm`） | 不稳定 | 1 |
| [#9229](https://github.com/verl-project/verl/pull/9229) | 12-17 | 其余 / 1 / wuxibin89 | 5 | image_pad×5（`fsdp-qwen3_5-2b`（sgl）、`fsdp-qwen3_5-2b`（vllm）、`e2e_ppo_trainer_veomni_vllm`、`sgl`、`vllm`） | **自身** | 0 |
| [#9254](https://github.com/verl-project/verl/pull/9254) | 12-17 | NPU 为主 / 1 / wucong25 | 4 | 端口×2（`e2e_ppo_trainer_megatron-qwen3`、`reward_model_vllm`）；多模态轮数×1（`sgl`）；控制面×1（`model/cleanup`） | 不稳定 | 3 |
| [#9326](https://github.com/verl-project/verl/pull/9326) | 12-17 | 其余 / 0 / wuxibin89 | 2 | 时序×1（`sgl_checkpoint_engine`）；logprob×1（`vllm`） | 不稳定 | 0 |
| [#9390](https://github.com/verl-project/verl/pull/9390) | 12-21 | 其余 / 0（本人） / wuxibin89 | 1 | ray stop×1（`e2e_ppo_trainer_megatron-deepseek`） | 基础设施 | 0 |
| [#8201](https://github.com/verl-project/verl/pull/8201) | 12-23 | 其余 / 1 / wuxibin89 | 1 | 控制面×1（`megatron_sglang/cleanup`） | 基础设施 | 0 |
| [#9419](https://github.com/verl-project/verl/pull/9419) | 12-23 | 其余 / 1 / wuxibin89 | 4 | 端口×1（`gpu_unit_tests`）；ray stop×1（`e2e_ppo_trainer_megatron-deepseek`）；ROCm×1（`e2e_ppo_trainer_megatron-moe-expert-parallel_rocm`）；控制面×1（`model/cleanup`） | 基础设施 + 不稳定 + 未定位 | 0 |
| [#9467](https://github.com/verl-project/verl/pull/9467) | 12-23 | NPU 为主 / 0（本人） / wuxibin89 | 3 | 端口×1（`reward_model_sglang`）；控制面×1（`megatron_sglang_2/cleanup`）；logprob×1（`vllm`） | 不稳定 | 0 |
| [#9338](https://github.com/verl-project/verl/pull/9338) | 12-23 | NPU 为主 / 1 / wuxibin89 | 1 | ray stop×1（`e2e_ppo_trainer_megatron-moe-expert-parallel`） | 基础设施 | 1 |
