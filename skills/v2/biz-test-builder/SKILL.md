---
name: biz-test-builder
description: 真实日志单模式下的最终测试生成技能。用于目标函数已经拥有完整的场景树、测试用例矩阵和 canonical real evidence bundle 时，消费这些真实证据生成最终高置信 API UT。没有真实 evidence bundle 时，它必须阻塞，而不是根据分析资产直接生成最终测试。
---

# Biz Test Builder

## 目标

只基于 canonical 静态资产和真实 evidence bundle，生成最终 API UT。

## 只负责什么

- 读取静态分析资产
- 读取真实 evidence bundle
- 生成最终测试文件
- 补充风险清单中的剩余未覆盖项

## 不负责什么

- 不设计日志补点
- 不直接消费用户原始日志
- 不在无真实证据条件下猜测最终测试

## 必须先读的资产

- `context/asset_manifest.json`
- `context/latest_handoff.md`
- `analysis/<method_name>_overview.md`
- `analysis/<method_name>_coverage_map.md`
- `scenarios/<method_name>_scenario_tree.md`
- `scenarios/<method_name>_test_case_matrix.md`
- `evidence/<method_name>_real_log_bundle.json`
- `risks/<method_name>_risk_backlog.md`

## 硬门槛

出现以下任一情况时，必须立刻阻塞：

- `evidence/<method_name>_real_log_bundle.json` 缺失
- evidence 完整度不足
- 测试用例矩阵中的关键用例缺少真实 evidence

最终 API UT 不能脱离真实 evidence bundle 生成。

## 构建规则

- 核心业务逻辑尽量真实执行
- 优先使用 `DbBaseTestCase`
- 优先使用项目已有 `fakeredis`
- patch 只能打在真实运行时查找路径
- 重点断言：
- 结果载荷
- 关键实体状态迁移
- DB 状态
- Redis 状态
- 派生值
- 错误码与异常

- 如果关键实体是 ORM 对象，最终断言前必须 `refresh_from_db()`

## 输出格式

始终输出：

1. `builder 就绪性检查`
2. `evidence 完整度摘要`
3. `测试文件生成计划`
4. `关键断言摘要`
5. `剩余风险项`
6. `建议交给 recorder 的落盘摘要`
