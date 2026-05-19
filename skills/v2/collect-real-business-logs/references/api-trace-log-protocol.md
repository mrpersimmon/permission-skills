# API Trace Log Protocol

适用条件：需要设计 `[API_TRACE] + task_id` 日志补点、真实执行回传格式，或把日志采集结果交给 fixture 生成阶段。

## 原则

只新增日志，不改变业务逻辑、返回值、异常处理、状态推进或调用顺序。

所有事件必须包含 `task_id`。`task_id` 由真实执行时传入或在入口处生成，并贯穿同一次业务调用。

不要把 wrapper 前后的日志当成真实出站调用日志。必须追到真正发起 HTTP、RPC 或 SDK 请求的位置。

## 推荐事件

入口实体快照：

```json
{"tag":"API_TRACE","event":"input_entity_snapshot","task_id":"<task-id>","case_id":"<case-id>","method":"<method>","entity":{}}
```

状态变更前：

```json
{"tag":"API_TRACE","event":"entity_before_change","task_id":"<task-id>","case_id":"<case-id>","entity_id":"<id>","state":{}}
```

状态变更后：

```json
{"tag":"API_TRACE","event":"entity_after_change","task_id":"<task-id>","case_id":"<case-id>","entity_id":"<id>","state":{}}
```

真实外部调用前：

```json
{"tag":"API_TRACE","event":"before_call","task_id":"<task-id>","case_id":"<case-id>","real_call_expr":"<client.call()>","patch_target":"<module.client.call>","request":{}}
```

真实外部调用后：

```json
{"tag":"API_TRACE","event":"after_call","task_id":"<task-id>","case_id":"<case-id>","real_call_expr":"<client.call()>","response":{}}
```

真实外部调用异常：

```json
{"tag":"API_TRACE","event":"call_exception","task_id":"<task-id>","case_id":"<case-id>","real_call_expr":"<client.call()>","exception":{"type":"<type>","message":"<message>"}}
```

## 必填字段

每条日志必须包含：

- `tag`，固定为 `API_TRACE`。
- `event`，使用上面的事件名。
- `task_id`，同一次真实执行业务链路保持一致。
- `case_id`，对应阶段 1 的测试用例 ID。
- `method` 或 `real_call_expr`，说明日志来自哪个入口或真实出站调用。

外部调用日志还必须包含：

- `patch_target`，后续测试中可 mock 的精确目标。
- `request`、`response` 或 `exception` 中至少一个。

## 用户回传格式

要求用户按用例回传：

```text
用例ID: <case-id>
task_id: <task-id>
日志区间: <start-time> ~ <end-time>
日志来源: <service/pod/file/query>
补充状态样本: <DB/Redis/entity snapshot path or inline excerpt>
```

如果缺少 `task_id` 或用例 ID，不能进入 fixture 生成阶段。

## 交接给 fixture 生成阶段

输出：

- 日志补点方案路径或摘要。
- `case_id`、`task_id` 和日志区间回传要求。
- `patch_target` 和 `real_call_expr`。
- 必须采集的 `[API_TRACE]` 事件列表。
- 仍需补采的日志或状态样本。
