# 使用说明

## 一、推荐使用顺序

### 场景 A：你现在还没有真实日志

优先只调用 `real-biz-test-orchestrator`，让它自动接力到后续子 skill；只有需要你去真实环境跑任务并回传日志时才暂停。逻辑顺序如下：

1. `real-biz-test-orchestrator`
2. `external-api-trace-planner`
3. 用户去真实环境跑任务并回传日志
4. `real-sample-to-fixture`
5. `real-biz-test-generator`
6. `test-asset-recorder`

### 场景 B：你已经有真实日志

优先只调用 `real-biz-test-orchestrator`，让它自动接力到 `real-sample-to-fixture` 和 `real-biz-test-generator`；如果你想手动拆开，也可以按下面顺序：

1. `real-biz-test-orchestrator`
2. `real-sample-to-fixture`
3. `real-biz-test-generator`
4. `test-asset-recorder`

### 场景 C：你只想先做日志补点

直接使用：

1. `external-api-trace-planner`

### 场景 D：你只想把已有产物落盘

直接使用：

1. `test-asset-recorder`

---

## 二、每个 SKILL 的定位

### `real-biz-test-orchestrator`

用来总控流程，判断当前在哪个阶段、下一步该做什么；如果下一步输入已经足够，应该直接打开对应子 skill 继续执行，而不是只让用户手动切换。

### `external-api-trace-planner`

用来找方法入口关键实体、关键状态变更点、真正发起 HTTP/RPC/SDK 请求的外部调用点，并设计 `[API_TRACE] + task_id` 日志补点；其中像 `backup_prepare(task: Task)` 这种入参核心实体，必须补 `task` 的入口快照和关键字段变更前后快照。外部接口日志必须尽量加在真实出站调用函数/adapter 里，不要只包主函数调用内部 helper 的前后，且严格禁止改业务逻辑。

### `real-sample-to-fixture`

用来把真实环境日志里的方法入口实体快照、真实外部接口请求响应、DB/Redis 状态，保留原始业务字段并仅归一化动态值后变成 fixture 和样本资产。

### `real-biz-test-generator`

用来生成最终测试代码，强约束 DB 走 `DbBaseTestCase`，Redis 走 `fakeredis`，并且必须断言入参核心实体的状态迁移和关键字段变化。

### `test-asset-recorder`

用来把前面所有分析、样本、场景、测试沉淀到用户指定目录。

---

## 三、典型输入模板

### 1. 调总控 SKILL

你可以这样描述：

```text
请基于 `app.services.backup.backup.backup_prepare` 规划真实业务测试建设流程。
参考测试是 `tests.api_ut.app.services.backup.test_backup_prepare.TestBackupPrepare`。
数据库优先使用 `DbBaseTestCase`，Redis 使用项目现有 `fakeredis`。
方法签名是 `backup_prepare(task: Task)`，`task` 是核心入参实体，请把 `task` 入口快照和关键字段变更前后快照也纳入 `[API_TRACE]`。
请自动接力执行后续子 skill；只有必须等我去真实环境跑任务并回传日志时才暂停。
```

### 2. 调日志补点 SKILL

```text
请扫描 `app.services.backup.backup.backup_prepare` 的关键外部接口，
设计 `[API_TRACE] + task_id` 的特殊日志补点方案。
方法签名是 `backup_prepare(task: Task)`，请补 `task` 的 `input_entity_snapshot`、关键状态变更前后的 `entity_before_change` / `entity_after_change`，以及外部调用前后的日志。
注意：外部接口日志必须加在真正调用 HTTP/RPC/SDK client 的函数或 adapter 中，不要只加在 `backup_prepare` 调内部 helper 的前后；如果当前只看到 helper 调用，请继续向下追到真实出站调用位置。
日志字段保留原始请求/响应/实体值，不需要脱敏。
注意：只允许增加日志，不允许修改任何业务逻辑。
```

### 3. 调样本提取 SKILL

```text
下面是我从真实环境中按 `[API_TRACE] + task_id` 提取的日志。
其中包含方法入口 `task` 快照、关键字段变更前后快照、外部接口请求响应、异常和 DB/Redis 状态。
请帮我提取 `task` 初始态/终态、真实请求、响应、异常、DB/Redis 状态样本，保留原始业务字段，仅归一化时间戳/UUID/随机值这类动态字段，并设计 fixture。
```

### 4. 调测试生成 SKILL

```text
请基于以下 fixture、依赖策略和参考测试风格，
为 `app.services.backup.backup.backup_prepare` 生成真实业务测试代码。
方法签名是 `backup_prepare(task: Task)`，fixture 里应包含 `task` 初始态和期望终态。
要求 DB 使用 `DbBaseTestCase`，Redis 使用 `fakeredis`，外部接口 patch 必须打在真实出站调用模块/函数上而不是主函数 helper wrapper 上，重点断言结果载荷、`task` 状态迁移与关键字段变化、DB 状态、Redis 状态和关键派生值。
```

### 5. 调资产沉淀 SKILL

```text
请将当前方法分析、依赖分层、日志补点方案、样本说明、fixture 设计、场景矩阵、风险清单和测试代码，
沉淀到目录 `<asset_root>` 下，并给出建议文件清单。
```

---

## 四、推荐的最小拆分使用法

如果你不想一次调 5 个，最小可用组合是：

* **第一次**：`external-api-trace-planner`
* **第二次**：`real-sample-to-fixture`
* **第三次**：`real-biz-test-generator`

`real-biz-test-orchestrator` 和 `test-asset-recorder` 可以作为增强项。

---

## 五、怎么避免再次变得过重

后续维护时建议遵循：

* 主 SKILL 只保留流程和铁律
* 子 SKILL 各管一段，不相互重复
* 模板、示例、目录结构只放在对应子 SKILL 中
* 不要把“分析、补点、样本、测试、落盘”再重新揉成一份大 SKILL
