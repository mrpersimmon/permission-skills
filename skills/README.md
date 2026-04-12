# 使用说明

## 一、推荐使用顺序

### 场景 A：你现在还没有真实日志

优先只调用 `real-biz-test-orchestrator`，让它自动接力到后续子 skill；只有需要你去真实环境跑任务并回传日志时才暂停。逻辑顺序如下：

1. `real-biz-test-orchestrator`
2. `real-biz-test-generator`（前置用例设计模式：先构建项目内可达调用闭包，递归深度追踪所有直接和间接依赖子函数，补齐 `dependency_analysis/<method_name>_dependencies.md` 子函数遍历覆盖台账、`method_analysis/<method_name>_input_entities.md` 关键字段影响台账、`scenarios/<method_name>_branch_coverage_check.md` 枚举维度覆盖表，再输出跨函数场景树/SFMEA/错误码表/测试用例矩阵/真实环境用例执行清单，不直接编造最终 UT）
3. `external-api-trace-planner`（基于场景树和测试用例矩阵，反推每条用例路径需要采集的真实外部接口日志和实体快照日志）
4. 用户按测试用例矩阵逐条去真实环境执行，并回传 `用例ID -> task_id -> [API_TRACE] 日志区间` 映射和日志内容
5. `real-sample-to-fixture`
6. `real-biz-test-generator`（测试生成模式：基于“场景树 + 测试用例矩阵 + fixture + patch_target”生成最终测试代码）
7. `test-asset-recorder`

如果你在第 1 步就提供了 `资产目录`，则每个业务子 skill 阶段产出后，`real-biz-test-orchestrator` 应先自动接力到 `test-asset-recorder` 做增量落盘，更新 `资产目录/context/asset_manifest.json` 和 `资产目录/context/latest_handoff.md`，然后下一个业务子 skill 再从这两个 context 文件和 manifest 指向的资产文件继续执行。

### 场景 B：你已经有真实日志

优先只调用 `real-biz-test-orchestrator`。如果你虽然已经有日志，但还没有完整的跨函数场景树和测试用例矩阵，也应该先补“代码分析 -> 场景树 -> 用例矩阵”，再把日志回挂到用例上。手动拆开时建议按下面顺序：

1. `real-biz-test-orchestrator`
2. `real-biz-test-generator`（先补场景树和测试用例矩阵）
3. `real-sample-to-fixture`
4. `real-biz-test-generator`（再生成最终测试代码）
5. `test-asset-recorder`

### 场景 C：你只想先做日志补点

直接使用：

1. `external-api-trace-planner`

### 场景 D：你只想把已有产物落盘

直接使用：

1. `test-asset-recorder`

### 场景 E：你已经有 `asset_root`，想基于已落盘资产继续执行

优先仍然调用 `real-biz-test-orchestrator`，但在输入里带上 `资产目录`，让它先回读 `资产目录/context/asset_manifest.json` 和 `资产目录/context/latest_handoff.md`，再判断下一步该继续哪个子 skill。

---

## 二、每个 SKILL 的定位

### `real-biz-test-orchestrator`

用来总控流程，判断当前在哪个阶段、下一步该做什么；如果下一步输入已经足够，应该直接打开对应子 skill 继续执行，而不是只让用户手动切换。流程顺序必须是“先完整分析入口函数及所有项目内依赖业务代码，并补齐子函数遍历覆盖台账、关键字段影响台账、枚举维度覆盖表 -> 输出跨函数场景树 -> 基于场景树导出测试用例矩阵 -> 再按用例反推外部接口补日志 -> 用户按用例执行真实环境 -> 从日志固化 fixture -> 生成真实 UT”。如果提供了 `asset_root`，每个子阶段完成后要先转 `test-asset-recorder` 增量落盘，再从 `context/asset_manifest.json` 和 `context/latest_handoff.md` 继续下一阶段。

