# 使用说明

## 一、推荐使用顺序

### 场景 A：你现在还没有真实日志

按下面顺序使用：

1. `real-biz-test-orchestrator`
2. `external-api-trace-planner`
3. 用户去真实环境跑任务并回传日志
4. `real-sample-to-fixture`
5. `real-biz-test-generator`
6. `test-asset-recorder`

### 场景 B：你已经有真实日志

可以跳过补点规划，按下面顺序：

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

用来总控流程，判断当前在哪个阶段、下一步该做什么。

### `external-api-trace-planner`

用来找关键外部接口、设计 `[API_TRACE] + task_id` 日志补点，且严格禁止改业务逻辑。

### `real-sample-to-fixture`

用来把真实环境日志变成脱敏、归一化后的 fixture 和样本资产。

### `real-biz-test-generator`

用来生成最终测试代码，强约束 DB 走 `DbBaseTestCase`，Redis 走 `fakeredis`。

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
请告诉我当前阶段、下一步动作，以及需要调用哪个子 skill。
```

### 2. 调日志补点 SKILL

```text
请扫描 `app.services.backup.backup.backup_prepare` 的关键外部接口，
设计 `[API_TRACE] + task_id` 的特殊日志补点方案。
注意：只允许增加日志，不允许修改任何业务逻辑。
```

### 3. 调样本提取 SKILL

```text
下面是我从真实环境中按 `[API_TRACE] + task_id` 提取的日志。
请帮我提取真实请求、响应、异常、DB/Redis 状态样本，完成脱敏和归一化，并设计 fixture。
```

### 4. 调测试生成 SKILL

```text
请基于以下 fixture、依赖策略和参考测试风格，
为 `app.services.backup.backup.backup_prepare` 生成真实业务测试代码。
要求 DB 使用 `DbBaseTestCase`，Redis 使用 `fakeredis`，重点断言结果载荷、DB 状态、Redis 状态和关键派生值。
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

后续维护时建议遵循：s

* 主 SKILL 只保留流程和铁律
* 子 SKILL 各管一段，不相互重复
* 模板、示例、目录结构只放在对应子 SKILL 中
* 不要把“分析、补点、样本、测试、落盘”再重新揉成一份大 SKILL
