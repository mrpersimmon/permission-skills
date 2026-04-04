# 使用说明

## 一、推荐使用顺序

### 场景 A：你现在还没有真实日志

优先只调用 `real-biz-test-orchestrator`，让它自动接力到后续子 skill；只有需要你去真实环境跑任务并回传日志时才暂停。逻辑顺序如下：

1. `real-biz-test-orchestrator`
2. `real-biz-test-generator`（前置用例设计模式：先递归分析入口函数和所有依赖业务代码，输出跨函数场景树/SFMEA/错误码表/测试用例矩阵/真实环境用例执行清单，不直接编造最终 UT）
3. `external-api-trace-planner`（基于场景树和测试用例矩阵，反推每条用例路径需要采集的真实外部接口日志和实体快照日志）
4. 用户按测试用例矩阵逐条去真实环境执行，并回传 `用例ID -> task_id -> [API_TRACE] 日志区间` 映射和日志内容
5. `real-sample-to-fixture`
6. `real-biz-test-generator`（测试生成模式：基于“场景树 + 测试用例矩阵 + fixture + patch_target”生成最终测试代码）
7. `test-asset-recorder`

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

---

## 二、每个 SKILL 的定位

### `real-biz-test-orchestrator`

用来总控流程，判断当前在哪个阶段、下一步该做什么；如果下一步输入已经足够，应该直接打开对应子 skill 继续执行，而不是只让用户手动切换。流程顺序必须是“先完整分析入口函数及所有项目内依赖业务代码 -> 输出跨函数场景树 -> 基于场景树导出测试用例矩阵 -> 再按用例反推外部接口补日志 -> 用户按用例执行真实环境 -> 从日志固化 fixture -> 生成真实 UT”。

### `external-api-trace-planner`

用来基于“场景树 + 测试用例矩阵 + 代码调用链”找方法入口关键实体、关键状态变更点、真正发起 HTTP/RPC/SDK 请求的外部调用点，并设计 `[API_TRACE] + task_id` 日志补点；其中像 `backup_prepare(task: Task)` 这种入参核心实体，必须补 `task` 的入口快照和关键字段变更前后快照。外部接口日志必须尽量加在真实出站调用函数/adapter 里，不要只包主函数调用内部 helper 的前后，且严格禁止改业务逻辑。输出时要额外给出“用例ID -> 需要采集的日志事件 -> task_id 回传要求”的对齐表。

### `real-sample-to-fixture`

用来把真实环境日志里的方法入口实体快照、真实外部接口请求响应、DB/Redis 状态，保留原始业务字段并仅归一化动态值后变成 fixture 和样本资产。
如果已有场景树或测试用例矩阵，每份 fixture 还要绑定 `场景树路径 / 叶子节点 / 用例ID / task_id / patch_target`，并检查哪些用例还没有采到真实日志。

### `real-biz-test-generator`

支持两种模式。

前置用例设计模式：在还没有真实日志/fixture 时，先递归分析入口函数及其所有项目内依赖业务代码，输出“带结束圆圈、覆盖内部子函数调用分支”的跨函数场景树、SFMEA、错误码/异常输出表、由场景树根到结束节点导出的测试用例矩阵、真实环境用例执行清单，不直接拍脑袋生成最终 UT。

测试生成模式：在已有“场景树 + 测试用例矩阵 + fixture + patch_target”后，再生成最终真实业务测试代码；强约束 DB 走 `DbBaseTestCase`，Redis 走 `fakeredis`，并且必须断言入参核心实体的状态迁移和关键字段变化。

### `test-asset-recorder`

用来把前面所有分析、场景树、SFMEA、错误码映射、样本、测试用例矩阵、测试代码沉淀到用户指定目录。

---

## 三、典型输入模板

### 1. 调总控 SKILL

你可以这样描述：

```text
请基于 `app.services.backup.backup.backup_prepare` 规划真实业务测试建设流程。
参考测试是 `tests.api_ut.app.services.backup.test_backup_prepare.TestBackupPrepare`。
数据库优先使用 `DbBaseTestCase`，Redis 使用项目现有 `fakeredis`。
方法签名是 `backup_prepare(task: Task)`，`task` 是核心入参实体，请把 `task` 入口快照和关键字段变更前后快照也纳入 `[API_TRACE]`。
请对这个复杂关键方法先输出场景树，场景树必须区分实体、检验条件、动作、结束圆圈；`backup_prepare` 调用的内部子函数/私有方法/service/helper 也要继续展开成子树，不要只画入口函数一层；重点展开异常分支，并补 SFMEA 和错误码/异常输出表；然后基于“根节点到结束圆圈”的路径生成测试用例矩阵。
场景树不能跳过任何 `if/elif/else`、隐式 else 默认分支、guard return、`match/case`、`try/except/finally`；每个 action 执行后都必须明确成功后去哪、失败/异常后去哪，如果你认为某个 action 不会失败，必须写明依据。
请在没有真实日志前，先基于完整代码调用链输出测试用例矩阵和真实环境用例执行清单，再基于这些用例反推外部接口日志补点；我会按用例逐条去真实环境执行，并回传 `用例ID -> task_id -> 日志` 映射。
请自动接力执行后续子 skill；只有必须等我去真实环境跑任务并回传日志时才暂停。
```

