# 模型、算法、训练后端、推理引擎与功能支持对比（GPU vs 昇腾 NPU）

> 对应报告：主报告 [3.7 模型、算法、后端与功能支持](../verl-npu-gpu-gap-report.md#37-模型算法后端与功能支持)

- 调研对象：`verl-project/verl` main @ `45a81b6e`（2026-12-22），本地克隆 `repos/verl-upstream`，只读。
- 调研日期：2026-12-22。
- 证据等级：**已核实**（能定位到 `路径:行号`、工作流名或提交号）；**推断**（由多处事实推出，未直接验证）；**未能核实**（本地无法确认）。
- “GPU CI 验证”指 `.github/workflows/` 中由 `pull_request` / `push` 触发的工作流实际执行的步骤；“NPU CI 验证”指 `*_ascend.yml`、`nightly_ascend*.yml`、`e2e_ascend.yml`、`npu_unit_tests.yml` 等实际执行的步骤。“文档声明”只表示支持表或教程写明支持，不代表有 CI 验证。

---

## 目录

- [1. 结论速览](#1-结论速览)
- [2. NPU 模型与算法支持表（问题 1）](#2-npu-模型与算法支持表问题-1)
- [3. GPU 侧的验证范围（问题 2）](#3-gpu-侧的验证范围问题-2)
  - [3.1 训练后端的注册声明（已核实）](#31-训练后端的注册声明已核实)
  - [3.2 GPU CI 实际执行的端到端测试（已核实）](#32-gpu-ci-实际执行的端到端测试已核实)
  - [3.3 GPU CI 使用的模型（已核实）](#33-gpu-ci-使用的模型已核实)
  - [3.4 GPU 侧的算法示例（已核实，仅表示有示例脚本）](#34-gpu-侧的算法示例已核实仅表示有示例脚本)
- [4. 两侧差集（问题 3）](#4-两侧差集问题-3)
  - [4.1 训练后端](#41-训练后端)
  - [4.2 推理引擎](#42-推理引擎)
  - [4.3 算法](#43-算法)
  - [4.4 模型](#44-模型)
- [5. 功能层面核对（问题 4）](#5-功能层面核对问题-4)
- [6. 平台抽象层对比（问题 5）](#6-平台抽象层对比问题-5)
- [7. 差距清单（按影响程度排序）](#7-差距清单按影响程度排序)
- [8. 对等项和 NPU 领先项](#8-对等项和-npu-领先项)
- [9. 未能核实项](#9-未能核实项)

## 1. 结论速览

1. **训练后端基本对等，但有两处代码层面的不对等。** FSDP/FSDP2、Megatron（NPU 上由 MindSpeed 引擎实现）、VeOmni 在注册表中都声明支持 `npu`，且两侧都有端到端 CI。torchtitan 在注册表中声明支持 `npu`，但没有任何 NPU CI、示例或支持表条目；automodel 只注册了 `cuda`，NPU 上不可用。
2. **推理引擎：vLLM、SGLang 两侧都有验证，TRT-LLM 只有 NVIDIA。** NPU 上 vLLM 的 sleep level 2 不可用，vLLM PD 只支持 mooncake 传输后端，SGLang PD 被显式断言为“未在 NPU 上验证”。
3. **RL 中的 LoRA 在 NPU CI 里被注释掉。** GPU 有 GRPO LoRA、LoRA checkpoint 合并、Megatron-Bridge LoRA、VLM LoRA 四类端到端测试；NPU 对应工作流中的这些步骤全部以注释形式存在，只保留了 SFT LoRA 和单元级的 LoRA merge 测试。
4. **低精度能力差距最大，且当前主分支上有一处已记录的回归。** FP8 rollout 和 NVFP4 QAT 只有 GPU CI；NPU 侧只有 MXFP8 示例（标注仅 950 系列），没有 NPU CI。该示例文件自带说明：PR #8287（2026-10-19）之后主分支权重同步出现 shape mismatch，需要回退到指定提交才能运行，这条说明在 HEAD 上仍然存在。
5. **NPU 支持表标称 A2 的条目没有 CI 证据。** 支持表 45 条中 34 条标称支持 Atlas A2，但全部 NPU CI runner 都是 A3 标签（`.yml` 中 40 处 `linux-aarch64-a3-*`，0 处 A2）。
6. **NPU 在模型规模和多机验证上领先于 GPU 的公开 CI。** NPU nightly 使用 8B 到 35B 的真实权重模型和多机 MoE 变体；GPU 公开 CI 以 0.5B 到 2B 的小模型为主，最大的 30B-A3B 是随机权重的 dummy 模型。
7. **NPU 有独有的后端、文档和工具。** MindSpeed 引擎、FSDPTurbo 后端、HCCL 和 HIXL 权重同步引擎、覆盖率采集、精度对齐文档只存在于 NPU 侧。

---

## 2. NPU 模型与算法支持表（问题 1）

**已核实。** 文件：`docs/ascend_tutorial/zh/model_support/model_and_algorithm_support.md`，页首标注 “Last updated: 09/21/2026”（第 3 行），最近一次修改提交为 2026-12-04 的 `b4f52505`。

| 项目 | 结果 | 证据 |
|---|---|---|
| 条目数 | RL 表 45 条（编号 1 到 47，缺 17 和 24）；SFT 表 2 条 | 文件第 9 到 53 行、第 59 到 60 行 |
| 模型 | 25 个，其中 Qwen 系列 21 个，另有 DeepSeek-V3、DeepSeek-V4-Flash、GLM-5.2 | 同上 |
| 算法 | GRPO 24 条、DAPO 14 条、PPO 1 条、SAPO 1 条、GSPO 1 条、One-Step-Off-Policy 1 条、fully_async 2 条、mxfp8 变体 1 条；SFT 表为 SFT-PEFT 和 ReTool-SFT | 同上 |
| 训练后端 | FSDP 16、FSDP2 14、Megatron 9、VeOmni 3、MindSpeed-llm 2、FSDPTurbo 1 | 同上 |
| 推理引擎 | vllm 42 条、sglang 3 条 | 同上 |
| 脚本所在仓库 | 主仓 `examples/` 25 条、`verl-project/verl-recipe` 16 条、`verl-project/verl-ascend-recipe` 4 条 | 各行 “shell location” 列 |
| Usage Guide | 只有 2 条有链接（第 37、39 行），其余为 “-” | 同上 |
| 镜像链接 | 45 条全部为 “-” | 同上 |
| 中英文一致性 | 中英文各 47 行，除硬件列的语言外逐格一致 | `en/model_support/model_and_algorithm_support.md` |

**硬件代际分布（已核实）。**

| 硬件 | 条数 | 编号 |
|---|---|---|
| Atlas A2 和 A3 | 29 | 1、3、4、6 到 11、15、16、18 到 23、25、26、28 到 36、38 |
| 仅 Atlas A2 | 5 | 2、5、12、13、14 |
| 仅 Atlas A3 | 9 | 37、39 到 43、45、46、47 |
| Ascend 950PR 和 950DT（代码中记为 A5） | 2 | 27、44 |

仅 A3 的条目覆盖了全部 VeOmni（40 到 42）、MindSpeed-llm（43）、FSDPTurbo（45）和 Qwen3.5-122B-A10B Megatron（37）。

**支持表与仓库其他部分不一致的地方（已核实）。**

- **MXFP8 条目指向的脚本自述在主分支不可用。** 第 27 行把 “GRPO (mxfp8)” 链接到 `examples/ascend_extras/low_precision/run_qwen3_30b_mxfp8_megatron.sh`，而该脚本第 4 到 13 行写明：已验证基线是提交 `18eb23dd`，提交 `8f016846`（PR #8287）移除了原有的 Ascend MXFP8 权重重载支持，主分支在第一次权重同步时出现 shape mismatch，临时办法是回退到该基线提交。这段说明在 HEAD 上仍然存在。时间线：PR #8287 于 2026-10-19 合入（60 个文件变更）；2026-11-02 的 PR #8404（`6dcc6e4d`）加入带此说明的示例；2026-12-10 的 PR #9109（`03b3027d`）标题为 “support compressed-tensors MXFP8 on Ascend” 并新增了 `run_qwen3_30b_a3b_megatron.sh`。
- **CI 实际验证但未列入支持表的模型**：Moonlight-16B-A3B（`nightly_ascend.yml` 中的 `run_dapo_moonlight-16b_megatron_npu.sh`）、Kimi-K3 变体、GLM-5.2 Top16 变体（两个多机 nightly）。
- **支持表中 16 条指向 `verl-recipe`（GPU recipe 仓库）里的 `_npu.sh` 脚本**，而不是 `verl-ascend-recipe`。

**中英文教程整体情况（已核实）。** `docs/ascend_tutorial/zh` 有 26 个文件，`en` 有 27 个；文件集合只差英文多出的 `dev_guide/precision_analysis/precision_debugger.md`，各文件行数基本一致。

---

## 3. GPU 侧的验证范围（问题 2）

### 3.1 训练后端的注册声明（已核实）

| 后端 | 注册的 device | 模型类型 | 证据 |
|---|---|---|---|
| fsdp 和 fsdp2 | cuda、npu | language_model、value_model | `verl/workers/engine/fsdp/transformer_impl.py:1129`、`:1470` |
| fsdp_turbo | cuda、npu | language_model | `verl/workers/engine/fsdp/fsdp_turbo_impl.py:25` |
| megatron（通用实现） | 未限定 | language_model、value_model | `verl/workers/engine/megatron/transformer_impl.py:1242`、`:1608` |
| megatron 在 NPU 上的实现（MindSpeed 引擎） | npu | language_model、value_model | `verl/workers/engine/mindspeed/transformer_impl.py:56`、`:90` |
| veomni | cuda、npu | language_model、value_model | `verl/workers/engine/veomni/transformer_impl.py:978`、`:1059` |
| torchtitan | cuda、npu | language_model | `verl/workers/engine/torchtitan/transformer_impl.py:764` |
| automodel | 仅 cuda | language_model | `verl/workers/engine/automodel/transformer_impl.py:474` |

### 3.2 GPU CI 实际执行的端到端测试（已核实）

GPU 端到端工作流运行在 Volcengine 弹性机上的 8 卡 NVIDIA L20（`needs.setup.outputs.runner-label || 'L20x8'`，例如 `e2e_ppo_trainer_megatron_vllm.yml:122`），由 `pull_request` 和 `push` 到 main 触发。

| 工作流 | 后端组合 | 执行的测试步骤 |
|---|---|---|
| `e2e_ppo_trainer_megatron_vllm.yml` | Megatron 和 vLLM | DeepSeek-Coder-1.3B 三维并行加重载保存（2 步）、Megatron-Bridge LoRA 加恢复（2 步）、Qwen3 学习率调度、FP8 rollout、PPO Megatron-FSDP（第 148 到 216 行） |
| `e2e_ppo_trainer_megatron_vllm_2.yml` | Megatron 和 vLLM；FSDP 和 vLLM | MoE 融合算子、FP8 rollout、Megatron LoRA（Qwen3-30B-A3B dummy 模型）、FSDP 函数奖励训练加验证保存、恢复、FSDP checkpoint 合并、DDP 加 FSDP、FSDP2、GRPO、LoRA 三组、LoRA 合并、VLM 的 GRPO、PPO、LoRA（第 146 到 338 行） |
| `e2e_ppo_trainer_megatron_sglang.yml` | Megatron 和 SGLang | DeepSeek-Coder 两组、profiling、Qwen3 学习率调度、FP8 rollout（第 146 到 203 行） |
| `e2e_ppo_trainer_megatron_sglang_2.yml` | Megatron 和 SGLang；FSDP 和 SGLang | 函数奖励训练加保存、VLM 两组、Qwen3.5 torch 融合算子、Qwen3.5 Triton 融合算子（第 146 到 200 行） |
| `e2e_ppo_trainer_veomni_vllm.yml` | VeOmni 和 vLLM | GSM8K（FSDP_SIZE=4，USP=2）、GEO3K VLM、非融合专家导出（第 144 到 152 行） |
| `e2e_ppo_trainer_torchtitan_vllm.yml` | TorchTitan 和 vLLM | GSM8K（第 120 行） |
| `e2e_ppo_grpo_trainer_trtllm.yml` | Megatron 或 FSDP 和 TRT-LLM | TRT-LLM pytest、Qwen2.5-0.5B、Qwen3-VL-2B（第 151 到 261 行） |
| `e2e_sft_llm.yml` | SFT | rmpad、序列并行、序列并行加 Liger、LoRA、恢复、跨引擎对照（含 TileLang TP、SP、CP）（第 123 到 144 行） |
| `e2e_sft_vlm.yml` | SFT VLM | Qwen3-VL-2B 跨引擎（第 125 行） |
| `e2e_v1_separate_async.yml` | V1 separate async | FSDP2、Megatron（第 122、154 行） |
| `e2e_v1_separate_async_opd.yml` | V1 separate async 加多教师 OPD | 第 111 行 |
| `model.yml`、`vllm.yml`、`sgl.yml`、`reward_model_vllm.yml`、`reward_model_sglang.yml` | 模型与 rollout 单元和集成测试 | 见第 5 节 |

另有 `e2e_ppo_trainer_megatron_vllm_rocm.yml`（AMD MI300）和两个 TPU 工作流，不属于本次 GPU 与 NPU 对比。

### 3.3 GPU CI 使用的模型（已核实）

脚本默认模型为 Qwen2.5-0.5B 或 Qwen2.5-0.5B-Instruct（`tests/special_e2e/ppo_trainer/run_function_reward.sh` 等）。工作流中显式设置的模型只有 Qwen3-0.6B、Qwen3.5-2B、deepseek-coder-1.3b-instruct、Qwen3-VL-2B-Instruct，以及 Qwen3-30B-A3B-Instruct-2507 的随机权重 dummy 模型（`USE_DUMMY_MODEL=True`，`e2e_ppo_trainer_megatron_vllm_2.yml:151`）。

### 3.4 GPU 侧的算法示例（已核实，仅表示有示例脚本）

`examples/` 下共 132 个 shell 脚本，覆盖的算法目录有：grpo、ppo、gspo、sapo、dppo、cispo、gdpo、gmpo、gpg、remax、rloo、reinforce_plus_plus、on_policy_distillation、otb、rollout_correction、router_replay、mxfp8、mxfp4、real_nvfp4、mtp_trainer、muon、sft、tuning（LoRA 与 scaling）。这些示例不等于经过 CI 验证。

---

## 4. 两侧差集（问题 3）

### 4.1 训练后端

| 后端 | GPU CI | NPU CI | NPU 支持表 | 结论 |
|---|---|---|---|---|
| FSDP 和 FSDP2 | 有 | 有（`e2e_ascend.yml`、`model_ascend.yml`、`nightly_ascend.yml`、`e2e_ppo_trainer_megatron_vllm_2_ascend.yml`） | 30 条 | 对等 |
| Megatron | 有 | 有（`*_megatron_vllm_ascend.yml`、`*_megatron_sglang_ascend.yml`、`nightly_ascend.yml`） | 9 条 | 对等 |
| VeOmni | 有 | 有（`e2e_ppo_trainer_veomni_vllm_ascend.yml`、`run_grpo_qwen3_30b_veomni_fsdp.sh`） | 3 条，仅 A3 | 对等 |
| TorchTitan | 有（PPO 和 SFT） | 无 | 无 | 差距：代码声明支持 `npu` 但没有验证 |
| Automodel | 仅注册，CI 中未启用 | 不可用 | 无 | 代码层面不对等，两侧都没有 CI |
| MindSpeed 引擎（Megatron 的 NPU 实现） | 不适用 | 有（`e2e_ascend.yml` 第 142 到 153 行） | 2 条 | NPU 独有 |
| FSDPTurbo | 无 CI（注册声明支持 cuda） | 有（`e2e_ascend.yml` 的 `run_qwen3_5_2b_fsdp_turbo.sh`、`nightly_ascend.yml` 第 385 行起、Kimi-K3 多机 nightly） | 1 条，仅 A3 | NPU 领先 |

### 4.2 推理引擎

| 引擎或能力 | GPU CI | NPU | 结论 |
|---|---|---|---|
| vLLM | 有 | 有，多个工作流 | 对等 |
| SGLang | 有 | 有（`sgl_ascend.yml`、`e2e_ppo_trainer_megatron_sglang_ascend.yml` 等） | 对等 |
| TRT-LLM | 有（`e2e_ppo_grpo_trainer_trtllm.yml`） | 无 | 差距；TRT-LLM 是 NVIDIA 的引擎，属于生态差异 |
| vLLM sleep level 2 | 默认使用 | 固定为 level 1（`verl/workers/rollout/vllm/vllm_rollout.py:44-45`，注释写明 vllm-ascend 暂不支持 level 2） | 差距 |
| vLLM PD 分离 | 无端到端 CI | 只支持 mooncake 传输后端（`verl/workers/rollout/vllm/vllm_pd_replica.py:114-119`） | 两侧都缺 CI |
| SGLang PD 分离 | 无端到端 CI | 显式断言 “PD on NPU not validated”（`verl/workers/rollout/sglang/sglang_pd_replica.py:99`） | NPU 明确受限 |

### 4.3 算法

| 类别 | 内容 |
|---|---|
| 两侧都有证据 | GRPO、DAPO、PPO、GSPO、SAPO、fully async（GPU 在 `verl-recipe`，NPU 在支持表第 26、32 行）、One-Step-Off-Policy、SFT、LoRA SFT |
| GPU 有 CI、NPU 无对应工作流 | On-Policy Distillation（`e2e_v1_separate_async_opd.yml`）、VLM SFT（`e2e_sft_vlm.yml`）、V1 colocate_async 加 disRM（`reward_model_vllm.yml:131`） |
| GPU 有示例、NPU 支持表未列 | CISPO、DPPO、GDPO、GMPo、GPG、ReMax、RLOO、Reinforce++、OTB、Router Replay、Muon、MTP。其中 DPPO、OPD、Reinforce++ 在 `verl-ascend-recipe` 仓库有同名目录，运行状态由 recipe 调研线核实 |
| NPU 支持表列出、GPU 示例目录中没有同名项 | ReTool-SFT（GPU 的 `verl-recipe` 有 `retool` 目录） |

### 4.4 模型

- **NPU 支持表列出而 GPU 公开 CI 未运行的大模型**（文档声明）：Qwen3-235B-A22B（256K 上下文）、Qwen3.5-122B-A10B、DeepSeek-V3 671B、GLM-5.2 753B（`examples/ascend_extras/grpo_trainer/run_glm5_2_megatron.sh` 第 5 行要求 32 节点）。
- **GPU 示例中出现而 NPU 支持表和 CI 都没有的模型**：gpt-oss-20b、MiniCPM-o-2.6、GLM-4.1V-9B-Thinking、Gemma、Seed-OSS-36B、Qwen3.5-397B-A17B、Qwen3-VL-32B、Qwen2.5-72B、DeepSeek-V4-Pro。这只是缺少 NPU 验证证据，不等于不支持（**推断**，因为示例脚本是通用脚本）。
- **NPU CI 验证的真实权重模型**：Qwen3-8B、Qwen3-30B-A3B-Instruct-2507、Qwen3.5-35B-A3B、Qwen3-VL-8B-Instruct、Moonlight-16B-A3B；多机 nightly 使用的是裁剪或变体模型（`Kimi-K3-expert16-top8-100B`，93 层；GLM-5.2 Top16-experts，见 `nightly_kimi_k3_multinode.yml:29、35` 和 `nightly_ascend_glm52_top16_experts_multinode.yml:1`）。
- **PR 阶段端到端用例覆盖的模型系列两侧持平**。按实际加载权重的模型统计，GPU 和 NPU 各覆盖 8 个系列。GPU 独有 Qwen2.5-VL，NPU 独有 Qwen3.5-MoE。GPU 除上面列出的模型外，还在 TRT-LLM 工作流和 checkpoint engine 测试里使用 Qwen3-8B、Qwen2.5-VL-7B 的真实权重。逐项清单见 [pr-pipeline.md](pr-pipeline.md) 4.6 节。

---

## 5. 功能层面核对（问题 4）

| 功能 | GPU CI | NPU 的实际情况 | 证据 | 结论 |
|---|---|---|---|---|
| SFT LoRA 与恢复 | 有 | 有 | `e2e_sft_llm_ascend.yml:147-155` | 对等 |
| RL 中的 LoRA | 有 4 类 | 对应步骤被注释掉，只有单元级 `tests/utils/test_fsdp_lora_merge.py` | `e2e_ppo_trainer_megatron_vllm_2_ascend.yml:140-155`、`:243-252`；`npu_unit_tests.yml:75` | 差距 |
| 多模态 RL | 有（VLM GRPO、PPO、LoRA） | 有 VLM GRPO 和 PPO，缺 VLM LoRA | `e2e_ppo_trainer_megatron_vllm_2_ascend.yml:225-234` | 基本对等 |
| 多模态 SFT | 有（`e2e_sft_vlm.yml`） | 无对应工作流 | `e2e_sft_vlm.yml:125` | 差距 |
| 多轮、工具调用、Agent Loop | 有 | 有，vLLM 和 SGLang 两侧都有 agent loop 测试，另有 SFT 多轮对照测试 | `vllm_ascend.yml:112`、`:186`；`sgl_ascend.yml:115-124`；`e2e_sft_llm_ascend.yml:157` | 对等 |
| 奖励模型 | 5 步 | 4 步，缺 V1 colocate_async 加 disRM | `reward_model_vllm.yml:118-131`；`reward_model_vllm_ascend.yml:108-120` | 差距（1 步） |
| 异步 rollout | async 加 agent loop、Continuous Token、KV cache 失效、score centering | async 加 agent loop；缺 Continuous Token、salted KV cache、score centering | `vllm.yml:140-156`；`vllm_ascend.yml:112`；`sgl.yml:142` | 差距（3 项） |
| V1 separate async | FSDP2 和 Megatron | FSDP2 和 Megatron，入口在 `pr_paths.json` 中 | `e2e_v1_separate_async_ascend.yml:85`、`:157` | 对等 |
| MoE 专家并行 | dummy 模型，含 FP8 和 LoRA merge 变体 | MindSpeed MoE（EP=2，dummy 模型）和 Moonlight-16B 多机 nightly | `e2e_ascend.yml:149-153`；`run_qwen3_30b_grpo_mindspeed.sh` | 基本对等，变体更少 |
| FP8 rollout | 有 | 无 | `e2e_ppo_trainer_megatron_vllm.yml:208` | 差距 |
| QAT 算子 | FP8、FP4、NVFP4 | FP8 和 FP4 有 NPU 的 TileLang 实现，NVFP4 只接受 CUDA 张量 | `verl/workers/qat/kernel/fp8.py:46-50`；`fp4.py:42-46`；`nvfp4.py:212` | NVFP4 是差距 |
| MXFP8 | 无 CI | 仅示例，标注 950 系列，无 CI，且主分支上有已记录的回归 | `run_qwen3_30b_mxfp8_megatron.sh:4-13` | 差距 |
| Liger Kernel | SFT 中有一步 | 无；开启 `use_liger` 时会跳过 FSDP 的 NPU 补丁 | `e2e_sft_llm.yml:131`；`verl/workers/engine/fsdp/utils/fsdp_utils.py:1249-1251` | 差距 |
| TileLang 和 Triton 融合算子 | SFT 和 SGLang VLM 中有 | 无对应步骤；线性交叉熵算子本身支持 NPU | `e2e_sft_llm.yml:144`；`verl/workers/kernel/linear_cross_entropy/__init__.py:108-112` | 差距（CI） |
| 分布式 checkpoint | 大部分步骤设为 `USE_DIST_CKPT=False` | 同样设为 False | `e2e_ppo_trainer_megatron_vllm_2.yml:157`；`e2e_ascend.yml:145` | 对等（两侧都缺验证） |
| 权重同步引擎 | naive、nccl、nixl、mooncake、sharded_p2p 等 | naive、hccl、mooncake、kimi、sharded_p2p（HIXL）；Ascend 950 上设备内存注册失败时回退到主机内存 | `verl/checkpoint_engine/README.md` 支持表；`verl/checkpoint_engine/__init__.py`；`sharded_p2p_checkpoint_engine.py:434-438`、`:481-492` | 基本对等 |
| 投机解码（MTP） | 有 `mtp_trainer` 示例 | Megatron 版本不低于 0.16 时对 NPU 打 MTP 推理补丁 | `verl/workers/engine/megatron/transformer_impl.py:244-247` | 未能核实 NPU CI |
| Profiler | nsys（仅 CUDA）和 torch profiler | 有 NPU 专用 profiler，并在 CI 中校验输出 | `verl/trainer/main_ppo.py:91-96`；`e2e_ascend.yml:135-138` | 对等，工具不同 |
| 确定性模式 | 通用实现 | 额外设置 `HCCL_DETERMINISTIC` 和 `CLOSE_MATMUL_K_SHIFT` | `verl/utils/distributed/determinism.py:48-51` | 对等 |
| NUMA 绑核 | 有 | 跳过，代码注释说明 CI 镜像缺少 `libnuma` | `verl/utils/distributed/distributed.py:36-39` | 差距 |
| Attention padding | 使用 flash-attn 的实现 | 使用纯 PyTorch 实现 | `verl/utils/tensor/padding.py:138-141` | 实现不同，性能影响未能核实 |
| Qwen3.5 线性注意力算子（VeOmni 后端） | 可用 FLA 和 FlashQLA | 文档写明 Qwen3.5 没有 NPU 后端 | `verl/workers/config/engine.py:439-453` | 差距（仅 VeOmni 后端） |
| 音频模型 SFT | 无 | 有 Qwen3-ASR 相关步骤和 `torchaudio_ascend.yml` | `e2e_sft_llm_ascend.yml:96-107` | NPU 独有 |

**NPU 专用的算子补丁（已核实）。**

- FSDP 后端：`verl/workers/engine/fsdp/models/npu_patch.py` 为 9 个模型家族（qwen2、qwen2_5_vl、qwen3、qwen3_moe、qwen3_vl、qwen3_vl_moe、qwen3_next、qwen3_5、qwen3_5_moe）替换 Hugging Face 的 forward 实现（第 544 到 554 行）。其中 Qwen3-Next 的一个变通办法要求 Transformers 版本精确等于 5.10.4，并对 Hugging Face 源码做哈希校验（第 405 到 431 行）。
- vLLM rollout：`verl/workers/rollout/vllm/patch/npu_patch.py` 在导入时自动应用（`verl/workers/rollout/vllm/__init__.py:17-21`），内容包括 DeepSeek-V4 权重名转换、vLLM 0.30 的调度和 RoPE 补丁、GLM-5.2 的 RMSNorm 补丁。
- 这些补丁依赖 Transformers 和 vLLM 的内部实现，上游版本变化时需要同步维护（**推断**；第 2 节的 MXFP8 回归是一个实例）。

---

## 6. 平台抽象层对比（问题 5）

**已核实。** 基类 `verl/plugin/platform/platform_base.py` 声明 38 个方法。`PlatformNPU` 覆写 29 个，`PlatformCUDA` 覆写 27 个，`PlatformROCm` 继承 `PlatformCUDA` 并覆写 4 个。

| 项目 | PlatformNPU | PlatformCUDA | 影响 |
|---|---|---|---|
| `nvtx_range` | 空操作，只写 debug 日志（`platform_npu.py:239-243`） | 调用 `torch.cuda.nvtx.range`（`platform_cuda.py:177-180`） | 线性交叉熵算子中的范围标注在 NPU 上不生效 |
| `profiler_start`、`profiler_stop` | 空操作（`platform_npu.py:245-249`） | 调用 `torch.cuda.profiler`（`platform_cuda.py:182-185`） | NPU 使用自己的 profiler 路径（`mstx_profile.py`） |
| `cudart()` | 返回 `None`（`platform_npu.py:255-256`） | 返回 `torch.cuda.cudart()` | 仓库内目前没有调用方，暂无影响 |
| `get_collective_module` | 未覆写，基类返回 `None`（`platform_base.py:293-298`） | 返回 `cupy.cuda.nccl`（`platform_cuda.py:158-164`） | NPU 使用 `PyHcclCommunicator`（`verl/utils/distributed/distributed.py:149-152`） |
| `is_ipc_supported` | 取决于驱动、CANN 版本或 A5 硬件（`platform_npu.py:175-189`） | 固定返回 `True`（`platform_cuda.py:139-141`） | NPU 上 IPC 权重共享需要满足版本条件 |
| 通信后端 | `hccl`，可切换为 `flagcx`（`platform_npu.py:129-130`） | `nccl`，可切换为 `flagcx` | 对等 |
| 点对点传输后端 | `hixl`（`platform_npu.py:195-196`） | `nixl`（`platform_cuda.py:170-171`） | 各有实现 |
| 主机内存分配 | A2 和 A3 使用 pinned 内存，Ascend 950 使用普通 malloc（`platform_npu.py:214-233`） | 基类默认 | NPU 需要按代际区分 |
| Ray 资源名 | `NPU`（`platform_npu.py:139-143`） | `GPU` | 对等 |
| NPU 额外覆写 | `get_ray_init_kwargs`、`alloc_p2p_device`、`alloc_pinned_host` | 无 | NPU 特有需求 |

没有发现 NPU 上抛出 `NotImplementedError` 的方法。

---

## 7. 差距清单（按影响程度排序）

| 序号 | 差距 | 证据 | 证据等级 |
|---|---|---|---|
| 1 | RL 中的 LoRA 在 NPU CI 中未启用：GRPO LoRA、LoRA 合并、Megatron LoRA、VLM LoRA 均无端到端验证 | `e2e_ppo_trainer_megatron_vllm_2_ascend.yml:140-155`、`:243-252`；GPU 对应 `e2e_ppo_trainer_megatron_vllm_2.yml:272-289`、`:338`，`e2e_ppo_trainer_megatron_vllm.yml:162-171` | 已核实 |
| 2 | 低精度：FP8 rollout 和 NVFP4 QAT 没有 NPU 支持；MXFP8 没有 NPU CI，且主分支上存在已记录的回归说明 | `e2e_ppo_trainer_megatron_vllm.yml:208`；`verl/workers/qat/kernel/nvfp4.py:212`；`run_qwen3_30b_mxfp8_megatron.sh:4-13` | 已核实（回归是否已由 PR #9109 修复未能核实） |
| 3 | A2 支持只有文档声明，没有 CI：34 条标称 A2，CI runner 全部是 A3 | 支持表硬件列；`.github/workflows/*.yml` 中 40 处 `linux-aarch64-a3-*`，0 处 A2，例如 `nightly_ascend.yml:54`、`e2e_ascend.yml:62` | 已核实 |
| 4 | TorchTitan 后端声明支持 NPU 但没有任何验证、示例或文档 | `verl/workers/engine/torchtitan/transformer_impl.py:764`；NPU 工作流和 `tests/special_npu` 中无 torchtitan | 已核实 |
| 5 | 融合算子相关的 CI 缺失：Liger、TileLang 和 Triton 融合算子、Qwen3.5 融合算子测试 | `e2e_sft_llm.yml:131`、`:144`；`e2e_ppo_trainer_megatron_sglang_2.yml:190-200` | 已核实 |
| 6 | 推理引擎受限：TRT-LLM 不可用；vLLM sleep level 2 不可用；SGLang PD 未验证；vLLM PD 只支持 mooncake | `vllm_rollout.py:44-45`；`sglang_pd_replica.py:99`；`vllm_pd_replica.py:114-119` | 已核实 |
| 7 | 部分 vLLM 和 SGLang 特性没有 NPU 的 PR 级测试：Continuous Token、salted KV cache、score centering | `vllm.yml:143`、`:152`、`:156`；`sgl.yml:142` | 已核实 |
| 8 | GPU 独有的工作流在 NPU 上没有对应：VLM SFT、OPD、V1 colocate_async 加 disRM、SGLang VLM 端到端 | `e2e_sft_vlm.yml`；`e2e_v1_separate_async_opd.yml`；`reward_model_vllm.yml:131`；`e2e_ppo_trainer_megatron_sglang_2.yml:180` | 已核实 |
| 9 | Automodel 后端只注册 CUDA | `verl/workers/engine/automodel/transformer_impl.py:474` | 已核实（GPU CI 也未启用，影响有限） |
| 10 | NUMA 绑核在 NPU 上被跳过 | `verl/utils/distributed/distributed.py:36-39` | 已核实（性能影响未能核实） |
| 11 | VeOmni 后端的 Qwen3.5 线性注意力算子没有 NPU 实现 | `verl/workers/config/engine.py:439-453` | 已核实 |
| 12 | 支持表质量：更新于 2026-09-21；缺 17、24 两个编号；镜像链接全空；Usage Guide 只有 2 条；CI 验证的 Moonlight-16B、Kimi-K3、GLM-5.2 未收录；MXFP8 行与脚本自述矛盾 | `model_and_algorithm_support.md:3` 及各行 | 已核实 |
| 13 | 平台层的 NVTX 和 profiler 起停在 NPU 上是空操作 | `verl/plugin/platform/platform_npu.py:239-249` | 已核实（影响小） |
| 14 | NPU 环境需要额外的变通：torchaudio 在 NPU 镜像中是 CUDA 链接版本，需要单独安装 CPU 版本 | `torchaudio_ascend.yml:58-60` | 已核实（影响小） |
| 15 | Ascend 工作流的步骤名沿用了 GPU 的描述（如 “on 8 L20 GPUs”） | `e2e_ppo_trainer_megatron_vllm_2_ascend.yml:115` | 已核实（仅文档问题） |

---

## 8. 对等项和 NPU 领先项

**对等（已核实）。**

- FSDP、FSDP2、Megatron、VeOmni 四个后端都有 NPU 的端到端 CI。
- vLLM 和 SGLang 两个推理引擎都有 NPU 的 CI，包括 VLM、agent loop、reward model 和 V1 separate async。
- SFT 的 LoRA 和恢复在 NPU 上有 CI。
- 线性交叉熵算子、FP8 和 FP4 的 QAT 算子都有 NPU 实现。
- 权重同步引擎在 NPU 上有 HCCL、Mooncake、HIXL 等多种选择。
- 昇腾教程中英文内容一致。

**NPU 领先（已核实）。**

- 模型规模：NPU nightly 验证 8B 到 35B 的真实权重模型和 16B 的 MoE 模型；GPU 公开 CI 的真实权重模型不超过 2B。
- 多机验证：NPU 有 GLM-5.2 和 Kimi-K3 的多机 nightly；仓库内没有 GPU 多机工作流。
- 独有后端：MindSpeed 引擎和 FSDPTurbo。
- 独有工具和文档：覆盖率采集（`coverage-collection-npu.yml`）、精度测试入口（`precision-test-npu.yml`）、精度对齐和性能调优指南、模型迁移指南。
- nightly 基线校验：`nightly_ascend.yml` 的 12 个任务中有 6 个在训练结束后用 `check_npu.py` 把关键指标与 `verl-ascend-recipe` 中的基线文件比较（`nightly_ascend.yml:96-101`），GLM-5.2 多机 nightly 也有同样步骤。GPU 端到端脚本包含功能正确性检查（例如 `tests/special_e2e/ppo_trainer/run_function_reward.sh:179`），但 GPU 端到端工作流和脚本中没有与基线数值比较的步骤。

---

## 9. 未能核实项

1. MXFP8 在当前主分支上是否可用：PR #9109 是否已修复 PR #8287 引入的问题，旧示例中的说明是否已经过期。
2. 支持表中 A2 条目的实际运行情况：仓库内没有 A2 的 CI。
3. FSDP 后端在 NPU 上实际使用的注意力实现路径：代码默认 `flash_attention_2`（`verl/workers/config/model.py:282`），昇腾安装文档写明不支持独立的 `flash_attn` 包（`docs/ascend_tutorial/zh/get_start/install_guidance.rst:352-361`），实际回退到哪条路径取决于 torch_npu 和 Transformers。
4. 投机解码、部分 rollout 在 NPU 上的 CI 验证情况。
5. 各 NPU nightly 的近期通过率（由 nightly 调研线负责）。
6. `verl-ascend-recipe` 中各 recipe 的可用性（由 recipe 调研线负责）。
7. NUMA 绑核缺失和纯 PyTorch padding 对 NPU 性能的实际影响。
