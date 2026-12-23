# verl 上游主仓 PR 流水线：GPU 与昇腾 NPU 对比

> 对应报告：主报告 [3.4 PR 流水线](../verl-npu-gpu-gap-report.md#34-pr-流水线)

- 基线：`verl-project/verl` 的 main 分支，HEAD `45a81b6e`（2026-12-22）。release 对照使用 `v0.10.0`（2026-12-03）和 `v0.9.1`（2026-09-20）。
- 范围：`.github/workflows/`、`.github/scripts/`、`scripts/ci/coverage/`。定时任务对比和 nightly 运行历史不在本文范围。
- 证据标注：**[已核实]** 有文件行号或 API 数据支撑；**[推断]** 是基于数据的判断；**[未核实]** 本次没有查清。
- 路径都相对仓库根目录。PR 链接格式为 `https://github.com/verl-project/verl/pull/<编号>`。

## 目录

- [1. 结论摘要](#1-结论摘要)
- [2. 触发与路由机制](#2-触发与路由机制)
  - [2.1 GPU 侧](#21-gpu-侧)
  - [2.2 NPU 侧（main 分支）](#22-npu-侧main-分支)
  - [2.3 与 release 的差异](#23-与-release-的差异)
  - [2.4 verl_ascend_ci_coverage.pth 钩子的作用](#24-verl_ascend_ci_coveragepth-钩子的作用)
- [3. 工作流建档表](#3-工作流建档表)
- [4. 成对工作流对照](#4-成对工作流对照)
  - [4.1 总表](#41-总表)
  - [4.2 逐对差异的行号证据](#42-逐对差异的行号证据)
- [5. 三张清单](#5-三张清单)
  - [5.1 有 PR 触发但没有 NPU 对应版本的 GPU 工作流](#51-有-pr-触发但没有-npu-对应版本的-gpu-工作流)
  - [5.2 只在 NPU 上存在的工作流](#52-只在-npu-上存在的工作流)
  - [5.3 两侧触发条件不对称的情况](#53-两侧触发条件不对称的情况)
- [6. 硬件与运行环境](#6-硬件与运行环境)
- [7. 对所有 PR 生效的检查](#7-对所有-pr-生效的检查)
- [8. 历史](#8-历史)
- [9. 运行历史抽样](#9-运行历史抽样)
  - [9.1 运行是否需要批准](#91-运行是否需要批准)
  - [9.2 已合入 PR 在最终提交上的单测结果](#92-已合入-pr-在最终提交上的单测结果)
  - [9.3 覆盖率采集](#93-覆盖率采集)
- [10. 差距清单](#10-差距清单)
- [11. NPU 领先或两侧对等的方面](#11-npu-领先或两侧对等的方面)
- [12. 未能核实的事项](#12-未能核实的事项)

## 1. 结论摘要

1. 两侧的触发方式不同。GPU 的每个测试工作流各自响应 PR 和 push，路径过滤写在工作流里。NPU 的 14 个测试工作流只可被调用，统一由 `precision-test-npu.yml` 在 PR 上路由，并且合入后不会在 push 上重跑。
2. 13 对成对工作流里，NPU 侧普遍是 GPU 步骤的子集，另有 4 个 GPU 的 PR 测试工作流没有 NPU 对应版本。GPU 有而 NPU 没有的测试集中在 FP8 rollout、Megatron-Bridge 相关步骤、LoRA 端到端训练、断点恢复，以及几项 vLLM 和 SGLang 的专项测试。
3. NPU 测试只跑在 Atlas A3 的自托管机器上。A2 和 A5 只有镜像构建，没有任何测试。
4. NPU 的被测环境是浮动标签的镜像加工作流内零散的版本固定，GPU 的被测环境由提交进仓库的 `uv.lock` 固定。
5. NPU 一侧也有 GPU 没有的能力：基于覆盖率的测试选择、仓库内的镜像构建流水线、更多卡数和更大模型的用例、MindSpeed 和 FSDP-Turbo 等特有后端。
6. 近期抽样显示，已合入 PR 在最终提交上的 NPU 单测大多没有成功结论，其中多数失败运行结束在合入的那一刻，推断是合入时测试还没有跑完。样本量小，只能作为线索。

## 2. 触发与路由机制

### 2.1 GPU 侧

- 每个测试工作流自带 `pull_request` 和 `push` 两种触发，目标分支是 `main` 和 `v0.*`，路径过滤写在各自文件里。例如 `gpu_unit_tests.yml:37-73`、`vllm.yml:41-84`。
- 运行在火山引擎 vemlp 弹性 GPU 机上，默认标签 `L20x8`，即 8 卡 L20。镜像为 `verl-ci-cn-beijing.cr.volces.com/verlai/verl:uv.cu130.dev5`（`gpu_unit_tests.yml:85`）。
- 被测环境由 `uv run --frozen --all-packages --extra ...` 从仓库里的 `uv.lock` 同步得到（`gpu_unit_tests.yml:117`）。依赖锁的变更会触发测试，文件注释写明“锁文件就是被测环境”（`gpu_unit_tests.yml:44-48,69-73`）。
- 测试作业都有 `if: github.repository_owner == 'verl-project'`（`gpu_unit_tests.yml:90,105`），在 fork 内不运行。
- 并发组为“工作流名加分支”，非 main 分支上新的运行会取消旧运行（`gpu_unit_tests.yml:76-78`）。

### 2.2 NPU 侧（main 分支）

- 14 个测试工作流只声明 `workflow_call`，自身不响应 PR。例如 `npu_unit_tests.yml:35-43`、`vllm_ascend.yml:36`。
- PR 入口是 `precision-test-npu.yml`。它对所有目标为 `main`、`v0.*` 的 PR 触发，不带路径过滤（第 2-4 行）。并发组按 PR 编号区分，新的推送会取消旧运行（第 9-11 行）。
- 路由结果由两路取并集（`scripts/ci/coverage/route_pr.py:41-56`）：
  1. 路径规则。规则在 `scripts/ci/coverage/pr_paths.json`，对 `git diff BASE...HEAD` 得到的变更文件按顺序匹配，支持 `!` 开头的排除规则（`route_pr.py:25-38,52-56`）。
  2. 覆盖率推荐。`coverage_recommendation` 作业（`precision-test-npu.yml:14-68`）从最近 14 天的基线里取一份“工作流到它执行过的代码”的映射，用第三方动作 `lb-actions/precision-test@v1.1.1` 推荐应该运行的工作流。这个作业整体 `continue-on-error: true`（第 18 行），推荐失败或没有基线时退化为只用路径规则（`scripts/ci/coverage/README.md:66-68`）。
- `recommend` 作业运行 `route_pr.py` 并输出工作流列表（`precision-test-npu.yml:70-90`）。14 个调用作业各自用 `contains(...)` 判断是否执行（第 92-160 行）。两路结果都为空时，所有调用都被跳过（README 第 68 行）。
- 运行在自托管 A3 机器上，标签形如 `linux-aarch64-a3-*`。容器镜像为华为云 SWR 上的 `verl:latest-vllm-a3-ubuntu` 或 `verl:latest-sglang-a3-ubuntu`，都是浮动标签。
- 作业使用镜像自带的 Python，再用 `pip install --no-deps -e .[test]` 安装被测代码（`npu_unit_tests.yml:84-85,107-113`）。
- 没有 `push` 触发。合入 `main` 或 `v0.*` 之后，NPU 测试不会重跑。GPU 的测试工作流在 push 上会重跑。

### 2.3 与 release 的差异

- `v0.9.1` 和 `v0.10.0` 里，Ascend 工作流由 `pull_request` 直接触发，路径过滤写在各自文件里。`v0.9.1` 还带 `push` 触发，`v0.10.0` 已经去掉。核对方式：`git show v0.9.1:.github/workflows/vllm_ascend.yml` 和 `git show v0.10.0:.github/workflows/npu_unit_tests.yml`。
- main 分支从 #8947（2026-12-04）起改为集中路由。所以最新 release 和 main 的 PR 路由方式不同。

### 2.4 `verl_ascend_ci_coverage.pth` 钩子的作用

- `collect.py:30` 定义了钩子文件名。`collect.py:111-115` 在初始化时把它写进被测解释器的 site-packages，内容是一行代码：当环境变量 `COVERAGE_PROCESS_START` 存在时执行 `startup.py`。
- `startup.py:15-38` 在每个 Python 子进程启动时开启 coverage.py，并记录一份进程启动和退出的凭据。这样 Ray worker 等子进程执行的代码也能被统计。
- 钩子只在覆盖率采集模式下安装，由 `scripts/ci/coverage/init.sh` 触发。普通 PR 运行时 `collect.py run` 直接用 `sh -e` 或 bash 执行原有命令，不导入 coverage（`collect.py:132-135`）。
- GPU 一侧没有覆盖率采集，也没有基于覆盖率的推荐。GPU 只使用工作流自带的静态路径过滤。

## 3. 工作流建档表

目录下有 61 个工作流文件，另有一个 `README.md`。超时一栏中“60/150”表示普通模式 60 分钟、覆盖率模式 150 分钟。

| 文件 | 触发方式 | 运行环境 | 作业数 | 超时（分钟） | continue-on-error | 有仓库属主门槛 |
|---|---|---|---|---|---|---|
| check-pr-title.yml | pull_request | GitHub 托管 | 1 | 未设置 | 无 | 否 |
| coverage-collection-npu.yml | 手动, 定时 | GitHub 托管加 14 个调用 | 16 | 30 | 无 | 是 |
| cpu_unit_tests.yml | push, pull_request（路径 6 条） | GitHub 托管, vemlp GPU | 3 | 20 | 无 | 是 |
| doc-review.yml | pull_request_target, issue_comment | GitHub 托管 | 1 | 35 | 无 | 否 |
| doc.yml | push, pull_request（路径 4 条） | GitHub 托管 | 1 | 5 | 无 | 否 |
| docker-build-ascend-a2.yml | 手动, push（路径 3 条）, 定时 | GitHub 托管 | 4 | 未设置 | 无 | 是 |
| docker-build-ascend-a3.yml | 手动, push（路径 3 条）, 定时 | GitHub 托管 | 4 | 未设置 | 无 | 是 |
| docker-build-ascend-a5.yml | 手动, push（路径 3 条）, 定时 | GitHub 托管 | 4 | 未设置 | 无 | 是 |
| docker-build-ascend-sglang-a2.yml | 手动, push（路径 2 条）, 定时 | GitHub 托管 | 2 | 未设置 | 无 | 是 |
| docker-build-ascend-sglang-a3.yml | 手动, push（路径 2 条）, 定时 | GitHub 托管 | 2 | 未设置 | 无 | 是 |
| docker-build-ascend-sglang-a5.yml | 手动, push（路径 2 条）, 定时 | GitHub 托管 | 2 | 未设置 | 无 | 是 |
| docker-build-tpu.yml | 手动 | GitHub 托管, TPU | 2 | 150 | 无 | 否 |
| e2e_ascend.yml | 仅可调用 | 自托管 A3 | 2 | 120/270, 160/350 | 无 | 是 |
| e2e_ppo_grpo_trainer_trtllm.yml | push, pull_request | GitHub 托管, vemlp GPU | 5 | 30 | 无 | 是 |
| e2e_ppo_trainer.yml | push, pull_request | GitHub 托管 | 1 | 未设置 | 无 | 否 |
| e2e_ppo_trainer_megatron_sglang.yml | push, pull_request | GitHub 托管, vemlp GPU | 4 | 60 | 无 | 是 |
| e2e_ppo_trainer_megatron_sglang_2.yml | push, pull_request | GitHub 托管, vemlp GPU | 4 | 40, 60 | 无 | 是 |
| e2e_ppo_trainer_megatron_sglang_2_ascend.yml | 仅可调用 | 自托管 A3 | 1 | 90/210 | 无 | 是 |
| e2e_ppo_trainer_megatron_sglang_ascend.yml | 仅可调用 | 自托管 A3 | 2 | 90/210 | 无 | 是 |
| e2e_ppo_trainer_megatron_vllm.yml | push, pull_request | GitHub 托管, vemlp GPU | 4 | 60 | 无 | 是 |
| e2e_ppo_trainer_megatron_vllm_2.yml | push, pull_request | GitHub 托管, vemlp GPU | 5 | 40, 60 | 无 | 是 |
| e2e_ppo_trainer_megatron_vllm_2_ascend.yml | 仅可调用 | 自托管 A3 | 2 | 60/150, 90/210 | 无 | 是 |
| e2e_ppo_trainer_megatron_vllm_ascend.yml | 仅可调用 | 自托管 A3 | 1 | 120/270 | 无 | 是 |
| e2e_ppo_trainer_megatron_vllm_rocm.yml | push, pull_request | 自托管 ROCm | 3 | 60 | 无 | 是 |
| e2e_ppo_trainer_torchtitan_vllm.yml | push, pull_request | GitHub 托管, vemlp GPU | 3 | 60 | 无 | 是 |
| e2e_ppo_trainer_veomni_vllm.yml | push, pull_request | GitHub 托管, vemlp GPU | 3 | 60 | 无 | 是 |
| e2e_ppo_trainer_veomni_vllm_ascend.yml | 仅可调用 | 自托管 A3 | 1 | 60/150 | 无 | 是 |
| e2e_sft_llm.yml | push, pull_request | GitHub 托管, vemlp GPU | 3 | 45 | 无 | 是 |
| e2e_sft_llm_ascend.yml | 仅可调用 | 自托管 A3 | 1 | 90/210 | 无 | 是 |
| e2e_sft_llm_tpu.yml | push, pull_request, 手动 | GitHub 托管 | 2 | 240 | 无 | 否 |
| e2e_sft_vlm.yml | push, pull_request | GitHub 托管, vemlp GPU | 3 | 45 | 无 | 是 |
| e2e_v1_separate_async.yml | 手动, push, pull_request | GitHub 托管, vemlp GPU | 4 | 60 | 无 | 是 |
| e2e_v1_separate_async_ascend.yml | 手动, 仅可调用 | 自托管 A3 | 2 | 60/150 | 无 | 是 |
| e2e_v1_separate_async_opd.yml | 手动, push, pull_request | GitHub 托管, vemlp GPU | 3 | 30 | 无 | 是 |
| e2e_v1_separate_async_tpu.yml | push, pull_request, 手动 | GitHub 托管 | 2 | 240 | 无 | 否 |
| gpu_unit_tests.yml | push, pull_request | GitHub 托管, vemlp GPU | 3 | 60 | 无 | 是 |
| model.yml | push, pull_request | GitHub 托管, vemlp GPU | 5 | 20 | 无 | 是 |
| model_ascend.yml | 仅可调用 | 自托管 A3 | 5 | 60/150 | 无 | 是 |
| nightly_ascend.yml | 仅定时 | 自托管 A3 | 12 | 180 | 无 | 是 |
| nightly_ascend_glm52_top16_experts_multinode.yml | pull_request（路径 7 条）, 定时 | 自托管 A3 | 1 | 300 | 无 | 是 |
| nightly_kimi_k3_multinode.yml | 定时, 手动, pull_request（路径 6 条） | 自托管 A3 | 1 | 360 | 无 | 是 |
| nightly_tpu.yml | 定时, pull_request, 手动 | GitHub 托管 | 3 | 240, 420 | 无 | 否 |
| npu_unit_tests.yml | 仅可调用 | 自托管 A3 | 2 | 60/150 | 无 | 是 |
| pre-commit.yml | 定时, pull_request, push, 手动 | GitHub 托管 | 1 | 未设置 | 无 | 否 |
| precision-test-npu.yml | pull_request | GitHub 托管加 14 个调用 | 16 | 10, 20 | 作业级 1 个 | 是 |
| precommit-autofix.yml | 定时, 手动 | GitHub 托管 | 1 | 未设置 | 无 | 是 |
| reward_model_sglang.yml | push, pull_request | GitHub 托管, vemlp GPU | 3 | 30 | 无 | 是 |
| reward_model_sglang_ascend.yml | 仅可调用 | 自托管 A3 | 1 | 60/150 | 无 | 是 |
| reward_model_vllm.yml | push, pull_request | GitHub 托管, vemlp GPU | 3 | 30 | 无 | 是 |
| reward_model_vllm_ascend.yml | 仅可调用 | 自托管 A3 | 1 | 60/150 | 无 | 是 |
| sanity.yml | push, pull_request | GitHub 托管 | 1 | 5 | 无 | 否 |
| schedule_doc_translate_ascend.yaml | 定时, 手动 | GitHub 托管 | 1 | 未设置 | 无 | 否 |
| scorecard.yml | 分支保护变更, 定时, push | GitHub 托管 | 1 | 未设置 | 无 | 否 |
| secrets_scan.yml | push, pull_request | GitHub 托管 | 1 | 未设置 | 无 | 否 |
| sgl.yml | push, pull_request | GitHub 托管, vemlp GPU | 4 | 35 | 无 | 是 |
| sgl_ascend.yml | 仅可调用 | 自托管 A3 | 1 | 90/210 | 无 | 是 |
| torchaudio_ascend.yml | pull_request（路径 3 条）, 定时, 手动 | GitHub 托管 | 1 | 60 | 无 | 是 |
| tpu_unit_tests.yml | push, pull_request, 手动 | GitHub 托管 | 2 | 180 | 无 | 否 |
| type-coverage-check.yml | pull_request（路径 3 条） | GitHub 托管 | 1 | 未设置 | 无 | 否 |
| vllm.yml | push, pull_request | GitHub 托管, vemlp GPU | 4 | 35 | 无 | 是 |
| vllm_ascend.yml | 仅可调用 | 自托管 A3 | 2 | 60/150 | 无 | 是 |

补充说明：

- GPU 工作流的作业数包含 `setup` 和 `cleanup` 两个调度作业，它们运行在 `ubuntu-latest` 上。`e2e_ppo_trainer.yml` 名字带 e2e，实际只运行 pre-commit 检查。
- `continue-on-error` 在两侧的测试工作流里都没有使用。只有三处例外：`precision-test-npu.yml:18` 的推荐作业、该文件第 41 和 50 行的两个步骤、`coverage-collection-npu.yml:161` 的清理步骤。
- `nightly_kimi_k3_multinode.yml:34` 的门槛是 `github.repository_owner == 'verl-project' || github.repository_owner == 'renjunying2'`，允许一个个人账号的仓库触发。其他工作流没有这种例外。

## 4. 成对工作流对照

### 4.1 总表

“作业”一栏不含 `setup` 和 `cleanup`。超时单位为分钟，格式为“普通模式/覆盖率模式”。

| GPU 工作流（作业数, 卡数, 超时） | NPU 工作流（作业数, 卡数, 超时） | 两侧相同的步骤 | GPU 有而 NPU 没有 | NPU 有而 GPU 没有 |
|---|---|---|---|---|
| `gpu_unit_tests.yml`（1, 8 卡 L20, 60） | `npu_unit_tests.yml`（2, 16 卡和 2 卡, 60/150） | 单测全量扫描；Megatron KL 的张量并行正确性 | `test_special_linear_cross_entropy_tp.py` 的 8 卡运行 | 2 卡专项集合；`test_fsdp2_model_cpu_offload.py` 的 16 卡运行；`tests/checkpoint_engine/test_correctness_on_npu.py`；`test_special_mstx_profile.py` |
| `model.yml`（3, 8 卡, 20） | `model_ascend.yml`（5, 8/2/4/8/2 卡, 60/150） | FSDP 与 FSDP2 的 checkpoint 测试；transformers ulysses 测试；engine 测试 | flash-attn 2.5.8 与最新版的版本对照 | 单卡 `test_transformer.py`；`test_model_forward_fused.py`；2 卡和 4 卡的 `run_all.sh`；2 卡 engine 测试 |
| `vllm.yml`（2, 8 卡, 35） | `vllm_ascend.yml`（2, 16 卡和 2 卡, 60/150） | agent loop；`test_vllm_abort.py`；`test_vllm_topk_support.py`；`test_bucketed_weight_transfer.py`；带 checkpoint engine 的 ServerAdapter | vLLM 的 CPU 单测；`ENABLE_CONTINUOUS_TOKEN` 的 agent loop；`test_vllm_prefix_cache_versioning.py`；`test_vllm_rank_local_bake.py` | 无 |
| `sgl.yml`（2, 8 卡, 35） | `sgl_ascend.yml`（1, 8 卡, 90/210） | agent loop | `test_sglang_score_centering.py`；SGLang 的 ServerAdapter 加 checkpoint engine 测试 | 多模态 agent loop `test_multi_modal.py` |
| `reward_model_vllm.yml`（1, 8 卡, 30） | `reward_model_vllm_ascend.yml`（1, 16 卡, 60/150） | 生成式和判别式奖励模型；两个 agent reward loop 测试 | `run_v1_colocate_async_disrm.sh` 端到端训练 | 无 |
| `reward_model_sglang.yml`（1, 8 卡, 30） | `reward_model_sglang_ascend.yml`（1, 8 卡, 60/150） | 生成式和判别式奖励模型 | 无 | 无 |
| `e2e_ppo_trainer_megatron_vllm.yml`（2, 8 卡, 60） | `e2e_ppo_trainer_megatron_vllm_ascend.yml`（1, 16 卡, 120/270） | 无同名步骤。GPU 用 DeepSeek 1.3B 和 Qwen3-0.6B，NPU 用 Qwen3.5-35B | Megatron-Bridge 预加载与保存；断点恢复；Megatron-Bridge LoRA；学习率调度器；FP8 rollout；Megatron 与 FSDP 混合 | Qwen3.5-35B 的 Megatron GRPO |
| `e2e_ppo_trainer_megatron_vllm_2.yml`（3, 8 卡, 40 和 60） | `e2e_ppo_trainer_megatron_vllm_2_ascend.yml`（2, 16 卡, 90/210 和 60/150） | DDP 加 FSDP；FSDP2；GRPO；checkpoint 合并；VLM 的 GRPO 和 PPO | MoE 专家并行加融合核；FP8 rollout；Megatron-Bridge LoRA；`FSDP_SIZE=8`；FSDP 断点恢复；GRPO LoRA 的三个变体和合并；VLM GRPO LoRA | 无 |
| `e2e_ppo_trainer_megatron_sglang.yml`（2, 8 卡, 60） | `e2e_ppo_trainer_megatron_sglang_ascend.yml`（2, 8 卡, 90/210） | DeepSeek 的三维并行；异步模式加断点恢复；带 profiling 的 GRPO；Qwen3 学习率调度器 | FP8 rollout | 无 |
| `e2e_ppo_trainer_megatron_sglang_2.yml`（2, 8 卡, 40 和 60） | `e2e_ppo_trainer_megatron_sglang_2_ascend.yml`（1, 8 卡, 90/210） | GSM8K 加 sglang 加保存 checkpoint；VLM 的 GRPO | torch 融合核和 triton 融合核两个变体 | 无 |
| `e2e_ppo_trainer_veomni_vllm.yml`（1, 8 卡, 60） | `e2e_ppo_trainer_veomni_vllm_ascend.yml`（1, 16 卡, 60/150） | GSM8K；GEO3K VLM；`test_special_export_unfused_experts.py` | 无 | 无 |
| `e2e_sft_llm.yml`（1, 8 卡, 45） | `e2e_sft_llm_ascend.yml`（1, 8 卡, 90/210） | 基础 SFT；序列并行；LoRA；LoRA 加断点恢复 | Liger 内核；`test_sft_engine_all.sh` 里的 TileLang 覆盖 | `run_sft_engine.sh` 的六组引擎对照，覆盖 fsdp、fsdp2、veomni、megatron |
| `e2e_v1_separate_async.yml`（2, 8 卡, 60） | `e2e_v1_separate_async_ascend.yml`（2, 16 卡, 60/150） | FSDP2；Megatron | 无 | 无 |

### 4.2 逐对差异的行号证据

**单测：`gpu_unit_tests.yml` 对 `npu_unit_tests.yml`**

- GPU 的目标分支是 `main` 和 `v0.4.x`（`gpu_unit_tests.yml:37-40,49-52`）。其他工作流和 NPU 路由用的是 `v0.*`。
- GPU 的扫描命令在第 140 行，排除 `*on_npu.py`、`*test_special_*.py`、`*on_cpu.py`、`*test_vllm*`、`*_sglang*`、`tests/models/`、`tests/special*`、`tests/experimental` 等。
- NPU 的 16 卡扫描在 `npu_unit_tests.yml:133-158`，在 GPU 的排除项之外还排除了六项：`tests/utils/qat`、`tests/utils/real_nvfp4`、`*test_rvdz*`、`*test_ray_collectives*`、`*test_nvtx_profile*`、`tests/checkpoint_engine`（第 146-154 行）。另有 `*test_optimizer_offload_and_load.py*`（第 157 行）。
- NPU 把 8 个测试文件放到 2 卡作业里运行（`npu_unit_tests.yml:69-77,199-205`），其中 `-k "not test_sender_accepts_strided_tensor"` 排除了一个用例。
- GPU 用 `uv run`（第 117 行）。NPU 在作业里临时固定 `nvidia-modelopt==0.44.0` 和 `peft==0.19.1`，注释说明是为了与 GPU CI 保持一致（`npu_unit_tests.yml:107-113`）。
- NPU 通过 `python -m scripts.ascend_pytest` 运行 pytest（第 139 行）。这个包装用于绕开 torch_npu 2.10 的日志析构竞争问题（`scripts/ascend_pytest.py:19-33`）。

**模型：`model.yml` 对 `model_ascend.yml`**

- GPU 在 `model.yml:113-116` 用 flash-attn 2.5.8 和最新版各跑一次 `tests/models/test_transformer.py`。
- NPU 在 `model_ascend.yml:140-166` 增加了单卡、2 卡、4 卡三种配置，没有 flash-attn 的版本对照。
- 两边的超时差别较大：GPU 每个作业 20 分钟（`model.yml:92`），NPU 为 60 分钟。

**vLLM：`vllm.yml` 对 `vllm_ascend.yml`**

- GPU 独有的四个步骤在 `vllm.yml:128-135`（CPU 单测）、`143-148`（continuous token）、`152-155`（prefix cache 版本化）、`198-200`（rank-local TP 切片）。
- NPU 把 agent loop 拆成两部分：小规模用例在 2 卡上跑（`vllm_ascend.yml:186-189`），其余在 16 卡上跑（`112-132`）。
- 全部 Ascend 工作流和 nightly 工作流里都没有出现上面四个测试的名字。

**SGLang：`sgl.yml` 对 `sgl_ascend.yml`**

- GPU 独有 `test_sglang_score_centering.py`（`sgl.yml:142-145`）和 ServerAdapter 加 checkpoint engine 的测试（`174-176`）。
- NPU 的 `sgl_ascend.yml` 只有一个作业，覆盖多模态 agent loop（第 115-123 行）和其余 agent loop 用例（第 124-132 行）。

**奖励模型**

- `reward_model_vllm.yml:131-134` 的 `run_v1_colocate_async_disrm.sh` 端到端训练在 NPU 侧没有对应步骤。
- sglang 这一对步骤数相同。

**Megatron 加 vLLM 的端到端训练**

- GPU 用两个作业覆盖七类场景：`e2e_ppo_trainer_megatron_vllm.yml:148-171` 是 Megatron-Bridge 的预加载、保存、恢复和 LoRA，`204-222` 是学习率调度器、FP8 rollout 和 Megatron 与 FSDP 混合。
- NPU 只有一个作业，运行 Qwen3.5-35B 的 Megatron GRPO（`e2e_ppo_trainer_megatron_vllm_ascend.yml:117-123`）。该作业在运行前把镜像里的 MindSpeed-Bridge 更新到 master 分支的最新提交（第 90-101 行）。
- 第二对里，GPU 的 MoE 专家并行在 `e2e_ppo_trainer_megatron_vllm_2.yml:146-157`，FP8 rollout 在 `178-187`，Megatron-Bridge LoRA 在 `193-201`，GRPO LoRA 在 `272-289`，VLM LoRA 在 `338-347`。
- NPU 侧的 GRPO LoRA 三个步骤和合并步骤被注释掉了（`e2e_ppo_trainer_megatron_vllm_2_ascend.yml:140-156`），VLM LoRA 步骤也被注释掉（第 243-252 行）。

**Megatron 加 SGLang 的端到端训练**

- 第一对基本对等，NPU 多设置了 `USE_REMOVE_PADDING=True`（`e2e_ppo_trainer_megatron_sglang_ascend.yml:121,128,133,219`）。GPU 的 FP8 rollout 步骤（`e2e_ppo_trainer_megatron_sglang.yml:203-207`）在 NPU 侧没有。
- 第二对里，GPU 的 torch 融合核和 triton 融合核两个变体（`e2e_ppo_trainer_megatron_sglang_2.yml:190-210`）在 NPU 侧没有。

**SFT**

- GPU 独有 Liger 内核（`e2e_sft_llm.yml:131-134`）和 `test_sft_engine_all.sh`（`144-146`）。
- NPU 用 `run_sft_engine.sh` 做六组引擎对照（`e2e_sft_llm_ascend.yml:157-180`），覆盖 fsdp、fsdp2、veomni 和 megatron。

**VeOmni 和异步训练**

- 这两对的步骤数一致。VeOmni 一对里 GSM8K 用例的并行参数不同：GPU 是 `FSDP_SIZE=4 SP_SIZE=2`（`e2e_ppo_trainer_veomni_vllm.yml:147`），NPU 是 `NUM_GPUS=16`（`e2e_ppo_trainer_veomni_vllm_ascend.yml:112`）。
- NPU 的异步训练用例通过单独的脚本 `run_v1_separate_async_ascend.sh` 运行（`e2e_v1_separate_async_ascend.yml:89,161`）。

**路径规则差异**

- 规则在 `pr_paths.json`，GPU 的路径过滤在各工作流的 `on.pull_request.paths`。多数规则与 GPU 相同，有以下不同：
  - GPU 的规则普遍包含 `pyproject.toml` 和 `uv.lock`。NPU 的 14 个工作流里，只有 `e2e_ascend.yml`、`e2e_ppo_trainer_megatron_vllm_ascend.yml`、`e2e_v1_separate_async_ascend.yml` 三个包含 `requirements-npu.txt`（`pr_paths.json:21,101,149`）。另外 `e2e_ascend.yml` 和 `e2e_v1_separate_async_ascend.yml` 还包含 `pyproject.toml` 和 `setup.py`（`pr_paths.json:20,22,150,151`）。也就是说，只修改 `requirements-npu.txt` 时，按路径规则只会触发 3 个 NPU 工作流。
  - `e2e_ppo_trainer_megatron_vllm_ascend.yml` 和 `e2e_v1_separate_async_ascend.yml` 的规则不含通用的 `**/*.py`（`pr_paths.json:89-103,134-153`），比 GPU 对应工作流的范围窄。
  - `npu_unit_tests.yml` 排除了 `recipe/**` 和所有目录下的 `*_on_cpu.py`（`pr_paths.json:169,173`）。GPU 只排除顶层的 `tests/*_on_cpu.py`（`gpu_unit_tests.yml:68`）。
  - `vllm_ascend.yml` 的规则多出 `tests/experimental/agent_loop/**` 和两个 checkpoint engine 测试（`pr_paths.json:209,212-213`）。
- 覆盖率推荐可能补上路径规则没有触发的部分工作流，但只在“基线映射里有、且被改动代码执行过”的范围内。

## 5. 三张清单

### 5.1 有 PR 触发但没有 NPU 对应版本的 GPU 工作流

| GPU 工作流 | 内容 | 说明 |
|---|---|---|
| `e2e_ppo_trainer_torchtitan_vllm.yml` | TorchTitan 训练后端的端到端训练 | 首次加入于 2026-07-07（#6954） |
| `e2e_sft_vlm.yml` | VLM 的 SFT 跨引擎测试，含 TileLang 覆盖 | 首次加入于 2025-12-29（#4653） |
| `e2e_v1_separate_async_opd.yml` | 多教师 OPD 的异步训练 | 与 `e2e_v1_separate_async.yml` 同一提交加入（#7357） |
| `e2e_ppo_grpo_trainer_trtllm.yml` | TRT-LLM 的单测和端到端训练 | TRT-LLM 是 NVIDIA 专属引擎，首次加入于 2026-01-20（#4665） |

`e2e_ppo_trainer_megatron_vllm_rocm.yml` 是 ROCm 专用工作流，不属于 GPU 与 NPU 的对比范围。

### 5.2 只在 NPU 上存在的工作流

| 工作流 | 触发方式 | 作用 |
|---|---|---|
| `precision-test-npu.yml` | PR | NPU 测试的统一入口和路由 |
| `coverage-collection-npu.yml` | 手动, 每天定时 | 带覆盖率运行 14 个工作流，生成推荐用的基线 |
| `e2e_ascend.yml` | 仅可调用 | PPO、带 profiling 的 GRPO、MindSpeed 后端的 GRPO 和 MoE、VLM GRPO、FSDP-Turbo（第 114-153、222-238 行） |
| `e2e_ppo_trainer_megatron_vllm_ascend.yml` | 仅可调用 | Qwen3.5-35B 的 Megatron GRPO |
| `torchaudio_ascend.yml` | PR（仅自身和测试文件变更）, 定时, 手动 | 在镜像里检查 CPU 版 torchaudio 可用。PR 触发路径只有 3 条（第 10-14 行） |
| `nightly_kimi_k3_multinode.yml` | 定时, 手动, PR（路径 6 条） | 四机 Kimi-K3 训练。PR 触发路径只包含它自己的脚本（第 10-16 行） |
| `nightly_ascend_glm52_top16_experts_multinode.yml` | PR（路径 7 条）, 定时 | 多机 GLM5.2 训练 |
| `docker-build-ascend-*.yml` 共 6 个 | push 到 main（Dockerfile 变更）, 定时, 手动 | 构建 A2、A3、A5 的 vLLM 和 SGLang 镜像 |
| `schedule_doc_translate_ascend.yaml` | 定时, 手动 | Ascend 教程的中英文自动翻译 |

- 两个多机工作流虽然带 PR 触发，但路径只包含自身的测试脚本，改动一般代码不会触发它们。
- 三个 nightly 工作流是否响应 PR 见上表。`nightly_ascend.yml` 只响应定时触发。

### 5.3 两侧触发条件不对称的情况

1. 合入后的验证。GPU 的工作流在 push 到 `main` 和 `v0.*` 时重跑，NPU 的工作流没有 push 触发。
2. 路由方式。GPU 由 GitHub 按各文件的路径过滤决定是否运行。NPU 由 `precision-test-npu.yml` 对每个 PR 先运行两个路由作业，再决定运行哪些工作流。
3. 启动前的额外耗时。NPU 的路由作业超时分别是 20 分钟和 10 分钟（`precision-test-npu.yml:17,74`），GPU 只有 `setup` 一个调度作业。
4. 依赖变更的触发范围。见 4.2 的“路径规则差异”。
5. 两个工作流的规则范围比 GPU 窄。见 4.2 的“路径规则差异”。
6. 单测的目标分支。GPU 是 `main` 和 `v0.4.x`，NPU 是 `main` 和 `v0.*`。

## 6. 硬件与运行环境

- **GPU**：vemlp 弹性机，8 卡 L20，镜像 `verl:uv.cu130.dev5`，环境来自 `uv.lock`。
- **NPU 测试机器**：全部是 A3。各标签在全部工作流中的出现次数如下。

| 自托管标签 | 出现次数 |
|---|---|
| `linux-aarch64-a3-16` | 11 |
| `linux-aarch64-a3-800i-16` | 10 |
| `linux-aarch64-a3-800i-8` | 7 |
| `linux-aarch64-a3-8` | 5 |
| `linux-aarch64-a3-2` | 3 |
| `linux-aarch64-a3-800i-0` | 2 |
| `linux-aarch64-a3-800i-2` | 1 |
| `linux-aarch64-a3-4` | 1 |

- 没有任何标签对应 A2 或 A5。A2 和 A5 只有镜像构建工作流。
- **NPU 容器镜像**：`base_image/ascend-ci/verl/verl:latest-vllm-a3-ubuntu` 被引用 25 次，`latest-sglang-a3-ubuntu` 被引用 8 次，`modelfoundry/ascend-ci/verl/verl:latest-vllm-a3-ubuntu` 被引用 2 次。三个标签都是浮动标签。
- **NPU 作业内的版本固定**：各工作流在作业里用 pip 另外固定了依赖版本，而且彼此不一致。

| 依赖 | 固定的版本 | 位置 |
|---|---|---|
| transformers | 5.21.0 | `e2e_ascend.yml:235` |
| transformers | 5.19.0 | `e2e_ppo_trainer_veomni_vllm_ascend.yml:89` |
| transformers | 5.16.1 | `e2e_sft_llm_ascend.yml:91` |
| pandas | 2.3.3 | `e2e_sft_llm_ascend.yml:89` |
| trl | 0.28.0 | `e2e_ppo_trainer_megatron_vllm_2_ascend.yml:207` |
| flash-linear-attention | 0.5.2 | `e2e_ppo_trainer_megatron_vllm_2_ascend.yml:208` |
| sglang-router | 0.2.2 | `reward_model_sglang_ascend.yml:100` |
| megatron-bridge | 0.5.0 | `sgl_ascend.yml:100` |
| nvidia-modelopt | 0.44.0 | `npu_unit_tests.yml:111` |
| peft | 0.19.1 | `npu_unit_tests.yml:113` |
| VeOmni | 固定的 git 提交 | `e2e_ppo_trainer_veomni_vllm_ascend.yml:88` 等 |
| MindSpeed-Bridge | master 分支的最新提交，没有固定 | `e2e_ppo_trainer_megatron_vllm_ascend.yml:90-101` |

- 这种安排有制度依据。`tests/special_sanity/check_uv_gpu_only.py:15-37` 写明 uv 的锁定环境只解析 CUDA 后端，`vllm-ascend`、`sglang-ascend`、`mindspeed` 不能从中获得，并规定 NPU 专用目录和脚本不得调用 uv。这个检查接在 `.pre-commit-config.yaml:81`。
- **镜像构建**：NPU 有 6 个仓库内的构建工作流。它们构建多种 CPU 架构的镜像并推送到 `quay.io/ascend/verl`（`docker-build-ascend-a3.yml:16,99-106`）。A3 的标签是 `latest-vllm-a3-ubuntu`（第 74 行），A2 是 `latest-vllm-910b-ubuntu`，A5 是 `latest-vllm-950-ubuntu`。每个 release 版本有对应的 Dockerfile，例如 `Dockerfile.ascend_9.2.1_a3_v0.10.0`（`docker-build-ascend-a3.yml:135-139,193`）。GPU 的 Dockerfile（`docker/Dockerfile.stable.*`、`docker/Dockerfile.uv.cu130` 和各版本目录）没有任何工作流引用，GPU 的 CI 镜像在仓库之外构建。

## 7. 对所有 PR 生效的检查

| 检查 | 触发 | 对 NPU 相关改动的处理 |
|---|---|---|
| `check-pr-title.yml` | 所有 PR | 无特殊处理 |
| `secrets_scan.yml` | 所有 PR 和 push | 无特殊处理 |
| `pre-commit.yml` | 所有 PR 和 push | 包含两个与硬件相关的检查，见下文 |
| `sanity.yml` | `.py` 等路径变更 | 路径里排除了 `tests/special_npu/nightly_ci_ascend/multinode/**`（`sanity.yml:48`） |
| `doc.yml` | `docs/**` 等变更 | Sphinx 构建包含 `ascend_tutorial`（`docs/index.rst:183`） |
| `doc-review.yml` | 目标为 `main` 的 PR | 无特殊处理 |
| `type-coverage-check.yml` | `.py` 变更 | 路径里排除了同一目录（`type-coverage-check.yml:7`） |
| `cpu_unit_tests.yml` | `.py` 等变更 | 路径里排除了同一目录 |
| `scorecard.yml` | 定时和 push | 与 PR 无关 |

- pre-commit 里的 `check-device-api-usage` 检查代码是否直接使用 `.cuda`、`cuda`、`nccl` 关键字，并维护一份允许名单（`.pre-commit-config.yaml:43-45`，`tests/special_sanity/check_device_api_usage.py:16-26`）。这个检查对所有贡献者一视同仁，目的是让代码走统一的设备接口。
- pre-commit 里的 `check_uv_gpu_only` 只约束 NPU 专用脚本，规定它们不得调用 uv（见第 6 节）。

## 8. 历史

首个 Ascend 端到端测试是 `e2e_ascend.yml`，在 2025-03-04 加入（#465）。成对工作流的首次加入时间如下。“滞后”指 NPU 工作流比 GPU 对应工作流晚加入的天数。

| GPU 工作流 | 首次加入 | NPU 工作流 | 首次加入 | 滞后 |
|---|---|---|---|---|
| `gpu_unit_tests.yml` | 2025-06-12 | `npu_unit_tests.yml` | 2026-01-05（#4626） | 207 天 |
| `model.yml` | 2025-01-11 | `model_ascend.yml` | 2026-01-30（#5039） | 384 天 |
| `vllm.yml` | 2025-01-09 | `vllm_ascend.yml` | 2026-04-09（#5759） | 455 天 |
| `sgl.yml` | 2025-04-30 | `sgl_ascend.yml` | 2026-04-28（#6085） | 363 天 |
| `reward_model_vllm.yml` | 2025-10-21 | `reward_model_vllm_ascend.yml` | 2026-01-30（#5039） | 101 天 |
| `reward_model_sglang.yml` | 2025-10-21 | `reward_model_sglang_ascend.yml` | 2026-05-12（#6015） | 203 天 |
| `e2e_ppo_trainer_megatron_vllm.yml` | 2025-07-04 | 同名 `_ascend` | 2026-11-10（#8576） | 494 天 |
| `e2e_ppo_trainer_megatron_vllm_2.yml` | 2025-09-19 | 同名 `_ascend` | 2026-02-05（#4978） | 139 天 |
| `e2e_ppo_trainer_megatron_sglang.yml` | 2025-07-04 | 同名 `_ascend` | 2026-05-12（#6015） | 312 天 |
| `e2e_ppo_trainer_megatron_sglang_2.yml` | 2025-09-19 | 同名 `_ascend` | 2026-05-12（#6015） | 235 天 |
| `e2e_ppo_trainer_veomni_vllm.yml` | 2026-02-10 | 同名 `_ascend` | 2026-04-13（#5935） | 62 天 |
| `e2e_sft_llm.yml` | 2025-12-29 | `e2e_sft_llm_ascend.yml` | 2026-01-30（#5039） | 32 天 |
| `e2e_v1_separate_async.yml` | 2026-08-12 | `e2e_v1_separate_async_ascend.yml` | 2026-08-12（#7357） | 0 天 |

- 表中的日期是文件以当前名字首次加入的日期。早于这些日期的 Ascend 测试集中在 `e2e_ascend.yml` 里，所以早期工作流的实际滞后可能比表中要短。
- 最近加入的三对工作流滞后较短：VeOmni 62 天，SFT 32 天，异步训练 0 天。更早加入的几对在 100 天到 494 天之间。
- 路由机制的两个文件在 2026-12-04 加入（#8947）：`precision-test-npu.yml` 和 `coverage-collection-npu.yml`。同一次提交还加入了 `route_pr.py`、`pr_paths.json`、`collect.py`、`baseline.py` 和路由的单元测试。

## 9. 运行历史抽样

数据来自 GitHub Actions 的 REST 接口，统计范围是 2026-12-04 之后的 PR 事件运行。共使用约 46 次接口调用。

### 9.1 运行是否需要批准

| 工作流 | 抽样数 | 等待批准 | 失败 | 成功 | 其他 |
|---|---|---|---|---|---|
| `precision-test-npu.yml` | 100 | 79 | 9 | 11 | 取消 1 |
| `vllm_ascend.yml` | 100 | 74 | 13 | 13 | 无 |
| `vllm.yml` | 100 | 86 | 7 | 4 | 取消 2，运行中 1 |
| `model_ascend.yml` | 100 | 75 | 13 | 12 | 无 |
| `model.yml` | 100 | 86 | 5 | 7 | 无 |
| `npu_unit_tests.yml` | 300 | 179 | 75 | 24 | 取消 22 |
| `gpu_unit_tests.yml` | 300 | 218 | 44 | 33 | 取消 5 |

- “等待批准”对应结论 `action_required`，即运行还没有获准执行。
- 两侧的等待批准比例相近，都在七成以上。这是仓库对 PR 运行的统一设置，与硬件无关。
- 每个工作流的抽样是各自最新的若干条运行，不是随机抽样。

### 9.2 已合入 PR 在最终提交上的单测结果

把上面的运行按提交 SHA 匹配到最近已合入的 144 个 PR，只看每个 PR 最终提交上的最后一次运行。

| 工作流 | 匹配到的已合入 PR | 成功 | 在合入前后 120 秒内结束的失败 | 其他失败 | 取消 |
|---|---|---|---|---|---|
| `npu_unit_tests.yml` | 25 | 4 | 14 | 7 | 0 |
| `gpu_unit_tests.yml` | 12 | 7 | 4 | 0 | 1 |

- NPU 的 7 个其他失败里，4 个结束于合入之前，3 个结束于合入之后。
- **[推断]** “在合入前后 120 秒内结束的失败”很可能是 PR 在测试还没跑完时被合入，运行随之中断。例如 PR #8855 在 07:11:01 合入，它的 `precision-test-npu.yml` 运行在 07:11:02 被标记为失败。
- 这个结果提示 NPU 单测经常在合入时还没有结论。样本只有 25 个和 12 个 PR，而且只覆盖最近两周多，不能当作总体比例。

### 9.3 覆盖率采集

`coverage-collection-npu.yml` 自 2026-12-04 以来共运行 18 次，其中成功 11 次、失败 7 次。

## 10. 差距清单

按影响程度从高到低排列。

| 序号 | 影响程度 | 差距 | 证据 |
|---|---|---|---|
| 1 | 高 | NPU 测试只在 PR 上运行，合入后不在 push 上重跑。GPU 会在 push 上重跑。 | 14 个工作流只有 `workflow_call`；`precision-test-npu.yml:2-4` 只有 `pull_request` |
| 2 | 高 | 13 对成对工作流里，NPU 侧缺少一批 GPU 步骤：FP8 rollout、Megatron-Bridge 系列、MoE 专家并行的 Megatron 路径、GRPO 和 VLM 的 LoRA 端到端训练、Megatron 加 vLLM 的断点恢复、SGLang 的 checkpoint engine、vLLM 的三项专项测试、奖励模型的端到端训练、Liger、TileLang、flash-attn 版本对照。 | 见 4.1 和 4.2 |
| 3 | 高 | 有 4 个 GPU 的 PR 测试工作流没有 NPU 对应版本。其中 TRT-LLM 是 NVIDIA 专属，另外 3 个是一般功能。 | 见 5.1 |
| 4 | 高 | NPU 测试只覆盖 A3。A2 和 A5 有镜像但没有测试。 | 见第 6 节的标签统计 |
| 5 | 中 | 只修改 `requirements-npu.txt` 时，按路径规则只有 3 个 NPU 工作流会运行。GPU 侧修改 `pyproject.toml` 或 `uv.lock` 会触发所有带这条规则的工作流。 | `pr_paths.json:21,101,149`；`gpu_unit_tests.yml:72-73` |
| 6 | 中 | NPU 的被测环境不是锁定文件，而是浮动镜像加各工作流自己固定的版本。同一个 PR 的不同 NPU 工作流可能在不同的 transformers 版本下运行，MindSpeed-Bridge 还会跟随最新提交。 | 见第 6 节的版本固定表 |
| 7 | 中 | 两个 NPU 工作流的路径规则比 GPU 窄，不响应一般的 `.py` 改动。 | `pr_paths.json:89-103,134-153` |
| 8 | 中 | NPU 作业启动前要多经过两个路由作业，超时上限合计 30 分钟。 | `precision-test-npu.yml:17,74` |
| 9 | 低 | 早期成对工作流的滞后较长，其中 `vllm` 一对是 455 天。近期已缩短。 | 见第 8 节 |
| 10 | 低 | 一个 NPU 多机工作流允许个人账号 `renjunying2` 的仓库触发。 | `nightly_kimi_k3_multinode.yml:34` |
| 11 | 低 | NPU 多机用例只在自身脚本变更时由 PR 触发，不验证一般的代码改动。 | `nightly_kimi_k3_multinode.yml:10-16` |

- 第 2 项里的各个测试项，哪些是 NPU 实际不支持、哪些只是没有在 PR 里覆盖，仅凭工作流文件无法判断。见第 12 节。
- 第 5 项的实际情况可能好于路径规则的表现，因为覆盖率推荐会补充工作流。这一点没有核实。

## 11. NPU 领先或两侧对等的方面

1. **基于覆盖率的测试选择**。`coverage-collection-npu.yml` 每天带覆盖率运行 14 个工作流，生成基线。PR 路由会参考这份基线。GPU 一侧没有对应机制。
2. **路由脚本有单元测试**。`tests/special_sanity/test_route_pr_on_cpu.py` 在 CPU 上验证路由规则。
3. **仓库内的镜像构建**。NPU 有 6 个构建工作流，按硬件代际和 release 版本产出镜像。GPU 没有仓库内的构建工作流。
4. **更大的规模**。NPU 用例使用 16 卡节点，覆盖 Qwen3.5-35B 的 Megatron GRPO 和四机的 Kimi-K3 训练。GPU 的 PR 测试都是 8 卡 L20。
5. **更多并行配置**。`model_ascend.yml` 覆盖 1、2、4、8 卡四种配置。
6. **NPU 特有后端**。`e2e_ascend.yml` 覆盖 MindSpeed 后端和 FSDP-Turbo。
7. **诊断工具**。`.github/scripts/run_with_hccl_diagnostics.sh` 在用例失败时自动保留 HCCL 日志（第 22-32 行）。
8. **通用检查一视同仁**。标题检查、密钥扫描、pre-commit、文档构建等对所有 PR 相同，Sphinx 文档构建包含 Ascend 教程。
9. **仓库属主门槛相同**。两侧的测试作业都要求仓库属主为 `verl-project`。
10. **步骤数对等的成对工作流**。VeOmni、异步训练、SGLang 奖励模型、Megatron 加 SGLang 的第一对，这四对的步骤数基本一致。
11. **新功能的跟进速度**。异步训练一对是同一天加入的，SFT 一对晚 32 天。

## 12. 未能核实的事项

1. 第 10 节第 2 项列出的测试项里，哪些是 NPU 实际不支持，哪些只是没有在 PR 里覆盖。这需要结合模型支持文档、代码和 nightly 结果判断。
2. 运行历史中失败运行的具体原因。抽查的几个运行用作业接口查询时返回 0 个作业，无法看到失败的步骤。
3. 9.2 节的结果能否代表总体。样本是最近两周多内、恰好出现在抽样里的已合入 PR。
4. `v0.x` 维护分支上的 PR 是否有 NPU 测试。路由文件只存在于 main 以及它之后切出的分支，没有逐个分支核对。
5. `lb-actions/precision-test` 推荐结果的准确程度。
6. 依赖固定方式的不同对测试结果有多少实际影响。
7. FP8 rollout、Liger、TileLang 等在 NPU 上是否有等价实现。
