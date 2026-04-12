---
name: biz-test-real-evidence
description: 真实日志单模式下的证据链技能。用于静态分析资产已经完整时，先设计最小但足够的真实日志补点方案和真实执行回传约定，或者在用户回传真实日志后，将这些真实证据固化为 canonical real evidence bundle，供最终 API UT 生成使用。它只支持真实日志链路，不支持任何替代证据模式。
---

# Biz Test Real Evidence

## 目标

完整负责真实日志证据链的两个阶段：

- trace-plan 阶段
- evidence-bundle 阶段

## 只负责什么

- 设计最小但足够的真实日志补点方案
- 建立关键字段和枚举值到日志事件的映射
- 建立场景路径到真实日志证据的映射
- 把用户回传的真实日志固化为 canonical evidence bundle

## 不负责什么

- 不重做静态分析
- 不生成最终 API UT
- 不接受无真实日志替代方案

## 先读哪些资产

- `context/asset_manifest.json`
- `context/latest_handoff.md`
- `analysis/<method_name>_overview.md`
- `analysis/<method_name>_coverage_map.md`
- `scenarios/<method_name>_scenario_tree.md`
- `scenarios/<method_name>_test_case_matrix.md`

如果任一静态分析资产缺失或不完整，必须阻塞并回退到 `biz-test-architect`。

## 证据原则

- 正式证据只来自真实日志
- 最终测试只允许依赖 `evidence/<method_name>_real_log_bundle.json`
- 不接受任何替代性的非真实日志证据模式

## 两个阶段

### 1. trace-plan 阶段

适用条件：

- 静态分析资产完整
- 还没有真实日志补点方案

输出：

`evidence/<method_name>_real_log_plan.md`

必须包含：

- 内部调用链到真实出站点映射
- `关键字段 -> 影响分支 / 日志事件` 映射
- `枚举维度 / 枚举值 -> 内部调用链节点 -> 真实出站调用` 映射
- 每条用例所需的 `[API_TRACE]` 事件
- 每条用例的回传要求：
- `用例ID`
- `task_id`
- `日志时间范围`
- 必须出现的日志事件

### 2. evidence-bundle 阶段

适用条件：

- 用户已经回传真实日志
- 用户提供了 `用例ID -> task_id -> 日志时间范围`

输出：

`evidence/<method_name>_real_log_bundle.json`

必须包含：

- 用例与日志映射
- 样本摘要
- 归一化规则
- fixture 数据
- patch target 元数据
- 每条用例的 evidence 完整度

## 强约束

- 如果关键字段影响链不完整，不允许输出最终 trace-plan
- 如果枚举维度覆盖不完整，不允许输出最终 trace-plan
- 如果内部调用链没有追到真实出站点，不允许输出最终 trace-plan
- 如果真实日志无法稳定映射到用例，不允许输出最终 evidence bundle
- 如果关键事件缺失，不允许输出 builder 可消费的 evidence bundle

## 输出格式

始终输出：

1. `当前证据阶段`
2. `已读取的静态分析资产`
3. `关键字段到日志事件映射`
4. `枚举值到调用链与日志映射`
5. `每条用例的 evidence 要求或 evidence 完整度`
6. `阻塞项`
7. `建议交给 recorder 的落盘摘要`