### 2. 调日志补点 SKILL

```text
请基于 `app.services.backup.backup.backup_prepare` 的场景树和测试用例矩阵，
扫描每条用例路径上的关键外部接口，设计 `[API_TRACE] + task_id` 的特殊日志补点方案。
方法签名是 `backup_prepare(task: Task)`，请补 `task` 的 `input_entity_snapshot`、关键状态变更前后的 `entity_before_change` / `entity_after_change`，以及外部调用前后的日志。
注意：外部接口日志必须加在真正调用 HTTP/RPC/SDK client 的函数或 adapter 中，不要只加在 `backup_prepare` 调内部 helper 的前后；如果当前只看到 helper 调用，请继续向下追到真实出站调用位置。
日志字段保留原始请求/响应/实体值，不需要脱敏。
请额外输出“用例ID -> 场景树路径 -> 必须采集的日志事件 -> 回传时要提供的 task_id/日志时间范围”。
注意：只允许增加日志，不允许修改任何业务逻辑。
```

### 3. 调样本提取 SKILL

```text
下面是我从真实环境中按 `[API_TRACE] + task_id` 提取的日志。
其中包含方法入口 `task` 快照、关键字段变更前后快照、外部接口请求响应、异常和 DB/Redis 状态。
我还会同时提供 `用例ID -> task_id -> 日志时间范围` 映射，请按用例逐条归档 fixture，并检查哪些用例还缺真实样本。
请帮我提取 `task` 初始态/终态、真实请求、响应、异常、DB/Redis 状态样本，保留原始业务字段，仅归一化时间戳/UUID/随机值这类动态字段，并设计 fixture。
```

### 4. 调测试生成 SKILL

#### 4.1 前置用例设计模式

```text
请基于 `app.services.backup.backup.backup_prepare` 的入口函数源码、所有项目内依赖业务函数源码、方法签名和参考测试风格，
先递归分析完整调用链并输出跨函数场景树、SFMEA、错误码/异常输出表、测试用例矩阵和真实环境用例执行清单。
场景树必须区分实体、检验条件、动作、结束圆圈；所有项目内子函数/私有方法/service/helper/adapter 都要继续展开，不能只覆盖入口函数一层。
场景树必须穷举任何 `if/elif/else` 和隐式 else 默认分支；每个 action 后面都要接成功/失败去向，如果某个动作无失败分支，必须在节点/边说明表里说明不可失败或统一上抛依据。
当前还没有真实日志和 fixture，所以不要拍脑袋编造最终 UT，只需要把“场景树 -> 用例矩阵 -> 每条用例要怎么去真实环境执行、需要采集哪些外部接口日志和 task 终态”输出清楚。
```

#### 4.2 测试生成模式

```text
请基于以下 fixture、依赖策略和参考测试风格，
为 `app.services.backup.backup.backup_prepare` 生成真实业务测试代码。
方法签名是 `backup_prepare(task: Task)`，fixture 里应包含 `task` 初始态和期望终态。
请先按“实体=矩形、检验条件=菱形、动作=箭头文本”的语义输出场景树，不要画成普通流程图；优先展开异常分支，补 SFMEA 和错误码/异常输出表，再基于场景树根到叶路径导出测试用例矩阵。
场景树每条路径必须有圆圈结束节点；`backup_prepare` 内部调用的子函数场景也要递归展开，建议用 Mermaid `subgraph 子函数：<func_name>` 标出函数边界。
任何 `if/elif/else` 分支和隐式 else 默认分支都不能漏；每个 action 都要明确失败分支或不可失败依据，并体现在用例矩阵里。
要求 DB 使用 `DbBaseTestCase`，Redis 使用 `fakeredis`，外部接口 patch 必须打在真实出站调用模块/函数上而不是主函数 helper wrapper 上，重点断言结果载荷、`task` 状态迁移与关键字段变化、DB 状态、Redis 状态和关键派生值。
```

### 5. 调资产沉淀 SKILL

```text
请将当前方法分析、依赖分层、日志补点方案、场景树、场景树节点说明、SFMEA、错误码映射、样本说明、fixture 设计、测试用例矩阵、风险清单和测试代码，
沉淀到目录 `<asset_root>` 下，并给出建议文件清单。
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