### `external-api-trace-planner`

用来基于“场景树 + 测试用例矩阵 + 代码调用链 + 子函数遍历覆盖台账 + 关键字段影响台账 + 枚举维度覆盖表”找方法入口关键实体、关键状态变更点、真正发起 HTTP/RPC/SDK 请求的外部调用点，并设计 `[API_TRACE] + task_id` 日志补点；其中像 `backup_prepare(task: Task)` 这种入参核心实体，必须补 `task` 的入口快照和关键字段变更前后快照。外部接口日志必须尽量加在真实出站调用函数/adapter 里，不要只包主函数调用内部 helper 的前后，且严格禁止改业务逻辑。输出时要额外给出“用例ID -> 需要采集的日志事件 -> task_id 回传要求”的对齐表，并明确“主函数 -> 项目内 wrapper/helper/service/adapter -> 真实出站调用”的内部调用链映射，以及“关键字段/枚举值 -> 分支/日志事件”的映射。如果传了 `asset_root`，先回读 context 和场景/用例资产；若和本轮输入冲突，先列冲突点并暂停确认。

### `real-sample-to-fixture`

用来把真实环境日志里的方法入口实体快照、真实外部接口请求响应、DB/Redis 状态，保留原始业务字段并仅归一化动态值后变成 fixture 和样本资产。
如果已有场景树或测试用例矩阵，每份 fixture 还要绑定 `场景树路径 / 叶子节点 / 用例ID / task_id / patch_target`，并检查哪些用例还没有采到真实日志。如果传了 `asset_root`，先从 context 和旧 fixture/映射文件回读默认上下文；若与本轮日志映射或归一化规则冲突，先暂停确认。

### `real-biz-test-generator`

支持两种模式。

前置用例设计模式：在还没有真实日志/fixture 时，先构建项目内可达调用闭包，递归深度追踪入口函数及其所有直接和间接依赖子函数，输出 `dependency_analysis/<method_name>_dependencies.md` 子函数遍历覆盖台账、`method_analysis/<method_name>_input_entities.md` 关键字段影响台账、`scenarios/<method_name>_branch_coverage_check.md` 枚举维度覆盖表，以及“带结束圆圈、覆盖内部子函数调用分支”的跨函数场景树、SFMEA、错误码/异常输出表、由场景树根到结束节点导出的测试用例矩阵、真实环境用例执行清单，不直接拍脑袋生成最终 UT。

测试生成模式：在已有“场景树 + 测试用例矩阵 + fixture + patch_target”后，再生成最终真实业务测试代码；强约束 DB 走 `DbBaseTestCase`，Redis 走 `fakeredis`，并且必须断言入参核心实体的状态迁移和关键字段变化。若传了 `asset_root`，先回读 `context/asset_manifest.json`、`context/latest_handoff.md` 和 manifest 指向的场景/fixture/风险文件，再执行；若和本轮输入冲突，先列冲突并暂停确认。

### `test-asset-recorder`

用来把前面所有分析、场景树、SFMEA、错误码映射、样本、测试用例矩阵、测试代码沉淀到用户指定目录，并维护 `context/asset_manifest.json` 和 `context/latest_handoff.md`，供 orchestrator 和其他子 skill 后续固定回读。

---

## 三、典型输入模板

### 模板填写规则

下面所有模板都按这 3 条规则使用：

- `目标函数` 只写一次完整 Python 函数路径，例如 `app.services.backup.backup.backup_prepare`。
- `资产目录` 只在首行声明一次；后文统一引用“上述资产目录”，不要重复替换多处路径占位符。
- `参考测试` 是可选覆盖项；如果不填，skill 应先按 `目标函数` 自动搜索候选测试文件/测试类，只有找不到或多候选歧义时才暂停让你确认。

