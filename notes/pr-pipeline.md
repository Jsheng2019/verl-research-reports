# verl 上游主仓 PR 流水线：GPU 与昇腾 NPU 对比

> 对应报告：主报告 [3.4 PR 流水线](../verl-npu-gpu-gap-report.md#34-pr-流水线)

- 基线：`verl-project/verl` 的 main 分支，HEAD `45a81b6e`（2026-12-22）。release 对照使用 `v0.10.0`（2026-12-03）和 `v0.9.1`（2026-09-20）。
- 4.3 至 4.7 节的基线是 main `8f776298`（2026-12-24），工作流文件在 `57e365a0`（2026-12-24）上确认没有变化。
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
  - [2.5 precision-test-npu.yml 的执行细节与降级路径](#25-precision-test-npuyml-的执行细节与降级路径)
  - [2.6 覆盖率推荐的实际效果与局限](#26-覆盖率推荐的实际效果与局限)
- [3. 工作流建档表](#3-工作流建档表)
- [4. 成对工作流对照](#4-成对工作流对照)
  - [4.1 总表](#41-总表)
  - [4.2 逐对差异的行号证据](#42-逐对差异的行号证据)
  - [4.3 每个 PR 工作流的作用与运行内容](#43-每个-pr-工作流的作用与运行内容)
  - [4.4 用例数量](#44-用例数量)
  - [4.5 场景类型与基座模型的对应关系](#45-场景类型与基座模型的对应关系)
  - [4.6 基座模型覆盖](#46-基座模型覆盖)
  - [4.7 按实际效果的分维度对比](#47-按实际效果的分维度对比)
- [5. 三张清单](#5-三张清单)
  - [5.1 有 PR 触发但没有 NPU 对应版本的 GPU 工作流](#51-有-pr-触发但没有-npu-对应版本的-gpu-工作流)
  - [5.2 只在 NPU 上存在的工作流](#52-只在-npu-上存在的工作流)
  - [5.3 两侧触发条件不对称的情况](#53-两侧触发条件不对称的情况)
- [6. 硬件与运行环境](#6-硬件与运行环境)
- [7. 对所有 PR 生效的检查](#7-对所有-pr-生效的检查)
  - [7.1 PR Checks 的维度：workflow run、job 与 check-run](#71-pr-checks-的维度workflow-runjob-与-check-run)
- [8. 历史](#8-历史)
- [9. 运行历史抽样](#9-运行历史抽样)
  - [9.1 运行是否需要批准](#91-运行是否需要批准)
  - [9.2 已合入 PR 在最终提交上的单测结果](#92-已合入-pr-在最终提交上的单测结果)
  - [9.3 覆盖率采集](#93-覆盖率采集)
  - [9.4 执行效率与刷量对比](#94-执行效率与刷量对比)
- [10. 差距清单](#10-差距清单)
- [11. NPU 领先或两侧对等的方面](#11-npu-领先或两侧对等的方面)
- [12. 未能核实的事项](#12-未能核实的事项)

## 1. 结论摘要

1. 两侧的触发方式不同。GPU 的每个测试工作流各自响应 PR 和 push，路径过滤写在工作流里。NPU 的 14 个测试工作流只可被调用，统一由 `precision-test-npu.yml` 在 PR 上路由，并且合入后不会在 push 上重跑。
2. 13 对成对工作流里，3 对的内容一致（SGLang 奖励模型、VeOmni、异步训练），1 对的测试文件相同但配置不同（模型），1 对没有相同的场景（Megatron 加 vLLM 的第一对），其余 8 对 NPU 侧是 GPU 的子集。另有 4 个 GPU 的 PR 测试工作流没有 NPU 对应版本。GPU 有而 NPU 没有的测试集中在 FP8 rollout、Megatron-Bridge 相关步骤、LoRA 端到端训练、断点恢复，以及几项 vLLM 和 SGLang 的专项测试。见 4.3。
3. NPU 测试只跑在 Atlas A3 的自托管机器上。A2 和 A5 只有镜像构建，没有任何测试。
4. NPU 的被测环境是浮动标签的镜像加工作流内零散的版本固定，GPU 的被测环境由提交进仓库的 `uv.lock` 固定。
5. NPU 一侧也有 GPU 没有的能力：基于覆盖率的测试选择、仓库内的镜像构建流水线、更多卡数和更大模型的用例、MindSpeed 和 FSDP-Turbo 等特有后端。覆盖率选择的机制完整，但目前受路径规则较宽和并集设计限制，实际改变测试选择的空间很小，见 2.6。
6. 近期抽样显示，已合入 PR 在最终提交上的 NPU 单测大多没有成功结论，其中多数失败运行结束在合入的那一刻，推断是合入时测试还没有跑完。样本量小，只能作为线索。
7. 两侧 PR 实际执行的量级接近（抽样推算 GPU 约 144 次/天、NPU 约 139 次/天）。GPU 覆盖的测试文件更多、单作业更快；NPU 单次成功墙钟更短，主要是因为每个工作流里运行的步骤更少。见 9.4。
8. 按静态计数，PR 阶段 GPU 运行 1,189 个 pytest 测试函数和 65 个端到端执行项，NPU 运行 894 个和 34 个。差距集中在依赖 vLLM 的测试、LoRA 和 FP8 等训练场景、Megatron-Bridge 相关场景。数量受测试写法影响，也不扣除运行时跳过，不能单独用来判断看护的好坏。见 4.4。
9. 把端到端用例按“场景类型 × 基座模型”排成矩阵，两侧都很稀疏：功能类场景基本只在一个 0.5B 或 0.6B 的小模型上验证，大模型只各有基础训练场景。按模型系列统计，两侧都覆盖 8 个系列，NPU 不落后。NPU 的差距在场景类型上，缺 7 类。见 4.5 和 4.6。
10. 按实际效果分维度看，GPU 在场景类型、检查严格程度和合入后回归上更完整，NPU 在真实权重模型的规模和自有训练后端上更完整。见 4.7。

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


### 2.5 `precision-test-npu.yml` 的执行细节与降级路径

- **触发与并发**：`pull_request` 目标为 `main` 或 `v0.*`，入口自身没有路径过滤（`precision-test-npu.yml:2-4`）。并发组为 `precision-npu-${{ github.event.pull_request.number }}`，`cancel-in-progress: true`（第 9-11 行），同一 PR 新推送会取消旧运行。默认权限 `contents: read`；只有 `coverage_recommendation` 额外申请 `actions: read` 和 `pull-requests: read`。
- **作业链**：`coverage_recommendation`（`ubuntu-latest`，超时 20 分钟，`continue-on-error: true`）→ `recommend`（超时 10 分钟，`fetch-depth: 0` 完整 checkout）→ 14 个 `_ascend` 工作流并行调用。下游都写 `needs: recommend`，并检查 `!cancelled() && needs.recommend.result == 'success' && contains(fromJSON(needs.recommend.outputs.workflows), '<yml>')`；调用时不传 `with:`，因此 `coverage_mode` 为默认的 `false`。被跳过的调用显示为一条 skipped check，调用后展开成 `<调用 job> / <被调用 job>` 的 job check。
- **基线选择**（`scripts/ci/coverage/baseline.py select`）：
  - 从目标分支最近 14 天内、状态为 completed 的 `coverage-collection-npu.yml` 运行中找候选，只接受 `schedule` 或 `workflow_dispatch`，按创建时间从新到旧，优先最新 attempt；
  - 只下载未过期的 `ascend-precision-map-<attempt>` 产物；
  - 校验 `index.json` 的 `run_id`、`run_attempt`、`source_sha` 与实际运行一致，要求存在 `covstub/verl/__init__.py`，要求 `test_case_map.json` 结构合法（每个条目有 `files`、`file_count`、`line_count`，覆盖行号为整数），并结合 `coverage-collection-npu.yml` 和 14 个可复用工作流计算预期 job 集合、检查归档的 `collection_complete == true`；
  - 优先取第一份 **complete** 基线；没有完整基线时取覆盖工作流数量最多的 **partial** 基线；都没有则输出空，后面退化为纯路径规则。
- **推荐 action 的匹配方式**（`lb-actions/precision-test@bfb3e55…`，v1.1.1）：
  - 通过 GitHub API 读取 PR diff，解析改动文件和改动行号；
  - 函数级：用 base 源码把改动行归属到函数，若函数名出现在某个工作流的 `functions` map 中则推荐；
  - 行级：对未命中函数的改动行，与各工作流 `files[改动文件]` 的行号集合求交集，`min-affected` 默认 1，命中一行即推荐；
  - 重命名或删除的产品文件退化为文件级匹配；
  - PR 修改 `.github/workflows/*.yml` 时直接把对应 yml 作为推荐结果；`tests/` 下测试脚本的改动在 verl 适配器里不直接映射到工作流，仍由 `pr_paths.json` 兜底；
  - 结果去重后写入 `recommended_pytest_paths.txt`，里面一行是一个工作流 yml 文件名，不是 pytest 测试函数路径。
- **合并规则**（`scripts/ci/coverage/route_pr.py`）：

  ```python
  by_path = 匹配 pr_paths.json 的 workflow 集合
  by_coverage = set(recommended) ∩ set(pr_paths.json.keys())
  selected = sorted(by_path | by_coverage)
  ```

  覆盖率推荐只能补充，不能取消路径规则命中的工作流；不在 14 个 `pr_paths.json` key 里的推荐名字会被丢弃。每次路由把 `ascend_workflow_selection=...` 和 step summary 写进日志，包含 `baseline_run`、`selector_outcome`、`precision_test`、`path_filters`、`running`。
- **失败与降级路径**：

| 情况 | 结果 |
| --- | --- |
| 14 天内没有可用基线、产物过期或校验失败 | `coverage_recommendation` 输出空，`recommend` 只用路径规则 |
| `lb-actions/precision-test` 失败或超时 | `continue-on-error` 吞掉，路径规则照常生效 |
| 覆盖率推荐成功但推荐 0 个工作流 | 路径规则照常生效 |
| 路径规则也没有命中（如纯文档 PR） | `workflows=[]`，14 个下游全部 skipped |
| `recommend` 作业本身失败（脚本报错、git diff 异常、超时） | 下游条件要求 `needs.recommend.result == 'success'`，**全部 skipped**；路径规则没有独立兜底 job，这是 fail-closed 的缺口 |
| 同一 PR 有新推送 | 入口按 PR 编号取消旧运行，下游各自按 ref 再取消旧运行 |

- **开销与风险**：每个 PR 固定多两个 `ubuntu-latest` 路由 job（超时上限合计 30 分钟），下游必须等 `recommend` 完成才开始；基线依赖每日采集产物完整且未超过 14 天；PR 自身修改 `pr_paths.json` 或 `route_pr.py` 会影响本次路由结果；外部 action 固定到 commit，降低被动升级风险。

**PR Checks 的维度**：PR 页面上的 “Checks 89/102” 是 check-run / job 维度，不是 workflow 维度；被 `workflow_call` 调用的 14 个工作流在 Checks 里折叠在 `Precision tests (Ascend)` 一个顶层 workflow 下，作为 `<调用 job> / <被调用 job>` 的 job check 呈现，而不是 14 个独立 workflow run。以 `#9467` 为例的明细见 7.1 节。

### 2.6 覆盖率推荐的实际效果与局限

`path`（路径规则）回答的是“PR 改了哪些文件路径，因此触发哪些工作流”，只看改动文件，不关心改了第几行、也不关心工作流运行时实际执行了什么。`coverage`（覆盖率 map）回答的是“每天带覆盖率运行时，某个工作流实际执行过 `verl/` 下哪些文件的哪些行、哪些函数”。每日采集通过 `workflow_call` 无条件调用全部 14 个工作流，**不经过 `pr_paths.json`**，所以覆盖率 map 记录的文件集合与路径规则不是包含关系。

**[已核实] 用 #9467 当时的完整基线 map 比对路径规则**

基线 `51091411672/ascend-precision-map-1` 14 个工作流全为 complete。下表是每个工作流覆盖率 map 中的产品文件数，以及其中按自己的 `pr_paths.json` 规则不会被命中的文件数：

| 工作流 | 覆盖率 map 中的产品文件数 | 按自身路径规则不会被命中的文件数 |
| --- | ---: | ---: |
| `e2e_ascend.yml` | 162 | 0 |
| `e2e_ppo_trainer_veomni_vllm_ascend.yml` | 162 | 0 |
| `model_ascend.yml` | 117 | 0 |
| `npu_unit_tests.yml` | 136 | 0 |
| `reward_model_sglang_ascend.yml` | 74 | 0 |
| `reward_model_vllm_ascend.yml` | 119 | 0 |
| `sgl_ascend.yml` | 104 | 1 |
| `vllm_ascend.yml` | 121 | 1 |
| `e2e_ppo_trainer_megatron_sglang_2_ascend.yml` | 129 | 2 |
| `e2e_sft_llm_ascend.yml` | 129 | 2 |
| `e2e_ppo_trainer_megatron_sglang_ascend.yml` | 137 | 2 |
| `e2e_ppo_trainer_megatron_vllm_2_ascend.yml` | 134 | 3 |
| `e2e_ppo_trainer_megatron_vllm_ascend.yml` | 131 | **102** |
| `e2e_v1_separate_async_ascend.yml` | 126 | **75** |

- 12 个工作流的路径规则含 `**/*.py` 或 `verl/**/*.py`，覆盖率 map 相对路径规则只多出 0 至 3 个被负向规则排除、但运行时被导入执行的通用文件，实际增量很小。
- `e2e_ppo_trainer_megatron_vllm_ascend.yml` 的路径规则是一份窄清单，但运行时执行了 131 个产品文件，其中 102 个不在路径规则内，例如 `verl/protocol.py`（map 中覆盖 77 行，含 `DataProto.check_consistency`、`BatchData.concat` 等函数）、大量 `verl/utils/**`、`experimental/agent_loop/**`、`checkpoint_engine/**`。
- `e2e_v1_separate_async_ascend.yml` 同理，126 个覆盖文件中有 75 个不在路径规则内（如 `verl/protocol.py` 覆盖 17 行、`experimental/agent_loop/**`、`reward_loop/**`、`utils/**`）。

**[已核实] #9467 的实际路由结果**

`#9467` 只改了 `verl/workers/kernel/linear_cross_entropy/triton/lce_asc.py`（+17/-3）。路由日志（run 51342328705，job 158616932192）为：

```text
ascend_workflow_selection={"base_sha":"fd999d4a...","head_sha":"957b85c8...","baseline_run":"51091411672","selector_outcome":"success","precision_test":[],"path_filters":[13 个工作流],"running":[13 个工作流]}
```

覆盖率 action 日志同时显示 `Loaded 14 test case mappings`、`Parsed 1 changed files`、`No test cases cover the changed code lines!`、`=== No Test Cases Recommended ===`。这次 `precision_test=[]`，只有路径规则命中了 13 个工作流（除 `e2e_ppo_trainer_megatron_vllm_ascend.yml` 外的全部 14 个）；如果只看覆盖率，这个 PR 的 NPU 测试会是 0 个。

**[已核实] 抽查的路由记录**

在调研可解析的 14 条完整路由记录里：路径规则命中全部 14 个工作流的有 6 条；没有出现“覆盖率推荐新增一个可路由的 `_ascend` 工作流，而路径规则没有命中”的案例；覆盖率推荐出的额外名字主要是 `docker-build-ascend-*`、`torchaudio_ascend.yml`、`nightly_ascend.yml`、`tpu_*`，都在 `pr_paths.json` 的 14 个 key 之外，被交集过滤掉；另有 2 条推荐为空。样本很小，不能当总体统计。

**评价与设计意图**

- 用户的直觉有一部分成立：对当前 12 个宽规则工作流，覆盖率推荐几乎不增加新工作流；且选择是 `path ∪ coverage`，覆盖率不能取消路径规则已命中的工作流，所以当前它**不是节省 A3 资源的机制**，反而额外增加两个路由 job。
- 但“coverage 是 path 的子集、所以完全没有意义”不成立：覆盖率 map 记录的是执行过的代码行/函数，不是历史 PR 路径；两个窄规则工作流确实存在 75 至 102 个“运行过但 path 不会触发”的产品文件，覆盖率可以补这类漏。
- 该设计是“路径规则保底 + 覆盖率补漏 + 取并集不删减”的保守方案：保证覆盖率产物过期、action 失败或 map 不完整时不会漏跑路径规则要求的测试，并让 PR 与每日覆盖率采集共用同一套可复用工作流、集中配置和审计。若目标是降低 A3 执行量，需要收紧 `pr_paths.json`（让覆盖率承担更多选择职责），或在基线完整时允许覆盖率否定部分 path 命中。

## 3. 工作流建档表

目录下有 61 个工作流文件，另有一个 `README.md`。其中 `doc-review.yml` 和 `schedule_doc_translate_ascend.yaml` 调用大模型，它们的运行情况见 `notes/ai-capabilities.md` 第 3 章。超时一栏中“60/150”表示普通模式 60 分钟、覆盖率模式 150 分钟。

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
| `model.yml`（3, 8 卡, 20） | `model_ascend.yml`（5, 8/2/4/8/2 卡, 60/150） | FSDP 与 FSDP2 的 checkpoint 测试；transformers ulysses 测试；transformer 前向；forward fused；engine 测试 | flash-attn 2.5.8 与最新版的版本对照 | 2 卡上的 `test_transformer.py` 和 `test_model_forward_fused.py`；2 卡和 4 卡的 `run_all.sh`；2 卡 engine 测试 |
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

### 4.3 每个 PR 工作流的作用与运行内容

4.3 至 4.7 节的数据取自 main `8f776298`（2026-12-24），并在 `57e365a0`（2026-12-24）上确认 `.github/workflows/` 没有变化。GPU 的 17 个测试工作流都运行在 8 卡 L20 上，下文不再重复卡数。**[已核实]**

**所有 PR 共用的检查**

| 工作流 | 作用 |
| --- | --- |
| `check-pr-title.yml` | 检查 PR 标题和描述是否符合格式 |
| `secrets_scan.yml` | 扫描是否提交了密钥 |
| `pre-commit.yml` | 运行 pre-commit 钩子，主要是代码规范。其中两项与硬件有关，见第 7 节 |
| `sanity.yml` | 运行 `tests/special_sanity` 下的测试，并校验文档引用 |
| `type-coverage-check.yml` | 检查类型标注和文档字符串的覆盖率 |
| `doc.yml` | 文档变更时构建 Sphinx 文档，包含昇腾教程 |
| `doc-review.yml` | 文档评审机器人 |
| `cpu_unit_tests.yml` | 在 GPU 弹性机上以 CPU 模式运行 `tests/` 下 180 个 `*_on_cpu.py` 测试文件 |
| `e2e_ppo_trainer.yml` | 名字带 e2e，实际只运行 pre-commit 检查 |

- `sanity.yml`、`type-coverage-check.yml` 和 `cpu_unit_tests.yml` 的触发路径都排除了 `tests/special_npu/nightly_ci_ascend/multinode/**`（`sanity.yml:48`、`type-coverage-check.yml:7`、`cpu_unit_tests.yml:47`），NPU 多机目录的脚本不经过这三项检查。
- CPU 模式的环境不安装 vLLM 和 SGLang。有些 `*_on_cpu.py` 文件在开头声明缺少 vLLM 时跳过，例如 `tests/workers/rollout/test_vllm_cli_args_on_cpu.py:23`，这些文件只在 `vllm.yml` 里真正执行。
- `e2e_ppo_trainer_megatron_vllm_rocm.yml` 和 4 个 TPU 工作流也响应 PR，不属于 GPU 与 NPU 的对比范围。

**13 对成对的测试工作流**

1. **单元测试**：`gpu_unit_tests.yml` 和 `npu_unit_tests.yml`
   - 作用：验证不依赖完整训练流程的基础逻辑，例如工具函数、单控制器、rollout 配置。
   - GPU：扫描 `tests/` 下 59 个测试文件（`gpu_unit_tests.yml:140`）。另外在 8 卡上验证 linear cross-entropy 的张量并行（第 143 行），在 2 卡上验证 Megatron KL loss 的张量并行（第 146 行）。
   - NPU：16 卡作业扫描 38 个文件（`npu_unit_tests.yml:139-158`），并运行 FSDP2 模型卸载（第 162 行）和 checkpoint engine 的 NPU 正确性测试（第 166 行）。2 卡作业运行另外 8 个文件、昇腾 profiling 测试（第 209 行）和 Megatron KL loss 张量并行（第 213 行）。
   - 差异：GPU 多 15 个文件，NPU 多 4 个文件。逐个文件的清单见 [tests.md 2.3 节](tests.md#23-把所有-ci-入口合并后的覆盖)。
2. **模型层**：`model.yml` 和 `model_ascend.yml`
   - 作用：验证模型层在分布式下的行为，包括去 padding 前向、FSDP 和 FSDP2 的 checkpoint 保存与加载、Ulysses 序列并行、训练引擎接口、Megatron 融合算子前向。
   - GPU：3 个作业。去 padding 前向测试分别用 flash-attn 2.5.8 和最新版各跑一次（`model.yml:113-116`），分布式工具测试全部在 8 卡上运行（第 127 行）。
   - NPU：5 个作业，使用同样的 12 个测试文件。分布式工具测试拆成 2 卡和 4 卡两次（`model_ascend.yml:152,168`），引擎测试在 8 卡和 2 卡各跑一次。
   - 差异：测试文件相同。GPU 有 flash-attn 版本对照，NPU 有 2 卡和 4 卡配置。
3. **vLLM 引擎与 Agent 循环**：`vllm.yml` 和 `vllm_ascend.yml`
   - 作用：验证 vLLM 作为推理引擎时的行为，以及多轮工具调用 Agent 的训练循环。
   - GPU：2 个作业。Agent 循环测试目录（13 个文件）、中止请求、top-k 采样、分桶权重传输、checkpoint engine 与推理服务的对接（`vllm.yml:142-197`）。另有 5 个需要 vLLM 的测试文件（第 130-135 行）、prefix cache 版本化（第 155 行）、按 rank 切分的权重更新测试（第 200 行）。
   - NPU：16 卡和 2 卡两个作业。Agent 循环目录按用例大小拆到两个作业上（`vllm_ascend.yml:132,189`），另有 checkpoint engine 对接（第 141 行）、中止请求（第 193 行）、top-k 采样（第 202 行）、分桶权重传输（第 206 行）。
   - 差异：NPU 少 8 个文件，见 4.4 节。
4. **SGLang 引擎与 Agent 循环**：`sgl.yml` 和 `sgl_ascend.yml`
   - 作用：同上，推理引擎换成 SGLang。
   - GPU：2 个作业。Agent 循环测试目录（`sgl.yml:141`）、SGLang 的 score centering 测试（第 145 行）、checkpoint engine 与 SGLang 的对接（第 176 行）。
   - NPU：1 个 8 卡作业。Agent 循环测试目录，多模态用例单独运行（`sgl_ascend.yml:123,131`）。
   - 差异：NPU 没有 score centering 测试和 checkpoint engine 对接测试。
5. **奖励模型（vLLM）**：`reward_model_vllm.yml` 和 `reward_model_vllm_ascend.yml`
   - 作用：验证训练循环接入奖励模型的几种方式：生成式奖励模型（由语言模型输出判断）、判别式奖励模型（`Skywork/Skywork-Reward-V2-Llama-3.2-1B`）、Agent 奖励循环的独立部署和同机部署。
   - GPU：以上 4 个测试（`reward_model_vllm.yml:120-130`），另有 1 个带判别式奖励模型的端到端训练（第 131-134 行）。
   - NPU：同样的 4 个测试（`reward_model_vllm_ascend.yml:110-124`），在 16 卡上运行。
   - 差异：NPU 没有端到端训练。
6. **奖励模型（SGLang）**：`reward_model_sglang.yml` 和 `reward_model_sglang_ascend.yml`
   - 作用：同上，推理引擎换成 SGLang。
   - GPU 和 NPU：都是生成式和判别式 2 个测试。NPU 在 8 卡上运行。
7. **Megatron 训练加 vLLM 推理（一）**：`e2e_ppo_trainer_megatron_vllm.yml` 和 `e2e_ppo_trainer_megatron_vllm_ascend.yml`
   - 作用：验证 Megatron 训练后端与 vLLM 推理组合下的端到端训练。
   - GPU：2 个作业、7 个场景，模型是 DeepSeek-Coder-1.3B 和 Qwen3-0.6B（`e2e_ppo_trainer_megatron_vllm.yml:148-171,204-222`）。包括三维并行、Megatron-Bridge 的加载保存和 LoRA、学习率调度器、FP8 rollout、Megatron 与 FSDP 混合训练。
   - NPU：1 个 16 卡作业，只运行 Qwen3.5-35B-A3B 的 GRPO 训练（`e2e_ppo_trainer_megatron_vllm_ascend.yml:117-123`）。
   - 差异：两边没有相同的场景。
8. **Megatron 训练加 vLLM 推理（二）**：`e2e_ppo_trainer_megatron_vllm_2.yml` 和 `e2e_ppo_trainer_megatron_vllm_2_ascend.yml`
   - 作用：验证 MoE 模型的 Megatron 训练，以及 FSDP、FSDP2 与 vLLM 组合的训练、保存和恢复。
   - GPU：3 个作业、18 个场景。包括 Qwen3-30B-A3B 的 MoE 专家并行（随机权重）、FSDP 训练加验证保存、断点恢复、checkpoint 合并、GRPO、LoRA、VLM 训练。
   - NPU：2 个 16 卡作业、7 个场景。包括 DDP 加 FSDP 训练、FSDP2 训练、GRPO、两个 checkpoint 合并检查、VLM 的 GRPO 和 PPO。
   - 差异：GPU 多 11 个场景，主要是 MoE 专家并行、LoRA 和 FSDP 断点恢复。NPU 工作流里对应的 LoRA 步骤被注释掉了（`e2e_ppo_trainer_megatron_vllm_2_ascend.yml:140-155,243-252`）。
9. **Megatron 训练加 SGLang 推理（一）**：`e2e_ppo_trainer_megatron_sglang.yml` 和 `e2e_ppo_trainer_megatron_sglang_ascend.yml`
   - 作用：验证 Megatron 训练后端与 SGLang 推理组合下的端到端训练。
   - GPU：2 个作业、5 个场景。包括 DeepSeek-Coder-1.3B 的三维并行、异步训练加断点恢复、性能剖析加 GRPO，以及 Qwen3-0.6B 的学习率调度器和 FP8 rollout。
   - NPU：2 个 8 卡作业、4 个场景，与 GPU 相同，但没有 FP8 rollout（`e2e_ppo_trainer_megatron_sglang.yml:203-207`）。
10. **Megatron 训练加 SGLang 推理（二）**：`e2e_ppo_trainer_megatron_sglang_2.yml` 和 `e2e_ppo_trainer_megatron_sglang_2_ascend.yml`
    - 作用：验证 FSDP 训练与 SGLang 推理组合下的训练和保存，以及多模态模型训练。
    - GPU：2 个作业、4 个场景。包括 GSM8K 训练并保存 checkpoint，以及 Qwen3.5-2B 在 GEO3K 数据集上的多模态训练和两个融合算子变体。
    - NPU：1 个 8 卡作业、2 个场景，即 GSM8K 训练保存和多模态 GRPO 训练。
    - 差异：NPU 没有融合算子变体。
11. **VeOmni 训练加 vLLM 推理**：`e2e_ppo_trainer_veomni_vllm.yml` 和 `e2e_ppo_trainer_veomni_vllm_ascend.yml`
    - 作用：验证 VeOmni 训练后端与 vLLM 推理组合下的端到端训练。
    - GPU 和 NPU：场景相同，共 3 个。GSM8K 上的 PPO 训练、Qwen3-VL-2B 在 GEO3K 上的训练、非融合专家导出测试。NPU 在 16 卡上运行，批大小不同。
12. **SFT 训练**：`e2e_sft_llm.yml` 和 `e2e_sft_llm_ascend.yml`
    - 作用：验证监督微调，以及不同训练引擎的结果是否一致。
    - GPU：基础 SFT、序列并行、Liger 内核（`e2e_sft_llm.yml:131-134`）、LoRA、LoRA 加断点恢复，共 5 个场景。跨引擎对照由 `tests/special_e2e/sft/test_sft_engine_all.sh` 完成（第 146 行），在 8 组引擎配置上训练，再比对结果，其中 3 组使用 TileLang 融合算子，1 组使用 TorchTitan。
    - NPU：8 卡。基础 SFT、序列并行、LoRA、LoRA 加断点恢复，共 4 个场景。跨引擎对照在工作流里内联了 6 组配置（`e2e_sft_llm_ascend.yml:157-180`），不比对结果。
    - 差异：NPU 没有 Liger、TileLang 和 TorchTitan 的配置，也没有结果比对，见 4.7 节。
13. **异步训练**：`e2e_v1_separate_async.yml` 和 `e2e_v1_separate_async_ascend.yml`
    - 作用：验证训练和推理解耦的异步训练模式。
    - GPU 和 NPU：场景相同，共 2 个，分别是 FSDP2 和 Megatron 两种训练后端。NPU 在 16 卡上运行，通过 `run_v1_separate_async_ascend.sh` 启动（`e2e_v1_separate_async_ascend.yml:89,161`）。

**只有一侧才有的工作流**

| 侧 | 工作流 | 作用 |
| --- | --- | --- |
| GPU | `e2e_ppo_trainer_torchtitan_vllm.yml` | TorchTitan 训练后端加 vLLM 推理的 GSM8K 训练 |
| GPU | `e2e_sft_vlm.yml` | Qwen3-VL-2B 的多模态 SFT 跨引擎对照，7 组配置并比对结果 |
| GPU | `e2e_v1_separate_async_opd.yml` | 异步训练加多教师在线蒸馏 |
| GPU | `e2e_ppo_grpo_trainer_trtllm.yml` | TRT-LLM 推理后端：5 个单测文件、Qwen3-8B 的 GRPO 训练、Qwen2.5-VL-7B 的多模态训练 |
| NPU | `precision-test-npu.yml` | NPU 测试的统一入口，见 2.5 节 |
| NPU | `e2e_ascend.yml` | 2 个 16 卡作业：Qwen3-0.6B 的 PPO、Qwen3-8B 的 GRPO 加性能剖析、MindSpeed 后端的 GRPO、Qwen3-30B 的 MoE 训练（随机权重）、Qwen3-VL-8B 的多模态训练、FSDP-Turbo 后端训练，另有 1 个性能剖析输出检查 |
| NPU | `torchaudio_ascend.yml` | 检查发布镜像里 CPU 版 torchaudio 是否可用，只在该工作流自身文件变更时由 PR 触发 |
| NPU | `nightly_kimi_k3_multinode.yml`、`nightly_ascend_glm52_top16_experts_multinode.yml` | 四机 Kimi-K3 训练和多机 GLM5.2 训练，只在自身脚本变更时由 PR 触发 |

### 4.4 用例数量

**[已核实]** 口径如下：

- **pytest 测试函数**：按 `def test_` 静态计数，参数化按字面量展开。只统计文件里定义的函数，不扣除运行时的跳过。
- **端到端执行项**：一次训练或推理启动算一项。一个步骤里启动多次算多项，例如 SFT 跨引擎对照的每组配置各算一项。训练之后的 checkpoint 合并、结果比对等检查步骤也各算一项。
- 范围是 PR 阶段会执行的工作流。合入后的 push 和 nightly 不计。

| 工作流对 | 数量口径 | GPU | NPU | 两侧相同的部分 | 差异 |
| --- | --- | ---: | ---: | --- | --- |
| 单元测试 | 测试文件 / 测试函数 | 61 / 645 | 50 / 545 | 46 个文件 | GPU 多 15 个文件，共 158 个函数；NPU 多 4 个文件，共 59 个函数 |
| 模型层 | 测试文件 / 测试函数 | 12 / 63 | 12 / 63 | 全部 | 配置不同 |
| vLLM 引擎与 Agent 循环 | 测试文件 / 测试函数 | 25 / 321 | 17 / 154 | 17 个文件 | GPU 多 8 个文件、167 个函数 |
| SGLang 引擎与 Agent 循环 | 测试文件 / 测试函数 | 15 / 127 | 13 / 125 | Agent 循环目录的 13 个文件 | GPU 多 2 个专项测试 |
| 奖励模型（vLLM） | 用例 | 5 | 4 | 4 | GPU 多 1 个端到端训练 |
| 奖励模型（SGLang） | 用例 | 2 | 2 | 全部 | 无 |
| Megatron 训练加 vLLM 推理（一） | 执行项 | 7 | 1 | 无 | 两边的场景不同 |
| Megatron 训练加 vLLM 推理（二） | 执行项 | 18 | 7 | 7 | GPU 多 11 项 |
| Megatron 训练加 SGLang 推理（一） | 执行项 | 5 | 4 | 4 | GPU 多 FP8 rollout |
| Megatron 训练加 SGLang 推理（二） | 执行项 | 4 | 2 | 2 | GPU 多 2 个融合算子变体 |
| VeOmni | 执行项 | 3 | 3 | 全部 | 卡数和批大小不同 |
| SFT 训练 | 执行项 | 14 | 10 | 4 | 跨引擎对照的配置不同；GPU 另有 Liger |
| 异步训练 | 执行项 | 2 | 2 | 全部 | 无 |
| 13 对合计 | 测试函数 / 执行项 | 1,163 / 53 | 894 / 28 | | |

- **VeOmni 一行的 3 项**里有一项是专家导出测试。它是一个 pytest 文件，在合计行里计入测试函数。
- **SFT 训练的 14 项和 10 项**：GPU 是 5 个基础场景、8 组跨引擎配置和 1 次结果比对；NPU 是 4 个基础场景和 6 组跨引擎配置。
- **只有一侧才有的工作流**：GPU 的 4 个工作流另有 26 个测试函数（TRT-LLM）和 12 个执行项（TRT-LLM 2 项、VLM SFT 8 项、TorchTitan 1 项、多教师蒸馏 1 项）。NPU 的 `e2e_ascend.yml` 另有 6 个执行项。
- **合计**：GPU 运行 1,189 个测试函数和 65 个执行项，NPU 运行 894 个和 34 个。NPU 约为 GPU 的 75% 和 52%。
- **差距集中的三处**：
  - 单元测试多 100 个函数。来自 15 个只在 GPU 扫描的文件（`tests.md` 2.3 节）。
  - vLLM 多 167 个函数。其中 159 个来自 5 个依赖 vLLM 的测试文件（`vllm.yml:130-135`），其余是 prefix cache 版本化、按 rank 切分的权重更新和 D2H checkpoint engine 的测试。
  - 端到端训练多 24 个执行项。不计奖励模型工作流里的端到端训练时，GPU 是 52 项，NPU 是 28 项，其中 21 项两边都有。GPU 多出 31 项，主要是 LoRA、FP8 rollout、Megatron-Bridge、MoE 专家并行、FSDP 断点恢复和跨引擎配置。NPU 多出 7 项，是 6 组跨引擎配置和 Qwen3.5-35B 的 Megatron 训练。
- **数量的局限**：
  - 静态计数不等于实际执行。GPU 多出的单元测试里有 7 个 QAT 和 NVFP4 文件、共 117 个函数，跳过条件要求 Blackwell 或 SM90 以上的显卡（例如 `tests/utils/qat/test_qat_fp8_on_gpu.py:40-43`），在 L20 上会跳过。NPU 的工作流直接排除了这些文件。
  - 数量受测试写法影响。一个端到端用例是一次完整训练，一个 pytest 函数可能只是一行检查，参数化会把一个函数展开成几十个。Agent 循环目录的 125 个函数在 `vllm.yml` 和 `sgl.yml` 里各计一次。
  - 数量不反映检查的严格程度，也不反映测试是否执行、是否通过。这两点见 4.7 节。

### 4.5 场景类型与基座模型的对应关系

端到端用例可以按“场景类型 × 基座模型”排成矩阵。**[已核实]** 两侧的矩阵都很稀疏：功能类场景基本只在一个 0.5B 或 0.6B 的小模型上验证，大模型和新模型只各有一格基础训练。

场景类型按测试步骤的名称归类，是本报告的归类方式。换一种归类方式，类别数会略有变化。GPU 覆盖 20 类场景，NPU 覆盖 15 类，其中 13 类两边都有，7 类只有 GPU 有，2 类只有 NPU 有。

| 场景类型 | GPU 上运行的模型系列 | NPU 上运行的模型系列 |
| --- | --- | --- |
| 基础 RL 训练 | Qwen2.5、Qwen3、Qwen3.5 | Qwen2.5、Qwen3、Qwen3.5、Qwen3.5-MoE、Qwen3-VL |
| 三维并行 | DeepSeek 稠密模型 | DeepSeek 稠密模型 |
| MoE 专家并行 | 3 个用例，随机权重，归在 Megatron-Bridge 和 FP8 用例里 | 1 个用例，随机权重 |
| 异步训练 | Qwen2.5、DeepSeek 稠密模型 | Qwen2.5、DeepSeek 稠密模型 |
| 断点恢复 | Qwen2.5（SFT 训练和 FSDP 训练） | Qwen2.5（SFT 训练） |
| SFT 训练 | Qwen2.5，含 Liger 内核 | Qwen2.5 |
| LoRA 训练 | Qwen2.5、Qwen3.5 | Qwen2.5，只有 SFT LoRA |
| 跨引擎一致性 | Qwen3（8 组）、Qwen3-VL（7 组），并比对结果 | Qwen2.5（6 组），不比对结果 |
| 学习率调度器 | Qwen3 | Qwen3 |
| 性能剖析 | DeepSeek 稠密模型 | Qwen3、DeepSeek 稠密模型 |
| VeOmni 训练后端 | Qwen2.5、Qwen3-VL | Qwen2.5、Qwen3-VL |
| Agent 循环 | Qwen2.5 | Qwen2.5 |
| 奖励模型 | Qwen2.5、Llama 奖励模型 | Qwen2.5、Llama 奖励模型 |
| FP8 rollout | Qwen3、Qwen3-MoE（随机权重） | 无 |
| Megatron-Bridge 加载与保存 | DeepSeek 稠密模型、Qwen3-MoE（随机权重） | 无 |
| Megatron-Bridge LoRA | DeepSeek 稠密模型、Qwen3-MoE（随机权重） | 无 |
| 融合算子变体 | Qwen3.5 | 无 |
| TorchTitan 训练后端 | Qwen3 | 无 |
| TRT-LLM 推理后端 | Qwen3、Qwen2.5-VL | 无 |
| 多教师蒸馏 | Qwen3-VL | 无 |
| MindSpeed 训练后端 | 无 | Qwen3 |
| FSDP-Turbo 训练后端 | 无 | Qwen3.5 |

- **共有类型中 NPU 只覆盖一部分的**：LoRA 训练、断点恢复、SFT 训练（缺 Liger）、跨引擎一致性（配置少且不比对）、奖励模型（缺端到端训练）。
- **同一个系列里用的型号不同**。例如 Qwen3 在基础训练里，GPU 和 NPU 都用 0.6B，NPU 另外用 8B 和 35B-A3B 所在的 Qwen3.5 系列。
- **各模型系列上验证的场景数**。Qwen2.5 上 GPU 有 7 类、NPU 有 8 类。Qwen3 上 GPU 有 6 类、NPU 有 4 类。DeepSeek 稠密模型上 GPU 有 5 类、NPU 有 3 类。其余系列两边都不超过 3 类。

### 4.6 基座模型覆盖

只统计 PR 阶段端到端用例实际加载权重的模型，按系列归类。**[已核实]**

| 口径 | GPU | NPU |
| --- | --- | --- |
| 覆盖的模型系列 | 8 个：Qwen2.5、Qwen2.5-VL、Qwen3、Qwen3-MoE、Qwen3-VL、Qwen3.5、DeepSeek 稠密模型、Llama 奖励模型 | 8 个：Qwen2.5、Qwen3、Qwen3-MoE、Qwen3-VL、Qwen3.5、Qwen3.5-MoE、DeepSeek 稠密模型、Llama 奖励模型 |
| 使用真实权重的模型 | Qwen2.5-0.5B（含 Instruct 版）、Qwen2.5-1.5B-Instruct、Qwen2.5-VL-7B、Qwen3-0.6B、Qwen3-4B、Qwen3-8B、Qwen3-VL-2B、Qwen3-VL-4B、Qwen3.5-2B、DeepSeek-Coder-1.3B | Qwen2.5-0.5B（含 Instruct 版）、Qwen2.5-1.5B-Instruct、Qwen3-0.6B、Qwen3-8B、Qwen3-VL-2B、Qwen3-VL-8B、Qwen3.5-2B、Qwen3.5-35B-A3B、DeepSeek-Coder-1.3B |
| 只使用随机权重的模型 | Qwen3-30B-A3B-Instruct-2507 | Qwen3-30B-A3B-Instruct-2507 |
| 最大的真实权重模型 | Qwen3-8B、Qwen2.5-VL-7B | Qwen3.5-35B-A3B、Qwen3-VL-8B |
| 支持表声明的模型中被 PR 测试运行的 | 上游没有 GPU 的支持模型清单 | 25 个中的 4 个：Qwen3-8B、Qwen3-VL-8B、Qwen3.5-35B-A3B 和使用随机权重的 Qwen3-30B-A3B。nightly 和多机任务另外运行了 Moonlight-16B-A3B、Kimi-K3 的裁剪变体和 GLM-5.2 的 Top16 变体，把 GLM-5.2 的变体算上则是 5 个 |
| PR 阶段没有覆盖的模型系列 | DeepSeek-V3/V4、gpt-oss、GLM、Kimi、Moonlight、Gemma、Mistral 等 | 同左 |

- **按模型系列统计，两侧持平。** GPU 独有 Qwen2.5-VL，只在 TRT-LLM 工作流里运行。NPU 独有 Qwen3.5-MoE。
- **NPU 在模型上的差距在另外两处。** 一是昇腾支持表列了 25 个模型，PR 测试只运行了其中 4 个（支持表的统计见 [models.md](models.md) 第 2 节）。二是支持表 45 条里 34 条标称支持 A2、2 条标称 A5，而所有 NPU 测试都在 A3 上运行。
- **两侧都没有覆盖的系列**。Kimi 的 checkpoint engine 测试在两侧都写了，但都被标记为跳过：`tests/checkpoint_engine/test_correctness_on_gpu.py:150` 和 `test_correctness_on_npu.py:133`。
- **只用到配置或分词器的测试不算覆盖。** 例如 `tests/utils/test_flops_counter.py` 里的 DeepSeek-Prover-V2-671B 和 Mistral-Small-24B 只是配置字典，`tests/experimental/agent_loop/test_gpt_oss_tool_parser.py` 只加载 gpt-oss-20b 的分词器。

### 4.7 按实际效果的分维度对比

用例数量只能说明测试的规模，不能单独用来判断看护的好坏，理由见 4.4 节。下表按实际效果分维度对比，适合作为汇报用的汇总表。**[已核实]**

| 维度 | GPU | NPU | 对比结果 |
| --- | --- | --- | --- |
| 测试规模 | 1,189 个测试函数，65 个端到端执行项 | 894 个测试函数，34 个端到端执行项 | NPU 约为 GPU 的 75% 和 52% |
| 场景类型 | 20 类 | 15 类 | GPU 多 7 类，NPU 多 2 类 |
| 模型系列 | 8 个 | 8 个 | 持平 |
| 真实权重模型规模 | 最大 8B | 最大 35B-A3B | NPU 领先 |
| 检查严格程度 | SFT 跨引擎对照比对结果 | 只验证不报错 | GPU 更严格 |
| 合入后回归 | 每次 push 到 main 都重跑 | 每天 3 次定时 nightly | GPU 针对每次提交，NPU 只针对当天的 main |
| 回归通过率（2026-11-07 至 12-22） | 端到端工作流 76%，不含取消为 89% | 主 nightly 19% | GPU 更高，两侧口径不同 |
| 测试硬件 | L20，每个作业 8 卡 | A3，每个作业 16、8、4 或 2 卡 | NPU 声明支持的 A2、A5 没有测试 |

各维度展开如下：

| 维度 | 两边都有 | 只有 GPU 有 | 只有 NPU 有 |
| --- | --- | --- | --- |
| 场景类型 | 基础 RL 训练、三维并行、MoE 专家并行、异步训练、断点恢复、SFT 训练、LoRA 训练、跨引擎一致性、学习率调度器、性能剖析、VeOmni 训练后端、Agent 循环、奖励模型，共 13 类 | FP8 rollout、Megatron-Bridge 加载与保存、Megatron-Bridge LoRA、融合算子变体、TorchTitan 训练后端、TRT-LLM 推理后端、多教师蒸馏，共 7 类 | MindSpeed 训练后端、FSDP-Turbo 训练后端，共 2 类 |
| 共有类型中覆盖不全的部分 | 见上一行 | LoRA：含 RL 训练中的 LoRA 和 LoRA checkpoint 合并。断点恢复：含 FSDP 训练的恢复。SFT：含 Liger 内核。跨引擎一致性：15 组配置并比对结果。奖励模型：含 1 个端到端训练 | LoRA：只有 SFT LoRA。断点恢复：只有 SFT 和异步训练的恢复。跨引擎一致性：6 组配置，不比对结果 |
| 模型系列 | Qwen2.5、Qwen3、Qwen3-MoE、Qwen3-VL、Qwen3.5、DeepSeek 稠密模型、Llama 奖励模型，共 7 个 | Qwen2.5-VL | Qwen3.5-MoE |
| 真实权重模型 | Qwen2.5-0.5B、Qwen2.5-1.5B、Qwen3-0.6B、Qwen3-8B、Qwen3.5-2B、Qwen3-VL-2B、DeepSeek-Coder-1.3B | Qwen2.5-VL-7B、Qwen3-VL-4B、Qwen3-4B | Qwen3.5-35B-A3B、Qwen3-VL-8B |
| 检查严格程度 | 端到端用例都是冒烟测试，验证训练 1 到 2 步不报错。首次失败即停止。都不是必须通过的检查 | SFT 跨引擎对照比对各引擎的训练结果 | 无 |
| 合入后回归 | 合入后都有自动回归 | 每次 push 到 main 重跑同一批测试，针对具体提交 | 每天 3 次 nightly（12 个作业）、每日覆盖率采集、两个多机 nightly，针对当天的 main |
| 测试硬件 | 只在各一个机型上测试 | L20 | A3。A2 和 A5 只有镜像构建，没有测试 |

使用这两张表时需要注意：

- **通过率要取同一个时间窗口。** [补充报告](../verl-guardianship-and-failures.md) 5.1 节按每个工作流最近若干条运行统计（多数为 99 或 158 条），GPU 的成功率是 72.2%。本表取 2026-11-07 至 12-22 的完整窗口，同一窗口的数字是 76%，见 [nightly.md](nightly.md) 8.2 节。
- **两侧通过率的口径不同。** GPU 按单个工作流统计。NPU 的 nightly 要求 12 个作业全部成功，其中基线检查作业的失败占比很高，见 [failures-npu.md](failures-npu.md) 第 4 节。
- **结论**：GPU 在场景类型和合入后回归上更完整，NPU 在模型规模和 MindSpeed、FSDP-Turbo 等自有后端上更完整。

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
- **没有必须通过的检查**。仓库只有一个规则集 `protect-main`，对 main 生效的规则只有 `deletion` 和 `non_fast_forward` 两条，没有要求评审批准或状态检查（2026-12-24 通过 `gh api repos/verl-project/verl/rulesets/2879196` 复核）。GPU 和 NPU 的测试失败都不会阻止合入。
- **评审路由**。`.github/CODEOWNERS` 共 28 条规则，与昇腾相关的只有 `/docs/ascend_tutorial`（第 4 行）。Ascend 工作流、`docker/ascend/`、`tests/special_npu/` 和 `scripts/ci/coverage/` 没有指定负责人，改动这些路径不会自动请求昇腾维护者评审。


### 7.1 PR Checks 的维度：workflow run、job 与 check-run

以 `#9467` 的 head commit 为例（2026-12-23）：

- GitHub Actions 的 **workflow run 共 28 个**。
- `statusCheckRollup` 共 **102 条检查**：101 条 `CheckRun`（其中 100 条是 GitHub Actions 的 job check，1 条是 CodeRabbit 外部检查）加 1 条 `StatusContext`（`license/cla`）。
- 结论分布：86 `SUCCESS`、2 `SKIPPED`、6 `FAILURE`、7 `CANCELLED`，加 CLA 的 1 条 `SUCCESS`，即 86 + 2 + 1 = 89，总计 102。因此页面上的 “Checks 89/102” 是 check-run / job 维度，不是 workflow 维度。
- `precision-test-npu.yml` 这次运行（run 51342328705）共有 26 条 job check：`coverage_recommendation`、`recommend`，以及 13 个被选中工作流展开的 23 个内部 job 和 1 条被跳过的 wrapper job（`e2e_ppo_trainer_megatron_vllm_ascend`）。被调用工作流的 job 名格式为 `<调用 job> / <被调用 job>`，例如 `npu_unit_tests / npu_unit_tests`、`npu_unit_tests / npu_unit_tests_2_npu`、`model_ascend / model_rmpad_ascend`；被 `if` 跳过、没有展开的调用只显示一条 skipped check，例如 `e2e_ppo_trainer_megatron_vllm_ascend`（没有 `/` 后缀）。
- 按这个 head SHA 查询 `npu_unit_tests.yml` 的 workflow runs 返回 0 条；PR Checks 里 NPU 侧只有一个顶层 workflow `Precision tests (Ascend)`，14 个 `_ascend` 工作流都折叠在它下面以 job 形式呈现。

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


### 9.4 执行效率与刷量对比

> 口径说明：GPU 数据来自 15 个工作流各自最近 1,000 条 PR 运行（多数覆盖 2026-12-03 至 12-22，个别从 11-23 或 12-08 起），加上奖励模型和 `cpu_unit_tests` 的补充数据；NPU 数据来自 2026-11-23 至 12-22 的 15 个工作流数据，部分因接口分页上限只覆盖到 12-05 或 12-15，按各自日期跨度折算。两侧失败运行都混杂大量 fork PR 未获批导致的 0-job `failure`，下表中“实际执行”和“执行成功率”按有 job 的抽样比例推算，属于 [推断]，不是精确统计。这里的“用例”按测试文件、工作流步骤和 workflow run 三层比较，没有逐条统计 pytest 测试函数数量。

| 维度 | GPU（L20） | 昇腾 NPU（A3） |
| --- | --- | --- |
| CI 会运行的测试文件 | 110 | 85 |
| 单元测试扫描文件 | 59 | 46 |
| PR 测试工作流 | 17 个。本节统计了其中 16 个（13 对 + TorchTitan、VLM SFT、OPD），不含 TRT-LLM；另有 `cpu_unit_tests` 和只跑 lint 的 `e2e_ppo_trainer` | 14 个测试工作流（13 对 + `e2e_ascend`）；另有 `precision-test-npu.yml` 路由入口 |
| 成功运行墙钟中位数 | 约 51 分钟（15 个工作流 1,740 条成功运行） | 约 33 分钟（15 个工作流 1,693 条成功运行） |
| 单作业运行时长中位数 | 约 11 分钟（抽样；p90 约 28 分钟） | 约 20 分钟（抽样；p90 约 35 分钟） |
| 作业超时 | 20 至 60 分钟 | 普通 60 至 160 分钟；覆盖率模式 150 至 350 分钟 |
| 排队 | 弹性机；60 条成功运行抽样中，测试 job 创建到开始中位约 25 分钟、p90 约 148 分钟；`setup`/`cleanup` 基本即时 | 自托管 A3；56 条成功运行抽样中位约 11 分钟、p90 约 126 分钟；234 个失败运行 job 抽样中位 67 分钟、p90 1,082 分钟、最长 1,848 分钟 |
| 已执行运行成功率 | 约 66%（90 条失败运行抽样中 10 条有 job，其余 0-job） | 约 54%（296 条失败运行抽样中 64 条有 job） |
| PR 事件/天 | 约 780（16 个测试工作流）；含 CPU 单测和 lint 约 890 | 约 572（14 个测试工作流）；含路由入口约 614 |
| 成功运行/天 | 约 94；含 CPU/lint 约 111 | 约 74；含路由入口约 80 |
| 估计实际执行/天 | 约 144 | 约 139 |
| 仅 13 对成对工作流 | 约 674 事件/天、79 成功/天、123 实际执行/天 | 约 529 事件/天、69 成功/天、127 实际执行/天 |

- **用例广度**：GPU 覆盖的测试文件更多，单测扫描规模更大（见 `notes/tests.md`）。
- **效率**：NPU 单次成功运行的墙钟中位数更短，但这是因为多数 NPU 工作流删减了步骤；NPU 单作业本身慢约 1.7 倍，超时上限也更高，排队长尾更严重。GPU 单作业更快，但弹性机排队波动大。
- **量级**：只看 PR 阶段，两侧每天实际执行的运行次数接近（约 144 对 139）；GPU 成功运行数多约 27%，测试文件覆盖多约 29%。若把合入后与定时任务都算进来，GPU 每次 push 到 main 重跑同一批工作流（近一个月约 53 次/天，20.5% 被取消），NPU 则靠每日 3 次 nightly（每次 12 个 job）、每日覆盖率采集（调用 14 个工作流）和两个多机 nightly；总体负载差距不大，区别是 GPU 把负载放在每次 push，NPU 挪到了 PR 路由和夜间/覆盖率任务。

## 10. 差距清单

按影响程度从高到低排列。

| 序号 | 影响程度 | 差距 | 证据 |
|---|---|---|---|
| 1 | 高 | NPU 测试只在 PR 上运行，合入后不在 push 上重跑。GPU 会在 push 上重跑。 | 14 个工作流只有 `workflow_call`；`precision-test-npu.yml:2-4` 只有 `pull_request` |
| 2 | 高 | 13 对成对工作流里，NPU 侧缺少一批 GPU 步骤：FP8 rollout、Megatron-Bridge 系列、MoE 专家并行的 Megatron 路径、GRPO 和 VLM 的 LoRA 端到端训练、Megatron 加 vLLM 的断点恢复、SGLang 的 checkpoint engine、vLLM 的三项专项测试、奖励模型的端到端训练、Liger、TileLang、flash-attn 版本对照。 | 见 4.1、4.2 和 4.4（端到端执行项 GPU 53 项、NPU 28 项） |
| 3 | 高 | 有 4 个 GPU 的 PR 测试工作流没有 NPU 对应版本。其中 TRT-LLM 是 NVIDIA 专属，另外 3 个是一般功能。 | 见 5.1 |
| 4 | 高 | NPU 测试只覆盖 A3。A2 和 A5 有镜像但没有测试。 | 见第 6 节的标签统计 |
| 5 | 中 | 只修改 `requirements-npu.txt` 时，按路径规则只有 3 个 NPU 工作流会运行。GPU 侧修改 `pyproject.toml` 或 `uv.lock` 会触发所有带这条规则的工作流。 | `pr_paths.json:21,101,149`；`gpu_unit_tests.yml:72-73` |
| 6 | 中 | NPU 的被测环境不是锁定文件，而是浮动镜像加各工作流自己固定的版本。同一个 PR 的不同 NPU 工作流可能在不同的 transformers 版本下运行，MindSpeed-Bridge 还会跟随最新提交。 | 见第 6 节的版本固定表 |
| 7 | 中 | 两个 NPU 工作流的路径规则比 GPU 窄，不响应一般的 `.py` 改动。 | `pr_paths.json:89-103,134-153` |
| 8 | 中 | NPU 作业启动前要多经过两个路由作业，超时上限合计 30 分钟。 | `precision-test-npu.yml:17,74` |
| 9 | 低 | 早期成对工作流的滞后较长，其中 `vllm` 一对是 455 天。近期已缩短。 | 见第 8 节 |
| 10 | 低 | 一个 NPU 多机工作流允许个人账号 `renjunying2` 的仓库触发。 | `nightly_kimi_k3_multinode.yml:34` |
| 11 | 低 | NPU 多机用例只在自身脚本变更时由 PR 触发，不验证一般的代码改动。 | `nightly_kimi_k3_multinode.yml:10-16` |
| 12 | 中 | NPU 的 SFT 跨引擎对照只运行 6 组配置，不比对各引擎的训练结果，使用的模型也和 GPU 不同。GPU 运行 8 组配置并比对结果。 | `e2e_sft_llm.yml:146`、`tests/special_e2e/sft/test_sft_engine_all.sh:57`、`e2e_sft_llm_ascend.yml:157-180` |

- 第 2 项里的各个测试项，哪些是 NPU 实际不支持、哪些只是没有在 PR 里覆盖，仅凭工作流文件无法判断。见第 12 节。
- 覆盖率推荐对第 5 项这类路径规则缺口的补充效果见 2.6：用完整基线 map 比对，2 个窄规则工作流分别有 102/131 和 75/126 个已覆盖文件不在路径规则内；但抽查的 14 条路由记录里没有观察到覆盖率新增可路由工作流。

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
12. **基座模型系列覆盖持平**。PR 阶段的端到端用例在两侧各覆盖 8 个模型系列，见 4.6。
13. **真实权重模型更大**。NPU 的 PR 用例使用 Qwen3.5-35B-A3B 和 Qwen3-VL-8B 的真实权重，GPU 最大的真实权重模型是 Qwen3-8B 和 Qwen2.5-VL-7B。
14. **共用的检查对所有 PR 一致**。标题、密钥扫描、pre-commit、文档构建和 CPU 单测不区分硬件；两侧的测试作业都是首次失败即停止，没有 `continue-on-error` 和重试。

## 12. 未能核实的事项

1. 第 10 节第 2 项列出的测试项里，哪些是 NPU 实际不支持，哪些只是没有在 PR 里覆盖。这需要结合模型支持文档、代码和 nightly 结果判断。
2. 运行历史中失败运行的具体原因。抽查的几个运行用作业接口查询时返回 0 个作业，无法看到失败的步骤。
3. 9.2 节的结果能否代表总体。样本是最近两周多内、恰好出现在抽样里的已合入 PR。
4. `v0.x` 维护分支上的 PR 是否有 NPU 测试。路由文件只存在于 main 以及它之后切出的分支，没有逐个分支核对。
5. 覆盖率推荐在更大样本上实际新增的工作流数量。本报告只核对了 14 条路由记录和一个完整基线 map，见 2.6。
6. 依赖固定方式的不同对测试结果的影响程度。12 月带失败 NPU job 合入的 PR 中，镜像/依赖/工具链适配占失败 job 的 44.2%，但这是按日志归因，不是因果实验，见 [merge-governance.md 第 8 节](merge-governance.md#8-2026-年-12-月带失败-npu-job-合入的-pr-与失败原因)。
7. FP8 rollout、Liger、TileLang 等在 NPU 上是否有等价实现。
8. 4.4 节的测试函数数量是静态计数，没有扣除运行时跳过。各测试在两侧实际执行并通过的函数数量没有统计。
