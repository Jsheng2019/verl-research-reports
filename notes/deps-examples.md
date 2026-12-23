# verl 依赖管理的具体实例：GPU 的锁文件与 NPU 的镜像

> 对应报告：主报告 [3.2 依赖管理](../verl-npu-gpu-gap-report.md#32-依赖管理)；补充报告 [6.5 镜像构建](../verl-guardianship-and-failures.md#65-镜像构建)、[8 GPU 侧改动依赖文件时，NPU 侧能否提前发现](../verl-guardianship-and-failures.md#8-gpu-侧改动依赖文件时npu-侧能否提前发现)

调研日期：2026-12-23。基线：上游 `verl-project/verl` main @ `4323e8ec`。本文件引用的仓库文件在 `45a81b6e` 与 `4323e8ec` 之间没有变化，行号对两个提交都适用。运行记录来自 GitHub Actions 接口和作业日志。本文件是主报告 3.2 节“实例”和“案例”两部分的证据。

标注约定：**[已核实]** 表示有文件行号、接口结果或日志原文支撑；**[推断]** 表示依据机制推理、没有直接看到；**[未能核实]** 表示现有材料不足。

## 目录

- [1. 结论概览](#1-结论概览)
- [2. GPU 侧：锁文件怎样让依赖变更在 PR 中得到验证](#2-gpu-侧锁文件怎样让依赖变更在-pr-中得到验证)
  - [2.1 机制](#21-机制-已核实)
  - [2.2 实例一：#9078，依赖升级在 PR 里被完整测试](#22-实例一9078依赖升级在-pr-里被完整测试-已核实)
  - [2.3 实例二：#9229，依赖问题在 PR 上报错，但没有阻止合入](#23-实例二9229依赖问题在-pr-上报错但没有阻止合入-已核实)
  - [2.4 抽查的 9 个依赖 PR](#24-抽查的-9-个依赖-pr-已核实)
  - [2.5 锁文件管不到的地方](#25-锁文件管不到的地方-已核实)
- [3. NPU 侧：依赖分散在多处，版本互相矛盾](#3-npu-侧依赖分散在多处版本互相矛盾)
  - [3.1 依赖写在哪些地方](#31-依赖写在哪些地方-已核实)
  - [3.2 同一个包的版本互相矛盾](#32-同一个包的版本互相矛盾-已核实)
  - [3.3 依赖文件的改动不在 PR 中验证](#33-依赖文件的改动不在-pr-中验证-已核实)
  - [3.4 冲突到运行时才发现的例子](#34-冲突到运行时才发现的例子-已核实)
  - [3.5 GPU 侧改动依赖文件时，NPU 侧的反应](#35-gpu-侧改动依赖文件时npu-侧的反应-已核实)
- [4. 案例：SGLang 升级到 1.0.0](#4-案例sglang-升级到-100)
  - [4.1 两条更新线](#41-两条更新线)
  - [4.2 时间线](#42-时间线-已核实)
  - [4.3 从时间线得到的结论](#43-从时间线得到的结论)
  - [4.4 镜像里是 SGLang 1.0.0 之后 nightly 仍然失败的原因](#44-镜像里是-sglang-100-之后-nightly-仍然失败的原因-已核实)
  - [4.5 测试脚本为什么用 sed 修改 SGLang 的源码](#45-测试脚本为什么用-sed-修改-sglang-的源码-已核实)
- [5. nightly 使用的镜像与更新机制](#5-nightly-使用的镜像与更新机制)
  - [5.1 nightly 使用什么镜像](#51-nightly-使用什么镜像-已核实)
  - [5.2 镜像怎样构建和发布](#52-镜像怎样构建和发布-已核实)
  - [5.3 CI 使用的镜像怎样更新](#53-ci-使用的镜像怎样更新-已核实-未能核实)
  - [5.4 这种更新机制的问题](#54-这种更新机制的问题-已核实)
- [6. 未能核实的事项](#6-未能核实的事项)
- [附：证据与脚本](#附证据与脚本)

## 1. 结论概览

- **GPU 侧的依赖版本写在锁文件里，锁文件随代码在同一个 PR 中修改，PR 上的测试直接按锁文件安装依赖。** 抽查 9 个改动依赖的 PR，每个都在 PR 上触发了 24 到 25 个 GPU 及通用工作流。[已核实]
- **GPU 侧依赖升级引入的问题会在 PR 上报错，但报错不阻止合入。** #9229 在 PR 上有 5 个 GPU 测试工作流失败，仍然被合入，修复在约 5 小时后才合入。[已核实]
- **NPU 侧没有锁文件，同一个包的版本分散在依赖清单、安装脚本、Dockerfile 和工作流中，多处互相矛盾。** [已核实]
- **NPU 侧代码的依赖版本和 CI 镜像的依赖版本是分开更新的。** 代码随 PR 修改，镜像由另外的工作流按 Dockerfile 构建后发布。SGLang 升级到 1.0.0 时，两者错开了 8 天，nightly 的 SGLang 作业从 12-07 到 12-14 持续失败。[已核实]
- **nightly 用的是带 `latest-` 标签的预构建镜像，标签的内容会变。** 构建和发布的流程在仓库里，CI 使用的镜像仓库的同步方式不在仓库里。[已核实] [未能核实]

## 2. GPU 侧：锁文件怎样让依赖变更在 PR 中得到验证

### 2.1 机制 [已核实]

| 项目 | 现状 | 证据 |
| --- | --- | --- |
| 锁文件 | `uv.lock` 共 6527 行、384 个包，含 1592 条 sha256 校验值 | `uv.lock` |
| 锁文件中的关键版本 | torch 2.14.0+cu130，vllm 0.35.0，sglang 1.0.0，transformers 5.24.1，numpy 2.3.5 | `uv.lock` |
| 测试命令 | `uv run --frozen --all-packages --extra vllm --extra megatron`。测试进程运行在按锁文件同步的环境里 | `.github/workflows/vllm.yml:111` |
| 触发规则 | 18 个 GPU 及通用测试工作流的 `pull_request` 路径规则包含 `uv.lock` 和 `pyproject.toml` | 见本节末尾的清单 |
| 设计说明 | 工作流注释原文：`this job runs uv run --frozen, so the lock IS the environment under test - a resolution change must be validated even when it touches no .py file` | `.github/workflows/vllm.yml:66-68`、`e2e_ppo_trainer_megatron_sglang.yml:51-53` |
| 锁文件与依赖声明同步更新 | 2026-02-23 以来改动 `pyproject.toml` 的 31 个提交中，30 个同时改了 `uv.lock`。唯一例外是 #8978，它只改了类型检查的模块清单 | `git log -- pyproject.toml uv.lock` |

路径规则包含 `uv.lock` 的 18 个工作流：`cpu_unit_tests`、`e2e_ppo_trainer_megatron_sglang`、`e2e_ppo_trainer_megatron_sglang_2`、`e2e_ppo_trainer_megatron_vllm`、`e2e_ppo_trainer_megatron_vllm_2`、`e2e_ppo_trainer_torchtitan_vllm`、`e2e_ppo_trainer_veomni_vllm`、`e2e_sft_llm`、`e2e_sft_vlm`、`e2e_v1_separate_async`、`e2e_v1_separate_async_opd`、`gpu_unit_tests`、`model`、`reward_model_sglang`、`reward_model_vllm`、`sanity`、`sgl`、`vllm`。

### 2.2 实例一：#9078，依赖升级在 PR 里被完整测试 [已核实]

[#9078](https://github.com/verl-project/verl/pull/9078) 把 SGLang 升到 1.0.0、torch 升到 2.14，2026-12-07 05:45（UTC）合入。PR 最后一个提交上触发了 36 个工作流。

| 范围 | 工作流数 | 结果 | 说明 |
| --- | --- | --- | --- |
| GPU 及通用 | 25 | 24 个通过 | 唯一失败的是 `e2e_sft_llm`，停在申请运行器的步骤，与依赖无关 |
| NPU | 11 | 7 个通过，3 个失败，1 个跳过 | 2 个 SGLang 作业报 `ImportError: cannot import name 'admin_auth_headers'`，见第 4 节；`vllm_ascend` 报端口被占用 |

合入之后，GPU 的 24 个工作流中有 22 个通过。失败的 2 个是供应链评分和一次端口被占用的 `e2e_ppo_trainer_megatron_sglang`，都与依赖无关。

证据：PR 阶段的运行 [47743159619](https://github.com/verl-project/verl/actions/runs/47743159619)（`e2e_sft_llm`）、[47743159173](https://github.com/verl-project/verl/actions/runs/47743159173)（`vllm_ascend`）；合入后的运行 [47758619902](https://github.com/verl-project/verl/actions/runs/47758619902)。

### 2.3 实例二：#9229，依赖问题在 PR 上报错，但没有阻止合入 [已核实]

[#9229](https://github.com/verl-project/verl/pull/9229) 把 vLLM 从 0.34.0 升到 0.35.0、transformers 从 5.18.0 升到 5.24.1，2026-12-17 06:31（UTC）合入。

**PR 阶段**

PR 最后一个提交上，25 个 GPU 及通用工作流中有 5 个 GPU 测试工作流失败：`vllm`、`sgl`、`e2e_ppo_trainer_megatron_sglang_2`、`e2e_ppo_trainer_megatron_vllm_2`、`e2e_ppo_trainer_veomni_vllm`。失败的报错相同：

```
ValueError: The total number of <|image_pad|> tokens in the prompts should be the same as the number of images passed. Found total 0 <|image_pad|> tokens and 1 images.
```

这是新版本的 transformers 与现有代码不兼容：Qwen 的图片占位符被注册为特殊 token，解码时被去掉，transformers 随后在校验图片数量时报错。

| 工作流 | PR 阶段的运行 | 合入后 main 上的运行 |
| --- | --- | --- |
| `vllm` | [49988231171](https://github.com/verl-project/verl/actions/runs/49988231171) | [49992744851](https://github.com/verl-project/verl/actions/runs/49992744851) |
| `sgl` | [49988231461](https://github.com/verl-project/verl/actions/runs/49988231461) | [49992745106](https://github.com/verl-project/verl/actions/runs/49992745106) |
| `e2e_ppo_trainer_megatron_sglang_2` | [49988231251](https://github.com/verl-project/verl/actions/runs/49988231251) | [49992744839](https://github.com/verl-project/verl/actions/runs/49992744839) |
| `e2e_ppo_trainer_megatron_vllm_2` | [49988231478](https://github.com/verl-project/verl/actions/runs/49988231478) | [49992744930](https://github.com/verl-project/verl/actions/runs/49992744930) |
| `e2e_ppo_trainer_veomni_vllm` | [49988231343](https://github.com/verl-project/verl/actions/runs/49988231343) | [49992745160](https://github.com/verl-project/verl/actions/runs/49992745160) |

**合入之后**

- PR 被合入，main 上同样的 5 个工作流随即失败。
- [#9326](https://github.com/verl-project/verl/pull/9326) 在 11:16（UTC）合入，约 5 小时后修复了这个报错。它的 PR 说明第一句是 “Fix the shared multimodal postprocessing failure in upstream CI after #9229”，并列出了上表中 3 个 PR 阶段的运行链接。
- `vllm` 工作流在 main 上到 12-21 才再次通过。期间失败的换成另外两个测试：12-17 是 `test_vllm_topk_support.py`，12-20 和 12-21 是 `test_multi_modal.py::test_multimodal_tool_agent`。这两个失败与依赖升级的关系没有查清。

证据：[50040302278](https://github.com/verl-project/verl/actions/runs/50040302278)（12-17）、[50612516457](https://github.com/verl-project/verl/actions/runs/50612516457)（12-20）、[50711348371](https://github.com/verl-project/verl/actions/runs/50711348371)（12-21）。

### 2.4 抽查的 9 个依赖 PR [已核实]

2026-09-30 GPU CI 迁移到 uv 之后（#8065），抽查 9 个改动 `pyproject.toml` 或 `uv.lock` 的 PR，统计 PR 最后一个提交上触发的 GPU 及通用工作流数。工作流被触发不等于实际执行。

| PR | 合入日期 | GPU 及通用工作流数 |
| --- | --- | --- |
| #8065 | 2026-09-30 | 24 |
| #8390 | 2026-10-26 | 25 |
| #7971 | 2026-11-02 | 25 |
| #8498 | 2026-11-02 | 25 |
| #8654 | 2026-11-13 | 25 |
| #8780 | 2026-11-26 | 25 |
| #9078 | 2026-12-07 | 25 |
| #9014 | 2026-12-14 | 25 |
| #9229 | 2026-12-17 | 25 |

### 2.5 锁文件管不到的地方 [已核实]

`setup.py:59-60` 的 sglang 附加依赖仍写着 `sglang==0.5.8` 和 `torch==2.9.1`。锁文件里是 1.0.0 和 2.14.0。通过 pip 安装的用户不经过锁文件。

## 3. NPU 侧：依赖分散在多处，版本互相矛盾

### 3.1 依赖写在哪些地方 [已核实]

| 位置 | 数量 | 说明 |
| --- | --- | --- |
| `requirements-npu.txt` | 24 个包 | 8 个带版本约束，只有 3 个精确固定版本：`triton-ascend==3.2.2`、`TransferQueue==0.1.12`、`tilelang==0.1.15` |
| `scripts/install_vllm_mcore_npu.sh`、`scripts/install_sglang_mcore_npu.sh` | 2 个安装脚本 | vLLM 和 SGLang 两条安装路线，各自的 torch、transformers、triton-ascend 版本不同 |
| `docker/ascend/Dockerfile.*` | 34 个 | 34 个都安装 `requirements-npu.txt`，再各自安装其他包 |
| Ascend 工作流 | 23 个带 ascend 的工作流 | 其中 7 个在作业里用 `pip install 包==版本` 补装依赖，共 10 处 |

### 3.2 同一个包的版本互相矛盾 [已核实]

不同 CANN 版本或不同 verl 版本的 Dockerfile 之间版本不同，这是正常的。下表列出的是描述同一套环境时出现的矛盾。

| 包 | 一处的写法 | 另一处的写法 |
| --- | --- | --- |
| triton-ascend | `requirements-npu.txt:23` 固定 3.2.2 | `scripts/install_vllm_mcore_npu.sh:79` 在装完这个文件后改回 3.6.0.post3，第 78 行的注释写明是为了撤销 `requirements-npu.txt` 的固定。`docker/ascend/Dockerfile.ascend.sglang_9.1.0_a3:113` 改成 3.6.0.post2，第 111 行有同样的注释 |
| transformers | `scripts/install_vllm_mcore_npu.sh:20` 固定 5.19.0 | `scripts/install_sglang_mcore_npu.sh:58` 固定 5.10.4。`docker/ascend/Dockerfile.ascend.sglang_9.1.0_a3:52` 用 `sed` 把 SGLang 源码里的 5.19.0 改成 5.12.1。NPU 工作流又分别补装 5.16.1（`e2e_sft_llm_ascend.yml:91`、`nightly_ascend.yml:648`）、5.19.0（`e2e_ppo_trainer_veomni_vllm_ascend.yml:89`）和 5.21.0（`e2e_ascend.yml:235`、`nightly_ascend.yml:413`） |
| torch | `scripts/install_vllm_mcore_npu.sh:18` 固定 2.13.0 | `scripts/install_sglang_mcore_npu.sh:16` 固定 2.8.0。`docker/ascend/Dockerfile.ascend.sglang_9.1.0_a3:47` 是 2.10.0 |
| sglang | `scripts/install_sglang_mcore_npu.sh:7` 用 v0.5.10，安装文档的版本表也是这个版本（`docs/ascend_tutorial/zh/get_start/install_guidance.rst:252`） | `docker/ascend/Dockerfile.ascend.sglang_9.1.0_a3:29` 是 v1.0.0 |
| numpy | `requirements-npu.txt:9` 要求低于 2.0.0 | 12-07 的 PR 检查日志显示，SGLang 作业的环境里装的是 2.4.6，同环境的 scipy 提示它要求 numpy 低于 2.3.0 |

### 3.3 依赖文件的改动不在 PR 中验证 [已核实]

- `.github/workflows/` 下没有任何工作流引用 `requirements-npu.txt`、`install_vllm_mcore_npu.sh` 或 `install_sglang_mcore_npu.sh`。
- `docker/ascend/` 下的 Dockerfile 只出现在镜像构建工作流的路径规则里。这些工作流没有 `pull_request` 触发，见 5.2 节。
- 冲突到构建镜像时才暴露的两个例子，日志摘自补充报告 6.5 节的抽样：
  - SGLang 镜像在 11-23 和 11-28 的构建报 `ERROR: Package 'megatron-core' requires a different Python: 3.11.14 not in '>=3.12'`。运行 [45211980394](https://github.com/verl-project/verl/actions/runs/45211980394)、[46163033885](https://github.com/verl-project/verl/actions/runs/46163033885)。（这个错误从 09-29 起每天出现，SGLang A3 的定时构建 09-29 至 12-01 共 62 次失败、2 次取消，最后一次成功的镜像是 09-28 的；根因和影响见 4.2 节、4.3 节。）
  - A5 镜像在 12-20 的构建报 `No matching distribution found for memfabric-hybrid==1.3.2.dev20261216`，出在安装 vLLM-Ascend 自带的 `requirements.txt` 时。运行 [50666930103](https://github.com/verl-project/verl/actions/runs/50666930103)。

### 3.4 冲突到运行时才发现的例子 [已核实]

[#6820](https://github.com/verl-project/verl/pull/6820) 在 2026-06-25 合入，把 `requirements-npu.txt` 中的 numpy 放宽到 `>=2.0.0`。[#6900](https://github.com/verl-project/verl/pull/6900) 在 6 天后合入，改回 `<2.0.0`。它的 PR 说明写的原因是 “triton-ascend 3.2.1 depends on numpy==1.26.4”。

### 3.5 GPU 侧改动依赖文件时，NPU 侧的反应 [已核实]

GPU 侧的依赖由 `uv.lock` 固定。GPU 测试工作流的 PR 路径过滤包含 `pyproject.toml` 和 `uv.lock`（例如 `e2e_ppo_trainer_megatron_vllm.yml` 中 `pyproject.toml` 出现 2 次、`uv.lock` 出现 4 次），作业用 `uv run --frozen` 安装，所以依赖升级在 PR 中就得到验证。NPU 侧对这类改动没有对应的检查：

| GPU 侧的改动 | NPU 侧的反应 | 依据 |
|---|---|---|
| 只改 `uv.lock` | 不选中任何 NPU 工作流 | `scripts/ci/coverage/pr_paths.json` 的 14 组路径规则都不含 `uv.lock`；覆盖率映射只记录 `verl/` 下的代码 |
| 改 `pyproject.toml`、`requirements-npu.txt` 或 `setup.py` | 选中 3 个工作流 | 这三个文件出现在 `e2e_ascend.yml`、`e2e_ppo_trainer_megatron_vllm_ascend.yml` 和 `e2e_v1_separate_async_ascend.yml` 的路径规则里（`pr_paths.json:20-22`、`100-102`、`149-151`） |
| 被选中的工作流能否发现版本问题 | 多数情况下不能 | NPU 作业使用现成的镜像，再执行 `pip install --no-deps -e .`；`.github/workflows/` 下名称含 `ascend` 或 `npu` 的工作流都不引用 `requirements-npu.txt`、`pyproject.toml` 或 `uv.lock` |
| 镜像构建 | PR 阶段不构建 | `docker-build-ascend-*.yml` 的触发方式是 `push`、`schedule` 和 `workflow_dispatch`；构建作业的条件是 `github.event_name != 'pull_request'`（`docker-build-ascend-a3.yml:25,136`） |
| nightly | 不受影响 | nightly 使用镜像里的版本 |
| 版本比对 | 没有 | `scripts/`、`docs/`、`tests/special_npu/`、`.github/workflows/` 和 `docker/` 中，提到 `uv.lock` 的只有 GPU 工作流和 `.github/workflows/README.md` |

实例是 #9078：它把 `uv.lock` 中的 sglang 升到 1.0.0，GPU 侧在 PR 中通过了 24 个工作流。NPU 侧的 SGLang 作业在 PR 阶段用旧镜像运行，报 `ImportError: cannot import name 'admin_auth_headers'`（见 4.2 节）。PR 照常合入。

要提前发现这类问题，可以补三项，按成本从低到高：版本差异检查（`uv.lock` 中 sglang、vllm、transformers、torch 的版本变化时与 NPU 的版本声明比较）；在 PR 中把 NPU 的依赖清单叠加安装到现有镜像上并运行单元测试；Dockerfile 有改动时在 PR 中构建镜像并让 NPU 作业使用。这三项是建议。

## 4. 案例：SGLang 升级到 1.0.0

### 4.1 两条更新线

| 线 | 改什么 | 由谁更新 | 何时对测试生效 |
| --- | --- | --- | --- |
| 代码的依赖版本 | GPU：`pyproject.toml` 和 `uv.lock`。NPU：`requirements-npu.txt`、安装脚本、Dockerfile | 随 PR 修改 | GPU：PR 上的测试直接按新锁文件运行。NPU：改依赖文件的 PR 不触发任何安装或构建 |
| CI 镜像的依赖版本 | `docker/ascend/` 下的 Dockerfile | 镜像构建工作流在合入后或每日定时构建并发布 | CI 用的镜像仓库更新之后，而且不记录在被测提交里 |

### 4.2 时间线 [已核实]

时间为 UTC。nightly 的结果取 `quick_start_qwen3_0_6b_fsdp2_sglang_ascend` 作业在 18 点时段的运行。

| 时间 | 事件 | 结果 | 证据 |
| --- | --- | --- | --- |
| 09-29 08:11 | #8051 合入：移除 legacy mbridge，SGLang 8.5 的 Dockerfile 改为安装 Megatron-LM `core_v0.18.0` + MindSpeed-Bridge + Megatron-Bridge。基础镜像还是 Python 3.11.14 | push 触发的构建失败，报 `ERROR: Package 'megatron-core' requires a different Python: 3.11.14 not in '>=3.12'`。此后每天的定时构建失败，`latest-sglang-a3-ubuntu` 停在 09-28 的旧镜像（Python 3.11.14、torch 2.8.0、sglang 0.5.10、mbridge 0.15.1，没有 megatron.bridge） | 提交 f1db883c；11-28 的构建 [46163033885](https://github.com/verl-project/verl/actions/runs/46163033885) |
| 10-09 起 | nightly 的 Megatron 加 SGLang 作业（`grpo-qwen3-30b-megatron-sglang` 等） | 在旧镜像上运行 main 的新代码，报 `No module named 'megatron.bridge'`（09-29 至 10-08 先被模型路径错误挡住）。一直持续到 12-06 | 运行 [37964596677](https://github.com/verl-project/verl/actions/runs/37964596677) |
| 11-30 | #8890 新增 CANN 9.1.0 的 SGLang Dockerfile，当时用 SGLang v0.5.20。构建工作流把镜像发布到 `latest-sglang-cann9.1.0-a3-ubuntu` | CI 使用的标签 `latest-sglang-a3-ubuntu` 没有得到新镜像 | 提交 d831e7e4 |
| 12-02 | #8937 把 CANN 8.5 镜像的发布改为带版本号的标签 | 此后没有工作流更新 `latest-sglang-a3-ubuntu`，直到 12-07 | #8955 的说明 |
| 12-04 至 12-06 | nightly 的 SGLang 作业 | 失败。作业环境是 Python 3.11、torch 2.8.0，对应 CANN 8.5 的旧镜像 | [47393911020](https://github.com/verl-project/verl/actions/runs/47393911020) |
| 12-07 02:10 | #8955 把发布标签改回 `latest-sglang-a3-ubuntu`。合入触发的构建成功 | quay.io 上的这个标签换成了 CANN 9.1.0 的镜像（Python 3.12，带 Megatron-Bridge v0.5.0）。当晚 nightly 的 SGLang 作业环境变为 Python 3.12.13、sglang 0.5.20，`No module named 'megatron.bridge'` 消失 | [47733800573](https://github.com/verl-project/verl/actions/runs/47733800573) |
| 12-07 03:33 | #9078 的 PR 检查运行。代码开始要求 SGLang 1.0.0 | NPU 的 2 个 SGLang 作业报 `ImportError: cannot import name 'admin_auth_headers'`。作业环境仍是 Python 3.11、torch 2.8.0 | 作业 146378828762、146378829619 |
| 12-07 05:45 | #9078 合入 | 带着上述 NPU 失败合入 | PR #9078 |
| 12-07、12-08 的 nightly | 两个 0.6B 的 SGLang 作业 | 失败，报同一个导入错误。作业环境已变为 Python 3.12、torch 2.10.0，说明 CI 用上了 CANN 9.1.0 的镜像，但镜像里的 SGLang 还不是 1.0.0 | [47886402831](https://github.com/verl-project/verl/actions/runs/47886402831)、[48125958788](https://github.com/verl-project/verl/actions/runs/48125958788) |
| 12-07、12-08 的 nightly | 30B 的 SGLang 作业 | 失败，报 `SyntaxError: unmatched ')'`。包列表显示镜像里是 sglang 0.5.20。测试脚本按行号注释镜像里 SGLang 的 `unquant.py` 第 314 至 318 行，行号与 0.5.20 的源码对不上，文件被改坏 | [47875060061](https://github.com/verl-project/verl/actions/runs/47875060061)、[48114576229](https://github.com/verl-project/verl/actions/runs/48114576229) |
| 12-09 13:13 | #9134 把两个 Dockerfile 改为 SGLang v1.0.0 | 合入。PR 上只触发了 4 个工作流，都不构建镜像 | PR #9134 |
| 12-09 13:13 至 13:48 | 合入触发的构建。amd64 和 arm64 两个架构构建成功，合并发布成功 | SGLang 1.0.0 镜像被推送到 `latest-sglang-a3-ubuntu`。同一个运行里旧的 CANN 8.5 作业失败，运行整体显示为失败 | [48309890463](https://github.com/verl-project/verl/actions/runs/48309890463) |
| 12-09 至 12-12 的 nightly | 两个 0.6B 的 SGLang 作业 | 失败。导入错误消失，包列表显示镜像里是 sglang 1.0.0。新报错是 `RuntimeError: SGLang only supports sm75 and above.` | [48369580116](https://github.com/verl-project/verl/actions/runs/48369580116)、[48611928622](https://github.com/verl-project/verl/actions/runs/48611928622)、[48843484404](https://github.com/verl-project/verl/actions/runs/48843484404)、[49007758874](https://github.com/verl-project/verl/actions/runs/49007758874) |
| 12-09 至 12-14 的 nightly | 30B 的 SGLang 作业 | 失败，报 `TypeError: Unexpected keyword argument 'enable_dp_attention'` | [48357887956](https://github.com/verl-project/verl/actions/runs/48357887956) 至 [49344081505](https://github.com/verl-project/verl/actions/runs/49344081505) |
| 12-13 13:17 | #9153 修改 `verl/workers/rollout/sglang/async_sglang_server.py`：在 NPU 上没有指定时，默认 `device=npu` 和 `attention_backend=ascend` | 合入。当晚的报错变成下面的 `DriverConfig` 错误 | PR #9153 |
| 12-13、12-14 的 nightly | 两个 0.6B 的 SGLang 作业 | 失败，报 `AttributeError: 'DriverConfig' object has no attribute '_active'` | [49144592378](https://github.com/verl-project/verl/actions/runs/49144592378)、[49355893597](https://github.com/verl-project/verl/actions/runs/49355893597) |
| 12-15 12:34 | #9189 调整 nightly 的测试脚本：关闭融合算子，删除 `enable_dp_attention` 参数，删除按行号修改 SGLang 源码的补丁，并在启动 SGLang 时指定 `device=npu` | 合入 | PR #9189 |
| 12-15 起 | nightly 的 SGLang 作业 | 通过 | [49610662116](https://github.com/verl-project/verl/actions/runs/49610662116) |
| 12-07 至 12-20 | SGLang 镜像的每日定时构建 | 除 12-07 和 12-09 由合入触发的两次外全部失败。12-21 合入 #9303 后恢复 | 补充报告 6.5 节 |

### 4.3 从时间线得到的结论

- **GPU 侧一次 PR 就完成了升级。** #9078 的 GPU 测试按新锁文件运行并通过，合入当天 GPU 侧就用上了 SGLang 1.0.0。
- **更早还有一次镜像停更 60 多天。** 09-29 合入的 #8051 让 SGLang A3 的定时构建从 09-29 到 12-01 全部失败（62 次失败、2 次取消），CI 标签停在 09-28 的旧镜像上，nightly 从 10-09 起报缺少 `megatron.bridge`，直到 12-07 标签切换到 CANN 9.1.0 镜像。根因和时间线见 4.2 节。
- **NPU 侧分了三步，跨了 8 天。** 12-07 代码开始要求 1.0.0，12-09 镜像才有 1.0.0，12-13 和 12-15 代码与测试脚本才适配新镜像。每一步之间，nightly 的 SGLang 作业都是失败的。
- **#9078 的 NPU 检查测不到这次升级。** 作业在旧镜像上运行新代码，只能报出导入错误，不能验证 SGLang 1.0.0 在 NPU 上是否可用。
- **镜像换到 1.0.0 之后，nightly 仍然失败了 6 个晚上。** nightly 与 PR 检查使用同一个镜像标签，12-09 晚的作业日志里包列表显示 sglang 1.0.0。失败的原因是代码和测试脚本没有适配新镜像，共三个，见 4.4 节。
- **测试脚本与镜像内容耦合。** #9189 之前，`tests/special_npu/nightly_ci_ascend/run_grpo_qwen3_30b_megatron_sglang_npu.sh` 用 `sed -i '314,318s/^/        # /'` 按行号修改镜像里 SGLang 的源码，作为对 SGLang 问题 26032 的临时修复。12-07 和 12-08 的日志显示，这条命令执行之后，同一个文件在第 320 行报 `SyntaxError`。补丁的来由见 4.5 节。

### 4.4 镜像里是 SGLang 1.0.0 之后 nightly 仍然失败的原因 [已核实]

| 作业 | 时间 | 报错 | 原因 | 修复 |
| --- | --- | --- | --- | --- |
| 0.6B 的两个 SGLang 作业 | 12-09 至 12-12 | `SGLang only supports sm75 and above`，出在 SGLang 加载模型时的 `maybe_downgrade_dtype_for_legacy_gpu` | SGLang 服务启动时没有指定 NPU，选成了 CUDA 设备。#9153 的说明写道，torch_npu 的 CUDA 兼容层会让 SGLang 检测到 CUDA。当时的测试脚本只传了 `attention_backend`，没有传 `device` | #9153 在 `async_sglang_server.py` 中加入默认值：NPU 上没有指定时使用 `device=npu` 和 `attention_backend=ascend`，12-13 合入 |
| 30B 的 SGLang 作业 | 12-09 至 12-14 | `TypeError: Unexpected keyword argument 'enable_dp_attention'`，出在 `async_sglang_server.py` 构造 SGLang 的 `ServerArgs` 时 | 测试脚本传了 `engine_kwargs.sglang.enable_dp_attention=False`，镜像里的 SGLang 1.0.0 不接受这个参数 | #9189 从测试脚本里删掉这个参数，12-15 合入 |
| 0.6B 的两个 SGLang 作业 | 12-13、12-14 | `AttributeError: 'DriverConfig' object has no attribute '_active'`，出在 `verl/workers/kernel/linear_cross_entropy/triton/lce_asc.py:115` | verl 的融合交叉熵算子访问 Triton 驱动对象的 `_active` 属性，镜像里的 Triton 版本没有这个属性。这个问题在 12-12 之前被第一行的报错掩盖 | #9189 在 nightly 测试里设置 `use_fused_kernels=False`，12-15 合入 |

三个原因都出在代码和测试脚本一侧，镜像本身已经完成了升级。第一个原因需要修改 verl 的代码，后两个只需要修改测试脚本。

### 4.5 测试脚本为什么用 `sed` 修改 SGLang 的源码 [已核实]

- **目的**：绕过 SGLang 在 NPU 上的一个缺陷，即 MoE 模型在 RL 训练中在线更新权重失败，对应 SGLang 的 issue 26032。脚本里的注释写的是 “This is a temporary fix for https://github.com/sgl-project/sglang/issues/26032”。
- **缺陷的原因**，摘自该 issue：SGLang 加载 MoE 模型后，在 NPU 上把专家权重 `w13_weight` 和 `w2_weight` 就地转置，权重的形状随之改变。单纯推理时，这个处理只在加载时做一次，没有问题。RL 训练每一步都要用训练端的权重更新 SGLang，训练端给出的权重是原始形状，与已经转置的参数对不上，SGLang 报 “start out of range”。
- **补丁的内容**：该 issue 给出了一个改法，去掉加载时的转置，改为在计算时转置。测试脚本的三条 `sed` 命令照搬了这个改法。补丁加入时，CI 镜像对应的 Dockerfile 使用 SGLang v0.5.10。在这个版本的 `python/sglang/srt/layers/quantization/unquant.py` 中，第 314 至 318 行正是加载时转置的那段代码，第 632 行和第 656 行是使用专家权重的两处。
- **为什么写在测试脚本里**：缺陷在 SGLang 中，不在 verl 中。该 issue 在 2026-05-22 提出，没有看到对应的修复 PR，7 月 22 日因长期无活动被自动关闭。SGLang 安装在预构建的 CI 镜像里，测试脚本无法修改镜像，只能在作业启动后修改镜像里的源码。这段补丁随 #6521 在 2026-05-29 加入，该 PR 的说明没有提到它。
- **补丁删除后的情况**：#9189 在 2026-12-15 删除了补丁，之后 nightly 通过。SGLang 1.0.0 中这段逻辑已经移到别的类里，原始缺陷是否已修复没有核实。

## 5. nightly 使用的镜像与更新机制

### 5.1 nightly 使用什么镜像 [已核实]

| 项目 | 内容 | 证据 |
| --- | --- | --- |
| 触发 | 每天 UTC 的 17 点、18 点、19 点各运行一次 | `.github/workflows/nightly_ascend.yml:36-38` |
| vLLM 镜像 | 12 个作业中 9 个使用 `swr.cn-southwest-2.myhuaweicloud.com/base_image/ascend-ci/verl/verl:latest-vllm-a3-ubuntu` | `nightly_ascend.yml:57` 等 |
| SGLang 镜像 | 3 个作业使用同一仓库的 `latest-sglang-a3-ubuntu`：`grpo-qwen3-30b-megatron-sglang`、`quick_start_qwen3_0_6b_megatron_sglang`、`quick_start_qwen3_0_6b_fsdp2_sglang` | `nightly_ascend.yml:290, 530, 578` |
| 镜像之上 | 作业启动后执行 `pip install --no-deps -e .` 安装被测提交的代码。部分作业再补装指定版本的 transformers | `nightly_ascend.yml:80, 412-413, 648` |

PR 检查和覆盖率采集使用同样的两个镜像标签。全部 Ascend 工作流中，`latest-vllm-a3-ubuntu` 被引用 28 次，`latest-sglang-a3-ubuntu` 被引用 8 次。

### 5.2 镜像怎样构建和发布 [已核实]

| 项目 | vLLM 镜像 | SGLang 镜像 |
| --- | --- | --- |
| 构建工作流 | `docker-build-ascend-a3.yml` | `docker-build-ascend-sglang-a3.yml` |
| 使用的 Dockerfile | `docker/ascend/Dockerfile.ascend_9.3.0_a3`，12-22 之前是 `Dockerfile.ascend_9.2.1_a3` | `docker/ascend/Dockerfile.ascend.sglang_9.1.0_a3` |
| 发布的标签 | `latest-vllm-a3-ubuntu`，同时构建带版本号的 v0.10.0 镜像 | `latest-sglang-a3-ubuntu` |
| 发布到哪里 | `quay.io/ascend/verl` | `quay.io/ascend/verl` |
| 合入触发的条件 | main 上的改动涉及对应的 Dockerfile 或工作流文件 | 同左 |
| 每日定时 | 19:00（UTC） | 16:00（UTC） |
| 手动触发 | 支持 | 支持 |
| 构建环境 | GitHub 托管的 amd64 和 arm64 运行器，分架构构建后合并 | 同左 |

### 5.3 CI 使用的镜像怎样更新 [已核实] [未能核实]

- **仓库里没有向 CI 镜像仓库推送的步骤。** 构建工作流只推送到 quay.io。CI 从华为云的镜像仓库拉取同名标签。两者之间怎样同步，仓库里看不到。
- **CI 使用的镜像内容确实会跟着变。** nightly 的 SGLang 作业环境在 12-07 从 Python 3.11、torch 2.8.0 变为 Python 3.12、torch 2.10.0，时间在 #8955 的构建成功之后。12-09 的导入错误在镜像发布之后消失。〔推断〕CI 镜像仓库按同名标签同步 quay.io 上的镜像。
- **vLLM 镜像的内容在 12 月变化不大。** 12-01 到 12-21 的 nightly 日志里，vLLM 作业环境里的 torch 一直是 2.10.0，与当时的 `Dockerfile.ascend_9.2.1_a3` 一致。12-22 起，这份 Dockerfile 改为 torch 2.13.0。

### 5.4 这种更新机制的问题 [已核实]

- **被测环境不随被测提交固定。** 同一个提交在不同的日子运行，使用的依赖版本可能不同。
- **更新链路有一部分不在仓库里。** 构建是否成功可以在仓库的运行记录里看到，CI 是否用上了新镜像只能从作业日志里推断。
- **发布标签写错会让更新停住。** 11-30 到 12-07，新的 SGLang 镜像被发布到另一个标签，CI 使用的标签没有得到新镜像， nightly 的 SGLang 作业一直运行在旧镜像上。
- **每日构建经常失败。** 近一个月 SGLang 镜像的 30 次构建中成功 7 次。Dockerfile 的修改合入后，要靠合入触发的构建才能及时发布，见 4.2 节 12-09 的记录。
- **构建连续失败会让 CI 长时间停在旧镜像上。** 09-29 至 12-01 SGLang A3 的定时构建 62 次失败、2 次取消、0 次成功，是这种情况的实例，见 4.2 节。
- **同一个工作流里的多个作业可以写同一个标签。** 到 12-21 为止，`docker-build-ascend-sglang-a3.yml` 同时包含 CANN 8.5 和 CANN 9.1.0 两组作业。#8937 和 #9262 分别把它们改为带版本号的标签和删除。

## 6. 未能核实的事项

- CI 镜像仓库与 quay.io 之间的同步方式和延迟。
- CI 的自托管运行器在作业启动时是否每次都重新拉取镜像，还是优先使用本地已有的镜像。
- 12-01 之前 CI 使用的 SGLang 镜像由哪一份 Dockerfile 构建。作业环境的 torch 和 Python 版本与 `Dockerfile.ascend.sglang_8.5.0_a3_v0.9.1` 一致。
- #9229 合入后 `vllm` 工作流另外两个测试的失败是否与依赖升级有关。
- 12-07 至 12-20 SGLang 镜像每日构建失败与各次 Dockerfile 修改的对应关系。抽样看到的报错见补充报告 6.5 节。

## 附：证据与脚本

- `scripts/deps-examples/` 下的脚本只调用 GitHub 接口读取运行记录，没有写入操作。
  - `pr_runs.py`、`pr_runs_compact.py`、`pr_heads.py`：列出 PR 和合入提交上的工作流运行。
  - `failed_runs.py`：列出失败的运行、作业和步骤。
  - `npu_pins.py`：提取 NPU 依赖文件中的版本声明。
  - `nightly_sglang_env.py`：按日提取 nightly SGLang 作业的环境和报错。
- `data/deps-examples/` 保存了本文件引用的作业日志。