额外约定：方法签名、核心入参实体名称/类型/字段语义、`method_name`、默认资产文件名，都应由 skill 优先根据 `目标函数` 源码和资产目录自动解析；只要是项目内可达子函数，都必须继续深度追踪到叶子或合法停止边界，复杂度不是停止理由；同时必须先补齐“关键字段影响台账”和“枚举维度覆盖表”，只有源码解析失败、动态派发无法静态确认、或多候选歧义时，才向用户补充提问。

### 1. 调总控 SKILL

你可以这样描述：

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选；不填则请按目标函数自动搜索候选测试文件/测试类

请基于上述目标函数规划真实业务测试建设流程。
如果上述资产目录下已有 `context/asset_manifest.json` 和 `context/latest_handoff.md`，请先回读它们和 manifest 指向的资产文件，再判断当前阶段。
如果参考测试为空，请基于目标函数模块路径和函数名自动搜索候选测试文件/测试类；如果多候选或无候选，再暂停让我确认。
数据库优先使用 `DbBaseTestCase`，Redis 使用项目现有 `fakeredis`。
请优先从目标函数源码自动解析方法签名、核心入参实体及其关键字段语义；对被该方法主导修改的核心实体，方法入口快照和关键字段变更前后快照都要纳入 `[API_TRACE]`。
请对这个复杂关键方法先输出子函数遍历覆盖台账、关键字段影响台账、枚举维度覆盖表和场景树。场景树必须区分实体、检验条件、动作、结束圆圈；`backup_prepare` 调用的所有项目内直接和间接子函数/私有方法/service/helper 都要继续展开成子树，不要只画入口函数一层；重点展开异常分支，并补 SFMEA 和错误码/异常输出表；然后基于“根节点到结束圆圈”的路径生成测试用例矩阵。
关键字段影响台账请落到 `method_analysis/<method_name>_input_entities.md`，逐字段记录 `required_basis`、`field_source`、`read_sites`、`validate_sites`、`write_sites`、`affected_branch_nodes`、`affected_scenario_paths`、`affected_test_case_ids`。
枚举维度覆盖表请落到 `scenarios/<method_name>_branch_coverage_check.md`，系统性扫描 Enum、choices、状态常量、字符串/整数状态码、以及条件分支中的枚举型字面量，并逐值记录分支映射和默认分支。
子函数遍历覆盖台账请落到 `dependency_analysis/<method_name>_dependencies.md`，逐条记录 `caller`、`callee`、`file:line`、`depth`、`是否已读源码`、`是否已并入场景树`、`leaf_type`、`stop_reason`、`对应场景树节点/路径`。
只允许 3 类停止边界：源码缺失、第三方/框架内部、动态派发无法静态确认；复杂度高、层级深、函数长都不是停止理由。
场景树不能跳过任何 `if/elif/else`、隐式 else 默认分支、guard return、`match/case`、`try/except/finally`；每个 action 执行后都必须明确成功后去哪、失败/异常后去哪，如果你认为某个 action 不会失败，必须写明依据。
请在没有真实日志前，先基于完整代码调用链输出测试用例矩阵和真实环境用例执行清单，再基于这些用例反推外部接口日志补点；我会按用例逐条去真实环境执行，并回传 `用例ID -> task_id -> 日志` 映射。
每个业务子 skill 阶段产出后，请先自动调用 `test-asset-recorder` 把结果增量沉淀到上述资产目录，更新 `context/asset_manifest.json` 和 `context/latest_handoff.md`，再继续下一阶段。
如果本轮输入和上述资产目录旧资产冲突，请先列出冲突点和受影响文件，暂停让我手动确认，不要静默覆盖。
请自动接力执行后续子 skill；只有必须等我去真实环境跑任务并回传日志时才暂停。
```

### 2. 调日志补点 SKILL

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选；不填则请按目标函数自动搜索候选测试文件/测试类

请基于上述目标函数的场景树、测试用例矩阵、子函数遍历覆盖台账、关键字段影响台账和枚举维度覆盖表设计日志补点方案。
请先回读上述资产目录的 `context/asset_manifest.json` 和 `context/latest_handoff.md`，再读取 manifest 指向的场景树、用例矩阵、子函数遍历覆盖台账、关键字段影响台账、枚举维度覆盖表和方法分析资产。
扫描每条用例路径上的关键外部接口，设计 `[API_TRACE] + task_id` 的特殊日志补点方案。
请优先从目标函数源码自动解析方法签名和核心入参实体；对该核心入参实体补 `input_entity_snapshot`、关键状态变更前后的 `entity_before_change` / `entity_after_change`，以及外部调用前后的日志。
注意：外部接口日志必须加在真正调用 HTTP/RPC/SDK client 的函数或 adapter 中，不要只加在 `backup_prepare` 调内部 helper 的前后；如果当前只看到 helper 调用，请继续向下追到真实出站调用位置。
如果子函数遍历覆盖台账里仍有项目内调用链段未展开且无合法停止边界，请先阻塞并回退到前置分析，不要直接输出最终补点方案。
如果关键字段影响台账仍有必填字段未映射到分支或日志事件，或枚举维度覆盖表仍有枚举值/默认分支未映射到场景路径，也请先阻塞并回退到前置分析。
日志字段保留原始请求/响应/实体值，不需要脱敏。
请额外输出“用例ID -> 场景树路径 -> 必须采集的日志事件 -> 回传时要提供的 task_id/日志时间范围”。
如本轮输入与上述资产目录旧场景树/旧用例矩阵/旧补点方案冲突，请先列冲突点并暂停确认，不要静默覆盖；本 skill 不直接写文件，只输出建议交给 `test-asset-recorder` 增量落盘的摘要。
注意：只允许增加日志，不允许修改任何业务逻辑。
```

