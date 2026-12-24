# verl 社区 GPU 与 NPU 差距调研：recipe 对比与文档提及差距

> 对应报告：主报告 [3.8 recipe](../verl-npu-gpu-gap-report.md#38-recipe)、[3.9 文档与 release notes 中的提及差距](../verl-npu-gpu-gap-report.md#39-文档与-release-notes-中的提及差距)

调研日期：2026-12-22。只读调研，未运行任何 recipe。

## 目录

- [0. 口径与数据快照](#0-口径与数据快照)
- [1. recipe 对比](#1-recipe-对比)
  - [1.1 仓库概况](#11-仓库概况)
  - [1.2 目录对应关系](#12-目录对应关系)
  - [1.3 两份 DAPO recipe 已经分叉](#13-两份-dapo-recipe-已经分叉)
  - [1.4 如何安装 verl](#14-如何安装-verl)
  - [1.5 CI 工作流](#15-ci-工作流)
  - [1.6 baseline 与 tests](#16-baseline-与-tests)
  - [1.7 主仓如何引用两者](#17-主仓如何引用两者)
  - [1.8 维护活跃度（按月提交数）](#18-维护活跃度按月提交数)
  - [1.9 实际覆盖范围](#19-实际覆盖范围)
- [2. 文档提及差距](#2-文档提及差距)
  - [2.1 数量概览](#21-数量概览)
  - [2.2 能力在 NPU 上已核实支持、文档只提 GPU 的位置](#22-能力在-npu-上已核实支持文档只提-gpu-的位置)
  - [2.3 疑似支持但未核实](#23-疑似支持但未核实)
  - [2.4 只适用于 NVIDIA、不提 NPU 属于合理情况](#24-只适用于-nvidia不提-npu-属于合理情况)
  - [2.5 提到昇腾的主线文档](#25-提到昇腾的主线文档)
- [3. 入口可达性](#3-入口可达性)
- [4. 昇腾教程中英文对等性](#4-昇腾教程中英文对等性)
- [5. 差距清单（按影响排序）](#5-差距清单按影响排序)
- [6. 未能核实的事项](#6-未能核实的事项)
- [7. 范围外观察](#7-范围外观察)
- [8. 方法](#8-方法)

## 0. 口径与数据快照

| 仓库 | 本地路径 | HEAD | 说明 |
| --- | --- | --- | --- |
| 上游主仓 | `repos/verl-upstream` | `45a81b6e`（main，2026-12-22） | 最新 release 为 v0.10.0 |
| GPU recipe | `repos/verl-recipe` | `fa64d1c`（2026-12-16） | 主仓以子模块 `recipe` 引用 |
| NPU recipe | `repos/verl-ascend-recipe` | `609a471`（2026-12-21） | 主仓只以 URL 引用 |

判定含义：

- **已核实**：上游仓库内有文档、脚本或 CI 工作流作为证据。本次没有实际运行，不代表运行结果已被验证。
- **推断**：由代码或提交记录得出，没有直接说明。
- **未能核实**：仓库内找不到证据。

GitHub REST 调用约 18 次，未使用 GraphQL。

## 1. recipe 对比

### 1.1 仓库概况

| 项目 | GPU：verl-recipe | NPU：verl-ascend-recipe |
| --- | --- | --- |
| 建仓时间 | 2025-11-25（首个提交） | 2026-05-11 |
| 提交数 | 101 | 422 |
| 文件数（.sh / .py / 文档） | 774（172 / 346 / 61） | 670（133 / 259 / 81） |
| 顶层目录数 | 39 个 recipe 目录 | 30 个：28 个 recipe 目录，加 `baseline`、`tests` |
| tag / release | 0 / 无 | 0 / 无 |
| 独立作者数（git） | 57 | 62 |
| star | 359 | 26 |
| PR：已合并 / 关闭未合并 / 打开 | 100 / 21 / 58 | 158 / 26 / 44 |
| 合入耗时中位数 | 47.3 小时 | 13.1 小时 |
| 24 小时内合入占比 | 40% | 60% |
| 未合并 PR 的存在天数中位数 | 104 天（最长 333 天） | 11 天（最长 210 天） |
| Actions 运行次数 | 629 | 1473 |
| CODEOWNERS | 空文件（0 字节） | 空文件（0 字节） |

两边都没有 release 和 tag，也都没有代码归属规则。NPU 仓库合入更快，积压的 PR 更新。

### 1.2 目录对应关系

| 类别 | 数量 | 目录 |
| --- | --- | --- |
| 两边同名 | 3 | `dapo`、`retool`、`low_precision` |
| 改名对应 | 1 | GPU `r1` 对应 NPU `r1_ascend` |
| 只在 GPU 仓库 | 35 | `async_flow`、`atropos`、`char_count`、`collabllm`、`dance_grpo`、`deepeyes`、`deepswe_tpu`、`dynamo`、`echo`、`entropy`、`fapo`、`flowrl`、`fully_async_policy`、`genrm_remote`、`gkd`、`gvpo`、`infigui-g1`、`langgraph_agent`、`minicpmo`、`nemo_gym`、`one_step_off_policy`、`open_math_reasoning`、`partial_rollout`、`prime`、`qat`、`rep_exp`、`reward_queue`、`separation`、`specRL`、`spin`、`spo`、`sppo`、`tmax`、`tpr`、`verl_tinker` |
| 只在 NPU 仓库 | 24 | `Ascend_950`、`DeepSeek-V4-Flash`、`GLM5`、`Kimi-K3`、`Qwen3.8-Flash-Next`、`adaptive_spec`、`dapo_predictor`、`dppo`、`drkernel`、`fault_recover`、`flash_rl_ascend`、`grpo`、`grpo_mindspeed_mm`、`mopd`、`opd`、`pd_disaggregation`、`reinforce_plus_plus`、`rollout_elastic`、`sft`、`small_for_large`、`triton_kernel_generation`、`true_on_policy`、`uniagent`、`verl_ascend_practice` |

补充事实（已核实）：

- 只在 GPU 仓库的 35 个目录里，有 3 个含 NPU 专用文件：`fully_async_policy`（5 个）、`one_step_off_policy`（1 个）、`rep_exp`（1 个 `npu_profile.yaml`）。其余 32 个目录没有任何 NPU 内容，其中多数是研究型算法 recipe（如 `prime`、`spin`、`spo`、`sppo`、`gkd`、`fapo`）。这只说明没有 NPU recipe 或验证记录，不等于算法本身在 NPU 上不能运行。
- GPU 仓库里仍有 22 个文件名带 `npu` 或 `ascend`，其中 `dapo/` 下 14 个。也就是说 NPU recipe 分散在两个仓库。
- 同名的 `low_precision` 目录内容完全不同：GPU 侧是 FP8 rollout（5 个文件，含 TRT-LLM 脚本），NPU 侧是 MXFP8 低精度训练（16 个文件），没有共同文件。
- 2026-05-20 的 verl-recipe 提交 `3ca03e5`（#103）把 `r1_ascend`、`flash_rl_ascend` 等 Ascend recipe 移到了 NPU 仓库，`fault_recover` 于 2026-08-17 跟进。

### 1.3 两份 DAPO recipe 已经分叉

`dapo/` 在两个仓库各有 48 个和 44 个文件，其中 43 个同名，16 个内容不同：

| 文件 | GPU 仓库最后修改 | NPU 仓库最后修改 | 差异 |
| --- | --- | --- | --- |
| 12 个 `run_dapo_*_npu.sh` | 2026-09-14 | 2026-05-20 | 12 个脚本都是同一处：GPU 侧写 `fsdp_config.use_torch_compile`，NPU 侧写 `actor.use_torch_compile` |
| `dapo_ray_trainer.py` | 2026-06-09 | 2026-12-15 | NPU 侧多了 `RolloutSkip` 和 reward extras 的改动 |
| `main_dapo.py` | 2026-06-23 | 2026-05-20 | 内容不同 |
| `dapo_transfer_queue/` 下 2 个文件 | README 为 2026-03-12，trainer 为 2026-06-09 | README 为 2026-12-15，trainer 为 2026-05-20 | 内容不同 |

两份各有一个方向更新，谁都不是另一方的超集。昇腾模型支持表第 1 到 22 行链接的是 GPU 仓库里的脚本。NPU 仓库里 2026-05-20 的脚本是否还能在当前 verl 上运行，未能核实。

### 1.4 如何安装 verl

| 项目 | GPU：verl-recipe | NPU：verl-ascend-recipe |
| --- | --- | --- |
| `install_verl.sh` | 423 行 | 360 行，是 GPU 版本去掉 `--hardware-plugin` 后的副本 |
| `REQUIRED_VERL.txt` 数量 | 36 个，覆盖 39 个目录中的 35 个 | 18 个，覆盖 28 个目录中的 16 个 |
| 版本固定方式 | rolling 16、pinned_commit 10、pinned_tag 7、其他 3 | rolling 5、pinned_commit 7、pinned_tag 4、其他 2 |
| 带完整滚动字段（`VERL_COMMIT`、`RECIPE_SUBMODULE_COMMIT`、`RECIPE_FOLDER_LAST_COMMIT`、`REFRESH`）的文件 | 15 个 | 2 个 |

- 两边都按 recipe 固定 verl 版本，方式一致。
- GPU 侧最常用的滚动版本是 `bcb63864`（2026-04-17），12 个 recipe 共用，比 main 落后约 8 个月。
- NPU 侧最常用的版本也是 `bcb63864`（3 个），另有 `release/v0.8.0`（2 个）。
- NPU 仓库 README 第 18 行称每个目录都有 `REQUIRED_VERL.txt`，实际 28 个 recipe 目录中有 12 个没有。其中 `DeepSeek-V4-Flash`、`GLM5` 在 README 里写了依赖的 release 分支，`Kimi-K3`、`pd_disaggregation`、`sft`、`small_for_large`、`triton_kernel_generation`、`uniagent`、`grpo` 等没有写明版本。
- `verl_ascend_practice/reports/sapo/REQUIRED_VERL.txt` 使用的 `MODE=main` 不在脚本的已知模式里，脚本会走兜底分支执行 `pip install -e .`。
- 两边共用的 DAPO 复现版本 `4f80e465` 不在本地 main 的历史里，可能只在其他分支上，未能核实。

### 1.5 CI 工作流

| 项目 | GPU：verl-recipe | NPU：verl-ascend-recipe |
| --- | --- | --- |
| 工作流 | `pre-commit.yml`、`verl-tinker-tests.yml` | `pre-commit.yml`、`unit-tests.yml` |
| 触发 | pull_request、push、每周一次 | `unit-tests.yml` 仅 pull_request、push 到 main、手动触发；`pre-commit.yml` 同 GPU 侧 |
| 实际执行的测试 | 只有 `verl_tinker/**` 变更时跑 `verl_tinker/tests` | 每次 PR 跑 `tests/`、`dapo_predictor/tests/`、`adaptive_spec/tests/`，另有 CPU 上的 predictor 行为测试 |
| 运行环境 | ubuntu-latest，Python 3.12 | ubuntu-latest，Python 3.10 |

NPU recipe 仓库的 PR 级单元测试覆盖面比 GPU recipe 仓库大，这是 NPU 领先的一项。两边都只在 CPU 上运行测试。GPU 仓库共有 29 个测试文件，工作流只执行其中 `verl_tinker` 的 8 个；`dynamo`（9 个）、`deepswe_tpu`（4 个）、`atropos`（3 个）等目录下的测试没有工作流执行。

### 1.6 `baseline` 与 `tests`

- NPU 仓库的 `baseline/` 存放 nightly 回归基线：`a2/` 下 4 个、`a3/` 下 7 个，另有 `check_npu.py`。上游 `nightly_ascend.yml:48` 和 `nightly_ascend_glm52_top16_experts_multinode.yml:30` 通过 URL 读取它。
- GPU recipe 仓库没有 `baseline` 目录。
- NPU 仓库的 `tests/` 有 10 个文件：8 个是 `ascend_ci_case_diff_scan` 工具的测试，2 个是低精度 recipe 的测试。GPU 仓库没有顶层 `tests/`。

### 1.7 主仓如何引用两者

| 项目 | GPU：verl-recipe | NPU：verl-ascend-recipe |
| --- | --- | --- |
| 引用形式 | git 子模块（`.gitmodules`），固定到具体 commit | 仅 URL，指向 `main` 分支 |
| 固定情况 | 自 v0.8.0 起固定为 `e7f8895`，v0.9.0、v0.9.1、v0.10.0 相同 | 无固定 |
| 最近更新 | 2026-04-20（#6067），此后 3 个 release 未更新 | 每次引用都取当时的 main |
| 落后仓库最新提交 | 53 个提交 | 不适用 |
| 被引用的位置 | `README.md:70`、`docs/advance/one_step_off.md:5` 等 | 3 个 nightly 工作流共 7 行；昇腾文档 12 行 |

- NPU 侧的引用是浮动的，nightly 基线和 Kimi-K3 补丁会随 NPU 仓库的 main 变化。`nightly_kimi_k3_multinode.yml:78` 会记录实际使用的 commit，结果可以追溯。
- GPU 侧虽然有固定机制，但已 8 个月没有推进。`docs/algo/dapo.md:36-38` 链接的版本 `4f80e465` 同样不在本地 main 历史里。

### 1.8 维护活跃度（按月提交数）

| 月份 | GPU | NPU |
| --- | --- | --- |
| 2026-05 | 5 | 91 |
| 2026-06 | 6 | 75 |
| 2026-07 | 8 | 46 |
| 2026-08 | 4 | 28 |
| 2026-09 | 7 | 122 |
| 2026-10 | 1 | 12 |
| 2026-11 | 8 | 20 |
| 2026-12（到 22 日） | 10 | 28 |

- NPU 仓库提交更集中：前三位作者占 166 个提交（39%）。
- 按提交邮箱域名统计：NPU 仓库中 `huawei.com` 88 个、`h-partners.com` 8 个；GPU 仓库中 `bytedance.com` 4 个、`nvidia.com` 10 个、`google.com` 11 个、`huawei.com` 4 个。
- NPU 仓库 19 个有顶层 README 的目录中，有 8 个以中文为主；GPU 仓库 36 个中只有 1 个（`async_flow`，中英双语）。

### 1.9 实际覆盖范围

1.2 节按目录和仓库归属比较。这一节按每个 recipe 的 README 和启动脚本里实际指定的内容重新归类：算法（`algorithm.adv_estimator`）、训练后端（`actor_rollout_ref.actor.strategy`）、推理引擎（`rollout.name`）、模型路径、数据、节点数和功能开关。脚本只读，没有执行。数据在 `data/ci-q/recipe_inventory.json`、`data/ci-q/recipe_scripts.json`，脚本在 `scripts/ci-q/`（`recipe_inventory.py`、`recipe_scripts.py`、`recipe_hw.py`、`recipe_scale.py`、`readme_purpose.py`）。

**仓库归属与硬件不一致**

- `verl-recipe` 里面向昇腾的 recipe：
  - `async_flow`：训推异步流水线（TransferQueue、CheckpointEngine、HCCL）。README 写“推荐 Ascend NPU 环境（HCCL CheckpointEngine）”，吞吐按 NPU die 统计：Qwen2.5-Math-7B 用 64 个 NPU die，Qwen3-30B-A3B-Base 用 128 个。
  - `dance_grpo`：Wan2.2 5B 视频生成 RL，`trainer.device=npu`，CANN 8.5，MindSpeed-MM 与 FSDP 两种后端。
  - `tpr`：Tree Prefix Reuse（Megatron Actor），README 要求 “Megatron-Core and an Ascend NPU training stack”，`ring_attention.py` 使用 CANN 和 torch_npu。
- `verl-recipe/fully_async_policy` 的昇腾启动脚本 5 个：`examples/ascend/run_glm5_2_megatron_fully_async.sh`（GLM5.2，32 节点×16 NPU）、`shell/grpo_qwen3_235b_megatron_npu.sh`（Qwen3-235B-A22B，训练和 rollout 各 8 节点×16 NPU）、`shell/dapo_30b_a3b_math_fsdp_npu.sh`（2026-12-04）、`shell/geo3k_qwen3vl_30b_megatron_6_2_npu_async.sh`、`shell/geo3k_qwen3vl_8b_fsdp2_16_16_npu.sh`（其余 4 个最后修改 2026-11-16）。
- `verl-recipe/one_step_off_policy/shell/grpo_qwen3_8b_gsm8k_fsdp2_8_8_npu.sh`：注释写 “validated on the Ascend Atlas 800T A3”，1 节点×16 NPU。
- `verl-recipe/dapo` 有 14 个文件名带 `npu` 的脚本，最后修改 2026-09-14；`verl-ascend-recipe/dapo` 的同名脚本停在 2026-05-20，并多了 `DeepSeek-V3/scripts/run_dapo_deepseekv3_671b_megatron_8k_npu.sh`（16 节点×16）和 `run_dapo_qwen3_vl_8b_fsdp2_npu.sh`。
- `verl-ascend-recipe/retool` 是 2026-05-29 的拷贝：只有 `run_qwen2_7b_sft_npu.sh` 设了 `trainer.device=npu`，RL 脚本 `run_gpt_oss_ppo.sh` 用 sglang、没有昇腾配置。
- 主仓 `examples/` 的算法示例大多用同一个脚本、`DEVICE=gpu|npu` 切换硬件：`grpo_trainer` 48 个脚本中 42 个带 `DEVICE`；ppo_trainer、gspo_trainer、cispo_trainer、dppo_trainer、gdpo_trainer、gmpo_trainer、gpg_trainer、remax_trainer、rloo_trainer、reinforce_plus_plus_trainer、sapo_trainer、mtp_trainer 的全部脚本带；`real_nvfp4` 的 2 个脚本不带。`examples/ascend_extras/` 另有 11 个昇腾专用脚本。
- `verl-recipe` 的 39 个顶层目录各自的用途、运行方式和昇腾支持证据，见 [verl-recipe-catalog.md](verl-recipe-catalog.md)。该篇另外记录了两处部分证据：`reward_queue` 的 README 记录了 NPU 上的实验，`partial_rollout` 的入口代码能自动识别昇腾。

**按能力对齐**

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

**结论**

- **GPU 有、NPU 没有**：TRT-LLM 与 Dynamo 集成、Tinker 兼容接口、Atropos/NeMo Gym/LangGraph 等环境框架、GUI grounding、视觉工具、终端 agent（TMax）、生成式奖励模型（GenRM/FAPO）、TorchTitan 后端、NVFP4 QAT，以及 SPIN、SPPO、SPO、GVPO、FlowRL、FAPO、ECHO、Entropy、GKD、PRIME 等论文复现 recipe。
- **NPU 有、GPU 没有**：FSDPTurbo 与 MindSpeed-MM 后端、MXFP8 与 INT8 低精度、True On-Policy 训推一致性、Router Replay、DPPO、OPD/MOPD、adaptive_spec、dapo_predictor、rollout_elastic、fault_recover，以及 DeepSeek-V4-Flash、GLM5.1、Kimi-K3、Qwen3.8-Flash-Next、Ascend 950 这些模型示例。
- **两边都有但方式不同**：异步训练的 NPU 启动脚本在 `verl-recipe` 而不是 `verl-ascend-recipe`；低精度 GPU 是 FP8/NVFP4、NPU 是 MXFP8/INT8，格式不对应；Agent 侧 GPU 的生态接入更广，NPU 集中在 SWE 编码（Uni-Agent）与 Triton 核生成（DR.Kernel）。
- **规模相当**：两边最大脚本都在 512 卡量级。GPU 是 DAPO 的 671B 脚本（64 节点×8 GPU），NPU 是 GLM5 的 32 节点×16 NPU。
- **不是每个目录都是可运行的训练配方**：`pd_disaggregation` 只有安装脚本和 patch；`small_for_large` 只有裁剪和评估脚本；`Kimi-K3` 是 patch、Ray 启动脚本与说明；`retool` 只适配了 SFT。

## 2. 文档提及差距

范围：上游 `README.md` 和 `docs/`，不含两个硬件教程目录，共 104 个文件。

### 2.1 数量概览

| 提及内容 | 文件数 |
| --- | --- |
| NVIDIA 型号或厂商名 | 41 |
| CUDA | 35 |
| GPU 或 GPUs | 54 |
| 昇腾相关词（Ascend、NPU、HCCL、CANN、MindSpeed） | 16 |
| AMD 或 ROCm | 12 |
| 提到 NVIDIA 但没提昇腾 | 30 |
| 提到 AMD 但没提昇腾 | 7 |
| 提到昇腾但没提 AMD | 11 |

从文件数看，昇腾（16）并不比 AMD（12）少。差距集中在几个入口页面和基线表上。

### 2.2 能力在 NPU 上已核实支持、文档只提 GPU 的位置

| 位置 | 文档现状 | NPU 支持证据 | 影响 |
| --- | --- | --- | --- |
| `README.md:199-201` | 有"AMD Support (ROCm Kernel)"专节 | 全文只有第 116 行提到昇腾，且只链接中文教程 | 高 |
| `docs/start/install.rst:8`、`:476-562` | 环境要求只写 CUDA >= 12.8；有 86 行的 AMD 安装节，没有昇腾安装节 | 昇腾只在第 60、185-192、231-234 行顺带出现，指向 `docker/ascend/`；完整安装文档在 `docs/ascend_tutorial/*/get_start/install_guidance.rst`（362 行）和 `install_guidance_950.rst`（300 行） | 高 |
| `docs/start/quickstart.rst:20` | 硬件要求写"至少 24 GB HBM 的 GPU"，没有昇腾入口 | `docs/ascend_tutorial/*/get_start/quick_start.rst` | 中 |
| `docs/algo/baseline.md:17-67` | 硬件列只有 NVIDIA GPU（28 行）和 AMD MI300（2 行） | PPO、GRPO、DAPO、GSPO、LoRA 有 NPU 脚本或 nightly；ReMax 有 `verl_ascend_practice/reports/remax/README.md`。NPU 上的分数没有公开 | 中 |
| `docs/start/multinode.rst:528-533` | 有 AMD 集群小节，没有昇腾集群小节 | `docs/ascend_tutorial/*/model_support/examples/multi-machine_task_startup_practice.rst`；两个多机 nightly 工作流 | 中 |
| `docs/perf/device_tuning.rst:51-256` | 调优配置只列 H100、H800 | `docs/ascend_tutorial/*/dev_guide/performance/perf_tuning_on_ascend.rst` | 中 |
| `docs/index.rst:105-118` | 性能调优目录不含昇腾性能文档 | 同上，另有 `ascend_profiling.rst`、`ascend_performance_analysis_guide.md` | 中 |
| `docs/perf/torch_profiling.md:36-40` | 设备关键字只列 `xpu`、`hpu`、`mtia` | `verl/utils/profiler/profile.py:117`、`:184-187` 有专门的 `npu` 分析器 | 低 |
| `docs/advance/one_step_off.md:5`、`fully_async.md:5` | 只指向 verl-recipe | NPU 启动脚本在 verl-recipe 的 `fully_async_policy/shell/`、`one_step_off_policy/shell/` 里；上游有 `e2e_v1_separate_async_ascend.yml` | 低 |
| `docs/low_precision/mxfp8.md:10-11` | 链接到 AMD 文档，没有提昇腾 | 昇腾模型表第 27 行、`verl-ascend-recipe/low_precision/` | 低 |
| `README.md:113-114` | "hundreds of GPUs with expert parallelism"、"Multi-gpu LoRA RL" | 昇腾模型表第 39 行（DeepSeek-V3 671B，仅 A3）；`verl-ascend-recipe/grpo/lora` | 低 |
| `README.md:163`、`:169` | 社区博客里有 AMD，没有昇腾 | 不适用 | 低 |

A2 与 A3 的差异：

- **MXFP8 低精度训练**：昇腾模型表标注只支持 Ascend 950 系列（A5），A2 和 A3 不支持。
- **专家并行和 671B 模型**：昇腾模型表里 DeepSeek-V3 671B 一行标注仅 A3。
- **昇腾模型表整体分布**：47 行中 A2 和 A3 都支持的 29 行，仅 A3 的 9 行，仅 A2 的 7 行，仅 950 系列的 2 行。

### 2.3 疑似支持但未核实

| 位置 | 文档现状 | 线索 |
| --- | --- | --- |
| `docs/advance/mtp.md:74-91` | 只给出 H20、H800、H200 上的数据 | `verl_ascend_practice/run_mimo_7b_mtp_megatron_npu.sh`、`adaptive_spec/` |
| `docs/advance/delta_weight_sync.md:146-175` | 数据来自 H100、A100、A800、NVLink | 没有找到 NPU 证据 |
| `docs/advance/async-on-policy-distill.md` | 按 NCCL 描述 | `verl-ascend-recipe/opd/` 有昇腾上的策略蒸馏 recipe，是否同一流程未核实 |
| `docs/low_precision/qat.md:80-85` | 只列 Hopper 和 Blackwell | 没有找到 NPU 上 QAT 的证据 |
| `docs/low_precision/fp8.md:31`、`:133`、`:186` | FP8 rollout 依赖 CUDA 12.9 和 DeepGEMM | NPU 侧有 W8A8 量化 rollout（`flash_rl_ascend/`），是否等价未核实 |

### 2.4 只适用于 NVIDIA、不提 NPU 属于合理情况

- `docs/workers/trtllm_worker.rst`、`docs/low_precision/nvfp4.md`、`docs/low_precision/mxfp4_qat.md`、`docs/advance/rl_kernel_zero_mismatch.md`、`docs/advance/megatron_lite_backend.rst`。
- `docs/perf/nsight_profiling.md`、`docs/perf/dpsk.md`。
- `docs/perf/perf_tuning.rst:214`、`:291`（Liger CuTile）。
- `docs/faq/faq.rst:194`（vLLM 在非 Hopper 显卡上的已知问题）。

### 2.5 提到昇腾的主线文档

以下文档做到了同时提及，属于对等项：

- `README.md:116`、`docs/hardware/multi_chip_support.rst:23-24`、`docs/extend_guide.rst:288`。
- `docs/advance/sharded_p2p_weight_sync.md`、`docs/advance/vllm_multi_pd.md`、`docs/advance/fsdp_turbo_backend.rst`、`docs/advance/rl_insight.md`。
- `docs/data/transfer_queue.md`、`docs/perf/verl_profiler_system.md`、`docs/examples/config.rst:289`、`docs/perf/perf_tuning.rst:80`。

## 3. 入口可达性

| 入口 | 能否到达 NPU 内容 | 证据 |
| --- | --- | --- |
| `README.md` | 能，但只有一行，且链接的是中文教程 | `README.md:116` |
| `docs/index.rst` | 能 | "Hardware Support"一节同时列出 AMD 和昇腾教程（第 179-183 行） |
| `docs/ascend_tutorial/index.rst` | 能 | 中英文两个子目录都挂在这里 |
| `docs/start/install.rst` | 只能顺带看到，没有安装步骤，也没有链接到昇腾安装文档 | 第 60、231-234 行 |
| `docs/start/quickstart.rst` | 不能 | 全文没有昇腾或 NPU 字样 |

昇腾教程本身内容充足：中文 25 个文件，英文 26 个；AMD 教程只有 3 个文件。问题在于安装页和快速上手页没有把读者引过去。

## 4. 昇腾教程中英文对等性

- 中文 25 个文件在英文侧全部存在。英文多 1 个文件：`dev_guide/precision_analysis/precision_debugger.md`。
- 各文件行数相差不超过 6 行，更新日期逐个文件一致。
- 没有"英文明显滞后"的情况。

昇腾教程自身的问题（已核实）：

- 两种语言各有 3 个失效链接：
  - `get_start/dockerfile_build_guidance.rst:115-116`（英文版第 117-118 行）指向 `Dockerfile.ascend.sglang_8.5.0_a2` 和 `_a3`，实际文件名带 `_v0.9.1` 后缀。
  - `model_support/model_and_algorithm_support.md:49` 指向 NPU 仓库里不存在的 `DeepSeek-V4-Flash/examples/train_deepseek_v4_grpo_mindspeed_vllm.sh`。
- `model_and_algorithm_support.md` 最后更新于 2026-09-21，是全部文件里较早的一个。
- 模型表多数行链接到 GPU recipe 仓库里的 NPU 脚本，少数行链接到 NPU recipe 仓库，读者需要跨两个仓库查找。

NPU recipe 仓库 README 的问题（已核实）：

- 第 7 行写"可以作为 verl 的子模块使用"，但第 9-13 行给的步骤是手工复制目录。
- 第 61 行列出的 `deepeyes` 在该仓库里不存在。
- 第 37-39、48 行的示例引用了 `flowrl`、`spin`、`gkd`，这些目录只存在于 GPU recipe 仓库。

## 5. 差距清单（按影响排序）

| 序号 | 差距 | 类别 | 证据 | 影响 |
| --- | --- | --- | --- | --- |
| 1 | 主 README 和安装页没有昇腾专节，快速上手页只写 GPU | 文档提及 | `README.md:199-201`；`docs/start/install.rst:8`、`:476-562`；`docs/start/quickstart.rst:20` | 高 |
| 2 | NPU recipe 分散在两个仓库，DAPO recipe 已分叉 | recipe | 第 1.3 节 | 高 |
| 3 | 算法基线表没有 NPU 行，NPU 上的分数没有公开 | 文档提及 | `docs/algo/baseline.md:17-67` | 中 |
| 4 | 多机、设备调优、性能分析文档只覆盖 NVIDIA 和 AMD | 文档提及 | `docs/start/multinode.rst:528`；`docs/perf/device_tuning.rst`；`docs/index.rst:105-118` | 中 |
| 5 | 32 个 GPU recipe 目录没有 NPU 对应内容 | recipe | 第 1.2 节 | 中 |
| 6 | 主仓对 NPU recipe 只按 `main` 引用，没有版本固定 | 引用方式 | `nightly_ascend.yml:48`；`nightly_kimi_k3_multinode.yml:74` | 中 |
| 7 | NPU recipe 有 12 个目录没有版本文件，README 有过时内容 | recipe | `verl-ascend-recipe/README.md:7`、`:18`、`:61` | 中低 |
| 8 | 昇腾教程有失效链接 | NPU 文档 | 第 4 节 | 低 |
| 9 | 低精度、异步训练、MTP 等页面没有提 NPU | 文档提及 | 第 2.2、2.3 节 | 低 |
| 10 | NPU recipe 的 README 近半数以中文为主 | recipe | 第 1.8 节 | 低 |

对等项和 NPU 领先项：

- NPU recipe 仓库的 PR 单元测试覆盖面更大。
- NPU 仓库有 nightly 回归基线目录，PR 合入更快。
- 昇腾教程中英文完全对等，篇幅远超 AMD 教程。
- 主线文档中提到昇腾的文件数（16）多于提到 AMD 的文件数（12）。
- GPU recipe 的子模块版本自 2026-04-20 起没有更新，连续 3 个 release 指向同一个旧版本，这是 GPU 侧自己的问题。

## 6. 未能核实的事项

- NPU 仓库中 2026-05-20 的 DAPO 脚本能否在当前 verl 上运行。
- MTP、`delta_sharded` 权重同步、策略蒸馏、QAT 在 NPU 上的支持情况。
- 提交 `4f80e465` 是否仍可通过 GitHub 访问。
- 关键词搜索得到的 RLOO、PRIME、SPIN 等在 NPU 仓库中的命中，没有逐个确认是真实 recipe 还是偶然匹配。
- 两个 recipe 仓库的 CODEOWNERS 文件为空，但主仓 `.github/CODEOWNERS` 是否覆盖这两个仓库未能确认（子模块通常不受主仓规则约束，这是推断）。

## 7. 范围外观察

- 上游 `README.md:107` 链接的 `verl-recipe/tree/main/gspo/` 目录不存在。
- GPU recipe 仓库 `README.md:74`、`:75`、`:91`、`:99` 仍列着已经移走或删除的 `fault_recover`、`flash_rl_ascend`、`r1_ascend`、`swe_agent`。

## 8. 方法

脚本都在 `scripts/recipes-docs/`，用 `python3 -I` 运行，仓库路径以参数传入：

- `recipe_index.py`：列出各 recipe 目录的 README 标题。
- `check_links.py`：用 `git cat-file -e` 检查文档里指向三个仓库的链接。
- `vendor_matrix.py`：统计各文档中的硬件厂商提及。
- `pr_stats.py`：根据 GitHub pulls API 的返回计算 PR 合入统计，数据在 `data/recipes-docs/`。
- `readme_lang.py`：统计 README 中的中英文比例。

`check_links.py` 会把指向 issue 和 PR 的链接误判为失效，统计时已人工剔除。
