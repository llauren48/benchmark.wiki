## 1. 验证概述

需求SR20261016244923：AISBench通过Harbor支持AutomationBench v1.0.6。验证范围包括功能测试及官方deepseek-flash六领域各1题真实API冒烟。模型版本映射为V4.1-1017，映射依据为需求方确认，非服务端快照证明。测试结果按类别汇总，重叠用例不累计计数。

关联材料：[FR #627](https://github.com/AISBench/benchmark/issues/627)；[Harbor PR #3](https://github.com/AISBench/harbor/pull/3)；[AISBench PR #639](https://github.com/AISBench/benchmark/pull/639)。

功能验证覆盖数据转换、官方scaffold与工具执行、Docker生命周期、状态冻结与官方评分、结果归一化及AISBench通用展示，结果详见第3节。官方直接路径六题真实API冒烟严格成功5/6，平均部分得分95.83%，财务任务得分0.75。三次600题测试的严格成功率均值为59.8889%；该数值缺少同条件官方基线支撑，不能作为全量精度对齐结论。

## 2. 数据、版本与环境

正式公开集共600题：sales、marketing、operations、support、finance、hr六领域各100题。三次任务集合一致且无重复；simple仅用于功能验证，不计入正式分数。任务集合SHA256：dff588fd32b8e1c4869a1b5369d0243485e40a405aa0afc227faf2624c999996。

| 对象 | 已验证配置／来源 |
| --- | --- |
| 官方源码 | AutomationBench 1.0.6；commit 4a8e1061254004d9dac807054eed33fad7d1ff14 |
| 功能验证Harbor运行代码 | 9ff8d202e81c537f0fbd3b8322977f90f6cf496f（生产运行代码）；测试与文档来源分别列示 |
| Harbor测试来源 | 132项单元：af439b6c；114组Docker差分：2a55cebd；BaseAgent透传及相关fixture回归：82771622；读写阶段矩阵及fixture回归：ad03dd91；真实缺失依赖故障：8b157a04；官方CLI参数预检查：7f521172；重跑策略与留存验证：ee6acd93；源码哈希见证据包 |
| AISBench执行候选 | b778d49eaa3f9c8d0d5dfedce4818f30460667df |
| 服务器与容器 | 179.166.1.2；Linux ARM64；Docker 29.9.0、Compose 5.6.0；任务使用DockerEnvironment |
| 直接路径／worker | Python分别为3.13.18／3.13.13，均为aarch64；OpenAI 2.53.0、verifiers 0.2.1、automation-bench 1.0.6、适配包0.1.0 |
| 调度客户端 | 独立完整环境，OpenAI 2.24.0；默认适配包不要求automationbench或verifiers |
| 测试时钟 | time-machine 3.6.0单独注入测试容器，worker的模型与业务运行依赖保持原镜像配置 |

功能复验镜像ID：sha256:4460cd662e6665d1bfce36e94cd176e2b9cd28417752275bb376fa71ae6a9ae8。全量实模记录使用的镜像ID为sha256:79ed00f2b210206a8899a16453ac0ace14d01f081be267c02f6f8d4fcf886264，两类结果按各自产物身份复核。

安装、镜像准备及测试命令统一见[TESTING.md](https://github.com/llauren48/harbor/blob/c4e32982/adapters/automationbench/TESTING.md)；来源清单、依赖清单、源码哈希及复现产物随通过证据包提供。验证平台为ARM64 Linux；结果适用范围不包含x86_64、Windows任务容器或NPU/GPU双矩阵。

## 3. 测试结果汇总

| 测试类别 | 通过结果 | 通过内容与证据目录 |
| --- | --- | --- |
| Harbor单元与HTTP专项 | 132项基础单元通过；另6项重跑策略专项通过，均0失败／错误／跳过 | 数据适配、源码与输入契约保护、私有评分输入隔离、完整性、评分与HTTP恢复；unit/。重跑选择与原始证据留存行为（合成记录），见retry-policy/ |
| Docker故障与生命周期 | 9项故障／资源场景、2项增强生命周期及24项读写阶段矩阵通过 | 故障／资源场景见docker-lifecycle/；真实BaseAgent/CLI透传见agent-wire/；读／写×调用前／执行中／完成后×取消／超时×缓冲／流式exec共24项通过，见call-phases/；与既有生命周期范围部分重叠 |
| 官方直接路径／CLI与Docker差分 | 2项集成测试通过，内含114组比较及114份ATIF校验；1项官方CLI预检查通过 | 脚本client与原生HTTP各57组；docker-differential/。官方原生CLI单题固定响应预检查，官方评分1，见official-cli/ |
| TC-013跨仓库接入 | 6项通过 | 单／多任务、进程中断恢复、完成标记／哈希及离线展示矩阵；tc013/ |
| AISBench既有回归 | 66项通过 | 任务调度、恢复与通用结果展示；aisbench-regression/ |
| 结果契约补充证据 | 86项通过；16项契约子集通过 | 与既有回归及契约用例重叠，不累加；独立来源版本见aisbench-contract/provenance.json |
| 安装与依赖核验 | 镜像构建、依赖检查、固定任务运行及2项真实缺失依赖测试通过 | 完整客户端115个已安装包兼容；固定任务3001／3002发布分数0.5；installation/。openai／verifiers实际缺失时拒绝运行和评分，恢复原包后评分均为1.0，版本不变；dependency-faults/ |
| 改动文件质量检查 | Ruff check、format check、指定解释器ty通过 | 相关单元、HTTP fixture、Docker差分、BaseAgent、读写阶段、依赖故障、官方CLI及重跑策略测试文件；quality/、call-phase-quality/、dependency-quality/、official-cli-quality/、retry-policy-quality/ |
| 真实API冒烟（官方直接路径） | 六领域6题正常完成；严格5/6，部分均值95.83%，0基础设施错误 | 100轮配置、max thinking；每题多轮工具及推理内容，财务题0.75保留不重跑；real-six-task-smoke/ |

表内数量属于各自执行范围，不相加为总用例数。原生HTTP恢复与非法SSE专项已包含在132项单元中；86项与16项属于有来源哈希的补充通过记录，不构成完整候选版本的验证结论。共享fixture默认行为的11项回归属于132项单元的相关子集；2项BaseAgent增强验证覆盖既有生命周期场景；读写阶段矩阵的11项fixture回归也属于单元子集，均不累计用例总数。

### 3.1 请求、工具、状态与评分差分

每种传输模式包含36组正常／预算场景、9组工具错误场景、9组跨应用读写／失败恢复／保护约束场景，以及3组100轮／max thinking配置场景；覆盖api、limited_zapier、zapier三种工具集。官方直接进程与Harbor Docker进程的完整请求历史、工具定义、逐步工具返回、世界状态哈希、初始／最终世界、严格／部分评分及停止条件全部一致。

原生HTTP实际请求验证：max_completion_tokens=65536、reasoning_effort=max、thinking.type=enabled；工具调用后assistant的reasoning_content完整回传。100轮配置场景在两次模型响应后正常结束，验证配置透传；预算耗尽场景覆盖1／2／5轮。所有响应来自本地fixture，不涉及付费模型API。真实BaseAgent/CLI路径也通过上述推理参数检查，并验证凭证别名、模型名前缀和显示指令隔离；鉴权证据仅保存测试令牌匹配布尔值。官方automationbench.scripts.eval入口的单题预检查结果：--max-steps=100、--reasoning-effort=max及--extra-body实际产生65536预算、thinking enabled和完整推理历史，两个固定响应后官方评分为1。该检查覆盖固定响应条件下的CLI配置透传，不构成600题官方直接基线。官方CLI默认补跑机制具有原导出覆盖行为，逐次尝试的证据完整性需独立核验。

### 3.2 异常恢复、冻结与清理

工具调用前／后分别验证worker SIGKILL、container kill和SIGTERM；另验证OOM、断网和0.5 CPU成功基线。24项读写阶段矩阵在实际官方Gmail读取／Salesforce写入的调用前、函数体内、完成后分别触发外层取消和超时，同时覆盖缓冲及流式exec。全部确认精确进程组已退出、清理后所有产物哈希稳定、无完成标记且独立评分拒绝发布奖励。写调用完成后场景先确认电话字段已经更新；其余阶段与官方初始化后的完整世界状态一致。429、断连及读取超时恢复均只执行业务工具一次；意外SSE完整／缺少结束标记响应均按预期拒绝，不产生可评分完成产物。超时与重试注入参数仅作用于测试fixture，生产设置未修改。官方chat路径为非流式，非法SSE拒绝测试不代表已支持模型流式恢复。另6项合成记录测试验证：两条路径均不重跑正常结束的0分；官方按未执行工具调用及剩余预算判中止，就地修复会替换原导出并删除临时重跑文件，备份选项只保留初始导出。Harbor只重试异常结果，重试前删除旧Trial目录；max_retries=0则保留异常和原目录。三次全量测试的原始重试记录不完整，重试根因及逐次尝试的完整性未获验证。

### 3.3 AISBench接入与结果消费

通过真实调度验证单任务、多任务与中断恢复；已完成结果文件SHA256在恢复后保持一致。Harbor发布归一化分数及状态，AISBench通用表格与CSV保留原始值，完成标记和哈希校验生效，不将blocked展示为通过。固定单题分数1.0、双题分数0.5为功能验证结果。

### 3.4 安装与离线构建

默认适配包用于调度与reporting，官方数据／模型栈通过runtime extra安装；外部锁定依赖版本、来源和制品哈希保持一致。使用哈希校验wheelhouse、禁用构建网络的镜像构建通过，worker依赖检查通过。Dockerfile增加wheelhouse COPY及离线包索引配置；完整客户端实际运行固定任务并发布结果。另在禁用网络的真实容器中分别移除openai和verifiers：启动导入与运行均明确报缺失模块，既不发布完成标记，也不产生奖励。恢复原依赖后两项固定任务评分均为1.0，记录的依赖版本保持一致，无安装器或替代版本回退。2项测试通过，原始预期错误日志、版本记录及恢复评分见dependency-faults/；这些错误日志属于通过的故障测试证据。

## 4. 用例与通过证据映射

| 验收用例 | 已有通过证据 | 对应结果 |
| --- | --- | --- |
| TC-001 | 600题导出、领域与simple分离、非法输入、真实Git源码保护及损坏契约拒绝模型调用 | 单元与数据完整性记录 |
| TC-002 | 三工具集的联系人更新、跨应用读写、工具错误后恢复、保护约束及逐步世界状态一致 | 114组Docker差分；覆盖已列固定序列，不扩大为所有业务场景 |
| TC-003 | 请求历史、采样／推理字段、预算及停止条件一致 | 脚本、原生HTTP及官方CLI固定响应范围通过 |
| TC-004 | 并发世界／产物隔离、新Trial从初始世界开始；正常0分不重跑、异常重试及旧目录留存行为有验证 | 隔离／初始世界子项通过 |
| TC-005 | 读／写调用前、执行中、完成后的外层取消／超时，缓冲及流式exec；进程组退出、状态稳定、无有效完成及奖励 | 24项真实Agent／CLI读写阶段矩阵通过 |
| TC-006 | 损坏快照拒绝，真实终止场景不发布不可信评分 | 单元及Docker专项通过 |
| TC-007 | OOM、网络、CPU限制、429／断连／读取超时恢复；实际缺失openai／verifiers时阻塞，恢复原包后重现评分1.0且版本不变 | Docker及HTTP专项、2项真实依赖故障测试通过 |
| TC-008 | BaseAgent import_path、setup／run；100轮配置、推理参数、凭证别名、模型名前缀透传、显示指令隔离及取消清理 | 单元、2项真实Agent/CLI透传与生命周期、调度验证通过 |
| TC-009 | 非法rubric／分数／身份检查；三工具集私有断言金丝雀不进入HTTP请求，改变评分目标只影响评分 | 官方评分、完整性及私有输入隔离单元通过 |
| TC-010 | 完整分母、2题3次人工样例聚合、缺失／重复／混合配置检查 | 聚合单元通过 |
| TC-011 | 零分、差异阈值边界及基线证据条件 | 验收逻辑单元通过 |
| TC-012 | schema、原子完成标记、哈希校验及离线复算 | 归一化单元通过 |
| TC-013 | 真实单／多任务、中断恢复、通用展示与离线状态矩阵 | 6项跨仓库测试通过 |

本表记录已通过的子项与证据范围；TC-014／TC-015及完整需求验收条件见第5节。

## 5. 模型测试结果与验收结论

三次全量采用同一600题集合；实测请求model ID为deepseek-flash，版本映射依据为需求方确认的V4.1-1017。配置为api工具集、max_turns=100、max_tokens=65536、reasoning_effort=max、thinking enabled、并发24、timeout multiplier=1.5、max_retries=2。完整逐题结果保留分母，不取最好一次，不采用Pass@3。

| 运行 | 有效任务 | 严格通过数 | 严格成功率 |
| --- | --- | --- | --- |
| r1 | 600 | 360 | 60.0000% |
| r2 | 600 | 356 | 59.3333% |
| r3 | 600 | 362 | 60.3333% |
| 合计／均值 | 1800 | 1078 | 59.8889% |

均值1078/1800=0.5988888889；与设计参考0.605相差0.0061111111，即0.6111个百分点，满足数值差异条件。逐题复算及同集合、六领域数量校验见accuracy/。

官方直接CLI路径的六题真实API冒烟结果：6/6题正常结束，退出码0，无错误、空响应、拒绝中止或aborted记录；严格成功5/6（83.33%），平均部分得分95.83%。finance.capex_approval得分0.75，其余5题得分1.0。六题均具有至少两轮业务工具调用及推理内容，原始结果完整留存，无外层重跑。验证结论适用于所测官方API、工具执行及评分链路；Harbor真实API路径和全量精度对齐不在该冒烟结论的覆盖范围内。验收限制包括全量测试原始重试记录缺失、自动重跑证据留存不完整及整仓CI验证不完整。

## 6. 通过证据与截图

通过证据统一保存在下方passing-evidence-verified.zip：包含原始通过日志、JUnit、退出码、逐场景冻结产物与评分、环境／来源身份、源码及成员SHA256清单。INDEX.json记录各证据范围与重叠关系；包内15份JUnit均为0失败、0错误、0跳过；执行范围及重叠关系以INDEX.json为准。

证据包SHA256：3079ecd376f1236b880f835b18b31fed721097e7bdd89535ba49400f7b7180f1。

截图为服务器通过日志／JUnit在本机渲染的阅读辅助，所示用例属于结果汇总或对应子集，不另计数；独立复核以证据包原始日志、JUnit和源文件哈希为准。

[passing-evidence-verified.zip](https://raw.githubusercontent.com/wiki/llauren48/benchmark/assets/automationbench/passing-evidence-verified.zip)

![契约/发布/错误处理UT：28 passed（服务器日志渲染截图）](https://raw.githubusercontent.com/wiki/llauren48/benchmark/assets/automationbench/new-ut.png)

契约/发布/错误处理UT：28 passed（服务器日志渲染截图）

![官方运行时隔离/重试/非法评分UT：4 passed（服务器日志渲染截图）](https://raw.githubusercontent.com/wiki/llauren48/benchmark/assets/automationbench/official-ut.png)

官方运行时隔离/重试/非法评分UT：4 passed（服务器日志渲染截图）

![故障与HTTP恢复13项通过（服务器JUnit按测试项整理）](https://raw.githubusercontent.com/wiki/llauren48/benchmark/assets/automationbench/fault-http.png)

故障与HTTP恢复13项通过（服务器JUnit按测试项整理）

![缓冲／流式exec生命周期2项通过（服务器原始日志渲染）](https://raw.githubusercontent.com/wiki/llauren48/benchmark/assets/automationbench/docker-lifecycle.png)

缓冲／流式exec生命周期2项通过（服务器原始日志渲染）

![TC-013 服务器执行证据](https://raw.githubusercontent.com/wiki/llauren48/benchmark/assets/automationbench/tc013.png)

TC-013 服务器执行证据

## 7. 测试复现方法（适用于B030发版后）

### 7.1 适用版本、范围与结果口径

适用产品版本为 **AISBench/benchmark B030**。截至报告编制日期，B030尚未发布；报告实测版本为第2节所列提交，B030验证状态为未执行。复现时，`B030_REF`取正式发布tag，版本标识、commit、安装清单、镜像ID与测试结果构成独立证据集。

复现范围为功能测试和六领域各一题真实API冒烟，不包含600题官方基线及三次Harbor全量。固定响应测试覆盖适配与调度，六题真实API冒烟覆盖官方API、工具执行及评分链路。模型为官方 `deepseek-flash`，V4.1-1017版本映射依据为需求方确认；服务端别名变化会影响结果可比性。

| 组件 | 本报告已有结果的版本依据 | B030后复验要求 |
| --- | --- | --- |
| AISBench | b778d49eaa3f9c8d0d5dfedce4818f30460667df | 正式B030 tag及对应commit；实测候选版本独立标识 |
| Harbor及适配测试源码 | 239cd70e5b0da589d9c9fd86b047a6a93e63fd3d；生产代码依据见第2节 | 以下固定提交用于复验本报告，若改用B030指定Harbor提交，须记录并重新检查接口 |
| 官方AutomationBench | 1.0.6，4a8e1061254004d9dac807054eed33fad7d1ff14 | 保持干净、固定提交，不修改官方任务或rubric |
| Python／系统 | 原直接路径3.13.18、worker 3.13.13；Linux ARM64 | Python3.13、Linux、可用Docker daemon；记录实际补丁版本与架构 |
| 模型运行栈 | 独立adapter uv.lock；OpenAI2.53.0、verifiers0.2.1 | 使用锁文件，不把调度端与官方运行栈装进同一个环境 |

### 7.2 主机准备和源码部署

部署平台为 **Linux，命令解释器为Bash**。环境依赖包括Git、Python3.13、uv、Docker Engine和Compose插件，执行账号须具备Docker daemon访问权限。模型使用远程API，本地GPU/NPU不属于必需资源。网络依赖包括源码与软件包下载服务，以及任务运行所需的模型API服务。

```bash
set -euo pipefail
umask 077
export AB_ROOT="$HOME/automationbench-b030"
export HARBOR_ROOT="$AB_ROOT/harbor"
export BENCH_ROOT="$AB_ROOT/benchmark"
export AUTOMATIONBENCH_SOURCE="$AB_ROOT/AutomationBench"
export AB_EVIDENCE="$AB_ROOT/evidence-$(date -u +%Y%m%dT%H%M%SZ)"
# 发版后填写正式tag；不要把“B030”当成已经存在的Git tag。
export B030_REF='替换为正式B030发布tag'
mkdir -p "$AB_EVIDENCE"
git --version
uv --version
python3.13 --version
docker info > "$AB_EVIDENCE/docker-info.txt"
docker compose version > "$AB_EVIDENCE/compose-version.txt"

git clone https://github.com/AISBench/benchmark.git "$BENCH_ROOT"
git -C "$BENCH_ROOT" checkout --detach "$B030_REF"
git clone https://github.com/AISBench/harbor.git "$HARBOR_ROOT"
git -C "$HARBOR_ROOT" checkout --detach 239cd70e5b0da589d9c9fd86b047a6a93e63fd3d
git clone https://github.com/zapier/AutomationBench.git "$AUTOMATIONBENCH_SOURCE"
git -C "$AUTOMATIONBENCH_SOURCE" checkout --detach 4a8e1061254004d9dac807054eed33fad7d1ff14
for repo in "$BENCH_ROOT" "$HARBOR_ROOT" "$AUTOMATIONBENCH_SOURCE"; do
  printf '\n%s\n' "$repo"
  git -C "$repo" rev-parse HEAD
  git -C "$repo" status --porcelain
done > "$AB_EVIDENCE/source-identity.txt"
uname -a > "$AB_EVIDENCE/host.txt"
uv --version > "$AB_EVIDENCE/uv-version.txt"
```

部署前置条件：源码版本与本地修改状态可追溯，任务与证据目录独立，官方源码无本地修改。B030功能依赖包括 `HarborRunner`、`HarborAgentTask`、归一化publisher接入及 `--mode agent`；任一依赖缺失时，该路径的部署验收结果为不通过。

### 7.3 建立独立运行时与B030调度环境

```bash
cd "$HARBOR_ROOT"
uv sync --project adapters/automationbench --extra runtime --locked
export AB_PY="$HARBOR_ROOT/adapters/automationbench/.venv/bin/python"
# 先检查完整官方运行栈，再为测试注册Harbor源码。
uv pip check --python "$AB_PY" > "$AB_EVIDENCE/runtime-pip-check.txt"
# 测试环境不认证完整Harbor调度依赖；调度端独立安装并检查。
uv pip install --python "$AB_PY" --no-deps -e "$HARBOR_ROOT"
uv pip freeze --python "$AB_PY" > "$AB_EVIDENCE/runtime-packages.txt"
"$AB_PY" -c 'import sys,openai,verifiers,automationbench; print(sys.version); print(openai.__version__); print(automationbench.__file__)' \
  > "$AB_EVIDENCE/runtime-identity.txt"

# 调度端按B030正式安装说明安装其本体及agent依赖，使用独立虚拟环境。
uv venv --python 3.13 "$AB_ROOT/scheduler-venv"
export SCHED_PY="$AB_ROOT/scheduler-venv/bin/python"
uv pip install --python "$SCHED_PY" -e "$BENCH_ROOT"
# 以B030实际发布的requirements/agent.txt为准；保留安装日志。
uv pip install --python "$SCHED_PY" -r "$BENCH_ROOT/requirements/agent.txt"
# 固定本报告Harbor适配源码，避免agent依赖中浮动main改变复验身份。
uv pip install --python "$SCHED_PY" -e "$HARBOR_ROOT"
uv pip install --python "$SCHED_PY" "$HARBOR_ROOT/adapters/automationbench" pytest
uv pip check --python "$SCHED_PY" > "$AB_EVIDENCE/scheduler-pip-check.txt"
uv pip freeze --python "$SCHED_PY" > "$AB_EVIDENCE/scheduler-packages.txt"
"$SCHED_PY" -c 'import harbor,automationbench_adapter; from ais_bench.benchmark.runners.harbor_runner import HarborRunner; from ais_bench.benchmark.tasks.custom_tasks.harbor_agent_task import HarborAgentTask; print(harbor.__file__)' \
  > "$AB_EVIDENCE/scheduler-import.txt"
```

B030依赖以正式发布说明为准，依赖差异须有记录。经 `mmengine.device` 导入torch的环境需具备平台兼容的正式CPU wheel及来源记录。部署通过条件为真实依赖安装完成且检查通过，mock导入、缺包或锁定版本不兼容均不满足该条件。安装日志属于部署证据。

### 7.4 生成数据和构建Docker镜像

```bash
cd "$HARBOR_ROOT"
export AB_DATA="$AB_ROOT/data/public"
"$AB_PY" -m automationbench_adapter generate \
  --source "$AUTOMATIONBENCH_SOURCE" --output-dir "$AB_DATA" \
  --domains sales marketing operations support finance hr \
  --toolset api --max-turns 100
export AUTOMATIONBENCH_TEST_IMAGE=$(
  "$AB_PY" -c 'import json,os; print(json.load(open(os.environ["AB_DATA"]+"/manifest.json"))["runtime_image"])'
)
# 失败保留build.log及退出码；不要继续使用未确认成功的新镜像。
set +e
docker build -t "$AUTOMATIONBENCH_TEST_IMAGE" "$AB_DATA/_runtime" \
  > "$AB_EVIDENCE/build.log" 2>&1
build_rc=$?
set -e
printf '%s\n' "$build_rc" > "$AB_EVIDENCE/build.exit"
test "$build_rc" -eq 0
docker image inspect "$AUTOMATIONBENCH_TEST_IMAGE" > "$AB_EVIDENCE/image.json"
cp "$AB_DATA/manifest.json" "$AB_EVIDENCE/manifest.json"
```

生成600题任务只准备本地数据，不调用真实模型，也不等于发起600题测试。执行前应核验manifest含600个唯一正式任务、六领域各100题。不得把 `_runtime` 当任务。受限网络可在同架构联网主机构建并通过 `docker save/load` 转移，另记镜像ID；这不等于验证离线构建。pytest临时目录须独立；调度端在容器里挂宿主机Docker socket时，证据目录在宿主机与容器中须保持相同绝对路径。

### 7.5 直接执行仓库UT脚本

UT入口为 AISBench/benchmark 仓库脚本 [`tests/run_tests.py`](https://github.com/llauren48/benchmark/blob/849afb6/tests/run_tests.py)。参数说明见 [`tests/HARBOR_UT.md`](https://github.com/llauren48/benchmark/blob/849afb6/tests/HARBOR_UT.md)。脚本版本依据为PR #639提交849afb6，`--specific-tests`仅选择指定文件。B030复现环境须包含该行为及对应回归测试；B030实测状态为未执行。

完成7.2—7.4节部署后，在B030仓库根目录执行：

```bash
cd "$BENCH_ROOT"
uv pip install --python "$SCHED_PY" pytest pytest-cov
mkdir -p "$AB_EVIDENCE/aisbench-ut"
# 定向用例保留覆盖率报告，不应用全仓80%的覆盖率门槛。
set +e
PYTEST_ADDOPTS="--cov-fail-under=0 --junitxml=$AB_EVIDENCE/aisbench-ut/junit.xml" \
"$SCHED_PY" tests/run_tests.py tests/UT \
  --specific-tests \
  tests/UT/tasks/custom_tasks/test_harbor_agent_task.py \
  tests/UT/tasks/custom_tasks/test_harbor_task.py \
  tests/UT/summarizers/test_harbor.py \
  tests/UT/runners/test_harbor_runner.py \
  tests/UT/runners/test_harbor_monitor.py \
  tests/UT/test_run_tests.py \
  --output "$AB_EVIDENCE/aisbench-ut/reports" -v \
  > "$AB_EVIDENCE/aisbench-ut/runner.log" 2>&1
ut_rc=$?
set -e
printf '%s\n' "$ut_rc" > "$AB_EVIDENCE/aisbench-ut/exit-code.txt"
test "$ut_rc" -eq 0
```

核验 `exit-code.txt` 为0，`junit.xml` 为0失败、0错误且无意外跳过。保存 `runner.log` 和 `reports/` 下的测试汇总、HTML／XML／JSON覆盖率报告。五个Harbor相关UT文件的实测结果为142项通过，启动器选择行为回归测试为2项通过。两组结果来自独立执行记录，均属于开发候选版本验证。

定向复验参数 `--cov-fail-under=0` 仅作用于局部测试；仓库默认覆盖率门槛为80%。定向测试结果不构成整仓覆盖率通过结论。UT脚本覆盖模拟与本地fixture场景，Docker集成及真实模型API不属于其执行范围。Harbor官方运行时、Docker差分、故障、读写阶段矩阵及TC-013的复现方法见 [`adapters/automationbench/TESTING.md`](https://github.com/llauren48/harbor/blob/239cd70e/adapters/automationbench/TESTING.md)；六题真实API冒烟方法见第7.6节。

### 7.6 六题真实API冒烟

执行入口为**官方直接CLI**，测试集合为六领域各1题。该路径调用真实模型API，独立于UT脚本，费用按服务端计费规则计算。密钥通过环境变量注入，配置、命令参数及日志不包含密钥，执行环境禁用 `set -x`。

```bash
# 在交互终端读取；命令历史仅保留变量名，不保存密钥字面值。
read -rsp 'Official API key: ' OPENAI_API_KEY; printf '\n'
export OPENAI_API_KEY
```

保存为 `$AB_ROOT/run-real-smoke.sh`：

```bash
#!/usr/bin/env bash
set -euo pipefail
umask 077
: "${AB_PY:?}" "${AUTOMATIONBENCH_SOURCE:?}" "${AB_EVIDENCE:?}" "${OPENAI_API_KEY:?}"
export PYTHONPATH="$AUTOMATIONBENCH_SOURCE"
OUT="$AB_EVIDENCE/real-six-task-smoke"
# 禁止覆盖旧结果或意外再次付费；另一次运行需新证据目录。
mkdir "$OUT"
set +e
"$AB_PY" -m automationbench.scripts.eval \
  --model deepseek-flash --base-url https://api.deepseek.com/v1 \
  --api-key-var OPENAI_API_KEY --api chat_completions --toolset api \
  --max-steps 100 --reasoning-effort max \
  --extra-body '{"thinking":{"type":"enabled"},"max_completion_tokens":65536}' \
  --domains sales,marketing,operations,support,finance,hr \
  --max-concurrent 24 --no-ensure-complete \
  --tasks sales.contract_renewal_coordinator,marketing.content_localization,operations.fire_suppression_testing,support.zoho_desk_customer_journey,finance.capex_approval,hr.salary_band_audit \
  --export-json "$OUT/official-smoke.json" > "$OUT/smoke.log" 2>&1
rc=$?
set -e
printf '%s\n' "$rc" > "$OUT/exit-code.txt"
exit "$rc"
```

执行命令为 `bash "$AB_ROOT/run-real-smoke.sh"`；密钥清理命令为 `unset OPENAI_API_KEY`。`--no-ensure-complete`禁用官方外层补跑，SDK内部HTTP重试不属于该参数的控制范围。最大步数100为预算上限。正常结束任务的部分得分及0分均计入完整结果集，评分不触发外层重跑。

### 7.7 复算六题结果与验收

```bash
"$AB_PY" - <<'PY'
import json, os
from pathlib import Path
out = Path(os.environ['AB_EVIDENCE']) / 'real-six-task-smoke'
d = json.loads((out / 'official-smoke.json').read_text())
expected = {
    'sales.contract_renewal_coordinator', 'marketing.content_localization',
    'operations.fire_suppression_testing', 'support.zoho_desk_customer_journey',
    'finance.capex_approval', 'hr.salary_band_audit',
}
tasks = d['tasks']
if len(tasks) != 6 or {t['name'] for t in tasks} != expected:
    raise RuntimeError('Missing, duplicate or unexpected tasks')
rows = []
for t in tasks:
    assistants = [m for m in t.get('messages', []) if m.get('role') == 'assistant']
    rows.append(dict(name=t['name'], score=t['score'], passed=t.get('passed'),
                     steps=t.get('steps'), errors=t.get('errors'),
                     empty_responses=t.get('empty_responses'),
                     tool_call_turns=sum(bool(m.get('tool_calls')) for m in assistants),
                     reasoning_turns=sum(bool(m.get('reasoning_content')) for m in assistants)))
report = dict(tasks=rows, strict_passes=sum(bool(t.get('passed')) for t in tasks),
              mean_partial=sum(float(t['score']) for t in tasks)/6,
              official_summary=d['summary'], meta=d['meta'])
(out / 'recalculation.json').write_text(json.dumps(report, ensure_ascii=False, indent=2))
print(json.dumps(report, ensure_ascii=False, indent=2))
PY
```

人工同时检查 `exit-code.txt=0`、六题原始记录、summary中的错误／空响应／拒绝及aborted状态，并核对每题业务工具调用与推理内容均至少两轮。不能只凭退出码判断业务全部通过。

| 任务 | 本报告原始部分得分 | 严格通过 |
| --- | --- | --- |
| marketing.content_localization | 1.0 | 是 |
| sales.contract_renewal_coordinator | 1.0 | 是 |
| operations.fire_suppression_testing | 1.0 | 是 |
| support.zoho_desk_customer_journey | 1.0 | 是 |
| finance.capex_approval | 0.75 | 否 |
| hr.salary_band_audit | 1.0 | 是 |

实测结果为6题正常结束、严格成功率5/6=83.33%、部分得分均值5.75/6=95.83%，无基础设施错误。真实模型具有非确定性，复现结果的可比性取决于模型别名、服务版本及请求参数的一致性；得分与报告数值完全相同不作为执行成功的必要条件。推理token计数不完整且token统计存在不一致，费用统计无有效结论。

### 7.8 证据要求与结论适用范围

证据集包括B030正式tag/commit、Harbor与官方源码commit和dirty状态、安装清单、锁文件SHA256、Docker构建日志、镜像ID、执行脚本、退出码、JUnit及冻结产物。真实API冒烟证据包括全部六题原始JSON、日志及复算文件，覆盖严格成功与部分得分任务。归档制品包含原始记录、文件SHA256清单及压缩包，不含密钥、鉴权头或敏感环境转储。

证据按测试类别归档，重叠批次不累计计数，不同版本的结果独立标识。三次600题测试结果的适用范围受原始重试记录缺失、逐次尝试留存不完整及整仓CI验证不完整限制。六题官方直接API冒烟结论适用于所选任务及执行链路，不构成600题同条件基线、B030版本实测、Harbor真实API全量验证或精度对齐结论。
