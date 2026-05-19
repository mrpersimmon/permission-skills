# Fixture Test Contract

适用条件：需要把真实业务日志转成 fixture，或需要生成 API/业务级测试代码并核对覆盖闭环。

## 必要证据

进入测试生成前必须具备：

- 阶段 1 合并分析文档路径。
- 阶段 2 日志补点方案路径或摘要。
- `用例ID -> task_id -> 日志区间` 映射。
- `[API_TRACE]` 日志原文。
- 入口实体和关键状态变更样本。
- `real_call_expr` 与 `patch_target`。
- 项目测试框架和现有测试风格。

缺少 `task_id`、用例 ID 或日志区间时，先输出缺口报告，不生成假 fixture。

## 事件含义

- `input_entity_snapshot`：证明用例起点和核心实体初始字段。
- `entity_before_change`：证明关键状态变更前的业务状态。
- `entity_after_change`：证明关键状态变更后的业务状态。
- `before_call`：记录真实外部调用请求和可 mock 目标。
- `after_call`：记录真实外部调用响应。
- `call_exception`：记录真实外部调用异常。

## Fixture 归一化

保留真实业务字段，归一化动态字段。

动态字段包括：

- 时间戳。
- trace ID、request ID、session ID。
- 随机数、一次性 token。
- 环境相关 host、pod、机器名。
- 与测试目标无关的排序不稳定字段。

归一化后仍要保留字段语义，例如用 `<normalized_timestamp>` 表达时间字段，而不是直接删除关键字段。

## 测试生成契约

生成测试时必须：

- 按阶段 1 测试用例 ID 建立覆盖关系。
- 使用阶段 2 给出的 `patch_target` mock 外部依赖。
- 使用 fixture 中的真实请求、响应、异常和状态样本。
- 对稳定业务字段做断言。
- 对动态字段使用存在性、格式或归一化后的断言。
- 输出无法稳定断言的字段列表。

## 最终交接

输出：

- fixture 路径或内容。
- 测试代码路径或代码块。
- 用例覆盖核对结果。
- 缺口与冲突报告。
- 无法生成或需要人工确认的断言。
