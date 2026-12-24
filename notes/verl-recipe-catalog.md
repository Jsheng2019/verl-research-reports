# verl-recipe 逐个说明：每个 recipe 做什么、怎样运行、是否面向昇腾

> 对应报告：主报告 [3.8 recipe](../verl-npu-gpu-gap-report.md#38-recipe)

调研日期：2026-12-24。只读调研，没有运行任何 recipe。对象是 `verl-project/verl-recipe` 的 main 分支最新提交 `fa64d1c`（提交时间 2026-12-17）。主仓的 `recipe` 子模块固定在更早的提交上，两者的差别见 1.2 节。另一个 recipe 仓库 `verl-ascend-recipe` 以及两个仓库的对比见 [recipes-docs.md 第 1 节](recipes-docs.md#1-recipe-对比)。

## 目录

- [0. 口径与数据快照](#0-口径与数据快照)
- [1. 为什么 verl-recipe 是一组脚本](#1-为什么-verl-recipe-是一组脚本)
  - [1.1 一个 recipe 目录里通常有什么](#11-一个-recipe-目录里通常有什么)
  - [1.2 执行命令在哪里](#12-执行命令在哪里)
  - [1.3 每个 recipe 都绑定特定的 verl 版本](#13-每个-recipe-都绑定特定的-verl-版本)
  - [1.4 读一个 recipe 的顺序](#14-读一个-recipe-的顺序)
- [2. 按用途归类](#2-按用途归类)
- [3. 逐个说明](#3-逐个说明)
  - [3.1 RL 算法](#31-rl-算法)
  - [3.2 智能体、多轮与工具调用](#32-智能体多轮与工具调用)
  - [3.3 训练系统与吞吐](#33-训练系统与吞吐)
  - [3.4 奖励](#34-奖励)
  - [3.5 自博弈与蒸馏](#35-自博弈与蒸馏)
  - [3.6 低精度](#36-低精度)
  - [3.7 SFT、评测与入门](#37-sft评测与入门)
  - [3.8 多模态与生成模型](#38-多模态与生成模型)
  - [3.9 对外接口](#39-对外接口)
- [4. 昇腾支持情况](#4-昇腾支持情况)
- [5. 未能核实的事项](#5-未能核实的事项)

## 0. 口径与数据快照

| 项目 | 取值 |
| --- | --- |
| 仓库 | `repos/verl-recipe`（`verl-project/verl-recipe`） |
| 提交 | `fa64d1c`，提交时间 2026-12-17 |
| 顶层目录 | 39 个 |
| 带版本文件的 recipe | 36 个，其中 `specRL` 和 `gkd` 各含两个子 recipe |
| 没有版本文件的目录 | 4 个：`atropos`、`dance_grpo`、`low_precision`、`separation` |

每个 recipe 的信息来自三类文件：README、`REQUIRED_VERL.txt` 和目录下的启动脚本。从脚本里读取的内容包括入口模块、`actor_rollout_ref.actor.strategy`（训练后端）、`actor_rollout_ref.rollout.name`（推理引擎）、`algorithm.adv_estimator`（优势估计算法）、模型路径、每个节点的卡数和节点数。README 与脚本不一致时以脚本为准。本篇的事实都来自直接读取这些文件 [已核实]；README 自述的精度和加速倍数在表中注明为“README 称”，没有复核。

表中“怎样运行”一栏写的模型和卡数是脚本的默认值，多数脚本支持用环境变量改写。

昇腾一栏的标注规则：

- ✓：目录里有专用的昇腾启动脚本，或 README 明确以昇腾为运行环境。
- △：只有部分证据，例如只有 SFT 脚本适配了昇腾，或 README 记录了 NPU 上的实验但脚本没有昇腾配置。
- 未提及：README 和脚本里没有昇腾相关内容。这只说明 recipe 没有为昇腾提供配置或说明，不代表一定不能在昇腾上运行。

脚本信息的提取结果保存在 `data/recipes-docs/verl_recipe_facts.json`，昇腾相关行的扫描结果保存在 `data/recipes-docs/verl_recipe_npu_evidence.txt`。

## 1. 为什么 verl-recipe 是一组脚本

推理框架的部署指南按“模型、硬件、功能”组织，一次部署只需要交代这三件事，所以可以归结为一条启动命令。verl 的 recipe 面向一次训练实验，需要同时交代训练数据、奖励函数、模型、训练后端、推理引擎和资源规模，有些还要分阶段进行（先 SFT 再 RL）。因此一个 recipe 是一组互相配合的文件，而不是一条命令。

### 1.1 一个 recipe 目录里通常有什么

| 组成 | 作用 | 例子 |
| --- | --- | --- |
| 数据预处理脚本 | 下载并整理训练数据，生成带标准答案的 parquet 文件 | `char_count/create_dataset.py`、`dapo/prepare_dapo_data.sh`、`open_math_reasoning/prepare_nvidia-OpenMathReasoning_sft.py` |
| 奖励函数 | 判断模型的回答对不对，给出分数 | `char_count/reward_function.py`、`genrm_remote/reward_function.py`、`infigui-g1/reward_fn.py` |
| 算法代码 | 提出新算法的 recipe 用它替换 verl 默认的训练器或损失函数 | `dapo/dapo_ray_trainer.py`、`prime/prime_core_algos.py`、`gvpo/gvpo_core_algos.py` |
| 配置文件 | Hydra 配置，覆盖 verl 的默认参数 | `prime/config/prime_trainer.yaml`、`echo/agent_loop.yaml` |
| 启动脚本 | 一条带大量参数的训练命令 | `char_count/train_grpo.sh`、`dapo/run_dapo_qwen2.5_7b_npu.sh` |
| `REQUIRED_VERL.txt` | 写明这个 recipe 配合哪个 verl 版本使用 | 每个 recipe 一份，文件名相同 |

只改数据、奖励和超参数的 recipe 没有算法代码，例如 `char_count`。

### 1.2 执行命令在哪里

启动脚本就是 recipe 的执行命令，README 的代码块里给出的是运行这些脚本的命令。`verl-recipe` 的 README 建议把它作为 verl 主仓的子模块放在 `recipe/` 目录下，所以这些命令都在 verl 仓库的根目录执行，例如：

```bash
git submodule update --init --recursive recipe
bash recipe/char_count/train_grpo.sh
```

子模块里的 recipe 不是最新版本。主仓 main 分支的 `recipe` 子模块固定在 2026-04-20 的提交 `e7f8895`，比 `verl-recipe` 仓库 main 分支的最新提交少 53 个提交（详见 [recipes-docs.md 1.7](recipes-docs.md#17-主仓如何引用两者)）。按上面的命令取到的是 4 月份的快照：本篇说明的 39 个目录中，有 13 个是那之后新增的，快照里没有，它们是 `async_flow`、`deepswe_tpu`、`dynamo`、`echo`、`fully_async_policy`、`nemo_gym`、`one_step_off_policy`、`partial_rollout`、`reward_queue`、`separation`、`tmax`、`tpr`、`verl_tinker`；快照里另有 5 个目录已经不在 main 分支上，它们是 `fault_recover`、`flash_rl_ascend`、`grpo_mindspeed_mm`、`r1_ascend`、`swe_agent`。要用最新的 recipe，需要单独克隆 `verl-recipe` 并放到 verl 的 `recipe/` 目录。`fully_async_policy`、`one_step_off_policy` 的 README 采用的就是这种做法：

```bash
git submodule update --init recipe
git -C recipe fetch https://github.com/verl-project/verl-recipe.git main
git -C recipe checkout --detach FETCH_HEAD
```

入口有两种：

- **verl 自带的训练器**：`python -m verl.trainer.main_ppo` 加参数。只改数据、奖励和超参数的 recipe 用这种，例如 `char_count`、`retool`、`collabllm`。
- **recipe 自己的入口模块**：形如 `python -m recipe.<目录名>.<模块>`。需要替换训练器或 worker 的 recipe 用这种，例如 `dapo`、`prime`、`fully_async_policy`。

### 1.3 每个 recipe 都绑定特定的 verl 版本

verl 主线变化很快，recipe 的代码和参数只保证在写明的版本上可用。仓库根目录的 `install_verl.sh --list` 会列出每个 recipe 的版本要求，`install_verl.sh --recipe <名字>` 按要求安装 verl。36 个带版本文件的 recipe 的版本方式如下：

| 版本方式 | 数量 | recipe |
| --- | --- | --- |
| 固定在发布标签 | 7 | `async_flow`（0.7.1）、`char_count`（0.9.1）、`gvpo`（0.6.0）、`infigui-g1`（0.5.0）、`open_math_reasoning`（0.9.1）、`retool`（0.6.1）、`reward_queue`（0.8.0） |
| 固定在某个提交 | 11 | `dapo`、`dynamo`、`echo`、`fully_async_policy`、`one_step_off_policy`、`rep_exp`、`spo`、`specRL/histoSpec`、`specRL/rl_spec`、`tmax`、`tpr` |
| 跟随 main，并记录最后一次核对时的提交 | 16 | `collabllm`、`deepeyes`、`deepswe_tpu`、`entropy`、`fapo`、`genrm_remote`、`gkd/megatron`、`langgraph_agent`、`minicpmo`、`nemo_gym`、`partial_rollout`、`prime`、`qat`、`r1`、`sppo`、`verl_tinker` |
| 其他 | 2 | `flowrl`（论文复现用 0.4.0，另提供跟随 main 的版本）、`spin`（跟随 main，另有基线选项） |

没有版本文件的 4 个目录里，`dance_grpo` 在 README 里写的是 v0.7.0，`low_precision` 在 README 里写明了验证用的提交，`atropos` 和 `separation` 没有说明。固定在提交的 recipe 中，`specRL/rl_spec` 和 `tmax` 指向的不是 `verl-project/verl`，而是个人的 fork 仓库。

### 1.4 读一个 recipe 的顺序

1. 读 README，了解用途和运行步骤。
2. 读 `REQUIRED_VERL.txt`，确认需要的 verl 版本。
3. 看启动脚本，确认入口模块、模型、卡数、训练后端和推理引擎。
4. 看数据预处理脚本和奖励函数，确认有哪些数据和资源需要自己准备。

## 2. 按用途归类

39 个顶层目录按用途分成 9 类。`separation` 是公共代码，不能单独运行，归在它所服务的那一类。

| 类别 | 数量 | recipe | 这一类解决的问题 |
| --- | --- | --- | --- |
| RL 算法 | 6 | `dapo`、`prime`、`gvpo`、`flowrl`、`entropy`、`rep_exp` | 怎样计算损失和更新模型 |
| 智能体、多轮与工具调用 | 10 | `retool`、`langgraph_agent`、`collabllm`、`deepeyes`、`atropos`、`nemo_gym`、`deepswe_tpu`、`spo`、`echo`、`tmax` | 让模型学会调用工具，与环境多轮交互 |
| 训练系统与吞吐 | 9 | `async_flow`、`fully_async_policy`、`one_step_off_policy`、`separation`、`partial_rollout`、`reward_queue`、`dynamo`、`specRL`、`tpr` | 怎样让训练跑得更快 |
| 奖励 | 2 | `fapo`、`genrm_remote` | 用模型代替规则给回答打分 |
| 自博弈与蒸馏 | 3 | `spin`、`sppo`、`gkd` | 不依赖奖励信号的微调方法 |
| 低精度 | 2 | `low_precision`、`qat` | 用 FP8 或 NVFP4 降低训练和采样的成本 |
| SFT、评测与入门 | 3 | `char_count`、`open_math_reasoning`、`r1` | 入门示例、SFT 示例和评测复现 |
| 多模态与生成模型 | 3 | `dance_grpo`、`infigui-g1`、`minicpmo` | 视觉理解和图像、视频生成模型 |
| 对外接口 | 1 | `verl_tinker` | 把 verl 封装成服务 |

## 3. 逐个说明

### 3.1 RL 算法

| recipe | 做什么 | 怎样运行 | verl 版本 | 昇腾 |
| --- | --- | --- | --- | --- |
| `dapo` | 复现 DAPO 算法（解耦裁剪、动态采样、token 级损失）。这是全仓库启动脚本最多的 recipe | 入口是 `recipe.dapo.main_dapo` 或 `verl.trainer.main_ppo`。33 个脚本覆盖 Qwen2.5、Qwen3、Qwen3-VL 系列和 DeepSeek-671B，从单机 8 卡到多节点，训练后端有 FSDP、FSDP2 和 Megatron。另有 `dapo_transfer_queue` 变体 | 固定在复现用的提交 | ✓ 14 个脚本 |
| `prime` | PRIME 算法：训练时同时学一个过程奖励模型，用它给每个 token 计算优势 | 入口是 `recipe.prime.main_prime`。默认模型 Eurus-2-7B-SFT，单机 8 卡，vLLM | 跟随 main | 未提及 |
| `gvpo` | GVPO 算法：不用重要性采样，支持离策略数据 | 入口是 `recipe.gvpo.gvpo_main_ppo`。默认模型 Qwen2-7B，数学数据，2 卡，vLLM | 0.6.0 | 未提及 |
| `flowrl` | FlowRL 算法：让模型输出的奖励分布逼近目标分布，而不是只追求高奖励 | 入口是 `recipe.flowrl.main_flowrl`。默认模型 Qwen2.5-7B，vLLM | 混合 | 未提及 |
| `entropy` | 防止策略熵在训练中过快下降，提出 Clip-Cov 和 KL-Cov 两种方法 | 入口是 `recipe.entropy.main_entropy`。7B 模型单机运行，32B 模型多节点运行，vLLM | 跟随 main | 未提及 |
| `rep_exp` | 在模型的内部表示上加扰动来鼓励探索 | `train_elliptical.sh` 等脚本。默认模型 Qwen2.5-7B-Instruct，单机 8 卡，vLLM | 固定在提交 | 未提及 |

### 3.2 智能体、多轮与工具调用

| recipe | 做什么 | 怎样运行 | verl 版本 | 昇腾 |
| --- | --- | --- | --- | --- |
| `retool` | ReTool：训练模型在推理过程中调用代码解释器。先做 SFT，再做 RL | SFT 脚本加 PPO 或 DAPO 脚本。GPU 上用 Qwen2-7B、Qwen2-32B 和 gpt-oss，另有 Qwen3-30B-A3B 的 TPU 脚本。代码在 Sandbox Fusion 或 Daytona 沙箱里执行 | 0.6.1 | △ 只有 SFT 脚本 |
| `langgraph_agent` | 最小示例：怎样用 LangGraph 的 ReAct 智能体自定义多轮采样 | `example/run_qwen2.5_3b.sh` 默认用 2 张卡，另有 `run_gpt_oss_20b_bf16.sh`。训练任务是必须调用计算工具才能解出的算术题 | 跟随 main | 未提及 |
| `collabllm` | CollabLLM：训练模型在多轮对话中主动收集信息 | SFT 脚本加 RL 脚本。默认模型 Qwen2.5-7B-Instruct，单机 8 卡。需要外部大模型 API 充当用户模拟器 | 跟随 main | 未提及 |
| `deepeyes` | DeepEyes：训练视觉语言模型多轮调用“放大图片”工具 | `run_deepeyes_grpo.sh`。模型路径需要自己指定，单机 8 卡，SGLang | 跟随 main | 未提及 |
| `atropos` | 接入 Atropos 环境库：采样和打分由 Atropos 完成，verl 只负责训练 | 入口是 `recipe.atropos.main_atropos`。GRPO 算法，默认模型 Qwen3-1.7B，vLLM | 没有版本文件 | 未提及 |
| `nemo_gym` | 接入 NVIDIA NeMo Gym：用其中的数学任务和办公场景智能体任务做训练 | `submit_math.sh`、`submit_workplace.sh`、`submit_multienv.sh`。默认模型 Qwen3-4B-Instruct，8 卡，vLLM | 跟随 main | 未提及 |
| `deepswe_tpu` | DeepSWE：训练模型修复真实代码仓库里的缺陷 | `run_qwen3_5_35b_deepswe.sh`、`run_qwen3_5_397b_deepswe.sh`。在 TPU 上运行，需要 GKE 集群，代码在 Kubernetes 沙箱里执行 | 跟随 main | 未提及 |
| `spo` | SPO（Single-stream Policy Optimization）：用于多轮工具调用任务的策略优化方法，训练前先用模型给训练数据做离线价值估计 | 入口是 `recipe.spo.spo_main_ppo`。单机 8 卡，vLLM。沙箱的配置方法参照 ReTool | 固定在提交 | 未提及 |
| `echo` | ECHO 算法：在 GRPO 上增加一项针对环境返回内容的交叉熵损失 | 入口是 `recipe.echo.main_ppo`。默认模型 Qwen3-8B，单机 8 卡。代码执行使用 Modal 沙箱 | 固定在提交 | 未提及 |
| `tmax` | TMax：面向终端智能体的 RL 方法 | `run_tmax_9b.sh`。默认模型 Qwen3.5-9B，16 张卡用于训练，48 张卡用于采样。代码执行使用 Modal 沙箱 | 固定在个人 fork 的提交 | 未提及 |

### 3.3 训练系统与吞吐

| recipe | 做什么 | 怎样运行 | verl 版本 | 昇腾 |
| --- | --- | --- | --- | --- |
| `async_flow` | AsyncFlow：采样与训练异步进行，允许用稍旧的权重采样 | 入口是 `recipe.async_flow.grpo_main`。提供 Qwen2.5-0.5B、Qwen2.5-7B、Qwen3-30B 三个模型在 GSM8K 上的单机脚本，另有一套 Ray 集群脚本 | 0.7.1 | ✓ 5 个脚本 |
| `fully_async_policy` | 全异步 PPO：训练器和采样器分开运行，通过消息队列连接。README 称 128 张卡上提速 2.35 到 2.67 倍 | 入口是 `recipe.fully_async_policy.fully_async_main`。脚本覆盖 Qwen2.5-7B、Qwen3-30B-A3B 等模型，训练后端有 FSDP 和 Megatron，推理引擎有 vLLM、SGLang 和 TRT-LLM | 固定在提交 | ✓ 5 个脚本 |
| `one_step_off_policy` | 训练不等一批里最长的样本，用上一步的样本补位，减少长尾造成的 GPU 空闲 | 入口是 `recipe.one_step_off_policy.main_ppo` | 固定在提交 | ✓ 1 个脚本 |
| `separation` | `fully_async_policy` 和 `one_step_off_policy` 共用的训练器代码，不能单独运行 | 只有代码和测试 | 没有版本文件 | 未提及 |
| `partial_rollout` | 同步训练中把过长的回答中途打断，下一步接着生成 | 入口是 `recipe.partial_rollout.main_ppo` 或 `verl.trainer.main_ppo`。FSDP2 训练，vLLM 采样 | 跟随 main，README 写明固定到某个提交 | △ 入口代码会自动识别昇腾 |
| `reward_queue` | 把生成回答和计算奖励分开进行，奖励计算慢时 GPU 不必等待 | 入口是 `recipe.reward_queue.main`。README 记录的实验是在 64 张 NPU 上训练 Qwen3.6-27B | 0.8.0 | △ README 有 NPU 实验，没有脚本 |
| `dynamo` | 用 NVIDIA Dynamo 做采样后端，vLLM 或 SGLang 放在 Dynamo 的路由后面 | 入口是 `verl.trainer.main_ppo`。预设配置分训练和采样共用 8 张卡、各用 8 张卡两种。README 称两种配置都在 H100 上完成了两步 RL 验证 | 固定在提交 | 未提及 |
| `specRL` | 两个子 recipe，都用于加速采样。`rl_spec` 训练一个草稿模型，并在 RL 过程中与主模型共同更新。`histoSpec` 用历史回答的片段做推测解码，README 称最高提速 2.1 倍 | `histoSpec` 的示例是 Qwen3-14B 在 32 张 H100 上训练 | 各自固定在提交，`rl_spec` 依赖个人 fork | 未提及 |
| `tpr` | Tree Prefix Reuse：多轮任务的多条轨迹开头相同，训练时复用这部分的计算 | `run_train.sh`。只支持 Megatron 后端，不支持流水线并行、专家并行和 MoE 模型 | 固定在提交 | ✓ 只面向昇腾 |

### 3.4 奖励

| recipe | 做什么 | 怎样运行 | verl 版本 | 昇腾 |
| --- | --- | --- | --- | --- |
| `fapo` | 先训练一个生成式奖励模型（FAPO-GenRM-4B），再把它接入 RL 训练为回答打分 | 分两步：先运行 `run_fapo_genrm_train.sh`，再运行 `run_fapo_7b.sh` 或 `run_fapo_32b.sh`。奖励模型可以放在 verl 进程内，也可以作为外部服务 | 跟随 main | 未提及 |
| `genrm_remote` | 把生成式奖励模型部署成独立的 vLLM 或 SGLang 服务，通过自定义的奖励函数调用 | 先启动模型服务，再运行 `run_genrm_remote.sh`（默认 4 张卡） | 跟随 main | 未提及 |

### 3.5 自博弈与蒸馏

| recipe | 做什么 | 怎样运行 | verl 版本 | 昇腾 |
| --- | --- | --- | --- | --- |
| `spin` | SPIN：模型与上一轮的自己比较来学习，不需要外部的偏好数据 | 入口是 `recipe.spin.main_spin`。默认模型 Qwen2.5-0.5B-Instruct，4 张卡 | 跟随 main，另有基线选项 | 未提及 |
| `sppo` | SPPO：用模型自己给出的偏好分数训练，不需要更强的教师模型 | 入口是 `recipe.sppo.main_sppo`。默认模型 Qwen2.5-7B-Instruct，4 张卡，SGLang 采样 | 跟随 main | 未提及 |
| `gkd` | 在线策略知识蒸馏：学生模型自己采样，教师模型给出每个 token 的概率分布，学生据此学习 | 只有 Megatron 后端，位于 `gkd/megatron`。示例是 16B 的学生模型向 DeepSeek-V3-671B 学习 | 跟随 main | 未提及 |

### 3.6 低精度

| recipe | 做什么 | 怎样运行 | verl 版本 | 昇腾 |
| --- | --- | --- | --- | --- |
| `low_precision` | FP8 训练配置：训练和采样都用 FP8，或只有采样用 FP8 | 4 个脚本，都基于 Qwen3-30B-A3B 的 DAPO 训练，后端有 Megatron 和 FSDP，另有一个使用 TRT-LLM 的版本。其中 Megatron 端到端脚本要求至少 2 个节点、每个节点 8 张 H100 | 没有版本文件，README 写明验证用的提交 | 未提及 |
| `qat` | NVFP4 W4A16 量化感知训练：训练时模拟量化误差，采样时把权重按 NVFP4 格式装入 vLLM，缩小训练与采样之间的精度差 | 4 个脚本。默认模型 Qwen3-30B-A3B，后端有 FSDP 和 Megatron，分为全部量化和只量化 FFN 两种 | 跟随 main | 未提及 |

### 3.7 SFT、评测与入门

| recipe | 做什么 | 怎样运行 | verl 版本 | 昇腾 |
| --- | --- | --- | --- | --- |
| `char_count` | 入门示例：让模型数字符，用 8GB 显存的小模型完整走通 SFT 和 GRPO | 依次运行 `create_dataset.py`、`train_sft.sh`、`train_grpo.sh`。默认模型 SmolLM2-135M，1 张卡 | 0.9.1 | 未提及 |
| `open_math_reasoning` | 端到端的 SFT 示例：数据预处理、训练、合并权重、生成回答、评测 | `run_sft_qwen3_8b.sh` 支持 FSDP2 和 Megatron 两种后端，评测用 `run_eval.sh`。默认模型 Qwen3-8B-Base | 0.9.1 | 未提及 |
| `r1` | 复现 DeepSeek-R1 及其蒸馏模型在 GPQA、LiveCodeBench、AIME 等基准上的评测分数。README 写明仍在开发中 | `data_process.py`、`main_eval.py`、`run_r1_distill_qwen.sh` | 跟随 main | 未提及 |

### 3.8 多模态与生成模型

| recipe | 做什么 | 怎样运行 | verl 版本 | 昇腾 |
| --- | --- | --- | --- | --- |
| `dance_grpo` | DanceGRPO：对文生图、文生视频模型做强化学习。有两个变体：`dance_grpo_fsdp` 和基于 MindSpeed-MM 的 `dance_grpo_mindspeed_mm` | 入口是 `recipe.dance_grpo.main_dance` 等。示例涉及的模型有 MammothModa2 和 Wan2.2-5B，打分使用 HPSv3 | README 写的是 v0.7.0 | ✓ 运行环境是昇腾 |
| `infigui-g1` | InfiGUI-G1：训练多模态模型定位图形界面里的元素，使用 AEPO 算法（多答案采样加自适应探索奖励） | `run_3b.sh`、`run_7b.sh`。单机 8 张卡，SGLang | 0.5.0 | 未提及 |
| `minicpmo` | MiniCPM-o 多模态模型的 RL 数据集处理代码，没有训练脚本 | 只有 `rl_dataset.py` | 跟随 main | 未提及 |

### 3.9 对外接口

| recipe | 做什么 | 怎样运行 | verl 版本 | 昇腾 |
| --- | --- | --- | --- | --- |
| `verl_tinker` | verl-tinker：一个服务网关，提供与 Tinker SDK 兼容的接口。已有的 Tinker 训练代码可以通过它把分布式执行交给 verl，支持 SFT、RL、蒸馏和 LoRA | 用 `verl_tinker.start` 启动服务。目录里有客户端示例 | 跟随 main | 未提及 |

## 4. 昇腾支持情况

39 个目录中，6 个有专用的昇腾启动脚本或明确的昇腾运行环境，3 个只有部分证据，其余 30 个没有提及昇腾。

| recipe | 昇腾证据 | 标注 |
| --- | --- | --- |
| `async_flow` | README 推荐昇腾环境。`requirements.txt` 依赖 `vllm-ascend==0.13.0`。目录下 5 个脚本都带有昇腾设置，例如 `ASCEND_RT_VISIBLE_DEVICES` | ✓ |
| `dance_grpo` | `dance_grpo_fsdp` 的 README 要求安装 CANN 8.5.0。两个变体的脚本都导入昇腾 toolkit 的环境变量，`dance_grpo_mindspeed_mm` 依赖 MindSpeed-MM | ✓ |
| `dapo` | 14 个文件名带 `npu` 的启动脚本，覆盖 Qwen2.5、Qwen3、Qwen3-VL 和 Qwen3-MoE，FSDP、FSDP2 和 Megatron 三种后端都有。其中 12 个的最后修改时间是 2026-09-14，另外 2 个是 2026-03 | ✓ |
| `fully_async_policy` | 5 个昇腾启动脚本：`examples/ascend/run_glm5_2_megatron_fully_async.sh`、`shell/dapo_30b_a3b_math_fsdp_npu.sh`、`shell/geo3k_qwen3vl_30b_megatron_6_2_npu_async.sh`、`shell/geo3k_qwen3vl_8b_fsdp2_16_16_npu.sh`、`shell/grpo_qwen3_235b_megatron_npu.sh` | ✓ |
| `one_step_off_policy` | `shell/grpo_qwen3_8b_gsm8k_fsdp2_8_8_npu.sh`。脚本注释写明在 Ascend Atlas 800T A3 上验证过 | ✓ |
| `tpr` | README 要求 Ascend NPU 训练栈。`run_train.sh` 使用昇腾的环境变量 | ✓ |
| `retool` | 只有 `run_qwen2_7b_sft_npu.sh` 设置了 `trainer.device=npu`，RL 脚本面向 GPU 和 TPU | △ |
| `reward_queue` | 没有昇腾启动脚本。README 记录的实验是在 64 张 NPU 上训练 Qwen3.6-27B，训练使用其中 32 张 | △ |
| `partial_rollout` | 没有昇腾启动脚本。入口 `main_ppo.py` 在昇腾上会自动把 `trainer.device` 设为 `npu` | △ |

没有提及昇腾的 30 个目录：`atropos`、`char_count`、`collabllm`、`deepeyes`、`deepswe_tpu`、`dynamo`、`echo`、`entropy`、`fapo`、`flowrl`、`genrm_remote`、`gkd`、`gvpo`、`infigui-g1`、`langgraph_agent`、`low_precision`、`minicpmo`、`nemo_gym`、`open_math_reasoning`、`prime`、`qat`、`r1`、`rep_exp`、`separation`、`specRL`、`spin`、`spo`、`sppo`、`tmax`、`verl_tinker`。

两点说明：

- `dynamo` 的服务代码里出现了昇腾相关的环境变量名 `RAY_EXPERIMENTAL_NOSET_ASCEND_RT_VISIBLE_DEVICES`，但没有昇腾的启动配置或说明，所以仍记为未提及。
- 扫描时还排除了一类误判：`gkd`、`gvpo`、`rep_exp` 的配置里有 `npu` 这个选项，那是 verl 性能分析工具的选项名，与昇腾适配无关。

这些结果与主报告 3.8 和 [recipes-docs.md 1.9](recipes-docs.md#19-实际覆盖范围) 的结论一致：面向昇腾的 recipe 和启动脚本有相当一部分放在通用的 `verl-recipe` 仓库里。本篇补充了两处部分证据：`reward_queue` 的 README 记录了 NPU 实验，`partial_rollout` 的入口代码能自动识别昇腾。

## 5. 未能核实的事项

- 没有运行任何 recipe。表中的模型和卡数来自脚本的默认值，README 自述的精度和加速倍数没有复核。
- 标为“未提及”的 30 个 recipe 能否在昇腾上运行。
- 固定在发布标签或旧提交上的 recipe 在当前 main 分支上是否仍然可用。
- README 与脚本是否处处一致。本篇只在表里写出了从脚本读到的内容，没有逐项比对两者。
