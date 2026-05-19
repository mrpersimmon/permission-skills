# Asset Handoff

适用条件：某个阶段需要把结果交给下一个 v2 skill，或需要建议用户如何落盘阶段产物。

## 原则

v2 不再设置独立 recorder skill。每个业务 skill 只输出清晰的 handoff 摘要，由用户或后续流程决定是否落盘。

handoff 摘要要短，优先列路径、阶段、缺口和下一步。不要复制大段正文。

## 推荐目录

```text
asset_root/
  analysis/
    <method_name>_business_test_analysis.md
  trace/
    <method_name>_api_trace_plan.md
  logs/
    <case_id>_<task_id>.log
  fixtures/
    <case_id>.json
  tests/
    <test_file>
  context/
    latest_handoff.md
```

## Handoff 摘要格式

```markdown
# Latest Handoff

当前阶段：<stage-name>
目标函数：<method-full-name>
主资产：<path>
可继续阶段：<next-skill-name>

## 已完成
- <short completed item>

## 阻塞项
- <short blocker or "无">

## 下一步输入
- <path or concrete value>
```

## 阶段交接规则

阶段 1 交给阶段 2：

- 合并分析文档路径。
- 真实执行清单。
- 需要追踪的外部依赖候选。
- 未闭合依赖和冲突。

阶段 2 交给阶段 3：

- 日志补点方案。
- `case_id`、`task_id` 和日志区间回传要求。
- `patch_target` 和 `real_call_expr`。
- 仍需补采的日志或状态样本。

阶段 3 输出最终资产：

- fixture 路径。
- 测试代码路径。
- 覆盖核对结果。
- 无法生成或需要人工确认的断言。
