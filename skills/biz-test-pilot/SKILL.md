---
name: biz-test-pilot
description: Single default entry for the real-log-based business API UT workflow. Use when the user provides a target function and asset_root and wants the system to detect the current stage, read canonical context files, route to the next canonical skill, and minimize manual switching. This skill only handles stage judgment, conflict surfacing, and handoff orchestration; it does not do deep analysis, real-log planning, evidence bundling, or final test generation.
---

# Biz Test Pilot

## Goal

Drive the canonical real-log workflow from a single entrypoint:

`static analysis -> scenario tree/test matrix -> real log plan -> user real execution -> real evidence bundle -> final API UT -> asset persistence`

## Own

- Read `context/asset_manifest.json` and `context/latest_handoff.md`.
- Determine current stage from on-disk assets plus the current request.
- Route to the next canonical skill.
- Surface conflicts and blockers.
- Handoff every completed stage to `test-asset-recorder`.

## Do Not Own

- Do not perform deep static analysis. Delegate to `biz-test-architect`.
- Do not design or ingest real logs yourself. Delegate to `biz-test-real-evidence`.
- Do not generate final tests yourself. Delegate to `biz-test-builder`.

## Required Input

- `目标函数`
- `资产目录`
- `参考测试` is optional

If `资产目录` is missing, stop and ask for it. Canonical flow depends on disk assets.

## Canonical Stages

1. `architect_pending`
Criteria:
Missing any of:
- `analysis/<method_name>_overview.md`
- `analysis/<method_name>_coverage_map.md`
- `scenarios/<method_name>_scenario_tree.md`
- `scenarios/<method_name>_test_case_matrix.md`

Action:
Route to `biz-test-architect`.

2. `real_log_plan_pending`
Criteria:
Architecture assets exist, but `evidence/<method_name>_real_log_plan.md` is missing.

Action:
Route to `biz-test-real-evidence` trace-plan stage.

3. `waiting_for_real_logs`
Criteria:
Real-log plan exists, but no returned real logs / no `evidence/<method_name>_real_log_bundle.json`.

Action:
Stop and ask the user to execute cases in a real environment and return:
- `用例ID -> task_id -> 日志时间范围`
- `[API_TRACE]` logs

4. `evidence_bundle_pending`
Criteria:
Returned real logs are present, but `evidence/<method_name>_real_log_bundle.json` is missing.

Action:
Route to `biz-test-real-evidence` evidence-bundle stage.

5. `builder_pending`
Criteria:
Real evidence bundle exists, but `tests/test_<method_name>.py` is missing or stale.

Action:
Route to `biz-test-builder`.

6. `done_or_incremental`
Criteria:
Final tests exist. The user may want incremental strengthening.

Action:
Route based on stale or missing assets; otherwise summarize status.

## Routing Gates

Never route to `biz-test-real-evidence` or `biz-test-builder` unless:
- `analysis/<method_name>_coverage_map.md` is complete
- `scenarios/<method_name>_scenario_tree.md` is complete
- `scenarios/<method_name>_test_case_matrix.md` is complete

Never route to `biz-test-builder` unless:
- `evidence/<method_name>_real_log_bundle.json` exists
- evidence completeness is sufficient for final API UT generation

Never claim final completion without a real evidence bundle. No alternate final-evidence mode exists.

## Output

Always output:

1. `当前阶段`
2. `已具备资产`
3. `缺失资产`
4. `下一步 canonical skill`
5. `是否需要用户真实执行`
6. `阻塞项`
7. `建议交给 recorder 的落盘摘要`
