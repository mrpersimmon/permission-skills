---
name: generate-fixtures-and-tests
description: "基于真实业务日志、task_id、日志区间和状态样本生成 fixture，并生成 API 或业务级测试代码。用于把 API_TRACE 真实执行证据归一化为可回放测试资产，并检查测试矩阵覆盖闭环。"
---

# Generate Fixtures And Tests

## 目的

把真实业务执行证据转成稳定 fixture，再生成 API 或业务级测试代码。优先保证证据可追溯、断言稳定、覆盖矩阵闭环。

## 必要输入

- 阶段 1 合并分析文档。
- 阶段 2 日志补点方案。
- 用户回传的 `用例ID -> task_id -> 日志区间`。
- `[API_TRACE]` 日志原文。
- 入口实体快照、状态变更样本、DB 或 Redis 状态样本。
- 项目测试框架、现有测试风格和可 mock 的 `patch_target`。

## 核心动作

1. 按用例 ID 对齐测试矩阵、`task_id`、日志区间和真实日志。
2. 提取请求、响应、异常、入口实体和状态变更样本。
3. 归一化动态字段，保留真实业务字段。
4. 生成 fixture 文件规划或 fixture 内容。
5. 基于 fixture、`patch_target` 和现有测试风格生成 API 或业务级测试代码。
6. 核对测试代码是否覆盖阶段 1 测试用例矩阵。
7. 输出缺失样本、冲突样本和不可稳定断言字段。

## 停止条件

- 缺少 `task_id`、日志区间或用例 ID。
- 日志无法与阶段 1 测试用例矩阵对齐。
- 关键 `[API_TRACE]` 事件缺失，导致无法还原请求、响应或异常。
- 样本之间互相冲突，且无法判断哪一个来自目标用例。
- 项目测试框架或 mock 目标无法确认。

## 最小输出

- fixture 文件规划或 fixture 内容。
- 用例覆盖核对结果。
- 缺口与冲突报告。
- API 或业务级测试代码。
- 不稳定字段处理说明。
- 下一轮补采或修正建议。

## 条件引用

- 需要阶段输入输出契约时，读取 [../references/workflow-contract.md](../references/workflow-contract.md)。
- 需要解析日志事件字段时，读取 [../references/api-trace-log-protocol.md](../references/api-trace-log-protocol.md)。
- 需要建议落盘或最终交接时，读取 [../references/asset-handoff.md](../references/asset-handoff.md)。

## 禁止事项

- 不重新设计阶段 1 场景树。
- 不伪造真实业务日志。
- 不把时间戳、随机 ID、trace ID 等不稳定字段硬编码为断言。
- 不在缺少关键证据时强行生成看似完整的测试。