### 3. 调样本提取 SKILL

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare

下面是我从真实环境中按 `[API_TRACE] + task_id` 提取的日志。
请先回读上述资产目录的 `context/asset_manifest.json` 和 `context/latest_handoff.md`，再读取 manifest 指向的测试用例矩阵、日志补点方案、旧 fixture 和样本映射文件。
其中包含方法入口核心实体快照、关键字段变更前后快照、外部接口请求响应、异常和 DB/Redis 状态；请优先从目标函数源码和日志里的 `input_entity_snapshot` 自动识别核心入参实体。
我还会同时提供 `用例ID -> task_id -> 日志时间范围` 映射，请按用例逐条归档 fixture，并检查哪些用例还缺真实样本。
请帮我提取核心入参实体初始态/终态、真实请求、响应、异常、DB/Redis 状态样本，保留原始业务字段，仅归一化时间戳/UUID/随机值这类动态字段，并设计 fixture。
如本轮 `用例ID -> task_id` 映射或归一化规则和上述资产目录旧资产冲突，请先列冲突点并暂停确认；本 skill 不直接写文件，只输出建议交给 `test-asset-recorder` 增量落盘的摘要。
```

### 4. 调测试生成 SKILL

#### 4.1 前置用例设计模式

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选；不填则请按目标函数自动搜索候选测试文件/测试类

请基于上述目标函数的入口函数源码和所有项目内依赖业务函数源码做前置用例设计。
请先回读上述资产目录的 `context/asset_manifest.json` 和 `context/latest_handoff.md`，再读取 manifest 指向的旧方法分析、旧关键字段影响台账、旧子函数遍历覆盖台账、旧枚举维度覆盖表、旧场景树、旧用例矩阵和旧风险文件作为默认上下文。
如果参考测试为空，请先按目标函数自动搜索候选测试文件/测试类并提炼风格；如果多候选或无候选，再暂停让我确认。
方法签名、核心入参实体名称/类型/字段语义请优先从目标函数源码自动解析，不要默认让我手填。
先构建项目内可达调用闭包，递归分析所有直接和间接子函数，并输出 `dependency_analysis/<method_name>_dependencies.md` 子函数遍历覆盖台账、`method_analysis/<method_name>_input_entities.md` 关键字段影响台账、`scenarios/<method_name>_branch_coverage_check.md` 枚举维度覆盖表、跨函数场景树、SFMEA、错误码/异常输出表、测试用例矩阵和真实环境用例执行清单。
场景树必须区分实体、检验条件、动作、结束圆圈；所有项目内子函数/私有方法/service/helper/adapter 都要继续展开，不能只覆盖入口函数一层。
场景树必须穷举任何 `if/elif/else` 和隐式 else 默认分支；每个 action 后面都要接成功/失败去向，如果某个动作无失败分支，必须在节点/边说明表里说明不可失败或统一上抛依据。
只允许 3 类停止边界：源码缺失、第三方/框架内部、动态派发无法静态确认；复杂度高、层级深、函数长都不是停止理由。
当前还没有真实日志和 fixture，所以不要拍脑袋编造最终 UT，只需要把“场景树 -> 用例矩阵 -> 每条用例要怎么去真实环境执行、需要采集哪些外部接口日志和 task 终态”输出清楚。
如本轮输入和上述资产目录旧资产冲突，请先列冲突点并暂停确认；本 skill 不直接写文件，只输出建议交给 `test-asset-recorder` 增量落盘的摘要。
```

