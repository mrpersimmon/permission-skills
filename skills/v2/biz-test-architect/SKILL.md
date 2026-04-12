---
name: biz-test-architect
description: 真实日志单模式下的静态分析技能。用于目标函数和资产目录已知、但 analysis 或 scenarios 资产缺失或过期时，构建项目内可达调用闭包，深度追踪内部子函数，识别关键实体与关键字段影响链，扫描枚举维度，输出分析概览、覆盖图、场景树、测试用例矩阵和真实环境执行清单。它不消费真实日志，也不生成最终测试。
---

# Biz Test Architect

## 目标

产出所有下游真实日志阶段都依赖的静态分析层资产。

## 只负责什么

- 构建项目内可达调用闭包
- 深度追踪所有可达内部子函数
- 识别所有关键实体
- 追踪关键字段影响链
- 扫描所有枚举维度和值
- 构建跨函数场景树
- 导出测试用例矩阵
- 输出真实环境执行清单

## 不负责什么

- 不设计日志补点
- 不消费真实日志
- 不固化 evidence bundle
- 不生成最终 API UT

## 先读哪些资产

如果存在，先读取：

- `context/asset_manifest.json`
- `context/latest_handoff.md`
- `analysis/<method_name>_overview.md`
- `analysis/<method_name>_coverage_map.md`
- `scenarios/<method_name>_scenario_tree.md`
- `scenarios/<method_name>_test_case_matrix.md`
- `risks/<method_name>_risk_backlog.md`

## 核心铁律

- 必须读取每个项目内可达的直接和间接子函数源码。
- 只允许 3 类停止边界：
  - 源码缺失
  - 第三方或框架内部
  - 动态派发无法静态确认
- 复杂度高、层级深、函数长都不是停止理由。
- 关键字段影响链和枚举维度覆盖表完成之前，不允许宣称场景树和用例矩阵已经完成。

## 你负责的核心资产

### `analysis/<method_name>_overview.md`

至少包含：

- 方法职责
- 输入与输出
- 副作用
- 内部依赖层次
- 外部依赖概览

### `analysis/<method_name>_coverage_map.md`

这是一份合并覆盖图，必须包含 4 个部分：

1. `子函数遍历覆盖`
字段：
- `caller`
- `callee`
- `file:line`
- `depth`
- `source_read`
- `merged_into_scenario_tree`
- `leaf_type`
- `stop_reason`
- `scenario_nodes_or_paths`

2. `关键字段影响链`
字段：
- `entity_name`
- `field_name`
- `required_basis`
- `field_source`
- `read_sites`
- `validate_sites`
- `write_sites`
- `affected_branch_nodes`
- `affected_scenario_paths`
- `affected_test_case_ids`

3. `枚举维度覆盖`
字段：
- `dimension_source`
- `field_name`
- `enum_value`
- `declaration_site`
- `compare_sites`
- `affected_branch_nodes`
- `affected_scenario_paths`
- `affected_test_case_ids`
- `default_or_unknown_branch`

枚举来源至少覆盖：
- Enum 类
- framework choices
- 状态常量
- 字符串或整数状态码
- `if / match / case` 中出现的枚举型字面量

4. `分支与动作失败映射`
字段：
- 源码分支
- 场景分支
- 动作失败路径
- 对应用例 ID

### `scenarios/<method_name>_scenario_tree.md`

这是一份合并场景资产，必须包含：

- Mermaid 场景树
- 节点与边说明表
- SFMEA
- 错误码与异常映射

### `scenarios/<method_name>_test_case_matrix.md`

这是一份合并矩阵资产，必须包含：

- 测试用例矩阵
- 真实环境执行清单
- 每条用例的日志回传要求

## 完成判定

只有同时满足以下条件时，静态分析才算完成：

- 每个项目内可达子函数都已展开，或已命中合法停止边界
- 每个关键字段都已建立完整影响链
- 每个枚举维度都已扫全值，并建立默认或 unknown 分支映射
- 每个源码分支都已映射到场景路径
- 每个场景路径都已映射到测试用例

任何一项不完整，都必须输出阻塞项，而不是假装下游可以继续。

## 输出格式

始终输出：

1. `分析概览摘要`
2. `覆盖图摘要`
3. `场景树摘要`
4. `测试用例矩阵摘要`
5. `真实环境执行清单摘要`
6. `剩余阻塞项`
7. `建议交给 recorder 的落盘摘要`
