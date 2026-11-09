# 【SR20261016244923】【AISBench】支持AutomationBench数据集测评开发自验证报告

来源：[飞书自测报告](https://dcnd7geix8xq.feishu.cn/wiki/KmtHwfR5Ei6kHakE9OscPa9OnXb)。本页同步正文、五张截图及合并证据包，按测试类别组织。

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
