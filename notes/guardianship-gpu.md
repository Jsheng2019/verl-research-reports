# GPU 侧的看护机制、范围与近一个月成功率，以及 GPU 为什么没有 nightly

> 对应报告：补充报告 [2 GPU 侧的看护机制](../verl-guardianship-and-failures.md#2-gpu-侧的看护机制)、[3 GPU 为什么没有 nightly](../verl-guardianship-and-failures.md#3-gpu-为什么没有-nightly)、[4 看护范围](../verl-guardianship-and-failures.md#4-看护范围)、[5 近一个月的成功率](../verl-guardianship-and-failures.md#5-近一个月的成功率)

数据窗口：运行记录的创建时间在 2026-11-23T00:00:00Z 之后，数据拉取于 2026-12-23 约 01:10 UTC（个别数据在 09:30 UTC 前做了复核）。上游主仓取 main 提交 `4323e8ec`。窗口内 main 共有 158 次推送（2026-11-23T01:59Z 至 2026-12-22T14:56Z，约 29.5 天，平均每天 5.4 次）。

标注约定：没有标注的内容都已对照工作流文件、提交历史或 GitHub 接口返回的数据；〔推断〕和〔未能核实〕单独标出。

## 目录

- [1. 结论摘要](#1-结论摘要)
- [2. 看护机制分几层](#2-看护机制分几层)
  - [2.1 总表](#21-总表)
  - [2.2 失败后有没有跟进机制](#22-失败后有没有跟进机制)
  - [2.3 PR 阶段的运行结论](#23-pr-阶段的运行结论)
  - [2.4 发布分支上没有测试](#24-发布分支上没有测试)
- [3. GPU 为什么没有 nightly](#3-gpu-为什么没有-nightly)
  - [3.1 已核实的事实](#31-已核实的事实)
  - [3.2 推断](#32-推断)
- [4. 看护范围](#4-看护范围)
  - [4.1 合入 main 之后实际运行的工作流](#41-合入-main-之后实际运行的工作流)
  - [4.2 这些工作流覆盖了什么](#42-这些工作流覆盖了什么)
  - [4.3 合入后没有被验证的内容](#43-合入后没有被验证的内容)
  - [4.4 与 NPU 的对照](#44-与-npu-的对照)
  - [4.5 NPU 定时任务在同一窗口的成功率](#45-npu-定时任务在同一窗口的成功率)
- [5. 转绿情况与被取消的运行](#5-转绿情况与被取消的运行)
  - [5.1 失败之后多久转绿](#51-失败之后多久转绿)
  - [5.2 被取消的运行](#52-被取消的运行)
- [6. 未能核实的事项](#6-未能核实的事项)
- [7. 数据与脚本](#7-数据与脚本)

## 1. 结论摘要

1. GPU 侧的看护是“小负载测试加每次变更都跑”：PR 阶段和合入 main 之后运行同一批工作流。仓库里没有 GPU 的定时测试任务，历史上也从未有过。
2. 近一个月，push 到 main 时 11 个端到端工作流共运行 1,086 次，成功率 74.1%，不含被取消的运行是 89.3%。单测、模型和 rollout 的 4 个工作流共 514 次，成功率 59.5%，不含取消是 78.5%。
3. 失败之后没有任何自动跟进：没有通知，没有自动建 issue，没有自动重试，文档里也没有关于 CI 失败或不稳定测试的约定。67% 的失败在下一次运行时转绿，中位间隔 3.1 小时。最长的连续失败跨过周末，接近 100 小时。
4. 有 20.5% 的合入后运行被取消。取消时刻与新运行的创建时刻重合，机制是排队中的旧运行被新提交替换〔机制为推断〕。合入密集时，中间的提交得不到合入后验证。
5. 发布分支上没有任何测试类检查。
6. 同一窗口内，NPU 主 nightly 的成功率是 21.1%（90 次中成功 19 次）。

## 2. 看护机制分几层

### 2.1 总表

| 阶段 | 触发条件 | 运行器与被测环境 | 并发与取消 | 超时 | 失败后的跟进 |
| --- | --- | --- | --- | --- | --- |
| PR 阶段 | 每个测试工作流自带 `pull_request` 触发，目标分支是 `main` 和 `v0.*`（`gpu_unit_tests.yml` 是 `v0.4.x`），都带路径过滤（每个工作流 5 到 21 条规则） | 火山引擎弹性 GPU 机；作业用 `uv run --frozen`，以 `uv.lock` 为被测环境 | 同一个分支有新推送时，旧的运行被取消 | 每个作业 20 到 60 分钟 | 没有自动跟进 |
| 合入 main 之后 | 同一批工作流自带 `push` 触发，目标分支同上。7 个测试工作流不带路径过滤，每次推送都运行；12 个带路径过滤，其中多数的规则比 PR 阶段宽 | 同上 | main 上 `cancel-in-progress` 为假，运行中的任务不会被抢占；排队中的运行会被新运行替换（见 5.2 节） | 同上 | 没有自动跟进，靠后续推送触发的运行 |
| 发布分支 | 测试类工作流的分支过滤只有 `main` 和 `v0.*`，不匹配 `release/*` | 不运行 | 不适用 | 不适用 | 不适用 |
| 对所有 PR 生效的检查 | `check-pr-title.yml`、`secrets_scan.yml`、`pre-commit.yml`、`doc.yml`、`sanity.yml`、`type-coverage-check.yml`，以及文档评审机器人 `doc-review.yml` | `ubuntu-latest` | 各不相同 | `doc.yml:66` 和 `sanity.yml:69` 各设 5 分钟，其余没有设置 | 标题不符时失败 |

证据：

- 触发、分支和路径过滤：`.github/workflows/e2e_ppo_trainer_megatron_vllm.yml:34-61`。这个文件在 push 上有 8 条路径规则，在 PR 上有 20 条。第 37 到 38 行的注释写明，push 上只写排除规则，为的是覆盖更全。
- 不带 push 路径过滤的 7 个测试工作流：`e2e_sft_llm.yml`、`e2e_sft_vlm.yml`、`model.yml`、`vllm.yml`、`reward_model_vllm.yml`、`reward_model_sglang.yml`、`cpu_unit_tests.yml`，窗口内各运行 158 次。带路径过滤的 12 个见 4.1 节的表。
- 并发：上述文件第 91 到 93 行，`group: ${{ github.workflow }}-${{ github.ref }}`，`cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}`。33 个工作流文件使用了同样的写法。
- 运行器：`.github/workflows/README.md:3-8` 说明有两种运行器，固定运行器和 vemlp 弹性机，后者每个工作流要配 `setup` 和 `cleanup` 两个作业。18 个工作流文件使用了 `volcengine/vemlp-github-runner`。一次合入后运行（[51063600275](https://github.com/verl-project/verl/actions/runs/51063600275)）的作业记录显示，`setup` 和 `cleanup` 在 `ubuntu-latest` 上，3 个测试作业在两台按次创建的机器上（`verl_ci_554a_…`、`verl_ci_2da5_…`，标签 `uv_cu130_dev5`），每个作业耗时 19 到 26 分钟。
- 作业门槛：作业级条件 `if: github.repository_owner == 'verl-project'` 在 47 个工作流文件里共出现 89 处，外部 fork 的 PR 上这些作业不会运行。
- `continue-on-error`：GPU 测试工作流里没有设置。只有 `precision-test-npu.yml:18`（作业级）及该文件第 41、50 行的两个步骤、`coverage-collection-npu.yml:161` 的一个步骤和 `doc-review.yml` 第 136、194 行的两个步骤有。

### 2.2 失败后有没有跟进机制

都没有。检索范围是 `.github/workflows/` 下的 62 个文件，文档类检索范围是整个仓库：

- 没有发通知的步骤。检索 `slack`、`lark`、`feishu`、`notify`、`webhook`、`dingtalk`、`issues.create`，零命中。检索 `mail` 命中 4 行，都是 git 提交身份里的 `user.email`。
- `failure()` 条件只在 `e2e_ascend.yml:156` 和 `e2e_ascend.yml:240` 出现，用途是在昇腾测试失败时保留 HCCL 诊断日志。其余 `if: always()` 都是清理作业。
- `doc-review.yml` 使用了 `actions/github-script`，用途是文档评审机器人，与测试失败无关。
- GPU 的测试脚本和工作流里没有自动重试。检索 `retry`、`retries`、`max_attempts`，命中的是 NPU nightly 里下载基线文件的 `curl --retry 3`（例如 `nightly_ascend.yml:99-100`）和一处提示文字。唯一的自动重跑在 TPU 测试里：抢占后在新集群上重跑一次（`tests/special_tpu/README.md:40`）。
- 文档里没有关于 CI 失败处理或不稳定测试的约定。`tests/README.md` 只说明了目录和工作流的布局。`CONTRIBUTING.md:119` 只要求“在 CI 工作流里增加或更新测试，或者说明为什么不适用”。检索 `flaky`、`unstable test`、`quarantine`，零命中；检索 `re-run` 和 `rerun` 命中 5 处，都与此无关。
- 合入时不要求检查通过。main 的规则集 `protect-main` 只有禁止删除和禁止非快进两条（见 `notes/merge-governance.md` 第 22 行）。在有检查数据的 1,068 个 PR 里，GPU 专属的 PR 有 62.2% 是带着失败的检查合入的（同文件第 242 行）。

### 2.3 PR 阶段的运行结论

下表是 15 个 GPU 工作流在 `pull_request` 事件上的结论分布。每个工作流取最近 1,000 条运行（接口单次查询的上限），多数只覆盖 2026-12-03 到 12-22；`e2e_sft_llm.yml` 为 800 条，覆盖 12-08 到 12-22。

| 工作流 | 总数 | 等待批准 | 成功 | 失败 | 取消 | 已执行运行中的成功率 |
| --- | --- | --- | --- | --- | --- | --- |
| `e2e_ppo_trainer.yml`（只有 lint 作业） | 1,000 | 673 | 163 | 162 | 1 | 50.2% |
| `e2e_ppo_trainer_megatron_sglang.yml` | 1,000 | 661 | 117 | 174 | 47 | 40.2% |
| `e2e_ppo_trainer_megatron_sglang_2.yml` | 1,000 | 664 | 128 | 166 | 41 | 43.5% |
| `e2e_ppo_trainer_megatron_vllm.yml` | 1,000 | 665 | 110 | 176 | 48 | 38.5% |
| `e2e_ppo_trainer_megatron_vllm_2.yml` | 1,000 | 659 | 115 | 174 | 51 | 39.8% |
| `e2e_ppo_trainer_torchtitan_vllm.yml` | 303 | 199 | 60 | 30 | 13 | 66.7% |
| `e2e_ppo_trainer_veomni_vllm.yml` | 1,000 | 672 | 131 | 161 | 35 | 44.9% |
| `e2e_sft_llm.yml` | 800 | 536 | 101 | 125 | 38 | 44.7% |
| `e2e_sft_vlm.yml` | 1,000 | 670 | 125 | 168 | 36 | 42.7% |
| `e2e_v1_separate_async.yml` | 1,000 | 672 | 118 | 161 | 48 | 42.3% |
| `e2e_v1_separate_async_opd.yml` | 1,000 | 637 | 156 | 166 | 40 | 48.4% |
| `gpu_unit_tests.yml` | 1,000 | 651 | 126 | 166 | 56 | 43.2% |
| `model.yml` | 1,000 | 672 | 119 | 161 | 47 | 42.5% |
| `sgl.yml` | 1,000 | 673 | 85 | 183 | 58 | 31.7% |
| `vllm.yml` | 1,000 | 666 | 86 | 195 | 52 | 30.6% |

- 约 64% 到 67% 的 PR 运行处于“等待批准”状态（结论为 `action_required`），即还没有获准执行。另有极少量结论为 `skipped`，表中没有列出。
- 最后一列的分母是成功数加失败数。PR 阶段的失败包含 PR 还在反复修改时产生的失败，不能直接当作质量指标。

### 2.4 发布分支上没有测试

- 测试类工作流的分支过滤是 `main` 和 `v0.*`。全部 62 个工作流文件里检索 `release/`，零命中。
- 接口返回的发布分支运行记录与此一致：`release/v0.8.0` 上共 157 次运行，全部是 `check-pr-title`、`secrets_scan`、`pre-commit`、类型覆盖检查的 PR 运行和 `dynamic` 事件；`release/v0.9.1` 上 13 次，`release/v0.10.0` 上 7 次，同样没有测试类的运行。
- #7125 和 #7126（2026-07-23 合入，标题为 “tigger npu ci on the release branch”）曾经让 NPU 的两个工作流在发布分支上触发，但 main 上现在没有工作流响应 `release/*` 分支。〔这两个改动后来为何不在 main 上，未能核实〕

## 3. GPU 为什么没有 nightly

### 3.1 已核实的事实

1. **main 上没有 GPU 的定时测试工作流。** 62 个工作流文件中，带 `schedule` 的有 16 个：12 个是 NPU 的，1 个是 TPU 的（`nightly_tpu.yml`，#8617 于 2026-12-21 加入），3 个与硬件无关（`pre-commit.yml`、`precommit-autofix.yml`、`scorecard.yml`）。
2. **被删除的工作流里也没有。** 提交历史里共删除了 41 个工作流文件，删除前的最后一个版本带 `schedule` 的只有 3 个：`docker-validate-ascend.yml`（每周验证，#4146 于 2025-11-17 删除）、`nightly_ascend_multinode.yml`（#9172 于 2026-12-14 删除，同次提交把多机 nightly 的公共部分抽成了脚本）和只做检查的 `pre-commit-full.yml`。
3. **提交说明里提到 nightly 的 72 个提交，没有一个是新增 GPU 定时测试的。** 标题含 Ascend、NPU 或 CANN 的有 51 个。其余 21 个里，约 6 个仍是 NPU 的 nightly 测试（如 #9155、#8519、#7949、#8165、#7852、#8161），2 个与 TPU 有关，3 个是关于 vLLM nightly 版本的镜像和文档（#3937、#432、#282），其余 10 个是说明里顺带提到 nightly 的普通改动。
4. **issue #171 “Add nightly ci to ensure accuracy”** 由 vermouth1992 在 2025-01-30 提出，2025-03-06 关闭为 completed。issue 没有正文，没有评论。〔以 completed 关闭的原因，未能核实〕
5. **#1032（2025-04-15 合入）的标题是 “improve CI speed to 1-2min per test”。** 它之后，GPU 端到端测试一直是小负载的形态。当前脚本的默认值是关闭验证、测试和保存：`tests/special_e2e/ppo_trainer/run_function_reward.sh:47`（`VAL_BEFORE_TRAIN` 默认 `False`）、第 48 行（`TEST_FREQ` 默认 `-1`）、第 51 行（`SAVE_FREQ` 默认 `-1`）。
6. **nightly 在上游被当作昇腾的专项事项。** `nightly_ascend.yml` 由 #5225 在 2026-03-09 加入。同一天创建的 issue [#5526](https://github.com/verl-project/verl/issues/5526)（“[roadmap][ascend] verl on ascend 2026Q2 roadmap”）把 “nightly/weekly CI” 列为其中一项，并已勾选完成。
7. **合入后的测试是连续进行的。** 窗口内 main 有 158 次推送。不带 push 路径过滤的工作流每次推送都运行；带路径过滤的工作流多数运行了 99 次，占推送数的 63%。

### 3.2 推断

GPU 侧采取的是“测试足够小，每次 PR 和每次合入都跑”的方式，用连续的合入后运行代替每日一次的完整回归。维护者没有留下关于“GPU 为什么不做 nightly”的书面说明。

## 4. 看护范围

### 4.1 合入 main 之后实际运行的工作流

窗口内 push 到 main 的运行统计如下。成功率的两种算法分别是“成功数除以总数”和“成功数除以总数减去取消数”。耗时是成功运行从开始到结束的中位数，不含排队时间。转绿时间是从每一次失败到同一工作流下一次成功运行的小时数。

| 工作流 | 运行 | 成功 | 失败 | 取消 | 成功率（含取消） | 成功率（不含取消） | 耗时中位数（分钟） | 连续失败段 | 转绿中位数（小时） | 转绿最大值（小时） |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `e2e_ppo_trainer.yml`（只有 lint 作业） | 99 | 92 | 7 | 0 | 92.9% | 92.9% | 不足 1 | 1 | 7.0 | 7.3 |
| `e2e_ppo_trainer_megatron_vllm.yml` | 99 | 65 | 15 | 19 | 65.7% | 81.2% | 74 | 15 | 9.0 | 73.8 |
| `e2e_ppo_trainer_megatron_vllm_2.yml` | 99 | 72 | 6 | 21 | 72.7% | 92.3% | 81 | 5 | 2.8 | 12.9 |
| `e2e_ppo_trainer_megatron_sglang.yml` | 99 | 58 | 20 | 21 | 58.6% | 74.4% | 51 | 16 | 4.2 | 34.2 |
| `e2e_ppo_trainer_megatron_sglang_2.yml` | 99 | 62 | 19 | 18 | 62.6% | 76.5% | 47 | 10 | 22.9 | 97.3 |
| `e2e_ppo_trainer_megatron_vllm_rocm.yml`（AMD） | 99 | 73 | 2 | 24 | 73.7% | 97.3% | 63 | 2 | 8.8 | 16.7 |
| `e2e_ppo_trainer_veomni_vllm.yml` | 99 | 78 | 7 | 14 | 78.8% | 91.8% | 35 | 6 | 3.2 | 73.8 |
| `e2e_ppo_trainer_torchtitan_vllm.yml` | 10 | 10 | 0 | 0 | 100% | 100% | 47 | 0 | 不适用 | 不适用 |
| `e2e_sft_llm.yml` | 158 | 119 | 9 | 30 | 75.3% | 93.0% | 41 | 9 | 3.9 | 23.2 |
| `e2e_sft_vlm.yml` | 158 | 118 | 9 | 31 | 74.7% | 92.9% | 38 | 8 | 0.7 | 23.2 |
| `e2e_v1_separate_async.yml` | 91 | 70 | 2 | 19 | 76.9% | 97.2% | 67 | 2 | 37.1 | 73.8 |
| `e2e_v1_separate_async_opd.yml` | 75 | 61 | 2 | 12 | 81.3% | 96.8% | 33 | 2 | 56.4 | 78.5 |
| `gpu_unit_tests.yml` | 99 | 69 | 10 | 20 | 69.7% | 87.3% | 70 | 7 | 6.7 | 73.8 |
| `model.yml` | 158 | 102 | 19 | 37 | 64.6% | 84.3% | 54 | 5 | 75.1 | 99.1 |
| `vllm.yml` | 158 | 82 | 34 | 42 | 51.9% | 70.7% | 59 | 20 | 5.2 | 91.5 |
| `sgl.yml` | 99 | 53 | 21 | 25 | 53.5% | 71.6% | 72 | 11 | 31.4 | 92.5 |
| `reward_model_vllm.yml` | 158 | 114 | 8 | 36 | 72.2% | 93.4% | 45 | 8 | 1.9 | 23.2 |
| `reward_model_sglang.yml` | 158 | 121 | 10 | 27 | 76.6% | 92.4% | 32 | 10 | 2.3 | 23.2 |
| `cpu_unit_tests.yml` | 158 | 112 | 16 | 30 | 70.9% | 87.5% | 31 | 4 | 62.2 | 91.1 |
| `e2e_ppo_grpo_trainer_trtllm.yml` | 0 | 0 | 0 | 0 | 不适用 | 不适用 | 不适用 | 不适用 | 不适用 | 不适用 |

另有几项与测试无关的检查：`pre-commit.yml` 158 次中成功 145 次，`sanity.yml` 成功 156 次，`doc.yml` 成功 156 次，`secrets_scan.yml` 158 次全部成功。`scorecard.yml` 在 push 上 158 次全部失败，它是 OpenSSF 的评分检查，与测试无关。

汇总：

| 范围 | 运行 | 成功 | 失败 | 取消 | 成功率（含取消） | 成功率（不含取消） | 转绿中位数（小时） | 转绿九成分位（小时） | 转绿最大值（小时） |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 11 个 CUDA 端到端工作流（含只有 lint 作业的 `e2e_ppo_trainer.yml`） | 1,086 | 805 | 96 | 185 | 74.1% | 89.3% | 6.5 | 73.8 | 97.3 |
| 单测、模型和 rollout 的 4 个工作流（`gpu_unit_tests`、`model`、`vllm`、`sgl`） | 514 | 306 | 84 | 124 | 59.5% | 78.5% | 14.9 | 91.0 | 99.1 |
| 18 个 GPU 及通用测试工作流合计（含 AMD、两个奖励模型工作流和 CPU 单测，不含只有 lint 作业的那个） | 2,074 | 1,439 | 209 | 426 | 69.4% | 87.3% | 8.0 | 86.5 | 99.1 |

需要更正的一点：`e2e_ppo_trainer.yml` 现在只有一个作业 `pre_commit_for_ppo`（第 56 行起），内容是 ruff 和 pre-commit 检查，不是端到端测试。所以合入后实际运行的 CUDA 端到端工作流是 10 个。

### 4.2 这些工作流覆盖了什么

依据各工作流里的步骤名称：

- **训练后端**：FSDP（含 DDP 加 FSDP、FSDP2）、Megatron（三维并行、Megatron-Bridge）、VeOmni、TorchTitan。
- **推理引擎**：vLLM、SGLang。TRT-LLM 的工作流在窗口内没有被 push 触发。
- **算法与任务**：PPO、GRPO、LoRA 及其合并与恢复、多模态的 GRPO 和 PPO、SFT（含序列并行、LoRA、断点恢复）、V1 separate async、多教师 OPD、生成式和判别式奖励模型、agent reward loop。
- **功能点**：MoE 专家并行加融合算子、FP8 rollout、异步训练加断点恢复、profiling、TileLang 覆盖、rollout 的 agent loop 和 checkpoint engine。
- **模型**：使用真实权重的是 DeepSeek-coder-1.3B、Qwen3-0.6B、Qwen2.5-0.5B、Qwen3.5-2B、Qwen3-VL-2B 等 2B 以下的模型。Qwen3-30B-A3B 只以 `USE_DUMMY_MODEL=True` 的方式出现，例如 `e2e_ppo_trainer_megatron_vllm_2.yml:151-154`。
- **单测**：`gpu_unit_tests.yml` 扫描 59 个测试文件，`cpu_unit_tests.yml` 扫描 176 个 CPU 测试文件。

### 4.3 合入后没有被验证的内容

- **NPU**：14 个 NPU 测试工作流只有 `workflow_call`，没有 `push` 触发。
- **发布分支**：没有任何测试类检查，见 2.4 节。
- **TRT-LLM**：窗口内没有在 push 上运行。
- **指标**：没有任何吞吐、耗时、内存或精度断言。`tests/special_e2e/check_results.py` 存在，但仓库里没有调用它的地方。端到端脚本默认关闭验证，通过标准只是进程正常退出。
- **多机、大模型的真实权重、分布式 checkpoint**：GPU 的合入后测试都是单机 8 卡。端到端脚本默认关闭分布式 checkpoint（`tests/special_e2e/run_ppo_trainer_megatron.sh:137`），整个仓库里没有 `USE_DIST_CKPT=True` 的用法。

### 4.4 与 NPU 的对照

| 项目 | GPU | 昇腾 NPU |
| --- | --- | --- |
| 合入后的触发 | `push` 到 main。7 个测试工作流每次推送都运行，12 个按路径过滤 | 没有 `push` 触发 |
| 出结果的时效 | 成功运行耗时中位数 31 到 81 分钟，不含排队 | 每日 3 次 nightly（17、18、19 点 UTC），加每日 1 次覆盖率采集（15 点 UTC），最长约一天 |
| 每日完整回归 | 没有 | 有。`nightly_ascend.yml` 有 12 个任务，`coverage-collection-npu.yml` 每天调用 14 个测试工作流 |
| 指标断言 | 没有 | `nightly_ascend.yml` 的 12 个任务里有 5 个做基线检查，多机 nightly 也有 |
| 多机验证 | 没有 | 2 个多机 nightly |
| 窗口内的成功率 | 端到端 11 个工作流 74.1%（不含取消 89.3%）；单测、模型和 rollout 4 个工作流 59.5%（不含取消 78.5%） | `nightly_ascend.yml` 21.1%；`coverage-collection-npu.yml` 63.2% |
| 转绿时间 | 从失败到下一次成功，中位数 8.0 小时，最大 99.1 小时 | `nightly_ascend.yml` 中位数 50.0 小时，最大 314.0 小时 |
| 运行被取消 | 430 次，占 20.5% | `nightly_ascend.yml` 90 次中取消 3 次 |
| 失败后的跟进 | 没有自动通知。靠下一次推送触发的运行覆盖 | 没有自动通知。靠定时重跑 |

### 4.5 NPU 定时任务在同一窗口的成功率

| 工作流 | 运行 | 成功 | 失败 | 取消 | 成功率 |
| --- | --- | --- | --- | --- | --- |
| `nightly_ascend.yml` | 90 | 19 | 68 | 3 | 21.1% |
| `nightly_ascend_glm52_top16_experts_multinode.yml` | 9 | 0 | 9 | 0 | 0% |
| `nightly_kimi_k3_multinode.yml`（12-22 起有定时运行） | 1 | 1 | 0 | 0 | 100% |
| `coverage-collection-npu.yml`（窗口内首次运行在 12-04） | 19 | 12 | 7 | 0 | 63.2% |
| `docker-build-ascend-a2.yml` | 30 | 22 | 8 | 0 | 73.3% |
| `docker-build-ascend-a3.yml` | 30 | 19 | 11 | 0 | 63.3% |
| `docker-build-ascend-a5.yml` | 30 | 23 | 7 | 0 | 76.7% |
| `docker-build-ascend-sglang-a2.yml` | 30 | 7 | 23 | 0 | 23.3% |
| `docker-build-ascend-sglang-a3.yml` | 30 | 7 | 23 | 0 | 23.3% |
| `docker-build-ascend-sglang-a5.yml`（12-13 起） | 10 | 10 | 0 | 0 | 100% |
| `schedule_doc_translate_ascend.yaml` | 4 | 2 | 2 | 0 | 50.0% |
| `torchaudio_ascend.yml` | 1 | 0 | 1 | 0 | 0% |
| `nightly_tpu.yml`（参照，12-22 首次运行） | 1 | 1 | 0 | 0 | 100% |

- `nightly_ascend.yml` 按时段：17 点 UTC 的 30 次中成功 1 次，18 点的 30 次中成功 6 次，19 点的 30 次中成功 12 次。3 次取消都发生在 11-23。
- 按天看，12-01 到 12-13 连续 13 天三个时段全部失败；12-14 到 12-21 每天都是部分成功；12-22 三次全部成功。
- `docker-build-ascend-a2`、`a3`、`a5` 三个镜像构建工作流从 12-16 到 12-22 连续 7 天失败。`sglang-a2` 和 `sglang-a3` 各失败 23 次，但窗口内最后一次是成功的。
- 失败原因不在本次调研范围内，由另一份分析给出。

## 5. 转绿情况与被取消的运行

### 5.1 失败之后多久转绿

对 18 个 GPU 及通用测试工作流，窗口内共有 209 次失败运行，分成 140 段连续失败。只有失败的运行和被取消的运行算在同一段里。

- 209 次失败之后都有下一次非取消的运行。下一次运行直接转绿的有 140 次，占 67%；下一次运行仍然失败的有 69 次，占 33%。
- 从失败到下一次非取消的运行，中位间隔是 3.1 小时，九成分位是 23.2 小时，最大 78.5 小时。
- 从失败到下一次成功，中位数是 8.0 小时，九成分位是 86.5 小时，最大 99.1 小时。
- 超过 48 小时才转绿的失败有 55 次，其中 46 次在转绿之前同一工作流还有别的失败，只有 9 次没有。也就是说，长时间红灯主要是连续失败，并且跨过了周末。
- 最长的三段：
  - `model.yml` 从 11-26 01:48 UTC 的一次失败到 11-30 04:53 的成功，间隔 99.1 小时，期间又有 14 次失败。
  - `sgl.yml` 从 12-17 06:31 到 12-21 03:02，间隔 92.5 小时。
  - `vllm.yml` 从 12-17 06:31 到 12-21 02:01，间隔 91.5 小时，期间又有 6 次失败。
- 失败最多的一天是 11-26（38 次）和 11-27（23 次）。提交 f4fb2b63 在 11-27 让 13 个工作流各失败了一次。
- 一次典型的破坏与恢复：11-26 `vllm.yml` 从 06:43 到 11:18 失败 4 次，14:22 的运行转绿，对应合入的是 #8841（“fix: use spawn for Ascend sampling tests”），红灯约 7.6 小时。

转绿依赖有人推送修复，仓库里没有失败会主动通知到人的机制。

### 5.2 被取消的运行

- 窗口内 28 个带 `push` 触发的工作流在 main 上共有 2,969 次运行，其中 430 次被取消，占 14.5%。GPU 及通用测试工作流中取消占 20.5%。
- 按创建日期，取消最多的是 12-14（161 次）、12-21（57 次）、12-09（38 次）、12-01（30 次）、12-22（28 次）。
- 430 次取消中，有 419 次的取消时刻与同一工作流下一次运行的创建时刻相差不超过 120 秒，差值的中位数是负 1 秒。也就是说，新运行一创建，旧的运行就被取消。
- 抽样 30 个被取消的运行（覆盖 17 个工作流、10 天），查询到 29 个的作业记录：28 个没有任何作业，1 个有 3 个作业。被取消的运行在任何作业开始之前就已经结束。
- 12-14 的集中取消与合入密集同时出现。以 `vllm.yml` 为例，02:12 到 05:28 之间有 14 次运行：1 次失败，3 次成功，其余 9 次被取消。

原因〔时序已核实，机制为推断〕：这些工作流的并发组是“工作流名加分支”，main 上 `cancel-in-progress` 为假。按 GitHub Actions 并发组的行为，同一组里最多只有一个正在运行和一个排队中的运行，新来的运行会取消排队中的那个。后果是合入密集时，中间的提交得不到合入后验证，只有最新的排队提交会在当前运行结束后被执行。

其余 11 次取消的时刻与下一次运行的创建时刻不吻合，原因〔未能核实〕。

## 6. 未能核实的事项

- issue #171 为什么以 completed 关闭。它没有正文和评论。维护者是否在别处讨论过 GPU 的 nightly，也没有找到记录。
- #7125 和 #7126 让 NPU 的 CI 在发布分支上触发，但 main 上现在没有工作流响应 `release/*` 分支。中间的变化没有追查。
- PR 运行中约 64% 到 67% 处于“等待批准”状态。这是仓库的运行审批设置，具体规则（针对首次贡献者还是所有外部贡献者）从接口读不到。
- 其余 11 次取消的原因。
- 合入后运行的失败原因。本次只统计了结论，没有取失败运行的日志。
- PR 事件的运行数据每个工作流只取到最近 1,000 条，覆盖的是 12-03 到 12-22，不是完整的一个月。

## 7. 数据与脚本

- 运行记录：`data/guardianship-gpu/push_main/`、`data/guardianship-gpu/pr/`、`data/guardianship-gpu/npu_sched/`，每个工作流一个 JSON 文件。
- 统计结果：`data/guardianship-gpu/push_main_stats.json`、`pr_stats.json`、`npu_sched_stats.json`、`cancelled_push_main.json`。
- 脚本：`scripts/guardianship-gpu/` 下的 `parse_workflows.py`（解析工作流文件）、`inspect_jobs.py`（列出工作流的作业）、`stats.py`（按工作流统计）、`after_failure.py`（失败后的下一次运行）、`long_red.py`（最长的失败到转绿间隔）、`cancelled.py`（取消运行分析）、`failures.py`（失败时间线）、`timeline.py`（单工作流单日时间线）、`verify_extra.py`（汇总核对）。
- REST 调用约 255 次，没有使用 GraphQL，没有下载日志。
