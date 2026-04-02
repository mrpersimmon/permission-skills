---
name: external-api-trace-planner
description: "扫描关键业务方法中的关键外部接口并设计 `[API_TRACE] + task_id` 日志补点方案。用于用户还没有真实日志、需要先定位外部调用、准备真实环境采样、或只允许通过“新增日志而不改业务逻辑”的方式补点时。只负责补点规划和安全改法，不负责 fixture 提取或测试代码生成。"
---

# External API Trace Planner

## 目标

识别关键外部接口，设计最小化、可检索、可回传的日志补点方案，让用户在真实环境尽量跑一次任务就能拿到后续固化样本所需的证据。

## 只负责什么

- 识别关键外部调用点及其业务影响。
- 设计 `[API_TRACE]` 的日志事件、字段和补点位置。
- 说明用户如何按 `[API_TRACE] + task_id` 回传日志。
- 在需要时给出“只新增日志”的补丁建议或伪代码。

## 不负责什么

- 不修改业务逻辑、分支条件、返回值、异常处理、状态推进、DB 写入、Redis 写入或调用顺序。
- 不顺手修业务问题。
- 不把日志直接整理成 fixture。
- 不生成最终测试代码。

## 必守规则

- 让所有特殊日志统一带 `[API_TRACE]`。
- 让所有特殊日志至少带 `task_id`。
- 让字段命名稳定、结构化、可检索。
- 让敏感字段在日志里先脱敏再输出。
- 让每个关键接口优先覆盖三类事件：`before_call`、`after_call`、`call_exception`。

推荐同时带上这些字段：

- `method`
- `stage`
- `api_name`
- `event`
- `request_id`（如果调用链里天然存在）

## 读取输入

优先读取这些输入：

- 目标方法全路径和源码。
- 直接依赖或调用点源码。
- 任务主键字段，例如 `task_id`。
- 项目当前日志风格、logger 用法和脱敏要求。
- 已知外部接口、SDK、RPC、HTTP、消息投递、第三方客户端信息。

## 执行步骤

1. 沿目标方法调用路径识别所有外部交互边界。
2. 按“业务影响”和“采样必要性”筛选关键接口，不把低价值噪声调用全部打点。
3. 为每个关键接口确定最小补点集：调用前、调用后、异常时。
4. 为每个补点定义稳定字段、脱敏策略和示例值。
5. 说明用户如何在真实环境检索并回传日志。
6. 明确声明“本次改动仅新增日志，不修改业务逻辑”。

## 输出格式

至少输出以下几部分：

1. `关键外部接口清单`
2. `每个接口的业务影响与采样必要性`
3. `补点位置与事件设计`
4. `日志字段定义与脱敏要求`
5. `日志检索与回传要求`
6. `仅新增日志、不改业务逻辑的声明`

## 日志模板

优先使用结构化日志，示例如下：

```python
logger.info(
    "[API_TRACE] before_call",
    extra={
        "task_id": task_id,
        "method": "<method_name>",
        "stage": "<stage>",
        "api_name": "<api_name>",
        "event": "before_call",
        "request": masked_request,
    },
)
```

```python
logger.info(
    "[API_TRACE] after_call",
    extra={
        "task_id": task_id,
        "method": "<method_name>",
        "stage": "<stage>",
        "api_name": "<api_name>",
        "event": "after_call",
        "response": masked_response,
    },
)
```

```python
logger.exception(
    "[API_TRACE] call_exception",
    extra={
        "task_id": task_id,
        "method": "<method_name>",
        "stage": "<stage>",
        "api_name": "<api_name>",
        "event": "call_exception",
        "error_type": type(exc).__name__,
        "error_message": str(exc),
    },
)
```

## 收尾要求

- 优先输出最少但足够的补点，不追求“所有调用都打满日志”。
- 如果缺少关键源码或 `task_id` 线索，先指出无法稳定补点的原因，再给最小补充建议。
- 把后续样本提取的工作明确交给 `real-sample-to-fixture`，不要在当前 skill 中继续展开。