#### 4.2 测试生成模式

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选；不填则请按目标函数自动搜索候选测试文件/测试类

请基于上述目标函数、上述资产目录里的 fixture/依赖策略/子函数遍历覆盖台账/关键字段影响台账/枚举维度覆盖表/场景树/测试用例矩阵，为目标函数生成真实业务测试代码。
请先回读上述资产目录的 `context/asset_manifest.json` 和 `context/latest_handoff.md`，再读取 manifest 指向的子函数遍历覆盖台账、关键字段影响台账、枚举维度覆盖表、场景树、测试用例矩阵、fixture、patch points、风险文件。
如果参考测试为空，请按目标函数自动搜索候选测试文件/测试类并提炼断言/fixture/patch 风格；如果多候选或无候选，再暂停让我确认。
方法签名、核心入参实体名称/类型/字段语义请优先从目标函数源码自动解析；fixture 里应包含核心入参实体初始态和期望终态。
请先按“实体=矩形、检验条件=菱形、动作=箭头文本”的语义输出场景树，不要画成普通流程图；优先展开异常分支，补 SFMEA 和错误码/异常输出表，再基于场景树根到叶路径导出测试用例矩阵。
场景树每条路径必须有圆圈结束节点；`backup_prepare` 内部调用的子函数场景也要递归展开，建议用 Mermaid `subgraph 子函数：<func_name>` 标出函数边界。
任何 `if/elif/else` 分支和隐式 else 默认分支都不能漏；每个 action 都要明确失败分支或不可失败依据，并体现在用例矩阵里。
如果子函数遍历覆盖台账里仍有项目内子函数未展开且无合法停止边界，或关键字段影响台账仍有未追完整的字段影响链，或枚举维度覆盖表仍有未覆盖的枚举值，请先回退到前置用例设计模式补齐，不要直接生成测试代码。
要求 DB 使用 `DbBaseTestCase`，Redis 使用 `fakeredis`，外部接口 patch 必须打在真实出站调用模块/函数上而不是主函数 helper wrapper 上，重点断言结果载荷、`task` 状态迁移与关键字段变化、DB 状态、Redis 状态和关键派生值。
如本轮 fixture/patch_target/约束和上述资产目录旧资产冲突，请先列冲突点并暂停确认；本 skill 不直接写文件，只输出建议交给 `test-asset-recorder` 增量落盘的摘要。
```

### 5. 调资产沉淀 SKILL

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare

请将当前方法分析、依赖分层、子函数遍历覆盖台账、关键字段影响台账、枚举维度覆盖表、日志补点方案、场景树、场景树节点说明、SFMEA、错误码映射、样本说明、fixture 设计、测试用例矩阵、风险清单和测试代码，
增量沉淀到上述资产目录下，并维护 `context/asset_manifest.json` 和 `context/latest_handoff.md`。
请从目标函数全路径自动推导 `method_name` 和默认资产文件名；如果旧 manifest 里的 `method_full_name/method_name` 与本轮目标函数不一致，请先按冲突协议暂停确认。
如果目录里已有旧资产，请先联合比对本轮输入和旧 manifest/handoff/资产文件，列出冲突点并暂停让我确认，不要静默覆盖。
请输出建议文件清单、每个文件用途、增量更新还是新建、context 入口文件路径、下一跳建议。
```

