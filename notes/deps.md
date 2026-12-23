# verl 依赖管理差距：GPU 与昇腾 NPU 对比

> 对应报告：主报告 [3.2 依赖管理](../verl-npu-gpu-gap-report.md#32-依赖管理)

调研日期：2026-12-22。基线：上游 `verl-project/verl` main @ 45a81b6e；配套仓库 `verl-project/verl-ascend-recipe` @ 609a471；GPU 配套仓库 `verl-project/verl-recipe`（主仓 `recipe` 子模块，固定在 e7f8895）。本文件只覆盖依赖管理的现状和最近 12 个月的更新方式；各历史版本的依赖版本矩阵由另一条调研线负责。

标注约定：**[已核实]** 表示有文件行号或 API 结果支撑；**[推断]** 表示依据机制推理、未实测；**[未能核实]** 表示现有材料不足。

## 目录

- [结论概览](#结论概览)
- [1. GPU 侧依赖如何管理](#1-gpu-侧依赖如何管理-已核实)
- [2. NPU 侧依赖如何管理](#2-npu-侧依赖如何管理)
  - [2.1 声明位置](#21-声明位置)
  - [2.2 版本来源](#22-版本来源)
  - [2.3 未固定或会漂移的输入](#23-未固定或会漂移的输入)
  - [2.4 CI 如何获得环境](#24-ci-如何获得环境)
  - [2.5 NPU 不走 uv 是上游有意为之](#25-npu-不走-uv-是上游有意为之)
  - [2.6 为什么没有把 NPU 依赖写进 requirements / pyproject](#26-为什么没有把-npu-依赖写进-requirements--pyproject)
- [3. requirements-npu.txt 与 requirements.txt 逐项差异](#3-requirements-nputxt-与-requirementstxt-逐项差异-已核实)
- [4. 更新方式与频率](#4-更新方式与频率)
  - [4.1 每月提交数（2025-12 到 2026-12）](#41-每月提交数2025-12-到-2026-12已核实)
  - [4.2 dependabot 的覆盖情况](#42-dependabot-的覆盖情况-已核实)
  - [4.3 依赖升级后由哪些 CI 验证](#43-依赖升级后由哪些-ci-验证)
- [5. 可安装性与可复现性](#5-可安装性与可复现性)
  - [配套 recipe 仓库](#配套-recipe-仓库)
- [6. main 分支当前版本对照（2026-12-22）](#6-main-分支当前版本对照2026-12-22)
- [7. 差距清单（按影响程度排序）](#7-差距清单按影响程度排序)
- [8. 对等或 NPU 侧做得较好的地方](#8-对等或-npu-侧做得较好的地方)
- [9. 未能核实的事项](#9-未能核实的事项)
- [附：使用的脚本](#附使用的脚本)

## 结论概览

- 两侧最大的差别是机制而不是更新频率：GPU 侧由带哈希的 `uv.lock` 统一解析并在 CI 中直接作为被测环境；NPU 侧没有锁文件，依赖在镜像构建或安装时由 pip 现场解析。
- NPU 侧存在若干会漂移的输入：nightly 源、按发布分支克隆的 vllm-ascend、按默认分支克隆的三个 MindSpeed 系组件、每日重建的 `latest-*` 镜像。
- NPU 侧的依赖变更不会在提交它的 PR 中被验证：没有任何工作流安装 `requirements-npu.txt` 或执行两个 NPU 安装脚本，Dockerfile 只在合入后或每日定时构建。
- 更新频率两侧相当；dependabot 在两侧都基本不起作用（159 个 PR 只合入 1 个）。

## 1. GPU 侧依赖如何管理 [已核实]

| 项目 | 现状 | 证据 |
| --- | --- | --- |
| 声明位置 | `pyproject.toml` 的 13 个 extras：`verl-core`、`vllm`、`sglang`、`fsdp`、`megatron`、`veomni`、`torchtitan`、`cpu`、`ci`、`math`、`test`、`flash-attn-cu130torch214`、`cupy-cu130`；`trtllm` 暂缓 | `pyproject.toml:28-264` |
| 关键版本 | torch 2.14.0（vllm）/ 2.14.1（sglang），vllm 0.35.0，sglang 1.0.0，transformers 5.24.1，transformer-engine 2.20.2，flash-attn 2.8.3，megatron-core `core_v0.19.2`，megatron-bridge 0.6.2，deep-ep 1.2.1，veomni 0.1.15 | `pyproject.toml:91-212, 404-419, 490-501` |
| 互斥关系 | vllm / sglang / cpu 互斥，cpu 与所有训练后端互斥 | `pyproject.toml:380-386` |
| 锁文件 | `uv.lock` 共 6527 行、384 个包、1592 条 sha256 哈希；来源为 PyPI 541 项、pytorch cu130 索引 78 项、cpu 索引 14 项、wheelhouse 5 项、git 2 项 | `uv.lock` |
| 重型包来源 | apex、flash-attn、transformer-engine、deep-ep、megatron-bridge 从 `verl-wheelhouse` 取预编译 wheel；megatron-core 和 VeOmni 按 git 标签或提交取源码 | `pyproject.toml:490-542` |
| wheelhouse | 仓库 2026-07-31 创建；近期发布 transformer-engine v2.20.2、megatron-bridge v0.6.2、flash-attention v2.8.3、deep-gemm、deep-ep、apex（2026-11-24 与 2026-12-01）；共 90 个路径，没有 npu 或 ascend 相关内容 | `gh api repos/verl-project/verl-wheelhouse/releases` |
| 环境工具 | `manage_envs.py` 提供 `lock`、`sync`、`run`、`shell`、`list`、`clean`、`prefetch` | `manage_envs.py:15-52` |
| dependabot | pip 生态、根目录、每周检查 | `.github/dependabot.yml` |
| 镜像 | `Dockerfile.uv.cu130`（CUDA 13.0.2，把 uv 缓存烘焙进镜像）、`Dockerfile.stable.vllm/sglang/trtllm`、按版本命名的目录（verl0.4 到 verl0.6.1） | `docker/README.md:165-198` |
| CI 安装方式 | 镜像 `verlai/verl:uv.cu130.dev5` 上执行 `uv run --frozen --all-packages --extra ...`，没有单独的安装步骤 | `.github/workflows/vllm.yml:82,111`、`e2e_ppo_trainer_megatron_vllm.yml:100,130` |
| 文档口径 | “没有安装步骤”，uv 不从源码编译原生包 | `docs/start/install.rst:45-51, 64-78` |

**GPU 侧自身的观察（中立记录）**：GPU 版本有三处声明且互不一致。`uv.lock` 是 torch 2.14.x、vllm 0.35.0；`Dockerfile.stable.vllm` 是 torch 2.11.0、vllm 0.24.0（最后修改于 2026-07-28）；`setup.py` 的 extras 是 sglang 0.5.8、torch 2.9.1、vllm>=0.18.0（`setup.py:53-63`）。CI 实际验证的是 `uv.lock` 这一套。

## 2. NPU 侧依赖如何管理

### 2.1 声明位置

| 文件 | 内容 | 证据 |
| --- | --- | --- |
| `requirements-npu.txt` | 24 个包，多数不固定版本 | `requirements-npu.txt:1-25` |
| `scripts/install_vllm_mcore_npu.sh` | 20 条 pip 安装、9 次 git 克隆、10 个源码可编辑安装；固定 torch 2.13.0、torch_npu 2.13.0.post1、transformers 5.19.0、vLLM v0.34.0、vLLM-Ascend `releases/v0.34.0`、MindSpeed `26.3.0_core_r0.18.0`、Megatron-LM `core_v0.18.2` 等 | `scripts/install_vllm_mcore_npu.sh:18-83` |
| `scripts/install_sglang_mcore_npu.sh` | 18 条 pip 安装、8 次 git 克隆、9 个源码可编辑安装；固定 sglang v0.5.10、torch 2.8.0、torch_npu 2.8.0.post2、transformers 5.10.4 | `scripts/install_sglang_mcore_npu.sh:7-58` |
| `docker/ascend/` | 34 个 Dockerfile，加 `quay-description.md`、`supported_tags.md` 和 1 个补丁，共 37 个文件；全部安装 `requirements-npu.txt` | `docker/ascend/` |

Dockerfile 的命名规则是“CANN 版本 + 硬件代际（a2 / a3 / a5）+ 可选的 verl 版本”。树内共出现 8 个 CANN 版本（8.2.rc1 到 9.3.0）、7 个 vLLM 版本（v0.9.1 到 v0.34.0）、7 种 torch 版本，Python 3.11 的 16 个、3.12 的 18 个。

### 2.2 版本来源

| 来源 | 用途 | 证据 |
| --- | --- | --- |
| `swr.cn-south-1.myhuaweicloud.com/ascendhub/cann:*` | 基础镜像 | `Dockerfile.ascend_9.2.1_a2_v0.10.0:2` |
| PyPI | 常规包 | 同上 `:76` |
| `download.pytorch.org/whl/cpu` | x86_64 上的 torch CPU wheel | 同上 `:53-54` |
| `triton-ascend.osinfra.cn` | triton-ascend，34 个 Dockerfile 中 24 个使用 | 同上 `:38` |
| `repo.huaweicloud.com/ascend/repos/pypi/nightly` | nightly 源，9 个 Dockerfile 使用 | `Dockerfile.ascend_9.3.0_a2:57-59, 91-92` |
| github.com 源码 | vllm、vllm-ascend、Megatron-LM、Megatron-Bridge | `Dockerfile.ascend_9.2.1_a2_v0.10.0:22-30` |
| gitcode.com 源码 | MindSpeed、MegatronAdaptor、TransformerEngineNPU、MindSpeed-Ops、MindSpeed-Bridge | 同上 `:24-29` |
| GitHub release 压缩包 | sgl-kernel-npu | `scripts/install_sglang_mcore_npu.sh:21` |

34 个 Dockerfile 中有 26 个包含源码编译安装（`--no-build-isolation` 或 `COMPILE_CUSTOM_KERNELS=1`）。

### 2.3 未固定或会漂移的输入

- **nightly 源**：最新的 vLLM 镜像在解析 vllm-ascend 的 `requirements.txt` 和安装 `flash-linear-attention-npu` 时都使用 nightly 源，后者版本为 `26.11.0.dev20261126`（`Dockerfile.ascend_9.3.0_a2:57-59, 91-92`；`install_vllm_mcore_npu.sh:81-83`）。[已核实]
- **vllm-ascend 按发布分支克隆**：25 个 Dockerfile 和 vLLM 安装脚本都按 `releases/vX.Y.Z` 分支克隆，没有固定到提交（`install_vllm_mcore_npu.sh:29`）。[已核实]
- **按默认分支克隆**：TransformerEngineNPU、MindSpeed-Ops、MindSpeed-Bridge 在 8 个 Dockerfile 中没有指定分支或标签；Megatron-Bridge 在 2 个 Dockerfile 中如此。SGLang 安装脚本第 37-39 行同样没有指定。[已核实]
- **文档自述**：安装指南写明“MindSpeed-Bridge 使用仓库默认分支，当前未固定 tag 或 commit”（`docs/ascend_tutorial/zh/get_start/install_guidance.rst:262-263`）。[已核实]
- **每日重建**：`docker-build-ascend-a2/a3/a5.yml` 及 sglang 变体在推送到 main、每日定时（19:00 UTC）或手动触发时重建镜像（`docker-build-ascend-a3.yml:3-13`）。v0.10.0 的 release 镜像也在同一个定时流程里重建，没有按事件类型限制（`:134-139, 187-193`）。该镜像中仍有按分支克隆的 vllm-ascend 和未固定的 `requirements.txt`（`Dockerfile.ascend_9.2.1_a2_v0.10.0:23, 57-58`），所以同一个 release 标签的内容可能随重建而变化。[已核实重建行为；内容变化为推断]

### 2.4 CI 如何获得环境

- 所有 Ascend 工作流都使用自托管 A3 机器上的预构建容器镜像：标签 `latest-vllm-a3-ubuntu` 被引用 26 次（其中 24 次在 `base_image/ascend-ci` 命名空间，2 次在另一个命名空间），`latest-sglang-a3-ubuntu` 被引用 8 次，均来自华为云 SWR 镜像仓库。没有 A2 或 A5 镜像出现在任何工作流中。[已核实]
- 镜像之上只执行 `pip install --no-deps -e .`，再用零散的 pip 安装补包。[已核实]
- 各工作流补装的 transformers 版本互不相同：5.21.0（`e2e_ascend.yml:235`、`nightly_ascend.yml:413`）、5.19.0（`e2e_ppo_trainer_veomni_vllm_ascend.yml:89`）、5.16.1（`e2e_sft_llm_ascend.yml:91`、`nightly_ascend.yml:648`）。[已核实]
- VeOmni 在 NPU 工作流中固定到提交 3336c40（`e2e_ppo_trainer_veomni_vllm_ascend.yml:88`），GPU 锁文件固定的是 963ca2bf（`pyproject.toml:496`），两侧测试的不是同一个上游提交。[已核实]
- 多个 Ascend 工作流显式设置 `VERL_USE_UV: 0`（如 `e2e_v1_separate_async_ascend.yml:29`）。[已核实]

### 2.5 NPU 不走 uv 是上游有意为之

- 上游文档写明 Ascend NPU 和 AMD ROCm 不在 uv 工作流内，应使用专用镜像（`docs/start/install.rst:60-61`）。
- 仓库有一个专门的检查 `tests/special_sanity/check_uv_gpu_only.py`，要求所有 uv 命令只在 GPU 分支执行，并且 NPU 专用脚本不得调用 uv；理由是锁文件只解析 CUDA 后端，vllm-ascend、sglang-ascend、mindspeed 无法从中获得（`check_uv_gpu_only.py:15-37`）。
- `Dockerfile.uv.cu130:32-34` 和 `.github/workflows/README.md:130-132` 有同样的说明。

### 2.6 为什么没有把 NPU 依赖写进 requirements / pyproject

GPU 侧的依赖版本在仓库的 `uv.lock` 里，PR 改锁文件就能改变被测环境。NPU 侧的依赖版本大部分在镜像里。把版本搬进 `requirements-npu.txt` 或 `pyproject.toml` 不能直接达到同样的效果，有三层原因。

- **PR 作业不读取仓库里的依赖文件。** NPU 工作流直接使用预构建镜像（如 `e2e_ppo_trainer_megatron_sglang_ascend.yml:66-67` 的 `latest-sglang-a3-ubuntu`），容器里只执行 `pip install --no-deps --no-build-isolation -e .` 安装被测代码（`:103, 200`）；没有任何工作流安装 `requirements-npu.txt` 或执行两个安装脚本（见 4.3 节）。镜像只在 push 到 main、每日定时或手动触发时构建（`docker-build-ascend-sglang-a3.yml:4-13`），`docker/ascend/**` 的改动不触发 PR 检查。因此，现在改 `requirements-npu.txt` 不会改变 PR 作业的环境。
- **NPU 依赖的大部分内容无法用 pip requirements 描述。** 以 `docker/ascend/Dockerfile.ascend.sglang_9.1.0_a3` 为例：
  - 基础镜像 `cann:9.1.0-a3-ubuntu22.04-py3.12`（`:2`）按 CANN 版本和 A2/A3/A5 硬件代际区分，不在 pip 里。
  - SGLang 在 NPU 上从源码安装：`git clone --branch v1.0.0 sglang`（`:29`），把 `python/pyproject.toml` 换成 `python/pyproject_npu.toml`（`:50`），再 `pip install -e python torch-npu==2.10.0.post7`（`:53`）；还要用 `sed` 修改它 pyproject 里的 transformers 约束（`:52`）。
  - `sgl-kernel-npu` 是按 torch / Python / CANN / 硬件组合发布的预编译 zip（文件名含 `torch2.10.0-py312-cann9.1.0-a3`，`:66`），另有 `mfcli kernel install --soc-version A3`（`:55`）。
  - `requirements-npu.txt:23` 固定的 `triton-ascend==3.2.2` 装完后还要覆盖为 `3.6.0.post2`（`:112-113`）或 `3.6.0.post3`（`install_vllm_mcore_npu.sh:79`）；Megatron 系从 gitcode 按分支克隆源码编译，以 `--no-build-isolation --no-deps` 安装（`install_vllm_mcore_npu.sh:57-63`）。
  - vLLM 与 SGLang 两条路线的 torch（2.13.0 / 2.10.0）、transformers（5.19.0 / 5.12.1）、triton-ascend 版本不同，却共用一个 `requirements-npu.txt`（24 个包，多数不固定版本，见 3.1 节）。把某条路线的一个包写进共享文件会与另一条路线冲突（见 3.2 节）。
- **上游有意把 uv 锁文件限定为 GPU。** `docs/start/install.rst:60-61` 写明 Ascend NPU 和 AMD ROCm 不在 uv 工作流内，应使用专用镜像；`tests/special_sanity/check_uv_gpu_only.py:17-19` 的理由是 `uv.lock` 只解析 CUDA 后端，`vllm-ascend`、`sglang-ascend`、`mindspeed` 无法从锁文件获得；`pyproject.toml` 的 13 个 extras 没有 NPU，Ascend 工作流设置 `VERL_USE_UV: 0`（如 `e2e_v1_separate_async_ascend.yml:29`）。

**可以怎么改**

SGLang 1.0.0 的案例（`notes/deps-examples.md` 4.2 节，主报告 3.2 节）说明，问题不在“用镜像”本身，而在镜像版本和代码版本不在同一个 PR 里对齐：12-07 代码要求 1.0.0 时 PR 检查仍在旧镜像上运行，12-09 才升级镜像，12-13 和 12-15 才完成代码和测试脚本的适配。可行的方向：

1. 把每条路线的 Python 包精确版本从 Dockerfile 抽到仓库里的清单（如 `requirements-npu-sglang.txt`、`requirements-npu-vllm.txt` 或 manifest），Dockerfile 从清单安装；sgl-kernel-npu 的 tag、torch_npu 等版本也记录在清单里。
2. 让 PR 感知清单变化：清单和 `docker/ascend/**` 加入 PR 路径过滤；PR 上构建受影响镜像做冒烟测试，或在现有镜像上补装变化的包再跑对应测试；作业启动时校验镜像内实际版本与清单一致，不一致时直接报出版本差异，不等 `ImportError`。
3. 长期像 GPU 的 `verl-wheelhouse` 一样为 NPU 提供 wheel 索引，再引入 NPU 的锁文件。NPU 版本不能直接照搬 GPU（main 上 GPU vLLM 0.35.0，NPU 是 0.34.0，SGLang 1.0.0 在 NPU 上 12 月才适配），需要一份 GPU 到 NPU 的版本映射，锁的是映射后的 NPU 版本。

## 3. `requirements-npu.txt` 与 `requirements.txt` 逐项差异 [已核实]

GPU 文件 25 个包，NPU 文件 24 个包，共有 16 个，其中 13 个约束完全相同。

| 类别 | 包 | GPU 约束 | NPU 约束 | 原因及证据 |
| --- | --- | --- | --- | --- |
| 约束不同 | numpy | >=2.0.0 | <2.0.0 | PR #6900 的提交说明写道 triton-ascend 3.2.1 依赖 numpy 1.26.4（提交 80924b06）。该约束在 #6820 改成 >=2.0.0，6 天后被 #6900 改回 |
| 约束不同 | peft | 未固定 | >=0.15.2 | 未能核实 |
| 约束不同 | pyarrow | >=19.0.0 | >=15.0.0,<=24.0.0 | 未能核实 |
| 仅 GPU | transformers | >=5.5.3,!=5.6.0,<5.25 | 不在文件中 | NPU 按路线分别固定：vLLM 路线 5.19.0，SGLang 路线 5.10.4（`install_guidance.rst:141, 255`） |
| 仅 GPU | liger-kernel | ==0.8.6 | 不在文件中 | verl 为融合算子提供 `liger_kernel` 和 `torch_npu` 两种实现（`verl/workers/config/engine.py:393-395`）。[推断] NPU 侧用 torch_npu 原生算子替代；是否另有原因未能核实 |
| 仅 GPU | math_verify、latex2sympy2_extended | 未固定 | 不在文件中 | GPU 以 `math` extra 引入并在 CI 中使用；Ascend 工作流和 `tests/special_npu` 脚本中没有任何 math_verify 的引用 |
| 仅 GPU | fastapi、uvicorn、tensorboard、packaging、pre-commit | 未固定 | 不在文件中 | 未能核实；最新镜像以 `--no-deps` 安装 verl，这些包不会经 verl 的元数据带入 |
| 仅 NPU | triton-ascend | 不适用 | ==3.2.2 | 服务于 SGLang 路线。vLLM 路线安装完该文件后必须再补装 3.6.0.post3 或 post2（`install_vllm_mcore_npu.sh:19, 79`；`Dockerfile.ascend_9.3.0_a2:86-87`） |
| 仅 NPU | tilelang | 不适用 | ==0.1.15 | GPU 侧的覆盖固定是 0.1.16（`pyproject.toml:405`），两侧版本不一致 |
| 仅 NPU | bytecode | 不适用 | 未固定 | 由 #5740 加入，PR 标题为“补充 requirements-npu.txt 中缺失的依赖”（提交 7f54cd00） |
| 仅 NPU | av、mathruler、einops、qwen_vl_utils、hf_transfer | 不适用 | 见文件 | 未能核实 |

另一条历史记录：uv 集成 PR #7127（2026-08-17）曾把 NPU 文件中的 TransferQueue 改为指向 `Ascend/TransferQueue` 仓库 `main` 分支的 git 依赖，之后在 2026-11-20 重新固定为 0.1.12（提交 7bc80c00、8d96a406）。

## 4. 更新方式与频率

### 4.1 每月提交数（2025-12 到 2026-12）[已核实]

括号内为“改动提交数 / 其中含版本约束变更的提交数”，由正则判定。

| 月份 | GPU 声明文件 | GPU 含镜像 | NPU 声明文件 | NPU 含镜像 |
| --- | --- | --- | --- | --- |
| 2025-12 | 5 / 3 | 7 / 4 | 1 / 1 | 4 / 2 |
| 2026-01 | 3 / 2 | 4 / 3 | 1 / 1 | 3 / 3 |
| 2026-02 | 1 / 0 | 2 / 0 | 2 / 1 | 7 / 6 |
| 2026-03 | 3 / 2 | 5 / 4 | 1 / 0 | 4 / 2 |
| 2026-04 | 2 / 1 | 6 / 4 | 0 / 0 | 7 / 4 |
| 2026-05 | 1 / 1 | 9 / 6 | 4 / 4 | 9 / 7 |
| 2026-06 | 2 / 2 | 4 / 4 | 2 / 2 | 5 / 5 |
| 2026-07 | 4 / 2 | 4 / 3 | 3 / 3 | 6 / 6 |
| 2026-08 | 3 / 3 | 3 / 3 | 6 / 6 | 10 / 6 |
| 2026-09 | 8 / 8 | 8 / 8 | 3 / 3 | 8 / 7 |
| 2026-10 | 7 / 6 | 7 / 6 | 2 / 2 | 4 / 2 |
| 2026-11 | 7 / 7 | 7 / 7 | 5 / 4 | 8 / 7 |
| 2026-12（到 22 日） | 6 / 5 | 6 / 5 | 5 / 5 | 13 / 13 |
| 合计 | 52 / 42 | 72 / 57 | 35 / 32 | 88 / 70 |

文件分组：GPU 声明文件为 `pyproject.toml`、`uv.lock`、`requirements.txt`、`requirements-test.txt`、`setup.py`，加上镜像后含 `manage_envs.py` 和 4 个 GPU Dockerfile；NPU 声明文件为 `requirements-npu.txt` 和两个安装脚本，加上镜像后含 `docker/ascend/`。

参与提交的作者数：GPU 声明文件 20 人，NPU 声明文件 18 人。按提交邮箱域名统计，NPU 声明文件的 35 次提交中华为域名 13 次，GPU 声明文件的 52 次提交中字节域名 19 次。

更新频率两侧相当。NPU 含镜像的提交数更多，部分原因是 `docker/ascend/` 下有 34 个文件。

### 4.2 dependabot 的覆盖情况 [已核实]

- dependabot 共提交 159 个 PR，只有 1 个被合入（#646，2025-03-25），其余 158 个关闭未合入。
- dependabot 会扫描 `requirements-npu.txt`：#5048（triton-ascend）、#8979（tilelang）、#8241（av）都只修改了这个文件，全部关闭未合入。
- dependabot 不管理 `pyproject.toml` 的 extras、`uv.lock` 和 Dockerfile 中的版本，这些在两侧都靠人工提 PR。

### 4.3 依赖升级后由哪些 CI 验证

| 变更对象 | GPU 侧 | NPU 侧 |
| --- | --- | --- |
| 主依赖文件 | 18 个工作流的路径过滤包含 `uv.lock`，锁文件就是被测环境（`e2e_ppo_trainer_megatron_vllm.yml:52-56`） | `requirements-npu.txt` 会经 `scripts/ci/coverage/pr_paths.json` 触发 3 个 Ascend 工作流，但它们不安装这个文件 |
| 安装脚本 | 不适用 | 没有任何工作流引用 `install_vllm_mcore_npu.sh` 或 `install_sglang_mcore_npu.sh` |
| Dockerfile | GPU 镜像的构建流程不在本仓库的工作流中，未能核实 | `docker/ascend/**` 不触发任何 PR 工作流；镜像只在合入后或每日定时构建，此时只能验证“构建成功” |

因此 NPU 侧的一个依赖升级 PR，其代码是在旧的 `latest-*` 镜像上测试的；新依赖要等镜像重建后才被后续的 CI 使用。

## 5. 可安装性与可复现性

| 维度 | GPU | NPU |
| --- | --- | --- |
| 从源码安装的步骤 | 安装 uv 后直接 `uv run --frozen --extra ...`，没有安装步骤（`docs/start/install.rst:45-51`） | 宿主机先安装驱动和 CANN（11 条命令，`install_guidance.rst:176-191`），再建 conda 环境、使能 CANN、克隆仓库、执行安装脚本（`:214-228`）；脚本内部有 18 到 20 条 pip 安装和 8 到 9 次源码克隆 |
| 依赖来源数量 | 4 类：PyPI、pytorch 索引、wheelhouse、git | 至少 8 类，见 2.2 |
| 是否有锁文件 | 有，带哈希 | 无 |
| 源码编译 | uv 不编译原生包，重型包来自 wheelhouse（`docs/start/install.rst:64-68`） | 34 个 Dockerfile 中 26 个含源码编译 |
| 是否有 NPU extra | `pyproject.toml` 的 13 个 extras 中没有 NPU | 同左 |
| `pip install verl` 的结果 | 可用 | PyPI 上 0.10.0 的元数据共 139 条依赖声明，没有 npu 或 ascend 相关条目，也没有 torch_npu。[推断] 基础依赖不固定 torch，pip 会从默认源安装 CUDA 版本，NPU 支持需要按 Ascend 教程另行安装 |
| 路线数量 | 后端组合由 extras 表达，同一把锁 | vLLM 和 SGLang 两条路线的 torch、transformers、triton-ascend 版本互不相同，却共用同一个 `requirements-npu.txt`，并要求装在独立环境中（`install_guidance.rst:91, 164`） |

NPU 侧的几个具体问题：

- SGLang 安装脚本下载的 sgl-kernel-npu 预编译包只对应 Python 3.11、torch 2.8.0 和 CANN 8.5.0，A2 用户需要先改脚本里的下载地址（`install_guidance.rst:299-305, 321-322`）。[已核实]
- SGLang 路线的版本表写的是“Python >=3.12，推荐 3.12”，但安装命令用的是 Python 3.11（`install_guidance.rst:249` 对比 `:300, 316`）。[已核实]
- 安装指南的 SGLang 版本表写 sglang v0.5.10、torch 2.8.0（`install_guidance.rst:250-252`），而 CI 使用的 SGLang 镜像由 `Dockerfile.ascend.sglang_9.1.0_a3` 构建，用的是 sglang v1.0.0 和 torch 2.10.0（该文件第 29、47 行；`docker-build-ascend-sglang-a3.yml:80`）。[已核实]

### 配套 recipe 仓库

- `verl-ascend-recipe/install_verl.sh` 读取每个 recipe 的 `REQUIRED_VERL.txt`，把 verl 固定到提交或标签。仓库内共 18 个这样的文件：rolling 5 个、pinned_commit 7 个、pinned_tag 4 个、main 1 个、reproduction_commit 1 个。[已核实]
- 18 个文件中只有 2 个带 `IMAGE=` 字段。全仓库引用的镜像标签里，7 处带版本号，2 处是不带版本的 `latest-*`。[已核实]
- GPU 配套仓库 `verl-recipe` 使用同样的脚本，另外多一个 `--hardware-plugin` 选项（`verl-recipe/install_verl.sh:27-31`），Ascend 版本没有。[已核实]

## 6. main 分支当前版本对照（2026-12-22）

GPU 取自 `uv.lock` 对应的声明，NPU 取自最新镜像和安装脚本。v0.10.0 release 镜像的数值另列，供历史调研线参考。

| 组件 | GPU（main） | NPU（latest 镜像 / vLLM 安装脚本） | NPU（v0.10.0 镜像） |
| --- | --- | --- | --- |
| 基础软件 | CUDA 13.0 | CANN 9.3.0 | CANN 9.2.1 |
| Python | 3.12 | 3.12 | 3.12 |
| torch | 2.14.0 / 2.14.1 | 2.13.0 | 2.10.0 |
| torch_npu | 不适用 | 2.13.0.post1 | 2.10.0.post7 |
| transformers | 5.24.1 | 5.19.0 | 5.16.1 |
| vLLM | 0.35.0 | 0.34.0（vLLM-Ascend 0.34.0rc1） | 0.30.0 |
| SGLang | 1.0.0 | 镜像 1.0.0；安装脚本 0.5.10 | 不适用 |
| Megatron-LM | core_v0.19.2 | core_v0.18.2 | core_v0.18.2 |
| Megatron-Bridge | 0.6.2 | v0.5.0 | v0.5.0 |
| numpy | >=2.0.0 | <2.0.0 | <2.0.0 |

## 7. 差距清单（按影响程度排序）

| 编号 | 差距 | 影响 | 关键证据 |
| --- | --- | --- | --- |
| D1 | NPU 没有锁文件，依赖在构建或安装时现场解析 | 不同时间构建的结果可能不同，问题难以复现 | `requirements-npu.txt` 多数不固定版本；`install_vllm_mcore_npu.sh:32-35` |
| D2 | NPU 存在会漂移的输入 | 同一标签的镜像内容会变化 | nightly 源（`Dockerfile.ascend_9.3.0_a2:57-59, 91-92`）；按分支或默认分支克隆（见 2.3）；每日重建（`docker-build-ascend-a3.yml:13`） |
| D3 | NPU 的依赖变更不在提交它的 PR 中验证 | 问题只能在合入后发现 | 没有工作流安装 `requirements-npu.txt` 或执行安装脚本；Ascend CI 使用预构建镜像 |
| D4 | NPU 各入口的版本不一致 | 用户按文档操作得到的可能与 CI 测试的不同 | transformers 三种版本（见 2.4）；SGLang 版本表与镜像不一致（见第 5 节）；tilelang 0.1.15 对 0.1.16 |
| D5 | NPU 没有 wheelhouse，重型包每次都从源码编译 | 镜像构建时间长，对编译环境敏感 | 26 个 Dockerfile 含源码编译；wheelhouse 无 NPU 内容 |
| D6 | NPU 安装路径重，且两条路线共用一个依赖文件 | 上手成本高，容易装错版本 | 见第 5 节；`install_guidance.rst:164, 306-307` |
| D7 | NPU 依赖文件的完整性靠运行时报错发现 | 用户可能遇到缺包 | #5740（提交 7f54cd00） |
| D8 | `pyproject.toml` 没有 NPU extra，`pip install verl` 不提供 NPU 路径 | 无法通过标准打包渠道获得 NPU 环境 | PyPI 元数据；`check_uv_gpu_only.py:15-37` |
| D9 | CI 只覆盖 A3 的依赖组合 | A2 和 A5 镜像的依赖只在构建时验证 | 所有 Ascend 工作流容器镜像都是 a3 |

D8 在上游有明确的设计理由（见 2.5），是否应当改变属于方向性判断，不在本文件下结论。

## 8. 对等或 NPU 侧做得较好的地方

- 更新频率与 GPU 相当（见 4.1）。
- dependabot 在两侧都没有实际发挥作用，这一点对等。
- 每个 release 版本都有对应的 NPU Dockerfile，镜像标签中包含 verl、CANN、torch_npu 的版本（`docker/ascend/quay-description.md:34-49`）。
- 最新的 vLLM 安装脚本把 Megatron 系组件全部固定到了标签（`install_vllm_mcore_npu.sh:42-49`）；未固定的问题集中在 SGLang 路线和较早期的 Dockerfile。
- `Dockerfile.ascend_8.5.2_a2_qwen3-5` 和 `a3_qwen3-5` 把 vllm-ascend 和 verl 都固定到了提交哈希。
- 配套 recipe 仓库通过 `REQUIRED_VERL.txt` 为每个 recipe 固定 verl 提交，做法与 GPU 配套仓库一致。

## 9. 未能核实的事项

- CI 使用的 SWR 镜像与 `quay.io/ascend/verl` 之间如何同步：镜像构建工作流只推送到 quay.io，仓库内看不到同步步骤。
- GPU 镜像 `verlai/verl:uv.cu130.dev5` 由谁、在何处构建：本仓库没有对应的构建工作流。
- 第 3 节中标为“未能核实”的几项差异的原因。
- 在 NPU 机器上执行 `pip install verl` 的实际结果没有实测。
- `verl-ascend-recipe` 中 MiniMax-M3 示例提到 VeOmni 自身提供 `npu` 和 `npu_aarch64` 两个 uv extra（`small_for_large/examples/MiniMax-M3/README.md:191-192`），没有到 VeOmni 仓库核实。

## 附：使用的脚本

均位于 `scripts/deps/`，以 `python3 -I` 运行，仓库路径通过参数传入。

- `extract_pins.py`：提取 `docker/ascend/` 各 Dockerfile 的基础镜像、克隆引用和固定版本。
- `commit_stats.py`：统计 GPU 与 NPU 依赖文件每月的提交数。

GitHub API 调用共 25 次（搜索接口 18 次，其中 5 次因网络中断失败后重试；普通接口 7 次），未使用 GraphQL。
