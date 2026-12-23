# NPU 侧失败原因分析（上游 verl 主仓，2026-11-23 至 2026-12-22）

> 任务：逐个分析上游 verl 主仓 NPU 侧最近一个月的失败原因（定时任务、镜像构建、PR 阶段检查），GPU 侧看护不在本文范围。

标注约定：**已核实** = 数字或日志行直接来自 GitHub API、作业日志或本地克隆；**推断** = 由时间和标题对应得出的归因；**未能核实** = 没有拿到直接证据。

## 1. 口径与方法

- 窗口：运行创建时间 ≥ 2026-11-23T00:00:00Z，数据取到 2026-12-23（定时任务覆盖 11-23 至 12-22 共 30 个 UTC 日）。
- 对象：`verl-project/verl` 仓库 12 个 NPU 相关工作流的定时运行，以及 15 个 NPU 工作流的 `pull_request` 事件运行。
- 方法：REST 接口取运行列表和 job 列表；失败的 job 下载完整日志后按报错特征归类。PR 事件运行最初按工作流取到的前 1000 条有截断，已按周拆窗补齐，现在 15 个工作流都无截断。
- REST 调用约 900 次（上限 3000），没有使用 GraphQL 和搜索接口。
- 原始数据在 `data/npu-failures/`，脚本在 `scripts/failures-npu/`。逐 job 的归类结果在 `data/npu-failures/final_causes.json`。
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
- **内存超限的基线失败为 0 次。** 所有基线检查里内存指标的差值都是 0 或负数。

## 4. 基线检查失败

检查脚本（`verl-ascend-recipe/baseline/check_npu.py`）把第 5 至 14 步的平均值和基线文件比较：内存最多多 1 GB，吞吐最多降 5%，单步耗时最多升 5%，`critic/rewards/mean` 差值绝对值不超过 0.05，`training/rollout_probs_diff_mean` 变化不超过 5%。

### 4.1 各作业情况（已核实，取自日志中的指标行）

| 作业 | 基线目录 | 失败次数 | 失败的指标 |
|---|---|---|---|
| ppo-qwen3-8b-fsdp-vllm | a2 | 15 | 吞吐 −18.8% 至 +9.0%，单步耗时 −10.0% 至 +19.7%，rewards 差值 −0.06 至 +0.14，probs_diff −7.6% 至 +5.2%（各项在不同日期越界） |
| ppo-qwen3-8b-fsdp-vllm | a3 | 7 | 只有 `critic/rewards/mean`：当前 0.386 至 0.442，基线 0.332；吞吐反而高 0.8% 至 8.4% |
| grpo_qwen3_vl_8b | a2 | 17 | 11-24 至 11-30 吞吐最多降 7.7%、单步耗时最多升 6.2%；12-01 至 12-13 `rollout_probs_diff_mean` 最多降 13.9% |
| gspo-qwen3-8b | a2 | 12 | `rollout_probs_diff_mean` 降 8.8% 至 10.6%（当前约 0.0041，基线 0.00457） |
| gspo-qwen3-30b | a3 | 1 | 12-16 `rollout_probs_diff_mean` 降 5.19%，刚过 5% 的阈值 |
| GLM-5.2 多机 | a3 | 8 | 每天 `rollout_probs_diff_mean` 当前约 0.54、基线 0.0052；其中 7 天 `critic/rewards/mean` 差值 0.053 至 0.126 |

### 4.2 读取 A2 基线的问题及其修复

