# verl 测试覆盖范围：GPU 与昇腾 NPU 对比（调研笔记）

> 对应报告：主报告 [3.6 测试覆盖范围](../verl-npu-gpu-gap-report.md#36-测试覆盖范围)

- 调研日期：2026-12-22
- 对象：上游 `verl-project/verl` 的 main 分支（HEAD `45a81b6e`）及历史 tag v0.4.0 到 v0.10.0
- 标注约定：**[已核实]** 有仓库文件或 git 历史直接佐证；**[推断]** 由代码或配置推出，但没有运行验证；**[未能核实]** 本次无法确认

## 目录

- [0. 方法与局限](#0-方法与局限)
- [1. tests/ 下的测试文件清单](#1-tests-下的测试文件清单)
- [2. CI 入口与两侧的测试集合](#2-ci-入口与两侧的测试集合)
  - [2.1 测试相关的 CI 入口](#21-测试相关的-ci-入口)
  - [2.2 单元测试扫描的规模](#22-单元测试扫描的规模)
  - [2.3 把所有 CI 入口合并后的覆盖](#23-把所有-ci-入口合并后的覆盖)
  - [2.4 各入口的 torchrun 步骤](#24-各入口的-torchrun-步骤)
  - [2.5 典型 PR 上执行的任务](#25-典型-pr-上执行的任务)
- [3. gpu_unit_tests.yml 与 npu_unit_tests.yml 逐项对比](#3-gpu_unit_testsyml-与-npu_unit_testsyml-逐项对比)
- [4. 测试和源码中的 NPU 分支](#4-测试和源码中的-npu-分支)
  - [4.1 源码中的 NPU 分支](#41-源码中的-npu-分支)
  - [4.2 在 NPU 上被跳过的测试](#42-在-npu-上被跳过的测试)
  - [4.3 只在 NPU 上运行、但 CI 没有执行的测试](#43-只在-npu-上运行但-ci-没有执行的测试)
  - [4.4 为 NPU 单独维护的测试](#44-为-npu-单独维护的测试)
- [5. scripts/ascend_pytest.py 与 NPU 测试基础设施](#5-scriptsascend_pytestpy-与-npu-测试基础设施)
- [6. 历史](#6-历史)
  - [6.1 首次出现的时间](#61-首次出现的时间)
  - [6.2 各 release 的测试规模](#62-各-release-的测试规模)
  - [6.3 NPU 运行器的变化](#63-npu-运行器的变化)
- [7. 差距清单（按影响程度排序）](#7-差距清单按影响程度排序)
  - [影响高](#影响高)
  - [影响中](#影响中)
  - [影响低](#影响低)
  - [两侧对等或 NPU 领先的方面](#两侧对等或-npu-领先的方面)
- [8. 未能核实的事项](#8-未能核实的事项)

## 0. 方法与局限

- 入口和集合：文本解析 `.github/workflows/*.yml` 中的 pytest、torchrun 调用，按文件级别模拟 pytest 的收集过程。脚本在 `scripts/tests/extract_wf_tests.py` 和 `scripts/tests/compute_ci_sets.py`。
- 忽略规则的语义：用 GPU CI 锁定的 pytest 9.1.0（`uv.lock:4089-4090`）在一个自建的空壳目录上实测 `--ignore-glob`，确认 `tests/models/`、`tests/special*` 这类相对路径规则会排除整个目录。实测脚本在 `scripts/tests/run_pytest_isolated.py`。
- 局限一：统计粒度是测试文件，不是测试函数。
- 局限二：没有在真实 GPU 或 NPU 上运行，“运行时被跳过”只能从代码里的守卫推断。
- 局限三：NPU CI 镜像内的 pytest 版本由镜像决定，仓库中没有锁定；其忽略规则语义按与 9.1.0 一致处理 **[推断]**。

## 1. tests/ 下的测试文件清单

`tests/` 下共有 300 个 `test_*.py` **[已核实]**，按一级目录统计：

| 目录 | `test_*.py` 数量 | 说明 |
|---|---|---|
| `tests/utils` | 93 | |
| `tests/workers` | 73 | |
| `tests/trainer` | 34 | |
| `tests/experimental` | 26 | agent_loop 13 个，reward_loop 9 个 |
| `tests/single_controller` | 20 | |
| `tests/checkpoint_engine` | 15 | |
| `tests/special_distributed` | 14 | 需要多卡 torchrun |
| `tests/models` | 9 | |
| `tests/special_sanity` | 5 | 另有 14 个 `check_*.py`、`validate_*.py` 脚本 |
| `tests/plugin` | 3 | |
| `tests/model_merger` | 3 | |
| `tests/` 根目录 | 3 | |
| `tests/special_standalone` | 2 | |
| `tests/special_npu` | 0 | 33 个文件：28 个 `.sh`、2 个 `.py`、2 个 `.json`、1 个 `.patch` |
| `tests/special_tpu` | 0 | 由 `tests/special_tpu/run_tpu_unit_tests.sh` 驱动 |
| `tests/special_e2e` | 0 | 端到端启动脚本 |

补充事实：

- 300 个文件中有 176 个以 `_on_cpu.py` 结尾，由 `cpu_unit_tests.yml` 在 GPU 弹性机上用 CPU 依赖运行（`cpu_unit_tests.yml:97,117-119`）**[已核实]**。
- `tests/special_npu` 里没有 pytest 文件，内容是昇腾端到端训练的启动脚本。28 个 `.sh` 中有 26 个被至少一个工作流引用；`run_vllm_pd_st.sh` 和 `run_gspo_qwen3_30b_megatron_npu_multinode.sh` 没有被任何工作流、文档或示例引用 **[已核实]**。
- 仓库没有 `conftest.py`，也没有 pytest 配置段（`pyproject.toml` 中无 `[tool.pytest.ini_options]`），收集规则完全依赖 CI 命令行 **[已核实]**。

## 2. CI 入口与两侧的测试集合

### 2.1 测试相关的 CI 入口

| 入口 | 触发方式 | 运行环境 | 超时 |
|---|---|---|---|
| `cpu_unit_tests.yml` | push 和 pull_request（main、v0.*） | GPU 弹性机，`--extra cpu` | 20 分钟 |
| `gpu_unit_tests.yml` | push 和 pull_request（main、v0.4.x），带路径过滤 | 8 卡 L20，镜像 `verl:uv.cu130.dev5`，`uv run --frozen` | 60 分钟 |
| `npu_unit_tests.yml` | 只有 `workflow_call`；由 `precision-test-npu.yml` 在 pull_request 时调用，由 `coverage-collection-npu.yml` 每日调用 | 自托管 `linux-aarch64-a3-16` 和 `linux-aarch64-a3-2`，容器镜像 `verl:latest-vllm-a3-ubuntu` | 60 分钟（覆盖率模式 150 分钟） |
| `model.yml` 对 `model_ascend.yml` | GPU：push 和 pull_request；NPU：由 `precision-test-npu.yml` 在 pull_request 时调用 | GPU 3 个任务；NPU 5 个任务（A3 的 2、4、8 卡） | GPU 20 分钟；NPU 60 分钟 |
| `vllm.yml` 对 `vllm_ascend.yml` | 同上 | GPU 2 个任务；NPU 2 个任务（A3 的 16 卡、2 卡） | GPU 35 分钟；NPU 60 分钟 |
| `sgl.yml` 对 `sgl_ascend.yml` | 同上 | GPU 2 个任务；NPU 1 个任务（A3 的 8 卡） | GPU 35 分钟；NPU 90 分钟 |
| `reward_model_vllm*.yml`、`reward_model_sglang*.yml` | 同上 | GPU 8 卡；NPU 16 卡或 8 卡 | |
| `precision-test-npu.yml` | 仅 pull_request（main、v0.*） | `ubuntu-latest`，只负责选择要跑哪些昇腾工作流 | |
| `coverage-collection-npu.yml` | 每日 15:00 UTC 或手动触发 | `ubuntu-latest`，调用 14 个昇腾工作流采集覆盖率 | |

证据：`gpu_unit_tests.yml:34-73,107-108,117`；`npu_unit_tests.yml:35-43,82-85`；`precision-test-npu.yml:2-4,90`；`coverage-collection-npu.yml:4-7`。

### 2.2 单元测试扫描的规模

| 指标 | GPU | NPU | 说明 |
|---|---|---|---|
| 扫描到的测试文件 | 59 | 46（16 卡任务 38 个，2 卡任务 8 个） | `gpu_unit_tests.yml:140`；`npu_unit_tests.yml:139-158,205` |
| 额外的 torchrun 步骤 | 2 个文件 | 2 个文件 | 见 2.4 |
| 两侧都扫描的文件 | 44 | 44 | |
| 只在 GPU 扫描的文件 | 15 | | 清单见 2.3 |
| 只在 NPU 扫描的文件 | | 2 | `tests/utils/test_bucketed_weight_transfer.py`（GPU 在 `vllm.yml:197` 单独运行）、`tests/workers/rollout/rollout_vllm/test_batch_invariant_ops_on_npu.py` |

### 2.3 把所有 CI 入口合并后的覆盖

| 类别 | 文件数 |
|---|---|
| GPU CI 会运行 | 110 |
| NPU CI 会运行 | 85 |
| 两侧都运行 | 81 |
| 只在 GPU CI 运行 | 29 |
| 只在 NPU CI 运行 | 4 |
| 只由 CPU 类 CI 运行 | 164（160 个 `_on_cpu.py`，加 `tests/special_sanity` 的 5 个） |
| 没有被任何 CI 入口引用 | 22 |

只在 GPU CI 运行的 29 个文件，按性质分为两类：

**硬件或引擎专属，NPU 不运行是合理的（13 个）**

- TRT-LLM（5 个）：`tests/workers/rollout/rollout_trtllm/` 下的 `test_adapter.py`、`test_async_server.py`、`test_inter_node_rollout.py`、`test_trtllm_rollout_utils.py`、`test_trtllm_prefix_cache_versioning.py`（`e2e_ppo_grpo_trainer_trtllm.yml:151-156`）
- 量化（7 个）：`tests/utils/qat/` 下 5 个文件和 `tests/utils/real_nvfp4/` 下 2 个文件。这些测试的跳过条件写明需要 "SM90+ CUDA GPU or Ascend 950 NPU with TileLang"（例如 `tests/utils/qat/test_qat_fp8_on_gpu.py:42`），而 NPU CI 只有 A3 运行器
- NVTX（1 个）：`tests/utils/test_nvtx_profile.py`，NPU 对应的是 `test_special_mstx_profile.py`

**通用逻辑，但 NPU CI 没有运行（16 个）**

| 文件 | GPU 上的入口 | NPU 未运行的原因 |
|---|---|---|
| `tests/checkpoint_engine/test_correctness_on_gpu.py` | 单元测试扫描 | NPU 扫描排除了整个目录，改为单独运行 `test_correctness_on_npu.py`；该文件本身带有 NPU 分支（第 30-32、65 行） |
| `tests/checkpoint_engine/test_sharded_p2p_on_gpu.py` | 单元测试扫描 | 同上；文件内有 17 行昇腾相关逻辑 |
| `tests/checkpoint_engine/test_d2h_checkpoint_engine.py` | 单元测试扫描、`vllm.yml:194` | 同上 |
| `tests/checkpoint_engine/test_utils.py` | 单元测试扫描 | 同上 |
| `tests/single_controller/test_ray_collectives.py` | 单元测试扫描 | 自 NPU 工作流创建起就被排除（`npu_unit_tests.yml:152`） |
| `tests/single_controller/test_rvdz.py` | 单元测试扫描 | 同上（`npu_unit_tests.yml:151`） |
| `tests/utils/megatron/test_optimizer_offload_and_load.py` | 单元测试扫描 | 2026-06-10 的 #6679 以 "ignore one ut which failed in npu ci" 为由排除；文件内硬编码 `.cuda()` 和 `cuda:nccl` |
| `tests/utils/test_special_linear_cross_entropy_tp.py` | `gpu_unit_tests.yml:143`（8 卡） | NPU 只在 2 卡任务里运行 `test_linear_cross_entropy_on_gpu.py` |
| `tests/workers/rollout/rollout_vllm/test_vllm_prefix_cache_versioning.py` | `vllm.yml:155` | `vllm_ascend.yml` 没有对应步骤 |
| `tests/workers/rollout/rollout_vllm/test_vllm_rank_local_bake.py` | `vllm.yml:200` | 同上 |
| `tests/workers/rollout/rollout_sglang/test_sglang_score_centering.py` | `sgl.yml:145` | 2026-12-08 的 #8899 只把它加进了 `sgl.yml` |
| `tests/workers/rollout/test_vllm_cli_args_on_cpu.py`、`test_vision_placeholder_tokens_on_cpu.py`、`test_vllm_pd_disaggregation_on_cpu.py`、`rollout_vllm/test_submitter_gate_on_cpu.py`、`tests/utils/test_vllm_weight_name_normalization_on_cpu.py` | `vllm.yml:131-135` | 这 5 个 CPU 测试需要 vllm，GPU 侧在 `vllm.yml` 里显式运行；NPU 侧没有对应步骤 |

此外还有两处测试级别的差异，不属于单独文件：

- 连续 Token 的两个用例（`tests/experimental/agent_loop/test_basic_agent_loop.py` 中的 `test_single_turn`、`test_tool_agent`）只在 GPU 上以 `ENABLE_CONTINUOUS_TOKEN=1` 运行（`vllm.yml:146-148`）。
- `tests/checkpoint_engine/test_special_server_adapter.py` 在 GPU 上分别用 vLLM 和 SGLang 各跑一次（`vllm.yml:192-194`、`sgl.yml:176`），在 NPU 上只用 vLLM 运行（`vllm_ascend.yml:141`）。

只在 NPU CI 运行的 4 个文件：

- `tests/checkpoint_engine/test_correctness_on_npu.py`
- `tests/special_standalone/test_torchaudio_pitch_shift.py`（`torchaudio_ascend.yml:74`）
- `tests/utils/test_special_mstx_profile.py`（`npu_unit_tests.yml:209`）
- `tests/workers/rollout/rollout_vllm/test_batch_invariant_ops_on_npu.py`

没有被任何 CI 入口引用的 22 个文件（两侧共同的缺口）：

- `tests/checkpoint_engine/test_sglang_loader.py`
- `tests/models/test_fsdp_no_padding_on_gpu.py`、`test_liger_vl_compat.py`、`test_moe_zloss_per_token_loss.py`
- `tests/special_distributed/` 下的 `test_fused_kernels_ulysses_sp.py`、`test_mcore_probe_differential.py`、`test_qwen35_linear_attention_ulysses_sp.py`、`test_router_replay_empty_pp.py`、`test_sglang_delta_loop.py`、`test_sharded_delta_gather.py`
- `tests/special_standalone/test_memory_buffers.py`
- `tests/utils/test_shared_memory.py`、`tests/utils/test_special_adapter_path_integration.py`
- `tests/workers/rollout/rollout_sglang/` 下的 `test_http_server_engine.py`、`test_lora_sleep_level.py`、`test_sglang_prefix_cache_versioning.py`
- `tests/workers/rollout/rollout_trtllm/test_trtllm_abort.py`
- `tests/workers/rollout/rollout_vllm/test_vllm_generation_determinism.py`（`vllm.yml:160-164` 中被注释掉）
- `tests/workers/rollout/test_sglang_rollout_sharding_manager.py`
- `tests/workers/rollout/test_vllm_pd_on_npu.py`（只被未被引用的 `tests/special_npu/run_vllm_pd_st.sh` 调用）

### 2.4 各入口的 torchrun 步骤

| 步骤 | GPU | NPU |
|---|---|---|
| `tests/special_distributed/test_fsdp_ckpt.py`（FSDP 与 FSDP2） | 8 卡（`model.yml:121,157`） | 8 卡（`model_ascend.yml:108,204`） |
| `tests/models/test_transformers_ulysses.py` | 8 卡（`model.yml:124`） | 8 卡（`model_ascend.yml:112`） |
| `tests/special_distributed/run_all.sh` | 全部，在 8 卡上（`model.yml:127`） | 分成 2 卡和 4 卡两次（`model_ascend.yml:152,168`） |
| `tests/utils/test_special_megatron_kl_loss_tp.py` | 2 卡（`gpu_unit_tests.yml:146`） | 2 卡（`npu_unit_tests.yml:213`） |
| `tests/utils/test_special_linear_cross_entropy_tp.py` | 8 卡（`gpu_unit_tests.yml:143`） | 无 |
| `tests/special_distributed/test_fsdp2_model_cpu_offload.py` | 通过 `run_all.sh` 以 2 卡运行 | 单独以 16 卡运行（`npu_unit_tests.yml:162`） |
| `tests/utils/veomni/test_special_export_unfused_experts.py` | 8 卡（`e2e_ppo_trainer_veomni_vllm.yml:154`） | 8 卡（`e2e_ppo_trainer_veomni_vllm_ascend.yml:141`） |


### 2.5 典型 PR 上执行的任务

PR 上实际执行的内容分三层：所有 PR 共用的轻量检查，GPU 侧按路径过滤触发的测试工作流，以及 NPU 侧由 `precision-test-npu.yml` 路由选中的 14 个 `_ascend` 工作流。

**所有 PR 共用的检查**

| 检查 | 内容 |
| --- | --- |
| `check-pr-title.yml` | PR 标题格式 |
| `secrets_scan.yml` | 密钥扫描 |
| `pre-commit.yml` | pre-commit，包括 `check-device-api-usage`（禁止直接写 `.cuda`/`nccl`）和 `check_uv_gpu_only`（NPU 脚本不得调用 uv） |
| `sanity.yml` | 目录结构与基础 sanity |
| `doc.yml` / `doc-review.yml` | 文档改动时构建 Sphinx 文档（含 Ascend 教程）、文档评审机器人 |
| `type-coverage-check.yml` | 类型标注与文档字符串覆盖率 |
| `cpu_unit_tests.yml` | 改 `.py` 等路径时运行 `tests/**/*_on_cpu.py`，约 164 个 CPU 测试文件 |

纯文档改动一般只触发这些检查，不进入 GPU/NPU 硬件测试。

**GPU 侧 PR 典型测试任务**

一个常规修改 `verl/**/*.py`、`pyproject.toml` 或 `uv.lock` 的 PR，通常会触发下面大多数工作流；实际还受各工作流自身的路径排除规则影响。

| 工作流 | 典型任务 |
| --- | --- |
| `gpu_unit_tests.yml` | `pytest -s -x` 全量扫描约 59 个单测文件；8 卡 `test_special_linear_cross_entropy_tp.py`；2 卡 `test_special_megatron_kl_loss_tp.py` |
| `model.yml` | `test_transformer.py` 分别用 flash-attn 2.5.8 和最新版跑两次；FSDP/FSDP2 checkpoint（`test_fsdp_ckpt.py`）；`test_transformers_ulysses.py`；`tests/special_distributed/run_all.sh`；`test_engine.py` |
| `vllm.yml` | `tests/experimental/agent_loop`；`test_vllm_abort.py`；`test_vllm_topk_support.py`；`test_bucketed_weight_transfer.py`；checkpoint engine 的 `test_special_server_adapter.py`；vLLM 的 5 个 CPU 测试、continuous token、prefix cache 版本化、rank-local bake |
| `sgl.yml` | SGLang agent loop；`test_sglang_score_centering.py`；SGLang checkpoint engine 的 ServerAdapter |
| `reward_model_vllm.yml` / `reward_model_sglang.yml` | 生成式和判别式奖励模型（`test_reward_model_genrm.py`、`test_reward_model_disrm.py`）；vLLM 侧还跑 agent reward loop standalone/colocate 和 `run_v1_colocate_async_disrm.sh` |
| `e2e_ppo_trainer.yml` | 实际只跑 pre-commit lint，不是 GPU 训练测试 |
| `e2e_ppo_trainer_megatron_vllm.yml` | 8 卡 Megatron + vLLM：DeepSeek-Coder-1.3B 的 preload/save/resume/LoRA；Qwen3-0.6B 的学习率调度、FP8 rollout、Megatron/FSDP 混合 |
| `e2e_ppo_trainer_megatron_vllm_2.yml` | MoE 专家并行（Qwen3-30B-A3B，占位模型）；FSDP/FSDP2/GRPO/checkpoint 合并；Qwen2.5-0.5B 函数奖励；Qwen3.5-2B VLM GRPO/PPO、LoRA |
| `e2e_ppo_trainer_megatron_sglang.yml` | Megatron + SGLang：DeepSeek-Coder-1.3B 三维并行、async + resume、profiling + GRPO；Qwen3-0.6B 的 offload、FP8 rollout |
| `e2e_ppo_trainer_megatron_sglang_2.yml` | FSDP + SGLang 的 GRPO、checkpoint 保存；Qwen3.5-2B VLM，torch/triton 融合核变体 |
| `e2e_ppo_trainer_veomni_vllm.yml` | VeOmni 后端：GSM8K PPO、GEO3K VLM；`test_special_export_unfused_experts.py` |
| `e2e_sft_llm.yml` | 基础 SFT、SP=2、Liger 内核、LoRA、LoRA+resume；`test_sft_engine_all.sh` 的 TileLang 覆盖 |
| `e2e_v1_separate_async.yml` | v1 trainer 的 FSDP2 和 Megatron 异步训练 |
| GPU 专属工作流 | `e2e_ppo_trainer_torchtitan_vllm.yml`（TorchTitan）、`e2e_sft_vlm.yml`（VLM SFT）、`e2e_v1_separate_async_opd.yml`（多教师 OPD） |

**NPU 侧 PR 典型测试任务**

NPU PR 先在 `precision-test-npu.yml` 上运行 `coverage_recommendation` 和 `recommend` 两个路由 job，再调用被选中的 `_ascend` 工作流。下面的任务是各工作流自身包含的典型内容，具体子集由路径规则与覆盖率推荐决定。

| 工作流 | 典型任务 |
| --- | --- |
| `npu_unit_tests.yml` | 16 卡 job 扫描 38 个单测文件，跑 16 卡 `test_fsdp2_model_cpu_offload.py`、`test_correctness_on_npu.py`；2 卡 job 跑另外 8 个文件，包括 `test_special_mstx_profile.py`、`test_special_megatron_kl_loss_tp.py`、linear cross entropy on_gpu、`test_bucketed_weight_transfer.py`、`test_batch_invariant_ops_on_npu.py` |
| `model_ascend.yml` | 8 卡 FSDP/FSDP2 checkpoint、`test_transformers_ulysses.py`；2 卡 `test_transformer.py`、`test_model_forward_fused.py`、`run_all.sh 2`；4 卡 `run_all.sh 4`；8 卡 FSDP2 稳定性用例 |
| `vllm_ascend.yml` | 16 卡：checkpoint engine ServerAdapter、agent loop；2 卡：agent loop 小规模用例、`test_vllm_abort.py`、`test_vllm_topk_support.py`、`test_bucketed_weight_transfer.py` |
| `sgl_ascend.yml` | 多模态 agent loop（`test_multi_modal.py`）和其余 agent loop 用例（8 卡） |
| `reward_model_vllm_ascend.yml` / `reward_model_sglang_ascend.yml` | 生成式/判别式奖励模型；vLLM 侧额外有 agent reward loop standalone |
| `e2e_ascend.yml` | 16 卡：Qwen3-0.6B PPO；Qwen3-8B GRPO profiling；Qwen3-0.6B MindSpeed GRPO；Qwen3-30B MoE MindSpeed GRPO；VLM FSDP2；Qwen3.5-2B FSDP-Turbo |
| `e2e_ppo_trainer_megatron_vllm_ascend.yml` | 16 卡 Qwen3.5-35B Megatron GRPO（运行前把 MindSpeed-Bridge 更新到 master 最新提交） |
| `e2e_ppo_trainer_megatron_vllm_2_ascend.yml` | 16 卡 DDP+FSDP、FSDP2、GRPO、Qwen3.5-2B VLM；GRPO LoRA/VLM LoRA 步骤目前被注释掉 |
| `e2e_ppo_trainer_megatron_sglang_ascend.yml` | DeepSeek-Coder-1.3B 三维并行、async + resume、profiling + GRPO；Qwen3-0.6B；两个作业在 09-29 至 12-13 曾因 `megatron.bridge`/Python 3.12 问题被 `if: ${{ false }}` 禁用，现已恢复 |
| `e2e_ppo_trainer_megatron_sglang_2_ascend.yml` | FSDP + SGLang 的 GRPO、保存 checkpoint；Qwen3.5-2B VLM |
| `e2e_ppo_trainer_veomni_vllm_ascend.yml` | 16 卡 VeOmni：GSM8K、GEO3K VLM、`test_special_export_unfused_experts.py` |
| `e2e_sft_llm_ascend.yml` | 基础 SFT、SP=2、LoRA、LoRA + resume；`run_sft_engine.sh` 的六组引擎对照（fsdp、fsdp2、veomni、megatron，含 TP/PP/CP 配置） |
| `e2e_v1_separate_async_ascend.yml` | FSDP2 和 Megatron 两条异步训练用例，均走 `run_v1_separate_async_ascend.sh` |

- **共同点**：`gpu_unit_tests` / `npu_unit_tests` 是“全量扫描加少量多卡专项”，其余 e2e 是以小模型、1 至 2 个训练 step 做训练/rollout/保存/恢复/训练后端组合的冒烟回归。NPU 额外有 16 卡 Qwen3.5-35B、30B MoE、FSDP-Turbo 等大卡数场景。
- **注意**：工作流被触发不等于实际执行。fork PR 未获维护者批准时，大量运行停在 `action_required`，或在 PR 关闭后变成 0-job `failure`，实际执行比例约 20% 至 25%（见 `notes/failures-npu.md` 第 7 节）。

## 3. `gpu_unit_tests.yml` 与 `npu_unit_tests.yml` 逐项对比

| 项目 | `gpu_unit_tests.yml` | `npu_unit_tests.yml` |
|---|---|---|
| 触发 | push 和 pull_request（main、v0.4.x），带路径过滤（第 37-73 行） | 只有 `workflow_call`（第 37 行），没有 push 触发 |
| 路径规则 | `**/*.py`、`pyproject.toml`、`uv.lock` 等（第 53-73 行） | 在 `scripts/ci/coverage/pr_paths.json` 中：`**/*.py`、`scripts/ascend_pytest.py` 等，不含 `pyproject.toml`、`uv.lock`、`requirements-npu.txt` |
| 运行器 | 火山引擎弹性机，8 卡 L20（第 107 行） | 自托管 `linux-aarch64-a3-16`（第 82 行）和 `linux-aarch64-a3-2`（第 186 行） |
| 镜像 | `verl:uv.cu130.dev5`（第 85 行） | `verl:latest-vllm-a3-ubuntu`（第 85 行），标签为 `latest` |
| 依赖安装 | `uv run --frozen --extra sglang --extra megatron --extra ci`，另装 mlflow（第 117、132-134 行） | 镜像自带 Python，另装 `pytest-asyncio`、`nvidia-modelopt==0.44.0`、`peft==0.19.1`（第 107-113 行） |
| 超时 | 60 分钟 | 60 分钟，覆盖率模式 150 分钟（第 83、187 行） |
| 扫描命令 | `pytest -s -x` 加 12 条忽略规则（第 140 行） | `python -m scripts.ascend_pytest -s -x` 加 17 条忽略规则，再排除 2 卡任务专用的 8 个文件（第 139-158 行） |
| 首次失败即停止 | 是 | 是 |
| `continue-on-error` | 无 | 无 |
| 任务矩阵 | 1 个任务 | 2 个任务（16 卡、2 卡） |
| 测试文件数 | 59 | 46 |

NPU 侧比 GPU 侧多出的忽略规则：

- `tests/utils/qat`、`tests/utils/real_nvfp4`：2026-11-03 的 #8494 引入
- `*test_rvdz*`、`*test_ray_collectives*`：自 2026-01-05 创建以来就有（#4626）
- `tests/checkpoint_engine`：2026-01-24 的 #4280 引入
- `*test_optimizer_offload_and_load.py*`：2026-06-10 的 #6679 引入

NPU 侧比 GPU 侧少用的忽略规则是 `*on_npu.py` 和 `*test_bucketed_weight_transfer*`。

两侧运行的后端环境不同：GPU 扫描的环境带 SGLang 和 Megatron，不带 vLLM；NPU 扫描用的是 vLLM 镜像。在两侧都扫描的 44 个文件中，有 8 个带有按后端跳过的守卫 **[已核实守卫存在；实际跳过情况为推断]**。例如：

- `tests/utils/test_logprobs_from_logits_batch_invariant_on_gpu.py:18` 有 `pytest.importorskip("vllm")`，在 GPU 扫描中会被跳过。
- `tests/utils/test_profiler_markers.py:97` 需要 `torch_npu`，在 GPU 扫描中会被跳过。

## 4. 测试和源码中的 NPU 分支

### 4.1 源码中的 NPU 分支

- `verl/` 下 331 个 Python 文件中，有 38 个文件使用了 `torch.npu`、`torch_npu` 或昇腾专用的辅助函数，有 6 个文件直接调用 `is_torch_npu_available` **[已核实]**。
- 仓库用 pre-commit 钩子 `tests/special_sanity/check_device_api_usage.py` 禁止直接使用 `.cuda`、`cuda`、`nccl` 等写法，要求改用 `verl/utils/distributed/device.py`（`.pre-commit-config.yaml:45`）。这个检查对所有 PR 生效。

### 4.2 在 NPU 上被跳过的测试

| 位置 | 情况 | 引入时间 |
|---|---|---|
| `tests/checkpoint_engine/test_correctness_on_npu.py:85`（`test_kimi_checkpoint_engine`） | 无条件跳过，理由是 "temporary skip since our ci environment is not ready" | 2026-02-25 |
| `tests/checkpoint_engine/test_correctness_on_npu.py:133`（`test_mooncake_checkpoint_engine`） | 同上 | 2026-03-03 |
| `npu_unit_tests.yml:205` | `-k "not test_sender_accepts_strided_tensor"` 排除了 `tests/utils/test_bucketed_weight_transfer.py:107` 的一个用例 | 2026-07-16 的 #7066 |
| `tests/utils/kernel/linear_cross_entropy/test_linear_cross_entropy_on_gpu.py:49` | tilelang 后端只在 CUDA 和昇腾 950 上可用，A3 上跳过 | |
| `tests/plugin/test_p2p_contract_on_gpu.py:49,95,100,184` | 按 A2 或 A3 的 HCCS、RoCE 组网跳过部分用例 | |
| `tests/utils/test_bucketed_weight_transfer.py:354-356` | CUDA IPC 用例在 NPU 上跳过，因为 NPU 不支持 IPC | |

`test_correctness_on_npu.py` 共有 3 个测试，其中 2 个被跳过，实际只运行 `test_hccl_checkpoint_engine`。GPU 侧的 `test_correctness_on_gpu.py` 也有 2 个同样标注为 "temporary skip" 的测试（第 91、150 行），这一点两侧对等。

### 4.3 只在 NPU 上运行、但 CI 没有执行的测试

- `tests/utils/qat/test_qat_fp8_on_gpu.py:140-141` 是一个只在 NPU 上运行的用例，用来测试昇腾的算子溢出回退路径。但 `tests/utils/qat` 在 NPU 扫描中被整体排除。
- `tests/utils/kernel/linear_cross_entropy/test_linear_cross_entropy_on_gpu.py:135` 的用例只在 NPU 上运行，已包含在 2 卡任务中，覆盖正常。

### 4.4 为 NPU 单独维护的测试

| GPU 版本 | NPU 版本 |
|---|---|
| `tests/checkpoint_engine/test_correctness_on_gpu.py` | `tests/checkpoint_engine/test_correctness_on_npu.py` |
| `tests/utils/test_nvtx_profile.py` | `tests/utils/test_special_mstx_profile.py` |
| `tests/special_e2e/` | `tests/special_npu/` |

另外，`tests/models/test_engine.py:220` 的断言使用了 `check_dtype=False`。`model_ascend.yml:173` 的注释说明，等 NPU 上的 vLLM 版本满足要求后再恢复检查。也就是说，这个放宽在 GPU 上同样生效 **[已核实注释和代码；因果关系为推断]**。

## 5. `scripts/ascend_pytest.py` 与 NPU 测试基础设施

- **`scripts/ascend_pytest.py`**（2026-11-30 的 #8788 引入）：这是一个 pytest 的外层包装，在进程退出时直接调用 `os._exit()`，用来规避 torch_npu 2.10 的日志对象在解释器退出时析构导致的崩溃（文件第 14-32 行，指向 Ascend/pytorch 的 issue 5776）。文件注释写明，上游修复后会移除。GPU 侧直接使用 pytest，没有对应物。
- **覆盖率引导的 PR 测试选择**（2026-12-04 的 #8947 引入，晚于 v0.10.0）：
  - 每日 15:00 UTC，`coverage-collection-npu.yml` 以覆盖率模式运行 14 个昇腾工作流，生成“工作流到代码”的映射。
  - PR 触发时，`precision-test-npu.yml` 先用这份映射推荐工作流（`coverage_recommendation` 任务），再由 `scripts/ci/coverage/route_pr.py` 按路径规则取并集，决定运行哪些昇腾工作流。
  - `scripts/ci/coverage/` 下的 5 个 Python 文件的版权声明为 Huawei Technologies。
  - GPU 侧没有对应的代码覆盖率采集，也没有基于覆盖率的测试选择，各工作流使用各自的静态路径过滤。
- **NPU 专有的运行配置**：
  - `npu_unit_tests.yml:56-62` 设置了 `HCCL_HOST_SOCKET_PORT_RANGE`、`HCCL_NPU_SOCKET_PORT_RANGE`、`PYTHONFAULTHANDLER`、`VERL_USE_EXTERNAL_MODULES`。
  - 卡数通过环境变量 `VERL_TEST_N_GPUS_PER_NODE` 传入，有 8 个测试文件读取它。
- **依赖版本靠手工对齐**：NPU 任务手工安装 `nvidia-modelopt==0.44.0` 和 `peft==0.19.1`，注释写明是为了与 GPU CI 保持一致（`npu_unit_tests.yml:110-113`）。2026-10-23 的 #8336 说明，起因是 NPU 镜像里的 ModelOpt 版本比 GPU CI 新，导致测试失败。
- **uv 只服务于 GPU**：pre-commit 钩子 `tests/special_sanity/check_uv_gpu_only.py` 规定 uv 的调用必须限定在 GPU 分支内，昇腾相关的目录和脚本不得调用 uv（`.pre-commit-config.yaml:81`）。文件注释给出的理由是，`uv.lock` 只解析 CUDA 后端，无法提供 `vllm-ascend`、`sglang-ascend`、`mindspeed`。
- **fixture 与 conftest**：`tests/` 下没有 `conftest.py`，两侧都没有统一的 fixture 体系。

## 6. 历史

### 6.1 首次出现的时间

| 对象 | 首次提交 | PR |
|---|---|---|
| `.github/workflows/e2e_ascend.yml` | 2025-03-04 | #465 |
| `tests/special_npu` | 2025-06-12 | #1958 |
| `.github/workflows/gpu_unit_tests.yml` | 2025-06-12 | #1958 |
| `.github/workflows/npu_unit_tests.yml` | 2026-01-05 | #4626 |
| `tests/utils/test_check_ipc_version_support_on_npu.py`（第一个文件名带 npu 的测试文件） | 2026-01-30 | |
| `.github/workflows/model_ascend.yml` | 2026-01-30 | #5039 |
| `.github/workflows/vllm_ascend.yml` | 2026-04-09 | #5759 |
| `.github/workflows/sgl_ascend.yml` | 2026-04-28 | #6085 |
| `scripts/ascend_pytest.py` | 2026-11-30 | #8788 |
| `precision-test-npu.yml`、`coverage-collection-npu.yml`、`scripts/ci/coverage/` | 2026-12-04 | #8947 |

NPU 单元测试工作流比 GPU 单元测试工作流晚了约 7 个月，首次包含它的 release 是 v0.7.1。

### 6.2 各 release 的测试规模

| 版本 | `test_*.py` | 文件名带 npu 或 ascend 的测试文件 | `tests/special_npu` 文件数 | GPU 单元测试扫描文件数 | NPU 单元测试扫描文件数 | NPU 运行器标签（出现次数） | `npu_unit_tests.yml` |
|---|---|---|---|---|---|---|---|
| v0.4.0 | 52 | 0 | 0 | 无此工作流 | 无此工作流 | 无 | 否 |
| v0.5.0 | 72 | 0 | 4 | 21 | 无此工作流 | 无 | 否 |
| v0.6.0 | 96 | 0 | 6 | 27 | 无此工作流 | 无 | 否 |
| v0.6.1 | 97 | 0 | 6 | 29 | 无此工作流 | 无 | 否 |
| v0.7.0 | 96 | 0 | 8 | 31 | 无此工作流 | a2，4 个任务 | 否 |
| v0.7.1 | 117 | 2 | 11 | 39 | 33 | a2b3，14 个任务 | 是 |
| v0.8.0 | 136 | 3 | 13 | 40 | 34 | a3 14 个，a2b3 11 个 | 是 |
| v0.9.0 | 204 | 3 | 21 | 49 | 42 | a3 21 个，a2b3 15 个 | 是 |
| v0.9.1 | 229 | 5 | 20 | 51 | 45 | a3，33 个任务 | 是 |
| v0.10.0 | 281 | 6 | 23 | 62 | 48 | a3，34 个任务 | 是 |
| main | 300 | 7 | 33 | 59 | 46 | a3，39 个任务 | 是 |

扫描文件数用各 tag 上工作流里的忽略规则计算，脚本在 `scripts/tests/tag_trend.py`。v0.4.0 上还没有 `gpu_unit_tests.yml`，所以没有计算。

### 6.3 NPU 运行器的变化

- v0.7.0 使用 a2 标签。
- v0.7.1 起使用 `linux-aarch64-a2b3-8`。
- v0.8.0 到 v0.9.0 是 a3 和 a2b3 混用。
- 2026-09-18 的 #7743 把 `linux-aarch64-a2b3-8` 统一改成了 `linux-aarch64-a3-800i-8`，共替换 15 处。
- v0.9.1 之后，全部是 a3 标签。
- main 上 26 个文件名带 ascend 或 npu 的工作流，39 处 `runs-on` 全部是 a3 标签，没有 A2 运行器 **[已核实]**。另外两个 Ascend 工作流（`torchaudio_ascend.yml`、`schedule_doc_translate_ascend.yaml`）运行在 `ubuntu-latest` 上。
- A5 只出现在镜像构建工作流中：`docker-build-ascend-a5.yml`、`docker-build-ascend-sglang-a5.yml`。
- 2026-10-08 的 #8148 曾把一个夜间任务改回 A2，以避免 A3 上的内存溢出；次日 #8161 以 "A2 cluster is temporarily unavailable" 为由又改回 A3。

## 7. 差距清单（按影响程度排序）

### 影响高

1. **NPU CI 只在 A3 上运行，A2 没有任何仓库内测试。**
   - 证据：见 6.3。
   - 相关事实：文档仍然声明支持 A2（`docs/ascend_tutorial/en/get_start/install_guidance.rst:48,111`），A2 镜像仍在构建（`docker-build-ascend-a2.yml`）。
   - A2 是否在仓库之外有验证渠道，**[未能核实]**。
2. **单元测试的扫描规模，NPU 是 46 个文件，GPU 是 59 个。**
   - 在 GPU 扫描而不在 NPU 扫描的 15 个文件中，有 7 个属于通用逻辑：`tests/checkpoint_engine` 下 4 个，`test_ray_collectives.py` 和 `test_rvdz.py`，`test_optimizer_offload_and_load.py`。
   - 其中 `test_correctness_on_gpu.py` 和 `test_sharded_p2p_on_gpu.py` 的代码已经考虑了 NPU，只是没有被安排运行。
   - 证据：`npu_unit_tests.yml:146-157`。
3. **专属工作流和显式步骤存在缺口，NPU 少运行 9 个通用测试文件。**
   - 这些文件是：5 个需要 vllm 的 CPU 测试，`test_vllm_prefix_cache_versioning.py`，`test_vllm_rank_local_bake.py`，`test_sglang_score_centering.py`，`test_special_linear_cross_entropy_tp.py`。清单见 2.3。
   - 最近的一个例子是 2026-12-08 的 #8899，SGLang 的 score-centering 测试只加进了 GPU 工作流。
   - 证据：`vllm.yml:131-135,146-148,155,194,200`、`sgl.yml:145,176`、`gpu_unit_tests.yml:143`。
4. **`test_correctness_on_npu.py` 的 3 个测试中有 2 个从 2026 年 2、3 月起一直被跳过。**
   - 理由写的是 "temporary"。
   - 这两个测试的参数是 4 个训练进程加 12 个推理进程。当前运行器有 16 卡，卡数应该已经够用 **[推断]**，但跳过标记仍在。
   - 证据：`tests/checkpoint_engine/test_correctness_on_npu.py:85,133`。
5. **为昇腾 950 编写的测试没有 CI 运行器。**
   - `tests/utils/qat` 下 5 个文件和 `tests/utils/real_nvfp4` 下 2 个文件的跳过条件写明支持 "Ascend 950 NPU"。
   - main 上没有 A5 的测试运行器。
   - 证据：`tests/utils/qat/test_qat_fp8_on_gpu.py:42`、`npu_unit_tests.yml:146-147`。

### 影响中

6. **NPU 单元测试没有 push 触发，路径规则也不包含依赖文件。**
   - `npu_unit_tests.yml` 只能被调用，直接推送到 main 的提交不会触发它。
   - GPU 的路径规则包含 `pyproject.toml` 和 `uv.lock`；NPU 的路径规则不包含任何依赖文件。
   - 证据：`npu_unit_tests.yml:37`、`gpu_unit_tests.yml:72-73`、`scripts/ci/coverage/pr_paths.json`。
7. **两侧扫描使用的后端环境不同，带后端守卫的测试会在其中一侧被跳过。**
   - 见第 3 节末尾。
   - 实际跳过的数量 **[未能核实]**。
8. **NPU 测试依赖的版本靠手工对齐 GPU。**
   - 见第 5 节。
   - #8336 是一次因此阻塞 NPU CI 的实例。
9. **通用文档没有覆盖 NPU 单元测试。**
   - `tests/README.md:26-28` 只列出了 `cpu_unit_tests.yml` 和 `gpu_unit_tests.yml`。
   - `tests/README.md:17` 也没有提到 `*_on_npu.py`。
   - `docs/ascend_tutorial/*/contribution_guide/ascend_ci_guide.rst:94` 仍以 `linux-aarch64-a2-4` 作为运行器标签示例，与 main 上的 a3 标签不一致。

### 影响低

10. **两个 NPU 脚本没有接入任何工作流。** `tests/special_npu/run_vllm_pd_st.sh` 和 `run_gspo_qwen3_30b_megatron_npu_multinode.sh`。
11. **NPU 需要 `scripts/ascend_pytest.py` 来规避 torch_npu 2.10 的退出崩溃。** 这是 NPU 测试环境的一个已知问题。
12. **`test_sender_accepts_strided_tensor` 在 NPU 上被排除。** `npu_unit_tests.yml:205`。
13. **`test_engine.py` 的断言不检查数据类型。** 见 4.4。

### 两侧对等或 NPU 领先的方面

- 以下测试在两侧都有对应入口：
  - agent loop 测试
  - 奖励模型测试的 4 个文件
  - FSDP 和 FSDP2 的 checkpoint 测试
  - ulysses 测试
  - `test_engine.py`
  - `test_model_forward_fused.py`
  - `test_transformer.py`
  - VeOmni 的专家导出测试
  - Megatron KL 的张量并行测试
- NPU 领先的地方：
  - 覆盖率引导的 PR 测试选择和每日覆盖率采集，GPU 没有。
  - 统一的 profiler 输出检查脚本 `tests/utils/test_check_profiler_output.py`，目前只接入了 `e2e_ascend.yml:137`；GPU 工作流用的是临时写法（`e2e_ppo_trainer_megatron_sglang.yml:156-164`）。
  - 运行器的卡数更细，有 2、4、8、16 卡，因此 `run_all.sh` 可以按 2 卡和 4 卡分别运行。
- 对所有 PR 生效的两项检查保护了 NPU：设备接口用法检查和 uv 仅限 GPU 的检查。
- 22 个测试文件在两侧都没有被 CI 引用，这是共同缺口。

## 8. 未能核实的事项

- 各测试在真实 GPU 和 NPU 上的实际运行结果和跳过数量。
- A2 和 A5 是否在仓库之外有测试渠道。
- NPU CI 镜像内 pytest 的版本。
- 22 个未被引用的测试文件是否通过其他方式运行。
- 5 个需要 vllm 的 CPU 测试在 NPU 镜像里能否通过。
- `tests/special_npu` 下端到端脚本的通过率，属于 nightly 流水线的调研范围。
