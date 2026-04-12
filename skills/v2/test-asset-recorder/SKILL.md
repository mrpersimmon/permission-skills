---
name: test-asset-recorder
description: 真实日志单模式下的唯一落盘技能。用于把 canonical 阶段产物写入资产目录，维护核心资产文件、`context/asset_manifest.json` 和 `context/latest_handoff.md`，并确保后续技能总是从同一套磁盘上下文继续执行。它是新版体系中唯一允许写资产目录的技能。
---

# Test Asset Recorder

## 目标

作为新版 canonical 体系的唯一落盘者，负责写入、索引和交接所有核心资产。

## 只负责什么

- 按统一目录结构落盘
- 更新 `context/asset_manifest.json`
- 更新 `context/latest_handoff.md`
- 保证后续技能能从磁盘上下文继续执行

## 不负责什么

- 不重做静态分析
- 不凭空生成 evidence
- 不独立生成测试代码

## 核心资产集合

```text
<asset_root>/
  context/
    asset_manifest.json
    latest_handoff.md
  analysis/
    <method_name>_overview.md
    <method_name>_coverage_map.md
  scenarios/
    <method_name>_scenario_tree.md
    <method_name>_test_case_matrix.md
  evidence/
    <method_name>_real_log_plan.md
    <method_name>_real_log_bundle.json
  tests/
    test_<method_name>.py
  risks/
    <method_name>_risk_backlog.md
```

## 资产职责

### `analysis/<method_name>_coverage_map.md`

统一承载：

- 子函数遍历覆盖
- 关键字段影响链
- 枚举维度覆盖
- 分支与动作失败映射

### `scenarios/<method_name>_scenario_tree.md`

统一承载：

- Mermaid 场景树
- 节点与边说明
- SFMEA
- 错误码映射

### `scenarios/<method_name>_test_case_matrix.md`

统一承载：

- 测试用例矩阵
- 真实环境执行清单

### `evidence/<method_name>_real_log_plan.md`

统一承载：

- 真实日志补点方案
- 真实执行回传要求

### `evidence/<method_name>_real_log_bundle.json`

统一承载：

- 用例日志映射
- 样本摘要
- 归一化规则
- fixture 数据
- patch target 元数据
- evidence 完整度

## 输入要求

至少需要：

- `asset_root`
- `method_full_name`
- 上游阶段名
- 上游阶段产物摘要

优先先读：

- `context/asset_manifest.json`
- `context/latest_handoff.md`
- 已登记的核心资产

## Manifest 最低要求

`context/asset_manifest.json` 至少记录：

- `asset_root`
- `method_full_name`
- `method_name`
- `updated_at`
- `current_stage`
- `next_recommended_skill`
- `blocking_items`
- 核心资产路径索引

推荐使用这些 key：

- `analysis_overview`
- `coverage_map`
- `scenario_tree`
- `test_case_matrix`
- `real_log_plan`
- `real_log_bundle`
- `tests`
- `risks`

## Handoff 最低要求

`context/latest_handoff.md` 至少包含：

- 目标方法
- 资产目录
- 当前阶段
- 本轮新增或更新文件
- 可直接回读的关键资产路径
- 冲突处理结论
- 下一步推荐技能
- 阻塞项

## 输出格式

始终输出：

1. `建议落盘文件清单`
2. `每个文件的用途`
3. `增量更新还是新建`
4. `manifest 更新摘要`
5. `handoff 更新摘要`
6. `冲突检查结果`