- **问题（已核实）。** 12-13 之前，nightly 作业在 A3 机器上运行，却读取 `a2/nightly_log/…` 目录下的基线。例如 [46932160959](https://github.com/verl-project/verl/actions/runs/46932160959)（12-02）的日志里基线地址是 `…/a2/nightly_log/run_ppo_qwen3-8b_fsdp_npu/…`。
- **修复涉及两个提交。** 配套仓库 [verl-ascend-recipe#219](https://github.com/verl-project/verl-ascend-recipe/pull/219)（12-13）发布 A3 基线并重新校准 probs_diff；主仓 [#9187](https://github.com/verl-project/verl/pull/9187)（12-14）把 4 处基线路径从 `a2/` 改为 `a3/`。
- **修复后的效果（已核实）。** grpo_qwen3_vl_8b 和 gspo-qwen3-8b 的 probs_diff 失败在 12-13 之后没有再出现。
- **A3 基线文件只改了一个值（已核实，本地克隆比对）。** ppo、gspo-qwen3-8b、qwen3_vl 三个作业的 A3 基线文件与 A2 文件相比，只有 `training/rollout_probs_diff_mean` 一行不同；内存、吞吐、单步耗时、rewards 四个值与 A2 文件完全相同。ppo 的 A2 与 A3 文件对比见 [49598391575](https://github.com/verl-project/verl/actions/runs/49598391575)（12-15）：基线地址已是 `a3/`，但内存基线仍是 22.23 GB，实际为 15.17 GB；rewards 基线仍是 0.332。
- **因此 ppo 仍然每天失败（已核实）。** 12-14 至 12-21 的 8 次运行中有 7 次只因 `critic/rewards/mean` 越界而失败。
- **GLM-5.2 多机基线与当前结果差距很大。** probs_diff 相差约 100 倍，吞吐高 41% 至 48%，单步耗时低 26% 至 32%，而内存完全相等。这个作业 12-14 才加入，9 次全部失败，窗口内没有通过记录（[49342704074](https://github.com/verl-project/verl/actions/runs/49342704074) 至 [51117398358](https://github.com/verl-project/verl/actions/runs/51117398358)）。基线是否在相同配置下采集，未能核实。

## 5. 训练与环境失败的时间线和提交对照

| 现象 | 日期 | 相关提交 | 把握 |
|---|---|---|---|
| 两个 Megatron 作业报 `No module named 'megatron.bridge'`，每天 2 个作业 | 11-24 至 12-06 | 12-07 合入 [#9085](https://github.com/verl-project/verl/pull/9085)（升级 MindSpeed-Bridge）和 [#9029](https://github.com/verl-project/verl/pull/9029)（新增 A2/A3/A5 镜像）后不再出现 | 报错已核实；由哪个提交修复是推断 |
| grpo-qwen3-30b-megatron-sglang 报 `SyntaxError` | 12-07、12-08 | 未找到对应提交 | 报错已核实；来源未能核实 |
| 8 个 nightly 作业和 1 个 coverage 作业报 Triton `ub overflow, requires 2129920 bits while 1572864 bits available`（`verl/workers/kernel/linear_cross_entropy/triton/lce_asc.py:634`） | 仅 12-08 | 当天合入 [#9106](https://github.com/verl-project/verl/pull/9106)；次日合入 [#9146](https://github.com/verl-project/verl/pull/9146)（标题为避免 Ascend 910 UB overflow），12-09 nightly 恢复 | 报错已核实；归因是推断 |
| SGLang 作业集中失败（`admin_auth_headers` 导入错误、`sm75`、`_active`、`NoneType`） | 12-07 至 12-14 | 12-09 合入 [#9134](https://github.com/verl-project/verl/pull/9134)（Ascend A2/A3 升级 SGLang v1.0.0）；12-15 合入 [#9189](https://github.com/verl-project/verl/pull/9189)（恢复 Ascend SGLang nightly 测试）后转绿 | 报错已核实；归因是推断 |
| grpo-qwen3-30b-megatron-sglang 报 `Unexpected keyword argument 'enable_dp_attention'` | 12-09 至 12-14 | 12-15 起恢复通过，可能与 #9189 有关 | 报错已核实；归因是推断 |
| HCCL `hcclCommInitRootInfoConfig … error code is 7` | 11-24 至 11-28 | 未见对应提交 | 报错已核实；原因未能核实 |
| gspo-qwen3-30b 运行满 180 分钟被取消 | 11-26 至 11-29 | 作业配置为 `timeout-minutes: 180`，4 次的时长都是 180 分钟 | 时长和配置已核实；是否卡在同一位置未能核实 |

这是窗口内暴露的一个有效性问题：#9106 合入当天主仓的 nightly 立即失败，#9146 修复后才恢复，中间约 1 天；grpo-qwen3-30b-megatron-sglang 从 11-24 到 12-14 每天失败，另一个 Megatron 作业（quick_start_qwen3_0_6b_megatron_sglang）在 11-24 至 12-18 失败 22 次，SGLang 作业（quick_start_qwen3_0_6b_fsdp2_sglang）的 14 次失败都发生在 12-01 至 12-14。主仓合入前的检查没有拦住这些只影响 NPU 的问题。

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
- **对 CI 的影响未能核实。** 没有确认 nightly 和 PR 检查实际拉取的镜像是哪一天构建的。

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
- CI 实际使用的镜像版本是否因构建失败而停滞。
- GPU 侧的看护机制和成功率由另一个分析负责，本文没有涉及。