### 6. 基于资产目录继续执行

```text
目标函数 = app.services.backup.backup.backup_prepare
资产目录 = /Users/permission/Downloads/project/test_assets/backup_prepare
参考测试 = 可选；不填则请按目标函数自动搜索候选测试文件/测试类

请基于上述资产目录继续推进上述目标函数的真实业务测试建设。
请先读取 `context/asset_manifest.json` 和 `context/latest_handoff.md`，再按 manifest 指向的资产文件回读上下文，判断当前应该继续哪个阶段/哪个子 skill。
如果参考测试为空，请按目标函数自动搜索候选测试文件/测试类；如果多候选或无候选，再暂停让我确认。
如果本轮输入和旧资产冲突，请先列冲突点、旧值、新值、受影响文件，暂停让我确认。
如果上下文足够，请自动接力执行后续子 skill；每个阶段产出后先交给 `test-asset-recorder` 增量落盘并更新 context，再继续下一阶段。
```

---

## 四、推荐的最小拆分使用法

如果你不想一次调 5 个，最小可用组合是：

* **第一次**：`real-biz-test-generator`（前置用例设计模式）
* **第二次**：`external-api-trace-planner`
* **第三次**：`real-sample-to-fixture`
* **第四次**：`real-biz-test-generator`（测试生成模式）

`real-biz-test-orchestrator` 和 `test-asset-recorder` 可以作为增强项。

---

## 五、怎么避免再次变得过重

后续维护时建议遵循：

* 主 SKILL 只保留流程和铁律
* 子 SKILL 各管一段，不相互重复
* 模板、示例、目录结构只放在对应子 SKILL 中
* 不要把“分析、补点、样本、测试、落盘”再重新揉成一份大 SKILL

---

## 六、资产上下文协议与冲突处理

如果你提供了 `asset_root`，默认把下面两个文件当成后续继续执行的固定入口：

- `资产目录/context/asset_manifest.json`：机器可回读的资产索引、当前阶段、下一跳建议、阻塞项。
- `资产目录/context/latest_handoff.md`：人可读的本轮交接摘要、关键文件路径、冲突处理结论、下一步建议。

默认工作方式：

- `real-biz-test-orchestrator` 每完成一个业务子阶段，先切到 `test-asset-recorder` 增量落盘并更新 context，再继续下一跳。
- `real-biz-test-generator`、`external-api-trace-planner`、`real-sample-to-fixture` 如果收到 `asset_root`，先回读 context 和 manifest 指向资产，再叠加本轮输入执行。
- `dependency_analysis/<method_name>_dependencies.md` 默认作为“子函数遍历覆盖台账”使用，用来证明所有项目内可达子函数都已展开到叶子或合法停止边界。
- 如果“本轮输入”和“旧资产文件”冲突，必须先列出冲突字段、旧值、新值、受影响文件，暂停等你手动确认，不允许静默覆盖。
- 除 `test-asset-recorder` 外，其他业务子 skill 默认不直接写 `asset_root` 文件，只输出“建议交给 recorder 增量落盘的摘要”。
