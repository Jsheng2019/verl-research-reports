# verl 定时（nightly）流水线：GPU 与昇腾 NPU 对比

> 对应报告：主报告 [3.5 nightly 流水线与稳定性](../verl-npu-gpu-gap-report.md#35-nightly-流水线与稳定性)；补充报告 [5.2 NPU 定时任务](../verl-guardianship-and-failures.md#52-npu-定时任务)、[7 每日覆盖率采集任务](../verl-guardianship-and-failures.md#7-每日覆盖率采集任务)

调研日期：2026-12-22。对象：上游 `verl-project/verl` 主分支（本地克隆 `repos/verl-upstream`，HEAD 45a81b6e）和配套仓库 `verl-project/verl-ascend-recipe`。运行历史窗口：2026-11-07 至 2026-12-22（数据采集于 2026-12-22 约 15:00–16:00 UTC，当天部分运行尚未结束）。

标注约定：**[已核实]** 表示有文件行号或 API 数据直接支持；**[推断]** 表示由数据关联得出、未逐一验证因果；**[未能核实]** 表示本次没有查清。

## 目录

- [1. 结论摘要](#1-结论摘要)
- [2. 定时触发的工作流清单](#2-定时触发的工作流清单-已核实)
- [3. 两侧触发方式的结构性差异](#3-两侧触发方式的结构性差异-已核实)
- [4. 三个 NPU nightly 与 GPU 定时任务的逐项对比](#4-三个-npu-nightly-与-gpu-定时任务的逐项对比)
- [5. 回归判定机制](#5-回归判定机制)
- [6. 每日覆盖率采集任务](#6-每日覆盖率采集任务)
- [7. GPU 合入后测试与 NPU 对应工作流的范围和通过率](#7-gpu-合入后测试与-npu-对应工作流的范围和通过率)
- [8. 运行历史与稳定性](#8-运行历史与稳定性)
  - [8.1 定时运行（2026-11-07 至 2026-12-22）](#81-定时运行2026-11-07-至-2026-12-22已核实)
  - [8.2 GPU 合入 main 后的 e2e 运行（同一窗口，作参照）](#82-gpu-合入-main-后的-e2e-运行同一窗口作参照已核实)
- [9. 失败原因（job 级与日志级）](#9-失败原因job-级与日志级)
  - [9.1 nightly_ascend.yml 的 job 级结果](#91-nightly_ascendyml-的-job-级结果-已核实)
  - [9.2 日志证据（共取 8 份失败 job 的日志）](#92-日志证据共取-8-份失败-job-的日志已核实)
  - [9.3 其他 NPU 定时任务的失败位置](#93-其他-npu-定时任务的失败位置-已核实)
  - [9.4 GPU 合入后运行的失败位置（抽查 70 次运行）](#94-gpu-合入后运行的失败位置抽查-70-次运行已核实)
- [10. 差距清单（按影响程度排序）](#10-差距清单按影响程度排序)
  - [NPU 领先或两侧对等的项](#npu-领先或两侧对等的项)
- [11. 未能核实的事项](#11-未能核实的事项)
- [12. 方法说明](#12-方法说明)

## 1. 结论摘要

1. **GPU 侧没有任何定时触发的工作流，历史上也从未有过。** main 分支 62 个工作流文件中有 16 个带 `schedule`，全部是 NPU（12 个）、TPU（1 个）或与硬件无关的仓库维护任务（3 个）。GPU 的端到端测试靠 PR 触发和合入 main 后的 push 触发。[已核实]
2. **NPU 主 nightly 长期处于失败状态。** `nightly_ascend.yml` 45 天共 135 次定时运行，成功 26 次（19%）。其中 17 点时段 45 次运行零成功；12 月 1 日至 14 日连续 14 天三个时段全部失败。[已核实]
3. **失败的主要位置是基线检查步骤，而不是训练本身。** 抽样 63 次运行（12-01 至 12-21）共 246 次 job 执行，96 次失败中有 60 次停在“基线检查”步骤，36 次停在训练步骤。[已核实]
4. **多机 nightly 从未成功过。** 被替换前的 `nightly_ascend_multinode.yml` 37 次运行 0 成功，接替它的 `nightly_ascend_glm52_top16_experts_multinode.yml` 8 次运行 0 成功；抽查其中 7 次失败，全部停在基线检查步骤。[已核实]
5. **NPU 有 GPU 没有的量化回归门禁和多机测试。** NPU nightly 用 `check_npu.py` 对吞吐、单步耗时、内存和两个精度指标设阈值，并覆盖 30B-A3B MoE 和 2 节点、4 节点多机任务；GPU 的 e2e 在 main 分支上没有任何指标断言，通过标准是进程正常退出，且全部是单机 8 卡。[已核实]
6. **NPU 的 CI 计算全部跑在 A3 上。** main 分支所有工作流中没有任何 A2 或 A5 的硬件 runner 标签，而 A2、A5 的镜像每天都在构建。[已核实]

## 2. 定时触发的工作流清单 [已核实]

数据来源：对 `.github/workflows/` 全部 62 个文件解析 `on:` 块（脚本 `scripts/nightly/scan_workflows.py`）。

| 类别 | 工作流 | cron（UTC） | 运行环境 | 说明 |
|---|---|---|---|---|
| NPU 训练 | `nightly_ascend.yml` | 每天 17:00、18:00、19:00 | 华为自托管 A3，16 卡或 8 卡 | 12 个启用 job，另 2 个被注释停用 |
| NPU 多机 | `nightly_ascend_glm52_top16_experts_multinode.yml` | 每天 17:00 | A3 提交节点，2 个 16 卡工作节点 | GLM5.2 Top16-experts，Megatron |
| NPU 多机 | `nightly_kimi_k3_multinode.yml` | 每天 18:00 | A3 提交节点，4 个 16 卡工作节点 | Kimi-K3 100B，FSDPTurbo；cron 于 2026-12-22 加入 |
| NPU 覆盖率 | `coverage-collection-npu.yml` | 每天 15:00 | 调用 14 个 Ascend 可复用工作流 | 每日跑一遍 Ascend 的 PR 负载并收集覆盖率 |
| NPU 冒烟 | `torchaudio_ascend.yml` | 每天 23:00 | Ascend 镜像 | 检查最新 A3 镜像内的 torchaudio；cron 于 2026-12-22 加入 |
| NPU 镜像 | `docker-build-ascend-a2.yml`、`docker-build-ascend-sglang-a2.yml` | 每天 16:00 | GitHub 托管机（只构建，不测试） | |
| NPU 镜像 | `docker-build-ascend-a3.yml`、`a5.yml` | 每天 19:00 | 同上 | |
| NPU 镜像 | `docker-build-ascend-sglang-a3.yml`、`a5.yml` | 每天 16:00 | 同上 | |
| NPU 文档 | `schedule_doc_translate_ascend.yaml` | 每周日 00:00 | LLM 接口 | 把 `docs/ascend_tutorial/zh` 自动翻译成英文 |
| TPU | `nightly_tpu.yml` | 每天 09:00 | GKE 上的 Cloud TPU v6e | cron 于 2026-12-21 加入 |
| 仓库通用 | `pre-commit.yml`、`scorecard.yml` | 每周 | GitHub 托管机 | |
| 仓库通用 | `precommit-autofix.yml` | 每小时 | GitHub 托管机 | |
| GPU | 无 | | | |

补充事实：

- main 分支的提交历史里，文件名含 nightly 的工作流只出现过 5 个，全部是 Ascend 或 TPU 的；对 5 个 GPU 主力工作流做 `git log -S"schedule:"` 没有任何记录。[已核实]
- `nightly_ascend.yml` 按时段拆分 job：17 点跑 PPO Qwen3-8B（FSDP + vLLM）、GRPO Qwen3-VL-8B（FSDP2 + vLLM）、GRPO Qwen3-30B-A3B（Megatron + SGLang）；18 点跑 GSPO Qwen3-30B-A3B（Megatron + vLLM）、GRPO Qwen3.5-2B（FSDP2 + vLLM）和 4 个快速上手冒烟任务；19 点跑 GRPO Qwen3.5-2B（FSDPTurbo）、GRPO Qwen3-30B-A3B（VeOmni）、GSPO Qwen3-8B（FSDP2 + vLLM）。依据：`nightly_ascend.yml:53`、`:105`、`:231`、`:286`、`:338`、`:386`、`:436`、`:484`、`:526`、`:574`、`:616`、`:670` 的 `if` 条件。[已核实]
- 被注释停用的两个 job 是 DAPO Moonlight-16B（Megatron + vLLM）和 GRPO Qwen3.5-35B（Megatron + vLLM），前者注释写明“因性能指标不稳定暂时停用”（`nightly_ascend.yml:173-174`）。[已核实]

## 3. 两侧触发方式的结构性差异 [已核实]

| 项目 | GPU | 昇腾 NPU |
|---|---|---|
| e2e 的触发方式 | PR 触发，加上合入 `main`、`v0.*` 后的 push 触发（按路径过滤）。例：`e2e_ppo_trainer_megatron_vllm.yml:39-58` | 14 个 `*_ascend.yml` 通过 `workflow_call` 被调用，由 `precision-test-npu.yml`（PR 触发）和 `coverage-collection-npu.yml`（每日定时）调用；`nightly_ascend.yml` 独立定时运行 |
| 定时运行 | 无 | 每日 4 次（15:00 覆盖率收集，17:00、18:00、19:00 nightly），另有 2 个多机任务 |
| 合入后是否立即验证 | 是，每次相关合入都会触发（45 天内每个 e2e 工作流 106 至 217 次 push 运行） | e2e 可复用工作流没有 push 触发，合入后最长要等到次日的定时运行 |
| Runner | 火山引擎弹性机，单机 8 张 L20（`e2e_ppo_trainer_megatron_vllm.yml:122`） | 华为自托管 A3，标签均为 `linux-aarch64-a3-*`（`nightly_ascend.yml:54`、`:106`、`:232` 等） |
| 环境安装方式 | `uv run --frozen`，依赖由 `uv.lock` 锁定（`.github/workflows/README.md:75`） | 使用镜像自带的 Python 和 pip；上游说明 Ascend 工作流设置 `VERL_USE_UV=0` 回退（`.github/workflows/README.md:130-132`） |
| 镜像 | `verl:uv.cu130.dev5`（`e2e_ppo_trainer_megatron_vllm.yml:100`） | `swr.cn-southwest-2.myhuaweicloud.com/.../verl:latest-vllm-a3-ubuntu` 等浮动标签（`nightly_ascend.yml:57`、`:290`） |
| job 超时 | 35 至 60 分钟 | 180 分钟（`nightly_ascend.yml:55`）；多机 300 分钟（`nightly_ascend_glm52_top16_experts_multinode.yml:37`）和 360 分钟（`nightly_kimi_k3_multinode.yml:37`） |
| 并发控制 | 同一工作流同一分支一组，main 上不取消进行中的运行（`e2e_ppo_trainer_megatron_vllm.yml:91-93`） | `nightly_ascend.yml` 和 `nightly_kimi_k3_multinode.yml` 没有并发配置；GLM5.2 多机为 `queue: max`（`:18-20`）；覆盖率收集为 `cancel-in-progress: false` |
| `continue-on-error` | 抽查的 5 个 GPU e2e 工作流中为 0 处 | `nightly_ascend.yml` 和两个多机工作流中为 0 处 |
| 失败通知 | 抽查的 5 个 GPU e2e 工作流中没有 | `nightly_ascend.yml` 和两个多机工作流中没有 |
| 日志归档 | 抽查的 5 个 GPU e2e 工作流中没有上传 artifact | 同左；TPU nightly 会上传日志（`nightly_tpu.yml:108-115`） |
| 硬件代际 | 不适用 | 只有 A3；A2、A5 只构建镜像，没有硬件测试 |

## 4. 三个 NPU nightly 与 GPU 定时任务的逐项对比

GPU 没有定时任务，下表用 GPU 合入 main 后的 e2e 运行作参照，两者触发条件不同，不能直接当成同类比较。

| 项目 | `nightly_ascend.yml` | GLM5.2 多机 | Kimi-K3 多机 | GPU 合入后 e2e |
|---|---|---|---|---|
| 模型与规模 | Qwen3-8B、Qwen3-VL-8B、Qwen3-30B-A3B、Qwen3.5-2B、Qwen3-0.6B | GLM5.2 Top16-experts | Kimi-K3-expert16-top8-100B | Qwen3 系列、Qwen3-30B-A3B、Qwen3.5 VLM、DeepSeek 小模型 |
| 算法 | PPO、GRPO、GSPO | GRPO | GRPO | PPO、GRPO 等 |
| 训练后端 | FSDP、FSDP2、Megatron、VeOmni、FSDPTurbo | Megatron | FSDPTurbo | FSDP、FSDP2、Megatron、VeOmni、TorchTitan |
| 推理引擎 | vLLM、SGLang | 未在本次核实 | vLLM（vllm-ascend，带补丁） | vLLM、SGLang、TensorRT-LLM（已停用） |
| 节点与卡数 | 单机 16 卡或 8 卡 | 2 个工作节点，每个 16 卡（`:29`） | 4 个工作节点，共 64 卡（`:25-27`） | 单机 8 卡，无多机任务 |
| 训练步数 | 快速上手任务为 1 步（`:480`、`:522`、`:570`、`:612`），其余取脚本默认值 | PR 上 1 步，定时 10 步（`:93`） | 未在本次核实 | 各脚本自定 |
| 特有能力 | 基线门禁（5 个 job） | 基线门禁，仅在定时运行时执行（`:106-112`） | 使用配套仓库的补丁，并记录补丁哈希（`:72-79`） | LoRA、FP8 rollout、检查点合并等测试 |
| 定时运行次数（45 天） | 135 | 8（2026-12-14 起） | 0（cron 于 2026-12-22 加入） | 不适用 |

## 5. 回归判定机制

| 项目 | GPU | 昇腾 NPU | TPU |
|---|---|---|---|
| 通过标准 | 进程退出码为 0 | 7 个 job 仅看退出码；5 个 job 加 1 个多机任务另做基线检查 | 精度阈值 |
| 指标断言 | main 分支上没有。`tests/special_e2e/check_results.py` 存在，但全仓库没有调用它的地方；e2e 脚本和工作流里也没有奖励或性能断言 | `check_npu.py` 检查 5 项 | GSM8K 验证准确率不低于 0.45（`tests/special_tpu/verify_tpu_e2e_log.py:261`） |
| 阈值 | 不适用 | 内存超出基线 1 GB 以上失败（`baseline/check_npu.py:123`）；吞吐下降超过 5% 失败（`:132`）；单步耗时上升超过 5% 失败（`:141`）；`critic/rewards/mean` 与基线相差超过 0.05 失败（`:150`）；`training/rollout_probs_diff_mean` 变化超过 5% 失败（`:159`）；指标取第 5 至 14 步的平均值（`:54`） | |
| 基线来源 | 不适用 | 配套仓库 `verl-ascend-recipe` 的 `baseline/a3/nightly_log/` 下的文本文件，运行时从 `main` 分支 HEAD 下载（`nightly_ascend.yml:48`、`:99-100`） | 脚本内固定值 |
| 基线是否锁定版本 | 不适用 | 否，取的是 `main` 分支最新内容 | 不适用 |

## 6. 每日覆盖率采集任务

`coverage-collection-npu.yml` 不是回归门禁，也不检查覆盖率是否达标。它为 PR 选择 NPU 测试提供数据。工作流名称中的 precision 指精准选择测试，不是数值精度。

工作方式［已核实，依据工作流文件和 `scripts/ci/coverage/README.md`］：

- 每天 UTC 15:00 运行，也可以手动触发。它调用 PR 阶段使用的 14 个 NPU 测试工作流，传入 `coverage_mode: true`。这 14 个工作流是 `e2e_ascend`、`e2e_ppo_trainer_megatron_sglang_2_ascend`、`e2e_ppo_trainer_megatron_sglang_ascend`、`e2e_ppo_trainer_megatron_vllm_2_ascend`、`e2e_ppo_trainer_megatron_vllm_ascend`、`e2e_ppo_trainer_veomni_vllm_ascend`、`e2e_sft_llm_ascend`、`e2e_v1_separate_async_ascend`、`model_ascend`、`npu_unit_tests`、`reward_model_sglang_ascend`、`reward_model_vllm_ascend`、`sgl_ascend` 和 `vllm_ascend`。
- 测试内容不变，只是在 coverage.py 下运行，记录每个工作流的测试步骤执行了 `verl/` 下的哪些代码。数据准备、安装和打包的命令不记录。
- 结果汇总成“工作流到执行过的代码”的映射（`test_case_map.json`），连同源码快照发布为工件 `ascend-precision-map-<attempt>`，保留 14 天。有作业失败时，仍然发布不完整的映射。
- PR 进来时，`precision-test-npu.yml` 取最近 14 天的映射，优先使用最新的完整映射，否则使用覆盖工作流最多的不完整映射。它找出执行过 PR 所改动代码的工作流，与路径规则（`scripts/ci/coverage/pr_paths.json`）取并集，每个选中的工作流运行一次，运行时不采集覆盖率。
- 这 14 个工作流不带 `pull_request` 或 `push` 触发，只能由其他工作流调用。调用方有两个：这个采集任务和 PR 的路由工作流。它们合入 main 之后不会重跑，所以这个任务是它们每天在 main 上唯一的一次运行。任务的失败不阻塞任何事，通过标准仍然只是退出码。
- 仓库的 README 写明 `worker_coverage_verified` 和 `selection_ready` 两项仍为 false：进程数不能证明每个 Ray actor 都被记录到。

这个功能的改动历史：#8947（12-04）引入；#9083（12-09）减少工件的保留量；#9121（12-10）修复推荐结果丢失；#9243（12-15）把推荐范围扩展到所有不带 SGLang 的 PR 工作流；#9336（12-20）接入 SGLang 的 4 个工作流。在此之前每次采集调用 10 个工作流，此后是 14 个。

运行情况［已核实］：

- 12-04 到 12-22 每天运行一次，共 19 次。12 次全部作业通过，失败的是 12-08、12-15、12-16、12-17、12-19、12-20 和 12-21。
- 12-22 的运行调用了 14 个工作流，24 个作业全部通过，发布的映射是完整的。
- 12-15、12-16、12-17 和 12-21 的运行各有 1 个作业失败，12-20 有 3 个。汇总作业照常运行并发布不完整的映射，清理工件的作业被跳过。

对 PR 测试选择的影响［已核实，样本 14 次］：

抽查 12-21 13:07 至 12-22 18:00 已结束的 30 次路由运行，其中 14 次有路由记录，另外 16 次没有任何作业。路由记录是路由作业日志中以 `ascend_workflow_selection=` 开头的一行。

| 路径规则选中的数量 | 覆盖率推荐中属于这 14 个工作流的数量 | 实际运行的数量 | 运行次数 |
|---|---|---|---|
| 0 | 0 | 0 | 2 |
| 1 | 0 | 1 | 2 |
| 1 | 1 | 1 | 1 |
| 2 | 1 | 2 | 1 |
| 13 | 2 | 13 | 2 |
| 14 | 0 | 14 | 1 |
| 14 | 13 | 14 | 3 |
| 14 | 14 | 14 | 2 |

- 14 次运行中，选择器都执行成功，实际运行的集合与只按路径规则得到的集合完全相同。覆盖率推荐的、属于这 14 个工作流的名称，都已经被路径规则选中。
- 有 4 次运行中，覆盖率还推荐了这 14 个之外的名称，例如 `docker-build-ascend-a3.yml`、`nightly_ascend.yml`、`torchaudio_ascend.yml` 和 TPU 的工作流。路由器只调用配置过的 14 个工作流，这些名称被忽略。
- 路径规则本身很宽：14 次运行中有 6 次选中了全部 14 个工作流。并集只能增加不能减少，所以覆盖率数据在这个样本里没有让任何 PR 多跑或者少跑测试。
- 样本只有两天的 14 次运行，不能推广到所有 PR。

这 14 次运行使用的基线映射来自 12-20、12-21 和 12-22 的采集，其中前两次的映射不完整。

PR 阶段的执行率是这个功能起作用的前提。12-21 02:43 至 12-23 05:37 的 200 次路由运行［已核实］：

| 结论 | 运行次数 |
|---|---|
| 等待批准 | 132 |
| 失败，没有任何作业 | 41 |
| 失败，作业运行之后失败 | 8 |
| 成功 | 14 |
| 取消 | 3 |
| 尚未结束 | 2 |

数据与脚本：`data/ci-q/` 下的 `router_runs.json`、`router_records.json`、`collection_runs.json` 和 `collection_details.json`；脚本是 `scripts/ci-q/` 下的 `router_runs.py` 和 `collection_runs.py`。

## 7. GPU 合入后测试与 NPU 对应工作流的范围和通过率

GPU 在合入 main 后触发的 18 个测试工作流中，有 13 个在 NPU 上有名称对应的工作流。另外 5 个没有 NPU 对应的工作流：`e2e_sft_vlm.yml`、`e2e_v1_separate_async_opd.yml`、`e2e_ppo_trainer_torchtitan_vllm.yml`、`e2e_ppo_grpo_trainer_trtllm.yml` 和 `e2e_ppo_trainer_megatron_vllm_rocm.yml`。NPU 的 `e2e_ascend.yml` 在 FSDP 上测试 PPO 和 GRPO，这部分在 GPU 上包含在 `e2e_ppo_trainer_megatron_vllm_2.yml` 里。

NPU 的 14 个对应工作流由每日的覆盖率采集任务运行。下面的比较［已核实］依据三样东西：工作流里的测试步骤名称、工作流引用的测试文件和脚本、训练脚本里的配置项。测试步骤按步骤名称以 Test、Running、Run、Train、Profiling 或 E2E 开头统计。

| 测试内容 | GPU 工作流 | 测试步骤 | NPU 工作流 | 测试步骤 | NPU 没有的测试 |
|---|---|---|---|---|---|
| Megatron 加 vLLM | `e2e_ppo_trainer_megatron_vllm.yml` | 7 | `e2e_ppo_trainer_megatron_vllm_ascend.yml` | 1 | `run_ppo_trainer_megatron.sh` 的 Megatron-Bridge、FP8 rollout、Megatron 与 FSDP 混合的 PPO 三种配置。NPU 只运行 `run_qwen3_5_35b_grpo_megatron.sh` |
| Megatron 加 vLLM，以及 FSDP 训练 | `e2e_ppo_trainer_megatron_vllm_2.yml` | 18 | `e2e_ppo_trainer_megatron_vllm_2_ascend.yml` | 7 | `run_ppo_trainer_megatron.sh` 的融合算子、FP8、Megatron-Bridge LoRA 三种配置；`run_function_reward.sh` 的断点恢复后继续训练和 GRPO LoRA 两个步骤；FSDP checkpoint 的合并测试 |
| Megatron 加 SGLang | `e2e_ppo_trainer_megatron_sglang.yml` | 5 | `e2e_ppo_trainer_megatron_sglang_ascend.yml` | 4 | FP8 rollout 这一种配置 |
| SGLang 加 rmpad | `e2e_ppo_trainer_megatron_sglang_2.yml` | 4 | `e2e_ppo_trainer_megatron_sglang_2_ascend.yml` | 2 | VLM 的 GRPO 训练，以及 torch 和 triton 两种融合算子的变体。NPU 多一个 Qwen3.5-2B 的测试 |
| VeOmni 加 vLLM | `e2e_ppo_trainer_veomni_vllm.yml` | 3 | `e2e_ppo_trainer_veomni_vllm_ascend.yml` | 3 | 无 |
| SFT | `e2e_sft_llm.yml` | 6 | `e2e_sft_llm_ascend.yml` | 5 | liger 内核的配置；`sft/test_sft_engine_all.sh`（TileLang 跨引擎测试） |
| V1 异步训练 | `e2e_v1_separate_async.yml` | 2 | `e2e_v1_separate_async_ascend.yml` | 2 | 无，两边都运行 FSDP2 和 Megatron 两种配置 |
| 模型层 | `model.yml` | 7 | `model_ascend.yml` | 9 | 无，两边运行相同的 6 个测试文件 |
| 单元测试 | `gpu_unit_tests.yml` | 3 | `npu_unit_tests.yml` | 6 | `utils/test_special_linear_cross_entropy_tp.py`。NPU 多 3 个 NPU 专用的测试文件 |
| vLLM 奖励模型 | `reward_model_vllm.yml` | 5 | `reward_model_vllm_ascend.yml` | 4 | `special_e2e/run_v1_colocate_async_disrm.sh` |
| SGLang 奖励模型 | `reward_model_sglang.yml` | 2 | `reward_model_sglang_ascend.yml` | 2 | 无 |
| vLLM rollout | `vllm.yml` | 9 | `vllm_ascend.yml` | 6 | `test_vllm_prefix_cache_versioning.py`、`test_vllm_rank_local_bake.py`、`checkpoint_engine/test_d2h_checkpoint_engine.py`，以及 5 个需要 vllm 的 CPU 测试 |
| SGLang rollout | `sgl.yml` | 3 | `sgl_ascend.yml` | 2 | `test_sglang_score_centering.py`、`checkpoint_engine/test_special_server_adapter.py`。NPU 多一个多模态 agent loop 测试 |
| FSDP 上的 PPO 和 GRPO | 包含在上表第二行 | 不适用 | `e2e_ascend.yml` | 6 | 不适用 |

合计 GPU 74 个测试步骤，NPU 59 个。

模型规模：GPU 合入后测试的真实权重都在 2B 以下，Qwen3-30B-A3B 用占位模型。NPU 的对应工作流多数也在 2B 以下，另有三个使用真实权重的测试，各训练 1 步：Qwen3-8B（`run_qwen3_8b_grpo_profiling.sh`）、Qwen3-VL-8B-Instruct（`run_qwen3_vl_8b_Instruct_fsdp2_npu.sh`，由工作流传入 `TOTAL_TRAINING_STEPS=1`）和 Qwen3.5-35B-A3B（`run_qwen3_5_35b_grpo_megatron.sh`）。`e2e_ascend.yml` 里的 Qwen3-30B-A3B 同样使用占位模型（`USE_DUMMY_MODEL=True`）。

通过情况［已核实］：

| 测试内容 | GPU 合入后的运行次数 | 成功率 | 不含取消 | NPU 对应工作流在每日运行中的通过次数 |
|---|---|---|---|---|
| Megatron 加 vLLM | 99 | 65.7% | 81.2% | 18 / 19 |
| Megatron 加 vLLM，以及 FSDP 训练 | 99 | 72.7% | 92.3% | 8 / 8 |
| Megatron 加 SGLang | 99 | 58.6% | 74.4% | 2 / 3 |
| SGLang 加 rmpad | 99 | 62.6% | 76.5% | 3 / 3 |
| VeOmni 加 vLLM | 99 | 78.8% | 91.8% | 8 / 8 |
| SFT | 158 | 75.3% | 93.0% | 19 / 19 |
| V1 异步训练 | 91 | 76.9% | 97.2% | 8 / 8 |
| 模型层 | 158 | 64.6% | 84.3% | 8 / 8 |
| 单元测试 | 99 | 69.7% | 87.3% | 5 / 8 |
| vLLM 奖励模型 | 158 | 72.2% | 93.4% | 18 / 19 |
| SGLang 奖励模型 | 158 | 76.6% | 92.4% | 2 / 3 |
| vLLM rollout | 158 | 51.9% | 70.7% | 8 / 8 |
| SGLang rollout | 99 | 53.5% | 71.6% | 3 / 3 |
| FSDP 上的 PPO 和 GRPO | 不适用 | 不适用 | 不适用 | 6 / 8 |
| 合计 | 不适用 | 不适用 | 不适用 | 116 / 125，即 93% |

- GPU 的数字来自 11-23 至 12-22 合入 main 后的运行。NPU 的数字来自 12-04 至 12-22 的 19 次每日运行。14 个工作流接入每日运行的时间不同：5 个从 12-04 起每天运行，共 19 次；6 个从 12-15 起运行，共 8 次；3 个从 12-20 起运行，共 3 次。
- 一个工作流在一次运行中算作通过，条件是它的全部作业都成功。19 次运行共有 200 个作业，190 个成功。
- NPU 的每日运行没有被取消的记录。GPU 合入后的运行约有 20% 在开始前被取消，所以“不含取消”一列更适合与 NPU 比较。
- 通过率高不等于有人看护：这些工作流每天只运行一次，结果最长要等一天，失败后没有通知，也没有跟进。

数据与脚本：`data/ci-q/scope_pairs.txt` 和 `data/ci-q/collection_per_workflow.json`；脚本是 `scripts/ci-q/` 下的 `scope_pairs.py`。

## 8. 运行历史与稳定性

### 8.1 定时运行（2026-11-07 至 2026-12-22）[已核实]

数据来源：GitHub Actions API，按工作流逐个拉取完整列表（仓库级列表接口最多只返回最近 1000 条，不够用）。

| 工作流 | 运行次数 | 成功 | 失败 | 取消 | 成功率 | 成功运行耗时中位数 | 首次至末次运行 |
|---|---|---|---|---|---|---|---|
| `nightly_ascend.yml` | 135 | 26 | 106 | 3 | 19% | 41 分钟 | 11-07 至 12-21 |
| `nightly_ascend_glm52_top16_experts_multinode.yml` | 8 | 0 | 8 | 0 | 0% | 不适用 | 12-14 至 12-21 |
| `nightly_ascend_multinode.yml`（已于 12-13 后被替换） | 37 | 0 | 32 | 5 | 0% | 不适用 | 11-07 至 12-13 |
| `nightly_kimi_k3_multinode.yml` | 0 | 0 | 0 | 0 | 不适用 | 不适用 | 尚无定时运行 |
| `coverage-collection-npu.yml` | 18 | 11 | 7 | 0 | 61% | 43 分钟 | 12-04 至 12-21 |
| `docker-build-ascend-a2.yml` | 45 | 37 | 8 | 0 | 82% | 131 分钟 | 11-07 至 12-21 |
| `docker-build-ascend-a3.yml` | 45 | 34 | 11 | 0 | 76% | 153 分钟 | 11-07 至 12-21 |
| `docker-build-ascend-a5.yml` | 45 | 37 | 8 | 0 | 82% | 117 分钟 | 11-07 至 12-21 |
| `docker-build-ascend-sglang-a2.yml` | 45 | 6 | 39 | 0 | 13% | 117 分钟 | 11-07 至 12-21 |
| `docker-build-ascend-sglang-a3.yml` | 45 | 6 | 39 | 0 | 13% | 135 分钟 | 11-07 至 12-21 |
| `docker-build-ascend-sglang-a5.yml` | 9 | 9 | 0 | 0 | 100% | 39 分钟 | 12-13 至 12-21 |
| `schedule_doc_translate_ascend.yaml` | 7 | 2 | 5 | 0 | 29% | 不足 1 分钟 | 11-08 至 12-20 |
| `nightly_tpu.yml` | 1 | 1 | 0 | 0 | 100% | 18 分钟 | 12-22 |
| `torchaudio_ascend.yml` | 0 | 0 | 0 | 0 | 不适用 | 不适用 | 尚无定时运行 |
| `scorecard.yml`（与硬件无关） | 7 | 0 | 7 | 0 | 0% | 不适用 | 11-09 至 12-21 |

`nightly_ascend.yml` 按时段拆分：

| 时段（UTC） | 运行次数 | 成功 | 失败 | 取消 |
|---|---|---|---|---|
| 17 点 | 45 | 0 | 44 | 1 |
| 18 点 | 45 | 5 | 39 | 1 |
| 19 点 | 45 | 21 | 23 | 1 |

2026-12-01 至 12-14 连续 14 天三个时段全部失败；11-23 三次运行均被取消，原因未查。[已核实]

### 8.2 GPU 合入 main 后的 e2e 运行（同一窗口，作参照）[已核实]

| 工作流 | 运行次数 | 成功 | 失败 | 取消 | 成功率（全部） | 成功率（不含取消） |
|---|---|---|---|---|---|---|
| `e2e_ppo_trainer_megatron_sglang.yml` | 139 | 87 | 28 | 23 | 63% | 76% |
| `e2e_ppo_trainer_megatron_sglang_2.yml` | 139 | 98 | 21 | 20 | 70% | 82% |
| `e2e_ppo_trainer_megatron_vllm.yml` | 139 | 89 | 28 | 21 | 64% | 76% |
| `e2e_ppo_trainer_megatron_vllm_2.yml` | 139 | 106 | 9 | 23 | 76% | 92% |
| `e2e_ppo_trainer_torchtitan_vllm.yml` | 13 | 13 | 0 | 0 | 100% | 100% |
| `e2e_ppo_trainer_veomni_vllm.yml` | 140 | 118 | 7 | 15 | 84% | 94% |
| `e2e_sft_llm.yml` | 217 | 168 | 14 | 33 | 77% | 92% |
| `e2e_sft_vlm.yml` | 217 | 169 | 11 | 35 | 78% | 94% |
| `e2e_v1_separate_async.yml` | 127 | 103 | 3 | 21 | 81% | 97% |
| `e2e_v1_separate_async_opd.yml` | 106 | 91 | 3 | 12 | 86% | 97% |
| 以上 10 个 CUDA e2e 合计 | 1376 | 1042 | 124 | 203 | 76% | 89% |
| `e2e_ppo_trainer_megatron_vllm_rocm.yml` | 139 | 87 | 9 | 41 | 63% | 91% |
| GPU 单元、模型、rollout 测试 6 个工作流合计 | 1148 | 795 | 133 | 211 | 69% | 86% |

`e2e_ppo_trainer.yml` 自 #6568（2026-06-03）起只有一个 pre-commit 检查作业，不是端到端测试，未计入本表。

GPU 侧的取消运行值得单独说明：抽查 12 个被取消的运行，job 列表都是空的，说明它们在任何 job 开始之前就被取消，原因从 API 数据看不出来。取消集中在 2026-12-14，当天每个工作流有 8 至 11 个运行被取消。[已核实] [原因未能核实]

## 9. 失败原因（job 级与日志级）

### 9.1 `nightly_ascend.yml` 的 job 级结果 [已核实]

抽样最近 21 天（12-01 至 12-21）的全部 63 次运行，每个 job 应执行 21 次。

| job | 成功 | 失败 | 失败停在基线检查 | 失败停在训练 |
|---|---|---|---|---|
| PPO Qwen3-8B，FSDP + vLLM | 1 | 20 | 20 | 0 |
| GRPO Qwen3-VL-8B，FSDP2 + vLLM | 8 | 13 | 12 | 1 |
| GRPO Qwen3-30B-A3B，Megatron + SGLang | 6 | 15 | 14 | 1 |
| GSPO Qwen3-30B-A3B，Megatron + vLLM | 18 | 2 | 2 | 0 |
| GSPO Qwen3-8B，FSDP2 + vLLM | 8 | 13 | 12 | 1 |
| GRPO Qwen3.5-2B，FSDP2 + vLLM | 19 | 1 | 0 | 1 |
| GRPO Qwen3.5-2B，FSDPTurbo + vLLM | 20 | 1 | 0 | 1 |
| GRPO Qwen3-30B-A3B，VeOmni | 21 | 0 | 0 | 0 |
| 快速上手 FSDP2 + vLLM | 19 | 1 | 0 | 1 |
| 快速上手 Megatron + vLLM | 19 | 1 | 0 | 1 |
| 快速上手 FSDP2 + SGLang | 6 | 14 | 0 | 14 |
| 快速上手 Megatron + SGLang | 5 | 15 | 0 | 15 |
| 合计（246 次） | 150 | 96 | 60 | 36 |

时间分布：

- 两个 SGLang 快速上手任务在 12-01 至 12-14 每天失败，12-15 起转为成功（12-18 有一次失败）。
- Qwen3-VL-8B 和 GSPO Qwen3-8B 的基线检查在 12-01 至 12-13 每天失败，12-14 起转为成功。
- PPO Qwen3-8B 的基线检查截至 12-21 仍然几乎每天失败，21 次里只成功 1 次。

与之对应的三次改动：

- 2026-12-13，配套仓库提交 #219：“publish A3 nightly baselines and recalibrate rollout probability differences”。
- 2026-12-14，上游提交 #9187：“fix: read A3 baselines for Ascend nightly jobs”。也就是说在此之前，A3 上的 nightly 读取的是 A2 的基线。
- 2026-12-15，上游提交 #9189：“add Qwen3.5-2B and restore Ascend SGLang nightly tests”。

时间上的吻合说明 12 月中旬的转绿与这三处修正有关。**[推断]** 12-01 至 12-14 的连续失败主要来自基线不匹配和 SGLang 相关的不兼容，而不是训练功能在这两周里一直坏着。

### 9.2 日志证据（共取 8 份失败 job 的日志）[已核实]

基线检查失败的 5 份，训练都已跑完：

| job 与日期 | 未达标项 | 性能指标实际情况 |
|---|---|---|
| PPO Qwen3-8B，12-21 | `critic/rewards/mean` 与基线相差 0.069（阈值 0.05） | 吞吐比基线高 7.8%，单步耗时低 9.8% |
| PPO Qwen3-8B，12-01 | 吞吐下降 18.8%、单步耗时上升 16.1%、奖励均值相差 0.088、概率差变化 7.0%，共 4 项 | 性能确实低于基线 |
| GSPO Qwen3-8B，12-13 | `training/rollout_probs_diff_mean` 变化 9.4% | 吞吐比基线高 26.7% |
| GRPO Qwen3-VL-8B，12-13 | `training/rollout_probs_diff_mean` 变化 13.3% | 吞吐比基线高 24.4% |
| GLM5.2 多机，12-21 | 奖励均值相差 0.072；概率差变化 10327.6%（实测 0.543，基线 0.0052） | 吞吐比基线高 42.6% |

对应链接：

- https://github.com/verl-project/verl/actions/runs/50853893211/job/156957710801
- https://github.com/verl-project/verl/actions/runs/46700184873/job/142831213733
- https://github.com/verl-project/verl/actions/runs/49151327092/job/151198654823
- https://github.com/verl-project/verl/actions/runs/49138466646/job/151157612177
- https://github.com/verl-project/verl/actions/runs/50852970071/job/156954559917

训练步骤失败的 3 份：

| job 与日期 | 报错 | 链接 |
|---|---|---|
| GRPO Qwen3-30B-A3B，Megatron + SGLang，12-20 | `torch.distributed.DistStoreError: wait timeout after 1800000ms`，发生在 torch_npu 创建进程组时 | https://github.com/verl-project/verl/actions/runs/50654839372/job/156304309145 |
| 快速上手 FSDP2 + SGLang，12-14 | `AttributeError: 'DriverConfig' object has no attribute '_active'`，位于 `verl/workers/kernel/linear_cross_entropy/triton/lce_asc.py:115` | https://github.com/verl-project/verl/actions/runs/49355893597/job/151889478752 |
| 快速上手 Megatron + SGLang，12-18 | `torch.OutOfMemoryError`，`aclrtMallocHostWithCfg` 返回错误码 207001 | https://github.com/verl-project/verl/actions/runs/50356443477/job/155346933269 |

第二份说明 verl 代码访问的 Triton 驱动属性在 SGLang 镜像里不存在，属于代码与镜像内依赖版本不匹配。**[推断]**

### 9.3 其他 NPU 定时任务的失败位置 [已核实]

- `coverage-collection-npu.yml`：抽查 6 次运行（4 次失败、2 次成功），失败分散在 6 个不同 job，各 1 次：MindSpeed 端到端测试、双卡单元测试、SGLang 奖励模型、vLLM 奖励模型、VLM 端到端任务的容器初始化步骤。其余 job 在抽查中全部成功。
- 两个多机工作流：抽查 GLM5.2 的 4 次失败和被替换前的多机工作流的 3 次失败，全部停在“基线检查”步骤，训练步骤都已完成。
- `docker-build-ascend-sglang-a2.yml`、`a3.yml`：抽查各 2 次失败，CANN 基础镜像的构建和合并 job 都成功，失败的是最终的“Build and push images Quay”步骤。具体报错未查。

### 9.4 GPU 合入后运行的失败位置（抽查 70 次运行）[已核实]

- 测试步骤本身失败：`megatron-deepseek` job 6 次，其中 5 次停在 profiling 或 Megatron-Bridge 预加载步骤；“latest vLLM Rollout async with agent loop” 3 次；SGLang 的 agent loop 2 次；GEO3K VLM、VeOmni、ROCm MoE、`model_engine` 等各 1 至 2 次。
- 基础设施失败：`volcengine/vemlp-github-runner@v1` 在 setup 或 cleanup 阶段失败 10 次，涉及 7 个工作流。

## 10. 差距清单（按影响程度排序）

| 编号 | 影响程度 | 差距 | 证据 | 标注 |
|---|---|---|---|---|
| G1 | 高 | NPU 主 nightly 长期失败，回归信号失效：45 天成功率 19%，17 点时段零成功，12-01 至 12-14 连续 14 天全失败 | 第 8.1 节 | 已核实 |
| G2 | 高 | 回归门禁依赖手工维护且未锁定版本的基线。基线取自配套仓库 `main` 分支最新内容，一旦过期，性能正常的运行也会被判失败。PPO Qwen3-8B 在性能优于基线的情况下仍持续失败 | `nightly_ascend.yml:48`、`:99-100`；第 9.2 节 | 已核实 |
| G3 | 高 | 多机 nightly 从未成功。两个多机任务共 45 次运行全部失败，抽查的 7 次失败都停在基线检查步骤；Kimi-K3 的定时任务还没有运行记录 | 第 8.1 节、第 9.3 节 | 已核实 |
| G4 | 中 | nightly 只覆盖 A3。A2 和 A5 的镜像每天构建，但 main 分支上没有任何在这两代硬件上执行的 CI 任务 | 对全部工作流检索 runner 标签的结果 | 已核实 |
| G5 | 中 | NPU 的 e2e 没有“合入即验证”。GPU 每次相关合入都会触发 e2e；NPU 的 e2e 只在 PR 和每日定时中运行，合入后到被发现问题的间隔最长接近一天 | 第 3 节 | 已核实 |
| G6 | 中 | SGLang 镜像每日构建的成功率只有 13%（A2、A3 各 39 次失败） | 第 8.1 节、第 9.3 节 | 已核实 |
| G7 | 中 | nightly 的运行环境没有完全锁定：镜像使用 `latest-*` 浮动标签，FSDPTurbo 和基线文件在运行时从远端分支的最新提交获取 | `nightly_ascend.yml:57`、`:416`；`nightly_kimi_k3_multinode.yml:72-79` | 已核实 |
| G8 | 低 | nightly 失败没有通知，也不归档日志 | 第 3 节 | 已核实 |
| G9 | 低 | `nightly_ascend.yml` 全文没有 `concurrency` 配置，17 点和 18 点时段的任务最长各跑 180 分钟，在时间上会重叠 | `nightly_ascend.yml` 全文 | 已核实；抽样中排队时间中位数为 0 分钟，未见实际排队 |
| G10 | 低 | 文档自动翻译的定时任务成功率 29% | 第 8.1 节 | 已核实 |
| G11 | 低 | nightly 中有 2 个 job 被注释停用，其中一个注明是因性能指标不稳定 | `nightly_ascend.yml:173-174`、`:719-763` | 已核实 |

### NPU 领先或两侧对等的项

- **量化回归门禁**：NPU nightly 对吞吐、单步耗时、内存和精度指标设了阈值；GPU 的 e2e 在 main 分支上没有任何指标断言。这是 NPU 独有的能力，只是当前可靠性不佳（见 G1、G2）。
- **更大规模和更多形态的覆盖**：NPU nightly 覆盖 30B-A3B MoE 模型、VeOmni 和 FSDPTurbo 两个后端，以及 2 节点和 4 节点的多机任务（4 节点任务尚无定时运行记录）；GPU 的 CI 全部是单机 8 卡。
- **每日完整回归**：NPU 每天固定跑一轮完整的 PR 负载（覆盖率收集），与当天是否有代码变更无关；GPU 只在有相关合入时才运行。
- **每日镜像构建**：A2、A3、A5 三代硬件的 vLLM 和 SGLang 镜像每天都重新构建。
- **Runner 可用性**：自托管 A3 runner 上抽样运行的排队时间中位数为 0 分钟，与 GPU 弹性机相同。

## 11. 未能核实的事项

- GPU 被取消的 203 次 e2e 运行的原因，包括 2026-12-14 的集中取消。
- `nightly_ascend.yml` 在 2026-11-23 三次运行被取消的原因。
- 基线检查失败中，“真实性能或精度回归”与“基线本身过期”各占多少。本次只看了 5 份日志，其中 3 份性能优于基线但精度指标超限。
- 其余 59 个失败 job 没有逐一取日志，训练步骤失败的三种原因在各占多少比例不清楚。
- SGLang 镜像构建失败的具体报错。后来在 `notes/failures-npu.md` 第 6 节和 `notes/deps-examples.md` 4.2 节做了抽样和根因分析。
- Kimi-K3 多机 nightly 的实际运行情况，因为它的定时触发是 2026-12-22 才加入的。
- `scorecard.yml` 在 push 和定时运行中全部失败的原因。它与 NPU 无关，没有深究。

## 12. 方法说明

- 工作流配置：用 PyYAML 解析 62 个工作流文件，只读取文本，不执行仓库内的任何脚本。
- 运行历史：仓库级的运行列表接口最多返回 1000 条，因此改为按工作流逐个拉取。各工作流按触发方式的运行总数来自每个工作流、每种触发方式各一次查询。
- job 级结论：按分层抽样共查询 150 次（NPU 80 次，GPU 70 次）。
- 日志：在 150 次之外另外下载了 8 份失败 job 的日志，只用于确认失败原因。
- 其余 REST 调用约 560 次（运行列表、运行总数、工作流清单），没有使用 GraphQL。

数据与脚本位置：

- 数据：`data/nightly/`，其中 `per/` 是各工作流的完整运行列表，`per_summary.json` 是汇总，`jobs/` 是 job 级结果，`logs/` 是 8 份日志。
- 脚本：`scripts/nightly/`。
