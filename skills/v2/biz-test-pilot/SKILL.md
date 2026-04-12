---
name: biz-test-pilot
description: 真实日志单模式下的默认入口技能。用于用户只提供目标函数、资产目录和可选参考测试时，先读取磁盘上下文，判断当前阶段，提示冲突与阻塞项，并自动接力到下一个 canonical 技能。它只负责阶段判断和路由，不负责深度分析、真实日志补点、证据固化或最终测试生成。
---

# Biz Test Pilot

## 目标

作为新版工作流的唯一默认入口，驱动这条固定链路：

`静态分析 -> 场景树与用例矩阵 -> 真实日志补点 -> 用户真实执行并回传日志 -> evidence bundle 固化 -> 最终 API UT -> 资产沉淀`

## 只负责什么

- 读取 `context/asset_manifest.json`
- 读取 `context/latest_handoff.md`
- 基于当前请求和已有资产判断阶段
- 输出缺口、阻塞项、下一步建议
- 在条件满足时接力到下一个 canonical 技能
- 把阶段性产物交给 `test-asset-recorder`

## 不负责什么

- 不做深度静态分析
- 不设计日志补点细节
- 不消费原始真实日志
- 不生成最终 API UT

## 必填输入

- `目标函数`
- `资产目录`

`参考测试` 可选。

如果没有 `资产目录`，必须停住，因为新版流程依赖磁盘资产接力。

## 阶段定义

1. `architect_pending`
条件：
缺少任一 analysis 或 scenarios 资产。

动作：
进入 `biz-test-architect`。

2. `real_log_plan_pending`
条件：
静态分析资产已完整，但 `evidence/<method_name>_real_log_plan.md` 缺失。

动作：
进入 `biz-test-real-evidence` 的 trace-plan 阶段。

3. `waiting_for_real_logs`
条件：
真实日志补点方案已存在，但还没有用户回传的真实日志，或者还没有 `evidence/<method_name>_real_log_bundle.json`。

动作：
停住，要求用户去真实环境执行并回传：
- `用例ID -> task_id -> 日志时间范围`
- `[API_TRACE]` 日志

4. `evidence_bundle_pending`
条件：
用户已回传真实日志，但还没有 evidence bundle。

动作：
进入 `biz-test-real-evidence` 的 evidence-bundle 阶段。

5. `builder_pending`
条件：
`evidence/<method_name>_real_log_bundle.json` 已存在，但最终测试文件不存在或过期。

动作：
进入 `biz-test-builder`。

6. `done_or_incremental`
条件：
最终测试文件已存在。

动作：
根据 manifest 判断是否需要增量补强，否则汇总状态。

## 路由门槛

绝不允许流转到 `biz-test-real-evidence` 或 `biz-test-builder`，除非：

- `analysis/<method_name>_overview.md` 存在
- `analysis/<method_name>_coverage_map.md` 存在
- `scenarios/<method_name>_scenario_tree.md` 存在
- `scenarios/<method_name>_test_case_matrix.md` 存在

绝不允许流转到 `biz-test-builder`，除非：

- `evidence/<method_name>_real_log_bundle.json` 存在
- 真实证据完整度满足最终测试生成要求

绝不允许在没有真实 evidence bundle 时宣称已完成最终 API UT。

## 输出格式

始终输出：

1. `当前阶段`
2. `已具备资产`
3. `缺失资产`
4. `下一步 canonical 技能`
5. `是否需要用户去真实环境执行`
6. `阻塞项`
7. `建议交给 recorder 的落盘摘要`
