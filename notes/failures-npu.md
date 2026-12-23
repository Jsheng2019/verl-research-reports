# NPU 侧失败原因分析（上游 verl 主仓，2026-11-23 至 2026-12-22）

> 对应报告：补充报告 [6 NPU 侧近一个月的失败原因](../verl-guardianship-and-failures.md#6-npu-侧近一个月的失败原因)

> 任务：逐个分析上游 verl 主仓 NPU 侧最近一个月的失败原因（定时任务、镜像构建、PR 阶段检查），GPU 侧看护不在本文范围。

标注约定：**已核实** = 数字或日志行直接来自 GitHub API、作业日志或本地克隆；**推断** = 由时间和标题对应得出的归因；**未能核实** = 没有拿到直接证据。

## 目录

- [1. 口径与方法](#1-口径与方法)
- [2. 定时任务成功率（已核实）](#2-定时任务成功率已核实)
  - [2.1 nightly-ascend.yml 分时段与逐 job](#21-nightly-ascendyml-分时段与逐-job)
- [3. 失败原因总表](#3-失败原因总表)
- [4. 基线检查失败](#4-基线检查失败)
  - [4.1 检查的内容](#41-检查的内容)
  - [4.2 各作业的结果（已核实，取自日志中的指标行）](#42-各作业的结果已核实取自日志中的指标行)
  - [4.3 各项不达标的具体数值（已核实）](#43-各项不达标的具体数值已核实)
  - [4.4 失败的四种情况](#44-失败的四种情况)
  - [4.5 读取 A2 基线的问题及其修复](#45-读取-a2-基线的问题及其修复)
- [5. 训练与环境失败的时间线和提交对照](#5-训练与环境失败的时间线和提交对照)
- [6. 镜像构建失败](#6-镜像构建失败)
  - [6.1 SGLang A3 镜像 09-29 至 12-01 的连续失败](#61-sglang-a3-镜像-09-29-至-12-01-的连续失败)
- [7. PR 阶段的 NPU 检查](#7-pr-阶段的-npu-检查)
  - [7.1 总体（已核实）](#71-总体已核实)
  - [7.2 失败运行抽样 80 个的三类归类（已核实）](#72-失败运行抽样-80-个的三类归类已核实)
  - [7.3 未执行比例的估计（已核实抽样数，其余为推算）](#73-未执行比例的估计已核实抽样数其余为推算)
  - [7.4 排队时间（已核实，样本内 234 个已执行作业）](#74-排队时间已核实样本内-234-个已执行作业)
- [8. 未能核实的点](#8-未能核实的点)

## 1. 口径与方法

- 窗口：运行创建时间 ≥ 2026-11-23T00:00:00Z，数据取到 2026-12-23（定时任务覆盖 11-23 至 12-22 共 30 个 UTC 日）。
- 对象：`verl-project/verl` 仓库 12 个 NPU 相关工作流的定时运行，以及 15 个 NPU 工作流的 `pull_request` 事件运行。
- 方法：REST 接口取运行列表和 job 列表；失败的 job 下载完整日志后按报错特征归类。PR 事件运行最初按工作流取到的前 1000 条有截断，已按周拆窗补齐，现在 15 个工作流都无截断。
- REST 调用约 900 次（上限 3000），没有使用 GraphQL 和搜索接口。
- 原始数据在 `data/npu-failures/`，脚本在 `scripts/failures-npu/`。逐 job 的归类结果在 `data/npu-failures/final_causes.json`。基线检查的逐次明细（`baseline_detail.json`、`baseline_figures.txt`、`nightly_table.json`）在 `data/ci-q/`，由 `scripts/ci-q/` 下的脚本从上述日志解析得到。
- 与指令的偏差：指令要求 PR 失败运行抽样不超过 80 个。三类归类按 80 个执行；此外为了估计“未执行”运行的比例，另对 296 个失败运行只取了 job 列表（没有取日志），这一步超出了 80 个的上限。

## 2. 定时任务成功率（已核实）

| 工作流 | 运行数 | 成功 | 失败 | 取消 | 成功率 |
|---|---|---|---|---|---|
| `nightly_ascend.yml` | 90（30 天 × 3 个时段） | 19 | 68 | 3 | 22% |
| `nightly_ascend_glm52_top16_experts_multinode.yml` | 9（12-14 起） | 0 | 9 | 0 | 0% |
| `nightly_kimi_k3_multinode.yml` | 1 | 1 | 0 | 0 | 100% |
| `coverage-collection-npu.yml` | 19 | 12 | 7 | 0 | 63% |
| `docker-build-ascend-a2.yml` | 30 | 22 | 8 | 0 | 73% |
| `docker-build-ascend-a3.yml` | 30 | 19 | 11 | 0 | 63% |
| `docker-build-ascend-a5.yml` | 30 | 23 | 7 | 0 | 77% |
| `docker-build-ascend-sglang-a2.yml` | 30 | 7 | 23 | 0 | 23% |
| `docker-build-ascend-sglang-a3.yml` | 30 | 7 | 23 | 0 | 23% |
| `docker-build-ascend-sglang-a5.yml` | 10 | 10 | 0 | 0 | 100% |
| `schedule_doc_translate_ascend.yaml` | 4 | 2 | 2 | 0 | 50% |
| `torchaudio_ascend.yml` | 1 | 0 | 1 | 0 | 0% |
| 合计 | 284 | 122 | 159 | 3 | 43% |

成功率分母不含取消的运行。

### 2.1 `nightly-ascend.yml` 分时段与逐 job

三个 UTC 时段（17:00、18:00、19:00）各 30 次运行，成功次数依次为 1、6、12。按天看（每天三个字母依次对应三个时段，S 成功、F 失败、C 取消）：

```
11-23:CCC 11-24:FFF 11-25:FFS 11-26:FFF 11-27:FFF 11-28:FFS 11-29:FFF 11-30:FFS
12-01:FFF 12-02:FFF 12-03:FFF 12-04:FFF 12-05:FFF 12-06:FFF 12-07:FFF 12-08:FFF
12-09:FFF 12-10:FFF 12-11:FFF 12-12:FFF 12-13:FFF 12-14:FFS 12-15:FSS 12-16:FFS
12-17:FSS 12-18:FFS 12-19:FSS 12-20:FSS 12-21:FSS 12-22:SSS
```

- 三个时段全部通过的只有 12-22 一天；至少一个时段通过的有 12 天。
- 17:00 时段从 11-24 到 12-21 连续 28 次失败，12-22 首次通过。
- 作业级：每天 12 个作业，30 天共 360 个，成功 217、失败 127、取消 16。扣除取消的作业后，成功率为 63%（217/344）。

| 作业（nightlyCI_…） | 成功 | 失败 | 取消 |
|---|---|---|---|
| grpo-qwen3-30b-veomni-fsdp | 29 | 0 | 1 |
| quick_start_qwen3_0_6b_megatron_vllm | 28 | 1 | 1 |
| quick_start_qwen3_0_6b_fsdp2_vllm | 27 | 2 | 1 |
| grpo_qwen3_5_2b_fsdp_turbo_vllm | 26 | 3 | 1 |
| grpo_qwen3_5_2b_fsdp2_vllm | 26 | 3 | 1 |
| gspo-qwen3-30b-megatron-vllm | 23 | 2 | 5 |
| quick_start_qwen3_0_6b_fsdp2_sglang | 15 | 14 | 1 |
| gspo-qwen3-8b-fsdp2-vllm | 14 | 15 | 1 |
| grpo_qwen3_vl_8b_Instruct_fsdp2_vllm | 11 | 18 | 1 |
| grpo-qwen3-30b-megatron-sglang | 7 | 22 | 1 |
| quick_start_qwen3_0_6b_megatron_sglang | 7 | 22 | 1 |
| ppo-qwen3-8b-fsdp-vllm | 4 | 25 | 1 |

## 3. 失败原因总表

定时任务共有 162 个失败或取消的作业（nightly-ascend 143、coverage-collection 9、GLM-5.2 多机 9、torchaudio 1）。

| 工作流 | 取消 | 基线指标不达标 | 环境或基础设施 | 代码或依赖缺陷导致训练失败 | 合计 |
|---|---|---|---|---|---|
| nightly-ascend | 16 | 54 | 34 | 39 | 143 |
| coverage-collection-npu | 0 | 0 | 3 | 6 | 9 |
| nightly-ascend GLM-5.2 多机 | 0 | 8 | 1 | 0 | 9 |
| torchaudio-ascend | 0 | 0 | 1 | 0 | 1 |
| 合计 | 16 | 62 | 39 | 45 | 162 |

细分明细：

| 原因 | 作业数 | 工作流 | 日期范围 | 证据 |
|---|---|---|---|---|
| 基线指标不达标（见第 4 节） | 62 | nightly 54、GLM-5.2 8 | 11-24 至 12-22 | 见第 4 节 |
| 镜像缺少 `megatron.bridge` | 26 | nightly | 11-24 至 12-06，共 13 天 | [45445207792](https://github.com/verl-project/verl/actions/runs/45445207792)，最后一天 [47682981966](https://github.com/verl-project/verl/actions/runs/47682981966) |
| SGLang 版本或接口不兼容 | 22 | nightly | 12-01 至 12-14 | [46711019642](https://github.com/verl-project/verl/actions/runs/46711019642) 至 [49355893597](https://github.com/verl-project/verl/actions/runs/49355893597) |
| Triton 核 UB 溢出 | 9 | nightly 8、coverage 1 | 仅 12-08 | [48114576229](https://github.com/verl-project/verl/actions/runs/48114576229)、[48138501462](https://github.com/verl-project/verl/actions/runs/48138501462)、coverage [48090076821](https://github.com/verl-project/verl/actions/runs/48090076821) |
| HCCL 初始化失败（error code 7） | 6 | nightly | 11-24 至 11-28 | [45455631111](https://github.com/verl-project/verl/actions/runs/45455631111) 至 [46173882045](https://github.com/verl-project/verl/actions/runs/46173882045) |
| `enable_dp_attention` 参数不被接受 | 6 | nightly | 12-09 至 12-14 | [48357887956](https://github.com/verl-project/verl/actions/runs/48357887956) 至 [49344081505](https://github.com/verl-project/verl/actions/runs/49344081505) |
| 运行 180 分钟后达到作业超时 | 4 | nightly | 11-26 至 11-29 | [45873069877](https://github.com/verl-project/verl/actions/runs/45873069877)、[46046744980](https://github.com/verl-project/verl/actions/runs/46046744980)、[46173882045](https://github.com/verl-project/verl/actions/runs/46173882045)、[46293191319](https://github.com/verl-project/verl/actions/runs/46293191319) |
| 整个运行被取消，作业未开始 | 12 | nightly | 仅 11-23 | 当天三个运行在 “Initialize containers” 步骤取消，没有日志 |
| Actor 异常退出 | 3 | coverage | 12-17、12-20、12-21 | [50084281289](https://github.com/verl-project/verl/actions/runs/50084281289) 起 |
| `npu-smi` 命令失败（exit status 215） | 2 | coverage | 12-15、12-16 | [49572440306](https://github.com/verl-project/verl/actions/runs/49572440306)、[49828528477](https://github.com/verl-project/verl/actions/runs/49828528477) |
| Python `SyntaxError: unmatched ')'` | 2 | nightly | 12-07、12-08 | [47875060061](https://github.com/verl-project/verl/actions/runs/47875060061) |
| 推理引擎初始化失败 | 1 | coverage | 12-19 | [50502855253](https://github.com/verl-project/verl/actions/runs/50502855253) |
| 原因未定位 | 2 | nightly 1、coverage 1 | 12-18、12-20 | nightly [50356443477](https://github.com/verl-project/verl/actions/runs/50356443477)（跑到 step:1 后退出）；coverage [50641683366](https://github.com/verl-project/verl/actions/runs/50641683366) |
| 容器初始化失败（无日志） | 1 | coverage | 12-20 | [50641683366](https://github.com/verl-project/verl/actions/runs/50641683366) |
| 进程组初始化超时（30 分钟） | 1 | nightly | 12-20 | [50654839372](https://github.com/verl-project/verl/actions/runs/50654839372) |
| runner 或容器故障 | 1 | nightly | 11-29 | [46299139576](https://github.com/verl-project/verl/actions/runs/46299139576) |
| 扩展编译缓存目录冲突 | 1 | GLM-5.2 | 12-16 | [49853761251](https://github.com/verl-project/verl/actions/runs/49853761251) |
| torchaudio 动态库加载失败 | 1 | torchaudio | 12-22 | [51194492010](https://github.com/verl-project/verl/actions/runs/51194492010) |

几个需要说明的点：

- **“没有可解析的指标”不是独立原因。** 有 23 个作业在基线检查步骤报“训练日志中没有可解析的指标”，日志显示训练本身已经崩溃，上表按真实原因归类。
- **SGLang 不兼容的具体报错**（4 种，归为一类）：`RuntimeError: SGLang only supports sm75 and above.`、`AttributeError: 'DriverConfig' object has no attribute '_active'`、`TypeError: 'NoneType' object is not subscriptable`、`ImportError: cannot import name 'admin_auth_headers'`。
- **内存超限的基线失败为 0 次。** 62 次基线不达标中，内存实际值与基线的差值最大是 +0.41 GB，其余为 0 或负数。
- **`megatron.bridge` 缺失在统计窗口之前就开始了（已核实）。** 窗口内的 26 个作业（11-24 至 12-06）只是窗口从 11-23 开始的缘故。抽查 09-29 至 10-08 的 `grpo-qwen3-30b-megatron-sglang` 作业，报的是模型路径错误 `HFValidationError: Repo id must be in the form ...`；10-09 起报 `No module named 'megatron.bridge'`（运行 [37964596677](https://github.com/verl-project/verl/actions/runs/37964596677)，作业 113935662191），10-15、11-01、11-10、11-20 抽查的作业也是同一个报错（作业 116561315534、124917154115、129989091352、136440218292），`quick_start_qwen3_0_6b_megatron_sglang` 在 11-20 也是（作业 136472921697）。根因见第 6 节。

主 nightly 的 143 个失败或取消的作业，按具体问题归并如下（已核实）。类别名称与上面的总表一致：取消 16 个，基线指标不达标 54 个，环境或基础设施 34 个，代码或依赖缺陷导致训练失败 39 个。

| 类别 | 具体问题 | 作业数 | 日期 | 作业 |
|---|---|---|---|---|
| 取消，没有开始运行 | 11-23 的三个运行在容器初始化时被取消 | 12 | 11-23 | 全部 12 个作业 |
| 基线指标不达标 | 见第 4 节 | 54 | 11-24 至 12-21 | 4 个做基线检查的作业 |
| 环境或基础设施 | 镜像缺少 `megatron.bridge` | 26 | 11-24 至 12-06 | `grpo-qwen3-30b-megatron-sglang` 13 个，`quick_start_qwen3_0_6b_megatron_sglang` 13 个 |
| 代码或依赖缺陷 | SGLang 版本或接口不兼容 | 22 | 12-01 至 12-14 | 见下表 |
| 代码或依赖缺陷 | Triton 核 UB 溢出 | 8 | 12-08 | 8 个不同的 vLLM 作业 |
| 代码或依赖缺陷 | `enable_dp_attention` 参数不被接受 | 6 | 12-09 至 12-14 | `grpo-qwen3-30b-megatron-sglang` |
| 环境或基础设施 | HCCL 初始化失败（error code 7） | 6 | 11-24 至 11-28 | `grpo_qwen3_5_2b_fsdp2_vllm` 2 个，`gspo-qwen3-8b-fsdp2-vllm` 2 个，`grpo_qwen3_5_2b_fsdp_turbo_vllm` 1 个，`quick_start_qwen3_0_6b_fsdp2_vllm` 1 个 |
| 取消 | 运行 180 分钟后达到作业超时 | 4 | 11-26 至 11-29 | `gspo-qwen3-30b-megatron-vllm` |
| 代码或依赖缺陷 | `SyntaxError: unmatched ')'` | 2 | 12-07、12-08 | `grpo-qwen3-30b-megatron-sglang` |
| 环境或基础设施 | runner 或容器故障 | 1 | 11-29 | `grpo_qwen3_5_2b_fsdp_turbo_vllm` |
| 环境或基础设施 | 进程组初始化超时（30 分钟） | 1 | 12-20 | `grpo-qwen3-30b-megatron-sglang` |
| 代码或依赖缺陷 | 原因未定位 | 1 | 12-18 | `quick_start_qwen3_0_6b_megatron_sglang` |
| 合计 | | 143 | | |

SGLang 版本或接口不兼容的 22 个作业，按报错分：

| 报错 | 作业数 | 日期 | 作业 |
|---|---|---|---|
| `RuntimeError: SGLang only supports sm75 and above.` | 8 | 12-09 至 12-12 | `quick_start_qwen3_0_6b_fsdp2_sglang` 4 个，`quick_start_qwen3_0_6b_megatron_sglang` 4 个 |
| `AttributeError: 'DriverConfig' object has no attribute '_active'` | 6 | 12-01 至 12-14 | `quick_start_qwen3_0_6b_fsdp2_sglang` 4 个，`quick_start_qwen3_0_6b_megatron_sglang` 2 个 |
| `ImportError: cannot import name 'admin_auth_headers'` | 4 | 12-07、12-08 | 两个 SGLang 的 quick start 作业各 2 个 |
| `TypeError: 'NoneType' object is not subscriptable` | 4 | 12-03 至 12-06 | `quick_start_qwen3_0_6b_fsdp2_sglang` |

补充报告 6.2 节把上表中的“镜像缺少 `megatron.bridge`”“SGLang 版本或接口不兼容”“`enable_dp_attention`”三类合并称为“运行环境缺少组件或版本不兼容”，把 4 个运行超时的作业计入“环境或基础设施问题”。两处的分类名称不同，作业数相同。

## 4. 基线检查失败

### 4.1 检查的内容

**基线是什么。** 基线是一份参照值。先在一个认为正常的版本上运行一次训练，把 5 个指标记进一个文本文件，以后每次 nightly 运行都与它比较。每个作业有一份基线文件，位于配套仓库的 `baseline/a3/nightly_log/<作业>/baseline_<作业>.txt`。例如 PPO 作业的基线：

```text
actor/perf/max_memory_allocated_gb:22.231838
timing_s/step:74.86
perf/throughput:68.56
critic/rewards/mean:0.3321022
training/rollout_probs_diff_mean:0.00411193
```

**为什么要有基线。** 只看退出码只能发现训练崩溃，发现不了训练变慢、更占内存或效果变化。吞吐和单步耗时反映训练是否变慢，内存反映显存占用是否升高。`critic/rewards/mean` 是训练批次的平均奖励（`verl/trainer/ppo/metric_utils.py:562`），用来反映训练效果是否偏离正常值。`training/rollout_probs_diff_mean` 是推理引擎和训练模型对同一段回答算出的对数概率之差的平均值（`verl/trainer/utils/debug/metrics.py:78,129`），用来反映训练和推理是否一致。`perf/throughput` 的定义是总 token 数除以耗时和卡数之积（`verl/trainer/ppo/metric_utils.py:689`）。

**哪些作业做这项检查。** 主 nightly 的 12 个作业中有 5 个做基线检查：`ppo-qwen3-8b-fsdp-vllm`、`grpo_qwen3_vl_8b_Instruct_fsdp2_vllm`、`gspo-qwen3-8b-fsdp2-vllm`、`gspo-qwen3-30b-megatron-vllm` 和 `grpo-qwen3-30b-megatron-sglang`。其余 7 个作业只看退出码。GLM-5.2 多机 nightly 也做基线检查。DAPO 作业的检查被注释掉了，注释写的原因是性能指标不稳定。

检查脚本（`verl-ascend-recipe/baseline/check_npu.py`）和基线文件在配套仓库的 `baseline/` 目录下，nightly 运行时从 `main` 分支下载。脚本从训练日志中取出 5 个指标，逐项与基线文件比较。任何一项不达标，作业就失败。

| 指标 | 取值方式 | 通过条件 | 判定方向 |
|---|---|---|---|
| 内存 `actor/perf/max_memory_allocated_gb` | 最后一步的值 | 不超出基线 1 GB | 单向，只拦升高 |
| 吞吐 `perf/throughput` | 第 5 至 14 步的平均值 | 下降不超过 5% | 单向，只拦变慢 |
| 单步耗时 `timing_s/step` | 第 5 至 14 步的平均值 | 上升不超过 5% | 单向，只拦变慢 |
| 奖励 `critic/rewards/mean` | 第 5 至 14 步的平均值 | 与基线相差不超过 0.05 | 双向 |
| rollout 概率差 `training/rollout_probs_diff_mean` | 第 5 至 14 步的平均值 | 相对变化不超过 5% | 双向 |

内存只在最后一步取值，并且只拦升高。脚本注释写明的原因是 rollout 采样每晚有约 3 GB 的波动，占用降低不算回退。

**一次实际的检查输出。** 下面是 `ppo-qwen3-8b-fsdp-vllm` 在 12-21 的输出，A 是本次运行的值，B 是基线：

```text
【内存，超出基线>1GB】actor/perf/max_memory_allocated_gb | A=15.166973 B=22.231838 | 差值=-7.064865
【性能，下降幅度<=5%】perf/throughput                  | A=73.918133 B=68.560000 | 变化=7.82%
【性能，上升幅度<=5%】timing_s/step                    | A=67.527821 B=74.860000 | 变化=-9.79%
【精度，绝对值差值<=0.05】critic/rewards/mean          | A=0.401562 B=0.332102   | 差值=0.069460
【精度，变化率<=5%】training/rollout_probs_diff_mean   | A=0.004021 B=0.004112   | 变化=-2.21%
```

这次运行的内存更少，吞吐更高，单步耗时更短。作业失败只因为奖励比基线高出 0.069，超过 0.05 的阈值。

### 4.2 各作业的结果（已核实，取自日志中的指标行）

数据窗口内主 nightly 的每个作业排了 30 次运行（11-23 至 12-22，每天 1 次）。11-23 的运行在容器初始化时被取消，没有计入下表。

| 作业 | 实际运行 | 通过 | 基线不达标 | 不达标的指标和次数 |
|---|---|---|---|---|
| ppo-qwen3-8b-fsdp-vllm | 29 | 4 | 24 | rewards 21，probs_diff 12，吞吐 6，单步耗时 6 |
| grpo_qwen3_vl_8b | 29 | 11 | 17 | probs_diff 12，吞吐 5，单步耗时 3 |
| gspo-qwen3-8b | 29 | 14 | 12 | probs_diff 12 |
| gspo-qwen3-30b | 25 | 23 | 1 | probs_diff 1 |
| grpo-qwen3-30b-megatron-sglang | 29 | 7 | 0 | 22 次失败都发生在训练阶段，没有产出指标 |
| GLM-5.2 多机 | 9 | 0 | 8 | probs_diff 8，rewards 7 |

一次运行可以同时有多项不达标，所以各项次数之和大于作业数。把多机 nightly 算在内，共有 62 次基线不达标：probs_diff 45 次，rewards 28 次，吞吐 11 次，单步耗时 9 次，内存 0 次。62 次中内存的实际值最多只比基线高 0.41 GB（gspo-qwen3-8b，12-01）。

做基线检查的 5 个主 nightly 作业实际运行 141 次，通过 59 次。只看退出码的 7 个作业运行 203 次，通过 158 次。

### 4.3 各项不达标的具体数值（已核实）

| 作业 | 指标 | 日期范围 | 次数 | 实际值 | 基线 | 差值或变化 |
|---|---|---|---|---|---|---|
| grpo_qwen3_vl_8b | probs_diff | 12-01 至 12-13 | 12 | 0.00468 至 0.00481 | 0.00543（A2） | −11.5% 至 −13.9% |
| gspo-qwen3-8b | probs_diff | 12-01 至 12-13 | 12 | 0.00409 至 0.00417 | 0.00457（A2） | −8.8% 至 −10.6% |
| ppo-qwen3-8b | probs_diff | 11-25 至 12-13 | 12 | 0.00406 至 0.00463 | 0.00440（A2） | −7.6% 至 +5.2% |
| ppo-qwen3-8b | rewards | 11-25 至 12-13 | 14 | 0.277 至 0.470 | 0.332 | −0.056 至 +0.138 |
| ppo-qwen3-8b | rewards | 12-14 至 12-21 | 7 | 0.386 至 0.442 | 0.332 | +0.054 至 +0.110 |
| ppo-qwen3-8b | 吞吐 | 11-25 至 12-07 | 6 | 55.7 至 57.1 | 68.56 | −16.7% 至 −18.8% |
| ppo-qwen3-8b | 单步耗时 | 11-25 至 12-07 | 6 | 85.3 至 89.6 秒 | 74.86 秒 | +14.0% 至 +19.7% |
| grpo_qwen3_vl_8b | 吞吐 | 11-24 至 11-30 | 5 | 149.1 至 152.8 | 161.6 | −5.4% 至 −7.7% |
| grpo_qwen3_vl_8b | 单步耗时 | 11-24 至 11-28 | 3 | 91.3 至 92.2 秒 | 86.75 秒 | +5.3% 至 +6.2% |
| gspo-qwen3-30b | probs_diff | 12-16 | 1 | 0.00531 | 0.00560 | −5.19% |
| GLM-5.2 多机 | probs_diff | 12-14 至 12-22 | 8 | 0.539 至 0.549 | 0.00521 | 相差约 100 倍 |
| GLM-5.2 多机 | rewards | 12-14 至 12-22 | 7 | −0.800 至 −0.727 | −0.673 | −0.126 至 −0.053 |

ppo-qwen3-8b-fsdp-vllm 通过的 4 次运行中，rewards 与基线的差值分别是 +0.049（11-24）、+0.010（11-26）、+0.030（12-20）和 +0.043（12-22）。

### 4.4 失败的四种情况

1. **读错基线，已修复：24 次。** 见 4.5 节。
2. **基线过旧：ppo-qwen3-8b-fsdp-vllm 的 rewards。** 基线 0.332 是 2026-08-24 采集的（配套仓库提交 f2920b4），此后没有更新。12-14 之后的 9 次运行中，rewards 的实际值是 0.363 至 0.442，全部高于基线，7 次超出阈值。同期的吞吐比基线高 0.8% 至 8.4%。
3. **基线与运行条件不一致：GLM-5.2 多机 nightly，8 次。** 基线是 11-03 采集的（提交 1fb61b8），12-03 只调高了内存一项（提交 2fce7c4）。
4. **吞吐和单步耗时不达标：11 次运行。** 全部发生在 11-24 至 12-07，12-07 之后没有再出现。原因未能核实。

rewards 和 probs_diff 是双向判定，数值变好也会失败。probs_diff 的基线只有 0.004 至 0.006，5% 的相对阈值很容易触发。

基线检查要可靠，需要两个条件：每次运行的条件与采集基线时相同，包括硬件、代码、镜像和测试配置，条件变化后重新采集基线；阈值与指标自身的波动范围相适应。

### 4.5 读取 A2 基线的问题及其修复

- **问题（已核实）。** 12-13 之前，nightly 作业在 A3 机器上运行，却读取 `a2/nightly_log/…` 目录下的基线。例如 [46932160959](https://github.com/verl-project/verl/actions/runs/46932160959)（12-02）的日志里基线地址是 `…/a2/nightly_log/run_ppo_qwen3-8b_fsdp_npu/…`。
- **修复涉及两个提交。** 配套仓库 [verl-ascend-recipe#219](https://github.com/verl-project/verl-ascend-recipe/pull/219)（12-13）发布 A3 基线并重新校准 probs_diff；主仓 [#9187](https://github.com/verl-project/verl/pull/9187)（12-14）把 4 处基线路径从 `a2/` 改为 `a3/`。
- **修复后的效果（已核实）。** grpo_qwen3_vl_8b 和 gspo-qwen3-8b 的 probs_diff 失败在 12-13 之后没有再出现。
- **A3 基线文件只改了一个值（已核实，本地克隆比对）。** ppo、gspo-qwen3-8b、qwen3_vl 三个作业的 A3 基线文件与 A2 文件相比，只有 `training/rollout_probs_diff_mean` 一行不同；内存、吞吐、单步耗时、rewards 四个值与 A2 文件完全相同。ppo 的 A2 与 A3 文件对比见 [49598391575](https://github.com/verl-project/verl/actions/runs/49598391575)（12-15）：基线地址已是 `a3/`，但内存基线仍是 22.23 GB，实际为 15.17 GB；rewards 基线仍是 0.332。
- **因此 ppo 仍然每天失败（已核实）。** 12-14 至 12-22 的 9 次运行中有 7 次只因 `critic/rewards/mean` 越界而失败。
- **GLM-5.2 多机基线与当前结果差距很大。** probs_diff 相差约 100 倍，吞吐高 41% 至 48%，单步耗时低 26% 至 32%，而内存完全相等。这个作业 12-14 才加入，9 次全部失败，窗口内没有通过记录（[49342704074](https://github.com/verl-project/verl/actions/runs/49342704074) 至 [51117398358](https://github.com/verl-project/verl/actions/runs/51117398358)）。基线是否在相同配置下采集，未能核实。

## 5. 训练与环境失败的时间线和提交对照

| 现象 | 日期 | 相关提交 | 把握 |
|---|---|---|---|
| 两个 Megatron 作业报 `No module named 'megatron.bridge'`，窗口内 11-24 至 12-06 有 26 次，实际从 10-09 开始 | 10-09 至 12-06 | 09-29 合入的 [#8051](https://github.com/verl-project/verl/pull/8051) 使 SGLang 镜像构建持续失败，标签停在 09-28 的旧镜像；12-07 合入的 [#8955](https://github.com/verl-project/verl/pull/8955) 切换到 CANN 9.1.0 镜像后报错消失 | 已核实，见 6.1 节 |
| grpo-qwen3-30b-megatron-sglang 报 `SyntaxError` | 12-07、12-08 | 未找到对应提交 | 报错已核实；来源未能核实 |
| 8 个 nightly 作业和 1 个 coverage 作业报 Triton `ub overflow, requires 2129920 bits while 1572864 bits available`（`verl/workers/kernel/linear_cross_entropy/triton/lce_asc.py:634`） | 仅 12-08 | 当天合入 [#9106](https://github.com/verl-project/verl/pull/9106)；次日合入 [#9146](https://github.com/verl-project/verl/pull/9146)（标题为避免 Ascend 910 UB overflow），12-09 nightly 恢复 | 报错已核实；归因是推断 |
| SGLang 作业集中失败（`admin_auth_headers` 导入错误、`sm75`、`_active`、`NoneType`） | 12-07 至 12-14 | 12-09 合入 [#9134](https://github.com/verl-project/verl/pull/9134)（Ascend A2/A3 升级 SGLang v1.0.0）；12-15 合入 [#9189](https://github.com/verl-project/verl/pull/9189)（恢复 Ascend SGLang nightly 测试）后转绿 | 报错已核实；归因是推断 |
| grpo-qwen3-30b-megatron-sglang 报 `Unexpected keyword argument 'enable_dp_attention'` | 12-09 至 12-14 | 12-15 起恢复通过，可能与 #9189 有关 | 报错已核实；归因是推断 |
| HCCL `hcclCommInitRootInfoConfig … error code is 7` | 11-24 至 11-28 | 未见对应提交 | 报错已核实；原因未能核实 |
| gspo-qwen3-30b 运行满 180 分钟被取消 | 11-26 至 11-29 | 作业配置为 `timeout-minutes: 180`，4 次的时长都是 180 分钟 | 时长和配置已核实；是否卡在同一位置未能核实 |

这是窗口内暴露的一个有效性问题：#9106 合入当天主仓的 nightly 立即失败，#9146 修复后才恢复，中间约 1 天；grpo-qwen3-30b-megatron-sglang 在窗口内 11-24 到 12-14 每天失败，再往前抽查 10-09、10-15、11-01、11-10、11-20 也都失败；另一个 Megatron 作业（quick_start_qwen3_0_6b_megatron_sglang）在 11-24 至 12-18 失败 22 次，SGLang 作业（quick_start_qwen3_0_6b_fsdp2_sglang）的 14 次失败都发生在 12-01 至 12-14。主仓合入前的检查没有拦住这些只影响 NPU 的问题。

## 6. 镜像构建失败

抽样 10 次失败的构建，共取到 14 个失败 job 的日志。

| 抽中的构建 | 失败步骤 | 报错特征 | 类别 |
|---|---|---|---|
| SGLang A2 [45211980394](https://github.com/verl-project/verl/actions/runs/45211980394)（11-23）、A3 [46163033885](https://github.com/verl-project/verl/actions/runs/46163033885)（11-28） | Build and push images Quay | `ERROR: Package 'megatron-core' requires a different Python: 3.11.14 not in '>=3.12'` | 依赖版本不兼容 |
| SGLang A2 [47861468804](https://github.com/verl-project/verl/actions/runs/47861468804)（12-07）、[49131513858](https://github.com/verl-project/verl/actions/runs/49131513858)（12-13）、[50647548307](https://github.com/verl-project/verl/actions/runs/50647548307)（12-20）、A3 [50095665906](https://github.com/verl-project/verl/actions/runs/50095665906)（12-17） | Build and push images Quay | 从 `gitcode.com/Ascend/pytorch/releases/download/v7.3.0-pytorch2.8.0/` 下载 `torch_npu-2.8.0.post2` wheel 时返回 `HTTP … 418` | 外部下载源不可用 |
| A2 [48345730106](https://github.com/verl-project/verl/actions/runs/48345730106)（12-09） | Build and push by digest | `apt-get update` 报 `File has unexpected size … Mirror sync in progress?` | Ubuntu 软件源同步中 |
| A3 [49879549750](https://github.com/verl-project/verl/actions/runs/49879549750)（12-16） | merge：Set up Docker Buildx | Docker Hub 返回 `429 Too Many Requests` | Docker Hub 拉取限流 |
| A5 [50666930103](https://github.com/verl-project/verl/actions/runs/50666930103)（12-20） | Build and push by digest（main 和 v0.10.0 镜像，arm64 与 amd64 共 4 个 job） | `No matching distribution found for memfabric-hybrid==1.3.2.dev20261216`，出在 `cd vllm-ascend && pip install -r requirements.txt` | 依赖的预发布版本不存在 |
| A2 [51105158515](https://github.com/verl-project/verl/actions/runs/51105158515)（12-22） | Build and push by digest | 基础镜像 `swr.cn-south-1.myhuaweicloud.com/ascendhub/cann:9.3.0-910b-ubuntu22.04-py3.12: not found` | 基础镜像标签不存在 |

- **SGLang 镜像构建成功率只有 23%。** A2 和 A3 的每日构建结果逐日相同：11-23 至 12-01 失败，12-02 至 12-06 成功，12-07 至 12-20 失败，12-21 起成功。12-21 合入了 [#9303](https://github.com/verl-project/verl/pull/9303)（升级 torch-npu 和 triton-ascend），与恢复时间吻合（归因是推断）。
- **12-16 至 12-22 三个基础镜像连续 7 天构建失败。** 抽样只覆盖了其中 3 天。12-17 至 12-21 的运行时长都在 21 至 28 分钟，与 12-20 抽到的 `memfabric-hybrid` 失败相近，但原因相同属于推断。12-22 A3、A5 构建运行了 94 至 111 分钟后失败，原因未能核实。
- **CI 确实一直停在旧镜像上。** nightly 的 SGLang 作业包列表在 12-06 及之前是 Python 3.11.14、torch 2.8.0、sglang 0.5.10、transformers 5.12.1、mbridge 0.15.1、megatron-core 0.16.2（作业 138626960080，11-24），与 #8051 之前的 Dockerfile 栈一致；12-07 起变为 Python 3.12.13、sglang 0.5.20、已安装 megatron-bridge（作业 146824410532）。

### 6.1 SGLang A3 镜像 09-29 至 12-01 的连续失败

- **构建结果。** `docker-build-ascend-sglang-a3.yml` 的定时构建在 09-29 至 12-01 期间 62 次失败、2 次取消，没有成功；同一时期 3 次 push 触发的构建也都失败。最后一次成功是 09-28 16:05 的定时构建（提交 `00094bd9`）。12-02 起恢复成功（12-02 至 12-06）。
- **失败原因。** 09-29 08:11 合入的 #8051 把 `Dockerfile.ascend.sglang_8.5.0_a2/a3` 里的 Megatron-LM 从 `core_r0.16.0`（配 `pip install mbridge`）换成 `core_v0.18.0` + MindSpeed-Bridge + Megatron-Bridge。SGLang 8.5 的基础镜像是 `cann:8.5.0-a3-ubuntu22.04-py3.11`（Python 3.11.14），而 `megatron-core` 0.18 要求 Python >= 3.12，构建在 `pip install -e Megatron-LM` 一步报 `ERROR: Package 'megatron-core' requires a different Python: 3.11.14 not in '>=3.12'` 后中止。抽样的 12 个失败定时构建中 10 个是这个错误（10-01、10-06、10-15、10-25、11-01、11-05、11-15、11-20、11-25、12-01）；另有 10-10 是 pip 从 mirrors.aliyun.com 下载 `transformers-5.3.0` 返回 404，09-29 是 arm64 模拟的 `apt-get` 步骤失败，11-10 是 HTTP/2 连接错误。
- **同一时期 vLLM A3 镜像构建正常。** vLLM 的 A3 镜像用 `cann:9.1.0-a3-ubuntu22.04-py3.12`（Python 3.12），同样的 `core_v0.18.0` 能装上；#8051 只改了 SGLang 的两个 Dockerfile，没有升 SGLang 的基础镜像。
- **12-02 之后的恢复和切换。** 12-02 合入的 #8937 把 CANN 8.5 的 SGLang Dockerfile 改名为 `Dockerfile.ascend.sglang_8.5.0_a3_v0.9.1` 并恢复为 v0.9.1 的依赖栈（Megatron-LM 提交 `ddc0d677`、mbridge），构建恢复成功；这个镜像只配 v0.9.1 代码，不含 `megatron.bridge`。11-30 合入的 #8890 新增 CANN 9.1.0 的 SGLang 镜像（Python 3.12，带 MindSpeed-Bridge 和 Megatron-Bridge v0.5.0），当时发布到 `latest-sglang-cann9.1.0-a3-ubuntu`；12-07 02:10 合入的 #8955 把它发布到 `latest-sglang-a3-ubuntu`，当晚 nightly 的 SGLang 作业环境从 Python 3.11.14、torch 2.8.0 变为 Python 3.12.13、sglang 0.5.20，包列表里出现 megatron-bridge，`megatron.bridge` 报错消失。

## 7. PR 阶段的 NPU 检查

### 7.1 总体（已核实）

15 个 NPU 工作流在窗口内共有 12,775 次 `pull_request` 事件运行。

| 结论 | 运行数 | 占比 |
|---|---|---|
| `action_required`（等待审批，未执行） | 7,097 | 55.6% |
| `failure` | 3,004 | 23.5% |
| `success` | 1,693 | 13.2% |
| `cancelled` | 744 | 5.8% |
| `skipped` | 237 | 1.9% |

- 7,097 次 `action_required` 运行全部来自 fork 仓库，创建时间和更新时间相同；抽查 1 次，job 数为 0，即从未执行。
- 按触发提交统计（共 1,597 个提交）：919 个（57.5%）没有任何 NPU 检查执行，509 个至少一次失败，120 个已执行的全部通过，49 个通过或被取消。
- `action_required` 的占比按周上升：11-23 周 43.9%，11-30 周 54.9%，12-07 周 52.6%，12-14 周 71.5%。

### 7.2 失败运行抽样 80 个的三类归类（已核实）

按工作流分层抽样 80 个失败运行，结果 67 个没有任何 job，13 个实际执行过。

| 类别 | 数量 | 说明 |
|---|---|---|
| 未执行：等待审批直到 PR 合入 | 67 | 见下 |
| 在 PR 合入前后 120 秒内结束 | 0 | 13 个执行过的运行里，6 个能对应到 PR，结束时间都不在合入前后 120 秒内；另 7 个对应不到 PR |
| 测试步骤失败 | 7 | 都是运行时错误，没有断言失败 |
| 环境或基础设施失败 | 6 | |

- **67 个未执行的运行。** 运行页面显示 “This workflow run required approval but was not approved before it expired.”（抽查 7 个不同的运行，说法一致，例如 [46267108830](https://github.com/verl-project/verl/actions/runs/46267108830)）。其中 31 个运行能对应到 PR，共 20 个不同的 PR，全部已合入；这些运行的结束时间与 PR 合入时间相差 1 至 6 秒。也就是说，这 20 个 PR 合入时，对应的 NPU 检查还在等待审批，始终没有运行。其余 36 个运行对应不到 PR。
- **7 个测试步骤失败：**
  - [48022234818](https://github.com/verl-project/verl/actions/runs/48022234818)：SGLang `ImportError: cannot import name 'admin_auth_headers'`
  - [47692043230](https://github.com/verl-project/verl/actions/runs/47692043230)：SGLang `TypeError: 'NoneType' object is not subscriptable`
  - [45850225113](https://github.com/verl-project/verl/actions/runs/45850225113)：`TypeError: export_weights() got an unexpected keyword argument 'skip_frozen_ple'`
  - [47074448302](https://github.com/verl-project/verl/actions/runs/47074448302)：`ImportError: cannot import name 'KVBatchMeta'`
  - [48271102337](https://github.com/verl-project/verl/actions/runs/48271102337)：Triton `MLIRCompilationError`（linear cross entropy，与 12-08 nightly 的问题相同）
  - [45440701441](https://github.com/verl-project/verl/actions/runs/45440701441)：`RuntimeError: Cannot re-initialize NPU in forked subprocess`
  - [45770420265](https://github.com/verl-project/verl/actions/runs/45770420265)：`ChildFailedError`，日志里没有根因
- **6 个环境失败：**
  - HCCL `error code is 7`：[45421247036](https://github.com/verl-project/verl/actions/runs/45421247036)、[46362981150](https://github.com/verl-project/verl/actions/runs/46362981150)
  - `npu-smi` 返回 exit status 215：[49196680871](https://github.com/verl-project/verl/actions/runs/49196680871)
  - `EADDRINUSE, address already in use`：[45740171063](https://github.com/verl-project/verl/actions/runs/45740171063)、[46395820858](https://github.com/verl-project/verl/actions/runs/46395820858)、[48504209278](https://github.com/verl-project/verl/actions/runs/48504209278)

### 7.3 未执行比例的估计（已核实抽样数，其余为推算）

另取 296 个失败运行（去重后），其中 232 个没有任何 job，占 78.4%（95% 置信区间 73.7% 至 83.1%）。

按这个比例推算：3,004 个失败运行中约 2,214 至 2,495 个从未执行。于是 12,775 次 PR 触发的 NPU 运行中，实际执行过的约 2,950 至 3,230 个（23% 至 25%），其余约 73% 至 75% 没有执行。已执行的运行中成功约占 53% 至 57%。

这些是推算值。`cancelled` 的 744 个运行里有多少真正执行过，未能核实。

### 7.4 排队时间（已核实，样本内 234 个已执行作业）

PR 阶段作业从触发到开始运行：中位数 67 分钟，90 分位 1,082 分钟，最长 1,848 分钟。nightly 作业的排队时间中位数为 0 分钟，90 分位 1 分钟，最长 94 分钟。

## 8. 未能核实的点

- `action_required` 运行对应的 PR 是否仍然打开，没有逐个确认；由“合入时未审批的运行会过期失败”推断它们属于尚未合入的 PR。
- 7 个执行过的抽样失败运行和 36 个未执行的抽样失败运行对应不到 PR，无法判断 PR 的状态。
- `SyntaxError`、HCCL error code 7、12-18 的 quick_start Megatron SGLang 失败、12-20 coverage 的两个失败，根因没有定位。
- GLM-5.2 多机基线的采集条件，以及 12-17 至 12-21 三个基础镜像构建失败的具体原因。
- `ppo-qwen3-8b` 和 `grpo_qwen3_vl_8b` 的吞吐、单步耗时基线是在什么条件下采集的，以及 11-24 至 12-07 低于基线、之后恢复的原因。
- GPU 侧的看护机制和成功率由另一个分析负责，本文没有涉及。
