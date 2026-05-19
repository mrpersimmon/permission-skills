---
name: collect-real-business-logs
description: "基于阶段 1 合并分析文档设计真实业务日志采集方案。用于沿测试用例路径定位真实 HTTP/RPC/SDK 出站调用点，新增 API_TRACE + task_id 日志，并给出真实环境执行和日志回传要求。"
---

# Collect Real Business Logs

## 目的

把阶段 1 的用例路径追到真实外部调用点，设计最小日志补点方案，让用户在真实环境执行后能回传可用于 fixture 的证据。

## 必要输入

- 阶段 1 合并分析文档。
- 测试用例 ID、场景路径和真实环境执行清单。
- 入口函数到外部依赖候选位置的源码。
- 项目允许新增日志的位置和日志格式约束。
- 可选 `asset_root`、旧补点方案或历史日志。

## 核心动作

1. 校验合并分析文档是否足以支撑日志采集。
2. 沿每条用例路径追到真实 HTTP、RPC 或 SDK 出站调用点。
3. 输出入口函数到真实出站点的调用链说明。
4. 设计入口实体快照、状态变更前后快照、调用前、调用后和调用异常日志。
5. 为每个真实出站点给出 `real_call_expr`、`patch_target` 和建议补点位置。
6. 规定用户按 `用例ID -> task_id -> 日志区间` 回传真实执行证据。
7. 明确本阶段只新增日志，不改变业务逻辑。

## 停止条件

- 缺少阶段 1 合并分析文档或测试用例路径。
- 阶段 1 依赖闭包未闭合，且缺口影响外部调用定位。
- 无法从源码定位真实出站调用点。
- 只能看到 wrapper，无法继续追到 HTTP、RPC 或 SDK 调用。
- 旧补点方案与当前用例路径冲突，且用户未确认继续方式。

## 最小输出

- 补点前置条件校验。
- 真实出站调用点清单。
- 入口实体与状态变更快照方案。
- `[API_TRACE] + task_id` 日志事件设计。
- `real_call_expr` 和 `patch_target`。
- 用户真实执行和日志区间回传要求。
- 下一阶段 `generate-fixtures-and-tests` 所需输入摘要。

## 条件引用

- 需要阶段输入输出契约时，读取 [../references/workflow-contract.md](../references/workflow-contract.md)。
- 需要日志事件字段或回传格式时，读取 [../references/api-trace-log-protocol.md](../references/api-trace-log-protocol.md)。
- 需要建议落盘或交接下一阶段时，读取 [../references/asset-handoff.md](../references/asset-handoff.md)。

## 禁止事项

- 不把 wrapper 日志当成真实出站调用日志。
- 不修改业务逻辑、返回值、异常处理、状态推进或调用顺序。
- 不生成 fixture。
- 不生成最终测试代码。
- 不伪造真实执行日志。
