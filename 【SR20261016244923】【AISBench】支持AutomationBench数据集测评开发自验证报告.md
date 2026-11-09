## 1. 验证概述

需求SR20261016244923：AISBench通过Harbor支持AutomationBench v1.0.6。本轮按用户最新要求仅执行官方deepseek-flash（V4.1-1017）六领域各1题真实冒烟，不追加600题基线或三次Harbor全量；版本对应关系依据用户确认。测试记录按类别合并，不累计重叠批次。

关联材料：[FR #627](https://github.com/AISBench/benchmark/issues/627)；[Harbor PR #3](https://github.com/AISBench/harbor/pull/3)；[AISBench PR #639](https://github.com/AISBench/benchmark/pull/639)。

验证覆盖数据转换、官方scaffold与工具执行、Docker生命周期、状态冻结与官方评分、归一化结果及AISBench通用展示，相关功能证据按类别合并。本轮六项官方直接路径真实冒烟已完成，严格成功5/6，平均部分得分95.83%；财务任务0.75的原始结果完整保留。历史三次全量均值59.8889%仅作历史数值记录，不据此声明同条件精度对齐；全量验收不属于本轮执行范围。

## 2. 数据、版本与环境

正式公开集共600题：sales、marketing、operations、support、finance、hr六领域各100题。三次任务集合一致且无重复；simple仅用于功能验证，不计入正式分数。任务集合SHA256：dff588fd32b8e1c4869a1b5369d0243485e40a405aa0afc227faf2624c999996。

| 对象 | 已验证配置／来源 |
| --- | --- |
| 官方源码 | AutomationBench 1.0.6；commit 4a8e1061254004d9dac807054eed33fad7d1ff14 |
| 功能验证Harbor运行代码 | 9ff8d202e81c537f0fbd3b8322977f90f6cf496f；后续更新为测试及文档 |
| Harbor测试来源 | 132项单元：af439b6c；114组Docker差分：2a55cebd；BaseAgent透传及相关fixture回归：82771622；读写阶段矩阵及fixture回归：ad03dd91；真实缺失依赖故障：8b157a04；官方CLI参数预检查：7f521172；重跑策略与留存验证：ee6acd93；源码哈希见证据包 |
| AISBench执行候选 | b778d49eaa3f9c8d0d5dfedce4818f30460667df |
| 服务器与容器 | 179.166.1.2；Linux ARM64；Docker 29.9.0、Compose 5.6.0；任务使用DockerEnvironment |
| 直接路径／worker | Python分别为3.13.18／3.13.13，均为aarch64；OpenAI 2.53.0、verifiers 0.2.1、automation-bench 1.0.6、适配包0.1.0 |
| 调度客户端 | 独立完整环境，OpenAI 2.24.0；默认适配包不要求automationbench或verifiers |
| 测试时钟 | time-machine 3.6.0单独注入测试容器，worker的模型与业务运行依赖保持原镜像配置 |

功能复验镜像ID：sha256:4460cd662e6665d1bfce36e94cd176e2b9cd28417752275bb376fa71ae6a9ae8。全量实模记录使用的镜像ID为sha256:79ed00f2b210206a8899a16453ac0ace14d01f081be267c02f6f8d4fcf886264，两类结果按各自产物身份复核。

安装、镜像准备及测试命令统一见[TESTING.md](https://github.com/llauren48/harbor/blob/c4e32982/adapters/automationbench/TESTING.md)；来源清单、依赖清单、源码哈希及复现产物随通过证据包提供。当前验证环境为ARM64 Linux，未扩展为x86_64、Windows任务容器或NPU/GPU双矩阵。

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
| 本轮真实API冒烟（官方直接路径） | 六领域6题正常完成；严格5/6，部分均值95.83%，0基础设施错误 | 100轮配置、max thinking；每题多轮工具及推理内容，财务题0.75保留不重跑；real-six-task-smoke/ |

表内数量属于各自执行范围，不相加为总用例数。原生HTTP恢复与非法SSE专项已包含在132项单元中；86项与16项属于有来源哈希的补充通过记录，不用于认证整个当前候选。共享fixture默认行为的11项回归属于132项单元的相关子集；2项BaseAgent增强验证覆盖既有生命周期场景；读写阶段矩阵的11项fixture回归也属于单元子集，均不累计用例总数。

### 3.1 请求、工具、状态与评分差分

每种传输模式包含36组正常／预算场景、9组工具错误场景、9组跨应用读写／失败恢复／保护约束场景，以及3组100轮／max thinking配置场景；覆盖api、limited_zapier、zapier三种工具集。官方直接进程与Harbor Docker进程的完整请求历史、工具定义、逐步工具返回、世界状态哈希、初始／最终世界、严格／部分评分及停止条件全部一致。

原生HTTP实际请求验证：max_completion_tokens=65536、reasoning_effort=max、thinking.type=enabled；工具调用后assistant的reasoning_content完整回传。100轮配置场景在两次模型响应后正常结束，验证配置透传；预算耗尽场景覆盖1／2／5轮。所有响应来自本地fixture，无新增付费模型调用。真实BaseAgent/CLI路径也通过上述推理参数检查，并验证凭证别名、模型名前缀和显示指令隔离；鉴权证据仅保存测试令牌匹配布尔值。另通过官方automationbench.scripts.eval实际入口的单题预检查：--max-steps=100、--reasoning-effort=max及--extra-body实际产生65536预算、thinking enabled和完整推理历史，两个固定响应后官方评分为1。该检查不调用付费模型，不代表600题官方直接基线；CLI默认自动完成重跑须另行明确策略并保留每次尝试。

### 3.2 异常恢复、冻结与清理

工具调用前／后分别验证worker SIGKILL、container kill和SIGTERM；另验证OOM、断网和0.5 CPU成功基线。24项读写阶段矩阵在实际官方Gmail读取／Salesforce写入的调用前、函数体内、完成后分别触发外层取消和超时，同时覆盖缓冲及流式exec。全部确认精确进程组已退出、清理后所有产物哈希稳定、无完成标记且独立评分拒绝发布奖励。写调用完成后场景先确认电话字段已经更新；其余阶段与官方初始化后的完整世界状态一致。429、断连及读取超时恢复均只执行业务工具一次；意外SSE完整／缺少结束标记响应均按预期拒绝，不产生可评分完成产物。超时与重试注入参数仅作用于测试fixture，生产设置未修改。当前官方chat路径为非流式，非法SSE拒绝测试不代表已支持模型流式恢复。另6项合成记录测试验证：两条路径均不重跑正常结束的0分；官方按未执行工具调用及剩余预算判中止，就地修复会替换原导出并删除临时重跑文件，备份选项只保留初始导出。Harbor只重试异常结果，重试前删除旧Trial目录；max_retries=0则保留异常和原目录。该验证不解释历史三次重试根因，逐尝试留存仍需明确。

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

## 5. 历史全量记录与本轮冒烟结论

三次全量采用同一600题集合；实测请求model ID为deepseek-flash，按用户确认对应V4.1-1017。配置为api工具集、max_turns=100、max_tokens=65536、reasoning_effort=max、thinking enabled、并发24、timeout multiplier=1.5、max_retries=2。完整逐题结果保留分母，不取最好一次，不采用Pass@3。

| 运行 | 有效任务 | 严格通过数 | 严格成功率 |
| --- | --- | --- | --- |
| r1 | 600 | 360 | 60.0000% |
| r2 | 600 | 356 | 59.3333% |
| r3 | 600 | 362 | 60.3333% |
| 合计／均值 | 1800 | 1078 | 59.8889% |

均值1078/1800=0.5988888889；与设计参考0.605相差0.0061111111，即0.6111个百分点，满足数值差异条件。逐题复算及同集合、六领域数量校验见accuracy/。

本轮官方直接路径真实冒烟已完成：6/6题正常结束，退出码0，无错误、空响应、拒绝中止或aborted记录；严格成功5/6（83.33%），平均部分得分95.83%。finance.capex_approval得分0.75，其余5题1.0，全部原始结果保留且未重跑。各题均有至少两轮业务工具调用及推理内容。此结果仅证明所测官方API／工具／评分链路，不代表新Harbor真实API运行或全量精度对齐。历史重试原件缺失、自动重跑留存及整仓CI仍为已披露限制，不作为用户已取消的新全量执行要求。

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

## 7. B030 发版后的部署与测试结果复现

### 7.1 适用版本、范围与结果口径

本流程面向 **AISBench/benchmark B030 发版后**使用。B030 当前尚未发布，本文不预设其 tag、安装包名称或版本号；发布后将下文 `B030_REF` 替换为正式发布 tag，并保存其 commit。现有报告结果来自第2节记录的测试候选，**不表示已经在 B030 上执行过**。B030 环境的新日志、版本清单、镜像 ID 和结果应单独归档。

默认只复验功能和六领域各一题冒烟，不执行600题官方基线或三次Harbor全量。固定响应测试用于复验适配与调度，真实六题用于复验官方 API／工具／评分链路，两者分别报告。模型为官方 `deepseek-flash`，对应 V4.1-1017 的关系依据用户确认；服务端若更新别名，历史分数不保证复现。

| 组件 | 本报告已有结果的版本依据 | B030后复验要求 |
| --- | --- | --- |
| AISBench | b778d49eaa3f9c8d0d5dfedce4818f30460667df | 使用正式B030 tag并记录commit，不将旧候选标成B030 |
| Harbor及适配测试源码 | 239cd70e5b0da589d9c9fd86b047a6a93e63fd3d；生产代码依据见第2节 | 以下固定提交用于复验本报告，若改用B030指定Harbor提交，须记录并重新检查接口 |
| 官方AutomationBench | 1.0.6，4a8e1061254004d9dac807054eed33fad7d1ff14 | 保持干净、固定提交，不修改官方任务或rubric |
| Python／系统 | 原直接路径3.13.18、worker 3.13.13；Linux ARM64 | Python3.13、Linux、可用Docker daemon；记录实际补丁版本与架构 |
| 模型运行栈 | 独立adapter uv.lock；OpenAI2.53.0、verifiers0.2.1 | 使用锁文件，不把调度端与官方运行栈装进同一个环境 |

### 7.2 主机准备和源码部署

以下为 **Linux Bash** 命令，以普通用户能执行 `docker info` 为前提。先由运维准备 Git、Python3.13、uv、Docker Engine和Compose插件；Docker客户端须能连接daemon。模型通过远程API访问，本流程不要求本机部署模型或GPU/NPU。源码和pip/Git依赖下载阶段需要联网；Docker任务执行还需要能访问模型服务。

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

若目录已存在，先检查其版本及本地修改，再复用；不要覆盖已有任务和证据。官方源码必须无本地修改。B030若未包含 `HarborRunner`、`HarborAgentTask`、归一化publisher接入或 `--mode agent`，应记录功能缺失并停止该路径，不用安装旧AISBench候选来冒充B030。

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

B030最终依赖文件若调整，安装步骤按正式发布说明更新并记录差异。若该版本会经 `mmengine.device` 导入torch，需安装与平台兼容的正式CPU wheel并记录来源；不得通过mock导入或忽略缺包认证部署成功。安装失败应保留日志，不能随意修改锁文件或换版本掩盖不兼容。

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

### 7.5 发起无需真实API的功能复验


AISBench/benchmark 已有通用 UT 入口 `tests/run_tests.py`，优先直接使用。PR #639 修正了 `--specific-tests` 仍连带收集整个目录的问题，并补充选择行为回归测试和 `tests/HARBOR_UT.md`。无需另加 `harbor_ut.sh`。B030发版后需确认包含该修正；尚未发布的B030不能视为已实测。

在B030仓库根目录、依赖完整的调度环境运行：

```bash
cd "$BENCH_ROOT"
# 若调度环境尚未安装覆盖率依赖，先安装pytest和pytest-cov。
uv pip install --python "$SCHED_PY" pytest pytest-cov
mkdir -p "$AB_EVIDENCE/aisbench-ut"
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
```

定向测试显式使用 `--cov-fail-under=0`，仅关闭该次局部执行的覆盖率门槛；仓库默认80%门槛保持不变，不声明整仓覆盖率通过。保存真实退出码与JUnit。开发候选五个Harbor UT文件实测142项通过；启动器选择行为另有2项回归测试。完整部署、Docker差分与端到端复验继续使用下面Harbor侧流程，它们不属于这142项UT。


将以下内容保存为 `$AB_ROOT/run-functional.sh`，然后执行 `bash "$AB_ROOT/run-functional.sh"`。需沿用前述已导出的环境变量；新终端先重新设置这些路径。

```bash
#!/usr/bin/env bash
set -euo pipefail
cd "${HARBOR_ROOT:?}"
: "${AB_PY:?}" "${AB_EVIDENCE:?}" "${AUTOMATIONBENCH_SOURCE:?}" "${AUTOMATIONBENCH_TEST_IMAGE:?}"
export PYTHONPATH="$HARBOR_ROOT${PYTHONPATH:+:$PYTHONPATH}"
run_case() {
  local name="$1"; shift
  mkdir -p "$AB_EVIDENCE/$name"
  set +e
  "$AB_PY" -m pytest "$@" -v --tb=short \
    --basetemp="$AB_EVIDENCE/$name/tmp" \
    --junitxml="$AB_EVIDENCE/$name/junit.xml" \
    > "$AB_EVIDENCE/$name/pytest.log" 2>&1
  local rc=$?
  set -e
  printf '%s\n' "$rc" > "$AB_EVIDENCE/$name/exit-code.txt"
  test "$rc" -eq 0
}
run_case unit \
  tests/unit/test_automationbench_adapter.py \
  tests/unit/test_automationbench_source.py \
  tests/unit/test_automationbench_official.py \
  tests/unit/test_automationbench_acceptance.py \
  tests/unit/test_automationbench_acceptance_official.py \
  tests/unit/test_automationbench_http_recovery.py \
  tests/unit/test_automationbench_official_cli.py \
  tests/unit/test_automationbench_retry_policy.py
run_case docker tests/integration/test_automationbench_docker.py \
  tests/integration/test_automationbench_faults.py
run_case differential tests/integration/test_automationbench_differential.py
run_case call-phases tests/integration/test_automationbench_call_phases.py
# B030真实调度与通用结果消费：使用独立、依赖完整的调度解释器。
export TC013_SCHEDULER_PYTHON="${SCHED_PY:?}"
export TC013_WORK_ROOT="$AB_EVIDENCE/tc013-work"
export PYTHONPATH="$HARBOR_ROOT:$BENCH_ROOT${PYTHONPATH:+:$PYTHONPATH}"
run_case tc013 tests/integration/test_aisbench_result_contract.py
```

上述固定响应或本地HTTP fixture测试不使用真实API密钥。Docker故障测试会在专用容器内制造OOM、断网、进程终止、缺失依赖；使用隔离测试主机。JUnit必须为0失败、0错误；缺少前置条件导致skip不能记为通过。当前源码按模块合并运行的数量可能不同于原15份历史JUnit，不把重叠批次相加，也不硬凑历史用例数。TC-013应保留B030调度日志、完成标记、结果哈希、恢复结果及表格／CSV。

### 7.6 发起与本轮一致的六题真实API冒烟

这一节复现的是**官方直接CLI路径**，不是新Harbor真实API测试。会产生真实API调用与费用，按需人工发起，功能复验脚本不会自动运行本节。以环境变量注入密钥，不把密钥写入配置、命令参数或日志；禁用 `set -x`。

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

执行 `bash "$AB_ROOT/run-real-smoke.sh"`，结束后 `unset OPENAI_API_KEY`。不设置额外重跑循环，`--no-ensure-complete`禁用官方外层补跑；不因此声称SDK内部HTTP重试为零。最大步数100是预算上限，不要求每题走满100步。正常结束的部分得分或0分原样保存，不为追求通过重跑。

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

原记录为6题正常结束、严格5/6=83.33%、部分均值5.75/6=95.83%、无基础设施错误。真实模型具有非确定性，新的分数应如实记录，不用断言强制等于旧分数；若别名或响应参数有变化，应记录差异。没有完整推理token计数时不推算费用，本报告不使用不一致的token统计作计费证明。

### 7.8 B030结果归档与历史全量边界

保存B030正式tag/commit、Harbor与官方源码commit和dirty状态、实际安装清单、锁文件SHA256、Docker构建日志与镜像ID、执行脚本、退出码、JUnit及pytest临时目录内的冻结产物。真实冒烟保存全部六题原始JSON、日志与复算文件，不能只留下5个严格成功任务。发布证据前检查无密钥、鉴权头或敏感环境转储；保留原始记录，另外生成文件SHA256清单和压缩包。

归档时按测试类别合并，不增加时间线，不累计重叠批次。B030新结果与本报告历史证据分开标识。第5节三次600题结果仅作历史记录，本流程不会重跑；历史重试原件缺失、逐尝试留存限制和整仓CI限制继续披露。六题官方直接冒烟不能替代600题同条件基线，也不能写成B030上新执行了Harbor真实API全量或完成精度对齐。
